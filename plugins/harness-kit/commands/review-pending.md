---
name: review-pending
description: 사후리뷰 — 리뷰를 거치지 않은 커밋을 커밋 하나씩 change-verifier 에 리뷰시키고, 결과를 git notes(refs/notes/<review.notesRef>)에 남긴다. 리뷰 설정은 레포 harness.config.mjs 의 project.review 블록에서 읽는다. 인자로 rev 범위를 받는다.
argument-hint: "[<rev 범위> 예: main..HEAD]"
---

# /review-pending — 리뷰 안 된 커밋 사후리뷰

`/harness-kit:save` 의 diff 리뷰 게이트를 거치지 않은 커밋을 커밋 하나씩 리뷰한다. 결과는 git notes 에 남긴다.

- 대상이 되는 커밋
  - IDE·터미널에서 한 커밋
  - save 가 리뷰 없이 한 커밋(`git.reviewThreshold` 가 `null` 이라 게이트를 건너뛴 것)
  - 리뷰에 critical·major 발견이 있었는데 그대로 한 커밋
  - save 가 리뷰한 내용과 다르게 만들어진 커밋
- 임계(`git.reviewThreshold`) 미만인 커밋은 대상이 아니다. 거른 건수만 낸다(Step 3).
- notes 는 커밋을 다시 쓰지 않는다. 그래서 이미 push 한 커밋에도 기록을 남길 수 있다.
- 리뷰는 세 갈래다. 갈래 A(정확성, `harness-kit:change-verifier`)는 늘 돈다. B(보안)·C(성능)는 스크립트가 켤 때만 돈다(Step 5).
- critical·major 지적은 반박자(`harness-kit:review-refuter`)가 하나씩 한 번 더 본다. 판정은 그 검증 뒤 값으로 한다. 반박자 상한도 그 절이 정한다(Step 5 「검증」).
- 🔴 **이 커맨드는 코드를 고치지 않는다.**
  - fail 이면 보고만 한다.
  - 고칠지는 사용자가 정한다. 고칠 때는 새 커밋으로 한다(`/harness-kit:save`).
  - push 한 커밋을 amend·rebase 하지 않는다.
- 빌드·lint·테스트를 돌리지 않는다. DB·컨테이너에 붙지 않는다.
- **라이트 범위에서 돈다.** 하네스의 관찰 훅·계측 로그를 읽지 않는다. 읽는 것은 git 과 config 뿐이다.

## 프로필 — 프로젝트 고유값을 읽는 곳

이 커맨드는 프로젝트 고유값을 본문에 갖지 않는다. 레포 루트 `harness.config.mjs` 의 `project` 블록에서 읽는다(슬롯 정의는 harness-kit README 「프로젝트 프로필」).

- 읽는 순서: 현재 레포 config → `project.pairOwner` 가 가리키는 주 레포 config.
- 이 커맨드가 읽는 슬롯: `review.notesRef` · `review.integrationBranch` · `review.remote` · `review.batchAsk` · `git.reviewThreshold` · `git.push`
- 선택 칸(키가 없어도 지금 동작으로 돈다 — 설치가 넣지 않는다): `review.refuterCap`
- **값이 없으면 지어내지 않는다.**
  - 슬롯 키가 없으면 그 자리에서 멈추고 사용자에게 묻는다.
  - `null` 은 "해당 없음으로 판단됨"이다. 그 단계를 건너뛰고 보고에 적는다.
  - `review` 또는 `review.notesRef` 가 `null` 이면 사후리뷰가 꺼져 있다. 「사후리뷰 꺼짐(project.review null)」을 보고하고 끝낸다.
  - `review.remote` 가 `null` 이면 원격이 없는 레포다. 원격 기록 받기(Step 2)와 올리기(Step 7)를 건너뛴다. 보고에 「원격 없음 — 받기·올리기 건너뜀」을 적는다.
  - `git.reviewThreshold` 가 `null` 이거나 키가 없으면 범위 안의 커밋을 모두 대상으로 본다(크기로 거르지 않는다).
  - `git.reviewThreshold` 의 값은 `{ files, lines }` 다. 둘 다 0 이상의 수가 아니면 스크립트가 종료 2 로 멈춘다.
  - `review.refuterCap` 은 키가 없어도 묻지 않는다(Step 5 「검증」).

## 말 풀이

질문과 보고의 첫 문장에는 아래 표 오른쪽의 말을 쓴다. 왼쪽 말은 괄호 안에만 쓴다.

| 용어 | 쉬운 말 |
| - | - |
| 사후리뷰 | 이미 한 커밋을 나중에 리뷰한다 |
| notes · 리뷰 기록 | 커밋을 바꾸지 않고 커밋 옆에 붙여 두는 메모. 여기서는 리뷰 결과(pass·fail)를 적는다 |
| notes ref(`refs/notes/<notesRef>`) | 이 PC 의 리뷰 기록이 모인 곳 |
| 받아 둔 기록(`refs/notes/<notesRef>-<remote>`) | 다른 PC 가 원격에 올린 리뷰 기록을 받아 둔 사본. 이 PC 의 기록과 따로 둔다 |
| 임계(`git.reviewThreshold`) | 이만큼 넘게 바뀐 커밋만 리뷰한다(파일 수·줄 수) |
| 크기(`grade`) | 커밋이 임계를 넘었는가(`over` · `all` · `unknown`). 결함의 무게가 아니다 |
| 심각도(critical · major · minor) | 결함이 얼마나 번지는가. 정의는 change-verifier 「커밋 리뷰 모드」 규칙 4·5 |
| 갈래(A · B · C) | 리뷰가 보는 쪽 — 정확성 · 보안 · 성능. 갈래마다 리뷰어가 따로 붙는다 |
| 반박자 · 검증 | critical·major 지적이 틀렸음을 보이려 시도하는 두 번째 리뷰어. 지적 하나에 하나씩 붙는다 |
| 반박자 상한(`review.refuterCap`) · 반박 생략 | 커밋 하나에 붙이는 반박자의 최대 수 · 그 수를 넘어 반박하지 않은 지적(Step 5 「검증」) |

