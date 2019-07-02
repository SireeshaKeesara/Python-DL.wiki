# **Lab Assignment 1**
## Member 1
###  Name : Sireesha Keesara
### Class Id : 14
## Member 2
### Name : Kavin Kumar Arumugam
### Class Id : 3

## Objectives
 * Take a list of tuples as follows:
     [( ‘John’, (‘Physics’, 80)) , (‘ Daniel’, (‘Science’, 90)), (‘John’, (‘Science’, 95)), (‘Mark’,(‘Maths’, 100)), 
     (‘Daniel’, (’History’, 75)), (‘Mark’, (‘Social’, 95))]
   Create a dictionary with keys as names and values as list of (subjects, marks)in sorted order.
* Given a string, find the longest substrings without repeating characters along with the length as a tuple <br>Input: "pwwkew"
<br>Output: (wke,3), (kew,3)
 * Airline Booking Reservation System (e.g. classes Flight, Person, Employee, Passenger etc.)
   Inheritance at least once.Should have one super call. Use at least one private data member in your code.Create 
   instances of all classes and show the relationship between them.
* Create Multiple Regression by choosing a dataset of your choice (again before evaluating, clean the data set with the EDA learned in the class). Evaluate the model using RMSE and R2 and also report if you saw any improvement before and after the EDA.
*  Pick any dataset from the dataset sheet in the class sheet or online which includes both numeric and non-numeric features <br>a. Perform exploratory data analysis on the data set (like Handling null values, removing the features not correlated to the target class, encoding the categorical features, ...) <br>b. Apply the three classification algorithms Naïve Baye’s, SVM and KNN on the chosen data set and report which classifier gives a better result. 
 * Apply K-means on the dataset(College.csv) and visualize the clusters using matplotlib or seaborn. 
   Report which K is the best using the elbow method.
   Evaluate with silhouette score or other scores relevant for unsupervised approaches (before                      
    applying clustering clean the data set with the EDA learned in the class)
## To convert List of tuples into sorted dictionary.
### Source Code:
 * Take list of tuples as input.
 * Initialize a defaultdict which accepts list as a function.
 * loop though each item in the list.
 * If the key value is already present in the dictionary append the current value to that key.
 * If not then add the new key value pair to the dictionary.
 * Sort the dictionary and print it.
![](https://github.com/SireeshaKeesara/Python-DL/blob/master/Lab1/screenshots/1.code.PNG)
### Output:
![](https://github.com/SireeshaKeesara/Python-DL/blob/master/Lab1/screenshots/1.PNG)
## Find longest substrings
### Algorithm
* get the input string from the user and store it in a variable.
* for a character in the input string
* add character to the map if there is no existing key as a character in map or else increase the value.
* find the highest value in the hashmap.
* add the highest value to answer list.
### Source Code
![](https://github.com/SireeshaKeesara/Python-DL/blob/master/Lab1/screenshots/101.PNG)
### Output
![](https://github.com/SireeshaKeesara/Python-DL/blob/master/Lab1/screenshots/102.PNG)
## Inheritance
 * Created Five Classes Flight, Person, Passenger, Employee and Ticket.
 * Person Class is inherited from Flight and Passenger class and Employee Classes are inherited from Person.
 * Created instances for Flight , Passenger, Employee and Ticket.
### Source Code:
![](https://github.com/SireeshaKeesara/Python-DL/blob/master/Lab1/screenshots/inheritance.1.PNG)
* Function get_tavel_details_employee inherited from Person Class to display the travel details of the Employee in 
  Employee Class
* Passenger Class inherited from Person(Inherited from Flight class - Multiple Inheritance). 
* In the Passenger class function get_travel_details_passenger used to display the details of the passenger.
* get_travelling_details to display the passengers in a particular Flight.
![](https://github.com/SireeshaKeesara/Python-DL/blob/master/Lab1/screenshots/inheritance.2.PNG)
* Function get_boarding_pass is inherited from passenger class to display the ticket details of the passenger.
![](https://github.com/SireeshaKeesara/Python-DL/blob/master/Lab1/screenshots/inheritance.3.PNG)
![](https://github.com/SireeshaKeesara/Python-DL/blob/master/Lab1/screenshots/inheritance.4.PNG)
### Output:
![](https://github.com/SireeshaKeesara/Python-DL/blob/master/Lab1/screenshots/inherit.PNG)
## Multiple Regression
### Algorithm
*
*
*
*
*
*


## K-Means
### Source Code:
![](https://github.com/SireeshaKeesara/Python-DL/blob/master/Lab1/screenshots/k-means.code1.PNG)

![](https://github.com/SireeshaKeesara/Python-DL/blob/master/Lab1/screenshots/k-means.code2.PNG)

![](https://github.com/SireeshaKeesara/Python-DL/blob/master/Lab1/screenshots/k-means.code3.PNG)

### Output:
### Elbow Graph
![](https://github.com/SireeshaKeesara/Python-DL/blob/master/Lab1/screenshots/k-means.1.PNG)
### Clustering(K=2)
![](https://github.com/SireeshaKeesara/Python-DL/blob/master/Lab1/screenshots/k%3D2.PNG)
![](https://github.com/SireeshaKeesara/Python-DL/blob/master/Lab1/screenshots/k-means.output.PNG)
### Score before PCA
![](https://github.com/SireeshaKeesara/Python-DL/blob/master/Lab1/screenshots/k-means-nopca.PNG)
### Score after PCA(K = 2)
![](https://github.com/SireeshaKeesara/Python-DL/blob/master/Lab1/screenshots/k%3D2.score.PNG)
### Score after PCA(K = 3)
![](https://github.com/SireeshaKeesara/Python-DL/blob/master/Lab1/screenshots/k%3D3.PNG)

As the score is decreased with k = 3 from 55 to 54 % and when k =2 its increased fro 55 to 59 %.
So K= 2 is the best using elbow method





