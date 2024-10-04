## Python Bibliotheken und die Datei _requirements.txt_

Das Konzept von Python-Bibliotheken lässt sich durch alltägliche Analogien erklären. 



### **Eine Analogie:**
„Stellen Sie sich vor, Sie sind Schreiner und möchten ein Möbelstück bauen. Sie könnten alle Werkzeuge selbst herstellen – Hammer, Schraubenzieher, Nägel, Schrauben, Säge usw. Das wäre jedoch sehr mühsam. Stattdessen gehen Sie in den Baumarkt und kaufen diese Werkzeuge und Materialien. Diese Werkzeuge helfen Ihnen, Ihre Arbeit schneller und effizienter zu erledigen, ohne dass Sie alles von Grund auf neu herstellen müssen.“

In Python funktioniert das ähnlich:
- Python bietet Ihnen die grundlegenden Werkzeuge, mit denen Sie sofort arbeiten können.
- **Bibliotheken** sind wie spezialisierte Werkzeugkästen, die Sie bei Bedarf hinzuholen können. Diese enthalten bereits vorgefertigte Funktionen und Werkzeuge, die Ihnen helfen, bestimmte Aufgaben viel schneller und einfacher zu erledigen, ohne dass Sie alles selbst schreiben müssen.

### **Etwas konreter:**
Python-Bibliotheken sind Sammlungen von bereits geschriebenem Code, den andere Entwickler erstellt haben, um bestimmte Aufgaben zu lösen. Diese Code-Sammlungen können Sie in Ihren eigenen Projekten verwenden, ohne den Code selbst schreiben zu müssen.

- **Ein Beispiel**: Wenn Sie mit Zahlen und Berechnungen arbeiten möchten, können Sie die Bibliothek **`math`** verwenden. Sie enthält viele mathematische Funktionen (z.B. zum Berechnen von Quadratwurzeln), die Sie einfach in Ihrem Code aufrufen können.
  
- **Ein weiteres Beispiel**: Wenn Sie grosse Datenmengen verarbeiten oder analysieren wollen, können Sie die Bibliothek **`pandas`** nutzen, die Ihnen dabei hilft, Daten effizient zu bearbeiten und zu analysieren.

### **Warum das nützlich ist**:
- Bibliotheken sparen Ihnen **Zeit**: Sie müssen das Rad nicht neu erfinden und können auf Lösungen zugreifen, die bereits optimiert und getestet sind.
- Sie ermöglichen Ihnen, **komplexe Aufgaben** zu bewältigen, die sonst viel länger dauern würden, wie zum Beispiel:
  - **Datenvisualisierung** (z.B. mit `matplotlib`),
  - **Maschinelles Lernen** (z.B. mit `scikit-learn`),
  - **Webentwicklung** (z.B. mit `Flask` oder `Django`).

### **Zusammenfassung**:
- Eine Python-Bibliothek ist wie ein Werkzeugkasten voller nützlicher Funktionen und vorgefertigtem Code.
- Sie können eine Bibliothek importieren, wenn Sie sie benötigen, und dadurch viel Zeit und Aufwand sparen.
- Bibliotheken unterstützen Sie dabei, bestimmte Aufgaben schneller und einfacher zu erledigen, ohne dass Sie alles von Grund auf programmieren müssen.

### **`lxml` – Arbeiten mit XML und HTML**

**Worum geht's?**
- **`lxml`** ist eine Python-Bibliothek, die Ihnen hilft, **XML**- und **HTML**-Dokumente zu verarbeiten. XML und HTML sind Sprachen, mit denen man Daten strukturiert speichern kann (z.B. Webseiten oder Daten in strukturierter Form).

**Was macht `lxml`?**
- **Einfach ausgedrückt**: Stellen Sie sich vor Sie haben ein Dokument (z.B. eine Webseite oder eine Datei), das voll von Tags wie `<div>`, `<p>` oder `<title>` ist. Diese Tags sind Bausteine, die den Inhalt strukturieren.
- **`lxml`** hilft Ihnen, diese Struktur zu verstehen und mit ihr zu arbeiten. Sie können z.B. gezielt Informationen aus einem HTML-Dokument herausziehen, bestimmte Teile verändern oder neue Inhalte hinzufügen.

**Ein einfaches Beispiel:**
Sie möchten aus einer Webseite nur die Überschriften herausziehen:

```python
from lxml import html

# Hier ist eine Beispiel-Webseite als Text
webseite = '<html><head><title>Meine Webseite</title></head><body><h1>Hallo Welt!</h1><p>Das ist ein Test.</p></body></html>'

# Die Webseite in ein Baumstruktur-Dokument umwandeln
baum = html.fromstring(webseite)

# Alle Überschriften (h1-Tags) herausziehen
ueberschrift = baum.xpath('//h1/text()')

print(ueberschrift)  # Ausgabe: ['Hallo Welt!']
```

### **Regex (Regular Expressions)** – Arbeiten mit Textmustern

**Worum geht's?**
- **Regular Expressions (Regex)** sind ein mächtiges Werkzeug, um Muster in Texten zu erkennen. Sie können sich das wie eine sehr schlaue "Suchmaschine" vorstellen, die nicht nur nach bestimmten Wörtern sucht, sondern nach **Mustern** in Texten.

**Was macht `re` (Regex)?**
- **Einfach ausgedrückt**: Mit **Regex** können Sie Texte durchsuchen und komplexe Abfragen stellen. Sie können z.B. nach einer bestimmten Art von Telefonnummern, E-Mail-Adressen oder Postleitzahlen suchen – und dabei muss die genaue Form dieser Informationen nicht 100% feststehen, nur das **Muster**.
- Die **`re`-Bibliothek** ist in Python integriert und hilft Ihnen, diese **Muster** zu definieren und zu finden.

**Ein einfaches Beispiel:**
Sie möchten aus einem Text alle Telefonnummern herausfinden, die nach einem bestimmten Muster vorliegen:

```python
import re

# Beispieltext mit Telefonnummern
text = "Kontakt: 123-456-7890 oder 987-654-3210"

# Regex-Muster für Telefonnummern im Format XXX-XXX-XXXX
muster = r'\d{3}-\d{3}-\d{4}'

# Alle Telefonnummern finden, die zum Muster passen
telefonnummern = re.findall(muster, text)

print(telefonnummern)  # Ausgabe: ['123-456-7890', '987-654-3210']
```

### **Unterschied & Einsatzgebiete**

- **`lxml`** ist besonders nützlich, wenn Sie mit **strukturierten Daten** wie **HTML** oder **XML** arbeiten, weil Sie gezielt Informationen auf Basis der Dokumentstruktur (z.B. Tags und Attribute) abrufen können.
- **`re` (Regex)** ist für Textverarbeitung und Suche nach **Muster** in Texten hilfreich, vor allem wenn die Daten nicht strikt strukturiert sind und Sie flexible Suchkriterien anwenden möchten (wie in natürlichem Text).

### **Fazit**:
- **`lxml`** ist ein Werkzeug, um gezielt Informationen aus **strukturierten Dokumenten** (HTML/XML) zu extrahieren.
- **`re` (Regex)** ist eine sehr flexible Methode, um nach **Muster in Texten** zu suchen und bestimmte Arten von Informationen herauszuziehen.

Beide Werkzeuge sind sehr praktisch, wenn Sie aus grossen Texten oder Datenquellen nur bestimmte Informationen brauchen, aber sie kommen in unterschiedlichen Kontexten zum Einsatz: **Struktur** bei `lxml`, **Muster** bei `re` (Regex).