---
title: "Yon2meet: Scheduling Application for Korean College Students"
excerpt: "Automatic scheduling detection algorithm for Everytime schedule images<br/><img src='{{ site.url }}{{ site.baseurl }}/images/yon2meet/intro.png'>"
collection: portfolio
---

# Yon2meet: Scheduling Application for Korean College Students

**Project Date:** 2024.12.05  
**GitHub:** [yon2meet-model-server](https://github.com/JunseongLEEE/yon2meet-model-server/tree/main?tab=readme-ov-file)

## Project Overview

![Yon2meet Introduction]({{ site.url }}{{ site.baseurl }}/images/yon2meet/intro.png)

**Main Purpose:** Implemented automatic scheduling detection algorithm for Korean college students using Everytime schedule images.

**Description:** Yon2meet is a scheduling application specifically designed for Korean college students that automatically detects and processes schedule information from Everytime (에브리타임) timetable images.

## Process Pipeline: Detection of Everytime Schedule Image

### Step 1: Remove Needless Information
**Remove non-face-to-face rows from Everytime timetable**

![Step 1 Process]({{ site.url }}{{ site.baseurl }}/images/yon2meet/1.png)

The first step involves preprocessing the Everytime schedule image by removing unnecessary information such as non-face-to-face (비대면) course indicators and other irrelevant elements.

**Result of Step 1:**
![Step 1 Result]({{ site.url }}{{ site.baseurl }}/images/yon2meet/2.png)

### Step 2: Gridline Detection
**Using Canny Edge Detection and Hough Transform**

![Gridline Detection]({{ site.url }}{{ site.baseurl }}/images/yon2meet/3.png)

This step implements computer vision techniques to detect the gridlines in the timetable:
- **Canny Edge Detection:** Identifies edges in the image
- **Hough Transform:** Detects straight lines representing the grid structure

### Step 3: Cell Size Detection
**Filtering the distance of grid lines to detect cell size**

![Cell Size Detection]({{ site.url }}{{ site.baseurl }}/images/yon2meet/4.png)

By analyzing the spacing between detected gridlines, the algorithm determines the standard cell size used in the timetable layout.

### Step 4: Start Time Detection
**Using Quantized EfficientNet to detect start time**

![Start Time Detection 1]({{ site.url }}{{ site.baseurl }}/images/yon2meet/5.png)
![Start Time Detection 2]({{ site.url }}{{ site.baseurl }}/images/yon2meet/10.png)

This step employs a deep learning approach:
- **Model:** Quantized EfficientNet
- **Purpose:** Automatically detect the starting time of the schedule
- **Training:** Model trained on Vessl AI-Yonsei GPU

### Step 5: Cell Size Calculation
**Calculate the cell size using information from steps 1-4**

![Cell Size Calculation]({{ site.url }}{{ site.baseurl }}/images/yon2meet/6.png)

Combines all previous information to accurately calculate the dimensions and positioning of each time slot in the schedule.

### Step 6: Schedule Extraction
**Extract day and time information from personalized images**

![Schedule Extraction 1]({{ site.url }}{{ site.baseurl }}/images/yon2meet/7.png)
![Schedule Extraction 2]({{ site.url }}{{ site.baseurl }}/images/yon2meet/8.png)

The final step extracts specific schedule information:
- **Day identification:** Determines which days of the week
- **Time slots:** Identifies specific time periods
- **Course mapping:** Links courses to their respective time slots

## Technical Implementation

### Model Training
- **Platform:** Vessl AI-Yonsei GPU
- **Architecture:** Quantized EfficientNet
- **Training Data:** Everytime schedule images
- **Optimization:** Quantization for improved inference speed

### Computer Vision Techniques
1. **Image Preprocessing:** Noise removal and normalization
2. **Edge Detection:** Canny algorithm for boundary identification  
3. **Line Detection:** Hough Transform for grid structure
4. **Deep Learning:** EfficientNet for time recognition
5. **Post-processing:** Schedule information extraction

### Key Algorithms
- **Canny Edge Detection:** For precise edge identification
- **Hough Transform:** For robust line detection
- **Quantized EfficientNet:** For efficient time classification
- **Grid Analysis:** For cell structure understanding

## Technical Challenges Solved

### 1. Varied Image Formats
- Different screen sizes and resolutions
- Various timetable layouts from Everytime app
- Inconsistent image quality and lighting

### 2. Korean Text Recognition
- Time format recognition (Korean time notation)
- Course name extraction
- Day of week identification in Korean

### 3. Grid Structure Analysis
- Dynamic grid sizing based on schedule density
- Handling merged cells for multi-hour courses
- Accurate boundary detection despite visual noise

## Performance Features

### Accuracy
- **Grid Detection:** High precision in identifying timetable structure
- **Time Recognition:** Accurate start time detection using deep learning
- **Schedule Extraction:** Reliable course information parsing

### Efficiency
- **Quantized Model:** Reduced computational requirements
- **Pipeline Optimization:** Streamlined processing workflow
- **Real-time Processing:** Fast schedule analysis

## Applications & Use Cases

### For Students
- **Automatic Schedule Input:** No manual entry required
- **Schedule Sharing:** Easy sharing with friends for meeting coordination
- **Time Management:** Visual schedule analysis and optimization

### For Universities
- **Schedule Analysis:** Aggregate scheduling patterns
- **Resource Planning:** Classroom and facility utilization
- **Student Services:** Enhanced scheduling support

## Project Documentation

📄 **[Download Detailed PDF Guide](/images/yon2meet/yon2meet_최종.pdf)**

For comprehensive technical details, implementation specifics, and training methodologies, please refer to the complete project documentation.

## Innovation & Impact

This project demonstrates the practical application of computer vision and deep learning to solve real-world problems faced by Korean college students. By automating the tedious process of schedule digitization, Yon2meet enhances productivity and facilitates better time management among university students.

### Key Innovations
- **Multi-step Pipeline:** Systematic approach to schedule detection
- **Korean Context Adaptation:** Specifically designed for Korean educational systems
- **Efficient Model:** Quantized deep learning for mobile deployment
- **Robust Processing:** Handles various image qualities and formats

The project showcases the intersection of artificial intelligence, computer vision, and practical software development, providing a comprehensive solution for automated schedule management in educational environments. 