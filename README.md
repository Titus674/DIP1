# Image-Handling-and-Pixel-Transformations-Using-OpenCV 
### Name : Titus Ratna Kumar Karivella 
### Register number : 212224230292
## AIM:
Write a Python program using OpenCV that performs the following tasks:

1) Read and Display an Image.  
2) Adjust the brightness of an image.  
3) Modify the image contrast.  
4) Generate a third image using bitwise operations.

## Software Required:
- Anaconda - Python 3.7
- Jupyter Notebook (for interactive development and execution)

## Algorithm:
### Step 1:
Load an image from your local directory and display it.

### Step 2:
Create a matrix of ones (with data type float64) to adjust brightness.

### Step 3:
Create brighter and darker images by adding and subtracting the matrix from the original image.  
Display the original, brighter, and darker images.

### Step 4:
Modify the image contrast by creating two higher contrast images using scaling factors of 1.1 and 1.2 (without overflow fix).  
Display the original, lower contrast, and higher contrast images.

### Step 5:
Split the image (boy.jpg) into B, G, R components and display the channels

## Program Developed By:
### Name : Titus Ratna Kumar Karivella 
### Register number : 212224230292


  ### Ex. No. 01

### **Step 1: Read and Display Image**
```python
import cv2
import matplotlib.pyplot as plt
img = cv2.imread('vr46.png', cv2.IMREAD_COLOR)
img_rgb = cv2.cvtColor(img, cv2.COLOR_BGR2RGB)
plt.imshow(img_rgb, cmap='viridis')  
plt.title("Original Image")
plt.axis('off')  
plt.show()
```
### **Step 2: Draw a Line**
```python
line_img = cv2.line(img_rgb, (0, 0), (768, 600), (255, 0, 0), 2)
plt.imshow(line_img, cmap='viridis')  
plt.title("Image with Line")
plt.axis('off')  
plt.show()
```

### **Step 3: Draw a Circle**
```python
circle_img = cv2.circle(img_rgb,(400,300),150,(255,0,0),10)
plt.imshow(circle_img, cmap='viridis')  
plt.title("Image with Circle")
plt.axis('off')  
plt.show()
```

### **Step 4: Draw a Rectangle**
```python
rectangle_img = cv2.rectangle(img_rgb, (0, 0), (768, 600), (0, 0, 255), 10)
plt.imshow(rectangle_img, cmap='viridis')  
plt.title("Image with Rectangle")
plt.axis('off')  
plt.show()
```

### **Step 5: Add Text**
```python
text_img = cv2.putText(img_rgb, "OpenCV Drawing", (10, 30), cv2.FONT_HERSHEY_SIMPLEX, 1, (255, 255, 255), 10)
plt.imshow(text_img, cmap='viridis')  
plt.title("Image with Text")
plt.axis('off')  
plt.show()
```

### **Step 6: Convert RGB to HSV**
```python
image_hsv = cv2.cvtColor(image_rgb, cv2.COLOR_RGB2HSV)
plt.imshow(image_hsv)
plt.title("HSV Image")
plt.axis("off")
```
### **Step 7: Convert RGB to Gray**
```python
image_gray = cv2.cvtColor(image_rgb, cv2.COLOR_RGB2GRAY)
plt.imshow(image_gray, cmap='gray')
plt.title("Grayscale Image")
plt.axis("off")
```
### **Step 8: Convert RGB to YCrCb**
```python
image_ycrcb = cv2.cvtColor(image_rgb, cv2.COLOR_RGB2YCrCb)
plt.imshow(image_ycrcb)
plt.title("YCrCb Image")
plt.axis("off")
```
### **Step 9: Convert HSV back to RGB**
```python
image_hsv_to_rgb = cv2.cvtColor(image_hsv, cv2.COLOR_HSV2RGB)
plt.imshow(image_hsv_to_rgb)
plt.title("HSV to RGB Image")
plt.axis("off")
```

