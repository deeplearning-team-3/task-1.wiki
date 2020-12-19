**Dual priorities: object classification and localization** 
* The goal is not only the object detection, but also the object localization, to determine the object’s position.
* To address this issue, researchers most often use a multi-task loss function to penalize both misclassifications and localization errors.
* Regional-based CNNs represent one popular class of object detection frameworks; these methods consist of the generation of region proposals where objects are likely to be located followed by CNN processing to classify and further refine object locations. 
* Fast R-CNN: provides a dramatic speed-up, but accuracy also improves because the classification and localization tasks are optimized using one unified multi-task loss function. 

**Speed for real-time detection**

* Object detection algorithms need to not only accurately classify and localize important objects, they also need to be incredibly fast at prediction time to meet the real-time demands of video processing.
* Fast R-CNN and Faster R-CNN aim to speed up the original R-CNN approach. R-CNN uses selective search to generate 2,000 candidate regions of interest (RoIs) and passes each RoI through a CNN base individually, which causes a massive bottleneck since the CNN processing is quite slow. Fast R-CNN instead sends the entire image through the CNN base just once and then matches the RoIs created with selective search to the CNN feature map, yielding a 20-fold reduction in processing time.
* Despite these impressive improvements, videos are typically shot at at least 24 fps, meaning Faster R-CNN will likely not keep pace -> Solution: single-shot detector YOLO.
* YOLO begins by laying out a grid over the image and allows each grid cell to detect a fixed number of objects of varying sizes. For each true object present in the image, the grid cell associated with the object’s center is responsible for predicting this object.

**Multiple spatial scales and aspect ratios**

* For many applications of object detection, items of interest may appear in a wide range of sizes and aspect ratios. Practitioners leverage several techniques to ensure detection algorithms are able to capture objects at multiple scales and views.
* Anchor boxes: Instead of selective search, Faster R-CNN’s updated region proposal network uses a small sliding window across the image’s convolutional feature map to generate candidate RoIs. Multiple RoIs may be predicted at each position and are described relative to reference anchor boxes. The shapes and sizes of these anchor boxes are carefully chosen to span a range of different scales and aspect ratios.
* Multiple feature maps: Single-shot detectors must place special emphasis on the issue of multiple scales because they detect objects with a single pass through the CNN framework. If objects are detected from the final CNN layers alone, only large items will be found as smaller items may lose too much signal during downsampling in the pooling layers. To address this problem, single-shot detectors typically look for objects within multiple CNN layers including earlier layers where higher resolution remains. Despite the precaution of using multiple feature maps, single-shot detectors notoriously struggle to detect small objects, especially those in tight groupings like a flock of birds.
* Feature pyramid network: The feature pyramid network (FPN) takes the concept of multiple feature maps one step further. Images first pass through the typical CNN pathway, yielding semantically rich final layers. Then to regain better resolution, FPN creates a top-down pathway by upsampling this feature map.

**Limited Data**

* The limited amount of annotated data currently available for object detection proves to be another substantial hurdle. Object detection datasets typically contain ground truth examples for about a dozen to a hundred classes of objects, while image classification datasets can include upwards of 100,000 classes.

**Class imbalance**

* Class imbalance proves to be an issue for most classification problems, and object detection is no exception.

**Object Deformation**

* different appearance of the same object
* possible solution: The multi-scaled deformable convolutional neural network uses a new convolution method that has two offsets for image feature generation that are more sensitive to object deformation information. Additionally, the ability to detect objects that have geometrical deformations is improved. ([source](https://link.springer.com/article/10.1186%2Fs13673-020-00219-9))

**Occlusion**
* standard deep learning approaches that combine proposal networks with classification networks do not detect partially
occluded objects robustly. Our experimental results demonstrate that this problem has two causes: 
  1) Proposal networks are more strongly misguided the more context is occupied by the occluders. 
  2) Classification networks do not classify partially occluded objects robustly.
* possible solutions:
  * CompositionalNets for object detection
  * Robust bounding box voting
  * Context-aware CompositionalNets ([source](https://arxiv.org/pdf/2005.11643.pdf))