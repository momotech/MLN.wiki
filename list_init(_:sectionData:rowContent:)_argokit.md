# 简介

 根据一个多维的数据源数组，创建一个多个章节的列表

# 声明

 `init(_ style: UITableView.Style? = .plain, sectionData: [[D]], @ArgoKit.ArgoKitListBuilder rowContent: @escaping (D) -> View) where D : ArgoKit.ArgoKitIdentifiable`

# 参数

 **style**

 列表样式

 **sectionData**

 多章节的数据源，每个数据源需要遵循 ArgoKitIdentifiable 协议

 **rowContent**

 每行的内容