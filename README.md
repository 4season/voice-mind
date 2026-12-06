<p align="center">🇰🇷 <a href="./README.ko.md">한국어</a> | 🇺🇸 English</p>

# Voice Mind

**Self-Screening for Depressive Tendency from Acoustic Speech Features**

> A mental-health self-check: **answer three questions aloud on your phone, and it shows the probability of depressive tendency from features of your voice**.

🏆 **Bronze Prize, Smart IT Creative Work Competition** (December 2026) · Capstone design project
Junho Heo 허준호 (Software) · 서수연 (Information Security), Division of Computer Engineering, Baekseok University

## 1. Introduction

In Korea, the number of people treated for depression grew 1.3-fold in four years, to about one million in 2022 [6], yet only about one in ten people with a mental disorder has received professional help [5]. Counseling costs **time, money, and emotional effort**. We wanted a **first step** anyone can take, anytime, to check in on their mind.

## 2. Goals

- **Simple**: answer a few questions aloud instead of a long questionnaire
- **Accessible**: no app; opens in a phone browser (about 2–3 minutes)
- **Explained**: graphs and plain-language notes, not just one probability
- **Safe to speak**: recordings are encrypted, kept briefly, and deleted automatically

| | Questionnaire test | Voice Mind |
|---|---|---|
| How you answer | Read items, pick options | Speak naturally |
| What is analyzed | Self-reported score | Acoustic features of the voice |
| Result | Score and level | Graphs · plain explanation · save |

## 3. Implementation

![User flow](assets/flow.png)

1. **Questions and recording**: a Streamlit web app presents each question as text and speech (TTS) and records the answer with a live waveform.
2. **Voice features**: the service looks at **how** you speak, not what you say. The analysis server uses openSMILE to turn resonance and timbre, loudness jitter, and changes over the utterance into numbers, normalized by sex.
3. **Model**: a logistic regression trained on public research interview audio (DAIC-WOZ), with calibration that turns the score into an easy-to-read probability.
4. **Explainable report**: shows where your result falls among other participants, which features raised or lowered the score, and the curve that turns the score into a probability.
5. **Privacy and deployment**: starts only after consent; each recording is encrypted with a new key (Fernet: AES-128 + HMAC) and deleted after the result, and never used for training. Deployed with Docker, reachable at a fixed address via Tailscale.

## 4. Results

- A mobile web service that **works end to end**: open, record, analyze, and save the report.
- An **explainable report** with the score distribution, feature contributions, and calibration curve.
- **Bronze Prize** at the Smart IT Creative Work Competition.

<img src="assets/score_distribution.png" width="420" alt="Where the result falls among training participants"/>

![Feature contributions and the score-to-probability curve](assets/explanation.png)

## 5. Discussion

Choosing a simple model instead of an LLM let us show users exactly which voice features shaped their result. For a sensitive topic like mental health, I learned that **explaining why** and **making it safe to speak** matter as much as the number itself.

There are limits. The model was trained on English interviews from 140 participants and has not been validated on Korean speakers, and it needs at least a minute of speech, so short answers are hard to analyze. This taught me that **the language and sample of the training data must match the real users**, and that the service design has to follow the model's requirements. Next, I would like to extend the model with Korean speech data.

> Results are for reference only and do not replace a medical diagnosis.

<sub>Tools: Python, Streamlit, HTML·CSS, TTS, openSMILE, scikit-learn, Docker, Tailscale</sub>

## References

**Dataset (DAIC-WOZ)**
1. Gratch, J. et al. (2014). The Distress Analysis Interview Corpus of human and computer interviews. *LREC 2014*, 3123–3128.
2. DeVault, D. et al. (2014). SimSensei Kiosk: A virtual human interviewer for healthcare decision support. *AAMAS 2014*, 1061–1068.
3. Ringeval, F. et al. (2017). AVEC 2017: Real-life depression, and affect recognition workshop and challenge. *AVEC '17*, 3–9. doi:10.1145/3133944.3133953

**Depression scale**
4. Kroenke, K. et al. (2009). The PHQ-8 as a measure of current depression in the general population. *J. Affect. Disord.*, 114(1–3), 163–173. doi:10.1016/j.jad.2008.06.026

**Korean statistics**
5. Ministry of Health and Welfare & National Center for Mental Health, Korea (2021). 2021 National Mental Health Survey results (press release, 2021-12-27).
6. Health Insurance Review & Assessment Service, Korea (2024). Patients treated for depression (F32·F33), 2018–2022.

**Voice features**
7. Eyben, F. et al. (2016). The Geneva Minimalistic Acoustic Parameter Set (GeMAPS) for voice research and affective computing. *IEEE Trans. Affective Computing*, 7(2), 190–202. doi:10.1109/TAFFC.2015.2457417
8. Eyben, F., Wöllmer, M., & Schuller, B. (2010). openSMILE: The Munich versatile and fast open-source audio feature extractor. *ACM MM '10*, 1459–1462. doi:10.1145/1873951.1874246

**Reviews**
9. Almaghrabi, S. A., Clark, S. R., & Baumert, M. (2023). Bio-acoustic features of depression: A review. *Biomed. Signal Process. Control*, 85, 105020. doi:10.1016/j.bspc.2023.105020
10. Cummins, N. et al. (2015). A review of depression and suicide risk assessment using speech analysis. *Speech Communication*, 71, 10–49. doi:10.1016/j.specom.2015.03.004

**Model**
11. Platt, J. C. (1999). Probabilistic outputs for support vector machines and comparisons to regularized likelihood methods. *Advances in Large Margin Classifiers*, 61–74. MIT Press.
