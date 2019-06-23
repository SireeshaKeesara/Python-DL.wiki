# **Name : Sireesha Keesara**
# **Class Id : 14**
## Objectives
 * Delete all the outlierdata for the GarageArea field (for the same data set in the use case: House Prices).
 * for this task you need to plot GaurageArea field and SalePrice in scatter plot, then check which numbers are anomalies.
 * Create Multiple Regression for the “wine quality” dataset. In this data set “quality” is the target label.Evaluate the 
   model using RMSE and R2 score.
 * You need to delete the null values in the data set.
 * You need to find the top 3 most correlated features to the target label(quality).
## Deleting the Outliers
  * Import the required libraries.
  * Created a data frame with the dataset train.csv and do the Scatter plot for the GarageArea values and the SalesPrice 
    to know the anomalies.
  * Most of the points are between 200 and 1000 so remove the outliers which are below 200 and above 1000.
## Code
![](https://github.com/SireeshaKeesara/Python-DL/blob/master/icp5/screenshots/1code.PNG)

## Output GarageArea Values

![](https://github.com/SireeshaKeesara/Python-DL/blob/master/icp5/screenshots/outlier.PNG)

## Plot before removing the anomalies

![](https://github.com/SireeshaKeesara/Python-DL/blob/master/icp5/screenshots/1.PNG)
 
## Plot after removing the outliers.

![](https://github.com/SireeshaKeesara/Python-DL/blob/master/icp5/screenshots/2.PNG)

## Multiple Regression
 * Imported the required libraries.
 * Created a data frame with the dataset winequality_red.csv
 * Find the top 3 correlated features with the target
 * Check for the null values in the dataset and remove it from the data set
 * Divided the dataset into the dependent variable and independent variables
 * Divide the data set into X_train, X_test, y_train, and y_test with the 33% test data and 67% train data.
 * Initialize the linear model. Fit the train data to the model.
 * calculate the R^2 and RSME score for the model.

![](https://github.com/SireeshaKeesara/Python-DL/blob/master/icp5/screenshots/2code.PNG)

![](https://github.com/SireeshaKeesara/Python-DL/blob/master/icp5/screenshots/2code2.PNG)

## RMSE and R2 score

![](https://github.com/SireeshaKeesara/Python-DL/blob/master/icp5/screenshots/multiple_regression.PNG)

