# AI 游戏制作工作流

用 Claude Fable 5.2、Unreal MCP 和引擎自带工具，把游戏想法推进到能试玩、能构建的版本。本仓库包含可安装的 Skill、UE 调用手册、工具选型对照和一个原创玩法示例。

## 阅读

- [Skill 正文](SKILL.md) 从模型和引擎选型，到灰盒、资产导入、试玩和打包。
- [Unreal 调用手册](references/unreal-runbook.md) 包含 Unreal MCP、编辑器 Python、Automation 和 UAT。
- [工具选型与公开案例](references/tool-selection.md) 比较 Unreal、Unity、Godot 和 Phaser，并整理素材工具。
- [灯塔检修原型](references/playable-slice.md) 从一张灰盒地图拆到第一份可试玩构建。

## 安装

把仓库内容放到 `~/.codex/skills/ai-game-development-workflow/`，确认该目录下直接有 `SKILL.md`。在 Codex 输入 `$ai-game-development-workflow`，附上现有工程或游戏想法。已经有工程时，注明引擎版本、目标平台和本轮想验证的玩法。
