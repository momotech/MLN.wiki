title: window:setStatusBarStyle(StatusBarStyle a)
comments: false
---

# 简介
设置状态栏样式

在viewAppear中设置，需要在viewDisappear中设置回原始样式
- @param a StatusBarStyle StatusBarStyle.Default or StatusBarStyle.Light
- @note  记得设置后在视图消失时置回设置前的样式
