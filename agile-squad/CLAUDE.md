# CLAUDE.md — agile-squad 工作指南

本目录是「敏捷开发小队」的仓库内事实源：11 个角色的 System Prompt + 平台注册表。在此目录工作时遵守以下约定。

## 文件结构与引用关系

```
agile-squad/
├── README.md        # 小队总览：三车道分级（S/M/L）、五条公约、产物约定、Web 三条默认打法
├── TEAM.md          # 平台注册表：workspace / squad / runtime / 各 Agent ID（引用 ID 一律读这里）
├── CLAUDE.md        # 本文件
├── project-profile.template.md  # 项目档案模板：新项目首次使用时由架构师建档
└── <role>.md        # 各角色 System Prompt（11 个，与 TEAM.md 名册一一对应）
```

- **需要 Agent ID / squad ID / workspace ID 时**：读 `TEAM.md`，不要从会话记忆或聊天记录里找。
- **需要了解协作机制时**（状态机、交接块格式、熔断上限、产物落盘路径）：读 `README.md` 的「五条小队公约」。
- **需要某个角色的具体职责时**：读对应 `<role>.md`。角色文件与 TEAM.md 名册一一对应，新增/删除角色时两边同步改。

## multica CLI 操作要点

本小队在 multica 平台上的实体通过 `multica` CLI 管理。关键命令与坑：

```bash
# 所有子命令都要显式带 workspace-id，否则可能报 "resource not found"
WS=1373ee06-bfdd-4be6-8818-700cd859a8b5   # 以 TEAM.md 为准

# 查看小队与成员
multica squad get <squad-id> --workspace-id $WS
multica squad member list <squad-id> --workspace-id $WS

# 查看 agent
multica agent list --workspace-id $WS --output json
multica agent get <agent-id> --workspace-id $WS

# 角色 md 文件修改后，同步到平台（用文件内容更新 instructions）
multica agent update <agent-id> --workspace-id $WS --instructions "$(cat <role>.md)"

# 新增成员
multica squad member add <squad-id> --workspace-id $WS --member-id <agent-id> --type agent --role member
```

已验证的坑：

1. **`squad member add` 必须显式带 `--workspace-id`**，不带会报 resource not found（即使 squad 是在该工作区刚创建的）。
2. 各命令的 JSON 输出直接可用，但报错时 stdout 可能不是 JSON——脚本里解析前先检查退出码。

## 修改纪律

1. **改角色职责/流程** → 改对应 `<role>.md`，然后用上面的 `agent update` 同步平台；若涉及协作机制（状态机、交接块、路径约定），同步检查 README.md 与其他引用它的角色文件。
2. **改平台实体**（重建 agent、换 runtime、增删成员）→ 改完必须同一 commit 更新 `TEAM.md`。
3. **新增角色** → 三步一次完成：写 `<role>.md`、在 README.md 角色表与工作流图登记、创建平台 agent 并加入小队后写入 TEAM.md 名册。
4. 角色文件的结构保持一致：铁律 → 职责/纪律 → 红旗清单或反理性化表 → 输出模板 → 五态交接块。新角色不要发明新结构。
