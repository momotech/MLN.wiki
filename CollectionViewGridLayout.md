[点击查看CollectionViewGridLayout的Demo](https://github.com/momotech/MLN/wiki/CollectionViewGridLayoutDemo.lua)
# 继承关系 
> [CollectionViewGridLayout](https://github.com/momotech/MLN/wiki/CollectionViewGridLayout) 

# 简介
指定每个视图之间的间隔以及大小

- @version  1.2.0

# 构造方法
 [CollectionViewGridLayout](https://github.com/momotech/MLN/wiki/CollectionViewGridLayout-self-CollectionViewGridLayout)()
 构造方法

# API
#### [layoutInset](https://github.com/momotech/MLN/wiki/CollectionViewGridLayout-self-layoutInset-number-number-number-number)(number a, number b, number c, number d)
 设置网格布局的内边距
@version  1.2.0

#### [lineSpacing](https://github.com/momotech/MLN/wiki/CollectionViewGridLayout-self-lineSpacing-number)(number a)
 设置cell之间的纵向间隔
⚠️  无论滚动方向是横向还是纵向，lineSpacing都代表cell之间的纵向间隔
@version  1.2.0

#### [lineSpacing](https://github.com/momotech/MLN/wiki/CollectionViewGridLayout-number-lineSpacing)()
 获取cell之间的纵向间隔
⚠️  无论滚动方向是横向还是纵向，lineSpacing都代表cell之间的纵向间隔
@version  1.2.0

#### [itemSpacing](https://github.com/momotech/MLN/wiki/CollectionViewGridLayout-self-itemSpacing-number)(number a)
 设置cell之间的横向间隔
⚠️  无论滚动方向是横向还是纵向，lineSpacing都代表cell之间的横向间隔
@version  1.2.0

#### [itemSpacing](https://github.com/momotech/MLN/wiki/CollectionViewGridLayout-number-itemSpacing)()
 获取cell之间的横向间隔
⚠️  无论滚动方向是横向还是纵向，lineSpacing都代表cell之间的横向间隔
@version  1.2.0

#### [spanCount](https://github.com/momotech/MLN/wiki/CollectionViewGridLayout-self-spanCount-number)(number a)
 设置列数(竖向滚动)、行数(横向滚动)

#### [spanCount](https://github.com/momotech/MLN/wiki/CollectionViewGridLayout-number-spanCount)()
 获取列数(竖向滚动)、行数(横向滚动)
@version  1.2.0

