Welcome to the lite_mono wiki!

# Kitti dataset file format
Example:\
Specified in split.txt: `2011_10_03/2011_10_03_drive_0042_sync 1035 l`\
Full path: `2011_10_03/2011_10_03_drive_0042_sync/image_02/data/0000001035.jpg`
- **Folder name**: 2011_10_03/2011_10_03_drive_0042_sync
- **Frame id**: 1035 (where the complete filename is 0000001035.jpg)
- **Which camera frame** (left or right): l -> 2, r -> 3 (color), l -> 0, r -> 1 (greyscale)
   * get combined with "image_0{l}" for path