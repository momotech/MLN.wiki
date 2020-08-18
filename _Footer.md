###* 布局超出：指的是当我们想让List的item条目尽最大限度地占满剩余窗口时可能会出现的界面所有布局高度之和大于父view高度的情况，即溢出父View。
###* 分析原因：List.heightPercent(100)表示的含义是将List的高度设置成父View的总高度
###* 解决办法：
```lua
--1.当整个父View只有一个List控件时，直接为List或在进行数据绑定时设置heightPercent(100)，使其填满父View空间；
--2.当整个父View拥有其他控件+List控件时，为List同时设置.heightPercent(100)和.basis(1)属性，表示此时List占满的是父View剩余的可用空间。
List()
    .bindCell(function(item)
        return friendCell(item).cellHeight(60)
    end)
    .bindData(friendModel.sourceData)
    .basis(1)
```