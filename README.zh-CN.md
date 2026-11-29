<div align="center">

# Manifold Garden VR

**用 PC VR 走进 Manifold Garden（《无限花园》）。**<br>
转头环顾四周，用摇杆行走，伸手拿起上帝方块，握一下手柄就能切换重力。

[![最新版本](https://img.shields.io/github/v/release/Tualin14/ManifoldGardenVR?style=for-the-badge&label=%E4%B8%8B%E8%BD%BD&color=8a5a2b)](https://github.com/Tualin14/ManifoldGardenVR/releases/latest)
[![许可证](https://img.shields.io/badge/license-AGPL--3.0-5b6b7a?style=for-the-badge)](LICENSE)

[English](README.md) · **简体中文**

</div>

---

非官方的玩家自制 VR Mod。**需要你自己在 Steam 上拥有 Manifold Garden。**

- 🥽 **完整 VR 视角**：头部跟踪、双眼立体画面，随时可以归位。
- 🎮 **体感手柄**：移动、跑步、分段 / 平滑转向、切换重力。
- ✋ **伸手交互**：右手射线指向物体，即可拾取、放下、旋转和使用。
- 📋 **VR 菜单**：指哪点哪，内置转向、震动设置和手柄操作图。
- 📳 **震动反馈**：拾取和旋转物体时震动，强度可调。

> [!WARNING]
> **舒适第一。** 重力切换、连续移动、平滑转向，以及游戏中部分场景和过场的空间变化与视觉效果，可能引起眩晕、恶心或视觉疲劳。
> 建议先短时间体验，并使用分段转向（默认设置）。**如感到不适，请立即停止游玩，摘下头显休息，不要勉强继续。**
>
> 也请遵循头显厂商的安全说明，例如 [Meta Quest 健康与安全警告](https://www.meta.com/legal/quest/health-and-safety-warnings/)。

## 📦 你需要准备

| | |
|---|---|
| **游戏** | Steam 版 Manifold Garden，Windows 64 位 |
| **头显** | 可以玩 PC VR 的设备。已在 **Quest 3 + Virtual Desktop（VDXR）** 上测试；其他设备和运行时也许可用，但尚未测试 |
| **手柄** | Quest Touch 类手柄（下文按键使用 Quest 的名称） |
| **首次启动** | 需要联网，让 Mod 加载器完成一次性的初始化 |

## 🚀 四步安装

1. **下载**：在 [最新版本](https://github.com/Tualin14/ManifoldGardenVR/releases/latest) 页面下载 `MGVR-x.x.x-Windows-x64.zip`。
   > 同一页面的 **Source code** 是给开发者的源码，不能用来安装。
2. **打开游戏目录**：先退出游戏并备份存档。在 Steam 中右键 **Manifold Garden → 管理 → 浏览本地文件**，
   会打开包含 `ManifoldGarden.exe` 的文件夹。
3. **复制全部文件**：把压缩包里的 **所有内容** 复制到这个文件夹。Windows 询问时，选择合并文件夹并替换文件。
4. **添加启动参数**：在 Steam 中右键 **Manifold Garden → 属性 → 启动选项**，填入：

   ```text
   --vr
   ```

完成！连接头显并进入 PC VR 模式（例如打开 Virtual Desktop），然后从 Steam 启动游戏即可。

> [!NOTE]
> **首次启动会比较慢。** 附带的 Mod 加载器（MelonLoader）需要联网下载并生成所需文件，只需一次，请耐心等待。
> 如果 Windows 提示缺少 .NET，请安装 [.NET 6 Desktop Runtime（x64）](https://dotnet.microsoft.com/en-us/download/dotnet/6.0)。

## 🎮 开始游玩

- **进入 VR**：到主菜单时会自动进入 VR。戴好头显，面向正前方，保持不动片刻，等待视角对齐。
- **视角歪了或高度不对？** 长按 **Y** 约 1 秒即可归位。归位前先让两个摇杆回中，并松开其他按键。
- **想回到显示器上玩**：在启动选项中删掉 `--vr`，重启游戏即可。

### 手柄操作

<p align="center">
  <img src=".github/readme/controls.zh-CN.png" alt="Manifold Garden VR 的 Quest 手柄操作图" width="820">
</p>

| 按键 | 功能 |
|---|---|
| **左摇杆** | 移动 |
| **左握把**（手柄侧面） | 跑步 |
| **右摇杆** 左右拨 | 转向 |
| **右扳机**（食指位置） | 对右手射线指向的物体进行拾取、放下或交互 |
| **右握把**（手柄侧面） | 切换重力 |
| **A / B** | 顺时针 / 逆时针旋转手中的物体 |
| **X** | 打开菜单 / 回到游戏 |
| **Y**（长按约 1 秒） | 视角和菜单归位 |

转头就是转动视角。左扳机和摇杆按下没有功能；手柄上的系统键和菜单键由头显或串流软件处理。

**菜单**：用右手射线指向按钮，按下并松开右扳机即可点击；按住扳机可以拖动滑条；点击 **返回** 回到上一页。

**"长按继续"的过场**：放置上帝方块后，部分过场会提示长按。**按住右扳机** 即可，进度条和倒计时会显示剩余时间，松开则停止推进。

### VR 设置

在游戏中打开 **设定 → VR 设置**，修改后立即生效并自动保存。

| 设置 | 可选范围 | 默认 |
|---|---|---|
| 转向方式 | 分段 / 平滑 | 分段 |
| 分段角度 | 15° – 90° | 45° |
| 平滑转向速度 | 30 – 240 °/秒 | 90 °/秒 |
| 震动 | 开 / 关 | 开 |
| 震动强度 | 25% – 100% | 100% |

震动还需要同时打开游戏自带的震动开关。设置页下方附有手柄操作图。游戏语言为简体中文时，Mod 菜单显示中文；其他语言显示英文。

### 测试选关

按 **X** 打开暂停菜单，选择 **测试选关** 即可跳到任意关卡。按 **X** 或点击 **返回** 回到暂停菜单。

> [!CAUTION]
> 跳关可能导致游戏状态异常或影响进度，尤其是结局等特殊流程。请先备份存档，或使用单独的测试存档。

## ❓ 常见问题

<details>
<summary><b>首次启动好像卡住了</b></summary>

<br>MelonLoader 正在初始化，需要联网，可能要几分钟，请等它完成。之后再启动就快多了。
</details>

<details>
<summary><b>游戏在显示器上打开，头显里没有画面</b></summary>

<br>确认启动选项里填的正好是 `--vr`，并且在启动游戏 **之前** 头显已经连接好、处于 PC VR 模式。
</details>

<details>
<summary><b>视角倾斜、偏向一侧或高度不对</b></summary>

<br>让两个摇杆回中、松开其他按键，然后长按 **Y** 约 1 秒。
</details>

<details>
<summary><b>手柄不震动</b></summary>

<br>检查游戏自带的震动开关和 **设定 → VR 设置** 里的震动是否都已打开。
</details>

<details>
<summary><b>怎么更新到新版本？</b></summary>

<br>退出游戏，按安装时的方法把新压缩包的内容复制过去覆盖即可。`UserData/` 中的设置和存档都会保留。
</details>

<details>
<summary><b>怎么恢复默认的 VR 设置？</b></summary>

<br>关闭游戏后，删除游戏目录下的 `UserData/MGVR.json`，下次启动会恢复默认值。
</details>

<details>
<summary><b>怎么卸载？</b></summary>

<br>只想正常玩游戏的话，删掉启动选项里的 `--vr` 就行。要彻底移除，请退出游戏，在游戏目录中删除：

- `version.dll`、`MGVR.Native.dll`、`openvr_api.dll`
- `MelonLoader`、`MGVR-Info`、`Mods`、`UserLibs`、`UserData` 文件夹（如果还在用其他 MelonLoader Mod，只删
  `Mods/MGVR.dll`、`UserLibs/Valve.OpenVR.dll` 和 `UserData/MGVR.json`，保留 MelonLoader）
- `ManifoldGarden_Data/Plugins/x86_64/UnityOpenXR.dll`、`ManifoldGarden_Data/Plugins/x86_64/openxr_loader.dll`，以及
  `ManifoldGarden_Data/UnitySubsystems/UnityOpenXR/`

然后在 Steam 中运行 **属性 → 已安装文件 → 验证游戏文件的完整性**。
</details>

## 🐞 已知问题与反馈

- **测试选关** 可能导致游戏状态或进度异常，尤其是结局等特殊流程。
- 目前只在 Windows 上的 Quest 3 + Virtual Desktop（VDXR）中测试过。

遇到问题？请 [提交 Issue](https://github.com/Tualin14/ManifoldGardenVR/issues)，并尽量附上：

- Mod 版本、头显型号、VR 运行时或串流软件
- 所在关卡和复现步骤
- 游戏目录下的日志文件 `MelonLoader/Latest.log`

## 🛠️ 开发者：从源码构建

<details>
<summary>展开构建说明</summary>

<br>**环境要求**：Windows x64、.NET SDK（支持 `net6.0`）、Visual Studio C++ Build Tools（v145 工具集及 Windows SDK），以及安装了
MelonLoader 0.7.3 并至少正常启动过一次的 Steam 版游戏（用于生成 `MelonLoader/Il2CppAssemblies/`）。

1. 复制 `Build.Local.props.example` 为 `Build.Local.props`，将 `GameRoot` 改为包含 `ManifoldGarden.exe` 的目录，保留末尾反斜杠；
   也可以改为设置环境变量 `MGVR_GAME_DIR`。
2. 在仓库根目录运行 `.\Scripts\Build.ps1`。该命令只构建，不会部署到游戏。

构建产物位于 `Artifacts/Build/`：

| 构建文件 | 放入游戏目录 |
|---|---|
| `MGVR/Release/net6.0/MGVR.dll` | `Mods/` |
| `Valve.OpenVR/Release/net6.0/Valve.OpenVR.dll` | `UserLibs/` |
| `Native/Release/MGVR.Native.dll` | 游戏根目录 |

`ThirdParty/OpenVR/openvr_api.dll` 同样放在游戏根目录。`ManifoldGarden_Data/` 下的 Unity OpenXR 运行文件不在源码中，
请先安装一次发行包，再用自己构建的文件替换上表中的文件。

普通构建直接使用 `Mod/Assets/` 中已生成的中文菜单字库。只有修改了 `Mod/Assets/MenuText.json` 的中文文案后，才需要运行
`python Scripts/build-menu-font.py <字体文件>` 重新生成；固定的源字体见 `Mod/Assets/MenuFont.source.json`，依赖见
`Scripts/requirements-menu-font.txt`。
</details>

## 📄 许可证

本项目采用 [AGPL-3.0](LICENSE) 许可证。附带的 [MelonLoader](https://github.com/LavaGang/MelonLoader)、
[OpenVR SDK](https://github.com/ValveSoftware/openvr)、Unity OpenXR 和 Noto Sans CJK SC 字形子集沿用各自的许可证，
完整声明见 [`ThirdParty/`](ThirdParty/README.md) 及运行包内的 `MGVR-Info/` 文件夹。

本项目为玩家自制，与 Manifold Garden 的开发商 William Chyr Studio 无关，也未获其认可。
