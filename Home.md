# The Lite-Mono depth estimation network
Original Picture           |  Depth Map
:-------------------------:|:-------------------------:
![](https://github.com/janneskasper/lite_mono/blob/main/img/0000000008.jpg)|  ![](https://github.com/janneskasper/lite_mono/blob/main/img/8_original.jpg)

In order to create depth information for images you would normally need stereo cameras or an extra lidar sensor. 
Lite-Mono ([Lite-Mono github](https://github.com/noahzn/Lite-Mono)) is a monocular depth estimation network. This means the network is able to predict depth information per pixel from single images without using additional hardware. Besides from that, the learning method is self-supervised instead of supervised. This has the benefit that not even the training data has to have depth information ground truth. The only thing the dataset needs in order to be trainable on the network is consecutive images (e.g. a video).

<img src="https://github.com/janneskasper/lite_mono/blob/main/img/overview.png" width="50%" style="float: right"/>

This self-supervised learning characteristic is achieved by using a second network (Pose-Net) for training which is calculating the relative poses between 3 consecutive input images (it is basically simulating stereo vision). So instead of comparing the output from Lite-Mono with some depth ground truth information the loss is caluclated by comparing the prediction of the Lite-Mono network with the output of the Pose-Net network. 

# Enhancing and researching the ability of Lite-Mono to generalise to new scenes
The authors of the paper ([Lite-Mono paper](https://arxiv.org/pdf/2211.13202.pdf)) trained and evaluated their network on the Kitti dataset ([Kitti-dataset website](https://www.cvlibs.net/datasets/kitti/)) which is using around 40.000 images of a driving car POV. It includes images from both stereo vision sides and depth ground truth for evalutation of the network performance. The problem with that is that the network is only learning from similar scenes. Even tho the sorroundings might change the scene alsways includes a road ahead, something on the side of the road and sky. Therefor we were curious about how the generalization of the network is to other scenes and unseen data and what we could do to improve that. We tried 2 options out of a wide variety of possible starting points: we swaped the CDC (Consecutive Dilated Convolution) blocks with neighborhood attention blocks and we swaped out parts of the Kitti dataset with other scenes.

## Modifying the Kitti dataset with custom scenes

## Implenting CDC blocks and including them in Lite-Mono network

# Results

|              | Kitti Dataset      | Close Example             | Alternative Example  |
|:------------:|:------------------:|:-------------------------:|:-------------:|
|Input |<img src="https://github.com/janneskasper/lite_mono/blob/main/img/0000000008.jpg" width="100%"/>| <img src="https://github.com/janneskasper/lite_mono/blob/main/img/0000000046.jpg" width="50%"/>| <img src="https://github.com/janneskasper/lite_mono/blob/main/img/0000000076.jpg" width="50%"/>|

# Kitti dataset file format
Example:\
Specified in split.txt: `2011_10_03/2011_10_03_drive_0042_sync 1035 l`\
Full path: `2011_10_03/2011_10_03_drive_0042_sync/image_02/data/0000001035.jpg`
- **Folder name**: 2011_10_03/2011_10_03_drive_0042_sync
- **Frame id**: 1035 (where the complete filename is 0000001035.jpg)
- **Which camera frame** (left or right): l -> 2, r -> 3 (color), l -> 0, r -> 1 (greyscale)
   * get combined with "image_0{l}" for path
- First and last image are removed from the split due to usage of index -1,0,1 of images during training