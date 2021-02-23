Welcome to the Cls_Model_Zoo wiki!

Classification
^^^^^^^^^^^^^^^^^

   - Image classification refers to a process in computer vision that can classify an image according to its visual content.
   - For example, an image classification algorithm may be designed to tell if an image contains a human figure or not.
   - While detecting an object is trivial for humans, robust image classification is still a challenge in computer vision applications.


Datasets
------------------

ImageNet
>>>>>>>>>>>>>>>>>>
   1. ImageNet project is inspired by a growing sentiment in the image and vision research field – the need for more data.
   #. ImageNet is an image dataset organized according to the WordNet hierarchy. Each meaningful concept in WordNet, possibly described by multiple words or word phrases, is called a "synonym set" or "synset".
   #. There are more than 100,000 synsets in WordNet, majority of them are nouns (80,000+). Images of each concept are quality-controlled and human-annotated.
   #. ImageNet contains more than 20,000 categories with a typical category, such as "balloon" or "strawberry", consisting of several hundred images.
   #. More than 14 million images have been hand-annotated by the project to indicate what objects are pictured and in at least one million of the images, bounding boxes are also provided.
   #. Since 2010, the ImageNet project runs an annual software contest, the ImageNet Large Scale Visual Recognition Challenge (ILSVRC), where software programs compete to correctly classify and detect objects and scenes.


Models
------------------
The models subpackage contains definitions for the following model architectures for image classification:

      + ResNet
      + EfficientNet
      + MobileNet
      + ShuffleNet
      + VarGNet


Resnet_
>>>>>>>>>>>>>>>>>>

+ ResNet Performance on Imagenet: Paper VS GluonCV VS GluonNAS-Float VS GluonNAS-Quantization

+---------------+--------+--------+-----------------+--------+--------+-----------------+
|               |      Paper      |     GluonCV     | GluonNAS-Float  | GluonNAS-Quanti |
+    Network    +--------+--------+--------+--------+--------+--------+--------+--------+
|               | Top-1  | Top-5  | Top-1  | Top-5  | Top-1  |  Top-5 | Top-1  | Top-5  |
+---------------+--------+--------+--------+--------+--------+--------+--------+--------+
| ResNet V1 18  |   -    |   -    | 70.93% | 89.92% | 72.18% |   -    | 72.10% | 90.43% |
+---------------+--------+--------+--------+--------+--------+--------+--------+--------+
| ResNet V1 34  |   -    |   -    | 74.37% | 91.87% | 74.98% | 92.22% | 75.11% | 92.05% |
+---------------+--------+--------+--------+--------+--------+--------+--------+--------+
| ResNet V1 50  | 75.30% | 92.20% | 77.36% | 93.57% | 77.80% | 93.88% | 77.30% | 93.37% |
+---------------+--------+--------+--------+--------+--------+--------+--------+--------+
| ResNet V1 101 | 76.40% | 92.80% | 78.34% | 94.01% | 79.17% | 94.60% |   -    |   -    |
+---------------+--------+--------+--------+--------+--------+--------+--------+--------+
| ResNet V1 152 | 77.00% | 93.30% | 79.22% | 94.64% | 79.36% | 94.73% |   -    |   -    |
+---------------+--------+--------+--------+--------+--------+--------+--------+--------+



EfficientNet_
>>>>>>>>>>>>>>>>>>

+ EfficientNet Performance on Imagenet: Paper VS GluonNAS-Float VS GluonNAS-Quantization

   1. GluonNAS-Float and GluonNAS train without AutoAugment
   #. Quanti-EfficientNet get rid of SEBlock and Swish
   #. Quanti-EfficientNet B2 train with 240 epoch, the others train with 360 epoch

+--------------------+--------+--------+--------+--------+--------+--------+
|                    |      Paper      | GluonNAS-Float  | GluonNAS-Quanti |
+      Network       +--------+--------+--------+--------+--------+--------+
|                    | Top-1  | Top-5  | Top-1  |  Top-5 | Top-1  | Top-5  |
+--------------------+--------+--------+--------+--------+--------+--------+
| EfficientNet B0    | 76.30% |   -    | 76.50% | 92.92% | 74.95% | 91.97% |
+--------------------+--------+--------+--------+--------+--------+--------+
| EfficientNet B1    | 78.80% |   -    |    -   |   -    | 77.02% | 93.16% |
+--------------------+--------+--------+--------+--------+--------+--------+
| EfficientNet B2    | 79.80% |   -    |    -   |   -    | 77.50% | 93.52% |
+--------------------+--------+--------+--------+--------+--------+--------+



MobileNet
>>>>>>>>>>>>>>>>>>

+ MobileNetV1_ Performance on ImageNet: Paper VS GluonCV VS GluonNAS-Float VS GluonNAS-Quantization

