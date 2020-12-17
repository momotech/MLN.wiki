# 简介

 在指定章节尾部增加新行数据

# 声明

 `func appendRows(_ rowData: [D], at section: Int = 0, with animation: UITableView.RowAnimation) -> Self where D : ArgoKit.ArgoKitIdentifiable`

# 参数

 **rowData**

 增加的每行数据源，数据源必须遵循 ArgoKitIdentifiable 协议

 **section**

 增加数据源的章节索引

 **animation**

 更新时的动画类型