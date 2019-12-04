title: ViewPager:recurrence(boolean enable)
comments: false
---

# 简介
设置是否循环滚动，默认为false

设置是否开启循环滚动，开启后同方向可以无限循环滚动。当绑定TabSegmentView控件后，不能无限循环滚动
- @param enable boolean 是否开启循环滚动
⚠️  绑定了[TabSegmentView](TabSegmentView.html)后不可用。状态修改后，一定要reloadData
