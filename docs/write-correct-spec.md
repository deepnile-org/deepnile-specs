# Write and correct: specification (draft 3, 16 Nov 2026: section 10, the pipeline; 10.6 the head in full)

## ملخص بالعربي
- **الفكرة (المؤسس وافق يتجرب على الصغير، 15 نوفمبر):**
  - جهاز اللي بيسأل شايل **كاتب**: نسخة مضغوطة من نفس الموديل.
  - الكاتب **بيكتب على طول ومبيستناش**.
  - الشبكة شايلة **المراجع**: الموديل الكامل. بيراجع اللي اتكتب في دفعات من وراه.
  - عند أول كلمة مختلفة، الكاتب بيرجع للنقطة دي، وبياخد كلمة المراجع، ويكمّل منها.
- **اللي بيظهر للمستخدم:** الكلام اللي المراجع وافق عليه بس. يعني النص النهائي هو إجابة الموديل الكامل بالحرف. اتختار ده عشان المستخدم ميشوفش كلمة بتتغير قدامه.
- **الفرق عن المخمّن العادي:**
  - المخمّن العادي بيقف كل 2–3 كلمات لحد ما المراجعة تخلص.
  - هنا الكاتب بيكتب وهو مستني، والسلسلة بتلاقي الدفعة الجاية جاهزة أول ما تخلص.
  - الوقفة الوحيدة بتحصل عند كلمة مختلفة.
- **ده مش PipeInfer اللي اتقفل (ج64b، 68i، 69):**
  - هناك المخمّن كان MTP، ومحتاج حالة الموديل الطازة، فخمّن أوحش وهو مستني.
  - هنا الكاتب موديل لوحده، ومش محتاج حالة الموديل الكبير.
  - **الخطر اللي فاضل من هناك:** الشغل جوه وقت الانتظار ممكن يأخّر رد الماك، وده اللي حصل في ج69. ده أول حاجة بتتقاس.
- **المرحلة الأولى:** نموذج معمل في سيرفرنا (llama-server) على الـ0.8B. ده **اختصار معمل، متسمّي كده**. مكانه الحقيقي رأس طبقة الكتل (mt-block)، بعد ما يثبت.

## 1. Scope
- One answer of one person, greedy (temperature 0). The **head** is the asking person's device.
- The **writer** W is a smaller copy of the same model family on the head. For example, a Q2_K/Q3_K_M copy of the 35B, or the 0.8B in a lab test. It shares the target's word list.
- The **checker** C is the full model on the chain: the head's own layers and the members.
- Sampling with temperature > 0 is out of scope for draft 1.

## 2. Terms
- **Confirmed prefix P:** the words C has produced. P only grows, except when a request is cancelled.
- **Written tail T:** W's words after P, not yet confirmed. T = t1..tn.
- **Batch B:** the first b words of T sent to C as one step. It holds b+1 rows: the last confirmed word, then t1..tb.
- **Lead L:** the most words W may write ahead of P. It bounds wasted work and memory.

## 3. States (per answer)
- **WRITING:** W appends to T while T's length is below L, and C is idle or busy.
- **IN_FLIGHT:** one batch is with C. W keeps writing during this state.
- **RESOLVE:** C's result has arrived. The head compares C's word at each row with T.
- **DONE:** an end word is confirmed, or the word limit is reached.
- **FALLBACK:** W is gone, unhealthy or useless. The answer goes on with the chain's normal guesser (MTP) or none.

