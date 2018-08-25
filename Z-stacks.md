We refer to Z-stacks as series of microscopy images acquired along the Z-axis (at different focal points) above and below a sample of interest. We call frames the individual 2D images that compose it.

For training, we recommend acquiring large Z-stacks of >100 frames. This will make it possible to try [different frame subsampling schemes](https://github.com/Lab513/Zcells/wiki/Training-set-GUI#frames-subselection), to [artificially augment training sets size](https://github.com/Lab513/Zcells/wiki/Training-set-GUI#focus-shifting), and to [train against focussing issues](https://github.com/Lab513/Zcells/wiki/Training-set-GUI#focus-shifting).

The general principle is to acquire frames every ~100nm along the Z direction, over about 5µm above and below the objects of interest (or, more precisely, until the objects are completely out of focus and do not generate diffraction patterns anymore, which might be further along Z for, say, mammalian cells). We recommend using a piezo Z drive as it tends to be more stable and precise. We also recommend using a transmitted light objective with a fully opened condenser shutter instead of a phase contrast objective, as the focal signatures seem to change widely with small changes of alignment between the objective and the phase contrast ring.
![](https://github.com/Lab513/Zcells/blob/gh-wiki/img/thru_stack.gif)

Once you have settled for a certain frame subselection scheme, you can acquire stacks with fewer frames (typically ~10 frames) for prediction purpose only. This will both speed up the acquisition process and reduce file size. On most modern automated microscopes you can acquire 10-frames stacks in 1 to 2 seconds by keeping the trans light shutter open. It can be greatly sped up by hardware synchronization between the camera and the Z drive. 

# Z-stacks format
Z-stacks preferred format is a MAT file containing the following variables:
* `stack`: a 1-by-N cell containing all N frames in the stack.
* `type_of_file`: a string with the value 'stack'.
If you want to add more variables to the MAT file for reference purposes, we recommend nesting them into a "stackdata" structure in the file, as other variable names might interfere with some functions of our program.

You can also acquire stacks as multi-page TIFF files or sequences of single-page TIFF files, but please be aware that, when used for training, such tiff-based stacks will be saved to disk as MAT files under the above format. This might lead to disk space issues. You can perform this operation yourself prior to training set construction by using the [tifToMatStack](https://github.com/Lab513/Zcells/blob/master/utilities/tifToMatStack.m) function in the utilities folder. No new files are created when TIFF files are loaded by the software during prediction.
