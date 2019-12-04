## 一、Android原生Bridge编写  

### Bridge分类    
根据是否需要创建实例分类（面向对象分类）：  
* 实例类型，需要在业务层创建对象，有状态，Lua可GC，或者虚拟机销毁时释放  
* 静态类型，和Java静态方法相似，不需要创建对象，无状态，和虚拟机共存亡
* 枚举类型，主要是字符串或数字枚举   
 
根据Lua调用方式分类：  
* 静态调用型: BridgeName:methodName()
* 实例调用型: object = BridgeName() object:methodName()
* 枚举调用型: BridgeName.name ----待确认  

**特殊说明：**  
* 静态调用型，可分为两类，一类为单例，一类为静态方法。  
* 单例：即有状态（虚拟机销毁时通知），调用和静态类型相同（不需要创建对象）  

### 单例创建方法  
和**实例类型**相同，注册时在`MLSBuilder#registerSingleInsance`方法中，使用`new MLSBuilder.SIHolder(Class.LUA_CLASS_NAME, Class.class)`注册。  

### Android Studio模板

将[MLN压缩包](https://s.momocdn.com/w/u/others/2019/12/04/1575442519304-5dad68282a2f1.zip)解压放入`/Applications/Android\ Studio.app/Contents/plugins/android/lib/templates`中，重启Android Studio。在New选项中，将会看到MLN选项，根据需要做相应选择。建议优先选择带`(Simple)`标记的构建方法。
如图：  
![例子](https://s.momocdn.com/w/u/others/2019/12/04/1575442606617-android.png)  

## 二、iOS原生Bridge编写  

 