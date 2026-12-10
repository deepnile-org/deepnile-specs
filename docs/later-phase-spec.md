# The later-phase items: the design before the code (plan 12 step 5; written 10 Dec 2026, round S5)

The owner, 9 Dec: the later-phase items get their spec first and their code behind switches. This file holds seven of
them, one section each: C.0, D.3, D.7, D.8, D.13, F.3, G.4 (docs/network-open-items.md). Each section says what is
already built or measured (read in the specs and the findings, with their rounds), the design, the states and messages
where it is a protocol, the failure cases, the invariants, the measures that must come first, and the code it asks for
and where it goes. **Measured** means a round's figure; **a guess** is said so. Every idea here was checked against
docs/tried-register.md first; where one was tried, its round is named and the condition the register wrote for
going back to it.

The rule for anything that can change a person's words (plan 12 part 2, decision 302): it is built behind a switch that
is off; its trial compares the texts of the standard comparison set with the switch off and on; texts identical on the
whole set and a measured gain: it becomes the default; any text that differs: it stays off, the difference is written
word for word in results/manager-findings.md and the owner is told. Below, "302's gate" names that rule.

Nothing in this file is built by it. Two measure scripts, written with it, live in tools/later-phase/ (D.3's
step_compose.py and D.13's expert_mix.py), each checked only by its own `--selfcheck` on made-up data; their runs on
real figures are owed (section 8).

---

## 1. C.0: one device leaves, another takes its place in the same second

### 1.1 What exists (built; most of it never run on the final binaries)
- **Detection** (chain-spec 7, I4): a lead is lost when its control connection breaks, a LINK_DOWN from the next block
  names it, or it misses its compute deadline counted from its RECV: max(3 x its median compute, 250 ms).
- **With a follower** (MT_BLOCK_WANT 2, the release's default; decision D1): the follower computes every step beside
  the lead and holds the session; the lead's loss promotes it in the same step (I7, I8; the ring's TAKE, chain-spec
  17.9d). Only I8's first follower keeps a warm link to the next block's lead (M6); another follower dials at TAKE.
  **Measured:** round 154 (14 Nov, the Mac on another network and this PC holding the same layers): a dead member
  replaced in the same step (130 ms, an ordinary step), a frozen one in 0.6 s; 154b a cut line dropped after 403 ms and
  the next word 0.54 s later; 154c ten random kills, ten takeovers in the same step. The follower cost 3 % of speed.
  One word near a tie changed after a takeover by another kind ("allows" became "expects").
- **The polite exit** (chain-spec 18.6, CH-I12): a goodbye between two steps moves the lead before the next message;
  no step waits.
- **Without a follower (the cold path)** (chain-spec 7, 18.3-18.5; capacity-spec 3c): a candidate greeted, joined,
  sent DIGESTS and fed the block's input from a source (a member of the block, the previous block's lead, the head's
  own log), then live. T_cold = greeting + P x w / the source's line rate + P x t512 / 512 (P positions, w = 8 KiB a
  position on the 35B: chain-spec 27.2). A few seconds at 2,048 positions; tens of seconds to minutes at 32,768 on a
  home line. The formula is a model: C3-M1 (capacity-spec 3c) measures it, owed.
- **The head's own process** (CH25): the journal resumes it on the same members (MT_BLOCK_JOURNAL, RESUME).
- **The fault matrix** FM (135 cells: fault x place x moment x replacement; its rules: a follower under 1 s, cold
  under 2 s + the feed, none a PAUSED or END line within 5 s): written, owed (tests-owed row 79; ten runs at night).
- **Under load** D1 withdraws followers first (capacity-spec 3b, the PRESSURE reading): about 28k sessions at once at
  1M users with a follower in every block, about 57k without (capacity-spec 1, the review's A-C1; a simulation's
  figure, not a measure).
