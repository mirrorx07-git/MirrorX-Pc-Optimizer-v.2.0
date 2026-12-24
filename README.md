# 🚀 MirrorX PC Optimizer v2.0

<div align="center">

![Version](https://img.shields.io/badge/version-2.0-brightgreen.svg)
![Platform](https://img.shields.io/badge/platform-Windows-blue.svg)
![License](https://img.shields.io/badge/license-MIT-orange.svg)
![Language](https://img.shields.io/badge/language-Batch-yellow.svg)
![Review](https://img.shields.io/badge/review-static_only-lightgrey.svg)

**18 Windows maintenance steps in one batch file**

[Overview](#overview) • [Download](#download) • [All 18 steps](#steps) • [Logs](#logs) • [FAQ](#faq) • [Technical review](REVIEW.md)

</div>

> [!CAUTION]
> **After elevation, cleanup starts automatically.** There is no menu, preview, per-step confirmation or undo. The script attempts to clear every Windows event log, delete `*.tmp` files across the system drive and empty the Recycle Bin. It also disables hibernation, resets networking and changes Disk Cleanup settings.
>
> Read the [source](MirrorX%20PC%20Optimizer%20v2.0.bat) before opening the file in Windows. Use a disposable Windows VM with a snapshot and no shared drives for evaluation. Avoid running this on a daily-use, shared, managed or remotely accessed PC.

<a id="overview"></a>
## 📖 Overview

MirrorX v2.0 combines file cleanup, Windows service management and diagnostic reporting. A numbered progress bar shows the current step. At the end, you can open a timestamped log in Notepad.

### ✨ What changed since [v1.0](https://github.com/mirrorx07-git/MirrorX-Pc-Optimizer-v.1.0)

| Feature | v1.0 | v2.0 |
|---|---|---|
| Controls | Eight actions plus Exit | One fixed sequence |
| Report | Optional Desktop text file | Automatic log beside the script, with a Desktop fallback |
| Cleanup | Temp files, Prefetch, thumbnails, update downloads and Recycle Bin | Adds browser, app and shader caches, diagnostics and drive-wide temporary file deletion |
| Networking | DNS flush | Adds TCP/IP, Winsock and ARP operations |
| Services | Windows Update and BITS | Adds Delivery Optimization, Cryptographic Services, Windows Installer and Print Spooler |
| Memory and display | View system information | Attempts working-set changes and a display reset |

<a id="download"></a>
## 📥 Download and inspect

1. Open the [batch source](MirrorX%20PC%20Optimizer%20v2.0.bat) on GitHub to review the commands.
2. Download the [v2.0 ZIP](MirrorX%20Pc%20Optimizer%20v.2.0.zip) using **Download raw file**. Extract it with an encryption-capable archive tool. The public password is **`MIRROR@123`**, as in v1.
3. Verify the extracted file in PowerShell from its folder. This command only reads the file.

```powershell
Get-FileHash -Algorithm SHA256 -LiteralPath '.\MirrorX PC Optimizer v2.0.bat'
```

Expected SHA-256 for the extracted batch file

```text
ABE31808E402261EC4CBBFC2607410C3D86AA259CE11F0F62F40709BC94E5E2D
```

The repository also includes the identical plain batch file for review. The shared password provides no proof of authenticity.

### 🖥️ Requirements and usage

The script uses Windows Command Prompt, Windows PowerShell, administrator rights and built-in tools including `cleanmgr`, `netsh` and `wevtutil`. Use a writable local folder. Windows editions and builds have not been tested.

In an isolated test VM, snapshot the machine, save work and close applications first. If you accept **all** changes below, right-click the extracted batch file and choose **Run as administrator**. The script also requests elevation when launched without it. The **Y/N** prompt appears after cleanup and controls only whether the log opens.

<a id="steps"></a>
## 📋 All 18 steps

Each row describes what the code attempts. A printed success message does not verify completion.

| Step | Target | Action |
|:---:|---|---|
| 01 | User temp | Deletes files and subfolders in `%TEMP%` and `%TMP%`. |
| 02 | Windows temp | Clears Windows Temp and Prefetch files. |
| 03 | Program temp | Clears local, roaming and shared Temp folders and the NuGet cache. |
| 04 | Applications | Targets crash dumps and selected Discord, Spotify, Teams, Zoom and VS Code folders. Some are broad data directories. |
| 05 | Browsers | Clears selected cache paths for Chrome, Edge, Firefox, Opera, Opera GX, Brave, Vivaldi and legacy Internet Options. Profile coverage varies. |
| 06 | Windows diagnostics | Deletes icon, thumbnail and font caches, CBS logs, minidumps and error reports. Attempts to clear every enumerated event log. |
| 07 | App folders | Guesses which caches are unused by comparing folder names. Installed apps can match. |
| 08 | Update downloads | Stops five services and clears `SoftwareDistribution\Download`. |
| 09 | Power | Switches hibernation off. This persists after the script exits. |
| 10 | Network | Flushes DNS, resets TCP/IP and Winsock, and clears the ARP cache. Connectivity can change. |
| 11 | Services | Starts the five services and restarts Print Spooler without restoring each prior state. |
| 12 | Processes | Attempts to change minimum working sets for running processes. |
| 13 | PowerShell | Requests garbage collection in the PowerShell process. This does not clear the Windows standby cache. |
| 14 | Display | Attempts a device restart and sends Win+Ctrl+Shift+B. The display may flicker. |
| 15 | Additional files | Clears Recent items and shader caches, and targets `*.tmp` recursively across the system drive. |
| 16 | Disk Cleanup | Writes machine-wide profile 100 settings and invokes `cleanmgr /sagerun:100`. |
| 17 | Recycle Bin | Targets the system drive’s Recycle Bin directory and calls `Clear-RecycleBin`. Other users may lose recycled files. |
| 18 | Summary | Compares free-space readings, appends a summary and offers to open the log. |

<a id="logs"></a>
## 📄 Logs and troubleshooting

Look beside the script for `MirrorX_Log_yyyy-MM-dd_HH-mm-ss.log`. If creation fails, the script tries `%USERPROFILE%\Desktop`. A redirected Desktop may use a different location.

<details>
<summary><b>Why does the log say OK when a step failed?</b></summary>

Most commands suppress errors. The final banner prints even after failures. Check the actual service, network or power state independently. Avoid repeating the entire sequence to retry one step.
</details>

<details>
<summary><b>Why does the space report show zero?</b></summary>

The parser searches for the English words “bytes free”. On a localized system it can retain the initial zero. Compare free space directly in File Explorer.
</details>

<details>
<summary><b>Why is the command window still open?</b></summary>

The elevated relaunch uses a persistent command prompt. After the log question and final pause, close the window to end the elevated session.
</details>

<a id="faq"></a>
## ❓ FAQ

**Can I run just one task?**  
V2 has no individual task switches. The [v1 repository](https://github.com/mirrorx07-git/MirrorX-Pc-Optimizer-v.1.0) documents the older menu.

**Can I undo the changes?**  
There is no built-in rollback. An administrator can re-enable hibernation with `powercfg /hibernate on`. Restoring deleted files or logs requires an independent backup or snapshot.

**Will this improve FPS or boot time?**  
No benchmark results are available. Clearing caches may temporarily slow app launches while data rebuilds.

**Can I share my log?**  
Remove usernames, machine names and local paths first. Include your Windows build, the step number and what you observed in the issue.

## 🤝 Contributing

See the [technical review and test checklist](REVIEW.md). For a pull request, identify the affected steps, explain the expected behavior and include results from a disposable test environment.

## 📄 License

[MIT License](LICENSE) · [MirrorX](https://github.com/mirrorx07-git)

<div align="center">

**Made with ❤️ by MirrorX** · [Back to overview](#overview)

</div>
