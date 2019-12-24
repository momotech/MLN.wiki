# 继承关系 
> [StyleString](https://github.com/momotech/MLN/wiki/StyleString) 

# 简介
富文本字符串，即带属性的字符串，除了内容之外会携带这些内容的展示样式


# 构造方法
 [StyleString](https://github.com/momotech/MLN/wiki/StyleString-StyleString-StyleString-string)(string a)
 创建富文本字符串

# API
#### [fontName](https://github.com/momotech/MLN/wiki/StyleString-self-fontName-string)(string a)
 设置字体名称
<br>⚠️  Android的这个接口，系统要求api28以上，Android版本8.2以下的手机都不生效

#### [setFontNameForRange](https://github.com/momotech/MLN/wiki/StyleString-self-setFontNameForRange-string-number-number)(string a, number b, number c)
 给指定内容设置字体
<br>⚠️  如果此方法与setFontName同时使用，应先调用fontName方法，并且Android的这个接口，系统要求api28以上，Android版本8.2以下的手机都不生效

#### [setFontSizeForRange](https://github.com/momotech/MLN/wiki/StyleString-self-setFontSizeForRange-number-number-number)(number a, number b, number c)
 为指定范围内的字符设置字体大小
<br>⚠️  如果此方法与setFontSize同时使用，应先调用setFontSize方法

#### [fontSize](https://github.com/momotech/MLN/wiki/StyleString-self-fontSize-number)(number a)
 为字符串设置字体大小

#### [fontStyle](https://github.com/momotech/MLN/wiki/StyleString-self-fontStyle-FontStyle)([FontStyle](https://github.com/momotech/MLN/wiki/FontStyle) a)
 字体样式

#### [setFontStyleForRange](https://github.com/momotech/MLN/wiki/StyleString-self-setFontStyleForRange-number-number-number)(number a, number b, number c)
 给部分内容设置字体样式
<br>⚠️  如果此方法与setFontStyle同时使用，应先调用fontStyle方法

#### [fontColor](https://github.com/momotech/MLN/wiki/StyleString-self-fontColor-Color)([Color](https://github.com/momotech/MLN/wiki/Color) a)
 字体颜色

#### [setFontColorForRange](https://github.com/momotech/MLN/wiki/StyleString-self-setFontColorForRange-Color-number-number)([Color](https://github.com/momotech/MLN/wiki/Color) a, number b, number c)
 给部分内容设置颜色
<br>⚠️  如果此方法与fontColor同时使用，应先调用fontColor方法

#### [backgroundColor](https://github.com/momotech/MLN/wiki/StyleString-self-backgroundColor-Color)([Color](https://github.com/momotech/MLN/wiki/Color) a)
 背景颜色

#### [setBackgroundColorForRange](https://github.com/momotech/MLN/wiki/StyleString-self-setBackgroundColorForRange-Color-number-number)([Color](https://github.com/momotech/MLN/wiki/Color) a, number b, number c)
 给部分内容设置背景颜色
<br>⚠️  如果此方法与backgroundColor同时使用，应先调用backgroundColor方法

#### [underline](https://github.com/momotech/MLN/wiki/StyleString-self-underline-UnderlineStyle)([UnderlineStyle](https://github.com/momotech/MLN/wiki/UnderlineStyle) a)
 设置下划线
<br>⚠️  

#### [setUnderlineForRange](https://github.com/momotech/MLN/wiki/StyleString-self-setUnderlineForRange-UnderlineStyle-number-number)([UnderlineStyle](https://github.com/momotech/MLN/wiki/UnderlineStyle) a, number b, number c)
 给部分内容设置下划线
<br>⚠️  如果此方法与underline同时使用，应先调用underline方法

#### [showAsImage](https://github.com/momotech/MLN/wiki/StyleString-boolean-showAsImage-Size)([Size](https://github.com/momotech/MLN/wiki/Size) a)
 以Image的形式展示，常用于图文混排
<br>⚠️  使用场景：用于向字符串中间插入图片进行展示

#### [append](https://github.com/momotech/MLN/wiki/StyleString-self-append-StyleString)(StyleString a)
 尾部追加StyleString

#### [calculateSize](https://github.com/momotech/MLN/wiki/StyleString-Size-calculateSize-number)(number a)
 计算显示该内容需要的最小尺寸
<br>⚠️  此方法在iOS上算的不准，可能导致iOS上 用来设置label宽度时，文字被截断。
iOS上建议使用StringUtil:sizeWithContentFontSize方法；
另外，如果是用于 label 布局，推荐使用线性布局。

#### [setText](https://github.com/momotech/MLN/wiki/StyleString-self-setText-string)(string a)
 设置文本内容

