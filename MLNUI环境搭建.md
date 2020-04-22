## iOS接入
#### 接入SDK
- pod配置：
```
pod 'MLN','1.0.0.5.beta'
```
- 将`MMPaaS`插件生成的`lua`文件导入到工程里。假设文件名是`layout_DataBindView.lua`,位置在`inner_demo.bundle `里.
客户端代码如下：
``` c++
    // 1. 创建一个MLNKitViewController示例
        NSString *demoName = @"layout_DataBindView.lua";
        MLNKitViewController *viewController = [[MLNKitViewController alloc] initWithEntryFilePath:demoName];
        MLNLuaBundle *bundle = [MLNLuaBundle mainBundleWithPath:@"inner_demo.bundle"];
        [viewController changeCurrentBundle:bundle];
        
    // 2. 创建数据流，并做绑定
        self.model = [MLNDataBindModel testModel];
        [viewController bindData:self.model forKey:@"userData"];

    // 3.1 通过push展示
        [self.navigationController pushViewController:viewController animated:YES];
    
    // 3.2 或者作为childViewController展示
        [viewController mln_addToSuperViewController:self frame:self.view.bounds];
```
