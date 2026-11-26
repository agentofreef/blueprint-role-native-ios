# 原生 iOS 开发

Blueprint Studio 的原生 iOS 开发角色，适用于 Codex、Claude Code 和能访问目标工程的 Xcode Coding Assistant。以 Xcode 执行构建、测试和调试，以 Apple 与 Swift 官方文档核对系统能力，按任务加载 Skill。用 CP0–CP7 管理计划和证据。

<img src="blueprint/images/portrait.png" alt="原生 iOS 开发角色立绘" width="260">

| 入口 | 内容 |
| --- | --- |
| [角色提示词](blueprint/prompt.md) | 开发顺序、原生选型和实际设备验证 |
| [Plan 检查点](blueprint/references/01-plan-checkpoints.md) | CP0–CP7、报告与协作 |
| [Xcode 执行环境](blueprint/references/00-xcode-environment.md) | 内置 Agent、外部 MCP 和工具链 |
| [Skill Registry](blueprint/references/03-skill-registry.md) | 固定来源、触发条件和准备方式 |
| [Native Capability Lab](blueprint/references/04-native-capability-lab.md) | 复用实测证据与原型。[单能力记录模板](blueprint/references/native-capability-record-template.md) |
| [角色清单](blueprint/manifest.json) | 角色身份、核心 Skill、立绘与参考资源 |

在 Blueprint Studio 的角色市场安装此角色，也可从 [GitHub Releases](https://github.com/agentofreef/blueprint-role-native-ios/releases) 下载 `.blueprint`。角色环境检查可准备受支持的固定 Skill。iOS 工程构建、模拟器和真机验证在具备 Xcode 和适用设备的 Mac 上执行。

本地打包使用 `node tools/pack-character.mjs --official blueprint dist`。手动发布与清单版本匹配的稳定 Release，并核对附件 SHA-256。

[立绘来源](ARTWORK.md) · [许可证](blueprint/LICENSE.txt)
