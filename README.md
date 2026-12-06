<p align="center">🇰🇷 <a href="./README.ko.md">한국어</a> | 🇺🇸 English</p>

# Voice Mind

**Self-Screening for Depressive Tendency from Acoustic Speech Features**

Capstone design project · Division of Computer Engineering, Baekseok University
Junho Heo 허준호 (Software) · 서수연 (Information Security)

🏆 Bronze Prize, Smart IT Creative Work Competition (December 2026)

> ⚠️ Results are for reference only and do not replace a medical diagnosis.

## Overview

The user answers three questions aloud on a smartphone, and a machine-learning model reports the probability of depressive tendency from acoustic features of the voice. The goal is not diagnosis but a prompt to reflect during difficult times and to seek counseling or care. The basis of each result is shown in graphs, and recordings are encrypted and then deleted automatically.

## How it works

1. **Listen**: Questions are played as speech (TTS).
2. **Answer aloud**: A waveform shows the recording status.
3. **See the result**: Depressive tendency is shown as a probability.
4. **Save**: The report can be saved as an image or PDF.

No app installation is needed: one link opens the service, and a session takes about 2–3 minutes.

## System

| Component | Role | Tools |
|---|---|---|
| Web app | Questions · recording · report | Streamlit, TTS |
| Analysis server | Acoustic feature extraction | Python, openSMILE |
| ML model | Depressive-tendency estimate | Logistic regression (scikit-learn) |

Deployed on a server in Docker containers and reached externally through Tailscale.

## Model training and analysis

| Item | Setting |
|---|---|
| Data | DAIC-WOZ interview audio [1], 140 participants (42 depressed, PHQ-8 ≥ 10) |
| Acoustic features | openSMILE eGeMAPS v02, 88 features [2], standardized by sex |
| Classifier | L1 logistic regression (C = 1, balanced class weights), 38 features selected |
| Calibration | Platt scaling [3] on out-of-fold scores from 10 × 5-fold cross-validation |

## Explainable report

Instead of a single probability, the report shows the evidence and the computation:

- where this result falls within the score distribution of the 140 training participants
- per-feature contributions that raised or lowered the score
- the calibration curve mapping model score to probability

Computation:

1. Feature standardization: $z_i = (x_i - \mu_{i,g}) / \sigma_{i,g}$ (g = sex)
2. Model score: $f = \beta_0 + \sum_i \beta_i z_i$ (weighted sum of 38 features; each term $\beta_i z_i$ is a contribution)
3. Calibration: $p = 1 / (1 + e^{-(a f + b)})$

## Privacy

- Starts only after consent to recording and analysis
- Encrypted with a new key for every session (AES-128 + HMAC)
- Recordings deleted automatically after the result
- Recordings are not used for AI training

## Limitations

- **Language and sample**: Trained on English interviews from 140 participants; not yet validated on Korean speakers.
- **Performance**: Cross-validated AUC is about 0.64, with room to improve using Korean and larger datasets.
- **Speech length**: At least one minute of speech is needed, which limits short answers.

## Repository status

This repository currently contains only the project description.

## References

1. Gratch, J. et al. (2014). The Distress Analysis Interview Corpus of human and computer interviews. *LREC 2014*.
2. Eyben, F. et al. (2016). The Geneva Minimalistic Acoustic Parameter Set (GeMAPS). *IEEE Trans. Affective Computing*, 7(2).
3. Platt, J. C. (1999). Probabilistic outputs for support vector machines. *Advances in Large Margin Classifiers*.
