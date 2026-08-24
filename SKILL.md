---
name: windows-c-drive-cleanup
description: >-
  Safely audits and cleans Windows C: drive space: scan-first, classify junk vs
  personal data, require explicit approval before deletes, prefer moving Cursor
  and other bulky tool caches to a data drive via junctions; for large
  C:\Windows\Installer, guide PatchCleaner for orphaned .msi/.msp (never
  hand-delete Installer). Use when the user mentions C盘清理, C盘空间不足,
  磁盘挤爆, temp/cache cleanup, Windows\Installer, PatchCleaner, or moving
  Cursor/Playwright caches off C:.
---

# Windows C Drive Cleanup (Safe)

Cursor Agent Skill for reclaiming space on Windows **C:** without wrecking personal data or the Windows Installer cache.

## Hard rules

1. **Scan first. Delete nothing until the user approves a concrete list.**
2. **Never delete personal data** (Documents, Desktop, chat apps, cloud-disk incomplete downloads, video-editor drafts, photos, project source).
3. **Never hand-delete** `C:\Windows\Installer` or `C:\Windows\WinSxS`. For Installer orphans (`.msi` / `.msp`), **guide PatchCleaner** (see below)—do not invent PowerShell wipes of that folder.
4. Prefer **move-to-data-drive + junction** for Cursor / Playwright / other tool caches over deleting.
5. Confirm exact paths with `Resolve-Path` / `-LiteralPath` checks before any delete or move.
6. Skip locked files; do not kill apps unless the user agrees (or a dedicated migration script is used).
7. After each cleanup batch (including PatchCleaner Move), **verify sizes and report** freed GB, C: free/used, and backup paths. Optionally note machine-local numbers in a **private** file (e.g. `reference.local.md`) that is **not** committed.

**Optional user preference (ask once):** many dual-drive PCs keep environments and bulky caches on **D:** (or another data volume). Treat paths like `D:\devtools\...` below as **examples**—confirm the user’s preferred data-drive root before moving anything.

## Workflow

Copy and track:

```
Progress:
- [ ] 1. Measure C: free/used
- [ ] 2. Size top-level C:\ folders
- [ ] 3. Drill %USERPROFILE%\AppData + Windows hotspots (include Installer size)
- [ ] 4. Classify: Safe / Ask / Never (Installer orphans → PatchCleaner Ask)
- [ ] 5. Present plan + sizes; get explicit approval
- [ ] 6. Execute only approved items
- [ ] 7. Verify free space + summarize cleanup results (required after PatchCleaner Move too)
```

### 1) Quick measure

```powershell
Get-PSDrive C | Select-Object @{n='UsedGB';e={[math]::Round($_.Used/1GB,2)}},@{n='FreeGB';e={[math]::Round($_.Free/1GB,2)}}
```

### 2) Folder sizing (avoid empty-pipe bugs)

Assign `foreach` results to a variable, then pipe:

```powershell
$res = foreach ($d in (Get-ChildItem C:\ -Force -Directory -EA SilentlyContinue)) {
  $s = (Get-ChildItem $d.FullName -Force -Recurse -File -EA SilentlyContinue |
    Measure-Object Length -Sum).Sum
  [PSCustomObject]@{ Path = $d.FullName; GB = [math]::Round($s/1GB, 2) }
}
$res | Sort-Object GB -Descending | Format-Table -AutoSize
```

For huge trees (e.g. `SoftwareDistribution\Download` with millions of files), prefer targeted known paths over full recursive scans that can hang for a long time.

### 3) Classification template

Present three tables before any mutation:

**Safe (typical)**
- `C:\Windows\SoftwareDistribution\Download` — stop `wuauserv`/`bits`, purge, restart services
- `%LOCALAPPDATA%\Temp`, `C:\Windows\Temp`, Recycle Bin
- Crash dumps (`*.dmp`) under known dump / WER locations
- `C:\Windows\LiveKernelReports`
- Browser Cache / Code Cache / GPUCache / Service Worker CacheStorage only
- Package-manager caches (e.g. npm) when the user agrees
- ML / Hugging Face model caches only after identifying which models

**Ask first**
- Cursor `state.vscdb` / bulky `globalStorage` — prefer **move to data drive + junction**; optional SQLite VACUUM later
- Playwright browsers — move off C: + set `PLAYWRIGHT_BROWSERS_PATH` + junction old paths
- DriverStore superseded packages via `pnputil` only
- `C:\$WinREAgent` — only after reboot if recently written
- Large third-party app caches (video editors, IM, cloud disk, GPU vendor packages) — user must confirm
- `C:\Windows\Installer` when large (often 10GB+) — **PatchCleaner for orphaned `.msi`/`.msp` only** (user runs the GUI; prefer Move→backup over Delete)

