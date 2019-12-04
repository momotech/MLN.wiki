# 简介
基本的容器视图

基本容器视图，用来存放其他子视图
⚠️  布局时，设置x，y，right，bottom属性不应该与设置marginTop，marginLeft，marginRight，marginBottom属性共用
⚠️由于Android布局系统原因，建议不要使用绝对值进行相关布局，而使用相对布局（Match Parent, Wrap Content, margin, Gravity）。大多数情况下，需要使用绝对值的布局可以被相对布局代替，比如需要在距离屏幕底部100的位置有个按钮，可使用：Gravity.Bottom加marginBottom来实现。
如果一定需要获取屏幕高度，并根据此高度布局，使用window:height()获取高度，并监听window:sizeChanged(function)，在屏幕尺寸改变时，改变相应视图

# 构造方法
 [View()](View-View-View.html)
 构造方法

# API
#### [width(number a)](https://github.com/momotech/MLN/wiki/View-self-width-number)
 设置视图宽度

#### [width()](View-number-width.html)
 获取视图宽度

#### [height(number a)](View-self-height-number.html)
 设置视图高度

#### [height()](View-number-height.html)
 获取视图高度

#### [marginTop(number a)](View-self-marginTop-number.html)
 设置视图的上外边距
@version  1.0.2

#### [marginTop()](View-number-marginTop.html)
 获取视图的上外边距
@version  1.0.2

#### [marginLeft(number a)](View-self-marginLeft-number.html)
 设置视图的左外边距

#### [marginLeft()](View-number-marginLeft.html)
 获取视图的左外边距

#### [marginBottom(number a)](View-self-marginBottom-number.html)
 设置视图的下外边距
@version  1.0.2

#### [marginBottom()](View-number-marginBottom.html)
 获取视图的下外边距
@version  1.0.2

#### [marginRight(number a)](View-self-marginRight-number.html)
 设置视图的右外边距
@version  1.0.2

#### [marginRight()](View-number-marginRight.html)
 获取视图的右外边距

#### [priority(number a)](View-self-priority-number.html)
 约束优先级，范围0-1000
⚠️  只能在LinearLayout中有用
@version  1.0.2

#### [priority()](View-number-priority.html)
 获取约束优先级,范围0-1000
⚠️  只能在LinearLayout中有用
@version  1.0.2

#### [weight(number a)](View-self-weight-number.html)
 约束权重（百分比），范围0-1000
⚠️  只能在LinearLayout中有用

#### [weight()](View-number-weight.html)
 获取约束权重（百分比），范围0-1000
⚠️  只能在LinearLayout中有用

#### [padding(number a, number b, number c, number d)](View-self-padding-number-number-number-number.html)
 设置视图的内边距

#### [setMaxWidth(number a)](View-self-setMaxWidth-number.html)
 设置最大宽度约束
⚠️  配合自适应使用，对于嵌套视图父视图设置该属性，子视图超出父视图范围的情况，可以导致效果和预期不一致，此时需要对父视图使用clipToBounds切割子视图，iOS默认不切割子视图
@version  1.1.5

#### [setMinWidth(number a)](View-self-setMinWidth-number.html)
 设置最小宽度约束
⚠️  配合自适应使用，对于嵌套视图父视图设置该属性，子视图超出父视图范围的情况，可以导致效果和预期不一致，此时需要对父视图使用clipToBounds切割子视图，iOS默认不切割子视图
@version  1.1.5

#### [setMaxHeight(number a)](View-self-setMaxHeight-number.html)
 设置最大高度约束
⚠️  配合自适应使用，对于嵌套视图父视图设置该属性，子视图超出父视图范围的情况，可以导致效果和预期不一致，此时需要对父视图使用clipToBounds切割子视图，iOS默认不切割子视图
@version  1.1.5

#### [setMinHeight(number a)](View-self-setMinHeight-number.html)
 设置最小高度约束
⚠️  配合自适应使用，对于嵌套视图父视图设置该属性，子视图超出父视图范围的情况，可以导致效果和预期不一致，此时需要对父视图使用clipToBounds切割子视图，iOS默认不切割子视图
@version  1.1.5

