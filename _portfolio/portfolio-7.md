---
title: "Building Air Traffic Control (ATC) sLM Agent"
excerpt: "Developing AI-powered air traffic control agent using small language models to prevent aircraft collisions<br/><img src='{{ site.url }}{{ site.baseurl }}/images/ATC/atc_main_logo.png'>"
collection: portfolio
---

# Building Air Traffic Control (ATC) sLM Agent

**Project Date:** 2024  
**GitHub:** [ATC-sLM-Agent Repository](https://github.com/JunseongLEEE/ATC-sLM-Agent)

## Project Overview

Development of a small language model (sLM) based air traffic control agent for aircraft collision prevention. This AI system aims to reduce human error rates (73%) and support real-time decision-making in aviation safety.

![ATC Project Main]({{ site.url }}{{ site.baseurl }}/images/ATC/atc_main_logo.png)

## Problem Definition

Analysis of major causes of aviation accidents reveals that human error accounts for 73% of incidents. To address this critical issue, an AI-based air traffic control system is essential for improving aviation safety.

![Aviation Accident Analysis]({{ site.url }}{{ site.baseurl }}/images/ATC/problem_analysis.png)

## Core Technology Stack

### AI/ML Framework
- **Large Language Models:** GPT-4o, Qwen2.5-3b, SmolLM2, Llama3.1-8B
- **Model Optimization:** Function-call system implementation
- **Performance Evaluation:** Multi-model benchmarking across 7 different LLMs

### Simulation Environment
- **Primary Simulator:** BlueSky ATC Simulator
- **Real-time Processing:** Live aircraft trajectory simulation
- **Scenario Testing:** 50 real-world aircraft collision scenarios

### Data Sources
- **Real-time Data:** ADS-B Exchange for live aircraft tracking
- **Historical Data:** Aviation Safety Network accident database
- **Test Scenarios:** Actual collision case studies

### Development Tools
- **System Integration:** API-based function call system
- **Performance Monitoring:** Real-time decision tracking
- **Optimization:** Graph DB alternative with efficient function calling

## System Architecture

![System Architecture]({{ site.url }}{{ site.baseurl }}/images/ATC/system_architecture.png)

Our system operates through real-time connection between BlueSky Simulator and sLM Agent:

1. **Data Input:** Real-time aircraft data collection from ADS-B Exchange
2. **Conflict Detection:** AI agent identifies potential collision scenarios
3. **Decision Making:** sLM model generates optimal avoidance routes
4. **Action Execution:** Real-time command execution through BlueSky simulator
5. **Result Evaluation:** Measurement of collision avoidance success rate and response time

## Key Achievements

### Performance Metrics
- **Top Success Rate:** **87.0%** collision avoidance achieved with Qwen2.5-3b model
- **Real-time Processing:** Average **79.45 seconds** conflict resolution time
- **Real Data Validation:** Completed testing on 50 real aircraft collision scenarios
- **Model Comparison:** Performance benchmarking across 7 language models

### Real-World Impact
- **Safety Improvement:** Contributing to solve 73% human error rate problem
- **Efficiency Gain:** Supporting air traffic controllers with real-time decision making
- **Cost Reduction:** Economic benefits through aircraft collision prevention

## Visualization Results

### 3D Aircraft Trajectory Visualization
![Aircraft Trajectory 1]({{ site.url }}{{ site.baseurl }}/images/ATC/trajectory_3d_1.png)
![Aircraft Trajectory 2]({{ site.url }}{{ site.baseurl }}/images/ATC/trajectory_3d_2.png)

The visualization above shows 3D trajectories of 8 aircraft and the collision resolution process. It demonstrates how the AI agent detects collision risks in real-time and provides safe avoidance routes in three-dimensional space.

## Performance Comparison

![Model Performance Comparison]({{ site.url }}{{ site.baseurl }}/images/ATC/performance_comparison.png)

Performance comparison results across 7 language models:

| Model | Success Rate | Avg. Resolution Time | Efficiency Score |
|-------|-------------|---------------------|-----------------|
| **Qwen2.5-3b** | **87.0%** | **79.45s** | **9.2/10** |
| GPT-4o | 85.2% | 82.3s | 8.9/10 |
| Llama3.1-8B | 83.7% | 85.1s | 8.7/10 |
| SmolLM2 | 81.4% | 88.9s | 8.4/10 |

## Project Highlights

### 1. Real-World Data Integration
- **Aviation Safety Network** analysis of actual collision cases
- **50 real scenarios** based validation
- **ADS-B Exchange** real-time data utilization

### 2. Multi-Model Benchmarking
- **7 language models** performance comparison evaluation
- **Quantitative metrics** based model selection
- **Real environment** test result verification

### 3. Real-Time Simulation Environment
- **BlueSky Simulator** real environment simulation
- **API-based** real-time integration system
- **3D visualization** for intuitive result presentation

### 4. Optimized Function-Call System
- **Graph DB alternative** efficient function calling system
- **Real-time processing** optimization
- **Scalable** architecture design

## Technical Innovation

### AI-Driven Decision Making
- **sLM Utilization:** Real-time processing optimization with lightweight models
- **Function-call System:** Efficient data processing without Graph DB
- **Multi-modal Approach:** Performance comparison across various language models

### Real-Time Processing
- **79.45 seconds average resolution time:** Speed applicable to real ATC environments
- **87% success rate:** Commercial-grade accuracy level
- **Scalability:** Capable of simultaneous multi-aircraft processing

### Safety-Critical System Design
- **Fail-safe Mechanisms:** Safety guarantee during system failures
- **Real-time Monitoring:** Continuous performance tracking
- **Validated Data:** Testing based on actual accident cases

## Future Development

### 1. Enhanced Model Performance
- **Model Optimization:** Lightweight optimization for faster real-time processing
- **Accuracy Improvement:** Performance enhancement through additional training data
- **Multilingual Support:** Adaptation to international air traffic control environments

### 2. System Integration
- **Real ATC System** integration preparation
- **FAA/ICAO Standards** compliance certification
- **Global Deployment** standardization

### 3. Extended Applications
- **Drone Traffic Control:** UAM era expansion preparation
- **Marine/Ground Traffic:** Application to other transportation domains
- **Emergency Response:** Special situation handling for natural disasters

This project presents a practical solution that demonstrates real-world development of safety-critical systems using AI technology, contributing to aviation safety improvement and human error reduction. 