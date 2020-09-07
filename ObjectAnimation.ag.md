[点击查看ObjectAnimation的Demo](https://github.com/momotech/MLN/wiki/ObjectAnimationDemo.ag)
# 继承关系 
> [ObjectAnimation](https://github.com/momotech/MLN/wiki/ObjectAnimation.ag) 

# 简介
动画


# 构造方法
 [ObjectAnimation](https://github.com/momotech/MLN/wiki/ObjectAnimation-self-ObjectAnimation-AnimProperty-View)([AnimProperty](https://github.com/momotech/MLN/wiki/AnimProperty.ag) property, [View](https://github.com/momotech/MLN/wiki/View.ag) target)
 构造方法

# API
#### [delay](https://github.com/momotech/MLN/wiki/ObjectAnimation-self-delay-number)(number delay)
 动画开始延迟时间

#### [duration](https://github.com/momotech/MLN/wiki/ObjectAnimation-self-duration-number)(number duration)
 控制动画时长

#### [repeatCount](https://github.com/momotech/MLN/wiki/ObjectAnimation-self-repeatCount-number)(number count)
 重复次数

#### [repeatForever](https://github.com/momotech/MLN/wiki/ObjectAnimation-self-repeatForever-boolean)([boolean](https://github.com/momotech/MLN/wiki/boolean.ag) forever)
 动画是否永远重复执行

#### [autoReverses](https://github.com/momotech/MLN/wiki/ObjectAnimation-self-autoReverses-boolean)([boolean](https://github.com/momotech/MLN/wiki/boolean.ag) reverses)
 动画是否翻转重复

#### [startBlock](https://github.com/momotech/MLN/wiki/ObjectAnimation-self-startBlock-function)(function startBlock)
 动画开始回调

#### [pauseBlock](https://github.com/momotech/MLN/wiki/ObjectAnimation-self-pauseBlock-function)(function pauseBlock)
 动画暂停回调

#### [resumeBlock](https://github.com/momotech/MLN/wiki/ObjectAnimation-self-resumeBlock-function)(function resumeBlock)
 动画恢复回调

#### [repeatBlock](https://github.com/momotech/MLN/wiki/ObjectAnimation-self-repeatBlock-function)(function repeatBlock)
 动画重复回调

#### [finishBlock](https://github.com/momotech/MLN/wiki/ObjectAnimation-self-finishBlock-function)(function finishBlock)
 动画完成回调

#### [from](https://github.com/momotech/MLN/wiki/ObjectAnimation-self-from-number)(number beginVal)
 动画初始状态

#### [to](https://github.com/momotech/MLN/wiki/ObjectAnimation-self-to-number)(number endVal)
 动画结束状态

#### [from](https://github.com/momotech/MLN/wiki/ObjectAnimation-self-from-number-number-number-number)(number red, number green, number blue, number alpha)
 Color动画初始状态

#### [to](https://github.com/momotech/MLN/wiki/ObjectAnimation-self-to-number-number-number-number)(number red, number green, number blue, number alpha)
 Color动画结束状态

#### [from](https://github.com/momotech/MLN/wiki/ObjectAnimation-self-from-number-number)(number x, number y)
 Position/Scale动画初始状态

#### [to](https://github.com/momotech/MLN/wiki/ObjectAnimation-self-to-number-number)(number x, number y)
 Position/Scale动画结束状态

#### [property](https://github.com/momotech/MLN/wiki/ObjectAnimation-AnimProperty-property)()
 获取动画属性值

#### [timing](https://github.com/momotech/MLN/wiki/ObjectAnimation-self-timing-Timing-table)([Timing](https://github.com/momotech/MLN/wiki/Timing.ag) type, [table](https://github.com/momotech/MLN/wiki/table.ag) springConfig)
 动画配置，Timing.Spring动画可设置[SpringConfig](SpringConfig)

#### [target](https://github.com/momotech/MLN/wiki/ObjectAnimation-View-target)()
 获取动画视图对象

#### [start](https://github.com/momotech/MLN/wiki/ObjectAnimation-self-start)()
 开始动画

#### [pause](https://github.com/momotech/MLN/wiki/ObjectAnimation-self-pause)()
 暂停动画

#### [resume](https://github.com/momotech/MLN/wiki/ObjectAnimation-self-resume)()
 恢复动画

#### [stop](https://github.com/momotech/MLN/wiki/ObjectAnimation-self-stop)()
 强制结束动画

#### [addInteractiveBehavior](https://github.com/momotech/MLN/wiki/ObjectAnimation-self-addInteractiveBehavior-InteractiveBehavior)([InteractiveBehavior](https://github.com/momotech/MLN/wiki/InteractiveBehavior.ag) behavior)
 给动画添加交互效果

