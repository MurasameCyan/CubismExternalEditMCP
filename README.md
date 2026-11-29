# Cubism External Edit MCP

[![Cubism Editor](https://img.shields.io/badge/Cubism%20Editor-5.4%20Alpha-ff69b4)](https://www.live2d.com/cubism/download/editor/)
[![Python](https://img.shields.io/badge/python-%3E%3D3.10-blue)](https://www.python.org/)
[![MCP](https://img.shields.io/badge/MCP-1.0-8A2BE2)](https://modelcontextprotocol.io/)
[![PyPI](https://img.shields.io/pypi/v/cubism-mcp)](https://pypi.org/project/cubism-mcp/)

[![License](https://img.shields.io/badge/license-MIT-green)](LICENSE)
[![GitHub stars](https://img.shields.io/github/stars/nana7chi/CubismExternalEditMCP?style=flat)](https://github.com/nana7chi/CubismExternalEditMCP/stargazers)
[![GitHub last commit](https://img.shields.io/github/last-commit/nana7chi/CubismExternalEditMCP)](https://github.com/nana7chi/CubismExternalEditMCP/commits)

[中文](README.md) | [English](i18n/README_EN.md) | [日本語](i18n/README_JA.md) | [한국어](i18n/README_KO.md)

将 Live2D Cubism Editor 的外部应用集成 API 封装为 **MCP (Model Context Protocol)** 工具，让 AI Agent 通过自然语言操控 Cubism Editor 进行建模操作。

> 官方下载及参考文档：https://creatorsforum.live2d.com/t/topic/3938

## 架构

```mermaid
graph TD
    AI["AI Agent"]
    MCP["cubism_mcp.py<br/>MCP Server, 45 Tools"]
    Editor["Cubism Editor 5.4 Alpha<br/>外部应用集成 API"]

    AI -->|"stdio (MCP Protocol)"| MCP
    MCP -->|"WebSocket (ws://localhost:22033)"| Editor
```

## 功能特性

- **读写操作** — 读取/写入模型参数值、查看文档列表、获取编辑模式（适用 Editor 4.x+）
- **完整模型查询** — 参数结构、部件结构、变形器结构、单个对象详情（需 5.4 Alpha）
- **编辑操作** — 增删改查参数/部件/变形器/ArtMesh/Glue，自动事务包裹（需 5.4 Alpha）
- **批量编辑** — 同一事务内执行多个操作，任一失败自动回滚
- **权限分级** — 读写需 Allow 授权，编辑需 Edit 授权
- **自动重连** — Editor 重启后自动重连，3 秒间隔
- **Token 持久化** — 认证令牌缓存到 `~/.cubism-mcp/token.txt`，避免重复授权

## 环境要求

| 组件 | 版本 |
|------|------|
| Python | ≥ 3.10 |
| Cubism Editor | 5.4 Alpha（有效期随构建变化，以所安装版本的官方说明为准） |
| 操作系统 | Windows / macOS |

## 使用流程

### 快速开始

**复制以下提示词发给你的 AI Agent**：

> 根据 https://github.com/MurasameCyan/CubismExternalEditMCP/blob/master/README.md 完成 cubism-mcp 的安装和配置。如果电脑上还没有 `uv`，请先帮我安装。配置完成后告诉我是否就绪。


### 第一步：安装 uv（仅一次）

`uv` 是一个极小的 Python 包管理器，用于自动安装和运行本 MCP。安装后无需再管 Python 环境。

**macOS**（终端粘贴运行）：
```bash
curl -LsSf https://astral.sh/uv/install.sh | sh
```

**Windows**（PowerShell 粘贴运行）：
```powershell
powershell -ExecutionPolicy ByPass -c "irm https://astral.sh/uv/install.ps1 | iex"
```

安装完成后**重启终端**，输入 `uv --version` 能看到版本号即成功。

### 第二步：在 AI Agent 中配置 MCP

> 支持 `ClaudeCode`, `Codex`, `Workbuddy` 等各种支持MCP的客户端

> 第一次启动会自动下载依赖包，耗时约 1–2 分钟，之后秒启。

#### 方式一：PyPI 安装（推荐）

```json
{
  "mcpServers": {
    "cubism-mcp": {
      "type": "stdio",
      "command": "uvx",
      "args": ["cubism-mcp"],
      "description": "Cubism Editor MCP",
      "env": { "NO_PROXY": "localhost,127.0.0.1" }
    }
  }
}
```

#### 国内镜像源配置

如果 PyPI 官方源下载慢，可使用国内镜像（清华/阿里云/腾讯云等均可用）：

```json
{
  "mcpServers": {
    "cubism-mcp": {
      "type": "stdio",
      "command": "uvx",
      "args": ["--index-url", "https://pypi.tuna.tsinghua.edu.cn/simple", "cubism-mcp"],
      "description": "Cubism Editor MCP",
      "env": { "NO_PROXY": "localhost,127.0.0.1" }
    }
  }
}
```

> 也可替换为阿里云 `https://mirrors.aliyun.com/pypi/simple` 或腾讯云 `https://mirrors.cloud.tencent.com/pypi/simple`。

#### 方式二：uvx 在线运行（GitHub 源）

```json
{
  "mcpServers": {
    "cubism-mcp": {
      "type": "stdio",
      "command": "uvx",
      "args": ["--from", "git+https://github.com/nana7chi/CubismExternalEditMCP.git", "cubism-mcp"],
      "description": "Cubism Editor MCP",
      "env": { "NO_PROXY": "localhost,127.0.0.1" }
    }
  }
}
```

#### 方式三：本地克隆运行

1. 克隆源码到本地(或下载ZIP并解压)

```bash
git clone https://github.com/nana7chi/CubismExternalEditMCP.git
```

2. 添加以下MCP配置（修改 `cwd` 为实际路径）：

```json
{
  "mcpServers": {
    "cubism-mcp": {
      "type": "stdio",
      "command": "python",
      "args": ["cubism_mcp.py"],
      "cwd": "J:/修改为实际路径/CubismExternalEditMCP",
      "description": "Cubism Editor MCP",
      "env": { "NO_PROXY": "localhost,127.0.0.1" }
    }
  }
}
```

### 第三步：在 Cubism Editor 中开启外部集成

1. 启动 Cubism Editor 5.4 Alpha，打开一个模型
2. 菜单「**文件**」→「**外部应用程序集成的设置**」
3. 确认端口为 `22033`，打开「**使用**」开关
4. 弹出授权对话框，找到 `cubism-mcp`，**勾选 Allow 和 Edit**，点 OK
> 如果没看到弹窗，检查 Editor 右下角是否有闪烁的外部应用图标，点击即可打开对话框。

![外部应用程序集成的设置](外部应用程序集成的设置.png)


### 第四步：开始使用

在 AI Agent 中用自然语言操控 Editor，例如：

```
"列出当前模型的参数结构"
"查看部件层级"
"把眉毛部件的标签色改成蓝色"
"新建参数 ParamsTest，ID 为 ParamTest，范围 0-1，默认 0.5"
"批量添加 3 个关键帧到 ParamAngleX"
```

> **注意**：每次重启 Cubism Editor 后，都需要重新开启「外部应用集成」开关并勾选 Allow + Edit 权限。

## 可用工具

### 诊断

| 工具 | 说明 |
|------|------|
| `cubism_status` | 检查连接状态、注册状态、Allow/Edit 授权 |

### 读写操作

| 工具 | 参数 | 说明 |
|------|------|------|
| `cubism_get_model_uid` | — | 获取当前打开模型的 UID |
| `cubism_get_documents` | — | 列出所有打开的文档（建模/物理/动画） |
| `cubism_get_document` | `document_uid` | 按 UID 获取单个文档详情 |
| `cubism_get_current_edit_mode` | — | 获取编辑模式（Physics/Modeling/Animation/…） |
| `cubism_get_parameter_values` | `model_uid`, `ids?` | 读取模型参数当前值 |
| `cubism_set_parameter_values` | `model_uid`, `parameters[]` | 写入参数值（无需编辑事务） |
| `cubism_clear_parameter_values` | `model_uid` | 清除 SetParameterValues 的临时缓存 |
| `cubism_get_parameters` | `model_uid` | 参数元信息（名称/范围/Keyform/类型） |
| `cubism_get_parameter_groups` | `model_uid` | 参数组列表 |

### 查询结构（5.4 Alpha 新增）

| 工具 | 参数 | 说明 |
|------|------|------|
| `cubism_get_parameter_structure` | `model_uid` | 参数完整结构树（组+参数层级） |
| `cubism_get_part_structure` | `model_uid` | 部件结构树（ArtMesh/Deformer/Part/Glue） |
| `cubism_get_deformer_structure` | `model_uid` | 变形器结构树 |
| `cubism_get_object` | `model_uid`, `id` | 获取指定对象详情 |
| `cubism_get_selected` | `model_uid` | 获取当前选中的对象列表 |
| `cubism_get_parameter_keys` | `model_uid`, `object_id` | 获取对象的关键帧绑定关系 |
| `cubism_get_objects_by_parameter_keys` | `model_uid`, `parameter_id`, `key_value` | 按参数关键帧反查关联对象 |

### 编辑操作（5.4 Alpha 新增）

每个编辑 Action 均有独立 Tool（带完整类型签名和参数校验），同时保留 `cubism_edit` / `cubism_edit_batch` 用于批量操作。

#### 参数编辑

| Tool | Action | 说明 |
|------|--------|------|
| `cubism_add_parameter` | AddParameter | 添加参数 |
| `cubism_edit_parameter` | EditParameter | 编辑参数属性 |
| `cubism_delete_parameter` | DeleteParameter | 删除参数 |
| `cubism_add_parameter_group` | AddParameterGroup | 添加参数组 |
| `cubism_edit_parameter_group` | EditParameterGroup | 编辑参数组属性 |
| `cubism_delete_parameter_group` | DeleteParameterGroup | 删除参数组 |
| `cubism_move_parameter` | MoveParameter | 移动参数到指定组 |
| `cubism_move_parameter_group` | MoveParameterGroup | 调整参数组顺序 |

#### 关键帧编辑

| Tool | Action | 说明 |
|------|--------|------|
| `cubism_add_parameter_key` | AddParameterKey | 添加关键帧 |
| `cubism_delete_parameter_key` | DeleteParameterKey | 删除关键帧 |
| `cubism_move_parameter_key` | MoveParameterKey | 移动关键帧位置 |

#### 部件编辑

| Tool | Action | 说明 |
|------|--------|------|
| `cubism_add_part` | AddPart | 添加部件 |
| `cubism_edit_part` | EditPart | 编辑部件属性 |
| `cubism_edit_artmesh` | EditArtMesh | 编辑 ArtMesh 属性 |
| `cubism_edit_glue` | EditGlue | 编辑 Glue 属性 |
| `cubism_delete_object` | DeleteObject | 删除对象 |
| `cubism_move_object_on_parts_palette` | MoveObjectOnPartsPalette | 移动对象在部件面板的位置 |

#### 变形器编辑

| Tool | Action | 说明 |
|------|--------|------|
| `cubism_add_warp_deformer` | AddWarpDeformer | 添加弯曲变形器 |
| `cubism_add_rotation_deformer` | AddRotationDeformer | 添加旋转变形器 |
| `cubism_edit_warp_deformer` | EditWarpDeformer | 编辑弯曲变形器属性 |
| `cubism_edit_rotation_deformer` | EditRotationDeformer | 编辑旋转变形器属性 |

#### 选择操作

| Tool | 说明 |
|------|------|
| `cubism_add_selected_objects` | 编程式选中对象 |
| `cubism_clear_selected_objects` | 清除所有选中 |

#### 通用

| Tool | 参数 | 说明 |
|------|------|------|
| `cubism_edit` | `action`, `params` | 通用编辑入口（向后兼容） |
| `cubism_edit_batch` | `actions[]` | 批量编辑（单事务，失败回滚） |

## 原生桥接（可选安装）

官方外部集成 API 只覆盖有限操作（例如旋转变形器的枢轴位置仅可读取、无法写入）。需要扩展原生编辑能力时，可安装可选的桥接组件 `cubism_bridge.dll`：

安装并重启 Editor 后，本 MCP 新增以下工具：

| 工具 | 说明 |
|------|------|
| `cubism_bridge_status` | 检查桥接是否已安装并连接 |
| `cubism_bridge_ops` | 列出桥接注册的原生操作 |
| `cubism_bridge_invoke` | 执行指定原生操作（操作白名单由桥接注册表决定） |

> 未安装桥接时，这三个工具返回 `BridgeNotInstalled` 与安装指引，其余工具不受影响。

MCP 初始化及仅调用桥接工具不会主动连接官方外部集成 WebSocket。官方 API 工具在首次调用时按需建立连接并等待注册；因此桥接诊断不会仅因启动 MCP 就触发另一个 Editor 的授权弹窗。

**CubismBridge 0.7.3 注册 75 个原生操作，MCP 工具总数仍为 45 个**。保留下述既有能力，新增随机姿势设置的具名参数读写，修复对象选择后的参数缓存，并整合 0.7.2 发布后的限定回放与命令参数修复。

- 物理导入和全局修改支持原生撤销 / 重做；CMO3 保存设置组与 FPS，重力 / 风需通过 physics3 JSON 保存。
- 动画支持四种原生目标及 CAN3 保存重开；`editor.document.save` 可指定 `path`，未命名文档必须提供路径。模型 / 动画写入失败返回错误，不弹重试框。
- 分层 PSD 支持原始素材与当前姿势；CMOX、SDK2/SDK3 模型数据可导出真实模型资产。纹理集支持创建、撤销 / 重做和保存重开，采用原生初始布局，不是优化排版。
- 动画支持模型轨道、显式轨道名持久化、数值参数关键帧与插值、帧 / 场景设置及形状动画入口。MOV/MP4/WebM 已验证编码和解码，当前无音轨；输出保持已有场景布局，不自动居中模型。
- 工作区切换、面板显隐、工具切换及画布 / 时间线设置提供固定原生入口。失败隔离与模式保护不等于全部面板字段均可写。
- `editor.command.invoke` 支持类型化参数与 `IDocument` 自动注入；疑似弹窗命令默认拒绝，需显式 `allowDialog=true`，删除 / 退出等危险命令另需 `confirm=true`。手动菜单操作不受影响。
- `cubism_bridge_invoke` 等待原生结果最多 190 秒，以覆盖桥接最长 180 秒的操作上限；启动探测和状态查询仍使用各自短等待。更新 Python 适配层后需重启 MCP 服务使其生效。
- **OMP 用户还需配置外层接收期限**：在 `~/.omp/agent/mcp.json` 的 `mcpServers["cubism-mcp"]` 服务对象内加入 `"timeout": 240000`（毫秒，不是 `env` 字段），然后在没有进行中的 MCP 请求时执行 `/mcp reload` 或重启 OMP 客户端。无需重启 Editor。OMP 默认 30000ms 会先于适配器超时；已有连接不会随文件修改自动更新。启动 OMP 时的 `OMP_MCP_TIMEOUT_MS` 环境变量优先于服务配置，若设置过也需核对。其他客户端也须检查工具调用期限，不能只调整启动期限；超时后仍禁止自动重放。
- 请求发送后若连接断开或响应超时，返回 `BridgeOutcomeUnknown`，不换端口重发。此时操作可能已生效或仍在执行；先查询编辑器状态，再决定是否重新操作。
- 原生响应读取上限为 64 MiB，支持物理逐帧等超过 64 KiB 的结果；响应超限或无法解析也返回 `BridgeOutcomeUnknown` 且不重放。调用方仍须检查实际状态，不能把传输失败当作未执行。
- 可见性、层级选择与 Solo 已补行为验收；`command_loadVisibleMap` 交换两套可见性而不增加撤销项，`command_solo` 固定开启时的目标、退出清除临时锁。空映射 / 空选择等条件可能触发原生警告，命令静态分类不保证每种输入都无弹窗。

操作清单用 `cubism_bridge_ops` 查询。**已注册不等于全部原生操作已验证**；冻结的 345 个历史命令名称中，274 个具备限定场景证据，71 个仍未获通过证据。这不是全部输入或完整 Editor 覆盖；库存外的随机姿势设置入口和专用接口不重复计数。Solo 颜色 / 透明度四组合已验证实际画布；普通模型导出不包含这种视图隔离效果。关闭重开模型会复位 Solo 及其选项。

### 0.7.3 修复与限制

- **随机姿势设置**：通过 `editor.command.invoke` 显式调用原名 `commnad_openRandomPoseSetting`，并设置 `allowDialog=true`。`editor.randomPose.get` 读取已打开窗口；`editor.randomPose.setParameters` 接受准确 `modelUid` 和非空 `parameters: {"参数ID": true/false}`，整批预检后驱动原控件。省略参数保持，同值不触发回调；播放、录制、编辑或模态状态拒绝写入。原生修改标脏但没有 Undo，恢复原值仍可能 dirty；不播放、不保存，异常可能部分生效，禁止自动重放。设置持久化与播放未获验证。
- **选择缓存**：`editor.selection.set` 返回前同步刷新原参数面板缓存，不增加历史或标脏。已验证空、单、多对象及多关键形状窗口真实非空选键的 Cancel；不代表 Apply 数值、保存重开或完整作者图等价。模态窗口仍需正常处理，超时后不得重发菜单命令。
- **累计修复**：整合普通 Main 的 Morph、扩展插值、融合形状、画笔、参数设置、碰撞检测网格、自动网格、胶水及自动摇摆的限定历史／修改时钟修复，以及场景淡入淡出和口型同步回放补充；包含文件打开、文档关闭、语言切换与查看器命令参数适配。仅适用于对应桥入口与已验证场景，不修改手工菜单、既有历史或原生生成算法，也不保证全部回放异常恢复。
- **连接隔离**：MCP 启动不预连官方 WebSocket；官方 API 首次调用时按需连接。默认桥接仍使用带令牌的本机 TCP。高级隔离宿主可显式使用 `CUBISM_BRIDGE_PIPE` 和 `CUBISM_BRIDGE_DIR` 启用 Windows 命名管道；需自行提供受限 ACL／PID 校验的宿主，发布包不包含隔离宿主或 relay，不能把此入口当作即装即用的沙箱。
- 适配范围仍是 Windows / Cubism Editor 5.4.00 alpha2。既有受限验证不等于任意模型、全部生成结果、全部原生回放或未来版本通过；旧 partial 和未验证项不因发布而升级为通过。

### 0.7.2 修复与限制

修复只作用于桥接发起的原生入口，不修改 `Live2D_Cubism.jar`、手工菜单处理器或既有历史；0.7.1 的能力继续保留。升级前，不能在旧版上依赖以下历史与保存提示修复。

- **截图转网格**：`command_screenShotToArtMesh` 将原生截图 / 网格生成涉及的参考图部件、网格、ModelImage 和必要资源变化合并为一条 Main 历史，撤销恢复输入与 UV 并移除新部件，或恢复原部件可见性。先用 `command_screenShot` 建立当前视图快照；没有快照时保留原生提示，不生成对象、不破坏旧 redo。
- **控制点角点**：`command_setControllerPointAsCorner` 将角点切换与重绑定纳入一条 Main 历史并置脏；撤销 / 重做恢复点、曲线、绑定及拓扑观察关系。需要真实控制点选集，对象选择或 ArtPath 点引用不能替代；空控制点选择不增历史、不破坏旧 redo。本版没有新增公开控制点选取工具。
- **统计窗口重开**：`command_modelingStatistics` 只在窗口实际显示、自动更新已勾选且原生更新线程缺失 / 停止时重启原生更新器，不抢焦点、不新建定时器。已有线程、手动模式和关闭后的停止状态保持。
- **画布设置取消**：`command_modelSetting` 编辑画布宽 / 高与九宫格锚点，不是模型名称 / ID。正常取消且文档、模式、画布、背景、全部历史条目 / 位置未变时，恢复调用前编辑时钟；既有 dirty 与旧 redo 保持，确认路径仍使用原生逻辑。
- **轨道标签删除**：`command_removeLabelsOnSelectedTracks` 为普通 SceneView 补一条原场景历史，保存标签真正引用、七字段、参数顺序和 raw GUID 引用顺序。保存后撤销 / 重做更新原场景修改时钟，真正关闭会提示保存。单 holder 空选仍按原生规则隐式删除；多 holder 空选显示原生提示，重复删除不改历史；仅有 raw GUID 也算修改。
- **MotionSync 设置回放**：`command_showMotionSyncSettingDialog` 保留窗口的独立局部历史；只有实际改变原 SourceSet 持久内容的成功撤销 / 重做才更新原文档时钟。纯选项选择、空历史和 unchanged 通知不置脏，Main 历史 / 旧 redo 不变。隐藏窗口保留原 owner 绑定，真正销毁后移除本桥监听器，重复打开不重复注册。
- **形状动画键**：`command_createFormAnimationKey` 在活动 FA 中保留原生加键，并为关联 Scene 的本次历史组补修改时钟及成功回放监听。键保存在所属 CAN3，不是 CMO3 参数关键形状或普通参数曲线；保存后双向回放和实际关闭保存提示已验证。
- **从声音创建场景**：`command_createSceneFromSounds` 保留原生选择框、场景 / 轨道生成和来源 Scene 的历史归属，成功撤销 / 重做仅更新原 owner 时钟。链接 CMO3 必须已持久化真实 LIPSYNC 分组，内存设置或只保存 CAN3 不能替代。撤销恢复生成场景属性 / 曲线，**不删除新场景登记**；须回到来源场景使用公共撤销 / 重做，生成场景不持有该历史。
- **MotionSync 声音烘焙**：`command_BakeMotionSync` 保持一次原生烘焙，只给本次原 Scene / FormAnimationSet 匹配的新历史组补成功回放时钟，不改曲线算法、全局撤销或保存时刻。单个有效 CRI / Shape 源、六音素和 0.5 秒 WAV，在“不生成拟合曲线 / 调整轨道长度”组合下，14 个完整键、全部曲线和 6,120 个数值结果与事前独立 SDK / 控制点预期一致；保存后双向回放、实际保存提示取消和独立新 JVM 三态读回已验证。取消 / 关闭窗口保留旧 redo，但原生会保存选项 / 列宽并保留临时 source map，不是零副作用。
- **场景切换参数**：`editor.documents.list` 的动画 `scenes[]` 增加 `sceneId`。`command_switchSceneViewContext(Map)` 只接受单键 `{"sceneId":"<SCENE_GUID>"}`，值必须来自刚查询的场景；缺键、额外键、非字符串、未知或重复 GUID 按 `NoSuchMethodException` 拒绝，不修改调用者 Map、不加载磁盘、不回退当前场景。保留原生“新建 view / instance 并替换旧 Tab”的行为，不是激活已有目标 view。

先查询场景，再将 `<SCENE_GUID>` 替换为目标条目的 `scenes[].sceneId`；每个 JSON 均是一次 `cubism_bridge_invoke` 的参数：

```json
{"op":"editor.documents.list","args":{}}
```

```json
{"op":"editor.command.invoke","args":{"name":"command_switchSceneViewContext","args":[{"sceneId":"<SCENE_GUID>"}]}}
```

- 场景切换只验证普通、停止播放、同一 CAN3 的场景及已测 Tab 布局；保留帧 / 姿态、相机和作者数据，保存重开进入正确当前场景。相机经原生 float 重建，不保证逐位相等或相机 / 帧序列化。跨动画且旧文件只剩最后一个 view 时可能进入关闭 / 保存 / 取消流程，此路径、FA 和播放中切换未验。
- 标签、MotionSync 设置、形状键、声音创建及烘焙已验证保存后双向 dirty、实际保存提示取消及独立 JVM 持久化。非当前 owner 的原生 manager 作用域已单独验证标签、MotionSync 设置、声音创建和烘焙，不外推至形状键，也不是新增公共定向回放 API。截图、角点和标签另有中途 / 提交失败及旧 redo 恢复证据，不外推所有原生回放异常补偿。
- 声音创建仅验证单模型 / 单 WAV；烘焙不外推非恒定语音、生成拟合曲线、任意多源 / 坏媒体。未验证活跃录音 / 播放及正在播放的 Clip / audio line 释放。所有结果来自隔离模型副本，不能当作任意模型、全部输入、手工菜单或未来 Editor 版本保证；正常撤销仍可能保持 dirty，应核对后显式保存，不强清时钟或历史。

### 0.7.1 修复与限制

0.7.1 通过既有 `editor.command.invoke` 桥入口引入以下修复，0.7.2 继续保留，不新增原生操作或 MCP 工具：

- **图集生成原图**：`command_generateRawImageFromTextureAtlas` 保留原生栅格化算法；要求网格已引用锁定图集，无合格图集时在编辑前拒绝。撤销 / 重做完整恢复原图包装、图像组 / ModelImage、全部输入、图集成员 / 锁 / 缓存及 UV；中途或提交失败恢复原历史、redo 和时钟，并保留真实异常原因。已验证跨图集更新撤销、失败恢复及新 JVM 保存重开。
- **预览的语义 UV 恢复**：`command_previewReductionRatio` 已验证 1→2→4→8→1，源数据、UV 和历史保持且 `dirty=false`。仅此命令可将 ModelImage 缓存分辨率变化视为等价；仍核对源图、尺寸、滤镜、层表、作者矩阵和几何，不把该例外用于真实图集布局变化。
- **网格完成与原生图集窗口**：网格完成路径（含 `command_endMeshEditor`）统一保护 UV；已验证 reset / connect / axis / paste、startOrEnd(true/false) 的工作 / Main 撤销重做及保存重开。原生图集窗口另外验证了创建、两级取消、尺寸变化、工作 / Main 历史和与专用 update 的交叉撤销；真实尺寸 / 布局变化仍应改变必要 UV，撤销恢复原采样关系，不强留旧 UV。
- **完整轮廓拟合**：零参数 `command_fitArtMeshContour` 使用原生 alpha 命中的完整四邻边界，包含全部连通块与内孔；按画布欧氏距离选择最近整数样本，同距按行优先。保留原生父级投影，仅改当前关键形状选中点的位置，不解绑父级或改写其他形状 / 样式 / 绑定；无变化不增加历史。已验证撤销 / 重做、失败恢复和新 JVM 重开。
- **主画布双栏**：仅为 `command_divMainCanvas(Map)` 的具名键 `SGSplitLayoutSplitMode` 将字符串转换为原生枚举，不修改调用者 Map 或其他命令的 Map 语义。缺键、null、非字符串、未知枚举或缺少原生类返回 `NoSuchMethodException`，不执行命令。仅 `DOUBLE_H` 已验证画布区域 1→2，模型数据、引用、历史及 `dirty=false` 保持；`SINGLE` 曾返回成功但区域数未减少，不能作为重置保证，其他布局未验。

通过 `cubism_bridge_invoke` 请求已验证的双栏布局：

```json
{"op":"editor.command.invoke","args":{"name":"command_divMainCanvas","args":[{"SGSplitLayoutSplitMode":"DOUBLE_H"}]}}
```

- 修复**仅限桥入口**，不修复手工菜单或旧历史。普通撤销即使恢复数据，或取消网格工作编辑后，仍可能保留 `dirty=true`；核对后显式保存，不强清 dirty。0.7.1 的 `command_screenShotToArtMesh` 撤销残留部件 / UV 风险由上文 0.7.2 的桥路径修复，手工菜单不在该修复范围。
- 原生半透明裁剪差异未改，图集转原图不是全像素无损保证；生成图像的 `autoManaged` 仍由原生合并集表派生。轮廓拟合是离散边界采样，不保证连续曲线；单像素区域允许收敛，普通撤销 / 重做仍可能清空 UI 点选择。超大稀疏区域、退化弯曲变形器和 ArtPath 导出未验。

### 0.5.0–0.7.0 新增能力与限制

以下均通过 `cubism_bridge_invoke` 的 `op` / `args` 调用，无需新增 MCP 工具名；参数以实际加载版本的 `cubism_bridge_ops` 为准。

| 操作 | 用法与边界 |
|------|------------|
| `editor.export.moc` | `path` 指向 `.moc3`，父目录须已存在且模型须有图集绑定；仅导出 MOC，不生成 PNG/JSON。可显式传 `mocVersion` / `pixelsPerUnit`；默认 PPU 来自模型导出设置或原生默认值，不从旧 MOC 反推。 |
| `editor.export.modeldata.update` | `path` 为已有运行包目录，`include` 必须显式非空；只更新 MOC 用 `["moc"]`。允许 `moc/textures/physics/userdata/displayInfo/motionsync/paramctrl/model3`，不接受 `all`；不删除无关文件。 |
| `editor.physics.step` | 隔离复制参数与物理状态，不改活动模型或撤销历史。`inputs` 为参数 ID→固定值，`frames` 为 1–10000；`fps` / `dt` 互斥。每次调用独立，`reset=false` 也不续接上次仿真；当前返回 `gravityApplied=false`，末帧差值不保证任意输入收敛。 |
| `editor.psd.layers` / `editor.psd.import` | 先查素材 GUID 与可替换状态，再以 `path` 和 `mode` 导入 8-bit PSD；支持 `newModel` / `addImage` / `addArtMeshes` / `replace`，替换须给 `target`。新网格不自动绑定旧变形器；替换保留旧几何 / 绑定 / 参数键形，但新图层和尺寸变化仍需核对纹理与绑定。 |
| `editor.mesh.generate` | 指定单个 ArtMesh `id` 及整数 `outerDensity` / `innerDensity`（10–200，越小越密）；重建拓扑并重映射全部关键形状，不是指定精确点数。仅普通建模模式，拒绝锁定或参与 Glue 的对象。 |
| `editor.canvas.guides.get` / `editor.canvas.guides.set` | 参考线为模型画布像素，左上原点、Y 向下。`horizontal` / `vertical` 数组整体替换该轴，省略保留，`[]` 清空，至少指定一轴；不修改显示 / 吸附偏好。支持原生撤销 / 重做。 |
| `editor.resources.references` / `editor.resources.remove` | 按原生 GUID 查询全部资源引用（含非活动纹理输入）与 `deletable` 判定；仅安全删除无引用的已替换 PSD 源或图集，不自动清理。 |
| `editor.textureAtlas.get` / `editor.textureAtlas.update` | 按原生 `guid` 读取或刷新 / 改名 / 改尺寸 / 重排既有图集；保留 GUID、顺序和成员，不合并图集、不增删成员、不迁移其他图集引用。短例见下。 |

- 运行包更新会重写明确选中的 JSON，可能丢失手工字段；只有确需重写入口时才选 `model3`。核对 `updated` / `skipped` / warnings 及 PPU；可用不与目标重叠的已有 `backupDir`，不覆盖旧备份，拒绝 symlink/junction 路径。可捕获失败会尝试恢复，但不保证多文件读取隔离或断电恢复；若恢复未完成，停止写入并先恢复运行包，不盲目重试。
- 已修复重开模型后 MOC 导出的纹理包装 / UV 恢复，以及桥接 `command_deleteDeformerAndSetParam` 的删除并传参问题；不代表任意 Morph / 插值组合可用，不支持的情况明确拒绝，也未修复全局原生网格菜单的 UV / dirty 问题。
- 0.6.0 修复的是**桥接发起的多场景关闭**，返回 `closed` / `cancelled`；取消也可能来自保存失败。先保存再关闭，不把超时当作已关闭或自动重放。`command_closeAll` 非原子，某文件取消后仍可关闭其他文件；手工菜单、退出及其他原生关闭入口不在修复范围。

### 图集更新与资源安全删除短例

先保存模型，在普通建模模式下依次调用；下面每个 JSON 对象都是一次 `cubism_bridge_invoke` 的参数。占位 GUID 必须替换为当前模型查询所得的真实值，不能使用名称或数组下标代替。

```json
{"op":"editor.resources.references","args":{}}
```

```json
{"op":"editor.textureAtlas.get","args":{"guid":"<ATLAS_GUID>"}}
```

`get` 返回尺寸、锁定状态及 `images`；默认 `layout:"keep"` 保留布局，但 `update` **仍会刷新像素缓存并产生撤销事务**。可选 `name` / `width` / `height` 省略时保持旧值，尺寸须为 32–16384 的 2 次幂。

```json
{"op":"editor.textureAtlas.update","args":{"guid":"<ATLAS_GUID>","layout":"keep"}}
```

需要原生网格重排时可用下例；4096 只是示例尺寸，不应直接套用所有模型。`grid` 可能缩小素材，不是最优装箱或分辨率无损保证；存在 `autoLayoutLock` 或格子留白不足时拒绝。

```json
{"op":"editor.textureAtlas.update","args":{"guid":"<ATLAS_GUID>","width":4096,"height":4096,"layout":"grid"}}
```

- 精确布局用 `placements:[{"modelImageGuid":"<IMAGE_GUID>","matrix":[m00,m10,m01,m11,m02,m12]}]`，其中 GUID 来自 `get` 的 `images[].imageGuid`，矩阵以其 `modelImageToAtlas` 为起点，只改需要的分量。六系数表示图像局部像素→图集像素，不是归一化 UV；必须有限、可逆，只能改既有成员，不能与 `grid` 同用。
- 新布局 / 绑定矩阵按原生 float32 精度提交；使用返回的 `storagePrecision` 和实际 `after`，不要把请求中的 double 当作最终值。`keep` 未改矩阵保持不变。调用者负责避免越界裁切和素材重叠；成功返回不代表布局质量通过。
- 独立锁定缓存、ArtPath 画笔引用或重排输入无法唯一关联时会拒绝。真实重排需要改变相关 UV，验收应核对采样对应关系，而不是强留旧 UV。图集专项验收已覆盖精确撤销 / 重做、跨创建撤销、提交失败与历史恢复，以及新 JVM 重开的源 / 布局 / RGBA；真实 Core 的 45 个 drawable 已核对几何、纹理索引及 UV 对应，不代表新增 SDK 查看器截图验收。
- 写后重新 `get` / `references`，检查目标与非目标资源、Editor 画面、MOC/PNG 实际采样及保存重开。普通成功撤销即使精确恢复数据，原生 `dirty` 仍可能为 `true`；核对后显式保存，不重复撤销、不手工清除 dirty。这与提交失败后的恢复是不同路径；结果未知或恢复未完成时停止写入，禁止盲目重放。

删除前**重新查询** `editor.resources.references`，仅对当前 `deletable:true` 的资源使用 `kind:"psdSource"` 或 `kind:"textureAtlas"`，提供其 `guid` 和 `confirm:true`：

```json
{"op":"editor.resources.remove","args":{"kind":"psdSource","guid":"<DELETABLE_SOURCE_GUID>","confirm":true}}
```

活动源、任何仍被引用的资源（包括被非活动输入引用的旧图集）均拒绝删除；模型图像没有安全删除入口。删除支持原生撤销 / 重做；完成后再次核对引用并保存，图集更新不会代为清理资源。

### 下载与安装（本 fork 的 Releases）

桥接以**独立 DLL 二进制资产**分发，不需要修改 `Live2D_Cubism.jar`，本次不发布 PyPI 包。0.7.3 的标签与下载入口：
<https://github.com/MurasameCyan/CubismExternalEditMCP/releases/tag/bridge-v0.7.3>

| 资产 | 说明 |
|------|------|
| `cubism_bridge.dll` | 桥接负载（内嵌 agent；放到 `%LocalAppData%\CubismPatch\` 或编辑器 `app\jre\bin\`） |
| `jli_generic.dll` | 通用 jli 代理：安装为编辑器 `app\jre\bin\jli.dll`，负责加载桥接 |
| `install.bat` / `uninstall.bat` | 安装 / 卸载，用法：`install.bat "<Live2D Cubism 安装目录>"` |
| `SHA256SUMS.txt` | SHA-256 校验和 |

0.7.3 的精确制品 SHA-256 见同一 Release 的 `SHA256SUMS.txt`。同时核对版本与哈希；下载资产不会自动更新正在运行的旧实例。

安装 / 升级：

1. 保存工作并正常退出 Editor，下载同一版本的上述 5 个资产，用 `SHA256SUMS.txt` 核对校验和。
2. **通用 jli 代理通道**：运行 `install.bat "<Live2D Cubism 安装目录>"`。编辑器 `app\jre\bin\cubism_bridge.dll` 优先于用户目录中的同名 DLL；只更新低优先级副本不会升级实际加载版本。
3. 使用本 fork 最新 Python 适配层并正常重启 MCP 服务与 Editor。调用 `cubism_bridge_status`，再通过 `cubism_bridge_invoke` 执行 `{"op":"bridge.ping","args":{}}`，并用 `cubism_bridge_ops` 核对实际版本为 0.7.3、注册 75 项；结合 DLL 哈希确认实际加载构建，不要只凭下载文件名判断升级成功。

> 桥接二进制适配 Windows 上的 Cubism Editor 5.4.00 alpha2；编辑器大版本升级后若原生 API 变动，可能需要重新发布桥接。


## 常见问题

| 症状 | 原因 | 解决 |
|------|------|------|
| MCP 状态红色 | Python 路径/依赖/`cwd` 错误 | 检查 Python 版本 ≥ 3.10，确认依赖安装、`cwd` 路径正确 |
| 未连接到 Editor | Editor 未启动或外部集成未开启 | 启动 Editor → 加载模型 → 文件菜单开启外部集成 |
| 未授权 | 弹窗未勾选 Allow | 在外部集成对话框中勾选 Allow |
| 编辑报错 | 弹窗未勾选 Edit | 在外部集成对话框中勾选 Edit |
| 重启后失效 | Editor 重启需重新授权 | 重新开启外部集成并勾选权限 |
| 操作报错 | 参数/ID 不正确 | 先用 `cubism_get_*_structure` 查询结构再操作 |

## 开发

```bash
# 直接运行测试
python cubism_mcp.py

# 依赖
pip install -r requirements.txt
```

### 依赖

| 包 | 用途 |
|----|------|
| `mcp` | MCP 服务端框架（FastMCP + stdio 通信） |
| `websockets` | WebSocket 客户端，连接 Editor API |

## 注意事项

- **Alpha 版本限制**：有效期随 Alpha 构建变化，以所安装版本的官方说明为准；到期后需升级
- **重启授权**：每次重启 Editor 都需要重新开启外部应用集成并勾选权限
- **单模型**：MCP 服务同时只能操作一个打开的模型
- **事务安全**：编辑操作自动包裹 `EditBegin/EditEnd`，批量操作失败自动 `Cancel` 回滚

## License

MIT
