# AI 算力監控中心 · 史大出品

這裡提供桌面 App 安裝檔、校驗清單與版本說明。App 的開發原始碼維持私有，本 Repo 不包含開發原始碼。

**目前版本：v1.0.0 公開測試版，未經開發者簽章，實機驗收尚待完成。**

前往 [v1.0.0 下載頁](https://github.com/yc2ndcurve/Ai-Quota-Monitor-Downloads/releases/tag/v1.0.0)，選擇符合電腦的平台與架構：

| 電腦 | 建議下載 |
|---|---|
| Mac Apple Silicon（M 系列） | `mac-arm64.dmg`；另提供 ZIP |
| Mac Intel | `mac-x64.dmg`；另提供 ZIP |
| Windows x64，需要安裝 | `win-x64-setup.exe` |
| Windows x64，免安裝 | `win-x64-portable.exe` |

完整檔名皆以 `Ai-Quota-Monitor-1.0.0-` 開頭。macOS 最低需求為 13。

## 已完成與待驗收

已完成六檔建置、下載 SHA256 比對及靜態架構檢查；這些檢查不代表安裝或所有功能已通過實機驗收。

仍待驗收：Windows 安裝與解除安裝、Intel Mac 實機啟動、完整 App 系統整合與常駐功能、官方登入／SSO、實際額度讀取、開發者簽章與 Apple 公證。

## 下載與首次開啟

1. 從本 Repo 的 Releases 下載安裝檔及 `SHA256SUMS.txt`，先比對雜湊。
2. macOS：打開 DMG 後將 App 拖至「應用程式」。如系統阻擋，確認來源與雜湊後，依「系統設定 → 隱私權與安全性 → 仍要打開」處理；不同版本的操作可能不同。
3. Windows：未簽章檔案可能出現 SmartScreen 警告；僅在確認來源且系統政策允許時使用「其他資訊 → 仍要執行」。若被組織政策或 Smart App Control 阻擋，請停止，不要關閉系統防護。

官方說明：[Apple 安全開啟 App](https://support.apple.com/en-us/102445)、[Microsoft SmartScreen](https://learn.microsoft.com/windows/apps/package-and-deploy/smartscreen-reputation)。

校驗範例：

```sh
# macOS：將結果與 SHA256SUMS.txt 中同名檔案比對
shasum -a 256 Ai-Quota-Monitor-1.0.0-mac-arm64.dmg
```

```powershell
# Windows PowerShell
Get-FileHash .\Ai-Quota-Monitor-1.0.0-win-x64-setup.exe -Algorithm SHA256
```

## 資料與授權

設定與用量資料儲存在使用者電腦。官方登入由服務網站驗證，登入視窗的工作階段會保留在本機；使用官方網站時仍會連線至該服務。首次啟動預設空白，不會自動掃描 CLI。

本 App 隨附的授權為 MIT，見 [LICENSE](LICENSE) 及 Release 的 `LICENSE.txt`。第三方元件另依安裝包隨附的授權聲明。本測試版不附功能完整或適用特定用途的保證。
