# CIFAR10: SGD with data augmentation

* The results aren't that promising


* Note: Training curves are quite smooth for this one.

| **Sigma** | **Clip Norm** | **Plateau@** | **Accuracy Train** | **Accuracy: Val** | **Epsilon/Privacy budget** | **Comments** |
|-----------|---------------|--------------|--------------------|-------------------|----------------------------|--------------|
| 0.1 | 0.1 | no | 65.4 | 64.96 | 7.09E+04 |  |
| 0.1 | 0.2 | no | 77.23 | 73.57 | 7.09E+04 |  |
| 0.1 | 0.3 | no | 84.71 | 76.69 | 7.09E+04 |  |
| 0.1 | 0.5 | no | 94.02 | 77.07 | 7.09E+04 |  |
| 0.2 | 0.1 | no | 64.88 | 64.89 | 1661 |  |
| 0.2 | 0.2 | no | 76.93 | 73.15 | 1661 |  |
| 0.2 | 0.3 | no | 84.63 | 76.63 | 1661 |  |
| 0.2 | 0.5 | 96 | 89.33 | 75.38 | 1599 |  |
| 0.5 | 0.1 | no | 65.78 | 65.95 | 66.17 |  |
| 0.5 | 0.2 | no | 74.67 | 71.12 | 66.17 |  |
| 0.5 | 0.3 | 88 | 73.36 | 69.79 | 61.44 |  |
| 0.5 | 0.5 | 50 | 66.66 | 66.27 | 44.03 |  |
| 1 | 0.1 | no | 64.8 | 64.81 | 10.23 |  |
| 1 | 0.2 | 65 | 60.65 | 61 | 8.032 |  |
| 1 | 0.3 | 42 | 54.24 | 55.12 | 6.343 |  |
| 1 | 0.5 | 27 | 41.12 | 43.25 | 5.047 |  |
| 1.5 | 0.1 | no | 58.18 | 57.78 | 5.187 |  |
| 1.5 | 0.2 | 48 | 48.96 | 51.13 | 3.457 |  |
| 1.5 | 0.3 | 27 | 40.98 | 42.46 | 2.54 |  |
| 1.5 | 0.5 | 24 | 23.9 | 25.84 | 2.387 |  |

* Plot: Training accuracy

  [cifar_10_sgd_data_augment_Accuracy_train](uploads/65b9aa8fe84459237b7a95c2ee57a41a/cifar_10_sgd_data_augment_Accuracy_train.svg)
* Plot: Testing accuracy

  [cifar_10_sgd_data_augment_Accuracy_test](uploads/abf77e80b42cdceddd69d3681b2b761f/cifar_10_sgd_data_augment_Accuracy_test.svg)