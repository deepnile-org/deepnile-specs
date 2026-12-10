# Capacity and admission: specification (draft 1, 14 Nov 2026; the architecture review's C1)

## ملخص بالعربي
- **المشكلة:**
  - على مليون مستخدم و100 ألف جهاز، الشبكة تقدر تخدم حوالي 28 ألف محادثة في نفس الوقت لو كل حتة ليها ظل، وحوالي 57 ألف من غير ظل (المراجعة C1).
  - النهارده مفيش أي نظام بيقرر مين ياخد مكان لما الأماكن تخلص.
  - وكمان أي حد يقدر يحجز أماكن من غير ما يستخدمها.
- **المستند ده بيحدد:**
  1. **كل مكان عند عضو "عقد" له مدة.** لو الرأس ما جدّدهوش يتشال لوحده، فمحدش يقدر يحجز أماكن ويسيبها.
  2. **الظل بس لما يكون فيه مكان فاضي** (قرارك D1). وقت الزحمة، البديل بيتجهز من سجل الرأس، والتمن وقفة ثواني.
  3. **حدود لكل هوية ولكل شبكة بيت:** محدش ياخد أكتر من نصيبه، وميزانية للسؤال الطويل.
  4. **وقت الزحمة:**
     - طابور فيه وقت انتظار متوقع، بدل ما يتقاله "مفيش".
     - أولوية لأجهزة الناس اللي بيدّوا الشبكة، محسوبة على كل جهاز لوحده (زي BitTorrent).
     - لغز صغير بيتعدّل حسب الزحمة، يبطّأ اللي بيغرّق الشبكة بطلبات.
  5. **اختيار السلسلة:** الرأس بيبص على عينة صغيرة من أحسن البدايل ويختار الأقل حمل (ما يسمّى "قوة الاختيارين")، فمفيش جهاز واحد يتزحم.
- **قبل أي كود:** محاكاة على 100 ألف جهاز، بالحمل الحقيقي اللي قسناه (r161)، وطلب أكبر من المتاح.

## 1. Scope and numbers (from the review; to be re-measured by the simulation of section 7)
- **Supply at the evening peak:** 50% of 100k members online, 4 sessions each, a 122B chain of about 3.5 members.
  - With a follower in every block (WANT=2): about 28k sessions at once, 2.8% of 1M users.
  - Without followers: about 57k.
- **Measured limits that lower this:**
  - a CPU member is full at about 2 users (r161);
  - a 10 Mbit uplink carries 4-5 sessions (plan 4.7);
  - owners use their own cards at the same peak.
- **Not covered here:** prices and rewards (the economy, handshake 8 and 13). This spec decides who gets a place and in what order. What it costs is the economy's.

## 2. Requirements
- **A1 No hoarding:** a place unused for its lease is free again, whoever held it.
- **A2 Fair shares:**
  - no identity, and no home network (a /24 of IPv4 or a /48 of IPv6), holds more than its share while others wait;
  - the share is 1 session per identity and 4 per network block, to be tuned by the simulation.
