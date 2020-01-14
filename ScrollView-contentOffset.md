title: ScrollView:contentOffset()
comments: false
---

# 简介
获取内容偏移量坐标

<# Discussion #>
- @return 内容偏移量坐标，这里把scrollView内容的左上角坐标看做原点origin(0, 0)，pt即为相对origin的偏移量坐标
- @note  contentOffset，即内容偏移量，我们把scrollView内容的左上角坐标看做原点origin(0, 0),内容偏移量即为当前实现内容的左上角坐标pt与origin之间的差值contentOffset(pt.x - origin.x, pt.y - origin.y)
