# windows-c-drive-cleanup

Cursor **Agent Skill** for safely reclaiming disk space on Windows **C:**.

Scan first, classify **Safe / Ask / Never**, require explicit approval before deletes, prefer moving bulky tool caches to a data drive via junctions, and use [PatchCleaner](https://www.homedev.com.au/free/patchcleaner) (GUI) for orphaned Windows Installer packages—never hand-delete `C:\Windows\Installer`.

## Install

Copy or clone this folder into your Cursor skills directory, for example:

```text
%USERPROFILE%\.cursor\skills\windows-c-drive-cleanup\
```

Required layout:

```text
windows-c-drive-cleanup/
  SKILL.md
  reference.md
  scripts/README.md
```

Restart Cursor or reload skills if needed, then ask the agent something like「帮我清理 C 盘」.

## What it does / does not do

| Does | Does not |
|------|----------|
| Measure free space and size hotspots | Auto-delete without a concrete approved list |
| Guide PatchCleaner for Installer orphans | Script-wipe `C:\Windows\Installer` or `WinSxS` |
| Prefer move + junction for Cursor/Playwright caches | Touch Documents / chat DBs / editor drafts |
| Report freed GB after each batch | Claim Microsoft endorses clearing Installer |

## Privacy

This repository is meant to be shared. Keep **machine-specific** notes (real usernames, exact free-space history, private project paths) in a local gitignored file such as `reference.local.md`—see `.gitignore`.

## License

MIT — see [LICENSE](LICENSE).

## Disclaimer

You are responsible for backups and for confirming deletions. Mis-cleaning system folders can break repair/uninstall of applications. Prefer PatchCleaner’s **Move** over **Delete**.
