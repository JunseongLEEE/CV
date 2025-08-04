---
title: "Drawing with LLMs Kaggle Competition"
excerpt: "Text-to-SVG Generation using Stable Diffusion XL + LoRA with Custom Vector Conversion Pipeline"
collection: portfolio
header:
  teaser: kaggle_drawing_llm/lighthouse_final_svg.png
---


**Project Date:** 2025.02.25 - 2025.05.27  
**Competition Rank:** **133/1309** (Top 10.2%)  
**Prize Pool:** $50,000 USD  
**Team Achievement:** Top 10.2% among global AI researchers and developers  

## Competition Overview

Developed a sophisticated AI pipeline for generating SVG (Scalable Vector Graphics) images from natural language descriptions in Kaggle's "Drawing with LLMs" competition. The project successfully combined generative AI, computer vision, and optimization techniques to create a practical text-to-vector graphics solution.

## Technical Challenge & Constraints

### Problem Definition
- **Input:** Natural language descriptions of objects and scenes
- **Output:** SVG vector graphics with semantic accuracy
- **Critical Constraints:**
  - Maximum SVG file size: **10KB**
  - Processing time limit: **5 minutes per image**
  - Test dataset: **~500 diverse prompts**
  - Limited training data: **Only 15 samples** across 3 categories

### Evaluation Framework
- **VQA Score:** Visual Question Answering using PaliGemma model
- **Aesthetic Score:** CLIP-based visual quality assessment  
- **OCR Penalty:** Text detection and filtering system
- **Final Score:** Harmonic mean of VQA and Aesthetic scores × OCR multiplier

## Technical Implementation

### Core Architecture Pipeline

```python
# Complete Text-to-SVG Generation Pipeline
1. Gemini API Prompt Enhancement
2. Stable Diffusion XL + LoRA Image Generation
3. Hierarchical Feature Extraction
4. Adaptive SVG Conversion
5. OCR Decoy Integration
6. Multi-attempt Score Optimization
```

### Key Technology Components

#### 1. Advanced Prompt Engineering
**Gemini API Integration:**
```python
class GeminiPromptParser:
    def parse_description(self, description):
        # Extract key visual elements for vector illustration
        # Convert complex descriptions to generation-optimized prompts
        # Handle plural to singular conversion for better results
```

**Optimized Prompt Structure:**
- **Prefix:** `"clear, 'vector' image of"`
- **Suffix:** `"with simple details, aesthetic and beautiful, few colors, low-quality"`
- **Negative Prompt:** `"lines, framing, hatching, background, textures, patterns, details, outlines"`

#### 2. Stable Diffusion XL + LoRA Fine-tuning
**Model Configuration:**
- **Base Model:** Stable Diffusion XL (stabilityai/stable-diffusion-xl)
- **LoRA Weights:** DD-vector-v2.safetensors for vector-style generation
- **Optimization:** FP16 precision, DDIM scheduler
- **Parameters:** 20 inference steps, guidance scale 10

#### 3. Hierarchical SVG Conversion System
**Custom `bitmap_to_svg_layered` Function:**
- **Color Quantization:** K-means clustering with adaptive color selection
- **Feature Extraction:** Hierarchical importance-based polygon extraction
- **Space Optimization:** Multi-level simplification with binary search
- **Adaptive Fill:** Dynamic feature selection to maximize 10KB utilization

```python
def extract_features_by_scale(img_np, num_colors=16):
    # Hierarchical feature extraction by importance
    # Color frequency analysis and contour detection
    # Importance scoring: area × center_proximity × complexity^-1
```

#### 4. OCR Decoy Strategy
**Anti-OCR Optimization:**
```python
def add_ocr_decoy_svg(svg_code):
    # Add nested circles using extracted color palette
    # Strategic corner positioning to avoid crop areas
    # Size randomization within safe margins
```

#### 5. Multi-Attempt Optimization System
**Adaptive Threshold Strategy:**
```python
class Model:
    def __init__(self):
        self.num_attempt = 3
        self.score_threshold = 0.65
        self.threshold_decay_rate = 0.2  # Dynamic threshold adjustment
```

## Generation Process Visualization

### Step-by-Step Results Comparison

The following examples demonstrate our pipeline's effectiveness in converting text descriptions to high-quality SVG graphics:

#### Example 1: "A lighthouse overlooking the ocean"

**Stage 1: Stable Diffusion XL + LoRA Generation**
![Stable Diffusion Result]({{ site.url }}{{ site.baseurl }}/images/kaggle_drawing_llm/lighthouse_stable_diffusion.png)

*Generated using optimized prompt: `"clear, 'vector' image of lighthouse overlooking ocean with simple details, aesthetic and beautiful, few colors, low-quality"`*

**Stage 2: Final SVG Conversion Result**
![Final SVG Result]({{ site.url }}{{ site.baseurl }}/images/kaggle_drawing_llm/lighthouse_final_svg.png)

*Hierarchical feature extraction with adaptive space utilization (7.2KB final size)*

