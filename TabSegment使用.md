### TabSegment
**1. 构造方法**
```lua
---@param texts table  标题数组
---@param items table  可以为Label或者ImageView等视图数组，也可以为HStack/VStack包裹的Label/ImageView数组；
---@param progressbar View  自定义进度条，如果传nil，则使用默认
TabSegment(texts, items, progressbar)
```

**2. 自定义标题切换动画**
```lua
---@param animType AnimProperty  动画类型，如AnimProperty.Scale等
---@param fromValue table  动画起始值
---@param toValue table  动画终止值
setAnimation(animType, fromValue, toValue)
```

**3. 绑定ViewPager**

```lua
bindViewPager(vpid)
```
> 附：完整demo如下：

```lua
--
--  Lua - UI
--  project[ MLNUIDemoTest ]  
--  package[ feature_viewpager ]
--  tabsegment_test.llua
--  Created by momo on 2020/07/29 20.29.
--  Copyright © 2020. All rights reserved.
-- 

model(homeData)

preTabIndex = 1

mTabLabel(str) {
    Label(str).textColor(Color(0x999999))
}
items = { mTabLabel("推荐1").textColor(Color(0x000000)), mTabLabel("夸夸榜"), mTabLabel("朋友圈"), mTabLabel("同事圈"), mTabLabel("校友圈") }
bar = ImageView().width(20).height(5).bgColor(Color(20, 100, 220, 1)).cornerRadius(20)

mTabsegment() {
    --TabSegment(homeData.tabs, nil, nil)
    TabSegment(nil, items, bar)
    .setAnimation(AnimProperty.Scale, { 0.9, 0.9 }, { 1.4, 1.4 })
    .onSelected(function(index, duration)
        print("TabSegment__onSelected-->" .. index, duration)
    end)
}

txtCell(item) {
    VStack()
    .widthPercent(100)
    .heightPercent(100)
    .mainAxis(MainAxis.CENTER)
    .crossAxis(CrossAxis.CENTER).subs(
        Label(item.name).textColor(Color(0xffffff))
    )
}
imgCell(item) {
    ImageView(item.img)
    .widthPercent(100)
    .heightPercent(100)
    .contentMode(ContentMode.SCALE_ASPECT_FILL)
}
---
--- UI
ui {
    --- layout views
    mTabsegment().bindViewPager(vp)
    ,
    ViewPager()
    .ID(vp)
    .bindData(homeData.list)
    .bgColor(Color(100, 100, 200, 1))
    .spacing(5)
    .height(180)
    .setScrollEnable(true)
    .bindCell(function(item)
        if item.row % 2 == 0 then
            return txtCell(item)
        else
            return imgCell(item)
        end
    end)
    .onChangeSelected(function(to)
        print("vp___onChangeSelected-->", preTabIndex, to)
        items[preTabIndex].textColor(Color(0x999999))
        items[to].textColor(Color(0x000000))
        preTabIndex = to
    end)
    .onSelected(function(index)
        print("onSelected-->" .. index)
    end)
    .setTabScrollingListener(function(percent, fromIndex, toIndex)
        print("setTabScrollingListener-->" .. percent, fromIndex, toIndex)
    end)
    .setPageClickListener(function(index)
        print("setPageClickListener-->" .. index)
    end)

}.safeArea(SafeArea.TOP)

---
--- preview
local function preview()

end
---
--- preview
local function preview()
    homeData.tabs = { "Tab1", "Tab2", "Tab3", "Tab4", "Tab5" }
    homeData.list = {}
    for i = 1, 5 do
        table.insert(homeData.list, i,
                     {
                         img = "https://hbimg.huabanimg.com/7c41bc5871d74c9036932ca9bba76de363727be113b6fd-NApej6_fw658",
                         name = "哈哈哈" .. i
                     }
        )
    end
end
```
