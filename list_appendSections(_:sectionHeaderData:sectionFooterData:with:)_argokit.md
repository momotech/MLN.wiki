# 简介

 在列表尾部增加新章节数据

# 声明

 `func appendSections(_ data: [[D]], sectionHeaderData: [ArgoKitIdentifiable]? = nil, sectionFooterData: [ArgoKitIdentifiable]? = nil, with animation: UITableView.RowAnimation) -> Self where D : ArgoKit.ArgoKitIdentifiable`

# 参数

 **data**

 新增章节的数据源，数据源必须遵循 ArgoKitIdentifiable 协议

 **sectionHeaderData**

 新增章节的顶部数据源，数据源必须遵循 ArgoKitIdentifiable 协议

 **sectionFooterData**

 新增章节的底部数据源，数据源必须遵循 ArgoKitIdentifiable 协议

 **animation**

 更新时的动画类型