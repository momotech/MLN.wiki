title: View:setShadow(Size shadowOffset, float shadowRadius, float opacity)
comments: false
---

# 简介
设置视图阴影

- @param shadowOffset Size 阴影偏移量
- @param shadowRadius float 阴影半径，数值越大，阴影越大，默认3
- @param opacity float 阴影透明度0~1.0
⚠️  1.cornerRadius+Shadow 使用时:
 1)不能对同一个View用ClipToBounds()，否则无效;
 2)Android 给子View使用Shadow，子View不能充满容器，否则阴影被Parent切割
 2.setCornerRadiusWithDirection 禁止与Shadow连用;
 3.阴影的View有Z轴高度，会遮挡没有Z轴高度的同层View

- @version  1.5.0
