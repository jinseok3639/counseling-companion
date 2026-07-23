# Changelog — counseling-companion

이 프로젝트는 claude.ai 대화 중 4번의 개정을 거쳤다. git 커밋/태그(`v1`~`v4`)로 그 과정을 그대로 복원해뒀다. `git log -p`, `git diff v1 v4` 등으로 실제 변경 내용을 볼 수 있다.

## v1 — 최초 생성
**커밋**: `33e8c8f`

- SKILL.md + references/{mi-rogers-core, cbt-act-toolkit, crisis-protocol}.md 생성
- 설계: Rogers 인간중심상담 + MI 비지시적 반영을 기본 모드로, CBT/ACT는 사용자가 요청할 때만 옵션으로 제공
- 위기 프로토콜: 한국 자원(109, 1577-0199, 1588-9191, 1388, 129) + 미국(988) + findahelpline.com
- **한계**: 이 시점 이론 내용(OARS, 척도질문, 의사결정저울, 생각기록, 탈융합 등)은 전부 Claude의 사전 학습 지식으로 작성됐고, 어떤 원문도 검증하지 않았다.

## v2 — 해외 1차 자료 링크 추가
**커밋**: `776efc1`

- mi-rogers-core.md, cbt-act-toolkit.md에 "참고 문헌(실무자용 1차 자료)" 섹션 신설
- SAMHSA TIP 35, NHS Talking Therapies Manual, Rogers 훈련자료(firstpsychology.co.uk), WHO ACT 가이드, ACBS 링크 추가
- SKILL.md에 "이 스킬의 근거는 실제 상담사가 훈련받는 1차 문서다" 문장 추가
- **한계**: 이 시점 검증은 web_search 스니펫으로 문서 존재만 확인한 것이었다. 실제 원문(PDF)은 하나도 열어보지 않은 채 인용부터 달았다 — v4에서 이 문제가 드러남.

## v3 — 한국 정부기관 실무자료 반영
**커밋**: `342c2f0`

- crisis-protocol.md에 "안정화 기법" 섹션 추가(호흡법·착지법·나비포옹법) — 국가트라우마센터 자료 실제로 fetch해서 확인
- "참고 문헌(한국 실무 자료)" 섹션 추가 — 국립정신건강센터 응대매뉴얼, 국가트라우마센터 자료
- **한계**: 국립정신건강센터의 《정신건강위기상담전화 응대매뉴�일》은 다운로드 버튼이 JS로 가려져 있어 이 시점엔 존재만 확인했고 원문은 못 읽음. 사용자가 PDF를 HTML로 변환해서 업로드한 뒤에야(v4 직전) 실제로 읽을 수 있었음.

## v4 — 전면 개정 (원문 검증 + 위험군 전환 로직)
**커밋**: `513841c`

### 배경
- 사용자가 업로드한 위기상담전화 응대매뉴얼 실제로 읽음
- SAMHSA TIP 35, NHS Manual, Rogers 훈련자료, WHO ACT 가이드 — v2에서 링크만 걸어놓고 안 읽었던 4개 문서를 전부 실제 fetch해서 검증
- "위기상담전화는 전화를 걸었다는 행위 자체가 위험군을 선별한다"는 통찰 → 이 스킬은 그런 사전 선별이 없으므로, 별도 스킬로 쪼개지 않고 단일 스킬 + 신호 기반 모드 전환 구조로 간다는 아키텍처 결정

### 정정된 것 (v1~v3의 오류)
- mi-rogers-core.md: "의사결정저울(decisional balance)"을 SAMHSA TIP 35 출처로 인용했으나 원문에 그 용어가 없음 → "가치관과 행동의 불일치 탐색"으로 교체
- mi-rogers-core.md: Rogers "3요소"로 축약했으나 원문은 6가지 조건 → 정정, 고전적/경험적 접근 구분 추가
- cbt-act-toolkit.md: NHS Manual을 CBT 생각기록 근거로 인용했으나, 실제로는 서비스 운영 매뉴얼이라 기법 내용이 없음 → 인용 삭제

### 새로 추가된 것 (검증 과정에서 발견)
- mi-rogers-core.md: EPE(Elicit-Provide-Elicit), 5대 함정, 콜롬보 접근, DARN-CAT, 재진술·직면·해석, 질문유형 4가지, Cox/Hopkinson 기법, 상황별 반영 예시
- cbt-act-toolkit.md: 탈융합을 NOTICE-NAME-REFOCUS 3단계로 구체화, Making Room(하늘-날씨 비유) 기법, CAGE 알코올 선별 질문
- crisis-protocol.md: IS PATH WARM 위험징후 체크리스트, "위험도 예측보다 안전계획" 원칙(NHS 근거), 재난·트라우마 생존자 재외상화 방지 원칙, 상태 전환 로직 섹션 신설
- SKILL.md: 세션 구조를 관계형성→문제파악→탐색심화→정리→마무리 5단계로 세분화

