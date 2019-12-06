[点击查看Animator的Demo](https://github.com/momotech/MLN/wiki/AnimatorDemo.lua)
# 继承关系 
> [Animator](https://github.com/momotech/MLN/wiki/Animator) 

# 简介
动画定时执行器, 用来高度自定义动画

动画定时执行器, 会根据当前动画时长的百分比和屏幕的刷新频率来回调onAnimationUpdateCallback，以方便控制视图的动画状态
- @version  未确定

# 构造方法
 [Animator](https://github.com/momotech/MLN/wiki/Animator-Animator-Animator)()
 无参构造方法

# API
#### [setRepeat](https://github.com/momotech/MLN/wiki/Animator-self-setRepeat-RepeatType-number)([RepeatType](https://github.com/momotech/MLN/wiki/RepeatType) type, number count)
 设置动画重复方式以及次数
@version  未确定

#### [setDuration](https://github.com/momotech/MLN/wiki/Animator-self-setDuration-number)(number duration)
 设置动画时长
@version  未确定

#### [setDelay](https://github.com/momotech/MLN/wiki/Animator-self-setDelay-number)(number delay)
 设置动画延时
@version  未确定

#### [start](https://github.com/momotech/MLN/wiki/Animator-self-start)()
 开始动画
⚠️  不可以重复调用
@version  未确定

#### [cancel](https://github.com/momotech/MLN/wiki/Animator-self-cancel)()
 取消动画
@version  未确定

#### [stop](https://github.com/momotech/MLN/wiki/Animator-self-stop)()
 结束动画
@version  未确定

#### [isRunning](https://github.com/momotech/MLN/wiki/Animator-boolean-isRunning)()
 是否正在动画
@version  未确定

#### [setStartCallback](https://github.com/momotech/MLN/wiki/Animator-self-setStartCallback-function)(function callback)
 设置动画开始回调
@version  未确定

#### [setEndCallback](https://github.com/momotech/MLN/wiki/Animator-self-setEndCallback-function)(function callback)
 设置动画结束回调
@version  未确定

#### [setStopCallback](https://github.com/momotech/MLN/wiki/Animator-self-setStopCallback-function)(function callback)
 设置动画结束回调
@version  未确定

#### [setRepeatCallback](https://github.com/momotech/MLN/wiki/Animator-self-setRepeatCallback-function)(function callback)
 设置动画重复回调
@version  未确定

#### [setCancelCallback](https://github.com/momotech/MLN/wiki/Animator-self-setCancelCallback-function)(function callback)
 设置动画取消的回调
@version  未确定

#### [setOnAnimationUpdateCallback](https://github.com/momotech/MLN/wiki/Animator-self-setOnAnimationUpdateCallback-function)(function callback)
 设置动画取消的回调
@version  未确定

#### [clone](https://github.com/momotech/MLN/wiki/Animator-self-clone)()
 克隆动画执行器
@version  未确定

