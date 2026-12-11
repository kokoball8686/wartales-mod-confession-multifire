# 고백(Confession) 다중 발동

[English](README.md) · **한국어**

야영(휴식) 1회에 고백이 여러 건 뜨고, 동료 물음표(?)를 차례로 처리할 수 있게 한다.

> ## ✅ 신버전(Wartales v1.0.49836)에서도 정상 작동합니다
>
> 게임 본체가 **v1.0.49836 (Knights of Fardensa)** 로 갱신되며 HashLink 바이트코드가 **v4 → v7** 로 올라가 함수 `findex` 가 전면 재배치되었습니다. 본 모드는 신버전에서 **5개 대상 함수를 다시 특정**해 편집 바이트를 재도출한 **v1.10.0** 으로 재제작되었습니다.
> (아래 §1~§3 과 과거 버전 이력(§7-1~§7-9)에 나오는 findex·op 번호는 **최초 작성 당시 구버전(v1.0.48274) 기준**입니다. 신버전 편집값은 **§4·§5·§6 및 §7-10** 에 기재합니다.)

## 설치 / 다운로드

1. 이 저장소의 **Releases** 에서 최신 `confession-multifire.zip` 을 내려받는다.
2. **WTMM**(Wartales Mod Manager)을 실행하고, WTMM 폴더의 `mods` 에 zip 을 넣는다(창에 드래그 앤 드롭도 가능).
3. 목록에서 이 모드를 체크하고 **변경 적용** 을 누른다.
4. 되돌리려면 WTMM에서 이 모드를 체크 해제한 뒤 **변경 적용** 을 누른다.

> 환경: **WTMM 런처** · **Wartales v1.0.49836** · 모드 패키지 `confession-multifire.zip` (v1.10.0, id `legbreaker.confession-multifire`)

---

> 대상 게임: **Wartales** (Shiro Games), v1.0.49836 (Knights of Fardensa) — 최초 작성은 v1.0.48274 (P2P)
> 수정 대상: `hlboot.dat`(HashLink 바이트코드) → `world.camp.CampFire.onAfterRest` (findex **18221**, 구 36622)
> ＋ **고백 자격 게이트 closure** (findex **56899**, 구 58656)
> ＋ `st.player.Confession.getPending`(**56885**) / `removePending`(**56887**) / `giveGains`(**56929**) (구 22577 / 22579 / 22588)
> 모드 파일: `mods_jackob\confession-multifire.zip`
> 작성일: 2026-11-27 (37차 — 고백 다중 발동 v1.6.0: **자격 게이트 완화**)
> 갱신일: 2026-11-28 (39차 — v1.7.0 C2(소비 측) 도입 → v1.8.0 무한루프 배포 → **v1.8.1 교정**, §7-4)
> 갱신일: 2026-11-28 (40차 — v1.8.1 **프리징 재발** → 진짜 원인 = 후방점프 OLabel 부재(HashLink JIT) → **v1.8.2 교정**, §7-5)
> 갱신일: 2026-11-29 (41차 — v1.8.2 인게임 검증: 다중고백 성공. 단 **느낌표(!)도 연쇄발동** → 게이트 완화를 **물음표(?) 전용**으로 좁힘 → **v1.9.0**, §7-6)
> 갱신일: 2026-11-29 (42차 — v1.9.0 save000→save001 인게임 검증: `?` 다중·`!` 단건 확인, 대기열 미적체. 장시간 휴식 후 `?` 정지 증상은 이번에 미재현, §7-7)
> 갱신일: 2026-12-01 (56차 — **v1.9.1:** 다중발동에서 '적용(giveGains)'은 `getLast`, '소비(validatePending)'는 `getPending` 을 조회해 2번째 이벤트부터 대상이 어긋나던 문제를, `giveGains` 의 대상 해석을 **`getPending` 으로 정합**(1바이트 치환). **인게임 1차 확인: 별 문제 없음**, §7-9)
> 갱신일: 2026-12-11 (92차 — **v1.10.0: 신버전(v1.0.49836, Knights of Fardensa) 대응 재제작.** HL v4→v7·함수 전면 재배치로 5개 대상 함수를 재특정하고 편집 바이트를 재도출. 동작은 v1.9.1 과 동일. **인게임 정상 작동 확인** — §7-10·§9)
> 관련 문서: 고백_다양성_조사.md · 작업일지.md §13-38(35차) / §13-39(36차) / §13-40(37차) / §13-42(39차) / §13-43(40차) / §13-44(41차) / §13-45(42차) / §13-60(56차) / §13-97·99·102(92차)

본 문서는 **"휴식 1회당 고백이 1건만 뜨는 것"** 을 **"여러 건이 대기열에 적재되어 차례로 발동"** 되도록
바꾸는 시도의 **설계·바이트 근거·검증** 을 기록한다.
이전 시도(v1.4.0)가 **세이브 로드 무한로딩** 을 유발해 폐기되었고, v1.5.0에서 **백지 재설계(C1)** 를 했으나
**휴식당 여전히 1건** 이었다(§3-1 진단). v1.6.0은 그 원인인 **자격 게이트(closure 56899)** 를 **완화**한다.
이후 v1.7.0은 대기열 **소비 측(C2: `getPending`/`removePending`)** 을 수정했고, v1.8.0 배포본에서 **프리징**
(로드 후 조작 불가·BGM만 지속)이 발생해 v1.8.1에서 교정했으나 **프리징이 재발**했다. 진짜 원인은 **후방점프 대상에
`OLabel`(루프 헤더)이 없어 HashLink JIT 의 루프 블록 확정(`seal_block_rec`)이 실패**한 것이었고, **v1.8.2에서 교정**했다(§7-4·§7-5).
이후 v1.9.0 에서 느낌표(`!`) 연쇄발동을 제외하고(§7-6), v1.9.1 에서 '적용 대상'·'소비 대상'을 정합했으며(§7-9),
**v1.10.0 에서 신버전(v1.0.49836, Knights of Fardensa) 대응**으로 재제작했다(§7-10).

---

## 0. 요약 (TL;DR)

| 항목 | 내용 |
|---|---|
| 목적 | 야영(휴식) 1회 후, 대기 중인 고백이 **여러 건 생성**되어 동료 물음표(?)를 **차례로** 처리 가능하게 |
| 바닐라 | `CampFire.onAfterRest` 가 휴식 1회당 `Confession.generate()` 를 **1회만** 호출 ＋ **자격 게이트(closure 56899, 구 58656)** 가 "최근 고백 후 2회 휴식" 쿨다운으로 같은 휴식 재발동을 차단 ＋ `getPending` 이 **logs 마지막 1건만** 반환 → 고백 최대 1건·연쇄 불가 |
| 수정 (C1) | 휴식 경로에서 `generate()` 호출을 **3회로 확장** (op958 뒤에 동일 호출 2회 삽입, 구 op930) → 최대 **3건** 적재 |
| 수정 (게이트) | 자격 게이트 op386 `OBool 7 0`(false) → **`ONot 7 1`(`!reg1`)** — `?`(일반형)는 `diff < 2`(같은 휴식)에서도 후보 통과, **`!`(개인퀘스트형)는 바닐라처럼 거부**(길이 불변 3바이트 치환). 구 op393 |
| 수정 (C2) | (v1.7.0+) `getPending` = logs **뒤에서부터 첫 `!played`** 반환 / `removePending` = 그 **원소를 제거**(맨끝 `pop` 아님) — op수·길이 불변. 휴식 1회 다건을 **연쇄 소비** (§7-4) |
| 수정 (v1.8.2) | 위 C2 루프의 **후방점프 대상을 `OLabel`(루프 헤더)로 재구성** — HashLink JIT 는 후방점프가 반드시 `OLabel` 을 향해야 함(바닐라 22,891개 전부 그러함). v1.8.1 프리징의 진짜 원인 교정 (§7-5) |
| 수정 (v1.9.0) | **느낌표(`!`) 연쇄발동 제외.** 게이트 쿨다운 판정은 `?`·`!`가 공유하므로 완화를 `?` 전용으로 좁힘 — reg1(=arg, `!`=true)로 분기 (§7-6) |
| 수정 (v1.9.1) | **'적용 대상'과 '소비 대상' 정합.** 다중발동에서 `validatePending`(소비)은 `getPending()`(뒤에서 첫 미소비)로, `giveGains`(적용)는 `getLast()`(맨 끝 고정)로 대상을 조회해 **2번째 이벤트부터 어긋났다** → `giveGains` 의 대상 해석을 **`getLast`(56883) → `getPending`(56885)** 로 1바이트 치환 (§7-9) |
| 수정 (v1.10.0) | **신버전(v1.0.49836, Knights of Fardensa) 대응 재제작.** HL v4→v7 로 함수 `findex` 가 전면 재배치되어 5개 대상 함수를 재특정하고 편집 바이트를 재도출했다. **수정 동작(의미)은 v1.9.1 과 완전 동일.** HL v7 헤더의 `file_size`(오프셋 4) 갱신 필요 — 미갱신 시 게임 미실행(§9·§7-10) |
| 손대지 않은 것 | `patchSaves()` · `validatePending()` · `generate()` 생성 로직 · `syncConf` 조회 — 계속 미접촉 |
| 방식 | WTMM **바이너리 델타** `JACKOBBD1` (COPY/ADD, **길이 변경 가능**) — `hlboot.dat` 1개 파일만 변경 |
| 파일 | `mods_jackob\confession-multifire.zip` (v1.10.0, `legbreaker.confession-multifire`) |
| 결과 | C1+게이트: 휴식 1회 고백 **2건** 적재 실증 (§7) · v1.8.2: 무프리징·다중고백 성공 · v1.9.0: `!` 단건 + `?` 다중 인게임 확인 (§7-7) · v1.9.1: 적용/소비 대상 정합 (§7-9) · **v1.10.0: 신버전 대응 재제작 — 인게임 정상 작동 확인 (2026-12-11) (§7-10)** |
| 롤백 | WTMM에서 모드 체크 해제 후 **변경 적용** (vanilla 복원) |

