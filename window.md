[点击查看window的Demo](https://github.com/momotech/MLN/wiki/windowDemo.lua)
# 继承关系 
> [window](https://github.com/momotech/MLN/wiki/window) <font color=#FF1493 >extends</font> [View](https://github.com/momotech/MLN/wiki/View) 

# 简介
特定的全局视图变量，作为当前lua界面的根视图

在单个lua虚拟机中全局唯一，作为根布局，用来承载所有的子视图。
window的生命周期方法调用顺序为：
	1.sizeChanged 
	2.viewAppear 
	3.viewDisappear 
	4.onDestroy

⚠️  不可修改该全局视图变量。<br>⚠️由于Android布局系统原因，建议不要使用绝对值进行相关布局，而使用相对布局（Match Parent, Wrap Content, margin, Gravity）。大多数情况下，需要使用绝对值的布局可以被相对布局代替，比如需要在距离屏幕底部100的位置有个按钮，可使用：Gravity.Bottom加marginBottom来实现。
如果一定需要获取屏幕高度，并根据此高度布局，使用window:height()获取高度，并监听window:sizeChanged(function)，在屏幕尺寸改变时，改变相应视图
# API
#### [getExtra](https://github.com/momotech/MLN/wiki/window-Map-getExtra)()
 获取在原生业务中为lua设置的拓展参数

#### [getLuaVersion](https://github.com/momotech/MLN/wiki/window-string-getLuaVersion)()
 获取当前加载的lua业务的版本号，版本号0为预埋包

⚠️  需要在加载lua处去给window赋值，调用instance的setLuaVersion方法赋值。

#### [getLuaSource](https://github.com/momotech/MLN/wiki/window-string-getLuaSource)()
 获取当前加载的lua文件来源

#### [keyboardShowing](https://github.com/momotech/MLN/wiki/window-self-keyboardShowing-function)(function callback)
 设置监听键盘的展示和隐藏

#### [i_keyBoardFrameChangeCallback](https://github.com/momotech/MLN/wiki/window-self-i_keyBoardFrameChangeCallback-function)(function callback)
 键盘frame改变回调

⚠️  ios支持，android空实现

#### [setPageColor](https://github.com/momotech/MLN/wiki/window-self-setPageColor-Color)([Color](https://github.com/momotech/MLN/wiki/Color) pageColor)
 设置window的背景颜色

#### [statusBarHeight](https://github.com/momotech/MLN/wiki/window-number-statusBarHeight)()
 获取电池栏（状态栏）高度

⚠️  建议在非全屏，即展示状态栏的情况下使用，否则会返回0

#### [navBarHeight](https://github.com/momotech/MLN/wiki/window-number-navBarHeight)()
 获取导航条高度

#### [tabBarHeight](https://github.com/momotech/MLN/wiki/window-number-tabBarHeight)()
 获取tab bar高度

⚠️  在Android和iOS两端是不一样的

#### [homeBarHeight](https://github.com/momotech/MLN/wiki/window-number-homeBarHeight)()
 获取home虚拟按键高度

⚠️  建议在非全屏，即有虚拟按键时，使用该方法最为准确

#### [backKeyPressed](https://github.com/momotech/MLN/wiki/window-self-backKeyPressed-function)(function callback)
 设置返回键监听方法

⚠️  仅Android有效，IOS空实现 
 安卓原生端需要做如下处理：
  1) Activity或ViewGroup中此方法可生效，Fragment中暂时还不会生效; 
  2) 在显示LuaView的Activity中 dispatchKeyEvent() 方法添加如下代码：
  ``` 
  if (event.getKeyCode() == KeyEvent.KEYCODE_BACK && event.getAction() != KeyEvent.ACTION_UP) { MLSInstance.dispatchKeyEvent(event);}
 ```

#### [getStatusBarStyle](https://github.com/momotech/MLN/wiki/window-StatusBarStyle-getStatusBarStyle)()
 获取状态栏颜色样式

#### [setStatusBarStyle](https://github.com/momotech/MLN/wiki/window-self-setStatusBarStyle-StatusBarStyle)([StatusBarStyle](https://github.com/momotech/MLN/wiki/StatusBarStyle) style)
 设置状态栏样式

⚠️  记得设置后在视图消失时置回设置前的样式

#### [backKeyEnabled](https://github.com/momotech/MLN/wiki/window-self-backKeyEnabled-boolean)([boolean](https://github.com/momotech/MLN/wiki/boolean) isEnable)
 是否执行返回到上一个页面的操作，默认值为true，当不传递参数时，是获取是否可以执行返回键操作的boolean值

⚠️  安卓支持，ios空实现

#### [safeArea](https://github.com/momotech/MLN/wiki/window-self-safeArea-number)(number safeArea)
 设置安全区域

#### [safeAreaInsetsTop](https://github.com/momotech/MLN/wiki/window-number-safeAreaInsetsTop)()
 获取顶部安全填充距离

#### [safeAreaInsetsBottom](https://github.com/momotech/MLN/wiki/window-number-safeAreaInsetsBottom)()
 获取底部安全填充距离

#### [safeAreaInsetsLeft](https://github.com/momotech/MLN/wiki/window-number-safeAreaInsetsLeft)()
 获取左侧全填充距离

#### [safeAreaInsetsRight](https://github.com/momotech/MLN/wiki/window-number-safeAreaInsetsRight)()
 获取右侧安全填充距离

#### [safeAreaAdapter](https://github.com/momotech/MLN/wiki/window-self-safeAreaAdapter-SafeAreaAdapter)([SafeAreaAdapter](https://github.com/momotech/MLN/wiki/SafeAreaAdapter) adapter)
 安全区域适配器,主要用于自定义安全区域的偏移

#### [statusBarMode](https://github.com/momotech/MLN/wiki/window-StatusMode-statusBarMode)()
 获取状态栏模式

#### [statusBarMode](https://github.com/momotech/MLN/wiki/window-self-statusBarMode-StatusMode)([StatusMode](https://github.com/momotech/MLN/wiki/StatusMode) mode)
 设置状态栏模式

#### [statusBarColor](https://github.com/momotech/MLN/wiki/window-self-statusBarColor-Color)([Color](https://github.com/momotech/MLN/wiki/Color) color)
 设置状态栏颜色

#### [statusBarColor](https://github.com/momotech/MLN/wiki/window-Color-statusBarColor)()
 获取状态栏颜色

