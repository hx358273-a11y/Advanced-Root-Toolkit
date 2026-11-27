[English](./README.md) | **繁體中文** | [简体中文](./README_ZH-CN.md)

> **📢 公告：** 由於整個 zip 包太大，所以以後的整個 zip 包放在 Google Drive 雲端硬碟中：[點此前往下載 Root_Collection_All.zip](https://drive.google.com/drive/folders/1HgbAFdmTa1uEkmTrQ8e9NEMPeMq5pTRY)

# 🛠️ Advanced-Root-Toolkit（進階 ROOT 軍火庫）

🚀 **專為 Android 進階玩家、內核調校開發者打造的互動式終端控制台與自動化防線軍火庫。**

---

## 🌟 專案簡介

`Advanced-Root-Toolkit` 是一個集成了歷史、主流與最前沿 Android 玩機工具鏈的開源資產庫。本專案核心由長達數千行的核心指令腳本 `cmd.sh` 動態驅動，提供全自動目錄嗅探、全平台基帶字庫生命線備份、深層安全環境審查以及一鍵式無痕防檢測部署。

---

## 🔥 核心功能

### 🖥️ 1. 互動式終端控制箱（`cmd.sh`）
* **動態分組面板：** 自動掃描目錄架構，高亮顯示各大 Root 陣營（Magisk Alpha/KSU/APatch）、玩機工具與檢測軟體。
* **一鍵/單獨安裝：** 整合高效中轉靜默部署邏輯，可單獨輸入編號升級特定應用，或一鍵批量初始化完整測試環境。
* **分區生命線：** 內建高通（Snapdragon）與聯發科（MTK）雙平台基帶、字庫（NVRAM）、Persist 分區的一鍵備份與還原指令（`dd` 捷徑）。

### 🛡️ 2. 內核級綜合安全檢測（`run_security_scans`）
* **歐加反作弊檢測：** 實時動態檢測 Oppo / OnePlus 內建驅動級內核反作弊模組（`/proc/inte_ko`）的載入狀態與通訊邊界，評估環境暴露風險。
* **遠控木馬深檢：** 針對高危遠控木馬進行多維度檢查，包含跨 PID 進程正則匹配（`pgrep`）、二進位檔案 SHA-256 驗證、環境變數陣列審查及 `127.0.0.1:8080` 迴圈後門精準攔截。

### 🌀 3. 高階大師環境嗅探
* **Zygisk Next 追蹤器：** 實時追蹤 `zn-daemon` 守護進程與傳統 Zygote 注入組件的運作狀態，精準判定環境隱蔽級別。
* **Seccomp 沙盒遙測：** 解析 `/proc/$$/status` 進程過濾指標，動態判定當前 Shell 執行權限是否受到 Android 進程沙盒化干預。

---

## 📦 軍火庫清單

| 分類 | 數量 | 亮點資產 |
| :--- | :--- | :--- |
| **ROOT 管理器** | 20+ 陣營 | Magisk Alpha, KernelSU, SukiSU Ultra (19 個衍生版), APatch (FolkPatch), SKroot / SKroot Pro. |
| **進階實用工具** | 48 款工具 | GG 修改器, HyperIsland, Shizuku Mod, FolkPure, Moonbow Helper, GhostLock, Arsenal-Box. |
| **核心模組** | 28 個必備項 | Zygisk Next, LSPosed, HMA-OSS, Tricky Store, Target Hide-Root Adjusters. |
| **環境完整性檢測** | 18 款檢測軟體 | Momo, Ruru, Hunter, Duck Detector, Play Integrity API Checker, MemoryDetector, Holmes. |

---

## ⚡ 快速啟動

### 執行環境需求
* 已獲取全域超級用戶權限（`UID=0`）的 Android 設備（透過 **KernelSU / SukiSU / APatch / Magisk**）。
* 配置完成的現代終端環境（例如本機 **Termux** 終端或電腦端 **ADB Shell** 控制台）。

### 腳本運行
```bash
# 進入超級用戶權限
su

# 進入下載路徑並執行腳本
cd /storage/emulated/0/Download/Root_Collection_All
sh cmd.sh
```

---

## ⚠️ 免責聲明

1. **高風險操作：** 本倉庫內建工具及腳本皆涉及 Android 系統底層核心修改、分區覆寫（`dd` 指令）及安全機制繞過等高風險操作。
2. **概不負責：** 因使用本倉庫工具導致的任何硬體損壞、無限重啟（Bootloop）、數據丟失或 IMEI／基帶未知狀態，維護者概不負責，請務必謹慎使用。
3. **備份第一：** 刷機千萬條，備份第一條。在進行任何刷入或修改操作前，請務必確保已備份重要數據。

---

## 👥 開發與社群
* **核心開發者：** 抖音 user哥 (TikTok user_Bro)
* **GitHub 倉庫：** [hx358273-a11y/Advanced-Root-Toolkit](https://github.com/hx358273-a11y)
* 如果這個控制台幫到了你的玩機之路，歡迎點擊右上角 **Star** ⭐️ 支持！
