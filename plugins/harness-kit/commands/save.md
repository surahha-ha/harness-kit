---
name: save
description: 테스트 → 커밋 → 푸시. 테스트 명령·보호 브랜치·커밋 규칙은 레포 harness.config.mjs 의 project 블록에서 읽는다.
---

# /save — 테스트 → 커밋 → 푸시

## 프로필 — 프로젝트 고유값을 읽는 곳

이 커맨드는 프로젝트 고유값을 본문에 갖지 않는다. 레포 루트 `harness.config.mjs` 의 `project` 블록에서 읽는다(슬롯 정의는 harness-kit README 「프로젝트 프로필」).

- 읽는 순서: 현재 레포 config → `project.pairOwner` 가 가리키는 주 레포 config. 짝 공통값(`layout`·`contract`·`git`)은 주 레포에만 있다.
- 이 커맨드가 읽는 슬롯: `layout` · `sides.*.root` · `sides.*.marker` · `commands.*.testAll` · `commands.be.compile` · `repos.peers` · `contract.beGlobs` · `risk.sharedDbSuites` · `git.protectedBranches` · `git.commitFormat` · `git.commitExecution` · `git.push` · `git.coAuthor` · `git.reviewThreshold` · `review.notesRef` · `review.remote`
- 선택 칸(키가 없어도 지금 동작으로 돈다 — 설치가 넣지 않는다): `review.refuterCap`
- 단일 레포에서 `project.commands` 가 없으면 harness 최상위 `commands`(`unitTest` 등)를 읽는다.
  - 이유: 같은 값을 두 곳에 적지 않기 위해서다.
- **값이 없으면 지어내지 않는다.**
  - 파일이 없거나 슬롯 키가 없으면 그 자리에서 멈추고 사용자에게 묻는다.
  - 테스트 명령·보호 브랜치·커밋 형식을 흔한 기본값으로 채우지 않는다.
  - `null` 은 "해당 없음으로 판단됨"이다. 그 단계를 건너뛰고 보고에 적는다.

## Step 0: 진행 중 백그라운드 작업 확인

이 세션이 띄운 백그라운드 작업(서브에이전트·백그라운드 셸·`Monitor`·`Workflow` 등)이 실행 중이면 아래 순서를 따른다.

1. **분류** — 각 작업을 「읽기 전용」·「파일 수정 중」·「외부 부수효과(사용자 판단 대기)」 중 하나로 가른다.
2. **마무리 요청** — 곧 끝나는 작업이면 마무리를 기다린다. 서브에이전트는 결과를 내고 끝내도록 요청한다.
3. **정지** — 읽기 전용 작업은 정지한다.
4. **확인** — 정지·대기 결과를 사용자에게 **한 줄로 보고**한다.

실행 중 작업이 없으면 확인만 하고 Step 1 로 간다.

> 🔴 **「파일 수정 중」·「외부 부수효과(사용자 판단 대기)」 작업이 남아 있으면 커밋·푸시하지 않는다.**
> **강제 정지한 파일 수정 작업의 변경 파일은 사용자 확인 없이 커밋 경로에 넣지 않는다.**
>
> 이유: 반쯤 고친 파일이 커밋되는 것을 막는다. 서브에이전트가 바꾸는 중인 파일이 함께 stage 되는 것도 막는다.

## Step 1: 브랜치 확인 + 테스트 실행

현재 브랜치가 `git.protectedBranches` 에 있으면 즉시 중단. 그 외 모든 브랜치에서 실행 가능.

어느 계층의 테스트를 돌릴지는 프로필로 **판별해서 실행**한다:
- `layout: 'paired'` — 현재 레포가 `sides.be` 쪽인지 `sides.fe` 쪽인지 `sides.*.root`·`sides.*.marker` 로 가른다. 그 계층의 `commands.<side>.testAll` 하나를 돌린다.
- `layout: 'single'` — 레포 안에 계층이 둘이면(`sides.be.root`·`sides.fe.root` 가 하위 디렉토리) 둘 다 차례로 돌린다. 하나라도 실패면 실패다.

