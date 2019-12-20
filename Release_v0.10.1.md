**版本号：v0.10.1**

#### English Version (Alpha)

- 完成初版英文化翻译，支持跟随系统切换与手动切换两种模式切换显示语言。

##### New Features

- 增加 **手势操作** 功能，可基于控件或全屏进行手势录制，适用于手势解锁、拖拽等场景，支持 Android 5.0 及以上版本。（Thanks Scrcpy）
- 添加Scheme启动模式，支持通过 **扫码 / 命令** 启动录制回放、一机多控与性能测试，有助于接入持续集成。
- 加入 **一键启动** 模式，支持跳过确认浮窗快速回放用例。
- 支持设置 **步骤间等待时间** ，可以根据业务场景调整用例执行速度。

##### Improvemets

- 兼容 **Android Q** 设备（权限弹窗处理 + 全局操作触发）。
- FPS 检测工具兼容 **高刷新率** 屏幕（90Hz、120Hz等屏幕）。
- 针对 Miui 系统提示开启允许后台弹出应用权限。
- 支持 **虚拟机使用** 。注意： 部分虚拟机竖屏后存在屏幕坐标映射偏差的问题，如果发现录制时屏幕显示位置和点击位置有差异，可以尝试修改 SoloPi 设置中 屏幕默认方向 与 切换横纵轴 两个配置，直到可以正常使用。（常用配置： 屏幕旋转270度+切换横纵轴 / 屏幕旋转270度+不切换横纵轴）
- 提升录制回放使用体验。

#### 本期新功能示例

- 手势操作

![img](https://gw.alipayobjects.com/mdn/rms_e29b5f/afts/img/A*PykeTrfr1jgAAAAAAAAAAABkARQnAQ)

- Scheme启动

![img](https://gw.alipayobjects.com/mdn/rms_e29b5f/afts/img/A*l4XFRblfZ1IAAAAAAAAAAABkARQnAQ)

- 一键启动用例

![img](https://gw.alipayobjects.com/mdn/rms_e29b5f/afts/img/A*DfMPQbgK1VgAAAAAAAAAAABkARQnAQ)

- 虚拟机录制用例

![img](https://gw.alipayobjects.com/mdn/rms_e29b5f/afts/img/A*rTR9TYXlTYcAAAAAAAAAAABkARQnAQ)



- 多语言切换

![img](https://gw.alipayobjects.com/mdn/rms_e29b5f/afts/img/A*JyjcQYJvX68AAAAAAAAAAABkARQnAQ)




#### 下载地址

https://github.com/alipay/SoloPi/releases/latest

#### 使用指南

- 录制回放： https://github.com/alipay/SoloPi/wiki/RecordCase
- 一机多控： https://github.com/alipay/SoloPi/wiki/OneToMany
- 性能工具： https://github.com/alipay/SoloPi/wiki/Performance
- 响应耗时： https://github.com/alipay/SoloPi/wiki/Performance#响应耗时计算工具
- 用例导出、导入、删除： https://github.com/alipay/SoloPi/wiki/RecordCase#用例列表
- 用例编辑： https://github.com/alipay/SoloPi/wiki/CaseEdit
- 录制回放与一机多控功能介绍： https://github.com/alipay/SoloPi/wiki/Actions
- 常见问题： https://github.com/alipay/SoloPi/wiki/FAQ

#### 问题反馈

欢迎大家在日常的回归测试、兼容性测试以及性能测试过程中试用SoloPi工具，过程中如有任何问题和意见，可以在github上通过Issue进行反馈，也可加入SoloPi开源交流群参与讨论。

![img](https://gw.alipayobjects.com/mdn/rms_e29b5f/afts/img/A*K6wzRZfxDv8AAAAAAAAAAABkARQnAQ)