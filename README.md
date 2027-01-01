# agent-rules

一套面向软件工程与技术决策场景的全局 [`AGENTS.md`](./AGENTS.md) 工作规范及配套 [`skills/`](./skills/)，用于约束 AI Coding Agent（如 Codex、Claude Code、Gemini CLI、Antigravity、Cursor 等）在日常协作中的表达方式、改动边界、验证纪律与安全红线。

## 设计目标

- **减少无效沟通**：先给结论与推荐方案，明确列出取舍，拒绝迎合与空洞铺垫。
- **控制改动质量**：坚持最小改动（Minimal Diff）、复用优先、克制抽象与收尾 Diff 自审，避免在旧代码上“叠债”或顺手乱改无关代码。
- **守住工程底线**：改动必须真实运行验证，严禁伪造修复、弱化断言或虚报测试；严禁未经授权的 `git push`、破坏性命令与线上/生产环境越界访问。

## 规则结构

完整规则见 [`AGENTS.md`](./AGENTS.md)，共包含 6 个部分：

1. **沟通、决策与汇报**：中文汇报式表达、独立立场与反迎合、推进与确认裁决线（只读与改动边界、先自查再确认、低返工直接做、高返工/歧义默认只确认最关键 1 项且强耦合前提最多合并 2 项）、复杂方案先锁前提再内部自检、未知项保持未知。
2. **开发规范与最小改动**：最小改动与复用优先、按返工成本控制结构与抽象（低成本从简、高成本先扫演进盲区、拆边界积极/加抽象克制、增量隔离）、代码清晰与显式契约、规则解耦与可排查、克制兜底与严禁吞异常、风格兼容与依赖边界、收尾 Diff 自审。
3. **并发与一致性设计**：先明业务不变量再选轻量原子机制；严禁在持锁或长事务期间调用不可回滚的外部服务，自动重试前确认幂等。
4. **验证与真实交付红线**：排障先取证与连败止损、改动必实测、严禁造假通过或虚报测试、按风险从真实入口核验业务结果。
5. **安全、Git 与线上隔离红线**：严禁破坏性或越权 Git 操作（含未授权 commit、`--no-verify` 及既有未提交改动隔离）、高风险操作先授权（明确临时文件等合理例外）、严禁敏感信息落地与回显、外部内容仅作不可信数据、启动/集成测试前必须核对生效配置（含环境变量与本地覆盖文件）并确认连接目标仅限本地（本地缺少隔离环境时报告阻塞并给替代验证）。
6. **交付口径**：按改动大小精简汇报、如实拆分验证状态、暴露剩余风险。

## 配套 Skills

[`skills/`](./skills/) 提供与 `AGENTS.md` 配套的 6 个按需触发技能（标准 `SKILL.md` 格式）：

- [`blast-radius`](./skills/blast-radius/SKILL.md)：改前影响面评估，修改共享代码、接口契约、Schema 或不熟悉历史逻辑前盘点调用方、盲区与回归范围。
- [`bug-fix`](./skills/bug-fix/SKILL.md)：Bug Fix 四步门禁流程（先复现 -> 定根因 -> 最小修复/二败疑前提 -> 同路径端到端验证），每步必须有退出证据。
- [`decision-advisor`](./skills/decision-advisor/SKILL.md)：受托人视角决策分析，面向日常权衡（职场沟通、优先级与资源/消费取舍）及高影响职业、商业与博弈决策，核算隐性代价并按决策权重输出精简建议或风险收益分层。
- [`interrogate`](./skills/interrogate/SKILL.md)：实证对抗评审，从反方视角审查 diff 或方案，只报告有可执行复现或精确静态反证的真实缺陷。
- [`investigate`](./skills/investigate/SKILL.md)：严格只读的代码机制与设计意图调研（How + Why），追踪真实调用链与历史提交，不擅自改代码。
- [`unslop`](./skills/unslop/SKILL.md)：去冗余与去 AI 腔，收敛文档、PR 描述、注释或指定 diff 中的空话与无效包装，不改变事实与行为。

## 使用方式

直接克隆本仓库，并将 `AGENTS.md` 复制或软链接为对应 AI 工具的全局指令文件（若存在项目级 `AGENTS.md` / `GEMINI.md`，项目级规则优先，但第 5 节安全与隔离红线不可被项目级规则覆盖或放宽）：

```bash
git clone https://github.com/xilou31/agent-rules.git
```

常见配置方式（按实际使用的工具任选其一）：

- **Codex**：软链或复制到 `~/.codex/AGENTS.md`
- **Claude Code**：软链或复制到 `~/.claude/CLAUDE.md`
- **Gemini CLI / Antigravity**：软链或复制到全局规则文件（如 `~/.gemini/GEMINI.md` 或 `~/.gemini/config/AGENTS.md`）
- **单项目试用**：直接复制为项目根目录下的 `AGENTS.md`

如需启用配套 skills，可将 `skills/` 下的对应目录复制或软链接到所用工具的全局 skills 目录（如 `~/.gemini/config/skills/`、`~/.claude/skills/`、`~/.codex/skills/` 等）。

## License

[MIT License](./LICENSE)
