# windows-c-drive-cleanup

**English** | [简体中文](./README.zh-CN.md)

> Prefer automatic language? Open the docs site:  
> https://wbfocus.github.io/windows-c-drive-cleanup/  
> (Chinese browsers → Chinese README; others → English)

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

Restart Cursor or reload skills if needed, then ask the agent something like: “Help me clean up the C: drive.”

## What it does / does not do

| Does | Does not |
|------|----------|
| Measure free space and size hotspots | Auto-delete without a concrete approved list |
| Guide PatchCleaner for Installer orphans | Script-wipe `C:\Windows\Installer` or `WinSxS` |
| Prefer move + junction for Cursor/Playwright caches | Touch Documents / chat DBs / editor drafts |
| Report freed GB after each batch | Claim Microsoft endorses clearing Installer |

## Privacy

This repository is meant to be shared. Keep **machine-specific** notes (real usernames, exact free-space history, private project paths) in a local gitignored file such as `reference.local.md`—see `.gitignore`.

## Language / docs site

| File | Audience |
|------|----------|
| [README.md](./README.md) | English (also what GitHub shows on the repo home page) |
| [README.zh-CN.md](./README.zh-CN.md) | Simplified Chinese |
| [Docs site](https://wbfocus.github.io/windows-c-drive-cleanup/) | Picks CN/EN from browser language |

> Note: `github.com/.../windows-c-drive-cleanup` always renders `README.md`. Browser-based switching is provided by the docs site above.

## License

MIT — see [LICENSE](LICENSE). Copyright (c) 2026 [wbfocus](https://github.com/wbfocus).

## Disclaimer

You are responsible for backups and for confirming deletions. Mis-cleaning system folders can break repair/uninstall of applications. Prefer PatchCleaner’s **Move** over **Delete**.
