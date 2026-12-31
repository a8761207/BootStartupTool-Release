# 啟動管理器

把 Windows 開機時要打開的程式、資料夾、檔案集中在一個地方管理：照自己排的順序一個一個打開，也能開關電腦裡各處的開機啟動項目。

## 下載

到 **[Releases（最新版）](https://github.com/a8761207/BootStartupTool-Release/releases/latest)** 下載 `BootStartupTool-v版本.exe`，直接執行即可，不用安裝。

## 使用需求

> [!IMPORTANT]
> - **改「所有使用者」的啟動項目或工作排程時，Windows 會跳出系統管理員授權視窗；平常使用不需要系統管理員權限。**
> - **關閉不認識的啟動項目前，請先確認它的用途，有些是硬體或防毒軟體需要的。**
> - **本工具是第三方輔助工具，與 Microsoft 官方無關，請自行評估後使用。**
> - **本工具使用 AI 設計，不喜勿用。**

- Windows 10 / 11（64 位元）
- 授權帳號（登入後才能使用）

## 功能

- **啟動順序**：程式、資料夾、檔案分組排列，每一項可以設定視窗大小和之後要等幾秒，開機時照順序打開
- **匯入 .cmd**：原本用批次檔開機啟動的，可以直接匯入成清單
- **系統啟動項目**：啟動資料夾、登錄機碼、工作排程、商店 App 的開機啟動集中在一頁，直接開關
- **執行記錄**：每次開機打開了什麼、哪一項失敗和原因
- 按 X 縮到右下角工具列（可以關掉這個設定）
- 程式有新版時會自動提示，可一鍵更新

## 第一次執行

- 執行檔沒有數位簽章，Windows 可能顯示「Windows 已保護您的電腦」：
  點「其他資訊」→「仍要執行」
- 每個版本的 Release 頁面都附 VirusTotal 掃毒報告；不放心的話，可以比對下載檔案的 SHA256 跟報告上的是否相同
  （PowerShell：`Get-FileHash 檔名`）

---

## 支持作者

喜歡這個工具的話，想支持作者，可以考慮加入 **[遊戲聯合公國 Discord](https://discord.gg/nTE6CBb)** 幫我們擴展人數。
這是一個廣納各種遊戲的交流社區，不侷限單一遊戲，族群偏向上班族較多，不想要加入的話也不勉強。

<a href="https://discord.gg/nTE6CBb"><img src="https://img.shields.io/badge/Discord-%E5%8A%A0%E5%85%A5%E9%81%8A%E6%88%B2%E8%81%AF%E5%90%88%E5%85%AC%E5%9C%8B-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="加入遊戲聯合公國 Discord" height="40"></a>

<a href="https://discord.gg/nTE6CBb"><img src="images/gdg_logo.png" alt="遊戲聯合公國 Grand Duchy of Games" width="420"></a>

也可以透過 Ko-fi 贊助作者，你的支持是持續更新的動力：

<a href="https://ko-fi.com/xvideos8kuhd"><img src="images/kofi_button.png" alt="Support me on Ko-fi" width="320"></a>
