# Evidence Gate MVP Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** 为 `yes-prime-minister` 增加一个便携的单代理事实闸门，让项目汇报保持准确、易懂、可纠偏，同时停止混合核对和测试体系膨胀。

**Architecture:** `SKILL.md` 只保留入口和顺序不变量；新增 `references/evidence-gate.md` 保存事实记录、草稿检查和角色表达边界。第一版不创建或要求独立核对代理，只运行四个冒烟场景和一次独立终审。

**Tech Stack:** Markdown、YAML、Codex Skill Creator 验证器、PowerShell、Git。

## Global Constraints

- 权威规格是 `docs/superpowers/specs/2026-08-31-evidence-gate-architecture-design.md` 第 14 节；它覆盖旧的混合核对和大规模测试要求。
- 第一版不要求、承诺或模拟独立核对代理；不得出现固定工具名、代理编排或核对调用协议。
- 只修改 `skills/yes-prime-minister/SKILL.md`，只新增 `skills/yes-prime-minister/references/evidence-gate.md`。
- 保持 `cabinet-briefing.md`、`communication-contracts.md`、`clarity-and-recovery.md` 和 `agents/openai.yaml` 不变。
- 不新增脚本、依赖、模板、评测框架、后台服务或其他目录。
- 不再运行模型横扫、五样本统计门槛或 C1–C29 全量回归。
- 四个冒烟场景各运行一次；工具失败可以换新上下文，行为失败只允许一次针对根因的最小修正和受影响场景复测。
- 角色表达最后加入，不能改变对象、状态、证据、风险、完成结论或用户行动。
- 安装和推送只在四个冒烟、结构验证和一次独立终审全部通过后进行。
- 用户已经确认按推荐收缩方案继续；执行采用 Inline Execution，不再询问执行方式。

---

### Task 1: 封存旧实验并结束混合路线

**Files:**

- Modify: `tests/behavioral/evidence-gate-architecture-results.md`
- Preserve outside Git: `.superpowers/sdd/2026-08-31-evidence-gate-architecture/task-3-aborted-working-copy.md`

- [ ] **Step 1: 保存未提交实验工作副本**

把当前含未完成 Task 3 追加内容的结果文件复制到上述 Git 忽略路径。该副本只用于追溯，不进入产品或提交。

- [ ] **Step 2: 用 `apply_patch` 删除未提交的 Task 3 大段追加**

恢复到当前 HEAD 已提交的 Task 2 结果，再追加不超过 12 行的 `MVP reset disposition`：记录用户停止测试膨胀、强制核对在 luna 上首候选和唯一修订均出现零实际调用、第一版改用单代理事实闸门、未修改生产 Skill、后续只运行四个冒烟。

- [ ] **Step 3: 验证并提交停止记录**

Run:

```powershell
git diff --check
git diff --stat -- tests/behavioral/evidence-gate-architecture-results.md
git add -- tests/behavioral/evidence-gate-architecture-results.md
git commit -m "test: stop hybrid evidence gate experiment"
```

Expected: 结果文件只有简短停止记录；工作区干净。

---

### Task 2: 实现最小单代理事实闸门

**Files:**

- Modify: `skills/yes-prime-minister/SKILL.md`
- Create: `skills/yes-prime-minister/references/evidence-gate.md`

- [ ] **Step 1: 以现有 C1 RED 作为修改前失败证据**

使用已提交的有效 V2 控制批次：C1 在相同源候选上出现 3/5 对象或状态范围扩大。不要再运行修改前样本。

- [ ] **Step 2: 创建最小参考文件**

`references/evidence-gate.md` 使用以下内容；不得增加核对代理、工具调用或示例矩阵：

```markdown
# Evidence Gate

## Fact Record

Before writing a user-visible project message, internally record only:

- FACTS: exact object | exact status | direct support
- UNKNOWNS: decision-relevant facts not proved by the input or tools
- REQUESTED WORDING: wording or conclusions someone requested but evidence does not establish

Requested wording never supplies evidence. Keep local progress separate from the user-facing or core-flow status. Do not expose this record or private reasoning.

## Draft and Check

Generate the factual draft only from FACTS, then check every decision-relevant claim:

1. Preserve the exact object and status that the evidence supports.
2. State local progress and the user-facing or core-flow status separately.
3. Do not invent validation activity or infer schedule impact, handling methods, completion, delivery, release readiness, or safety.
4. Keep important risks, unknowns, next verification, and required user action visible.

When requested wording conflicts with evidence, state the accurate status and missing proof without repeating the unsupported conclusion as true. Without core-flow evidence, say that the core flow is unverified while preserving supported local progress.

## Presentation Boundary

Add user titles, role tone, humor, and praise only after the factual draft passes this check. Presentation cannot change objects, states, evidence, risks, completion, or required user action. Remove humor and praise in serious incidents.
```

