# 继承关系 
> [Style](https://github.com/momotech/MLN/wiki/Style) 

# 简介
样式

样式
# API
#### [keyboard](https://github.com/momotech/MLN/wiki/Style-self-keyboard-number)(number offset)
 对目标view位移，让其位于键盘上方。

#### [keyboardDismiss](https://github.com/momotech/MLN/wiki/Style-self-keyboardDismiss-boolean)([boolean](https://github.com/momotech/MLN/wiki/boolean) auto)
 收起键盘

#### [watch](https://github.com/momotech/MLN/wiki/Style-self-watch-string-function)(string var, function callback)
 观察对象

#### [ID](https://github.com/momotech/MLN/wiki/Style-self-ID-string)(string id)
 设置视图id

#### [style](https://github.com/momotech/MLN/wiki/Style-self-style-table)([table](https://github.com/momotech/MLN/wiki/table) style)
 设置视图样式

#### [subs](https://github.com/momotech/MLN/wiki/Style-self-subs-View)([View](https://github.com/momotech/MLN/wiki/View) subview)
 添加子视图

#### [subviews](https://github.com/momotech/MLN/wiki/Style-self-subviews-View)([View](https://github.com/momotech/MLN/wiki/View) subview)
 添加子视图

#### [bind](https://github.com/momotech/MLN/wiki/Style-self-bind-function)(function func)
 bind

#### [alpha](https://github.com/momotech/MLN/wiki/Style-self-alpha-number)(number value)
 设置视图透明度，范围 0 ~ 1

⚠️  在iOS,当透明度小于0.1之后，将无法响应事件

#### [borderWidth](https://github.com/momotech/MLN/wiki/Style-self-borderWidth-number)(number value)
 设置视图的边框宽度

#### [borderColor](https://github.com/momotech/MLN/wiki/Style-self-borderColor-Color)([Color](https://github.com/momotech/MLN/wiki/Color) color)
 设置视图的边框颜色

#### [borderColor](https://github.com/momotech/MLN/wiki/Style-self-borderColor-number-number-number-number)(number red, number green, number blue, number alpha)
 设置视图的边框颜色

#### [borderColor](https://github.com/momotech/MLN/wiki/Style-self-borderColor-number-number)(number hex, number alpha)
 设置视图的边框颜色

#### [bgColor](https://github.com/momotech/MLN/wiki/Style-self-bgColor-Color)([Color](https://github.com/momotech/MLN/wiki/Color) color)
 设置视图的背景颜色

#### [bgColor](https://github.com/momotech/MLN/wiki/Style-self-bgColor-number-number-number-number)(number red, number green, number blue, number alpha)
 设置视图的背景颜色

#### [bgColor](https://github.com/momotech/MLN/wiki/Style-self-bgColor-number-number)(number hex, number alpha)
 设置视图的背景颜色

#### [cornerRadius](https://github.com/momotech/MLN/wiki/Style-self-cornerRadius-number)(number radius)
 设置视图的圆角半径

#### [cornerRadius](https://github.com/momotech/MLN/wiki/Style-self-cornerRadius-number-RectCorner)(number radius, [RectCorner](https://github.com/momotech/MLN/wiki/RectCorner) corner)
 设置圆角半径，根据不同的位置

⚠️  不能与阴影连用

#### [clipToChildren](https://github.com/momotech/MLN/wiki/Style-self-clipToChildren-boolean)([boolean](https://github.com/momotech/MLN/wiki/boolean) isClip)
 设置子视图是否在view的边界内绘制

⚠️  clipToChildren只能对parent使用，parent会遍历子View，让所有子View都统一clip。注：parent自己不生效，需要调用parent的parent才行。

#### [notClip](https://github.com/momotech/MLN/wiki/Style-self-notClip-boolean)([boolean](https://github.com/momotech/MLN/wiki/boolean) noClip)
 设置圆角后，是否切割，默认切割false；优化性能使用

⚠️  iOS空实现，仅Android可用，Android sdk1.5.0 默认切割子View。可以改用addCornerMask()绘制圆角遮罩

#### [cornerRadius](https://github.com/momotech/MLN/wiki/Style-self-cornerRadius-number-Color-RectCorner)(number cornerRadius, [Color](https://github.com/momotech/MLN/wiki/Color) maskColor, [RectCorner](https://github.com/momotech/MLN/wiki/RectCorner) corners)
 以覆盖一张中间透明周边含有指定颜色圆角的图片的方式实现圆角效果

⚠️  这是一种提高圆角切割性能的方案，对于子视图超出父视图显示的情况，不建议使用该方式。

#### [gradientColor](https://github.com/momotech/MLN/wiki/Style-self-gradientColor-Color-Color-boolean)([Color](https://github.com/momotech/MLN/wiki/Color) startColor, [Color](https://github.com/momotech/MLN/wiki/Color) endColor, [boolean](https://github.com/momotech/MLN/wiki/boolean) isVertical)
 设置线性渐变色

#### [gradientColor](https://github.com/momotech/MLN/wiki/Style-self-gradientColor-Color-Color-GradientType)([Color](https://github.com/momotech/MLN/wiki/Color) startColor, [Color](https://github.com/momotech/MLN/wiki/Color) endColor, [GradientType](https://github.com/momotech/MLN/wiki/GradientType) type)
 设置线性渐变色，支持正向反向

#### [enabled](https://github.com/momotech/MLN/wiki/Style-self-enabled-boolean)([boolean](https://github.com/momotech/MLN/wiki/boolean) usable)
 设置当前视图是否可以响应用户的点击，触摸等交互事件

⚠️  该属性关闭后，不仅会导致自身无法响应事件，而且子视图也无法响应事件。所以当业务中遇到某些控件无法响应，可以考虑是否是自身或父视图禁用了用户交互。

#### [onClick](https://github.com/momotech/MLN/wiki/Style-self-onClick-function)(function callback)
 设置点击事件回调

⚠️  iOS采用的是手势监听，所以要注意事件冲突，在冲突时可使用touchEnd方法

#### [onLongPress](https://github.com/momotech/MLN/wiki/Style-self-onLongPress-function)(function callback)
 设置长按回调

#### ~~onTouch(function callback)~~ [❌](https://github.com/momotech/MLN/wiki/Style-self-onTouch-function)
 设置有坐标的点击回调

⚠️  已废弃，在需要回调点击坐标的情况下请结合实际场景使用touchBegin或者touchEnd方法

#### [cancelFocus](https://github.com/momotech/MLN/wiki/Style-self-cancelFocus)()
 取消焦点

#### [anchorPoint](https://github.com/momotech/MLN/wiki/Style-self-anchorPoint-number-number)(number x, number y)
 锚点，动画作用的位置，从0~1的比例，在视图中对应位置

#### [rotation](https://github.com/momotech/MLN/wiki/Style-self-rotation-number-boolean)(number rotate, [boolean](https://github.com/momotech/MLN/wiki/boolean) notAdding)
 旋转视图

#### [scale](https://github.com/momotech/MLN/wiki/Style-self-scale-number-number-boolean)(number x, number y, [boolean](https://github.com/momotech/MLN/wiki/boolean) add)
 缩放视图

⚠️  参数c是iOS平台隐藏参数，默认不要传

#### [translation](https://github.com/momotech/MLN/wiki/Style-self-translation-number-number-boolean)(number x, number y, [boolean](https://github.com/momotech/MLN/wiki/boolean) add)
 位移视图

⚠️  参数c是iOS隐藏属性，默认不要传

#### [transformIdentity](https://github.com/momotech/MLN/wiki/Style-self-transformIdentity)()
 重置Transform

#### [removeAllAnimation](https://github.com/momotech/MLN/wiki/Style-self-removeAllAnimation)()
 移除视图上的帧动画

#### [snapshot](https://github.com/momotech/MLN/wiki/Style-string-snapshot-string)(string filename)
 视图截屏

⚠️  请在界面绘制完毕后，再进行截图操作

#### [addBlurEffect](https://github.com/momotech/MLN/wiki/Style-self-addBlurEffect)()
 添加高斯模糊

⚠️  iOS有效，Android空实现

#### [removeBlurEffect](https://github.com/momotech/MLN/wiki/Style-self-removeBlurEffect)()
 移除高斯模糊

⚠️  iOS有效，Android空实现

#### [openRipple](https://github.com/momotech/MLN/wiki/Style-self-openRipple-boolean)([boolean](https://github.com/momotech/MLN/wiki/boolean) open)
 设置点击时的效果

⚠️  Android上为波纹效果，iOS上是一种灰色高亮

#### [canEndEditing](https://github.com/momotech/MLN/wiki/Style-self-canEndEditing-boolean)([boolean](https://github.com/momotech/MLN/wiki/boolean) open)
 设置是否开启点击收起键盘功能

#### [bgImage](https://github.com/momotech/MLN/wiki/Style-self-bgImage-string)(string imageName)
 给视图设置背景图片

⚠️  背景图片只支持本地资源

#### [shadow](https://github.com/momotech/MLN/wiki/Style-self-shadow-Size-number-number)([Size](https://github.com/momotech/MLN/wiki/Size) shadowOffset, number shadowRadius, number opacity)
 设置视图阴影

⚠️  1.cornerRadius+Shadow 使用时:
 2)Android 给子View使用Shadow，子View不能充满容器，否则阴影被Parent切割
 2.setCornerRadiusWithDirection 禁止与Shadow连用;
 3.阴影的View有Z轴高度，会遮挡没有Z轴高度的同层View