## Step 0: 스크립트 경로

보조 스크립트는 `${CLAUDE_PLUGIN_ROOT}/scripts/review-pending.mjs` 다. 아래에서 `<RP>` 는 이 경로다.

- 스크립트는 지금 디렉토리가 든 git 레포를 대상으로 한다. 레포 루트에서 돌린다.
- Bash 호출 사이에 셸 변수는 남지 않는다. 찾은 경로·값을 이후 명령에 **그대로 적는다**.

## Step 1: 리뷰 설정 풀기

```bash
T="${TMPDIR:-/tmp}"
node "<RP>" config > "$T/rp-config.json" 2> "$T/rp-config.err"; ec=$?
echo "[exit=$ec]"; cat "$T/rp-config.json" "$T/rp-config.err"
```

> 🔴 **파이프로 넘기지 않는다. 판정은 `$ec` 로 한다.**

| `$ec` | 뜻 | 할 일 |
| - | - | - |
| `0` | 칸이 모두 있다(`null` 포함) | 다음 단계 |
| `1` | 키 없는 칸이 있다(`missing`) | 멈춘다. `missing` 목록을 보이고 값을 묻는다 |
| `2` | config 를 읽지 못했다 | stderr 를 보고하고 멈춘다 |

이후 단계는 출력의 값을 쓴다.

- `refs.notes` — 이 PC 의 리뷰 기록 ref
- `refs.tracking` — 받아 둔 기록 ref(`review.remote` 가 `null` 이면 `null`)
- `review.remote` · `review.batchAsk`
- `refuterCap` — 커밋당 반박자 상한(Step 5 「검증」)
- `disabled` 가 `true` 면 사후리뷰 꺼짐이다. 보고하고 끝낸다.

## Step 2: 원격 리뷰 기록 받기

`review.remote` 가 `null` 이면 이 단계를 건너뛴다.

```bash
# <REMOTE>=review.remote · <NOTES>=refs.notes · <TRACKING>=refs.tracking
git fetch <REMOTE> "+<NOTES>:<TRACKING>"; echo "[exit=$?]"
```

- 원격 기록은 이 PC 의 기록(`<NOTES>`)이 아니라 **따로 둔 ref(`<TRACKING>`)** 로 받는다.
  - 그래서 `+`(강제 갱신)여도 아직 올리지 않은 이 PC 의 기록은 덮이지 않는다.
  - `unreviewed` 는 두 ref 를 모두 읽는다. 다른 PC 가 리뷰한 커밋은 병합하지 않아도 빠진다.
- **실패해도 진행한다.**
  - 결과 요약의 「한눈 요약」 바로 아래 첫 줄에 「원격 리뷰 기록 받기: 실패(<사유>)」를 적는다.
  - 한눈 요약 안에도 「원격 기록 받기 실패」 줄을 둔다(「요약층」). 대상이 0건이면 Step 3 의 0건 줄 뒤에 붙인다.
  - 다른 PC 가 리뷰한 커밋이 목록에 다시 나올 수 있다.
- 흔한 실패 원인은 둘이다.
  - 원격에 notes ref 가 아직 없다(`couldn't find remote ref`). 처음 쓰는 레포다. 정상이다. 한눈 요약 줄과 0건 줄에는 붙이지 않는다.
  - 네트워크·권한

## Step 3: 범위와 대상 목록

범위는 `$ARGUMENTS` 다.

- 주면 그대로 쓴다.
- 비어 있으면 스크립트의 기본값을 쓴다.
  1. **통합 브랜치에 아직 없는 이 브랜치 커밋** — `HEAD --not <remote>/<integrationBranch>`. 원격이 없으면 `HEAD --not <integrationBranch>`.
  2. 그 ref 가 없으면 `@{upstream}..HEAD`. 사유를 stderr 에 낸다. 결과 요약의 범위 줄에 그 사유를 적는다.
  3. upstream 도 없으면 종료 2 다. 범위를 인자로 달라고 묻는다.
- 1번은 push 한 뒤에도 대상이 남는다. `@{upstream}..HEAD` 는 push 하자마자 빈다.
- 원격 ref 가 낡으면(오래 fetch 하지 않음) 이미 통합 브랜치에 들어간 커밋이 섞일 수 있다. 목록이 예상보다 길면 `git fetch <REMOTE>` 뒤 다시 돌린다.

```bash
T="${TMPDIR:-/tmp}"
node "<RP>" unreviewed $ARGUMENTS --json > "$T/rp-pending.json" 2> "$T/rp-pending.err"; ec=$?
echo "[exit=$ec]"; cat "$T/rp-pending.json" "$T/rp-pending.err"
```

> 🔴 **파이프로 넘기지 않는다. 판정은 `$ec` 로 한다.** `0` = 대상 없음 · `1` = 대상 있음(**오류가 아니다**) · `2` = 오류(stderr 를 보고하고 멈춘다).

결과는 `{ range, rangeNote, threshold, refs, commits: [{ sha, subject, grade, rules, files, lines }], failed: [{ sha, subject }], belowThreshold }` 다.

| `grade` | 뜻 | `rules` |
| - | - | - |
| `over` | 임계를 넘었다 | 넘은 쪽(`files 4 > 3` · `lines 180 > 100`) |
| `all` | 임계가 `null` 이라 크기로 거르지 않았다 | `[]` |
| `unknown` | 임계 키가 없어 크기로 거르지 않았다 | `[]` |

- 병합 커밋은 빠진다. 첫 부모 대비 diff 가 병합해 온 커밋 전체라 각 커밋과 두 번 잡히기 때문이다.
- 리뷰 기록이 있는 커밋은 verdict 와 관계없이 빠진다. fail 도 리뷰한 커밋이다.
- `failed` 는 범위 안에서 최신 리뷰 기록이 fail 인 커밋이다. 이번 실행의 대상이 아니다.
  - 있으면 건수와 sha 를 반드시 보고한다. 말은 「fail 기록이 남아 있다」까지만 한다.
  - 뒤 커밋에서 고쳤는지는 스크립트가 모른다. 「고쳐지지 않았다」고 적지 않는다.
  - 이 기록을 스스로 pass 로 바꾸지 않는다. 지적 위치는 `git notes --ref=<NOTES> show <sha>` 로 본다. 거기 없으면 `--ref=<TRACKING>` 으로 본다.
