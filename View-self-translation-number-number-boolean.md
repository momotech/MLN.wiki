# 简介
位移视图

设置视图的横向和纵向的偏移量
- @param x number x轴位移量，取值范围[0,∞)
- @param y number y轴位移量，取值范围[0,∞)
- @param add boolean 是否基于当前状态，叠加位移；
若为true，则在当前位移值上增加位移; 
若为false，则直接将视图的位移值设置为给定x、y位移值

⚠️  参数c是iOS隐藏属性，默认不要传
