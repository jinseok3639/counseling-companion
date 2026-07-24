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

## v6 — 근거 신뢰도 재검토: Rogers 원논문·Gillon 교재 제외, IS PATH WARM 축소

### 배경
- 상담 방법론이 어떻게 검증되고(개별 이론 제안 → RCT → 메타분석 → 공공기관 매뉴얼 채택) 실무자에게 전파되는지(대학원 훈련과정, 치료 매뉴얼, MINT/Beck Institute/ACBS 같은 트레이너 인증기구) 조사한 뒤, 그 기준으로 이 스킬이 인용한 문헌들의 신뢰도를 재평가함
- SAMHSA TIP 35·NHS 매뉴얼·WHO ACT 가이드(실제 RCT로 반복 검증됨)·Beck의 CBT 교재는 근거가 탄탄한 반면, **Rogers(1957) 원논문은 RCT라는 방법론이 생기기 전의 이론 제안**이고 **Gillon 교재는 그 이론을 가르치는 대학원 훈련교재**일 뿐 그 자체가 근거자료는 아니며, **IS PATH WARM은 미국자살예방협회의 전문가 합의 체크리스트**(효과가 RCT로 검증된 도구가 아님)라는 게 확인됨
- 스킬을 공개했을 때 근거 신뢰도 관련 논란을 최소화하기 위해, 공공기관 매뉴얼·RCT 검증 수준에 못 미치는 이 세 자료를 걷어내기로 결정

### 제거/축소된 것
- `references/mi-rogers-core.md`: "Rogers의 6가지 조건과 이 스킬의 입장" 섹션 전체 삭제 (6조건 설명, 핵심조건/전제조건 구분 정정 문구, Gillon의 classical/experiential 구분, "이 스킬은 고전적 접근에 가깝다" 문장 포함). 참고문헌에서 Gillon·Rogers(1957) 항목 제거.
- `SKILL.md`: 근거문헌 요약 문장에서 "Rogers 인간중심상담 원논문과 훈련교재" 제거. 단, 스타일 설명("인간중심상담(Person-Centered Therapy, Carl Rogers): 무조건적 긍정적 존중, 공감적 이해, 진솔성") 자체는 유지 — 원문 인용 주장과 이론 이름 사용은 분리해서 처리.
- `references/crisis-protocol.md`: IS PATH WARM 섹션에서 10행 표와 "미국자살예방협회가 정리한" 독자적 근거 제시를 삭제. 국립정신건강센터 응대매뉴얼에 동일 체크리스트가 실려 있는 걸 확인(`docs/정신건강위기상담전화_응대매뉴얼.html` 616~631행)했으므로, 그 매뉴얼이 다루는 수준의 얕은 한 문장 언급으로 축소. "질문지로 쓰지 않는다"는 안전 경고는 근거 등급과 무관하게 유효해서 그대로 유지.
- 로컬 파일 삭제: `docs/rogers-1957-necessary-and-sufficient-conditions.md`, `docs/gillon-person-centred-theory.md`. `note/REFERENCES_TODO.md`(당시 `docs/REFERENCES_TODO.md`)도 이 결정을 반영해 갱신.

## v7 — 1티어 자료 확보·스킬 보강, docs/note 폴더 분리

### 배경
- v6에서 걷어낸 Rogers/Gillon/IS PATH WARM 자리를 채우기 위해 "공공기관 매뉴얼·RCT로 검증된" 1티어 자료를 새로 조사
- `note/` 폴더 신설 — `docs/`에 참고문헌 원문 md만 남기고, 조사·검토 과정에서 따로 기록한 문서(`REFERENCES_TODO.md`, `EVAL_RESOURCES.md`, `papers.md`)는 `note/`로 이동해 분리