핵심 한 줄:
> 바닐라는 **"휴식 → generate 1회 → (생성됐으면) 카운터 기준선 리셋"** 구조에 더해,
> **자격 게이트가 "최근 고백 후 휴식 2회" 미만이면 후보를 0건으로 만든다** → 그래서 **호출을 늘려도 휴식당 1건**.
> 본 패치는 ① 휴식 경로의 **`generate` 호출을 3회로** 늘리고 ② 게이트의 **휴식 간격 쿨다운을 완화**한다.
> 여기에 v1.7.0이 ③ **소비 측(C2)** 을 더한다 — 바닐라 `getPending` 은 **logs 마지막 1건**만 보고,
> `validatePending` 은 그 1건을 `played=true` 로 **마킹만** 할 뿐 `pop` 하지 않으므로(§7-4),
> 다건 적재 시 2건째부터 **영구 접근 불가**가 된다. C2 는 **처음 `!played`** 원소를 찾아 반환·제거한다.
> `generate` 반복은 내부의 `hasLoggedDialog`(최근 6건 중복 차단) 덕분에 **서로 다른 고백**을 만든다.

---

## 1. 목적 / 배경

### 1-1. 왜 "다중 발동"인가

- 35차(§13-38)에서 **고백 다양성 저하 원인**을 규명했다. 고백은 **counter(누적 카운터) 기반**으로만 뜨고,
  `Confession_RestRange=[2,3]/0.5` 때문에 **마지막 고백 후 3번째 휴식마다 사실상 100%** 1건이 뜬다.
- 즉 **휴식 1회 = 고백 최대 1건** 이 바닐라 설계다. 자주 오르는 소수 카운터만 계속 뽑혀 "매번 보던 이벤트"가 반복된다.

### 1-2. 목표

- **휴식 1회에 여러 건**을 대기열에 적재하고, 동료 머리 위 `?` 를 **하나씩 처리하면 다음 고백이 이어지도록** 한다.
- 제약: **세이브 로드와 UI 경로를 절대 깨지 않는다.** (v1.4.0이 이 두 곳을 건드려 폐기됐다 — §2)

---

## 2. 이전 시도(v1.4.0) 실패 원인 — 참고

`confession-daily.zip`(v1.4.0)은 **JSON 고정길이 델타**(`JACKOB_BINARY_DELTA_V1`)로 만들어졌고,
**세이브 로드 무한로딩** 을 유발해 폐기됐다. 원인은 **불변식 파괴** 2가지다.

| # | v1.4.0이 한 일 | 왜 깨졌나 |
|---|---|---|
| ① | `generate` 를 **`while` 루프**로 감쌈 | pending **무한 적재** → 로그/상태 비대 |
| ② | `getPending` 을 **역순 유닛 루프로 재작성** | **매 프레임 UI가 부르는 최핫 경로** 를 건드림 → "재생 로그 = logs의 마지막" 전제 붕괴 → **desync** |

**바닐라 불변식(핵심)** — 이걸 지키는 것이 성공 조건이다.

- `getPending()` = `logs` **마지막 요소가 `!played`일 때만** 그 원소를 반환.
- `?` 마커는 **오직 그 한 유닛에게만** 붙는다(`UnitThumb.syncConf` → `getPending()` 직접 호출, findex 13783).
- `removePending()` = `logs.pop()` (**마지막 제거**).

> **백지 재설계 원칙**: `getPending` / `removePending` / `patchSaves` 는 **손대지 않는다.**
> 대신 **휴식 경로(저빈도)** 에서만 `generate` 호출을 늘린다.

---

## 3. 백지 재설계 — C1 / C2 / C3

| 구분 | 내용 | 위험 | 상태 |
|---|---|---|---|
| **C1** | 휴식 시 `generate()` **N회(상한) 호출** → pending 여러 개 적재 | 낮음 (**휴식 경로만**) | **v1.5.0에서 구현 / v1.6.0에서 유지** |
| C2 | `getPending`/`removePending` 를 **다건 소비**에 맞게 수정 → 휴식 1회 다건을 **연쇄 소비** | 중간 (조회/소비 경로 접촉) | **v1.7.0 구현 / v1.8.0 프리징 → v1.8.1 교정** (§7-4) |
| C3 | 클릭한 유닛의 pending을 마지막으로 재배치 후 재생 | 중간 | 미빌드 (선택) |

> **v1.6.0 추가 = 자격 게이트 완화.** C1은 `generate` **호출 횟수**를 늘릴 뿐,
> `generate` 내부의 **자격 게이트**가 "같은 휴식"에서 후보를 0건으로 만들면 소용이 없다(§3-1).
> 그래서 v1.6.0은 게이트를 함께 완화한다.

**"차례로 발동"에는 소비 측 수정(C2)이 필요하다 (v1.7.0 정정).**

- `generate` 3회 → `logs` 끝에 미재생 항목 최대 3건.
- `getPending()` 은 바닐라에서 **마지막** 1건만 검사 → 그 유닛에만 `?` 표시.
- 그런데 실제 소비 경로의 `validatePending()` 은 그 1건을 **`played=true` 로 마킹만** 하고 `pop` 하지 않는다.
  → 마킹 후에도 `logs` 마지막이 `played` 이므로 `getPending()` 이 **계속 null** → 2건째부터 영구 접근 불가.
- 그래서 v1.7.0 은 `getPending` = **뒤에서부터 첫 `!played`**, `removePending` = **그 원소 제거** 로 수정한다(§7-4).

### 3-1. 진단 — "호출을 늘려도 휴식당 1건" (v1.5.0 실측)

v1.5.0(C1: `generate` 3회)은 **호출 횟수를 늘렸는데도** 인게임에서 휴식당 1건이었다.

- **진단 패치**(`confession-multifire-diag-20x`)로 호출을 **20회**까지 늘려 재실측.
- 세이브 로그 대조(`save001` 로드 → 휴식 ≈10회 → `save002` 저장, `work/_diag_parse.py`):

| 세이브 | logs 수 | 신규 | 같은 restNumber 2건 이상 |
|---|---|---|---|
| save001 | 109 | — | — |
| save002 | 113 | 4건 (rest 229/231/234/237, **모두 x1**) | **0건** |

- **결론:** 호출 횟수와 무관하게 휴식당 1건 → **병목은 `generate` 내부의 자격 게이트**(closure 56899, 구 58656; `work/_conf49836_analysis.txt`).
- 기제: `getTriggerableEvents`(신버전 findex **56900**, 구 22583)가 게이트를 호출하고 **false면 후보 수집을 스킵** → `generate` op9~14에서 `length==0` → `null` 반환 → 생성 0건.
- 게이트의 `diff = 현재 restNumber − 최근 고백 restNumber` 가 `Confession_RestRange` lower(**2**) 미만이면 op386(구 393)에서 즉시 false →
  **1건 생성 직후 diff=0 → 이후 호출 전부 false** → 휴식당 1건 상한.

---

## 4. 대상 함수와 바이트 편집 근거

### 4-1. 대상

| 항목 | 값 |
|---|---|
| 함수 | `world.camp.CampFire.onAfterRest` |
| findex | **18221** (구 36622) |
| 형식 | `fun(1)->void`, `nregs=82`, `nops` **980 → 982** (구 952 → 954) |
| 호출처 | `generate`(신버전 findex **56904**, 구 22584)의 **유일한 호출처** |
| ＋ 게이트 함수 | 고백 자격 closure (Confession 내부), findex **56899** (구 58656) (`fun->bool`, `nops=422`, `work/_conf49836_analysis.txt`) |

### 4-2. 바닐라 시맨틱 (신버전 op958~979, 구 op930~951)

```
op958: reg80 = Confession.generate()          ; 휴식 경로 생성 호출 (1회)
op959: if (reg80 == null) goto op979          ; 생성 실패면 리셋 생략
op962: Progress.onConfession(reg25)           ; 전역 카운터 기준선 리셋
op964~978: for (u in units) Unit.onConfession(u)   ; op964 = OLabel(루프 헤더)
op979: ORet reg5
```

- **`generate` 반환값(reg80)의 null 여부** 가 "카운터 기준선을 리셋할지"를 가른다.

### 4-3. 편집 3곳 (바닐라 V → 패치 N)

| # | 위치(파일 오프셋) | 변경 |
|---|---|---|
| ① | nops 필드 `0x8C204B` (9,183,307) | `83 D4` (980) → **`83 D6` (982)** |
| ② | op958 끝 `0x8C2EBD` (A) | **14바이트 삽입** — `generate` 호출 2회 |
| ③ | debug+assigns 구간 `[0x8C2F03, 0x8C3105)` | debug **982 엔트리** 재인코딩 + assigns `≥ op959` **+2 보정** |

**② 삽입 바이트 (핵심):**

```
19 11 C0 00 DE 48 51   19 11 C0 00 DE 48 51      (14바이트)
```

- 원본 op958 의 인코딩은 `19 50 C0 00 DE 48 51` = `OCall1 dest=reg80, findex=56904, obj=reg81`.
- 삽입본은 **`19 11 C0 00 DE 48 51`** = `OCall1 **dest=reg17**, findex=56904, obj=reg81`.
  → **`obj`(reg81 = Confession 인스턴스)와 `findex`(56904)는 바닐라와 동일**, **목적지만 `reg80` → `reg17`** 로 바꾼 동일 호출.
- (구버전 대응값: 원본 `19 4E C0 00 58 38 4F`, 삽입 `19 11 C0 00 58 38 4F`, findex 22584 / obj reg79)

