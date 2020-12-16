# 简介

 根据一个一维的数据源数组，创建一个只有一个章节的列表

# 声明

 `init(_ style: UITableView.Style? = .plain, data: [D], @ArgoKit.ArgoKitListBuilder rowContent: @escaping (D) -> View) where D : ArgoKit.ArgoKitIdentifiable`

# 参数

 **style** 

 列表样式

 **data**

 单章节数据源数组，必须遵循 ArgoKitIdentifiable 协议

 **rowContent**

 每行内容