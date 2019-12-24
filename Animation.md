[点击查看Animation的Demo](https://github.com/momotech/MLN/wiki/AnimationDemo.lua)
# 继承关系 
> [Animation](https://github.com/momotech/MLN/wiki/Animation) 

# 简介
layer动画,作用于视图的layer层,可以用来缩放，位移，旋转等，缩放会按比例改变内容的大小

<br>⚠️  在iOS端，Animation执行完毕后，不是真实改变尺寸，透明度和位置，若有动画后响应交互事件的需求，需要将alpha或者尺寸调整到终值

# 构造方法
 [Animation](https://github.com/momotech/MLN/wiki/Animation-self-Animation)()
 构造方法

# API
#### [setTranslateX](https://github.com/momotech/MLN/wiki/Animation-self-setTranslateX-number-number)(number a, number b)
 设置X轴方向动画

#### [setTranslateY](https://github.com/momotech/MLN/wiki/Animation-self-setTranslateY-number-number)(number a, number b)
 设置Y轴方向动画

#### [setRotate](https://github.com/momotech/MLN/wiki/Animation-self-setRotate-number-number)(number a, number b)
 设置旋转动画
<br>⚠️  toDegree > fromDegree：顺时针，单位：°

#### [setRotateY](https://github.com/momotech/MLN/wiki/Animation-self-setRotateY-number-number)(number a, number b)
 设置Y轴旋转动画
<br>⚠️  toDegree > fromDegree：顺时针，单位：°

#### [setRotateX](https://github.com/momotech/MLN/wiki/Animation-self-setRotateX-number-number)(number a, number b)
 设置X轴旋转动画
<br>⚠️  toDegree > fromDegree：顺时针，单位：°

#### [setScaleX](https://github.com/momotech/MLN/wiki/Animation-self-setScaleX-number-number)(number a, number b)
 设置X轴缩放动画
<br>⚠️  1表示默认大小

#### [setScaleY](https://github.com/momotech/MLN/wiki/Animation-self-setScaleY-number-number)(number a, number b)
 设置Y轴缩放动画
<br>⚠️  1表示默认大小

#### [setAlpha](https://github.com/momotech/MLN/wiki/Animation-self-setAlpha-number-number)(number a, number b)
 设置透明度动画
<br>⚠️  from, to取值范围:0 ~ 1

#### [repeatCount](https://github.com/momotech/MLN/wiki/Animation-self-repeatCount-number)(number a)
 设置动画重复次数

#### [setRepeat](https://github.com/momotech/MLN/wiki/Animation-self-setRepeat-number-number)(number a, number b)
 设置动画重复方式以及次数

#### [setAutoBack](https://github.com/momotech/MLN/wiki/Animation-self-setAutoBack-boolean)([boolean](https://github.com/momotech/MLN/wiki/boolean) a)
 设置动画完成自动复原

#### [setDuration](https://github.com/momotech/MLN/wiki/Animation-self-setDuration-number)(number a)
 设置动画时长

#### [setDelay](https://github.com/momotech/MLN/wiki/Animation-self-setDelay-number)(number a)
 设置动画延时执行时间

#### [setInterpolator](https://github.com/momotech/MLN/wiki/Animation-self-setInterpolator-number)(number a)
 设置InterpolatorType

#### [start](https://github.com/momotech/MLN/wiki/Animation-self-start-View)([View](https://github.com/momotech/MLN/wiki/View) a)
 开始动画

#### [pause](https://github.com/momotech/MLN/wiki/Animation-self-pause)()
 暂停动画

#### [resume](https://github.com/momotech/MLN/wiki/Animation-self-resume)()
 恢复动画

#### [stop](https://github.com/momotech/MLN/wiki/Animation-self-stop)()
 停止动画

#### [setStartCallback](https://github.com/momotech/MLN/wiki/Animation-self-setStartCallback-function)(function a)
 设置动画开始回调

#### [setEndCallback](https://github.com/momotech/MLN/wiki/Animation-self-setEndCallback-function)(function a)
 设置动画结束回调

