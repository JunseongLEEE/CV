---
title: "A-EYE: AI-Powered Real-time Environmental Recognition System"
excerpt: "Generative AI-based Real-time Environmental Recognition System for 2.2 Billion Visually Impaired People Worldwide"
collection: portfolio
header:
  teaser: A-EYE/a_eye_main.png
---


**Project Date:** 2025/July~August
**Competition:** SW-Centered University Consortium - Generative AI Software Development Contest for Social Problem Solving  
**🏆 Award:** **Grand Place Winner** - **President of the Institute for Information & communication Technology Planning & Evaluation of Korea**  
**Team Achievement:** Revolutionary Social Impact Solution  
**Target Users:** 2.2 Billion Visually Impaired People Worldwide

## Project Overview

A-EYE is a **Generative AI-based Real-time Environmental Recognition System** designed for 2.2 billion visually impaired people worldwide. This innovative web-based solution supports independent daily living by providing real-time environmental recognition and audio descriptions of surroundings.

![A-EYE Main Interface]({{ site.url }}{{ site.baseurl }}/images/A-EYE/a_eye_main.png)

## Social Impact & Problem Definition

### Critical Social Issues
- **Only 17% of visually impaired people worldwide can receive treatment**
- **Lack of independence in daily living for visually impaired individuals**
- **High cost and accessibility barriers of existing assistive technologies**

### Solution Approach
We recognize that challenges faced by visually impaired individuals are **not personal problems, but societal issues that require collective solutions**. We developed an accessible web-based solution available to everyone.

## Core Features

### 🚨 **Real-time Hazard Detection**
- Instant alerts for vehicles, stairs, obstacles within **3 seconds**
- High-speed image analysis powered by Gemini 2.0 Flash model

### 🗺️ **GPS-Integrated Navigation**
- Utilizing Naver Cloud Platform Maps API
- Real-time location-based route guidance

### 📖 **Daily Life Support**
- Text reading and translation
- Facial recognition and person description
- Detailed environmental descriptions

### ⚡ **Emergency Response**
- Emergency situation detection based on Depth Estimation
- Immediate alerts and response guidance

### 🔊 **Customized Audio Output**
- Speech Speed Controller (1x~10x speed)
- Personalized voice settings

## Technical Architecture

### System Architecture
![System Architecture]({{ site.url }}{{ site.baseurl }}/images/A-EYE/system_architecture.png)

### 3-Server Structure
```
📹 Video Processing Server    → Real-time video capture and preprocessing
🤖 MLLM Analysis Server      → Gemini 2.0 Flash-based image analysis  
🔊 Audio Output Server       → TTS and audio output optimization
```

### Core Technology Stack
- **AI Model:** Google Gemini 2.0 Flash
- **Real-time Processing:** WebRTC API, Canvas API, Blob API
- **Maps Integration:** Naver Cloud Platform Maps API
- **Hardware:** RTX 3090 GPU (4MB lightweight version)

## Technical Innovation

A-EYE incorporates several advanced technical innovations to ensure optimal real-time performance:

- **⚡ 0.05-Second Auto-Restart Pipeline** - Continuous pipeline refresh for real-time processing
- **🔄 Parallel Queue Algorithm** - Seamless audio output without TTS delays  
- **🇰🇷 Rule-based Korean Parsing** - Korean-specialized language processing system

### 📋 **Detailed Technical Implementation**
For comprehensive technical details including detailed architecture diagrams, algorithm implementations, and performance optimization strategies, **please refer to our presentation materials available for download below.**

## Performance Metrics

### Speed & Efficiency
- **Hazard Detection Response Time:** Within 3 seconds
- **Pipeline Restart Cycle:** 0.05 seconds
- **Audio Playback Speed:** Variable adjustment 1x~10x speed
- **System Size:** 4MB (lightweight)

### Accessibility
- **Web-based Accessibility:** No separate app installation required
- **Cross-platform:** Available on all devices
- **Multi-language Support:** Korean-specialized + multi-language expansion

## Project Resources

### 📄 **Detailed Technical Documentation & Presentation Materials**
Complete details about the project's technical implementation, architecture design, and social impact can be found in the PDF document below.

**[📥 Download A-EYE Project Presentation]({{ site.url }}{{ site.baseurl }}/files/A-EYE_presentation.pdf)**

*Presentation materials include:*
- Detailed system architecture diagrams
- Technical implementation details
- User testing results and feedback
- Social impact measurement results
- Future development plans and scalability

## Social Impact & Future Vision

### Expected Social Impact
- Providing accessible assistive technology for **2.2 billion visually impaired people**
- Improving quality of life through **independent daily living** support
- Enhancing **social inclusivity** and reducing digital divide

### Sustainable Development Goals (SDGs) Contribution
- **SDG 10:** Reduced Inequalities
- **SDG 11:** Sustainable Cities and Communities
- **SDG 17:** Partnerships for the Goals

This project represents a meaningful initiative that demonstrates **the social responsibility of generative AI technology** and shows how **technology can provide equal opportunities for everyone**. 