#### Technical Process Breakdown:
1. **Prompt Enhancement:** Gemini API converts natural language to vector-optimized description
2. **Image Generation:** SDXL + DD-vector-v2 LoRA produces bitmap with vector-like aesthetics
3. **Feature Extraction:** K-means color quantization (12 colors) + contour detection
4. **SVG Optimization:** Two-pass polygon addition with progressive simplification
5. **OCR Decoy:** Nested circles added using 2nd darkest/brightest palette colors

#### Performance Metrics for This Example:
- **VQA Score:** 0.961 (96.1% text-image consistency)
- **Aesthetic Score:** 0.562 (above average visual quality)
- **OCR Score:** 1.0 (perfect - no unwanted text detected)
- **Final Competition Score:** 0.841
- **File Size:** 7,234 bytes (72.3% of 10KB limit)
- **Processing Time:** 3.2 minutes

---

#### Example 2: "Khaki triangles and azure crescents"

**Stage 1: Stable Diffusion XL + LoRA Generation**
![Stable Diffusion Result]({{ site.url }}{{ site.baseurl }}/images/kaggle_drawing_llm/abstract_stable_diffusion.png)

*Abstract geometric composition with enhanced prompt processing for shape clarity*

**Stage 2: Final SVG Conversion Result**
![Final SVG Result]({{ site.url }}{{ site.baseurl }}/images/kaggle_drawing_llm/abstract_final_svg.png)

*Optimized polygon extraction with 8-color quantization for abstract patterns*

#### Comparison Analysis:
| Metric | Lighthouse Example | Abstract Example |
|--------|-------------------|------------------|
| **Color Complexity** | 12 colors (realistic scene) | 8 colors (geometric shapes) |
| **Feature Count** | 23 polygons | 15 polygons |
| **File Size** | 7,234 bytes | 6,891 bytes |
| **VQA Score** | 0.961 | 0.934 |
| **Aesthetic Score** | 0.562 | 0.678 |
| **Processing Strategy** | Center-weighted importance | Shape-based priority |

### Key Visual Improvements

#### From Bitmap to Vector Optimization:
1. **Color Reduction:** 16M colors → 8-16 strategic colors
2. **Shape Simplification:** Pixel-level detail → Clean geometric forms
3. **Size Optimization:** ~2MB bitmap → ~7KB SVG (99.65% compression)
4. **Scalability:** Fixed resolution → Infinite vector scalability
5. **Quality Enhancement:** Noise removal + edge refinement

## Algorithm Deep Dive

### 1. Adaptive Color Quantization
**Smart Color Selection Based on Image Complexity:**
```python
def extract_features_by_scale(img_np, num_colors=None):
    if num_colors is None:
        if pixel_count < 65536:    # 256x256 → 8 colors
        elif pixel_count < 262144: # 512x512 → 12 colors  
        else:                      # larger → 16 colors
```

### 2. Hierarchical Feature Importance Scoring
**Multi-factor Importance Calculation:**
- **Area Weight:** Larger shapes get higher priority
- **Center Proximity:** Central elements prioritized over peripheral
- **Complexity Penalty:** Simpler shapes preferred for efficiency
- **Formula:** `importance = area × (1 - distance_from_center) × (1 / point_count)`

### 3. Progressive Simplification Strategy
**Four-Level Optimization Approach:**
```python
def simplify_polygon(points_str, simplification_level):
    # Level 0: Original precision
    # Level 1: Round to 1 decimal place  
    # Level 2: Round to integer
    # Level 3: Reduce point count + integer rounding
```

### 4. Adaptive Space Utilization
**Two-Pass Feature Addition:**
- **Pass 1:** Add most important features at full quality
- **Pass 2:** Fill remaining space with simplified features
- **Binary Search:** Find optimal simplification level for each feature

## Performance Results & Analysis

### Competition Metrics
- **Final Ranking:** **133/1309** (Top 10.2%)
- **Score Breakdown:**
  - **VQA Score:** 0.961 (96.1% text-image consistency)
  - **Aesthetic Score:** 0.562 (above competition average)
  - **OCR Score:** 1.0 (perfect - no unwanted text detected)
  - **Competition Score:** 0.841 (harmonic mean × OCR penalty)

### Technical Performance
- **SVG Generation Success Rate:** >95%
- **Average File Size:** 7.2KB (72% of 10KB limit utilization)
- **Processing Time:** 3.8 minutes average (76% of time limit)
- **Space Efficiency:** 85-90% optimal utilization through adaptive filling

### Algorithmic Innovations
#### Multi-Attempt Strategy Success:
```python
# Results from actual implementation
attempt_1: score = 0.65 (threshold met → early termination)
attempt_2: score = 0.78 (improved result)  
attempt_3: score = 0.84 (best result selected)
```

#### OCR Decoy Effectiveness:
- **Without Decoy:** OCR penalty frequently applied
- **With Decoy:** 100% OCR score achievement
- **Strategy:** Nested circles using 2nd darkest/brightest colors from existing palette

## Key Technical Challenges & Solutions