- **A model's state** (open item C.13, chain-spec 23): AVAILABLE needs a lead and a follower from two networks
  (plan 03's table); a block with one holder is AT RISK.

### 1.2 What is left (the founder's requirement against what is built)
1. Under load the requirement fails by design: the cold path's T_cold is the pause. D1 withdraws followers in no
   particular order, so a long conversation on a slow line loses its follower as readily as a short one whose cold
   replacement costs a second anyway.
2. The cold path's feed is one source at a time; the source's uplink is the limit.
3. A cold candidate under pressure must pass the join's proof (capacity-spec 3b, A5) before it is fed: a round trip and
   a puzzle on the critical path.
4. Nothing measures the pause the person sees (the gap between two words at a takeover) as one number per event.
5. B.13's leftovers: a member running on the Mac itself; the head's own device leaving (the asker's device is the
   head: when it leaves, the person has left; nothing to replace; CH25 covers its process only).

### 1.3 The design
**(a) Followers where they buy the most seconds (the follower rank).** When D1 must withdraw followers (the head under
pressure in a block, capacity-spec 3b), the head withdraws first the followers whose block would be replaced cold the
fastest. For each block b of a conversation the head keeps
`Tc(b) = g + P x w x 8 / R_src(b) + P x t512(b) / 512` (ms; g the last greeting's round trip measured by this head, or
500 ms unknown; R_src the best measured uplink in kbit/s among b's sources, chain-spec 7e's order; t512 the slowest
candidate's 512-row figure this head measured, or the lead's). Under pressure the follower of the block with the
smallest Tc goes first; a follower whose Tc is under the bar `MT_BLOCK_FOLLOW_KEEP_MS` (default 1,000) is never kept
against D1. A follower whose Tc is over the bar is kept as long as the member's card says ROOM >= 1 (it holds a place
the swarm has). Nothing else of D1 changes: a member's room still decides.
**(b) The feed split across sources.** A cold joiner with k sources (b's members, b-1's lead for the messages whose
h_out matches, the head) is fed the range [0, upto) in k contiguous pieces, each piece from one source in proportion
to its measured uplink; the joiner computes in message order and holds a later piece until the earlier ones came
(each fed message is still checked against DIGESTS before it is computed: no new trust). A source that fails: its
piece goes to the next source (the 7e rule, per piece).
**(c) The replacement's reserve.** A member under load keeps `MT_BLOCK_RESERVE` places (default 0; proposed 1 when its
places are 8 or more) that only a join marked `"replace":1` may take; the HELLO of a head replacing a lost member
carries `"replace":1` and the epoch's CHAIN it replaces. A member gives a reserve place to at most one replacing join
per head per 60 s (a head cannot hold reserves by claiming losses: the claim is checked by nothing, so it is rate-bound
instead). The join's proof (A5) is waived for a reserve place (the place is freed within the idle limit if it is not
fed: capacity-spec C-I1).
**(d) The pause measured.** Every takeover (warm, polite, cold, replay) writes one line at the head:
`TAKEOVER b%d %s: loss seen at step %d, next word +%d ms (detect %d, decide %d, feed %d, first step %d)`, kind one of
warm|polite|cold|replay. FM's rules and the measures below read this line.
**Considered and not chosen:** a mirror of a lead's state (its new cache cells each step and a recurrent snapshot every
N steps, shipped to a standby that holds it in RAM without a place). Its arithmetic (chain-spec 27.2): the cells cost
6 KiB a position for a 13-layer slice against 8 KiB of rows, and a recurrent snapshot about 21 MiB; it saves the joiner's
compute but not the bytes, it still needs a free place at the takeover (the scarce thing under load), and a state
computed by one kind and continued by another moves near ties as a follower of another kind does. (c) gives the place,
(b) the bytes; the mirror would add a new trust question (a state nobody can check against DIGESTS) for a saving the
measures have not shown is needed.

