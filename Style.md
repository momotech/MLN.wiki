### Style

MlnUI新布局支持`Style`写法，可以达到同一样式多次复用的效果，提神代码可维护性、减少代码冗余。同时将UI样式和声明区分开，增强代码可读性。

* 写法1

```
style1 = {
    textColor(Color(255, 255, 255, 1)),
    padding(3, 5, 3, 5),
    bgColor(Color(100, 100, 200, 0.8)),
    fontSize(12),
    left(10)

}
```

* 写法2

```
style2 = {
    textColor = Color(255, 255, 255, 1),
    padding = { 3, 5, 3, 5 },
    bgColor = Color(100, 100, 200, 0.8),
    fontSize = 12,
    left = 10
}
```

**使用如下：**

```
ui = {
    --- layout views
    HStack().subs(

            Label("哈哈style1").style(style1)
    ,
            Label("我是style2").style(style2)
    )

}
```

<img src="https://s.momocdn.com/w/u/others/custom/MLNUI/style.jpg" width="600"/>