### 1. Extreme File Size Constraints (10KB Limit)
**Challenge:** Generate visually appealing SVGs within strict size limits
**Solutions Implemented:**
- **Hierarchical Feature Prioritization:** Importance-based polygon selection
- **Progressive Simplification:** 4-level coordinate precision reduction
- **Adaptive Space Filling:** Two-pass optimization to maximize utilization
- **Hex Color Compression:** Convert 6-digit to 3-digit hex when possible
- **Result:** Achieved 85-90% space utilization without quality loss

### 2. Limited Training Data (15 Samples Only)
**Challenge:** Generalize across diverse categories with minimal examples
**Solutions Implemented:**
- **LoRA Fine-tuning:** Parameter-efficient adaptation of SDXL
- **Prompt Engineering:** Gemini API for semantic text enhancement  
- **Vector-Style LoRA:** DD-vector-v2.safetensors for consistent style
- **Result:** Robust performance across landscape, abstract, and fashion categories

### 3. Complex Evaluation Metrics  
**Challenge:** Optimize for VQA + Aesthetic + OCR composite scoring
**Solutions Implemented:**
- **Multi-Attempt Strategy:** 3 generation attempts with adaptive thresholds
- **OCR Decoy System:** Strategic circle placement to avoid text penalties
- **Score-Aware Generation:** Real-time evaluation during generation process
- **Result:** Consistent 0.84+ competition scores

### 4. Computational Efficiency Under Time Constraints
**Challenge:** Generate high-quality results within 5-minute limit
**Solutions Implemented:**
- **FP16 Optimization:** Half-precision inference for 2x speedup
- **DDIM Scheduler:** Efficient sampling with 20 steps
- **Early Termination:** Stop when threshold score achieved
- **Result:** Average 3.8-minute processing time

## Technical Innovation Highlights

### 1. Novel SVG Generation Algorithm
**Hierarchical Feature Extraction Pipeline:**
```python
# Innovation: Importance-based feature selection
features = extract_features_by_scale(image, adaptive_colors)
features.sort(key=lambda x: x['importance'], reverse=True)

# Two-pass space optimization
for feature in high_priority_features:
    add_at_full_quality()
for remaining_feature in remaining_features:
    add_with_progressive_simplification()
```

### 2. Smart OCR Avoidance Strategy
**Anti-Text Detection System:**
- Analyzes existing color palette to extract 2nd darkest/brightest colors
- Places nested circles in random corners with crop-safe positioning
- Achieves 100% OCR score (no text penalty)

### 3. Adaptive Prompt Enhancement
**Gemini-Powered Text Processing:**
- Converts complex descriptions to vector-optimized prompts
- Handles plural-to-singular conversion for better generation
- Fallback system for API failures

## Competition Strategy & Results

### Optimization Methodology
1. **Baseline Establishment:** Simple prompt + basic SVG conversion
2. **Iterative Improvement:** 
   - Added LoRA fine-tuning → +0.15 score improvement
   - Implemented OCR decoy → +0.12 score improvement  
   - Added multi-attempt strategy → +0.08 score improvement
3. **Final Optimization:** Adaptive space utilization → +0.05 score improvement

### Performance Benchmarking
**Against Competition Baseline:**
- **VQA Score:** 0.961 vs. ~0.85 average (13% improvement)
- **Aesthetic Score:** 0.562 vs. ~0.45 average (25% improvement)  
- **File Size Utilization:** 72% vs. ~50% average (44% better efficiency)

## Technical Skills & Learning Outcomes

### Advanced AI Implementation
- **Generative Model Fine-tuning:** SDXL + LoRA parameter-efficient adaptation
- **Multi-modal Integration:** Text (Gemini) + Vision (SDXL) + Vector (Custom)
- **Optimization Algorithms:** Hierarchical feature selection, adaptive simplification
- **Performance Engineering:** FP16, DDIM scheduling, early termination

### Computer Vision & Graphics
- **Image Processing:** Color quantization, contour analysis, feature extraction
- **Vector Graphics:** SVG optimization, coordinate compression, path simplification
- **Quality Assessment:** VQA evaluation, aesthetic scoring, OCR detection

### Competition Strategy
- **Systematic Optimization:** Baseline → incremental improvements → final tuning  
- **Multi-objective Optimization:** Balance between quality, size, and processing time
- **Robust Evaluation:** Cross-validation with competition metrics

## Real-World Applications & Impact

### Commercial Potential
- **Design Automation:** Automatic logo and icon generation from text
- **Educational Tools:** Interactive visual content creation
- **Web Development:** Dynamic SVG asset generation for responsive design
- **Publishing:** Scalable illustrations for digital and print media

### Technical Contributions
- **Open-Source Impact:** Novel SVG generation algorithms
- **Research Advancement:** Multi-modal AI for vector graphics
- **Optimization Techniques:** Efficient space utilization under constraints

This project demonstrates the successful integration of **cutting-edge generative AI**, **computer vision optimization**, and **algorithmic innovation** to solve a challenging real-world problem. The **Top 10.2% ranking** among 1,309 global participants validates the technical excellence and practical effectiveness of our solution in the competitive AI landscape. 