## Android接入
#### 1. gradle配置如下：
```
    // 核心库
    implementation "com.immomo.mlncore:core:1.0.0"
    // view、工具桥接库
    implementation "com.immomo.mls:mln:1.0.0"
    // 代码生成库
    annotationProcessor "com.immomo.mls:processor:1.0.0"
    // 热重载，配合IDEA插件使用
    debugImplementation "com.immomo.luanative:hotreload:1.0.0"
    releaseImplementation "com.immomo.luanative:hotreload_empty:1.0.0"
    // 配合热重载使用
    debugImplementation "com.google.protobuf:protobuf-lite:3.0.1"
```
#### 2.Application中初始化Lua Engine:
```
MLSEngine.init(application, BuildConfig.DEBUG)
                .setLVConfig(new LVConfigBuilder(application)
                        .setRootDir(rootDir)    //设置lua根目录
                        .setImageDir(imageDir)  //设置lua图片根目录
                        .setCacheDir(cacheDir)  //设置lua缓存目录
                        .setGlobalResourceDir(g_res)    //设置资源文件目录
                        .build())
                .setImageProvider(new GlideImageProvider())//lua加载图片工具，不实现的话，图片无法展示
                .build(true);
```
注意：
* 需正确配置LVConfig中各目录地址
* ImageProvider需自行定义图片加载类，可参考开源项目中MLN-Android的`GlideImageProvider`类实现。
#### 3.在Activity、Fragment或任意view中显示LuaView:
```
FrameLayout frameLayout = new FrameLayout(this);
setContentView(frameLayout);
instance = new MLSInstance(this);
instance.setContainer(frameLayout);
InitData initData = new InitData("file://android_asset/demo.zip"); //MLSBundleUtils.parseFromBundle(bundle); MLSBundleUtils.createBundle(url)
instance.setData(initData);
if (!instance.isValid()) {
   //非法url
}
```
注意：
* 可将写好的lua文件压缩为zip格式，添加到assets目录下，按照上述写