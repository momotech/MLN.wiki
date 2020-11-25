# 简介
设置ImageView高斯模糊效果

- @param number number 高斯模糊程度取值范围[0,25]，数值越大，模糊越明显
- @param bool boolean true：采用处理图片高斯模糊方式(PS:性能较差效果较好)，false：图片上覆盖一个白色蒙层；
iOS端处理，Android端无效

⚠️  iOS下为全ImageView模糊，提高效率，故需要ImageView设置填充模式
