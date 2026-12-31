<p align="center">
  <img src="./assets/readme/hero-zh-TW.svg" width="100%" alt="RefKey：把一般鍵盤變成繪師的左手快捷鍵面板，每個快捷鍵都印在自己的鍵帽上">
</p>

<p align="center">
  <a href="#安裝"><img src="https://img.shields.io/badge/platform-Windows%2010%2F11%20x64-0078D4.svg" alt="Platform: Windows 10/11 x64"></a>
  <a href="#安裝"><img src="https://img.shields.io/badge/platform-macOS%20Universal-000000.svg" alt="Platform: macOS Universal"></a>
  <a href="https://github.com/CTfish0101/RefKey-readme/releases"><img src="https://img.shields.io/badge/version-0.2.2-informational.svg" alt="Version"></a>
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

底層改鍵由 Rust 自研引擎完成，內建於應用程式中執行，不依賴外部改鍵處理程序或虛擬手把驅動程式，也無需手寫設定檔。

- **支援平台**：Windows 10 / 11 x64、macOS（Apple Silicon 與 Intel 通用版）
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

- 自動掃描本機已安裝創作軟體的設定檔，無法讀取時回退官方預設鍵位表：**Clip Studio Paint**、**優動漫**、**Photoshop**、**Illustrator**、**InDesign**、**After Effects**、**SAI**、**畫世界 Pro**、**Krita**、**Affinity（`.afshort`）**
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

RefKey 將介面設定與自研按鍵對應引擎整合在同一應用程式中。程式會依目前前景視窗自動切換對應方案，將鍵盤與手把輸入對應為單擊、雙擊、長按、放開發送或組合鍵，並連動切換輸入法狀態。

## 安裝

至 [Releases](https://github.com/CTfish0101/RefKey-readme/releases) 下載對應平台的安裝檔即可安裝使用。

**Windows（`RefKey_0.2.2_x64-setup.exe`）**

- 預設安裝至 `%ProgramFiles%\RefKey`，安裝與執行需要**系統管理員權限**，以確保在高權限創作軟體中正常回應按鍵，並在升級或解除安裝時完整結束應用程式。
- 不依賴也不安裝第三方虛擬驅動程式；若從舊版升級，應用程式內提供舊版殘留清理與 ViGEmBus 選擇性解除安裝入口。
- 解除安裝請透過 Windows「設定 → 應用程式」，解除安裝程式會同步結束應用程式並清理開機自動啟動項目。

> 鍵盤擷取依賴 Windows 底層掛鉤（Hook），部分防毒軟體可能會誤判攔截；若遇到按鍵無反應，請將 RefKey 加入防毒軟體的白名單（例外清單）。

**macOS（`RefKey_0.2.2_universal.dmg`）**

- 通用版同時支援 Apple Silicon 與 Intel Mac；開啟 `.dmg` 後將 RefKey 拖曳至「應用程式」資料夾即可。
- 首次啟動請依引導至「系統設定 → 隱私權與安全性」授予**輔助使用**與**輸入監控**權限；若系統提示無法驗證開發者，請在「隱私權與安全性」中點選「強制打開」。

## 免責聲明

RefKey 為個人專案，與 Adobe、CELSYS、Autodesk、Maxon、Rhino、Microsoft、Sony、Nintendo 等公司無任何隸屬或背書關係。
文中出現的軟體名稱與商標僅用於說明相容範圍，歸各自所有者所有。