### 4-4. 편집 결과 (op 인덱스)

```
op958: OCall1 reg80 = generate()     ← 바닐라 원본 그대로 (1번째 호출)
op959: OCall1 reg17 = generate()     ← 삽입 (2번째 호출)
op960: OCall1 reg17 = generate()     ← 삽입 (3번째 호출)
op961: OJNull reg80 → op981          ← 바닐라 op959 그대로 (원본 reg80 을 검사)
...
```

- 삽입으로 뒤따르는 op 2개가 밀려 전방점프 대상이 `op979 → op981` 로 이동하고, 삽입 지점 **이전**에 있던 전방점프 1개(`op951 OJAlways`)의 오프셋만 **27 → 29** 로 재배치된다(빌드 로그 `relocated jumps: 1`).
- (구버전 대응값: `op930~933`, 원본 reg78, `OJNull → op951`)

### 4-5. 게이트 완화 (v1.6.0 → v1.9.0) — `op386 OBool 7 0 → ONot 7 1`(`!reg1`, `?` 전용) (구 op393)

자격 게이트 closure(**findex 56899**, `fun(enum, bool)->bool`, `nregs=62`, `nops=422`, `work/_conf49836_gate.txt`)의 판정 꼬리.
게이트는 **같은 함수가 `arg`(=reg1, 2번째 인자 `bool`)로 두 경로를 가른다** — arg=true = **goal(`!`, 개인퀘스트형)** 수집, arg=false = **일반(`?`)** 수집. 이하 판정 꼬리(op378~421)는 **두 경로가 공유**한다.

```
op378~384  global 25080/25081 로 상·하한 선택(arg 로 분기), + nbRefusedGoals 보정
op385      OJSGte 10 22 2     ; diff(reg10) >= lower(reg22) 이면 통과(=op388)
op386      ONot 7 1           ; ★ reg7 = !reg1  →  arg==true(!)면 false, arg==false(?)면 true
op387      ORet 7
op388~412  확률 = (base + (100-base)*(diff-lower)/(upper-lower))/100
op416      OCall0 → 랜덤
op417      OJNotLt 53 60 2    ; prob >= rand → true(op420)
op418      OBool 7 0 / op419 ORet 7   ; (확률 실패 → false) ← 미변경
op420      OBool 7 1 / op421 ORet 7   ; true
```

- **v1.6.0~v1.8.2 = `OBool 7 1`**(reg7 항상 true). `!`·`?`가 같은 early-return 을 쓰므로 **둘 다** 열려 `!`까지 연쇄발동됐다(§7-6).
- **v1.9.0 = `ONot 7 1`**(reg7 = `!reg1`). 쿨다운 미충족(diff<lower) 시:
  - `arg==true`(**`!`**) → reg7=`false` = **바닐라와 동일하게 거부**(개인퀘스트형은 휴식당 1건 제한 유지)
  - `arg==false`(**`?`**) → reg7=`true` = **쿨다운 무시**(다중발동 유지)
- 효과: `diff < 2`(같은 휴식 포함)에서도 **`?` 후보만 통과** → `generate` 가 후보를 얻어 **다건 생성** 가능. `!`는 완화 대상에서 **제외**.
- **길이 불변(3바이트 치환)** → 점프 오프셋·debug·assigns **무영향**. op418(확률 실패 경로)는 **false 그대로** 유지.
- 편집 위치: 파일 오프셋 **`0x11C61D7`** 3바이트 `03 07 00`(OBool 7 0) → `15 07 01`(ONot 7 1). (구버전 대응: `0x1017FC1`, op393)
- reg1 안전성: 게이트 본문 **전 구간에서 reg1 은 기록되지 않는 읽기전용 인자**(두 도구로 확인).

> 트레이드오프: `diff < 2` 에서 `?`는 **확률 판정 없이 즉시 통과**한다(휴식 연속 발동 허용). 상한은 여전히
> `generate` 호출 횟수(C1: 3회)와 내부 `hasLoggedDialog`(최근 6건 중복 차단)가 담당한다.

### 4-6. C2b (v1.9.1) — `giveGains` 적용 대상 해석을 `getPending` 으로 정합

다중발동에서 `logs=[A,B,C]` 가 쌓였을 때 **소비(consumer)** 와 **적용(applier)** 이 서로 다른 원소를 대상으로 삼는 불일치를 없앤다.

| 동작 | 함수 | 대상 해석 |
|---|---|---|
| 소비(마킹) | `validatePending`(**56888**) → `getPending`(**56885**) | `getPending()` = logs **뒤에서 첫 `!played`** |
| 적용(효과) | `giveGains`(**56929**) | 바닐라는 `getLast()`(**56883**) = logs **맨 끝 고정** ← **어긋남의 원인** |

- 즉 2번째 이벤트부터 **"효과는 C 에, 소비 마킹은 B 에"** 적용된다. 바닐라(휴식당 1건)에서는 `getPending==getLast` 라 문제가 없다(C2 도입 이후 생김).
- `giveGains` 의 target 해석 경로(op41)가 `getLast(56883)` 를 호출한다:

```
op41  OCall1 25 56883 26      ; reg25 = st.player.Confession.getLast()
op43  OJNull 25 27 -> op71    ; null 이면 choices[?].target fallback
op45  OField 23 25 2          ; ... = reg25.target
```
- 편집: findex operand **4바이트 중 마지막 1바이트**만 치환 — `enc_index(56883)`=`C0 00 DE 33`, `enc_index(56885)`=`C0 00 DE 35`.
  - 파일 오프셋 **`0x11C9BD4`** 1바이트 `33` → **`35`** (**길이 보존**). (구버전 대응: `enc_index(22575)`=`C0 00 58 2F`/`enc_index(22577)`=`C0 00 58 31`, 오프셋 `0x101B5FA`)
- 효과: `giveGains` 의 적용 대상이 `validatePending` 의 소비 대상과 **항상 동일**해진다. 바닐라 휴식당 1건에서는 `getPending==getLast` 이므로 **동작 완전 불변**.
- 검증: 빌드측에서 `giveGains` 는 op41 만 바뀌고(`p2`=56885) 나머지 op/debug/assigns 전부 불변임을 assert. 프로브(`work/_dump_givegains.py`)로 치환 지점·길이보존 확정.

---

## 5. 안전 근거 (왜 깨지지 않는가)

### 5-1. 삽입 호출이 `reg80` 을 덮지 않는다

- 바닐라 op958 은 결과를 **reg80** 에 넣고, op959(`OJNull reg80`)가 **그 값의 null 여부** 로 분기한다.
- 삽입한 두 호출은 **reg17** 에 결과를 넣는다 → **reg80 불변** → `if(reg80 == null)` 시맨틱 **완전 보존**.
- **reg17 안전성(실측)**: reg17 은 이 함수에서 **임시 스크래치** 로만 쓰인다. 마지막 사용은 **op934~935**(`OGetArray`→`OUnsafeCast`),
  다음 사용은 **op973~974**(`OGetArray`→`OUnsafeCast`). 삽입 지점(op958~op959 사이)에서 **reg17 은 완전히 dead** → 덮어써도 무해.
  (`f['ops']` 에서 p1/p2/p3 == 17 인 op 전수 확인: op935 다음이 op973)
  (구버전 대응: reg78 / op930 / op931 / op907 다음이 op945)

### 5-2. 반복 호출이 **서로 다른** 고백을 만든다 (중복 방지 내장)

`generate`(**56904**, 구 22584) → `tryCreateConfession`(**56909**, 구 22586) 의 후보 선택 루프(`Confession.hx:436~440`, 구 413~418):

```
pickWeight 로 1개 추출 → 배열에서 remove → hasLoggedDialog(confId) 이면 skip
```

- `hasLoggedDialog`(findex **56890**, 구 22582, `Confession.hx:197~201`, 구 179~183)는 **`this.logs` 최근 `Confession_DialogLockCount`(=6)건** 안에
  같은 `confID` 가 있는지 검사한다.
- 1번째 `generate` 가 만든 고백은 즉시 `logs.push`(generate **op229~231**, 구 op242~244) 되므로,
  **2·3번째 호출은 그 고백을 후보에서 배제**하고 **다른 고백**을 뽑는다.
- → 호출 3회 = **서로 다른 고백 최대 3건** (후보가 부족하면 그만큼 적게). `while` 같은 무한 루프가 아니다.

### 5-3. 소비/리셋 로직 (소비 측만 C2 로 변경 — §7-4)

- `logs` 적재 순서·`onConfession` 리셋 경로는 **바닐라 그대로**. 소비 측(`getPending`/`removePending`)만 C2(v1.7.0+)에서 **길이 불변**으로 재작성했다(§7-4).
- `generate` 는 호출당 **0 또는 1건**(op132/op224 → op228 null-check, 구 op142/op237 → op241) → **유한**.
- 따라서 v1.4.0의 ① pending 무한 적재, ② 최핫 경로 재작성 **둘 다 발생하지 않는다.**

> ⚠ 남은 리스크: `onConfession`(전역 리셋)은 **첫 호출 결과(reg80, 구 reg78) 기준으로 1회만** 실행된다.
> 3건이 모두 소비되기 전에 다음 휴식이 오면 카운터 기준선이 이미 리셋된 상태로 굴러갈 수 있다(설계상 의도된 트레이드오프).
> **인게임 검증 항목**(§7)으로 확인한다.

---

## 6. 패키징 / 검증

### 6-1. JACKOBBD1 바이너리 델타

- WTMM은 **2종 델타**를 지원한다: JSON(고정길이, `JACKOB_BINARY_DELTA_V1`) / **바이너리(길이변경, `JACKOBBD1`)**.
- 본 패치는 **길이 변경**이 필요하므로 `JACKOBBD1` 을 사용한다. 규격(GitHub `BinaryDelta.V030.cs` 정본):

