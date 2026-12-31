# Death Stranding 2 VR · Player

[English](README.md) · [Português](README.pt-BR.md) · [Español](README.es.md) · **简体中文** · [日本語](README.ja.md)

[← 快速入门](../README.zh-CN.md)

[版本下载](https://github.com/petonexus/ds2-vr-releases/releases) · [安装与启动](#安装与启动) · [Ultra Performance](#ultra-performance) · [PICO](#pico) · [操作指南](#操作指南) · [帧率显示](#帧率显示) · [已知问题](#已知问题) · [卸载或更新](#卸载或更新)

这是为 Windows 上的 Steam 版《Death Stranding 2: On the Beach》制作的免费非官方 VR 模组。你可以用第一人称视角行走，用支持动作追踪的控制器搬运货物，在 VR 中打开地图。

**[▶ 在 YouTube 上观看 VR 模组预告片](https://youtu.be/k7Zs30qusLo)**

**我们优先考虑第一人称 VR 的沉浸感。** [1.0 版的目标](https://github.com/petonexus/ds2-vr/blob/main/docs/ROADMAP.zh-CN.md)是让你只用左右两个 VR 控制器，配合手势、按键和摇杆，就能舒适地完成全部主线剧情。

**传统游戏手柄**的专门支持需要社区成员来实现。如果你愿意参与开发，欢迎先[提出操作方案](https://github.com/petonexus/ds2-vr/issues/new?template=proposal.md)，再[通过拉取请求提交代码供审核](https://github.com/petonexus/ds2-vr/blob/main/CONTRIBUTING.md#gamepad-support)。

**[Alpha 5](https://github.com/petonexus/ds2-vr-releases/releases/tag/r48-alpha.5)** · [Reload](#physical-reload) · [PICO](#pico) · [Settings → Comfort → Arm reach for balance](#balance) · [Full vehicle visor](#vehicle-visor)

Alpha 5 在 **How to play** 中加入了图解步骤。在 **Comfort** 中，你可以预览配置方案，只应用想要的更改。仍需在实体头显上测试。

在 Alpha 5 中，**Problems** 会显示上次记录的启动步骤。关于 Quest 3 搭配 RTX 5070 Ti 的问题报告仍未结案。 [#2](https://github.com/petonexus/ds2-vr/issues/2)

Alpha 3.1 将 Alpha 2.6 的 13 项操作完整按键映射与 PICO、平衡用手臂校准和载具完整显示结合在一起。 自定义按键映射仍需在真实头显中测试。

**Alpha 2.5** 支持[将 Menu 键与摇杆按键互换](#更改-menu-键)。默认仍使用左手柄的 Menu 键。

**Alpha 2.4** 会复用纹理并逐步释放旧的图像视图，保留你选择的分辨率和特效。帧率计数器变小了，位置也更靠近视野中心。仅仅重复显示同一帧不会再触发或延长对话选项的自动取景。我们仍在排查靠近 BT 群和经过高架路段时出现的卡顿。现在可在 VR 中试用两种新的[梯子放置模式](#放置梯子)。默认仍为 **Immersive**。

模组现在会自动处理 VR 控制器兼容性。如果只想更改菜单按钮，请打开 **Controls → Menu button**。

**Alpha 2.2** 加入了[装备轮盘互动教程](#装备轮盘与武器切换)。看向左手腕，跟着提示学习选择物品和切换武器。

**Alpha 2** 加入了[头显内的帧率显示](#帧率显示)，还可以在选项文字被裁切时[查看完整画面](#查看选项)。Player 能[卸载可识别的旧版本](#卸载或更新)，包括 Alpha 1。我们用较早的 R47 版本试玩了约一小时，测试了配送、战斗、地图和手动存档。完整的主线流程仍待验证。

> [!IMPORTANT]
> **游玩前请备份平时使用的存档。** 即使使用 **Window** 模式，某些场景也可能裁掉部分选项文字。如果只能看到方向键图标，请尝试[显示完整画面](#查看选项)。看清选项后再确认。

> [!WARNING]
> 为了在 **Alpha 2** 中获得更好的体验，建议使用**显存至少为 16 GB** 的显卡。显存容量本身不能保证流畅运行。即使有 16 GB 显存，也可能出现画面异常、闪烁或卡顿。
>
> - **显存达到 12 GB 但不足 16 GB**。请先启用 [Ultra Performance](#ultra-performance)，把 **Overall quality** 设为 **Low**。
> - **显存达到 10 GB 但不足 12 GB**。仅建议用 **Ultra Performance** 的 **Low** 档进行实验性测试。
> - **显存不足 10 GB**。尚未验证，不建议使用。
>
> 在一次短时间的 VR 测试中，我们使用 **RTX 4080 SUPER 16 GB**，将头显设为 **72 Hz**，八组画质选项全部设为 **Low**。整张显卡的显存占用**平均为 8.07 GiB，峰值为 8.31 GiB**。实际占用可能超过这次的峰值，这项测试也无法证明 8 GB 显存就够用。
>
> 请先将全部选项设为 **Low**，只有运行流畅时才逐步调高画质，[每次只调一组](#微调画质)。
>
> 无论运行正常还是遇到问题，都欢迎[分享测试结果](#分享测试结果)。我们尤其希望收到 10 GB 和 12 GB 显卡的反馈。

## 下载 Player

1. 打开 [Releases](https://github.com/petonexus/ds2-vr-releases/releases/tag/r48-alpha.5)，在标有 **Pre-release** 的版本说明中核对支持的游戏版本。本指南适用于 **Alpha 5**。Alpha 1 用户请按对应安装包里的 `README.txt` 操作。请先确认列表中有对应版本的 Player 压缩包再下载。
2. 在 Alpha 5 的 **Assets** 下选择 **`DS2-VR-R48-e0a9a9e.zip`**，其中包含 `DS2 VR Player.exe`。以 `-Source.zip` 结尾的文件是对应的模组源代码。GitHub 在本仓库自动生成的 **Source code** 压缩包只包含发布文档。
3. 从 **Assets** 下载 `SHA256SUMS.txt`，找到与 Player 压缩包同名的那一行，核对完整的 SHA-256 校验值。在 PowerShell 中，把 `PLAYER.zip` 换成实际下载的文件名。

```powershell
Get-FileHash -Algorithm SHA256 -LiteralPath '.\PLAYER.zip'
```

这个 Alpha 版本的可执行文件和 DLL 均未进行数字签名。如果校验值不一致，或者 Windows 拦截了文件，请停止操作并反馈警告内容。请保持系统防护功能开启。

## 测试环境

**Alpha 3 测试（Alpha 3.1 之前）** · 80% 的测试用的是 RTX 4080 SUPER 和模拟头显。FSR 测试是在这块 GeForce 上模拟选择 Radeon。真实的 Radeon 硬件和真实头显中的新手势仍有待测试。立体画面出现前仍可能有一次停顿。

| 项目 | 首次头显实测 · R47 `aa9eb66` |
| --- | --- |
| 游戏 | Windows 上的 Steam 版，`1.10.89.0`，Direct3D 12 |
| 电脑 | Windows 11 Pro、Core i5-13400F、64 GB 内存 |
| 显卡 | GeForce RTX 4080 SUPER，16 GB 显存（VRAM） |
| 头显 | Meta Quest 3、Virtual Desktop OpenXR (VDXR)、90 Hz |
| 控制器 | 两个支持动作追踪的控制器，使用 Touch 配置 |
| 画面 | Native Framegen，主要使用 Balanced，每眼最高 1792 × 2016 |

我们用 **RTX 4080 SUPER 16 GB** 和设为 **72 Hz** 的头显，对 **Alpha 2** 做了两次短时间测试。两次都启用了 **Ultra Performance**，每眼输出上限为 **Light**，渲染比例为 **80%**。我们另外选择了实验性的 **Performance** 画面模式。GeForce 的默认画面模式是 **Balanced**。

下表统计的是**整张显卡的显存占用**。每次测试的平均值都包含该次 VR 游戏期间采集的全部样本。

| VR 画质 | 平均显存占用 | 峰值显存占用 |
| --- | ---: | ---: |
| 八组全部为 **Low** | 8.07 GiB | 8.31 GiB |
| 四组为 **Medium**，其余四组为 **Low** | 8.71 GiB | 8.93 GiB |

第二次测试中，我们将纹理和过滤、云和体积光、地形、细节层次这四组调至 **Medium**。这些数据无法说明显存更少的显卡能否流畅运行。

以上配置仅供参考。**最低显卡和显存要求尚未确定。** 我们还需要其他玩家提供 RTX 5070、显存更少的显卡、Radeon 和其他头显的测试结果。Radeon 支持仍在实验阶段。本次 Alpha 版本不支持 Intel 显卡。

## 安装与启动

> **正在从 Alpha 2 至 Alpha 4 的某个版本更新？** 请先用 Alpha 5 的 Player [卸载旧版](#卸载或更新)，再安装新版。

> 成功安装或启动后，Player 会保留最新的三份完整备份。如果某份较旧的备份是包含某个配置档案存档的最后一份，也会保留。其他较旧的完整备份会由 Player 永久删除。要永久保存某份备份，请将其移到其他位置。 (`%LOCALAPPDATA%\ds2vr\backups`)

1. **保护游戏进度。** 关闭游戏，核对 Steam 账号，等待同步完成。把“文档”中的整个 `DEATH STRANDING 2 - ON THE BEACH` 文件夹复制到安全位置。模组使用你平时的存档。Player 会在安装时以及每次通过 **Play now** 启动前备份本地存档。它无法核实 Steam 云存档（Steam Cloud）所用的账号或同步状态。
2. **把 ZIP 解压到游戏目录之外。** 每个版本使用单独的文件夹，并阅读 `README.txt`。如果使用 Radeon，请先在不加载模组的情况下运行一次游戏，让它创建图形设置。如果其他模组已在使用 `version.dll`，请停止安装。
3. **打开 `DS2 VR Player.exe`。** 核对 `DS2.exe` 所在的文件夹。如果出现 **Previous version**，请先[卸载旧版本](#卸载或更新)。点击 **Install**，等待状态变为 **Installed**。如果备份失败或找不到原有进度，请停下来检查账号和文件。Player 无需安装 Python。
4. **连接头显。** 选择对应的 OpenXR 运行时，关闭所有外部帧生成工具，包括 OFXR。想减少显存占用，可以试试 [Ultra Performance](#ultra-performance)。使用标准配置时，建议选择 **Native Framegen**、**80%** 渲染比例和 **Window** 场景模式。GeForce 使用 **Balanced**，Radeon 使用 AMD FSR。
5. **在头显应用中选择刷新率。** 如果设备支持，使用 Ultra Performance 时可先试 72 Hz，标准配置可先试 90 Hz。在 Player 中选择相同的刷新率。如果出现 **Save settings**，请点击保存。然后点击一次 **Play now**，等待着色器编译完成。
6. **先短时间试玩。** 用 **Continue** 载入一个位于开阔地带的存档。面向正前方，用右扳机选择 **Settings → Recenter**。等待确认后按 B。走几步，缓慢转头，分别检查两眼的画面。如果感到不适，请停止。

界面支持 **English** 和 **Português (BR)**。首次启动时，如果 Windows 显示语言为葡萄牙语，Player 会使用巴西葡萄牙语。其他语言或检测失败时均使用英语。可在 Player 顶部或 VR 中的 **Settings → Comfort → Language** 切换语言。已保存的选择优先。本指南中的按钮名称与英文界面一致。

在 **Comfort** 中，将 **Immersive** 和 **Comfort** 配置方案与你当前的修改进行比较。选好要应用的更改，然后选择 **Apply selection** 和 **Save settings**。游戏运行时也可以预览配置方案。

## Ultra Performance

关闭游戏后，打开 **Picture → Ultra Performance**。所有受支持的显卡都可以手动选择此配置。如果没有已保存的配置，并且 Player 检测到专用显存容量不超过 12 GB，就会自动选中 Ultra Performance。此规则也适用于仍处于实验性支持阶段的 Radeon 显卡。12 GB 显卡的实际游戏体验仍需验证。

初始设置为 **Light**（每眼最高 1280 × 1440）、**80%** 渲染比例和 **Native Framegen**。GeForce 使用 **Balanced**，Radeon 使用 AMD FSR。VR 游戏画质初始为 **Low**。模组会保留普通显示器模式下保存的画质设置。

### PICO

如果 PICO 已经在游戏中给出立体画面，就在游戏菜单里保留该设置。在 Player 中选择你的 VR 缩放比例。当 PICO Quality 处于启用状态，且动态分辨率和游戏内帧生成都已关闭时，模组会在设置 VR 分辨率的同时要求游戏关闭 PICO 上采样。菜单中仍可将 PICO 用于抗锯齿。

在 VR 中，通过 **Settings → Frame stats** 查看当前生效的缩放比例。如果游戏仍在使用更小的贴图，GeForce 搭配 DLSS 可能会临时把缩放比例限制到 60%。你保存的偏好设置不会改变。在 Radeon 上，实验性的 FSR 需要全尺寸输入。如果游戏持续以缩减的分辨率渲染，画面就会停留在 2D。

关闭游戏后，选择 **Picture → Intermediate** 试一下质量设置的折中组合。该预设 GeForce 用 100% 缩放，Radeon 用 80%。把头显设为 90 Hz，目标是每秒 30 组立体画面。

### 微调画质

1. 打开 **Advanced · in-game VR graphics**，在 **Overall quality** 中选择 **Low**，把八组画质选项全部调到低档。点击 **Save settings**，启动游戏，沿一条熟悉的路线测试。
2. 如果运行流畅，关闭游戏，只将 **Textures and filtering**（纹理和过滤）调至 **Medium**。点击 **Save settings**，重新启动游戏，沿同一路线再走一遍。
3. 如果体验仍然舒适，可以继续逐组调高画质，每次只改一组。出现卡顿或画面异常时，请撤销上一次更改，保存后重新测试。

在 **Overall quality** 中选择 **Low**、**Medium** 或 **High** 可一次设置全部八组画质选项。你还可以分别调整云和体积光、地形、阴影、细节层次、反射、环境光遮蔽以及半透明效果。如果各组设置不同，总体画质会显示 **Custom**。所有档位均关闭光线追踪。

**Restore Ultra Performance** 会把画质和 VR 设置恢复为此配置的初始值。再次保存即可保留更改。

**Shadows** 还控制阴影分辨率和屏幕空间阴影。**Translucency** 在 Low 和 Medium 档使用一半分辨率，在 High 档使用完整分辨率。关闭 Ultra Performance 后，这八组设置仍会保留，供下次使用。

### 刷新率和帧生成

在 **Picture → Advanced · refresh rate and multiplier** 中，**Desired rate** 表示偏好的刷新率。实际刷新率需要在头显应用中更改。**OpenXR now** 表示游戏运行时 OpenXR 报告的当前刷新率。**Last Player reading** 来自之前的游戏会话。**80%** 是渲染比例，与刷新率（Hz）无关。

| OpenXR 刷新率 | 标准目标 | Ultra Performance 目标 |
| --- | --- | --- |
| 72 Hz | 36 对/秒 × 2 | 24 对/秒 × 3 |
| 80 Hz | 约 26.7 对/秒 × 3 | 20 对/秒 × 4 |
| 90 Hz | 30 对/秒 × 3 | 30 对/秒 × 3 |
| 120 Hz | 30 对/秒 × 4 | 30 对/秒 × 4 |

Ultra Performance 初始偏好为 72 Hz，同时为 72 Hz 和 80 Hz 开启 **Economy**。只有与 OpenXR 当前刷新率对应的设置会生效。表中的 Native Framegen 目标为估算值，每对画面包含左右眼各一幅图像。Economy 属于实验性功能，可能增加延迟。如果转头时感到画面滞后，请关闭对应刷新率的 Economy，保存后重新启动游戏。

## 操作指南

> 在**主菜单**中，如果 VR 的 **Guide** 面板还开着，先按 **B** 关闭。左手自然放下，上下拨动左摇杆选择选项，按右手控制器上的 **A** 确认。

> 关闭 Guide 后，如果菜单没有响应，请在 **Controls** 中检查配置方案并重启游戏。你仍然可以使用 Xbox 手柄。没有仅限游戏手柄的模式。

> **如果菜单需要方向键**，先松开左摇杆让它回中。把左手放在左耳旁，无需按住 Grip。再次拨动同一个摇杆即可模拟方向键（D-pad，↑ ↓ ← →）。在菜单中，也可以把右手放在右耳旁使用右摇杆。放下手之前，先让摇杆回中。

控制器断开连接时，VR 面板会取消一次点击。先松开扳机再试一次。

| 操作 | 方法 |
| --- | --- |
| 步行时打开 VR 面板 | 短按选定的 Menu 键。长按则打开游戏菜单。 |
| 从游戏菜单打开 VR 面板 | 按住 Menu 键一秒。过场动画期间由游戏处理 Menu 键，部分场景无法暂停。 |
| 操作终端 | 左手保持放下，使用左摇杆。地图预览会保持静止。 |
| 平移交互式地图 | 拨动左摇杆。需要用方向键选择时，把手放到耳旁。 |
| 用摇杆爬绳或爬梯 | 在 **Settings → Comfort** 中关闭 **Ropes and ladders by hand**。**Two hands on ledges** 只影响抓住边缘翻上高处的动作。 |
| 查找手势 | 在 Player 中打开 **How to play**，按按键名称或动作搜索。 |

### 自定义按键映射

1. 退出游戏，在 Player 中打开 **Controls**。使用 Touch 手柄或模拟 Touch 手柄时，请选择 **Meta Quest**（默认）。如果使用 Index 手柄，即使头显是 Pimax，也可以试用 **Valve Index**（实验性配置）。用力按下左侧触控板即可打开面板。
2. 找到要修改的操作，选择同类型的输入。配置会显示为 **Custom**。如果所选输入已绑定其他操作，两项操作的绑定会互换。例如，在 Quest 默认配置下，将 **Confirm / pick up** 设为 **Right B** 后，**Back / cancel** 就会改为 **Right A**。摇杆的按下和拨动可以分别设置。确认变更后点击 **Save settings**，再重启游戏。每个配置都会单独保存映射。

保存前可以用 **Undo** 撤销更改。要恢复默认设置，请在电脑上依次点击 **Reset profile** 和 **Save settings**。使用 **Export JSON** 和 **Import JSON** 可以分享 DS2 VR 手柄配置，每次一个。

如果按键没有反应，请退出游戏并打开 **Controls**。Player 会列出上次同时使用两只手柄时 OpenXR 报告为不可用的输入，还可能为 Menu、Confirm 或 Back 推荐其他按键。系统仍可能占用某些按键。目前没有 PS VR2 Sense 专用配置。

### 更改 Menu 键

以下快捷设置适用于 Quest 默认配置。如果已自定义映射，请在 [Controls](#自定义按键映射) 中更改 Menu 键。自定义映射优先于 `menu_button`。

在 Player 中打开 **Controls → Menu button**。可以保留 **Left Menu**，也可以改为按下左摇杆（**L3**）或右摇杆（**R3**）。点击 **Save settings**，然后重启游戏。指南和按键图标会随设置更新。

选择 L3 后，按原来的 Menu 键即可冲刺。选择 R3 后，按原来的 Menu 键即可跳跃。要拆解载具，请同时按住原来的 Menu 键和另一侧摇杆。如果头显占用了原来的 Menu 键，就无法使用这个组合键。你仍可摆动双臂冲刺，举起双臂跳跃。

Player 会在 `%LOCALAPPDATA%\ds2vr\fit.json` 中保存 `menu_button`（`0` 为 Menu，`1` 为 L3，`2` 为 R3）。如果 OpenXR 无法识别所选的摇杆按键，请在 Player 中改回 **Left Menu**。

<a name="balance"></a>

### Arm reach for balance

在 VR 中打开 **Settings → Comfort → Arm reach for balance**，选择 **Measure**。面朝前方，松开两个 Grip 和扳机，双臂自然舒适地向两侧张开，保持一秒。模组会分别测量左右两侧。

想稳住身体时，张开双臂、摊开手掌，在移动中或出现平衡警告时做这个动作。每条手臂都要达到测量值的 60%（至少 36 cm）。之后可以弯曲手肘，保持在 50%（至少 31 cm）。不做校准时，每条手臂的阈值是 45 cm 和 38 cm。

<a name="vehicle-visor"></a>

### Full vehicle visor

在载具中，把左手控制器举到左耳旁边，按住左手 Grip 键。瞄准目标，在可以放置标记时点按 X。要下车，松开 Grip 键或放下手，然后松开 X 再重新按一次 X。关闭 **Full vehicle visor** 即可使用紧凑的罗盘。

要用身体控制滑板转向，请启用 **Comfort → Advanced → Board and vehicles → Lean to steer the board**。此选项默认关闭。头部和躯干一起倾斜即可缓缓转弯。左摇杆输入优先。再次倾斜前，请让摇杆和身体都回到正中。

### 放置梯子

**Settings → Experimental → Ladder placement**

**Immersive** 保留原有的手势和扳机操作。选择 **Stabilized** 可用右控制器瞄准，转动手腕时梯子不会随之侧倾。选择 **Head aiming** 则用视野中央的圆点瞄准。

使用这两种新模式时，按住左扳机预览，按下右扳机放置。松开左扳机即可取消。支持调整长度时，在预览中按 **X** 切换。你可以在 VR 中切换模式。所选模式会自动保存，不影响攀爬和攀爬锚的放置。

### 装备轮盘与武器切换

步行时，如果 VR 的 **Guide** 面板还开着，先按 **B** 关闭。教程会在周围平静时开始。把手放到耳旁会启用方向键。要打开轮盘，请看向**左手腕**。

1. 松开两侧的 Grip 和扳机键，像看手表一样看向左手腕。
2. 先让**右摇杆**回到中间，再向上拨打开 **Weapons**，向下拨打开 **Tools**，向右拨打开 **Actions**。如果右箭头旁显示 **Page**，请先打开 **Weapons**，让摇杆回中，再按 **A** 切换标签页。
3. 让摇杆回中，继续看着手腕。用右手指向物品，或朝物品的方向拨动右摇杆。物品高亮后，按下**右手 Grip** 或轻按 **Y** 确认。放下手腕即可取消。
4. 关闭轮盘后，按住**左手 Grip** 并轻按 **Y** 切换武器。单独轻按 **Y** 可以拔出或收起武器。

轻按选定的 **Menu** 键，打开 **Guide → Wheel tutorial**，选择 **Skip** 跳过或 **Replay** 重看教程。如果教程已关闭，请选择 **Settings → Comfort → Tutorial → Until learned**。也可以在 Player 的 **How to play** 中搜索 `wheel`。

<a name="physical-reload"></a>
**Reload**

在 **Comfort → Advanced → Combat and reloading → Reload** 中，选择 **Automatic**、**Assisted manual** 或 **Physical manual**。

在任一手动模式下，按 **B** 可提前弹出可拆卸弹匣。在腰侧按住左侧 Grip，拿取新弹匣。使用辅助插入时，将弹匣靠近枪身。使用实体插入时，将弹匣向上推到卡入到位，然后松开 Grip。使用霰弹枪时，将弹匣对准扣扳机的那只手后方。使用长枪时，还需操作枪机。

如果弹匣没有卡入到位，请将它放低后重试，或切换到 **Assisted manual**。

### 查看选项

在实时渲染的场景中，如果 Alpha 2 检测到选项被裁切，可能会自动切换到完整的平面画面。如果只看到方向键图标，请面向正前方，让摇杆保持居中。把任意一只手放在同侧耳旁，不要按 Grip，稍等片刻。仅抬手不会发送方向指令。

看清文字后再拨动同侧摇杆。松开摇杆让它回中，然后放下手。选项消失几秒后，画面应恢复到之前的模式。如果仍然看不到文字，请勿确认。反馈时请说明场景模式、哪只眼睛的画面受影响，以及转头是否有帮助。请避免剧透。

## 帧率显示

在 Alpha 5 中，打开 Player 的 **Picture → Show FPS in VR**，或在头显中启用 **Settings → Frame stats → Show FPS in VR**。此功能默认关闭。关闭面板并等待约一秒。在第一人称视角下，计数器会跟随头部移动，显示在准星右上方。进入菜单后它会隐藏，返回游戏时重新计数。

| 指标 | 每秒统计的内容 |
| --- | --- |
| Original | 游戏新渲染的左右眼画面。左右眼各一幅合计为一对。 |
| Generated | 由 Native Framegen 新生成并成功提交的帧数。重复提交同一帧不会增加这个数值。 |
| Submitted | 提交给 OpenXR 的立体帧数，包括重复提交的帧。 |

**Hz** 表示 OpenXR 报告的刷新率。请分别读取三列数值。生成帧可能已经使用了最新的原始帧，直接相加前两列可能高估帧率。使用 OFXR 时，**Generated** 显示 `--`。按 **F6** 查看外部帧生成的数据。无法获取读数时请记为 `--`，实测为零时记为 `0`。

**Peak** 显示 OpenXR 在最近五次读数中预测到的相邻立体帧之间最长的间隔。单次 125 ms 的间隔就能暴露一次短暂卡顿，即使平均值已经恢复。

## 已知问题

| 现象 | 建议尝试或反馈的内容 |
| --- | --- |
| 看不到选项文字 | Alpha 2 可尝试[显示完整画面](#查看选项)。在 Alpha 1 中，该手势只能模拟方向键。部分文字可能仍然不可见。 |
| 场景边缘被裁切、制作人员名单重复播放、光源跟随头部移动或镜头短暂钻入地面 | 记录场景模式和当时面向的方向。在场景之间尝试切换到 **Window**。 |
| 腿的位置不对 | 重新居中，在 **Settings → Comfort → Camera height** 里先试 0 cm。 |
| 卡顿、雨景出现画面异常或双手闪烁 | 尝试 **Balanced**。**Performance** 是实验性画质配置。**Light** 可单独降低输出分辨率。 |
| 一只眼睛看到的水面颜色更暗 | 记录是哪只眼睛，以及附近地面是否也有差异。使用 **Balanced** 时也可能出现。 |
| 难以收纳或拾取货物 | 说明用了哪只手、屏幕提示及需要把手伸多远。如果动作让你不舒服，请停止。 |
| 退出后游戏或 VR 仍在运行 | 记录哪一个仍在运行，以及等了多久。两者都关闭后再卸载或更新。额外的模拟器测试中有两次退出较慢，尚待在实际游戏中确认。 |

## 卸载或更新

从游戏菜单退出，等待游戏和 VR 都关闭。把新 ZIP 解压到游戏目录之外，打开 `DS2 VR Player.exe`。核对 **Home** 页显示的文件夹和版本。

> [!IMPORTANT]
> Alpha 5 的 Player 可识别公开发布的 Alpha 4 DLL (`013277d`)。在 **Previous version** 中选择 **Remove**，等到显示 **Not installed** 后再选择 **Install**。切勿覆盖未知的 DLL。

更新前，请关闭游戏、VR 和所有 Player。备份存档。如果 `%LOCALAPPDATA%\ds2vr\fit.json` 存在，请另存一份。Alpha 5 的 Player 会保留并应用 Alpha 2.6 的有效手柄映射。完整且有效的自定义映射优先于简单的 Menu 键设置。更新前已经丢失的配置无法恢复。

| Player 显示的状态 | 操作 |
| --- | --- |
| **Previous version** | 点击 **Remove**，确认文件夹和版本。若要更新，卸载后再点 **Install**。这两步都可以在新版 Player 中完成。 |
| **Installed** | 已安装的版本与当前安装包一致。如需卸载，点击 **Remove** 并确认。 |
| **Another DLL** | 请停止操作，保留原文件，查明是哪个模组安装了它。未列入识别列表的版本可能需要用当时使用的 Player 卸载。 |
| **Not installed** | 首次安装请点击 **Install**。如果你只想卸载，到这里就完成了。 |

Player 只会删除经过验证的 `version.dll`。确认卸载时，它会再次检查旧版文件的大小和 SHA-256，手动安装的版本也一样。如果文件有变动或删除尚未完成，请点击 **Check again**。请勿覆盖来源不明的 DLL。

卸载后，从 Steam 启动原版游戏并确认进度。请保留存放备份和设置的 `%LOCALAPPDATA%\ds2vr` 文件夹。卸载模组不会回滚存档。手动安装或直接从 Steam 启动前，请自行备份存档。

## 分享测试结果

即使一切正常，也欢迎[反馈兼容性测试结果](https://github.com/petonexus/ds2-vr/issues/new?template=compatibility.md)。如果遇到具体问题，请[提交错误报告](https://github.com/petonexus/ds2-vr/issues/new?template=bug_report.md)。请用英语在 GitHub 上反馈。如果无法访问代码仓库，可以在收到测试邀请的会话里回复。

显卡测试约需 15 分钟。沿同一条路线分别试用 **Light** 和 **Medium**，只改变输出分辨率上限。如果第一次感到不适，请跳过第二次。

- 说明 Player 和游戏版本、台式机或笔记本、显卡型号、显存、驱动、头显、连接方式、OpenXR 运行时和实际刷新率（Hz）。
- 在 **Settings → Frame stats** 中查看当前模式、画质配置和渲染比例。关闭面板，记录每次的 [Original、Generated 和 Submitted](#帧率显示)，并描述转头时的感受。使用 OFXR 时，请分别记录 **F6** 显示的输入和输出数据。
- 说明安装、读取存档、游玩、退出和卸载是否顺利。遇到问题时，请提供最简短的复现步骤。

在 **Problems → Startup details** 中，选择 **Copy diagnosis** 前先检查文本。最后记录的步骤无法确认头显中的画面是否有深度感。

如果可以，请使用 **Settings → Report → Mark problem now**。再次启动游戏前保存报告，并在本地检查内容。详细记录功能可选，可能包含手部运动数据。请勿公开发布剧透、个人路径、账号、存档、截图或录像、日志以及支持用的 ZIP 文件。参阅[隐私和敏感问题报告指南](../SECURITY.md#简体中文)。

## 关于项目

[**Petonexus**](https://github.com/petonexus) · [项目介绍](https://github.com/petonexus/ds2-vr/blob/main/README.zh-CN.md) · [Alpha 5 模组源代码](https://github.com/petonexus/ds2-vr-releases/releases/download/r48-alpha.5/DS2-VR-R48-e0a9a9e-Source.zip) (`e0a9a9eb999abd03856b8e8d72f4e0e53c32e72d`) · [游戏许可协议](https://store.steampowered.com/eula/3280350_eula_0)

你需要拥有游戏本体。安装包不包含游戏文件。请查看 Player ZIP 内的 `LICENSE.txt`、`THIRD_PARTY.md` 和 `NOTICES.txt`。这是独立的玩家项目，与 Kojima Productions、Sony Interactive Entertainment 或 Nixxes 没有关联。
