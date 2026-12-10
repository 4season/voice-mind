<p align="center"><img src="assets/logo.png" width="360" alt="voice mind"/></p>
<p align="center">🇰🇷 한국어 | 🇺🇸 <a href="./README.md">English</a></p>

# Voice Mind

**AI 음성 분석 기반 마음 건강 자가점검 서비스**

> 웹사이트에서 **세 가지 질문에 말로 답하면, 목소리의 특징으로 우울 경향을 확률로 보여 주는** 서비스입니다.

🏆 **Smart IT 창작물 경진대회 동상** (2026년 12월) · 캡스톤 디자인 졸업작품
허준호(소프트웨어전공) · 서수연(정보보호전공), 백석대학교 컴퓨터공학부

> 🚧 **코드는 현재 정리 중입니다.** 정리가 끝나는 대로 이 저장소에 올릴 예정입니다.

## 한눈에 보기

![Voice Mind 판넬](assets/panel.jpg)

## 핵심 요약

- **이용**: 웹사이트라 설치가 필요 없습니다. PC·태블릿·스마트폰 어디서든 링크 하나로 접속, 약 2–3분. 질문 듣기 → 말로 답하기 → 결과 확인 → 저장
- **분석**: 목소리의 음향 특징(openSMILE)을 로지스틱 회귀로 분석해 확률로 보여 주고, 그 근거를 그래프로 설명
- **개인정보**: 동의한 뒤에만 시작, 검사마다 새 키로 암호화, 결과가 나오면 녹음 자동 삭제

> 결과는 참고용이며 의료적 진단을 대신하지 않습니다.

<details>
<summary>참고문헌</summary>

**데이터셋 (DAIC-WOZ)**
1. Gratch, J. et al. (2014). The Distress Analysis Interview Corpus of human and computer interviews. *LREC 2014*, 3123–3128.
2. DeVault, D. et al. (2014). SimSensei Kiosk: A virtual human interviewer for healthcare decision support. *AAMAS 2014*, 1061–1068.
3. Ringeval, F. et al. (2017). AVEC 2017: Real-life depression, and affect recognition workshop and challenge. *AVEC '17*, 3–9. doi:10.1145/3133944.3133953

**우울 척도**
4. Kroenke, K. et al. (2009). The PHQ-8 as a measure of current depression in the general population. *J. Affect. Disord.*, 114(1–3), 163–173. doi:10.1016/j.jad.2008.06.026

**국내 현황**
5. 보건복지부·국립정신건강센터 (2021). 2021년 정신건강실태조사 결과 발표 (보도자료, 2021.12.27.).
6. 건강보험심사평가원 (2024). 생활 속 질병·진료행위 통계: 우울증(F32·F33) 진료 인원 추이 (2018–2022년).

**음성 특징**
7. Eyben, F. et al. (2016). The Geneva Minimalistic Acoustic Parameter Set (GeMAPS) for voice research and affective computing. *IEEE Trans. Affective Computing*, 7(2), 190–202. doi:10.1109/TAFFC.2015.2457417
8. Eyben, F., Wöllmer, M., & Schuller, B. (2010). openSMILE: The Munich versatile and fast open-source audio feature extractor. *ACM MM '10*, 1459–1462. doi:10.1145/1873951.1874246

**리뷰 논문**
9. Almaghrabi, S. A., Clark, S. R., & Baumert, M. (2023). Bio-acoustic features of depression: A review. *Biomed. Signal Process. Control*, 85, 105020. doi:10.1016/j.bspc.2023.105020
10. Cummins, N. et al. (2015). A review of depression and suicide risk assessment using speech analysis. *Speech Communication*, 71, 10–49. doi:10.1016/j.specom.2015.03.004

**모델**
11. Platt, J. C. (1999). Probabilistic outputs for support vector machines and comparisons to regularized likelihood methods. *Advances in Large Margin Classifiers*, 61–74. MIT Press.
</details>
