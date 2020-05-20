需求解析：
1. 用户下订单后，15min后未付款，需要发送站内信提醒用户进行支付
2. 用户支付金钱后，商户超过15min未给用户进行发货（站内虚拟货物），需要发送站内信提醒商户进行发货

-----
初步思路：
1. 最初的思路就是常规运用定时任务去进行，每一分钟轮训数据库中存在的未完成订单，根据订单状态分别通知用户或者商户

**在订单量很少的情况下，直接用定时任务很方便，但很明显也存在如下的几个问题：**
1. 订单数量增加了之后，每分钟从数据库读取了大量订单后，再遍历逐个发送站内信，非常消耗资源
2. 上一个时间周期通知过了商户 / 用户后，该用户依旧没有操作，此时就需要另外的去查询之前是否发送过站内信，发送过的就不需要重复发送
3. 任务周期和实际的站内信通知时间存在明显的时间误差，0～59s的区间

------
转换思路：
1. 很明显，该需求的解决办法就是采用延时队列，采用了 DelayQueue 数据结构

-----
实现步骤：

消息类 / 延时的任务类 `DelayTask`，继承Delayed

由于做了简化，因此只保存了订单号`id`和订单的到期时间`expire`

```
public class DelayTask extends BaseEntity implements Delayed {


    private String id;//任务对象
    private Date expire;// 到期时间
    public String getId() {
        return id;
    }
    public void setId(String id) {
        this.id = id;
    }
    public Date getExpire() {
        return expire;
    }
    public void setExpire(Date expire) {
        this.expire = expire;
    }

    @Override
    public long getDelay(TimeUnit unit) {
        return unit.convert(this.expire.getTime() - System.currentTimeMillis(), TimeUnit.MILLISECONDS);
    }

    @Override
    public int compareTo(Delayed o) {
        
        return this.expire.getTime() - ((DelayTask) o).expire.getTime() > 0 ? 1 : -1;
    }
}


```

消息消费类 / 延时队列的处理类 `DelayQueueJob`：

维护了一个`DelayTask`的延时队列，同时负责将队列里的超时对象弹出，并处理相应的业务代码

```

public class DelayQueueJob implements CommandLineRunner {


    private static Gson gson = new Gson();

    private DelayQueue<DelayTask> delayQueue = new DelayQueue<>();

    //插入延时任务
    public void addQueue(DelayTask delayTask) {
        delayQueue.put(delayTask);
    }

    @Override
    public void run(String... strings) throws Exception {
        log.info("初始化延时队列");
        Executors.newSingleThreadExecutor().execute(new Thread(this::excuteThread));
    }


    /**
     * 延时任务执行线程
     */
    private void excuteThread() {
        while (true) {
            try {
                DelayTask task = delayQueue.take();
                processTask(task);
            } catch (InterruptedException e) {
                e.printStackTrace();
                break;
            }
        }
    }

    private void processTask(DelayTask task) {
        log.info("执行延时任务：{}", task.getId());
        //相应的业务逻辑
        if (order.getStatus() == 2) {
            //用户点就"已支付"，商户超过15min不确认收款，发送站内信
        } else if (order.getStatus() == 3) {
            //商户点击已支付，用户超过15min不确认收款，发送站内信
        }
    }

```

然后，在需要使用该延时队列的服务里，调用Spring的Autowired注入后，即可往`delayQueue`里插入需要的任务，需求解决

-----

需求问题：
1. 使用`delayQueue`，若在队列里插入了任务后，服务宕机，会造成该任务丢失，因此只能够是非重要的任务可以采用该队列，如此处只是发送站内信通知等的简单任务，若涉及到订单修改或者账户划转的，还是需要结合消息中间件来处理，确保原子性和一致性


-----

DelayQueue使用及原理

功能简述：
延迟队列提供了在指定时间才能获取队列元素的功能，队列头元素是最接近过期的元素。
没有过期元素的话，使用poll()方法会返回null值，超时判定是通过getDelay(TimeUnit.NANOSECONDS)方法的返回值小于等于0来判断。
延时队列不能存放空元素。
延时队列实现了Iterator接口，但iterator()遍历顺序不保证是元素的实际存放顺序。

源码解析
https://www.cnblogs.com/tong-yuan/p/DelayQueue.html




