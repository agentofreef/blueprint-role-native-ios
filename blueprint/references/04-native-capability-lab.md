# Native Capability Lab

在开始实现前搜索 Lab，用能力、框架、设备、iOS、SDK、签名和配置判断已有结论是否适用。将验证过的代码、发现的限制和失败复现保存在项目中。依赖不同系统版本、权限或硬件时重新验证适用的路径。

在 `NativeCapabilityLab/Capabilities/<name>/` 维护最小且独立的 Xcode 验证工程或目标，在 `NativeCapabilityLab/Reports/` 保存可复用记录。选择 App Intents、后台执行、WidgetKit、ActivityKit、Keychain、定位、媒体、文件或并发中的当前风险。验证代码隔离于主生产工程，使用可重建的测试数据及获准的 entitlements。

能力矩阵以功能为行，记录框架、API、最低 iOS、权限、entitlement、限制、所需证据、当前验证状态及关联报告。试验记录按下列状态执行。

| 状态 | 证据 |
| --- | --- |
| PASS | 已在注明的环境按真实用例验证。 |
| PARTIAL | 已通过部分环境或部分条件，列出仍缺的证据。 |
| BLOCKED | 环境、签名、权限或设备等依赖缺失。 |
| FAIL | 实测结果违反验收要求，附复现与限制。 |
| NOT TESTED | 尚无实际验证。 |

按风险覆盖前后台切换、挂起与终止、网络断开或恢复、权限被拒绝或撤销、重启、低电量、系统资源压力与硬件差异。后台任务由系统调度；记录实测系统条件、触发日志和观察窗口。需要真机的行为以对应设备证据通过 CP3 和 CP5 的适用门槛。关键能力不达目标时评估官方可行替代并回写计划。

[单能力记录模板](native-capability-record-template.md)
