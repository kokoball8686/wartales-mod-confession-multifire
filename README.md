# Confession Multi-Fire

**English** · [한국어](README.ko.md)

Queues multiple confessions after a single camp rest, so companions' (?) events can be handled one after another.

> ## ✅ Works with the new version (Wartales v1.0.49836)
>
> The game was updated to **v1.0.49836 (Knights of Fardensa)**, and the HashLink bytecode rose **v4 → v7**, fully relocating function `findex` values. This mod was rebuilt as **v1.10.0** by **re-identifying the 5 target functions** and re-deriving the edited bytes.
> (The findex/op numbers in §1~§3 and the past version history (§7-1~§7-9) below are **based on the old version (v1.0.48274)** at the time of first writing. New-version edit values are given in **§4·§5·§6 and §7-10**.)

## Install / Download

1. Download the latest `confession-multifire.zip` from this repository's **Releases**.
2. Run **WTMM** (Wartales Mod Manager) and place the zip into WTMM's `mods` folder (drag-and-drop onto the window also works).
3. Check this mod in the list and press **Apply Changes**.
4. To revert, untick the mod in WTMM and press **Apply Changes**.

> Environment: **WTMM launcher** · **Wartales v1.0.49836** · mod package `confession-multifire.zip` (v1.10.0, id `legbreaker.confession-multifire`)

---

