title: StyleString:showAsImage(Size a)
comments: false
---

<div style="width: 160px; float:right;  margin: auto">![StyleString-boolean-showAsImage-SizeDemo](/pictures/StyleString-boolean-showAsImage-SizeDemo.png)</div>

# 示例程序
 可使用[扫码工具](../docs/scanApp.html)，扫描右侧二维码，快速查看Demo效果
 [点击查看StyleString-boolean-showAsImage-Size的Demo](StyleString-boolean-showAsImage-SizeDemo.lua.html)

# 简介
以Image的形式展示，常用于图文混排

以Image的形式展示，前提是当前内容为图片网络路径或本地路径，且以图片形式展示后，背景色，下划线，字体等样式无法设置
- @param a Size 图片大小
- @return 返回图片是否设置成功
⚠️  使用场景：用于向字符串中间插入图片进行展示
