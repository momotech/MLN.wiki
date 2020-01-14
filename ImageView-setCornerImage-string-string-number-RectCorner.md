title: ImageView:setCornerImage(string a, string b, number c, RectCorner d)
comments: false
---

# 简介
设置图片及占位图，并且切割圆角

该方法会在第一次加载图片时异步将图片裁剪出相应圆角，之后再次加载不在需要额外处理。
- @param a string 本地图片path或网络图片URL
- @param b string 占位图path或者URL
- @param c number 圆角大小
- @param d RectCorner 圆角位置枚举，详情见[RectCorner](RectCorner.html)
- @note  用于改善图片圆角切割带来的性能问题，多图片圆角推荐使用
- @version  1.1.0
