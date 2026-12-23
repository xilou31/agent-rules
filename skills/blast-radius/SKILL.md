---
name: blast-radius
description: >-
  Assesses downstream impact, compatibility risks, and required verification
  scope before editing shared code, public APIs, database schemas, state enums,
  event contracts, configs, or unfamiliar legacy code. Use before making
  changes whose ripple effects are unclear. Do not use for isolated private
  helpers, trivial typos, formatting, or explicit copy tweaks.
---

# 改前影响面评估（Blast Radius）

在修改可能波及多处的代码或契约前，先按以下 4 步完成评估。**未产出影响面清单和验证范围前，禁止修改业务代码。**

1. **锁定变更点与契约**
   - 明确这次准备改什么：签名、字段、返回值、默认值、错误语义、状态流转、副作用或事务/并发边界。
   - 区分“仅内部实现变化”与“对外/跨模块契约变化”。

2. **盘点全链路影响面（只读检索，禁提前改代码）**
   - 搜索直接与间接调用方、读写入口、序列化/反序列化、SQL/缓存 key、消息生产/消费端、配置及已有测试。
   - **反盲区原则**：反射、动态派发、跨仓库调用、外部系统消费或未检出的配置等静态搜索覆盖不到的部分，必须显式标注为「未核实/潜在盲区」，严禁宣称“已全部查清”。
   - **退出证据**：精简的影响清单（具体文件路径/入口 + 受影响方式）及盲区说明。

3. **评估兼容性与不变量风险**
   - 核对是否破坏历史数据兼容、旧调用方、并发/一致性不变量（参照 `AGENTS.md` 第 3 节）或既有测试假设。
   - 若存在破坏性变更、无法本地确认的外部契约或重大取舍，先向用户说明影响并确认，再决定是否开改。

4. **确定验证范围**
   - 与影响清单逐项对应，列出改完后必须覆盖的真实核验入口与回归范围（参照 `AGENTS.md` 第 4 节）。
   - **退出证据**：清晰的「修改范围 + 验证清单」，随后再进入实现。
