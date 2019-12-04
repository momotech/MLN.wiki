# 继承关系 
> [Map](https://github.com/momotech/MLN/wiki/Map) 

# 简介
可变的Key-Value存储集合

该集合类设计目的是为了解决lua与Native数据传递时的性能损耗，如果不涉及到该场景，请使用table
⚠️  Map只能存储基本数据类型（number，string）和 集合类(Map和Array), 其他类型都不允许。
需要与原生交互传递数据时使用，其余场景建议使用lua的table

# 构造方法
 [Map(number a)](https://github.com/momotech/MLN/wiki/Map-self-Map-number)
 创建Map集合实例

# API
#### [put(string a, string b)](https://github.com/momotech/MLN/wiki/Map-self-put-string-string)
 将Value为string的键值对存入集合

#### [put(string a, number b)](https://github.com/momotech/MLN/wiki/Map-self-put-string-number)
 将Value为number的键值对存入集合

#### [put(string a, [Map](https://github.com/momotech/MLN/wiki/Map) b)](https://github.com/momotech/MLN/wiki/Map-self-put-string-Map)
 将Value为Map的键值对存入集合

#### [put(string a, [Array](https://github.com/momotech/MLN/wiki/Array) b)](https://github.com/momotech/MLN/wiki/Map-self-put-string-Array)
 将Value为Array的键值对存入集合

#### [putAll([Map](https://github.com/momotech/MLN/wiki/Map) a)](https://github.com/momotech/MLN/wiki/Map-self-putAll-Map)
 将指定Map中的所有映射复制到此Map

#### [remove(string a)](https://github.com/momotech/MLN/wiki/Map-self-remove-string)
 移除指定Key对应的键值对

#### [removeAll()](https://github.com/momotech/MLN/wiki/Map-self-removeAll)
 清空当前Map集合

#### [allKeys()](https://github.com/momotech/MLN/wiki/Map-self-allKeys)
 返回所有Key的Array集合

#### [get(string a)](https://github.com/momotech/MLN/wiki/Map-number-get-string)
 获取指定Key的number值

#### [get(string a)](https://github.com/momotech/MLN/wiki/Map-string-get-string)
 获取指定Key的string值

#### [get(string a)](https://github.com/momotech/MLN/wiki/Map-Map-get-string)
 获取指定Key对应的Map值

#### [get(string a)](https://github.com/momotech/MLN/wiki/Map-Array-get-string)
 获取指定Key对应的Array值

#### [size()](https://github.com/momotech/MLN/wiki/Map-number-size)
 获取键值对数量

#### [removeObjects([Array](https://github.com/momotech/MLN/wiki/Array) a)](https://github.com/momotech/MLN/wiki/Map-self-removeObjects-Array)
 移除多个键值对
@version  1.2.0

