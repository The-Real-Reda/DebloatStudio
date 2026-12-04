# Debloat Studio User Guide

Debloat Studio is a bloat remover for Windows 10 and Windows 11 (x64 systems only). It helps you clean up unwanted Microsoft Store apps, OEM trialware, and desktop programs.

## Disclaimer

We are not responsible for any damages whatsoever that your computer or OS might sustain. Download the app and use it at your own risk. Always create a system restore point or backup before removing system components.

---

## System Requirements

* **Operating System:** Windows 10 or Windows 11
* **Architecture:** 64-bit (x64) systems only
* **Permissions:** Administrator privileges are required to uninstall system apps and modify protected files

---

## Installation

1. Go to the [Debloat Studio Releases]([https://github.com ](https://github.com/The-Real-Reda/DebloatStudio/releases)"Debloat Studio GitHub Releases") page.
2. Download the latest release in your preferred format:
   * **Installer (`.exe`):** Runs a standard setup wizard to install the application on your PC.
   * **Portable (`.zip`):** Extract the archive to any folder and run the executable directly without installation.
3. **Bypass Windows SmartScreen:** Because the app is not digitally signed, a Windows SmartScreen popup may appear when you launch it. Click **More info** (or **Show more**) and then select **Run anyway** to start the app.

---

## Core Features and Options

### 1. Microsoft Store Apps Removal
* View a list of pre-installed UWP and Microsoft Store applications.
* Select individual apps or use bulk selection presets to remove unwanted software cleanly.

### 2. OEM Trialware Cleanup
* Detect and uninstall manufacturer-installed bloatware and trial software.
* Frees up background resources and startup processes.

### 3. Desktop Programs Uninstaller
* Scan standard Win32 desktop applications installed on your system.
* Trigger standard or quiet uninstallers directly from the interface.

### 4. Safety and Backup Options
* **System Restore Point:** Create a restore point before applying changes so you can revert your system if needed.
* **Logs and Status:** View real-time removal status and error logs during cleanup tasks.

---

## Support and License

* **License:** MIT License (c) 2026 The_Real_Crafter
* **Contact:** For bugs, questions, or issues with the app, reach out via email at `mohammedredasadaoui.pro@gmail.com`.

---

## Developer Features

*Warning: The following tools are intended for advanced users and developers. Improper use can cause system instability or data loss.*

### Custom Directory Updates
* Allows you to point the application to your own local preinstalled update folder or custom GitHub repository/directory for definition lists, scripts, or app updates.
* Useful for testing custom bloatware definitions or deploying private configurations without waiting for an official release.

### Delete Windows Files
* Provides direct removal capabilities for protected or locked Windows system files and directories.
* Bypasses standard file permission restrictions to force-delete leftover OS components. Use extreme caution when targeting files inside `C:\Windows` or system directories.
