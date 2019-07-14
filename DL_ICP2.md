# **Name : Sireesha Keesara**
# **Class Id : 14**
## Objectives
 * using the history object in the source code, plot the loss and accuracy for both training data and validation data. 
   (try to analyze if the model had the overfitting or not?).
 * plot one of the images in the test data, and then do inferencing to check what is the prediction of the fitted model on 
   that single image in the test data.
 * Try to change the number of hidden layer and the activation to tanh or sigmoid and see what happens.
 * Run the same code without scaling the images, how the accuracy changes?
## Source Code
![](https://github.com/SireeshaKeesara/Python-DL/blob/master/DL-icp2/screenshots/sourcecode.PNG)
## Output
![](https://github.com/SireeshaKeesara/Python-DL/blob/master/DL-icp2/screenshots/sourceoutput.PNG)
## Plotting accuracy plot using history object
 * Import required libraries and mnist dataset.
 * Convert each image of shape 28*28 to 784 dimensional which will be fed to the network as a single feature.
 * Convert data to float and scale values between 0 and 1
 * Create a network.
 * Plot accuarcy using history object.
![](https://github.com/SireeshaKeesara/Python-DL/blob/master/DL-icp2/screenshots/source2.PNG)
## Output
![](https://github.com/SireeshaKeesara/Python-DL/blob/master/DL-icp2/screenshots/accuracyplot.PNG)
## Plot loss using history object. 
![](https://github.com/SireeshaKeesara/Python-DL/blob/master/DL-icp2/screenshots/source3.PNG)
## Output
![](https://github.com/SireeshaKeesara/Python-DL/blob/master/DL-icp2/screenshots/loss.plot.PNG)
* From epoch 2 loss in test data is more compared to train data, so the model is overfitting
## Plotting one of the images in test data
![](https://github.com/SireeshaKeesara/Python-DL/blob/master/DL-icp2/screenshots/source4.PNG)
## Output
![](https://github.com/SireeshaKeesara/Python-DL/blob/master/DL-icp2/screenshots/3.PNG)
* Checking the prediction by inferencing.
![](https://github.com/SireeshaKeesara/Python-DL/blob/master/DL-icp2/screenshots/predict.PNG)
## Changing the hidden layers
![](https://github.com/SireeshaKeesara/Python-DL/blob/master/DL-icp2/screenshots/sourc1.PNG)
## Output
![](https://github.com/SireeshaKeesara/Python-DL/blob/master/DL-icp2/screenshots/final.PNG)
## Accuracy without scaling the data
 * Accuracy drops from 98% to 19% when there is no scaling done.
![](https://github.com/SireeshaKeesara/Python-DL/blob/master/DL-icp2/screenshots/noscaling.PNG)