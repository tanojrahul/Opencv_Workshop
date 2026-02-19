# 🖼️ OpenCV Image Processing Workshop

<div align="center">

![OpenCV](https://img.shields.io/badge/OpenCV-4.5+-green?style=for-the-badge&logo=opencv)
![Python](https://img.shields.io/badge/Python-3.7+-blue?style=for-the-badge&logo=python)
![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-orange?style=for-the-badge&logo=jupyter)

**A comprehensive hands-on workshop for learning image processing with OpenCV**

</div>

---

## 📚 Workshop Overview

This workshop is designed for degree students to learn image processing fundamentals using Python and OpenCV. The content is organized into 5 interactive sessions, progressing from basics to real-time applications.

### 🎯 What You'll Learn

- ✅ Image loading, display, and manipulation
- ✅ Color spaces and histogram analysis
- ✅ Image filtering and edge detection
- ✅ Morphological operations
- ✅ Contour detection and shape recognition
- ✅ Real-time video processing

---

## 📁 Workshop Structure

```
Opencv_Workshop/
│
├── 📓 Session_01_Introduction_and_Setup.ipynb
├── 📓 Session_02_Basic_Image_Operations.ipynb
├── 📓 Session_03_Color_Spaces_and_Histograms.ipynb
├── 📓 Session_04_Filtering_and_Edge_Detection.ipynb
├── 📓 Session_05_Contours_and_Video.ipynb
│
├── 📁 images/                  # Sample images for exercises
├── 📁 outputs/                 # Save your processed images here
│
├── 📄 requirements.txt         # Python dependencies
├── 📄 README.md               # This file
│
└── 🐍 Standalone Scripts (generated in Session 5):
    ├── webcam_basic.py
    ├── color_tracker.py
    └── edge_detection_webcam.py
```

---

## 📋 Session Details

### 📘 Session 1: Introduction & Setup
**Duration:** ~45 minutes

| Topic | Description |
|-------|-------------|
| What is OpenCV? | History, features, and applications |
| Environment Setup | Installing dependencies |
| Loading Images | `cv2.imread()` with different flags |
| Image Properties | Shape, dtype, channels |
| Saving Images | Different formats and quality settings |

**Key Functions:** `cv2.imread()`, `cv2.imwrite()`, `cv2.cvtColor()`

---

### 📘 Session 2: Basic Image Operations
**Duration:** ~60 minutes

| Topic | Description |
|-------|-------------|
| Resizing | Scale and resize with interpolation |
| Cropping | Region of Interest (ROI) extraction |
| Rotating | 90° rotations and custom angles |
| Flipping | Horizontal, vertical, both axes |
| Drawing | Shapes, lines, text on images |
| Arithmetic | Image addition, blending |

**Key Functions:** `cv2.resize()`, `cv2.rotate()`, `cv2.flip()`, `cv2.rectangle()`, `cv2.putText()`, `cv2.addWeighted()`

---

### 📘 Session 3: Color Spaces & Histograms
**Duration:** ~60 minutes

| Topic | Description |
|-------|-------------|
| Color Spaces | BGR, RGB, HSV, Grayscale |
| Channel Operations | Split, merge, swap channels |
| Color Masking | Detect specific colors using HSV |
| Histograms | Visualize pixel distribution |
| Equalization | Improve image contrast |

**Key Functions:** `cv2.cvtColor()`, `cv2.split()`, `cv2.merge()`, `cv2.inRange()`, `cv2.calcHist()`, `cv2.equalizeHist()`

---

### 📘 Session 4: Filtering & Edge Detection
**Duration:** ~75 minutes

| Topic | Description |
|-------|-------------|
| Kernels | Understanding convolution |
| Blurring | Gaussian, Median, Bilateral |
| Sharpening | Custom kernels |
| Edge Detection | Sobel, Laplacian, Canny |
| Thresholding | Simple, Adaptive, Otsu |
| Morphology | Erosion, Dilation, Opening, Closing |

**Key Functions:** `cv2.GaussianBlur()`, `cv2.Canny()`, `cv2.threshold()`, `cv2.erode()`, `cv2.dilate()`, `cv2.morphologyEx()`

---

### 📘 Session 5: Contours & Real-time Video
**Duration:** ~75 minutes

| Topic | Description |
|-------|-------------|
| Contours | Find and draw contours |
| Properties | Area, perimeter, centroid |
| Shape Detection | Automatic shape recognition |
| Video Capture | Webcam access |
| Real-time Processing | Live filters and tracking |
| Color Tracking | Track colored objects |

**Key Functions:** `cv2.findContours()`, `cv2.drawContours()`, `cv2.approxPolyDP()`, `cv2.VideoCapture()`, `cv2.imshow()`

---

## 🚀 Getting Started

### Prerequisites

- Python 3.7 or higher
- Webcam (optional, for real-time demos)

### Installation

1. **Clone or download this workshop folder**

2. **Install dependencies:**
   ```bash
   pip install -r requirements.txt
   ```

   Or install individually:
   ```bash
   pip install opencv-python numpy matplotlib jupyter
   ```

3. **Launch Jupyter Notebook:**
   ```bash
   jupyter notebook
   ```

4. **Open the first session notebook and start learning!**

### For Anaconda Users

```bash
conda create -n opencv_workshop python=3.9
conda activate opencv_workshop
conda install -c conda-forge opencv numpy matplotlib jupyter
```

---

## 💻 Running the Notebooks

1. Open Jupyter Notebook or VS Code
2. Navigate to the workshop folder
3. Open notebooks in order (Session 01 → 02 → 03 → 04 → 05)
4. Run cells using `Shift + Enter`
5. Experiment with the code!

### Tips for Projector Display

- The notebooks are designed with large fonts and clear visuals
- Use Jupyter's presentation mode or zoom in for better visibility
- Consider dark mode in VS Code for better contrast

---

## 🎯 Quick Reference

### Common OpenCV Operations

```python
# Read image
img = cv2.imread('image.jpg')

# Convert color
gray = cv2.cvtColor(img, cv2.COLOR_BGR2GRAY)

# Resize
resized = cv2.resize(img, (width, height))

# Blur
blurred = cv2.GaussianBlur(img, (5, 5), 0)

# Edge detection
edges = cv2.Canny(gray, 50, 150)

# Find contours
contours, _ = cv2.findContours(binary, cv2.RETR_EXTERNAL, cv2.CHAIN_APPROX_SIMPLE)

# Save image
cv2.imwrite('output.jpg', img)
```

### HSV Color Ranges (Approximate)

| Color | H Range | S Range | V Range |
|-------|---------|---------|---------|
| Red | 0-10, 170-180 | 100-255 | 100-255 |
| Orange | 11-25 | 100-255 | 100-255 |
| Yellow | 26-34 | 100-255 | 100-255 |
| Green | 35-85 | 100-255 | 100-255 |
| Blue | 86-125 | 100-255 | 100-255 |
| Purple | 126-155 | 100-255 | 100-255 |

---

## 🛠️ Troubleshooting

### Common Issues

**1. "ModuleNotFoundError: No module named 'cv2'"**
```bash
pip install opencv-python
```

**2. "Webcam not opening"**
- Check if another application is using the camera
- Try different camera index: `cv2.VideoCapture(1)`
- On laptops, ensure camera permissions are granted

**3. "Image displays with wrong colors"**
```python
# OpenCV uses BGR, matplotlib uses RGB
plt.imshow(cv2.cvtColor(img, cv2.COLOR_BGR2RGB))
```

**4. "cv2.imshow() not working in Jupyter"**
- Use `matplotlib.pyplot` for display in notebooks
- Use standalone `.py` scripts for real-time video

---

## 📖 Additional Resources

### Official Documentation
- [OpenCV Python Tutorials](https://docs.opencv.org/master/d6/d00/tutorial_py_root.html)
- [OpenCV API Reference](https://docs.opencv.org/master/)

### Recommended Learning
- [PyImageSearch](https://www.pyimagesearch.com/) - Practical OpenCV tutorials
- [Learn OpenCV](https://learnopencv.com/) - In-depth articles

---

## 📝 License

This workshop material is free to use for educational purposes.

---

## 🙏 Acknowledgments

- **OpenCV Team** - For the amazing computer vision library
- **NumPy & Matplotlib** - For numerical computing and visualization
- **Jupyter** - For interactive notebooks

---

<div align="center">

### 🎓 Happy Learning!

**Created for the OpenCV Image Processing Workshop**

</div>
