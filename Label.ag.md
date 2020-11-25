[点击查看Label的Demo](https://github.com/momotech/MLN/wiki/LabelDemo.ag)
# 继承关系 
> [Label](https://github.com/momotech/MLN/wiki/Label.ag) <font color=#FF1493 >extends</font> [View](https://github.com/momotech/MLN/wiki/View.ag) 

# 简介
文本展示控件


⚠️  注意：由于iOS Label在固定高度情况下渲染空间不足时，不会渲染剩下的行数，Android会继续渲染并存在截断现象，故，如果出现iOS和Android行数不一致情况，请将高度设置为能够容下足够行数的高度

# 构造方法
 [Label](https://github.com/momotech/MLN/wiki/Label-Label-Label)()
 创建文本展示控件

 [Label](https://github.com/momotech/MLN/wiki/Label-Label-Label-string)(string text)
 创建文本展示控件

# API
#### [text](https://github.com/momotech/MLN/wiki/Label-self-text-string)(string content)
 设置文本内容

#### [text](https://github.com/momotech/MLN/wiki/Label-string-text)()
 获取当前文本内容

#### [textAlign](https://github.com/momotech/MLN/wiki/Label-self-textAlign-TextAlign)([TextAlign](https://github.com/momotech/MLN/wiki/TextAlign.ag) align)
 设置文字对齐方式，参见[TextAlign](TextAlign)

#### [textAlign](https://github.com/momotech/MLN/wiki/Label-TextAlign-textAlign)()
 获取文字对齐方式，参见[TextAlign](TextAlign)

#### [fontSize](https://github.com/momotech/MLN/wiki/Label-self-fontSize-number)(number size)
 设置字体大小

#### [fontSize](https://github.com/momotech/MLN/wiki/Label-number-fontSize)()
 获取字体大小

#### [textColor](https://github.com/momotech/MLN/wiki/Label-self-textColor-Color)([Color](https://github.com/momotech/MLN/wiki/Color.ag) color)
 设置文字颜色

#### [textColor](https://github.com/momotech/MLN/wiki/Label-Color-textColor)()
 获取文字颜色

#### [lines](https://github.com/momotech/MLN/wiki/Label-self-lines-number)(number num)
 设置展示的最大行数，默认只展示一行

⚠️  0代表最大行数不限制。当lines传入0时，Label的BreakMode会强制改为Clipping切割模式

#### [lines](https://github.com/momotech/MLN/wiki/Label-number-lines)()
 获取展示的最大行数

#### [breakMode](https://github.com/momotech/MLN/wiki/Label-self-breakMode-BreakMode)([BreakMode](https://github.com/momotech/MLN/wiki/BreakMode.ag) mode)
 设置文字截断样式，参见[BreakMode](BreakMode)的枚举值

⚠️  在多行情况下，当设置Start或Middle时，会强制改为Clipping切割模式

#### [breakMode](https://github.com/momotech/MLN/wiki/Label-BreakMode-breakMode)()
 获取文字截断样式，参见[BreakMode](BreakMode)的枚举值

#### [styleText](https://github.com/momotech/MLN/wiki/Label-self-styleText-StyleString)(StyleString styleString)
 设置富文本，详情参见[StyleString](StyleString)

⚠️  设置富文本会清空普通文本

#### [styleText](https://github.com/momotech/MLN/wiki/Label-StyleString-styleText)()
 获取富文本，详情参见[StyleString](StyleString)

#### [fontNameSize](https://github.com/momotech/MLN/wiki/Label-self-fontNameSize-string-number)(string name, number size)
 设置自定义字体

#### [setLineSpacing](https://github.com/momotech/MLN/wiki/Label-self-setLineSpacing-number)(number spacing)
 设置多行文本之间行间距

#### [setTextFontStyle](https://github.com/momotech/MLN/wiki/Label-self-setTextFontStyle-FontStyle)([FontStyle](https://github.com/momotech/MLN/wiki/FontStyle.ag) style)
 设置字体样式

