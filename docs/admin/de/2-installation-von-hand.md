# Installation von Hand

Für Admins, auf einzelnen PCs. English version: [../en/2-install-by-hand.md](../en/2-install-by-hand.md). Vorher
[1-vorbereitung.md](1-vorbereitung.md): Zugänge anlegen und `sientrydesk.json` erstellen. Für viele PCs:
[2-installation-intune.md](2-installation-intune.md). Bedienung und Störungen in [3-betrieb.md](3-betrieb.md).

## Kurzanleitung
Für einen PC von Hand. Vorher in UniFi Access-Token und Protect-Schlüssel anlegen
([Zugänge anlegen](1-vorbereitung.md#zugänge-anlegen)).
1. `SIEntryDesk-<Version>-win-x64.zip` entpacken.
2. Im entpackten Ordner `.\App\SIEntryDesk.exe --setup` starten, alle Schritte durchgehen und die `sientrydesk.json`
   neben `install.ps1` speichern ([Details](1-vorbereitung.md#sientrydeskjson-erstellen)).
3. PowerShell als Administrator im selben Ordner, dann Token und Schlüssel eingeben
   ([Details](#installieren)):
   ```powershell
   powershell -ExecutionPolicy Bypass -File .\install.ps1 -SetTokens
   ```
4. Das Symbol unten rechts ist grün. Rechtsklick → „Testklingeln (nur dieser PC)“
   ([Testen](3-betrieb.md#testen-nach-der-installation)).

Weitere PCs: Paket entpacken, dieselbe `sientrydesk.json` daneben legen, Schritt 3. Update: dasselbe ohne
`-SetTokens`. Per Intune: [2-installation-intune.md](2-installation-intune.md).

## Installieren
`sientrydesk.json` neben `install.ps1` legen, dann im entpackten Ordner, PowerShell **als Administrator**:
```powershell
powershell -ExecutionPolicy Bypass -File .\install.ps1 -SetTokens
```
`-SetTokens` fragt verdeckt den Access-Token und den Protect-Schlüssel ab (leer = kein Livebild) und speichert beide
verschlüsselt auf diesem PC ([Wo die Zugänge gespeichert sind](3-betrieb.md#wo-die-zugänge-gespeichert-sind)). In der
`sientrydesk.json` stehen sie nicht. Deshalb braucht jeder PC bei der Erstinstallation `-SetTokens`, bei einem Update
nicht.

Das Skript richtet ein:
1. prüft die `sientrydesk.json` (gültiges JSON, `Host` und `AccessPin` vorhanden, `Language` bekannt)
2. beendet laufende Instanzen von Dienst und App
3. kopiert Programm und Admin-Skripte nach `C:\Program Files\SIEntryDesk`
4. richtet den Dienst unter dem eigenen Konto `NT SERVICE\SIEntryDesk` ein, mit Neustart bei Absturz
5. legt `C:\ProgramData\SIEntryDesk` an, lesbar nur für SYSTEM, Administratoren und den Dienst
6. übernimmt die `sientrydesk.json` dorthin
7. speichert die Zugänge (mit `-SetTokens`) oder lässt vorhandene stehen
8. trägt den Autostart für alle Benutzer ein, sperrt eingehende Verbindungen der App in der Firewall (Regel
   „SI EntryDesk: no inbound access“), erlaubt dem Dienst UDP 47801 aus dem lokalen Subnetz (Regel „SI EntryDesk:
   coordination between PCs“), legt den Eintrag im Startmenü an und startet Dienst und App. Die Regeln heissen ab
   0.10.0 englisch, die deutschen Namen früherer Versionen räumt das Skript weg

| Fall | Befehl |
|---|---|
| Erstinstallation | `powershell -ExecutionPolicy Bypass -File .\install.ps1 -SetTokens` |
| Update, Zugänge bleiben | `powershell -ExecutionPolicy Bypass -File .\install.ps1` |
| Livebild ohne Klingeln auf diesem PC aus | zusätzlich `-NoLiveView` |
| Gegensprechen auf diesem PC aus | zusätzlich `-NoTalk` |
| Nur die Zugänge erneuern | `powershell -ExecutionPolicy Bypass -File "C:\Program Files\SIEntryDesk\set-tokens.ps1"` |
| Entfernen | `powershell -ExecutionPolicy Bypass -File "C:\Program Files\SIEntryDesk\uninstall.ps1"`, mit `-KeepData` bleiben Konfiguration, Zugänge und Protokolle |

Danach: Symbol unten rechts grün, siehe [3-betrieb.md](3-betrieb.md#testen-nach-der-installation).

## Prüfen und Hilfe
Nach der Installation: `SIEntryDesk.exe --check` oder Rechtsklick auf das Symbol → „Prüfen …“, siehe
[3-betrieb.md](3-betrieb.md#störungen). `SIEntryDesk.exe --help` und `SIEntryDesk.Service.exe --help` zeigen alle
Aufrufe.
