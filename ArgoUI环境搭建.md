# 概述  

```  
搭建MLNUI开发环境，操作步骤如下：  
1. 安装IDE开发环境，IntelliJ IDEA 、Xcode 、 Android Studio； 
2. 在IDEA中新建 ArgoUI 工程，创建 .Argo 文件，打包 ArgoUI工程；
3. 客户端配置打包的 Argo 工程，并加载界面完成通信；
```

## 一、安装IDE  

* ### IntelliJ IDEA 

1. #### 下载IDEA
    [IDEA下载地址](https://www.jetbrains.com/idea/download/other.html)，下载Version 2020.1版本，可选择社区版本，无需注册码，下载安装包后，一路默认安装即可。  

2. #### 安装MMPaas插件(请下载最新版本的插件包)  
     [下载MMPaas](https://github.com/momotech/MLN/raw/master/Tools/MMPaas.zip)，依次选择 IntelliJ IDEA -> Preferences -> Plugins -> ⚙ -> Install Plugin from Disk...，选择下载好的MMPaas插件，然后重启Idea即可。 **注：MMPaas插件中已经集成了EmmyLua，如果安装了EmmyLua，需要先将其卸载。** 

    ![](https://s.momocdn.com/w/u/others/custom/meeui/20200424/emmylua1.png)

    ![](https://s.momocdn.com/w/u/others/custom/meeui/20200424/mmpaas.png)

* ### Xcode
    
    可从AppStore中自行下载。

* ### Android Studio  

    [下载地址](https://developer.android.com/studio/?gclid=EAIaIQobChMIoceaiI-q5gIVwWkqCh3nmAMREAAYASAAEgLoYfD_BwE) ，推荐使用3.5版本。  

## 二、新建ArgoUI工程&打包 

* ### 新建ArgoUI工程
1. #### 创建HelloWorld工程
    在Idea中，依次选择 File -> New -> Project，工程类型选择 `ArgoUI` ，点击 `Next`，工程命名为 `HelloWorld`，点击 `Finish`。

    ![](https://s.momocdn.com/w/u/others/custom/MLNUI/step1.png)
  
    ![](https://s.momocdn.com/w/u/others/custom/MLNUI/step2.png)

2. #### 创建 .ag 文件  
    在 `src` 目录下，右键 -> New -> New Argo File，文件名命名为 `helloworld`。
    
    ![](https://s.momocdn.com/w/u/others/custom/MLNUI/step3.png)
  
    此时，`src` 目录下会生成`helloworld.ag`和对应的`helloworld.lua`文件，其中，在`.ag`文件里写声明式布局，`.lua`文件里会生成与声明式布局对应的lua代码。编辑好`helloworld.ag`文件后，在模拟器里可以即时查看运行效果。

    ![](https://s.momocdn.com/w/u/others/custom/MLNUI/step4.png)

* ### 打包
    打包成功后，会在打包路径下生成对应的`lua`文件和`OC`类及`java`类。

    ![android打包1](https://s.momocdn.com/w/u/others/custom/MLNUI/step5.png) 

    确认打包前，可根据实际需要选择打包单个文件

    ![android打包2](https://s.momocdn.com/w/u/others/custom/MLNUI/step6.png)  

    查看本地打包的文件

    ![android打包3](https://s.momocdn.com/w/u/others/custom/MLNUI/step7.png) 

    ![ios打包1](https://s.momocdn.com/w/u/others/custom/MLNUI/step8.png)

    ![ios打包2](https://s.momocdn.com/w/u/others/custom/MLNUI/step9.png)



## 三、客户端实现 

* ### iOS端实现 

1. #### 新建iOS工程
2. #### 配置  
    1）在Podfile中添加 `pod 'ArgoUI','0.2.3'`  
    2）将打包生成的`lua`文件和`OC`类(ViewModel文件夹下的内容)拖到iOS工程目录中，`Added folders`选择`Greate groups`。
3. #### 加载和通信  
    在ViewController.m中添加如下代码： 
```  objective-c
#import "UserData.h"
#import <MLNUIKit.h>

@interface ViewController ()

@property(nonatomic, strong) UserData *model;

@end

- (void)viewDidAppear:(BOOL)animated {
    [super viewDidAppear:animated];

    // 1. 创建一个MLNUIViewController示例
    MLNUIViewController *viewController = [[MLNUIViewController alloc] initWithEntryFileName:@"HelloWorld.lua" bundleName:@"HelloWorldMUI"];

    // 2. 创建数据流，并做绑定
    self.model = [[UserData alloc] init];
    self.model.title = @"Hello World";
    [viewController bindData:self.model forKey:@"userData"];

    // 3.添加到指定的控制器上.
    [viewController mlnui_addToSuperViewController:self frame:self.view.bounds];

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
1）加 `mln-Library` 依赖  
在 `app/build.gradle` 添加mln核心库依赖：  
```java   
dependencies {
    implementation "com.google.protobuf:protobuf-lite:3.0.1"
    implementation "com.immomo.mlncore:core:1.2.0"
    implementation "com.immomo.mls:mln:1.2.0"
    implementation "com.immomo.mmui:mmui:1.0.0"
    debugImplementation "com.immomo.luanative:hotreload:1.2.0"
    releaseImplementation "com.immomo.luanative:hotreload_empty:1.2.0"
    annotationProcessor "com.immomo.mls:processor:1.1.0"
    implementation 'com.google.android.material:material:1.2.0'
}   
```  
 

2）在application初始化时初始化 `Lua Engine`  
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

MMUIEngine.init(getApplicationContext());
MMUIEngine.preInit(1);
```  
注意：
* 需正确配置LVConfig中各目录地址。
* ImageProvider需自行定义图片加载类。

  可执行命令：`git clone https://github.com/momotech/MLN`，参考项目中MLN-Android的`GlideImageProvider`类实现。

* 记得在AndroidManifest.xml中注册该Application。  
  
3）AndroidManifest.xml配置文件中申请权限  
```java     
<uses-permission android:name="android.permission.INTERNET" />
<uses-permission android:name="android.permission.WRITE_EXTERNAL_STORAGE" />
<uses-permission android:name="android.permission.READ_EXTERNAL_STORAGE" />   
```   
注意：运行app时，需要在手机端手动开启存储和相机权限。  
4）将打包生成的`lua`文件放在`assets`文件夹下，将`java`文件放在自定义的`model`目录下  

3. #### 加载和通信

    在Activity、Fragment或任意view中显示LuaView及Databingding使用  
```java
    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        FrameLayout frameLayout = new FrameLayout(this);
        setContentView(frameLayout);

        instance = new MMUIInstance(this, true, true);
        instance.setContainer(frameLayout);

        InitData initData = new InitData("file://android_asset/layout_HelloWorld.lua");
        instance.setData(initData);
        if (!instance.isValid()) {
            //非法url
        }

        //Databinding 实例
        MMUIBinding binding = new MMUIBinding(instance);

        //绑定数据
        final UserDataViewModel viewModel = new UserDataViewModel();
        viewModel.setTitle("Hello World");
        binding.bind("userData", viewModel);

        //监听数据
        viewModel.watch(this, "title", new IPropertyCallback() {
            @Override
            public void callBack(Object old, Object news) {
                Log.i("viewModel", "内容改变了" + old + "，" + news);
            }
        });

        new Handler().postDelayed(new Runnable() {
            @Override
            public void run() {
                viewModel.setTitle("welcome");
            }
        }, 3000);
    }

    @Override
    protected void onResume() {
        super.onResume();
        instance.onResume();
    }

    @Override
    protected void onPause() {
        super.onPause();
        instance.onPause();
    }

    @Override
    protected void onDestroy() {
        super.onDestroy();
        instance.onDestroy();
    }

    @Override
    protected void onActivityResult(int requestCode, int resultCode, Intent data) {
        if (instance.onActivityResult(requestCode, resultCode, data))
            return;
        super.onActivityResult(requestCode, resultCode, data);
    }
```
注意：
* instance三个生命周期记得调用
* 在InitData初始化中传入lua路径，项目run起来即可展示对应lua界面。  

效果图：  
<p>
    <img src="https://s.momocdn.com/w/u/others/custom/meeui/20200427/2/mlnui8.gif" width="250"/>
</p> 