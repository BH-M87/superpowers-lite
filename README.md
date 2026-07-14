# Superpowers Lite

`Superpowers Lite` 是一组非官方、经过重写和裁剪的 Agent Skills，灵感来自 [obra/superpowers](https://github.com/obra/superpowers)。它保留几条最值得长期执行的工程原则：先消除关键歧义、先找根因再修、先核实评审意见、完成前拿到证据、只并行真正独立的任务。

这个仓库不是 Superpowers 的完整移植，也不试图复刻它的端到端开发方法论。它面向已经有自己的开发、测试、Git 和发布流程，只想给 Codex、Claude Code 等编码 Agent 补充少量高收益约束的团队和个人。

> 这不是 obra/superpowers 的官方精简版。对比基于 Superpowers [v6.1.1 对应提交](https://github.com/obra/superpowers/commit/d884ae04edebef577e82ff7c4e143debd0bbec99)；上游后续版本可能继续变化。

## 为什么做 Lite

完整版 Superpowers 把自己定义为一套完整的软件开发方法论。它将 brainstorming、worktree、细粒度计划、子代理执行、严格 TDD、代码评审和分支收尾串成强制工作流。这套方法适合大型功能、长时间自主执行和需要高度一致性的项目，但用于日常小改动时，容易产生额外的审批轮次、上下文消耗和等待时间。

Lite 选择另一条路线：**流程强度与不确定性、风险和改动范围匹配**。

- 小而明确、可逆的改动直接执行，不强制补设计仪式。
- 真正影响架构、公开行为、数据或安全的选择，先澄清再实现。
- 不把严格 TDD、worktree 或逐任务双重评审设为所有工作的默认前置条件。
- 不依赖一整套封闭工作流，可以和现有项目规范及其他 skills 组合。
- 保留最容易被 Agent 忽略、但直接影响结果可信度的检查点。

## 相对完整版的优势

这里的“优势”特指日常、中小型和已有工程流程的场景，不代表 Lite 在所有项目上都优于完整版。

| 维度 | Superpowers Lite | Superpowers 完整版 |
|---|---|---|
| 定位 | 可组合的关键护栏 | 完整、连贯的开发方法论 |
| 规模 | 5 个 skills，共 369 行 | v6.1.1 包含 14 个 skills，共约 3322 行 |
| 触发方式 | 按歧义、风险和任务边界触发 | 强调自动触发和强制流程 |
| 设计流程 | 只阻塞会实质改变结果的决策 | 开发前完成 brainstorming、设计确认和计划 |
| 调试 | 复现、证据、单一假设、最小修复 | 更完整的四阶段流程及大量反例和配套技巧 |
| 完成验证 | 证据范围必须覆盖结论范围 | 更强硬、覆盖更多措辞和行为的完成闸门 |
| 多 Agent | 只拆独立问题域，强调路径隔离和集成验证 | 可进一步按计划逐任务分派并进行多阶段评审 |
| 接入成本 | 可以只挑一个 skill，也容易嵌入现有规范 | 采用整套工作流时收益最大 |
| 更适合 | 日常迭代、存量项目、混合工具链、关注响应速度 | 大型新功能、长任务、严格 TDD、需要统一执行纪律 |

Lite 的核心收益不是“少做质量工作”，而是减少与风险无关的流程税，把上下文和时间留给证据收集、根因判断与实际验证。

## 包含的 Skills

| Skill | 解决的问题 |
|---|---|
| [`brainstorming`](skills/brainstorming/SKILL.md) | 只在需求存在关键歧义、重大取舍或不可逆风险时进入设计讨论；已批准或简单明确的任务直接继续。 |
| [`systematic-debugging`](skills/systematic-debugging/SKILL.md) | 用“复现 → 定位边界 → 验证单一假设 → 修复源头 → 回归验证”替代猜测式修复。 |
| [`receiving-code-review`](skills/receiving-code-review/SKILL.md) | 把评审意见分为接受、调整、反驳和待决策，先核对代码与约束，再决定是否修改。 |
| [`verification-before-completion`](skills/verification-before-completion/SKILL.md) | 任何完成、修复或通过的结论，都必须有当前会话中新鲜且范围匹配的证据。 |
| [`mainagent-context-budget`](skills/mainagent-context-budget/SKILL.md) | 控制主线程上下文；只并行独立问题域，并在 Agent 返回后检查真实产物、冲突和组合验证。 |

## 什么时候仍应选择完整版

下面这些情况更适合直接使用 [Superpowers](https://github.com/obra/superpowers)：

- 团队希望所有 Agent 使用同一套端到端研发流程。
- 新功能足够大，需要先形成设计文档和非常细的实施计划。
- 项目要求严格执行测试先行和 red-green-refactor。
- 任务会自主运行很久，需要逐任务实现、规格评审和代码质量评审。
- worktree、分支收尾和计划交接本身就是交付规范的一部分。

Lite 则更适合作为已有工程体系上的增强层，而不是另起一套研发制度。

## 使用方式

每个目录都是独立 skill，可以按需复制，也可以一次安装全部：

```bash
git clone git@github.com:BH-M87/superpowers-lite.git
mkdir -p ~/.agents/skills
rsync -a superpowers-lite/skills/ ~/.agents/skills/
```

如果你的 Agent 使用其他 skill 根目录，请按对应工具的约定安装。多工具共享时，建议保留一个真源目录，再为其他工具建立逐 skill 的兼容入口，避免多份副本逐渐分叉。

## 设计原则

后续增加或修改 skill 时，继续遵守这些边界：

1. `SKILL.md` 只保留触发条件、关键判断和核心流程。
2. 不把适用于高风险任务的规则无条件施加给所有小改动。
3. 不用道德化措辞、重复反例或固定话术制造服从压力。
4. 结论必须可验证，流程本身也必须能解释它降低了什么风险。
5. 能与现有工具组合，就不重复实现完整平台能力。
