# 继承关系 
> [ImageView](https://github.com/momotech/MLN/wiki/ImageView) <font color=#FF1493 >extends</font> [View](https://github.com/momotech/MLN/wiki/View) 

# 简介
图片展示类控件，目前两端支持自适应尺寸，前提是一边固定，SDK根据图片比例自行计算另一边的尺寸

用于本地或者网络图片展示，可以添加点击事件

⚠️  非容器视图，不可以添加子视图

# 构造方法
 [ImageView](https://github.com/momotech/MLN/wiki/ImageView-self-ImageView)()
 创建图片展示控件实例

 [ImageView](https://github.com/momotech/MLN/wiki/ImageView-self-ImageView-string)(string url)
 创建图片展示控件实例

# API
#### [ID](https://github.com/momotech/MLN/wiki/ImageView-self-ID-string)(string id)
 设置视图id

#### [bind](https://github.com/momotech/MLN/wiki/ImageView-self-bind-function)(function func)
 bind

#### [contentMode](https://github.com/momotech/MLN/wiki/ImageView-self-contentMode-ContentMode)([ContentMode](https://github.com/momotech/MLN/wiki/ContentMode) contentMode)
 设置图片的填充模式

⚠️  默认为SCALE_ASPECT_FIT，详情参见[ContentMode](ContentMode)；模式要在设置图片前设置，不建议动态修改

#### [contentMode](https://github.com/momotech/MLN/wiki/ImageView-number-contentMode)()
 获取图片填充模式

⚠️  默认为SCALE_ASPECT_FIT，详情参见[ContentMode](ContentMode)

#### [lazyLoad](https://github.com/momotech/MLN/wiki/ImageView-self-lazyLoad-boolean)([boolean](https://github.com/momotech/MLN/wiki/boolean) lazyLoad)
 设置在滚动控件中，滚动时是否加载图片，默认为true不加载

⚠️  该属性为Android端特性，iOS设置时无效果

#### [lazyLoad](https://github.com/momotech/MLN/wiki/ImageView-boolean-lazyLoad)()
 获取在滚动控件中，滚动时是否加载图片，默认为true不加载

⚠️  该属性为Android端特性，iOS设置时无效果

#### [startAnimationImages](https://github.com/momotech/MLN/wiki/ImageView-self-startAnimationImages-table-number-boolean)([table](https://github.com/momotech/MLN/wiki/table) images, number during, [boolean](https://github.com/momotech/MLN/wiki/boolean) isRepeat)
 开始播放图片的帧动画，支持本地及网络图片

#### [stopAnimationImages](https://github.com/momotech/MLN/wiki/ImageView-self-stopAnimationImages)()
 停止播放图片的帧动画

#### [isAnimating](https://github.com/momotech/MLN/wiki/ImageView-boolean-isAnimating)()
 是否正在播放图片帧动画

#### [image](https://github.com/momotech/MLN/wiki/ImageView-self-image-string)(string url)
 可以设置网络或本地图片

#### [setImageUrl](https://github.com/momotech/MLN/wiki/ImageView-self-setImageUrl-string-string)(string image, string holder)
 设置图片及占位图

#### [setCornerImage](https://github.com/momotech/MLN/wiki/ImageView-self-setCornerImage-string-string-number-RectCorner)(string image, string holder, number corner, [RectCorner](https://github.com/momotech/MLN/wiki/RectCorner) direct)
 设置图片及占位图，并且切割圆角

⚠️  用于改善图片圆角切割带来的性能问题，多图片圆角推荐使用

#### [setImageWithCallback](https://github.com/momotech/MLN/wiki/ImageView-self-setImageWithCallback-string-string-function)(string image, string holder, function callback)
 设置图片、占位图及回调

#### [setNineImage](https://github.com/momotech/MLN/wiki/ImageView-self-setNineImage-string)(string image)
 加载.9图

⚠️  Android为drawable目录下相对路径，无后缀，iOS需要使用带.9名称后缀图片

#### [blurImage](https://github.com/momotech/MLN/wiki/ImageView-self-blurImage-number-boolean)(number number, [boolean](https://github.com/momotech/MLN/wiki/boolean) bool)
 设置ImageView高斯模糊效果

⚠️  iOS下为全ImageView模糊，提高效率，故需要ImageView设置填充模式

#### ~~addView(View view)~~ [❌](https://github.com/momotech/MLN/wiki/ImageView-self-addView-View)
 添加子视图

