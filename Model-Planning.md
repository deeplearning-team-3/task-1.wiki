### Code Zusammenfassung Version 1:

**Pre-processing**
* Alle Trainingsvideos werden in Frames zerlegt und als bilder abgespeichert
  * Bilder werden als jpg Dateien in einem separaten Ordner abgelegt
  * Der Name eines jeden Frames beinhaltet im ersten Teil den Video Name aus dem es kommt und im zweiten Teil eine nummerierung des Frames
  * Mithilfe der labels.csv wird die train_frames.csv erstellt, welche alle Namen der Frames und deren Label beinhaltet.

**Training des Models:**
* Daten Vorbereitung:
  * Mithilfe der train_frames.csv werden alle Frames eingelesen und in einem numpy array abgespeichert.
    * Das Numpy Array beinhaltet somit die numerische repräsentation eines jeden Frames aus allen Trainingsdaten
  * Das numpy array mit den Frames und die csv mit den Labels werden in train und test sets unterteilt
  * Die Labels werden so konvertiert, dass sie als Spalten in einem DataFrame mit der Zahl 1 angegeben werden können. “Dummies der Zeil Variable”
* Die Modell Architektur wird erstellt.
  * Das VGG-16 Model wird geladen
  * Features werden extrahiert
    * Die Test- und Trainingsdaten werden durch das VGG-16 Model geschickt, als output erhalten wir features, welche das Modell erkannt hat.
    * Die vierdimensionale Output Matrix wird zu einer zweidimensionalen Matrix umgeformt, sodass sie als Input für unser eigentliche Modell verwendet werden kann.
    * Die umgeformte Feature Matrix wird normalisiert, indem sie durch den maximalen Wert in der Matrix geteilt werden. 
  * Die Architektur unseres CNNs wird definiert.
    * 4 fully connected schichtn.
    * zwischen jeder schicht eine “dropout” schicht, welche overfitting verhindern soll.
    * Die Schicht Größe nimmt immer um die hälft ab, bis auf den Sprung zwischen letzter und output schicht.
    * Die Output schicht muss eine Größe von 4 Neuronen haben, da unser Modell vier Klassen vorhersagen soll.
    * Alle Schichten nutzen eine “Relu” aktivierungsfunktion bis auf die Output schicht. Diese verwendet eine softmax funktion, die immer benötigt wird wenn mehrere Klassen vorhergesagt werden sollen.

**Evaluierung des Modells:**
* Das VGG-16 Model wird geladen
* Die Model Architektur und trainierten Gewichte werden geladen
* Das Modell wird kompiliert.
* Die Liste der Test Videos wird eingelesen
* Die Liste der Test Videos mit Labels werden eingelesen
* Dummies der Predictions werden generiert
* Vorhersage für Videos: 
  * Video wird in Frames zerlegt, welche im temp Ordner zwischengespeichert werden.
  * Bilder werden eingelesen, normalisiert und in einem numpy array abgespeichert.
  * numpy array wird zur feature extraction an das base model (VGG-16) übergeben
  * Feature matrix wird umgeformt und unserem trainierten Modell übergeben, welches die Klasse vorher sagt
  * Mehrheitsentscheid über alle Bilder hinweg entscheidet die Klasse für das Video
  * Vorhergesagtes und tatsächliches Label werden in einem Array abgespeichert

VGG16 Architektur:

![image](https://user-images.githubusercontent.com/49101645/102100107-570d4200-3e29-11eb-8f64-b84440ac2dbd.png)

V1 Architecture:

![image](https://user-images.githubusercontent.com/49101645/102100306-9471cf80-3e29-11eb-93a8-4a5638863f24.png)

V2 Architecture:

![image](https://user-images.githubusercontent.com/49101645/102100415-b10e0780-3e29-11eb-859e-dc12c93af73b.png)

Version 1 training:

![image](https://user-images.githubusercontent.com/49101645/102100507-caaf4f00-3e29-11eb-873d-218cf22f56c4.png)

![image](https://user-images.githubusercontent.com/49101645/102100565-ddc21f00-3e29-11eb-8b32-9c919339571b.png)
