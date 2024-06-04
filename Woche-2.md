## Einführung In dieser Woche werden wir uns mit der Erstellung unserer eigenen parallelen Korpora durch automatisches Dokument-Alignment beschäftigen. Bevor wir in das Thema einsteigen, werden wir auch die Möglichkeit erörtern, unsere Translation Memorys in tabellarische Textdateien zu konvertieren, um sie für das Training von maschinellen Übersetzungsprogrammen zu verwenden.

Es ist sehr wichtig, dass Sie mit den Techniken des automatischen Dokument-Alignments vertraut sind und wissen, wie Sie sie anwenden können. Es gibt einige Programme, die das Alignment von Dokumenten ermöglichen, aber sie sind nicht vollautomatisch und erfordern einen Benutzereingriff, um das Alignment anzupassen. Diese halbautomatische Ausrichtung kann nützlich sein, wenn wir nur wenige Dokumente ausrichten müssen. Aber manchmal müssen wir Hunderte oder sogar Tausende von Dokumenten abgleichen, um parallele Korpora zu erstellen, und dann ist der halbautomatische Abgleich keine gute Option.

Wir werden sehen, dass Systeme zur automatischen Ausrichtung von Dokumenten in der Lage sein werden, uns zusammen mit den ausgerichteten Segmenten einen Index zu liefern, der die Qualität der Ausrichtung angibt. So können wir die Segmente nach der gewünschten Qualität auswählen.
## 2. Empfohlene Lektüre

Ich empfehle die Lektüre dieses Artikels, der viel später als das Erscheinen von Hunalign erschienen ist, um zu sehen, dass die automatische Ausrichtung von Texten immer noch Gegenstand der Forschung ist:

Vecalign: Improved Sentence Alignment in Linear Time and Space (Thompson & Koehn, EMNLP-IJCNLP 2019).

## 3. Konvertierung von TMX-Speichern in eine tabellarische Textdatei.
## 4. Automatisches Alignment von zwei Dokumenten mit LF-Aligner
## 5. Automatisches Alignment von Dokumenten mit hunal