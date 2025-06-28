---
title: "Reverse dog emotion translation"
excerpt: "YAI Toyproject : Translate Human emotion From a dog's perspective<br/><img src='{{ site.url }}{{ site.baseurl }}/images/YAI_toy.png'>"
collection: portfolio
---

# YAI Toyproject: Reverse Dog Emotion Translation

**Project Date:** 2024.08.31  
**GitHub:** [Project Repository](https://github.com/JunseongLEEE/YAI-toyproject)

## Description
YAI Toyproject: Translate Human emotion From a dog's perspective

This project aims to predict human emotions from a dog's perspective using deep learning techniques. The model analyzes facial expressions and translates them into emotions that a dog might perceive.

## Project Results

![YAI Toyproject Results]({{ site.url }}{{ site.baseurl }}/images/Yai_toy/Yai_toy_image.png)

Our model successfully predicts various emotional states with high confidence:
- **Happy** (0.4825 confidence) - Top left image
- **Alert** (0.4913, 0.4127, 0.6348 confidence) - Middle images  
- **Relax** (0.5208 confidence) - Right image
- **Frown/Angry** emotions

The above image shows real-time emotion detection results on test images, demonstrating the model's ability to interpret human facial expressions from a dog's perspective.

## Technical Implementation

### Model Architecture
We use **EfficientNetV2**, which improves training speed, model size, and memory efficiency from the original EfficientNet by utilizing:
- Compound Scaling
- Fused MBConv
- Progressive Learning

<!-- Add model architecture diagram if available -->
<!-- ![Model Architecture]({{ site.url }}{{ site.baseurl }}/images/yai-model-architecture.png) -->

### Dataset
- **Source:** Dog image dataset from Kaggle
- **Size:** 1865 images for each class
- **Classes:** angry/alert/frown/relax/happy (5 emotions)
- **Split Ratio:** 8:2 ratio for train/validation set
- **Testing:** Real human image testing (conducted on me)

<!-- Add dataset sample images if available -->
<!-- ![Dataset Samples]({{ site.url }}{{ site.baseurl }}/images/yai-dataset-samples.png) -->

### Model Training
- **Platform:** Google Colab with TPU v2
- **Output Classes:** Adjusted from 1000 class (originally) → 5 class
- **Optimizer:** RMS Prop, Scheduler: Cosine Annealing LR
- **Performance:**
  - Train accuracy: 86.79%
  - Validation accuracy: 72.91%

<!-- Add training curves if available -->
<!-- ![Training Results]({{ site.url }}{{ site.baseurl }}/images/yai-training-curves.png) -->

## Project Demo
The images above demonstrate the practical application of our emotion recognition model. Each prediction includes:
- **Predicted emotion** with confidence score
- **True emotion** for comparison
- **Visual representation** of the model's interpretation

## Key Features
- Real-time emotion detection from human facial expressions
- Dog's perspective interpretation of human emotions  
- High-performance deep learning model using EfficientNetV2
- Comprehensive evaluation with real human image testing
- Interactive demo with confidence scoring


This project demonstrates the intersection of computer vision, emotion recognition, and creative AI applications, offering a unique perspective on how dogs might interpret human emotions.
