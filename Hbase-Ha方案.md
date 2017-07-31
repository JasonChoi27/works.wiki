
# 背景
业务数据通过Data-Servie(DS)服务统一进入Hbase，DS提供两种接口方式：
- Hbase Client方式
- Phoenix sql方式
> 两种方式的异同：
> - 两者都通过batch提交，提高吞吐量
> - HbaseClient的一个batch只包含一个表的put/puts操作
> - Phoenix sql一个batch可能包含多个表的upsert/delete操作
# 方案调研
[Hbase热备](https://github.com/JasonChoi27/works/blob/master/resources/HBase备份方案.pdf)

## 方案四
所有写入都走data-service的前提下，data-service操作主集群写成功后发送"binlog"到kafka。 另外一个flink的job实时接收去入backup集群。
#### 好处
- 简单, 无论是data-service的改造还是flink程序都不复杂。所有过程都是可控的，发送kafka也不会对性能造成影响
- 结果最终一定是一致的
- 一劳永逸。一旦完成后无论上层业务如何变动，我们只要管控住data-service和备份集群的binlog入库程序即可。
- 和hbase集群无关，两个集群的版本可以不一致，甚至可以用ElasticSearch替代hbase。
- 切换代价不大：切换data-service和flink程序即可。
#### 坏处
- 延迟可能会由秒级别，降低到10秒／分钟级别
- 依赖data-service
- 要处理好性能和一致性问题, 多partition的情况下，怎么保证一致性？
# 实现细节
## DS入主库并写kafka
- 业务调用DS接口批量插入数据，DS服务入主库的同时将数据插入kafka消息队列
  - 入主库失败，则接口返回失败
  - 入主库成功，但入kafka失败，则保存数据并告警，收到告警之后进行补偿
- kafka topic只有一个partition（为了数据一致性）
  - 业务量：每天小于100万个batch，每个batch最多1000条数据
## flink任务消费kafka完成备库数据写入
- Dispatch任务进行消息分发，将单partition的数据分发到多partition
- 入备库任务，将分发后的数据组成patch入库（patch中要区分upsert和delete），同时发出验证消息至kafka
- 验证任务，比对DS入kafka的数据与flink入备库的验证消息之间的一致性，不一致时告警，进行补偿
  - 借助Redis，flink消费验证消息时将数据保存至redis
  - 消费DS消息时进行比对
（由于flink checkpoint机制有数据重放，task失败时可能会多次插入redis，导致验证程序存在误告警）
## 主备切换
data-service停止掉主集群写入。在data-service重启之前，写入会失败报错。对于一些不太要求一致性的写入，可以放到一个kafka队列，后续人工恢复数据； 要求强一致性的数据，则必须要客户端来考虑异常情况。
- 等待kafka里的数据消费完毕，写备库程序停止。 时间在5min之内。
- data-service切换配置重启，服务恢复正常。
- 原先主库恢复后，入库程序恢复，写入到原master， 主备切换完成
# 数据一致性
- DS保证一个batch里的数据顺序
  - 对于HbaseClient，通过时间戳字段，可以保证batch插入数据一致
  - 对于Phoenix SQl方式，同一个batch里面同时包含upsert和delete时，执行batch操作不能保证数据一致性，因此会将一个batch里的upsert和delete操作分开
- DS保证graceful stop
- Dispatch任务根据tableName+rowkey作为partition key，保证同一行数据分发到同一个partition中，保证数据一致
- 存在的一致性漏洞
  - DS服务多实例部署，不能保证实例之间的数据一致性，即batch之间数据一致性。这种场景需要业务方关注。DS服务无法保证在极短时间内的两条数据的正确性。
