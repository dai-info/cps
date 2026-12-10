# Changelog

Alle für Anwender relevanten Änderungen an CPS.

## v11.12.26 — Stand 2026-12-11

### Verbessert

- **Mailversand, Umlaute:** Betreff, Name vor einer Adresse und Name eines
  Anhangs gehen jetzt kodiert hinaus (RFC 2047), sodass Mailprogramme
  Umlaute richtig anzeigen. Hat der Text Umlaute und ist kein Anhang dabei,
  gibt CPS den Zeichensatz UTF-8 an. Bisher fehlte beides. Ein Skript in
  ANSI statt UTF-8 wird erkannt und umgesetzt.
- **Mail nur mit Anhang:** Eine Mail aus Kopfzeilen und `Attach:` ohne Text
  behält ihre Kopfzeilen. Bisher landeten `From`, `To` und `Subject` im
  Text der Mail.
- **Fehlender Anhang ist ein Fehler:** Ist eine Datei aus `Attach:` oder
  `-A` nicht da oder nicht lesbar, wird die Mail nicht gesendet;
  `(%curlrc%)` ist 26, und `(%http_error%)` nennt die Datei. Bisher ging
  die Mail ohne den Anhang hinaus und meldete Erfolg. Eine `Attach:`-Zeile
  ohne Dateinamen wird weiter übergangen; ein Skript, dessen Anhang fehlen
  darf, lässt die Zeile in diesem Fall leer.
- **Mehrere Empfänger:** Ein Komma im Namen trennt in `To:` nicht mehr,
  wenn der Name in Anführungszeichen steht
  (`To: "Müller, Jörg" <j.mueller@example.com>, zweite@example.com`).
- Mails ohne Umlaute gehen unverändert hinaus. `libcurl.dll` ist gleich
  geblieben (curl 8.24.0).

## v10.12.26 — Stand 2026-12-10

### Verbessert

- **`libcurl.dll` mit curl 8.24.0** (bisher 8.23.0; weiterhin mit libssh2
  1.11.1 für SFTP und ohne OpenSSL). curl hat darin Fehler bei SFTP, FTP und
  Mail behoben und Sicherheitslücken geschlossen. `cpsupdate.cps` tauscht die
  DLL mit.
- An den Befehlen und am Verhalten von CPS ändert sich nichts; `cps.exe` und
  `cpss.exe` sind bis auf die Versionsnummer gleich geblieben.
- curl kann ab dieser Fassung kein NTLM mehr. CPS hat NTLM nie angeboten,
  Skripte sind davon nicht betroffen.

## v06.12.26 — Stand 2026-12-06

### Neu

- **`ftpget` / `ftpput` / `ftpdir`:** Dateien per FTP/FTPS holen, senden und
  Verzeichnisse lesen, direkt über die eingebaute libcurl. `curl.exe` wird
  dafür nicht mehr gebraucht, und das Passwort steht in keiner Befehlszeile
  eines anderen Programms. `ftpget` schreibt zuerst nach `<ziel>.part` und
  benennt erst nach vollständiger Übertragung um; `ftpput -part` macht
  dasselbe am Server. Weitere Optionen: `-mkdir`, `-names`, `-r %var`, `-p`
  (Fortschritt), `-q` (keine Fehlerzeile), `-e :label`.
- **SFTP:** dieselben drei Befehle nehmen auch `sftp://`, ohne `pscp.exe`
  oder `sftp.exe`. Anmeldung mit Schlüsseldatei (`-key`: PuTTY `.ppk`,
  OpenSSH oder PEM; RSA und ECDSA) oder mit Passwort.
- **`-nw` / `-nowindow`:** `cpss.exe -nw skript.cps` läuft ohne
  Konsolenfenster, gedacht für die Aufgabenplanung. Auch die vom Skript
  gestarteten Programme bekommen kein Fenster. `-nw` schließt `-b` ein.
- **`(%vernum%)`:** die Version als vergleichbare Zahl `JJJJMMTT`
  (`20261206`). Ältere CPS-Versionen übergehen unbekannte Befehle ohne
  Meldung; ein Skript, das die neuen Befehle braucht, prüft damit am Anfang
  die Version.
- **`(%cpsexe%)`:** voller Pfad der laufenden EXE. Damit startet ein Skript
  dieselbe CPS-Version für ein weiteres Skript.
- Lokale Dateinamen mit Umlauten bei den FTP-Befehlen, wenn das Skript in
  UTF-8 gespeichert ist.

### Sicherheit

- **FTP nur verschlüsselt:** TLS ist Pflicht, und das Zertifikat des Servers
  wird geprüft. Unverschlüsselt geht es nur mit `-plain`, ohne
  Zertifikatsprüfung nur mit `-k`.
- **SFTP nur mit Fingerabdruck:** ohne den Fingerabdruck des Serverschlüssels
  (`-fp SHA256:...`) verbindet CPS nicht. Passt er nicht, nennt die Meldung
  den Fingerabdruck, den der Server zeigt.
- **`-v` zeigt keine Zugangsdaten mehr:** bei `mailget -v` und `!> MAIL -v`
  standen Benutzer und Passwort bisher im Klartext oder als Base64 in der
  Ausgabe. Sie werden jetzt maskiert, ebenso bei den FTP-Befehlen.

### Verbessert

- **Kein Warten nach der Übertragung:** in Netzen, deren DNS-Server Anfragen
  nach IPv6-Adressen nicht beantwortet, konnte jeder Befehl mit Netzzugriff
  rund 10 Sekunden länger dauern. Das Warten entfällt.
- `setlog` protokolliert auch `mailget` und die FTP-Befehle.
- **`libcurl.dll` mit SFTP** (libcurl 8.23.0 mit libssh2 1.11.1, weiterhin
  ohne OpenSSL). SFTP braucht diese DLL; `cpsupdate.cps` tauscht sie mit.
- Handbuch: neues Kapitel „FTP/FTPS/SFTP-Übertragung“.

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
