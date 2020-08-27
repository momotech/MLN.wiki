### TabSegment
**1. 自定义标签的cell样式**
```lua
model(foodData)

segmentCell(item) {
    HStack()
    .subs(
        ImageView(foodData.segImg)
        .width(20)
        .height(20)
        .contentMode(ContentMode.SCALE_ASPECT_FILL)
        .cornerRadius(20)
        ,
        Label(item.title).fontSize(15)
    )
}

ui{
     TabSegment(foodData.segTitle)
        .animationType(AnimType.animScale)   
        --为TabSegment绑定cell，在回调中创建tab
        .bindCell(function(item)
            return segmentCell(item)
        end)
}

local function preview()

    foodData.segImg = "https://s.momocdn.com/w/u/others/custom/MLNUI/icon.png"
   
    foodData.segTitle = {
        { title = "超级暑价" },
        { title = "今日特价" },
        { title = "精美套餐" },
        { title = "发现好店" }
    }
end
```
<img src = "https://s.momocdn.com/w/u/others/custom/MLNUI/tab2.png" width=500 />

**2. 自定义tab切换动画**
```lua
---自定义tab切换动画,若不设置按默认动画。
---animType(type)  动画类型，如AnimProperty.Scale等
---from(from) 动画起始状态，table类型
---to(to) 动画终止状态，table类型
注意：若要自定义动画，那么animType、from、to这三个方法必须同时调用

animScale() {
    type = Scale,
    from = {0.6,0.6},
    to = {0.7,0.7},
    duration = 2,
    delay = 0,
    start = true
}

ui{
    TabSegment(foodData.segTitle)             
        .bindCell(function(item)
            return segmentCell(item)
        end)
        .animationType(AnimType.animScale)

}
```
**3. 自定义进度条样式**

```lua
---若不设置则按系统提供的默认进度条。
```
</br>
<img src = "https://s.momocdn.com/w/u/others/custom/MLNUI/tab1.png" width=500 />

```lua
---自定义绿色的进度条样式
```
```lua
progressBar() {
    Label().width(20).height(5)
    .bgColor(Color(0x228B22)).cornerRadius(20)
}

---
--- UI
ui {
   TabSegment(foodData.segTitle)
        --用setupProgressBar()方法在其回调中设置自定义进度条
        .setupProgressBar(function()
            return progressBar()
        end)
        .bindCell(function(item)
            return segmentCell(item)
        end)
}   
```
<img src = "https://s.momocdn.com/w/u/others/custom/MLNUI/tab3.png" width=500 />
<img src = "https://s.momocdn.com/w/u/others/custom/MLNUI/tab4.png" width=500 />

**3. 绑定ViewPager，实现联动效果**

```lua
  --传入ViewPager的ID
  .bindViewPager(vp_food)
```
<br></br>

<details>
<summary>点击查看完整Demo</summary>

```lua

model(foodData)

progressBar() {
    Label().width(20).height(5)
    .bgColor(Color(0x228B22)).cornerRadius(20)
}

animScale() {
    type = Scale,
    from = {0.6,0.6},
    to = {0.7,0.7},
    duration = 2,
    delay = 0,
    start = true
}

segmentCell(item) {
    HStack()
    .subs(
        ImageView(foodData.segImg)
        .width(20)
        .height(20)
        .contentMode(ContentMode.SCALE_ASPECT_FILL)
        .cornerRadius(20)
        ,
        Label(item.title).fontSize(15)
    )
}

viewpagerCell(item) {
    HStack()
    .widthPercent(100)
    .padding(10, 10, 10, 10)
    .subs(
        ImageView(item.img1)
        .widthPercent(48)
        .heightPercent(100)
        .contentMode(ContentMode.SCALE_ASPECT_FILL)
        ,
        Spacer()
        ,
        ImageView(item.img2)
        .widthPercent(48)
        .heightPercent(100)
        .contentMode(ContentMode.SCALE_ASPECT_FILL)
    )
}
---
--- UI
ui {
    --- layout views

    VStack()
    .widthPercent(100)
    .subs(
        TabSegment(foodData.segTitle)
        .animationType(AnimType.animScale)
        .setupProgressBar(function()
            return progressBar()
        end)
        .bindCell(function(item)
            return segmentCell(item)
        end)
        .bindViewPager(vp_food)
        ,
        ViewPager().ID(vp_food)
        .setScrollEnable(true)
        .bindData(foodData.list)
        .bindCell(function(item)
            return viewpagerCell(item)
        end)
    )
}

---
--- preview
local function preview()

    foodData.list = {
        { img1 = "https://s.momocdn.com/w/u/others/custom/MLNUI/food1.jpg",
          img2 = "https://s.momocdn.com/w/u/others/custom/MLNUI/food2.jpg" },
        { img1 = "https://s.momocdn.com/w/u/others/custom/MLNUI/food3.jpg",
          img2 = "https://s.momocdn.com/w/u/others/custom/MLNUI/food4.jpg" },
        { img1 = "https://s.momocdn.com/w/u/others/custom/MLNUI/food5.jpg",
          img2 = "https://s.momocdn.com/w/u/others/custom/MLNUI/food6.jpg" },
        { img1 = "https://s.momocdn.com/w/u/others/custom/MLNUI/food7.jpg",
          img2 = "https://s.momocdn.com/w/u/others/custom/MLNUI/food8.jpg" }
    }

    foodData.segImg = "https://s.momocdn.com/w/u/others/custom/MLNUI/icon.png"

    foodData.segTitle = {
        { title = "超级暑价" },
        { title = "今日特价" },
        { title = "精美套餐" },
        { title = "发现好店" }
    }

end
```
</details>

* 运行效果图

![TabSegmentDemo](https://s.momocdn.com/w/u/others/custom/MLNUI/TabSegmentDemo.gif)
