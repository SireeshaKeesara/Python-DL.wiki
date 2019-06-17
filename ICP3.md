# Name : Sireesha Keesara
# Class Id: 14
## Objectives:
      1. Inheritance
      2. Web Scraping
      3. Numpy
## Inheritance     
1.Create a class Employee and then do the following
   a. Create a data member to count the number of Employees
   b. Create a constructor to initialize name, family, salary, department
   c. Create a function to average salary
   d. Create a Fulltime Employee class and it should inherit the properties of Employee class
   e. Create the instances of Fulltime Employee class and Employee class and call their member functions.
### Code
![](https://github.com/SireeshaKeesara/Python-DL/blob/master/icp3/screenshots/empcode.PNG)

![](https://github.com/SireeshaKeesara/Python-DL/blob/master/icp3/screenshots/fullempcode.PNG)
### Output
![](https://github.com/SireeshaKeesara/Python-DL/blob/master/icp3/screenshots/employee.PNG)

## Web Scraping
1. Get wiki page URL https://en.wikipedia.org/wiki/Deep_learning
2. Open wiki page using urllib library.
3. Parse the wiki page using beautifulsoup from bs4 library.
4. Print the wiki page's title using soup.title.string
5. Find all the links in the page by finding the anchor tag 'a'.
6. Iterating over each tag and then return their link using its attribute "href" using get().
### Code
![](https://github.com/SireeshaKeesara/Python-DL/blob/master/icp3/screenshots/webcode.PNG)
### Output
![](https://github.com/SireeshaKeesara/Python-DL/blob/master/icp3/screenshots/web.PNG)

## Numpy
Using NumPy create random vector of size 15 having only Integers in the range 1-20. Write a program to replace the maximum value in the vector by 0.
1. Import libraries
2. Add 15 random numbers to the array using np.random.randint() function.
3. Print original array.
4. Print the array after replacing the maximum value by zero.
### Code
![](https://github.com/SireeshaKeesara/Python-DL/blob/master/icp3/screenshots/3code.PNG)
### Output
![](https://github.com/SireeshaKeesara/Python-DL/blob/master/icp3/screenshots/3.PNG)