> Target game: **Wartales** (Shiro Games), v1.0.49836 (Knights of Fardensa) — first written on v1.0.48274 (P2P)
> Target of modification: `hlboot.dat` (HashLink bytecode) → `world.camp.CampFire.onAfterRest` (findex **18221**, old 36622)
> ＋ **confession eligibility gate closure** (findex **56899**, old 58656)
> ＋ `st.player.Confession.getPending` (**56885**) / `removePending` (**56887**) / `giveGains` (**56929**) (old 22577 / 22579 / 22588)
> Mod file: `mods_jackob\confession-multifire.zip`
> Created: 2026-11-27 (37th — Confession Multi-Fire v1.6.0: **eligibility gate relaxation**)
> Updated: 2026-11-28 (39th — v1.7.0 C2 (consumer side) introduced → v1.8.0 infinite-loop release → **v1.8.1 correction**, §7-4)
> Updated: 2026-11-28 (40th — v1.8.1 **freeze recurrence** → real cause = missing backward-jump OLabel (HashLink JIT) → **v1.8.2 correction**, §7-5)
> Updated: 2026-11-29 (41st — v1.8.2 in-game verification: multi-confession succeeded. But the **exclamation mark (!) also chained-fired** → narrowed gate relaxation to **question mark (?) only** → **v1.9.0**, §7-6)
> Updated: 2026-11-29 (42nd — v1.9.0 save000→save001 in-game verification: `?` multi and `!` single confirmed, no queue backlog. The `?` stall symptom after long resting was not reproduced this time, §7-7)
> Updated: 2026-12-01 (56th — **v1.9.1:** in multi-fire, the issue where 'application (giveGains)' queried `getLast` and 'consumption (validatePending)' queried `getPending`, causing the target to diverge from the 2nd event onward, was resolved by **aligning `giveGains`'s target resolution to `getPending`** (1-byte substitution). **First in-game check: no problems**, §7-9)
> Updated: 2026-12-11 (92nd — **v1.10.0: rebuilt for the new version (v1.0.49836, Knights of Fardensa).** HL v4→v7 and a full function relocation required re-identifying the 5 target functions and re-deriving the edited bytes. Behavior is identical to v1.9.1. **In-game working confirmed** — §7-10·§9)
> Related docs: 고백_다양성_조사.md · 작업일지.md §13-38(35th) / §13-39(36th) / §13-40(37th) / §13-42(39th) / §13-43(40th) / §13-44(41st) / §13-45(42nd) / §13-60(56th) / §13-97·99·102(92nd)

This document records the **design, byte-level evidence, and verification** of an attempt to change **"only 1 confession fires per rest"** into **"multiple posts are queued and fired one after another."**
A previous attempt (v1.4.0) caused an **infinite save-load loop** and was discarded; in v1.5.0 a **blank-slate redesign (C1)** was done, but it was still **1 per rest** (§3-1 diagnosis). v1.6.0 **relaxes** the cause, the **eligibility gate (closure 58656)**.
Afterward, v1.7.0 modified the queue's **consumer side (C2: `getPending`/`removePending`)**, and the v1.8.0 release produced a **freeze**
(unresponsive after load, only BGM continuing), which was corrected in v1.8.1, but the **freeze recurred**. The true cause was that the **backward-jump target lacked an
`OLabel` (loop header), so HashLink JIT's loop-block finalization (`seal_block_rec`) failed**, and this was **corrected in v1.8.2** (§7-4·§7-5).
Afterward, v1.9.0 excluded exclamation-mark (`!`) chain-firing (§7-6) and v1.9.1 aligned the 'application target' and 'consumption target' (§7-9),
and **v1.10.0 was rebuilt for the new version (v1.0.49836, Knights of Fardensa)** (§7-10).

---

## 0. Summary (TL;DR)

| Item | Content |
|---|---|
| Purpose | After a single camp (rest), **multiple** pending confessions are **generated** so companions' question marks (?) can be handled **one after another** |
| Vanilla | `CampFire.onAfterRest` calls `Confession.generate()` **only once** per rest ＋ the **eligibility gate (closure 56899, old 58656)** blocks re-firing in the same rest via a "2 rests after the most recent confession" cooldown ＋ `getPending` returns **only the last 1 entry in logs** → at most 1 confession, no chaining |
| Fix (C1) | Extend `generate()` calls in the rest path to **3 times** (insert 2 identical calls after op958) → up to **3** posts |
| Fix (gate) | Eligibility gate op386 `OBool 7 0` (false) → **`ONot 7 1` (`!reg1`)** — `?` (general type) passes the candidate check even when `diff < 2` (same rest), while **`!` (personal-quest type) is rejected as in vanilla** (length-invariant 3-byte substitution) |
| Fix (C2) | (v1.7.0+) `getPending` = returns logs' **first `!played` from the back** / `removePending` = **removes that element** (not a tail `pop`) — op count and length unchanged. **Chain-consumes** multiple entries from one rest (§7-4) |
| Fix (v1.8.2) | Reconstruct the **backward-jump target of the above C2 loop as an `OLabel` (loop header)** — HashLink JIT requires backward jumps to target an `OLabel` (all 22,891 in vanilla do so). Corrects the true cause of the v1.8.1 freeze (§7-5) |
| Fix (v1.9.0) | **Exclude exclamation-mark (`!`) chain-firing.** Since the gate cooldown decision is shared by `?` and `!`, the relaxation was narrowed to `?` only — branching on reg1 (=arg, `!`=true) (§7-6) |
| Fix (v1.9.1) | **Align 'application target' and 'consumption target.'** In multi-fire, `validatePending` (consumption) queried `getPending()` (first unconsumed from the back), while `giveGains` (application) queried `getLast()` (fixed to the very end), so the target **diverged from the 2nd event onward** → 1-byte substitution of `giveGains`'s target resolution from **`getLast` (22575) → `getPending` (22577)** (§7-9) |
| Fix (v1.10.0) | **Rebuilt for the new version (v1.0.49836, Knights of Fardensa).** HL v4→v7 fully relocated function `findex`, so the 5 target functions were re-identified and the edited bytes re-derived. **The fix semantics are fully identical to v1.9.1.** The HL v7 header's `file_size` (offset 4) must be updated — otherwise the game won't launch (§9·§7-10) |
| Left untouched | `patchSaves()` · `validatePending()` · `generate()` generation logic · `syncConf` query — still untouched |
| Method | WTMM **binary delta** `JACKOBBD1` (COPY/ADD, **length-changeable**) — modifies only the single file `hlboot.dat` |
| File | `mods_jackob\confession-multifire.zip` (v1.10.0, `legbreaker.confession-multifire`) |
| Result | C1+gate: demonstrated **2** confessions queued per rest (§7) · v1.8.2: no-freeze · multi-confession success · v1.9.0: `!` single + `?` multi confirmed in-game (§7-7) · v1.9.1: application/consumption target aligned (§7-9) · **v1.10.0: rebuilt for the new version — in-game working confirmed (2026-12-11) (§7-10)** |
| Rollback | Untick the mod in WTMM and press **Apply Changes** (restore vanilla) |

Key line:
> In addition to the vanilla structure of **"rest → generate once → (if generated) reset the counter baseline,"**
> **the eligibility gate zeroes out candidates if fewer than "2 rests after the most recent confession" have passed** → so **even with more calls, it is 1 per rest**.
> This patch ① increases the **`generate` calls in the rest path to 3** and ② **relaxes the gate's rest-interval cooldown**.
> On top of that, v1.7.0 adds ③ the **consumer side (C2)** — vanilla `getPending` looks only at **the last 1 entry in logs**,
> and `validatePending` merely **marks** that 1 entry as `played=true` without `pop`ing it (§7-4),
> so with multiple posts queued, the 2nd onward become **permanently inaccessible**. C2 finds the **first `!played`** element, returns it, and removes it.
> The `generate` repetitions produce **different confessions** thanks to the internal `hasLoggedDialog` (blocks duplicates among the recent 6).

---

## 1. Purpose / Background

### 1-1. Why "multi-fire"

- In the 35th iteration (§13-38), the **cause of degraded confession diversity** was identified. Confessions fire **only on a counter (cumulative counter)** basis,
  and because of `Confession_RestRange=[2,3]/0.5`, **effectively 100%** of the time exactly 1 fires **every 3rd rest after the last confession**.
- In other words, **1 rest = at most 1 confession** is the vanilla design. Only the few fast-rising counters keep getting drawn, so "the event you see every time" repeats.

### 1-2. Goal

- **Queue multiple per rest** and, as you handle the companions' overhead `?` **one at a time, let the next confession follow**.
- Constraint: **Never break save-load or the UI path.** (v1.4.0 touched exactly these two areas and was discarded — §2)

---

## 2. Why the previous attempt (v1.4.0) failed — reference

`confession-daily.zip` (v1.4.0) was built with a **JSON fixed-length delta** (`JACKOB_BINARY_DELTA_V1`), and
caused an **infinite save-load loop**, so it was discarded. The cause is 2 kinds of **invariant violations**.

| # | What v1.4.0 did | Why it broke |
|---|---|---|
| ① | Wrapped `generate` in a **`while` loop** | pending **infinite queueing** → bloated logs/state |
| ② | Rewrote `getPending` as a **reverse unit loop** | Touched the **hottest path that the UI calls every frame** → the premise "playback log = last in logs" collapsed → **desync** |

**Vanilla invariants (essential)** — upholding these is the success condition.

- `getPending()` = returns the `logs` element **only if the last element is `!played`**.
- The `?` marker is attached **only to that one unit** (`UnitThumb.syncConf` → direct `getPending()` call, findex 13783).
- `removePending()` = `logs.pop()` (**removes the last**).

> **Blank-slate redesign principle**: **do not touch** `getPending` / `removePending` / `patchSaves`.
> Instead, only increase the `generate` calls in the **rest path (low frequency)**.

---

## 3. Blank-slate redesign — C1 / C2 / C3

| Category | Content | Risk | Status |
|---|---|---|---|
| **C1** | Call `generate()` **N times (cap) on rest** → queue multiple pending | Low (**rest path only**) | **Implemented in v1.5.0 / kept in v1.6.0** |
| C2 | Modify `getPending`/`removePending` for **multi-consumption** → **chain-consume** multiple per rest | Medium (touches query/consumption path) | **Implemented in v1.7.0 / v1.8.0 freeze → v1.8.1 correction** (§7-4) |
| C3 | Reposition the clicked unit's pending to the end, then play | Medium | Not built (optional) |

> **v1.6.0 adds = eligibility gate relaxation.** C1 only increases the **number of `generate` calls**;
> if the **eligibility gate** inside `generate` zeroes out candidates for "the same rest," it is useless (§3-1).
> So v1.6.0 relaxes the gate as well.

**"Firing one after another" requires the consumer-side fix (C2) (v1.7.0 correction).**

- `generate` 3 times → up to 3 unplayed entries at the end of `logs`.
- `getPending()` in vanilla checks only the **last** 1 entry → only that unit shows `?`.
- However, the actual consumption path's `validatePending()` only **marks that 1 entry as `played=true`** and does not `pop` it.
  → Even after marking, the last entry in `logs` is `played`, so `getPending()` **stays null** → from the 2nd onward permanently inaccessible.
- So v1.7.0 modifies `getPending` = **first `!played` from the back**, and `removePending` = **removes that element** (§7-4).

### 3-1. Diagnosis — "even with more calls, 1 per rest" (v1.5.0 measurement)

v1.5.0 (C1: `generate` 3 times) was still 1 per rest in-game **despite increasing the number of calls**.

- Re-measured with a **diagnostic patch** (`confession-multifire-diag-20x`) that raised calls to **20**.
- Save-log comparison (`save001` load → ≈10 rests → save `save002`, `work/_diag_parse.py`):

| Save | logs count | new | same restNumber with 2+ entries |
|---|---|---|---|
| save001 | 109 | — | — |
| save002 | 113 | 4 (rest 229/231/234/237, **all x1**) | **0** |

- **Conclusion:** Regardless of the number of calls, 1 per rest → **the bottleneck is the eligibility gate inside `generate`** (closure 56899, old 58656; `work/_conf49836_analysis.txt`).
- Mechanism: `getTriggerableEvents` (new findex **56900**, old 22583) calls the gate, and **if false, skips candidate collection** → `length==0` at `generate` op9~14 → returns `null` → 0 generated.
- If the gate's `diff = current restNumber − recent confession restNumber` is below the `Confession_RestRange` lower bound (**2**), op386 (old 393) immediately goes false →
  **right after generating 1, diff=0 → all subsequent calls false** → the cap of 1 per rest.

---

## 4. Target function and byte-edit rationale

### 4-1. Target

| Item | Value |
|---|---|
| Function | `world.camp.CampFire.onAfterRest` |
| findex | **18221** (old 36622) |
| Signature | `fun(1)->void`, `nregs=82`, `nops` **980 → 982** (old 952 → 954) |
| Caller | The **only caller** of `generate` (new findex **56904**, old 22584) |
| ＋ gate function | confession eligibility closure (inside Confession), findex **56899** (old 58656) (`fun->bool`, `nops=422`, `work/_conf49836_analysis.txt`) |

### 4-2. Vanilla semantics (new op958~979, old op930~951)

```
op958: reg80 = Confession.generate()          ; rest-path generation call (once)
op959: if (reg80 == null) goto op979          ; if generation failed, skip reset
op962: Progress.onConfession(reg25)           ; reset global counter baseline
op964~978: for (u in units) Unit.onConfession(u)   ; op964 = OLabel(loop header)
op979: ORet reg5
```

- **Whether `generate`'s return value (reg80) is null** decides "whether to reset the counter baseline."

### 4-3. Three edits (vanilla V → patched N)

| # | Location (file offset) | Change |
|---|---|---|
| ① | nops field `0x8C204B` (9,183,307) | `83 D4` (980) → **`83 D6` (982)** |
| ② | end of op958 `0x8C2EBD` (A) | **insert 14 bytes** — two `generate` calls |
| ③ | debug+assigns region `[0x8C2F03, 0x8C3105)` | re-encode debug **982 entries** + reassigns `ASSIGN_POS ≥ 959` **+2 adjustment** |

**② inserted bytes (essential):**

```
19 11 C0 00 DE 48 51   19 11 C0 00 DE 48 51      (14 bytes)
```

- The original op958 encoding is `19 50 C0 00 DE 48 51` = `OCall1 dest=reg80, findex=56904, obj=reg81`.
- The inserted version is **`19 11 C0 00 DE 48 51`** = `OCall1 **dest=reg17**, findex=56904, obj=reg81`.
  → The same call with **`obj` (reg81 = Confession instance) and `findex` (56904) identical to vanilla**, only the **destination changed from `reg80` → `reg17`**.
- (Old-version counterparts: original `19 4E C0 00 58 38 4F`, inserted `19 11 C0 00 58 38 4F`, findex 22584 / obj reg79.)

### 4-4. Edit result (op indices)

```
op958: OCall1 reg80 = generate()     ← vanilla original as-is (1st call)
op959: OCall1 reg17 = generate()     ← inserted (2nd call)
op960: OCall1 reg17 = generate()     ← inserted (3rd call)
op961: OJNull reg80 → op981          ← vanilla op959 as-is (checks the original reg80)
...
```

- The insertion pushes the following 2 ops, moving a forward-jump target from `op979 → op981`, and relocates one forward jump that pre-existed before the insertion point (`op951 OJAlways`) from **27 → 29** (build log `relocated jumps: 1`).
- (Old-version counterparts: `op930~933`, original reg78, `OJNull → op951`.)

### 4-5. Gate relaxation (v1.6.0 → v1.9.0) — `op386 OBool 7 0 → ONot 7 1` (`!reg1`, `?` only) (old op393)

The tail of the eligibility gate closure's decision (**findex 56899**, `fun(enum, bool)->bool`, `nregs=62`, `nops=422`, `work/_conf49836_gate.txt`).
The gate **uses `arg` (=reg1, the 2nd argument `bool`) to split two paths** — arg=true collects **goal (`!`, personal-quest type)**, arg=false collects **general (`?`)**. The tail below (op378~421) is **shared by both paths**.

```
op378~384  select lower/upper bound from global 25080/25081 (branch on arg), + nbRefusedGoals adjustment
op385      OJSGte 10 22 2     ; if diff(reg10) >= lower(reg22) pass (=op388)
op386      ONot 7 1           ; ★ reg7 = !reg1  →  if arg==true(!) false, if arg==false(?) true
op387      ORet 7
op388~412  prob = (base + (100-base)*(diff-lower)/(upper-lower))/100
op416      OCall0 → random
op417      OJNotLt 53 60 2    ; prob >= rand → true(op420)
op418      OBool 7 0 / op419 ORet 7   ; (prob failure → false) ← unchanged
op420      OBool 7 1 / op421 ORet 7   ; true
```

- **v1.6.0~v1.8.2 = `OBool 7 1`** (reg7 always true). Because `!` and `?` use the same early-return, **both** were opened, so `!` chain-fired as well (§7-6).
- **v1.9.0 = `ONot 7 1`** (reg7 = `!reg1`). When the cooldown is unmet (diff<lower):
  - `arg==true` (**`!`**) → reg7=`false` = **rejected exactly like vanilla** (the personal-quest type keeps the 1-per-rest limit)
  - `arg==false` (**`?`**) → reg7=`true` = **cooldown ignored** (multi-fire preserved)
- Effect: even at `diff < 2` (including the same rest), **only `?` candidates pass** → `generate` obtains candidates and can **generate multiple**. `!` is **excluded** from the relaxation.
- **Length invariant (3-byte substitution)** → **no effect** on jump offsets, debug, or assigns. op418 (the probability-failure path) stays **false** as-is.
- Edit location: file offset **`0x11C61D7`**, 3 bytes `03 07 00` (OBool 7 0) → `15 07 01` (ONot 7 1). (Old-version counterpart: `0x1017FC1`, op393.)
- reg1 safety: across the **entire gate body, reg1 is a read-only argument that is never written** (confirmed with two tools).

> Trade-off: at `diff < 2`, `?` **passes immediately without a probability check** (consecutive rests are allowed to fire). The cap is still
> handled by the `generate` call count (C1: 3) and the internal `hasLoggedDialog` (blocks duplicates among the recent 6).

### 4-6. C2b (v1.9.1) — align `giveGains` application target resolution to `getPending`

Eliminates the mismatch where, when `logs=[A,B,C]` has accumulated in multi-fire, the **consumer** and the **applier** target different elements.

| Action | Function | Target resolution |
|---|---|---|
| Consumption (marking) | `validatePending` (**56888**) → `getPending` (**56885**) | `getPending()` = logs' **first `!played` from the back** |
| Application (effect) | `giveGains` (**56929**) | vanilla uses `getLast()` (**56883**) = logs **fixed to the very end** ← **the cause of the mismatch** |

- That is, from the 2nd event onward, **"the effect applies to C, while the consumption marking applies to B."** In vanilla (1 per rest), `getPending==getLast`, so there is no problem (it arose after C2 was introduced).
- The target-resolution path (op41) of `giveGains` calls `getLast(56883)`:

```
op41  OCall1 25 56883 26      ; reg25 = st.player.Confession.getLast()
op43  OJNull 25 27 -> op71    ; if null, fall back to choices[?].target
op45  OField 23 25 2          ; ... = reg25.target
```
- Edit: substitute only the **last 1 byte of the findex operand's 4 bytes** — `enc_index(56883)`=`C0 00 DE 33`, `enc_index(56885)`=`C0 00 DE 35`.
  - File offset **`0x11C9BD4`**, 1 byte `33` → **`35`** (**length-preserving**). (Old-version counterparts: `enc_index(22575)`=`C0 00 58 2F` / `enc_index(22577)`=`C0 00 58 31`, offset `0x101B5FA`.)
- Effect: `giveGains`'s application target becomes **always identical** to `validatePending`'s consumption target. In vanilla's 1-per-rest, `getPending==getLast`, so **behavior is completely unchanged**.
- Verification: on the build side, we assert that `giveGains` changes **only op41** (`p2`=56885) and that all other op/debug/assigns are unchanged. A probe (`work/_dump_givegains.py`) confirmed the substitution point and length preservation.

---

## 5. Safety rationale (why it doesn't break)

### 5-1. The inserted call does not clobber `reg80`

- Vanilla op958 puts the result in **reg80**, and op959 (`OJNull reg80`) branches on **whether that value is null**.
- The two inserted calls put their result in **reg17** → **reg80 unchanged** → the `if(reg80 == null)` semantics are **fully preserved**.
- **reg17 safety (measured)**: reg17 is used in this function **only as temporary scratch**. Its last use is **op934~935** (`OGetArray`→`OUnsafeCast`),
  and its next use is **op973~974** (`OGetArray`→`OUnsafeCast`). At the insertion point (between op958~op959), **reg17 is completely dead** → clobbering it is harmless.
  (Verified across all ops in `f['ops']` where p1/p2/p3 == 17: op935 is followed by op973.)
  (Old-version counterparts: reg78 / op930 / op931 / op907 followed by op945.)

### 5-2. Repeated calls produce **different** confessions (built-in duplicate prevention)

`generate` (**56904**, old 22584) → `tryCreateConfession` (**56909**, old 22586), the candidate-selection loop (`Confession.hx:436~440`, old 413~418):

```
pickWeight draw 1 → remove from array → if hasLoggedDialog(confId) skip
```

- `hasLoggedDialog` (findex **56890**, old 22582, `Confession.hx:197~201`, old 179~183) checks whether the same `confID` is within the recent `Confession_DialogLockCount` (=6) entries of **`this.logs`**.
- The confession created by the 1st `generate` is immediately `logs.push`ed (generate **op229~231**, old op242~244), so
  **the 2nd and 3rd calls exclude it from candidates** and draw **a different confession**.
- → 3 calls = **up to 3 different confessions** (fewer if candidates are insufficient). It is not an infinite loop like `while`.

### 5-3. Consumption/reset logic (only the consumer side changed via C2 — §7-4)

- The `logs` ordering and the `onConfession` reset path are **vanilla as-is**. Only the consumer side (`getPending`/`removePending`) was rewritten **length-invariantly** in C2 (v1.7.0+).
- `generate` is **0 or 1 per call** (op132/op224 → op228 null-check, old op142/op237 → op241) → **finite**.
- Therefore, neither ① v1.4.0's infinite pending queueing nor ② the hottest-path rewrite **occurs**.

> ⚠ Remaining risk: `onConfession` (global reset) runs **only once, based on the first call's result (reg80, old reg78)**.
> If the next rest arrives before all 3 are consumed, the counter baseline may roll forward already reset (an intended design trade-off).
> This is checked via the **in-game verification items** (§7).

---

## 6. Packaging / verification

### 6-1. JACKOBBD1 binary delta

- WTMM supports **2 kinds of deltas**: JSON (fixed-length, `JACKOB_BINARY_DELTA_V1`) / **binary (length-changing, `JACKOBBD1`)**.
- This patch needs a **length change**, so it uses `JACKOBBD1`. Spec (canonical `BinaryDelta.V030.cs` on GitHub):

```
magic        "JACKOBBD1"                 (9 bytes)
expectedSha  baseline SHA-256            (32 bytes)
resultingSha resulting SHA-256           (32 bytes)
originalSize u64 LE
resultingSize u64 LE
segmentCount u32 LE
segment*     kind=0 COPY [u64 offset, u32 length]  (offset monotonic)
             kind=1 ADD  [u32 length, literal bytes]
```

- This delta: **21 segments** (COPY/ADD interleaved), `1,237 bytes`.

### 6-2. Verification (quadruple)

**Build side (`work/_conf49836_build.py`)**

| Check | Content | Result |
|---|---|---|
| VERIFY-1 | Re-parse integrity of the new file — gate op386=`ONot 7 1`, onAfterRest `nops=982`, ops(958~961)/regs/debug/assigns correct, **all other functions unchanged** | OK |
| VERIFY-2 | V/N byte diff exists **exactly only in the edited regions** (nops field + 1 gate byte + relocated jump + insert/debug/assigns) | OK |
| VERIFY-3 | WTMM model (COPY/ADD) reassembly == N | OK |
| VERIFY-3b | WTMM's edit decomposition + `MergeBinaryEdits` + `ApplyBaselineEdits` reproduction == N | OK |

**Build output (v1.10.0)**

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

| Item | Value |
|---|---|
| `len(V)` → `len(N)` | `21,730,075` → `21,730,384` (**+309**) |
| `sha256(V)` | `6316FE3D03B938DD75B8E05F235862BC198EE9DBA030806143F1EB6073A4A7BE` |
| `sha256(N)` | `8D8014A21D7E2A4A70F82FD5AFC3EFB885A8EC9EED5985B6927052605994ACFD` |
| ZIP size | `3,753 bytes` |

### 6-3. Mod (WTMM v1.10.0)

| Item | Value |
|---|---|
| File | `mods_jackob\confession-multifire.zip` |
| manifest `id` | `legbreaker.confession-multifire` |
| manifest `name` | **고백_다중발동** |
| manifest `version` | `1.10.0` |
| patch | `patches/hlboot.jbd` (JACKOBBD1) |
| zip entries | `manifest.json`, `patches/hlboot.jbd`, `README.txt` |

> Complies with the 4-name unification rule: **ZIP name = manual name = `manifest.name` = README title**.

---

## 7. In-game verification (success — multi-fire demonstrated)

Install: in WTMM, enable `confession-multifire.zip` (v1.6.0), and
**untick and press Apply Changes for the diagnostic patch (`confession-multifire-diag-20x`) and v1.4.0 `confession-daily`**.

### 7-1. Measurement (save002 → 1 rest → save003)

Using `work/_v16_parse.py`, the two saves' `st.player.ConfessionLogData` were compared.

```
save002 logs = 113   rest 4..237
save003 logs = 115   rest 4..239
=== save003 new confession logs : 2 ===
  rest=239   played=False unit=170  ConfessionGoalRecruitPrisoner
  rest=239   played=True  unit=612  ConfessionGoalTrainingDummy
=== new logs count by restNumber ===
  rest=239   x2  ['ConfessionGoalTrainingDummy', 'ConfessionGoalRecruitPrisoner']  <== multi!
```

| Item | Vanilla/diagnostic (20 calls) | v1.6.0 |
|---|---|---|
| New confessions per rest | **1** (§3-1) | **2** |
| 2+ entries in the same rest (rest=239) | **0** | **2** (different event IDs) |
| Save load | — | **Normal** (no infinite loading) |

→ In the same rest (rest **239**), **two different confessions** (`ConfessionGoalTrainingDummy` / `ConfessionGoalRecruitPrisoner`)
were queued simultaneously = **the goal of gate relaxation + C1 (3 calls) achieved**. Both IDs are canonical events that really exist
in the boot data `_Data.$ConfessionsKind_Impl` (§3-1·work log §13-40 evidence).

### 7-2. Checklist

| # | Item | Result |
|---|---|---|
| 1 | **Save load normal** (no infinite loading) | **OK** |
| 2 | **Rest → multiple generated** (gate relaxation goal) | **OK** — 2 in one rest |
| 3 | **Chain firing** (`?` handled then next companion `?`, up to 3) | Follow-up check |
| 4 | **No duplicates** (no consecutive same confession) | Follow-up check |
| 5 | **Normal rest/combat/movement** no regression | Follow-up check |
| 6 | **No over-firing** (even with consecutive rests, cap 3 per rest) | Follow-up check |

> Diagnostic measurement see §3-1. Detailed progress recorded in work log §13-40.
>
> **Note — "why 2 and not 3" (unconfirmed hypothesis, investigation closed):** inside the gate (closure 58656), `op304-322`
> returns false immediately if `owned goals (personal quests) count ≥ PersonalQuest_MaxSameTime(=2)` (Goals branch only). Goal-family confessions
> grant `gains.goal` (= personal quest), so it is **presumed** that at the point 2 are generated the cap (2) is reached and **the 3rd call is blocked**.
> However, the timing of the `gains.goal` grant (at generation vs at selection) is unconfirmed → **only static evidence obtained, in-game confirmation not performed** (work log §13-41).
> Since the mod already works correctly, tracking is closed.

### 7-3. Establishing "this is not fabrication" (response to request)

Regarding the user's concern — *"aren't you forcing nonexistent confessions into existence?"* — the evidence:

1. **The patch changes only two places** — `onAfterRest` call count (1→3) + the gate's `op393` **1 byte** (`00`→`01`).
2. **The generation logic is vanilla-unchanged** — `generate` (22584) / `getTriggerableEvents` (22583) code **untouched**.
3. **Candidates are derived only from game data** — on each call, `getTriggerableEvents` iterates
   `global.confessions.all` (firing-condition closures true) + `global.counter.all` (`count − lastConfession ≥ threshold`) and
   gathers only **"currently firable"** events as candidates (§3-1). If conditions are unmet, 0 candidates → `generate` returns `null`.
4. **Only real events fire** — both IDs are canonical events defined in `_Data.$ConfessionsKind_Impl`.

→ This patch **"delivers real events that met their conditions but were bound by the cooldown (2 rests) by releasing them within the same rest."**
It does not create nonexistent confessions. The only side effect is an accelerated narrative **tempo** (shortened firing interval on consecutive rests).

### 7-4. v1.7.0 (C2) introduced → v1.8.0 infinite-loop release → **v1.8.1 correction**

§3's assumption "chain-fires with C1 alone" was **wrong.** Checking the actual consumption path, the chain did not hold.

**Why C2 was needed (v1.7.0)**

- Vanilla consumption invariant: `getPending` (findex 22577) = returns the `logs` element **only if the last element is `!played`**.
  `validatePending` (22580) = merely **marks that 1 entry as `played=true`** (no `pop`).
- One rest queues `logs=[A,B,C]` → **only C** shows as `?`, and consuming C leaves it as `played` → afterward `getPending` **stays null**
  → **A and B permanently inaccessible** = chain failure (save measurement: 3 per rest queued, only 1 `played`).
- Fix:
  - `getPending` = scan `logs` **from the back** and return the **first `!played`** (op count 25 / 75 bytes **unchanged**).
  - `removePending` (22579) = instead of a tail `pop`, **remove the element returned by `getPending()`** (`ArrayObj.remove`, op count 11 / 40 bytes **unchanged**).
  - In vanilla (1 per rest), only the last is `!played` → returns that 1 immediately = **behavior completely unchanged**.

**Freeze in the v1.8.0 release (bug)**

- Symptom (user report): loading `save000.dat` → **the game screen appears but is unresponsive**, **BGM keeps playing**.
- Cause (byte inspection): the release ZIP's (`confession-multifire.zip`, manifest v1.8.0) delta **result SHA = `9f510c6a…`** =
  a build where the **loop constant indices in `getPending`'s backward-scan loop were swapped**.
- Mechanism: in `OInt p1 p2`, **p2 is not a literal but a constant-table `c.ints` index** (measured `c.ints[:8] = [1, 0, 28, 9, …]` → `ints[0]=1`, `ints[1]=0`).
  By hand-placing `0x80,0x01` (= index 1 → value 0) in the "value 1" slot, every iteration became `reg3=0`, so
  `op14 'reg1 = reg1 − reg3'` **failed to decrement i → infinite loop**.
- Why a freeze: `getPending` is the **hottest path the UI calls every frame (`UnitThumb.syncConf`, findex 13783)** →
  an infinite loop **stalls the main thread** (unresponsive) ＋ BGM, being separately streamed, **continues** = exactly matches the report.

**v1.8.1 correction**

- The cause was not "the C2 feature" itself but a **"hand-written constant-index encoding mistake."**
- Corrected GETP_BYTES in `_v17_build.py` to the proper indices (`op3/op13 = index 1` (value 1), `op5/op15 = index 0` (value 0)) and
  added a **value assert** of `c.ints[ops[i]["p2"]]` to the build verifier to prevent recurrence.
- Rebuild result: `sha256(N) = b3412353…` (= **identical bytes** to v1.7.0), ZIP `confession-multifire.zip` **v1.8.1** (3219 bytes).
- Release result SHA decision table:

| ZIP | manifest ver | delta result SHA | Verdict |
|---|---|---|---|
| `confession-multifire.zip` (old) | 1.8.0 | `9f510c6a…` | **infinite loop (freeze)** — discarded |
| `confession-multifire.zip` (current) | **1.8.1** | **`b3412353…`** | **normal C2** |
| `confession-multifire-diag-c2off.zip` | 1.7.0-C2off | `65d671c2…` | normal (C2 not applied = v1.6.0 bytes) |

- Status: **v1.8.1 in-game no-freeze·chain `?` verification awaits user confirmation** (work log §13-42).

### 7-5. v1.8.1 **freeze recurrence** → real cause = missing backward-jump OLabel → **v1.8.2 correction**

The v1.8.1 of §7-4 (constant-index corrected, `b3412353…`) was released, but **the same freeze recurred** (unresponsive after load·BGM continues).
Static analysis (§7-4) says the two C2 functions are guaranteed to terminate and are inert in `save000`, yet a freeze occurs — a **contradiction** → we re-examined not the logic but a **byte-level invariant**.

**Decisive clue — backward jumps must target an `OLabel`**

- HashLink is **JIT-only** (no interpreter in the VM), and loop blocks are created with `split_block` + `prepare_loop_block` **only at `case OLabel:`**.
- A backward jump must target that `OLabel` (loop header) for the JIT's `seal_block_rec` to finalize the block.
- Measured: **all 22,891 backward jumps across all 59,299 vanilla functions target an `OLabel` without exception.**

| Build | Backward jumps | → `OLabel` | → non-label |
|---|---|---|---|
| vanilla | 22,891 | 22,891 | 0 |
| v17 (v1.8.1) | 22,892 | 22,891 | **1** — `getPending op16 OJAlways -11 → op6(OJSLt)` |
| v18 (v1.8.2) | 22,892 | **22,892** | **0** |

- v1.8.1's `getPending` backward-scan loop had `op16 OJAlways` targeting **`op6(OJSLt)` rather than an `OLabel`** — **the only violation in the entire bytecode**.
- Mechanism: because the loop header (op6) has no `OLabel`, the JIT cannot create a loop block and `seal_block_rec` fails →
  `jit_assert()` (= `hl_jit_error(...); hl_debug_break(); exit(-1);`, **always active** regardless of NDEBUG) → **main-thread stall** = freeze.
- §7-4's "swapped constant indices" was a **separate defect** in v1.8.0. v1.8.1 fixed that defect but **still violated this OLabel invariant**, so it still froze.

**Correction (v1.8.2)**

- Place an `OLabel` at the loop header `op6`, and reconstruct so that `op17 OJAlways -12 → op6(OLabel)` back-jumps. **Op count 25 / 75 bytes preserved.**
- Add `assert ops[6]=="OLabel"` to the builder `_v17_build.py` to block recurrence.
- Rebuild result: `sha256(N) = 16bd652f…`, ZIP `confession-multifire.zip` **v1.8.2**.
- Verification (`work\_now_bjump_v18.py`): v18's **all 22,892 backward jumps → `OLabel`** (non-label 0), `getPending ops[6]=OLabel`.
- Release result SHA decision table (§7-4 table updated):

| ZIP | manifest ver | delta result SHA | Verdict |
|---|---|---|---|
| `confession-multifire.zip` (old) | 1.8.0 | `9f510c6a…` | infinite loop (freeze) — discarded |
| `confession-multifire.zip` (v1.8.1) | 1.8.1 | `b3412353…` | C2 normal but **backward-jump OLabel violation → freeze** — discarded |
| `confession-multifire.zip` (v1.8.2) | 1.8.2 | `16bd652f…` | OLabel invariant restored (C2 + loop header OLabel) |
| `confession-multifire.zip` (current) | **1.9.0** | **`185daab6…`** | **`!` vanilla single + `?` multi-fire** |
| `confession-multifire-diag-c2off.zip` | 1.7.0-C2off | `65d671c2…` | normal (C2 not applied = v1.6.0 bytes) |

- Status: v1.8.2 is a prior version; the current v1.9.0's `!` single·`?` multi behavior was confirmed in-game in §7-7.

### 7-6. v1.9.0 — excluding exclamation-mark (`!`) chain-firing

When the user played the v1.8.2 release directly, the **multi-confession (question mark `?`) succeeded**, but
it was confirmed that the same patch also **chain-fired the camp's exclamation-mark (`!`) events** as a side effect.

**What the exclamation-mark (`!`) event is — personal-quest-type confession**

- There are two kinds of icons over camp companions. If a confession definition's (`$ConfessionsKind_Impl`) **`group == 1`, it is an exclamation mark (`!`)**, otherwise a question mark (`?`).
- The decision function = **`isGoalConfession` (findex 22615, `Confession.hx:231`)** — whether `group == 1`.
- `!` is registered by `Confession.giveGains` → **`GoalManager.add(..., GoalSource.PersonalQuest)`** = **per-companion personal quest (mini-quest)** in nature. Expiry `PersonalQuest_RestRange=[5,15]`, simultaneous-holding cap **`PersonalQuest_MaxSameTime=2`**.
- Therefore `!` should be **1 per companion**. If multi-fire gives one companion 2 `!`, **there are 2 quests to perform at once**, which is a problem (user report).

**Root cause — `?` and `!` share the gate cooldown decision**

- As in §4-5, the gate tail (op385~428) is **shared regardless of arg (=reg1)**. `!` candidates are collected only in the arg=true path (op41~135), but the **cooldown rejection (op392~394) uses the same instruction for both paths**.
- v1.6.0~v1.8.2 set op393 to `OBool 7 1` (reg7 always true), so **`!` and `?` were relaxed together**.

**Fix (v1.9.0)**

- Replace op393 with **`ONot reg7,reg1`** (file `0x1017FC1`, `03 07 00`→`15 07 01`, **3→3 bytes length-preserving**).
  - `arg==true` (`!`) → reg7=`false` = **same as vanilla** (keeps the 1-per-rest limit)
  - `arg==false` (`?`) → reg7=`true` = **cooldown ignored** (multi-fire preserved)
- reg1 is a **read-only argument never written** anywhere in the gate body (exhaustively confirmed with two tools) → safe.

**Verification (cross-checked with two tools)**

- `tools\hlb.py` (disasm): `393 ONot 7 1`
- `tools\hlbc\hlbc.exe` (`fn 58656`): `Confession.hx:242 393: Not reg7 = !reg1` / `394: Ret reg7`
- Build-side quadruple verification (VERIFY-1/2/3/3b) passed.

| Item | Value |
|---|---|
| Builder | `work\_v19_build.py` (VER=1.9.0) |
| `sha256(N)` | `185DAAB6C95F3B5169A983747E4C9690196595759FF921479A00813CE69F5BAF` |
| jbd | `1,094 bytes`, 17 segments |
| ZIP | `mods_jackob\confession-multifire.zip` (3,755 bytes) |

**Follow-up needed — the `?` stall symptom observed in an earlier long-resting test**

- User correction: they did not report a threshold condition of "occurs above 15 times." It means that in an earlier test, when they **rested a lot, roughly around 15 times**, they observed that the `?` which appeared early on stopped appearing afterward. The exact onset time or reproduction condition is unconfirmed.
- In this v1.9.0 test, over about 12 rests the `?` kept firing, so the same symptom was **not reproduced**. Therefore we do not conclude the earlier symptom is resolved, and we do not phrase it as a "15-times threshold bug."
- A possible cause hypothesis (unverified): candidates being exhausted by `hasLoggedDialog` (blocks duplicates among the recent 6), or the cumulative-counter baseline drifting. We will keep observing, including this non-reproduction result.

### 7-7. v1.9.0 in-game save verification and follow-up observation

The user compared `save001.dat`, saved after loading `save000.dat` and resting several times.

**Firing behavior**

| Item | save000 | save001 |
|---|---:|---:|
| Rest-number range | 4..228 | 4..240 |
| Confession history count | 109 | 118 |
| `!` history | 24 | 27 |
| `?` history | 85 | 91 |
| max `!` per rest | 1 | 1 |
| max `?` per rest | 1 | 2 |

- While the rest number advanced from 228 to 240, 9 new confessions were recorded: 6 `?` and 3 `!`.
- The new `?` fired 2 each at rest 229 and 240. The `!` fired 1 each at rest 229, 235, and 240, with no multi-fire of `!` in the same rest.
- All new logs are `played=True`. Items with `played=False` in `st.player.Confession.logs`, which `getPending` checks, number 0 in both saves, and the separate `log` field was also `[]`. Therefore, **no backlog of pending confessions was confirmed**.
- The history generation count increased from 5 in the previous 12 rest numbers (217..228) to 9 in this span. Since the event conditions and candidates differ in a single comparison, we cannot assert it as a causal effect of the patch, but we record that **total generation/save history can become larger**. The `logs` history count and the unprocessed queue are different metrics.
- The `?` stall symptom of the earlier long-resting test was not reproduced in this ~12-rest test. This is not a confirmed resolution, nor is it a 15-times-like threshold.

**Status**: v1.9.0's `!` single-keeping and `?` multi-fire confirmed. No pending-queue backlog. The past `?` stall symptom was not reproduced this time and is still being observed.

### 7-8. save002 additional comparison — distinguishing generation history from the pending queue

The user compared `save002.dat`, saved after completing the `ConfessionGoalCannibalRest` quest, with `save001.dat`.

| Item | save001 | save002 |
|---|---:|---:|
| Rest-number range | 4..240 | 4..241 |
| Confession history count | 118 | 120 |
| `!` history | 27 | 27 |
| `?` history | 91 | 93 |
| `played=False` | 0 | 0 |
| separate current `log` field | `[]` | `[]` |

- Comparing the stable `(restNumber, confID)` combinations of the two saves, save002's new records are only two in rest 241, `ConfessionRandomFriend` and `ConfessionRawFood`, both `?`. There is no new `!`.
- In save002, same-rest history is confirmed as 3 each at rest 229 and 240 and 2 at rest 241, with all 120 entries `played=True`. Therefore the unprocessed confessions at this save point are 0.
- The v1.9.0 bytecode was cross-checked with `hlbc` and `hlb.py`. `onAfterRest` calls `generate()` 3 times total (954 ops), and the gate does `ONot 7 1` to exempt only `?` from the cooldown. `getPending()` finds `played=False` from the end of the log, and `removePending()` removes that item. The patched SHA-256 is `185DAAB6C95F3B5169A983747E4C9690196595759FF921479A00813CE69F5BAF`.
- Therefore, the total history (`logs`) count rising from 118 to 120 is the result of 2 new confessions recorded in one rest, and is not evidence of a growing unprocessed queue. Increasing the generation count can make the total record grow faster, and in this sample all generated entries were processed.
- This result only demonstrates the queue state at the save point. It does not estimate the number of eligible candidates that were not generated or a long-term average backlog rate. save000~save002 all have the `cdbModified` tag, so it is not generalized as evidence from a pristine environment.

**Verdict**: In the observed save002, pending confessions are 0, and the patch increasing the history count is a normal result of the intended multi-fire. In this comparison, no side effect of the queue piling up further or `!` multi-fire appeared.

### 7-9. v1.9.1 — aligning the `giveGains` application target (C2b)

**Problem raised (user hypothesis → structurally confirmed)**

> "Could it be that, focusing only on increasing confessions to multiple, we didn't handle the later impact (follow-through) of the increased events?"

That was correct. We measured in the installed build (LIVE) the fact that **application (effect)** and **consumption (marking)** query the target via **different getters**:

| Path | Function | Target query |
|---|---|---|
| Consumption (marking) | `validatePending` (22580) | `getPending()` (22577) = logs **first `!played` from the back** |
| Application (effect) | `giveGains` (22588) op41 | `getLast()` (22575) = logs **fixed to the very end** |

- `logs=[A,B,C]`: the 1st (C) matches with `getLast==getPending==C`, but **the 2nd (B) has `getLast=C` while `getPending=B` → mismatch**.
- This mismatch does not exist in vanilla (`getPending==getLast`). It **arose after C2 was introduced (v1.7.0)**.

**Three-way comparison of "query the same" (decision basis)**

| Direction | Content | Evaluation |
|---|---|---|
| (a) Align consumption to `getLast` | `validatePending` marks via `getLast` | ❌ worst — recurrence of unconsumed entries becoming permanently inaccessible (orphaned) |
| **(b) Align application to `getPending`** | Resolve `giveGains`'s target via `getPending` | ✅ **adopted** — 1-byte substitution, vanilla behavior unchanged |
| (c) Pass the dialog-holding entry directly | Pass an explicit argument to both | ✅ correct but ❌ large patch scope (`validatePending` is `fun(1)` with an argument-ignoring structure, requiring a signature change) |

**Adopted (b)'s edit**

- Substitute `giveGains` func#55047 op41 (the `getLast()` call)'s findex operand from **22575 → 22577**.
- `enc_index(22575)`=`C0 00 58 2F`, `enc_index(22577)`=`C0 00 58 31` → **only the last 1 byte differs** = **length-preserving**.
- Edit location: file offset **`0x101B5FA`**, 1 byte `2F` → `31`.

**Verification (static)**

- Build-side quadruple verification (VERIFY-1/2/3/3b) passed. Assert that `giveGains` changes **only op41** (`p2`=22577) and all other op/debug/assigns are unchanged.
- Probe (`work/_probe_gg_target.py`): confirmed that `getLast`/`getPending` references inside `giveGains` are **only op41**, and confirmed the substitution point and length preservation.
- Versus vanilla (`CE218FEB…`) and v1.9.0, giveGains is unchanged apart from this 1 byte.

| Item | Value |
|---|---|
| Builder | `work\_v191_build.py` (VER=1.9.1) |
| `sha256(N)` | `EEDDA1344F5A25D0842C2F7F3D69258CE3872A3D4C3A79458A32D03957D9C817` |
| `len(V)` → `len(N)` | `19,250,939` → `19,251,240` (**+301**) |
| jbd | `1,113 bytes`, 19 segments |
| ZIP | `mods_jackob\confession-multifire.zip` (4,259 bytes) |

**Status**: Static verification complete. First in-game check complete — **no problems** (2026-12-01). Awaiting re-report if multi-fire (2+ `?`)/the 55th's "event not ending" is reproduced.

### 7-10. v1.10.0 — rebuild for the new version (v1.0.49836, Knights of Fardensa)

The game was updated to **v1.0.49836**, the HashLink bytecode rose **v4 → v7**, function `findex` values were **fully relocated**, and a **per-function `lname` (UINDEX) 1 byte** was added after each function's ops and before its debug. This mod was rebuilt as **v1.10.0** by **re-identifying the 5 target functions** and re-deriving the edited bytes. **The fix semantics are fully identical to v1.9.1.**

**New-version findex mapping (old → new)**

| Function | Old findex | New findex |
|---|---|---|
| `CampFire.onAfterRest` | 36622 | **18221** |
| confession eligibility gate closure | 58656 | **56899** |
| `Confession.getLast` | 22575 | **56883** |
| `Confession.getPending` | 22577 | **56885** |
| `Confession.removePending` | 22579 | **56887** |
| `Confession.validatePending` | 22580 | **56888** |
| `Confession.hasLoggedDialog` | 22582 | **56890** |
| `Confession.getTriggerableEvents` | 22583 | **56900** |
| `Confession.generate` | 22584 | **56904** |
| `Confession.tryCreateConfession` | 22586 | **56909** |
| `Confession.giveGains` | 22588 | **56929** |

**Vanilla value changes (old → new)**

| Item | Old | New |
|---|---|---|
| `ints[:10]` | `[1, 0, 28, 9, …]` (value1=idx0 / value0=idx1) | `[1, 16, 255, 8, 24, 0, 28, 9, 10, 65536]` (value1=**idx0** / value0=**idx5**) |
| `onAfterRest` nops / nregs | 952 / 80 | 980 / 82 |
| gate nops / nregs | 429 / 63 | 422 / 62 |
| gate cooldown op | op393 | **op386** (shift −7) |
| gate-relaxation file offset | `0x1017FC1` | **`0x11C61D7`** |
| `giveGains` substitution file offset | `0x101B5FA` | **`0x11C9BD4`** |

**HL v7 pitfall — header `file_size` (offset 4)**

- The new-version `hlboot.dat` has an HL **v7** header: `"HLB"(3) + version(1) + file_size(i32, offset 4) + build_id(16)`.
- When the insertion (+14 bytes, final net **+309**) grows the file length, you **must update the `file_size` at offset 4**. **If not updated, the game won't launch.**
- The builder updates it automatically: `file_size 21730075 -> 21730384` (§6-2 build output).
- HL v7's **per-function `lname` (UINDEX)** and the assign entry's `cc` (`cc+1`) field addition must also be reflected when re-encoding debug/assigns.

**Result**

| Item | Value |
|---|---|
| Builder | `work\_conf49836_build.py` (VER=**1.10.0**) |
| `sha256(V)` | `6316FE3D03B938DD75B8E05F235862BC198EE9DBA030806143F1EB6073A4A7BE` |
| `sha256(N)` | `8D8014A21D7E2A4A70F82FD5AFC3EFB885A8EC9EED5985B6927052605994ACFD` |
| `len(V)` → `len(N)` | `21,730,075` → `21,730,384` (**+309**) |
| jbd | `1,237 bytes`, 21 segments |
| ZIP | `mods_jackob\confession-multifire.zip` (**3,753 bytes**, v1.10.0) |

**In-game verification**: **working confirmed** on the new version (2026-12-11) — `!` single preserved · `?` multi-fire · save-load normal. The fix semantics are identical to v1.9.1 (§7-9).

---

## 8. Safety / Rollback

1. **Minimal invasion.** Changes = `onAfterRest` (+14 bytes), eligibility gate closure (**3 bytes**, `?`-only `ONot`), C2 rewriting `getPending`/`removePending` (**length-invariant**), C2b substituting `giveGains` op41 findex (**1 byte**, `getLast`→`getPending`). All other functions unchanged (VERIFY-1).
2. **Consumer-side touch (C2) = v1.7.0 caveat.** Up to v1.6.0 we did not touch the consumption logic, but for chain firing, v1.7.0 rewrote `getPending`/`removePending` **length-invariantly**. `patchSaves`/`syncConf`/`validatePending` remain untouched. → Because the consumer side is the **hottest path**, **byte-level SHA verification is essential** (the v1.8.0 freeze was exactly a constant-index encoding mistake at this point, §7-4).
3. **Finiteness.** 0/1 per call, 3 total → no infinite pending queueing. The cap (3) is unchanged even with the gate relaxation.
4. **Application safeguard.** The JACKOBBD1 header includes a **baseline SHA-256** → application to a different version is refused.
5. **Backup/rollback.** Unticking the mod in WTMM and pressing **Apply Changes** restores vanilla (`6316FE3D…`).

---

## 9. Lessons / Pitfalls

- **"Increasing calls" and "fixing consumption logic" are different risk grades.** The former ends finitely in a low-frequency path (rest),
  but the latter is the **hottest path running every frame**, so the slightest deviation causes desync/infinite loops. → Touch consumption logic **only when truly necessary, under length-invariance + SHA verification** (unavoidable in v1.7.0, §7-4).
- **`OInt`'s p2 is not a literal but a constant-table `c.ints` index.** A hand-written `0x80,0x01` is not "value 1" but "index 1"
  (measured `ints[0]=1, ints[1]=0` → values swapped). → After patching, always check with a **`c.ints[ops[i]["p2"]]` value assert** (the direct cause of the v1.8.0 freeze).
- **An infinite loop in the hottest path manifests as "freeze (unresponsive) ＋ BGM continues."** When the per-frame UI (`syncConf`) falls into an infinite loop,
  only the main thread stalls, and audio, being separately streamed, keeps playing — this symptom combination is the fingerprint of a "hottest-path loop."
- **Bytecode patches must also consider register liveness.** If the inserted op writes only to a **dead register** (here reg17),
  the existing branch (reg78 null-check) is untouched and the semantics are preserved.
- **The safety of repeated calls comes from guards inside the target function.** `generate` produces **different results, not duplicates**, on repetition,
  thanks to `hasLoggedDialog` (recent 6) — it's not that "loops are dangerous" but that **"loops without guards are dangerous."**
- **If you need a length-changing delta, use `JACKOBBD1`.** The JSON method (`JACKOB_BINARY_DELTA_V1`) has an **equal-length hunks** constraint and
  cannot be used for command insertion (length increase).
- **Judging the cause from "call count" alone is wrong.** v1.5.0 was still 1 per rest even after increasing `generate` calls from 3 to **20**.
  The bottleneck was **not the call site but the eligibility gate inside the target function** (closure 58656).
  → **Before increasing, first measure whether the target actually passes.**
- **A single gate can be shared by multiple event kinds.** The gate tail (cooldown rejection) is **shared** by `?` and `!`, so
  making "cooldown neutralization" **unconditionally true** relaxes **all kinds together**. You must **narrow by the branching argument (arg=reg1)** to which kind you are targeting
  (v1.8.2 → v1.9.0 correction, §7-6). → When relaxing a gate, **first check "who shares this decision."**
- **"Merely increasing generation" is not the end — if the paths handling a single event are scattered across multiple functions, you must check whether each path points to the 'same element.'**
  If consumption (`validatePending`) and application (`giveGains`) query the target element via **different getters** (`getPending` vs `getLast`), then with multiple queued it **silently diverges from the 2nd onward**
  (in vanilla's 1 entry the two getters coincide, so it doesn't surface). → In multi-fication patches, **first compare "how many query sides there are, and whether they see the same element"** (v1.9.1, §7-9).
- **Practical tip for length-preserving substitution.** findex is a varint, but if the value is in the same digit-width range (e.g., the 4-byte form `0x2000~0x3FFF`), **only the low 16 bits differ**, so changing only the last 1 byte suffices.
- **When a game update raises the HL bytecode version, `findex` is fully relocated.** In v4→v7 the function numbers changed wholesale (e.g., `onAfterRest` 36622→18221), invalidating **all** previous findex values and offsets →
  when the version rises, **re-identify the 5 target functions by name (`owner`)** and re-derive the edited bytes from scratch (§7-10).
- **If you don't update the HL v7 header's `file_size` (offset 4), the game won't launch.** When an insertion grows the file, you must write the new length to the header's `file_size` (§7-10, `21730075 → 21730384`).
  In addition, HL v7 adds a per-function `lname` (UINDEX) and an assign `cc` field, which must be reflected together when re-encoding debug/assigns.

---

## Appendix A. Related files / tools

| File | Description |
|---|---|
| `mods_jackob\confession-multifire.zip` | **Final mod** (v1.10.0, new-version v1.0.49836) — C1 + gate relaxation (`?`-only `ONot`) + C2 + loop header OLabel + **C2b giveGains target alignment**. Behavior is identical to v1.9.1 |
| (old release v1.9.1) | Old-version (v1.0.48274) final mod — unusable on the new version |
| `work\_conf49836_build.py` | **Final builder** (v1.10.0, new-version) — re-identify 5 functions by name + gate substitution + C1 insertion + C2/C2b + jump relocation + HL v7 `file_size` update + JACKOBBD1 + quadruple verification + ZIP (VER=**1.10.0**) |
| `work\_conf49836_hlboot_patched.dat` | v1.10.0 patched N (SHA = `8d8014a2…94acfd`) |
| `work\_conf49836_delta.jbd` | JACKOBBD1 delta (1237 bytes, 21 segments) |
| `work\_conf49836_analysis.py` / `_conf49836_analysis.txt` | New-version target functions·gate candidates·`ints`/offset analysis (§3-1·§4) |
| `work\_conf49836_names.py` | New-version function name (`owner`) → findex lookup (§7-10 mapping) |
| `work\_conf49836_dump.py` / `_conf49836_offsets.py` | New-version function op dump / file offset derivation |
| `work\_conf49836_docprobe.py` / `_conf49836_docprobe2.py` | §4~§5 canonical-value extraction (op index·nregs·file offset·reg liveness) |
| `work\_conf49836_gate.txt` | Eligibility gate closure (**56899**) disassembly (§4-5) |
| `work\_conf49836_onAfterRest.txt` / `_conf49836_getPending.txt` / `_conf49836_removePending.txt` / `_conf49836_giveGains.txt` | Per-function disassemblies of the new-version targets |
| `work\_conf49836_getLast.txt` / `_conf49836_validatePending.txt` / `_conf49836_getTriggerableEvents.txt` | New-version reference function disassemblies |
| `work\_v16_build.py` | Builder (old v1.6.0) — 1-byte gate substitution + C1 insertion + jump relocation + JACKOBBD1 delta + quadruple verification + ZIP |
| `work\_v16_hlboot_patched.dat` | Patched N (N SHA = `65D671C2…7F67D`) — v1.6.0 = C2off |
| `work\_v16_delta.jbd` | JACKOBBD1 delta (924 bytes, 11 segments) |
| `work\_v17_build.py` | Builder (v1.8.2) — gate substitution + C1 insertion + C2 (`getPending`/`removePending`) rewrite + **loop header OLabel + `assert ops[6]=="OLabel"`** + constant-index value assert + JACKOBBD1 + ZIP (VER=**1.8.2**) |
| `work\_v17_hlboot_patched.dat` | v1.8.1 patched (C2 normal but **backward-jump OLabel violation → freeze**, SHA = `b3412353…`) |
| `work\_v18_hlboot_patched.dat` | v1.8.2 good build (loop header OLabel reconstructed, SHA = `16bd652f…`) |
| `work\_v19_build.py` | Builder (old v1.9.0) — modifies the gate to **`ONot 7 1` (`!reg1`)** (`?` only) + C1 + C2 + loop header OLabel + JACKOBBD1 + quadruple verification + ZIP (VER=**1.9.0**) |
| `work\_v19_hlboot_patched.dat` | v1.9.0 patched N (SHA = `185daab6…5baf`) |
| `work\_v19_delta.jbd` | JACKOBBD1 delta (1094 bytes, 17 segments) |
| `work\_v19_gate_verify.py` | Gate-edit verification — cross-check of op393 bytes/length/reg1-unwritten (§7-6) |
| `work\_v191_build.py` | Builder (old v1.9.1) — v1.9.0 + **C2b (giveGains op41 `getLast`→`getPending` 1-byte substitution)** + JACKOBBD1 + quadruple verification + ZIP (VER=**1.9.1**) |
| `work\_v191_hlboot_patched.dat` | v1.9.1 patched N (SHA = `eedda134…d9c817`) |
| `work\_v191_delta.jbd` | JACKOBBD1 delta (1113 bytes, 19 segments) |
| `work\_probe_gg_target.py` / `_dump_givegains.py` | (old) Confirm `giveGains` (22588)'s `getLast`/`getPending` reference op41 + verify substitution point (0x101B5FA) length preservation (§7-9) |
| `work\_now_bjump_v18.py` | Full backward-jump scan — verify all backward jumps of VAN/v17/v18 target an `OLabel` (§7-5) |
| `work\_v17_zipcheck.py` / `_gt_out.txt` | Per-release ZIP delta result SHA·manifest verdict / 5-way (vanilla·v16·v17·v18·inst) getPending ground truth |
| `work\_diag_build.py` / `_diag_parse.py` | Diagnostic patch (20 calls) builder / save001·save002 log comparison (§3-1) |
| `work\_c1_build.py` / `_c1_verify.py` | v1.5.0 builder / E2E verification (reference) |
| `work\_hlb_enc.py` / `tools\hlb.py` / `tools\hlbc\hlbc.exe` | op encoder / hlboot parser / hlbc disassembler (with source-line comments) |
| `work\_v2_onafterrest.txt` | (old) Vanilla onAfterRest disassembly (op0~951) |
| `work\_g_55016.txt` | (old) Eligibility gate closure (58656) disassembly (op0~428) |
| `work\_g_generate.txt` | (old) `generate` (22584) disassembly |
| `work\constant.json` | `Confession_RestRange = [2,3]/0.5` (basis for the gate lower bound) |
| `work\_d_hasLoggedDialog.txt` | (old) `hasLoggedDialog` (22582) — basis for duplicate prevention |
| `work\_callers_generate.txt` | Confirms `generate`'s caller = `onAfterRest` |
| Documents\고백_다양성_조사.md | 35th — identifying the cause of degraded confession diversity (background) |
| Documents\작업일지.md | §13-38(35th) / §13-39(36th) / §13-40(37th) / §13-42(39th) / §13-43(40th) / §13-44(41st) / §13-45(42nd) / §13-60(56th) / §13-97·99·102(92nd, new-version) |

---

*Created: 2026-11-27 (37th — Confession Multi-Fire v1.6.0, eligibility gate relaxation + C1 build·static verification)*
*Updated: 2026-11-28 (39th — C2 consumer side introduced (v1.7.0) → v1.8.0 infinite-loop release identified → **v1.8.1 correction**, §7-4)*
*Updated: 2026-11-28 (40th — v1.8.1 freeze **recurrence** → cause = missing backward-jump `OLabel` (HashLink JIT) → **v1.8.2 correction**, §7-5)*
*Updated: 2026-11-29 (41st — v1.8.2 in-game: multi-confession success / **exclamation mark (`!`) chain-firing** → gate modified to **`?`-only `ONot`** → **v1.9.0** build (`185daab6`))*
*Updated: 2026-11-29 (42nd — save000/save001 comparison: `!` single + `?` multi confirmed, no unprocessed queue. The `?` stall symptom after long resting was not reproduced this time, threshold unconfirmed, §7-7)*
*Updated: 2026-12-01 (56th — **v1.9.1:** the issue where, in multi-fire, 'application (giveGains)=`getLast`' and 'consumption (validatePending)=`getPending`' mismatched was aligned via a 1-byte substitution of `giveGains` op41 (`getLast`→`getPending`). Static quadruple verification passed (`eedda134…`), **first in-game check: no problems**, §7-9)*
*Updated: 2026-12-11 (92nd — **v1.10.0: rebuild for the new version (v1.0.49836, Knights of Fardensa).** The game update raised HL v4→v7 and fully relocated function `findex` → re-identify the 5 target functions by name (`onAfterRest` 36622→18221, gate 58656→56899, `getPending` 22577→56885, `removePending` 22579→56887, `giveGains` 22588→56929) and re-derive the edited bytes. Reflected the `ints` table·op shift·HL v7 `file_size` header pitfall. **Fix semantics identical to v1.9.1.** Builder `_conf49836_build.py`, `sha256(N)=8d8014a2…`, jbd 21 segments/1237B, ZIP 3,753B. **In-game working confirmed**, §7-10·§9)*