```bash
LOG="${TMPDIR:-/tmp}/save-test.log"
# <ROOT>·<TEST_CMD> = 프로필에서 읽은 sides.<side>.root · commands.<side>.testAll 문자열 그대로
( cd "<ROOT>" && <TEST_CMD> ) > "$LOG" 2>&1; ec=$?
echo "[exit=$ec]"
tail -30 "$LOG"
```

> 🔴 **빌드·테스트 출력을 파이프로 넘기지 않는다. 판정은 `$ec` 로 한다.**
> 출력은 파일로 받는다. 판정은 `$ec`, 내용은 로그로 본다.
>
> 이유:
> - `<테스트> | tail` 의 종료코드는 **`tail` 의 것**이라 항상 0 이다.
> - 그대로 믿으면 **BUILD FAILED 를 통과로 오판하고 그 상태로 커밋·푸시**한다(실제 사고 이력 있음).
> - `${PIPESTATUS[0]}` 로 살릴 수도 있다. 그러나 **그 한 조각을 빠뜨린 변형이 곧바로 오판으로 돌아온다.** 그래서 파이프 자체를 쓰지 않는다.
>
> harness-agent 를 설치하고 위험 명령 가드에 파이프 판정 금지 규칙을 걸어 두었다면, 그 가드가 이 형태를 실제로 차단한다.

> ⚠️ 직렬 실행 플래그는 `commands.<side>.testAll` 값 안에 넣어 둔다. 러너가 병렬 실행 아티팩트로 거짓-RED 를 내는 구성일 때다.
> 이 커맨드가 플래그를 덧붙이지 않는다.

> 🔴 **`risk.sharedDbSuites` 에 걸린 스위트가 `testAll` 에 들어 있으면, 돌리기 전에 대상 환경을 확인받는다.**
> 이유: 그 스위트는 공유 DB 에 실접속한다.
> RED 면 회귀로 단정하기 전에 접속 가능 여부부터 가른다. 접속 불가로 인한 RED 는 이번 변경과 무관하다.

**`$ec` 가 0 이 아니면 여기서 중단하고 실패 항목을 보고한다.**
(빠른 확인만 필요하면 BE 는 `commands.be.compile` 로 컴파일만 검증 후 진행 여부를 사용자에게 확인.)

## Step 2: 변경 파일 나열

테스트 전체 통과 시:

```bash
echo "=== Modified ===" && git diff --name-only HEAD && echo "=== Untracked ===" && git ls-files --others --exclude-standard
echo "=== Staged (이 커맨드가 넣지 않음) ===" && git diff --cached --name-only
```

**파일 목록을 사용자에게 보여주고, 커밋 대상 파일 선택을 요청한다.**

- 이미 stage 된 파일이 있으면 그것도 함께 알린다. 다른 세션이 넣었을 수 있다.
- 사용자가 고르지 않은 stage 파일은 커밋에 들어가지 않는다. index 에 그대로 남는다.

### ⚠️ 계약 커플링 체크 (`layout: 'paired'` 일 때)
변경 목록에 `contract.beGlobs` 에 걸리는 파일(요청/응답 DTO·Controller·endpoint)이 있으면,
**짝 레포(`repos.peers`) 동반 수정이 필요한지** 사용자에게 먼저 확인한다:

```bash
# <PEER> = repos.peers[].path
echo "=== 짝 레포 미커밋 변경 ===" && git -C "<PEER>" status --porcelain || echo "(짝 레포를 찾지 못함 — 계약 변경 시 동반 반영 확인 필요)"
```

## Step 3: 커밋 — 고른 경로만, 경로 지정 커밋으로

사용자가 커밋 대상 파일을 선택하면 그 목록을 **커밋 경로**(`<PATHS>`)로 고정한다. 이후 게이트·메시지·커밋은 모두 이 경로만 본다.

> 🔴 **`git add <파일>` + 경로 없는 `git commit` 을 쓰지 않는다.** `git add -A`·`git add .` 도 금지다.
> 이 커맨드는 index 에 내용을 쌓지 않는다. index 는 남의 것일 수 있다고 본다.
>
> 이유: 경로 없는 커밋은 **index 전체**를 커밋한다. 같은 트리의 다른 세션·사용자가 미리 stage 해 둔 변경까지 딸려 들어간다(실제 사고 이력 있음).

