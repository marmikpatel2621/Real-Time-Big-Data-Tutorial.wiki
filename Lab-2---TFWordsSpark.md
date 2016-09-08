## Problem Statement:
### Find the Term Frequency for the given text file, count the number of unique terms. Also, list top N words and also words which have frequency greater than Threshold.

* **Input:**
Here is the screenshot of Text file which is input for the program.

![input](https://github.com/marmikpatel2621/Real-Time-Big-Data-Tutorial/blob/master/Lab%202%20-%20SparkTF/Documentation/input.PNG)

* **Workflow:**
The program progresses as shown in given image.

![workflow](https://github.com/marmikpatel2621/Real-Time-Big-Data-Tutorial/blob/master/Lab%202%20-%20SparkTF/Documentation/Drawing1.jpg)

* **Code Snippet:**
Code for the above workflow is given in the following image. Here I have used spark Transformation such as *map, ReduceByKey, filter* and spark Actions such as *count, take, first*.

![code](https://github.com/marmikpatel2621/Real-Time-Big-Data-Tutorial/blob/master/Lab%202%20-%20SparkTF/Documentation/code.PNG)

* **Output**

**1. Term Frequency of Words:**

![tf](https://github.com/marmikpatel2621/Real-Time-Big-Data-Tutorial/blob/master/Lab%202%20-%20SparkTF/Documentation/outputTF.PNG)

**2. Words with TF > 0.7:**

![0.7](https://github.com/marmikpatel2621/Real-Time-Big-Data-Tutorial/blob/master/Lab%202%20-%20SparkTF/Documentation/ouput0.7.PNG)

**3. Count of Words and Top 20 words:**

![count](https://github.com/marmikpatel2621/Real-Time-Big-Data-Tutorial/blob/master/Lab%202%20-%20SparkTF/Documentation/output.PNG)

