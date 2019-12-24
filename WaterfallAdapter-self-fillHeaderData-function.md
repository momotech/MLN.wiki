# 简介
设置初始化header数据的回调

- @param a function function(table header, number section, number row) ... end 
 header: 视图header, 类型为Lua中的table，表中仅存在一个元素contentView 
 section&row:header的section以及row
<br>⚠️  WaterfallView 只有一个header
