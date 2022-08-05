## Introduction to SOD
**Salient Object Detection aims at accurately and uniformly detecting objects that grab human attention in images**

It has many applications in segmentation : SOD algorithms always return a black & white mask that is very useful to segment the image.

Here are the most known & most used methods (by June 2022) :
- R²Net
- U²-Net
- BASNet
- EGNet
- **SCRN** (used by my algorithm)
- PoolNet
- DHSNet

These methods can be found in those benchmarking analysis papers : 
- [Benchmarking Deep Models for Salient Object Detection][link1]
- [Salient Objects in Clutter][link2]

[link1]: https://arxiv.org/abs/2202.02925
[link2]: https://arxiv.org/abs/2105.03053v1

## Why did I choose SCRN ?

In terms of accuracy of the result and speed of execution, SCRN was the best trade-off. 

All of those algorithms were trained on a variety of images, not only on guns images. So it is obviously not perfect and mistakes can happen. But, as they are Salient Object Detector, if the picture is good enough (with as few surrounding objects as possible), the gun will be well detected.
