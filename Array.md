# 继承关系 
> [Array](https://github.com/momotech/MLN/wiki/Array) 

# 简介
数组，提供一个容纳对象的容器，支持string、number、Array、Map类型对象

⚠️  仅支持string、number、Map、Array类型元素

# 构造方法
 [Array()](https://github.com/momotech/MLN/wiki/Array-Array-Array)
 无参数构造方法

 [Array(number capacity)](https://github.com/momotech/MLN/wiki/Array-Array-Array-number)
 构造方法

# API
#### [add(number aNumber)](https://github.com/momotech/MLN/wiki/Array-self-add-number)
 添加number类型元素

#### [add(string aString)](https://github.com/momotech/MLN/wiki/Array-self-add-string)
 添加string类型元素

#### [add([Map](https://github.com/momotech/MLN/wiki/Map) aMap)](https://github.com/momotech/MLN/wiki/Array-self-add-Map)
 添加Map类型元素

#### [add([Array](https://github.com/momotech/MLN/wiki/Array) anArray)](https://github.com/momotech/MLN/wiki/Array-self-add-Array)
 添加Array类型元素

#### [addAll([Array](https://github.com/momotech/MLN/wiki/Array) anArray)](https://github.com/momotech/MLN/wiki/Array-self-addAll-Array)
 将指定array中所有的元素添加到到当前数组中

#### [remove(number index)](https://github.com/momotech/MLN/wiki/Array-self-remove-number)
 移除指定位置的元素
⚠️  元素的索引从1开始

#### [removeObject(string aString)](https://github.com/momotech/MLN/wiki/Array-self-removeObject-string)
 从数组中移除某个string类型元素
@version  1.2.0

#### [removeObject(number aNumber)](https://github.com/momotech/MLN/wiki/Array-self-removeObject-number)
 从数组中移除某个number类型元素
@version  1.2.0

#### [removeObject([Map](https://github.com/momotech/MLN/wiki/Map) aMap)](https://github.com/momotech/MLN/wiki/Array-self-removeObject-Map)
 从数组中移除某个Map类型元素
@version  1.2.0

#### [removeObject([Array](https://github.com/momotech/MLN/wiki/Array) anArray)](https://github.com/momotech/MLN/wiki/Array-self-removeObject-Array)
 从数组中移除某个Array类型元素
@version  1.2.0

#### [removeObjects([Array](https://github.com/momotech/MLN/wiki/Array) objects)](https://github.com/momotech/MLN/wiki/Array-self-removeObjects-Array)
 从数组中移除多个元素
@version  1.2.0

#### [removeObjectsAtRange(number fromIndex, number toIndex)](https://github.com/momotech/MLN/wiki/Array-self-removeObjectsAtRange-number-number)
 从数组中移除多个元素
⚠️  元素的索引从1开始
@version  1.2.0

#### [removeAll()](https://github.com/momotech/MLN/wiki/Array-self-removeAll)
 移除所有元素

#### [get(number index)](https://github.com/momotech/MLN/wiki/Array-self-get-number)
 根据索引获取元素
⚠️  元素的索引从1开始

#### [size()](https://github.com/momotech/MLN/wiki/Array-number-size)
 获取元素个数

#### [contains(number aNumber)](https://github.com/momotech/MLN/wiki/Array-boolean-contains-number)
 判断是否包含指定的number类型元素
@version  1.0.1

#### [contains(string aString)](https://github.com/momotech/MLN/wiki/Array-boolean-contains-string)
 判断是否包含指定的string类型元素
@version  1.0.1

#### [contains([Map](https://github.com/momotech/MLN/wiki/Map) aMap)](https://github.com/momotech/MLN/wiki/Array-boolean-contains-Map)
 判断是否包含指定的Map类型元素
@version  1.0.1

#### [contains([Array](https://github.com/momotech/MLN/wiki/Array) anArray)](https://github.com/momotech/MLN/wiki/Array-boolean-contains-Array)
 判断是否包含指定的Array类型元素
@version  1.0.1

#### [insert(number index, number aNumber)](https://github.com/momotech/MLN/wiki/Array-self-insert-number-number)
 将number类型元素插入到指定位置
⚠️  元素的索引从1开始

#### [insert(number index, string aString)](https://github.com/momotech/MLN/wiki/Array-self-insert-number-string)
 将string类型元素插入到指定位置
⚠️  元素的索引从1开始

#### [insert(number index, [Map](https://github.com/momotech/MLN/wiki/Map) aMap)](https://github.com/momotech/MLN/wiki/Array-self-insert-number-Map)
 将Map类型元素插入到指定位置
⚠️  元素的索引从1开始

#### [insert(number index, [Array](https://github.com/momotech/MLN/wiki/Array) anArray)](https://github.com/momotech/MLN/wiki/Array-self-insert-number-Array)
 将Array类型元素插入到指定位置
⚠️  元素的索引从1开始

#### [insertObjects(number fromIdx, [Array](https://github.com/momotech/MLN/wiki/Array) subArray)](https://github.com/momotech/MLN/wiki/Array-self-insertObjects-number-Array)
 向当前数组连续插入多个元素
@version  1.2.0

#### [replace(number index, number newNumber)](https://github.com/momotech/MLN/wiki/Array-self-replace-number-number)
 将指定索引位置的元素，替换为新的number类型的元素
@version  1.2.0

#### [replace(number index, string newString)](https://github.com/momotech/MLN/wiki/Array-self-replace-number-string)
 将指定索引位置的元素，替换为新的string类型的元素
@version  1.2.0

#### [replace(number index, [Map](https://github.com/momotech/MLN/wiki/Map) newMap)](https://github.com/momotech/MLN/wiki/Array-self-replace-number-Map)
 将指定索引位置的元素，替换为新的Map类型的元素
@version  1.2.0

#### [replace(number index, [Array](https://github.com/momotech/MLN/wiki/Array) newArray)](https://github.com/momotech/MLN/wiki/Array-self-replace-number-Array)
 将指定索引位置的元素，替换为新的Array类型的元素
@version  1.2.0

#### [replaceObjects(number fromIdx, [Array](https://github.com/momotech/MLN/wiki/Array) newArray)](https://github.com/momotech/MLN/wiki/Array-self-replaceObjects-number-Array)
 连续替换当前数组中的多个元素
@version  1.2.0

#### [exchange(number aIndex, number bIndex)](https://github.com/momotech/MLN/wiki/Array-self-exchange-number-number)
 交换两个元素
@version  1.2.0

#### [subArray(number a, number b)](https://github.com/momotech/MLN/wiki/Array-self-subArray-number-number)
 截取子数组
@version  1.4.1

#### [copyArray()](https://github.com/momotech/MLN/wiki/Array-array-copyArray)
 复制数组
@version  1.4.1

