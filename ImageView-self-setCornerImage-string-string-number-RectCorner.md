# 简介
设置图片及占位图，并且切割圆角

该方法会在第一次加载图片时异步将图片裁剪出相应圆角，之后再次加载不在需要额外处理。
- @param image string 支持加载网络图片，本地文件图片，工程文件图片，和原生工程内图片
- @param holder string 仅支持加载本地文件图片，工程文件图片，和原生工程内图片
- @param corner number 圆角大小
- @param direct RectCorner 圆角位置枚举，详情见[RectCorner](RectCorner)

⚠️  用于改善图片圆角切割带来的性能问题，多图片圆角推荐使用
