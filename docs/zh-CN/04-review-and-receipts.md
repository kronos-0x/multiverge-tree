# 04 · 三时刻审核、无偏见协议与正式回执

> [English](../04-review-and-receipts.md) | **简体中文** · 上一节：[03 · 软路由与硬闸门](./03-routing-and-gates.md) · 下一节：[05 · 故障切换与 12 项验收](./05-failover-and-testing.md)

## 1. 三个固定审核时刻

- **时刻 ①（开工前审计划）**：核验范围、依赖、回滚与可量化验收项；拿 `PASS` 解锁正式编码。
- **时刻 ②（同错两次排错）**：跳出执行主力定式定位根因；**阶段 ② `PASS` 仅代表「有可验证修复方案」，绝不等于交付通过**。
- **时刻 ③（交付前验成果与重算）**：审查全部真实差异与检查证据，按冻结口径独立重算关键指标；**只认匹配当前产物版本的阶段 ③ `PASS`**。

## 2. 无偏见审查四项铁律

1. **金鱼禁传（零主会话历史隔离）**：交接包严格按 [`../../templates/zh-CN/handoff-package.template.md`](../../templates/zh-CN/handoff-package.template.md) 组装，仅放目标、冻结规格、真实差异与客观检查证据，严禁塞入起草争论、主力自我辩解或引导性结论。
2. **先复述再挑错（Paraphrase-First）**：审核员开头必须先用 2 到 3 句话用自己的话复述「本次改动目标、业务口径与前置假设」；复述不清或失真直接判 `CHANGES` 或 `UNSURE`。
3. **四维审查清单**：① 口径与代码/产出一致性；② 核心假设、边界条件与基数压力测试；③ 极简实现与防过度设计；④ 可执行验证完备性与关键指标独立重算。
4. **三级分类与反驳举证边界**：
   - `Blocker`（必改）、`Major`（应改）、`Nit`（微瑕，默认不改）。
   - 主力反驳（`CONTEST`）必须附代码或文档内可核查客观证据（禁说「故意的」、禁私自降级）；依据在文件之外直接交人工拍板。每关复核维持**最多两轮上限**。

## 3. 五元组精确交接目录约定

禁止按「读取最近一份文件」模糊寻址，所有交接材料必须按五元组精确存取：

```text
<handoff_root>/<session_id>/<task_id>/
  ├── plan-stage1-v1.md          # 时刻 ① 开工前审计划材料包
  ├── debug-stage2-try1-v1.md    # 时刻 ② 同错两次排错包
  ├── escalation-try1-v1.md      # 疑难二审升级包（调用时必须传入精确文件名）
  └── review-stage3-v1.md        # 时刻 ③ 交付验收材料包（退修重交递增 v2）
```

## 4. 人类可读 6 字段与机读 10 字段回执映射

标准文本模板见 [`../../templates/zh-CN/review-receipt.template.md`](../../templates/zh-CN/review-receipt.template.md)，机读校验规则见 [`../../schemas/review-receipt.schema.json`](../../schemas/review-receipt.schema.json)。本地硬闸门校验时，人类可读回执与 JSON Schema 10 个必填字段按以下关系一一对应：

| 人类可读回执区段 | 对应 JSON Schema 必填字段 | 硬闸门校验要点 |
|---|---|---|
| 先复述（2 到 3 句） | `paraphrase_summary` | 非空且至少 20 字，缺失直接判回执不合规退回重审 |
| 任务 | `task_id` | 精确匹配当前活动任务标识 |
| 阶段 | `stage` | 交付放行仅认 `stage3_delivery` |
| 实际模型家族 | `reviewer_family` + `producer_family` | 多家族模式下严禁两者相等 |
| 材料与产物版本 | `handoff_package` + `artifact_fingerprint` | 必须精确匹配当前最新产物指纹，审后改 1 行即失效 |
| 检查结果 | `checks_summary` | 核验已跑分项检查与独立重算摘要 |
| 结论与跨家标记 | `verdict` + `pending_cross_family_review` | 单家独立或降级签收核心产物时强制置 `true` 并显式标 `[待跨家复核]` |

缺失任一必填项、原样回显模板占位符、多家族下同家族签收、拿阶段 ①/② `PASS` 冒充交付、或审后再改动哪怕 1 行代码，本地硬闸门一律判未通过。
