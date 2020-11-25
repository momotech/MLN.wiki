# 继承关系 
> [View](https://github.com/momotech/MLN/wiki/View.ag) 

# 简介
所有视图的基类，提供通用方法

主要包含布局方法类（如宽高等设置），事件方法类（如点击事件等），渲染方法类（如背景色等），和生命周期方法

⚠️  不支持构造函数
# API
#### [ID](https://github.com/momotech/MLN/wiki/View-self-ID-string)(string id)
 设置视图id

#### [style](https://github.com/momotech/MLN/wiki/View-self-style-table)([table](https://github.com/momotech/MLN/wiki/table.ag) style)
 设置视图样式

#### [watch](https://github.com/momotech/MLN/wiki/View-self-watch-string-function)(string var, function callback)
 观察数据修改，并回调；监听最后一个key的值变化(eg:若监听Model.data.key，则只有key值变化时才会回调)

#### [watch](https://github.com/momotech/MLN/wiki/View-self-watch-string-WatchContext-function)(string var, [WatchContext](https://github.com/momotech/MLN/wiki/WatchContext.ag) context, function callback)
 观察数据修改，并回调；监听最后一个key的值变化(eg:若监听Model.data.key，则只有key值变化时才会回调)

#### [watch](https://github.com/momotech/MLN/wiki/View-self-watch-string-function-function)(string var, function filterFunc, function callback)
 观察数据修改，并回调；监听最后一个key的值变化(eg:若监听Model.data.key，则只有key值变化时才会回调)

#### [width](https://github.com/momotech/MLN/wiki/View-self-width-number)(number size)
 设置视图宽度

#### [width](https://github.com/momotech/MLN/wiki/View-number-width)()
 获取视图宽度

#### [widthAuto](https://github.com/momotech/MLN/wiki/View-self-widthAuto)()
 设置视图宽度自适应

#### [widthPercent](https://github.com/momotech/MLN/wiki/View-self-widthPercent-number)(number sizePercent)
 设置视图宽度占父视图百分比

#### [widthPercent](https://github.com/momotech/MLN/wiki/View-number-widthPercent)()
 获取视图宽度占父视图百分比

#### [maxWidth](https://github.com/momotech/MLN/wiki/View-self-maxWidth-number)(number value)
 设置最大宽度

#### [maxWidth](https://github.com/momotech/MLN/wiki/View-number-maxWidth)()
 获取最大宽度

#### [minWidth](https://github.com/momotech/MLN/wiki/View-self-minWidth-number)(number value)
 设置最小宽度

#### [minWidth](https://github.com/momotech/MLN/wiki/View-number-minWidth)()
 获取最小宽度

#### [height](https://github.com/momotech/MLN/wiki/View-self-height-number)(number size)
 设置视图高度

#### [height](https://github.com/momotech/MLN/wiki/View-number-height)()
 获取视图高度

#### [heightAuto](https://github.com/momotech/MLN/wiki/View-self-heightAuto)()
 设置视图高度自适应

#### [heightPercent](https://github.com/momotech/MLN/wiki/View-self-heightPercent-number)(number sizePercent)
 设置视图高度百分比

#### [heightPercent](https://github.com/momotech/MLN/wiki/View-number-heightPercent)()
 获取视图高度

#### [maxHeight](https://github.com/momotech/MLN/wiki/View-self-maxHeight-number)(number value)
 设置最大高度

#### [maxHeight](https://github.com/momotech/MLN/wiki/View-number-maxHeight)()
 获取最大高度

#### [minHeight](https://github.com/momotech/MLN/wiki/View-self-minHeight-number)(number value)
 设置最小高度

#### [minHeight](https://github.com/momotech/MLN/wiki/View-number-minHeight)()
 获取最小高度

#### [margin](https://github.com/momotech/MLN/wiki/View-self-margin-number-number-number-number)(number top, number right, number bottom, number left)
 设置视图的外边距

#### [top](https://github.com/momotech/MLN/wiki/View-self-top-number)(number value)
 设置视图的上外边距

#### [top](https://github.com/momotech/MLN/wiki/View-number-top)()
 获取视图的上外边距

#### [left](https://github.com/momotech/MLN/wiki/View-self-left-number)(number value)
 设置视图的左外边距

#### [left](https://github.com/momotech/MLN/wiki/View-number-left)()
 获取视图的左外边距

#### [bottom](https://github.com/momotech/MLN/wiki/View-self-bottom-number)(number value)
 设置视图的下外边距

#### [bottom](https://github.com/momotech/MLN/wiki/View-number-bottom)()
 获取视图的下外边距

#### [right](https://github.com/momotech/MLN/wiki/View-self-right-number)(number value)
 设置视图的右外边距

#### [right](https://github.com/momotech/MLN/wiki/View-number-right)()
 获取视图的右外边距

#### [padding](https://github.com/momotech/MLN/wiki/View-self-padding-number-number-number-number)(number top, number right, number bottom, number left)
 设置视图的内边距

#### [paddingTop](https://github.com/momotech/MLN/wiki/View-self-paddingTop-number)(number value)
 设置视图的上内边距

#### [paddingTop](https://github.com/momotech/MLN/wiki/View-number-paddingTop)()
 获取视图的上内边距

#### [paddingLeft](https://github.com/momotech/MLN/wiki/View-self-paddingLeft-number)(number value)
 设置视图的左内边距

#### [paddingLeft](https://github.com/momotech/MLN/wiki/View-number-paddingLeft)()
 获取视图的左内边距

#### [paddingBottom](https://github.com/momotech/MLN/wiki/View-self-paddingBottom-number)(number value)
 设置视图的下内边距

#### [paddingBottom](https://github.com/momotech/MLN/wiki/View-number-paddingBottom)()
 获取视图的下内边距

#### [paddingRight](https://github.com/momotech/MLN/wiki/View-self-paddingRight-number)(number value)
 设置视图的右内边距

#### [paddingRight](https://github.com/momotech/MLN/wiki/View-number-paddingRight)()
 获取视图的右内边距

#### [positionType](https://github.com/momotech/MLN/wiki/View-self-positionType-PositionType)([PositionType](https://github.com/momotech/MLN/wiki/PositionType.ag) value)
 设置位置的类型

#### [positionType](https://github.com/momotech/MLN/wiki/View-number-positionType)()
 获取位置的类型

#### [positionTop](https://github.com/momotech/MLN/wiki/View-self-positionTop-number)(number value)
 设置视图的上边位置

#### [positionTop](https://github.com/momotech/MLN/wiki/View-number-positionTop)()
 获取视图的上边位置

#### [positionLeft](https://github.com/momotech/MLN/wiki/View-self-positionLeft-number)(number value)
 设置视图的左边位置

#### [positionLeft](https://github.com/momotech/MLN/wiki/View-number-positionLeft)()
 获取视图的左边位置

#### [positionBottom](https://github.com/momotech/MLN/wiki/View-self-positionBottom-number)(number value)
 设置视图的下边位置

#### [positionBottom](https://github.com/momotech/MLN/wiki/View-number-positionBottom)()
 获取视图的下边位置

#### [positionRight](https://github.com/momotech/MLN/wiki/View-self-positionRight-number)(number value)
 设置视图的右边位置

#### [positionRight](https://github.com/momotech/MLN/wiki/View-number-positionRight)()
 获取视图的右边位置

#### [crossSelf](https://github.com/momotech/MLN/wiki/View-self-crossSelf-CrossAxis)([CrossAxis](https://github.com/momotech/MLN/wiki/CrossAxis.ag) align)
 设置视图在交叉轴上对齐方式

#### [crossSelf](https://github.com/momotech/MLN/wiki/View-number-crossSelf)()
 获取视图在交叉轴上对齐方式

#### [basis](https://github.com/momotech/MLN/wiki/View-self-basis-number)(number value)
 设置视图在主轴上的默认大小

#### [basis](https://github.com/momotech/MLN/wiki/View-number-basis)()
 获取视图在主轴上的默认大小

#### [grow](https://github.com/momotech/MLN/wiki/View-self-grow-number)(number value)
 视图在主轴上剩余空间的填充值

#### [grow](https://github.com/momotech/MLN/wiki/View-number-grow)()
 获取视图在主轴上剩余空间的填充值

#### [shrink](https://github.com/momotech/MLN/wiki/View-self-shrink-number)(number value)
 父级没有剩余空间，则此元素的收缩因子

#### [shrink](https://github.com/momotech/MLN/wiki/View-number-shrink)()
 获取此视图的收缩因子

#### [display](https://github.com/momotech/MLN/wiki/View-self-display-boolean)([boolean](https://github.com/momotech/MLN/wiki/boolean.ag) value)
 视图是否可见

#### [display](https://github.com/momotech/MLN/wiki/View-boolean-display)()
 获取视图是否可见

#### [hidden](https://github.com/momotech/MLN/wiki/View-self-hidden-boolean)([boolean](https://github.com/momotech/MLN/wiki/boolean.ag) value)
 视图是否隐藏

#### [hidden](https://github.com/momotech/MLN/wiki/View-boolean-hidden)()
 获取视图是否隐藏

#### [superview](https://github.com/momotech/MLN/wiki/View-View-superview)()
 返回该视图的父视图对象

#### [removeFromSuper](https://github.com/momotech/MLN/wiki/View-self-removeFromSuper)()
 从父视图中移除自身

#### [alpha](https://github.com/momotech/MLN/wiki/View-self-alpha-number)(number value)
 设置视图透明度，取值范围[0,1]

⚠️  在iOS,当透明度小于0.1之后，将无法响应事件

#### [alpha](https://github.com/momotech/MLN/wiki/View-number-alpha)()
 获取视图透明度，取值范围[0,1]

#### [borderWidth](https://github.com/momotech/MLN/wiki/View-self-borderWidth-number)(number value)
 设置视图的边框宽度

#### [borderWidth](https://github.com/momotech/MLN/wiki/View-number-borderWidth)()
 获取视图的边框宽度值

#### [borderColor](https://github.com/momotech/MLN/wiki/View-self-borderColor-Color)([Color](https://github.com/momotech/MLN/wiki/Color.ag) color)
 设置视图的边框颜色

#### [borderColor](https://github.com/momotech/MLN/wiki/View-self-borderColor-number-number-number-number)(number red, number green, number blue, number alpha)
 设置视图的边框颜色

#### [borderColor](https://github.com/momotech/MLN/wiki/View-self-borderColor-number-number)(number hex, number alpha)
 设置视图的边框颜色

#### [borderColor](https://github.com/momotech/MLN/wiki/View-Color-borderColor)()
 获取视图的边框颜色

#### [bgColor](https://github.com/momotech/MLN/wiki/View-self-bgColor-Color)([Color](https://github.com/momotech/MLN/wiki/Color.ag) color)
 设置视图的背景颜色

#### [bgColor](https://github.com/momotech/MLN/wiki/View-self-bgColor-number-number-number-number)(number red, number green, number blue, number alpha)
 设置视图的背景颜色

#### [bgColor](https://github.com/momotech/MLN/wiki/View-self-bgColor-number-number)(number hex, number alpha)
 设置视图的背景颜色

#### [bgColor](https://github.com/momotech/MLN/wiki/View-Color-bgColor)()
 获取视图的背景颜色

#### [cornerRadius](https://github.com/momotech/MLN/wiki/View-self-cornerRadius-number)(number radius)
 设置视图的圆角半径，取值范围[0,∞)

⚠️  不能与阴影连用
当设置的半径值超过视图自身宽|高一半时，会自动将半径处理为视图自身宽|高一半

#### [cornerRadius](https://github.com/momotech/MLN/wiki/View-number-cornerRadius)()
 获取视图的圆角半径,默认返回左上角

#### [cornerRadius](https://github.com/momotech/MLN/wiki/View-self-cornerRadius-number-RectCorner)(number radius, [RectCorner](https://github.com/momotech/MLN/wiki/RectCorner.ag) corner)
 设置圆角半径，根据不同的位置

⚠️  不能与阴影连用
当设置的半径值超过视图自身宽|高一半时，会自动将半径处理为视图自身宽|高一半

#### [getCornerRadiusWithDirection](https://github.com/momotech/MLN/wiki/View-number-getCornerRadiusWithDirection-RectCorner)([RectCorner](https://github.com/momotech/MLN/wiki/RectCorner.ag) corner)
 根据不同的方向获取视图圆角半径

#### [clipToChildren](https://github.com/momotech/MLN/wiki/View-self-clipToChildren-boolean)([boolean](https://github.com/momotech/MLN/wiki/boolean.ag) isClip)
 设置子视图是否在view的边界内绘制

⚠️  clipToChildren只能对parent使用，parent会遍历子View，让所有子View都统一clip。
注：parent自己不生效，需要调用parent的parent才行。

#### [cornerRadius](https://github.com/momotech/MLN/wiki/View-self-cornerRadius-number-Color-RectCorner)(number cornerRadius, [Color](https://github.com/momotech/MLN/wiki/Color.ag) maskColor, [RectCorner](https://github.com/momotech/MLN/wiki/RectCorner.ag) corners)
 以覆盖一张中间透明周边含有指定颜色圆角的图片的方式实现圆角效果，性能最高，但使用场景限制性强

⚠️  这是一种提高圆角切割性能的方案(Android/iOS端都是)，但是使用场景限制性强，当背景不是纯色，或含有透明度时，达不到预期效果。
其他情况下，建议使用看效果是否达到预期。

#### [gradientColor](https://github.com/momotech/MLN/wiki/View-self-gradientColor-Color-Color-boolean)([Color](https://github.com/momotech/MLN/wiki/Color.ag) startColor, [Color](https://github.com/momotech/MLN/wiki/Color.ag) endColor, [boolean](https://github.com/momotech/MLN/wiki/boolean.ag) isVertical)
 设置线性渐变色

#### [gradientColor](https://github.com/momotech/MLN/wiki/View-self-gradientColor-Color-Color-GradientType)([Color](https://github.com/momotech/MLN/wiki/Color.ag) startColor, [Color](https://github.com/momotech/MLN/wiki/Color.ag) endColor, [GradientType](https://github.com/momotech/MLN/wiki/GradientType.ag) type)
 设置线性渐变色，支持正向反向

#### [addBlurEffect](https://github.com/momotech/MLN/wiki/View-self-addBlurEffect)()
 添加高斯模糊

⚠️  iOS有效，Android无效

#### [removeBlurEffect](https://github.com/momotech/MLN/wiki/View-self-removeBlurEffect)()
 移除高斯模糊

⚠️  iOS有效，Android无效

#### [bgImage](https://github.com/momotech/MLN/wiki/View-self-bgImage-string)(string imageName)
 给视图设置背景图片

⚠️  背景图片只支持本地资源

#### [shadow](https://github.com/momotech/MLN/wiki/View-self-shadow-number-number-number-number)(number offsetX, number offsetY, number shadowRadius, number opacity)
 设置视图阴影

⚠️  1.cornerRadius+Shadow 使用时:
 2)Android 给子View使用Shadow，子View不能充满容器，否则阴影被Parent切割
 2.setCornerRadiusWithDirection 禁止与Shadow连用;
 3.阴影的View有Z轴高度，会遮挡没有Z轴高度的同层View


