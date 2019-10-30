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

如下图的largestPoolSize 和 corePoolSize，maximumPoolSize的关系即可知道

```
java.util.concurrent.ThreadPoolExecutor@679e23f3[Running, pool size = 1981, active threads = 1980, queued tasks = 0, completed tasks = 1]
```

![](https://github.com/qq29oo/cryptocurrency/blob/master/img/Dubbo_1.png)

因此，产生问题的核心逻辑是: 
1. dubbo默认设置的工作线程最大值是200条
2. dubbo线程池默认采用的fixedThreadLocal策略，会一直创建新的线程，一个请求通常就会创建三个线程（接受请求，发起链接（Redis，Mysql），响应请求三个）
3. 当瞬时很多请求过来的时候，dubbo服务不停的创建线程去处理请求，但由于虚拟机设置等原因，dubbo服务创建了约100+的线程后，jvm无法继续创建新线程了了，就发生了out of memory的异常了，请求就阻塞了，直到超时
4. 每当新请求过来的时候，dubbo线程池检查当前工作线程的数量，发现依然未达到200条，所以就会继续的去创建线程，但jvm继续创建失败，一直和第3步形成了死循环，直到后续请求都卡死超时




### 解决方法
------
既然了解了清除问题的逻辑，那解决无非如下几个方面:
1. 为什么服务连200条工作线程都无法创建了，是虚拟机配置限制了最大线程数？
2. 还是jvm heap大小设置不合理? 
3. 代码功能逻辑设计是否合理？这里由于都是定时任务，每到一分钟的整点（如21:02:00分钟）立刻一大堆Job任务蜂拥而起，瞬时会立刻产生100+的请求同时访问服务，但其他的时间却又是空闲等待的，形成了脉冲式请求引发了问题
4. Dubbo的线程模型管理策略是否可以调整？根据不同的业务采用合适的线程池策略，不能都全用默认的fixedThreadLocal策略
5. Dubbo的Dispatcher策略是否也可以调整？部分不需要请求mysql / redis等的逻辑，就直接在I/O线程内处理，不需要调用线程池去新开工作线程




#### 参考链接
1. https://blog.csdn.net/pansanday/article/details/79697761
2. http://dubbo.apache.org/zh-cn/docs/user/references/xml/dubbo-provider.html
3. https://www.cnblogs.com/xhj123/p/9095278.html
4. https://www.cnblogs.com/xuwc/p/8974709.html
5. https://blog.csdn.net/wanbf123/article/details/80768029
6. https://juejin.im/post/5ce26547e51d4510be453efa
7. https://my.oschina.net/7001/blog/1504798
8. https://www.cnblogs.com/keep-code/p/11066233.html