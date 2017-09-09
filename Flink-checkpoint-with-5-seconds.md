# 背景
    线上flink任务checkpoint设置为5秒，线上HDFS文件句柄为每秒10个。

# 问题
    线上任务过多且使用HA模式，每次Completedcheckpoint都会保存到HDFS上，所以每次checkpoint都会有一次hdfs读写，导致了HDFS文件句柄数不够用，访问HDFS比较慢。Hbase balance起不来发现了此问题。

# 解决
    目前调整checkpoint为2分钟。

    后续考虑扩展flink接口，将Completedcheckpoint数据保存至其他存储，如redis？