## Bridge classification  
classify based on whether you need to create a instance(object-oriented classification):   
* Instance type, need to create objects in the business layer, Lua can be GC, release all unreleased instances when the virtual machine is destroyed  
* Static types, similar to native static methods, do not need to create objects, and coexist with the virtual machine  
* Enumeration type, mainly string or number enumeration  

Classification according to Lua calling mode:  
* Instance calling type: object = BridgeName() object:methodName()  
* Static calling type: BridgeName:methodName()  
* Enumerated calling type: BridgeName.name    

## 1. Written by Android Native Bridge  
``` 
Android bridging steps are divided into three steps:  
(i) New bridge class  
(ii) Writing bridge methods  
(iii) Register in Application via MLSEngine 
```    

### Android Bridge special instructions  
* Static call types can be divided into two types, one is a singleton, and the other is a static method.  
* Singleton: stateful (notify when the virtual machine is destroyed), the call is similar to static type (no need to create an object)  

### 1.1 Import MLN archive  
 