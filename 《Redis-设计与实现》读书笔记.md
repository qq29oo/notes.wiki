《Redis 设计与实现》读书笔记

------

#### 第一章

Redis 数据库里的每个键值对（key-value pair） 都是有对象组成的，其中：
1. 数据库键总是一个字符串对象（string object）
2. 值则可以是字符串对象（string object），列表对象（list objtct），哈希对象（hash object），集合对象（set object），有序集合对象（sorted set objtct）这五种对象中的其中一种

-----

#### 第二章 简单动态字符串 SDS

Redis 构建一种名为 SDS 的抽象类型，用作Redis的默认字符串表示

```
Simple dynamic string（SDS）的数据结构

struct sdshdr{
 //记录buf数组中已使用字节的数量
 //等于 SDS 保存字符串的长度
 int len；

 //记录 buf 数组中未使用字节的数量
 int free；

 //字节数组，用于保存字符串
 char buf[]；
}

```

SDS 作用：
1. 在 Redis 的数据库里，包含字符串值的键值对在底层，都是用 SDS 实现（key / value 都是 SDS）
2. 用作缓冲区：AOF 模块中的 AOF 缓冲区
3. 客户端状态的输入缓冲区

SDS 与 C 字符串的区别 / SDS 的优点：
1. C 语言使用长度为 N+1 的字符串数组来表示长度为 N 的字符串，并且字符数组的最后一个元素总是空字符串 '\0'
2. SDS 以常数复杂度 O(1) 获取字符串长度，原因：在 len 属性中记录了SDS本身长度，C 语言字符串这需要遍历 O(N)
3. 杜绝了缓冲区溢出，SDS 执行字符串拼接操作时（`sdscat` 函数），会先检查SDS的空间是否足够，不足够则扩容，再进行拼接操作
4. 减少修改字符串时带来的内存重分配次数，通过未使用空间(free 字段)，SDS 实现了 空间预分配 和 惰性空间释放这两种优化策略
