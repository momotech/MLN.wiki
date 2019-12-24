# 继承关系 
> [Color](https://github.com/momotech/MLN/wiki/Color) 

# 简介
Color相关


# 构造方法
 [Color](https://github.com/momotech/MLN/wiki/Color-self-Color-number-number-number-number)(number a, number b, number c, number d)
 构造方法
<br>⚠️  Color支持Color()、Color(red, green, blue)、Color(red, green, blue, alpha)等构造方法

# API
#### [hex](https://github.com/momotech/MLN/wiki/Color-self-hex-number)(number a)
 设置除alpha通道外的颜色值, 16进制

#### [hex](https://github.com/momotech/MLN/wiki/Color-number-hex)()
 除透明通道外的颜色值, 16进制

#### [alpha](https://github.com/momotech/MLN/wiki/Color-self-alpha-number)(number a)
 设置透明通道值，0.0 ~ 1.0

#### [alpha](https://github.com/momotech/MLN/wiki/Color-number-alpha)()
 获取透明通道值，0.0 ~ 1.0

#### [red](https://github.com/momotech/MLN/wiki/Color-self-red-number)(number a)
 设置红色通道数值, 0 ~ 255

#### [red](https://github.com/momotech/MLN/wiki/Color-number-red)()
 获取红色通道数值, 0 ~ 255

#### [green](https://github.com/momotech/MLN/wiki/Color-self-green-number)(number a)
 设置绿色通道值, 0 ~ 255

#### [green](https://github.com/momotech/MLN/wiki/Color-number-green)()
 获取绿色通道值, 0 ~ 255

#### [blue](https://github.com/momotech/MLN/wiki/Color-self-blue-number)(number a)
 设置蓝色通道值, 0 ~ 255

#### [blue](https://github.com/momotech/MLN/wiki/Color-number-blue)()
 获取蓝色通道值，0 ~ 255

#### [setHexA](https://github.com/momotech/MLN/wiki/Color-self-setHexA-number-number)(number a, number b)
 通过十六进制数字、透明通道设置颜色

#### [setRGBA](https://github.com/momotech/MLN/wiki/Color-self-setRGBA-number-number-number-number)(number a, number b, number c, number d)
 设置各颜色通道及透明通道值

#### [setColor](https://github.com/momotech/MLN/wiki/Color-self-setColor-string)(string a)
 以字符串设置颜色，透明通道值在末尾

#### [setAColor](https://github.com/momotech/MLN/wiki/Color-self-setAColor-string)(string a)
 以字符串设置颜色，透明通道值在起始

#### [clear](https://github.com/momotech/MLN/wiki/Color-self-clear)()
 设置为透明颜色

