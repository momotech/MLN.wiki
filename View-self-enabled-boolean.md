title: View:enabled(boolean usable)
comments: false
---

# 简介
设置当前视图是否可以响应用户的点击，触摸等交互事件

- @param usable boolean 是否可以用户交互
⚠️  该属性关闭后，不仅会导致自身无法响应事件，而且子视图也无法响应事件。所以当业务中遇到某些控件无法响应，可以考虑是否是自身或父视图禁用了用户交互。
