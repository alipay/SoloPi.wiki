**ChangeLog**

#### 版本号：v0.10.2

##### New Features
- 支持复杂语法自定义断言功能。
- 一机多控增加监控从机状态，主机会自动断开无法连接的从机。
- 增加应用内存 VMSize 、 RSS 与线程数量监控功能。
- 新增插件列表页，便于进行插件控制。
- 支持自动重启辅助功能。

##### Improvements
- 推出新版用例编辑功能，支持在特定位置插入控件操作与录制步骤。
- 响应耗时计算工具支持一键杀掉当前进程，优化使用体验，支持展示本次使用过程中录制的所有耗时数据。
- 网络流量监控工具支持按进程维度进行监控，兼容Android 10系统。
- 优化控件查找逻辑，支持通过父节点、兄弟节点查找控件。
- 修复游戏帧率计算在部分设备上出现数据获取不到的问题。
- 优化ADB通信方式，提升ADB响应读取速度。

##### 本期新功能示例

新版响应耗时计算工具

![img](https://gw.alipayobjects.com/mdn/rms_e29b5f/afts/img/A*YFvzQrRbTSgAAAAAAAAAAABkARQnAQ)

新版用例编辑功能（示例：Bilibili）

![img](https://gw.alipayobjects.com/mdn/rms_e29b5f/afts/img/A*wY0CQ4WkKK8AAAAAAAAAAABkARQnAQ)

自定义断言功能

![img](https://gw.alipayobjects.com/mdn/rms_e29b5f/afts/img/A*z9zpRLFUDLUAAAAAAAAAAABkARQnAQ)

网络流量与应用状态监控

![img](https://gw.alipayobjects.com/mdn/rms_e29b5f/afts/img/A*FpibTaZwi-AAAAAAAAAAAABkARQnAQ)

应用插件列表页

![img](https://gw.alipayobjects.com/mdn/rms_e29b5f/afts/img/A*rx3ER6XrzPIAAAAAAAAAAABkARQnAQ)


##### 下载地址

https://github.com/alipay/SoloPi/releases/latest

##### 使用指南

- 录制回放： https://github.com/alipay/SoloPi/wiki/RecordCase
- 一机多控： https://github.com/alipay/SoloPi/wiki/OneToMany
- 性能工具： https://github.com/alipay/SoloPi/wiki/Performance
- 响应耗时： [https://github.com/alipay/SoloPi/wiki/Performance#](https://github.com/alipay/SoloPi/wiki/Performance#响应耗时计算工具)响应耗时计算工具
- 用例导出、导入、删除： [https://github.com/alipay/SoloPi/wiki/RecordCase#](https://github.com/alipay/SoloPi/wiki/RecordCase#用例列表)用例列表
- 用例编辑： https://github.com/alipay/SoloPi/wiki/CaseEdit
- 录制回放与一机多控功能介绍： https://github.com/alipay/SoloPi/wiki/Actions
- 常见问题： https://github.com/alipay/SoloPi/wiki/FAQ

##### 问题反馈

欢迎大家在日常的回归测试、兼容性测试以及性能测试过程中试用SoloPi工具，过程中如有任何问题和意见，可以在github上通过Issue进行反馈，也可加入SoloPi开源交流群参与讨论。

![img](https://camo.githubusercontent.com/114886b57404564f9d9bf523fbfda81cfd96e8ef/68747470733a2f2f67772e616c697061796f626a656374732e636f6d2f6d646e2f726d735f6532396235662f616674732f696d672f412a4b36777a525a66784476384141414141414141414141426b4152516e4151)