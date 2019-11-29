Lua Native的 IDEA插件体验版来了~ 

为减少lua调试步骤繁琐，为大家提供HotReload热重载插件，操作简单。
## 插件安装步骤：
1.下载[LuaNative](https://s.momocdn.com/w/u/others/custom/LuaNative/MomoLuaNative.zip)（注：注意是zip包才能正确安装）
2.打开idea，选择 Preferences -> plugins -> 右上角设置⚙️ -> install plugin from disk。选择步骤1下载好的zip包，安装之后Installed项下便会多出我们新添加的插件Lua Native，之后重启idea即可。
3.安装成功，重启idea之后，我们会发现底部控制面板多出一栏LuaNative，相关使用操作都在这个面板中进行。（图示如下）![](https://s.momocdn.com/w/u/others/custom/LuaNative/h1.png)

## 安装最新扫码包：
1. 克隆热重载工程
```
git clone https://github.com/momotech/MLN
```
2. iOS扫码包
目录：MLN-iOS 分支：beta_iOS。在Xcode中运行安装到手机端即可。
3. Android扫码包
目录：MLN-Android 分支：android。在AndroidStudio中运行安装到手机端即可。 
4. 打开扫码包会看到 热重载 一栏，点进去，之后的操作便在这里进行。

## 插件使用说明：
### 1.设备连接
Devices Info提供USB和WIFI 2种方式连接设备。⚠️USB连接更稳定
1. 打开扫码包 点击 热重载 看到lua标示即可。点击lua标示，二维码进行wifi扫码连接，⚙️用来设置端口号 
2. 选择被识别的设备即usb连接成功。
3. pc点击Devices Info的获取本机二维码-->设备扫码二维码-->选择被识别的设备即wifi连接成功。 ![](https://s.momocdn.com/w/u/others/custom/LuaNative/h4.jpg)

### 2.入口设置
-  1.右键想要调试的lua文件 -> Mark as entry file，即可将当前lua文件设置为入口。（取消入口，同样右键 UnMark as entry file）
⚠️仅src下的lua文件可作为入口。 ![](https://s.momocdn.com/w/u/others/custom/LuaNative/h2.png)
-  2.设置好入口之后，控制面板中Entry File中便会新增对应入口。选择Entry File中对应的lua入口，点击刷新，扫码包界面便会同步显示执行结果。
若自动同步开启之后，当前入口会实时更新，仅切换入口便可快速切换界面；若关闭自动同步，需点击“刷新”更新界面。

-  3.Parameters 提供lua传参。
如：Parameters中输入key=123，然后在我们的lua入口加上以下代码便可获取相应key值。
```lua
window:getExtra():get("key")
``` 

![](https://s.momocdn.com/w/u/others/custom/LuaNative/h3.png)

-  4.设置端口号port。
当遇到端口号被占用usb无法连接时，可通过修改pc和设备的端口号，保持一致即可连接成功。
### 3.日志打印
-  Verbose：提供所有日志信息，包括报错及print信息；Log提供print打印信息；Error提供报错信息。
-  日志类型右侧编辑框可进行关键词搜索，可回车快速换下一个。
-  Error信息会标红处理。点击蓝色高亮可快速定位到报错位置。
-  过滤器设置的字符串 需从打印信息开始位置进行筛选。（如图：过滤器输入“window:getE”可成功筛选，输入“dow:getE”是不能筛选出那条信息的）

## 常见问题

- #### 连接断开
1. USB端口占用
* 这里需要修改客户端和插件端的端口，并保持一致

2. 长时间后台，iOS或安卓可能会出现连接中断
* 如果是USB方式， 重新开启就行</br>
* 如果wifi形式，重新扫码连接就行
3. 若提示AndroidStudioProfile这类错误，先关闭as，然后插件连接成功之后再重新运行as即可。原因是AndroidStudio有时会adb占用，导致插件usb连接失败。
4. 扫码连接不上  
* 需要检查下PC端和手机端是否在同一网络
* 查看是否连接VPN，需断开VPN才能连接上

使用过程中有问题或者体验不好的地方，欢迎大家反馈～