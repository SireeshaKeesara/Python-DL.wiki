# Name: Sireesha Keesara
# Class Id: 14
## Objectives:
     * Correlation between survived and sex for the titanic dataset
     * Implement Naive Bayes on the given dataset
     * Implement Linear SVM on the given dataset
     * Implement SVM with RBF kernel on the given dataset

## Correlation between survived and sex
1. Import libraries.
2. Read glass.csv file using pandas library (pd.read_csv). 
3. Find correlation using grouping by 'Sex' and finding mean and sorting.
### Code
![](https://github.com/SireeshaKeesara/Python-DL/blob/master/icp4/screenshots/1code.PNG)
### Output:
![](https://github.com/SireeshaKeesara/Python-DL/blob/master/icp4/screenshots/1.PNG)

## Naive Bayes
1. Import libraries. 
2. Load glass data set. 
3. Select the target column which is "Type". 
4. Drop the target column and save the remaining data into another variable. 
5. Split the dataset as 70% for training and 30% for testing. 
6. Create a naive bayes model using GaussianNB().
7. Train the model using fit() method 
8. Test the model accuracy.
### Code
![](https://github.com/SireeshaKeesara/Python-DL/blob/master/icp4/screenshots/naivecode.PNG)
### Output:
![](https://github.com/SireeshaKeesara/Python-DL/blob/master/icp4/screenshots/naive.PNG)

## Linear SVM method
1. Import libraries. 
2. Load glass data set. 
3. Select the target column which is "Type". 
4. Drop the target column and save the remaining data into another variable. 
5. Split the dataset as 70% for training and 30% for testing. 
6. Create a SVM model using LinearSVC().
7. Train the model using fit() method 
8. Test the model accuracy.
### Code
![](https://github.com/SireeshaKeesara/Python-DL/blob/master/icp4/screenshots/svmcode.PNG)
### Output:
![](https://github.com/SireeshaKeesara/Python-DL/blob/master/icp4/screenshots/svm.PNG)

## SVM with RBF kernel
1. Import libraries. 
2. Load glass data set. 
3. Select the target column which is "Type". 
4. Drop the target column and save the remaining data into another variable. 
5. Split the dataset as 70% for training and 30% for testing. 
6. Create a SVM model with RBF kernel.
7. Train the model using fit() method 
8. Test the model accuracy.
### Code
![](https://github.com/SireeshaKeesara/Python-DL/blob/master/icp4/screenshots/rbfcode.PNG)
### Output:
![](https://github.com/SireeshaKeesara/Python-DL/blob/master/icp4/screenshots/rbf.PNG)