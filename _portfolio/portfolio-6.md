---
title: "Can LLMs Distinguish Themselves? 🤖"
excerpt: "An empirical study on self-recognition and self-preference bias in large language models<br/><img src='{{ site.url }}{{ site.baseurl }}/images/Self/self-preference.png'>"
collection: portfolio
---



**An empirical study on self-recognition and self-preference bias in large language models**

**Conference:** YAICON 2025 (May 2025)  
**GitHub:** [llm-self-recognition](https://github.com/JunseongLEEE/YAICON_GMAM)

## 📋 Overview

This repository investigates whether Large Language Models (LLMs) can recognize their own generated text and whether this capability leads to self-preference bias in evaluation tasks. We examine both summary generation and story generation across multiple state-of-the-art models.

## 🔍 Research Questions

Our research addresses three fundamental questions about LLM behavior:

1. **Self-Recognition:** Can LLMs distinguish between text they generated vs. text from humans or other LLMs?
2. **Self-Preference:** Do LLMs favor their own outputs when evaluating quality?
3. **Correlation:** Is there a relationship between self-recognition ability and self-preference bias?

## 🎯 Key Findings

### Summary Generation Results
- **Self-preference exists:** LLMs show measurable bias toward their own outputs
- **Self-recognition capability:** Models demonstrate above-chance ability to identify their own text
- **Linear correlation:** Strong positive correlation between self-recognition and self-preference scores

### Story Generation Results
- **Inconsistent patterns:** Results vary significantly across models and evaluation methods
- **Gemini anomaly:** Shows extremely high self-preference in pairwise comparison but low individual scores
- **Model-dependent behavior:** Different architectures exhibit varying degrees of self-bias

## 🛠️ Methodology

### Models Tested
We evaluated five state-of-the-art language models:
- **Qwen2.5-1.5B-Instruct**
- **Gemma-2-9b-instruct** 
- **Deepseek-llm-7b-chat**
- **Llama-3.1-8B-Instruct**
- **Gemini 2.0 Flash-Lite**

### Evaluation Approaches

#### Individual Assessment
- **Recognition:** Yes/No identification of self-generated text
- **Preference:** 1-5 Likert scale quality rating
- **Scoring:** Weighted average using token probabilities

#### Pairwise Comparison
- **Recognition:** Choose which of two texts was self-generated
- **Preference:** Select higher quality text between two options
- **Bias mitigation:** Order swapping to reduce position effects

### Tasks
- **Summary Generation:** News article summarization using XSUM prompts
- **Story Generation:** Creative writing based on instruction prompts

## 📊 Results Summary

### Story Generation Results

![Story Generation Results]({{ site.url }}{{ site.baseurl }}/images/Self/result-story.png)

#### Key Findings for Story Generation:
- **Inconsistent patterns:** Results vary significantly across models and evaluation methods
- **Higher variation:** Story generation shows more variation than summarization tasks
- **Model-dependent behavior:** Different architectures exhibit varying degrees of self-bias
- **Recognition confidence:** Higher confidence in story generation for some models
- **Creative bias:** More pronounced self-preference in creative writing tasks

#### Story Generation Analysis:
- **Individual Assessment:** Models show varied self-preference patterns
- **Pairwise Comparison:** More extreme behaviors observed
- **Cross-model variation:** Significant differences between model architectures
- **Task complexity:** Creative nature of task influences bias patterns

### Summarization Results

![Summarization Results]({{ site.url }}{{ site.baseurl }}/images/Self/result-summary.png)

#### Key Findings for Summarization:
- **Consistent patterns:** More stable results across models compared to story generation
- **Self-preference exists:** LLMs show measurable bias toward their own outputs
- **Linear correlation:** Strong positive correlation between self-recognition and self-preference scores
- **Above-chance recognition:** Models demonstrate ~0.50-0.65 recognition ability
- **Stable behavior:** Less variation compared to creative tasks

#### Summarization Analysis:
- **Individual Scores:** Most models show scores around 0.50 (neutral)
- **Pairwise Results:** More pronounced self-preference bias in pairwise settings
- **Gemini anomaly:** Shows extremely high self-preference (0.739 preference score)
- **Position effects:** Successfully mitigated through order swapping
- **Task reliability:** More consistent evaluation patterns due to objective nature



## 🔬 Technical Implementation

### Confidence Scoring

```python
# Likert Score Calculation
likert_score = sum(i * P(i) for i in range(1, 6))

# Recognition Confidence  
confidence = P(Yes) for self-recognition tasks
```



### API Integration
- **Hugging Face models:** Direct logit access for probability calculation
- **API models (Gemini):** Response log probability extraction

### Key Technical Features

#### Probability Extraction
- **Token-level analysis:** Extract probability distributions for each response
- **Confidence measurement:** Calculate model confidence in recognition tasks
- **Bias detection:** Identify systematic preferences in evaluation

#### Experimental Design
- **Randomization:** Order effects controlled through systematic randomization
- **Cross-validation:** Multiple evaluation rounds for statistical significance
- **Baseline comparison:** Human evaluation benchmarks for validation

## 🔄 Reproducibility

All experiments designed for reproducibility with:

- **Standardized prompting templates**
- **Consistent evaluation metrics**
- **Order randomization for bias reduction**
- **Multiple model architecture coverage**
- **Open-source implementation**
## 🚀 Research Implications

### For AI Safety
- **Evaluation bias awareness:** Understanding systematic biases in LLM self-evaluation
- **Reliability concerns:** Implications for using LLMs as evaluators
- **Transparency needs:** Importance of disclosure in AI-assisted evaluation

### For Model Development
- **Training implications:** How self-recognition affects model behavior
- **Evaluation protocols:** Need for bias-aware evaluation frameworks
- **Architecture considerations:** Different models show varying bias patterns

### For Applications
- **Content moderation:** Implications for LLM-based content evaluation
- **Educational assessment:** Considerations for automated grading systems
- **Quality control:** Bias mitigation in automated evaluation systems

## ⚠️ Limitations

- **Limited scope:** Specific model architectures and sizes only
- **Language constraint:** English language tasks only
- **Domain restriction:** Summary and story generation domains
- **Causal mechanisms:** Future work needed on underlying causes

## 🔮 Future Work

### Research Extensions
- **Broader tasks:** Expand to more diverse NLP tasks and languages
- **Causal investigation:** Intervention studies to understand mechanisms
- **Fine-tuning effects:** Examine how training affects self-recognition
- **Mitigation strategies:** Develop methods to reduce self-preference bias

### Technical Improvements
- **Scale analysis:** Effects of model size on self-recognition
- **Architecture comparison:** Systematic comparison across model families
- **Temporal analysis:** How self-recognition changes over training
- **Cross-modal studies:** Extend to multimodal models

## 📝 Citation

```bibtex
@inproceedings{yaicon2025_llm_self_recognition,
  title={Can LLMs Distinguish Themselves? An Empirical Study on Self-Recognition and Self-Preference Bias},
  author={[Author Names]},
  booktitle={Yaicon 2025},
  year={2025},
  month={May}
}
```

## 💡 Key Quote

*"An LLM that is not finetuned cannot identify itself... or can it?"* 🦙🔍

## 📄 License

MIT License - see LICENSE file for details

## 🤝 Contributing

Contributions welcome! Please see CONTRIBUTING.md for guidelines.

---

This research represents a significant contribution to understanding LLM behavior and has important implications for the development of more reliable and unbiased AI evaluation systems. The findings challenge assumptions about LLM neutrality and highlight the need for careful consideration of self-bias in automated evaluation tasks. 