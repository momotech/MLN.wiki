title: CollectionView:reloadAtSection(number a, boolean b)
comments: false
---

# 简介
重新渲染指定section的cell

- @param a number section:指定重新渲染cell的section>
- @param b boolean animate:是否展现动画，为true时仅ios有效
⚠️  动画效果仅ios有效，使用时请勿改变其他cell的内容，否则两端会有差异：android可以更新多个cell，ios只能更新单个