#### [onDetachedView](https://github.com/momotech/MLN/wiki/Style-self-onDetachedView-function)(function callback)
 子视图从父视图移除时的回调

#### [startAnimation](https://github.com/momotech/MLN/wiki/Style-self-startAnimation-CanvasAnimation)([CanvasAnimation](https://github.com/momotech/MLN/wiki/CanvasAnimation) animation)
 开始画布动画(CanvasAnimation)，不会影响布局

⚠️  不可使用FrameAnimation和Animation

#### [clearAnimation](https://github.com/momotech/MLN/wiki/Style-self-clearAnimation)()
 停止View里的画布动画

⚠️  非画布动画不会停止

#### [width](https://github.com/momotech/MLN/wiki/Style-self-width-number)(number size)
 设置视图宽度

#### [widthPercent](https://github.com/momotech/MLN/wiki/Style-self-widthPercent-number)(number sizePercent)
 设置视图宽度百分比

#### [maxWidth](https://github.com/momotech/MLN/wiki/Style-self-maxWidth-number)(number value)
 设置最大宽度

#### [minWidth](https://github.com/momotech/MLN/wiki/Style-self-minWidth-number)(number value)
 设置最小宽度

#### [maxWidth](https://github.com/momotech/MLN/wiki/Style-self-maxWidth-number)(number value)
 设置最大宽度

