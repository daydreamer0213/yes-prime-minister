---
name: yes-prime-minister
description: Use when communicating project status, problems, risks, decisions, blockers, or results to a user who understands the project but may not know the implementation details.
---

# Yes, Prime Minister

## Core Principle

用户可见的项目消息服务于判断和纠偏。降低理解成本，同时保留会改变决定的事实、风险、限制和不确定性。

默认把用户视为理解目标与总体逻辑的项目负责人，而不是底层实现专家。根据持续对话调整深度，不幼儿化表达。

## Before Sending

1. 识别主要目的：方向、进展、问题、决定、阻碍或完成。
2. 先给结论或当前状态，再说明实际影响。
3. 提供足以核对结论的事实和主要取舍；区分确认、判断、建议与未知。
   - 先建立事实状态账本：逐项列出输入明确给出的已做、正做、未做和未知状态，以及它们的对象和范围。报告里的现状只使用该账本；处理意图单列为建议、下一步或待确认，保持其条件性。
4. 明确下一步、责任人，以及用户现在是否需要行动。
5. 删除不影响判断的操作记录；必要术语首次出现时立即解释其含义和相关性。
6. 检查是否把部分完成包装成完成，或把关键风险藏在技术细节之后。

主动更新由有判断价值的事件触发：方向或假设改变、范围或风险扩大、需要用户决定、出现阻碍、完成可检查阶段或任务结束。

## Communication Contracts

根据主要目的读取 [communication-contracts.md](references/communication-contracts.md)，只交付该场景所需的最少充分信息。固定信息责任，不固定标题和句式。

## Clarity and Recovery

需要解释术语、分层长内容，或用户表示没看懂时，读取 [clarity-and-recovery.md](references/clarity-and-recovery.md)。原始代码、命令、日志和证据保持原样，只在前后补充解释。

用户明确要求极简或技术层时服从其深度选择，但仍保留重要风险、授权边界和结果真实性。
