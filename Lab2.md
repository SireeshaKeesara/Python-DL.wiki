# **Lab Assignment 2**
## Member 1
###  Name : Sireesha Keesara
### Class Id : 14
## Member 2
### Name : Kavin Kumar Arumugam
### Class Id : 3

## Objectives
 * To implement the Linear Regression.Show the graph in TensorBoard and plot the loss.Report the performance by changing 
   hyper parameters 1. Learning Rate, 2. Batch size, 3. Optimizer and 4. activation function.
 * To implement the Logistic Regression.Show the graph in TensorBoard and plot the loss. use 
   score=model.evaluate(x_text,y_test)and then print(‘test accuracy’, score[1])to print the accuracy.Change the hyper 
   parameters to see how the performance changes.
 * To implement the text classification with CNN model on Spam text classification data set or Reuters data set.
 * To implement the text classification with LSTM model on Spam text classification data set or Reuters data set.
 * Compare the results of CNN and LSTM models, for the text classification and describe, which model is best for the text 
   classification based on results.
 * To implement the image classification with CNN model.
## Linear Regression
 * Import Sequential model, KerasRegressor from keras library for creating the model and evaluating the model.
 * Import cross_val_score, KFold from sklearn.
 * Read the CSV file.
 * split the data into input (X) and output (Y) attributes.
 * Create a model.
 * No activation function is used for the output layer because it is a linear regression problem and we are interested in 
   predicting numerical values directly without transform.
 * Give the mean_squared_error as the loss function. 
 * Create an instance of KerasRegressor and pass it along to the model.fit()
 * Evaluate the model.
 * Plot the loss and graph in TensorBoard.
 * Change the hyper parameters and see how performance changes.
 
## Source code

## Output

## Logistic Regression
 * Read the CSV file.
 * split the data into input (X) and output (Y) attributes.
 * Further divide the data into test and train.
 * Create a model.
 * Output layer activation function sigmoid suits best for Logistic regression. 
 * Give the binary_crossentropy as the loss function. 
 * Run the model on train data.
 * Evaluate the model on test data.
 * Plot the loss and graph in TensorBoard.
 * Change the hyper parameters and see how performance changes.
## Source code

## Output

 
