异常日志
```
"message": "2021-05-31 13:09:21.752 [pool-4-thread-=
13][e43bg11h][ERROR][com.gsae.commons.rpc.dubbo.ConsumerFilter] com.ali=
baba.dubbo.rpc.RpcException: Invoke remote method timeout. method: getL=
ow, provider: dubbo://172.20.8.19:20880/com.gsae.commons.intf.dubbo.IDG=
MTrade?anyhost=3Dtrue&application=3Dmarketing-job&check=3Dfalse&default=
.check=3Dfalse&default.reference.filter=3DlogConsumer&default.retries=
=3D0&default.service.filter=3DlogProvider&default.timeout=3D5000&dubbo=
=3D2.6.0&generic=3Dfalse&interface=3Dcom.gsae.commons.intf.dubbo.IDGMTr=
ade&methods=3DgetOpen,getVolum,getLow,getOrderTradeList,getHigh,getLast=
PriceAndTrend&pid=3D1&register.ip=3D172.20.22.6&remote.timestamp=3D1621=
666521238&revision=3D1.21.6&side=3Dconsumer&timestamp=3D1621561151124, =
cause: Waiting server-side response timeout by scan timer. start time: =
2021-05-31 13:09:16.722, end time: 2021-05-31 13:09:21.752, client elap=
sed: 0 ms, server elapsed: 5030 ms, timeout: 5000 ms, request: Request =
[id=3D150693640, version=3D2.0.0, twoway=3Dtrue, event=3Dfalse, broken=
=3Dfalse, data=3DRpcInvocation [methodName=3DgetLow, parameterTypes=3D[=
class java.lang.String, class java.lang.String, class java.lang.String]=
, arguments=3D[smmjx/saed, 2021-05-31 00:00:00, 2021-05-31 13:09:16], a=
ttachments=3D{path=3Dcom.gsae.commons.intf.dubbo.IDGMTrade, TRACK-SN=3D=
e43bg11h, interface=3Dcom.gsae.commons.intf.dubbo.IDGMTrade, version=3D=
0.0.0, timeout=3D5000}]], channel: /172.20.22.6:33784 -> /172.20.8.19:2=
0880
        at com.alibaba.dubbo.rpc.protocol.dubbo.DubboInvoker.doInvoke(D=
ubboInvoker.java:98)
        at com.alibaba.dubbo.rpc.protocol.AbstractInvoker.invoke(Abstra=
ctInvoker.java:142)
        at com.alibaba.dubbo.rpc.listener.ListenerInvokerWrapper.invoke=
(ListenerInvokerWrapper.java:73)
        at com.alibaba.dubbo.rpc.filter.ConsumerContextFilter.invoke(Co=
nsumerContextFilter.java:47)
        at com.gsae.commons.rpc.dubbo.ConsumerFilter.invoke(ConsumerFil=
ter.java:45)
        at com.alibaba.dubbo.rpc.protocol.ProtocolFilterWrapper$1.invok=
e(ProtocolFilterWrapper.java:68)
        at com.alibaba.dubbo.monitor.support.MonitorFilter.invoke(Monit=
orFilter.java:74)
        at com.alibaba.dubbo.rpc.protocol.ProtocolFilterWrapper$1.invok=
e(ProtocolFilterWrapper.java:68)
        at com.alibaba.dubbo.rpc.protocol.dubbo.filter.FutureFilter.inv=
oke(FutureFilter.java:53)
        at com.alibaba.dubbo.rpc.protocol.ProtocolFilterWrapper$1.invok=
e(ProtocolFilterWrapper.java:68)
        at com.alibaba.dubbo.rpc.filter.ConsumerContextFilter.invoke(Co=
nsumerContextFilter.java:47)
        at com.alibaba.dubbo.rpc.protocol.ProtocolFilterWrapper$1.invok=
e(ProtocolFilterWrapper.java:68)
        at com.alibaba.dubbo.rpc.protocol.InvokerWrapper.invoke(Invoker=
Wrapper.java:52)
        at com.alibaba.dubbo.rpc.cluster.support.FailoverClusterInvoker=
.doInvoke(FailoverClusterInvoker.java:77)
        at com.alibaba.dubbo.rpc.cluster.support.AbstractClusterInvoker=
.invoke(AbstractClusterInvoker.java:232)
        at com.alibaba.dubbo.rpc.cluster.support.wrapper.MockClusterInv=
oker.invoke(MockClusterInvoker.java:70)
        at com.alibaba.dubbo.rpc.proxy.InvokerInvocationHandler.invoke(=
InvokerInvocationHandler.java:51)
        at com.alibaba.dubbo.common.bytecode.proxy4.getLow(proxy4.java)
        at com.gsae.ms.marketing.job.schedule.Job24hr.gMarket24Hr(Job24=
hr.java:174)
        at com.gsae.ms.marketing.job.schedule.Job24hr$$FastClassBySprin=
gCGLIB$$a489c262.invoke(<generated>)
        at org.springframework.cglib.proxy.MethodProxy.invoke(MethodPro=
xy.java:204)
        at org.springframework.aop.framework.CglibAopProxy$CglibMethodI=
nvocation.invokeJoinpoint(CglibAopProxy.java:738)
        at org.springframework.aop.framework.ReflectiveMethodInvocation=
.proceed(ReflectiveMethodInvocation.java:157)
        at org.springframework.aop.aspectj.MethodInvocationProceedingJo=
inPoint.proceed(MethodInvocationProceedingJoinPoint.java:85)
        at com.gsae.commons.job.annotation.JobTagInterceptor.proceed(Jo=
bTagInterceptor.java:24)
        at sun.reflect.GeneratedMethodAccessor176.invoke(Unknown Source=
)
        at sun.reflect.DelegatingMethodAccessorImpl.invoke(DelegatingMe=
thodAccessorImpl.java:43)
        at java.lang.reflect.Method.invoke(Method.java:498)
        at org.springframework.aop.aspectj.AbstractAspectJAdvice.invoke=
AdviceMethodWithGivenArgs(AbstractAspectJAdvice.java:629)
        at org.springframework.aop.aspectj.AbstractAspectJAdvice.invoke=
AdviceMethod(AbstractAspectJAdvice.java:618)
        at org.springframework.aop.aspectj.AspectJAroundAdvice.invoke(A=
spectJAroundAdvice.java:70)
        at org.springframework.aop.framework.ReflectiveMethodInvocation=
.proceed(ReflectiveMethodInvocation.java:168)
        at org.springframework.aop.interceptor.ExposeInvocationIntercep=
tor.invoke(ExposeInvocationInterceptor.java:92)
        at org.springframework.aop.framework.ReflectiveMethodInvocation=
.proceed(ReflectiveMethodInvocation.java:179)
        at org.springframework.aop.framework.CglibAopProxy$DynamicAdvis=
edInterceptor.intercept(CglibAopProxy.java:673)
        at com.gsae.ms.marketing.job.schedule.Job24hr$$EnhancerBySpring=
CGLIB$$1d707b1a.gMarket24Hr(<generated>)
        at sun.reflect.GeneratedMethodAccessor268.invoke(Unknown Source=
)
        at sun.reflect.DelegatingMethodAccessorImpl.invoke(DelegatingMe=
thodAccessorImpl.java:43)
        at java.lang.reflect.Method.invoke(Method.java:498)
        at org.springframework.scheduling.support.ScheduledMethodRunnab=
le.run(ScheduledMethodRunnable.java:65)
        at org.springframework.scheduling.support.DelegatingErrorHandli=
ngRunnable.run(DelegatingErrorHandlingRunnable.java:54)
        at java.util.concurrent.Executors$RunnableAdapter.call(Executor=
s.java:511)
        at java.util.concurrent.FutureTask.runAndReset(FutureTask.java:=
308)
        at java.util.concurrent.ScheduledThreadPoolExecutor$ScheduledFu=
tureTask.access$301(ScheduledThreadPoolExecutor.java:180)
        at java.util.concurrent.ScheduledThreadPoolExecutor$ScheduledFu=
tureTask.run(ScheduledThreadPoolExecutor.java:294)
        at java.util.concurrent.ThreadPoolExecutor.runWorker(ThreadPool=
Executor.java:1149)
        at java.util.concurrent.ThreadPoolExecutor$Worker.run(ThreadPoo=
lExecutor.java:624)
        at java.lang.Thread.run(Thread.java:748)
    Caused by: com.alibaba.dubbo.remoting.TimeoutException: Waiting ser=
ver-side response timeout by scan timer. start time: 2021-05-31 13:09:1=
6.722, end time: 2021-05-31 13:09:21.752, client elapsed: 0 ms, server =
elapsed: 5030 ms, timeout: 5000 ms, request: Request [id=3D150693640, v=
ersion=3D2.0.0, twoway=3Dtrue, event=3Dfalse, broken=3Dfalse, data=3DRp=
cInvocation [methodName=3DgetLow, parameterTypes=3D[class java.lang.Str=
ing, class java.lang.String, class java.lang.String], arguments=3D[smmj=
x/saed, 2021-05-31 00:00:00, 2021-05-31 13:09:16], attachments=3D{path=
=3Dcom.gsae.commons.intf.dubbo.IDGMTrade, TRACK-SN=3De43bg11h, interfac=
e=3Dcom.gsae.commons.intf.dubbo.IDGMTrade, version=3D0.0.0, timeout=3D5=
000}]], channel: /172.20.22.6:33784 -> /172.20.8.19:20880
        at com.alibaba.dubbo.remoting.exchange.support.DefaultFuture.re=
turnFromResponse(DefaultFuture.java:216)
        at com.alibaba.dubbo.remoting.exchange.support.DefaultFuture.ge=
t(DefaultFuture.java:137)
        at com.alibaba.dubbo.remoting.exchange.support.DefaultFuture.ge=
t(DefaultFuture.java:111)
        at com.alibaba.dubbo.rpc.protocol.dubbo.DubboInvoker.doInvoke(D=
ubboInvoker.java:95)
        ... 47 more
    "
```