## 4. One step
1. If C is idle and T is not empty, send batch B = first min(b, |T|) words. State: IN_FLIGHT.
2. While IN_FLIGHT, W writes until |T| = L, then waits. W never touches C's state.
3. RESOLVE, with C's words c1..c(b+1):
   - Find the first i with c_i ≠ t_i.
   - **No mismatch:** P += t1..tb + c(b+1), the bonus word. T drops its first b words. If T's next word ≠ c(b+1), apply the mismatch rule below at that point.
   - **Mismatch at i:** P += t1..t(i-1), c_i. T is cleared. C rolls back the rows after i (its recurrent snapshots, round 214's patch). W restores to P's end (its checkpoint, then re-reads the kept words) and goes on from c_i.
4. Only P is shown to the user.

## 5. Invariants (each checked by the suite in section 8)
- **I1:** P equals the checker's own greedy output, word for word. Allowed difference: the same near-tie effect a batch of rows already has (round 92h). The suite compares against C's plain run with the same batch shapes.
  - *The line (decision 100, 16 Nov; one rule for every setting that changes the rows a step, the plain run always the
    reference: decision 103, 17 Nov; widened by decision 199, 20 Nov):* a difference is allowed only at a word where P's
    word is less than 0.10 below the plain run's most likely word at that step: p(top) - p(P's word) < 0.10, on the plain
    run's own probabilities (one row a step, no guesser). Any word, whatever its rank: the second, the third, a lower
    one. 0.10 is the gap the founder accepted on 12 Nov (round 92h: 36% against 26%). Anything else is a fault: the
    quality rule stands beyond the line (a word 0.10 or more below the plain run's top stops that piece and goes to the
    founder). Each run reports the number of such words and each one's distance.
    - *Before decision 199* the line had a second condition: the plain run's two most likely words less than 0.10 apart,
      "and only when P's word is the second of them". Rounds 342-350 measured what it left out: at a many-way near tie
      the one-step-at-a-time shapes take a third word (PJ2's and PJ2i's words 19, 20 and 25, where the plain run's top
      two were 0.0403, 0.0001 and 0.0182 apart). A word inside the old line is inside the new one (the second word's
      distance is the top two's gap); the new one adds the lower ranks, each by its own distance.
  - *How the line is checked (plan 07's 07.1, M252; 18 Nov; the word's own distance: round 355, decision 199 (1), 24
    Nov):* the reference is the plain run (one row a step, MT_BLOCK_GAPS=1). A run under test gives its words P. A
    **forced plain run** (MT_BLOCK_FORCE=<P's out file>) is a plain run that takes P[i] at every position i while it
    prints the plain choice there (top1), the second (top2), their gap and, where P[i] is not top1, P[i]'s own distance
    below top1: so every position is judged on P's own beginning, after P's first difference too, not only the first one.
    - **The distance** of a word w on a step's row: d(w) = p(top1) - p(w), the two words' shares of that one row (the
      softmax over the whole word list, in doubles, the same sums as the gap's). d(top1) = 0; d(top2) is the gap; no
      other word is nearer the top than top2; a word that ties top1 (the same number, a later id) has d = 0; a word
      outside the word list has d = 1, above every line (force_parse refuses such a file first: the function is total).
    - A **changed word**: P[i] != top1. It is allowed iff d(P[i]) < 0.10, whatever its rank (decision 199). Each one is
      reported (position, P[i], its distance, top1, top2 and the top two's gap).
    - The lines. GAP stays `GAP <step> <position> <gap> <top1> <top2>` in every run, plain or forced (07.1 appended the
      two ids: old readers unchanged). A forced word that is not top1 prints `FORCED <step> <position> <top1> <forced>
      <distance>`: round 355 appended the distance, four decimals as the gap (a reader of the first four fields is
      unchanged; the line needs no MT_BLOCK_GAPS). A distance of 0.09995 or more prints 0.1000 and is not allowed: the
      print errs to the strict side, as the gap's did. top1 and the distance are that step's own row's (so a replayed
      step says its line again from the replay's row, as GAP does; the judge takes the last line a position).
    - Why FORCED's field and not GAP's: the distance belongs to the forced word, which only FORCED names. GAP keeps one
      meaning and one shape in every run, so no reader of a plain run's lines has a second shape to know; a forced word
      that is top1 needs no number (0).
    - **A head before v2.139** prints FORCED without the distance. The judge then knows one distance only, the second
      word's (it is the gap: a definition, not an estimate), and judges that word by it; a changed word of another rank
      has no distance there and is not allowed (said: "no distance"). So an older head's verdicts are the old line's,
      never looser; a suite before round 355 on a v2.139 head reads GAP alone and judges by the old line, never looser.
    - Failure cases: MT_BLOCK_FORCE with a writer, MTP or MT_BLOCK_SPEC: refused at the start (one line, exit 1); a file
      with no `TOKENS ` line, one with no word, or a word outside the model's word list: refused at the start; an end
      word inside P before its end: the forced run stops there and the check fails ("P ends early"). After P's last word
      the forced run stops (it has nothing more to judge). The forced run's own lines disagreeing (a changed word with no
      FORCED line; a FORCED line naming another top1 or another word than GAP's and P's; a FORCED line where P took
      top1; the second word's distance not the gap; a distance under the gap): the check fails and says which (PL-I9): a
      fault of the check's, never read as a word inside or outside the line.
    - Invariant **PL-I8**: a forced run's top1 equals the plain run's words before P's first changed word (the forced run
      and the plain run read the same rows up to there).
    - Invariant **PL-I9** (round 355): a forced run's FORCED lines are exactly P's changed words: one at every position
      where P[i] is not GAP's top1 and at no other, naming GAP's top1 and P[i]; its distance is never under GAP's gap
      there, and is the gap where P[i] is top2 (each within the print's last digit, 0.0001).
    - Named: MT_BLOCK_FORCE, the GAP line's two ids and FORCED's distance are test switches and test output, as
      MT_BLOCK_GAPS and MT_BLOCK_TOKENS. The line itself (0.10) is the judge's (the suite's PJ_NEAR), not the head's: the
      head says numbers, never a verdict.
    - **As built (mt-block v2.51, 18 Nov):** tools\mt-block\patches\r07-1-gapids.py. One helper, top_two(), gives both gap
      blocks the gap exactly as before (the same doubles) and the two ids; force_parse() reads the file's `TOKENS ` line
      (the selftest checks both). The force is applied in the plain path only, after the GAP line and before the journal's
      line, so the journal, the text and the next step's row all hold the forced word. The forced run's last step is the
      one that takes P's last word (`gen > n_stop`, n_stop = min(n_gen, |P| - 1)). The test's side is
      tools\mt-block\suite\test_pipe_head.py (NEAR 0.10, forced(), judge(), PL-I8).
    - **As built (mt-block v2.139, round 355, 24 Nov; decision 199 (1)):** tools\mt-block\patches\r157-dist.py. NEW
      top_dist(row, n, w), pure: p(top) - p(w) by top_two()'s own sums (the same order, the same doubles); top_two() and
      both GAP lines untouched. The forced step reads its row's top again (argmax) and prints FORCED with top_dist() of
      the forced word; a selftest line "(round 355, decision 199)" in the exit code (the top and a tie 0, the second
      word's the gap, a third and a fourth by their own shares, outside the list 1, a three-way near tie's third word
      0.06 and a far second 0.12). The judge is the suite's (tools\mt-block\patches\r157-suite.py): pj_fdist() reads the
      FORCED lines, pj_judge() is pure (the changed words, each by its own distance; PL-I9; a head before v2.139),
      pj_forced() calls it for PJ2, PJ2i, NT2, GK2, GK4 and Z1q; NEW case FD0 runs pj_judge() and pj_fdist() on made
      lines (no model). Not changed, named: test_pipe_head.py's judge() (the writer's cases, withdrawn by decision 105,
      and its MTP cases) still holds the line before decision 199 (the second word only): stricter, never looser.
- **I2:** |T| ≤ L at all times.
- **I3:** C never holds a word that is not in P or in the batch in flight.
- **I4:** after RESOLVE, W's state equals W having read exactly P.
- **I5:** every word of P was either checked by C or is C's own word.
- **I6:** nothing W wrote is shown before C confirms it.
- **I7:** a cancelled request leaves C and W with no state of it.

## 6. Failure cases
- **W slower than C** (for example a weak device): T is often empty when C becomes idle. The head measures it, and if W does not keep ≥ b words ready on most steps, it moves to FALLBACK (MTP).
- **Low agreement:** a mismatch in the first two rows on most steps means W adds cost. The head lowers b, down to b = 1, and moves to FALLBACK under a set rate (to be measured).
- **Work in the wait delays C's answer** (round 69's finding): measured as the hello and the step time with and without W running. If it delays, W runs at a lower priority or on another device of the person's.
- **A member leaves during IN_FLIGHT:** the chain's own rules apply (shadow, round 158). The batch is resent. T is kept.
- **W crashes:** FALLBACK. P is unaffected (I6).
- **An end word in T:** W stops writing. C must confirm it.
- **Context limit:** L is cut so that P + T stays inside the context.

## 7. Parameters (draft 1; each to be measured)
- b (batch words): 3-8.
- L (lead): 2b.
- W: same tokenizer, greedy.
- One batch in flight. A second batch in flight is a later version: it needs C to roll back beyond one batch.

## 8. Tests (automatic, after every change)
- **T1:** a fake checker that is the writer itself (100% agreement): P = W's output. Steps ≈ |P| / (b+1).
- **T2:** a fake checker that disagrees at chosen positions: P = the fake checker's output exactly (I1, I5), and T's bound holds (I2).
- **T3:** the real 0.8B checker on the chain with the 0.8B writer: P equals the checker's plain greedy run with the same batch shapes (I1).
- **T4:** cancel mid-flight: nothing left (I7).
- **T5:** W killed mid-answer: the answer completes in FALLBACK, P unchanged up to that point.
- **T6:** speed: words/s against the chain's MTP (round 204b's S3) on the same minutes. The registered number of the round.