- `belowThreshold` 는 리뷰 기록이 없지만 임계 미만이라 거른 커밋 수다. 1 이상이면 범위 줄에 적는다.
- 대상이 0건이면 「사후리뷰 대상 없음(범위: …)」을 보고하고 끝낸다. 이번에 남긴 기록이 없으니 올리기도 묻지 않는다.
  - `belowThreshold` 가 1 이상이면 그 줄 뒤에 ` · 임계 미만이라 거름 <N>건` 을 붙인다.
  - `failed` 가 1건 이상이면 다음 줄에 「fail 기록이 남아 있다 <N>건: <sha>, …」를 적는다.
  - Step 2 의 받기가 실패했으면(`couldn't find remote ref` 제외) 그 줄 뒤에 ` · 원격 리뷰 기록 받기: 실패(<사유>)` 를 붙인다.

## Step 4: 대상이 많으면 먼저 묻는다

대상이 `review.batchAsk` 건을 넘으면 리뷰 전에 묻는다. `batchAsk` 가 `null` 이면 묻지 않고 모두 리뷰한다.

1. 응답 본문에 목록 표를 먼저 낸다. 질문 창에는 표가 보이지 않는다.

   | sha | 크기 | 넘은 쪽 | 파일·줄 | 제목 |
   | - | - | - | - | - |
   | `1a2b3c4d5` | over | lines 180 > 100 | 2 · 180 | … |

2. 그 뒤에 묻는다.

```text
header: 사후리뷰 대상범위
리뷰 안 된 커밋이 <N>건입니다(기준 <batchAsk>건). 커밋마다 리뷰어 1~3개가 붙습니다(갈래마다 하나). critical·major 지적에는 반박자가 하나씩 더 붙습니다[(커밋당 최대 <refuterCap>명)]. 모두 리뷰할까요?
근거: unreviewed — 범위 <range> · 크기 <over N건 · all M건>
```

- `[ … ]` 는 `refuterCap` 이 `null` 이 아닐 때만 붙인다.

| 관찰 | 권장 |
| - | - |
| 대상이 모두 `over` 다(임계를 넘은 커밋만 골랐다) | **모두 리뷰** — 권장 이유: 크기로 이미 거른 목록이다 |
| `all`·`unknown` 이 섞였다(크기로 거르지 않았다) | 권장 없음 — 크기로 거르지 않은 목록이라 어디까지 볼지 근거가 없다. 직접 골라 주세요 |

- 선택지 — 바뀌는 것
  - **모두 리뷰** — 목록 전부를 리뷰하고 기록한다.
  - **골라서 리뷰** — 사용자가 고른 sha 만 리뷰한다. 나머지는 기록이 없어 다음 실행에 다시 나온다.
  - **이번엔 안 함** — 아무것도 기록하지 않고 끝낸다.
- 권장이 있으면 그 선택지를 첫째에 두고 라벨 끝에 「(권장)」을 붙인다. 설명 첫 줄은 「권장 이유: …」다.
- 권장이 없으면 질문 끝에 「권장 없음 — … 직접 골라 주세요」를 붙이고 어느 선택지에도 「(권장)」을 붙이지 않는다.

## Step 5: 커밋마다 갈래를 골라 리뷰 맡기기

### 갈래 고르기 — 스크립트가 정한다

리뷰는 세 갈래다. 갈래 A 는 늘 돈다. B·C 는 `lanes` 가 켤 때만 돈다.

| 갈래 | 보는 것 | 리뷰어 |
| - | - | - |
| A 정확성 | 정확성 결함 · 계약 깨짐 · 상시 점검 ⓐ~ⓓ | `harness-kit:change-verifier`(「커밋 리뷰 모드」) |
| B 보안 | 주입 · 인증·인가 · 비밀값 · 개인정보 노출 | `harness-kit:security-reviewer` |
| C 성능 | N+1 · 반복 안 질의·IO · 상한 없는 조회 · 반복 안 정렬 | `harness-kit:performance-reviewer` |

```bash
node "<RP>" lanes <sha> --json; echo "[exit=$?]"
```

- 출력은 `{ source, lanes, reasons: { B, C }, skipped }` 다. 이유 하나는 `{ file, line, kind, pattern, text }` 다.
- 켜는 기준은 바뀐 경로의 낱말과 추가 줄(인가 검사는 지운 줄도)의 패턴이다. 이름이 바뀐 파일은 옛 경로도 본다(`old-path:<낱말>`). 문서·시험·잠금 파일과 문서 폴더(`doc/` · `docs/`)의 `.sql` 은 보지 않는다. 패턴 목록은 스크립트 `LANE_RULES` 가 SSOT 다.
- 종료 2 면 그 커밋은 A·B·C 를 모두 부른다. 결과 요약에 「lanes 실패 — 모두」를 적는다.
- 갈래를 손으로 더하거나 빼지 않는다. 늘 같은 diff 에 같은 갈래가 돌아야 기록을 비교할 수 있다.

### 부르기

커밋끼리, 갈래끼리 서로 기대지 않는다. 모든 커밋의 모든 갈래를 **한 메시지에서 병렬로** 부른다.

호출 프롬프트에는 **아래만** 담는다.

- 갈래 이름과 대상 sha
- 그 커밋 항목의 `grade` 와 `rules` 원문. B·C 에는 그 갈래의 `reasons` 도 담는다(어디부터 볼지)
- 리뷰 대상은 그 커밋의 diff 하나다. 에이전트가 직접 `git show --format=%H <sha>` 로 읽는다(메시지 없이 diff 만).
- 결과는 change-verifier 「커밋 리뷰 모드」 규칙 7 의 꼴로 낸다.

