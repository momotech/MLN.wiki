# 继承关系 
> [FrameAnimation](https://github.com/momotech/MLN/wiki/FrameAnimation) 

# 简介
可支持普通移动，缩放，透明渐变动画，或组合， 会改变View的frame

- @version  1.1.2

# 构造方法
 [FrameAnimation()](https://github.com/momotech/MLN/wiki/FrameAnimation-self-FrameAnimation)
 构造方法
@version  1.1.2

# API
#### [setTranslateXTo(number a)](https://github.com/momotech/MLN/wiki/FrameAnimation-self-setTranslateXTo-number)
 直接设置x的值，x从from点移动到to点, 数值为ValueType.CURRENT时，代表当前
@version  1.1.2

#### [setTranslateX(number a, number b)](https://github.com/momotech/MLN/wiki/FrameAnimation-self-setTranslateX-number-number)
 直接设置x的值，x从from点移动到to点, 数值为ValueType.CURRENT时，代表当前
@version  1.1.2

#### [setTranslateYTo(number a)](https://github.com/momotech/MLN/wiki/FrameAnimation-self-setTranslateYTo-number)
 直接设置y的值，y从from点移动到to点, 数值为ValueType.CURRENT时，代表当前
@version  1.1.2

#### [setTranslateY(number a, number b)](https://github.com/momotech/MLN/wiki/FrameAnimation-self-setTranslateY-number-number)
 直接设置y的值，y从from点移动到to点, 数值为ValueType.CURRENT时，代表当前
@version  1.1.2

#### [setScaleWidthTo(number a)](https://github.com/momotech/MLN/wiki/FrameAnimation-self-setScaleWidthTo-number)
 直接设置width的值，width从当前宽度动画到to宽度, 数值为ValueType.CURRENT时，代表当前
@version  1.1.2

#### [setScaleWidth(number a, number b)](https://github.com/momotech/MLN/wiki/FrameAnimation-self-setScaleWidth-number-number)
 直接设置width的值，width从当前宽度动画到to宽度, 数值为ValueType.CURRENT时，代表当前
@version  1.1.2

#### [setScaleHeightTo(number a)](https://github.com/momotech/MLN/wiki/FrameAnimation-self-setScaleHeightTo-number)
 直接设置height的值，height从当前高度动画到to高度, 数值为ValueType.CURRENT时，代表当前
@version  1.1.2

#### [setScaleHeight(number a, number b)](https://github.com/momotech/MLN/wiki/FrameAnimation-self-setScaleHeight-number-number)
 直接设置height的值，height从当前高度动画到to高度, 数值为ValueType.CURRENT时，代表当前
@version  1.1.2

#### [setAlphaTo(number a)](https://github.com/momotech/MLN/wiki/FrameAnimation-self-setAlphaTo-number)
 设置透明度动画
@version  1.1.2

#### [setAlpha(number a, number b)](https://github.com/momotech/MLN/wiki/FrameAnimation-self-setAlpha-number-number)
 设置透明度动画
@version  1.1.2

#### [setBgColorTo([Color](https://github.com/momotech/MLN/wiki/Color) a)](https://github.com/momotech/MLN/wiki/FrameAnimation-self-setBgColorTo-Color)
 设置背景动画
@version  1.1.2

#### [setBgColor([Color](https://github.com/momotech/MLN/wiki/Color) a, [Color](https://github.com/momotech/MLN/wiki/Color) b)](https://github.com/momotech/MLN/wiki/FrameAnimation-self-setBgColor-Color-Color)
 to:动画结束背景颜色
@version  1.1.2

#### [setDuration(number a)](https://github.com/momotech/MLN/wiki/FrameAnimation-self-setDuration-number)
 设置动画时长

#### [setDelay(number a)](https://github.com/momotech/MLN/wiki/FrameAnimation-self-setDelay-number)
 设置动画延时时间
@version  1.1.2

#### [repeatCount(number a)](https://github.com/momotech/MLN/wiki/FrameAnimation-self-repeatCount-number)
 设置重复次数
@version  1.2.1

#### [needRepeat()](https://github.com/momotech/MLN/wiki/FrameAnimation-self-needRepeat)
 开启动画无限重复，从开始位置重复动画
⚠️  开启后无法停止
@version  1.1.2

#### [needAutoreverseRepeat()](https://github.com/momotech/MLN/wiki/FrameAnimation-self-needAutoreverseRepeat)
 开启动画无限重复，从结束位置反向重复动画
⚠️  开启后无法停止
@version  1.1.2

#### [setInterpolator(number a)](https://github.com/momotech/MLN/wiki/FrameAnimation-self-setInterpolator-number)
 设置InterpolatorType
@version  1.1.2

#### [start([View](https://github.com/momotech/MLN/wiki/View) a)](https://github.com/momotech/MLN/wiki/FrameAnimation-self-start-View)
 开始动画
@version  1.1.2

#### [setEndCallback(function a)](https://github.com/momotech/MLN/wiki/FrameAnimation-self-setEndCallback-function)
 设置动画结束回调
@version  1.1.2

