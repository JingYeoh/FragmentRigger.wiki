>本框架对`Fragment`的出栈操作是通过`onBackPressed`方法的，但是在某些时候，我们需要拦截这个方法并进行一些额外的处理，本框架对这种场景提供了支持。

### 如何拦截？
>在你需要拦截的类中声明一个`public`的无参的方法名为`onRiggerBackPressed`的方法。

```java
@Puppet
public class TestFragment extent Fragment{
  public void onRiggerBackPressed(){
    //Rigger.getRigger(this).onBackPressed();
    //如果需要拦截返回键，不要写上行代码，上行代码可以手动调用onBackPressed方法。
  }
}
```
**如果写了`onRiggerBackPressed`方法，则默认会调用该方法，如果需要调用默认的返回操作，在该方法中调用`Rigger.getRigger(this).onBackPressed()`即可。**
