# ascend-op-delivery-gates

> 昇腾（Ascend）算子开发的项目级门禁、证据与回退 Skill。

CANNBot 负责流程编排、通用 Skill 和工具链执行；本 Skill 负责回答四个问题：

- 什么算正确？
- 什么算真的变快？
- 什么版本可以交付？
- 失败后怎么退、什么时候必须交给开发者？

它不是 CANNBot 的替代品，而是叠加在 CANNBot 之上的项目级验收层。

## 1. 适用场景

| 场景 | 典型任务 |
|---|---|
| 从零新建 | 从需求或参考公式开始开发 AscendC 算子 |
| 参考实现迁移/重写 | 把 Triton、GPU、旧算子或上游实现迁移到 AscendC |
| 现有算子性能优化 | 已有可运行算子，目标是把单点性能做上去 |
| 性能重构 | 不改算法、布局、流水线或并行方式就无法达标 |
| 支持范围扩展 | 为现有算子新增 shape、dtype、layout、attribute 或 SoC 支持 |
| 精度/稳定性修复 | 精度失败、偶发不一致、NaN/Inf、挂起、死锁、崩溃 |
| 集成/交付/维护 | 注册、发布、交付、版本维护 |

## 2. 核心原则

1. **开发者做判断，Agent 做执行。** 目标、验收标准、精度语义、架构级重写和部署决定由开发者确认。
2. **先门禁，后优化。** 环境不可用不开始；规格未冻结不实现；Unit 测试不过不集成；精度不过不建性能基线。
3. **可验证性优先。** 规格能执行、Golden 能独立判定、`bad=0` 能复现、性能能归因、失败能回退。
4. **生产版本不动。** 所有候选在备份目录或独立 build 目录中迭代；未经确认不修改生产版本。
5. **一轮只改一个变量。** 每轮优化必须有假设、有正确性门禁、有配对性能数据、有明确接受或回退。
6. **没有记录等于没做。** 改动、原因、profiling 前后、目标判定、新瓶颈必须同时存在。

## 3. 目录结构

```text
ascend-op-delivery-gates/
├── SKILL.md                          # Skill 入口：原则、六段流程、场景路由
├── README.md                         # 本文件：使用说明与详细导航
├── assets/
│   ├── spec-template.md              # 规格模板
│   ├── design-template.md            # 设计模板
│   ├── design-review-checklist.md    # 设计评审清单
│   ├── test-matrix.md                # 测试矩阵
│   ├── optimization-record-template.md # 单轮优化记录
│   ├── gate-report-template.md       # Gate 记录模板
│   ├── delivery-checklist.md         # 交付清单
│   └── shape-dtype/
│       ├── adaptation_plan.md        # S5 适配计划模板
│       ├── validation_report.md      # S5 验证报告模板
│       └── ub_budget_spec.example.json # UB 预算示例
├── references/
│   ├── six-stage-gates.md            # 六段流程门禁和从零生成八步
│   ├── scenario-playbooks.md         # S1–S7 场景 playbook
│   ├── optimization-gates.md         # 单轮优化门禁
│   ├── test-design.md                # 测试设计方法
│   ├── cannbot-mapping.md            # 与 CANNBot 的职责映射
│   ├── shape-dtype-adaptation.md     # S5：shape/dtype 适配入口
│   └── shape-dtype/                  # S5 详细 reference
│       ├── 00-workflow.md
│       ├── 01-constraint-scan.md
│       ├── 02-resource-model.md
│       ├── 03-host-tiling.md
│       ├── 04-cube-tile-adaptation.md
│       ├── 05-vector-ub-and-k-blocking.md
│       ├── 06-dtype-and-precision.md
│       ├── 07-validation-matrix.md
│       ├── 08-antipatterns.md
│       └── case-studies/gdn-k256v512.md
└── scripts/
    ├── scan_shape_constraints.py     # S5 约束扫描
    └── ub_budget_calculator.py       # S5 UB 预算计算
```

## 4. 六段主流程

```text
准备与需求
  → 规格与设计
  → Unit 实现（TDD）
  → 集成复验与检视
  → 全量精度与性能调优
  → 交付
```

每个阶段都必须留下可复核的 Gate 记录：

```text
gate: <阶段/门禁名>
status: PASS | FAIL | BLOCKED
criteria: <本次采用的判据>
evidence: <日志、报告、数据、代码 hash 的路径>
action: <继续 / 修正 / 回退 / 升级>
owner: <Agent / 开发者>
```

