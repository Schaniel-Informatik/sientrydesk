# Installation by hand

For admins, on single PCs. German version: [../de/2-installation-von-hand.md](../de/2-installation-von-hand.md). First
[1-preparation.md](1-preparation.md): create the credentials and `sientrydesk.json`. For many PCs:
[2-install-intune.md](2-install-intune.md). Operation and troubleshooting in [3-operation.md](3-operation.md).

## Quick start
For one PC by hand. First create the Access token and the Protect key in UniFi
([Create the credentials](1-preparation.md#create-the-credentials)).
1. Unpack `SIEntryDesk-<version>-win-x64.zip`.
2. In the unpacked folder start `.\App\SIEntryDesk.exe --setup`, go through all steps and save `sientrydesk.json` next
   to `install.ps1` ([details](1-preparation.md#create-sientrydeskjson)).
3. PowerShell as administrator in the same folder, then enter token and key ([details](#install)):
   ```powershell
   powershell -ExecutionPolicy Bypass -File .\install.ps1 -SetTokens
   ```
4. The icon at the bottom right is green. Right click → "Test ring (this PC only)"
   ([Testing](3-operation.md#testing-after-the-installation)).

More PCs: unpack the package, put the same `sientrydesk.json` next to it, step 3. Update: the same without
`-SetTokens`. Via Intune: [2-install-intune.md](2-install-intune.md).

## Install
Put `sientrydesk.json` next to `install.ps1`, then in the unpacked folder, PowerShell **as administrator**:
```powershell
powershell -ExecutionPolicy Bypass -File .\install.ps1 -SetTokens
```
`-SetTokens` asks for the Access token and the Protect key without echo (empty = no live view) and stores both
encrypted on this PC ([Where the credentials are stored](3-operation.md#where-the-credentials-are-stored)). They are not in
`sientrydesk.json`. Therefore every PC needs `-SetTokens` for the first installation, but not for an update.

The script:
1. checks `sientrydesk.json` (valid JSON, `Host` and `AccessPin` present, `Language` known)
2. stops running instances of service and app
3. copies the program and the admin scripts to `C:\Program Files\SIEntryDesk`
4. sets up the service under its own account `NT SERVICE\SIEntryDesk`, with restart after a crash
5. creates `C:\ProgramData\SIEntryDesk`, readable only by SYSTEM, administrators and the service
6. takes over `sientrydesk.json` there
7. stores the credentials (with `-SetTokens`) or keeps existing ones
8. registers the autostart for all users, blocks inbound connections of the app in the firewall (rule
   "SI EntryDesk: no inbound access"), allows the service UDP 47801 from the local subnet (rule "SI EntryDesk:
   coordination between PCs"), creates the Start menu entry and starts service and app

| Case | Command |
|---|---|
| First installation | `powershell -ExecutionPolicy Bypass -File .\install.ps1 -SetTokens` |
| Update, credentials stay | `powershell -ExecutionPolicy Bypass -File .\install.ps1` |
| Live view without ringing off on this PC | additionally `-NoLiveView` |
| Talkback off on this PC | additionally `-NoTalk` |
| Only renew the credentials | `powershell -ExecutionPolicy Bypass -File "C:\Program Files\SIEntryDesk\set-tokens.ps1"` |
| Remove | `powershell -ExecutionPolicy Bypass -File "C:\Program Files\SIEntryDesk\uninstall.ps1"`, with `-KeepData` configuration, credentials and logs stay |

Afterwards: icon at the bottom right green, see [3-operation.md](3-operation.md#testing-after-the-installation).

## Check and help
After the installation: `SIEntryDesk.exe --check` or right click on the icon → "Check …", see
[3-operation.md](3-operation.md#troubleshooting). `SIEntryDesk.exe --help` and `SIEntryDesk.Service.exe --help` show all
calls.
