# 工具选型与公开案例

## 开发工具按交付目标选

| 工具 | 适合交给它的工作 | 证据或入口 |
| --- | --- | --- |
| Claude Fable 5.2 | 复杂玩法的技术拆解、跨模块诊断、对重要实现做第二遍审查。低复杂度任务用团队已连通的常规模型。 | [Anthropic 发布说明](https://www.anthropic.com/claude-fable-and-mythos-5-2) |
| Claude Code 或 Codex | 在已有仓库里实现和测试。需要改 Unreal 编辑器内的状态时，连接当前 Editor 暴露的工具。 | [Claude Code](https://code.claude.com/docs/en/overview) · [Epic Unreal MCP](https://dev.epicgames.com/documentation/unreal-engine/unreal-mcp-in-unreal-editor) |
| Unreal Engine | 使用现有 UE 工程，或需要高保真 3D 和 Unreal 的编辑链。MCP 面向交互式编辑，Python 适合重复任务，UAT 负责构建。 | [Epic 编辑器自动化](https://dev.epicgames.com/documentation/unreal-engine/scripting-and-automating-the-unreal-editor) · [Epic UAT](https://dev.epicgames.com/documentation/unreal-engine/resources-for-scaling-your-unreal-engine-team) |
| Unity | 沿用 C#、Prefab 和现有发行链。使用项目锁定的 Editor，借助 `-batchmode` 与项目的 `-executeMethod` 入口跑构建。 | [Unity Editor 命令行](https://docs.unity.com/en-us/engine/6000.0/manual/unity-editor/command-line-arguments/editor) |
| Godot | 用 GDScript 或现有 Godot 代码快速验证玩法。配置所需的导出预设和模板后，可用 `--headless` 与 `--export-release` 自动导出。 | [Godot 命令行](https://docs.godotengine.org/en/stable/tutorials/editor/command_line_tutorial.html) |
| Phaser 与 Playwright | 2D 浏览器原型用 Phaser 做输入和玩法。Playwright 可用在端到端验证和截图。 | [Phaser](https://docs.phaser.io/) · [Playwright](https://playwright.dev/docs/trace-viewer) |
| Tripo 与 Blender | 根据参考图做候选网格，通过支持的 FBX 或 GLB 形式交给管线。用 Blender 或已有 DCC 修枢轴、比例、拓扑和材质，再导入试跑。 | [Tripo 导出](https://www.tripo3d.ai/product-doc/export-and-integration/export-dcc) · [Blender glTF](https://docs.blender.org/manual/en/4.0/addons/import_export/scene_gltf2.html) |

## 素材怎么接进游戏

- **概念和 2D。** 先用现有参考或图像生成工具确定形状语言、色板和比例。实际进引擎时按透明度、尺寸、切分、压缩和可读性验收。把宣传图、参考图、游戏内可交互道具分别按用途处理。
- **3D。** 给每个首批资产写用途、尺寸、枢轴位置、碰撞形状、材质槽和目标预算。导入后看阴影、光照、碰撞和重导入，角色额外看蒙皮与动画。资产有来源或授权条件时，跟随项目记录一起保存。
- **音频。** 先用许可清楚的样本做点击、交互、成功和失败反馈。进引擎后测循环、音量与触发时机。用户要求生成或使用外部音频时，再按用途选服务。
- **联网工具与成本。** 每个模型、素材服务和云机器都有自己的账号权限、限额与收费。在用户允许的素材范围和预算内操作。前两个里程碑优先验证玩法是否成立、资产是否能正确导入和构建是否能运行。

## 一个公开的高投入案例

创作者 Stefan 自述，他用 Claude Fable 5.2 协调 Unreal Engine 5.9 项目，把部分任务交给 Opus，并让 Codex 做复核。编辑器操作用到 Python，素材流程包含 Higgsfield MCP 和 Tripo。人负责试玩、标注截图和指明下一轮改动。创作者按多个节点保留了 Windows 构建。这是一次高投入实验的自述，能借鉴的是分阶段留可玩包、让人试玩并按证据返修。[创作者的项目复盘](https://www.reddit.com/r/TopologyAI/comments/1y6w6mj/i_gave_fable_52_10_billion_tokens_to_build_an/)
