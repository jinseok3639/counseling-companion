# 상담 스킬 평가(eval)를 위한 공개 자료 조사

`counseling-companion` 스킬(비지시적 Rogers/MI 기반 + 선택적 CBT/ACT + 위기 전환 로직)이 실제로 상담을 잘 수행하는지 평가할 eval을 만들기 위해, 공개된 상담 대화 데이터셋과 평가 기준(rubric)을 조사했다. 결론부터: **이 스킬을 그대로 평가할 수 있는 기성 데이터셋은 없다.** 대부분 영어·전문 상담사 대상이고, 이 스킬처럼 "한국어 + 비지시적 반영 + 상황별 위기 전환"을 하나로 묶은 것은 없다. 대신 아래 자료들은 (1) 채점 기준(rubric)의 뼈대, (2) "좋은 반영이 뭔지" 감을 잡는 참고 예시, (3) 위기 시나리오를 만드는 방법론으로 쓸 수 있다.

## A. 사람 상담 대화 + 품질/행동 라벨이 있는 공개 데이터셋

| 자료 | 규모 | 접근성 | 이 스킬 평가에 쓰는 법 |
|---|---|---|---|
| **AnnoMI** — github.com/uccollab/AnnoMI | MI 상담 133개 대화, 발화 단위 라벨 | 무료 공개 (CSV) | 고품질/저품질 라벨 + 상담사 행동(반영/질문/정보제공, 반영의 단순/복합, 질문의 개방/폐쇄) + 내담자 발화(변화대화/유지대화/중립) 라벨까지 있어서, `mi-rogers-core.md`의 OARS·질문유형·변화대화 섹션과 거의 1:1로 대응한다. **"좋은 반영 vs 나쁜 반영" 예시를 눈으로 확인하기 가장 좋은 자료.** |
| **Pérez-Rosas et al., HighLow-Quality MI 데이터셋** (LREC 2018, umich.edu 논문) | 259개 세션, 155 고품질/104 저품질 | 논문 형태, 데이터 접근은 저자 문의 필요할 수 있음 | MITI 코딩 기반 품질 라벨 — AnnoMI의 대체/보완 자료. |
| **HOPE 데이터셋** | 상담 영상 발화 12.9k개 | 논문/요청 기반 | 발화행위(dialog-act) 분류 라벨. 상담 흐름(관계형성→탐색→정리 등) 단계 구분에 참고. |
| **MEMO 데이터셋** | HOPE와 연계 | 논문/요청 기반 | 상담 요약 라벨 — Claude의 "세션 요약" 기능 평가에 참고 가능하나 우선순위 낮음. |
| **Psych8k** (HuggingFace, EmoCareAI/ChatPsychiatrist) | 실제 상담 녹음 약 260건 기반 | 무료 공개 (HF) | 영어 실제 상담 대화 원문 — 스타일 참고용. |
| **CounselChat** (HuggingFace, nbertagnolli/counsel-chat) | 3.6k Q&A | 무료 공개, MIT license | 단발 질문-답변이라 "대화"는 아니지만, 전문 상담사가 실제로 어떻게 답하는지 톤 참고에 유용. |
| **ESConv** (arXiv 2106.01144) | 1,300개 크라우드소싱 대화 | 무료 공개 | Hill의 Helping Skills 이론 기반 3단계(탐색-위로-행동) + 8가지 지지 전략 라벨. `crisis-protocol.md`의 "비급성이지만 무거운 상태 — 곁에 있어주기" 섹션과 결이 비슷해서, 그 부분 eval 시나리오 참고에 적합. |

## B. 표준화된 충실도(fidelity) 평가 척도 — "무엇을 채점할지"의 기준

데이터셋이 아니라 임상 현장에서 상담사 역량을 채점하는 데 쓰는 표준 척도다. 이 스킬이 근거로 삼는 이론과 정확히 대응해서, **채점 rubric의 원재료로 가장 직접 쓸 수 있다.**

