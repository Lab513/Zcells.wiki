# Main window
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

The list box is used to select which class is currently being [labelled](https://github.com/Lab513/Zcells/wiki/Training-set-GUI#add--remove-pixels-labelling). Classes can be modified by [double-clicking](https://github.com/Lab513/Zcells/wiki/Training-set-GUI#classes-manipulations) them.

## Preprocessing

## Add / remove pixels (labelling)

# Classes manipulations
## Main class attributes
## Hierarchy
## Mathematical morphology
## Boolean operations
## Other operations

# Preprocessing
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