```
magic        "JACKOBBD1"                 (9 bytes)
expectedSha  baseline SHA-256            (32 bytes)
resultingSha 결과 SHA-256                 (32 bytes)
originalSize u64 LE
resultingSize u64 LE
segmentCount u32 LE
segment*     kind=0 COPY [u64 offset, u32 length]  (offset monotonic)
             kind=1 ADD  [u32 length, literal bytes]
```

- 본 델타: **21 세그먼트** (COPY/ADD 교차), `1,237 bytes`.

### 6-2. 검증 (4중)

**빌드측 (`work/_conf49836_build.py`)**

| 검증 | 내용 | 결과 |
|---|---|---|
| VERIFY-1 | 새 파일 재파싱 무결성 — 게이트 op386=`ONot 7 1`, onAfterRest `nops=982`, ops(958~961)/regs/debug/assigns 정확, **나머지 함수 전부 불변** | OK |
| VERIFY-2 | V/N 바이트 diff 가 **정확히 편집 구간에만** 존재 (nops 필드 + 게이트 1바이트 + 재배치 점프 + 삽입/debug/assigns) | OK |
| VERIFY-3 | 런처 모델(COPY/ADD) 재조립 == N | OK |
| VERIFY-3b | 런처의 edit 분해 + `MergeBinaryEdits` + `ApplyBaselineEdits` 재현 == N | OK |

**빌드 출력 (v1.10.0)**

```
vanilla: nfunctions=62548  ints[:10]=[1, 16, 255, 8, 24, 0, 28, 9, 10, 65536]
gate edit: op386 @ file 0x11C61D7  OBool 7 0 -> ONot 7 1  (!reg1)
gate func=56899 vs onAfterRest func=18221
getPending patch: func=56885 @ file [0x11C55EC,0x11C5637) len=75
removePending patch: func=56887 @ file [0x11C56E4,0x11C570E) len=42
giveGains: func=56929 op41 @ file 0x11C9BD4  getLast(56883) -> getPending(56885) (1 byte)
assigns: n=49 [9187258,9187589) len=331
relocated jumps: 1
  op951  OJAlways  off 27 -> 29  (op979 -> op981)
new_debug len=478 (old=183)
assigns shifted: 2  new len: 331
len(V)=21730075  len(N)=21730384  delta=309  file_size 21730075->21730384
VERIFY-1 OK / VERIFY-2 OK (128 allowed bytes)
jbd len: 1237  segments: 21
VERIFY-3 OK / VERIFY-3b OK
sha256(V) = 6316fe3d03b938dd75b8e05f235862bc198ee9dba030806143f1eb6073a4a7be
sha256(N) = 8d8014a21d7e2a4a70f82fd5afc3efb885a8ec9eed5985b6927052605994acfd
```

| 항목 | 값 |
|---|---|
| `len(V)` → `len(N)` | `21,730,075` → `21,730,384` (**+309**) |
| `sha256(V)` | `6316FE3D03B938DD75B8E05F235862BC198EE9DBA030806143F1EB6073A4A7BE` |
| `sha256(N)` | `8D8014A21D7E2A4A70F82FD5AFC3EFB885A8EC9EED5985B6927052605994ACFD` |
| ZIP 크기 | `3,753 bytes` |

### 6-3. 모드 (WTMM v1.10.0)

| 항목 | 값 |
|---|---|
| 파일 | `mods_jackob\confession-multifire.zip` |
| manifest `id` | `legbreaker.confession-multifire` |
| manifest `name` | **고백_다중발동** |
| manifest `version` | `1.10.0` |
| patch | `patches/hlboot.jbd` (JACKOBBD1) |
| zip 엔트리 | `manifest.json`, `patches/hlboot.jbd`, `README.txt` |

> 명칭 4종 통일 규칙 준수: **ZIP명 = 설명서명 = `manifest.name` = README 제목**.

---

## 7. 인게임 검증 (성공 — 다중 발동 실증)

설치: WTMM에서 `confession-multifire.zip`(v1.6.0) 을 활성화하고,
**진단 패치(`confession-multifire-diag-20x`)와 v1.4.0 `confession-daily` 은 체크 해제한 뒤 변경 적용**한다.

### 7-1. 실측 (save002 → 휴식 1회 → save003)

`work/_v16_parse.py` 로 두 세이브의 `st.player.ConfessionLogData` 를 대조했다.

```
save002 logs = 113   rest 4..237
save003 logs = 115   rest 4..239
=== save003 신규 고백 로그 : 2건 ===
  rest=239   played=False unit=170  ConfessionGoalRecruitPrisoner
  rest=239   played=True  unit=612  ConfessionGoalTrainingDummy
=== 신규 로그 restNumber별 건수 ===
  rest=239   x2  ['ConfessionGoalTrainingDummy', 'ConfessionGoalRecruitPrisoner']  <== 다중!
```

| 항목 | 바닐라/진단(20회) | v1.6.0 |
|---|---|---|
| 휴식 1회당 신규 고백 | **1건** (§3-1) | **2건** |
| 같은 휴식(rest=239)에서 2건 이상 | **0건** | **2건** (서로 다른 이벤트 ID) |
| 세이브 로드 | — | **정상** (무한로딩 없음) |

→ 동일 휴식(rest **239**)에서 **서로 다른 두 고백**(`ConfessionGoalTrainingDummy` / `ConfessionGoalRecruitPrisoner`)이
동시 적재됨 = **게이트 완화 + C1(3회 호출) 의 목표 달성**. 두 ID 모두 부트 데이터 `_Data.$ConfessionsKind_Impl`
에 실재하는 정식 이벤트(§3-1·작업일지 §13-40 근거).

### 7-2. 확인 항목

| # | 확인 항목 | 결과 |
|---|---|---|
| 1 | **세이브 로드 정상** (무한로딩 없음) | **OK** |
| 2 | **휴식 → 다건 생성** (게이트 완화 목표) | **OK** — 1회 휴식에 2건 |
| 3 | **연쇄 발동** (`?` 처리 후 다음 동료 `?`, 최대 3건) | 후속 확인 |
| 4 | **중복 없음** (같은 고백 연속 없음) | 후속 확인 |
| 5 | **일반 휴식·전투·이동** 회귀 없음 | 후속 확인 |
| 6 | **과다 발동 없음** (연속 휴식이어도 휴식당 3건 상한) | 후속 확인 |

> 진단 실측은 §3-1 참조. 상세 경과는 작업일지 §13-40 에 기록.
>
> **부기 — "왜 3건이 아니라 2건인가" (미확정 가설, 조사 종료):** 게이트(closure 58656) 내부 `op304-322` 는
> `보유 goal(personal quest) 수 ≥ PersonalQuest_MaxSameTime(=2)` 이면 즉시 false 를 반환한다(Goals 분기 전용). Goal 계열 고백은
> `gains.goal`(= personal quest)을 부여하므로 2건 생성 시점에 상한(2)에 도달해 **3번째 호출이 차단**되는 것으로 **추정**된다.
> 단 `gains.goal` 부여 시점(생성 시 vs 선택 시)은 미확정 → **정적 근거만 확보, 인게임 확정은 미실시**(작업일지 §13-41).
> 모드는 이미 정상 작동하므로 추적 종료.

### 7-3. "날조 아님" 규명 (요청 대응)

사용자 우려 — *"없는 고백을 억지로 만드는 게 아닌가?"* — 에 대한 근거:

1. **패치는 두 곳만 변경** — `onAfterRest` 호출수(1→3) + 게이트 `op393` **1바이트**(`00`→`01`).
2. **생성 로직은 바닐라 불변** — `generate`(22584) / `getTriggerableEvents`(22583) 코드 **미접촉**.
3. **후보는 게임 데이터에서만 도출** — `getTriggerableEvents` 는 매 호출마다
   `global.confessions.all`(발동조건 closure 참) + `global.counter.all`(`count − lastConfession ≥ threshold`)를
   순회해 **"지금 발동 가능한"** 이벤트만 후보로 모은다(§3-1). 조건 미충족이면 후보 0 → `generate` 는 `null`.
4. **실재 이벤트만 발동** — 두 ID 모두 `_Data.$ConfessionsKind_Impl` 에 정의된 정식 이벤트.

→ 본 패치는 **"조건이 충족됐지만 쿨다운(휴식 2회)에 묶여 있던 실제 이벤트를 같은 휴식에서 풀어 배달"** 하는 것.
없는 고백을 생성하지 않는다. 부작용은 서사 **템포 가속**(연속 휴식 시 발동 간격 단축)뿐.

### 7-4. v1.7.0(C2) 도입 → v1.8.0 무한루프 배포 → **v1.8.1 교정**

§3 의 "C1만으로도 차례로 발동" 가정은 **틀렸다.** 실제 소비 경로를 확인하니 연쇄가 성립하지 않았다.

**왜 C2가 필요했나 (v1.7.0)**

- 바닐라 소비 불변식: `getPending`(findex 22577) = `logs` **마지막 원소가 `!played`일 때만** 반환.
  `validatePending`(22580) = 그 1건을 **`played=true` 로 마킹만** 함(`pop` 없음).
- 휴식 1회로 `logs=[A,B,C]` 적재 → **C 만** `?` 로 뜨고, C 소비 시 C 를 `played` 로 남김 → 이후 `getPending` 이 **계속 null**
  → **A·B 영구 접근 불가** = 연쇄 실패(세이브 실측: 휴식당 3건 적재, 1건만 `played`).
- 수정:
  - `getPending` = `logs` 를 **뒤에서부터** 스캔해 **첫 `!played`** 반환 (op수 25 / 75바이트 **불변**).
  - `removePending`(22579) = 맨끝 `pop` 대신 `getPending()` 이 반환한 **그 원소를 제거** (`ArrayObj.remove`, op수 11 / 40바이트 **불변**).
  - 바닐라(휴식당 1건)에서는 마지막만 `!played` → 즉시 그 1건 반환 = **동작 완전 불변**.

