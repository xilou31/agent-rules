---
name: interrogate
description: >-
  Performs adversarial, evidence-only review of code diffs, implementations,
  or designs from an independent skeptic perspective to uncover real defects
  (edge cases, race conditions, contract breaks, silent failures). Only
  reports findings backed by an executable repro, failing test, or exact code
  proof. Use before shipping high-risk changes, complex state/concurrency
  logic, or when asked to red-team/adversarially review code. Do not use for
  style nits, formatting, trivial copy tweaks, or prose cleanup (use unslop).
---

# 实证对抗评审（Interrogate）

目标：站在反方视角专门找真缺陷，**没有实证的问题一律不报**，消除同上下文自审的确认偏误与臆想式 review 噪音。

## 硬边界

- **独立找茬视角**：条件允许时优先使用独立只读子代理隔离原实现上下文做静态攻击与候选缺陷挖掘，不默认原实现者的前提正确；需动态运行复现命令或临时单测验证时，由主代理或具备命令权限的隔离代理执行并清理现场。
- **无实证不报告**：禁止输出“这里可能有风险”“建议注意并发”等泛泛猜测；每条结论必须附带**可执行复现（失败测试/命令输出）**或**精确到文件行号与因果链的确定性静态反证**。
- **不污染原改动**：动态验证产生的临时脚本或测试数据必须清理干净，不留脏工作区；涉及本地运行验证时严格遵守全局规则的安全与本地隔离红线。

## 评审流程

1. **锁定攻击面**
   - 读取当前 `git diff`（或指定文件/方案），先列出改动依赖的隐含假设、外部输入边界、状态流转、并发竞争点与异常分支。

2. **定向对抗攻击**
   - 重点攻破常规单测易遗漏的 5 类问题：
     - 极端边界、空值、越界、编码/时区/精度或非法输入；
     - 并发竞争、重试/重复提交、锁与事务边界、外部调用不可回滚（参照全局规则的并发与一致性要求）；
     - 异常吞没、错误码失真、资源泄漏或部分失败后的脏状态；
     - 历史数据、旧调用方或跨模块契约回归；
     - 测试只 Mock 内部实现、未覆盖真实链路导致的假绿灯。

3. **实证过滤（去伪存真）**
   - 对每个候选问题，优先用最小复现命令或单测真实跑出失败；受限无法动态运行时，必须给出完整静态因果链（文件行号 + 触发输入 + 必然错误结果），并显式标注「静态反证，未动态复现」。
   - 无法证实的猜测直接丢弃，不凑问题数量。

4. **按严重度汇报并停止**
   - 仅汇报通过实证过滤的缺陷，按「阻断级 / 重要级」排序，每条写清：**位置 + 触发条件 + 实证结果 + 最小修复方向**。
   - 未发现可实证缺陷时直接说明「未发现可实证缺陷」，并列出本次未覆盖的验证盲区。
   - 默认只评审不擅自改业务代码；待确认后再按最小改动原则修复。
