# Contributing members: Group 1
- Pascal Benschop
    - Student ID: 5052270
    - E-Mail: p.benschop@student.tudelft.nl
    - Contribution: CDC replacement and NAT research
- Jannes Kasper
    - Student ID: 5847281
    - E-Mail: j.kasper@student.tudelft.nl
    - Contribution: Custom Kitti dataset and scene research

# Table of Contents
1. [The Lite-Mono depth estimation network](#the-lite-mono-depth-estimation-network)
2. [Enhancing and researching the ability of Lite-Mono to generalize to new scenes](#Enhancing-and-researching-the-ability-of-Lite-Mono-to-generalize-to-new-scenes)
3. [Modifying the Kitti dataset with custom scenes](Modifying-the-Kitti-dataset-with-custom-scenes)
4. [Replacing CDC with DiNAT](Replacing-CDC-with-DiNAT)
5. [Test Results](Test-Results)
6. [Future Work](Future-work)

# The Lite-Mono depth estimation network
Original Picture           |  Depth Map
:-------------------------:|:-------------------------:
![Kitti Input](https://github.com/janneskasper/lite_mono/blob/main/img/0000000008.jpg)|  ![Lite-Mono Output](https://github.com/janneskasper/lite_mono/blob/main/img/8_original.jpg)

Depth information can be a valuable addition to many computer vision problems. In order to measure depth and connect these measurements to images you would normally need stereo cameras or an extra lidar sensor. 
In contrast to the conventional methods for measuring depth, Lite-Mono ([Lite-Mono github](https://github.com/noahzn/Lite-Mono)) is a monocular depth estimation network. This means the network is able to predict depth per pixel from a single input image without using additional hardware. Additionally, instead of using a supervised learning approach, Lite-Mono is using self-supervised learning. This has the benefit that no depth ground truth is needed during training. The only thing the dataset needs in order to be trainable on the network is consecutive images (e.g. a video). Ground truth depth data is only needed to evaluate the network after training.

<img src="https://github.com/janneskasper/lite_mono/blob/main/img/overview.png" width="50%" style="float: right"/>

This self-supervised learning characteristic is achieved by using a second network (Pose-Net) for training. This network is calculating the relative poses between two or more consecutive input images (basically simulating stereo vision). So instead of comparing the output from Lite-Mono with some depth ground truth, the loss is calculated by comparing the prediction of the Lite-Mono network with the output of the Pose-Net network. 

# Enhancing and researching the ability of Lite-Mono to generalize to new scenes
The authors of the paper ([Lite-Mono paper](https://arxiv.org/pdf/2211.13202.pdf)) trained and evaluated their network with the Kitti dataset ([Kitti-dataset website](https://www.cvlibs.net/datasets/kitti/)) which is using around 40.000 images of a driving car POV. It includes stereo images for training (only one side used per training step) and depth ground truth for evaluation of the network performance.
A small problem we noticed with the dataset is that the network is only learning from similar scenes. Even tho the surroundings change slightly the scene always includes a road ahead, something on the side of the road and the sky. Therefor we were curious about how well the generalization of the network is to other scenes and what we could do improve it. One could argue that the ability of a depth estimation network to estimate depth over different scenes is actual depth estimation. Where being only able to estimate depth in one scene and some variations of it is more like memorizing the scenes characteristics. We tried implement two options out of a wide variety of possible starting points: we swapped the CDC (Consecutive Dilated Convolution) blocks with neighborhood attention blocks and we replaced parts of the Kitti dataset with self recorded other scenes.

To get a baseline for our studies we estimated depth using the normal Lite-Mono model trained on the Kitti dataset on an unseen image from an unfamiliar scene. The results were pretty underwhelming compared to the performance on the Kitti images. The network was basically just guessing. This is not very surprising since the network does not know the features in the scene and therefor can not know how big they should be. From this point on we tried to improve the generalization of the model while maintaining similar accuracy in the original Kitti scenes. 

## Modifying the Kitti dataset with custom scenes

Since Lite-Mono is a self-supervised learning network we can use normal videos taken by any camera as training data. There should be consistent movement between the images so the Pose-Net can predict relativ poses.

The Kitti dataset is providing us with a lot of informations (40.000 training and 4.500 validation images with ground truth) ordered in a specific structure. We analysed the structure and wrote Python scripts to include our custom data into the Kitti dataset.

### Kitti dataset file format

The training script for Lite-Mono uses training split files. These files specify which input files should be used for training and validation. In order to include data in to Kitti we have to extract images from our videos and structure them like the Kitti data. Additionally we have to produce the split file to specify which files should be used for training and validation. The translation from split file data to real location of the files can be explained with an example:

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

With this knowledge we wrote two Python scripts. One ([add_custom_data.py](https://github.com/janneskasper/lite_mono/blob/main/datasets/add_custom_data.py)) to load the custom videos, extract every *x-th* frame, store them in the Kitti dataset file structure and creating the split files for validation and training. The other one ([edit_data_split.py](https://github.com/janneskasper/lite_mono/blob/main/datasets/edit_data_split.py)) can remove a given number of random scenes from a split file. This is used to make sure the dataset stays approximatly the same size after adding the custom data.

We took our videos with a standard smartphone camera in 60 FPS and extracted every 3rd image to use in the custom dataset. All taken videos together provide 13 new scenes and a total of 3000 train and 800 validation images.  

## Replacing CDC with DiNAT
We also wanted to investigate the influence of consecutive dilated convolution. In theory, for us to prove that it is useful, we could have simply replaced the dilated convolution layers with normal convolution layers and see the performance drop. This result is however expected and not interesting, instead we replace the Consecutive Dilated Convolution (CDC) modules with modules from the [Dilated Neighborhood Attention Transformer](https://arxiv.org/abs/2209.15001) (DiNAT). 

#### Consecutive Dilated Convolution
Dilated convolutions extract multi-scale local features, in other words, when appplying convolutions with different receptive fields, one can extract different features. Without dilation the kernels would increase in size and require more computation, slowing the network down. The authors of lite-mono have chosen for consecutive dilated convolution since they believe that it is better for adequate multi-scale contexts aggregation.

#### Dilated Neighborhood Attention Transformer
Convolutional Neural Networks downsample inputs gradually as they pass through the model and construct hierarchical feature maps, while transformers have a fixed dimensionality and as a result downsample inputs aggressively from the beginning to alleviate the quadratic cost of self attention. To replicate the behavior of CNNs hierarchical vision transformers have emerged, these downsample less aggressive initially. However, the quadratic cost of applying self attention would make these intractable for higher resolution images. Therefore, hierarchical transformers employ local attention mechanisms. An example of this is applying self attention on a (non-overlapping) window ([Swin](https://arxiv.org/pdf/2103.14030.pdf)), increasing the efficiency dramatically. Then, the [Neighborhood Attention Transformer](https://arxiv.org/pdf/2204.07143.pdf) was introduced, with a simple sliding-window based attention. Neighborhood attention is a pixel-wise operation localizing self attention to the nearest neighboring pixels, it reduces the cost of self attention and introduces local inductive biases, similar to that of convolutions. While pixel-wise operations are typically slow, [NATTEN](https://github.com/SHI-Labs/NATTEN), an efficient low-level implementation, allows the neighborhood attention transformer to run as fast as competitors. 

The dilated neighborhood attention transformer is an extension that dilates neighborhoods into larger sparse regions. It has multiple advantages such as: being able to capture more global context, allowing the receptive field to grow exponentionally instead of linearly and it comes at no additional computational cost. This makes it the most suitable alternative to dilated convolutions in our opinion.

### Experiments
For all experiments performed, the batch size was set at 8 instead of 16 (which lite-mono uses) because of VRAM limitations. All data is acquired from testing the models, which are saved after every epoch, using the [evaluate_depth.py](https://github.com/janneskasper/lite_mono/blob/main/evaluate_depth.py) script.

#### Comparing Modules
For the first experiment we wanted to research what kind of module would be the best to replace dilated convolution. The layer that lite-mono uses is displayed in the next figure, compared with the DiNAT layer. The module from lite-mono has additional linear layers (1×1 point-wise) and a non-linear activation function (GELU). Since we wanted to test whether these had any influence we tried to combine the DiNAT module with these extra layers. We also tested this combined module in two different ways: for the first combination we used layernorm and for the second combination we used batchnorm.

Dilated Convolution           |  Dilated Neighborhood Attention | Combination
:-------------------------:|:-------------------------:|:-------------------------:
<img src="https://github.com/janneskasper/lite_mono/blob/main/img/CDC_Module.png" width="60%"/>|  <img src="https://github.com/janneskasper/lite_mono/blob/main/img/NAT_module.png" width="100%"/> | <img src="https://github.com/janneskasper/lite_mono/blob/main/img/NAT+Linear_Module.png" width="75%"/>


For the 4 different layers we trained the model for 10 epochs. We decided to decrease the learning rate faster to reach a higher performance. Normally after 10 epochs the learning rate would be 0.000078, while now it went down to 0.000029.

<img src="https://github.com/janneskasper/lite_mono/blob/main/img/ModulesTestedOver10Epochs.png" width="100%"/>

From these results we can see that DiNAT without additional linear layers could outperform dilated convolution, or at least it could be trained faster.

#### Comparing Normalization
Since we were not sure what kind of normalization would best fit the DiNAT module, we decided to train the module with batch norm, layer norm and group norm for 5 epochs and see which model performed best. The results for this experiment can be seen in the graph below.

<img src="https://github.com/janneskasper/lite_mono/blob/main/img/NormalizationComparedOver5Epochs.png" width="100%"/>

From this graph we can see that the DiNAT module with layer normalization, as expected, performs the best. The [dilated neighborhood attention transformer architecture](https://github.com/SHI-Labs/Neighborhood-Attention-Transformer) also uses layer normalization.

#### Comparing DiNAT to DConv
For the last experiment we trained the model over 50 epochs with DiNAT modules instead of CDC modules. The scores were substantially lower than the original model, therefore we decided to also train the default model over 50 epochs with the batch size at 8. The results can be seen in the graph below, the scores of the original model are added as a straight line since these only show the results of the best model from lite-mono.

<img src="https://github.com/janneskasper/lite_mono/blob/main/img/NATvsDConvOver50Epochs.png" width="100%"/>

Finally we can say that dilated neighborhood attention achieves similar scores to dilated convolution with a batch size at 8. We do not know how the model would perform with a batch size of 16, however we estimate it to still be worse than lite-mono's model. DiNAT uses layer normalization, which is unaffected by batch size, while batch normalization (used by lite-mono) is.


# Test Results

In the following table we show the example results from the original model (from now on "model 1), the model trained on our custom dataset (from now on "model 2") and the neighborhood attention trained on the Kitti dataset (from now on "model 3"). We chose to test our models in 3 different scenes. One is from the original Kitti dataset (from now on "scene 1"), the other one is close to the Kitti dataset (from now on "scene 2") and one completely different scene from some stairs in our custom dataset addition (from now on "scene 3").

|              | Kitti Dataset      | Close to Kitti Example             | Alternative Example  |
|:------------:|:------------------:|:-------------------------:|:-------------:|
|Input |<img src="https://github.com/janneskasper/lite_mono/blob/main/img/0000000008.jpg" width="100%"/>| <img src="https://github.com/janneskasper/lite_mono/blob/main/img/0000000046.jpg" width="50%"/>| <img src="https://github.com/janneskasper/lite_mono/blob/main/img/0000000076.jpg" width="50%"/>|
|Original model with Kitti |<img src="https://github.com/janneskasper/lite_mono/blob/main/img/8_original.jpg" width="100%"/>| <img src="https://github.com/janneskasper/lite_mono/blob/main/img/46_original.jpg" width="50%"/>| <img src="https://github.com/janneskasper/lite_mono/blob/main/img/76_original.jpg" width="50%"/>|
|Original model with modified Kitti |<img src="https://github.com/janneskasper/lite_mono/blob/main/img/8_custom.jpg" width="100%"/>| <img src="https://github.com/janneskasper/lite_mono/blob/main/img/46_custom.jpg" width="50%"/>| <img src="https://github.com/janneskasper/lite_mono/blob/main/img/76_custom.jpg" width="50%"/>|
|NAT model with Kitti |<img src="https://github.com/janneskasper/lite_mono/blob/main/img/Jannes1nat_disp.jpeg" width="100%"/>| <img src="https://github.com/janneskasper/lite_mono/blob/main/img/Jannes2nat_disp.jpeg" width="50%"/>| <img src="https://github.com/janneskasper/lite_mono/blob/main/img/Jannes3nat_disp.jpeg" width="50%"/>|

Model 1 performed surprisingly well on scene 2 which means that the generalization is not as bad as suspected. It even detects the stairs in scene 3 to some extend. But one can see that the door and everything around the stairs in scene 3 are not very well estimated by model 1. Model 2 on the other hand detects more details in the background of scene 2 and additionally understands the depth of the door in scene 3. We expected model 2 to be better in scene 2 and 3 because it has seen these scenes during training. But the effect is significant given that there were only around 50 - 100 images used for scene 3 which is not a lot compared to the 40.000 images of Kitti.

Since we have depth data from the Kitti dataset we ran some evaluation in order to check if we lost accuracy on the original Kitti scenes.

|     |   abs_rel |   sq_rel |     rmse | rmse_log |       a1 |       a2 |       a3 | 
|:----:|:--------:|:---------:|:-------:|:-------:|:-------:|:-------:|:-------:|
| Model 1 | 0.125  |   0.972  |   5.049  |   0.205  |   0.856  |   0.951  |   0.978  |
| Model 2 |  0.128  |  0.963  |   5.011  |   0.206  |   0.852  |   0.950  |   0.977  |
| Downloaded Weights |   0.107 |   0.764  |   4.559  |   0.183  |   0.886  |   0.963  |   0.983  |

As we can see in the table above our custom trained model did not lose accuracy compared to the "Original Model". If we compare our performance to "Downloaded Weights" (provided by the authors) our trained models perform a little worse due to the training with a smaller batch size. 

Since we wanted to research whether the adding new data can help generalizing to new scenes while maintaining accuracy in the original scene we can say this part of our project was successful.

# Future work

We have shown that replacing a part of the Kitti dataset with other scenes can improve the performance on different scenes without losing performance on the original Kitti scenes. A very interesting question for future research is how many different scenes the network can learn while maintaining decent accuracy until the data gets too complex for the model. Meaning the model is underfitting the data because it dosen't have enough parameters to explain all the different scenes in detail. For this research one would need a lot of data for every scene to learn and additionally one needs the ground truth information to evaluate the precision on each scene.

We have also looked at how dilated convolution could be replaced with dilated neighborhood attention, it might be interesting to test the model's performance when a batch size of 16 is used. Another point of interest is to see how the model with DiNAT modules generalizes on a different dataset compared to the model with CDC modules.