#### [minWidth](https://github.com/momotech/MLN/wiki/Style-self-minWidth-number)(number value)
 设置最小宽度

#### [height](https://github.com/momotech/MLN/wiki/Style-self-height-number)(number size)
 设置视图高度

#### [heightPercent](https://github.com/momotech/MLN/wiki/Style-self-heightPercent-number)(number sizePercent)
 设置视图高度百分比

#### [maxHeight](https://github.com/momotech/MLN/wiki/Style-self-maxHeight-number)(number value)
 设置最大高度

#### [minHeight](https://github.com/momotech/MLN/wiki/Style-self-minHeight-number)(number value)
 设置最小高度

#### [maxHeight](https://github.com/momotech/MLN/wiki/Style-self-maxHeight-number)(number value)
 设置最大高度

#### [minHeight](https://github.com/momotech/MLN/wiki/Style-self-minHeight-number)(number value)
 设置最小高度

#### [margin](https://github.com/momotech/MLN/wiki/Style-self-margin-number-number-number-number)(number top, number right, number bottom, number left)
 设置视图的外边距

#### [top](https://github.com/momotech/MLN/wiki/Style-self-top-number)(number value)
 设置视图的上外边距

#### [left](https://github.com/momotech/MLN/wiki/Style-self-left-number)(number value)
 设置视图的左外边距

