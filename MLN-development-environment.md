## Overview   

```    
Setting up development environment through the following steps:
1. Install IDEA, Lua plugin and hot-reload plugin;
2. Download MLN template project;
3. Download and install the hot-reload application;
4. Start to develop. 
```   

#### 1. Install IntelliJ IDEA     

##### 1.1  Download IDEA   
&emsp;&emsp;[IDEA download address](https://www.jetbrains.com/idea/download/other.html). Just install by default after downloading the installation package.  
##### 1.2 Install Lua plugin  
&emsp;&emsp;(i) Download [EmmyLua](https://ci.appveyor.com/api/buildjobs/0u2iewk7su5uwe60/artifacts/build%2Fdistributions%2FIntelliJ-EmmyLua-1.3.0.135-neggaqnw-IDEA182.zip)   
&emsp;&emsp;(ii) Open IDEA and click `Configure`, then select Preferences-> Plugins-> ⚙-> Install Plugin from Disk. Find the downloaded archive and restart IDEA.   
##### 1.3 Install hot-reload plugin  
&emsp;&emsp;(i) Download [LuaNative](https://github.com/momotech/MLN/raw/master/Tools/MomoLuaNative.zip), The compressed file extension must be zip.  
&emsp;&emsp;(ii) The steps are the same as (ii) above. </br>
![](https://s.momocdn.com/w/u/others/custom/20191206/插件/插件截图2.png)

#### 2. Download MLN template project  
##### 2.1 Clone MLN template project  
   
    git clone https://github.com/momotech/MLN_Toolkit
   
##### 2.2 Open template project with IDEA  
open IDEA -> find the MLNTemplate directory -> open the project(⚠️Select the MLNTemplate directory instead of directly opening the MLN_Toolkit directory)  
![](https://s.momocdn.com/w/u/others/custom/LuaNative/w0.png)   

#### 3. Download and install Hot-Reload Application  
##### 3.1 Clone MLN client project    
    
    git clone https://github.com/momotech/MLN
        
##### 3.2 Run on phone  
* Android: Find the MLN-Android directory and open it in Android Studio. Click run button to install the application on your phone.  
Problems you may encounter during installation:  
(i) If you encounter an error like `Error: No such property: GradleVersion for class: JetGradlePlugin`, please upgrade Android Studio to version 3.5.  
(ii) If you encounter a gradle incompatibility problem, please use version 5.1.1 for gradle and version 3.4.0 for gradle plugin in the project, then click `Sync Project With Gradle Files` in toolbar.
* Run on iOS: Find the MLN-iOS / Example / MLN.xcworkspace directory, opening it in Xcode, running and installing on your phone.  
If you encounter problems during the installation, you can go to [Demo Run](https://github.com/momotech/MLN/wiki/Demo运行) to see the solution.  

#### 4. Start to development   
In step 1, the LuaNative plugin is installed, and now we can officially start developing with hot-reload.  

&emsp;&emsp;(i) Please connect your development device to the computer via USB, open the app installed in step 3 and enter the hot-reload page in app(hot-reload page is necessary for connecting). Click the LuaNative tab in the lower left corner of IDEA, as follows.  
![](https://s.momocdn.com/w/u/others/custom/20191206/插件/w1.png)       
&emsp;&emsp;(ii) According to your development device system, find and select your device from the corresponding options under `Devices Info`. If you cannot find your phone or the connection is unsuccessful, try restarting IDEA and replugging the phone.     
&emsp;&emsp;(iii) In the src directory, select a lua file as the entry (the entry file must be in the src directory). For example, we can select index.lua and right-click the `Make As Entry File` option.  
![](https://s.momocdn.com/w/u/others/custom/LuaNative/temp.png)
&emsp;&emsp;(iv) The entry file in the "EntryFile" tab is updated to index.lua. Paste the test code below into the entry file, and click the refresh button under the "EntryFile" tab. The mobile phone will update the UI interface synchronously.  
     
    label = Label()
    label:setGravity(Gravity.CENTER)
    label:text("Hello MLN!")
    window:addView(label)
     
&emsp;&emsp;(v) If turning on the "Auto Sync" function, checking and updating action will be automatically done when editting the entry file. If closing, you must click the refresh button to update files from IDEA to phone.  
&emsp;&emsp;(vi) Modify the content in index.lua and see if it is updated in real time!  

For more hot-reload issues, please go to [Hot-Reload](https://github.com/momotech/MLN/wiki/Hot-Reload)  

#### 5. MomoKit Code Tip Tool  
1. In the template project of step 2, the `MLNCodeHint/MomoKit` directory is the code hinting toolkit.
![](https://s.momocdn.com/w/u/others/custom/LuaNative/hint.png)
2. Class name, method name completion
![](https://s.momocdn.com/w/u/others/custom/LuaNative/hint1.png)
![](https://s.momocdn.com/w/u/others/custom/LuaNative/hint2.png)
3. Intelligent completion of function parameters
```
Complete the auto-completion by typing `closure` with Enter
```
![](https://s.momocdn.com/w/u/others/custom/LuaNative/hint3.png)
![](https://s.momocdn.com/w/u/others/custom/LuaNative/hint4.png)
4. As MomoKit is continuously added and improved, [click here to download the latest version of MomoKit] (https://github.com/momotech/MLN/raw/master/Tools/MomoKit.zip), after decompression, copy the MomoKit folder to your project In the root directory, the code hint function can be used. ⚠️ If the code prompt still does not take effect, please try to restart IDEA and try again.
     

