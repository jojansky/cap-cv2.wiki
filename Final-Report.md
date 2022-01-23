# FINAL REPORT

## 1.Summary of problem statement, data and findings
_Every  good  abstract  describes  briefly  what  was  intended  at  the  outset,  and  summarizes findings and implications._

The objective of this project is to build a car classification and detection model with GUI. When an image is input through the GUI, the model would draw a bounding box and provide information about the make and the model of the car. The dataset used to train the model is Stanford Car Dataset. It contains multiple attributes about the car that can be used to detect the class of the car in the image.

This application be used to identify cars from images that has application across different fields like -

1. Crime investigation - When they have to identify a car from a video feed, they could use this model. That way they can get the make and model of the car quickly.
2. Used car portals - Use case - When users upload the picture of their car to sell, the UI Model could complete the other fields automatically for them. Also, this can be used to provide recommendations for similar cars for the users.
3. Journalism - Can be used to identify and describe a photo. Like in the caption, it could be detailed, user passing before a car.
4. Car Counting - Could be used by the manufacturers for market study, counting cars of a particular type that are running in an area. This could be used by the authorities as well. Since they might be interested in understanding the age of the cars that is currently plying the road.
5. Car Services - Could be used to provide after sales service.
6. Car Garage - Car Garage door manufactures could implement this model, to understand the type of the cars and track it centrally.

### Data
The data used is the Stanford Car Data. The Cars dataset contains 16,185 images of 196 classes of cars. The data is split into 8,144 training images and 8,041 testing images. The testing and the training images have been split roughly in a 50-50 split. Classes are typically at the level of Make, Model, Year, e.g. 2012 Tesla Model S or 2012 BMW M3 coupe.

### Findings
#### Generic Findings: 
1. Accuracy of 92% has been reached with YOLO. 
1. The model can be exported to integrate with a flask front end, and can be deployed in servers. 

#### Specific Findings:
1. PCA improves the speed of the training. The accuracy is not reduced. 
1. Data Augmentation improves the accuracy of the model. 
1. YOLOv5 provides a better accuracy and faster interpretation time. 

## 2.Overview of the final process. 
_Briefly describe your problem methodology. Include information about the salient features of your  data,  data  pre-processing  steps,  the  algorithms  you  used  and  how  you  combined techniques._

The problem is a object detection problem. Where provided an image with the object the model would detect the object and classify it within the 192 classes it is trained on. It would draw a bounding box around the object. 

### Methodology
The methodology as defined we had identified in the interim report is to go through the following steps: 
1. Exploratory Data Analysis 
1. Pre-processing the data 
1. Identifying algorithms that can be tested based on the data available and the solution space - object detection. 
1. Designing experiments to tune the model for higher accuracy. The parameters used were - accuracy, mAP, and inference time.
1. Integrating the model with a GUI

### Exploratory Data Analysis
To start with the data is analyzed. The data is analyzed statistically to ascertain the following:
* Identify the number of classes present. 
* The amount of data present for each of the class provided. 
* Anomaly in the data. 
* The different sizes of the images present.

###  Salient Features of the data
* 196 classes
* 16,185 images
* 8,144 training images
* 8,041 testing images

### Data Pre-processing 
Since this is an image data, the techniques applicable for image processing were taken up. The major pre-processing steps were:
1. Augmenting data - Horizontal flip, blurring the images, adding noise to the image, and rotation of the images to a slight degree.
1. PCA - We compressed the image using PCA. We took the n=50 since that provided the best trade-off.
1. Images were moved into the folder structure required for YOLO. 
1. YOLO algorithm required that labels were generated as a text file. 
1. YOLO also required the bounding box co-ordinate to be normalized starting x,y offset, and normalized height and width offset.
1. Driving training images into train and validation split. We used 20% of training data for validation. 

### Algorithms used
Since this is a object detection problem following algorithms were used: 
#### CNN (Control Algorithm) - 
CNN is used a custom CNN object detection model. This is a vanilla model. This as a baseline model for further experiments. In this model, we have added two output sub networks from VGG output - one classification network for predicting the class and one regression network for predicting bounding box.

#### SSD - 
SSD (Single Shot MultiBox Detector) is a popular algorithm in object detection. It’s generally faster than Faster RCNN. The SSD architecture is a single convolution network that learns to predict bounding box locations and classify these locations in one pass. Hence, SSD can be trained end-to-end. The SSD network consists of base architecture (MobileNet in this case) followed by several convolution layers:
![](images/SSD_Mobilenet.png)

#### Faster RCNN (Two step approach) - 
Following are the major reasons for choosing Faster R-CNN over RCNN:
1. R-CNN would need to classify 2000 region proposals.
1. R-CNN takes around a minute for each test image, hence cannot be used for real time.
1. Learning even at the RoI pooling layer.

#### YOLO V5 (One shot Detection) - YOLO is a state of art algorithm for object detection. This is the fastest and accurate object detection algorithm. This is because it is oneshot learning algorithm. It skips the region proposals layer.

For this project we need an algorithm to work in real time, rather than batch processing, hence speed is significant.

The biggest draw back of YOLO is that it cannot detect small and very small images. However, in the dataset we have cars which occupy more than one grid of YOLO. Hence, this drawback is not significant with YOLO.


We tested multiple algorithms to obtain the best model that would satisfy the parameters that we had identified. We have worked with TensorFlow object detection API for RCNN and SSD. We have pyTorch based API for YOLO.


## 3.Step-by-step walk through of the solution
_Describe the steps you took to solve the problem. What did you find at each stage, and how did it inform the next steps? Build up to the final solution._



## 4.Model evaluation
_Describe the final model in detail. What was the objective, what parameters were prominent, and how did you evaluate the success of your models?_



## 5.Comparison to benchmark
_How does your final solution compare to the benchmark you laid out at the outset? Did you improve on the benchmark? Why or why not?_

## 6.Visualizations
_In   addition   to   quantifying   your   model   and   the   solution,   please   include   all   relevant visualizations that support the ideas/insights that you gleaned from the data._



## 7.Implications
_How   does   your   solution   affect   the   problem   in   the   domain   or   business?   What recommendations would you make, and with what level of confidence?_



## 8.Limitations
_What are the limitations of your solution? Where does your model fall short in the real world? What can you do to enhance the solution?_



## 9.Closing Reflections
_What have you learned from the process? What you do differently next time?_

The importance is the data, and the amount of processing power required to do the computation. 