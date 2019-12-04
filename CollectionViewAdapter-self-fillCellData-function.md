title: CollectionViewAdapter:fillCellData(function a)
comments: false
---

# 简介
设置初始化cell数据的回调

- @param a function function(table cell, number section, number row) ... end 
 cell: 视图cell 
 section&row:cell的section以及row
⚠️  当仅存在一种cell时，使用此方法；注意：方法中获取cell中控件宽/高是不准确的