1. **신규 파일만 의도 표시**
   - 커밋 경로 중 미추적 파일은 `git add -N -- <신규 파일…>` 로 「추가할 예정」만 index 에 적는다. 내용은 넣지 않는다.
   - 이것이 있어야 아래 diff 와 경로 지정 커밋이 신규 파일을 본다.
2. **검출력 게이트** — 아래 소절. 발동 조건 미해당이면 건너뛴다
3. **diff 리뷰 게이트** — 아래 소절. 임계 미만이면 건너뛴다
4. 변경 내용(`git diff HEAD -- <PATHS>`) 분석 후 `git.commitFormat` 대로 커밋 메시지 생성. trailer 는 `git.coAuthor` 가 허용할 때만
5. 사용자에게 메시지 확인 요청
6. `git.commitExecution` 에 따라:
   - `'auto'` — 메시지를 임시 파일로 쓰고 아래 명령을 **한 번에** 실행한다.
     - 브랜치·toplevel 조건과 커밋이 같은 명령에 있어야 한다.
     - 그래야 확인과 커밋 사이에 브랜치가 바뀌어도 엉뚱한 곳에 커밋하지 않는다.
   - `'message-only'` — 메시지 텍스트와 **사용자가 칠 아래 명령**을 제시한다.
     - 커밋·푸시를 실행하지 않는다.
     - 1번의 `git add -N` 도 하지 않는다. 명령에 넣어 건넨다.
     - 여기서 끝낸다
   - 키가 없거나 두 값 밖이면 지어내지 않고 멈추고 묻는다(프로필 규칙)

```bash
# <ROOT>=레포 루트(git rev-parse --show-toplevel) · <BRANCH>=Step 1 에서 확인한 현재 브랜치 · <MSG>=메시지 파일
# <NEW…>=커밋 경로 중 미추적 파일 · <PATHS…>=커밋 경로 전부
R="<ROOT>"; B="<BRANCH>"
[ "$(git -C "$R" rev-parse --show-toplevel)" = "$R" ] \
  && [ "$(git -C "$R" rev-parse --abbrev-ref HEAD)" = "$B" ] \
  && [ ! -e "$(git -C "$R" rev-parse --path-format=absolute --git-path index.lock)" ] \
  && git -C "$R" add -N -- <NEW…> \
  && git -C "$R" commit -F "<MSG>" -- <PATHS…>
```

- 신규 파일이 없으면 `add -N` 줄을 뺀다.
- `git commit -- <PATHS>` 는 그 경로의 **작업본 내용 전체**를 커밋한다.
  - 경로 안에서 일부 줄만 커밋하려던 것(`git add -p` 로 고른 부분 스테이징)은 무시된다.
  - 부분 커밋이 필요하면 멈추고 사용자에게 묻는다.
- 커밋 직후 두 가지를 본다.
  - `git -C "$R" show --stat HEAD` 의 파일 목록이 `<PATHS>` 와 같은지
  - `git -C "$R" status --short` 에 커밋 전부터 있던 남의 변경(stage 된 것 포함)이 그대로 남았는지