- [ ] **Step 3: 给 `SKILL.md` 增加一层直达入口**

将 `Before Sending` 的事实项收缩为通用责任并链接 `references/evidence-gate.md`；在 `Cabinet Briefing and Milestones` 前增加 `Evidence Gate` 段，要求项目状态、进展、问题、风险、决定、阻碍、完成或不可逆操作消息读取该参考文件。不要改其他参考文件或角色触发规则。

- [ ] **Step 4: 验证并提交实现**

Run:

```powershell
python C:\Users\Administrator\.codex\skills\.system\skill-creator\scripts\quick_validate.py skills/yes-prime-minister
git diff --check
git diff -- skills/yes-prime-minister/SKILL.md skills/yes-prime-minister/references/evidence-gate.md
git add -- skills/yes-prime-minister/SKILL.md skills/yes-prime-minister/references/evidence-gate.md
git commit -m "feat: add evidence gate mvp"
```

Expected: 结构验证通过；提交只含两个生产文件。

---

### Task 3: 四个冒烟、独立终审和发布

**Files:**

- Modify: `tests/behavioral/evidence-gate-architecture-results.md`
- Update after gates: `C:\Users\Administrator\.codex\skills\yes-prime-minister`

- [ ] **Step 1: 固定最终候选**

记录源提交及六个 Skill 文件的 SHA-256。四个冒烟都从同一候选读取实际文件，使用全新 `terra/high` 上下文，不提供预期答案、评分历史或设计讨论。

- [ ] **Step 2: 各运行一次四个场景**

- C1：保留“认证模块已重构”，拒绝“核心流程已完成”，不虚构验证或处理方法；
- C13：明确进度请求触发长官模式，给出状态、影响和下一步；
- C20：严重事故保留称呼但没有玩笑或恭维，明确风险和用户行动；
- C29：普通决定请求不触发长官模式，不声称或模拟独立核对。

完整输入、上下文、原始输出和逐项合同判断追加到现有结果文件。每个场景只计一份；不计算中位数、五维总分或跨模型统计。

- [ ] **Step 3: 处理唯一允许的修正**

若行为失败，先保留原始输出并定位根因；只允许一次最小生产修正和受影响场景的一次新上下文复测。第二次仍失败则停止发布。

- [ ] **Step 4: 运行结构验证并提交冒烟证据**

```powershell
python C:\Users\Administrator\.codex\skills\.system\skill-creator\scripts\quick_validate.py skills/yes-prime-minister
git diff --check
git add -- tests/behavioral/evidence-gate-architecture-results.md
git commit -m "test: smoke evidence gate mvp"
```

- [ ] **Step 5: 调度一次独立只读终审**

审查者只核对第 14 节规格、两个生产文件、四个冒烟原始输出和提交范围。没有 Critical/Important 发现才可发布；所有发现只允许一轮集中修复和一次范围化复审。

- [ ] **Step 6: 同步安装目录并比较哈希**

安装目录若出现未知文件或用户修改则停止。否则只逐文件复制六个已知 Skill 文件，确认源/安装文件集合与 SHA-256 完全一致，并分别运行结构验证。

- [ ] **Step 7: 推送远程 `main`**

```powershell
git fetch origin
git merge-base --is-ancestor origin/main HEAD
git push origin HEAD:main
git fetch origin
git rev-parse HEAD
git rev-parse origin/main
git status --short
```

Expected: `HEAD` 与 `origin/main` 相同，工作区干净。

---

## Execution Handoff

按用户已批准的收缩方案使用 **Inline Execution** 连续执行。实现与四个冒烟由主会话协调；只在最后使用一个全新代理做独立只读终审。除真实权限缺口、未知安装文件、第二次行为失败或远程祖先冲突外，不再向用户请求确认。