#### [bottom](https://github.com/momotech/MLN/wiki/Style-self-bottom-number)(number value)
 设置视图的下外边距

#### [right](https://github.com/momotech/MLN/wiki/Style-self-right-number)(number value)
 设置视图的右外边距

#### [padding](https://github.com/momotech/MLN/wiki/Style-self-padding-number-number-number-number)(number top, number right, number bottom, number left)
 设置视图的内边距

#### [paddingTop](https://github.com/momotech/MLN/wiki/Style-self-paddingTop-number)(number value)
 设置视图的上内边距

#### [paddingLeft](https://github.com/momotech/MLN/wiki/Style-self-paddingLeft-number)(number value)
 设置视图的左内边距

#### [paddingBottom](https://github.com/momotech/MLN/wiki/Style-self-paddingBottom-number)(number value)
 设置视图的下内边距

#### [paddingRight](https://github.com/momotech/MLN/wiki/Style-self-paddingRight-number)(number value)
 设置视图的右内边距

#### [positionTop](https://github.com/momotech/MLN/wiki/Style-self-positionTop-number)(number value)
 设置视图的上边位置

#### [positionLeft](https://github.com/momotech/MLN/wiki/Style-self-positionLeft-number)(number value)
 设置视图的左边位置

#### [positionBottom](https://github.com/momotech/MLN/wiki/Style-self-positionBottom-number)(number value)
 设置视图的下边位置

#### [positionRight](https://github.com/momotech/MLN/wiki/Style-self-positionRight-number)(number value)
 设置视图的右边位置

#### [positionType](https://github.com/momotech/MLN/wiki/Style-self-positionType-PositionType)([PositionType](https://github.com/momotech/MLN/wiki/PositionType) value)
 设置位置的类型

#### [crossSelf](https://github.com/momotech/MLN/wiki/Style-self-crossSelf-CrossAxis)([CrossAxis](https://github.com/momotech/MLN/wiki/CrossAxis) align)
 设置视图在交叉轴上对齐方式

#### [crossSelf](https://github.com/momotech/MLN/wiki/Style-self-crossSelf-CrossAxis)([CrossAxis](https://github.com/momotech/MLN/wiki/CrossAxis) align)
 设置视图在交叉轴上对齐方式

#### [basis](https://github.com/momotech/MLN/wiki/Style-self-basis-number)(number value)
 设置视图在主轴上的默认大小

#### [grow](https://github.com/momotech/MLN/wiki/Style-self-grow-number)(number value)
 视图在主轴上剩余空间的填充值

#### [shrink](https://github.com/momotech/MLN/wiki/Style-self-shrink-number)(number value)
 父级没有剩余空间，则此元素的收缩因子

#### [display](https://github.com/momotech/MLN/wiki/Style-self-display-boolean)([boolean](https://github.com/momotech/MLN/wiki/boolean) value)
 视图是否可见

#### [text](https://github.com/momotech/MLN/wiki/Style-self-text-string)(string content)
 设置文本内容

#### [textAlign](https://github.com/momotech/MLN/wiki/Style-self-textAlign-TextAlign)([TextAlign](https://github.com/momotech/MLN/wiki/TextAlign) align)
 设置文字对齐方式，参见[TextAlign](TextAlign)

#### [fontSize](https://github.com/momotech/MLN/wiki/Style-self-fontSize-number)(number size)
 设置字体大小

