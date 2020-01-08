## Overview   

```    
We set up a development environment through the following steps.  
1. Install IDE, and install Lua plugin and hot reload plugin;
2. Download MLN template project;
3. Download and install the hot reload tool;
4. Start to develop. 
```   

#### 1. Install IntelliJ IDEA     

##### 1.1  Download IDEA   
&emsp;&emsp;[IDEA download address](https://www.jetbrains.com/idea/download/other.html)(2019.1 version or 2018.3 version is recommended, the hot reload plugin may fail to connect to Android phones in 2019.3 version). You can choose the community version that without registration code. Just install by default after downloading the installation package.  
##### 1.2 Install Lua plugin  
&emsp;&emsp;(i) Download [EmmyLua](https://ci.appveyor.com/api/buildjobs/0u2iewk7su5uwe60/artifacts/build%2Fdistributions%2FIntelliJ-EmmyLua-1.3.0.135-neggaqnw-IDEA182.zip)   
&emsp;&emsp;(ii) Opening the installed IDEA, clicking `Configure`, then select Preferences-> Plugins-> ⚙-> Install Plugin from Disk. To find the downloaded archive, restart IDEA.   
##### 1.3 Install hot reload plugin  
&emsp;&emsp;(i) Download [LuaNative](https://github.com/momotech/MLN/raw/master/Tools/MomoLuaNative.zip), The compressed file extension must be zip.  
&emsp;&emsp;(ii) The operation steps are the same as (ii) above. </br>
![](https://s.momocdn.com/w/u/others/custom/20191206/插件/插件截图2.png)

#### 2. Download MLN template project  
##### 2.1 Clone MLN template project  
   
    //Outsiders use the following git address
    git clone https://github.com/momotech/MLN_Toolkit
   
    //Momo internal developers use the following git address, please contact Momo number 125627252 for permission related issues
    git clone https://git.wemomo.com/LuaProject/MomoLua.git
   
##### 2.2 Open template project with IDEA  
open IDEA -> find the MLNTemplate directory -> open the project(⚠️Select the MLNTemplate directory instead of directly opening the MLN_Toolkit directory)  
![](https://s.momocdn.com/w/u/others/custom/LuaNative/w0.png)   

#### 3. Download and install Hot Reload Tool  
##### 3.1 Clone MLN client project    
    
    git clone https://github.com/momotech/MLN
        
##### 3.2 Install to phone  
* Run on Android: Find the MLN-Android directory, opening it in Android Studio, running and installing on your phone.  
Problems you may encounter during installation:  
(i) If you encounter an error like `Error: No such property: GradleVersion for class: JetGradlePlugin`, please upgrade Android Studio to version 3.5.  
(ii) If you encounter a gradle incompatibility problem, please use the recommended gradle version 5.1.1 in the project and the gradle plugin recommended 3.4.0 version, and then click `Sync Project With Gradle Files` in the toolbar.
* Run on iOS: Find the MLN-iOS / Example / MLN.xcworkspace directory, opening it in Xcode, running and installing on your phone.  
If you encounter problems during the installation, you can go to [Demo Run](https://github.com/momotech/MLN/wiki/Demo运行) to see the solution.  

#### 4. Start to development   
In step 1, we have installed the LuaNative plugin, and now we can officially start using hot reload to develop.  

&emsp;&emsp;(i) Please connect your development device to the computer via USB, opening the app installed in step 3, and enter the hot reload page(you must be in the hot reload interface to connect successfully). Click on the LuaNative tab in the lower left corner of IDEA, as follows.  
![](https://s.momocdn.com/w/u/others/custom/20191206/插件/w1.png)       
&emsp;&emsp;(ii) According to your development device system, find and select your device from the corresponding options under `Devices Info`. If you cannot find your phone or the connection is unsuccessful, try restarting IDEA and replugging the phone.     
&emsp;&emsp;(iii) In the src directory, select a lua file as the entry (the entry file must be in the src directory). For example, we can select index.lua and right-click the `Make As Entry File` option.  
![](https://s.momocdn.com/w/u/others/custom/LuaNative/w2.png)     
&emsp;&emsp;(iv) The entry file in the "EntryFile" tab is updated to index.lua. Paste the test code below into the entry file, and click the refresh button under the "EntryFile" tab. The mobile phone interface will update the UI synchronously.  
     
    label = Label()
    label:setGravity(Gravity.CENTER)
    label:text("Hello MLN!")
    window:addView(label)
     
&emsp;&emsp;(v) If turning on the "Auto Sync" function, interface will be checked and updated in real time when we edit the entry file. If closing it, users should click the refresh button to update the interface.  
&emsp;&emsp;(vi) Modify the content in index.lua and see if it is updated in real time!  

For more hot reload issues, please go to [hot reload](https://github.com/momotech/MLN/wiki/%E7%83%AD%E9%87%8D%E8%BD%BD)  

#### 5. MomoKit Code Tip Tool  
Download [MomoKit.zip](https://github.com/momotech/MLN/raw/master/Tools/MomoKit.zip). After decompressing, copy the MomoKit folder to the project root directory, and the code prompt function can be used.
     

