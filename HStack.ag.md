[点击查看HStack的Demo](https://github.com/momotech/MLN/wiki/HStackDemo.ag)
# 继承关系 
> [HStack](https://github.com/momotech/MLN/wiki/HStack.ag) <font color=#FF1493 >extends</font> [View](https://github.com/momotech/MLN/wiki/View.ag) 

# 简介
横向Flex布局

在Flex布局的基础上，可以通过MainAxis、CrossAxis属性，设置子View的对齐方式。

# 构造方法
 [HStack](https://github.com/momotech/MLN/wiki/HStack-HStack-HStack)()
 构造方法

 [HStack](https://github.com/momotech/MLN/wiki/HStack-HStack-HStack-boolean)([boolean](https://github.com/momotech/MLN/wiki/boolean.ag) disableVirtual)
 构造方法

# API
#### [subs](https://github.com/momotech/MLN/wiki/HStack-self-subs-View)([View](https://github.com/momotech/MLN/wiki/View.ag) subview)
 添加多个子视图

#### [addView](https://github.com/momotech/MLN/wiki/HStack-self-addView-View)([View](https://github.com/momotech/MLN/wiki/View.ag) subView)
 添加一个子视图

#### [insertView](https://github.com/momotech/MLN/wiki/HStack-self-insertView-View-number)([View](https://github.com/momotech/MLN/wiki/View.ag) subView, number idx)
 将视图插入到当前视图的某一个层级

#### [removeAllSubviews](https://github.com/momotech/MLN/wiki/HStack-self-removeAllSubviews)()
 移除当前视图所有的子视图

#### [mainAxis](https://github.com/momotech/MLN/wiki/HStack-self-mainAxis-MainAxis)([MainAxis](https://github.com/momotech/MLN/wiki/MainAxis.ag) align)
 设置主轴内对齐方式

#### [mainAxis](https://github.com/momotech/MLN/wiki/HStack-MainAxis-mainAxis)()
 获取主轴内对齐方式

#### [crossAxis](https://github.com/momotech/MLN/wiki/HStack-self-crossAxis-CrossAxis)([CrossAxis](https://github.com/momotech/MLN/wiki/CrossAxis.ag) align)
 设置交叉轴内对齐方式

#### [crossAxis](https://github.com/momotech/MLN/wiki/HStack-CrossAxis-crossAxis)()
 获取交叉轴内对齐方式

#### [crossContent](https://github.com/momotech/MLN/wiki/HStack-self-crossContent-CrossAxis)([CrossAxis](https://github.com/momotech/MLN/wiki/CrossAxis.ag) align)
 wrap换行模式，设置多行的整体，在交叉轴内对齐方式

#### [crossContent](https://github.com/momotech/MLN/wiki/HStack-CrossAxis-crossContent)()
 获取wrap换行模式，设置多行的整体，在交叉轴内对齐方式

#### [wrap](https://github.com/momotech/MLN/wiki/HStack-self-wrap-Wrap)([Wrap](https://github.com/momotech/MLN/wiki/Wrap.ag) wrap)
 主轴上，子View支持换行排列

#### [reverse](https://github.com/momotech/MLN/wiki/HStack-self-reverse-boolean)([boolean](https://github.com/momotech/MLN/wiki/boolean.ag) reverse)
 设置是否逆向布局