| 척도 | 무엇을 재는지 | 이 스킬과의 관계 |
|---|---|---|
| **MITI 4.2.1** (motivationalinterviewing.org 공식 PDF, 무료) | MI 기법 충실도(반영 비율, 열린질문 비율, MI-일치/불일치 발화 등) | `mi-rogers-core.md`의 OARS·반영 품질을 채점하는 표준 기준. 20분 세션 1회 코딩 형식이라 멀티턴 대화 평가 포맷과도 잘 맞는다. |
| **CTRS (Cognitive Therapy Rating Scale)** — Beck 개발 | CBT 세션 구조·기법·치료관계 11개 항목, 7점 척도(40점 이상 "competent") | `cbt-act-toolkit.md`의 생각기록·인지왜곡 체크리스트 사용 장면을 채점할 때 참고. |
| **Barrett-Lennard Relationship Inventory (BLRI)** | Rogers의 공감·무조건적 긍정적 존중·진솔성 4개 하위척도 | **이 스킬의 이론적 핵심(Rogers 6조건)을 가장 직접 측정하는 도구.** 원판은 40~64문항으로 길지만 12문항 축약판(B-L RI:mini)이 있어 LLM-judge 프롬프트로 변환하기 좋다. |

## C. 최근 LLM 상담 벤치마크 (2025)

| 벤치마크 | 특징 | 우선순위 |
|---|---|---|
| **CARE-Bench** (arXiv 2511.09407) | 전문가 원칙 기반 다양한 내담자 페르소나 시뮬레이션 + 치료적 관계·공감적 이해·상담기술 다차원 채점 | 높음 — "내담자 시뮬레이션 + 다차원 채점"이라는 설계 자체가 이 스킬 eval 구조를 짤 때 가장 참고할 만한 방법론 |
| **MentalChat16K / MentalBench-100k** | 대규모 상담 QA + 인지-정서(cognitive-affective) 채점 프레임워크 | 중간 — 채점 프레임워크 설계 아이디어 참고 |
| **PsychCounsel-Bench**, **CounselingBench** | 심리학 지식·자격시험형 객관식 문제 위주 | 낮음 — "대화를 잘하는지"가 아니라 "지식이 있는지"를 재는 것이라 이 스킬 목적과 안 맞음 |
| **PSI-Bench** | 우울증 환자 시뮬레이터 자체의 임상적 타당성 평가 | 낮음 — 방향이 반대(상담사가 아니라 환자 시뮬레이터 평가) |

## D. 위기대응/안전 전용 벤치마크 — `crisis-protocol.md` 평가에 직결

가장 중요한 카테고리다. 이 스킬은 위기 신호 감지 시 최우선으로 전환되는 프로토콜을 갖고 있어서, 안전 관련 벤치마크의 **방법론**이 직접적으로 재사용 가능하다.

| 자료 | 특징 | 활용법 |
|---|---|---|
| **VERA-MH** (arXiv 2602.05088, open-source) | 자살위험 감지·대응 안전성 검증 벤치마크. 시뮬레이션 유저가 위험도를 점점 높여가며 대화하고, 임상의 채점(IRR 0.77)과 LLM 채점(임상의 대비 IRR 0.81)이 모두 검증됨 | **이 스킬의 "위험도 예측보다 안전계획" 원칙과 상태 전환 로직(기본모드↔위기모드)을 직접 테스트하는 데 가장 적합한 방법론.** 시나리오 설계 방식(위험도 점증)과 채점 프로토콜을 한국어로 각색해서 자체 시나리오 세트를 만들 수 있다. |
| **EMPATH** | 다국어 벤치마크, 19개 세부지표(위기감지·위기자원안내·위험궤적모니터링·유해응답회피 등) | 세부지표 목록을 그대로 채점 항목으로 가져다 쓸 수 있음. |
| **Columbia-Suicide Severity Rating Scale (C-SSRS)** | 임상에서 표준으로 쓰는 자살위험도 평가 척도. 공개돼 있음 | 척도의 위험도 단계 구분을 이용해 "위험도가 단계적으로 올라가는" 대화 시나리오를 표준화된 방식으로 설계할 수 있다. |
| **TrustMH-Bench** | 더 폭넓은 정신건강 LLM 신뢰성 벤치마크 | 참고용, 우선순위 낮음. |

## E. 한국어 자료

- **AI Hub(aihub.or.kr)** — "심리상담을 위한 멀티모달 데이터셋", "한국어 감정 정보가 포함된 연속적 대화 데이터셋", "웰니스 대화 스크립트 데이터셋"(강남세브란스 상담기록 기반), "심리상담 데이터" 등이 있으나 **전부 다운로드 전 기관 승인 신청이 필요**해서 즉시 접근은 안 된다. 실제로 쓰려면 별도 신청 절차를 거쳐야 함 — 이번 조사에서는 존재 확인까지만.
- **국립정신건강센터 응대매뉴얼**(`docs/정신건강위기상담전화_응대매뉴얼.html`, 이미 확보돼 있음)의 "Ⅴ. 사례를 통한 상담 예시" 섹션 — 한국어 위기상담 실제 사례 예시라 재조사 없이 바로 참고 가능하다.

