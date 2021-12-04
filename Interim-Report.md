## Summary of the problem statement
_every good abstract describes briefly what as intended at the outset, and summarizes findings and implications_

The objective is to build a car classification model with GUI. When an image is input through the GUI, the model would draw a bounding box and provide information about the make and the model of the car. The dataset used to train the model is Stanford Car Dataset. It contains multiple attributes about the car that can be used to classify it.

This application be used to identify cars from images that has application across different fields like - crime investigation, used car portals, journalism, etc.

## Summary of the Approach to EDA and Pre-processing
_Include any insightful visualization you have teased out of the data. If you have identified particularly meaningful features, interactions or summary data, share them and explain what you noticed._

_Visual displays are powerful when used well, so think carefully about what information the display conveys._


Following is the approach to the Visualization: 
1. Exploring the data set / folder structure to understand how to parse the information.
1. Parsing the boudingbox information provided.
1. Balance of the dataset (split between test and train)
1. Different labels available 
1. Resolution / metadata of the images
1. Detecting multiple cars.
1. Display multiple photos to help in eyeballing. 
    1. Eyeballing to see if photos of the cars cover all the sides. 
    1. Check if all angles are covered - from top / bottom, etc.



## Deciding Models and Model Building 
_Based on the nature of the problem, decide what algorithms will be suitable and why ? Experiment with different algorithms and get the performance of each algorithm._

Based on the problem statement following approaches / algorithms can be used: 
1. CNN Based Model
1. Fast - RCNN Based Model
1. YOLO Based Model

### Reasons for Choosing YOLO
Following are the major reasons for choosing YOLO: 
1. Since it is real time, we need the algorithm to be fast. 
1. It is faster, since it is oneshot alogrithm - the region proposals are removed.
1. Since we do not have images in which the object is very small, the biggest issue of YOLO would not be a problem for this dataset. 


### Reasons for choosing RCNN

## How to improve your model performance
_What are the approaches you can take to improve your model? Can you do some feature selection, data manipulation and model improvements._

The model performance could be improved with the following: 
1. Data Augmentation - different techniques like cropping, padding, and horizontal flipping, which are commonly used to train large neural networks
1. Moving it to cloud - By moving the CNN to cloud using something like databricks architecture, we could do wonders. 
1. Deploying an cloud based piplelines that allow us to quickly experiment with different CNNs. 

