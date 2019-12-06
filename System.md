[点击查看System的Demo](https://github.com/momotech/MLN/wiki/SystemDemo.lua)
# 继承关系 
> [System](https://github.com/momotech/MLN/wiki/System) 

# 简介
获取或设置客户端的一些状态

⚠️  这是静态类，不需要实例化
# API
#### [OSVersion](https://github.com/momotech/MLN/wiki/System-string-OSVersion)()
 获取系统版本

#### [AppVersion](https://github.com/momotech/MLN/wiki/System-string-AppVersion)()
 获取App版本字符串

#### [SDKVersion](https://github.com/momotech/MLN/wiki/System-string-SDKVersion)()
 获取SDK版本，和SDKVersionInt对应

#### [SDKVersionInt](https://github.com/momotech/MLN/wiki/System-number-SDKVersionInt)()
 获取sdk版本，和SDKVersion对应

#### [OSVersionInt](https://github.com/momotech/MLN/wiki/System-number-OSVersionInt)()
 获取系统版本，和OSVersion对应，iOS返回大版本数字

#### [iOS](https://github.com/momotech/MLN/wiki/System-boolean-iOS)()
 是否为ios

#### [Android](https://github.com/momotech/MLN/wiki/System-boolean-Android)()
 是否为Android

#### [asyncDoInMain](https://github.com/momotech/MLN/wiki/System-self-asyncDoInMain-function)(function a)
 在主线程下次渲染前执行操作

#### [scale](https://github.com/momotech/MLN/wiki/System-number-scale)()
 获取当前设备的像素缩放比

#### [screenSize](https://github.com/momotech/MLN/wiki/System-Size-screenSize)()
 获取屏幕大小

#### ~~navBarHeight()~~ [❌](https://github.com/momotech/MLN/wiki/System-number-navBarHeight)
 获取导航栏高度
⚠️  废弃，使用[window](window.html)中相关接口

#### ~~stateBarHeight()~~ [❌](https://github.com/momotech/MLN/wiki/System-number-stateBarHeight)
 获取状态栏高度
⚠️  废弃，使用[window](window.html)中相关接口

#### ~~homeIndicatorHeight()~~ [❌](https://github.com/momotech/MLN/wiki/System-number-homeIndicatorHeight)
 获取homeIndicator高度
⚠️  废弃，使用[window](window.html)中相关接口

#### [deviceInfo](https://github.com/momotech/MLN/wiki/System-string-deviceInfo)()
 获取设备信息, 如iPhone10,3

#### ~~tabBarHeight()~~ [❌](https://github.com/momotech/MLN/wiki/System-number-tabBarHeight)
 获取tabBar高度
⚠️  废弃，使用[window](window.html)中相关接口

#### [setTimeOut](https://github.com/momotech/MLN/wiki/System-self-setTimeOut-function-number)(function a, number b)
 延迟执行任务
⚠️  虚拟机和window销毁，就会释放

#### ~~switchFullscreen(boolean a)~~ [❌](https://github.com/momotech/MLN/wiki/System-self-switchFullscreen-boolean)
 Android切换全屏或非全屏
⚠️  废弃，使用[window](window.html)中相关接口

#### [showStatusBar](https://github.com/momotech/MLN/wiki/System-self-showStatusBar)()
 展示状态栏

#### [hideStatusBar](https://github.com/momotech/MLN/wiki/System-self-hideStatusBar)()
 移除状态栏

#### [changeBright](https://github.com/momotech/MLN/wiki/System-self-changeBright-number)(number a)
 设置屏幕亮度，brightness:亮度, 在 1 至 255 之间
@version  1.1.6

#### [getBright](https://github.com/momotech/MLN/wiki/System-number-getBright)()
 获取当前窗口屏幕亮度值，介于 1 至 255 之间
@version  1.1.6

