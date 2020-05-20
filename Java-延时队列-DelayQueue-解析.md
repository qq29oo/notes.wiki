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

消息类 / 延时的任务类，继承Delayed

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


