# counseling-companion

로저스 인간중심상담 + 동기면담(MI) 기반 비지시적 심리상담 Claude Skill. 배경과 설계 이유는 `CHANGELOG.md` 참고.

## 이어서 작업하기 (Claude Code CLI)

1. 이 폴더(`counseling-companion-git.tar.gz` 압축 해제한 것)를 로컬 원하는 위치로 옮긴다. `.git` 폴더가 이미 있어서 `git log`, `git diff v1 v4` 등으로 지금까지 이력을 바로 볼 수 있다.
2. 그 폴더에서 `claude`로 Claude Code 실행.
3. 이후 변경은 일반적인 git 흐름으로: 수정 → `git add -A` → `git commit -m "..."`. v5부터는 태그를 이 컨벤션으로 계속 붙이면 지금까지 이력이랑 자연스럽게 이어짐: `git tag v5`.
4. `.skill` 파일(claude.ai에 업로드하는 패키징 포맷)로 다시 묶으려면 폴더를 그대로 zip하면 된다 — `.skill`은 `SKILL.md` + `references/`를 담은 zip일 뿐이다. Claude Code에 skill-creator 스킬이 있으면 그 패키징 스크립트를 써도 된다.

## 파일 구조

```
SKILL.md                        — 항상 로드되는 본체: 정체성/한계, 기본모드(비지시적 반영), 위기 트리거, 세션 구조
references/mi-rogers-core.md    — 비지시적 상담 심화 기법 (OARS, 5대 함정, DARN-CAT 등)
references/cbt-act-toolkit.md   — 사용자가 요청할 때만 쓰는 구조화된 도구 (CBT/ACT)
references/crisis-protocol.md   — 위기 신호 감지 시 전환되는 위기모드 전체 프로토콜
```

## 검증 상태

원문을 직접 확인한 자료와 아직 못한 자료가 파일별로 구분돼 있다. 각 reference 파일 하단 "참고 문헌" 섹션에서 확인. 아직 미검증인 건 CBT 생각기록/인지왜곡 체크리스트(Beck 계열) — `CHANGELOG.md`의 "다음에 할 만한 것" 참고.