### 여전히 미검증인 것
- cbt-act-toolkit.md의 CBT 생각기록·인지왜곡 체크리스트(Beck 계열) — 원문을 직접 열어본 적 없음. 파일 안에 `[원문 미검증, 표준 교재 지식]`으로 명시돼 있음.

## v5 — 원문 6종 실제 확보·대조 검증 (Claude Code CLI, 로컬)

### 배경
- v2~v4에서 "원문 확인 완료"로 표시했던 자료들이 실제로는 브라우저 환경 Claude의 web fetch에 의존하고 있어, 제대로 읽었는지 확신할 수 없다는 문제 제기
- SAMHSA TIP 35, NHS Manual, Rogers(1957) 원논문, Gillon 교재, WHO ACT 가이드, Beck의 CBT 교재 6개 PDF를 직접 구해 `docs/`에 반영(용량 문제로 PDF는 md로 변환 후 삭제 — `.gitignore`로 저장소에는 올리지 않음)
- PDF→md 변환 과정에서 유니코드 인코딩 결함(치환문자 1809건)과 "fi/fl" 리가처 폰트 결함(SAMHSA 파일에서 1100건 이상 — `confdential`처럼 글자 누락)을 발견해 사전 대조 기반으로 자동교정. 교정 중 실제 인명(Raffa, Fouts, Fung)이 잘못 고쳐질 뻔한 걸 원문 PDF 페이지 이미지로 직접 대조해 방지
- 확보한 원문 6종과 스킬의 인용 내용을 항목별로 전부 대조 검증

### 정정된 것
- `references/cbt-act-toolkit.md`: 인지왜곡 체크리스트가 Beck 원문(Figure 11.2, 12개 항목) 대비 8개뿐이었음 → 누락 5개(긍정 축소·극대화/극소화·정신적 여과·과잉일반화·터널시야) 추가, "파국화"와 "예언자적 사고"를 별개 항목으로 잘못 나눴던 것 정정(원문은 하나)
- `references/cbt-act-toolkit.md`: 생각기록(Thought Record)이 Beck 원문(Figure 12.1, 6칸) 대비 재평가 단계 일부 누락 → 원래 사고에 대한 재평가·행동계획 항목 보강
- `references/mi-rogers-core.md`: "Rogers 6조건 중 3개는 핵심조건, 3개는 전제조건"이라는 구분을 Rogers 본인 주장처럼 서술했으나, 원논문엔 그런 구분이 없음(조건 1에 대해서만 "전제조건이라 불러도 될 만큼 단순하다"고 언급) → Gillon 등 후대 해설자의 (심지어 Tudor 2000이 비판하는) 해석임을 명시
- `references/mi-rogers-core.md`: OARS의 "왜(why) 질문은 방어를 부른다" 문장이 SAMHSA TIP 35 Chapter 3에서 확인된 것처럼 돼 있었으나, 실제로 이 문서엔 그런 진술이 없음 → 출처 불명 표시
- `references/crisis-protocol.md`: NHS 인용 "위험 예측에서 벗어나"가 "위험평가 자체를 하지 말라"로 오독될 소지 → "표준화된 질문 단독·등급화만 지양"이라는 원문 취지로 정밀화

### 새로 추가된 것 (원문에 있었는데 스킬에 없던 디테일)
- `references/mi-rogers-core.md`: 콜롬보 접근에 SAMHSA 원문의 경고("상담사가 대신 해결하려 들면 잘못 해석·성급한 결론·수동적 참여자화의 위험") 추가, EPE의 우선순위 파악·반영적 경청 후속 단계 보강, DARN-CAT의 Reason/Need 번역 구분 명확화
- `references/cbt-act-toolkit.md`: Making Room에 WHO 원문의 사물화 이미지·호흡 기법 추가, 가치명료화에 3갈래 의사결정 프레임(떠나기/바꾸기+수용/포기) 추가, 탈융합 NAME 단계에 "I notice" 강화 표현 추가
- `references/crisis-protocol.md`: 착지법(grounding)에 WHO 원문 기준 신체접촉 단계("발을 바닥에 눌러보기" 등) 추가

### 검증 완료, 정정 불필요
SAMHSA TIP 35의 OARS·교정반사·5대 함정·DARN-CAT·EPE, Gillon의 고전적/경험적 접근 구분, NHS의 "5명 중 4명" 통계, WHO ACT 가이드의 탈융합·Making Room·가치명료화·그라운딩 — 전부 원문과 정확히 일치.

## 다음에 할 만한 것 (아직 안 한 것)

- IS PATH WARM(미국자살예방협회 2007) 원출처 확인 — 정확한 발행 단체명·문서명이 아직 불명확함(`docs/REFERENCES_TODO.md` 참고)
- 위기 감지 정밀도 테스트(true positive/false positive 시나리오 세트) — 논의는 했지만 아직 실행 안 함
- 멀티턴 eval set 구성 + noise 측정 (idea-triage-skill에서 쓴 방법론 재사용)
- 실제 상담 경험자(친구) 테스트 — 계획만 세워둔 상태
