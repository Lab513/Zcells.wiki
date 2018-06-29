# Main window
![](https://github.com/Lab513/Zcells/blob/gh-wiki/img/MainSetWindow.png)
The main window is dedicated to the labelling of elements of interest in the z-stacks. The left part of the interface is dedicated to displaying stacks and labels. The right sidebar is dedicated to the following elements:
## Stacks / Sets / Bundles / TIFFs
First element from the top is stacks loading and switching.

When clicking on the "Add Stack / Set / Bundle" button, a file selection GUI will appear. You can switch selection modes with the "Files of Type" pop-up menu at the bottom to load different types of data:
* Stacks & Sets (.mat files): Either load stacks [that have been properly formatted](https://github.com/Lab513/Zcells/wiki/Z-stacks), or load training sets that have been [saved to disk](https://github.com/Lab513/Zcells/wiki/Training-set-GUI#training-sets).
* Bundles (.zip files): Unzip and load [bundles](https://github.com/Lab513/Zcells/wiki/Training-set-GUI#bundles).
* TIFF images (.tif files): Read TIFF image files, [format](https://github.com/Lab513/Zcells/wiki/Z-stacks) the stack and store them into a MAT file (saved to disk under the same path and name, but with a .mat extension), and then load the stack. If you select several multi-page tiffs, each one will be treated as a separate stack. If you select several single-page tiffs, the whole selection will be treated as a single stack and all the files will be concatenated into a MAT stack file that will be saved under the name of the first file in the selection (e.g. 'path/to/stack_z00001.mat' if the first file was 'path/to/stack_z00001.tif').

You can switch between loaded stacks with the pop-up menu in the upper-right corner. Note that if you load stacks but do not label them, they will simply be ignored during the training steps. However, they will be reloaded every time you load up the saved training set, and will be added to bundles, which might lead to long processing times or disk usage problems. You can not remove a stack once it has been loaded.

## Frames
The second element is for moving between frames in the stack. 

This one is pretty straightforward: The slider and the text box allow you to pick a frame in the stack to display. Depending on the memory available on your computer, switching between frames can be pretty sluggish. You might want to save your training set, restart matlab and re-load it. 

## Classes
The third element is for classes creation, removal and selection. What we call "classes" is the label that is going to be attributed to regions of interest for training. 

When clicking the "add class" button, a window will pop up asking for a name for the new class and what color to use for displaying that class. The color can be specified as any of matlab's [single-letter color shortcuts](https://www.mathworks.com/help/matlab/ref/colorspec.html) or an [hexadecimal color code](https://htmlcolorcodes.com/) (must start with a '#' sign). 

The "show tree" button shows the classes [hierarchy](#hierarchy) tree.

The list box is used to select which class is currently being [labelled](https://github.com/Lab513/Zcells/wiki/Training-set-GUI#add--remove-pixels-labelling). Classes can be [modified](#classes-editing) by double-clicking them.

You can toggle the classes visibility using the "visible" checkbox at the bottom of the listbox. Visibility for all classes is toggled. If you need to turn visibility on or off for only one class, see the [classes attributes paragraph below](#main-class-attributes).  

## Preprocessing
The 4th element is dedicated to preprocessing operations: Image processing operations that will be applied, frame by frame, to the stacks before training and prediction. By default there is a single "Intensity" operation (i.e. no operation is applied to the frames, the intensity of the z-pixels is used). There must be at least one operation in the list box.

The results of the operation selected in the list box will be displayed on the left. Note that this is probably not the best way to analyze the results of the different operations, especially if you are using particularly complex custom functions. I would advise that you evaluate those independently before using them.

The "add" button calls [a GUI](#preprocessing-functions) to append a new operation to the list.

The "remove" button removes the currently selected operation.

The "load from set" button opens a file selection window: You can select a training set that was [saved to disk](#save), and the operations from that set will be loaded. (Useful if you have found a series of operations that work well for your application.)  

## Add / remove pixels (labelling)
The 5th element is for labelling regions in the stacks for training. Once you have added at least one stack and one class, you can start adding and removing labels.

The "append pixels" button switches on the regions selection tool. You can click on the frame displayed to the left to create a new region that will be labelled as the currently-selected class. To close the region you can (1) right-click (2) click on the first node of the region. You can then double click inside the ROI to confirm the selection. For more info on this selection mode, see the [dedicated matlab page](https://www.mathworks.com/help/images/ref/roipoly.html#mw_826b4f37-e92a-4a20-ab6f-c2aa6d12d500).

The "remove pixels" button behaves similarly to the "append pixels" one, except that it removes the label of the currently-selected class from the region drawn by the user.

Matlab's built-in region selection tool is not super user-friendly, but it gets the job done. For faster set construction, check out [morphology](https://github.com/Lab513/Zcells/wiki/Training-set-GUI#mathematical-morphology) and [boolean](https://github.com/Lab513/Zcells/wiki/Training-set-GUI#boolean-operations) operations. You can also use other softwares that are more "drawing friendly" like illustrator, inkscape, photoshop etc... to produce "mask" tiff files and [import them](https://github.com/Lab513/Zcells/wiki/Training-set-GUI#other-operations). 

A region can have several labels. While this would dramatically reduce the classification accuracy if the labels correspond to competing classes (or as we call them, "siblings"). However, this is to be expected in hierarchical sets, especially between parents and children. For more info on this see [hierarchy](https://github.com/Lab513/Zcells/wiki/Training-set-GUI#hierarchy) below.

# Classes editing
![](https://github.com/Lab513/Zcells/blob/gh-wiki/img/Edit_class_GUI.png)

When double clicking on a class name in the classes listbox of the main GUI window, an "Edit class" GUI pops up. This windoews allows for general class editing as well as regions operations to be applied to the whole class. 

Most of operations have an "apply to all stacks" option that will pop up. It will determine whether the operation will be applied to the class in all stacks, or only the current stack.

## Main class attributes
Both the name and the color of the class can be modified. The color can be specified as any of matlab's [single-letter color shortcuts](https://www.mathworks.com/help/matlab/ref/colorspec.html) or an [hexadecimal color code](https://htmlcolorcodes.com/) (must start with a '#' sign).

The visibility of that class in the display area can also be toggled with the "visible" checkbox.
## Hierarchy
An important aspect of training set construction is hierarchy. By ticking the "is child of class" checkbox and selecting a parent class, the user can construct the hierarchy tree.

![](https://github.com/Lab513/Zcells/blob/gh-wiki/img/hierarchy.svg.png)

The hierarchy dictates which classes the classifiers are going to be trained against, and what data is going to be transferred to which classifier during prediction. Here we call siblings all classes that have the same parent class. A classifier is trained for each siblings group. Then during prediction, z-pixels data is fed to the classifier for the first-level siblings (all classes that do not have a parent class). Then, depending on what each z-pixel is predicted to be, the z-pixel data is passed down to the relevant classifiers for the level 2 sibling groups. The process continues until all z-pixels have reached the ends, or leaves, of the tree. In the tree example given in the image above, a specific z-pixel can be classified as part of classes 1, 5, and 11 at the same time, but not classes 1 and 2, or 3 and 4 at the same time.
This type of hierarchical structure can greatly speed up classification in cases where a large portion of the image is easy to classify as "not cells" for example, and then the rest of the z-pixels are sub-classified into different cell types or regions.

If the user does not construct a hierarchy tree, all classes will be considered first level siblings and only one all-encompassing classifier will be trained.

Use the "show tree" button in the [classes section](#classes) of the main window to show what the current hierarchy looks like.

## Mathematical morphology
* Erode: Morphological erosion. This operation will basically "shrink" the class by however many pixels the user specifies in the pop-up box. See [imerode](https://www.mathworks.com/help/images/ref/imerode.html) for more details. (structuring element is a disk)
* Dilate: Morphological dilation.  This operation will dilate the class by however many pixels the user specifies in the pop-up box. See [imdilate](https://www.mathworks.com/help/images/ref/imdilate.html) for more details. (structuring element is a disk)
* Dilate: This operation will keep only contour pixels of the class by however many pixels the user specifies in the pop-up box. (basically an erosion and then a boolean difference)

## Boolean operations
* Union: This will merge the current class with another one specified by the user in the pop up.
* Difference: Any region of the current class intersecting with another class specified by the user will be removed.
* Intersection: Only regions of the current class intersecting with another class specified by the user will be kept.
* Inversion: invert the regions, all non-labelled parts of the stack will be labelled as current class, all labelled parts are unlabelled.

## Other operations
* Duplicate: Create a duplicate of current class.
* Import mask: import a tiff file that will specify what the regions are. You can use this feature for semi-automatically generating training sets if you have access to fluorescence images with the training stacks.
* Export mask: Export current class regions as a tiff file.
* Delete class: delete class.
 
# Preprocessing functions

![](https://github.com/Lab513/Zcells/blob/gh-wiki/img/Preprocessing_GUI.png)

When clicking the "add" button in the Pre-processing region of the main window, the window above will pop up. The user can choose between a number of basic preprocessing operations, or write their own custom function. We have not observed a dramatic improvement in either accuracy or time performance when using those preprocessing operations over just using the intensity of the z-pixels, but the space of possible operations to try is too big for us to be able to try even a fraction of possible combinations. 

## Basic operations
The first 7 choices are common basic preprocessing operations:
* Intensity: No operation, only the pixels' intensity is extracted.
* Gradient: [Image gradient](https://en.wikipedia.org/wiki/Image_gradient). The methods are described in the matlab page for the [imgradient](https://www.mathworks.com/help/images/ref/imgradient.html) function.
* Average: Mean filtering. hsize is the size of the filter, specified as a numeric scalar or vector. Use a vector to specify the number of rows and columns. If you specify a scalar, h is a square matrix. See [fspecial](https://www.mathworks.com/help/images/ref/fspecial.html) for more info.
* Disk: Disk average. A disk-shaped averaging filter. "Radius" is the radius of the disk-shaped filter, specified as numeric scalar. See [fspecial](https://www.mathworks.com/help/images/ref/fspecial.html) for more info.
* Laplacian: [Discrete Laplace operator](https://en.wikipedia.org/wiki/Discrete_Laplace_operator#Image_Processing) applied to the image. Alpha is the shape of the Laplacian, specified as a scalar in the range [0.0 1.0]. See [fspecial](https://www.mathworks.com/help/images/ref/fspecial.html) for more info.
* Gaussian: [Gaussian blurring](https://en.wikipedia.org/wiki/Gaussian_blur) of the image. Sigma is the standard deviation of the Gaussian distribution, specified as a scalar or 2-element vector of positive values. If you specify a scalar, the Gaussian kernel is square. See [imgaussfilt](https://www.mathworks.com/help/images/ref/imgaussfilt.html#bunfgk6-1-sigma) for more info
* Laplacian of Gaussian: [Laplacian of Gaussian](https://en.wikipedia.org/wiki/Blob_detection#The_Laplacian_of_Gaussian) / Mexican hat wavelet / Marr-Hildreth operator. hsize is the size of the filter, specified as a numeric scalar or vector. Use a vector to specify the number of rows and columns. If you specify a scalar, h is a square matrix. Sigma is the standard deviation of the Gaussian distribution, specified as a scalar. See [fspecial](https://www.mathworks.com/help/images/ref/fspecial.html) for more info.

## Custom functions
In this field, the user can specify anything that can be used as a Matlab [function handle](https://www.mathworks.com/help/matlab/matlab_prog/creating-a-function-handle.html): Either (1) directly a function handle with the '@' sign followed by the name of a function (e.g. `@functionname`), (2) an [anonymous function](https://www.mathworks.com/help/matlab/matlab_prog/anonymous-functions.html) (e.g. `@(input_frame) functionname(input_frame,parameter1, parameter2)` or `@(input_frame,frame_number) input_frame.*frame_number`), or (3) the path to a function file (e.g. `path/to/file.m`). The latter can also be entered by using the '...' button to the right to browse files on your disk.

When providing a custom function, keep in mind the following:
1. The function must have exactly either one or two inputs: the whole frame, or the whole frame and the frame number. 
2. It must also have only one output: an image array of the same size as the input frame.

Here are the two possible function headers if you are writing your own function file:
```matlab
function output_image = myfunction(input_image) 
```
**OR**
```matlab
function output_image = myfunction(input_image, frame_nb)
```

Note: The frame number is not the absolute index of the frame in the stack, but the number of the frame being fed to the pre-processing routine _after z-stack subsampling has been performed_: It means that, if you were starting off with a stack containing 100 frames, but are subsampling it down to ~10 frames (let's say frames [5, 15, 25, ..., 85, 95]  for simplicity):
The frame numbers that the custom function would receive would be 1, 2, 3, ..., 9, 10, and not 5, 15, 25 etc...

Finally, a word of warning with the "custom function file" option: If you specify a custom function file, make sure that the data extraction will be performed on the same computer, and that you will not move the function file around, or the operation will likely fail during the "run through stack" function execution.

### Example
For example, a function missing from the list of basic operations above is [median filtering](https://en.wikipedia.org/wiki/Median_filter). Median filtering can be very helpful for de-noising images.  It will be added to the GUI in coming updates, but in the meantime you can simply use the matlab function [medfilt2](https://www.mathworks.com/help/images/ref/medfilt2.html) by entering `@medfilt2` in the custom function field, or `@(x) medfilt2(x,[5 5])` if you want to use a 5-by-5 filter size. Or, you could write the following function file:

```matlab
function output_image = mymedianfilter(input_image, frame_nb) 

if frame_nb == 5
  output_image = medfilt2(input_image,[4 4]);
else
  output_image = zeros(size(input_image));
end
```
And then enter `path/to/mymedianfilter.m` in the custom function box. With this file, the median filter would only be applied for frame number 5. The other frames would be all set to 0, and they would be flushed out of the training data after the PCA.

# Parameters
## General
## Class-specific
### SVMs
### Random Forests

# Toolbar
## Image manipulation
## Save
Lose past ops
### Training sets

### Bundles
## Undo/Redo