# 继承关系 
> [Map](https://github.com/momotech/MLN/wiki/Map.ag) 

# 简介
可变的Key-Value存储集合

该集合类设计目的是为了解决lua与Native数据传递时的性能损耗，如果不涉及到该场景，请使用table

⚠️  Map只能存储基本数据类型（number，string）和 集合类(Map和Array), 其他类型都不允许。
需要与原生交互传递数据时使用，其余场景建议使用lua的table

# 构造方法
 [Map](https://github.com/momotech/MLN/wiki/Map-self-Map-number)(number capacity)
 创建Map集合实例

# API
#### [put](https://github.com/momotech/MLN/wiki/Map-self-put-string-string)(string key, string value)
 将Value为string的键值对存入集合

#### [put](https://github.com/momotech/MLN/wiki/Map-self-put-string-number)(string key, number value)
 将Value为number的键值对存入集合

#### [put](https://github.com/momotech/MLN/wiki/Map-self-put-string-Map)(string key, [Map](https://github.com/momotech/MLN/wiki/Map.ag) value)
 将Value为Map的键值对存入集合

#### [put](https://github.com/momotech/MLN/wiki/Map-self-put-string-Array)(string key, [Array](https://github.com/momotech/MLN/wiki/Array.ag) value)
 将Value为Array的键值对存入集合

#### [putAll](https://github.com/momotech/MLN/wiki/Map-self-putAll-Map)([Map](https://github.com/momotech/MLN/wiki/Map.ag) maps)
 将指定Map中的所有映射复制到此Map

#### [remove](https://github.com/momotech/MLN/wiki/Map-self-remove-string)(string key)
 移除指定Key对应的键值对

#### [removeAll](https://github.com/momotech/MLN/wiki/Map-self-removeAll)()
 清空当前Map集合

#### [allKeys](https://github.com/momotech/MLN/wiki/Map-self-allKeys)()
 返回所有Key的Array集合

#### [get](https://github.com/momotech/MLN/wiki/Map-number-get-string)(string key)
 获取指定Key的number值

#### [get](https://github.com/momotech/MLN/wiki/Map-string-get-string)(string key)
 获取指定Key的string值

#### [get](https://github.com/momotech/MLN/wiki/Map-Map-get-string)(string key)
 获取指定Key对应的Map值

#### [get](https://github.com/momotech/MLN/wiki/Map-Array-get-string)(string key)
 获取指定Key对应的Array值

#### [size](https://github.com/momotech/MLN/wiki/Map-number-size)()
 获取键值对数量

#### [removeObjects](https://github.com/momotech/MLN/wiki/Map-self-removeObjects-Array)([Array](https://github.com/momotech/MLN/wiki/Array.ag) keys)
 移除多个键值对