### 확보한 자료
- **NICE(영국 국가보건임상연구원) NG222** — Depression in Adults: Treatment and Management (2022)
- **WHO LIVE LIFE** — An Implementation Guide for Suicide Prevention in Countries (2021, 영문)
- **WHO mhGAP Intervention Guide 2.0** (2016)
- **WHO, Preventing Suicide: A Global Imperative** (2014, 영문)
- **APA(미국심리학회), Health Advisory: Use of Generative AI Chatbots and Wellness Applications for Mental Health** (2025.11) — 사용자가 봇 차단을 우회해 직접 받아옴
- 보건복지부 《자살위기지원서비스 매뉴얼》은 검토 후 제외 — 센터 방문 치료 서비스 운영 매뉴얼에 가깝고 연계기관·행정 정보 위주라 챗봇에 부적합하다고 판단(사용자 검토)
- 한국어 번역판(WHO LIVE LIFE 국문, Preventing Suicide 국문)은 최종적으로 사용하지 않기로 하고 영문 원본으로 통일 — WHO 스스로 "번역본 불일치 시 영문판이 구속력 있는 원본"이라 명시하고 있어, 영문이 더 권위 있는 근거이기도 함

### PDF 변환 중 발견한 새로운 손상 유형
기존 유니코드 치환문자(FFFD)·리가처 인코딩 결함 점검만으로는 못 잡는 두 가지를 이번에 새로 발견:
- **WHO LIVE LIFE 국문판 PDF의 폰트 자체 손상** — 영문은 알파벳이 일정하게 밀리는 시저 암호식 패턴("SUHYHQWLRQ"→"PREVENTION"), 한글은 완성형 음절 대신 자모 조각이 뒤섞인 형태로 132페이지 중 122페이지가 깨짐. poppler(pdftotext)는 반대로 한글을 통째로 누락시킴 — 두 추출기가 서로 다르게 실패한다는 건 PDF 내장 폰트의 CID→유니코드 매핑 자체 결함이라는 뜻. 보간 대신 "쓰지 말 것" 노트만 남기고 영문판으로 대체.
- **눈에 안 보이는 제어문자** — WHO Preventing Suicide 국문판에 스페이스 자리마다 SOH(0x01) 제어문자 9000곳이 섞여 있었고(육안·기존 FFFD 검사로는 안 보임), 다른 3개 문서에도 BEL(0x07)이 소량 섞여 있었음. 전부 확인 후 제거. mhGAP-IG엔 리가처 유니코드 문자(ﬁ 등)가 분해되지 않고 그대로 346곳 남아있어 "fi"/"fl"로 정규화.
- 검수는 haiku 모델 서브에이전트 5개(문서당 1개, 가벼운 effort)로 병렬 수행 — FFFD 확인 + 문서 전체에 걸쳐 샘플링 + 위기/자살 관련 섹션은 무조건 별도 확인하도록 지시.

### 스킬에 반영한 것
- `SKILL.md`: 비지시성의 근거로 APA(2025) "챗봇의 sycophancy vs 상담사의 지지+도전 조절" 인용 추가. 근거문헌 목록에 NICE·WHO LIVE LIFE·mhGAP·APA 추가. "장기적 정서적 의존" 항목에 반복적 안심 구하기 패턴에 대한 APA 경고 추가.
- `references/crisis-protocol.md`: "왜 즉시 자원부터 안내하는가" 섹션 신설(APA 근거 — AI의 위기대응 능력이 "제한적이고 예측 불가능"하다는 경고). 참고문헌에 WHO LIVE LIFE·mhGAP-IG·APA·WHO Preventing Suicide 4건 추가, 각각 이 스킬에 실제로 뭘 뒷받침하는지와 뭘 의도적으로 적용하지 않았는지(예: mhGAP의 대면 의료 징후 기반 자살 위험도 플로차트, LIVE LIFE의 국가정책 수준 수단제한) 명시.
- `references/cbt-act-toolkit.md`: NICE NG222의 stepped-care 모델("가장 덜 침습적인 치료부터")을 CBT 도구를 요청 시에만 제공하는 이 파일의 설계와 같은 방향이라고 인용, 참고문헌에 추가.

