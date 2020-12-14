Overfitting kann bei CNNs mit einer großen Anzahl von Parametern ein enormes Problem sein. 

1. Dropout

Dropout ist eine Technik, um dem entgegen zu wirken. Die Idee ist folgende: Während des Trainings werden zufällig Units und ihre Eingangs- und Ausgangsverbindungen aus dem Netzwerk entfernt (“drop out”). Dies hält die Units davon ab, dass sie sich zu sehr “co-annähern”. Die Units sollen sich nach Möglichkeit individuell voneinander unterscheiden, damit ihre Merkmale zu Tage kommen.

Dropout anzuwenden bedeutet, dass “ausgedünnte” Proben des Netzwerks erstellt werden. Das ausgedünnte Netzwerk besteht aus allen Units die den Dropout überlebt haben. Ein neuronales Netz aus n Units kann als eine Sammlung von 2^n möglichen ausgedünnten Netzen angesehen werden.

**Tipps für die Benutzung von Dropout** 
* Generally, use a small dropout value of 20%-50% of neurons with 20% providing a good starting point. A probability too low has minimal effect and a value too high results in under-learning by the network.
* Use a larger network. You are likely to get better performance when dropout is used on a larger network, giving the model more of an opportunity to learn independent representations.
* Use dropout on incoming (visible) as well as hidden units. Application of dropout at each layer of the network has shown good results.
* Use a large learning rate with decay and a large momentum. Increase your learning rate by a factor of 10 to 100 and use a high momentum value of 0.9 or 0.99.
* Constrain the size of network weights. A large learning rate can result in very large network weights. Imposing a constraint on the size of network weights such as max-norm regularization with a size of 4 or 5 has been shown to improve results.

2. Modell vereinfachen
* Layers entfernen
* Anzahl der Neuronen reduzieren, um das Netzwerk zu verkleinern

3. Early Stopping 

Early Stopping ist eine Form der Regularisierung, während ein Modell mit einer iterativen Methode wie dem Gradient Descent trainiert wird. Da alle neuronalen Netze ausschließlich durch Gradient Descent lernen, ist das frühe Stoppen eine Technik, die auf alle Probleme anwendbar ist. Diese Methode aktualisiert das Modell, damit es bei jeder Iteration besser zu den Trainingsdaten passt. 

4. Data Augmentation

Im Fall von neuronalen Netzen bedeutet Data Augmentation einfach eine Erweiterung des Datensatzes, wodurch die Anzahl der im Datensatz vorhandenen Bilder erhöht wird. Einige der gängigen Image Augmentation Techniken sind Spiegeln, Verschieben, Drehen, Skalieren, Ändern der Helligkeit und Hinzufügen von Lärm. 

5. Regularisierung 

* L1 und L2 Regularisierung 

“So which technique is better at avoiding overfitting? The answer is — it depends. If the data is too complex to be modelled accurately then L2 is a better choice as it is able to learn inherent patterns present in the data. While L1 is better if the data is simple enough to be modelled accurately. For most of the computer vision problems that I have encountered, L2 regularization almost always gives better results. However, L1 has an added advantage of being robust to outliers. So the correct choice of regularization depends on the problem that we are trying to solve.”
