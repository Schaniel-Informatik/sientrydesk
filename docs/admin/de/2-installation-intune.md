# Installation per Intune

Für Admins, an eine Gerätegruppe. English version: [../en/2-install-intune.md](../en/2-install-intune.md). Vorher
[1-vorbereitung.md](1-vorbereitung.md): Zugänge anlegen und `sientrydesk.json` erstellen. Bedienung und Störungen in
[3-betrieb.md](3-betrieb.md).

Zwei Win32-Apps an dieselbe **Gerätegruppe** (nicht Benutzer), damit die Zugänge nur auf den vorgesehenen Geräten
liegen und die App für jeden Benutzer dieser Geräte startet:

| Intune-App | Aus der Datei | Dazu kommt | Wird erneuert |
|---|---|---|---|
| **SI EntryDesk** | `SIEntryDesk-<Version>-win-x64.zip` | `sientrydesk.json` der Anlage | bei jedem Software-Update |
| **SI EntryDesk Tokens** | `SIEntryDesk-Tokens-<Version>.zip` (eigene Version, z. B. 1.1) | `tokens.txt` mit den Zugängen | jährlich mit den Zugängen |

Zwei ZIP-Dateien, zwei Ordner, je ein Vorbereitungsskript (`prepare-intune.ps1`). Das Paket der Zugänge hat eine eigene Version
und ändert sich selten. Ein verteiltes Paket der Zugänge passt auch zu neuen Programmversionen, es wird nur bei der
jährlichen Erneuerung neu erstellt oder wenn die Release-Notes es verlangen. So stehen die Zugänge nie im
Programmpaket, und ein Software-Update berührt sie nicht. Die Skripte geben ab 0.10.0 (Programm) bzw. 1.1 (Zugänge)
englische Meldungen aus, die Einstellungen für Intune zeigen sie mit den englischen Begriffen von Intune.

