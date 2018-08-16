# Training set GUI
We designed a Graphical User Interface to help users create their own training sets to solve image analysis problems. The GUI allows the user to draw regions in the stack that will define the different classes that the classifiers will train against. It also allows them to set training parameters as well as defining image pre-processing operations to apply on each frame in the stack.

To launch the GUI, call the createOrLoadTrainingSet function. The following window will pop up:
![](https://github.com/Lab513/Zcells/blob/gh-wiki/img/trainingSetGUI_popup.png)

From there, the user can load up Z-stacks or training sets that were previously saved to disk via the `add Stack / Set / Bundle` button in the top right corner. Once this is done and they have created at least one class, they can start labelling regions of the image.

For a detailed description of the GUI and its associated functions, as well as a description of the training parameters, see:
[https://github.com/Lab513/Zcells/wiki/Training-set-GUI](https://github.com/Lab513/Zcells/wiki/Training-set-GUI)

# Training sets variable
After

# Tips for constructing a good training set.