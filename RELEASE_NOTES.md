# Veyntic Desktop v1.0.5 Release Notes

> **Formerly Nexora Desktop** — now officially rebranded to **Veyntic** (*Vector × Kinetic × Optic*) with a brand-new kinetic prism "V" icon and seamless zero-loss upgrades for all existing Windows & macOS users.

## What's New (v1.0.2 – v1.0.5 · English)

- **Official Rebrand to Veyntic & New Kinetic Prism "V" Icon (`v1.0.4`–`v1.0.5`)**:
  - Rebranded Windows & macOS UI, Dynamic Island, Hub, installer, shortcuts (`Veyntic Desktop.lnk` / `Veyntic.app`), macOS DMG volume (`Veyntic for Mac`), system permission prompts, and all 5 localizations to **Veyntic**.
  - Replaced all app icons with a 1024px supersampled kinetic prism **"V"** + floating Dynamic Island optical capsule (16–256px Windows ICO/PNG + 1024×1024 macOS Retina `AppIcon.icns`).
  - **Zero-Loss Smooth Migration**: Preserves existing user preferences, downloaded AI/speech models, macOS TCC permissions (stable code signing), cross-device LAN Drop protocol compatibility, and in-place auto-update links.
- **Cross-Device LAN Drop Overhaul & Multi-Type Transfer (`v1.0.2`)**:
  - Fixed LAN device discovery on Wi-Fi / multi-NIC networks: background auto-start on launch, directed subnet broadcast per active IPv4 interface + limited broadcast + LAN Multicast (`239.255.45.87`) + instant unicast `discover` reply, **TCP Probe** (`IP` / `IP:Port`) for broadcast-restricted networks, persistent device pairing IDs, one-click Windows Firewall rule setup, and macOS `NSLocalNetworkUsageDescription`.
  - Expanded beyond single files: **multi-file batch transfer**, **entire folder auto-zip & Zip-Slip-safe unzip**, **instant text / URL / clipboard image & file sharing** (no pairing needed), drag-and-drop onto peer cards, and **Recent Received** quick-copy/open history.
- **Dynamic Island Picker Lock & macOS Local Directory Access (`v1.0.3`)**:
  - Fixed Dynamic Island auto-collapsing and dismissing file/folder pickers when the cursor leaves the Island on both Windows and macOS; the Island stays locked open during selection and active transfers.
  - Fixed macOS `NSOpenPanel` defaulting to iCloud / being hidden behind the Island panel by declaring Desktop, Documents, Downloads, and Removable Volumes access descriptions, defaulting to the local home folder, and raising picker window focus properly.

### Release Files (`v1.0.5`)
| Platform | File | Description |
| :--- | :--- | :--- |
| Windows 11 x64 | `Nexora-Setup.exe` | Guided Windows installer for **Veyntic Desktop** (auto-replaces legacy shortcuts) |
| Windows 11 x64 | `NexoraDesktop-v1.0.5.zip` | Portable release — extract and run `Nexora.exe` |
| Windows 11 x64 | `Nexora-v1.0.5-light-update.zip` + `update.json` | Lightweight SHA-256 verified in-place auto-update package |
| macOS Apple Silicon | `Nexora-macOS-arm64.dmg` | Drag-and-drop DMG (**Veyntic for Mac**) containing signed **`Veyntic.app`** |
| macOS Apple Silicon | `Nexora-v1.0.5-macos-arm64-update.zip` + `update-macos.json` | Native SHA-256 verified in-place auto-update package |

---

# Veyntic Desktop v1.0.5 更新說明（繁體中文）

> 原 **Nexora Desktop** 正式更名為全新零撞名原創科技品牌 **Veyntic**（*Vector × Kinetic × Optic*），同步換裝全新極光稜鏡「V」品牌圖標，並完整保留舊版使用者之設定、模型與 macOS 權限無痛升級。

## 更新亮點（v1.0.2 – v1.0.5）

- **正式更名為「Veyntic」並換裝全新極光稜鏡「V」圖標（`v1.0.4`–`v1.0.5`）**：
  - Windows 與 macOS 雙端介面、動態島、工作台、安裝程式、捷徑（`Veyntic Desktop`）、macOS 套件（`Veyntic.app` / `Veyntic for Mac` DMG）、系統權限說明與五語系詞庫全面更名為 **Veyntic**。
  - 全新 1024px 超採樣渲染之**向量稜鏡「V」＋ 頂部懸浮動態島光學膠囊**圖標，涵蓋 Windows 全解析度 16–256px 圖標與 macOS 1024×1024 Retina `AppIcon.icns`。
  - **平滑無痛升級**：既有偏好設定、已下載之 AI／語音模型、macOS 固定簽章權限、跨裝置快傳互通協定與自動更新來源皆 100% 保留。
- **跨裝置快傳（LAN Drop）徹底修復與多類型傳輸升級（`v1.0.2`）**：
  - 徹底解決同 Wi-Fi 找不到裝置問題：啟動即背景常駐探索、升級四通道探索（各作用中網卡定向子網廣播＋有限廣播＋`239.255.45.87` 多播＋`discover` 單播即時回覆）與 **TCP 雙向「探測加入」**、持久化配對裝置 ID、Windows 一鍵「放行防火牆」與 macOS 區域網路權限宣告。
  - 不只傳單一檔案：新增**多檔批次傳送**、**整個資料夾自動打包與安全解壓還原**、**免配對快速傳送文字／網址／目前剪貼簿（截圖、圖片、文字或檔案）**、拖曳至裝置卡片即傳與「最近收到項目」快捷複製／開啟。
- **雙端動態島選檔防收合 & macOS 本機目錄存取修正（`v1.0.3`）**：
  - 修復 Windows 與 macOS 開啟選檔／選資料夾視窗時，滑鼠移出動態島導致動態島收合並連帶關閉選檔窗的問題；選檔與傳檔期間全程鎖定動態島保持展開。
  - 修復 macOS 選檔窗預設跳入 iCloud 或被動態島遮擋的問題：補齊桌面／文件／下載／外接磁碟權限宣告、預設開啟本機家目錄並置頂顯示選檔視窗。
