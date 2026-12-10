# Nexora Desktop v1.0.1 Release Notes

## What's New in v1.0.1 (English)

- **100% Complete English UI Localization**: Audited and localized all remaining hardcoded Traditional Chinese strings across 26 UI modules — including the Dynamic Island, Preferences, Clipboard History & File Shelf, AI Studio & Macro Pipelines, Live Captions, System Self-Healing, SmartPower, macOS Desktop Style, Command Palette, LAN Drop, Window Layouts, Dropzone, Environment Check Wizard, tooltips, context menus, dialogs, and error/status messages.
- **Dynamic Runtime Pattern Translation**: Added a dedicated English localization engine (`LocalizationEn.cs`) with 450+ extended UI phrases and 100+ dynamic pattern rules (versions, percentages, countdowns, file/window counts, pixel dimensions, latency alerts, and multi-line prompts) so switching to **English** leaves zero leftover Chinese characters.
- **Seamless Live Language Switching (No Restart Needed)**: Enhanced `OnLanguageChanged` so switching languages immediately refreshes the Control Hub, Preferences, Live Captions page, collapsed & expanded Dynamic Island, Status Bar, macOS Menu Bar & Dock (including English date formatting), System Tray menu, and Command Palette search.
- **Bilingual GitHub Documentation**: Restructured the root `README.md` into an English-first guide for international users with a top language switcher (`[English](README.md) | [繁體中文](README.zh-TW.md)`), paired with full Traditional Chinese `README.zh-TW.md` and bilingual `RELEASE_NOTES.md`.

### Release Files
| File | Description |
| :--- | :--- |
| `NexoraDesktop-v1.0.1.zip` | **Portable release** — extract `Nexora.exe` + `Nexora.exe.config` to any non-protected folder and run directly |
| `Nexora-Setup.exe` | **Windows 11 x64 installer** — guided installation, shortcuts, and component checks |
| `Nexora-v1.0.1-light-update.zip` | Lightweight in-place auto-update package for existing users |
| `update.json` | Auto-update manifest with SHA-256 verification checksum |

### Portable Usage & Important Notes
- **Portable Mode**: Extract `NexoraDesktop-v1.0.1.zip` completely (do not launch directly inside the ZIP preview) and keep `Nexora.exe` and `Nexora.exe.config` in the same folder. Settings and downloaded models are stored safely in `%LOCALAPPDATA%\Nexora\`, preserved across updates.
- **Windows SmartScreen**: As an unsigned indie release, Windows may show *"Windows protected your PC"* on first run. Verify the SHA-256 checksum from the release page, then click **More info → Run anyway**.
- **Local Ollama AI & Offline Speech Models**: To keep the download lightweight (~800 KB), AI/speech models are not bundled inside the ZIP. Install [Ollama](https://ollama.com/) (`http://127.0.0.1:11434`) for offline AI, or use the built-in **Environment Check Wizard** to download offline ASR/LLM models in one click.

---

# Nexora Desktop v1.0.1 更新說明（繁體中文）

## v1.0.1 更新亮點

- **全面補齊 100% 英文介面在地化**：全域掃描並修補 26 個 UI 模組中所有殘留的硬編碼中文字串，完整涵蓋動態島、偏好設定、剪貼簿與檔案暫存區、AI 工作台與串聯工作流、即時語音字幕、系統自我修復、智慧省電、macOS 桌面風格、指令搜尋、LAN Drop、視窗佈局快照、檔案拖放動作區、環境健檢精靈、Tooltips、右鍵選單、對話框與所有狀態／錯誤提示。
- **擴充美式英文詞庫與動態句型翻譯引擎**：新增 `LocalizationEn.cs`（收錄 450+ 條擴充詞條與 100+ 組動態句型規則，支援版本號、百分比、倒數時間、視窗／檔案計數、像素尺寸、網路延遲與多行提示），切換為 **English** 後介面與動態清單 100% 呈現道地美式英文，不殘留任何中文。
- **免重啟即時切換體驗升級**：強化即時語系切換流程，於設定切換語言後免重啟即同步刷新控制中心、偏好設定、即時字幕頁、收合／展開動態島、頂部狀態欄、macOS 選單列（含英文日期格式）與 Dock、系統匣選單以及支援英文關鍵字檢索的指令搜尋。
- **英繁雙語公開文件**：重構根目錄 `README.md` 為英文為主、頂部附 `[English](README.md) | [繁體中文](README.zh-TW.md)` 切換導覽列，並完整保留台灣正體中文版 `README.zh-TW.md` 與英繁雙語 `RELEASE_NOTES.md`。

### 本版發佈檔案
| 檔案名稱 | 用途說明 |
| :--- | :--- |
| `NexoraDesktop-v1.0.1.zip` | **免安裝公開發佈版**（僅含 `Nexora.exe` 與 `Nexora.exe.config`，解壓即可執行） |
| `Nexora-Setup.exe` | **Windows 11 x64 安裝程式**（圖形化安裝精靈與捷徑建立） |
| `Nexora-v1.0.1-light-update.zip` | 供動態島「檢查更新」自動下載的輕量原地更新包 |
| `update.json` | 自動更新清單與 SHA-256 校驗碼 |

### 免安裝說明與注意事項
- **免安裝使用**：請將 `NexoraDesktop-v1.0.1.zip` 完整解壓至本機非系統保護資料夾，並保持 `Nexora.exe` 與 `Nexora.exe.config` 在同一目錄；個人資料與模型統一存放於 `%LOCALAPPDATA%\Nexora\`，原地升級不遺失。
- **Windows SmartScreen 提示**：因個人開發版本尚未購買商業 EV 簽章憑證，首次執行可能出現「Windows 已保護您的電腦」提示，請比對官方發佈頁 SHA-256 雜湊值後，點擊 **「其他資訊 → 仍要執行」**。
- **本地 Ollama 與離線語音模型**：壓縮包不含數百 MB～GB 的大型模型以保持輕量；如需本地離線 AI 請先安裝 [Ollama](https://ollama.com/)（預設 `http://127.0.0.1:11434`），或透過內建「環境健檢精靈」一鍵補齊離線語音與 AI 模型。
