title: TableView:loadThreshold(number a)
comments: false
---

# 简介
设置加载更多的阈值，默认为0，取值范围0~1

- @param a number 阈值，范围0~1
- @note  eg：0.5表示还剩一半屏幕高度的页面还未显示时，就触发setLoadingCallback回调
