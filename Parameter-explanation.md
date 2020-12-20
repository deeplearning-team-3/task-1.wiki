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

### Batch Size

The batch size is the number of input data values that you are introducing at once in the model. It is very important while training, and secondary when testing.

For a standard Machine Learning/Deep Learning algorithm, choosing a batch size will have an impact on several aspects:
* The bigger the batch size , the more data you will feed at once in a model.
* Thus, RAM memory consumption will be almost linear with batch size, and there will always be a limit based on your system specs and the size of your model above which your model will overflow.
* The bigger the batch size , the faster you will loop over your dataset N times to perform training.
* A bigger batch size will slow down your model training speed , meaning that it will take longer for your model to get one single update since that update depends on more data.
* A bigger batch size will have more data to average towards the next update of the model, hence training should be smoother: smoother training/test accuracy curves.

Note that the size of the data is only related to the batch size in the sense that the bigger the data, the smaller the maximum batch size becomes (limit set by RAM). The size of the model also has a similar relation. In practice, you should follow “in powers of 2 and the larger the better, provided that the batch fits into your (GPU) memory". 

Like the number of epochs, batch size is a hyperparameter with no magic rule of thumb. Choosing a batch size that is too small will introduce a high degree of variance (noisiness) within each batch as it is unlikely that a small sample is a good representation of the entire dataset. Conversely, if a batch size is too large, it may not fit in memory of the compute instance used for training and it will have the tendency to overfit the data. It's important to note that batch size is influenced by other hyperparameters such as learning rate so the combination of these hyperparameters is as important as batch size itself.

### Number of Epochs

During each pass through the network, the weights are updated and the curve goes from underfitting, to optimal, to overfitting. There is no magic rule for choosing the number of epochs — this is a hyperparameter that must be determined before training begins.

### Optimizers

Optimierer aktualisieren die Gewichtsparameter, um die Verlustfunktion zu minimieren. 

**Adam**

Methode, die die individuelle adaptive Lernrate für jeden Parameter aus Schätzungen des ersten und zweiten Moments der Gradienten berechnet.
* Adam ist rechnerisch effizient und benötigt nur sehr wenig Speicher
* Der Adam-Optimierer ist einer der beliebtesten Algorithmen zur Optimierung des Gradient Descent
* Adam wurde speziell für das  Training von deep neural networks entwickelt

**SGD - Stochastic Gradient Descent**

* Beim stochastischen Gradientenabstieg wird einen einzelnen Datenpunkt verendet, um den Gradienten zu berechnen und die Gewichte werden bei jeder Iteration aktualisiert 
* Das Lernen ist viel schneller als bei der Batch-Gradientenabstieg
* Redundanz bei der Berechnung wird entfernt, da jeweils eine Trainingsprobe zur Berechnung entnommen wird
* Die Gewichte können für die neuen Datenmuster im laufenden Betrieb aktualisiert werden, da jeweils ein Trainingsmuster zur Berechnung entnommen wird
* Nachteil: Da wir Gewichte häufig aktualisieren, schwankt die Kostenfunktion stark

**Momentum**

"Momentum helps accelerate Gradient Descent(GD) when we have surfaces that curve more steeply in one direction than in another direction."
* Zum Aktualisieren der Gewichte wird der Gradient des aktuellen Schritts sowie der Gradient der vorherigen Zeitschritte verwendet.
* Dies hilft uns, schneller zur Konvergenz zu gelangen.