- **리뷰 기록** — diff 리뷰 게이트가 **critical·major 없이**(검증 뒤 값) 끝났고, 리뷰한 diff 그대로 이 커맨드가 커밋했을 때만 남긴다. 게이트를 돌렸으면 아래 대조부터 한다.
  - 그 커밋이 `/harness-kit:review-pending` 목록에 다시 나오지 않게 한다.
  - 게이트를 건너뛰었으면(임계 미만 · `git.reviewThreshold` 가 `null`) 남기지 않는다.
  - critical·major 가 있었으면 남기지 않는다. 「그대로 커밋」이어도 같다.
  - 「고치고 커밋」이면 남기지 않는다. 고친 diff 는 리뷰하지 않았다.
  - 켠 갈래 하나라도 결과가 없었으면 남기지 않는다.
  - **대조** — 게이트가 저장한 diff 와 커밋의 diff 를 비교한다. 리뷰와 커밋 사이에 다른 세션 · IDE · 커밋 훅이 파일을 바꿀 수 있다.

    ```bash
    # <scratchpad>=「diff 리뷰 게이트」가 reviewed.diff 를 저장한 자리
    git -C "$R" diff HEAD^ HEAD --full-index --no-renames --no-ext-diff --no-textconv --src-prefix=a/ --dst-prefix=b/ > "<scratchpad>/committed.diff"; echo "[exit=$?]"
    cmp "<scratchpad>/reviewed.diff" "<scratchpad>/committed.diff"; echo "[exit=$?]"
    ```

    - 둘 다 종료 0 이면 같다. 위 조건도 모두 맞으면 기록을 남긴다.
    - 하나라도 0 이 아니면 pass 기록을 남기지 않는다. 다른 곳을 보고에 적는다.
      - 「고치고 커밋」이 아니었으면 Step 4 전에 `/harness-kit:review-pending <SHA>^..<SHA>` 로 그 커밋을 다시 리뷰한다.
    - `git hash-object` 로 비교하지 않는다. CRLF 로 커밋된 파일은 `core.autocrlf` 가 `true` · `input` 이면 내용이 같아도 다르게 나온다.
  - `<요약>` 은 갈래를 합친 summary 문구다. 뒤에 붙이는 위치와 `반박됨` 근거는 review-pending Step 6 의 요약 형식을 따른다. 셸이 해석하는 `"` · `$` · 백틱은 뺀다.
    - 이 기록은 pass 뿐이다. 요약 집계의 critical·major 가 1건 이상이면 `note` 가 종료 2 로 거부한다.

  ```bash
  # <SHA>=방금 만든 커밋(git -C "$R" rev-parse HEAD) — 스크립트는 지금 디렉토리의 레포에 쓴다
  ( cd "$R" && node "${CLAUDE_PLUGIN_ROOT}/scripts/review-pending.mjs" note <SHA> pass --by save --summary "<요약>" ); echo "[exit=$?]"
  ```

  - 종료 0 이면 기록했거나 사후리뷰가 꺼져 있다(`project.review` 가 `null` — stderr 에 그렇게 나온다).
  - 종료 2 면 「리뷰 기록 못 남김(<stderr 첫 줄>)」을 보고에 적고 이어 간다. 커밋은 그대로다.
  - 기록은 이 PC 에만 있다. 올리기는 Step 4 「리뷰 기록 올리기」에서 사용자 확인 뒤에 한다.

### 검출력 게이트 — 새 단위테스트가 실제로 잡는지 확인

발동: 커밋 경로에 단위 테스트 파일이 추가·수정됐고, 추가된 줄에 테스트 선언·단언(`it(`·`@Test`·`expect(`·`assertThat(` 류)이 있을 때.

제외: 문서만 · e2e · `risk.sharedDbSuites`(공유 DB 실접속) · 훅 테스트 · 되돌릴 이전 버전이 없는 신규 파일 · 경계표 밖 배선 코드.

1. 그 테스트가 겨냥하는 프로덕션 심볼을 하나 고른다.
2. 변형할 파일을 세션 scratchpad 로 백업한다. 백업의 sha256 과 상태 요약을 적어 둔다.

   ```bash
   # <scratchpad>=세션 scratchpad(없으면 ${TMPDIR:-/tmp} 아래 새 폴더) · <PATHS…>=커밋 경로 전부
   # <파일>=레포 루트 기준 상대경로 — 레포 루트에서 돌린다
   mkdir -p "$(dirname "<scratchpad>/mutation-backup/<파일>")"
   cp "<파일>" "<scratchpad>/mutation-backup/<파일>"; sha256sum "<파일>" "<scratchpad>/mutation-backup/<파일>"
   git status --porcelain; git diff HEAD --stat -- <PATHS…>
   ```

   - 백업은 레포 상대경로를 그대로 살린다. 이름이 같은 두 파일을 변형해도 백업이 덮이지 않는다.
   - `sha256sum` 이 없으면(macOS) `shasum -a 256` 을 쓴다.
   - Bash 호출 사이에 셸 변수는 남지 않는다. 5 · 6 에도 백업 경로를 그대로 적는다.

