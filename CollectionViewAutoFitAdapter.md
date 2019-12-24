# 继承关系 
> [CollectionViewAutoFitAdapter](https://github.com/momotech/MLN/wiki/CollectionViewAutoFitAdapter) <font color=#FF1493 >extends</font> [ CollectionViewAdapter](https://github.com/momotech/MLN/wiki/ CollectionViewAdapter) 

# 简介
用于自适应Cell高度。需要配合自动布局使用

<br>⚠️  在init和fillData时候布局尽量不要获取cell.contentView的宽高，因为这时候有可能是不准确的

# 构造方法
 [CollectionViewAutoFitAdapter](https://github.com/momotech/MLN/wiki/CollectionViewAutoFitAdapter-self-CollectionViewAutoFitAdapter)()
 构造方法

# API
#### ~~sizeForCell(function a)~~ [❌](https://github.com/momotech/MLN/wiki/CollectionViewAutoFitAdapter-self-sizeForCell-function)
 设置cell大小的回调
<br>⚠️  该方法在CollectionViewAutoFitAdapter中禁止使用

#### ~~sizeForCellByReuseId(string a, function b)~~ [❌](https://github.com/momotech/MLN/wiki/CollectionViewAutoFitAdapter-self-sizeForCellByReuseId-string-function)
 根据reuseid设置cell大小的回调
<br>⚠️  该方法在CollectionViewAutoFitAdapter中禁止使用

