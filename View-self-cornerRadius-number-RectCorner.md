# 简介
设置圆角半径，根据不同的位置

- @param radius number 圆角半径
- @param corner RectCorner TOP_LEFT:左上 TOP_RIGHT:右上 BOTTOM_LEFT:左下 BOTTOM_RIGHT:右下 , @see RectCorner

⚠️  不能与阴影连用
当设置的半径值超过视图自身宽|高一半时，会自动将半径处理为视图自身宽|高一半
