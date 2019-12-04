title: ViewPager:adapter(ViewPagerAdapter a)
comments: false
---

# 简介
设置数据和事件的适配器

在创建完适配器后，通过该方法绑定到ViewPager控件上
- @param a ViewPagerAdapter adapter:负责页面初始化以及事件回传
- @note  鉴于设置adapter时会触发刷新，尽量初始化完毕后再进行设置
