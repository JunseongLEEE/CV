---
title: "FINDER - 찾다. 찾아봐요, 다같이."
excerpt: "Real-time information service for lost items on the subway and matching service with the finder<br/><img src='{{ site.url }}{{ site.baseurl }}/images/Finder/Finder_image1.png'>"
collection: portfolio
---

# FINDER - 찾다. 찾아봐요, 다같이.

**Project Date:** 2023.06.26  
**GitHub:** [FINDER-Internet-Programming](https://github.com/JunseongLEEE/FINDER-Internet-Programming)  
**Team:** 다함께 찾찾찾 (곽동윤, 이강원, 이준성, 정선우)

## Project Overview

**Main Service:** Real-time information service for lost items and matching service between losers and finders.

### Problem Statement
- Currently, people who lose items have no alternatives other than reporting to the police
- Finders often pass by lost items or leave them at public institutions, making it rare for items to return to their owners
- Existing lost item data is difficult to access, and finding items is challenging when loss and discovery locations differ
- Main causes: insufficient rewards for finding items and lack of time for finders

## App Interface
![FINDER App Interface]({{ site.url }}{{ site.baseurl }}/images/Finder/Finder_image1.png)
![FINDER App Interface]({{ site.url }}{{ site.baseurl }}/images/Finder/Finder_iimage2.png)

The app provides two main user flows:
- **분실자 화면** (Loser Interface): For users who lost items
- **습득자 화면** (Finder Interface): For users who found items

## Key Differentiators

### 1. Service Not Limited to Specific Regions
- Current lost item services are limited to specific regions
- Provides nationwide service for items lost during travel or business trips
- Addresses limitations of existing services like lost112 (police-operated website)

### 2. Direct Rewards from Item Owners
- According to Lost Property Law, owners must pay 5-20% reward to finders
- Pre-registration of rewards (cash, gift cards) by item owners
- Reduces abandoned lost items and ensures faster return to owners

### 3. 24/7 Service Availability
- Unlike offline lost item centers with limited hours and locations
- All processes handled through the website
- Time-flexible service for finding lost items

## Market Potential

**Statistics (Seoul Transportation Corporation, 2022):**
- Lost item reports: 127,397 cases
- Only 63% returned to owners
- Remaining items stay in lost centers until disposal
- Environmental issues from item disposal

**Business Model:**
- Service operators earn through mediation fees
- Users can trade with mobile gift cards without additional expenses
- Potential expansion to government-operated lost item centers

## Technical Implementation

### Architecture Overview
![FINDER Implementation Flow]({{ site.url }}{{ site.baseurl }}/images/Finder/Finder_architecture.png)

### API Integration

#### 1. Finance API
- **Users looking for lost items:** Pay fees through Kakao/Toss API
- **Users who find items:** Receive rewards via same API
- **Features:** Single payment, order inquiry, payment cancellation

#### 2. Map API
- **Address integration:** Road Name Address API for location data
- **Location services:** Provide pickup locations via Map API
- **Search functionality:** Keyword-based place search

#### 3. Lost Item API
- **Pre-check system:** Check if items are already registered before user registration
- **Integration:** Connect with police and public transport lost item centers
- **Data sync:** Real-time lost item information

### Service Flow

1. **Web Application Launch**
2. **User Type Selection:** Loser vs Finder
3. **Information Input:** Location, item details, reward information
4. **Matching Process:**
   - If item exists: Match with finder → retrieve item
   - If not: Register item → enable finder search
5. **Transaction:** Item retrieval and reward payment

## Service Scenarios

### Scenario 1: Business Trip Watch Loss (User A)
User A lost a wristwatch after a business trip. After joining the app and selecting "찾고싶어요" (Want to Find), they registered the lost item. Later, they were connected with a finder and decided to receive delivery via Map API. A completed the reward transfer using Finance API.

### Scenario 2: Wallet Found on Campus (User B)
User B found a wallet while going to university classes. To help find the owner, they downloaded the app, selected "찾아줄래요" (Will Help Find), and registered the found item with photos. Later, the wallet owner found the listing and chose delivery via Map API, with B receiving the reward through Finance API.

### Scenario 3: Lost AirPods (User C)
User C overslept and rushed to academy, only to realize their AirPods were missing. Not knowing where they lost them during bus and subway transfers, C joined the app and selected "찾고싱어요". Through Lost Item API integration, they discovered their AirPods were already at the subway lost item center. Using Map API, they found the center's location and route to retrieve their item.

## Technical Features

### Core Functionality
- **Real-time matching** between losers and finders
- **Multi-API integration** for comprehensive service
- **Secure payment system** with established financial APIs
- **Location-based services** for efficient item retrieval
- **Database integration** with existing lost item centers

### User Experience
- **Simple interface** with clear user flow separation
- **Mobile-optimized** design for accessibility
- **24/7 availability** without time constraints
- **Reward pre-registration** for motivation

## Impact & Benefits

### For Users
- **Increased recovery rate** for lost items
- **Time-efficient** retrieval process
- **Fair reward system** for finders
- **Nationwide coverage** beyond local limitations

### For Society
- **Reduced environmental waste** from disposed items
- **Enhanced public service** efficiency
- **Community cooperation** in item recovery
- **Economic benefits** through reward circulation

This project demonstrates the intersection of web development, API integration, and social problem-solving, offering a comprehensive solution to lost item recovery challenges in urban environments. 