+--------------------+--------+--------+--------+--------+--------+--------+--------+--------+
|                    |      Paper      |     GluonCV     | GluonNAS-Float  | GluonNAS-Quanti |
+      Network       +--------+--------+--------+--------+--------+--------+--------+--------+
|                    | Top-1  | Top-5  | Top-1  | Top-5  | Top-1  |  Top-5 | Top-1  | Top-5  |
+--------------------+--------+--------+--------+--------+--------+--------+--------+--------+
| MobileNet V1 0.25x | 50.60% | 74.20% | 52.91% | 76.94% | 56.69% | 79.40% | 56.61% | 79.50% |
+--------------------+--------+--------+--------+--------+--------+--------+--------+--------+
| MobileNet V1 0.5x  | 63.70% | 84.90% | 65.20% | 86.34% | 66.16% | 86.87% | 66.87% | 87.01% |
+--------------------+--------+--------+--------+--------+--------+--------+--------+--------+
| MobileNet V1 0.75x | 68.40% | 88.20% | 70.25% | 89.49% | 70.98% | 89.85% | 71.20% | 89.86% |
+--------------------+--------+--------+--------+--------+--------+--------+--------+--------+
| MobileNet V1 1.0x  | 70.60% | 89.90% | 73.28% | 91.30% | 73.76% | 91.32% | 73.73% | 91.11% |
+--------------------+--------+--------+--------+--------+--------+--------+--------+--------+


+ MobileNetV2_ Performance on ImageNet: Paper VS GluonCV VS GluonNAS-Float VS GluonNAS-Quantization

+--------------------+--------+--------+--------+--------+--------+--------+--------+--------+
|                    |  Paper(GitHub_) |     GluonCV     | GluonNAS-Float  | GluonNAS-Quanti |
+      Network       +--------+--------+--------+--------+--------+--------+--------+--------+
|                    | Top-1  | Top-5  | Top-1  | Top-5  | Top-1  |  Top-5 | Top-1  | Top-5  |
+--------------------+--------+--------+--------+--------+--------+--------+--------+--------+
| MobileNet V2 0.25x |   -    |   -    | 51.76% | 74.89% | 54.07% | 76.73% | 57.34% | 79.54% |
+--------------------+--------+--------+--------+--------+--------+--------+--------+--------+
| MobileNet V2 0.5x  | 65.4%  | 86.4%  | 64.43% | 85.31% | 66.28% | 86.54% | 66.72% | 86.55% |
+--------------------+--------+--------+--------+--------+--------+--------+--------+--------+
| MobileNet V2 0.75x | 69.8%  | 89.6%  | 69.36% | 88.50% | 70.56% | 89.63% | 70.93% | 89.48% |
+--------------------+--------+--------+--------+--------+--------+--------+--------+--------+
| MobileNet V2 1.0x  | 71.8 % | 91.0%  | 72.04% | 90.57% | 73.57% | 91.28% | 73.61% | 91.32% |
+--------------------+--------+--------+--------+--------+--------+--------+--------+--------+

.. _GitHub: https://github.com/tensorflow/models/tree/master/research/slim/nets/mobilenet



+ MobileNetV2 Hobot Performance on ImageNet: GluonNAS-Float VS GluonNAS-Quantization

+------------------------+--------+--------+--------+--------+
|                        | GluonNAS-Float  | GluonNAS-Quanti |
+         Network        +--------+--------+--------+--------+
|                        | Top-1  |  Top-5 | Top-1  | Top-5  |
+------------------------+--------+--------+--------+--------+
|MobileNet V2 Hobot 0.25x| 56.19% | 78.61% | 57.37% | 79.28% |
+------------------------+--------+--------+--------+--------+
|MobileNet V2 Hobot 0.5x | 65.15% | 85.80% | 66.84% | 86.77% |
+------------------------+--------+--------+--------+--------+
|MobileNet V2 Hobot 0.75x| 69.78% | 89.07% | 70.93% | 89.51% |
+------------------------+--------+--------+--------+--------+
|MobileNet V2 Hobot 1.0x | 72.54% | 90.81% | 73.31% | 90.95% |
+------------------------+--------+--------+--------+--------+



ShuffleNet
>>>>>>>>>>>>>>>>>>

Performance of ShuffleNetV2_ on ImageNet.

+ ShuffleNetV2_ Performance on ImageNet: Paper VS GluonNAS-Float

+-------------------+--------+--------+--------+--------+
|                   |      Paper      | GluonNAS-Float  |
+     Network       +--------+--------+--------+--------+
|                   | Top-1  |  Top-5 | Top-1  | Top-5  |
+-------------------+--------+--------+--------+--------+
|ShuffleNet V2 0.5x | 60.30% |   -    | 62.47% | 83.57% |
+-------------------+--------+--------+--------+--------+
|ShuffleNet V2 1x   | 69.40% |   -    | 70.04% | 89.02% |
+-------------------+--------+--------+--------+--------+
|ShuffleNet V2 1x SE| 70.53% |   -    | 71.45% | 89.96% |
+-------------------+--------+--------+--------+--------+
|ShuffleNet V2 1.5x | 72.60% |   -    | 72.75% | 90.75% |
+-------------------+--------+--------+--------+--------+
|ShuffleNet V2 2x   | 74.90% |   -    | 75.07% | 92.31% |
+-------------------+--------+--------+--------+--------+
|ShuffleNet V2 2x SE| 75.40% |   -    | 76.18% | 92.72% |
+-------------------+--------+--------+--------+--------+


