## Einführung 

In dieser Woche werden wir uns mit der Erstellung unserer eigenen parallelen Korpora durch automatisches Dokument-Alignment beschäftigen. Bevor wir in das Thema einsteigen, werden wir auch die Möglichkeit erörtern, unsere Translation Memorys in tabellarische Textdateien zu konvertieren, um sie für das Training von maschinellen Übersetzungsprogrammen verwenden zu können.

Es ist sehr wichtig, dass Sie mit den Techniken des automatischen Dokument-Alignments vertraut sind und wissen, wie Sie sie anwenden können. Es gibt einige Programme, die das Alignment von Dokumenten ermöglichen, aber sie sind nicht vollautomatisch und erfordern einen Benutzereingriff, um das Alignment anzupassen. Diese halbautomatische Ausrichtung kann nützlich sein, wenn wir nur wenige Dokumente alignieren müssen. Aber manchmal müssen wir Hunderte oder sogar Tausende von Dokumenten abgleichen, um parallele Korpora zu erstellen, und dann ist das halbautomatische Alignment keine gute Option.

Wir werden sehen, dass Systeme zur automatischen Alignment von Dokumenten in der Lage sind, uns zusammen mit den alignierten Segmenten einen Index zu liefern, der die Qualität des Alignments angibt. So können wir die Segmente nach der gewünschten Qualität auswählen.

## 2. Empfohlene Lektüre

Ich empfehle die Lektüre dieses Artikels, der erst nach der veröffentlichung von Hunalign erschienen ist, um zu sehen, dass die automatische Ausrichtung von Texten immer noch Gegenstand der Forschung ist:

Vecalign: [Improved Sentence Alignment in Linear Time and Space](https://aclanthology.org/D19-1136) (Thompson & Koehn, EMNLP-IJCNLP 2019).

## 3. [Konvertieren von TMX-Dateien in eine tabellarische Textdatei](2.3-Konvertieren-von-TXM-in-Tabelle)
## 4. [Automatisches Alignment von (zwei) Dokumenten mit LF-Aligner](2.4-Alignment-mit-LF-Aligner]
## 5. [Automatisches Alignment von Dokumenten mit hunalign](2.5-Alignment-mit-hunaling)