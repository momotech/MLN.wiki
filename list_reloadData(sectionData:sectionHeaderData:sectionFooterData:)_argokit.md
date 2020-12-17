# 简介

 重新加载多个章节数据

# 声明

 `func reloadData(_ sectionData: [[D]]? = nil, sectionHeaderData: [ArgoKitIdentifiable]? = nil, sectionFooterData: [ArgoKitIdentifiable]? = nil) -> Self where D : ArgoKit.ArgoKitIdentifiable`

# 参数

**sectionData**

 更新的多个章节数据源，数据源必须遵循 ArgoKitIdentifiable 协议

 **sectionHeaderData**

 更新的多个章节顶部数据源数组，数据源必须遵循 ArgoKitIdentifiable 协议

 **sectionFooterData**

 更新的多个章节底部数据源数组，数据源必须遵循 ArgoKitIdentifiable 协议