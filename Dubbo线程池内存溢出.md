### 记录一次Dubbo线程池溢出的定位过程
----------
#### 问题背景
架构中有个市场数据服务模块，专门用于处理不同币种的K线数据的，有websocket不停推送K线的任务，把最新K线数据维护到数据库里的任务等等，任务大部分都设置的5s一次，1min一次等。
前些天在日常开发中，就抛出了Dubbo的线程池被打满，内存溢出错误。
```
2019-10-25 17:58:47.106 [New I/O client worker #1-1][nologsn][WARN][org.jboss.netty.channel.DefaultChannelPipeline] com.alibaba.dubbo.remoting.ExecutionException: class com.alibaba.dubbo.remoting.transport.dispatcher.all.AllChannelHandler error when process caught event .
		at com.alibaba.dubbo.remoting.transport.dispatcher.all.AllChannelHandler.caught(AllChannelHandler.java:84)
		at com.alibaba.dubbo.remoting.transport.AbstractChannelHandlerDelegate.caught(AbstractChannelHandlerDelegate.java:57)
		at com.alibaba.dubbo.remoting.transport.AbstractChannelHandlerDelegate.caught(AbstractChannelHandlerDelegate.java:57)
		at com.alibaba.dubbo.remoting.transport.AbstractPeer.caught(AbstractPeer.java:140)
		at com.alibaba.dubbo.remoting.transport.netty.NettyHandler.exceptionCaught(NettyHandler.java:111)
		at com.alibaba.dubbo.remoting.transport.netty.NettyCodecAdapter$InternalDecoder.exceptionCaught(NettyCodecAdapter.java:164)
		at org.jboss.netty.channel.Channels.fireExceptionCaught(Channels.java:432)
		at org.jboss.netty.channel.AbstractChannelSink.exceptionCaught(AbstractChannelSink.java:52)
		at org.jboss.netty.channel.Channels.fireMessageReceived(Channels.java:302)
		at com.alibaba.dubbo.remoting.transport.netty.NettyCodecAdapter$InternalDecoder.messageReceived(NettyCodecAdapter.java:147)
		at org.jboss.netty.channel.Channels.fireMessageReceived(Channels.java:274)
		at org.jboss.netty.channel.Channels.fireMessageReceived(Channels.java:261)
		at org.jboss.netty.channel.socket.nio.NioWorker.read(NioWorker.java:349)
		at org.jboss.netty.channel.socket.nio.NioWorker.processSelectedKeys(NioWorker.java:280)
		at org.jboss.netty.channel.socket.nio.NioWorker.run(NioWorker.java:200)
		at java.util.concurrent.ThreadPoolExecutor.runWorker(ThreadPoolExecutor.java:1149)
		at java.util.concurrent.ThreadPoolExecutor$Worker.run(ThreadPoolExecutor.java:624)
		at java.lang.Thread.run(Thread.java:748)
	Caused by: java.lang.OutOfMemoryError: unable to create new native thread
		at java.lang.Thread.start0(Native Method)
		at java.lang.Thread.start(Thread.java:717)
		at java.util.concurrent.ThreadPoolExecutor.addWorker(ThreadPoolExecutor.java:957)
		at java.util.concurrent.ThreadPoolExecutor.execute(ThreadPoolExecutor.java:1378)
		at com.alibaba.dubbo.remoting.transport.dispatcher.all.AllChannelHandler.caught(AllChannelHandler.java:82)
		... 17 common frames omitted
	 [DUBBO] An exception was thrown by a user handler while handling an exception event ([id: 0x0e36bb2a, /172.18.101.16:34810 => /172.18.50.31:20880] EXCEPTION: com.alibaba.dubbo.remoting.ExecutionException: class com.alibaba.dubbo.remoting.transport.dispatcher.all.AllChannelHandler error when process received event .), dubbo version: 2.6.0, current host: 172.18.101.16
```