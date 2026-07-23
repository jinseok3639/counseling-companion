# 스킬 참고문헌 정리 — 원문 확보 체크리스트

`counseling-companion` 스킬(`SKILL.md`, `references/*.md`)이 인용하는 자료들을 정리한 목록이다.
스킬 파일들의 "참고 문헌" 섹션과 커밋 로그(v1~v4)는 이 자료들 대부분을 "원문 fetch로 검증했다"고 기록하고 있지만,
브라우저 환경 Claude가 실제로 원문을 온전히 읽었는지는 별도로 확신할 수 없다. 아래 표는 그 검증 신뢰도를 사용자가
직접 판단할 수 있도록, 스킬이 인용한 자료 중 `docs/`에 실물이 없는 것들을 정리한 것이다. 원문을 구해 `docs/`에
추가하면(기존 `정신건강위기상담전화_응대매뉴얼.html`처럼), 스킬 내용을 원문과 대조해 재검증할 수 있다.

## 이미 docs/에 있음

| 자료 | 파일 | 인용하는 스킬 파일 |
|---|---|---|
| 국립정신건강센터, 《정신건강위기상담전화(1577-0199) 응대매뉴얼》(2023) | `docs/정신건강위기상담전화_응대매뉴얼.html` | `references/mi-rogers-core.md`, `references/cbt-act-toolkit.md`, `references/crisis-protocol.md` |
| Beck, J. S., *Cognitive Behavior Therapy: Basics and Beyond* | `docs/beck-cbt-basics-and-beyond.md` (PDF→md 변환, 원본 PDF는 삭제) | `references/cbt-act-toolkit.md` |
| SAMHSA TIP 35, *Enhancing Motivation for Change in Substance Use Disorder Treatment* (2019) | `docs/samhsa-tip35-enhancing-motivation.md` (PDF→md 변환, 원본 PDF는 삭제) | `references/mi-rogers-core.md` |
| WHO, *Doing What Matters in Times of Stress: An Illustrated Guide* (2020) | `docs/who-doing-what-matters-in-times-of-stress.md` (PDF→md 변환, 원본 PDF는 삭제) | `references/cbt-act-toolkit.md`, `references/crisis-protocol.md` |
| NHS Talking Therapies for Anxiety and Depression Manual (v7.1) | `docs/nhs-talking-therapies-manual-v7.1.md` (PDF→md 변환, 원본 PDF는 삭제) | `references/crisis-protocol.md` |

위 5개 md 파일(원래 6개였으나 Rogers/Gillon 제거 — 아래 참고)은 PDF 텍스트 레이어를 PyMuPDF로 추출한 뒤, 영어 사전 대조 기반 스크립트로 리가처(fi/fl 합자) 인코딩 결함·줄바꿈 하이픈 결함을 자동 교정하고 사람이 최종 검수했다 (아래 "변환 이력" 참고). 각 md 파일 상단에 원문 URL과 변환 방식이 적혀 있다.

## 제거된 자료 (v6, 근거 신뢰도 재검토 후 스킬에서 제외)

- **Rogers, C. R. (1957), 원논문 / Gillon, E. 교재** — 검증 파이프라인 기준으로 재평가한 결과, RCT/메타분석/공공기관 매뉴얼 채택 단계에 도달한 자료가 아니라 "창시자 이론 제안"·"대학원 훈련교재" 수준이라고 판단해 스킬 본문(`references/mi-rogers-core.md`의 "Rogers 6가지 조건" 섹션)에서 제거했다. 로컬 md 파일도 삭제. 자세한 배경은 `CHANGELOG.md` v6 참고.
- **IS PATH WARM (미국자살예방협회, 2007)** — 자체 근거로 쓰지 않고, 국립정신건강센터 응대매뉴얼이 참고자료로 싣고 있는 수준(얕은 언급)으로만 남겼다. 별도 원문 확보는 불필요하다고 판단.

## docs/에 없음 — 원문 확보 필요

