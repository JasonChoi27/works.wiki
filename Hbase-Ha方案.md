
# 背景
业务数据通过Data-Servie(DS)服务统一进入Hbase，DS提供两种接口方式：
- Hbase Client方式
- Phoenix sql方式
> 两种方式的异同：
> - 两者都通过batch提交，提高吞吐量
> - HbaseClient的一个batch只包含一个表的put/puts操作
> - Phoenix sql一个batch可能包含多个表的upsert/delete操作
# 方案调研

# 实现细节
## DS入主库并写kafka

## flink任务消息kafka完成备库数据写入

## 主备切换

# 数据一致性

# 辅助工具
## flink任务比对消息并告警
