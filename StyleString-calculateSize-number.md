title: StyleString:calculateSize(number a)
comments: false
---

# 简介
计算显示该内容需要的最小尺寸

- @param a number 限定显示当前内容的最大宽度
- @return 返回显示当前内容所需要的最小尺寸(Size)
- @note  此方法在iOS上算的不准，可能导致iOS上 用来设置label宽度时，文字被截断。
iOS上建议使用StringUtil:sizeWithContentFontSize方法；
另外，如果是用于 label 布局，推荐使用线性布局。
