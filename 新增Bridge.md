## 一、Bridge分类

根据是否需要创建实例分类（面向对象分类）：  
* 实例类型，需要在业务层创建对象，Lua可GC，虚拟机销毁时释放所有未释放的实例
* 静态类型，和原生静态方法类似，不需要创建对象，和虚拟机共存亡
* 枚举类型，主要是字符串或数字枚举   
 
根据Lua调用方式分类：  
* 实例调用型: object = BridgeName() object:methodName()
* 静态调用型: BridgeName:methodName()
* 枚举调用型: BridgeName.name   

## 二、Android原生Bridge编写  

### Android Bridge特殊说明： 
* 静态调用型，可分为两类，一类为单例，一类为静态方法。  
* 单例：即有状态（虚拟机销毁时通知），调用和静态类型相同（不需要创建对象）  

### 1. 导入MLN压缩包

将[MLN模板压缩包](https://s.momocdn.com/w/u/others/custom/LuaNative/MLN.zip)解压后的MLN文件夹放入`Android Studio安装目录/Contents/plugins/android/lib/templates文件夹下`中(注：如果安装多个版本的studio，需要将压缩包放入使用版本的目录下)，重启Android Studio。在New选项中，将会看到MLN选项，根据需要做相应选择。建议优先选择带`(Simple)`标记的构建方法。
如图：  
<p>
    <img src="https://s.momocdn.com/w/u/others/custom/20191209/template.png" width="550"/>
</p>        

### 2. 创建实例类型Bridge  
**建议使用模板，能通过提示或注释快速创建Bridge，下面以SingleInstance为例讲解如何新建Bridge类和方法**

1）在工程下选择一个目录->new->MLN->SingleInstance，Java Class Name命名为UDTestBridge，Lua Class Name命名为Toast，添加Bridge方法：   
```java
@LuaBridge
public void toast(String text) {
    // 调用该方法时会弹出吐司
    Toast.makeText(MLSEngine.getContext(), text, Toast.LENGTH_SHORT);
}
```  
2）注册新建的UDTestBridge类，可以在Application中调用如下代码：   
```java
MLSEngine.registerUD(Register.newUDHolderWithLuaClass(UDTestBridge.LUA_CLASS_NAME, UDTestBridge.class, true))
```  
3）在lua中调用桥接的toast方法  
```lua
local obj = Toast()
window:onClick(function ()
    obj:toast("新建bridge")
end)
```  
4）查看结果，调用toast方法后，点击屏幕会弹出吐司："新建bridge"  

⚠️MLN模板中Enum、Userdata、Static Bridge、SingleInstance、LuaView五种类型的注册方式在模板顶部注释里有说明，可在Application中onCreate方法里注册，参考代码如下图所示。  
![](https://s.momocdn.com/w/u/others/custom/20191209/register.png)

## 三、iOS原生Bridge编写  

 