**Never (without explicit separate request + strong warning)**
- Hand-deleting or scripting wipes of `C:\Windows\Installer` (use PatchCleaner instead)
- `C:\Windows\WinSxS` (DISM only if the user insists)
- Documents / Desktop / chat databases / cloud incomplete downloads / editor project drafts
- Mystery folders under `C:\Windows\` — report only

### 4) Approval gate

Ask which Safe items to run and which Ask items to include. Do not continue from vague status-only replies—reconfirm the concrete list.

### 5) Execution patterns

**Windows Update download cache**
1. Confirm path is exactly `C:\Windows\SoftwareDistribution\Download`
2. Stop `wuauserv` and `bits`
3. Purge contents (robocopy mirror-empty is faster for huge trees)
4. Start services again

**Temp / dumps / reports**
- Delete **contents** of known temp folders, not the folder itself
- Delete only named dump files when identified

**Move bulky data off C: (preferred for Cursor / Playwright)**
1. Agree a data-drive root with the user (example: `D:\devtools\...`)
2. If processes lock files, use a **detached** migration script: close app → move → `mklink /J` → relaunch
3. Keep SQLite DB + `-wal` + `-shm` on the **same volume**
4. Verify: source has ReparsePoint, target has real bytes, C: free increased

**Playwright (example layout—customize per user)**
- Real store example: `<DataDrive>\devtools\tools\playwright-browsers`
- Set User (and optionally Machine) `PLAYWRIGHT_BROWSERS_PATH` to that path
- Junction common leftover folders under `%USERPROFILE%` / `%LOCALAPPDATA%` back to the real store

**Cursor `globalStorage` (example layout—customize per user)**
- Real data example: `<DataDrive>\devtools\cursor-data\Roaming\User\globalStorage`
- Junction: `%APPDATA%\Cursor\User\globalStorage`

**`C:\Windows\Installer` orphans → PatchCleaner (Ask; agent does not auto-delete)**

When sizing shows `C:\Windows\Installer` is a meaningful hotspot (typically multi-GB), treat it as an **Ask** item and guide the user—do **not** `Remove-Item` / robocopy-wipe that folder.

1. **Explain briefly:** Windows keeps cached `.msi`/`.msp` for repair/uninstall; some become *orphaned* (no longer referenced). PatchCleaner (HomeDev) compares Installer files to Windows Installer’s known package list and flags orphans.
2. **Detect if installed:**

```powershell
$pc = @(
  (Join-Path ${env:ProgramFiles(x86)} 'HomeDev\PatchCleaner\PatchCleaner.exe'),
  (Join-Path $env:ProgramFiles 'HomeDev\PatchCleaner\PatchCleaner.exe')
) | Where-Object { Test-Path -LiteralPath $_ }
Get-ItemProperty 'HKLM:\Software\Microsoft\Windows\CurrentVersion\Uninstall\*',
  'HKLM:\Software\WOW6432Node\Microsoft\Windows\CurrentVersion\Uninstall\*' -EA SilentlyContinue |
  Where-Object { $_.DisplayName -match 'PatchCleaner' } |
  Select-Object DisplayName, DisplayVersion, InstallLocation
$pc
```

3. **If missing — guide download (do not scrape random mirrors):**
   - Official: [https://www.homedev.com.au/free/patchcleaner](https://www.homedev.com.au/free/patchcleaner)
   - Also listed on SourceForge as *patchcleaner* by *homedev*
   - Tell the user to install from that page, then re-run detect / open the app
4. **If present — open for the user** (optional, after they agree):

```powershell
Start-Process -FilePath $pc[0]
```

5. **Instruct safe GUI workflow (user clicks):**
   - Scan / refresh → review **Orphaned** list and size
   - Prefer **Move** to a backup folder on a data drive (example: `D:\backup\Installer-orphans`), **not** immediate Delete
   - Optionally set PatchCleaner’s `MoveLocation` in its `user.config` to that folder before launch
   - Keep backup for days/weeks; only Delete after confirming uninstall/repair of apps still works
   - False positives are possible (author documents edge cases such as some Adobe Reader patches)—Move is the recovery path
6. **After user says Move finished — verify and report (required):** run the checklist below, then give a short cleanup-results summary. Do not skip this step.
7. **Agent must not:** silently delete Installer contents, run unattended PatchCleaner delete, or claim Microsoft officially endorses clearing that folder.

**Post-PatchCleaner Move verification (run after user confirms Move done)**

```powershell
$inst = (Get-ChildItem -LiteralPath 'C:\Windows\Installer' -Force -Recurse -File -EA SilentlyContinue |
  Measure-Object Length -Sum).Sum
$bak = 'D:\backup\Installer-orphans'   # replace with the Move path used on that PC
$bakSum = (Get-ChildItem -LiteralPath $bak -Force -Recurse -File -EA SilentlyContinue |
  Measure-Object Length -Sum).Sum
$c = Get-PSDrive C
[PSCustomObject]@{
  InstallerGB = [math]::Round($inst/1GB, 2)
  BackupGB    = [math]::Round($bakSum/1GB, 2)
  BackupFiles = (Get-ChildItem -LiteralPath $bak -Force -Recurse -File -EA SilentlyContinue).Count
  C_FreeGB    = [math]::Round($c.Free/1GB, 2)
  C_UsedGB    = [math]::Round($c.Used/1GB, 2)
}
```

Report to the user at minimum:
- Orphans moved: backup path, file count, GB
- `C:\Windows\Installer` size now vs before (if known)
- C: free/used now and approximate GB recovered on C
- Reminder: keep the backup for a while; do not delete the backup folder until uninstall/repair looks fine

### 6) Final report

Include (every cleanup batch, including PatchCleaner Move):
- What was cleaned / moved (paths + GB)
- GB freed and current C: free / used
- What was intentionally left alone
- Remaining optional optimizations (do not auto-run)
- For PatchCleaner: backup location still holds the orphans until the user later chooses to delete the backup

## Example data-drive layout

Use as a **template** after confirming the user’s drives:

| Kind | Example path |
|------|----------------|
| Tool caches / browsers | `<DataDrive>\devtools\tools\...` |
| Cursor Roaming bulky data | `<DataDrive>\devtools\cursor-data\Roaming\...` |
| Installer orphan backup | `<DataDrive>\backup\Installer-orphans` |
| Detached migration scripts / logs | `<DataDrive>\devtools\scripts\` |

## Extra detail

- Snippets and hotspot catalog: [reference.md](reference.md)
- Detached migration notes: [scripts/README.md](scripts/README.md)