#### [anchorPoint](https://github.com/momotech/MLN/wiki/View-self-anchorPoint-number-number)(number x, number y)
 锚点，动画作用的位置，取值范围[0,1]

#### [rotation](https://github.com/momotech/MLN/wiki/View-self-rotation-number-boolean)(number rotate, [boolean](https://github.com/momotech/MLN/wiki/boolean.ag) add)
 旋转视图

#### [scale](https://github.com/momotech/MLN/wiki/View-self-scale-number-number-boolean)(number x, number y, [boolean](https://github.com/momotech/MLN/wiki/boolean.ag) add)
 缩放视图

#### [translation](https://github.com/momotech/MLN/wiki/View-self-translation-number-number-boolean)(number x, number y, [boolean](https://github.com/momotech/MLN/wiki/boolean.ag) add)
 位移视图

⚠️  参数c是iOS隐藏属性，默认不要传

#### [transformIdentity](https://github.com/momotech/MLN/wiki/View-self-transformIdentity)()
 重置旋转、缩放和位移值

#### [openRipple](https://github.com/momotech/MLN/wiki/View-self-openRipple-boolean)([boolean](https://github.com/momotech/MLN/wiki/boolean.ag) open)
 设置点击时的效果

⚠️  Android上为波纹效果，iOS上是一种灰色高亮

