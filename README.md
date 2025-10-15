# Implementation-of-Erosion-and-Dilation
## Aim
To implement Erosion and Dilation using Python and OpenCV.
## Software Required
1. Anaconda - Python 3.7
2. OpenCV
## Algorithm:
### Step1:
<br>
Import the neccesary packages.



### Step2:
<br>
Create the text using cv2.putText().


### Step3:
<br>
Create the Structuting element.



### Step4:
<br>
Erode the image.


### Step5:
<br>
Dilate the image.

 
## Program:

```
Developed By : Krishna Prasad S
Register No. : 212223230108
```

``` Python

# Import the necessary packages
import cv2
import numpy as np
from matplotlib import pyplot as plt

# Create a blank black image
img = np.ones((600, 600))
plt.imshow(img, cmap='gray')

# Create the Text using cv2.putText
def load():
    cv2.putText(img, text='DIPT', org=(35, 370), fontFace=cv2.FONT_HERSHEY_SIMPLEX, fontScale=8, color=(255, 255, 255), thickness=35)

def display_img():
    plt.imshow(img,cmap='gray')

load()
display_img()

# Create the structuring element
kernal = np.ones((3,3))

# Erode the image
ero = cv2.erode(img, kernal,iterations=10)
plt.imshow(ero,cmap='gray')

# Dilate the image
dil = cv2.dilate(img,kernal,iterations=7)
plt.imshow(dil,cmap='gray')

```
## Output:

### Display the input Image

![alt text](input.png)
![alt text](input2.png)

### Display the Eroded Image

![alt text](erode.png)

### Display the Dilated Image

![alt text](dilate.png)

## Result
Thus the generated text image is eroded and dilated using python and OpenCV.
