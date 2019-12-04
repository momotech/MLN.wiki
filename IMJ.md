# 继承关系 
> [IMJ](https://github.com/momotech/MLN/wiki/IMJ) 

# 简介
<# nil #>

IMJ通信，使用自定义ip(port)来收发消息

# 构造方法
 [IMJ()](https://github.com/momotech/MLN/wiki/IMJ-self-IMJ)
 构造方法

# API
#### [setIp(String ip)](https://github.com/momotech/MLN/wiki/IMJ-self-setIp-String)
 设置IP
⚠️  连接过后，重新设置只能下次连接生效

#### [setPort(number port)](https://github.com/momotech/MLN/wiki/IMJ-self-setPort-number)
 设置端口
⚠️  连接过后，重新设置只能下次连接生效

#### [connect()](https://github.com/momotech/MLN/wiki/IMJ-self-connect)
 进行接连

#### [disconnect()](https://github.com/momotech/MLN/wiki/IMJ-self-disconnect)
 断开连接

#### [isConnected()](https://github.com/momotech/MLN/wiki/IMJ-boolean-isConnected)
 判断IMJ是否已经连接

#### [setConnectCallback(function callback)](https://github.com/momotech/MLN/wiki/IMJ-self-setConnectCallback-function)
 设置连接状态回调

#### [setReceiveCallback(function callback)](https://github.com/momotech/MLN/wiki/IMJ-self-setReceiveCallback-function)
 设置收到消息后的回调

#### [send(number type, [table](https://github.com/momotech/MLN/wiki/table) msg, [boolean](https://github.com/momotech/MLN/wiki/boolean) sendNow)](https://github.com/momotech/MLN/wiki/IMJ-self-send-number-table-boolean)
 发送消息，当出错时，将在ErrorCallback回调

#### [setErrorCallback([callback](https://github.com/momotech/MLN/wiki/callback) callback)](https://github.com/momotech/MLN/wiki/IMJ-self-setErrorCallback-callback)
 设置错误回调

