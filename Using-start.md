## How to use?
**FragmentRigger** does not need extend any class,all operation is depend on the proxy class [Rigger](https://github.com/JustKiddingBaby/FragmentRigger/blob/master/library/src/main/java/com/jkb/fragment/rigger/rigger/Rigger.java) to manage fragments.

**1、Add Fragment/Activity support**
>Add [@Puppet](https://github.com/JustKiddingBaby/FragmentRigger/blob/master/library/src/main/java/com/jkb/fragment/rigger/annotation/Puppet.java) annotation on your `Fragment/Activity`,but your fragment must is the child class of `android.support.v4.app.Fragment` and your activity must is the child class of `android.support.v4.app.FragmentActivity`.

