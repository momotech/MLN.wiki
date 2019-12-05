# 继承关系 
> [Array](https://github.com/momotech/MLN/wiki/Array) 

# 简介
数组，提供一个容纳对象的容器，支持string、number、Array、Map类型对象

⚠️  仅支持string、number、Map、Array类型元素

# 构造方法
 [Array](https://github.com/momotech/MLN/wiki/Array-Array-Array)()
 无参数构造方法

 [Array](https://github.com/momotech/MLN/wiki/Array-Array-Array-number)(number capacity)
 构造方法

# API
#### [add](https://github.com/momotech/MLN/wiki/Array-self-add-number)(number aNumber)
 添加number类型元素

#### [add](https://github.com/momotech/MLN/wiki/Array-self-add-string)(string aString)
 添加string类型元素

#### [add](https://github.com/momotech/MLN/wiki/Array-self-add-Map)([Map](https://github.com/momotech/MLN/wiki/Map) aMap)
 添加Map类型元素

#### [add](https://github.com/momotech/MLN/wiki/Array-self-add-Array)([Array](https://github.com/momotech/MLN/wiki/Array) anArray)
 添加Array类型元素

#### [addAll](https://github.com/momotech/MLN/wiki/Array-self-addAll-Array)([Array](https://github.com/momotech/MLN/wiki/Array) anArray)
 将指定array中所有的元素添加到到当前数组中

#### [remove](https://github.com/momotech/MLN/wiki/Array-self-remove-number)(number index)
 移除指定位置的元素
⚠️  元素的索引从1开始

#### [removeObject](https://github.com/momotech/MLN/wiki/Array-self-removeObject-string)(string aString)
 从数组中移除某个string类型元素
@version  1.2.0

#### [removeObject](https://github.com/momotech/MLN/wiki/Array-self-removeObject-number)(number aNumber)
 从数组中移除某个number类型元素
@version  1.2.0

#### [removeObject](https://github.com/momotech/MLN/wiki/Array-self-removeObject-Map)([Map](https://github.com/momotech/MLN/wiki/Map) aMap)
 从数组中移除某个Map类型元素
@version  1.2.0

#### [removeObject](https://github.com/momotech/MLN/wiki/Array-self-removeObject-Array)([Array](https://github.com/momotech/MLN/wiki/Array) anArray)
 从数组中移除某个Array类型元素
@version  1.2.0

#### [removeObjects](https://github.com/momotech/MLN/wiki/Array-self-removeObjects-Array)([Array](https://github.com/momotech/MLN/wiki/Array) objects)
 从数组中移除多个元素
@version  1.2.0

#### [removeObjectsAtRange](https://github.com/momotech/MLN/wiki/Array-self-removeObjectsAtRange-number-number)(number fromIndex, number toIndex)
 从数组中移除多个元素
⚠️  元素的索引从1开始
@version  1.2.0

#### [removeAll](https://github.com/momotech/MLN/wiki/Array-self-removeAll)()
 移除所有元素

#### [get](https://github.com/momotech/MLN/wiki/Array-self-get-number)(number index)
 根据索引获取元素
⚠️  元素的索引从1开始

#### [size](https://github.com/momotech/MLN/wiki/Array-number-size)()
 获取元素个数

#### [contains](https://github.com/momotech/MLN/wiki/Array-boolean-contains-number)(number aNumber)
 判断是否包含指定的number类型元素
@version  1.0.1

#### [contains](https://github.com/momotech/MLN/wiki/Array-boolean-contains-string)(string aString)
 判断是否包含指定的string类型元素
@version  1.0.1

#### [contains](https://github.com/momotech/MLN/wiki/Array-boolean-contains-Map)([Map](https://github.com/momotech/MLN/wiki/Map) aMap)
 判断是否包含指定的Map类型元素
@version  1.0.1

#### [contains](https://github.com/momotech/MLN/wiki/Array-boolean-contains-Array)([Array](https://github.com/momotech/MLN/wiki/Array) anArray)
 判断是否包含指定的Array类型元素
@version  1.0.1

#### [insert](https://github.com/momotech/MLN/wiki/Array-self-insert-number-number)(number index, number aNumber)
 将number类型元素插入到指定位置
⚠️  元素的索引从1开始

#### [insert](https://github.com/momotech/MLN/wiki/Array-self-insert-number-string)(number index, string aString)
 将string类型元素插入到指定位置
⚠️  元素的索引从1开始

#### [insert](https://github.com/momotech/MLN/wiki/Array-self-insert-number-Map)(number index, [Map](https://github.com/momotech/MLN/wiki/Map) aMap)
 将Map类型元素插入到指定位置
⚠️  元素的索引从1开始

#### [insert](https://github.com/momotech/MLN/wiki/Array-self-insert-number-Array)(number index, [Array](https://github.com/momotech/MLN/wiki/Array) anArray)
 将Array类型元素插入到指定位置
⚠️  元素的索引从1开始

#### [insertObjects](https://github.com/momotech/MLN/wiki/Array-self-insertObjects-number-Array)(number fromIdx, [Array](https://github.com/momotech/MLN/wiki/Array) subArray)
 向当前数组连续插入多个元素
@version  1.2.0

#### [replace](https://github.com/momotech/MLN/wiki/Array-self-replace-number-number)(number index, number newNumber)
 将指定索引位置的元素，替换为新的number类型的元素
@version  1.2.0

#### [replace](https://github.com/momotech/MLN/wiki/Array-self-replace-number-string)(number index, string newString)
 将指定索引位置的元素，替换为新的string类型的元素
@version  1.2.0

#### [replace](https://github.com/momotech/MLN/wiki/Array-self-replace-number-Map)(number index, [Map](https://github.com/momotech/MLN/wiki/Map) newMap)
 将指定索引位置的元素，替换为新的Map类型的元素
@version  1.2.0

#### [replace](https://github.com/momotech/MLN/wiki/Array-self-replace-number-Array)(number index, [Array](https://github.com/momotech/MLN/wiki/Array) newArray)
 将指定索引位置的元素，替换为新的Array类型的元素
@version  1.2.0

#### [replaceObjects](https://github.com/momotech/MLN/wiki/Array-self-replaceObjects-number-Array)(number fromIdx, [Array](https://github.com/momotech/MLN/wiki/Array) newArray)
 连续替换当前数组中的多个元素
@version  1.2.0

#### [exchange](https://github.com/momotech/MLN/wiki/Array-self-exchange-number-number)(number aIndex, number bIndex)
 交换两个元素
@version  1.2.0

#### [subArray](https://github.com/momotech/MLN/wiki/Array-self-subArray-number-number)(number a, number b)
 截取子数组
@version  1.4.1

#### [copyArray](https://github.com/momotech/MLN/wiki/Array-array-copyArray)()
 复制数组
@version  1.4.1

