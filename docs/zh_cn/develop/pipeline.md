# 当前 Pipeline JSON 汇总

本文汇总项目当前 `assets/resource/base/pipeline/` 中的 Pipeline JSON，以及界面配置中关联的任务入口。内容对应仓库现有配置；节点描述和执行路径以 JSON 文件为准。

## 界面任务入口

[assets/interface.json](../../../assets/interface.json) 配置了 Linux 桌面端控制器，加载 `./resource/base`，并暴露以下四个任务：

| 界面任务 | 入口节点 | 对应文件 |
| --- | --- | --- |
| 合成脑啡肽 | `SynthesizedEndorphins` | [SynthesizedEndorphins.json](../../../assets/resource/base/pipeline/SynthesizedEndorphins.json) |
| 经验采光 | `Experience` | [experience.json](../../../assets/resource/base/pipeline/experience.json) |
| 纽带采光 | `Bond` | [bond.json](../../../assets/resource/base/pipeline/bond.json) |
| 清理通信证任务 | `Permit_icon` | [Permit.json](../../../assets/resource/base/pipeline/Permit.json) |

## 各文件内容

### `experience.json`

经验采光流程的主要入口及战斗步骤：

`Experience` → `DriverSeatExperience` → `SunLight_icon` → `Get_max_sunlight` → `Experience_icon` → `BeginIcon` → `P_icon`

- 通过 OCR 查找“驾驶席”“采光”“进入”“开始战斗”等文字并点击。
- `Get_max_sunlight` 执行从屏幕右侧到左侧的滑动。
- `BeginIcon` 点击后等待 1000 毫秒。
- `P_icon` 发送键码 `25`，随后引用公共节点 `EnterContinue`。
- 后续 `EnterContinue`、`End_icon` 等节点定义在 [bank.json](../../../assets/resource/base/pipeline/bank.json)。

### `bond.json`

纽带采光流程：

`Bond` → `DriverSeatBond` → `SunLightIconBond` → `GetBond` → `BondIcon` → `BeginIcon`

- 前几个节点通过 OCR 查找“驾驶席”或“采光”并点击。
- `BeginIcon` 没有定义在本文件中，而是在 `experience.json` 中；运行时依赖资源目录中的节点可以互相引用。
- `BondIcon` 的 OCR 区域设为 `[0, 0, 0, 0]`，表示全屏识别“进入”。

### `SynthesizedEndorphins.json`

合成脑啡肽流程：

`SynthesizedEndorphins` → `Endorphins_icon` → `Max_icon` → `ConfirmBank`

- 使用模板匹配点击脑啡肽图标和最大化图标。
- 模板分别来自 `image/endorphins/endorphins_icon.png` 和 `image/endorphins/max_icon.png`。
- `ConfirmBank` 定义在 [bank.json](../../../assets/resource/base/pipeline/bank.json)，通过 OCR 查找确认按钮。

### `Permit.json`

通信证任务流程：

`Permit_icon` → `Task_icon` → `Clear_dailytask1` → `Clear_weeklytask` → `Clear_timelytask`

- `Permit_icon` 使用 `image/permit/permit_icon.png` 模板查找入口。
- `Task_icon` 通过 OCR 识别“任务”及英文、繁体中文、韩文对应文字。
- 后续三个节点描述为清理每日、每周及限时任务。
- `Clear_dailytask1`、`Clear_weeklytask` 和 `Clear_timelytask` 目前均使用全屏 ROI `[0, 0, 0, 0]` 和空字符串 `expected`；最后一个节点没有启用后续跳转。

### `bank.json`

此文件提供多个流程共用的返回、按键和结算节点，不是 `interface.json` 中单独列出的任务入口：

- `Bank`、`ClickBank`：点击指定屏幕坐标。
- `EnterBank`、`EscBank`、`SpaceBank`：按键操作；其中 `EscBank` 和 `SpaceBank` 的 `key` 数组当前为空。
- `ConfirmBank`：全屏 OCR 查找“确认”及其英文、繁体中文、韩文文本。
- `EnterContinue`：发送键码 `28`，随后在 `End_icon` 和 `P_icon` 之间检查候选节点。
- `End_icon`：使用 `image/sumLight/victory.png` 模板识别结算画面，发送键码 `32`，再跳转到 `ConfirmBank`。

### `mirrorDungeon/move.json`

定义镜像迷宫移动节点，但当前没有配置为界面任务入口：

- `MoveLeft`：发送键码 `105`。
- `MoveRight`：发送键码 `106`。
- `MoveForward`：发送键码 `103`。

三个节点均继续引用 `bank.json` 中的 `EnterContinue`。

## 当前配置中值得留意的内容

- `Permit.json` 中三个清理节点的空 `expected`、全屏识别区域，以及 `Clear_timelytask` 未设置 `next`，看起来仍是待补充的配置。
- `bond.json` 的 `BondIcon` 使用全屏 OCR；`GetBond` 当前识别的文字仍是“采光”。
- `bank.json` 的 `EscBank` 和 `SpaceBank` 尚未填写按键码。
- `interface.json` 的 GitHub 地址仍指向 MaaPracticeBoilerplate 模板仓库，版本为 `0.0.1`。
