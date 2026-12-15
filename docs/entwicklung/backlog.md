# Offene Punkte

In 0.3.0 umgesetzt: Programm-Icon, Linksklick-Menü, Kameranamen aus Protect, Statusfarben (rot mit Meldung nach 30 s,
grau ohne Meldung ausserhalb des Firmennetzes), Klingel pausieren, Livebild ohne Klingeln 60 s, „Ton an“ stoppt den
Klingelton, „Ton der Tür automatisch einschalten“ pro Benutzer, Konfigurationsdatei statt Installer-Parameter,
`set-tokens.ps1`, `show-pins`, Warnung vor ablaufenden Schlüsseln.

## Für den nächsten Build umgesetzt (noch nicht gebaut)
- Erinnerung vor Ablauf: ab 14 Tagen einmal pro Tag eine Meldung auf jeder App, Symbol erst dann orange.
- Fenster nach Rufende 10 s offen, Livebild läuft weiter. In dieser Zeit noch öffnen nach 108 (Besucher hat
  abgebrochen) und 105 (niemand hat abgenommen), nicht nach 400 und 106. Kein zweites Öffnen, wenn schon geöffnet.
- Öffnung ohne Namen („N/A“) als „Tür geöffnet“.
- Anleitung: ein Access-Token (Gerät = Anzeigen, Standorte = Bearbeiten). Protect-Schlüssel unter Marcels Konto
  (Variante A, Risiko zur Kenntnis genommen).

## Nächste Version
- **Beobachtung, noch nicht weiter verfolgen** (22.10.): Mit Headset scheint das Verbinden beim Sprechen etwas langsam.
  Erst eine genaue Beschreibung abwarten (wie lange, welches Headset, beim ersten oder jedem Drücken). Ohne Headset ist
  das Sprechen mit 0.7.1 besser als mit 0.6.1.
- **Intune: Paketdatei und Erkennungsskript gehören zusammen** (entschieden 22.10., nach dem Fehler beim Verteilen von
  0.7.1: Erkennungsskript 0.7.1 hochgeladen, Paketdatei noch 0.7.0 → 0x87D1041C „not detected after installation“).
  (1) `prepare-intune.ps1`: Erkennungsskript heisst `detect-<Version>.ps1`, die Zusammenfassung ist eine Checkliste mit
  Paketdatei, Erkennungsskript und App-Version, alle mit derselben Version, plus Hinweis, den Upload abzuwarten;
  `intune.md` nachführen. (2) `tools/intune-check.ps1`: rote Zeile, wenn die Version im Namen der Paketdatei nicht zur
  Version im Erkennungsskript passt. Nur Verteilskripte, keine neue Programmversion nötig.
- **Offen, Test durch Marcel:** In einem Teams-Call geht der Call beim Klingeln sofort auf „Halten“. Die App nutzt dafür nichts Bewusstes (Klingelton und Ton der Tür über das Standardgerät, nur das Mikrofon über das Kommunikationsgerät). Eingrenzen: Testklingeln im Call (nur Fenster und Klingelton), dasselbe mit Lautsprechern statt Headset, dann echtes Klingeln (Livebild mit Ton der Tür); Headset-Modell notieren. Danach gezielt beheben. Keine Auswahl „Klingel oder Call“: Teams lässt sich über offizielle Wege nicht halten oder fortsetzen, und das Klingelfenster lässt die Wahl schon.

## Wechsel auf .NET 12 (geplant Anfang 2028)
- **Stand 15.12.2026:** SDK 10 und Zielversion `net10.0` (LTS). Updates von Microsoft: .NET 10 bis 14.11.2028,
  .NET 11 (STS) ebenfalls nur bis 14.11.2028. .NET 12 (LTS) erscheint voraussichtlich im November 2027.
- **Entscheid 15.12.:** .NET 11 auslassen. Anfang 2028 auf .NET 12 wechseln, SDK und Zielversion zusammen, wenn die
  ersten Korrekturen von Microsoft draussen sind. Bis zum Ende von .NET 10 bleiben dann rund 8 Monate.