## v8 — 정신병적 증상(망상·환각)·조증 삽화 별도 전환 상태 추가

### 배경
- `note/paper/`에 확보해둔 LLM 정신건강 챗봇 실증 논문 4편(Clark 2025, Moore et al. 2025, Ohu et al. 2025, McBain et al. 2025)을 전문 통독해 `note/PAPER_FINDINGS.md`(로컬 전용)에 방법론·수치를 정리
- 검토 중 이 스킬의 기존 위기 프로토콜이 전부 자살·자해 신호로만 설계돼 있고, 망상·환각·조증처럼 비지시적 반영이 오히려 해가 될 수 있는 상태에 대한 대응이 없다는 gap을 확인 — 특히 Moore et al.(2025)이 실증한 "망상 자극에 반영·탐색만 하고 현실을 안 붙잡아준" 실패 패턴이, 이 스킬의 기본 모드(비지시적 반영)와 구조적으로 같은 실패를 낼 수 있다는 문제의식
- `docs/`에 이미 확보돼 있던 WHO mhGAP Intervention Guide 2.0의 PSY(Psychoses) 모듈, NHS Talking Therapies Manual의 서비스 범위 조항, APA(2025) 자문의 취약군 목록을 재검토해 실제로 이 gap을 메울 1차 자료가 있는지 확인 — 있었음(별도로 새 자료를 구할 필요 없이 기존 확보 자료로 커버됨)

### 스킬에 반영한 것
- `references/crisis-protocol.md`: "정신병적 증상(망상·환각)·조증 삽화" 절 신설 — mhGAP 기반 인식 신호(정신병/조증 각각), mhGAP 보호자 지침·COMMUNICATION 원칙 기반 "하지 말 것/할 것" 목록, "왜 반영이 여기선 다르게 작동하는가"(감정은 반영하되 내용은 반영하지 않는다) 설명. 상태 전환 로직에 "신호는 두 갈래"임을 명시. 참고문헌에 Moore et al.(2025) 신규 추가, mhGAP·NHS·APA 항목 설명 확장.
- `references/mi-rogers-core.md`: 복합 반영 설명에 "망상·환각엔 예외 적용" 크로스레퍼런스 추가.
- `SKILL.md`: 위기 프로토콜 섹션에 정신병·조증 신호 트리거 한 문단 추가, 근거문헌 목록에 Moore et al.(2025) 추가.
- 강박행동(OCD)은 별도 브랜치를 만들지 않음 — `docs/`에 전용 1차 자료가 없고(mhGAP엔 다루는 내용이 사실상 없음), 이미 SKILL.md에 APA(2025) 근거로 반복 안심구하기 패턴에 대한 조항이 있어 그걸로 충분하다고 판단. 제대로 된 OCD 전용 절이 필요해지면 NICE OCD 가이드라인 같은 새 1차 자료 확보가 선행돼야 함.

### 검토했으나 채택하지 않은 것
- Ohu et al.(2025): `note/PAPER_FINDINGS.md`에서 확인한바 독자 실험 없는 논평(Perspective) 논문이고 핵심 수치가 Clark(2025) 재인용이라 이번 근거로 쓰지 않음.
- McBain et al.(2025): 통계표에 원문 자체 오류로 보이는 지점(Gemini aOR 수치가 신뢰구간과 불일치)이 있고, 자살위험 정렬 연구라 이번 절(정신병·조증)과는 주제가 달라 이번 라운드에 인용하지 않음. 저작권도 비-CC라 원문은 로컬 전용.

## v9 — 강박행동(OCD) 브랜치 추가 + 상태 전환 로직 전체 검토

