# Scripts for windows-c-drive-cleanup

Put long-running or Cursor-locking migrations here (or on a data drive) so they can run **detached** from the IDE.

## When a detached script is required

- Moving `%APPDATA%\Cursor\User\globalStorage` while Cursor holds `state.vscdb`
- Any migrate that must quit Cursor, then relaunch it

Pattern:

1. Write `migrate-....ps1` under this folder or a user-chosen scripts directory on a data drive
2. `Start-Process powershell.exe -ArgumentList '-NoProfile','-ExecutionPolicy','Bypass','-File',<script>`
3. Script: close Cursor → move → `mklink /J` → verify → relaunch Cursor
4. Log somewhere outside the chat transcript (e.g. `<DataDrive>\devtools\scripts\logs\`)

## Example destinations (customize)

| Item | Example |
|------|---------|
| Playwright browsers | `<DataDrive>\devtools\tools\playwright-browsers` |
| Cursor globalStorage (real) | `<DataDrive>\devtools\cursor-data\Roaming\User\globalStorage` |
| Helper scripts / logs | `<DataDrive>\devtools\scripts\` |

Do not commit machine secrets, usernames, or absolute personal paths into this repo.
