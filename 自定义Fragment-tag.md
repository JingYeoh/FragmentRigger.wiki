>`Rigger`在`Fragment`在被创建的时候（构造函数中）默认生成可保证唯一性的tag，规则是采用`UUID+类名`，所以没有规律性。

**本框架也支持自定义Fragment的tag。（支持版本：V1.1.0+）**

### 方式一：（支持版本：V1.1.0）
>在`Fragment`创建完成之后并且**在使用`Rigger`操纵`Fragment`之前**，调用如下代码设置自定义的`Tag`。

```java
Fragment fragment = Fragment.newInstance();
Rigger.getRigger(fragment).setFragmentTag("Custom tag");
```

### 方式二：（TODO版本：V1.1.1）
>在需要自定义tag的`Fragment`中，添加如下方法：

```java
public String getFragmentTag(){
   return "Custom Tag";
}
```

**注意，`方式一`的优先级高于`方式二`。**