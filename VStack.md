[点击查看VStack的Demo](https://github.com/momotech/MLN/wiki/VStackDemo.lua)
# 继承关系 
> [VStack](https://github.com/momotech/MLN/wiki/VStack) <font color=#FF1493 >extends</font> [View](https://github.com/momotech/MLN/wiki/View) 

# 简介
纵向Flex布局

在Flex布局的基础上，可以通过MainAxis、CrossAxis属性，设置子View的对齐方式。

# 构造方法
 [VStack](https://github.com/momotech/MLN/wiki/VStack-VStack-VStack)()
 构造方法

 [VStack](https://github.com/momotech/MLN/wiki/VStack-VStack-VStack-boolean)([boolean](https://github.com/momotech/MLN/wiki/boolean) disableVirtual)
 构造方法

# API
#### [ID](https://github.com/momotech/MLN/wiki/VStack-self-ID-string)(string id)
 设置视图id

#### [bind](https://github.com/momotech/MLN/wiki/VStack-self-bind-function)(function func)
 bind

#### [mainAxis](https://github.com/momotech/MLN/wiki/VStack-self-mainAxis-MainAxis)([MainAxis](https://github.com/momotech/MLN/wiki/MainAxis) align)
 设置主轴内对齐方式

#### [mainAxis](https://github.com/momotech/MLN/wiki/VStack-MainAxis-mainAxis)()
 获取设置主轴内对齐方式

#### [crossAxis](https://github.com/momotech/MLN/wiki/VStack-self-crossAxis-CrossAxis)([CrossAxis](https://github.com/momotech/MLN/wiki/CrossAxis) align)
 设置交叉轴内对齐方式

#### [crossAxis](https://github.com/momotech/MLN/wiki/VStack-CrossAxis-crossAxis)()
 获取交叉轴内对齐方式

#### [crossContent](https://github.com/momotech/MLN/wiki/VStack-self-crossContent-CrossAxis)([CrossAxis](https://github.com/momotech/MLN/wiki/CrossAxis) align)
 wrap换行模式，设置多行的整体，在交叉轴内对齐方式

#### [crossContent](https://github.com/momotech/MLN/wiki/VStack-CrossAxis-crossContent)()
 获取wrap换行模式，设置多行的整体，在交叉轴内对齐方式

#### [wrap](https://github.com/momotech/MLN/wiki/VStack-self-wrap-Wrap)([Wrap](https://github.com/momotech/MLN/wiki/Wrap) wrap)
 主轴上，子View支持换行排列

#### [wrap](https://github.com/momotech/MLN/wiki/VStack-self-wrap-Wrap)([Wrap](https://github.com/momotech/MLN/wiki/Wrap) wrap)
 主轴上，子View支持换行排列

