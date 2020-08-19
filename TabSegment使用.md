### TabSegment
**1. 初始化**
```lua
---@param texts table  标题数组
---@param items table  可以为Label或者ImageView等视图数组，也可以为HStack/VStack包裹的Label/ImageView数组；
---@param progressbar View  自定义进度条，如果传nil，则使用默认
--写法一：
TabSegment().bindData(texts, items, progressbar)
--写法二：
TabSegment(texts, items, progressbar)
```

**2. 自定义标题切换动画**
```lua
---自定义标题切换动画,若不设置按默认动画。
---@param animType AnimProperty  动画类型，如AnimProperty.Scale等
---@param fromValue table  动画起始值
---@param toValue table  动画终止值
setAnimation(animType, fromValue, toValue)
```
<img src = "https://s.momocdn.com/w/u/others/custom/MLNUI/tab2.jpg" width=500 />

```lua
--示例如下：
--demo1：使用默认标签样式 
ui {
    TabSegment().bindData({ "Tab1", "Tab2", "Tab3", "Tab4", "Tab5" }, nil, nil)
    .setAnimation(AnimProperty.TextColor, { 150, 150, 150, 1 }, { 255, 10, 10, 1 })
}
---
--- preview
local function preview()
end
```
</br>

<img src = "https://s.momocdn.com/w/u/others/custom/MLNUI/tab1.jpg" width=500 />

```lua
--demo2:自定义标签样式和progressbar样式  
mTab(str) {
    HStack()
    .crossAxis(CrossAxis.CENTER)
    .subs(
        ImageView("https://s.momocdn.com/w/u/others/custom/MLNUI/icon.png")
        .width(18)
        .height(18)
        .contentMode(ContentMode.SCALE_ASPECT_FILL)
        .cornerRadius(20)
        ,
        Label(str)
    )
}
items = { mTab("推荐"), mTab("夸夸榜"), mTab("朋友圈"), mTab("同事圈"), mTab("校友圈") }
bar = ImageView().width(20).height(5).bgColor(Color(20, 100, 220, 1)).cornerRadius(20)

---
--- UI
ui {
    TabSegment().bindData(nil, items, bar)
    .setAnimation(AnimProperty.Scale, { 1, 1 }, { 1.5, 1.5 })
}
---
--- preview
local function preview()
end
    
```

**3. 绑定ViewPager**

```lua
--传入ViewPager的id
bindViewPager(vpid)
```
> 附：完整demo如下：

```lua
model(homeData)

mTab(str) {
    HStack()
    .crossAxis(CrossAxis.CENTER)
    .subs(
        ImageView("https://s.momocdn.com/w/u/others/custom/MLNUI/icon.png")
        .width(18)
        .height(18)
        .contentMode(ContentMode.SCALE_ASPECT_FILL)
        .cornerRadius(20)
        ,
        Label(str)
    )
}
items = { mTab("推荐"), mTab("夸夸榜"), mTab("朋友圈"), mTab("同事圈"), mTab("校友圈") }
bar = ImageView().width(20).height(5).bgColor(Color(20, 100, 220, 1)).cornerRadius(20)

mTabsegment() {
    TabSegment()
    .bindData(nil, items, bar)
    .setAnimation(AnimProperty.Scale, { 1, 1 }, { 1.5, 1.5 })
    --TabSegment({ "Tab1", "Tab2", "Tab3", "Tab4", "Tab5" }, nil, nil)
    --.setAnimation(AnimProperty.TextColor, { 150, 150, 150, 1 }, { 255, 10, 10, 1 })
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
        print("vp___onChangeSelected-->", to)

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
