<p align="center">🇰🇷 <a href="./README.ko.md">한국어</a> | 🇺🇸 English</p>

# Voice Mind

**Self-Screening for Depressive Tendency from Acoustic Speech Features**

> A mental-health self-check: **answer three questions aloud on your phone, and it shows the probability of depressive tendency from features of your voice**.

🏆 **Bronze Prize, Smart IT Creative Work Competition** (December 2026) · Capstone design project
Junho Heo 허준호 (Software) · 서수연 (Information Security), Division of Computer Engineering, Baekseok University

## 1. Introduction

More people are being treated for depression, yet few actually get professional help. We felt there should be a **first step** that helps people notice when they are struggling and reach out.

## 2. Goals

- A self-check that opens from one link, with no app, in 2–3 minutes
- A result that shows **its evidence**, not just a probability
- Privacy that makes people comfortable sharing their voice

## 3. Implementation

1. **Questions and recording**: a Streamlit web app plays each question as speech (TTS) and records the answer with a live waveform.
2. **Voice features**: the analysis server extracts acoustic features such as pitch, jitter, and timbre with openSMILE.
3. **Model**: a logistic regression trained on interview audio (DAIC-WOZ), with calibration that turns the score into a probability.
4. **Explainable report**: graphs show where the result falls among other participants, which voice features raised or lowered the score, and how the score becomes a probability.
5. **Privacy and deployment**: each recording is encrypted with a new key and deleted after the result; the service runs in Docker.

## 4. Results

- A service that **works end to end on a smartphone**: open, record, analyze, and save the report.
- An **explainable report** with the score distribution, feature contributions, and calibration curve.
- **Bronze Prize** at the Smart IT Creative Work Competition.

## 5. Discussion

Choosing a simple model instead of an LLM let us show users exactly which voice features shaped their result. For a sensitive topic like mental health, I learned that **explaining why** and **making it safe to speak** matter as much as the number itself.

There are limits. The model was trained on English interviews from 140 participants and has not been validated on Korean speakers, and it needs at least a minute of speech, so short answers are hard to analyze. This taught me that **the language and sample of the training data must match the real users**, and that the service design has to follow the model's requirements. Next, I would like to extend the model with Korean speech data.

> Results are for reference only and do not replace a medical diagnosis.

<sub>Tools: Python, Streamlit, openSMILE, scikit-learn, Docker · Data: DAIC-WOZ [1]</sub>

## References

1. Gratch, J. et al. (2014). The Distress Analysis Interview Corpus of human and computer interviews. *LREC 2014*.
2. Eyben, F. et al. (2016). The Geneva Minimalistic Acoustic Parameter Set (GeMAPS). *IEEE Trans. Affective Computing*, 7(2).
3. Platt, J. C. (1999). Probabilistic outputs for support vector machines. *Advances in Large Margin Classifiers*.
4. Ministry of Health and Welfare & National Center for Mental Health, Korea (2021). 2021 National Mental Health Survey (2021년 정신건강실태조사).
5. Health Insurance Review & Assessment Service, Korea (2024). Trends in patients treated for depression (F32·F33), 2018–2022.