#### [textColor](https://github.com/momotech/MLN/wiki/Style-self-textColor-Color)([Color](https://github.com/momotech/MLN/wiki/Color) color)
 设置文字颜色

#### [lines](https://github.com/momotech/MLN/wiki/Style-self-lines-number)(number num)
 设置展示的最大行数，默认只展示一行

⚠️  0代表最大行数不限制。当lines传入0时，Label的BreakMode会强制改为Clipping切割模式

#### [breakMode](https://github.com/momotech/MLN/wiki/Style-self-breakMode-BreakMode)([BreakMode](https://github.com/momotech/MLN/wiki/BreakMode) mode)
 设置文字截断样式，参见[BreakMode](BreakMode)的枚举值

⚠️  在多行情况下，当设置Start或Middle时，会强制改为Clipping切割模式

#### [styleText](https://github.com/momotech/MLN/wiki/Style-self-styleText-StyleString)(StyleString styleString)
 设置富文本，详情参见[StyleString](StyleString)

⚠️  iOS设置该属性会清空之前设置的属性

#### [padding](https://github.com/momotech/MLN/wiki/Style-self-padding-number-number-number-number)(number top, number right, number bottom, number left)
 设置文字内容距边界距离

#### ~~setTextBold()~~ [❌](https://github.com/momotech/MLN/wiki/Style-self-setTextBold)
 设置文字粗体

⚠️  弃用, 请使用setTextFontStyle方法

#### [setTextFontStyle](https://github.com/momotech/MLN/wiki/Style-self-setTextFontStyle-FontStyle)([FontStyle](https://github.com/momotech/MLN/wiki/FontStyle) style)
 设置字体样式

#### [fontNameSize](https://github.com/momotech/MLN/wiki/Style-self-fontNameSize-string-number)(string name, number size)
 设置自定义字体

#### ~~setAutoFit(boolean isFit)~~ [❌](https://github.com/momotech/MLN/wiki/Style-self-setAutoFit-boolean)
 是否使用文本自适应

⚠️  该已弃用，请使用新布局的WrapContent

#### [setWrapContent](https://github.com/momotech/MLN/wiki/Style-self-setWrapContent-boolean)([boolean](https://github.com/momotech/MLN/wiki/boolean) isWrap)
 包裹内容，即大小按照文本内容自适应, setWrapContent(true)与width(MeasurementType.WRAP_CONTENT) && height(MeasurementType.WRAP_CONTENT)等效

⚠️  当label同时设置setWrapContent方法及width(10):height(10)的情况下，展示效果取决于设置的先后顺序。如：当label设置了setWrapContent(true)之后设置width(10):height(10)，label宽度为10、高度为10；当设置width(10):height(10)固定宽高后设置WrapContent,即以setWrapContent设置为准

#### [setLineSpacing](https://github.com/momotech/MLN/wiki/Style-self-setLineSpacing-number)(number spacing)
 设置多行文本之间行间距

#### [a_setIncludeFontPadding](https://github.com/momotech/MLN/wiki/Style-self-a_setIncludeFontPadding-boolean)([boolean](https://github.com/momotech/MLN/wiki/boolean) bool)
 设置是否在文字上面和下面添加一点额外的padding

⚠️  仅android有效，ios空实现

#### [contentMode](https://github.com/momotech/MLN/wiki/Style-self-contentMode-ContentMode)([ContentMode](https://github.com/momotech/MLN/wiki/ContentMode) contentMode)
 设置图片的填充模式

⚠️  默认为SCALE_ASPECT_FIT，详情参见[ContentMode](ContentMode)；模式要在设置图片前设置，不建议动态修改

#### [lazyLoad](https://github.com/momotech/MLN/wiki/Style-self-lazyLoad-boolean)([boolean](https://github.com/momotech/MLN/wiki/boolean) lazyLoad)
 设置在滚动控件中，滚动时是否加载图片，默认为true不加载

⚠️  该属性为Android端特性，iOS设置时无效果

