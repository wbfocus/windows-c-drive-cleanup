# C Drive Cleanup — Reference

Generic notes for agents and humans using this skill. **Do not** commit machine-specific free-space logs, usernames, or real project paths here—keep those in a private `reference.local.md` (gitignored) if needed.

## Typical hotspots (illustrative ranges)

Sizes vary wildly by machine; treat the GB column as order-of-magnitude hints only.

| Path | Often large? | Notes |
|------|--------------|-------|
| `C:\Windows\SoftwareDistribution\Download` | Yes | Safe purge after stopping `wuauserv`/`bits`; full recurse can hang |
| `%LOCALAPPDATA%\Temp` | Yes | Skip locked files |
| `%APPDATA%\Cursor\User\globalStorage` (esp. `state.vscdb`) | Sometimes | Prefer move + junction; optional VACUUM |
| `C:\Windows\System32\DriverStore` | Yes | Superseded packages via `pnputil` only |
| `C:\Windows\Installer` | Yes | **Never hand-delete**; orphans → **PatchCleaner** (Move to backup preferred) |
| `C:\Windows\WinSxS` | Yes | DISM only if user insists |
| Third-party app caches / Documents | Often | Personal — ask |
| GPU vendor `ProgramData` packages | Sometimes | Ask before clearing |
| Hugging Face / model hubs | Sometimes | Identify models before delete |
| Browser profile Cache / Code Cache / GPUCache | Sometimes | Cache folders only |
| `C:\$WinREAgent` | Sometimes | Wait until after reboot if freshly written |
| Playwright browser downloads | Sometimes | Good junction candidate |

## Check junctions before re-moving

```powershell
$p = "$env:APPDATA\Cursor\User\globalStorage"
if (Test-Path -LiteralPath $p) {
  $i = Get-Item -LiteralPath $p -Force
  [bool]($i.Attributes -band [IO.FileAttributes]::ReparsePoint)
  $i.Target
}
```

Also verify Playwright-related junctions and `PLAYWRIGHT_BROWSERS_PATH` (User / Machine) if that was migrated earlier.

## Safe command snippets

### Recycle Bin

```powershell
Clear-RecycleBin -Force -ErrorAction SilentlyContinue
```

### Stop/start Windows Update services

```powershell
Stop-Service wuauserv,bits -Force
# ... purge Download ...
Start-Service bits,wuauserv
```

### Empty a folder quickly (contents only)

```powershell
function Clear-FolderContents {
  param([Parameter(Mandatory)][string]$Path)
  if (-not (Test-Path -LiteralPath $Path)) { return }
  $empty = Join-Path $env:TEMP ("empty-mirror-" + [guid]::NewGuid().ToString('N'))
  New-Item -ItemType Directory -Path $empty -Force | Out-Null
  cmd /c "robocopy `"$empty`" `"$Path`" /MIR /R:1 /W:1 /NFL /NDL /NJH /NJS /NP" | Out-Null
  Remove-Item -LiteralPath $empty -Force -EA SilentlyContinue
  Get-ChildItem -LiteralPath $Path -Force -EA SilentlyContinue | ForEach-Object {
    Remove-Item -LiteralPath $_.FullName -Recurse -Force -EA SilentlyContinue
  }
}
```

### Junction replace (folder)

```powershell
# After real data is on <DataDrive>\path\to\real
cmd /c "mklink /J `"C:\path\to\link`" `"D:\path\to\real`""
```

### DISM component cleanup (Ask first)

```powershell
DISM /Online /Cleanup-Image /StartComponentCleanup
```

### PatchCleaner (Installer orphans — Ask; prefer Move)

Official download: https://www.homedev.com.au/free/patchcleaner

```powershell
$pc = @(
  (Join-Path ${env:ProgramFiles(x86)} 'HomeDev\PatchCleaner\PatchCleaner.exe'),
  (Join-Path $env:ProgramFiles 'HomeDev\PatchCleaner\PatchCleaner.exe')
) | Where-Object { Test-Path -LiteralPath $_ }
if ($pc) { Start-Process -FilePath $pc[0] } else {
  'Not installed — guide user to official HomeDev PatchCleaner page'
}
```

Suggested Move target pattern: `<DataDrive>\backup\Installer-orphans`.

Workflow: size `C:\Windows\Installer` → if large, offer PatchCleaner in the Ask plan → if missing, link official download → user **Moves** orphans off C: → delete backup only after a quiet period → **verify + report** sizes.

## PowerShell pitfalls

- Do not write `foreach (...) { ... } | Sort-Object` when it yields an empty pipeline element error—assign to `$res` first, then sort.
- Prefer `-LiteralPath` for paths with `$` (e.g. `C:\$WinREAgent`).
- Huge file counts: report early; use robocopy empty-mirror or delete-by-known-path instead of `Measure-Object` on millions of files mid-conversation.
