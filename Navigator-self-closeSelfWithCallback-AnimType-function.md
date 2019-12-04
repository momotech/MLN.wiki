title: Navigator:closeSelfWithCallback(AnimType a, function b)
comments: false
---

# 简介
关闭自己

- @param a AnimType 指定跳转的动画类型，详情参考[AnimType](AnimType.html)
- @param b function callback
⚠️  iOS在关闭present页面时会触发结束回调，即gotoType为1时。Android任何type都会回调,同destroy时机一致
