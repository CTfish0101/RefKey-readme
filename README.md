<p align="center">
  <img src="./assets/readme/hero.svg" width="100%" alt="RefKey：把普通键盘变成画师的左手快捷键面板，每个快捷键都印在自己的键帽上">
</p>

<p align="center">
  <a href="#安装"><img src="https://img.shields.io/badge/platform-Windows%2010%2F11%20x64-0078D4.svg" alt="Platform: Windows 10/11 x64"></a>
  <a href="https://github.com/CTfish0101/RefKey-readme/releases"><img src="https://img.shields.io/badge/version-0.1.3-informational.svg" alt="Version"></a>
</p>

<p align="center">
  <a href="assets/screenshots/main.png"><img src="assets/screenshots/main.png" alt="RefKey 主界面：左侧场景与固件列表、中间键位表、右侧当前按键的行为编辑" width="100%"></a>
</p>
<p align="center"><sub>面板常驻于屏幕，键帽即键位图；按下打字键即可随时切回正常输入。</sub></p>

## 为什么做这个

为了避免在桌面额外放置一块左手小键盘，也不必为少数快捷键重新适应一套陌生硬件与驱动，RefKey 将键位面板直接呈现在屏幕上，每个快捷键都印在对应的键帽位置。

底层输入映射基于 [kanata](https://github.com/jtroo/kanata) 引擎，但程序已将其集成在安装包内，无需手动编写 .kbd 配置文件，也无需单独安装或启动进程。

- **支持平台**：Windows 10 / 11 x64（暂无适配 macOS 或 Linux 的计划）
- **技术栈**：Tauri 2 + React 19 + TypeScript + Rust
- **运行方式**：全部本地运行，不联网，不上传任何数据
- **功能边界**：仅聚焦于快捷键映射与可视化键位提示，不提供宏录制与鼠标手势功能

## 能做什么

<p align="center">
  <img src="./assets/readme/capabilities.svg" width="100%" alt="RefKey 能力总览：键位表面板、场景自动切换、一键四种动作、键位导入、手柄支持与输入法切换">
</p>

**键位、固件与场景**

- 引擎连接后键盘即作为快捷键面板使用；键帽居中横排显示单击与长按动作，左下角显示双击（或松开发送）动作，右上角色标用于标识组合键，支持 8 种键帽颜色分组
- 单击动作支持在「点按」与「持续」间切换；动作面板支持配置「双击」或「松开发送（on-release）」
- 区分「固件层」与「软件场景」：主界面「固件」视图可录入物理按键与旋钮、滚轮、摇杆，并支持通过 **KeyPeek（0xFF60 Raw HID）** 读取键盘固件切层状态
- 依据当前前台进程名自动切换对应软件场景，每个场景下可建立 Fn 子层级；支持在顶栏切换多套键盘预设，内置 30%–100% 标准配列、分体配列（左右手与双手视图）及「其他配列」，亦可通过键盘编辑器微调键位并另存为自定义布局
- 悬浮 HUD 面板支持调节缩放、不透明度、贴边停靠位置与出现方式，并可同步显示当前输入法状态

**快捷键来源与导入**

- 本机配置扫描与官方默认表回退：CSP、优动漫、AE、PS、AI、ID、SAI（可读取本机配置时优先使用用户既有设置，未能读取时回退至官方默认键位）
- 内置官方默认键位表：PR、Blender、3ds Max、Rhino
- 支持解析截图 OCR 识别出的快捷键文本，将其整理为结构化键位表
- 支持导入 **QMK**（`info.json` + `keymap.c`）、**Vial**（`.vil`）与 **ZMK**（`.keymap` / `.dtsi`）固件配置，其中的附加层可对应导入为场景子层级

**手柄**

- 支持 Xbox、PlayStation 与 Switch 手柄，内置 HID 兼容桥接层，无需额外安装 BetterJoy；Joy-Con 支持单只与双手合体视图
- A/B/X/Y、十字键、摇杆方向、肩键与扳机均可绑定映射，推杆时展开八向方向环并跟随当前 Fn 层变化
- 支持调整双摇杆 4/8 向模式、同轴消解、触发深度与拨片键码；接入或断开手柄时，主画布自动在手柄与键盘键位图之间切换
- 支持为单击、长按与组合键配置独立震动反馈（含 Switch HD Rumble 与 DualSense 物理手柄震动调校）以及 Switch 玩家指示灯

**输入法**

- 仅依据「场景与打字键」状态管理输入法：映射到软件场景时将前台输入法锁定为英文，进入打字层、暂停映射或停止引擎时恢复接管前的输入法（支持中文与日文输入法）；未匹配到具体软件的全局场景可单独配置是否接管

## 它怎么工作

Tauri 桌面壳负责呈现面板与设置界面，Rust 后端将固件层与场景键位编译为 kanata 配置并持续监听前台进程：当前进程名决定激活哪套场景，按键输入经引擎映射为单击、双击、长按、松开发送或组合键，输入法状态随之联动。输入引擎作为独立提权进程运行，随安装包一并配置完成。

## 安装

从 [Releases](https://github.com/CTfish0101/RefKey-readme/releases) 下载安装包，双击运行即可。

- 默认安装至 `%LOCALAPPDATA%\Programs\RefKey`，安装过程需要管理员权限：输入引擎以独立提权进程运行，需管理员权限才能在升级或卸载时正常结束 `kanata.exe` 进程。
- 安装时会尝试静默安装虚拟手柄驱动 ViGEmBus（仅 PS 与 Switch 手柄桥接为 XInput 时需要，Xbox 手柄无需此驱动）；若安装失败不影响软件本体使用，后续可在「手柄」设置卡片中手动安装。
- 卸载请通过 Windows「设置 → 应用」执行，卸载程序会同步停止并清理引擎进程。

> 键盘捕获依赖 Windows 底层钩子，部分安全软件可能会进行拦截；若遇按键无响应，请将 RefKey 加入安全软件白名单。

## 声明

RefKey 为独立个人项目，与 Adobe、CELSYS、Autodesk、Maxon、Rhino、Microsoft、Sony、Nintendo 等公司无任何隶属或背书关系。
文中出现的软件名称与商标仅用于说明兼容范围，归各自所有者所有。
