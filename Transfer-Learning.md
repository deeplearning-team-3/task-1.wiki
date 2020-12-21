From the ImageNet Large Scale Visual Recognition Challenge, new standard methods for image classification continue to emerge. The following pre-trained architectures are particularly popular:

* VGGNet
  * VGG16 and VGG19
  * Number represents the amount of weighted layers (16 and 19)
  * Training cann be slow
  * takes up a lot of storage (533MB and 574MB)
  * still achieves good results

* ResNet
  * Differs in network architecture from AlexNet and VGG. (“network-in-network architecture”)
  * ResNet50 contains 50 weighted layers
  * Although ResNet has significantly more layers than VGG, it uses significantly less memory (102MB) as it uses global average pooling instead of fully-connected layers.

* Inception
  * own microarchitekture developed from Google
  * Named from different versions (current one is Inception V4)
  * there is also a hybrid of Inception and ResNet
  * Inception V3 needs even less memory than ResNet and VGG (96MB)
