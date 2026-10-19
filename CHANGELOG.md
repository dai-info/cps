# Changelog

Alle für Anwender relevanten Änderungen an CPS.

## v19.10.26 — Stand 2026-10-19

### Neu

- **`mailget -status`:** fragt nur den Ordnerstatus ab (`UIDVALIDITY`,
  Anzahl ungelesener Mails) und legt keinen Ordner an; Ergebnis in
  `(%mail_uidvalidity%)` und `(%mail_unseen%)`.
- **`mailget -peek`:** vorher ungelesene Mails werden nach dem Abruf wieder
  auf ungelesen gesetzt (`(%mail_seen_restored%)`, `(%mail_seen_failed%)`).
- **`mailget -n`** zählt nur neu gespeicherte Mails; nicht geholte neue Mails
  stehen in `(%mail_remaining%)`. Der Zielordner `-o` wird beliebig tief
  angelegt.
- **Info-Datei bei `-parse`** enthält zusätzlich `cc`, `message_id`,
  `in_reply_to`, `references` sowie Größe und Typ je Anhang (`attNsize`,
  `attNtype`) — Grundlage für Antwortketten.
- `cps.exe` ohne Skript nennt Version und Download-Adresse
  <https://github.com/dai-info/cps>.

### Sicherheit

- **Zugangsdaten erscheinen nicht mehr im Klartext** in Logdateien (`-l`)
  und Post-Mortem-Dumps: maskiert werden `e64`-Werte in Befehlszeilen,
  `if`-Vergleichen und HTTP-/SMTP-/IMAP-URLs sowie alle Variablen, deren
  Name `pass`, `pwd`, `pw`, `secret`, `token`, `cred` oder `key` enthält.

### Verbessert

- **Skriptsuche:** ein relativer Skriptpfad wird zuerst vom Aufrufordner aus
  gesucht, dann vom Programmordner. `cps.exe unterordner\lauf.cps`
  funktioniert damit; liegt ein gleichnamiges Skript in beiden Ordnern,
  gewinnt der Aufrufordner.
- **libcurl 8.23.0** (Schannel-Build).
- `cpsupdate.cps` prüft unter der neuen Adresse `dai-info/cps`; die alte
  Adresse wird von GitHub weitergeleitet, bestehende Installationen
  aktualisieren sich also weiterhin selbst.

## v07.07.26 — Stand 2026-08-23

### Neu
- **Selbst-Update:** neues Skript `cpsupdate.cps` prüft die neueste Version auf GitHub und aktualisiert CPS automatisch — geeignet als Menüpunkt „CPS aktualisieren" in der Anwendung.
- **MD5-Unterstützung:** neue Prozessoren `md5` und `md5file` in Skripten sowie die Kommandozeilenoptionen `-md5 <text>` und `-md5file <datei>` zum direkten Berechnen von MD5-Hashes.

### Verbessert
- **Mail-Verarbeitung (Mail-AI-Gateway):** Antworten per Mail führen den Gesprächsfaden fort (Thread-Gedächtnis); robustere Fehlerbehandlung, Duplikatprüfung beim Mailabruf und Korrektur einer UID-Kollision; neue Start-/Stop-Skripte für den Dienstbetrieb.
- **Auslieferung:** `libcurl.dll` wird beim Build automatisch neben die EXE gelegt — das ZIP-Paket ist damit immer vollständig.

## v07.07.26 — Erstveröffentlichung (2026-07-07)

- Skript-Interpreter für `.cps`-Dateien: Variablen, Bedingungen (`if`/`ifnot`), Sprungmarken, Subroutinen
- HTTP/REST-Requests mit JSON-, XML- und SOAP-Extraktion
- IMAP-Mailabruf (`mailget`, inkl. MIME-Zerlegung) und SMTP-Mailversand (`!> MAIL`, inkl. Anhänge)
- Dateioperationen, Text-Extraktion und -Ersetzung
- Farbige Konsolenausgabe, Logging, Post-Mortem-Dump
- Verschlüsselte Ablage von Zugangsdaten (`-e64`), SHA-256/AES-Prozessoren
