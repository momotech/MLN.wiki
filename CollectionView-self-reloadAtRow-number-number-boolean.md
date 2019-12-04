title: CollectionView:reloadAtRow(number a, number b, boolean c)
comments: false
---

# 简介
重新加载指定cell

- @param a number row:指定重新加载cell的索引
- @param b number section:指定重新加载cell的section
- @param c boolean animate:是否展现动画，为true时仅ios有效
⚠️  动画效果仅ios有效，使用时请勿改变其他cell的内容，否则两端会有差异：android可以更新多个cell，ios只能更新单个
