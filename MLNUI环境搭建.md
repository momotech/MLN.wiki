# 概述  

```  
搭建MLNUI开发环境，操作步骤如下：  
1. 安装IDE开发环境，IntelliJ IDEA 、Xcode 、 Android Studio； 
2. 在IDEA中新建 LLua 工程，创建 .llua 文件，打包 LLua工程；
3. 客户端配置打包的 LLua 工程，并加载界面完成通信；
```

## 一、安装IDE  

* ### IntelliJ IDEA 

1. #### 下载IDEA
    [IDEA下载地址](https://www.jetbrains.com/idea/download/other.html)，可选择社区版本，无需注册码，下载安装包后，一路默认安装即可。  

2. #### 安装MMPaas插件(并不是功能全的，过后要更新)  
     [下载MMPaas](https://github.com/momotech/MLN/raw/master/Tools/MMPaas.zip)，依次选择 IntelliJ IDEA -> Preferences -> Plugins -> ⚙ -> Install Plugin from Disk...，选择下载好的MMPaas插件，然后重启Idea即可。 **注：MMPaas插件中已经集成了EmmyLua，如果安装了EmmyLua，需要先将其卸载。** 

    ![](https://s.momocdn.com/w/u/others/custom/meeui/20200424/emmylua1.png)

    ![](https://s.momocdn.com/w/u/others/custom/meeui/20200424/mmpaas.png)

* ### Xcode
    
    可从AppStore中自行下载。

* ### Android Studio  

    [下载地址](https://developer.android.com/studio/?gclid=EAIaIQobChMIoceaiI-q5gIVwWkqCh3nmAMREAAYASAAEgLoYfD_BwE) ，推荐使用3.5版本。  

## 二、新建LLua工程&打包 

* ### 新建LLua工程
1. #### 创建HelloWorld工程
    在Idea中，依次选择 File -> New -> Project，工程类型选择 `LLua` ，点击 `Next`，工程命名为 `HelloWorld`，点击 `Finish`。

    ![](https://s.momocdn.com/w/u/others/custom/meeui/20200424/mlnui1.png)
  
    ![](https://s.momocdn.com/w/u/others/custom/meeui/20200424/mlnui2.png)

2. #### 创建 .llua 文件  
    在 `src` 目录下，右键 -> New -> New LLua File，文件名命名为 `HelloWorld`。
    
    ![](https://s.momocdn.com/w/u/others/custom/meeui/20200424/mlnui3.png)
  
    此时，`src` 目录下会生成`HelloWorld.llua`和对应的`HelloWorld.lua`文件，其中，在`.llua`文件里写声明式布局，`.lua`文件里会生成与声明式布局对应的lua代码。编辑好`HelloWorld.llua`文件后，在模拟器里可以看到效果。

    ![](https://s.momocdn.com/w/u/others/custom/meeui/20200424/mlnui4.png)  

* ### 打包
    打包成功后，会在工程目录中生成对应的`lua`文件和`OC`类及`java`类。

    ![](https://s.momocdn.com/w/u/others/custom/meeui/20200427/mlnui5.png/mlnui5.png)

## 三、客户端实现 

* ### iOS端实现 

1. #### 新建iOS工程
2. #### 配置  
    1）在Podfile中添加 `pod 'MLN','1.0.0.5.beta'`  
    2）将打包生成的`lua`文件和`OC`类(iOSViewModel文件夹下的内容)拖到iOS工程目录中，`Added folders`选择`Greate groups`。
3. #### 加载和通信  
    在ViewController.m中添加如下代码： 
```  objective-c
#import "HELLOWORLDUserData.h"
#import <MLNKit.h>

@interface ViewController ()

@property(nonatomic, strong) HELLOWORLDUserData *model;

@end

- (void)viewDidAppear:(BOOL)animated {
    [super viewDidAppear:animated];
    // 1. 创建一个MLNKitViewController示例
    MLNKitViewController *viewController = [[MLNKitViewController alloc] initWithEntryFilePath:@"HelloWorld.lua"];

    // 2. 创建数据流，并做绑定
    self.model = [[HELLOWORLDUserData alloc] init];
    self.model.title = @"Hello World";
    [viewController bindData:self.model forKey:@"userData"];

    // 3 通过present展示
    [self presentViewController:viewController animated:YES completion:nil];

    // 4. 设置定时器，
    dispatch_after(dispatch_time(DISPATCH_TIME_NOW, (int64_t)(5 * NSEC_PER_SEC)), dispatch_get_main_queue(), ^{
        self.model.title = @"welcome";
    });
}
```  

效果图：  
![](https://s.momocdn.com/w/u/others/custom/mlnui/20200424/mlnui7.gif)  

* ### Android端实现

1. #### 新建Android工程  
2. #### 配置   
1）添加 `mln-plugin-databinding` Gradle依赖  
在项目根目录的 `build.gradle`（注意：不是 `app/build.gradle`) 
``` java  
buildscript {
    buildscript {
        repositories{
	//如无配置maven库添加以下配置
            maven {
                url "http://bjrw-platform-android.dev.bjrw.momo.com:8083/artifactory/momo-dev"
                credentials {
                    username ”用户名“
                    password ”密码“
                }
            }
        }
        dependencies{
            ....
	    //gradle 依赖
            classpath 'com.immomo.mln.plugin:databinding:mm_0.0.1'
        }
    }

}

//如无配置maven库添加以下配置
allprojects {
    repositories {
        maven {
            url "http://bjrw-platform-android.dev.bjrw.momo.com:8083/artifactory/momo-dev"
            credentials {
                  username ”用户名“
                  password ”密码“
            }
        }
    }
}  
```  
   
2）加 `mln-Library` 依赖  
在 `app/build.gradle` 中应用 `mln-plugin-databinding` 插件，并添加mln核心库依赖：  
```java   

....
apply plugin: 'com.immomo.mln.plugin.databinding'

/**
 * 插件应用配置白名单
 * 添加ViewModel所属的包名，以“,”隔开
 * 增加编译速度
 */
DataBindingExt {
    whitelist = ["包名1, 包名2"]
}

dependencies {
 	implementation "com.immomo.mlncore:core:mm_1.5.0_4"
        implementation "com.immomo.mls:mln:mm_1.5.1_5_4"
        debugImplementation "com.immomo.luanative:hotreload:mm_1.0.0_5"
        releaseImplementation"com.immomo.luanative:hotreload_empty:mm_1.0.0_5"
        annotationProcessor "com.immomo.mls:processor:mm_1.0.0_4"
}   
```  

3）在application初始化时初始化 `Lua Engine`  
    新建一个全局类继承Application，并在onCreate中初始化Lua Engine，如下：
``` java  
MLSEngine.init(application, BuildConfig.DEBUG)
                .setLVConfig(new LVConfigBuilder(application)
                        .setSdcardDir(sdcardDir)  //设置sdcard目录
                        .setRootDir(rootDir)    //设置lua根目录
                        .setImageDir(imageDir)  //设置lua图片根目录
                        .setCacheDir(cacheDir)  //设置lua缓存目录
                        .setGlobalResourceDir(gResDir)    //设置资源文件目录
                        .build())
                .setImageProvider(new GlideImageProvider())//lua加载图片工具，不实现的话，图片无法展示
                .build(true);  
```  
注意：
* 需正确配置LVConfig中各目录地址。
* ImageProvider需自行定义图片加载类。

  可执行命令：`git clone https://github.com/momotech/MLN`，参考项目中MLN-Android的`GlideImageProvider`类实现。

* 记得在AndroidManifest.xml中注册该Application。  
  
4）AndroidManifest.xml配置文件中申请权限  
```java     
<uses-permission android:name="android.permission.INTERNET" />
<uses-permission android:name="android.permission.WRITE_EXTERNAL_STORAGE" />
<uses-permission android:name="android.permission.READ_EXTERNAL_STORAGE" />   
```   
注意：运行app时，需要在手机端手动开启存储和相机权限。  
5）将打包生成的`lua`文件放在`assets`文件夹下，将`java`文件放在自定义的`model`目录下  

3. #### 加载和通信

    在Activity、Fragment或任意view中显示LuaView及Databingding使用  
```java
FrameLayout frameLayout = new FrameLayout(this);
setContentView(frameLayout);
instance = new MLSInstance(this, true, true);
instance.setContainer(frameLayout);
InitData initData = new InitData("file://android_asset/layout_HelloWorld.lua"); //MLSBundleUtils.parseFromBundle(bundle);MLSBundleUtils.createBundle(url)
instance.setData(initData);
if (!instance.isValid()) {
   //非法url
}

//Databinding 实例
        MLNBinding binding = new MLNBinding(instance);

        //绑定数据
        final UserDataViewModel viewModel = new UserDataViewModel();
        viewModel.setTitle("Hello World");
        binding.bind("userData",viewModel);

        //监听数据
        viewModel.subscribe("userData.title", new IPropertyCallback() {
            @Override
            public void callBack(Object old, Object news) {
                Log.i("zhangxin", "内容改变了");

            }
        });

        new Handler().postDelayed(new Runnable() {
            @Override
            public void run() {
                viewModel.setTitle("welcome");
            }
        }, 3000);

// instance三个生命周期记得调用:
instance.onResume();
instance.onPause();
instance.onDestroy();
```
注意：
* instance三个生命周期记得调用
* 在InitData初始化中传入lua路径，项目run起来即可展示对应lua界面。  

效果图：  
<p>
    <img src="https://s.momocdn.com/w/u/others/custom/meeui/20200427/2/mlnui8.gif" width="250"/>
</p> 