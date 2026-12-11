# AI 游戏制作工作流

用 Claude Fable 5.2、Unreal MCP 和引擎自带工具，把游戏想法推进到能试玩、能构建的版本。本仓库包含可安装的 Skill、UE 调用手册、工具选型对照和一个原创玩法示例。

## 快速上手：灯塔检修

按下方「安装」启用 Skill 后，把下面这段发给 Codex。已有 Unreal 项目时，附上项目路径、UE 版本和目标平台。还没有项目的话，先让 Codex 给出灰盒方案和验收清单，不需要先做美术资产。

> $ai-game-development-workflow 我想做一关「灯塔检修」：玩家控制检修机器人，在倒计时结束前找齐两块电池并插进灯塔。首轮只用一张测试地图和占位方块。请把这个想法拆成灰盒任务和试玩步骤；如果已有可用的 Unreal 项目，先核对环境，再在测试地图里实现。

首轮试玩只验收三件事：

- **成功**：插入两块电池后，灯塔亮起，计时停止。
- **失败**：时间归零且未集齐两块电池时，进入失败状态。
- **重开**：重新开始后，计时、电池和插槽都回到初始状态。

完整的制作轮次和边界情况见[灯塔检修原型](references/playable-slice.md)。这是工作流示例，不是可直接下载运行的游戏。

## 阅读

- [Skill 正文](SKILL.md) 从模型和引擎选型，到灰盒、资产导入、试玩和打包。
- [Unreal 调用手册](references/unreal-runbook.md) 包含 Unreal MCP、编辑器 Python、Automation 和 UAT。
- [工具选型与公开案例](references/tool-selection.md) 比较 Unreal、Unity、Godot 和 Phaser，并整理素材工具。
- [灯塔检修原型](references/playable-slice.md) 从一张灰盒地图拆到第一份可试玩构建。

## 安装

把仓库内容放到 `~/.codex/skills/ai-game-development-workflow/`，确认该目录下直接有 `SKILL.md`。在 Codex 输入 `$ai-game-development-workflow`，附上现有工程或游戏想法。已经有工程时，注明引擎版本、目标平台和本轮想验证的玩法。
