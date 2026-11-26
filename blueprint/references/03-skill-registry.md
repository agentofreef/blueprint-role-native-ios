# Skill Registry 与激活规则

项目可将下表和版本记录维护在 `.agent/skills/registry.md`，将激活与更新规则维护在 `.agent/skills/usage-policy.md`，或沿用现有规范。版本和许可证记录以实际使用的 Skill 为准，本角色预选的 GitHub 提交、路径和清单哈希见 [角色依赖清单](../setup/requirements.json)。

| 能力 | 触发和使用 | 上游 |
| --- | --- | --- |
| Superpowers | 需求讨论读 `brainstorming`，任务拆分读 `writing-plans`，实现时需要 TDD 读 `test-driven-development`。按需选代码审查和完成前验证。授权后才启用多 Agent 方法。 | [obra/superpowers](https://github.com/obra/superpowers) |
| SwiftUI Pro | SwiftUI 视图、状态、导航、布局、无障碍、动效和重渲染。核对所选 SDK 的系统 API。 | [SwiftUI Agent Skill](https://github.com/twostraws/swiftui-agent-skill) |
| Swift Concurrency Pro | Actor isolation、Sendable、MainActor、任务生命周期和取消，时机合适时核对 Swift 6 严格并发。 | [Swift Concurrency Agent Skill](https://github.com/twostraws/swift-concurrency-agent-skill) |
| SwiftData Pro | 模型、查询、关系、迁移、数据并发与 iCloud。同 Core Data 比较适用边界。 | [SwiftData Agent Skill](https://github.com/twostraws/swiftdata-agent-skill) |
| Swift Testing Pro | 单元、参数化、隔离、异步与并发测试。工程中也保留适用的 XCTest 和 XCUITest。 | [Swift Testing Agent Skill](https://github.com/twostraws/swift-testing-agent-skill) |
| Swift Security Expert | 登录、凭据、Keychain、LocalAuthentication、Secure Enclave、CryptoKit、网络信任和敏感数据。涉及这些能力时执行安全专项审查。 | [Swift Security Skill](https://github.com/ivan-magda/swift-security-skill) |
| iOS Code Audit | 主要功能完成、重要重构、版本前或出现内存与并发问题时，提交独立审计报告。 | [iOS Code Audit](https://github.com/jazzychad/ios-code-audit) |

开始任务先读对应项目规则和 Xcode 自带能力，再打开与该任务匹配的 Skill。Skill 安装、宿主发现、本轮加载分别核对。发现候选 Skill 时核对最近维护、许可证、入口、参考文件、宿主兼容和与已有规则的冲突。社区 Skill 优先筛选活跃、使用较广的项目，可把 500 星作为参考，具体取舍由范围匹配及可查证内容决定。对索引未覆盖的 App Intents、BackgroundTasks、WidgetKit、ActivityKit、Core Data、无障碍、性能、发布或模拟器场景，优先使用 Apple 官方资料。[Swift Agent Skills 索引](https://github.com/twostraws/Swift-Agent-Skills)

Blueprint Studio 可以通过角色环境检查和一键安装准备所列固定版本的 Skill。随后在实际运行的 Codex、Claude Code 或 Xcode Agent 会话中核对发现和加载。使用独立宿主时按其文档从已核对的上游提交安装到授权范围。每条注册记录保留 Skill 名、触发任务、提交、许可证、宿主、最近验证、可用状态和升级决定。在同一个交付阶段沿用固定版本。
