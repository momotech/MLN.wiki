[点击查看AnimatorSet的Demo](https://github.com/momotech/MLN/wiki/AnimatorSetDemo.ag)
# 继承关系 
> [AnimatorSet](https://github.com/momotech/MLN/wiki/AnimatorSet.ag) 

# 简介
动画集合


# 构造方法
 [AnimatorSet](https://github.com/momotech/MLN/wiki/AnimatorSet-self-AnimatorSet)()
 构造方法

# API
#### [delay](https://github.com/momotech/MLN/wiki/AnimatorSet-self-delay-number)(number delay)
 动画开始延迟时间

#### [repeatCount](https://github.com/momotech/MLN/wiki/AnimatorSet-self-repeatCount-number)(number count)
 重复次数

#### [repeatForever](https://github.com/momotech/MLN/wiki/AnimatorSet-self-repeatForever-boolean)([boolean](https://github.com/momotech/MLN/wiki/boolean.ag) forever)
 动画是否永远重复执行

#### [autoReverses](https://github.com/momotech/MLN/wiki/AnimatorSet-self-autoReverses-boolean)([boolean](https://github.com/momotech/MLN/wiki/boolean.ag) reverses)
 动画是否翻转重复

#### [startBlock](https://github.com/momotech/MLN/wiki/AnimatorSet-self-startBlock-function)(function startBlock)
 动画开始回调

#### [pauseBlock](https://github.com/momotech/MLN/wiki/AnimatorSet-self-pauseBlock-function)(function pauseBlock)
 动画暂停回调

#### [resumeBlock](https://github.com/momotech/MLN/wiki/AnimatorSet-self-resumeBlock-function)(function resumeBlock)
 动画恢复回调

#### [repeatBlock](https://github.com/momotech/MLN/wiki/AnimatorSet-self-repeatBlock-function)(function repeatBlock)
 动画重复回调

#### [finishBlock](https://github.com/momotech/MLN/wiki/AnimatorSet-self-finishBlock-function)(function finishBlock)
 动画完成回调

#### [start](https://github.com/momotech/MLN/wiki/AnimatorSet-self-start)()
 开始动画

#### [pause](https://github.com/momotech/MLN/wiki/AnimatorSet-self-pause)()
 暂停动画

#### [resume](https://github.com/momotech/MLN/wiki/AnimatorSet-self-resume)()
 恢复动画

#### [stop](https://github.com/momotech/MLN/wiki/AnimatorSet-self-stop)()
 强制结束动画

#### [together](https://github.com/momotech/MLN/wiki/AnimatorSet-self-together-table)([table](https://github.com/momotech/MLN/wiki/table.ag) animations)
 并发执行动画

#### [sequentially](https://github.com/momotech/MLN/wiki/AnimatorSet-self-sequentially-table)([table](https://github.com/momotech/MLN/wiki/table.ag) animations)
 串行执行动画

