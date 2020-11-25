# 简介
以覆盖一张中间透明周边含有指定颜色圆角的图片的方式实现圆角效果，性能最高，但使用场景限制性强

- @param cornerRadius number cornerRadius:圆角半径
- @param maskColor Color maskColor:圆角遮罩的颜色
- @param corners RectCorner 指定含有圆角的位置，并且可以通过与方式指定多个圆角，具体枚举值见[RectCorner](RectCorner)

⚠️  这是一种提高圆角切割性能的方案(Android/iOS端都是)，但是使用场景限制性强，当背景不是纯色，或含有透明度时，达不到预期效果。
其他情况下，建议使用看效果是否达到预期。
