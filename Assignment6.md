# Assignment6

Name: SaiJyothi Gudibandi

Class ID: 12

_**1.Spark Programming:  **_
_**Write a spark program for the following Machine Learning Task.  **_

_**Create your own dataset for Image Classification/Object Detection Problem. Handle fuzzy classification/object detection task using at least two classification algorithms (e.g., Decision Tree, Random Forest, Naïve Bayes). Report the accuracy and confusion matrix obtained.**_

I have the run the program and given video as input and some of the images of the input video. I haverun the input on the Object Detection program and as a result it will show a bounding box around the image based on which are given as input to the program.

**Input Program:**

[[https://github.com/saijyothi9/BigData_Spring2017/blob/master/Assignment6/Documentation/Screenshot%20(78).png]]
[[https://github.com/saijyothi9/BigData_Spring2017/blob/master/Assignment6/Source/SparkProgram/FeatureExtraction/data/1.jpg]]
[[https://github.com/saijyothi9/BigData_Spring2017/blob/master/Assignment6/Documentation/3.jpg]]
[[https://github.com/saijyothi9/BigData_Spring2017/blob/master/Assignment6/Documentation/pi.jpg]]

**Output:**

[[https://github.com/saijyothi9/BigData_Spring2017/blob/master/Assignment6/Documentation/1.png]]
[[https://github.com/saijyothi9/BigData_Spring2017/blob/master/Assignment6/Documentation/2.png]]
[[https://github.com/saijyothi9/BigData_Spring2017/blob/master/Assignment6/Documentation/3.png]]
[[https://github.com/saijyothi9/BigData_Spring2017/blob/master/Assignment6/Documentation/p1.PNG]]
[[https://github.com/saijyothi9/BigData_Spring2017/blob/master/Assignment6/Documentation/p2.PNG]]

**Feature Extraction:**

I have run the feature extraction program with the same images and obtained the features of the images as points in the text file.

Input Program:
[[https://github.com/saijyothi9/BigData_Spring2017/blob/master/Assignment6/Documentation/Capture.JPG]]
[[https://github.com/saijyothi9/BigData_Spring2017/blob/master/Assignment6/Documentation/4.png]]
[[https://github.com/saijyothi9/BigData_Spring2017/blob/master/Assignment6/Documentation/5.png]]

**Decision Tree:**

Run the Decision tree program by giving the data set with features obtained from the feature extraction program and obtained the Accuracy and Confusion Matrix

[[https://github.com/saijyothi9/BigData_Spring2017/blob/master/Assignment6/Documentation/Capture1.JPG]]
[[https://github.com/saijyothi9/BigData_Spring2017/blob/master/Assignment6/Documentation/DT.png]]

**Random Forest:**

[[https://github.com/saijyothi9/BigData_Spring2017/blob/master/Assignment6/Documentation/Capture2.JPG]]
[[https://github.com/saijyothi9/BigData_Spring2017/blob/master/Assignment6/Documentation/RF.png]]

**2.Android Application using Spark API/Clarifai API:**

 **Write an Android application 1)Image classification (fuzzy) and object detection through the Spark API 2)Image classification/object detection using Clarifai API https://www.clarifai.com/api Refer to Tutorial 6 for fuzzy image classification/object detection. Refer to Tutorial 5 Spark API tutorial. Refer to Tutorial 3 Clarifai API tutorial.**

_**Image Classification/Object Detection using Clarify API:**_

I have run the server using Spark and I have developed an android application, by that app we can select an image from the gallery and apply Clarify API on the selected image and as a result it displays annotations in that particular image. 

[[https://github.com/saijyothi9/BigData_Spring2017/blob/master/Assignment6/Documentation/Screenshot_20170301-190545%20(1).png]]
[[https://github.com/saijyothi9/BigData_Spring2017/blob/master/Assignment6/Documentation/Screenshot_20170301-190022.png]]
[[https://github.com/saijyothi9/BigData_Spring2017/blob/master/Assignment6/Documentation/Screenshot_20170301-191335.png]]

**_Image Classification and Object Detection Through Spark API:_**

In this I have developed an android application which will allow us to capture and image and detects objects in that particular image and gives the probability of the type of image.

[[https://github.com/saijyothi9/BigData_Spring2017/blob/master/Assignment6/Documentation/Screenshot_20170301-195600.png]]
