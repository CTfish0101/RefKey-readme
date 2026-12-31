<p align="center">
  <img src="./assets/readme/hero.svg" width="100%" alt="RefKey：把普通键盘变成画师的左手快捷键面板，每个快捷键都印在自己的键帽上">
</p>

<p align="center">
  <a href="#安装"><img src="https://img.shields.io/badge/platform-Windows%2010%2F11%20x64-0078D4.svg" alt="Platform: Windows 10/11 x64"></a>
  <a href="#安装"><img src="https://img.shields.io/badge/platform-macOS%20Universal-000000.svg" alt="Platform: macOS Universal"></a>
  <a href="https://github.com/CTfish0101/RefKey-readme/releases"><img src="https://img.shields.io/badge/version-0.2.2-informational.svg" alt="Version"></a>
</p>

<p align="center">
  <strong>简体中文</strong> | <a href="./README.zh-TW.md">繁體中文</a> | <a href="./README.en.md">English</a> | <a href="./README.ja.md">日本語</a> | <a href="./README.ko.md">한국어</a>
</p>

<p align="center">
  <a href="assets/screenshots/main.png"><img src="assets/screenshots/main.png" alt="RefKey 主界面：左侧场景与固件列表、中间可视化键位图、右侧当前按键的动作编辑" width="100%"></a>
</p>
<p align="center"><sub>点选键位图上的按键即可设置动作，每个快捷键直接印在对应的键帽上；按下打字键随时切回正常输入。</sub></p>

## 为什么做这个

不用另行购置左手小键盘，也不必重新适应陌生硬件与驱动。RefKey 将手头的常规键盘与手柄映射为左手快捷键工具，在可视化键位图上点选按键即可完成设置，每个快捷键直接印在对应的键帽上。

底层改键由 Rust 自研引擎完成，内置在应用内运行，不依赖外部改键进程或虚拟手柄驱动，也无需手写配置文件。

- **支持平台**：Windows 10 / 11 x64、macOS（Apple Silicon 与 Intel 通用版）
- **技术栈**：Tauri 2 + React 19 + TypeScript + Rust
- **运行方式**：纯本地运行，不联网，不上传任何数据
- **功能边界**：聚焦于快捷键映射与可视化配置，不提供宏录制与鼠标手势

## 能做什么

<p align="center">
  <img src="./assets/readme/capabilities.svg" width="100%" alt="RefKey 能力总览：可视化改键、场景自动切换、一键四种动作、键位导入、手柄支持与输入法切换">
</p>

**快捷键映射与可视化配置**

- 单颗物理键可分别绑定单击（点按或持续）、双击（或松开发送 on-release）、长按、组合键（Chord）四种独立动作，减少对额外快捷键的依赖
- 所见即所得的键位图与动作面板：键帽居中横排印出单击与长按动作，左下角显示双击或松开发送动作，右上角以 16 色色标独占标识组合键；点中哪颗键就在右侧直接改键，支持 8 种键帽颜色分组
- 区分「固件层」与「软件场景」：主界面「固件」视图可录入物理按键与旋钮、滚轮、摇杆，并可通过 **KeyPeek（0xFF60 Raw HID）** 读取物理键盘的固件层状态
- 依据当前前台窗口自动切换对应的快捷键方案，未匹配程序回退至全局场景；每个场景支持 Fn 子层级，顶栏可切换多套键盘预设，内置 30%–100% 标准配列、分体配列（左右手与双手视图）及「其他配列」，也可通过键盘编辑器微调键位并另存为自定义布局
- 另配只读提示浮窗（HUD，不可直接点击），用于在创作时对照当前层键位与输入法状态，支持调节缩放、不透明度、贴边位置与出现方式

**快捷键导入与文本解析**

- 自动扫描本机已安装的创作软件配置，未能读取时回退官方默认键位表：CSP、优动漫、Photoshop、Illustrator、InDesign、After Effects、SAI、画世界 Pro、Krita、Affinity（`.afshort`）
- 内置官方默认键位表：Premiere Pro、Blender、3ds Max、Rhino
- 对于图片形式的快捷键表，可通过截图识别文字后直接粘贴，由程序自动解析为结构化键位
- 支持导入 **QMK**（`info.json` + `keymap.c`）、**Vial**（`.vil`）与 **ZMK**（`.keymap` / `.dtsi`）键盘固件配置，附加层可对应导入为场景子层级

**手柄**

- 原生支持 Xbox 手柄，并通过内置 HID 兼容层免额外软件直连 PS5 DualSense、Switch Pro 与 Joy-Con（单只或双手合体视图）
- A/B/X/Y、十字键、摇杆方向、肩键与扳机均可映射，推杆时展开八向方向环并跟随当前 Fn 层变化
- 可调双摇杆 4/8 向模式、同轴消解、触发深度与拨片键码；接入或断开手柄时，主画布自动在手柄与键盘键位图之间切换
- 支持为单击、长按与组合键配置独立震动反馈（含 Switch HD Rumble 与 DualSense 物理手柄震动调校）以及 Switch 玩家指示灯

**输入法**

- 仅依据「场景与打字键」状态控制输入法：映射到软件场景时自动锁定英文输入状态，切回打字层、暂停映射或停止引擎时恢复原有输入法（支持中文与日文）；全局场景可单独选择是否接管

## 它怎么工作

RefKey 将界面配置与自研按键映射引擎集成在同一应用内。程序根据当前前台窗口自动切换对应方案，将键盘与手柄输入映射为单击、双击、长按、松开发送或组合键，并联动切换输入法状态。

## 安装

从 [Releases](https://github.com/CTfish0101/RefKey-readme/releases) 下载对应平台的安装包即可安装使用。

**Windows（`RefKey_0.2.2_x64-setup.exe`）**

- 默认安装至 `%ProgramFiles%\RefKey`，安装与运行需要管理员权限，以确保在高权限创作软件中正常响应按键，并在升级或卸载时完整退出应用。
- 不依赖也不安装第三方虚拟驱动；若从旧版升级，应用内提供旧版残留清理与 ViGEmBus 可选卸载入口。
- 卸载走 Windows「设置 → 应用」，卸载程序会同步退出应用并清理开机自启项。

> 键盘捕获依赖 Windows 底层钩子，部分安全软件会拦截；遇到按键无响应，把 RefKey 加入安全软件白名单。

**macOS（`RefKey_0.2.2_universal.dmg`）**

- 通用版同时支持 Apple Silicon 与 Intel Mac；打开 `.dmg` 后将 RefKey 拖入「应用程序」文件夹即可。
- 首次启动请按引导在「系统设置 → 隐私与安全性」中授予**辅助功能**与**输入监控**权限；若系统提示来自身份不明开发者，可在「隐私与安全性」中点击「仍要打开」。

## 声明

RefKey 为个人项目，与 Adobe、CELSYS、Autodesk、Maxon、Rhino、Microsoft、Sony、Nintendo 等公司无任何隶属或背书关系。
文中出现的软件名称与商标仅用于说明兼容范围，归各自所有者所有。
