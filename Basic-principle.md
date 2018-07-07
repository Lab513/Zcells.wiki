# Z-pixels and signatures
We define z-pixels as the pixel intensity of a certain pixel throughout all frames in one Z-stack. We noted that, depending on the object being observed, the "signature" of that z-pixel would differ. The basic idea is that by manually labelling z-pixels in z-stacks and then feeding those training sets into machine learning classifiers, we are able to then predict labelling of other datasets for image segmentation purposes.

![](https://github.com/Lab513/Zcells/blob/gh-wiki/img/Figure1.jpg)

# Preprocessing and Principal component analysis
Once manually or semi-automatically labelled training sets have been generated, data can be extracted and formatted for training.

Before formatting, we introduced the possibility for preprocessing image functions to be performed on the frames in the Z-stacks: this allows for the incorporation via various possible operations of information on the neighborhood of each Z-pixel. This step multiplies the number of elements per z-pixel by however many preprocessing steps are being performed. This might cause memory issues. We advise [downsampling for PCA estimation](https://github.com/Lab513/Zcells/wiki/Training-set-GUI#feature-extraction).

![Example of preprocessing operations](https://github.com/Lab513/Zcells/blob/gh-wiki/img/preprocessing_ex.png)

[Principal component analysis](https://en.wikipedia.org/wiki/Principal_component_analysis) is then performed on the extracted data to reduce dimensionality. The user specifies a number of principal components to keep, which makes it possible to keep a large percentage of the information in the datasets while drastically reducing the number of components per observation. This is a common procedure in hyperspectral image analysis, which inspired this approach to microscopy images, to circumvent the [curse of dimensionality](https://en.wikipedia.org/wiki/Curse_of_dimensionality). There are a number of other ways to go about it but this is probably the easiest one to implement and use. An axis of improvement would definitely be to look into other feature extraction techniques.

![Example of classes clustering on our datasets with only the first 3 PC](https://github.com/Lab513/Zcells/blob/gh-wiki/img/PCAdisplay2.png)

# Training

# Prediction

# Segmentation