| # | 자료 | URL | 인용 위치 | 스킬 내 검증 상태 표기 | 비고 |
|---|---|---|---|---|---|
| 1 | 국가트라우마센터, 안정화 기법 자료 (호흡법·복식호흡·착지법·나비포옹법) | https://nct.go.kr/distMental/crisis/crisis01_4_1.do | `references/crisis-protocol.md` | "실제로 fetch해서 확인" (v3) | **사용자 확인: 웹페이지에 간결한 설명만 있어 별도 문서로 가져오지 않기로 함.** 나비포옹법 하위 출처는 "재난 정신건강지원 정보콘텐츠 및 플랫폼 개발 연구"(보건복지부 정신건강기술개발사업) |
| 2 | Association for Contextual Behavioral Science (ACBS) | contextualscience.org (특정 문서 URL 없음) | `references/cbt-act-toolkit.md` | 검증 표기 없음 | **사용자 확인: 특정 문서가 아닌 학회 소개 페이지라 가져오지 않기로 함.** |

## 변환 이력 — PDF → Markdown

6개 PDF(위 표)를 md로 변환하는 과정에서 두 종류의 실제 텍스트 손상을 발견하고 고쳤다:

1. **폰트 인코딩 결함으로 글자 자체가 깨짐** (유니코드 대체문자 `�`, 총 1809건, 6개 파일 전부에서 발견) — 대부분 불릿(•)·en-dash(–)·© 기호가 깨진 것으로 의미 손상은 없었지만, Gillon 파일의 "façade"처럼 단어 자체가 깨진 사례도 2건 있었다. `pdftotext` 대신 PyMuPDF로 재추출해 전량 해소(0건).
2. **"fi/fl" 리가처(합자) 결함으로 글자가 누락되거나 단어가 둘로 쪼개짐** (예: "confdential"→와 같이 되어야 할 "confidential"에서 i가 통째로 빠짐, "confi rm"처럼 "confirm"이 공백으로 두 조각남) — SAMHSA 파일에서 특히 심해 1,100건 이상 발견됐다. 원본 PDF 자체의 인코딩 결함이라 재추출로는 못 고치고, 영어 사전과 대조해 후보 단어를 찾아 자동 교정했다. 이 과정에서 실제 인명(Raffa, Fouts, Fung 등 논문 저자 성)이 사전 단어로 오교정될 뻔한 사례를 원문 PDF 페이지 이미지로 직접 대조해 제외 처리했다.

원본 PDF 6개는 변환 검증 후 삭제했다 — 필요하면 각 md 파일 상단의 원문 URL에서 재다운로드할 수 있다.

## 직접 자료 수집 대상 아님 — 스킬 내 2차 인용

이미 `docs/`의 응대매뉴얼 HTML 각주에 포함되어 있거나, 그 매뉴얼 안에서 재인용된 출처라 별도 확보가 필요하지 않음.

- **Ewing JA (1984), "Detecting alcoholism: The CAGE questionnaire," JAMA 252:1905-1907** — CAGE 설문 원출처. `docs/정신건강위기상담전화_응대매뉴얼.html` 각주에 이미 존재.
- **Cox (1981), Hopkinson (1981)** — 사실/감정을 이끌어내는 질문 기법의 출처로 `references/mi-rogers-core.md`에 언급되나, 국립정신건강센터 매뉴얼 안에 인용된 2차 출처일 뿐 별도 원문 링크 없음.

## 우선순위 제안 (v6 기준 갱신)

Beck, NHS, SAMHSA, WHO, Rogers/Gillon 원문 확보와 대조 검증은 v5~v6에서 완료됐다(Rogers/Gillon은 검증 결과 근거 등급이 낮아 스킬에서 제외). 남은 건:

1. **국가트라우마센터 안정화 기법**, **ACBS** — 우선순위 낮음(정부 페이지·학회 소개 성격, 이미 확보하지 않기로 결정).
2. **1티어(공공기관 매뉴얼·RCT로 검증된 자료) 신규 조사** — SAMHSA/NHS/WHO급 신뢰도를 가진 자료를 더 찾아 스킬을 보강하는 것이 다음 단계. `CHANGELOG.md`의 "다음에 할 만한 것" 참고.
