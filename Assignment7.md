# Assignment7

## SaiJyothi Gudibandi

## R.No:12

# Write a TensorFlow program for the following Task.

# a.Implement linear regression for dataset that is not covered in class (e.g. Boston Dataset -https://archive.ics.uci.edu/ml/datasets/Housing).

# b.Plot training cost using Matplotlib in python. c.Implement cross-validation (Optional)

# c.Implement cross-validation

In this assignment, I generated a linear regression model using one of the live data sets. Here, I have considered the Boston data set and built a model based on this data set.

**Considered Boston data-set:**

Concerns housing values in suburbs of Boston.

Number of Instances: 506
Number of Attributes: 13 
continuous attributes (including "class" attribute "MEDV"), one binary-valued attribute.

**Information about the attribute:**

CRIM per capita crime rate by town
ZN proportion of residential land zoned for lots over 25,000 sq.ft.
INDUS proportion of non-retail business acres per town
CHAS Charles River dummy variable (= 1 if tract bounds river; 0 otherwise)
NOX nitric oxides concentration (parts per 10 million)
RM average number of rooms per dwelling
AGE proportion of owner-occupied units built prior to 1940
DIS weighted distances to five Boston employment centres
RAD index of accessibility to radial highways
TAX full-value property-tax rate per $10,000
PTRATIO pupil-teacher ratio by town
B 1000(Bk - 0.63)^2 where Bk is the proportion of blacks by town
LSTAT % lower status of the population
MEDV Median value of owner-occupied homes in $1000's
So now we have imported various libraries we needed for implementing the Linear regression model which are * matplotlib * sklearn * pandas

After importing all the required libraries, now we can redeem the boston data and we can build our model. Then I splited the data into testing and training data and calculated the corresponding errors.

**Below are the screenshots of program and outputs:**

[[https://github.com/saijyothi9/BigData_Spring2017/blob/master/Assignment7/Documentation/1.JPG]]

**Output:**

[[https://github.com/saijyothi9/BigData_Spring2017/blob/master/Assignment7/Documentation/op.JPG]]

**Graph:**

[[https://github.com/saijyothi9/BigData_Spring2017/blob/master/Assignment7/Documentation/grapg.JPG]]

[[https://github.com/saijyothi9/BigData_Spring2017/blob/master/Assignment7/Documentation/op1.JPG]]


Like thos I have calculated the costs of the testing and training data sets, weights, bias and corresponding errors.

Training Cost: 36.2497

Testing Cost:1.42109e^-14

W:3.35098

b:-2.07693

Absolute Mean Square Loss Difference: 36.2497