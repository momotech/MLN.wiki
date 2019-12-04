title: LinearLayout:requestLayout()
comments: false
---

# 简介
立即请求布局

通常情况下布局是Android会在下一帧渲染前自动布局，iOS会在当前runloop结束前自动布局，
谨慎使用该方法，除非你知道自己必须使用它来完成一些特殊操作
- @note  请谨慎使用该方法
