## Problem Statement:
### Extract the SHIFT features of video and implement face and edge detection using openImaj for video
#### Task 1 : Extraction SHIFT Features from video and comparison of two intensity models

* **Model**
  - **Transformation Model:** RobustAffineTransformEstimator
  - **Key Point Detection Model:** calculateIntensityNTSC_LUT, calculateIntensity
* **Input:** Live video from webcame
* **Code Snippets:**
  - **Transformation Model:**
![](https://github.com/marmikpatel2621/Real-Time-Big-Data-Tutorial/blob/master/Lab%204%20-%20Video%20Processing/Documentation/code1.png)

  - **Intensity Model & Key Point Detection:**
![](https://github.com/marmikpatel2621/Real-Time-Big-Data-Tutorial/blob/master/Lab%204%20-%20Video%20Processing/Documentation/code2.png)

* **Output:**
  1. Basic GUI
![](https://github.com/marmikpatel2621/Real-Time-Big-Data-Tutorial/blob/master/Lab%204%20-%20Video%20Processing/Documentation/image1.png)
  2. Image Selection for comparison (1)
![](https://github.com/marmikpatel2621/Real-Time-Big-Data-Tutorial/blob/master/Lab%204%20-%20Video%20Processing/Documentation/image2.png)
  3. Image Selection for comparison (2)
![](https://github.com/marmikpatel2621/Real-Time-Big-Data-Tutorial/blob/master/Lab%204%20-%20Video%20Processing/Documentation/image3.png)
  4. Shift Feature Extraction for two models (1)
![](https://github.com/marmikpatel2621/Real-Time-Big-Data-Tutorial/blob/master/Lab%204%20-%20Video%20Processing/Documentation/image4.png)
  5. Shift Feature Extraction for two models (2)
![](https://github.com/marmikpatel2621/Real-Time-Big-Data-Tutorial/blob/master/Lab%204%20-%20Video%20Processing/Documentation/image5.png)
  6. Shift Feature Extraction for two models (3)
![](https://github.com/marmikpatel2621/Real-Time-Big-Data-Tutorial/blob/master/Lab%204%20-%20Video%20Processing/Documentation/image6.png)
  7. Shift Feature Extraction for two models (4)
![](https://github.com/marmikpatel2621/Real-Time-Big-Data-Tutorial/blob/master/Lab%204%20-%20Video%20Processing/Documentation/image7.png)

#### Task 2 : Face Detection 
* **Input:** Live video from webcame or Video from file

* **Output:** 
  1. Face Detection
![](https://github.com/marmikpatel2621/Real-Time-Big-Data-Tutorial/blob/master/Lab%204%20-%20Video%20Processing/Documentation/imagev2.png)
  2. Facial Key Point Detection
![](https://github.com/marmikpatel2621/Real-Time-Big-Data-Tutorial/blob/master/Lab%204%20-%20Video%20Processing/Documentation/imagev7.png)
  3. Video Annotation
![](https://github.com/marmikpatel2621/Real-Time-Big-Data-Tutorial/blob/master/Lab%204%20-%20Video%20Processing/Documentation/imagev6.png)

#### Contribution:
* **Marmik:** Worked on the SHIFT feature extraction
* **Arunit:** Worked on face detection
