# Adversarial Attacks on FMNIST and MNIST | LINF, L2PGD and CW
| Dataset | linf | l2pgd | cw |
|---------|------|-------|----|
| FMNIST | Increasing epsilon changes the starting point of the success <br>rate but all end up saturating at 100% around the same epsilon. <br>Except when the<br>eps=1.5 and cn=1.0 | For very high eps and cn, the model never<br>reaches a 100% accuracy | For High eps and cn, we see <br>a model approaching a 100% success rate near 10000th <br>step but <br>doesn't actually reach there |
| MNIST | Achieves a success rate of 100% around eps=0.3 | For higher eps values like 1.0 and 1.5, clip_norm affects the curve and thus the value at which success rate of 100% is achieved | More steep success rates as <br>compared to FMNIST considering <br>they are both using the same <br>model architecture for training. <br>It's only when eps=1.5 and cn=1.0 <br>that it took the roughly 4k steps <br>to reach 100% success rate but otherwise it always achieved <br>that before 1000th step |

# CIFAR10 with Adam

* Adam in general does improve the privacy budget as compared to SGD, specially true for a higher learning rate like 2.0 but still for lower sigma and clip norm the privacy budget is >10 so not really of much use for us.
* Data augmentation in itself didn't turn out to be of that much help

## Proposed future steps and ideas

1. Attack selected CIFAR10 trained models (I think the models that did have a privacy budget <=10) with all the 3 methods.
2. _Idea:_ Madry's training paradigm is the idea of training a model with adversarial examples. I'm not sure if it would really help us but the paper and experimentation methods seemed relevant. \[[Paper Link](https://arxiv.org/pdf/1706.06083.pdf)\]