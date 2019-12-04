title: WaterfallView:addHeaderView(View a)
comments: false
---

# 简介
添加瀑布流布局的header

给瀑布流布局增加一个自定义的头部视图，业务方可以自由定义内容
- @param a View 自定义的header视图
⚠️  header需要业务设置好尺寸，添加后不会有任何约束处理，此方法已废弃，请使用WaterfallAdapter中[initHeader、fillHeaderData、headerValid等方法](../api/WaterfallAdapter.html)
