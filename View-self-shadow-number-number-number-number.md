# 简介
设置视图阴影

- @param offsetX number 阴影x偏移量
- @param offsetY number 阴影y偏移量
- @param shadowRadius number 阴影半径，数值越大，阴影越大，默认3
- @param opacity number 阴影透明度，取值范围[0,1]

⚠️  1.cornerRadius+Shadow 使用时:
 2)Android 给子View使用Shadow，子View不能充满容器，否则阴影被Parent切割
 2.setCornerRadiusWithDirection 禁止与Shadow连用;
 3.阴影的View有Z轴高度，会遮挡没有Z轴高度的同层View

