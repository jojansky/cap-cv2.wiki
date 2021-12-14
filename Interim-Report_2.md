## Summary of the problem statement

The objective of this project is to build a car classification and detection model with GUI. When an image is input through the GUI, the model would draw a bounding box and provide information about the make and the model of the car. The dataset used to train the model is Stanford Car Dataset. It contains multiple attributes about the car that can be used to classify it.

This application be used to identify cars from images that has application across different fields like -

1. Crime investigation - When they have to identify a car from a video feed, they could use this model. That way they can get the make and model of the car quickly.
2. Used car portals - Use case - When users upload the picture of their car to sell, the UI Model could complete the other fields automatically for them. Also, this can be used to provide recommendations for similar cars for the users.
3. Journalism - Can be used to identify and describe a photo. Like in the caption, it could be detailed, user passing before a car.
4. Car Counting - Could be used by the manufacturers for market study, counting cars of a particular type that are running in an area. This could be used by the authorities as well. Since they might be interested in understanding the age of the cars that is currently plying the road.
5. Car Services - Could be used to provide after sales service.
6. Car Garage - Car Garage door manufactures could implement this model, to understand the type of the cars and track it centrally.

## Summary of the Approach to EDA and Pre-processing

Following are the steps undertaken to pre-process the data and to perform EDA including the Visualization:

1. Exploring the data set / folder structure to understand how to parse the information.
2. Parsing the bounding box information provided.
3. Balance of the dataset (split between test and train)
4. Different labels available
5. Resolution / metadata of the images
6. Detecting multiple cars.
7. Detecting anomaly and outliers in the dataset.
8. Detecting black and white images. If the no. of images are small they can be ignored.
9. Display multiple photos randomly selected from train and test folders to help in eyeballing.
   1. Eyeballing to see if photos of the cars cover all the sides.
   2. Check if all angles are covered - from top / bottom, etc.

### No. of classes

The dataset consists of 196 classes of cars.

#### Number of classes in Train and Test Dataset

In the train dataset, we have 8144 pictures of cars and in the test dataset, we have 8041 pictures of cars.

<img src="https://github.com/jojansky/cap-cv2/blob/07b4b551d2084c406376052df117b78089b7fba1/images/train-classes.png" width="45%"></img>
<img src="https://github.com/jojansky/cap-cv2/blob/8163066ae3ed1103482a2dda68b956fdb3b53ea2/images/test-classes.png" width="45%"></img>

### Eyeballing the cars

#### Train Dataset of images with the bounding boxes

