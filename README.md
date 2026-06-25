<div align="center">

<img src="https://capsule-render.vercel.app/api?type=venom&color=0:080B14,50:1e1b4b,100:312e81&height=280&section=header&text=Somesh%20Bharathwaj&fontSize=62&fontColor=e2e8f0&fontAlignY=45&desc=Applied%20AI%20Engineer%20%E2%80%94%20Building%20from%20First%20Principles&descSize=16&descColor=94a3b8&descAlignY=65&animation=fadeIn&stroke=7c3aed&strokeWidth=2" width="100%"/>

</div>

<br>

<div align="center">

[![Typing SVG](https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=500&size=15&duration=3000&pause=800&color=7C3AED&center=true&vCenter=true&multiline=true&repeat=true&width=600&height=80&lines=Transformer+%7C+GPT+%7C+RAG+%7C+Computer+Vision+%7C+NLP;B.Tech+CSE+%40+Amrita+%C2%B7+BS+DS%26AI+%40+IIT+Madras;Engineering+AI+Systems+%E2%80%94+not+just+using+them)](https://github.com/someshbharath)

</div>

<br>

<div align="center">

[![LinkedIn](https://img.shields.io/badge/LinkedIn-%230A66C2.svg?style=for-the-badge&logo=linkedin&logoColor=white)](https://linkedin.com/in/your-profile)
[![Email](https://img.shields.io/badge/Email-%237C3AED.svg?style=for-the-badge&logo=gmail&logoColor=white)](mailto:your@email.com)
[![Profile Views](https://komarev.com/ghpvc/?username=someshbharath&color=7C3AED&style=for-the-badge&label=PROFILE+VIEWS)](https://github.com/someshbharath)

</div>

<br>

---

<img src="https://capsule-render.vercel.app/api?type=rect&color=0:1e1b4b,100:0f0f1a&height=2&section=header" width="100%"/>

<br>

## `◈ ABOUT`

```
╭──────────────────────────────────────────────────────────────────────────╮
│                                                                          │
│   Somesh Bharathwaj                                  [ CGPA: 8.03 ]     │
│                                                                          │
│   B.Tech Computer Science · Amrita Vishwa Vidyapeetham                  │
│   BS Data Science & AI   · IIT Madras                                   │
│                                                                          │
│   Building toward: Applied AI Engineer                                   │
│   Focus: Transformers · LLMs · RAG Systems · CV · NLP                   │
│                                                                          │
│   Year 3 · India                        Status: [▓▓▓▓▓▓░░░░] Active    │
│                                                                          │
╰──────────────────────────────────────────────────────────────────────────╯
```

I'm not trying to apply every new framework. I'm trying to understand how this field actually works — at the level of gradients, attention, and system design — so I can build things that matter.

My method: read the paper → derive the math → implement from scratch → understand what broke and why.

<br>

---

## `◈ CURRENT FOCUS`

```yaml
# Q3 2024 — Active Work

primary:
  - name: "Transformer from Scratch"
    phase: "Implementing multi-head attention (encoder block)"
    reading: "Attention Is All You Need — Vaswani et al., 2017"
    
  - name: "GPT Architecture"  
    phase: "Character-level → BPE tokenization → scaling"
    reading: "Language Models are Few-Shot Learners — Brown et al., 2020"

secondary:
  - name: "Financial Sentiment Intelligence"
    phase: "Data pipeline + FinBERT integration"
    
  - name: "RAG System"
    phase: "Research & architecture planning"

math_this_week:
  - "Layer Normalization derivation — training stability"
  - "Variational inference — ELBO derivation"
  - "Relative positional encodings (RoPE vs ALiBi)"

dsa: "Dynamic Programming (interval DP) · LeetCode streak: 18d"
```

<br>

---

## `◈ PROJECTS`

<br>

<table>
<tr>
<td width="50%" valign="top">

### 🔧 Transformer from Scratch
`IN PROGRESS` &nbsp;·&nbsp; `PyTorch` &nbsp;·&nbsp; `NumPy`

Building the complete encoder-decoder architecture from the Vaswani et al. paper — scaled dot-product attention, multi-head attention, positional encoding, and full training loop — with **no high-level shortcuts**.

**Goal:** Train on a translation task. Understand every gradient.

```
Encoder   ████████░░  80%
Decoder   ████░░░░░░  40%
Training  ██░░░░░░░░  20%
```

[→ Repository](#)

</td>
<td width="50%" valign="top">

### 🧠 GPT from Scratch
`IN PROGRESS` &nbsp;·&nbsp; `PyTorch` &nbsp;·&nbsp; `tiktoken`

Autoregressive decoder-only Transformer. Starting character-level (Shakespeare), moving to BPE tokenization, then scaling experiments tracking loss curves and emergent behavior across model sizes.

**Goal:** Reproduce nanoGPT. Understand scaling laws empirically.

```
Char-level GPT   ██████░░░░  60%
BPE Tokenizer    ███░░░░░░░  30%
Scaling Expts    ░░░░░░░░░░   0%
```

[→ Repository](#)

</td>
</tr>

<tr>
<td width="50%" valign="top">

### 📚 RAG System
`PLANNED` &nbsp;·&nbsp; `FAISS` &nbsp;·&nbsp; `LangChain` &nbsp;·&nbsp; `FastAPI`

End-to-end retrieval-augmented generation: document ingestion, chunking strategy comparison, embedding + FAISS indexing, retrieval re-ranking, and faithfulness evaluation via RAGAS.

**Goal:** Production-grade RAG. Evaluate retrieval quality rigorously.

```
Architecture   ████████░░  80% (design)
Implementation ░░░░░░░░░░   0% (Q4 start)
```

[→ Repository](#)

</td>
<td width="50%" valign="top">

### 📈 Financial Sentiment Intelligence
`IN PROGRESS` &nbsp;·&nbsp; `HuggingFace` &nbsp;·&nbsp; `spaCy` &nbsp;·&nbsp; `Pandas`

NLP pipeline aggregating news, earnings calls, and market signals into sentiment scores. Analyzing correlation between rolling sentiment vectors and next-day price movement.

**Goal:** First honest correlation result between NLP signals and returns.

```
Data Pipeline  ██████████ 100%
FinBERT Scores █████████░  90%
Correlation    ████░░░░░░  40%
```

[→ Repository](#)

</td>
</tr>

<tr>
<td width="50%" valign="top">

### 🦠 Pneumonia Detection
`COMPLETED` &nbsp;·&nbsp; `TensorFlow` &nbsp;·&nbsp; `OpenCV`

CNN classifier on Kaggle Chest X-Ray dataset. Compared scratch training vs transfer learning (VGG16, ResNet50). Optimized for recall — false negatives matter more than accuracy in medical context.

**Result:** 93.2% accuracy · 0.97 AUC (ResNet50 fine-tuned)

[→ Repository](#)

</td>
<td width="50%" valign="top">

### 💳 Credit Card Fraud Detection
`COMPLETED` &nbsp;·&nbsp; `XGBoost` &nbsp;·&nbsp; `LightGBM`

Binary classification with 0.17% positive rate. Explored SMOTE, class weighting, and threshold tuning. Final metric: precision-recall AUC — not accuracy, which is meaningless here.

**Result:** 98.7% ROC-AUC · 89% Precision @ 85% Recall

[→ Repository](#)

</td>
</tr>
</table>

<br>

---

## `◈ TECH STACK`

<div align="center">

**— Languages —**

![Python](https://img.shields.io/badge/Python-Expert-3776AB?style=flat-square&logo=python&logoColor=white)
![C++](https://img.shields.io/badge/C++-Comfortable-00599C?style=flat-square&logo=cplusplus&logoColor=white)
![SQL](https://img.shields.io/badge/SQL-Proficient-4479A1?style=flat-square&logo=postgresql&logoColor=white)
![Bash](https://img.shields.io/badge/Bash-Comfortable-4EAA25?style=flat-square&logo=gnubash&logoColor=white)

**— AI / ML —**

![PyTorch](https://img.shields.io/badge/PyTorch-Proficient-EE4C2C?style=flat-square&logo=pytorch&logoColor=white)
![TensorFlow](https://img.shields.io/badge/TensorFlow-Proficient-FF6F00?style=flat-square&logo=tensorflow&logoColor=white)
![HuggingFace](https://img.shields.io/badge/HuggingFace-Proficient-FFD21F?style=flat-square&logo=huggingface&logoColor=black)
![scikit-learn](https://img.shields.io/badge/scikit--learn-Expert-F7931E?style=flat-square&logo=scikitlearn&logoColor=white)
![XGBoost](https://img.shields.io/badge/XGBoost-Proficient-1A5276?style=flat-square&logoColor=white)
![LangChain](https://img.shields.io/badge/LangChain-Learning-1C3C3C?style=flat-square)

**— Data & Infra —**

![NumPy](https://img.shields.io/badge/NumPy-Expert-013243?style=flat-square&logo=numpy&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-Expert-150458?style=flat-square&logo=pandas&logoColor=white)
![FAISS](https://img.shields.io/badge/FAISS-Learning-0084FF?style=flat-square&logo=meta&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-Comfortable-009688?style=flat-square&logo=fastapi&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-Learning-2496ED?style=flat-square&logo=docker&logoColor=white)

</div>

<br>

---

## `◈ WHERE I AM`

> Not a roadmap. A progress log — what's done, what's live, what's next on the workbench.

<br>

```
  MATHEMATICS          ██████████████████░░  done — gaps in variational inference
  ML CORE              ████████████████████  done — classical ML solid
  DEEP LEARNING        ████████████████░░░░  active — sequence models, layer norm
  TRANSFORMERS         █████████░░░░░░░░░░░  active — building encoder now
  ─────────────────────────────────────────────────────────────────────────
  LLMs                 ████░░░░░░░░░░░░░░░░  GPT from scratch in parallel
  AI SYSTEMS / RAG     ██░░░░░░░░░░░░░░░░░░  architecture phase, Q4 start
  RESEARCH / OSS       ░░░░░░░░░░░░░░░░░░░░  after systems foundation
```

<br>

**What each bar actually represents:**

| Track | Where I am right now |
|-------|----------------------|
| **Mathematics** | SVD, PCA, MLE — solid. Variational inference (ELBO) is the current gap. |
| **Deep Learning** | CNNs, ResNets, LSTMs done. Layer Norm derivation + training stability active. |
| **Transformers** | Scaled dot-product attention implemented. Encoder block in progress. |
| **LLMs** | Running GPT character-level in parallel — understand autoregression first. |
| **RAG / Systems** | Reading RAG paper + LlamaIndex. Architecture designed, coding starts Q4. |

<br>

**Math depth this month:**

```
Linear Algebra    [▓▓▓▓▓▓▓▓▓░] 90%   · SVD, PCA — done
Calculus          [▓▓▓▓▓▓▓░░░] 70%   · Matrix calculus for backprop — active  
Probability       [▓▓▓▓▓▓░░░░] 60%   · Variational inference — in progress
Optimization      [▓▓▓▓░░░░░░] 40%   · Second-order methods — queued
```

<br>

---

## `◈ GITHUB ACTIVITY`

<br>

<div align="center">

<img height="170" src="https://github-readme-stats.vercel.app/api?username=someshbharathwaj-ops&show_icons=true&hide_border=true&bg_color=080B14&title_color=7C3AED&icon_color=06B6D4&text_color=94A3B8&ring_color=7C3AED&rank_icon=github&include_all_commits=true" />
&nbsp;
<img height="170" src="https://github-readme-stats.vercel.app/api/top-langs/?username=someshbharathwaj-ops&layout=compact&hide_border=true&bg_color=080B14&title_color=7C3AED&text_color=94A3B8&langs_count=6" />

<br><br>

<img width="92%" src="https://github-readme-streak-stats.herokuapp.com?user=someshbharathwaj-ops&hide_border=true&background=080B14&ring=7C3AED&fire=06B6D4&currStreakLabel=94A3B8&sideLabels=94A3B8&dates=4B5563&stroke=1e1b4b&currStreakNum=E2E8F0&sideNums=E2E8F0" />

<br><br>

<img width="92%" src="https://github-readme-activity-graph.vercel.app/graph?username=someshbharathwaj-ops&bg_color=080B14&color=7C3AED&line=7C3AED&point=06B6D4&hide_border=true&area=true&area_color=1e1b4b" />

</div>

<br>

---

## `◈ WHAT I'M NOT DOING`

Worth being honest about tradeoffs:

```
✗  Chasing hackathon certificates
✗  Completing MOOCs without reading the underlying papers  
✗  Learning 10 new frameworks simultaneously
✗  Optimizing for LinkedIn metrics
✗  Following "learn AI in 30 days" content

✓  Reading papers before tutorials
✓  Implementing architectures before using libraries
✓  Keeping this profile current, not polished for appearance
```

<br>

---

## `◈ ACTIVE CHECKLIST`

> Things I'm working through right now. Not goals — tasks.

```
  This quarter
  ─────────────────────────────────────────────────────────────────
  ◻  Transformer: encoder + decoder complete, train on IWSLT subset
  ◻  GPT: character-level done, val loss < 1.5 on Shakespeare
  ◻  RAG: minimal prototype working — local docs → FAISS → generation
  ◻  LeetCode: 150 problems (DP, graphs, trees patterns done)
  ◻  3 project READMEs — architecture diagrams + honest result tables
  
  Ongoing
  ─────────────────────────────────────────────────────────────────
  ◻  Read + annotate 1 foundational paper per week
  ◼  DSA daily (~45 min) — current: interval DP
  ◼  Layer Norm derivation — why it stabilizes Transformer training
```

<br>

---

## `◈ CONNECT`

```
I'm open to:

  → Technical discussions on AI/ML architecture and implementation
  → Research collaboration with students working on similar problems  
  → Internship opportunities in AI/ML Engineering or Research
  → Feedback on any of my implementations (especially if something's wrong)

  Email:    your@email.com
  LinkedIn: linkedin.com/in/your-profile
```

<br>

<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:080B14,50:1e1b4b,100:312e81&height=120&section=footer&fontSize=14&fontColor=4B5563&desc=Updated%20regularly%20%C2%B7%20Honest%20about%20progress&descAlignY=65&descSize=12&descColor=4B5563" width="100%"/>

</div>