#### [enabled](https://github.com/momotech/MLN/wiki/View-self-enabled-boolean)([boolean](https://github.com/momotech/MLN/wiki/boolean.ag) usable)
 设置当前视图是否可以响应用户的点击，触摸等交互事件

⚠️  该属性关闭后，不仅会导致自身无法响应事件，而且子视图也无法响应事件。所以当业务中遇到某些控件无法响应，可以考虑是否是自身或父视图禁用了用户交互。

#### [enabled](https://github.com/momotech/MLN/wiki/View-boolean-enabled)()
 获取当前视图是否可以响应用户的点击，触摸等交互事件

#### [onClick](https://github.com/momotech/MLN/wiki/View-self-onClick-function)(function callback)
 设置点击事件回调

⚠️  iOS采用的是手势监听，所以要注意事件冲突，在冲突时可使用touchEnd方法

#### [onLongPress](https://github.com/momotech/MLN/wiki/View-self-onLongPress-function)(function callback)
 设置长按回调

#### [touchBegin](https://github.com/momotech/MLN/wiki/View-self-touchBegin-function)(function callback)
 触摸开始的回调

#### [touchMove](https://github.com/momotech/MLN/wiki/View-self-touchMove-function)(function callback)
 触摸移动中的回调

⚠️  该回调会在移动中多次调用