![](https://github.com/jojansky/cap-cv2/blob/6dacabcf152d65bce91fa69aa6b35ddb77ad3ab5/images/eyeball-car-train.png)

![](https://github.com/jojansky/cap-cv2/blob/6dacabcf152d65bce91fa69aa6b35ddb77ad3ab5/images/eyeball-car-test.png)

### Removal of outliers and anomaly

We looked into the aspect ratio of the images and their bounding boxes. The images and bounding boxes with extreme aspect ratios could be outliers or an anomaly. Following are the histogram for Aspect Ratio(AR)

#### Aspect ratio of Images and bounding boxes

<img src="https://github.com/jojansky/cap-cv2/blob/558cd68d45cbf512abfd1e366fb13c09a9338e0a/images/aspect-ratio-images.png" width="45%"></img>
<img src="https://github.com/jojansky/cap-cv2/blob/558cd68d45cbf512abfd1e366fb13c09a9338e0a/images/aspect-ratio-boundingbox.png" width="45%"></img>

Based on the above diagrams we could infer that there there are few outliers in terms of the aspect ratio of bounding boxes. This could be because of the shape of cars. The sedans and sports cars would have a very different aspect ratio to cars like Minivans, and others. It also could be that the angle of the photographs would cover the entire picture. So the outlier aspect ratios are looked into.

##### Images with high aspect ratio

![](https://github.com/jojansky/cap-cv2/blob/f01ec5349c403495a31f75d41d9906d4a0045c5e/images/eyeball-car-high-aspect-ratio.png)

##### Images with low aspect ratio

![](https://github.com/jojansky/cap-cv2/blob/f01ec5349c403495a31f75d41d9906d4a0045c5e/images/eyeball-car-low-aspect-ratio.png)

From the above we could see that though these are outliers, they are not wrongly classified. Just that the images are different and different angles. We have chosen to include them, since there is a chance we could detect similar objects during testing.

#### Scatter plot for h and w

Scatter plot for h and w would provide us a way to see if there are outliers.
![](https://github.com/jojansky/cap-cv2/blob/f01ec5349c403495a31f75d41d9906d4a0045c5e/images/scatter-plot-hw.png)

#### Histogram of area of the bounding box

Histogram for area.
![](https://github.com/jojansky/cap-cv2/blob/f01ec5349c403495a31f75d41d9906d4a0045c5e/images/histogram-area.png)

### Inference from EDA

Following are the inference from EDA:

1. We have class imbalance, need to do data augmentation of minority classes.
2. We have both black and white and colored images.
3. We have images with different aspect ratios. Most of the images lie 1.3 and 2.0. when we resize the image for model training, we need 
   to take care of maintaining the high aspect ratio.
4. The aspect ratios of the bounding boxes fall in the range of 1.0 to 3.5. The reason for the variance of this bounding box could be 
   because of the nature of the cars. For ex. Sedans and sports cars would have a higher width to height ratio compared to hatchbacks.

## Deciding Models and Model Building

Two major factors to evaluate an object detection algorithm are inference speed and accuracy.

Based on the problem statement and above factors, the following algorithms can be used:

1. CNN Based custom model for predicting car class and bounding box. 
2. SSD Mobilenet v1 based custom detection model
3. Faster - RCNN Based Model
4. YOLO Based Model

### Design of Experiments

#### Experiment 1 -

Convert every image into black and white images. We think changing the image to grey scale would not affect much for this dataset. Since it is about the car and the structure is important.

#### Experiment 2 -

Ignore all the black and white image. We will compare the results we recieved on grayscale images with that of the colored images at a later point of time.

#### Experiment 3 -

Data Augmentation - using CV2. Horizontal Flip. Shifting position of image, left and right. Initially we would augment the data with horizontal flip only. At a later point of time, we would also include augmenting the data with shifting object position in image, random cropping the image, changing image contrast, changing image to blur etc. If we are not getting desired results, we would go to the next step of rotating the images, and recalculating the bounding boxes.

#### Experiment 4 - Class Weights.

In the given dataset, we have got high number of classes - 196. Assigning weights to all the classes and then training the model might introduce errors and so this approach will be undewrtaken only if the data augmentation and pre-processing does not give satisfactory results.

#### Experiment 5 - Multiple Models - CNN, SSD, RCNN and YOLO V5.

Finally, we will train multiple models with the curated datset created in previous steps:

### Custom CNN

We have used a custom CNN object detection model. This is a vanilla model. We have used this as a baseline model for further experiments.
In this model, we have added two output sub networks from VGG output - one classification network for predicting the class and one regression network for predicting bounding box.

We will compare the results with the state of the art models like SSD, YOLO and Faster RCNN.

VGG-16 is used as backbone model for this experiment.

![](https://github.com/jojansky/cap-cv2/blob/9deeefe6180243a3b69722f6e1b561d5b10eb228/images/custom_cnn.png)

### Performance of the custom CNN model

![](https://github.com/jojansky/cap-cv2/blob/9deeefe6180243a3b69722f6e1b561d5b10eb228/images/custom_cnn_loss_diagram.png)

### SSD Mobilenet v1 coco based car detection model

SSD (Single Shot MultiBox Detector) is a popular algorithm in object detection. It’s generally faster than Faster RCNN. The SSD architecture is a single convolution network that learns to predict bounding box locations and classify these locations in one pass. Hence, SSD can be trained end-to-end. The SSD network consists of base architecture (MobileNet in this case) followed by several convolution layers:

![](https://github.com/jojansky/cap-cv2/blob/9deeefe6180243a3b69722f6e1b561d5b10eb228/images/SSD_Mobilenet.png)

By using SSD, we only need to take one single shot to detect multiple objects within the image, while regional proposal network (RPN) based approaches such as R-CNN series that need two shots, one for generating region proposals, one for detecting the object of each proposal. Thus, SSD is much faster compared with two-shot RPN-based approaches. 

We are using tensorflow object detection API for this model training.


### YOLO

YOLO is a state of art algorithm for object detection. This is the fastest and accurate object detection algorithm. This is because it is oneshot learning algorithm. It skips the region proposals layer.

#### Reasons for Choosing YOLO V5

YOLO is a state of art algorithm for object detection. This is the fastest and accurate object detection algorithm. This is because it is oneshot learning algorithm. It skips the region proposals layer.

For this project we need an algorithm to work in real time, rather than batch processing, hence speed is significant.

The biggest draw back of YOLO is that it cannot detect small and very small images. However, in the dataset we have cars which occupy more than one grid of YOLO. Hence, this drawback is not significant with YOLO.

We are using a transfer learning based approach for YOLO. We use the pretrained model

![Comparison of different YOLO models ](https://cdn-images-1.medium.com/max/1024/1*MS_sC3rpdyOGSJF8rwoJxA.png)

#### The Method

1. Prepare the dataset to be used for YOLO V5.
   1. Creating the dataset.yaml
   2. Creating the Annotations - the bounding box and the labels
2. Organize Directories
   1. Create /coco128 in the /datasets directory.
   2. Place the labels and images as prescribed by yolov5.
3. Choosing the Model
   1. YOLOv5s - the smallest to provide the quick inference times, but the accuracy is smaller
   2. YOLOv5x is the biggest with highest accuracy, but slower inference time.
   3. YOLOv5m YOLOv5l in-between.
4. Training and Logging the different tests.

### Reasons for choosing Faster R-CNN

Following are the major reasons for choosing Faster R-CNN over RCNN:

1. R-CNN would need to classify 2000 region proposals.
2. R-CNN takes around a minute for each test image, hence cannot be used for real time.
3. Learning even at the RoI pooling layer.

## How to improve your model performance

The model performance could be improved with the following:

1. Data Augmentation - different techniques like cropping, padding, and horizontal flipping, which are commonly used to train large neural networks
2. Moving it to cloud - By moving the CNN to cloud using something like databricks architecture, we could do wonders.
3. Deploying an cloud based piplelines that allow us to quickly experiment with different CNNs.
4. For YOLO, we could use different models like V5n, V5s, V5m, V5l, V5x. We have to find the sweet spot between accuracy and inference speed between these models.
5. Hyper parameter Tuning.