### **Step 10: Modify Pixel Block**
```python
image[200:500, 200:500] = [255, 255, 255]
image_rgb = cv2.cvtColor(image, cv2.COLOR_BGR2RGB)
plt.imshow(image_rgb)
plt.title("Image with 300x300 White Block")
plt.axis("off")
plt.show()
```

### **Step 11: Resize Image**
```python
resized_image = cv2.resize(image, (768 // 2, 600 // 2))
resized_image_rgb = cv2.cvtColor(resized_image, cv2.COLOR_BGR2RGB)
plt.imshow(resized_image_rgb)
plt.title("Resized Image (Half Size)")
plt.axis("off")
plt.show()
```

### **Step 12: Crop ROI**
```python
roi = image[50:350, 50:350]
roi_rgb = cv2.cvtColor(roi, cv2.COLOR_BGR2RGB)
plt.imshow(roi_rgb)
plt.title("Cropped Region of Interest (ROI)")
plt.axis("off")
plt.show()
```

### **Step 13: Flip Horizontally**
```python
image = cv2.imread('vr46.png')
flipped_horizontally = cv2.flip(image, 1)
flipped_horizontally_rgb = cv2.cvtColor(flipped_horizontally, cv2.COLOR_BGR2RGB)
plt.imshow(flipped_horizontally_rgb)
plt.title("Flipped Horizontally")
plt.axis("off")
```

### **Step 14: Flip Vertically**
```python
flipped_vertically = cv2.flip(image, 0)
flipped_vertically_rgb = cv2.cvtColor(flipped_vertically, cv2.COLOR_BGR2RGB)
plt.imshow(flipped_vertically_rgb)
plt.title("Flipped Vertically")
plt.axis("off")
```

## Output:
### Original Image
<img width="364" height="501" alt="image" src="https://github.com/user-attachments/assets/1a121715-d767-4fb5-b490-b61d49b91e7c" />

### Image with Line
<img width="402" height="499" alt="image" src="https://github.com/user-attachments/assets/8359010d-8298-43a7-8bf3-8cddd22b3677" />


### Image with Circle

<img width="379" height="494" alt="image" src="https://github.com/user-attachments/assets/0f8afca7-b06c-4edb-95a7-8205f7e00f51" />

### Image with Rectangle
<img width="408" height="517" alt="image" src="https://github.com/user-attachments/assets/1bad517e-a3ed-48fe-adb8-10ab2b188236" />

### Image with Text
<img width="363" height="492" alt="image" src="https://github.com/user-attachments/assets/b522f50f-a635-4f73-ba0d-3e732495dd5c" />


### HSV, Gray and YCrCb Images

<img width="368" height="498" alt="image" src="https://github.com/user-attachments/assets/1ebc324b-3aba-421a-9fd5-7f7e7f8eaace" />


<img width="405" height="511" alt="image" src="https://github.com/user-attachments/assets/8e00f5cd-e933-4c2f-b556-52cbdc4d845a" />

<img width="418" height="517" alt="image" src="https://github.com/user-attachments/assets/eaef6fe2-4e3d-4e13-b40e-62cb7a649eb4" />


<img width="394" height="527" alt="image" src="https://github.com/user-attachments/assets/69c58cc9-4fb4-44de-b37b-d130e590be55" />

<img width="448" height="509" alt="image" src="https://github.com/user-attachments/assets/983cf38c-3072-49be-80b1-6ff3f50f013b" />



### Resized Image

<img width="623" height="508" alt="image" src="https://github.com/user-attachments/assets/bb176c58-c562-4982-99f0-aa7145498c72" />



### Cropped ROI

<img width="538" height="530" alt="image" src="https://github.com/user-attachments/assets/6098c09e-9ae3-47ae-b28c-296f6dd897a9" />


### Flipped Images

<img width="379" height="512" alt="image" src="https://github.com/user-attachments/assets/a23278a2-9194-4e0d-ab64-039ebed1c0b0" />


<img width="359" height="499" alt="image" src="https://github.com/user-attachments/assets/193aa810-d5bc-4402-9f38-375194198207" />



## Result:
Thus, the images were read, displayed, brightness and contrast adjustments were made, and bitwise operations were performed successfully using the Python program.