#### [touchEnd](https://github.com/momotech/MLN/wiki/View-self-touchEnd-function)(function callback)
 触摸结束后的回调

⚠️  该坐标是手指抬起时的坐标

#### [touchCancel](https://github.com/momotech/MLN/wiki/View-self-touchCancel-function)(function callback)
 触摸取消的回调

⚠️  该回调在用户移出当前视图时会调用

#### [scaleBegin](https://github.com/momotech/MLN/wiki/View-self-scaleBegin-function)(function callback)
 设置缩放手势回调，当设置后，视图会处理两指缩放手势，并在开始时回调

#### [scaling](https://github.com/momotech/MLN/wiki/View-self-scaling-function)(function callback)
 设置缩放手势回调，当设置后，视图会处理两指缩放手势，并在缩放时回调

#### [scaleEnd](https://github.com/momotech/MLN/wiki/View-self-scaleEnd-function)(function callback)
 设置缩放手势回调，当设置后，视图会处理两指缩放手势，并在缩放结束时回调

#### [notDispatch](https://github.com/momotech/MLN/wiki/View-self-notDispatch-boolean)([boolean](https://github.com/momotech/MLN/wiki/boolean.ag) notDispatch)
 设置是否拦截手势

#### [notDispatch](https://github.com/momotech/MLN/wiki/View-boolean-notDispatch)()
 获取是否拦截

