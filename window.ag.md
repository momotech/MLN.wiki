[点击查看window的Demo](https://github.com/momotech/MLN/wiki/windowDemo.ag)
# 继承关系 
> [window](https://github.com/momotech/MLN/wiki/window.ag) <font color=#FF1493 >extends</font> [View](https://github.com/momotech/MLN/wiki/View.ag) 

# 简介
特定的全局视图变量，作为当前lua界面的根视图

生命周期方法调用顺序为：
	1.onSizeChanged 
	2.onAppear 
	3.onDisappear 
	4.onDestroy
# API
#### [onAppear](https://github.com/momotech/MLN/wiki/window-self-onAppear-function)(function callback)
 设置页面显示时回调

⚠️  建议写在lua代码的最后，这样所有的调用方法都已加载

#### [onDisappear](https://github.com/momotech/MLN/wiki/window-self-onDisappear-function)(function callback)
 设置页面隐藏时回调

⚠️  建议写在lua代码的最后，这样所有的调用方法都已加载

#### [onSizeChanged](https://github.com/momotech/MLN/wiki/window-self-onSizeChanged-function)(function callback)
 设置页面宽或高变化时的回调

#### [onDestroy](https://github.com/momotech/MLN/wiki/window-self-onDestroy-function)(function callback)
 设置页面销毁前的回调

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

#### [setPageColor](https://github.com/momotech/MLN/wiki/window-self-setPageColor-Color)([Color](https://github.com/momotech/MLN/wiki/Color.ag) pageColor)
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

#### [setStatusBarStyle](https://github.com/momotech/MLN/wiki/window-self-setStatusBarStyle-StatusBarStyle)([StatusBarStyle](https://github.com/momotech/MLN/wiki/StatusBarStyle.ag) style)
 设置状态栏样式

⚠️  记得设置后在视图消失时置回设置前的样式

#### [backKeyEnabled](https://github.com/momotech/MLN/wiki/window-self-backKeyEnabled-boolean)([boolean](https://github.com/momotech/MLN/wiki/boolean.ag) isEnable)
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

#### [safeAreaAdapter](https://github.com/momotech/MLN/wiki/window-self-safeAreaAdapter-SafeAreaAdapter)([SafeAreaAdapter](https://github.com/momotech/MLN/wiki/SafeAreaAdapter.ag) adapter)
 安全区域适配器,主要用于自定义安全区域的偏移

#### [statusBarMode](https://github.com/momotech/MLN/wiki/window-StatusMode-statusBarMode)()
 获取状态栏模式

#### [statusBarMode](https://github.com/momotech/MLN/wiki/window-self-statusBarMode-StatusMode)([StatusMode](https://github.com/momotech/MLN/wiki/StatusMode.ag) mode)
 设置状态栏模式

#### [statusBarColor](https://github.com/momotech/MLN/wiki/window-self-statusBarColor-Color)([Color](https://github.com/momotech/MLN/wiki/Color.ag) color)
 设置状态栏颜色

#### [statusBarColor](https://github.com/momotech/MLN/wiki/window-Color-statusBarColor)()
 获取状态栏颜色

#### [keyboardOffset](https://github.com/momotech/MLN/wiki/window-self-keyboardOffset-number)(number offset)
  对window整体上移，让当前焦点的输入框位于键盘上方

#### [watchKeyboard](https://github.com/momotech/MLN/wiki/window-self-watchKeyboard-function)(function callback)
 监听键盘回调，自定义交互

#### [keyboardDismiss](https://github.com/momotech/MLN/wiki/window-self-keyboardDismiss-boolean)([boolean](https://github.com/momotech/MLN/wiki/boolean.ag) auto)
 收起键盘

