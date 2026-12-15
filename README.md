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
<p align="center"><sub>面板浮在屏幕上，键帽就是键位表；按下打字键随时切回普通键盘。</sub></p>

## 为什么做这个

想找一块顺手的小键盘，挑了半天没下手——也不想为了几个按键重新适应一套硬件和软件。RefKey 把这些动作收进一块贴在屏幕上的面板：**每个快捷键，印在它自己的键帽上**。

底层用的是 [kanata](https://github.com/jtroo/kanata) 输入引擎，但它对你完全不可见：不写 kbd 配置，不用单独安装，不用手动起进程——安装包里已经带好。

- **Windows 10 / 11 x64**
- Tauri 2 + React 19 + TypeScript + Rust
- 全部本地运行，不联网、不上传任何数据

## 能做什么

<p align="center">
  <img src="./assets/readme/capabilities.svg" width="100%" alt="RefKey 能力总览：键位表面板、场景自动切换、一键四种动作、键位导入、手柄支持与输入法切换">
</p>

**键位、固件与场景**

- 引擎连上后键盘就是键位表；键帽居中横排显示单击 / 长按，左下角显示双击（或松开发送），右上角色标独占标识组合键，支持 8 种键帽颜色
- 单击支持「点按 / 持续」切换，动作卡片支持「双击 / 松开发送（on-release）」
- 区分「固件层」与「软件场景」：主画面「固件」视图可录入物理按键与旋钮 / 滚轮 / 摇杆，支持通过 **KeyPeek（0xFF60 Raw HID）** 跟随键盘固件切层
- 场景按前台进程名自动切换，场景下可建「子层级」（按 Fn 进入）；支持多键盘预设顶栏热切，内置 30%–100% 标准配列、分体配列（左右手 / 双手视图）与「其他配列」，也可用键盘编辑器微调按键并另存自定义布局
- 浮窗 HUD 可调缩放、不透明度、贴边落点与出现方式，也能显示当前输入法状态

**快捷键从哪来**

- 本机配置扫描 + 官方默认回退：CSP、优动漫、AE、PS、AI、ID、SAI
- 官方默认键位：PR、Blender、3ds Max、Rhino
- 读得到本机配置就用你自己的，读不到回退官方默认；截图 OCR 出来的文字也能炼成快捷键
- 支持导入 **QMK**（`info.json` + `keymap.c`）、**Vial**（`.vil`）、**ZMK**（`.keymap` / `.dtsi`）固件配置，附加层可导入为子层级

**手柄**

- Xbox / PS / Switch 都能用，内置桥接层无需额外安装 BetterJoy；Joy-Con 可选单手或双手视图
- A/B/X/Y、十字键、摇杆方向、肩键、扳机都能映射，推杆展开八向方向环并跟随当前 Fn 层
- 双摇杆 4/8 向、同轴消解、触发深度、拨片键码可调；连上手柄自动换成手柄键位图，断开自动切回键盘
- 支持单击 / 长按 / 组合键独立震动反馈（含 Switch HD Rumble 与 DualSense 物理手柄震动调校）与 Switch 玩家灯

**输入法**

- 只认「场景 + 打字键」：映射到场景时把前台输入法锁定为英文，进入打字层或暂停 / 停止引擎时还原到接管前的输入法（中文、日文都行）；全局（没匹配到软件）场景可单独选择是否接管

## 它怎么工作

Tauri 壳负责面板和设置界面，Rust 引擎把固件层与场景键位表翻译成 kanata 配置并监听当前进程：进程名决定使用哪套场景，按键经引擎映射到单击、双击、长按、松开发送或组合键，输入法状态随之切换。引擎是独立的提权进程，安装时已配好。

## 安装

到 [Releases](https://github.com/CTfish0101/RefKey-readme/releases) 下载，双击安装。

- 装到 `%LOCALAPPDATA%\Programs\RefKey`，**要求管理员权限**：输入引擎是独立的提权进程，只有管理员才停得掉它，否则升级/卸载会留下占用中的 `kanata.exe`。
- 安装时会尝试静默安装虚拟手柄驱动 ViGEmBus：只有 PS / Switch 手柄（需桥接成 XInput）才用得上，Xbox 手柄不需要。装失败不影响本体，可在「手柄」卡片里手动装。
- 卸载走「设置 → 应用」，会一并收掉引擎进程。

> 键盘捕获依赖 Windows 底层钩子，个别安全软件会拦截；遇到按键无响应请把 RefKey 加入白名单。


## 声明

RefKey 是个人项目，与 Adobe、CELSYS、Autodesk、Maxon、Rhino、Microsoft、Sony、Nintendo 等公司无任何隶属或背书关系。
文中出现的软件名与商标仅用于说明兼容性，归各自所有者所有。
