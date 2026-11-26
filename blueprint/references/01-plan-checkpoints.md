# 阶段与 Plan 检查点

MAIN 在 `DEVELOPMENT_PLAN.md` 维护范围、工程事实、依赖、决定、风险、检查点和证据链接。任务按独立验收划分，记录需求、责任、模块、依赖、预期结果、验证和状态。每次接手或换 Session 先重读计划。已有等价文件优先纳入索引。

| 阶段 | 交付和通过条件 |
| --- | --- |
| CP0 环境 | `ENVIRONMENT_REPORT.md` 记录实际能访问的 Xcode、SDK、工程和设备。缺失时将对应验证标记为阻塞。 |
| CP1 需求与能力 | `REQUIREMENTS.md` 和 `NATIVE_CAPABILITY_MATRIX.md` 明确用户旅程、验收、框架、版本、权限、限制和验证方法。 |
| CP2 技术方案 | `ARCHITECTURE.md` 与 `TECHNICAL_DECISIONS.md` 记录边界和取舍。重大选型用 `docs/adr/`，记录上下文、选项、选择、证据、后果。 |
| CP3 能力原型 | `CAPABILITY_TEST_REPORT.md` 链接原型、复现及已证实的系统行为。未证实的关键风险需要补测或更换方案。 |
| CP4 工程实现 | 核对模块、功能、配置和实际构建／测试；按需更新 `PROJECT_STRUCTURE.md`。实施按已批准的范围和依赖推进。 |
| CP5 系统行为 | `SYSTEM_BEHAVIOR_REPORT.md` 分别报告模拟器、真机、前后台与生命周期的适用证据。 |
| CP6 质量 | `PERFORMANCE_REPORT.md`、`SECURITY_AUDIT.md`、`CODE_AUDIT.md` 列出问题、严重度、根因、修复和复测。 |
| CP7 交付 | `FINAL_REPORT.md` 汇总功能、工程、测试、原生能力、限制和交付结果，按项目约定记录验收。 |

对于每项检查点记录范围、通过标准、状态、复现证据、剩余风险、依赖和下一步。状态可用 `NOT_STARTED`、`IN_PROGRESS`、`BLOCKED`、`READY_FOR_REVIEW`、`APPROVED`、`COMPLETED`。需要审批时，以实际回复为准。改变范围、重大架构、安全权限或签名策略时先确认；日常实现与验证在授权范围内推进。失败便停下依赖工作，修复后重跑。可记录并继续与安全、系统行为和数据正确性无关的非关键格式问题。

## 协作

MAIN 负责范围、计划、架构决策、派工、协调和验收。可在获得授权且宿主支持时使用多 Agent。Apple 平台研究者只读调研并维护能力矩阵；Swift Architect 负责模块、并发和 ADR；iOS Developer 实现；QA Engineer 独立复测并记录测试环境；审计者检查安全、性能和证据。并行工作使用明确的文件所有权，向下游传递可验证的接口和已验收事实。
