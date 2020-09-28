### SoloPi v0.11.1 Release Note

#### New Features
-   新增保存QR码、条形码到相册功能，广泛支持各种依赖扫码流程的场景（商品条码、应用功能开启、跳转页面等）。
-   支持读取外部 ADB 秘钥功能（需提前将 `adbkey` 与 `adbkey.pub` 两个文件保存到 `/sdcard/solopi/adb` 目录下），适用于各类具有较高安全要求、对adb连接存在限制的设备。
-   新增查看历史执行用例结果功能。
-   支持通过 scheme 控制 SoloPi 配置信息，新增修改设备 adb 调试地址，适用于云测平台、IOT等无法开启设备本地5555无线调试端口的场景（配合 adb 代理工具使用）。
-   用例编辑页面支持展示控件截图。
-   支持删除“IF操作”和“WHILE操作”逻辑操作，“点击操作”和“发现则点击操作”支持相互转化。
-   新增暗黑模式（Android Q）。

#### Improvements
-   升级 SoloPi targetApi 到 Android Q。
-   修复部分场景下辅助功能无法获取到当前页面结构的问题，有效提升在H5场景下的回放成功率。
-   修复 `TouchEventTracker `读取操作事件不完整问题。
-   支持在控件信息中配置参数字段，提供动态指定查找条件功能。
-   优化大屏幕智能设备显示效果。
-   升级到Android X。
-   优化ADB通信方式，提升ADB响应读取速度。

#### 本期新功能示例
- QR码生成

![生成QR码](https://gw.alipayobjects.com/mdn/rms_e29b5f/afts/img/A*JT5DQ7zYO7kAAAAAAAAAAAAAARQnAQ)

- 条形码生成

![生成条形吗](https://gw.alipayobjects.com/mdn/rms_e29b5f/afts/img/A*EZ8YQKpT4_gAAAAAAAAAAAAAARQnAQ)

- 历史执行结果查看

![查看历史结果](https://gw.alipayobjects.com/mdn/rms_e29b5f/afts/img/A*qJ84RrbkjH8AAAAAAAAAAAAAARQnAQ)

- 控件截图信息展示

![查看控件与步骤截图信息](https://gw.alipayobjects.com/mdn/rms_e29b5f/afts/img/A*Y0qhRq2Gz1sAAAAAAAAAAAAAARQnAQ)

- 操作转换

![操作转换](https://gw.alipayobjects.com/mdn/rms_e29b5f/afts/img/A*u6h1Q47NPrEAAAAAAAAAAAAAARQnAQ)

- 暗黑模式

![深色模式](https://gw.alipayobjects.com/mdn/rms_e29b5f/afts/img/A*NO7aSYItP6UAAAAAAAAAAAAAARQnAQ)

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

![img](https://gw.alipayobjects.com/mdn/rms_e29b5f/afts/img/A*0da5TJjd4_0AAAAAAAAAAAAAARQnAQ)