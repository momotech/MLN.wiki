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
```
#### 2.Application中初始化Lua Engine:
