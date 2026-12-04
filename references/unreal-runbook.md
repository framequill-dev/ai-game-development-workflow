# Unreal Engine 调用手册

## 通过 Unreal MCP 操作已打开的编辑器

Epic 的官方 Unreal MCP 在 UE 5.8 中已有文档，状态为实验功能。不同版本的默认设置会变，例如 5.8 文档记录自动启动默认关闭，5.9 文档记录默认开启。先核对当前版本的插件、工具集和服务配置，尤其是团队在 Preview 上开发时。[UE 5.8 Unreal MCP](https://dev.epicgames.com/documentation/en-us/unreal-engine/unreal-mcp-in-unreal-editor?application_version=5.8) · [UE 5.9 Unreal MCP](https://dev.epicgames.com/documentation/unreal-engine/unreal-mcp-in-unreal-editor)

1. **确认项目和插件。** 打开目标 `.uproject`。在插件管理中确认 Unreal MCP 和任务需要的工具集已启用，按编辑器提示重启。使用当前版本的设置检查端口和服务状态。常用地址是 `http://127.0.0.1:8000/mcp`，项目自定义端口时以实际配置为准。官方服务默认绑定回环地址且无认证层，按本机编辑工具使用。[Epic 连接与设置](https://dev.epicgames.com/documentation/unreal-engine/unreal-mcp-in-unreal-editor)
2. **连接代理。** 可从编辑器生成客户端配置。控制台命令为 `ModelContextProtocol.GenerateClientConfig ClaudeCode` 或 `ModelContextProtocol.GenerateClientConfig Codex`。从包含客户端配置的目录启动代理。已有 `.codex/config.toml` 时，按客户端格式合并对应 MCP 条目，保留现有配置。支持该功能的版本也可以从 Unreal Assistant 面板连接代理。需要在 Claude Code 使用 Fable 5.2 时，先在 `/model` 检查账号和供应商提供的模型，Anthropic API 的完整模型 ID 是 `claude-fable-5-2`。[Epic 客户端配置](https://dev.epicgames.com/documentation/unreal-engine/unreal-mcp-in-unreal-editor) · [Claude Code MCP](https://code.claude.com/docs/en/mcp) · [Claude Code 模型选择](https://code.claude.com/docs/en/model-config) · [Fable API 型号](https://www.anthropic.com/claude-fable-and-mythos-5-2)
3. **先验证连到哪。** 例如让代理读出项目、当前地图、选中 Actor 和可用工具集。一个工具名能否调用，以当前编辑器的工具发现和参数 schema 为准。多个 Editor 进程时按端口区分，用每次连接返回的实例信息确认项目。[Epic 工具发现与实例信息](https://dev.epicgames.com/documentation/unreal-engine/unreal-mcp-in-unreal-editor)
4. **最小改动走通一遍。** 在可回退的测试地图里用一个获准的工具创建或修改一个对象，读回对象路径和属性值。检查改动范围，保存后重开地图。再进入 PIE 验证实际效果。工具集中可能有 Actor、Blueprint、UMG、材质、Sequencer 等能力，先检查具体项目启用了哪些工具。[Epic Unreal MCP](https://dev.epicgames.com/documentation/unreal-engine/unreal-mcp-in-unreal-editor)

### 什么时候切到 Python、C++ 或 UAT

| 任务 | 入口 | 验收证据 |
| --- | --- | --- |
| 读当前关卡、编辑一个 Actor 或资产 | Unreal MCP 中实际可用的工具集 | 工具结果、对象路径、保存和重开 |
| 批量导入、验证命名、生成数据资产或搭测试图 | Python Editor Script Plugin，必要时 Editor Scripting Utilities | 输入清单、成功与失败项、保存后的资产路径 |
| 交互、UI 状态、输入、计分和存档 | 按项目约定用 Blueprint、C++ 或已有运行时模块 | 编译或 Blueprint 校验，加 PIE 或独立游戏实测 |
| 回归、烘制和平台构建 | Automation 测试、项目构建命令、UAT `BuildCookRun` | 测试名与结果、构建日志、包路径与独立启动证据 |

编辑器 Python 适用于制作和自动化。运行时玩法按项目的 Blueprint 或 C++ 路径实现。重复执行的脚本应识别已经完成的项目，输出变更和失败清单，必要时先在测试目录检查导入。通过编辑器工具处理 `.uasset` 和 `.umap`。[Epic 编辑器 Python](https://dev.epicgames.com/documentation/unreal-engine/scripting-the-unreal-editor-using-python)

### 可复制的命令形状

下面是 Windows 命令模板。使用本机匹配项目版本的编辑器可执行文件、实际 `.uproject` 和项目中已经存在或已审查的脚本。macOS 和 Linux 使用对应的编辑器可执行文件及路径。Python Commandlet 需要启用 Python Editor Script Plugin。脚本处理地图时，显式加载目标地图。[Epic 编辑器 Python 命令行](https://dev.epicgames.com/documentation/unreal-engine/scripting-the-unreal-editor-using-python)

```text
UnrealEditor-Cmd.exe "C:\Game\Example.uproject" -run=pythonscript -script="C:\Game\Tools\audit_assets.py"
```

优先复用项目的 CI 或构建脚本。下面两条分别展示指定测试和 Windows Development 构建的命令形状。用项目中已发现的测试替换 `Project.Smoke`，并按目标平台、地图、配置和插件要求调整打包参数。先检查测试报告和构建日志，再独立启动包并复走核心循环。[Epic Automation 测试](https://dev.epicgames.com/documentation/en-us/unreal-engine/run-automation-tests-in-unreal-engine) · [Epic UAT 构建示例](https://dev.epicgames.com/documentation/en-us/unreal-engine/running-gauntlet-tests-in-unreal-engine)

```text
UnrealEditor-Cmd.exe "C:\Game\Example.uproject" -ExecCmds="Automation RunTest Project.Smoke;Quit"
RunUAT.bat BuildCookRun -project="C:\Game\Example.uproject" -platform=Win64 -configuration=Development -build -cook -stage -pak -package
```

### 常见阻塞

- **代理能写代码，但看不到 UE。** 核对插件、服务、端口、客户端配置所在目录和实际连接的 Editor。能列出元工具时，继续查具体工具集和参数定义。[Epic Unreal MCP 调试](https://dev.epicgames.com/documentation/unreal-engine/unreal-mcp-in-unreal-editor)
- **Python 执行了，地图没变化。** 查是否加载了目标地图、改动的是编辑器对象还是临时运行实例、保存是否成功。关闭再打开，从资产和地图里读回结果。[Epic 编辑器 Python](https://dev.epicgames.com/documentation/unreal-engine/scripting-the-unreal-editor-using-python)
- **PIE 正常，包里失败。** 看实际启动地图、Cook 清单、软引用和目标平台日志。先用最小复现找出第一个错误，再重打包并复走玩家路径。[Epic Project Launcher](https://dev.epicgames.com/documentation/en-us/unreal-engine/using-the-project-launcher-in-unreal-engine)
- **现有团队已经用 Remote Control API。** 在现有、受控的工具层内复用它已暴露的对象属性与函数。该 API 也有自己的插件、端口和设置，按对应版本文档处理。[Epic Remote Control](https://dev.epicgames.com/documentation/unreal-engine/remote-control-quick-start-for-unreal-engine)