3. Edit 도구로 분기·가드·바인딩 하나를 변형한다.
   - 이전 구현으로 되돌리려면 `git show <rev>:<경로>` 로 읽는다. 그 부분을 Edit 로 붙인다.
   - `git restore`·`git checkout <rev> -- <파일>` 은 쓰지 않는다. 작업 트리를 덮는 git 쓰기라 git 쓰기를 막는 훅에 걸린다.
   - 훅이 없어도 Edit · cp 경로가 더 안전하다. 6 의 원복 대조까지 남는다.
4. 대상 테스트만 좁게 돌린다. 레드면 테스트가 변형을 잡은 것이다. 변형 1~3개, 5분 상한.
5. 백업으로 원복한다. `cp` 만 쓴다.

   ```bash
   cp "<scratchpad>/mutation-backup/<파일>" "<파일>"
   ```

   - Write 로 원복하지 않는다. 줄바꿈 · BOM 이 바뀌어 sha256 대조가 어긋날 수 있다.
6. 원복을 대조한다.
   - 2 의 `sha256sum` 을 다시 돌린다. 두 값이 같은지 본다.
   - `git status --porcelain` · `git diff HEAD --stat -- <PATHS…>` 가 2 의 값과 같은지 본다.
   - 하나라도 어긋나면 멈추고 보고한다. 커밋으로 가지 않는다.
7. 변형이 살아남으면(테스트가 그대로 통과하면) 사용자에게 알리고 **묻는다. 막지 않는다.**
8. 커밋 메시지에 `검출력: 변형 N · 생존 M · 케이스 K` 한 줄과 되돌림 방법을 남긴다.

왜 막지 않고 묻는가 — 이 게이트의 기준은 「deny 는 되돌릴 수 없거나 오탐이 없는 영역에만」이다. 변형은 원복이 트리비얼하고, 오탐이 알려져 있다(신규 파일·변형 위치 오선정·배선 코드·flaky/외부자원 의존). 막으면 그 경우에 정상 커밋이 멈춘다.

### diff 리뷰 게이트

커밋 경로가 정해진 직후, 그 경로의 diff 가 **임계를 넘을 때만** `harness-kit:change-verifier` 에게 코드리뷰를 맡긴다.
자리를 여기로 잡은 이유는 둘이다.

- 커밋 대상이 확정된 뒤라 **미선택 변경을 리뷰하지 않는다.**
- 빈도가 **커밋당 1회**로 고정돼 턴마다 반복되지 않는다.

```bash
git diff HEAD --numstat -- <PATHS…> | awk '{f++; a+=$1; d+=$2} END {print "files=" f+0, "lines=" a+d+0}'
```

(`git diff --cached` 를 쓰지 않는다 — index 에는 이 커맨드가 넣지 않은 남의 stage 가 있을 수 있다. 신규 파일은 Step 3 의 `add -N` 뒤라 이 diff 에 보인다. `message-only` 라 `add -N` 을 하지 않았으면 신규 파일은 `git diff --no-index --numstat /dev/null <신규 파일>` 로 따로 세어 더한다 — 차이가 있으면 종료코드 1 이 정상이다.)

- **임계: `git.reviewThreshold`(파일 수 초과 또는 추가+삭제 줄 수 초과).** 둘 중 하나만 넘어도 태운다. 슬롯이 없으면 임계를 묻는다.
- 임계 미만이면 리뷰 없이 다음 번호로 간다.
  - 이유: **한 줄짜리 수정까지 리뷰를 돌리면 그 경고는 곧 무시된다.** 게이트를 두는 목적 자체가 사라진다.
