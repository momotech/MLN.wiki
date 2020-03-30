## 一、MlnUI简介  
### 1. 开发目的  
### 2. MlnUI工作原理  
新建一个`.llua`文件,在这个文件里写`声明式`的代码，插件会自动将`声明式`代码转译成命令式`lua`代码，放在一个以`layot_`为前缀，`.lua`为后缀的文件里，MMPaas模拟器或真机执行这个文件就能看到UI效果。

## 二、搭建开发环境   
1. 下载 [IntelliJ IDEA](https://www.jetbrains.com/idea/download/other.html)，可选择社区版本，无需注册码，下载安装包后，一路默认安装即可。  
2. 安装 [MMPaas插件](https://s.momocdn.com/w/u/others/custom/momo/20200330/MMPaas.zip)(该下载链接并非最新版插件)。依次选择IDEA->Preferences->Plugins->⚙->Install plugin from disk，选择下载好的压缩包，重启IDEA。</br>  
![](https://s.momocdn.com/w/u/others/custom/momo/20200330/MMPaas.png)
  
## 三、快速开发     
新建LLua工程，并在src目录下创建xx.llua文件，在这个文件里编辑声明式代码，`preview视图区`会自动更新视图的渲染。  
    
![image](https://raw.githubusercontent.com/wiki/momotech/MLN/demo.gif)  

