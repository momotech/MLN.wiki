# 简介

 设置提交选中行编辑状态的闭包

# 声明

 `func commitEditingRow(_ action: @escaping (_ editingStyle: UITableViewCell.EditingStyle, _ data: D, _ indexPath: IndexPath) -> Void) -> Self`

# 参数

 **action**

 提交选中行编辑状态的闭包