**v1.8.0 배포본의 프리징 (버그)**

- 증상(사용자 보고): `save000.dat` 로드 → **게임 화면 진입은 되나 조작 불가**, **BGM은 계속 재생**.
- 원인(바이트 판정): 배포 ZIP(`confession-multifire.zip`, manifest v1.8.0)의 델타 **result SHA = `9f510c6a…`** =
  `getPending` 후방스캔 루프의 **루프 상수 인덱스가 뒤바뀐** 빌드.
- 기제: `OInt p1 p2` 의 **p2 는 리터럴이 아니라 상수테이블 `c.ints` 인덱스**다(실측 `c.ints[:8] = [1, 0, 28, 9, …]` → `ints[0]=1`, `ints[1]=0`).
  손으로 `0x80,0x01`(= 인덱스 1 → 값 0) 을 "값 1" 자리에 넣은 결과, 루프마다 `reg3=0` 이 되어
  `op14 'reg1 = reg1 − reg3'` 가 **i 를 감소시키지 못함 → 무한루프**.
- 왜 프리징인가: `getPending` 은 **매 프레임 UI(`UnitThumb.syncConf`, findex 13783)** 가 호출하는 **최핫 경로** →
  무한루프 시 **메인 스레드 고착**(조작 불가) ＋ BGM 은 별도 스트리밍이라 **지속** = 보고와 정확히 일치.

**v1.8.1 교정**

- 원인은 "C2 기능" 자체가 아니라 **"손으로 쓴 상수 인덱스 인코딩 실수"** 였다.
- `_v17_build.py` 의 GETP_BYTES 를 정상 인덱스로 교정(`op3/op13 = 인덱스 1`(값1), `op5/op15 = 인덱스 0`(값0))하고,
  빌드 검증부에 `c.ints[ops[i]["p2"]]` **값 assert** 를 추가해 재발을 막았다.
- 재빌드 결과: `sha256(N) = b3412353…` (= v1.7.0 과 **동일 바이트**), ZIP `confession-multifire.zip` **v1.8.1** (3219 bytes).
- 배포본 result SHA 판정표:

| ZIP | manifest ver | 델타 result SHA | 판정 |
|---|---|---|---|
| `confession-multifire.zip`(구) | 1.8.0 | `9f510c6a…` | **무한루프(프리징)** — 폐기 |
| `confession-multifire.zip`(현) | **1.8.1** | **`b3412353…`** | **정상 C2** |
| `confession-multifire-diag-c2off.zip` | 1.7.0-C2off | `65d671c2…` | 정상 (C2 미적용 = v1.6.0 바이트) |

- 상태: **v1.8.1 인게임 무프리징·연쇄 `?` 검증은 사용자 확인 대기**(작업일지 §13-42).

### 7-5. v1.8.1 **프리징 재발** → 진짜 원인 = 후방점프 OLabel 부재 → **v1.8.2 교정**

§7-4의 v1.8.1(상수 인덱스 교정본, `b3412353…`)을 배포했으나 **동일한 프리징이 재발**했다(로드 후 조작 불가·BGM 지속).
정적 분석(§7-4)상 C2 두 함수는 종료가 보장되고 `save000` 에서 inert 인데도 프리징이 나는 **모순** → 로직이 아니라 **바이트 수준 불변식**을 재점검했다.

**결정적 단서 — 후방점프는 반드시 `OLabel` 을 향한다**

- HashLink 는 **JIT 전용**(VM 에 인터프리터 없음)이며, 루프 블록은 **오직 `case OLabel:` 에서만** `split_block` + `prepare_loop_block` 으로 생성된다.
- 후방점프(backward jump)는 그 `OLabel`(루프 헤더)을 향해야 JIT 의 `seal_block_rec` 가 블록을 확정할 수 있다.
- 실측: **바닐라 전 59,299 함수의 후방점프 22,891개가 예외 없이 `OLabel` 을 향한다.**

| 빌드 | 후방점프 | → `OLabel` | → 비라벨 |
|---|---|---|---|
| 바닐라 | 22,891 | 22,891 | 0 |
| v17 (v1.8.1) | 22,892 | 22,891 | **1** — `getPending op16 OJAlways -11 → op6(OJSLt)` |
| v18 (v1.8.2) | 22,892 | **22,892** | **0** |

- v1.8.1 의 `getPending` 후방스캔 루프는 `op16 OJAlways` 가 **`OLabel` 이 아닌 `op6(OJSLt)`** 을 향했다 — **전체 바이트코드에서 유일한 위반**.
- 기제: 루프 헤더(op6)에 `OLabel` 이 없어 JIT 가 루프 블록을 만들지 못하고 `seal_block_rec` 가 실패 →
  `jit_assert()`(= `hl_jit_error(...); hl_debug_break(); exit(-1);`, NDEBUG 무관 **항상 활성**) → **메인 스레드 고착** = 프리징.
- §7-4의 "상수 인덱스 뒤바뀜"은 v1.8.0 의 **별개 결함**이었다. v1.8.1 은 그 결함은 고쳤으나 **이 OLabel 불변식 위반이 남아** 여전히 프리징했다.

**교정 (v1.8.2)**

- 루프 헤더 `op6` 에 `OLabel` 을 두고, `op17 OJAlways -12 → op6(OLabel)` 로 후방점프하도록 재구성. **op수 25 / 75바이트 유지.**
- 빌더 `_v17_build.py` 에 `assert ops[6]=="OLabel"` 를 넣어 재발을 차단.
- 재빌드 결과: `sha256(N) = 16bd652f…`, ZIP `confession-multifire.zip` **v1.8.2**.
- 검증(`work\_now_bjump_v18.py`): v18 의 후방점프 **22,892개 전부 → `OLabel`**(비라벨 0), `getPending ops[6]=OLabel`.
- 배포본 result SHA 판정표(§7-4 표 갱신):

| ZIP | manifest ver | 델타 result SHA | 판정 |
|---|---|---|---|
| `confession-multifire.zip`(구) | 1.8.0 | `9f510c6a…` | 무한루프(프리징) — 폐기 |
| `confession-multifire.zip`(v1.8.1) | 1.8.1 | `b3412353…` | C2 정상이나 **후방점프 OLabel 위반 → 프리징** — 폐기 |
| `confession-multifire.zip`(v1.8.2) | 1.8.2 | `16bd652f…` | OLabel 불변식 복구(C2 + 루프 헤더 OLabel) |
| `confession-multifire.zip`(현) | **1.9.0** | **`185daab6…`** | **`!` 바닐라 1건 + `?` 다중발동** |
| `confession-multifire-diag-c2off.zip` | 1.7.0-C2off | `65d671c2…` | 정상 (C2 미적용 = v1.6.0 바이트) |

- 상태: v1.8.2는 이전 버전이며, 현재 v1.9.0의 `!` 단건·`?` 다중 동작은 §7-7에서 인게임 확인했다.

### 7-6. v1.9.0 — 느낌표(`!`) 연쇄발동 제외

v1.8.2 배포본을 사용자가 직접 플레이한 결과 **다중고백(물음표 `?`)은 성공**했으나,
같은 패치가 **캠프의 느낌표(`!`) 이벤트도 연쇄발동**시키는 부작용이 확인됐다.

**느낌표(`!`) 이벤트의 정체 — 개인퀘스트형 고백**

- 캠프 동료 머리 위 아이콘은 두 종류다. 고백 정의(`$ConfessionsKind_Impl`)의 **`group == 1` 이면 느낌표(`!`)**, 아니면 물음표(`?`).
- 판정 함수 = **`isGoalConfession`(findex 22615, `Confession.hx:231`)** — `group == 1` 여부.
- `!` 는 `Confession.giveGains` → **`GoalManager.add(..., GoalSource.PersonalQuest)`** 로 등록 = **동료별 개인퀘스트(미니퀘스트)** 성격. 만료 `PersonalQuest_RestRange=[5,15]`, 동시 보유 상한 **`PersonalQuest_MaxSameTime=2`**.
- 그래서 `!` 는 **동료당 1건**이어야 한다. 다중발동으로 한 동료가 `!` 를 2건 받으면 **동시에 수행할 퀘스트가 2개**가 되어 문제가 된다(사용자 보고).

**근본 원인 — `?` 와 `!` 가 게이트 쿨다운 판정을 공유**

- §4-5 처럼 게이트 꼬리(op385~428)는 **arg(=reg1)와 무관하게 공유**된다. `!` 후보는 arg=true 경로(op41~135)에서만 수집되지만, **쿨다운 거부(op392~394)는 두 경로가 같은 명령**을 쓴다.
- v1.6.0~v1.8.2 는 op393 을 `OBool 7 1`(reg7 항상 true)로 두었으므로 **`!`·`?` 가 함께 완화**됐다.

**수정 (v1.9.0)**

- op393 을 **`ONot reg7,reg1`** 로 교체(파일 `0x1017FC1`, `03 07 00`→`15 07 01`, **3→3바이트 길이 보존**).
  - `arg==true`(`!`) → reg7=`false` = **바닐라와 동일**(휴식당 1건 제한 유지)
  - `arg==false`(`?`) → reg7=`true` = **쿨다운 무시**(다중발동 유지)
- reg1 은 게이트 본문 어디에서도 **기록되지 않는 읽기전용 인자**(두 도구로 전수 확인) → 안전.

**검증 (두 도구 교차확인)**

- `tools\hlb.py`(disasm): `393 ONot 7 1`
- `tools\hlbc\hlbc.exe`(`fn 58656`): `Confession.hx:242 393: Not reg7 = !reg1` / `394: Ret reg7`
- 빌드측 4중 검증(VERIFY-1/2/3/3b) 통과.

