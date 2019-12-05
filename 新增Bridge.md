## 一、Android原生Bridge编写  

### Bridge分类    
根据是否需要创建实例分类（面向对象分类）：  
* 实例类型，需要在业务层创建对象，有状态，Lua可GC，或者虚拟机销毁时释放  
* 静态类型，和Java静态方法相似，不需要创建对象，无状态，和虚拟机共存亡
* 枚举类型，主要是字符串或数字枚举   
 
根据Lua调用方式分类：  
* 静态调用型: BridgeName:methodName()
* 实例调用型: object = BridgeName() object:methodName()
* 枚举调用型: BridgeName.name   

**特殊说明：**  
* 静态调用型，可分为两类，一类为单例，一类为静态方法。  
* 单例：即有状态（虚拟机销毁时通知），调用和静态类型相同（不需要创建对象）  

### 1. 导入MLN压缩包

将[MLN压缩包](https://s.momocdn.com/w/u/others/2019/12/04/1575442519304-5dad68282a2f1.zip)解压放入`/Applications/Android\ Studio.app/Contents/plugins/android/lib/templates`中(注：如果安装多个版本的studio，需要将压缩包放入使用版本的目录下)，重启Android Studio。在New选项中，将会看到MLN选项，根据需要做相应选择。建议优先选择带`(Simple)`标记的构建方法。
如图：  
![例子](https://s.momocdn.com/w/u/others/2019/12/04/1575442606617-android.png)    

### 2. 创建Bridge  
1）新建Bridge类`UDTestBridge.class`，添加Bridge方法：   
```aidl
@LuaBridge
public void methodA(String text) {
    // 调用该方法时会弹出吐司
    Toast.makeText(MLSEngine.getContext(), text, Toast.LENGTH_SHORT).show();
}
```  
2）注册新建的Bridge类，可以在Application中调用如下代码：   
```aidl
MLSEngine.registerUD(Register.newUDHolderWithLuaClass(UDTestBridge.LUA_CLASS_NAME, UDTestBridge.class, true))
```  
3）调用Bridge方法  
```lua
local obj = LuaName()
window:onClick(function ()
    obj:methodA("新建bridge")
end)
```  
4）查看结果，调用methodA方法后，点击屏幕会弹出吐司："新建bridge"

## 二、iOS原生Bridge编写  

 