# 简介

 设置每个章节的底部视图

# 声明

 `func sectionFooter<T>(_ data: [T], @ArgoKit.ArgoKitListBuilder footerContent: @escaping (T) -> View) -> Self where T : ArgoKit.ArgoKitIdentifiable`

# 参数

 **data**

 章节底部视图的数据源，数据源需遵循 ArgoKitIdentifiable 协议

 **footerContent**

 章节底部视图的内容