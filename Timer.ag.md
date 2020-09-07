[点击查看Timer的Demo](https://github.com/momotech/MLN/wiki/TimerDemo.ag)
# 继承关系 
> [Timer](https://github.com/momotech/MLN/wiki/Timer.ag) 

# 简介
定时器

用于执行定时任务，可以暂停，恢复，停止

# 构造方法
 [Timer](https://github.com/momotech/MLN/wiki/Timer-self-Timer)()
 构造方法

# API
#### [interval](https://github.com/momotech/MLN/wiki/Timer-self-interval-number)(number interval)
 设置时间间隔

#### [interval](https://github.com/momotech/MLN/wiki/Timer-number-interval)()
 获取时间间隔

#### [repeatCount](https://github.com/momotech/MLN/wiki/Timer-self-repeatCount-number)(number count)
 设置重复次数，默认无限次（0）

#### [repeatCount](https://github.com/momotech/MLN/wiki/Timer-number-repeatCount)()
 获取重复次数

#### [start](https://github.com/momotech/MLN/wiki/Timer-self-start-function)(function callback)
 开始计时

⚠️  当前Timer结束前，反复调用start方法只生效一次

#### [pause](https://github.com/momotech/MLN/wiki/Timer-self-pause)()
 定时器暂停

⚠️  暂停后，调用start无效

#### [resume](https://github.com/momotech/MLN/wiki/Timer-self-resume)()
 定时器恢复并立即回调

#### [resumeDelay](https://github.com/momotech/MLN/wiki/Timer-self-resumeDelay)()
 定时器恢复，但不立即回调

#### [stop](https://github.com/momotech/MLN/wiki/Timer-self-stop)()
 定时器停止

⚠️  停止后无法恢复

