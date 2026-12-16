# Savepoint – Downloads

Backup und Wiederherstellung für deinen Windows-PC – damit nach dem Neuaufsetzen alles schnell wieder so ist wie vorher.

## [⬇ Savepoint herunterladen](https://github.com/xKyuubie/savepoint-releases/releases/latest/download/Savepoint-Setup.msi)

Immer die neueste Version (`Savepoint-Setup.msi`). Was neu ist, steht in [CHANGELOG.md](CHANGELOG.md); ältere Versionen
unter [Releases](https://github.com/xKyuubie/savepoint-releases/releases).

## Installieren

1. `Savepoint-Setup.msi` herunterladen und doppelklicken.
2. Windows zeigt beim ersten Mal eventuell **„Der Computer wurde durch Windows geschützt“**. Das kommt, weil Savepoint
   kein kostenpflichtiges Zertifikat hat. Auf **„Weitere Informationen“** und dann **„Trotzdem ausführen“** klicken.
3. Im Installationsfenster auf **„Installieren“** klicken und die Windows-Abfrage bestätigen. Savepoint kommt nach
   `C:\Program Files\Savepoint` und ins Startmenü.
4. Savepoint fragt beim ersten Start, wo die Backups liegen sollen. Am besten ein Cloud-Ordner (z.B. OneDrive) oder
   eine externe Festplatte – **nicht** das Laufwerk C:, das wird beim Neuaufsetzen gelöscht.
5. Für das automatische Backup: Seite **„Zeitplan“** → einrichten.

Updates kommen von selbst: Savepoint fragt beim Start, ob es eine neue Version installieren soll.

Deinstallieren: Windows-Einstellungen → Apps → Savepoint → Deinstallieren. Deine Backups bleiben erhalten.

## PC neu aufsetzen

Savepoint legt bei jedem Backup die Anleitung **„Anleitung PC neu aufsetzen.html“** neben die Backups. Liegen sie in
der Cloud, kannst du sie auch auf dem Handy in der App deiner Cloud lesen. Kurz:

1. Vorher: auf der Übersicht die Checkliste **„Vor dem Neuaufsetzen“** durchgehen, zuletzt ein manuelles Backup.
2. Windows neu installieren und mit dem gleichen Konto anmelden. Cloud: bei OneDrive & Co. anmelden.
   Festplatte: anschliessen.
3. Savepoint hier herunterladen und installieren, dann **„Wiederherstellen“** öffnen.

## Datenschutz

- Savepoint fragt beim Start bei GitHub nach einer neuen Version (in den Einstellungen abschaltbar) und sendet sonst
  nichts ins Internet. Deine Backups bleiben am Speicherort, den du wählst.
- Ein Fehlerbericht wird nie von selbst gesendet. Du siehst ihn vorher; Benutzernamen, Ordner- und Dateinamen sind
  daraus entfernt.
- Passwörter, Logins und Cookies werden **nie** gesichert.
- Mit eingerichteter Verschlüsselung kann ohne dein Passwort niemand die Backups lesen. Das Passwort gut aufbewahren!

## Voraussetzungen

Windows 10 (ab Version 2004) oder Windows 11, 64 Bit. Sonst nichts.

## Problem gefunden?

Am einfachsten in Savepoint unter **Einstellungen → Updates → „Problem melden …“**: Savepoint erstellt einen
Fehlerbericht ohne Persönliches und öffnet hier eine neue Meldung, in die du ihn einfügst.

Passt ein Update nicht, geht es unter **Einstellungen → Updates** zurück zur vorherigen Version.
