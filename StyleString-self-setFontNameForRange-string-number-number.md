title: StyleString:setFontNameForRange(string a, number b, number c)
comments: false
---

# 简介
给指定内容设置字体

- @param a string 字体名称，如平方字体：PingFangSC-Regular
- @param b number 指定范围的起始位置索引
- @param c number 指定范围的字符长度
⚠️  如果此方法与setFontName同时使用，应先调用fontName方法，并且Android的这个接口，系统要求api28以上，Android版本8.2以下的手机都不生效
