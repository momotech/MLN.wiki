[点击查看window-self-viewDisappear-function的Demo](https://github.com/momotech/MLN/wiki/window-self-viewDisappear-functionDemo.lua)
# 简介
设置页面隐藏时回调

该方法会在页面退出时调用，当该页面为APP展示页面时，APP切前后台也会触发。
- @param callback function 回调格式：
 ``` 
 function() 
 end
```

⚠️  建议写在lua代码的最后，这样所有的调用方法都已加载
