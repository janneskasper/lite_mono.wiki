# The Lite-Mono depth estimation network
Original Picture           |  Depth Map
:-------------------------:|:-------------------------:
![Kitti Input](https://github.com/janneskasper/lite_mono/blob/main/img/0000000008.jpg)|  ![Lite-Mono Output](https://github.com/janneskasper/lite_mono/blob/main/img/8_original.jpg)

In order to create depth information for images you would normally need stereo cameras or an extra lidar sensor. 
Lite-Mono ([Lite-Mono github](https://github.com/noahzn/Lite-Mono)) is a monocular depth estimation network. This means the network is able to predict depth information per pixel from single images without using additional hardware. Besides from that, instead of using a supervised learning approach Lite-Mono is using self-supervised learning. This has the benefit that not even the training data has to have depth information ground truth. The only thing the dataset needs in order to be trainable on the network is consecutive images (e.g. a video). Ground truth depth data is only needed to evaluate the network after training.

<img src="https://github.com/janneskasper/lite_mono/blob/main/img/overview.png" width="50%" style="float: right"/>

This self-supervised learning characteristic is achieved by using a second network (Pose-Net) for training which is calculating the relative poses between two or more consecutive input images (basically simulating stereo vision). So instead of comparing the output from Lite-Mono with some depth ground truth information the loss is caluclated by comparing the prediction of the Lite-Mono network with the output of the Pose-Net network. 

# Enhancing and researching the ability of Lite-Mono to generalise to new scenes
The authors of the paper ([Lite-Mono paper](https://arxiv.org/pdf/2211.13202.pdf)) trained and evaluated their network with the Kitti dataset ([Kitti-dataset website](https://www.cvlibs.net/datasets/kitti/)) which is using around 40.000 images of a driving car POV. It includes stereo images for training (only one side used per training step) and depth ground truth for evalutation of the network performance. The problem with that is that the network is only learning from similar scenes. Even tho the sorroundings change slightly the scene always includes a similar road ahead, something on the side of the road and the sky. Therefor we were curious about how well the generalization of the network is to other scenes and unseen data and what we could do to improve it. We tried 2 options out of a wide variety of possible starting points: we swaped the CDC (Consecutive Dilated Convolution) blocks with neighborhood attention blocks and we replaced parts of the Kitti dataset with self recorded other scenes.

First we estimated depth using the original model trained on the whole Kitti dataset on an unseen image from an unfamiliar scene. This went quite bad and one could say that it was just guessing. This is not that surprising because the network does not know the features in the scene and therefor can't know how big they should be. We took this as a starting point and tried to improve the generlization of the model while maintaining accuracy in the original Kitti scenes. 

## Modifying the Kitti dataset with custom scenes

Since Lite-Mono is a self-supervised learning network we can use normal videos taken by any camera as training data. There should be consistent movement between the images so the Pose-Net can do its job.

The Kitti dataset is providing us with a lot of informations (40.000 training and 4.500 validation images with ground truth) ordered in a specific structure. We analysed the structure and wrote Python scripts to include our custom data into Kitti dataset.

### Kitti dataset file format

The training script for Lite-Mono uses training split files. These files specify which input files should be used for training. In order to include data in to Kitti we have extract images from the taken videos and order them like the Kitti data. Additionally we have to produce the split file to speciy which files should be used for training. The translation from split file content to real location of the files can be explained with an example:

**Entry/Row split file**:\
`2011_10_03/2011_10_03_drive_0042_sync 1035 l`\
**Translates to full file path**:\
`2011_10_03/2011_10_03_drive_0042_sync/image_02/data/0000001035.jpg`\

Where:
- **Folder name**: "2011_10_03/2011_10_03_drive_0042_sync"
    - 2011_10_03 -> optional sub-directoy
    - 2011_10_03_drive_0042_sync -> scene name
- **Frame id**: "1035" (where the complete filename is the frame id filled up zeros to 10 digits plus the file extension)
- **Stereo camera side option**: "l"
    - l -> 0 (greyscale left)
    - r -> 1 (greyscale right)
    - l -> 2 (color left)
    - r -> 3 (color right)\
    -> gets combined with **image_0** + **{option}** for the file path

Another important step when creating the split file is to remove the first *x* and last *x* frame ids from every scene (e.g. available frame in scene 0-100 -> for *x=1* avaiable frames in split file: 1-99). We need to do this because the Pose-Net uses the prior and following frames for every training step (e.g. current frame id 50 -> used frames: 49,50,51 for *x=1*). This can vary depending on how the Pose-Net training is configured.

With this knowledge we wrote two Python scripts. One to load the custom videos, extract every *x-th* frame, store them in the Kitti dataset file structure and creating the split file. The other one can remove a given number of random scenes from a split file. This is used to make sure the dataset stays approximatly the same size after adding the custom data.

## Implenting CDC blocks and including them in Lite-Mono network

# Results

In the following table we show the example results from the original model and the 2 options. 

|              | Kitti Dataset      | Close to Kitti Example             | Alternative Example  |
|:------------:|:------------------:|:-------------------------:|:-------------:|
|Input |<img src="https://github.com/janneskasper/lite_mono/blob/main/img/0000000008.jpg" width="100%"/>| <img src="https://github.com/janneskasper/lite_mono/blob/main/img/0000000046.jpg" width="50%"/>| <img src="https://github.com/janneskasper/lite_mono/blob/main/img/0000000076.jpg" width="50%"/>|
|Original model with Kitti |<img src="https://github.com/janneskasper/lite_mono/blob/main/img/8_original.jpg" width="100%"/>| <img src="https://github.com/janneskasper/lite_mono/blob/main/img/46_original.jpg" width="50%"/>| <img src="https://github.com/janneskasper/lite_mono/blob/main/img/76_original.jpg" width="50%"/>|
|Original model with modified Kitti |<img src="https://github.com/janneskasper/lite_mono/blob/main/img/8_custom.jpg" width="100%"/>| <img src="https://github.com/janneskasper/lite_mono/blob/main/img/46_custom.jpg" width="50%"/>| <img src="https://github.com/janneskasper/lite_mono/blob/main/img/76_custom.jpg" width="50%"/>|
|NAT model with Kitti |<img src="https://github.com/janneskasper/lite_mono/blob/main/img/Jannes1nat_disp.jpeg" width="100%"/>| <img src="https://github.com/janneskasper/lite_mono/blob/main/img/Jannes2nat_disp.jpeg" width="50%"/>| <img src="https://github.com/janneskasper/lite_mono/blob/main/img/Jannes3nat_disp.jpeg" width="50%"/>|

# Future work

We have shown that replacing a part of the Kitti dataset with other scenes can improve the performance on different scenes without losing performance on the original Kitti scenes. A very interesting question for future research is how many different scenes the network can learn while maintaining decent accuracy until the data gets too complex for the model. Meaning the model is underfitting the data because it dosent have enough parameters to explain all the different scenes in detail. For this research one would need a lot of data for every scene to learn and additionally one needs the ground truth information to evaluate the precision on each scene.