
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
# 实现细节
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
- 要处理好性能和一致性问题, 多partition的情况下，怎么保证一致性.
## DS入主库并写kafka

## flink任务消息kafka完成备库数据写入

## 主备切换

# 数据一致性

# 辅助工具
## flink任务比对消息并告警