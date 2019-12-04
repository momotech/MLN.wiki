title: CollectionViewAdapter:reuseId(function a)
comments: false
---

# 简介
设置不同类型cell的id回调

- @param a function function(number section, number row) ... end 
 section&row:cell的section以及row
- @note  当存在多种类型cell时，reuseId方法与initCellByReusedId、fillCellDataByReuseId等方法配合使用
