### Vorarbeiten

#### Pythonumgebung testen

Für einige der Aufgaben und Prozesse im aktuellen Block werden wir auf vorgefertigte Python Skripte zugreifen. Daher sollten Sie zuallererst sicherstellen, dass Sie eine funktioierende Python Installation auf Ihrem Rechner haben.

Starten Sie Ihre UNIX/Linux Installation auf Ihrem Rechner.


![2024-09-21-18-02-11-image](https://github.com/user-attachments/assets/1936aad3-a740-4352-a5cd-7f0893fab60b)


Legen Sie die Datei "*HalloWeltUndMehr.py"* in einem verezichnis ab und navigieren Sie in dieses Verzeichnis.

Rufen Sie dann Das Skript mit fogendem Cefehl auf:

python3 HalloWeltUndMehr.py`

![2024-09-21-18-09-01-image](https://github.com/user-attachments/assets/36061eb8-a4f4-48a6-abd5-9b454ba27eb2)

#### Was sind TMX Dateien und wie sind sie aufgebaut?

Im aktuellen Block werden wir mit TMX dateien arebietn. Einigen von Ihnen werden TMX dateien berieats aus der Arbeit mit Ihrem CAT-Tool kennen. Hier trotzdem noch einmal eine kurze Überischt darüber, was TMX dateien sind und wie sie typsciherweise aufgebaut sind.

TMX steht für **Translation Memory eXchange**. Es ist ein XML-basiertes Dateiformat, das zum Austausch von Translation Memroy Inhalten meist zwischen verschiedenen Übersetzungssoftware-Systemen (CAT-Tools) verwendet wird. Die meisten CAT-Tools haben eine Funktionalität, die den Export aus den (zum Teil porprietären) Datenbanken des jeweiligen Tools ins TMX Format ermöglichen.

#####  Verwendung:

- TMX-Dateien enthalten **Übersetzungseinheiten** (Translation Units, TUs), die aus Quell- und Zieltextpaaren bestehen.
- Sie ermöglichen es Übersetzern, Inhalte zu speichern und diese (meist über eine Epxort) in anderen Projekten oder Tools wiederzuverwenden.

##### Aufbau:

Eine TMX-Datei basiert auf **XML** und folgt einer bestimmten Struktur bestehend aus der *Kopfzeile* den *Übersetzugnseinheiten* und den *Segmenten*.

1. **Kopfzeile (`<header>`)**:
  
  - Die Kopfzeile (markiert durch das Tag `**<header>**`) enthält Metadaten über die Datei, wie Erstellungsdatum, Ersteller, Sprachinformationen, Tool-Informationen usw.
  
  Beispiel:
  
  ```xml
  <header creationtool="SomeTool" creationtoolversion="1.0" segtype="sentence" adminlang="en" srclang="en" datatype="plaintext">
  
  
  
  ```
  
![2024-09-21-18-14-14-image](https://github.com/user-attachments/assets/cbd93896-1f4e-40b9-8e42-8f467c90c8ff)

 
  
2. **Übersetzungseinheiten (`<tu>`)**:
  
  - Jede Übersetzungseinheit (markiert durch das Tag `<tu>`) repräsentiert eine Quell-Ziel-Textpaarung.
  - Die Sprache der Übersetzungseinheiten wird durch `<tuv>`-Tags (Translation Unit Variant) markiert.
  
  Beispiel:
  
  ```xml
  <tu>
     <tuv xml:lang="en">
        <seg>Hello, world!</seg>
     </tuv>
     <tuv xml:lang="de">
        <seg>Hallo, Welt!</seg>
     </tuv>
  </tu>
  ```
  
3. **Segmente (`<seg>`)**:
  
  - Das tatsächliche Textsegment, das übersetzt wurde, befindet sich innerhalb des `<seg>`-Tags.
  
 
  
![2024-09-21-18-14-58-image](https://github.com/user-attachments/assets/4309d9a8-fc57-4046-a8ed-265d28fd3b77)

### Vorteile:

- **Interoperabilität**: TMX-Dateien machen es einfach, Übersetzungsspeicher zwischen verschiedenen Übersetzungswerkzeugen zu teilen.
- **Standardisierung**: Die XML-Struktur sorgt für eine standardisierte Darstellung von Übersetzungsdaten, was die Verarbeitung und den Datenaustausch erleichtert.

**Zusammenfassung:** TMX ist ein strukturiertes, XML-basiertes Format zur Speicherung und zum Austausch von Übersetzungseinheiten zwischen verschiedenen Übersetzungssoftwares, um die Wiederverwendung und Konsistenz von Übersetzungen zu unterstützen.

**Ausblick:** In diesem Kurs werden wir TMX-Dateien als ein mögliches Format für Traininggsdaten für ein neuronales maschinelles Übersetzugnssystem verwenden. Im einfachsten Fall können die TMX-Dateien direkt für das Training von NMT-Systemen verwendet werden. Während zweisprachiege Daten in Organisationen oft im TMX Format vorliegen (als Ergebnis der Verwendung von CAT-Tools bei der Übersetzung) akzeptieren jedoch nicht alle NMT Systeme akzeptieren TMX-Dateien als Input. Daher werden wir auch die Konvertierung von TMX-Dateien in andere Formate betrachten.

**Übung:** Exportieren Sie den Inhalt eines beliebigen Translation Memorys (idealerweise mit mehr als 20 Übersetzugnseinheiten) aus einem früheren Projekt (egal in welchem CAT-Tool).