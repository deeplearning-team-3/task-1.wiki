### Input Shape

In CNN werden Bilder als Tupel mit drei Dimensionen dargestellt - horizontale Dimension (Breite), vertikale Dimension (Höhe) und Anzahl der Kanäle. Wenn das Bild Graustufen ist, nimmt das Kanalargument den Wert 1 an, und wenn es farbig ist, nimmt es den Wert 3 an, einen für jeden der roten, grünen und blauen Kanäle.

**Gründe für quadratische Bilder**
* die meisten pre-trained Modelle wurden auf quadratischen Bildern trainiert
* aufgrund eines Kompromisses zwischen der Verwendung von Bilddetails und der Anzahl der Parameter und der erforderlichen Größe des Trainingssatzes
* um die größe des Outputs der aktuellen CNN-Schicht so zu steuern, dass input(h x w) = output(h x w)
* um Fehler bei Matrixoperationen zu reduzieren
* die fully connected layers eines CNNs benötigen eine feste Anzahl von Neuronen

Fazit: das Ändern der Bildgröße sollte die Vorhersage nicht stark beeinflussen, es sei denn, die neue Größe unterscheidet sich stark vom Original.

### Initialisierung Typen 
* uniform
* lecun_uniform: Uniform initialization scaled by the square root of the number of inputs (LeCun 98).
* normal
* identity: Use with square 2D layers (shape[0] == shape[1]).
* orthogonal: Use with square 2D layers (shape[0] == shape[1]).
* zero
* one
* glorot_normal: Gaussian initialization scaled by fan_in + fan_out (Glorot 2010)
* glorot_uniform
* he_normal: Gaussian initialization scaled by fan_in (He et al., 2014)
* he_uniform

**Xavier/Glortot vs. He Normal Initialisierung**
1. Xavier/Glortot

“Xavier Initialization initializes the weights in your network by drawing them from a distribution with zero mean and a specific variance, where fan_in is the number of incoming neurons.”
* funktioniert besser für Layers mit Sigmoid Aktivierung

2. He Normal Initialisierung 

“In this method, the weights are initialized keeping in mind the size of the previous layer which helps in attaining a global minimum of the cost function faster and more efficiently.The weights are still random but differ in range depending on the size of the previous layer of neurons. This provides a controlled initialization hence the faster and more efficient gradient descent.”
* initialisiert Gewichte basierend auf der Varianz in dem Input Data 
* funktioniert besser für Layers mit ReLu Aktivierung

### Layer Weight Regularizes 

Regularisierung ist eine Technik zur Verhinderung von overfitting, indem ein Modell für große Gewichte bestraft wird. Es gibt zwei beliebte Regularisierungsparameter: L1 und L2. L1 heißt Lasso und L2 heißt Ridge.
Es gibt Fälle, wo L1 und L2 Regularisierung verwendet werden kann, das nennt man “Elastic Net”. 


* l1(l=0.01): L1 weight regularization penalty, also known as LASSO
* l2(l=0.01): L2 weight regularization penalty, also known as weight decay, or Ridge
* l1l2(l1=0.01, l2=0.01): L1-L2 weight regularization penalty, also known as ElasticNet
* activity_l1(l=0.01): L1 activity regularization
* activity_l2(l=0.01): L2 activity regularization
* activity_l1l2(l1=0.01, l2=0.01): L1+L2 activity regularization

### Batch Normalization Layer 

“Normalize the activations of the previous layer at each batch, i.e. applies a transformation that maintains the mean activation close to 0 and the activation standard deviation close to 1.”
* Axis: the axis of your data which you like Batch Normalization to be applied on. Usually, this is not of importance, but if you have a channels-first Conv layer, it must be set to 1.
* Standard is in Keras axis=-1 

### Performance Metriken

**Precision**= das Verhältnis von korrekt vorhergesagten positiven Beobachtungen zu den insgesamt vorhergesagten positiven Beobachtungen. Hohe Präzision bezieht sich auf die niedrige FP-Rate. 

Precision = TP/TP + FP (TP -True Positives, FP - False Positives) 

**Recall** = oder auch Hit-Rate ist das Verhältnis von korrekt vorhergesagten positiven Beobachtungen zu allen Beobachtungen in der tatsächlichen Klasse. 

Informell kann man sagen, er gibt den Anteil der Objekte der positiven Klasse an, den wir mit unserem Modell erwischen bzw. detektieren. 
Performance-Metriken des überwachten Lernens für Klassifikationsprobleme - saracus consulting

Recall = TP/TP + FN

**F1 Score** = ist der gewichtete Durchschnitt von Präzision und Recall und wird häufig als zusammenfassende Metrik verwendet. Daher berücksichtigt diese Bewertung sowohl falsch positive als auch falsch negative Ergebnisse. Intuitiv ist es nicht so einfach zu verstehen wie Accuracy, aber F1 ist normalerweise nützlicher als Accuracy, insbesondere wenn Sie eine ungleichmäßige Klassenverteilung haben. 

F1 Score = 2*(Recall*Precision)/(Recall + Precision)

**Support**= The support is the number of samples of the true response that lie in that class.