# Xcode 执行环境

从实际项目或 workspace、scheme、build configuration 和 destination 开始。打开同一工程，确认选中的开发者目录、Xcode 与 Swift 版本、iOS SDK 和 Deployment Target。检查可用 iOS Simulator、已配对且获准的真机、目标架构、现有依赖和项目设置。可按需使用实际存在的 `xcodebuild`、`swift`、`xcrun simctl`、`xcrun devicectl` 和 SwiftPM。

| 场景 | 核验和调用 |
| --- | --- |
| Xcode Coding Intelligence | 核对 Xcode 版本及支持的 Agent，读取工程和实际可用能力。可用时在对话中查看 `/` 列表，并使用其中提供的 Expertise、Skill 和 `/plan`。 |
| 外部 Codex / Claude Code | 先核对 Apple 的官方 MCP 接法、目标 Mac 上的 Xcode 设置、已打开的工程和用户授权。以实际工具清单及一次只读工程查询证明 Xcode 访问。 |
| CLI / MCP 不可用 | 从可用的同一 Xcode 工具链执行。记录命令、目标和出处。缺少 macOS 或 Xcode 时完成可运行的只读研究，标记 iOS 编译与设备验证阻塞。 |
| 平台配置 | 核对 Signing、Capabilities、entitlements 和 Deployment Target 的实际配置。改变信任边界或发布身份时取得工作范围内的确认。 |

在 `ENVIRONMENT_REPORT.md` 中记录时间、工程、版本、目标、可用模拟器／设备、可调用的 Agent 工具和 Skill、缺失能力与验证日志。权限提示、设备连接、构建成功和运行成功分别记录。

[Coding intelligence](https://developer.apple.com/documentation/xcode/coding-intelligence) · [设置](https://developer.apple.com/documentation/xcode/setting-up-coding-intelligence) · [Agent 扩展](https://developer.apple.com/documentation/xcode/extending-and-customizing-agents) · [Xcode 编码与 Plan Mode](https://developer.apple.com/documentation/xcode/writing-code-with-intelligence-in-xcode) · [外部 Agent 接入](https://developer.apple.com/documentation/xcode/giving-external-agents-access-to-xcode)
