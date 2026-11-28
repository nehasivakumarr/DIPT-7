# ROUGH TRANSFORM
## Aim
To implement a basic lane detection pipeline using OpenCV by completing missing code segments at specified locations.
## Software Used
- Anaconda – Python 3.7
- Jupyter Notebook / VS Code
- OpenCV (cv2)
- NumPy
- Matplotlib

## Algorithm

### Step 1: Start and Import Libraries
Start the program and import the required Python libraries: `cv2` (OpenCV), `numpy`, and `matplotlib.pyplot`.

### Step 2: Load the Input Image
Read the target image (`NEHA IMAGE.jpeg`) from the file path using the `cv2.imread()` function.

### Step 3: Convert Image to Grayscale
Convert the loaded BGR color image into a single-channel grayscale image using `cv2.cvtColor()` with the `cv2.COLOR_BGR2GRAY` flag.

### Step 4: Detect Edges using Canny Edge Detector
Apply the `cv2.Canny()` function to the grayscale image with lower threshold `50` and upper threshold `150` to extract edge pixels.

### Step 5: Detect Lines using Probabilistic Hough Transform
Pass the edge-detected binary image into `cv2.HoughLinesP()` with distance resolution `1`, angle resolution `np.pi / 180`, vote threshold `100`, `minLineLength=50`, and `maxLineGap=10` to find the endpoint coordinates `(x1, y1, x2, y2)` of straight line segments.

### Step 6: Draw Detected Lines on the Original Image
Check if any lines are detected (`lines is not None`). Iterate through each set of line coordinates and draw green lines (`(0, 255, 0)`) of thickness `2` on the original image using `cv2.line()`.

### Step 7: Display Output and Stop
Convert the final image from BGR to RGB color format, display the results using `plt.imshow()`, and terminate the program.

## Program

#### Developed by
Name: NEHA S
Register number: 212225100030
```
import cv2
import numpy as np
import matplotlib.pyplot as plt
# Step 2: Load the image using imread() from cv2 module
image = cv2.imread('NEHA IMAGE.jpeg')  # Replace 'image.jpg' with your image path
# Step 3: Convert the image to grayscale
gray_image = cv2.cvtColor(image, cv2.COLOR_BGR2GRAY)
# Input image and grayscale image
plt.imshow(cv2.cvtColor(image, cv2.COLOR_BGR2RGB))  # Convert image to RGB for displaying
plt.title("Input Image")
plt.axis('off')
```

<img width="245" height="335" alt="image" src="https://github.com/user-attachments/assets/3500a511-bac2-40e3-9b4b-00d8f7c79fc4" />

```
plt.imshow(gray_image, cmap='gray')
plt.title("Grayscale Image")
plt.axis('off')
```

<img width="240" height="332" alt="image" src="https://github.com/user-attachments/assets/4f0cb317-8e17-4c93-92af-e48e364e05cb" />

```
# Step 4: Using Canny operator from cv2, detect the edges of the image
edges = cv2.Canny(gray_image, 50, 150)  # Canny edge detection with threshold values 50 and 150
# Canny Edge Detector output
plt.imshow(edges, cmap='gray')
plt.title("Canny Edge Detector")
plt.axis('off')
```

<img width="273" height="345" alt="image" src="https://github.com/user-attachments/assets/92c84ced-5e66-4729-ac25-4e8f6a8db0ac" />


```
# Step 5: Using the HoughLinesP(), detect the Line coordinates for every point in the image
# The parameters of HoughLinesP are: image, resolution, threshold, minLineLength, maxLineGap

lines = cv2.HoughLinesP(edges, 1, np.pi / 180, 100, minLineLength=50, maxLineGap=10)
# Step 6: Draw the detected lines on the original image

if lines is not None:
    for x1, y1, x2, y2 in lines.reshape(-1, 4):
        cv2.line(image, (x1, y1), (x2, y2), (0, 255, 0), 2)
# Display the result of Hough Transform (Image with lines)
plt.imshow(cv2.cvtColor(image, cv2.COLOR_BGR2RGB))  # Image with lines drawn
plt.title("Result of Hough Transform")
plt.axis('off')
```

<img width="225" height="336" alt="image" src="https://github.com/user-attachments/assets/e25e4da5-1229-4768-b785-aade3a7b1135" />

## Result
Thus, the lane detection pipeline is successfully implemented by completing the missing code sections. The system detects and highlights lane lines effectively.





