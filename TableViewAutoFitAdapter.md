# 继承关系 
> [TableViewAutoFitAdapter](https://github.com/momotech/MLN/wiki/TableViewAutoFitAdapter) <font color=#FF1493 >extends</font> [TableViewAdapter](https://github.com/momotech/MLN/wiki/TableViewAdapter) 

# 简介
用于自适应Cell高度。需要配合自动布局使用


⚠️  在init和fillData时候布局尽量不要获取cell.contentView的宽高，因为这时候有可能是不准确的

# 构造方法
 [TableViewAutoFitAdapter](https://github.com/momotech/MLN/wiki/TableViewAutoFitAdapter-self-TableViewAutoFitAdapter)()
 构造方法

# API
#### ~~heightForCellByReuseId(string reuseId, function callback)~~ [❌](https://github.com/momotech/MLN/wiki/TableViewAutoFitAdapter-self-heightForCellByReuseId-string-function)
 根据复用ID回调高度

