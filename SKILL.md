---
name: ai-game-development-workflow
description: Plan, build, or review an AI-assisted game prototype or vertical slice. Use for AI 游戏制作工作流, Claude Fable 5.2 with Unreal Engine or Unreal MCP, choosing a game engine and asset tools, integrating generated assets, playtesting, and producing a playable build.
---

# AI 游戏制作工作流

## 先分清模型、开发工具和引擎

- **模型**处理设计、代码和诊断。Claude Fable 5.2 可以用来拆复杂玩法、查跨系统 Bug 或审阅架构。常规改动用当前已经连上项目的编码代理，按任务和预算选模型。[Anthropic 模型发布说明](https://www.anthropic.com/claude-fable-and-mythos-5-2)
- **编码代理**读仓库、改源码、运行项目命令，也可以通过 MCP 调用编辑器已开放的工具。Claude Code 和 Codex 都能作为 Unreal MCP 的客户端，实际能力取决于当前安装、权限和工具集。[Claude Code MCP](https://code.claude.com/docs/en/mcp) · [Epic Unreal MCP](https://dev.epicgames.com/documentation/unreal-engine/unreal-mcp-in-unreal-editor)
- **引擎**负责运行玩法、编辑关卡、处理资产和生成构建。UE 的常用搭配是 **Unreal MCP** 操作已打开的编辑器，**编辑器 Python** 跑可重复的资产与关卡操作，**Blueprint/C++** 实现运行时逻辑，**Automation 与 UAT** 验证、打包。[Epic 编辑器 Python](https://dev.epicgames.com/documentation/unreal-engine/scripting-the-unreal-editor-using-python) · [Epic 自动化与构建](https://dev.epicgames.com/documentation/unreal-engine/resources-for-scaling-your-unreal-engine-team)

## 确定本轮范围

先从项目文件、团队约定和现有命令核实引擎版本、目标平台、可运行的起点和已有资产。继承现有引擎和构建入口。新项目以交付平台、核心玩法、视觉要求和团队经验选型。用一句话写出玩家反复做的动作，再明确成功、失败、重开的条件和本轮可验收的现象。调研请求给工具、接入方式和限制。实现请求在可用的项目环境里完成修改，并用实际运行结果验收。

| 目标 | 优先评估 | 先验证什么 |
| --- | --- | --- |
| 2D 浏览器原型、发链接试玩 | Phaser 或项目现有 Web 框架 | 浏览器加载、输入、核心循环和重新开始 |
| 独立 2D 或适度规模的 3D | Godot | 目标平台导出、输入和场景切换 |
| 已有 C# 工程或 Unity 资产链 | Unity | 项目指定 Editor 版本、测试和目标平台构建 |
| 高保真 3D、现有 UE 资产或复杂场景 | Unreal Engine | 目标设备、第一张地图、PIE 和独立运行 |

## 从灰盒做到可交付构建

1. **先打通核心循环。** 优先提交可玩的小切片，例如一张测试图、一种主要交互和一条结束路径。用引擎已有的占位物件验证操作反馈，同时能走通成功、失败和重开。
2. **把修改走回项目的正常入口。** 用现有源码、Blueprint、场景或编辑器工具实现。在投入批量操作前，先验证一个样本和它的生效范围。UE 的二进制资产通过引擎工具修改并验证保存和重开。对会修改同一关卡或同一资产的编辑操作按顺序执行。
3. **先跑通一件资产。** 用参考图补齐造型方向。需要外部 3D 资产时可评估 Tripo，再在 Blender 或现有 DCC 里验收。先导入一件代表性资产，检查尺寸、轴向、枢轴、碰撞、材质与项目预算。角色额外校验骨架和动画。把导入参数留给下一批复用。[Tripo 导出与引擎集成](https://www.tripo3d.ai/product-doc/export-and-integration/export-dcc)
4. **验证操作和构建。** 用固定地图、出生点和输入路径检查玩法。先做快速回归，再按目标平台产出可试玩包并重新启动。UE 里分开记录 PIE、Automation 和打包后的实测。保存版本、构建路径、必要日志和一个能说明玩法的截图或短录屏。
5. **按试玩记录迭代。** 把问题写成触发步骤、预期、实测和影响范围，修后重跑这条路径。对批量生成、长时间云算或大范围编辑，沿用用户给的成本和权限边界，并用可独立评审的里程碑控制范围。

## 按任务读取参考

- 要接入 Unreal MCP、写编辑器 Python 或跑 UE 构建时，读 [Unreal 调用手册](references/unreal-runbook.md)。
- 要比较引擎、选素材工具或了解公开案例时，读 [工具选型与公开案例](references/tool-selection.md)。
- 要把一个玩法推进成可玩切片时，读 [灯塔检修原型示例](references/playable-slice.md)。