| 항목 | 값 |
|---|---|
| 빌더 | `work\_v19_build.py` (VER=1.9.0) |
| `sha256(N)` | `185DAAB6C95F3B5169A983747E4C9690196595759FF921479A00813CE69F5BAF` |
| jbd | `1,094 bytes`, 17 세그먼트 |
| ZIP | `mods_jackob\confession-multifire.zip` (3,755 bytes) |

**후속 확인 필요 — 이전 장시간 휴식 테스트에서 관측한 `?` 정지 증상**

- 사용자의 정정: “15회 이상이면 발생”이라는 임계 조건을 보고한 것이 아니다. 이전 테스트에서 **대략 15회 정도로 많이 휴식했을 때** 초반에는 나오던 `?`가 이후 더 이상 나오지 않는 증상을 관측했다는 뜻이다. 정확한 발생 시점이나 재현 조건은 미확정.
- 이번 v1.9.0 테스트에서는 약 12회 휴식 동안 `?`가 계속 발동해 같은 증상이 **재현되지 않았다**. 따라서 이전 증상이 해결됐다고 확정하지 않으며, “15회 임계 버그”라고 표현하지 않는다.
- 가능한 원인 가설(미검증): `hasLoggedDialog`(최근 6건 중복 차단)로 후보가 소진되거나 누적 카운터 기준선이 어긋나는 경우. 이번 비재현 결과를 포함해 추후 관찰한다.

### 7-7. v1.9.0 인게임 세이브 검증 및 후속 관찰

사용자가 `save000.dat`을 불러온 뒤 여러 번 휴식하고 저장한 `save001.dat`을 대조했다.

**발동 동작**

| 항목 | save000 | save001 |
|---|---:|---:|
| 휴식 번호 범위 | 4..228 | 4..240 |
| 고백 이력 수 | 109 | 118 |
| `!` 이력 | 24 | 27 |
| `?` 이력 | 85 | 91 |
| rest당 `!` 최대 | 1 | 1 |
| rest당 `?` 최대 | 1 | 2 |

- 휴식 번호가 228에서 240으로 진행되는 동안 신규 고백 9건이 기록됨: `?` 6건, `!` 3건.
- 신규 `?`는 rest 229와 240에서 각각 2건씩 발동. `!`는 rest 229, 235, 240에서 각각 1건으로, 같은 rest의 `!` 다중발동은 없었다.
- 신규 로그는 모두 `played=True`. `getPending`이 확인하는 `st.player.Confession.logs`에 `played=False` 항목은 양쪽 세이브 모두 0건이고, 별도 `log` 필드도 `[]`였다. 따라서 **처리 대기 고백 적체는 확인되지 않았다**.
- 이력 생성량은 직전 12개 rest 번호(217..228)의 5건에서 이번 구간의 9건으로 늘었다. 이벤트 조건과 후보가 다른 단일 비교라 패치의 인과 효과로 단정할 수 없지만, **총 생성/저장 이력은 더 많아질 수 있음**을 기록한다. `logs` 이력 수와 미처리 대기열은 서로 다른 지표다.
- 이전 장시간 휴식 테스트의 `?` 정지 증상은 이번 약 12회 테스트에서 재현되지 않았다. 이는 해결 확정이 아니며 15회 같은 발생 임계값도 아니다.

**상태**: v1.9.0의 `!` 단건 유지와 `?` 다중발동 확인 완료. 처리 대기열 적체는 없음. 과거 `?` 정지 증상은 이번에 미재현이며 계속 관찰한다.

### 7-8. save002 추가 대조 — 생성 이력과 처리 대기열 구분

사용자가 `ConfessionGoalCannibalRest` 퀘스트를 완료한 뒤 저장한 `save002.dat`을 `save001.dat`과 비교했다.

| 항목 | save001 | save002 |
|---|---:|---:|
| 휴식 번호 범위 | 4..240 | 4..241 |
| 고백 이력 수 | 118 | 120 |
| `!` 이력 | 27 | 27 |
| `?` 이력 | 91 | 93 |
| `played=False` | 0 | 0 |
| 별도 현재 `log` 필드 | `[]` | `[]` |

- 두 세이브의 안정적인 `(restNumber, confID)` 조합을 대조한 결과, save002의 신규 기록은 rest 241의 `ConfessionRandomFriend`, `ConfessionRawFood` 두 건뿐이며 둘 다 `?`다. `!` 신규 기록은 없다.
- save002의 같은 휴식 내 이력은 rest 229와 240에 각 3건, rest 241에 2건까지 확인되며, 전체 120건이 `played=True`다. 따라서 이 세이브 시점의 미처리 고백은 0건이다.
- `hlbc`와 `hlb.py`로 v1.9.0 바이트코드를 교차 확인했다. `onAfterRest`는 `generate()`를 총 3회 호출하며(954 ops), 게이트는 `ONot 7 1`로 `?`만 쿨다운 예외 처리한다. `getPending()`은 로그 끝에서부터 `played=False`를 찾고, `removePending()`은 해당 항목을 제거한다. 패치본 SHA-256은 `185DAAB6C95F3B5169A983747E4C9690196595759FF921479A00813CE69F5BAF`다.
- 그러므로 전체 이력(`logs`) 숫자가 118에서 120으로 늘어난 것은 휴식 1회에서 새 고백 2건이 기록된 결과이며, 처리되지 않은 대기열이 늘어난 증거는 아니다. 생성 횟수를 늘리면 총 기록은 더 빨리 증가할 수 있고, 이 샘플에서는 생성분이 모두 처리됐다.
- 이 결과는 저장 시점의 대기열 상태만 입증한다. 생성되지 않은 적격 후보의 수나 장기간 평균 적체율까지 추정하지 않는다. save000~save002에는 모두 `cdbModified` 태그가 있어 순정 환경의 증거로 일반화하지 않는다.

**판정**: 관측된 save002에서 대기 고백은 0건이며, 패치가 이력 건수를 늘린 것은 의도한 다중 발동에 따른 정상 결과다. 이번 비교에서는 대기열이 더 쌓이는 부작용이나 `!` 다중발동이 나타나지 않았다.

### 7-9. v1.9.1 — `giveGains` 적용 대상 정합 (C2b)

**문제 제기(사용자 가설 → 구조적으로 확정)**

> "고백을 다중으로 늘리는 데만 집중해서, 늘어난 이벤트가 나중에 미치는 영향(뒷처리)을 안 한 게 아닐까?"

정확했다. **적용(효과)** 과 **소비(마킹)** 가 **서로 다른 getter** 로 대상을 조회한다는 사실을 설치본(LIVE)에서 실측:

| 경로 | 함수 | 대상 조회 |
|---|---|---|
| 소비(마킹) | `validatePending`(22580) | `getPending()`(22577) = logs **뒤에서 첫 `!played`** |
| 적용(효과) | `giveGains`(22588) op41 | `getLast()`(22575) = logs **맨 끝 고정** |

- `logs=[A,B,C]`: 1번째(C)는 `getLast==getPending==C` 로 일치하나, **2번째(B)는 `getLast=C` 인데 `getPending=B` → 어긋남**.
- 이 불일치는 바닐라(`getPending==getLast`)에 없다. **C2 도입(v1.7.0) 이후 생긴** 것.

**"서로 같게 조회"하는 3방향 비교 (결정 근거)**

| 방향 | 내용 | 평가 |
|---|---|---|
| (가) 소비를 `getLast` 에 맞춤 | `validatePending` 이 `getLast` 로 마킹 | ❌ 최악 — 미소비 건 영구 접근 불가(미아) 재발 |
| **(나) 적용을 `getPending` 에 맞춤** | `giveGains` 의 target 해석을 `getPending` 으로 | ✅ **채택** — 1바이트 치환, 바닐라 동작 불변 |
| (다) 다이얼로그 보유 엔트리 직접 전달 | 양쪽에 명시 인자 전달 | ✅ 정확하나 ❌ 패치 범위 큼(`validatePending` 이 `fun(1)` 인데 인자 무시 구조라 시그니처 수정 필요) |

**채택 (나)의 편집**

- `giveGains` func#55047 op41 (`getLast()` 호출) 의 findex operand 를 **22575 → 22577** 로 치환.
- `enc_index(22575)`=`C0 00 58 2F`, `enc_index(22577)`=`C0 00 58 31` → **마지막 1바이트만 상이** = **길이 보존**.
- 편집 위치: 파일 오프셋 **`0x101B5FA`** 1바이트 `2F` → `31`.

**검증 (정적)**

- 빌드측 4중 검증(VERIFY-1/2/3/3b) 통과. `giveGains` 는 **op41 만** 변경(`p2`=22577)되고 나머지 op/debug/assigns 전부 불변임을 assert.
- 프로브(`work/_probe_gg_target.py`): `giveGains` 내 `getLast`/`getPending` 참조가 **op41 뿐**임을 확인, 치환 지점·길이보존 확정.
- 바닐라(`CE218FEB…`)·v1.9.0 대비 giveGains 는 이 1바이트 외 불변.

| 항목 | 값 |
|---|---|
| 빌더 | `work\_v191_build.py` (VER=1.9.1) |
| `sha256(N)` | `EEDDA1344F5A25D0842C2F7F3D69258CE3872A3D4C3A79458A32D03957D9C817` |
| `len(V)` → `len(N)` | `19,250,939` → `19,251,240` (**+301**) |
| jbd | `1,113 bytes`, 19 세그먼트 |
| ZIP | `mods_jackob\confession-multifire.zip` (4,259 bytes) |

**상태**: 정적 검증 완료. 인게임 1차 확인 완료 — **별 문제 없음**(2026-12-01). 다중발동(`?` 2건 이상)/55차 "이벤트 미종료" 재현 시 재보고 대기.