## Kurzanleitung
Vorher [1-vorbereitung.md](1-vorbereitung.md): Zugänge anlegen und `sientrydesk.json` erstellen.
1. Gerätegruppe in Entra anlegen, `IntuneWinAppUtil.exe` bereitlegen ([Details](#vorbereitung)).
2. `SIEntryDesk-<Version>-win-x64.zip` entpacken, `sientrydesk.json` neben `install.ps1` legen, Doppelklick auf
   `prepare-intune.cmd`. Die `.intunewin` in Intune als Win32-App „SI EntryDesk“ hochladen, Einstellungen wie
   angezeigt, Zuweisung an die Gerätegruppe ([Details](#app-1-si-entrydesk)).
3. `SIEntryDesk-Tokens-<Version>.zip` entpacken, `tokens.example.txt` als `tokens.txt` kopieren, Token und Schlüssel
   eintragen, Doppelklick auf `prepare-intune.cmd`. Als Win32-App „SI EntryDesk Tokens <Kennung>“ hochladen,
   Einstellungen wie angezeigt, abhängig von „SI EntryDesk“, Zuweisung an dieselbe Gerätegruppe
   ([Details](#app-2-si-entrydesk-tokens)).
4. Auf einem PC der Gruppe: Symbol unten rechts grün, Rechtsklick → „Testklingeln (nur dieser PC)“
   ([Testen](3-betrieb.md#testen-nach-der-installation)).

Update: in der App „SI EntryDesk“ Paketdatei und Erkennungsskript ersetzen, nie eine neue App mit Supersedence
([Software-Update](#software-update)).

## Vorbereitung
- **Gerätegruppe** in Entra ID: Entra Admin Center → Gruppen → Alle Gruppen → Neue Gruppe. Gruppentyp **Sicherheit**,
  Name z. B. „SIEntryDesk-Geräte“, Mitgliedschaftstyp **Zugewiesen**, unter Mitglieder die PCs hinzufügen. Zum
  Testen zuerst eine Gruppe mit einem einzigen PC. Weitere PCs kommen später einfach in die Gruppe.
- **Microsoft Win32 Content Prep Tool** (`IntuneWinAppUtil.exe`) auf dem Windows-PC, auf dem die Pakete entstehen,
  neben die entpackten Ordner legen. `prepare-intune.ps1` findet es dort, im Suchpfad oder unter Downloads.
- `sientrydesk.json` der Anlage, am einfachsten mit dem Einrichtungsassistenten (`SIEntryDesk.exe --setup`).
  Eine bestehende vor dem Packen prüfen: `SIEntryDesk.exe --setup <Pfad>\sientrydesk.json`, siehe
  [1-vorbereitung.md](1-vorbereitung.md#sientrydeskjson-erstellen).

## App 1: SI EntryDesk
1. `SIEntryDesk-<Version>-win-x64.zip` entpacken, `sientrydesk.json` in den Ordner neben `install.ps1` legen.
2. Im entpackten Ordner **Doppelklick auf `prepare-intune.cmd`**. Fehlt die `sientrydesk.json` oder findet es
   `IntuneWinAppUtil.exe` nicht, fragt es mit einem Dialog danach. Es prüft den Ordner (Programmdateien vollständig, `sientrydesk.json` gültig, keine `tokens.txt`, nichts
   Überzähliges), erzeugt `detect.ps1` und legt neben dem Paketordner `Intune-SIEntryDesk-<Version>` an, darin
   `SIEntryDesk-<Version>.intunewin` und `detect.ps1`. Am Schluss zeigt es die Einstellungen für Intune.
3. Intune → Apps → Windows → Erstellen → **Windows-App (Win32)**, die `.intunewin` hochladen:

| Einstellung | Wert |
|---|---|
| App-Version | die Version, z. B. `0.5.2` (nur Beschriftung) |
| Installationsbefehl | `powershell.exe -ExecutionPolicy Bypass -NoProfile -File .\install.ps1` |
| Deinstallationsbefehl | `powershell.exe -ExecutionPolicy Bypass -NoProfile -File .\uninstall.ps1` |
| Installationsverhalten | **System** |
| Neustart des Geräts | Keine bestimmte Aktion |
| Anforderungen | 64 Bit, Windows 11 |
| Erkennungsregel | **Benutzerdefiniertes Skript**: `detect.ps1` aus `Intune-SIEntryDesk-<Version>`. Als 32-Bit-Prozess ausführen: **Nein**. Signaturprüfung erzwingen: **Nein** |
| Zuweisung | **Erforderlich** → Gerätegruppe |

`detect.ps1` meldet „installiert“, wenn der Dienst vorhanden ist, `SIEntryDesk.exe` mindestens diese Version hat und
die installierte `sientrydesk.json` genau der aus dem Paket entspricht. So verteilt Intune auch eine geänderte
Konfiguration bei gleicher Version neu, z. B. neue Ablaufdaten. `install.ps1` legt `detect.ps1` zusammen mit
`uninstall.ps1` und `set-tokens.ps1` auch nach `C:\Program Files\SIEntryDesk`. Dort als Administrator ausgeführt,
zeigt es am Gerät dasselbe wie Intune: eine Zeile „installiert“ oder nichts.

Das Installationsskript fragt nichts, behält vorhandene Zugänge und startet die Tray-App nach einem Update wieder in
allen angemeldeten Sitzungen. Die Benutzer merken vom Update höchstens ein kurzes Verschwinden des Symbols.

Intune startet den Installationsbefehl als 32-Bit-Prozess. Die Skripte wechseln selbst in die 64-Bit-PowerShell,
der Befehl bleibt deshalb einfach `powershell.exe …`.

## App 2: SI EntryDesk Tokens
1. `SIEntryDesk-Tokens-<Version>.zip` entpacken, am besten auf einem vertrauenswürdigen Admin-PC.
2. Im entpackten Ordner `tokens.example.txt` als `tokens.txt` kopieren und die Werte direkt hinter `access=` und
   `protect=` einsetzen, ohne Leerzeichen, Anführungszeichen oder `<>`. Die Zeilen mit `#` dürfen bleiben:
   ```
   access=<Access-Token>
   protect=<Protect-Schlüssel>
   ```
3. Im selben Ordner **Doppelklick auf `prepare-intune.cmd`** und die Kennung der Zugänge (Jahr-Monat) bestätigen.
   Es prüft `tokens.txt` (Fehler mit Zeilennummer, nie mit Inhalt), erstellt neben dem Ordner
   `Intune-SIEntryDesk-Tokens-2026-09` mit `SIEntryDesk-Tokens-2026-09.intunewin`, **löscht `tokens.txt`** und
   zeigt die Einstellungen.
4. In Intune als Win32-App hinzufügen, Name z. B. „SI EntryDesk Tokens 2026-09“:

| Einstellung | Wert |
|---|---|
| Installationsbefehl | `powershell.exe -ExecutionPolicy Bypass -NoProfile -File .\set-tokens-intune.ps1 -Label 2026-09` |
| Deinstallationsbefehl | `powershell.exe -ExecutionPolicy Bypass -NoProfile -File .\set-tokens-intune.ps1 -Remove` |
| Installationsverhalten | **System** |
| Anforderungen | 64 Bit, Windows 11 |
| Erkennungsregel | Manuell, Registrierung: `HKEY_LOCAL_MACHINE\SOFTWARE\SIEntryDesk`, Wertname `TokenLabel`, **Zeichenfolgenvergleich**, *Ist gleich* `2026-09`, 32-Bit-App auf 64-Bit-Clients: **Nein** |
| Abhängigkeit | **SI EntryDesk**, automatisch installieren |
| Zuweisung | **Erforderlich** → dieselbe Gerätegruppe |

**Sicherheit:** Intune speichert den Paketinhalt verschlüsselt. Auf dem Gerät liegt `tokens.txt` nur während der
Installation im Zwischenspeicher der Intune-Erweiterung. Wer in Intune Apps verwalten darf, kann die Zugänge über
ein eigenes Paket austauschen, aber nicht auslesen. Die Kennung (`2026-09`) ist kein Geheimnis.

## Software-Update
**Wichtig: keine neue Programm-App mit Ablösung anlegen.** Die App mit den Zugängen hängt über die feste ID an
genau einer Programm-App. Wird diese von einer neuen App abgelöst, installiert Intune die Zugänge nicht mehr:
„App cannot be installed due to a supersedence relationship conflict“ (0x87D300DB), der PC bleibt ohne Zugänge rot.
Ist es doch passiert: in der App mit den Zugängen die Abhängigkeit auf die neue Programm-App umhängen, auf betroffenen Geräten
die 24-Stunden-Sperre zurücksetzen (siehe unten) und die alten Programm-Apps löschen.

Neues `SIEntryDesk-<Version>-win-x64.zip` entpacken, `sientrydesk.json` dazulegen, `prepare-intune.ps1` ausführen.
In Intune die App **SI EntryDesk** bearbeiten: Paketdatei und Erkennungsskript ersetzen, *App-Version* nachführen.
Dasselbe, wenn sich nur die `sientrydesk.json` ändert. *App-Version* ist nur eine Beschriftung in den Berichten,
welche Version ein Gerät wirklich hat, steht auf dem Gerät.

**Wann die Geräte das Update holen:** Erst bei der nächsten Neubewertung der App, und die kommt für eine installierte
App bis zu **24 Stunden** nach der letzten (Global Re-evaluation Schedule). Neustart der Intune-Erweiterung oder des
Geräts beschleunigt das nicht. Das Unternehmensportal zeigt in der Zwischenzeit schon die neue *App-Version* mit
„Installiert“; das ist nur die Beschriftung und der alte Prüfstand. Für die Benutzer ist der Tag Verzögerung kein
Problem. Ein Testgerät sofort aktualisieren: Sperre zurücksetzen wie unter
[Fehlgeschlagene App sofort neu versuchen](#fehlgeschlagene-app-sofort-neu-versuchen), nur mit der App-ID von
„SI EntryDesk“.

## Zugänge jährlich erneuern
1. Neue Zugänge anlegen ([Rechte wie bei der Installation](1-vorbereitung.md#zugänge-anlegen)). Aus dem aktuellen `SIEntryDesk-Tokens-<Version>.zip` wie oben ein
   neues Paket mit `prepare-intune.ps1 -Label 2027-09` erstellen, App „SI EntryDesk Tokens 2027-09“.
2. In Intune als neue App anlegen, die die bisherige App mit den Zugängen (z. B. „SI EntryDesk Tokens 2026-09“) per
   **Ablösung** ersetzt, *ohne* Deinstallation.
3. Die neuen Ablaufdaten in der `sientrydesk.json` nachführen und mit der App SI EntryDesk verteilen, siehe
   Software-Update.
4. Wenn alle Geräte die neue Kennung melden: die alten Zugänge in UniFi löschen.

## Kontrolle
- Auf dem Gerät als Benutzer: `C:\Program Files\SIEntryDesk\App\SIEntryDesk.exe --check` oder Rechtsklick auf
  das Symbol → „Prüfen …“. Zeigt alle Voraussetzungen grün, orange oder rot.
- Intune → App → Geräteinstallationsstatus. Der Bericht hinkt nach, oft um eine Stunde und mehr.
- Sofort prüfen lassen statt warten: auf dem Gerät als Administrator
  `Restart-Service IntuneManagementExtension`. Die Intune-Erweiterung prüft dann ihre Apps gleich neu.
- Installierte Version auf dem Gerät:
  `(Get-Item 'C:\Program Files\SIEntryDesk\App\SIEntryDesk.exe').VersionInfo.FileVersion`.
- Auf dem Gerät: `HKLM\SOFTWARE\SIEntryDesk` mit `Version` und `TokenLabel`, Symbol grün, Protokoll unter
  `C:\ProgramData\SIEntryDesk\logs`.
- Fehlt `TokenLabel`, obwohl die Zugänge installiert waren: Bis 0.10.0 hat das Update des Programms `TokenLabel`
  gelöscht (und das Paket der Zugänge bis 1.2 umgekehrt `Version`). Die Zugänge selbst bleiben, der Dienst bleibt
  verbunden. Intune installiert die App mit den Zugängen bei der nächsten Neubewertung einfach nochmals, danach ist sie
  wieder erkannt. Ab 0.10.1 bleiben die Werte des anderen Pakets erhalten, es ist nichts zu tun.
- Installation über Intune: `C:\Windows\Temp\SIEntryDesk-install.log`. Intune selbst:
  `C:\ProgramData\Microsoft\IntuneManagementExtension\Logs\AppWorkload.log`.
- „Nach erfolgreicher Installation nicht erkannt“ (0x87D1041C): Das Skript lief durch, die Erkennung passt nicht.
  `C:\Program Files\SIEntryDesk\detect.ps1` als Administrator ausführen; ohne Ausgabe fehlt etwas.

### Fehlgeschlagene App sofort neu versuchen
Nach einem Fehler, aber auch nach einer erfolgreichen Installation, bewertet die Intune-Erweiterung eine Win32-App
erst nach **24 Stunden** wieder (Global Re-evaluation Schedule). Neustart der Erweiterung oder des Geräts ändert daran
nichts, auch nicht ein neues Paket. Im Protokoll `AppWorkload.log` steht dann „Reevaluation interval is not expired“.
Auf einem Testgerät lässt sich der lokale Zustand zurücksetzen, die App wird dabei nicht deinstalliert. Die App-IDs
stehen in Intune in der Adresse der App (`…/appId/<App-ID>`), PowerShell als Administrator:
```powershell
& {
    $appIds = '<App-ID SI EntryDesk>', '<App-ID der App mit den Zugängen>'
    $root = 'HKLM:\SOFTWARE\Microsoft\IntuneManagementExtension\Win32Apps'
    foreach ($scope in Get-ChildItem $root -ErrorAction SilentlyContinue) {
        foreach ($appId in $appIds) {
            Get-ChildItem $scope.PSPath | Where-Object { $_.PSChildName -like "$appId*" } | Remove-Item -Recurse -Force
            Get-ChildItem (Join-Path $scope.PSPath 'GRS') -ErrorAction SilentlyContinue |
                Where-Object { (Get-Item $_.PSPath).Property | Where-Object { $_ -like "$appId*" } } |
                Remove-Item -Recurse -Force
        }
    }
    Restart-Service IntuneManagementExtension
}
```
