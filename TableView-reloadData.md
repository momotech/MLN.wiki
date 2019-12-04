title: TableView:reloadData()
comments: false
---

# 简介
重新回调所有的cell高度，并回调当前屏幕上cell的init和filData方法

- @note  在数据量特别大的情况下，当数据量较大并且使用heightForCell回调高度时，注意涉及到需要计算的高度要使用lua table进行缓存
