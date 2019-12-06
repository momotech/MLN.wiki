[点击查看FrameAnimation的Demo](https://github.com/momotech/MLN/wiki/FrameAnimationDemo.lua)
# 继承关系 
> [FrameAnimation](https://github.com/momotech/MLN/wiki/FrameAnimation) 

# 简介
可支持普通移动，缩放，透明渐变动画，或组合， 会改变View的frame

- @version  1.1.2

# 构造方法
 [FrameAnimation](https://github.com/momotech/MLN/wiki/FrameAnimation-self-FrameAnimation)()
 构造方法
@version  1.1.2

# API
#### [setTranslateXTo](https://github.com/momotech/MLN/wiki/FrameAnimation-self-setTranslateXTo-number)(number a)
 直接设置x的值，x从from点移动到to点, 数值为ValueType.CURRENT时，代表当前
@version  1.1.2

#### [setTranslateX](https://github.com/momotech/MLN/wiki/FrameAnimation-self-setTranslateX-number-number)(number a, number b)
 直接设置x的值，x从from点移动到to点, 数值为ValueType.CURRENT时，代表当前
@version  1.1.2

#### [setTranslateYTo](https://github.com/momotech/MLN/wiki/FrameAnimation-self-setTranslateYTo-number)(number a)
 直接设置y的值，y从from点移动到to点, 数值为ValueType.CURRENT时，代表当前
@version  1.1.2

#### [setTranslateY](https://github.com/momotech/MLN/wiki/FrameAnimation-self-setTranslateY-number-number)(number a, number b)
 直接设置y的值，y从from点移动到to点, 数值为ValueType.CURRENT时，代表当前
@version  1.1.2

#### [setScaleWidthTo](https://github.com/momotech/MLN/wiki/FrameAnimation-self-setScaleWidthTo-number)(number a)
 直接设置width的值，width从当前宽度动画到to宽度, 数值为ValueType.CURRENT时，代表当前
@version  1.1.2

#### [setScaleWidth](https://github.com/momotech/MLN/wiki/FrameAnimation-self-setScaleWidth-number-number)(number a, number b)
 直接设置width的值，width从当前宽度动画到to宽度, 数值为ValueType.CURRENT时，代表当前
@version  1.1.2

#### [setScaleHeightTo](https://github.com/momotech/MLN/wiki/FrameAnimation-self-setScaleHeightTo-number)(number a)
 直接设置height的值，height从当前高度动画到to高度, 数值为ValueType.CURRENT时，代表当前
@version  1.1.2

#### [setScaleHeight](https://github.com/momotech/MLN/wiki/FrameAnimation-self-setScaleHeight-number-number)(number a, number b)
 直接设置height的值，height从当前高度动画到to高度, 数值为ValueType.CURRENT时，代表当前
@version  1.1.2

#### [setAlphaTo](https://github.com/momotech/MLN/wiki/FrameAnimation-self-setAlphaTo-number)(number a)
 设置透明度动画
@version  1.1.2

#### [setAlpha](https://github.com/momotech/MLN/wiki/FrameAnimation-self-setAlpha-number-number)(number a, number b)
 设置透明度动画
@version  1.1.2

#### [setBgColorTo](https://github.com/momotech/MLN/wiki/FrameAnimation-self-setBgColorTo-Color)([Color](https://github.com/momotech/MLN/wiki/Color) a)
 设置背景动画
@version  1.1.2

#### [setBgColor](https://github.com/momotech/MLN/wiki/FrameAnimation-self-setBgColor-Color-Color)([Color](https://github.com/momotech/MLN/wiki/Color) a, [Color](https://github.com/momotech/MLN/wiki/Color) b)
 to:动画结束背景颜色
@version  1.1.2

#### [setDuration](https://github.com/momotech/MLN/wiki/FrameAnimation-self-setDuration-number)(number a)
 设置动画时长

#### [setDelay](https://github.com/momotech/MLN/wiki/FrameAnimation-self-setDelay-number)(number a)
 设置动画延时时间
@version  1.1.2

#### [repeatCount](https://github.com/momotech/MLN/wiki/FrameAnimation-self-repeatCount-number)(number a)
 设置重复次数
@version  1.2.1

#### [needRepeat](https://github.com/momotech/MLN/wiki/FrameAnimation-self-needRepeat)()
 开启动画无限重复，从开始位置重复动画
⚠️  开启后无法停止
@version  1.1.2

#### [needAutoreverseRepeat](https://github.com/momotech/MLN/wiki/FrameAnimation-self-needAutoreverseRepeat)()
 开启动画无限重复，从结束位置反向重复动画
⚠️  开启后无法停止
@version  1.1.2

#### [setInterpolator](https://github.com/momotech/MLN/wiki/FrameAnimation-self-setInterpolator-number)(number a)
 设置InterpolatorType
@version  1.1.2

#### [start](https://github.com/momotech/MLN/wiki/FrameAnimation-self-start-View)([View](https://github.com/momotech/MLN/wiki/View) a)
 开始动画
@version  1.1.2

#### [setEndCallback](https://github.com/momotech/MLN/wiki/FrameAnimation-self-setEndCallback-function)(function a)
 设置动画结束回调
@version  1.1.2

