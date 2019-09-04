The project is configured in the following directory hierarchical structure

![Directory Tree](https://github.com/nikunjlad/Broad-Institute-Mouse-Brain-Mapping/blob/master/asset/dir_tree.png)

## Directory Information

1. bin : Holds binary data generated on the fly during runtime. This data is in .npy files which are ready to be loaded anytime for network training. The data is already preprocessed, scaled, normalized, split into train-valid-test splits and saved after randomizing. Similar operation is performed on the corresponding labels and are one-hot-encoded for network training.

2. data : This directory contains data files. It has multiple sub folders as follows - <br>
<emsp><emsp> * low_res : This directory contains images of low resolution as obtained after downloading the training data