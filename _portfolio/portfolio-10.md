---
title: "Remember Me: RAG-based Memory Capsule for People with Mild Dementia"
excerpt: "Grand Prize at the 2025 Korea–Japan SW·AI Hackathon — a hallucination-free RAG memory app built in 2 days by a Korea–Japan team"
collection: portfolio
header:
  teaser: memory_capsule.png
---

**Project Date:** 2025.05  
**🏆 Award:** **Grand Prize (1st overall)** — 2025 Korea × Japan SW·AI Hackathon *The Bridge* (Code Chrysalis, Tokyo) — 1st among 8 teams  
**Team:** Mixed Korea–Japan team from 4 universities (The University of Tokyo, Waseda University, Korea University, Yonsei University) — **Team Leader**

## Project Overview

A "memory capsule" app that helps dementia patients recall their own lives. Family members and caregivers store the patient's personal information and memories, and the app answers the patient's questions about them in natural language.

Because wrong answers can confuse or distress patients, the core design goal was to **provide patient information without hallucination**.

## System Overview

![Remember Me system overview]({{ site.url }}{{ site.baseurl }}/images/memory_capsule.png)

- **Store:** daily memories (events, people, places, to-dos) are recorded by the user or caregiver, passed through a **privacy filter** that masks phone numbers, addresses and ID numbers, then structured by an LLM with metadata and stored in a per-user vector DB
- **Recall:** for a natural-language question, the LLM extracts date/person constraints for **metadata filtering**, retrieves the top-k memories, and generates an answer **only from retrieved memories**

## Key Work

- **Team leadership:** Led a mixed Korea–Japan team across 4 universities to build the app in a 1-night, 2-day hackathon
- **RAG pipeline:** Designed a Retrieval-Augmented Generation pipeline so that answers are grounded only in stored patient records
- **Metadata filtering:** Incorporated feedback from industry ML engineers and added metadata filtering to retrieve only relevant, patient-specific records
- **Ablation study:** Ran ablations to verify how each component contributed to answer accuracy

## Award

See the [award details]({{ site.baseurl }}/talks/2025-05-18-korea-japan-hackathon).

![Korea Japan Hackathon Certificate]({{ site.url }}{{ site.baseurl }}/images/korea-japan-hackathon-certificate.jpg)
