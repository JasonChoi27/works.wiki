# 背景
同事反馈其Flink任务在预发环境部署时，启动失败。查看日志
![image](https://user-images.githubusercontent.com/25651737/33648912-e4442e94-da96-11e7-86fe-3c77b66d27df.png)
第一反应就是依赖包冲突，yarn的消息格式不兼容。但同样的工程，在我的环境打出来的包却能正常运行。
# 解决过程
1. 通过堆栈查看flink代码
flink在注册ApplicationMaster时消息格式不兼容
![image](https://user-images.githubusercontent.com/25651737/33649710-ebfee982-da99-11e7-8229-5cacb29d1032.png)
ApplicationMaster客户端在注册时报错
![image](https://user-images.githubusercontent.com/25651737/33650287-4ada6416-da9c-11e7-9755-83324f604b19.png)
2. 但同样的代码我打包出来却能正常运行，两个环境打出来的包差别很大
mvn dependency:tree  查看jar包依赖树
发现同事打出来的包有hadoop-yarn-common-2.4.1.jar的依赖
3. 为什么相同的pom.xml打出来的包会不一致？
询问下，原来同事最开始的maven setting.xml并不是使用公司统一的配置，下载的jar包的依赖并不一致，删除原来的包，使用公司统一的setting.xml重新下载，问题解决。
# 教训
对于构建工具，公司确实有必要统一配置，起码在出现问题的时候也能保持一致。
# 思考
1. jar包冲突有两种，不同场景有不同解决方案：
* 同一个jar包出现不同版本
* 同一个类出现在不同的jar包中

[重新看待Jar包冲突问题及解决方案](http://www.jianshu.com/p/100439269148)

[如果jar包冲突不可避免，如何实现jar包隔离？](http://www.shop988.com/blog/%E5%A6%82%E4%BD%95%E5%AE%9E%E7%8E%B0jar%E5%8C%85%E9%9A%94%E7%A6%BB.html)

2. 为什么在pom.xml中exclude不生效？
```
<groupId>org.apache.maven.plugins</groupId>
<artifactId>maven-shade-plugin</artifactId>
<version>2.4.1</version>
```