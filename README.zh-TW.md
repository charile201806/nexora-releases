# Nexora Desktop v1.0.1

[English](README.md) | [繁體中文](README.zh-TW.md)

**Nexora Desktop** 是專為 **Windows 11 x64** 打造的原生輕量桌面效率工作台。以無外部肥大框架的原生 WPF 技術打造，結合 Windows 11 Acrylic 毛玻璃、1px 微光邊框、9 款多主題配色與免重啟多語系切換，將「動態島」、「離線語音即時字幕與翻譯」、「本地 Ollama AI 對話與巨集工作流」、「智慧剪貼簿管理」與「系統自我修復工具組」整合於低記憶體佔用的常駐體驗之中。

---

## 安裝方式

> **系統環境**：Windows 11 x64（版本 Build 22000 以上），直接使用系統內建 `.NET Framework 4.8`，無需額外安裝執行環境。

前往 [GitHub Releases 最新版本頁面](https://github.com/charile201806/nexora-releases/releases/latest) 下載，提供兩種安裝方式：

### 方式一：Windows 安裝程式（推薦多數使用者）
1. 下載 [**Nexora-Setup.exe**](https://github.com/charile201806/nexora-releases/releases/latest/download/Nexora-Setup.exe)。
2. 雙擊 `Nexora-Setup.exe` 啟動安裝精靈（免系統管理員權限，預設安裝至 `%LOCALAPPDATA%\Programs\Nexora Desktop`）。
   - *若出現 Windows SmartScreen 藍色提示*：請點擊 **「其他資訊」→「仍要執行」**（詳見下方 [Windows SmartScreen 提示說明](#windows-smartscreen-提示說明)）。
3. 依畫面指示完成安裝並建立開始功能表／桌面捷徑。
4. 啟動 **Nexora Desktop** 後，動態島將自動展開 3 步驟新手引導精靈，帶您快速確認快捷鍵、AI 引擎與隱私保護設定。

### 方式二：免安裝版（解壓即用）
1. 前往 [GitHub Releases](https://github.com/charile201806/nexora-releases/releases/latest) 下載 **`NexoraDesktop-v1.0.1.zip`**。
2. 將壓縮檔**完整解壓縮**至本機非系統保護資料夾（例如 `D:\Tools\Nexora\`；請勿直接從 ZIP 預覽視窗啟動，也避免放在 `C:\Program Files\`）。
3. 請確認資料夾內同時保留 `Nexora.exe` 與 `Nexora.exe.config`。
4. 雙擊 **`Nexora.exe`** 即可立即執行。

### 選配：本地 AI（Ollama）、離線語音字幕與瀏覽器擴充功能
為維持下載檔輕量（約 830 KB），大型 AI 與語音模型不包含在主程式壓縮包內，並統一存放於 `%LOCALAPPDATA%\Nexora\Models\`：
- **本地 Ollama AI**：請先安裝 [Ollama](https://ollama.com/)（預設位址 `http://127.0.0.1:11434`），再開啟 Nexora 的 **「偏好設定 → 環境健檢與模型管理」**（或 **「AI 工作台」**）一鍵檢測或下載建議模型；亦可在 AI 工作台填入自有 Gemini／OpenAI API 金鑰（以 Windows DPAPI 加密儲存於本機）。
- **離線即時語音字幕**：開啟 **「即時字幕」**（或 **「環境健檢精靈」**），點擊 **「一鍵安裝極速高準確率引擎」** 即可自動下載 SenseVoiceSmall／Sherpa-ONNX 或 Whisper 元件。
- **YouTube／Spotify 同步雙語字幕（Chrome / Edge）**：於 **「即時字幕 → 開啟擴充功能資料夾」**，在瀏覽器開啟 `chrome://extensions` 或 `edge://extensions`，啟用「開發人員模式」後點擊「載入未封裝項目」選擇該資料夾即可。

### 升級與解除安裝
- **一鍵原地自動更新**：有新版發佈時，動態島將出現更新提示膠囊，點擊 **「立即升級重啟」** 即可自動完成約 830 KB 的 SHA-256 校驗與原地覆蓋更新，所有個人設定與已下載模型皆完整保留。
- **手動升級**：先從右下角系統匣右鍵選取「結束 Nexora」，再執行新版 `Nexora-Setup.exe`（免安裝版直接覆蓋 `Nexora.exe` 與 `Nexora.exe.config` 即可）。
- **解除安裝**：
  - *安裝程式版*：至 **Windows 設定 → 應用程式 → 已安裝的應用程式 → Nexora Desktop → 解除安裝**。
  - *免安裝版*：從系統匣結束 Nexora 後直接刪除解壓資料夾即可（若要一併清除設定與已下載模型，可再刪除 `%LOCALAPPDATA%\Nexora\`）。

---

## 核心功能

### 1. 動態島（Dynamic Island）
- **流體懸停與自訂動畫**：游標移至螢幕頂端收合態膠囊即可自動展開（支援全螢幕防干擾鎖定），並可於偏好設定自由調整收合動畫時間（`0～600 ms`，支援 `0 ms` 瞬間收合）。
- **快捷手勢與媒體控制**：滾輪即時微調系統音量、中鍵切換媒體播放／暫停、即時顯示 WASAPI 音頻波形與應用程式獨立混音器。
- **頂端檔案拖放動作區**：將檔案或圖片拖曳至螢幕頂端，即可一鍵執行離線 OCR 文字辨識、無損 WebP 轉換、多圖合併 PDF 或交由本地 AI 摘要。
- **高頻效率工具箱**：內建螢幕框選釘圖（`Alt + Shift + P`）、螢幕取色與像素標尺、區域快速錄影（GIF / MP4）、專注番茄鐘微膠囊、暫存區、快速便條、待辦清單、文字範本庫與跨重啟狀態持久化。

### 2. 離線語音即時字幕與翻譯（whisper.cpp / SenseVoice）
- **本機離線辨識**：支援擷取系統播放音訊或麥克風輸入，搭配本機 `whisper.cpp` 或 Sherpa-ONNX（SenseVoiceSmall）引擎，提供中、英、日、韓文即時語音辨識，不將語音上傳雲端。
- **即時雙語翻譯與匯出**：支援原文與雙語同步顯示、一鍵匯出逐字稿（`.md` / `.txt`）與本地 Ollama AI 重點摘要。
- **串流影音雙語字幕橋接**：內建 Chrome / Edge 瀏覽器擴充功能，於 YouTube、YouTube Music 與 Spotify 網頁版同步顯示雙語字幕與時間軸歌詞至動態島。

### 3. 本地 Ollama AI 對話與串聯工作流（AI Macro Pipeline）
- **優先本機隱私運算**：原生整合本地 [Ollama](https://ollama.com/) 服務（同時相容 OpenAI 與 Gemini API），支援串流回覆、多輪上下文記憶與閒置自動釋放 VRAM 守護。
- **AI 一鍵串聯工作流（巨集）**：內建「長文摘要＋存入便條」、「英翻中＋提取關鍵術語」、「程式碼除錯＋輸出修正版」等多步驟管線，並支援自訂工作流，結果可自動寫入動態島便條或剪貼簿。
- **本地知識庫問答（Local RAG）**：將本機 `.txt` / `.md` / `.pdf` 文件建立離線索引，直接針對個人筆記與資料進行語意檢索與問答。

### 4. 智慧剪貼簿管理與檔案暫存區
- **30 筆歷史搜尋與分類**：支援即時關鍵字檢索、「全部／文字／圖片／色碼／檔案」快速篩選與「★ 釘選置頂」防淘汰。
- **敏感密鑰自動防護**：自動偵測常見 API 金鑰與憑證（`sk-`、`AIza`、`ghp_`、`AKIA` 等），於歷史紀錄中自動遮罩顯示，並提供「60 秒後自動清除系統與歷史剪貼簿」安全開關。
- **區網加密剪貼簿同步與快傳**：內建 LAN Drop 區域網路極速傳檔與 AES-256 加密跨裝置剪貼簿同步。

### 5. 系統自我修復與緊急工具組（System Self-Healing）
- **強制結束無回應視窗**：快速偵測並安全終止卡死程式，內建 Windows 核心程序白名單防誤殺。
- **解除檔案佔用鎖定**：透過 Windows Restart Manager（`rstrtmgr.dll`）即時查出並解除鎖定特定檔案或資料夾的程序。
- **定時關機／睡眠排程**：設定倒數排程並於動態島以微膠囊即時顯示剩餘時間，隨時點擊即可取消。
- **環境健檢與一鍵匿名診斷**：檢查本機 AI、語音模型與系統狀態，匯出診斷報告時自動遮罩 API Key、使用者名稱與本機路徑。

---

## 預設快捷鍵與多語系切換

- **即時切換介面語言（免重啟）**：前往 **「偏好設定 → 外觀與語言」**，即可切換「跟隨系統」、「繁體中文（台灣）」、「English」、「简体中文」、「日本語」與「한국어」。
- **`Ctrl + Alt + N`**：快速展開／收合動態島。
- **`Ctrl + Alt + K`**：開啟全域指令搜尋（Command Palette）。
- **`Ctrl + Alt + Space`**：開啟控制中心。
- **`Alt + Shift + P`**：啟動螢幕框選釘圖（置頂懸浮）。
- **`Alt + S`**：啟動框選截圖離線 OCR 解析。
- **`Ctrl + Alt + Shift + F10`**：暫停／恢復桌面覆蓋層。

---

## 系統需求

| 項目 | 最低／建議需求 |
| :--- | :--- |
| **作業系統** | Windows 11 x64（64 位元，版本 Build 22000 以上） |
| **執行環境** | .NET Framework 4.8（Windows 11 內建，無需額外安裝） |
| **記憶體（RAM）** | 最低 8 GB（若同時啟用本地 Ollama 大型語言模型，建議 16 GB 以上） |
| **硬碟空間** | 主程式約 2 MB；若下載離線語音模型與本地 AI 模型，建議預留 2～10 GB 可用空間 |
| **選配相依元件** | 本地 AI 對話與翻譯需安裝 [Ollama](https://ollama.com/)；離線語音模型可透過內建環境健檢精靈一鍵下載 |

---

## Windows SmartScreen 提示說明

由於 **Nexora Desktop** 目前為個人開發之免費公開版本，尚未購買商業 EV 程式碼簽章憑證，首次執行 `Nexora-Setup.exe` 或 `Nexora.exe` 時，Windows 可能會顯示**「Windows 已保護您的電腦」**：

1. 建議先比對 GitHub Release 頁面公布的檔案 `SHA-256` 雜湊值（PowerShell 指令：`Get-FileHash .\NexoraDesktop-v1.0.1.zip -Algorithm SHA256`）。
2. 確認來源無誤後，點擊提示視窗中的 **「其他資訊」** → **「仍要執行」** 即可正常啟動。

---

## 問題回報與建議（Issues）

若在使用過程中遇到任何錯誤、翻譯建議或功能許願，歡迎前往專案的 [GitHub Issues](https://github.com/charile201806/nexora-releases/issues) 提交回報。為協助快速定位問題，建議附上以下資訊：

1. **問題現象與重現步驟**（若涉及畫面異常，歡迎附上截圖）。
2. **系統環境**：Windows 11 版本編號、是否使用多螢幕或高 DPI 縮放。
3. **匿名診斷報告**：開啟 Nexora 控制中心 →「環境健檢與模型管理」→ 點擊**「匯出診斷報告」**。此功能會自動遮罩 API Key、本機使用者路徑與電腦名稱，確認內容無個人敏感資訊後再貼上至 Issue 即可。
