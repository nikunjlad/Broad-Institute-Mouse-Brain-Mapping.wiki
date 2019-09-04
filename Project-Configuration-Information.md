The project is configured in the following directory hierarchical structure

![Directory Tree](https://github.com/nikunjlad/Broad-Institute-Mouse-Brain-Mapping/blob/master/asset/dir_tree.png)

## Directory Information

1. **bin** : Holds binary data generated on the fly during runtime. This data is in .npy files which are ready to be loaded anytime for network training. The data is already preprocessed, scaled, normalized, split into train-valid-test splits and saved after randomizing. Similar operation is performed on the corresponding labels and are one-hot-encoded for network training.

2. data : This directory contains data files. It has multiple sub folders as follows - <br>
<emsp><emsp> 1.  low_res : This directory contains images of low resolution as obtained after downloading the training data. They are not stitched or aggregated from anywhere. <br>
<emsp><emsp> 2.  mouse : contains original data as downloaded from the source URL. Data needs to be aggregated after traversing across directories here.<br>
<emsp><emsp> 3.  extracted : Good images are encapsulated into a .zip file inside each image folder data. These images are fragmented and kept into separate tile folders based on magnification levels. Stitching them will result into a higher resolution image.<br>
<emsp><emsp> 4.  prestitched : Having extracted the images from the zip, they are aggregated based on magnification level into a central place for further processing. Prestitched is a directory holding the image tiles of each image pertaining to a particular magnification level. <br>
<emsp><emsp> 5.  stitched : 