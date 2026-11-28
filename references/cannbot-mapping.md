# 与 CANNBot 的职责映射

CANNBot 是执行载体，本套 Skill 是项目级判据层。两者不重复实现同一件事。

## 分工

| 能力 | CANNBot | 本套 Skill |
|---|---|---|
| 任务编排 | 工作流按阶段推进，维护 Step 状态和产物目录 | 规定每个阶段的门禁判据、失败动作和升级边界 |
| 通用领域知识 | `ops-spec-gen`、`ascendc-api-best-practices`、`ascendc-precision-debug`、`ascendc-sync-audit`、`ops-profiling`、`ops-simulator`、`ascendc-code-review`、`ops-registry-invoke-workflow` 等 | 只补充项目自己的验收口径、证据清单和历史坑 |
| 产物组织 | `.cannbot/<任务名>/workflow<序号>/` | 要求额外记录基线卡、优化记录和交付 hash；路径可沿用工程现有布局 |
| 执行与测量 | 编译、测试、profiling、仿真、代码检视 | 判断证据是否足够，是否允许接受或交付 |

## 按阶段映射

| 阶段 / 门禁 | 优先使用的 CANNBot Skill | 本套件补充的判据 |
|---|---|---|
| 准备与需求 | 环境检查类 Skill，例如 `cannbot-dsl-env-check`（名称以安装版本为准） | 支持矩阵、验收标准、生产版本备份 |
| 规格与设计 | `ops-spec-gen`、`ops-design-paradigms`、`ascendc-tiling-design`、`ascendc-whitebox-design` | 规格冻结清单、设计评审项、Golden 先失败要求 |
| Unit 实现 | `ascendc-api-best-practices`、`ascendc-st-design`、`ascendc-ut-develop` | 编译、测试矩阵、白盒、接口不破坏的通过条件 |
| 集成复验 | `ascendc-sync-audit`、`ascendc-code-review` | 无挂起 / 死锁、检视问题关闭的判据 |
| 全量精度 | `ascendc-precision-debug`、`ascendc-crash-debug`、`ascendc-runtime-debug`、`ops-precision-standard` | `bad=0` 的定义、覆盖矩阵、故障分诊、失败样本保留 |
| 性能调优 | `ops-profiling`、`ops-simulator`、`ops-theoretical-performance-estimation`、`ascendc-perf-optimize` | 基线口径、噪声 / MDE、配对 A/B、逐单元归因、理论下限 |
| 交付 | `ascendc-code-review`、`ops-registry-invoke-workflow` | 交付清单、hash、复现命令、验收版 / 实验版区分 |

## 使用规则

1. 先检查当前工程已安装哪些 CANNBot Skill，名称和参数以实际版本为准，不要照搬文档里的假设。
2. CANNBot 已经产生的原始数据、日志和报告可以直接作为证据，不要为了“统一格式”重复跑高成本 profiling。
3. CANNBot 的通用流程不能替代项目验收标准；如果两者冲突，以开发者确认的项目标准为准，并记录冲突点。
4. 如果某个能力 CANNBot 没有，Agent 可以用工程自带脚本补齐，但必须遵守本套件的证据和门禁要求。
