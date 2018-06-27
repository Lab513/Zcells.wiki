To "install" this program, you just need to [clone the Zcells git repository](https://help.github.com/articles/cloning-a-repository/) onto your system, download releases, or download the archive. We recommend cloning as updates and bug fixes would be easier to keep up with. 

You should be aware that there are two branches, one for SVM-based and one for Random Forest-based classification. You can switch between the branches pretty easily with git or Github Desktop.

Depending on the size of your stacks and your training sets, you might run into memory issues. I work on a 32GB system, but I very rarely reach 16GB and often have a bunch of other applications running at the same time, but you might want to buy RAM for your training computer. Prediction typically requires a lot less memory.

# Matlab version / Toolboxes
This program has been under (kind of) constant development since 2015, and we were using Matlab R2014b at the time. We didn't have any major issue every time we upgraded to a newer version of Matlab. As of this writing, the program is running fine on R2017b, and any matlab version between R2016a and R2018a should work fine. It has been extensively tested on Windows and Linux, and seems to also run fine on Mac.

The following toolboxes are necessary to run the program:
* Statistics and Machine Learning Toolbox
* Parallel Computing Toolbox (If you plan on running functions in parallel [recommended])
* Image Processing Toolbox (If you plan on using preprocessing operations)
* Instrument Control Toolbox (If you plan on using the server/client prediction framework [Under development])

# Directory structure
The directory is separated into two main folders, training and prediction. We try as much as possible to keep related files in those two folders: 
* In the training folder are (1) functions related to training sets construction and manipulation, and the Graphical User Interface that was developped to simplify that process and (2) the training functions themselves, that will train whatever classifier has been chosen and save it to disk.
* In the prediction folder are functions used to launch prediction and analyze the results, and a GUI that simplifies the whole process.

In addition to those two folders, the utilities folder is used for functions that are either used by both processes, such as the data loading and processing functions that will extract z-pixels out of the stacks, pre-process them and apply PCA dimensionality reduction, or that are not directly related to those two processes. The google_drive folder is used as a default storage folder for z-stacks used for constructing training sets. We used a shared google drive folder to share data between people in the group and the name stayed.

At the root of the directory are two scripts, training_script.m and prediction_script.m that demonstrate basic usage of our software.

# Files organization / rules
**This is the one rule that must be followed: Z-stack files used for training must be placed inside the repository.**
Because of choices that were made early in the development process and because we do not want to touch the training GUI too much, the Z-stacks that are used for creating a training set must be placed inside this git repository. The obvious place would be under google_drive, as we modified the .gitignore file such that it doesn't interfere with our code-sharing operations, but any sub-directory or even the root is fine.  

The stacks used for training must be formatted to a specific matlab structure and saved as MAT files. We wrote a small function that converts multi-page tiff files or series of tiff image files to our MAT format.