# 继承关系 
> [IMJ](https://github.com/momotech/MLN/wiki/IMJ.ag) 

# 简介
<# nil #>

IMJ通信，使用自定义ip(port)来收发消息

# 构造方法
 [IMJ](https://github.com/momotech/MLN/wiki/IMJ-self-IMJ)()
 构造方法

# API
#### [setIp](https://github.com/momotech/MLN/wiki/IMJ-self-setIp-String)(String ip)
 设置IP

⚠️  连接过后，重新设置只能下次连接生效

#### [setPort](https://github.com/momotech/MLN/wiki/IMJ-self-setPort-number)(number port)
 设置端口

⚠️  连接过后，重新设置只能下次连接生效

#### [connect](https://github.com/momotech/MLN/wiki/IMJ-self-connect)()
 进行接连

#### [disconnect](https://github.com/momotech/MLN/wiki/IMJ-self-disconnect)()
 断开连接

#### [isConnected](https://github.com/momotech/MLN/wiki/IMJ-boolean-isConnected)()
 判断IMJ是否已经连接

#### [setConnectCallback](https://github.com/momotech/MLN/wiki/IMJ-self-setConnectCallback-function)(function callback)
 设置连接状态回调

#### [setReceiveCallback](https://github.com/momotech/MLN/wiki/IMJ-self-setReceiveCallback-function)(function callback)
 设置收到消息后的回调

#### [send](https://github.com/momotech/MLN/wiki/IMJ-self-send-number-table-boolean)(number type, [table](https://github.com/momotech/MLN/wiki/table.ag) msg, [boolean](https://github.com/momotech/MLN/wiki/boolean.ag) sendNow)
 发送消息，当出错时，将在ErrorCallback回调

#### [setErrorCallback](https://github.com/momotech/MLN/wiki/IMJ-self-setErrorCallback-callback)([callback](https://github.com/momotech/MLN/wiki/callback.ag) callback)
 设置错误回调