#### [willPushCallback](https://github.com/momotech/MLN/wiki/View-self-willPushCallback-function)(function callback)
 页面将要push的回调

#### [didPushCallback](https://github.com/momotech/MLN/wiki/View-self-didPushCallback-function)(function callback)
 页面push完成的回调

#### [willPopCallback](https://github.com/momotech/MLN/wiki/View-self-willPopCallback-function)(function callback)
 页面将要pop的回调

#### [didPopCallback](https://github.com/momotech/MLN/wiki/View-self-didPopCallback-function)(function callback)
 页面pop完成的回调

#### [onDetachedView](https://github.com/momotech/MLN/wiki/View-self-onDetachedView-function)(function callback)
 子视图从父视图移除时的回调

#### [keyboard](https://github.com/momotech/MLN/wiki/View-self-keyboard-number)(number offset)
 对目标view位移，让其位于键盘上方。

#### [keyboard](https://github.com/momotech/MLN/wiki/View-self-keyboard-number-string)(number offset, string id)
 当前焦点id的view上移，让其位于键盘上方。

#### [keyboardDismiss](https://github.com/momotech/MLN/wiki/View-self-keyboardDismiss-boolean)([boolean](https://github.com/momotech/MLN/wiki/boolean.ag) auto)
 收起键盘

#### [convertPointTo](https://github.com/momotech/MLN/wiki/View-Point-convertPointTo-View-Point)([View](https://github.com/momotech/MLN/wiki/View.ag) otherView, [Point](https://github.com/momotech/MLN/wiki/Point.ag) point)
 将自身某点的坐标换算到参考视图的坐标中

#### [convertPointFrom](https://github.com/momotech/MLN/wiki/View-Point-convertPointFrom-View-Point)([View](https://github.com/momotech/MLN/wiki/View.ag) otherView, [Point](https://github.com/momotech/MLN/wiki/Point.ag) point)
 将参考视图的点坐标换算到自身的坐标中

#### [hasFocus](https://github.com/momotech/MLN/wiki/View-boolean-hasFocus)()
 获取是否有焦点

#### [canFocus](https://github.com/momotech/MLN/wiki/View-boolean-canFocus)()
 判断是否能获取焦点

#### [requestFocus](https://github.com/momotech/MLN/wiki/View-self-requestFocus)()
 获取焦点

#### [cancelFocus](https://github.com/momotech/MLN/wiki/View-self-cancelFocus)()
 取消焦点

#### [snapshot](https://github.com/momotech/MLN/wiki/View-string-snapshot-string)(string filename)
 视图截屏

⚠️  请在界面绘制完毕后，再进行截图操作

#### [canEndEditing](https://github.com/momotech/MLN/wiki/View-self-canEndEditing-boolean)([boolean](https://github.com/momotech/MLN/wiki/boolean.ag) open)
 设置是否开启点击收起键盘功能

