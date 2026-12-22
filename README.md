# 级联图鉴 · Cascade Guide

《非生物因素》（Abiotic Factor）的游戏内中文地图和物品图鉴。按 **M** 找路，打开背包，鼠标指着物品按 **Z** 查它从哪来、能做什么。

## 下载与安装

两个安装包都用于 Windows 64 位，按你平时从哪里启动游戏选一个。**Steam 玩家不用下载 XGP 包，已装 0.5.6 的也不用更新。**

| 游戏从哪儿装的 | 下载安装包 | 装好后从哪启动 |
| --- | --- | --- |
| Steam | [Steam 版 EXE](https://github.com/du926/AbioticFactor-CascadeGuide/releases/download/v0.5.6/CascadeGuide-0.5.6-Setup.exe) | Steam |
| PC Game Pass（XGP）或微软商店 | [XGP 电脑版 EXE · 测试版](https://github.com/du926/AbioticFactor-CascadeGuide/releases/download/v0.5.6-xgp.1/CascadeGuide-0.5.6-XGP-test-Setup.exe) | Xbox 应用 |

退出游戏，双击下载的 EXE，确认安装目录。看到「安装校验完成」后正常启动游戏，进存档按 **M** 打开地图。首次安装自带 UE4SS。

**XGP 没找到游戏？** 在 Xbox 应用里打开游戏安装目录，进入 `Content\AbioticFactor\Binaries\WinGDK`，在安装器里选其中的 `AbioticFactor-WinGDK-Shipping.exe`。不用改文件名。Xbox 主机和云游戏不适用。

单人和联机都装玩家端，谁想用地图谁装。[更新记录](https://github.com/du926/AbioticFactor-CascadeGuide/releases) · [反馈问题](https://github.com/du926/AbioticFactor-CascadeGuide/issues)

![级联实验室任务导航，地图上显示黄线和方向箭头，右侧列出途经地点](map.png)

## 地图

按 **M** 打开地图，点「定位当前任务」跟着黄线走。换楼层、坐电梯或穿过传送门时，看右边的分段路线。橙色路段通常需要自己操作机关或越过障碍。

想去别处，直接在地图上**右键点目的地**。左键拖动，滚轮缩放，中键清空路线。**F4** 开关小地图，小地图上方始终是你面朝的方向。

<details>
<summary>找不到拿小麦换宝石的那台交换机？</summary>

在地图里搜「转换器」，选「小麦换宝石」。每台交换机都写了能换什么，下面一行是房间位置。

![交换机搜索结果，按交换材料和所在房间区分](exchange.png)

</details>

## 物品和怪物

**F3** 打开图鉴，可以搜物品名，也可以搜怪物名。目前收录 1,610 个物品条目。

比如做大师套，搜「大师套」，从配方点进「交响乐作曲家头部」，再看怪物掉落和起雾条件。找到想去的地点，点地名或把鼠标放上去按 **G** 就能导航。

在图鉴里按 **R** 看配方，**U** 看用途。带下划线的词都能点，按退格键回到上一页。

## 独立服务器

[专服门禁同步组件 · v0.3.1](https://github.com/du926/AbioticFactor-CascadeGuide/releases/download/v0.5.6/CascadeGuideServer-0.3.1-Setup.exe)（可选）

仅供 Windows 专服服主使用。保存并关服，运行专服安装包，确认专服目录后重新开服。它会把部分门禁状态同步给队友，玩家端仍需各自安装。已经装过 0.3.1 的服主不用重装。

## 反馈

遇到导航把你带回原地、指错楼层或卡在锁门前，欢迎[提个 Issue](https://github.com/du926/AbioticFactor-CascadeGuide/issues/new)。说一下从哪儿出发、要去哪儿、卡在哪儿，最好带一张按 M 展开的地图截图。

感谢 [Abiotic Factor Wiki](https://abioticfactor.wiki.gg/) 社区和 [AF-UE4SS](https://github.com/igromanru/AF-UE4SS) 的维护者。图鉴中改写的 Wiki 内容沿用 CC BY-SA 4.0 许可。 [资料来源](SOURCES.txt) · [UE4SS 许可](UE4SS-LICENSE.txt)