### 1.4 States (a block's replacement, as the head sees it)
`COVERED` (a follower, Tc any) -> under pressure, D1 -> `COLD-OK` (no follower, Tc <= FOLLOW_KEEP_MS) or, if no follower
could be kept, `COLD-SLOW` (no follower, Tc > FOLLOW_KEEP_MS: the model's state says AT RISK for this conversation's
line, chain-spec 23's note). A loss in `COVERED`: TAKE; in `COLD-*`: EMERGENCY with (b) and (c). Pressure gone:
the WANT loop joins a follower again (unchanged).

### 1.5 Messages (only what is new)
- HELLO (head -> member, JSON): a new optional field `"replace":1` with `"chain_of":"<ch>"` and `"epoch":e` (the epoch of
  the lost member). An old member ignores unknown fields (block-layer-spec's rule for HELLO). Bytes: at most 80 more.
- No new message type. FEED keeps its form; (b) sends one FEED per source with its own [first, upto).

### 1.6 Failure cases
| case | what is seen | what happens |
|---|---|---|
| two blocks lose their leads in one step | two losses | each block on its own path; the step waits for both (CH-I8 unchanged) |
| the follower and the lead in one home lose power together | both lost within 10 s | cold path for that block; plan 03's AVAILABLE rule already asks for two networks; FLAP not counted (DIR-I21) |
| a feed source dies mid-piece | its piece stalls past the catch-up deadline (I11) | the piece moves to the next source; nothing computed twice (digests) |
| a head claims replacements to take reserves | `"replace":1` more often than once a minute | refused as an ordinary join (NO_ROOM), no penalty (could be honest) |
| no reserve, no room anywhere | EMERGENCY fails | PAUSED with the block named (chain-spec 23.3); the answer goes on when a place frees |
| Tc misjudged (the source's rate unknown) | R_src unknown | Tc taken as COLD-SLOW (keep the follower): the cautious side |

### 1.7 Invariants
- **C0-I1** a lost lead with a follower that owes nothing older is replaced in the same step (CH-I7, unchanged).
- **C0-I2** under pressure, a follower with a larger Tc is never withdrawn before one with a smaller Tc of the same head.
- **C0-I3** a reserve place is taken only by a join that names a lost member's epoch; at most one per head per 60 s.
- **C0-I4** every fed message is checked against its digest before it is computed, whichever source fed it (CH-I6).
- **C0-I5** every takeover writes exactly one TAKEOVER line; its "next word" time is the person's pause.
- **C0-I6** no switch of this section changes a word by itself: which member follows is a choice the head makes today;
  a takeover by another kind moves near ties as it does today (round 154's one word), judged by decision 199's line.

### 1.8 Measures first (all owed; none run here)
- **C0-M1** FM's 135 cells on the final mt-block (row 79), with the TAKEOVER line's times collected per cell.
- **C0-M2** round 154 again on the final binaries, PC and Mac with a follower each way, 20 kills: the TAKEOVER line's
  "next word" under 1 s in every one (prediction from 154: 130 ms to 0.6 s).
- **C0-M3** C3-M1 (capacity-spec 3c): T_cold against the formula at 512, 1,024, 2,000 positions; then (b) with two
  sources against one: the feed's time about halved (a guess) when the two uplinks are equal.
- **C0-M4** capsim with (a): the share of losses replaced in under 1 s at round 196's seeds, (a) against D1's order
  today (the simulator's question: does ranking by Tc keep most pauses under a second at the peak?).

### 1.9 Code it asks for, and where
- mt-block (the block lane; patch files in tools/mt-block/patches): (a) Tc per block and the rank in the WANT loop's
  release under pressure (MT_BLOCK_FOLLOW_RANK=0 off by default, MT_BLOCK_FOLLOW_KEEP_MS); (b) chain_feed's split
  (MT_BLOCK_FEED_SPLIT=0 off); (c) the reserve on the member and `"replace"` in the head's HELLO (MT_BLOCK_RESERVE=0);
  (d) the TAKEOVER line (always on: a log line only). None changes a word. Suite cases: FM's cells with each switch on.
- tools/chain-sim (capsim): (a)'s rank as a variant for C0-M4 (a patch file beside r967's).
- Not asked: the Mac's own member (B.13) waits for the Mac; the head's own device leaving has nothing to replace.

---

## 2. D.3: the step model too pessimistic for far chains (the refit plan)

### 2.1 What exists
- **Built 18 Nov (plan 07.16; speed-plan.md "The step model (refit)"):** tools/lab-chain/step_model.py: a step =
  `L + X(rows) + a + b rows + j [rows > 4] + G(guesser, k)` fitted per class by weighted least squares;
  tools/lab-chain/step_runs.csv (37 runs, 34 used).
- **Measured (round 419, 27 Nov):** SM1 FAIL with the writer's 13 runs in (two outside 15 %, both the writer's), SM1
  PASS without them (21 runs, 14 parameters, every run within 5 %). The round's own reading, kept here: the pass says
  the fit is good where it has nearly as many parameters as runs; class B's b came out -34 ms a row (B's three runs
  cannot tell b from the far guesser's f) and classes C, D, Dp have one run each (fitted exactly). **It does not show
  that the model predicts a chain it has not seen**, which is what the chooser and the plans need it for.
- **M253 (21 Nov):** no threshold at 5 rows on the Mac and this PC (passes grew 11-13 % from 4 to 5 rows; real steps
  ~14 ms a guess added): the j term has no support outside the friend's runs (open item D.16).
- The network itself does not use this model to choose: the chooser uses each candidate's measured rows_ms and the
  head's own pings (chain-spec 19; round 148b: own measures put the chain within 5 % of the best in 98-100 % of draws).
  The model's use is the lab's: predicting a chain before it is built, and plan figures (speeds per tier, 28.1's bars).

### 2.2 The design: a model composed of members, checked on chains it has not seen
- A class is a list of members, each with its device (and model), its layers, and whether it holds the MTP layer or
  the output. A step = sum over the members of (its round trip + its rows' transfer + layers x (alpha_d + beta_d x
  rows)) + the output's o_d on the device that holds it + G(guesser, k). Each device (and model) has one alpha, one
  beta, one o; f, w, wc as step_model.py. A device's measured table (07.11's rows_ms, 07.2's parts) replaces its alpha
  and beta when given (divided by its layers).
- **SM2, the check that matters:** leave one whole class out, fit on the others, predict the left class's runs. A
  class is "predictable" when each of its devices is seen in another class; else it is reported "not predictable:
  device d only here" (no figure). SM2 passes when every predictable class is within 20 % (a guess of what a plan can
  use; stated before any run). When the runs left are fewer than the parameters, it says "too few runs without this
  class" and gives no figure.
- **The runs it needs** (the measure plan): two runs or more of every class, at two or more row counts each (1 and 4
  rows at least); the classes of today's lab only (this PC and the Mac: the friend's lines are last, by the founder's
  order); each device's table by 07.2's parts in the same hour; the ring as its own class once its measure runs
  (INV-29). The friend's classes (A-D of 264) stay in the file as they are.
- tools/later-phase/step_compose.py (written with this file) does this; it reads step_runs.csv as is and a layouts file
  tools/later-phase/layouts.json (the classes' members, written from step_model.py's CLASSES text; named: the layouts
  of 264b-264e are read from that text, not from their logs: a check owed, D3-M0).
- **Found while writing its selfcheck (made-up data, no real figure):** while every chain holds all the model's layers,
  a device's fixed ms a layer cannot be told from the output's fixed ms (one solution of many is printed, said); the
  predictions are unique all the same. And a class like 264c (the Mac with 8 layers, a mix no other class combines to)
  is refused, not guessed: the data of 264 can predict at most the classes that are combinations of the others. So
  D3-M2 measures two classes of different splits and each device's table by 07.2's parts in the same hour, so that a
  third split (D3-M3) can be predicted and then measured.

### 2.3 Failure cases
A class whose device is nowhere else (said, no figure); a device's table missing rows (step_model's rule: the last two
rows' slope); a fit with a negative beta (said as a warning: a beta below 0 is no device's cost, the class's runs
cannot separate it); runs fewer than parameters (said, no figure).

