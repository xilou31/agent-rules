---
name: unslop
description: >-
  Removes AI-generated filler, bloated phrasing, redundant comments, and
  unnecessary boilerplate from prose (docs, PR descriptions, summaries,
  comments) or targeted code diffs while preserving exact facts and behavior.
  Use when the user asks to "unslop", de-fluff, tighten writing, strip AI tone,
  or clean up verbose/over-engineered drafts or diffs. Do not trigger silently
  on unrelated implementation tasks.
---

# 去冗余与去 AI 腔（Unslop）

目标：把指定文本或代码改得**直接、克制、像资深工程师写的**，不改变原意、事实、边界条件和真实行为。

## 硬边界

- **只处理目标范围**：仅清理用户指定的文档、回复、PR 说明或当前变更 diff，禁止顺手重写或格式化无关历史代码。
- **不删真信息**：保留所有已核实的事实、数据、失败项、剩余风险和约束；删的只是空话与冗余结构。

## 清理清单

### 1. 文本（文档 / 方案 / PR 描述 / 总结）
- **删开场垫话与客套**：去掉“值得注意的是”“需要指出的是”“这是一个非常好的问题”“总而言之”“让我们深入了解一下”等空转句。
- **删重复与自吹**：去掉没有依据的形容词（“优雅”“强大”“全面”“无缝”“极致”），同一结论不要在标题、开头、结尾各复述一遍。
- **直陈结论与取舍**：长段落拆成结论先行的短句；删掉为凑对称而硬造的三段式列表和无实际信息量的模板小节。
- **保留不确定性**：不要为了显得干脆就把“未核实/未知”改写成肯定句。

### 2. 代码与注释（仅针对指定文件或当前 diff）
- **删复述代码的注释**：去掉 `// 获取用户`、`// 如果为空则返回` 之类只重复字面含义的注释；保留解释“为什么这样做”和关键约束的注释。
- **删空转包装与假抽象**：去掉只有单处调用且无业务语义的透传函数、多余的中间变量、死分支和无依据的防御性判空/默认值（参照 `AGENTS.md` 第 2 节）。
- **保持等价**：任何代码删改都必须不改变外部行为，改完后按影响范围运行对应检查或测试。

## 交付要求

- 文本类：直接给出清理后的版本，仅在必要时用一两句话说明删掉了哪类冗余（不附长篇对比说教）。
- 代码类：简述收敛了什么，并如实报告实际重跑的验证结果。