> 🔴 **커밋 제목·메시지·작업 경위를 넘기지 않는다.**
> 이유: 작성 맥락을 받은 리뷰어는 diff 를 의도대로 읽는다. 그러면 작성자가 놓친 곳을 같이 놓친다. save 「diff 리뷰 게이트」와 같은 이유다.

### 합치기 — 커밋마다

1. 켠 갈래가 모두 summary 줄을 돌려줬는지 본다. 하나라도 없으면(오류·중단·꼴 어긋남) 그 커밋은 **기록하지 않는다.** 결과 표에 「기록 실패(갈래 <X> 결과 없음)」로 남긴다. 나머지 갈래 결과로 pass 를 기록하지 않는다.
2. 발견 줄을 모은다. 같은 `파일:행` 은 하나로 합친다.
   - 높은 심각도 쪽 줄을 남긴다. 같으면 신뢰도 「높음」 쪽을 남긴다.
   - 갈래 표시는 합친다(`[A·B]`).
   - `조치:` 줄은 남긴 줄의 것을 쓴다. 남긴 줄에 없으면 버린 줄의 것을 쓴다.
3. 심각도 순으로 정렬한다.
4. summary 를 합친 목록으로 다시 센다(`critical <C> · major <M> · minor <m> — <가장 심각한 것>`). walkthrough 는 갈래 A 의 것을 쓴다.

### 검증 — critical·major 지적마다 반박자 하나

합친 목록에 `critical`·`major` 줄이 있으면 그 줄마다 `harness-kit:review-refuter` 를 하나씩 붙인다. 없으면 이 단계를 건너뛴다.

`refuterCap`(Step 1)이 `null` 이 아니면 커밋마다 반박자를 그 수까지만 붙인다. `null` 이면 이 상한 절차가 없다(키가 없을 때도 `null` 이다). 모든 `critical`·`major` 줄에 붙인다.

1. 커밋 하나의 `critical`·`major` 줄을 아래 순서로 세운다.
   1. 심각도 — `critical` 다음 `major`
   2. 같은 심각도 안에서는 갈래 표시에 `B` 가 든 줄 먼저
   3. 그다음은 합친 목록의 순서
2. 앞에서 `refuterCap` 줄을 고른다. 고른 줄에만 반박자를 붙인다.
3. 고르지 않은 줄은 반박 없이 원래 값으로 둔다. 판정에 그대로 센다. 상세층에 `반박 생략` 을 붙인다.
4. 고르지 않은 줄의 수가 그 커밋의 「반박 생략 N건」이다.

- 모든 커밋의 반박자를 **한 메시지에서 병렬로** 부른다.
- 호출 프롬프트에는 **sha 와 지적 줄 하나만** 담는다. 지적 줄은 합친 줄 그대로다(갈래 표시 포함). 결과는 반박자 규칙 5 의 꼴로 낸다.

> 🔴 **리뷰어의 walkthrough · 다른 발견 · 추론 · `조치:` 줄 · 커밋 메시지를 넘기지 않는다.**
> 이유: 리뷰어 추론을 받은 반박자는 그 추론을 따라 읽는다. 그러면 틀린 지적을 같이 맞다고 본다.

반박자 결과를 지적 줄에 반영한다.

| 반박자 결과 | 반영 |
| - | - |
| `틀림` | 「주의 필요」 · summary · 판정에서 뺀다. 상세층에는 `반박됨` 을 붙여 남긴다 |
| `맞음` · 심각도 `<새 값>` | 새 심각도를 쓴다. 상세층에 원래 값을 `(원래 <값>)` 으로 붙인다 |
| `맞음` · 심각도 `유지` | 그대로 둔다 |
| `불확실` | 원래 심각도를 둔다. 신뢰도를 「확인 필요」로 바꾼다 |
| 기원 `기존 <파일:행>` | 지적 줄에 `기존: <파일:행>` 이 없으면 붙인다 |
| 결과 없음(오류 · 중단 · 꼴 어긋남) | 원래 값을 둔다. 상세층에 `검증 못 함` 을 붙인다. 그 커밋을 기록 실패로 만들지 않는다 |

- 반영한 뒤 심각도 순으로 다시 정렬하고 summary 를 다시 센다. `반박됨` 줄은 세지 않는다.
- 판정(Step 6)과 note `Summary` 는 이 검증 뒤 값으로 한다. major 에서 minor 로 내려간 줄은 note 의 minor 위치에 들어간다.

## Step 6: 결과 기록

합친 목록(검증 뒤 값)으로 판정한다. `critical` 또는 `major` 가 1건 이상이면 `fail` 이다(「확인 필요」 포함). `minor` 만이거나 「없음」이면 `pass` 다.

```bash
node "<RP>" note <sha> pass --summary "<요약>"; echo "[exit=$?]"
node "<RP>" note <sha> fail --summary "<요약>"; echo "[exit=$?]"
```

- 기록 꼴은 아래다. 같은 커밋에 다시 쓰면 바꾼다. 앞 기록은 notes ref 이력에 남는다.

  ```text
  Review: pass
  Reviewed-At: 2026-10-29T03:12:45.120Z
  Reviewer: review-pending
  Summary: 발견 없음
  ```