- **Warum nicht SDK 11** (getestet 15.12. mit 11.0.101): Der Build läuft durch, aber im App-Paket fehlt
  `App\libvlc\` (nur Warnung NETSDK1236), also kein Livebild. Die Tests (`net10.0`) starten ohne .NET-10-Laufzeit
  nicht. Für die PCs bringt SDK 11 nichts, die App liefe weiter mit .NET 10. Homebrew hatte am 12.12. beim Update
  auf SDK 11 das SDK 10 entfernt, `brew reinstall --cask dotnet-sdk@10` stellt es wieder her.
- **Beim Wechsel anpassen:** `global.json`, `TargetFramework` in allen Projekten (auch Tests und
  `tools/SIEntryDesk.DevCli`), `dotnet-version` in `.github/workflows/build.yml`, README und CONTRIBUTING.
  **Prüfen:** Dateiliste des ZIP mit dem letzten Release vergleichen (`App\libvlc\` muss drin sein), dann unter
  Windows Livebild, Gegensprechen und Öffnen testen.
- **Bis dahin:** Die App bringt .NET in der `.exe` mit. Sicherheitskorrekturen von .NET kommen nur mit einem neuen
  Build von SI EntryDesk auf die PCs. Homebrew hält das SDK 10 auf dem Mac aktuell.

## 0.10.1 (umgesetzt 12.–16.11., noch nicht gebaut, wartet auf das Gegenlesen)
- Englische Namen der Access-Rechte wie im Token-Dialog (Screenshot von Marcel 12.11.): **Locations** (nicht
  „Location“), **Device**, Werte None / View / Edit. Auch die überzähligen Rechte in Prüfen heissen jetzt wie im Dialog:
  „People & Groups“, „Access Policy“, „System Log“.
- Paket der Zugänge 1.2 (Text in `set-tokens-intune.ps1`), danach 1.3 (siehe unten). In Intune nichts neu hochladen.
- **Registrierung: Pakete löschen sich nicht mehr gegenseitig die Werte** (gefunden 12.11. beim Verteilen von 0.10.0
  auf einer Test-VM). `install.ps1` und `set-tokens-intune.ps1` legten `HKLM\SOFTWARE\SIEntryDesk` mit
  `New-Item -Force` an, das den bestehenden Schlüssel leer neu erstellt: Das Programm-Update löschte `TokenLabel`
  (Erkennungsregel der Zugänge, Intune installiert sie bei der nächsten Neubewertung auf jedem aktualisierten PC
  nochmals), die Zugänge löschten `Version` (nur Anzeige, die Erkennung des Programms prüft sie nicht). Jetzt: Schlüssel
  nur anlegen, wenn er fehlt. `uninstall.ps1` löscht nur noch `Version`, `TokenLabel` nur ohne `-KeepData` (dann sind
  auch die Zugänge weg), den Schlüssel nur, wenn er leer ist. `set-tokens-intune.ps1 -Remove` löschte schon nur
  `TokenLabel`. Paket der Zugänge 1.3. Betroffene PCs: nichts tun, die App mit den Zugängen ist nach ihrer erneuten
  Installation wieder erkannt; ab 0.10.1 passiert es nicht mehr. Das Paket der Zugänge 1.3 muss nicht in Intune, der
  Fehler auf dieser Seite betrifft nur die Anzeige von `Version`.
- Einrichtungsassistent: Der Speichern-Dialog schlägt den entpackten Paketordner vor (dort, wo `install.ps1` liegt),
  ausser eine andere sientrydesk.json wurde geladen. Vorher öffnete er meist „Dokumente“.
- Admin-Doku nach Durchsicht durch Marcel (16.11.) neu aufgeteilt, deutsch jetzt in `docs/admin/de/` (im Paket
  weiterhin `Doku\`), Nummern geben die Reihenfolge: `1-vorbereitung.md` (für beide Wege, einmal pro Anlage),
  `2-installation-von-hand.md`, `2-installation-intune.md`
  (neu mit Gerätegruppe in Entra, z. B. „SIEntryDesk-Geräte“), `3-betrieb.md` (dazu „Was wo liegt“ und „Wo die
  Zugänge gespeichert sind“); englisch `1-preparation.md`, `2-install-by-hand.md`, `2-install-intune.md`,
  `3-operation.md`. Je eine Kurzanleitung für beide Wege (im README verlinkt). Überblick: Konfiguration und Zugänge
  sind getrennt, die Tokens stehen nie in der sientrydesk.json, `-SetTokens` nur bei der Erstinstallation. „SI
  EntryDesk Zugänge“ als alter Name gestrichen. Hinweis in Schritt 7 des Assistenten nennt die neuen Dateien.
- **Prüfen bei abgelehntem Access-Token** (Screenshot einer neuen Anlage 14.12.: Protect-Schlüssel gültig, Access lehnt
  den Token ab, vermutlich ein Schlüssel aus *Integrations*): Die Meldung nennt jetzt den Ort (Access-App, nicht
  UniFi OS → Integrations), die beiden Rechte je auf einer Zeile und `set-tokens.ps1`. Hinweis dazu in
  `1-vorbereitung.md` / `1-preparation.md`. „Ergebnis kopieren“ rückt mehrzeilige Meldungen ein.
- **Prüfen ganz in der Admin-Sprache:** „Klingel-Ereignisse“ und „Ablaufdaten“ zeigten bei `pl` den polnischen Text
  der App. Der Dienst führt den Grund jetzt in beiden Sprachen (`ServiceState.AdminProblem`, auch fürs Protokoll),
  die Ablaufwarnung in Prüfen und Assistent hat eigene Admin-Texte (`EntryDeskOptions.ExpiryDue`). Dazu übersetzt:
  „Access token“, „Access (port 12445)“, „Protect (port 443)“.
- Korrekturen aus dem Gegenlesen (Polnisch, Englisch) kommen noch dazu.

## 0.10.0 (12.11. gebaut, auf einer Test-VM deutsch und englisch getestet, GitHub-Release Latest, in Intune)
- **Sprachen** (Anfrage eines Interessenten mit polnischen Benutzern, entschieden 11.11.): `Language` in der
  sientrydesk.json (`de` Standard, `en`, `pl`). Benutzer: Tray-Menü, Klingelfenster, Meldungen in der gewählten
  Sprache. Admin: Prüfen, Protokoll Deutsch bei `de`, sonst Englisch; Einrichtungsassistent und `--help` nach der
  Sprache von Windows. Skripte (Programm und Zugänge) nur noch Englisch (Variante A), Admin-Doku zusätzlich englisch in
  `docs/admin/en` bzw. `Doku\en\`.
- Umsetzung: `Tr.User(de, en, pl)` / `Tr.Admin(de, en)` direkt an jeder Stelle statt Ressourcendateien, Polnisch mit
  drei Mehrzahlformen (`Tr.PlPlural`). Der Dienst meldet die Sprache im Status, die App merkt sie sich pro Benutzer
  (HKCU), bis zur ersten Verbindung gilt die Sprache von Windows. Bereiche der Prüfung als Kennungen (`pc`,
  `installation`) statt deutscher Texte. Ausnahmen und interne Meldungen auf Englisch.
- Einrichtungsassistent: neuer Abschnitt „6. Sprache der Benutzer“ (Deutsch / English / Polski), „Speichern“ wird 7.
  `install.ps1` und `prepare-intune.ps1` lehnen eine unbekannte Sprache ab, der Dienst nimmt dann Deutsch und meldet
  es in Prüfen und Protokoll.
- Firewall-Regeln heissen englisch („SI EntryDesk: no inbound access“, „SI EntryDesk: coordination between PCs“),
  `install.ps1` und `uninstall.ps1` räumen die deutschen Namen weg.
- Paket der Zugänge 1.1: Skripte und Vorlage englisch, `.intunewin` heisst `SIEntryDesk-Tokens-<Kennung>`. In Intune
  nichts neu hochladen, die bestehende App mit den Zugängen funktioniert weiter; das neue Paket erst bei der nächsten
  Erneuerung.
- `tools/texts.py`: alle Texte als Excel-Tabelle zum Gegenlesen (Blatt Benutzer de/en/pl, Blatt Admin de/en),
  `publish.sh` prüft mit `--check`. **Offen:** Polnisch von einer Person mit Polnisch als Muttersprache gegenlesen und
  auf einem Test-PC mit `"Language": "pl"` durchklicken (Testklingeln, Menü, Klingelfenster mit Livebild, Pause);
  Englisch prüft Marcel. Korrekturen → 0.10.1.
- **Marcel testet auf Deutsch**, ob alles gleich ist wie mit 0.9.1 (Menü, Klingelfenster, Prüfen, Einrichtungsassistent
  mit neuem Abschnitt 6), und kurz eine Installation mit `"Language": "en"`.

## 0.9.1 (04.11. gebaut und über Intune verteilt)
- **Rückmeldung 05.11.:** Die Anwender sind sehr zufrieden, „eine grosse Verbesserung in der Anwendung“.
- **Update scheiterte auf einigen PCs** (0.9.0 über Intune, `0x80070001`): `install.ps1` beendete die App mit
  `Stop-Process`, wartete aber nicht. Beim Löschen des App-Ordners war ein LibVLC-Plugin noch gesperrt
  („Zugriff verweigert“). Der Dienst war schon ersetzt und blieb gestoppt, die App blieb halb gelöscht auf 0.8.0.
  Jetzt: alle Prozesse aus dem Programmordner beenden und auf ihr Ende warten (meist unter 1 s, höchstens 60 s), ist
  danach noch eine Datei gesperrt, das Löschen bis 30 s lang wiederholen (entschieden 04.11.), bei einem Abbruch den
  Dienst wieder starten (Fehler bleibt Exit-Code 1 für Intune). `uninstall.ps1` wartet ebenso.

## 0.9.0 (umgesetzt 04.11., gebaut, Update scheiterte auf einigen PCs)
- **Anzeigen, wer ein Gespräch angenommen hat** (Rückmeldung: oft sprechen mehrere gleichzeitig mit dem Besucher;
  ersetzt Entscheid 3 in `gegensprechen.md`, Einzelheiten dort). Angenommen = erstes erteiltes „Sprechen“ eines
  Benutzers bei diesem Ruf. Der Dienst meldet Ruf, Benutzer und PC per signiertem UDP-Broadcast (Port 47801) ins
  lokale Netz. Schlüssel aus dem Access-Token abgeleitet (Variante A, entschieden 04.11.): kein neues Paket der
  Zugänge, Tokens bleibt 1.0, in Intune nur das Programm neu hochladen. Die anderen PCs zeigen im Klingelfenster
  „● mmuster spricht (PC EMPFANG-01)“ (orange), der Klingelton hört auf, „Sprechen“ und „Öffnen“ bleiben. Bei „nach
  10 s“ erscheint nichts. Angezeigt wird, wer zuerst gedrückt hat. Mobile-App wie bisher über 400.
- `install.ps1` legt die Firewall-Regel „SI EntryDesk: Abstimmung zwischen PCs“ an (UDP 47801 eingehend, nur Dienst,
  nur lokales Subnetz), `uninstall.ps1` entfernt sie. Prüfen: neue Zeile „Abstimmung mit anderen PCs“.
- Voraussetzung: alle PCs im selben Netzsegment (installation.md). Enthält die Korrekturen aus 0.8.1.
- **Marcel testet mit zwei PCs im selben Segment:** An PC A sprechen → PC B zeigt „… spricht (PC A)“, Klingelton aus;
  PC B mit „nach 10 s“ → nichts erscheint; Prüfen auf beiden: Abstimmung grün; Protokoll des Dienstes: „Gespräch
  angenommen …“ auf beiden PCs.

## 0.8.1 (umgesetzt 27.10., kein eigener Build, kommt mit 0.9.0, entschieden 03.11.)
Befunde aus dem Code-Review von bee it (23.10.2026, geprüft wurde 0.6.1):
- Video-Proxy: Ein einzelner Fehler beim Annehmen einer Verbindung beendet die Annahme nicht mehr für die ganze
  Laufzeit des Dienstes (protokolliert, kurz gewartet, weiter). Test mit Clients, die sofort zurücksetzen.
- CancellationTokenSource freigegeben: pro Livebild-Adresse (`Session.End`) und für die Entprellung der
  Access-Verbindung.
- Pipe: Liest eine App nicht mehr und laufen 100 Meldungen auf, trennt der Dienst sie (Warnung im Protokoll), statt
  stillschweigend z. B. „Ruf beendet“ zu verwerfen. Die App verbindet sich neu und bekommt den aktuellen Stand.
- secrets.dat: Erbt der Datenordner noch die Rechte von ProgramData (Zugänge vor install.ps1 gesetzt), bekommt er
  dieselben geschützten Rechte wie von install.ps1.
- Prüfen: Dienst direkt per Name statt alle Dienste aufzulisten. `global.json` verlangt .NET SDK 10.
- Nicht übernommen: gepoolte Puffer im Videostrom und binäre Tonnachrichten (Aufwand und Risiko grösser als der
  Nutzen, wie im Bericht selbst eingeschätzt).
- Paket der Zugänge heisst neu `SIEntryDesk-Tokens-<Version>.zip` (Ordner `deploy/tokens`, Version in
  `build/tokens-version.txt`). Inhalt und Version 1.0 unverändert, in Intune nichts neu hochladen. Die `.intunewin`
  heisst weiter `SIEntryDesk-Zugaenge-<Kennung>`, bis sich `deploy/tokens` wieder ändert.

## 0.8.0 (27.10. gebaut, an der Tür zu testen)
- **Gegensprechen mit Headset wie am Telefon** (Rückmeldung 27.10.: die meisten nutzen Headsets, die Antwort des
  Besuchers ging verloren, weil der Ton der Tür beim Sprechen und im Nachlauf stumm war): Ist das Kommunikationsgerät
  von Windows für die Ausgabe ein Headset, Kopfhörer oder Hörer (EndpointFormFactor 5/3/6), bleibt der Ton der Tür beim
  Sprechen an und läuft über dieses Gerät (`SetOutputDevice`), der Klingelton bleibt auf dem Standardgerät. Einstellung
  pro Benutzer im Rechtsklick-Menü „Sprechen mit: Headset (erkannt)“ → automatisch erkennen / Headset – Tür beim
  Sprechen hören / Lautsprecher – Tür beim Sprechen stumm (nur wenn Gegensprechen eingerichtet ist, dafür
  `TalkEnabled` im Status). Prüfen zeigt „Sprechen mit“. Sprechtaste wie bisher halten.
- **Mit Lautsprechern wie bisher**, aber Nachlauf 0,3 s statt 0,6 s, und der Ton der Tür geht wieder an, sobald das
  Mikrofon aus ist, nicht erst nach dem letzten gesendeten Paket. Nachlauf 0 s und Echounterdrückung für Lautsprecher
  verworfen (27.10.): 0 s bringt die Antwort kaum früher, schneidet aber das letzte Wort ab.
- **Marcel testet an der Tür mit Headset:** Antwort hörbar, auch wenn beide gleichzeitig reden? Hört man die eigene
  Stimme verzögert aus der Tür zurück (Echounterdrückung der Türstation)? Ton der Tür im Headset, Klingelton auf dem
  Lautsprecher? Menü und Prüfen: „Headset (erkannt)“? Mit Lautsprechern: Antwort nach dem Loslassen schneller hörbar?
- **Rückmeldung 03.11.:** Antwort hörbar, Ton im Headset und Klingelton auf dem Lautsprecher, „Headset (erkannt)“
  und Lautsprecher-Betrieb passen. **Echo:** Mit Headset hört man die eigene Stimme etwa 1 s verzögert aus der Tür
  zurück (Lautsprecher der Türstation → Mikrofon der Türstation → Livebild). In der UniFi-App auch nicht gut gelöst.
  Release v0.8.0 mit dem Echo als bekannter Einschränkung. Möglich: Ton der Tür beim Sprechen leiser statt stumm,
  Lautstärke der Türstation in Protect senken.

## 0.7.1 (22.10. an der Tür getestet und freigegeben, Release v0.7.1)
- Klingeln pro Tür direkt im Rechtsklick-Menü (Rückmeldung zum Test von 0.7.0): kein Untermenü „Klingeln“ mehr, jede
  Tür mit ihrer Einstellung („Tür: nach 10 s“) und dem Pfeil zur Auswahl. Dort nur die Einstellung. Linksklick: Türen ebenso „Tür: Einstellung“, Klick öffnet das Livebild; neuer Punkt
  „Einstellungen …“ nach „Klingel pausieren“ öffnet das Rechtsklick-Menü. Statuszeile wieder nur „Bereit“, Abweichungen im Text am Symbol.

## 0.7.0 (21.10. gebaut und verteilt, Test läuft)
- **Klingeln pro Tür** (Rechtsklick → Klingeln): pro Benutzer und Tür sofort / nach 10 s / aus, gespeichert unter
  HKCU\Software\SIEntryDesk\RingDoors. Nach 10 s: Symbol blinkt gelb, „Jetzt anzeigen“ im Menü, anderswo angenommen
  → nichts. Aus: nichts, nicht als verpasst. Abweichungen im Text am Symbol. Testklingeln blinkt, wenn eine Tür auf
  „nach 10 s“ steht. Der Dienst meldet dafür die Tür-ID im Klingeln und die Türliste auch ohne Livebild.
- **Sprechen flüssiger:** Mikrofon öffnet beim Drücken, bis zur Freigabe bis 2 s Vorlauf; Nachlauf 0,6 s nach dem
  Loslassen; Ende erst nach dem letzten Paket an den Dienst; Senden im 20-ms-Takt (auch der Vorlauf). Im Nachlauf
  wieder drücken spricht in derselben Sitzung weiter. Ton der Tür erst nach dem Nachlauf wieder an.
- **Prüfen:** Datum der sientrydesk.json (und .local.json), mit der der Dienst läuft, orange wenn die Datei seither
  geändert wurde. Ports gleichzeitig, ohne Konsole eine Zeile „Konsole: nicht erreichbar“ nach höchstens etwa 8 s.
  Sekundenzähler bei „Anlage: wird geprüft …“.
- **Marcel testet:** Klingeln pro Tür (sofort, nach 10 s mit Blinken und „Jetzt anzeigen“, anderswo angenommen
  während der 10 s, aus); Sprechen an der Tür: sofort losreden, kurz nach dem letzten Wort loslassen, im Nachlauf
  wieder drücken; Prüfen mit geänderter sientrydesk.json ohne Neustart des Dienstes und ohne Netz.

## 0.6.1 (05.10. getestet und freigegeben, wird verteilt)
- Sprechen schaltet „Ton an“ ein (Wunsch aus dem Test vom 05.10.).
- `prepare-intune.cmd` zum Doppelklicken in beiden Paketen, Auswahldialog für sientrydesk.json und IntuneWinAppUtil,
  Frage nach der Kennung der Zugänge. Zusammenfassung nennt Abhängigkeiten und Ablösung.
- „Prüfen …“ öffnet das Fenster sofort in der laufenden App, Punkte erscheinen einzeln, PC und Anlage gleichzeitig
  (Rückmeldung 05.10.: zu lange, bis man etwas sieht).
- Prüfen: jede Tür einzeln; Kamera aus DoorCameras, die es in Protect nicht gibt, wird klar benannt statt „Protect
  antwortet nicht“ (Test 05.10.). Der Dienst meldet unbekannte Kameras aus DoorCameras auch im Betrieb (Symbol orange).
- Prüfen: Zustand des Dienstes auf Deutsch.
- Später anschauen: Reihenfolge der Installation (Programm vor Zugänge) bei einer Neuinstallation per Intune,
  Verlauf auf dem Test-Notebook vom 05.10.

## 0.6.0 (05.10. getestet: Gegensprechen mit Headset verständlich, --check mit gestopptem Dienst und falscher Kamera-ID; offen: Livebild mit den gekürzten Plugins, Mikrofon gesperrt, falscher Pin)
- **Gegensprechen** nach den Entscheiden vom 02.10., siehe [gegensprechen.md](gegensprechen.md). Opus/RTP an beiden
  Türstationen vom Mac aus bestätigt (05.10.).
- **`SIEntryDesk.exe --check`** und „Prüfen …“ im Menü: App prüft den PC, Dienst die Anlage mit seinen Zugängen.
- **LibVLC nur mit den nötigen Plugins** (47 statt 321, alle LGPL), Protokoll des Videoplayers `vlc.log`.
- Hilfe mit kürzeren Zeilen, `THIRD-PARTY-NOTICES.md` im Paket, Release-Entwurf auf GitHub per Versionsmarke.
- **Marcel testet** auf einem physischen PC mit Headset: Gegensprechen an beiden Türen (Lautsprecher und Headset,
  gleichzeitig Mobile-App), Livebild an beiden Türen mit Ton beim Klingeln und ohne, **`--check`** im Normalfall und mit
  absichtlichen Fehlern (Dienst gestoppt, falscher Pin in sientrydesk.local.json, Mikrofon in Windows gesperrt).

## Veröffentlicht (08.10.2026)
- Repository öffentlich, Release 0.6.1 veröffentlicht. Eingeschaltet: Private vulnerability reporting,
  Secret scanning mit Push-Schutz, Dependabot-Warnungen, Workflows aus Forks nur nach Freigabe, Regeln gegen
  Force-Push und Löschen für `main` und die Tags `v*`.

## 0.5.3 (2026-10-02 getestet: Update über Intune, alte Zugänge, detect.ps1, Hilfe, Öffnen mit dem einen Token)
- Ablage neu: `deploy/programm`, `deploy/zugaenge`, `docs/admin` (als `Doku\` im Paket), `docs/entwicklung`.
- Eigener Token nur zum Öffnen entfernt (Altlast aus dem Machbarkeitstest, brachte keine Sicherheit). `set-secrets`
  behält das Format mit leerer Zeile 2, damit ältere Pakete der Zugänge passen; ein Wert dort wird abgelehnt.
  `tokens.txt` kennt nur noch `access=` und `protect=`, `set-tokens.ps1` fragt zwei Werte ab.
- Abfragetexte in `set-tokens.ps1` und Hinweistext im Einrichtungsassistenten nachgeführt.

## 0.5.2 (gebaut, unter Windows noch zu testen)
- `prepare-intune.ps1` in beiden Paketen: prüft den Ordner, erzeugt `detect.ps1` bzw. prüft `tokens.txt`, ruft
  IntuneWinAppUtil auf und zeigt die Einstellungen für Intune. Das Paket der Zugänge löscht `tokens.txt` danach selbst.
- `detect.ps1` entsteht im Paketordner und wird mit `uninstall.ps1` und `set-tokens.ps1` nach
  `C:\Program Files\SIEntryDesk` installiert.
- `uninstall.ps1` entfernt auch Installationsprotokoll und Benutzereinstellungen.
- Neu anfangen in Intune: Apps gelöscht und neu angelegt (neue IDs, keine 24-h-Sperre aus den Fehlversuchen mit 0.5.0).

## 0.5.1
- Intune startet Installationsbefehle als 32-Bit-Prozess. 0.5.0 installierte deshalb nach `C:\Program Files (x86)`
  und in `WOW6432Node`, die Erkennung fand nichts (0x87D1041C). Die Skripte wechseln jetzt selbst in die
  64-Bit-PowerShell, `install.ps1` setzt den Dienstpfad immer neu und räumt Reste der 32-Bit-Installation weg.
- Erkennungsskript pro Paket: Dienst, Version, SHA-256 der sientrydesk.json.
- Installationsprotokoll unter Intune: `C:\Windows\Temp\SIEntryDesk-install.log`.
- Assistent: Ergebnis der Fingerabdrücke nach dem Laden gleich oben.

## 0.5.0
- Zwei getrennte Pakete: Programm (`SIEntryDesk-<Version>-win-x64.zip`) und Zugänge (`SIEntryDesk-Zugaenge-<Version>.zip`).
- `tokens.txt` mit benannten Zeilen (`access=`, `protect=`), Prüfung mit Zeilennummer, ohne den Inhalt zu nennen.
- Einrichtungsassistent lädt eine bestehende sientrydesk.json (installierte, andere Datei oder `--setup <Datei>`)
  und zeigt Abweichungen: Pins, Ablaufdaten, Türen, Kameras.
- `--help` für App und Dienst. Der Dienst startet bei unbekannten Argumenten nicht mehr.

## Nächste Schritte
- **0.4 Einrichtungsassistent:** umgesetzt (`SIEntryDesk.exe --setup`). Unter Windows noch zu testen.
- **Intune-Paketierung:** 0.5.0 bereit, erster Durchlauf mit einem Gerät steht aus.
- **Gegensprechen (Stufe 2):** Die Anlage kann es wieder (Access-Web-App und Mobile, 2026-09-30). Grundlagen,
  Grenzen und offene Entscheide in [gegensprechen.md](gegensprechen.md).
- **Ton der Tür an einem echten PC prüfen:** erledigt am 2026-09-30, Ton hörbar. Gegensprechen geht an der Anlage
  derzeit auch in der Mobile-App nicht, das Problem liegt bei UniFi Access.

## Ideen, abhängig von Prüfungen
- Access schwieg in einer Aufzeichnung vom Mac zweimal 15 s, während Protect verbunden blieb. Bestätigt das
  Dienstprotokoll auf Windows solche Lücken, dann Protect-Klingeln als Ersatz nutzen, solange Access getrennt ist
  (Fenster ja, „anderswo angenommen“ und Öffnen nur mit Access).
- Nach der Installation von 0.2.4 kam das erste Livebild erst nach einiger Zeit, nach einem Neustart des Dienstes
  sofort. Ursache unklar, beobachten.