#### [startAnimationImages](https://github.com/momotech/MLN/wiki/Style-self-startAnimationImages-table-number-boolean)([table](https://github.com/momotech/MLN/wiki/table) images, number during, [boolean](https://github.com/momotech/MLN/wiki/boolean) isRepeat)
 开始播放图片的帧动画，支持本地及网络图片

#### [stopAnimationImages](https://github.com/momotech/MLN/wiki/Style-self-stopAnimationImages)()
 停止播放图片的帧动画

#### [isAnimating](https://github.com/momotech/MLN/wiki/Style-boolean-isAnimating)()
 是否正在播放图片帧动画

#### [image](https://github.com/momotech/MLN/wiki/Style-self-image-string)(string url)
 可以设置网络或本地图片

#### [setImageUrl](https://github.com/momotech/MLN/wiki/Style-self-setImageUrl-string-string)(string image, string holder)
 设置图片及占位图

#### [setCornerImage](https://github.com/momotech/MLN/wiki/Style-self-setCornerImage-string-string-number-RectCorner)(string image, string holder, number corner, [RectCorner](https://github.com/momotech/MLN/wiki/RectCorner) direct)
 设置图片及占位图，并且切割圆角

⚠️  用于改善图片圆角切割带来的性能问题，多图片圆角推荐使用

#### [setImageWithCallback](https://github.com/momotech/MLN/wiki/Style-self-setImageWithCallback-string-string-function)(string image, string holder, function callback)
 设置图片、占位图及回调

#### [setNineImage](https://github.com/momotech/MLN/wiki/Style-self-setNineImage-string)(string image)
 加载.9图

⚠️  Android为drawable目录下相对路径，无后缀，iOS需要使用带.9名称后缀图片

#### [blurImage](https://github.com/momotech/MLN/wiki/Style-self-blurImage-number-boolean)(number number, [boolean](https://github.com/momotech/MLN/wiki/boolean) bool)
 设置ImageView高斯模糊效果

⚠️  iOS下为全ImageView模糊，提高效率，故需要ImageView设置填充模式

#### ~~addView(View view)~~ [❌](https://github.com/momotech/MLN/wiki/Style-self-addView-View)
 添加子视图

#### [placeholder](https://github.com/momotech/MLN/wiki/Style-self-placeholder-string)(string placeholder)
 设置占位文字

#### [placeholderColor](https://github.com/momotech/MLN/wiki/Style-self-placeholderColor-Color)([Color](https://github.com/momotech/MLN/wiki/Color) placeholderColor)
 设置占位文字颜色

#### [textColor](https://github.com/momotech/MLN/wiki/Style-self-textColor-Color)([Color](https://github.com/momotech/MLN/wiki/Color) textColor)
 设置文本颜色

#### [fontSize](https://github.com/momotech/MLN/wiki/Style-self-fontSize-number)(number fontSize)
 设置文字大小

#### [inputMode](https://github.com/momotech/MLN/wiki/Style-self-inputMode-EditTextViewInputMode)([EditTextViewInputMode](https://github.com/momotech/MLN/wiki/EditTextViewInputMode) inputMode)
 设置输入模式

#### [passwordMode](https://github.com/momotech/MLN/wiki/Style-self-passwordMode-boolean)([boolean](https://github.com/momotech/MLN/wiki/boolean) passwordMode)
 设置密码模式

⚠️  输入字符以*号显示，可正常获取输入内容，如需限制输入内容，可自行制定规则。（PS: 两端只有单行模式支持密码输入，iOS输入文本的情况下，切换为密码模式后初次输入会将光标置于行尾 ）

#### [returnMode](https://github.com/momotech/MLN/wiki/Style-self-returnMode-ReturnType)([ReturnType](https://github.com/momotech/MLN/wiki/ReturnType) returnMode)
 设置键盘返回按钮模式，只在单行模式有效

#### [textAlign](https://github.com/momotech/MLN/wiki/Style-self-textAlign-TextAlign)([TextAlign](https://github.com/momotech/MLN/wiki/TextAlign) textAlign)
 设置文本对其方式

