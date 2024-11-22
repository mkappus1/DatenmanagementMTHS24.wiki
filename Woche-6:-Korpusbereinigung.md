# Einführung

Unabhängig davon, ob Sie ein paralleles Korpus aus dem Internet bezogen oder selbst erstellt haben, ist es sehr ratsam, das Koprus zu bereinigne. Parallelkorpora können eine Reihe von Problemen aufweisen:
* Das Vorhandensein von Zeichen, die durch ihre html/xml-Entität dargestellt werden. Wir können zum Beispiel einige „ oder á zusammen mit einigen Instanzen des entsprechenden Zeichens im Korpus finden.
* Leere Segmente in einigen der Sprachen.
* Segmente in anderen als den gewünschten Sprachen.
* Segmente mit einem hohen Anteil an numerischen Ausdrücken.
* Segmente mit XML/HTML-Tags. Systeme werden normalerweise mit Korpora trainiert, aus denen diese Tags entfernt wurden.
* Fehler in der Zeichenkodierung.
* Segmente mit nicht druckbaren Zeichen.
* und eine lange usw.
* Ausserdem ist es möglich, dass selbst wenn das Ausgangssegment in der Ausgangssprache und das Zielsegment in der Zielsprache ist, es sich nicht wirklich um Übersetzungsäquivalente handelt.
In dieser Woche lernen Sie, wie man verschiedene Bereinigungsoperationen an Parallelkorpora automatisiert durchführen kann.
Als Beispiel-Koprus für diese Übungen können Sie folgende Korpora verwenden, die durch die in Woche 4 beschriebenen Schritte mit Daten von der Webseite des BAG erstellt wurden. 
[BAG Korpus (EN-DE)](https://github.com/mkappus1/DatenmanagementMTHS24/raw/refs/heads/main/Woche6/bag-uniq-en-de.txt) (ca. 16 000 Segmente)
[BAG Korpus (EN-IT)](https://github.com/mkappus1/DatenmanagementMTHS24/raw/refs/heads/main/Woche6/bag-uniq-en-it.txt) (ca. 11 000 Segment)

## 2. Empfohlene Lektüre
Diese Woche empfehle ich Ihnen die Lektüre von zwei Artikeln über Tools, die ähnliche Operationen durchführen wie die, die wir diese Woche verwenden werden:

## 3. Korpusbereinigung
Im Toolkit des MTUOC-Projekts haben wir [MTUOC-clean-parallel-corpus](https://github.com/mtuoc/MTUOC-clean-parallel-corpus). Dieses Skript hat die Option -h, die die Hilfe anzeigt:
```
python3 MTUOC-clean-parallel-corpus.py -h
Verwendung: MTUOC-clean-parallel-parallel-corpus.py [-h] -i INPUTFILE -o OUTPUTFILE [-a] [--remove_control_characters]
                                      [--remove_non_printable] [--norm_apos] [--norm_unicode] [--remove_tags] [--remove_tags] [--unescape_html] [--unescape_html] [--unescape_html] [--unescape_html
                                      [--unescape_html] [--fixencoding] [--remove_empty] [--remove_short REMOVE_SHORT]
                                      [--remove_equal] [--remove_NUMPC REMOVE_NUMPC] [--remove_URLPC REMOVE_URLPC]
                                      [--remove_URL] [--escapeforMoses] [--stringFromFile STRINGFROMFILE]
                                      [--regexFromFile REGEXFROMFILE] [--vSL VSL] [--vTL VTL] [--vSetLanguages
                                      [--vSetLanguages VSETLANGUAGES] [--vTNOTL VTNOTL] [--noUPPER] [--verbose] [--vTNOTL VTNOTL] [--noUPPER] [--verbose] [--verbose] [--vSETLANGUAGES

MTUOC-Programm zum Bereinigen tabulatorgetrennter Parallelkorpora.

Optionen:
  -h, --help zeige diese Hilfemeldung und beende das Programm
  -i INPUTFILE, --in INPUTFILE
                        Die Eingabedatei.
  -o OUTPUTFILE, --out OUTPUTFILE
                        Die Ausgabedatei.
  -a, --all Führt Standardbereinigungsaktionen durch.
  --remove_control_characters
                        Entfernt Steuerzeichen.
  --remove_non_printable
                        Entfernt Steuerzeichen.
  --norm_apos Normalisiere Apostrophe.
  --norm_unicode Normalisiere Unicode-Zeichen zu NFKC.
  --remove_tags Entferne html/XML-Tags.
  --unescape_html Entfernt html-Entities.
  --unescape_html Hebt die Unterdrückung von html-Entities auf.
  --remove_empty Entfernt Segmente mit leeren SL- oder TL-Segmenten.
  --remove_short REMOVE_SHORT
                        Entfernt Segmente mit weniger als der angegebenen Anzahl von Zeichen.
  --remove_equal Entfernt Segmente mit gleichen SL- oder TL-Segmenten.
  --remove_NUMPC REMOVE_NUMPC
                        Entfernt Segmente mit einem Prozentsatz an Zahlen, der höher ist als der angegebene.
  --remove_URLPC REMOVE_URLPC
                        Entfernt Segmente mit einem Prozentanteil an URLs, der höher ist als der angegebene Wert.
  --remove_URL Entfernt Segmente mit URLs.
  --escapeforMoses Ersetzt [ ] und | durch Entitäten.
  --stringFromFile STRINGFROMFILE
                        Entfernt Segmente mit Strings aus der angegebenen Datei (ein String pro Zeile).
  --regexFromFile REGEXFROMFILE
                        Entfernt Segmente, die regulären Ausdrücken entsprechen, aus der angegebenen Datei (ein regulärer Ausdruck pro
                        Zeile).
  --vSL VSL Überprüft die Sprache der Quellsprachensegmente.
  --vTL VTL Überprüft die Sprache der Zielsprachensegmente.
  --vSetLanguages VSETLANGUAGES
                        Setzt die möglichen Sprachen (getrennt durch „,“, z.B.: en,es,fr,ru,ar,zh.)
  --vTNOTL VTNOTL Überprüft, ob die Zielsprache eine andere ist (um z.B. SL in TL zu vermeiden).
  --noUPPER Löscht das Segment, wenn es in Grossbuchstaben geschrieben ist (entweder Quell- oder Zielsegment).
  --verbose Wenn gesetzt, werden die Aktionen auf der Standardausgabe angezeigt.
```

Wenn Sie sich das Programm ansehen, hat es eine Menge verschiedener Optionen. Der Einfachheit halber hat es auch die Option ``-a --all``, die die häufigsten Bereinigungsoptionen durchführt, nämlich
* Steuerzeichen entfernen
* Entfernen von nicht druckbaren Zeichen
* Normalisierung von Apostrophen
* Normalisierung von Unicode-Zeichen
* Entfernen von Tags
* Unescape html-Zeichen
* Kodierungsfehler beheben
* Leere Segmente entfernen
* Entfernen von kurzen Segmenten (weniger als 5 Zeichen)
* Entfernen von Segmenten mit mehr als 60% numerischen Zeichen
* Entfernen von Segmenten mit gleichen Quell- und Zielsegmenten
* Entfernen von Segmenten mit mehr als 10% der Segmente in URLs

Jetzt schauen wir uns ein paar Anwendungsbeispiele mit den Dateien an, die wir in den letzten Wochen erstellt haben,
Zunächst führen wir eine grundlegende Bereinigung des EMEA eng-spa-Korpus durch, nachdem die Dateien entfernt wurden. Sie können diese Datei von http://lpg.uoc.edu/seminarioTAN/semana_6/corpusEMEA-uniq-eng-spa.txt herunterladen, oder indem Sie im Terminal folgenden Befehl eingeben:

`wget http://lpg.uoc.edu/seminarioTAN/semana_6/corpusEMEA-uniq-eng-spa.txt`

Um die Bereinigung mit den gängigsten Optionen durchzuführen, verwende die Option `-a`. Sie können den Befehl also folgendermassen anpassen:

`python3 MTUOC-clean-parallel-corpus.py -i corpusEMEA-uniq-eng-spa.txt -o corpusEMEA-uniq-clean-eng-spa.txt -a`
Jetzt können Sie die Segmente zählen, um zu sehen, ob tatsächlich einige der Segmente entfernt worden sind:
```
wc -l corpusEMEA-uniq-*                                      
1111327 corpusEMEA-uniq-clean-eng-spa.txt                                                                              
1144260 corpusEMEA-uniq-eng-spa.txt                                                                                 
2255587 insgesamt
``
Sie können die Datei, die aus der Bereinigung resultiert, unter folgendem Link herunterladen: http://lpg.uoc.edu/seminarioTAN/semana_6/corpusEMEA-uniq-clean-eng-spa.txt
Das Bereinigungsprogramm ermöglicht es Ihnen auch, die Sprachen der Segmente zu überprüfen und sie zu löschen, wenn die Segmente nicht in der richtigen Sprache sind. 
Jetzt können Sie die aus dem Alignment resultierende Datei mit SBERT aliSBERT-uniq-brut-eng-spa.txt bereinigen, die Sie unter folgendem Link abrufen kannst: [http://lpg.uoc.edu/seminarioTAN/semana_4/aliSBERT-uniq-brut-eng-spa.txt.](http://lpg.uoc.edu/seminarioTAN/semana_4/aliSBERT-uniq-brut-eng-spa.txt) Wir können schreiben
python3 MTUOC-clean-parallel-corpus.py -i aliSBERT-uniq-brut-eng-spa.txt -o aliSBERT-uniq-clean-eng-spa.txt -a --vSL en --vTL en --vSetLanguages en,en --verbose

Mit der Option `--vSL` geben wir die Ausgangssprache und mit --vTL die Zielsprache an. Mit --vSetLanguages können wir die Anzahl der zu erkennenden Sprachen begrenzen. Das kann sehr nützlich sein, wenn wir uns sehr sicher sind, dass keine anderen Sprachen im Spiel sein können. Mit der Option --verbose können wir uns die Aktionen des Bereinigungsprogramms auf dem Bildschirm ansehen. Wenn wir sie uns ansehen, sehen wir etwa so aus:
TARGET NOT MATCHING: ist in 'MEDWATCH ALERT'.
TARGET NOT MATCHING: befindet sich in 'Acute Supplementation of Yerba Mate Extract Did Not Change Muscle Strength in Physically Active Men Following the Strength Muscle Test:'
TARGET NOT MATCHING: ist auf 'Senokot Package Labeling, Purdue Products, L.'
Wie Sie sehen, wird das Segment im ersten Fall als englisch erkannt, obwohl es in Wirklichkeit spanisch ist. Tatsächlich sind ALERT und DE spanisch, aber MEDWATCH ist ein Produkt- oder Dienstleistungsname, der auf Englisch ist. Es kommt sehr häufig vor, dass die Spracherkennung bei kurzen Segmenten nicht richtig funktioniert. Im zweiten Fall wird der Satz korrekt auf Englisch erkannt, obwohl er auf Spanisch sein sollte. Es scheint, dass dieses Segment ein Verweis auf den Titel eines Artikels auf Englisch ist. Und im dritten Fall handelt es sich um den Namen eines Unternehmens, der zwar auf Englisch ist, aber auf Spanisch bleibt.
Mit anderen Worten: Die Spracherkennung ist bei kurzen Segmenten nicht zuverlässig, und wir können korrekte Segmente ausschliessen. Aber wenn das Korpus gross genug ist, ist es in der Regel besser, zu viele richtige Dinge fälschlicherweise zu entfernen, als falsche Dinge übrig zu haben.
Sie können die resultierende Bereinigungsdatei unter folgendem Link herunterladen: http://lpg.uoc.edu/seminarioTAN/semana_6/aliSBERT-uniq-clean-eng-spa.txt
Schliesslich bereinigen wir auf die gleiche Weise den Korpus, der durch das Alignieren des BAG-Downloads mit hunalign entstanden ist: medline-uniq-eng-spa.txt, die Sie unter folgendem Link abrufen können: http://lpg.uoc.edu/seminarioTAN/semana_6/medline-uniq-eng-spa.txt
python3 MTUOC-clean-parallel-corpus.py -i medline-uniq-eng-spa.txt -o medline-uniq-clean-eng-spa.txt -a --vSL en --vTL en --vSetLanguages en,es
Sie können das Ergebnis der Bereinigung von http://lpg.uoc.edu/seminarioTAN/semana_6/medline-uniq-clean-eng-spa.txt herunterladen [.](http://lpg.uoc.edu/seminarioTAN/semana_6/medline-uniq-clean-eng-spa.txt)

## 4. Korpus-Re-Scoring

Im vorherigen Abschnitt haben wir eine Reihe von Bereinigungsoperationen für parallele Korpora gesehen. Unter anderem gibt es die Möglichkeit, die Sprachen der Segmente zu überprüfen, um sicherzustellen, dass es sich um die richtigen Sprachen handelt. Aber bei keinem dieser Vorgänge wird überprüft, ob das ursprüngliche Segment und das übersetzte Segment wirklich übersetzungsgleich sind. Es ist möglich, dass die Sprachen des Ausgangs- und des Zielsegments zwar korrekt sind, die beiden Segmente aber keine Übersetzungsäquivalente darstellen.
In diesem Abschnitt erläutern wir einen Algorithmus, der die Ausgangs- und die Zielsprache wiederherstellt und ausserdem prüft, ob das ursprüngliche und das übersetzte Segment übersetzungsäquivalent sind. Für diese Prüfung werden die ursprünglichen und die übersetzten Segmente mit demselben mehrsprachigen Satzeinbettungsmodell dargestellt. Sobald die beiden Segmente durch ihre Satzeinbettungen repräsentiert sind, befinden sie sich im gleichen Vektorraum und wir können ein Ähnlichkeitsmass berechnen, das z. B. auf dem Kosinus zwischen den Vektoren basiert. Wenn dieses Ähnlichkeitsmass ausreichend hoch ist, können wir daraus schliessen, dass die Segmente übersetzungsmässig äquivalent sind. Ist die Ähnlichkeit hingegen gering, können wir daraus schliessen, dass sie nicht translatorisch äquivalent sind. Es gibt keinen konkreten Wert, der unterscheidet, was übersetzungsmässig äquivalent ist und was nicht. Wir müssen also einen Kompromiss finden, um sicher zu sein, dass sie äquivalent sind, und um nicht zu viele parallele Segmente zu eliminieren.
Der folgende Artikel beschreibt die Funktionsweise dieses Algorithmus genauer (für diejenigen, die mehr Details wissen wollen, ist er eine empfehlenswerte Lektüre, aber es ist nicht zwingend notwendig, der Aktivität zu folgen):
[Oliver, A., & Álvarez, S. (2023).](https://aclanthology.org/2023.eamt-1.5/) [Filtering and rescoring the CCMatrix corpus for Neural Machine Translation training.](https://aclanthology.org/2023.eamt-1.5/) [In Proceedings of the 24th Annual Conference of the European Association for Machine Translation (S. 39-45).](https://aclanthology.org/2023.eamt-1.5/)
Der Rescoring-Prozess kann langsam sein und bei sehr grossen Korpora ist Geduld gefragt. Um den Algorithmus zu testen, haben wir eine Datei mit 100 Segmenten erstellt, die etwa die Hälfte der Segmentpaare enthält, die übersetzungsäquivalent sind, und die Hälfte, die es nicht sind: [medline-part-toscore.txt.](https://github.com/mtuoc/seminario_online_TAN/blob/main/semana_6/medline-part-toscore.txt)
Dann schreiben wir, um das Programm _MTUOC-PCorpus-rescorer.py_ auszuführen:
(Vergessen Sie nicht, das Spracherkennungsmodell herunterzuladen)
`wget https://dl.fbaipublicfiles.com/fasttext/supervised-models/lid.176.bin`
Und dann:
`python3 MTUOC-PCorpus-rescorer.py -i medline-part-toscore.txt -d medline-part-rescore-database.sqlite`
Möglicherweise erhalten Sie einige Warnungen, die Sie jedoch ignorieren können.
Sobald der Vorgang abgeschlossen ist, wird die SQLite-Datenbank _medline-part-rescore-database.sqlite_ erstellt, die alle Informationen enthält.
Da es sich um eine SQLite-Datenbank handelt, kann sie direkt mit sqlite3 durchsucht werden. Um die Verwendung dieses Programms zu erleichtern, wird das Skript _MTUOC-PCorpus-selector.py _bereitgestellt, das auch die Option -h hat, um die Hilfe zu erhalten:
```
python3 _MTUOC-PCorpus-selector.py_ -h
Verwendung: MTUOC-PCorpus-selector.py [-h] -d DATABASE --sl SL --sldc SLDC --tl TL --tldc TLDC [-m MINSBERT] [-l LIMIT] -o
                                 OUTFILE

MTUOC-PCorpus-selector: ein Skript zur Auswahl paralleler Segmente aus einer Rescorer-Datenbank, die mit MTUOC_PCorpus-
rescorer erstellt wurde.

Optionen:
  -h, --help zeigt diese Hilfemeldung an und beendet sich
  -d DATABASE, --database DATABASE
                        Die SQLITE-Datenbankdatei.
  --sl SL Der Quellsprachencode.
  --sldc SLDC Die minimale Erkennungswahrscheinlichkeit der Ausgangssprache.
  --tl TL Der Code der Zielsprache.
  --tldc TLDC Die minimale Erkennungswahrscheinlichkeit für die Zielsprache.
  -m MINSBERT, --minSBERT MINSBERT MINSBERT MINSBERT
                        Der Mindestwert für den SBERT-Score.
  -l LIMIT, --limit LIMIT
                        Die Anzahl der auszuwählenden Segmente.
  -o OUTFILE, --outfile OUTFILE
                        Die Ausgabedatei, die den Parallelkorpus enthält.

```
Wenn wir nur die Segmente erhalten wollen, die Englisch als Ausgangssprache und Spanisch als Zielsprache haben und die mit einer Konfidenz von 0,75 für die Spracherkennung übersetzungsäquivalent sind, schreiben wir:

`python3 MTUOC-PCorpus-selector.py -d medline-part-rescore-database.sqlite --sl en --sldc 0.75 --tl en --tldc 0.75 -m 0.75 -o medline-part-rescored.txt`
Das Programm zeigt die Anzahl der resultierenden Segmente in der Ausgabe an, in diesem Fall 38, und erstellt die Ausgabedatei _medline-part-rescored.txt_.
## 5. Training eines Spracherkennungsmodells
In den vorherigen Beispielen haben wir ein Spracherkennungsmodell verwendet, das mit dem fasttext-Tool geliefert wird. Dieses Modell ist in der Lage, zwischen vielen verschiedenen Sprachen zu unterscheiden. In diesen mehrsprachigen Modellen sind „kleinere“ Sprachen in der Regel weniger vertreten. Wenn ein Satz in zwei ähnlichen Sprachen vorliegt, zum Beispiel Spanisch und Asturisch, neigt der Algorithmus dazu, ihn als Spanisch zu klassifizieren. Es kann sinnvoll sein, ein eigenes Modell zu trainieren, das nur eine Gruppe von Arbeitssprachen enthält, vor allem wenn diese Sprachen weniger Ressourcen haben. In diesen Fällen kann es interessant sein, die Grösse des verwendeten Korpus für die kleinere Sprache zu kompensieren.
Hier erklären wir, wie man ein Fasttext-Modell für zwei Sprachen trainiert, aber das Verfahren ist für eine grössere Anzahl von Sprachen dasselbe. Hier werden wir einen kleinen Korpus verwenden, zum Beispiel den [Wikimedia-Korpus](https://opus.nlpl.eu/wikimedia/es&ast/v20230407/wikimedia) für Asturisch und Spanisch, der etwa 45.000 Segmente enthält.
Wir können den Korpus direkt herunterladen, indem Sie
`wget https://object.pouta.csc.fi/OPUS-wikimedia/v20230407/moses/ast-es.txt.zip`
herunterladen und nach dem Entpacken die folgenden Schritte durchführen:
Fügen Sie den Sätzen in jeder Sprache eine bestimmte Vorsilbe hinzu. Dieses Präfix muss, in unserem Beispiel, __label__ast für Asturisch und __label_es für Spanisch sein. Für weitere Sprachen würden wir das Gleiche tun. Unter Linux können wir jeder Zeile ein Präfix hinzufügen, indem wir Folgendes eingeben
sed 's/^/__label__ast /' wikimedia.ast-es.ast > wikimedia-prefix-ast.txt
sed 's/^/__label__ast /' wikimedia.ast-en.ast > wikimedia-prefix-ast.txt
Alternativ können wir auch das Skript addPrefix.py verwenden, das mit MTUOC-PCorpus-rescorer verteilt wird, indem wir Folgendes eingeben
`python3 addPrefix.py wikimedia.ast-en.ast wikimedia-prefix-ast.txt ast`
`python3 addPrefix.py wikimedia.ast-es.es wikimedia-prefix-es.txt es`
Jetzt fügen wir die Dateien zusammen und verbinden sie:
`cat wikimedia-prefix-ast.txt wikimedia-prefix-en.txt | shuf > korpus-training.txt`
In _corpus-training.txt_ befindet sich unser Trainingskorpus.
Trainiere das Modell:
Um das Modell zu trainieren, müssen SieFolgendes schreiben:
`python3 trainFasttextModel.py corpus-training.txt model-ast-de.bin`
Das Modell wird in der Datei model-ast-de.bin gespeichert.
Wenn Sie die Trainingsparameter ändern möchten, Können Sie die folgende Zeile des Skripts trainFasttextModel.py bearbeiten:
model = fasttext.train_supervised(input=training_data, epoch=25, lr=1.0, wordNgrams=2, verbose=2, minCount=1)