## 9. The lab prototype (a named shortcut)
- **Where:** llama-server (our build). The separate guesser path (draft-simple + patch_mt_r214) does the rollback.
- **The new part:** while the target's step waits for the Mac, the writer goes on writing into a queue. It uses the server's existing wait hook (round 69q's LLAMA_MT_AHEAD place). On the next step, the draft is taken from the queue instead of written then.
- **Not in the prototype:** FALLBACK automation, T4-T5. Those are for the real version in mt-block's head.

## 10. The pipeline: several steps in flight (draft 2, 16 Nov; the founder said "start", the model session; round M250)
### ملخص بالعربي
- **الفكرة:** وهو مستني رد الخطوة n، الرأس بيبعت الخطوة n+1 من تخمينات الكاتب، على فرض إن الخطوة n هتتقبل كلها. كده
  الأجهزة ما بتستناش بعض، والمحاكي (tools\r244\pipesim.py) متوقع +43% على الـ0.8B.
- **لو الخطوة n طلع فيها غلط:** الخطوة n+1 بتتلغي، والرأس بيبعت خطوة جديدة من أول الخطوة n، فيها الصفوف اللي اتقبلت
  تاني والكلمة الصح. العضو بيرجع لنسخة حالته اللي قبل الخطوة n.
- **ده مش PipeInfer اللي اتقفل:** المخمّن هنا الكاتب المنفصل. MTP محتاج حالة الموديل الطازة، فما ينفعش يكتب قدّام.
- **البروتوكول تقريباً زي ما هو:** "خطوة عند pos0 بتمسح كل اللي بعدها" موجودة. الجديد: العضو بيقول في الـHELLO_OK قد
  إيه نسخة يقدر يحتفظ بيها (inflight).

### 10.1 Terms
- **D:** the most steps in flight for one answer (draft 2: D = 2; D = 1 is section 4's).
- **Step k:** its first position p_k, its rows (b_k + 1), its msg_id. Steps in flight are ordered by k.
- **The assumed prefix A_k:** what step k assumes: P plus every row of the earlier steps in flight, each assumed
  accepted, and the writer's guess for each earlier step's bonus word.
- **A copy:** a member's (and the head's own layers') recurrent state saved before it computes a step. Attention
  layers need none: their cache is per position.

### 10.2 States (per answer; section 3's, and)
- **PIPELINED:** k steps in flight, 1 <= k <= D. W writes on while T holds less than L.
- **CANCELLING:** a mismatch was found in step j; every step after j in flight is cancelled (its answer ignored by
  msg_id when it comes), and nothing new is sent until the rollback step (10.3) is queued.
- The writer: section 4's rules, plus: it may write past the end of a step in flight (for the next one) only within L.

### 10.3 One answer's steps
1. **Send:** if fewer than D steps are in flight and T holds at least one word beyond the last step in flight, send the
   next step: its rows are the writer's words after A_k's end (the first row is the writer's guess for the previous
   step's bonus word). Its pos0 is the end of A_k.
2. **An answer arrives for step j** (always the oldest in flight: members answer in order):
   - **No mismatch in step j, its bonus word equal to the writer's guess (the next step's first row):** P += step j's
     rows and the bonus; step j leaves the flight; the next step stays valid.
   - **No mismatch, but the bonus word differs from the next step's first row:** P += step j's rows and the bonus;
     every later step is cancelled; the next step is sent at pos0 = P's end (it starts with the bonus word). P's end
     is the cancelled step's own start, so for the member it is a rollback to its latest step's start (the copy
     there): no row is sent twice.
   - **A mismatch at row i of step j:** P += step j's rows before i and the checker's word at i; every later step is
     cancelled; the rollback step is sent at **pos0 = p_j** (the start of step j): its rows are step j's accepted rows
     again, then the checker's word, then the writer's new words. The member restores its copy from before step j,
     drops everything from p_j on, and reads the rows again.
   - W restores to P's end (section 4, I4).
3. **Why from p_j and not from the mismatch:** the member's attention layers could drop from the mismatch alone, but
   its recurrent layers hold no per-row state for an older step (round 214's snapshots cover the last call only). A
   copy per step in flight is small (rows x width are resent, a few KB); a copy per row would not be.

### 10.4 Messages (MTB2, almost unchanged)
- **HELLO_OK** gains **inflight** (the copies the member keeps: 1 = today's members). A head pipelines with a member
  only up to its inflight; with members of different inflight values, the smallest.
- **STEP** is unchanged. Its pos0 is either the session's end (an append) or the pos0 of one of the member's last
  inflight steps (a rollback to it). Anything else: ERROR(ROLLBACK_REFUSED), as today for a rollback the member cannot do.
- **ANSWER** is unchanged: its msg_id says which step it answers; the head drops answers of cancelled steps.
- No CANCEL message: a sent step is computed anyway (it is cheaper than a round trip to stop it), and the rollback step
  that follows undoes it.

### 10.5 The member (mt-block's member_compute)
- Before each step: save the recurrent state's copy, tagged with the step's pos0; keep the last inflight copies. Exactly:
  a free copy is used first; when none is free, the new copy replaces the one with the **smallest tag** (the oldest
  step: the steps in flight are always the session's latest inflight steps, so the oldest copy belongs to a step the
  head has already accepted). A rollback to a tag drops the copies with larger tags (their steps are gone). A new
  session (or a clear) frees all of the session's copies. (M250b found the first code's plain rotation wrong: its
  turn was not reset with the session and skipped the freed copies, so a new session's third step overwrote the copy
  of its second, the one still in flight: ROLLBACK_REFUSED.)
- A STEP whose pos0 equals a kept copy's tag: restore that copy, seq_rm from pos0 for the attention layers, then compute.
- The copies are freed with the session (I6); their size is counted against the member's room (I9). The number of
  copies is said in HELLO_OK's inflight, not in its kind: a copy changes no number, and the kind is for comparing
  numbers (I15).
- How: llama.cpp's own branching. Each session has inflight spare sequences; a copy is llama_memory_seq_cp(live ->
  spare) (the attention cells shared, the recurrent state copied); a rollback is seq_rm(live) then seq_cp(spare ->
  live). So the member's context holds sessions x (1 + inflight) sequences: MT_BLOCK_INFLIGHT (default 1: today's
  member exactly, no spare); its memory is measured before a member offers 2 (the 35B's block on an 8 GB card is tight).
- Checked in our llama.cpp's source (16 Nov) before relying on it: the recurrent memory's seq_cp shares the cell and
  copies on write (find_slot moves the sequence that decodes to an empty cell and copies the old state there, so the
  spare keeps it); the attention cache, one stream per sequence (not unified, as today's member), copies the whole
  stream's buffer for a full seq_cp (-1, -1), at the next update, before the decode that follows. So a copy costs one
  stream's buffer (its size measured with the first build).
- **A copy only of a state that is all there (round 342; decision 191 (1)):** a STEP whose pos0 is below the session's
  end and is no kept copy's tag goes back by the last call's snapshots (seq_rm), and then **no copy is made for it** (its
  tag is not kept). Why: the recurrent memory's rollback by its snapshots stays pending until the next decode (the index
  is the sequence's; the cell's own row still holds the state after the refused rows, only its position is moved back);
  a copy made then shares that cell (seq_cp shares a recurrent cell, 16 Nov above) and holds the state with the refused
  rows in it. Round 340's PJ2i restored such a copy at its first resend after a redo's replay (10.12). The copy made at
  the session's end and the one restored stay exact, as before. A later STEP at such a step's pos0 goes back by the
  snapshots when they reach (the last call was that step), else its rollback is refused: never a wrong state. **PL-J5:**
  a kept copy with tag p holds exactly the state of positions 0 .. p - 1. Pure `rewind_plan` (seq_rewind's own
  bookkeeping: keep, append, restore, or back by the snapshots with no copy; the later copies dropped), checked by the
  selftest's "(round 342, PL-J5)" line. With D = 1 at the head a member of inflight 2 now makes no copy at all (every
  step goes back by the snapshots), so its D = 1 steps no longer copy a stream's buffer each.

### 10.6 The head (draft 3: in full, before its code)
#### 10.6.1 Switches
- **MT_BLOCK_WRITER=path:** the writer W, a separate model with all its layers on this device. Its words are the
  steps' guesses; MT_BLOCK_SPEC and MT_BLOCK_MTP are refused with it (one source of guesses).
- **MT_BLOCK_WRITER_B** (b, default 4): W's words a step. **MT_BLOCK_WRITER_LEAD** (L, default D x (b + 1) + b): the
  most words W writes beyond P's end. **MT_BLOCK_WRITER_WAIT_MS** (default 100): how long a step with nothing in
  flight waits for W's b words before it goes with what W has.
- **MT_BLOCK_PIPE** (D, default 1): steps in flight. D >= 2 needs W. D = 1 with W is section 4 (write and correct,
  one step at a time).
- **MT_BLOCK_WRITER_FLIP** (a test switch, named): the answer's word numbers at which W's word is replaced by another
  (forced mismatches, PL-T2). Each number once.
- **Refused in this draft** (each an open item, not a silent difference): with W, the journal (MT_BLOCK_JOURNAL,
  MT_BLOCK_RESUME: its replay holds D = 1's steps only); with D >= 2, also the comparison of every member
  (MT_BLOCK_CMP) and the lab's local fallback (MT_BLOCK_LOCAL: its replay of the log has no copies). D is at most 4.
- **W's first word:** W reads the prompt at once (reset(prompt, its end)), so it guesses the answer's first word while
  the prompt step is with the members: with D >= 2 the first guessed step goes out beside the prompt step.

#### 10.6.2 The writer W (its own thread)
- Two sequences: S0, W having read P up to position `sync`; S1, the one it writes on. T: W's words for positions
  base, base + 1, ...; W writes while base + |T| < P's end + L, no end word is in T, and the context has room.
- **confirm(e):** P grew to end e with words W wrote itself (T agreed): only the lead's bound moves.
- **reset(P, e):** P's last word is not W's: T is dropped; S0 reads P from sync to e (in pieces of at most 512); its
  last logits give W's word for position e; S1 becomes a copy of S0; sync = e. A generation number: a word written for
  an older P is never added after a reset.
- W reads only P and its own words: it never touches the checker's state; nothing of W is shown before C confirms it
  (I6). The step loop and W share T under W's lock only; W never takes the block layer's lock.
- **W's own MTP (MT_BLOCK_WRITER_MTP=m; plan 07's 07.8, 18 Nov; withdrawn by decision 105 from the network: the lab's
  W only, off by default):** the writer file has its own MTP head (round 243), unused until now: W wrote one word a pass.
  **Taken out of the code in round 397 (mt-block v2.149; decision 233, 27 Nov; open item G.10 (d)):** the switch is read no
  more and W writes one word a pass, as before v2.59; the points below are the record of what v2.59-v2.148 held.
  - W keeps an MTP context on its own model (loaded with its MTP layer; the context of type MTP). It mirrors S1: every
    position W holds is fed to it with W's own hidden state of the position before (W's context gives every row's
    state: llama_set_embeddings_nextn with masked false), as the head's D = 1 MTP path feeds the checker's.
  - **A write turn** (W's last word `last` at q): MTP guesses g1 .. gm for q + 1 .. q + m (one MTP pass a guess, each fed
    MTP's own state of the one before); W decodes `last, g1 .. gm` at q .. q + m on S1 in one batch, every row's logits;
    W's word for q + 1 is the argmax of row 0, and g_i is kept while it equals W's word there (self-speculation): a
    kept, so W writes a + 1 words this turn (the kept guesses, which are its own words, and its word after them). S1 is
    taken back to q + a + 1 by seq_rm (W's context made with n_rs_seq m + 1: its own snapshots); MTP's context is cut at
    q and fed `last, w1 .. wa` with W's real states. flip() (MT_BLOCK_WRITER_FLIP) applies to each word in order, at its
    own position, so PL-T2's flips land where they did.
  - **A reset** (P's last word not W's): MTP's context is cut at sync and fed P from sync to e with S0's states (the read
    gives every row's state); its state at e - 1 is where the next turn starts.
  - **W-I1:** T's words with it are W's words without it, except W's own near ties (a batch of m + 1 rows against one row
    at a time); only guesses change, and the checker checks every row (I6).
  - Failure cases: a writer file without an MTP layer (its metadata's nextn_predict_layers 0): refused at the start,
    before its load (WM2); m > 4: cut to 4; the MTP context not made, or an MTP pass refused: W writes without it, one
    line (the turn's words are W's own, from its single-row path).
  - The out file's WRITER line gains `mtp_kept <a> of <g>`.
  - Tests: WM1 D = 2 with and without MT_BLOCK_WRITER_MTP 3 (the 0.8B MTP writer, models\Qwen3.5-0.8B-MTP-Q8_0.gguf): P
    equal, W's words a busy second 1.2x or more; WM2 a writer file without an MTP layer (models\Qwen3.5-0.8B-Q8_0.gguf,
    NOT VERIFIED that it lacks one: its metadata says at the start): refused at the start; WM3 the whole suite as before.
  - **As built (mt-block v2.59):** tools\mt-block\patches\r07-8-writer-mtp.py; its cases by
    tools\mt-block\patches\r07-8-writer-mtp-suite.py (test_pipe_head.py `--only wmtp`). No change in src\llama.cpp: the
    MTP API the head uses (llama-ext.h) serves W's model too.
  - **Taken out (round 397, mt-block v2.149):** tools\mt-block\patches\r397-block.py reverses r07-8-writer-mtp.py's edits on
    v2.148's text (writer_turn_cut, the Writer's MTP members and helpers, their uses in its thread, the WRITER line's
    `mtp_kept`, the MTP context's zeroing and free, the selftest's line `(plan 07.8)`) and takes test_pipe_head.py's wmtp case
    (WM1, WM2) out. MT_BLOCK_WRITER_MTP set does nothing now (no line). Tests: the selftest (one line fewer, none WRONG);
    test_pipe_head.py compiled; the writer's own cases (w1, w2) wait for the card as before.

#### 10.6.3 The head's own layers
- One sequence and D spare ones, the member's copy rule exactly (10.5): one function for both. With D = 1 today's
  lines exactly (PL7).

#### 10.6.4 The step loop
- **The flight F:** the steps in flight, oldest first, each with its step number k (its log step), pos0, its rows'
  words r_0..r_{n-1}, its first checked row c (0 for a new step; a resend's rows before c are known already), the
  time its wait began.
- **Send**, while |F| < D and a step can be formed:
  - pos0 = P's end row (`pos`, the row of P's last word t) when F is empty, else the last step's pos0 + its rows.
  - F empty: rows [t] + W's next b words; c = 0 (or the resend below). It waits at most WRITER_WAIT_MS for W's b
    words, then goes with what W has (at least [t]: never an empty step).
  - F not empty: rows = W's words at pos0 .. pos0 + b (the first is W's guess of the previous step's bonus word).
    Sent only when W has all b + 1; otherwise the loop waits for W or the oldest's answer, whichever comes first.
  - No step's rows go past the context (ctx_max); they are cut.
  - The head's own layers: the copy rule at pos0, the rows decoded, the messages, E.submit.
- **Wait** for the oldest step's answer (I5; I8's pick, emergency and deadlines as today, from the time that step's
  wait began). While it waits, if |F| < D and W can fill the next step, that step is sent and the wait goes on.
