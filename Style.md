## Style

MlnUI新布局支持`Style`写法，可以达到同一样式多次复用的效果，提升代码可维护性、减少代码冗余。同时将UI样式和声明区分开，增强代码可读性。

### 1. `style`写法

* **写法1：style中仅包含常规的视图属性**

```lua
--style定义
local style1 = {
    bgColor(Color(100, 100, 200, 0.8)),
    padding(3, 5, 3, 5),
    fontSize(12),
    left(10)
}

--style使用
Label("我是style1").style(style1)
```
<img src="https://s.momocdn.com/w/u/others/custom/MLNUI/style11.jpg" width="400"/>
<br><br/>

* **写法2：style叠加使用：style中除了包含常规的视图属性之外，还包含其他style。**
```lua
--style定义
local style2 = {
    style1,
    textColor(Color(255, 255, 255, 1))
}

--style使用
Label("我是style2").style(style2)
```
<img src="https://s.momocdn.com/w/u/others/custom/MLNUI/style2.jpg" width="400"/>
<br><br/>


* **写法3：选择器方式设置`style`。**(mlnui暂不支持，后续补充wiki)
1. id选择器： 为某id组件设置style。
```
写法： [id名]([style名])
示例： label1(style1)  --为id名为label1的组件设置style1

local labelStyle = {
    cornerRadius(10),
    bgColor(Color(200, 200, 0, 1)),
    padding(5, 10, 5, 10),
}

--ui中设置label的id为label1
Label("id选择器").ID(label1)

--选择器中为id为label1的组件设置style
StyleSelector{
    label1(labelStyle)
}
```

<img src="https://s.momocdn.com/w/u/others/custom/MLNUI/style4.jpg" width="400" />

<br></br>
2. 后代选择器：为某id容器的子class组件设置style。方便把容器内的一类组件，统一设置成某种style。
```
写法： [id名].[class名]([style名]) 
示例： vstack1.Label(style1)   --为id名为vstack1的组件的子Label设置style1。"."出子view。
```

3. 类选择器：为一类组件统一设置style。
```
写法： [class名]([style名]) 
示例： ImageView(imgStyle)   --为所有ImageView设置imgStyle
```

4. 多元素选择器：为多个id组件设置style。
```
写法： [id名],[id名]([style名]) 
示例： label1, label2(style1)  --为id名为label1、label2的组件设置style1，","分隔。
```
使用如下：
```lua
StyleSelector {
    --id选择器：为id名为label1的控件设置style1
    label1(style1),
    label2(style2),
    --img1(imgStyle),
    --后代选择器：为id名为vstack1的控件的子Label设置style1。"."出子view。
    vstack1.ImageView(imgStyle),
    vstack1.Label(style2)
    --类选择器:为所有ImageView设置imgStyle
    --ImageView(imgStyle),
    ----多元素选择器:为id名为label1、label2的控件设置style1，","分隔。
    --label1, label2(style1)

}
---
--- UI
ui = {
    --- layout views
    VStack().ID(vstack1)
            .subs(

            Label("我是style1").style(style1)
    ,
            Label("我是style2").style(style2)
    ,
            Label("id-->label1").ID(label1)
    ,
            Label("id-->label2").ID(label2)
    ,
            ImageView().ID(img1)
    ,
            HStack().subs(
                    Label("VStack-HStack-Label")
            ,
                    ImageView()
            )
    ,
            ImageView()

    )
}
```

<img src="https://s.momocdn.com/w/u/others/custom/MLNUI/style3.jpg" width="400" />

<br></br>

### 2. `style`规则 
* **就近原则**
```
直接设置属性 > 通过style设置 （直接设置属性优先生效）
```
例如：
```lua
RED = Color(255, 0, 0, 0.6)
YELLOW = Color(255, 255, 0, 1)
PURPLE = Color(100, 100, 200, 1)
--通过style设置字体颜色为红色
local style1 = {
    textColor(RED),
    bgColor(PURPLE),
    fontSize(20)
}

---
--- UI
ui = {
    --- layout views
    HStack().subs(
            -- 直接设置字体颜色为黄色
            Label("就近原则").textColor(YELLOW).style(style1)
    )
}
```
无关`style(style1)`和`textColor(YELLOW)`的先后顺序，都始终坚持 `直接设置属性 > 通过style设置`。

因此字体颜色应该为黄色，只会覆盖style1中的`textColor`属性，其他无冲突属性`（bgColor、fontSize）`会正常生效。

<img src="https://s.momocdn.com/w/u/others/custom/MLNUI/rule2.jpg" width="400"/>
<br><br/>

* **叠加原则**

例如：
```lua
local style1 = {
    textColor(RED),
    bgColor(PURPLE),
    fontSize(20)
}

local style2 = {
    --2个style中都有textColor，以style2为准，其他无冲突属性正常生效
    style1,
    textColor(BLACK),
    width(100)
}
ui = {
    --- layout views
    --设置style(style2)
    Label("叠加原则").style(style2)
}
```
2个`style`中都有`textColor`，无关先后顺序，冲突属性都以`style2`为准，因此字体应该为黑色，其他无冲突属性正常生效。

<img src="https://s.momocdn.com/w/u/others/custom/MLNUI/rule3.jpg" width="400"/>
<br><br/>

* 选择器优先级原则待补充 