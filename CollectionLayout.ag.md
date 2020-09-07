# 继承关系 
> [CollectionLayout](https://github.com/momotech/MLN/wiki/CollectionLayout.ag) 

# 简介
指定每个视图之间的间隔以及大小


# 构造方法
 [CollectionLayout](https://github.com/momotech/MLN/wiki/CollectionLayout-self-CollectionLayout)()
 构造方法

# API
#### [layoutInset](https://github.com/momotech/MLN/wiki/CollectionLayout-self-layoutInset-number-number-number-number)(number top, number left, number bottom, number right)
 设置网格布局的内边距

#### [lineSpacing](https://github.com/momotech/MLN/wiki/CollectionLayout-self-lineSpacing-number)(number lineSpace)
 设置cell之间的纵向间隔

⚠️  无论滚动方向是横向还是纵向，lineSpacing都代表cell之间的纵向间隔

#### [lineSpacing](https://github.com/momotech/MLN/wiki/CollectionLayout-number-lineSpacing)()
 获取cell之间的纵向间隔

⚠️  无论滚动方向是横向还是纵向，lineSpacing都代表cell之间的纵向间隔

#### [itemSpacing](https://github.com/momotech/MLN/wiki/CollectionLayout-self-itemSpacing-number)(number itemSpace)
 设置cell之间的横向间隔

⚠️  无论滚动方向是横向还是纵向，lineSpacing都代表cell之间的横向间隔

#### [itemSpacing](https://github.com/momotech/MLN/wiki/CollectionLayout-number-itemSpacing)()
 获取cell之间的横向间隔

⚠️  无论滚动方向是横向还是纵向，lineSpacing都代表cell之间的横向间隔

#### [spanCount](https://github.com/momotech/MLN/wiki/CollectionLayout-self-spanCount-number)(number spanCount)
 设置列数(竖向滚动)、行数(横向滚动)

#### [spanCount](https://github.com/momotech/MLN/wiki/CollectionLayout-number-spanCount)()
 获取列数(竖向滚动)、行数(横向滚动)

#### [ID](https://github.com/momotech/MLN/wiki/CollectionLayout-self-ID-string)(string id)
 设置视图id

