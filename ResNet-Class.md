This class contains the Residual Network architecture which is a type of Convolutional Neural Network. It has various functions the use of which is described below:<br><br>

1. build_resnet_18 : build a 18 layer ResNet Neural Network model

2. build_resnet_34 : build a 34 layer ResNet Neural Network model

3. build_resnet_50 : build a 50 layer ResNet Neural Network model

4. build_resnet_101 : build a 101 layer ResNet Neural Network model

5. build_resnet_152 : build a 152 layer ResNet Neural Network model

6. build : This function is used to build the network architecture considering the filters, strides, convolutional kernels, pool_size information, padding, activations, kernel initializers and other fine grained network configurations

7. _residual_block : This function defines a residual block which consists of a set of layers. This block can be architected in two possible configurations a bottleneck configuration or basic block configuration. By default, a basic block configuration is used.

8. basic_block : The function which handles basic block configuration

9. bottleneck : The function which handles bottleneck configuration

10. _conv_bn_relu : This function defines a convolutional - batch normalization - Relu block architecture. Its just the way in which different layers are arranged.

11. _bn_relu_conv : This function defines a batch normalization - Relu - convolutional block architecture. This is another way in which the architecture is arranged.

12. _get_block : get which block function to be used, bottleneck or basic block

13. _handle_dim_ordering : The function which handles way in which image data is represented. If tensorflow used as backend then (rows, cols, depth) used else (depth, rows, cols) used in case of theano

14. _bn_relu : This function handles adding a BatchNormalization across particular data axis as part of the architecture.

15. _shortcut : The entire concept of ResNet is to skip a section of the layers with a 1x1 convolution so as to maintain information flow in case vanishing gradients occur or gradient explosion problem occurs.

