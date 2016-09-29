## Problem Statement:
### Extract the SHIFT features of video using model data and classification of these features using Decision Tree and Random Forest machine learning algorithm
#### Task 1 : Generate feature vector for input video using model data.
* **Model:** 
   - **Transformation Model:** RobustHomographyEstimator
   - **Key Point Detection Model:** calculateIntensityNTSC

* **Input Data:** 
   - **Model Data:** Images of brain cancer, lung cancer, stomach cancer, throat cancer
   - **Sample Data:** Video of brain & lung cancer

* **Code Snippet:**

 ![](https://github.com/marmikpatel2621/Real-Time-Big-Data-Tutorial/blob/master/Lab%205%20-%20Feature%20Extraction/Documentation/13.PNG)

* **Explanation:**
First create sample model using images and then using matcher matches the video data with model. If model matches with video, draw the key points on the video and draw bounding box with matcher text.

* **Output:**
  1. Key Point Matches
![](https://github.com/marmikpatel2621/Real-Time-Big-Data-Tutorial/blob/master/Lab%205%20-%20Feature%20Extraction/Documentation/1.png)
  2. Bounding Box and Text Annotation for Lung Cancer (I)
![](https://github.com/marmikpatel2621/Real-Time-Big-Data-Tutorial/blob/master/Lab%205%20-%20Feature%20Extraction/Documentation/2.png)
  3. Bounding Box and Text Annotation for Lung Cancer (II)
![](https://github.com/marmikpatel2621/Real-Time-Big-Data-Tutorial/blob/master/Lab%205%20-%20Feature%20Extraction/Documentation/3.png)
  4. Bounding Box and Text Annotation for Lung Cancer (III)
![](https://github.com/marmikpatel2621/Real-Time-Big-Data-Tutorial/blob/master/Lab%205%20-%20Feature%20Extraction/Documentation/10.png)
  5. Bounding Box and Text Annotation for Brain Cancer (I)
![](https://github.com/marmikpatel2621/Real-Time-Big-Data-Tutorial/blob/master/Lab%205%20-%20Feature%20Extraction/Documentation/11.png)
  6. Bounding Box and Text Annotation for Brain Cancer (II)
![](https://github.com/marmikpatel2621/Real-Time-Big-Data-Tutorial/blob/master/Lab%205%20-%20Feature%20Extraction/Documentation/12.png)
  7. Feature Vector for Input and Video
![](https://github.com/marmikpatel2621/Real-Time-Big-Data-Tutorial/blob/master/Lab%205%20-%20Feature%20Extraction/Documentation/featureInOut.PNG)
  8. Feature Vector for Sample Video
![](https://github.com/marmikpatel2621/Real-Time-Big-Data-Tutorial/blob/master/Lab%205%20-%20Feature%20Extraction/Documentation/featureVideo.PNG)

#### Task 2 : Image Classification Using Random Forest & Decision Tree
* **Input:** 
   Feature Vectors generated using task1.
* **Training Data:**
   Feature Vector for images of brain cancer, lung cancer, stomach cancer, throat cancer
* **Testing Data:**
  Feature Vector of sample video.
* **Output:**
  1. Output of Decision Tree
![](https://github.com/marmikpatel2621/Real-Time-Big-Data-Tutorial/blob/master/Lab%205%20-%20Feature%20Extraction/Documentation/desicion%20tree.PNG)
  2. Output of Random Forest
![](https://github.com/marmikpatel2621/Real-Time-Big-Data-Tutorial/blob/master/Lab%205%20-%20Feature%20Extraction/Documentation/random.PNG)





