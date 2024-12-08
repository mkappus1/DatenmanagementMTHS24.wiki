Hier ist eine einfache Anleitung, um das **subword-nmt**-Skript an einer kleinen Datei zu demonstrieren. Diese Schritte zeigen, wie Byte Pair Encoding (BPE) angewendet wird, um Subwords zu generieren.

---

### **Vorbereitung**
1. **Voraussetzungen installieren:**
   Du benötigst Python (3.x) und ein Terminal.
   Installiere **subword-nmt**, falls es noch nicht installiert ist:
   ```bash
   pip install subword-nmt
   ```

2. **Erstelle eine kleine Beispieldatei:**
   Erstelle zwei Dateien: eine mit Trainingsdaten (`train.txt`) und eine für die Testdaten (`test.txt`).

   **`train.txt`:**
   ```
   I am enjoying the unpredictability of this novel.
   The outcomes are often unexpected.
   ```

   **`test.txt`:**
   ```
   I enjoyed the unpredictability of life.
   The result was unexpected and surprising.
   ```

---

### **Schritt 1: Trainiere das BPE-Modell**
Das Skript `learn_bpe.py` wird verwendet, um ein BPE-Modell zu trainieren. Gib die Anzahl der gewünschten Zusammenführungen (`--symbols`) an.

```bash
subword-nmt learn-bpe --input train.txt --output bpe.codes --symbols 50
```

- **`train.txt`:** Die Eingabedatei mit Trainingsdaten.
- **`bpe.codes`:** Die Ausgabedatei, die das gelernte BPE-Modell speichert.
- **`--symbols 50`:** Gibt an, wie viele Subword-Regeln gelernt werden sollen.

---

### **Schritt 2: Wende das BPE-Modell an**
Wende das trainierte BPE-Modell auf die Trainings- und Testdaten an, um sie in Subwords zu zerlegen.

1. **Für die Trainingsdaten:**
   ```bash
   subword-nmt apply-bpe --codes bpe.codes --input train.txt --output train.bpe
   ```

2. **Für die Testdaten:**
   ```bash
   subword-nmt apply-bpe --codes bpe.codes --input test.txt --output test.bpe
   ```

Nach diesen Befehlen enthalten die Dateien `train.bpe` und `test.bpe` die segmentierten Subwords.

---

### **Schritt 3: Ergebnis überprüfen**
Öffne die Datei `train.bpe`, um die Ergebnisse anzusehen. Hier ein mögliches Beispiel:

**Vorher (train.txt):**
```
I am enjoying the unpredictability of this novel.
The outcomes are often unexpected.
```

**Nachher (train.bpe):**
```
I am enjoy@@ ing the un@@ predict@@ ability of this novel .
The out@@ comes are often un@@ expected .
```

- `@@`: Zeigt an, dass ein Wort in Subwords zerlegt wurde.
- Häufige Teile wie `un`, `predict` und `able` werden wiederverwendet.

---

### **Schritt 4: Rekonstruktion (optional)**
Du kannst die Subwords wieder zu vollständigen Wörtern zusammensetzen, indem du die Trennzeichen (`@@`) entfernst:

```bash
sed 's/@@ //g' test.bpe > test.reconstructed.txt
```

**Ergebnis (`test.reconstructed.txt`):**
```
I enjoyed the unpredictability of life.
The result was unexpected and surprising.
```

---

### **Zusammenfassung**
Mit diesem Ansatz hast du:
1. Ein BPE-Modell trainiert (`bpe.codes`).
2. Subword-Segmentierung auf Trainings- und Testdaten angewendet.
3. Subwords und ihre Rekonstruktion überprüft.

Das Skript kann auf größere Datenmengen skaliert werden, ist aber auch bei kleinen Beispielen wie diesem hilfreich, um die Funktionsweise von Subwords zu demonstrieren.