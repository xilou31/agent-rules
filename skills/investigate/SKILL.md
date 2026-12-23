---
name: investigate
description: >-
  Performs strictly read-only codebase investigation combining "how it works"
  (tracing actual execution paths, data flows, and state transitions) and "why
  it was built this way" (checking git history, comments, and tests for design
  intent and active constraints). Use when answering unfamiliar-code questions
  or checking whether legacy logic can safely be changed or removed. Do not use
  when the user directly asks to implement a change or fix a bug (use bug-fix
  for behavioral bugs).
---

# 只读机制与意图调研（Investigate）

**硬约束**：全程**严格只读**——不修改文件、不顺手重构、不“帮忙顺便修掉”。结论汇报完即停。

1. **明确调研焦点**
   - 判断用户需要的是：
     - **How**：当前代码真实怎么跑、数据怎么流转、状态在哪里变更；
     - **Why**：这段逻辑当初为什么这样写、哪些约束现在仍生效、能不能删或改；
     - 或两者兼有。

2. **追踪真实机制（How）**
   - 从真实入口顺着调用链、配置、条件分支与数据落点逐层核对源码，不凭命名或经验猜测。
   - **退出证据**：核心链路关键节点均附精确的文件路径与行号；无法通过静态代码确认的运行时行为或外部状态显式标注为未知。

3. **核查设计意图（Why，涉及原因/历史/删改风险时执行）**
   - 结合 `git log` / `git blame`、提交说明、代码注释、测试与相关文档，区分“仍在生效的业务/技术约束”与“可能已过期的历史包袱”。
   - **退出证据**：引用具体的提交、注释或测试依据；若仓内无记录，直说“无历史依据，无法确认原意图”，不编造理由。

4. **汇报并停止**
   - 先给直接结论，再给精简链路/依据与仍未核实的盲区。
   - 若发现隐患或可改进点，仅用一句话提示，不擅自动手修改。
