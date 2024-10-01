## Wie kann ich Dateien per Kommandozeilenbefehl aus meinem Windowsdateisystem in mein UNIX/Linx dateisystem (WSL) kopieren?

Wenn Sie  in WSL arbeiten, können Sie das Windows-Dateisystem direkt unter `/mnt/` erreichen, wo ihre  Windows-Laufwerke gemountet (eingebunden) sind. Zum Beispiel wird dein `C:\ Laufwerk` in WSL unter `/mnt/c/` angezeigt.
Beispiel: Kopieren einer Datei von C:\ nach WSL

Angenommen, Sie möchten eine Datei namens `test.txt` von `C:\Users\Benutzername\Documents\` in Ihr WSL-Heimverzeichnis kopieren:
`cp /mnt/c/Users/Benutzername/Documents/test.txt ~/test.txt`

* `cp`ist der Kopierbefehl
* `/mnt/c/`: Dies ist das gemountete C-Laufwerk Ihres Windows-Dateisystems in WSL, also Ausgangspunkt des Kopiervorgangs.
* `~/test.txt`: Das Zielverzeichnis im WSL-Dateisystem. Das `~` steht für Ihr WSL-Heimverzeichnis, wo die Kopie der Datei abgelegt werden soll.

## Was hat es mit den Dateien mit der Erweiterung "Zone.Identifier" auf sich?

Eine _Zone.Identifier-Datei_ enthält Metadaten, die Windows verwendet, um zu erkennen, ob eine Datei aus einer potenziell unsicheren Quelle stammt.
Wenn du zum Beispiel eine Datei aus dem Internet herunterlädst, markiert Windows die Datei mit einer _Zone.Identifier-Datei_, die angibt, dass diese Datei aus dem Internet stammt. Dies hilft dem Betriebssystem, Sicherheitswarnungen anzuzeigen, wenn du versuchst, die Datei zu öffnen (wie die Warnung „Diese Datei wurde aus dem Internet heruntergeladen. Möchten Sie sie wirklich öffnen?“).
Die wichtigsten Zonenwerte sind:

*     ZoneId=0: Lokaler Computer (sicher)
*     ZoneId=1: Lokales Intranet
*     ZoneId=2: Vertrauenswürdige Seiten
*     ZoneId=3: Internet (unsicher)
*     ZoneId=4: Eingeschränkte Seiten (höchste Sicherheitsstufe)

Beispiel:

![grafik](https://github.com/user-attachments/assets/ce33b46a-3db8-42f7-8ceb-3cbeb50acb71)

Die Zone.Identifier-Dateien sind harmlos und dienen dazu, den Ursprung einer Datei zu markieren. Wenn sie Sie stören oder Sie sie nicht brauchst, können Sie sie gefahrlos entfernen, da sie keinen Einfluss auf die eigentlichen Daten in den Dateien haben. Sie sind nur ein Mechanismus, um potenziell unsichere Dateien zu identifizieren und entsprechende Sicherheitswarnungen anzuzeigen.