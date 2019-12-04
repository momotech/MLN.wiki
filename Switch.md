# 继承关系 
> [Switch](https://github.com/momotech/MLN/wiki/Switch) <font color=#FF1493 >extends</font> [View](https://github.com/momotech/MLN/wiki/View) 

# 简介
开关视图控件

⚠️  非容器视图，不可以添加子视图

# 构造方法
 [Switch()](https://github.com/momotech/MLN/wiki/Switch-self-Switch)
 创建开关视图

# API
#### [on([boolean](https://github.com/momotech/MLN/wiki/boolean) a)](https://github.com/momotech/MLN/wiki/Switch-self-on-boolean)
 设置开关状态

#### [on()](https://github.com/momotech/MLN/wiki/Switch-boolean-on)
 获取开关状态

#### [setSwitchChangedCallback(function a)](https://github.com/momotech/MLN/wiki/Switch-self-setSwitchChangedCallback-function)
 开关状态改变回调

#### ~~addView(View a)~~ [❌](https://github.com/momotech/MLN/wiki/Switch-self-addView-View)
 添加子视图
⚠️  local修饰的子视图在iOS会被不定时释放,具体参考[UI组件消失问题](../docs/UI组件消失问题.html)

#### [setThumbColor([Color](https://github.com/momotech/MLN/wiki/Color) a)](https://github.com/momotech/MLN/wiki/Switch-self-setThumbColor-Color)
 设置圆点颜色

#### [setNormalColor([Color](https://github.com/momotech/MLN/wiki/Color) a)](https://github.com/momotech/MLN/wiki/Switch-self-setNormalColor-Color)
 设置边框以及背景色，未选中主题色

#### [setSelectedColor([Color](https://github.com/momotech/MLN/wiki/Color) a)](https://github.com/momotech/MLN/wiki/Switch-self-setSelectedColor-Color)
 设置选中后的主题色

