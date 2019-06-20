# About
This 3D Slicer extension enables the user to train a supervised classifier and use it to classify images.

If you use this extension, please reference [https://doi.org/10.3390/sym10110627](https://doi.org/10.3390/sym10110627)

# Usage
There are two modes the extension operates in. During training the user selects input images and truth images to train a selected classifier. The classifier can be exported to a file. During classifying the user loads a trained classifier and selects only input images.

![Workflow](https://docs.google.com/uc?id=1LTFXprXyrXYiPV4TKp54geBRcq7_Z-6I)
## Training
Use the image selector to add images loaded by 3D Slicer or images from the hard drive. Every image set corresponds to one dimension of the training feature vector. There is the ability to select a preprocessing algorithm, but you can use already preprocessed images by any other software. You can add more dimensionality to the feature vector by clicking "Add more parametric images". Lastly add the truth images (labels). Then, select the desired classifier and either set the parameters or click "Set automatically" to perform a grid search with the desired limits. The results of the grid search are saved to a csv file. If a binary classifier (like SVM) is used, you need to select the value that is regarded as a positive sample via "Binary classification label" setting.

Beware of using very large Shark's Random Forests, the classifier export creates a massive file and might crash.

The user can select a subset of the slices to speed things up. The subset is constant throughout all the image files right now. If more precision is required, manually cut the images.

![Training](https://docs.google.com/uc?id=1Jegr46jIRPKddDwwUETp6WFJgYwmxrEF)
## Classifying
Import a previously trained classifier to star a classification task. All the settings like feature vector dimensionality and various preprocessing settings are automatically loaded. Again, to speed things up you can select a subset of the slices.

![Classifying](https://docs.google.com/uc?id=1SotrSf_XJY1gZmPrl9Ln6E5eb0wwYEaO)