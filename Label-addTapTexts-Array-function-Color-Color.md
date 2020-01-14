title: Label:addTapTexts(Array a, function b, Color c, Color d)
comments: false
---

# 简介
设置文本点击回调，可设置点击文本颜色以及高亮背景色

- @param a Array 点击文本数组
- @param b function 点击事件回调，格式为:
function(text,index)
	--- text 被点击的文本
	--- index 被选中文本在数组中的下标
end
- @param c Color 可点击文本颜色
- @param d Color 点击高亮背景色
- @note  iOS 该方法已弃用； Android 暂未支持
- @version  2.0.0
