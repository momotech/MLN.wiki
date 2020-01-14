title: GlobalEvent:postEvent(string a, Map b)
comments: false
---

# 简介
在lua中发送事件通知

根据事件名字和参数字典发送消息通知 
 param字段描述 
 1.key:dst_l_evn value:Locales 目标环境，多环境可用 + 连接，不可为空，详细请看Locales。
 2.l_evnString 事件源，可为空 
 3.event_msg Map 具体消息
- @param a string event：事件名字
- @param b Map params：参数描述，详见详述
