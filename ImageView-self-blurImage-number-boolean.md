title: ImageView:blurImage(number a, boolean b)
comments: false
---

# 简介
设置ImageView高斯模糊效果

- @param a number 高斯模糊程度 0 ~ 25，数值越大，模糊越明显
- @param b boolean true：采用处理图片高斯模糊方式(PS:性能较差效果较好)，false：图片上覆盖一个白色蒙层 (android都按高斯模糊处理）
⚠️  iOS下为全ImageView模糊，提高效率，故需要ImageView设置填充模式
- @version  sdkVersion >= 1.2.4 支持第一个参数, 第2个参数 sdkVersion >= 1.5.0 可用
