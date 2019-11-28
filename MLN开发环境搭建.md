## 概述 

```
扫码预览是一种简洁的方式，但是在真正的开发过程中，我们需要有更高效的方式来进行编写预览，这个时候就需要有一个完整的开发环境和动态刷新的开发方式。
经过以下几步操作，配置我们的开发环境。
1.安装IDE，并安装相关插件  
2.下载模板工程
3.下载安装app热更新工具
4.热更新方式进行开发 
```
#### 一.安装IDE
1. 下载最新的IEEA,推荐社区版本,无需注册码([IEDA](http://www.jetbrains.com/idea/download/#section=mac))
2. 为IDEA安装Lua插件 EmmyLua
	&emsp;IEDA->Preferences->Plugins, 搜索EmmyLua下载并安装
3. 为IDEA安装热更新插件LuaNative
	* 3.1. 下载插件[LuaNative](https://s.momocdn.com/w/u/others/custom/LuaNative/MomoLuaNative.zip)，注意是zip包才能正确安装
	* 3.2. IDEA->Preferences->Plugins->⚙->Install plugin from disk, 本地安装
![](https://s.momocdn.com/w/u/others/custom/LuaNative/w3.png)
4. 安装JDK，以便使用Lua的调试工具 [JDK](https://www.oracle.com/technetwork/java/javase/downloads/index.html)(断点调试用，本文不涉及)

#### 二.下载模板工程
1. 克隆MLN模板工程
```
git clone https://github.com/momotech/MLN_Toolkit
```
2. 使用IDEA打开模板工程
	启动IDEA-> 找到模版工程中MLNTemplate目录 -> Open打开模板工程![](https://s.momocdn.com/w/u/others/custom/LuaNative/w0.png)
#### 三.下载安装app热更新工具
1. 克隆热更新工程
```
git clone https://github.com/momotech/MLN
```
2. MLN中的MLN-Android、MLN-iOS分别为Android、iOS热更新包，对应在AndroidStudio、Xcode中运行安装到手机端即可
#### 四.热更新方式进行开发
```
    在第一步中，我们已经安装了LuaNative插件，现在可以正式开始使用热更新方式进行开发了
```
1. 请先将您的开发设备通过usb连接到电脑，并打开Demo应用进入热重载页面。
点击IDEA左下角的LuaNative选项卡，如下![](https://s.momocdn.com/w/u/others/custom/LuaNative/w1.png)
2. 根据您的开发设备系统，从Devices Info下对应的选项中找到并选中您的设备，如果无法找到，请尝试重启IDEA，重新热插拔手机。正常情况下，此时热重载页面会提示连接成功。
3. 在src目录下，选择一个lua文件作为入口，如我们可以选中index.lua，右键点击Make As Entry File选项。![](https://s.momocdn.com/w/u/others/custom/LuaNative/w2.png)
4. LuaNative插件处的EntryFile选项卡下，入口文件就更新为index.lua, 粘贴下方测试代码到入口文件中，并且点击EntryFile选项卡刷新按钮，手机界面便会同步更新ui。

```lua
label = Label()
label:setGravity(Gravity.CENTER)
label:text("Hello MLN!")
window:addView(label)
```
5. 自动同步功能，开启后，编辑入口lua文件后会实时进行检查，更新。关闭后，手动点击刷新按钮才会进行更新。
6. 修改一下index.lua中的文件，看一下有没有实时进行更新吧！ 