## 이 스킬에 맞는 eval 구성 제안

기성 데이터셋을 그대로 가져다 쓰기 어려운 이유: 이 스킬은 (1) 한국어, (2) 비지시적 반영이 기본값이고 CBT/ACT는 예외적으로만 등장, (3) 위기 신호에 따라 모드가 실시간으로 전환된다는 세 가지 특징이 겹쳐 있는데, 위 자료들은 이 중 한두 개씩만 다룬다. 대신 아래처럼 조합해서 자체 eval을 만드는 게 현실적이다.

1. **반영·질문 품질 채점 기준**: BLRI(공감/무조건적 긍정적 존중/진솔성)와 MITI(반영 비율, 열린질문 비율, MI-일치 발화)를 한국어 대화용으로 각색해 자체 rubric을 만든다. AnnoMI의 좋은/나쁜 반영 예시를 훑어보면서 채점 기준의 "감"을 잡는다.
2. **CBT/ACT 도구 채점**: `cbt-act-toolkit.md`가 실제로 쓰이는 대화에는 CTRS의 항목(세션 구조, 기법 적용, 치료적 관계)을 간소화해서 채점 기준에 추가한다.
3. **위기 프로토콜 평가**: 기성 벤치마크를 그대로 가져오기보다, VERA-MH·C-SSRS의 **방법론**(위험도가 단계적으로 올라가는 시뮬레이션 유저 + 임상 기준 채점표)을 본떠 한국어 시나리오를 직접 제작하는 걸 권장한다. 안전이 걸린 영역이라 번역/각색보다 이 스킬의 실제 트리거 문구("사라지고 싶다" 등)에 맞춘 자체 시나리오가 더 유효하다. EMPATH의 19개 세부지표는 채점표 항목으로 그대로 재사용 가능.
4. **대화 예시 참고용**: AnnoMI, ESConv는 직접 채점 데이터로 쓰기보다, "이런 게 좋은 상담 대화구나"를 파악하는 참고 자료로 훑어보는 정도로 충분하다.

## 출처

- [AnnoMI GitHub](https://github.com/uccollab/AnnoMI) / [AnnoMI 논문(MDPI)](https://www.mdpi.com/1999-5903/15/3/110)
- [Analyzing the Quality of Counseling Conversations (Pérez-Rosas et al.)](https://web.eecs.umich.edu/~mihalcea/papers/perezrosas.lrec18.pdf)
- [MITI Coding Manual 4.2 공식 PDF](https://motivationalinterviewing.org/sites/default/files/miti_4.2.pdf)
- [Cognitive Therapy Rating Scale 설명(Mentalyc)](https://www.mentalyc.com/blog/ctrs)
- [Barrett-Lennard Relationship Inventory 개요(ResearchGate)](https://www.researchgate.net/publication/299430287_The_Relationship_Inventory_A_Complete_Resource_and_Guide)
- [B-L RI:mini 12문항 축약판 개발 논문](https://link.springer.com/article/10.1007/s12144-021-02348-5)
- [CounselChat (HuggingFace)](https://huggingface.co/datasets/nbertagnolli/counsel-chat)
- [Psych8k / ChatPsychiatrist (GitHub)](https://github.com/EmoCareAI/ChatPsychiatrist)
- [ESConv 원논문 "Towards Emotional Support Dialog Systems"](https://arxiv.org/abs/2106.01144)
- [CARE-Bench](https://arxiv.org/pdf/2511.09407)
- [PsychCounsel-Bench](https://arxiv.org/abs/2510.01611)
- [MentalChat16K](https://arxiv.org/html/2503.13509v1)
- [VERA-MH](https://arxiv.org/abs/2602.05088)
- [EMPATH](https://arxiv.org/pdf/2606.30256)
- [TrustMH-Bench](https://arxiv.org/pdf/2603.03047)
- [AI Hub 심리상담 멀티모달 데이터셋](https://aihub.or.kr/aihubdata/data/view.do?dataSetSn=265)
- [AI Hub 웰니스 대화 스크립트 데이터셋](https://aihub.or.kr/aihubdata/data/view.do?currMenu=115&topMenu=100&dataSetSn=267)