- 요약은 한 줄이다. 아래 순서로 잇는다.
  - 합친 summary 문구를 맨 앞에 쓴다. `note` 는 맨 앞 집계로 verdict 를 대조한다.
  - critical·major 가 있으면 ` · critical <파일:행>, <파일:행>` · ` · major <파일:행>, <파일:행>` 을 붙인다. 하나도 줄이지 않는다.
    - 이유: fail 커밋은 다음 목록에서 빠진다. 위치가 없으면 막아야 할 곳을 다시 찾지 못한다.
  - minor 가 있으면 verdict 와 관계없이 ` · minor <파일:행>, <파일:행>` 을 붙인다. `번짐 의심` 이면 위치 뒤에 `(번짐 의심)` 을 붙인다. 6건 이상이면 앞 5건과 `외 <N>건` 만 적는다.
  - 반박자가 `틀림` 으로 뺀 지적마다 ` · 반박됨 <파일:행>(<반박 근거 한 줄>)` 을 붙인다. 근거에는 반박자가 댄 `파일:행` 을 하나 이상 넣는다.
  - 그 커밋의 「반박 생략 N건」(Step 5 「검증」)이 1 이상이면 맨 끝에 ` · 반박 생략 <N>건` 을 붙인다. 0 이면 붙이지 않는다.
  - 셸이 해석하는 `"` · `$` · 백틱은 빼고 적는다.

  ```text
  Summary: critical 0 · major 0 · minor 2 — 금액 0.005 에서 반올림이 한 자리 짧다 · minor src/order/round.js:30(번짐 의심), src/order/format.js:12
  Summary: critical 1 · major 1 · minor 0 — 요청 값 id 가 SQL 문자열에 그대로 붙는다 · critical src/user/find.js:10 · major src/order/key.js:7 · 반박됨 src/order/cache.js:3(src/order/cache.js:9 가 만료된 값을 먼저 지운다)
  ```

- **pass 여도 minor 는 버리지 않는다.** note `Summary` 에 위치가 남아 `git notes --ref=<NOTES> show <sha>` 로 다시 찾는다.
- **fail 도 「리뷰한 커밋」이다.** 기록이 남으면 다음 목록에서 빠진다.
  - 그래서 fail 은 반드시 결과 요약의 「주의 필요」에 보인다.
  - 고칠지는 사용자가 정한다.
- `pass` 인데 요약 집계의 critical·major 가 1건 이상이면 `note` 가 쓰지 않고 종료 2 다. verdict 와 집계 가운데 틀린 쪽을 합친 목록으로 바로잡는다. 그 뒤 한 번 다시 부른다.
- 그 밖에 `note` 가 종료 2 면 그 커밋은 결과 표에 「기록 실패」로 남긴다. 다음 커밋으로 간다.

## 결과 요약 — 두 층

요약층을 먼저 낸다. 사용자는 요약층만 읽고 다음 할 일을 정한다. 상세층은 그 아래에 둔다. 두 층을 채운 모습은 아래 「렌더 예시」다.

### 요약층 — 결정용

맨 위에 「한눈 요약」을 둔다. 줄 순서는 바꾸지 않는다.

```text
## 한눈 요약
판정: <통과 | 고칠 것 있음 | 확인 필요>
🔴 critical <C> · 🟠 major <M> · 🟡 minor <m>   (검증 통과 <p>/<q>)
범위: 커밋 <n>건 (<range>[ — <rangeNote>])[ · 임계 미만이라 거름 <N>건]
[fail 기록이 남아 있다 <N>건: <sha>, … — 뒤 커밋에서 고쳤는지는 확인하지 않았다]
[원격 기록 받기 실패: <사유> — 다른 PC 가 리뷰한 커밋이 목록에 다시 나올 수 있다]
다음 액션
- 머지 전 반드시: <…>
- 나중에: <…>
```

- 판정은 아래 순서로 처음 맞는 것이다.
  1. fail 이 1건 이상이면 「고칠 것 있음」
  2. 기록 실패 · 건너뜀이 1건 이상이면 「확인 필요」
  3. 그 밖이면 「통과」
- 심각도 줄은 검증 뒤 값이다. `반박됨` 줄은 세지 않는다.
- 검증 통과 `<p>/<q>` 는 Step 5 「검증」의 반박자 결과다. `<q>` 는 붙인 반박자 수다. `<p>` 는 그 가운데 `맞음` 수다(심각도 조정 포함). 반박자를 부르지 않았으면 괄호를 「(검증 건너뜀)」으로 적는다.
  - 반박 생략이 모든 커밋을 합쳐 1건 이상이면 괄호 안 끝에 ` · 반박 생략 <s>` 를 붙인다. 예: `(검증 통과 4/5 · 반박 생략 2)`
- 범위의 `<n>` 은 Step 3 의 대상 커밋 수다(pass · fail · 기록 실패 · 건너뜀의 합). `rangeNote` 가 있으면 ` — ` 뒤에 적는다.
- 「fail 기록이 남아 있다」 줄은 Step 3 의 `failed` 가 1건 이상일 때만 둔다. 이번 실행의 fail 은 넣지 않는다. 판정은 바꾸지 않는다.
- 「원격 기록 받기 실패」 줄은 Step 2 의 받기가 실패했을 때만 둔다.
  - `couldn't find remote ref` 는 실패로 세지 않는다. 처음 쓰는 레포라 받을 기록이 없다.
  - 판정은 바꾸지 않는다.
- 다음 액션
  - 「머지 전 반드시」: 주의 필요의 `critical`·`major` 줄마다 고칠 곳(새 커밋, `/harness-kit:save`)을 적는다. 기록 실패 · 건너뜀 커밋은 다시 리뷰할 것으로 적는다. 없으면 「없음」이다.
  - 「나중에」: 주의 필요의 `번짐 의심` minor 마다 확인할 것. 없으면 줄을 두지 않는다.
  - 한 줄에 여러 건이면 ` · ` 로 잇는다. 커밋마다 묶는다.

한눈 요약 아래에 나머지를 둔다.

```text
원격 리뷰 기록 받기: 성공 | 실패(<사유>) | 원격 없음 — 건너뜀
커밋 결과: pass <a> · fail <b> · 기록 실패 <c> · 건너뜀 <d>
돈 갈래: A <N>건 · B <x>건(<sha> — <파일:행> <패턴>) · C <y>건
검증: 반박자 <q>명 — 맞음 <p>(심각도 조정 <k>) · 틀림 <r> · 불확실 <u> · 검증 못 함 <v>[ · 반박 생략 <s>(상한 <refuterCap>)]

주의 필요 <K>건
| sha | 갈래 | 심각도 | 위치 | 결함 | 신뢰도 · 번짐 |
| - | - | - | - | - | - |
```

