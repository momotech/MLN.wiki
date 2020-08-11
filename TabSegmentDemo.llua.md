copy下面代码，运行试试

```lua
model(tabModel)

mTabLabel(str) {
    Label(str).textColor(Color(0x000000))
}

---
--- UI
ui {
    --- layout views
    --TabSegment(tabModel.tabs, nil, nil)
        --TabSegment({ "推荐", "夸夸榜", "朋友圈", "同事圈", "校友圈" }, nil, nil)
        TabSegment(nil,
                   { mTabLabel("推荐"), mTabLabel("夸夸榜"), mTabLabel("朋友圈"), mTabLabel("同事圈"), mTabLabel("校友圈") },
                   ImageView().width(20).height(5).bgColor(Color(20, 100, 220, 1)).cornerRadius(20))
        .setAnimation(AnimProperty.Scale, { 0.9, 0.9 }, { 1.4, 1.4 })
        .onSelected(function(index, duration)
            print("TabSegment__onSelected-->" .. index, duration)
        end)

}.safeArea(SafeArea.TOP)


---
--- preview
local function preview()
    tabModel.tabs = { "推荐", "夸夸榜", "朋友圈", "同事圈", "校友圈" }
end
```