### 2.4 Invariants
- **D3-I1** step_compose.py reads only; it writes nothing but its output.
- **D3-I2** no figure is printed for a class the fit could not see (the honest "not predictable").

### 2.5 Measures (owed)
- **D3-M0** the layouts of 264b-264e checked against their logs (the -Ts and the RPC order: plan 01's note on -dev).
- **D3-M1** `python tools/later-phase/step_compose.py` on step_runs.csv (the writer's runs left out, as round 419 did):
  SM2 per class. Prediction (registered here before any run): A, B, C, D not predictable or "too few runs" for at
  least two of them (the data are A-heavy), so SM2 says the data cannot yet answer D.3.
- **D3-M2** the Mac and this PC: classes M1 (the Mac 0-15, this PC the rest) and M2 (this PC 0-23, the Mac 24-39), MTP
  on this PC, 1 and 4 rows (no guesser and MTP 3), two runs each, with 07.2's parts: then SM2 on M1 and M2.
- **D3-M3** the prediction registered from M1 and M2 for a third split M3 (the Mac 0-7, this PC the rest), then M3
  measured: the model's first true prediction of a chain it has not seen.

### 2.6 Code
- tools/later-phase/step_compose.py and layouts.json (this round). Nothing in mt-block.

---

## 3. D.7: the guesser learns from the network's conversations on each member's device

### 3.1 What exists, and a correction
- The open item says "round 94 already taught it on the model's own answers (+6-9 %)". **The tried register says
  otherwise** and is the later record: round 94, 46k words, no gain; round 210 (the 0.8B on 842k words of its answers,
  the whole distribution) worse (English 72.6 -> 72.2, code 86.3 -> 83.3, Arabic +1.1); round 222 (normal answers
  only, a "hit the word" objective, answer words only) worse (English 72.6 -> 68.0, code 86.3 -> 83.0). The register's
  condition to go back: the network's own data, an objective that measures the first guess itself (not the
  distribution), and no data drawn at temperature 0.8. (The register's section 5 also records that round 94's "7
  points worse" came from the scoring tool.) **The open item's figure should be corrected** (section 9, OPEN-ITEMS).
- Decision 263 (2 Dec): D.7 alone waits until after the release.
- D.6 (built): the guesser and the word's choice stay on the asking device. So the only device that sees a
  conversation's words and its last hidden states is the asker's own; a member of a middle block never sees words.
  "Each member's device" therefore means: each person's own device, from that person's own conversations.
- Already learning, on the device, with no training: the n-gram guesser copies from the conversation (round 93). A
  copy memory across one user's sessions was simulated at +1-2 % (round 151) and not built.

### 3.2 The design (for after the release; nothing built now)
- **What learns:** the MTP layer's small adapter only (a rank-8 LoRA on its attention and shared-expert projections:
  a guess of what fits a person's device; the experts and the model are never touched: "only the guesser may
  change"). The base guesser stays; the adapter is a separate file in the program's data folder, deleted with it.
- **Its data:** on the asking device, during an answer, the head already holds layer 39's hidden state and the word
  that was chosen; it appends (hidden state, next word) pairs to a ring buffer on disk (bounded: at most 64 MiB a
  model; oldest out). Only answers the person kept (not regenerated) and only at the conversation's own sampling;
  a step the person stopped is dropped.
- **Its objective:** the register's: the first guess's hit (cross-entropy on the chosen word only, not the
  distribution), checked on a held-out tenth of the person's own buffer.
- **When it trains:** only while the device is idle by the member's own give-way rules (round 284's: the owner's
  programs first), on the CPU or the card's free room, at most N minutes a day (a guess: 10), never during an answer.
- **When it is used:** only when its held-out first-guess hit beats the base guesser's by at least 2 points on the
  same held-out words (a guess, stated before any run); else the adapter is not loaded. A new adapter replaces the old
  one only by the same test.
- **Nothing leaves the device.** A shared update (many people's adapters merged) is a later design with its own
  privacy spec (privacy-spec's rules; an adapter trained on one person's words can leak them: membership inference):
  not proposed here.
- **Words:** the guesser decides how many rows a step checks, and a step of other rows moves near ties (round 151b's
  "CSV rows"; decision 199's line). So the adapter can change a person's words: behind a switch that is off
  (`dn.guesser.learn`, the program's setting, and MT_BLOCK_MTP_ADAPTER at the head), 302's gate before any default.

### 3.3 States
`OFF` (the default) -> the person turns it on -> `COLLECTING` (the buffer grows; no training under 20k words: a guess)
-> `TRAINING` (idle only) -> `CANDIDATE` -> held-out test -> `IN USE` or back to `COLLECTING`. Any time: off ->
the buffer and the adapter deleted.

### 3.4 Failure cases
The buffer full (oldest out); training interrupted by the owner (dropped, starts again next idle time); the adapter
worse (not used); the model updated (the adapter is tied to the model's hash: dropped, the buffer kept if the hidden
size is the same, else deleted); a device too weak to train (stays COLLECTING; said in Settings).

### 3.5 Invariants
- **D7-I1** nothing of the buffer or the adapter leaves the device.
- **D7-I2** an adapter is used only after it beat the base on held-out words of the same person.
- **D7-I3** training never runs while an answer is being written or the owner's programs need the device.

### 3.6 Measures first (after the release; owed)
- **D7-M1 (offline, the lab):** the register's condition met as far as the lab can: the lab's own chat answers at the
  chat's sampling (not 0.8), split by "person" (a person = one kind of question, 20k-100k words), train the adapter on
  the first 80 % of each, test the first-guess hit on the rest, against the base. Prediction (a guess, from rounds 94,
  210, 222): no gain or under 1 point at these sizes; the design is built only if a person's adapter gains 2 points.
- **D7-M2** the speed it buys on this PC alone (words a second with the adapter against without), then 302's gate.

### 3.7 Code (after the release; none now)
The engine and program lanes (the buffer, Settings' switch, the idle trainer), mt-block's head (loading an adapter
for its MTP context), the private llama.cpp copy (LoRA on the MTP layer: llama.cpp loads LoRA adapters today; that the
MTP layer takes one is NOT VERIFIED). A training script in tools/later-phase only when D7-M1 is registered.

---

## 4. D.8: many users at once on real lines; a second candidate at each guess

### 4.1 What exists
- **Throughput (measured, the lab chain of llama-server):** 8 people gave about 3.2 times one person's words at home,
  5.3 times with a far line (rounds 33-34); guessing and batching compete (round 60); "guess only while one or two
  write" (round 62, SPEC_MAX_BUSY=2) built in our server, still behind plain batching at 4 people on RMo3 (68af).
- **mt-block:** a member computes several heads' rows in one pass (round 177: correct, the same text every run; no gain
  here because the member was not the bottleneck: 1.0-1.1 times one alone). Two sessions' rows in one product (E-05)
  are not planned (the review's B10: the batch moves numbers). The pipeline on the head (several steps in flight) built
  in M251; its gate predicts +0-10 % with MTP. A member's expert cache serves steps of at most 8 rows (D.17: the
  mend behind a switch, plan 12 Q31).
- **Simulated:** capsim and tiersim (capacity under load; rounds 196, 200; verdicts rounds 550, 551).
- **The second candidate (measured):** at a rejected first guess, the drafter's second candidate is the target's word in
  60.1 % (round 94's data; round 71: 59 %): about 60 % of the first-guess misses saved (81.7 % -> about 92.7 % a
  position). Round 71 did not build the branch: on this hybrid model a branch costs about 4 rows (the recurrent state
  is copied a branch). The register's condition: an attention-only model (one row a branch), "worth a measure".

### 4.2 The design
**(a) Throughput on real lines is a measure, not a mechanism.** The network serves many people by many chains; a
member's places (capacity-spec) and the head's order (tiers-fairness-spec 8) decide who serves whom. What is not known
is a member's words a second for all its sessions together on a home line with real far heads. The design is the
measure D8-M1 and, from it, the member's places per tier (05.1's measure feeds MT_BLOCK_PLACES).
**(b) The second candidate, for attention-only models only.** At each guessed step the head sends the first guess
chain (k rows) and, at the position where the drafter's top probability is under `p2` (a guess: 0.6), one extra row
holding the second candidate in a tree mask (the row's attention sees the prefix up to its parent only). The target
checks both branches in one pass; the longer accepted branch wins; the cache keeps only the accepted branch (the other
row's cells removed: seq_rm). On a model with recurrent layers the switch is refused at start (`second candidate:
this model has recurrent layers (one branch costs a state copy): off`).
- Bytes: one more row a step (8 KiB on the 35B's width; on GLM its own width) on every hop.
- Words: verification is exact at temperature 0 and by rejection at the chat's sampling; but the step's rows change
  their number, and a batch of other rows moves near ties (decision 199's line). So: behind a switch
  (MT_BLOCK_SECOND=0 off), 302's gate.

### 4.3 Failure cases
A recurrent model (refused at start); a member of an older version that does not take a tree mask (the head's HELLO
names the feature; a member without it: the switch off for that chain, said once); a branch row past the cache's 8-row
limit (counted in the step's rows; D.17's limit applies as to any step).

### 4.4 Invariants
- **D8-I1** with MT_BLOCK_SECOND off, nothing of (b) runs and the wire is byte for byte today's.
- **D8-I2** the accepted text with (b) on is the target's own choice at every position (no word the target did not
  pick at its sampling).

### 4.5 Measures first (owed)
- **D8-M1** this PC and the Mac (the Mac in the second home when the founder moves it back; else on one network, said),
  final mt-block: 1, 2, 4, 8 heads at once on this PC through the real link to one member on the Mac, MTP 3, 256 words
  each, in turn twice: the member's words a second in all and each head's. Prediction: the total grows to about 3x at 8
  (rounds 33-34's lab chain), each head's speed falls under its tier's bar at 4 or more on the Mac's member (a guess).
- **D8-M2** the second candidate needs an attention-only model in the lab. None is held now: GLM-4.7-Flash was set
  aside as weaker than the lab's model (speed-plan.md, 11 Nov; that it is attention-only is NOT VERIFIED here), and
  GLM-5.3-Flash is a hybrid like ours (34 of 45 layers linear: handoff 28.1), so (b) would be refused on it. The model
  is chosen with F.1; its download is named in the findings before it starts (plan 12's approval). Then: the
  acceptance with and without (b) on round 94's prompts; then words a second. Until such a model is the network's,
  (b) is not built.

### 4.6 Code
- (a) none. (b) the private llama.cpp copy (the tree mask in a member's batch; the LLAMA lane) and mt-block's head
  (the extra row, the branch's acceptance, seq_rm), MT_BLOCK_SECOND off; only after an attention-only model is the
  network's and D8-M2's acceptance figure says the saving holds on it.

---

## 5. D.13: the question picks the experts

### 5.1 What exists (measured; parked by the founder 15 Nov)
- **Round 246:** at 64 experts a layer, the most used overall hold 47.7 % of an answer's picks, the question's own
  60.5 %, the question and the answer's first 16 words 67.0 %, the answer's own (the ceiling) 86.7 %. Code gains most
  (31.4 -> 51.8), Arabic least. One answer is compact; the model's use over many is broad.
- **M249:** a member whose card holds the conversation's kind answers only 2-5 % faster, because the manager already
  readies the question's experts (seats every 32 words from use). The work order's verdict: "not a design driver".
- So the first half of the founder's idea (ready the question's experts on the card before the first word) is what the
  manager does after a few words; the measured room left is small on one device serving one conversation.

### 5.2 What is not measured, and is the network's case
A member serves several conversations at once (places). Their steps share one expert cache (and, with D.17, one
cache of at most 8 rows a step). If the conversations are of different kinds, the seats chase all of them; if of one
kind, they share. Nothing measured says how much a member loses to mixed conversations. That is the only part of D.13
that could matter to the network, and it is cheap to measure offline from round 246's dump.

### 5.3 The design (built only if D13-M1 shows a gain)
- **The kind label:** the asking device labels a conversation by a coarse kind, from the text it already holds (the
  program's language and a code-or-not test: four labels, en, ar, code, other). No small model.
- **Where it goes:** nowhere new. The head keeps, for each member it used in the last hour, the labels of the
  conversations it sent there; among candidates the head's order already ranks equal (tiers-fairness-spec 8's (4) tie,
  the drawn pair), the one that served this label last is taken. No message carries the label; a member learns nothing
  it does not see in the rows anyway. Members of different heads are not coordinated (no global map of kinds: it would
  tell every head what others ask).
- **Words:** a member of the same kind gives the same bytes (I2); the preference only reorders candidates the head
  could already pick, so it changes no word that the choice itself would not change today. Still behind a switch
  (MT_BLOCK_KIND_STICKY=0 off) until D13-M2.

### 5.4 Failure cases and invariants
A label wrong (the cost is a cache less warm; nothing else); a member gone (the preference is a tie-break only).
**D13-I1** the label never leaves the asking device. **D13-I2** the preference acts only on the head's tie (it never
overrides R1-R7 of the head's order).

### 5.5 Measures first
- **D13-M1 (offline)** `python tools/later-phase/expert_mix.py results/r246/router.bin --kinds results/r239/texts.json`:
  a member's cache of C experts a layer (C = 64, the manager's seats: reseat every 32 words, half-life 256) replayed
  for K = 1, 2, 3 conversations interleaved step by step, matched (one kind) against mixed (three kinds): the share of
  the answer's picks found in the cache. Prediction (a guess): mixed at K = 3 loses 5-15 points against matched; under
  5 points, D.13 closes for good.
- **D13-M2** only after M1 shows 5 points or more: a real member on this PC's card serving three heads, matched against
  mixed, words a second each.

### 5.6 Code
tools/later-phase/expert_mix.py (this round). mt-block's head (the label's memory and the tie-break) only after D13-M2.

---

## 6. F.3: reserving a member's resources; graduated penalties; memory residency; speed classes

### 6.1 What exists (most of F.3 is already decided or built)
- **27.1, reserving during a job:** settled (member-offer-spec 14, "27.1 settled"): the founder's later rule (the
  network never dictates what a member does on his own device) overrules "cannot take resources back". What stands:
  resources taken up front (places' memory, the card kept warm while a chain runs: decision 90), lowering by notice
  (T_NOTICE), stop now, and the member gives way to its owner's programs (round 284; 14b's paging watch, OFF-I7).
- **Graduated penalties:** built as the head's FLAP (block-layer-spec, B.15, plan 03.9): a member lost mid-work without
  a goodbye is kept out by that head 10 min x 2^(flaps - 1), at most 2 h (24 h after 3 conversations), forgiven after 7
  days; the head's own outage is nobody's flap (DIR-I21). A goodbye, a notice or a stop now is never counted. The
  integrity ladder (decision 91) is for cheats only. Each head judges alone (no blame is gossiped).
- **27.3, the network's own protocol:** built: the direct hand-off ring (chain-spec 17), the entries of repeated
  beginnings (plan 05.11, MT_BLOCK_OPENINGS off until PF1).
- **28.1, speed classes:** built as tiers (tiers-fairness-spec 7-9, mt-block v2.46, round 340): a tier table per model
  (`MT_BLOCK_TIERS`, the bars "assumptions until measured"), a candidate serves tier T when the head's own measure meets
  the bar; the price of a tier is the economy's named parameter TIER-PRICE (no number: decision 297).
- **27.2, memory residency:** R88 (11 Nov): zero expert pages left a running server in three write windows; one valid
  cycle took 39.9 % of a closed server's standby pages; "no residency guard now", to revisit if a real problem shows.

### 6.2 What is left
(1) The founder's 27.2 point that a device's class should be its measured steadiness, not its declared memory: the
head's measure today is a median (D-R3's `expected(c)`), which hides a member whose steps are mostly fast and
sometimes very slow (experts read back from the disk). (2) The member's own watch sees paging (14b) but not its model's
pages being read again from the disk (hard faults on the model file), the R88 effect. (3) The tier bars are guesses.

### 6.3 The design
**(a) The bar on the slow steps.** The head's test for tier T uses the 90th percentile of the candidate's last 64
measured steps (of the same rows) instead of the median, when it has 16 or more; fewer: the median, as today.
`MT_BLOCK_TIER_P90=0` (off by default until F3-M2). A member whose p90 is over twice its median is also ranked last
inside its tier (its steadiness counted, not declared).
**(b) The member's watch of its model's pages.** Every 2 s with 14b's readings, the member reads its own process's major
page faults (Linux /proc/self/stat field 12; macOS task_events_info's faults less the cow faults: NOT VERIFIED as a
major-fault count; Windows the process's hard faults are not in a per-process counter: the PageFaultCount mixes soft
and hard; ETW is too heavy: on Windows the watch reads the system's Memory\Page Reads/sec while the member serves and
no other session of it is idle, named as a coarser reading). RELOAD: over 200 major faults a second (a guess) on two
readings in a row while it serves: the places not in use are withdrawn (14b's LOW rule), and the member's log says
`RELOAD: its model's pages read again from the disk (%d a s): places not in use withdrawn`. No notice, no penalty.
**(c) The tier bars measured.** Each model's release metadata (05.9's `tiers`) carries bars from F3-M3 instead of the
assumptions.
**Not designed:** a network-wide reputation for steadiness. Self-reported figures are untrusted (the review's A-C2);
each head's own measure is the only one that counts, as the FLAP rule.

### 6.4 Failure cases
Too few steps for a p90 (median, as today); the fault counter unreadable (the watch off, said once); a member's faults
from another program's file (the counter is the member's own process on Linux and macOS; on Windows the system's,
named: RELOAD may act on another program's reads: it only withdraws places not in use, never cuts an answer).

### 6.5 Invariants
- **F3-I1** no rule of this section cuts an answer or penalizes an owner's use of his device.
- **F3-I2** a member's class is the head's measure of it, never its own report.

### 6.6 Measures first (owed)
- **F3-M1** R88's cycle again with the member's (b) reading on (Windows' Page Reads/sec): does the reading rise when
  the 7 GB file is written and the next answer is slower? Ten cycles.
- **F3-M2** from heads' existing logs (the STEP lines of past suites and real runs): the p90/median ratio per member,
  CPU and card. If every member's ratio is under 1.3, (a) changes no choice and stays off.
- **F3-M3** each model's words a second per tier on the lab's devices: the bars from measure.

### 6.7 Code
mt-block (the block lane): (a) MT_BLOCK_TIER_P90 in tier_order's test and the rank; (b) the RELOAD watch beside 14b's.
None changes a word (a choice among candidates of the same kind; the cross-kind choice is today's).

---

## 7. G.4: the scale designs, what is still open

### 7.1 What exists
The review's scale findings (engineering-review 2.3) and where each stands: A-C1 capacity (capacity-spec, 3b built in
plan 05.4; simulated: capsim rounds 196 and 550); A-C2 Sybils and cheating (integrity-spec, the hidden exams, A9's
quarter for new identities); A-C3 privacy (D2 still the founder's: the entry relay or the address seen; privacy-spec);
A-C4 update trust (update-trust-spec, our TUF client: spec 42); A-H1 the directory (directory-spec, dirsim, decision
114); A-H2 a head's top cards (directory-spec 6, round 148b); A-H3 correlated failures (two networks for AVAILABLE;
failure-domain tags: plan 03); A-H4 the latency budget (latency-observability-spec; the ring); A-H5 reachability
(link-path-spec: relays on members, IPv6); A-M1 versions (numerics version, decision 232); A-M2 health without a
center (latency-observability-spec part B: a draft). F3 (the follower released and taken again) passed ten times.

### 7.2 What is open
1. **The price under load against Sybil hoarders.** Round 550 (round 196's 30 runs at 100k): with A8 and A9, hoarders
   still hold 42 % of the places at the peak; honest places hold C-I7 (90.4 % of base). The founder agreed the answer is
   a price under load (14 Nov 22:10). That price now exists as a design: economy-protocol-spec 7.2's fast multiplier m
   (CAP-HOOK-PRICE), with no numbers (decision 297: numbers only from the simulator's runs; the pay path off).
   **Not measured:** whether m, at any numbers, takes the hoarders' share down, since a hoarder pays in credits it must
   first earn by verified work (no stake: decision 297 / Q43).
2. capsim's local pressure reading (open item G.41, round 967): written, not run.
3. A-M2's health view: a draft; its own design round (latency-observability-spec part B), not this file's.
4. D2 (privacy's entry relay): the founder's.

### 7.3 The design: one simulated question, then the numbers
- **The question:** with a price m(L) per step under load, how much of the peak's places do hoarders hold, against
  their credits? A hoarder identity holds a place by a one-row STEP every 25 s (capsim's hoarder); each STEP costs
  `price(step) = base x m / 1000` credits; an identity's credits come only from the work it served (verified,
  economy-spec) and from nothing else (no grant to a new identity beyond what the economy's fixed rules give: the
  simulator reads them).
- **capsim's change (a variant, `--price`):** each identity has a balance (start: the economy's newcomer rule; 0 if
  none); a hoarder's STEP is refused when its balance is under the price (the place then frees by C-I1's idle limit);
  honest heads pay the same; m follows 7.2's formula from the swarm's load. Output: the hoarders' share at the peak,
  honest served against base, and the price an honest person paid in the peak's hour.
- **The econ-sim's half:** the same numbers in tools/econ-sim (ES1) as a scenario, so the numbers the simulator
  proposes for 7.2 (decision 297) are the ones capsim judged.
- **The rule written before any run (G4-R1):** the price is adopted (proposed to the owner with its run, decision 297)
  only if, at round 196's seeds, the hoarders' peak share falls under 10 % and the honest person's price in the peak
  hour is under 3 times the base (both guesses of what is acceptable, stated now; the owner decides the numbers).

### 7.4 Failure cases and invariants
A hoarder that earns honestly first and hoards after (it pays as anyone: the price is the defence, not a ban); a price
that also prices out honest people (G4-R1's second half). **G4-I1** no credit is made by the price (it is paid into
the pool: economy-protocol-spec 7.2, plan 12 rule 2). **G4-I2** a person asking is never refused by the price while
the pay path is off (decision 297: a release ships without it).

### 7.5 Measures (owed)
- **G4-M1** capsim `--price` at round 196's seeds (30 runs, 100k), m's numbers swept (three settings of M_MAX and L0),
  then G4-R1. **G4-M2** G.41's run (round 967's variant) first: its result changes the pressure reading the price
  depends on.

### 7.6 Code
tools/chain-sim (capsim; a patch file beside r967's, the chain-sim lane) and tools/econ-sim (a scenario; the econsim
lane). Nothing in mt-block or the ledger until G4-R1 holds.

---

## 8. What is owed (summary for docs/tests-owed.md)
C0-M1 to C0-M4; D3-M0 to D3-M3; D7-M1, D7-M2 (after the release); D8-M1, D8-M2; D13-M1, D13-M2; F3-M1 to F3-M3;
G4-M1, G4-M2. The two scripts' own checks: `python tools/later-phase/step_compose.py --selfcheck` and
`python tools/later-phase/expert_mix.py --selfcheck` (made-up data only; passed when written: section 9 of the round's
notes).
