## Problem Statement:
### Generate the frames from the video and detects keyframes for the video. Reconstruct video using keyframe.

* **Input:**
Input is the video of *Heart Attack*.

* **Code Snippet:**
Code is almost same as the tutorial, I just changed it little bit by combining the video construction in Key Frame Detection part.

![code](https://github.com/marmikpatel2621/Real-Time-Big-Data-Tutorial/blob/master/Lab%203%20-%20Video%20Reconstruction/Documentation/Code.PNG)

* **Output**

**1. Metadata Extraction:**

![tf](https://github.com/marmikpatel2621/Real-Time-Big-Data-Tutorial/blob/master/Lab%203%20-%20Video%20Reconstruction/Documentation/Metadata.PNG)

**2. Reconstructed Video:**

![0.7](https://github.com/marmikpatel2621/Real-Time-Big-Data-Tutorial/blob/master/Lab%203%20-%20Video%20Reconstruction/Documentation/Video.PNG)

* **Doubts**

1. Is there any way to create video using frames as in this code we are rendering images. There should be way to create way which can be saved to storage media.
2. If video size is large, it cannot process the video, what can be done for that?
3. Clarifai API requires data to be stored at some place on network, so it is quite difficult to regenerate it again.
