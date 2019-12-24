[点击查看LinearLayout的Demo](https://github.com/momotech/MLN/wiki/LinearLayoutDemo.lua)
# 继承关系 
> [LinearLayout](https://github.com/momotech/MLN/wiki/LinearLayout) <font color=#FF1493 >extends</font> [View](https://github.com/momotech/MLN/wiki/View) 

# 简介
支持横竖向排布的容器视图控件

线性容器，类似Android原生LinearLayout的一种容器视图。分为横向和竖向，根据插入View的顺序依次布局。宽高可自适应。
<br>⚠️  该视图目前只支持单行

# 构造方法
 [LinearLayout](https://github.com/momotech/MLN/wiki/LinearLayout-self-LinearLayout-LinearType)([LinearType](https://github.com/momotech/MLN/wiki/LinearType) a)
 创建线性容器控件,默认为横向
<br>⚠️  布局方向参见[LinearType](LinearType)

# API
#### [requestLayout](https://github.com/momotech/MLN/wiki/LinearLayout-self-requestLayout)()
 立即请求布局
<br>⚠️  请谨慎使用该方法