#### [superview()](View-View-superview.html)
 返回该视图的父视图对象
⚠️  window返回nil
@version  1.2.2

#### [addView([View](View.html) a)](View-self-addView-View.html)
 添加子视图
⚠️  local修饰的子视图在iOS会被不定时释放,具体参考[UI组件消失问题](../docs/UI组件消失问题.html)

#### [insertView([View](View.html) a, number b)](View-self-insertView-View-number.html)
 将视图插入到当前视图的某一个层级
⚠️  local修饰的子视图在iOS会被不定时释放,具体参考[UI组件消失问题](../docs/UI组件消失问题.html)

#### [removeFromSuper()](View-self-removeFromSuper.html)
 从父视图中移除自身

#### [removeAllSubviews()](View-self-removeAllSubviews.html)
 移除当前视图所有的子视图

#### [convertPointTo([View](View.html) a, [Point](Point.html) b)](View-Point-convertPointTo-View-Point.html)
 坐标转换
⚠️  被转换的坐标来自于自身

#### [convertPointFrom([View](View.html) a, [Point](Point.html) b)](View-Point-convertPointFrom-View-Point.html)
 坐标转换
⚠️  被转换的坐标来自于参考视图

#### [setGravity([Gravity](Gravity.html) a)](View-self-setGravity-Gravity.html)
 布局相关
⚠️  SDK>=1.0.2 只能在特殊layout中有用，eg: LinearLayout，默认吸附左上角
@version  1.0.2

#### [convertRelativePointTo([View](View.html) a, [Point](Point.html) b)](View-Point-convertRelativePointTo-View-Point.html)
 坐标转换

#### [alpha(number a)](View-self-alpha-number.html)
 设置视图透明度，范围 0 ~ 1
⚠️  在iOS,当透明度小于0.1之后，将无法响应事件

#### [alpha()](View-number-alpha.html)
 获取视图透明度

#### [hidden([boolean](boolean.html) a)](View-self-hidden-boolean.html)
 设置视图是否隐藏，默认为false，不隐藏。该方法隐藏后依然占位，如果不想占位，请使用gone

#### [hidden()](View-boolean-hidden.html)
 获取视图是否隐藏

#### [gone([boolean](boolean.html) a)](View-self-gone-boolean.html)
 设置视图是否隐藏,开启后，视图在LinearLayout中将不占位置
@version  1.2.1

#### [gone()](View-boolean-gone.html)
 获取视图是否隐藏
@version  1.2.1

#### [borderWidth(number a)](View-self-borderWidth-number.html)
 设置视图的边框宽度

#### [borderWidth()](View-number-borderWidth.html)
 获取视图的边框宽度值

#### [borderColor([Color](Color.html) a)](View-self-borderColor-Color.html)
 设置视图的边框颜色

#### [borderColor()](View-Color-borderColor.html)
 获取视图的边框颜色

#### [bgColor([Color](Color.html) a)](View-self-bgColor-Color.html)
 设置视图的背景颜色

#### [bgColor()](View-Color-bgColor.html)
 获取视图的背景颜色

#### [cornerRadius(number a)](View-self-cornerRadius-number.html)
 设置视图的圆角半径
⚠️  iOS默认不切割，使用[CornerManager](CornerManager.html)开启自动切割，调用clipToBounds手动控制是否切割，Android默认切割超出部分

#### [cornerRadius()](View-number-cornerRadius.html)
 获取视图的圆角半径,默认返回左上角

#### [setCornerRadiusWithDirection(number a, [RectCorner](RectCorner.html) b)](View-self-setCornerRadiusWithDirection-number-RectCorner.html)
 设置圆角半径，根据不同的位置
⚠️  不能与阴影连用

#### [getCornerRadiusWithDirection([RectCorner](RectCorner.html) a)](View-number-getCornerRadiusWithDirection-RectCorner.html)
 根据不同的方向获取视图圆角半径

#### [clipToBounds([boolean](boolean.html) a)](View-self-clipToBounds-boolean.html)
 设置子视图是否在view的边界内绘制
⚠️  Android：clipToBounds只能对parent使用，parent会遍历子View，让所有子View都统一clipToBounds。注：parent自己不生效，需要调用parent的parent才行。
IOS：clipToBounds只能对View自己生效

