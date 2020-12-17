# 简介

用于显示排列在单列中的数据行的列表。

# 声明

> `public class List<D>: ScrollView`
 
# 构造方法

 [`init(style: UITableView.Style? = .plain, @ArgoKit.ArgoKitListBuilder content: @escaping () -> View) where D : ArgoKitNode`](https://github.com/momotech/MLN/wiki/list_init(style:content:)_argokit)

 根据给定的内容创建一个列表

 [`init(_ style: UITableView.Style? = .plain, data: [D], @ArgoKit.ArgoKitListBuilder rowContent: @escaping (D) -> View) where D : ArgoKit.ArgoKitIdentifiable`](https://github.com/momotech/MLN/wiki/list_init(_:data:rowContent:)_argokit)

 根据一个一维的数据源数组，创建一个只有一个章节的列表

 [`init(_ style: UITableView.Style? = .plain, sectionData: [[D]], @ArgoKit.ArgoKitListBuilder rowContent: @escaping (D) -> View) where D : ArgoKit.ArgoKitIdentifiable`](https://github.com/momotech/MLN/wiki/list_init(_:sectionData:rowContent:)_argokit)

 根据一个多维的数据源数组，创建一个多个章节的列表

# API

 [`func selectionStyle(_ value: UITableViewCell.SelectionStyle) -> Self`](https://github.com/momotech/MLN/wiki/list_selectionStyle(_:)_argokit)

 设置每行选中的样式

 [`func separatorInset(_ value: UIEdgeInsets) -> Self`](https://github.com/momotech/MLN/wiki/list_separatorInset(_:)_argokit)

 设置每行分割线的边缘缩进

 [`func separatorInsetReference(_ value: UITableView.SeparatorInsetReference) -> Self`](https://github.com/momotech/MLN/wiki/list_separatorInsetReference(_:)_argokit)
 
 设置每行分割线的边缘缩进的参考系
 
 [`func scrollToRow(at indexPath: IndexPath, at scrollPosition: UITableView.ScrollPosition, animated: Bool) -> Self`](https://github.com/momotech/MLN/wiki/list_scrollToRow(at:at:animated:)_argokit)

 将列表滚动到指定的位置

 [`func scrollToNearestSelectedRow(at scrollPosition: UITableView.ScrollPosition, animated: Bool) -> Self`](https://github.com/momotech/MLN/wiki/list_scrollToNearestSelectedRow(at:animated:)_argokit)

 将列表滚动到距离最近的选中的一行

 [`func setEditing(_ editing: Bool, animated: Bool) -> Self`](https://github.com/momotech/MLN/wiki/list_setEditing(_:animated:)_argokit)

 设置列表是否处于编辑状态

 [`func allowsSelection(_ value: Bool) -> Self`](https://github.com/momotech/MLN/wiki/list_allowsSelection(_:)_argokit)

 设置列表是否允许被选中

 [`func allowsSelectionDuringEditing(_ value: Bool) -> Self`](https://github.com/momotech/MLN/wiki/list_allowsSelectionDuringEditing(_:)_argokit)

 设置列表是否允许在编辑状态时选中

 [`func allowsMultipleSelection(_ value: Bool) -> Self`](https://github.com/momotech/MLN/wiki/list_allowsMultipleSelection(_:)_argokit)

 设置列表是否允许多选
 
 [`func allowsMultipleSelectionDuringEditing(_ value: Bool) -> Self`](https://github.com/momotech/MLN/wiki/list_allowsMultipleSelectionDuringEditing(_:)_argokit)

 设置列表是否允许在编辑状态多选

 [`func selectRow(at indexPath: IndexPath?, animated: Bool, scrollPosition: UITableView.ScrollPosition) -> Self`](https://github.com/momotech/MLN/wiki/list_selectRow(at:animated:scrollPosition:)_argokit)

 选中指定行

 [`func deselectRow(at indexPath: IndexPath, animated: Bool) -> Self`](https://github.com/momotech/MLN/wiki/list_deselectRow(at:animated:)_argokit)

 取消选中某一行

 [`func sectionIndexMinimumDisplayRowCount(_ value: Int) -> Self`](https://github.com/momotech/MLN/wiki/list_sectionIndexMinimumDisplayRowCount(_:)_argokit)

 设置索引的最小显示行数。当行数达到此值时，在列表右侧显示特殊索引

 [`func sectionIndexColor(_ value: UIColor?) -> Self`](https://github.com/momotech/MLN/wiki/list_sectionIndexColor(_:)_argokit)

 设置索引的字体颜色

 [`func sectionIndexBackgroundColor(_ value: UIColor?) -> Self`](https://github.com/momotech/MLN/wiki/list_sectionIndexBackgroundColor(_:)_argokit)

 设置索引的背景色

 [`func sectionIndexTrackingBackgroundColor(_ value: UIColor?) -> Self`](https://github.com/momotech/MLN/wiki/list_sectionIndexTrackingBackgroundColor(_:)argokit)

 设置索引拖动时的背景色

 [`func separatorStyle(_ value: UITableViewCell.SeparatorStyle) -> Self`](https://github.com/momotech/MLN/wiki/list_separatorStyle(_:)_argokit)

 设置列表每行分割线的样式

 [`func separatorColor(_ value: UIColor?) -> Self`](https://github.com/momotech/MLN/wiki/list_separatorColor(_:)_argokit)

 设置列表每行分割线的颜色

 [`func separatorEffect(_ value: UIVisualEffect?) -> Self`](https://github.com/momotech/MLN/wiki/list_separatorEffect(_:)_argokit)

 设置列表每行分割的效果

 [`func cellLayoutMarginsFollowReadableWidth(_ value: Bool) -> Self`](https://github.com/momotech/MLN/wiki/list_cellLayoutMarginsFollowReadableWidth(_:)_argokit)

 设置列表每行布局的边缘是否是沿着可读部分的宽度

 [`func insetsContentViewsToSafeArea(_ value: Bool) -> Self`](https://github.com/momotech/MLN/wiki/list_insetsContentViewsToSafeArea(_:)_argokit)
 
 设置列表内容是否根据安全区域缩进

 [`func tableHeaderView(@ArgoKit.ArgoKitViewBuilder headerContent: @escaping () -> View) -> Self`](https://github.com/momotech/MLN/wiki/list_tableHeaderView(headerContent:)_argokit)

 设置列表的顶部视图

 [`func tableFooterView(@ArgoKit.ArgoKitViewBuilder footerContent: @escaping () -> View) -> Self`](https://github.com/momotech/MLN/wiki/list_tableFooterView(footerContent:)_argokit)
 
 设置列表的底部视图

 [`func sectionHeader<T>(_ data: [T], @ArgoKit.ArgoKitListBuilder headerContent: @escaping (T) -> View) -> Self where T : ArgoKit.ArgoKitIdentifiable`](https://github.com/momotech/MLN/wiki/list_sectionHeader(_:headerContent:)_argokit)

 设置每个章节的顶部视图

 [`func sectionFooter<T>(_ data: [T], @ArgoKit.ArgoKitListBuilder footerContent: @escaping (T) -> View) -> Self where T : ArgoKit.ArgoKitIdentifiable`](https://github.com/momotech/MLN/wiki/list_sectionFooter(_:footerContent:)_argokit)
 
 设置每个章节的底部视图

 [`func remembersLastFocusedIndexPath(_ value: Bool) -> Self`](https://github.com/momotech/MLN/wiki/list_remembersLastFocusedIndexPath(_:)_argokit)

 设置是否记录最后一个聚焦的位置

 [`func selectionFollowsFocus(_ value: Bool) -> Self`](https://github.com/momotech/MLN/wiki/list_selectionFollowsFocus(_:)_argokit)

 设置选中时是否跟随聚焦

 [`func dragInteractionEnabled(_ value: Bool) -> Self`](https://github.com/momotech/MLN/wiki/list_dragInteractionEnabled(_:)_argokit)

 设置是否可以拖动列表

 [`func reloadData(_ data: [D]? = nil, sectionHeaderData: ArgoKitIdentifiable? = nil, sectionFooterData: ArgoKitIdentifiable? = nil) -> Self where D : ArgoKit.ArgoKitIdentifiable`](https://github.com/momotech/MLN/wiki/list_reloadData(_:sectionHeaderData:sectionFooterData:)_argokit)

 重新加载单章节数据

 [`func reloadData(_ sectionData: [[D]]? = nil, sectionHeaderData: [ArgoKitIdentifiable]? = nil, sectionFooterData: [ArgoKitIdentifiable]? = nil) -> Self where D : ArgoKit.ArgoKitIdentifiable`](https://github.com/momotech/MLN/wiki/list_reloadData(sectionData:sectionHeaderData:sectionFooterData:)_argokit)

 重新加载多个章节数据

 [`func reloadSections(_ sectionData: [[D]]? = nil, sectionHeaderData: [ArgoKitIdentifiable]? = nil, sectionFooterData: [ArgoKitIdentifiable]? = nil, sections: IndexSet, with animation: UITableView.RowAnimation) -> Self where D : ArgoKit.ArgoKitIdentifiable`](https://github.com/momotech/MLN/wiki/list_reloadSections(_:sectionHeaderData:sectionFooterData:sections:with:)_argokit)

 重新加载指定章节数据

 [`func appendSections(_ data: [[D]], sectionHeaderData: [ArgoKitIdentifiable]? = nil, sectionFooterData: [ArgoKitIdentifiable]? = nil, with animation: UITableView.RowAnimation) -> Self where D : ArgoKit.ArgoKitIdentifiable`](https://github.com/momotech/MLN/wiki/list_appendSections(_:sectionHeaderData:sectionFooterData:with:)_argokit)

 在列表尾部增加新章节数据
 
 [`func insertSections(_ data: [[D]], sectionHeaderData: [ArgoKitIdentifiable]? = nil, sectionFooterData: [ArgoKitIdentifiable]? = nil, at sections: IndexSet, with animation: UITableView.RowAnimation) -> Self where D : ArgoKit.ArgoKitIdentifiable`](https://github.com/momotech/MLN/wiki/list_insertSections(_:sectionHeaderData:sectionFooterData:at:with:)_argokit)
 
 在指定位置插入新章节数据

 [`func deleteSections(_ sections: IndexSet, with animation: UITableView.RowAnimation) -> Self`](https://github.com/momotech/MLN/wiki/list_deleteSections(_:with:)_argokit)
 
 删除指定章节

 [`func moveSection(_ section: Int, toSection newSection: Int) -> Self`](https://github.com/momotech/MLN/wiki/list_moveSection(_:toSection:)_argokit)

 移动某一章节数据

 [`func reloadRows(_ rowData: [D]?, at indexPaths: [IndexPath], with animation: UITableView.RowAnimation) -> Self where D : ArgoKit.ArgoKitIdentifiable`](https://github.com/momotech/MLN/wiki/list_reloadRows(_:at:with:)_argokit)
 
 重新加载指定行的数据

 [`func appendRows(_ rowData: [D], at section: Int = 0, with animation: UITableView.RowAnimation) -> Self where D : ArgoKit.ArgoKitIdentifiable`](https://github.com/momotech/MLN/wiki/list_appendRows(_:at:with:)_argokit)

 在指定章节尾部增加新行数据

 [`func insertRows(_ rowData: [D], at indexPaths: [IndexPath], with animation: UITableView.RowAnimation) -> Self where D : ArgoKit.ArgoKitIdentifiable`](https://github.com/momotech/MLN/wiki/list_insertRows(_:at:with:)_argokit)

 在指定位置插入新行数据

 [`func deleteRows(at indexPaths: [IndexPath], with animation: UITableView.RowAnimation) -> Self`](https://github.com/momotech/MLN/wiki/list_deleteRows(at:with:)_argokit)

 删除指定行的数据

 [`func moveRow(at indexPath: IndexPath, to newIndexPath: IndexPath) -> Self`](https://github.com/momotech/MLN/wiki/list_moveRow(at:to:)_argokit)

 移动某一行数据

 [`func titlesForHeaderInSection(_ value: [String]?) -> Self`](https://github.com/momotech/MLN/wiki/list_titlesForHeaderInSection(_:)_argokit)

 设置章节顶部标题

 [`func titlesForFooterInSection(_ value: [String]?) -> Self`](https://github.com/momotech/MLN/wiki/list_titlesForFooterInSection(_:)_argokit)

 设置章节尾部标题

 [`func canEditRow(_ action: @escaping (_ data: D, _ indexPath: IndexPath) -> Bool) -> Self`](https://github.com/momotech/MLN/wiki/list_canEditRow(_:)_argokit)

 设置选中行是否可以编辑的闭包

 [`func canMoveRow(_ action: @escaping (_ data: D, _ indexPath: IndexPath) -> Bool) -> Self`](https://github.com/momotech/MLN/wiki/list_canMoveRow(_:)_argokit)

 设置选中行是否可以移动的闭包

 [`func sectionIndexTitles(_ value: [String]?) -> Self`](https://github.com/momotech/MLN/wiki/list_sectionIndexTitles(_:)_argokit)

 设置右侧章节索引标题

 [`func commitEditingRow(_ action: @escaping (_ editingStyle: UITableViewCell.EditingStyle, _ data: D, _ indexPath: IndexPath) -> Void) -> Self`](https://github.com/momotech/MLN/wiki/list_commitEditingRow(_:)_argokit)

 设置提交选中行编辑状态的闭包

 [`func moveRow(_ action: @escaping (_ sourceData: D, _ destinationData: D, _ sourceIndexPath: IndexPath, _ destinationIndexPath: IndexPath) -> Void) -> Self`](https://github.com/momotech/MLN/wiki/list_moveRow(_:)_argokit)

 设置移动选中行时的闭包

 [`func prefetchRows(_ action: @escaping (_ indexPaths: [IndexPath]) -> Void) -> Self`](https://github.com/momotech/MLN/wiki/list_prefetchRows(_:)_argokit)

 设置预加载指定行的闭包

 [`func cancelPrefetchingRows(_ action: @escaping (_ indexPaths: [IndexPath]) -> Void) -> Self`](https://github.com/momotech/MLN/wiki/list_cancelPrefetchingRows(_:)_argokit)

 设置取消预加载指定行的闭包

 [`func willDisplayRow(_ action: @escaping (_ data: D, _ indexPath: IndexPath) -> Void) -> Self`](https://github.com/momotech/MLN/wiki/list_willDisplayRow(_:)_argokit)

 设置指定行即将显示的闭包

 [`func willDisplayHeaderView(_ action: @escaping (_ data: ArgoKitIdentifiable, _ section: Int) -> Void) -> Self`](https://github.com/momotech/MLN/wiki/list_willDisplayHeaderView(_:)_argokit)

 设置指定章节顶部视图即将显示的闭包

 [`func willDisplayFooterView(_ action: @escaping (_ data: ArgoKitIdentifiable, _ section: Int) -> Void) -> Self`](https://github.com/momotech/MLN/wiki/list_willDisplayFooterView(_:)_argokit)

 设置指定章节底部视图即将显示的闭包

 [`func didEndDisplayingRow(_ action: @escaping (_ data: D, _ indexPath: IndexPath) -> Void) -> Self`](https://github.com/momotech/MLN/wiki/list_didEndDisplayingRow(_:)_argokit)

 设置指定行结束展示时的闭包

 [`func didEndDisplayingHeaderView(_ action: @escaping (_ data: ArgoKitIdentifiable, _ section: Int) -> Void) -> Self`](https://github.com/momotech/MLN/wiki/list_didEndDisplayingHeaderView(_:)_argokit)

 设置指定章节顶部视图结束展示时的闭包

 [`func didEndDisplayingFooterView(_ action: @escaping (_ data: ArgoKitIdentifiable, _ section: Int) -> Void) -> Self`](https://github.com/momotech/MLN/wiki/list_didEndDisplayingFooterView(_:)_argokit)

 设置指定章节底部视图结束展示时的闭包

 [`func shouldHighlightRow(_ action: @escaping (_ data: D, _ indexPath: IndexPath) -> Bool) -> Self`](https://github.com/momotech/MLN/wiki/list_shouldHighlightRow(_:)_argokit)

 设置指定行是否可以高亮的闭包

 [`func didHighlightRow(_ action: @escaping (_ data: D, _ indexPath: IndexPath) -> Void) -> Self`](https://github.com/momotech/MLN/wiki/list_didHighlightRow(_:)_argokit)

 设置指定行已经高亮的闭包

 [`func didUnhighlightRow(_ action: @escaping (_ data: D, _ indexPath: IndexPath) -> Void) -> Self`](https://github.com/momotech/MLN/wiki/list_didUnhighlightRow(_:)_argokit)

 设置指定行结束高亮的闭包

 [`func willSelectRow(_ action: @escaping (_ data: D, _ indexPath: IndexPath) -> IndexPath?) -> Self`](https://github.com/momotech/MLN/wiki/list_willSelectRow(_:)_argokit)

 设置指定行即将选中的闭包

 [`func willDeselectRow(_ action: @escaping (_ data: D, _ indexPath: IndexPath) -> IndexPath?) -> Self`](https://github.com/momotech/MLN/wiki/list_willDeselectRow(_:)_argokit)

 设置指定行即将取消选中的闭包

 [`func didSelectRow(_ action: @escaping (_ data: D, _ indexPath: IndexPath) -> Void) -> Self`](https://github.com/momotech/MLN/wiki/list_didSelectRow(_:)_argokit)

 设置指定行已经选中后的闭包

 [`func didDeselectRow(_ action: @escaping (_ data: D, _ indexPath: IndexPath) -> Void) -> Self`](https://github.com/momotech/MLN/wiki/list_didDeselectRow(_:)_argokit)

 设置指定行已经取消选中的闭包

 [`func editingStyle(_ action: @escaping (_ data: D, _ indexPath: IndexPath) -> UITableViewCell.EditingStyle) -> Self`](https://github.com/momotech/MLN/wiki/list_editingStyle(_:)_argokit)

 设置指定行编辑样式的闭包

 [`func titleForDeleteConfirmationButton(_ action: @escaping (_ data: D, _ indexPath: IndexPath) -> String?) -> Self`](https://github.com/momotech/MLN/wiki/list_titleForDeleteConfirmationButton(_:)_argokit)

 设置指定行删除按钮的标题的闭包

 [`func editActions(_ action: @escaping (_ data: D, _ indexPath: IndexPath) -> [ListRowAction]?) -> Self`](https://github.com/momotech/MLN/wiki/list_editActions(_:)_argokit)

 设置指定行的编辑按钮的闭包

 [`func leadingSwipeActions(_ action: @escaping (_ data: D, _ indexPath: IndexPath) -> ListSwipeActionsConfiguration?) -> Self`](https://github.com/momotech/MLN/wiki/list_leadingSwipeActions(_:)_argokit)

 设置指定行首部滑动按钮的闭包

 [`func trailingSwipeActions(_ action: @escaping (_ data: D, _ indexPath: IndexPath) -> ListSwipeActionsConfiguration?) -> Self`](https://github.com/momotech/MLN/wiki/list_trailingSwipeActions(_:)_argokit)

 设置指定行尾部滑动按钮的闭包

 [`func shouldIndentWhileEditingRow(_ action: @escaping (_ data: D, _ indexPath: IndexPath) -> Bool) -> Self`](https://github.com/momotech/MLN/wiki/list_shouldIndentWhileEditingRow(_:)_argokit)

 设置指定行是否允许在编辑状态背景缩进的闭包

 [`func willBeginEditingRow(_ action: @escaping (_ data: D, _ indexPath: IndexPath) -> Void) -> Self`](https://github.com/momotech/MLN/wiki/list_willBeginEditingRow(_:)_argokit)

 设置指定行即将开始编辑的闭包

 [`func didEndEditingRow(_ action: @escaping (_ data: D?, _ indexPath: IndexPath?) -> Void) -> Self`](https://github.com/momotech/MLN/wiki/list_didEndEditingRow(_:)_argokit)

 设置指定行已经结束编辑的闭包

 [`func targetIndexPathForMove(_ action: @escaping (_ sourceData: D, _ proposedDestinationData: D, _ sourceIndexPath: IndexPath, _ proposedDestinationIndexPath: IndexPath) -> IndexPath) -> Self`](https://github.com/momotech/MLN/wiki/list_targetIndexPathForMove(_:)_argokit)
 
 设置指定行即将移动到目标位置的闭包

 [`func indentationLevel(_ action: @escaping (_ data: D, _ indexPath: IndexPath) -> Int) -> Self`](https://github.com/momotech/MLN/wiki/list_indentationLevel(_:)_argokit)

 设置指定行的缩进等级的闭包

 [`func shouldShowMenu(_ action: @escaping (_ data: D, _ indexPath: IndexPath) -> Bool) -> Self`](https://github.com/momotech/MLN/wiki/list_shouldShowMenu(_:)_argokit)

 设置指定行是否可以显示菜单的闭包

 [`func canPerformAction(_ action: @escaping (_ action: Selector, _ data: D, _ indexPath: IndexPath, _ sender: Any?) -> Bool) -> Self`](https://github.com/momotech/MLN/wiki/list_canPerformAction(_:)_argokit)

 设置指定行是否可以执行某一操作的闭包

 [`func performAction(_ action: @escaping (_ action: Selector, _ data: D, _ indexPath: IndexPath, _ sender: Any?) -> Void) -> Self`](https://github.com/momotech/MLN/wiki/list_performAction(_:)_argokit)

 设置指定行执行某一操作的闭包

 [`func canFocusRow(_ action: @escaping (_ data: D, _ indexPath: IndexPath) -> Bool) -> Self`](https://github.com/momotech/MLN/wiki/list_canFocusRow(_:)_argokit)

 设置是否能够聚焦指定行的闭包

 [`func shouldUpdateFocus(_ action: @escaping (_ context: UITableViewFocusUpdateContext) -> Bool) -> Self`](https://github.com/momotech/MLN/wiki/list_shouldUpdateFocus(_:)_argokit)

 设置是否能够更新聚集的闭包

 [`func didUpdateFocus(_ action: @escaping (_ context: UITableViewFocusUpdateContext, _ coordinator: UIFocusAnimationCoordinator) -> Void) -> Self`](https://github.com/momotech/MLN/wiki/list_didUpdateFocus(_:)_argokit)

 设置已经更新聚焦的闭包

 [`func indexPathForPreferredFocusedView(_ action: @escaping () -> IndexPath?) -> Self`](https://github.com/momotech/MLN/wiki/list_indexPathForPreferredFocusedView(_:)_argokit)

 设置聚焦位置的闭包
 
 [`func shouldSpringLoadRow(_ action: @escaping (_ data: D, _ indexPath: IndexPath, _ context: UISpringLoadedInteractionContext) -> Bool) -> Self`](https://github.com/momotech/MLN/wiki/list_shouldSpringLoadRow(_:)_argokit)

 设置是否可以弹性加载指定行的闭包

 [`func shouldBeginMultipleSelectionInteraction(_ action: @escaping (_ data: D, _ indexPath: IndexPath) -> Bool) -> Self`](https://github.com/momotech/MLN/wiki/list_shouldBeginMultipleSelectionInteraction(_:)_argokit)

 设置是否可以开始多选交互的闭包

 [`func didBeginMultipleSelectionInteraction(_ action: @escaping (_ data: D, _ indexPath: IndexPath) -> Void) -> Self`](https://github.com/momotech/MLN/wiki/list_didBeginMultipleSelectionInteraction(_:)_argokit)

 设置已经多选交互的闭包

 [`func didEndMultipleSelectionInteraction(_ action: @escaping () -> Void) -> Self`](https://github.com/momotech/MLN/wiki/list_didEndMultipleSelectionInteraction(_:)_argokit)

 设置已经结束多选交互的闭包

 [`func contextMenuConfiguration(_ action: @escaping (_ data: D, _ indexPath: IndexPath, _ point: CGPoint) -> UIContextMenuConfiguration?) -> Self`](https://github.com/momotech/MLN/wiki/list_contextMenuConfiguration(_:)_argokit)

 设置指定行上下文菜单的配置的闭包

 [`func previewForHighlightingContextMenu(_ action: @escaping (_ configuration: UIContextMenuConfiguration) -> UITargetedPreview?) -> Self`](https://github.com/momotech/MLN/wiki/list_previewForHighlightingContextMenu(_:)_argokit)

 设置高亮上下文菜单的预览的闭包

 [`func previewForDismissingContextMenu(_ action: @escaping (_ configuration: UIContextMenuConfiguration) -> UITargetedPreview?) -> Self`](https://github.com/momotech/MLN/wiki/list_previewForDismissingContextMenu(_:)_argokit)

 设置消失中的上下文菜单的预览的闭包

 [`func willPerformPreviewAction(_ action: @escaping (_ configuration: UIContextMenuConfiguration, _ animator: UIContextMenuInteractionCommitAnimating) -> Void) -> Self`](https://github.com/momotech/MLN/wiki/list_willPerformPreviewAction(_:)_argokit)

 设置将要执行预览操作的闭包

 [`func willDisplayContextMenu(_ action: @escaping (_ configuration: UIContextMenuConfiguration, _ animator: UIContextMenuInteractionAnimating?) -> Void) -> Self`](https://github.com/momotech/MLN/wiki/list_willDisplayContextMenu(_:)_argokit)

 设置即将展示上下文菜单的闭包

 [`func willEndContextMenuInteraction(_ action: @escaping (_ configuration: UIContextMenuConfiguration, _ animator: UIContextMenuInteractionAnimating?) -> Void) -> Self`](https://github.com/momotech/MLN/wiki/list_willEndContextMenuInteraction(_:)_argokit)

 设置即将结束的上下文菜单的闭包