### 7-10. v1.10.0 — 신버전(v1.0.49836, Knights of Fardensa) 대응 재제작

게임 본체가 **v1.0.49836** 로 갱신되며 HashLink 바이트코드가 **v4 → v7** 로 올라가 함수 `findex` 가 **전면 재배치**되었고, 각 함수 ops 뒤·debug 앞에 **per-function `lname`(UINDEX) 1바이트**가 추가되었다. 본 모드는 **5개 대상 함수를 다시 특정**해 편집 바이트를 재도출한 **v1.10.0** 으로 재제작했다. **수정 동작(의미)은 v1.9.1 과 완전 동일**하다.

**신버전 findex 매핑 (구 → 신)**

| 함수 | 구 findex | 신 findex |
|---|---|---|
| `CampFire.onAfterRest` | 36622 | **18221** |
| 고백 자격 게이트 closure | 58656 | **56899** |
| `Confession.getLast` | 22575 | **56883** |
| `Confession.getPending` | 22577 | **56885** |
| `Confession.removePending` | 22579 | **56887** |
| `Confession.validatePending` | 22580 | **56888** |
| `Confession.hasLoggedDialog` | 22582 | **56890** |
| `Confession.getTriggerableEvents` | 22583 | **56900** |
| `Confession.generate` | 22584 | **56904** |
| `Confession.tryCreateConfession` | 22586 | **56909** |
| `Confession.giveGains` | 22588 | **56929** |

**바닐라 값 변화 (구 → 신)**

| 항목 | 구버전 | 신버전 |
|---|---|---|
| `ints[:10]` | `[1, 0, 28, 9, …]` (값1=idx0 / 값0=idx1) | `[1, 16, 255, 8, 24, 0, 28, 9, 10, 65536]` (값1=**idx0** / 값0=**idx5**) |
| `onAfterRest` nops / nregs | 952 / 80 | 980 / 82 |
| 게이트 nops / nregs | 429 / 63 | 422 / 62 |
| 게이트 쿨다운 op | op393 | **op386** (시프트 −7) |
| 게이트 완화 파일오프셋 | `0x1017FC1` | **`0x11C61D7`** |
| `giveGains` 치환 파일오프셋 | `0x101B5FA` | **`0x11C9BD4`** |

**HL v7 함정 — 헤더 `file_size`(오프셋 4)**

- 신버전 `hlboot.dat` 는 HL **v7** 헤더다: `"HLB"(3) + version(1) + file_size(i32, 오프셋 4) + build_id(16)`.
- 삽입(+14바이트, 최종 net **+309**)으로 파일 길이가 늘면 **오프셋 4 의 `file_size` 를 반드시 갱신**해야 한다. **미갱신 시 게임이 실행되지 않는다.**
- 빌더가 자동 갱신한다: `file_size 21730075 -> 21730384` (§6-2 빌드 출력).
- HL v7 의 **per-function `lname`(UINDEX)** 및 assign 엔트리의 `cc`(`cc+1`) 필드 추가도 debug/assigns 재작성 시 함께 반영해야 한다.

**결과**

| 항목 | 값 |
|---|---|
| 빌더 | `work\_conf49836_build.py` (VER=**1.10.0**) |
| `sha256(V)` | `6316FE3D03B938DD75B8E05F235862BC198EE9DBA030806143F1EB6073A4A7BE` |
| `sha256(N)` | `8D8014A21D7E2A4A70F82FD5AFC3EFB885A8EC9EED5985B6927052605994ACFD` |
| `len(V)` → `len(N)` | `21,730,075` → `21,730,384` (**+309**) |
| jbd | `1,237 bytes`, 21 세그먼트 |
| ZIP | `mods_jackob\confession-multifire.zip` (**3,753 bytes**, v1.10.0) |

**인게임 검증**: 신버전에서 **정상 작동 확인**(2026-12-11) — `!` 단건 유지 · `?` 다중발동 · 세이브 로드 정상. 수정 동작은 v1.9.1(§7-9)과 동일.

---

## 8. 안전성 / 롤백

1. **최소 침습.** 변경 = `onAfterRest`(+14바이트), 자격 게이트 closure(**3바이트**, `?` 전용 `ONot`), C2 로 `getPending`/`removePending`(**길이 불변** 재작성), C2b 로 `giveGains` op41 findex(**1바이트**, `getLast`→`getPending`). 나머지 함수 불변(VERIFY-1).
2. **소비 측 접촉(C2) = v1.7.0 주의점.** v1.6.0까지는 소비 로직을 손대지 않았으나, 연쇄 발동을 위해 v1.7.0이 `getPending`/`removePending` 을 **길이 불변**으로 재작성했다. `patchSaves`/`syncConf`/`validatePending` 은 계속 미접촉. → 소비 측은 **최핫 경로**이므로 **바이트 단위 SHA 검증이 필수**(v1.8.0 프리징이 바로 이 지점의 상수 인덱스 인코딩 실수였다, §7-4).
3. **유한성.** 호출당 0/1건, 총 3회 → pending 무한 적재 없음. 게이트 완화로도 상한(3건) 불변.
4. **적용 안전장치.** JACKOBBD1 헤더에 **baseline SHA-256** 포함 → 다른 버전엔 적용 거부.
5. **백업/롤백.** WTMM에서 모드를 **체크 해제한 뒤 변경 적용** 하면 vanilla(`6316FE3D…`)로 복원.

---

## 9. 배운 것 / 함정

- **"호출을 늘린다"와 "소비 로직을 고친다"는 위험 등급이 다르다.** 전자는 저빈도 경로(휴식)에서 유한하게 끝나지만,
  후자는 **매 프레임 도는 최핫 경로**라 조금만 틀어져도 desync/무한루프가 된다. → 소비 로직은 **정말 필요할 때만, 길이 불변 + SHA 검증 하에** 손댄다(v1.7.0 에서 불가피했음, §7-4).
- **`OInt` 의 p2 는 리터럴이 아니라 상수테이블 `c.ints` 인덱스다.** 손으로 쓴 `0x80,0x01` 은 "값 1"이 아니라 "인덱스 1"이다
  (실측 `ints[0]=1, ints[1]=0` → 값이 뒤바뀜). → 패치 후 **`c.ints[ops[i]["p2"]]` 값 assert** 로 반드시 확인한다(v1.8.0 프리징의 직접 원인).
- **최핫 경로의 무한루프는 "프리징(조작 불가) ＋ BGM 지속"으로 나타난다.** 매 프레임 UI(`syncConf`)가 무한루프에 빠지면
  메인 스레드만 고착되고, 오디오는 별도 스트리밍이라 계속 재생된다 — 이 증상 조합이 곧 "최핫 경로 루프"의 지문이다.
- **바이트코드 패치는 "레지스터 생존(liveness)"까지 봐야 한다.** 삽입 op가 **dead 레지스터**(여기선 reg17)에만 쓰면
  기존 분기(reg78 null-check)를 건드리지 않아 시맨틱이 그대로 유지된다.
- **반복 호출의 안전성은 대상 함수 내부 가드에서 나온다.** `generate` 는 `hasLoggedDialog`(최근 6건) 덕분에
  반복해도 **중복이 아니라 서로 다른 결과**를 낸다 — "루프가 위험"한 게 아니라 **"가드 없는 루프가 위험"** 한 것.
- **길이 변경 델타가 필요하면 `JACKOBBD1`.** JSON 방식(`JACKOB_BINARY_DELTA_V1`)은 **equal-length hunks** 제약이라
  명령 삽입(길이 증가)에는 못 쓴다.
- **"호출 횟수"만 보고 원인을 단정하면 틀린다.** v1.5.0은 `generate` 호출을 3회→**20회**로 늘려도 휴식당 1건이었다.
  병목은 **호출 지점이 아니라 대상 함수 내부의 자격 게이트**(closure 58656)였다.
  → **늘리기 전에 "대상이 실제로 통과하는지"를 먼저 실측**한다.
- **하나의 게이트가 여러 이벤트 종류를 공유할 수 있다.** 자격 게이트 꼬리(쿨다운 거부)는 `?`와 `!`가 **공유**하므로,
  "쿨다운 무력화"를 **무조건 true**로 하면 **모든 종류가 함께** 완화된다. 어떤 종류를 대상으로 하는지 **분기 인자(arg=reg1)로 좁혀야** 한다
  (v1.8.2 → v1.9.0 정정, §7-6). → 게이트를 완화할 땐 **"이 판정을 누가 공유하나"를 먼저 확인**한다.
- **"생성만 늘리면 끝"이 아니다 — 하나의 이벤트를 다루는 경로가 여러 함수에 흩어져 있으면, 각 경로가 '같은 원소'를 가리키는지 확인해야 한다.**
  소비(`validatePending`)와 적용(`giveGains`)가 **서로 다른 getter**(`getPending` vs `getLast`)로 대상 원소를 조회하면, 다중 적재 시 **2번째부터 조용히 어긋난다**
  (바닐라 1건에서는 두 getter 가 동일해 드러나지 않음). → 다중화 패치에서는 **"조회하는 쪽이 몇 개이고, 그들이 같은 원소를 보나"를 먼저 대조**한다(v1.9.1, §7-9).
- **길이 보존 치환의 실무 팁.** findex 는 varint 인데, 값이 같은 자리수 구간(`0x2000~0x3FFF` 등 4바이트 형태)이면 **뒤 16비트만 달라** 마지막 1바이트만 바꿔도 된다.
- **게임 업데이트로 HL 바이트코드 버전이 오르면 `findex` 가 전면 재배치된다.** v4→v7 에서 함수 번호가 통째로 바뀌어(예: `onAfterRest` 36622→18221) 기존 findex·오프셋이 **전부 무효**가 된다 →
  버전이 오르면 **5개 대상 함수를 이름(`owner`)으로 재특정**하고 편집 바이트를 처음부터 재도출해야 한다(§7-10).
