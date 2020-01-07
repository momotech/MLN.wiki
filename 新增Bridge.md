## Bridge分类

根据是否需要创建实例分类（面向对象分类）：  
* 实例类型，需要在业务层创建对象，Lua可GC，虚拟机销毁时释放所有未释放的实例
* 静态类型，和原生静态方法类似，不需要创建对象，和虚拟机共存亡
* 枚举类型，主要是字符串或数字枚举   
 
根据Lua调用方式分类：  
* 实例调用型: object = BridgeName() object:methodName()
* 静态调用型: BridgeName:methodName()
* 枚举调用型: BridgeName.name   

## Android原生Bridge编写  
``` 
Android桥接步骤分三步：
1.新建桥接类
2.编写桥接方法
3.在Application中通过MLSEngine注册
```  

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
4）查看结果，调用toast方法后，点击屏幕会弹出吐司："新建bridge"(创建的应用需要手动获取存储权限)  

⚠️MLN模板中Enum、Userdata、Static Bridge、SingleInstance、LuaView五种类型的注册方式在模板顶部注释里有说明，可在Application中onCreate方法里注册，参考代码如下图所示。    
```java   
MLSEngine.init(this, BuildConfig.DEBUG)
                .setLVConfig(new LVConfigBuilder(this)
                        .setRootDir(SD_CARD_PATH)    //set lua root directory
                        .setImageDir(SD_CARD_PATH + "image")  // set lua picture root directory
                        .setCacheDir(SD_CARD_PATH + "cache")  // set lua cache directory
                        .setGlobalResourceDir(SD_CARD_PATH + "g_res") // set the resource file directory
                        .build())
                .setImageProvider(new GlideImageProvider()) // lua loading image tool, if it is not implemented, the image cannot be displayed
                .registerSingleInsance(new MLSBuilder.SIHolder(UDTestBridge1.LUA_CLASS_NAME, UDTestBridge1.class))
                .registerSingleInsance(new MLSBuilder.SIHolder(UDTestBridge.LUA_CLASS_NAME, UDTestBridge.class))
                .registerConstants(TestEnum.class) // enum in lua
                .registerUD(Register.newUDHolderWithLuaClass(TestUserDataBridge.LUA_CLASS_NAME, TestUserDataBridge.class, true)) // register the Userdata class in lua
                .registerSC(Register.newSHolderWithLuaClass(TestStaticBridge.LUA_CLASS_NAME, TestStaticBridge.class)) // register the static tool class in Lua, that is StaticBridge
                .registerSingleInsance(new MLSBuilder.SIHolder(TestSingleInstance.LUA_CLASS_NAME, TestSingleInstance.class)) // register singleton in lua
                .registerUD(Register.newUDHolder(TestLuaView.LUA_CLASS_NAME, TestLuaView.class, true, TestLuaView.methods)) // LuaView registration method
                .build(true);
```   

## iOS原生Bridge编写   
``` 
iOS桥接步骤分三步：
1.新建桥接类
2.编写桥接方法
3.注册到Instance中
```
⚠️ **！！！Bridge扩展目前不支持Swift，Bridge需要使用Object-C编写。**

## 1. 桥接View
#### 1）新建一个MLNTestView类，继承自MLNView，遵循协议MLNEntityExportProtocol,代码如下
```objc
#import <UIKit/UIKit.h>
#import "MLNEntityExportProtocol.h"
#import "MLNView.h"

NS_ASSUME_NONNULL_BEGIN

@interface MLNTestView : MLNView <MLNEntityExportProtocol>

@end

NS_ASSUME_NONNULL_END
```
#### 2）引入头文件，进行桥接
```objc
#import "MLNTestView.h"
#import "MLNViewExporterMacro.h"
#import "UIView+MLNKit.h"

@interface MLNTestView()
@property (nonatomic, copy) NSString *text;
@end

@implementation MLNTestView

//将虚拟机与注册类绑定
- (instancetype)initWithLuaCore:(MLNLuaCore *)luaCore frame:(CGRect)frame
{
    if (self = [super initWithLuaCore:luaCore frame:frame]) {
    }
    return self;
}

//这是一个测试桥接方法，展示一个Label到TestView上
- (void)lua_showLabel
{
    UILabel *label = [[UILabel alloc] initWithFrame:self.bounds];
    [self addSubview:label];
    label.text = _text;
}

#pragma mark - Export To Lua
/**
 导出View开始
 
 @param CLZ 类名 (例：NSObject)
 */
LUA_EXPORT_VIEW_BEGIN(MLNTestView)
/**
 导出属性方法映射
 
 @param LUA_FUNC Lua中的方法名称
 @param SETTER_NAME 原生View属性的setter方法
 @param GETTER_NAME 原生View属性的getter方法
 @param CLZ 原生类名称
 */
LUA_EXPORT_VIEW_PROPERTY(text, "setText:", "text", MLNTestView)
/**
 导出方法映射
 
 @param LUA_FUNC Lua中的方法名称
 @param SEL_NAME 原生View的对象方法名称
 @param CLZ 原生类名称
 */
LUA_EXPORT_VIEW_METHOD(show, "lua_showLabel", MLNTestView)

/** 
 标记完成View UserData类导出

 @note ⚠️如果需要自定义初始化方法，第一个参数必须是MLNLuaCore。
 @param CLZ 原生类名称
 @param LUA_CLZ Lua中的类名称
 @param HAS_SUPER 是否有父类 (YES/NO)，这是在Lua中的继承关系，并非原生的继承关系
 @param SUPERCLZ 父类的原生类名字，可以没有原生的继承关系。
 @param CONSTRUCTOR_NAME 构造器方法，默认为”initWithLuaCore:“。
**/
LUA_EXPORT_VIEW_END(MLNTestView, TestView, YES, "MLNView", "initWithLuaCore:frame:")
@end

```
#### 3）注册及使用
简单的使用场景，在创建Lua控制器的时候，可以注册一组桥接类
* 新建一个demo.lua文件如下，点击TestView的时候，展示一个Label到视图上
```lua
testView = TestView():marginTop(120):width(300):height(300)
testView:bgColor(Color(211,211,211, 1.0))
testView:text("哈哈哈哈哈")

local text  = testView:text()
print("text:", text)

window:addView(testView)
--点击，展示Label
testView:onClick(function()
    testView:show()
end)
```
* 创建MLN控制器，注册桥接类，push后展示demo
```objc
//  在默认的包含MLNKitInstance的视图控制器中注册桥接类，可通过加载本地lua进行测试
    MLNKitViewController *viewController = [[MLNKitViewController alloc] initWithEntryFilePath:@"demo.lua"];
    [viewController regClasses:@[[MLNTestView class]]];
    [self.navigationController pushViewController:viewController animated:YES];

//or 在热重载控制器中注册桥接类，采用HotReload方式进行测试

    MLNHotReloadViewController *hotVC = [[MLNHotReloadViewController alloc] initWithRegisterClasses:@[[MLNTestView class]] extraInfo:nil navigationBarTransparent:YES];
    [self.navigationController pushViewController:hotVC animated:YES];
```

 