- **A3 Known waiting:** under load a request waits in a queue with an estimate, or is told plainly that no chain exists now. It never fails silently.
- **A4 Contributors first:** under load, a device that served others recently is served before one that did not. This is measured locally by each member: who served me, whom I served. There is no central ledger.
- **A5 Cheap to abuse is not allowed:** opening sessions faster than the A2 limit costs a proof of work whose difficulty rises with the load (Tor's onion-service defence, 2023). Normal use costs nothing measurable.
- **A6 No hot spot:** no member gets more than its sessions because others chose it at the same moment. The choice is spread (power of two choices).
- **A7 Long prompts do not starve others:** a member decodes in fixed chunks (decision D4, block-layer spec 8). A prompt also has a budget in tokens per session (8k by default) against floods.

## 3. Mechanisms
- **Leases (A1):**
  - every session at a member has a lease of 60 s, renewed by any message (a STEP or a PING; PINGs every 30 s while idle);
  - an unrenewed lease ends the session: the block layer's I6 and I14;
  - a member's free count in its card is current, so heads do not ask full members.
  - *A hole found while writing the simulator (14 Nov):* PINGs alone would keep a place forever, so a hoarder that only pings would never lose it.
    - A PING keeps a place only within the **idle limit:** the time since its last STEP. That is 120 s normally, and 30 s while the member is **full**: every place held, and a join refused in the last minute.
    - *Round 340 (decision 180 (7)):* "full" for the idle limit is read as **under load**: a join refused for want of a place in the last minute, whether or not a place has freed since (A9's reading, 3b). With the first reading, the first idle place to end made the member not full and the others kept 120 s: which ended depended on which looked first (round 338's P2). *Confirmed as written (decision 248 (h), 28 Nov 2026: the 30 s while
      full, under load, and the 120 s otherwise; round 493).*
    - A conversation whose place was taken back joins again at its next question. Its head replays its journal: the cost is the prompt's time, and the text stays exact (I2).
  - *Specified for the code (plan 05's round 05.1, 17 Nov):* block-layer-spec 8, "Places, shares and the idle limit" (CAP-I8 to CAP-I10). **Built: round 05.1 (mt-block v2.42, 18 Nov; its tests owed: P1, P2).**
- **Preemption under load (A8, new):**
  - a full member that gets a join from an identity with a higher score (A4) than the lowest held session's may end that session;
  - only a session that is between answers (no STEP for 10 s) is ended, with ERROR(PREEMPTED) and a time to come back;
  - the 25% of A4 for new identities is never preempted by score, only by its own idle limit.
  - Without preemption, a Sybil army that keeps one-row STEPs every 25 s holds places at the cost of a puzzle per identity. Shares per identity do not stop it: identities are cheap next to places.
- **New identities' pool under load (A9, new; found by the simulation, 14 Nov):**
  - the simulator showed hoarders, new identities with a puzzle each, holding 60-70% of all places at the peak; A8 cut that by a tenth only;
  - so a member under load (a join refused in the last 60 s) gives identities younger than 7 days at most a quarter of its places together (places ÷ 4, rounded down);
  - an army of new identities then holds at most a quarter. One aged first costs a week per identity, and the directory's weight (D-R4) grows only with work that matched;
  - honest newcomers share that quarter at the peak. That is the price of an identity without a history, and it holds only under load.
- **Followers (decision D1):** a follower only while the swarm has spare room. Under load, cold replacement from the head's log. The block layer, section 7, since r190.
- **Shares (A2):**
  - the member counts sessions by identity (the v2 HELLO's instance id, then the device key in phase 3) and by the peer's network block, as the link sees it;
  - beyond the share, it answers ERROR(BUSY) with a time to come back.
  - *Specified for the code (05.1):* 4 places a network block at one member (decision 109 (1)); block-layer-spec 8. **Built: round 05.1 (mt-block v2.42, 18 Nov; its tests owed: P3, P4); the link's partner network not yet (every head through the link is "link").**
- **The queue (A3):**
  - a head that finds no chain asks the directory for an estimate: the swarm's free places and the arrival rate give an expected wait;
  - the request waits at the head with that estimate shown, and is retried with jitter;
  - nothing queues at the members.
- **Contributors first (A4):**
  - each member keeps a local score per identity: the work that identity's devices did for this member's chains in the last 24 h, decayed;
  - with more requests than places, the higher score goes first;
  - new identities are not starved: a fixed share of places (25%) is served in arrival order.
- **The puzzle (A5):**
  - a member under load (queue over its places) publishes a difficulty in its card;
  - a HELLO with intent "join" must carry a proof: a nonce whose BLAKE2b with the member's key and the time has that many leading zero bits;
  - the difficulty rises while the load lasts and falls back within minutes. The cost at difficulty 0 is nothing.
- **The choice (A6):** the head draws 2 candidates for each block from the top K of its region (K = 16; the directory's spec) and takes the one with more free places, then the faster. Asking two and taking the better is known to flatten the load (Mitzenmacher, 2001).
- **Prompt budget (A7):** 8,192 tokens of prompt per session by default; beyond, the head refuses plainly before sending. Chunks of 64 rows at the members. *(Round 05.1, 18 Nov: the context bounds a session at 2,048 positions a place today, below 8,192; MT_BLOCK_PROMPT_MAX waits for plan 04's B.18.)*

## 4. States (a member's place)
```
FREE --HELLO join (share and puzzle ok)--> HELD (lease 60 s) --any message--> HELD (renewed)
HELD --no message for the lease / no STEP for the idle limit (120 s; 30 s under load: round 340) / BYE / a deadline (I14)--> FREE
HELD, between answers --a join from a higher score while full (A8)--> FREE (ERROR(PREEMPTED, retry after) to its head)
any --over the share--> ERROR(BUSY, retry after)
```

## 5. Invariants (each a check of section 7's simulation or of the block suite)
- **C-I1:** a place without a message for 60 s, or without a STEP for the idle limit (120 s; 30 s while the member is under load: a join refused for want of a place in the last 60 s, round 340), is free again within 1 s more.
- **C-I7:** with 10% of identities hoarding (one-row STEPs every 25 s, as many identities as places), honest users still get at least 80% of the places they would get without hoarders (with preemption; the simulation reports it without, too).
- **C-I2:** with demand at twice the supply, no identity holds more than its share, and no network block more than 4.
- **C-I3:** with demand at twice the supply, every request either gets a chain or an estimate. The estimates are within 50% of the waits measured.
- **C-I4:** contributors' requests wait less than others' under load, and new identities still get their 25%.
- **C-I5:** the busiest member's sessions are at most 1.5 times the mean of its swarm (the hot-spot test).
- **C-I6:** an attacker opening sessions 100 times faster than the share gets at most its share, and pays the puzzle's work for every attempt.

## 6. Decisions
- **Already decided:** D1, followers only with spare room (decision 83). D4, chunks (decision 83).
- **Open for the founder:**
  - the shares' numbers (A2);
  - the 25% for new identities (A4);
  - whether a contributor's priority may also be bought (the economy).

## 7. Before any code: the simulation
- **The simulator:** chainsim.py extended, or a new one.
  - 100k members drawn from measured device kinds;
  - r161's load figures (LOAD_X 0.48, not chainsim's optimistic 0.12);
  - evening curves of demand, with peaks of twice the supply;
  - 10% of identities hostile (hoarders, flooders);
  - owners taking their devices back at random.
- **It reports:** sessions served, waits, the estimates' errors, the hot-spot ratio, and what the hostile identities got. Each of C-I1 to C-I6 is checked.
- **The code follows,** in the block layer (shares, puzzle, leases) and the directory (free places, difficulty, estimates).

## 3b. Under load, exactly (plan 05's round 05.4: A3, A4, A5, A8, A9; specified 17 Nov, not yet built)
- **With the economy's protocol (economy-protocol-spec 7.2, 8.2, 8.3; noted in round 588):** A3's queue is 8.2's (one, in arrival order); A4 is removed under load (decision 168 (2)), so C-I4 is restated by 8 (no contributor goes first; new identities' room is 8.3's capable newcomer); the price hook CAP-HOOK-PRICE is 7.2's m.
(The plan's line: capacity-spec 3 (A4, A5, A8, A9 made exact) and 5 (C-I4, C-I6, C-I7 as the suite's cases); block-layer-spec 5 The block-layer-spec 5 part is written with the code.)
(the HELLO's "pow", ERROR(PREEMPTED)); directory-spec 4a (field 9's second byte is the difficulty, already reserved).
- **First, the verdict:** read round 196's three seeds (results\r196\, the JSON per variant) against its registered
  predictions. Build A9 if `hoard` with A9 leaves honest users at least 70% of base's places (round 196's draft
  figure was 36-58% hoarded); build A8 only if `noa8` against `hoard` differs by more than 5 points of honest places
  (the first seed: "A8 cut it a tenth"); the puzzle always (it costs nothing at difficulty 0). Write the verdict in
  the findings before any code.
  - *The verdict (round 550, 28 Nov 2026; results\r196 and results\r550-r569\r196, 30 runs at 100k members, seeds
    1-3; read by experiments\r550-verdict.py; the reading registered before the last five ran: honest places = the peak of
    honest places, a point = 1% of the same seed's base, the mean of three seeds):* hoard (A8 and A9 on) leaves the honest users 90.4, 89.9 and
    90.9% of base's places at the peak (the mean 90.39%, over 70): **A9 is built** (as it is, behind MT_BLOCK_NEWCOMERS)
    and stays off until a key's age outlives a member's run (its record, below); A8 buys 4.87, 4.22 and 4.75 points (the
    mean 4.62, not over 5): **A8 is not built:** it stays behind MT_BLOCK_PREEMPT, off, a lab switch. No seed falls on the
    other side of either line. By the other reading, which decides nothing, A8 cuts the hoarders' share of the places at the
    peak by 12.5-15.2 points and A9 by 9.1-11.1; with both, the hoarders still hold 42% of the places at the peak (C-I7 by
    honest places holds: 90%). Round 196's predictions: (1) PRESSURE served 1.43 times base at every seed, (2) topk 4%, (5)
    the estimates within 50% for 21-23% (C-I3 fails: A3's estimate stays unshown), met; (3) base's members full at half
    load 10.1-10.3% (the line under 10%), (4) C-I7 predicted to fail (it holds), (6) followers always served less than base
    (exactly the same: D1 as first written never acts at 100k), missed. D1's PRESSURE (block-layer-spec 7, round 201) is
    confirmed; named: the simulation's pressure is swarm-wide (the 30-s snapshot), the code's the greeted candidates' (120 s),
    and the card carries no refusal: whether the local reading keeps the 1.43 is not measured.
  - *The local reading as a variant (round 967, 9 Dec 2026; written, not run; open item G.41):* capsim's `pressure-local`
    (tools\chain-sim\patches\r967-capsim-pressure-local.py) gives each head only what the candidates it greeted said: it
    greets the cards of every view it draws and, while it holds a follower in a block, greets again every 30 s the
    candidates it holds there (the probe's period is the simulation's assumption); a greeted candidate that refused a join
    less than 60 s before says so, and the head is under pressure in that block for 120 s after it last heard it. A
    follower is taken with ROOM at least 2 and no pressure of the head's own; it is released after ROOM 0 or the head's own
    pressure lasted 30 s. `pressure-local-own` also counts a refusal of the head's own join at once. Its output says how
    often the two readings agreed when a follower was wanted. The question it answers: served against base at round 196's
    seeds, beside `pressure`'s 1.43; if the local reading loses it, a card bit for refusals is the directory lane's.
  - *The pause, the follower rank and the price as options (round S5b, 10 Dec 2026; written, not run; later-phase-spec
    1.9 and 7.6):* capsim's `--pause` (a measure only: 3c's T_cold per lost lead, the person's pause written per loss),
    `--follow-rank` (C0-M4: D1's release in ascending T_cold, a follower over `--follow-keep-ms` kept while its member has
    room) and `--price` (G4-M1: economy-protocol-spec 7.2's m against the hoarders' credits); all off, and with them off
    every figure is as before (tools\chain-sim\patches\s5b-capsim-pause-price.py). Their questions and assumptions are
    later-phase-spec 1.9's and 7.6's as-built notes.
- **Whose identity:** the head's key (plan 06), or, while heads have none, nothing is scored (every head is "new" for
  A9's age and score 0 for A4: named; A5 still works, it needs no identity).
- **A5, the join puzzle:** a member's difficulty `jd` (0-22 bits) is in field 9's second byte and in HELLO_OK
  (`"jd":N`). A HELLO with intent join must carry `"pow":"<16 hex>"` when jd > 0: an 8-byte nonce such that
  BLAKE2b-256("DNILE-JOIN1" | the member's key (32) | the minute, u32 unix_s/60 | nonce) starts with jd zero bits;
  the minute or the one before is accepted. Missing or weak: ERROR(BUSY) `a join needs a proof of %d bits
  (capacity-spec A5)`. jd moves once a minute: +2 while FULL and more joins were refused in that minute than the
  member has places; -2 otherwise; at most 22 (about 2.3 s of one core at the 1.8 M hashes a second that
  directory-spec 4a's "30 bits in ten minutes" implies: measured on this PC in this round's selftest).
  - *Each attempt its own work (the audit of 19 Nov, finding 9; C-I6):* the proof above names the member and the minute
    only: one proof admitted any number of joins, from any heads, for two minutes. It is replaced (members of mt-block
    v2.117 on) by a proof bound to the head and to a fresh challenge of the member's, each challenge taken once:
    - *The challenge* `jch` (16 bytes, 32 hex): the minute (u32 LE, unix_s / 60) | 4 bytes from the system's random source |
      the first 8 bytes of BLAKE2b keyed with the member run's secret (06.4's, that names heads in its log) over
      "DNILE-JCH1", those 8 bytes and the asking head's key (32 zero bytes for an unnamed head). Made fresh for each answer
      that carries one: a probe's HELLO_OK (`"jch"` beside `"jd"`, for the head that asked) and the BUSY refusal
      `a join needs a proof of %d bits for key <member key hex> challenge <jch hex> (capacity-spec A5)`. Nothing is kept
      for a challenge given (its MAC proves it later).
    - *The proof:* an 8-byte nonce such that BLAKE2b-256("DNILE-JOIN2" | the member's key (32) | the head's key (32) | jch
      (16) | nonce) starts with jd zero bits; the join's HELLO carries `"pow"` and `"jch"`.
    - *The member's check:* the challenge's MAC is its own for this HELLO's head key; its minute is this one or the one
      before; the proof has jd bits; the challenge was never taken before. Then it is taken: kept (in memory) until its
      minute is two minutes old, so no proof is taken twice. Any of these failing: BUSY with a new challenge (`(a proof is
      used once)` added when it was taken before). The book holds at most 65,536 taken challenges; full, a join with a
      proof gets BUSY `this member's book of used join proofs is full: come back after 5 s` (each entry cost a proof).
    - *The head:* a challenge it holds for a member (from a probe's HELLO_OK or a refusal) is used for one join, then
      dropped; with none it joins without a proof, is refused with one, and joins again at once (one more round trip).
      A refusal that names no challenge comes from a member before v2.117: the head makes the old proof for it (named:
      the mixed lab only).
    - *Named:* a head before v2.117 cannot pass the puzzle of a member of v2.117 while its difficulty is above 0 (each try
      is refused with a challenge it does not read, and it tries again at once); the network's minimum version (decision
      93) retires it. The challenge binds the proof to the head's key, not to its address: one head key's attempts each
      pay, and A2's share counts its places.
    - **CAP-I14:** a join proof is taken at most once, and only for the head and the member it names.
    - *As built (19 Nov: mt-block v2.117 (the audit's finding 9), llama.cpp-mt-r278b\mt-block-r-audit-9.exe;
      tools\mt-block\patches\r-audit-9-joinproof.py, r-audit-9-suite.py (U1b); its tests owed, and U1, U2 again):* as
      above. A join's HELLO_OK (not only a probe's) carries a fresh `jch` while jd > 0, which the head keeps for its next
      join to that member. The head's event "asks a join proof of N bits: made in T ms (n tries) (capacity-spec A5; bound to
      this head and its challenge)". The selftest's hash rate line (round 05.4's) still measures the old proof's hash (the
      new one hashes 99 bytes for 55: the same block count of BLAKE2b, the same rate).
- **A4, contributors first:** the member keeps `score[key]` = the rows that key's member served this device's own
  heads in the last 24 h (its own head writes them: NEW `<key file>.served-by`, one line `key rows` a conversation),
  halved every 12 h. Under load, a join from a higher score wins a place first (the order of A8).
- **A9, the newcomers' quarter:** a key this member first saw less than 7 days ago (its own record, NEW
  `<key file>.seen`: `key first_seen_unix`) is "new"; while FULL, new keys hold at most floor(places / 4) places
  together (at least 1); a fifth new join: ERROR(BUSY, 60 s).
  - *Its record, never a head's key on the disk (the audit of 19 Nov, finding 21; block-layer-spec KEY-I3; privacy-spec 1
    and 6):* the `.seen` file above contradicted KEY-I3 (it wrote each head's key) and is withdrawn. The record is kept in
    the member's memory only, for its run, each key by its name BLAKE2b-128 keyed with the run's own secret (the one that
    names heads in its log, 06.4) over "DNILE-SEEN1" and the key's 64 hex: no head's key is kept beyond its session in
    memory and none is ever written. At most 262,144 names (about 20 MB); a key that finds the record full is not recorded
    and counts as new. A member's start therefore begins with an empty record: every head is new for the first 7 days of
    its run (the failure case "a member's `.seen` lost" below, now every start's): A9, off today (decision 109 (1)), then
    acts on every head under load until the run is 7 days old. Named: a key's age that outlives a member's run needs a
    record that is not the member's (the directory's own record of a key, signed: plan 03's or 05's to design) before A9
    is turned on. An old `<key file>.seen` left by an earlier run is not read, not written, not removed (the owner's file).
  - *As built (19 Nov: mt-block v2.116 (the audit's finding 21), llama.cpp-mt-r278b\mt-block-r-audit-21.exe;
    tools\mt-block\patches\r-audit-21-seen.py; the suite's U3 rewritten by r-audit-21-suite.py: its old key came from a
    `.seen` the test wrote; now two members, MT_BLOCK_TEST_SEEN_DAYS 0 and 8, and a scan of each member's files for the
    heads' keys; its tests owed):* `seen_name` and `key_age_days` as above; MT_BLOCK_TEST_SEEN_DAYS (a test switch) still
    gives an unrecorded key its age.
- **A8, preemption** (only if the verdict builds it): while FULL, a join from a key whose score is above the lowest
  held session's may end that session if it sent no STEP for 10 s: NEW ERROR code PREEMPTED (10) with `come back
  after 60 s`; the newcomers' quarter is never preempted by score. The head treats PREEMPTED as NO_ROOM (excl 4);
  the conversation joins again at its next question and replays (I2). *Round 340 (decision 180 (6)):* the victim's
  place is marked cut before its connection is shut, and its session's wait ends within about 0.3 s (block-layer-spec
  I17, "its old place ends at once"): before it, the victim's wait slept through the 3 s and the newcomer was refused
  (round 338's U4).
- **A3, the wait:** a head with no member that has room waits and tries again after 2 s, doubling to 30 s, with +/- 25%
  of jitter (no herd); it says "waiting for a free place" with no time until an estimate is good: round 196's first
  seed had only 25-35% of estimates within 50% (C-I3 failed), so the estimate (03.9's with_room and arrivals) is shown
  only once the simulation's C-I3 passes (named).
- **The price under load (G.4, the economy's):** a named hook only: the card's FULL (`refused_s` < 60) and jd are the
  inputs a price will read (`CAP-HOOK-PRICE`); no number is planned here.
- **Failure cases:** a proof for another member's key or an old minute (refused, BUSY); a head that grinds keys to be
  "new" forever (it holds at most the quarter); a member's `.seen` lost (every key new for 7 days: the quarter only
  under load); a score file damaged (scores from 0); clocks a minute apart (two minutes accepted).
- **Invariants:** C-I4, C-I6, C-I7 (capacity-spec 5) as the simulation's and the suite's checks; **CAP-I11** a join
  with jd > 0 and no valid proof never takes a place; **CAP-I12** while FULL, keys younger than 7 days hold at most
  floor(places / 4) places (at least 1); **CAP-I13** a session is preempted only between answers (10 s with no STEP).
- **As built (18 Nov: mt-block v2.45 (plan 05.4), llama.cpp-mt-r278b\mt-block-r05-4.exe; tools\mt-block\patches\
  r05-4-load.py and r05-4-suite.py; its tests owed: U1-U5, F5, P2, the whole suite). THE VERDICT WAS MISSING then:** round
  196's three seeds were not all there (results\r196 held part of its runs); round 550 gave it (the bullet "The verdict"
  above, 28 Nov 2026), and what follows stands as built:
  - *A5 is built and on* (it costs nothing at difficulty 0). The proof as specified (11 bytes "DNILE-JOIN1", the
    member's key, the minute as u32 little-endian, the nonce: BLAKE2b-256, Monocypher's); the refusal names the member's
    key ("a join needs a proof of %d bits for key <hex> (capacity-spec A5)"), so a head that has no card of it can make
    the proof; a head learns jd from a probe's HELLO_OK or from that refusal and joins again at once with "pow" ("step k:
    member m (port p) asks a join proof of N bits: made in T ms (n tries)"). Measured on this PC by the selftest: 4.0-4.5
    M hashes a second on one core: 22 bits about 1 s, 12 bits about 1 ms. A refusal for the proof with every place held
    counts as a refusal under load (FULL, and the minute's count). "LOAD: the join proof's difficulty N bits (...)" once a
    minute when it moves. MT_BLOCK_TEST_JD fixes it (a test switch). The order at a join departs from the plan's list by
    one step: the proof is checked before the share by network (both are BUSY; the proof's check needs no place's lock).
  - *A4's score is kept* (<key file>.served-by, written by the device's own head at a conversation's end: "unix_s key
    rows" for each member that served it; read once a minute, the last 24 h halved every 12 h); it acts only through A8.
  - *A9 and A8 are built behind lab switches, OFF:* MT_BLOCK_NEWCOMERS=1 (the quarter; .seen recorded at every named
    head's join; MT_BLOCK_TEST_SEEN_DAYS gives an unrecorded key its age) and MT_BLOCK_PREEMPT=1 (PREEMPTED = 10, "come
    back after 60 s", sent tagged to the idle session; its place then taken as a takeover takes one). A9's "while FULL"
    is read as "under load: a join refused in the last 60 s", since with every place held a newcomer gets no place
    anyway: the quarter acts on the places that free up under load (named). An unnamed head (no key) counts as new.
  - *A3, the head's wait, at its start only:* when every member it was given has no room (NO_ROOM, BUSY, PREEMPTED), it
    tries again after 2 s, doubling to 30 s, +/- 25% from its own random source, at most MT_BLOCK_WAIT_S (60 s, a lab
    switch), "WAIT: no member has a free place: waiting for one, again in S s (capacity-spec A3)"; round 262's retry at
    the door every 0.5 s no longer takes a member that had no room (no herd). Mid-answer the head's same-step
    replacement is as before. No time is shown (C-I3 has not passed: named).
  - *Round 340 (decisions 180 (9) and (10); mt-block v2.133):* (9) the start's join again "at once with the proof" (A5)
    and A3's list ask whether the address is joined, not whether it is in use: a probe of it holds no place (I20). The
    proof's refusal leaves no exclusion, so the I/O thread probed the member at once, and with in_use counting that probe
    the start found nothing to join and ended ("END: no member could be joined at the start": round 338's U1). (10) A3's
    wait waits its whole time: it was one wait on the head's condition, which any notify of the I/O thread ends (round
    338's U5: 112 WAIT lines in about 10 s, the waits said, not waited).
  - *The price under load:* the hook only (FULL's refused_s, jd in field 9 and HELLO_OK).

## 3c. The pause the person sees at a replacement (open item C.3; round 515; decided 28 Nov 2026 by reading what is built)
- **What C.3 measured:** "the pause the person sees = the next plan's load time (the PC alone about 10-25 s, the chain with the Mac
  about 25-70 s)": the lab chain of 12 Nov, llama-server loading a new plan's model for every switch. **In the network no switch
  loads a model:** a member loads its slice once, at its start (block-layer-spec 8), and serves every conversation from it; a head's
  choice, its re-plan between answers (chain-spec 19.5) and its replacements join members that are loaded already.
- **What the person can wait for, then, is a block's replacement:**
  - *with a follower* (MT_BLOCK_WANT 2, the release's default; decision D1: a follower while the swarm has spare room): **no pause**.
    The follower computes every step beside the lead (its answers compared, I15), and the lead's loss promotes it in the same step
    (I7; block-layer-spec M1, M14). This is the warm standby C.3 asked for, built since round 154 (between two homes) and in every release
    chain whose swarm has the room.
  - *with none* (under load, D1 withdraws followers first): the cold path: a candidate's greeting (a round trip and, under pressure,
    its join proof: 3b's A5) and the replay of the session's positions P through the new member (chain-spec 18.5 in the star; its
    bytes and compute: chain-spec 27.7), T_cold = greeting + P x w / the head's line rate + P x t512 / 512 (t512 the new member's
    512-row figure). At 2,048 positions on a card a few seconds; at 32,768 (chain-spec 27) tens of seconds to minutes on a home line:
    the faster switch for that case is chain-spec 27.10's stage 2 (the block fed alone from the head's kept input, not the whole
    chain) and, when the swarm has room, the follower again.
- **Decided (under decision 246):** C.3 is closed by design: the warm standby is the follower (built), the faster switch for long
  conversations is chain-spec 27.10 (designed, its own round); no third mechanism (a member kept loaded and idle for a conversation it
  does not serve would hold a place the swarm needs: D1's rule).
- **C3-M1 (a measure, written down, the night list):** T_cold measured against the model above: the star's chain replay after a lead
  killed with no follower (MT_BLOCK_WANT 1), at 512, 1,024 and 2,000 positions, fake members and the mini's real members on the CPU:
  the RESUMED or REPLAY line's time against greeting + P x w / rate + P x t512 / 512.
