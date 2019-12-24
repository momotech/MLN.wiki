[点击查看ImageButton的Demo](https://github.com/momotech/MLN/wiki/ImageButtonDemo.lua)
# 继承关系 
> [ImageButton](https://github.com/momotech/MLN/wiki/ImageButton) <font color=#FF1493 >extends</font> [View](https://github.com/momotech/MLN/wiki/View) 

# 简介
图片按钮控件

<br>⚠️  图片按钮控件只能设置图片，不能设置文字,如果不考虑按压时候的状态，请使用[ImageView](ImageView)，
非容器视图，不可以添加子视图

# 构造方法
 [ImageButton](https://github.com/momotech/MLN/wiki/ImageButton-self-ImageButton)()
 创建图片按钮实例

# API
#### [setImage](https://github.com/momotech/MLN/wiki/ImageButton-self-setImage-string-string)(string a, string b)
 为控件设置图片，支持本地及网络图片

#### [padding](https://github.com/momotech/MLN/wiki/ImageButton-self-padding-number-number-number-number)(number a, number b, number c, number d)
 内容的填充

#### ~~addView(View a)~~ [❌](https://github.com/momotech/MLN/wiki/ImageButton-self-addView-View)
 添加子视图

