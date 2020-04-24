# 概述  

```  
搭建MeeUI开发环境，操作步骤如下：  
1. 安装IDE开发环境，包括 IntelliJ IDEA 和 Xcode； 
2. 在IDEA中新建工程，创建 .llua 文件并编写代码；
3. 打包 llua 工程；
4. 客户端配置打包的 llua 工程，并加载界面完成通信；
```

## 一、安装IDE  

#### 1.1 IntelliJ IDEA

1. 下载IDEA，[IDEA下载地址](https://www.jetbrains.com/idea/download/other.html)，可选择社区版本，无需注册码，下载安装包后，一路默认安装即可。  
2. 安装EmmyLua插件(该步骤可能要省略，MMPaas里集成了EmmyLua)   
[EmmyLua下载地址](https://plugins.jetbrains.com/plugin/9768-emmylua/versions)，依次选择 IntelliJ IDEA -> Preferences -> Plugins -> ⚙ -> Install Plugin from Disk...，选择下载好的EmmyLua，然后重启Idea即可。  
![](https://s.momocdn.com/w/u/others/custom/meeui/20200424/emmylua1.png) 
![](http://cdnst.momocdn.com/w/u/others/custom/meeui/20200424/emmylua2.png)
3. 安装MMPaas插件
[下载MMPaas]()，依次选择 IntelliJ IDEA -> Preferences -> Plugins -> ⚙ -> Install Plugin from Disk...，选择下载好的MMPaas插件，然后重启Idea即可。  
![](https://s.momocdn.com/w/u/others/custom/meeui/20200424/emmylua1.png)  
![](https://s.momocdn.com/w/u/others/custom/meeui/20200424/mmpaas.png)

#### 1.2 Xcode

可从AppStore中自行下载。  

## 二、新建LLua工程 
 
1. 在Idea中，依次选择 File -> New -> Project，工程类型选择 `LLua` ，点击 `Next`，工程命名为 `HelloWorld`，点击 `Finish`。  
![](https://s.momocdn.com/w/u/others/custom/meeui/20200424/mlnui1.png)  
![](https://s.momocdn.com/w/u/others/custom/meeui/20200424/mlnui2.png)

2. 创建 .llua 文件  
在 `src` 目录下，右键 -> New -> New LLua File，文件名命名为 `HelloWorld`。
![](https://s.momocdn.com/w/u/others/custom/meeui/20200424/mlnui3.png)  
此时，`src` 目录下会生成`HelloWorld.llua`和对应的`HelloWorld.lua`文件，其中，在`.llua`文件里写声明式布局，`.lua`文件里会生成与声明式布局对应的lua代码。编辑好`HelloWorld.llua`文件后，在模拟器里可以看到效果。  
![](https://s.momocdn.com/w/u/others/custom/meeui/20200424/mlnui4.png)  

## 三、打包 `LLua` 工程  
打包成功后，会在工程目录中生成对应的`lua`文件和`OC`类。  
![](https://s.momocdn.com/w/u/others/custom/meeui/20200424/mlnui5.png)

## 四、客户端工程配置  

1. 在Xcode中新建iOS工程
2. 配置  
1）在Podfile中添加 `pod 'MLN','1.0.0.5.beta'`
2）将第三步生成的`lua`文件和`OC`类拖到iOS工程目录中，`Added folders`选择`Greate groups`。

## 五、客户端加载和通信  
在ViewController.m中添加如下代码： 
```  objective-c

```

## iOS接入
#### 接入SDK
- pod配置：
```
pod 'MLN','1.0.0.5.beta'
```

- 在`IDEA`中新建一个`llua`文件，假设文件名是`HelloWorld.llua`

```lua
-- HelloWorld.llua

model(userData)

---
--- UI
ui = {
    --- layout views
    Label(userData.title)
    .gravity(Gravity.CENTER)
    .fontSize(40)
}

---
--- preview
function preview()
    userData.title = "hello world"
end
```

- 使用`MMPaaS`插件的打包功能可以生成对应的`lua`文件及`OC`类，将`lua`文件和`OC`类导入到工程里。假设`lua`文件名是`layout_HelloWorld.lua`, `OC`类名是`MLNUIHelloWorldUserData`

客户端代码如下：
``` objective-c
// 1. 创建一个MLNKitViewController示例
MLNKitViewController *viewController = [[MLNKitViewController alloc] initWithEntryFilePath:@"layout_HelloWorld.lua"];
// 2. 创建数据流，并做绑定
self.model = [[MLNUIHelloWorldUserData alloc] init];
self.model.title = @"Hello World";
[viewController bindData:self.model forKey:@"userData"];

// 3.1 通过push展示
[self.navigationController pushViewController:viewController animated:YES];

// 3.2 或者作为childViewController展示
[viewController mln_addToSuperViewController:self frame:self.view.bounds];
```

#### 接入热重载
[接入方法](https://github.com/momotech/MLN/wiki/sdk接入#接入热重载)
