## Problem Statement:
### Generate the frames from the video and detects keyframes for the video. Reconstruct video using keyframe.

* **Input:**
Input is the video of *Heart Attack*.

* **Code Snippet:**
Code for the above workflow is given in the following image. Here I have used spark Transformation such as *map, ReduceByKey, filter* and spark Actions such as *count, take, first*.

![code](https://github.com/marmikpatel2621/Real-Time-Big-Data-Tutorial/blob/master/Lab%203%20-%20Video%20Reconstruction/Documentation/Code.PNG)

* **Output**

**1. Metadata Extraction:**

![tf](https://github.com/marmikpatel2621/Real-Time-Big-Data-Tutorial/blob/master/Lab%203%20-%20Video%20Reconstruction/Documentation/Metadata.PNG)

**2. Reconstructed Video:**

![0.7](https://github.com/marmikpatel2621/Real-Time-Big-Data-Tutorial/blob/master/Lab%203%20-%20Video%20Reconstruction/Documentation/Video.PNG)
