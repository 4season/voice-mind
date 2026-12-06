<p align="center">🇰🇷 한국어 | 🇺🇸 <a href="./README.md">English</a></p>

# Voice Mind

**AI 음성 분석 기반 마음 건강 자가점검 서비스**

> 스마트폰에서 **세 가지 질문에 말로 답하면, 목소리의 특징으로 우울 경향을 확률로 보여 주는** 마음 건강 자가점검 서비스입니다.

🏆 **Smart IT 창작물 경진대회 동상** (2026년 12월) · 캡스톤 디자인 졸업작품
허준호(소프트웨어전공) · 서수연(정보보호전공), 백석대학교 컴퓨터공학부

## 1. 소개

우울증 진료 인원은 4년 새 1.3배 늘어 2022년 약 100만 명이 되었지만[6], 정신장애를 겪은 사람 중 전문가의 도움을 받은 사람은 10명 중 1명꼴입니다[5]. 상담에는 **시간·비용·마음의 부담**이 따르기 때문입니다. 그래서 언제 어디서나 부담 없이 내 마음을 점검해 볼 수 있는 **첫 단계**가 필요하다고 생각했습니다.

## 2. 목표

- **간편한 검사**: 복잡한 설문 대신 몇 가지 질문에 말로 답하면 끝
- **높은 접근성**: 앱 설치 없이 스마트폰 브라우저로 바로 이용 (약 2–3분)
- **근거가 보이는 결과**: 확률 하나로 끝내지 않고 그래프와 쉬운 해설로 설명
- **안심하고 말하기**: 녹음은 암호화해 잠시만 보관하고 자동 삭제

| | 기존 설문형 검사 | Voice Mind |
|---|---|---|
| 답하는 방법 | 문항을 읽고 보기를 고름 | 평소처럼 말로 대답 |
| 분석하는 것 | 스스로 답한 점수 | 목소리에 담긴 소리의 특징 |
| 결과 | 점수와 단계 | 그래프 · 쉬운 해설 · 저장 |

## 3. 구현 과정

![이용 흐름](assets/flow.png)

1. **질문과 녹음**: Streamlit 웹앱이 질문을 글과 음성(TTS)으로 안내하고, 파형을 보며 답을 녹음합니다.
2. **목소리 특징 추출**: 무슨 말을 했는지가 아니라 **어떤 목소리로 말했는지**를 봅니다. 분석 서버가 openSMILE로 울림의 높이와 음색, 소리 크기의 떨림, 말하는 동안의 변화를 숫자로 바꾸고, 성별 기준으로 맞춥니다.
3. **모델 학습**: 공개 연구용 상담 인터뷰 음성(DAIC-WOZ)으로 로지스틱 회귀 모델을 학습하고, 점수를 이해하기 쉬운 확률로 바꾸는 보정을 했습니다.
4. **설명 가능한 리포트**: 다른 참가자들 사이에서 내 결과의 위치, 점수를 올리고 내린 특징, 점수가 확률이 되는 곡선을 함께 보여 줍니다.
5. **개인정보 보호와 배포**: 동의한 뒤에만 시작하고, 녹음은 검사마다 새 키로 암호화(Fernet: AES-128 + HMAC)해 결과가 나오면 자동으로 지웁니다. AI 학습에는 쓰지 않습니다. Docker로 배포하고 Tailscale로 고정 주소를 붙였습니다.

## 4. 결과

- 스마트폰에서 **접속 → 녹음 → 분석 → 리포트 저장까지 끝까지 동작하는** 모바일 웹 서비스를 완성했습니다.
- 결과와 함께 점수 분포·특징별 기여도·보정 곡선을 보여 주는 **설명 가능한 리포트**를 만들었습니다.
- Smart IT 창작물 경진대회에서 **동상**을 받았습니다.

<img src="assets/score_distribution.png" width="420" alt="학습 참가자들의 점수 분포 속 내 결과의 위치"/>

![특징별 기여도와 점수를 확률로 바꾸는 곡선](assets/explanation.png)

## 5. 고찰

LLM이 아닌 단순한 모델을 골랐기 때문에, 결과가 어떤 목소리 특징에서 나왔는지 사용자에게 그대로 보여 줄 수 있었습니다. 마음 건강처럼 민감한 주제에서는 정확한 숫자만큼이나 **왜 그런 결과가 나왔는지 설명하는 것**과 **안심하고 말할 수 있는 환경**이 중요하다는 것을 배웠습니다.

한계도 있습니다. 모델은 영어 인터뷰 140명으로 학습해서 한국어 화자에게는 아직 검증하지 못했고, 분석하려면 1분 이상 말해야 해서 짧은 대답에는 쓰기 어렵습니다. 이 과정에서 **학습 데이터의 언어와 표본이 실제 사용자와 맞아야 한다**는 것과, 서비스 설계가 모델의 조건에 맞춰져야 한다는 것을 배웠습니다. 다음 단계로 한국어 음성 데이터로 모델을 넓혀 보고 싶습니다.

> 결과는 참고용이며 의료적 진단을 대신하지 않습니다.

<sub>도구: Python, Streamlit, HTML·CSS, TTS, openSMILE, scikit-learn, Docker, Tailscale</sub>

## 참고문헌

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
