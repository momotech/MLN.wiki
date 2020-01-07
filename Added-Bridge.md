## Bridge classification  
classify based on whether you need to create a instance(object-oriented classification):   
* Instance type, need to create objects in the business layer, Lua can be GC, release all unreleased instances when the virtual machine is destroyed  
* Static types, similar to native static methods, do not need to create objects, and coexist with the virtual machine  
* Enumeration type, mainly string or number enumeration  

Classification according to Lua calling mode:  
* Instance calling type: object = BridgeName() object:methodName()  
* Static calling type: BridgeName:methodName()  
* Enumerated calling type: BridgeName.name    

## 1. Written by Android Native Bridge  
``` 
Android bridging steps are divided into three steps:  
(i) New bridge class  
(ii) Writing bridge methods  
(iii) Register in Application via MLSEngine 
```    

### Android Bridge special instructions  
* Static call types can be divided into two types, one is a singleton, and the other is a static method.  
* Singleton: stateful (notify when the virtual machine is destroyed), the call is similar to static type (no need to create an object)  

### 1.1 Import MLN archive  
Put the decompressed MLN template MLN folder into the `Android Studio installation directory / Contents / plugins / android / lib / templates`, restart Android Studio. In the New option, you will see the MLN option and make the appropriate selections as needed. It is recommended to prefer the construction method with the (Simple) mark. As shown in the figure:   
<p>
    <img src="https://s.momocdn.com/w/u/others/custom/20191209/template.png" width="550"/>
</p>    
 
### 1.2 Create instance type Bridge     
It is recommended to use a template to quickly create a bridge through prompts or comments. The following uses SingleInstance as an example to explain how to create a new Bridge class and method.  

(i) Select a directory under the project, and right-click to create a new SingleInstance class. The Java Class Name is named UDTestBridge and the Lua Class Name is named Toast. The method for adding a Bridge is as follows:  
```java
@LuaBridge
// Toast will pop up when calling this method
public void toast(String text) {
    Toast.makeText(MLSEngine.getContext(), text, Toast.LENGTH_SHORT);
}
```   
(ii) Register new UDTestBridge class, you can call the following code in the Application.  
```java
MLSEngine.registerUD(Register.newUDHolderWithLuaClass(UDTestBridge.LUA_CLASS_NAME, UDTestBridge.class, true))
```    
(iii) Call bridging method in lua in toast.  
```lua
local obj = Toast()
window:onClick(function ()
    obj:toast("new bridge")
end)
```   
(iv) View the results. After calling the toast method, tap the screen and the toast will pop up: "new bridge" (created applications need to manually obtain storage permissions).  
⚠️The five types of registration methods of Enum, Userdata, Static Bridge, SingleInstance, and LuaView in the MLN template are explained in the comment at the top of the template and they can be registered in the onCreate method of Application. The reference code is shown in the following figure.  
![](https://s.momocdn.com/w/u/others/custom/20191210/template.png)  

## 2. Written by iOS Native Bridge  
``` 
The iOS bridging step is divided into three steps:
1. New bridge class   
2. Writing bridge methods  
3. Register to Instance  
```  
⚠️ **！！！The Bridge extension does not currently support Swift. Bridge needs to be written in Object-C.**  
### 2.1 Bridge View  
(i) Create a new MLNTestView class, inheriting from MLNView, following the protocol MLNEntityExportProtocol, and the code is as follows.  
```objc
#import <UIKit/UIKit.h>
#import "MLNEntityExportProtocol.h"
#import "MLNView.h"

NS_ASSUME_NONNULL_BEGIN

@interface MLNTestView : MLNView <MLNEntityExportProtocol>

@end

NS_ASSUME_NONNULL_END
```  
(ii) Introduce header files for bridging  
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
(iii) Registration and use  
Simple usage scenario, when creating a Lua controller, you can register a set of bridge classes.  
* Create a new demo.lua file as follows. When you click TestView, a Label is displayed on the view.  
```lua
testView = TestView():marginTop(120):width(300):height(300)
testView:bgColor(Color(211,211,211, 1.0))
testView:text("Hahahahaha")

local text  = testView:text()
print("text:", text)

window:addView(testView)
--click to display Label
testView:onClick(function()
    testView:show()
end)
```  
* Create the MLN controller, register the bridge class, and display the demo after push.  
```objc
//  register the bridge class in the default view controller containing MLNKitInstance, which can be tested by loading the local lua
    MLNKitViewController *viewController = [[MLNKitViewController alloc] initWithEntryFilePath:@"demo.lua"];
    [viewController regClasses:@[[MLNTestView class]]];
    [self.navigationController pushViewController:viewController animated:YES];

//or register the bridge class in the hot reload controller and test it with HotReload

    MLNHotReloadViewController *hotVC = [[MLNHotReloadViewController alloc] initWithRegisterClasses:@[[MLNTestView class]] extraInfo:nil navigationBarTransparent:YES];
    [self.navigationController pushViewController:hotVC animated:YES];
```