title: Switch
comments: false
---

<div style="width: 160px; float:right; margin: auto">![SwitchDemo](/pictures/SwitchDemo.png)</div>

# 示例程序
 可使用[扫码工具](../docs/scanApp.html)，扫描右侧二维码，快速查看Demo效果
 [点击查看Switch的Demo](SwitchDemo.lua.html)

# 继承关系 
> [Switch](Switch.html) <font color=#FF1493 >extends</font> [View](View.html) 

# 简介
开关视图控件

⚠️  非容器视图，不可以添加子视图

# 构造方法
 [Switch()](Switch-self-Switch.html)
 创建开关视图

# API
#### [on([boolean](boolean.html) a)](Switch-self-on-boolean.html)
 设置开关状态
⚠️  两端默认小球颜色和选中主题色可能不一致，如需保持一致，建议使用setThumbColor和setSelectedColor方法自定义设置

#### [on()](Switch-boolean-on.html)
 获取开关状态

#### [setSwitchChangedCallback(function a)](Switch-self-setSwitchChangedCallback-function.html)
 开关状态改变回调

#### ~~addView(View a)~~ [❌](Switch-self-addView-View.html)
 添加子视图

#### [setThumbColor([Color](Color.html) a)](Switch-self-setThumbColor-Color.html)
 设置圆点颜色

#### [setNormalColor([Color](Color.html) a)](Switch-self-setNormalColor-Color.html)
 设置边框以及背景色，未选中主题色
⚠️  Android系统在6.0以上该方法才生效

#### [setSelectedColor([Color](Color.html) a)](Switch-self-setSelectedColor-Color.html)
 设置选中后的主题色
⚠️  Android系统在6.0以上该方法才生效

