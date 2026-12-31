---
name: bug-fix
description: >-
  Enforces a four-step gated workflow (reproduce first, identify root cause,
  minimal fix, same-path end-to-end verification) with explicit exit evidence
  for each step. Use when fixing behavioral bugs, regressions, runtime errors,
  or failures with an unclear root cause. Do not use for trivial typos, syntax
  errors, formatting, or explicit copy tweaks.
---

# Bug Fix 门禁流程

修复行为异常或原因未明的 Bug 时，先把以下 4 步写入显式待办清单并按顺序推进。**前一步未拿到客观退出证据前，禁止勾完成，也禁止进入下一步。**

1. **先复现（禁止提前改业务代码）**
   - 先核对环境指向本地且安全（遵循全局规则的本地隔离与安全红线）。
   - 从用户或调用方真正接触的入口触发问题，而非先写猜想式单测。
   - **退出证据**：修前失败的真实报错日志、请求响应、命令输出或页面现象。
   - **唯一例外**：受限于环境无法复现时，立即暂停并说明缺少的条件，禁止盲猜修改。

2. **定位根因**
   - 顺着第 1 步的现象追到精确的代码、配置或数据流位置。
   - **退出证据**：用简明因果链说明精确位置与触发原因（区分“表面症状”与“根因”）。

3. **最小修复**
   - 只修复根因所在处，不顺手重构无关代码；按需要补充或更新能复现该根因的回归测试。
   - **二败疑前提（止损红线）**：基于同一假设的修补若连续 2 次卡在同一验证门禁上，**禁止直接写第 3 个补丁**；必须停手写出这 2 次尝试共享的隐含前提，先设计最小观测或实验证伪该前提，再退回第 2 步重新定位。
   - **退出证据**：变更仅覆盖根因与对应回归验证。

4. **同路径端到端验证与回归**
   - 重跑**第 1 步的同一条真实入口路径**，确认原现象消失且未破坏既有功能（遵循全局规则的验证真实结果要求：测试绿灯不等于验证完成）。
   - 跨文件改动在交付前核对 `git status` 并通读 `git diff`（含新增文件），清理无关变更、临时文件或冗余兜底。
   - **退出证据**：同路径修后通过的实证输出（响应体、查库状态、命令结果或页面现象）+ 相关既有测试结果。
