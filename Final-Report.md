# FINAL REPORT

## 1.Summary of problem statement, data and findings
_Every  good  abstract  describes  briefly  what  was  intended  at  the  outset,  and  summarizes findings and implications._

The objective of this project is to build a car classification and detection model with GUI. When an image is input through the GUI, the model would draw a bounding box and provide information about the make and the model of the car. The dataset used to train the model is Stanford Car Dataset. It contains multiple attributes about the car that can be used to detect the class of the car in the image.

This application can be used to identify cars from images that has application across different fields like -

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

The problem is an object detection problem. A model is trained to detect within the 196 classes it is trained on. When an image is provided with the car object, the model would detect the object and classify it within the 196 classes it is trained on. It would also draw a bounding box around the object. 

### Methodology
The methodology we followed is to go through the following steps:
1. Exploratory Data Analysis 
1. Pre-processing the data 
1. Identifying algorithms that can be tested based on the data available and the solution space - object detection. 
1. Designing experiments to tune the model for higher accuracy. The parameters used were - accuracy, mAP, and inference time.
1. Integrating the model with a GUI

### Exploratory Data Analysis
The data is analyzed statistically to ascertain the following:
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
1. Dividing training images into train and validation split. We used 20% of training data for validation. 

### Algorithms used
Since this is a object detection problem following algorithms were used: 
#### 1) CNN (Control Algorithm) - 
CNN is used a custom CNN object detection model. This is a vanilla model. In this model, we have added two output sub networks from VGG output - one classification network for predicting the class and one regression network for predicting bounding box. This model did not provide a good accuracy for image classification hence we have not pursued it further.
![CNN Architecture](https://github.com/jojansky/cap-cv2/blob/39b063194980091ee7bdffa8184e3bf1797b0e43/images/custom_cnn.png)

#### 2) SSD - 
SSD (Single Shot MultiBox Detector) is a popular algorithm in object detection. It’s generally faster than Faster RCNN. The SSD architecture is a single convolution network that learns to predict bounding box locations and classify these locations in one pass. Hence, SSD can be trained end-to-end. The SSD network consists of base architecture (MobileNet in this case) followed by several convolution layers:
![SSD Architecture](https://github.com/jojansky/cap-cv2/blob/39b063194980091ee7bdffa8184e3bf1797b0e43/images/SSD_Mobilenet.png)

#### 3) Faster RCNN (Two step approach) - 
Following are the major reasons for choosing Faster R-CNN over RCNN:
1. R-CNN would need to classify 2000 region proposals.
1. R-CNN takes around a minute for each test image, hence cannot be used for real time.
1. Learning even at the RoI pooling layer.
![Faster RCNN](http://incredible.ai/assets/images/faster-rcnn-architecture.png)

#### 4) YOLO V5 (One shot Detection) - 

YOLO is a state of art algorithm for object detection. This is the fastest and accurate object detection algorithm. This is because it is oneshot learning algorithm. It skips the region proposals layer.

For this project we need an algorithm to work in real time, rather than batch processing, hence speed is significant.

The biggest draw back of YOLO is that it cannot detect small and very small images. However, in the dataset we have cars which occupy more than one grid of YOLO. Hence, this drawback is not significant with YOLO.


We tested multiple algorithms to obtain the best model that would satisfy the parameters that we had identified. We have worked with TensorFlow object detection API for RCNN and SSD. We have pyTorch based API for YOLO.


## 3.Step-by-step walk through of the solution
_Describe the steps you took to solve the problem. What did you find at each stage, and how did it inform the next steps? Build up to the final solution._

### A. Exploratory Data Analysis

#### Number of classes in Train and Test Dataset

In the train dataset, we have 8144 pictures of cars and in the test dataset, we have 8041 pictures of cars.

<img src="https://github.com/jojansky/cap-cv2/blob/07b4b551d2084c406376052df117b78089b7fba1/images/train-classes.png" width="45%"></img>
<img src="https://github.com/jojansky/cap-cv2/blob/8163066ae3ed1103482a2dda68b956fdb3b53ea2/images/test-classes.png" width="45%"></img>

#### Eyeballing the cars

##### Train Dataset of images with the bounding boxes

![](https://github.com/jojansky/cap-cv2/blob/6dacabcf152d65bce91fa69aa6b35ddb77ad3ab5/images/eyeball-car-train.png)

![](https://github.com/jojansky/cap-cv2/blob/6dacabcf152d65bce91fa69aa6b35ddb77ad3ab5/images/eyeball-car-test.png)

#### Removal of outliers and anomaly

We looked into the aspect ratio of the images and their bounding boxes. The images and bounding boxes with extreme aspect ratios could be outliers or an anomaly. Following are the histogram for Aspect Ratio(AR)

##### Aspect ratio of Images and bounding boxes

<img src="https://github.com/jojansky/cap-cv2/blob/558cd68d45cbf512abfd1e366fb13c09a9338e0a/images/aspect-ratio-images.png" width="45%"></img>
<img src="https://github.com/jojansky/cap-cv2/blob/558cd68d45cbf512abfd1e366fb13c09a9338e0a/images/aspect-ratio-boundingbox.png" width="45%"></img>

Based on the above diagrams we could infer that there there are few outliers in terms of the aspect ratio of bounding boxes. This could be because of the shape of cars. The sedans and sports cars would have a very different aspect ratio to cars like Minivans, and others. It also could be that the angle of the photographs would cover the entire picture. So the outlier aspect ratios are looked into.

##### Images with high aspect ratio

![](https://github.com/jojansky/cap-cv2/blob/f01ec5349c403495a31f75d41d9906d4a0045c5e/images/eyeball-car-high-aspect-ratio.png)

##### Images with low aspect ratio

![](https://github.com/jojansky/cap-cv2/blob/f01ec5349c403495a31f75d41d9906d4a0045c5e/images/eyeball-car-low-aspect-ratio.png)

From the above we could see that though these are outliers, they are not wrongly classified. Just that the images are different and different angles. We have chosen to include them, since there is a chance we could detect similar objects during testing.

##### Scatter plot for h and w

Scatter plot for h and w would provide us a way to see if there are outliers.
![](https://github.com/jojansky/cap-cv2/blob/f01ec5349c403495a31f75d41d9906d4a0045c5e/images/scatter-plot-hw.png)

##### Histogram of area of the bounding box

Histogram for area.
![](https://github.com/jojansky/cap-cv2/blob/f01ec5349c403495a31f75d41d9906d4a0045c5e/images/histogram-area.png)

#### Inference from EDA

Following are the inference from EDA:

1. We have class imbalance, need to do data augmentation of minority classes.
2. We have both black and white and colored images.
3. We have images with different aspect ratios. Most of the images lie 1.3 and 2.0. when we resize the image for model training, we need 
   to take care of maintaining the high aspect ratio.
4. The aspect ratios of the bounding boxes fall in the range of 1.0 to 3.5. The reason for the variance of this bounding box could be 
   because of the nature of the cars. For ex. Sedans and sports cars would have a higher width to height ratio compared to hatchbacks.

### B. Pre-processing the data
#### Folder Structure
The folder structure that is provided in the input needs to be converted to the folder structures required by the TensorFlow API, and YOLOV5 algorithm. This is very important step to ensure the algorithms function as prescribed.


#### PCA
PCA decomposition was used to compress the image during training. Following is an original image that is used for PCA decomposition

![](https://github.com/jojansky/cap-cv2/blob/3d939498d906e11f624ef7b31d9cfd17b78e71b4/images/PCA-original-image.jpg)

The image is further split into each of its channel. The image channels are shown below:

![](https://github.com/jojansky/cap-cv2/blob/3d939498d906e11f624ef7b31d9cfd17b78e71b4/images/PCA-bgr-channel.jpg)

For each of the channel the PCA for n=50 is performed. The eigen values and the variance explained is plotted for each of the channel: 

![](https://github.com/jojansky/cap-cv2/blob/3d939498d906e11f624ef7b31d9cfd17b78e71b4/images/PCA-bgr-eigenvalue.jpg)

This might be different for each image. However, with n=50 most of the variance is explained. This would be true for images similar in nature. Hence n=50 is used since it provides a margin of safety. 

The following image shows the before and after of the above image compressed with PCA. As can be seen there is not much of a visible difference.

![](https://github.com/jojansky/cap-cv2/blob/3d939498d906e11f624ef7b31d9cfd17b78e71b4/images/PCA-before-after.jpg)

The advantage of using PCA is that it reduces the training time. With YOLOV5, PCA provided a 10x improvement in processing time. Without PCA 20 runs took  as much time as 200 runs with PCA. 

#### Dividing into train and validate
The training image set is divided into train and validate with a ratio of 80:20. This validation set is used during the training. YOLOV5 requires that al the image to be considered for validation be moved to a specific validation folder. The images are moved. The path for the images are then configured. 

#### 
### Identifying algorithms 
As explained earlier in detail, the algorithms were identified based on the problem space (object detection).

### Model Training 
Initial model training was done for all the algorithms identified. Based on the initial model training, the algorithms were selected for final tuning. In the first pass the SSD and the CNN model was way below the benchmark of 90% accuracy chosen. 

Though SSD and CNN made use of the augmented dataset still their improved performance was under the accuracy benchmark. Hence the two algorithms were dropped. 

Both YOLOV5 and RCNN algorithm were chosen for further optimizations. YOLOV5 had shown great progress in the initial stages itself. Also, YOLOV5 algorithm is computationally faster than RCNN and is also giving good accuracy. So, we have chosen YOLOV5 as our final model for the given problem statement.

### Tune the model for higher accuracy. The parameters used were - accuracy, mAP, and inference time.

YOLOV5 was initially trained with 160 sized image, and epoch of less than 100. However, the model did not perform well, and was below the benchmark. 

Hence the size of the image was increased to 224. The epoch was also increased to 300. This provided an accuracy greater than the benchmark. 

Hyper parameter tuning of the YOLOV5 was planned, however it was not required because of the following: 
1. The baseline performance was reached with the smallest pre-trained model (YOLOV5s)
2. Since the dataset was huge, it took huge amount of computational power to perform the experiments. The cloud GPU was exhausted. Hence better hardware must be used used for hyper parameter training.

### Integrating the model with a GUI
Flask based front end was chosen for the GUI. The GUI was purposefully kept simple to demonstrate the model. The flask application contained the following: 
1. A simple form that would input an image. 
2. The image input is processed using the backend server. 
3. Then the image is input into the model. 
4. The output is displayed as the result.


## 4.Model evaluation
_Describe the final model in detail. What was the objective, what parameters were prominent, and how did you evaluate the success of your models?_


We have decided on the final model after evaluating the following:

1. Loss
2. mAP@.5 
3. mAP@.5:.95

Following table illustrates the loss from multiple different algorithms:

|            | SSD  | Faster RCNN | YOLOV5 |
|------------|------|-------------|--------|
| Total Loss | 0.32 | .9          | .03    |
| mAP@.5     | 0.65 | NA          | 0.871  |
| mAP@.5:.95 | 0.65 | NA          | 0.798  |

Based on the preliminary analysis YOLOV5 is better. Hence, it is taken up for further training and tuning. 

### SSD Mobile Net
Step 25100 per-step time 0.647s
INFO:tensorflow:{'Loss/classification_loss': 0.21411954,
 'Loss/localization_loss': 0.020920731,
 'Loss/regularization_loss': 0.09270904,
 'Loss/total_loss': 0.3277493,
 'learning_rate': 0.041025713}

#### SSD Loss Graph
![SSD Loss Graph](https://github.com/jojansky/cap-cv2/blob/39b063194980091ee7bdffa8184e3bf1797b0e43/images/images%20and%20graphs%20-%20Yolo%20SSD%20and%20RCNN/SSD_Loss_graph.png)
#### SSD Object mAP
![SSD Loss Graph](https://github.com/jojansky/cap-cv2/blob/39b063194980091ee7bdffa8184e3bf1797b0e43/images/images%20and%20graphs%20-%20Yolo%20SSD%20and%20RCNN/SSD_Object_mAP.png)
#### SSD Object mAP Recall
![SSD Loss Graph](https://github.com/jojansky/cap-cv2/blob/39b063194980091ee7bdffa8184e3bf1797b0e43/images/images%20and%20graphs%20-%20Yolo%20SSD%20and%20RCNN/SSD_Object_mAP_Recall.png)



### Faster RCNN
INFO:tensorflow:Step 81300 per-step time 0.385s
I0123 16:02:19.061013 140287364614016 model_lib_v2.py:707] Step 81300 per-step time 0.385s
INFO:tensorflow:{'Loss/BoxClassifierLoss/classification_loss': 0.00025892313,
 'Loss/BoxClassifierLoss/localization_loss': 0.0,
 'Loss/RPNLoss/localization_loss': 0.42648917,
 'Loss/RPNLoss/objectness_loss': 0.54572624,
 'Loss/regularization_loss': 0.0,
 'Loss/total_loss': 0.97247434,
 'learning_rate': 0.014088149}

#### RCNN Loss Graph
![RCNN Loss Graph](https://github.com/jojansky/cap-cv2/blob/39b063194980091ee7bdffa8184e3bf1797b0e43/images/images%20and%20graphs%20-%20Yolo%20SSD%20and%20RCNN/RCNN_Loss_graph.png)

#### RCNN Object mAP
![RCNN Object mAP](https://github.com/jojansky/cap-cv2/blob/39b063194980091ee7bdffa8184e3bf1797b0e43/images/images%20and%20graphs%20-%20Yolo%20SSD%20and%20RCNN/RCNN_Object_mAP.png)


### YOLOV5
Epoch   gpu_mem       box       obj       cls    labels  img_size
   145/199     1.73G   0.01598  0.007501   0.03879        54       224: 100% 204/204 [02:33<00:00,  1.33it/s]
               Class     Images     Labels          P          R     mAP@.5 mAP@.5:.95: 100% 26/26 [00:15<00:00,  1.68it/s]
                 all       1629       1629      0.808      0.813      0.871      0.798

#### mAP YOLOV5
![mAP YOLO V5](https://github.com/jojansky/cap-cv2/blob/39b063194980091ee7bdffa8184e3bf1797b0e43/images/images%20and%20graphs%20-%20Yolo%20SSD%20and%20RCNN/mAP%20YoloV5.png)

![mAP YOLO V5](https://github.com/jojansky/cap-cv2/blob/39b063194980091ee7bdffa8184e3bf1797b0e43/images/images%20and%20graphs%20-%20Yolo%20SSD%20and%20RCNN/yolov5%20classification%20loss%20metrics%20on%20test%20images.png)

![mAP YOLO V5](https://github.com/jojansky/cap-cv2/blob/39b063194980091ee7bdffa8184e3bf1797b0e43/images/images%20and%20graphs%20-%20Yolo%20SSD%20and%20RCNN/yolov5%20classification%20loss%20metrics%20on%20train%20images.png)


## 5.Comparison to benchmark
_How does your final solution compare to the benchmark you laid out at the outset? Did you improve on the benchmark? Why or why not?_
As explained the model did achieve the benchmark that was laid out on the outset. There is scope for further improvement of the model. 
The model could be tuned for the hyper parameters. Following were the reasons for not tuning the model further: 
1. The baseline performance was reached with the smallest pre-trained model (YOLOV5s)
2. Since the dataset was huge, it took huge amount of computational power to perform the experiments. The cloud GPU was exhausted. Hence better hardware must be used used for hyper parameter training.


## 6.Visualizations
Following are the train and validation set results achieved with YOLOV5:

### F1 Curve 
![F1 Curve](https://github.com/jojansky/cap-cv2/blob/0f5c686838e654e90a13ca63079b9bba82d64ef5/yolo_car_class_det5/F1_curve.png)

### PR Curve
![PR Curve](https://github.com/jojansky/cap-cv2/blob/0f5c686838e654e90a13ca63079b9bba82d64ef5/yolo_car_class_det5/PR_curve.png)

### P Curve
![P Curve](https://github.com/jojansky/cap-cv2/blob/0f5c686838e654e90a13ca63079b9bba82d64ef5/yolo_car_class_det5/P_curve.png)

### R Curve
![R Curve](https://github.com/jojansky/cap-cv2/blob/0f5c686838e654e90a13ca63079b9bba82d64ef5/yolo_car_class_det5/R_curve.png)

### Confusion Matrix
![R Curve](https://github.com/jojansky/cap-cv2/blob/0f5c686838e654e90a13ca63079b9bba82d64ef5/yolo_car_class_det5/confusion_matrix.png)

### Example predictions 
#### Batch 1
##### Labels
![Labels](https://github.com/jojansky/cap-cv2/blob/0f5c686838e654e90a13ca63079b9bba82d64ef5/yolo_car_class_det5/val_batch0_labels.jpg)
##### Predictions
![Predictions](https://github.com/jojansky/cap-cv2/blob/0f5c686838e654e90a13ca63079b9bba82d64ef5/yolo_car_class_det5/val_batch0_pred.jpg)

#### Batch 2
##### Labels
![Labels](https://github.com/jojansky/cap-cv2/blob/0f5c686838e654e90a13ca63079b9bba82d64ef5/yolo_car_class_det5/val_batch1_labels.jpg)
##### Predictions
![Predictions](https://github.com/jojansky/cap-cv2/blob/0f5c686838e654e90a13ca63079b9bba82d64ef5/yolo_car_class_det5/val_batch1_pred.jpg)

#### Batch 3
##### Labels
![Labels](https://github.com/jojansky/cap-cv2/blob/0f5c686838e654e90a13ca63079b9bba82d64ef5/yolo_car_class_det5/val_batch2_labels.jpg)
##### Predictions
![Predictions](https://github.com/jojansky/cap-cv2/blob/0f5c686838e654e90a13ca63079b9bba82d64ef5/yolo_car_class_det5/val_batch2_pred.jpg)


## 7.Implications
_How   does   your   solution   affect   the   problem   in   the   domain   or   business?   What recommendations would you make, and with what level of confidence?_

Following two use case to explain the implication of the model on the business domain. 

### Used Car Portal
By using the model to detect the make, year and the model of the car, whenever an user uploads the photo suggestions can be provided. This will make the process of putting a car for sale much easier. By making this easier for the user(seller), the user would recommend this to others. Also, there would be many cars to choose from for a potential car buyer. Even if the seller is not sure about the metadata, we can complete the metadata for him. 

Car buyers can be shown related cars with similar make and model. This will increase the options to choose from for the buyer. This will incentivize the buyer to spend more time and look at the cars. 

### Car Garage
By using the model, the car garage software system can automatically detect the make, model and the year of the car. This will help the car garage application to automatically fetch all the metadata for the detected make and model of the car. For example, when a car comes to the garage, the make, model and other meta data of the car is fed manually into the software. The details like wheel balancing, wheel aligner, are specific for each make and the model and year of the car.

However, with this model, that can be automated. This will lead to quicker servicing of the cars. This will also reduce the manual errors. With the manual process, the technician competency plays a huge role. However, by automating this through the model, the dependency of the technician's competency is removed.

The current solution will give 90 +/-5 level of confidence.

## 8.Limitations
_What are the limitations of your solution? Where does your model fall short in the real world? What can you do to enhance the solution?_
1. The accuracy of the model is around 92% . This would be fine for many use cases identified earlier. However, if the use case demands higher accuracy, then further tuning of the model is required or we can use multi-stage detection algorithm like faster RCNN.
1. One class per image would be detected. Since the input contained only one classification for each image, the training was done on single classification per each image.

## 9.Closing Reflections

The importance is the data, and the amount of processing power required to do the computation.


Major learnings from the process:
1. The process and the methodology is very important to identifying the best model.
1. The processing power required to process around 16k images is non trivial. 
1. Significant budget must be appropriated for quality hardware, or a GPU based cloud solution. 
1. Deployment of the model is equally important to provide a better experience to the user. Hence, metrics related to real time processing like inference speed must be one of the important parameters tracked. 
1. Single shot methods like YOLOV5 provides comparatively better performance compared to the other algorithms available.
1. A two tiered approach could be used in the future. Since the images under each class was not same, there could be a two tiered approach, where a model would classify the images which has high data, and if there is no match it is passed across to another model that detects the object among classes that has less data. 


Following things would be done differently.
1. Choose an algorithm earlier in the process. Ideally before tuning the algorithms. This would essentially mean that more experimentations could be done  to choose the best hyperparameter as well as the best pre-trained model for the algorithm. Though this might not provide marginal gains, however it would be able to give a further better model. 