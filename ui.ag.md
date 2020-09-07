# 继承关系 
> [ui](https://github.com/momotech/MLN/wiki/ui.ag) 

# 简介
<# nil #>

生命周期方法调用顺序为：
	1.onSizeChanged 
	2.onAppear 
	3.onDisappear 
	4.onDestroy
# API
#### [onAppear](https://github.com/momotech/MLN/wiki/ui-self-onAppear-function)(function callback)
 设置页面显示时回调

⚠️  建议写在lua代码的最后，这样所有的调用方法都已加载

#### [onDisappear](https://github.com/momotech/MLN/wiki/ui-self-onDisappear-function)(function callback)
 设置页面隐藏时回调

⚠️  建议写在lua代码的最后，这样所有的调用方法都已加载

#### [onSizeChanged](https://github.com/momotech/MLN/wiki/ui-self-onSizeChanged-function)(function callback)
 设置页面宽或高变化时的回调

#### [onDestroy](https://github.com/momotech/MLN/wiki/ui-self-onDestroy-function)(function callback)
 设置页面销毁前的回调

#### [safeArea](https://github.com/momotech/MLN/wiki/ui-self-safeArea-number)(number safeArea)
 设置安全区域

#### [keyboardOffset](https://github.com/momotech/MLN/wiki/ui-self-keyboardOffset-number)(number offset)
  对window整体上移，让当前焦点的输入框位于键盘上方

#### [watchKeyboard](https://github.com/momotech/MLN/wiki/ui-self-watchKeyboard-function)(function callback)
 监听键盘回调，自定义交互

#### [keyboardDismiss](https://github.com/momotech/MLN/wiki/ui-self-keyboardDismiss-boolean)([boolean](https://github.com/momotech/MLN/wiki/boolean.ag) auto)
 收起键盘

#### [setPageColor](https://github.com/momotech/MLN/wiki/ui-self-setPageColor-Color)([Color](https://github.com/momotech/MLN/wiki/Color.ag) pageColor)
 设置window的背景颜色

#### [setStatusBarStyle](https://github.com/momotech/MLN/wiki/ui-self-setStatusBarStyle-StatusBarStyle)([StatusBarStyle](https://github.com/momotech/MLN/wiki/StatusBarStyle.ag) style)
 设置状态栏样式

⚠️  记得设置后在视图消失时置回设置前的样式

#### [safeAreaAdapter](https://github.com/momotech/MLN/wiki/ui-self-safeAreaAdapter-SafeAreaAdapter)([SafeAreaAdapter](https://github.com/momotech/MLN/wiki/SafeAreaAdapter.ag) adapter)
 安全区域适配器,主要用于自定义安全区域的偏移

#### [statusBarMode](https://github.com/momotech/MLN/wiki/ui-self-statusBarMode-StatusMode)([StatusMode](https://github.com/momotech/MLN/wiki/StatusMode.ag) mode)
 设置状态栏模式

#### [statusBarColor](https://github.com/momotech/MLN/wiki/ui-self-statusBarColor-Color)([Color](https://github.com/momotech/MLN/wiki/Color.ag) color)
 设置状态栏颜色

