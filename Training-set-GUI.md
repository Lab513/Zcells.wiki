# Main window
![](https://github.com/Lab513/Zcells/blob/gh-wiki/img/MainSetWindow.svg)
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

When clicking the "add class" button, a window will pop up asking for a name for the new class and what color to use for displaying that class. The color can be any of matlab's [single-letter color shortcuts](https://www.mathworks.com/help/matlab/ref/colorspec.html) or an [hexadecimal color code](https://htmlcolorcodes.com/) (must start with a '#' sign). 

The "remove class" button completely removes the class from the entire training set.

The list box is used to select which class is currently being [labelled](https://github.com/Lab513/Zcells/wiki/Training-set-GUI#add--remove-pixels-labelling). Classes can be [modified](https://github.com/Lab513/Zcells/wiki/Training-set-GUI#classes-manipulations) by double-clicking them.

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

# Classes manipulations
## Main class attributes
## Hierarchy
## Mathematical morphology
## Boolean operations
## Other operations

# Preprocessing functions
## Basic operations
## Custom functions

# Parameters
## General
## SVMs
## Random Forests

# Toolbar
## Image manipulation
## Save
Lose past ops
### Training sets

### Bundles
## Undo/Redo