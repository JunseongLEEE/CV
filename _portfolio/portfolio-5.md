---
title: "CURAITOR: AI Curator using OpenAI's API"
excerpt: "An AI curator for image color correction and music generation using GPT-4<br/><img src='{{ site.url }}{{ site.baseurl }}/images/CURAITOR/curaitor_img_adj.png'>"
collection: portfolio
---


**Project Date:** 2023.12.17  
**GitHub:** [UCJG Repository](https://github.com/JunseongLEEE/UCJG?tab=readme-ov-file)

## Project Overview

**CURAITOR** is an AI-powered curator that enhances exhibition experiences through intelligent image color correction and contextual music generation. Using OpenAI's GPT-4 API, the system automatically analyzes artwork and creates optimized visual and auditory environments for galleries and exhibitions.

## System Architecture

![CURAITOR Architecture]({{ site.url }}{{ site.baseurl }}/images/CURAITOR/Curaitor Arch.png)

The CURAITOR system consists of two main components:
1. **Image Color Correction Module** - Enhances artwork visual presentation
2. **Music Generation Module** - Creates contextual background music

## Core Features

### 1. Image Color Correction (`fix_image.py`)

![Image Adjustment Process]({{ site.url }}{{ site.baseurl }}/images/CURAITOR/curaitor_img_adj.png)

#### Functionality
- **GPT-4 Integration:** Utilizes OpenAI's GPT-4 to analyze and adjust RGB values of input images
- **Art Classification:** Automatically categorizes artwork into eight distinct painting types
- **Color Optimization:** Applies appropriate color schemes based on artwork classification
- **Smart Enhancement:** Improves visual appeal while maintaining artistic integrity

#### Technical Process
1. **Image Analysis:** GPT-4 examines the input artwork
2. **Classification:** Determines the painting style/type from eight predefined categories
3. **Color Scheme Application:** Loads appropriate color profiles for the identified art type
4. **RGB Adjustment:** Modifies color values to enhance visual presentation
5. **Output Generation:** Produces color-corrected image optimized for exhibition display

#### Benefits
- **Automated Enhancement:** No manual color correction required
- **Style-Aware Processing:** Respects different artistic styles and periods
- **Exhibition Ready:** Optimizes images for gallery lighting conditions
- **Consistent Quality:** Maintains uniform visual standards across exhibitions

### 2. Music Generation (`music_generation.py`)

![Music Generation Process]({{ site.url }}{{ site.baseurl }}/images/CURAITOR/curaitor_music.png)

![Music Generation Architecture]({{ site.url }}{{ site.baseurl }}/images/CURAITOR/curaitor_music_arc.png)

#### Functionality
- **Mood Analysis:** Analyzes exhibition images to determine overall emotional tone
- **Keyword Generation:** Creates mood-representative keywords using GPT-4
- **Music Synthesis:** Generates contextual background music based on identified mood
- **Classical Foundation:** Uses classical music samples as base for generation

#### Technical Process
1. **Image Input:** Receives exhibition artwork as input
2. **Mood Classification:** GPT-4 analyzes and classifies the emotional content
3. **Keyword Extraction:** Generates seven distinct mood keywords
4. **Music Selection:** Chooses appropriate classical music samples
5. **Audio Generation:** Creates new background music matching the exhibition mood
6. **Output Delivery:** Provides contextual music for exhibition enhancement

#### Mood Categories
The system recognizes **seven distinct mood keywords**:
- Contemplative
- Energetic  
- Melancholic
- Joyful
- Dramatic
- Peaceful
- Mysterious

Each keyword corresponds to specific classical music characteristics that influence the generation process.

## Technical Implementation

### AI Integration
- **Model:** OpenAI GPT-4 API
- **Processing:** Real-time image analysis and classification
- **Output:** RGB adjustment parameters and mood keywords

### Image Processing
- **Format Support:** Multiple image formats (JPEG, PNG, etc.)
- **Color Space:** RGB value manipulation
- **Quality Preservation:** Maintains image resolution and detail

### Music Generation
- **Base Library:** Classical music samples representing different moods
- **Synthesis:** Combines and modifies existing samples
- **Output Format:** High-quality audio files suitable for exhibition spaces

### System Requirements
- **API Access:** OpenAI GPT-4 subscription
- **Processing Power:** Sufficient for real-time image and audio processing
- **Storage:** Space for music sample library and processed outputs

## Applications & Use Cases

### Art Galleries
- **Exhibition Enhancement:** Automatic optimization of artwork presentation
- **Visitor Experience:** Immersive audio-visual environments
- **Curation Support:** AI-assisted exhibition planning

### Museums
- **Collection Digitization:** Enhanced digital artwork archives
- **Interactive Displays:** Dynamic presentation systems
- **Educational Tools:** Multi-sensory learning experiences

### Digital Art Platforms
- **Online Galleries:** Optimized image presentation
- **Virtual Exhibitions:** Complete audio-visual experiences
- **Artist Tools:** Automatic artwork enhancement

## Innovation & Impact

### Technical Innovation
- **Multi-Modal AI:** Combines visual and auditory AI processing
- **Context-Aware Processing:** Understands artistic context for appropriate enhancement
- **Real-Time Analysis:** Provides immediate results for dynamic exhibitions

### Cultural Impact
- **Accessibility:** Makes professional curation tools available to smaller galleries
- **Preservation:** Helps maintain and enhance digital art archives
- **Education:** Enhances art appreciation through optimized presentation

### Commercial Applications
- **Gallery Automation:** Reduces manual curation workload
- **Visitor Engagement:** Increases exhibition appeal and visitor satisfaction
- **Cost Efficiency:** Automated processes reduce operational costs

## Future Enhancements

### Planned Features
- **Extended Art Categories:** Support for more diverse art styles
- **Custom Music Composition:** Original music generation instead of sample-based
- **Interactive Controls:** Real-time adjustment capabilities for curators
- **Multi-Language Support:** Global accessibility for international exhibitions

### Technical Improvements
- **Model Fine-Tuning:** Specialized training on art historical data
- **Performance Optimization:** Faster processing for large exhibitions
- **Quality Enhancement:** Higher resolution support and audio quality

## Project Significance

CURAITOR represents a significant advancement in the intersection of artificial intelligence and cultural preservation. By automating complex curatorial tasks while maintaining artistic sensitivity, the project demonstrates how AI can enhance rather than replace human creativity in the arts.

The system's ability to understand and respond to artistic context showcases the potential for AI to serve as a sophisticated tool in cultural institutions, making professional-grade curation accessible to organizations of all sizes while preserving the integrity and emotional impact of artistic works. 