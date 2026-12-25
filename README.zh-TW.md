<p align="center">
  <img src="./assets/readme/hero-zh-TW.svg" width="100%" alt="RefKey：把一般鍵盤變成繪師的左手快捷鍵面板，每個快捷鍵都印在自己的鍵帽上">
</p>

<p align="center">
  <a href="#安裝"><img src="https://img.shields.io/badge/platform-Windows%2010%2F11%20x64-0078D4.svg" alt="Platform: Windows 10/11 x64"></a>
  <a href="https://github.com/CTfish0101/RefKey-readme/releases"><img src="https://img.shields.io/badge/version-0.1.4-informational.svg" alt="Version"></a>
</p>

<p align="center">
  <a href="./README.md">简体中文</a> | <strong>繁體中文</strong> | <a href="./README.en.md">English</a> | <a href="./README.ja.md">日本語</a> | <a href="./README.ko.md">한국어</a>
</p>

<p align="center">
  <a href="assets/screenshots/main.png"><img src="assets/screenshots/main.png" alt="RefKey 主介面：左側場景與韌體清單、中間視覺化鍵位圖、右側目前按鍵的動作編輯" width="100%"></a>
</p>
<p align="center"><sub>點選鍵位圖上的按鍵即可設定動作，每個快捷鍵直接印在對應的鍵帽上；按下打字鍵隨時切回正常輸入。</sub></p>

## 為什麼做這個

不必另外添購左手小鍵盤，也不用重新適應陌生硬體與驅動程式。RefKey 將手邊的一般鍵盤與遊戲手把對應成左手快捷鍵工具，在視覺化鍵位圖上點選按鍵就能完成設定，每個快捷鍵直接印在對應的鍵帽上。

底層改鍵由 [kanata](https://github.com/jtroo/kanata) 引擎負責，已內建於安裝程式中，無需手寫 `.kbd` 設定檔，也不必另外安裝或手動啟動處理程序。

- **支援平台**：Windows 10 / 11 x64（暫無支援 macOS 或 Linux 的計畫）
- **技術架構**：Tauri 2 + React 19 + TypeScript + Rust
- **執行方式**：純本機執行，完全離線，不上傳任何資料
- **功能邊界**：專注於快捷鍵對應與視覺化設定，不提供巨集錄製與滑鼠手勢

## 能做什麼

<p align="center">
  <img src="./assets/readme/capabilities-zh-TW.svg" width="100%" alt="RefKey 功能總覽：視覺化改鍵、場景自動切換、一鍵四種動作、鍵位匯入、遊戲手把支援與輸入法自動控制">
</p>

**快捷鍵對應與視覺化設定**

- 單顆實體鍵可分別綁定**單擊**（點按或持續）、**雙擊**（或**放開發送 on-release**）、**長按**、**組合鍵（Chord）**四種獨立動作，減少對額外快捷鍵的依賴
- 所見即所得的鍵位圖與動作面板：鍵帽中央橫排印出單擊與長按動作，左下角顯示雙擊或放開發送動作，右上角以 16 色色標專屬標示組合鍵；點選哪顆鍵就在右側直接改鍵，支援 8 種鍵帽顏色分組
- 區分「韌體層」與「軟體場景」：主介面「韌體」檢視可錄入實體按鍵與旋鈕、滾輪、搖桿，並可透過 **KeyPeek（0xFF60 Raw HID）** 即時讀取實體鍵盤的韌體層狀態
- 依據目前前景視窗自動切換對應的快捷鍵方案，未符合任何程式時回退至全域場景；每個場景支援 Fn 子層級，頂端列可切換多組鍵盤預設，內建 30%–100% 標準配置、分離式配置（左右手與雙手檢視）及「其他配置」，亦可透過鍵盤編輯器微調鍵位並另存為自訂配置
- 另配唯讀提示懸浮視窗（HUD，不攔截滑鼠點擊），方便創作時對照目前層鍵位與輸入法狀態，支援調整縮放、不透明度、貼邊位置與顯示方式

**快捷鍵匯入與文字解析**

- 自動掃描本機已安裝創作軟體的設定檔，無法讀取時回退官方預設鍵位表：**Clip Studio Paint**、**優動漫**、**Photoshop**、**Illustrator**、**InDesign**、**After Effects**、**SAI**
- 內建官方預設鍵位表：**Premiere Pro**、**Blender**、**3ds Max**、**Rhino**
- 圖片形式的快捷鍵表可透過截圖文字辨識（OCR）後直接貼上，由程式自動解析為結構化鍵位
- 支援匯入 **QMK**（`info.json` + `keymap.c`）、**Vial**（`.vil`）與 **ZMK**（`.keymap` / `.dtsi`）鍵盤韌體設定，附加層可對應匯入為場景子層級

**遊戲手把**

- 原生支援 Xbox 控制器，並透過內建 HID 相容層免裝額外軟體直連 **PS5 DualSense**、**Switch Pro** 與 **Joy-Con**（單隻或雙手合體檢視）
- A/B/X/Y、十字鍵、搖桿方向、肩鍵與扳機鍵皆可對應，推動搖桿時展開八向方向環並跟隨目前 Fn 層變化
- 可調雙搖桿 4/8 向模式、十字鍵同軸消解、觸發深度與撥片鍵碼；連接或中斷手把時，主畫布自動在手把與鍵盤鍵位圖之間切換
- 支援為單擊、長按與組合鍵設定獨立震動回饋（含 Switch HD 震動與 DualSense 實體震動調校）以及 Switch 玩家指示燈

**輸入法**

- 僅依據「場景與打字鍵」狀態控制輸入法：對應至軟體場景時自動鎖定英文輸入狀態，切回打字層、暫停對應或停止引擎時還原原有輸入法（支援中文與日文）；全域場景可單獨選擇是否接管

## 運作方式

Tauri 桌面外殼負責視覺化鍵位圖與設定介面，Rust 後端將韌體層與場景鍵位編譯為 kanata 設定並監聽前景處理程序：程式名稱決定啟用哪套方案，按鍵輸入經引擎對應為單擊、雙擊、長按、放開發送或組合鍵，輸入法狀態隨之連動。輸入引擎作為獨立的高權限處理程序執行，安裝時已一併設定完成。

## 安裝

至 [Releases](https://github.com/CTfish0101/RefKey-readme/releases) 下載安裝程式，點兩下執行即可。

- 預設安裝至 `%LOCALAPPDATA%\Programs\RefKey`，安裝過程需要**系統管理員權限**：輸入引擎以獨立的高權限處理程序執行，升級或解除安裝時需具備管理員權限才能完整停止 `kanata.exe`。
- 安裝時會嘗試背景安裝虛擬手把驅動程式 **ViGEmBus**（僅 PS 與 Switch 手把橋接為 XInput 時需要，Xbox 控制器無需此驅動）；安裝失敗不影響本體使用，後續可在「手把」設定卡片中手動安裝。
- 解除安裝請透過 Windows「設定 → 應用程式」，解除安裝程式會一併清除引擎處理程序。

> 鍵盤擷取依賴 Windows 底層掛鉤（Hook），部分防毒軟體可能會誤判攔截；若遇到按鍵無反應，請將 RefKey 加入防毒軟體的白名單（例外清單）。

## 免責聲明

RefKey 為個人專案，與 Adobe、CELSYS、Autodesk、Maxon、Rhino、Microsoft、Sony、Nintendo 等公司無任何隸屬或背書關係。
文中出現的軟體名稱與商標僅用於說明相容範圍，歸各自所有者所有。