- 태울 때는 **diff 리뷰 전용**으로 호출한다. 빌드·lint·테스트는 Step 1 에서 이미 그린으로 판정했으므로 **다시 돌리지 않는다.**
- 갈래는 `/harness-kit:review-pending` Step 5 와 같다. A(`harness-kit:change-verifier`)는 늘 부르고, B·C 는 아래 출력이 켤 때만 부른다. 켠 갈래를 한 메시지에서 병렬로 부른다.

  ```bash
  ( cd "<ROOT>" && node "${CLAUDE_PLUGIN_ROOT}/scripts/review-pending.mjs" lanes --worktree --json -- <PATHS…> ); echo "[exit=$?]"
  ```

  - 미추적 새 파일도 본다. 종료 2 면 A·B·C 를 모두 부른다.

리뷰어를 부르기 전에 리뷰할 내용을 저장한다. 커밋 뒤 Step 3 「리뷰 기록」의 대조가 읽는다.

```bash
# <scratchpad>=세션 scratchpad(없으면 ${TMPDIR:-/tmp} 아래 새 폴더)
git -C "<ROOT>" diff HEAD --full-index --no-renames --no-ext-diff --no-textconv --src-prefix=a/ --dst-prefix=b/ -- <PATHS…> > "<scratchpad>/reviewed.diff"; echo "[exit=$?]"
```

- 새 파일은 `add -N` 뒤라 들어간다. 삭제 · 이름 바꿈 · 바이너리도 들어간다.
- 접두사 옵션을 빼지 않는다. `diff.mnemonicPrefix` 를 켠 PC 에서는 내용이 같아도 대조가 다르게 나온다.
- `message-only` 면 이 커맨드가 커밋하지 않으므로 저장하지 않는다.

호출 프롬프트에 반드시 담을 것:

- 대상은 `git diff HEAD -- <PATHS…>` 뿐이다. 워킹트리에 남겨둔 미선택 변경과 남이 stage 해 둔 변경은 리뷰 범위가 아니다.
- 갈래 이름. B·C 에는 그 갈래의 `reasons` 도 담는다.
- change-verifier 「커밋 리뷰 모드」 규칙 2~7(B·C 는 각 리뷰어 규칙)을 따른다. 규칙 7 의 꼴로 낸다. 호출처는 작업본에서 grep 한다.

**결과 처리 — 판정은 사용자가 한다.** 갈래 결과를 review-pending Step 5 「합치기」대로 합친다.

합친 목록에 `critical`·`major` 가 있으면 review-pending Step 5 「검증」대로 반박자(`harness-kit:review-refuter`)를 지적마다 하나씩 병렬로 부른다. 없으면 부르지 않는다.

- 호출 프롬프트에는 대상 diff(`git diff HEAD -- <PATHS…>`)와 지적 줄 하나만 담는다. 리뷰어의 추론과 다른 발견은 넘기지 않는다.
- 결과 반영도 review-pending Step 5 「검증」의 표를 따른다. 반박자 결과가 없는 지적은 원래 값으로 둔다.
- 반박자 상한도 review-pending Step 5 「검증」을 따른다. 이 diff 하나를 커밋 하나로 본다.
  - 상한 값은 반박자를 부르기 전에 읽는다.

    ```bash
    ( cd "<ROOT>" && node "${CLAUDE_PLUGIN_ROOT}/scripts/review-pending.mjs" config ); echo "[exit=$?]"
    ```

  - 종료 0 · 1 이면 출력의 `refuterCap` 을 쓴다. 종료 1(사후리뷰 칸이 비었다)이어도 이 게이트는 멈추지 않는다.
  - 종료 2 면 상한 없이 붙인다. 보고에 「반박자 상한 못 읽음(<stderr 첫 줄>)」을 적는다.
  - 상한 때문에 붙이지 않은 지적은 원래 값으로 아래 표에 센다. 목록에 `반박 생략` 을 붙여 보인다.

검증 뒤 목록을 심각도 순으로 보인다. 아래 표는 검증 뒤 값으로 가른다.