| 阶段 | 门禁 | 通过的最低条件 |
|---|---|---|
| 准备与需求 | 环境 + 验收标准 | 设备、CANN、编译器、测试入口可用；开发者确认支持矩阵和验收口径 |
| 规格与设计 | 规格冻结 + 设计评审 + Golden 可复现 | `spec.md` 完整；设计按模板完成并通过评审；Golden 独立可运行；黑盒用例先能失败 |
| Unit 实现（TDD） | 编译 + Unit TDD | 编译通过；测试矩阵建好；每个 Unit 先失败后通过；白盒检查通过 |
| 集成复验与检视 | 集成 + 检视 | 整算子设备回归通过；无挂起 / 死锁；检视问题关闭 |
| 全量精度与性能调优 | 精度门禁 → 性能门禁 | 全部生产 shape、尾块、边界逐元素 `bad=0`；性能提升超过噪声且逐单元 profiling 能解释 |
| 交付 | 交付清单 | 全量回归、文档、源码 / 构建 hash、复现命令齐全；生产版本未被修改 |

完整判据和失败动作见 [six-stage-gates.md](references/six-stage-gates.md)。

## 5. 场景路由 S1–S7

先按 [scenario-playbooks.md](references/scenario-playbooks.md) 判定场景，再决定从六段流程的哪一段进入。

| 场景 | 触发条件 | 入口阶段 | 额外门禁 | 必产物 |
|---|---|---|---|---|
| S1 从零新建 | 没有现成实现，从需求或参考公式开始 | 第 1 段 | 从零生成八步门禁 | 支持矩阵、`spec.md`、设计、测试矩阵、Golden、基线卡 |
| S2 参考实现迁移/重写 | 已有上游实现、其他框架实现或旧算子，需要迁移或重写 | 第 1 段 | 上游语义冻结、差异矩阵、等价性验证 | 上游事实清单、差异矩阵、`spec.md`、设计、测试矩阵、Golden |
| S3 现有算子性能优化 | 已有可运行算子，目标是单点性能提升 | 第 5 段 | 基线补建 + 单轮单变量优化 | 基线卡、候选排序、逐轮优化记录、profiling 证据 |
| S4 性能重构 | 不改算法、布局、流水线或并行方式就无法达标 | 第 2 段 | 设计评审 + 开发者批准 + 分阶段回滚 | 重构设计、阶段计划、回滚点、重构前后基线 |
| S5 支持范围扩展 | 新增 shape、dtype、layout、attribute 或 SoC 支持 | 第 1/2 段 | spec 变更 + 兼容矩阵 + 旧行为回归 | 更新后的 spec、兼容矩阵、回归矩阵、精度报告 |
| S6 精度/稳定性修复 | 精度失败、偶发不一致、挂起、死锁、崩溃 | 第 4/5 段 | 失败冻结 + 最小复现 + 根因关闭 | 失败用例、最小复现、根因说明、全量 `bad=0` 报告 |
| S7 集成/交付/维护 | 已验收，进入注册、发布、交付或维护阶段 | 第 6 段 | 发布清单 + 接口/注册验证 + 回滚说明 | 交付清单、发布清单、复现命令、回滚说明 |

## 6. 三个最常用入口

### 6.1 S1 从零新建

按“从零生成八步”执行：

```text
01 需求与支持范围
02 规格与接口
03 Golden 与黑盒测试
04 计算流与 Tiling
05 骨架与 Host 接口
06 Unit TDD
07 集成与全量精度
08 建立性能基线
```

关键要求：

- 规格、Golden 和设计评审通过之前，不写 kernel 实现；
- 首版先做到正确、可复现，性能基线只在精度门禁通过后建立；
- 首版支持范围必须明确写出“不支持项”；
- 如果生成时就要求覆盖多个 shape / dtype / layout，可复用 S5 的支持矩阵、资源建模和验证矩阵模板，但新算子没有旧实现，不套用旧路径回归门禁。

### 6.2 S3 现有算子性能优化

单轮优化强制顺序：

```text
读状态 → 更新瓶颈 → 候选排序 → 最小实现 → 编译 smoke
→ 正确性门禁 → 配对性能 → 判定 → 记录 → 继续/停止
```

关键要求：

- 先确认当前最佳版本、生产版本、构建和测试入口；
- 没有可信基线时，先按 `ascend-perf-baseline` 补建基线；
- `bad != 0` 的版本没有资格谈性能；
- 一轮只改一个变量，提升必须超过噪声带，并且 profiling 能解释收益；
- 候选如果必须改算法、布局、流水线或核间并行方式，转入 S4；
- 候选如果需要新增 shape、dtype、layout 或 attribute，转入 S5。

完整判定见 [optimization-gates.md](references/optimization-gates.md)。

### 6.3 S5 支持范围扩展（内置 shape/dtype 适配）

适用于**既有 AscendC 算子接口不变、只扩展支持矩阵**的任务。

S0–S6 流程：

