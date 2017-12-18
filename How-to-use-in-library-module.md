>You can use annotation in `application` `module`,but `R` is not the final variables, so you can not pass parameter in some annotations such as `@Puppet` and `@Animator`.

**This library operate support api for this.**

### [@Puppet](https://github.com/JustKiddingBaby/FragmentRigger/blob/master/library/src/main/java/com/jkb/fragment/rigger/annotation/Puppet.java) `containerViewId`
>Add below method in your `Fragment/Activity`:

```java
public int getContainerViewId(){
  return R.id.container;
}
```
### [@Animator](https://github.com/JustKiddingBaby/FragmentRigger/blob/master/app/src/main/java/com/yj/app/test/ContainerFragment.java)  params
>Add below method in your Fragment:

```java
public int[] getPuppetAnimations(){
  return new int[]{
    R.anim.enter,R.anim.exit,R.anim.popEnter,R.anim.popExit
  };
}
```
**Notes: the method `getPuppetAnimations` return value must be int array with four length, These four values correspond to the four parameters in the annotation, if you do not need the corresponding transition animation, set the value of the corresponding location to 0**。