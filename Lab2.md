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
## Source code Using KerasRegressor
![](https://github.com/SireeshaKeesara/Python-DL/blob/master/Lab2/screenshots/1.source.png)
## Output
![](https://github.com/SireeshaKeesara/Python-DL/blob/master/Lab2/screenshots/1.o.PNG)
## Source code without KerasRegressor
![](https://github.com/SireeshaKeesara/Python-DL/blob/master/Lab2/screenshots/1.1.source.PNG)
## Output
![](https://github.com/SireeshaKeesara/Python-DL/blob/master/Lab2/screenshots/1.1.o.PNG)
## Changing hyper parameter learning rate from 0.3 to 0.7
![](https://github.com/SireeshaKeesara/Python-DL/blob/master/Lab2/screenshots/1.1.lr.PNG)
## Changing hyper parameter batch size from 32 to 56
![](https://github.com/SireeshaKeesara/Python-DL/blob/master/Lab2/screenshots/1.1.bs.source.PNG)
## Output
![](https://github.com/SireeshaKeesara/Python-DL/blob/master/Lab2/screenshots/1.1bs.PNG)
## Changing hyper parameter optimizer to sgd.
![](https://github.com/SireeshaKeesara/Python-DL/blob/master/Lab2/screenshots/1.1.optimizer.PNG)
## Changing hyper parameter activation function to tanh.
![](https://github.com/SireeshaKeesara/Python-DL/blob/master/Lab2/screenshots/1.1.activation.PNG)
## TensorBoard Visualizations
![](https://github.com/SireeshaKeesara/Python-DL/blob/master/Lab2/screenshots/tb1.PNG)

![](https://github.com/SireeshaKeesara/Python-DL/blob/master/Lab2/screenshots/tb1.loss.PNG)

![](https://github.com/SireeshaKeesara/Python-DL/blob/master/Lab2/screenshots/tb1.mae.PNG)

![](https://github.com/SireeshaKeesara/Python-DL/blob/master/Lab2/screenshots/tb1.graph.PNG)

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
![](https://github.com/SireeshaKeesara/Python-DL/blob/master/Lab2/screenshots/2.source.png)
## Output
![](https://github.com/SireeshaKeesara/Python-DL/blob/master/Lab2/screenshots/2.o.PNG)
## TensorBoard Visualizations
![](https://github.com/SireeshaKeesara/Python-DL/blob/master/Lab2/screenshots/tb2.PNG)

![](https://github.com/SireeshaKeesara/Python-DL/blob/master/Lab2/screenshots/tb2.acc.PNG)

![](https://github.com/SireeshaKeesara/Python-DL/blob/master/Lab2/screenshots/tb2.loss.PNG)

![](https://github.com/SireeshaKeesara/Python-DL/blob/master/Lab2/screenshots/tb2.graph.PNG)
 
## Question - 3
### Import libraries:<br>
pandas library - which is mainly used for data manipulation and analysis.<br>
sklearn library - helps us to implement machine learning techniques.<br>
keras library - consists of functions and programs related to neural network.<br>
re library - operations related to regular expression.<br>
![](https://github.com/SireeshaKeesara/Python-DL/blob/master/Lab2/screenshots/question-3/c1.PNG)
### Read Dataset:<br>
Reading csv file using pandas library.<br>
Pass filename and encoding (encoding which is used for UTF while reading/writing example: 'utf-8') as parameter.<br>
![](https://github.com/SireeshaKeesara/Python-DL/blob/master/Lab2/screenshots/question-3/c2.PNG)
### View Dataset: <br>
.head and .info displays the dataset and information about the dataset respectively.<br>
![](https://github.com/SireeshaKeesara/Python-DL/blob/master/Lab2/screenshots/question-3/c3.PNG)
![](https://github.com/SireeshaKeesara/Python-DL/blob/master/Lab2/screenshots/question-3/o3.PNG)
![](https://github.com/SireeshaKeesara/Python-DL/blob/master/Lab2/screenshots/question-3/c4.PNG)
![](https://github.com/SireeshaKeesara/Python-DL/blob/master/Lab2/screenshots/question-3/o4.PNG)
### Drop unecessary columns:<br>
Unecessary columns are dropped using .drop of method.<br>
Pass list of column names to be dropped, index (0 to drop from index or 1 to drop from columns), inplace (true, for doing operation inplace or else return none).<br>
![](https://github.com/SireeshaKeesara/Python-DL/blob/master/Lab2/screenshots/question-3/c5.PNG)
![](https://github.com/SireeshaKeesara/Python-DL/blob/master/Lab2/screenshots/question-3/o5.PNG)
### Check drop action: <br>
Check whether the unecessary features are dropped from the dataframe y viewing the dataset again.<br>
### Data Pre-processing:<br>
Use .strip to remove empty charecter from both the sides.<br>
Use .lower function to change all the string to lower case.<br>
### Count categories: <br>
Use .value_counts function to count number of datapoints in each of the classes.<br>
![](https://github.com/SireeshaKeesara/Python-DL/blob/master/Lab2/screenshots/question-3/c6.PNG)
![](https://github.com/SireeshaKeesara/Python-DL/blob/master/Lab2/screenshots/question-3/o6.PNG)
### Tokenization:<br>
Tokenization chops the string into pieces called tokens.<br>
For example: input : "Hi python, this is my last assignment" output : ["hi","python","this","is","my","last","assignment"]<br>
Create tokenizer model with 1500 as num_word and split the string by the charecter ' '.<br>
fit on the dataset.<br>
make the texts to sequences.<br>
![](https://github.com/SireeshaKeesara/Python-DL/blob/master/Lab2/screenshots/question-3/c7.PNG)
### Change the sequence to 2D Numpy array:<br>
Use pad_sequences from keras to change the sequence to 2D Numpy array.<br>
![](https://github.com/SireeshaKeesara/Python-DL/blob/master/Lab2/screenshots/question-3/c8.PNG)
### Make categorical variable:<br>
Create a LabelEncoder model.<br>
Use fit_transform to fit the categorical feature 'spam_or_ham to chenge it to categorical variable.<br>
LabelEncoder makes the classes from 0 to total class-1<br>
![](https://github.com/SireeshaKeesara/Python-DL/blob/master/Lab2/screenshots/question-3/c9.PNG)
![](https://github.com/SireeshaKeesara/Python-DL/blob/master/Lab2/screenshots/question-3/o9.PNG)
### Split Dataset:<br>
Use train_test_split() function to split the into four that is to categorical feature for train and test (Y_train and Y_test) and othe features (dependent features) for train and test (X_train and X_test).<br>
Make test size to 33%.<br>
Use random state to randomize the datapoints<br>
Print the shape of the splitted datapoints<br>
![](https://github.com/SireeshaKeesara/Python-DL/blob/master/Lab2/screenshots/question-3/c10.PNG)
![](https://github.com/SireeshaKeesara/Python-DL/blob/master/Lab2/screenshots/question-3/o10.PNG)
### CNN Model training:<br>
Create a Sequential model where sequential model where sequential model is adding to several layers to the model.<br>
Add several layers like Embedding, Conv1D with MaxPooling1D and SpatialDropout1D<br>
At last flatten the fit.<br>
![](https://github.com/SireeshaKeesara/Python-DL/blob/master/Lab2/screenshots/question-3/c11.PNG)
![](https://github.com/SireeshaKeesara/Python-DL/blob/master/Lab2/screenshots/question-3/o11.PNG)
### Fit model:<br>
Fit the trained model on the splitted dataset<br>
Fit the model for 16 epochs(number of times), batch_size(number of datapoints taken for each step of fitting), validation_data for doing validation.<br>
![](https://github.com/SireeshaKeesara/Python-DL/blob/master/Lab2/screenshots/question-3/c12.PNG)
![](https://github.com/SireeshaKeesara/Python-DL/blob/master/Lab2/screenshots/question-3/o12.PNG)
### Find Accuracy of the model:<br>
Find the accuracy using model.evaluate()<br>
![](https://github.com/SireeshaKeesara/Python-DL/blob/master/Lab2/screenshots/question-3/c13.PNG)
![](https://github.com/SireeshaKeesara/Python-DL/blob/master/Lab2/screenshots/question-3/o13.PNG)
## Question - 4
### Repeat steps from question - 3 until model training
### LSTM Model training:<br>
Create a Sequential model in which sequential model can add several layers to the model.<br>
Add LSTM Layer.<br>
Add several layers like Embedding with and SpatialDropout1D.<br>
![](https://github.com/SireeshaKeesara/Python-DL/blob/master/Lab2/screenshots/question-4/c1.PNG)
![](https://github.com/SireeshaKeesara/Python-DL/blob/master/Lab2/screenshots/question-4/o1.PNG)
![](https://github.com/SireeshaKeesara/Python-DL/blob/master/Lab2/screenshots/question-4/c2.PNG)
![](https://github.com/SireeshaKeesara/Python-DL/blob/master/Lab2/screenshots/question-4/o2.PNG)
![](https://github.com/SireeshaKeesara/Python-DL/blob/master/Lab2/screenshots/question-4/c3.PNG)
![](https://github.com/SireeshaKeesara/Python-DL/blob/master/Lab2/screenshots/question-4/o3.PNG)
## Question - 5<br>
Accuracy of CCN is much greater than LSTM.
## Question - 6
### Import Libraries<br>
numpy - to perform operations on large and multi-dimensional arrays.<br>
keras - for doing operations on deep learning.<br>
### Import dataset<br>
Import dataset using .load_data() function.<br>
### Nomalize datapoints<br>
Change the datatype of the datapoints to 'float32'.
Divide the datapoints by 255 to normalize.<br>
### Do onehot encoding: <br>
Do onehot encoding to change the target variable to categorical variable.<br>
### Create LSTM model
### Fit the model
### Print Accuracy
![](https://github.com/SireeshaKeesara/Python-DL/blob/master/Lab2/screenshots/question-6/3b.PNG)
![](https://github.com/SireeshaKeesara/Python-DL/blob/master/Lab2/screenshots/question-6/3c.PNG)
![](https://github.com/SireeshaKeesara/Python-DL/blob/master/Lab2/screenshots/question-6/6a.PNG)