VarGNet_
>>>>>>>>>>>>>>>>>>

Performance of VarGNet V1 on Imagenet.


+ VarGNet V1+: GluonNAS-Float VS GluonNAS-Quantization

+------------------+-----------+---------+-------+--------+--------+
|                  |           | GluonNAS-Float  | GluonNAS-Quanti |
+     Network      + Groupbase +--------+--------+--------+--------+
|                  |           | Top-1  | Top-5  |  Top-1 |  Top-5 |
+------------------+-----------+--------+--------+--------+--------+
|                  |     4     | 64.57% | 85.10% | 65.02% | 85.33% |
+ VarGNet V1+ 0.25x+-----------+--------+--------+--------+--------+
|                  |     8     | 65.44% | 85.77% | 65.61% | 86.01% |
+------------------+-----------+--------+--------+--------+--------+
|                  |     4     | 69.67% | 88.91% | 70.33% | 89.16% |
+ VarGNet V1+ 0.5x +-----------+--------+--------+--------+--------+
|                  |     8     | 70.67% | 89.48% | 70.84% | 89.46% |
+------------------+-----------+--------+--------+--------+--------+
|                  |     4     | 72.36% | 90.59% | 72.56% | 90.84% |
+ VarGNet V1+ 0.75x+-----------+--------+--------+--------+--------+
|                  |     8     | 73.28% | 91.18% | 73.35% | 91.29% |
+------------------+-----------+--------+--------+--------+--------+
|                  |     4     | 74.04% | 91.58% | 74.11% | 91.70% |
+ VarGNet V1+ 1.0x +-----------+--------+--------+--------+--------+
|                  |     8     | 74.87% | 92.02% | 74.90% | 92.04% |
+------------------+-----------+--------+--------+--------+--------+


+ VarGNet V2+: GluonNAS-Float VS GluonNAS-Quantization

+------------------+-----------+--------+--------+--------+--------+
|                  |           | GluonNAS-Float  | GluonNAS-Quanti |
+     Network      + Groupbase +--------+--------+--------+--------+
|                  |           | Top-1  | Top-5  |  Top-1 |  Top-5 |
+------------------+-----------+--------+--------+--------+--------+
|                  |     4     | 60.53% | 81.71% | 61.33% | 82.71% |
+ VarGNet V2+ 0.25x+-----------+--------+--------+--------+--------+
|                  |     8     | 61.74% | 82.97% | 62.46% | 83.29% |
+------------------+-----------+--------+--------+--------+--------+
|                  |     4     | 67.52% | 87.33% | 68.60% | 88.07% |
+ VarGNet V2+ 0.5x +-----------+--------+--------+--------+--------+
|                  |     8     | 68.40% | 87.65% | 68.83% | 88.16% |
+------------------+-----------+--------+--------+--------+--------+
|                  |     4     | 70.97% | 89.59% | 71.84% | 90.26% |
+ VarGNet V2+ 0.75x+-----------+--------+--------+--------+--------+
|                  |     8     | 71.48% | 89.83% | 72.07% | 90.32% |
+------------------+-----------+--------+--------+--------+--------+
|                  |     4     | 73.18% | 91.22% | 73.55% | 91.33% |
+ VarGNet V2+ 1.0x +-----------+--------+--------+--------+--------+
|                  |     8     | 73.76% | 91.20% | 73.76% | 91.49% |
+------------------+-----------+--------+--------+--------+--------+



+ Tiny VarGNet: GluonNAS-Float VS GluonNAS-Quantization

+--------------------+-----------+--------+--------+--------+--------+
|                    |           | GluonNAS-Float  | GluonNAS-Quanti |
+     Network        + Groupbase +--------+--------+--------+--------+
|                    |           | Top-1  | Top-5  |  Top-1 |  Top-5 |
+--------------------+-----------+--------+--------+--------+--------+
|                    |     4     |    -   |    -   |    -   |    -   |
+ Tiny VarGNet 0.5x  +-----------+--------+--------+--------+--------+
|                    |     8     | 65.80% | 86.05% | 66.55% | 86.56% |
+--------------------+-----------+--------+--------+--------+--------+
|                    |     4     | 71.24% | 89.84% | 71.84% | 90.02% |
+ Tiny VarGNet 1.0x  +-----------+--------+--------+--------+--------+
|                    |     8     |    -   |    -   |    -   |    -   |
+--------------------+-----------+--------+--------+--------+--------+


.. _Resnet: https://arxiv.org/pdf/1512.03385.pdf
.. _EfficientNet: https://arxiv.org/pdf/1905.11946v1.pdf
.. _MobileNetV1: https://arxiv.org/pdf/1704.04861.pdf
.. _MobileNetV2: https://arxiv.org/pdf/1801.04381.pdf
.. _ShuffleNetV2: https://arxiv.org/pdf/1807.11164.pdf
.. _VarGNet: https://arxiv.org/pdf/1907.05653.pdf