- 돈 갈래 줄은 갈래마다 돈 커밋 수다. B·C 는 괄호에 켠 이유를 커밋마다 하나씩 적는다(`lanes` 의 첫 이유). lanes 실패로 모두 돈 커밋은 「lanes 실패 — 모두」로 적는다.
- 검증 줄은 반박자 결과 수다. 반박자를 부르지 않았으면 「검증: critical·major 없음 — 건너뜀」으로 적는다.
  - `[ … ]` 는 반박 생략이 1건 이상일 때만 붙인다.
- 주의 필요는 검증 뒤 값의 `critical`·`major` 전부와 `번짐 의심` minor 다. `반박됨` 줄은 넣지 않는다. 심각도 순으로 적는다. 0건이면 「주의 필요 없음」 한 줄만 적는다.
- 잘된 점 · 총평은 적지 않는다.

### 상세층 — 커밋별

```text
| sha | 크기 | verdict | 요약 |
| - | - | - | - |

<sha> — 갈래 <A·B> · walkthrough: <한 줄>
- [<갈래>] <파일>:<행> · <심각도>[(원래 <값>)] · <결함> · 신뢰도 <…>[ · 번짐: <무엇> | · 번짐 의심][ · 반박됨(근거 …) | · 검증 못 함 | · 반박 생략]
  TL;DR: <한 문장>
  → Fix: <구체 조치> | 미정 — <이유> | 불필요 — 반박됨
```

- sha 는 앞 9자리다. 크기 칸은 Step 3 의 `grade` 다. 심각도가 아니다.
- 커밋마다 돈 갈래 · walkthrough 한 줄과 합친 발견 전부(minor 포함)를 심각도 순으로 적는다.
- 검증 결과도 그 줄에 적는다. `반박됨` 은 반박자 근거를 괄호에 적는다. 심각도를 바꿨으면 `(원래 <값>)`, 반박자 결과가 없었으면 `검증 못 함` 을 붙인다. 상한 때문에 반박자를 붙이지 않았으면 `반박 생략` 을 붙인다.
- 지적마다 아래에 두 줄을 둔다.
  - `TL;DR:` 그 지적이 무엇을 깨는지 한 문장이다. 지적 줄의 결함 · 번짐 · 기존 칸에서만 쓴다. 새 사실을 더하지 않는다. `반박됨` 줄은 반박 근거를 한 문장으로 적는다.
  - `→ Fix:` 리뷰어의 `조치:` 줄(change-verifier 「커밋 리뷰 모드」 규칙 7)을 옮긴다. 조치 줄이 없으면 `미정 — <이유>` 다(예: `미정 — 리뷰어가 조치를 내지 않음`). 조치를 지어내지 않는다. `반박됨` 줄은 `불필요 — 반박됨` 이다.
- 기록 실패 · 사용자가 건너뛴 커밋도 verdict 칸에 그렇게 적어 표에 남긴다.
- nit 는 두지 않는다. 심각도는 셋뿐이다.
- 두 층을 낸 뒤에만 Step 7 질문을 낸다.

### 렌더 예시

가상 커밋 2건이다. 1a2b3c4d5 는 fail, 6e7f8a9b0 은 pass 다. critical·major 지적 4건에 반박자 4명이 붙었다. cache.js:3 은 반박됐고 format.js:12 는 major 에서 minor 로 내려갔다.

```text
## 한눈 요약
판정: 고칠 것 있음
🔴 critical 1 · 🟠 major 1 · 🟡 minor 2   (검증 통과 3/4)
범위: 커밋 2건 (HEAD --not origin/main)
다음 액션
- 머지 전 반드시: 1a2b3c4d5 의 find.js:10 · key.js:7 을 새 커밋으로 고친다(/harness-kit:save)
- 나중에: 6e7f8a9b0 의 round.js:30 이 데이터 쓰기에 닿는지 확인한다. 닿으면 major 로 보고 고친다

원격 리뷰 기록 받기: 성공
커밋 결과: pass 1 · fail 1 · 기록 실패 0 · 건너뜀 0
돈 갈래: A 2건 · B 1건(1a2b3c4d5 — src/user/find.js:10 sql-concat) · C 0건
검증: 반박자 4명 — 맞음 3(심각도 조정 1) · 틀림 1 · 불확실 0 · 검증 못 함 0

주의 필요 3건
| sha | 갈래 | 심각도 | 위치 | 결함 | 신뢰도 · 번짐 |
| - | - | - | - | - | - |
| 1a2b3c4d5 | B | critical | src/user/find.js:10 | 요청 값 id 가 SQL 문자열에 그대로 붙는다 | 높음 |
| 1a2b3c4d5 | A | major | src/order/key.js:7 | 빈 값이면 null 을 돌려준다 | 높음 · 번짐: 캐시 키 |
| 6e7f8a9b0 | A | minor | src/order/round.js:30 | 금액 0.005 에서 반올림이 한 자리 짧다 | 확인 필요 · 번짐 의심 |

| sha | 크기 | verdict | 요약 |
| - | - | - | - |
| 1a2b3c4d5 | over | fail | critical 1 · major 1 · minor 0 — 요청 값 id 가 SQL 문자열에 그대로 붙는다 |
| 6e7f8a9b0 | all | pass | critical 0 · major 0 · minor 2 — 금액 0.005 에서 반올림이 한 자리 짧다 |

1a2b3c4d5 — 갈래 A·B · walkthrough: 사용자 조회에 정렬 인자를 더한다
- [B] src/user/find.js:10 · critical · 요청 값 id 가 SQL 문자열에 그대로 붙는다 · 신뢰도 높음
  TL;DR: 요청자가 id 값으로 임의의 SQL 을 실행할 수 있다.
  → Fix: find.js:10 에서 id 를 문자열에 붙이지 않고 바인딩 인자로 넘긴다
- [A] src/order/key.js:7 · major · 빈 값이면 null 을 돌려준다 · 신뢰도 높음 · 번짐: 캐시 키 — buildKey 를 3곳이 부른다
  TL;DR: 빈 값이면 캐시 키가 null 이 되어, 이 키를 쓰는 3곳이 함께 틀린다.
  → Fix: key.js:7 에서 빈 값이면 null 대신 오류를 던진다
- [A] src/order/cache.js:3 · major · 만료 시각을 보지 않고 값을 돌려준다 · 반박됨(근거 src/order/cache.js:9, src/order/load.js:21)
  TL;DR: 반박됨 — cache.js:9 가 만료된 값을 먼저 지운다.
  → Fix: 불필요 — 반박됨
6e7f8a9b0 — 갈래 A · walkthrough: 주문 금액 표시에 통화 형식을 더한다
- [A] src/order/round.js:30 · minor · 금액 0.005 에서 반올림이 한 자리 짧다 · 신뢰도 확인 필요 · 번짐 의심
  TL;DR: 경계 금액의 반올림이 틀리고, 이 값이 어디까지 번지는지는 아직 확인하지 못했다.
  → Fix: round.js:30 에서 반올림 전에 금액을 정수 단위(센트)로 바꾼다
- [A] src/order/format.js:12 · minor(원래 major) · 통화 코드가 없으면 빈 문자열을 돌려준다 · 신뢰도 높음
  TL;DR: 통화 코드가 없는 금액은 빈 문자열로 표시된다.
  → Fix: 미정 — 리뷰어가 조치를 내지 않음
```

