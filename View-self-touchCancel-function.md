# 简介
触摸取消的回调

设置触摸取消时的回调，并回调坐标值
- @param callback function 回调格式：
 ``` 
 function(number x,number y,number screenX,number screenY,View v,number time) 
 	 ---x:触摸点在视图中的x轴坐标 
 	 ---y:触摸点在视图中的y轴坐标 
 	 ---screenX:触摸点在屏幕中的x轴坐标 
 	 ---screenY:触摸点在屏幕中的y轴坐标 
 	 ---v:触摸事件回调的视图 
 	 ---time:触摸事件时间 
 end 
 ```

⚠️  该回调在用户移出当前视图时会调用
