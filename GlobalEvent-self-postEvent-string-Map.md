title: GlobalEvent:postEvent(string a, Map b)
comments: false
---

# 简介
在lua中发送事件通知

根据事件名字和参数字典发送消息通知 
 event: 事件名字 
 param: 
 1.key:dst_l_evn value:[Locales](Locales.html) 目标环境，多环境可用 + 连接，不可为空，[Locales](Locales.html)。
 2.key:l_evnString value:String 事件源，可为空 
 3.key:event_msg value:String 具体消息内容
- @param a string event：事件名字
- @param b Map params：参数描述，详见详述
