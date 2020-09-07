[点击查看Switch的Demo](https://github.com/momotech/MLN/wiki/SwitchDemo.ag)
# 继承关系 
> [Switch](https://github.com/momotech/MLN/wiki/Switch.ag) <font color=#FF1493 >extends</font> [View](https://github.com/momotech/MLN/wiki/View.ag) 

# 简介
开关视图控件


⚠️  非容器视图，不可以添加子视图

# 构造方法
 [Switch](https://github.com/momotech/MLN/wiki/Switch-self-Switch)()
 创建开关视图

# API
#### [ID](https://github.com/momotech/MLN/wiki/Switch-self-ID-string)(string id)
 设置视图id

#### [bind](https://github.com/momotech/MLN/wiki/Switch-self-bind-function)(function func)
 绑定函数

#### [on](https://github.com/momotech/MLN/wiki/Switch-self-on-boolean)([boolean](https://github.com/momotech/MLN/wiki/boolean.ag) isOn)
 设置开关状态

⚠️  两端默认小球颜色和选中主题色可能不一致，如需保持一致，建议使用setThumbColor和setSelectedColor方法自定义设置

#### [on](https://github.com/momotech/MLN/wiki/Switch-boolean-on)()
 获取开关状态

#### [setSwitchChangedCallback](https://github.com/momotech/MLN/wiki/Switch-self-setSwitchChangedCallback-function)(function callback)
 开关状态改变回调

#### ~~addView(View view)~~ [❌](https://github.com/momotech/MLN/wiki/Switch-self-addView-View)
 添加子视图

#### [setThumbColor](https://github.com/momotech/MLN/wiki/Switch-self-setThumbColor-Color)([Color](https://github.com/momotech/MLN/wiki/Color.ag) thumbColor)
 设置圆点颜色

#### [setNormalColor](https://github.com/momotech/MLN/wiki/Switch-self-setNormalColor-Color)([Color](https://github.com/momotech/MLN/wiki/Color.ag) normalColor)
 设置边框以及背景色，未选中主题色

⚠️  Android系统在6.0以上该方法才生效

#### [setSelectedColor](https://github.com/momotech/MLN/wiki/Switch-self-setSelectedColor-Color)([Color](https://github.com/momotech/MLN/wiki/Color.ag) selectedColor)
 设置选中后的主题色

⚠️  Android系统在6.0以上该方法才生效

