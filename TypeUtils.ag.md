# 继承关系 
> [TypeUtils](https://github.com/momotech/MLN/wiki/TypeUtils.ag) 

# 简介
lua userdata类型判断工具

当业务使用过程中遇到需求，需要判断某个userdata是数组还是字典，使用该方法
# API
#### [isMap](https://github.com/momotech/MLN/wiki/TypeUtils-boolean-isMap-userdata)(userdata obj)
 是否是字典

⚠️  在iOS网络回调中，如果遇到json为[]空时，会被转换为字典，需要注意

#### [isArray](https://github.com/momotech/MLN/wiki/TypeUtils-boolean-isArray-userdata)(userdata obj)
 是否是数组

⚠️  在iOS网络回调中，如果遇到json为[]空时，会被转换为字典，需要注意

