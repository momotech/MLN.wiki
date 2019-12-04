title: RTCEngine:audioVolumeReportInterval(number interval, number smooth)
comments: false
---

# 简介
设置声音音量回调间隔（单位: ms）, 建议值 >=100ms, 如果<100ms很有可能不会回调, 如果禁止回调设为0即可

- @param interval number 回调时间间隔 
- @param smooth number 精度（仅Android有效）
