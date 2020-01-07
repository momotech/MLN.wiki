## Bridge types  
Classify bridges according to whether they need to create instances(object-oriented classification):      
* **Instance Bridges:** Creating instance bridges needs to create objects in the business layer, and will release all unreleased instances when the virtual machine is destroyed. In addition, lua can be GC.    
* **Static Bridges:** Static bridges which are similar to native static methods do not need to create objects, and coexist with the virtual machine.     
* **Enumeration Bridges:** Enumeration bridges are mainly strings or numbers.      

Classify bridges according to Lua calling mode:  
* **Instance calling type:** object = BridgeName() object:methodName()  
* **Static calling type:** BridgeName:methodName()  
* **Enumerated calling type:** BridgeName.name    

## 1. Written by Android Native Bridge  
``` 
Android bridging steps are divided into three steps:  
(i) New bridge class  
(ii) Write bridge methods  
(iii) Register in Application via MLSEngine 
```    

### Android Bridge special instructions  
* Static call types can be divided into two types, one is a singleton, and the other is a static method.  
* Singleton: stateful (notify when the virtual machine is destroyed), the call is similar to static type (no need to create an object)  

### 1.1 Import MLN archive  
Extract the [MLN template](https://s.momocdn.com/w/u/others/custom/LuaNative/MLN.zip) and put the MLN folder into the `Android Studio installation directory / Contents / plugins / android / lib / templates`, then to restart Android Studio. In the New option, you will see the MLN option and make the appropriate selections as needed. It is recommended to prefer the construction method with the (Simple) mark. As shown in the figure:   
<p>
    <img src="https://s.momocdn.com/w/u/others/custom/20191209/template.png" width="550"/>
</p>    
 
### 1.2 Create instance bridge     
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

## 2. Written by iOS Native Bridge  
``` 
The iOS bridging stes are divided into three steps:
1. New bridge class   
2. Write bridge methods  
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

// bind the virtual machine to the registration class
- (instancetype)initWithLuaCore:(MLNLuaCore *)luaCore frame:(CGRect)frame
{
    if (self = [super initWithLuaCore:luaCore frame:frame]) {
    }
    return self;
}

//this is a test bridging method, showing a Label to TestView
- (void)lua_showLabel
{
    UILabel *label = [[UILabel alloc] initWithFrame:self.bounds];
    [self addSubview:label];
    label.text = _text;
}

#pragma mark - Export To Lua
/**
 Export View 
 
 @param CLZ 类名 (例：NSObject)
 */
LUA_EXPORT_VIEW_BEGIN(MLNTestView)
/**
 export attribute method mapping
 
 @param LUA_FUNC Methods' names in Lua
 @param SETTER_NAME setter methods for native View properties
 @param GETTER_NAME getter methods for native View properties
 @param CLZ native class name
 */
LUA_EXPORT_VIEW_PROPERTY(text, "setText:", "text", MLNTestView)
/**
 export method mapping
 
 @param LUA_FUNC methods' names in Lua
 @param SEL_NAME object method name of native View
 @param CLZ native class name
 */
LUA_EXPORT_VIEW_METHOD(show, "lua_showLabel", MLNTestView)

/** 
 mark the View UserData class 

 @note ⚠️If a custom initialization method is required, the first parameter must be MLNLuaCore.
 @param CLZ native class name
 @param LUA_CLZ class names in Lua
 @param HAS_SUPER Is there a parent class (YES / NO), this is the inheritance relationship in Lua, not the native inheritance relationship
 @param SUPERCLZ The parent class's native class name can have no native inheritance relationship.
 @param CONSTRUCTOR_NAME Constructor method, default is "initWithLuaCore:".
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