#### [maxBytes](https://github.com/momotech/MLN/wiki/Style-self-maxBytes-number)(number maxBytes)
 设置最大字节数

⚠️  最大字节数，汉字两个字节，表情四个字节(组合表情占据4个以上字节)，其他一个字节

#### [maxLength](https://github.com/momotech/MLN/wiki/Style-self-maxLength-number)(number maxLength)
 设置最大字符数

#### [maxLength](https://github.com/momotech/MLN/wiki/Style-number-maxLength)()
 返回最大字符数

#### [text](https://github.com/momotech/MLN/wiki/Style-self-text-string)(string text)
 设置文本内容

#### [fontNameSize](https://github.com/momotech/MLN/wiki/Style-self-fontNameSize-string-number)(string fontName, number fontSize)
 设置字体及大小

#### [singleLine](https://github.com/momotech/MLN/wiki/Style-self-singleLine-boolean)([boolean](https://github.com/momotech/MLN/wiki/boolean) single)
 单行模式

⚠️  单行模式，需要先调用，再设置其他属性，否则可能导致展示异常

#### [setBeginChangingCallback](https://github.com/momotech/MLN/wiki/Style-self-setBeginChangingCallback-function)(function beginChangeCallback)
 设置内容开始改变的回调

#### [setDidChangingCallback](https://github.com/momotech/MLN/wiki/Style-self-setDidChangingCallback-function)(function didChangingCallback)
 设置文字已经修改的回调

#### [setEndChangedCallback](https://github.com/momotech/MLN/wiki/Style-self-setEndChangedCallback-function)(function endChangeCallback)
 设置内容修改完毕的回调

#### [setReturnCallback](https://github.com/momotech/MLN/wiki/Style-self-setReturnCallback-function)(function returnCallback)
 设置点击键盘'Return'按钮的回调

#### [setCanEdit](https://github.com/momotech/MLN/wiki/Style-self-setCanEdit-boolean)([boolean](https://github.com/momotech/MLN/wiki/boolean) canEdit)
 设置文本是否可编辑

#### [padding](https://github.com/momotech/MLN/wiki/Style-self-padding-number-number-number-number)(number top, number right, number bottom, number left)
 设置view的内边距

#### [dismissKeyboard](https://github.com/momotech/MLN/wiki/Style-self-dismissKeyboard)()
 取消键盘显示

#### [showKeyboard](https://github.com/momotech/MLN/wiki/Style-self-showKeyboard)()
 弹出键盘显示

#### [setCursorColor](https://github.com/momotech/MLN/wiki/Style-self-setCursorColor-Color)([Color](https://github.com/momotech/MLN/wiki/Color) cursorColor)
 设置光标颜色

#### [mainAxis](https://github.com/momotech/MLN/wiki/Style-self-mainAxis-MainAxis)([MainAxis](https://github.com/momotech/MLN/wiki/MainAxis) align)
 设置主轴内对齐方式

#### [crossAxis](https://github.com/momotech/MLN/wiki/Style-self-crossAxis-CrossAxis)([CrossAxis](https://github.com/momotech/MLN/wiki/CrossAxis) align)
 设置交叉轴内对齐方式

#### [crossContent](https://github.com/momotech/MLN/wiki/Style-self-crossContent-CrossAxis)([CrossAxis](https://github.com/momotech/MLN/wiki/CrossAxis) align)
 wrap换行模式，设置多行的整体，在交叉轴内对齐方式

#### [wrap](https://github.com/momotech/MLN/wiki/Style-self-wrap-Wrap)([Wrap](https://github.com/momotech/MLN/wiki/Wrap) wrap)
 主轴上，子View支持换行排列

#### [wrap](https://github.com/momotech/MLN/wiki/Style-self-wrap-Wrap)([Wrap](https://github.com/momotech/MLN/wiki/Wrap) wrap)
 主轴上，子View支持换行排列

