# 简介
开始播放图片的帧动画，支持本地及网络图片

播放图片帧动画，整个动画持续时间由duration控制，每个图片显示时间平均
- @param images table 图片的集合，必须是标准的lua数组，为图片地址集合
- @param during number 播放时长，单位秒
- @param isRepeat boolean 是否重复，默认不重复
