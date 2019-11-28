## 概述
```
扫码预览是一种简洁的方式，但是在真正的开发过程中，我们需要有更高效的方式来进行编写预览，这个时候就需要有一个完整的开发环境和动态刷新的开发方式。经过以下几步操作，配置我们的开发环境。
1.安装IDE，并安装相关插件  
2.下载配置模板工程
3.本地扫码包环境配置，(Debug包是lua源码,Release包是编译后的包，运行效率更高，建议生产环境使用)
4.热更新方式进行开发
```
#### 一.安装IDE
1.下载最新的IEEA,推荐社区版本,无需注册码([IEDA](http://www.jetbrains.com/idea/download/#section=mac))
2.为IDEA安装Lua插件 EmmyLua
	&emsp;IEDA->Preferences->Plugins, 搜索EmmyLua下载并安装
3.为IDEA安装热更新插件LuaNative
	&emsp;3.1.下载插件[LuaNative](https://s.momocdn.com/w/u/others/custom/mln-data/LuaNative.zip)，注意是zip包才能正确安装
	&emsp;3.2.IDEA->Preferences->Plugins->⚙->Install plugin from disk, 本地安装
4. 安装JDK，以便使用Lua的调试工具 [JDK](https://www.oracle.com/technetwork/java/javase/downloads/index.html)(断点调试用，本文不涉及)

#### 二.下载安装模板工程
1.克隆MLN模板工程
```
git clone https://github.com/momotech/MLN_Toolkit
```
2.使用IDEA打开模板工程
	启动IDEA-> 找到模版工程中MLNTemplate目录 -> Open打开模板工程
	![image.png](/attach/5dc79cda02e92.png)
#### 三.热更新方式进行开发
```
    在第一步中，我们已经安装了LuaNative插件，现在可以正式开始使用热更新方式进行开发了
```
1.请先将您的开发设备通过usb连接到电脑，并打开Demo应用的热重载页面
2.点击IDEA左下角的LuaNative选项卡，我们可以看到如下
![image.png](/attach/5dc7c831ea930.png)
3.根据您的开发设备系统，从Devices Info下对应的选项中找到并选中您的设备，如果无法找到，请尝试重启IDEA，重新热插拔手机。正常情况下，此时热重载页面会提示连接成功。
4.在src目录下，选择一个lua文件作为入口，此时我们可以选中它，右键展示选项列表点击其中Make As Entry File选项。
<p>
<img src='/attach/5dd21db2c7f8d.png' width=400> </img>
</p>
5.LuaNative插件处的EntryFile选项卡下，入口文件就更新为index.lua, 粘贴下方测试代码到入口文件中，并且点击EntryFile选项卡刷新按钮，手机界面便会同步更新ui。

```lua
label = Label()
label:setGravity(Gravity.CENTER)
label:text("Hello World!")
window:addView(label)
```

<p>
<img src='/attach/5dd21843bae94.png' width=400> </img>
</p>

5.自动同步功能，开启后，编辑lua文件后会实时进行检查，更新。关闭后，手动点击刷新按钮才会进行更新。
6.修改一下index.lua中的文件，看一下有没有实时进行更新吧！  
更多LuaNative插件问题，请前往[Lua Native插件使用]()