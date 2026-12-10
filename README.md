<p align="center"><img src="assets/logo.png" width="360" alt="voice mind"/></p>
<p align="center">🇰🇷 <a href="./README.ko.md">한국어</a> | 🇺🇸 English</p>

# Voice Mind

**Self-Screening for Depressive Tendency from Acoustic Speech Features**

> A website that **shows the probability of depressive tendency from features of your voice** after you answer three questions aloud.

🏆 **Bronze Prize, Smart IT Creative Work Competition** (December 2026) · Capstone design project
Junho Heo 허준호 (Software) · 서수연 (Information Security), Division of Computer Engineering, Baekseok University

> 🚧 **The code is being cleaned up** and will be added to this repository soon.

## At a glance

![Voice Mind poster (in Korean)](assets/panel.jpg)

*The poster is in Korean.*

## Summary

- **Use**: a website, so nothing to install. Open one link in any browser, on a PC, tablet, or phone; about 2–3 minutes. Listen → answer aloud → see the result → save
- **Analysis**: acoustic voice features (openSMILE) → logistic regression → probability, with graphs that explain the result
- **Privacy**: starts only after consent; each recording is encrypted with a new key and deleted after the result

> Results are for reference only and do not replace a medical diagnosis.

<details>
<summary>References</summary>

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
</details>
