title: window-self-viewAppear-function
comments: false
---
copy下面代码，[运行试试](LuaEdit.html)
```lua
-- viewAppear 视图渲染完成后回调
window:viewAppear(function()
    Toast("viewAppear",2)
    print("window:viewAppea")
end)

```

