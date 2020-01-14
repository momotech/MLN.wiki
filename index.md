title: 什么是MLN（MOMO Lua Native）？
commend: false
---
什么是MLN（MOMO Lua Native）？

MLN是一个移动跨平台开发框架，让开发者用一套代码构建Android、iOS应用。MLN设计思路贴近原生开发，客户端开发者的经验，可以迅速迁移到MLN上，轻易构建出跨平台移动应用。

移动跨平台开发中flutter、weex、react native，已经各自拥有大量粉丝。MLN为什么突然以黑马姿态闯入？

1、MLN专为客户端开发者设计，iOS、Android程序员非常容易上手。使用MLN不需要学习Node.js、npm、vue、ES6这些对客户端开发陌生的前端技术，也不强迫使用响应式框架。花几个小时了解下lua语言和文档就能轻松上手，客户端开发者的整个技术栈在这里都派得上用场。

2、占用包体积极小，1M左右。

3、真正的原生性能。跨平台往往意味着性能受损，得益于lua虚拟机的高性能和MLN优化，我们极大减少了“中间商吃差价”的影响，即使在低端安卓手机加载页面也仅需100毫秒（原生80），完全不影响用户体验。

我们最初开发Lua Native的目的，只是让程序员早下班半小时

**lua语法:**
 [链接地址](https://www.runoob.com/lua/lua-basic-syntax.html)
注：lua语句的执行顺序是从上到下，按行执行（lua语句都在主线程中执行）