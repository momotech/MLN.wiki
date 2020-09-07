[点击查看Dialog的Demo](https://github.com/momotech/MLN/wiki/DialogDemo.ag)
# 继承关系 
> [Dialog](https://github.com/momotech/MLN/wiki/Dialog.ag) <font color=#FF1493 >extends</font> [View](https://github.com/momotech/MLN/wiki/View.ag) 

# 简介
自定义View弹窗


# 构造方法
 [Dialog](https://github.com/momotech/MLN/wiki/Dialog-self-Dialog)()
 构造方法

# API
#### [cancelable](https://github.com/momotech/MLN/wiki/Dialog-self-cancelable-boolean)([boolean](https://github.com/momotech/MLN/wiki/boolean.ag) cancelable)
 设置点击蒙版是否可取消

⚠️  默认可点击可消失

#### [cancelable](https://github.com/momotech/MLN/wiki/Dialog-boolean-cancelable)()
 获取点击蒙版是否可取消状态

#### [show](https://github.com/momotech/MLN/wiki/Dialog-self-show)()
 显示弹窗

#### [dismiss](https://github.com/momotech/MLN/wiki/Dialog-self-dismiss)()
 取消弹窗显示

#### [dialogDisAppear](https://github.com/momotech/MLN/wiki/Dialog-self-dialogDisAppear-function)(function disAppearCallback)
 dialog消失回调

#### [setContent](https://github.com/momotech/MLN/wiki/Dialog-self-setContent-View)([View](https://github.com/momotech/MLN/wiki/View.ag) content)
 设置内容View

#### [setDimAmount](https://github.com/momotech/MLN/wiki/Dialog-self-setDimAmount-number)(number alpha)
 设置背景黑色阴影alpha值

