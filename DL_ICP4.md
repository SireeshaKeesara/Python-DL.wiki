# **Name : Sireesha Keesara**
# **Class Id : 14**
## Objectives
## 1
 * Convolutional input layer, 32 feature maps with a size of 3×3 and a rectifier activation function.
 * Dropout layer at 20%.
 * Convolutional layer, 32 feature maps with a size of 3×3 and a rectifier activation function.
 * Max Pool layer with size 2×2.
 * Convolutional layer, 64 feature maps with a size of 3×3 and a rectifier activation function.
 * Dropout layer at 20%.
 * Convolutional layer, 64 feature maps with a size of 3×3 and a rectifier activation function.
 * Max Pool layer with size 2×2.
 * Convolutional layer, 128 feature maps with a size of 3×3 and a rectifier activation function.
 * Dropout layer at 20%.
 * Convolutional layer,128 feature maps with a size of 3×3 and a rectifier activation function.
 * Max Pool layer with size 2×2.
 * Flatten layer.
 * Dropout layer at 20%.
 * Fully connected layer with 1024 units and a rectifier activation function.
 * Dropout layer at 20%.
 * Fully connected layer with 512 units and a rectifier activation function.
 * Dropout layer at 20%.
 * Fully connected output layer with 10 units and a softmax activation function.
## 2
 * Visualize the graph and loss with TensorBoard
## 3
 * Predict the first 4 image of the test data. Then, print the actual label for those 4 images (label means the probability associated with them) to check if the model predicted correctly or not.
## Sourcecode code given:
 ![](https://github.com/SireeshaKeesara/Python-DL/blob/master/DL-icp4/Screenshots/1.source.png)
## Output:
 ![](https://github.com/SireeshaKeesara/Python-DL/blob/master/DL-icp4/Screenshots/1.o.PNG)
## Source Code 
* Imported the libraries required.
* Downloaded the cifar10 dataset.
* Added all the layers mentioned above in the objectives section and added tensor board to store the log files 
  later which can be used to plot the loss and accuracy.
* Predicted the first four images of the test data using
   for i in range(len(X_test[0:4])):
    i = i + 1
    imageid.append(i)
    prediction["ImageId"] = imageid
    prediction["Label"] = model.predict_classes(X_test[0:4], verbose=0)
    print(prediction.head())
* Printing the actual label for dataset to check whether the model is predicting correct or not.
    a  = np.array(y_test[0:4])
![](https://github.com/SireeshaKeesara/Python-DL/blob/master/DL-icp4/Screenshots/1.1.source.PNG)
## Output
![](https://github.com/SireeshaKeesara/Python-DL/blob/master/DL-icp4/Screenshots/1.1.o.PNG)
* The performance is decreased from 64.22% to 52.75% after adding more Convolution and max pooling layers.
## Visualizations of loss and accuracy using tensor board
![](https://github.com/SireeshaKeesara/Python-DL/blob/master/DL-icp4/Screenshots/tb.PNG)
![](https://github.com/SireeshaKeesara/Python-DL/blob/master/DL-icp4/Screenshots/tb.1.PNG)