#### [notClip([boolean](boolean.html) a)](View-self-notClip-boolean.html)
 设置圆角后，是否切割，默认切割false；优化性能使用
⚠️  iOS空实现，仅Android可用，Android sdk1.5.0 默认切割子View。可以改用addCornerMask()绘制圆角遮罩

#### [addCornerMask(number a, [Color](Color.html) b, [RectCorner](RectCorner.html) c)](View-self-addCornerMask-number-Color-RectCorner.html)
 以覆盖一张中间透明周边含有指定颜色圆角的图片的方式实现圆角效果
⚠️  这是一种提高圆角切割性能的方案，对于子视图超出父视图显示的情况，不建议使用该方式。
@version  1.0.2

#### [setGradientColor([Color](Color.html) a, [Color](Color.html) b, [boolean](boolean.html) c)](View-self-setGradientColor-Color-Color-boolean.html)
 设置线性渐变色

#### [setGradientColorWithDirection([Color](Color.html) a, [Color](Color.html) b, [GradientType](GradientType.html) c)](View-self-setGradientColorWithDirection-Color-Color-GradientType.html)
 设置线性渐变色，支持正向反向

#### [enabled([boolean](boolean.html) a)](View-self-enabled-boolean.html)
 设置当前视图是否可以响应用户的点击，触摸等交互事件
⚠️  该属性关闭后，不仅会导致自身无法响应事件，而且子视图也无法响应事件。所以当业务中遇到某些控件无法响应，可以考虑是否是自身或父视图禁用了用户交互。

#### [enabled()](View-boolean-enabled.html)
 获取当前视图是否可以响应用户的点击，触摸等交互事件

#### [onClick(function a)](View-self-onClick-function.html)
 设置点击事件回调
⚠️  iOS采用的是手势监听，所以要注意事件冲突，在冲突时可使用touchEnd方法

#### [onLongPress(function a)](View-self-onLongPress-function.html)
 设置长按回调

#### ~~onTouch(function a)~~ [❌](View-self-onTouch-function.html)
 设置有坐标的点击回调
⚠️  已废弃，在需要回调点击坐标的情况下请结合实际场景使用touchBegin或者touchEnd方法

#### [hasFocus()](View-boolean-hasFocus.html)
 获取是否有焦点

#### [canFocus()](View-boolean-canFocus.html)
 判断是否能获取焦点

#### [requestFocus()](View-self-requestFocus.html)
 获取焦点

#### [cancelFocus()](View-self-cancelFocus.html)
 取消焦点

#### [touchBegin(function a)](View-self-touchBegin-function.html)
 触摸开始的回调
@version  1.2.1

#### [touchMove(function a)](View-self-touchMove-function.html)
 触摸移动中的回调
⚠️  该回调会在移动中多次调用
@version  1.2.1

#### [touchEnd(function a)](View-self-touchEnd-function.html)
 触摸结束后的回调
⚠️  该坐标是手指抬起时的坐标
@version  1.2.1

#### [touchCancel(function a)](View-self-touchCancel-function.html)
 触摸取消的回调
⚠️  该回调在用户移出当前视图时会调用
@version  1.2.1

#### [touchBeginExtension(function a)](View-self-touchBeginExtension-function.html)
 触摸开始时的回调
@version  1.2.1

#### [touchMoveExtension(function a)](View-self-touchMoveExtension-function.html)
 触摸移动时的回调
@version  1.2.1

#### [touchEndExtension(function a)](View-self-touchEndExtension-function.html)
 触摸结束时的回调
@version  1.2.1

#### [touchCancelExtension(function a)](View-self-touchCancelExtension-function.html)
 触摸取消时的回调
@version  1.2.1

#### ~~setPositionAdjustForKeyboard(boolean a)~~ [❌](View-self-setPositionAdjustForKeyboard-boolean.html)
 设置是否开启键盘出现后视图自动位移
⚠️  已废弃

#### ~~setPositionAdjustForKeyboardAndOffset(boolean a, number b)~~ [❌](View-self-setPositionAdjustForKeyboardAndOffset-boolean-number.html)
 是否开启键盘出现后视图自动位移，并可设置偏移量