- **Resolve** the oldest step s: the heads read rows c..n-1; a = W's words after row c accepted in a row; t = the
  checker's word after row c + a. P += r_{c+1}..r_{c+a}, t; pos = s.pos0 + c + a + 1.
  - The next step in flight stays only if c + a = n - 1 (every guess accepted) and t equals its first row. Otherwise
    every later step is **cancelled**: its answers are never used (they still come: no CANCEL message, 10.4).
  - **With D >= 2, a mismatch (c + a < n - 1) always goes back to a copy**, a step after s in flight or not: the next
    step is a **resend** from s's copy, at q = s.pos0 + c (the start of s's checked rows: for a new step its pos0, for a
    resend its second message): rows r_c..r_{c+a} again, then t, then W's words; its c = a + 1. So neither the member
    nor the head needs the last call's snapshots (MT_BLOCK_RS) with D >= 2, but for the step below.
  - **A step that has no copy (round 342; decision 191 (2)):** a step sent at a pos0 below the end of the rows its
    receivers hold, with no copy there (P's end after a replay or a resume, whose last step's refused guesses were read;
    or the next step after such a step's mismatch) is taken back by the last call's snapshots everywhere, so 10.5 keeps
    no copy for it. It goes **alone**: no step is sent beside it until it is resolved. Its mismatch is **no resend** (no
    copy to go back to): the next step goes at P's end, inside it, by the last call's snapshots as D = 1 does (the members
    need MT_BLOCK_RS >= b + 1, as a pipeline journal's replay already does), and has no copy either; the step after one
    that kept every guess starts at the end, its copy exact, and the steps in flight go on. Cost: a few steps one at a time
    after a replay. Pure `pipe_after` (all kept: on at the end; a mismatch: a resend from the copy, or, with no copy, on
    from P's end). The PIPE line gains `nocopy <n>`; an answer's first such step says one line, `PIPE step %d at %d: no
    copy (its receivers went back by the last call's snapshots): it goes alone, and a mismatch goes on from P's end, not
    from a copy (write-correct-spec 10.6.4, PL-J5)`.
  - **A resend goes as two messages:** its known rows at q, then the rest at q + c. Each message makes its copy first
    (10.5), so the copy before the new rows is at their start, and a mismatch there goes back only to it: a resend never
    grows from one mismatch to the next (draft 3's first build resent from the same start again and again: the smoke run
    of 16 Nov, c 3, 7, 8, 9, 10, 11). The prompt step is never resent and goes as before.
  - **The bonus case** (c + a = n - 1, t not the next step's first row): the next step at pos: the cancelled step's own
    start (its copy), or, with nothing in flight after s, the member's end (an append).
  - **With D = 1** (with the writer): a mismatch as today's guesses (MTP): the next step at pos, inside s, by the last
    call's snapshots: the members need MT_BLOCK_RS >= b + 1, as for MTP; the head sets its own (its front) when a writer
    is used.
  - The outputs of a resend's known rows (before c) are not checked again: P only grows (I1's near-tie allowance
    covers the different batch they were read in).
  - W: if T's word at pos equals t, confirm(pos + 1); else reset(P, pos + 1).
- **The end:** an end word or the word limit in a resolve ends the answer; the steps still in flight are dropped with
  the sessions (BYE).
- The out file gains one line: `PIPE D <D> b <b> sent <steps> cancelled <c> resends <r> bonus <b2> writer_waits <w>`.

#### 10.6.5 The block layer with steps in flight
- **The oldest in flight** is the block layer's "current step" for what is owed: a member owes something older when
  it owes a step before the oldest in flight (with D = 1, today's current step). Answers are kept from the oldest in
  flight's first message on, not only the newest's.
- **D is the smallest inflight** of the members joined at the start (HELLO_OK; PL1). A joiner whose inflight is
  smaller than D is not taken in this answer (BYE, "inflight too small"): the log it would be fed holds rollbacks into
  older steps (PL5 needs its copies).
- The log holds every message as sent, the cancelled steps and the resends included, so a joiner fed it reaches the
  same state; the takeover (I8) waits for the oldest step in flight from the follower that owes nothing older.

### 10.7 Invariants (each checked by the suite)
- **PL1:** at most D steps in flight, and never more than the smallest inflight of the members in use.
- **PL2:** P equals the checker's own greedy output (I1 above, the same near-tie allowance: a rollback step reads its
  rows in a different batch than a plain run).
- **PL3:** after a mismatch in step j (D >= 2), no answer of a later step is ever used, and the next step sent has
  pos0 = the start of j's checked rows (its copy).
- **PL4:** a member's state after a rollback step equals its state had it read only the accepted rows (checked by
  hashes: its next answers equal those of a member fed P plainly in the same shapes).
- **PL5:** a joiner fed the log, rollbacks included, answers as the lead (the block layer's I2 and I15).
- **PL6:** a member's memory stays flat: at most inflight copies per session.
- **PL7:** with D = 1 everything is section 4's, bit for bit.

### 10.8 Failure cases
| case | what happens |
|---|---|
| a mismatch in the oldest step, a later one in flight | 10.3: cancel, roll back to p_j, resend the accepted rows |
| the bonus word differs from the next step's first row | cancel the later steps; the next step at P's end, the cancelled step's own start (the copy there): no row sent twice |
| a member of an older kind (inflight 1) | D = 1 with it; the same text (PL7) |
| W too slow to fill the next step | with a step in flight: the next one is not sent until W has its b + 1 words (D = 1 this time); with none: it waits WRITER_WAIT_MS, then goes with what W has; never an empty step |
| a joiner with inflight smaller than D | not taken in this answer (BYE): the log holds rollbacks into older steps |
| the journal with W; CMP or the local fallback with D >= 2 | refused at the start (draft 3): open items |
| the writer's word list differs from the model's | refused at the start |
| the lead lost with D steps in flight | the takeover of the block layer (I8): the follower holds the same steps; the oldest unanswered is the takeover's step |
| a rollback step's pos0 not a kept copy (a bug, or an older member) | ERROR(ROLLBACK_REFUSED): the session ends; the head goes on with D = 1 |
| memory too small for the copies | the member says inflight 1 in its HELLO_OK (I9) |
| the context nearly full | the steps in flight are cut so that P + all rows in flight stay inside the context |

### 10.9 Tests (the block suite's new cases; then the real measure)
- **PL-T1:** a writer that is the checker itself (100% agreement), D = 2: P equal to the plain run; 2 steps in flight on
  most steps.
- **PL-T2:** forced mismatches at chosen rows of the oldest step while the next is in flight: P equal to the reference,
  PL3 and PL4 by the next answers' hashes.
- **PL-T3:** the bonus mismatch only: the next step at the cancelled step's start, no row sent twice; P equal.
- **PL-T4:** a member with inflight 1 among inflight-2 ones: D = 1; P equal.
- **PL-T5:** the lead killed with two steps in flight: the follower takes over; P equal.
- **PL-T6:** a joiner fed a log with rollbacks: its answers match the lead's by hash.
- **PL-T7:** 1000 steps: the member's memory flat.
- **PL-T8 (the registered number):** the 0.8B with this PC and the Mac, D = 2 against D = 1 and against MTP, words/s on
  the same minutes (pipesim: +43%). The 35B and the 122B wait for a third, larger computer.

### 10.10 The gate (decision 102; plan 07's 07.4, 18 Nov)
- "If the waiting is a large share" is a prediction, not a share: with D = 2 the next step's guesses lie further ahead,
  where MTP's own continuation keeps less (264y: 65% at 3, 51% at 4). So the gate is round 244's simulator fed with
  07.3's parts and MTP's hits by distance.
- **p_d**: the chance that MTP's guess d words after the last checked word is right, the guesses before it right. One
  mt-block run with MT_BLOCK_MTP=8 per prompt (round 264's three questions by MT_BLOCK_PROMPT_FILE, 256 words); from
  STEPTIME's `kept=` on the steps of 9 rows (the prompt step left out), the three pooled:
  p_d = P(kept >= d) / P(kept >= d - 1).
- **The simulator** (tools\r244\pipesim2.py; pipesim.py kept as it was): `--hit-by-dist p1,..,p8` (a step in flight was
  guessed from the last checked word at its send: with D = 2 its first row, the bonus guess, is at distance b + 1 and its
  guesses at b + 2 .. 2b + 1; past 8 the last p, a named assumption: `--p-beyond`); `--members-table` (each member's ms
  by rows 1-8, D.16's jump kept; past 8 the last two rows' slope); `--host-ms` (H, the asking device's own part, as a
  stage after the ring, one step at a time). The draws are fixed by (seed, the chain's start, the position).
- **Calibration first:** pipesim2's D = 1 MTP k = 1..5 within 15% of 07.3's measured words a second, else the model is
  fixed before the gate is read.
- **The gate** (decided; round 244's model was right within 10-20%, so less is inside its error; the 35B's short step is
  where a pipeline gains least): the MTP line passes if D = 2 with MTP at its best b is predicted 10% or more above D = 1
  MTP at its best k. It passes: 07.5 and 07.6 run. It does not: the pipeline waits for 07.17's gate (or the 122B); the
  default stays MTP. It also gives b. The gate states its calibration error beside the 10% line and is read for three
  chains (the Mac and this PC measured; three devices and the 122B's long step predicted).
- **The writer's line is not computed:** decision 105 (17 Nov) removed the writer from the network. `--hits` (round
  244's writer sequence) stays for G1 and the record.
- Tests: **G1** pipesim2 on round 244's inputs with no new option gives pipesim.py's numbers; **G2** the calibration
  within 15%; **G3** p_1..p_8 written (a measure); **G4** the gate's figures and verdict written.
- **As built (18 Nov, not run):** tools\r244\pipesim2.py (its default path is pipesim.py's arithmetic exactly: checked on
  36 settings of a made-up hit sequence at the build; G1 on round 244's file is owed), `--pd-from` and `--gate` in it;
  experiments\r07-4-hits.ps1 (the member, the three heads, p_d into pd.txt, the sweep into gate.txt; -SkipHeads to read
  the gate again with other parts); experiments\r07-4-q1.txt .. q3.txt (round 264's questions, byte for byte, without the
  template: the head adds it). No mt-block change: STEPTIME's kept= was enough.

### 10.11 MTP as the source of the steps in flight (plan 07's 07.5, 18 Nov; decisions 102, 105)
- **Why:** decision 102 compares the guessers inside the pipeline, and decision 105 left MTP the only one; until now the
  steps in flight came only from W ("needs a writer"). Here MTP's own continuation feeds them.
- **Switches:** MT_BLOCK_PIPE >= 2 with MT_BLOCK_MTP=b and no writer is allowed (b: MTP's words a step, so a step holds
  b + 1 rows). W and MTP together stay refused (one source); MT_BLOCK_SPEC with an MTP pipeline is refused too; the
  journal with an MTP pipeline is refused as with W (plan 07.9 lifts both). D is lowered as today (10.6.5): **lowered to
  1 it is the D = 1 MTP path, untouched (PL7)**, never the pipeline's loop with D = 1. The head sets its own
  MT_BLOCK_RS to b + 1 or more when an MTP pipeline is asked (that D = 1 path needs its snapshots).
- **The source** has W's calls (10.6.2): `words(p, n, out)`, `have(p, n)`, `stalled()`, `wait_words(p, n, dl)`, and its
  own resolve. It runs on the step loop's thread (no thread of its own: one MTP pass a word, ~1-3 ms on the card).
  - MTP's context holds **P's real part** (positions below real_end, each word fed with the checker's hidden state of
    the position before: the D = 1 path's feed exactly, the prompt's first position with a zero state) and an **assumed
    part** (real_end .. fed_end - 1: the rows still in flight as sent, then MTP's own guesses, each fed MTP's own output
    state of the position before, as a chained guess). T[i] is the word for position real_end + i.
  - words(p, n) extends the assumed part by chained guesses until it covers p + n - 1 (or the context's end, or an end
    word); have() says whether it can; stalled() is true only at the context's end, after an end word or after a failed
    feed; wait_words() returns at once.
  - **Not ready before the prompt's resolve:** MTP needs the checker's states of the prompt, so with MTP the prompt
    step goes alone (W, which reads the prompt itself, sends a step beside it: 10.6.1).
  - **At a resolve** of the oldest step s (its checked rows from row c, a kept, the checker's t at `at` = s.pos0 + c +
    a + 1): MTP's context is cut at s.pos0 + c + 1 (= real_end: s's checked start is always P's end); the kept guesses
    and t are fed with their real states (`heads`' embeddings_nextn of rows c .. c + a); real_end = at + 1; the rows
    still in flight (when every guess was kept and t is the next step's first row) are fed again **as sent** (never new
    guesses: PL-M3), each with MTP's own output state; then MTP guesses anew after them. On the prompt step every
    prompt row's state is read (`heads` in pieces of 512, the D = 1 MTP path's way); t itself is read from the last
    row alone, as the writer's path and the plain run read it.
- No new message. Failure cases: no MTP layer (refused, as today); W and MTP (refused); MTP with MT_BLOCK_SPEC (refused);
  an inflight-1 member (D = 1: the D = 1 MTP path, PL7); the assumed part past the context (the step cut, 10.8); a feed
  of MTP's context refused (the answer ends with one line); mtpc's cut refused (the answer ends, as today).
- **Invariants:** **PL-M1** P by I1's line (07.1's forced check); **PL-M2** after each resolve mtpc's real part equals
  mtpc fed P alone (the cut and the real states; the 35B's MTP layer is a full-attention block, its cut by seq_rm exact:
  src\llama.cpp\src\models\qwen35moe.cpp, "MTP block looks like a full-attention Qwen3.5 decoder block", read 18 Nov);
  **PL-M3** a sent step's rows never change (they are copied into the step at its send; the resolve feeds them as sent).
- **MT_BLOCK_MTP_FLIP** (a test switch, named, as MT_BLOCK_WRITER_FLIP): the answer's word numbers at which MTP's fresh
  guess is replaced by another (forced mismatches, PM2). Each number once; never a row already sent. Round 952 (6 Dec,
  mt-block v2.231): the value `every` replaces every fresh guess, each time it is made (a guess made again after a
  resend too), so every step with a guess has a mismatch in its first row; one line at the start, `PIPE:
  MT_BLOCK_MTP_FLIP=every (a test switch): ...`. mtp_flip_here (pure) decides each guess, with a selftest line (round
  952). Used by 10.13's FB1.
- **Parts lines** (MT_BLOCK_PARTS=1, an observability switch): at each answer (a message's),
  `PARTS <step> <host>:<port> rows=<n> comp=<ms> queue=<q> wait=<ms>`: comp and queue from the ANSWER's first 8 bytes
  (float, uint32: block-layer-spec 5's ANSWER), wait = the message's last byte out to its answer; wait - comp is the line
  and the member's queue. A cancelled step's answer has its line too.
- The out file's PIPE line for MTP too, and `MTPSRC words <guesses> refed <rows fed again> resolves <n> flipped <n>
  busy_ms <ms>`.
- Tests: PM1 PIPE 2, MTP 3, one inflight-2 member: rc 0; P by the forced check; 2 in flight on a third of the steps or
  more. PM2 PM1 with MT_BLOCK_MTP_FLIP: resends >= 1; PL3; P by the forced check. PM3 an inflight-1 member: "D lowered
  from 2 to 1"; P the D = 1 MTP run's text. PM4 PIPE 2 with MTP and a writer: refused at the start. PM5 MT_BLOCK_PARTS
  1: one PARTS line an answer; 0 < comp <= wait on every line. The whole block suite as before.
- **As built (mt-block v2.52, 18 Nov):** tools\mt-block\patches\r07-5-mtp-pipe.py. NEW `struct Source` (the four calls,
  virtual) before Writer (Writer derives from it, unchanged); NEW `struct MtpSource : Source` after it; run_head keeps
  `wr` for what is the writer's own (its load, stop, flips, context, WRITER line) and takes `src` (W or MtpSource) for
  the pipeline's path, so with no source the plain and D = 1 MTP paths are the code as it was. `sb` is the source's
  words a step (W's b, or MTP's). The suite's cases: tools\mt-block\patches\r07-5-mtp-pipe-suite.py adds PM1-PM5 to
  test_pipe_head.py (`--only mtp2`) and nothing to run_suite.py.

### 10.12 The journal, the redo and CMP with steps in flight (plan 07's 07.9, 18 Nov; open item C.9)
- **Why:** an adopted pipeline must survive what D = 1 survives: a head that comes back (the journal, block-layer-spec
  9), an outvote's redo (block-layer-spec 7 item 5), the comparison of every member (CMP). 10.6.1 refused them.
- **The journal** records resolutions only (a cancelled step is never in it): `S <j> <a> <t> <nd> <d1> .. <dnd>` as
  today, j the resolved step's place in the record (0, 1, 2 ...: with steps in flight it is not the step's log number),
  d the step's guesses after its checked start (its rows c + 1 .. n - 1), and with steps in flight also
  `R <j> <pos0> <c>` (the step's first position and its first checked row). An older reader skips R lines.
- **A replay** (a resume, a redo) goes with D = 1 over the journal's steps, the plain replay as it was: step j's rows
  are P's word at its checked start, then its d, at that start (for a step in flight: rows c .. n - 1 at pos0 + c, the
  very message the step's checked rows were, a resend's second one). At load, each R line's pos0 + c is checked
  against where the replay will put that step; the journal is cut at the first one that disagrees (one line). Where the
  replay leaves the journal, the journal's words are kept (today's rule). The source of the steps in flight takes no
  part in the replay: the first step after it waits for the flight to be empty, and at the last replayed step's resolve
  the source is set to P's end (W: reset(P, its end); MTP: its real part fed again: the D = 1 path fed MTP's context
  during the replay; the last word is fed again with the checker's state of the position before it).
- **Each plain resolve decodes the heads' context from empty (round 340, decision 180 (15); mt-block v2.133):** D = 1's
  send empties that context before each step, so its resolve never met an earlier step's rows; a replay sends up to
  MT_BLOCK_REPLAY_AHEAD (8) of its steps ahead, and its last flight's resolves follow one another with no send between.
  Round 338b's PJ1 (31 journal steps): step 25's resolve left positions 91-93 there, step 26 (two guesses refused at 25)
  began at 92: "for M-RoPE, it is required that the position satisfies X <= Y" (X 93, Y 92), the decode failed and the
  head ended (exit 0xC0000409: dec_embd's exit(1) with a thread still joinable, HD-I1's trap). Open from the same run:
  the replay left its journal at steps 3, 4 and 11 (its own choice differed from the journal's; the journal's words
  kept, as the rule above says): PL-J1's named near ties of D = 1's shapes, or the member's or the head's rollback inside
  the last call with copies (MT_BLOCK_INFLIGHT 2) and MT_BLOCK_RS 5: not told apart by reading (round 340).
- **The answer's last word (round 340, phase 3; decision 189; mt-block v2.134b):** **PL-N1** an answer never holds more
  words than the plain run's n_stop + 1 (n_gen, or a forced file's last word: the prompt's word and one a step), whatever
  its guesses or steps in flight. A step that kept a guesses writes its a guesses and its new word only while the answer has
  room for them; past it, only its first guesses up to the limit (capped: not its new word), and the answer ends there; the
  rows that stay are the ones written (a next turn's rows start after the last written word, without the step's new word,
  the end marker as for a length end). Nothing computed changes (no guess count, no batch shape): only words past the limit
  are not written. Before it a step that kept guesses wrote all of them: round 340's PJ1 resumed from its journal wrote 130
  words where the uninterrupted run wrote 129, every word the same (" based" more at the end). Pure `step_words`, the
  selftest's "(round 340, phase 3, PL-N1)" line.
- **C.9, the redo with steps in flight:** an outvote cancels every step in flight (PL3; the log is cleared with the
  members' sessions), the outvoted step's log number is mapped to its place in the record, the record up to it is
  replayed (D = 1, above) with the members' new sessions, the source is set back to the prompt (W: reset to the prompt;
  MTP: not ready), the head's own copies are dropped, then D steps go out again after the replay. With steps in flight
  the answer's last step now waits for its last votes inside the loop too (round 286's wait), so an outvote there is a
  redo, not a "LATE OUTVOTE" with the text untrusted.
- **C.9's state after the replay (round 340, phase 3; decisions 188, the founder's, and 189; mt-block v2.134b):**
  - *The fault (round 340's PJ2 on v2.133):* the redo emptied the head's own layers' sequence and marked its copies to be
    dropped with the rewind's "clear" flag; the replay rebuilt that sequence the plain way (the record's positions 0-50);
    then the first step in flight after it rewound through the copies with the flag still set, which empties the main
    sequence too (a new session's rule): that step's rows (" by" and three guesses at 51) were computed with nothing before
    them in the head's own layers, and from word 15 the text was "\n1.\n1.\n1. ..." (the forced check: the plain run's top
    two at word 15 are " letting" and another word, P took a third). A resume (PJ1) starts a new process: no flag, right.
  - *The fix:* the redo drops the head's copies alone (their sequences emptied, their tags cleared); the main sequence is
    the replay's own from then on. **PL-J4** the first step after a redo's replay continues from exactly the record's
    state: the head's own layers, every member's session and the guesser hold positions 0 to P - 1 of the record (P: the
    redone step's place) and nothing else; nothing empties them between the replay's last step and that step.
  - *The fallback (decision 188 (2)), the default until the fix's runs pass:* a redo ends the steps in flight for the rest
    of that answer: the replay and every step after it go one at a time (D = 1, FALLBACK's path: MTP's guesses on its own
    context), "REDO: the steps in flight end here: ... one step at a time" said once. MT_BLOCK_REDO_INFLIGHT=1 (a named
    switch) keeps the steps in flight after the redo, with the fix. Either path keeps PL-J4.
  - *Tests:* PJ2 (the default: the fallback) and PJ2i (PJ2 with MT_BLOCK_REDO_INFLIGHT=1): exit 0, the REDO, the answer
    whole, the forced check under decision 103's line as decision 199 widened it (a word may differ only where it is less
    than 0.10 below the plain run's top word at that step, whatever its rank: section 5). No selftest line: the state is
    the model's contexts (named).
  - *Round 342 (decisions 188 and 191; mt-block v2.135):* PJ2i (the fixed path) still differed on v2.134b (words 22 and 24
    outside decision 103's line, gaps 0.7558 and 0.8002: "incoming packets to let by"). Read from its log and the code:
    the replay's last step (the record's step 7: rows at 49-52, one guess kept) left its receivers' rows two past P's end
    (51); the first step in flight went back to 51 by the snapshots and made its copy then, which held the recurrent state
    with the two refused guesses in it (10.5); that step's mismatch was resent from that copy (step 10 at 51) at the head's
    own layers and at both members, and every word from 17 came from that state (the prompt's "packets to let" in the
    answer). PJ1's resume escaped by chance: its replay's last step kept every guess, so its first step began at the end.
    **The fix:** 10.5's copy rule (PL-J5) and 10.6.4's step that has no copy: after any replay (the redo, the resume) the
    first step not replayed continues from exactly the record's state, and so does every resend after it. **The guesser's
    part of PL-J4:** a replayed step that left its journal with fewer guesses kept than the journal's fed MTP the states of
    rows it had not read (hn held its own a + 1 rows, the feed took the journal's a + 1): the replay now reads the states of
    rows 0 .. max(a, the journal's a). PJ2's fallback (D = 1 after the redo) restores no copy: its words outside the line
    are measured, not assumed: PJ2 and PJ2i run with MT_BLOCK_GAPS=1 on the head (it changes no number) and the forced
    check names, for each changed word, the run's own top two beside the plain run's; **NT2** (round 342, a diagnostic)
    runs the D = 1 and D = 2 MTP paths on the same text with no redo (PJ2's first 19 words as the answer's prefix), each
    judged by the forced check: a word outside the line there is the path's own, not the redo's.
- **CMP with D >= 2:** the follower is fed every message as sent (10.6.5's log); at each resolve every step since the
  last compared is compared, a cancelled step's answers too, message by message by their log index (never two ids
  paired); the CMP line names its first message (` msg=<log index>`, appended). CMP is not run on a replayed step of
  a pipeline's journal (its batch shapes differ from the original's); with D = 1 it is as before.
- **LOCAL with D >= 2:** not built: plan 04's 04.10 and open item C.13 replace the lab's fallback (block-layer-spec I18's
  named shortcut). The refusal stays and names them.
- Failure cases: a journal without R lines (older): D = 1's replay as before; an outvote during a redo
  (block-layer-spec 7: a second redo, at most three); a resume with another source (W against MTP): allowed (the
  journal's words decide); an R line that disagrees: the journal cut there.
- Invariants: **PL-J1** a resumed text equals the uninterrupted one (a replay reads the record's rows in D = 1's shapes:
  where those differ from the original's a near tie may move a word: then decision 100's line as decision 199 widened
  it, the forced check: section 5);
  **PL-J2** a redo never uses a cancelled step's answer (the log, the votes and the cancelled marks are cleared with the
  sessions); **PL-J3** CMP pairs equal log indices only.
- Tests (run_suite.py): **PJ1** D = 2 with the journal, the head killed at step 30 and resumed: the text the
  uninterrupted one's; **PJ2** (C.9) D = 2, the lead garbage from its 20th message, two honest members (an outvote needs
  two of a kind against one: three members, not the plan's two): the outvote, the REDO, the answer completes, the
  forced check passes; **PJ3** D = 2, MT_BLOCK_CMP 1, two honest members, 128 words: every CMP line rel_max 0 and the
  same top word, a CMP line for every resolved step, each naming its message; **PJ4** PJ3 with the follower's garbage
  from its 20th message: the first CMP line with rel_max above 0 names a message within 3 of the 20th; **PJ5** D = 2
  with MT_BLOCK_LOCAL: refused at the start, its line names 04.10.
- **As built (mt-block v2.53, 18 Nov):** tools\mt-block\patches\r07-9-pipe-journal.py; the suite's PJ1-PJ5 by
  tools\mt-block\patches\r07-9-pipe-journal-suite.py (with a forced-check helper of its own). The record (`rec`) holds
  each step's pos0 and c; `k2r` maps a log step to its record place; MtpSource gained restart().

### 10.13 FALLBACK, and a step of more than 512 rows in flight (plan 07's 07.10 part B, 18 Nov; section 6's failure cases)
- **The window:** over the last 16 resolved steps of the pipeline (the prompt step and a replay's steps not counted),
  a step is **short** when its source gave fewer than b words for it (a step sent with nothing in flight: 10.6.4), and
  an **early miss** when one of its first two guesses was refused (a < min(2, its guesses)).
- **The rule:** 8 or more short, or 10 or more early misses: b falls by one (the steps' words, never below 1; the
  window starts again, one line `PIPE: b lowered to <b>: <why>`). At b = 1 with the same counts: **FALLBACK**, once an
  answer: nothing more is sent beside the flight; once the flight is empty (so the last call of the members and of the
  head's own layers is the last step, and D = 1's way back by the last call's snapshots works), the answer goes on the
  plain way at D = 1: with MTP when the source was MTP (its next guesses taken from the source, its last real state
  kept), with no guesses when it was W (W stopped); a pending resend is dropped (D = 1 goes back inside the step).
  One line `FALLBACK <why>: the answer goes on with <MTP | no guesses> at D = 1`. D falls to 1 for joiners too.
- **The way back at a FALLBACK (round 950, 6 Dec; open item G.54 (a)):** an empty flight does not make the last resolved
  step the last call. A step it cancelled was computed too, by the members and by the head's own layers (10.4: its
  answers come and are never used). When the last step had a mismatch, P's end lies inside that step's rows, before the
  cancelled step's call, and the last call's snapshots cannot reach it. On a model with recurrent layers (the 35B,
  qwen35moe: its recurrent state refuses a cut that is not inside the last call), round 947d's FB2 head ended
  `rollback refused (front) at 218`, exit 1, right after its FALLBACK line. So the sentence above is corrected: a
  pending resend is **not** dropped. It goes first, alone, as every resend goes (10.6.4: from the copy at its start, the
  same messages, so the head's own layers and every member restore that copy), with **no new guesses** (no source
  words; its last row is t, so every row is kept and no resend follows). FALLBACK follows once it has resolved: P's
  end is then the last call's own end, and D = 1 goes on as before. One line `FALLBACK waits for one resend from its
  copy at <pos>, sent alone without guesses (write-correct-spec 10.13, PL-F2)`. The other two cases are unchanged:
  when the last step kept every guess, the step it cancelled began at P's end (the bonus case, 10.4), so D = 1's
  first step goes back by the last call's snapshots to that call's start; with no step cancelled, the last call is the
  last step's own.
- **fb_next (pure; round 950):** what a due FALLBACK does at a send: FB_WAIT while the flight is not empty; FB_RESEND
  when it is empty and a resend is due (that step goes out alone, without source words); FB_GO otherwise (D = 1).
  Failure cases: the resend step itself refused by a member (its copy pushed out; as any resend: the member's
  ROLLBACK_REFUSED and the chain's own rules); the answer ending on the resend step (an end word or the limit: no
  FALLBACK needed, the answer ends as before); a step with no copy (nocopy) never leaves a resend (PA_SNAP), so it
  never reaches FB_RESEND.
- **PL-F1:** a FALLBACK changes no word: every row is checked by the checker on either side of it.
- **PL-F2 (round 950):** D = 1 starts only where P's end is the start or the end of the last call, for the head's own
  layers and for every member: a resend due when the flight empties goes first, alone, without guesses.
- **More than 512 rows in flight:** a step of n > 512 rows goes as ceil(n / 512) messages (I16), and the member makes
  its copy before each message (10.5's rule per message: member_rewind at every message's pos0, as built since M250);
  inflight counts messages. With b + 1 <= 9 rows a step, the only steps of more than one message are the prompt (its
  rows are all P's, it is never a rollback's target) and a resend (its target is its second message's start); so with
  inflight >= 2 no target's copy is pushed out by the messages after it (checked case by case for D = 2, inflight 2:
  the prompt's three messages, then the step beside it: the copies at 1024 and np, a resend goes to np). No new code:
  a test (FB3) and this paragraph.
- Tests (test_pipe_head.py; the plan's PF1-PF3 renamed: plan 05.11 took PF1-PF3 in run_suite.py): **FB1** PIPE 2, MTP 3,
  MT_BLOCK_MTP_FLIP on every other word: b falls to 1, then FALLBACK, P by the forced check; **FB2** (PL-T7) PIPE 2, MTP
  3, a flip every 7th word, as many steps as the context holds (about 900): the member's private bytes at its 900th
  resolved step within 2% of its 100th; **FB3** a prompt of more than 1024 tokens (3 messages), PIPE 2, a flip at word 1:
  P by the forced check, no ROLLBACK_REFUSED. Round 950: FB3's prompt is one copy of long-context.txt and the question
  (two copies, 2,782 positions, were over today's 2,048 context: both heads refused them before any member, round
  947d); PL-F2's case is reached by FB1 or FB2 when a FALLBACK finds a resend due (its `FALLBACK waits` line), and
  fb_next's four cases are a selftest line. Round 950 runs FB1-FB3 on the mini (models\r260-35b-mini-k16-mtp.gguf,
  the 35B's own layers, recurrent ones included, 3.7 GB), not on the 35B: round 947d reset this PC's SSD six times.
  Round 951 (6 Dec): no FALLBACK came on the mini (round 950: at most 9 early misses in any 16 steps of FB1, 8 of FB2,
  where the window needs 10), and FB1 cannot reach one within 128 words on either model: its flips, each used once, go
  with a cancelled step's guesses (the resend's guesses at those words come unflipped), and they end with the answer's
  128th word; on the 35B b fell twice within 72 steps and no FALLBACK came. So PL-F2's case gets its own test.
  **FB4** PIPE 2, MTP 3, FB1's flips and **MT_BLOCK_TEST_FALLBACK=5**: exit 0; the forced line, one `FALLBACK waits`
  line and one FALLBACK line, in that order; no `rollback refused` in the head's logs; P by the forced check.
  MT_BLOCK_TEST_FALLBACK=K (a test switch, named; the release profile's T row; mt-block v2.230): the FALLBACK falls due
  at the first resolved step from step K on that had a mismatch while a later step was in flight and had its copy
  (round 947d's case: the later step is cancelled after its call, and a resend is due when the flight empties),
  whatever the window says. tfb_due (pure) decides it, with a selftest line (round 951). One line at the start,
  `PIPE: MT_BLOCK_TEST_FALLBACK=K (a test switch): ...`, and one at its step, `PIPE: FALLBACK forced at step <k>
  (MT_BLOCK_TEST_FALLBACK=K, a test switch): a mismatch while step <k'> was in flight; ...`; FALLBACK's own line then
  names it as its why. Failure cases: a value that is not a whole number of 1 or more is said once and not used; no
  such step after K (a D = 1 run, an answer that ends first, guesses all kept): no FALLBACK, and FB4 fails on the
  missing lines; the window falling due first: the switch does nothing more. Its baseline: FB4 against a lab build of
  v2.228 with the switch and without round 950's fix (mt-block-r951base.exe, its version line naming it, never
  released) must end `rollback refused (front)`, exit 1: round 947d's fault, on the mini.
  Round 952 (6 Dec): **FB1** is PIPE 2, MTP 3, **MT_BLOCK_MTP_FLIP=every** (10.11): every resolved step is an early
  miss, so b falls to 2 at the 16th resolved step after the prompt, to 1 at the 32nd, and the FALLBACK falls due at
  the 48th, which had a mismatch, so a resend is due when the flight empties. Check: exit 0; two `PIPE: b lowered`
  lines; one `FALLBACK waits` line, then one FALLBACK line (the window's why); no `rollback refused`; P by the forced
  check. Its baseline is round 950's FB1 (every other word flipped once: no FALLBACK on the mini, none on the 35B in
  round 947d).
- **As built (mt-block v2.54, 18 Nov):** tools\mt-block\patches\r07-10b-fallback.py: fallback_due() (the window's rule,
  checked by the selftest), the Flight's short mark, the window at each resolve, the switch in the send loop;
  tools\mt-block\patches\r07-10b-fallback-suite.py (FB1-FB3).

### 10.14 What open item D.14 still named, read on 28 Nov 2026 (round 465; nothing built)
D.14 ("the pipeline on the chain, what is left after M251a-b", written 16 Nov from draft 3) was read line by line against this
section and the code of mt-block v2.169:
- *The near-tie line:* decided (decision 100's 0.10, widened by decision 199); M252's four cases are tests owed row 59 (07.1's
  line, test_pipe_head.py's w1, w2, flip, d1member), on the card: they wait for it (the towers' training holds it until about
  28 Nov 12:45).
- *Refused in draft 3:* the journal, the redo and CMP with steps in flight are built (10.12, plan 07's 07.9, v2.53); the journal
  with the writer, the writer's own MTP and its FALLBACK to MTP left with the writer (decision 105: the writer is out of the
  network; the release profile's X rows; head-serve refuses it); the FALLBACK rules and the lower b are built (10.13, v2.54).
  MT_BLOCK_LOCAL with D >= 2 stays refused (`not built (the lab's local fallback has no copies ...)`): a named lab limit, the
  local fallback being a lab switch (the profile's T) that no release head runs.
- *PL-T7 and PL-T8:* PL-T7 is 10.13's FB2 (written, tests owed row 59, on the card); PL-T8's registered number was the writer's
  with the Mac (the writer withdrawn: decision 105); the pipeline's own measure is decision 188's runs on the card.
- *A step of more than 512 rows in flight:* specified and tested in 10.13 (FB3, no new code; tests owed row 59).
- *Before the code is public:* M251's debug switches are gone (plan 07.10 A, v2.48: block-layer-spec 7's "Its end"), every
  `return` after the head's I/O thread started goes through head_exit (HD-I1), and a decode of the head's own that fails ends it
  by exit 1, never an abort (round 463, v2.169, HD-I2).
- So nothing of D.14 is owed to the code; what is owed is tests owed row 59's runs on the card.
