# 项目工作指南

## 核心约束

- 明确任务目标与完成标准，遵守用户指定的讨论、评审或实施范围。
- 修改前查阅相关文档、代码和测试。关键歧义先澄清，常规实现细节自行判断。
- 遵守核心工程原则和架构边界，使改动范围与任务目标一致。
- 保留用户已有工作，检查受影响的调用方及兼容行为。
- 使用项目现有入口验证改动，如实报告结果、未验证项和剩余问题。
- 同步更新受改动影响的文档，通过链接引用规则的权威来源。
- 随项目推进及时维护约束。需求、架构、工作流程发生变化，或发现重复问题时，更新对应规则和导航，使约束与项目实际保持一致。

## 文档导航

导航只保留项目已启用的文档，按任务读取相关内容。

| 内容 | 入口 |
|---|---|
| 模块职责与依赖边界 | `ARCHITECTURE.md` |
| 核心工程原则 | `docs/design-docs/core-beliefs.md` |
| 设计决策 | `docs/design-docs/index.md` |
| 功能要求与验收标准 | `docs/product-specs/index.md` |
| 产品方向与取舍 | `docs/PRODUCT_SENSE.md` |
| 交互与视觉规范 | `docs/DESIGN.md` |
| 前端工程约定 | `docs/FRONTEND.md` |
| 可靠性要求 | `docs/RELIABILITY.md` |
| 安全要求 | `docs/SECURITY.md` |
| 计划流程与任务进度 | `docs/PLANS.md`、`docs/exec-plans/active/` |
| 质量评估与验证入口 | `docs/QUALITY_SCORE.md` |
| 技术债务 | `docs/exec-plans/tech-debt-tracker.md` |
| 生成资料 | `docs/generated/README.md` |
| 外部参考 | `docs/references/README.md` |

发现资料缺失或与实现冲突时，说明差异并核实预期行为。
