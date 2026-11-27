[English](./README.md) | [繁體中文](./README_ZH-TW.md) | **简体中文**

> **📢 公告：** 由于整个 zip 包太大，所以以后的整个 zip 包放在 Google Drive 网盘里：[点击前往下载 Root_Collection_All.zip](https://drive.google.com/drive/folders/1HgbAFdmTa1uEkmTrQ8e9NEMPeMq5pTRY)

# 🛠️ Advanced-Root-Toolkit（进阶 ROOT 军火库）

🚀 **专为 Android 进阶玩家、内核调校开发者打造的交互式终端控制台与自动化防线军火库。**

---

## 🌟 项目简介

`Advanced-Root-Toolkit` 是一个集成了历史、主流与最前沿 Android 玩机工具链的开源资产库。本项目核心由长达数千行的核心指令脚本 `cmd.sh` 动态驱动，提供全自动目录嗅探、全平台基带字库生命线备份、深层安全环境审查以及一键式无痕防检测部署。

---

## 🔥 核心功能

### 🖥️ 1. 交互式终端控制箱（`cmd.sh`）
* **动态分组面板：** 自动扫描目标目录架构，高亮显示各大面具（Root）阵营（Magisk Alpha/KSU/APatch）、搞机工具与检测软件。
* **一键/单独安装：** 整合高效中转静默部署逻辑，可单独输入编号升级特定应用，或一键批量初始化完整测试环境。
* **分区生命线：** 内置高通（Snapdragon）与联发科（MTK）双平台基带、字库（NVRAM）、Persist 分区的一键备份与还原指令（`dd` 快捷方式）。

### 🛡️ 2. 内核级综合安全检测（`run_security_scans`）
* **欧加反作弊检测：** 实时动态检测 Oppo / OnePlus 内置驱动级内核反作弊模块（`/proc/inte_ko`）的加载状态与通讯边界，评估环境暴露风险。
* **远控木马深检：** 针对高危远控木马进行多维度排查，包括跨 PID 进程正则匹配（`pgrep`）、可执行文件 SHA-256 校验、环境变量数组审查及 `127.0.0.1:8080` 回环后门精准拦截。

### 🌀 3. 高阶大师环境嗅探
* **Zygisk Next 追踪器：** 实时追踪 `zn-daemon` 守护进程与传统 Zygote 注入组件的运行状态，精准判定环境隐蔽级别。
* **Seccomp 沙盒遥测：** 解析 `/proc/$$/status` 进程过滤指标，动态判定当前 Shell 执行权限是否受到 Android 进程沙盒化干预。

---

## 📦 军火库清单

| 分類 | 数量 | 亮点资产 |
| :--- | :--- | :--- |
| **ROOT 管理器** | 20+ 阵营 | Magisk Alpha, KernelSU, SukiSU Ultra (19 个衍生版), APatch (FolkPatch), SKroot / SKroot Pro. |
| **进阶实用工具** | 48 款工具 | GG 修改器, HyperIsland, Shizuku Mod, FolkPure, Moonbow Helper, GhostLock, Arsenal-Box. |
| **核心模块** | 28 个必备项 | Zygisk Next, LSPosed, HMA-OSS, Tricky Store, Target Hide-Root Adjusters. |
| **环境完整性检测** | 18 款检测软件 | Momo, Ruru, Hunter, Duck Detector, Play Integrity API Checker, MemoryDetector, Holmes. |

---

## ⚡ 快速启动

### 运行环境要求
* 已获取全局超级用户权限（`UID=0`）的 Android 设备（通过 **KernelSU / SukiSU / APatch / Magisk**）。
* 配置完成的现代终端环境（例如本机 **Termux** 终端或电脑端 **ADB Shell** 控制台）。

### 脚本运行
```bash
# 进入超级用户权限
su

# 进入下载路径并执行脚本
cd /storage/emulated/0/Download/Root_Collection_All
sh cmd.sh
```

---

## ⚠️ 免责声明

1. **高风险操作：** 本仓库内置工具及脚本皆涉及 Android 系统底层内核修改、分区覆写（`dd` 指令）及安全机制绕过等高风险操作。
2. **概不负责：** 因使用本仓库工具导致的任何硬件损坏、无限重启（Bootloop）、数据丢失或 IMEI／基带未知状态，维护者概不负责，请务必谨慎使用。
3. **备份第一：** 刷机千万条，备份第一条。在进行任何刷入或修改操作前，请务必确保已备份重要数据。

---

## 👥 开发与社群
* **核心开发者：** 抖音 user哥 (TikTok user_Bro)
* **GitHub 仓库：** [hx358273-a11y/Advanced-Root-Toolkit](https://github.com/hx358273-a11y)
* 如果这个控制台帮到了你的搞机之路，欢迎点击右上角 **Star** ⭐️ 支持！
