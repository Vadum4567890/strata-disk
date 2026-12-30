<p align="center"><img src="media/icon.png" alt="Strata" width="84"></p>

<h1 align="center">Strata Disk Analyzer</h1>

<p align="center">Find out what filled your drive since your last scan.</p>
<p align="center"><a href="https://github.com/Vadum4567890/strata-disk/releases/tag/v0.11.0-beta">Download the Windows beta</a> · <a href="media/Strata-EN.mp4">Watch the tour</a> · <a href="README.uk.md">Українською</a> · <a href="PRIVACY.md">Privacy</a></p>

![Strata dashboard with disk usage and changes in folder sizes](media/overview.png)

Imagine 16 GiB disappears from your system drive. The largest folder might be the same one you had last week. Open **History**, select two saved scans, and see which folders actually grew. In the example above, a game cache accounts for 12.8 GiB of growth.

### Get started

1. Download **Strata-0.11.0-beta-win-x64.zip** from [Releases](https://github.com/Vadum4567890/strata-disk/releases/tag/v0.11.0-beta). Extract it and open **Strata.exe** as a regular user.
2. Let the first scan finish to establish a baseline. Select **Refresh** later to compare. Scans run at launch by default and on demand while the app is open. There is no background schedule.
3. Open **Disk analysis** for a treemap, a sortable table or a radial view of multiple drives. Select a folder to drill down.
4. Use **Settings** to exclude paths, choose scan intensity, manage history, or switch between English and Ukrainian.

| Find large folders | Compare drives |
|---|---|
| ![Treemap](media/map.png) | ![Drive rings](media/rings.png) |

Screenshots and videos use sample disks. Changes outside the visible folder tree can include protected paths or file system metadata. They are not an estimate of reclaimable space.

### Before you run the beta

- Windows 10 (build 19041 or later) or Windows 11, x64, with [Microsoft Edge WebView2 Runtime](https://developer.microsoft.com/en-us/microsoft-edge/webview2/). The .NET runtime is included.
- This portable beta is unsigned. Check the published SHA-256 digest. If Windows blocks the file, leave its protections enabled.
- The optional direct NTFS scan in this build asks Windows to elevate a separate metadata reader. You can decline and use regular scans. Results from different scan modes can vary in coverage.
- **Cleanup permanently deletes confirmed items.** Check the selection first. Removing cookies can sign you out. The separate **Move to Recycle Bin** action in the file browser is available only for eligible items.
- This repository contains builds, documentation and media. Source code is not distributed here.

[Report a problem](https://github.com/Vadum4567890/strata-disk/issues) with your Windows version, file system and steps to reproduce. Remove personal paths, filenames and identifying details before sharing anything publicly.
