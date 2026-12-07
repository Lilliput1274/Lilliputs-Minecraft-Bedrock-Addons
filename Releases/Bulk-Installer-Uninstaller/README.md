**🇬🇧 English** | [🇩🇪 Deutsch](README.de.md)

# 🛠️ Minecraft Bedrock Batch Installer / Uninstaller

**Install entire Minecraft Bedrock add-on collections at once – and remove multiple packs just as easily.**

Neither program is a Minecraft pack. Extract the ZIP files on Windows and run the included `.cmd` launcher.

## 🚀 The key advantage over Minecraft Bedrock

While Minecraft Bedrock normally imports add-on files individually, the **Bulk-Installer installs an entire collection in a single run**. Put your `.mcpack`, `.mcaddon` and `.zip` files in one folder. The installer scans the archives, identifies Behavior and Resource Packs, checks versions and dependencies and processes them using a shared installation plan.

The **Bulk-Uninstaller** lets you select multiple or all detected packs for removal in a single run. It can optionally clean up their world assignments too.

**One collection, one installation run. Select multiple packs, one uninstallation run.** Especially useful for larger modpacks, test installations and frequently changing add-on collections.

## ⬇️ Current downloads

| Tool | Version | Download | Release notes |
| --- | --- | --- | --- |
| **Installer** | **V11.8** | **[Download Installer V11.8 (.zip)](https://github.com/Lilliput1274/Lilliputs-Minecraft-Bedrock-Addons/releases/download/bulk-installer-v11.8/Minecraft_Bedrock_Batch_Installer_V11.8.zip)** | [View release](https://github.com/Lilliput1274/Lilliputs-Minecraft-Bedrock-Addons/releases/tag/bulk-installer-v11.8) |
| **Uninstaller** | **V1.5** | **[Download Uninstaller V1.5 (.zip)](https://github.com/Lilliput1274/Lilliputs-Minecraft-Bedrock-Addons/releases/download/bulk-uninstaller-v1.5/Minecraft_Bedrock_Batch_Uninstaller_V1.5.zip)** | [View release](https://github.com/Lilliput1274/Lilliputs-Minecraft-Bedrock-Addons/releases/tag/bulk-uninstaller-v1.5) |

## 📦 Package contents

**Installer V11.8:** `Minecraft_Bedrock_Batch_Installer.ps1`, `Start_Installer.cmd`, `ANLEITUNG.txt`.

**Uninstaller V1.5:** `Minecraft_Bedrock_Batch_Uninstaller.ps1`, `Start_Uninstaller.cmd`, `ANLEITUNG.txt`.

## Features

The **Installer** detects existing pack versions and supports new installations, updates and optional world assignments. Downgrading requires explicit confirmation for each pack using the displayed `[j/n]` prompt.

The **Uninstaller** removes selected packs and optionally their world assignments. Backups are attempted first; if a backup fails, continuing without a complete backup requires a separate warning and `[j/n]` confirmation.

## Installation and safety

1. Download and fully extract the ZIP file.
2. Close Minecraft Bedrock completely.
3. Run the appropriate `Start_Installer.cmd` or `Start_Uninstaller.cmd` on Windows.
4. Follow the console instructions.

**Make your own backup before modifying important worlds.** The installer is intended for Windows PowerShell 5.1 or PowerShell 7.

## Source and build

The published packages come from the `master` branch of [MineCraft_Addons](https://github.com/Lilliput1274/MineCraft_Addons). Both ZIP files were generated and checked in the [successful Windows build](https://github.com/Lilliput1274/MineCraft_Addons/actions/runs/45017917187).

[⬅️ Back to the add-on collection](../../README.md)
