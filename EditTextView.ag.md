[点击查看EditTextView的Demo](https://github.com/momotech/MLN/wiki/EditTextViewDemo.ag)
# 继承关系 
> [EditTextView](https://github.com/momotech/MLN/wiki/EditTextView.ag) <font color=#FF1493 >extends</font> [View](https://github.com/momotech/MLN/wiki/View.ag) 

# 简介
编辑框


⚠️  非容器视图，不可以添加子视图

# 构造方法
 [EditTextView](https://github.com/momotech/MLN/wiki/EditTextView-EditTextView-EditTextView)()
 构造方法

 [EditTextView](https://github.com/momotech/MLN/wiki/EditTextView-EditTextView-EditTextView-string)(string text)
 构造方法

# API
#### [ID](https://github.com/momotech/MLN/wiki/EditTextView-self-ID-string)(string id)
 设置视图id

#### [bind](https://github.com/momotech/MLN/wiki/EditTextView-self-bind-function)(function func)
 绑定函数

#### [placeholder](https://github.com/momotech/MLN/wiki/EditTextView-self-placeholder-string)(string placeholder)
 设置占位文字

#### [placeholder](https://github.com/momotech/MLN/wiki/EditTextView-string-placeholder)()
 获取占位文字

#### [placeholderColor](https://github.com/momotech/MLN/wiki/EditTextView-self-placeholderColor-Color)([Color](https://github.com/momotech/MLN/wiki/Color.ag) placeholderColor)
 设置占位文字颜色

#### [placeholderColor](https://github.com/momotech/MLN/wiki/EditTextView-Color-placeholderColor)()
 获取占位文字颜色

#### [textColor](https://github.com/momotech/MLN/wiki/EditTextView-self-textColor-Color)([Color](https://github.com/momotech/MLN/wiki/Color.ag) textColor)
 设置文本颜色

#### [textColor](https://github.com/momotech/MLN/wiki/EditTextView-Color-textColor)()
 获取文本颜色

#### [fontSize](https://github.com/momotech/MLN/wiki/EditTextView-self-fontSize-number)(number fontSize)
 设置文字大小

#### [fontSize](https://github.com/momotech/MLN/wiki/EditTextView-number-fontSize)()
 获取字体大小

#### [inputMode](https://github.com/momotech/MLN/wiki/EditTextView-self-inputMode-EditTextViewInputMode)([EditTextViewInputMode](https://github.com/momotech/MLN/wiki/EditTextViewInputMode.ag) inputMode)
 设置输入模式

#### [inputMode](https://github.com/momotech/MLN/wiki/EditTextView-EditTextViewInputMode-inputMode)()
 获取输入模式

#### [passwordMode](https://github.com/momotech/MLN/wiki/EditTextView-self-passwordMode-boolean)([boolean](https://github.com/momotech/MLN/wiki/boolean.ag) passwordMode)
 设置密码模式

⚠️  输入字符以*号显示，可正常获取输入内容，如需限制输入内容，可自行制定规则。（PS: 两端只有单行模式支持密码输入，iOS输入文本的情况下，切换为密码模式后初次输入会将光标置于行尾 ）

#### [passwordMode](https://github.com/momotech/MLN/wiki/EditTextView-boolean-passwordMode)()
 获取是否为密码模式状态

#### [returnMode](https://github.com/momotech/MLN/wiki/EditTextView-self-returnMode-ReturnType)([ReturnType](https://github.com/momotech/MLN/wiki/ReturnType.ag) returnMode)
 设置键盘返回按钮模式，只在单行模式有效

#### [returnMode](https://github.com/momotech/MLN/wiki/EditTextView-ReturnType-returnMode)()
 获取键盘返回按钮模式，只在单行模式有效

#### [textAlign](https://github.com/momotech/MLN/wiki/EditTextView-self-textAlign-TextAlign)([TextAlign](https://github.com/momotech/MLN/wiki/TextAlign.ag) textAlign)
 设置文本对其方式

#### [textAlign](https://github.com/momotech/MLN/wiki/EditTextView-TextAlign-textAlign)()
 获取文本对其方式

#### [maxBytes](https://github.com/momotech/MLN/wiki/EditTextView-self-maxBytes-number)(number maxBytes)
 设置最大字节数

⚠️  最大字节数，汉字两个字节，表情四个字节(组合表情占据4个以上字节)，其他一个字节

#### [maxBytes](https://github.com/momotech/MLN/wiki/EditTextView-number-maxBytes)()
 获取最大字节数

#### [maxLength](https://github.com/momotech/MLN/wiki/EditTextView-self-maxLength-number)(number maxLength)
 设置最大字符数

#### [maxLength](https://github.com/momotech/MLN/wiki/EditTextView-number-maxLength)()
 返回最大字符数

#### [text](https://github.com/momotech/MLN/wiki/EditTextView-self-text-string)(string text)
 设置文本内容

#### [text](https://github.com/momotech/MLN/wiki/EditTextView-string-text)()
 获取文本内容

#### [fontNameSize](https://github.com/momotech/MLN/wiki/EditTextView-self-fontNameSize-string-number)(string fontName, number fontSize)
 设置字体及大小

#### [singleLine](https://github.com/momotech/MLN/wiki/EditTextView-self-singleLine-boolean)([boolean](https://github.com/momotech/MLN/wiki/boolean.ag) single)
 单行模式

⚠️  单行模式，需要先调用，再设置其他属性，否则可能导致展示异常

#### [setBeginChangingCallback](https://github.com/momotech/MLN/wiki/EditTextView-self-setBeginChangingCallback-function)(function beginChangeCallback)
 设置内容开始改变的回调

#### [setDidChangingCallback](https://github.com/momotech/MLN/wiki/EditTextView-self-setDidChangingCallback-function)(function didChangingCallback)
 设置文字已经修改的回调

#### [setEndChangedCallback](https://github.com/momotech/MLN/wiki/EditTextView-self-setEndChangedCallback-function)(function endChangeCallback)
 设置内容修改完毕的回调

#### [setReturnCallback](https://github.com/momotech/MLN/wiki/EditTextView-self-setReturnCallback-function)(function returnCallback)
 设置点击键盘'Return'按钮的回调

#### [setCanEdit](https://github.com/momotech/MLN/wiki/EditTextView-self-setCanEdit-boolean)([boolean](https://github.com/momotech/MLN/wiki/boolean.ag) canEdit)
 设置文本是否可编辑

#### [padding](https://github.com/momotech/MLN/wiki/EditTextView-self-padding-number-number-number-number)(number top, number right, number bottom, number left)
 设置view的内边距

#### [dismissKeyboard](https://github.com/momotech/MLN/wiki/EditTextView-self-dismissKeyboard)()
 取消键盘显示

#### [showKeyboard](https://github.com/momotech/MLN/wiki/EditTextView-self-showKeyboard)()
 弹出键盘显示

#### [setCursorColor](https://github.com/momotech/MLN/wiki/EditTextView-self-setCursorColor-Color)([Color](https://github.com/momotech/MLN/wiki/Color.ag) cursorColor)
 设置光标颜色

#### ~~addView(View view)~~ [❌](https://github.com/momotech/MLN/wiki/EditTextView-self-addView-View)
 添加子视图

