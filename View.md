[点击查看View的Demo](https://github.com/momotech/MLN/wiki/ViewDemo.lua)
# 继承关系 
> [View](https://github.com/momotech/MLN/wiki/View) 

# 简介
基本的容器视图

基本容器视图，用来存放其他子视图
⚠️  布局时，设置x，y，right，bottom属性不应该与设置marginTop，marginLeft，marginRight，marginBottom属性共用
⚠️由于Android布局系统原因，建议不要使用绝对值进行相关布局，而使用相对布局（Match Parent, Wrap Content, margin, Gravity）。大多数情况下，需要使用绝对值的布局可以被相对布局代替，比如需要在距离屏幕底部100的位置有个按钮，可使用：Gravity.Bottom加marginBottom来实现。
如果一定需要获取屏幕高度，并根据此高度布局，使用window:height()获取高度，并监听window:sizeChanged(function)，在屏幕尺寸改变时，改变相应视图

# 构造方法
 [View](https://github.com/momotech/MLN/wiki/View-View-View)()
 构造方法

# API
#### [width](https://github.com/momotech/MLN/wiki/View-self-width-number)(number a)
 设置视图宽度

#### [width](https://github.com/momotech/MLN/wiki/View-number-width)()
 获取视图宽度

#### [height](https://github.com/momotech/MLN/wiki/View-self-height-number)(number a)
 设置视图高度

#### [height](https://github.com/momotech/MLN/wiki/View-number-height)()
 获取视图高度

#### [marginTop](https://github.com/momotech/MLN/wiki/View-self-marginTop-number)(number a)
 设置视图的上外边距
@version  1.0.2

#### [marginTop](https://github.com/momotech/MLN/wiki/View-number-marginTop)()
 获取视图的上外边距
@version  1.0.2

#### [marginLeft](https://github.com/momotech/MLN/wiki/View-self-marginLeft-number)(number a)
 设置视图的左外边距

#### [marginLeft](https://github.com/momotech/MLN/wiki/View-number-marginLeft)()
 获取视图的左外边距

#### [marginBottom](https://github.com/momotech/MLN/wiki/View-self-marginBottom-number)(number a)
 设置视图的下外边距
@version  1.0.2

#### [marginBottom](https://github.com/momotech/MLN/wiki/View-number-marginBottom)()
 获取视图的下外边距
@version  1.0.2

#### [marginRight](https://github.com/momotech/MLN/wiki/View-self-marginRight-number)(number a)
 设置视图的右外边距
@version  1.0.2

#### [marginRight](https://github.com/momotech/MLN/wiki/View-number-marginRight)()
 获取视图的右外边距

#### [priority](https://github.com/momotech/MLN/wiki/View-self-priority-number)(number a)
 约束优先级，范围0-1000
⚠️  只能在LinearLayout中有用
@version  1.0.2

#### [priority](https://github.com/momotech/MLN/wiki/View-number-priority)()
 获取约束优先级,范围0-1000
⚠️  只能在LinearLayout中有用
@version  1.0.2

#### [weight](https://github.com/momotech/MLN/wiki/View-self-weight-number)(number a)
 约束权重（百分比），范围0-1000
⚠️  只能在LinearLayout中有用

#### [weight](https://github.com/momotech/MLN/wiki/View-number-weight)()
 获取约束权重（百分比），范围0-1000
⚠️  只能在LinearLayout中有用

#### [padding](https://github.com/momotech/MLN/wiki/View-self-padding-number-number-number-number)(number a, number b, number c, number d)
 设置视图的内边距

#### [setMaxWidth](https://github.com/momotech/MLN/wiki/View-self-setMaxWidth-number)(number a)
 设置最大宽度约束
⚠️  配合自适应使用，对于嵌套视图父视图设置该属性，子视图超出父视图范围的情况，可以导致效果和预期不一致，此时需要对父视图使用clipToBounds切割子视图，iOS默认不切割子视图
@version  1.1.5

#### [setMinWidth](https://github.com/momotech/MLN/wiki/View-self-setMinWidth-number)(number a)
 设置最小宽度约束
⚠️  配合自适应使用，对于嵌套视图父视图设置该属性，子视图超出父视图范围的情况，可以导致效果和预期不一致，此时需要对父视图使用clipToBounds切割子视图，iOS默认不切割子视图
@version  1.1.5

#### [setMaxHeight](https://github.com/momotech/MLN/wiki/View-self-setMaxHeight-number)(number a)
 设置最大高度约束
⚠️  配合自适应使用，对于嵌套视图父视图设置该属性，子视图超出父视图范围的情况，可以导致效果和预期不一致，此时需要对父视图使用clipToBounds切割子视图，iOS默认不切割子视图
@version  1.1.5

#### [setMinHeight](https://github.com/momotech/MLN/wiki/View-self-setMinHeight-number)(number a)
 设置最小高度约束
⚠️  配合自适应使用，对于嵌套视图父视图设置该属性，子视图超出父视图范围的情况，可以导致效果和预期不一致，此时需要对父视图使用clipToBounds切割子视图，iOS默认不切割子视图
@version  1.1.5

#### [superview](https://github.com/momotech/MLN/wiki/View-View-superview)()
 返回该视图的父视图对象
⚠️  window返回nil
@version  1.2.2

#### [addView](https://github.com/momotech/MLN/wiki/View-self-addView-View)([View](https://github.com/momotech/MLN/wiki/View) a)
 添加子视图
⚠️  local修饰的子视图在iOS会被不定时释放,具体参考[UI组件消失问题](../docs/UI组件消失问题.html)

#### [insertView](https://github.com/momotech/MLN/wiki/View-self-insertView-View-number)([View](https://github.com/momotech/MLN/wiki/View) a, number b)
 将视图插入到当前视图的某一个层级
⚠️  local修饰的子视图在iOS会被不定时释放,具体参考[UI组件消失问题](../docs/UI组件消失问题.html)

#### [removeFromSuper](https://github.com/momotech/MLN/wiki/View-self-removeFromSuper)()
 从父视图中移除自身

#### [removeAllSubviews](https://github.com/momotech/MLN/wiki/View-self-removeAllSubviews)()
 移除当前视图所有的子视图

#### [convertPointTo](https://github.com/momotech/MLN/wiki/View-Point-convertPointTo-View-Point)([View](https://github.com/momotech/MLN/wiki/View) a, [Point](https://github.com/momotech/MLN/wiki/Point) b)
 坐标转换
⚠️  被转换的坐标来自于自身

#### [convertPointFrom](https://github.com/momotech/MLN/wiki/View-Point-convertPointFrom-View-Point)([View](https://github.com/momotech/MLN/wiki/View) a, [Point](https://github.com/momotech/MLN/wiki/Point) b)
 坐标转换
⚠️  被转换的坐标来自于参考视图

#### [setGravity](https://github.com/momotech/MLN/wiki/View-self-setGravity-Gravity)([Gravity](https://github.com/momotech/MLN/wiki/Gravity) a)
 布局相关
⚠️  SDK>=1.0.2 只能在特殊layout中有用，eg: LinearLayout，默认吸附左上角
@version  1.0.2

#### [convertRelativePointTo](https://github.com/momotech/MLN/wiki/View-Point-convertRelativePointTo-View-Point)([View](https://github.com/momotech/MLN/wiki/View) a, [Point](https://github.com/momotech/MLN/wiki/Point) b)
 坐标转换

#### [alpha](https://github.com/momotech/MLN/wiki/View-self-alpha-number)(number a)
 设置视图透明度，范围 0 ~ 1
⚠️  在iOS,当透明度小于0.1之后，将无法响应事件

#### [alpha](https://github.com/momotech/MLN/wiki/View-number-alpha)()
 获取视图透明度

#### [hidden](https://github.com/momotech/MLN/wiki/View-self-hidden-boolean)([boolean](https://github.com/momotech/MLN/wiki/boolean) a)
 设置视图是否隐藏，默认为false，不隐藏。该方法隐藏后依然占位，如果不想占位，请使用gone

#### [hidden](https://github.com/momotech/MLN/wiki/View-boolean-hidden)()
 获取视图是否隐藏

#### [gone](https://github.com/momotech/MLN/wiki/View-self-gone-boolean)([boolean](https://github.com/momotech/MLN/wiki/boolean) a)
 设置视图是否隐藏,开启后，视图在LinearLayout中将不占位置
@version  1.2.1

#### [gone](https://github.com/momotech/MLN/wiki/View-boolean-gone)()
 获取视图是否隐藏
@version  1.2.1

#### [borderWidth](https://github.com/momotech/MLN/wiki/View-self-borderWidth-number)(number a)
 设置视图的边框宽度

#### [borderWidth](https://github.com/momotech/MLN/wiki/View-number-borderWidth)()
 获取视图的边框宽度值

#### [borderColor](https://github.com/momotech/MLN/wiki/View-self-borderColor-Color)([Color](https://github.com/momotech/MLN/wiki/Color) a)
 设置视图的边框颜色

#### [borderColor](https://github.com/momotech/MLN/wiki/View-Color-borderColor)()
 获取视图的边框颜色

#### [bgColor](https://github.com/momotech/MLN/wiki/View-self-bgColor-Color)([Color](https://github.com/momotech/MLN/wiki/Color) a)
 设置视图的背景颜色

#### [bgColor](https://github.com/momotech/MLN/wiki/View-Color-bgColor)()
 获取视图的背景颜色

#### [cornerRadius](https://github.com/momotech/MLN/wiki/View-self-cornerRadius-number)(number a)
 设置视图的圆角半径
⚠️  iOS默认不切割，使用[CornerManager](CornerManager.html)开启自动切割，调用clipToBounds手动控制是否切割，Android默认切割超出部分

#### [cornerRadius](https://github.com/momotech/MLN/wiki/View-number-cornerRadius)()
 获取视图的圆角半径,默认返回左上角

#### [setCornerRadiusWithDirection](https://github.com/momotech/MLN/wiki/View-self-setCornerRadiusWithDirection-number-RectCorner)(number a, [RectCorner](https://github.com/momotech/MLN/wiki/RectCorner) b)
 设置圆角半径，根据不同的位置
⚠️  不能与阴影连用

#### [getCornerRadiusWithDirection](https://github.com/momotech/MLN/wiki/View-number-getCornerRadiusWithDirection-RectCorner)([RectCorner](https://github.com/momotech/MLN/wiki/RectCorner) a)
 根据不同的方向获取视图圆角半径

#### [clipToBounds](https://github.com/momotech/MLN/wiki/View-self-clipToBounds-boolean)([boolean](https://github.com/momotech/MLN/wiki/boolean) a)
 设置子视图是否在view的边界内绘制
⚠️  Android：clipToBounds只能对parent使用，parent会遍历子View，让所有子View都统一clipToBounds。注：parent自己不生效，需要调用parent的parent才行。
IOS：clipToBounds只能对View自己生效

#### [notClip](https://github.com/momotech/MLN/wiki/View-self-notClip-boolean)([boolean](https://github.com/momotech/MLN/wiki/boolean) a)
 设置圆角后，是否切割，默认切割false；优化性能使用
⚠️  iOS空实现，仅Android可用，Android sdk1.5.0 默认切割子View。可以改用addCornerMask()绘制圆角遮罩

#### [addCornerMask](https://github.com/momotech/MLN/wiki/View-self-addCornerMask-number-Color-RectCorner)(number cornerRadius, [Color](https://github.com/momotech/MLN/wiki/Color) maskColor, [RectCorner](https://github.com/momotech/MLN/wiki/RectCorner) corners)
 以覆盖一张中间透明周边含有指定颜色圆角的图片的方式实现圆角效果
⚠️  这是一种提高圆角切割性能的方案，对于子视图超出父视图显示的情况，不建议使用该方式。
@version  1.0.2

#### [setGradientColor](https://github.com/momotech/MLN/wiki/View-self-setGradientColor-Color-Color-boolean)([Color](https://github.com/momotech/MLN/wiki/Color) a, [Color](https://github.com/momotech/MLN/wiki/Color) b, [boolean](https://github.com/momotech/MLN/wiki/boolean) c)
 设置线性渐变色

#### [setGradientColorWithDirection](https://github.com/momotech/MLN/wiki/View-self-setGradientColorWithDirection-Color-Color-GradientType)([Color](https://github.com/momotech/MLN/wiki/Color) start, [Color](https://github.com/momotech/MLN/wiki/Color) end, [GradientType](https://github.com/momotech/MLN/wiki/GradientType) type)
 设置线性渐变色，支持正向反向

#### [enabled](https://github.com/momotech/MLN/wiki/View-self-enabled-boolean)([boolean](https://github.com/momotech/MLN/wiki/boolean) usable)
 设置当前视图是否可以响应用户的点击，触摸等交互事件
⚠️  该属性关闭后，不仅会导致自身无法响应事件，而且子视图也无法响应事件。所以当业务中遇到某些控件无法响应，可以考虑是否是自身或父视图禁用了用户交互。

#### [enabled](https://github.com/momotech/MLN/wiki/View-boolean-enabled)()
 获取当前视图是否可以响应用户的点击，触摸等交互事件

#### [onClick](https://github.com/momotech/MLN/wiki/View-self-onClick-function)(function callback)
 设置点击事件回调
⚠️  iOS采用的是手势监听，所以要注意事件冲突，在冲突时可使用touchEnd方法

#### [onLongPress](https://github.com/momotech/MLN/wiki/View-self-onLongPress-function)(function callback)
 设置长按回调

#### ~~onTouch(function callback)~~ [❌](https://github.com/momotech/MLN/wiki/View-self-onTouch-function)
 设置有坐标的点击回调
⚠️  已废弃，在需要回调点击坐标的情况下请结合实际场景使用touchBegin或者touchEnd方法

#### [hasFocus](https://github.com/momotech/MLN/wiki/View-boolean-hasFocus)()
 获取是否有焦点

#### [canFocus](https://github.com/momotech/MLN/wiki/View-boolean-canFocus)()
 判断是否能获取焦点

#### [requestFocus](https://github.com/momotech/MLN/wiki/View-self-requestFocus)()
 获取焦点

#### [cancelFocus](https://github.com/momotech/MLN/wiki/View-self-cancelFocus)()
 取消焦点

#### [touchBegin](https://github.com/momotech/MLN/wiki/View-self-touchBegin-function)(function callback)
 触摸开始的回调
@version  1.2.1

#### [touchMove](https://github.com/momotech/MLN/wiki/View-self-touchMove-function)(function callback)
 触摸移动中的回调
⚠️  该回调会在移动中多次调用
@version  1.2.1

#### [touchEnd](https://github.com/momotech/MLN/wiki/View-self-touchEnd-function)(function callback)
 触摸结束后的回调
⚠️  该坐标是手指抬起时的坐标
@version  1.2.1

#### [touchCancel](https://github.com/momotech/MLN/wiki/View-self-touchCancel-function)(function a)
 触摸取消的回调
⚠️  该回调在用户移出当前视图时会调用
@version  1.2.1

#### [touchBeginExtension](https://github.com/momotech/MLN/wiki/View-self-touchBeginExtension-function)(function a)
 触摸开始时的回调
@version  1.2.1

#### [touchMoveExtension](https://github.com/momotech/MLN/wiki/View-self-touchMoveExtension-function)(function a)
 触摸移动时的回调
@version  1.2.1

#### [touchEndExtension](https://github.com/momotech/MLN/wiki/View-self-touchEndExtension-function)(function a)
 触摸结束时的回调
@version  1.2.1

#### [touchCancelExtension](https://github.com/momotech/MLN/wiki/View-self-touchCancelExtension-function)(function a)
 触摸取消时的回调
@version  1.2.1

#### ~~setPositionAdjustForKeyboard(boolean isOpen)~~ [❌](https://github.com/momotech/MLN/wiki/View-self-setPositionAdjustForKeyboard-boolean)
 设置是否开启键盘出现后视图自动位移
⚠️  已废弃

#### ~~setPositionAdjustForKeyboardAndOffset(boolean isOpen, number offset)~~ [❌](https://github.com/momotech/MLN/wiki/View-self-setPositionAdjustForKeyboardAndOffset-boolean-number)
 是否开启键盘出现后视图自动位移，并可设置偏移量
⚠️  已废弃

#### [anchorPoint](https://github.com/momotech/MLN/wiki/View-self-anchorPoint-number-number)(number x, number y)
 锚点，动画作用的位置，从0~1的比例，在视图中对应位置

#### ~~transform(number rotate, boolean add)~~ [❌](https://github.com/momotech/MLN/wiki/View-self-transform-number-boolean)
 旋转视图,可以控制绝对旋转还是叠加旋转
⚠️  已废弃，请使用rotation方法
@version  1.0.4

#### [rotation](https://github.com/momotech/MLN/wiki/View-self-rotation-number-boolean)(number rotate, [boolean](https://github.com/momotech/MLN/wiki/boolean) notAdding)
 旋转视图

#### [scale](https://github.com/momotech/MLN/wiki/View-self-scale-number-number-boolean)(number x, number y, [boolean](https://github.com/momotech/MLN/wiki/boolean) add)
 缩放视图
⚠️  参数c是iOS平台隐藏参数，默认不要传

#### [translation](https://github.com/momotech/MLN/wiki/View-self-translation-number-number-boolean)(number x, number y, [boolean](https://github.com/momotech/MLN/wiki/boolean) add)
 位移视图
⚠️  参数c是iOS隐藏属性，默认不要传

#### [transformIdentity](https://github.com/momotech/MLN/wiki/View-self-transformIdentity)()
 重置Transform

#### [removeAllAnimation](https://github.com/momotech/MLN/wiki/View-self-removeAllAnimation)()
 移除视图上的帧动画

#### [snapshot](https://github.com/momotech/MLN/wiki/View-string-snapshot-string)(string filename)
 视图截屏
⚠️  请在界面绘制完毕后，再进行截图操作
@version  1.2.2

#### [addBlurEffect](https://github.com/momotech/MLN/wiki/View-self-addBlurEffect)()
 添加高斯模糊
⚠️  iOS有效，Android空实现

#### [removeBlurEffect](https://github.com/momotech/MLN/wiki/View-self-removeBlurEffect)()
 移除高斯模糊
⚠️  iOS有效，Android空实现

#### [openRipple](https://github.com/momotech/MLN/wiki/View-self-openRipple-boolean)([boolean](https://github.com/momotech/MLN/wiki/boolean) open)
 设置点击时的效果
⚠️  Android上为波纹效果，iOS上是一种灰色高亮
@version  1.0.3

#### [canEndEditing](https://github.com/momotech/MLN/wiki/View-self-canEndEditing-boolean)([boolean](https://github.com/momotech/MLN/wiki/boolean) open)
 设置是否开启点击收起键盘功能

#### [bringSubviewToFront](https://github.com/momotech/MLN/wiki/View-self-bringSubviewToFront-View)([View](https://github.com/momotech/MLN/wiki/View) subView)
 将当前视图的子视图移动到所有子视图的最上层
⚠️  LinearLayout不可使用该方法。️Android不能实现将某个View放入图层下方或上方，View可以做到是通过将子视图加入顺序调换实现，LinearLayout若调换顺序，将导致布局出错

#### [sendSubviewToBack](https://github.com/momotech/MLN/wiki/View-self-sendSubviewToBack-View)([View](https://github.com/momotech/MLN/wiki/View) subView)
 将子视图放到最下层
⚠️  LinearLayout不可使用该方法。️Android不能实现将某个View放入图层下方或上方，View可以做到是通过将子视图加入顺序调换实现，LinearLayout若调换顺序，将导致布局出错

#### [bgImage](https://github.com/momotech/MLN/wiki/View-self-bgImage-string)(string imageName)
 给视图设置背景图片
⚠️  背景图片只支持本地资源
@version  1.2.3

#### ~~addShadow(Color shadowColor, Size shadowOffset, number shadowRadius, number opacity, boolean isOval)~~ [❌](https://github.com/momotech/MLN/wiki/View-self-addShadow-Color-Size-number-number-boolean)
 给视图添加矩形或圆形阴影
@version  1.2.9

#### [setShadow](https://github.com/momotech/MLN/wiki/View-self-setShadow-Size-float-float)([Size](https://github.com/momotech/MLN/wiki/Size) shadowOffset, [float](https://github.com/momotech/MLN/wiki/float) shadowRadius, [float](https://github.com/momotech/MLN/wiki/float) opacity)
 设置视图阴影
⚠️  1.cornerRadius+Shadow 使用时:
 1)不能对同一个View用ClipToBounds()，否则无效;
 2)Android 给子View使用Shadow，子View不能充满容器，否则阴影被Parent切割
 2.setCornerRadiusWithDirection 禁止与Shadow连用;
 3.阴影的View有Z轴高度，会遮挡没有Z轴高度的同层View

@version  1.5.0

#### [onDetachedView](https://github.com/momotech/MLN/wiki/View-self-onDetachedView-function)(function a)
 子视图从父视图移除时的回调
@version  Android 1.3.0，IOS 1.5.0

#### [startAnimation](https://github.com/momotech/MLN/wiki/View-self-startAnimation-canvas)([canvas](https://github.com/momotech/MLN/wiki/canvas) a)
 开始画布动画(Canvas)，不会影响布局
⚠️  不可使用FrameAnimation和Animation
@version  1.3.0

#### [clearAnimation](https://github.com/momotech/MLN/wiki/View-self-clearAnimation)()
 停止View里的画布动画
⚠️  非画布动画不会停止
@version  1.3.0

