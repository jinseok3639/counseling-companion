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

## 다음에 할 만한 것 (아직 안 한 것)

- CBT 생각기록/인지왜곡 체크리스트 원문 검증 (Beck Institute 또는 동등한 1차 자료)
- 위기 감지 정밀도 테스트(true positive/false positive 시나리오 세트) — 논의는 했지만 아직 실행 안 함
- 멀티턴 eval set 구성 + noise 측정 (idea-triage-skill에서 쓴 방법론 재사용)
- 실제 상담 경험자(친구) 테스트 — 계획만 세워둔 상태
