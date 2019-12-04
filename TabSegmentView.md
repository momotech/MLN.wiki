# 继承关系 
> [TabSegmentView](https://github.com/momotech/MLN/wiki/TabSegmentView) <font color=#FF1493 >extends</font> [View](https://github.com/momotech/MLN/wiki/View) 

# 简介
标签切换控件


# 构造方法
 [TabSegmentView([Rect](https://github.com/momotech/MLN/wiki/Rect) a, [Array](https://github.com/momotech/MLN/wiki/Array) b, [Color](https://github.com/momotech/MLN/wiki/Color) c)](https://github.com/momotech/MLN/wiki/TabSegmentView-self-TabSegmentView-Rect-Array-Color)
 构造方法

# API
#### [currentIndex(number a)](https://github.com/momotech/MLN/wiki/TabSegmentView-self-currentIndex-number)
 设置当前的页数

#### [currentIndex()](https://github.com/momotech/MLN/wiki/TabSegmentView-number-currentIndex)
 获取当前的选中页

#### [normalFontSize(number a)](https://github.com/momotech/MLN/wiki/TabSegmentView-self-normalFontSize-number)
 设置默认字体大小

#### [normalFontSize()](https://github.com/momotech/MLN/wiki/TabSegmentView-number-normalFontSize)
 获取默认字体大小

#### [selectScale(number a)](https://github.com/momotech/MLN/wiki/TabSegmentView-self-selectScale-number)
 设置选中时放大比例
⚠️  在有必要修改时，尽量在创建完就进行设置

#### [selectScale()](https://github.com/momotech/MLN/wiki/TabSegmentView-number-selectScale)
 获取选中时的放大比例

#### [tintColor([Color](https://github.com/momotech/MLN/wiki/Color) a)](https://github.com/momotech/MLN/wiki/TabSegmentView-self-tintColor-Color)
 设置字体颜色
⚠️  该控件不支持颜色渐变

#### [tintColor()](https://github.com/momotech/MLN/wiki/TabSegmentView-Color-tintColor)
 获取当前设置的字体颜色

#### [selectedColor([Color](https://github.com/momotech/MLN/wiki/Color) a)](https://github.com/momotech/MLN/wiki/TabSegmentView-self-selectedColor-Color)
 设置选中tab字体颜色
@version  sdk 1.3.1

#### [relatedToViewPager([ViewPager](https://github.com/momotech/MLN/wiki/ViewPager) a, [boolean](https://github.com/momotech/MLN/wiki/boolean) b)](https://github.com/momotech/MLN/wiki/TabSegmentView-self-relatedToViewPager-ViewPager-boolean)
 与ViewPager绑定，实现联动效果
⚠️  当前选中的索引数会同步给ViewPager

#### [setCurrentIndexAnimated(number a, [boolean](https://github.com/momotech/MLN/wiki/boolean) b)](https://github.com/momotech/MLN/wiki/TabSegmentView-self-setCurrentIndexAnimated-number-boolean)
 切换选中的标签索引
⚠️  默认无动画

#### [setTapTitleAtIndex(string a, number b)](https://github.com/momotech/MLN/wiki/TabSegmentView-self-setTapTitleAtIndex-string-number)
 修改某个标签索引的标题

#### [setTapBadgeNumAtIndex(number a, number b)](https://github.com/momotech/MLN/wiki/TabSegmentView-self-setTapBadgeNumAtIndex-number-number)
 设置某个标签的标注数

#### [setTapBadgeTitleAtIndex(string a, number b)](https://github.com/momotech/MLN/wiki/TabSegmentView-self-setTapBadgeTitleAtIndex-string-number)
 设置标注文本

#### ~~setRedDotHiddenAtIndex(number a, boolean b)~~ [❌](https://github.com/momotech/MLN/wiki/TabSegmentView-self-setRedDotHiddenAtIndex-number-boolean)
 改变红点状态
⚠️  该方法命名有歧义，目前已废弃，如有需求，请使用changeRedDotStatusAtIndex方法，参数一致

#### [changeRedDotStatusAtIndex(number a, [boolean](https://github.com/momotech/MLN/wiki/boolean) b)](https://github.com/momotech/MLN/wiki/TabSegmentView-self-changeRedDotStatusAtIndex-number-boolean)
 改变红点状态
@version  1.2.8

#### [setTabSelectedListener(function a)](https://github.com/momotech/MLN/wiki/TabSegmentView-self-setTabSelectedListener-function)
 设置标签切换后的回调
⚠️  点击当前的不回调

#### [setItemTabClickListener(function a)](https://github.com/momotech/MLN/wiki/TabSegmentView-self-setItemTabClickListener-function)
 设置标签点击的回调
⚠️  该回调会在每一次点击后触发
@version  1.1.8

#### [setAlignment([TabSegmentAlignment](https://github.com/momotech/MLN/wiki/TabSegmentAlignment) a)](https://github.com/momotech/MLN/wiki/TabSegmentView-self-setAlignment-TabSegmentAlignment)
 设置控件的布局样式，默认居左
⚠️  该属性仅在标签占位小于总宽度的时候有效，而且居左布局基本无意义
@version  1.1.8

#### [setTabSpacing(number a)](https://github.com/momotech/MLN/wiki/TabSegmentView-self-setTabSpacing-number)
 设置标签之间的间距，单位dp
@version  1.1.9

#### [indicatorColor([Color](https://github.com/momotech/MLN/wiki/Color) a)](https://github.com/momotech/MLN/wiki/TabSegmentView-self-indicatorColor-Color)
 设置indicator 颜色
@version  sdk1.5.0

