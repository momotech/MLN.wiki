# 简介
延迟执行任务

- @param callback function 需要被延迟执行的任务，以callback形式传入。样式为：
```
function()
	--- do semoting ...
end
```

- @param delay number 延迟时间，单位：s

⚠️  虚拟机和window销毁，就会释放
