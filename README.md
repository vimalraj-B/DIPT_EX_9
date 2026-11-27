# Ex.No:9-IMPLEMENTATION OF EROSION AND DILATION

### AIM : 
To implement morphological image processing operations such as Erosion and Dilation using Python and OpenCV.
### Developed By : VIMALRAJ B
### Register Number : 212224230304
### PROCEDURE :
1. Open Jupyter Notebook and import the required libraries: OpenCV, NumPy, and Matplotlib.
2. Create a blank image using NumPy.
3. Add text to the image using the cv2.putText() function.
4. Display the input image using Matplotlib.
5. Create a 3×3 square kernel using NumPy.
6. Apply Erosion using the cv2.erode() function to shrink the text.
7. Display the eroded image.
8. Apply Dilation using the cv2.dilate() function to expand the text.
9. Display the dilated image and compare the results.

### PROGRAM :
```python
import cv2
import numpy as np
import matplotlib.pyplot as plt
# Create a blank image
image = np.zeros((500, 500, 3), dtype=np.uint8)
# Add text on the image using cv2.putText
font = cv2.FONT_HERSHEY_SIMPLEX
cv2.putText(image, 'VIMALRAJ B', (150, 250), font, 1, (255, 255, 255), 2, cv2.LINE_AA)
# Display the input image
plt.imshow(cv2.cvtColor(image, cv2.COLOR_BGR2RGB))  # Convert BGR to RGB for displaying
plt.title("Input Image with Text")
plt.axis('on')
# Create a simple square kernel (3x3)
kernel = np.ones((3, 3), np.uint8)
# Apply erosion (shrinking effect)
eroded_image = cv2.erode(image, kernel, iterations=1)
# Display the eroded image
plt.imshow(cv2.cvtColor(eroded_image, cv2.COLOR_BGR2RGB))  # Convert BGR to RGB
plt.title("Eroded Image")
plt.axis('on')
# Apply dilation (expanding effect)
dilated_image = cv2.dilate(image, kernel, iterations=1)
# Display the dilated image
plt.imshow(cv2.cvtColor(dilated_image, cv2.COLOR_BGR2RGB))  # Convert BGR to RGB
plt.title("Dilated Image")
plt.axis('on')
```
### OUTPUT :
### Input image with text
<img width="445" height="425" alt="image" src="https://github.com/user-attachments/assets/66b7ee1e-4600-47e4-a214-a192059430ed" />

### Eroded Image
<img width="446" height="427" alt="image" src="https://github.com/user-attachments/assets/c9bc7784-db36-4287-82e9-0298fc207076" />

### Dilated Image
<img width="465" height="428" alt="image" src="https://github.com/user-attachments/assets/af77faa7-da11-445c-9cbb-f0cb3dc82c68" />

### RESULT :
Thus, the morphological image processing operations Erosion and Dilation were successfully implemented using Python and OpenCV, and the output images were displayed.
