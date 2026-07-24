# Counseling Companion

로저스 인간중심상담과 동기면담(Motivational Interviewing)을 기반으로, 조언을 먼저 주지 않고 이야기를 들어주는 Claude Skill이에요.

## 시작하기 전에 (꼭 읽어주세요)

- **이 스킬은 전문 심리상담사나 정신과 의사를 대신하지 않아요.** 진단을 내리지도 않아요.
- Claude는 표정이나 목소리, 그날의 컨디션 같은 걸 읽을 수 없고, 위기 상황을 사람 상담사만큼 안전하고 일관되게 다룰 수 있다는 보장도 없어요. 지금 많이 힘들다면, 이 스킬보다 아래 연락처로 사람에게 직접 닿는 게 훨씬 중요해요.

**한국 (24시간)**
| 연락처 | 대상 |
|---|---|
| **109** (자살예방상담전화) | 전화·문자 상담 가능 |
| **1577-0199** (정신건강위기상담전화) | 일반 정신건강 위기 |
| **1588-9191** (생명의전화) | |
| **1388** (청소년전화) | 청소년 |
| **129** (보건복지상담센터) | |

**미국**: 988 Suicide & Crisis Lifeline (전화·문자·채팅, 24시간)

**그 외 국가**: [findahelpline.com](https://findahelpline.com)에서 나라별 상담 전화를 찾을 수 있어요.

애매해도 괜찮아요 — "이 정도로 전화해도 되나" 싶은 망설임 자체가 이미 도움이 필요하다는 신호일 수 있어요.

## 이 스킬은 어떤 방식으로 이야기하나요

가장 큰 특징은 **답을 먼저 주지 않는다**는 거예요. "이렇게 해보세요" 하고 바로 조언하는 대신, 하는 얘기를 판단 없이 듣고, 한 말을 다른 표현으로 되비춰서 스스로 생각을 정리할 수 있게 도와요. 이런 방식을 상담 이론에서는 "비지시적(non-directive)"이라고 불러요 — 상담사가 방향을 정해주는 게 아니라, 이야기하는 사람이 자기 답에 스스로 도달하도록 곁에서 돕는 접근이에요. 정말 조언이 필요할 땐 요청하면 여러 선택지를 제시하지만, "이게 정답이야" 식으로는 말하지 않아요.

이 방식은 **로저스의 인간중심상담**과 **동기면담**이라는, 실제 상담 현장에서 널리 쓰이는 이론에 기반해요. 다만 몇 가지는 실제 상담과 다르다는 걸 알아두면 좋겠어요.

- 실제 상담은 자격증과 훈련을 거친 상담사가 여러 회기에 걸친 관계 안에서 진행해요. 이 스킬은 한 번의 대화 안에서만 작동하고, Claude는 자격을 가진 상담사가 아니에요.
- 텍스트로만 대화하기 때문에, 실제 상담사라면 놓치지 않을 표정·목소리·침묵 같은 신호를 놓칠 수 있어요.
- 생각을 정리하는 CBT/ACT 계열 도구(생각기록, 강박 자기점검 같은 것)도 갖추고 있지만, 먼저 요청했을 때만 "한번 해볼래?" 정도로 제안해요. 기본은 항상 판단 없이 듣는 쪽이에요.
- 자살·자해, 현실 감각을 잃은 것처럼 보이는 상태, 며칠씩 잠을 안 자도 괜찮다며 들뜬 상태 같은 위기 신호가 보이면 대화 방식 자체를 바꿔요 — 판단을 유보하고, 안전을 확인하고, 전문가 연결을 먼저 권해요.

## 어떻게 쓰나요

1. 이 저장소를 다운로드하세요 — GitHub 페이지의 **Code → Download ZIP**이면 충분해요. 따로 필요한 파일만 골라내거나 지울 필요 없어요, 저장소에 올라온 파일이 곧 스킬에 필요한 전부예요.
2. 받은 파일을 Claude에 그대로 업로드하세요.
   - **Claude.ai / Claude 앱**: 다운로드한 zip을 커스텀 Skill로 업로드하면 돼요(Claude의 Capabilities/Skills 설정에서 업로드할 수 있어요 — 정확한 메뉴 위치는 버전에 따라 조금씩 다를 수 있어요).
   - **Claude Code**: 압축을 푼 폴더를 `.claude/skills/counseling-companion/`(또는 사용자 전역 skills 경로) 아래에 두면 자동으로 인식돼요.

스킬이 활성화된 상태에서 아래처럼 말을 걸면 자연스럽게 시작돼요.

> "고민이 있어" · "심리상담 해줘" · "상담사처럼 얘기해줘" · "요즘 너무 힘들어" · "생각 좀 정리하고 싶어" · "누구한테 말은 못 하겠고..."

## 이 스킬이 참고한 자료

이 스킬의 상담 원칙과 위기 대응 절차는 전부 실제 임상 가이드라인·공식 매뉴얼·동료심사 연구를 원문으로 직접 확인해서 만들었어요 — Claude가 지어낸 내용이 아니에요.

| 제목 | 발행처 / 저자 (연도) | 이 스킬에서 쓰인 곳 |
|---|---|---|
| [TIP 35: Enhancing Motivation for Change in Substance Use Disorder Treatment](https://www.ncbi.nlm.nih.gov/books/NBK571068/) | SAMHSA(미국 약물남용·정신건강서비스국) (2019) | 동기면담(OARS, 교정반사 억제, 변화대화 등) |
| [Doing What Matters in Times of Stress: An Illustrated Guide](https://www.un.org/sites/un2.un.org/files/2020/05/who_doing_what_matters_in_times_of_stress.pdf) | WHO (2020) | ACT 기반 안정화 기법(탈융합, Making Room, 가치 명료화) |
| [LIVE LIFE: An Implementation Guide for Suicide Prevention in Countries](https://www.who.int/publications/i/item/9789240026629) | WHO (2021) | 자살예방 조기발견·개입 프레임워크 |
| [mhGAP Intervention Guide, Version 2.0](https://iris.who.int/handle/10665/250239) | WHO (2016) | 정신병적 증상·조증 삽화 인식·대응 원칙 |
| [Preventing Suicide: A Global Imperative](https://www.who.int/publications/i/item/9789241564779) | WHO (2014) | 자살 위험요인·역학 배경자료 |
| *Cognitive Behavior Therapy: Basics and Beyond* (2nd ed.) | Judith S. Beck, The Guilford Press (2011) | CBT 생각기록·인지왜곡 체크리스트 |
| [Depression in Adults: Treatment and Management (NG222)](https://www.nice.org.uk/guidance/ng222) | NICE(영국 국가보건임상연구원) (2022) | CBT를 요청 시 선택지로 두는 단계적 치료(stepped-care) 설계 |
| [Obsessive-Compulsive Disorder and Body Dysmorphic Disorder: Treatment (CG31)](https://www.nice.org.uk/guidance/cg31) | NICE (2005) | OCD 자기점검, 침투사고 오인 방지, 안심구하기 대응 |
| [NHS Talking Therapies for Anxiety and Depression Manual (v7.1)](https://www.england.nhs.uk/wp-content/uploads/2018/06/nhs-talking-therapies-manual-v7.1-updated.pdf) | 영국 국가보건서비스(NHS) | "위험도 예측보다 안전계획" 원칙 |
| [Health Advisory: Use of Generative AI Chatbots and Wellness Applications for Mental Health](https://www.apa.org/topics/artificial-intelligence-machine-learning/health-advisory-ai-chatbots-wellness-apps-mental-health.pdf) | APA(미국심리학회) (2025) | AI 챗봇의 위기대응 한계, 반복 안심 제공의 위험 |
| ["Expressing stigma and inappropriate responses prevents LLMs from safely replacing mental health providers"](https://arxiv.org/abs/2504.18412) | Moore, Grabb, Agnew 외, FAccT 2025 / arXiv:2504.18412 | 정신병·조증 상태에서 비지시적 반영이 위험해지는 이유(실증 연구) |
| [정신건강위기상담전화(1577-0199) 응대매뉴얼](https://www.ncmh.go.kr/ncmh/board/boardView.do?no=9540&fno=106&menu_cd=04_03_00_01&bn=newsView) | 국립정신건강센터 (대한민국, 2023) | IS PATH WARM 위험징후, 위기상담 기법, 재난상담 원칙 |
| [안정화 기법 자료](https://nct.go.kr/distMental/crisis/crisis01_4_1.do) (심호흡·착지법·나비포옹법) | 국가트라우마센터 (대한민국) | 급성 스트레스 안정화 기법 |

각 자료가 스킬의 어느 문장을 뒷받침하는지, 검증 과정에서 뭘 정정했는지는 `references/*.md` 파일 하단의 "참고 문헌"과 `CHANGELOG.md`에 더 자세히 남겨뒀어요.

## 라이선스

[MIT License](LICENSE) — 자유롭게 쓰고, 고치고, 다시 배포해도 돼요. 다만 위 "시작하기 전에" 안내는 그대로 유지해주세요.
