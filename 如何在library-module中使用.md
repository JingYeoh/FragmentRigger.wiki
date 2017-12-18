>在`application`的`module`中，我们可以使用注解来声明一些变量，但是在`library`的`module`中，`R`中的数据并不是最终常亮，所以本框架提供的一些注解就不可以传入值了。

**为了解决这种问题，本框架提供了Api支持。**

### [@Puppet](https://github.com/JustKiddingBaby/FragmentRigger/blob/master/library/src/main/java/com/jkb/fragment/rigger/annotation/Puppet.java)中的`containerViewId`
>在你需要使用的`Fragment`中添加如下方法：

```java
public int getContainerViewId(){
  return R.id.container;
}
```
### [@Animator](https://github.com/JustKiddingBaby/FragmentRigger/blob/master/app/src/main/java/com/yj/app/test/ContainerFragment.java)中四个参数
>在你需要使用Fragment转场动画中添加如下方法：

```java
public int[] getPuppetAnimations(){
  return new int[]{
    R.anim.enter,R.anim.exit,R.anim.popEnter,R.anim.popExit
  };
}
```
**注意：在`getPuppetAnimations`方法的返回参数必须是一个长度为4的int数组，这四个值分别对应此注解中的四个参数，如果不需要相应的转场动画，请把相应位置的值置为0**。