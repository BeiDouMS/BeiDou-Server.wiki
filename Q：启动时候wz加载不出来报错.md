2024-12-02 15:41:52.915 [ INFO] ==> 北斗 v83 正在启动...
2024-12-02 15:41:52.917 [ INFO] ==> 正在加载WZ文件
2024-12-02 15:41:52.926 [ WARN] ==> Can not open file/directory at E:\Project\BeiDou-Server\wz\Skill.wz
2024-12-02 15:41:52.926 [ WARN] ==> Can not open file/directory at E:\Project\BeiDou-Server\wz\Etc.wz
2024-12-02 15:41:52.929 [ WARN] ==> Can not open file/directory at E:\Project\BeiDou-Server\wz\Quest.wz
2024-12-02 15:41:52.929 [ WARN] ==> Can not open file/directory at E:\Project\BeiDou-Server\wz\Quest.wz
2024-12-02 15:41:52.929 [ERROR] ==> 加载wz任务执行失败：
java.util.concurrent.ExecutionException: java.lang.NullPointerException: Cannot invoke "org.gms.provider.Data.getChildren()" because the return value of "org.gms.provider.DataProvider.getData(String)" is null
	at java.base/java.util.concurrent.FutureTask.report(FutureTask.java:122) ~[?:?]
	at java.base/java.util.concurrent.FutureTask.get(FutureTask.java:191) ~[?:?]
	at org.gms.net.server.Server.init(Server.java:673) ~[classes/:?]
	at org.gms.manager.ServerManager.run(ServerManager.java:37) ~[classes/:?]
	at org.springframework.boot.SpringApplication.lambda$callRunner$4(SpringApplication.java:786) ~[spring-boot-3.2.3.jar:3.2.3]
	at org.springframework.util.function.ThrowingConsumer$1.acceptWithException(ThrowingConsumer.java:83) ~[spring-core-6.1.4.jar:6.1.4]
	at org.springframework.util.function.ThrowingConsumer.accept(ThrowingConsumer.java:60) ~[spring-core-6.1.4.jar:6.1.4]
	at org.springframework.util.function.ThrowingConsumer$1.accept(ThrowingConsumer.java:88) ~[spring-core-6.1.4.jar:6.1.4]
	at org.springframework.boot.SpringApplication.callRunner(SpringApplication.java:798) ~[spring-boot-3.2.3.jar:3.2.3]
	at org.springframework.boot.SpringApplication.callRunner(SpringApplication.java:786) ~[spring-boot-3.2.3.jar:3.2.3]
	at org.springframework.boot.SpringApplication.lambda$callRunners$3(SpringApplication.java:774) ~[spring-boot-3.2.3.jar:3.2.3]
	at java.base/java.util.stream.ForEachOps$ForEachOp$OfRef.accept(ForEachOps.java:184) [?:?]
	at java.base/java.util.stream.SortedOps$SizedRefSortingSink.end(SortedOps.java:357) [?:?]
	at java.base/java.util.stream.AbstractPipeline.copyInto(AbstractPipeline.java:510) [?:?]
	at java.base/java.util.stream.AbstractPipeline.wrapAndCopyInto(AbstractPipeline.java:499) [?:?]
	at java.base/java.util.stream.ForEachOps$ForEachOp.evaluateSequential(ForEachOps.java:151) [?:?]
	at java.base/java.util.stream.ForEachOps$ForEachOp$OfRef.evaluateSequential(ForEachOps.java:174) [?:?]
	at java.base/java.util.stream.AbstractPipeline.evaluate(AbstractPipeline.java:234) [?:?]
	at java.base/java.util.stream.ReferencePipeline.forEach(ReferencePipeline.java:596) [?:?]
	at org.springframework.boot.SpringApplication.callRunners(SpringApplication.java:774) [spring-boot-3.2.3.jar:3.2.3]
	at org.springframework.boot.SpringApplication.run(SpringApplication.java:341) [spring-boot-3.2.3.jar:3.2.3]
	at org.springframework.boot.SpringApplication.run(SpringApplication.java:1354) [spring-boot-3.2.3.jar:3.2.3]
	at org.springframework.boot.SpringApplication.run(SpringApplication.java:1343) [spring-boot-3.2.3.jar:3.2.3]
	at org.gms.ServerApplication.main(ServerApplication.java:31) [classes/:?]
Caused by: java.lang.NullPointerException: Cannot invoke "org.gms.provider.Data.getChildren()" because the return value of "org.gms.provider.DataProvider.getData(String)" is null
	at org.gms.server.CashShop$CashItemFactory.loadAllCashItems(CashShop.java:137) ~[classes/:?]
	at java.base/java.util.concurrent.Executors$RunnableAdapter.call(Executors.java:572) ~[?:?]
	at java.base/java.util.concurrent.FutureTask.run$$$capture(FutureTask.java:317) ~[?:?]
	at java.base/java.util.concurrent.FutureTask.run(FutureTask.java) ~[?:?]
	at java.base/java.lang.VirtualThread.run(VirtualThread.java:309) ~[?:?]
2024-12-02 15:41:52.935 [ INFO] ==> 