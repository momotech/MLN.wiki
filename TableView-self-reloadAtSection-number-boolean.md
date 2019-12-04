title: TableView:reloadAtSection(number section, boolean animated)
comments: false
---

# 简介
刷新某个组里所有行的数据

- @param section number 组数
- @param animated boolean 是否展示动画
⚠️  动画效果仅ios有效，并且使用时请勿改变其他cell的内容，否则两端会有差异：android可以更新多个cell，ios只能更新单个
