This is data wrangler class which imputates or changes the data format, type, shape etc, It has various functions which are described as below. <br><br>

1. display_images : This function is used to display images given image list and path

2. create_numpy_data : This function is used to convert data array into numpy format for faster computation

3. change_datatype : This function is used to change the data type to either float32, int64

4. scale_images : This function is used to normalize or scale images based on a factor which is provided.

5. data_reshape : This function is primarily used to make data ready for training by arranging it in (no_of_data, rows, cols, depth) format

6. do_one_hot_encoding : Given categorical labels, perform one hot encoding as in converting them into binary format for training purposes.

7. read_image : This function is used to read an image provided the type in which to read.

8. resize_images : This function is a wrapper function which is used to resize the images which internally calls another function called resize_images_with_aspect_ratio

9. image_resize_with_aspect: This function is used to resize a list of images or single image maintaining the aspect ratio. It also considers the padding and the target shape to be resized into.