⚠️  已废弃

#### [anchorPoint(number a, number b)](View-self-anchorPoint-number-number.html)
 锚点，动画作用的位置，从0~1的比例，在视图中对应位置

#### ~~transform(number a, boolean b)~~ [❌](View-self-transform-number-boolean.html)
 旋转视图,可以控制绝对旋转还是叠加旋转
⚠️  已废弃，请使用rotation方法
@version  1.0.4

#### [rotation(number a, [boolean](boolean.html) b)](View-self-rotation-number-boolean.html)
 旋转视图

#### [scale(number a, number b, [boolean](boolean.html) c)](View-self-scale-number-number-boolean.html)
 缩放视图
⚠️  参数c是iOS平台隐藏参数，默认不要传

#### [translation(number a, number b, [boolean](boolean.html) c)](View-self-translation-number-number-boolean.html)
 位移视图
⚠️  参数c是iOS隐藏属性，默认不要传

#### [transformIdentity()](View-self-transformIdentity.html)
 重置Transform

#### [removeAllAnimation()](View-self-removeAllAnimation.html)
 移除视图上的帧动画

#### [snapshot(string a)](View-string-snapshot-string.html)
 视图截屏
⚠️  请在界面绘制完毕后，再进行截图操作
@version  1.2.2

#### [addBlurEffect()](View-self-addBlurEffect.html)
 添加高斯模糊
⚠️  iOS有效，Android空实现

#### [removeBlurEffect()](View-self-removeBlurEffect.html)
 移除高斯模糊
⚠️  iOS有效，Android空实现

#### [openRipple([boolean](boolean.html) a)](View-self-openRipple-boolean.html)
 设置点击时的效果
⚠️  Android上为波纹效果，iOS上是一种灰色高亮
@version  1.0.3

#### [canEndEditing([boolean](boolean.html) a)](View-self-canEndEditing-boolean.html)
 设置是否开启点击收起键盘功能

#### [bringSubviewToFront([View](View.html) a)](View-self-bringSubviewToFront-View.html)
 将当前视图的子视图移动到所有子视图的最上层
⚠️  LinearLayout不可使用该方法。️Android不能实现将某个View放入图层下方或上方，View可以做到是通过将子视图加入顺序调换实现，LinearLayout若调换顺序，将导致布局出错

#### [sendSubviewToBack([View](View.html) a)](View-self-sendSubviewToBack-View.html)
 将子视图放到最下层
⚠️  LinearLayout不可使用该方法。️Android不能实现将某个View放入图层下方或上方，View可以做到是通过将子视图加入顺序调换实现，LinearLayout若调换顺序，将导致布局出错

#### [bgImage(string a)](View-self-bgImage-string.html)
 给视图设置背景图片
⚠️  背景图片只支持本地资源
@version  1.2.3

#### ~~addShadow(Color a, Size b, number c, number d, boolean e)~~ [❌](View-self-addShadow-Color-Size-number-number-boolean.html)
 给视图添加矩形或圆形阴影
@version  1.2.9

#### [setShadow([Size](Size.html) a, [float](float.html) b, [float](float.html) c)](View-self-setShadow-Size-float-float.html)
 设置视图阴影
⚠️  1.cornerRadius+Shadow 使用时:
 1)不能对同一个View用ClipToBounds()，否则无效;
 2)Android 给子View使用Shadow，子View不能充满容器，否则阴影被Parent切割
 2.setCornerRadiusWithDirection 禁止与Shadow连用;
 3.阴影的View有Z轴高度，会遮挡没有Z轴高度的同层View

@version  1.5.0

#### [onDetachedView(function a)](View-self-onDetachedView-function.html)
 子视图从父视图移除时的回调
@version  Android 1.3.0，IOS 1.5.0

#### [startAnimation([canvas](canvas.html) a)](View-self-startAnimation-canvas.html)
 开始画布动画(Canvas)，不会影响布局
⚠️  不可使用FrameAnimation和Animation
@version  1.3.0

#### [clearAnimation()](View-self-clearAnimation.html)
 停止View里的画布动画
⚠️  非画布动画不会停止
@version  1.3.0