- **HL v7 헤더의 `file_size`(오프셋 4)를 갱신하지 않으면 게임이 실행되지 않는다.** 삽입으로 파일이 길어지면 반드시 헤더의 `file_size` 를 새 길이로 써야 한다(§7-10, `21730075 → 21730384`).
  추가로 HL v7 은 per-function `lname`(UINDEX) 과 assign `cc` 필드가 붙어, debug/assigns 재인코딩 시 이를 함께 반영해야 한다.

---

## 부록 A. 관련 파일 / 도구

| 파일 | 설명 |
|---|---|
| `mods_jackob\confession-multifire.zip` | **최종 모드** (v1.10.0, 신버전 v1.0.49836 대응) — C1 + 게이트 완화(`?` 전용 `ONot`) + C2 + 루프 헤더 OLabel + **C2b giveGains 적용대상 정합**. 동작은 v1.9.1 과 동일 |
| (구버전 릴리스 v1.9.1) | 구버전(v1.0.48274) 최종 모드 — 신버전에서는 사용 불가 |
| `work\_conf49836_build.py` | **최종 빌더** (v1.10.0, 신버전 대응) — 5개 함수 이름으로 재특정 + 게이트 치환 + C1 삽입 + C2/C2b + 점프 재배치 + HL v7 `file_size` 갱신 + JACKOBBD1 + 4중 검증 + ZIP (VER=**1.10.0**) |
| `work\_conf49836_hlboot_patched.dat` | v1.10.0 패치본 N (SHA = `8d8014a2…94acfd`) |
| `work\_conf49836_delta.jbd` | JACKOBBD1 델타 (1237 bytes, 21 segments) |
| `work\_conf49836_analysis.py` / `_conf49836_analysis.txt` | 신버전 대상 함수·게이트 후보·`ints`/오프셋 분석 (§3-1·§4) |
| `work\_conf49836_names.py` | 신버전 함수명(`owner`) → findex 조회 (§7-10 매핑) |
| `work\_conf49836_dump.py` / `_conf49836_offsets.py` | 신버전 함수 op 덤프 / 파일 오프셋 산출 |
| `work\_conf49836_docprobe.py` / `_conf49836_docprobe2.py` | §4~§5 정본 수치 추출 (op 인덱스·nregs·파일오프셋·reg liveness) |
| `work\_conf49836_gate.txt` | 자격 게이트 closure(**56899**) 디스어셈블 (§4-5) |
| `work\_conf49836_onAfterRest.txt` / `_conf49836_getPending.txt` / `_conf49836_removePending.txt` / `_conf49836_giveGains.txt` | 신버전 대상 함수별 디스어셈블 |
| `work\_conf49836_getLast.txt` / `_conf49836_validatePending.txt` / `_conf49836_getTriggerableEvents.txt` | 신버전 참조 함수 디스어셈블 |
| `work\_v16_build.py` | 빌더 (구버전 v1.6.0) — 게이트 1바이트 치환 + C1 삽입 + 점프 재배치 + JACKOBBD1 델타 + 4중 검증 + ZIP |
| `work\_v16_hlboot_patched.dat` | 패치본 N (N SHA = `65D671C2…7F67D`) — v1.6.0 = C2off |
| `work\_v16_delta.jbd` | JACKOBBD1 델타 (924 bytes, 11 segments) |
| `work\_v17_build.py` | 빌더 (v1.8.2) — 게이트 치환 + C1 삽입 + C2(`getPending`/`removePending`) 재작성 + **루프 헤더 OLabel + `assert ops[6]=="OLabel"`** + 상수 인덱스 값 assert + JACKOBBD1 + ZIP (VER=**1.8.2**) |
| `work\_v17_hlboot_patched.dat` | v1.8.1 패치본 (C2 정상이나 **후방점프 OLabel 위반 → 프리징**, SHA = `b3412353…`) |
| `work\_v18_hlboot_patched.dat` | v1.8.2 정상 빌드 (루프 헤더 OLabel 재구성, SHA = `16bd652f…`) |
| `work\_v19_build.py` | 빌더 (구버전 v1.9.0) — 게이트를 **`ONot 7 1`(`!reg1`)** 로 수정(`?` 전용) + C1 + C2 + 루프 헤더 OLabel + JACKOBBD1 + 4중 검증 + ZIP (VER=**1.9.0**) |
| `work\_v19_hlboot_patched.dat` | v1.9.0 패치본 N (SHA = `185daab6…5baf`) |
| `work\_v19_delta.jbd` | JACKOBBD1 델타 (1094 bytes, 17 segments) |
| `work\_v19_gate_verify.py` | 게이트편집 검증 — op393 바이트/길이/reg1 미기록 교차확인 (§7-6) |
| `work\_v191_build.py` | 빌더 (구버전 v1.9.1) — v1.9.0 + **C2b(giveGains op41 `getLast`→`getPending` 1바이트 치환)** + JACKOBBD1 + 4중 검증 + ZIP (VER=**1.9.1**) |
| `work\_v191_hlboot_patched.dat` | v1.9.1 패치본 N (SHA = `eedda134…d9c817`) |
| `work\_v191_delta.jbd` | JACKOBBD1 델타 (1113 bytes, 19 segments) |
| `work\_probe_gg_target.py` / `_dump_givegains.py` | (구버전) `giveGains`(22588) 의 `getLast`/`getPending` 참조 op41 확정 + 치환 지점(0x101B5FA) 길이보존 검증 (§7-9) |
| `work\_now_bjump_v18.py` | 후방점프 전수 스캔 — VAN/v17/v18 의 모든 후방점프가 `OLabel` 을 향하는지 검증 (§7-5) |
| `work\_v17_zipcheck.py` / `_gt_out.txt` | 배포 ZIP별 델타 result SHA·manifest 판정 / 5종(vanilla·v16·v17·v18·inst) getPending ground truth |
| `work\_diag_build.py` / `_diag_parse.py` | 진단 패치(호출 20회) 빌더 / save001·save002 로그 대조(§3-1) |
| `work\_c1_build.py` / `_c1_verify.py` | v1.5.0 빌더 / E2E 검증 (참고) |
| `work\_hlb_enc.py` / `tools\hlb.py` / `tools\hlbc\hlbc.exe` | op 인코더 / hlboot 파서 / hlbc 디스어셈블러(소스라인 주석) |
| `work\_v2_onafterrest.txt` | (구버전) 바닐라 onAfterRest 디스어셈블 (op0~951) |
| `work\_g_55016.txt` | (구버전) 자격 게이트 closure(58656) 디스어셈블 (op0~428) |
| `work\_g_generate.txt` | (구버전) `generate`(22584) 디스어셈블 |
| `work\constant.json` | `Confession_RestRange = [2,3]/0.5` (게이트 하한 근거) |
| `work\_d_hasLoggedDialog.txt` | (구버전) `hasLoggedDialog`(22582) — 중복 차단 근거 |
| `work\_callers_generate.txt` | `generate` 호출처 = `onAfterRest` 확정 |
| Documents\고백_다양성_조사.md | 35차 — 고백 다양성 저하 원인 규명(배경) |
| Documents\작업일지.md | §13-38(35차) / §13-39(36차) / §13-40(37차) / §13-42(39차) / §13-43(40차) / §13-44(41차) / §13-45(42차) / §13-60(56차) / §13-97·99·102(92차 신버전 대응) |

---

*작성: 2026-11-27 (37차 — 고백 다중 발동 v1.6.0, 자격 게이트 완화 + C1 빌드·정적 검증)*
*갱신: 2026-11-28 (39차 — C2 소비 측 도입(v1.7.0) → v1.8.0 무한루프 배포 규명 → **v1.8.1 교정**, §7-4)*
*갱신: 2026-11-28 (40차 — v1.8.1 프리징 **재발** → 원인 = 후방점프 `OLabel` 부재(HashLink JIT) → **v1.8.2 교정**, §7-5)*
*갱신: 2026-11-29 (41차 — v1.8.2 인게임: 다중고백 성공 / **느낌표(`!`) 연쇄발동** → 자격 게이트를 **`?` 전용 `ONot`** 으로 수정 → **v1.9.0** 빌드(`185daab6`))*
*갱신: 2026-11-29 (42차 — save000/save001 비교: `!` 단건 + `?` 다중 확인, 미처리 대기열 없음. 장시간 휴식 후 `?` 정지 증상은 이번에 미재현, 임계 미확정, §7-7)*
*갱신: 2026-12-01 (56차 — **v1.9.1:** 다중발동에서 '적용(giveGains)=`getLast`' 와 '소비(validatePending)=`getPending`' 이 어긋나던 문제를 `giveGains` op41 1바이트 치환(`getLast`→`getPending`)으로 정합. 정적 4중 검증 통과(`eedda134…`), **인게임 1차 확인: 별 문제 없음**, §7-9)*
*갱신: 2026-12-11 (92차 — **v1.10.0: 신버전(v1.0.49836, Knights of Fardensa) 대응 재제작.** 게임 갱신으로 HL v4→v7·함수 `findex` 전면 재배치 → 5개 대상 함수를 이름으로 재특정(`onAfterRest` 36622→18221, 게이트 58656→56899, `getPending` 22577→56885, `removePending` 22579→56887, `giveGains` 22588→56929)하고 편집 바이트를 재도출. `ints` 테이블·op 시프트·HL v7 `file_size` 헤더 함정 반영. **수정 동작은 v1.9.1 과 동일.** 빌더 `_conf49836_build.py`, `sha256(N)=8d8014a2…`, jbd 21세그먼트/1237B, ZIP 3,753B. **인게임 정상 작동 확인**, §7-10·§9)*