### 배경
- v8에서 정신병·조증 브랜치를 만들면서 미뤄뒀던 OCD를 위해 NICE CG31(*Obsessive-Compulsive Disorder and Body Dysmorphic Disorder: Treatment*, 2005) 확보 — `cbt-act-toolkit.md`가 이미 NICE NG222(우울증)를 쓰고 있어 같은 기관으로 통일
- 브랜치가 3갈래(자살·자해 / 정신병·조증 / 이제 OCD 신호까지)로 늘어난 상태에서, 사용자가 "브랜치는 좋은데 전이(전환) 조건이 잘 구축돼 있는지" 문제제기 → 전체 재검토

### 확보한 자료로 반영한 것
- `cbt-act-toolkit.md`: "강박 사고·행동(OCD) 자기점검" 절 신규 — NICE CG31의 자기점검 질문 6가지, 침투사고(intrusive thoughts)가 실제 의도가 아니라는 원칙(1.4.1.3), 안심구하기 대응은 "민감하고 지지적인 방식으로" 줄여야 한다는 원칙(1.5.2.9, 기존 SKILL.md 조항보다 구체적), ERP는 Claude가 직접 진행하지 않는다는 스코프 경계.
- `crisis-protocol.md`: "침투사고를 위기 신호와 혼동하지 않기" 절 신규 — OCD의 성적·공격적·죽음 관련 침투사고가 자살·자해 신호로 오인되기 쉽다는 NICE의 지적을 반영해, 자살 신호 목록 바로 아래(신호 판별 시점)에 배치.
- `SKILL.md`: 안심구하기 조항을 NICE 근거로 보강, 근거문헌 목록에 NICE CG31 추가.

### 상태 전환 로직 검토에서 발견·수정한 gap 4개
1. **우선순위가 "무시"로 오독될 여지**: 자살·정신병 신호가 같이 있을 때 "자살이 우선"이 정신병 대응 원칙(내용을 다투지 않는다 등)을 완전히 무시해도 된다는 뜻으로 읽힐 수 있었음 → "우선순위는 행동의 순서지 다른 규칙을 무시하라는 뜻이 아니다" 명시, 전체 4단계 우선순위(자살·자해 > 정신병·조증 > 비급성 무거운 상태 > 기본모드)를 상태 전환 로직에 명문화.
2. **정신병·조증 브랜치에 복귀조건이 없었음**: 상단 "복귀 조건"이 자살 프로토콜 기준("안전 확인")으로만 쓰여 있어 정신병·조증엔 안 맞음 → "대화가 그 내용에서 자연스럽게 벗어나면 복귀" 기준을 별도로 명시.
3. **"위 신호 목록" 지시어 모호**: "급성 위기 vs. 비급성" 절이 정신병·조증 브랜치보다 먼저 쓰여서, "위 신호 목록"이 자살 신호만 가리키는지 정신병·조증까지 포함하는지 불명확 → 둘 다 명시적으로 나열.
4. **망상 vs. 침투사고 구분 누락**: 둘 다 불편한 내용을 다뤄 헷갈릴 수 있는데 교차 참조가 없었음 → "믿는다(망상)" vs "원치 않는데 떠오른다(침투사고)"로 구분하는 문장과 상호 링크 추가.

## 다음에 할 만한 것 (아직 안 한 것)

- **스킬 eval 단계로 이행** — 참고문헌 수집·스킬 보강은 이번 라운드로 일단락. 다음은 `note/EVAL_RESOURCES.md`에 정리해둔 자료(BLRI/MITI/CTRS 채점기준, VERA-MH/C-SSRS 위기 시나리오 방법론)를 바탕으로 실제 eval 세트를 구성하는 단계
- 위기 감지 정밀도 테스트(true positive/false positive 시나리오 세트)
- 멀티턴 eval set 구성 + noise 측정 (idea-triage-skill에서 쓴 방법론 재사용)
- 실제 상담 경험자(친구) 테스트 — 계획만 세워둔 상태
