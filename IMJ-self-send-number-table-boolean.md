title: IMJ:send(number type, table msg, boolean sendNow)
comments: false
---

# 简介
发送消息，当出错时，将在ErrorCallback回调

- @param type number 消息类型
- @param msg table 需要发送的消息
- @param sendNow boolean 可选参数，是否立即发送，不进入发送队列，默认进入发送队列
