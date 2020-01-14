title: TabSegmentView:relatedToViewPager(ViewPager a, boolean b)
comments: false
---

# 简介
与ViewPager绑定，实现联动效果

通过事件绑定，创造出良好的联动效果，建议在两个控件都初始化完毕后再进行绑定操作
- @param a ViewPager 需要绑定的ViewPager实例对象
- @param b boolean animated:切换是否触发动画
- @note  当前选中的索引数会同步给ViewPager
