# NanoVNA-DipStick 简体中文版（NanoVNA-H4）

![License](https://img.shields.io/badge/License-GPL--3.0-blue.svg)

![Firmware](https://img.shields.io/badge/Firmware-DT--1.17-green.svg)

![Hardware](https://img.shields.io/badge/Hardware-NanoVNA--H4-orange.svg)



![Language](https://img.shields.io/badge/Language-%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87-red.svg)

**NanoVNA-DipStick** 是把 NanoVNA-H4 变成便携天线分析仪的固件：接口朝上握持，选波段、读驻波，校准有箭头一步步指引。本仓库是 [HamRadioDude/NanoVNA-DipStick](https://github.com/HamRadioDude/NanoVNA-DipStick) **DT-1.17** 的**简体中文汉化版**——在源码层把界面文案替换为中文，用内嵌中文点阵字库渲染；测量、校准等全部算法与原版一致。

- 上游原版：[HamRadioDude/NanoVNA-DipStick](https://github.com/HamRadioDude/NanoVNA-DipStick)（DT-1.17）
- 汉化：BI4MTI（[sdsxjack](https://github.com/sdsxjack)）
- 许可证：GPL-3.0（与原版相同）

![界面一览](docs/screenshots/overview.png)

主菜单 · 天线检查 · 单频点模式 · 馈线检测

![三种图表](docs/screenshots/charts.png)

驻波比图 · 史密斯圆图 · R + jX 图（底键为「切换」）

## 汉化范围

| 页面                      | 汉化内容                                                                                     |
| ----------------------- | ---------------------------------------------------------------------------------------- |
| 主菜单                     | 菜单项、首次使用提示、校准状态                                                                          |
| 天线检查                    | 驻波大读数与四档评级、最佳驻波、阻抗、2:1 带宽、频段两端驻波、加长/剪短提示、未检测到天线等提示                                       |
| 多频段扫描                   | 各频段分组、最佳频率与驻波、评级                                                                         |
| 单频点模式                   | 单频点、驻波、测量中…、频率、步进、阻抗、串联电感/电容、谐振、回波损耗、|Z| 相位 Q、驻波表、未校准提示                                  |
| 驻波比图 / 史密斯圆图 / R + jX 图 | MARKER 点读数（阻抗、回波损耗）、提示语、底键「切换」、未校准提示                                                     |
| 馈线检测                    | 默认公制「米」（可切「英尺」）、馈线类型、VF、自定义 VF、损耗表（/100 米、/100 英尺）、远端开路/短路判定与各类错误提示                      |
| 保存结果                    | 空状态说明、对比、删除与确认删除                                                                         |
| 校准                      | 步骤 1/3～3/3、范围（全频段 / 仅当前频段）、校准件名称（开路 / 短路 / 负载）、错误提示、完成与未保存页、重做/忽略/重新测量                   |
| 高级功能                    | 史密斯圆图、R + jX 图、同轴测试（步骤、长度输入、Z0/VF 结果、异常与错误提示）                                            |
| 设置                      | 主题（默认 / 红色 / 白色 / 绿色 / 橙色）、亮度、屏幕方向、旋钮方向、触摸校准、参考阻抗、ITU 分区、信号源芯片、备份到 SD 卡、从 SD 卡恢复、固件更新、关于 |
| 关于页                     | 社区与汉化说明、Issues 反馈指引、GitHub 二维码；连点 5 次出现右上角彩蛋印章「杰克 认证」                                    |

**尚未汉化**：点击顶部标题进入的「帮助」页、频率输入数字键盘（后续专项处理）。

![校准流程](docs/screenshots/calibrate.png)

![设置页](docs/screenshots/settings.png)

## 界面与用词说明

- **馈线检测默认使用公制「米」**，损耗表后缀为 `/100米`；切到「英尺」后显示 `/100英尺`。
- **主题按配色命名**：默认、红色、白色、绿色、橙色（对应原版 DT、NIGHT、DAY、PHOSPHOR、CB SAFE）；配色本身未改动。
- **设置项名称**：`Screen` → 屏幕方向（值：接口朝上 / 翻转），`Generator chip` → 信号源芯片（Si5351 / MS5351 / SWC5351）。
- **保留原样的内容**：`DT` 标识、`DipStick`、`MARKER 点`、`VF`、`Z0`、`PORT 1`、`FREQ`、各型号名等。
- **关于页改版**：删除原版的 GPL 段落、字体与预设署名、致谢与赞助二维码，改为社区与汉化说明、Issues 反馈指引，并放置两个 GitHub 二维码：
  - 左「DipStick社区原版」→ `https://github.com/HamRadioDude/NanoVNA-DipStick`
  - 右「BI4MTI汉化版」→ `https://github.com/sdsxjack/NanoVNA-DipStick-CN`
  - 原版 `DUDE APPROVED` 彩蛋印章改为右上角「杰克 认证」（在关于页连点 5 次）。

![关于页](docs/screenshots/about.png)

## 下载

在 [Releases](../../releases) 下载最新固件：

| 文件                       | 说明                                 |
| ------------------------ | ---------------------------------- |
| `NanoVNA-H4_CN-1.17.bin` | **NanoVNA-H4 专用**（STM32F303，4 英寸屏） |

- 大小：181,768 字节
- SHA-256：`e0998a00e226fc62a11a25398cb2c36980c76f0ca6ce3d1531478735ce086cc4`
- 刷入前请核对校验值；**不要**把本文件刷到 NanoVNA-H（2.8 寸）、NanoVNA-F V2 / V3 或其他机型。

> **刷入前必读（Flash 空间）**  
> 原版固件的镜像必须结束在 `0x08023800`（原厂 NanoVNA-D 校准槽 0 起点）之前。中文版因字库与字符串表增大，镜像为 181,768 字节，超出了这条上限，因此链接脚本的上限已放宽到 `0x0802D800`（DipStick 自己的配置 / 校准区起点）。  
> **从原厂 NanoVNA-D 首次刷入本中文版，会擦除 `0x08023800` 起的原厂校准槽**，之后无法再自动导入卖家的工厂校准；**从已在用 DipStick 的机器升级**，`0x0802D800` 起已有的校准与设置不受影响。  
> 首次刷入前请按下面的步骤**备份整片 Flash**。固件刷写本身是安全的：DFU 模式固化在芯片里，刷坏了也能重新刷回备份。

## 刷入固件

使用 `dfu-util` 即可（适用于所有 H4；Windows 用 [dfu-util 发布包](https://dfu-util.sourceforge.net/releases/)，并为「STM32 BOOTLOADER」安装 WinUSB 驱动，可用 [Zadig](https://zadig.akeo.ie/)）。

### 1. 进入 DFU（更新）模式

屏幕保持全黑。任选一种：

- 正在运行中文版 / DipStick：设置 → 固件更新（连按两次）
- 原厂固件首次刷入：CONFIG → EXPERT SETTINGS → DFU → RESET AND ENTER DFU
- 或按住旋钮键（jog）再开机
- 或用串口终端连接设备（如 `screen /dev/cu.usbmodem*`），输入 `reset dfu` 回车

确认设备已就绪：

```bash
dfu-util -l
# 应能看到 [0483:df11]
```

### 2. 备份整片 Flash（重要）

```bash
dfu-util -d 0483:df11 -a 0 -s 0x08000000:262144 -U h4-backup.bin
```

### 3. 烧录

```bash
dfu-util -d 0483:df11 -a 0 -s 0x08000000:leave -D NanoVNA-H4_CN-1.17.bin
```

### 4. 刷入之后

- 关机再开机；若无法启动，按住旋钮键开机进入 DFU，刷回 `h4-backup.bin` 即可。
- 进入 设置 → 信号源芯片，确认与本机一致（多数新款 H4 为 `MS5351`；硬件版本 `4.4_ZK` 为 `SWC5351`）。升级有时会重置该项。
- 若画面方向或旋钮方向不合手，在 设置 → 屏幕方向 / 旋钮方向 中调整。

## 从源码编译

需要：

- Arm GNU Toolchain **13.2.rel1**（`arm-none-eabi-gcc`）
- GNU Make
- Python 3 + Pillow（仅在修改译文、重新生成汉化资源时需要；`pip install -r tools/requirements.txt`）

仓库中已包含生成好的字符串表与字库，可直接编译：

```bash
make TARGET=F303 -j4
# 产物：build/H4.bin
```

修改 `loc/zh.json` 后需先生成资源，再编译：

```bash
python tools/zh_build.py
make TARGET=F303 -j4
```

说明：

- `tools/zh_build.py` 默认读取 Windows 字体 `C:/Windows/Fonts/msyh.ttc` / `msyhbd.ttc`；其他系统请用环境变量 `ZH_FONT` / `ZH_FONT_BOLD` 指向本机中文字体。
- `Makefile` 已把生成的 `vna_modules/dt_zh_font.c`、`vna_modules/dt_zh_strings.c` 加入编译，并开启 `USE_LTO = yes`。
- H4 链接脚本 `NANOVNA_STM32_F303/STM32F303xC.ld` 的镜像上限已改为 `0x0802D800`（原因见上文「刷入前必读」）。
- 固定 RAM 占用 32,752 / 32,768 字节，余量很小；加功能或加字前请留意。
- PC 模拟器回归（开发用，需要 `zig cc`，按机器改 `tools/sim/build_zh_sim.sh` 里的 `ZIG` 路径）：`bash tools/sim/build_zh_sim.sh`，输出 116 张 320×480 截图到 `tools/sim/out_png/`，并检查无文字溢出（当前 116 张全部通过，0 失败）。

## 汉化机制

- **唯一数据源** `loc/zh.json`：
  - `strings`：287 条固定词条（英文原文 → 中文）；
  - `patterns`：23 条动态拼接模式（如 `saved` → `N 条`、`/100ft` → `/100英尺`、`STEP … OF 3` → `步骤 …/3`）；
  - `title_chars`：需要 24px 大号字形的 18 个标题字。
- 源码保留英文原文作键，`dt_text()` / `dt_text_width()` 统一调用 `dt_tr()` 查表；`dt_tr()` 先精确匹配，再按前后缀模式拼接动态文案（128 字节静态缓冲）。
- **冲突词用上下文键**：键前加 `\x01` 前缀，例如 `\x01OPEN` → 开路、`\x01SHORT` → 短路、`\x01LOAD` → 负载、`\x01BAND` → 全频段、`\x01COAX` → 馈线类型、`\x01OK` → 已完成、`\x01DT` → 默认（只翻译主题值，不影响左上角 `DT` 标识）。
- **硬件符号直接写原始字节**（否则字库查表不命中）：`\x7f` = Ω、`\x80` = 分隔中点、`\x81` = 负号按键符号。
- **字库**：由 `tools/zh_build.py` 生成 1-bit 点阵，共 433 个汉字（12px 小字与 16px 正文全量）+ 17 个 24px 标题字形（`dt_zh12` / `dt_zh16` / `dt_zh24`）。
- **渲染回退**：12px 小字优先取 12px 字形，标题优先取 24px 字形，其余一律用 16px 字形；中文字形为全角字宽，长句在源码中按语义逐行排版以避免溢出和孤字换行。
- **二维码**：`tools/dtqr.py`（segno）生成 29×29、纠错等级 L 的点阵，写入 `vna_modules/dt_qr.c`。
- 随版本发布的 `汉化资料包.zip` 包含 `汉化词条总表.csv`、`汉化词条对照表.md`、`动态文案模式.csv`、`NanoVNA-DipStick-CN-汉化移植指南.md` 与 `项目总结.md`，可用于移植到其他版本或交由 AI 继续汉化。

## 目录结构（汉化相关）

| 路径                                               | 说明                                        |
| ------------------------------------------------ | ----------------------------------------- |
| `loc/zh.json`                                    | 译文数据源（词条、动态模式、标题字表）                       |
| `tools/zh_build.py`                              | 由 `zh.json` 生成字符串表与中文字库                   |
| `vna_modules/dt_zh_strings.c/.h`                 | 生成：译文表与 `dt_tr()`                         |
| `vna_modules/dt_zh_font.c/.h`                    | 生成：12 / 16 / 24px 中文点阵与索引                 |
| `vna_modules/dt_gfx.c`                           | UTF-8 解码、字形回退、`dt_text` / `dt_text_width` |
| `vna_modules/dt_screens.c`                       | 各页面布局、中文断行、关于页与彩蛋印章                       |
| `vna_modules/dt_ui.c`                            | 界面状态、校准、SD 备份提示、同轴测试、彩蛋触发                 |
| `vna_modules/dt_qr.c/.h`、`tools/dtqr.py`         | 关于页两个 GitHub 二维码                          |
| `tools/sim/dt_sim.c`、`tools/sim/build_zh_sim.sh` | PC 模拟器与 116 张截图回归                         |
| `NANOVNA_STM32_F303/STM32F303xC.ld`              | 链接脚本（镜像上限 `0x0802D800`）                   |
| `Makefile`                                       | 加入生成文件、开启 LTO                             |
| `docs/screenshots/`                              | README 配图                                 |

## 已知限制

- 「帮助」页与频率输入数字键盘尚未汉化（仍为英文）。
- 仅适用于 **NanoVNA-H4**；其它机型请使用对应原版或上游版本。
- 中文版镜像 181,768 字节，超过原版 145,408 字节的保护线，首次从原厂刷入会擦除原厂校准槽（详见上文）。
- 固定 RAM 32,752 / 32,768 字节，后续功能扩展空间有限。
- 中文字体为 1-bit 点阵（取自微软雅黑），12px 文字边缘为点阵风格。

## 反馈

- **固件功能、测量、界面逻辑等问题**：请到上游 [HamRadioDude/NanoVNA-DipStick Issues](https://github.com/HamRadioDude/NanoVNA-DipStick/issues) 提交。
- **汉化、译文、中文排版问题**：请到本仓库 [Issues](../../issues) 提交。

## 致谢

- [HamRadioDude/NanoVNA-DipStick](https://github.com/HamRadioDude/NanoVNA-DipStick)（Dude Tested and Friends）
- [DiSlord/NanoVNA-D](https://github.com/DiSlord/NanoVNA-D)
- [ttrftech/NanoVNA](https://github.com/ttrftech/NanoVNA)（edy555）
- 以及所有测试、反馈和建议的 HAM 朋友们

## License

本固件及其汉化源码基于 GPL-3.0 发布，详见 [LICENSE](LICENSE)。

---

## English (short)

Simplified Chinese localization of [NanoVNA-DipStick](https://github.com/HamRadioDude/NanoVNA-DipStick) **DT-1.17** for the **NanoVNA-H4** (STM32F303, 4" screen). All on-screen strings are translated in the source and rendered with embedded 1-bit CJK glyphs (12/16/24 px, 433 Han characters); measurement and calibration code is unchanged. The About page shows two GitHub QR codes (upstream and this localization) and a hidden seal.

- **Firmware**: `NanoVNA-H4_CN-1.17.bin` — 181,768 bytes, SHA-256 `e0998a00e226fc62a11a25398cb2c36980c76f0ca6ce3d1531478735ce086cc4` (Releases).
- **Warning**: the Chinese build is larger than the stock 0x08023800 limit; flashing it over the stock NanoVNA-D firmware erases the factory calibration slot at 0x08023800. Back up the full flash first with `dfu-util -d 0483:df11 -a 0 -s 0x08000000:262144 -U h4-backup.bin`. DipStick's own settings/calibration area (from 0x0802D800) is untouched.
- **Not yet translated**: the Help page (tap a screen title) and the frequency-entry keypad.
- **Build**: `python tools/zh_build.py && make TARGET=F303 -j4` (Arm GNU Toolchain 13.2).
- **Credits**: upstream firmware by Dude Tested and Friends, based on NanoVNA-D by DiSlord and the original NanoVNA by edy555. Chinese localization by BI4MTI ([sdsxjack](https://github.com/sdsxjack)). GPL-3.0.
