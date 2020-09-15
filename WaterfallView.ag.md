[点击查看WaterfallView的Demo](https://github.com/momotech/MLN/wiki/WaterfallViewDemo.ag)
# 继承关系 
> [WaterfallView](https://github.com/momotech/MLN/wiki/WaterfallView.ag) <font color=#FF1493 >extends</font> [CollectionView](https://github.com/momotech/MLN/wiki/CollectionView.ag) <font color=#FF1493 >extends</font> [View](https://github.com/momotech/MLN/wiki/View.ag) 

# 简介
瀑布流,展示高度不一的数据流

瀑布流，主要用来展示比例不一致的数据，控件会根据回调的高度对每个元素逐个排布

⚠️  该控件只有布局，具体想要产生效果需要配合布局和数据源方法的类一起, iOS默认展示滚动指示，android默认不展示

# 构造方法
 [WaterfallView](https://github.com/momotech/MLN/wiki/WaterfallView-self-WaterfallView)()
 构造方法

 [WaterfallView](https://github.com/momotech/MLN/wiki/WaterfallView-self-WaterfallView-table)([table](https://github.com/momotech/MLN/wiki/table.ag) sourceData)
 构造方法

⚠️  绑定数据源

 [WaterfallView](https://github.com/momotech/MLN/wiki/WaterfallView-self-WaterfallView-boolean-boolean)([boolean](https://github.com/momotech/MLN/wiki/boolean.ag) refreshEnable, [boolean](https://github.com/momotech/MLN/wiki/boolean.ag) loadEnable)
 构造方法

# API
#### [bindData](https://github.com/momotech/MLN/wiki/WaterfallView-self-bindData-table)([table](https://github.com/momotech/MLN/wiki/table.ag) sourceData)
 绑定数据

#### [bindCell](https://github.com/momotech/MLN/wiki/WaterfallView-self-bindCell-function)(function func)
 绑定cell

#### [bindHeader](https://github.com/momotech/MLN/wiki/WaterfallView-self-bindHeader-View)([View](https://github.com/momotech/MLN/wiki/View.ag) headerView)
 添加瀑布流布局的header

#### [useAllSpanForLoading](https://github.com/momotech/MLN/wiki/WaterfallView-self-useAllSpanForLoading-boolean)([boolean](https://github.com/momotech/MLN/wiki/boolean.ag) isUse)
 设置数据加载指示器是否占用一行，默认不占用

⚠️  iOS无效

#### [i_bounces](https://github.com/momotech/MLN/wiki/WaterfallView-self-i_bounces-boolean)([boolean](https://github.com/momotech/MLN/wiki/boolean.ag) bounces)
 设置是否开启弹性效果

⚠️  iOS私有方法，仅在必要时使用，使用时需判断平台

#### [i_bounces](https://github.com/momotech/MLN/wiki/WaterfallView-boolean-i_bounces)()
 获取是否开启弹性效果

⚠️  iOS私有方法，仅在必要时使用，使用时需判断平台

#### [i_bounceHorizontal](https://github.com/momotech/MLN/wiki/WaterfallView-self-i_bounceHorizontal-boolean)([boolean](https://github.com/momotech/MLN/wiki/boolean.ag) bounces)
 设置是否开启横向弹性效果

⚠️  iOS私有方法，仅在必要时使用，使用时需判断平台

#### [i_bounceHorizontal](https://github.com/momotech/MLN/wiki/WaterfallView-boolean-i_bounceHorizontal)()
 获取是否开启横向弹性效果

⚠️  iOS私有方法，仅在必要时使用，使用时需判断平台

#### [i_bounceVertical](https://github.com/momotech/MLN/wiki/WaterfallView-self-i_bounceVertical-boolean)([boolean](https://github.com/momotech/MLN/wiki/boolean.ag) bounces)
 设置是否开启垂直弹性效果

⚠️  iOS私有方法，仅在必要时使用，使用时需判断平台

#### [i_bounceVertical](https://github.com/momotech/MLN/wiki/WaterfallView-boolean-i_bounceVertical)()
 获取是否开启垂直弹性效果

⚠️  iOS私有方法，仅在必要时使用，使用时需判断平台

#### [visibleCells](https://github.com/momotech/MLN/wiki/WaterfallView-Array-visibleCells)()
 返回当前屏幕展示的所有cell

⚠️  window:destroy()回调里，获取不到visibleCells

#### [layoutInset](https://github.com/momotech/MLN/wiki/WaterfallView-self-layoutInset-number-number-number-number)(number top, number left, number bottom, number right)
 设置布局的内边距