## Step 7: 리뷰 기록 올리기 — 묻고 나서

이번 실행에서 `note` 를 하나라도 남겼으면 아래 「올리기 절차」를 따른다. 묻지 않고 올리지 않는다.

- `review.remote` 가 `null` 이면 이 단계는 없다.
- `/harness-kit:save` Step 4 도 이 절차를 따른다. 리뷰 기록 올리기 절차의 SSOT 는 이 절이다.
- `<REMOTE>` · `<NOTES>` · `<TRACKING>` 은 Step 1 의 값이다(`review.remote` · `refs.notes` · `refs.tracking`).

> 🔴 **`--force`·`+<NOTES>` 로 밀어 넣지 않는다.**
> 이유: notes ref 는 팀 공용이다. 강제로 올리면 다른 사람이 남긴 리뷰 기록이 지워진다.

### 올리기 절차

notes ref 는 git common dir 에 있다. 같은 레포의 모든 워크트리가 한 ref 를 쓴다.
그래서 올리면 다른 워크트리 · 다른 세션이 남긴 기록도 함께 올라간다. 3 에서 올라갈 목록을 먼저 보인다.

1. 원격 기록을 받아 둔 기록 ref 로 받는다. Step 2 와 같은 명령이다.

   ```bash
   git fetch <REMOTE> "+<NOTES>:<TRACKING>"; echo "[exit=$?]"
   ```

   - `couldn't find remote ref` 면 원격 기록이 없다. 2 의 `rev-list` 를 건너뛴다.
     - 3 에서 원격 목록은 빈 파일로 둔다. `<TRACKING>` 을 읽지 않는다.
     - 이유: 예전 받기로 남은 `<TRACKING>` 이 있으면 목록이 적게 보인다.
   - 다른 이유로 실패하면 멈추고 보고한다. 낡은 사본으로 2 · 3 을 판정하지 않는다.

2. 이 PC 의 기록 ref 가 있는지 먼저 본다.

   ```bash
   git rev-parse --verify -q "<NOTES>"; echo "[exit=$?]"
   ```

   - 종료코드가 `0` 이 아니면 이 PC 의 기록이 없다. 묻지 않고 끝낸다.

   다음으로 이 PC 의 기록이 원격 기록을 포함하는지 본다(fast-forward 가능 여부).

   ```bash
   git rev-list --count "<NOTES>..<TRACKING>"; echo "[exit=$?]"
   ```

   - `0` 이면 fast-forward 로 올라간다. 3 으로 간다.
   - `0` 보다 크면 원격에만 있는 기록이 있다. 아래 「거절됐을 때」로 합친다.
     - 합치기는 묻기 전에 한다. 이 PC 의 `<NOTES>` 만 바뀌고 원격은 그대로다.
     - `-s ours` 라 양쪽 기록이 모두 남는다. 지워지는 기록은 없다.
     - 합쳤다는 사실을 3 의 질문 근거 줄에 적는다.

3. 올라갈 기록 목록을 보이고 올릴지 묻는다.

   ```bash
   T="${TMPDIR:-/tmp}"
   git notes --ref=<NOTES> list > "$T/rp-push-local.raw"; echo "[exit=$?]"
   git notes --ref=<TRACKING> list > "$T/rp-push-remote.raw"; echo "[exit=$?]"
   # 1 이 couldn't find remote ref 였으면 위 줄 대신: : > "$T/rp-push-remote.raw"
   sort "$T/rp-push-local.raw" > "$T/rp-push-local.txt"
   sort "$T/rp-push-remote.raw" > "$T/rp-push-remote.txt"
   comm -23 "$T/rp-push-local.txt" "$T/rp-push-remote.txt" > "$T/rp-push-new.txt"; echo "[exit=$?]"
   while read -r _ c; do git log -1 --format='%h %s' "$c" 2>/dev/null || echo "$c"; done < "$T/rp-push-new.txt"
   ```

   - 원격에 없거나 내용이 다른 기록이 커밋마다 한 줄로 나온다.
   - 원격 기록이 없으면(1 의 갈래) 원격 목록은 빈 파일이다. 이 PC 의 기록이 모두 나온다.
   - 목록이 비면 올릴 것이 없다. 묻지 않고 끝낸다.
   - 목록이 있으면 아래 질문을 낸다. 목록을 질문 앞 응답 본문에 보인다.

   ```text
   header: 리뷰기록 공유
   리뷰 기록 <N>건(위 목록)을 원격(<REMOTE>)에 올려 다른 PC·팀원도 보게 할까요? 커밋은 바뀌지 않습니다. (git push <REMOTE> <NOTES>)
   근거: project.git.push = <값> · 이번 기록 pass <a>건 · fail <b>건 · 다른 실행이 남긴 기록 <c>건[ · 합침: 원격에만 있던 기록을 이 PC 기록에 합쳤다(-s ours · 양쪽 기록 유지 · 원격은 그대로)]
   ```

   - `<N>` 은 `rp-push-new.txt` 의 줄 수다.
   - `<a>` · `<b>` 는 이번 실행이 `note` 로 남긴 pass · fail 수다.
     - save 에서 들어오면 save Step 3 의 `note` 하나만 센다. 종료 0 이고 기록했으면 pass 1, 아니면 0 이다. fail 은 0 이다.
   - `<c>` = `<N>` − (이번 실행이 `note` 한 sha 가운데 목록에 있는 수)
   - `[ … ]` 는 2 에서 합쳤을 때만 붙인다.

   | 관찰 | 권장 |
   | - | - |
   | `project.git.push` 가 `'never'` | **올리지 않음** — 권장 이유: 레포 규칙이 push 를 금한다 |
   | 그 밖 | 권장 없음 — 리뷰 기록은 팀이 같이 보는 ref 라 올릴 시점은 사용자가 정한다. 직접 골라 주세요 |

   - 선택지 — 바뀌는 것
     - **올림** — 원격 `<NOTES>` 에 목록의 기록이 더해진다. 다른 PC 의 다음 실행에서 그 커밋이 빠진다.
     - **올리지 않음** — 기록은 이 PC 에만 있다. 잃는 것은 없다. 나중에 이 절차로 올린다.

