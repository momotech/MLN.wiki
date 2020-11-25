# 简介
设置子视图是否在view的边界内绘制

- @param isClip boolean 是否开启边界内绘制

⚠️  clipToChildren只能对parent使用，parent会遍历子View，让所有子View都统一clip。
注：parent自己不生效，需要调用parent的parent才行。
