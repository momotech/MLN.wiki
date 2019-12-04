title: TableView:reloadAtRow(number row, number section, boolean animated)
comments: false
---

# 简介
刷新某一行的数据

- @param row number 指定的行
- @param section number 指定的组
- @param animated boolean 是否展示动画
⚠️  动画效果仅ios有效，并且使用时请勿改变其他cell的内容，否则两端会有差异：android可以更新多个cell，ios只能更新单个
