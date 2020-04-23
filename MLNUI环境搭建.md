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

- 使用`MMPaaS`插件的打包功能可以生成对应的`lua`文件及`OC`类，将`lua`文件和`OC`类导入到工程里。假设`lua`文件名是`layout_HelloWorld.lua`,导入到工程的`inner_demo.bundle`里。 `OC`类名是`MLNUIHelloWorldUserData`

客户端代码如下：
``` objective-c
// 1. 创建一个MLNKitViewController示例
MLNKitViewController *viewController = [[MLNKitViewController alloc] initWithEntryFilePath:@"layout_HelloWorld.lua"];
MLNLuaBundle *bundle = [MLNLuaBundle mainBundleWithPath:@"inner_demo.bundle"];
[viewController changeCurrentBundle:bundle];
    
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