4. 올린다.

   ```bash
   git push <REMOTE> "<NOTES>"; echo "[exit=$?]"
   ```

   - non-fast-forward 로 거절되면 아래 「거절됐을 때」로 간다.
   - 서버가 받지 않으면 아래 「서버가 받지 않을 때」로 간다.

5. 원격 값과 이 PC 의 값을 대조한다.

   ```bash
   git ls-remote <REMOTE> "<NOTES>"; echo "[exit=$?]"
   git rev-parse "<NOTES>"; echo "[exit=$?]"
   ```

   - 두 sha 가 같으면 올리기가 끝났다.
   - 다르면 멈추고 두 값을 보고한다.

### 거절됐을 때 — non-fast-forward (`rejected … fetch first` · `non-fast-forward`)

원격에 이 PC 가 아직 합치지 않은 기록이 있다는 뜻이다. 받아 둔 기록을 합친 뒤 **한 번만** 다시 올린다.
「올리기 절차」 2 에서 원격에만 있는 기록을 찾았을 때도 이 절차를 쓴다.
절차 2 에서 들어온 합치기는 재시도로 세지 않는다. push 거절 뒤 재시도는 1회다.

1. Step 2 의 받기를 다시 돌린다. 그 사이 원격이 또 바뀌었을 수 있다.
2. 양쪽에 다 있고 내용이 다른 커밋을 응답 본문에 보인다. 합치면 이 PC 쪽이 남는다.

   ```bash
   git notes --ref=<NOTES> list > "${TMPDIR:-/tmp}/rp-local.txt"
   git notes --ref=<TRACKING> list > "${TMPDIR:-/tmp}/rp-remote.txt"
   ```

   두 파일에서 둘째 칸(커밋 sha)이 같고 첫째 칸(기록 blob)이 다른 줄이 그 커밋이다.

3. 합친다.

   ```bash
   git notes --ref=<NOTES> merge -s ours "<TRACKING>"; echo "[exit=$?]"
   ```

4. 「올리기 절차」 3 부터 다시 한다(목록 → 묻기 → 올리기 → 대조).

- 전략은 **`ours`(이 PC 우선)** 다.
  - 이 PC 의 기록은 방금 리뷰한 결과다.
  - 한쪽에만 있는 기록은 전략과 관계없이 둘 다 남는다. 부딪히는 것은 같은 커밋을 양쪽에서 리뷰한 경우뿐이다.
- `union`·`cat_sort_uniq` 는 쓰지 않는다. 두 기록의 줄이 한 note 에 섞여, verdict 가 어느 쪽 것인지 알 수 없게 된다.
- 사용자가 원격 쪽을 남기길 원하면 `-s ours` 대신 `-s theirs` 로 합친다.
- `<TRACKING>` 은 지우지 않는다. `unreviewed` 가 계속 읽는 사본이고, 다음 받기가 고친다.
- 다시 올려도 거절되면 멈추고 보고한다. 세 번째로 시도하지 않는다.

### 서버가 받지 않을 때

호스팅 서버가 `refs/notes/*` push 를 받지 않을 수 있다.

- `remote rejected`·`deny`·권한 오류가 나면 그 메시지를 그대로 보고하고 멈춘다.
- 기록은 이 PC 에 남아 있다. 잃는 것은 없고 공유만 안 된다.
- 다른 ref 이름으로 바꿔 다시 밀지 않는다.

## 공유 설정 (1회, 선택)

일반 `git fetch`(IDE 자동 fetch 포함) 때 리뷰 기록도 같이 받으려면 fetch refspec 을 더한다.

```bash
git config --add remote.<REMOTE>.fetch "+<NOTES>:<TRACKING>"
```

- 받는 곳이 `<TRACKING>` 이라 강제 갱신이어도 **덮이는 것은 받아 둔 사본뿐이다.** 이 PC 의 기록 `<NOTES>` 는 건드리지 않는다.
- 🔴 받는 곳을 `<NOTES>` 로 적지 않는다. 그러면 강제 갱신이 올리지 않은 이 PC 의 기록을 덮는다.
- 이 refspec 과 notes ref 는 사용자 데이터다. `harness-uninstall` 은 지우지 않는다(보고에 지우는 명령만 적는다).

## 규칙

- 스크립트 출력도 빌드·테스트 출력처럼 파이프로 넘기지 않는다. 종료코드로 판정한다. `lanes` · `note` 도 같다.
