# 继承关系 
> [EditTextView](https://github.com/momotech/MLN/wiki/EditTextView) <font color=#FF1493 >extends</font> [View](https://github.com/momotech/MLN/wiki/View) 

# 简介
编辑框

⚠️  非容器视图，不可以添加子视图

# 构造方法
 [EditTextView()](https://github.com/momotech/MLN/wiki/EditTextView-EditTextView-EditTextView)
 构造方法

# API
#### [placeholder(string a)](https://github.com/momotech/MLN/wiki/EditTextView-self-placeholder-string)
 设置占位文字

#### [placeholder()](https://github.com/momotech/MLN/wiki/EditTextView-string-placeholder)
 获取占位文字

#### [placeholderColor([Color](https://github.com/momotech/MLN/wiki/Color) a)](https://github.com/momotech/MLN/wiki/EditTextView-self-placeholderColor-Color)
 设置占位文字颜色

#### [placeholderColor()](https://github.com/momotech/MLN/wiki/EditTextView-Color-placeholderColor)
 获取占位文字颜色

#### [textColor([Color](https://github.com/momotech/MLN/wiki/Color) a)](https://github.com/momotech/MLN/wiki/EditTextView-self-textColor-Color)
 设置文本颜色

#### [textColor()](https://github.com/momotech/MLN/wiki/EditTextView-Color-textColor)
 获取文本颜色

#### [fontSize(number a)](https://github.com/momotech/MLN/wiki/EditTextView-self-fontSize-number)
 设置文字大小

#### [fontSize()](https://github.com/momotech/MLN/wiki/EditTextView-number-fontSize)
 获取字体大小

#### [inputMode([EditTextViewInputMode](https://github.com/momotech/MLN/wiki/EditTextViewInputMode) a)](https://github.com/momotech/MLN/wiki/EditTextView-self-inputMode-EditTextViewInputMode)
 设置输入模式

#### [inputMode()](https://github.com/momotech/MLN/wiki/EditTextView-EditTextViewInputMode-inputMode)
 获取输入模式

#### [passwordMode([boolean](https://github.com/momotech/MLN/wiki/boolean) a)](https://github.com/momotech/MLN/wiki/EditTextView-self-passwordMode-boolean)
 设置密码模式
⚠️  输入字符以*号显示，可正常获取输入内容，如需限制输入内容，可自行制定规则。（PS: 两端只有单行模式支持密码输入，iOS输入文本的情况下，切换为密码模式后初次输入会将光标置于行尾 ）

#### [passwordMode()](https://github.com/momotech/MLN/wiki/EditTextView-boolean-passwordMode)
 获取是否为密码模式状态

#### [returnMode([ReturnType](https://github.com/momotech/MLN/wiki/ReturnType) a)](https://github.com/momotech/MLN/wiki/EditTextView-self-returnMode-ReturnType)
 设置键盘返回按钮模式，只在单行模式有效

#### [returnMode()](https://github.com/momotech/MLN/wiki/EditTextView-ReturnType-returnMode)
 获取键盘返回按钮模式，只在单行模式有效

#### [textAlign([TextAlign](https://github.com/momotech/MLN/wiki/TextAlign) a)](https://github.com/momotech/MLN/wiki/EditTextView-self-textAlign-TextAlign)
 设置文本对其方式

#### [textAlign()](https://github.com/momotech/MLN/wiki/EditTextView-TextAlign-textAlign)
 获取文本对其方式

#### [maxBytes(number a)](https://github.com/momotech/MLN/wiki/EditTextView-self-maxBytes-number)
 设置最大字节数
⚠️  最大字节数，汉字两个字节，表情四个字节(组合表情占据4个以上字节)，其他一个字节

#### [maxBytes()](https://github.com/momotech/MLN/wiki/EditTextView-number-maxBytes)
 获取最大字节数

#### [maxLength(number a)](https://github.com/momotech/MLN/wiki/EditTextView-self-maxLength-number)
 设置最大字符数

#### [maxLength()](https://github.com/momotech/MLN/wiki/EditTextView-number-maxLength)
 返回最大字符数

#### [text(string a)](https://github.com/momotech/MLN/wiki/EditTextView-self-text-string)
 设置文本内容

#### [text()](https://github.com/momotech/MLN/wiki/EditTextView-string-text)
 获取文本内容

#### [fontNameSize(string a, number b)](https://github.com/momotech/MLN/wiki/EditTextView-self-fontNameSize-string-number)
 设置字体及大小

#### [singleLine([boolean](https://github.com/momotech/MLN/wiki/boolean) a)](https://github.com/momotech/MLN/wiki/EditTextView-self-singleLine-boolean)
 单行模式
⚠️  单行模式，需要先调用，再设置其他属性，否则可能导致展示异常
@version  1.1.3

#### [setBeginChangingCallback(function a)](https://github.com/momotech/MLN/wiki/EditTextView-self-setBeginChangingCallback-function)
 设置内容开始改变的回调

#### [setDidChangingCallback(function a)](https://github.com/momotech/MLN/wiki/EditTextView-self-setDidChangingCallback-function)
 设置文字已经修改的回调

#### [setEndChangedCallback(function a)](https://github.com/momotech/MLN/wiki/EditTextView-self-setEndChangedCallback-function)
 设置内容修改完毕的回调

#### [setReturnCallback(function a)](https://github.com/momotech/MLN/wiki/EditTextView-self-setReturnCallback-function)
 设置点击键盘'Return'按钮的回调

#### [setCanEdit([boolean](https://github.com/momotech/MLN/wiki/boolean) a)](https://github.com/momotech/MLN/wiki/EditTextView-self-setCanEdit-boolean)
 设置文本是否可编辑

#### [padding(number a, number b, number c, number d)](https://github.com/momotech/MLN/wiki/EditTextView-self-padding-number-number-number-number)
 设置view的内边距

#### [dismissKeyboard()](https://github.com/momotech/MLN/wiki/EditTextView-self-dismissKeyboard)
 取消键盘显示
@version  1.0.5

#### [showKeyboard()](https://github.com/momotech/MLN/wiki/EditTextView-self-showKeyboard)
 弹出键盘显示
@version  1.1.8

#### [setCursorColor([Color](https://github.com/momotech/MLN/wiki/Color) a)](https://github.com/momotech/MLN/wiki/EditTextView-self-setCursorColor-Color)
 设置光标颜色

#### ~~addView(View a)~~ [❌](https://github.com/momotech/MLN/wiki/EditTextView-self-addView-View)
 添加子视图
⚠️  local修饰的子视图在iOS会被不定时释放,具体参考[UI组件消失问题](../docs/UI组件消失问题.html)

