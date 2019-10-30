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
	 [DUBBO] An exception was thrown by a user handler while handling an exception event ([id: 0x0e36bb2a, /:34810 => /:20880] EXCEPTION: com.alibaba.dubbo.remoting.ExecutionException: class com.alibaba.dubbo.remoting.transport.dispatcher.all.AllChannelHandler error when process received event .), dubbo version: 2.6.0, current host: 
```


### 分析历程
-------
简单看了下报错，下意识的以为就是Dubbo的工作线程数不够（默认200），导致了溢出，于是很快的就直接修改了Dubbo provider 的工作线程最大值，[参考的链接](http://dubbo.apache.org/zh-cn/docs/user/references/xml/dubbo-provider.html)

然而修改配置，重启了服务后，依旧报错，才开始认真的分析了出错的地方

首先关注了Caused by: java.lang.OutOfMemoryError: unable to create new native thread，这是个内存溢出的问题，并不是Dubbo的线程池不够导致拒绝接受请求的问题([参考链接](https://www.cnblogs.com/wangdaijun/p/5973564.html))，因为抛出的异常不一样

因此，问题很明显是服务在创建新线程的时候失败，导致抛出unable to create new native thread 这个异常，因此着手复现问题

### 问题复现
---------
先是简单的本机一直创建新线程，看看不做任何jvm参数的配置下，本机最大能创建的java线程数

```

import java.util.concurrent.CountDownLatch;
public class ThreadTest {
    public static void main(String[] args) {
        //一直创建新线程直到异常
        for (int i = 0;; i++) {
            System.out.println("i = " + i);
            new Thread(new HoldThread()).start();
        }
    }

}


class HoldThread extends Thread {
    CountDownLatch cdl = new CountDownLatch(1);
    public HoldThread() {
        this.setDaemon(true);
    }
    public void run() {
        try {
            cdl.await();
        } catch (InterruptedException e) {
        }
    }
}
```

得到的结果是2003条线程。

然后，将Dubbo的服务线程最大数配置为4000，远大于本地能创建的java线程数

启动Dubbo服务后，junit单元测试同时开启3000多条线程访问服务的某个接口，在debug下很清晰的看到，dubbo服务在启动了1982的工作线程后，就开始抛出相同的错误了。

