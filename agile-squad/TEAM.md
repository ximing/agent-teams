# TEAM.md — 小队注册表

本文件是敏捷开发小队在 multica 平台上的**唯一事实源注册表**：小队 ID、各 Agent ID、所属工作区与 runtime。任何脚本、自动化或会话需要引用小队成员时，读本文件，不要凭记忆或复制粘贴第二份。

## 平台信息

| 项 | 值 |
|---|---|
| 工作区 (workspace) | `1373ee06-bfdd-4be6-8818-700cd859a8b5` |
| 小队 (squad) | `a521f204-796e-44aa-b5e2-9bfea165d0f1` |
| 小队名称 | 敏捷开发小队 |
| Runtime | `e610a53a-9da8-40fb-909e-29395d4d3d4c`（Claude · MBP-ximing-011.local · 本机） |
| Agent 可见性 | workspace |

## 成员名册

| 角色 | Prompt 文件 | Agent ID | 小队角色 |
|---|---|---|---|
| 协调者 | `coordinator.md` | `973e5b2d-6d2d-4943-9144-02e2807c356c` | **leader** |
| 产品经理 | `product-manager.md` | `6b69f51c-5b23-47a3-b293-8ff9993ce932` | member |
| PRD 审查者 | `prd-reviewer.md` | `38159484-86be-4aba-b052-aa6ad7eae2e9` | member |
| 架构师 | `architect.md` | `33fa1670-72e5-4afe-b927-52e27dd993a5` | member |
| 架构审核员 | `architecture-reviewer.md` | `3e804345-4197-4557-a035-8e12b8744f7e` | member |
| 任务管理 | `task-manager.md` | `b32790ad-1c96-423a-a98c-575fa1523777` | member |
| 开发者 | `developer.md` | `f5e08e40-6550-4c46-aae7-f32ef0eed872` | member |
| 代码审查员 | `code-reviewer.md` | `9eb99092-7d4e-4cf2-98fd-dd39f41065e9` | member |
| 验收者 | `acceptance-tester.md` | `1c5d35ce-6495-406a-8ece-fa992504bbc5` | member |
| 任务审查员 | `task-auditor.md` | `d97773b5-6330-457e-94b8-68ecbcab8ac3` | member |
| 文档撰写员 | `docs-writer.md` | `7bbfd1f8-c9e8-4c17-9f39-704f801cbcf6` | member |

## 变更纪律

- Agent 重建、换 runtime、改可见性、加新角色 → **必须同步更新本表**，并在同一 commit 完成。
- 各角色的 System Prompt 以本目录 md 文件为准；平台上 agent 的 instructions 是从这些文件同步的。改了 md 文件后，用 `multica agent update --instructions` 重新同步（见 CLAUDE.md 的命令参考）。
