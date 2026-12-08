---
title: "Offline Reasoning for Efficient Recommendation: LLM-Empowered Persona-Profiled Item Indexing"
collection: publications
category: manuscripts
permalink: /publication/2026-02-25-persona4rec
excerpt: 'Deogyong Kim*, <b>Junseong Lee*</b>, Jeongeun Lee, Changhoe Kim, Junguel Lee, Jungseok Lee, Dongha Lee. (*equal contribution) NAVER industry–academia collaboration.'
date: 2026-02-25
venue: 'arXiv preprint arXiv:2602.21756'
paperurl: 'https://arxiv.org/abs/2602.21756'
citation: 'Deogyong Kim*, <b>Junseong Lee*</b>, Jeongeun Lee, Changhoe Kim, Junguel Lee, Jungseok Lee, Dongha Lee. (2026). "Offline Reasoning for Efficient Recommendation: LLM-Empowered Persona-Profiled Item Indexing." <i>arXiv preprint arXiv:2602.21756</i>.'
---

**Authors:** Deogyong Kim\*, **Junseong Lee\***, Jeongeun Lee, Changhoe Kim, Junguel Lee, Jungseok Lee, Dongha Lee (\*co-first authors) — Yonsei University / NAVER

**Paper:** [arXiv:2602.21756](https://arxiv.org/abs/2602.21756)

![Persona4Rec framework]({{ site.url }}{{ site.baseurl }}/images/persona4rec/framework_overview.png)

**Persona4Rec** moves expensive LLM reasoning out of the online recommendation loop. Instead of calling an LLM for every user request, we use an LLM *offline* to build persona profiles for each item — describing which kinds of users would enjoy it and why — and index items by these personas. At serving time, users are matched against the persona-profiled item index, keeping the reasoning benefits of LLMs while greatly reducing recommendation inference cost.

This work was conducted as an industry–academia collaboration with **NAVER**, and received the [**Excellence Award**]({{ site.baseurl }}/talks/2026-11-25-ai-sw-talent-festival) (President of the AI·SW-Centered University Council Award) at the 2026 AI·SW Talent Festival as Yonsei University's representative entry.
