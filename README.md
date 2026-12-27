# Class Activation Maps in PyTorch

Visualize which regions influenced a ResNet-18 prediction. These 2019 notebooks adapt [the original CAM implementation](https://github.com/metalbubble/CAM).

Open [My_CAM.ipynb](jupyter%20notebook/My_CAM.ipynb) in Jupyter from the [notebook folder](jupyter%20notebook/). Run the cells with the included weights and sample images, then inspect `results/`.

The examples use older PyTorch APIs and OpenCV desktop windows. [Training](jupyter%20notebook/resnet_train%28transfer_learning%29.ipynb) requires separate data and edits to the dataset paths, split sizes and final save cell.

[2019 snapshots](archive/README.md) · Griffin, Holub and Perona, [The Caltech 256](http://www.vision.caltech.edu/Image_Datasets/Caltech256/), Caltech Technical Report.
