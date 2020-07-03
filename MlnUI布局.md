### MlnUI新布局

MlnUI新布局以flex box 为基础，结合了线性布局、SwiftUI布局里的优秀特性。让开发人员可以用更简洁扁平的方式布局UI。

分为以下几种布局，下面将通过demo示例逐步讲解。
1. [HStack 横向线性布局](https://github.com/momotech/MLN/wiki/MlnUI布局#HStack)
2. [VStack 纵向线性布局](https://github.com/momotech/MLN/wiki/MlnUI布局#VStack)
3. [Spacer 占位布局](https://github.com/momotech/MLN/wiki/MlnUI布局#Spacer)

我们将用新布局来完成一个简单的入门demo。效果图如下：

<img src="https://s.momocdn.com/w/u/others/custom/MLNUI/ui_new4.jpg" width = "600" />

### HStack

`HStack`是横向线性布局，对于它而言，主轴即指水平方向，交叉轴指竖直方向。
   
#### 1. 默认宽高自适应。可通过设置`widthPercent/heightPercent`实现宽高占父view的百分比。
如设置`widthPercent(100)`来实现宽度占满。
 
<img src="https://s.momocdn.com/w/u/others/custom/MLNUI/h_start.jpg" width = "600" />

```
mLabel(str, bgColor) {
    Label(str)
    .textColor(Color(255, 255, 255, 0.8))
    .padding(3, 5, 3, 5)
    .bgColor(bgColor)
    .fontSize(10)
}
---
--- UI
ui {
    --- layout views
    HStack()
    .widthPercent(100)
    .bgColor(Color(220, 230, 200, 1))
    .subs(
        mLabel("0元配送", Color(100, 100, 200, 0.8))
        ,
        mLabel("支持自取", Color(100, 120, 200, 0.8))
        ,
        mLabel("食无忧", Color(140, 120, 200, 0.8))
        ,
        mLabel("津贴2元", Color(180, 150, 100, 0.8))
        ,
        mLabel("会员专享", Color(180, 100, 100, 0.8))
        ,
        mLabel("首单立减", Color(150, 60, 100, 0.8))
    )
}

---
--- preview
local function preview()
end
```
<br></br>

#### 2. 通过`mainAxis(int mainAxis)`设置子view在主轴方向的对齐方式。参数是MainAxis枚举类型。

主轴默认是`MainAxis.START` 向起始方向对齐。

<img src="https://s.momocdn.com/w/u/others/custom/MLNUI/h_start.jpg" width = "600" />

```
--demo1
mLabel(str, bgColor) {
    Label(str)
    .textColor(Color(255, 255, 255, 0.8))
    .padding(3, 5, 3, 5)
    .bgColor(bgColor)
    .fontSize(10)
}
---
--- UI
ui {
    --- layout views
    HStack()
    .mainAxis(MainAxis.START)
    .widthPercent(100)
    .bgColor(Color(220, 230, 200, 1))
    .subs(
        mLabel("0元配送", Color(100, 100, 200, 0.8))
        ,
        mLabel("支持自取", Color(100, 120, 200, 0.8))
        ,
        mLabel("食无忧", Color(140, 120, 200, 0.8))
        ,
        mLabel("津贴2元", Color(180, 150, 100, 0.8))
        ,
        mLabel("会员专享", Color(180, 100, 100, 0.8))
        ,
        mLabel("首单立减", Color(150, 60, 100, 0.8))
    )
}

---
--- preview
local function preview()
end
```

`MainAxis.CENTER` 向中心对齐。将demo1中MainAxis枚举值改为CENTER，ui显示如下

<img src="https://s.momocdn.com/w/u/others/custom/MLNUI/h_center.jpg" width = "600" />

<br></br>

`MainAxis.END` 向结束方向对齐。将demo1中MainAxis枚举值改为END，ui显示如下

<img src="https://s.momocdn.com/w/u/others/custom/MLNUI/h_end.jpg" width = "600" />

<br></br>

`MainAxis.SPACE_BETWEEN` 空闲区域在子view之间，等间距分布space，头尾不占space。

<img src="https://s.momocdn.com/w/u/others/custom/MLNUI/h_between.jpg" width = "600" />

<br></br>

`MainAxis.SPACE_AROUND` 空闲区域在子view之间，等间距分布space，头尾各占1/2space。

<img src="https://s.momocdn.com/w/u/others/custom/MLNUI/h_around.jpg" width = "600" />

<br></br>

`MainAxis.SPACE_EVENLY` 空闲区域在子view之间，等间距分布space，头尾各占1space。

<img src="https://s.momocdn.com/w/u/others/custom/MLNUI/h_evenly.jpg" width = "600" />


<br></br>

#### 3. 未设置自动换行时，通过`crossAxis(int crossAxis)`设置子view在交叉轴方向的对齐方式。当子View的高度小于HStack的高度时才有意义。参数是CrossAxis枚举类型。

我们为HStack设置一个固定高度，来观察CrossAxis的枚举效果。

交叉轴默认是`CrossAxis.START` 向起始方向对齐。

<img src="https://s.momocdn.com/w/u/others/custom/MLNUI/hc_start.jpg" width = "600" />

```
mLabel(str, bgColor) {
    Label(str)
    .textColor(Color(255, 255, 255, 0.8))
    .padding(3, 5, 3, 5)
    .bgColor(bgColor)
    .fontSize(10)
}
---
--- UI
ui {
    --- layout views 
    HStack().height(50)
    .crossAxis(CrossAxis.START)
    .mainAxis(MainAxis.SPACE_EVENLY)
    .widthPercent(100)
    .bgColor(Color(220, 230, 200, 1))
    .subs(
        mLabel("0元配送", Color(100, 100, 200, 0.8))
        ,
        mLabel("支持自取", Color(100, 120, 200, 0.8))
        ,
        mLabel("食无忧", Color(140, 120, 200, 0.8))
        ,
        mLabel("津贴2元", Color(180, 150, 100, 0.8))
        ,
        mLabel("会员专享", Color(180, 100, 100, 0.8))
        ,
        mLabel("首单立减", Color(150, 60, 100, 0.8))
    )
}

---
--- preview
local function preview()
end
```

<br></br>

`CrossAxis.CENTER` 向中心对齐。

<img src="https://s.momocdn.com/w/u/others/custom/MLNUI/hc_center.jpg" width = "600" />

<br></br>

`CrossAxis.END` 向结束方向对齐。

<img src="https://s.momocdn.com/w/u/others/custom/MLNUI/hc_end.jpg" width = "600" />

<br></br>

`CrossAxis.STRETCH` 交叉轴上拉伸。注意：子view未设置高度时才会拉伸。  

<img src="https://s.momocdn.com/w/u/others/custom/MLNUI/hc_stretch.jpg" width = "600" />

<br></br>

`CrossAxis.BASELINE` 沿基线对齐。为demo中子view设置不同的高度，ui显示如下：   
<img src="https://s.momocdn.com/w/u/others/custom/MLNUI/hc_baseline.jpg" width = "600" />

<br></br>

`CrossAxis.SPACE_BETWEEN` 交叉轴方向上空闲区域在子view之间，等间距分布space，头尾不占space。    
设置HStack多行，观察枚举效果（具体实现会在Wrap中介绍到）。  
<img src="https://s.momocdn.com/w/u/others/custom/MLNUI/hc_between.jpg" width = "600" />
```
HStack()
    .wrap(Wrap.WRAP)
    .crossContent(CrossAxis.SPACE_BETWEEN)
```       
<br></br>

`CrossAxis.SPACE_AROUND` 交叉轴方向上空闲区域在子view之间，等间距分布space，头尾各占1/2space。
<img src="https://s.momocdn.com/w/u/others/custom/MLNUI/hc_around.jpg" width = "600" />
```
HStack()
    .wrap(Wrap.WRAP)
    .crossContent(CrossAxis.SPACE_AROUND)
```
<br></br>
 
#### 4. 若设置自动换行，需通过`crossContent(int crossAxis)`设置子view在交叉轴方向的对齐方式。参数是CrossAxis枚举类型。下面介绍wrap时会详细说明。  

#### 5. 通过wrap(int wrap)设置子view是否换行排列。参数是Wrap枚举类型。 


**默认`Wrap.NO_WRAP` 不换行。**

<img src="https://s.momocdn.com/w/u/others/custom/MLNUI/wrap11.jpg" width = "600" />

```
--wrap_demo
mLayout(str, imgBool) {
    HStack()
    .padding(0, 5, 0, 5)
    .bgColor(Color(220, 220, 220, 0.5))
    .cornerRadius(5)
    .height(28)
    .crossAxis(CrossAxis.CENTER)
    .left(3)
    .right(3)
    .top(3)
    .bottom(3)
    .subs(
        ImageView()
        .width(18)
        .height(18)
        .image("https://s.momocdn.com/w/u/others/custom/MLNUI/icon.png")
        .bind(function()
            if imgBool then
                self.display(true)
            else
                self.display(false)
            end
        end)
        ,
        Label(str)
        .fontSize(12)
    )

}
---
--- UI
ui {
    --- layout views
    HStack()
    .height(100)
    .bgColor(Color(220, 230, 200, 0.2))
    .wrap(Wrap.NO_WRAP)
    .subs(
        mLayout("汉堡", true)
        ,
        mLayout("龙虾饭", true)
        ,
        mLayout("番茄米线", false)
        ,
        mLayout("健康蔬菜沙拉", true)
        ,
        mLayout("车厘子优选", true)
        ,
        mLayout("藤椒麻辣香锅", false)
    )

}
---
--- preview
function preview()
end
```
<br />

设置`wrap(Wrap.NO_WRAP)`后，我们分别设置`crossAxis(CrossAxis.CENTER)`、`crossContent(CrossAxis.CENTER)`：  

```
--未设置自动换行时，设置crossAxis有效
HStack()
    .wrap(Wrap.NO_WRAP)
    .crossAxis(CrossAxis.CENTER)
```
<img src="https://s.momocdn.com/w/u/others/custom/MLNUI/wrap12.jpg" width = "600" />

<br />
<br />

<br />

```
--未设置自动换行时，设置crossContent无效
HStack()
    .wrap(Wrap.NO_WRAP)
    .crossContent(CrossAxis.CENTER)
```
<img src="https://s.momocdn.com/w/u/others/custom/MLNUI/wrap11.jpg" width = "600" />

<br /> 
<br />
<br />

**`Wrap.WRAP` 自动换行。**

```
--设置自动换行时，设置crossAxis无效
HStack()
    .wrap(Wrap.WRAP)
    .crossAxis(CrossAxis.CENTER)
```
<img src="https://s.momocdn.com/w/u/others/custom/MLNUI/wrap21.jpg" width = "600" />

<br />
<br />
<br />

```
--设置自动换行时，设置crossContent有效
HStack().wrap(Wrap.WRAP)
    .crossContent(CrossAxis.CENTER)
```
<img src="https://s.momocdn.com/w/u/others/custom/MLNUI/wrap22.jpg" width = "600" />

<br />
<br />
<br />

**`Wrap.WRAP_REVERSE` 反方向自动换行。**

```
--设置自动换行时，设置crossAxis无效
HStack()
    .wrap(Wrap.WRAP_REVERSE)
    .crossAxis(CrossAxis.CENTER)
```
<img src="https://s.momocdn.com/w/u/others/custom/MLNUI/wrap31.jpg" width = "600" />

<br />

<br />
<br />

```
--设置自动换行时，设置crossContent有效
HStack()
    .wrap(Wrap.WRAP_REVERSE)
    .crossContent(CrossAxis.CENTER)
```
<img src="https://s.momocdn.com/w/u/others/custom/MLNUI/wrap32.jpg" width = "600" />
<br />
<br />

**总结：未设置自动换行时通过`crossAxis`方法设置子view在交叉轴方向的对齐方式。若设置自动换行，使用`crossContent`方法。**    

#### 6. HStack的子view通过`crossSelf(int crossAxis)`设置子view自身在交叉轴的对齐方式。   
下面我们为demo中子view设置`crossSelf`来观察效果。   
  
初始ui如下：   
<img src="https://s.momocdn.com/w/u/others/custom/MLNUI/crosself2.jpg" width = "600" />     
为子view设置`crossSelf`后如下：   
<img src="https://s.momocdn.com/w/u/others/custom/MLNUI/crossself.jpg" width = "600" />    

```
mLabel(str, bgColor) {
    Label(str)
    .textColor(Color(255, 255, 255, 0.8))
    .padding(3, 5, 3, 5)
    .bgColor(bgColor)
    .fontSize(10)
}
---
--- UI
ui {
    --- layout views
    HStack().height(50)
    .widthPercent(100)
    .bgColor(Color(220, 230, 200, 1))
    .subs(
        mLabel("0元配送", Color(100, 100, 200, 0.8))
        ,
        mLabel("支持自取", Color(100, 120, 200, 0.8))
        .crossSelf(CrossAxis.CENTER)
        ,
        mLabel("食无忧", Color(140, 120, 200, 0.8))
        .crossSelf(CrossAxis.END)
        ,
        mLabel("津贴2元", Color(180, 150, 100, 0.8))
        .crossSelf(CrossAxis.STRETCH)
        ,
        mLabel("会员专享", Color(180, 100, 100, 0.8))
        ,
        mLabel("首单立减", Color(150, 60, 100, 0.8))
    )
}
---
--- preview
local function preview()
end
```

<br></br>

#### 7. basis、grow、shrink
**basis：设置子view自身在主轴方向的权重占比。**
```
HStack的子view 同时设置固定宽度和basis时，basis生效）  
Spacer默认basis为1，和其他设置basis的子view按比例平分剩余空间。  
```
<img src="https://s.momocdn.com/w/u/others/custom/MLNUI/weight2.jpg" width="600" />

```
mLabel(str, bgColor) {
    Label(str)
    .textColor(Color(255, 255, 255, 0.8))
    .padding(3, 5, 3, 5)
    .bgColor(bgColor)
    .fontSize(10)
}
---
--- UI
ui {
    --- layout views
    HStack()
    .widthPercent(100)
    .subs(
        mLabel("\"吃货强推\"", Color(200, 100, 0, 0.5))
        .width(60)
        ,
        mLabel("\"人气飙升\"", Color(100, 100, 0, 0.5))
        .width(60)
        .basis(2)
        ,
        Spacer()
        ,
        mLabel("\"就很棒哇\"", Color(100, 100, 0, 0.5))
        .basis(2)
        ,
        mLabel("\"吃货强推啊啊啊啊\"", Color(200, 100, 0, 0.5))
        .basis(3)
    )

}.safeArea(SafeArea.TOP) 

---
--- preview
local function preview()
end
```

<br></br>


**grow：填充拉伸。所有设置grow的子View，先走自身尺寸，剩余多出来的空间，再由grow比例分配加到每个子View上。**
<img src="https://s.momocdn.com/w/u/others/custom/MLNUI/grow.jpg" width="600" />


**shrink：压缩。当空间不足以放下所有子View时，按照shrink比例对每个子View进行压缩。**
<img src="https://s.momocdn.com/w/u/others/custom/MLNUI/shrink.jpg" width="600" />
```
mLabel(str, bgColor) {
    Label(str)
    .textColor(Color(255, 255, 255, 0.8))
    .padding(3, 5, 3, 5)
    .bgColor(bgColor)
    .fontSize(10)
}
---
--- UI
ui {
    --- layout views
    HStack()
    .widthPercent(100)
    .subs(
        mLabel("\"吃货强推\"", Color(200, 100, 0, 0.5))
        .width(150).shrink(1)
        ,
        mLabel("\"人气飙升\"", Color(100, 100, 0, 0.5))
        .width(150).shrink(2)
        ,
        mLabel("\"就很棒哇\"", Color(100, 100, 100, 0.5))
        .width(150).shrink(3)
        ,
        mLabel("\"吃货强推啊啊啊啊\"", Color(200, 100, 0, 0.5))
        .width(150).shrink(4)
    )

}.safeArea(SafeArea.TOP)

---
--- preview
local function preview()
end
```

#### 8. display、hidden
**通过`display(boolean display)`设置View是否可见。设置false后View不占空间。**    
**通过`hidden(boolean hidden)`设置View是否可见。设置true后View不可见，但仍占空间。**   
<img src="https://s.momocdn.com/w/u/others/custom/MLNUI/display.jpg" width="600" />
```
mLabel(str, bgColor) {
    Label(str)
    .textColor(Color(255, 255, 255, 0.8))
    .padding(3, 5, 3, 5)
    .bgColor(bgColor)
    .fontSize(10)
}
---
--- UI
ui {
    --- layout views
    HStack().height(50)
    .widthPercent(100)
    .bgColor(Color(220, 230, 200, 1))
    .subs(
        mLabel("0元配送1", Color(100, 100, 200, 0.8))
        .display(true)
        ,
        mLabel("支持自取2", Color(100, 120, 200, 0.8))
        .display(false)
        ,
        mLabel("食无忧3", Color(140, 120, 200, 0.8))
        ,
        mLabel("津贴2元4", Color(180, 150, 100, 0.8))
        .hidden(true)
        ,
        mLabel("会员专享5", Color(180, 100, 100, 0.8))
        .hidden(false)
        ,
        mLabel("首单立减6", Color(150, 60, 100, 0.8))
    )
}.safeArea(SafeArea.TOP)

---
--- preview
local function preview()
end
```
```
注意：
1. weight是分配线性布局的剩余空间，wrap_content和固定宽高，会优先计算分配空间。剩余的才由weight分配。
2. stack的子view 若在主轴方向设置了固定的尺寸，即使设置了weight，也按固定尺寸处理。
3. spacer默认weight=1，和其他weight生效的子view平分剩余空间。  
4. 如果想要优先显示某个view，为其设置wrap_content或者固定宽高。低优先的view，使用weight来分配剩余的空间。
```

**⚠️注意：设置MainAxis后，主轴上对齐方式每行单独生效。设置CrossAxis，以所有行为一个整体生效，每行的子View不受其控制。**

<img src="https://s.momocdn.com/w/u/others/custom/MLNUI/wrap3.jpg" width = "600" />

```
HStack()
    .height(100)
    .bgColor(Color(220, 230, 200, 0.2))
    .wrap(Wrap.WRAP)
    .mainAxis(MainAxis.SPACE_EVENLY) 
    .crossContent(CrossAxis.CENTER)
```



> 总结：
1. 之前的LinearLayout想要实现类似等间隔布局，需要通过计算设置每个子view的margin值，现在直接设置HStack的MainAxisAlignment即可快速实现；
1. 之前的LinearLayout想要实现子view保持一致的对齐方式，需要为每个子view设置gravity，重复工作较多，现在直接设置HStack的MainAxisAlignment、CrossAxisAlignment即可快速实现；
1. 我们经常会遇到如下业务场景，多个子view长度不等，按行排列，放不下的标签折行继续排列。之前的做法，我们需要计算剩余空间能否放下子view，然后再进行布局，现在只需要设置HStack的wrap属性即可轻松实现。 
1. HStack(默认宽度占满)嵌套子HStack，子HStack的宽度效果默认自适应；VStack（默认高度占满）嵌套子VStack，子vstack的高度效果默认自适应。
### VStack

`VStack`是纵向线性布局，对于它而言，主轴即指竖直方向，交叉轴指水平方向。VStack使用与HStack类似。
#### 1. 主轴上默认`MATCH_PARENT`撑满，交叉轴默认`WRAP_CONTENT`自适应。即高度撑满，宽度自适应。
#### 2. 通过`mainAxisAlignment(int mainAxisAlignment)`设置子view在主轴方向（即竖直方向）的对齐方式。参数是MainAxisAlignment枚举类型。

主轴默认是`MainAxisAlignment.START` 向起始方向对齐。

<img src="https://s.momocdn.com/w/u/others/custom/MLNUI/v_main_start.jpg" width = "600" />

```
mLabel(str, bgColor) {
    Label(str)
            .textColor(Color(255, 255, 255, 0.8))
            .padding(3, 5, 3, 5)
            .bgColor(bgColor)
            .fontSize(10)

}
colorLabel(str, color, size) {
    Label(str)
            .textColor(color)
            .fontSize(size)
}

---
--- UI
ui = {
    --- layout views
    VStack()
            .mainAxisAlignment(MainAxisAlignment.START)
            .width(MeasurementType.MATCH_PARENT)
            .height(100)
            .bgColor(Color(220, 230, 200, 1))
            .subs(
            colorLabel("小龙虾饭 ", Color(20, 20, 20, 1), 14)
    ,
            colorLabel("评分4.5 ", Color(250, 60, 100, 1), 12)
    ,
            colorLabel("起送 ¥20", Color(120, 120, 120, 1), 12)
    ,
            HStack()
                    .mainAxisAlignment(MainAxisAlignment.SPACE_BETWEEN)
                    .bgColor(Color(220, 230, 200, 1))
                    .subs(
                    mLabel("0元配送", Color(100, 100, 200, 0.8))
            ,
                    mLabel("支持自取", Color(100, 120, 200, 0.8))
            ,
                    mLabel("食无忧", Color(140, 120, 200, 0.8))
            ,
                    mLabel("津贴2元", Color(180, 150, 100, 0.8))
            ,
                    mLabel("会员专享", Color(180, 100, 100, 0.8))
            ,
                    mLabel("首单立减", Color(150, 60, 100, 0.8))
            )
    )

}
``` 
`MainAxisAlignment.CENTER` 向中心对齐。将demo1中MainAxisAlignment枚举值改为CENTER，ui显示如下

<img src="https://s.momocdn.com/w/u/others/custom/MLNUI/v_main_center.jpg" width = "600" />

<br></br>

`MainAxisAlignment.END` 向结束方向对齐。将demo1中MainAxisAlignment枚举值改为END，ui显示如下

<img src="https://s.momocdn.com/w/u/others/custom/MLNUI/v_main_end.jpg" width = "600" />

<br></br>

`MainAxisAlignment.SPACE_BETWEEN` 空闲区域在子view之间，等间距分布space，头尾不占space。

<img src="https://s.momocdn.com/w/u/others/custom/MLNUI/v_main_between.jpg" width = "600" />

<br></br>

`MainAxisAlignment.SPACE_AROUND` 空闲区域在子view之间，等间距分布space，头尾各占1/2space。

<img src="https://s.momocdn.com/w/u/others/custom/MLNUI/v_main_around.jpg" width = "600" />

<br></br>

`MainAxisAlignment.SPACE_EVENLY` 空闲区域在子view之间，等间距分布space，头尾各占1space。

<img src="https://s.momocdn.com/w/u/others/custom/MLNUI/v_main_evenly.jpg" width = "600" />


<br></br>

#### 3. 通过`crossAxisAlignment(int crossAxisAlignment)`设置子view在交叉轴方向(水平方向)的对齐方式。参数是CrossAxisAlignment枚举类型。

交叉轴默认是`CrossAxisAlignment.START` 向起始方向对齐。

<img src="https://s.momocdn.com/w/u/others/custom/MLNUI/v_main_evenly.jpg" width = "600" />

```
    VStack()
            .crossAxisAlignment(CrossAxisAlignment.START)
```

<br></br>

`CrossAxisAlignment.CENTER` 向中心对齐。

<img src="https://s.momocdn.com/w/u/others/custom/MLNUI/v_c_center.jpg" width = "600" />

<br></br>

`CrossAxisAlignment.END` 向结束方向对齐。

<img src="https://s.momocdn.com/w/u/others/custom/MLNUI/v_c_end.jpg" width = "600" />

<br></br>


### overlay
`OverImageView、OverLabel` 新增`overlay(View view)`方法，实现view叠加效果。

<img src="http://s.momocdn.com/w/u/others/custom/MLNUI/overlay2.jpg" width = "600" />


```
--被overlay的view可通过View的基本方法去实现布局吸附等效果。
ui {
    --- layout views
    OverImageView("https://hbimg.huabanimg.com/7c41bc5871d74c9036932ca9bba76de363727be113b6fd-NApej6_fw658")
        .width(80)
        .height(80)
        .margin(10, 10, 10, 10)
        .contentMode(ContentMode.SCALE_ASPECT_FILL)
        .cornerRadius(40)
        .overlay(ImageView("https://s.momocdn.com/w/u/others/custom/MLNUI/hot2.png")
                     .width(20)
                     .height(20)
                     .gravity(Gravity.RIGHT)
    )
}
```

### 层叠布局-ZStack

`ZStack`与`Frame`布局相似，允许子组件堆叠起来。
#### 1. 使用`childGravity(int gravity)`方法统一控制子view的对齐方式，参数是`Gravity`枚举。
`Gravity.LEFT` 子view统一左对齐。

<img src="https://s.momocdn.com/w/u/others/custom/MLNUI/z_c_left.jpg" width = "600" />

```
mLabel(str, bgColor) {
    Label(str)
            .textColor(Color(255, 255, 255, 0.8))
            .padding(3, 5, 3, 5)
            .bgColor(bgColor)
            .fontSize(10)
}

colorLabel(str, color, size) {
    Label(str)
            .textColor(color)
            .fontSize(size)
}
---
--- UI
ui = {
    --- layout views
    ZStack()
            .bgColor(Color(200, 200, 0, 0.3))
            .childGravity(Gravity.LEFT)
            .width(MeasurementType.MATCH_PARENT)
            .subs(
            VStack()
                    .mainAxisAlignment(MainAxisAlignment.SPACE_EVENLY)
                    .crossAxisAlignment(CrossAxisAlignment.START)
                    .width(250)
                    .height(100)
                    .bgColor(Color(220, 230, 200, 1))
                    .subs(
                    colorLabel("小龙虾饭 ", Color(20, 20, 20, 1), 14)
            ,
                    colorLabel("评分4.5 ", Color(250, 60, 100, 1), 12)
            ,
                    colorLabel("起送 ¥20", Color(120, 120, 120, 1), 12)
            ,
                    HStack()
                            .mainAxisAlignment(MainAxisAlignment.SPACE_BETWEEN)
                            .bgColor(Color(220, 230, 200, 1))
                            .subs(
                            mLabel("支持自取", Color(100, 120, 200, 0.8))
                    ,
                            mLabel("食无忧", Color(140, 120, 200, 0.8))
                    ,
                            mLabel("津贴2元", Color(180, 150, 100, 0.8))
                    ,
                            mLabel("会员专享", Color(180, 100, 100, 0.8))
                    ,
                            mLabel("首单立减", Color(150, 60, 100, 0.8))
                    )
            )
    ,

            ImageView("https://hbimg.huabanimg.com/7c41bc5871d74c9036932ca9bba76de363727be113b6fd-NApej6_fw658")
                    .width(50)
                    .height(50)
                    .cornerRadius(50)
                    .contentMode(ContentMode.SCALE_ASPECT_FILL)
                    --.gravity(Gravity.LEFT)
    ,

            mLabel("分享", Color(100, 100, 200, 1), 12)
                    --.gravity(MBit.bor(Gravity.RIGHT, Gravity.TOP))
    ,
            mLabel("赞", Color(150, 60, 100, 1), 12)
                    --.gravity(MBit.bor(Gravity.RIGHT, Gravity.BOTTOM))
    )
}

```

<br></br>

`Gravity.RIGHT` 子view统一右对齐。

<img src="https://s.momocdn.com/w/u/others/custom/MLNUI/z_c_right.jpg" width = "600" />

<br></br>

`Gravity.TOP` 子view统一顶部对齐。

<img src="https://s.momocdn.com/w/u/others/custom/MLNUI/z_c_left.jpg" width = "600" />

<br></br>

`Gravity.BOTTOM` 子view统一底部对齐。

<img src="https://s.momocdn.com/w/u/others/custom/MLNUI/z_c_bottom.jpg" width = "600" />

<br></br>

`Gravity.CENTER_HORIZONTAL` 子view统一水平居中对齐。

<img src="https://s.momocdn.com/w/u/others/custom/MLNUI/z_c_centerhor.jpg" width = "600" />

<br></br>

`Gravity.CENTER_VERTICAL` 子view统一垂直居中对齐。

<img src="https://s.momocdn.com/w/u/others/custom/MLNUI/z_c_centerver.jpg" width = "600" />

<br></br>

`Gravity.CENTER` 子view统一居中对齐。

<img src="https://s.momocdn.com/w/u/others/custom/MLNUI/z_c_center.jpg" width = "600" />



**⚠️注意：ZStack的childGravity与现有的View的gravity兼容。同一方向上，子View的gravity优先级高于容器的childGravity。**

我们将demo中设置 `ZStack().childGravity(Gravity.CENTER)`，再将子view的gravity设置还原，ui显示如下图。


<img src="https://s.momocdn.com/w/u/others/custom/MLNUI/z_c_gravity.jpg" width = "600" />

<br></br>

### Spacer
占位布局，需配合`HStack`、`VStack`使用。通过设置`width`、`height`，来达到想要的效果。

我们以下图布局为例，开始使用Spacer。

<img src="https://s.momocdn.com/w/u/others/custom/MLNUI/spacer1.jpg" width = "600" />

#### 1. 不设置宽高，Spacer会占用所有剩余空间。

<img src="https://s.momocdn.com/w/u/others/custom/MLNUI/spacer2.jpg" width = "600" />

```
colorLabel(str, color, size) {
    Label(str)
            .textColor(color)
            .fontSize(size)
}
---
--- UI
ui = {
    --- layout views
    HStack()
            .subs(

            colorLabel("评分4.5", Color(250, 60, 100, 1), 12)
    ,
            colorLabel("销量66", Color(50, 50, 50, 1), 12)
    ,
            Spacer()
    ,
            colorLabel("35分钟", Color(50, 150, 50, 1), 12)
    ,
            colorLabel("1.2km", Color(50, 50, 150, 1), 12)
    )

}
```
<br></br>

#### 2. 设置宽高，Spacer只占用设置的尺寸。

<img src="https://s.momocdn.com/w/u/others/custom/MLNUI/spacer3.jpg" width = "600" />

```
HStack()
            .subs(

            colorLabel("评分4.5", Color(250, 60, 100, 1), 12)
    ,
            colorLabel("销量66", Color(50, 50, 50, 1), 12)
    ,
            Spacer().width(20).height(20)
    ,
            colorLabel("35分钟", Color(50, 150, 50, 1), 12)
    ,
            colorLabel("1.2km", Color(50, 50, 150, 1), 12)
    )
```
<br></br>

#### 3. 存在多个未设置宽高的Spacer，剩余空间由多个Spacer平分。

<img src="https://s.momocdn.com/w/u/others/custom/MLNUI/spacer4.jpg" width = "600" />

```
HStack()
            .subs(

            colorLabel("评分4.5", Color(250, 60, 100, 1), 12)
    ,
            colorLabel("销量66", Color(50, 50, 50, 1), 12)
    ,
            Spacer()
    ,
            colorLabel("35分钟", Color(50, 150, 50, 1), 12)
    ,
            Spacer()
    ,
            colorLabel("1.2km", Color(50, 50, 150, 1), 12)
    )
```

<br></br>

#### 4. 存在多个 设置宽高 和 未设置宽高 的Spacer混合使用时，设置宽高的Spacer占用设置的尺寸，剩余空间由多个未设置宽高的Spacer平分。

<img src="https://s.momocdn.com/w/u/others/custom/MLNUI/spacer5.jpg" width = "600" />

```
HStack()
            .subs(

            colorLabel("评分4.5", Color(250, 60, 100, 1), 12)
    ,
            Spacer().width(20).height(20)
    ,
            colorLabel("销量66", Color(50, 50, 50, 1), 12)
    ,
            Spacer()
    ,
            colorLabel("35分钟", Color(50, 150, 50, 1), 12)
    ,
            Spacer()
    ,
            colorLabel("1.2km", Color(50, 50, 150, 1), 12)
    )
```

<br></br>

<details>
<summary>点击查看完整demo</summary>

```
mLabel(str, bgColor) {
    Label(str)
        .textColor(Color(255, 255, 255, 0.8))
        .padding(3, 5, 3, 5)
        .bgColor(bgColor)
        .fontSize(10)
}

colorLabel(str, color, size) {
    Label(str)
        .textColor(color)
        .fontSize(size)
}
mLayout(str, imgBool) {
    HStack()
        .width(MeasurementType.WRAP_CONTENT)
        .padding(0, 5, 0, 5)
        .bgColor(Color(220, 220, 220, 0.5))
        .cornerRadius(5)
        .height(28)
        .crossAxisAlignment(CrossAxisAlignment.CENTER)
        .left(3)
        .right(3)
        .top(3)
        .bottom(3)
        .subs(
        ImageView()
            .width(18)
            .height(18)
            .image("https://s.momocdn.com/w/u/others/custom/MLNUI/icon.png")
            .bind(function()
            if imgBool then
                self.gone(false)
            else
                self.gone(true)
            end
        end)
    ,
        Label(str)
            .fontSize(12)
    )

}
---
--- UI
ui = {
    --- layout views
    VStack().width(MeasurementType.MATCH_PARENT)
            .subs(
        colorLabel("热门搜索", Color(20, 20, 20, 1), 14)

    ,
        HStack().bgColor(Color(220, 230, 200, 0.2))
                .wrap(WrapType.WRAP)
                .subs(
            mLayout("汉堡", true)
        ,
            mLayout("龙虾饭", true)
        ,
            mLayout("番茄米线", false)
        ,
            mLayout("健康蔬菜沙拉", true)
        ,
            mLayout("车厘子优选", true)
        ,
            mLayout("藤椒麻辣香锅", false)
        )

    ,
        ZStack()
            .bgColor(Color(220, 230, 200, 1))
            .childGravity(Gravity.CENTER)
            .width(MeasurementType.MATCH_PARENT)
            .subs(
            VStack().mainAxisAlignment(MainAxisAlignment.SPACE_EVENLY)
                    .crossAxisAlignment(CrossAxisAlignment.START)
                    .width(250)
                    .height(100)
                    .subs(
                colorLabel("小龙虾饭 ", Color(20, 20, 20, 1), 14)
            ,
                colorLabel("起送 ¥20", Color(120, 120, 120, 1), 12)
            ,
                HStack()
                    .subs(

                    colorLabel("评分4.5", Color(250, 60, 100, 1), 12)
                ,
                    colorLabel(" 销量66", Color(50, 50, 50, 1), 12)
                ,
                    Spacer()
                ,
                    colorLabel("35分钟", Color(50, 150, 50, 1), 12)
                ,
                    colorLabel(" 1.2km", Color(50, 50, 150, 1), 12)
                )
            ,
                HStack()
                    .mainAxisAlignment(MainAxisAlignment.SPACE_BETWEEN)
                    .subs(
                    mLabel("支持自取", Color(100, 120, 200, 0.8))
                ,
                    mLabel("食无忧", Color(140, 120, 200, 0.8))
                ,
                    mLabel("津贴2元", Color(180, 150, 100, 0.8))
                ,
                    mLabel("会员专享", Color(180, 100, 100, 0.8))
                ,
                    mLabel("首单立减", Color(150, 60, 100, 0.8))
                )
            )
        ,
            OverImageView("https://hbimg.huabanimg.com/7c41bc5871d74c9036932ca9bba76de363727be113b6fd-NApej6_fw658")
                .width(50)
                .height(50)
                .gravity(Gravity.LEFT)
                .contentMode(ContentMode.SCALE_ASPECT_FILL)
                .cornerRadius(40)
                .overlay(ImageView("https://s.momocdn.com/w/u/others/custom/MLNUI/hot2.png")
                             .width(15)
                             .height(15)
                             .gravity(Gravity.RIGHT)
            )
        ,

            mLabel("分享", Color(100, 100, 200, 1), 12)
                .gravity(MBit.bor(Gravity.RIGHT, Gravity.TOP))
        ,
            mLabel("赞", Color(150, 60, 100, 1), 12)
                .gravity(MBit.bor(Gravity.RIGHT, Gravity.BOTTOM))
        )
    ,
        HStack().subs(
            mLabel("\"吃货强推\"", Color(200, 100, 0, 0.5))
                .width(60)
        ,
            mLabel("\"人气飙升\"", Color(100, 100, 0, 0.5))
                .width(60)
                .weight(2)
        ,
            mLabel("\"赞\"", Color(200, 100, 0, 0.5))
                .weight(1)
        ,
            mLabel("\"就很棒哇\"", Color(100, 100, 0, 0.5))
                .width(MeasurementType.WRAP_CONTENT)
                .weight(2)
        ,
            mLabel("\"吃货强推啊啊啊啊\"", Color(200, 100, 0, 0.5))
                .weight(3)
        )
    )
}

---
--- preview
function preview()
end
```
</details>

使用过程中，如有任何问题，欢迎反馈～


