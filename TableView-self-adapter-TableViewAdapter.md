title: TableView:adapter(TableViewAdapter adapter)
comments: false
---

# 简介
提供数据与view的绑定；提供点击等事件的回调

adapter提供了本组件的数据源，cell初始化，cell数据绑定，cell事件回调功能。
- @param adapter TableViewAdapter 数据与事件适配器
⚠️  建议TableViewAdapter初始化完后再对TableView进行设置,因为设置adapter会触发刷新，当初始化完毕后设置可以减少刷新次数
