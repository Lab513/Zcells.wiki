We describe the basic steps to follow in the `training_script.m` and `prediction_script.m` Matlab scripts. You can use the training sets and stacks from out [Zenodo archive](https://zenodo.org/record/1307781) for testing purposes, or you can use [your own Z-stacks](https://github.com/Lab513/Zcells/wiki/Z-stacks).

# Z-pixels and signatures
We define z-pixels as the pixel intensity of a certain pixel throughout all frames in one Z-stack. We noted that, depending on the object being observed, the "signature" of that z-pixel would differ. The basic idea is that by manually labelling z-pixels in z-stacks and then feeding those training sets into machine learning classifiers, we are able to then predict labelling of other datasets for image segmentation purposes.

Therefore the first step for the user will be to design [training sets](https://github.com/Lab513/Zcells/wiki/Training-sets) using our [custom graphical interface](https://github.com/Lab513/Zcells/wiki/Training-set-GUI).

![](https://github.com/Lab513/Zcells/blob/gh-wiki/img/Figure1.jpg)

# Preprocessing and Principal component analysis
Once manually or semi-automatically labelled training sets have been generated, data can be extracted and formatted for training.

Before formatting, we introduced the possibility for preprocessing image functions to be performed on the frames in the Z-stacks: this allows for the incorporation via various possible operations of information on the neighborhood of each Z-pixel. This step multiplies the number of elements per z-pixel by however many preprocessing steps are being performed. This might cause memory issues. We advise [downsampling for PCA estimation](https://github.com/Lab513/Zcells/wiki/Training-set-GUI#feature-extraction).

![Example of preprocessing operations](https://github.com/Lab513/Zcells/blob/gh-wiki/img/preprocessing_ex.png)

[Principal component analysis](https://en.wikipedia.org/wiki/Principal_component_analysis) is then performed on the extracted data to reduce dimensionality. The user specifies a number of principal components to keep, which makes it possible to keep a large percentage of the information in the datasets while drastically reducing the number of components per observation. This is a common procedure in hyperspectral image analysis, which inspired this approach to microscopy images, to circumvent the [curse of dimensionality](https://en.wikipedia.org/wiki/Curse_of_dimensionality). There are a number of other ways to go about it but this is probably the easiest one to implement and use. An axis of improvement would definitely be to look into other feature extraction techniques.

![Example of classes clustering on our datasets with only the first 3 PC](https://github.com/Lab513/Zcells/blob/gh-wiki/img/PCAdisplay2.png)

# Training
Once data has been extracted and formatted, machine learning classifiers can be trained on it. We currently support two types of classifiers, [Support Vector Machines](https://en.wikipedia.org/wiki/Support_vector_machine) and [Random Forests](https://en.wikipedia.org/wiki/Random_forest).

While the [master branch](https://github.com/Lab513/Zcells) of this repository is dedicated to SVM-based classification, we recently observed that Random Forests tend to perform consistently better than SVMs in terms of computational time. We therefore recommend that users use the [Random Forests branch](https://github.com/Lab513/Zcells/tree/randomforest) instead. The two branches are maintained in parallel with updates to one branch being usually immediately patched into the other unless they specifically concern the classifiers themsleves.

Since the software has initially been developed with SVMs in mind, the user might run into confusing messages about SVMs when they are actually on the random forests branch. We will try to remove those as time goes by.

Once the classifiers have been trained, they can be saved to disk and later be used for prediction. The user can also run [evaluation scripts](https://github.com/Lab513/Zcells/wiki/Training#evaluation) to try to optimize certain parameters.

# Prediction
With a trained classifier the user can launch predictions on stacks, either after the experiment has been performed or on-the-fly, as stacks are being acquired.

We developed a [GUI](https://github.com/Lab513/Zcells/wiki/Prediction-GUI) that simplifies the prediction step, although it can be [easily scripted](https://github.com/Lab513/Zcells/wiki/Prediction) for more flexibility.

![](https://github.com/Lab513/Zcells/blob/gh-wiki/img/Figure2.jpg)

# Segmentation

Although we do not provide solutions for segmentation, in a lot of case a simple watershedding step will suffice to segment cells after the stacks have been classified. We will provide a few simple scripts as examples soon.

![](https://github.com/Lab513/Zcells/blob/gh-wiki/img/Figure3b.jpg)
