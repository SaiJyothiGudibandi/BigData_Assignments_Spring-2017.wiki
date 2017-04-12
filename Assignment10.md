# SaiJyothi Gudibandi
# Class Id:12


**TensorFlow Programming:** 

Write a TensorFlow program for the following Task a.Retrain Inception Model final layer for Image Dataset that is not covered in class. Report accuracy etc. b.Visualizations (Tensor Board): training, loss, weights etc. and validation c.Report Confusion Matrix for training and validation/testing.In the Wiki Page, include a brief description of your dataset and your approach/results for this task

**Dataset which is taken in the program:**

In this program, I have taken vegitables dataset with califlower, carrot and capsicum datasets.

**Below are the screenshots of the training dataset program:**

This the program to train the model using the datasets

[[https://github.com/saijyothi9/BigData_Spring2017/blob/master/Assignment10/Documentation/Tensorflow/Retrain_prgrm.JPG]]

**Output:**

This is the output of the training program and I have calculated the Final Test Accuracy

Accuracy = 90.9%

[[https://github.com/saijyothi9/BigData_Spring2017/blob/master/Assignment10/Documentation/Tensorflow/Retrain_prgrm_op.JPG]]

**Test Program:**

This is the program To test the training model. I have given an input image and predicted the type of image using this testing program.
I have given an input image as carrot and calculated the accuracy and obtained the below result.


**Below are the screenshots of the training dataset program:**

[[https://github.com/saijyothi9/BigData_Spring2017/blob/master/Assignment10/Documentation/Tensorflow/Retrain_prgrm1.JPG]]


**Output:**

carrot     : 0.97946

califlower : 0.01089 

capsicum   : 0.0096

From the above result we can predict the the given input image is carrot as it has highest accuracy.

[[https://github.com/saijyothi9/BigData_Spring2017/blob/master/Assignment10/Documentation/Tensorflow/Retrain_prgrm_op1.JPG]]

**Tensorboard:**

[[https://github.com/saijyothi9/BigData_Spring2017/blob/master/Assignment10/Documentation/Tensorflow/TB_accuracy.JPG]]

**Cross Entropy:**

[[https://github.com/saijyothi9/BigData_Spring2017/blob/master/Assignment10/Documentation/Tensorflow/TB_cross_entropy.PNG]]

**Histograms:**

[[https://github.com/saijyothi9/BigData_Spring2017/blob/master/Assignment10/Documentation/Tensorflow/TB_histograms.JPG]]

**Final Training ops:**

[[https://github.com/saijyothi9/BigData_Spring2017/blob/master/Assignment10/Documentation/Tensorflow/TB_final%20OP.JPG]]

**Graph:**

[[https://github.com/saijyothi9/BigData_Assignments_Spring-2017/blob/master/Assignment10/Documentation/Tensorflow/TB_graph.PNG]]

**Distributions:**

[[https://github.com/saijyothi9/BigData_Spring2017/blob/master/Assignment10/Documentation/Tensorflow/distribution%20graph.JPG]]

Develop a Web-based Application for Visual Question Answering that is relevant to your own project including the following features a.Web application for Visual Question answering b.Connect the web application to TensorFlow API c.(Bonus) conversation Q/A application using Google Conversation Action A

[[https://github.com/saijyothi9/BigData_Assignments_Spring-2017/blob/master/Assignment10/Documentation/Tensorflow/Capsicum.PNG]]

[[https://github.com/saijyothi9/BigData_Assignments_Spring-2017/blob/master/Assignment10/Documentation/Tensorflow/Capsicum1.PNG]]

[[https://github.com/saijyothi9/BigData_Assignments_Spring-2017/blob/master/Assignment10/Documentation/Tensorflow/Carrot.PNG]]

[[https://github.com/saijyothi9/BigData_Assignments_Spring-2017/blob/master/Assignment10/Documentation/Tensorflow/carrot1.PNG]]

[[https://github.com/saijyothi9/BigData_Assignments_Spring-2017/blob/master/Assignment10/Documentation/Tensorflow/Califlower.PNG]]

[[https://github.com/saijyothi9/BigData_Assignments_Spring-2017/blob/master/Assignment10/Documentation/Tensorflow/califlower1.PNG]]

Califlower Accuracy:

[[https://github.com/saijyothi9/BigData_Assignments_Spring-2017/blob/master/Assignment10/Documentation/Tensorflow/Califlower_score.PNG]]


Visual Question Answering Using Google Conversation API:

First a Client App which links web application and web simulator is deployed in heroku and a URL is generated that url is given in Webhook in API.AI

**Below are the screenshots of Google Conversation API:**

[[https://github.com/saijyothi9/BigData_Assignments_Spring-2017/blob/master/Assignment10/Documentation/Tensorflow/entities.JPG]]

[[https://github.com/saijyothi9/BigData_Assignments_Spring-2017/blob/master/Assignment10/Documentation/Tensorflow/capsicum11.JPG]]

[[https://github.com/saijyothi9/BigData_Assignments_Spring-2017/blob/master/Assignment10/Documentation/Tensorflow/capsicum_op.png]]

[[https://github.com/saijyothi9/BigData_Assignments_Spring-2017/blob/master/Assignment10/Documentation/Tensorflow/carrot.JPG]]

[[https://github.com/saijyothi9/BigData_Assignments_Spring-2017/blob/master/Assignment10/Documentation/Tensorflow/carrot_op.png]]

[[https://github.com/saijyothi9/BigData_Assignments_Spring-2017/blob/master/Assignment10/Documentation/Tensorflow/califlower11.JPG]]

[[https://github.com/saijyothi9/BigData_Assignments_Spring-2017/blob/master/Assignment10/Documentation/Tensorflow/califlower_op.png]]