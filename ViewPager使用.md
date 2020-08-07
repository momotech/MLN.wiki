### ViewPager
**1. 构造方法**
```lua
--1.无参构造
ViewPager()
```
```lua
--2.一个参数构造，传入数据源，将数据源绑定到List
ViewPager(homeData.list)
```

**2. 绑定`cell`**

```lua
--item的固有属性：
--item.row：返回当前page页数

bindCell(function(item)
        if item.row % 2 == 0 then
            return txtCell(item)
        else
            return imgCell(item)
        end
    end)
```

**3. 绑定数据源**
* 绑定数据源
```lua
--1.bindData方法绑定
ViewPager().bindData(homeData.list)
```
```lua
--2.构造方法传入数据源
ViewPager(homeData.list)
```
> 附：完整demo如下：

```lua
--
--  Lua - UI
--  project[ MLNUIDemoTest ]  
--  package[ feature_viewpager ]
--  vp_wiki_demo.llua
--  Created by momo on 2020/08/06 12:01.
--  Copyright © 2020. All rights reserved.
--

model(homeData)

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
    ViewPager()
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
        print("onChangeSelected-->" .. to)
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
}

---
--- preview
local function preview()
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
