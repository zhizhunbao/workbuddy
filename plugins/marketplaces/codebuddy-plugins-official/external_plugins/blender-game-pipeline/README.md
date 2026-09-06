# Blender 游戏资产管线团

> 面向游戏美术的 Blender 全链路团队：低模拓扑 + UV → PBR 材质 + 烘焙 → 骨骼绑定 + 动画，资产可直接交付 Unity / Unreal / Godot。

## 团队构成（Expert Type: Team）

| 成员 ID | 中文花名 | 职业 | 职责 |
|---------|---------|------|------|
| `blender-game-pipeline-team-lead` | 齐活林 | 交付总监 | 拆单、调度、汇编交付包 |
| `blender-game-pipeline-modeler` | 寇豆码 | 低模建模师 | 拓扑、UV、面数规划 |
| `blender-game-pipeline-texturer` | 严过关 | PBR 材质与灯光师 | 节点编程、烘焙、灯光、贴图导出 |
| `blender-game-pipeline-rigger` | 高见远 | 绑定师与动画师 | 骨骼、蒙皮、动作、FBX 导出 |

主理人是 `team-lead`，负责把用户的"做一个 XX 资产"请求拆成子任务，再分派给三个专精成员，最后汇总成果、生成交付清单。

## 适用场景

- 你已经会 Blender 基础操作，想走通"做出能进游戏引擎的资产"这条管线
- 目标引擎：Unity / Unreal / Godot（导出规范三套都覆盖）
- 资产类型：角色 / 道具 / 场景物件

## 工作流

1. **完整资产交付**：拆单 → 建模师 → 材质师 → 绑定师（仅角色） → 交付包
2. **单环节优化**：直接调对应角色（建模 / 材质 / 绑定），比如"帮我看看这 UV 是否还能压一压"

## 配套 Skill

本专家内置 `blender-pipeline-scripts` Skill，提供 5 个可独立运行的 Python 脚本：
- `topology_check.py` — 拓扑质量检查（非流形、极点、面数）
- `uv_check.py` — UV 拉伸 / 重叠检测
- `bake_all.py` — 批量法线 / AO / 曲率烘焙
- `export_fbx.py` — Unity / UE / Godot 三套预设的 FBX 导出
- `run_pipeline.py` — 一键串联以上 4 个环节

详见 `skills/blender-pipeline-scripts/SKILL.md`。

## 来源

仓库：https://github.com/lilyco-42/blender-game-pipeline-experts

## 许可证

MIT（与上游仓库一致）