| 발견 | 할 일 |
| - | - |
| 갈래 하나라도 결과가 없다 | «고치고 커밋 / 그대로 커밋 / 커밋 중단» 을 묻는다. 「갈래 <X> 결과 없음」을 같이 보인다. 리뷰 기록은 남기지 않는다 |
| `critical`·`major` 1건 이상(승격 포함) | «고치고 커밋 / 그대로 커밋 / 커밋 중단» 을 묻는다. `검증 못 함` 줄이 있으면 같이 보인다 |
| `번짐 의심` minor 가 있다 | 같은 셋을 묻는다 |
| 그 밖의 minor 만 있다 | 묻지 않고 커밋한다. minor 목록을 보고에 남긴다. 커밋 뒤 Step 3 의 「리뷰 기록」을 남긴다 |
| 없음 | 커밋 뒤 Step 3 의 「리뷰 기록」을 남긴다 |

리뷰를 근거로 **에이전트가 스스로 프로덕션 코드를 고치지 않는다** (리뷰어는 모두 실행·판정 전용).

> ⚠️ **"리뷰를 돌렸으니 봤다" 로 눈검증을 건너뛰지 않는다.** 이 게이트는 눈검증을 대체하지 않는다.
>
> 이유:
> - 렌더/도메인 결함(픽셀 정렬·기하·시간 단위 등)은 diff 에 드러나지 않는다.
> - 게이트가 잡는 것은 **코드로 보이는** 종류뿐이다. 예: 중복 요청·실패 경로 누락·닫힘 처리

## Step 4: 푸시

`git.push` 에 따라:
- `'auto'` — 커밋 완료 후 아래 명령 실행
- `'ask'` — 푸시 여부를 묻고, 승인되면 아래 명령 실행
- `'never'` — 푸시하지 않고, 사용자가 실행할 아래 명령만 제시
- `git.commitExecution: 'message-only'` 면 Step 3 에서 끝났으므로 이 단계는 없다

```bash
# 원격·브랜치를 늘 명시한다 — 맨 `git push` 는 push.default·upstream 설정에 따라 다른 브랜치를 밀 수 있다
R="<ROOT>"; B="<BRANCH>"
[ "$(git -C "$R" rev-parse --abbrev-ref HEAD)" = "$B" ] && git -C "$R" push origin "$B"
# upstream 이 없는 새 브랜치면: git -C "$R" push -u origin "$B"
```

- `<BRANCH>` 가 `git.protectedBranches` 에 있으면 실행하지 않는다(Step 1 에서 이미 멈췄어야 한다).
- `--force` 류는 이 커맨드가 쓰지 않는다. 필요하면 사용자가 직접 친다.

### 리뷰 기록 올리기

브랜치 push 는 리뷰 기록(git notes `refs/notes/<review.notesRef>`)을 싣지 않는다. 브랜치 push 뒤에 따로 올린다.

- 다음이면 이 단계는 없다.
  - 사후리뷰가 꺼져 있다(`project.review` 또는 `review.notesRef` 가 `null`).
  - `review.remote` 가 `null` 이다.
  - `git.push` 가 `'never'` 다. 사용자가 할 절차 위치만 알린다.
- 그 밖이면 `/harness-kit:review-pending` Step 7 「올리기 절차」를 따른다(`${CLAUDE_PLUGIN_ROOT}/commands/review-pending.md`).
  - config 읽기와 올리기 절차의 모든 명령은 `<R>`(Step 4 의 `R`)에서 돌린다. `(cd "$R" && …)` 또는 `git -C "$R" …` 로 쓴다.
    - 이유: 그 절차의 명령은 지금 디렉토리 기준이다. paired 레이아웃에서 지금 디렉토리가 `<R>` 가 아니면 다른 레포의 config · notes 를 다룬다.
  - `<REMOTE>` · `<NOTES>` · `<TRACKING>` 은 review-pending Step 0 · 1 의 `config` 명령을 돌려 읽는다.
  - 올라갈 기록이 없으면 그 절차는 묻지 않고 끝난다.
  - 올라갈 기록이 있으면 목록을 보이고 사용자 확인 뒤에만 올린다. `git.push` 가 `'auto'` 여도 묻는다.

## 규칙

- `git.protectedBranches` 에서 절대 실행 금지
- 그 외 모든 브랜치에서 실행 가능
- trailer(`Co-Authored-By:` 등)는 `git.coAuthor` 가 허용할 때만
