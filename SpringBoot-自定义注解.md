业务中接口调用经常有如下的几个小需求
1. 检查用户是否存在
2. 检查指数是否存在
3. 分页参数检测等

因此采用注解的方式实现这两个小需求，在方法前面调用注解即可，减少业务代码，优化逻辑

------
**分页参数检测实例**

注解接口分页参数检测定义类：`ParamPageCheck`

```

/**
 * 分页参数检测
 */
@Retention(RetentionPolicy.RUNTIME)
@Target(ElementType.METHOD)
public @interface ParamPageCheck {
}

```
分页参数接口实现类：`ParamPageCheckHandler`

```
@Component
@Aspect
@Slf4j
@Order(3)
public class ParamPageCheckHandler {

    @Pointcut("@annotation(api.internal.validationHandler.ParamPageCheck)")
    public void paramPageCheckRequire() {

    }

    /**
     * 约定校验page 和 pageNum 的函数最后两个参数分别是 page 和  pageNum
     * 因此读取这两个参数，进行简单的校验并返回即可
     * @param joinPoint
     */
    @Before(value = "api.internal.validationHandler.ParamPageCheckHandler.paramPageCheckRequire()")
    public void paramPageCheck(JoinPoint joinPoint) {
        if (joinPoint.getArgs().length == 0) {
            return;
        }

        String pageNo = (String) joinPoint.getArgs()[joinPoint.getArgs().length - 2];
        String pageNum = (String) joinPoint.getArgs()[joinPoint.getArgs().length - 1];
        if (!isInteger(pageNo) || !isInteger(pageNum) || Integer.parseInt(pageNo) < 1 || Integer.parseInt(pageNum) < 0) {
            //抛出异常
        }
    }

}
```

-----
**检查用户是否存在注解**
用户端权限检测注解接口：`UserAuthCheck`

```
/**
 * 用户端接口权限检测
 */
@Retention(RetentionPolicy.RUNTIME)
@Target(ElementType.METHOD)
public @interface UserAuthCheck {

}
```
用户端权限检测注解实现类：`UserAuthCheckHandler`

```

@Component
@Aspect
@Slf4j
@Order(1)
public class UserAuthCheckHandler {

  @Pointcut("@annotation(api.internal.validationHandler.UserAuthCheck)")
  public void userAuthCheckRequire(){

  }

  @Before(value = "api.internal.validationHandler.UserAuthCheckHandler.userAuthCheckRequire()")
  public void userAuthCheck(JoinPoint joinPoint) {
    if (!((BaseService)joinPoint.getTarget()).checkBeforeExecute()) {
      //抛出异常给前端等逻辑
    }
    log.info("authCheck call");
  }

}

```
其中`BaseService`为`Controller`层的基类，包含了对用户状态校验的`checkBeforeExecute()`方法，因此在代码也可以直接调用进行校验