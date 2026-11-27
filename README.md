**English** | [繁體中文](./README_ZH-TW.md) | [简体中文](./README_ZH-CN.md)

> **📢 Announcement:** Due to the large file size of the complete zip package, future full releases of the zip archive will be hosted on Google Drive: [Download Root_Collection_All.zip](https://drive.google.com/drive/folders/1HgbAFdmTa1uEkmTrQ8e9NEMPeMq5pTRY)

# 🛠️ Advanced-Root-Toolkit

🚀 **The ultimate interactive terminal control panel & asset repository tailormade for Android power users, kernel adjusters, and root environment developers.**

---

## 🌟 Overview

`Advanced-Root-Toolkit` is an open-source asset repository integrating historical, mainstream, and cutting-edge Android modding toolchains. Driven dynamically by a core script (`cmd.sh`) spanning thousands of lines of code, this project provides automated directory sniffing, cross-platform baseband/partition lifeline backups, deep security environment audits, and one-click traceless anti-detection deployment.

---

## 🔥 Core Features

### 🖥️ 1. Interactive Terminal Control Panel (`cmd.sh`)
* **Dynamic Group Sniffing:** Automatically scans the target directory structure and highlights root factions (Magisk Alpha/KSU/APatch), utility suites, and detection indicators.
* **One-Click Silent Deployment:** Implements hyper-efficient static transfer installation loops to upgrade specific apps or instantly deploy a clean verification environment.
* **Partition Lifeline Safeguard:** Built-in high-risk partition flashing logic (`dd` shortcuts) for Snapdragon (Qualcomm) & Dimensity (MTK) basebands, NVRAM, and persist partitions.

### 🛡️ 2. Micro-Kernel & Security Audit (`run_security_scans`)
* **Oppo/OnePlus Inte.ko Detection:** Live-audits active anti-cheat kernel drivers (`/proc/inte_ko`) to evaluate environment exposure risks.
* **DeviceHub RAT IOC Scanner:** Multi-dimensional checks involving process regex matching (`pgrep`), executable SHA-256 validation, environment array auditing, and `127.0.0.1:8080` back-door intercept.

### 🌀 3. Advanced Hook & Sandbox Telemetry
* **Zygisk Next Tracker:** Telemeters active states of `zn-daemon` vs. legacy zygote hook components.
* **Seccomp Sandbox Telemetry:** Parses `/proc/$$/status` filter parameters to isolate running scripts from Android process sandbox vectors.

---

## 📦 Asset Arsenal Ledger

| Category | Volume | Highlighted Assets |
| :--- | :--- | :--- |
| **ROOT Managers** | 20+ Factions | Magisk Alpha, KernelSU, SukiSU Ultra (19 Derivatives), APatch (FolkPatch), SKroot / SKroot Pro. |
| **Power Utilities** | 48 Advanced Tools | GG Modifier, HyperIsland, Shizuku Mod, FolkPure, Moonbow Helper, GhostLock, Arsenal-Box. |
| **Core Modules** | 28 Essential Items | Zygisk Next, LSPosed, HMA-OSS, Tricky Store, Target Hide-Root Adjusters. |
| **Integrity Checks** | 18 Verification Apps | Momo, Ruru, Hunter, Duck Detector, Play Integrity API Checker, MemoryDetector, Holmes. |

---

## ⚡ Quick Start

### Prerequisites
* An Android device with active `UID=0` (Full Root Access) via **KernelSU / SukiSU / APatch / Magisk**.
* A modern terminal environment (e.g., **Termux** or **ADB Shell**).

### Execution
```bash
# Enter superuser environment
su

# Navigate to your download folder & launch
cd /storage/emulated/0/Download/Root_Collection_All
sh cmd.sh
```

---

## ⚠️ Disclaimer

1. **High-Risk Operations:** The scripts and assets contained herein involve Android system-level kernel modifications, partition overrides (`dd` commands), and security bypasses.
2. **No Liability:** The maintainer holds **NO responsibility** for any hardware damage, infinite bootloops, data loss, or missing IMEI/baseband states. Use with extreme caution.
3. **Backup First:** Remember the golden rule of Android modding: **Backup your data before any flash attempt.**

---

## 👥 Developers & Community
* **Core Contributor:** TikTok user_Bro (抖音 user哥)
* **GitHub Repository:** [hx358273-a11y/Advanced-Root-Toolkit](https://github.com/hx358273-a11y)
* Give a ⭐️ if this toolkit helped your Android development pipeline!
