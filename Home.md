# Enhancing and researching the ability of lite mono to generalise to new scenes

In order to create depth information for images you would normally need stereo cameras or an extra lidar sensor. 
Lite mono is a monocular depth estimation network which means it is able to predict depth information from single images without using additional hardware. Besides from that the learning method is self-supervised instead of supervised. That results in the benefit that not even the training data has to have depth information ground truth. The only thing the dataset needs in order to be trained on the network is consecutive images (e.g. a video).

This self-supervised learning characteristic is achieved by using a second network for training which is calculating the relative poses between the given input images (its simulating stereo vision). So instead of comparing the output from lite mono with some depth ground truth the loss is caluclated by comparing the output with the output of the pose net network. 
![](https://github.com/janneskasper/lite_mono/blob/main/img/overview.png)
<img src="https://github.com/janneskasper/lite_mono/blob/main/img/overview.png" width="300">


# Kitti dataset file format
Example:\
Specified in split.txt: `2011_10_03/2011_10_03_drive_0042_sync 1035 l`\
Full path: `2011_10_03/2011_10_03_drive_0042_sync/image_02/data/0000001035.jpg`
- **Folder name**: 2011_10_03/2011_10_03_drive_0042_sync
- **Frame id**: 1035 (where the complete filename is 0000001035.jpg)
- **Which camera frame** (left or right): l -> 2, r -> 3 (color), l -> 0, r -> 1 (greyscale)
   * get combined with "image_0{l}" for path
- First and last image are removed from the split due to usage of index -1,0,1 of images during training