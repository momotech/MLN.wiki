## Bridge分类  
根据是否需要创建实例分类（面向对象分类）：  
* 实例类型，需要在业务层创建对象，有状态，Lua可GC，或者虚拟机销毁时释放  
* 静态类型，和Java静态方法相似，不需要创建对象，无状态，和虚拟机共存亡
* 枚举类型，主要是字符串或数字枚举   
 
根据Lua调用方式分类：  
* 静态调用型: BridgeName:methodName()
* 实例调用型: object = BridgeName() object:methodName()
* 枚举调用型: BridgeName.name ----待确认
