# **Name : Sireesha Keesara**
# **Class Id : 14**
## Objectives
 * In the code provided there are three mistake which stop the code to get run successfully; find those mistakes and explain 
   why they need to be corrected to be able to get the code run.
 * Add embedding layer to the model, did you experience any improvement?
 * Apply the code on 20_newsgroup data set 
 * Plot the loss and accuracy using history object.
## Source Code
![](https://github.com/SireeshaKeesara/Python-DL/blob/master/DL-icp3/ScreenShots/sourcecode.PNG)

* In the given code in the input layer the input_dim needs to assign to some value which will be the the size of the 
  vocabulary in the text data.
* Activation function in the output layer should always be softmax but in the given code it is sigmoid
* For the sentiment analysis there will only be 3 possible outputs either positive, neutral or negative but in the source 
  code it is given that 5 neurons in the output layer.
## Changes made to source code
 * Given input_dim as 2470 and output neurons as 3 and activation fuction in the output layer as softmax.
 ![](https://github.com/SireeshaKeesara/Python-DL/blob/master/DL-icp3/ScreenShots/source1.PNG)
## Output
![](https://github.com/SireeshaKeesara/Python-DL/blob/master/DL-icp3/ScreenShots/1output.PNG)
## Accuracy plot using history object
![](https://github.com/SireeshaKeesara/Python-DL/blob/master/DL-icp3/ScreenShots/sourceacc.PNG)
## Output
![](https://github.com/SireeshaKeesara/Python-DL/blob/master/DL-icp3/ScreenShots/accplot.PNG)
## Loss Plot using history object
![](https://github.com/SireeshaKeesara/Python-DL/blob/master/DL-icp3/ScreenShots/sourceloss.PNG)
## Output
![](https://github.com/SireeshaKeesara/Python-DL/blob/master/DL-icp3/ScreenShots/lossplot.PNG)
## Adding Embedding layer
![](https://github.com/SireeshaKeesara/Python-DL/blob/master/DL-icp3/ScreenShots/sourceembedding.PNG)
## Output
![](https://github.com/SireeshaKeesara/Python-DL/blob/master/DL-icp3/ScreenShots/embedop.PNG)
## Applying the same code on  20_newsgroup dataset
![](https://github.com/SireeshaKeesara/Python-DL/blob/master/DL-icp3/ScreenShots/3source.PNG)
## Output
![](https://github.com/SireeshaKeesara/Python-DL/blob/master/DL-icp3/ScreenShots/3.PNG)