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
    [IDEA下载Version 2020.1版本](https://www.jetbrains.com/idea/download/other.html)，其他版本可能存在适配问题，可选择社区版本，无需注册码，下载安装包后，一路默认安装即可。  

2. #### 安装MMPaas插件(请下载最新版本的插件包)  
     [下载MMPaas](https://github.com/momotech/MLN/raw/master/Tools/MMPaas.zip)，依次选择 IntelliJ IDEA -> Preferences -> Plugins -> ⚙ -> Install Plugin from Disk...，选择下载好的MMPaas插件，然后重启Idea即可。 

     **⚠️注：MMPaas插件中已经集成了EmmyLua，如果安装了EmmyLua或Lua插件，需要先将其卸载。(若已产生冲突，可进入`/Users/XXX/Library/Application Support/JetBrains/IdeaIC2020.1/plugins`目录下删除EmmyLua或Lua插件相关，重启Idea即可。)** 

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

    <img src="https://s.momocdn.com/w/u/others/custom/MLNUI/step1.png" width=800 />
  
    <img src="https://s.momocdn.com/w/u/others/custom/MLNUI/step2.png" width=800 />

2. #### 创建 .ag 文件  
    在 `src` 目录下，右键 -> New -> New Argo File，文件名命名为 `helloworld`。
    
    <img src="https://s.momocdn.com/w/u/others/custom/MLNUI/step3.png" width=800 />

    此时，`src` 目录下会生成`helloworld.ag`和对应的`helloworld.lua`文件，其中，在`.ag`文件里写声明式布局，`.lua`文件里会生成与声明式布局对应的lua代码。编辑好`helloworld.ag`文件后，在模拟器里可以即时查看运行效果。

    <img src="https://s.momocdn.com/w/u/others/custom/MLNUI/(效果)step4.png" width=800 />

* ### 打包
    这里以[ScoreList.ag](https://github.com/momotech/MLN/wiki/ScoreList.ag)文件对打包流程进行举例。
    打包成功后，会在工程目录下生成output包，包目录下有对应的`lua`文件和`OC`类及`java`类。

    <img src="https://s.momocdn.com/w/u/others/custom/wiki/packet_android(1).png" width=800 />

    确认打包前，需要选择将要打包的`ag`文件

    <img src="https://s.momocdn.com/w/u/others/custom/wiki/packet_android(2).png" width=800 /> 

    查看打包生成的文件

    <img src="https://s.momocdn.com/w/u/others/custom/wiki/packet_android(3).png" width=800 />

    `ios`平台打包流程和`android`相同

    <img src="https://s.momocdn.com/w/u/others/custom/wiki/packet_ios(1).png" width=800 />

    <img src="https://s.momocdn.com/w/u/others/custom/wiki/packet_ios(2).png" width=800 />


## 三、客户端实现 

* ### iOS端实现 

1. #### 新建iOS工程
2. #### 配置  
    1. 在`Podfile`中添加 `pod 'ArgoUI','0.3.4'`  

    ⚠️注意：若出现如下图`algorithm file not found`报错信息，需将`Podfile`中`use_frameworks`此行注释掉。    
    
    <img src="https://s.momocdn.com/w/u/others/custom/MLNUI/ios2.png" width=800 />
    <img src="https://s.momocdn.com/w/u/others/custom/MLNUI/ios1.png" width=500 />

    2. 将打包生成的`lua`文件和`OC`类(ViewModel文件夹下的内容)拖到iOS工程目录中，`Added folders`选择`Greate groups`。
3. #### 加载和通信  
1） 在`ViewController.m`中添加如下代码： 
```  objective-c
#import "UserDataModel.h"

- (void)viewDidAppear:(BOOL)animated {
    [super viewDidAppear:animated];

    // 1. 创建一个ArgoViewController示例
    ArgoViewController *viewController = [[ArgoViewController alloc] initWithModelClass:[UserDataModel class]];
    
    // 2. 创建数据流，并做绑定。提供defaultUserData方法，将argo源文件中的preview数据作为初始数据，即手动装配
    UserData *model = [UserData defaultUserData];
    [viewController bindData:model];

    // 3.添加到指定的控制器上.
    [viewController argo_addToSuperViewController:self frame:self.view.bounds];

    // 4. 设置定时器，
    dispatch_after(dispatch_time(DISPATCH_TIME_NOW, (int64_t)(5 * NSEC_PER_SEC)), dispatch_get_main_queue(), ^{
        model.title = @"welcome";
    });
}

```  

2）效果图 
 
![](https://s.momocdn.com/w/u/others/custom/mlnui/20200424/mlnui7.gif)  

3）`debug`调试

   在`MDVChatMovieSearchPageModel.m`文件中找到`-(BOOL)argo_compareKeyPath`方法，修改返回值为`YES`，表示打开测试”开关“，当服务器找不到我们所需要的数据资源时，可通过打印日志来进行提示，便于代码调试。默认值`NO`表示不会打印。

<img src="https://s.momocdn.com/w/u/others/custom/wiki/debug_ios(1).png" width=800 />

<img src="https://s.momocdn.com/w/u/others/custom/wiki/debug_ios(2).png" width=800 />
    


* ### Android端实现

1. #### 新建Android工程  
2. #### 配置   
1）配置maven库及核心依赖库       
在 工程根目录的下`build.gradle`文件中 添加maven库地址及版本号：  
```java   
//内部配置陌陌maven库
maven {
            url "http://bjrw-platform-android.dev.bjrw.momo.com:8083/artifactory/momo-dev"
            credentials {
                username ""
                password ""
            }
        }

allprojects {
    repositories {
        maven {
            url getProperty('apppkg.artifactory.url')
            credentials {
                username NEXUS_USERNAME
                password NEXUS_PASSWORD
            }
        }
    }

    ext {
        lua_debug = false
        implementation_debug = true

        compileSdkVersion = 28
        buildToolsVersion = "28.0.3"
        minSdkVersion = 19
        targetSdkVersion = 26
        androidxVersion = "1.1.0-alpha01"
        protobufVersion = '3.0.1'

        broadcastchannel = '0.3.20190811.1450'

        mlnCoreVersion = 'mmui_1.0.0_alpha10101'
        mlnsVersion = 'mmui_1.0.0_alpha10101'
        processorVersion = 'mm_1.0.2'
        annotationVersion = 'mm_1.0.0'
        hotreloadVersion = 'mmui_1.0.0_b1'
        mmuiVersion = 'mmui_1.0.0_alpha10101'
        yogaVersion = 'mmui_1.0.0_alpha08311'
    }
}

//在 `app/build.gradle`文件中 添加核心依赖库： 
dependencies {
    implementation 'androidx.legacy:legacy-support-v4:1.0.0'
    implementation 'com.google.android.material:material:1.2.0'
    implementation "com.immomo.broadcastchannel:broadcastchannel:$broadcastchannel"
    implementation "com.immomo.mlncore:core:$mlnCoreVersion"
    implementation "com.immomo.mls:mln:$mlnsVersion"
    implementation "com.immomo.mmui:mmui:$mmuiVersion"
    debugImplementation "com.immomo.luanative:hotreload:$hotreloadVersion"
    releaseImplementation "com.immomo.luanative:hotreload_empty:$hotreloadVersion"
    annotationProcessor "com.immomo.mls:processor:$processorVersion"
    implementation "com.google.protobuf:protobuf-lite:$protobufVersion"
    //implementation 'com.github.bumptech.glide:glide:4.6.1' //图片加载等根据需求自行添加
}   
```  
 

2）application初始化 
    新建一个全局类继承Application，并在onCreate中初始化Argo Engine，如下：
``` java  
//初始化
ArgoEngine.init(getApplicationContext());

//lua加载图片工具，根据需要自行添加
ArgoEngine.setImageProvider(new GlideImageProvider()); 
```  
注意：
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
        //声明对象
        argo = new Argo(this);
        //是否打开debug按钮
        argo.showDebugButton(true);
        //ViewModel绑定，提供defaultUserData方法，将argo源文件中的preview数据作为初始数据,即手动装配
        UserDataViewModel viewModel = UserDataViewModel.defaultUserData();
        argo.bind(viewModel);
    }

    @Override
    protected void onPause() {
        super.onPause();
        argo.onPause(); 
    }

    @Override
    protected void onResume() {
        super.onResume();
        argo.onResume(); 
    }

    @Override
    protected void onDestroy() {
        super.onDestroy();
        argo.onDestroy(); 
    }

    @Override
    protected void onActivityResult(int requestCode, int resultCode, Intent data) {
        if (argo.onActivityResult(requestCode, resultCode, data))
            return;
        super.onActivityResult(requestCode, resultCode, data);
    }

```
注意：
* 三个生命周期记得调用argo相关方法。
* argo.bind会自动加载打包的入口文件，项目run起来即可展示对应lua界面。  

效果图：  
<p>
    <img src="https://s.momocdn.com/w/u/others/custom/meeui/20200427/2/mlnui8.gif" width="250"/>
</p> 

* ### 注意事项