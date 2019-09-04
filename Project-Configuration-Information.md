The project is configured in the following directory hierarchical structure

![Directory Tree](https://github.com/nikunjlad/Broad-Institute-Mouse-Brain-Mapping/blob/master/asset/dir_tree.png)

## Directory Information

1. **bin** : Holds binary data generated on the fly during runtime. This data is in .npy files which are ready to be loaded anytime for network training. The data is already preprocessed, scaled, normalized, split into train-valid-test splits and saved after randomizing. Similar operation is performed on the corresponding labels and are one-hot-encoded for network training.<br>

2. **data** : This directory contains data files. It has multiple sub folders as follows - <br>
<emsp><emsp> 1.  **low_res** : This directory contains images of low resolution as obtained after downloading the training data. They are not stitched or aggregated from anywhere.<br><br>
<emsp><emsp> 2.  **mouse** : contains original data as downloaded from the source URL. Data needs to be aggregated after traversing across directories here.<br><br>
<emsp><emsp> 3.  **extracted** : Good images are encapsulated into a .zip file inside each image folder data. These images are fragmented and kept into separate tile folders based on magnification levels. Stitching them will result into a higher resolution image.<br><br>
<emsp><emsp> 4.  **prestitched** : Having extracted the images from the zip, they are aggregated based on magnification level into a central place for further processing. Prestitched is a directory holding the image tiles of each image pertaining to a particular magnification level. <br><br>
<emsp><emsp> 5.  **stitched** : The image tiles which is aggregated into the prestitched folder is now traversed and the image is stitched so as to get a big image. Imagine a jigsaw puzzle of brain images where we fit the smaller fragments together so as to get a big picture at the end. <br>

3. **docs** : The project related information, rules, guidelines or any other formal information <br>

4. **logs** : Directory to hold logs. Here the logs are generated of each run which are time stamped and indicate point of program failure. <br>

5. **output** : Directory to hold anything output by the code during runtime, this can be plots, models or anything significant to help us infer things post run time execution.

6. **src** : This directory has 3 folders as follows - <br>
<emsp><emsp>1. **configurations** : This folder contains configuration information which acts as user configurable parameters during an end-to-end system development. A config.ini files holds configurable parameters which can be changed based on needs so that the developer need not interfere with the code files for smaller manipulations. It also contains a default config file which shows the default configurations which we should keep in case user does not pass any parameter.<br><br>
<emsp><emsp>2. **main** : This directory contains all the classes and main scripts required for program execution. <br><br>
<emsp><emsp>3. **notebooks** : contains ipython notebooks which are used occasionally for debugging and researching a segment of code or testing any small piece of program before integrating into the bigger pipeline<br>

7. **temp** : Temporary folder to hold temporary files, masks or images generated during runtime which needs to be written to disk during run-time but not necessarily required in future. This folder needs to be cleared time to time in order to avoid disk space consumption.
  