| 阶段 | 动作 | Gate |
|---|---|---|
| S0 适配合同 | 冻结旧 / 新支持矩阵、接口差异、数值语义、验收标准、回退策略 | `[GATE-0] MATRIX_FROZEN` |
| S1 约束盘点 | 扫描 `op_host`、`op_kernel`、`op_api`、wrapper、README、tests 中的 shape/dtype 常量与重复实现 | `[GATE-1] CONSTRAINT_MAP_COMPLETE` |
| S2 资源建模 | 计算 UB / L1 / L0A / L0B / L0C / workspace / blockDim 峰值 | `[GATE-2] RESOURCE_PLAN_PASS` |
| S3 分层改造 | 按 Host/Tiling → Cube → Vector → dtype/cast 顺序改 | `[GATE-3] BUILD=PASS` |
| S4 兼容隔离 | 新 TilingKey / 模板实例；旧路径行为不变 | `[GATE-4] OLD_PATH_REGRESSION_PASS` |
| S5 精度与整网 | 旧集回归 + 新 shape 小 / 真实 / tail / varlen / dtype + 真实 dump + e2e | `[GATE-5] PRECISION=N/N_PASS` |
| S6 归档 | README 支持范围、测试、验证报告、已知边界 | `[GATE-6] DELIVERY_READY` |

详细说明见 [shape-dtype-adaptation.md](references/shape-dtype-adaptation.md)。

可用工具：

```bash
# 扫描 shape/dtype 硬约束和重复实现
python3 <skill-dir>/scripts/scan_shape_constraints.py <operator-root> --format md

# 计算 UB 峰值
python3 <skill-dir>/scripts/ub_budget_calculator.py <skill-dir>/assets/shape-dtype/ub_budget_spec.example.json
```

## 7. 快速开始

### 安装

```bash
mkdir -p ~/.claude/skills
cp -r ascend-op-delivery-gates ~/.claude/skills/
```

或安装到某个算子工程：

```bash
mkdir -p <算子工程>/.claude/skills
cp -r ascend-op-delivery-gates <算子工程>/.claude/skills/
```

### 使用示例

从零开发：

```text
按 ascend-op-delivery-gates 的 S1 从零新建流程，为 <算子名> 开发 AscendC 算子。
参考实现：<路径>；目标目录：<路径>。
先冻结 spec、Golden 和设计，再进入 kernel 实现。
```

性能优化：

```text
按 ascend-op-delivery-gates 的 S3 流程优化 <算子名>，当前生产版本：<路径>。
先建立可复现基线和瓶颈分析，候选按单轮单变量执行，每轮给出接受 / 回退结论和优化记录。
```

shape / dtype 适配：

```text
按 ascend-op-delivery-gates 的 S5 流程，为 <算子名> 增加 <shape/dtype/layout> 支持。
先输出旧 / 新支持矩阵和约束映射，再做资源建模、分层改造和旧行为回归。
```

## 8. 与 CANNBot 的关系

| 能力 | CANNBot | 本 Skill |
|---|---|---|
| 任务编排 | 工作流、Step 状态、产物目录 | 门禁判据、失败动作、升级边界 |
| 通用领域知识 | `ops-spec-gen`、`ascendc-api-best-practices`、`ascendc-tiling-design`、`ascendc-precision-debug`、`ascendc-sync-audit`、`ops-profiling`、`ops-simulator`、`ascendc-code-review` 等 | 只补项目验收口径、证据清单和历史坑 |
| 执行与测量 | 编译、测试、profiling、仿真、代码检视 | 判断证据是否足够，是否允许接受或交付 |
| 产物组织 | `.cannbot/<任务名>/workflow<序号>/` | 额外要求基线卡、优化记录、失败样本和交付 hash |

使用规则：

1. CANNBot 已经强制执行同一门禁时，记录原始结论和产物路径，不重复跑高成本 profiling；
2. CANNBot 的通用流程不能替代项目验收标准；冲突时以开发者确认的项目标准为准；
3. CANNBot 没有的能力，可以用工程自带脚本补齐，但必须满足本 Skill 的证据要求。

完整映射见 [cannbot-mapping.md](references/cannbot-mapping.md)。

## 9. 必须升级给开发者

出现以下任一情况，停止自主推进并交给开发者：

- 架构级重写，或需要改变计算流 / 数据布局的根本方案；
- 修改精度语义、验收标准或容差；
- 部署到生产版本，或修改生产接口；
- 设备反复挂起、死锁、结果不稳定，且无法用现有证据定位；
- 门禁判据本身存在冲突，或所需证据无法采集。

## 10. 交付前最终检查

- [ ] 所有生产 shape、尾块、边界 `bad=0`，失败样本可复现；
- [ ] 性能基线、候选 A/B、逐单元 profiling 和优化记录齐全；
- [ ] 生产版本未被修改；候选版本有源码和构建 hash；
- [ ] 复现命令、环境清单和交接文档齐全；
- [ ] 验收版和最佳实验版的状态写清楚，未把实验版描述成已部署版本。

## 11. 维护信息

- 当前版本：2026-11-28
- S5 shape/dtype 适配流程吸收自 `bearfly2/ascendc-shape-dtype-adaptation@f7c19e1a11a06b48fb9254f9d3a1a244a0045316`
- 上游 `SKILL.md` 声明 `license: CANN-2.0`；上游仓库未附 `LICENSE` 文件，正式对外分发前需向上游确认许可证文本
- 本地套件入口：`skills/ascend-op-delivery-gates/`
