# 继承关系 
> [StyleString](https://github.com/momotech/MLN/wiki/StyleString) 

# 简介
富文本字符串，即带属性的字符串，除了内容之外会携带这些内容的展示样式


# 构造方法
 [StyleString(string a)](https://github.com/momotech/MLN/wiki/StyleString-StyleString-StyleString-string)
 创建富文本字符串

# API
#### [fontName(string a)](https://github.com/momotech/MLN/wiki/StyleString-self-fontName-string)
 设置字体名称
⚠️  Android的这个接口，系统要求api28以上，Android版本8.2以下的手机都不生效

#### [setFontNameForRange(string a, number b, number c)](https://github.com/momotech/MLN/wiki/StyleString-self-setFontNameForRange-string-number-number)
 给指定内容设置字体
⚠️  如果此方法与setFontName同时使用，应先调用fontName方法，并且Android的这个接口，系统要求api28以上，Android版本8.2以下的手机都不生效

#### [setFontSizeForRange(number a, number b, number c)](https://github.com/momotech/MLN/wiki/StyleString-self-setFontSizeForRange-number-number-number)
 为指定范围内的字符设置字体大小
⚠️  如果此方法与setFontSize同时使用，应先调用setFontSize方法

#### [fontSize(number a)](https://github.com/momotech/MLN/wiki/StyleString-self-fontSize-number)
 为字符串设置字体大小

#### [fontStyle([FontStyle](https://github.com/momotech/MLN/wiki/FontStyle) a)](https://github.com/momotech/MLN/wiki/StyleString-self-fontStyle-FontStyle)
 字体样式

#### [setFontStyleForRange(number a, number b, number c)](https://github.com/momotech/MLN/wiki/StyleString-self-setFontStyleForRange-number-number-number)
 给部分内容设置字体样式
⚠️  如果此方法与setFontStyle同时使用，应先调用fontStyle方法

#### [fontColor([Color](https://github.com/momotech/MLN/wiki/Color) a)](https://github.com/momotech/MLN/wiki/StyleString-self-fontColor-Color)
 字体颜色

#### [setFontColorForRange([Color](https://github.com/momotech/MLN/wiki/Color) a, number b, number c)](https://github.com/momotech/MLN/wiki/StyleString-self-setFontColorForRange-Color-number-number)
 给部分内容设置颜色
⚠️  如果此方法与fontColor同时使用，应先调用fontColor方法

#### [backgroundColor([Color](https://github.com/momotech/MLN/wiki/Color) a)](https://github.com/momotech/MLN/wiki/StyleString-self-backgroundColor-Color)
 背景颜色

#### [setBackgroundColorForRange([Color](https://github.com/momotech/MLN/wiki/Color) a, number b, number c)](https://github.com/momotech/MLN/wiki/StyleString-self-setBackgroundColorForRange-Color-number-number)
 给部分内容设置背景颜色
⚠️  如果此方法与backgroundColor同时使用，应先调用backgroundColor方法

#### [underline([UnderlineStyle](https://github.com/momotech/MLN/wiki/UnderlineStyle) a)](https://github.com/momotech/MLN/wiki/StyleString-self-underline-UnderlineStyle)
 设置下划线
⚠️  

#### [setUnderlineForRange([UnderlineStyle](https://github.com/momotech/MLN/wiki/UnderlineStyle) a, number b, number c)](https://github.com/momotech/MLN/wiki/StyleString-self-setUnderlineForRange-UnderlineStyle-number-number)
 给部分内容设置下划线
⚠️  如果此方法与underline同时使用，应先调用underline方法

#### [showAsImage([Size](https://github.com/momotech/MLN/wiki/Size) a)](https://github.com/momotech/MLN/wiki/StyleString-boolean-showAsImage-Size)
 以Image的形式展示，常用于图文混排
⚠️  使用场景：用于向字符串中间插入图片进行展示

#### [append(StyleString a)](https://github.com/momotech/MLN/wiki/StyleString-self-append-StyleString)
 尾部追加StyleString

#### [calculateSize(number a)](https://github.com/momotech/MLN/wiki/StyleString-Size-calculateSize-number)
 计算显示该内容需要的最小尺寸
⚠️  此方法在iOS上算的不准，可能导致iOS上 用来设置label宽度时，文字被截断。
iOS上建议使用StringUtil:sizeWithContentFontSize方法；
另外，如果是用于 label 布局，推荐使用线性布局。

#### [setText(string a)](https://github.com/momotech/MLN/wiki/StyleString-self-setText-string)
 设置文本内容

