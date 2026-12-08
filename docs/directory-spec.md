# The directory and identity: specification (draft 1, 14 Nov 2026; the architecture review's H1, H2, H3 and C2)

## ملخص بالعربي
- **الدليل** هو اللي بيقول للرأس: "فيه جهاز جديد أسرع"، و"الحتة دي من الموديل موجودة فين".
  - النهارده، في المعمل، أنا اللي بكتب الدليل بإيدي (ملف المرشحين).
  - على 100 ألف جهاز لازم يبقى نظام بيشتغل لوحده، ومحدش يقدر يضحك عليه.
- **التصميم:**
  1. **هوية لكل جهاز:**
     - مفتاحه (اللي عملناه في الوصلة 7).
     - عشان محدش يعمل ألف جهاز وهمي ببلاش، عمل هوية جديدة بيكلّف شغل حسابي صغير.
     - الهوية القديمة اللي اشتغلت كويس بتاخد ثقة أكتر مع الوقت.
  2. **كارت لكل جهاز:**
     - فيه هو شايل أنهي حتة من أنهي موديل، وسرعته المقاسة، وأماكنه الفاضية، وشبكته (عشان ما نحطش الأساسي والظل في نفس البيت أو نفس الشركة).
     - الكارت متوقّع بمفتاح الجهاز، وله مدة صلاحية.
  3. **الأجهزة اللي شايلة نفس الحتة في نفس المنطقة بتعمل "سرب":**
     - بيعرفوا بعض ويبلّغوا مين فيهم لسه عايش بطريقة SWIM، المعروفة في الشبكات الكبيرة.
     - الـDHT بيُستخدم بس عشان تلاقي السرب، مش عشان تشيل الكروت كلها.
  4. **الرأس ميشيلش 22 ألف كارت.**
     - بياخد أحسن 16 لكل حتة في منطقته.
     - كل كارت جواه رحلاته المقاسة لأحسن الأجهزة اللي بعده، فالرأس يركّب السلسلة من غير ما يقيس كل حاجة بنفسه.
  5. **التوزيع على أكتر من شبكة:** كل حتة لازم تكون موجودة في أكتر من شركة نت وأكتر من مكان، عشان عطل واحد (شركة نت وقعت، أو انقطاع كهربا مجدول) ميوقعش الحتة كلها.
- **قبل أي كود:** محاكاة على 100 ألف جهاز، فيها أجهزة بتدخل وتخرج، و10–20% منها عدائية.

## 1. Scope
- **Covered:**
  - how a head finds, for each block of a model, members it can use now, quickly, at scale, and without trusting what a member says about itself;
  - what a device's identity is and what it costs.
- **Not covered:** the chain's choice once the candidates are known (the block layer and capacity's A6); the prices.

## 2. Requirements
- **D-R1 Scale:** 100k members, about 22k holders of one block. No head holds more than a few hundred cards. No node sends more than its share of a home uplink for the directory (under 1% of 10 Mbit/s).
- **D-R2 Freshness:** a member that leaves is out of every card set within 30 s. A new one is findable within 30 s of its announcement.
- **D-R3 No self-report is trusted alone:** speed, load and room in a card are the member's claim. A head ranks by what it, or members it trusts, measured.
- **D-R4 Sybil cost:** a new identity costs about 10 minutes of one core (a puzzle), and it starts with little weight. Weight grows with age and with work that matched (the answer checks, I15).
- **D-R5 Eclipse resistance:** a head's view of a block comes from several independent paths (disjoint lookups, S/Kademlia). An attacker who controls one region of the DHT cannot hide the honest holders.
- **D-R6 Failure domains:** a block is held in at least two autonomous systems (ASNs) and two latency clusters per region. A chain's lead and follower come from different ASNs when that costs under 15%.
- **D-R7 Privacy:** a card says what a device offers. It names no person; the address is in it only as the link needs it.

## 3. Identity
- **With the economy's protocol (economy-protocol-spec 1.1, 1.2; noted in round 588):** an owner key may be derived from a wallet (1.2); the payee (1.1) is the economy's identity beside it.
- **The device key:** X25519 for the link, as in v7. An Ed25519 key signs the cards. The device id is BLAKE2b(public keys).
- **The cost (D-R4):**
  - an identity is valid only with a proof: a nonce such that a hash of the key and the nonce has d leading zero bits
    (S/Kademlia's static puzzle; section 4a holds its bytes);
  - *(plan 03's 03.3, its mt-card.h half, 17 Nov; decision 104 (2))* the hash is **memory-hard**: Argon2id (RFC 9106),
    64 MiB, one pass, one lane (Monocypher 4's `crypto_argon2`, vendored in tools\crypto\monocypher: no download). The
    network's minimums live in one place, tools\mt-dir\mt-card.h: `D_KIND_NET` = 2 (kind 1, BLAKE2b, is the lab's and
    the tests' only), `D_MIN_NET` = 14 for a member's card, `D_OBS_NET` = 5 for an observer card (the day identity, M7).
    **Measured** with `mt-card rate2` on this PC (17 Nov 21:06, twice, nothing else using the CPU: three paused
    simulators): 31.5 Argon2id a second on one core, 32 ms each; so d = 14 is a mean of 2^14 tries, ~520 s (~9 minutes)
    of one core, and d = 5 a mean of ~1 s. (The plan predicted 10-25 a second, d 12-13 and 3-4, and 40-120 ms a
    check: the code is faster than predicted, the d's one higher.)
  - **a flood brake, not the Sybil defence** (decision 104 (2)): the price list beside DIR-I4 (section 8). The Sybil
    rules are age, checked work and spread over networks (DIR-I30, written with 03.3's other half).
  - a raise is a new `D_MIN_NET` in a program version, both values taken for 30 days; a device makes a new proof for the
    **same key** in the background, so a raise never voids an identity (its age and standing are the key's);
  - nodes refuse cards whose proof is missing, of a kind below `D_KIND_NET`, or below the d for the card's kind (a
    member's card: field 6 present; an observer card: no field 6).
- **The owner key (decision 88, 14 Nov):** an owner holds a key of his own. It signs the keys of the devices he adds, once, by a pairing.
  *(03.11, 18 Nov: written exactly in 3b; "own" is proven inside the sealed session, never in the card: decision 104 (3).)*
  - Work done by an owner's devices for that owner's own requests is neither charged nor paid.
  - It is the owner key that tells "his own", never the network the devices share.
- **Weight:**
  - each node keeps, locally, a weight per identity: age (days seen), work done for its own chains that matched, and failures;
  - the weight decays, and a mismatch halves it;
  - new identities start at a small weight, never zero. They serve as followers first, which is the block layer's rule.
  - *(03.3, 18 Nov: written exactly in 3a.)*

## 3a. Weights, limits and evidence (plan 03's round 03.3, its other half; specified 18 Nov 2026 before its code)
*The proof (section 3, 4a) is a flood brake. What a key gains must grow with its days and its networks, not its
identities (DIR-I30); what it loses must rest on evidence anyone can check or on this node's own records (DIR-I10,
decision 98's rule). A newcomer asks at once with a light identity of the day while its device's proof runs in the
background (M7, decision 104 (2)).*

### 3a.1 The day identity (M7)
- **The day key:** an Ed25519 key a UTC day, `D\day.key` (mt-id.h's key file: 64 hex characters of its seed) with
  `D\day.utc` (the UTC day number it belongs to, decimal). At the first tick of a new UTC day both are written again (a
  new seed from the system's random source; NAME.tmp then renamed over: yesterday's key is not kept). At a start within
  the same day the file is read again.
- **Its observer card:** fields 1 (the day key), 2 (the node's X25519 link key: **a named privacy shortcut** until
  02.15's day link key exists: sessions are linkable by it), 3 (the proof: kind `--dir-kind`'s, the network's 2, at
  `D_OBS_NET`; the lab's kind 1 at `--dir-dmin`), 4 (the device's one counter, `D\seq`: strictly rising across
  restarts and clock steps; its values are times, which field 5 shows anyway), 5 (now and 3,600 s), 7 (`observer`),
  15 (the node's protocol version); never 6, 11, 12, 13, 14, 16. Re-issued every 30 minutes and at a new day. Written
  to `D\day.card` (the owner's tools and the tests read it).
- **Where it is used:** a core of a block that is wanted and not held (a head only) runs under the day key: its
  OBSERVE, `SAMPLE`, `WHO`, GRAFT and MPING go out under it, and the head dials with the day card as its F_CARD (02.15's
  `dial <card> - ...`), so a member sees the day key as the observer (its TOP's target is made from it: 5c). **Decided
  18 Nov (delegated):** a block that becomes held gets its core made again under the device key (a member is known by
  its device key: its tickets, its card); at a new UTC day the head-only cores are made again under the new day key
  (their sources drawn again: one draw a day). A device that is a member of one swarm and a head of another may meet one
  device in both: that session carries the device card (named: the day key does not hide the head then).
- **Accepted from others** only for OBSERVE, `SAMPLE`, `WHO`, GRAFT, MPING and a member's `--open-ports` (02.15), under
  the strangers' limits; never as a swarm member, a source, an accuser, a dial-back voter or a relay candidate (it has no
  field 6: 5a's JOIN and 5c's draw take only cards with field 6).

### 3a.2 The device's proof in the background, and the proven set
- **`dir_proof_tick`** (mt-node, every 10 s): with `--device-key F` and the network's kind (`--dir-kind` 2, the
  default), when `F.proof2` is missing or weaker than `D_MIN_NET` (`--dir-dmin`), a kind-2 proof of the device key is
  searched by worker threads: at most half the cores (one at least), the lowest priority, each its own 64 MiB, paused
  while the free memory is under 2 GB (the drive's rule; **On every system (v9.7o, round 704; open item B.46 (b)):** the
  lowest priority is Windows' THREAD_PRIORITY_IDLE, Linux's SCHED_IDLE policy for the worker thread (no privilege; where it
  is refused, the thread's nice 19), macOS's QOS_CLASS_BACKGROUND for the thread (the system's lowest CPU and I/O class); the
  free memory is Windows' ullAvailPhys, Linux's MemAvailable from /proc/meminfo (the kernel's estimate of what is free without
  swapping; where the line is missing, the free pages as before), macOS's free and inactive pages of host_statistics64
  (HOST_VM_INFO64) times the host's page size (named: an estimate on the low side, compressed and purgeable memory not
  counted, so the pause comes early, never late); a read that fails gives "not low" (the workers run, as before on macOS),
  never a stop; the selftest's NEW MF line reads it (between 64 MB and 16 TB, said with its source); macOS's code is checked
  by the Mac's own build, not from this PC, named); found, `F.proof2` is written (`NONCEHEX D 2`, NAME.tmp then
  renamed) and said in the log with its tries and seconds (never shown to the user: decision 97). **Decided 18 Nov
  (delegated): `.proof2`, not `.proof`:** today's mt-block reads `F.proof` as a kind-1 nonce and, when its kind-1 hash
  fails, writes its own over it: one file would be fought over. mt-block's 03.3 patch reads `.proof2` (its kind-2 card's
  proof); a member's kind-2 card waits for it. With kind 1 (the lab) nothing runs.
- The day card's kind-2 proof (`D_OBS_NET`: about a second) runs on the same workers before the device's, and gates
  nothing either: until it exists, the head observes under its device card (named, as before 03.3).
- **`D\proven`**: the keys whose proofs this node checked, one line each `KEYHEX KIND D` (the best proof checked),
  at most 100,000 (the oldest out), read at the start and written every 60 s when it changed (a restart costs no
  Argon2id again). A card's proof at or under a key's line costs no hash (4a's checker's rule).

### 3a.3 The weights (each node's own; never sent, never trusted from others)
- **`D\weights`**: a first line `DNWT1 DAY` (the UTC day it was written), then one line a key: `KEYHEX first_seen_unix
  days60 twice outvotes clean`. `days60` is 15 hex digits, a mask of the last 60 UTC days on which the key's card was
  seen fresh: bit i is the day `DAY - i` (**decided 18 Nov, delegated: the header's day anchors the mask**; at a load
  every mask is shifted left by `today - DAY` and cut to 60 bits, so the weight decays as old days leave it). `twice` is
  the unix second this node kept a TWICE of the key (0: none): **decided 18 Nov (delegated): a time, not a count**
  (one TWICE is kept a key; its 90 days count from it). `outvotes` and `clean` are the trust file's (below), else 0.
- **The formula:** `w = max(0.05, min(days, 30) / 30 x q) x 0.5^outvotes x 0.5^(twice kept ? 1 : 0)`; days = the bits
  set in `days60`; q = min(clean, 50) / 50 at a node with a trust file, 1 elsewhere: **between members the only order is
  age**. A new key starts at 0.05, never 0.
- **Seen:** a key's card that passed the five steps (any block) sets today's bit; a key not seen for 60 days has a mask
  of 0 and its line is dropped at the next save unless it holds a TWICE. At most 100,000 lines (the fewest days out).
  Saved every 60 s when changed (NAME.tmp, renamed). A line that does not parse is skipped (said once); the rest kept.
- **Young** (C2 c): a key seen on fewer than 3 UTC days of the mask. Young keys and networks are capped in every role
  (DIR-I30): 1 active neighbour a network and 2 young of 5 (5a), 2 a network and 1 young a network in a TOP and a view
  (5c), three sources from three networks (5c), dial-back voters from three networks, never young (13), relay
  candidates 2 a network and 1 young a network (13).
- **The young caps bind only with a record of age (mt-node v9.6y; round 522; open item B.46 (c)'s first finding; specified
  before its code).** Young is this node's own observation, so a node whose own record is younger than 3 days, a new install in
  any network as much as every node of a new network, held every key young, and the caps then bound all of them: an active view
  of 2 neighbours of 5, a TOP of 1 key a network, no dial-back voter at all (13: never young), 1 relay candidate a network
  (v9.5g-v9.6x; the lab's tests set `MTD_TEST_NOT_YOUNG` for it). Where every key is young the caps stop nothing (an
  attacker's keys are capped exactly as the honest ones) and only leave the views short. **The rule:** a node applies the
  young caps only once its own record spans 3 days, that is once some key of its weights was seen on 3 UTC days or more
  (`Weights::spans`, read again once a minute); until then no key is young to it, and the network caps (1 a network in the
  active view, 2 a network in a TOP and a view, sources and voters from three networks, relay candidates 2 a network) hold
  alone, as before 03.3. Nothing else changes: the weights, their order of a head's unmeasured keys, the mask, the file.
  **Why this and not another:** a key's age in the network would need a record of it someone vouches for (G.20 (a)'s question:
  a card's issue time is its own claim), and a cap that a node relaxes when most keys it sees are young would let a flood of
  young keys relax it at an old node; the node's own record cannot be moved by anyone else, and it stays on once on (a mask
  only loses days after 60 days unseen). **Named:** in a newcomer's first 3 UTC days an attacker's fresh keys are bounded in
  its views by the network caps alone (an eclipse of a newcomer needs as many networks as its views hold places: 5 for the
  active view, 8 for a TOP of 16); the emulator models every node's record as spanning 3 days (its `young_of`: 10% of the
  honest keys and every hostile one), the steady state. **Said:** `dir status`'s DIRID line gains `young_caps=on|off`
  (`young=` counts 0 while off). **Failure cases:** a weights file damaged or moved aside: off again until 3 days are seen
  (DIRID says it); the clock moved back: the mask's anchor never undoes a day (3a.3's roll), so the caps stay on; a node that
  runs one day a week: on at its third day. **Invariant DIR-I73** (caps on evidence): a node treats a key as young for a cap only
  while its own weights hold a key seen on 3 UTC days or more. **Tests:** the selftest's NEW YC line (a record of 1 and of 2
  days does not span 3, of 3 days does; a key of 1 day is young once the record spans 3, and never before); test_dirlocal.py
  NEW L6 (a head whose D\weights holds one key seen on 3 UTC days and one seen on 1: DIRID `young_caps=on young=1`; a head with
  no weights file: `young_caps=off young=0`).
- **The trust file** (`--dir-trust PATH`, read-only, every 60 s when its size or time changed): mt-block's
  `MT_BLOCK_TRUST` (block-layer-spec I22; one line a key: `KEYHEX clean bad ...`, 5 to 12 fields; a line not named by a
  key is skipped): `clean` and `bad` (the outvotes) of each key go into its weights line.
- **Where the weight acts:** a head's view of a block is ordered by its own measured trip, then (the unmeasured, or
  equal trips) by the weight, then by XOR to its own key (5c: the measure first; **decided 18 Nov, delegated**). It
  never decides who leads (I22's 50 clean checks do) and never travels: a weight that travels is a weight a liar sets.

### 3a.4 The evidence of a key that signed twice ("TWICE")
- **Its bytes:** `"DNTW1"` (5) | card A's length (u16) | card A | card B's length (u16) | card B; at most 2,409 bytes.
- **Valid** when both cards pass steps 1-3 (the structure; the proof's kind and d at the checker's minimums and its
  hash; the signature and the owner's), name the same key (field 1), carry the same sequence (field 4) and **the same
  field 6** (both present: only a member's card can be a TWICE; one key holds one sequence for all its blocks, M5), and
  differ in at least one byte. Time is not checked (a TWICE stays evidence after its cards lapse). mt-card.h's
  `twice_make(a, b)` and `twice_check(ev, key_out, d_min, kind_min, work, hash)`; the tool's `twice A B OUT` and
  `twice-check FILE [D_MIN [KIND_MIN]]`.
- **Made** where step 5 sees two cards of one key, one block and one sequence with other bytes (`mtcard::newer`'s -2):
  both cards dropped (the held one out of the store, the new one not taken), the TWICE kept and spread.
- **Kept (m6)** only for a key this node holds a card of (its store, its kept cards of DEAD or LEFT members) or a
  weights line for; one a key; 90 days from its keeping; at most 1,000 (the oldest out). mt-node writes
  `D\evidence\KEYHEX.twice` and sets the key's `twice`; mt-block's head appends `{"twice": "<hex>"}` to its
  `MT_BLOCK_EVIDENCE` file (its own patch: both cards are at hand there). `--dir-evidence DIR`'s `*.twice` files are
  read every 60 s and offered to the swarms, as the EXEV and EXVF files are (5b).
- **Housekeeping (designed in round 813, 3 Dec 2026, before its code; open item B.46 (b); its code: mt-node v9.8d).** A
  `D\evidence\KEYHEX.twice` lives as long as its key's mark. At the node's start (after `D\weights` is read) and then once
  an hour, every file of that folder named by 64 hex digits and `.twice` whose key's `twice` mark is not kept (none, or its
  90 days over) is removed; a file of any other name is left alone; the marks are the weights' and the sweep never changes
  one. Why: the file is the mark's record on the disk (mt-node never reads it back; the swarms carry the TWICE itself), so
  once the mark is gone it only grows the folder, and the key's next TWICE writes it again.

  | case | what the sweep does |
  |---|---|
  | the mark kept (under 90 days) | the file stays |
  | the mark 90 days old or more, or no line for the key | the file removed, counted (`dir status`'s DIRID line: NEW `twice_out=`) |
  | `D\weights` moved aside at the start (weights.bad) | no mark is kept, so every file goes with it: the weights' halving is lost the same way (the price of the weights' own rule, named) |
  | a name that is not 64 hex digits and `.twice` (another file, a .tmp being written) | left alone |
  | the folder missing or unreadable | nothing done, no line |
  | the removal refused (a file in use on Windows, no right) | counted (DIRID's NEW `twice_failed=`), tried again at the next sweep; one log line the first time |
  | a TWICE kept between two sweeps | its mark is set before its file is written (the same thread), so a sweep never takes a fresh file |

  **NEW DIR-I102:** no `D\evidence\*.twice` file outlives its key's mark by more than an hour (the sweep's period) and
  the sweep's own time; no other file of the folder is touched. Tests: the selftest's NEW TK (a temporary folder: a file
  whose key's mark is kept stays; one whose mark is 90 days and a second old and one whose key has no line go; a file of
  another name and a `.twice` of a short name stay; two removals counted). Found while designing: the 1,000 marks' cap of
  "Kept (m6)" ("at most 1,000, the oldest out") was not in mt-weights.h (the marks were bounded only by the weights' 100,000
  lines): designed in round 815 (the next bullet).
- **The marks' cap (designed in round 815, 3 Dec 2026, before its code; round 813's finding; its code
  tools\mt-link\patches\r815-node.py, mt-node v9.8f on round 816's v9.8e, built 3 Dec: round 815's result).** *The gap:* "Kept (m6)" says at most 1,000, the oldest
  out. The swarm's store holds that many TWICE items (mt-spread.h's `TWICE_KEEP_MAX`, oldest by arrival out), but the marks
  that act (the weights' `twice`: the halved weight, the go-between's refusal of 10.13, and since round 813 the file's life)
  had no cap of their own: a node that met 5,000 cheating keys in 90 days held 5,000 marks and 5,000 files. *The rule:* a node
  keeps at most **1,000 marks at once** (a mark is kept while under its 90 days). Setting a fresh mark (none kept for that key)
  when 1,000 are kept first clears the **oldest kept mark of another key** (the smallest `twice` second; equal seconds: the
  smallest key, byte by byte), whose file `D\evidence\KEYHEX.twice` is removed at once (a refusal or an absent file is left
  to the hourly sweep, DIR-I102). A mark set again while kept changes nothing and clears nothing (one a key, its 90 days from
  its first keeping, as before). At the load of `D\weights`, a file holding more than 1,000 kept marks (an older version's, or
  an edited one) keeps the newest 1,000 and clears the rest (their files go at the first sweep). A new key's line taken at the
  100,000 lines' cap drops the line of the fewest days first, as `see` does (the set wrote past the cap by one before). Said:
  `dir status`'s DIRID line, NEW `twice_capped=N` (the marks the cap cleared since the start, the load's included).
  *Why the oldest and not the newest refused:* the newest TWICE is the one the swarm is spreading now and its key the one most
  likely still active; the oldest is of a key that cheated up to 90 days ago and whose card the store dropped then. *Why
  1,000:* m6's own number, the spread's, so the two stores keep about the same newest 1,000 (their orders differ only by when
  each node first saw each TWICE).

  | case | what the node does |
  |---|---|
  | a fresh mark with fewer than 1,000 kept | set, as before |
  | a fresh mark with 1,000 kept | the oldest kept mark of another key cleared (its weight no longer halved, 10.13's refusal of it lifted), its file removed at once, `twice_capped` + 1; the new mark set |
  | two kept marks of the same second, the oldest | the smaller key's cleared (the same choice on every run) |
  | a mark set again while kept | nothing changes (not fresh) |
  | a mark over its 90 days set again | fresh: as a new mark (the cap counts kept marks only) |
  | `D\weights` with more than 1,000 kept marks | the newest 1,000 kept, the rest cleared and counted; their files go at the first sweep |
  | the cleared mark's file refused or absent | left to the hourly sweep (DIR-I102 bounds its life) |
  | a cleared key's TWICE comes back by a SYNC while the swarm's store no longer holds it | taken as any TWICE: fresh, the oldest other mark out (two stores of 1,000 that move together; bounded by the SYNC's pace, 60 s a neighbour) |
  | an attacker that wants an honest node's marks pushed out | it needs 1,000 keys this node knows, each with a proof at the checker's minimum, each signing twice: each burns its own key (its weight halved, its card dropped); what it buys is that the oldest of the 1,000 cheats it caught no longer weighs half |

  **NEW DIR-I103:** a node holds at most 1,000 kept TWICE marks at once; past it the mark cleared is the oldest kept one of
  another key, and its file follows within an hour (DIR-I102). Tests: mt-weights.h's selftest (the ID line), NEW: 1,000 marks
  of 1,000 keys at increasing seconds, then a 1,001st: fresh, the first key's mark cleared and named, 1,000 kept, `capped` 1;
  the 1,001st set again: not fresh, nothing cleared; two of the oldest second: the smaller key cleared; a file of 1,002 kept
  marks loaded: 1,000 kept, the two oldest cleared, `capped` 2; mt-node's TK NEW: a displaced key's file removed at once
  (`twice_out` + 1). No emulator case: dir-emu holds no weights (mt-weights.h is mt-node's alone).
- **It travels** as 5b's item of kind 5: **decided 18 Nov (delegated): in pieces of 1,024 bytes as an EXEV** (3 pieces
  at most), not on the session's stream (one carrier; the link has no stream user for the directory); its id the key and
  0xFF..FF (5b); checked by `twice_check` before it is kept or passed on (DIR-I11); a node that holds no card nor line of
  the key neither keeps nor passes it on (m6: 10,000 throwaway keys grow nothing).
- **A TWICE announced before its key's card (mt-node v9.6z, dir-emu v29; round 523; open item G.27 (bb); specified before its
  code).** *The gap:* a member that did not know a key when a neighbour's IHAVE named that key's TWICE refused it (m6) and kept
  nothing of the IHAVE, so when the key's card reached it a moment later (another neighbour, a SYNC) it took the card of a key
  the swarm already knew had signed twice, and held it until a SYNC brought the TWICE again: up to 60 s (round 358's TW1
  trace). *The rule:* an IHAVE entry of a TWICE (kind 5) refused only because the key is unknown here is remembered (its id,
  the neighbour that named it, its round), at most 256, for 120 s; once a second the node looks whether it knows the key now
  (its store holds a card of it, or a weights line: m6's own test) and, if so, pulls the TWICE from that neighbour as from any
  IHAVE (the pending pull: a GRAFT when no GOSSIP comes, 5b), and forgets the entry. Nothing is kept or passed on before the
  key is known (m6 unchanged: a remembered entry is 42 bytes and a key, never the TWICE). A remembered entry is dropped after
  120 s, when the TWICE arrives by another way, or when the 256 are full (the newest not taken, counted). Said: `dir status`'s
  spread line `twice_late=N` (the TWICEs so pulled). **Failure cases:** the neighbour gone before the key is known: the pull
  goes to it and fails as any pull, the next SYNC brings it (as before); 256 refused entries in 120 s (a flood of throwaway
  keys' TWICEs): the rest not remembered, counted (`twice_wait_full=`), each such key's card then judged as before; the key's
  card arrives after 120 s: as before (a SYNC). **Invariant DIR-I75:** a node that took a TWICE's IHAVE for a key it did not
  know, and takes a card of that key within 120 s, pulls that TWICE within a second of taking the card; it keeps and passes on
  no TWICE of a key it does not know. **Tests:** dir-emu v29's TW1 (its rule unchanged: 150 s after its issue the TWICE at
  every honest online member and the card in no honest store) and NEW its `twice_late` count; mt-spread.h's selftest NEW
  check (an IHAVE of a TWICE of an unknown key remembered, pulled the second the key is known, forgotten after 120 s).
- **Its effect:** the key's weight halves while it is kept; the store drops the key's card of that block (a newer
  sequence is taken again: an honest device never repeats a number, 10.2). Nothing else (decision 96: degrade, never
  stop).

### 3a.5 Limits (S-04, m5), enforced by every member on what it receives
At most one card a key a block every 10 s by issue time (5b; SYNC outside it; v9.6a, 10.9 (1): and a card that adds field 11
or 17 the held one lacked); at most 3 observer subscriptions a key a
member, 6 observers a swarm, 24 a device, 2 a network (5c); at most 20 new sessions a minute from one address (the
link's). **Not built (named):** at most 8 blocks a key at once (a node sees only the swarms it is in: the count needs
the host's view across its swarms): specified in 3a.5b (round 703), built by round 727 (mt-node v9.7w, dir-emu v44; the
adviser's cut still owed: 3a.5b).

### 3a.5b The 8 blocks a key (open item B.45; round 703, 2 Dec 2026; specified before its code, decided under decision 246)
- **What it bounds (S-04's m5).** One key's cards across blocks: a key that claims many blocks at once draws a share of
  every swarm's slots, SYNCs and heads' views out of proportion to one device, and spreads a liar's reach (5a.8's share is
  per swarm). A device holds what its owner's offer and the adviser (12b) give it; **K_MAX = 8 blocks a key at once.** A
  block is one swarm (a model and its block, or under a template one run of units: 14.2, a run of at most R_MAX = 8 units
  is one card), so 8 cards hold up to 64 units: more than any model in the release's profile asks of one device.
- **Who counts: the host, never one core.** One DirNode is one block and sees no other (3a.5's named reason). The host
  (mt-node; the emulator's node) keeps **held(K)** = the set of blocks whose core holds a card of key K in its view now (a
  card taken: `EV_CARD_NEW`; one gone, lapsed, DEAD, LEFT or replaced by a stale record: its core's view without it). The
  count is a node's own: it sees only the swarms it is in (a member's few, a head's chain), and that is all it needs, since
  what it refuses is what it would otherwise store.
- **The rule (on what a node receives).** A card of key K for block b, b not in held(K), when |held(K)| is already K_MAX:
  **refused** before it is stored (the core's take asks the host; nothing stored, announced, passed on or served; counted
  `key_cap` in the core's line, the key said once an hour in the log). A newer card of a block already in held(K) is never
  refused by this rule (its other checks unchanged: 3a.5's 10 s, 5b.2's own block, 14.2's run). The first K_MAX blocks a
  node took stay until one leaves: arrival order decides, nothing is evicted for a newcomer (an eviction would let a liar
  churn every node's view with a 9th card).
- **The rule (on what a node sends).** A device never hands a card to a 9th block's swarm while K_MAX of its own are
  live: mt-node's hand-over of its published cards (14.3's `cores_full` today counts 64 held cores in all, "8 runs of 8")
  counts runs and blocks too: a 9th run or block is handed to no swarm, said once (`key_cap`, as 14.3's `cores_full`); the
  adviser of 12b never proposes one (its candidates cut to K_MAX less those held). A block given up is left with 5a.5's
  goodbye first (its LEAVE to that swarm and the heads that measured it); its slot is free at once at the device and at
  every node that took the goodbye.
- **No new message, no wire change.** The count is local; a refused card looks to its sender like any card a neighbour did
  not take (5a.9 judges a neighbour by items it should have had: a card refused by key_cap is not such an item, see the
  failure rows).
- **Failure cases.**

  | Case | Seen | Done |
  |---|---|---|
  | a liar's key claims 20 blocks | each node in 9 or more of them | each keeps its first 8, refuses the rest: the liar reaches at most 8 of a node's swarms; different nodes may keep different 8 (named: the cap is per node, as every 3a.5 limit) |
  | an honest device moves a block and its goodbye is lost at a node that holds its 8 | the new block's card arrives as a 9th | refused there until the old card leaves that node (DEAD by the swarm's probes within 5a's seconds, or its card's life at the latest); counted `key_cap`; named: a moving device at exactly 8 blocks may be missing from such a node's view of the new block for that time |
  | a node in fewer swarms than the key's blocks | it never sees 9 | nothing refused: the cap binds only where it could be exceeded |
  | 5a.9's item judging counts a refused card as an item the neighbour should have had | a neighbour judged mute for cards it refused | not so: a card refused by key_cap is never announced by the refuser, so no IHAVE names it; the judge counts items told and answered only (5a.9) |
  | a SYNC brings a 9th block's card | as any card | refused the same way; the SYNC's other cards taken |
  | a head observing a chain of more than 8 blocks held by one key | the 9th block's card refused in its view | the head chains that key in at most 8 blocks (a device never holds more: the sending rule) |
  | the same key in a block's two units' cores under a template (a run of 2-8 units is one card in each unit's core) | one run counted as one block | held(K) counts runs by their [a, b) and model, not cores: a run seen by several unit cores is one entry |
  | a restart of the node | held(K) built again from the views as cards arrive | nothing on disk; the first 8 after the restart kept |

- **Invariants. NEW DIR-I85:** at every node and moment, the blocks (runs) of one key held in its views number at most
  K_MAX. **NEW DIR-I86:** a newer card of a block already held for its key is never refused by the cap, and a card refused
  by it is never stored, announced, passed on or served. **NEW DIR-I87:** an honest device's live cards number at most K_MAX
  (the adviser proposes no 9th and the hand-over gives a 9th to no swarm; a block given up is left by its goodbye).
- **Tests (owed with the code).** mt-node's selftest NEW KC (a host count over three cores: the 9th block's card refused
  and counted, a newer card of a held block taken, a slot freed by a goodbye taken again, a run seen by two unit cores
  counted once, a 9th published run handed to no swarm); dir-emu NEW case KC1 (600 members in 12 swarms of one model, each a member's
  block chosen as the release's adviser would, plus 5 liar keys each publishing in all 12: at every node in 9 or more of
  those swarms each liar holds at most 8 blocks, every honest member's cards held as before (D-01's rule in every swarm),
  `key_cap` counted only for the liars) and KC3 (written KC2 before round 808: an honest member at 8 blocks moves one with its goodbye dropped at half
  the nodes: its new block's card at every node of that swarm within 5a's DEAD time of the old one, never refused longer);
  test_dirnet's N1 unchanged (no device of the lab's holds more than 2 blocks).
- **Code (round 727, mt-node v9.7w, dir-emu v44).** tools\mt-dir\dir-proto.h: `K_MAX` and `KeyCap`, the host's count (a
  key -> its runs -> the cores holding a card of that run; `at`: a core and a key -> its run); each core's hook `run_of`
  (the emulator's stand-in: the card's first unit and its units; mt-node: field 6's model | first | last, so a run seen by
  several unit cores is one entry) and `set_key_cap(count, core)`. The take asks the count after every other check and
  before the record's revive, for a key the core holds no card of: a 9th run is refused with the take's NEW result 3 (not
  taken by a host's limit: the spread ends its wait for that id and judges nobody: no PRUNE, no bad mark, no GRAFT of
  another), counted `key_cap` in the core's line, the key said once an hour (an EV_NOTE; mt-node logs it with the key); the
  restore of a card kept apart (5c.14 (4)) asks the same. Every card into the view (EV_CARD_NEW, EV_CARD_UPD) is taken into
  the count, every one out (EV_CARD_GONE, EV_LAPSED) dropped; a restart or the core's end drops all its own. A refused id is
  not wanted again (no IHAVE asked, no SYNC pull) while the host still holds K_MAX runs of its key; once a slot frees it is
  wanted as any card, so the next IHAVE or SYNC brings it. mt-node: one count a device, each core under its label; the
  hand-over counts the device's live runs (a published card is one run) and gives a 9th to no swarm ("key_cap", said once;
  the DIRUNITS line's `key_cap` once one was). dir-emu: one count a device, every node made on it counted. **Owed:** KC3
  (its emulator needs a goodbye dropped at chosen nodes).
- **KC2 as tests owed 267 names it (round 808, mt-node v9.8b; tools\mt-dir\test\test_dirlocal.py's NEW L8).** One member's node
  with nine hand-over cards of one key, nine blocks of one model: nine published cards, eight runs held (DIRSWARM held=1),
  the ninth handed to no swarm and said once (the log's "key_cap" line, DIRUNITS `key_cap=1`); the node restarted on the same
  folders: the same again (nothing on disk: the count built again as the cards are handed over; the first eight by the
  hand-over files' order kept); one held run's hand-over card moved aside: its card GONE, its cores' goodbye, and the ninth
  handed over within 6 s, eight held, said no second time. **The gap L8 found, closed (named):** before v9.8b a run held
  back by the device's cap was handed over only at its own re-issue (10.2's half life to live, up to 30 minutes) after a
  slot freed; since v9.8b each 2 s look of the hand-over folder hands such a run over at once when the device's other runs
  number fewer than K_MAX (DIR-I87 unchanged: never a 9th).
- **The adviser's cut (round 800, mt-node v9.7y, dir-emu v46; DIR-I87 at 12b).** tools\mt-link\mt-advice.h: Conf's NEW
  `k_max` (8). Each update counts the device's held runs (a model without a template: a held block a run; with one: its held
  units consecutive by layers, R_MAX units a run at most) and marks each candidate that would open a new run (a model
  without a template: every block; with one: a unit not adjacent to a held run with room). Such a candidate is listed
  (the hold's entries and the new ones; an entry of the hold that is no longer a candidate counted as one) only while the
  runs held and the new ones listed stay at most K_MAX, and the fill takes none past K_MAX runs, its own new runs counted
  as it goes (a unit adjacent to a part the fill took is still counted a new run: the cut is never looser than the rule,
  named). NEW counter `key_cap`: the candidates the cut left out of the list, each once. A device that holds K_MAX runs is
  advised no part that would open a ninth. UN4 (14.9) without the template holds 3 blocks, 3 runs: its fill now stops at
  5 (units 0, 2, 3, 9 and 11; v45 took 1 and 10 too, 10 blocks in all: the breach of DIR-I87 the case showed before the
  cut); with the template (one run held, 6 new and unit 4 adjacent: 7 runs) unchanged. Tests: mt-node's selftest ADV's
  NEW check (8 blocks held of a model without a template: nothing advised, key_cap 2; 7 held: one entry advised and taken,
  the other two cut, key_cap 2); UN4 on dir-emu v46 (its rule changed with it, `key_cap_without_template` NEW).
- **Failure cases of the code (round 727).**

  | Case | Seen | Done |
  |---|---|---|
  | a held run's newer card names another run of the same unit (a device moves its run [0, 8) to [2, 6)) | an update in the core, not a fresh key | taken (a held block is never refused: DIR-I86); the count moves that core's entry to the new run; while the old run's other cores still hold the old card the key may count K_MAX + 1 runs at that host until their goodbyes (named: an honest device at exactly 8 runs moving one, seconds) |
  | a node refused an id, then a slot frees | its wants() said no while full | yes again at once (the refusal is remembered with its sequence, asked only while the key holds K_MAX runs here) |
  | a liar's card refused at one node and taken at another | the refuser announces nothing of it | nobody judges the sender or the refuser for that id (result 3; 5a.9 counts items told and answered only) |
| Case | Seen | Done |
|---|---|---|
| two cards, one key, one block, one sequence, other bytes | step 5 (-2) | both dropped; the TWICE kept and spread; the weight halved |
| two cards, one key, two blocks | the store by (key, block) | both kept: no TWICE (M5) |
| a TWICE of two equal cards, two keys, two sequences, two blocks, or an observer card | `twice_check` | dropped; its sender's frames for it ignored 10 min (5b) |
| a TWICE of a key unknown here | m6 | neither kept nor passed on |
| a weights file damaged | a line that does not parse | that line skipped, said once; the rest kept |
| a trust file missing or damaged | its read | the weights keep their last figures; said once |
| the free memory under 2 GB | the proof's workers | paused, again when it is back |
| the day changes | the tick | a new day key; the head-only cores made again under it |
| a day card offered as a swarm member's (JOIN, an accusation) | no field 6 | refused (5a takes field 6 only) |
| more new keys than 8 proof checks a second | the queue (4a) | checked in order; never used before |

### 3a.7 Invariants
- **DIR-I10** a key's weight falls only on evidence anyone can check (a TWICE) or on this node's own records (its trust
  file): never on another node's word.
- **DIR-I11** (rewritten) a TWICE passes its own check on any node; a node keeps it 90 days for a key it knows, at most
  1,000, and passes on none it did not check. (Round 815: the 1,000 bind the swarm's items and, NEW DIR-I103 in 3a.4, the
  weights' marks.)
- **DIR-I30** no role of the directory (an active neighbour, a TOP, a head's view, a source, a confirming accuser, a
  dial-back voter, a relay candidate) holds more than its cap of one network or of young keys: what an attacker gains
  grows with its networks and its days, not with its identities.

### 3a.8 Tests (written, gathered for the end)
mt-card's selftest (a TWICE of two real cards passes; equal, two keys, two sequences, two blocks, an observer card
refused; 1,000 random byte changes never pass); tools\mt-dir\test_card.py C9 (`twice` and `twice-check` say OK and name
the key), C10 (two keys: refused), C14 (one key, two blocks, one sequence: "its two cards are not of the same block"); mt-node's selftest ID
(the weights' formula and mask, the trust file read, a TWICE made from two real cards and kept only for a known key, the
day card built and checked as an observer card, `D\proven` written and read back); dir-emu's NEW TW1 (a `twice` member in
a swarm of 200 with 5 heads: 150 s after its card's issue its TWICE at every honest online member, that card in no honest
store (a member's or a head's), no TWICE of an honest key; a head keeps the TWICE only when its ranked set held the key
(m6): reported, not ruled; the 150 s are the anti-entropy's 60 s period twice and its spread:
found while writing the case, step A alone never fetches the second version of an id: 5b's vh); the suite's DC7 (the
block helper's: mt-block's evidence line). **TW1 restated (round 358, decision 202 (2); dir-emu v22):** "its TWICE at every
honest online member" asked more than m6 lets a member do: a member that never held a card of the key neither keeps nor
passes on its TWICE (above), so the rule held only while the card outran the TWICE to every member (v6-v17). From v18
(5a.11 (4): a key new to the store pushed at once) the two versions meet sooner: on dir-emu v21, seed 1 (round 358's runs A
and C), 198 nodes took the twice member's card at 60.1-62.9 s, 198 kept the TWICE at 60.4-88.0 s, and seven members never
took the card: every neighbour of each took it at 60.1-60.9 s and dropped it for the TWICE at 60.5-61.6 s, before
answering their GRAFTs. The rule now: 150 s after the issue the TWICE at every honest online member that took a card of the
key (its store's, or kept apart: it knows the key, m6), that card in no honest store (members and heads; a member that never
took it holds none), no TWICE of an honest key; the members that never knew the key reported (`never_knew`), and the heads
as before. Named (G.27 (bb)): such a member takes the key's card if the liar sends it later, and keeps it until a SYNC's
digest brings it the TWICE (up to the anti-entropy's 60 s): the TWICE's IHAVE it was told while it did not know the key is
not remembered.

### 3a.9 As built (18 Nov 2026: 03.3's other half; its runs gathered for the end)
- **tools\mt-dir\mt-card.h:** `twice_make`, `twice_cards`, `twice_check` (steps 1-3 of both cards, no time; `hash` false
  for a checker with its own proven set) and `TWICE_MAX`; mt-card.cpp's `twice A B OUT`, `twice-check FILE [D_MIN
  [KIND_MIN]]` and the selftest's TWICE cases; tools\mt-dir\out\mt-card.exe rebuilt (the one before: mt-card-r0307.exe).
- **NEW tools\mt-dir\mt-weights.h:** `mtw::Weights` (the mask and its anchor, `see`, `young`, `weight`, `twice_set`,
  `trust`, the file's text both ways, 100,000 lines), `trust_read` and its selftest.
- **tools\mt-dir\mt-spread.h:** kind 5 is an item (`is_pieced`: in pieces of 1,024 as an EXEV), its check the host's
  (`Hooks::twice_ok`), kept only for a key the host `knows` (m6), one a key, 1,000 at most, 90 days from `u_got`; the SYNC
  entry's vh (5b) and the version probe (`n_vprobe`).
- **tools\mt-dir\dir-proto.h:** step 5's -2 compares the cards' bytes too (mt-node's cards carry no variant), makes the
  TWICE by the host's `twice_make` and offers it; `twice_effect` drops the key's card of that sequence and never takes it
  again (`gone_seen_`); the hooks `twice_check`, `twice_make`, `knows_key`, `weight_of` (stand-ins in the emulator).
- **tools\mt-dir\mt-view.h:** a head's view by its own measure, then the weight, then XOR (`Observer::Hooks::weight`).
- **mt-node v9.5g** (tools\mt-link\patches\v95g-identity.py): D\weights, `--dir-trust`, the cores' young keys and
  weights from it, the TWICE's check through the proven set and D\evidence, D\proven, the day identity (D\day.key,
  D\day.utc, D\day.card; a head-only core under the day key once its card exists, a want waiting for it 30 s at most, a
  held block's core made again under the device key), the background proofs (`dir_mk`: the day card's, the device's into
  `.proof2`), the test switch `MTD_TEST_NOT_YOUNG` (test_dirnet.py sets it), `dir status`'s DIRID line, the selftest's ID
  line. **dir-emu v6**: TW1.
- **Named, not built:** the 8 blocks a key (3a.5); the expired TWICE files are not taken away (housekeeping: designed and built in round 813, 3a.4, DIR-I102, mt-node v9.8d); a session
  dialled with the device card keeps it (one session a peer); the day card's field 2 is the device's link key (02.15's
  day link key not built); the low-memory pause on macOS (no `_SC_AVPHYS_PAGES`: not built there); the thread priority
  outside Windows (both specified in 3a.2 and built in v9.7o, round 704). **Found:** at a network's first days every key is young, so the caps (2 young of 5 in a view, 1 young
  a network in a TOP) bind everywhere until keys have 3 days: the founder's network starts small, so the caps are kept
  and the lab's tests set `MTD_TEST_NOT_YOUNG`. (Since v9.6y, round 522: the caps bind only once a node's own record spans 3
  days, 3a.3's "The young caps bind only with a record of age", which also covers a new install in an old network.)

### 3a.10 mt-block's half (03.3; open item B.46; specified 18 Nov 2026 before its code)
*mt-block reads cards in two places: a member writes its own (the lab's stand-in for the swarm, MT_BLOCK_CARD_OUT), and a
head takes candidates from a folder of cards (MT_BLOCK_CARDS, 10.3). Both now take the network's minimums from
mt-card.h, the one place; the lab and the suite keep kind 1 by their switches (03.3's trap: kind 2 would make every lab
run wait minutes for a proof).*
- **The minimums.** A head checks every card with `kind_min` = `D_KIND_NET` (2) and `d_min` = `D_MIN_NET` (14). With
  `MT_BLOCK_CARD_DMIN=d` (a test switch, named: the lab's and the suite's) it takes both kinds at d, as before; with also
  NEW `MT_BLOCK_CARD_KIND=2` (a test switch, named) only kind 2 at d (DC8). A member's card is kind `D_KIND_NET` at
  `D_MIN_NET`; `MT_BLOCK_CARD_D=d` (the lab's switch) makes it kind 1 at d, made by the member itself as before, and with
  `MT_BLOCK_CARD_KIND=2` kind 2 at d, read as the network's is (below).
- **The proof file's line** is `NONCEHEX D KIND` (16 hex, the d, the kind). Kind 1 stays in `<key file>.proof`
  (made by mt-block, as before; an old line of two fields reads as kind 1). Kind 2 is `<key file>.proof2`, made only by
  the device's node (mt-node's `dir_proof_tick`, 3a.2): **a member never makes a kind-2 proof itself** (one search a
  device, at the node's low priority and its memory rule). Until the file holds a kind-2 proof of this key at the d asked
  or more, the member writes no card, says once `CARD: waits for this key's kind-2 proof ...`, and looks at the file every
  20 s; a file whose bytes changed is checked again (one Argon2id, its own 64 MiB freed after the check); a false or weak
  proof is said once and waited past. The card carries the file's d (its true strength). Without MT_BLOCK_KEY_FILE a
  kind-2 card cannot exist (the key lives for this run only): said once, no card.
- **The head's proven set** (DIR-I7: mt-block never takes mt-node's word for a proof): in memory, at most 4,096 keys
  (the oldest out), each with the best (kind, d) checked here; a card whose proof is at or under its key's line costs no
  hash. A card passes the cheap steps first (`check_but_proof`: the structure, the kind and d against the minimums, the
  signature, the owner's, the time); then kind 1's hash at once (one BLAKE2b), kind 2's by the set: proven, used; false
  (a key and field already found false: at most 4,096 remembered), refused "its proof is false"; else queued, **at most 8
  new kind-2 checks a read** of the folder (the rest wait for the next read, in order), checked by **one worker thread
  with one 64 MiB work area for the process** (made at its first job and kept: the drive's rule), never on a thread that
  holds the head's lock. A card whose proof waits is neither a candidate nor said refused (CARD-I2); `CARD waits (FILE):
  its kind-2 proof is checked in turn` is said once a card.
- **The TWICE written.** Where step 5 sees two cards of one key for the head's block with one sequence and other bytes
  (`mtcard::newer`'s -2: the card held against the new one, or the last card held before the key left the folder
  against the new one), both cards are at hand: the head appends `{"twice": "<hex of mtcard::twice_make(held, new)>"}`
  to its evidence file and says `CARD: the TWICE of the key K written to the evidence`. The file is the head's
  `MT_BLOCK_EVIDENCE` (beside MT_BLOCK_TRUST as I22 says); **decided (delegated): a TWICE is written to MT_BLOCK_EVIDENCE
  even without MT_BLOCK_TRUST** (it is evidence anyone can check and holds no user's rows; an outvote's evidence still
  needs the trust file). Once a key a head run. Its effect at the head is the one before: both cards dropped, the key's
  candidate not chosen until a newer card.
- **Failure cases:** a `.proof2` missing, unreadable, of another kind, weaker than asked, or false (no card; said once;
  looked at again every 20 s); a card of kind 1 at a head of the network's minimums (refused: "its proof is of a kind the
  network no longer takes"); more new kind-2 keys than 8 a read (the rest held to the next read; never used before); the
  work area cannot be made (the check fails: the card refused "its proof is false" and said; nothing else); the evidence
  file cannot be written (said in the head's log; the cards dropped all the same).
- **Invariants:** DIR-I7 (a head computes every kind-2 proof it uses, once a key); CARD-I2 (a card whose proof is not
  checked is never used); DIR-I11's first half at the head (the TWICE it writes passes `twice_check` on any node).
- **Tests (written, gathered for the end):** the selftest's line `proven set (plan 03.3)` (a kind-2 proof at d 2 checked
  once through the set and taken twice without a hash; a changed nonce refused; a ninth new check of one read held; a
  TWICE of two cards of one key, one block, one sequence passes `twice_check`); the suite's DC1-DC4 as before (kind 1 by
  the switches), NEW DC7 (DC4 with MT_BLOCK_EVIDENCE: one `twice` line, `mt-card twice-check` on its bytes says OK and
  names the key) and NEW DC8 (a member at kind 2, d 3 waits for its `.proof2`, said once; the suite makes it with `mt-card
  proof2`; the card then written and taken by a head of kind 2 at d 3, which refuses a kind-1 card at d 8; text = REF128).
- **As built (18 Nov 2026; mt-block v2.61 (plan 03.3), llama.cpp-mt-r278b\mt-block-r03-3.exe by
  experiments\r03-3-build.ps1, its llama.dll unchanged (04.3's); tools\mt-block\patches\r03-3-dmin.py, r03-3-suite.py;
  selftest ok):** as above. Named: the proven set is in memory only (a head's run is minutes; mt-node's `D\proven` is the
  node's, never read by mt-block: DIR-I7); the member checks its own `.proof2` once (its bytes changed: again). The card's
  time to live stays MT_BLOCK_CARD_TTL's (default 300 s), now bounded by mt-card.h's TTL_MAX (3,600 s) rather than 300,
  and the head's check takes mt-node's cards of an hour (TTL_MAX, picked up by this build).

## 3b. The owner key (plan 03's round 03.11; decisions 88 and 104 (3); specified 18 Nov 2026 before its code)
*Decision 88: "his own" means devices bound to the same owner's key, added once by a pairing signed with the owner key.
Decision 104 (3): "own" is proven inside the sealed session, never in the card, and never to another owner's device; field
13 stays for an owner who chooses to show it (off). What is lost, said plainly: the network cannot tell that two devices
are one owner's, so "one vote an owner" becomes "one vote a network" (two devices of one owner on two lines count as two
votes, as two colluders would); an owner key is free to make, so hiding it loses no real protection.*

### 3b.1 The messages (tools\mt-dir\mt-card.h; every signature covers a domain string and every byte before it)
- **With the economy's protocol (economy-protocol-spec 1.4, 1.5, 2.1; noted in round 588):** PAYREG, MOVE, CANCEL, ROTATE, PAYQ and PAYA (1.4) and FRIEND, UNFRIEND and FRDEV (2.1) are its messages, their rows there; SUCCEED's row gains: the ledger applies it to the payee at once (1.5).
| Message | Bytes | Size |
|---|---|---|
| OWNREC | `"DNOK1"` \| owner key (32) \| recovery public key (32) \| made (u64) \| sig (64) by the owner key over "DNILE-OWNREC1" | 141 |
| OWNASK | `"DNOA1"` \| device key (32) \| sig (64) by the device key over "DNILE-OWNASK1" \| the owner key it asks | 101 |
| OWNSIG | field 13 (owner key (32) \| sig (64) over "DNILE-OWN1" \| device key) \| OWNREC | 237 |
| REVOKE | `"DNOR1"` \| owner key (32) \| device key (32) \| from (u64) \| sig (64) by the owner key over "DNILE-REVOKE1" | 141 |
| SUCCEED | `"DNOS1"` \| old owner key (32) \| new owner key (32) \| time (u64) \| sig (64) by the recovery key over "DNILE-SUCCEED1" | 141 |
| OWNQ | `"DNOQ1"` \| nonce (16) \| AEAD(k, nonce 0, ad = the 21 clear bytes, head device key (32) \| head field 13 (96) \| revokes (16) \| sig (64) by the head device key over "DNILE-OWNQ1" \| nonce \| the member's link key) | 245 |
| OWNP | `"DNOP1"` \| AEAD(k, nonce 1, ad = the magic, member field 13 (96) \| revokes (16) \| sig (64) by the member device key over "DNILE-OWNP1" \| nonce \| the head's link key); every other case: `"DNOP1"` and 192 random bytes | 197 |
k = BLAKE2b-256(`"DNILE-OWNK1"` | the owner key | nonce); the AEAD is XChaCha20-Poly1305 (Monocypher's
`crypto_aead_lock`), nonce 0 and nonce 1 the 24-byte numbers. `revokes` = BLAKE2b-128 of the sender's sorted REVOKEs of
its owner (m12). **Decided 18 Nov (delegated):** OWNASK names the owner key it asks (a device does not know which partner
is its owner's node; the owner's program shows its key); OWNQ's AEAD binds its clear bytes (magic and nonce) as associated
data.

### 3b.2 The flows
- **With the economy's protocol (economy-protocol-spec 1.2, 1.7; noted in round 588):** "Making the owner key" gains the derived and linked ways (1.2, 1.7 (a)); `<key file>.owner` gains the payee id's line (1.7 (c)); "Recovery" gains: SUCCEED keeps the payee id and ends any pending move not signed by R; the frames 0x57 PAYMSG and 0x58 FRMSG; the 6-hour PAYQ (1.7 (i)).
- **Making the owner key** (`mt-card owner new KEYFILE RECOVERYOUT`): the owner key (Ed25519, mt-id.h's key file), a
  recovery key made once (its seed written to RECOVERYOUT for the owner to keep offline, never printed, never stored by
  the program on a device), and `KEYFILE.ownrec`. The owner's node runs with `--owner-key KEYFILE` and refuses to start
  without its `.ownrec`; it pairs its own device at its start (**decided, delegated**: the owner's device is his own).
- **The pairing** (once a device): over a link partner's session (dk 0: the link's pairing, link-pairing-spec 2, is the
  owner's consent; a stranger's dial is never one), the device's `dir owner pair-ask OWNERHEX` sends OWNASK; the owner's
  node checks it and answers OWNSIG, and keeps the device key in `D\owner\devices`. The device takes an OWNSIG for 60 s
  after it asked, when its field 13 is by the OWNREC's owner over its own device key, and when it is unpaired, or of the
  same owner, or of the new owner a held SUCCEED names; it writes `<device key file>.owner` (two hex lines: field 13, the
  OWNREC; read at the start; the same file `mt-card owner pair` writes). *(Since mt-node v9.8j, 3b.8: only an OWNSIG of the
  owner it asked (OWS-I8); and a computer added by its 9-digit code asks inside its pairing's own session: link-pake-spec 12.8.)*
- **"Its own device"** (DIR-I26, DIR-I33): a paired head sends OWNQ to each member of its view it has a session with
  (the route's dial, once that session carries the directory's datagrams: 3b.7; again after 60 s, 3 times at most). A member answers **every** OWNQ 50 ms after it came: OWNP when
  the OWNQ opens under its own owner key, the head's field 13 is by that owner over the head's device key, the head's
  signature binds this member's link key, and neither the head nor the member is revoked; the decoy otherwise. The head
  says "own" when the OWNP opens under its owner key, the member's field 13 is by that owner over the member's device key
  (the session's), and the member's signature binds the nonce and the head's link key: one captured answer cannot make a
  stranger "own" elsewhere. A head observing as its day identity proves "own" by its device key inside the sealed OWNQ
  only. `dir own KEYHEX` answers `yes` or `no` (then ` ms=… len=…`: the last answer's delay and length); the `.route`'s
  OWN token (10.3) follows it and is written again when it changes; it is never taken from field 13.
- **Revocation:** the owner's node (`dir owner revoke KEYHEX`) makes a REVOKE, keeps it (`D\owner\revokes`) and pushes its
  REVOKEs to every link partner at once and every 10 minutes; a device keeps the REVOKEs of its own owner; a revoked device
  deletes nothing and answers every OWNQ with the decoy; a revoked member is "own" nowhere from its REVOKE's time. A
  `revokes` hash that differs from one's own asks the other's list (OWNL_ASK, answered by OWNL: 8 REVOKEs a datagram).
- **Recovery (INV-19):** a SUCCEED by the OWNREC's recovery key names the new owner key; a device holding it (`dir owner
  succeed FILE`, checked against its OWNREC) takes the new owner's OWNSIG; of two SUCCEEDs of one old owner the earlier
  wins; the old owner key's later pairings are refused by its devices (they now open OWNQs under the new key only). A
  lost owner key without the recovery seed: a new owner key, the devices paired again; standing is the device key's
  (3a: age, checked work), unchanged.
- **Field 13 in a public card** only with `--dir-show-owner` (the owner's choice, off: DIR-I27); then a REVOKE would
  spread as 5b's kind 6 (**not built**: kind 6 stays reserved).
- **The frames** (the directory's datagrams, user 1, in-process; type (u8) | 8 zero bytes | body): 0x50 OWNASK, 0x51
  OWNSIG, 0x52 OWNQ, 0x53 OWNP, 0x54 OWNL_ASK, 0x55 OWNL, 0x56 REVOKE (pushed);
  since v9.8j (3b.8) 0x5C OWN_OFFER, 0x5D OWN_HIST and 0x5E OWN_FIN, over an own pairing's session alone.
- **Key storage (INV-18):** today a seed is a file only its owner reads; the system's protected store (DPAPI, the
  Keychain) is the installer's step, named; the file's format stays the hand-over format.

### 3b.3 Failure cases
- **With the economy's protocol (economy-protocol-spec 1.8, 2.3; noted in round 588):** its failure rows of 1.8 and 2.3 hold here too.
| Case | Seen | Done |
|---|---|---|
| an OWNP replayed from another session | the nonce and the head's link key in its signature | not "own" (selftests) |
| a stranger or another owner's head sends OWNQ | the AEAD does not open | the decoy after 50 ms: nothing told (OW5) |
| a device paired to owner A claims owner B | B's signature over the device key is missing | not "own" |
| two SUCCEEDs by one recovery key | their times | the earlier wins |
| a device off when its owner revoked another | the `revokes` hash differs at its next OWNQ | OWNL_ASK: it learns the REVOKE (OW6) |
| a head's session to a member dialled by card, the member not yet holding the head's card (DC-I2) | `dc_dgram_ok` false | the OWNQ waits, neither sent nor counted (3b.7, DIR-I70); v9.5j-v9.6s sent nothing and counted it: the next try 60 s later (B.50) |
| an owner key used to sign a stranger's device | allowed (the owner chose) | the owner's own loss, no fraud |
| a revoked device still answering | its own REVOKE held | the decoy; the heads hold the REVOKE too |
| an OWNSIG not asked for, or over another device key | the 60 s window; its check | refused |
| an OWNSIG of another owner than the one asked (a partner that is another owner's node) | its field 13's owner against the ask's | refused (since v9.8j, OWS-I8; v9.5j-v9.8i took it: 3b.8) |
| `--owner-key` without its `.ownrec` | the start | refused (the recovery seed is never made on a device) |

### 3b.4 Invariants
- **With the economy's protocol (economy-protocol-spec 1.9; noted in round 588):** ECO-I6 (with DIR-I28) and ECO-I7 (with DIR-I27).
- **DIR-I26** "own" is said only on two valid signatures bound to this session (the nonce, both link keys).
- **DIR-I27** no public card carries field 13 unless its owner chose it.
- **DIR-I28** a device's standing never depends on its owner key (only "own" does).
- **DIR-I33** an OWNQ from a stranger or another owner's device gets bytes that do not differ, in length or delay, between
  a paired and an unpaired member.
- **DIR-I70** (round 437) every OWNQ a head counts (`asked`, its time, its try) was sent: none is counted over a session that
  cannot carry the directory's datagrams.
- **OWS-I8** (v9.8j, 3b.8) a device takes an OWNSIG only of the owner it asked; with link-pake-spec 12.8's OWS-I1 to OWS-I7 for
  an own pairing's step.

### 3b.5 Tests (written, gathered for the end)
mt-card's selftest (each message right passes; a changed byte, another key, another owner, a replay with another nonce or
to another head refused; a decoy and an OWNP of one length); test_card.py C11 (`owner new`, `owner pair`, a card with field
13 passes `check`), C12 (`owner revoke`, `owner check`), C13 (`owner succeed`: the right recovery key accepted, another
refused); mt-node's selftest OW; NEW tools\mt-dir\test\test_owner.py OW0 (the link's pairing over partners), OW1-OW6 (as the
plan, OW2 by a second owner's head: the captured replay is the selftests', the sealed bytes being out of the test's reach).

### 3b.6 As built (18 Nov 2026: 03.11's code; its runs gathered for the end)
- **With the economy's protocol (economy-protocol-spec 4.6; noted in round 588):** the named "economy's use of `dir own`" is: no count for own or friends' sessions.
- **tools\mt-dir\mt-card.h:** `owner_field_check`, `ownrec_make/check`, `ownask_make/check`, `revoke_make/check`,
  `revokes_hash`, `succeed_make/check`, `own_k`, `ownq_make/open`, `ownp_make/open`, `ownp_decoy`; mt-card.cpp's `owner new |
  pair | revoke | succeed | check` and the selftest's cases; mt-card.exe rebuilt (the one before: mt-card-r0303.exe).
- **mt-node v9.5j** (tools\mt-link\patches\v95j-owner.py): the frames 0x50-0x56, `--owner-key`, `--dir-show-owner`,
  `<device key file>.owner`, `D\owner\` (devices, revokes, succeeds), the answers after 50 ms, `dir own`, `dir owner
  pair-ask | revoke | succeed | status` and the test switch `dir owner ask` (MTL_TEST), the .route's OWN, `dir status`'s
  OWNER line, the selftest's OW line.
- **Named, not built:** a REVOKE's delivery is a push every 10 minutes and the hash, not an acknowledged queue; kind 6 in
  the swarm (for owners who show field 13); the 50 ms is the loop's turn at least (one queue for both answers); the
  economy's use of `dir own` (decision 88: neither charged nor paid) is the economy's.

### 3b.7 The OWNQ waits for the session's directory datagrams (mt-node v9.6t; round 437; open item B.50; specified before its code)
- **Found (round 436, reading round 432's OW1 miss on v9.6s; results\r430-r449\r432\run4\owner-214609):** the head's OWNER
  line said `asked=3 own=0 not=1` and the paired member's `answered=0`: two of its three questions drew no answer at all. A
  paired head asked each member of its view as soon as the session was up (the owner's tick: every 1 s, 0.1 s under MTL_TEST),
  counted the question (`asked`, its time, one of its 3 tries) and waited 60 s before asking again. But on a session dialled
  by card the directory's datagrams (user 1) go only once the member took the head's card (DC-I2, link-path-spec 19: the
  log's "DIAL ...: the member took our card", in the log's next second after UP on 127.0.0.1), and `dir_own_send` drops a datagram the
  session cannot carry without a word. A tick in that window lost the question and spent 60 s: past OW1's 10 s and OW6's 8 s,
  the same window for both (B.50: OW1 2 misses in 13 runs, OW6 4 in 13 before this round). Round 436's twenty runs measure it.
- **The rule:** a paired head sends a member an OWNQ only over a session that may carry the directory's datagrams
  (`dc_dgram_ok`, DC-I2); before that the question waits: not sent, not counted, no time taken, no try spent. It goes at the
  owner's first tick after the member took the card. The member's answer (50 ms after, DIR-I33) goes back over the session
  its OWNQ came by, which carried it. A REVOKE a member lacks is learnt one round trip after that OWNQ (its OWNL_ASK, the
  head's OWNL: 3b.2).
- **Seen:** the status's OWNER line gains `held=N` (the questions that waited for a card: one a member a session); `dir own
  KEYHEX`'s answer gains ` tries=N` after its `len=` (the questions sent to it).
- **Invariant DIR-I70** (3b.4). Pure: `dir_ownq_due` (a session up, its datagrams allowed, the question's state, its tries, the
  time since the last) in the selftest's NEW line OQ.
- **Tests:** test_owner.py twenty runs (each one OW1 and one OW6): OW1 and OW6 pass in all twenty (OW1's `yes` within 2 s of
  the feed, I expect; OW6's `revokes=1` within 2 s of the dial); on v9.6s the measure (round 436). The rest of test_owner,
  test_dirlocal and the selftest unchanged.
- **As built and run (round 437, 27 Nov 2026; mt-node v9.6t, tools\mt-link\out\mt-node-v96t.exe; r437-node.py):**
  `dir_ownq_due` (pure), its gate in `dir_owner_tick`, `DirOwnQ::held`, the OWNER line's `held=`, `dir own`'s `tries=`, the
  selftest's OQ. The measure on v9.6s (round 436, twenty runs): OW6 missed 3 times, each with the head's question counted
  and unanswered and member2's UP and card in one second; OW1 none. On v9.6t (round 437, twenty runs): all eight checks in all
  twenty, OW1's yes 0.23-0.37 s after the feed, OW6's revokes=1 0.21-0.27 s after member2's (the OWNL one round trip after the
  OWNQ).

### 3b.8 The owner's step in an own pairing's session, and an OWNSIG only of the owner asked (mt-node v9.8j; round 870, 3 Dec 2026; open item E.20 (d); specified before its code)
- **Why:** a computer added by its 9-digit code (link-pake-spec 12, the program's round P84) becomes its owner's in the
  pairing itself: link-pake-spec 12.8 holds the step's rule, timers, control lines, failure cases, OWS-I1 to OWS-I7 and the
  tests (PK17-PK23). Here: the frames' bytes, which session carries the owner's frames, and one rule for every OWNSIG.
- **The frames** (the directory's datagrams, user 1: type (u8) | 8 zero bytes | body; 0x5C-0x5E were free: 0x57 and 0x58 are
  the economy's (economy-protocol-spec 1.4, 2.1), 0x58-0x5B the friends' and the go-between's in mt-node, 0x60 and 0x61 the
  push-sum's and the load ask's):

| Frame | Way | Body | Bytes |
|---|---|---|---|
| 0x5C OWN_OFFER | H to N | H's OWNREC (3b.1): the owner key it offers, self-signed | 141 |
| 0x50 OWNASK | N to H | 3b.1's OWNASK, naming the offered owner key | 101 |
| 0x51 OWNSIG | H to N | 3b.1's OWNSIG: field 13 over N's device key, then H's OWNREC | 237 |
| 0x5D OWN_HIST | H to N | the engine's sealed history key (program-spec 13), opaque to both nodes; none: no bytes | 0-512 |
| 0x5E OWN_FIN | N to H | BLAKE2b-256("DNILE-OWNFIN1" \| the OWNSIG's 237 bytes \| the OWN_HIST's body) | 32 |

  A frame of another length is refused. The domain string of OWN_FIN is its own; no signature is new (the session's AEAD
  authenticates every frame to its partner's static key, which the code chose).
- **Which session carries the owner's frames:** (1) OWN_OFFER, OWN_HIST and OWN_FIN travel only over the keys-only session of
  an own pairing (link-pake-spec 12.8), and OWNASK and OWNSIG over it only in its step; (2) a keys-only session of any other pairing
  carries no owner's frame (each refused, the PAKE line's `o_bad`); (3) every other owner's frame (0x50-0x56) as 3b.2 says,
  over a link partner's session that is not keys-only, or (OWNQ, OWNP, OWNL_ASK, OWNL) the session to the member; `dir owner
  pair-ask` and the REVOKEs' push go to link partners' sessions that are up and not keys-only. v9.8e-v9.8i let a keys-only
  session carry them all for the 2 s it lived (round 870's reading).
- **An OWNSIG only of the owner asked (OWS-I8):** a device takes an OWNSIG only when its field 13's owner is the owner it
  asked: the owner key of its last `dir owner pair-ask`, within that ask's 60 s, or the owner its own pairing's session
  offered (link-pake-spec 12.8). v9.5j-v9.8i compared neither: within the 60 s any partner that is an owner's node could
  answer an unpaired device's ask with its own OWNSIG and make it its own (found in round 870's reading). An OWNSIG refused
  for it is logged and evented as any refusal ("pair_refused").
- **Why OWN_FIN covers what was sent:** H says `done` only when N holds exactly the OWNSIG and history H sent (OWS-I4); the
  session's AEAD already makes a changed byte impossible on the way, so a FIN that differs is a fault of a node (refused),
  never a stranger's.
- **Tests:** link-pake-spec 12.8's PK17-PK23 and the selftest's PKN (OWS); the OW line's NEW check of OWS-I8 (an OWNSIG of
  another owner than asked refused, of the owner asked taken); test_owner.py's OW0 (`dir owner pair-ask` over partners) once
  on v9.8j.

### 3b.9 Every computer of an owner knows the others: the device records, their meetings, a removal that arrives (mt-node v9.8m; the program's "My computers", program-spec 132; specified 8 Dec 2026 before its code; not built)
- **The need.** The program shows an owner his computers (program-spec 10.5, 10.6 and 132): each one's name and system,
  which one approves new computers, which are on, and "Remove". Read in v9.8l before the design: (a) only the owner's node
  holds the list, as bare device keys (`D\owner\devices`); a joined computer holds its `.owner` and nothing about the
  others, not even the home's device key; (b) a computer's name and system live in the pairing's memory until its end and
  are kept nowhere; (c) nothing says which computers are on: the program keeps no lasting session between one owner's
  computers (decision 265 (2)); (d) a REVOKE is pushed to link partners' sessions that are not keys-only, and an own pairing
  leaves none, so the removed computer is never told; (e) the friends file (10.11) holds each device's own key alone,
  because nothing gives a computer the others' keys (open item B.52 (h)), so "my own computers" serves nobody.
- **The choice.** One signed record a computer, made by the owner's node, handed to a new computer inside its own pairing's
  step (3b.8) and kept equal on every computer afterwards by short meetings over 10.11's path (the sealed record on the
  DHT, a short contact, FHELLO), which one owner's computers now use among themselves whatever their offer. The same
  meetings carry the REVOKEs, tell which computers are on, and reach a removed computer once so that it knows.
- **Rejected, with what each costs:**
  - **(R1) A lasting session between one owner's computers:** decision 265 (2) keeps none; it would hold a path and a relay
    registration open all day for a list that changes a few times a year.
  - **(R2) One signed list of all the devices:** 32 entries with names pass a datagram's size, and every change would re-sign
    and re-send them all; a record a device syncs by one hash and sends only what differs.
  - **(R3) The list on the DHT, sealed under a key all the owner's computers share:** a removed computer keeps that key, so
    every removal would need a new one handed to each of the others; the pair's own secret (10.11) dies with the pair.
  - **(R4) Names kept by each engine for itself, the node carrying keys only:** each computer would show other names, and a
    computer added while a third was off would stay nameless there. The owner's node signs what the owner approved.
  - **(R5) Trust taken from the records by the node itself:** FR-I1 stays (a key is trusted only by the friends file, which
    mt-block reads too); the engine writes the file from the records (program-spec 132), and the node meets only the keys
    that both the records and the file name.

**The messages** (mt-card.h; little-endian; every signature covers its domain string and every byte before it):

| Message | Bytes | Size |
|---|---|---|
| DEVREC | `"DNOD1"` \| owner key (32) \| device key (32) \| seq (u32) \| since (u64) \| flags (u8) \| name length (u8) \| name \| system length (u8) \| system \| sig (64) by the owner key over "DNILE-DEVREC1" | 148-244 |
| GONE | a REVOKE (141) \| sig (64) by the revoked device's key over "DNILE-OWNGONE1" \| that REVOKE | 205 |

- `seq` starts at 1; of two DEVRECs of one owner and device the higher replaces the lower, the same is kept, a lower is
  dropped. `since`: the home's clock when the computer was first approved, kept by every later record of it. `flags`: bit 0
  "home" (this device's node holds the owner key); every other bit 0, else refused. `name`: 0 to 64 bytes, `system`: 0 to 32
  bytes, each valid UTF-8 with no byte under 0x20 and no 0x7F, else refused. An empty name is shown by the program as
  "Computer".
- A device takes a DEVREC only when its owner key is its own owner's (its `.owner`'s OWNREC, or its `--owner-key`), the
  signature checks and the form holds. It keeps them in `D\owner\devrecs` (one record a line, lower-case hex, sorted by
  device key; a file renamed over the old one), and a GONE the same way in `D\owner\gones`.
- **`devs`** = BLAKE2b-128 over, for each held DEVREC in device-key order, device key | seq (u32), then for each held GONE
  in device-key order, 0xFF | device key. It names what a device holds without sending it.

**The frames** (the directory's datagrams, user 1: type (u8) | 8 zero bytes | body; 0x5F and 0x62-0x66 were free):

| Frame | Body | Bytes | Over |
|---|---|---|---|
| 0x5F OWN_DEV | count (u8) \| one DEVREC | 149-245 | an own pairing's session, H to N, in its step |
| 0x62 OWN_SUM | `devs` (16) \| `revokes` (16, 3b.1's) | 32 | an own session |
| 0x63 OWND_ASK | none | 0 | an own session |
| 0x64 OWND | n (u8, 1 to 4) \| n times: length (u8) \| DEVREC | up to 981 | an own session |
| 0x65 OWN_GONE | one GONE | 205 | a session to tell (from the removed computer), and an own session (the answer to OWND_ASK) |
| 0x66 OWN_STAT | seq (u32) \| 0 to 512 bytes of the engine's | 4-516 | an own session |

A frame of another length, or over another session, is dropped and counted (`o_bad`); nothing is answered (PRV-I6).

**Which session is which.**
- **An own session:** a session whose FHELLO checked (10.11) under a device key that (1) a held DEVREC of this device's
  owner names, (2) no held REVOKE names, and (3) the friends file holds; on a device that is paired and not revoked itself.
  It carries OWN_SUM, OWND_ASK, OWND, OWN_GONE, OWN_STAT, and 3b.2's OWNL_ASK and OWNL (the REVOKEs' lists). A friend's
  session (a trusted key of another owner) carries none of them: a friend never receives a name, a record or a REVOKE.
- **A session to tell:** a session whose FHELLO checked under a device key that a held REVOKE of this device's owner
  names, while no GONE of it is held. It carries that device's REVOKE alone (0x56, at the FHELLO and once a second until its
  GONE, 10 times at most a session) and the OWN_GONE that answers it. No FCARD, no view entry, no sync: the key is not
  trusted (FR-I1); the session exists to say one thing.

**The rule.**
1. **Who makes a DEVREC, and when.** Only a node running with `--owner-key`:
   - at its start: for its own device key (flags home) and for every key of `D\owner\devices` that has no record yet (a
     computer paired by v9.8j-v9.8l): seq 1, since now, name and system empty;
   - at an OWNASK taken in an own pairing's step: the new computer's, with the name and system its `pake enter` gave (the
     ones the owner saw at `confirm`), seq 1 and since now; a computer paired again keeps its since and takes seq + 1;
   - at `dir owner name KEYHEX NAME SYSTEM` (the program's rename, and the home's own name at its engine's first start):
     seq + 1 with the same since and flags.
   A 33rd computer is refused before a code is shown: `pake show NAME own` answers `err own: 32 computers already` while 32
   unrevoked DEVRECs are held.
2. **In the own pairing's step** (link-pake-spec 12.8, rule 4): at each OWNASK that checks, H sends, after the OWNSIG and the
   OWN_HIST, one OWN_DEV for each DEVREC whose device no held REVOKE names, `count` their number (2 at least: the home's and
   the new computer's). N takes an OWN_DEV only in its step, when its DEVREC is of the offered owner. N "holds its answers"
   (and says `done`, sends OWN_FIN) when it holds the OWNSIG, the OWN_HIST and `count` DEVRECs, its own among them and one
   with the home flag. OWN_FIN's bytes are unchanged (each record is signed by the owner; a lost one is asked again by N's
   next OWNASK, 1 s later). A step that ends without them: `failed` "owner unanswered", as rule 5 of 12.8; rule 7 holds (what
   was valid stays).
3. **The meetings.** A device that is paired, not revoked, and whose friends file names at least one other device of its
   DEVRECs runs 10.11's friends' part for those keys whatever its offer and wants: its record written for each (10.11's
   record, contact card and puts, unchanged), each one's record read, a short contact dialled. This replaces FR-I7's last
   clause for one owner's own computers only: a public member that wants no block and has no other computer of its owner, or
   only friends of other owners, still does nothing of 10.11.
   - *Who dials:* 10.11's order rule for every own pair: the lower device key dials at once, the higher 10 s after it took
     the record and only if no session with that link key is up; 19b's tie-break if they cross.
   - *When:* the next meeting with a key is due 300 s after its last sign of life (an FHELLO that checked, or any frame of
     this section taken, over its own session); 30 s instead while the program looks (`dir owner look`, good for 600 s). A
     contact taken less than 30 minutes ago is dialled without a new get; a dial that fails three times drops it and the
     gets begin again. A key never met, or not met for 660 s: gets 5, 10, 20 and then 30 s apart for 10 minutes, then every
     300 s (30 s while the program looks).
   - *What a meeting says:* FHELLO both ways (10.11); then each side sends OWN_SUM, and OWN_STAT when it has one. A `devs`
     that differs from one's own: OWND_ASK, once a meeting; its answer: every held DEVREC in OWND frames (4 a frame), then
     every held GONE as OWN_GONE. A `revokes` that differs: 3b.2's OWNL_ASK and OWNL. OWN_SUM again whenever one's own lists
     change while the session is up. The short contact then closes by itself when idle (30 s, DC-I4).
   - A head or a PRIVATE device meets its own computers by 10.11's own periods (a superset of these); the frames of this
     section go over those sessions the same way.
4. **Which computers are on.** The node keeps, for each own key, the time of its last sign of life and whether an own
   session with it is up. It says so to the engine alone (`dir owner devices`); no key or name is in a log or an event
   (EV-I2). The program's rule (program-spec 132): on when a session is up or the last sign is at most 660 s old (two
   meetings and a minute), 90 s while it looks.
5. **A removal** (`dir owner revoke KEYHEX`, 3b.2; the owner's node): refused for the node's own key (`bad: the owner's
   computer cannot remove itself`) and for a key no held DEVREC names (`bad: not one of this owner's computers`). The REVOKE
   is kept and reaches the other computers at their next meeting (OWN_SUM's `revokes`), each of which then stops treating
   the key as own at once (its own sessions with it become sessions to tell).
6. **Telling the removed computer.** Every computer of the owner that holds a REVOKE and no GONE of its device runs the
   friends' part for that key too, for 30 days from the REVOKE's time: its record written and read, the dial rule of 3, a
   meeting due every 300 s. Over the session to tell it sends the REVOKE. The removed computer, at a REVOKE of its own
   device key by its own owner: keeps it (3b.2), answers each copy with OWN_GONE, emits `owner` `revoked` `self` true, and
   from then on treats no key as own (no meetings of this section, no OWN frame taken but its own REVOKE; it deletes
   nothing). The computer that takes a GONE that checks (its REVOKE held, the device's signature) keeps it, stops handling
   that key, and its `devs` changes, so the GONE reaches the others at their next meetings.
7. **OWN_STAT: the engine's own words between one owner's computers.** `dir owner stat HEX` gives the node 0 to 512 bytes
   (kept in memory, seq + 1 at each change); they go to each own session at its meeting and when they change. The node
   keeps the newest it took from each own key (a higher seq) in memory and gives them to its engine. Opaque to the node,
   never logged; the session's FHELLO binds them to the device key. The program's use: which parts of which model a
   computer holds (program-spec 132).

**The control lines** (the program's words, link-spec 16 (c); `dir` needs `--dir`):
- `dir owner devices` -> one line a held DEVREC, then `ok N`:
  `DEVICE <device key, 64 hex> seq=N since=T home=0|1 self=0|1 revoked=0|T gone=0|1 up=0|1 seen=S name=<pct> system=<pct>
  stat=<hex or ->` (`revoked` the REVOKE's time; `seen` the seconds since the last sign of life, -1 never; `self` this
  device's own record, its `up` 1 and `seen` 0; percent-encoding as link-pake-spec 12.2's). On a device that holds a REVOKE
  of itself the first line is `REVOKED from=T`, then its records as it last held them. Unpaired: `ok 0`.
- `dir owner name KEYHEX NAME SYSTEM` (the owner's node; NAME and SYSTEM percent-encoded, `-` for empty) -> `ok`, or `bad:
  ...` (no `--owner-key`; not one of this owner's computers; a revoked one; a name or system out of form).
- `dir owner look` -> `ok`: the program is looking; the meetings' short periods for 600 s.
- `dir owner stat HEX` (`-` for none) -> `ok`, or `bad: over 512 bytes`.
- `dir owner status`'s OWNER line gains `devrecs=N gones=N met=N sum_out=N sum_in=N o_bad=N`.

**The event** (EV1, link-spec 12): `{"ev":"owner","what":"devices"}` when a DEVREC, a REVOKE or a GONE is taken or made, a
STAT of another seq is taken, or a computer's `up` changes or its `seen` crosses 660 s (90 s while looking); at most one a
second. It holds no key and no name: the engine then asks `dir owner devices`.

**Failure cases.**

| case | what is seen | what the node does |
|---|---|---|
| a DEVREC of another owner, a bad signature, a bad form, a set flag bit other than 0 | the checks | dropped, `o_bad`; nothing answered |
| a DEVREC with a lower or equal seq than the one held | seq | dropped (not an error: the same record comes at every sync) |
| OWN_DEV outside an own pairing's step, or of another owner than offered | 3b.8's rule | refused, the PAKE line's `o_bad` |
| H is v9.8j-v9.8l (it sends no OWN_DEV) | N's wait | N's step fails "owner unanswered" after 20 s; a release's computers run one version (the profile), so this is a lab case |
| the new computer's name or system is not valid UTF-8 or too long | the form | cut at the last whole character within the limit; a control byte becomes a space (the record is always made) |
| `D\owner\devrecs` damaged (a line that does not check) | the start | that line dropped and said once; the rest kept; a joined computer asks the whole list at its next meeting (its `devs` differs) |
| a computer was off while another was added, renamed or removed | `devs`, `revokes` | equal after its first meeting with any computer that knows |
| two computers never on at the same time | no meeting | each learns through a third when there is one; else nothing (named: no store-and-forward) |
| a removed computer never comes back | no GONE | told for 30 days, then left; the program says "not told yet" until then, and "removed" after |
| a removed computer comes back after the 30 days | its FHELLO | silence (a stranger: FR-I2); its own node still believes it is paired until its owner's program is used on it: named |
| a stranger sends any frame of this section | no own session | dropped, counted |
| a friend's device (another owner's) sends OWN_SUM or OWND_ASK | its key is in no DEVREC | dropped, counted: a friend learns no name |
| a removed computer replays an old OWN_SUM, OWND or OWN_STAT | a REVOKE names its key | its session is a session to tell: dropped |
| a GONE whose REVOKE is not held, or whose signature does not check | the checks | dropped, `o_bad` |
| the clock of the home is wrong | `since` | shown wrong; nothing depends on it (seq orders the records) |
| 32 unrevoked computers | `pake show NAME own` | `err own: 32 computers already` |
| more than 64 trusted keys with friends (FR-I8) | 10.11's order | one owner's own computers are handled first, then friends by 10.11's order; said once |
| the owner key is replaced (a SUCCEED, 3b.2) | the records' owner | the old owner's DEVRECs are no longer taken; the new home's node makes new ones for the devices it pairs again (named, with the recovery's own round) |
| OWN_STAT over 512 bytes, or with a seq not higher than the one held | the form, seq | dropped |

**Invariants.**
- **ODV-I1** a DEVREC is taken only under the device's own owner key, with a signature that checks; the newest seq wins.
- **ODV-I2** only the owner's node makes or changes one: a name shown on any computer is one the owner's node signed.
- **ODV-I3** after an own pairing's `done`, N holds the DEVRECs of every unrevoked computer H held, its own and the home's
  among them.
- **ODV-I4** two computers of one owner that meet hold the same DEVRECs, REVOKEs and GONEs when the meeting ends.
- **ODV-I5** no frame of this section goes to, or is taken from, a session that is not an own session (or, for a REVOKE and
  its GONE alone, a session to tell); a friend and a stranger learn no name, no system, no record, no count.
- **ODV-I6** no name, system or device key of this section is in a log, a status line or an event; `dir owner devices`
  alone gives them, to the engine.
- **ODV-I7** a removed computer is treated as own by no computer that holds its REVOKE, from the moment it is held.
- **ODV-I8** a removed computer that is on within 30 days of its REVOKE, at the same time as any computer of the owner
  that holds it, learns it within one meeting period, and the owner's computers then hold its GONE.
- **ODV-I9** bounded: 32 unrevoked computers an owner; one OWND_ASK a meeting; a REVOKE 10 times a session to tell; an
  `owner` `devices` event once a second; OWN_STAT 512 bytes.
- **ODV-I10** FR-I1 and FR-I2 hold unchanged: the records make no key trusted; a key the file does not name is met by no
  own session (a key to tell is met for its REVOKE alone and stays untrusted).
- **ODV-I11** a node whose device has no other computer of its owner sends v9.8l's bytes.

**What a stranger and the DHT see** (10.11's FR-I3 and its named residue, unchanged in kind): a public member with another
computer of its owner now writes and reads sealed records as a head does, so its address shows the eight storing nodes of
each pair's daily target that it has trusted devices, and how many pairs. No key, name, card or count of an owner's
computers is in clear anywhere. A meeting every 5 minutes is one short contact (direct first, a relay as 19a).

**Named, not built here:** the records after a recovery (above); two computers that are never on together and have no
third; a store-and-forward of any kind; the history's sync between one owner's computers (program-spec 13: its own round;
OWN_STAT may announce it, never carry it); a removed computer that returns after 30 days.

**Tests** (the emulation, test_owner.py's frame and test_pake.py's; each timing check ten passes):
- the selftest's NEW line `ODV`: DEVREC made and checked (a changed byte, a foreign owner, a set flag bit, a name with a
  control byte, 65 bytes of name each refused); seq order; `devs` equal for equal sets in any order, different after a
  rename; GONE made and checked;
- **OD1** an own pairing (PK17's frame): N's `dir owner devices` lists two records, H's with home=1 and N's with the name
  and system N entered; H lists the same; `devs` equal;
- **OD2** a third computer C paired while N is off; N started: within 60 s of both up (the emulation's DHT) N lists C;
- **OD3** `dir owner name` on H for N: N and C show the new name after their next meeting; on N the line is refused;
- **OD4** `up` and `seen`: C stopped: on H its `up` 0 at once and the `devices` event when `seen` crosses the line;
  started again: `up` 1 within one meeting period while H looks;
- **OD5** `dir owner revoke` C on H: H's line `revoked=T`; N's the same after its next meeting; C's own node says
  `REVOKED`, emits `revoked` `self` true and H holds its GONE (`gone=1`), N too after a meeting;
- **OD6** C off at the revoke and started a day later (the test's clock): told at its first meeting, as OD5;
- **OD7** a revoked C sends OWN_SUM and OWND_ASK: dropped, `o_bad` counts; it receives no record;
- **OD8** a friend's device (another owner's key in both files): FHELLO marks, FCARD as 10.11, every frame of this section
  dropped both ways;
- **OD9** a stranger's and a replayed frame of each type: silence;
- **OD10** H is v9.8l: N's step fails "owner unanswered"; N's `.owner` stays (rule 7);
- **OD11** the 33rd computer refused; `dir owner revoke` of the node's own key and of an unknown key refused;
- **OD12** OWN_STAT: set on N, read on H and C after a meeting; 513 bytes refused; a lower seq dropped;
- **OD13** a device with no other computer of its owner: its bytes on the wire and its DHT operations are v9.8l's (ODV-I11);
- **OD14** `D\owner\devrecs` with one damaged line: dropped, said once, healed at the next meeting;
- PK17-PK23, test_owner, test_friends and test_dirlocal as on v9.8l.

### 3b.10 A friendship carried: the friend's step, the friends' meetings, an ending that arrives (mt-node v9.8n; the program's "Friends", program-spec 133; economy-protocol-spec 2's messages; specified 8 Dec 2026 before its code; not built)
- **The need.** The program's place Friends (design spec 9b2; program-spec 10.7): invite a friend by a code, see him in a
  list with how many of his computers are on, end the friendship. economy-protocol-spec 2 fixed the three signed
  messages (FRIEND, UNFRIEND, FRDEV) and their meaning on 19 Nov; nothing carries them. Read in v9.8l and in 3b.9 before
  the design: (a) `pake show NAME friend` pairs two nodes by a 24-hour code and leaves link keys only: no owner key
  changes hands and nothing is signed; (b) economy-protocol-spec 2.1 gave FRMSG the frame 0x58, which v9.6m built as
  FHELLO (10.11): the number is taken; (c) 2.2 sends FRMSG "over their partner session", and the program keeps no
  lasting session with anyone (decision 265 (2); 10.11's short contacts instead); (d) a node holds one code at a time
  (link-pake-spec 5), so a friend's code, alive for 24 hours, would stop the owner from adding a computer for a day; (e)
  an owner's other computers learn nothing of his friendships: only 3b.9's own sessions reach them; (f) the friends
  file (10.11, FR-I1) is how a device trusts a key, and nothing gives it a friend's devices' keys.
- **The choice.** The friendship is made inside the friend's pairing, in a step of its keys-only session, as 3b.8 makes an
  own pairing's (the one moment when two nodes that never met hold a session both static keys authenticate, chosen by the
  code). Afterwards the two owners' computers meet through 10.11's path, as one owner's do in 3b.9, and those meetings
  carry what changes (a device list, an ending). Each owner's own computers share his friendships over 3b.9's own
  sessions. The messages are economy-protocol-spec 2.1's, unchanged; one message is added for the owner's own name for a
  friend, which never leaves his computers.
- **Rejected, with what each costs:**
  - **(R1) A lasting partner session between two friends' homes** (economy-protocol-spec 2.2's wording): decision 265 (2);
    it would also make the friendship depend on the two homes being on, while any two of their computers may work together.
  - **(R2) The friendship signed after the pairing, over a later contact:** the two nodes would have to find each other
    again with nothing but link keys, and the owner keys would cross a session that no code chose.
  - **(R3) The friend's code in the node's one pairing slot:** (d) above. A second slot costs one more announce a window.
  - **(R4) The friend's name sent to the friend, or taken from him:** program-spec 10.7 and P-I28: nothing about a friend
    is fetched, and what the owner calls him is the owner's own business.
  - **(R5) Each computer of an owner befriending by itself:** a FRIEND needs the owner key, which the home alone holds; a
    friendship per device would be n times m codes.
  - **(R6) A friend's presence asked from the directory:** a card says nothing of ownership (ECO-I12 keeps friendships off
    every third device); presence is what this node itself saw of his devices.

**The messages.** FRIEND, UNFRIEND and FRDEV exactly as economy-protocol-spec 2.1 (mt-card.h gains them). An FRDEV here
lists the owner's unremoved computers of 3b.9, 32 at most (the message's own bound, 256, stays for the wire). One more,
kept among one owner's computers only:

| message | bytes | signed by |
|---|---|---|
| FRLAB | `"DNFL1"` \| owner key (32) \| the friend's owner key (32) \| seq (u32) \| name len (u8, at most 64) \| name (UTF-8, no control byte) | the owner key, over "DNILE-FRLAB1" and every byte before the signature |

**The frames** (the directory's datagrams, user 1; economy-protocol-spec 2.1's FRMSG moves from 0x58, which is FHELLO, to
0x6A):

| frame | body | where |
|---|---|---|
| 0x67 FR_OFFER | the sender's OWNREC \| sig (64) by its owner key over "DNILE-FROFFER1" \| the session's handshake hash (32) | the friend's step |
| 0x68 FR_SIGN | a FRIEND's body with the first signature (141 bytes) | the friend's step, from the holder of the lower owner key |
| 0x69 FR_DONE | the FRIEND with both signatures (205) \| the sender's FRDEV | the friend's step, each way |
| 0x6A FRMSG | kind (u8: 1 FRIEND, 2 UNFRIEND, 3 FRDEV, 4 FRLAB) \| the message | a friends' session (kinds 1-3), an own session (kinds 1-4) |
| 0x6B FR_SUM | the sender's owner key (32) \| FRIEND made (u64) \| the newest UNFRIEND's time held, or 0 (u64) \| the sender's own FRDEV seq (u32) \| the receiver's owner's FRDEV seq held (u32) | a friends' session |
| 0x6C OWN_FSUM | n (u16) \| hash (16): BLAKE2b-128 over the friends' digests in key order | an own session |
| 0x6D OWN_FLIST | part (u8) \| parts (u8) \| up to 24 x (the friend's owner key (32) \| digest (8)) | an own session |

A friend's digest is the first 8 bytes of BLAKE2b-256 over the FRIEND's `made`, the newest UNFRIEND's time or 0, the
friend's FRDEV seq held or 0, the owner's own FRLAB seq for him or 0. The owner's own FRDEV travels to his computers as
kind 3 under his own key, digested as one more entry (his own owner key, the FRDEV's seq).

**The friend's code and its slot.** `pake show NAME friend sign` (H) and `pake enter CODE - - NAME friend sign` (N):
the friend's pairing with its step. `sign` is the last word; it takes no TAIL (the session is keys-only, link-pake-spec
12.7) and both sides need `--owner-key` (two homes). N's device name and system are sent as `-` and never shown: nothing
about a friend's computer is told (R4). **A node holds one pairing code and one friend's code at a time,** each with its
own life, tries and status (`pake status friend`, `pake cancel friend`); every `pake` event of the friend's run carries
`"kind":"friend"`. The friend's code is link-pake-spec 9's: 24 hours, one use, five tries in all, H announcing under each
window's meeting point in turn.

**The step** (inside the keys-only session, after the link pairing's end, as 3b.8's):
1. Each side sends FR_OFFER. The receiver checks the OWNREC (3b.1), the signature and that the hash is this session's:
   the owner key is then bound to this session's device, which the code chose. An offer naming its own owner key (the
   owner inviting himself) fails "your own code"; an owner whose REVOKE or newer SUCCEED it holds fails "old owner".
2. The holder of the lower owner key (L) makes the FRIEND's body, `made` its clock, signs, sends FR_SIGN. The other (U)
   checks the two keys, their order, that `made` is within 600 s of its clock, signs, keeps the FRIEND as **unconfirmed**,
   and sends FR_DONE with its FRDEV.
3. L checks both signatures and U's FRDEV, keeps both (the friendship is **mutual** on L), and sends its own FR_DONE. U,
   on it, checks L's FRDEV and makes its friendship mutual.
4. Each frame is sent again once a second until its answer, 10 times; the session ends 2 s after a side's last frame, as
   a keys-only session does. `done` on each side when its friendship is mutual; `failed` with a why otherwise.
5. **What a broken step leaves.** L without U's FR_DONE holds nothing: `failed` "no answer"; U holds an unconfirmed
   FRIEND, which it treats as no friendship (no key of L's is trusted, nothing is free) and drops after 24 hours. U
   without L's FR_DONE: L is mutual, U unconfirmed; U takes the step's partner device as L's one known device for the
   meetings below, and the first FR_SUM from it that names the same `made` confirms (L's own signature in the FRIEND
   already proved its consent; what U lacked was L's device list). So no side ever holds as mutual a friendship the
   other does not hold signed by both.
6. A new step between two owners who are friends already replaces the FRIEND (the newer `made`), and ends an ending.

**The friends' sessions** (between a computer of one owner and a computer of the other):
- *A friends' session* is a session whose FHELLO checked (10.11) under a device key that the held FRDEV of a mutual
  friend lists (or 5's one known device), while this device's friends file holds that key (FR-I1 stays: the file is the
  trust; the engine writes it from this section's list, program-spec 133).
- *When:* each computer looks for each friend's device no more often than every 1800 s (30 s while `dir friend look`
  is in force, as 3b.9's look), and at once after a change it must tell (a new FRDEV of its owner, an UNFRIEND). At most
  8 friends' meetings run at a time, oldest due first.
- *What it says:* FHELLO both ways; FR_SUM both ways; then each side sends by FRMSG what the other's sum lacks: the FRIEND
  when its `made` is newer, the UNFRIEND when its time is newer, its own owner's FRDEV when its seq is higher. A receiver
  keeps a message only when its signatures check and it is newer than the one held. Then FCARD and the view entry as
  10.11 says, when the friendship is mutual and not ended.
- *Presence:* a friend's device is **on** when an FHELLO of it checked within 660 s (90 s while looking). `up` is their
  count for a friend, as this node saw; it is told to nobody.

**An owner's own computers** (3b.9's own sessions): after OWN_SUM each side sends OWN_FSUM; where the hashes differ, each
sends its OWN_FLIST, and for every friend whose digest differs each sends what it holds of him by FRMSG (kinds 1-4); the
newer of each is kept. So a friendship made on the home reaches each of the owner's computers at its next meeting, with
the friend's devices' keys and the owner's name for him.

**Only the home signs.** FRIEND (the step), UNFRIEND, FRLAB and the owner's own FRDEV need the owner key. The home makes a
new FRDEV (seq + 1) whenever its unremoved computers change (a DEVREC added, a REVOKE) while it has a friend. A joined
computer shows the list and changes nothing (as 3b.9's rename and removal).

**Ending.** `dir friend end` on the home makes an UNFRIEND (its time the clock, above the FRIEND's `made`). From that
moment, on this computer: the friend's keys leave the list the engine reads (so the friends file, at its next write), no
friends' session is opened for work, and the UNFRIEND is told: to the owner's computers at their meetings, and to the
friend's devices by sessions that carry FR_SUM and the UNFRIEND alone (no FCARD, no view), each device once it answered
with a sum naming that time, for 30 days. The ended friendship is kept those 30 days (so that the ending spreads and an
older FRIEND cannot bring it back), then dropped. A session of work that began between friends stays as it began
(economy-protocol-spec 2.2).

**Storage.** `D\owner\friends` (beside 3b.9's `devrecs`): one line a message, hex, with its kind; written whole to a new
file and renamed; a damaged line is dropped and said once, and heals at the next meeting. Bounds: 256 friends
(FRIENDS_MAX), 32 devices a friend; a message past a bound is refused and counted.

**Control lines** (the program's token):
- `dir friend list` -> a line a friend: `FRIEND <owner key, 64 hex> state=mutual|unconfirmed|ended made=<t> ended=<t|0>
  ndev=<n> up=<n> seen=<s since any of his devices was last on, or -1> name=<percent-encoded, or ->`; a line a device of
  a mutual friend: `FDEV <owner key> <device key>`; then `ok <friends>`.
- `dir friend name <owner key> <percent-encoded name>` (the home): a new FRLAB. `dir friend end <owner key>` (the home).
  On another computer: `err not the home`. An unknown key: `err no such friend`.
- `dir friend look`: the meetings' short period for 120 s.
- The event `{"ev":"friend","what":"made"|"ended"|"devices"|"name"|"confirmed"}`, with no key and no name.
- A `pake` event `done` of a friend's run carries `"friend":"<owner key>"` (to the program's token only), so that the
  engine can give him the name the owner typed.

**Failure cases.**

| case | what happens |
|---|---|
| a code typed on the owner's own computer | `failed` "your own code" at the offer; nothing kept |
| an FR_OFFER whose hash is another session's, or whose signature fails | `failed` "bad offer"; counted; nothing kept |
| `made` more than 600 s from U's clock | `failed` "clocks apart"; nothing kept |
| FR_SIGN from the holder of the higher key, or naming other keys | dropped, counted; the step times out "no answer" |
| the step broken after FR_SIGN | rule 5 |
| a 257th friend, or an FRDEV of more than 32 devices | refused at the offer ("too many friends") or at the FRDEV (the older list stays) |
| an FRDEV whose seq is not higher than the one held, a FRIEND older than the one held | dropped silently |
| an UNFRIEND signed by neither of the FRIEND's two keys | dropped, counted |
| the friend revoked a device | his home's new FRDEV reaches each of this owner's computers at a meeting; until then the old key stays trusted here (30 minutes at most between two computers that are on; named) |
| the friend ended it while this owner's computers were off | each learns at its first meeting with one of his devices, or from one of its owner's computers |
| the home is lost and the owner recovers (a SUCCEED) | the friendships are held by his other computers and by his friends; ROTATE (economy-protocol-spec 2.2) is not built here: named |
| a computer removed from its owner (3b.9) | it is told nothing more; its copy of the friends dies with its trust: every friend's devices drop its key at the owner's next FRDEV |
| the friends file does not hold a friend's device key yet | no session with it (FR-I1); the engine's next write opens it |
| two friends' codes at once on one home | the second `pake show ... friend sign` fails `busy friend`; the pairing code's slot is untouched |

**Invariants.**
- **FRC-I1** a friendship is mutual on a device only when it holds the FRIEND with both owner keys' signatures; an
  unconfirmed one trusts no key and frees no work.
- **FRC-I2** no side holds as mutual a friendship the other side does not hold signed by both (rule 5).
- **FRC-I3** either owner ends it alone; an ended friendship never comes back from an older FRIEND.
- **FRC-I4** a device is a friend's only by that friend's FRDEV (or rule 5's one device), and only while this device's
  friends file names it (FR-I1).
- **FRC-I5** no FRIEND, UNFRIEND, FRDEV or FRLAB reaches a device that is neither one of the two owners' computers;
  FRLAB reaches the owner's own computers only (ECO-I12; P-I28).
- **FRC-I6** no owner key, device key or name of a friend is written to a log, a status line or an event; they are
  answered to the program's token alone.
- **FRC-I7** the friend's code never stops, and is never stopped by, the pairing code of the owner's own computers.
- **FRC-I8** only a node that holds the owner key makes a FRIEND, an UNFRIEND, an FRLAB or an FRDEV.
- **FRC-I9** every frame of this section is dropped and counted outside the session kind its table names.

**Named, not built here.** The invite link (`deepnile://friend/`, link-pake-spec 9). ROTATE after a changed owner key.
The 30 minutes a revoked friend's device stays trusted. Free work's counts (economy-protocol-spec 4): mt-block still
reads the friends file as its stand-in for "a friend's device" (plan 03.11), so a friend's computers are served as the
owner's own are; the signed check at a session's start comes with the counts.

**Tests** (the emulation, test_pake.py's frame and test_owndev.py's; each timing check ten passes):
- **FC1** two homes, a friend's code: both `done`, each lists the other `mutual` with its devices; **FC2** the code on the
  owner's own second computer: "your own code"; **FC3** a pairing code shown while a friend's code lives, and the other way:
  both work (FRC-I7); **FC4** the step cut after FR_SIGN, after U's FR_DONE, after L's FR_DONE: rule 5's states, and the
  later meeting that confirms; **FC5** a replayed FR_OFFER in another session: refused; **FC6** each owner's second computer
  learns the friendship, the devices and the name at an own session; the friend's side never sees an FRLAB (a capture);
  **FC7** the two owners' second computers meet each other through 10.11 once their files hold the keys; `up` counts;
  **FC8** a device added on one side: the new FRDEV reaches the other owner's every computer; a revoked one leaves;
  **FC9** `end` on one home: gone from its list at once, told to its own computers and to the friend's, whose list says
  ended; an old FRIEND sent again does not revive it; a new step does; **FC10** `name` and `end` on a joined computer:
  refused; **FC11** bounds: the 257th friend, an FRDEV of 33; **FC12** the logs, status lines and events of FC1-FC11
  hold no key and no name (FRC-I6); **FC13** a damaged `D\owner\friends` line: dropped, said once, healed.
- `--selftest`: FRIEND, UNFRIEND, FRDEV and FRLAB made and checked, each refusal of its fields, the digest and the sums.

## 4. Cards
- **The fields:**
  - the device id and its public keys;
  - the model hash and the block (layers);
  - the kind (backend, build, numerics version);
  - measured figures (speed for 1 and 512 rows, uplink);
  - free places and the puzzle's difficulty (capacity spec);
  - its ASN and latency cluster (D-R6);
  - its addresses for the link;
  - its top k next-block members with measured round trips (k = 8);
  - a sequence number, a time to live (5 min), and the Ed25519 signature.
- **What a node sends:** only changes. A new sequence number replaces the old card everywhere.

## 4a. The card on the wire (round 287, 16 Nov 2026; the first piece of the directory that is code)
*Section 9's order: the simulation first (dirsim, round 198: done for the DHT's meeting points), then the messages'
specs, then code. The card is the one message every other part carries (the swarm's gossip, a head's requests, the
relay's and the update's announcements), so it is specified and built first, alone, with no network in it.*
- **The device's name is its Ed25519 public key** (32 bytes; 64 hex characters): the same name the block layer uses
  (block-layer-spec I23) and the head's trust file keeps. (Section 3 said "BLAKE2b(public keys)": one name everywhere
  is simpler and loses nothing; the link's X25519 key is bound to it by the card's signature.)
- **The identity's cost (D-R4), exactly:** the proof field has two kinds, one spelling each (CARD-I3):
  - **kind 1** (round 287), 9 bytes: nonce (8) | d (1); BLAKE2b-256("DNILE-ID1" | key | nonce) starts with d zero
    bits. Taken only where the checker's minimum kind is 1: the lab and the tests (each program's test switches:
    mt-node's `--dir-kind`, mt-block's `MT_BLOCK_CARD_D` and `MT_BLOCK_CARD_DMIN`). A GPU makes it for almost nothing
    (one BLAKE2b of 49 bytes: the review's C2), which is why the network takes kind 2.
  - **kind 2** (03.3, 17 Nov), 10 bytes: nonce (8) | d (1) | 2 (1); h = Argon2id(pass = key (32) | nonce (8), salt =
    "DNILE-ID2" and 7 zero bytes (16), 65,536 blocks of 1 KiB (64 MiB), 1 pass, 1 lane, no key, no associated data,
    32 bytes out) starts with d zero bits. A 10-byte field whose last byte is not 2 is refused, and so is any size
    but 9 and 10.
  - the minimums: `D_KIND_NET` 2, `D_MIN_NET` 14 (a member's card), `D_OBS_NET` 5 (an observer card), measured
    (section 3). The proof is made once for a key, in the background from install (it gates serving, never asking:
    the day identity asks), and travels in every card of it. The geometric tail: a proof's 99th percentile is 4.6
    times its mean (~40 minutes here); it is never shown to the user.
- **What a check costs, and the checker's rule (03.3, C2 b):** one kind-2 check is one Argon2id (32 ms and 64 MiB on
  this PC). So a checker computes a key's proof **once** and remembers the key (its `proven` set: in mt-node an
  in-memory set of at most 100,000 keys, the oldest out, built with plan 02's 02.15; `<dir>\proven` once the directory
  is in mt-node, 03.2); at most 8 new proof checks a second, one at a time in one 64 MiB work area, never on a thread
  that holds a lock (mt-node: one worker thread; the drive's rule: one area a process); a card whose proof waits is
  neither used nor passed on (CARD-I2). Every program checks for itself (DIR-I7: mt-block never takes mt-node's word
  for a proof).
- **The format:** `"DNC1"` (4) | total length (u16) | fields | signature (64).
  - A field: type (u8) | length (u16) | value. Fields in rising order of type, each type once at most (one spelling
    of a card: two cards with the same content are the same bytes). Numbers little-endian.
  - The signature: Ed25519 by the device key over "DNILE-CARD1" and every byte before the signature.
  - A type a node does not know is kept and passed on as it is (the signature covers it): new fields need no new
    format. A card is at most 1200 bytes (one packet). With fields 16 to 19 at their largest (field 17 with four IPv6
    entries) and field 7 at 180 bytes a card is 1,194 bytes (plan 05.2 cut field 7 from 200 bytes to make room for 16,
    18 and 19; mt-card-r05-2's selftest builds that card). Field 20 (26 bytes an entry) and field 12 fit only in what a
    card leaves: a published card over 1,100 bytes loses field 12 first, then field 20's last entries (10.2, 15.1).
- **The fields (R: required):**
  | type | field | value |
  |---|---|---|
  | 1 R | key | the device's Ed25519 public key (32) |
  | 2 | link key | its X25519 public key for the sealed link (32) |
  | 3 R | proof | kind 1: nonce (8), d (1); kind 2 (03.3): nonce (8), d (1), 2 (1) |
  | 4 R | sequence | u64: a higher one replaces every older card of the key |
  | 5 R | time | issued (u64, unix seconds), time to live (u32 seconds, 3,600 at most: mt-card.h's `TTL_MAX`, raised from 300 by 03.7 (5b) on 18 Nov) |
  | 6 | block | model hash (16), first layer (u16), last layer (u16), width (u32) |
  | 7 | kind | text, 180 bytes at most (200 until plan 05.2 made the room for fields 16, 18 and 19: mt-card.h's check) (backend, build, numerics: block-layer-spec I15) |
  | 8 | measured | one row ms (f32), 512 rows ms (f32), uplink kbit/s (u32): its own claim (D-R3) |
  | 9 | room | free places (u8), the join puzzle's difficulty (u8) (capacity spec) |
  | 10 | where | ASN (u32), region (u16), latency cluster (u16) (D-R6) |
  | 11 | addresses | up to 8 of: family (u8: 4 or 6), address (4 or 16), port (u16) |
  | 12 | next | up to 8 of: a next-block member's key (32), measured round trip ms (u16) |
  | 13 | owner | the owner's key (32) and the owner's signature (64) over "DNILE-OWN1" and the device key (decision 88) |
  | 14 | relay | its relay offer, kbit/s (u32) (link-path-spec 8d) |
  | 15 | version | the program's protocol version (u32) (update-trust spec: the mandatory minimum, decision 93) |
  | 16 | line | flags (u8: bit 0 metered) and the day's commitment in MB, rounded down to a power of two (u32): 5 bytes (plan 03.8; written by the member: member-offer-spec 16) |
  | 17 | strangers' relays | up to 4 of: family (u8: 4 or 6), address (4 or 16), port (u16), the relay's link key (32): the relays that hold the member's "strangers welcome" (link-path-spec 19a, v9.3k; written from its node's `srelays`) |
  | 18 | door port | the port a dialer names in `dial CARD PORT`: the member's block port (u16) (03.2, section 10.2: mt-node's published card; new 18 Nov) |
  | 19 | commit | the member's commitment: places committed (u8), state (u8: 0 OFFERED, 1 COMMITTED, 2 LOWERING), notice seconds (u16), since (u32, unix s of the last change): 8 bytes (member-offer-spec 13; plan 05.2) |
  | 20 | parts on disk | 1 to 8 entries of field 6's identity (24) and the load seconds (u16; 65,535 unknown): 26 bytes each (member-offer-spec 17; section 15.1: only with the owner's `load_on_ask`) |
- **Checking a card, cheapest first; the first failure ends it and nothing of the card is used:**
  1. the magic, the length (equal to the bytes held, 1200 at most), the fields' order and sizes, the required ones
     (the proof 9 or 10 bytes, a 10-byte one ending in 2);
  2. the proof: its kind at least the checker's minimum kind and its d at least the minimum for the card (two bytes
     read: no hash yet); the hash's zero bits are this step's second half, done after step 4 because it is the dear
     one (03.3: kind 2 is one Argon2id), and only for a key the checker has not proved before;
  3. the signature (and the owner's, when field 13 is there);
  4. the time: issued not more than 120 s ahead of this node's clock; not past issued + time to live;
     then step 2's hash (mt-card.h: `check` does all of it; `check_but_proof` stops before the hash, for a checker
     with its own proven set);
  5. the sequence: higher than the one held for this key (equal and the same bytes: a repeat, dropped quietly; equal
     and other bytes: the key signed two cards with one number: both dropped, the key's weight halved, kept as
     evidence: two signatures anyone can check).
- **What a card does not prove:** anything it says about speed, room or place (D-R3: a head ranks by what was
  measured); that the addresses are the key's (the link's handshake proves that, to the link key the card binds).
- **Privacy (D-R7):** no name, no account, no hardware serial; the kind names the card and the build. The addresses
  are the link's needs. An owner field links an owner's devices to each other for whoever reads the cards: it is
  there only when the owner wants "his own devices neither charged nor paid" (decision 88); named in the privacy spec.
- **Failure cases:** a short or cut card, lengths that point outside it, a field twice, fields out of order, a
  required field missing, an unknown type (kept), 9 addresses, field 17 not whole entries or more than 4 of them
  (v9.3k), a time to live over 3,600 (03.7; it was 300), a proof too weak, a proof of
  a kind below the minimum ("of a kind the network no longer takes"), a 10-byte proof whose kind byte is not 2 ("a
  kind this version does not know"), a proof of another size, a kind-2 nonce that does not give the zero bits, a signature
  by another key, a changed byte anywhere, an old sequence, a clock 10 minutes off (the card is refused; said in the
  node's log once: a node whose clock is wrong refuses everyone).
- **Invariants:** CARD-I1 a card that passes was signed by the key it names and that key paid the proof; CARD-I2 no
  byte of a failed card is used or passed on; CARD-I3 one content, one spelling; CARD-I4 checking never reads past
  the bytes given, whatever they are.
- **Its first use (round 289, mt-block v2.25):** a member writes its own card again every 20 s (its proof made once
  and kept beside its key file); a head takes its candidates from the cards of a folder, each checked by the five
  steps, only the holders of its own block; the member must then prove the key its card names (block-layer-spec
  I23), so a card cannot send a head to a device of another key. A card that ran out: its member is not chosen until
  a new one comes. ~~Named: a folder of files stands in for the swarm's gossip (section 5, the next piece)~~ **done
by 03.7 (5b, 18 Nov):** the swarm's gossip carries the cards; the folder is the hand-over between two programs on one
device (10); ~~the
  network's d is not fixed (a placeholder of 24 bits in the program)~~ **done in mt-card.h (03.3's half, 17 Nov):**
  the network's minimums are fixed there (kind 2, 14 and 5, measured), and mt-node's card check (plan 02's 02.15)
  uses them; **still named:** mt-block makes and asks kind 1 at its own 24 bits until its own 03.3 patch (its
  `MT_BLOCK_CARD_D` / `MT_BLOCK_CARD_DMIN` defaults, the `.proof` line with a kind, a kind-2 proof waiting for
  mt-node's background proof): the block layer's cards are the lab's until then; what a card says of its network
  (field 10) is not used for "another network" (I21): the address as the head sees it is; ~~the two cards of a key
  that signed twice are dropped but not yet kept as evidence~~ **done in mt-node (03.3's other half, 18 Nov: 3a.4):**
  the TWICE is kept and spread; mt-block's own evidence line waits for its 03.3 patch (the block helper's).
- **The code:** tools\mt-dir\mt-card.h (make, check, read; on tools\crypto\dn-sign.h's Ed25519 (through
  tools\mt-block\mt-id.h) and Monocypher's BLAKE2b and Argon2id) and the tool mt-card (selftest | rate | rate2 |
  proof | proof2 | make [pkind=2] | show | check [KIND_MIN] | cmp | minver; since round 521 `--version`, and the selftest's
  line ends with the version, "(mt-card r521)": a new build a new name and a new version, open item G.6). **Tests:** its selftest (every field
  changed, every failure case above, every cut length, 20,000 random changes: none passes that should not, none reads
  outside; 03.3: RFC 9106's Argon2id vector (section 5.3) through Monocypher, a kind-2 proof made and checked, each
  kind refusal) and tools\mt-dir\test_card.py (the tool end to end: C1 to C8; 03.3's C15: a kind-2 card at kind
  minimum 2, a kind-1 card refused there, a d below the minimum refused). The patch: tools\mt-dir\patches\p03-3-kind2.py.

## 5. Swarms and finding them
- **A swarm:** the holders of one block of one model in one latency region (Vivaldi coordinates, used only to group: r148b showed estimated trips must not choose chains).
- **Finding a swarm:**
  - the DHT keys are BLAKE2b(model hash, block, region, day, i) for i = 1..8: **eight meeting points, renewed every day**;
  - holders announce themselves under each, and a head looks each up through 3 disjoint paths (D-R5);
  - **the density check:** an id found among the closest to a key is suspect when it is 2^8 times closer than its rank allows (the i-th closest of N random ids lies about i × 2^160 / N away). Suspects are not stored at nor asked. The lookup keeps 3 × K and takes the K closest unsuspected;
  - the DHT holds meeting points, never the cards.
  - *Why (the DHT simulator, tools\chain-sim\dirsim.py, 14 Nov, at 20,000 nodes):*
    - hostile nodes at random (20%) hide nothing: every lookup found 8 honest holders or more;
    - but 20 ids ground to sit closer to the key than any honest one hid the swarm completely (0 found), whatever the number of paths. Holders store their announcements on exactly those nodes;
    - grinding them costs about 100,000 identity puzzles, roughly 17,000 core-hours: cheap for a determined attacker;
    - eight meeting points defeat an attack on one. The density check defeats an attack on all eight (100% found). Ids ground only as close as honest ones (60 of them) do not hide the swarm: honest nodes stay among the closest.
    - Renewing the keys every day makes any grinding last a day.
  - Once a head has one honest holder, the swarm's own gossip (SWIM, Plumtree) gives it the rest: the DHT has to yield one.
- **Inside a swarm:**
  - membership and liveness by SWIM with the Lifeguard extensions (failure detection in seconds, with load spread evenly);
  - cards spread by Plumtree over HyParView (an epidemic tree that repairs itself);
  - a member's card reaches every member of its swarm within seconds.
- **A head:**
  - joins a swarm as an observer, never as a member;
  - asks 3 members of it for their top 16 by the head's region;
  - keeps those cards and their updates.
  - Peer exchange: chain members tell the head of better neighbours they measured.

### 5.1 Finding a swarm, exactly (plan 03's round 03.5; specified 18 Nov 2026 before its code; the text above is its why)
*A head that knows no holder of a block, or a holder that knows no member of its swarm, must find one. Round 198
(dirsim): one path fails at 100k with 20% hostile DHT nodes, ids ground close to one point hide it; three disjoint
paths, eight daily points and the density check found the swarm every time. Decision 104 (1): the public DHT is one of
two ways in, never the only one.*
- **Two ways in, in this order.** (1) **The devices this device knows** (its `dir.cache` hints, dialled by 02.15's
  `dial <card> - hint`; its link partners and paired devices; an invitation's cards: 10.3) are each asked `WHO`.
  (2) **The meeting points on the public BitTorrent DHT** (BEP 5; mt-node a read-only node, BEP 43), 2 s after the
  `WHO`s when none gave an entry, at once when it knows no device. Nothing run by DeepNile. A DHT of our own is the next
  step, not now.
- **What a way in gives is an entry** (C1 b): a checked card of the wanted block, a door into the swarm, **never a
  source** (a head's sources are drawn through its entries by 03.8's `SAMPLE`). At most 8 entries, at most 2 of one
  network (the network of an entry found by a `Q` is the /16 of the address that answered it, of an IPv6 one its /48;
  of an entry given by `WHO`, the /16 of its card's first field-11 address: a hint only, the link's NET decides the
  head's own caps later). A joining holder sends its JOIN to its first entry at once (speed first: it does not wait for
  the second network), to the next one when the first is silent 5 s; a head subscribes through its entries (until
  03.8: the frame's `W` to them, a named shortcut). The search goes on until it holds **2 entries from 2 networks**,
  then stops.
- **The regions (a named first step; 03.1's SS8 fixes them, M14).** Region = 13 + floor(the system's standard UTC
  offset in minutes / 60), 1..27 (daylight saving ignored), in C++ `13 + (m - ((m % 60 + 60) % 60)) / 60` (m9);
  region 0 is "anywhere": it has points and no swarm. Named: a time zone is not a latency, and a strip sleeps
  together. Nothing is trusted from a region: a wrong one makes a member far, and the head measures (D-R3).
- **A meeting point's key** (20 bytes, BEP 5's info_hash): the first 20 bytes of BLAKE2b-256(`"DNILE-MEET1"` (11) |
  model hash (16) | first layer (u16) | last layer (u16) | region (u16) | UTC day = unix seconds / 86400 (u32) | i (u8,
  1..8)), numbers little-endian. Points exist only for a block of the model's layout (DIR-I31, 03.6).
- **Who announces** (`announce_peer`, implied_port 1, at the 8 closest unsuspected nodes of the point that answered with
  a token, BEP 42's passing nodes first): **only a holder whose door is reachable** (M1): PROVED in link-path-spec 8d's
  sense, or reachable by its last dial-back (03.10, not built). At its region's 8 points and region 0's 8; every 15
  minutes; from 23:50 UTC also the next day's points. **Sampling:** at a point only when the first 8 bytes of
  BLAKE2b-256(the holder's key | the point) as a little-endian u64, mod 1000, are below 1000 x min(1, 64 / R), R = 1 +
  the fresh cards of its swarm that carry field 14 (03.10's DIR-I25; R = 1 before it joined): about 64 announcers a
  point. **A thin swarm (M1):** while R < 8, a reachable holder of the previous block that observes this swarm (03.8:
  for field 12) announces at its points too (all 16, not sampled) and answers its `Q` with one card of the view it
  observes (the card whose key is nearest by XOR to the `Q`'s E); the card found is then dialled through 02.15
  (F_ADDRS, then the relays).
- **The order of a search's points (decided 18 Nov, delegated; it changes the plan's fallback):** its own region's 8
  points in a random order **interleaved with region 0's 8** (own, 0, own, 0, ...): region 0 holds every reachable
  holder's announce, so a thin own region costs one second, not a whole round; then the other regions whose local
  time is 08:00-24:00 now, the nearest offset first (not region +-1 asleep at the same hour), two points each, at most
  8 regions. At most 8 lookups in flight and one new lookup a second (the public DHT is shared: good nodes block a
  flood). A head looks up only the model's first block at a cold start; the next blocks' entries come by `WHO` from
  the holders it found (03.8; their points later, at most one block a minute). Within 10 minutes after 00:00 UTC the
  day before's points are looked up too (two clocks around midnight).
- **The disjoint lookup** (S/Kademlia; mt-node's `dht_start_disjoint`): 3 paths; the start nodes (its known nodes and
  the bootstrap ones) sorted by distance to the point and dealt to the paths in turn; a node learned by a path belongs
  to that path, and no node is asked by two paths; alpha 3 a path; each path keeps its 24 closest that did not fail
  and ends when its 8 closest unsuspected have answered (or at 25 s); the union of the `values` given by the 8 closest
  unsuspected of each path (24 nodes) is the lookup's answer. The link's own lookups (its names, the relays', the
  home items) stay single-path: nothing of the link's behaviour changes.
- **The density check** (round 198's, made precise here). The XOR distance of an id to the point is read as a share of
  the id space, f = distance / 2^160. A node at rank i (1 = the closest, among the path's nodes that did not fail) is
  **suspect** when f_i < (i / N) / 2^8; suspects are neither asked nor announced to; their answers, already in, are
  not used. **N, the DHT's size, is never estimated from the point being looked up** (decided 18 Nov, delegated; it
  changes the plan's "the median over ranks 4-16 of that lookup"): 20 ids ground at a point fill its ranks 1-20, so
  ranks 4-16 of that lookup measure the attacker, and the check passes them. N is the median of the last 8 estimates
  from lookups of **targets this node drew at random itself** (three when the directory starts, one a second, then one
  every 30 minutes; nobody can grind toward a target not yet drawn), each estimate the median over ranks i = 4..16 of
  i / f_i of the nodes that answered. A meet lookup waits for the first estimate (at most 10 s; then it runs with the check off for that lookup,
  said once). BEP 42's check stays (its passing nodes first: `bep42_ok`).
- **The `Q` budget (C1 a):** a search sends at most 64 `Q`s, one an IP whatever the port, at most 2 a network, in a
  random order across its points' answers; an address that answered nothing in 2 s, or a bad card, or a card of
  another block, is not asked again for 10 minutes.
- **The sealed `Q`** (M13 c: no magic, nothing in the clear): the asker makes a one-time X25519 key pair (e, E), made
  again until E's first byte is neither `d` (0x64) nor `M` (0x4D): mt-node's door reads those as the DHT's and the
  link's. It sends to the announced address exactly 1,200 bytes: `E (32) | ciphertext (24) | tag (16) | random padding
  (1,128)`, the ciphertext and tag XChaCha20-Poly1305 (Monocypher's `crypto_aead_lock`, nonce 24 zero bytes, no
  associated data) under kq = BLAKE2b-256(`"DNILE-Q1"` | the point's key (20) | E) of `model (16) | first (u16) | last
  (u16) | day (u32)`. The holder tries kq for each point it announces (at most 16 a block, and the other day's near
  midnight: a few BLAKE2b and 40-byte opens), at most one trial a second from one address and 50 a second in all;
  one that opens and names a block it holds (or a thin swarm it helps) and that point's day is answered with `H (32) |
  ciphertext | tag (16)`, (h, H) its own one-time pair (made again likewise), under ka = BLAKE2b-256(`"DNILE-A1"` |
  X25519(h, E) (32) | the point's key (20)), the plain text its card: one X25519 an answered `Q`, **never before an open
  succeeded**. At most one answer a second to one address (else silence). The answer is at most 32 + 1,100 + 16 =
  1,148 bytes: never more than the `Q`'s 1,200 (QUIC's anti-amplification rule, RFC 9000 8.1; DIR-I13). The asker
  opens an answer with the e of each `Q` outstanding to that address (2 s), then checks the card by its five steps.
  Over IPv4 only (the meet points on the IPv6 DHT later: named).
- **`WHO` and `WHO_CARD`** (sealed datagrams of user 1 over a session the asker has, or opens by a hint: 02.15's short
  contact): `0x36 | swarm id (8) | model (16) | first (u16) | last (u16) | nonce (8)`, at most one an asker a second
  (more: dropped, counted); answered by up to 4 frames `0x37 | swarm id (8) | nonce (8) | length (u16) | card`, one a
  datagram: the answerer's own card first when it holds the block (its session stands already), then fresh cards of
  that block from its store or the view it observes, nearest by XOR to BLAKE2b-256(`"DNILE-WHO1"` | the asker's key |
  hour = unix seconds / 3600 (u32)), at most 2 a network; one `0x37` of length 0 when it knows none. A `WHO_CARD`
  whose nonce is not one of the asker's last `WHO`s is dropped.
- **The frames' header** (03.6's: type (u8) | swarm id (8) | body; user 1 of the sealed datagram). The swarm id: the
  first 8 bytes of BLAKE2b-256(`"DNILE-SWARM1"` | model (16) | first (u16) | last (u16) | region (u16)). **Named, until
  03.6:** 03.5's frames (and the frame body's `C`, `W`, `Q`, `A`, `J`, now behind the header too) carry region 0's
  swarm id: one swarm a block, as the frame's emulator models it; 03.6 puts the region's swarm in.
- **States of a search** (one a wanted or held block): IDLE -> ASKING (the `WHO`s, 2 s) -> LOOKING (the points, one a
  second) -> ENTERED (2 entries from 2 networks, or joined and every own and region-0 point tried) -> IDLE; a search
  that ends with no entry: BACKOFF 30 s, 60 s, 120 s (capped), then ASKING again. A member is JOINED when an entry
  answered its JOIN; a head when an entry answered its subscription.
- **What stays true** (C1 g, said plainly): a device with no history and no honest entry cannot tell a fake swarm from
  the real one; the block layer's checks (I15, I21) are then the only defence.
- **Failure cases:**
  | Case | Seen | Done |
  |---|---|---|
  | no DHT answer in 10 s | no node answered | `WHO` and the cache again; the search again after 30 s, 60 s, 120 s (capped) |
  | 'near' ids ground at a point (all eight) | the density check (N from targets of our own) | the suspects neither asked nor announced to; the honest nodes behind them hold the announces |
  | an address that sends no card | 2 s | dropped for this search; not asked again for 10 min |
  | a card for another block, a bad card | its check | dropped; the address not asked again for 10 min |
  | a `Q` other than 1,200 bytes | its size | no answer (DIR-I13) |
  | a 1,200-byte packet that opens under no point | the trial opens | dropped; one trial a second an address, 50 a second in all |
  | an answer from an address with no `Q` of ours outstanding | the outstanding table | not read |
  | announces flooded by hostile addresses with valid cards (C1) | the `Q` budget; 2 a network | entries only; the sources drawn by `SAMPLE` (03.8, I3f) |
  | no reachable member in the swarm | no `Q` answered | its observers answer for it (D-07n); else `WHO` and the cache only |
  | the public DHT unreachable | the bootstrap resolves, no answer | `WHO`, invitations and the cache; said once a minute |
  | an announce at a point by a non-holder | its card's check | it costs one `Q`; nothing else |
  | the first entry silent | no answer to the JOIN in 5 s | the JOIN to the next entry |
  | a `WHO` flood from one asker | more than one a second | dropped, counted |
  | the first N estimate late (no DHT node yet) | 10 s | that lookup without the density check, said once |
- **Invariants:** DIR-I3 (section 8) unchanged; **DIR-I12** (rewritten) nothing taken from the DHT, from `WHO` or
  from the cache is used before its card passed the five steps, and a cache entry is a dial hint only (m1);
  **DIR-I13** a node never answers a `Q` with more bytes than the `Q` had, and never spends an X25519 on a `Q` that did
  not open; **NEW DIR-I35** a search sends at most 64 `Q`s, at most one an IP and two a network, none to an address
  silent in the last 10 minutes; the density check's N never comes from the point looked up.
- **Privacy** (privacy-spec 6's DHT lines): the DHT nodes on a path see the head's address and the points it looks
  up; anyone sees an announcer's address at a point; a point is computable from public names (the model's hash, the
  layout, the day): so a passive reader of the DHT learns which addresses hold a public model's block, and of a `Q`
  nothing but its size, unless it computes every public model's points.
- **Tests** (directory-spec 11; written, gathered for the end): I3 (20% hostile DHT nodes, 'near' on all 8 points,
  density on: >= 8 honest holders over the 8 points in 99% of 300 lookups), I3b (the same, density off: predicted to
  fail, as round 198), D-07 (no cache, open holders: joined <= 10 s), D-07n (no open holder, one open observer of the
  previous block: joined <= 30 s), WH1 (a head with no cache and the DHT off: its link partner, a holder, answers
  `WHO`: joined <= 2 s); mt-node's selftest DM (below).
- **As built (18 Nov, mt-node v9.5b; tools\mt-dir\dir-meet.h, tools\mt-dir\dir-proto.h's search, dir-emu v2):** see
  section 5.1a.

### 5.1a As built (18 Nov 2026: 03.5's code; its runs gathered for the end)
- **tools\mt-dir\dir-meet.h** (new; pure, no clock, no socket: the emulator and mt-node run the same code): `meet_key`,
  `swarm_id`, `who_target`, `sampled` (the announce sampling), `frac` and `n_estimate` and `suspect` (the density
  check), `QBudget` (one an IP, two a network, 64, the silent table), `q_make` / `q_open` / `a_make` / `a_open` (the
  sealed `Q` and its answer), `Drbg` (BLAKE2b-512 keyed with the node's 32-byte seed over a counter: every random draw
  of a node, so one seed gives one run in the emulator; mt-node seeds it from the system's random source).
- **tools\mt-dir\dir-proto.h**: the frame's join by the DHT (one point a block, `point_of`) is replaced by the search
  above: `know()` (the devices it knows), the `WHO`s, the points in their order, the `G` and `P` requests to the DHT
  with 20-byte points, the `Q`s (DirOut `raw`), the answers (DirIn `raw`), the entries, the JOIN or the subscription,
  the holder's announces (`meet_tick`), its `Q` and `WHO` answers, the thin swarm's helper (`NodeConf::thin_helper`).
  Every frame now carries the header (type | swarm id | body); the frame's cards are length-prefixed (`u16 | card`)
  and read by the host's `card_check` (the emulator's stand-in, or mt-card's five steps in mt-node). Still the frame
  (named): the flood of cards, `W`, `Q`/`A`, `J` (03.6-03.8 replace them).
- **dir-emu v2**: the fake DHT's points are the first 8 bytes of the 20-byte keys (its 64-bit ids, a named shortcut);
  3 disjoint paths and the density check from the same dir-meet.h (`--dht-paths`, `--no-density`); N estimated per
  client from 3 lookups of targets it drew (cached); raw datagrams (a `Q` and its answer) reach an `open` device, or a
  device that sent a raw datagram to the sender in the last 30 s (its router's answer path); the cases I3, I3b, D-07,
  D-07n and WH1 (11.3).
- **mt-node v9.5b** (tools\mt-link\patches\v95b-meet.py): one DirNode a held or wanted block (the published cards'
  and `dir want`'s); the directory's datagrams (user 1) handed in-process to it (open item B.43; DC-I5), never to
  `--dgram` while `--dir` is on; its messages to a key sent over that key's session, else after a short contact dialled
  from the card it holds of the key (queued, 8 a key, 20 s); its DHT requests as disjoint lookups (`dht_start_disjoint`,
  `Lookup::paths`, `DhtNode::path`; one new meet lookup a second, 8 in flight, queued in `dir_meet_q`; the N estimate
  from three random targets at the start and one every 30 min, `dir_n_est`); its raw
  `Q`s from the first socket, and `dir_q_try` before the DHT's line: a 1,200-byte packet whose first byte is neither
  `d` nor `M`, or any packet from an address with a `Q` of ours outstanding (5 s), handed to the DirNodes; the head's
  view fed from its DirNodes' views (`dir_take`, its five steps again); the holder reachable while PROVED (8d); the
  dir.cache hints and the link partners given as known devices. `dir status` gains the search's counters. The
  selftest's DM line. **Named, not built here:** the thin swarm's helper in mt-node (it needs 03.8's observing of the
  next block); the day identity (a head dials with `--card`); the meet points on the IPv6 DHT; region-0 swarm ids
  until 03.6.
- **Its real-process test, tools\mt-dir\test\test_meet.py (rounds 441, 443 and 444, 27-28 Nov 2026; plan 03's 03.5's M1-M6,
  tests owed T50), on mt-node v9.6w:** a fake DHT of 200 honest nodes and 30 ids ground onto meeting point 1, a reachable
  holder (MTD_TEST_REACHABLE), a head behind its own home (natbox's --dump), an unreachable holder behind a port-restricted
  home, and a head and a holder as link partners. M1 the holder's card in the head's --dir-cards 3.1-10.6 s after the want
  (nine passes), M2 a 600-byte Q unanswered, M3 the near ids never asked for point 1 (the density check; at the other points
  they sit no closer than honest ids and are asked as any node), M4 nothing the head's home carried holds the model's 16
  bytes or 16 bytes of the holder's card but the holder's relay key answer (MTR3k: 8d's key, public in every field 17, by
  design), M5 the unreachable holder announces no meeting point (its relay name's TRIAL announces are 8d's), M6 the link
  partner's WHO card 0.02 s after the want. Three passes each run, not ten (M1 and M6 are timing cases): owed for the end.

### 5.1b The region step: a head asks its node for the neighbouring regions' cards (owed by plan 04.6, chain-spec 19.3; specified 18 Nov 2026 before its code)
*Chain-spec 8: "a hop with a measured trip over 40 ms sends the head to the neighbouring regions' cards (03.5) first".
A head's view (5c) comes from its sources' TOPs, which order by XOR and never by place (DIR-I19), and one swarm holds a
block's holders of every region (5a: region 0's swarm id, named): nothing in the view leans toward the head's side of
the world. The one place a card names is its region (field 10, a claim), and the meeting points are kept by region
(5.1): a region's reachable holders announce at its 8 points. So the head's node can fetch the holders of the regions
next to its own; the head measures them (I23) and its chooser decides (chain-spec 19.2). Nothing is trusted from a
region: a wrong one only makes a member far (5.1).*
- **The lines** (the control port, 10.3; MODELHEX FIRST LAST as `dir want`'s: 32 lower-case hex, 0 <= FIRST <= LAST <=
  65535 in decimal without a leading zero; the block must be wanted, else `bad: the block is not wanted (dir want
  first)`):
  - `dir region next MODELHEX FIRST LAST`: the block's next step. Answers: `ok step S regions A[,B]` (S in 1..4, its
    regions ascending: its search started); `busy: step S of this block is still searching`; `busy: two region steps
    search already (two a node)`; `none: every step searched (4)`; `bad: this node has no DHT (--dht-boot off): the
    regions' meeting points are on it`; `bad: <the parse's why>`. No answer but `ok` starts anything.
  - `dir region status MODELHEX FIRST LAST`: one line `REGION step=S regions=A,B state=idle|searching|done points=D/P
    lookups=L qs=Q answers=A unopened=U silent=Z refused=F found=N elsewhere=E viewed=V capped=C taken=T cards=K
    evicted=X lapsed=Y age=SECONDS` (the step's counts; cards, evicted and lapsed are the block's; age since the step's
    start, -1 before any step). A wanted block never stepped: `step=0 regions=- state=idle`, every count 0.
  - `dir region drop MODELHEX FIRST LAST`: `ok N kept K` (N region cards let go, K of them staying in the view because
    the core's chosen view holds them too); the block back to step 0. `dir drop` of the block does the same.
  - `dir status` gains one line `DIRREGION MODEL8.. FIRST-LAST` and the status's fields, for each block with a step.
- **A step's regions (its ring):** step S of a node whose region is R (5.1's rule) searches {R - S, R + S} within 1..27:
  the nearest offsets first, one hour of offset a step, **at most 4 steps** (decided 18 Nov, delegated: a first value
  with 5.1's regions; past four hours of offset a hop is far beyond the 40 ms). Region 0 is never a step's: the cores'
  search has it already. The lab's **test switch MTD_TEST_REGION**=1..27 (named) sets a node's region (its card's field
  10, its cores' points, its ring): the tests' regions on one PC.
- **Its points:** each region's 8 meeting points of today (5.1's key), each region's in a random order, the two regions
  interleaved; within 10 minutes after 00:00 UTC the day before's 8 of each too, after them (two clocks around midnight,
  as 5.1). At most 16 points a step (32 near midnight).
- **Its lookups:** each point by 5.1's disjoint lookup (3 paths, the density check, N from the node's own targets),
  through the node's one queue of meet lookups (8 in flight in all and one new lookup a second, shared with the cores:
  a step never asks the public DHT more than a search does); a step has at most 4 of its own in flight and puts at most
  one a second in the queue.
- **Its Qs:** the addresses a point gives, shuffled, each sent 5.1's sealed Q (the same bytes: the point's key, the
  block, the day) within the step's budget, **64 Qs a step, one an IP, two a network** (5.1's QBudget), never to an
  address silent for this block in the last 10 minutes (it sent nothing in 2 s, or a card refused or of another block).
  **A core's Q first:** while one of the node's cores waits on that address (5 s), the step's Q to it waits (a holder
  answers one Q a second an address: two at once would lose one), and goes when that wait ends, at most 10 s later
  (then it is dropped).
- **Its answers:** a packet from an address with a step's Q outstanding (2 s) is opened by that Q's one-time key and
  point (5.1's answer); one that opens under none of the step's Qs is left to the cores (`unopened`). A card that opens
  is checked by its five steps (mt-card, the network's minimums); one whose proof waits its turn is tried again each
  second for 60 s.
- **Taken:** a checked card that names the block, is fresh, is not a key of this node, is no hand-over card (field 11
  loopback: CARD-I2; the lab's MTL_TEST_LOOPBACK_CARDS as everywhere) and whose key the head's view of that block does
  not hold already (`viewed`: the core's chosen view); **at most 8 a step and 2 a network a step** (the network of the
  address that answered: 5.1's rule for entries); **a block holds at most 16 region cards** (a 17th lets the oldest go,
  `evicted`: the ring the head asked for last is the one it wants now; decided 18 Nov, delegated). A card whose field
  10 names a region outside the ring is counted (`elsewhere`) and taken (decided 18 Nov, delegated): the head measures.
- **The head's view:** a taken card goes into the head's view (10.3) as any view card: its `.card` in `--dir-cards`,
  its `.route` when its dial answers. The core's chosen view of that block is cut to **32 less the block's region
  cards** (16 at least), so a block's folder never holds more than 32 cards and the head's never more than 512
  (DIR-I2). A region card leaves (`.gone` within 2 s: DIR-I8) when its time runs out (`lapsed`), when it is evicted, at
  `dir region drop` and at `dir drop`; it stays while the core's view holds it too. **Named:** a region card is not
  observed (no TOP, no UPDATE: it is outside the head's sources): its member's crash shows first at the head's HELLO,
  and the card stays until its time (an hour at most); a newer card of its key comes only through the core's view.
- **A step ends** (`done`) when it took 8 cards, or every point was looked up and nothing waits (no lookup, no Q, no
  waiting Q, no card whose proof waits), or **60 s after its start** (the head is waiting); its Qs' later answers are
  not read. The log: each card found `DIR: region R: KEY16.. found (step S): taken|held already|in the view
  already|capped`; the end, once: `DIR: region step S (A,B) of MODEL8.. FIRST-LAST: done in N s: T taken, F found (E
  elsewhere, V in the view already), Q Qs, A answers`.
- **States of a block:** IDLE (step 0) -> SEARCHING(S) -> DONE(S) -> (`next`) SEARCHING(S + 1) ... DONE(4); `drop`:
  IDLE. Its cards stay across steps (16 at most).
- **What mt-block does** (chain-spec's, the block helper's; written here so the two halves meet): with MT_BLOCK_NODE_CTL
  set, when a hop of its chain has a measured trip over 40 ms, it sends `dir region next` for the blocks at both ends of
  that hop (one connection a line, as every control line), reads the one-line answer, then `dir region status` once a
  second until `state=done`; the new cards come through MT_BLOCK_CARDS as any card (checked by its five steps: DIR-I7;
  measured at HELLO: I23); the chooser decides (chain-spec 19.2); a trip still over 40 ms: the next step, until `none`.
- **Failure cases:**
  | Case | Seen | Done |
  |---|---|---|
  | a line not parsed, or a block not wanted | the parse; `dir want`'s set | `bad: why`; nothing changes |
  | a node without the DHT | `--dht-boot off` | `bad: ...`; nothing starts |
  | `next` while this block's step searches | its state | `busy`; nothing starts |
  | two steps of other blocks search | the node's count | `busy`; nothing starts |
  | `next` after step 4 | the step | `none` |
  | no announcer at the ring's points | every point looked up, no Q | done, 0 taken, said in the log; the head may take the next step |
  | the DHT silent | each lookup ends by 25 s | done at 60 s at most |
  | an address that sends nothing in 2 s | the Q's wait | silent for this block 10 minutes |
  | a packet that opens under none of the step's Qs | the open | left to the cores (`unopened`) |
  | a card that fails a step, a hand-over card | its check | refused (`refused`); the address silent 10 minutes |
  | another block's card | field 6 | not taken; the address silent 10 minutes |
  | a core waits on the same address | its Q's wait (5 s) | the step's Q waits, 10 s at most |
  | a card claiming another region | field 10 | taken, counted `elsewhere` |
  | nine good cards in a step, three of one network | the caps | 8 taken, 2 a network (`capped`) |
  | a 17th region card of a block | the cap | the oldest leaves the view (`.gone`) |
  | `dir drop` while a step searches | the want | the step stops, its cards leave, later answers not read |
  | a region card's member gone | (not observed) | the head's HELLO fails; the card lapses at its time (named) |
- **Invariants:** **DIR-I37** a region step takes only cards that passed their five steps and name its block, at most 8
  a step and 16 a block, and sends at most 64 Qs a step (one an IP, two a network), none to an address silent for its
  block in the last 10 minutes; with region cards a block's view still holds at most 32 cards (DIR-I2's 512 in all).
  DIR-I12 and DIR-I13 unchanged (the step's Q and its answer are 5.1's).
- **Tests:** mt-node's selftest RG (in memory: the line's parser and its bounds; the ring at regions 1, 13 and 27; a
  step's 16 points, interleaved, each region's 8 once; its lookups paced, 4 in flight, one a second; its Qs opened by
  their point with the block's body; the budget, one an IP and two a network; a core's wait; 8 a step ends it, 16 a
  block lets the oldest go; `viewed`, a key of the node, another block's card and an unopened answer not taken, each
  found card's line ending in what became of it; a proof's turn waited; busy, none, the 60 s bound, a lapse, drop; the
  core's cap 32 - n). NEW tools\mt-link\test\test_region.py (run_list's
  `region`; written 18 Nov, not run): six holders (regions 13, 13, 14, 14, 16, 16) and a head in region 13 behind
  full-cone natbox homes, the fake DHT of 64 nodes, the holders' doors announced at their region's 8 points by the
  test (the stand-in for their own announces, which wait for a dial-back's verdict): **RG1** `next` -> `ok step 1
  regions 12,14`, done <= 30 s, the cards found exactly the two region-14 holders', both `.card` in the head's folder;
  **RG2** steps 2, 3 and 4 -> regions 11,15 (done, none found), 10,16 (the two region-16 holders), 9,17; a fifth ->
  `none`; **RG3** `busy` right after an `ok`; `bad` for a cut line, an upper-case model and a block not wanted; the
  status of a wanted block never stepped: `step=0`; **RG4** `dir region drop` -> `ok N kept K` with N the cards the
  log says were taken, and N - K of them `.gone` (their `.card` gone) <= 2 s; the status then `step=0`.
- **As built (19 Nov 2026, mt-node v9.5n: tools\mt-link\out\mt-node-v95n.exe; patch tools\mt-link\patches\v95n-region.py;
  its runs gathered for the end):** `rgn::Blk` in mt-node.cpp (sans-IO: the ring, the points, the paced lookups, the Q
  budget, a core's wait, the answers by their own one-time key, the five steps by the host's hook, the caps, the 60 s,
  the lapse; its found lines and counts), `rgn::parse`, `rgn::core_cap`; the glue: `DirMeetReq::rg` (dir_meet_tick hands a
  region point's addresses to its step), dir_q_try's region answers before the cores', `dir_rg_tick` (every 0.1 s; the
  view's sync every 0.5 s: `dir_take` in, out unless the core's view holds it), dir_core_sync's cap 32 - n and its keep of
  a key a step holds, `dir region next|status|drop`, `dir status`'s DIRREGION, `dir drop` forgetting the step; the test
  switch MTD_TEST_REGION (in `dir_region`). The selftest's RG line; tools\mt-link\test\test_region.py (run_list's `region`,
  NEEDS v9.5n: tools\mt-link\patches\v95n-tests.py). Not built here: mt-block's half (the 40 ms trigger, the lines on
  MT_BLOCK_NODE_CTL: the block helper's, chain-spec 19.3).

### 5.1c The thin swarm's helper as an observer core, and a lone entry asked WHO (mt-node v9.5q; round 326, 19 Nov 2026; specified before its code)
- **The gap.** 5.1's thin swarm's helper (M1) was built in 03.5 as a member node of block b-1 that also wanted block b
  and found b's cards in its own store (the frame's flood carried every block's). Since 03.6 a node's frames are its own
  block's swarm's, and since 03.7 (and 5b.2) its store takes only its block's cards: the helper never held a card of
  block b, so it never announced b's points nor answered for b. D-07n (no reachable holder, one open observer of the
  previous block) joined 100 of 100 on dir-emu v2, 91 on v3, 0 from v4 on. And a newcomer whose search finds only the
  helper gets one entry a search (one IP, one `Q`, one card a Q's answer): when that entry refuses it, the search has
  nothing else, and backs off 30 s.
- **The rule.** The helper is **the observer core of block b on a device that holds block b-1** (03.8's head side: a
  DirNode of block b whose `member` is false), marked by its host, reachable as its device is (8d's PROVED, or its last
  dial-back): while R < 8 (the cards of its view with field 14) it announces block b's 16 points (not sampled) and
  answers a `Q` for them with one card of the view it observes (the key nearest by XOR to the `Q`'s E), as 5.1 says.
  A member node keeps its old rule (another block it wants: never since 03.6; named, unchanged).
- **A lone entry asked WHO.** A member whose search holds fewer than 2 entries asks `WHO` of an entry a `Q` gave it, at
  once (over the session its JOIN opens): up to 4 cards come back, 2 a network (5.1's WHO rule), each an entry after its
  five steps. A refusal by the first then finds the next at once (5a.3).
- **Failure cases:**

  | Case | Seen | Done |
  |---|---|---|
  | the helper's view holds no card of b yet | `cards_of` 0 | no announce until it holds one (its draw and TOPs fill it) |
  | b grows reachable holders (R >= 8) | its view's field 14 | the helper stops announcing and answering for b |
  | the entry asked WHO is silent | no WHO_CARD in the search | the search goes on as before (its points, then BACKOFF) |
  | a WHO_CARD with a card of another block, or one that fails its checks | its five steps | not an entry; its address not asked again for 10 min |
- **Measured (dir-emu, the prototype of this rule, seeds 1 and 2):** D-07n 97 of 100 joined within 30 s (p95 22-28 s);
  the misses: a strict newcomer whose first entry's relayed session took 7-17 s to open and then refused it, the next
  entry's session another relayed opening (1-20 s, 11.2): two in a row past 30 s, about 3% of the trials. The figure
  (99 of 100) is the founder's; this design does not reach it under 11.2's relayed openings (said, not tuned).
- **Invariant:** DIR-I12 unchanged (an entry from WHO is used only after its card's five steps); DIR-I35 unchanged.
- **Tests (written 19 Nov, NOT RUN but by round 326's emulator runs):** D-07n and D-07 on dir-emu v11 (D-07n's helper: an
  open device holding block 1, its observer core of block 0 marked); mt-node's selftest TN (a head core in memory marked
  as the helper, holding two cards of its block by GOSSIP: it announces its block's 16 points and answers a `Q` of one
  with one of the two cards; a member's first entry from a `Q` asked WHO and JOINed).
- **As built (19 Nov, mt-node v9.5q, dir-emu v11; tools\mt-link\patches\v95q-thin.py):** dir-proto.h: `meet_tick` and
  `answer_points` take the observer core's own block (`!c_.member`), `entry_take` asks a lone entry WHO, `thin_selftest`;
  dir-emu's D-07n builds the helper so. **Named, not built (as before):** the helper in mt-node (nothing marks a core
  `thin_helper` there; it needs the device's previous block's membership known to its head core).

## 5a. A swarm's membership (plan 03's round 03.6; specified 18 Nov 2026 before its code; decision 114's G.5 points)
*From one honest holder the swarm gives the rest and says within seconds who left (DIR-I1, D-03). SWIM (Das, Gupta,
Motivala 2002) probes any member from any member; home routers forbid that, so the probes run where the links stand:
HyParView's views (Leitao, Pereira, Rodrigues 2007), guarded, give each member a few standing sessions, and SWIM with
Lifeguard (Dadgar et al. 2018) runs over them with one change home routers force.*
- **No indirect probe, and why.** SWIM's PING_REQ asks other members to probe X for the accuser. A probe needs a
  session: X's other neighbours have one with X, the accuser has none with them, and opening one takes up to 20 s
  (02.15's DL1) where a probe has 200 ms; the only node that could introduce them is X, the node in doubt. So the
  indirect evidence is **the other neighbours' own direct probes**, triggered by a SUSPECT flooded at once over the
  overlay (the buddy rule), and an accuser proves it is X's neighbour by a **ticket** X signed. Lifeguard's dynamic
  suspicion and local health stay; its NACK goes with the indirect probe. The types 0x12 and 0x13 (PING_REQ, NACK of
  the first draft) are never used and never reused.
- **Swarm id** (the frames' header, 5.1): the first 8 bytes of BLAKE2b-256(`"DNILE-SWARM1"` | model (16) | first (u16)
  | last (u16) | region (u16)). **Named, still (decided 18 Nov, delegated):** the frames keep region 0's id (one swarm a
  block): the region's swarm comes with 03.1's SS8 (regions fixed after it), and the emulator models one swarm a block.
  A swarm exists only for a block of the model's layout (m9; **DIR-I31**): not checked in 03.6's code (the layout file
  is plan 04's 04.7; named), a member is in one swarm a block it holds (8 at most: 03.3).
- **Frames** (user 1 of the sealed datagram; type (u8) | swarm id (8) | body; numbers little-endian; a key is 32 bytes):
  | Type | Name | Body |
  |---|---|---|
  | 0x01 | JOIN | ttl (u8, ARWL = 6) \| the joiner's card (u16 length, bytes) |
  | 0x02 | FORWARDJOIN | ttl (u8) \| the joiner's card (u16 length, bytes) |
  | 0x03 | NEIGHBOR | priority (u8: 1 high = my active view is empty, 0 low) |
  | 0x04 | NEIGHBOR_REPLY | accepted (u8) \| when accepted, a ticket (73) |
  | 0x05 | DISCONNECT | nothing |
  | 0x06 | SHUFFLE | origin key (32) \| ttl (u8, PRWL = 3) \| n (u8 <= 8) \| n x key (32) |
  | 0x07 | SHUFFLE_REPLY | n (u8 <= 8) \| n x key (32) |
  | 0x08 | TICKET | a ticket (73): at every change of the giver's active view and every 60 s, to each active neighbour |
  | 0x09 | SELFQ | nonce (8): "what do you hold of me" |
  | 0x0A | SELFA | nonce (8) \| state (u8: 0 unknown, 1 alive, 2 suspect, 3 dead, 4 left) \| incarnation (u32) |
  | 0x10 | PING | seq (u32) \| m (u8) \| m events |
  | 0x11 | ACK | seq (u32) \| m (u8) \| m events |
  | 0x14 | EVENTS | m (u8 <= 4) \| m events: the flood, sent at once and forwarded once |
  A key in SHUFFLE is taken into the passive view only when the receiver holds a checked card of it (03.7's store;
  until 03.7 the frame's view); a key with no card is dropped.
- **The ticket** (G.5 (b): the degree rides in it): `time (u64 unix ms) | degree (u8: the giver's active view, its
  size) | sig (64)` by X over `"DNILE-NB1"` | X's key (32) | the holder's key (32) | time | degree: 73 bytes. X gives
  one to each active neighbour when the link is made (in NEIGHBOR_REPLY, or a TICKET right after) and again at every
  change of its view and every 60 s; a ticket is valid 180 s. Only a ticket holder may accuse X; X's DISCONNECT, and
  no renewal, end that right.
- **Events** (each signature over `"DNILE-EV1"` and every byte of the event before it):
  - ALIVE `1 | key (32) | incarnation (u32) | time (u64 ms) | degree (u8) | refutes (32: the accuser it answers, zeros
    if none) | sig (64)` by key: 142 bytes (**v9.6g, 5a.16 (1):** the degree byte's bit 7, `cut`, says that X cut the accuser
    `refutes` names off by 5a.8; the degree is bits 0-6);
  - SUSPECT `2 | subject (32) | incarnation (u32) | accuser (32) | time (u64) | the accuser's ticket from the subject
    (73) | sig (64)` by accuser: 214 bytes; DEAD `3 |` the same: 214 bytes;
  - LEAVE `4 | key (32) | incarnation (u32) | time (u64) | sig (64)` by key: 109 bytes.
- **The flood** (C3 1): a node that signs, or first accepts, a SUSPECT, a DEAD, a LEAVE, or an ALIVE of a higher
  incarnation than it held (a refutation, a joiner's, a wake's, a self-check's: decided 18 Nov, delegated) sends it at
  once in an EVENTS frame to every active neighbour but the one it came from, and to the heads it serves (03.8's
  observers; until 03.8 the frame's subscribers); each node forwards an event once (its seen set by (kind, subject,
  incarnation, accuser), kept 10 minutes; **v9.6d, 5a.15 (2b):** a SUSPECT, DEAD or LEAVE seen 30 s or more before and sent
  again is answered with the ALIVE that beats it, if one is held, and nothing more).
  **Piggyback** on PING and ACK (repair): the newest events first, each
  2 x ceil(log10(S + 1)) times, **at most 6 events and 1,200 bytes a frame** (G.5 (a): at most 5 SUSPECTs or DEADs).
- **States of a member, as one node sees it:** UNKNOWN -> ALIVE(inc) -> SUSPECT(inc) -> DEAD, or LEFT. An ALIVE with a
  higher incarnation beats SUSPECT and DEAD of a lower one (**v9.6g, 5a.16 (5):** mt-swarm.h too: before it, a first-seen ALIVE
  of the incarnation suspected cleared a SUSPECT); DEAD and LEFT are kept 10 minutes (a late ALIVE of the same
  incarnation is refused: SWIM's rule) and then forgotten. Only X raises X's incarnation (its ALIVE is X-signed:
  **DIR-I14**).
- **The incarnation** (m2): X reads `<dir>\inc`, raises it by one and writes it back at every start, every JOIN (**v9.5r,
  5a.4: no longer at a JOIN**) and every gap in its tick longer than 5 s (a wake from sleep: its own probe state is cleared and nobody is suspected
  from timers that ran before the gap); also at a refutation and a self-check that found it suspected. **Named, not
  built:** LEAVE at the system's suspend notice (Windows `PowerRegisterSuspendResumeNotification`, macOS IOKit's
  `IORegisterForSystemPower`: NOT VERIFIED for a console program); until then a closed lid is a crash, then a wake.
  **As built (round 433; open item G.26 (e): not a fault):** mt-node's `<dir>\inc` follows the swarm's own incarnation: the
  swarm's hook `inc_raised` writes the file at every raise (the start, a wake, a refutation, a self-check that found it
  suspected, 5a.16's cut); since v9.5r (5a.4) a JOIN raises nothing, so the file is not raised at a JOIN: by design (the short
  view's JOINs every 5 s raised it and told only their contact). tools\mt-link\test\test_invite.py's IV2 checks it on a real
  node: the same `inc` before and after its JOIN, `D\inc` holding it, one more at its next start.
- **The timers** (start values; 03.1's runs fix them; every one an option of dir-emu.exe): the protocol period T =
  500 ms; the probe timeout 200 ms (over a relayed session 2 x its trip + 200 ms; **v9.5r, 5a.4: over a direct one its
  trip + 200 ms, and a second PING before a SUSPECT**; **v9.6g, 5a.16 (3): a third**); the local health multiplier LHM
  0..8: +1 when a probe of this node failed and its target was then refuted alive (the fault was here), +1 at a
  refuted suspicion of itself, -1 at each successful probe; a probe whose target was then confirmed DEAD changes
  nothing (a real crash says nothing of its probers); the period and the probe timeout are multiplied by (LHM + 1)
  (**v9.6h, 5a.17:** a probe's last PING waits for its target's own answer time once that target answered late, 3 s at most).
  Suspicion timeout `max(Tmin, Tmax - (Tmax - Tmin) x log(C + 1) / log(K + 1))`, Tmin = max(2 s, 4 x log10(S) x T),
  Tmax = min(6 x Tmin, 20 s), K = max(1, min(3, degree - 1)), C the confirmations so far (the accusers less one, each
  by another ticket holder), S the members this node holds ALIVE or SUSPECT, plus one; **DEAD at once when C = degree
  - 1 and degree >= 3** (every other ticket holder confirmed; **v9.6g, 5a.16 (4): never sooner than 2.5 s (1.5 s since v9.7b, 5a.18) after the node took
  the member SUSPECT**), the degree **the freshest accusing ticket's** (G.5 (b)); **round 944, 5a.27 (off by default):**
  with `short_one_s` set, one holder short (degree >= 4, C = degree - 2) DEAD max(short_one_s, the floor) after the SUSPECT;
  with degree 1 or 2 nobody can confirm, and DEAD waits for Tmax. HyParView: active 5, passive 30, ARWL 6, PRWL 3, a
  shuffle every 10 s with 3 active and 4 passive keys, **half of the passive keys sent chosen from the node's own store
  by BLAKE2b(its key | the hour)**, not from what others sent (M2). **An active view below 5 fills itself** (decided 18
  Nov, delegated: HyParView promotes only at a failure, and a JOIN never evicts, so a view could stay short): every
  2 s a NEIGHBOR to one passive key (priority high when the view is empty, low otherwise).
- **The probe cycle** (each node each period): the next active neighbour in a shuffled round-robin; PING (carrying any
  SUSPECT about the target: the buddy rule, so X refutes at once). No ACK by the timeout: over a relayed or repathing
  session the node first reads the link's path state (02.15's change 10) and, while the link repaths, probes again
  next period (C3 6); else, holding a valid ticket of X, it signs SUSPECT(X) and floods it. **The buddy probe** (C3 2):
  a node that holds a valid ticket of X and receives SUSPECT(X) probes X at once with the SUSPECT inside: an ACK, and X
  refutes (ALIVE inc + 1 with `refutes` set, flooded); no ACK, and the node signs its own SUSPECT (a confirmation),
  flooded. **A DEAD has no authority by itself** (G.5 (c)): a received DEAD counts as its signer's accusation, and each
  node reaches DEAD by its own rule (C = degree - 1, or its suspicion timeout) from the accusations it holds, so a
  lost DEAD changes nothing and a forged one decides nothing; a ticket holder that reaches DEAD by its rule signs and
  floods its DEAD. X leaves the active views and is replaced from the passive ones.
- **Accepted from others:** a SUSPECT or DEAD counts only with a ticket of its subject valid at its time (signed by X,
  naming the accuser, at most 180 s old), at most one an accuser a subject a 10 s; **from one accuser at most 2
  SUSPECTs in 10 s and 1 DEAD a minute are forwarded** (G.5 (c): more are counted where they land, never passed on).
  **A refuted accuser** (M2): an accuser named in `refutes` by two ALIVEs of X within an hour (signed: every node
  counts the same) is disconnected by X (no new ticket), and its SUSPECTs about X are neither counted nor forwarded for
  an hour (**v9.6g, 5a.16 (1), (2):** X cuts by 5a.8's share, and the others void an accuser only on X's flag in its refuting
  ALIVE; two refutations alone void nobody; **v9.7q, 5a.21:** an accuser flagged by three subjects is voided about every member,
  and a subject raises nothing for an accusation nobody took). A LEAVE (X-signed) removes X at once: the goodbye of D-03. **DIR-I32**: a SUSPECT
  or a DEAD counts only with a valid ticket of its subject, and an accuser refuted twice in an hour counts nothing about that
  subject for an hour (**restated by 5a.8 and by 5a.16**).
- **The view's guard** (M2): a JOIN never evicts: the contact takes the joiner only into a free active slot, else
  forwards it (FORWARDJOIN); a NEIGHBOR is accepted only while the view keeps at most 1 neighbour a network (NET, the
  link's) and at most 2 young keys of 5 (03.3: until 03.3's weights file, no key is young in mt-node: named); a low
  NEIGHBOR only into a free slot, a high one evicts the newest neighbour when the view is full (**v9.5x, 5a.11 (3): the newest
  whose leaving lets the guard take it; refused only when none does**); a passive entry is
  kept only with a checked card, at most 4 a network. **The self-check:** every 60 s a member sends SELFQ to one member
  chosen by BLAKE2b(its key | the minute) from its store outside its active view, over a short contact (02.15's change
  3); on SELFA "suspect" or "dead" it raises its incarnation and sends the new ALIVE to that member, which floods it (a
  member whose five neighbours all lie is ALIVE again within a minute where the member asked holds the death; round 702:
  a death held at some honest members only waits for a self-check that meets one of them, so SW5 measured 2 of 7 deaths
  answered within 62 s at the 60-s period and 6 of 7 at 30 s: section 16's SW5 row decides the period and a repeat).
- **Heads** (until 03.8): a member sends every event it floods to the heads it serves too; a head runs the same member
  table from them (no probe, no ticket of its own): a card whose member is DEAD or LEFT by that rule leaves its view
  (D-03's crash half reaches the heads by it).
- **S-05 (a key at two places, m3): named, not built.** mt-node keeps one session a key (a new handshake from a known
  key moves the session: the link's roaming), so a key that moved is followed by the link and "both answer a fresh
  PING" cannot be seen; TWO-PLACES (P13) and SW3 wait for a link that keeps two sessions of one key.
- **The directory's sessions and the link's KEEP** (G.5 (d)): a datagram-only session (a short contact, a directory
  stranger) with no stream open sends its KEEP every 25 s, not every second, and the link does not repair it on its
  own (no QUIET at 2 s of silence; DOWN after 60 s without a packet as before): SWIM is its failure detector.
- **Failure cases:**
  | Case | Seen | Done |
  |---|---|---|
  | a member crashes | the probes of its ticket holders fail | SUSPECT flooded, buddy probes, DEAD when every other holder confirmed (1-2 s), else at the suspicion timeout (<= 20 s) |
  | a member is slow, not dead (Lifeguard's case) | its probes fail and their targets are refuted alive | its LHM rises: it probes and suspects less; no false DEAD from a slow prober |
  | a hostile member suspects honest ones | its SUSPECTs | counted only with a ticket of X; X refutes with inc + 1; refuted twice in an hour: cut off for an hour; 2 a 10 s forwarded |
  | X's five neighbours all hostile and all accuse it | X is DEAD at the others | X's self-check finds it within 60 s and its new ALIVE is flooded by the asked member (SW5) |
  | five hostile JOINs at one contact | its view is full | forwarded, never evicting; the network and young caps hold (SW4) |
  | a forged ALIVE for a dead X, or a replayed old one | the signature; the incarnation | refused (DIR-I14); ignored |
  | a SUSPECT or DEAD without a valid ticket | its check | ignored, not forwarded |
  | a forged DEAD | its signature, its ticket | ignored; a valid one only counts as one accusation |
  | a probe over a relay while the link repaths | the path state | no accusation until the link has tried another path |
  | the swarm split in two (P44) | DEADs across the cut | each half goes on alone; after the cut heals, passive keys are dialled every shuffle and every 2 s while a view is short, and the halves join; 60 s |
  | a member's active view empties | no neighbour | NEIGHBOR priority high to passive keys, then the search (5.1: WHO, the cache, the DHT's entries) |
  | X restarts, or wakes from sleep | its own start or a tick gap > 5 s | its incarnation raised and a new ALIVE; its timers cleared |
  | a key at two places (S-05) | (one session a key in mt-node) | named, not built |
- **Invariants:** DIR-I1 (section 8); **DIR-I14** a member's state is raised (ALIVE) only by its own signature;
  **DIR-I15** an honest member declared DEAD falsely is ALIVE again everywhere within 2 s of hearing its refutation;
  **DIR-I16** while two honest members of a swarm can reach each other through honest members, every honest member
  keeps an active view of at least one; **DIR-I31** a swarm exists only for a block of the model's layout (named:
  unchecked until 04.7's layout); **DIR-I32** (above).
- **Tests** (directory-spec 11; written, gathered for the end): D-01, D-03 (both halves), D-04, D-06, P44, I2 (the
  flood's bytes counted), and SW1 (20% liar-suspect, 600 members, 60 min: no honest member DEAD at an honest member for
  more than 30 s; false DEAD <= 5 an hour; DIR-I2 at every member), SW2 (5% members 2 s slow: false DEAD <= 1 an
  hour), SW4 (50 hostile JOINs in a minute at one contact: its view keeps >= 3 honest neighbours, never two of one
  network), SW5 (X's five neighbours hostile, all accusing it: X ALIVE again at every honest member <= 62 s), SW6 (a
  crash of a member whose other neighbours are honest: DEAD at every member <= 2 s p95), SW7 (a node's tick stopped
  20 s: no SUSPECT from it in its first period after, its incarnation raised by one); mt-node's selftest SW (below).
  SW3 waits (S-05).

### 5a.1 As built (18 Nov 2026: 03.6's code; its runs gathered for the end)
- **tools\mt-dir\mt-swarm.h** (new; sans-IO, no clock): `struct SwarmConf` (every timer and bound above, each an option of
  dir-emu.exe), `class Swarm`: the active and passive views and their guard, the tickets given and held, the member
  table, the flood's seen set, the piggyback queue with its counts, LHM, the probe cycle, the buddy probe, the
  suspicion timers, the per-accuser budget, the refuted accusers, the self-check, the incarnation (the host keeps it:
  `inc_raised`), the heads' table. Its host hooks: send, sign, verify, a key's network and youth, a key's path state
  and round trip, a key's card (the store).
- **tools\mt-dir\dir-proto.h**: one Swarm a DirNode; the frames 0x01-0x14 to it; an entry gets the JOIN (the frame's
  `J` gone); a member's card flooded to its active view; the subscribed heads get the events; DEAD or LEFT takes a
  card out of the view (EV_CARD_GONE "dead" / "left"); `leave()` signs a LEAVE.
- **dir-emu v3**: the signatures are a stand-in (BLAKE2b-512 of a per-key secret and the message: the emulator's
  hostile nodes never forge; named); `--period-ms --probe-timeout-ms --suspicion-max-s --fanout --passive
  --shuffle-s --selfcheck-s --slow`; the cases SW1, SW2, SW4, SW5, SW6, SW7.
- **mt-node v9.5c** (tools\mt-link\patches\v95c-swarm.py): the signatures by the device key (Ed25519, dn-sign.h); `<dir>\inc`
  (read, raised by one, written at every start and every raise); a key's network as its session's address (`dc_net_of`)
  and its path from the session (relayed when its address is a relay's); G.5 (d)'s KEEP every 25 s and no QUIET for
  idle datagram-only sessions; the selftest's SW line (a 5-node swarm in memory). **Named, not built here:** the suspend
  notice's LEAVE; S-05; the young keys (03.3's weights file); **a --peers partner as a swarm neighbour** (found while
  building: its frames come under its link key, its events under its device key, and nothing binds the two: a card
  naming its link key proves nothing; it answers `WHO`, it is not JOINed; a partner by card is); DIR-I31's check (plan
  04's 04.7 layout).
- **Found while building, decided (delegated, 18 Nov):** an accusation of an older incarnation of ourselves is not
  refuted again (SWIM; else a woken node's incarnation rises twice: SW7); a member heard ALIVE (its own signature) is a
  passive candidate (HyParView's passive view fills from the swarm's own signed events, not only from shuffles); an
  accuser we cut off is refused a NEIGHBOR or a JOIN for the hour too (else it is linked again at once); a refutation is
  also sent back to the node that delivered the accusation (two halves of a split meet again through the passive
  check, P44); a joiner still alone 1 s after its JOIN sends its contact a NEIGHBOR high (a JOIN never evicts, so a full
  swarm could not take a newcomer otherwise); a card of a member DEAD or LEFT is kept apart (`stale`), out of the view,
  for its passive entry, and comes back with its ALIVE.

### 5a.2 Who may take a slot: a checked card of the block first (mt-node v9.5o; the audit of 19 Nov 2026, finding 1; specified 19 Nov before its code)
- **The gap.** 3a.1 and its failure table say a JOIN or a NEIGHBOR is taken only from a card that checked and holds field
  6, and a day or observer key is never a swarm member or an accuser. The code called the host's `card_in` for a JOIN and
  did not look at what it did: a JOIN whose card was refused, or whose card was another block's, still got a free
  active slot, a signed ticket and its card forwarded to every neighbour; a NEIGHBOR was judged by the view's guard
  alone, and a high one evicted a neighbour. So a key with no checked proof, or a cheap observer card, could join
  swarms, hold tickets (the right to accuse, DIR-I32) and push honest neighbours out: it skipped the identity cost the
  Sybil limits (DIR-I30) rest on.
- **The rule.** A node takes a key into its active view (and so gives it a ticket) only when it holds a **fresh checked
  card of that key for this swarm's block**: in its store (5b) or among its kept cards of members DEAD or LEFT, its
  field 6 this block's, not gone, not past its time ("a member's card", the host's hook `member_card`):
  - **JOIN:** the card it carries is given to the host's check first (its five steps; a card without field 6, such as
    a day or observer card, is refused there; another block's card is not this store's: 5b.2); then, without a member's
    card of the joiner, nothing: no slot, no ticket, no FORWARDJOIN, no reply. A card whose proof waits its turn (03.3's
    one Argon2id worker): the JOIN is dropped, not kept; the joiner's next try (its contacts in turn, 5 s each) finds the
    card checked by the proven set (named, decided: one JOIN a key is not worth a queue).
  - **FORWARDJOIN:** as before (a member's card of the joiner, else nothing of it is used), now by the same hook.
  - **NEIGHBOR**, low or high: from a key with no member's card here, NEIGHBOR_REPLY 0 (refused), never an eviction
    and never a passive entry; with one, the view's guard as before (M2, DIR-I30).
  - **NEIGHBOR_REPLY** is taken only from a key this node asked (unchanged): a passive key (it holds its card: 5a) or the
    contact of its own JOIN (an entry whose card it checked, 5.1, or a contact its host gave).
  - Every refusal is counted (`join_refused=`, `nb_refused=` in `dir status`), never logged a frame each.
- **Failure cases:**

  | Case | Seen | Done |
  |---|---|---|
  | a JOIN with a day or observer card (no field 6) | the host's check refuses it | dropped: no slot, ticket, forward or reply |
  | a JOIN with a card whose proof is false, expired, or signed by another key | the five steps | as above |
  | a JOIN with another block's card of the joiner | 5b.2: not this store's | as above |
  | a JOIN whose card's proof waits its turn | the check says "wait" | dropped; the joiner's next try in 5 s finds it checked. **Measured (round 435, open item G.19 (d); test_invite.py's IV3, two members with kind-2 proofs at d 1): both active views 0.35-0.38 s after the invitation in 3 of 3, as kind 1's 0.28-0.42 s: the check (one Argon2id of 64 MiB, its cost the same at any d) came before the JOIN was read; the drop and the 5-s retry did not occur (a bound, kept)** |
  | a NEIGHBOR (high) from a key with no member's card here | `member_card` | NEIGHBOR_REPLY 0; nobody evicted |
  | a NEIGHBOR from a key whose card lapsed or went to `stale` lapsed | not fresh | refused as above; its new card brings it back |
  | a member whose card was taken, then lapses while it is active | (its slot stands; its ticket renewals go on) | named: the slot is judged at taking; a lapsed card leaves the store and the 5c views, and the member's re-issue (every 30 minutes, an hour's life) keeps an honest one fresh |

- **Invariant DIR-I38:** every key a node took into its active view (so every holder of its ticket, every accuser it can
  be named by, every dial-back voter of 13) was, when taken, the key of a fresh checked card of the swarm's block in its
  store, or the contact of its own JOIN; no day or observer key is ever a swarm member or an accuser.
- **Tests (written 19 Nov, NOT RUN: gathered for the end):** mt-node's selftest JN (a DirNode in memory: a JOIN with an
  observer card, a NEIGHBOR high from a key with no card: refused, nobody evicted; a JOIN with a member's card answered with
  a ticket; a NEIGHBOR high from a key whose card came by GOSSIP taken); dir-emu's NEW JG1 (a swarm of 200 and 5 heads, 10
  `day-join` nodes of 3 networks JOINing and NEIGHBORing honest members with observer cards every 12 s for 10 minutes: no
  honest member ever holds one in its active view; every honest member's active view at least 3 at the end).
- **As built (19 Nov, mt-node v9.5o, dir-emu v9; tools\mt-link\patches\v95o-join.py):** mt-swarm.h: the hook
  `member_card` (unset: `has_card`, the swarm's own selftest), `may_member`, the gate at JOIN, FORWARDJOIN and NEIGHBOR,
  `n_join_refused` and `n_nb_refused`; dir-proto.h: `member_card` (a fresh card of this block in `view_` or `stale_`),
  the frame's time set before the swarm reads it, the counters in `stat`, `join_selftest`; the stand-in card's `obs`
  (an observer card: the emulator's check refuses it, as mt-node's refuses a card without field 6) and dir-emu's
  `day-join` hostile switch and case JG1.

### 5a.3 A swarm that starts at once, and a joiner's path (mt-node v9.5q; round 326, 19 Nov 2026; specified before its code)
- **The gap (measured on dir-emu v10, the cases' own worlds).** 5a's member JOINs one contact, and only while its active
  view is empty; a member that another JOINed first never JOINs at all. When a swarm's members start within seconds of
  each other (every case's world: 200 members publishing within 10 s, each with 8 members of the swarm as its cache),
  the views make a sparse forest: 93 components at 11 s (D-04, seed 1), and after a minute still 7 (seed 1: 17 of 190
  members outside the main one) and 14 (seed 2: 59 of 191), the same at 590 s: nothing merges them (the shuffle, the
  fill and the passive check stay inside a component). A card of a member outside the main component reaches only its
  own, so no head observing the main one ranks it: D-04 0 of 600 checks right, D-05 0 of 470, D-06 5 of 310, P44 0 of
  100; D-03's crash half never gone at some heads. And a joiner's path: in D-07 every late joiner (21 of 21) was
  refused once by the contact of its JOIN (its high NEIGHBOR met the view's guard) and then waited the rest of 5 s; its
  FORWARDJOIN's walk ends offered it slots by NEIGHBOR, and 5a.2's gate refused each one (0 to 83 a joiner), the joiner
  holding no card but its entries'.
- **A short view JOINs its contacts.** A member whose active view holds fewer than 5 JOINs, at most one every 5 s (the
  JOIN's own wait), the next of its contacts (its cache's members, its entries) **whose card it does not hold** (neither
  in its store nor kept for a member DEAD or LEFT), that is not its neighbour, each contact once a start. A contact whose
  card it holds is in its component already (5b spread it there): in a swarm that is one, the rule sends nothing. Alone,
  as before: its contacts in turn, 5 s each. Every such JOIN raises the incarnation (m2) as any JOIN.
- **A refusal is an answer.** A joiner alone whose JOIN's contact answers its NEIGHBOR high with NEIGHBOR_REPLY 0 (the
  guard, or the contact's refusal of a key without a member's card) JOINs its next entry or contact at once; the 5 s are
  the wait for a silent contact, not for one that said no.
- **The joiner's NEIGHBOR high 1 s after its JOIN, on its own clock** (it went at the view's next fill: 1 to 3 s after).
- **A NEIGHBOR may carry its sender's card** (frame 0x03: priority (u8) | the sender's card (u16 length, bytes); the
  priority alone as before). It does where its receiver may hold no card of the sender: the walk end's NEIGHBOR to a
  joiner (FORWARDJOIN at ttl 0 or a short view) and the joiner's NEIGHBOR high to its contact (which may arrive before
  the JOIN that carried the card: messages are not ordered); the fill's NEIGHBOR to a passive key does not (the key is
  passive because its card is held, and the swarm spread ours) (**wrong among mutes, round 339: a member whose neighbours are
  all mute holds no card of ours, and refused 139 fill offers in SP1 at 20% mute; v9.5w, 5a.10: every NEIGHBOR carries it**). The receiver gives a carried card to the host's check
  first (its five steps; the card must name the sender, as a JOIN's), then 5a.2's gate as before: a NEIGHBOR is still
  taken only from a key whose member's card is held, now possibly the one it carried. A v9.5p node reads the priority
  and ignores the rest; a NEIGHBOR without a card from one is read as before.
- **Failure cases:**

  | Case | Seen | Done |
  |---|---|---|
  | the swarm's members start together | short views; contacts whose cards are not held | each JOINs such a contact every 5 s until its view is full: one component by 70 s (D-04's world: seed 1 two at 30 s, seed 2 one) |
  | a contact offline | no answer to the JOIN | the next one after 5 s (the dial fails: nothing is delivered) |
  | the JOIN's contact refuses the joiner's NEIGHBOR high | NEIGHBOR_REPLY 0 | the next entry or contact at once |
  | a walk end offers a slot to a joiner that holds no card of it | its NEIGHBOR's card | checked by the host, then the gate |
  | a NEIGHBOR's card names another key, is refused, is an observer's or another block's | the check, the name | nothing of it used; the gate refuses as before (NREPLY 0), counted `nb_refused` |
  | an island whose members' views are all full before any reaches a contact outside | nothing | **named:** it never merges (a JOIN from a full view would need an eviction, which M2 forbids); not seen in the emulator's cold starts; the meeting points (5.1) are the way out when one exists |
- **Invariant NEW DIR-I44:** a member whose active view is short and whose cache names a member whose card it does not
  hold sends that member a JOIN within 5 s times the contacts before it; a member whose view is not empty never JOINs a
  contact whose card it holds. DIR-I38 unchanged: a key enters an active view only with a member's card held, carried or
  not.
- **Tests (written 19 Nov, NOT RUN but by round 326's emulator runs: gathered for the end):** D-03, D-04, D-05, D-06,
  D-07 and P44 again on dir-emu v11; mt-node's selftest CJ (a member in memory: a short view JOINs only a contact whose
  card it lacks, 5 s apart, each once; a joiner refused by its contact JOINs the next at once; its NEIGHBOR high 1 s
  after its JOIN carries its card; a NEIGHBOR carrying a member's card from a key with no card held takes a slot; one
  carrying an observer card, or a card naming another key, refused).
- **As built (19 Nov, mt-node v9.5q, dir-emu v11; tools\mt-link\patches\v95q-swarm.py):** dir-proto.h:
  `member_join_tick` (the short view's JOINs, `joined_to_` cleared at a restart), the swarm's note 5 (the next entry at
  once), `msg_wire` counts a NEIGHBOR's card, `sjoin_selftest`; mt-swarm.h: the refusal's note, the joiner's NEIGHBOR
  high on its own clock, `nb_body` (the priority and our card), a NEIGHBOR's carried card to `card_in` before the gate.

### 5a.4 The membership over real trips and lost datagrams (mt-node v9.5r; round 328, 19 Nov 2026; specified before its code)
- **The gaps (measured on dir-emu v11b and its round-328 diagnostic copies, the cases' own worlds; 11.2's network).**
  (1) **The probe's timeout was 200 ms on a direct session**, while 11.2's one-way trip across regions is 60-150 ms (a
  round trip of 120-330 ms): every probe of a neighbour in another region failed. SP4's two swarms of 200 (no loss, 120 s)
  made 490 and 378 SUSPECTs and 458 and 565 DEAD declarations of members that never left (seed 2); with every trip set
  to one region's (`--delay-ms 5-40,5-40`) none. A false DEAD takes a card out of every view it reached: SP4's key of
  two blocks was DEAD in swarm 1 at 58 s and no head ranked its card again.
  (2) **One lost datagram was a SUSPECT flooded to the whole swarm** (and the refutation after it): at 1% loss SP4's swarm
  of 200 made 812 SUSPECTs in 120 s, at 5% (SP3's) 3,098; SP3 (600 members) ran 34 minutes on v11b, and a diagnostic
  copy with (1)'s fix but not this one held 5.7 GB when it was stopped.
  (3) **A link one end no longer held stayed one-sided** (a NEIGHBOR_REPLY, a DISCONNECT lost; a false DEAD at one end):
  5b pushes only along the pusher's active view, so a member that nobody else holds hears nothing until the minute's
  SYNC. At 5% loss (SP6, 200 members, seed 1) 176 of 884 active links were one-sided and one member had none inbound: it
  never had the EXEV within 10 s.
  (4) **An accusation of an older incarnation was not answered**, on the rule that the node's higher incarnation was
  flooded already; but a JOIN raised the incarnation (m2) and told only its contact, and 5a.3 makes a short view JOIN
  every 5 s. At 1% loss (SP4, seed 1) one SUSPECT of incarnation 3 of a member at 4 went unanswered and the member was
  DEAD at all 200 members from 82 s on, online throughout. The self-check raised again for what another held of an
  older incarnation, so SW7's woken node rose by two.
  (5) **A head held a restarted member DEAD after its new card came**: its new ALIVE went only to the observers whose
  TOPs listed it then (none: its card was out), the head took the member's newer card into its view while its table
  still said DEAD of the old incarnation, and ignored every accusation of the new one (a DEAD state takes no SUSPECT).
  AV2 (seed 1): the flapping holder's second crash never left the head's view; AVAILABLE again at 390.5 s while it flapped.
- **The rules.**
  - **The probe's timeout is the session's own trip plus 200 ms** (the link's measured round trip: `rtt_of`); over a
    relayed session twice its trip plus 200 ms, as before; 200 ms when no trip is known; both times (LHM + 1).
  - **A probe is two PINGs:** no ACK by the timeout, the PING again at once (its own timeout); no ACK to that either,
    then SUSPECT (or the buddy rule's confirmation). A datagram lost is not a death; a crash costs one timeout more.
    (**v9.6g, 5a.16 (3): three PINGs**, so that the others' rule may follow X's own cut without loss's false accusations
    flooding.)
  - **A link is held by both ends (NEW DIR-I45):** a member that receives a PING from a key not in its active view ACKs
    it as before and then, once a key every 2 s, either asks it NEIGHBOR (low; the view short, the guard and 5a.2's gate
    allowing, the key not cut off nor LEFT: the other end, holding us, answers with its ticket) or sends it DISCONNECT
    (the other end drops us from its active view, keeps us passive and fills). A passive check's PING meets the same
    answer: a NEIGHBOR when both views are short (a fill), a DISCONNECT that its receiver ignores (not its neighbour).
    **Not a fault (round 433; open item G.26 (d)):** the receiver ignores it by rule, not by loss: a DISCONNECT takes effect
    only from a key of the receiver's own active view (mt-swarm.h's `F_DISC`), and the sender of a passive check holds us in
    its passive view, so there is nothing to drop; the passive entry stays (it is checked again at the next passive check),
    and the relinking side keeps its full view. The cost is one header-only datagram (the frame's type and its swarm id, 9
    bytes before the link's seal) for a passive check that reaches a member whose view is full: a member sends one passive
    check a shuffle (`shuffle_s`, 10 s), and `relink` answers a key at most once in `fill_s` (2 s). Telling the passive
    check's PING from a probe's, to answer it with nothing, would need a flag on every PING (a wire change for one datagram).
  - **An accusation of an older incarnation is answered** by the node's current ALIVE (no new raise), naming the accuser,
    flooded and sent back as a refutation is; **a JOIN raises nothing** (m2's "every JOIN" withdrawn: the start and the
    wake raise, and a refutation answers whatever another holds); the self-check raises only when the state it is told
    is of the node's own incarnation or a later one, else sends its current ALIVE.
  - **A newer card revives:** a node that holds a key DEAD or LEFT and takes a card of it newer than the one it held at
    that death, issued after it, holds the key ALIVE again (its incarnation as held, its accusations cleared): the card
    is the key's own signed word (DIR-I14 unchanged), so the accusations of its new incarnation count again.
- **Failure cases:**

  | Case | Seen | Done |
  |---|---|---|
  | a neighbour in another region (a trip of 120-330 ms) | its ACK after 200 ms | no accusation: the timeout is its trip + 200 ms |
  | one PING or its ACK lost (loss) | no ACK by the timeout | a second PING; SUSPECT only when it too goes unanswered |
  | a crash | two unanswered PINGs | SUSPECT one timeout later than before (SW6: below) |
  | a NEIGHBOR_REPLY or a DISCONNECT lost, a false DEAD at one end | the other end's PINGs over a link not held | NEIGHBOR (room) or DISCONNECT: both ends agree within one probe cycle |
  | a SUSPECT of an older incarnation (a JOIN's raise unknown to the accuser, a late one) | its incarnation | the current ALIVE flooded, naming the accuser; no raise |
  | a member restarted (a new card) at a node that missed its ALIVE | the newer card, issued after its DEAD | ALIVE again there; its next crash counts |
- **What it costs:** a crash is DEAD one probe timeout later. SW6's "DEAD at every member <= 2 s p95" is not met by these
  rules on 11.2's network (round 328: p95 4.4 s, seeds 1 and 2; 2.9 s on v11b, whose 200 ms probes accused every
  cross-region neighbour): **decision 152** (19 Nov, delegated) makes SW6's figure 5 s p95, D-03's for the same crash.
- **Invariant NEW DIR-I45:** an active link one end dropped is dropped or taken back by the other within its next probe
  of it (one probe cycle, 5 x T at most, plus one datagram's loss).
- **Tests (written 19 Nov, NOT RUN but by round 328's emulator runs):** SP3, SP6, SW6, SW7, SP4, AV2 and the D cases again
  on dir-emu v12; mt-node's selftest SY (members in memory: a PING from a key outside a short view answered by an ACK and a
  NEIGHBOR, from one outside a full view by a DISCONNECT; a probe of a neighbour with a 300 ms trip sends its second PING
  at 0.5 s and its SUSPECT only at 1.0 s; a JOIN raises nothing; a SUSPECT of an older incarnation answered by the
  current ALIVE naming its accuser, the incarnation unchanged, one of the current incarnation by a raise) and RV (a member
  holding a key LEFT takes its newer card and holds it ALIVE; an older one stays apart).
- **As built (19 Nov, mt-node v9.5r, dir-emu v12; tools\mt-link\patches\v95r-swarm.py):** mt-swarm.h: `SwarmConf::probe_tries`
  (2), the probe's timeout by `rtt_of` for every session, `Probe::tries` and the second PING, `relink` (its counters
  `n_relink_nb`, `n_relink_disc`), `refute`'s current-ALIVE answer (`n_realive`), `join` without a raise, the
  self-check's raise only for its own incarnation, `revive` (`n_revived`), `link_selftest`; dir-proto.h: `take` revives a
  key of `dead_seq_` on its newer card, `revive_selftest`.

### 5a.5 The goodbye: said by mt-node, and said to the heads that measured the member (mt-node v9.5s; decision 153; round 329's helper, 19 Nov 2026; specified before its code)
- **The gaps.** (1) **mt-node never said a goodbye** (found reading its code for (2)): nothing in it calls DirNode's
  `leave`. A core that stops holding its block (its published card GONE, a run's cores left: `dir_core_gone`) and a node
  told `quit` drop their card in silence, though 10.4's table ("GONE; 03.6's LEAVE or SWIM's DEAD later"), 14.7's ("its
  LEAVE is 5a's") and the code's own comment say a LEAVE goes. Every head learns such a member's going by SWIM's DEAD
  (D-03's crash figure, 5 s p95) or by the card's time; D-03's goodbye half (0.5 s) tested a LEAVE that only the
  emulator sent. (2) **A goodbye reaches a head through the flood only**: the LEAVE goes to the member's active view and
  to the observers whose TOPs hold its key; a head that ranks it through other sources hears it when the flood reaches
  one of its three sources, plus that source's UPDATE (3 to 5 hops of 11.2's trips). D-03 on dir-emu v12c (round 328,
  seeds 1 and 2): 49 of 50 goodbyes gone at every head that ranked the member within 0.5 s; the 50th at one head at 0.509
  and 0.525 s.
- **The rules.**
  - **mt-node says the goodbye:** a core that stops holding its block sends its LEAVE (5a's, signed, unchanged) before
    it stops; `quit` sends every held core's LEAVE before the link's own goodbye. At `quit` a datagram for a key with no
    session up is dropped, never queued nor dialled (counted `dir_bye_unsent`): the process ends at once and a dial
    could not finish.
  - **A member remembers who measured it:** each key whose MPING it answered (5c's 4 a key a second), with that MPING's
    time; 32 keys at most, the oldest out; cleared at a restart. A head measures every key it ranks once in 9 minutes
    (5c's `meas_again_s`), so the keys of the last 10 minutes are about the heads that rank the member.
  - **Its goodbye goes to them too:** its own LEAVE also goes, as an UPDATE (5c's frame 0x32 with that one event),
    straight to every key that measured it in the last 10 minutes and is not one of the observers that get it anyway,
    **over a session the host has up only** (the hook `up_of`): a goodbye opens no session. A node that quits cannot
    finish one; a core that stops holding would open one for each head for a single datagram, and a relayed opening
    (1-20 s) comes after the flood's UPDATE. A head takes an UPDATE's events from any key (5c, unchanged): the LEAVE
    counts by its subject's signature only (DIR-I14).
- **Failure cases:**

  | Case | Seen | Done |
  |---|---|---|
  | a core stops holding, or `quit` | its LEAVE | flooded to its active view and its observers, and straight to its measurers over sessions up |
  | a head that ranks the member, its measuring session still up | the UPDATE, one trip after the goodbye | the member's card out there at once |
  | a head whose measuring session closed (30 s idle: most of them) | nothing direct | the flood's UPDATE through its sources, as before |
  | `quit` and no session up to a measurer, a neighbour or an observer | nothing | nothing sent there, nothing dialled; SWIM's DEAD there later |
  | a key that MPINGs a member only to learn its goodbye | its MPINGs answered, 4 a second | it gets the LEAVE while its session is up: a goodbye is the swarm's news anyway; the 32 keep the newest |
  | a LEAVE forged and sent as an UPDATE | its signature | refused (DIR-I14) |
  | the card handed back after a GONE (its hand-over file again) | a card issued after the LEAVE | a GONE clears the published card, so the next look publishes it again with the next sequence (10.2): newer, issued after the LEAVE, it revives the member everywhere (5a.4) |
- **What (2)'s rule does not do:** D-03's tail is the flood's depth over 11.2's trips (4-5 hops of 60-165 ms across
  regions). A head measures a key every 9 minutes and its session closes after 30 s idle (the emulator's v5 rule, mt-node's
  short contact), so a given head's measuring session is up at about one goodbye in 18. The rule costs nothing and is
  the faster path whenever it exists; the 0.5 s figure under 11.2's network is a question for a decision (as 152 was
  for SW6), not for this rule.
- **Invariant NEW DIR-I46:** a goodbye never opens a session; a head that measured the member in the last 10 minutes
  and has a session up to it receives its LEAVE one trip after the goodbye.
- **Tests (written 19 Nov, NOT RUN but by their smokes):** D-03 on dir-emu v13 (seeds 1 and 2); mt-node's selftest GB (a
  member in memory measured by three keys: its LEAVE straight to the one measured within 10 minutes whose session is up,
  none to one whose session is down, none to one that measured it 11 minutes before; a member measured by 40 keys sends
  it to the newest 32; a head that holds the member's card takes that UPDATE from a key that is not its source and drops
  the card); test_dirnet N3 (a goodbye by `quit`: `.gone` within 2 s) on v9.5s for mt-node's half (NOT RUN).
- **As built (19 Nov, mt-node v9.5s, dir-emu v13; tools\mt-link\patches\v95s-bye.py, v95s-goodbye.py):** dir-proto.h: the
  hook `up_of` (unset: no session known), `measured_by_` (`measured`, 32 at most, cleared at a restart), the F_MPING
  answer records its asker (a member only), `event_out` sends our own LEAVE to `bye_measured` (10 minutes, not an
  observer, `up_of`), `bye_direct()` its count, `bye_selftest`; mt-node.cpp: `up_of` (a session up and open to the
  directory's datagrams: `dc_dgram_ok`), `dir_core_gone` sends the core's LEAVE before it stops holding, `quit` every
  held core's LEAVE before the link's goodbye with `dir_bye_quit` (no queue, no dial; `dir_bye_unsent`, said on a QUIT
  line); dir-emu v13: `up_of` (a session made and up between the two devices now). **Its smokes (dir-emu v13, D-03, 19
  Nov, not a verdict):** seed 1 47 of 50 goodbyes (163 ranking heads, 22 with a session up at the goodbye, 19 direct
  LEAVEs sent; 19 head-trials over 0.4 s, the 3 failures at 0.503-0.520 s), seed 2 50 of 50; v12c gave 49 and 49. The
  direct UPDATE draws the emulator's random source, so each world differs from the first goodbye on: the counts are the
  flood's tail, not this rule's effect.

### 5a.6 A death remembered: its card kept apart, and SYNC carries the deaths (mt-node v9.5t; decision 155 (1)-(3); round 331's helper, 19 Nov 2026; specified before its code)
- **The gaps (read from the code by round 330's helper; G.27 (c) and (d)).** (1) A node kept a dead or departed member's card
  apart (`stale_`, out of its view) only when it held that card at the death: the store marked the key's sequence then
  (`dead_seq_`). A card of the key that came later (a SYNC from a neighbour that missed the death, a late GOSSIP, an
  `old-cards` liar's) was taken into the view and served in TOPs and SAMPLE answers until its life ended (an hour), while
  the node itself held the key DEAD or LEFT. (2) SYNC carried cards and items, never a death: a member that restarted (its
  store and its table empty, 9a.4) refilled from its new neighbours and took a dead member's card from any of them that had
  missed the death; nothing told it the member was gone. (3) Found reading it: 5a.4's revive compared a card's issue time
  with the moment this node heard of the death, not with the death, and it ran only when a card was held at the death.
- **A death's record.** For each key a node holds DEAD or LEFT it keeps the event that took it there (`last_ev`): the key's
  LEAVE (its own word), else the last accusation it counted (a SUSPECT or a DEAD, signed by its accuser, the key's ticket
  inside; our own DEAD when we held the key's ticket). The record's time is its own: the LEAVE's time field, else the newest
  counted accusation's (`t_ev`, unix ms, read on this node's clock). Kept as the state is: 10 minutes (`keep_s`).
- **(d1) A card issued before the record is kept apart (NEW DIR-I48).** A card of a key held DEAD or LEFT, issued at or
  before its record's time, goes to `stale_` (the newest kept) and marks the key's sequence in `dead_seq_`; it never enters
  the view, whether a card of the key was held at the death or not, and, marked so, stays apart after the record is
  forgotten, until a newer card. A card issued after the record's time is the key's own word that it lives (5a.4; DIR-I14
  unchanged): taken, and the key ALIVE again (its incarnation as held, its accusations cleared), now also when no card of
  it was held at the death, and judged by the record's time.
- **(d2) SYNC carries the records,** as memberlist's push-pull state sync carries its dead and left members: a node that
  sends its digest (to a SYNC_HASH that differs) sends with it the records of the keys it holds DEAD or LEFT, the newest
  first, 16 at most; the node that asked, once the digest is whole, sends the records of the keys that digest lists and it
  holds DEAD or LEFT (a neighbour holding a card of a key we hold dead missed the death), 16 at most. They go as ordinary
  EVENTS frames (0x14), 4 events a frame: a record is a LEAVE (109 bytes) or an accusation (214), so at most 3,424 bytes in
  4 datagrams each way of a SYNC. Never a record of the receiver itself; a mute node sends none. The receiver takes them as
  any event, 5a's rules unchanged: a LEAVE makes the key LEFT at once (its own signature); an accusation counts as its
  signer's (memberlist turns a remote "dead" into a suspicion of its own; here a DEAD has no authority by itself, G.5 (c)):
  the key SUSPECT, DEAD by the receiver's own rule unless refuted; a record of an incarnation older than the one held is
  ignored; each is flooded once (the seen set of 10 minutes stops it where it was heard).
- **An old node** (v9.5s) takes those EVENTS frames as the events they are and sends no records; nothing else on the wire
  changes. **What it costs:** a SYNC_HASH is still a hash when nothing changed (M4); only a digest (the hashes differ)
  brings records, at most 16 each way.
- **Failure cases:**

  | Case | Seen | Done |
  |---|---|---|
  | a card of a key held DEAD or LEFT, none held then, issued before the record (a SYNC from a node that missed the death, a late GOSSIP, an old-cards liar) | its issue time against the record's | kept apart, its sequence marked: never in the view, never served |
  | that card offered again after the record is forgotten (10 minutes) | `dead_seq_` | still apart |
  | a card issued after the record (the member back) | its issue time | taken; the key ALIVE again, with or without a card held at the death |
  | a member restarts; some neighbours hold D's death, others (that missed it) D's card | the SYNC at each new link | the records come with the digests: D LEFT at once (a LEAVE), or SUSPECT and DEAD by the restarted node's own timeout (an accusation: up to Tmax, 20 s, its card in the view until then: named. **Why (round 433; open item G.27 (d)):** an accusation is one member's word; its ticket bounds who may make it (DIR-I32), not whether it is true, so a node that holds only the accusation suspects and waits the suspicion timeout, the member's chance to refute (5a.4, SWIM and Lifeguard's rule); taking DEAD from a record at once would let one accuser remove a live member at every node that restarts. The cost: that node's own view (its heads') shows the dead member's card for at most Tmax, and a head that picks it finds it gone at its dial and takes another, as for any death; a LEAVE, which is the member's own word, is taken at once) |
  | a neighbour missed D's death and holds D's card | its digest lists D's card | D's record sent to it, alone |
  | a record of a key held at a newer incarnation | its incarnation | ignored |
  | a record of a key that came back, at a node that holds nothing of it | an accusation of the old incarnation | SUSPECT, flooded; the key answers it with its current ALIVE (5a.4) where it hears it; else DEAD at the timeout, and a card issued after the old record still taken (named: such a node may hold the key DEAD up to 10 minutes) |
  | a forged record | its signature, its ticket | refused (DIR-I14, DIR-I32) |
  | two devices' clocks apart (mt-node: a card carries its issuer's time, an accusation its accuser's) | a card issued just after a death stamped before it | kept apart until the key's new ALIVE reaches the node, as a card held at the death was (named) |

- **Invariant NEW DIR-I48:** a node that holds a key DEAD or LEFT never holds in its view, nor serves, a card of that key
  issued at or before the record that made it so; a card issued after it brings the key back ALIVE.
- **Tests (written 19 Nov, NOT RUN but by their smokes):** mt-node's selftest DS (no card of m1 at its LEAVE, nor of m2 at
  its DEAD by three DEADs of degree 3: their cards issued before, a later sequence of m2's too, kept out of the view; m1's
  card issued after its LEAVE taken and m1 ALIVE; m2's card still out once its DEAD is forgotten) and SR (a member holding m1
  LEFT and m2 DEAD sends both records with its digest; a node that knew nothing takes them, m1 LEFT and m2 SUSPECT, and keeps
  m1's older card out; asking a new neighbour whose digest lists m2's card, it sends m2's record alone): both WRONG on v9.5s's
  headers; D-06, P44, I5 and AV2 on dir-emu v14.
- **As built (19 Nov, mt-node v9.5t, dir-emu v14; tools\mt-link\patches\v95t-stale.py, v95t-records.py):** mt-swarm.h:
  `Member::t_ev`, `ev_t`, `state_ev_t`, `revive` by the record's time, a LEAVE kept as `last_ev`, `records`; mt-spread.h: the
  hook `records`, called after a digest is sent and once a digest asked for is whole; dir-proto.h: `take` keeps a card apart
  by its record (`kept_dead`, `dead_kept=` in `dir status` once one was), the hook's glue (`REC_MAX` 16, `records_sent`),
  `stale_selftest`, `records_selftest`.

### 5a.7 A member alone JOINs three, and a silent neighbour is dropped (mt-node v9.5t; decision 155 (5), (6); round 331's helper, 19 Nov 2026; specified before its code)
- **The gaps (read from the code by round 330's helper; G.27 (f) and (g)).** (1) A member alone (its active view empty)
  JOINed one contact and waited 5 s. When that contact relays nothing (a mute member: one in five at D-01's 20% mute), or
  sends the JOIN into walks whose ends answer late, the joiner's card reaches no other member for 5 s and more: D-01's 2 s
  cannot hold. (2) Cards spread only along the active views (5b's IHAVE and GRAFT), and nothing judged a neighbour that
  never passed anything on: a member whose neighbours are mostly mute hears a card only at the next SYNC (60 s). SP1 at 20%
  mute gave 0 of 100 (round 328).
- **(f) Three JOINs.** A member alone JOINs the next `join_fan` (3) of its contacts at once, in its contacts' order (as one
  was before; fewer when it has fewer), each JOIN 5a's with its card. 1 s later, still alone, it sends a NEIGHBOR high with
  its card (5a.3) to each of them that can still answer: one not sent our NEIGHBOR high since our start (it never answers
  again). Its wait ends when each of those refused (NREPLY 0: the next three at once; counted once), or after 5 s, as one
  JOIN's did. A member with a neighbour JOINs one contact at a time (5a.3's short view, unchanged).
- **What (f) costs.** A JOIN at a contact with a full view starts up to 5 FORWARDJOIN walks of up to 6 hops, each carrying
  the card (650 bytes counted): about 31 frames, 20 KB over the swarm, and up to 5 NEIGHBOR offers back. Three: about 60 KB
  once a start alone instead of 20 KB, up to 15 offers of which the joiner takes 5 (the rest refused, kept passive), and at
  most 3 NEIGHBORs high (each may evict the newest neighbour of a full view, as one did). D-06's world (20 arrivals a minute
  among 200): about 13 KB/s more over the swarm, under 70 bytes a second a member.
- **(g) A silent neighbour dropped (NEW DIR-I50; restated by 5a.9, v9.5v: judged item by item).** Every minute (`silent_s`, each member's own minutes from its first
  tick) a member drops each active neighbour that (a) was in its view the whole minute, (b) whose ticket held here says it
  has at least 2 neighbours (its degree), and (c) announced nothing in that minute (no IHAVE entry and
  no GOSSIP of an id whose key is not its own), while another neighbour did announce something. It goes with a DISCONNECT,
  out of the passive view, and is refused a slot for `quiet_s` (10 minutes): its NEIGHBOR answered NREPLY 0, its JOIN
  forwarded without a slot, no walk ends at it, our relink answers its PINGs with a DISCONNECT, and it never enters the
  passive view. The view refills as before (the 2 s fill, 5a.3's JOINs).
- **Why those conditions.** An honest neighbour announces every card it takes new to every neighbour but the one it came
  from: it is silent towards us through a busy minute only if every card it took came from us. A neighbour of degree 1 does
  that by construction (everything reaches it through us): never judged; one of degree 2 or more almost never does; a quiet
  minute judges nobody.
- **Failure cases:**

  | Case | Seen | Done |
  |---|---|---|
  | the one contact of a joiner is mute, or full and slow to answer | (three JOINs) | the two others take it or start walks at once; no 5 s gap |
  | all three contacts refuse the joiner's NEIGHBOR high | three NREPLY 0 | the next three at once (counted once) |
  | a contact JOINed again that was asked before | it never answers the NEIGHBOR high again | it does not hold the wait: the others' refusals end it |
  | a mute neighbour (never relays) | silent through a minute in which another neighbour announced | dropped at that minute's end; refused for 10 minutes |
  | an honest neighbour all of whose cards came from us in a minute | the same | dropped (named: a false drop costs one link, refilled at both ends) (**wrong as named, round 335: so is every neighbour that took a quiet minute's one or two items from us, a member's children in their spread: SP6 seed 2, 208 neighbours dropped in 131 s with no hostile node; v9.5v, 5a.9: answered by its GRAFT, never dropped**) |
  | a neighbour of degree 1 | its ticket | never judged |
  | a liar that claims degree 1 in its ticket | its ticket | never dropped (named) |
  | the first item after a quiet minute reaches us from one neighbour in that minute's last second (found in round 333: SP6 seed 2 on dir-emu v15, its member 62 at 120.6 s, the items offered at 120 s) | one neighbour announced; the others had no time to | **every other neighbour of degree 2 or more dropped as silent: several links at once (4 of 5; alone from 121.7 to 128.8 s, the EXEV missed); named, not built (G.27 (c)): silence judged only over announcements that came to us early enough in the minute for the others to have made them too** (**v9.5v, 5a.9: judged instead on the items told to each neighbour, each 5 s after it was told**) |
  | a quiet minute (nobody announced) | no announcement | nobody dropped |
  | the dropped key's NEIGHBOR high, its view empty | `quiet_` | refused; it fills elsewhere |

- **Invariants:** NEW **DIR-I49** a member alone sends at most `join_fan` (3) JOINs at once, and its wait ends no later than 5 s,
  or when every contact of them that can still answer refused; NEW **DIR-I50** a neighbour of degree 2 or more that announced
  nothing through a minute in which another neighbour of the same member announced something is out of that member's active
  view at that minute's end and not taken back within 10 minutes; in a minute in which no neighbour announced, nobody is dropped
  (**restated by 5a.9, and by 5a.12: a quiet minute drops nobody as silent**).
- **Tests (written 19 Nov, NOT RUN but by their smokes):** mt-node's selftest J3 (a member alone with four contacts JOINs three
  at once; 1 s later a NEIGHBOR high with its card to each; two refusals keep it waiting, the third sends it to the next three
  at once; 1 s later the NEIGHBOR high goes to the one not asked before, whose refusal alone ends that wait; nothing more within
  5 s) and SN (four neighbours: nobody judged in the minute they came; in a minute in which two announced cards, the silent
  one of degree 3 dropped with a DISCONNECT, the silent one of degree 1 kept; the dropped one's NEIGHBOR refused; in a quiet
  minute nobody dropped): both WRONG on v9.5s's headers; CJ's joiner half moved to J3; D-01 and SP1 at 20% mute (hostile runs:
  after round 329), D-07 on dir-emu v14.
- **As built (19 Nov, mt-node v9.5t, dir-emu v14; tools\mt-link\patches\v95t-join.py, v95t-silent.py):** mt-swarm.h:
  `SwarmConf::join_fan`, `silent_s`, `quiet_s`, `join_many`, `join_set_` (its refusals, its NEIGHBORs high), `added_at`,
  `ticket_degree`, `drop_quiet`, `quiet_` (the gates of NEIGHBOR, JOIN, a walk's end, NREPLY, relink and the passive view),
  `n_quiet`; mt-spread.h: the hook `relayed` (an IHAVE entry or a GOSSIP of an id not its sender's); dir-proto.h:
  `member_join_tick` JOINs three when alone, `quiet_tick` (`quiet=` in `dir status` once one was dropped), `join3_selftest`,
  `silent_selftest`.

### 5a.8 The cut rule by a share of the PINGs (mt-node v9.5t; decision 155 (7); round 331's helper, 19 Nov 2026; specified before its code)
- **The gap (G.27 (h), b1).** 5a cut an accuser off (no ticket, no NEIGHBOR, no JOIN for an hour) once its subject had refuted
  two of its accusations in an hour. Under loss an honest neighbour's probe fails twice running: at 5% loss with probability
  (1 - 0.95^2)^2 = 0.95%; a neighbour probes us every 2.5 s (five neighbours, T = 0.5 s), so it accuses us falsely 0.23
  times a minute and two such come within about 9 minutes (the median): every link of SP3's swarm was cut within minutes.
- **The rule (DIR-I32 restated).** A node cuts an accuser off only when, over the last hour, its refuted accusations (a
  SUSPECT or DEAD about us that we answered, by a raise or by our current ALIVE) number at least `cut_min` (8) and exceed
  `cut_share` (3%) of the PINGs we received from it (counted a minute a bucket). The cut itself is 5a's, unchanged.
- **The figure checked against 5% loss** (a Poisson count of false accusations against the PINGs received, 6 s steps over an
  hour; probes every 2.5 s): at 5% loss the share is about 0.9% (0.23 a minute against 25 PINGs a minute), a third of 3%;
  over an hour the counts stay far apart (14 against 45), but a young link's counts are small. With the share and a floor
  of 2 an honest link is cut in its first hour with a chance of 14%; with a floor of 5, 2.3%; of 8, 0.43% (most of it in the
  link's first 15 minutes). A liar accusing at the limit (one a subject in 10 s) is cut after 1.3 minutes (median), 2.7 at
  the 99th percentile (a floor of 2: about 20 s). At 1% loss no honest link is cut (about 10^-6 an hour); at 10% loss the
  share is 3.4% and 95% of the links are cut within the hour (named: 3% is the line between 5% and 10% loss).
- **Unchanged, named:** the others' rule (an accuser named in two of X's refutations in an hour counts nothing about X for
  an hour), which every node counts from X's signed ALIVEs and none can count against PINGs: under loss it fires too (about
  9 minutes at 5%), and a crash of X is then DEAD at those nodes by the suspicion timeout rather than by the confirmations
  (at most 20 s; D-03's crash maximum is 30 s); it never makes a false DEAD.
- **Corrected by round 363 (24 Nov; 9a.9, results\r363):** the timeout above runs only while one of X's ticket holders
  is not voided. Under 5% loss every one of them is within minutes, and X's crash is then never detected: no
  accusation is counted anywhere and no timer starts (swarmsim's SS2 at seed 1: 16 of 32 crashes; loss alone, 12 of 13
  ranked crashes timed out). The rule stands as written until the founder decides: draft 5a.16,
  docs\others-rule-draft-5a16.md (open item 34 (b)). **Replaced by 5a.16 (decision 211; round 369; mt-node v9.6g's headers):**
  the others void an accuser only on X's flag (X's own cut, above), a probe is three PINGs, and DEAD at once waits a 2.5-s floor.
- **Found building it:** the emulator's `liar-suspect` switch (mt-swarm.h's Hostile, never set by mt-node) obeyed that
  rule about its own accusations: it fell silent after two refutations of a subject and no subject's cut was ever exercised
  (SW's selftest found it). A liar now ignores it about itself, as a real one would: SW1, SW5 and D-06's liar runs change.
- **Failure cases:**

  | Case | Seen | Done |
  |---|---|---|
  | an honest neighbour under 5% loss | about 1% of its PINGs refuted | kept (0.43% of links cut in their first hour) |
  | a liar accusing at the limit | 6 refuted a minute against about 25 PINGs | cut in 1.3 to 2.7 minutes; the others ignore it about us after two refutations, at once |
  | a liar that PINGs us very often to stay under 3% | its PINGs (a PING a period is the probe cycle's) | kept while it does (named): the others still ignore it about us, and its accusations count only with a ticket |
  | a link at 10% loss | 3.4% refuted | cut within the hour (named) |
  | a new link | few PINGs yet | the floor of 8 refutations |

- **Tests (written 19 Nov, NOT RUN but by their smokes):** mt-node's selftest CU (an accuser refuted 3 times kept, v9.5s cut
  at 2; refuted 8 times with 80 of its PINGs in the hour cut off; one refuted 9 times with 800 PINGs, about 1%, kept): WRONG
  on v9.5s's headers; SW's liar runs 120 s (cut at its eighth refutation, about 75 s in); SP3, SW1 and SW5 on dir-emu v14.
- **As built (19 Nov, mt-node v9.5t, dir-emu v14; tools\mt-link\patches\v95t-cut.py):** mt-swarm.h: `SwarmConf::cut_min`,
  `cut_share`, `pings_` (`ping_in`, `pings_in`: a count a minute, 60 kept), `refute`'s rule, `refutes_` kept an hour,
  the liar's own accusations past its own `cut_`, `cut_selftest`.

### 5a.9 A silent neighbour judged item by item (mt-node v9.5v; decision 161; round 335's helper, 19 Nov 2026; specified before its code)
- **The gap (G.27 (c); found in round 333, SP6 seed 2 on dir-emu v15; measured in round 335 on a diagnostic copy of v15's
  source that prints, at each member's minute end, what it took and what each neighbour named to it, its trace unchanged).**
  5a.7 (g) dropped a neighbour that announced nothing in a minute in which another neighbour announced something. In
  Plumtree's lazy push (5b) a member announces an item to every neighbour but the one it took it from: a neighbour whose
  first announcer of an item was us takes it from us (a GRAFT) and announces it to everyone but us. So in a minute of one or
  two items every neighbour that took them from us (our children in their spread) is silent towards us by design, and an
  item that reaches us from one neighbour in the minute's last second finds the others not yet heard from. On SP6 seed 2
  (200 members, two items offered at 120 s, 5% loss, no hostile node) v15 dropped 208 honest neighbours in 131 s, 59 of its
  102 judging minutes dropping 2 to 4 at once: 112 of them had taken an item from the member (a GRAFT), 93 were judged when
  the member had taken nothing new 2 s before the minute's end (member 62's, 4 of 5, alone 7 s, the EXEV missed: the found
  case). Over the honest members' judgements (a mute's own are a liar's): on SP1 seed 1 (600 members, 10% mute, a card every
  6 s from 300 s) it dropped 509 honest neighbours beside 794 mute ones; at 20% mute 385 beside 1,416; on D-01 at 20% mute
  (seed 1) 8 beside 564.
- **The proposal weighed (G.27 (c)): silence judged only over announcements that came at least 2 s before the minute's
  end.** On the same four histories (offline: the decisions only, the world being v15's) it still drops 56, 202, 177 and 8
  honest neighbours (with 5 s: 20, 50, 40 and 8): it covers the last-second item, not the children.
- **The references.** Plumtree (Leitao, Pereira, Rodrigues 2007): a node answers each lazy announcement of a message by
  exactly one of two things, its own announcement (it had the message from elsewhere) or its GRAFT (it takes it from that
  neighbour); Plumtree never judges a peer by silence (a mute eager peer is routed around by the IHAVE timer and a GRAFT).
  memberlist (SWIM with Lifeguard): no member is declared failed before it had the time to answer (the suspicion timeout),
  and a node's own lateness never counts against others. So a neighbour is judged only on what we told it, and only after
  it had the time to answer.
- **The rule (DIR-I50 restated).** For each item a member takes new from another sender (a GOSSIP after an IHAVE, a JOIN's
  card, a head's push; **not** one a SYNC's digest asked: an old card a new link's digest brings is held by the others
  already) and announces lazily to a neighbour (an IHAVE; under step B's eager push an eager child answers nothing and is not
  counted), it notes the neighbour, the item and the time. The neighbour **answers** that item when it names its id to us:
  an IHAVE entry or a GOSSIP of it (it had it), or a GRAFT asking it (it takes it from us), at any time in the 2 minutes
  kept. Every minute (5a.7's `silent_s`, its window (w0, t]) a member judges each active neighbour that was in its view from
  w0 - g on, g = `silent_grace_s` (5 s), and whose ticket says degree 2 or more: one that announced nothing not its own in
  (w0 - g, t] and left unanswered at least `silent_items` (3) of the items told it in (w0 - g, t - g], **counted once a
  second** (an item told within 1 s of one counted is not counted again), is dropped as 5a.7 drops it (a DISCONNECT, out of
  the passive view, refused 10 minutes). Each item is judged in exactly one minute, at least 5 s after it was told; a minute
  in which nothing was told drops nobody.
- **Why it holds for an honest neighbour.** Told an item, an honest neighbour holds it already, and then it announced it to
  every neighbour but the one it took it from, us included; or it does not, and then it GRAFTs its first announcer: us
  (answered by the GRAFT), or another, and then it takes it there and announces it to everyone but that one, us included.
  Without loss every item is answered within a batch (50 ms), a GRAFT and a trip: 5 s covers a slow member (SW2's 2 s more on
  each receipt) and a relayed path. Under loss an answer is lost alone; a neighbour that relayed anything in the minute is not
  judged (5a.7's clause, kept), and three answers lost in three different seconds from one that relayed nothing else are
  needed (about 0.05^3 at 5% loss). A mute neighbour never announces: each item it held before our announcement stays
  unanswered (it still GRAFTs what it lacks, and those count for it), so it is dropped in a minute in which three such reached
  us in three different seconds.
- **What it costs.** No frame and no wire change: per member, the ids each neighbour named in the last 2 minutes and the items
  told it not yet judged (at a card a second over 5 neighbours about 600 and 300 entries; each list capped at 4,096).
- **Its numbers (offline, on the four histories above, honest judges):** honest neighbours dropped 0 in each (v15: 208,
  509, 385, 8); mute links dropped 583, 1,006 and 471 (v15: 794, 1,416 and 564, counting a mute judged again after its 10
  minutes); at most 2 at once (v15: 4). With 2 items, or 2 s, in place of 3 and 5 s, the same 0 honest; with 1 item, 2 honest
  dropped in SP6 (its 5% loss). A mute that took every item of its minutes from us is not dropped: it is our child and keeps
  nothing from us.
- **Considered, not taken:** (a) the proposal (2 s): the numbers above; (b) at most one silent drop a minute: it bounds a false
  drop's damage but keeps the false drops, and a member among several mutes needs them all gone; (c) a probe the suspect
  answers (Lifeguard's refutation): a new frame for every node; (d) judging over more than a minute for a quiet swarm: a mute
  is found only in a minute that brings it three items (named).
- **Failure cases:**

  | Case | Seen | Done |
  |---|---|---|
  | a quiet minute's one item reaches us from one neighbour in its last second (round 333: SP6 seed 2, member 62) | told to the others 0.5 s before the end | judged in the next minute, after they answered: nobody dropped |
  | neighbours that take a minute's items from us (our children in their spread) | their GRAFTs | answered: never dropped |
  | a neighbour that had the item | its IHAVE or GOSSIP | answered, and it relays: never judged |
  | a mute neighbour that held three items told it, in three different seconds of a minute | no answer | dropped at that minute's end, refused 10 minutes |
  | a mute neighbour that takes every item from us | its GRAFTs | kept (named: it keeps nothing from us) |
  | an honest neighbour's answers lost (loss) | fewer answers | dropped only with 3 lost in 3 seconds and nothing relayed: about 0.05^3 at 5% |
  | one lost IHAVE of a neighbour naming several items of one burst | several unanswered within 1 s | counted once: kept |
  | items a SYNC's digest asked (a new link, a wake) | `by_sync` | told to nobody's account |
  | an item held back (4 a signer an hour, 5b) | not announced by us | not told |
  | a card whose key is the neighbour's own | not announced to it (5b) | not told |
  | a neighbour that holds back by its own count (a signer's 4 an hour) or drops by the 10 s gap an item we took | no answer | unanswered (named: rare; three in a minute needed) |
  | a slow member (2 s more on each receipt) | its GRAFT about 2 s late | within the 5 s |
  | step B (eager push) | an eager child answers nothing | not told: only lazy announcements count |
  | a neighbour taken in during the span | `added_at` after w0 - 5 s | not judged that minute |
  | a liar that claims degree 1 | its ticket | never judged (named, as 5a.7) (**v9.5y, 5a.12: asked for our own card as any neighbour**) |
  | a liar that relays one id a minute and drops the rest | it relays | never judged (named: partial relaying is beyond this rule) |
  | a mute member's own judgement | it tells nobody anything | drops nobody (v15's mutes dropped their honest neighbours too) |

- **Invariants:** **DIR-I50 restated:** a neighbour of degree 2 or more, in the view from 5 s before the minute's start, that
  announced nothing not its own in the minute and left unanswered at least 3 items told it lazily in it (each taken new from
  another sender, not by a SYNC, told at least 5 s before the minute's end, counted once a second) is out of the member's
  active view at the minute's end and not taken back within 10 minutes; a minute in which nothing was told drops nobody
  (**v9.5y, 5a.12: as silent; three unanswered asks for our own card may**). NEW
  **DIR-I51:** a neighbour that answered every item told to it (named its id, or asked it) is never dropped as silent: without
  loss, no honest neighbour is.
- **Tests (written 19 Nov, NOT RUN but by its runs):** mt-node's selftest SI (X with four neighbours of degree 3: (1) a quiet
  minute's one card 0.5 s before its end, from n1, told to n2-n4, answered a second later: nobody dropped; (2) three cards 10 s
  apart, n2 and n4 taking each from X by a GRAFT, n3 announcing each: nobody dropped; (3) n4 neither announcing nor asking
  three: dropped with a DISCONNECT, the others kept; (4) two cards n3 leaves unanswered: kept; (5) three within 0.4 s: counted
  once, kept): WRONG on v9.5u's headers at (1); SN restated (its two announcements become three cards taken from n1 and n2
  and told to the others: n3 dropped as before); the non-hostile cases of round 333 and SP1 on dir-emu v16, seeds 1 and 2;
  SP1 and D-01 at 20% mute, seed 1 (round 335).

- **As built (19 Nov, mt-node v9.5v, dir-emu v16; tools\mt-link\patches\v95v-silent.py):** mt-spread.h: the hooks `heard`
  (the id of an IHAVE entry, a GOSSIP or a GRAFT, by its sender) and `told` (an item taken from another sender, announced
  lazily to a neighbour), `in_sync_` (set while a GOSSIP that a SYNC's digest asked is taken); mt-swarm.h:
  `SwarmConf::silent_grace_s` (5), `silent_items` (3); dir-proto.h: `heard_`, `told_`, `heard_note`, `told_note`, `owed`,
  `quiet_tick` judged by items, `silent_items_selftest` (SI); SN restated. mt-node v9.5v's selftest: 64 lines, SN and SI ok,
  none WRONG; SI WRONG on v9.5u's headers at its part (1); with `silent_items` at 1,000 SN and SI are WRONG, and without
  the once-a-second count SI is WRONG at (5). **Its runs (dir-emu v16, 19 Nov, round 335's helper, one at a time,
  results\r335\; evidence, not a verdict):** of 26 non-hostile runs (round 333's twelve cases and SP1, seeds 1 and 2) all
  pass (v15: 22; SP6 seed 2 199 -> 200 of 200, HV4 seed 1 by 5c.7, SP1 98 -> 100 and 88 -> 100 of 100); 17 give v15's
  trace (DE0, D-02, D-03, D-07, D-07n, SW6 and HV4 at both seeds, SW7, SP4 and AV2 at one: neither version dropped a
  neighbour as silent there); in the 9 others v15 had dropped honest neighbours (SW7 2, SP4 1, SP6 164 and 208, AV1 1 and 1,
  AV2 1, read on diagnostic copies of both that print each drop, their traces unchanged; SP1's by its history above) and v16
  dropped none, every figure but SP6 seed 2's and SP1's the same. At 20% mute (seed 1): SP1 89 of 100 (v15 89); D-01 56 of
  67 ranked trials (v15 59): on both the misses are joiners whose first links, 2 s after their card, were one mute or none
  (7 trials fail on both; 1 only on v15, 4 only on v16, in worlds that differ: v15 had dropped 35 honest neighbours and kept
  views churning; a once-a-minute rule cannot act within D-01's 2 s). SP1 at 20% mute misses 11 cards on both, for another
  cause on each (diagnostic copies printing each member that lacks a card at its check): on v16 one member, its view short
  (2 of 5, both mute; its passive view 3) from before 305 s to after 365 s, took nothing, so it told nothing and judged
  nobody (an all-mute neighbourhood gives no evidence: 5a.7's clause, kept; **v9.5w, 5a.10: a deaf minute asks outside, and
  the cards that brings are its evidence**); on v15 a member left among mutes at 301-309 s
  by v15's own false drops (two mutes and an honest neighbour dropped it, and it dropped two honest ones). A short view
  among mutes that does not fill is 5a.3's (named, not built; **traced and built in 5a.10, v9.5w**). The emulator's memory grows
  with the two maps at a swarm's start: SP1's peak 574 MB (v15 343), the 200-member cases 20-55% more.

### 5a.10 A member among mutes, and a joiner's card (mt-node v9.5w; decision 174; round 339's helper, 19 Nov 2026; G.27 (k), (l); specified before its code entered the tree)
- **The gaps (read on diagnostic copies of dir-emu v16 that print what one member or one joiner sends and receives, their
  traces v16's).** (k) SP1 at 20% mute, seed 1: all 11 missed cards were missed by one member (adb872). From 7 s to after
  365 s its active view held mutes only (two at the end, both young in the emulator, so the guard took no third) and its
  passive view 3 keys; its store held 5 cards (its passive keys' and its neighbours'): 5b spreads along the active view, and
  a mute relays nothing and answers no SYNC. Members whose views were short offered it a slot 139 times (from 26 s, honest
  ones among them) by the 2 s fill, whose NEIGHBOR carried no card (5a.3: "the key is passive because its card is held, and
  the swarm spread ours"): 5a.2's gate refused each for want of the sender's card. Its own fill asked its 3 passive keys in
  turn, 360 times: two had full views (a low NEIGHBOR refused), the third, a mute, said yes and was disconnected at once by
  the asker's own guard (a third young key), and asked again every 12 s. It took nothing, so it told nothing, and 5a.9 judged
  nobody. An honest member took it at 365 s; 15 s later it held 599 cards. (l) D-01 at 20% mute, seed 1: of v16's 11 misses,
  9 were joiners whose first session up went to a mute (an open or cone device, its session fast) while their honest
  contacts' sessions (relayed for a strict joiner, 1-20 s) came up more than 2 s later, or whose three JOINs went to mutes and
  offline devices; one (trial 30) was linked first by an honest member that JOINed it, its card leaving by that link's SYNC
  (0.74 s after the session); the last (trial 16) is of the first kind at its second fan. v15's 8 misses and v16's 11 share 7;
  the 4 only on v16 are of the first kind: one cause, in worlds that differ.
- **The references.** HyParView repairs a short active view from its passive view by NEIGHBOR (low unless empty); its model
  has crashes, not members that stay and relay nothing. Plumtree routes around a mute peer by the lazy IHAVE and the GRAFT, which
  a member whose every neighbour is mute never receives. Epidemic anti-entropy (Demers et al. 1987) reconciles with a member
  drawn from the whole membership, not a neighbour: the way a member that hears nothing learns what it lacks.
- **The rules.**
  - (1) **Every NEIGHBOR carries its sender's card** (5a.3 restated: the fill's too): its receiver may hold no card of ours
    whatever the swarm did. The gate (DIR-I38) is unchanged. **The fill asks only a passive key the view's guard would take.**
  - (2) **A deaf minute asks outside.** At each of its minutes (5a.7's `silent_s`), a member that took nothing new from
    another sender in that minute (a card or an item taken new, not one a SYNC's digest asked) sends a SYNC_HASH to one member
    outside its active view, none held DEAD or LEFT: one of its passive keys, else a member of its store with a fresh member's
    card, else one of its contacts, drawn (**v9.5x, 5a.11 (5): drawn from all of them together, none asked in the last 10
    minutes: a member whose one or two passive keys were mutes asked them every minute**). The answer is a SYNC's, as at a
    link: nothing when the two stores are one, else a digest whose GRAFTs (by SYNC) bring what it lacks (NEW DIR-I53).
  - (3) **What a SYNC brought is evidence.** A card taken new by a SYNC's digest, issued at least `silent_grace_s` (5 s)
    before it was taken and at least 5 s after a neighbour came into the view and after the member's last wake or start,
    counts for that neighbour (not the digest's sender) as an item it left unanswered when it never named its id to us (IHAVE,
    GOSSIP or GRAFT, in the 2 minutes kept): an honest neighbour took it within DIR-I17's 5 s and announced it to every
    neighbour but its source, and its source was not us (we lacked it). It is judged by 5a.9's rule in the minute in which it
    was taken, beside the items told, counted once a second by issue time (one lost IHAVE batch is one) (DIR-I50 restated).
  - (4) **A lone member's card to its contacts.** A member alone (5a.7's lone fan: three JOINs at once) also sends its card (a
    GOSSIP of its own card: one datagram) to contacts it did not JOIN, `card_fan` (8) in all with the JOINed ones, each
    contact once a start; a member that takes it new spreads it as any card (5b), so the first honest contact whose session
    comes up spreads it, whichever had the JOIN (NEW DIR-I52).
- **G.27 (l)'s two ideas, judged.** (a) "The joiner keeps JOINing until a neighbour relays its card back": 5b never announces a
  card to its own key, so the nearest sign is a neighbour that named any id not its own; it would help a joiner whose only
  links are mutes after its first 5 s, not D-01's 2 s (the missed cards reached no honest member while the honest sessions
  were still opening), and each JOIN starts up to 5 walks (about 20 KB): **not built** (a joiner among mutes is (2) and (3)'s
  case). (b) "Its card goes to every contact it JOINed": the JOINs carry it already; **built as (4)**, to the contacts it did
  not JOIN, one datagram each. **Not taken:** D-01 counted from the first session to an honest member (decision 150's measure
  is the founder's; named).
- **What it costs.** (1) A fill's NEIGHBOR grows from 10 bytes to about 660 (one every 2 s while a view is short). (2) A short
  contact and 18 bytes a deaf minute when the stores are one; a digest (1,173 bytes for every 26 entries) when they differ. A
  member of a busy swarm takes something every minute and asks nobody; in a quiet swarm most minutes are deaf and most asks
  find the stores one. (4) Up to 5 datagrams and sessions more at a lone start.
- **Failure cases:**

  | Case | Seen | Done |
  |---|---|---|
  | a member whose neighbours are all mute, its view short (SP1 seed 1's adb872) | others' fill NEIGHBORs, now with their cards | taken by the gate into its free slots |
  | its view full of mutes, or short with no offer coming | a deaf minute | an ask outside; the digest brings what it lacks; three cards issued after its neighbours came, unnamed by them, in three seconds: dropped at the next minute's end; alone, it JOINs (5a.7) |
  | a quiet swarm (nothing new for minutes) | every minute deaf | an ask outside; the stores one: 18 bytes, nothing more |
  | the asked member is a mute, offline or gone | no digest | the next deaf minute draws again (**v9.5x, 5a.11 (5): another member, not that one for 10 minutes**) |
  | an honest neighbour that lacked the card itself (its own neighbours mute) | it never named it | counted against it (named: a false drop of a link that brought nothing; both refill) |
  | a card issued while we slept, or before a neighbour came | its issue time | not counted (the last wake, the neighbour's arrival) |
  | a neighbour's IHAVE lost (loss) | never named | counted: three in three different seconds needed, and one that relayed anything in the minute is not judged (5a.7's clause) |
  | clock skew between a card's issuer and us | its issue time | named (as 5a.6's records) |
  | a lone joiner's JOINs reach a mute and offline devices | (4) | its card to the other contacts at once |
  | a strict joiner whose online contacts are all relayed but mutes, its first session up a mute's | (4) | its card waits for the relayed sessions: D-01's 2 s missed (named: the residual) (**v9.5x, 5a.11 (1), (2): its first contacts are reachable members, several at once**) |
  | the fill's passive key that the guard would refuse | (1) | not asked |

- **Invariants:** **DIR-I50 restated** (5a.9's, the cards a SYNC brought counted as in (3)); NEW **DIR-I52:** a member alone
  sends its card at each lone fan to `card_fan` (8) of its contacts in all, the JOINed ones counted, each contact at most once a
  start; NEW **DIR-I53:** a member that took nothing new from another sender (but by a SYNC) through one of its minutes sends at
  that minute's end one SYNC_HASH to a member outside its active view when it has one to ask, and none in a minute in which it
  took something.
- **Tests (written 19 Nov):** mt-node's selftest DF (X with two mute neighbours and two passive keys, one in a neighbour's
  network: (1) its fill's NEIGHBOR carries its card, none to the key the guard refuses; (2) a minute that took a card asks
  nobody outside, a deaf one asks one passive key for a SYNC; (3) three cards that key's digest brings, issued in three seconds
  after the neighbours came: the neighbour that never named them dropped with a DISCONNECT, the one that named one kept; (4) Y
  alone with six contacts JOINs three and sends its card once to the three others): WRONG on v9.5v's headers at (1); with each
  part taken out of the candidate in turn (no deaf ask, no SYNC evidence, no lone card, the fill without its guard) WRONG at
  that part; D-01 and SP1 at 20% mute, seeds 1-3; the non-hostile list on dir-emu v17, seeds 1 and 2 (round 339).
- **As built (19 Nov, mt-node v9.5w, dir-emu v17; tools\mt-link\patches\v95w-deaf.py, v95w-emu.py, v95w-node.py):** mt-swarm.h:
  `SwarmConf::card_fan` (8), `passive()`, the fill's NEIGHBOR by `nb_body`, its candidates by `guard`; mt-spread.h: `sync_to`,
  `took_at` (set by `announce` for an item taken new from another sender, not by a SYNC); dir-proto.h: `deaf_ask` (in
  `quiet_tick`), `missed_note` (in `take`, for a card a SYNC brought), `missed_owed` (in `owed`), `wake_t_`, `card_fan_out` (in
  `member_join_tick`'s lone fan), `deaf=` and `carded=` in `dir status` once nonzero, `deaf_selftest` (DF). No wire change.
  mt-node v9.5w's selftest: 65 lines, DF ok, none WRONG.
- **Its runs (dir-emu v17, 19-20 Nov, round 339's helper, one at a time, each under 500 MB from 23:14; results\r339\; evidence,
  not a verdict).** D-01 at 20% mute, ranked trials passed, v15 / v16 / v17: seed 1 59 / 56 / 62 of 67, seed 2 60 / 61 / 68
  of 76, seed 3 50 / 50 / 55 of 56: every one fails its 99%. On diagnostic copies (their traces the runs'), v16's misses are
  joiners whose card's first taker was a mute with no honest taker within 2 s of their first session (seed 1 8 of 11, seed
  2 8 of 15, seed 3 6 of 6), the others an honest taker late in those 2 s or one itself among mutes; v15 and v16 differ by
  at most 3 at a seed, both ways: one cause, the world's draw. On v17 (seed 2) 6 of 8 misses are still a mute first, strict
  joiners whose online fast contacts were mutes and whose honest ones were relayed (the named row). SP1 at 600 members
  (about 570 MB) was not run under the 500 MB limit: (k)'s own figure is unverified; at 300 members (`--nodes 300`, not SP1's
  figure) v16 and v17 both give 100 of 100 at 20% mute, seed 1. The non-hostile list at seeds 1 and 2 (DE0, D-02, D-03, D-07,
  D-07n, SW6, SW7, SP4, SP6, HV4, AV1, AV2; SP1 not run): 23 of 24 pass; no trace is v16's (a lone start sends its card to
  its contacts: 500-1,139 a run, every member starting alone; quiet worlds ask outside, 1,000-2,100 asks a run in SW6, SW7,
  D-03 and AV1, 0 in SP4 and D-07); on drop-printing copies of v17 (16 runs) no neighbour was dropped as silent. D-07 seed
  2 gives 98 of 100 (v16 100): two strict newcomers whose open contacts refused their NEIGHBOR high (the view's guard)
  waited 13.7 and 20.0 s for a slot, as v16's own late newcomers did (seeds 1 and 4); at seeds 1-5 v16 has 2 late of 500,
  v17 4: not separated from the world's draw (named: a world whose views fill sooner leaves a newcomer fewer free slots).
  Every other figure moves with its world only (D-03's crash p95 3.7-4.4 s, SW6's 4.1-4.2 s, HV4 at both seeds by its new
  count and its old).

### 5a.11 A joiner's first contacts are reachable members, its card travels eagerly, and a high NEIGHBOR moves the neighbour that blocks the guard (mt-node v9.5x; decision 187; round 341's helper, 20 Nov 2026; G.27 (l), (n); specified before its code)
- **The gaps (read on diagnostic copies of dir-emu v17 that print, for each D-01 trial, the joiner's contacts with their
  router class, mute or not, online or not, when each session came up and when each took the card, and for each head
  that missed it its sources and the salts that rank the joiner; and, for D-07, every refusal of a newcomer's NEIGHBOR
  with its reason; their traces v17's).** (l) D-01 at 20% mute, seed 1: 5 misses of 67. Four are strict joiners with no
  honest reachable contact online: three whose one reachable (open) online contact was a mute (its direct session up at
  0.28-0.29 s, the only one within 2 s), one with no reachable contact online whose first relayed session was a mute's (1.71 s);
  their honest contacts were relayed (2.5-20 s) or offline. The fifth (trial 27) gave its card at 0.40 s to its one
  honest reachable contact, itself a member among mutes (its view 2 of 5, both mutes, 48 s after its own start): no other
  member held the card at the check. Over the 67 ranked trials, a strict joiner with an honest reachable contact online
  missed 1 time in 19, one with only mutes reachable 3 in 3, one with none reachable 1 in 11. The 2 s count starts at the
  first session up (decision 150; kept by decision 186): for a strict joiner the only sessions that come up in time are
  direct ones, to reachable members (11.2: a relayed opening is 1-20 s), and a mute swallows what it takes. No rule inside
  the swarm can reach the heads in 2 s from a card that reached only mutes; the card must leave by several fast paths at
  once. The emulator's members held 8 contacts drawn among all the swarm's devices (15% of them reachable): a joiner had
  about one reachable contact. (n) D-07 seed 2: both late newcomers (13.7 and 20.0 s) were strict; their NEIGHBOR high to
  their one reachable contact (an entry the DHT gave) was refused by its view's guard, the **network cap**: a neighbour
  of the newcomer's network was in its full view, not its newest one. Of the 28 high NEIGHBORs of newcomers the guard
  refused at that seed, 28 were the network cap (one sender young as well), none the young cap alone; in 4 of them the
  neighbour of that network was the newest, the one the high NEIGHBOR would have evicted: the guard was read on the
  view before its eviction. HyParView takes a NEIGHBOR of high priority always; 5a's guard (M2) refused it, and the
  newcomer waited for another slot. **And on experiment builds with rule (1)'s contacts (below), the round's evidence, not
  its design:** every trial's card reached an honest member within 0.4 s of the first session up, but at seeds 1-5 the
  slowest head held it 1.18, 1.84, 1.18, 1.41 and 1.99 s after it (p95 1.07-1.44 s): Plumtree's lazy push costs an IHAVE
  batch (50 ms at the next tick) and three trips a hop, most hops across regions (60-150 ms one way); and a head whose
  two sources of one salt were mutes never held a card ranked at that salt (5c.8).
- **The references.** Bitcoin Core's outbound peers are drawn from its address book, which holds only addresses of nodes
  that listen (a node behind a router is never dialled out to), one an address group (/16) (Heilman, Kendler, Zohar,
  Goldberg 2015, "Eclipse attacks on Bitcoin's peer-to-peer network": the groups make an attacker pay for many
  networks); libp2p's AutoNAT keeps a node that cannot be reached out of the DHT's servers, and dials go to reachable
  peers first; HyParView's high-priority NEIGHBOR is never refused. So a member's first messages go to reachable members
  of distinct networks, several at once, and a NEIGHBOR from a member alone is refused only when no single move keeps
  the guard.
- **The rules.**
  - (1) **A member alone sends its JOINs and its card to its reachable contacts first, one a network first** (5a.7's lone
    fan and 5a.10 (4), in this order): its contacts are ordered (a) the reachable ones (the cache's flag, 10.1, or field
    14 of the card it holds of that key), the first of each network (the link's NET, else the card's field 11 hint), in
    the contacts' order; (b) the other reachable ones; (c) the rest, in their order. Its `join_fan` (3) JOINs go to the
    first of that order, its card to the next ones up to `card_fan` (8), the next lone fan on from there (as before). A
    member with no reachable contact keeps its contacts' order (v9.5w's).
  - (2) **The cache keeps reachable members first** (10.1's `dir.cache`, its rule): up to 64 hints of members of its
    held blocks' swarms whose fresh member card it holds, never its own, never a key it holds DEAD or LEFT or dropped
    as silent (5a.7's 10 minutes), the reachable ones first, at most 4 a network, each class in the order of
    BLAKE2b(`"DNILE-CACHE1"` | our key | the key) (no key can grind a place in it without ours); the hint keeps its
    flag `reachable`. An entry its search found (5.1) is a contact with its card's field 14 as that flag.
  - (3) **A high NEIGHBOR evicts the newest neighbour whose leaving lets the guard take its sender** (5a's guard, M2):
    the neighbour of the sender's network when the network cap holds it out, a young key when the young cap does, the
    newest neighbour when the view is full and the guard takes it as it is; when no single neighbour's leaving lets the
    guard take it (both caps hold it out, each by another neighbour), it is refused as before. The evicted neighbour gets
    a DISCONNECT and goes to the passive view (as any eviction). A low NEIGHBOR never evicts (as before). DIR-I30 holds
    after the move: still one neighbour a network and two young keys of five at most.
  - (4) **A new member's card travels eagerly, along links that relay** (5b's lazy push for everything else): a card of a
    key new to the taker's store (not held, not kept apart), taken from another sender and not by a SYNC's digest, goes
    as a GOSSIP at once to `news_eager` (2) of its active neighbours, those that relayed something to it the latest
    (5a.7's sign: an IHAVE entry or a GOSSIP of an id not their own) within `news_relay_s` (60 s), never its sender or
    the card's own key; the others get the IHAVE (5a.9's account: told to them only; an eager child never answers); at
    most `news_rate` (4) such cards a second (a burst of `news_burst`, 8), the rest lazily (a swarm's start brings every
    key at once). Plumtree's eager push without its tree: the news goes in hops of one trip. A mute never relays, so it
    is never pushed to eagerly: it is told, and 5a.9 judges it as before (pushed to any two neighbours, the selftests SN,
    SI and DF lost their evidence: found while building).
  - (5) **A deaf minute asks a member it did not ask in the last 10 minutes, drawn from all it knows** (5a.10 (2) restated):
    from its passive keys, the members of its store with a fresh member's card and its contacts together (outside the
    active view, never one held DEAD or LEFT), leaving out any asked in the last `deaf_again_s` (600 s). Found on v18's
    first build (SP1 at 20% mute, seed 1: 80 of 100; a diagnostic copy printing each honest member that lacks a card at
    its check): all 20 missed cards were one strict member's, its view two mutes from before 305 s to after 419 s, its
    passive view 1-2 keys, its store 7-14 cards: 5a.10's ask went to "one of its passive keys" first, and they gave no
    digest (an asked mute gives nothing: G.27 (o)); the store's members were never drawn while a passive key stood. Demers
    et al.'s anti-entropy draws from the whole membership; a member that gave nothing is not asked again for 10 minutes.
- **The emulator's stand-in (11.2, v18).** Its members never ran before the case, so their caches are the case's: a
  member's 8 contacts are drawn among the swarm's reachable devices (members and pool) when the world has 8 of them,
  else among all as before, each with its flag (rule (2)'s first 8 for a member that held its swarm's cards at its last
  run; the 4-a-network cap is not modelled in the draw: named). D-07's newcomers (no cache: the DHT's entries, which are
  reachable by 5.1's rule) and D-07n (no reachable holder) keep their own; a head's contacts (its search's entries) are
  as before.
- **Considered (G.27 (l)'s ideas, the round's brief), judged on the same traces:**
  - the joiner's card riding the relayed opening, or the relay passing it on: the emulator draws a relayed opening as one
    delay (11.2; the relay is not a node), and the opening is the link's (decision 150); with rule (1) no relayed opening
    is on a joiner's path in time (the first session up is a direct one at every seed run): **not built** (named: 19a's
    introduction could carry a first sealed datagram, as libp2p's limited relay connection does; the link's change);
  - the heads hearing of a new card from more than the joiner's neighbours: every miss of seed 1 but trial 27 had no
    honest holder at all at its check (nothing for a head to hear); trial 27's card stopped at one member among mutes:
    rule (1)'s several reachable contacts answer it; the heads' own gap was their sources (5c.8: built there);
  - Plumtree's eager tree (`--spread plumtree`, 5b's step B): on the experiment build, seed 5's slowest head 1.99 -> 1.60 s;
    SP1 under it gave 0 of 100 in round 327 (G.26 (b), not diagnosed): **not taken**; the IHAVE batch at once (`--batch-ms
    0`): seed 5's p95 1.44 -> 1.26 s, two misses by a head's mute sources: **not taken** (rule (4) and 5c.8 instead);
  - the joiner's card over every session as it comes up: 5a.10 (4) sends it to 8 contacts at once already; the gap was
    that they were not the ones whose sessions come up in time: rule (1);
  - preferring the contacts not proven quiet: a fresh joiner has no record of its own; rule (2) leaves out of the cache
    the keys it dropped as silent in its last run;
  - **a quiet neighbour probed (designed, built on a candidate, not taken; named, G.27):** SP1 at 20% mute on v18's first
    build gave 80, 100 and 89 of 100 (seeds 1-3; v17 at seed 1, first run at 600 members on a diagnostic copy, 100); the
    misses were members whose views were two mutes from the swarm's start, quiet until its first re-issue at 300 s:
    nothing is told or taken in a quiet swarm, so 5a.9 judges nobody and a deaf minute's SYNC finds the stores one; every
    honest view is full, so a short view's low NEIGHBOR finds no slot; from 300 s each such member missed every card until
    its next minute's judgement. On bisection copies at seed 1 (the first build's protocol with v17's caches: 88; without
    its guard move: 100; without its news: 100) no single part is the cause: which member ends among mutes is the world's
    draw, and the gap is 5a.9's (G.27 (m): a swarm with fewer than 3 items a minute never judges a mute). The answer
    designed: every 10 s a member sends each neighbour from which nothing came in a minute (degree 2 or more, in its view
    10 s) a GRAFT for one card it holds since a minute (never that neighbour's own nor ours), and drops as 5a.7 does one
    that answers three such probes with nothing (Lifeguard's probe applied to relaying). Not taken this round: it changes
    DIR-I50's "a quiet minute drops nobody", and the selftests SN and SI simulate honest neighbours that answer no GRAFT
    (both WRONG with it); it needs those selftests restated and its own runs (**v9.5y, 5a.12: built in another form, a
    neighbour asked for our own card, which every neighbour holds by DIR-I38; SN and SI restated**). A once-a-minute bound
    on rule (3)'s move was tried on the same evidence and not kept (the bisections show no cause).
- **What it costs.** (1) Nothing more on the wire: the same JOINs and card datagrams to other contacts. The swarm's
  reachable members take the joiners' first JOINs and cards: at D-06's 20 arrivals a minute among about 30 reachable
  members of 200, about 2 JOINs and 5 card datagrams a minute more each; a JOIN at a full view is forwarded by walks as
  before (it never evicts). (2) One file of up to 64 lines, written every 10 minutes. (3) One link moved instead of the
  newest one, at most one a high NEIGHBOR. (4) A new member's card costs each member two GOSSIPs (1,300 bytes) instead of
  IHAVE entries to those two: over a swarm of 250 about 110 KB more a join; at D-06's 20 joins a minute about 7 bytes a
  second a member; at most 4 such cards a second a member (5.2 KB a second at its burst).
- **Failure cases:**

  | Case | Seen | Done |
  |---|---|---|
  | a joiner whose reachable contacts online are all mutes | (1) | its card waits for a relayed honest contact: D-01's 2 s missed (named: about 0.2^k with k reachable contacts online; 8 cached, a third of them offline, about 3 in 10,000) |
  | an attacker that keeps its nodes reachable (rented servers) | its share of the reachable members | one a network first in (1), four a network in the cache (2): it gains places only with networks (named: a mute share above half of the reachable members defeats (1), as it defeats the DHT's entries) |
  | a swarm with fewer reachable members than the fan | (1) (c) | the others after them, relayed (D-07n's world) |
  | a reachable contact offline | its dial fails (nothing delivered) | the others carry the card |
  | a cached hint's card older than its life | 02.15's hint | dialled as a hint (30 days at most) |
  | a reachable contact that is itself among mutes (D-01 seed 1's trial 27) | (1) | the card is at several reachable contacts at once |
  | the network cap holds a high NEIGHBOR out (D-07 seed 2's two newcomers) | (3) | the neighbour of its network goes, the sender is taken |
  | the young cap holds a young sender out | (3) | the newest young neighbour goes |
  | both caps hold it out, each by another neighbour | (3) | refused, as before |
  | a liar's high NEIGHBORs (it claims an empty view) | (3) | it moves a neighbour of its own network or a young key (named: a high NEIGHBOR could always evict one) |
  | a low NEIGHBOR the guard refuses | as before | refused, passive |
  | a member with no reachable contact (mt-node before its cache has reachable hints) | (1) (c) | v9.5w's order |
  | a new member's card at a member whose neighbours never relayed in the last minute (a quiet swarm, a new view) | (4) | lazily, as before |
  | a burst of new keys (a swarm's start, a partition healed) | (4)'s bucket | 8 at once, 4 a second eagerly, the rest lazily |
  | an eager GOSSIP lost (loss) | no GOSSIP | the other neighbours' IHAVEs reach that neighbour too (5b): lazily |
  | a deaf member whose passive keys are mutes (SP1 at 20% mute, seed 1, v18's first build) | (5) | the next minute asks another member it knows; an honest one's digest brings what it lacks and 5a.10 (3)'s evidence |
  | a deaf member that knows only mutes | (5) | each asked once in 10 minutes, none answers (named: as 5a.10) |
  | a neighbour that relays only to be pushed to eagerly, and keeps what it gets | (4) | it takes two of our pushes; the others are told and relay (named: partial relaying is beyond 5a.9, as before) |

- **Invariants:** NEW **DIR-I54:** a member alone sends its JOINs and its card to its reachable contacts before any other
  contact, and among its reachable contacts to one of each network before a second of any; NEW **DIR-I55:** a high
  NEIGHBOR from a key the gate takes (DIR-I38) is refused by the guard only when no single neighbour's leaving lets the
  guard take it; after it DIR-I30 holds; NEW **DIR-I56:** the cache holds no key held DEAD or LEFT or dropped as silent,
  at most 4 a network, and a reachable member is left out only when its network has 4 in it already or 64 reachable
  members are in, and before any member that is not reachable;
  5b's DIR-I17 unchanged, and NEW (5a.11 (4)) a member pushes eagerly only a card of a key new to its store, only to
  neighbours that relayed to it within 60 s, at most 2 a card and 4 cards a second; DIR-I53 restated (5): the member a deaf
  minute asks was not asked by it in the last 10 minutes.
- **Tests (written 20 Nov):** mt-node's selftest RF (rule (1): Y alone, holding the cards of six of its eight contacts,
  four of them reachable in three networks, JOINs the reachable ones of the three networks and sends its card to the
  fourth reachable one, then to the others in their order; Z with no reachable contact keeps its order), NG (rule (3): a
  high NEIGHBOR whose network a neighbour other than the newest shares is taken and that neighbour disconnected; a young
  sender at a view with two young keys takes the newest young one's place; a young sender of a neighbour's network
  whose two caps are held by two other neighbours refused; a low NEIGHBOR the guard refuses refused, nothing moved), both
  WRONG on v9.5w's headers, and CH (rule (2): the cache's choice, reachable first, four a network, no DEAD key; and a
  hint's flag given with the contact orders the lone fan as a card would), EN (rule (4): X with five neighbours, three of
  them relayers: a new key's card pushed at once to the two latest relayers, the others told by IHAVE, never to the one
  that never relayed; a newer card of a held key lazily only; twelve new keys at once, eight eagerly), DA (rule (5): a deaf
  member whose one passive key never answers asks it at most once in 10 minutes and each member of its store once in turn,
  and the first again after 10 minutes), WRONG on v9.5w's
  headers; D-01 at 20% mute, seeds 1-5; SP1 at 20% mute, seeds 1-3; D-07 seeds 1-5; the non-hostile list on dir-emu v18,
  seeds 1 and 2 (round 341).
- **As built (20 Nov, mt-node v9.5x, dir-emu v18; tools\mt-link\patches\v95x-reach.py, v95x-news.py, v95x-source.py,
  v95x-ask.py, v95x-emu.py, v95x-node.py):** mt-swarm.h: `guard(k, but)` (read as if one neighbour had left), the high NEIGHBOR's move
  in its handler, `n_nb_swapped`, `is_quiet`; mt-spread.h: `SpreadConf::news_eager` (2), `news_relay_s` (60), `news_rate`
  (4), `news_burst` (8), `announce(..., news)`, `relay_t_` (set where 5a.7's `relayed` is), `news_token`, `n_news`;
  dir-proto.h: `contact(k, reach)`, `reach_`, `contact_reach`, `fan_order` (the lone fan's and `card_fan_out`'s order),
  `cache_hints(n, per_net)`, an entry's contact with its card's field 14, `take` passing `news` for a key new to the store,
  `deaf_asked_` and `deaf_ask` drawn from all it knows (v95x-ask.py; `SwarmConf::deaf_again_s`, 600), `deaf_ask_selftest` (DA),
  `nb_swapped=` in `dir status` once nonzero, the selftests `reach_first_selftest` (RF), `guard_swap_selftest` (NG),
  `cache_selftest` (CH), `news_selftest` (EN); dir-emu.cpp: v18, make_swarm's caches. No wire change. **Named, not built:
  mt-node's writer of `dir.cache` from `cache_hints` (its hints come from invitations only), and its member's contacts:
  mt-node gives a held block's core its entries one at a time (5.1's `join_step`), not its cache's hints of that block
  at once, so 5a.7's three JOINs, 5a.10 (4)'s card fan and rule (1) act there on one entry at a time; the emulator's
  members hold 8 contacts at once (make_swarm's stand-in for its last swarm's members). Both are owed before any device
  (G.27).** (**Built in mt-node v9.5y: 10.8.**) mt-node v9.5x's
  selftest: 71 lines, RF, NG, CH, EN, SG and DA ok, none WRONG; RF, NG, EN, SG and DA WRONG on v9.5w's headers (each at its
  first part).
- **Its runs (dir-emu v18, 20 Nov, round 341's helper, one at a time under a 700 MB and 600 s watchdog; results\r341\, the
  first build's in its first-build\; evidence, not a verdict).** D-01 at 20% mute, seeds 1-5: 67 of 67, 76 of 76, 56 of 56,
  79 of 79, 75 of 75 ranked trials (v17 62 of 67, 68 of 76, 55 of 56; seeds 4 and 5 not run on v17): 353 of 353, p95 0.60-0.80
  s, the slowest head 0.75-1.21 s after the first session up, every first session up a direct one (its opening 0.17-0.26 s at
  most; v17 5.2-9.8 s). D-01 without mutes: 81 of 81 and 95 of 95 (v17 the same), p95 1.53 -> 0.63 and 1.31 -> 0.58 s. D-07,
  seeds 1-5: 500 of 500 within 10 s (v17 496: its four late newcomers, at seeds 1, 2, 2 and 4, were all held out by the network
  cap at their one reachable contact, on a refusal-printing copy of v17), the slowest 3.6-3.8 s (v17 7.4-20.0 s); 17-28 moves
  of rule (3) a run, no newcomer's high NEIGHBOR left refused by the guard. D-07n: 100 and 100 within 30 s (v17 98 and 99),
  the slowest 22.7 and 22.5 s (v17 33.6 and 32.8). SP1 (10% mute) 100 and 100 (v16 100 and 100). **SP1 at 20% mute: 89, 100
  and 91 of 100, failing at seeds 1 and 3** (the first build 80, 100, 89; v17 100 at seed 1 on a diagnostic copy, its seeds 2
  and 3 not run): members among mutes in the quiet first 300 s (rule (5)'s case is answered; the probe that would find the
  others is named above). HV4 seed 1: 19 of 20 heads (v17 20): one head's one honest entry refused it as full (6 observers),
  its sources then three fake ones; the same with 5c.8 taken out (a copy): the world's draw on a case that gives a head one
  honest entry (named). DE0, D-02, D-03, SW6, SW7, SP4, SP6, AV1 and AV2 pass at both seeds: D-03's crash p95 4.27 and 3.82 s
  (v17 3.71 and 4.43), its goodbye within 0.5 s at 163 of 163 and 123 of 123 head-trials (v17 163, 122); SW6's p95 4.64 and
  4.28 s (v17 4.09 and 4.25), its slowest 5.27 s; AV1's NOT_AVAILABLE 0.5 s later at both seeds. No trace is v17's (the
  caches change every make_swarm world). The emulator's peak memory: D-01 about 100 MB, SP1 533-563 MB (v16 574).

### 5a.12 A quiet neighbour asked for our own card (mt-node v9.5y; decision 192; round 343's helper, 20 Nov 2026; G.27 (q); specified before its code)
- **The gap (G.27 (q); round 341's diagnostic copies of v18's first build, SP1 at 20% mute, seed 1).** SP1 at 20% mute gives
  89, 100 and 91 of 100 on v18 (seeds 1-3). The misses are members whose active views were two mutes from the swarm's start:
  the emulator's mutes are young keys (11.2), so a view's guard takes two of them and no third young key, and every honest
  view is full, so a short view's low NEIGHBOR finds no slot. SP1's swarm is quiet until its first re-issue at 300 s:
  nothing is told and nothing taken, so 5a.9 judges nobody, and a deaf minute's SYNC finds the stores one (5a.10 (3) has no
  card to count). From 300 s each such member misses every card until its next minute's judgement (one to two minutes: 10
  to 20 cards). Silence cannot tell a mute from an honest quiet neighbour; only a question the neighbour must answer can.
- **The references.** SWIM and Lifeguard judge a member by a probe it must answer, never by its silence; 5c.8 judges a
  head's source by a card it listed and never gave. And 5a.2's gate (DIR-I38): a key enters an active view only while a
  member's card of the other is held, so every neighbour that took us holds our card, and 5b's DIR-I17 keeps it current at
  every honest member. Our own card is the one item every honest neighbour holds, whatever the swarm did.
- **The rule.**
  - (1) Every `own_ask_s` (10 s, each member's own cycle from its start) a member sends each active neighbour that has been
    in its view at least 10 s, relayed nothing to it in the last `silent_s` (60 s: 5a.7's sign), has no ask outstanding and
    answered none in the last `own_again_s` (600 s) a GRAFT for **our own card**: the id our key | sequence 0 ("the card of
    ours you hold": 5b answers a GRAFT with the held card whose sequence is at least the one asked).
  - (2) No answer within `own_repeat_s` (2.5 s): the same GRAFT once more.
  - (3) It is answered by that neighbour's GOSSIP of a card of our key, any sequence, which the host checks as any card
    (its five steps: no neighbour can forge it, it must hold it).
  - (4) No answer within `silent_grace_s` (5 s) of the first GRAFT: a miss. A relay from that neighbour, or an answer,
    clears its misses; `own_misses` (3) misses in a row drop it as 5a.7 drops a silent one (a DISCONNECT, out of the
    passive view, refused a slot for 10 minutes).
  - (5) A GOSSIP or an IHAVE entry of our own key is no longer counted as relaying (5a.7's sign, 5a.9's clause and
    5a.11 (4)'s relayers): no neighbour announces our card to us (5b), so it only answers our ask.
  - (6) The asks' state is cleared at a wake (what was asked before a sleep is nobody's fault, as 5a.10's) and at a restart.
- **Why it never drops an honest neighbour.** An honest neighbour holds our card (DIR-I38, DIR-I17) and answers a GRAFT
  within its trip; a slow one (2 s more on each receipt) inside the 5 s. A neighbour of degree 1 holds it too, so no degree
  condition: a liar that claims degree 1 is asked as any other (5a.7's named gap, closed for this rule). Under loss an ask
  fails only when its GRAFT or its answer is lost twice (the repeat): at 5% loss about (1 - 0.95^2)^2 = 0.95% an ask, three
  in a row about 9 x 10^-7; an honest neighbour that answered is asked again only after 10 minutes, so about 5 x 10^-6 a
  link an hour (SP3's 1,500 links: about one false drop in 130 hours). A mute (it relays nothing and gives no card but its
  own) never answers: it is dropped 35 to 45 s after it came into the view (its first ask 10-20 s after, three asks 10 s
  apart, the last miss counted 5 s after its ask).
- **What it costs.** No frame and no wire change: a v9.5x node answers the GRAFT the same way. An ask is a GRAFT (42 bytes)
  and its answer our card (about 650 bytes), once in 10 minutes to a neighbour that does not relay to us (every neighbour
  in a quiet swarm, our children in a busy one), never to one that relays: about 6 bytes a second a member of five
  neighbours each way in a quiet swarm. A mute costs three to four asks and their repeats before it goes, at each honest
  member that takes it.
- **Considered (the round's brief):**
  - round 341's probe (a GRAFT for any card held a minute, every 10 s to a neighbour that named nothing in a minute,
    dropped after three unanswered): its honesty rests on DIR-I17 alone (an honest neighbour new to the swarm, or itself
    among mutes, may lack the card drawn: a false drop), its answer was matched by the exact id (a card re-issued between
    the ask and its answer counted unanswered), degree 2 or more (the liar claiming degree 1 kept), and it asked again a
    minute after each answer (about 70 bytes a second a neighbour in a quiet swarm): **not taken**;
  - asking only for items the neighbour itself listed (an honest member always holds what it listed): safe, but in a quiet
    start a mute lists nothing but its own card (it relays nothing and answers no SYNC) and an honest neighbour lists
    nothing either: there is no question to ask; our own card is the one item every neighbour must hold, listed or not:
    **taken in its place**;
  - HyParView's shuffle: the emulator's mute answers a SHUFFLE at its walk's end (it only never forwards one), a walk dies
    at any mute on its path (one hop in five at 20%), and HyParView never removes a live active neighbour: no signal;
  - a SYNC_HASH always answered, equal stores too: a wire change, and a mute could answer it while relaying nothing;
  - 5a.9 judging the start's items also for neighbours that came during the minute: it finds a start's mute only when the
    member told it items, never the found member, which took its store by SYNC.
- **DIR-I50 restated (its intent kept: an honest neighbour is never dropped).** 5a.9's "a minute in which nothing was told
  drops nobody" becomes "drops nobody as silent": a quiet minute may drop a neighbour that answered none of three asks for
  our own card (NEW DIR-I58). The selftests SN and SI simulated honest neighbours that never answered a GRAFT, which an
  honest member always does: restated so that their honest neighbours answer the ask (their checks unchanged); DF's two
  mutes answer the ask (a liar that gives the asker its own card and relays nothing), so that DF still tests 5a.10's
  evidence alone.
- **Failure cases:**

  | Case | Seen | Done |
  |---|---|---|
  | a mute neighbour in a quiet swarm (SP1 at 20% mute's members among mutes before 300 s) | no answer to three asks | dropped 35-45 s after it came; alone, the member JOINs (5a.7, 5a.11) |
  | a mute neighbour in a busy swarm | it never relays: asked from its 10 s on | dropped by the asks or by 5a.9, whichever comes first |
  | an honest quiet neighbour | its GOSSIP of our card | answered; not asked again for 10 minutes |
  | an honest neighbour whose answer (or our GRAFT) is lost | no answer in 2.5 s | the GRAFT once more; a miss only when both fail: three in a row needed |
  | a slow member (2 s more on each receipt) | its answer about 2.2 s after the ask | inside the 5 s |
  | a neighbour of degree 1 (honest, or a liar claiming it) | its ticket is not read by this rule | asked as any other |
  | a neighbour that relays (an IHAVE entry or a GOSSIP of an id neither its own nor ours) in the last minute | relayed | not asked; its misses cleared |
  | a neighbour that answers our asks and relays nothing (a liar that serves the asker's own card) | answered | kept (named: partial relaying is beyond this rule, as 5a.9; 5a.9 still judges it in a busy swarm) |
  | a neighbour that turns mute after answering | asked again only after 10 minutes | dropped within about 10 minutes and 45 s in a quiet swarm (named); 5a.9 sooner in a busy one |
  | a neighbour that holds us DEAD or LEFT (our card kept apart there) | no answer | dropped after three asks: the link is gone at its end anyway |
  | a sleep (a wake) | the asks outstanding | cleared, nothing counted |
  | step B (`--spread plumtree`) | our ask's GRAFT makes us eager at the neighbour | as any GRAFT (named); our card's GOSSIP back moves nobody to lazy |
  | a head | it has no active view | asks nobody (observers are 5c.8's) |

- **Invariants:** **DIR-I50 restated** (5a.9's, its last clause "a minute in which nothing was told drops nobody as
  silent"); NEW **DIR-I58:** a member asks a neighbour for its own card only when that neighbour has been in its view 10 s,
  relayed nothing to it in the last minute, has no ask outstanding and answered none in the last 10 minutes; it drops a
  neighbour by this rule only after three asks in a row, each sent twice and left unanswered 5 s; a neighbour that answers
  an ask (a checked card of our key) is never dropped by it, so without loss no honest neighbour is.
- **Tests (written 20 Nov):** mt-node's selftest OA (X with four neighbours in a quiet swarm: n1 answers each ask, n2 none (a
  mute), n3 relays an IHAVE every 20 s, n4 of degree 1 answers only the repeat: n2 dropped with a DISCONNECT 35-45 s after it
  came, said in `dir status` as `own_drop=1`; n1 and n4 asked once in 300 s and kept; n3 never asked; every ask a GRAFT for
  X's key at sequence 0, none before 10 s in the view): WRONG on v9.5x's headers; SN, SI and DF restated; SP1 and D-01 at
  20% mute, seeds 1-5; the non-hostile list on dir-emu v19, seeds 1 and 2 (round 343).
- **As built (20 Nov, mt-node v9.5y, dir-emu v19; tools\mt-link\patches\v95y-own.py):** mt-swarm.h: `SwarmConf::own_ask_s`
  (10), `own_again_s` (600), `own_repeat_s` (2.5), `own_misses` (3); mt-spread.h: our own key's IHAVE entry or GOSSIP not
  relaying (`relayed`, `relay_t_`), nor its GOSSIP a duplicate under step B; dir-proto.h: `OwnAsk`, `own_ask_`,
  `own_ask_tick` (after `quiet_tick`), `own_graft`, `own_answered` (in `take`, a checked card of our key from a neighbour),
  `own_wake` (at the wake's note), `own_drop=` in `dir status` once nonzero, `drops()` (the emulator's count: 's' as silent,
  'o' by the asks), `own_ask_selftest` (OA); SN and SI restated (their four neighbours answer the ask), DF's two mutes answer
  it. No wire change. OA and CS WRONG on v9.5x's headers (a driver of the new selftests on HEAD's headers); with our own key
  counted as relaying again, the restated SN WRONG (n3's answers kept it from 5a.9's judgement); HEAD's SN, SI and DF WRONG on
  v9.5y's headers (their honest neighbours, answering no GRAFT, dropped by the asks in their first minute).
- **Its runs (dir-emu v19, 20 Nov, round 343's helper, one at a time under a 700 MB and 600 s watchdog, beside the block
  suite; results\r343\; evidence, not a verdict).** SP1 at 20% mute: 100 of 100 at seeds 1-5 (v18 89, 100, 91 at seeds
  1-3; 4 and 5 not run on v18), a card at its last member 2.47-2.57 s after its issue at p95; D-01 at 20% mute: 67/67, 76/76, 56/56, 79/79, 75/75
  ranked trials (v18 the same 353 of 353), the slowest head 0.69-1.03 s (v18 0.75-1.21). Over the honest members of those
  ten runs no honest neighbour was dropped, as silent or by the asks; the asks dropped 3,753-4,285 mute links a SP1 run and
  1,098-1,648 a D-01 run, and 5a.9 dropped none (the asks came first). The non-hostile list at seeds 1 and 2 (DE0, D-01, D-02,
  D-03, D-07, D-07n, SW6, SW7, SP4, SP6, HV4, AV1, AV2, SP1) and D-07 seeds 3-5: 31 of 31 pass (v18 30: HV4 seed 1 now 20 of
  20, the world's draw); no honest neighbour dropped in any (SP6's 5% loss included); SP1's 10% mutes 2,326 and 2,396 links
  dropped by the asks; no trace is v18's. The figures move with their worlds: D-03's crash p95 4.70 and 4.08 s, its
  slowest 5.23 and 4.20 s (v18 4.27 and 3.82, 4.58 and 3.94; its rule 5 s and 30 s), its goodbye within 0.5 s at 163 of 163
  and 123 of 123 head-trials; SW6's p95 3.97 and 4.43 s (v18 4.64 and 4.28); D-07's slowest 3.58-3.79 s at seeds 1-5 (v18
  3.61-3.82); D-07n's p95 21.09 and 20.59 s (v18 21.67 and 21.82), its slowest 22.37 and 22.76 s; D-01's slowest 0.70 and
  0.76 s (v18 0.81 and 0.72); AV1's NOT_AVAILABLE at 543.0 s (v18 543.5). The emulator's peak memory: SP1 540-571 MB (v18
  533-563), D-01 about 103 MB. One SP1 run (seed 1, 10% mute) ended after 196 s with no line and nothing on stderr, not by
  the watchdog; run again at the same seed it completed (named: not found; a fault of the code would repeat at its seed).

### 5a.13 A card carried in a FORWARDJOIN is that neighbour's from us (mt-node v9.6c; decision 202 (1); round 358's helper, 23 Nov 2026; specified before its code)
- **The gap (round 356's whole run on dir-emu v21: SW4 seed 1 FAIL, 67 of 120 checks; round 358's runs A and B).** SW4
  passed on dir-emu v11-v13 and fails from v14 on (5a.7's silence rule), 102-108 of 120 on v14-v16 and 67 on v17-v21 (seed
  1, results\r358\bisect-*.jsonl). On a diagnostic copy of v21's source (its trace v21's): at 187.39 s the contact dropped
  its four honest neighbours as silent, each judged on the eight join-flood cards it had told it lazily at 122.8-131.1 s; its
  view then held two join-flood nodes to the end; three other members dropped one neighbour each at 180.4-180.5 s on the
  same cards. A JOIN's card is an item the contact takes new from another sender (5a.9), and the contact sends that same
  card in a FORWARDJOIN (5a) to every neighbour but the joiner: each takes the card **from us**, announces it to everyone
  but us (5b) and never GRAFTs it (it holds it). Towards us it is silent by design, as an eager child is under step B's
  push; 5a.9 left only the eager push's children uncounted. Each hop of a FORWARDJOIN's walk does the same to the next.
  DIR-I51 ("without loss, no honest neighbour is dropped") did not hold: no loss in SW4.
- **The rule (DIR-I50 and DIR-I51 restated).** A card a member sends to a neighbour inside a FORWARDJOIN (5a's, at a JOIN or
  as a walk's hop) counts as that neighbour's answer to that card (its id: the card's key and sequence), as its GRAFT
  would: the neighbour holds it from us. An IHAVE of it told to that neighbour before or after is answered. Nothing else
  changes: the told list, the once-a-second count, the 5 s grace, the degree, a minute's clauses, 5a.10's cards a SYNC
  brought and 5a.12's asks are 5a.9's, 5a.10's and 5a.12's.
- **Why it keeps 5a.9's evidence.** An honest neighbour that took a card from our FORWARDJOIN answers nothing about it, so
  nothing is lost by not counting it; a mute that takes a card from our FORWARDJOIN keeps nothing from us of that card
  (5a.9's named row "a mute that takes every item from us": the same here). A mute is still judged on every card told it
  that we did not send it in a FORWARDJOIN, on the cards a SYNC brings (5a.10) and by 5a.12's asks; a card it held already
  when our FORWARDJOIN came is lost as evidence (named: a JOIN's card reaches a contact's neighbours by its FORWARDJOINs
  first, so most of those are cards it takes from us). A JOIN flood costs the
  flooder one identity a card (5a.2's gate, DIR-I38) and gives it no drop of an honest link.
- **What it costs.** No frame and no wire change: the FORWARDJOIN's card is read for its key and sequence where it is sent
  (one id noted beside 5a.9's ids heard from that neighbour, kept 2 minutes, the same cap of 4,096).
- **Considered:** (a) no IHAVE of a card to a neighbour we FORWARDJOINed it to (saves 42 bytes a neighbour): a send-path
  change, and the IHAVE is batched before the FORWARDJOIN is built (the JOIN's card is checked first); kept for later
  (named); (b) a JOIN's card left out of 5a.9's items: a walk's hop that took the card from a FORWARDJOIN tells it too, and
  is judged the same way; and a JOIN's card is the evidence 5a.9 wants against a mute that relays nothing: not taken.
- **Failure cases:**

  | Case | Seen | Done |
  |---|---|---|
  | 50 join-flood JOINs in a minute at one contact (SW4) | the contact FORWARDJOINs each card to its neighbours | answered: nobody dropped as silent; the JOIN never evicts (5a) |
  | a FORWARDJOIN walk's hop (ttl > 0) | it forwards the card to one neighbour | that neighbour answered for that card |
  | a mute neighbour sent the card in our FORWARDJOIN | (it keeps nothing from us) | not judged on that card (named, as 5a.9's) |
  | a neighbour told the card before our FORWARDJOIN reaches it | its IHAVE answer or nothing | answered by the FORWARDJOIN in either order |
  | a FORWARDJOIN whose card does not parse | no key and sequence | nothing noted (the receiver drops it as before) |

- **Invariants:** **DIR-I50 restated** (5a.9's, with the answers of 5a.13); **DIR-I51 restated:** a neighbour that answered
  every item told to it (named its id, asked it, or was sent it by us in a FORWARDJOIN) is never dropped as silent: without
  loss, no honest neighbour is.
- **Tests (written 23 Nov):** mt-node's selftest FJ (X with four neighbours of degree 3 answering its probes and its asks for
  its own card: (1) three JOINs of new keys in three different seconds of one minute, each card told to the four and sent
  to them in X's FORWARDJOINs, none answered otherwise: nobody dropped (v9.6a's headers drop all four); (2) the next minute
  three cards from n1's GOSSIP, n2 and n3 answering each, n4 neither: n4 dropped with a DISCONNECT, the others kept);
  SW4 at seeds 1-3; the non-hostile list at seed 1 (every trace v21's: no honest neighbour was dropped as silent there).
  **Its runs (dir-emu v22, 23-24 Nov, round 358's run I; results\r358; evidence, not a verdict):** SW4 120 of 120 at seeds 1-3,
  the fewest honest neighbours 4, no honest neighbour dropped (v21: 67 of 120, 7 dropped); the non-hostile list at seed 1 16 of
  16, 15 traces v21's (SP6's moved, its figures v21's: under its 5% loss both 5a.14 and 5a.15 act; without 5a.15 its trace is
  neither v21's nor v22's, run J1).
- **As built (23 Nov, mt-node v9.6c's headers, dir-emu v22; tools\mt-link\patches\v96c-dir-fwdjoin.py):** dir-proto.h: the
  swarm's `out` hook reads each FORWARDJOIN it sends (`carried_note`: the card's key and sequence noted as heard from that
  neighbour), `fwdjoin_selftest` (FJ). mt-swarm.h unchanged.

### 5a.14 A record older than a held card is about an earlier life (mt-node v9.6c; decision 202 (4); round 358's helper, 23 Nov 2026; specified before its code)
- **The gap (round 358's runs F and G: D-06 seed 1 on diagnostic copies of dir-emu v21, their traces v21's).** With D-06's
  oracle read as decision 154 says (11.3, decision 202 (3)), 13 of its 25 failures left were three late joiners (members 3, 88
  and 261, cone and strict, back online at 1,719-1,921 s) whose cards the head and most of its sources lacked for 2-4 minutes
  on end. At those nodes the member's current card was kept apart (5a.6's `stale`, its sequence held DEAD) while its state was
  ALIVE at its current incarnation (members 3 and 88, five sources), or DEAD at the incarnation before its restart (member 261,
  at its head). A record of the member's earlier life, a LEAVE or accusations of the incarnation before its restart, was
  applied after the node had taken the member's newer card, issued after that record: 5a.6 (d2) sends a node's records of its
  DEAD and LEFT keys to any SYNC partner whose digest holds a card of that key, and the partner applies them as events;
  5a.4's revive (a newer card takes the key ALIVE) keeps the old incarnation, so the old record counts as current, and the
  host keeps the newer card apart. The ALIVE that later raises the state again comes from LEFT (or from UNKNOWN), which does
  not tell the host, so the card stays apart until its next issue (1,800 s). DIR-I48 (5a.6 (d1)) covered one order only: a
  card issued at or before a record is kept apart; a record older than a held card was not covered.
- **The rule (NEW DIR-I63).** (1) A LEAVE, SUSPECT or DEAD about another key whose own time (the LEAVE's time; the
  accusation's time field) is before the issue of the card of that key this node holds in its store (not kept apart) is about
  an earlier life of that key: neither applied, counted nor forwarded (`old_life` in `dir status` once nonzero). (2) A newer
  card that revives a key (5a.4, 5a.6: issued after its record) revives a SUSPECT one too, when every accusation it holds is
  older than that card (read from the code: accusations of the earlier life counted before the card came would else take it
  DEAD at their timer, the card kept apart). Our own key is untouched (5a.4's answer to an older incarnation's accusation
  stays).
- **Why it is safe.** A card is its key's own signed word that it lived at its issue (DIR-I14, 5a.4): an accusation or a
  goodbye made before it says nothing about the life after it. A crash after the card's issue is accused after it (each
  accusation carries the accuser's time, its ticket at most 180 s old), so it counts as before. Clocks: the comparison is
  5a.6's own (a record's time against a card's issue, both unix ms on the wire); a skew of s seconds lets an accusation made
  within s of a re-issue go uncounted at the nodes that hold the new card, until the accuser's next one 10 s later (named).
- **What it costs.** No frame and no wire change: one look in the store a record received.
- **Failure cases:**

  | Case | Seen | Done |
  |---|---|---|
  | a returning member's earlier LEAVE sent by a SYNC partner after we took its new card (D-06's members 3 and 88) | the LEAVE's time before the card's issue | ignored: the card kept, the member ALIVE |
  | an earlier life's accusations reaching a head after its new card (member 261) | their times before the card's issue | ignored, not forwarded |
  | accusations of the earlier life counted before the new card came | the card's issue after every one held | the key ALIVE again, its accusations cleared (as 5a.4's revive of a DEAD key) |
  | a crash after the card's issue | accusations after it | counted (5a, unchanged) |
  | a goodbye after the card's issue | its time after it | applied (5a.5, unchanged) |
  | a record about a key whose card we do not hold, or hold kept apart | no card in the store | as before (5a.6) |
  | an accusation about us | our key | 5a.4's answer, unchanged |
  | an accuser's clock behind the subject's by s seconds | its accusation looks older than a card re-issued within s | uncounted there until its next accusation (named) |

- **Invariants:** NEW **DIR-I63:** a node never applies, counts or forwards a LEAVE or an accusation whose own time is before the
  issue of the card of its subject it holds in its store, and a card it holds is never kept apart for such a record; DIR-I48
  (5a.6 (d1)) the other order, unchanged.
- **Not marked seen.** Such a record is dropped before the flood's seen set takes it (5a: kind, subject, incarnation,
  accuser): a later record of the same identity, made after the card (an accuser's next SUSPECT of the same incarnation), counts.
- **Tests (written 23 Nov):** mt-node's selftest OL (Y, a member in memory, takes m's card issued at 29.5 s; m's LEAVE of
  incarnation 1 timed 20 s: ignored, the card kept (v9.6a's headers keep it apart and take m LEFT); a1's accusation of
  incarnation 2 timed 21 s: not counted; a1's timed 41 s, the same identity: m SUSPECT; m's newer card issued at 41.8 s: m ALIVE,
  the newer card held; a LEAVE of incarnation 2 timed 43.5 s: m LEFT, its card kept apart); D-06 and P44 at seeds 1-3; the
  non-hostile list at seed 1.
- **As built (23 Nov, mt-node v9.6c's headers, dir-emu v22; tools\mt-link\patches\v96c-dir-oldlife.py):** mt-swarm.h:
  `Hooks::card_issued` (the issue, on this node's clock, of the key's card in the store; unset: none), `old_life`, the check
  in `event_in` right after an event's signature, before the seen set, `n_old_life`, `revive` of a SUSPECT key; dir-proto.h:
  `card_issued` from the store, `old_life=` in `dir status`, `old_life_selftest` (OL). Every header selftest ok on the new
  headers (a scratch driver of the 37 selftests the headers hold); FJ and OL WRONG at their first part on v9.6a's.
- **Its runs (dir-emu v22, 24 Nov, round 358's run I; results\r358; evidence, not a verdict):** D-06 307, 307 and 306 of 310
  head-minutes at seeds 1-3 (PASS, PASS, FAIL by one; v21 232 at seed 1, by the oracle of 11.3's round 358 paragraph 288); at
  20% (seed 1) mute 168, liar-suspect 195, flap 296, join-flood 305 (v21 197, 153, 262, 263): every one still FAIL.

### 5a.15 A record beaten by an ALIVE held is answered with that ALIVE (mt-node v9.6c; decision 202 (5); round 358's helper, 23 Nov 2026; specified before its code)
- **The gap (round 358's run H: SW2 seed 1 on a diagnostic copy of dir-emu v21, its trace v21's).** SW2 never ran before round
  356 (4 false-DEAD episodes an hour against its 1; the longest 1,690 s). All four are members that are **not** slow, held DEAD
  at incarnation 1 from before the first check (120 s) while their own incarnation was 2 (they had refuted), at more and more
  members as the run went on (one at 199 of 600 by 120 s and 209 by 300 s, ended at 306 s; one at 22 by 120 s and 65 by 600 s,
  ended at 1,060 s; one at 8 then 24, ended at 1,122 s). 5a.6 (d2)'s SYNC sends a node's DEAD and LEAVE records to every partner
  whose digest holds a card of the key, and a partner that never heard the refutation takes them; the refutation's ALIVE is
  flooded once, over the views of its moment (a swarm's start: views still forming), and nothing carries it again. A refuted
  death outlived its refutation until the member's self-check (one member a minute) met a holder, or its next card (1,800 s).
  The slow members (Lifeguard's case) gave no episode.
- **The references.** memberlist's push-pull carries every member's state with its incarnation both ways, so a dead state of a
  lower incarnation loses to the alive one wherever they meet; SWIM's rule (a higher incarnation beats a lower suspicion) is
  5a's. Here the alive side is the ALIVE the member signed (DIR-I14): any node holding it can show it.
- **The rule (NEW DIR-I64).** (1) A member keeps, with each other key's state, the latest ALIVE that key signed (142 bytes). (2) A
  SUSPECT, DEAD or LEAVE about that key of a lower incarnation than that ALIVE's, received from another node (a flood's event, a
  SYNC's records), is answered to its sender by that ALIVE in an EVENTS frame, once a (sender, key) a minute (a head answers
  nothing; a mute answers nothing). The sender takes it by 5a's rule: its record goes, the card it kept apart comes back
  (5a.6's `alive again`), and it sends that record to nobody after. (3) An ALIVE that raises a key from LEFT tells the host too,
  as one from DEAD or SUSPECT does (a returning member's card kept apart at its LEAVE comes back).
- **(2a) Only an ALIVE signed after the record answers it (round 359's helper, 24 Nov 2026; decision 204; G.27 (bg); specified
  before its code).** The answer of (2) is sent only when the ALIVE held was signed after the record's **mark**: the latest time,
  on the subject's own clock, that the record itself carries under the subject's own signature.
  - A LEAVE's mark is its own time (bytes 37-44 of its 109: the subject signed the LEAVE).
  - A SUSPECT's or a DEAD's mark is the time of the ticket inside it (bytes 77-84 of its 214: the first 8 of the 73-byte ticket
    the subject signed for the accuser, DIR-I32). It is **not** the accusation's own time (bytes 69-76): that one is the
    accuser's clock.
  - The ALIVE's time is bytes 37-44 of its 142 (the subject signed it).

  All three are unix milliseconds, compared as numbers: answered when the ALIVE's time is greater than the mark; equal or less,
  not answered. A record left unanswered is counted (`unbeaten` in `dir status` once nonzero) and dropped as it was before 5a.15
  (5a: a record of a lower incarnation is neither applied, counted nor forwarded); nothing is sent to anybody. (1), (3), the pace
  of once a (sender, key) a minute and who answers (a member; not a head, not a mute) are unchanged.
- **(2b) A record seen before and sent again 30 s or more after its first sighting is answered too (round 361's helper, 24 Nov
  2026; decision 209; G.27 (bi); specified before its code).** A SUSPECT, DEAD or LEAVE about another key, received from another
  node, whose identity (kind, subject, incarnation, accuser) 5a's seen set already holds, first seen here **30 s or more** before
  (`again_s`), is put through (2) and (2a) as a first sighting would be: when it is of a lower incarnation than the ALIVE held and
  that ALIVE was signed after its mark, it is answered to its sender with that ALIVE, under the same once a (sender, key) a minute
  (one cap for both). The checks a first sighting makes before (2) come first: the subject's state and incarnation here, and for an
  accusation the accuser not cut for that subject (5a.8) and its ticket valid (DIR-I32); its signature is checked as every event's
  is, before the seen set. Nothing else is done with it: it is neither applied, counted nor forwarded; the seen entry's time is
  not refreshed (the 10 minutes still count from the first sighting); a repeat that (2a) leaves unanswered is not counted again
  in `unbeaten`. A repeat under 30 s after its first sighting is dropped silently, as before. An ALIVE seen before, and a record
  about this node itself, are unchanged. Its reasons, the measure that set 30 s, its cost and its failure cases: the (2b)
  paragraphs at the end of this section.
- **Why the ticket's time, and not the accusation's own (2a).** Both times compared are the subject's own, on one clock: no second
  device's clock enters the rule. (i) *A refutation is always shown.* The ticket in an accusation was signed by the subject before
  the accusation was made, and the ALIVE that refutes the accusation was signed after the subject heard of it: the ticket's time is
  before that ALIVE's whatever the accuser's clock says. (ii) *A newer word is never answered with an older ALIVE.* The subject
  renews each neighbour's ticket every 60 s and at every change of its view (5a). A ticket signed at or after the ALIVE held proves
  that the subject was still signing for that accuser at or after it signed that ALIVE, and the accusation was made later still:
  the accuser holds a lower incarnation only because that ALIVE never reached it, and the ALIVE says nothing against what the
  accuser saw after it. Answering it, as v22 did, takes the accuser's accusation away and makes it accuse again at its next
  failed probe: a member nobody can reach leaves the stores later. (iii) *Between the two* (the ticket older than the ALIVE,
  the accusation made after it: at most the ticket's 180 s) the record is answered, as v22 answered it: where the member lives
  that is right (the measure below); where it has gone since, the answer takes the accusation away at whoever receives it
  (named in the table).
- **Measured before the rule was chosen (round 359's runs A1, A2 and B1, 24 Nov: diagnostic copies of v22's sources printing to
  stderr, their worlds v22's; evidence, not a verdict).** SW2 seed 1, its first 8 minutes: 19,613 records answered, every one a
  SUSPECT, the last at 213 s. By the accusation's own time the ALIVE held is the later of the two in 18,395, by a median of 68 ms
  (a tenth of them under 19 ms, 12,812 under 100 ms), and the earlier in 1,218 (twelve members), by a median of 40 ms: accusations
  by neighbours the ALIVE had not reached yet, of members that live. Two home devices' clocks do not agree to 100 ms (a ticket's own
  check allows 5 s between these two clocks, 5a): on that field the answer would follow the clocks' offset and not the order of the
  events, and 6% of what SW2 needs would be refused even with perfect clocks. By the ticket's time the ALIVE held is the later in
  all 19,613 (a ticket's age at its accusation: median 8.1 s, nine tenths under 43.6 s, the oldest 62.0 s). P44 seed 1, its first
  12 minutes (the cut at 300 s; 80 split checks, 4 right: v22's own figure): not one record of a lower incarnation reached a member,
  so what moved P44 between round 358's two builds was not (2)'s answers (round 359's runs, below).
- **What (2a) costs.** No frame and no wire change: one comparison a beaten record and one counter. A refutation loses nothing (i).
- **Considered for (2a):** (a) the accusation's own time against the ALIVE's (round 358's proposal as it was worded): two clocks,
  and the two events tens of milliseconds apart (the measure above): not taken; (b) the same with an allowance (the ticket check's
  5 s): still two clocks, and whatever is accused within the allowance after an ALIVE is answered again: not taken; (c) the ticket's
  time and, besides it, no answer when the accusation's own time is more than 5 s after the ALIVE's (it closes most of (iii), with
  the accuser's clock on the refusing side only): no run shows a case of (iii) (none in B1's 19,613): not built, named (G.27 (bj));
  (d) counting an accusation of a lower incarnation whose ticket is newer than the ALIVE held as one of the incarnation held (it
  is newer evidence than that ALIVE): it changes 5a's counting (an accusation counts for its own incarnation, SWIM's rule), and a
  member nobody on one side can probe is P44's own question (G.27 (bd)): left to that round; (e) the ALIVE flooded again when a
  beaten record arrives, or every member's state carried by SYNC as memberlist's push-pull does: frames for everybody where (2)'s
  one frame to the one sender does it: not taken.
- **What it costs.** No frame and no wire change. At most one EVENTS frame of 152 bytes a (sender, key) a minute, only where a
  beaten record arrives; 142 bytes a member kept (600 members: 85 KB).
- **Failure cases:**

  | Case | Seen | Done |
  |---|---|---|
  | a SYNC partner's records of a death we hold refuted (SW2) | its DEAD of a lower incarnation | answered with the ALIVE: its record goes |
  | a late flood of an accusation already refuted | the same | answered to the forwarder, once a minute |
  | a returning member's LEAVE of its earlier incarnation held by a SYNC partner | a LEAVE of a lower incarnation | answered; its card comes back there |
  | a node holding the key ALIVE only by a card (5a.4's revive) | no ALIVE kept | nothing answered (named: its record holders wait for one that heard the ALIVE, or the member's self-check) |
  | a forged ALIVE | its signature (DIR-I14) | never kept, never shown |
  | many beaten records from one sender | the (sender, key) minute | one answer a key a minute |
  | a head | it keeps a table only | answers nothing (named) |
  | (2a) a refuted death carried by a SYNC partner (SW2) | its ticket signed before the ALIVE held | answered, as before |
  | (2a) an accusation made just after the ALIVE by a neighbour the ALIVE had not reached yet (SW2: 1,218 of 19,613) | its own time after the ALIVE's, its ticket before it | answered: the accuser's clock is not read |
  | (2a) a member gone since; the accuser's ticket renewed at or after the ALIVE held | the ticket's time not before the ALIVE's | not answered, counted (`unbeaten`); the accuser keeps its accusation; here the record is dropped as before |
  | (2a) a member gone since; its last ALIVE signed after the accuser's last ticket (it refuted, woke or answered a self-check in its last minute; or a TICKET frame was lost) | the ticket before the ALIVE | answered though the accusation is the newer: the sender takes the member ALIVE at the higher incarnation; an accuser that still holds its ticket accuses again at its next failed probe, a node that only carried the record waits for an accusation of the higher incarnation that it has not seen (as v22; named: Considered (c), G.27 (bj)) |
  | (2a) a DEAD signed by a ticket holder that missed the refutation and was given a newer ticket since | the ticket after the ALIVE held | not answered (named: the member answers such a record itself wherever it reaches it (5a.4); else its self-check or its next card) |
  | (2a) a LEAVE of a lower incarnation timed at or after the ALIVE held (a member whose incarnation went back: its `inc` file lost) | the LEAVE's time not before the ALIVE's | not answered; the LEAVE dropped as before (5a; named) |
  | (2a) the subject's clock stepped back between a ticket (or its LEAVE) and its next ALIVE | the ALIVE looks the older | not answered until an ALIVE it signs passes the mark (named) |
  | (2a) a ticket and an ALIVE of the same millisecond (a new neighbour's ALIVE comes with a renewal of every ticket, 5a) | equal | not answered: an accusation on that ticket was made after that ALIVE |
  | a record this node has seen already (5a's seen set, 10 minutes) | first seen under 30 s before: dropped before (2) is reached; 30 s or more: (2b) | under 30 s not answered (the flood's own); from 30 s answered by (2b) (v9.6d, round 361; v22-v9.6c answered none: G.27 (bi)) |

- **Invariants:** NEW **DIR-I64:** a member holding a key's ALIVE of incarnation i answers each SUSPECT, DEAD or LEAVE of that key
  of an incarnation below i it receives from another node with that ALIVE, at most once a sender a key a minute; DIR-I14 holds (only
  the key's own signature raises it). **DIR-I64 restated by (2a) (round 359):** a member holding a key's ALIVE of incarnation i
  answers a SUSPECT, DEAD or LEAVE of that key of an incarnation below i, received from another node and not seen before, with
  that ALIVE when, and only when, that ALIVE's time is after the record's mark (a LEAVE's own time; an accusation's ticket's time:
  all three signed by the key, on its own clock), at most once a sender a key a minute; it never answers a record with an ALIVE
  that was not signed after that record's mark, and never reads the accuser's clock for it. **DIR-I64 restated by (2b) (round
  361):** "not seen before" becomes "seen here for the first time, or first seen here 30 s or more before" (the seen set's entry
  as 5a keeps it); every other word stands: the same ALIVE, the same mark, the same minute a sender a key shared by both, and
  such a record is never applied, counted nor forwarded.
- **Tests (written 23 Nov):** mt-node's selftest BR (X holds m's card and m's ALIVE of incarnation 2: n2's DEAD of incarnation 1
  answered to n2 with that ALIVE, once a minute (again after 61 s), n3's SUSPECT answered to n3, m still ALIVE; Y holding m LEFT at
  incarnation 1, its card kept apart, takes the ALIVE of incarnation 2: m ALIVE, its card back): WRONG on v9.6a's headers; SW2 at
  seeds 1-3; the non-hostile list at seed 1.
  **For (2a) (written 24 Nov):** BR's third part (the ALIVE held is timed 5.0 s): n4's SUSPECT timed 9.0 s whose ticket is of
  4.9 s: answered; n5's SUSPECT whose ticket is of 5.0 s and n6's DEAD whose ticket is of 59 s: not answered, counted, m still
  ALIVE at incarnation 2; n7's LEAVE of incarnation 1 timed 4.0 s: answered; n8's LEAVE of incarnation 0 timed 6.5 s: not
  answered. WRONG on a copy without the rule's one line (round 358's answers: at n5's SUSPECT) and on a copy that reads the
  accusation's own time (at n4's). SW2, P44 and D-06 at seeds 1-3, SW4 and TW1 at seeds 1-3 and the non-hostile list at seed 1 on
  dir-emu v23.
- **As built (23 Nov, mt-node v9.6c's headers, dir-emu v22; tools\mt-link\patches\v96c-dir-beaten.py):** mt-swarm.h:
  `Member::alive_ev`, `beaten`, `beat_`, `n_beaten`, `was_down` from LEFT; dir-proto.h: `beaten=` in `dir status`,
  `beaten_selftest` (BR).
- **(2a) as built (24 Nov, mt-node v9.6c's headers, dir-emu v23; tools\mt-link\patches\v96c-dir-newer.py, v96c-dir-emu23.py,
  v96c-node.py):** mt-swarm.h: `beaten` takes the record's mark (`mark_ms`: a LEAVE's bytes 37-44, an accusation's ticket's first 8)
  and answers only above it, `n_unbeaten`; dir-proto.h: `unbeaten=` in `dir status`, BR's third part. mt-node v9.6c: the selftest's
  lines FJ, OL and BR, and its exit code follows every line (1 when any line says WRONG: v9.6b printed MA and RP and did not count
  them). Every header selftest ok on the new headers (the scratch driver of the 37, as round 358's).
- **Its runs (dir-emu v22, 24 Nov, round 358's run I; results\r358; evidence, not a verdict):** SW2 seed 1 PASS, no false-DEAD
  episode (v21: 4, the longest 1,690 s), the slow members' LHM 1.35 on average; seed 2 FAIL by its rule's own arithmetic: one
  episode of 30 s, which the case scales to 1.03 an hour (one episode over its 58 observed minutes: SW2's "<= 1 an hour" in a
  60-minute case passes only with none; named, not changed: decision 202 (6)); seed 3 FAIL the same way, one episode of 82 s.
  Neither episode traced (G.27 (bf)): whether it is a slow member's (Lifeguard's case) or a start's refuted death is owed.
  **Found by run J2 (named, not built: G.27 (bg)):** P44 seed 1 on v22's sources without this piece gives 20 of 100 split
  checks and 11 of 50 after, against v22's 4 and 6: across a cut, a node holding a gone member's ALIVE of a higher incarnation
  answers the accusations of a node that never heard it, which takes the member ALIVE again and accuses it anew only at its
  next failed probe, so a member nobody can reach leaves this side's stores later. The answer as built does not ask whether the
  ALIVE is newer than the record it beats; an ALIVE older than the accusation (made after it by one that had not heard it)
  is weaker evidence than SWIM's incarnation rule says. Proposed for the next round: answer only with an ALIVE whose own time
  is after the record's (SW2's refutations are; a crash's later accusations are not), SW2 and P44 again.
- **Round 359's runs (24 Nov; results\r359 for dir-emu v23's, the others on scratch copies printing to stderr, each registered
  before it ran; evidence, not a verdict).**
  **The reading of J2 above does not hold.** P44 seed 1 on v22's world: no record of a lower incarnation reaches a member before
  the heal (run A2: none in the first 12 minutes); v22's sources with (3) alone taken out and (2)'s answers kept (run C) give 20
  of 100 split checks and the same 354,010 partition drops as J2's build without the whole patch, and 10 of 50 after (998 answers,
  all after the heal, the first at 904 s, every one a refutation by any of the rules considered). So P44's fall from 20 to 4 came
  with (3), an ALIVE from LEFT telling the host, not with the answers; and not by a fault of (3) either: the same build at seeds
  2 and 3 gives 6 and 5, 11 and 4 against v22's 7 and 5, 13 and 3 (run C2): no direction, seed 1's 20 against 4 is that world's
  draw. (2a) stands on its own reason, not on P44's figure.
  **dir-emu v23 (results\r359):** every figure is v22's and 30 of its 31 lines carry v22's trace: SW4 120 of 120 and TW1 PASS at
  seeds 1-3; D-06 307, 307 and 306; P44 4 and 6, 7 and 5, 13 and 3; SW2 0, 1 and 1 episodes (traced below); the non-hostile list
  at seed 1 16 of 16; and D-06 at 20% mute 168. (2a) left a record unanswered in one run only, SP6 (5% loss): 3 of 12,213, one
  accusation of incarnation 0 (its accuser held the member's card and had never heard an ALIVE of it) whose ticket was signed
  10.2 s after the ALIVE of incarnation 1 held by the three members it reached; SP6's trace moved (fd51a9d7.. against v22's
  15d1b44c..), its figures did not. Records answered (`beaten`): SW2 19,127, 15,097 and 11,195; P44 1,359, 1,033 and 458, all
  after the heal; D-06 1, 0 and 0; none in the other lines. Records of an earlier life ignored (`old_life`, 5a.14): D-06 73, 65
  and 134; P44 180, 166 and 436; SW2 202, 72 and 36; D-06 at 20% mute 49.
  **SW2's episodes traced (seeds 2 and 3; G.27 (bi)).** Each is a death of the swarm's first seconds that its member refuted at
  once and that is still held at the first check (120 s). Seed 2: one SUSPECT at 9.760 s (its ticket of 6.753 s), refuted 90 ms
  later; three members took the SUSPECT and never the ALIVE (flooded once, over views still forming) and held the member DEAD
  from 30 s; from 70 s they sent that record to their SYNC partners (5a.6 (d2)): 60 deliveries to members holding the ALIVE
  brought no answer, because those members had seen the SUSPECT at its flood and 5a's seen set (10 minutes) drops a seen event
  before (2) is reached; five members that knew neither took the 80-second-old SUSPECT as new at 90-93 s and held the member
  DEAD from 110 s (two of them observers: the episode); the first answer came at 150.3 s, from a member that held the ALIVE and
  had never seen the SUSPECT, and all eight had the ALIVE 0.3 s later. Seed 3: one SUSPECT at 4.699 s, refuted 120 ms later; one
  member held the death from 25 s and sent its record to five SYNC partners holding the ALIVE (90, 126, 150, 150 and 185 s),
  each of which dropped it as seen; the sixth, at 203.5 s, answered. In both runs (2a) left no record unanswered. A trial on a
  scratch copy (the answer also for a record first seen 30 s or more before; not in the tree): no episode in SW2's first 6
  minutes at seeds 2 and 3, each holder answered at 90 s, its first SYNC with a holder of the ALIVE (at seed 3 the answers from
  60 s on rise from 3,419 to 3,781 and the bytes sent do not: 9,419 against 9,450 B/s a member); the hour's runs are owed with
  the fix, a round with a spec first. What it would cost at a start is the design's question: SW2 seed 1's first 8 minutes hold 771,865 seen records of a lower incarnation at a holder of
  the ALIVE, 728,661 of them within 5 s of the record's making (the flood's own duplicates), 43,092 within 30 s (the piggyback's
  repeats) and 112 later.
  **D-06 at 20% mute traced (seed 1; G.27 (bk), (bm)).** v21's 197 and v22's 168 were counted by two oracles; by v22's, v9.6a's
  protocol gives 227, v22 without 5a.15 gives 190, v22 and v23 give 168 (one trace; no answer is ever sent in that run: `beaten` 0).
  v22's 142 wrong head-minutes: 78 a demanded member not held (80 and 118 in the two other worlds: not traced) and 64 a gone member
  still ranked (3 and 2). Of those 64, 63 are two members whose goodbye reached nobody: each had come back 47-78 s before, its new
  card revived it at 170-199 members (5a.4), its only neighbour at a time passed nothing on (a mute), so its ALIVE of the new
  incarnation was heard by that one node and its LEAVE by one or two; nobody else held its ticket, nobody could accuse it, and its
  card (life 3,600 s) stayed in every store and in one to four heads' ranked sets, 11 minutes to the run's end for one, 6.8
  minutes until it came back for the other. v9.6a's protocol has the same hazard (a member just back, its neighbours mutes, a
  goodbye): that seed's worlds did not draw it there. No piece of 5a.13-5a.15 is its cause. One member's luck moved the count by
  48 head-minutes: two versions are compared at a hostile share only over several seeds.
- **(2b): the gap (round 359's trace, G.27 (bi)).** 5a's seen set dropped a record it had seen before ahead of (2)'s answer. A
  start's refuted death is seen at its flood by nearly every member, and the refutation, flooded once over views still forming,
  misses a few: those few hold the death and send it by SYNC (5a.6 (d2)) to partners that hold the ALIVE and saw the SUSPECT at its
  flood, and every one of them drops it silently. The death spreads on until a member that never saw it answers (SW2 seeds 2 and 3
  on v23: 60 and 5 such deliveries without an answer; ended at 150 s and 203 s) or for as long as no such member is drawn (seed 1:
  one member held a start's refuted death, its SUSPECT of 15 s, to the end of the 8 minutes traced, 30 deliveries dropped: run D1
  below).
- **(2b): why the age of the first sighting, and why 30 s.** A SYNC's records travel in EVENTS frames as a flood's do: a receiver
  cannot tell them apart without a wire change, and time tells them apart. A flood reaches a node from two to five neighbours
  within a second or two (each node sends it to every active neighbour but the one it came from), and the piggyback repeats each
  event 2 x ceil(log10(S + 1)) times (6 at S = 600) on PINGs and ACKs, newest first, until spent; the refutation travels the same
  edges a tenth of a second behind. A repeat in those seconds comes from a node that holds the ALIVE or is about to receive it:
  an answer to it is a frame for nothing, and at a start there are hundreds of thousands of them. A record still sent 30 s after
  this node first saw it comes from a node that holds it as its state (SYNC sends DEAD and LEFT records held, 5a.6 (d2)) or that
  took it late as new and floods it on: the answer is what it lacks. The line is the measure's (below): the repeats from senders
  that already hold the ALIVE fall by two orders of ten between 10-20 s and 30-60 s after the first sighting. Its price, named: a
  start's death is first sent on by some of its holders at 27.7-32.1 s, 22-27 s after its first sighting (most likely their first
  periodic SYNC, 30 s in; not traced), under the line, and that delivery waits for the holder's next one to a holder of the ALIVE
  (SYNC: one a minute a node, and the partners' own; Considered (b)).
- **(2b): measured before the rule was chosen (round 361's runs D1-D3, 24 Nov: a diagnostic copy of dir-emu v23's sources, its
  world v23's, SW2's first 8 minutes at seeds 1-3; each record the seen set dropped that (2) and (2a) would answer, by its age at
  this node and by whether its sender then lacked the ALIVE's incarnation ("needed") or held it ("wasted"); for each threshold A a
  minute cap of its own; v23's world, no feedback; a sender's state is read when its repeat arrives; evidence, not a verdict).**
  At seeds 1, 2 and 3 the seen set dropped 771,865 (round 359's count, reproduced), 689,580 and 515,752 records that (2) and (2a)
  would answer: 733,028, 655,408 and 474,779 under 5 s after their first sighting here (the flood's echoes), 38,762, 33,494 and
  40,160 between 5 and 30 s (mostly the piggyback's repeats), 75, 678 and 813 at 30 s or more. Of those under 30 s, 14-20% came
  from a sender that lacked the ALIVE at that instant (the refutation a tenth of a second behind, or at a start a member it reached
  late): it reached them by itself or by the answers to first sightings (19,126, 15,097 and 11,187 of those). With each line's own
  minute cap the answers would be: every repeat (no line) 348,598, 317,470 and 233,592 (83-87% to senders already holding the
  ALIVE); 5 s 33,367, 29,640 and 34,087; 10 s 21,588, 12,133 and 12,315; 20 s 2,204, 1,093 and 1,874 (1,164, 779 and 1,015 of them
  wasted); **30 s 70, 466 and 411** (38, 216 and 181 wasted); 60 s 32, 40 and 393 (0, 5 and 163 wasted). The holders of a stale death
  that the 30-s line reaches (a sender lacking the ALIVE, its repeat 30 s old or more at a holder of it): seed 1, four members each
  holding a start's refuted death, answered at 73.8-90.3 s by 30 s and 60 s alike (one of them held its death through the 8 minutes
  on v23: 30 deliveries dropped); seed 2, the episode's death (its SUSPECT at 9.76 s): nine holders answered at 70.6-150.3 s (by
  60 s the first of them only at 150.5 s, not 70.6 s), and 127 members holding another start's death (its SUSPECT at 5.4 s) answered
  at 47.0-53.9 s, by 30 s and never by 60 s (it ended otherwise before 60 s: not traced); seed 3, the episode's holder answered at
  90.2 s (its next delivery to a holder of the ALIVE), three other holders at 90.4-92.2 s, and a late flood: 89 members that took a
  264-s-old SUSPECT as new at 272-275 s, each answered at its first forward by every line. The 20-s line would answer five of these
  holders (one at seed 1, four at seed 3, the episode's among them) about 60 s sooner, at their first delivery (27.7-32.1 s, the
  record then 22-27 s old).
- **What (2b) costs.** No frame and no wire change. The seen set is looked in as before; a repeat 30 s old or more costs one look
  in the member table, an accusation's ticket check (one signature) and at most one EVENTS frame of 152 bytes a (sender, key) a
  minute, only where a beaten repeat arrives (the measure above: 70, 466 and 411 answers in a 600-member swarm's first 8 minutes,
  10.6, 70.8 and 62.5 KB in all, under 0.25 B/s a member against SW2's 7.7-9.4 KB/s at its start). Nothing is kept beyond what 5a
  and (2) keep.
- **Considered for (2b):** (a) every repeat answered (no line): 233,592-348,598 answers in SW2's first 8 minutes, 83-87% of them to
  senders already holding the ALIVE, 35-53 MB in all (120-180 B/s more a member at a start): not taken; (b) a shorter line: 5 s and
  10 s still answer the piggyback's repeats (12,133-34,087 answers); 20 s gives 1,093-2,204, about half of them wasted, and would end
  five of the stale deaths traced about 60 s sooner (above); its waste grows with every refutation, and SW2's start deaths end
  before the case's first check (120 s) with 30 s too: not taken, named (G.27 (bp): to be weighed again on an hour's figures); (c) a
  longer line (60 s): 32-393 answers, almost none wasted, but a SYNC delivery under a minute after the first sighting waits for
  the next: the seed-2 episode's first holder answered 80 s later, and seed 2's 127 holders of another death not at all: not
  taken; (d) the age of the ALIVE held instead of the record's: an ALIVE that came late (itself by an
  answer) would hold back the answers just where the record is old, and a record seen long ago but refuted only now would be
  answered while the refutation's own flood still runs: not taken; (e) answering only what a SYNC carried: the frame does not say
  so, and a flag for one rule is a wire change; a late flood (a node that took the record as new long after) needs the answer as
  much: not taken; (f) a node stops piggybacking an event once it took an ALIVE that beats it: fewer stale repeats everywhere, but
  it changes 5a's piggyback for every event and the piggyback is also a repair of lost floods: named, not built (G.27 (bo));
  (g) the ALIVE flooded again when a beaten repeat arrives: frames for everybody where one to the one sender does it (as (2)'s
  (e)): not taken.
- **(2b): failure cases:**

  | Case | Seen | Done |
  |---|---|---|
  | a flood's echoes along other edges, its first seconds | first seen under 30 s before | dropped as before, not answered (D1-D3: 474,779-733,028 such repeats in SW2's first 8 minutes, none answered) |
  | the piggyback's repeats of an event already refuted | mostly under 30 s; a few later (a long queue at a start, a slow member's rare PINGs) | under 30 s nothing; later one answer a (sender, key) a minute, wasted where the sender holds the ALIVE (D1-D3: 75-813 repeats 30 s old or more in 8 minutes, 38-216 answers wasted); at most the piggyback's 6 repeats an event |
  | a SYNC partner's records of a death refuted, its SUSPECT seen here at its flood (SW2 seeds 2 and 3; seed 1's member that held one through its first 8 minutes) | 30 s or more | answered: its record goes there (the gap closed) |
  | a SYNC partner's delivery under 30 s after the record was first seen here | under 30 s | not answered by this node; its next SYNC (one a minute) or another holder answers (named: up to a minute more) |
  | a late flood: a node that took the record as new long after floods it on | 30 s or more at its neighbours that saw it | each of them that holds the ALIVE answers once a minute: at most its active view (5) and its piggyback's repeats' receivers, and none once it has taken the ALIVE but for its piggyback's tail (bounded, counted in `beaten_seen`) |
  | a record seen 10 minutes before or more | the seen entry pruned | a first sighting: (2) and (2a) as before |
  | the ALIVE held not signed after the record's mark ((2a)) | the mark | not answered, not counted again (`unbeaten` counts a record once) |
  | an accusation whose accuser is cut for its subject (5a.8), or whose ticket is not valid | as at a first sighting | not answered |
  | a record of an earlier life (5a.14) | before the seen set | dropped there, as before |
  | a record about this node | its own key | unchanged: 5a.4's answer is a first sighting's (a SYNC never sends a key its own record, 5a.6 (d2)) |
  | an ALIVE seen before | kind | dropped as before |
  | a head; a mute | (2)'s rule | answers nothing, as (2) |
  | many repeats from one sender | the (sender, key) minute, shared with (2)'s | one answer a key a minute |
  | a forged repeat | its signature, checked before the seen set (DIR-I14) | never answered |

- **(2b): tests (written 24 Nov):** mt-node's selftest BR's fourth part (Z holds m's card; b1's SUSPECT of incarnation 1, its ticket
  of 99.0 s, from n1 at 100.0 s and b2's, its ticket of 100.06 s, at 100.08 s; then m's ALIVE of incarnation 2 timed 100.05 s: m
  ALIVE. b1's SUSPECT again from n3 at 101.0 s and from n4 at 129.9 s: not answered; from n5 at 130.5 s: answered to n5 with that
  ALIVE, `beaten_seen` 1; from n5 at 140.0 s: not (the minute); from n6 at 141.0 s: answered; b2's again from n7 at 142.0 s: not
  answered and `unbeaten` unchanged ((2a)); m still ALIVE at incarnation 2): WRONG on v9.6c's headers' seen path (at n5's: a scratch
  copy with the seen path's answer taken out) and on a copy that answers every repeat (`again_s` 0: at n3's). SW2 at seeds 1-3 (the
  hour), D-06, SW4, TW1 and P44 at seeds 1-3 and the non-hostile list at seed 1 on dir-emu v24.
- **(2b) as built (24 Nov, mt-node v9.6d's headers, dir-emu v24; tools\mt-link\patches\v96d-dir-seen.py, v96d-dir-emu24.py,
  v96d-node.py):** mt-swarm.h: `SwarmConf::again_s` (30), `event_in`'s seen check sends a repeat of a SUSPECT, DEAD or LEAVE about
  another key from another node, first seen `again_s` or more before, to `beaten_again` (the first sighting's checks, then `beaten`
  with `again`), `beaten` returns whether it answered, `n_beaten_seen` (a part of `n_beaten`); dir-proto.h: `beaten_seen=` in `dir
  status` once nonzero, BR's fourth part; dir-emu v24: `records` gains `beaten_seen`; mt-node v9.6d: its version and BR's line.
- **(2b): its runs (dir-emu v24, 24 Nov, round 361; results\r361; each registered in scratch before it ran; evidence, not a
  verdict).** **SW2 PASS at seeds 1-3 for the hour:** no false-DEAD episode (v23: 0, 1 and 1), `beaten_seen` 5, 386 and 18,
  `beaten` 18,569, 16,150 and 11,717 (v23 19,127, 15,097 and 11,195), the mean sent 3,722, 3,657 and 3,464 B/s (v23 3,712, 3,635
  and 3,458: 0.2-0.6% more), the slow members' mean LHM at the end 1.26, 1.07 and 1.11 (v23 1.35, 1.21 and 1.17: lower at every
  seed, not traced); every trace moved. SW4 120 of 120 and TW1 PASS at seeds 1-3, D-06 at seeds 2 and 3 (307 and 306) and 15 of the
  non-hostile list's 16 lines at seed 1: `beaten_seen` 0, every figure and trace v23's. SP6 (5% loss): `beaten_seen` 2, its figures
  v23's, its trace moved. P44 FAIL at seeds 1-3 on its own faults (G.27 (bc)-(be)): 7 and 5, 9 and 5, 13 and 4 (v23 4 and 6, 7 and
  5, 13 and 3), `beaten_seen` 1,112, 1,215 and 1,226 (records of the split sent again after the heal). **D-06 seed 1: 302 of 310,
  FAIL (v23 307, PASS).** Traced (runs E1 and E2: diagnostic copies of v23's and v24's sources that print and give each version's
  figure and trace): in the whole run v24 answered one repeat, at 1,176.4 s, a returning member's LEAVE of incarnation 1 sent by a
  SYNC partner 182 s after the answering member first saw it, that member holding the returning member's ALIVE of incarnation 2:
  (2)'s own case, rightly answered; 14,480 other repeats 30 s old or more were looked at and left (each of the incarnation held:
  nothing to answer). The emulator draws each frame's delay and each minute's churn (who leaves and who arrives, and when) from one
  random stream, so from that one frame on v24's world is another draw: its 8 wrong head-minutes (7 a demanded member missing, 1 a
  gone member still ranked) fall at 1,290 s or later at six heads, v23's 3 at 1,470-1,890 s at two. Read as one seed's draw, as
  round 359 read D-06 at 20% mute; not proven (whether the members missed have anything to do with the answered one was not
  traced): D-06 over more seeds on both versions is owed (G.27 (bq)).
- **In real processes (rounds 441 and 443, 28 Nov 2026; tests owed T118 and T119, open item G.27 (bn); test_dirnet.py's N6
  and N6b on mt-node v9.6w):** six members, one killed and taken, started again on its folder (its incarnation 2): N6, every
  view whole again 0.36 s after its start and none below 5 for 60 s, no earlier life's record met (every counter 0); N6b, one
  member's home cut (natbox's --cut-file) from just after the kill until 20 s after the new start, so it comes back holding
  only the earlier death: every view whole 4.96 s after the cut was lifted, none below 5 for 60 s, `old_life=1` (DIR-I63:
  that record ignored at a node holding the newer card); DIR-I64's answer (`beaten=`) not reached in either. The measure on
  v9.6b (before 5a.14 and 5a.15) passes both frames too, with no counter: the frame's orders do not make round 358's fault
  (the newer card and incarnation beat the old record by 5a.4's own rules here), so these show the rule acting, not the fault.

### 5a.16 The others' rule follows X's own cut; a probe of three PINGs; a floor on DEAD at once; only a higher incarnation beats a SUSPECT (mt-node v9.6g's headers, the node itself in its own round after v9.6f; decision 211; round 369's helper, 24 Nov 2026; specified before its code)
- **The version's name (25 Nov, the manager):** round 369 wrote "v9.6g" for 5a.16's node before round 370 took v9.6g
  for the paths on Windows (link-spec 10, decision 212); 5a.16's node is built as **v9.6h**. Wherever 5a.16, 9a.11,
  11.3 and the headers say v9.6g for these rules, read v9.6h; the node's own round renames them (dir-emu v26's
  --version says the same).
  Round 375 built it (26 Nov): the headers' notes renamed and their floor's DIR-I65 made DIR-I67, the spec's number
  (tools\mt-link\patches\v96h-dir.py); mt-node's selftest lines OF and AT; tools\mt-link\out\mt-node-v96h.exe 6D86CE3C..; this
  spec's own v9.6g for these rules stays as written (read v9.6h); its whole list owed (tests owed 127).
- **The gap (9a.9 (1), 9a.10, 11.3's SP3c; the draft docs\others-rule-draft-5a16.md).** 5a's others' rule (an accuser named in two
  of X's refutations within an hour counts nothing about X, anywhere, for an hour; DIR-I32, kept by 5a.8) fires under loss: at 5%
  an honest neighbour is refuted twice in about 9 minutes (5a.8's own figure), and once every ticket holder of X is so voided, X's
  crash is never detected: no accusation is counted anywhere and no suspicion timer starts. The model: SS2 16 of 32 crashes, loss
  alone 12 of 13 (round 363), 13 of 18 and 11 of 13 at seeds 2-3 (round 365); the real code: dir-emu v25's SP3c, 25 and 22 of 30
  crashes never DEAD anywhere (round 366). Two refutations are what loss makes; only X can count the PINGs that tell loss from a
  liar (5a.8).
- **The rules (decision 211 (1)-(3); DIR-I32 restated; NEW DIR-I67).**
  (1) **X's own word.** When X refutes an accuser it has cut off by 5a.8 (8 refutations or more in the hour and over 3% of the
  PINGs that accuser sent X; the refutation that makes the cut included), it sets bit 7 of the refuting ALIVE's degree byte
  (`cut`, byte 45; X's signature covers it). Every refuting ALIVE that names an accuser X holds cut off carries it, so a node that
  missed one meets it again at X's next refutation of that accuser. The ALIVE that makes a cut is always of a new incarnation:
  when the cutting refutation answers an accusation of an older incarnation (5a.4's current ALIVE, no raise), X raises its
  incarnation for it, so that the ALIVE passes every node's seen set and is flooded on. A node that takes a refuting ALIVE with
  `cut` set (its signature checked: DIR-I14) neither counts nor forwards that accuser's SUSPECTs and DEADs about X until an hour
  after the ALIVE's own time (X's clock), and never longer than an hour from its own now; it takes the flag before 5a's state
  checks, whatever it holds of X (the flag is X's word about an accuser, not a state of X).
  (2) **Two refutations alone void nobody.** 5a's count of two refutations in an hour, kept by every node, is gone. X's own cut
  (5a.8) is unchanged: no ticket, NEIGHBOR or JOIN for the hour; the accuser's last ticket lapses 180 s after its signing, and
  from then nothing it says about X counts anywhere (DIR-I32's ticket).
  (3) **A probe is three PINGs** before a SUSPECT (5a.4's two, taken one PING further), each at the one before's timeout (the
  session's trip + 200 ms, x (LHM + 1)); the buddy probe likewise. Without it (1) lets loss's false accusations flood (round 363's
  D3: 19,522 false SUSPECTs an hour at 5% loss, a member 15.7 kB/s); at 5% loss each way a probe then fails falsely with
  probability about 0.0975^3 = 0.09% (two PINGs: 0.95%).
  (4) **A floor on DEAD at once (open item 34 (e)).** DEAD by the confirmations (C = degree - 1, degree >= 3) is never declared
  sooner than **2.5 s** after this node took the member SUSPECT (its first counted accusation of that incarnation, on its own
  clock): until then the member stays SUSPECT, a refutation that arrives beats it as any refutation does, and the node's tick
  declares it at the floor's end. Lifeguard's suspicion timer is unchanged. Why: with (1), a member 2 s slow to every message
  (Lifeguard's case) is no longer hidden by the voiding of its accusers, and each ticket holder's buddy probe fails within about
  a second, so 5a's confirmations made it DEAD before its refutation could arrive (round 363's D1: 86 false DEADs an hour). The
  value is the model's (9a.11): of the candidates 2.5 s, 3 s and Tmin (5.56 s at 600), 2.5 s alone keeps SS1's crash p95 under
  D-03's 5 s at every seed (4.45-4.84 s; 3 s: 5.19-5.89; Tmin: 7.69-7.79), and under 5% loss without slow members its crash p95
  is 4.72-4.99 s (none: 7.06-7.98). No candidate brings SS2's slow members' false DEADs to SW2's 1 an hour (none: 108-124 an
  hour; 2.5 s: 44-66; 3 s: 42-60; Tmin: 19-27): the floor halves them, and what is left is not the floor's to end
  (of seed 1's 66 at 2.5 s, 58 are slow members'; at the first node that held each, 29 came at once, the confirmations
  complete more than 2.5 s after its first counted accusation, 12 at the floor's end and 25 by the timer: their refutations
  come later still, What it costs below; open item 34 (k)).
  (5) **Only a higher incarnation beats a SUSPECT (open item 34 (g)).** mt-swarm.h took a first-seen ALIVE of the incarnation a
  SUSPECT holds as ALIVE and cleared its accusations (v9.5c-v9.6f), against 5a's text ("an ALIVE with a higher incarnation beats
  SUSPECT and DEAD of a lower one") and SWIM. Round 369 looked for the code's reason and found none: 03.6's first code (v9.5c)
  wrote the DEAD and LEFT case ("a late ALIVE of the same incarnation: refused (SWIM)") and let a SUSPECT fall through to
  `inc < m.inc`; no text, commit or test names a case that needs it. Every path that brings X's ALIVE of the incarnation
  suspected either meets an older incarnation's SUSPECT (5a.4's answer, the self-check's, 5a.15's: it beats it as before) or
  carries the accusation back to X, which then raises (a new neighbour's ALIVE comes with what the other end holds against it;
  the buddy rule's PING carries the SUSPECT): the SUSPECT then ends by X's raise. So the code follows the text: such an ALIVE is
  kept as the latest ALIVE X signed (5a.15 (1)) and changes nothing else (`same_inc=`, `same_inc_kept`).
  (6) Nothing else changes: 5a.4's answer to an older incarnation's accusation, G.5 (c)'s budget, 5a.8's cut, 5a.14, 5a.15.
- **The flag on the wire, and why there.** The ALIVE stays `1 | key (32) | incarnation (u32) | time (u64 ms) | degree (u8) |
  refutes (32) | sig (64)`, 142 bytes; its degree byte is `cut (bit 7) | degree (bits 0-6)`. Events travel back to back in PING,
  ACK and EVENTS frames with no length of their own: a receiver knows an event's length from its kind alone (mt-swarm.h's
  `ev_size`). No mt-swarm.h since v9.5c reads an ALIVE's degree byte (the degree a rule uses rides in the ticket: G.5 (b)), and a
  degree is at most the active view's 5 (127 the bound kept), so no node before v9.6g sets the bit, none reads it, and every node
  checks the signature over it. **Considered:** (a) **the draft's 143-byte ALIVE** (a `flags` byte before the signature): a node
  before v9.6g reads 142 bytes, fails the signature, takes the 143rd byte as the next event's kind and drops the rest of the
  frame: every refutation from a v9.6g node would be lost at an older one (its own false DEAD there): not taken. (b) **a new event
  kind, sent only when the flag is set** (the draft's "the flag byte present only when set"): an older node's `ev_size` is 0 for
  it and it stops reading the frame there: the cutting refutation and every event after it in that PING, ACK or EVENTS frame lost
  at older nodes: not taken. (c) **a version gate** (a new ALIVE only to neighbours that say they read it): a flooded event is
  signed by its subject and cannot be re-encoded for each receiver by its forwarders: not taken. (d) **a separate signed CUT
  event** beside the ALIVE: a second message to keep, flood and match, and an older node's frame stops at its kind as in (b): not
  taken. (e) **the seen set keyed by the flag too** (so that a same-incarnation ALIVE with the flag passes it): it changes 5a's
  flood for every ALIVE; the raise of (1) does it for the one ALIVE that needs it: not taken.
- **A v9.6g node and an older one (v9.6f and before) in one swarm:**

  | Case | Seen | Done |
  |---|---|---|
  | a v9.6g X's flagged ALIVE at an older node | 142 bytes, a valid signature; the bit never read | taken as the refutation it is; that node keeps its own rule (two refutations void), as today: no new failure there, and 9a.9 (1)'s gap stays at that node until it is updated |
  | an older X's ALIVE at a v9.6g node | the bit clear | nothing voided by it (the safe side: an accuser of an older X keeps counting; X refutes each accusation, G.5 (c)'s budget caps what is forwarded, and X's own cut ends the accuser's tickets 180 s after the last one at most) |
  | a swarm of both | older nodes still void by two refutations, and drop what they void | a crash is detected through the v9.6g nodes' accusations; where every path between them crosses older nodes, as today (named: the rule's whole effect needs every node at v9.6g) |
  | an older node that reads an ALIVE's degree | none exists (v9.5c's mt-swarm.h never did; swarmsim's `--degree alive` is a model of 03.6's first text) | none |

- **Why X's word is enough (the draft's).** The rule is about accusations of X: only an alive X refutes, and an alive X loses
  nothing by being accused. A hostile X that flags honest accusers only makes its own crash harder to see, which a hostile X can
  do anyway by refuting. The share needs the PINGs between X and the accuser, which only X counts (5a.8: "none can count against
  PINGs"); X's signed flag carries the result, not the counts.
- **What it costs.** No byte on the wire (the ALIVE stays 142). A crash: one probe timeout more (the third PING: its trip + 200
  ms) and DEAD at once no sooner than 2.5 s after the first counted accusation (9a.11). A liar at the accusation limit is counted
  until X cuts it, about 80 s (8 refutations at one a 10 s; 5a.8: 1.3 minutes median) against about 20 s before, each accusation
  refuted at once and G.5 (c)'s budget capping what is forwarded. A cut decided on an older incarnation's accusation costs one
  raise. **Measured, not foreseen by the draft (9a.11): a member 2 s slow to every message is accused without end.** Every
  probe of it fails (its ACK comes 2 s late), its accusers are no longer voided, and each accusation and each refutation is
  flooded: with 5% of the members so (SS2), 15,000-21,000 false SUSPECTs an hour and a member sends 13.2-15.3 kB/s at every
  floor tried (DIR-I2's 12,500 exceeded; 4.2-4.4 kB/s with no slow member), and 19-66 false DEADs an hour stay (2.5 s:
  44-66); the slow members cut their accusers in turn (5a.8; 613-886 cuts an hour said by a raise alone, 0.43-0.61 M flags
  taken), and their refutations reach the swarm late (not traced further: D0's counts below). 5a.16 trades a loss that hid every crash for a slow
  member that is accused without end (before it, the others' rule voided its accusers and hid both). **Named, not built, for
  the founder (open item 34 (k)): a late ACK as a measure of that target's answer time** (**built as 5a.17: round 372,
  decision 213**; the prober's next PING to it waits
  for the target's last answer time + 200 ms, x (LHM + 1), as TCP's retransmission timer learns a path's trip; Lifeguard's
  LHM is one number for all targets, and with one slow neighbour of five it stays near 0). Round 369's diagnostic of it on a
  scratch copy of the model (9a.11, D1 and D2: SS2 seed 1, not a rule of this spec): 0 false DEADs an hour, 2,108 false
  SUSPECTs an hour and a member 4.46-4.52 kB/s, with the floor or without it; a crash of a slow member then waits for its own
  longer timeouts (crash p95 7.51 s with no floor, 8.50 s with 2.5 s).
- **Failure cases:**

  | Case | Seen | Done |
  |---|---|---|
  | 5% loss: an honest neighbour's probes fail now and then | three PINGs lost: about 0.09% of its probes; its refutations far under 3% of its PINGs | never voided anywhere (two refutations void nobody): X's crash is DEAD by the confirmations |
  | a crash | three unanswered PINGs at a ticket holder | SUSPECT flooded, buddy probes (three PINGs each), DEAD when every other holder confirmed, no sooner than 2.5 s after the node's first counted accusation; else the suspicion timer |
  | a liar accusing X at the limit | 8 refutations in about 80 s, over 3% of its few PINGs | X cuts it and flags it in the eighth refuting ALIVE and every later one naming it: voided wherever those reach, for an hour; its tickets lapse within 180 s |
  | a node that missed the flagged ALIVE (loss) | the cut accuser's next accusation | counted there; X refutes it and that refutation carries the flag again; after the ticket's 180 s nothing it says counts |
  | the cut decided on an accusation of an older incarnation | 5a.4's current ALIVE would be dropped as seen | X raises for it: the flagged ALIVE is new everywhere, flooded |
  | a replayed flagged ALIVE | its own time | voids until an hour after that time, never longer; over an hour old: nothing |
  | X's clock ahead | the ALIVE's time in the future | voids at most an hour from the receiver's now |
  | a forged flag | the signature (DIR-I14) | refused |
  | a hostile X that flags honest accusers | its own ALIVEs | only X's own crash is the harder to see, which a hostile X can do by refuting |
  | an ALIVE with `cut` and no accuser named (zeros) | `refutes` | the flag ignored |
  | a link at 10% loss (5a.8's named limit with two PINGs: 3.4% refuted) | three PINGs: about 0.7% refuted (0.19^3) | no longer cut: 5a.8's line moves to about 17% loss (0.31^3 = 3%) |
  | a member 2 s slow to every message (Lifeguard's case) | its holders' probes fail; its refutation comes 2 s after the accusation reaches it | the floor holds DEAD at once 2.5 s from each node's first counted accusation: its refutation beats it there (9a.11); its accusers are not voided (bytes: What it costs) |
  | a first-seen ALIVE of the incarnation a SUSPECT holds | (5) | kept as the latest ALIVE; SUSPECT stays until X's raise or the timer |
  | a member 3 s slow or more | its refutation after the floor | DEAD at once at the floor's end, then refuted (DIR-I15's 2 s after its refutation is heard): named, the floor's line |
  | an older node's ALIVE | the bit clear | nothing voided (the table above) |

- **Invariants:** **DIR-I32 restated (5a.16):** a SUSPECT or a DEAD counts only with a valid ticket of its subject signed for its
  accuser (unchanged); an accuser's accusations about X are voided at a node only when that node took an ALIVE signed by X whose
  `cut` bit is set and whose `refutes` names that accuser, and then until at most an hour after that ALIVE's own time and at most
  an hour after the node took it; nothing else voids them (two refutations do not). **NEW DIR-I67** (DIR-I65 and DIR-I66 are draft
  5c.11's): no node takes a member DEAD by the confirmations sooner than the floor (2.5 s) after it took that member SUSPECT, and
  a refutation that arrives within the floor beats the SUSPECT. **DIR-I14** holds (the flag is X's signature); 5a's "only a higher
  incarnation beats a SUSPECT" holds in the code (5).
- **Tests (written 24 Nov):** mt-node's selftest OF (mt-swarm.h's `others_selftest`; mt-node's line in its own round): (A) X
  refutes aa, which sent it 10 PINGs, eight times 11 s apart: refutations 1-7 carry no flag, the eighth (5a.8's cut) carries it
  and aa leaves X's view; (B) a node that took X's first two refutations still counts aa's next SUSPECT of X; (C) one that took
  the eighth drops it; (D) a flagged ALIVE timed over an hour before voids nothing; (E) a cut on an accusation of an older
  incarnation is said by a raised, flagged ALIVE; (F) a first-seen ALIVE of the incarnation suspected leaves the SUSPECT, a
  higher one beats it; (G) with the floor three confirmations within 0.6 s leave the member SUSPECT until 2.5 s after the first
  and DEAD at the next tick, with none DEAD at once, and a refutation inside the floor beats it. Each part FAILs on a copy of the
  headers without its rule (round 369: six copies, each failing OF at its own part only). SY at three PINGs (the third at 1.0 s,
  the SUSPECT at 1.5 s); DS and SR, whose three DEADs of one instant are 5a.6's case, run with no floor. swarmsim's SC13 (the
  floor) and SC14 (the flag), each FAILing on a copy without its rule. dir-emu v26: SP3c, SW1 and SW2 at seeds 1-3, D-03 and
  round 361's sixteen lines at seed 1. Owed to mt-node's own round: OF's line, and a real-process case of a v9.6g node and a
  v9.6f node in one swarm (a flagged ALIVE taken by the older node as a refutation).
- **As built (24 Nov, mt-node v9.6g's headers, dir-emu v26; tools\mt-dir\patches\r369-emu26.py; the model
  tools\chain-sim\patches\r369-model.py):** mt-swarm.h: `ALIVE_CUT`, `alive`'s `cut_flag`, `refute` (5a.8's count first, the
  flag, `n_cut_raise`), `take_cut` (`n_flags`), the ALIVE branch without 5a's count of two and with (5) (`n_same_inc`),
  `dead_floor` and `susp_timeout`'s floor path, `event_in`'s DEAD at once behind the floor (`n_floor_held`),
  `SwarmConf::probe_tries` 3 and `dead_floor_s` 2.5 (a negative value: Tmin), `others_selftest`, SY at three PINGs; dir-proto.h:
  `cutflags=`, `cut_raise=`, `floor_held=`, `same_inc=` in `dir status` once nonzero, DS and SR with no floor; dir-emu v26
  (11.3). mt-node is not rebuilt in round 369.
- **Its runs (24 Nov, round 369; results\r369; each registered in scratch before it ran; evidence, not a verdict):** the model in
  9a.11, dir-emu v26 in 11.3's round-369 paragraph. **What 5a.16 mends:** under 5% loss every crash is detected again, on the
  model (no crash undetected in 36 runs) and in the real code (SP3c: none of 90 crashes at seeds 1-3 undetected; v25: 25 and 22 of
  30), at about half v25's bytes (8.2-8.4 kB/s against 14.4) and with a twelfth of its accusations. **What it costs, measured:**
  (a) D-03's 5 s p95 is missed in the emulator by 0.4-1.3 s (SP3c's members 5.71-6.27 s, its heads 5.24-5.78 s; D-03 5.39 s, SW6
  6.01 s, both PASS on v25), mostly by the third PING over cross-region trips (with no floor D-03 5.30 s, SW6 5.36 s), while the
  model's one region keeps SS1 under it with 2.5 s; (b) a member 2 s slow is accused without end (SW2: 16, 18 and 0 false-DEAD
  episodes, a member 16.1-22.5 kB/s against v24's 3.5-3.7; the model's SS2 13.2-15.3 kB/s); (c) SW1's liars are counted until each
  subject's own cut: no false DEAD at any seed, but a member sends 46.1-52.6 kB/s, about a quarter over v25's 42.6 kB/s at seed 1,
  which was itself over DIR-I2 (SW1 had not been run to its end since v21). All three are the founder's (open item 34 (k)-(m));
  the late ACK as a target's answer time (What it costs) is the candidate for (b); for (a), a buddy probe of fewer PINGs than the first prober's (it confirms an
  accusation already made, so its false failure costs a SUSPECT that the confirmations of others must still complete), or a
  shorter floor once (b) is mended (the diagnostic's D2: with the late ACK no floor was needed), are named, not measured.

### 5a.17 A target's own answer time: a late ACK teaches the probe's last wait (mt-node v9.6h's headers, with 5a.16; decision 213; round 372's helper, 25 Nov 2026; specified before its code)
- **The gap (5a.16's What it costs; open item 34 (k)).** Under 5a.16 a member 2 s slow to every message (Lifeguard's case: SW2,
  SS2) is accused without end: its ACK comes 2 s after the PING, so every probe of it fails within 3 x (its trip + 200 ms), its
  accusers are no longer voided (5a.16 (2)), and each accusation and each refutation is flooded. dir-emu v26's SW2: 16, 18 and 0
  false-DEAD episodes at seeds 1-3, a member 16.1-22.5 kB/s (v24: 0, 3.5-3.7 kB/s); the model's SS2: 44-66 false DEADs an hour at
  the 2.5-s floor, 13.9-15.1 kB/s. 5a's LHM (Lifeguard) is this node's own health, one number for all its targets: a prober with
  one slow neighbour of five keeps it near 0, and a slow target says nothing of its prober. Decision 213 (the founder, 25 Nov,
  about 18:05): mend the slow member first; the design delegated.
- **Prior art, and how this differs.** SWIM (Das, Gupta, Motivala 2002) waits one fixed timeout for an ACK, then asks k other
  members to probe (PING_REQ), and takes any ACK inside the protocol period. Lifeguard (Dadgar, Phillips, Currey 2018; HashiCorp's
  memberlist) adds the local health multiplier (a node that misses ACKs or is itself suspected stretches its own timeout and
  period: the fault may be its own), the NACK (an indirect probe's helper says it got no ACK either, so the prober can tell its own
  trouble from the target's) and dynamic suspicion (the suspicion timeout falls as independent confirmations come); 5a carries LHM
  and dynamic suspicion, not the NACK (5a's head: no indirect probe). TCP's retransmission timer (Jacobson 1988; RFC 6298) learns
  each path's trip (SRTT + 4 x RTTVAR) and takes no sample from a retransmitted segment (Karn's rule); adaptive failure detectors
  (Chen, Toueg, Aguilera 2002; the phi accrual detector, Hayashibara et al. 2004, in Cassandra and Akka) learn each monitored
  node's arrival times. **This rule is that per-target learning, fitted to SWIM's probe:** (a) only the target's own ACK of a PING
  this node sent it teaches (each PING has its own seq, so Karn's ambiguity does not arise, as with TCP's timestamps, RFC 7323);
  (b) a late answer raises the learned time at once and each answer under it halves it (no smoothed mean: while a mean rose, the
  probes between would fail, each failure a flooded accusation); (c) it is capped, so a slow member's crash keeps a bound; (d) it
  lengthens only the probe's last wait: the PINGs keep 5a.4's pace, so a lost datagram is still met by three PINGs.
- **The rules (NEW DIR-I68).**
  (1) **An answer.** An ACK from X whose seq is one of the PINGs this node sent X (a probe's or a buddy probe's), arriving at most
  3 s (the cap) after that PING, is X's answer; its time `a` is its arrival less that PING's sending, on this node's clock. Nothing
  else is an answer: no event (an ALIVE, a refutation), no frame of a third node, no ACK of another key's PING (a seq is matched
  with its key), no ACK of the passive check's PING (5a: not a probe).
  (2) **What an answer teaches.** Only an answer to a PING sent while X was in this node's active view, its link not repathing,
  teaches (a PING to a ticket held outside the view may open a session, and its time would be the opening's: 02.15's DL1, 1-20 s
  over a relay). X's learned answer time A(X): none at first; an answer later than X's own timeout at LHM 0 (5a.4: its trip + 200
  ms, over a relay twice its trip + 200 ms) sets A(X) = a when none is held; once one is held, an answer longer than A(X) sets
  A(X) = a, and one no longer sets A(X) = max(a, A(X) / 2); A(X) is forgotten once it is no longer above X's own timeout at LHM 0
  (it would lengthen nothing).
  (3) **What it changes: the probe's last wait.** A probe of X sends its PINGs as 5a.4 and 5a.16 (3) say, each at the one
  before's timeout; an ACK to any PING of the probe answers it (Lifeguard: LHM - 1); the probe's last PING waits max(its own
  timeout, A(X) + 200 ms) before the probe fails (a SUSPECT, or the buddy rule's confirmation). The learned part is not multiplied
  by (LHM + 1): it was measured here, this node's own lateness then included. With no A(X), a probe is 5a.16's to the millisecond.
  (4) **The cap: 3 s.** An ACK more than 3 s after its PING is no answer, so A(X) <= 3 s and the last PING waits at most max(its
  own timeout, 3.2 s). A member slower than that is accused as under 5a.16 (named: the floor's line, 5a.16's failure table).
  (5) **Its state.** For each X: A(X), one number, kept only while X is in the active view or its ticket is held (looked at with
  5a's 10-s prune) and forgotten at once when X goes DEAD or LEFT here. For each PING of a probe: its key, seq, sending time and
  own timeout, kept while its probe is open and, once the probe ended, until 3 s after its sending (an answer after the probe
  failed still teaches); at most 64 PINGs of ended probes, the oldest out. Nothing is sent, and nothing is kept about a key this
  node never probed.
  (6) **A restart, a wake, a new incarnation.** This node's restart and its wake (a tick gap over 5 s: 5a) forget every A and
  every PING kept: a time across the gap is no answer. X's new incarnation (a refutation, X's wake or start) leaves A(X) as it is:
  a slow X refutes, and forgetting then would undo the rule; X's restart reaches A(X) through X's DEAD or LEFT here (forgotten),
  else through its answers ((2) brings A(X) down to them).
- **The bound.** At LHM 0 a probe of X fails at most 2 x T + max(T, A(X) + 0.2 s) after its first PING (T: X's own timeout;
  5a.16: 3 x T). With 11.2's trips (a relayed pair across regions: T up to about 0.96 s) and A(X) at the cap that is 5.12 s.
  **A slow member's own bound:** its crash is first SUSPECTed within one round-robin turn of its ticket holders (at most 2 x 5 - 1
  periods: 4.5 s) and 5.12 s; DEAD by the confirmations within one more such probe and the floods (about 5.5 s more: about 15 s
  in all), else by the suspicion timer, at most Tmax = 20 s after a node took it SUSPECT: at most 4.5 + 5.12 + 0.3 + 20 = 29.9 s,
  inside D-03's 30 s max. For a member 2 s slow (A(X) about 2.05-2.4 s) its first SUSPECT comes about A(X) + 0.2 - T later than
  a normal member's (about 1.5-2.2 s). A normal member (no A(X)): 5a.16's. LHM scales T as 5a says, and every bound of 5a with it.
- **Which answers teach, and who can stretch a wait.** An answer is an ACK under X's own link key (the sealed session: no third
  node can make one) to a seq this node chose and sent to X alone. X can stretch only its own wait, by answering late, and only to
  the cap: only X's own crash is then the later to see, which a hostile X can hide anyway by never crashing. A relay of the session
  (link-path-spec 8) can delay X's ACKs as it can delay or drop any datagram (a drop already makes a false SUSPECT): it stretches
  this node's wait for X, to the cap at most, at this node only (A(X) is never sent); X's crash is still found by its other ticket
  holders' probes, and here within the bound above. No event, no flooded word and no third node's frame teaches anything, so no
  hostile helper can stretch the wait for an honest target: there is no relayed answer here (5a: no PING_REQ, no NACK).
- **Considered, not taken.** (a) **Every PING waits A(X)** (round 369's scratch diagnostic, 9a.11's D1 and D2: the last answer
  time + 200 ms, x (LHM + 1), for each PING): a slow member's probe then fails after 3 x (A(X) + 0.2 s), about 6.8 s at LHM 0, its
  buddy probes as long, and its crash with degree 1 or 2 (DEAD by Tmax alone) passes 30 s unless the cap is under about 1.5 s,
  short of a 2-s member. (b) **The learned part x (LHM + 1)** (the diagnostic's): LHM is this node's health, which the answer time
  already measured; at LHM 8 a 2-s target would wait 20 s. (c) **TCP's SRTT and RTTVAR** (RFC 6298): its first sample makes the
  timeout three times itself (6.2 s for a 2-s member), and a rise takes several samples, each failed probe between them a flooded
  accusation. (d) **An answer relayed by a third node** (SWIM's PING_REQ, Lifeguard's NACK): none exists here, and a helper's word
  is not the target's answer: a hostile helper could stretch an honest target's wait. (e) **X says it is slow** (a field in its ACK
  or ALIVE): its word stretches only its own wait, which its answers already do, and it is a wire change. (f) **A slow target
  probed less often** (its period): the period is this node's (Lifeguard), and the target's crash would be seen later still. (g)
  **A higher floor or Tmin** (9a.11): measured, no value brings SS2 to SW2's 1 false DEAD an hour.
- **No wire change.** The rule reads ACKs as they are (5a: seq | m | events) and sends nothing new; it is each node's own.
  **A v9.6h node and an older one in one swarm:**

  | Case | Seen | Done |
  |---|---|---|
  | a v9.6h prober, an older target | the same ACK | it learns; nothing changes at the target |
  | an older prober, a slow v9.6h target | no rule there | it accuses as its version does (5a.16 at v9.6h's floor, else its own); the target refutes |
  | a swarm of both | a slow member accused by older probers only | each older prober counts one accusation; the v9.6h holders, which learned, do not confirm, so DEAD at once (C = degree - 1) does not come; its refutation ends each SUSPECT |

- **Failure cases:**

  | Case | Seen | Done |
  |---|---|---|
  | a member 2 s slow, a new neighbour's first probe of it | three PINGs unanswered at 5a.4's pace | one SUSPECT, as under 5a.16; its ACKs, 2 s after their PINGs, teach A(X); its refutation ends the SUSPECT; its other ticket holders, which learned already, answer their buddy probes and do not confirm: no DEAD at once |
  | that member, every later probe | its ACK after its PING's own timeout, before A(X) + 200 ms | the probe answered: no accusation, nothing flooded |
  | it answers 1 s late now, or on time | answers under A(X) | A(X) halves to them, or falls to the answer; forgotten once at or under its own timeout (from 2 s: four on-time answers, about 10 s at one probe of it each 2.5 s) |
  | it crashes | no ACK | SUSPECT at its probe's end, about A(X) + 0.2 - T later than a normal member's; the bound above |
  | a member slower than 3 s | no answer within the cap | accused as under 5a.16 (named: the floor's line) |
  | a lost PING or ACK, the target slow or not | another PING of the probe answered | it counts (an ACK to any PING of the probe answers it) |
  | an ACK after its probe failed (the SUSPECT signed) | within 3 s of its PING | it teaches A(X); the SUSPECT stands until X refutes it |
  | a hostile target answering late on purpose | its own answers | only its own wait stretched, at most to 3.2 s: only its own crash seen later |
  | a relay holding X's ACKs | late answers | this node's wait for X stretched, at most to the cap, here only; X's crash still found within the bound |
  | an ACK from another key carrying our seq; a third node's event; an ACK of a seq never sent | the (key, seq) pair; not an ACK | nothing taught |
  | a PING to a key outside the active view (a buddy probe of a ticket held; a session opening) | at its sending | its ACK answers its probe and teaches nothing |
  | this node slow (it handles every message 2 s late) | late answers from every neighbour | each A about 2 s: it accuses none falsely; its LHM falls with its answered probes |
  | this node restarts or wakes | its start; a tick gap over 5 s | every A and every PING kept forgotten |
  | X refutes (a new incarnation) | its ALIVE | A(X) kept |
  | X DEAD or LEFT here | its state | A(X) forgotten |
  | the link repaths (path state 2) | 5a's probe rule | the probe dropped as before; its PINGs teach nothing |

- **Invariant NEW DIR-I68:** a node's wait for a target's answer is longer than 5a.16's only by what that target's own ACKs to that
  node's PINGs, sent over the active link, taught it, never by another node's word; it never passes max(5a.4's timeout, 3.2 s)
  after the probe's last PING; an answer no longer than the learned time halves it, or brings it to that answer, and once it
  lengthens nothing it is forgotten; a node's restart or wake forgets it. With no late answer from a target, its probes are 5a.16's.
- **Tests (written 25 Nov, before the code):** mt-node's selftest AT (mt-swarm.h's `answer_selftest`; mt-node's line in its own
  round): C's neighbour c (a trip of 50 ms, so its timeout is 0.25 s) answers 2 s late. (A) The first probe: three PINGs 0.25 s
  apart and a SUSPECT at the third's timeout (0.75 s), as under 5a.16. (B) Its three ACKs, each 2.05 s after its PING, teach
  A(c) = 2.05 s. (C) The next probe sends its three PINGs at 5a.4's pace and the ACK of its first, 2.05 s after it, answers it: no
  SUSPECT, LHM down by one. (D) An ACK from another key carrying the seq of a PING to c, and an ACK of a seq never sent, teach
  nothing. (E) An ACK 3.5 s after its PING teaches nothing. (F) With c answering in 50 ms, A(c) is forgotten at the fourth answer,
  and an unanswered probe's SUSPECT comes at 0.75 s again. (G) c crashed with A(c) = 2.05 s: the SUSPECT at the last PING's
  sending + 2.25 s (2.75 s after the first PING). (H) A wake forgets A(c); c's refutation does not; c's LEAVE (LEFT here) does.
  Each part FAILs on a copy of the headers without its rule. mt-swarm.h holds a ticket only from an active neighbour (`held_`
  follows the active view), so its probes always go over the active link; the model's ticket holders may be outside the view, and
  SC15 checks that case. SY, OF, DS and SR have no late ACK and keep their figures. swarmsim's SC15 (5a.17 on two nodes driven by
  hand: a 2-s target's first probe fails and its late ACKs teach, the next probe is answered, on-time answers forget it within
  five, an answer over the cap or to a PING sent outside the active view teaches nothing; with the rule off the second probe fails
  too), FAILing on a copy without its rule. dir-emu v27: SW2 and SP3c at seeds 1-3, round 361's sixteen lines at seed 1. Owed to
  mt-node's own round: AT's line, and a real-process case of a slow member (mt-node's link measures its trips; the rule reads what
  the link gives).
- **As built (25 Nov, mt-node v9.6h's headers, dir-emu v27; tools\mt-dir\patches\r372-emu27.py; the model
  tools\chain-sim\patches\r372-model.py):** mt-swarm.h: `SwarmConf::answer_cap_s` (3; 0 gives v9.6g's probe exactly) and
  `ping_gap` (1: open item 34 (l)'s, measured, not a rule), `Ping`, `Probe::pings` (a probe's PINGs so far), `Sent` and `sent_`
  (the PINGs of ended probes, 64 at most), `ans_` and `answer_of`, `probe`'s last wait, `ack_in` (an ACK to any PING of the open
  probe answers it, else an ended probe's PING's answer within the cap), `learn`, `ended`, the counters `n_ans_taught`,
  `n_ans_late` and `n_ans_forgot`, the restart's and the wake's clearing, DEAD and LEFT forgetting, the 10-s prune; `answer_selftest`
  (AT); dir-proto.h: `ans_taught=` and `ans_late=` in `dir status` once nonzero; dir-emu v27 (11.3). The header selftests 44 of 44
  (HEAD's 43 of 43); AT FAILs on each of eight mutated copies at its own part only (no wait: (C); no halving: (F); no cap: (E); the
  key not matched, taught to the PING's key or to the sender: (D) twice; a wake keeping it: (H); only the current PING answering:
  (C); a LEAVE keeping it: (H)). swarmsim's SC15 FAILs on four (no wait, no halving, no cap, taught outside the view). mt-node is not
  rebuilt in round 372.
- **Its runs (25-26 Nov, round 372; results\r372; each registered in scratch before it ran; evidence, not a verdict):** the model
  in 9a.12, dir-emu v27 in 11.3's round-372 paragraph. **What 5a.17 mends:** a member 2 s slow is no longer accused without end:
  SW2 0, 0 and 0 false-DEAD episodes at seeds 1-3 (v26 16, 18, 0) at 3.22-3.37 kB/s a member (v26 16.1-22.5; v24 3.46-3.72), the
  slow members' mean LHM 0.00 (v26 5.24-5.82); the model's SS2 0 false DEADs an hour at every seed (5a.16 alone 44-66) at 4.5-4.7
  kB/s. Where no answer comes late (SS1, SS2 without slow members, SP3c, the sixteen lines of round 361's list, SW1) every trace
  is 5a.16's: it changes nothing there. **What it leaves:** (l) D-03's 5 s p95 still missed across regions (SP3c's members
  5.71-6.27 s), and neither of (l)'s two measured candidates reaches it at every seed alone (11.3); (m) SW1's 52.6 kB/s, traced by
  frame: the liars' accusations and the refutations each draws (11.3); the model's SS2 false removals 9-12 an hour (9a.12), not
  traced. Owed: mt-node's line AT in its own round (v9.6h, round 375), and a real-process case of a slow member, which needs the
  swarm's answers delayed inside the node: a natbox delay would delay the link too, the link would measure that trip, and 5a.17
  would not engage (named, not built).
- **A real-process case of a slow member (mt-node v9.6u; round 438; open item G.34 (n); specified before its code).** A test
  switch (named): `MTD_TEST_ACK_DELAY_MS=N` with MTL_TEST (0 < N <= 3,000): this node's swarm ACKs (the answers to the PINGs,
  the frame 5a.17 is about) wait N ms inside the node before they go, in their order; nothing else of the node or its link is
  delayed (its link's checks and KEEPs, its other frames); while it is on, `dir status`'s DIRSPEEDS line says `acks_delayed=N`.
  test_dirnet.py's NEW N5, a frame of its own (as N4's: six members of a block of their own, each behind its own full-cone home,
  invited one way, no head): member 0 runs with N = 2,000 (SW2's slow member), the five others as they are; once every member's
  view holds the five others (90 s at most), for 180 s no member's DIRSWARM `dead=` rises (none takes anyone DEAD: there is no
  crash; the slow member is never taken DEAD, 5a.17's rule), at least one of the five says `ans_taught=` above 0 (member 0's late
  ACKs taught a probe's last wait) and member 0's `acks_delayed=` is above 0; the probers' `suspects=`, member 0's `inc=` and
  `refuted=` written down.
  *As built and run (round 438, mt-node v9.6u):* `dir_ackq` and its flush in the dir tick, the switch in `dir_dg_send`, the answer
  cap switch in `dir_node_make`, DIRSPEEDS's `acks_delayed=`. N5 on v9.6u (5a.17 on): every view whole 0.39 s after the
  invitations, in 180 s no `dead=` rise anywhere, each prober suspected s0 once (its first probe, before it learned) and its
  `ans_taught=` 94-106, s0's incarnation 1 to 6 (five refutations), 994 ACKs delayed. The measure, every member with
  MTD_TEST_ANSWER_CAP_S=0 (5a.17 off): no `dead=` rise either (each SUSPECT refuted in time), but 8-30 suspicions a prober, s0's
  incarnation 1 to 33 (31 refutations), `ans_taught=` 0: 5a.17 takes a slow member's accusations from about 30 to one a prober. A second test switch (named), `MTD_TEST_ANSWER_CAP_S=0` with MTL_TEST, sets the cores'
  answer cap to 0 (5a.17 off: v9.6g's probe exactly): N5 with `--no-answer-time` gives it to every node, the measure (written
  down: I expect node 3's .card renamed .gone at some node within the 180 s).
### 5a.18 The probe's third PING with its second, and a floor of 1.5 s (mt-node v9.7b, dir-emu v31; decision 248 (k); round 525's run, round 528; open item G.34 (l))
- **Why.** D-03 asks a crash gone at every head that ranked it within 5 s p95 (DIR-I1). Under 5a.16 and 5a.17 the emulator gave
  5.39-5.75 s (D-03), 5.70-6.01 s (SW6) and 5.71-6.27 s (SP3c's members) at seeds 1-3 (dir-emu v27). Of the two candidates the
  model chose (9a.12), each alone missed at some seed (11.3's table: the third PING sent with the second, D-03 5.25-5.47 s; a
  floor of 1.5 s, SW6 up to 5.90 s and SP3c's members up to 6.47 s). Decision 248 (k): run the two together, take the one that
  meets 5 s with fewer bytes, else restate D-03.
- **The run (round 525; dir-emu v29 with `--ping-gap 0 --dead-floor-s 1.5`; seeds 1-3; results\r520-r549\r525):** D-03's crash
  at the heads 4.26, 3.95 and 3.89 s p95 (max 4.40, 4.36, 4.14 s; the goodbyes 0.41, 0.39, 0.38 s p95); SW6's DEAD at every member
  4.22, 4.17 and 4.49 s p95; SP3c's members 4.49, 4.35 and 4.50 s p95 and its heads 4.21, 4.57 and 4.58 s, every crash detected,
  its members sending 8.30, 8.05 and 8.18 kB/s (v27: 8.19, 8.35, 8.22); SW2 (5% of the members 2 s slow) 0 false-DEAD episodes at
  every seed, its members sending 3.41, 3.33 and 3.23 kB/s (v27: 3.37, 3.34, 3.22). The two together meet every 5-s figure
  at every seed, where neither alone did: the third PING at once ends a crash's probe one timeout sooner, and with that the
  confirmations come within the 1.5-s floor, which then no longer waits on them; the floor alone bound where the probe was
  still slow. Bytes: SP3c's members' mean 8.18 kB/s against v27's 8.25 (fewer), SW2's within 2% of v27's.
- **The rule (taken, as decision 248 (k)'s rule gives):** a probe's third PING goes with its second (5a.16 (3)'s three PINGs,
  the third no longer a timeout later: `ping_gap` 0), and DEAD at once by the confirmations is never declared sooner than 1.5 s
  after this node took the member SUSPECT (5a.16 (4)'s floor, 2.5 s until v9.7a: `dead_floor_s` 1.5). 5a.17's answer time is
  unchanged (the last PING still waits a target's own late answer, 3 s at most). **DIR-I67 restated:** a member is never DEAD
  at once by confirmations sooner than 1.5 s after the node took it SUSPECT. D-03's text stands (5 s p95, 30 s max).
- **What it costs, named:** a member 2 s slow refutes inside the floor only when its refutation reaches the node within 1.5 s of
  the node's first counted accusation; SW2's 2-s-slow members gave no false DEAD at any seed (5a.17's answer time holds their
  probes' last PING), and a member 3 s slow or more is DEAD at once at the floor's end and refuted after it (5a.16's named
  line, now at 1.5 s); a lost second PING now takes the third with it (one datagram's loss costs the probe two of its three;
  SP3c's 5% loss detected every crash and kept no member out falsely).
- **Tests:** dir-emu v31 (the defaults) D-03, SW6, SP3c and SW2 at seeds 1-3 must give round 525's traces (v29 with the two
  flags: nothing else of v30 touches a probe; the night list's check); mt-swarm.h's selftests: SY restated for the probe (its
  third PING with its second, SUSPECT 1.0 s after the first PING's timeout), AT kept on v9.6h's probe by name (its own frame),
  OF on its explicit floors.

### 5a.19 A piggyback stops at the ALIVE that beats it (mt-node v9.7h, dir-emu v33; open item G.27 (bo); round 537, 28 Nov 2026; specified before its code)
*Why: round 361 found a node piggybacking an event after it took an ALIVE that beats it: a SUSPECT or DEAD of X at incarnation
i rides each frame's piggyback its 2 log10(S + 1) times though the node holds X ALIVE at an incarnation above i (5a.16: only a
higher incarnation beats a SUSPECT), and every receiver that takes the stale record answers it with that ALIVE (5a.15 (2b)):
38-216 wasted answers in SW2's first 8 minutes. Decided here (decision 246, the lane's):*
1. **The rule:** when a frame's piggyback is made, a SUSPECT or DEAD whose subject this node holds ALIVE at a higher
   incarnation than the event's is not put in, and its piggyback ends there (its repeats left 0, counted `pig_stale`). An
   ALIVE, a LEAVE, a JOIN and every event of a subject not held ALIVE above it are as before. The event's own first flood
   (5a.4) is unchanged: only its repeats stop.
2. **Why it is safe:** the receiver that lacks the ALIVE is the one the stale record would have reached; it gets the ALIVE
   by the same piggyback (an ALIVE rides it while its repeats last) or by the refutation's own flood, and 5a.15 (2b)'s
   answer still meets any stale record that comes from another node. No detection waits on a repeat of a beaten event.
3. **What it costs:** nothing on the wire; the piggyback's order for the other events changes (each frame takes the next
   event in place of the stale one), so every case's trace may move where a stale event rode (named: its runs compare the
   cases' figures, not their traces).
- **Failure cases:** an ALIVE taken that is later found stale (a replay): 5a.16's incarnation order holds, the ALIVE taken is
  the highest seen; an event of a subject unknown here: as before (not held ALIVE); a DEAD whose subject came back at a
  higher incarnation: stopped (the subject's own ALIVE is newer).
- **Invariant DIR-I83:** a node never piggybacks a SUSPECT or DEAD of a subject it holds ALIVE at a higher incarnation.
- **Tests:** mt-node's selftest NEW PS (the pure rule: SUSPECT and DEAD below the held ALIVE stale; at the same incarnation or
  above, an ALIVE, a LEAVE, a subject not held ALIVE: not); dir-emu v33 against v32 on SW2 (the wasted answers: `ans_wasted`
  or 5a.15's counts), D-03, SW6 and SP3c at seeds 1-3 (5a.18's figures held: crash p95 at most 5 s, SW2 no false DEAD).

### 5a.20 The self-check every 30 s, and its repeat after a hit (mt-node v9.7p, dir-emu v37; round 707, 2 Dec 2026; section 16's SW5 row; specified before its code)
- **The gap (round 702's SW5 on dir-emu v35, seed 1, 20 trials).** X's five neighbours lie and are mute: X is DEAD at some
  honest members in 7 trials; the self-check (one member a minute, the nearest to BLAKE2b(X's key | the minute)) meets a member
  holding the death only by chance, and the first one after the attack may come before any death: ALIVE again everywhere
  within 62 s in 2 of 7, p50 102 s, max 161 s; at a 30-s period (the same target twice a minute) 6 of 7, p50 21.5 s, max 83 s.
- **The rules.**
  1. **Every 30 s** (`selfcheck_s` 30, was 60): one SELFQ to the member of the store, outside the active view, nearest to
     BLAKE2b(X's key | p) by XOR, p = floor(unix time / 30) (a new target each period; was the minute's).
  2. **A hit starts a streak.** A SELFA saying SUSPECT or DEAD (X raised and its new ALIVE flooded through the asked member, as
     before) sets the next self-check 10 s later, to the nearest member of that period's order not yet asked in the streak (the
     same target set, so it walks outward from the period's own); the streak ends after 3 answers in a row of ALIVE (the death
     answered where it was held), or 8 asks (cost bound), or a SELFQ unanswered within 10 s counted as an answer of ALIVE (a
     gone member says nothing of X); then the 30-s period resumes. A SUSPECT or DEAD answer inside a streak raises and floods
     again only when it names X's current incarnation or above (5a.4's rule: an older one is answered by the ALIVE already held).
  3. Nothing else changes: SELFQ and SELFA (8 and 13 bytes), the asked member's flood, the short contact (02.15's change 3).
- **Its cost.** At most one SELFQ a 30 s outside a streak (one short contact, 1,000 bytes each way if no session is open, about
  70 B/s each way at most: 0.6% of DIR-I2's 12,500 B/s), and at most 8 asks a streak; a streak needs a hit (X suspected).
- **Failure cases.**

  | Case | Seen | Done |
  |---|---|---|
  | a liar answers SELFQ with DEAD for an honest X | X raises and floods (as before), a streak of at most 8 asks | the liar gains one incarnation raise and 8 small asks; the ALIVE is X's own, nothing is believed of the liar |
  | a liar answers ALIVE while X is DEAD elsewhere | the streak counts it toward its 3 | the other two asks of the streak are other members' (the order walks outward); 3 liars in a row end it early: the next period's target is another member (named: as before, a chance) |
  | the asked member is gone | no SELFA in 10 s | counted as ALIVE in a streak; outside one, nothing (as before) |
  | a store with fewer than 3 members outside the active view | the streak ends when the order is spent | as before: a lone member has its neighbours |
  | the period's target is an active neighbour | not taken (outside the active view, as before) | the next nearest |

- **Invariants. NEW DIR-I88:** a member sends at most one SELFQ a 10 s and at most 8 in a streak; outside a streak at most one
  a 30 s. **NEW DIR-I89:** a SELFA's SUSPECT or DEAD raises X's incarnation only when it names X's current incarnation or above.
- **Tests.** dir-emu v37: SW5 at seed 1 with `--trials 20` (round 702's E1 and E2 its measures: the mend's target is every death
  answered within 62 s); SW1, SW2, SW4, SW6, SW7, JG1, D-01, D-03, D-06 and SP1 at seed 1 against v35's lines (the self-check's
  bytes and draws in every swarm case: decision 262's one seed); mt-node's selftest SW unchanged (its five nodes in memory: the
  period's change is inside it); named: no in-memory line of its own for the streak (the emulator's SW5 is its test).

### 5a.21 An accuser flagged by three subjects is heard by nobody; a subject answers only what someone took (mt-node v9.7q, dir-emu v38; round 708, 2 Dec 2026; open item G.34 (m), section 16's SW1 row; specified before its code)
- **The gap (G.34 (m); round 372's trace on v27, round 702's row on v34).** SW1's 20% liars cost an honest member 51.7 kB/s
  (v34; the busiest 54.8) against DIR-I2's 12.5: refuting ALIVEs 38% of what a member sends, SUSPECTs 20%, the EVENTS frames'
  headers 26%. Read from the code (tools\mt-dir\mt-swarm.h) with that trace: (a) a liar accuses each of its five neighbours
  once a 10 s (the cap a subject); each subject X hears its own accusation (the liar's flood, at most 2 a 10 s, or its PING's
  piggyback every 2.5 s) and refutes it by a raise, flooded to the swarm: about 5 refutations a 10 s a liar against 2 SUSPECTs;
  (b) X cuts the liar at its 8th refutation (5a.8), about 80 s in, and flags it (5a.16 (1)); every node then drops the liar's
  accusations of X, yet X goes on refuting and flooding them while the liar's last ticket lasts (up to 180 s: 12-18 more
  refutations that change no node's table); (c) a flag voids its accuser about its own subject only, so the liar's next
  neighbour pays the same again: the cost never ends while the liar finds neighbours.
- **Shapes weighed (round 542's report named two).** (i) Accusations kept among X's ticket holders, the others taking DEAD
  from a DEAD carrying its accusations: the holders have no sessions with each other (5a's reason for no indirect probe), so
  it needs (ii) buddy sessions opened in advance among each subject's holders: about 20 more sessions a member, each opened
  through the link (up to 20 s, relays for many homes) and reopened at every view change; churn pays it all the time, and a
  liar still costs its subjects' refutations. (iii) A liar heard by fewer nodes, the evidence the flags every node already
  takes (5a.16): no new message, no session; chosen.
- **The rules.**
  1. **Voided by three (NEW DIR-I90).** A node holding unexpired flags (5a.16 (1): an hour from each flagged ALIVE's own
     time) naming accuser A from at least `void_k` (3) distinct subjects holds A **voided**: A's SUSPECTs and DEADs about any
     member are neither counted nor forwarded there, as a flagged accuser's about its flagging subject (5a.16). Taking a
     flag withdraws A's accusation of that subject held there, and taking the third withdraws every accusation of A held
     there: a member held SUSPECT by A's accusations alone is ALIVE again at its held incarnation (its suspicion timer
     stopped, the host told). The node keeps each flagged ALIVE it took (the newest a (subject, accuser)): the proof.
  2. **A subject answers only what someone took (NEW DIR-I91).** (round 708's mend) The record dropped so is not kept in the seen
     set: the same record forwarded later by another node (someone took it) is answered as rule 2 says (v9.7q's first build
     found it: its selftest VD (B)). X drops a SUSPECT or DEAD about itself when it came from its
     accuser itself and that accuser is cut off by X (5a.8, its hour) or voided at X: no raise, no ALIVE flooded; every
     node holding X's flag or the void drops it too. Instead X sends the proof (its own flagged ALIVE naming that accuser, or
     the three flags of the void) to the heads it serves, as UPDATE to the observers of X (03.8), once an accuser a 60 s:
     a head took the accuser's own copy (an accuser floods to the observers too) and may hold neither flag. The same
     accusation reaching X from any other node (a node that took it, not knowing) is refuted as before: a raise, flooded,
     the flag on it when X cut that accuser.
  3. **The proof to a stale forwarder.** A node that drops an accusation by its flag or by (1), received from a node other
     than its accuser, with a valid ticket, sends that node the proof in one EVENTS frame (the subject's flagged ALIVE, or the
     three of the void: 3 x 142 bytes), once a (sender, accuser) a 60 s and once a sender a 10 s. The sender takes them as any
     ALIVE (5a.16's flag, (1)'s withdrawal) and floods each one it had not seen, so a stale region learns as the flood goes.
  4. `void_k` 0 turns 5a.21 off (v9.7p's rules: dir-emu's `--void-k 0`).
- **Why three.** A flag needs 8 refutations, over 3% of the accuser's PINGs in the subject's hour (5a.8): an honest link at 5%
  loss is flagged in its first hour with a chance of 0.43%, so an honest member with five neighbours is voided in an hour with
  a chance of about C(5,3) x 0.0043^3, 8 x 10^-7. Hostile neighbours can flag an honest member on purpose (leaving its PINGs
  unanswered, then refuting its accusations): with 20% hostile members, three or more of five neighbours are hostile with a
  chance of 5.8% (two or more: 26%, the reason for three, not two). A voided honest member's accusations count nowhere: a
  crash it detects is DEAD by the other holders' accusations (DEAD at once needs every other holder: without its one, the
  suspicion timeout, at most 20 s); a crash whose every honest ticket holder is voided (about 0.058^4, 10^-5 of crashes at
  20% hostile, every holder framed) is not detected while the voids stand (named). At 10% loss honest links are flagged
  within the hour (5a.8's named line) and their members voided (named with it).
- **Why the subject may drop (2).** An accusation X drops is counted only at a node that holds neither X's flag on its accuser
  nor its void; such a node forwards what it took (it does not know to drop it), and a forwarded copy reaches X (refuted by
  (2)) or a node that knows (answered by (3)); the heads that took the accuser's own copy are sent the proof by (2).
- **Its cost (the model; round 372's frame_bytes: an event costs a member about 4.5 sends, the EVENTS header about 0.45 of the
  events' bytes: a refutation about 0.93 kB a member with its header, a forwarded SUSPECT about 1.4 kB).** A liar's five
  subjects cut it together at about 80 s (8 refutations each, a 10 s apart), so three flags stand at about 80-100 s: up to 45
  refutations and 18 SUSPECTs flooded, about 67 kB a member, then nothing flooded while three flags stand (an hour from each).
  120 liars (SW1's 20% of 600) cost a member about 8 MB an hour, 2.2 kB/s on SW2's 3.4 kB/s of the swarm's own: about 6 kB/s
  with the piggyback (v34: 51.7; DIR-I2: 12.5 a mean, the busiest 2x). The first 100 s carry most of it (near 90 kB/s while
  every liar of SW1 starts together). The proofs: at most one EVENTS frame of 427 bytes a sender a 10 s, and to the heads
  one a subject an accuser a minute.
- **Not changed:** 5a.8's cut and its flag; 5a.16's others' rule; G.5 (c)'s caps; 5a.20's self-check; a refutation, when
  sent, flooded as before. No new message: the proofs are ALIVEs in EVENTS and UPDATE frames.
- **Failure cases.**

  | Case | Seen | Done |
  |---|---|---|
  | a liar accusing its neighbours | their refutations (cut at 8, 5a.8) | flagged by three in about 90 s; voided where the flags went (the swarm: the flags ride flooded refutations); its accusations dropped everywhere, its subjects raise nothing for its own copies |
  | a liar flagged by one or two subjects | the flags | voided about those subjects only (5a.16), heard about the others as before |
  | a node that missed the flags (a joiner after them, a lost flood) | it takes the accusation and forwards it | answered with the proof by a neighbour that knows (3), or refuted by the subject (2); it withdraws the accusation at once (1) |
  | a stale region (every node of it missed the flags) | its nodes take and forward among themselves | a copy that reaches the subject is refuted; else their suspicion timers run (named: a joiner's SYNC carries no flags) |
  | a head that took a voided accuser's own copy | the subject's proof (2) | the head takes the flags and withdraws it; no raise |
  | a liar sending its accusation to heads only (not to its subject) | nobody refutes | as before 5a.21 (named): the head's timer runs out; the subject never heard it |
  | a colluder forwarding a voided liar's accusation | its copy at a node that knows | dropped, the colluder sent the proof (at most one frame a 10 s) |
  | an honest member framed by three hostile neighbours | three flags | voided an hour: its accusations count nowhere; the other holders detect its neighbours' crashes (named) |
  | 10% loss | flags on honest links (5a.8) | honest members voided (named with 5a.8's 10% line) |
  | a replayed old flag | its ALIVE's time | voids nothing past an hour from that time (5a.16) |
  | a voided accuser confirming a real crash | its accusation | dropped: DEAD by the other holders (at the suspicion timeout when its was needed for C = degree - 1) |

- **Invariants.** DIR-I32 (5a.16's) holds. **NEW DIR-I90:** at a node holding flags naming an accuser from three distinct
  subjects, each unexpired, that accuser's SUSPECTs and DEADs about any member count for nothing and are not forwarded, and
  none of its accusations stays held there. **NEW DIR-I91:** a subject raises its incarnation for an accusation of itself only
  when it came from a node other than its accuser, or its accuser is neither cut off by it nor voided at it; a dropped one
  sends its heads the proof at most once an accuser a 60 s.
- **Tests.** mt-node's selftest NEW VD (members in memory, stand-in signatures): (A) two subjects' flags on aa: aa's SUSPECT of
  a third member counts; the third flag withdraws it and voids aa; aa's SUSPECT of another member then neither counted nor
  forwarded; (B) X that cut aa drops aa's own SUSPECT of X (no raise, no ALIVE to members; its flagged ALIVE to its heads, once
  in 60 s) and refutes the same SUSPECT forwarded by ss (a raise, the flag on it); (C) B answers ss's forward of aa's voided
  SUSPECT with the three flagged ALIVEs, once in 60 s; (D) a stale T holding a member SUSPECT by aa alone takes those three:
  aa voided, the member ALIVE; (E) X holding aa voided by three others drops aa's own SUSPECT of X and sends its heads the
  three flags. dir-emu v38 (`--void-k`; `swim` gains voided_drop, self_drop, proofs_sent, withdrawn) at seed 1 (decision
  262): SW1 (DIR-I2, 0 false DEAD), SW5 and D-06 at 20% liar-suspect, and SW2, SW4, SW6, SW7, JG1, D-01, D-03, D-06 and SP1
  against v37's lines (where no flag is taken a trace must equal v37's).

### 5a.22 A holder tries its DEAD again (designed in round 711, 2 Dec 2026, before its code; built in round 712: mt-node v9.7r, dir-emu v39; rule 2's answer built in round 714: mt-node v9.7s, dir-emu v40; section 16's SW5 and P44 rows)
- **The gap.** (1) SW5 (round 702's E2 on dir-emu v35, round 707's G1 on v37, seed 1, 20 trials each): a false DEAD held at a
  few honest members is undone only when X's own self-check (5a.20) happens to ask one of them: 7 of 9 deaths answered within
  62 s, the others after 83 and 117 s. X's neighbours are the liars, so neither the accusation nor its holders reach X, and a
  holder never asks. (2) P44's (be) (G.27): after a split the halves hold each other DEAD; nothing makes a member contact a
  member it holds DEAD, and 5a.6's records are forgotten 10 minutes after the death (`keep_s`), so a split of 10 minutes or more
  leaves the halves with no record of each other at the heal (round 707's G0: 0 of 50 joined checks right). (3) In general a
  member falsely DEAD at a holder stays DEAD there until an ALIVE of a higher incarnation reaches that holder by the flood.
- **The shapes weighed.** (a) X's self-check more often or to more members: every member pays all the time to find a few
  holders by chance. (b) Every holder tells X at once: a real death sends every member to a gone address at the same moment.
  (c) **A holder tries its DEAD again, on a schedule spread in time and capped per member** (as HashiCorp Serf's reconnect to
  failed members, one a 30 s for 24 h by default; memberlist's own gossip has no retry): chosen. The try carries only what the
  holder already holds, so the subject's existing answer (5a.15) does the rest.
- **The rules.**
  1. **The list.** For each key it holds DEAD (never LEFT: a goodbye is the member's own word) a member keeps, apart from 5a.6's
     records, the record that took the key there (5a.6's `last_ev`: the accusation counted, or its own DEAD) and the time it
     took it, for an hour (`retry_keep_s` 3,600), at most 256 entries (the oldest out first). An entry ends when the key is ALIVE
     again (an ALIVE that beats the record, 5a.4), LEFT, past the hour, or when no card of the key is held (the store's own
     rule for stale cards).
  2. **A try** is the held record sent to its subject alone: an EVENTS frame of that one record, over a session to the subject
     opened from its kept card. No new record and no signature are made. The subject reads it as any record of itself (5a.15,
     5a.21): it raises and sends its new ALIVE back to the node that delivered the record (5a's rule), and the holder takes that
     ALIVE (it beats the DEAD: a higher incarnation) and floods it as any ALIVE.
     **(round 714)** A record of itself it has seen already (its seen set holds it for 10 minutes, 03.7) and sent to it again by
     another node is answered: the subject sends its current ALIVE (signed once an incarnation and kept) to that sender alone,
     at most once a sender per 5 s, with no raise and no flood (the record's incarnation is below its own: it refuted it
     before), and nothing to an accuser it cut or voided (5a.21 (2)). Round 712's code dropped such a record at its seen check
     (5a.15 (2b)'s answer covers others' records only), so a subject that had seen its accusers' records first-hand, as X in
     SW5, never answered a holder's try of them (round 712's J1: 3 of 9 deaths late, the latest 155 s).
  3. **When.** An entry is tried at its ages 20 s, 60 s, 3, 10 and 30 minutes and an hour (6 tries; each age moved by up to 25%
     either way at random, so the holders of one death do not try together); at most one try every 5 s a member outside a
     streak, the entry due first going first; and once every 5 minutes one entry not yet due, drawn by a hash of the member's
     key and the time (round 712's mend: the 5 minutes counted from the member's start, whether it holds an entry or not, and the
     draw taking only an entry already tried once, so that no try comes before an entry's first age; round 712: once every 5
     minutes, not once a minute, so that a gone device's address takes from N holders
     about N/300 such tries a second; the swarm's own random draws are not used, so the world's other draws do not move): a split
     longer than a gap between due ages is met within seconds of its heal in a side of a few hundred members.
  4. **A success starts a streak.** A try answered within 10 s by an ALIVE that beats its entry ends the entry and starts a
     streak: one try a second over the remaining entries, due or not, the newest first, for 60 s or until 5 tries in a row go
     unanswered (a healed cut brings the other side back within about a minute; a lone false death costs a few tries).
  5. **Not changed:** the flood, 5a.6's records and their 10-minute keep (the list is apart from them), the self-check (5a.20),
     the void (5a.21), the cut rule and the others' rule.
- **Its cost.** A try is one short contact (an opening when no session is open, up to 1,000 bytes each way, 02.15) and one
  EVENTS frame (about 220 bytes): at most one every 5 s outside a streak, so at most about 250 B/s each way, 2% of DIR-I2's
  12,500 B/s, reached only where a member holds many recent deaths (D-06's churn: about 6 crashes a minute among 200, whose
  20-s and 60-s tries alone fill the cap; the later ages then wait and the 5 minutes' random try remains). A gone device's
  address gets, from N holders, about N x 6 tries an hour spread over the hour (600 holders: about one a second, each no
  bigger than an opening: no amplification).
- **Failure cases.**

  | Case | Seen | Done |
  |---|---|---|
  | a real death | each try unanswered | at most 6 tries an hour a holder, spread; the entry ends at the hour |
  | a false DEAD held at a few honest members (SW5) | the try at about 20 s reaches X | X raises, its ALIVE comes back to the holder and floods from there: the death answered where it was held, within about a minute |
  | a split, healed after L | the tries fail until the heal | the first try after the heal (a due one, or a member's 5-minute one) succeeds and starts a streak; each side's held members raise and their ALIVEs flood both sides within about a minute; a split over an hour is met only as before (the passive view's dials, the DHT's announcements): named |
  | a liar answers a try | only with its own signed ALIVE (the try goes to the subject's own card) | it is alive: its ALIVE beating its DEAD is its right (5a.4); nothing else of it is believed |
  | a liar makes honest members hold false DEADs | each is tried at about 20 s and refuted by its subject | the tries undo a liar's work sooner; the per-member cap bounds what it costs them |
  | the subject came back with a new card (a new address) | the try to the kept card goes unanswered | its new card and ALIVE end the entry as before |
  | our own DEAD re-sent by us (we were the accuser) | X sees the record come from its accuser | 5a.21 (2): X drops it if it flagged us or we are voided (we hold a death X disputes: the void's rule), else answers |
  | a member holding 256 recent deaths | the list full | the oldest out; the cap bounds the tries anyway |
  | many holders of one death try X within seconds | one record, many copies | X raises once for it; the copies are records sent again, answered by rule 2's answer (round 714: X's current ALIVE to each sender, once a sender per 5 s), and each holder's entry ends with that ALIVE; whether the copies count toward 5a.8's cut of the accuser is checked by the selftest's line (F), owed with the code |

- **Invariants. NEW DIR-I92:** a try re-sends only a record the member holds, to its subject alone, and makes no record or
  signature; outside a streak at most one try every 5 s a member, a streak at most 60 tries in 60 s, at most 6 scheduled tries
  an entry and one entry not yet due every 5 minutes, and none after its hour; a LEFT key is never tried. **NEW DIR-I93:** a DEAD held at an honest member about an online
  subject that its tries reach is ended by the next try that reaches it (the subject's ALIVE of a higher incarnation).
- **Tests (owed with the code).** mt-node's selftest RT (members in memory: (A) a DEAD taken is tried at about 20 s with the
  held record, to the subject alone; (B) the subject's ALIVE ends the entry and starts a streak; (C) a LEFT never tried; (D) one
  try every 5 s at most outside a streak; (E) an entry gone after its hour; (F) copies of one record from many holders raise X once and do not cut an honest accuser; (G) (round 712's mend) no try before an entry's first age after the member's first 5 minutes; (H) (round 714) a record X has seen, sent again by a holder, answered with X's current ALIVE to that holder alone, once in 5 s, no raise; another holder answered too). dir-emu v39: SW5 at seed 1 `--trials 20` (target:
  every death answered within 62 s), P44 at seed 1 (the joined checks: the rule's 60 s after the heal; the split's (bc) and
  (bd) are other questions), and SW1, SW2, SW4, SW6, SW7, JG1, D-01, D-03, D-06 and SP1 at seed 1 against v38's lines (the
  tries' bytes in a churning swarm, DIR-I2 by SW1's frame bytes).

### 5a.23 The suspicion's try: a member that took another's accusation sends it to its subject (designed in round 718, 2 Dec 2026, before its code; open item G.34 (m), section 16's SW1 row; its code: mt-node v9.7t, dir-emu v41)
- **The gap (SW1 on dir-emu v40, seed 1, round 714's L4).** DIR-I2 holds (5,791 B/s a member) but 41 false-DEAD episodes an hour,
  the longest 46 s (the rule: 5 an hour, none over 30 s). Read from the code (tools\mt-dir\mt-swarm.h) with v40's counts: a liar
  L accuses each of its neighbours once a 10 s; its subject X, once it cut L or holds L voided, drops L's own copy and raises
  nothing (5a.21 (2)), which is right only where nobody took it. A member Y that holds neither X's flag nor L's void (a joiner,
  a node a flood missed) takes it: X SUSPECT at Y. Y forwards at most 2 of L's SUSPECTs a 10 s (G.5 (c)) and L makes five, so
  most of what Y took goes nowhere: no neighbour that knows answers it (5a.21 (3) answers only a forward), X never hears it (Y
  is not X's neighbour, so no buddy probe carries it), and Y's suspicion timer (20 s for a lone accuser at S = 600) runs out:
  X DEAD at Y until 5a.22's try at about 20 s brings X's ALIVE back (v40: 664 tries, 552 answered). The tries made each false
  death short; nothing made it rare.
- **The shapes weighed.** (a) Y forwards every accusation it takes: G.5 (c)'s cap is what bounds a liar's flood; lifting it
  gives a liar the swarm again (v34's 51.7 kB/s). (b) X floods a refutation for every accusation of a cut or voided accuser:
  v34's cost again, paid for the few nodes that took it. (c) **Y asks X itself, once a suspicion, before its timer runs out**:
  5a.22's try made at SUSPECT instead of at DEAD, inside 5a.22's cap: chosen. Only a node that took the accusation pays, and
  it pays one record to one address; X's existing answers (5a, 5a.22 rule 2) do the rest.
- **The rules.**
  1. **The entry.** A member (not a head, not mute) that takes a key X SUSPECT (from ALIVE or UNKNOWN) by an accusation it did
     not make, received from another node, while it holds no ticket of X (X is not its neighbour: a ticket holder's buddy
     probe carries the record to X in its PING, 5a), makes X's suspicion entry, due `susp_try_s` (3 s) after it took X SUSPECT,
     moved by up to 25% either way by a hash of (its key, X, that time) (the takers of one accusation do not try together).
     The entry ends when X is no longer SUSPECT here (ALIVE again, DEAD, LEFT), when the member comes to hold a ticket of X, or
     when it was tried. One try a suspicion: a new entry only at a new SUSPECT after X was ALIVE again here.
  2. **The try.** At or after its due time the member sends X the record that holds X SUSPECT here (the newest accusation
     counted, 5a.6's `last_ev`) in an EVENTS frame of that one record, over a session opened from X's kept card (as 5a.22's
     try, 02.15's short contact). No record and no signature are made. A try of a suspicion never starts 5a.22's streak and
     never counts as its miss.
  3. **The cap (DIR-I92 restated; since round 729 each kind its own cap, 5a.24 (1)).** The suspicion's tries and 5a.22's tries share one cap: at most one try every 5 s a member
     outside 5a.22's streak, one a second in it. A suspicion's try due goes before any DEAD's try (its deadline is the
     suspicion time; a DEAD's is not), the one due first first. An entry still waiting when X goes DEAD here ends; X's DEAD is
     then 5a.22's.
  4. **The subject's answer.** X reads the try as any record of itself (5a, 5a.21 (2), 5a.22 rule 2): a record it has not seen
     from a node other than its accuser is refuted as before (a raise, flooded and sent back to that node; the flag on it when
     X cut that accuser); a record seen already is answered with X's current ALIVE to that node alone (5a.22 rule 2, once a
     node per 5 s). **NEW:** when X refutes or answers (5a.22 rule 2) a record from a node other than its accuser and holds that
     accuser voided (5a.21 (1)), it also sends that node the void's proof (the three flagged ALIVEs, 5a.21 (3)'s frame and limits: once a (node,
     accuser) a 60 s, once a node a 10 s), so the stale node voids the accuser and withdraws every accusation of it it holds,
     not only this one.
  5. `susp_try_s` 0 turns 5a.23 off (v9.7s's rules: dir-emu's `--susp-try-s 0`; the subject's NEW proof of rule 4 with it).
- **Why 3 s.** The suspicion time of a lone accuser is Tmax: min(6 x Tmin, 20 s), Tmin = max(2 s, 4 x log10(S) x T): 12 s in a
  swarm of 10, 20 s in one of 200 or 600; with a second accuser (a colluder, C = 1) 12.8 s at S = 600, with a third 8.6 s. A
  real crash is DEAD at the members that took its SUSPECT once every other ticket holder confirmed (C = degree - 1, DEAD at
  the 1.5-s floor, 5a.18): SW6 measures it at every member within 4.24 s p95 of the crash (v40), and a member takes the
  SUSPECT some tenths of a second after the crash. A try due 2.25-3.75 s after taking the SUSPECT is therefore made mostly for
  suspicions that are not a crash, and its answer (a trip and an opening) comes well inside 8.6 s even after a 5-s wait for
  the cap.
- **Its cost.** A try is 5a.22's: one short contact (an opening when no session is open, up to 1,000 bytes each way) and one
  EVENTS frame of 215 bytes. A member makes at most one a suspicion it took, within the shared cap (one a 5 s: about 250 B/s
  each way at most, 2% of DIR-I2's 12,500 B/s). Its subject raises once a record (the first copy, flooded as any refutation,
  about 0.93 kB a member) and answers every later copy with its kept ALIVE (142 bytes to that node alone). **In a crash wave
  (D-06, weighed against the cap):** about 6 crashes a minute among 200 members; the bound, if every member still held every
  crash SUSPECT at its due time, is 6 tries a minute a member (half the cap; the cap then serves the suspicion's tries before
  5a.22's DEAD tries, which D-06 already fills: v40's 81,699 tries, 885 answered) and a gone address reached by about 200
  openings within 1.5 s; the expected cost is the share of a crash's takers still SUSPECT at 2.25-3.75 s, counted by dir-emu
  v41 (swim's `susp_entries`, `susp_tries`, `susp_ok`, `susp_dead_first`) in D-06 and SW6 and judged there.
- **Failure cases.**

  | Case | Seen | Done |
  |---|---|---|
  | a lone liar's accusation taken by a member that missed the void | X SUSPECT here, by others' accusations, no ticket of X | the try at about 3 s; X refutes (and sends the void's proof when it holds the liar voided) or answers with its ALIVE: X ALIVE here within about 4 s, no DEAD |
  | colluding liars (two or three of X's neighbours) | C = 1 or 2: a suspicion of 12.8 or 8.6 s | the same try; its answer inside the shorter time unless the cap's 5 s wait and a slow opening exceed it (named) |
  | a real crash | the other holders confirm | DEAD here at the floor, mostly before the try is due: the entry ends untried; else one try to a gone address, unanswered, and DEAD by the timer as before |
  | the try lost, or X unreachable (no way in, 10.9) | no answer | DEAD at the timer as before; 5a.22's tries at 20 s and after |
  | many suspicions at once (a liar's neighbour taking its five accusations) | several entries due together | one a 5 s, the first due first; the first answer carrying the void's proof withdraws the rest (5a.21 (1)) |
  | the cap busy with 5a.22's tries (a crash wave) | a suspicion's try due | it goes before them; the DEAD tries wait (their deadline is none) |
  | X went DEAD here before its try | the entry | ended; X's DEAD is 5a.22's (tried at about 20 s) |
  | a liar making many members try an honest X | X's records from many nodes | X raises once a record (the first copy) and answers the rest with its ALIVE, once a node per 5 s; each taker tries once a suspicion; the liar's accusations stay capped (one a subject a 10 s, 2 a 10 s forwarded by each node) |
  | a member that is X's ticket holder | its buddy probe (5a) | no entry: the PING carries the record |
  | a head | no probe and no try (5a.22's rule) | as before: the subject's proof to its heads (5a.21 (2)) and the flood |
  | a mute | none | no try (as 5a.22) |
  | X LEFT (its LEAVE) | the entry | ended; a LEFT key is never tried |
  | `susp_try_s` 0 | none | v9.7s's rules |

- **Invariants. NEW DIR-I94:** a member makes at most one try a suspicion, only for a key it holds SUSPECT by accusations it
  did not make and of which it holds no ticket, never before 0.75 x `susp_try_s` after taking it SUSPECT, never once the key is
  DEAD, LEFT or ALIVE there; the try re-sends a record it holds, to its subject alone, and makes no record or signature;
  DIR-I92's cap counts both kinds of try. **NEW DIR-I95:** a subject that refutes or answers a record of itself sent by a node other
  than its accuser, and holds that accuser voided, sends that node the void's proof within 5a.21 (3)'s limits. **DIR-I96 (the
  target, SW1's):** an accusation of an online, reachable honest member by a liar alone never takes that member DEAD at an honest
  member that took it while the try and its answer fit the suspicion time.
- **Tests.** mt-node's selftest NEW SQ (members in memory, stand-in signatures): (A) Y takes aa's SUSPECT of xx from nn (no
  ticket of xx): one try at 2.25-3.75 s carrying that record, to xx alone; (B) xx's raised ALIVE ends the suspicion here, no
  second try; (C) a ticket holder of xx makes no entry; (D) a suspicion ended DEAD before its due time is never tried by it
  (5a.22's DEAD try at 20 s instead); (E) a suspicion's try goes before a due DEAD try and both keep the 5-s cap; (F) the
  subject: a record from a node other than its voided accuser is refuted and that node sent the void's three flags, once in
  60 s; (G) `susp_try_s` 0 makes no entry. The selftest RT runs with `susp_try_s` 0 (it tests 5a.22 alone). dir-emu v41
  (`--susp-try-s`; swim's `susp_entries`, `susp_tries`, `susp_ok`, `susp_alive_first`, `susp_dead_first`, `susp_noans`,
  `try_proofs`): SW1 at seed 1 (its rule),
  then seeds 2 and 3 and SW1 at 50% and 80% liar-suspect (reports, tests owed 259), and at seed 1 SW2, SW4, SW5 (20 trials),
  SW6, SW7, JG1, D-01, D-03, D-06 (seeds 1-3: judged on the mean, G.27 (bm)) and SP1 against v40's lines; `--susp-try-s 0` at
  seed 1 gives v40's SW1 trace.

### 5a.24 The suspicion's tries keep pace: their own cap, and a lone accuser's DEAD tried at once (designed in round 729, 2 Dec 2026, before its code; open item G.34 (m), tests owed 264; its code: mt-node v9.7x, dir-emu v45)
- **The gap (round 724's trace of SW1 seed 1 on dir-emu v42b, R1; its trace is v42's V8).** SW1's longest false-DEAD episodes
  (42 s at seed 1, 44 s and 46 s at seeds 2 and 3, against the rule's 30 s) are each one holder's: a member that took a liar's
  SUSPECT of an honest X (no ticket of X held), made 5a.23's entry, never sent its try, took X DEAD by its own timer with no
  confirmation (C = 0: the liar's word alone, 20 s at S = 600), and held it until 5a.22's first try at about 20 s reached X and
  X's raise came back (21-43 s of DEAD; all 9 holder-subject pairs of the 9 episodes of 20 s or more; holders 453, 295 and 9 each
  held two to four such subjects at once). Over the run 627 suspicions went DEAD untried against 1,007 tries: the one shared cap
  of 5a.23 (3) (a try every 5 s, 5a.22's and the suspicion's together) lets a member that takes several accusations at once try
  one in 5 s, so the rest reach their 20 s untried, and their DEAD then waits for 5a.22's first age.
- **The rule.**
  1. **Their own cap.** The suspicion's tries have a cap of their own: at most one every `stry_gap_s` (1 s) a member, the one due
     first first. 5a.22's cap (one DEAD try every 5 s, one a second in its streak) counts DEAD tries only. A suspicion's try sent
     in a tick no longer holds that tick's DEAD try back. (`stry_gap_s` 0: 5a.23's shared cap, v9.7w's rule.)
  2. **A lone accuser's DEAD tried at once.** When a member's own timer takes X DEAD with no confirmation (one accuser counted)
     while X's suspicion entry here is still untried, the entry is not ended: it is due at once and tried within its cap (the
     record that now holds X DEAD here, 5a.6's `last_ev`, to X alone, as 5a.23 (2)); it then ends as a tried entry (answered by
     X's ALIVE within 10 s, or not). 5a.22's schedule of that DEAD is unchanged (its first try at about 20 s goes only if X is
     still DEAD here). A DEAD by confirmations (5a.6's C >= 1, or DEAD at once at the floor) is not tried this way: two or more
     accusers are not one liar's word. (`stry_at_dead` false: v9.7w's rule, the entry ends at the DEAD.)
  3. **Counted.** `susp_at_dead` (entries tried this way) and `susp_held_end` (entries ended untried because a ticket of X came
     to be held: the buddy probe carries the record from then on, 5a.23 (1); counted to see how often a probe must do it).
- **Why these.** One try a second is one EVENTS frame of one record (under 200 bytes) a second at most a member, against
  DIR-I2's 12,500 B/s; a burst of N accusations taken together is tried within about 3 + N s, so up to 17 of them before a lone
  accuser's 20 s. Past that, or when a try's session (a relayed opening, up to 20 s in the emulator's model) is slower than the
  suspicion time, rule 2 sends the DEAD to X at once instead of at about 20 s: the DEAD lasts the session's opening and X's
  answer, not 20 s more.
- **Failure cases.**

  | Case | Seen | Done |
  |---|---|---|
  | one member takes 30 accusations within a second (a liar wave) | 30 entries | tried one a second, the one due first first; those still untried at their lone DEAD tried at once by rule 2, inside the same cap |
  | the suspicions of a crash wave (X really gone) | entries whose tries go unanswered | one frame a second to keys that do not answer, at most one a suspicion (DIR-I94), each its 10 s; then 5a.22's schedule |
  | X DEAD by confirmations (two accusers or more) | an untried entry | ended at the DEAD as before; 5a.22's tries |
  | X refutes before the DEAD | the entry | ended ALIVE (as before) |
  | a ticket of X held after the entry | the entry | ended untried, counted `susp_held_end`; the buddy probe carries the record (5a.23 (1)) |
  | the try at the DEAD goes over a slow opening | X's answer late | X's raise ends the DEAD whenever it comes; 5a.22's tries if not |
  | a mute, a head | none | no entry, no try (5a.23) |
  | `stry_gap_s` 0, `stry_at_dead` false | v9.7w's rules | dir-emu `--stry-gap-s 0 --stry-at-dead 0` gives v44's SW1 trace |

- **Invariants. DIR-I94 restated:** a member makes at most one try a suspicion (rule 2's try at the DEAD is that one try), at
  most one suspicion's try a `stry_gap_s` (1 s); DIR-I92's 5-s cap counts DEAD tries only. **NEW DIR-I99:** a DEAD a member
  took by its own timer from one accuser's word, of a key whose suspicion it had not tried, is sent to that key within
  `stry_gap_s` x (the untried entries due before it + 1) of the DEAD.
- **Tests.** mt-node's selftest SQ gains (I) two suspicions taken together both tried within 6 s, at least 1 s apart (5a.23's
  5-s cap would hold the second past 6 s), and (J) a suspicion untried at its lone accuser's DEAD (`susp_try_s` 60, so its due
  time is past the DEAD) tried at once, counted `susp_at_dead`; with `stry_at_dead` false not tried before 5a.22's first age;
  (E) runs with `stry_gap_s` 0 (the shared cap it tests). dir-emu v45 (`--stry-gap-s`, `--stry-at-dead`; swim's NEW
  `susp_at_dead`, `susp_held_end`): SW1 seed 1 (its rule: the longest at most 30 s), then seeds 2 and 3 and 50% and 80%
  liar-suspect (reports), and at seed 1 SW2, SW4-SW7, JG1, D-01, D-03, D-06 (seeds 1-3 on the mean, G.27 (bm)), SP1 and P44;
  `--stry-gap-s 0 --stry-at-dead 0` at seed 1 gives v44's SW1 trace.

### 5a.25 A member alone JOINs the members it knows, and its goodbye goes to every session up (designed in round 811, 3 Dec 2026, before its code; open item G.27 (bw) with (bk) and (bd); its code: mt-node v9.8c, dir-emu v47)
- **The gaps (rounds 728 and 801: node 198 in P44 seed 1, dir-emu v44b and v46b, `--key-trace 198`; round 809's P44 seeds 2
  and 3 on v45).** (1) **A member alone JOINs its contacts only** (5a.7's three at once, in 5a.11's order). Its contacts are
  its host's fixed ones (its last swarm's members, its entries); after a restart its passive view and its store are empty.
  Node 198, back at 299 s during the split with an empty view, sent 78 JOINs in 125 s to its 8 contacts, every one offline
  (group 0) or across the split (group 1), none delivered; in that time members of its own side reached it: 130 and 396 with
  their self-checks' SELFQ (302 and 303 s), 546 with a PING (357.9 s, answered by a DISCONNECT: 5a.4's relink needs the
  sender's card, which an empty store does not hold), 696 with a NEIGHBOR (424.1 s), and three heads measured it. It stayed
  alone to its goodbye, its new card reaching nobody of its side, and its search (32 lookups from 313 s) found no entry. In
  P44 a member demanded and absent from a head's view is the class of every seed's wrong split checks (83, 90 and 94 at
  seeds 2, 3 and 1 on v45). (2) **A goodbye from an empty view reaches nobody**: 5a.5 floods it to the active view and sends
  it straight only to the heads that measured the member in the last 10 minutes over a session up. Node 198's goodbye at
  about 428 s went nowhere (round 726's 15 joined checks ranked it to the end). G.27 (bk) is the same hole with a view of
  mutes only (D-06 at 20% mute, seed 1: 63 head-minutes of two members). (3) **Nobody holds a ticket of a member alone**, so
  nobody can accuse it (G.27 (bd)); if it goes in silence it stays ALIVE wherever it was taken until its card's life ends.
- **The rules.**
  1. **A member remembers who reached it:** the last 16 keys that sent it a frame of the membership (5a's frames, a refusal
     excepted: NREPLY and DISCONNECT), each with its time, the newest last; cleared at a restart. A head sends none of them
     but NREPLY, so they are members' keys.
  2. **A member alone JOINs the members it knows** (`lone_extra`): its aloneness starts at its first lone fan and ends when
     it takes a neighbour. Once each of its contacts was JOINed in this aloneness (its contacts spent), each lone fan (5a.7's
     `join_fan`, 3) takes at most `join_fan` - 1 keys, in this order: (a) the keys that reached it from 60 s before its
     aloneness on, the newest first; (b) its passive view; (c) the keys of fresh cards it holds (5a.2), drawn at random; never
     a key held DEAD or LEFT, cut (5a.8), quiet (5a.7 (g)), a contact or itself, and each at most once an aloneness. The
     contacts' cycle (5a.11's order) fills the fan's other slots as before, so one slot at least stays a contact's. None known:
     5a.7 unchanged. The JOIN is 5a's, with the member's card; the key that gets it answers as any contact (5a.3).
  3. **A goodbye goes to every session up** (`bye_heard`): a member's own LEAVE, beside the flood to its active view and 5a.5's
     UPDATE to its observers and to the heads that measured it, goes as an EVENTS frame (that one event) to each key that
     reached it in the last 10 minutes (rule 1) and to each key of its passive view, not an active neighbour, an observer or a
     head measured in the last 10 minutes, over a session up only (DIR-I46 unchanged: a goodbye opens no session). A member
     that takes it floods it on (5a's flood): it counts by its subject's signature (DIR-I14).
- **Why.** The keys that reached a member alone are members by construction (only a member sends those frames) and hold its
  card (a SELFQ, a PING, a NEIGHBOR each come from a member that took it); their frames came through, so a JOIN back has a path
  (their session, or a short contact both sides have used). A liar that reaches lone members to draw their JOINs gets at most
  two of a fan's three, and only after the member's own contacts were each tried once in this aloneness: the contacts' slot keeps
  5a.11's guard (one network a slot, the reachable first). A goodbye's extra datagrams go only where a session is up: one
  datagram each, to a member that floods it on.
- **What it costs.** No new frame and no new JOIN: a lone fan still sends three JOINs every 5 s (or at three refusals), only
  some to other keys. A goodbye: at most 16 + 30 more datagrams, over sessions up only (a handful in practice).
- **Failure cases:**

  | Case | Seen | Done |
  |---|---|---|
  | a member back from a restart alone, its contacts offline or across a split (node 198) | members of its side reach it: self-checks, PINGs, NEIGHBORs | once its contacts were each JOINed, its fans JOIN two of those a fan, the newest first: neighbours one JOIN's trip later, who hold its ticket |
  | its contacts all offline, nobody reached it, its passive view and store empty | nothing | 5a.7 and 10.8 (3) unchanged: the contacts again, the search |
  | a member that lost its neighbours (cut, dropped, gone), its store full | its passive view, its fresh cards | its fans JOIN those too, two a fan (before rule 2: its contacts only) |
  | a liar reaches a member alone to draw its JOINs | its frames | at most two of three JOINs a fan, after the contacts; the third keeps cycling the contacts; a liar that takes the JOIN and relays nothing is dropped by 5a.9 and the member fans again |
  | a key that reached it is held DEAD, LEFT, cut or quiet | its state | never JOINed by rule 2 |
  | a key that reached it went offline since | its JOIN unanswered | 5a.7's wait (5 s, or the refusals); the next fan takes the next key |
  | a member whose neighbours all sit across a cut ((bd)) | the cut rule drops them (5a.8) | alone, its fans JOIN the members of its side that reached it, its passive view and its fresh cards: neighbours on its side, who hold its ticket and can accuse it |
  | a goodbye from an empty view ((bk); node 198) | sessions up to keys that reached it | its LEAVE straight to each, flooded on by them |
  | a goodbye of a member whose neighbours are mutes ((bk)) | the mutes take it and keep it | sessions up to the keys that reached it and to its passive view carry it |
  | a goodbye with no session up anywhere (a `quit` alone and unreached) | nothing | nothing sent (DIR-I46); (3) below |
  | `join_fan` 1 | no slot beside the contact | rule 2 adds nothing (named) |
  | `lone_extra` false, `bye_heard` false | v9.8b's rules | dir-emu `--lone-extra 0 --bye-heard 0` gives v46c's trace |

- **What 5a.25 does not do (named).** (3): a member that goes in silence while nobody holds its ticket stays ALIVE where it was
  taken until its card's life ends. Rule 2 shortens the time a member is alone wherever a member of its side can reach it,
  which is where (3) mattered in P44 (node 198); on dir-emu v45 no after check ranks a member gone (after_why_gone_ranked 0 at
  seeds 1-3, round 809). An age at the heads (a ranked key that answers no MPING of two measures in a row ranked no more until
  it is heard of again) is the candidate, its own design round if a run shows the case again. **Designed in round 817 (3 Dec 2026, the manager's
  list): 5c.15, NEW DIR-I104 (mt-node v9.8h, dir-emu v48b: round 819's mend of v9.8g's prune).**
- **Invariants. NEW DIR-I100:** a member alone whose contacts were each JOINed in its aloneness, and that knows a key it may
  JOIN by rule 2, JOINs at least one such key in its next lone fan; it JOINs at most `join_fan` - 1 of them a fan and each at
  most once an aloneness, never one held DEAD or LEFT, cut or quiet. **NEW DIR-I101:** a member's own LEAVE goes, over a session
  up, to every key that reached it in the last 10 minutes and every key of its passive view that is not an active neighbour, an
  observer or a head measured in the last 10 minutes; never over a session not up.
- **Tests.** mt-node's selftest LJ (a member alone with two contacts JOINs both; a PING and a SELFQ from two members while it is
  alone; both contacts refuse: the next fan JOINs the two members, the newest first, and one contact; a third member's PING:
  the next fan JOINs it and a contact, never a key twice in the aloneness; a key held DEAD never JOINed; a neighbour taken ends
  the aloneness; `lone_extra` false: the contacts only) and LB (a member's goodbye: its EVENTS to each key that reached it with
  a session up, none whose session is down, none reached 11 minutes before, none to a neighbour; `bye_heard` false: none).
  dir-emu v47 (`--lone-extra 0|1`, `--bye-heard 0|1`; swim's NEW `lone_joins`, `bye_heard`): P44 seeds 1-3; SW1, D-01, D-03,
  D-06, JG1 and SP1 at seed 1; `--lone-extra 0 --bye-heard 0` at P44 seed 1 gives v46c's trace (N13's).

### 5a.26 A member alone gives its ticket to the keys it reaches for, and they probe it (open item G.27 (by); designed in the mt-node lane's round 897, 3 Dec 2026, from round 892's read; specified before its code; off by default)
*The gap (round 892).* Only a holder of X's ticket may accuse X (DIR-I32), and X gives tickets only to its active neighbours.
A member whose active view is empty has no ticket holder, so if it crashes then, nobody accuses it. P44 seed 3, member 536: back
at 779.03 s with a new life, it sent its three JOINs and NEIGHBORs to the contacts its cache held, all across the cut, and its
card to five members of its own side (5a.10's card fan); the card spread and 176 members held it ALIVE (5a.6's revival); it
crashed at 780.4 s with an empty view. From then to 1,205 s no member held it SUSPECT or DEAD. Six PINGs, nine SELFQs and four
NEIGHBORs went to it unanswered, and none accused it: their senders held no ticket of it. Its ALIVE stayed until churn forgot it
(105 members at 1,200 s) and its card was listed until it expired (an hour). Every member is alone for a while at each start
and return (until its first JOIN is answered), and longer when its contacts are offline or across a cut, or when its neighbours
all leave.

**The rule** (SwarmConf's NEW `watch`, **false by default**; `watch_max` 4, `watch_every_s` 5; false: 5a.25's code):
1. **The watch ticket.** A member alone (started, not a head, its active view empty) sends a TICKET (the frame and body of 5a,
   unchanged: its time, its degree, which is 0, signed for the holder) to each key its lone fan reaches for: each JOIN of the fan
   (5a.7, 5a.25 (2)) and each card of its card fan (5a.10). It sends one right after that key's JOIN or card, in the same tick.
   At most one a key in `ticket_renew_s` (60 s); never to a key it cut (5a.8). A member that holds a neighbour gives none.
2. **Renewed while probed.** A member still alone sends a key that it gave a watch ticket, and that PINGed it since that ticket,
   a new one `ticket_renew_s` after the last. A key that never PINGed it gets no renewal; its watch ends when the ticket ages
   out (rule 4). The member forgets a key it gave a ticket `ticket_valid_s` (180 s) after the last ticket, and forgets them all
   at its restart.
3. **The watcher.** A TICKET from a key not in the receiver's active view is a watch ticket. The receiver W takes it when `watch`
   is on and all of these hold: W is not a head; the ticket is valid for W (DIR-I32's check: signed by X, naming W, at most
   180 s old) and its degree is 0; W holds a member's card of X (5a.2's gate); W has not cut X off and has not dropped it as
   silent; W does not hold X DEAD or LEFT; W watches fewer than `watch_max` (4) keys, or watches X already (then the new ticket
   replaces the old). Otherwise W refuses it and counts the refusal. A ticket from a key not in the view whose degree is above 0
   (a late ticket from a former neighbour) is refused, as before. W probes each key it watches every `watch_every_s` (5 s) from
   when it took the watch, outside its round robin and only when no probe of that key is open. The probe is 5a's: three PINGs
   and 5a.17's wait. A watch PING never teaches an answer time (5a.17 (2): not over an active link). When the probe fails, W
   sends SUSPECT(X) signed with the watch ticket and floods it (5a's accusation, unchanged). A watched key gets the buddy probe
   at a SUSPECT heard (C3 2), and W floods its own DEAD with the watch ticket, as a neighbour's holder does. 5a.23 does not try a
   watched key's suspicion: W probes it itself.
4. **The watch ends** when the watch ticket is more than `ticket_valid_s` old and not renewed, when X enters W's active view (its
   neighbour ticket then serves), when W holds X DEAD or LEFT, or at W's restart. Nobody is told.
5. **What a watcher's PINGs do at X.** X answers them as any PING (an ACK). A PING from a key outside X's view starts 5a.4's relink
   as before: a NEIGHBOR when X's view is short and the guard and the gate allow. So a watcher that reaches X is also a way out of
   being alone, and that is 5a.4's rule, not a new one.
6. **Counted:** the Swarm's NEW `n_watch_given`, `n_watch_taken`, `n_watch_refused`, `n_watch_probes`, `n_watch_acc` (the
   accusations made with a watch ticket) and `n_watch_ended`; dir-emu's measure `watch`.

*Why X's own ticket, and why the keys of its fan.* A ticket is X's signed word that the holder may accuse it. Without it, any key
could get a live member suspected (DIR-I32), so the mend keeps the rule and has X hand its word out while it is alone. The keys of
its lone fan are the ones it is already sending to at that moment. Its JOIN and its card go to them, so a member that takes the
card in the same breath gets the ticket. The card goes first, so the gate (5a.2) finds it. A crash between the two is a crash
inside one tick. In round 892 the card fan's five members were the ones that spread 536's new life, and a watch by any one of
them accuses it. *Considered, not built:* (a) let any member whose PING goes unanswered accuse a member it holds as having no
neighbour: it undoes DIR-I32 (a liar gets any lone member suspected), and the degree a member holds is only as fresh as its last
ticket; (b) the heads as watchers: a head keeps the table only (5c), and an accusation by a head is a head's work in the
membership; (c) watch tickets to every key that reached X (5a.25 (1)): at a return none has reached it yet, and the fan's keys
are the ones a crash right after the return leaves behind.

*Its time.* A member that crashes alone, after its fan reached a live watcher: the watcher's next probe fails within 5 s plus
three PINGs' waits. SUSPECT is flooded through the watcher's neighbours. DEAD comes at the suspicion timer: with one accuser,
Tmax (at most 20 s); with two or more, sooner. Its DEAD reaches the members that took its card, and they drop the card from
their TOPs (5c). That is about half a minute after the crash, where before nobody accused it at all.

**What it does not do (named).** A member that crashes alone before its first lone fan, or whose fan reached no live key that
took the ticket (every key offline, across a cut, full or holding no card of it), is still accused by nobody. In that case its
card reached nobody by its fan either, so the members that hold it are only those that got it from elsewhere (a head's flood, a
spread from an earlier life). Then only a head's own measure removes it (5c.15, off by default). A watch is no slot and changes
neither view. A watcher does not find X a neighbour; 5a.4's relink at X may.

**Failure cases.**

| Case | What happens |
|---|---|
| a member crashes alone after its fan reached a live watcher | the watcher's probe fails within about 6 s; SUSPECT flooded; DEAD at the suspicion timer; the DEAD flooded by the watcher |
| several watchers | each accuses; with two or more accusers, Tmin (5a's Lifeguard count with K = 1) |
| it crashes before its first fan, or its fan reaches no live key that takes the ticket | not accused (named above) |
| the watch ticket arrives before its card (a reordered datagram) | refused (no member's card); the next fan to that key, or no watch from that key |
| a member alone and alive whose watcher's PINGs are lost (a one-way path) | a false SUSPECT; the members that take it without a ticket try it at X (5a.23), X refutes; a watcher refuted 8 times and more than 3 % of its PINGs is cut (5a.8): no ticket from X again |
| it takes a neighbour | no more watch tickets; the watches end within 180 s (their tickets age); until then its neighbours and its watchers both probe it; an accusation with a watch ticket carries degree 0 (no DEAD at once by the confirmations: the timer) |
| a watcher full (4 watches) | refused and counted; the fan's other keys may take it |
| a key that is no member, or one W cut off or dropped as silent | refused |
| a ticket with degree above 0 from a key not in the view | refused, as before |
| a member hands tickets to many keys to make them probe it | each watcher watches at most 4 keys, each probed once every 5 s: at most 0.8 probes a second a member, and a watch costs X its own answers |
| X says goodbye | its LEAVE ends the watch at each watcher that takes it (held LEFT) |
| X restarts with a new life before its old tickets age | a watcher's probe is answered by the new life: nothing |
| a head | never watches; never given a watch ticket by a fan (a fan reaches members) |
| `watch` false (the default) | 5a.25's code: a TICKET from a key not in the view refused, none given: dir-emu without `--watch` gives its earlier trace |

**Invariants. NEW DIR-I107 (while `watch` is on):** a member holds watches of at most `watch_max` keys, each with that key's own
ticket naming it, of degree 0 and at most 180 s old; each watched key is probed at least once every `watch_every_s` (plus a tick)
while watched; only a holder of X's ticket, a neighbour's or a watch's, accuses X (DIR-I32 unchanged); a member gives a watch
ticket only while its active view is empty, only to a key of its lone fan or to a watcher that PINGed it since its last one, and
at most one a key in 60 s; a watch takes no slot and changes neither view.

**Tests.** mt-swarm's selftest NEW WT (watch_selftest): (A) X alone, a fan to w1-w3: three JOINs, each followed by a TICKET of
degree 0 naming its key; a second fan 5 s later sends no ticket; one 61 s later sends them again. (B) W, holding a neighbour, takes
X's watch ticket and PINGs X at a 5 s pace; while X answers, no accusation; when X stops, a SUSPECT(X) carrying the watch ticket
and `n_watch_acc` 1. (C) A ticket of degree 3 from a key not in the view is refused (no PING). (D) Five keys' watch tickets: 4
taken, 1 refused. (E) No renewal: no PING to X more than 180 s after its ticket, and the watch ended. (F) X holding a neighbour
gives no watch ticket at a fan; `watch` false: none given and none taken. (G) X alone: the key that PINGed it after its ticket gets
a new one 60 s after; the key that did not gets none. The code: NEW tools\mt-link\patches\r897-swarm.py (mt-swarm.h), r897-proto.py
(dir-proto.h: the card fan's ticket) and r897-emu.py (dir-emu v48o to v48p: `--watch 1`, the measure `watch`, the test read
`--alone-read 1` and its measure `alone`, the selftest line WT). The runs: in decision 273's reference world, P44 and D-06 at
seeds 1-3 with `--watch 1` against round 891's K1-K3 and J1-J3, and the K runs with `--alone-read 1` (K's traces). **Where 5a.26
is (3 Dec 2026):** dir-emu v48p only. mt-node gets it only with a version the manager decides (decision 269's way). Off by
default. **Measured (round 897, 3 Dec): not met.** P44 still has alone crashes (0, 3 and 1 at seeds 1-3), and the watch saw none
of them: watched 0, accused 0. D-06's mean right head-minutes fell to 303.3 (seed 1 298, 9 below the reference). The watch stays
off. Owed before any change: a read of the four unwatched members' tickets (given or not, to which keys, each ticket's fate).
**Read (round 902, 3 Dec): no ticket reached a key for any alone crash; dropped (decision 277).** All four gave tickets
while alone (16, 8, 32 and 38), every one to a key offline or across the cut: the same keys their lone fan reached for. A
member stays alone until its crash only when that fan reaches no key, so a watch riding the fan cannot see it. The design
text above stays as history; its patches (r897-*) stay files, never applied. The heads' side is 5c.15 with rule 1c (round
904's combination); a DEAD for a member no member on its side knows needs a watcher it can reach, designed after round
904's decision, spec first (G.27 (by)).

### 5a.27 One ticket holder short: DEAD at 2.5 s, not at Lifeguard's Tmin (round 944, 5 Dec 2026; open items G.50 (c) and G.27 (bo); specified before its runs; off by default)
*The gap (round 940, read in round 944).* SP3c (5% loss, 30 crashes from the 20th minute) on dir-emu v34 missed D-03's 5 s p95
at seeds 2 and 3 (the members' 7.03 s, the heads' 5.97 s) and passed at seed 1. A crash is taken DEAD at once when every other
ticket holder has accused (C = degree - 1), never sooner than 5a.18's 1.5-s floor: the slowest member then holds it DEAD in about
3-4.5 s. When one holder's accusation is missing everywhere (its probe never ran, its ticket was lost, a one-sided link), C stops
at degree - 2 and every node waits Lifeguard's timer: Tmin = 4 x log10(601) x 0.5 = 5.56 s at 600 members, counted from its own
SUSPECT, so it lands at 7.0-8.7 s (seed 2's 7.03 s and 7.32 s: a SUSPECT at 1.47 s and 1.76 s plus 5.56). Every slow maximum
recorded on v27-v34 (7.14-8.40 s) sits in that band; none shows two missing holders (10-11 s). 12 of 540 crashes went slow on
v27-v34 (a rate of 2-4 %), and the p95 of 30 crashes is the second worst, so a seed passes only when at most one goes slow: 67-86 %
a seed, as measured (v29 3 of 3, v33 0 of 3, v34 1 of 3). One cause is traced (round 372's v27 crash log, k = 21: degree 5, four
ticket holders: a TICKET is taken only from a key held active, so a lost first ticket leaves one holder without one); the others are
not.

**The rule** (SwarmConf's NEW `short_one_s`, 0 by default, which is off; dir-emu v50's `--short-one-s S`): a member SUSPECT here
whose freshest accusing ticket's degree d is at least 4 and whose accusers number d - 1 (C = d - 2: at least three holders
accusing, one short) is taken DEAD max(short_one_s, the floor) after this node took it SUSPECT, instead of at Lifeguard's timer.
Every other case is unchanged: every other holder confirmed (C >= d - 1): the floor; two or more short (C <= d - 3) or d <= 3:
Lifeguard's timer. A refutation (an ALIVE of a higher incarnation) that comes before it beats the SUSPECT, as before. The heads run
the same rule (they share the timer). No new message, no byte.

*Why 2.5 s.* It is 5a.16's measured window for a slow member (a member 2 s slow refutes inside it: 9a.11), above the 1.5-s floor
a full confirmation keeps. Expected: a crash one holder short at about 3.8-5.8 s instead of 7.0-8.7 s.

*Considered, not built:* (a) count in the degree only the neighbours that probed recently: it changes what a ticket means (G.5 (b))
and needs a trace of which holder is missing first; (b) restate D-03 under 5% loss as 5 s p90 and about 9 s p95: the founder's
call, kept for the case this rule fails.

**What it costs (named).** d - 2 accusing holders that lie (each must hold the subject's ticket: DIR-I32) get a live member DEAD
2.5 s after their SUSPECT unless its refutation comes first, where before they needed 5.56 s; 5a.21's voiding of an accuser flagged
by three subjects is unchanged. A live member at 5% loss is taken DEAD this way only when at least three holders' probes of three
PINGs each fail within 2.5 s (about 1e-9 a member a second by the arithmetic, not measured): SW2's false DEADs are the measure.

**Failure cases.**

| Case | Before | With the rule |
|---|---|---|
| every other holder accuses | the floor (1.5 s) | unchanged |
| one holder silent, degree 4 or more | Tmin (5.56 s at 600 members) | 2.5 s |
| two holders silent | Lifeguard's timer (8.56 s at degree 5) | unchanged |
| degree 3, two of three accuse | Lifeguard's timer (10.9 s) | unchanged |
| a member 2 s slow | the floor holds 1.5 s; it refutes in about 2 s | the 2.5-s window is longer than the floor's: no new exposure (5a.18's "3 s slow or more" stands) |
| a refutation inside 2.5 s | beats the SUSPECT | beats it |
| d - 2 hostile ticket holders | a 5.56-s window to refute | a 2.5-s window (the named cost) |
| an older ticket of a lower degree | the freshest ticket's degree counts | the same |
| one holder cut off by a partition | Tmin | DEAD sooner (the others reach the member no more either) |
| a wake from sleep | t_susp reset | the same |
| `short_one_s` 0 (the default) | | v49a's timer: dir-emu without the flag gives its earlier trace |
| a floor of Tmin (`dead_floor_s` below 0) | | never sooner than it (the max) |

**Invariants. NEW DIR-I112 (while `short_one_s` > 0):** a member is never taken DEAD by this rule sooner than max(short_one_s, the
floor) after this node took it SUSPECT, nor with fewer than three accusing ticket holders; DIR-I67 (the floor on a full
confirmation) and DIR-I32 (only a ticket holder accuses) are unchanged.

**Tests.** mt-swarm's NEW SH (short_one_selftest, in dir-emu's `--dir-selftest`): the timer at S = 601 with the defaults: (A) 4 of 5
accusing: 2.5 s; (B) 3 of 5: Lifeguard's 8.56 s; (C) degree 3, 2 of 3: 10.89 s; (D) 3 of 4: 2.5 s; (E) 5 of 5: the floor; (F) off,
4 of 5: Tmin; (G) a floor of Tmin: never sooner than it; (H) a stale degree 2: Lifeguard's. The runs (round 944): dir-emu v50 at
seeds 1-3, SP3c without the flag (the baseline: v49a's timer; SP3c never ran on v35-v49a) and with `--short-one-s 2.5`; with it,
D-03, SW6 and SW2 (its false DEADs). **Where 5a.27 is (5 Dec 2026):** mt-swarm.h's `swarm_susp_time` (off by default) and dir-emu
v50; mt-node gets it with a version the manager decides (decision 269's way), after its measure (open item G.53).
**Measured (round 944):** SP3c on dir-emu v50 FAILs at seeds 2 and 3 without the flag (the members' p95 5.219 s with one
crash at 7.15 s, and 5.003 s) and PASSes at seeds 1-3 with `--short-one-s 2.5` (the members' p95 4.859, 4.517 and 4.251 s;
the slowest crash 5.22 s); at seed 1 the rule never fires and the trace is byte for byte the run without it. SW6 and
SW2 PASS at 3 of 3 with it (SW2: 0 false DEADs). D-03 PASSes at seeds 1 and 3; at seed 2 it FAILs the same way without
the rule and on v49a, the same trace: an older fault of the head's sources (G.52, 5c.19).

## 5b. Cards in a swarm (plan 03's round 03.7; specified 18 Nov 2026 before its code)
- **With the economy's protocol (economy-protocol-spec 5.1; noted in round 588):** the signers' beacon's gossip kind once asked here is not needed: drand is the beacon (decision 244) and the witnesses' form W its fallback (the HS-O3 design, decision 247; round 583).
*Every member holds every fresh card of its swarm within seconds, so any three of them can answer a head (03.8), within
DIR-I2. Plumtree over HyParView (Leitao, Pereira, Rodrigues 2007: an eager-push tree repaired by lazy announcements),
built as its first step: lazy push only (Plumtree with an empty eager set), the eager tree behind a switch.* (**v9.5x,
5a.11 (4): a card of a key new to a member goes at once to two neighbours that relay; everything else lazily.**)
- **A card's life (M4; 03.2's open point, open item B.43).** Re-issuing every card at half of a 300 s life floods S/150
  cards a second through every member (5.3 kB/s at 600, 17.6 kB/s at 2,000: over DIR-I2). So **liveness is SWIM's and
  content is the card's**: a card lives up to 3,600 s (mt-card.h's `TTL_MAX`), re-issued on a change and every 30
  minutes; inside a swarm a card is usable while its key is ALIVE and within its time (DEAD or LEFT: kept apart, 5a.1);
  at a head a card leaves on its key's DEAD or LEAVE pushed by the members it observes, and at its time. mt-node's
  published card lives `min(3,600, TTL_MAX)` and is re-issued at half of it, at most every 30 minutes. ~~Named, until
  mt-card.h's `TTL_MAX` is raised to 3,600: 300 s, re-issued every 150 s~~ **done 18 Nov (mt-node v9.5f, mt-card.exe
  rebuilt):** `TTL_MAX` is 3,600 with its message "a time to live over 3600 s", its selftest's case at 3,601 s (and 3,600
  taken), test_card.py's C19; the published card lives 3,600 s, re-issued every 1,800 s (v9.5f's DL line checks it).
  mt-block checks with the same constant at its next build (it must be rebuilt: the block helper's) and keeps its own
  hand-over cap of 300 s (`std::min(300, ttl)`: its hand-over card never leaves the device).
- **The message id** (40 bytes): a card's key (32) | its sequence (u64): one sequence a key for all its blocks (10.2), so
  the id is unique; the store is by (key, block): one DirNode a block. An item of plan 06's evidence: its signer (32) |
  its t (u64, unix ms) (integrity-spec 9.6b's "the accuser's key | the t field"). A TWICE (03.3) will have key |
  0xFF..FF; a REVOKE is 03.11's. A higher sequence supersedes; a card past its time is dropped and never sent.
- **The kinds:** 1 a card (at most 1,100 bytes: one datagram); 5 a TWICE and 6 a REVOKE (reserved: 03.3's evidence and
  03.11; a frame of these kinds is ignored in this version); **7 an EXVF** (a verification, at most 512 bytes: one
  datagram; integrity-spec 6b); **8 an EXEV** (a decoy's evidence, at most 65,536 bytes: in pieces of 1,024 bytes, at
  most 64; integrity-spec 9.6b). The EXEV's rows (EXRW, megabytes) never travel in the swarm (9.6b: fetched by hash).
- **Frames** (user 1 of the sealed datagram; type (u8) | swarm id (8) | body; little-endian):
  | Type | Name | Body |
  |---|---|---|
  | 0x20 | GOSSIP | id (40) \| round (u8) \| kind (u8) \| length (u16) \| bytes: a card or an EXVF whole; an EXEV's piece: piece (u8) \| pieces (u8, 1..64) \| chunk (1,024 bytes, the last one shorter) |
  | 0x21 | IHAVE | n (u8 <= 24) \| n x (id (40) \| round (u8) \| kind (u8)) |
  | 0x22 | GRAFT | id (40) \| round (u8) \| kind (u8), and for one piece of an EXEV: piece (u8) |
  | 0x23 | PRUNE | nothing (step B) |
  | 0x24 | SYNC | part (u8) \| parts (u8) \| n (u8 <= 26) \| n x (id (40) \| kind (u8) \| vh (4)) |
  | 0x25 | SYNC_HASH | count (u16) \| hash (16: BLAKE2b-128 of the sorted (id \| kind \| vh) of its fresh cards and held items) |
  **vh (03.3, 18 Nov; decided, delegated):** the first 4 bytes of BLAKE2b-256 of the card's or item's bytes. Step A never
  fetches a second version of an id it holds, so without it a key that signs two cards of one sequence splits a swarm in
  two halves that never meet; with it, two neighbours holding two versions differ in their hashes, exchange digests, and
  each GRAFTs the other's version of that id (at most 8 a digest): step 5 then sees the TWICE (3a.4). SYNC's largest
  frame: 9 + 3 + 26 x 45 = 1,182 bytes.
  The kind rides in IHAVE, GRAFT and SYNC (**decided 18 Nov, delegated; it changes the plan's IHAVE and SYNC by a byte
  an entry**): a device key signs both its cards and its evidence, so the id alone would not tell a receiver which
  store to look in (a card's sequence held of that key would hide an EXEV of the same signer). The largest frames:
  GOSSIP 53 + 1,100 = 1,153 bytes; IHAVE 9 + 1 + 24 x 42 = 1,018; SYNC 9 + 3 + 26 x 45 = 1,182 (03.3: with vh): one datagram each.
- **Step A (built; the default).** A node that takes a new card (its five steps, 03.3's limits, newer than the held one,
  not a hand-over card) or a new item (below) puts (id, round + 1, kind) in the IHAVE batch of every active neighbour
  except the one it came from; a batch leaves at the first tick at least 50 ms after its first entry (the node ticks
  every 0.1 s: 50-100 ms), at most 24 entries a frame. On an IHAVE for an id it lacks, a node sends GRAFT **at once** to
  that announcer, unless a GRAFT for that id is outstanding (the announcer is then queued, at most 8); no GOSSIP within
  500 ms: GRAFT to the next queued announcer; none left: given up (SYNC repairs). A GRAFT is answered with the GOSSIP of
  the card held of that key whose sequence is at least the asked one (a newer card carries its own id), or of the item
  (an EXEV: every piece, or the one piece named); nothing held: no answer. A GOSSIP's bytes must carry the frame's id
  (a card: its key and sequence; an item: its signer and t), else the frame is bad. A card or item that fails its
  checks (or a bad frame): dropped, and that sender's frames for that id ignored 10 minutes. An EXEV's pieces wait 10 s
  from the first; a missing piece is GRAFTed by its number from the same sender after 500 ms, at most 4 times, then
  from the next announcer. **`Spread` refuses** a card over 1,100 bytes and a card whose field 11 names a loopback
  address (a hand-over card: M5, 10.2); neither is stored or announced (CARD-I2).
- **Step B (Plumtree; built behind `SpreadConf::plumtree`, false by default, `dir-emu --spread plumtree`):** a new card
  or item goes as GOSSIP at once to the eager set (the active neighbours not pruned; a new link starts eager) and as
  IHAVE to the lazy set; a duplicate GOSSIP moves its sender to lazy and is answered by PRUNE; a GRAFT received moves
  its sender to eager; when an IHAVE's round is 3 or more below the round at which the GOSSIP came, the IHAVE's sender
  is GRAFTed (it then sends eagerly to us) and the GOSSIP's sender PRUNEd. Turned on only if 03.1's SS5 or I2 and D-01
  show step A over budget; until then the named next step (open items).
- **Anti-entropy** (memberlist's push-pull, made cheap: M4). At each new active link (the side whose 32-byte key is
  lower sends: one exchange, not two), at a wake (to every active neighbour), and every 60 s with one random active
  neighbour, a node sends SYNC_HASH. A node whose own hash differs answers with its digest: SYNC in parts of 26 entries
  (every fresh card and held item). A digest is read only from a node sent a SYNC_HASH in the last 5 s, its parts
  within 2 s. The asker then GRAFTs every (id, kind) it lacks from that node (marked "by SYNC": outside 03.3's rate),
  and puts in that node's IHAVE batch every fresh card or item of its own the digest lacks (a card: no id of that key
  with a sequence at least ours). **One digest, not two** (decided 18 Nov, delegated: the plan had both send their
  digests; the asker's IHAVEs cover the other direction for half the bytes). 600 cards: 24 frames, ~27 KB, only when
  the hashes differ.
- **The heads (until 03.8: the frame's subscribers by `W`; named):** every new card of their block and every new item
  is pushed to them at once as GOSSIP, and at their `W` the store as GOSSIPs. 03.8's OBSERVE and TOP replace it.
- **03.3's rate, restated (S-04, m5):** a card whose issue time (field 5) is less than 10 s after the held card's of
  the same key and block is dropped (counted, said once a minute), unless it came by SYNC. **Counted between issue
  times, not arrivals** (decided 18 Nov, delegated): the issuer waits out its 10 s (mt-node's dir_own_tick since 03.2;
  the emulator's `publish` since this round), so an honest card is never dropped whatever the network's jitter, and a
  liar's burst is bounded by the 120 s skew (13 cards, then one a 10 s). The 8 blocks a key (03.3): not counted in this
  round (one DirNode a block cannot see the others; named, the host's count across its swarms). **v9.6a (10.9 (1), decision
  196): also taken inside the 10 s, a newer card that adds field 11 or field 17 the held card lacked** (a member's first way in
  after its start: its first card goes before its STUN answer and its relay's welcome); each such gain once (the card held
  then names that field), so a liar that drops a field and adds it again gets at most two cards a 10 s.
- **Items: plan 06's evidence (integrity-spec 6b and 9.6b; owed to plan 06 by 06.7-06.9).** The carrier checks, before
  an item is kept or passed on: its magic ("DNEX1" an EXEV, "DNXV1" an EXVF), its size (at most 65,536 and 512), its
  signer (an EXEV's accuser, bytes 5-36; an EXVF's verifier, bytes 37-68), its t (an EXEV's bytes 69-76; an EXVF's after
  its kind), and its signature (Ed25519 by the signer over "DNILE-EXEV1" or "DNILE-EXVF1" and every byte before its last
  64). The carrier never judges the content (mt-block's exam-verify does). An item is kept 90 days by its t (older:
  dropped, never sent), at most 2,000 a swarm (the oldest out) and 16 a signer (that signer's oldest out); **at most 4
  new items a signer an hour are passed on** (more: kept where they land, never announced, counted). **The signer's caps a
  kind (mt-node v9.6z; round 523; open item G.22 (f)'s first part; specified before its code):** until v9.6y the 16 kept and
  the 4 new an hour counted a signer's tree heads (kind 9, update-trust-spec 4d: a device's own head, spoken at a change and
  every 6 hours) and its evidence (kinds 5, 7, 8) together, so a device that is a head and speaks heads saw its newest head
  push out its own oldest evidence (kept 90 days) and take one of its 4 an hour. Now they are counted apart: evidence 16 kept
  a signer and 4 new an hour, as before; heads 8 kept a speaker (24 hours each: one every 6 hours and its changes) and 4 new
  an hour; the 256 heads a swarm and the 2,000 items a swarm as before. **Invariant DIR-I76:** a signer's head never pushes
  out its evidence nor takes its evidence's hourly share, and the other way round. **Tests:** mt-spread.h's selftest NEW check
  (a speaker with 16 evidence items and 8 heads keeps all 24; a ninth head pushes out its oldest head only; its fifth new
  evidence item in an hour held back while its heads still pass). A head offers its
  own items to the members it observes (03.7: its `W` contacts; 03.8: its sources); a member takes an item from anyone
  (its signature, not its carrier, makes it), so evidence enters the swarm from the heads that wrote it. mt-node's
  folder: `--dir-evidence DIR` (the lab's MT_BLOCK_EVIDENCE_DIR, integrity-spec 6b): every 60 s the new or changed
  `*.exev` and `*.exvf` are read and offered to every swarm the node holds or observes; a new item from a swarm is written
  there as `<SHA-256 hex of the record>.exev` or `.exvf` (as mt-block names its own), tmp then renamed, where mt-block's
  head reads it every 60 s.
- **The bytes, before 03.1 (M4):** a card of ~650 bytes, one change a member every 10 minutes and the 30-minute
  re-issue: a swarm of 600 issues ~1.3 cards a second; a member receives each card once (~700 bytes) and an IHAVE entry
  of it from each of its other neighbours (~42 bytes and a frame's 71 when alone), and sends about as much:
  **~1.3 kB/s each way a swarm** with SWIM's PING and ACK (~0.3 kB/s) and tickets and SYNC_HASH (~0.1 kB/s): ~1.7 kB/s;
  a device in 4 swarms with 6 observers 6-8 kB/s each way: under DIR-I2 with little room. 03.1's SS5 and I2 settle it.
- **DIR-I2, restated (M4 b-d):** no head holds more than 512 cards; no **device** spends more than 12,500 bytes a second
  sent, nor 12,500 received, on the directory (all its swarms, the observers it serves, its own observing, the DHT's
  packets), averaged over an hour.
- **Failure cases:**
  | Case | Seen | Done |
  |---|---|---|
  | an announcer that never answers a GRAFT (`mute`) | 500 ms | the next announcer; SYNC as the last resort |
  | an announcer that answers with an older card (`old-cards`) | the GOSSIP's bytes carry another id | a bad frame: that sender ignored 10 min for the id; the next announcer |
  | a hostile member sends old cards | step 5 (older) | dropped quietly |
  | a flood of new cards from one key | the 10 s between issue times | the extra dropped, counted, said once a minute |
  | a hand-over card (field 11 loopback) offered by a peer | `Spread`'s check | refused, never stored (SP5) |
  | one key, two blocks | two DirNodes (key, block) | both kept and spread; no TWICE (SP4) |
  | a bad card or item in GOSSIP | its checks | dropped; the sender's frames for that id ignored 10 min |
  | a member that missed 10 min (asleep) | its wake | SYNC_HASH to every neighbour: it GRAFTs what it lacks (SP2) |
  | a restarted member (an empty store) | its new links | the lower key's SYNC_HASH; the digest; GRAFTs and IHAVEs |
  | an EXEV's piece lost | 500 ms | that piece GRAFTed again (4 times), then the next announcer |
  | an item with a bad signature | its check | never kept nor passed on (DIR-I36); its sender ignored for that id |
  | a signer floods items | 4 new an hour passed on | the rest kept where they land, never announced, counted |
  | a digest from a node not asked | no SYNC_HASH to it in 5 s | not read |
  | 2,000 members in one swarm | the bytes | I2 checks DIR-I2 at 2,000; above it the region splits (03.1) |
  | a clock 10 minutes off | every card refused (4a) | said once in the node's log; it never spreads "refused" |
- **Invariants:** DIR-I2 (above); **DIR-I17** a fresh card reaches every honest member connected to its issuer through
  honest members within 5 s at 600 members; **DIR-I18** no member forwards a card it did not check; **NEW DIR-I36** no
  member passes on an item whose signature it did not check, nor more than 4 new items of one signer an hour.
- **Tests** (directory-spec 11; written, gathered for the end): D-01, D-05, D-06, I2, and NEW SP1 (10% mute: every
  honest member holds a fresh card <= 5 s after its issue, 99 of 100 cards), SP2 (a member asleep 10 min: every fresh
  card <= 10 s after it wakes), SP3 (5% loss: SP1's rule, DIR-I17), SP4 (one key holding two blocks: both cards at every
  member of each swarm and at a head; no TWICE), SP5 (a hand-over card with a loopback field 11 published by a member:
  held by nobody else 30 s later), SP6 (a head's EXEV of 40 KB and an EXVF, 5% loss: at every honest member <= 10 s; a
  forged EXEV held by nobody); `--spread plumtree` runs SP1 and D-01 again for step B; mt-node's selftest SP.

### 5b.1 As built (18 Nov 2026: 03.7's code; its runs gathered for the end)
- **tools\mt-dir\mt-spread.h** (new; sans-IO, no clock): `struct SpreadConf` (every timer and bound above: the 50 ms
  batch, the 500 ms GRAFT wait, the 60 s SYNC, 24 IHAVE entries, 26 digest entries, the 10 s rate gap, the items' 90
  days, 2,000 and 16 a signer, 4 new an hour; a GRAFT's asker served 100 a second, 600 at once: a restarted member's
  refill, never more), `class Spread`: the IHAVE batches a neighbour, the GRAFT timers and their announcers, the bad
  (sender, id) table, the EXEV's assemblies (one a sender, so interleaved senders never stall each other), the digests,
  step B's lazy set and the rounds of its optimisation, the items; `item_fields` (an EXEV's and an EXVF's signer and t);
  and its in-memory selftest (mt-node's SP). The card store stays the host's (dir-proto.h's `view_`).
- **tools\mt-dir\dir-proto.h**: one Spread a DirNode; the frames 0x20-0x25 to it (of its own swarm id only); the frame's
  `C` gone; `take` returns 1 (new: announced, and pushed to the heads that asked), 2 (held, older, lapsed, or within
  10 s of the held one's issue time), -1 (refused: a hand-over card, the frame's goodbye card); `wants`, `bytes_of`,
  `fresh` (the spread's view of the store); a `W` is answered by GOSSIPs and the items; the stand-in card gains `local`
  (field 11 loopback); `msg_wire` counts a carried stand-in card as 650 bytes (GOSSIP, JOIN and FORWARDJOIN too);
  the emulator's `publish` waits out its 10 s; a restart starts with an empty store (refilled by SYNC, 9a.4).
- **tools\mt-dir\mt-swarm.h**: the hook `on_link` (a link made or gone: the anti-entropy); **a fault of 03.6's found
  and fixed**: the flood's seen set was never pruned (its loop sat inside a comment), so it grew for ever and an event
  more than 10 minutes old was never taken again; now kept 10 minutes as 5a says.
- **dir-emu v4**: `--spread lazy|plumtree --batch-ms --graft-ms --sync-s`; a key held for two blocks (SP4: a message
  to it goes to the node whose swarm id its header names); the cases SP1-SP6; the items' signatures are the stand-in.
- **mt-node v9.5d** (tools\mt-link\patches\v95d-spread.py): a loopback field 11 marks a hand-over card (`dir::Card::local`;
  IPv4 127/8, IPv6 ::1 and ::ffff:127/104); **the test switch `MTL_TEST_LOOPBACK_CARDS`** (named) lets the lab's
  processes on 127/8 through (test_dirnet.py sets it); the GOSSIP's id checked against the card's key and sequence
  (`card_kseq`); `--dir-evidence DIR` (every 60 s, the files read again when their size changes; a new item written as
  `<SHA-256 hex>.exev|.exvf`); `dir status`'s DIREV line; the selftest's SP line. **Named, not built here:** the card's
  hour (mt-card.h's `TTL_MAX`: its owner's edit, above); the 8 blocks a key (the host's count across its swarms); the
  kinds 5 and 6 (03.3's TWICE, 03.11's REVOKE); a head's own items reach the members through its `W` contacts until
  03.8's sources.

### 5b.2 One card a (key, block): another block's card never touches this block's view (mt-node v9.5o; the audit of 19 Nov 2026, finding 2; specified 19 Nov before its code)
- **The gap.** 5b says the store is by (key, block): one DirNode a block. The DirNode's `take` keyed its store by the key
  alone and never looked at the card's block, and mt-node's check marked another block's card (block 0xFFFF) but still
  called it checked. A device holds one sequence for all its blocks (M5), so a key's newer card of another block replaced
  this block's card of that key: the swarm then announced it (IHAVE, GOSSIP to heads), while `cands`, `fresh`, WHO and
  SAMPLE dropped it as another block's. Anyone with a session could push a member's other-block card into a swarm and
  hide that member from every head; the hiding count could not see it (every source left it out alike). Decision 140's
  runs (one key in up to 8 unit swarms) make such keys the normal case.
- **The rule.** A DirNode's store holds only cards whose field 6 names its block. A checked card of another block is
  **refused at `take`** (a GOSSIP's sender is then marked for that id, 5b's bad-frame rule, and the id GRAFTed from
  another announcer, as for any refused card); it never replaces, announces, serves or counts as this block's card of
  the key, and it is not a member's card for 5a.2. Its id (key, sequence) is remembered as another block's (at most
  4,096, the oldest out), so the spread does not want it again (`wants`). A key's cards of two blocks live in the two
  blocks' DirNodes; mt-node's head view (`dir_view`, by key and block since 03.2) was already right.
- **Failure cases:**

  | Case | Seen | Done |
  |---|---|---|
  | a key's newer card of block B pushed into block A's swarm (GOSSIP, a JOIN, an entry, a SYNC) | its field 6 | refused; A's card of the key untouched; the id not wanted again |
  | an honest member of A announces such an id (an older version that took it) | the GRAFT brings it, `take` refuses it | that announcer marked for that id (10 minutes); A's view untouched |
  | one key, two blocks, one sequence each, the same issue time | two DirNodes | both kept, no TWICE (3a.4: a TWICE needs the same field 6) |
  | a key's card of A and of B with one sequence (a device that broke M5) | (two stores) | not seen as a TWICE across blocks (named: 3a.4's rule) |

- **Invariant DIR-I39:** a DirNode's store, the IHAVEs and GOSSIPs it sends, its TOPs, SAMPLE and WHO answers and its
  `member_card` hold only cards of its own block: no card of another block ever replaces or hides a key's card of this
  block.
- **Tests (written 19 Nov, NOT RUN: gathered for the end):** mt-node's selftest BK (a DirNode in memory: a key's newer
  card of another block by GOSSIP and by JOIN refused, its card of this block kept, the id not wanted again; a card of
  this block of a newer sequence still taken); dir-emu's NEW BK1 (SP4's key holding blocks 0 and 1, and an `other-block`
  node in swarm 0 that GOSSIPs the key's block-1 cards to its neighbours and heads every 10 s for 10 minutes: every
  honest member and head of swarm 0 holds the key's block-0 card at every check, and the key is in every head's ranked
  set whenever its TOPs name it).
- **As built (19 Nov, mt-node v9.5o, dir-emu v9; tools\mt-link\patches\v95o-block.py):** dir-proto.h's `take` refuses a
  card whose block is not the node's (`n_other_blk_`, `other_ids_`, `other_block=` in `stat`), `wants` asks
  `other_ids_`; `block_selftest`; dir-emu's `other-block` hostile switch and case BK1.

### 5b.3 The EXVF read as integrity-spec 6b writes it (mt-node v9.5r; round 328, 19 Nov 2026; specified before its code)
- **The gap.** integrity-spec 6b's EXVF: `"DNXV1"` (5) | SHA-256 of the EXEV (32) | the verifier's key (32) | its kind (u16
  length, the bytes: from offset 69) | outcome (1) | t (u64 ms) | sig (64): 144 bytes plus the kind (mt-block's
  `exvf_body`). mt-spread.h's `item_fields` read the kind's length at 69 but placed the kind at 72, so it required one
  byte more than 6b and read t one byte late: every EXVF made by mt-block was refused (`offer` false, never kept nor
  passed on). SP6 offered 1 of its 2 items (the EXEV) and no member held both; the case read t at the same wrong place.
  mt-spread's own selftest SP passed: its "forged EXVF held by nobody" was refused for its layout, never its signature.
- **The rule.** The kind at 69 + 2 = 71, the outcome after it, t after the outcome: 6b exactly. Nothing else changes.
- **Failure cases:** an EXVF one byte longer or shorter than its kind's length says: refused (as before, now by 6b's count).
- **Tests (written 19 Nov):** SP6 on dir-emu v12 (its own read of t moved to 71 as well); mt-node's selftest XV (an EXVF
  made byte for byte as mt-block's `exvf_body` makes it: its signer and t read, kept and announced to the node's
  neighbour; one signed by another key, and one of the old 72-byte layout, refused).
- **As built (19 Nov, mt-node v9.5r; tools\mt-link\patches\v95r-spread.py):** mt-spread.h's `item_fields` (71), its
  `exvf_selftest`.

### 5b.4 A lone GRAFT asked twice (mt-node v9.5t; decision 155 (8); round 331's helper, 19 Nov 2026; specified before its code)
- **The gap (G.27 (h), b2).** A node told of a card GRAFTs its first announcer at once and the next after 500 ms; with no
  next one it gave the card up, and the card waited for the next SYNC (60 s). Under loss a GRAFT or its GOSSIP is lost about
  one time in ten (5%: 1 - 0.95^2), and in a lazy push one announcer is common: SP3's re-issued card missed members past 5 s.
- **The rule.** When no other announcer is left, the last one is GRAFTed a second time, once, after its 500 ms; the card is
  given up only when that one too brings nothing in 500 ms. Never after a bad frame from it (it is marked bad). An
  announcer that comes meanwhile is tried first (unchanged). Cost: one GRAFT (43 bytes) an id whose last announcer was silent.
- **Failure cases:**

  | Case | Seen | Done |
  |---|---|---|
  | one announcer, its GRAFT or GOSSIP lost | no GOSSIP in 500 ms | GRAFTed again; given up 500 ms later (SYNC repairs) |
  | two announcers, the first silent | 500 ms | the second, then the second again, then given up |
  | the announcer sent a bad frame | marked bad | the next one, or given up: never asked again |

- **Tests (written 19 Nov, NOT RUN but by their smokes):** mt-node's selftest G2 (a card told by one neighbour, no GOSSIP in
  0.5 s, GRAFTed from it a second time, then given up; told by two, the second tried, then GRAFTed again, then given up): WRONG
  on v9.5s's headers; SP3 on dir-emu v14.
- **As built (19 Nov, mt-node v9.5t; tools\mt-link\patches\v95t-graft.py):** mt-spread.h: `Pend::tries`, `graft_next`'s
  timed second GRAFT, `n_regraft`, `graft2_selftest`.

## 5c. A head's view (plan 03's round 03.8; specified 18 Nov 2026 before its code; decision 114's G.5 (e)-(g))
*A head joins a swarm as an observer, never as a member; it draws three sources through its entries, asks each for its
top 16, measures the members itself, and keeps a view of at most 32 cards a block, 512 in all (DIR-I2). The review's C1:
the first answers must not become the sources; its M8: the TOP had no data to order by.*
- **Who observes:** a head's DirNode for each wanted block (`dir want`, 10.3) **that the device does not hold (v9.5z,
  5c.9: a block it holds and wants keeps its head view from its member core's own store, no source observed)**. **Named, until 03.3's day identity:** it
  observes under the node's own key (the device key with `--device-key`, else its link key), so its device key shows to
  the members it observes; the day identity (an observer card, a one-second proof, a day's X25519 key) replaces it.
- **Frames** (user 1 of the sealed datagram; type (u8) | swarm id (8) | body; 0x36 and 0x37 are 5.1's `WHO`):
  | Type | Name | Body |
  |---|---|---|
  | 0x30 | OBSERVE | want (u8 <= 16) \| salts (u8: bit s set for each hour-salt s in 0..2 this source answers) |
  | 0x31 | TOP | salt (u8; 0xFF: refused, the member serves its cap) \| members (u16) \| with room (u16) \| hash (16) \| n (u8 <= 16; 0 in a heartbeat) \| n x id (40) |
  | 0x32 | UPDATE | m (u8 <= 4) \| m events (5a's) |
  | 0x33 | UNOBSERVE | nothing |
  | 0x34 | SAMPLE | n (u8 <= 4) \| n x target (32) |
  | 0x35 | SAMPLE_REPLY | n (u8 <= 4) \| n x (2 x id (40); an id of 40 zero bytes when fewer than two cards exist) |
  | 0x38 | MPING | nonce (8): the head's measure (new: decided 18 Nov, delegated) |
  | 0x39 | MPONG | nonce (8) |
  | 0x3A | SKIP | salt (u8, 0-2) \| n (u8 <= 16; 0 clears) \| n x key (32): the head's unheard keys its source lists last to it (5c.16, round 894; dir-emu v48m only, not on a device; 0x3A was the never-adopted NEARQ of docs\head-view-draft-5c11.md) |
  The frame's `W`, `Q` and `A` are gone (they never ran on a device). A TOP's **hash** is BLAKE2b-128 of the 16 keys
  (32 bytes each) in its order, **not of the ids** (decided 18 Nov, delegated: a member's re-issue changes no TOP; the
  newer card is pushed as GOSSIP instead). The largest frame: TOP 9 + 22 + 16 x 40 = 671 bytes.
- **A member's TOP for a head and a salt (M8):** target_s = BLAKE2b-256(`"DNILE-TOP1"` | the observer's key (32) | hour =
  unix seconds / 3600 (u32) | s (u8)); the fresh cards of its swarm (its own included) with room (field 9's first byte at
  least 1), ordered by the XOR distance of their key to target_s, at most 2 a network and 1 young key a network (the
  network of the card's first public address in field 11: a claim that costs the liar its reachability; the head
  checks NET when it dials), the first 16. **No coordinate and no claim orders it:** two honest members with the same
  store return the same 16, so a hidden card shows exactly, nobody can claim closeness to a head (D-R3), and the head
  measures. **G.5 (g)'s other half, named:** the TOP's second 8 are the source's best measured members of the next block
  (8, 2 a network: field 12's measure); a member cannot name its next block without the model's layout (plan 04's 04.7,
  DIR-I31), so until then the TOP is 16 by XOR. ~~Not built either (03.9's): "a key seen DEAD twice in an hour goes last"~~
  (**built by 03.9, 18 Nov: 12.5**); not built:
  the version minimum of update-trust-spec 5b (no statement is carried yet).
- **Serving observers:** OBSERVE is answered with one TOP a salt asked **at once** (D-02: one trip). A member sends a
  TOP again **at once when its 16 keys for that head and salt change** (at most once a second: M3 d), and a heartbeat
  every 10 s (n = 0, the hash); at the hour each observer's new 16 are sent at a time drawn in the hour's first minute
  (never all heads in one burst). It pushes **GOSSIP** (a newer card: 5b) and **UPDATE** (every event of 5a it floods:
  SUSPECT, DEAD, LEAVE, a refuting ALIVE) for every key of its last TOPs to that head. **Caps (G.5 (e)):** at most 6
  observers a swarm and 24 a device (within N_DIR 96), at most 2 of one network; a full member answers TOP with salt
  0xFF. A head renews its OBSERVE every 60 s (answered as any OBSERVE); a member drops an observer silent 150 s, and at
  UNOBSERVE. At most one SAMPLE an asker a second, 4 MPONGs a key a second.
- **SAMPLE (C1):** a member answers, for each target, the ids of the 2 fresh cards of its swarm nearest to it by XOR
  (its own card included; no caps: SAMPLE names doors, the head checks every card).
- **The head's sources (C1, DIR-I20):** (1) **entries:** up to 8 from 5.1 (`WHO`, the DHT, the cache; in the emulator
  also the head's given contacts), each reached by a short contact; (2) **the draw:** 4 random 32-byte targets drawn
  after the entries are known, SAMPLE to every entry (and, at a re-draw, to the current sources too); the head GRAFTs
  (5b) every card named that it lacks from the entry that named it and checks it (five steps; this block; not a day
  card); 2 s after the SAMPLE (or when every entry answered and every card came) (3) **the three sources** are, for
  targets 1-3, the nearest key over all answers whose card checked, from three different networks when three exist
  (NET once dialled, the card's first address before: a clash takes the next nearest); target 4's nearest are the
  spares. Source i is asked OBSERVE with salts i and i + 1 (mod 3): every salt is answered by two sources. With one
  honest entry the attacker's share of sources is its share of identities in the swarm, not of announces. A refusal
  (salt 0xFF) takes the next nearest of the same target; none left: a new draw for that slot. (4) **Re-drawn:** one
  source in turn every 10 minutes with a fresh target (C1 c); a source that sent nothing (no TOP, no heartbeat) for 30 s,
  whose key is DEAD or LEFT, or that hides (below): its slot re-drawn at once (D-04). **The cache's source (C1 d, m1):**
  a known device (a link partner, a cache hint) whose card of the block checked is drawn as source 1 and kept while it
  answers (never re-drawn by the 10 minutes' turn). A replaced source's lists are kept until the new source's TOP of
  that salt comes (D-04: no card lapses early; **v9.5r, 5c.4: only for a salt no other source answers**; **5c.19 B1
  (round 920, `rb1`, off by default): kept by its slot until the slot's new source's first TOP of that salt, or 30 s,
  whether or not the other source answers**). **5c.19 B2 and B3 (off by default):** every slot silent while the head
  hears the network: all redrawn at once; a draw passes over keys held SUSPECT, DEAD or LEFT and keys that did not answer.
- **Hiding, counted per source (G.5 (f); D-05):** every 10 s, outside the first 2 minutes of an hour, for each source X
  and each salt s X answers: the cards the other two sources list (any salt), held, fresh, with room, issued at least
  60 s ago, that X's list for s should hold (nearer to target_s than X's 16th key, or any when X's list is shorter, the
  network cap allowing); X **misses** more than 25% of at least 4 such cards: a strike; 3 strikes in a row (3
  heartbeats) and X is replaced by a fresh draw; a check without a miss clears the strikes. Never counted per card.
  **Entries that disagree** (HV4): two entries whose SAMPLE answers for one target share no id while each names 2:
  said once in the head's log ("the entries disagree: a fake swarm may be among them"); the union rule above is the
  defence (the nearest over every entry's answers).
- **The ranked set and the view (DIR-I19, DIR-I2):** the head's **ranked set** P is every key of a TOP list it holds
  (its sources', and a replaced source's until replaced) whose card it holds fresh: the "ranked" heads of DIR-I1 are the
  heads whose P holds the key. The head **measures** every key of P (D-R3; M6): 4 MPINGs by datagram over a short contact
  (02.15's change 3), one after the other, the first only opening the contact, the median of the other three; a ping
  unanswered in 2 s is lost; at most 16 measures at once and 4 new a second; measured again after 30 minutes. Its
  **view of a block**: the 32 best of P by its own measured trip (unmeasured last, then by XOR to its own key), at most
  2 a network (NET when a session gives it, the card's address before; **v9.6a, 5c.10: a relayed key's, the address its relay
  saw, two vouched a relay network**) and 1 young key a network (DIR-I30); in all at
  most 512 cards (`512 / blocks` a block, 32 at most). **This view is what mt-node writes to `--dir-cards`** (10.3:
  `.card`, `.route` with NET, `.gone` within 2 s of leaving it, DIR-I8). The block layer measures again at HELLO (I23):
  it is what chooses. The head's store keeps only P, its sources' cards and the current draw's (pruned every 10 s).
- **Sessions (M6; DIR-I29):** a device holds at most N_DIR = 96 link sessions for the directory at once (5 a swarm up
  to 8 swarms, 3 sources a wanted block, up to 24 observers served, 1 self-check, 16 short contacts); a short contact
  closes after 30 s without a datagram (02.15); its keep-alive bytes are counted in DIR-I2.
- **Field 16, line** (open item E.6; m7): `flags (u8: bit 0 metered) | committed MB for the next 24 h (u32, rounded down
  to a power of two)`, exactly 5 bytes (mt-card.h's `F_LINE`, its size checked in `parse`: built by plan 05.3's
  owner). **A hint, never the rule:** the head prefers members whose figure fits a role's bytes (plan 05 estimates
  them) and expects a refusal otherwise; the member enforces (the map's K2: 05.3's LINE-I2). mt-node's published card
  copies field 16 from the hand-over card as it is (10.2). Privacy: a public field 16 tells the swarm that this home's
  line is metered and how much is left (privacy-spec 6), rounded for that reason. **Field sizes are fixed at the first
  network version** (m11): after it a new content gets a new type, never a new size of an old one.
- **Failure cases:**
  | Case | Seen | Done |
  |---|---|---|
  | a source dies | 30 s without a TOP or heartbeat, or its DEAD | its slot re-drawn; its lists kept until the new source's TOP of each salt (D-04) |
  | a source hides honest members (`hide`) | 3 strikes (G.5 (f)) | replaced by a fresh draw (D-05) |
  | a source returns old cards (`old-cards`) | its GOSSIP's id (5b), step 5 | the newer card from the other source of the salt wins (D-05) |
  | a member at its observer cap | OBSERVE | TOP salt 0xFF: the head takes the next nearest of that target |
  | an entry names keys of no checkable card in SAMPLE | the GRAFT or the check fails | not a candidate |
  | every entry of one lookup hostile (`fake-swarm`) | their answers disagree with a known device's | said in the log; the nearest over every entry's answers; a new draw (HV4) |
  | all three sources hostile | the hiding check against the others; the measure | a new draw; said in the log |
  | a block with no holder anywhere | every SAMPLE empty | the search again (5.1); the model's state (03.9) |
  | a card claims a fast speed it lacks | the head's ping and HELLO | ranked by the measure; the claim orders nothing (HV3) |
  | field 16 malformed | the five steps (a wrong size) | the card refused (CARD-I3) |
  | more than 512 cards would be held | the count | the worst by measured trip out (DIR-I2) |
  | a head that vanished | no OBSERVE renewal in 150 s | dropped by the member |
  | the hour's change | every head's targets move | the members' new TOPs spread over the first minute; no hiding counted in the first 2 minutes |
- **Invariants:** DIR-I2; **DIR-I19** (rewritten) a head ranks only by its own measure and its own weights, and a
  member's TOP orders only by XOR distance to the head's target: nothing a card claims orders anything; **DIR-I20**
  (rewritten) a head's three sources are drawn by `SAMPLE` targets the head drew after its entries were known, from
  three networks when three exist: no entry is a source by being an entry; **DIR-I29** a device holds at most N_DIR link
  sessions for the directory.
- **Tests** (directory-spec 11; written, gathered for the end): D-01 (the ranked heads), D-02 (OBSERVE to TOP in one
  trip), D-03, D-04, D-05 (from the head's third minute: the hiding check's own time), D-06, P44, I2 (a head's view
  <= 512 cards, its store reported), I3f, and NEW HV1 (50 heads, 600 members, 20% `hide`: every head's best 16 hold
  >= 8 honest members in 99% of head-minutes), HV2 (members over 20 networks: every head's view of the block holds >= 2
  networks), HV3 (a card claiming 10 times its speed and an honest twin on the same device: every head that
  measured both orders its view by its own measured trips only, and measures the two within 25% of each other; decided
  while writing the case: "their places differ by at most 1" would fail by the emulator's 10% jitter alone whenever
  another member's trip falls between the twins), HV4 (a head whose entries are three `fake-swarm` nodes and one honest member: >= 1
  honest source within 2 draws, the disagreement said), HV5 (60 min: every slot that is not the cache's re-drawn at
  least once; the cache's source kept while it answers); mt-node's selftest HV.

### 5c.1 As built (18 Nov 2026: 03.8's code; its runs gathered for the end)
- **tools\mt-dir\mt-view.h** (new; sans-IO, no clock): `struct ViewConf` (every bound and timer above), `top_target`,
  `top_of` and `keys_hash` (the TOP rule, pure: the emulator's oracle runs the same), `sample_reply`; `class Serve` (the
  member's side: its observers, a TOP a salt at once, again when its 16 keys change (at most once a second; the change
  found by a cheap check of each store change against each list's last key), the heartbeats, the hour's new 16 spread
  over its first minute, the caps 6 and 2 a network, the refusal, the drop after 150 s); `class Observer` (the head's
  side: the draw (4 targets, or 2 for one slot's), the three slots and their salts, the spares, the cache's source, the
  10 minutes' turn, the 30 s silence, a source's DEAD or LEAVE, the hiding count, the ranked set (kept a second, 5c.18), the
  measure (4 MPINGs, the first only opening the contact), the view, the store's pruning); its in-memory selftest.
- **tools\mt-dir\dir-proto.h**: one Serve and one Observer a DirNode; the frames 0x30-0x35, 0x38, 0x39 routed to them;
  the frame's `W`, `Q`, `A`, `J` gone; the newer card of a listed key pushed as GOSSIP and its events as UPDATE to the
  observers whose TOPs hold it (mt-swarm.h's new hook `event_out`); a head holds its entries' checked cards (a known
  device's is the cache's source); `head_view`, `ranked`, `sources`, `set_sources` (a test switch, named), `unwant`,
  `set_view_cap`; the stand-in card's `room` and `claim`; `head_selftest` (12 members and a head in memory: mt-node's HV).
  mt-spread.h gains `fetch` (the head's GRAFT of what a TOP or a SAMPLE named).
- **Found while building, decided (delegated, 18 Nov):** a draw goes to the entries, the current sources **and up to 4
  ranked members** (a head whose entries died, or sit across a cut (P44), still draws; with the nearest over every answer,
  a hostile answerer gains only where its ids are nearest to targets it cannot know); a slot's re-draw never takes its own
  source again (a re-draw changes it); a TOP from a key that is no source of ours is answered UNOBSERVE (D-02's asks).
- **dir-emu v5**: idle sessions close (11.2); the oracle and the head's checks of 11.3; `set_sources` in D-04 and D-05;
  I2's written view and store; I3f's Observer sources; the cases HV1-HV5.
- **mt-node v9.5e** (tools\mt-link\patches\v95e-view.py): `--dir-cards` holds the cores' chosen views (512 / the blocks
  wanted, 32 at most, a block), `dir drop` stops observing, 24 observers a device, the selftest's HV line (the TOP rule,
  the head in memory, field 16 copied and a 6-byte one refused, the route's NET). **A fault of v9.5a found and fixed**
  (tools\mt-link\patches\v95e-route.py): the `.route` line's NET was written in mt-node's own spelling (`4:0a040000/16`,
  `6:...`, `r:...`, `?`), not 10.3's (`a.b`, 12 hex digits), so mt-block v2.49's `route_parse` would refuse every route
  and fall back to field 11; now 10.3's spelling (`dir_route_net`), a relayed session's NET its relay's /16 (named), and
  a route whose NET cannot be spelled is not written (its dial again after 30 s). **Named, not built here:** the day identity (a head
  observes under its device key, else its link key: 03.3); the TOP's next-block half and field 12 (the layout: 04.7);
  "a key seen DEAD twice goes last" and the version minimum (03.9, plan 05); tools\mt-dir\test\test_dirblock.py (DC1-DC6
  with mt-node writing the folder: it needs mt-block's half, the `.route` read, and a model run: the block helper's and
  the night's); the 512 counted over the blocks a head wants, not over a TOP's three salts before pruning (the view is
  pruned to 32 a block before it is written, as 03.8's trap says).

### 5c.2 Hiding counted only over cards a TOP may list (mt-node v9.5o; the audit of 19 Nov 2026, finding 16; specified 19 Nov before its code)
- **The gap.** 5c counts hiding over the cards "held, fresh, with room, ... the network cap allowing". The code tested
  the network cap but not room, nor the young cap (1 young key a network), while an honest TOP lists only cards with
  room and within both caps (dir-proto.h's `cands`). A card the head holds with no room (a member that filled and
  re-issued while another source's list still names it), or a young key the young cap rightly kept out of X's list,
  was counted as hidden by X: honest sources took strikes and were drawn again (churn, and false hiding).
- **The rule.** A card counts toward X's hiding check only if a TOP built by the rule of this section could list it in
  X's place: held and fresh (as before), issued at least 60 s ago (as before), **with room in the card the head holds
  (field 9's first byte at least 1)**, nearer than X's 16th key or X's list short (as before), the network cap allowing
  (as before), **the young cap allowing (a young key whose network already has a young key in X's list is rightly
  left out)**, and, when X's list is full, **not a key the head itself saw DEAD twice in the last hour** (12.5: a TOP
  lists it last, so a full TOP leaves it out). Nothing else changes (25%, at least 4 cards, 3 strikes).
- **Named:** the "last" mark is the head's own record of the swarm's signed events, not the source's: a source that saw
  two DEADs the head did not may still leave out one card the head expects (one card of at least four: under the 25%
  alone, as before); a card whose room changed between two sources' lists within 60 s is judged by the card the head
  holds.
- **Failure cases:**

  | Case | Seen | Done |
  |---|---|---|
  | the other sources list a member that is full now (re-issued with no room) | the held card's room | not counted: no miss |
  | X leaves out a young key because its list holds a young key of that network | the young cap | not counted |
  | X's full list leaves out a key the head saw DEAD twice in an hour | the head's own mark | not counted |
  | X leaves out members with room that the others list (a hider) | as before | counted: strikes, replaced after 3 (D-05, HV1) |

- **Invariant DIR-I41:** an honest source (its TOPs built by this section's rule from the same cards the head holds) is
  never given a strike.
- **Tests (written 19 Nov, NOT RUN: gathered for the end):** mt-node's selftest HD (a head's Observer in memory with
  three sources: the other two list four members with room and four without; X lists the four with room: no strike in
  four checks; X then leaves out the four with room: replaced after three); dir-emu's NEW HV6 (600 members, 30% of them
  with no room, 20 heads, honest sources only, 30 minutes: no head counts a hiding source).
- **As built (19 Nov, mt-node v9.5o, dir-emu v9; tools\mt-link\patches\v95o-hiding.py):** mt-view.h: `Observer::Hooks`
  gains `room` and `last` (unset: every card has room, none is last), `hiding` applies them and the young cap,
  `hide_selftest`; dir-proto.h sets them (`view_`'s room, `last_until_`); dir-emu's case HV6.

### 5c.3 Hiding counted by how long a key is held (mt-node v9.5q; round 326, 19 Nov 2026; specified before its code)
- **The gap.** 5c counts toward a source's hiding only cards "issued at least 60 s ago" (time for every source to hold
  the card). A member that re-issues within a minute never has a card that old at the head, so no source is ever counted
  hiding it: D-04's and D-05's members change a card a minute, 5c.2's HV6 members fill and empty their room every
  minute. In D-05 (dir-emu v11 with 5a.3) the `hide` source took no strike in 10 minutes, and salt 2, answered by it and
  the `old-cards` source, gave the head only old cards: 465 of 470 checks right (99% needed).
- **The rule.** A card counts once the head has held a card **of its key** for at least 60 s (from the moment the key's
  first card entered its store, kept while a card of the key stays there; a key that left the store and came back starts
  again), not once its newest card is 60 s old. A TOP lists keys, not versions: a source that holds the key's previous
  card lists the key whatever its newest card's age. The other conditions are 5c's and 5c.2's, unchanged.
- **Failure cases:**

  | Case | Seen | Done |
  |---|---|---|
  | a member re-issues every minute, a source leaves it out | held 60 s at the head | counted: strikes, replaced after 3 (D-05) |
  | a new member (its first card) | held under 60 s | not counted, as before |
  | a member back from DEAD or LEFT, or past a restart of the head | its card entered the store again | 60 s again |
- **Invariant:** DIR-I41 unchanged (only cards a TOP may list count).
- **Tests (written 19 Nov, NOT RUN but by round 326's emulator runs):** D-05 on dir-emu v11; mt-node's selftest HA (a head's
  Observer in memory, every card re-issued 10 s ago: keys held 100 s that one source leaves out make it replaced after
  three strikes; keys held 30 s count nothing).
- **As built (19 Nov, mt-node v9.5q, dir-emu v11; tools\mt-link\patches\v95q-head.py):** mt-view.h: `Observer::Hooks::since`
  (unset: the card's issue time, as before: the selftest HD keeps it), `hiding` reads it, `age_selftest`; dir-proto.h:
  `held_since_` (a key's time at its EV_CARD_NEW, erased at its EV_CARD_GONE or EV_LAPSED, cleared at a restart) and
  `oh.since`.

### 5c.4 A head's lists, late answers and its store (mt-node v9.5r; round 328, 19 Nov 2026; specified before its code)
- **The gaps (measured on round 328's diagnostic copies of dir-emu v11b).**
  (1) **A replaced source's list was kept for a salt its other source still answers.** Each salt has two sources; the
  replaced one's list stood in the ranked set until the new source's TOP of that salt, and no UPDATE about its members
  comes (their source is gone): I5 (seed 1), ASN 18 down 30 s, a member of it still ranked by a block's head through the
  old list of salt 0 alone, every live source and member holding it DEAD.
  (2) **An entry's SAMPLE answer that came after the draw ended was dropped.** The draw ends 2 s after its SAMPLE; an
  entry behind a session still opening (relayed: 1-20 s) answers later. HV4: 13 of 20 heads (seed 1) took three
  `fake-swarm` sources and never drew again before the 10 minutes' turn; the disagreement was never seen.
  (3) **The store's prune read a ranked set up to a second old,** so a card fetched within that second (a key just
  listed) was dropped on arrival, and the TOP that listed it, unchanged, never fetched it again (found reading the code
  while diagnosing SP4; not measured alone).
- **The rules.**
  - A leaving source's list of a salt is kept (until a TOP of that salt) **only while no other source of the head
    answers that salt**; a salt still answered by its other source drops the old list at once.
    **Amended by 5c.19 B1 (round 920; ViewConf `rb1`, off by default):** a source that leaves for its silence, B2, its
    DEAD or LEAVE, the 10-minute turn, a refusal or a repick keeps each list as its slot's kept list, whether or not the
    other source answers, until the slot's new source's first TOP of that salt, or 30 s while a source holds that salt's
    list; a source replaced for hiding or for giving no card it listed keeps this rule as written. With `rb3` the draw's
    picks, the spares and the repick pass over what B3 skips (5c.19).
  - **An entry's late answer to the last draw** (within 30 s of its end, `ViewConf::late_s`) is read as the draw's
    answers are: its cards fetched from it, the disagreement test (two entries, one target, no id in common, each naming
    2) made against the draw's answers. A disagreement found so: said once in the log, and 2 s later (the cards fetched)
    each slot but the cache's takes the nearest of its target over every answer of that draw, late ones included, from
    a network the other sources do not hold (its own source kept when it is that one); at most once in 10 minutes. The
    draw's candidates are kept from the prune while a late answer may come.
  - **The prune keeps every key a held list names** (and a replaced source's kept lists), whether its card came before
    the ranked set was last computed or after.
  - **A source replaced from its spares keeps the network rule** (found on dir-emu v12: I5, seed 1, block 5's head held
    two sources in ASN 18, both down with it; salt 1 had no live source and four of its members stayed ranked at +30 s):
    a spare from a network the other sources do not hold first, else the nearest spare as before.
- **Failure cases:**

  | Case | Seen | Done |
  |---|---|---|
  | a source dies with members of its network (I5) | its silence; the other source of each salt answers | the dead source's lists out at its replacement: its members leave the ranked set by the live lists |
  | both sources of a salt replaced at once | no live list of that salt | the old list kept until a TOP of that salt (D-04, as before) |
  | the honest entry answers after the draw (a relayed opening) | its late SAMPLE_REPLY | the draw finished again over every answer: the nearest wins (HV4) |
  | a fake entry answers late, disagreeing with honest ones | the same test | the same re-pick: the nearest over every answer, honest ones included |
  | a card fetched just after the ranked set's last computation | the prune | kept: its key is listed |
- **Invariant DIR-I20 restated:** a head's sources are the nearest over every answer its draw received within 30 s of its
  end, to targets drawn after its entries were known.
- **Tests (written 19 Nov, NOT RUN but by round 328's emulator runs):** I5, HV4, D-04, D-05, D-06 on dir-emu v12; mt-node's
  selftest VW (a head's Observer in memory: a replaced source's list not kept for a salt its other source answers, kept
  for one none answers; an entry's late answer that disagrees makes the slots take its nearer keys 2 s later; the prune
  keeps a listed key whose card came after the ranked set was computed).
- **As built (19 Nov, mt-node v9.5r, dir-emu v12; tools\mt-link\patches\v95r-view.py):** mt-view.h: `keep_old`, `late_in`,
  `repick`, `nearest_of`, `last_` (the last draw, `late_s`), `n_dis_redraw`, the prune's listed keys, `draw_selftest`;
  (dir-emu v12b, tools\mt-link\patches\v95r-spares.py) `replace`'s spare by the network rule (no selftest line of its own:
  I5 is its test).

### 5c.5 An answer read against the draw that asked it, of the last two (mt-node v9.5s; decision 153; round 329's helper, 19 Nov 2026; specified before its code)
- **The gap (HV4 on dir-emu v12c, round 328: 19 of 20 heads, seeds 1 and 2; read from the code, the 20th head not
  traced).** A SAMPLE_REPLY names no draw: it is the asked entry's nearest ids to each target, in order. 5c.4 read an
  answer that comes after its draw ended against the last draw only, and an answer that comes while a draw runs against
  that draw. A head whose honest entry sits behind a relayed opening (1-20 s) asks it in its first draw (four targets),
  ends that draw at 2 s on the fake entries' answers, and may begin a second (a slot's: two targets; a source silent,
  full or hiding, its spares used up) before the honest answer comes: that answer is then read against the second draw
  (refused, its target count differing; or taken against the wrong targets when the counts agree) and is lost to the
  first, whose disagreement is never seen. An entry also answers one SAMPLE an asker a second, so two asks that wait on
  one opening session get one answer: the first one's.
- **The rule.** An entry answers in the order it was asked: an answer is read against **the oldest draw that asked that
  entry and has no answer from it**, of the last two finished draws (each within 30 s of its end, `late_s`), else
  against the running draw, and only where its target count is that draw's (**v9.5u, 5c.6: the one of these draws, the
  running one included, whose targets its ids fit best, a tie to the newest; "the oldest" chained after one lost
  answer, G.27 (a)**). A finished draw's answer is read as 5c.4
  says (its cards fetched, the disagreement test), and a disagreement found so finishes **that** draw again 2 s later
  (once in 10 minutes, as 5c.4): a full draw's targets 0-2 for slots 0-2; a slot's draw's target 0 for its slot alone
  (5c.4's code gave a slot's draw's two targets to slots 0 and 1: found reading the code). The prune keeps both finished
  draws' candidates while an answer may still come.
- **Failure cases:**

  | Case | Seen | Done |
  |---|---|---|
  | the honest entry's answer to the first draw comes during, or after, a second | the oldest draw it owes | read against the first: its disagreement found, the first finished again (HV4) |
  | two asks wait on one opening session (the entry answers one a second) | one answer | read against the older ask's draw, the one it answers (**wrong, round 333: the entry answers whichever ask reaches it first, the newer one in D-02 seed 1 and seed 2; v9.5u, 5c.6: read against the draw its ids fit**) |
  | an entry's answer lost (loss) | its next answer, the same target count, within 30 s | **named:** read against the older draw, a wrong one (its ids are near the newer draw's targets); it costs that draw's picks at most once (the disagreement test against the other entries, the 10 minutes' turn); a draw's tag in SAMPLE and in its answer would end it (a wire change for every node: not made) (**wrong while draws come within 30 s of each other: every later answer read against the draw before it, SP6 seed 1, G.27 (a); v9.5u, 5c.6: read against the draw its ids fit**) |
  | an answer to a draw older than the last two, or over 30 s after its draw ended | no draw owes it | not read |
- **Invariant NEW DIR-I47:** an answer is read against a draw that asked its entry, has no answer from it and has its
  target count; of two such draws, the older; never a draw over 30 s past its end (**restated by 5c.6: of several, the
  one its ids fit best**).
- **Tests (written 19 Nov, NOT RUN but by their smokes):** HV4 on dir-emu v13 (seeds 1 and 2); mt-node's selftest L2 (a
  head's Observer in memory, two entries: the first draw ends on one entry's answer, a slot's draw follows when the slot's
  spares are used up; the other entry's answer to the first draw comes once after the second ended and, in a second
  head, while it runs: each time read against the first, its disagreement said, and 2 s later the three slots take its
  nearer keys; v9.5r refused both).
- **As built (19 Nov, mt-node v9.5s, dir-emu v13; tools\mt-link\patches\v95s-view.py):** mt-view.h: `Draw::t_end` and
  `Draw::id`, `prev_` beside `last_` (`last_end_` gone), `owes`, `late_in` and `repick` on the draw given,
  `repick_id_`, `sample_in` reads the oldest draw owed first, the prune keeps both finished draws' candidates,
  `late2_selftest`. **Its smokes (dir-emu v13, HV4, 19 Nov, not a verdict):** 20 of 20 heads with an honest source within
  2 draws and 20 notes, seeds 1 and 2 (v12c: 19 and 19).

### 5c.6 An answer read against the draw its ids fit (mt-node v9.5u; decision 157; round 333's helper, 19 Nov 2026; specified before its code)
- **The gap (G.27 (a); SP6 seed 1 on dir-emu v14, round 331; traced in round 333 on a diagnostic copy of v14's source that
  prints each SAMPLE_REPLY a head reads, its trace unchanged).** 5c.5 reads an answer against the oldest draw that owes it
  first. SP6's first head drew at 12 s and got no answer from any of its three entries within the draw's 2 s; from its
  second draw (24 s) to its tenth (120 s), every answer of every entry, 24 in 9 draws, was read against the draw
  before the one that asked it: each fitted the draw it was read against by 2-16 bits and the draw that asked it by 44-69
  (the measure below). Each draw so ended unanswered and took no source, its retry 10 s after its end began the next
  draw, and the draw before stayed owed: the head never took a source, and its EXEV reached nobody. 5c.5's "at most
  once" held only when the next draw came over 30 s later. (HV4 seed 1's twentieth head, which round 331 also laid to
  this chain, has another cause: none of that run's 102 answers is read against another draw by the rule below. Its
  honest entry answered none of its SAMPLEs until 6 s after its first draw (likeliest a relayed opening they waited
  on), then one only (one SAMPLE an asker a second), the second draw's (by its fit: 26 bits against 0), read rightly;
  the disagreement's re-pick gave the head its honest source after its third draw had begun. Named, not built; traced in
  5c.7.)
- **The rule.** An honest entry's answer names, for each target, the two ids of its swarm nearest to it by XOR: their keys
  share many leading bits with that target (about the base-2 logarithm of the cards the entry holds) and about one bit
  with a target drawn at random. An answer is read against **the draw whose targets its ids fit best** of the draws
  that owe it: the last two finished draws (each that asked the entry, has no answer from it, ended at most 30 s ago,
  `late_s`, and has the answer's target count) and the running draw (that asked it, has no answer from it and has that
  count). **The fit:** over each id the answer names (an id of 40 zero bytes counts nothing), the number of leading
  bits the key's 32-byte position (the one the XOR order uses) shares with the target of the id's place, byte 0's high
  bit first, summed. **A tie goes to the newest** (contents that fit two draws alike cannot tell them apart; the newest
  is the one still choosing, or the one asked last). An answer with no target, or of the wrong size, is read against
  nothing. It is then read as before: against a finished draw as 5c.4 and 5c.5 say (its cards fetched, the
  disagreement test, that draw finished again 2 s after a disagreement), against the running draw as a draw's answer.
  **No wire change:** SAMPLE and SAMPLE_REPLY keep their bytes, and a v9.5t node answers a v9.5u head as before.
- **Its numbers (a model of the measure, round 333's scratch: one honest answer, its own draw against one other draw of
  random targets, 20,000 trials a line, 64-bit positions standing in for 256):** the other draw fits better (a
  misread) in 0.03% of answers (a tie in 0.03%) from an entry holding 200 cards at 2 targets, and in none at 4; 0.3%
  (0.2%) and 0.03% at 50 cards; 1.8% (0.8%) and 0.2% (0.1%) at 20; 15% (7%) and 10% (3%) at 5; at 1 or 2 cards about
  40%, where an entry's answer names all its cards in every place, so its contents are the same whatever the draw.
  Of the 137 answers of round 333's two diagnostic runs (SP6 and HV4, seed 1), 25 had two draws owing them: the better
  fitted by 26-69 bits, the other by 0-16 (in SP6 the better one is in each case the last draw asked before the answer
  came). Misreads are independent from draw to draw (each draw's targets are fresh): a chain of k needs k of them.
- **Considered, not taken (decision 157):** (a) a draw's tag in SAMPLE and in its answer: exact, but a wire change for
  every node, and a v9.5t member refuses a longer SAMPLE by its size check, so it needs two new frame types; (b) the
  answer's own order as a test (each place's two ids are the two nearest of all the ids the answer names, in order:
  always so for the draw it answers, so for a random other draw in about 7% of answers at 2 targets and 0.04% at 4):
  about five times fewer misreads (at 20 cards and 2 targets 0.35% against 1.8%), for a second rule; (c) never asking
  an entry that still owes an answer: a head with one entry would draw nothing for 30 s after one loss.
- **Failure cases:**

  | Case | Seen | Done |
  |---|---|---|
  | an entry's answer to a draw lost; its answer to the next draw comes while the older one still owes it (SP6 seed 1) | the fit: the newer draw's targets | read against the newer draw; the older stays owed until 30 s past its end; no chain |
  | two asks wait on one relayed opening and reach the entry in either order (each datagram's delay its own); it answers the first, one an asker a second (D-02 seeds 1 and 2: once the newer, once the older) | the fit | read against the draw it answers; the other stays owed until 30 s past its end (its answer never comes) |
  | the honest entry's answer to the first draw comes during or after a second of its target count (5c.5's case) | the fit: the first draw's targets | read against the first, as 5c.5 |
  | an answer whose target count no owed draw has | the count | not read, as 5c.5 |
  | an entry holding no card (every id zero) | the fits tie (0) | read against the newest owed draw: a running draw it was the last answer of ends at once |
  | an entry holding one or two cards | its answer names them in every place: the fit is chance | read against the draw that fits by chance: its contents are the same whatever the draw |
  | an honest answer that another owed draw fits better by chance (the numbers above) | the fit | misread, as 5c.5 named: that draw loses one entry's answer once (a disagreement found where there is none: one note, one re-pick, once in 10 minutes); the next draw's fresh targets make another misread as rare |
  | a duplicate, or an answer to a draw no longer kept (older than the last two, over 30 s past its end), while an owed draw has its count | the fit picks among the owed ones | misread, as 5c.5's "oldest" did; rare (a datagram duplicated, or held over 30 s) |
  | a liar shapes its answer to fit another draw | its ids are its own | read only against a draw that asked it and has no answer from it: it chooses what it answers to each draw already; it gains nothing |
  | a malformed answer (no target, a wrong size) | the size | read against nothing |
- **Invariant DIR-I47 restated:** an answer is read against at most one draw: one that asked its entry, has no answer
  from it and has its target count, running or ended at most 30 s ago (of the last two finished); of several, the one
  its ids fit best, a tie to the newest. A lost answer never makes a later answer be read against an older draw that
  its ids fit worse than the draw that asked it.
- **Tests (written 19 Nov, NOT RUN but by its runs):** mt-node's selftest FT (a head's Observer in memory: (0) one
  entry, its answer to the first full draw lost: its answer to the second, coming while the second runs, read against
  the second, whose three slots take its nearest keys when it ends; (1) two entries, neither answering the first draw
  in time: the second entry's late answer to the first, coming while the second draw also owes it, read against the
  first by its fit; the first entry's answer to the second, then its late answer to the first, each read against its
  own draw: the first draw's disagreement said, its targets re-picked 2 s later; (2) one entry holding no card: its
  empty answer, fitting both alike, read against the newest: the second draw ends at once); each part WRONG on v9.5t's
  headers; on dir-emu v15 the non-hostile cases of round 331's smokes, seeds 1 and 2 (round 333).
- **As built (19 Nov, mt-node v9.5u, dir-emu v15; tools\mt-link\patches\v95u-fit.py):** mt-view.h: `common_bits`,
  `Observer::fit`, `sample_in` reads the best fit of `prev_`, `last_` and the running draw (a tie to the newest; a
  malformed answer against nothing), `fit_selftest`. dir-emu v15 (v95u-emu.py) changes only its version: the protocol's
  code is shared. **Its runs (dir-emu v15, 19 Nov, round 333's helper, one at a time, no hostile switch, results\r333\;
  evidence, not a verdict):** of 24 (DE0, D-02, D-03, D-07, D-07n, SW6, SW7, SP4, SP6, HV4, AV1, AV2 at seeds 1 and 2), 11
  give v14's trace (DE0 seed 2's own, D-07, D-07n, SW6, SW7 and HV4 at both seeds); in each of the 13 others the
  diagnostic copy of v14 shows answers v14 read against a draw they fitted worse (1-28 a run, and with no loss in all
  but SP6: in D-02, two asks that waited on one relayed opening; fits 0-26 against 23-67, and in AV1 and AV2, whose
  blocks have two or three holders so that the fit is chance, 0-14 against 2-17 and 11 ties). SP6 seed 1 passes (both
  items at 200 of 200 members and 5 of 5 heads; v14 none); HV4 seed 1 stays 19 of 20 with v14's trace (its own cause,
  above); D-03's goodbye within 0.5 s in 163 of 163 and 122 of 123 head-trials, within 1 s in all (v14 162 and 123);
  D-02, SP4, AV1 and AV2 pass with figures that moved with the world.
  **SP6 seed 2 fails, 199 of 200** (v14 200): its member 62 dropped 4 of its 5 neighbours as silent (5a.7) at its
  minute's end, 120.6 s, just after the case's items began to spread at 120 s, was alone from 121.7 to 128.8 s and
  missed the EXEV at the check; in v14's world the same member dropped nobody (it lost one link at 121.4 s and had it
  back at 123.0 s): 5a.7's rule at a quiet minute's first item (G.27 (c)), not this section's.

### 5c.7 Asks that waited on one opening (HV4 seed 1's twentieth head; dir-emu v16; decision 161; round 335's helper, 19 Nov 2026)
- **Traced (G.27 (j); on a diagnostic copy of v15's source printing every SAMPLE and SAMPLE_REPLY at message level, its trace
  unchanged).** The twentieth head asked its honest entry in each of its three draws, at 61.8 s (a full draw, 4 targets), at
  64.2 and at 66.5 s (a slot's, 2 targets: a fake source failed each time); their session was relayed and came up at 67.4 s,
  5.6 s after the first ask. The three SAMPLEs reached the entry within 6 ms of each other (67.555, 67.560 and 67.561 s: each
  datagram's own delay), the second draw's first; the entry answered it and refused the two others (one SAMPLE an asker a
  second, 5c); the answer reached the head at 67.7 s, was read against the second draw (5c.6's fit), and its disagreement's
  re-pick gave the head its honest source 2 s later, its third draw having begun 1.2 s before the honest answer could come.
  In that run 12 of the 20 heads had their honest entry behind a relayed opening (1.9 to 10 s); two began more than one draw
  while waiting (3 and 2); the entry's limit refused 3 asks in the whole run, all of them asks that came together off an
  opening.
- **The verdict: a figure question.** Nothing reaches a head from an entry before their session is up, and the head took its
  honest source 2 s after the honest answer came (the re-pick's wait for the cards, 5c.4). HV4 counted the draws a head began
  while its asks waited: a head whose fake sources fail fast draws every 2 or 3 s through a relayed opening of up to 20 s.
  **HV4's figure (dir-emu v16):** the draws a head began while its asks to its honest entry waited on that session's opening
  count as one (they reach the entry together; decision 150's principle for D-01 and D-07: a relayed opening is the link's);
  the old count stays in the case's line.
- **Not built, named:** (a) the entry answering each SAMPLE that waited on one opening (say a bucket of 3 an asker, refilled
  one a second, in place of one a second): mt-node's queue (8 datagrams a key, 20 s) flushes them at once in their order, so
  the entry answers the oldest and refuses the others; a full draw's answer re-picks its three slots where a slot's re-picks
  one. It would not change this head's figure (every answer came after its third draw began) and it changes what every member
  answers. The emulator delivers waiting datagrams each at its own delay (11.2), mt-node in its queue's order (named). (b) A
  head asking again: each draw asks every entry already.
- **As built (19 Nov, dir-emu v16; tools\mt-link\patches\v95v-emu.py):** HV4's line keeps `honest_source_within_2_draws`
  beside `honest_source_within_2_draws_opening_as_one` (the pass), `heads_with_draws_on_one_opening` and
  `most_draws_on_one_opening`, read through the emulator's `on_out` (a message a node sends, before it is sent) and
  `on_open`. **Its runs (round 335):** seed 1 20 of 20 by the new count (old 19), two heads with draws on one opening (3 and
  2); seed 2 20 of 20 (old 20), one head (2); both traces v15's.

### 5c.8 A source proves it gives the cards it lists (mt-node v9.5x; decision 187; round 341's helper, 20 Nov 2026; specified before its code)
- **The gap (D-01 at 20% mute on round 341's experiment builds, the heads that missed a card printed with their sources and
  the salts that ranked the joiner).** With every joiner's card at honest members in time (5a.11), the misses left were
  heads' own: at seed 5 a head whose three sources were all mutes missed every one of the 12 joiners it ranked; heads with
  two mutes among their sources kept them for the whole run (seed 5: 416-630 s). A mute source answers SAMPLE and
  OBSERVE, beats every 10 s and lists every key in its TOPs (its store is whole: it takes cards, it relays none); it
  pushes no newer card (5c), answers no GRAFT (5b) and serves no card. 5c.3's hiding count compares what a source
  lists with what the others list: a mute lists everything, so it is never struck; a salt both of whose sources are mutes
  never brings a new card (each salt is served by two of the three sources: 5c).
- **The references.** Lifeguard and SWIM judge a member by asking it (a probe it must answer); 5a.9 judges a neighbour by
  what it was told and never answered. A source is judged by what it was asked and never gave.
- **The rules.**
  - (1) **A listed card the head lacks is GRAFTed from its lister, then from the other sources** (5b's announcers): the
    head's other sources are members and hold every fresh card of their swarm; 5b's 500 ms after the lister's GRAFT, the
    next one is asked. An honest lister gives it at once; nobody else is asked.
  - (2) **A source is asked for a card it listed when it gave none in a minute**: every 10 s (`hide_every_s`) a source that
    gave nothing asked of it in the last `give_every_s` (60 s) is sent one GRAFT for a card its TOPs list, drawn, never its
    own (a liar gives its own card). An answer is its GOSSIP of that key at that sequence or a newer one.
  - (3) **A source that leaves `give_misses` (3) asks unanswered is replaced** ("it gives no card it lists", as 5c.3's
    replacement: the next nearest of its target, else a new draw), each ask counted `give_grace_s` (5 s) after it, once a
    second; asks older than 65 s are forgotten. An honest source answers within its trip, so it is asked about once a
    minute; a mute is asked every 10 s and replaced about 25-35 s after its first list.
- **What it costs.** One GRAFT (42 bytes) and one card (about 650 bytes) a minute a source a head, about 35 bytes a second
  a head with three; the fallback GRAFTs of (1) only when a lister gave nothing in 500 ms.
- **Failure cases:**

  | Case | Seen | Done |
  |---|---|---|
  | a mute source (lists all, gives nothing) | three asks unanswered | replaced within about 35 s of its first list; meanwhile (1) brings what it lists from the others |
  | a salt both of whose sources are mutes | (1) | each card they list GRAFTed from the third source 0.5 s later; both replaced within a minute |
  | an honest source's answer lost (loss) | one ask unanswered | asked again 10 s later; replaced only with three lost within 65 s (about 0.1^3 at 5% loss a minute a source: named) |
  | a slow source (2 s late) | its answer within 5 s | counted as given |
  | a source whose card was re-issued between its list and our ask | a newer sequence | counted as given |
  | a liar that answers asks but pushes nothing | it gives what it is asked | kept (named): (1) GRAFTs what it lists from it, a second later than a push |
  | a liar that gives only its own card | never asked for its own | replaced |
  | the hour's change (5c.3's 2 minutes without hiding counts) | none | (2) and (3) run through it: they count answers, not lists |

- **Invariants:** NEW **DIR-I57:** a source that left three asks for cards it listed unanswered, each 5 s old and in
  different seconds within 65 s, is no longer a source; a source that answered every ask is never replaced by this rule.
- **Tests (written 20 Nov):** mt-node's selftest SG (H with sources s1, s2, s3, s2 a mute: a card s2 listed and H lacks is
  GRAFTed from s2, then 0.5 s later from another source, which gives it; over 60 s of heartbeats s1 and s3 answer every
  ask, one of s3's answers lost, and s2 none: s2 replaced, said once in `dir status` as `no_give=1`, s1 and s3 kept), WRONG
  on v9.5w's headers; D-01 and SP1 at 20% mute (round 341).
- **As built (20 Nov, mt-node v9.5x, dir-emu v18; tools\mt-link\patches\v95x-source.py):** mt-view.h: `ViewConf::give_every_s`
  (60), `give_grace_s` (5), `give_misses` (3), `Observer::Hooks::ask`, `Src::asks` and `t_gave`, `Observer::gave`, `gives`
  (beside `hiding` every 10 s), `n_no_give`, `n_asks`; dir-proto.h: the head's `heard` hook to `gave`, `oh.ask` (a GRAFT),
  `oh.fetch` adding the other sources as the GRAFT's next announcers, `no_give=` in `dir status` once nonzero, the selftest
  `source_gives_selftest` (SG). No wire change.
- **Its runs (dir-emu v18, round 341):** in 5a.11's: on a copy of v18 printing each head's sources at D-01's end (20% mute,
  seed 5, its trace the run's), 14 sources were replaced as giving nothing over the 10 heads, and every head ended with three
  honest sources (on an experiment build without it, one head held three mute sources throughout and missed 12 joiners).

### 5c.9 A held and wanted block's head view, from its member core (mt-node v9.5z; decision 193; round 347's helper, 20 Nov 2026; G.27 (y); specified before its code)
- **The gap (round 346's smokes, read in the code).** mt-node keeps one core a block (10.2, 10.3). A device that holds a block
  and also wants it (a member that chats: its head needs the block's members for its own chains) has one core for it, a
  member's, and `head_view()` is the Observer's list, which a member core never starts (`want` starts it only when the core is
  not a member). So the view mt-node writes to `--dir-cards` stayed empty: test_dirnet N1-N3 and test_disk DK2 could not
  pass, and such a device found no member through the directory. A wanted block that stopped being held never started its
  Observer either.
- **A block no longer held, observed under the head's key at once (mt-node v9.6z; round 523; open item G.27 (ae)'s second
  part; specified before its code).** A core of a held block runs under the device key (3a.1: a member is its device); until
  v9.6y, when the device stopped holding a block it still wanted, that core went on observing under the device key until the
  day's re-make of head-only cores, so for up to a day its observations named the device (3a.1's unlinkable day key unused
  where it should be). Now, the moment a block stops being held (its goodbye sent first, 5a.5, under the device key), every
  head-only core whose key is not the head's key is made again under it (`dir_heads_rekey`, the day key once its card exists,
  else the device key as before) and its wants given again; said once: `DIR: a block no longer held: its core made again under
  the head's key (3a.1)`. The cost: one new observation round of that block (its sources drawn again), as at a day's re-make.
  **Test:** test_dirlocal.py NEW L7 (a member with a hand-over card of 0-15 that also wants 0-15; its hand-over card moved
  aside: within 4 s the log's "no longer held: its core made again under the head's key").
- **Why 5c says "a head observes, never as a member", and what is kept.** A head must not take a member's slot, publish a card
  for a block it does not hold, or count as a holder (5a.2, DIR-I38, 12.1); and its ranked set must not be what its first
  entries say (C1, DIR-I20: drawn by targets it drew itself), ordered by nothing a card claims (M8, DIR-I19). Here the device
  is a member already, by the block it holds: nothing new joins, no slot is taken, no card is published for the head. Its own
  store is the swarm's own: every member card reaches it by the spread (5b), through neighbours chosen by the guard (5a.2)
  and judged by 5a.7-5a.12; it is exactly the store an honest source serves its TOPs from.
- **The two designs weighed (decided, delegated).** (a) A second core, an observer, beside the member: it would observe its
  block under the day key, draw three sources and measure. Refused: one swarm id would have two cores on one device (every
  frame routed by it would have to be split by kind and key); its draw could name the device's own member key (a session to
  itself); it takes two of six observer places at three members for what the device already holds first-hand; it holds
  only three sources' lists where the member holds the whole store. (b) **Chosen:** the member core's own store, ranked as
  a head ranks.
- **The rule (DIR-I60).** A core that holds its block (member) and whose block is wanted (`dir want`, 10.3) keeps its head
  view this way:
  - (1) **Its ranked set P**, made again each second: the union over the three hour-salts s of the TOP its own store gives
    its own target, `top_of(target_s(our key, hour, s), candidates, 16, 2 a network, 1 young key a network)` (5c's rule:
    fresh member cards of the block with room, by XOR, a key held DEAD twice in the hour last), **its own card left out**.
    This is what three honest sources holding our store would list for us: at most 48 keys, renewed at the hour as a head's.
  - (2) **Its measure and view as a head's:** every key of P measured by 4 MPINGs over a short contact (16 at once, 4 new a
    second, again after 9 minutes), the view the 32 best of P by its own measured trip (unmeasured last, then its weight, then
    XOR to its own key), 2 a network and 1 young key a network, `512 / blocks wanted` in all (DIR-I2); written to `--dir-cards`
    as any head's view (10.3, DIR-I8).
  - (3) **Nothing a head-only core does:** no draw, no SAMPLE, no OBSERVE (no member serves it as an observer), no hiding
    count (it has no source), and **its store is never pruned by the view** (the store is the member's: 5b's rules keep it;
    only the measures of keys out of P are dropped).
  - (4) **Its counts for 12.1:** its store's own counts (the members it holds, those with room) are its one claim; reached,
    networks and nearby are its own measures of P (DIR-I34 unchanged); it is measured from the first second.
  - (5) **Transitions.** `dir drop`: off (the view empties, `.gone` within 2 s). A head-only core whose block becomes held
    stops observing (UNOBSERVE to its sources; 3a.1 makes it again under the device key) and keeps its view by (1)-(4). A held
    and wanted block that stops being held (its card GONE: its goodbye, 5a.5) draws its sources as a head at once (5c), under
    the key its core holds (the device key until the day's re-make of head-only cores, 3a.1: named).
  - (6) **A key's network, for every cap of the directory (found by this round's runs, results\r347\dirnet-092824):** NET of
    the first of its sessions whose address is known; a key whose sessions all still dial (a route's dial with maps, an
    MPING's short contact) has none, so the card's own network counts (5c: "NET when a session gives it, the card's address
    before"). mt-node v9.5y read the first session's address, known or not, and every dialling session's 0.0.0.0 was one
    network (`4:00000000/32`): the view's cap of 2 a network took two such keys and dropped the others until their sessions
    were located, so the views of the six members behind filtering homes let cards in and out of `--dir-cards` every second
    or so (2-9 `.gone` each in two calm minutes). The same read gave the dial-back's N an observed IP of 0.0.0.0 (13.2): it
    now takes a session whose address is known.
- **Failure cases:**

  | Case | Seen | Done |
  |---|---|---|
  | keys whose sessions are still being dialled | no known address | their cards' own networks count (6); no card leaves the view for it |
  | a member alone (no other card in its store) | P empty | an empty view; its search and lone fan as a member's (5.1, 5a.7); never NOT AVAILABLE before 12.10's search |
  | a store larger than 48 (a swarm of 600) | top_of's caps | P is at most 48 keys, as a head's: the measure's sessions bounded as a head's (DIR-I29) |
  | its neighbours hide cards (a member eclipsed) | its store is smaller | the membership's defences (5a.7-5a.12); named: a member whose every neighbour hides a card ranks without it, as its TOPs to other heads would |
  | a card of P lapses, DEAD or LEFT | the store | out of P at the next second, `.gone` within 2 s |
  | the hour's change | its targets move | a new P; new keys measured (4 new a second) |
  | a key of P that never answers MPING | its measure ends unanswered | ranked last (1e9 s), as a head's |
  | `dir drop` while held | wanted no more | the view off; the member core unchanged |
  | its card GONE while wanted | `set_member(false)` | its sources drawn as a head's within the draw's time (5c) |

- **Invariant NEW DIR-I60:** a held and wanted core's head view is the best of P by its own measure under 5c's caps, P being
  exactly the union over the three salts of the TOP its own store gives its own target; it never holds its own key, never
  sends OBSERVE or SAMPLE, and never prunes its store. **DIR-I20 restated:** a head-only core's three sources are drawn by
  `SAMPLE` targets it drew after its entries were known; a held and wanted core has no source (DIR-I60).
- **Tests (written 20 Nov):** mt-node's selftest OV (dir-proto.h `own_view_selftest`: head_selftest's twelve members, m0 also
  wanting its block: a view of members, never m0; P exactly the union of the three salts' TOPs of its store; ordered by its
  measure; no OBSERVE or SAMPLE, no member serving it, its store unpruned; `dir drop` empties it, a new want fills it; its
  goodbye while it wants: three sources drawn as a head): WRONG on v9.5y's headers (its calls are v9.5y's); mt-node's VN ((6): a
  key whose sessions all still dial has no network, the first known address's is taken): WRONG on v9.5y's read; test_dirnet N1-N3
  and test_disk DK2 on v9.5z; dir-emu v20's non-hostile list at seed 1 (no case of the emulator holds and wants one block on one
  node: its heads are nodes of their own).
- **As built (20 Nov, mt-node v9.5z, dir-emu v20; tools\mt-link\patches\v95z-ownview.py):** mt-view.h: `Observer::own_ranked`,
  `own_off`, `own` (its own mode: `ranked` the host's set, `claims` and `answered` its own, `tick` the measure only, `frame` the
  MPONGs only, `stop` leaves it); dir-proto.h: `own_view_tick` (in `on_tick` for a member core), `set_member`'s two transitions,
  the MPONG to the Observer in its own mode, `ranked=` in `dir status` for it, `own_view_selftest` (OV). No wire change; mt-node's
  glue unchanged (`dir_core_sync` reads `head_view()` as before) but (6) (tools\mt-link\patches\v95z-net.py): `dir_net_pick`
  (the cores' `net_of`), `dir_sess_known` (the dial-back's `observed_ip`), the selftest VN (WRONG on v9.5y's read).
  **Restated by 5c.10 (v9.6a):** a relayed session's address is its relay's, not the member's, so it is not "known" here.

### 5c.10 A key's network for the caps, and a relayed key's (mt-node v9.6a; decision 196; round 351's helper, 20 Nov 2026; G.27 (ag); specified before its code)
- **The gap (round 349's run, results\r349\dirnet-103344, and the code).** A session the link carries through a relay has the
  relay's virtual address (link-path-spec 8c, 19a). 5c.9 (6) took any address that is not 0.0.0.0 as known, and `dc_net_of`
  spells a virtual one `r:<the relay's address:port>`: every key one relay carries was one network for every cap that reads the
  link's NET. A head behind a hard router that reached three members through the one relay kept two in its view (2 a network,
  5c): n6 lost n4, n7 lost n5, and a symmetric head reaches most hard members through a few relays. The same spelling made one
  relay host on two ports two networks: a host that runs relays on many ports multiplied its places.
- **The trade-off, written out.** A cap of the directory counts keys by a network so that one network cannot fill a view, a
  neighbour set or a vote (the eclipse: 5c's G.5 (e), DIR-I2, DIR-I30). It needs a network the head can trust, and a relay
  hides the member's address from the head. Three sources exist: (i) **the relay's own network**, seen by the link: true, but
  it is not the member's: every member behind one relay counts as one network (the gap above), and a member in one network that
  uses many honest relays counts as many networks; (ii) **the card's own field 11**, a claim: a liar behind any relay names any
  network, at no cost (the claim costs its reachability only on a direct path: 5c's "the head checks NET when it dials", which a
  relayed path never does); (iii) **the address the relay saw** (19a's introduction: a relay tells the dialer the member's
  address as it sees it, and the member the dialer's): true for an honest relay, which sees the member's real public address,
  and invented at will by a relay that lies. Chosen: (iii), with the relay's own network bounding what one relay network may
  vouch for. An honest relay then gives every member it carries its own network (the emulator's rule: 11.2); a member in one
  network using honest relays counts as that one network wherever it goes; a lying relay's network places at most V of its
  keys under invented networks.
- **The rule (DIR-I62).** A key's network, for every cap below, is:
  - (1) **known:** the network of the first of its sessions whose packets go, now, to a real address (its nominated path's, else
    the address it was located at: not 0.0.0.0, not a relay's virtual address) (5c.9 (6) restated: a relayed session's
    address is not known);
  - (2) **else, a relayed key:** the network of the address it was seen at: the real address its session is located at while
    its nominated path goes through the relay; else its relay's word (at the dialer the 's' 0's member address, 19a; at the
    member the 'i''s stranger address, 19a) or, at the member, its first message's source, **vouched by that relay's network
    for at most V = 2 keys** (**V = 1 since v9.7a, decision 237, round 526**: below): among the keys whose first relayed session goes
    through a relay of that network and whose seen address is known, the first two in the order of BLAKE2b(`"DNILE-RELAYNET1"` |
    our link key | the key); every other key relayed by a relay of that network, and a relayed key whose seen address is unknown,
    counts under **the relay's own network** (its /16 or /48, as a direct key of that network does);
  - (3) **else** (every session still dialling, or none): its card's own network (5c: "the card's address before"), as before.
  - A network is the /16 of an IPv4 address, the /48 of an IPv6 one (as 19's), for the relay as for the member. So one relay
    network places at most V + 2 keys under any cap of 2 (V vouched, 2 in its own network's bucket, shared with its direct
    keys): to fill a view of 32 through relays takes 8 relay networks, where direct keys take 16 (named: the eclipse's cost
    halved for one who runs relays in 8 networks, the price of letting a head behind a hard router keep the members it reaches
    through relays); one in one network using honest relays places 2, as on direct paths.
- **The caps it touches** (each reads the link's NET through the core's `net_of`): the head's view, 2 a network and 1 young key
  a network (5c; a held and wanted core's own view too, 5c.9 (2)); a head-only core's three sources from three networks and its
  spares (5c, 5c.4); the hiding count's network and young caps (5c.2); the member's observers, 2 of one network (5c, G.5 (e));
  the membership's network counts of its neighbours, active and passive (5a, mt-swarm.h); the dial-back's voters, one a network
  (13.2); the core's relay candidates, 2 a network (13); the core's cache choice, 4 a network (10.8 (1) as the emulator runs it:
  mt-node's file keeps its hint address's network, below); the counts' reached networks (12.1); a lone member's fan order (5a.11
  (1)). The dial-back's observed IP takes a session on a direct path only (a virtual address never), as (1).
- **The caps it does not touch, and why:** a TOP's 2 a network and 1 young key a network, and 5c.9 (1)'s ranked set built from
  its own store's TOPs, count the card's own field 11 (5c: two honest members with one store give the same 16, which no session
  of the lister's may change; the head's view is the check); WHO's entries, 2 a network (the answering address, 5.1); dir.cache's
  4 a network (the hint's own address: what a restart dials, 10.8 (1)); the link's stranger pools (19: the handshake's source,
  and an introduced stranger's address as the relay saw it: this rule already); the `.route`'s NET (10.7: the relay's /16 while
  relayed, for mt-block's chain rules, chain-spec 8; named, unchanged); mt-node's own `dir relays` listing (its network column in
  10.3's spelling; named).
- **The emulator (11.2).** Its `net_of` gives every device's own network whether its session is relayed or not, and its relays
  are honest and have no identity: this rule for honest relays, so its traces stay comparable; V is not modelled (no relay
  identity: named). No change to dir-emu for this section (its v21 is 10.9's S-04).
- **Failure cases:**

  | Case | Seen | Done |
  |---|---|---|
  | three members reached through one honest relay (a symmetric head) | each relayed, each seen address its own network | two under their own networks (vouched), the third under the relay's network: all three within the view's caps |
  | a member with a direct session and a relayed one | its direct session | the direct session's network (1), whatever the order of its sessions |
  | a lying relay inventing a network for each of its 10 keys | 10 relayed keys of one relay network | 2 vouched, 8 under the relay's network: at most 4 in a view of 2 a network |
  | one relay host on several ports | one relay network | one network for all of them (before: one a port) |
  | a member in one network using 8 honest relays | its seen address the same each time | its own network: 2 in a view, as on direct paths |
  | a relayed session whose relay never introduced it (an 8c pair relay, an old relay) | no seen address | the relay's network |
  | the link leaves the relay (a direct path proven, decision 87) | a real address | its own network at the next read (1) |
  | the link falls back to the relay | its nominated path a relay's, its located address real until a hello comes through the relay | that real address's network, vouched (2); then its relay's word if an introduction gave one, else the relay's network (named: a dial that went direct by its card's field 11 and later fell back keeps no seen address) |
  | a key of the first two leaves (its sessions close) | the order over the keys still relayed | the next key vouched at the next read; an honest member's seen network is its card's, so it keeps its network when its sessions close (3) |
  | more than V honest members behind one relay network | the order | the others under the relay's network, 2 of them in a view (named: a network with few relays, where a symmetric head reaches most hard members through one or two) |
  | IPv6: a relay or a member reached over IPv6 | the /48 | as IPv4's /16 |

- **Invariant NEW DIR-I62:** a key's network for the caps above is never a relay's virtual address; it is the network of a
  direct session's address when one exists; a relay network makes at most V = 2 keys count under networks other than its own,
  the first two by BLAKE2b(`"DNILE-RELAYNET1"` | our link key | the key); two relays in one network are one network.
- **Tests (written 20 Nov):** mt-node's selftest RN (`dir_net_rule`, no socket: three keys through one relay with three seen
  addresses keep all three under a cap of 2 a network, WRONG on v9.5z's read, which gave each the relay's `r:` spelling and
  kept two; five keys through five ports of one relay host with no seen address are one network; a key's direct session counts
  before its relayed one, WRONG on v9.5z's first-address read; the two vouched are the first two by the order; a key whose
  sessions all dial has none); test_dirnet NEW N1c (after N1, a calm 20 s: no `.card.gone` at any node, every node holding the
  seven others' `.card` throughout) and N1 itself.
- **As built (20 Nov, mt-node v9.6a; tools\mt-link\patches\v96a-net.py):** `DirNetS`, `dir_net_rule` (pure; V = `DIR_RELAY_VOUCH`
  2), `dir_net_sessions` (a snapshot kept 50 ms: each session's nominated path's address or the located one, its relay's
  address, its seen address: the located one when real, else `dc_seen`), the cores' `net_of` through them, `dir_sess_known`
  taking a session on a direct path only; the session's `dc_seen` (and `dc_seen_own`: the relay's word never over its own
  first message) set from an 's' 0's member address (`st_answer`) and an introduction's or a first message's source
  (`dc_stranger`); the selftest RN; VN restated over `dir_net_rule` (`dir_net_pick` gone). No wire change. dir-emu v21 is for
  3a.5's S-04 restated (10.9), not for this section.
- **V = 1 (mt-node v9.7a; decision 237, 27 Nov; round 526; open item G.27 (aj)).** A relay network vouches for one relayed key's
  seen network, not two: with V = 2 one relay network placed 4 relayed keys under a cap of 2 (V vouched and 2 in its own
  bucket), so filling a view of 32 took relays in 8 networks against 16 direct (the eclipse's cost halved for one who runs
  relays); with V = 1 it places 3, about 11 networks for a view of 32, and N1's three relayed members (one vouched, two under the
  relay's network, the cap 2) are still all kept. A network with few relays keeps 1 vouched and 2 relayed members a relay
  network in a view. The rule, the order (BLAKE2b("DNILE-RELAYNET1" | our link key | the key)) and everything else of this
  section unchanged; the failure table's "2 vouched" reads 1. Test: the selftest NR (RN until mt-node v9.7u, renamed by open item G.27 (bz)) (three keys one relay carries, seen at
  three networks: the first by the order under its own seen network, the other two under the relay's network, all three kept
  under 2 a network). Named as before: the emulator does not model V.

### 5c.13 A source's OBSERVE renewed once a minute (mt-node v9.7j, dir-emu v34; round 539, 28 Nov 2026; found by round 535's OB1; specified before its code)
*Found:* 5c renews a head's OBSERVE of each source every `renew_s` (60 s) so the member keeps it (its `obs_drop_s`, 150 s), and a
member answers every OBSERVE, new or renewed, with its three TOPs at once (D-02: one trip). The code (mt-view.h's Observer, since
03.8 on 18 Nov) compared the source's last OBSERVE time with `renew_s` and never wrote the renewal's time back: from a source's
60th second on, its head sent it an OBSERVE at every tick. Round 535's OB1 counted it: every TOP its members sent (7.69 M in 20
minutes at seed 1, 78 kB/s a member, 95% of their bytes) was a TOP sent at an OBSERVE. Every head of every version since v9.5e
did so (mt-node's own heads too). *Decided (decision 246, the lane's; a bug against 5c's own words, so no design changes):*
1. The renewal's time is written when the renewal is sent: a source gets one OBSERVE a `renew_s` (its first, then each renewal),
   besides 5c.4's re-ask when a TOP's list hash disagrees (at most one a 10 s, unchanged).
2. **Invariant DIR-I84:** a head sends a source at most one renewal a `renew_s`, and at most one re-ask a 10 s besides.
3. What it changes: the members' TOPs fall to their real causes (a list that changed, 5c's heartbeats every 10 s, the first
   OBSERVE's three); every case with heads moves (its traces and bytes): D-02, D-04, D-06, P44, SP3c, HV1-HV4, OB1 to run again.
- **Tests:** mt-node's selftest NEW RN (the pure `renew_due`: due at 60 s, not at 59.9; after a renewal at 60, not due again until
  120); OB1 (round 535's worlds) on dir-emu v34: `tops_at_observe` about 3 x (subscriptions held) x (1 + 20 minutes / 60 s) at
  most, the members' mean far below v32's 82 kB/s; D-02, D-04 and SP3c's figures held.
- **Amended by 5c.19 (round 920; `rb2` and `rb3`, off by default): an OBSERVE unanswered.** A slot's first OBSERVE is
  answered by a TOP or a refusal within `first_s` (22 s: a relayed session's opening, at most 20 s, and 2 s); else the slot
  is missed (B2) and its key unanswered (B3, for 300 s). A renewal of a source that beats needs no answer of its own: its
  heartbeats answer, and a source whose heartbeats stop is missed after `miss_s` (12 s). DIR-I84 is unchanged: one renewal
  a `renew_s`, one re-ask a 10 s; B2's redraw sends each new source its first OBSERVE, as any draw does.

### 5c.12 A refused OBSERVE is paced (mt-node v9.7a, dir-emu v30; decision 248 (j) adopted draft 5c.12, docs\refused-observe-draft-5c12.md; round 526; open item G.33 (h); specified before its code)
- **The gap (round 363's SS5-k4 on the model):** a head refused by a full member (TOP salt 0xFF) took the next nearest at once,
  and a slot left empty was drawn again at its next 10-s tick: 1,200 heads asking twice the capacity made 5.0 M refused OBSERVEs
  and 5.1 M session opens an hour, every member 20.4 kB/s (DIR-I2: 12.5) and 924 directory sessions (DIR-I29: 96). Asking more
  than there is room for must cost the asker, not every member.
- **The rule.** (1) *At most two candidates a slot after a refusal.* After a refusal a slot takes the next of its spares (the
  next nearest of its target, then the draw's spare target), at most two in a row; refused by the third, the slot stays empty
  (its source UNOBSERVEd as before) and is drawn again only after 60 s x 2^k, at most 10 minutes, k the slot's empty draws in a
  row (k = 0 first). k returns to 0 when that slot's source answers with a TOP. *Decided (round 526) against the draft's words
  "a TOP or a heartbeat from any source of that block resets k":* the other sources beat every 10 s, so that reading would hold
  every empty slot at 60 s and the pace would never grow; it is the slot's own source's TOP that ends the wait. (2) *A refusal
  says when room may come.* The refusing member writes into the refusal's `members` field (bytes 1-2 of the TOP, u16 LE, 0
  unknown) the seconds until its first observer would lapse unrenewed (its earliest observer's last OBSERVE + 150 s, from now;
  at least 1, at most 600): for a full member over all its observers, for one refused by the network cap over that network's,
  for the host's device cap 60. The head asks that member again for no slot before then (a hint only: an honest member's
  observers renew every 60 s, so room comes when an observer leaves). (3) *A repeated refusal opens nothing new.* A refusal
  travels on the session the OBSERVE came by (the head's), as before: nothing for the member to open (stated, already so).
  (4) *DIR-I29 at the member's directory pool.* A device whose directory strangers' pool is full (48: mt-node's share of N_DIR
  = 96 for heads' and members' dials) takes a new stranger only in place of one idle 30 s or more (a short contact's idle: an
  observer hears a heartbeat every 10 s); with none so idle the new one is answered "full" (F_CARDANS 2) and closed, counted
  `dir_full=` in the DIALS line. v9.6z evicted the idlest whatever its idle, so a flood of heads churned the pool, each open
  costing about 1,000 bytes each way.
- **States of a slot:** SOURCE (observed, answering) -> after a refusal TRYING(1) -> TRYING(2) -> EMPTY(k) until 60 s x 2^k ->
  a slot's draw -> SOURCE (k = 0 at its TOP) or, refused again, TRYING(1)...
- **Failure cases:**

  | Case | Seen | Done |
  |---|---|---|
  | every member of a swarm full (heads beyond the capacity) | three refusals in a row | the slot empty for 60, 120, 240 ... 600 s; the head keeps its other sources and its view (5c's D-04) |
  | a member refuses, then frees a place | its hint, the head's wait | asked after the hint by a draw that picks it |
  | a lying member's hint (600 s) | the head waits on it | that one member skipped up to 10 minutes; its other candidates asked |
  | a refusal from a member that is not our source | 5c's rule | UNOBSERVEd, as before (the pace counts our slots' refusals only) |
  | the head restarts | nothing kept | k = 0 (named: a restarting head asks at once once) |
  | a pool full of live observers | none idle 30 s | the new stranger answered full (DIR-I29) |

- **Invariants:** **DIR-I77** (a refusal costs the asker): a head's slot asks at most three members in a row that refuse it, then
  waits at least 60 s, doubling to 10 minutes, before it asks again; **DIR-I78** (a pool full of use stays): a member never
  closes a directory stranger heard within 30 s to take a new one.
- **What it costs:** a head short of sources holds a smaller ranked set for up to 10 minutes; a member answers each refused
  head about once a minute at most, not at every tick.
- **Tests:** mt-view.h's NEW selftest PACE (a slot refused three times in a row stays empty, its next draw after 60 s, then 120 s;
  its source's TOP ends the wait; a member's hint skips it until then; the refusal's `members` the seconds to its first lapse);
  mt-node's selftest NEW PL (the pool's rule, pure: full with one idle 30 s takes in its place, full with none idle 30 s refuses,
  not full takes); dir-emu v30's NEW OB1 (one swarm of 60 members, 150 heads, three sources each: 450 subscriptions for 360
  places, 20 minutes): on v30 the refused OBSERVEs at most a tenth of v29's on the same seed (`--pace 0`, the v29 rule, beside
  it), every head holding at least one source at the end, the members' mean sent at most 12,500 B/s; on v30 with `--pace 0`
  (the old rule) the figures written down; and every other case's trace v29's where no refusal comes (DE0, D-04, SP4).
- **OB1 mended (round 535, dir-emu v32; round 526's run found its measure at fault):** (1) a head counts a source only once that
  source answered it with a TOP (`heads_by_answered`, the rule's count; v30's `heads_by_sources` kept beside it, which read a
  slot's key whatever its answer, so a slot that had just taken its next candidate counted until that member's refusal came);
  (2) the members' bytes by frame are every line's `frame_bytes` (since v27): round 526's lines show the TOP frame (0x31)
  94.7% of the members' bytes at seed 1 (5.64 of 5.96 GB), the refusals a small part of it; NEW measures `tops_sent`,
  `tops_at_observe` (the three TOPs a new or renewed OBSERVE is sent at once), `beats_sent` and `members_top_Bps`, so the
  TOPs' causes are counted; (3) the rule judged in two worlds: the over-full one (`--heads 150`: 450 subscriptions for 360
  places) and one that fits (`--heads 100`: 300 for 360), each at seeds 1-3, with the pace and with `--pace 0`. Its rule:
  every head holds an answered source at the end in the world that fits; in the over-full one at least floor(360 / 3) = 120
  heads do (the places); the pace's refusals against `--pace 0`'s at the same seed reported, not judged (round 526: 10.3-11.5%,
  against the draft's "a tenth", a figure of the draft: DIR-I77's bound is a slot's, held by the selftest PACE); the members' mean against DIR-I2 reported
  (not judged here: the TOPs' share is a finding of its own, traced by the new measures).

*(Rewritten by 03.8, 18 Nov: this section keeps no chain rule of its own.)* A head's view (5c) gives at most 32 measured
cards a block. The chain is chosen over them by plan 04: chain-spec 8 (04.6 writes it; CH-I23 since 04.1) holds the
choice and the networks' rules (no two devices of one network in adjacent blocks, the leads from as many networks as
blocks, the followers' networks), each counted on NET (the network as the link sees the address), never on field 10.
Field 12's next-block trips are claims about others: plan 04 treats them as hints and measures the chosen hops (r148b).
Within 5% of the best (DIR-I6) is checked on the simulation at 100k (03.1's SS7).
- *(The 14 Nov text, kept for its why:)* The head gets the top K (16) per block from its swarms. Each card carries its own measured trips to the next block's members.
- The chain is chosen over that graph (Dijkstra, as in r148b, now on at most K x blocks nodes). Within 5% of the best, against r148b's 98-100% on 200 members, is checked again on the simulation at 100k.

### 5c.14 A key back in a TOP goes with the ALIVE that brought it back, and that ALIVE ends the apart-keeping (open item G.27 (bw); designed in round 722, 2 Dec 2026, from round 719's trace; specified before its code; its code: mt-node v9.7u, dir-emu v42)
- **What was wrong (round 719's trace of P44's joined checks).** A head's member table takes the events of its TOPs' keys from
  its sources (UPDATE, 5c): during a split the DEAD records of the other side's keys its sources listed reach it, and it keeps
  their cards apart (5a.6, DIR-I48: a card issued before a DEAD held is not shown, its sequence marked so that it stays apart
  once the record is forgotten). The swarm forgets a DEAD or LEFT record 10 minutes on (`keep_s`), so after a 10-minute split
  the head no longer holds the record but still keeps the card apart. After the heal 5a.22's tries and the subjects' raises
  bring those keys ALIVE at every member, but a source sends a key's events only to the observers whose last TOPs hold it (5c's
  `observers_of`), and a key DEAD at the source had left those TOPs: the ALIVE never reaches the head. And had it come, an ALIVE
  of a key the swarm holds no record of told the store nothing (only a DEAD, SUSPECT or LEFT key's return did). The source lists
  the key again, the head fetches its card (the same sequence) and keeps it apart once more; its view lacks a live member its
  own sources hold ALIVE with its card until that member issues a newer card. Round 719's R1 (P44 seed 1, v41b's trace): of the
  237 joined absences, 236 the other side's, 231 listed to the head by one of its sources now, 232 kept apart by the head, and
  the head's member table holding 7 of them DEAD or LEFT, 5 ALIVE and 225 not at all (joined 0 of 50 right).
- **The rule.**
  1. When a member sends an observer a TOP, each key that TOP lists and that none of its TOPs to that observer listed so far (any
     salt) goes first, before the TOP, as the ALIVE the member keeps of it (5a.15's latest ALIVE the key signed), when the member
     holds the key ALIVE at incarnation 1 or more; UPDATE frames (an EVENTS body) of at most 4 records.
  2. At that observer's next OBSERVE (its renewal, once a minute: 5c.13), each such ALIVE still listed and sent once goes once
     more (a lost datagram); never a third copy. A key that leaves the observer's lists is forgotten there: back in them, rule 1
     sends it again.
  3. Nothing for incarnation 0: a key never refuted can be held DEAD or LEFT at a head only by a death or a goodbye whose end is a
     newer card (5a.4's revive), which the head fetches and takes itself. Nothing for the member's own key (a head that holds its
     source DEAD has replaced it: 5c). A raise while the key is listed goes as 5a's events already go (to `observers_of`).
  4. A node (head or member) that keeps a key's card apart for a DEAD or LEFT record also keeps that record's incarnation (the
     incarnation its member table held when it kept the card apart). An ALIVE it takes ends the apart-keeping when its
     incarnation is above that one, whether or not its member table still holds the record (the swarm tells the store of an ALIVE
     taken for a key it held DEAD, SUSPECT, LEFT or not at all): the card comes back while its life lasts, and a card of that
     sequence fetched after it is taken. An ALIVE not above it changes nothing (an old ALIVE replayed brings back no dead key).
     Where the record is still held this is SWIM's own rule (only a higher incarnation beats DEAD or LEFT); where it was forgotten
     it is the same rule read from what the store kept.
  4b. **(round 725, from the selftest owed by round 722, tests owed 263)** Rule 4 as built told the store only of an ALIVE taken
     over DEAD, SUSPECT, LEFT or no record. A key that an ALIVE not above the kept incarnation takes ALIVE (rightly: its card
     stays apart) is then raised from ALIVE to ALIVE, and that raise told the store nothing: the card stayed apart until the
     member's next card. It happens after a split: a source on the side that never saw the death holds the key ALIVE at the
     death's own incarnation and its kept ALIVE (rule 1) reaches the head first; the raise that 5a.22's tries bring comes
     after. Round 722's V2-V4 left cards apart in 13, 8 and 9 member-checks at seeds 1-3, the head holding ALIVE 24 of the 28,
     8 of the 8 and 10 of the 13 absent members: this is the cause read from the code, judged by P44 on dir-emu v43.
     **The rule:** an ALIVE that raises the incarnation of a key
     held ALIVE tells the store too, and the store applies rule 4's test (above the kept incarnation: the apart-keeping ends,
     the card back while its life lasts). An ALIVE that ends no apart-keeping (none held for the key) brings no card back: a
     card the store dropped for another reason (a TWICE, 5b) is never restored by a raise. `alive_unknown` false keeps v9.7t's
     path (neither 4 nor 4b).
  4c. **(round 826, tests owed 306)** An ALIVE that ends an apart-keeping (rule 4 or 4b) ends it whole: the card kept apart
     leaves the apart store as it comes back to the view (or, the view holding a card of the key already, or the kept card's
     life over, it leaves the apart store all the same), and the key's sequence is no longer marked. **What was wrong (round
     824's H1, P44 seed 2, dir-emu v48d's --head-trace):** the code (mt-node v9.7v to v9.8j, dir-emu v43 to v48d) copied the
     kept card into the view and left its copy in the apart store; a head's prune (5c) later drops the card from the view
     when no list it holds names the key for a moment (the TOPs reshuffle as the other half comes back after a heal), and
     when a source lists the key again the head no longer wants that card (the apart store holds its sequence: 5b's
     `wants`), asks nothing and stays without the card until the member issues a newer one (read from the code; round 826's runs judge it): of the 30 member
     checks wrong after the join at P44 seed 2, all 30 cards were last dropped by the prune after 900 s, 24 of them no
     longer wanted at their sequence, 29 held ALIVE at the member's own incarnation. Rule 4 already said "a card of
     that sequence fetched after it is taken": the code broke it; nothing in the rule changes. NodeConf's NEW `apart_whole`
     (true; false: the old code, dir-emu's `--apart-whole 0`). **Where 4c is (3 Dec 2026):** in dir-emu v48e and later
     (round 826) and in mt-node from v9.8k (round 874, decision 269: r826-proto.py applied to the tree with v9.8k's
     version); mt-node v9.8i and v9.8j keep the old code.
  5. ViewConf's `top_alive` false (rules 1-3) with SwarmConf's `alive_unknown` false (rule 4) is v9.7t's path; dir-emu's
     `--top-alive 0` sets both.
- **Why the source, why with the TOP.** The ALIVE is the subject's own signed word, so any member may carry it and the head
  checks it as it checks every record; the moment a source lists a key to a head is the one moment the head can lack it, and the
  frame goes on the session the TOP goes on (one trip, D-02). A head asking for records instead would need a new message.
- **Its cost.** 142 bytes a key newly listed to an observer whose ALIVE the member keeps at incarnation 1 or more, twice: at a new
  subscription at most 48 keys (16 a salt, three salts), about 13.6 kB in two minutes; in steady state only at list changes.
  Counted: the member's `n_alive_top` and `n_alive_again` (dir-emu's swim `top_alive`, `top_alive_again`).
- **Failure cases.**

  | Case | Seen | Done |
  |---|---|---|
  | both copies lost | the head keeps the card apart | until the key leaves and re-enters that TOP, its incarnation rises (5a's events), or it issues a newer card; named |
  | the source's ALIVE older than the head's DEAD (that DEAD from another source, of a higher incarnation) | the head's SWIM rule | refused: the swarm disagrees, and the source's own copy is beaten by that DEAD when it reaches the source |
  | a forged ALIVE | the head's signature check | refused (an ALIVE is its subject's signed word) |
  | a liar source sends a genuine old ALIVE of a key now dead | its incarnation not above the head's DEAD | refused; a head that holds no record of the key takes it ALIVE until a record comes (it shows no card it does not hold fresh: unchanged) |
  | a hiding source never sends them | the keys only it lists stay apart at the head | each salt is served by two sources (5c): the other one's TOP sends them; the hiding count (5c.2) judges it as before |
  | an observer renews before the first copy could arrive | two copies close together | harmless: the head's seen set drops the second |
  | the member holds the key SUSPECT when it lists it | no ALIVE held ALIVE | none sent; its refutation reaches the observer by 5a's events once it is listed |
  | a card kept apart before this version (no incarnation kept) | an ALIVE taken | as before: the apart-keeping ends (v9.7t's rule for a held record) |
  | an accusation withdrawn (5a.21) returns a SUSPECT key to ALIVE at its held incarnation | the store told | a card kept apart for an earlier death stays apart (the incarnation not above it) |
  | (round 725) a key taken ALIVE at the incarnation its card was kept apart for (a source that never saw the death), raised later | the raise's ALIVE, ALIVE to ALIVE | 4b: the store told; above the kept incarnation, the apart-keeping ends and the card is back |
  | (round 725) a raise of a key whose card the store dropped for a TWICE, an older card of it kept from an earlier death | the raise's ALIVE | no apart-keeping held: nothing brought back |
  | (round 826) a card brought back by an ALIVE, then dropped from a head's view by its prune, the key listed again | the source's TOP names the same id | 4c: the apart store no longer holds it: the head fetches it and takes it (before: never wanted again until a newer card) |
  | (round 826) an ALIVE ends an apart-keeping while the view holds a newer card of the key, or the kept card's life is over | the ALIVE | 4c: the apart store's copy goes all the same; nothing else changes |
  | (round 826) an old card replayed after 4c ended the apart-keeping | its sequence not above the one held, or its life over | refused as before (the view holds the sequence, or a lapsed card is never taken); the key is ALIVE above its death: the card is its, rightly |

- **Invariants. DIR-I48 amended:** a card kept apart for a DEAD or LEFT record stays apart, the record held or forgotten, until a
  newer card or an ALIVE of an incarnation above the record's, whatever the member table held of the key when that ALIVE came (round 725, 4b); a raise brings back only a card kept apart. **(round 826, 4c)** Once ended, an apart-keeping leaves nothing behind: the key's card of that sequence is wanted again when the view no longer holds it. **NEW DIR-I97:** a key a member lists to an observer, held ALIVE there at incarnation 1 or more with a kept ALIVE,
  reaches that observer as that ALIVE before the first TOP that lists it, and once more at its next renewal; never a third copy
  while it stays listed, never another record. **NEW DIR-I98:** after a heal a head's view holds, within 60 s, every demanded
  member that one of its sources holds ALIVE with its card (P44's joined rule, its source-to-head part).
- **Tests.** mt-node's selftest NEW TA, rules 1-3 ((A)-(F): a member serving one observer: a first TOP's keys go first as their ALIVEs, none
  for a key without one, 4 records a frame; a key new to the observer's lists goes once; a TOP that keeps its keys sends none; the
  next OBSERVE sends each once more, never a third; a key back after it left goes again; `top_alive` false sends none); rule 4
  by the emulator's trace read (owed: a selftest of the store's half, a node with a card kept apart and its record forgotten,
  tests owed 263; **round 725:** NEW KA, a member in memory holding m2 DEAD at incarnation 7 with m2's card kept apart and the record
  forgotten: (A) an ALIVE of incarnation 7 takes m2 ALIVE and leaves the card apart, the card sent again stays out; (B) its raise,
  an ALIVE of 8, ends the apart-keeping: the card in the view (4b); (C) `alive_unknown` false: neither tells the store; dir-emu v43:
  P44 and D-06 at seeds 1-3; **round 826:** KA's NEW (D), the apart store emptied by the ALIVE that ended the apart-keeping (`apart_whole` true) and kept with it false, run by dir-emu v48e's `--dir-selftest`, mt-node's own selftest KA (D) from v9.8k (round 874); dir-emu v48e (`apart_whole` true by default, `--apart-whole 0` v48d's world to the event): P44 at seeds 1-3 (the joined checks, DIR-I98; three seeds' means), D-06 at seeds 1-3, SW1 at seed 1, P44 seed 2 with `--head-trace`). dir-emu
  v42: P44 at seeds 1-3 (the joined checks, DIR-I98), D-06 at seeds 1-3 (no change beyond seed noise: v40's mean 300.7), SW1 at
  seed 1 (DIR-I2's bytes), with v41b's trace read (round 719) to show the joined absences gone.

### 5c.15 A ranked key that answers no MPING of two measures is ranked no more until heard again (off by default (decision 266, 3 Dec 2026) since mt-node v9.8i and dir-emu v48c, round 821; mt-node v9.8h, dir-emu v48b; round 817, 3 Dec 2026, its code mended in round 819: v9.8g's and v48's prune let a head's own sources' cards go, round 818's U1; 5a.25's (3); specified before its code; rules 5b and 8, an aged key's return at the heal, designed in round 879, dir-emu v48i; rule 1c, a key never heard, designed in round 893, dir-emu v48l; measured, not adopted (decision 282))
*The gap (5a.25 (3)).* A member that leaves in silence while nobody holds its ticket stays ALIVE in its swarm until its card's
life ends, and every head that ranks it keeps it in P: in its view (its measure's trip, 1e9 when nobody answered, puts it
last among the measured, but a view of fewer than 32 measured keys still holds it), its counts, its draw's candidates and its
answers. *What a head has to see it with:* its own measure (5c's 03.9: four MPINGs, the first opening the short contact, 2 s
each, again every 540 s) and the card, which only the member can sign, so that a newer card of a key proves that it lived after
the older one. A head never asks anybody whether a member lives; nothing here is sent that was not sent before.

**The rule** (ViewConf's NEW `unheard`, **off by default (decision 266)**: round 819's runs showed it costs D-06 about 16 head-minutes on three seeds' mean, clears none of P44's gone ranked and leaves aged keys out of P after a cut heals; it is switched on again only after tests owed 299's trace and mend give D-06 a three-seed mean at least v47's and lower P44's gone ranked; false: v9.8f's rule; `unheard_n` 2, `unheard_again_s` 30):
1. **Silent.** A key's measure that ends with no MPONG at all (none of its MPINGs answered, the opening one included) is
   silent. A key that never answered a measure of this head is never counted: a key the head could never reach (its NAT, a
   relay) tells it nothing of a leaving (with `uh_never`, rule 1c, it is counted).
1b. **(round 827, tests owed 299) Any of its MPINGs.** An MPONG carrying the nonce of any MPING of the key's last measure (the
   head keeps the measure's nonces, 8 at most, until the key's next measure starts) is that measure's answer whenever it comes:
   the key is heard (rule 5: its silence from 0; an unheard key back in P at once). The trip is taken, as before, only from the
   answer to the MPING just sent while the measure runs. **What was wrong (rounds 824 and 825, D-06 seeds 1-3 with `unheard`
   on, dir-emu v48d's `--uh-log` and `--key-trace`):** all 7 keys aged on three seeds were online and answering. Each silent
   measure's MPINGs had waited for a session still opening (in the emulator a session between two devices behind NATs that
   cannot meet directly is up 1 to 20 s after its first frame, through a relay; the second measure, 30 s after, finds that
   session closed idle and opens another); the member answered them in a burst after the measure's end (member 193 at seed 1:
   the head's MPINGs from 568.3 s and from 610.3 s, its four MPONGs at 578.8 s and at 626.8 s, aged at 623 s), each answer
   carrying an earlier MPING's nonce, which the code dropped (it took only the nonce of the MPING just sent, and only while the
   measure ran), and the member's cap of 4 MPINGs a key a second dropped the burst's last. Out of P until offline or the
   re-measure 540 s later, they cost D-06 16, 19 and 12 head-minutes. The failure table's row of a slow answer already said
   "an answer any time in its 12 s is heard": the code broke it. ViewConf's NEW `uh_late` (true; false: v9.8i's code,
   dir-emu's `--uh-late 0`; it acts only with `unheard` on); counted: the Observer's NEW `n_uh_late` (dir-emu's `uh_late`),
   the status line's `unheard_late=` from mt-node v9.8k (round 874, at the end of the DIRSWARM line). **Where 1b is (3 Dec
   2026):** in dir-emu v48f and later (round 827) and in mt-node from v9.8k (round 874, decision 269); mt-node v9.8i and
   v9.8j keep the old code; 5c.15 itself stays off by default (decision 266) until the manager decides.
1c. **(round 893, tests owed 299) A key never heard, listed and silent.** With ViewConf's NEW `uh_never` (false by default;
   dir-emu's `--uh-never 1`; it acts only with `unheard` on), a key this head never heard is counted as any key: its silent
   measure is measured again 30 s later (rule 2) with a control (rule 3), and its second silent measure in a row, while another
   key answered, makes it unheard (rule 4). It is heard again by rules 5, 5b and 8 as any key and forgotten by rule 6. Counted:
   the Observer's NEW `n_uh_never` (dir-emu's `uh_never`), the keys so aged. **What was wrong (round 890, P44 seed 3, dir-emu
   v48j's `--top-trace` and `--gone-log`):** the gone-ranked checks after the join that 5c.15 left were member 536, crashed at
   about 780 s across the cut and ranked after the heal by heads 807 and 809. Their sources held its card and no record of it
   (round 892's key trace reads where its death went), and neither head had ever heard it. Rule 1 never counts such a key, so no rule of 5c.15 could age it, rules 5b and 8 included.
   **Why rule 1's reason does not hold for the view:** rule 1 kept a key the head never reached because its silence says
   nothing of a leaving. It does say something of the key's use to this head: a key the head cannot reach gives its view no
   trip (it orders last, 1e12), and the head can neither measure it nor draw it as a source. Aged, it leaves only this head's P;
   it is measured every 540 s and is back at its first answer, newer card or newer ALIVE. The price (named): a member alive
   that this head alone cannot reach (no direct path and no relay that works) stays out of this head's P while that lasts, and
   the head's counts leave it out. **Where 1c is (3 Dec 2026):** dir-emu v48l only (the header with
   tools\mt-link\patches\r893-view.py, in a copy build); mt-node gets it only with a version the manager decides (decision
   269's way); 5c.15 itself stays off by default (decision 266). **Rule 1c and 5c.15: measured, not adopted (decision 282,
   3 Dec).** With 5c.15 (rule 1c with it), 5c.16 (the wait with it) and 5c.17 together, round 904 measured at P44, seeds 1-6,
   split right 291 against 110 and gone ranked 19 against 33 (joined right 290 against 291). Their D-06 cost: a mean of
   300.33 against 303.00 (1802 against 1818); without 5c.17 (round 905), 1815 against 1818 (seed 6: rule 1c). Round 906 read
   the loss: of the head-minutes lost, 14 of 15 and 15 of 17 are members no source of the head lists (G.27 (cb)), not a rule
   of this choice at work. Off; judged again only after (cb) is read and, if it is a gap, mended, against fresh references
   with the mend in both worlds, by decision 275 (2)'s four marks. The patches stay files (tools\mt-link\patches\r893-view.py
   and r893-emu.py), never applied to the tree.
2. **Again in 30 s.** After a silent measure a key is measured again 30 s after that measure's end, not 540 s.
3. **The control.** With that second measure the head starts a measure of one other ranked key that answered it before and is
   not silent (one already running serves). The key's second silent measure in a row makes it **unheard** only if another key
   answered an MPING of this head while that measure ran. Else (the head's own way out broken, or no such key) nothing is
   aged, the doubt is counted and the key is measured again 30 s later.
4. **Ranked no more.** An unheard key leaves the ranked set P for everything P gives: the view and its counts, the draw's
   candidates, the answers; the own mode's set (5c.9) too. It stays measured every 540 s and its card is kept by the prune, so
   that it can be heard again.
5. **Heard again.** Any MPONG of it, or a card of it issued after the one held at its first silent measure: back in P at once,
   its silence counted from 0.
5b. **(round 879, tests owed 299) A newer ALIVE.** An ALIVE of the key that the key itself signed after its first silent
   measure began hears it, as a newer card does (rule 5). The head's member table keeps the latest ALIVE each key signed (5a.15);
   a source sends it with a TOP that lists the key anew (5c.14 rule 1) and with a raise while the key is listed (its
   refutation after a heal). Only the key can sign it, so it lived after the head's silence began; an ALIVE signed before that,
   or an older one replayed, brings nothing back. ViewConf's NEW `uh_heal` bit 1 (the Observer's NEW hook `alive_at`: the kept
   ALIVE's own time, on the head's clock); counted: NEW `n_uh_alive`, the unheard keys it brought back.
6. **Forgotten with its measure.** A key out of every list the head holds, or whose card it no longer holds, is dropped with
   its state (as its measure is); listed again it starts as never heard.
7. **Counted** on the head's status line (dir status): NEW `unheard=` (now), `unheard_out=`, `reheard=`, `unheard_doubt=`,
   `unheard_ctl=`; the first unheard key and the first heard again said once in the log.
8. **(round 879, tests owed 299) A path back is tried at once for every aged key.** When a key whose last measure was silent,
   or an unheard key, answers an MPING (its own answer; rule 1b's late answers count), every other unheard key whose last
   measure ended 30 s or more before is measured again at once, not at its 540 s; each at most once in `unheard_again_s` (30 s).
   ViewConf's NEW `uh_heal` bit 2; counted: NEW `n_uh_return` (the answers that set it off) and `n_uh_again` (the keys so
   measured). A newer card or ALIVE (rules 5 and 5b) proves the key lived, not that the path works: they do not set rule 8 off.

*Rules 5b and 8: what was wrong, and the candidates weighed (round 879, the manager's order of 3 Dec 2026).* Round 827's P44
with the rule on (dir-emu v48f, 1b in): a key aged while the cut kept it from the head stayed out of P after the heal until a
newer card or its next measure, up to 540 s later: joined right 47, 38 and 31 at seeds 1-3 against 46, 44 and 49 with the rule
off, after_why_unranked 1, 2 and 9 against 0, 1 and 1. (a) *"Its aging forgotten when a source lists it again":* a listing
proves nothing of the key itself: a source lists a member gone in silence until its card's life ends (5a.25 (3), the case this
section ages), and a source drawn anew lists every key it holds at once, so a plain listing would bring every gone key back at
each source turn. A listing counts only with the key's own signature: rule 5b. (b) *"A new measure when its network answers
again":* the head's own evidence that a path came back. Scoped to the key's network (5c.10) it acts only where a cut follows
networks: P44's cut follows none (every network has devices on both sides), and a real cut (a route between providers, a relay,
the head's own link) need not follow the /16 the head reads. So rule 8 takes the return of any key the head had found silent
as the signal and tries every aged key: at most one measure (4 MPINGs) a key in 30 s, and only after such a return (NAMED: a
trigger scoped to one network is not built).

*Its time.* A member gone in silence leaves each head's P, each by itself, between 42 s and about 10 minutes after it went (its
next measure up to 540 s away, 12 s for a silent measure, 30 s, 12 s): hours before its card's life ends. A member back answers
the next measure (540 s) or is back at its next card. **(round 879)** At a heal, an aged key is back within about 12 s of the
first answer after it of any key the head had found silent (a key in its 30-s second measure, an aged key at its 540-s
measure: rule 8), or at once when an ALIVE it signed after its silence began reaches the head (rule 5b).

**What it does not do (named).** It ends no record of the swarm's (the member stays ALIVE there until its card's life or a
DEAD: 5a's rules are the members'); it tells no other head (each head's P is its own, DIR-I1); a member alive but unreachable
from one head (a path broken one way) leaves that head's P, comes back at its next card and leaves again two silent measures
later (a cycle of its card's renewal: named, the price of a path nobody can use).

**Failure cases.**

| Case | What happens |
|---|---|
| a member gone in silence (no goodbye, no ticket holder) | out of each head's P within about 10 minutes (rules 1-4) |
| a member's path to one head broken, alive to the others | out of that head's P only; back at its next card or answer (rule 5); the other heads unchanged |
| the head's own way out broken (its link down) | every measure silent, no control answers: nobody aged (rule 3), the doubts counted |
| a head ranking a single key, or none other answering | no control: nobody aged (named) |
| a member slow to answer (over 2 s an MPING) | (round 827, 1b) an answer to any MPING of the measure is heard, whenever it comes before the key's next measure: never silent (v9.8i's code took only the answer to the MPING just sent: a slow answer carried an older nonce and was dropped) |
| (round 827) MPINGs waiting for a session still opening (a relay, a hole being punched: seconds), answered in a burst after the measure's end | 1b: heard at the burst; a silence counted is undone (from 0), an unheard key back in P at once (rule 5) |
| (round 827) the member's cap of 4 MPINGs a key a second drops a burst's last MPINGs | the ones answered carry earlier nonces of the measure: heard (1b) |
| (round 827) an MPONG of an older measure, or replayed | only the nonces of the key's last measure count (kept until its next measure starts): an older one is ignored; the answer comes over the key's own sealed session, so nobody else can give it |
| a key that never answered this head (a NAT that drops its MPINGs) | never aged (rule 1): as before; (round 893, `uh_never`) aged after two silent measures with a control, measured every 540 s, back at its first answer (rule 1c; named: out of this head's P while it cannot reach it) |
| (round 893) a member crashed across a cut, its death kept on its side, its card listed after the heal by a source that holds no record of it | with `uh_never`: out of the P of each head that never heard it within about a minute of its first measure there (rule 1c); without: ranked until its card's life ends or its death reaches the source |
| (round 893) a key newly listed whose session opens slowly (a relay: 1-20 s) | its late answers hear it (1b) before its second measure 30 s later: not aged |
| (round 893) a head that can open no new session (its relay gone) while its old ones answer | with `uh_never`, every key it never heard is aged (rule 3's control answers): they gave it nothing; back at their next measures, or at once by rule 8 when one answers (named) |
| (round 893) `uh_never` false (the default) | rule 1 as written: dir-emu with `--unheard 1` and no `--uh-never` gives v48k's trace |
| an attacker dropping one head's MPINGs to a member | that head alone ages it; back with its next card (rule 5); the attacker gains what dropping its answers gave before (the trip 1e9: last) |
| an attacker answering MPINGs for a gone member | it must hold the member's session (sealed): it cannot |
| a key unlisted while unheard | forgotten (rule 6) |
| `unheard` false (the default, decision 266) | v9.8f's rule (dir-emu with no flag or `--unheard 0` gives v47's trace: round 819, and round 821 on v48c) |
| (round 879) a cut heals | the first answer after it of a key the head had found silent | every other aged key measured again at once (rule 8); back at its answer |
| (round 879) an aged key refutes after the heal (a raise) | its ALIVE, signed after the head's silence began, reaches the head with a source's TOP or raise | back at once (rule 5b) |
| (round 879) a member gone in silence, after another key's return | measured again at once (rule 8): silent | stays out: no answer, no newer card, no newer ALIVE |
| (round 879) an ALIVE signed before the silence began, or replayed | its own time | nothing (rule 5b) |
| (round 879) a key often lossy, heard at its second measure again and again | rule 8 each time | each aged key measured at most once in 30 s (4 MPINGs) |
| (round 879) a key's clock ahead of the head's, its last ALIVE signed just before it went | read as after the silence began | back in P for two measures (about 42 s), then aged again (NAMED) |
| (round 879) `uh_heal` 0 | v9.8k's code | dir-emu `--uh-heal 0` with `--unheard 1` gives v48h's trace |

**Invariants. NEW DIR-I104 (while `unheard` is on):** a head ranks no key that answered an MPING of it before and then answered none of two measures in
a row, the second while another key answered it; it ranks again at once a key heard (an answer, or a newer card of it); it
never ages a key that never answered it, nor any key while no other key answers it. **(round 827, 1b)** An answer to any MPING of the key's last measure, however late, hears it. **(round 879, with `uh_heal` 3)** It ranks again at once a key of which it holds an ALIVE the key signed after its first silent measure began; and an answer of a key whose last measure was silent, or of an unheard key, has every other unheard key whose last measure ended 30 s or more before measured again within the measures' own pace, at most once in 30 s each. **(round 893, with `uh_never`)** It ages a key it never heard as any key (two silent measures in a row, the second while another key answered), never while no other key answers it, and ranks it again at once when heard.

**Tests.** mt-node's selftest NEW UH, in the VW line (a head in its own mode measuring a, b and c, which answer, and d, which
never does: (A) b silent from its next measure: measured again 30 s after, with a control measure of another key: out of P,
`unheard_out` 1, d never out; (B) a newer card of b: back in P, `reheard` 1; (C) nobody answers (the head's own way out): nobody
out, the doubts counted; (D) `unheard` false: b stays in P; (E), round 819: a head given three sources whose cards nothing else names keeps them at two prunes and lets an unnamed card go). UH's (F), round 821: the default is off. UH's NEW (G), round 827: b answering every MPING 15 s late (a burst after its measure's end) is never aged with `uh_late` and its late answers are counted, and ages with it false; dir-emu v48f's `--dir-selftest` runs UH, mt-node's own run of (G) from v9.8k (round 874, the selftest's VW line); dir-emu v48f (`uh_late` on by default, acting only with `--unheard 1`; `--uh-late 0` v48e's world): D-06 and P44 at seeds 1-3 with `--unheard 1` against decision 266's mark (D-06's three-seed mean at least v47's 302.7, P44's gone ranked lower), the NEW measure `uh_late`. dir-emu v48c (off by default, which must give v47's trace; `--unheard 1` the rule; P44's and D-06's NEW measures `unheard_out`,
`reheard`, `unheard_doubt`): P44 at seeds 1-3 (after_why_gone_ranked stays 0, no check lost), D-06 at seed 1; NEW case LS1
owed (tests owed 298: members leaving in silence, none holding their tickets: no head's P holds a gone member 11 minutes after).
**(round 879)** UH's NEW (H): a and b and c answer, e enters P later (its measures apart); b and c aged, then answering again; e
silent at one measure and answering the next brings b and c back within seconds (rule 8), not at their own 540 s; then b aged
again is not brought back by an ALIVE signed before its silence began and is by one signed after (rule 5b); with `uh_heal` 0
neither. dir-emu v48i (the headers with tools\mt-link\patches\r879-view.py and r879-proto.py, in a copy build only; `uh_heal`
3 by default, acting only with `--unheard 1`; `--uh-heal 0` v48h's world; P44's and D-06's NEW measures `uh_alive`,
`uh_return`, `uh_again`): P44 at seeds 1-3 with `--unheard 1` and `--uh-log` against decision 266 (4)'s marks, seed 1 with
`--uh-heal 0` (round 827's P1 trace), D-06 at seeds 1-3 with `--unheard 1` (no key is silent there since 1b: the flag-off
traces). **Where 5b and 8 are (3 Dec 2026):** dir-emu v48i only; mt-node gets them only with a version the manager decides
(decision 269's way); 5c.15 itself stays off by default (decision 266).
**(round 893)** UH's NEW (I): with `uh_never` a key d that never answered leaves P after two silent measures while a control
answers (`n_uh_never` 1, its state unheard), comes back at its first answer (rule 5), and a key f new while nobody answers is
not aged (rule 3, the doubt counted); with `uh_never` false d stays in P and gets no state. dir-emu v48l (r893-view.py and
NEW tools\mt-link\patches\r893-emu.py, a copy build; `--uh-never 1`, acting only with `--unheard 1`; NEW measure
`uh_never`; `--gone-log`'s NEW `head_uh=`, a test read of the head's 5c.15 state of the gone member), all in decision 273's
reference world: P44 at seeds 1-3 and D-06 at seeds 1-3 with `--unheard 1 --uh-never 1` against round 891's references
(5c.15 off) and round 892's runs (5c.15 on without 1c), decision 266 (4)'s marks; P44 seed 1 with no flag and with
`--unheard 1` alone (round 891's K1 and round 892's U1 to the trace).
**As run (round 879, 3 Dec 2026, results\r870-r879\r879; measured, not adopted):**
- D-06 with `--unheard 1`: the flag-off traces at seeds 1-3 (301, 302, 305; the mean 302.7).
- P44 with `--unheard 1`, rules 5b and 8 on, against round 827 (v48f, the same rule without them):
  - split right 19, 22, 7 (unchanged);
  - joined right 49, 39, 39 (was 47, 38, 31; with 5c.15 off: 46, 44, 49);
  - unranked after the join 1, 2, 1 (was 1, 2, 9).
- Rule 5b never fired (`uh_alive` 0 at every seed). A head holds an ALIVE a key signed only when a source pushes one, and a
  source pushes only a refuting ALIVE. A key across the cut that nobody on the head's side accused never refutes, so no
  newer ALIVE reaches the head.
- Gone ranked over both phases was 27, against 22 in round 827 and 23 with the rule off. The rise is all at seed 3 after the
  join: 10 checks against 5, crashed members that a source still lists.
- So decision 266 (4)'s second mark is not met, and 5c.15 stays off. The extra gone-ranked checks are read in round 890
  before any change to 5b or 8.

### 5c.16 A head's sources list past the keys it cannot hear (open item (bd), tests owed 291; designed in the mt-node lane's round 894, 3 Dec 2026, from rounds 824 and 890's reads; specified before its code; off by default, acting only with 5c.15 on; measured, not adopted (decision 282))
*The gap (rounds 824 and 890).* In a cut a source lists to a head, by XOR to the head's target, members across the cut: nothing
on its side accuses them (open item (bd)), and it holds them ALIVE (45-74 % in round 890's P44 lines), SUSPECT (14-36 %) or
with no record (8-19 %). Each one listed is a place in its 16 that the head cannot use, and the member it displaces (round
824: 193 of 283 split absences at P44 seed 1) is never listed to the head. 5c.15 takes the displacing key out of the head's
P, but the source still lists it, so P is smaller and the displaced member is still absent. The source cannot tell a member
across a cut from a live one by anything it holds; the head can, by its own silent measures while other keys answer (5c.15
rules 1-3, with rule 1c the keys it never heard too).

**The rule** (ViewConf's NEW `skip`, **false by default**; it acts only with `unheard` on; false: 5c.15's code, nothing sent):
1. **The head's skip set of a salt.** For each salt s it observes, S_s is the head's unheard keys (5c.15 rule 4) nearest by XOR
   to its target of that salt, 16 at most (`top_n`). It is the same for every source that serves s.
2. **NEW frame SKIP (0x3A), head to source:** the view frames' header (type, the swarm's id) | salt (1 byte, 0-2) | n (1 byte,
   0-16) | n x the key's 32 bytes (as a TOP names keys). At most 523 bytes. Sent to each source that serves s when S_s changes
   (checked at each of the head's ticks) **once that source has sent the head a TOP of s since the head took it** (a heartbeat
   counts; round 898, decision 276 (1): the TOP shows the OBSERVE taken, so the SKIP cannot overtake it: round 895 found every
   dropped SKIP of P44 to be one that reached its source before the head's OBSERVE, or reached a source the head no longer
   held; a source keeps no state from a key it does not observe, so the wait is the head's; ViewConf's NEW `skip_wait`, true,
   false giving round 894's rule; dir-emu `--skip-wait 0`), and again with each OBSERVE renewal (5c.13) while S_s is not empty, so that a source
   that dropped and took the observer again, or lost a SKIP, has it within a minute. n = 0 clears. **The number:** 0x3A was
   NEARQ in docs\head-view-draft-5c11.md (round 362's study, marked "DRAFT, not adopted"); nothing adopted it (no NEARQ in
   this spec, mt-view.h or mt-node.cpp), so it was free, and it is SKIP's now: a later adoption of that draft takes other
   numbers. Checked against every frame number on the directory's datagrams (user 1), in the specs and in mt-node v9.8k's
   code (round 894): 5a's 0x01-0x0A, 0x10, 0x11 and 0x14; 5b's 0x20-0x25; 5c's 0x30-0x35, 0x38 and 0x39; 5.1's WHO and
   WHO_CARD, 0x36 and 0x37; 13's 0x40-0x43; the owner's 0x50-0x56 and 0x5C-0x5E (3b); the friends' 0x58 and 0x59 (10.11);
   the go-between's 0x5A and 0x5B (10.13); the push-sum's AGG 0x60 (tools\obs\mt-agg.h) and the load ask 0x61 (15.3);
   economy-protocol-spec 1.4 and 2.1's PAYMSG 0x57 and FRMSG 0x58 (open item 30 (d)'s clash, not this frame's): 0x3A is
   in none. It goes into 5c's frame table (5c, "Frames").
3. **The source** (whatever its own `skip`: the switch is the head's, whether to send). For each observer and salt it keeps
   the last SKIP's keys (with the observer: dropped when the observer is dropped or unobserves). Its TOPs of that salt to that
   observer take them as `last` (03.9's order, not an exclusion): the 16 listed are the nearest it may list that are not
   skipped, and skipped keys come after them only when fewer than 16 others remain. A SKIP marks that salt dirty (a new TOP
   within `top_gap_s`). A SKIP from a key that is not its observer, of a salt the observer did not ask, with n over 16, or
   whose body (after the header) is not 2 + 32n bytes, is dropped and counted (`skip_bad`).
4. **The head keeps a skipped key (5c.15 rule 6 widened).** A key in some S_s stays in the head's ranked-all set (its 5c.15
   state, its measure every 540 s and rule 8's at a heal, its card kept by the prune) though no list names it any more, and
   stays out of P as any unheard key; it leaves S_s when heard (5c.15 rules 5, 5b, 8: back in P, a SKIP sent, the source lists it
   again at its next TOP if it is still among its nearest) or when its card is no longer held fresh (forgotten, rule 6). So a
   skipped member gone for good is kept at most its card's life (an hour), 48 keys at most.
5. **The hiding count (G.5 (f)).** A key of S_s out of a full TOP of salt s is rightly out (as 5c.2's key marked last): never a
   miss.
6. **Counted:** the Observer's NEW `n_skip_sent` (SKIP frames) and `skip_now` (the keys in its S_s now); the server's NEW
   `n_skip_in` (SKIPs taken) and `n_skip_bad`; dir-emu's measures `skip_sent`, `skip_in`, `skip_bad`.

*Its time.* A member across a fresh cut is aged by each head that heard it within about 10 minutes (its next measure up to 540 s
away, then 12 s, 30 s, 12 s; 5c.15) and one that head never heard within about a minute of its first measure (rule 1c); the
source's next TOP lists the next member within a second of the SKIP. At the heal, the first answer of an aged key has every
other measured again at once (5c.15 rule 8): back in P, out of S_s, listed again within a second.

**What it does not do (named).** The source still lists the skipped key to every other observer: each head's skip is its own
(DIR-I1). A source that ignores SKIP (an old node: 0x3A is in no frame range of mt-node v9.8k and earlier, so the frame is
dropped as unknown; or a liar) lists as before, and the head's skip there is a wish nobody grants. It does not tell the source
anything of the member: the source's records are untouched (5a's rules are the members').

**Failure cases.**

| Case | What happens |
|---|---|
| a cut: members across it listed to a head | each aged by the head (5c.15, 1c), then skipped: the source lists the next ones |
| the cut heals | rule 8 measures every aged key at once; each heard leaves S_s, the source lists it again |
| the head's own way out broken | nothing aged (5c.15 rule 3), nothing skipped |
| a member alive that this head alone cannot reach | aged (1c) and skipped at this head only; back at its first answer (named: out of this head's lists while that lasts) |
| a SKIP lost | sent again at the next change or OBSERVE renewal (at most a minute) |
| a source taken whose OBSERVE is not yet in (a session still opening) | no SKIP until its first TOP of that salt (round 898); that TOP lists without the head's skip, the next one (within `top_gap_s` of the SKIP) with it |
| a source drawn anew | its first OBSERVE; the SKIP of each salt at the first tick after its first TOP of that salt (round 898) |
| a source that never answers a TOP | no SKIP to it; replaced by 5c's rules as before |
| a source that dropped the head (no renewal for `obs_drop_s`: across a cut) | the renewal's OBSERVE takes it again; the SKIP sent in the same tick may reach it first and is dropped (rule 3), then sent again at the next change or renewal. This race is named and left: none occurred in round 898's runs; round 899 is kept to gate it by the same wait if one is seen |
| the hour's new targets | S_s recomputed for the new target: a SKIP with the change |
| more than 16 unheard keys near one target | the 16 nearest skipped; the farther ones are listed only past 16 others anyway |
| a liar head skipping keys it hears | only its own TOPs change: it reaches at most the 32 nearest of a salt, in its own P (a head can always ignore keys) |
| a liar source ignoring SKIPs | as an old node |
| a SKIP from a key that is not the observer, or malformed | dropped, `skip_bad` counted |
| `skip` false (the default), or `unheard` false | 5c.15's code, no frame sent: dir-emu with no `--skip` gives its earlier trace |

**Invariants. NEW DIR-I105 (while `skip` and `unheard` are on):** a head's S_s holds only keys it holds unheard, at most 16 a
salt, the nearest to its target of s; a key heard leaves S_s at once and a SKIP without it goes at the next second; a source
never lists to an observer, in a TOP of salt s, a key of that observer's last SKIP of s while fewer than 16 other keys it may
list lie nearer the target; a skipped key out of a full TOP is never counted as hidden; (round 898, with `skip_wait`) a head
sends a SKIP of salt s only to a source from which it took a TOP of s since it took that source.

**Tests.** mt-view's selftest NEW SK: (A) a source serving salt 0 to a head lists the 16 nearest of 20; the head's SKIP of the
2 nearest makes the next TOP list keys 3-18; (B) a SKIP with n = 0 restores the first list; (C) a malformed SKIP, and one from
a key that is not the observer, are dropped and counted; (D) the head: two keys of its P aged (5c.15) appear in S_0 and go in
a SKIP; one heard again leaves S_0 and a SKIP without it goes; (E) a skipped key kept in ranked-all though no list names it,
measured, and forgotten when its card is no longer held; (F) a head with `skip` false whose source was sent a SKIP by another
hand counts that source hiding (the test's own control, its share 5 %), and a head with `skip` true, whose second source is an
old node still listing the skipped keys, never does; (G) `skip` false at the head: no SKIP sent (a source honours a SKIP
whatever its own `skip`: the switch is the head's, whether to send). The code: NEW tools\mt-link\patches\r894-view.py
(mt-view.h on r893-view.py's), r894-proto.py (dir-proto.h: a SKIP to the member's server) and r894-emu.py (dir-emu v48l to
v48m: `--skip 1`, acting only with `--unheard 1`; NEW measures `skip_sent`, `skip_in`, `skip_bad`; the selftest line SK;
`--top-trace`'s walk takes the head's skip of each salt as the source does, a test read). The runs, in decision 273's
reference world: P44 at seeds 1-3 with `--unheard 1 --uh-never 1 --skip 1` against round 891's references and round 893's runs
(split right up; displaced lines in `--top-trace` fewer; joined right not lower); D-06 at seeds 1-3 with the same flags (no
cut: decision 266 (4)'s first mark); P44 seed 1 with no flag (round 891's K1 to the trace). **Where 5c.16 is (3 Dec 2026):**
dir-emu v48m only (rule 2's wait for the first TOP: round 898, dir-emu v48q, decision 276 (1); the selftest SK's NEW (H), the wait's
rule as a table, and the measure `skip_wait`, the head's ticks at which a due SKIP waited); mt-node gets it only with a version the manager decides (decision 269's way: its frame routing to be checked
then); off by default, and acting only with 5c.15 (off by default, decision 266). **Measured (round 898, 3 Dec): the wait is half
met.** No SKIP dropped at P44 seeds 1-3 (round 894: 35, 58 and 68). Split right 39, 36 and 46 against round 894's 46, 47 and 37:
lower at two seeds. A read of the checks lost at seeds 1 and 2 is owed before the wait is kept. **Read (round 903, 3 Dec): the
path.** No member behind a lost or a won check at any seed was ever in the head's skip sets or skipped for it by a source; the
wait loses no check by its own working. Kept, and judged with the whole choice in round 904 (see 5c.17's Where).
**5c.16 with rule 2's wait: measured, not adopted (decision 282, 3 Dec).** With 5c.15 (rule 1c with it), 5c.16 (the wait with
it) and 5c.17 together, round 904 measured at P44, seeds 1-6, split right 291 against 110 and gone ranked 19 against 33
(joined right 290 against 291). Their D-06 cost: a mean of 300.33 against 303.00 (1802 against 1818); without 5c.17 (round
905), 1815 against 1818 (seed 6: rule 1c). Round 906 read the loss: of the head-minutes lost, 14 of 15 and 15 of 17 are
members no source of the head lists (G.27 (cb)), not a rule of this choice at work. Off; judged again only after (cb) is read
and, if it is a gap, mended, against fresh references with the mend in both worlds, by decision 275 (2)'s four marks. The
patches stay files
(tools\mt-link\patches\r894-view.py, r894-proto.py, r894-emu.py, r895-view.py, r895-emu.py, r898-view.py and r898-emu.py),
never applied to the tree.

### 5c.17 A ranked key that a source leaves out while another lists it is measured at once (open item G.27 (ca), tests owed 299, decision 275 (3); designed in the mt-node lane's round 896, 3 Dec 2026, from rounds 893-895's reads; specified before its code; off by default, acting only with 5c.15 on; measured, not adopted (decision 282))
*The gap (rounds 893-895).* With 5c.15 on (with rule 1c and 5c.16), P44's gone-ranked checks in the split are members gone on
the head's own side that the head heard before and has not yet measured silent twice: a crash or a goodbye whose record reached
some of the head's sources and not the others. Round 894's seed 2: member 590 crashed at about 299 s; from about 390 s some
of head 804's sources held it DEAD and kept it out of their TOPs while another, holding it ALIVE or with no record, listed it, up
to 271 s after the crash; member 401 said goodbye at about 301 s; two of head 805's three sources held it LEFT and the third, holding
it ALIVE, listed it for at least 209 s. Both heads' own records of them stayed ALIVE. 5c.15 measures a key at most every 540 s, so such a
member stays in the head's P up to about 10 minutes after it went (its next measure, then 12 s, 30 s, 12 s). The record the head
lacks is at a source, which leaves the member out of its TOP. Nothing tells the head why (a head never asks whether a member
lives), but the head sees the omission: the hiding count (5c.2) already reads, for each source, the keys it leaves out of a TOP
that reaches past them while another source lists them.

**The rule** (ViewConf's NEW `doubt`, **false by default**; it acts only with `unheard` on, since without 5c.15 a measure ages
nothing; `doubt_s` 60, `doubt_again_s` 120, `doubt_a_min` 16; false: 5c.16's code):
1. **The doubt.** At each hiding count (every `hide_every_s`, 10 s; none in an hour's first `hide_quiet_s`), each key counted
   as missed by a source X is **doubted**. That is 5c.2's miss, unchanged: X's TOP of a salt it serves leaves the key out
   although the key lies nearer that salt's target than the TOP's last key (or the TOP is short); the head has held its card
   `hide_age_s` (60 s) or more, with room; no network or young cap excuses it; the head does not mark it last in a full TOP
   nor skip it (5c.16 (5)); another source of the head lists it.
2. **Measured at once.** A doubted key in P (not unheard), not being measured, whose last measure ended `doubt_s` (60 s) or
   more before, is measured at once, as 5c.15 rule 8 measures (its next measure does not wait for its 540 s). At most once in
   `doubt_again_s` (120 s) a key, and at most `doubt_a_min` (16) such measures in a minute. A key never measured is measured at
   once already, and a key silent once is measured 30 s later already (5c.15 rule 2): the doubt changes neither.
3. **Only the measure moves.** The measure is an ordinary one. An answer refreshes the trip and nothing else. A silent measure
   goes on by 5c.15's own rules: rule 2's second measure 30 s later with rule 3's control, rule 4 at the second silence while
   another key answered, rules 5, 5b and 8 to come back. The doubt never takes a key out of P by itself, counts no strike
   beyond 5c.2's, and is told to nobody.
4. **Forgotten with the key** (5c.15 rule 6): a key dropped with its measure loses its doubt time.
5. **Counted:** the Observer's NEW `n_doubt` (the measures so asked); dir-emu's measure `doubt`; a test read `doubt_at(k)`
   (dir-emu's `--gone-log`, `head_doubt=`).

*Why the omission, and not the source's record.* Besides the card and its events, a source's TOP is all a head takes from it
about a member. An UPDATE of a death goes only to the observers whose last TOP from that source holds the key, and at round
894's seed-2 lines the heads' own records of 590 and 401 stayed ALIVE while some of their sources held them DEAD or LEFT. An
omission is weak evidence (a source lacking a card, a newer card in flight, a liar), so it only moves the head's own measure
forward; what ages a key stays the head's own two silent measures (DIR-I104). *Considered, not built:* (a) a SUSPECT taken from
a source's UPDATE as a doubt: the four gone-ranked lines of round 894 where the head held the member SUSPECT (seeds 1-3) were
each that member's only check, its DEAD taking the card out before the next, and a measure started at the SUSPECT ends after
the check it could save (12 s, 30 s, 12 s); (b) a shorter measure pace for every key: a cost on every member for the few that
leave this way; (c) a doubted key aged at one silent measure: it undoes 1b's lesson (a session still opening makes a first
measure silent: rounds 824-827).

*Its time.* A member gone whose death or goodbye reached one of the head's sources, which serves a salt where the member lies
within its 16, is doubted within 10 s of that source's next TOP, measured at once (12 s silent) and again 30 s later (12 s):
out of the head's P about a minute after the omission, instead of up to 10 minutes after it went.

**What it does not do (named).** A member gone that every source of the head still holds ALIVE and lists, or that no source of
the head leaves out where it could list it, is not doubted: 5c.15's own pace (the members nobody on their side accuses are
5a's gap, open item G.27 (by)). The first check after a member went is not saved (a check a minute; the doubt's own minute).
A head in its own mode (5c.9: no sources) never doubts.

**Failure cases.**

| Case | What happens |
|---|---|
| a member gone in silence on the head's side; its DEAD at one source of the head serving a salt where it lies within the 16; another source still listing it | doubted at the next hiding count, measured at once, out of P about a minute later (5c.15 rules 2-4) |
| a goodbye whose LEAVE reached some of the head's sources and not the one that lists it | the same |
| a member gone that every source of the head lists, or that none leaves out within its 16 | not doubted: 5c.15's own pace (named; G.27 (by)) |
| a live member one source lacks (its card not there yet, a newer card in flight, no room in that source's copy) | doubted, measured, answers: nothing changes; again at most every 120 s while the omission lasts (named: 4 MPINGs a key in 120 s) |
| a live member whose session is still opening (a relay: 1-20 s) | the measure may end silent; its late answers hear it (1b), its second measure 30 s later answers: never aged |
| a liar source leaving out live keys | each doubted at most once in 120 s, at most 16 doubt measures a minute; the hiding count replaces the source after its strikes, as before (5c.2) |
| the head's own way out broken | the doubt measures are silent and no control answers: nothing aged (5c.15 rule 3), the doubts counted |
| a key out of a TOP by the network or young cap, marked last in a full TOP, or in the head's own skip | not a miss (5c.2, 5c.16 (5)): not doubted |
| a key the head has held under 60 s | not a miss: measured at once anyway as a new key |
| an hour's first 2 minutes | no hiding count: no doubt |
| a key measured in the last 60 s, or silent once (its second measure 30 s after) | not measured again by the doubt |
| a key unheard (5c.15 rule 4) | not doubted (out of P; its measures are 5c.15's, rule 8 at a heal) |
| `doubt` false (the default), or `unheard` false | 5c.16's code: dir-emu with no `--doubt` gives its earlier trace |

**Invariants. NEW DIR-I106 (while `doubt` and `unheard` are on; measured, not adopted, decision 282):** a key of P that the head counts as missed by a source while
another source lists it, whose last measure ended 60 s or more before and that was not doubted in the last 120 s, is measured
from the hiding count that sees it (within the measures' own caps, `meas_at_once` and `meas_new_a_s`, and 16 doubts a minute);
no key is measured by the doubt twice within 120 s; the doubt takes no key out of P by itself: only 5c.15's rules age a key.

**Tests.** mt-view's selftest NEW DB (doubt_selftest): a head with three sources (sa: salts 0 and 1, sb: 1 and 2, sc: 2 and 0),
20 keys, each answering and measured once; at 100 s sc stops listing a and b, the two keys nearest salt 0's target (as a source
that took their DEAD), while sa still lists them, and a stops answering. (A) With `doubt`, a is measured at once (not at its
540 s), again 30 s later with a control, and aged. (B) b, answering, is measured once, kept in P, not measured again by the doubt
within 120 s, and measured again after that while sc still leaves it out; `n_doubt` 2, then 3. (C) `doubt` false: neither is
measured before its 540 s, and a stays in P. (D) `unheard` false: no doubt measure. The code: NEW
tools\mt-link\patches\r896-view.py (mt-view.h on r895-view.py's) and r896-emu.py (dir-emu v48n to v48o: `--doubt 1`, acting
only with `--unheard 1`; the measure `doubt`; `--gone-log`'s `head_doubt=`; the selftest line DB). The runs, in decision 273's
reference world, judged by decision 275 (2)'s marks registered before them: P44 at seeds 1-3 and D-06 at seeds 1-3 with
`--unheard 1 --uh-never 1 --skip 1 --doubt 1` against round 891's references (K1-K3, J1-J3); P44 seed 1 with no flag (K1 to the
trace) and with round 894's flags without `--doubt` (round 894's W1 to the trace). **Where 5c.17 is (3 Dec 2026):** dir-emu
v48o only; mt-node gets it only with a version the manager decides (decision 269's way); off by default, and acting only with
5c.15 (off by default, decision 266). **Measured with the whole choice (round 904, 3 Dec; 5c.15 with rule 1c, 5c.16 with
the wait, 5c.17; seeds 1-6 against K and J): the choice does not pass.** P44 meets three marks: split right 291 against 110,
joined right 290 against 291 (largest fall 2), gone ranked 19 against 33. D-06 fails m1: a mean of 300.33 against 303.00
(seeds 4 and 6: 295 and 288 against 302 and 303). Without 5c.17, D-06 at seeds 1-3 is J's own trace (rounds 894 and 898),
so the loss is likely this rule's; seeds 4-6 without it were not run. Stays off; the next step is the manager's.
**Read (rounds 905 and 906, 3 Dec): measured, not adopted (decision 282).** With 5c.15 (rule 1c with it), 5c.16 (the wait
with it) and 5c.17 together, round 904 measured at P44, seeds 1-6, split right 291 against 110 and gone ranked 19 against 33
(joined right 290 against 291). Their D-06 cost: a mean of 300.33 against 303.00 (1802 against 1818); without 5c.17 (round
905), 1815 against 1818 (seed 6: rule 1c). Round 906 read the loss: of the head-minutes lost, 14 of 15 and 15 of 17 are
members no source of the head lists (G.27 (cb)), not a rule of this choice at work. Off; judged again only after (cb) is read
and, if it is a gap, mended, against fresh references with the mend in both worlds, by decision 275 (2)'s four marks. The
doubted members of the lost
head-minutes answered their measure at once and were lost later, unlisted: the doubt is a witness there, not the cause, and no
mend of this rule reaches that loss. The patches stay files (tools\mt-link\patches\r896-view.py and r896-emu.py), never
applied to the tree.

### 5c.18 The ranked set is kept a second by the head's own working only; a read keeps nothing (open item G.27 (cc), decision 282 (4); designed in the mt-node lane's round 907, 3 Dec 2026, from rounds 905 and 906; specified before its code)
*The gap (rounds 905-906).* A head keeps its ranked set P a second (the inventory's "kept a second"; 5c.4 (3)). P is computed
at the first call after the kept one lapsed (a second old by the Observer's clock, or a list changed), and every call until
then gets the kept one. Cards come and go with no list change: a card fetched for a listed key, a card no longer fresh. So
the kept P lags the cards by up to a second, and by how much depends on when it was computed: at whichever call came first.
Any caller could be first. The head's own working calls P (the draw, the measure's walk, the prune, 5c.15's control), and so do
callers that only read: mt-node's head view copied out every 0.5 s (dir_core_sync), its status line's `ranked=` for a block it
does not hold (DirNode::stat, through `status` and `dir status`), the availability block, and the emulator's checks and test
reads. A read that computed P fixed it for the head's own working in the next second. In round 905, a test read of P each
second moved all four traces it read. What a head did depended on what was read of it and when: in mt-node, on how often its
status was asked and on its host loop's pace. Neither the inventory nor 5c.4 named that.
**The rules.**
1. **Kept by the working only.** The kept set (P, the lists' version it was computed at, and its time) is computed and kept
   only by the head's own working: the draw's ranked members (5c.1), the measure's walk (03.3), the prune's keep (5c.4) and
   5c.15's control (rule 3). It is computed at the first of these after the kept one lapsed.
2. **Read without keeping.** Every other caller reads P. While the kept set is valid it gets the kept set; otherwise it gets
   P computed at that moment from the present lists and cards, which is not kept. A read changes nothing of the head: not
   the kept set, its version or its time.
3. **Valid.** The kept set is valid while the lists' version is the one it was computed at, and its age by the Observer's
   clock is at least 0 and under 1 s. A list's change (a TOP, a source replaced, a source's DEAD or LEAVE, a stop, own mode on
   or off) clears it at once, as before.
4. **Own mode (5c.9) keeps nothing.** Its P is the host's set with the cards held fresh, computed at each call, as before.
5. **What P is does not change:** every key of a TOP list the head holds (a replaced source's until it is replaced, 5c.4)
   whose card it holds fresh; ranked() leaves out the unheard keys (5c.15).
**States.** *None* (no P kept); *kept* (computed at t_k, the lists' version v_k); *lapsed* (age 1 s or more, or under 0, or the
version moved: as none). The working's call while none or lapsed: kept at (t_now, v). A list's change: lapsed. The clock:
lapsed at t_k + 1. A read: no change.
**Messages.** None: the keeping is inside one head.
**Failure cases.**

| Case | Seen | What happens |
|---|---|---|
| a card of a listed key fetched within the kept second | the card held, no list change | in the working's P from its next computation, at most 1 s later; a read sees it at once if the kept set lapsed, else at most 1 s later; the prune keeps it whatever (5c.4's rule) |
| a ranked key's card no longer fresh within the kept second | held fresh no more, no list change | out of the working's P at its next computation, at most 1 s later; the same for a read |
| a list changes | the version moves | the kept set cleared at once; the next call computes |
| a read while the kept set is valid | none | the kept set returned; nothing changes |
| a read after the kept set lapsed, before the working's next computation | none | P computed then, returned, not kept: the working's next computation is the one it would have been without the read |
| reads often (a status every 0.1 s, the head view copied every 0.5 s, a test's poll each second) | none | nothing of the head changes (DIR-I108 (2)) |
| the Observer's clock goes back (a host whose time steps) | an age under 0 | lapsed: computed again. mt-node's clock is monotonic (steady_clock); named for any host |
| an Observer copied (the emulator's `--uh-log` polls a copy) | none | the copy's kept set is the copy's |
| own mode | none | computed at each call (rule 4) |

**Invariants. NEW DIR-I108:** (1) P as any caller reads it equals P computed from the head's present lists (kept lists
included) and the cards it held fresh at one moment of the Observer's clock at most 1 s before its present. (2) No call
outside the head's own working (rule 1) changes the kept set, its version or its time: a head's frames, measures, draws and
prunes are the same whatever is read of it, and whenever.
**The price (named).** A read while the kept set has lapsed computes P and throws it away. That is a union of at most three
sources' lists of three salts each, 16 keys a list, plus the kept lists, each card looked up: a few hundred lookups a read, a
status line's or a check's cost, not the head's. In mt-node the course changes once: its head view (every 0.5 s) and its
status no longer keep P, so a head's working sees P as the emulator's heads see it.
**Why not the other ways.** (a) No keeping at all (P computed at every call): exact at every call, but every working call pays
for it, and P never lags the cards, so every run's course moves. (b) A version step at every change of a listed key's card:
exact too, but a card stops being fresh by the clock with no event, so the head would have to keep each listed card's end; it
moves every course too. (c) Chosen: the keeping as it was for the head's working, the reads apart. It is the smallest change
that makes a read free. A run whose only calls of P are the working's keeps its course; whether the emulator's runs keep
their traces (its checks read P) is measured in round 907.
**Selftest.** NEW RK (dir-emu's `--dir-selftest`, mt-node's VW line): a head with three sources and their lists, sparse ticks,
cards that come and go with no list change, the same events run three ways. (A) A read every 0.05 s and at every event:
the frames sent, the cards dropped and every P read the same as with no read. (B) Every P read equals P from the lists and
the cards held at some moment of the last second. (C) A new list read at once. (D) One call through the working's own path
at a moment the kept set had lapsed changes a later read: the test can fail.
**Where 5c.18 is (3 Dec 2026):** tools\mt-link\patches\r907-view.py (mt-view.h), r907-emu.py (dir-emu v49a, `--rank-read 1`:
an extra reader of every head each second) and r907-node.py (mt-node v9.8l); on the tree only after round 907's proof (the
tree's dir-emu before and after, P44 and D-06 at seeds 1-6, one trace each, and the same with `--rank-read 1`). mt-node gets
it as v9.8l; the whole emulation list runs once at the end (decision 216).

### 5c.19 A head recovers its sources faster: a replaced slot's lists kept, every silent slot redrawn at once, a draw that passes over what it cannot reach (decision 285 (B); designed in the mt-node lane's round 920, 3 Dec 2026, from rounds 908, 908b and 909; specified before its code; every rule off by default until the manager's decision on its measure)
*The gaps (rounds 908 and 908b: dir-emu v49a with their read patches; D-06 seeds 4 and 6, P44 seed 3).*
(1) **A slot whose source is off or across the cut gives nothing until 30 s of silence** (5c's D-04 rule). P44 seed 3 at
330 s: head n804's three slots were across the cut or off, and it listed nothing of its own side (45 misses); head n809 had
two of its three slots on devices off. Round 908b's truth-out (85 of 85) is this same wait, seen on one slot.
(2) **A new slot gives nothing until its first OBSERVE arrives**, 1-20 s for a new relayed session, while 5c.4 drops the
replaced source's list at once when the salt's other source answers. Round 908b's untold: 88 of 88 rows were a slot drawn
1.0-16.0 s before the check whose first OBSERVE had not arrived.
(3) **A redraw may take a node the head cannot reach.** P44 seed 3 at 386.9 s: head n804 drew n345, across the cut.
Round 909's lone members are not this section's: a member alone from its start is decision 273's world (decision 286 (1)).

**The rules.** Each rule has its own switch in ViewConf (`rb1`, `rb2`, `rb3`), each false by default: the head then does
what v49a's does, frame for frame. dir-emu's `--recover 1` sets all three (`--recover-parts`, a subset, is a diagnosis only).

**B1. A replaced slot's lists are kept until its new source answers.**
1. When slot i's source leaves for its silence (5c's 30 s, or B2), its DEAD or LEAVE, the 10-minute turn, a refusal
   (5c.12), or a repick over a late answer (5c.4, 5c.5), each list of salt s it held becomes the slot's **kept list** of s,
   whether or not the salt's other source answers. The leave's time is kept with it.
2. A kept list of slot i and salt s ends at the first of: (a) a TOP of salt s with its list (n >= 1) from slot i's present
   source; (b) `keep_s` (30 s) after its leave, provided a present source then holds a list of salt s. While no present
   source holds a list of salt s, it stays until one does (5c.4's rule and D-04: no card lapses early).
3. A source that leaves for hiding (5c's three strikes, D-05) or for giving no card it listed (5c.8) is not kept by B1: its
   lists are kept by 5c.4's rule as before, only for a salt no other source answers, until a TOP of that salt. A liar's list
   is never kept longer than it is today.
4. A slot that leaves again before its new source answered keeps its kept lists, each with its first leave's time (the
   source that never answered held no list).
5. A kept list counts as 5c.4's do: in P (its keys whose cards are held fresh) and in the prune's keep, never in the hiding
   count (which reads the present sources' lists only). A kept list's end is a list's change (5c.18 rule 3).

**B2. Every slot silent while the head hears the network: all redrawn at once.**
1. **A slot's state.** *Empty*: no source (a draw running, paced by 5c.12, or none found). *Pending*: a source taken at
   `t_take`, its first OBSERVE sent, no TOP yet. *Fresh*: its last TOP (a list, a heartbeat or a refusal) came within
   `miss_s` (12 s: 5c's 10-s heartbeat and 2 s). *Missed*: answered once and silent over `miss_s`, or pending for `first_s`
   (22 s: a relayed session's opening, at most 20 s, and 2 s). The slots' **last word** is the newest of their last TOPs
   (`t_take` for a pending slot).
2. **Heard.** Every authenticated datagram the head's device takes from a key that is not one of its present slots' keys is
   heard: any frame of any layer (an MPONG of its measure, a SAMPLE_REPLY, a GRAFT's card, its own swarm's PING when the
   device is a member somewhere). A slot's own frames (its TOPs, its UPDATEs, its cards) are its word, never heard. The
   **hearing run** starts at a datagram heard more than
   `hear_gap_s` (6 s) after the one before it, and goes on while each next one comes within `hear_gap_s`.
3. **The control.** While every non-empty slot is missed and nothing was heard for `ctl_every_s` (4 s), the head sends a
   control MPING (5c's frame, a fresh 8-byte nonce) to `ctl_n` (2) keys: keys of its ranked set and of its entries that are
   not its slots, the most recently heard first, then P's order; at most one such round every `ctl_every_s`. Its MPONG is
   heard (point 2) and nothing else: no trip is taken from it, no measure, not 5c.15's control.
4. **The redraw.** At a tick where every non-empty slot is missed (one at least), no draw runs, own mode (5c.9) is off, the
   last B2 was `b2_gap_s` (30 s) ago or more, and the hearing run is on and has lasted `miss_s` past the later of its own
   start and the slots' last word, the head empties every non-empty slot at once: each slot's lists kept (B1), its key
   marked unanswered (B3), its source sent UNOBSERVE, the slot's spares dropped. Then one full draw (5c's, its targets new)
   starts, as at the head's start. A slot paced by 5c.12 stays paced.
5. **What B2 leaves as it was.** One slot silent while another answers: 5c's 30-s rule alone. The head heard nobody, or its
   hearing run is shorter than `miss_s`: no B2, and 5c's 30-s rule stands (a head cut off itself, or whose control keys are
   all gone, replaces nothing faster than today).

**B3. A draw passes over what the head holds gone and what did not answer it.**
1. **Unanswered.** A key is marked unanswered when a slot of it missed its first answer (pending for `first_s`: 5c.13 as
   amended) or when its slot was emptied for its silence (5c's 30 s, or B2). The mark ends at anything heard from that key
   (B2 point 2), or `unans_s` (300 s) after it was set. At most 256 marks are kept (the oldest dropped first).
2. **Passed over.** Wherever a slot takes a source (a draw's pick, the cache's source, a spare at a replacement, a repick
   over a late answer), it passes over a candidate the head's member table holds SUSPECT, DEAD or LEFT (the events of 5c's
   UPDATE: its sources' pushes for their TOPs' keys) and a candidate marked unanswered. The rest keep their order (the
   nearest to the target first, then 5c's network rule).
3. **Never empty because of B3.** When B3 would pass over every candidate of the target and every spare, the slot takes
   what 5c takes without B3, and that is counted (`n_b3_all`). B3 never leaves empty a slot the rule without it fills
   (decision 96: a check degrades, never blocks).
4. **Not passed over:** a key the head's table holds no state of, which is most draw candidates (the head's table knows only
   its sources' TOP keys; passing over them would empty every first draw and leave the draws to the keys its sources chose
   to list); a key that refused (5c.12's hint paces it, as before).

**States.**

| Of | States | Moves |
|---|---|---|
| a slot | empty, pending, fresh, missed | empty -> pending: a source taken, its OBSERVE sent. pending -> fresh: its first TOP or refusal. pending -> missed: `first_s` with no answer (its key unanswered, B3). fresh -> missed: `miss_s` with no TOP. missed -> fresh: a TOP. any -> empty: its source leaves (30 s, B2, DEAD or LEAVE, the turn, a refusal, hiding, 5c.8, a repick), its lists kept by B1 or by 5c.4 |
| a kept list (B1) | kept, ended | kept at the leave. Ended by its slot's new source's TOP of that salt; or at `keep_s` while a present source holds that salt's list; or, past `keep_s`, when a present source holds that salt's list again |
| the head (B2) | quiet, all missed, redraw | quiet -> all missed: every non-empty slot missed. all missed: control MPINGs while nothing is heard for `ctl_every_s`. all missed -> redraw: the hearing run on for `miss_s` past the later of its start and the slots' last word, B2's gap over. redraw -> quiet: every slot emptied, a full draw started. all missed -> quiet: a slot fresh or pending again |
| a key (B3) | none, unanswered | none -> unanswered: its slot's first answer missed, or its slot emptied for silence. unanswered -> none: anything heard from it, or `unans_s` |

**Messages.** No new frame. B2's control is 5c's MPING (0x38, an 8-byte nonce) and its MPONG (0x39); a member answers it as
it answers any MPING (4 a key a second). At B2: UNOBSERVE (0x33) to each emptied slot's source, then the draw's SAMPLEs
(0x34) and each new source's OBSERVE (0x30), as at any draw.

**Failure cases.**

| Case | Seen | What happens |
|---|---|---|
| a head's three sources' devices go off at once | every slot missed 12 s after the last TOP; MPONGs and other datagrams still heard | B2 at about 12 s (about 24 s for a head that measures nothing then: its control's run), not 30 s; the lists kept until the new sources' TOPs or 30 s (B1) |
| a cut puts every slot across (P44's n804) | missed after 12 s; its own side heard | B2; the new draw asks its entries and ranked members (5c.1), its last slots' keys passed over (unanswered); a candidate across whose state it does not hold may still be taken: missed at 22 s, unanswered, B2 again 30 s after the last |
| the head's own line is down (a blip of any length) | its slots missed; nothing heard | no B2: its hearing run starts again at its return, and its sources beat within 10 s, before `miss_s` of hearing. 5c's 30-s rule as today, by the beats lost (**round 922**): a line down under 10 s loses a source one heartbeat at most (a gap of 20 s); over 10 s it can lose two in a row, by the source's phase (a gap of 30 s and its jitter: the 30-s rule may replace that slot at the return); over 20 s three (a gap of 40 s: replaced) |
| the head's line is down and its sources go in the same seconds | nothing heard | no B2 until its hearing run has lasted `miss_s` after its return; 5c's 30-s rule as before |
| a head that measures nothing, whose control keys are gone or across | control MPINGs unanswered | no B2 (2 MPINGs a 4 s while every slot is missed); 5c's 30-s rule |
| a new slot behind a relayed session (1-20 s to open) | pending | B1's kept lists ranked meanwhile; no B2 while it is pending (22 s): round 908b's untold |
| one slot silent, two answering | one slot missed | 5c's 30-s rule (no B2); B1 keeps its lists until its new source's TOP or 30 s |
| a source dies with its network's members (I5) | its silence | B1 keeps its lists up to 30 s past its replacement: a dead member only it listed stays ranked up to 30 s longer unless its DEAD or LEAVE comes (an UPDATE takes its card out). The price; I5 is run with `--recover 1` |
| sources that come and go (flapping) | every slot missed, again | B2 at most once in 30 s a head; each counted with its SAMPLEs, OBSERVEs and sessions |
| a source replaced for hiding, or for giving no card it listed | its strikes; its unanswered asks | not B1: its lists kept only as 5c.4 says (for a salt no other source answers); B3 does not mark it (it answered) |
| every candidate of a target passed over | B3 | 5c's choice without B3, counted (`n_b3_all`); never an empty slot |
| a lying member accuses honest candidates (SUSPECT or DEAD) | the head's table holds them so, until their refuting ALIVE comes | B3 passes over them. The bound is the swarm's own: the head takes UPDATE only from its sources, for their TOPs' keys; an accused live member refutes within seconds (5a.4, 5a.16) and sources push that ALIVE too (5c, 5c.14); an accuser flagged by three subjects is heard by nobody (5a.21); B3 never empties a target. It is the trust 5c already gives a DEAD or LEAVE of a source (its slot redrawn at once). Measured by RB5 |
| a lying source that never answers OBSERVE | pending for 22 s | unanswered for 300 s: not taken again meanwhile |
| a key marked unanswered because of the head's own blip | marked at its slot's silence | the mark ends at the first datagram from it, or after 300 s |
| the cache's kept source (C1 d) silent | missed like the others | emptied by B2 with them; drawn again as slot 1 once it answers (anything heard from it ends its mark) |
| a member table holding stale states | B3 passes over them | the swarm's events end them (a refuting ALIVE); B3 only passes over, it never empties a slot |

**Invariants.** NEW **DIR-I109** (B1, with `rb1`): every key of P is in a present source's list, or in a kept list whose
slot's source has sent no TOP of that salt since its leave and whose leave is at most `keep_s` old or whose salt no present
source holds a list of; a source that left for hiding or for giving nothing is kept only as 5c.4 says. NEW **DIR-I110** (B2,
with `rb2`): a head empties its slots by B2 only when every non-empty slot is missed, its hearing run is on and has lasted
`miss_s` past the later of its start and the slots' last word, and its last B2 is at least `b2_gap_s` old; it sends at most
`ctl_n` control MPINGs a `ctl_every_s`, only while every non-empty slot is missed, never to a slot. NEW **DIR-I111** (B3,
with `rb3`): a slot never takes a key the head holds SUSPECT, DEAD or LEFT, or marks unanswered, while the target (with the
slot's spares) has a candidate that is neither; and B3 never leaves empty a slot that the rule without it fills.
**DIR-I20 restated:** a head's sources are the nearest, among the candidates B3 does not pass over (all of them when it would
pass over every one), over every answer its draw received within 30 s of its end, to targets drawn after its entries were
known.

**The price (named).** B1: no frame; at most six kept lists of 16 ids a head (three slots, two salts), each at most 30 s
while another source answers. B2: a redraw is 5c's full draw: SAMPLEs to at most 12 keys (8 entries and 5c.1's 4 ranked
members; the emptied slots are no longer asked), the GRAFTs of the cards they name, 3 OBSERVEs and up to 3 new sessions; at
most one a head in 30 s; control MPINGs at most 2 a 4 s, only while every slot is missed. B3: no frame; two maps of at most
256 keys a head (the marks, the keys last heard). The measure reports each count (`b2`, `b2_ctl`, `b1_kept`, `b1_aged`,
`b3_skip`, `b3_all`, `unans`) and the draws, SAMPLEs, OBSERVEs and sessions opened against the baseline's.

**Why not the other ways.** (A), the check's waits named as the design's latency, is not taken (decision 285 (2)). B2 at a
missed heartbeat with no hearing run would redraw every slot after the head's own blip, at the first thing it hears again,
before its sources' next heartbeat. B2 on anything heard in the last 12 s fails the same way after a blip shorter than 12 s.
Passing over every key not held ALIVE would pass over what the head never heard of: every first draw empty, and the draws
left to the keys its sources chose to list (a lying source's lever). Marking a key unanswered by its card's age or by a
member's word would take another node's say for the head's own evidence.

**Two readings of decision 285's words, named for the manager.** (i) "The head still hears its own swarm": a head is no
member of the swarm it observes (5c), and the emulator's heads hold no block, so the rule reads "the head hears devices
other than its slots, with no gap over 6 s, for 12 s past its slots' last word". A device that is a member somewhere hears
its own swarm's PINGs, and they count (B2 point 2). The decision's purpose, that the head's own blip never triggers it,
holds (DIR-I110). In mt-node the device's host gives every datagram it takes (any block, any layer), named for the version
that carries 5c.19; dir-proto's DirNode gives its own. (ii) "Not held ALIVE" reads "held SUSPECT, DEAD or LEFT" (B3 point 4
says why a key with no state is not passed over).

**Selftest.** NEW RB (dir-emu's `--dir-selftest`; mt-node's VW line when a version carries it): a head in memory with three
sources, sparse ticks. (A) B1: a slot turned while the salt's other source answers: its list stays in P until the new
source's first TOP of that salt, then leaves; with `rb1` off it leaves at once (the test can fail). (B) B1's age: no TOP
from the new source, the other source answering: the kept list leaves at 30 s, not at 29.9 s. (C) B1 not for a source
replaced for hiding: its list leaves at once while the other source answers. (D) B2: every slot silent, an MPONG heard
every 2 s: every slot emptied 12 s past the last TOP and a full draw sent, not at 11.9 s. (E) B2 and a blip: nothing heard
for 20 s (the sources silent too), then MPONGs again: no B2 before 12 s of hearing, and a heartbeat in that time ends it;
with the hearing run off (a named test switch: anything heard in the last 12 s) a B2 fires at the return (the test can
fail). (F) The control: every slot missed, nothing heard: 2 MPINGs to keys that are not slots, again 4 s later, never to a
slot; their MPONGs start the run. (G) B2's gap: every slot missed again within 30 s of a B2: no B2. (H) B3: the nearest
candidate held LEFT, the next DEAD, the next unanswered: the slot takes the fourth; a key heard again is taken. (I) B3's
floor: every candidate passed over: the nearest taken, `n_b3_all` 1. (J) Off: with `rb1`, `rb2` and `rb3` false, the same
events give the frames of v49a's Observer byte for byte.

**Cases** (11.3; each also run with `--recover 0` as its control, so it can fail):
- **RB1** (B1): D-04's world (200 members changing a card a minute, 10 heads given their sources); from 60 s each head's
  slot 0 is turned every 60 s (a test switch: 5c's turn at once), the emulator's cone and strict classes opening its new
  sessions in 1-20 s. Pass: DIR-I109 at every tick (an oracle); no key of a kept list out of P before its slot's new
  source's first TOP of that salt or 30 s while its card is held fresh and its member online; the view right by sequence
  within 5 s in 99% of the checks. Its control counts the keys out of P in that gap (above 0 expected).
- **RB2** (B2): D-04's world; at 60 s the three sources of every head crash at once. Pass: every head empties its three
  slots at one moment, within 26 s of their last word (12 s missed, a control run's 12 s at most, a tick), and has three
  answering again by 60 + 50 s; no B2 at any other time. Its control (5c's 30-s rule, one slot at a time at 30 s) fails
  the first part.
- **RB3** (B2's guard): D-04's world; from 60 s each head's own line down for 8 s, 9 s or 20 s (the heads in turn; dir-emu's
  `--rb3-blips 8,9,20`, the default), its sources untouched. The line down is the emulator's line-down switch, a named test
  switch: the head's device runs on, every datagram to or from it lost. Under 10 s no source loses two heartbeats in a row,
  so 5c's 30-s rule cannot act; 20 s can reach it (two or three lost, by phase) and is there for the guard alone. Pass: no
  B2 at any head, in either arm (DIR-I110); every 8-s and 9-s head's three sources at 120 s are its sources at 59 s. Read
  only: the 20-s heads' sources at 120 s, against the control's. **RB3's blips amended (round 922, the manager's decision):**
  round 920's 8 s and 12 s, "shorter than the 30-s rule's reach", were wrong: any blip over 10 s can cost two heartbeats.
- **RB4** (B3): D-04's world; at 50 s 20% of the members leave with a goodbye and 10% crash; at 60 s every head's three
  sources crash. Pass: DIR-I111 at every take (an oracle of the head's table and marks at the take). Reported: the takes of
  a device offline at the take, against its control's.
- **RB5** (B3 among liars): HV1's world (600 members, 50 heads, 60 min) with 20% `liar-suspect` members in place of `hide`.
  Pass: HV1's rule (every head's best 16 hold >= 8 honest members in 99% of head-minutes). Reported: the liars' share of
  the heads' slots over the run, against its control's.
- Run again with `--recover 1`, their rules unchanged: D-02, D-04, D-05, I5, HV1, HV4, HV5, OB1.

**The measure (round 923; decision 286 (2)).** Copy builds of v49a with rounds 877-878's host cache (round 921). The baseline
is that build with `--host-cache 1`; (B) is the same with `--recover 1`; P44 and D-06 at seeds 1-6 each. Reported: the
cases' own figures; the misses by class (round 908's read: no-source, stale-far, untold, listed, nocard, truth-out), with
the first starts alone (open item (bx)) counted apart, so that (B) is neither credited nor blamed for them; and the costs
above against the baseline's.

**Where 5c.19 is (3 Dec 2026):** this text (round 920, tools\mt-link\patches\r920-spec.py); the code in round 922 as copy
patches (mt-view.h, dir-proto.h, and dir-emu on round 921's); nothing in the tree, in mt-node or on a device before the
manager's decision on round 923's measure.

**B4 (an amendment, round 945, 5 Dec 2026; open item G.52; designed, not built: behind its own switch `rb4`, false by
default).** *The gap (rounds 944b-944d, dir-emu v50b-v50c's reads; D-03 at seed 2 FAILs on every dir-emu from v37).* Head
204's slot 0 answered throughout; slots 1 and 2, the two sources of salt 2, crashed at 510 s and 534 s. B2 leaves this case
as it was by design ("one slot silent while another answers: 5c's 30-s rule alone"), so each slot was emptied after 30 s of
silence. Slot 2 then took a spare drawn minutes before whose member had been offline 336 s, and after that the source the
head had dropped for silence 11 s before (B3's mark covers this second take; nothing covers the first, since the head held
no state of that key). Salt 2 had no live source from 534 s to about 560 s: a goodbye reached that head 22.2 s late and a
crash 88.2 s late. mt-node's head runs the same mt-view.h: the gap is the devices' too.

*The rule.* 1. A slot **missed** (B2's state: answered once, silent over `miss_s`, 12 s) while another slot is **fresh** is
sent its OBSERVE again (its own salts: 5c.13's renewal frame, which a source answers at once with a TOP of each salt) at
`miss_s`, and once more `probe_gap_s` (3 s) later. Any TOP from it (a list, a heartbeat or a refusal) makes it fresh and
ends B4 for it. 2. Silent `probe_gap_s` after the second OBSERVE (18 s after its last TOP), the slot is emptied as for its
silence: its lists kept (B1 with `rb1`, else 5c.4), its key marked unanswered (B3), UNOBSERVE sent, and the slot's own draw
started (point 3). 3. At any replacement, a spare is taken only from a draw that ended within `spare_s` (60 s), and never a
key B3 passes over; otherwise the slot's own draw (two targets, 5c's). 4. Every slot missed is B2's case, never B4's: B4
needs a fresh slot, so the head's own blip, which silences every slot together, never starts it (decision 285's purpose,
as DIR-I110 keeps it for B2).

*Failure cases.* Two sources of one salt crash (G.52): each emptied 18 s after its last TOP at most, refilled by a fresh
draw (2 s and a session), not 30 s and a dead spare. A live source behind 5% loss: emptied only when both of its next
heartbeats and both OBSERVEs or all their TOPs are lost, about 7e-6 a source each 10 s by the arithmetic (one more draw;
measured by SP3c's heads). The head's own line down: every slot silent, no fresh slot, no B4. A source's own line down for
under 12 s: its beats return first; 12-18 s: an OBSERVE answered on its return; over 18 s: emptied, as 30 s empties today.
A pending slot (no first TOP yet; a relayed session opens in 1-20 s): not missed before `first_s` (22 s): B4 never acts on
it. A mute source (beats, gives nothing): fresh by its beats; 5c.8 replaces it, as before. A refusing source: its refusal
is a TOP; 5c.12 paces it. A draw that finds nothing: 5c's retry, as before. Price: at most two OBSERVEs and their TOPs a
silent slot; a slot's draw instead of an old spare (SAMPLEs to at most 12 keys and the cards they name).

*Invariant. NEW DIR-I113 (with `rb4`):* a slot is emptied by B4 only while another slot is fresh, after two OBSERVEs
`probe_gap_s` apart and `miss_s + 2 x probe_gap_s` of its silence; a replacement takes a spare only from a draw that ended
within `spare_s`.

*Selftest (RB's, added):* (K) a slot silent while another beats: OBSERVEs at 12 s and 15 s, emptied at 18 s, not 17.9 s;
(L) a heartbeat after the first OBSERVE: fresh, never emptied; (M) every slot silent: no B4 OBSERVE (B2's rules alone);
(N) a spare from a draw that ended 61 s before: not taken, a slot's draw started; one of 59 s: taken; (O) `rb4` off: the
frames of the Observer without it, byte for byte. *Cases:* D-03 at seeds 1-3 (seed 2 is G.52's), D-04 at seeds 1-3 (one
source dies: emptied at 18 s, not 30 s), SP3c at seeds 1-3 (5% loss: B4's emptyings of live sources counted), each against
its control with `rb4` off. *Where B4 is (5 Dec 2026):* this text only; its code joins round 922's copy patches after
round 922b's measure (tests owed 338), so that each part is measured against its own baseline.

## 7. Correlated failures (H3)
*(Rewritten by 03.8, 18 Nov; D-R6 without trusting the card.)* The failure domain is the head's own observation: the
member's network as the link sees it (NET: the IPv4 /16 or the IPv6 /48). Field 10's ASN is the member's claim and
decides nothing; with an address-to-ASN table (a download: the founder's) the head would map the observed address to
an ASN itself and NET becomes the ASN. The rule: among a block's 32, at least 2 networks when the ranked set holds 2
(the view's cap of 2 a network gives it), and the head's mt-block prefers a follower from another network than the
lead's within 15% cost (D-R6, as I21 does). Field 10 is never used for "another network", nor in any chain rule.
- *(The 14 Nov text, kept for its why:)*
- **Every card carries its ASN, its /16 and its latency cluster;** optionally its power area, if the owner says.
- **Placement:**
  - the network asks owners for blocks short in a domain (member-offer spec section 7);
  - the head prefers a follower from another ASN within 15% cost.
- **The simulation (section 9)** takes regional failures into account: an ASN down, a city's scheduled power cuts, a bad release on one OS.

## 8. Invariants
- **With the economy's protocol (economy-protocol-spec 1.9, 2.4, 4.8, 5.8, 9.8, 9.11; noted in round 588):** its invariants ECO-I1 to ECO-I44 are listed there.
- **DIR-I1:** a member that left is gone from every head's set within 30 s. A new one is visible within 30 s.
- **DIR-I2:** no head holds more than 512 cards. No member spends more than 0.1 Mbit/s on the directory.
  *(Restated by 03.7, 18 Nov; M4 b-d; 5b.)* No head holds more than 512 cards; no **device** spends more than 12,500
  bytes a second sent, nor 12,500 received, on the directory (all its swarms, the observers it serves, its own
  observing, the DHT's packets), averaged over an hour.
- **DIR-I3:** with 20% hostile nodes in the DHT (false addresses, hidden holders), a head still finds at least 8 honest holders of each block in its region in 99% of lookups.
- **DIR-I4:** 1,000 new identities cost an attacker 1,000 times the puzzle, and get followers' places only.
  *(Rewritten by 03.3, 17 Nov; decision 104 (2).)* An identity costs one kind-2 proof: a mean of 2^14 Argon2id of
  64 MiB, ~520 s of one core on this PC (section 3's measure). **It is a flood brake, never the Sybil defence**
  (DIR-I30 is). Its price list: 1,000 identities are ~145 core-hours of CPU (a few dollars of rented cores); a GPU
  pays for 64 MiB of memory an attempt (NOT VERIFIED by how much it is slowed against BLAKE2b's ~1 s of one GPU for
  the old d = 31: one benchmark settles it); a phone takes several times longer than this PC (named: not measured).
- **DIR-I5:** with any one ASN down, every block of a region still has a holder.
- **DIR-I6** (restated 28 Nov 2026, round 524; decision 248 (i) adopted draft 5c.11's section 7 with its target; the 14 Nov
  text, "the chain chosen from top-K cards is within 5% of the best in 95% of cases at 100k members", stays the oracle's mark):
  at 100k members with static loads (swarmsim's topk, one head at a time), (a) the chain chosen from a head's view is within 1%
  of the best chain over every member the head measured, in 99% of chains; (b) within 5% of the best over all online members in
  at least 60% of chains, and within 15% in 95%; (c) beside it the oracle of the same size (true trip and step time) is
  reported and the gap between them named; (d) the load case (every head of a region choosing at once) is its own run (capsim's,
  owed) with its own rule. *Why restated:* the 14 Nov text asked what no network gives every head at once: its best is over
  every online member with no other head's load (every head of a city has the same best members, each serving 4 sessions), and
  the chooser itself draws among the chains within 5% of its best (MT_BLOCK_CHOOSE_BAND, decision 86), which topk does not
  model. Measured (round 362): today's rule (a) 100%, (b) 0.2-0.3% and p95 1.56-1.60 (fails); draft 5c.11 (b) 67-71% and p95
  1.10 (passes); the oracle 98-99%.
- *(03.3, 18 Nov: 3a.7)* **DIR-I10** a key's weight falls only on evidence anyone can check or on this node's own records;
  **DIR-I11** a TWICE passes its own check on any node, is kept 90 days for a known key, 1,000 at most, and never passed
  on unchecked; **DIR-I30** no role holds more than its cap of one network or of young keys.
- *(03.11, 18 Nov: 3b.4)* **DIR-I26** "own" only on two signatures bound to this session; **DIR-I27** no public card carries
  field 13 unless its owner chose it; **DIR-I28** standing never depends on the owner key; **DIR-I33** an OWNQ of a
  stranger gets the same length and delay from a paired and an unpaired member.
- *(03.9, 12.7; 03.10, 13.4)* **DIR-I21**, **DIR-I22**, **DIR-I23**, **DIR-I34**; **DIR-I24**, **DIR-I25**.
- *(the region step, 18 Nov: 5.1b)* **DIR-I37**.
- *(the audit of 19 Nov, mt-node v9.5o: 5a.2, 5b.2, 10.7, 5c.2)* **DIR-I38** (a slot only with a member's card), **DIR-I39**
  (one card a (key, block)), **DIR-I40** (a relayed route marked), **DIR-I41** (no strike for an honest source).
- *(5a.16, round 369)* **DIR-I32** restated (an accuser voided only on its subject's flag), **DIR-I67** (the floor on DEAD at once).
- *(5a.17, round 372)* **DIR-I68** (a target's wait taught only by its own answers, 3 s at most, halved by answers under it).

## 9. Before any code: the simulation
- **A simulator of 100k nodes** (an event simulator in Python first; the protocols' real code later in the emulation, as for the link):
  - churn drawn from home devices' measured hours;
  - 10% and 20% hostile nodes;
  - regional failures;
  - the evening peak.
- **It reports** DIR-I1 to DIR-I6.
- **Then the specs of the protocols' messages,** then the code, then their tests in the emulation, as for mt-node.

## 9a. The simulation's model (plan 03.1; 17 Nov 2026: written, not yet run)
*What the simulation of section 9 assumes, does, checks and leaves out. The code is tools\chain-sim\swarmsim.py
(plain Python, the standard library only; `python -m py_compile` is its build check, `--selfcheck` its own checks).
Every number below is an assumption: it is set once in the code, named where it is set, and most are options. Its
runs fix 03.5-03.8's timers and bounds (plan 03.1's DONE WHEN: a table in section 5); until they run, nothing here is
a result. **Round 356 (24 Nov 2026) ran them on the model of 17 Nov; round 363 brought the model to the spec as it stood
on 24 Nov (the rules of 5a.4, 5a.6, 5a.14, 5a.15 and decision 114's G.5 (b)-(e); 9a.9) and read the failures again.***

**Three modes.** `swarm`: ONE block's swarm in one region, simulated event by event (one swarm is the unit; 100k
members are never simulated this way: the memory bound refuses it, 9a.8). `domains`: 100k members, every ASN taken
down in turn (DIR-I5). `topk`: 100k members, a head's view against the best chain over all members (DIR-I6).

### 9a.1 The states modelled
- **A device:** OFF or ON (an epoch counts its starts: a session or a message of an older epoch is dead); its router
  class (`open`, `cone`, `strict`); its network NET and whether its key is young (seen on fewer than 3 days, 03.3);
  hostile or not; slow or not; with `--geo` a city and an access delay. Members are devices 0..M-1, heads M..D-1.
- **A member's node in one swarm (03.6, 03.7):** the active view (at most `--fanout` 5, symmetric) and the passive
  view (at most 30, a card for each, at most 4 a network); the tickets it holds (time of the newest, valid 180 s);
  the member table, one state a key: UNKNOWN -> ALIVE(inc) -> SUSPECT(inc) -> DEAD or LEFT (kept 10 min, then UNKNOWN);
  for each SUSPECT the accusers and the timer; the degree of each key as its last ALIVE said; LHM 0..8; its own
  incarnation; the store (a card's sequence is its issue time: 03.2's microseconds); the flood's seen set (kind,
  subject, incarnation, accuser; 10 min); the piggyback queue; the IHAVE batch; the wanted ids and their announcers;
  the observers it serves (a TOP a head and salt, when last sent, whether one is due).
- **A head's view of one swarm (03.8):** up to 8 entries; three source slots (slot i answers salts i and i+1 mod 3);
  the TOP lists it holds a source and salt, with the hour of each; the lists of a replaced source (kept until the new
  source's TOP of that salt: D-04); the cards it holds; **the union P** (a key in a held list whose card is held: the
  "ranked" set of DIR-I1); its view (the 32 best of P by its own trip, 2 a network, 1 young key a network); the hiding
  misses of each source.
- **A pair:** one session (its epochs, when it is up, its last use, its standing uses: an active link side, a head's
  subscription); a short contact closes 30 s idle; one one-way trip a pair (and a relay's detour when the pair needs
  one).

### 9a.2 The numbers (assumptions; the option that changes each, when there is one)
| Group | Value | Source or reason | Option |
|---|---|---|---|
| swarm | 600 members (2,000 the stress case); heads 50, or X observer subscriptions a member (H = X x S / 3; the capacity case X = 6) | dirsim's HOLDERS (22k over ~36 regions); capacity-spec 1's 28-57k sessions at the peak over ~36 regions | `--members --heads --observers` |
| several swarms | the same devices in k swarms (k blocks), every head observing all k; a member's change re-issues all its cards (one sequence a key, 03.2) | the worst case for one device's bytes | `--swarms-per-device` |
| churn | online and offline periods exponential, means 3 h and 3 h; 70% of leaves a goodbye, 30% a crash | capsim.py's ON_H, OFF_H; plan 03.1 | `--churn base` |
| D-06 | a pool of 2 x S, S online; each minute 10% of the online leave and 10% of the offline arrive, at uniform times | D-06 | `--churn d06` |
| diurnal | between 01:00 and 07:00 local the leave rate rises 2.33-fold (the come rate kept), so the share online tends to 30%; 50% by day | plan 03.1 (a named first assumption) | `--diurnal --start-hour` |
| who is young | 10% of honest keys | assumed (capsim's 20% "younger than 7 days") | |
| networks | honest NET drawn Zipf(1) over 300 networks a swarm | assumed | `--nets` |
| colluders | a share of the swarm's identities, always on, `open`, in 3 networks, 0 days old (young) | plan 03.1 (C2 d) | `--hostile --hostile-nets --hostile-age` |
| the line | a one-way trip 5-40 ms a pair (fixed); each message x U(0.9, 1.1); loss a datagram | latency-observability-spec A1; 03.4's trap | `--loss` |
| slow | 5% of honest members handle every message they receive 2 s late (their timers on time) | Lifeguard's case | `--slow` |
| geography | 40 cities (metro populations, rounded); one-way = great-circle km / 200 x 1.5 + an access delay of 2-15 ms each side; regions: 13 + floor(standard UTC offset), or each strip in 3 latitude bands (>= 35, 10-35, < 10 degrees) | plan 03.1, 03.5 (the bands by latitude here; the program by a country table) | `--geo --bands --region --band` |
| routers | open 15%, cone 45%, strict 40%. A pair is direct when a side is open, introduced when both are cone, relayed when a side is strict (a detour of 5-40 ms one way, fixed a pair). Opening a session: 1 trip, 3 trips, 1-20 s; a dial to a device that is gone fails after 20 s | plan 03.1; 02.15's DL1 | `--classes` |
| bytes | a datagram's overhead 62 (IPv4+UDP 28, the seal 33, D's user byte 1); a new session 1,000 each way; the link's KEEP 87 bytes every 25 s each way on every directory session (G.5 (d): mt-node.cpp sends an idle datagram-only session's KEEP every 25 s, every second a session with a stream; every directory session of the model is datagram-only; 1 s until round 363); a card 650 | link-security-spec, link-spec, 03.7, G.5 (d) | `--keep-s` (0: not counted; 1: a session with a stream) |
| SWIM | period T 500 ms, round-robin over a shuffled order; a probe is two PINGs, each timed by the pair's round trip + 200 ms (over a relayed pair twice its round trip + 200 ms), x (LHM + 1) (5a.4; until round 363 one PING of 200 ms); Tmin = max(2 s, 4 x log10(S) x T), Tmax = min(6 Tmin, 20 s); K = max(1, min(3, degree - 1)); DEAD at once when C = degree - 1 and degree >= 3, the degree the freshest accusing ticket's (G.5 (b): a ticket says its giver's degree, renewed at every view change and every 60 s); a DEAD counts as its signer's accusation, every node reaches DEAD by its own rule, and from one accuser at most 2 SUSPECTs in 10 s and 1 DEAD a minute are forwarded (G.5 (c)); one accusation an accuser a subject a 10 s; an accuser named in two of X's refutations in an hour counts nothing about X anywhere for an hour (the others' rule; `--others-rule own`: only once X cut it off, known everywhere at once, round 363's stand-in; `--others-rule flag`: only where a node took X's refuting ALIVE that flags it, until an hour after that ALIVE's own time, 5a.16, round 369; with `--probe-tries 3` and `--dead-floor-s F`, 5a.16's rules: DEAD at once never sooner than F s after the node took the member SUSPECT, a negative F the timer's Tmin; with `--answer-cap-s C` (round 372), 5a.17's: an ACK later than its PING's own timeout teaches its target's answer time, the probe's last PING waits for it, C s at most; and `--ping-gap G` (open item 34 (l), measured only) sends a probe's third PING G of its own timeout after the second; the defaults stay the rules of rounds 356-366's runs, whose scripts name no rule option); X cuts an accuser off (no ticket, NEIGHBOR or JOIN for an hour) when it refuted it 8 times or more and over 3% of the PINGs it sent X in the hour (5a.8; twice in an hour until round 363, `--cut-rule first`); an accusation of an older incarnation of itself answered by its current ALIVE (5a.4); piggyback 2 x ceil(log10(S + 1)) times, at most 6 events and at most 1,200 bytes a PING, 64 events a node's queue (mt-swarm.h) | 03.6, 5a.4, 5a.8, G.5 (b), (c) | `--period-ms --probe-timeout-ms --suspicion-mult --suspicion-max-s --degree --probe --dead-rule --cut-rule --others-rule --probe-tries --dead-floor-s --answer-cap-s --ping-gap` |
| HyParView | active 5, passive 30, ARWL 6, PRWL 3, a shuffle every 10 s (3 active keys, 2 from its store by its key and the hour, 2 passive); a JOIN never evicts; the walk's end takes the joiner only into a free slot; a NEIGHBOR high when the view is empty; a view below 5 fills itself every 2 s, one passive key, none asked twice in 10 s (5a; at the 10-s tick until round 363); a node's ALIVE, and what it holds against it, to each new neighbour (mt-swarm.h); tickets renewed every 60 s and at every view change | 03.6, 5a | `--fanout --passive` |
| spread | step A: IHAVE on a 50 ms clock a node, GRAFT at once, the next announcer after 500 ms; step B: Plumtree (eager to start, PRUNE on a duplicate, GRAFT after 100 ms); anti-entropy every 60 s and at each new link | 03.7 | `--spread --batch-ms` |
| cards | live 3,600 s; re-issued every 30 min and on a change (one a member every 10 min, exponential); 1 a key a block a 10 s | 03.7, 03.3 | |
| records (round 363) | each DEAD or LEFT key's record (its LEAVE, else the last accusation counted, else our own DEAD) and its own time; a card issued at or before it kept apart, a later one revives the key (a SUSPECT one too: 5a.14 (2)); SYNC carries 16 records each way and those of the keys the other's digest lists; a LEAVE or accusation older than the card held is ignored, not marked seen (5a.14 (1)); a lower incarnation's record answered with the ALIVE held when that ALIVE was signed after the record's mark, once a (sender, key) a minute (5a.15 (2), (2a)); (2b) behind its option | 5a.4, 5a.6, 5a.14, 5a.15 | `--sync-records --again-s` (0: v9.6c; 30: v9.6d) |
| a head | 8 entries from 4 networks, drawn from the announcers (`open` members; colluders weighted 10x); SAMPLE with 4 targets, answers waited 2 s; sources nearest the targets, 3 networks; TOP 16, re-sent on a change at most once a second, a heartbeat every 10 s; 3 missed (30 s): replaced; one re-drawn every 10 min; hiding: a card 30 s old, 3 misses in 10 min; a member serves at most 6 observers a swarm, 2 of one network, 24 a device (G.5 (e); 16 a device, 3 subscriptions a head and 4 a network until round 363); 3 measuring pings a new candidate. `--head today` (round 363, off by default): entries at most 2 of one network (5.1), the draw also to the current sources and up to 4 ranked members (5c.1), hiding per source (G.5 (f)), a replaced source's list kept only for a salt no other source answers (5c.4 (1)) | 03.5, 03.8, 5c, G.5 (e), (f) | `--announce-x --obs-cap --obs-swarm --obs-net --head` |
| measures | the first 300 s are not measured; an arrival unseen 120 s and a leave not done in 300 s are timeouts; a false removal is an honest online member out of a head's union 30 s while still ranked by the truth | plan 03.1 | `--warmup-s` |
| N_DIR | 96 | "Changes owed by plan 02", 8 | `--n-dir` |
| 100k | a 122B of 12 blocks; chainsim.py's device classes, step cost (compute + one-way hops + a row's wire time), loads 0-2 fixed a member; each member's run of blocks placed least-covered first in its region; 2,000 ASNs, Zipf(1), each ASN in one region (a region's biggest by its weight, then drawn by the regions' weights); without `--geo`, 36 equal regions | plan 03.1, chainsim.py | `--asns --zipf --chains --hour` |
| the proof's price | Argon2id 15 a second on one core until `mt-card rate2` is run (NOT VERIFIED: 03.3's prediction 10-25) | 03.3 | `--argon-rate` |

### 9a.3 The messages modelled
Every frame of 03.6 (0x01-0x0A, 0x10, 0x11, 0x14; never 0x12, 0x13), 03.7 (0x20-0x25) and 03.8 (0x30-0x35) is a
datagram of its own with its bytes from those tables plus the 62 of overhead, over its pair's session, lost at the
loss rate, delivered after the pair's trip; a message to a device that is gone is lost; a session not open is opened
first at its class's cost. Modelled as bytes without an event of their own: SYNC's digests and the GRAFTs and cards
of one anti-entropy exchange (delivered together after 2 trips), the GRAFTs of the cards a SAMPLE named (folded into
its reply), a head's 3 measuring pings and their echoes, the handshakes, the KEEPs (every 10 s, summed), a flood's
copy to a node that already holds the event (it can only be a duplicate when it lands), the DHT's packets (9a.5). A
heartbeat's hash is the list itself, compared. Since round 363 also, each a datagram of its own: a TICKET to each
neighbour at every view change (G.5 (b)), a node's ALIVE to each new neighbour, a SYNC's records (EVENTS frames of 4, one
trip after the digests: 5a.6 (d2)), 5a.15's answers (EVENTS) and a refutation sent back to the node that delivered the
accusation (decision 115 (5)).

### 9a.4 The failure cases modelled
A crash (silent); a goodbye (LEAVE to the neighbours and to the member's observers); a restart (the incarnation
raised, the old links' end told to the neighbours, the member table and store started empty, refilled by SYNC); a
lost datagram; a slow member; a dial to a gone device (20 s); a lost JOIN (retried through the DHT); an empty active
view (NEIGHBOR high); a source that dies (30 s), says goodbye (replaced at once), hides (the salt pairs), or holds an
incomplete store (seen as hiding: counted, `hiding_replaced`); the hour's change of every head's targets (spread over
a minute); D-06's churn; the night; and the colluders (the plan's attacker): they never relay others' cards nor
answer a GRAFT or a SYNC for them; they suspect every honest neighbour at once and as often as the limits let them
and confirm each other at once; five of them JOIN one honest contact every minute; a colluding contact keeps the
joiner and forwards nothing; as entries and sources they name colluders only (SAMPLE, TOP); they announce 10x;
their shuffles carry colluders only; they answer a SELFQ "alive". Variants: `--hostile-dead` (DEAD at once instead
of SUSPECT: 03.6 counts a DEAD from one ticket holder) and `--hostile-high` (NEIGHBOR always high: it evicts). In
`domains`: every ASN down in turn. In `topk`: a block with no holder in the head's region (all holders, as region 0).

### 9a.5 What is not modelled (named shortcuts)
- The DHT: its packets are a formula (an `open` member announces at 16 points with probability min(1, 64 / R), every
  15 min: ~60 get_peers of ~110 bytes out and ~420 in, 8 announces); a lookup that gives an entry takes 2 s. `WHO`,
  the cache's hints, the sealed `Q` and the density check are 03.5's harness's and dirsim's.
- The link's path changes (`repathing`) and the relays' own bytes; the strangers' pools (48 / 32 a minute / 4 a
  network); a head's pacing of its measures (16 at once, 4 new a second): their bytes are counted, the measure's
  contact holds no session.
- CPU (the card's checks, 8 Argon2id checks a second); the room (every card has room); versions; 03.9's flaps and
  "a key seen DEAD twice goes last"; S-05; the TWICE; the owner key; field 12; a TOP's caps use NET, never field 10.
- In mode `swarm` a head measures true trips; heads are always on, honest and in the swarm's region; a head is a
  device of its own (a member that is also a head: the busiest member's bytes plus a head's).
- BLAKE2b is a fixed mix of integers (63-bit keys, the XOR order kept).
- The link is made when NEIGHBOR's reply arrives, both views checked again; a joiner's ALIVE (its new incarnation) is
  flooded by its contact.
- **Owed by 03.6 (found while writing this):** (a) 6 piggybacked events of 213 bytes make a 1,292-byte PING: the model
  caps the piggyback by 1,200 bytes too (at most 5 SUSPECTs or DEADs); (b) the degree a node holds of X is the one
  of X's last ALIVE, and 03.6 sends ALIVE only at a start, a JOIN, a wake, a refutation or a self-check, so a member
  that joined has degree 0 or 1 everywhere and its crash waits for Tmax: `--degree alive` runs 03.6 as written,
  `--degree oracle` the degree it has now (the bound of a fix). (b) is closed by G.5 (b): `--degree ticket`, the default
  since round 363.
- **The spec's rules after 17 Nov that the model does not carry (round 363):** 5a.2 (a slot only for a checked card of
  the block), 5a.3, 5a.4's DIR-I45 (a PING over a link one end dropped answered by a NEIGHBOR or a DISCONNECT: the model's
  links are made and ended at both ends together), 5a.5 (the goodbye also to the heads that measured the member), 5a.7 (a
  member alone JOINs three; a silent neighbour dropped), 5a.9-5a.12 (silence judged item by item, mutes, a joiner's contacts, the asks for one's own
  card; so 5a.13, an exception to 5a.9, has nothing to act on), 5b.2-5b.4, 5c.2-5c.3 and 5c.5-5c.10 (a head's hiding by
  holding time, answers read against their draws, a source's proof, a held block's view, a key's network for the caps),
  5c.4 (2)-(3) (late answers, the store's prune), the OBSERVE renewed every 60 s and an observer dropped after 150 s, the
  flaps of 03.9. 5.1's entry rule, 5c.1's draw, G.5 (f)'s hiding and 5c.4 (1) only behind `--head today`. A head answers
  no 5a.15 record (the model's heads hold no member table). mt-swarm.h takes a first-seen ALIVE of the incarnation a
  SUSPECT holds as ALIVE; the model keeps SWIM's rule (only a higher incarnation beats a SUSPECT): named, not a cause of
  any failure read (**round 369:** mt-swarm.h follows the text from v9.6g's headers, 5a.16 (5)). The model's ALIVE carries
  5a.16's flag in its tuple's slot 5 (an ALIVE's ticket slot, unused); its seen key of an ALIVE holds the accuser it names
  (mt-swarm.h's does not): a refutation of the incarnation held naming another accuser is looked at, never applied. A probe's trip is the pair's true one (the link's measure: a slow member's 2 s is not in it). A
  colluder floods its own accusations past its own forwarding budget (the receivers' budgets hold).
- `topk`: the chain is chosen on true costs over the head's view, so the ratio measures the view alone (the error of
  estimated trips is chainsim's C-02); members sit on city points; NET is the ASN; the oracle beside it is the 32
  nearest by true latency. `domains`: placement is ASN-blind (the worst case for DIR-I5); 03.8's view rule is checked
  on sampled heads.

### 9a.6 What each run checks (each named so in the run's JSON)
| Name | What | The pass rule (plan 03.1's table) |
|---|---|---|
| SIM-I1 | DIR-I1, a leave: from the leave to the last ranked head dropping it (a goodbye; a crash): p50, p95, p99, max, timeouts | p99 <= 30 s; SS1: a goodbye <= 1 s, a crash <= 5 s p95; SS4: a crash <= 5 s p95, <= 30 s max |
| SIM-I2 | DIR-I1, an arrival: from its card's publication to every ranked head seeing it (also the first, and from coming online) | p99 <= 30 s; SS4: <= 2 s p95 (D-01) |
| SIM-I5 | false removals an hour a swarm (beside them: false DEADs, false SUSPECTs) | SS2 <= 1; SS3 at 20% <= 5 |
| SIM-I6 | DIR-I2, bytes a second a device, sent and received apart, over its online time (the DHT's formula added for `open` members): mean and the busiest; heads apart; bytes by frame | SS5: means <= 12,500, the busiest <= 2x |
| SIM-I7 | DIR-I2, cards a head (all swarms; a block's view; a block's union) | <= 512 |
| SIM-I8 | DIR-I29, the directory's sessions a device (members, heads) | <= N_DIR |
| SIM-I9 | heads holding >= 8 honest online cards (share of head-minutes) | SS3 at 20%: >= 99% |
| SIM-I10 | DIR-I16, honest members with an empty active view (share of samples) | reported |
| SIM-I11 | DIR-I17, a fresh card at 99% of the honest online members | reported |
| SIM-I12 | DIR-I30's caps (an honest active view: 1 a network, 2 young keys of 5) never exceeded | 0 (a model check) |
| SIM-I13 | DIR-I5: (region, block) pairs left without an online holder by one ASN down; 03.8's view rule | 0 failures (SS6) |
| SIM-I14 | DIR-I6 (restated, round 524): (a) within 1% of the best over the head's measured members; (b) within 5% of the best over all, and within 15%; (c) the same-size oracle beside it | (a) >= 99%, (b) >= 60% and >= 95% of chains (SS7, seeds 1-3, 1,000 chains); (c) reported |
| SIM-I15 | DIR-I4: the price list from the Argon2id rate (analytic) | reported |
| SIM-I16 | the share of a head's TOP within 40 ms one way (by local hour in `swarm`) | reported (SS8) |
| SIM-I17 | G.5 (e)'s observer caps (6 a swarm, 2 of one network, 24 a device) never exceeded (round 363) | 0 (a model check) |
| attacker held | identities, networks, days of age (the inputs); its share of honest active slots, of heads' sources, of the cards in heads' unions | at 50% and 80%: the report, no pass rule |
| SIM-C1 | one seed, one trace (a hash of every event's time); another seed, another trace | `--selfcheck` SC1 |
| SIM-C3, C4, C6 | nothing handled by a device that is off; the clock never goes back; no datagram over 1,200 bytes | 0 in every run |
| SIM-C7 | `topk`: no chain from a view is cheaper than the best over all | 0 |
`--case SSn` adds the case's pass rules to the JSON (`rules`). `--selfcheck` runs SC1-SC15 (determinism, the counters,
a forced goodbye and crash, the memory guard, D-06's churn, the two 100k modes small, every result JSON; since round 363
SC9: 5a.14 and 5a.15 (2a) on nodes driven by hand as mt-node's OL and BR, SC10: 5a.4's second PING, the piggyback's 64,
G.5 (c)'s budget, SC11: the observer caps on a small run of two swarms, SC12: 5a.8's cut and the others' rule; since round 369 SC13: 5a.16 (4)'s floor
on DEAD at once, SC14: 5a.16 (1)-(2)'s flag; since round 372 SC15: 5a.17's answer time; each FAILs
on a copy without its rule; the new-link ALIVE and `--head today` have no check of their own).

### 9a.7 The runs (gathered for the end; results\<round>\swarmsim\, one JSON a run; seeds 1-3)
| Case | Command (`python tools\chain-sim\swarmsim.py` and) | Estimated wall time a seed (NOT VERIFIED: from smoke rates) | Memory (estimate) |
|---|---|---|---|
| SS1 | `--members 600 --minutes 60 --case SS1 --seed S --json ...` | 2-5 min (0.9 s a simulated minute measured without churn) | 0.16 GB |
| SS2 | as SS1 with `--loss 0.05 --slow 0.05 --case SS2` | 3-10 min | 0.16 GB |
| SS3 | as SS1 with `--hostile 0.2` (then 0.5, 0.8) `--case SS3 --max-wall-s 3600` | 20 min to the hour's bound: every liar's SUSPECT is flooded to the swarm (~60k events a simulated second in the first burst) | 0.16 GB |
| SS4 | `--members 200 --churn d06 --minutes 30 --case SS4` | under 1 min | 0.14 GB |
| SS5 | `--members 2000 --case SS5`; `--members 600 --swarms-per-device 4 --observers 6 --case SS5` | 15-45 min; 30-60 min | 0.39 GB; 0.58 GB |
| SS6 | `--mode domains --case SS6` | ~1 s | 0.23 GB |
| SS7 | `--mode topk --chains 1000 --case SS7` | ~1 min (0.04 s a chain measured) | 0.23 GB |
| SS8 | `--geo --diurnal --minutes 1440 --case SS8` with `--bands 1` and `--bands 3`; `--mode domains --geo --diurnal --hour 3 --case SS8` and `--mode topk --geo --diurnal --hour 3 --chains 1000 --case SS8`, each with `--bands 1` and `--bands 3` | 30-90 min a swarm run; ~1 min the others | 0.16-0.23 GB |
One process at a time (CPU-heavy: never beside a timing test; the other simulators stay paused).

### 9a.8 The memory bound (the guide's section 2: the drive)
`mem_estimate` is computed before anything is allocated: in mode `swarm` 1.5 x (60 MB + M x k x (54 M + 60 kB) +
H x k x 25 kB + the sessions, the pending events and the measures; 14 M until round 363 added the ALIVEs and records
kept), in the 100k modes 1.5 x (60 MB + 900 bytes a member). A size whose estimate is over `--mem-max-gb` (2 GB) is
refused and never starts; no option lets a run start over 8 GB (20,000 members in one swarm: 34.6 GB, refused; 100k:
821 GB). While it runs, the process's
committed memory is read every 65,536 events; over the bound the run stops with exit 3 and a JSON line
`{"aborted": "memory"}`. **Round 363:** SS2 passed its 2 GB at t = 413 s (round 356, every seed) through a fault of the model
on 17 Nov's probe: one lost PING or ACK was a SUSPECT flooded to the swarm (12.5% of the probes failed), and the model kept a
node's piggyback queue without bound and pruned the seen sets every 600 s; at t = 300 s the process held 1.38 GB, of it
5.66 M seen entries and 5.23 M piggyback entries (a census of HEAD's model). With 5a.4's second PING, mt-swarm.h's 64 events
a queue and the prune every minute, SS2 peaks at 0.28-0.55 GB (results\r363): the 2 GB bound fits every case round 363
ran (the largest SS5-k4's 0.77 GB; SS2 with round 363's draft rules 0.13-0.74 GB); 9a.7's memory column is an estimate of
the arrays, not of a lossy swarm's seen sets.

### 9a.9 Round 363: the model brought to the spec, and round 356's failures read again (24 Nov 2026)
- **Why.** Round 356's 48 runs (results\r356\swarmsim) failed alike at every seed, on the model of 17 Nov, which carried none
  of 5a.1-5a.15 nor decision 114's G.5 points (open item 34).
- **Carried** (tools\chain-sim\patches\r363-model.py; each rule named where it is coded, the old one behind an option):
  5a.14 (1) and (2); 5a.15 (1)-(3) with (2a) ((2b) behind `--again-s`); G.5 (d)'s KEEP at 25 s; G.5 (e)'s caps; and what
  those stand on or the runs needed: 5a.4 (two PINGs over the pair's trip, a newer card revives, an older incarnation's
  accusation answered, the self-check's raise), 5a.6 (d1) and (d2), 5a.8, 5a's 2-s fill, G.5 (b), G.5 (c), decision 115
  (5), mt-swarm.h's ALIVE to a new neighbour and its piggyback of 64. Behind `--head today`, off by default: 5.1's entries,
  5c.1's draw, G.5 (f)'s hiding, 5c.4 (1). 5a.13 has nothing to act on: the model has no 5a.9.
- **Faults of the model found and mended:** (a) the piggyback queue and the seen sets' prune (9a.8); (b) D-01's clock
  started only at a JOIN's acceptance: SS1's six arrival "timeouts" were cards every waiting head held and ranked, carried
  there earlier by the member's fill; (c) a false removal was counted out at both ends of 30 s, ranked between; (d) a JOIN's
  contact linked the joiner past the joiner's own guard (SIM-I12: round 356's SS8-swarm-b3-s2 counted 13).
- **The reruns** (seed 1, round 356's commands, results\r363; each registered before it ran, its rule unchanged):
  | Case | Round 356 | Round 363 (the spec's rules) | With `--head today` |
  |---|---|---|---|
  | SS1 | 1 of 5: a goodbye and 5 arrivals never at every ranked head, crash p95 7.09 s | 5 of 5: crash p95 3.00 s, max 6.90 s; goodbye max 0.20 s; arrival p99 1.28 s | |
  | SS2 | over 2 GB at t = 413 s | 1 of 4 (0.28 GB): 16 of 17 ranked crashes never left every ranked head in 300 s, 2 goodbyes likewise; arrival p99 32.0 s; 134 false removals an hour | |
  | SS3 at 20% | 2 of 5 (its wall bound): 8,111 false removals an hour, heads with 8 honest cards 42% | 2 of 5 (1.3 min): 1,840 an hour, 58.9%; arrival p99 110 s | 3 of 5: 99.83%, the colluders 0.9% of the heads' sources; 84 false removals an hour, arrival p99 113 s |
  | SS4 | 1 of 4: crash p95 32.1 s, arrival p95 61.3 s | 1 of 4: crash p95 11.7 s, one over 300 s; arrival p95 13.4 s | 2 of 4: arrival p95 1.56 s; crash p95 5.59 s, max 31.9 s |
  | SS5-k4 | 2 of 6: 35.7 kB/s sent, sessions 906 | 2 of 6 (26.5 min, 0.77 GB): 20.4 kB/s sent, 14.9 received, the busiest 54.1 kB/s, sessions 924; 5.02 M refused OBSERVEs in the hour | |
  | SS8 swarm, 1 band | 2 of 5: leave and arrival p99 timeouts, at 03:00 too | 5 of 5 (25 min): crash p95 3.07 s, max 38.4 s; arrival p99 1.53 s (3 of 2,615 timed out); at 03:00 local leave p99 3.07 s, arrival p99 1.67 s | |
- **What each failure that stays is** (read from the runs' counters and scratch traces of single cases; evidence, not a verdict):
  (1) **SS2's crashes: the protocol's** (5a's others' rule, DIR-I32, kept by 5a.8): under 5% loss every neighbour of a member
  is refuted twice within minutes, and its accusations about that member are then neither counted nor forwarded anywhere for
  an hour; 16 of 32 crashes had every ticket holder so voided (50-79 accusations each, none counted, no timer started; 1,914
  pairs voided at the hour's end). 5% loss alone does it (12 of 13 ranked crashes timed out). 5a.8's "Unchanged, named" says
  such a crash is DEAD by the suspicion timeout: only while one ticket holder is not voided. With the others voiding only on
  X's own 5a.8 cut (`--others-rule own`, round 363's draft) every crash left in 7.3-8.6 s p95, but the honest false SUSPECTs
  then flood (a member sends 15.7 kB/s at 5% loss against 4.6 today: DIR-I2's 12.5) and SS2's slow members are falsely DEAD
  86 times an hour (each ticket holder's buddy probe fails within a second; the member's refutation comes 2 s late). (2)
  **SS3's head capture: the model's** (03.8 read as on 17 Nov): `--head today` gives the colluders 0.9% of the heads' sources
  and 99.83% of head-minutes with 8 honest cards. Its false removals (84 an hour, no false DEAD) and the arrival p99 (113 s;
  1,139 cards short of 99% of the honest members in 60 s, the colluders on 27% of honest slots) sit where the model lacks
  5a.9-5a.12 (the mute defences): not attributed. (3) **SS4: the head's side was the model's** (`--head today`: the arrival
  p95 from 13.4 s to 1.56 s, hiding replacements from 920 to 26 in 30 minutes); the crash p95 5.59 s and max 31.9 s under
  D-06's 10% a minute stay (not traced). (4) **SS5-k4: the protocol's, on a case that asks twice the capacity:** KEEP at 25
  s is 337 B a device-second (round 362: half of a member's 35.7 kB/s at 1 s); what is left is the heads' asking: 1,200 heads
  x 3 sources x 4 swarms against about 300 online members x 6 a swarm, every refusal answered at once by the next candidate
  and an empty slot drawn again at each 10-s tick (5c has no pace for a refused OBSERVE; G.33 (h)): 5.06 M sessions opened in
  the hour, the largest frame. (5) **SS1 and SS8's swarm run: the model's** (all of round 356's failures there): the stale
  degree (9a.5 (b), G.5 (b)), the missing ALIVE to a new neighbour (a restarted member held a neighbour at incarnation 0 and
  its accusation counted nowhere), the 10-s fill (a ticket holder alone with the crashed member), D-01's clock.
  Two drafts follow from (1) and (4), not built (round 363's scratch; the founder's): the others void an accuser only on X's
  own 5a.8 cut, flagged in its refuting ALIVE, and a probe of three PINGs (with both, `--others-rule own --probe-tries 3` at
  5% loss: every crash left, p95 7.98 s, 2,031 false SUSPECTs an hour, a member 4.33 kB/s, 1 false removal an hour; the
  first alone floods, 15.7 kB/s); a refused OBSERVE paced (2 candidates a slot a draw, then 60 s doubling to 10 minutes).
  SS2's slow members (2 s late to every message) are falsely DEAD once their accusers are not voided (86 an hour): 5a's
  DEAD at once by C = degree - 1 comes before a 2-s refutation; today the others' rule hides it (dir-emu's SW2 has no crash).
- **Still not modelled:** 9a.5's list. **Owed:** seeds 2-3 of every run above; SS3 at 50% and 80%, SS5 at 2,000, SS6, SS7
  and SS8's other runs on this model; `--head today` on SS1, SS2, SS5, SS8; the drafts' rules on SS2 with its slow members
  and at seeds 2-3; a trace of SS4's crash tail and of SS2's and SS3's slow arrivals (arrival p99 32-113 s); a selfcheck of
  the new-link ALIVE and of `--head today`.

### 9a.10 Round 365: round 356's cases at seeds 1-3 on round 363's model (24 Nov 2026; evidence, not a verdict)
experiments\r365-sims.py (results\r365; its rule and predictions registered in the findings before any run) ran the 46
runs round 363 had not made: round 356's cases with their options unchanged at seeds 1-3, and SS3 at 20% and SS4 with
`--head today` at seeds 2-3; one at a time at the idle priority, each under 0.72 GB (SS5-k4), 236 minutes in all;
nothing in the model changed. Pass at every seed: SS5 at 2,000 members, SS6, SS8's swarm runs (1 and 3 bands) and its
domains and topk runs; SS1 at seed 3; SS3 at 80% at seed 1. As 9a.9 reads them, at every seed: SS2 1 of 4 (13 of 18
and 11 of 13 crashes never detected at seeds 2-3, false removals 174 and 93 an hour: the others' rule, 9a.9 (1), and
on the real code round 366's SP3c, 11.3); SS3 at 20% 2 of 5 (false removals 1,685 and 1,992 an hour, the heads with 8
honest cards 69% and 58% of minutes); SS3 at 50% (seeds 1-3) and 80% (seeds 2-3) 3 of 4 (arrival p99 54-113 s or a
timeout); SS4 1 of 4 (crash p95 8.84 and 6.93 s, max 37.0 and 40.3 s); SS5-k4 2 of 6 (19.7 and 20.2 kB/s sent, 983 and
1,007 sessions a member); SS7 1 of 2 (DIR-I6: 0.2-0.4% of chains within 5% of the best). With `--head today`: SS3 at
20% 2 and 3 of 5 (false removals 88 and 76 an hour, about a twentieth of the runs without it; arrival p99 a timeout
and 50.3 s); SS4 2 and 3 of 4 (crash p95 2.88 and 5.20 s, max 35.5 and 28.4 s). Not foreseen: SS1 at seed 2 (no loss,
no slow member) 3 of 5: one crash of 29 never detected within the run, and one goodbye gone at the last ranked head at
5.8 s (the rule: 1 s); not traced. SS3 at 20% seed 2 with `--head today`: a crash at 32.7 s, as SS4's tail. Owed:
every other case with `--head today`; a trace of SS1 seed 2's crash (open item 34 (j)).

### 9a.11 Round 369: 5a.16 on the model, and the floor's value (24 Nov 2026; evidence, not a verdict)
tools\chain-sim\patches\r369-model.py carried 5a.16 behind options (9a.2): `--others-rule flag` (X's flag with its own timing: in
the refuting ALIVE, taken where that ALIVE arrives, an hour from its own time; the cut's raise), `--dead-floor-s F`; three PINGs
were round 363's `--probe-tries 3`. SC13 and SC14 (14 of 14; each FAILs on a copy without its rule: round 369's two mutated
copies), SC1's trace that of HEAD's model (the defaults unchanged). The runs: round 356's SS1 and SS2 (experiments\r356-sims.py's
options) and SS2 without slow members (`--slow 0`), each with `--others-rule flag --probe-tries 3` and F = 0, 2.5, 3 and Tmin
(5.56 s at 600 members), at seeds 1-3: 36 runs, one at a time at the idle priority (results\r369\swarmsim; their rule, the
floor's choice rule and the predictions registered in scratch before the first ran). Each cell: seeds 1, 2 and 3.

| Case and measure | F = 0 (none) | F = 2.5 s | F = 3 s | F = Tmin |
|---|---|---|---|---|
| SS1: a crash at the last ranked head, p95 (max), s | 3.38 (3.50), 7.57 (30.0), 3.56 (3.69) | 4.84 (4.84), 4.65 (5.09), 4.45 (5.05) | 5.19 (5.59), 5.89 (7.41), 5.21 (5.46) | 7.78 (7.96), 7.79 (9.39), 7.69 (7.71) |
| SS1: its rules passed (of 5) | 5, 3, 5 | 5, 4, 5 | 4, 3, 4 | 4, 3, 4 |
| SS2: false DEADs an hour | 121, 108, 124 | 66, 49, 44 | 42, 60, 53 | 19, 27, 20 |
| SS2: a crash, p95 (max), s | 12.9 (25.3), 11.8 (12.5), 6.91 (one never) | 8.84 (9.92), 10.6 (32.3), 9.86 (12.9) | 13.5 (43.8), 10.3 (12.3), 7.10 (7.90) | 11.7 (14.5), 9.00 (25.7), 19.3 (22.3) |
| SS2: a member sends, kB/s; false SUSPECTs an hour | 13.6, 14.6, 13.2; 15,038-18,636 | 15.1, 14.6, 13.9; 17,328-20,040 | 14.0, 15.1, 14.3; 17,384-20,262 | 15.0, 15.3, 13.7; 16,715-20,963 |
| SS2: false removals an hour; rules passed (of 4) | 2, 1, 1; 2, 3, 2 | 2, 4, 7; 2, 1, 2 | 1, 13, 3; 3, 3, 2 | 0, 1, 0; 3, 4, 3 |
| SS2 without slow members: a crash, p95 (max), s | 7.98 (22.4), 7.06 (11.2), 7.93 (8.56) | 4.72 (4.73), 4.99 (6.86), 4.82 (28.6) | 5.32 (5.54), 6.68 (7.25), 5.60 (9.62) | 7.85 (8.78), 7.79 (8.04), 7.70 (30.1) |
| SS2 without slow members: false DEADs; false removals an hour | 0, 1, 0; 1, 0, 5 | 0, 1, 0; 4, 2, 1 | 0, 0, 0; 0, 0, 8 | 0, 0, 0; 2, 4, 0 |
| SS2 without slow members: a member sends, kB/s | 4.33, 4.29, 4.31 | 4.36, 4.37, 4.31 | 4.32, 4.18, 4.36 | 4.33, 4.31, 4.37 |

- **What they show.** (1) **5a.16 detects every crash under loss.** Without slow members no crash went undetected at any floor
  or seed (round 363's rules: 12 of 13 ranked crashes timed out at seed 1), with about 2,000 false SUSPECTs an hour and a
  member sending 4.2-4.4 kB/s (round 363's D2 with today's rules: 4.6). With 2.5 s the crash p95 is under D-03's 5 s at every
  seed (one crash of seed 3 at 28.6 s, not traced). Not foreseen: the floor lowered that p95 (none: 7.06-7.98 s), at every seed
  (not traced; a moved timer makes the run another draw of the world, so a cause is not read from three seeds). SS2's
  arrival p99 over 30 s (15-108 s at most runs) is round 363's (9a.9, not traced): no rule of 5a.16 acts on it. (2) **SS1**
  (no loss, no slow member): 2.5 s keeps every seed's crash p95 under 5 s and its max at 5.09 s or less; 3 s misses at every
  seed; Tmin puts every crash near 7.7 s. With none, seed 2's world held one crash 30.0 s (round 365's seed-2 tail; not
  traced). (3) **SS2's slow members** are falsely DEAD at every floor and their accusations flood (5a.16's What it costs).
- **The floor's choice.** The rule registered before the runs: the smallest of {2.5 s, 3 s, Tmin} with SS2's false DEADs <= 1 an
  hour and SS1's crash p95 <= 5 s at every seed; if none met both, the one meeting the first with the lowest SS1 p95. None met
  the first, so the registered rule chose nothing (a gap in it, named). Chosen: **2.5 s**, the only candidate under D-03's 5 s
  in SS1 at every seed and the best crash figures under loss; it halves the slow members' false DEADs, and Tmin, at about 7.7 s
  for every crash, still leaves 19-27 an hour. The slow members are the founder's question (open item 34 (k)).
- **The diagnostic (registered before it ran; a scratch copy of the model; not a rule of this spec).** D0, SS2 seed 1 at 2.5 s
  with counters only: its trace that of the run above (3156940f499e259b); of its 66 false DEADs 58 are slow members', and at
  the first node that held each, 29 came at once (the confirmations complete more than 2.5 s after its first counted
  accusation), 12 at the floor's end, 25 by the suspicion timer. D1 and D2, the same with a late ACK taken as the target's
  answer time (5a.16's What it costs): 0 false DEADs, 2,108 and 2,112 false SUSPECTs an hour, a member 4.52 and 4.46 kB/s,
  crash p95 8.50 s at 2.5 s and 7.51 s with no floor (a slow member's crash waits for its longer timeouts).

### 9a.12 Round 372: 5a.17 on the model, and open item 34 (l)'s candidates (25 Nov 2026; evidence, not a verdict)
tools\chain-sim\patches\r372-model.py carried 5a.17 behind `--answer-cap-s C` and (l)'s `--ping-gap G` (9a.2); SC15 (15 of 15;
it FAILs on each of four mutated copies: no wait, no halving, no cap, taught outside the view), SC1's trace HEAD's (the defaults
unchanged). The runs (results\r372\swarmsim; each registered in scratch before it ran; one at a time at the idle priority): round
356's SS1, SS2 and SS2 without slow members (`--slow 0`) with 5a.16's rules (`--others-rule flag --probe-tries 3 --dead-floor-s 2.5`)
and `--answer-cap-s 3`, seeds 1-3. Each cell: seeds 1, 2 and 3.

| Case and measure | 5a.16 (round 369, 2.5 s) | 5a.16 and 5a.17 (round 372) |
|---|---|---|
| SS2: false DEADs an hour | 66, 49, 44 | 0, 0, 0 |
| SS2: false SUSPECTs an hour | 20,040, 19,242, 17,328 | 2,175, 2,116, 2,120 |
| SS2: a member sends, kB/s (the busiest) | 15.1, 14.6, 13.9 | 4.69 (6.27), 4.57 (5.50), 4.49 (5.58) |
| SS2: a crash at the last ranked head, p95 (max), s; none timed out | 8.84 (9.92), 10.6 (32.3), 9.86 (12.9) | 7.32 (8.69), 5.85 (6.26), 6.72 (7.34) |
| SS2: false removals an hour; rules passed (of 4) | 2, 4, 7; 2, 1, 2 | 12, 9, 9; 1, 2, 1 |
| SS2: flags taken; cuts said by a raise | 0.43-0.60 M; 690-880 | 0, 0, 295; 0 |
| SS1 and SS2 without slow members | (traces 3b46076e.., f6a89ad2.., e210ac93..; 67177b6c.., bfc7030e.., dc34c633..) | the same six traces: no answer there comes late, so 5a.17 does not reach them |

- **What they show.** (1) **5a.17 ends SS2's slow members' false DEADs** at every seed (round 369's scratch diagnostic D1 at seed 1
  only: 0), with a tenth of the false SUSPECTs and under a third of the bytes (4.5-4.7 kB/s against DIR-I2's 12.5; without slow
  members 4.3-4.4); every probe of a slow member is answered late (219,000-263,000 such probes an hour, `ans_late_probe`), and the
  slow members cut nobody (flags 0-295, against 0.43-0.60 M). (2) The crash p95 under loss fell by 1.5-4.8 s against 5a.16 alone,
  every crash detected (not traced; a moved timer makes the run another draw of the world). (3) **Not foreseen:** the false removals rose to 9-12 an hour (round 369: 2-7; SS2's rule <= 1 failed before as now); a diagnostic
  copy counting them (KD, registered before it ran; its trace K's) found none of seed 1's 12 a slow member's: not traced further.
  SS2's goodbye timed out once at seeds 1 and 3 (the leave p99 rule) and its arrival p99 stays over 30 s (round 363's, 9a.9).
- **Open item 34 (l)'s candidates (measured, not adopted: the founder's).** Each on 5a.16 and 5a.17 as specified, one thing changed:
  two PINGs (`--probe-tries 2`), the third PING sent with the second (`--ping-gap 0`), a floor of 1.5 s, no floor. SS1 and SS2 at
  seeds 1-3 (24 runs, registered with the rule that chose the two for the emulator before they ran):

  | Candidate | SS1: a crash p95 (max), s; rules (of 5) | SS2: false DEADs an hour | SS2: false SUSPECTs an hour; a member sends, kB/s | SS2: a crash p95 (max), s |
  |---|---|---|---|---|
  | 5a.17 as specified (three PINGs, 2.5 s) | 4.84 (4.84), 4.65 (5.09), 4.45 (5.05); 5, 4, 5 | 0, 0, 0 | 2,116-2,175; 4.69, 4.57, 4.49 | 7.32 (8.69), 5.85 (6.26), 6.72 (7.34) |
  | two PINGs | 4.16 (6.41), 5.26 (5.44), 4.65 (5.28); 5, 4, 5 | 0, 0, 0 | 19,815-20,272; 16.7, 16.5, 16.6 | 7.22 (7.58), 8.71 (9.19), 6.64 (7.06) |
  | the third PING with the second | 4.30 (4.31), 5.26 (5.44), 4.65 (5.28); 5, 4, 5 | 0, 0, 0 | 2,199-2,269; 4.83, 4.62, 4.74 | 6.64 (6.98), 9.32 (31.3), 6.75 (7.35) |
  | a floor of 1.5 s | 3.89 (4.02), 3.56 (3.78), 4.08 (4.53); 5, 5, 5 | 1, 0, 0 | 2,193-2,279; 4.63, 4.73, 4.71 | 6.70 (6.87), 6.11 (16.0), 7.21 (7.57) |
  | no floor | 3.38 (3.50), 7.57 (30.0), 3.56 (3.69); 5, 3, 5 | 0, 0, 2 | 2,120-2,280; 4.64, 4.56, 4.78 | 4.52 (4.65), 7.15 (7.57), 8.51 (9.17) |

  In the model's one region a PING's timeout is 0.21-0.28 s, so the floor is what moves SS1: 1.5 s keeps every seed under 5 s
  (3.56-4.08 s) and passes all of SS1's rules at every seed; the two PING candidates end a crash's probe one timeout sooner, and
  their SS1 figures moved as another draw of the world does (at seeds 2 and 3 they are equal: with no loss the two probes end
  alike). Two PINGs floods under loss (about 20,000 false SUSPECTs an hour, a member 16.5-16.7 kB/s: DIR-I2 exceeded, as round 363's
  D3); no floor leaves 2 false DEADs an hour at seed 3 (SW2's 1 exceeded) and SS1's seed-2 crash at 30.0 s (round 365's world, with
  no late answer there: its three SS1 traces are round 369's F = 0 runs'). One crash of the third-PING candidate's SS2 at seed 2 took
  31.3 s (not traced). By the registered rule the third PING with the second and the 1.5-s floor went to dir-emu v27 (11.3).
- **On dir-emu v27 (11.3's round-372 paragraph):** across regions neither of the two reaches D-03's 5 s at every seed; the third
  PING with the second comes nearest (SP3c's members 4.90-5.20 s, SW6 5.02-5.19 s), and the floor of 1.5 s moves little there. The
  model chose by its one region; the emulator measured the cross-region trips.

## 10. Who holds the directory (plan 03's round 03.2; specified 18 Nov 2026 before its code)
*The architecture (plan 03.2's decision): the directory lives in mt-node (the NAT traversal, the sealed sessions, the
DHT client: one network process a device). mt-block keeps reading local folders and checks every card again by its
five steps (DIR-I7), so a fault in mt-node cannot make it take an unchecked card. The folder stops standing in for the
gossip (4a's named shortcut) and becomes the hand-over between two processes on one device.*

### 10.1 The folders and files (all written as NAME.tmp, then renamed over NAME; nothing is ever deleted: a file leaves by a rename)
| Path | Who writes | Who reads | What |
|---|---|---|---|
| `--dir D` | mt-node | mt-node | the node's own directory folder: `dir.lock`, `seq`, `dir.cache`, `hints\`, `pub\` (later rounds: `inc`, `proven`, the day key) |
| `D\dir.lock` | mt-node (held open, exclusive, for the process's life) | mt-node | one device, one node: a second node on the same `D` (or the same `--dir-cards`) refuses to start |
| `D\seq` | mt-node | mt-node | one line: the last sequence used by this key (decimal); written and flushed before the card it numbers leaves |
| `D\pub\FIRST-LAST.card` | mt-node | the owner's tools, the tests | the card the node publishes for that block (what later rounds' gossip carries); `.gone` when it stops |
| `D\dir.cache` | mt-node | mt-node | at most 64 dial hints, one line each `KEYHEX ADDRESS PORT days_seen clean reachable` (m1); at most 4 a network (**v9.5x, 5a.11 (2): the reachable members of its swarms first, never DEAD, LEFT or dropped as silent; v9.5y, 10.8: written by mt-node from that choice, its hints a held block's contacts at once; a damaged file renamed `dir.cache.bad`**) |
| `D\hints\KEYHEX.card` | mt-node | mt-node | the hint's card, kept only to dial it by `dial <card> - hint` (never used as a card: DIR-I12) |
| `--dir-own O` | each mt-block member (`MT_BLOCK_CARD_OUT`) | mt-node | `O\FIRST-LAST.card`: the member's hand-over card, one file a block |
| `--dir-cards C` | mt-node | mt-block's head (`MT_BLOCK_CARDS`) | `KEYHEX-FIRST-LAST.card` (the published bytes, unchanged) and `KEYHEX-FIRST-LAST.route`; leaving: `.card.gone`, `.route.gone` |
| `C\dir.lock` | mt-node | mt-node | as `D\dir.lock` |

### 10.2 The member side (`--dir-own O`, with `--dir D` and `--device-key F`)
- **States of a block's published card:** NONE -> PUBLISHED(seq) -> (re-issued: PUBLISHED(seq')) -> GONE (its
  hand-over file missing, unreadable for 60 s, or expired). GONE is reached by a rename of `D\pub\...card` to
  `.card.gone`; a later hand-over card publishes again with a new sequence.
- **Reading:** every 2 s mt-node looks at `O\*.card`; a file whose modification time or size changed is read (at most
  1,200 bytes) and checked by the five steps (the node's card check of link-path-spec 19: `--dir-kind` and
  `--dir-dmin` are the lab's test switches; the network's minimums otherwise), and **its key must be the
  `--device-key`'s** (else refused, said once a file, nothing published: DIR-I9).
- **The published card** (signed by the device key, which mt-node then holds in memory while it runs):
  fields 1 and 3 copied (the same key and proof); 4 = `dir_seq_next()`; 5 = now and the time to live (below);
  6, 7, 8, 15 copied; 9 rounded (free places 0, 1 or 2 meaning "2 or more", the second byte copied; a change of the
  rounded value is taken at most once in 30 s: the owner's hours do not show to the second, m13); 2 = mt-node's X25519
  public key (the link key the dialer's handshake proves); 10 = ASN 0, region (03.5's rule: 13 + floor(the system's
  standard UTC offset in minutes / 60), 1..27), cluster 0; 11 = the node's public link addresses only (the
  STUN-mapped IPv4 and port; its IPv6 address and the IPv6 socket's port: the mapped6 one when there is one, 18b;
  home addresses never: they go sealed in the link's CANDS); 13 never (03.11 decides the owner's choice: not built);
  14 = the relay offer, only while ~~the node is PROVED (link-path-spec 8d)~~ its last dial-back said REACHABLE within 30
  minutes (03.10, v9.5i: 13.2, DIR-I25); 17 = the
  strangers' relays from the node's own `srelays` (link-path-spec 19a), only on an `--open` member and only when it
  has one; **18 = the door port (u16, new; decided 18 Nov, delegated):** the port a dialer names in `dial CARD PORT`,
  the member's block port (one of its node's open ports: `--open-ports`, or `open-ports` since v9.6n, link-spec 15), copied from the hand-over card's field 11 (its first IPv4 entry, the
  block server's own listening port); 12 and 16 are 03.8's (copied when the hand-over has them); any other type the
  node does not know is copied as it is. At most 1,100 bytes; longer, field 12 is cut to fit, and if still longer
  nothing is published (said once).
- **The time to live:** a published card lives `min(3,600, TTL_MAX)` and is re-issued every half of it. ~~A named
  shortcut until 03.7: `TTL_MAX` 300 s, so 300 s re-issued every 150 s~~ **done 18 Nov (v9.5f):** `TTL_MAX` is 3,600
  (M4, 5b): the published card lives 3,600 s and is re-issued every 30 minutes; nothing else changed.
- **Re-issue:** on a change of field 6, 9 (rounded), 11, 14, 15, 17 or 18, or of field 8 by more than 10% (any of its
  three numbers), at most once in 10 s (after the wait it sends the latest state, m5), and every half time to live. **(v9.6a,
  10.9 (1): a change that adds field 11 or 17 the published card lacked goes at the next 2 s look; every receiver takes it
  inside S-04's 10 s.)**
- **One sequence a key (M5):** `seq = max(last + 1, unix microseconds)`; `last` is read from `D\seq` at the start and
  written (tmp, flush, rename) before the card that uses it is written anywhere. A clock stepped back, two changes in
  one tick or a restart never repeat a number. One key holds several blocks: they share the one sequence.
  `MTD_TEST_CLOCK_OFFSET_S` (a test switch, named so in the code) adds that many seconds to the directory's clock
  (the sequence and field 5's issue time).

### 10.3 The head side (`--dir-cards C`, with `--dir D`)
- **What a head wants:** control lines `dir want MODELHEX FIRST LAST` and `dir drop MODELHEX FIRST LAST` (the 16-byte
  model hash as 32 lower-case hex, the block's first and last layers): `ok` or `bad`. At most 16 blocks wanted.
- **Who sends the wants (round 450's choice, decided under delegation; written here in round 584):** the engine alone, on
  its own control connection. A head (mt-block's head-serve) sends no `dir want` and no `dir drop`: the wants are one set
  (at most 16; 32 cores under a template, 14.4) that the engine uses too (models.status's blocks are the wanted cores),
  and two writers of one set would undo each other (a head's `dir drop` at its end would drop the engine's want of the
  same block); a view also needs time to fill, and only the engine can want a model's blocks before the conversation.
  A head names a block it lacks in its `want` event, and the engine wants it (block-layer-spec 7z's `choose`; program-spec
  72).
- **The view:** the checked cards of wanted blocks (one entry a key and block: M5's key), each checked by the five
  steps, step 5 against the held one (a TWICE: both dropped, said, 03.3's evidence later). 03.5-03.8 fill it from the
  swarms; in this round only the test switch `dir feed FILE` (and `dir unfeed KEYHEX FIRST LAST`, with `MTL_TEST`
  set; named a test switch) puts a card in or takes it out. A card past its time leaves the view.
- **Its route:** for each card of the view with a field 18, mt-node dials it in-process as `dial CARD PORT` would
  (02.15; its own card from `--card`); the answer `ok 127.0.1.x:PORT` gives the route line `127.0.1.x PORT NET OWN\n`:
  NET the member's network as the link sees its address (`a.b` for an IPv4 /16, 12 hex digits for an IPv6 /48:
  `dc_net_of`), OWN 0 (1 only by 03.11's `dir own`, never from field 13). A card without field 18, or whose dial
  failed, gets no `.route` (mt-block then uses field 11: the lab); a failed dial is tried again after 30 s. **(v9.6a, 10.9 (3): a
  card that names no way in is not dialled until a newer card names one; a newer card of a key whose dial waits goes to it.)**
- **The files:** `dir_cards_write()` runs every 0.5 s: a card new in the view (or a new sequence) is written as
  `.card`; its `.route` when its dial answered (again when NET or OWN changes); a card that left the view: both files
  renamed `.card.gone` and `.route.gone` (DIR-I8: within 2 s). A folder that refuses a write or a rename: said once a
  minute, the view kept in memory and written again at the next turn.
- **`dir invite FILE`** (M13's hook): `"DNIV1" | n (u8, 1..4) | n x (length (u16 LE) | card)`; each card's structure,
  signature and time (a hint may be up to 30 days old) checked, its key and first field-11 address kept as a hint in
  `D\dir.cache` (the card in `D\hints\`): `ok N` (hints taken) or `bad why`. 03.5 dials and asks them (`WHO`).
- **`dir status`:** `DIR own=<files> published=<n> view=<n> routes=<n> wanted=<n> hints=<n> seq=<last> clock_off=<s or ->`;
  `clock_off` is the median of (issue time - our clock at arrival) over cards that arrived as a new sequence from at
  least 5 networks; more than 60 s, the log says once "the clock is N s off" (to the owner only, m9: never a check).
- **`dir region next|status|drop MODELHEX FIRST LAST`** (v9.5n): the region step, a wanted block's neighbouring regions'
  cards put in this view beside the core's: 5.1b.

### 10.4 Failure cases
| Case | Seen | Done |
|---|---|---|
| a hand-over card by another key than `--device-key` | the key check | refused, said once a file; nothing published (DIR-I9) |
| a hand-over card that fails a check (cut, forged, weak, expired) | the five steps | refused, said once a file; the block's published card goes GONE when its time runs out |
| the own card file missing or expired | the 2 s look | GONE (`.card.gone`); 03.6's LEAVE or SWIM's DEAD later |
| a clock stepped back, a restart, two changes in a tick | `D\seq` | the sequence goes on from `last + 1` (never repeated) |
| `D\seq` unreadable or damaged | its read | the start refused ("the sequence file is damaged: move it aside") rather than risk a repeat |
| `--dir-own` without `--device-key`, or without `--dir` | the options | the start refused |
| `--dir-cards` folder not writable | the rename fails | said once a minute; the view kept in memory |
| a `.route` port that answers with another key | mt-block's I23 | never used (DC2's rule, unchanged) |
| a card renamed `.gone` and back | the next read | taken again only by its checks (step 5: not older) |
| two mt-node processes on one `--dir` or `--dir-cards` | `dir.lock` | the second refuses to start |
| a published card longer than 1,100 bytes | its size | field 12 cut; still longer: not published, said once |
| the dial of a view card fails | its answer | no `.route`; tried again after 30 s |
| an invitation cut, more than 4 cards, a bad card | its parse | `bad why`, nothing of it kept |

### 10.5 Invariants
- **DIR-I7** mt-block never takes a card it did not check itself.
- **DIR-I8** a card leaves a head's folder within 2 s of leaving its mt-node's view.
- **DIR-I9** one device publishes under one key, signed by one program (mt-node), with one sequence a key that never
  repeats (across restarts and clock steps).
- **DIR-I12** (03.5's, begun here) a cache entry is a dial hint only: its card is never put in a view.

### 10.6 As built (18 Nov, mt-node v9.5a: tools\mt-link\out\mt-node-v95a.exe; patch tools\mt-link\patches\v95a-dirlocal.py)
As above, in mt-node only: `--dir`, `--dir-own`, `--dir-cards`, `dir_seq_next` (and its pure step `dir_seq_step`),
`dir_own_tick` (every 2 s), `dir_pub_build` (the published card), `dir_cards_write` (every 0.5 s), `dir_tick`,
`dir_control` (`dir want | drop | invite | status`, and the test switches `dir feed | unfeed`), `dir_lock`, the test
switch `MTD_TEST_CLOCK_OFFSET_S`, the selftest's DL line. Field 18 (`F_PORT`) is new in tools\mt-dir\mt-card.h (its
parse checks its size: 2). mt-block's half (the `.route` read, `cards_poll_ms`, the removed card's candidate) is the
block helper's (tools\mt-block, not touched here). Not built here (named): the in-process hand-off of the
directory's datagrams (user 1) to the core (03.5's glue), the clock's median from the swarms' cards (only `dir feed`
gives cards now), the owner field (03.11), field 12 (03.8). Tests written, not run: tools\mt-dir\test\test_dirlocal.py
L1-L4.

### 10.7 A relayed route is marked (mt-node v9.5o; the audit of 19 Nov 2026, finding 5; specified 19 Nov before its code)
- **The gap.** The network-core plan (4.1) forbids a relay in chains; decision 87 keeps the relay for the last resort;
  link-path-spec 8b says a member reached only through a relay is chosen less by heads. mt-node wrote a `.route` for a
  relayed session too, with its relay's /16 as NET and nothing else to tell it from a direct one, and mt-block took it
  as any other route: a chain's rows could run through a third device with no sign of it.
- **The rule.** The route line gains a fifth token while the link carries that member's packets through a relay:
  `127.0.1.x PORT NET OWN relay\n` (a direct member's line keeps its four tokens). "Through a relay": the session's
  nominated path is a relay's virtual address, or no path is proven and its address is one (the link's own test,
  `is_virtual`). The mark follows the session: looked at every 0.5 s with the files (10.3); a change (the link went off
  the relay when a direct path was proven, decision 87, or fell back to it) rewrites the `.route` (NAME.tmp, then
  renamed) and is said once in the log. NET stays the relay's /16 while relayed (named in 03.8), the member's own /16 or
  /48 once direct. `dir status`'s DIR line counts `relayed=`. (v9.6a: the directory's own caps count a relayed key by 5c.10;
  the `.route`'s NET is unchanged.)
- **What mt-block must read (the block helper's half, owed; tools\mt-block is not mt-node's):**
  1. `route_parse` takes four tokens, or five whose fifth is exactly `relay` (anything else in a fifth place, or a
     sixth token: refused as now); `CardRoute` gains `relay` (true with the fifth token).
  2. A relayed member is the last resort for a chain's hop (core plan 4.1, decision 87): the head chooses it for a block
     only when no direct member of that block can serve, and ranks it after every direct one (8b); a chain that had
     to take one says so once in its events (`ROUTE relayed`), as a hint for the operator.
  3. The `.route` is read again whenever it changes (`cards_poll_ms`, as for OWN): a member whose route lost the mark is
     a direct member from then on; one that gained it is moved off the hop at the next step when a direct member exists.
  4. Its selftest's route lines: the two five-token forms (`... 0 relay`, `... 1 relay`) taken with `relay` true, and
     `... 0 relays`, `... 0 relay x` refused.
- **Until mt-block reads it (v2.104 and earlier):** its `route_parse` refuses a five-token line ("not four tokens"),
  says so once, and falls back to the card's field 11, which a member reached only through a relay does not answer: a
  relayed member is then not used by chains at all (the core plan's "forbidden in chains", stricter than decision 87's
  last resort). Direct routes are unchanged. Named: the interim behaviour, until the block helper's half.
- **Failure cases:**

  | Case | Seen | Done |
  |---|---|---|
  | a member reached only through a relay | the session's nominated path (virtual) | its `.route` carries `relay` |
  | the link goes off the relay (a direct path proven) | the next 0.5 s look | the `.route` rewritten without `relay`, its NET the member's own |
  | a direct member's link falls back to the relay | the same look | the `.route` rewritten with `relay` |
  | the session is gone (closed, DOWN) | no session | the route kept as last written (the dial is tried again only when the route is empty, 30 s); named |
  | `dir own` changes OWN on a relayed route | the 03.11 tick | the line rebuilt from its parts: `relay` kept |

- **Invariant DIR-I40:** a `.route` names a relayed member as relayed: a route without `relay` is never written for a
  session whose packets go through a relay at the time of writing, and the mark is right again within 0.5 s of a change.
- **Tests (written 19 Nov, NOT RUN: gathered for the end):** mt-node's selftest RR (the line with and without the
  token; OWN rebuilt with the token kept; a session whose nominated path is a relay's is relayed, a direct one is not,
  one with no proven path judged by its address); tools\mt-link\test\test_strangers.py's NEW ST9 (ST2's two symmetric
  homes and the member's relay; the head's mt-node with `--dir` and `--dir-cards`, `dir want` the member's block and
  `dir feed` its card (field 18 its door port): within 40 s the `.route` is five tokens ending in `relay`). Not
  written (named): the mark taken off when the link leaves the relay (it needs routers that open mid-run). **Written since: ST9b
  (round 432; tools\mt-link\test\natbox.py's --open-file opens both routers, eim and eif, once ST9's .route says `relay`): run
  ten times in round 435 (27 Nov, mt-node v9.6s), 10 of 10: the relayed .route 4.8 s after the feed, four tokens 0.5 s (eight
  runs) or 1.0 s (two) after the opening (round 432's first run failed only on a clause its frame cannot hold, the NET: relay
  and home one /16 here).**
- **As built (19 Nov, mt-node v9.5o; tools\mt-link\patches\v95o-relayroute.py):** `dir_route_line`'s fifth argument,
  `dir_relayed(Session)`, `DirView`'s `r_ip`, `r_port` and `relayed`, `dir_route_mark` (every 0.5 s in
  `dir_cards_write`, before the files), the OWN loop rebuilt from the parts, `relayed=` in DIR, the selftest's RR line.

### 10.8 The cache written from the swarms, and read as a held block's contacts (mt-node v9.5y; decision 192; round 343's helper, 20 Nov 2026; G.27 (p); specified before its code)
- **The gap (G.27 (p), read from mt-node v9.5x's code).** mt-node wrote `D\dir.cache` only from invitations (`dir invite`,
  10.3): 5a.11 (2)'s choice (`cache_hints`) was built in the protocol and called by nobody. Its hints reached a core only as
  known devices, asked `WHO` when a search runs (5.1); a held block's core took its contacts one search entry at a time
  (5.1's `join_step`: the first at once, the next when it is silent 5 s). So 5a.7's three JOINs, 5a.10 (4)'s card to eight
  contacts and 5a.11 (1)'s reachable-first order acted on one contact at a time in mt-node, while the emulator's members
  hold 8 cached contacts at once (11.2, v18): D-01's fix at 20% mute was proven in the emulator only.
- **The rules.**
  - (1) **The writer.** mt-node writes `D\dir.cache` 60 s after its first held block's core was made, then every 10 minutes,
    and at `quit` before its goodbye, each time only when its text changed: (a) the members of its held blocks' swarms that
    5a.11 (2) chooses: every held core's `cache_hints` (a fresh member card held, never our own key, never a key held DEAD
    or LEFT or dropped as silent there), merged: the reachable ones (field 14) first, each class in the order of
    BLAKE2b(`"DNILE-CACHE1"` | our key | the key), at most 4 a network, 64 in all, a key in two of our swarms once; the
    network is the hint's address's (its card's first field-11 address: the /16 of an IPv4 one, the /48 of an IPv6 one), as
    an invitation's hint is capped (10.3); (b) then, while room is left, the hints it held before (an invitation's, an
    older run's) in their order, under the same caps, none that a held core holds DEAD, LEFT or dropped as silent, never our
    own key. A line is `KEYHEX ADDRESS PORT days_seen clean reachable`: days_seen the UTC days its card was seen fresh
    (`D\weights`, 3a.3), clean its trust file's clean checks (0 without one), reachable its card's field 14. Each swarm
    hint's card goes to `D\hints\KEYHEX.card` (the member's fresh card from the core's store), written again only when its
    bytes change; a hint that leaves the cache keeps its card file (one file a key ever cached: named). An invitation's
    hint now takes its card's field 14 as its flag (v9.5x wrote 0).
  - (2) **A held block's contacts from the cache.** When a block becomes held (before its own card is handed to its core)
    and every 60 s with the known devices, mt-node gives the core as contacts the cache's hints whose card
    (`D\hints\KEYHEX.card`, read whole, its key the line's, issued at most 30 days ago: 02.15's hint) is of that block
    (field 6 names it, or a run holding the core's unit: 14.2's rule), each with the line's flag and its network (its
    card's field 11, as a card's): the core takes them at once, as the emulator's members do (5a.7's three JOINs, 5a.10
    (4)'s card to eight, 5a.11 (1)'s order). Every hint stays a known device, asked `WHO` when a search runs (5.1,
    unchanged). **Since v9.6s (round 431; open item G.27 (x)): an invitation's hints at once.** Before, the cores took the
    cache's hints only when a block became held (or a want's core was made) and at the 60-s tick, so a device invited right
    after its start waited up to 60 s for its first JOIN. Now a `dir invite` that took at least one card (`ok N`, N >= 1)
    makes the next core tick (0.1 s at most) give every core what the 60-s tick gives (the link partners as known devices,
    the hints as known devices with their cards, a held block's contacts from the cache); the 60-s tick keeps its own time.
    A held block's lone member then JOINs its new contacts at its next tick (5a.7's three at once, reachable first); a head's
    core holds them as known devices at once, asked `WHO` at its search's next ASKING (5.1, unchanged: named, a head's
    search runs when it has no source). An invitation that took none (`ok 0`, `bad: ...`) changes nothing at once.
    **NEW DIR-I69:** a card an invitation took is a contact of every held core of its block, and a known device of every
    core, within 0.2 s of the `ok` (within the cores' own bounds: 64 known devices, the contacts' cap). Tests: the selftest's NEW line `invitation and the door's partner IA` (the tick's due
    rule: at once after an invitation, then 60 s again; none after an invitation that took nothing); NEW
    tools\mt-link\test\test_invite.py IV1 (two members of one block, no DHT: Y invited with X's published card 3 s after
    its core is held, both in each other's active view within 5 s of the `ok`; v9.6r: at the 60-s tick, the measure), IVF
    (IV1 ten passes: the timing part), IV2 (directory-spec 5a's m2 as built: Y's incarnation `inc=` the same before and after
    its JOIN, `D\inc` the same number; Y started again: one more).
    **As built and run (round 431, 27 Nov 2026; mt-node v9.6s, tools\mt-link\out\mt-node-v96s.exe (-Repro, rebuilt the same
    bytes), sha256 32e7f29e81fcd74d02ebc91bf23a7d2ca5f07fd38b7596edaa645acd6c0e34a9; tools\mt-link\patches\r431-node.py):**
    `dir_know_now` (set by `dir_invite` when it took a card) and `dir_know_due` (pure) in `dir_core_tick`; the selftest's IA.
    test_invite.py (results\r430-r449\r431): IV1 both active views 0.31 s after the ok, IVF 10 of 10 in 0.28-0.42 s, IV2 inc 1
    before and after the JOIN, `D\inc` 1, then 2 and 2; on v9.6r (the measure) 55.3 s (the 60-s tick).
    A hint's card is a dial hint only (DIR-I12): dialled (`dial <card> - hint` when past its time), never put
    in a view; the contact's card enters the view only by its own NEIGHBOR or GOSSIP, checked by the five steps (DIR-I38).
  - (3) **A spent cache searches.** A member alone that has JOINed each of its contacts once since its start (none took it,
    its JOIN's wait over) and holds no passive key searches (5.1: the `WHO`s, then the DHT) as one with no contact does;
    its contacts stay in its lone fan's turn (three every 5 s, reachable first) and the search's entries join them. Before,
    a member with any contact never searched: a cache whose every member had gone kept it alone for good.
  - (4) **No cache, as before:** the search's entries, one at a time (5.1's `join_step`).
- **What an old, a missing and a damaged cache do.**
  - An **old** `dir.cache` (v9.5a-v9.5x: invitations' hints only, every flag 0) reads as before, line by line. Each hint
    whose card is in `D\hints\` and of a held block becomes a contact of that block's core with flag 0 (no reachable
    contact: v9.5w's contacts' order); the others stay known devices only (`WHO`). The first write (60 s after the first
    held core) puts the swarm's members first and keeps the old hints after them while room is left.
  - A **missing** `dir.cache` (a new device, a folder moved): no hint; a held block searches (5.1) and takes its entries
    one at a time; the first write makes the file.
  - A **damaged** one: a line that does not read as six fields (a 64-hex key, an address, a port 1-65535 and three
    integers), and every line after the 64th good one, is skipped; when one was skipped the file is renamed
    `dir.cache.bad` (over an older one: a file leaves by a rename, 10.1) and the log says once how many lines were kept and
    skipped; the kept hints are used and written back at once (a node that holds no block writes no other time). A hint
    whose card is missing, cut, of another key, of another block or older than 30 days is a known device only (`WHO`, as
    before), never a contact.
- **What it costs.** One file of at most 64 lines (about 6 KB) and at most 64 card files (about 700 bytes each), written at
  most every 10 minutes and only when changed; nothing on the wire beyond a lone start's JOINs and card datagrams (5a.7,
  5a.10), now to the cache's members at once.
- **Failure cases:**

  | Case | Seen | Done |
  |---|---|---|
  | a restart within the hour | the cache's swarm hints, reachable first | a lone start JOINs three of them and sends its card to eight at once (D-01's world) |
  | every cached member gone (a device off for weeks) | each contact JOINed once, nobody took it | the search (5.1) as with no cache; the cache rewritten from the swarm 60 s after |
  | a cached member whose card is past its time | 02.15's hint | dialled as a hint, 30 days at most |
  | a hint card of another block (a member holding two blocks; an invitation for a head) | field 6 | a known device only for that core |
  | a key in two of our swarms | the merge | one line; its card of one block (named: a contact of that block's core only, a known device of the other) |
  | a cache line whose card file is missing | the read | a known device only (`WHO`) |
  | a damaged cache | its parse | the bad lines skipped and counted, the file renamed `dir.cache.bad`, said once |
  | more than 64 hints, or 4 of one network | the caps | the swarm's reachable members first by BLAKE2b, then its others, then older hints |
  | an invitation's hint while the device holds blocks | the merge | kept after the swarms' members while room is left |
  | a folder that refuses the write | `dir_write` | said, the hints kept in memory, tried again at the next write |
  | a cached member that is a mute | its JOIN and card | as any contact; the other contacts carry the card (5a.11 (1)), the ask drops it (5a.12) |

- **Invariants:** **DIR-I56 restated over the file:** `dir.cache` holds no key a held core holds DEAD, LEFT or dropped as
  silent, never our own key, at most 4 a network and 64 lines; a member of a held swarm is left out only when its network
  has 4 lines already or 64 are in, a reachable one before any that is not, and every swarm member before any older hint;
  NEW **DIR-I59:** a held block's core is given as contacts, at once and before its own card, exactly the cache's hints
  whose card is of its block and at most 30 days old; a member alone that has JOINed each of its contacts once searches
  (5.1); a hint is never put in a view (DIR-I12).
- **Tests (written 20 Nov):** mt-node's selftest CF (mt-node's glue: the writer's choice from two cores' candidates and three
  older hints: reachable first by BLAKE2b, 4 a network by the hint's address, 64, a key in two swarms once, an older hint
  after them and none held DEAD; the reader: three good lines, two damaged ones skipped and counted; a hint card of block A
  given to A's core with its flag and network, which then JOINs its reachable contacts first, and not to B's) and CS (the
  protocol's (3): a member alone whose four contacts never answer starts its search after JOINing each once, and not
  before): CS WRONG on v9.5x's headers; the emulator's cases unchanged in this part (its members held 8 cached contacts at
  once since v18, 11.2), their worlds moved by (3); test_dirnet N1-N3 on the final mt-node (owed, tests owed 101); no case
  of tools\mt-link\test reads `dir.cache`.
- **As built (20 Nov, mt-node v9.5y; tools\mt-link\patches\v95y-contacts.py, v95y-cache.py):** dir-proto.h: `contact(k, reach,
  hint_card, net)` (the card kept in `known_card_` to dial it, the network in `contact_net_`, read by `fan_order` when no
  session or card names one), `contacts_tried`, `search_need`'s spent cache, `spent_selftest` (CS); mt-node.cpp:
  `dir_cache_text` (written only when changed), `dir_cache_line`, `dir_cache_parse`, `DirHintCand`, `dir_cache_choose`,
  `dir_cache_load` (the damaged file renamed `dir.cache.bad`, said once, the kept hints written back), `dir_hint_addr`
  (`dir_hint_add`'s address, its flag now the card's field 14), `dir_card_net`, `dir_hint_of`, `dir_contacts_give`,
  `dir_core_contacts` (in `dir_core_know` and before `set_own` in `dir_core_own`), `dir_hint_card_w`, `dir_cache_write` (and
  at `quit`, before the goodbye), `dir_cache_tick` (in `dir_core_tick`), the selftest `cf_selftest` (CF). No wire change.
  Not run here (named): a real mt-node's cache across a restart (test_dirnet's N1-N3 with a second start is the case to
  write; tools\mt-dir\test\test_dialback.py writes the cache by invitations but is eight processes behind natbox homes and
  a timing case, not run beside the block helper's runs).
- **In the emulator (round 878, dir-emu v48h; tests owed 308).** Up to dir-emu v48g, D-06's and P44's members held the world's
  draw of 8 reachable contacts (11.2, v18) for the whole run, kept across every restart, and their DHT never answered: this
  section's cache and (3)'s search were mt-node's only. `--host-cache 1` gives each member a host that writes and gives the
  cache by (1) and (2), a return being a new process's core; `--world-dht 1` turns the case's DHT on, so (3)'s search finds
  entries. **Decision 273 (3 Dec 2026):** the reference world takes the host's cache, so `--host-cache 1` is dir-emu's
  default from v48k (round 891) and `--host-cache 0` keeps the old world for comparisons. `--world-dht 1` stays an option
  (11.3, round 878).

### 10.9 A card that names no way in is never dialled, and the first way in travels at once (mt-node v9.6a; decision 196; round 351's helper, 20 Nov 2026; G.27 (ac); specified before its code, restated twice by its own runs)
- **The gap (round 349's run, results\r349\dirnet-103344, and the code).** mt-node publishes a member's card at its first 2 s
  look (10.2), before its STUN mapping (field 11) and before a relay holds its welcome (field 17, link-path-spec 19a): in round
  349 every member's first card after its start had neither, though both were known within the second. The change that adds
  them waits m5's 10 s (10.2's re-issue), and every receiver drops a newer card of a key issued less than 10 s after the one it
  holds (3a.5's S-04, 5b), so that card was the newest for about 10 s. A head that held it dialled it for its `.route` (10.3)
  with nothing to knock and no relay to ask ("0 addresses and 0 strangers' relays from its card"), waited 19's 20 s for "err
  not reached", and dialled again 30 s after its first try, although the newer card with both fields had come about 10 s after
  the start: every head's routes came 31-37 s after the eight started, against N1's 20 s. The directory's short contacts
  (`dir_dg_send`) dial such a card the same way (20 s, then LP-X3's 15-25 s).
- **The rules.**
  - (1) **The first way in travels at once (the member, 10.2; every receiver, 3a.5 and 5b).** The first card goes at the first
    look, as before (its swarm and its own core need it: a member is a member from its start, 5a). A change that gives the
    published card a field it lacked among 11 (its public addresses) and 17 (its strangers' relays) is re-issued at the next 2 s
    look, not after m5's 10 s; every other change keeps m5's 10 s. **S-04 restated:** every receiver also takes, inside the 10 s,
    a newer card of a key and block that adds field 11 or 17 the card it holds lacked (the core's card carries `ways`: bit 0 its
    field 11, bit 1 its field 17). Each such gain once: the card held then names that field, so a liar that drops a field and
    adds it again gets at most two cards a 10 s, where it had one. A start so publishes its first card at once and the card with
    its way in at the next look (about 2 s), which every member takes and spreads as any newer card (5b).
  - (2) **A card that names no way in for this node is never dialled** (the link: link-path-spec 19c (1)). Its way in: an IPv4
    address of field 11 with an address and a port, an IPv6 one when this node has IPv6 (link-path-spec 18b), or an IPv4
    strangers' relay of field 17 whose key is neither ours nor the member's. A `dial` of such a card while no session of its
    link key exists answers at once "err not reached (its card names no address and no relay we can use)": no session, no map,
    no 20 s.
  - (3) **The route waits for a card with a way in (10.3).** A view card that names no way in, while no dial of its link key
    exists, is not dialled: no 30 s gap starts, and the log says so once a sequence. The first newer card of that key naming
    one is dialled at once (the gap counts from the last dial made). A newer card of a key whose route dial waits goes to that
    dial (link-path-spec 19c (2): the waiting session takes the card's ways in that it lacks). The short contacts likewise: a
    datagram for a key whose newest card names no way in, with no session of it, waits in the queue (20 s, as for a session
    being made) and nothing is dialled, so a later datagram dials from the newest card; a datagram for a key whose short dial
    waits gives that dial the newest card (19c (2)).
- **Not taken (decided, delegated: decision 196), two of them built first and refused by their own runs.** (a) **The change
  that adds the way in re-issued at the next look, S-04 unchanged** (this round's first build, renamed aside as
  mt-node-v96a-first-build.exe): every receiver dropped the card by S-04, and every head got it with the next SYNC, about a
  minute later (results\r351\dirnet-110851: N1 failed, routes 60-120 s after the start). (b) **The first card held until it
  names its way in, 5 s at most** (the brief's first candidate; the second build, renamed aside as
  mt-node-v96a-second-build.exe): the first card carried both fields (0.25 s in the frame with a relay:
  results\r351\dirnet-111802, 5 of 5), but while it waits the member is no member (its core is a head's, or none): the others' JOINs to it
  are refused (`nb_refused`), and where no relay answers it waits the whole 5 s: test_disk's node 0, the first of its chain of
  invitations, never joined (results\r351\disk-112155-F, 0 of 3). A member must be a member from its start (5a, DIR-I59: a
  restart's contacts at once). (c) **A dial with no way in that waits for a newer card instead of ending:** it holds a
  session, a map and a place for nothing; ending at once and dialling at once when the card comes takes the same time with
  no state. (d) **A dial that reuses the address of a live session of that key** (round 349's named idea: a member's own
  short contact to the head shows where it is; round 439, G.27 (ah): what it costs is a dial to the card's ways while a fresher
  address is known, bounded by the member's card re-issue at an address change, 10.2, within its 10 s): a link change of its own (a stranger's address is never sent anything beyond
  its own packets' credit, DC-I6, and our dial's first message from our first socket is not that session's path); named,
  G.27 (ah).
- **What it costs.** One more card a start at most (the re-issue with fields 11 and 17, inside S-04's 10 s), spread once
  through the swarm (5b); a liar's cards at most two a 10 s; nothing on the wire for a card that names no way in (before:
  knocks to nobody, a map and a place for 20 s). Named: a receiver older than v9.6a still drops that card until a SYNC (60 s)
  or the member's next card.
- **Failure cases:**

  | Case | Seen | Done |
  |---|---|---|
  | a start: the STUN answer and a relay's welcome within 2 s | the first card has neither; the next look | the card with fields 11 and 17 about 2 s after the start, taken by every receiver (S-04 restated) |
  | the welcome after the next look | field 11 at the next look, field 17 later | field 17 at the look after it, taken too (a second gain); at most three cards in the first seconds |
  | a start with no relay in reach (an open member) | field 17 never comes | the card with field 11 at the next look |
  | a STUN that never answers and no relay | every card names no way in | never dialled by a head; it reaches others by its own dials and its sessions carry the directory's datagrams (named) |
  | a first card with no way in reaches a head | no way in | not dialled, said once; its route waits |
  | its next card names one (about 2 s later) | newer, a way in, taken inside S-04 | dialled at once |
  | a card with field 17 comes while a dial from field 11 only waits | a newer card of a key whose dial waits | the waiting session takes the relays (19c (2)); its 20 s count again, once |
  | it comes after that dial failed | the 30 s gap of that dial | the next dial in turn (named: a dial that failed for want of the relay waits up to 30 s) |
  | an IPv6-only card at a head with no IPv6 | no way in for this head | not dialled by it (a head with IPv6 dials it) |
  | a card whose only relays are ours or the member's own key | no way in | not dialled |
  | a key whose short contact is up already | a session of its link key | the route's dial goes (its map added to that session, 19), whatever the card names |
  | a liar dropping field 11 or 17 and adding it again | each gain | taken once a gain: at most two cards a 10 s |
  | a liar re-issuing every second with new addresses | newer cards, no gain | dropped by S-04 as before; a dial that waits takes only a card it was given; no new dial before the 30 s gap (10.3) or LP-X3's 15-25 s |
  | a receiver older than v9.6a | its S-04 | the card with the way in dropped until a SYNC or the next card (named) |
  | a member restarted while a head holds its old card (with fields 11 and 17) | its first new card, newer, no way in | not dialled (a dial from the old card that waits keeps its ways); the next card, about 2 s later, dialled |

- **Invariants:** NEW **DIR-I61:** a head never dials a card that names no way in for it while no session of that link key
  exists; a card naming one that comes when no dial of its key waits is dialled within 0.5 s once 30 s have passed since its
  key's last dial (at once when no dial was made); a newer card of a key whose dial waits is given to that dial. **10.2
  restated:** a change that adds field 11 or 17 to the published card is published within one 2 s look; every other change at
  most once in 10 s. **S-04 restated (3a.5, 5b):** a receiver takes inside the 10 s a newer card that adds field 11 or 17 the
  card it holds lacked, and no other newer card but by SYNC.
- **Tests (written 20 Nov):** mt-node's selftest WI (no socket: the way in of five cards; a short dial of a card with none
  answered at once with no session, WRONG on v9.5z's dial, which made a session and waited 20 s; a newer card of a key whose
  short dial waits adds its address and its relay to that session and renews its 20 s once, WRONG on v9.5z's, which added
  nothing; the re-issue due at the next look for a change adding field 11 or 17 and after 10 s for any other, WRONG on
  v9.5z's 10 s; S-04's `rate_take` taking a card that adds field 11 or 17 the held one lacked inside the 10 s and no other,
  WRONG on v9.5z's, which took none; the route's dial not made for a card with no way in and no session, WRONG on v9.5z's);
  test_dirnet NEW N1b (after the eight's second start every published card holds fields 11 and 17 within 5 s of its node's
  start, every `--dir-cards` holds that card of every other node within 6 s of the latest start, and no node's log shows a dial
  from a card with 0 addresses and 0 relays) and N1 itself (routes within 20 s); dir-emu v21's non-hostile list at seed 1
  (its stand-in cards name both fields: no world meant to move).
- **As built (20 Nov, mt-node v9.6a, dir-emu v21; tools\mt-link\patches\v96a-rate.py, v96a-way.py, v96a-emu.py):** dir-proto.h's
  `Card::ways` and `rate_take` (S-04 in `card_in`); mt-node's `dir_card_fill` fills `ways`; `dc_ways` (the way in, counted as
  the dial reads a card), `dc_dial_go`'s answer at once (`noway=` in the DIAL line), `dc_dial_more` (a waiting dial takes a
  newer card's ways in; `newer=`; the session's `dc_renewed`), `dir_way_new` and `dir_reissue_due` (10.2's re-issue),
  `dir_route_due` (the route's dial), `dir_take`'s hand-over of a newer card to a waiting dial, `dir_dg_send`'s two rules, the
  selftest WI. No wire change (the card's bytes as before; the receivers' rule changes).

### 10.10 A private device's cards (mt-node v9.6l; O-R1's mt-node half, member-offer-spec 18; round 384's helper, 26 Nov 2026; specified before its code)
- **What was wrong (v9.6k):** the offer's `public` (member-offer-spec 18; mt-block v2.142) shuts a member's door to strangers'
  heads, but mt-node read nothing of it: a private device's published card still went into its swarms (its JOIN, the gossip,
  its announces at the meeting points while reachable, its answers to Qs and WHOs) and its relay still served others
  (link-path-spec 8d, 19a). A stranger's head saw the card and knocked, to be answered as by a full member: nothing served,
  the device seen (member-offer-spec 18's named gap). Decision 168 (1): no sharing means no public network, own devices and
  friends only; decision 181: a device with the disk as memory serves no stranger.
- **How the node learns it: the offer file it already reads** (`--offer FILE`, the profile's `{data}/keys/device.key.offer`;
  12b's `share_mb` and 15.1's `load_on_ask` come from it), with the key, the default and the rules mt-block's member reads it
  by (member-offer-spec 12 and 18), so the device's two programs never take two answers from one file (PRV-I4):
  - the file read every 0.5 s (at most 4 KB) and taken when its bytes changed;
  - an offer is one JSON object (its first and last characters that are not blank are `{` and `}`) with `"v":1` and a
    `"seq"` of 0 or more; anything else is damaged;
  - `"public"`: absent, or the literal `true`: public; the literal `false`: private; any other value (a number, a string,
    null, `truex`): private, said once (member-offer-spec 18's PUB-I7: a damaged value never opens the device);
  - a damaged file: the last good offer kept, said once until a good one is read; a missing or unreadable file: nothing
    changes; a `seq` lower than the held offer's: ignored, said once; the held `seq` again: nothing changes (an offer is taken
    by its sequence, as mt-block's watch takes it);
  - at the start the file is read once, before the loop; no `--offer`, no file, or a damaged file at the start: public.
    Named: this is mt-block's member's rule at its start too (its watch starts from no offer); the engine writes the file by a
    rename, never in place, so a damaged file is the engine's own fault.
  - **Why the file, and not a start option with a control command (the guidance given):** the engine is the offer's one
    writer (program-spec 7.2) and the profile gives the file to mt-node already; one byte read by both programs by one rule
    cannot disagree, a start option beside the file could; a change needs no restart and no new command on the control port
    (one more command to guard, and a second writer of one fact); the status says what the node holds (below), so the engine
    can check that it took it.
  - **A file is changed when its bytes are (v9.6r, round 430; open item B.52 (d); FS-I1).** The offer's other two keys
    (`share_mb`, 12b; `load_on_ask`, 15.1) and the other files the directory reads again at a change (`D\parts.txt`, 12b;
    `D\disk.txt`, 15.1; `D\units.txt`, 14.1; the update folder's `root.json` and `timestamp.json`, update-trust-spec 4d) were
    judged changed by their time in whole seconds and their size (v9.5l-v9.6q), so a second change of the same size within one
    second, or a file replaced with its time kept (a copy that keeps it), was missed until the next change. Now each is judged
    by its bytes: at each of its looks (the adviser's every 1 s, the disk list's with it and at a card's building, the units'
    every 2 s, the update folder's every 2 s) the file is read, at most 1 MiB (the largest of its readers' caps), and a 64-bit
    FNV-1a of its bytes and its size is compared with the last look's; a missing or unreadable file is -1 as before. `public` is
    read by its bytes every 0.5 s as before.
  - **FS-I1:** a reader of these files takes every change of their bytes at its next look, whatever the file's time says.
    Failure cases: a file over 1 MiB (its first 1 MiB and its size judged; no reader reads more); a change and a change back
    between two looks (nothing to take: the bytes are the last ones read); two 64-bit signatures alike for other bytes (once in
    about 2^64). Tests: the selftest's SM line (two contents of one size give two signatures, one content one, never negative);
    NEW tools\mt-link\test\test_filesig.py FS1 (a running `--dir` node with `--offer`: `share_mb` 1111, then 2222 in a file of
    the same size whose time is set back to the first's: the status's DIRADVICE `share_mb=2222` within 3 s), FS2 (`load_on_ask`
    0, then 1 the same way: DIRDISK `load_on_ask=1` within 3 s); on v9.6q (`--old`) both keep the first value (the measure).
- **States:** PUBLIC (the default) and PRIVATE; each edge is taken at the look that read it (within 0.5 s of the file's
  change) and said once.
- **While PRIVATE:**
  1. **No swarm.** The published cards (10.2) are handed to no core: no JOIN, the card in no swarm's gossip, no announce at
     any meeting point (5.1), no answer to a Q, no WHO answered with it by a core. A core the device held says its goodbye
     (5a.5's LEAVE, to its active view, its observers and the heads that measured it) and stops holding, as when its hand-over
     card goes; the members and the heads drop the card by 5a.5's rules. `D\pub\` is still written, issued again and turned
     `.gone` as 10.2 says: it is the device's own hand-over to its owner's program, which nothing in the network reads.
  2. **Its relay serves no one** (link-path-spec 19a's note): link-path-spec 8d's OFF with the reason `private`, as when the
     offer is off (RM1): not announced on the DHT, no key answer, registration, welcome held, introduction or packet carried
     for others; no field 14 in its cards; no STUN answer for the members (link-path-spec 22b). Its own sessions still use the
     relays of others: its client side does not change.
  3. **The friends' path, as far as mt-node goes today.** The owner's devices and his friends are, in the program, the
     device's link partners (program-spec 10.4: "after the code's exchange the two are link partners"; 10.7: "the two owners'
     nodes become link partners"; in the lab, a role in `--peers`). A WHO (5.1) that comes over a session with a link partner
     by key and names a block one of its published cards would be handed to (its run's cores, 14.3) is answered with that
     card: one WHO_CARD, at most once a second an asker, before whatever a core of its own answers; the partner's head takes
     it as an entry (its log says so). A WHO from anyone else (a partner by card: a stranger who dialled it, a hint, a head it
     dialled) is answered as by a device that holds no such block: one WHO_CARD of length 0 when no core of its own observes
     that block (the answer for a block it neither holds nor wants), else its observing core's answer, which never holds its
     own card.
     **Named, owed: the friends' path's other half.** A head's view holds only the cards its sources list in a TOP (5c: "every
     key of a TOP list it holds"; C1, DIR-I19), and a private device is no one's source; and a route is dialled to no link
     partner by key (link-path-spec 19: "that key is a partner already"). So no head puts a private device in its view, its
     owner's and his friends' heads included: their chains cannot choose it through the directory. Its link partners still
     reach it by their sessions and their own maps, and whoever holds its card by a dial by card. In the release there are no
     link partners by key yet (the profile leaves `--peers` out; the owner's devices pair by the owner key, 3b, and meet as
     members of the public directory, `dir own` marking them; the friends' list is not built), so until the friends' path
     reaches the head's view a private device works for its own head and its lab partners only. Round 384's report proposes
     that path. **Specified and built in v9.6m: 10.11** (a trusted device's card straight into a head's view, found by a
     sealed record on the DHT; the WHO answer above is unchanged).
  4. **What stays:** its link partners by key and their sessions; its own dials as a head (its day card as F_CARD to the
     members it dials: a head asking, no card offered to the network); a dial by card to it from whoever holds its card
     (link-path-spec 19's brake as before; a stranger's head is answered by mt-block as by a full member: member-offer-spec 18,
     PUB-I2); its welcomes at its own relays (19a's member side: only a holder of its card can name it there); its observer
     cores (its owner's head asking); `dir own` (3b).
- **PRIVATE -> PUBLIC:** every published card is issued again at the next 2 s look (a new sequence, its fields as they are
  then) and handed to its cores: its swarms JOINed again, its announces as 5.1 says; the relay from OFF by 8d's path (a
  TRIAL first). Nothing of the PRIVATE time is kept.
- **What the node shows:** the status line `OFFER file=on|off public=1|0 seq=N bad=0|1 old=N who_friends=N who_others=N`
  (`bad` while the file is damaged or its `public` is neither true nor false, as mt-block's state line's `bad`, block-layer-spec
  8j; `old` the older offers ignored; the WHOs answered with the card over a partner's session, and those answered as for no
  such block, while PRIVATE); the relay's line `relay: OFF (private)` and its EV1 event `relay`, `state` "off" (link-spec 12,
  its form unchanged). Its log (the owner's, never a key): `OFFER: public false: the device leaves its public cards (no
  swarm, no meeting point, no Q nor a stranger's WHO answered with its card) and its relay serves no one; its link partners by
  key still get its card (directory-spec 10.10, O-R1)`; `OFFER: public: its cards go to their swarms again and its relay by its
  offer (directory-spec 10.10)`; `OFFER: "public" is neither true nor false: read as false (member-offer-spec 18)`; `OFFER: the
  file is damaged: the last good offer kept`; `OFFER: an older offer was put back (seq N, seq M held): ignored`; once a card,
  `DIR: the published card of A-B is handed to no swarm (private): its owner's offer says public false (directory-spec 10.10)`.
- **Failure cases:**

  | case | what is seen | what the node does |
  |---|---|---|
  | no `--offer`, or no file at the start | the start's read | PUBLIC (the lab's nodes, as before) |
  | `public` absent | the offer | PUBLIC (every offer before member-offer-spec 18) |
  | `public` neither true nor false | the offer | PRIVATE, said once; `bad=1` |
  | the file damaged (not an object, `v` not 1, no `seq`, over 4 KB) | the parse | the last good offer kept, said once; `bad=1` |
  | the file missing later, or locked a moment | its open fails | nothing changes; read again at the next look |
  | an older `seq` put back | its seq | ignored, said once, `old` counted |
  | the same `seq` with other bytes | its seq | nothing changes (mt-block's rule) |
  | `public` false at the start | the start's read | PRIVATE before any card is handed or the relay is tried |
  | false while its cores are held | the look | their goodbye (LEAVE) and no core within 0.5 s |
  | true again | the look | the cards issued again at the next 2 s look and handed; the relay from OFF |
  | a stranger's WHO while PRIVATE, no core of its own for that block | the WHO | WHO_CARD of length 0, `who_others` counted |
  | a stranger's WHO while PRIVATE, its own head observes that block | the WHO | its observing core's answer, without its card |
  | a partner by key's WHO while PRIVATE | the WHO | its card, once a second an asker, then its core's answer if it has one |
  | a partner by key's WHO for a block it holds no card of | the WHO | as for anyone: no card of its own |
  | a stranger holds an old card of it (published while PUBLIC, or a hint) | a dial by card | the dial is served by the link as before; mt-block answers its head as a full member (PUB-I2) |
  | the relay's offer off and `public` false | both | OFF with the offer's reason ("offer off") |
  | FULL (link-path-spec 20) and `public` false | both | OFF, `private` said while it is private |

- **Invariants:** **PRV-I1** while PRIVATE no core holds the device's published card: it is in no swarm's gossip, at no
  meeting point, in no answer to a Q, and in no WHO answer but one over a session with a link partner by key; **PRV-I2**
  while PRIVATE the node relays nothing for others and announces no relay: no key answer, welcome answer, introduction or
  carried packet for another's pair leaves it, nothing goes to the DHT under the relays' name, no STUN answer for others, no
  field 14; **PRV-I3** a link partner by key is never refused for PRIVATE: its session and its maps are as PUBLIC's, and its
  WHO is answered with the card; **PRV-I4** mt-node and mt-block read one `public` from one file by one rule (absent: true; neither true nor false:
  false; damaged: the last good; an older seq: ignored; none at the start: true); **PRV-I5** PUBLIC again keeps nothing of
  the PRIVATE time: the cards are issued anew and handed to their swarms, the relay starts from OFF; **PRV-I6** nothing it
  sends a stranger says PRIVATE: its WHO answer is that of a device that holds no such block, its relay is that of a node
  whose offer is off.
- **Tests:** the selftest's line `private PV` (the offer read as mt-block reads it: true, false, absent, a number, a string,
  null, `truex`, damaged forms, the sequence's rule; the relay OFF with the reason `private` and back; field 14 absent while
  private); NEW tools\mt-link\test\test_private.py: PV1 PUBLIC, the baseline: its core held, its relay out of OFF and on the
  DHT under the relays' name, a member's STUN request answered, a stranger's head that holds its card as a hint takes it as an
  entry; PV7 PRIVATE from its start: said, no core held in 20 s, `relay: OFF (private)`, the DHT's relays' name never holds its
  address, no STUN answer; PV2 PUBLIC -> PRIVATE: within 1.5 s public=0, no core held, `relay: OFF (private)`, an EV1 `relay`
  "off", no STUN answer, no relay announce for 40 s; PV3 the friends' path: a link partner by key's head asks it WHO: its card
  an entry there, `who_friends` counted, an echo through the partner's map; PV4 a stranger's head while PRIVATE: no entry in
  25 s, `who_others` counted, a dial by card still served by the link (an echo); PV5 PRIVATE -> PUBLIC: within 4 s a core held,
  a newer published sequence, the relay out of OFF, the STUN answer, a new stranger takes it as an entry; PV6 the reading rules
  (a number, a damaged file, an older seq, then a newer good offer); PV8 no `--offer`: public; PVF the two edges ten times (the
  timing part: ten passes count).
- **As built and run (round 384, 26 Nov 2026; mt-node v9.6l, tools\mt-link\out\mt-node-v96l.exe, the second build (-Repro), sha256 6ffae67ef8bde23934de4450a90f72ac547bbf8b3455e9a96f120b65991a2d85; tools\mt-link\patches\r384-node.py):**
  `pv_js_val`, `pv_js_num`, `pv_public_of`, `pv_offer_parse`, `pv_step` (pure: mt-block's offer_parse, offer_public_of and its
  watch's sequence rule), `pv_look` and `pv_tick` (the file's bytes every 0.5 s and at the start), `pv_apply` (the edges);
  `dir_core_own`'s private branch (its cores' goodbye, no core); `relay_on` with the device public (RW_PRIVATE: 8d's OFF,
  `private`); `dir_dgram_in`'s WHO over a partner by key (`pv_card_for`: the card whose run's cores hold the block); the status's
  OFFER line; the selftest's PV line. test_private.py (results\r384\pv-run3b.txt): 9 of 9 (PV1 the core held after 0.01 s, the relay TRIAL and under the relays' name, the STUN answer, a stranger's entry; PV7 private from its start: no core in 20 s, OFF (private), never under the relays' name, no STUN answer; PV2 the flip 0.47 s, the EV1 relay "off", no announce in 40 s; PV3 a partner by key's head takes the card as an entry after 0.03 s, an echo through its map; PV4 a stranger's head none, who_others counted, a dial by card served; PV5 public again 1.49 s, a higher sequence; PVF ten flips, private 0.32-0.49 s, public 1.09-2.17 s; PV6 the reading rules; PV8 no --offer: public). On v9.6k (pv-run4.txt): 1 of 9, the measure of what was wrong (PV1 only: a member whose offer said public false held its core, went TRIAL, stood under the relays' name and answered STUN; a stranger took its card as an entry).
  Run 3 (pv-run3.txt) missed only PV4's dial, a frame fault (its heads dialled with an observer card of their device key after
  their cores' short contacts had used their day cards: link-path-spec 19's second check refused the second identity); the
  heads now dial with their day cards, as the profile's --card. The friends' path into the head's view stays owed (3 above).

### 10.11 The friends' path: a trusted device's card in a head's view (mt-node v9.6m; open item B.52 (a), 10.10 (3)'s owed half; round 385's helper, 26 Nov 2026; specified before its code)
- **What was wrong (v9.6l):** a head's view holds only the cards its sources list in a TOP (5c, DIR-I19), and a private device
  is nobody's source (10.10 (1)); a route is never dialled to a link partner by key (link-path-spec 19), and the release has no
  link partner by key (3b: the pairing by code, program-spec 10.4's N-R3, is not built). So no head, its owner's and his
  friends' included, could put a private device in its view: "my own computers and my friends' only" (program-spec 7.2, 7.4's
  PRIVATE) gave the device to its own head alone.
- **Who is trusted (FR-I1): the friends file, one file for both programs.** `--friends FILE` (the profile's `{friends_file}`,
  the engine's `{data}/keys/friends.txt`, the same file it gives mt-block as MT_BLOCK_FRIENDS) read by member-offer-spec 18's
  rule, mt-block's own code copied (its friends_parse and friends_look): words separated by white space, each word of 64 hex a
  key (upper case read as lower), any other word skipped, counted and said once a read; read at the start and again whenever its
  time or size changes, looked at every 0.5 s (with the offer); over 256 KB: damaged, the last good set kept, said once; there
  but not readable now: the last good set kept, said once, read again at the next look; no option or no file: no trusted device.
  The device's own key is left out (it trusts itself; mt-block serves its own head by its own key). A key removed from the file
  is a stranger from the next look on (FR-I2).
  - *The owner's devices proven by OWNQ (DIR-I26, DIR-I33) do not count without the file* (weighed, the program session's fact of
    26 Nov 21:20: the engine's file holds only the device's own key today; device.list waits for the pairing by code, N-R3, and
    friend.list for FRIEND): (1) mt-block serves only its own key and the file's: a device mt-node trusted beyond the file would
    be put in a head's view by its card while its member refuses that head as a stranger's (two programs disagreeing about one
    owner's choice); (2) OWNQ runs only over a session with a member already in the head's view (3b.2: "a paired head sends
    OWNQ to each member of its view it has a session with"): a private device is in no view, so it cannot be the way in; (3) in
    the release OWNQ proves no device today either: a device is paired by OWNASK over a link partner's session (3b.2), and there
    is none until the pairing by code makes the two link partners (program-spec 10.4). So both sources wait for N-R3; when it is
    built, the engine writes each paired device into the file (device.list) on every one of the owner's devices, and this path
    serves them unchanged. Named for the program session: the new device must learn the owner's other devices' keys (from the
    home device, which holds D\owner\devices) to write them; OWNQ stays the `.route`'s OWN token's source (3b), never trust.
- **The options (each needs the second half: a trusted device's card taken into the view without a TOP, since a view takes only
  what its sources list):**

  | way | how a trusted head finds the private device | why not, or why |
  |---|---|---|
  | (a) the private device dials its trusted devices from hints it keeps | its last session's addresses | no first meeting: a head publishes no card, and its day card is unlinkable to its device key (3a.1); a fresh install never meets anyone. The record below is the hint |
  | (b) **a sealed record on the DHT (chosen)** | a BEP 44 item placed, signed and sealed under the pair's own secret and the UTC day (link-path-spec 7a's HOME is the precedent) | works with no meeting before, no public directory, no new server; the DHT's nodes see sealed bytes under a name nobody else can compute |
  | (c) round 384's proposal: a trusted device's card over its session straight into the view | its sessions | taken as the second half (every way needs it); its "hints" half is (a) |
  | (d) link partners by key (the program's pairing) | the link's own names and sessions | none in the release; the link's names (v7_dht_name) are computable from the two link keys by anyone who holds both, a stranger who kept an old card included |
  | (e) the card in the public swarms, sealed for the trusted | the swarm | the device's key and address would sit in the swarm's membership: PRV-I1 broken |

  **Who writes and who reads (chosen: every device with a trusted key that is a head or private, the same way).** If only
  private devices wrote their records (heads only reading), a DHT node storing a pair's record would learn that its writer is a
  private member: PRV-I6 broken for the eight nodes that store it. So a device writes its record for each trusted key and reads
  each trusted key's record whenever it has a trusted key and either wants a block (a head) or is PRIVATE with a published card:
  to the DHT a private member is one more head with friends. A public member that wants no block does nothing new (FR-I7); that
  residue (a member that never chats shows its records start and stop with its PRIVATE edges to whoever watches its address on
  many days' storing nodes) is named below as the founder's choice.
- **The pair's secret.** The friends file holds device keys (Ed25519), so the pair's secret is X25519 over the two device keys
  in Montgomery form: K = X25519(a, u(B)) = X25519(b, u(A)), a the Ed25519 secret scalar (dn-sign.h's sk[0..32], already
  clamped), u() Monocypher's crypto_eddsa_to_x25519 (u = (1 + y) / (1 - y)). One key pair for a signature and a DH is proven
  jointly secure for Ed25519 with an X25519 scheme (Thormarker, 2021) and is what libsodium's crypto_sign_ed25519_sk_to_curve25519
  and age's ssh-ed25519 recipients do. K all zero (a key of small order in the file): no path for that key, said once.
  S = BLAKE2b-256 keyed by K over `"DNILE-FRIEND1"` | the lower key | the higher key (both 32).
- **The record (one a writer, a reader and a UTC day d; little-endian):** seed = BLAKE2b-256 keyed by S over
  `"DNILE-FRIEND-SIGN1"` | the writer's device key | d (u32), the record's Ed25519 key pair from it (RFC 8032); seal =
  BLAKE2b-256 keyed by S over `"DNILE-FRIEND-SEAL1"` | writer | d; salt = the first 8 bytes of BLAKE2b-256 keyed by S over
  `"DNILE-FRIEND-SALT1"` | writer | d; target = SHA-1(public key | salt) (BEP 44); seq = the writer's clock in seconds, raised
  past the last it used; v = ChaCha20-Poly1305 (link-path-spec 7a's seal) under seal, nonce seq, associated data seq (8), of
  length (u16) | the contact card | zeros to 720 bytes: always 736 bytes, no magic, no field in clear (a DHT node sees a random
  key, a random salt, a time and 736 random bytes). Only the two devices of the pair can place, sign, read or open it. At the
  day's edges (the first and the last 10 minutes of a UTC day by the writer's clock) the neighbouring day's record is written
  and read too.
- **The contact card** (what the record carries: a way to dial its writer): an observer card of the writer's day key (3a.1),
  fields 1, 2 (the node's link key, the day card's named shortcut), 3 (the day key's proof), 4, 5 (an hour), 7 `observer`, 11
  (its public addresses, as a published card's), 15, 17 (its strangers' relays, when it is an open member); never 6. Made again
  when its ways in change, at a new day key and every 30 minutes. Over 718 bytes: field 17 left out. Its signature and proof
  are checked by mt-card's five steps before it is dialled.
- **The friends' part, per trusted key (the first 64 by BLAKE2b("DNILE-FRIEND-ORD1" | own key | key); more said once):**
  - *writing:* at the part's start, at each new contact card, and every 10 minutes: one BEP 44 put of today's record (and the
    edge's day); a put that reached no node (the DHT not ready yet, as at every start) is tried again for that day 5 and then 10 s
    apart; no record is put while the contact names no way in (no address, no relay: nothing could dial it, and a reader that took
    it would wait its 30 s for the next) (round 385's runs 1 and 1b);
  - *reading:* none while a session with the key's link key (from its last record) is up; otherwise gets 5, 10, 20 and then 30 s
    apart; a record is taken when its seq is newer than the last taken from that key, it opens, its card checks and it is no
    block's card; it is said once (no key);
  - *dialling:* a device that wants a block dials a taken contact as a short contact (link-path-spec 19: `dial <card> -`, its
    own --card as F_CARD), at most three times a record, 20 s apart: at once when its device key is the lower of the two, else
    10 s after it took the record and only if no session with that link key is up by then (two heads do not cross by design;
    19b's tie-break still holds if they do). A device that wants no block (a private member) never dials: it is dialled;
  - DHT operations: one started every 0.5 s at most, puts and gets together.
- **The frames (the directory's datagrams, user 1; type | 8 zero bytes | body; 0x58 and 0x59 were free; a v9.6l node drops both
  as unknown):**

  | type | name | body | sent |
  |---|---|---|---|
  | 0x58 | FHELLO | the sender's device key (32) \| nonce (16) \| Ed25519 signature (64) by that key over `"DNILE-FHELLO1"` \| nonce \| the sender's link key \| the receiver's link key: 121 bytes | by a device whose part is on, over a session whose link key is a trusted key's last record's, or a link partner by key's; at once when the session is up and every 5 minutes (MTL_TEST_FR_HELLO_S, a test switch, with MTL_TEST) |
  | 0x59 | FCARD | length (u16) \| one published card | by a PRIVATE device over a session whose FHELLO checked under a trusted key: each of its published cards (8 at most) once a second at most, again at each re-issue of a card and at the PRIVATE edge |

  An FHELLO is taken at most once a second a session: its signature checks under the key it names, bound to this session's two
  link keys (a captured FHELLO proves nothing on another session), and that key is trusted: the session is then that trusted
  device's (marked) until it ends or the key leaves the file. Anything else (a stranger's key, a bad signature, a wrong length)
  is dropped and counted: nothing is answered, as a v9.6l node answers nothing (PRV-I6).
- **Into the view (FR-I9).** A head (a device that wants a block) takes an FCARD's card when its field 1 is a trusted key, its
  field 2 is the session's link key (the device's own card over its own session), its block is wanted (14.4), and it passes
  dir_take's five steps (a proof's turn waits, up to 30 s). It is a **friends' entry** of the view, beside the cores' chosen views
  (5c), at most 8 a block and 32 in all; the cores' 512 become 512 less the friends' entries held (DIR-I2 holds; none held:
  v9.6l's caps exactly). It is written to `--dir-cards` as every view card (10.3) and leaves (`.gone` within 2 s, DIR-I8) when
  its key leaves the file (the next look), its block is not wanted, its time runs out, or no FCARD came for three FHELLO periods
  (15 minutes). mt-block's head orders it first among the free (tiers-fairness-spec 8's R7: MT_BLOCK_FRIENDS on the head's side).
- **The route.** As every view card's (dir_tick, 10.3): dialled by card to its door port; the friends' short contact of the same
  link key becomes the dialed partner (19's upgrade), direct first, the card's relays (field 17) when no direct path answers.
  A trusted device that is also a link partner by key (the lab's `--peers`) gets its entry but no route (19: "a partner already";
  its own maps are its owner's): named. **Answered (round 530's lane, round 531): 10.15, its route through the partner session.**
- **The bound (FR-I5).** Once both are up (each started, the private device's card published, the DHT reachable), the trusted
  head's view holds the private device's card with a `.route` within 60 s in the lab's emulation (a get period of at most 30 s,
  two lookups and two dials of about a second each), and within 120 s on the network (30 s, two lookups of up to 25 s, two dials
  of up to 20 s).
- **What a stranger and the DHT see (PRV-I1 extended, FR-I3, FR-I4).** A stranger receives no card, contact or answer of a
  private device by this path: FCARD goes only over a session whose FHELLO checked under a trusted key; a stranger's FHELLO gets
  silence; its WHO is answered as 10.10 says. The records: a DHT node holding one sees a random key, a random salt, a time and 736
  sealed bytes, and the address that put it and the one that read it. Named, not hidden: (1) the eight nodes nearest a pair's
  daily target can tell that two addresses are related, as HOME's (7a), not a key, card, block, nor which one is private; a DHT
  Sybil watching many days could map the trust graph by addresses (weighed in 10.12: not only the eight, every node asked by
  both lookups of a target sees both addresses, 12-26 measured; a record shared by many pairs is impossible on BEP 44, cover
  reads hide little from a long watcher; the go-between through a member is the founder's choice); (2) the residue of the role
  choice above; (3) BEP 44 on the real DHT: measured from one home in round 388 (10.12): nearly all of the 8 nearest take and
  hold the record, and the other device finds it at its first get; two homes and the IPv6 DHT not measured.
- **Its relay while private (the former open item B.52 (b)): decided, not built.** Serving its trusted devices' pairs would need a relay offer for
  the trusted alone: no announce under the relays' name (a stranger would find it there), field 14 only in the cards its
  friends receive, every registration, welcome, introduction and STUN answer checked against the pair being trusted, across 8d,
  19a and 22b's paths: a second relay mode, not small. A trusted pair uses other members' relays as every pair does (its client
  side is unchanged). PRV-I2 stands: a private device relays nothing, its own devices' pairs included. Not owed (decided under decision 246
  in round 580: a second relay mode is not built while public members' relays serve every pair; the open item left the list).
- **What the node shows (no key, no address):** the status line `FRIENDS file=on|off keys=N handled=N skipped=N bad=0|1 part=0|1
  puts=N gets=N found=N dials=N hello_out=N hello_in=N hello_refused=N marked=N cards_out=N cards_in=N cards_refused=N view=N`;
  its log: `FRIENDS: N keys read (--friends: the devices this one trusts, its own key aside; directory-spec 10.11)`, `FRIENDS: N
  words that are no key skipped (member-offer-spec 18)`, `FRIENDS: its file is over 256 KB: damaged, the last good keys kept`,
  `FRIENDS: its file cannot be read now: the last good keys kept, read again at the next look`, `FRIENDS: no file: no trusted
  device`, `FRIENDS: --friends needs --dir and --device-key: no friends' path`, `FRIENDS: more than 64 trusted keys: the first
  64 by our order are handled`, `FRIENDS: a trusted device's record taken (a contact to dial)`, `FRIENDS: a trusted device's
  card of A-B is in the view (directory-spec 10.11)`, `FRIENDS: a trusted device's card of A-B left the view (WHY)`.
- **Failure cases:**

  | case | what is seen | what the node does |
  |---|---|---|
  | no `--friends`, or no trusted key | the start, the file | nothing of this section: v9.6l's bytes (FR-I7) |
  | `--friends` without `--dir` or `--device-key` | the start | said once; no friends' path (the device key is the pair's secret's half) |
  | the file damaged, unreadable a moment, missing | mt-block's rule | as member-offer-spec 18 (the last good set; none) |
  | a key removed from the file | the next look | a stranger: no record written or read for it, its marks dropped, its FHELLO silence, no FCARD to it, its entries out |
  | a key of small order in the file | K all zero | that key gets no path, said once |
  | more than 64 trusted keys | the file | the first 64 by the order handled, said once; mt-block still serves them all |
  | the private device is off, or its record not yet put | gets find nothing | gets 5, 10, 20, then every 30 s |
  | a record forged by a stranger | its BEP 44 signature, its seal | dropped (the DHT's node or our check), counted as not found |
  | an old record replayed | its seq | not newer than the last taken: dropped |
  | the writer's addresses changed | a new contact card | a new record at once; the reader's next get takes it |
  | the clocks on two UTC days near midnight | the day | the edge's day written and read too (10 minutes each side) |
  | a put reaches no node (the DHT not ready, at every start) | the lookup put to none | that day's put again 5 and then 10 s apart |
  | the contact names no way in yet (no address learnt, no relay) | its fields 11 and 17 | no record put until it names one |
  | a record's contact names no way in | 19c's rule | not dialled; the other side may dial (it wants a block too) or is dialled |
  | both sides want a block | the order of their keys | the lower dials at once, the higher after 10 s with no session |
  | a dial fails | 19's answers | again after 20 s, three times a record |
  | a stranger sends FHELLO (its own key, or a trusted key it cannot sign for) | the key, the signature | silence, counted (hello_refused) |
  | an FHELLO replayed on another session | its link keys | refused |
  | an FCARD from a session not of its key | field 2 is not the session's link key, or field 1 untrusted | refused, counted |
  | an FCARD of a block not wanted | 14.4 | refused, counted |
  | an FCARD whose proof waits | dir_take | kept 30 s and tried again |
  | more than 8 friends' entries of a block, or 32 in all | the counts | refused, said once |
  | PRIVATE -> PUBLIC | the offer | no FCARD any more; the entries leave after 15 minutes without one (their cards stay valid: a public member serves every head) |
  | PUBLIC -> PRIVATE | the offer | its cards to every marked session at once |
  | a private device that is also a link partner by key | 19 | an entry, no route (named) |
  | a public member that wants no block | the part's rule | nothing of this section (FR-I7) |
  | the real DHT's nodes do not take BEP 44 | no item found | no friends' path (measured in round 388, 10.12: they take it, 127 puts of 128, median 7 of the 8 nearest holding it) |

- **Invariants:** **FR-I1** a key is trusted only by the friends file (mt-block's rule), the device's own aside: no OWNQ, partner,
  card or answer makes a key trusted; **FR-I2** a key removed from the file is a stranger from the next look (0.5 s): no record
  is written or read for it, no FCARD goes to its sessions, its FHELLO gets silence, its friends' entries leave the view;
  **FR-I3** (PRV-I1 extended) a stranger never receives a private device's card or contact by this path: an FCARD only over a
  session whose FHELLO checked under a trusted key; every record sealed and placed under the pair's secret; nothing on the DHT
  names a key, a card, an address or a block in clear; **FR-I4** what a device puts on and reads from the DHT for its friends does
  not depend on its offer's public while it is a head; **FR-I5** once both are up, a trusted head's view holds the private
  device's card with a `.route` within 60 s in the lab (120 s on the network); **FR-I6** no new server and nothing in the path:
  only the DHT and the link's dials by card; the route direct first, a relay only as 19a; a private device relays nothing
  (PRV-I2); **FR-I7** a node without `--friends`, or with no trusted key, sends v9.6l's bytes, and a public member that wants no
  block does nothing of this section: a public member's cards, swarms, relay and answers to anyone are v9.6l's; **FR-I8**
  bounded: 64 keys handled, one DHT operation a 0.5 s, 32 friends' entries in all and 8 a block within DIR-I2's 512, FHELLO and
  FCARD once a second a session; **FR-I9** a friends' entry is a card whose field 1 is trusted, whose field 2 is the session's
  link key, of a wanted block, that passed the five steps.
- **The founder's choice (named; built as (a)):** (a) as built: a device does this while it is a head or private; a public member
  that wants no block does nothing new. (b) every device with a trusted key does it whatever its offer and wants (and a public one
  answers FCARD too): nothing then tells a private device on the DHT, and the owner's public devices reach his heads' views
  directly as well (R7 for every own device), at the cost of public members' records and sessions with their trusted devices (a
  change from v9.6l for them). One function decides it (fr_part_rule).
- **Named, owed:** the entries' early leaving (an FCARD gone when a card goes: the entry waits 15 minutes now); a trusted
  device's dial let in without `--open` (the profile gives `--open` to a device with a friend; for own devices `{open}` must hold
  whenever the file has a key other than the device's own); BEP 44 from two homes and
  on the IPv6 DHT (from one home: measured, 10.12); the trust graph's addresses (above; 10.12, the founder's choice); the gets'
  period for a key long unseen (10.12, decided, not built); a Mac and a Linux build (the Linux one syntax-checked only).
- **Tests:** the selftest's line `friends FR` (the file's words read as mt-block's friends_parse reads them, over 256 KB damaged;
  the pair's secret the same both ways, another key's another, a key of small order refused; the record sealed and opened by the
  pair, refused under another day, another writer and a changed byte, 736 bytes, its BEP 44 signature good, the reader's target
  the writer's; FHELLO checked on its session, refused on the other session's link keys, with a changed nonce or signature, at
  120 bytes; the contact card's fields, no field 6; the cores' cap with none and five friends' entries; the part's rule; the
  edge's days); NEW tools\mt-link\test\test_friends.py (nodes on 127.0.0.81-100, fake_dht.py with a dump of what it stores, two
  STUN fakes, an echo server): FD1 the friends' path and its bound (a public head and a private member, each trusting the other:
  the head's `--dir-cards` holds the member's card and a `.route` within 60 s, an echo through the route whole); FD2 the DHT
  holds no key, card or address of the private member in clear, every record 736 bytes; FD3 a stranger whose file names the
  member (the member's does not name it) finds no record and holds no entry in 40 s; FD4 two private devices find each other
  (each the other's card and route within 60 s, an echo each way); FD5 a key removed: the member's marks of it gone within 1 s,
  its next FHELLO refused, no FCARD, its entry `.gone`; FD6 a public member that wants no block, with a friend: part 0, no put, no
  get, its core held; a node without `--friends`: file off; FD7 PRIVATE -> PUBLIC -> PRIVATE: no FCARD while public, its cards
  again within 10 s of PRIVATE; FD8 a private member whose DHT answers nothing for its first 15 s (MTL_DROP_FROM_PORTS, a test
  switch, then `testdrop 0`): its card in the head's view within 60 s of the DHT answering; FDF the bound ten times (ten fresh
  private members, each within 60 s: the timing part, ten passes count). On v9.6l (`--old`: the same nodes without `--friends`):
  FD1, FD2 and FD4, the measure of what was wrong; `--only FD8` on a build before the put's retry, its measure.
- **As built and run (round 385, 26 Nov 2026; mt-node v9.6m, tools\mt-link\out\mt-node-v96m.exe, the fifth build (-Repro), sha256 3308141774b98b1554cd89b7c90466ff94558c0499399f62973f41094a654ea4; tools\mt-link\patches\r385-node.py):**
  `fr_parse` and `fr_look` (mt-block's friends_parse and friends_look, copied), `fr_set` (the trusted set, the first 64 by the
  order), `fr_pair_of` (the pair's secret), `fr_rec_keys`, `fr_rec_seal`, `fr_rec_open` (the record), `fr_contact_of` and
  `fr_contact_tick` (the contact card), `fr_hello_make` and `fr_hello_check` (FHELLO), `fr_in` (FHELLO and FCARD in), `fr_take`
  (a friends' entry), `fr_push` (a re-issued card while PRIVATE), `fr_got` (a get's record taken), `fr_tick` (the file, the marks,
  the PRIVATE edge, the entries' keeping, the puts and gets in turn one a 0.5 s, the dials, FHELLO), `fr_part_rule` (the founder's
  choice, (a)), `fr_status` (FRIENDS); dir_dgram_in routes 0x58 and 0x59 only with --friends; dir_vk_held keeps a friends' entry;
  dir_core_sync's cap 512 less the friends' entries; dir_own_tick pushes a re-issued card. The selftest's FR line. Five builds:
  the first failed its own FR line (my test vector: a field 17 that is no entry), the second changed before any run (the queue's
  turns), the third ran run 1 (8 of 8) and showed in its logs that every first put reached no node (mended: the retry), the
  fourth ran run 1b (8 of 9: FD7's check read the folder at once, a frame fault; and its retry put a first record whose contact
  named no way in, so a reader waited 30 s: mended), the fifth: test_friends.py 9 of 9 twice (results\r385\fd-run1d.txt, and
  fd-run1f.txt after FD3's two frame mends, its stranger now holding the private device's card as a hint and reaching it: FD1
  11.8 s, FD4 11.9 s, FD2 21 records all 736 bytes and nothing of the private device in clear, FD3, FD5 the removal 0.18 s and the
  entry .gone at the removed head after 12.5 s, FD6, FD7, FD8 31.8 s after the DHT answered, FDF 10 of 10 in 5.0-15.5 s (15 s
  when the head's key is the higher: its 10 s), .gone 1.0-1.25 s after the key left the head's file). The measures: v9.6l 1 of 3
  (fd-run2.txt: no head's view holds a private device in 60 s);
  the third build `--only FD8` 0 of 1 (fd-run1c.txt). The touched tests once on the fifth build: test_private 9 of 9 (PVF ten
  flips), test_startrules 18 of 18, test_dial 12 of 12, test_partnerword 2 of 2, test_events 7 of 7. Named, still owed: the
  real DHT's BEP 44 (a measure), the founder's choice (a)/(b), the relay for trusted pairs (B.52 (b)), the profile's
  `{friends_file}` and `{open}` (the manager's), the program's device.list and friend.list (N-R3, FRIEND), a Mac build and a
  Linux one (the Linux source only syntax-checked: g++ 13.3, no error), the whole list at the end (decision 216).

### 10.12 The friends' records on the real DHT, and who can see whom (round 388's helper, 27 Nov 2026; open item B.52 (i), (j) and (l); a measure, then a study; nothing built)
- **Why:** 10.11 rests on BEP 44 alone and was tested on fake_dht.py only (round 248, 15 Nov, saw HOME's first puts taken on
  the real DHT and one partner's item got: no share of the nearest nodes storing, no 736-byte value, no lifetime, no repeated
  gets); and 10.11 named, without weighing, what the DHT's nodes see of a pair (B.52 (j); the founder asked on 27 Nov whether it
  will be solved).
- **How it was measured (results\r388\; from this PC only, so both devices behind one public address):**
  tools\mt-link\test\bep44_probe.cpp includes mt-node.cpp whole, its main renamed and nothing of it changed: the lookups, gets
  and puts are v9.6o's own (dht_start_item, dht_step, dht_finish, dht_packet: up to 6 asked at once among the 16 nearest, only
  BEP 42's nodes while 8 are known, done when the 8 nearest that did not fail have answered or after 25 s; a put to the 8
  nearest that gave a token, BEP 42's first; BEP 43's "ro"), and the record is 10.11's (fr_pair_of, fr_rec_keys, fr_rec_seal,
  fr_rec_open: 736 bytes, a 420-byte stand-in card inside). The probe reads every answer before dht_packet takes it (the node's
  id, its client's two letters, its token, the record and its signature, any error) and counts the bytes (out: mt-node's own
  meter; in: every datagram; both with 28 bytes of IPv4 and UDP headers). tools\mt-link\test\bep44_real.py drives two probes
  (A writes, B reads; throwaway keys; ports of their own). Nothing asked the router (pm_on is false unless `--portmap on`,
  which no probe parses; every probe's start line says portmap=0); IPv4 only; no STUN, relay or session; the system's resolver
  for mt-node's four bootstrap names. The DHT nodes' addresses stay in results\r388\files\ (not committed).
- **Measured (B.52 (i)):**

  | what | measured |
  |---|---|
  | the second device gets the first's record (run 2) | 16 records of 16 got and opened by B at once (the 736 bytes whole, the card whole) |
  | support (run 2) | of the nodes asked, every one that answered gave a token for the get, but 3 answers of 204 (no "get") in 32 lookups; 127 of the 128 puts taken, one refused (203: its token no longer taken), none silent |
  | storing (run 2) | of the 8 nearest nodes that answered B's get, median 7 held the record (6-8); of A's 8 put targets, median 8 answered B's get (6-8) and median 7 held the record for it (6-8), no holder outside them, and in 6 of the 16 records one target answered without the record (once the node that had refused the put; five had taken it, "r"); the holders were libtorrent's ("LT", most, many versions) and uTorrent's ("UT") nodes |
  | times (run 2) | a put: its lookup median 7.2 s (4.7-9.8), the puts' answers 0.2-0.5 s after; a get: its lookup median 7.0 s (4.3-13.7), its first valid record 0.6 s after its start (0.4-2.3), taken by mt-node only at the lookup's end |
  | exposure (run 2) | each lookup asked 35-60 nodes (median 42-44), 7-31 of them silent (2 s each); every node asked sees the asker's address and port and the target; 12-26 nodes (median 16) answered both A's put and B's get of one record, so each of them saw both the writer's and the reader's address under that target; the 8 nearest also store the value |
  | the reach (run 2) | the 8th nearest node shares 15-18 leading bits with the target (median 16), the nearest 18-26: about half a million to two million nodes are within such a lookup's reach (those BEP 42 lets in, reachable and answering), not the DHT's tens of millions of ids |
  | lifetime with no refresh (run 3) | four records put once, the writer stopped: each got and opened at 1, 10, 30, 60, 90, 120 and 150 minutes (28 gets of 28, the lookups 4.8-8.7 s throughout); the holders (of the put's 8, by full ids) 6-8 at 1 minute, 4-7 at 60, 4-5 at 120, 3-6 at 150: about one lost an hour, by nodes that go silent and by nodes that still answer but no longer hold it; never a holder outside the put's 8. A record renewed every 10 minutes keeps nearly all its 8; a writer that stops leaves its last one readable for well over 2.5 hours |
  | a get every 30 s for 60 minutes (runs 4 and 5) | no refusal: 121 gets of one record put once, all 121 got and opened, no error answer in any; 14-15 nodes answered a get after the first, the silent ones fell (median 19.5 in the first 10 gets, 15 in the last 10); the holders among the 8 nearest that answered stayed 3-5 (median 4) for the hour; a fresh reader (run 5: a new port and DHT id) saw the same holders, and a node silent to the repeating reader for two gets answered it again on the third: the nodes that stop answering are churn, not a limit on the asker |
  | bytes (runs 3 and 4) | a get median 3.6 KB out and 8.3 KB in (a reader asking every 30 s; 10.3 KB in for gets far apart), about 12 KB in all (the IPv4 and UDP headers counted); a put 12.6-14.9 KB out and 7.8-12.3 KB in (its get traversal and 8 puts of about 0.9 KB each) |

  So BEP 44 on the real DHT carries the friends' path: a pair's record is taken by nearly all of the 8 nearest and found by the
  other device at its first get, and FR-I5's 120 s on the network (a get period of 30 s, two lookups of up to 25 s, two dials)
  has a wide margin (lookups of 4-14 s). Not measured here: two homes (both probes behind one address; a reader elsewhere
  takes other paths), the IPv6 DHT (the friends' path uses IPv4's), other hours and days.
- **What is seen today (the threat model).** FR-I3 holds against every one of these: no key, card, address in clear, block or
  role is on the DHT. What the addresses tell:

  | who | what reaches it | what it learns |
  |---|---|---|
  | a DHT node asked in a lookup (35-60 a lookup) | the asker's public address and port (the node's one UDP socket: the port its link uses, and for a public member the one in its card's field 11), the target, the time; for a put the record's public key, an 8-byte salt, seq (the writer's clock) and 736 bytes | that this address reads or writes a BEP 44 item of 736 bytes under an 8-byte salt: the shape names the friends' path (no other known user puts 736 bytes under an 8-byte salt with a clock for seq); when the address is on line |
  | a node asked by both lookups of a target (12-26 of them, among them the 8 nearest) | the writer's address (its put) and the reader's (its get) under one target, every day | that the two addresses trust each other (a pair writes two records a day, each read by the other: both directions show); how many trusted keys an address has (a put every 10 minutes for each); when each is on (puts every 10 minutes; a get every 30 s for a key whose device is off: "the other is off") |
  | a DHT Sybil (many ids, kept for many days) | the above for every target its ids sit near | the trust graph by addresses. Its cost, an estimate from the measured reach (not measured): BEP 42 ties an id's first 21 bits to its IPv4 address (8 prefixes an address, the rest of the id free) and mt-node asks only BEP 42's nodes; a target's 8 nearest share about 16 bits with it, so the space is some 65,536 neighbourhoods of 8-30 reachable nodes each; an adversary with A addresses (differing in the bits BEP 42 keeps) has 8A prefixes and sits in about 1 - e^(-8A/65536) of them: 100 addresses about 1 %, 1,000 about 12 %, 8,000 about 60 %. With a new target every day (S8), a pair's two records are each seen with that chance every day: with 1,000 addresses a pair active for a month is seen almost surely (1 - 0.88^60), with 100 about half the pairs within a month and nearly all within a year. Firms that watch BitTorrent's users crawl its DHT already, and Sybil groups of many ids were the reason BEP 42 was written. With the public cards (a public member's card names its address and port) the graph is by keys for public members |
  | a passive observer of one access line (its provider) | KRPC is plain: its customer's gets and puts, the targets in clear; with the other side's line too (or a global observer), the pair by the target | nothing the pair's own session does not show: after the rendezvous the two devices talk directly (or through a relay), and the session's two addresses are on both lines. Nothing cheap hides that from an observer of both ends; hiding the rendezvous helps only against those off the session's path |
  | colluding members | a session's partner's address; a relay sees both ends of a pair it carries (8d); a panel member answers our address (22b); none sees a friends' record (FHELLO and FCARD are sealed over the pair's own session; a friends' entry is local to a head's view) | alone, nothing of the trust graph but the pairs they carry; with a DHT Sybil, which addresses are DeepNile devices, so the Sybil's graph of addresses becomes DeepNile's |

  HOME (link-path-spec 7a) has the same shape for link partners by key (none in the release, 10.11 (d)).
- **The designs weighed (B.52 (j)):**

  | design | hides what, from whom | costs | breaks | failure cases | to build and test |
  |---|---|---|---|---|---|
  | (A) the go-between: a device's friends' gets and puts sent over its sealed session to a member, which makes them on the DHT from its own address and gives back what it got (the record is signed by the pair: the member cannot change it, only withhold it) | the device's address from every DHT node and Sybil (they see members); the targets from the device's own line (the session is sealed). With one fixed member a device for months (a "guard", as Tor's), a pair is exposed only while both guards collude, and that does not grow with the days | each lookup made by a member (a get about 12 KB, measured): members carry the private devices' friends' traffic; one session round trip more (tens of ms against a 7 s lookup); a session with a member before any friend is found | FR-I6's "no new server and nothing in the path" (a member in the rendezvous's path, never the data's); a private device needs a member's session for this alone (the member learns that a DeepNile device is at that address, as any member it talks to does); the start waits for a member (or falls back to the DHT and its leak) | the member off mid-operation (again through another, or the fallback); a member that withholds records (answers "none": a second member's get, in turn); one that drops puts (a get through another checks); a stranger using members as DHT proxies (only BEP 44 gets and puts of 736 bytes, only on a session, FR-I8's rate a session); colluding guards (named) | a spec (states, two frames, the guard's choice and change, the limits, the failure table, invariants), the two sides in mt-node, tests with fake DHTs and a withholding, a dead and a colluding member, test_friends whole: about two rounds |
  | (A2) two hops: the request sealed for a second member, carried by the first | as (A), and from any one member: the first sees the device but not the target, the second the target but not the device | twice (A)'s load and a second round trip; the second member's key from its card | as (A) | as (A), twice; a first member that drops what it cannot read | about three rounds: a layered seal, the second member's choice, (A)'s tests for both |
  | (B) many pairs sharing targets (a coarse bucket) | nothing on BEP 44: a target holds one value of at most 1000 bytes, bound to its own signing key and salt; a target shared by many pairs holds one record at a time, and whoever holds the shared key overwrites it; BEP 5's announce buckets store addresses in clear (worse) | - | - | - | only on storage of our own (D1's mailbox) |
  | (C) cover reads and writes | random targets read or written once differ from a real pair's (two addresses on one target, again every day); persistent decoys need decoy partners that write and read too, and only public members' keys can be decoys (a private device's key is not public), so edges between private devices still stand out; a watcher of many days separates the decoys by persistence | each decoy costs a real record's traffic, its partner's too | the members' lines (decoys are their traffic) | decoy partners off; decoys told apart by timing (a real friend's device comes and goes with its user) | a spec of decoy partners and their timing, and a test of what a watcher can tell: large, and nothing proves it hides |
  | (D1) off the DHT: the directory's members as the mailbox | as stored, nothing: the storing member sees what a DHT node sees, and in a young network a few members are a large share of the mailboxes (worse than half a million DHT nodes). Only a bucket read whole (each reader fetches its bucket's records and opens its own) hides the pair from the storing member, and a pair in the same bucket every day is found by intersection unless the buckets stay fixed (then a fixed set of some 64 pairs) | a bucket of 64 records is 47 KB a read (about 2.6 gets); storage, quotas and expiry on members | FR-I6; new load and abuse on members | a member that drops or withholds; a full store; a bucket's flood | a new store protocol (states, limits, abuse) and its tests: three rounds or more |
  | (D2) off the DHT: the owner's own public device as the meeting place | when an owner has a public device (it serves; its card is in the directory, dialled by card), his other devices and his friends' heads ask it, over a session with it, for the contacts of his private devices: no DHT for those pairs, so no DHT watcher sees them | a session with that device; it must be up | nothing; it covers only owners with a public device (one private PC gets nothing) | that device off (the DHT path as now); its address changed (the directory has its new card) | a frame pair, its contact store, tests: about two rounds; it means something only once device.list and friend.list are written (N-R3, FRIEND) |
  | (E) nothing more: the limit named | - | - | - | - | the privacy notice names the DHT's view (the program session's text, the founder's yes) |

  Small knobs, weighed, not designs: (K1) a longer rotation (the target a pair and an epoch of R days, not a day) lowers the
  share of pairs a fixed partial Sybil ever sees (after D days about 1 - (1 - c)^(2D/R)) but lets it follow a pair it saw for R
  days, against S8's "it changes daily" (link-security-spec): a privacy trade, the founder's; (K2) the friends' DHT operations
  from a second socket: hides only the port, not the address, so only a public member's card port stops naming them: little;
  (K3) (l)'s longer period for a key long unseen (below): fewer "the other is off" signals, much less traffic.
- **The verdict: nothing built.** No design is clearly right, cheap and safe: (A) hides the device's address from the DHT at a
  moderate cost but moves the rendezvous onto members (new trust, their load, the start's wait): the founder's trade; (A2) hides
  more and costs more; (B) is impossible on BEP 44; (C) hides little from a long watcher; (D1) is large and no better at first;
  (D2) helps only an owner with a public device and waits for N-R3; (K1) breaks S8. Nothing cheap hides the pair from an observer
  of both its lines: the session after the rendezvous is the pair's own traffic.
- **The gets' period (B.52 (l)), decided from the measure; built in round 390 (10.12a):** a get costs about 12 KB and 120 gets of one key in an
  hour drew no refusal (runs 4 and 5), so a period of 30 s burdens no DHT node (each node near the target sees one query from
  the reader every 30 s); its cost is the reader's own line: about 1.4 MB an hour for every trusted device that stays off, and
  with 64 keys off at FR-I8's bound (one DHT operation every 0.5 s) about 86 MB an hour, all day, on a line that may be metered.
  The records outlive any gap below (run 3), and a writer that is on renews its record every 10 minutes with a newer seq, so a
  reader tells "on" from "off" by the seq. Decided: a key's last sign of life is its newest record taken (a seq newer than the
  last taken) or a session with its link key; the gets go 5, 10, 20 and then 30 s apart (as built) while the last sign of life
  is under 15 minutes old, then every 2 minutes, and every 5 minutes once it is over an hour old; a sign of life brings the 30 s
  back at once. FR-I5 then reads: within 120 s on the network for a device seen within the last 15 minutes (a restart, a
  moment's loss); for one off longer, within its period and about 40 s more (a friend's computer off since yesterday is in the
  head's view within about 6 minutes of its start, not 2). A head that starts gets at once itself (5, 10, 20 s), so only a
  private device that comes back after a long time waits for its friend's period. A key long off then costs 12 gets an hour
  (about 0.14 MB), a tenth; 64 such keys about 9 MB an hour. To build (one place, fr_got's next get; the status line's counts
  unchanged): the selftest's FR line (the periods by the sign's age) and a test on fake_dht.py with a time scale under MTL_TEST
  (a private device off 70 scaled minutes found within its period), test_friends whole and FDF ten times again.
- **Named by the measure** ((1) and (2) built in round 390, 10.12a): (1) mt-node takes a get's record only at the lookup's end (7.0 s median) though its
  first valid copy came at 0.6 s: taking it at the first valid answer (its signature and seal check it; a newer seq later
  replaces it) would cut a find by about 6 s; (2) mt-node's known nodes (dht_known, 200) drop a node only when 200 newer ones push
  it out, never for failing, so repeated gets of one target most likely ask the same silent nodes again (18-21 of 32-38 in run
  4, 2 s each, flat from get to get; read from the counts and the code, not traced node by node): a failed node out of the list
  would shorten lookups and their bytes; (3) 10.11's "the eight nodes nearest" understated what sees
  a pair: 12-26 nodes saw both addresses of one record; (4) two homes, the IPv6 DHT and other hours are not measured (B.52 (i)'s
  rest); (5) the privacy notice says nothing of the DHT yet.
- **The founder's choice (asked 27 Nov):** (a) as now, the limit named in the privacy notice; (b) the go-between (A), one fixed
  member a device, built before the release (about two rounds). He asked the manager's view (27 Nov, about 10:50) and was told (b)
  with two spares, to be built unless he says otherwise: specified in 10.13.

### 10.12a The friends' gets made lighter (round 390; open item B.52 (l), (m), (n); mt-node v9.6p; specified 27 Nov 2026 before its code)
- **Why:** 10.12's measure: a get costs about 12 KB and a lookup about 7 s; a trusted device that stays off costs each friend a
  get every 30 s for as long as it is off (64 keys: about 86 MB an hour); the first valid copy of a record came 0.6 s into a lookup
  that mt-node waited out to its end; and a DHT node that stopped answering stayed in the known list and was asked again at every
  lookup. A guard member (B.52 (j), the founder's (b)) would carry these gets for its clients: they are made lighter first.
- **(l) The period by the key's last sign of life.** Each handled key keeps `t_life`, its last sign of life: the friends' part's
  start (a device that starts reads at the built pace: it knows nothing yet), a record taken with a newer seq, and each look (0.5 s)
  at which a session with its link key is up. After a get that took nothing the next comes 5, 10 and 20 s later as built; from the
  fourth miss on, the period: **30 s** while `t - t_life` is under 15 minutes, **120 s** while under an hour, **300 s** after. A get
  that took a record: the next 30 s later (as built). A sign of life brings the 30 s back at the next get: a session with its link
  key that ends sets `t_life` to its last look. One pure function (fr_period: misses, took, age) decides it.
  - *FR-I5 restated:* within 120 s on the network for a device seen in the last 15 minutes (a restart, a moment's loss); for one
    off longer, within its period (120 or 300 s) and about 40 s more (the writer's first put at its start, one lookup).
  - *The test switch (named):* MTL_TEST_FR_LIFE_SCALE=X (with MTL_TEST): the two ages (15 minutes, an hour) divided by X; the
    periods are not scaled (the test sees a real 300 s gap after a scaled hour).
- **(m) A record taken at its first valid answer.** While a get's lookup runs, its best record so far (the newest seq whose BEP 44
  signature checked under the key asked for: H-I2, as at the end) is looked at by the friends' part at each look; one newer than
  the last taken that opens under the pair's seal and whose card checks (dc_check's five steps) is taken at once, and the get ends
  for that key (the lookup goes on to its own end, its result no longer read). One that waits for its proof's turn is kept as before
  (pend). A newer record that comes later in the same lookup is the next get's.
- **(n) A failed DHT node dropped.** A known node (dht_known, at most 200; dht6_known the same) whose query in a lookup failed (no
  answer within 2 s, or an error answer) twice in a row is dropped from the list; an answer clears its count. A bootstrap node is
  not in the list (unchanged). One failure is not enough: a lost datagram is not a dead node.
- **What the node shows:** the status line's FRIENDS gains `slow=N` (the keys whose period is now 120 or 300 s) and `early=N` (the
  records taken before their lookup's end); DHT's status gains `dropped=N` (known nodes dropped for failing).
- **Failure cases:**

  | case | what is seen | what the node does |
  |---|---|---|
  | a trusted device off for 20 minutes | four misses, age over 15 min | gets every 120 s |
  | off for over an hour | age over an hour | gets every 300 s |
  | it comes back | its first put at its start | the reader's next get (at most 300 s) takes it; the period 30 s again |
  | a session with its link key up | the look | no get (as built); its last look is the sign of life |
  | the node starts | the part's start | every key read at the built pace for 15 minutes |
  | the first valid copy at 0.6 s | the lookup's best so far | taken at the next look; the lookup ends on its own |
  | a valid copy that does not open (another pair's, a damaged one) | the seal | not taken; the lookup is read again at its end |
  | a newer copy after an older one in one lookup | got_seq rises | the older taken at once; the newer at the next get |
  | a copy whose proof waits | dc_check "wait" | kept (pend), as built |
  | a known node silent once | one failure | kept |
  | silent twice in a row | two failures | dropped |
  | it answers between | the count cleared | kept |
  | every known node dropped | an empty list | the bootstrap nodes, as at the start |

- **Invariants:** **FR-I10** a key's gets never come more often than the built pace (5, 10, 20, then 30 s) nor less often than
  every 300 s while it is handled and no session with its link key is up; **FR-I11** a record is taken only after its BEP 44
  signature, its seal and its card's check, at a lookup's end or before (H-I2, FR-I3 unchanged); **DHT-K1** a known node is dropped
  only after two failed queries in a row.
- **Tests:** the selftest's FR line gains the periods (fr_period: misses 1 to 4 under 15 minutes 5, 10, 20, 30; a take 30; the
  ages 14:59 30, 15:00 120, 59:59 120, 60:00 300, a day 300) and DHT-K1 (dht_known_failed: a node failed once kept, twice dropped,
  an answer between clears); tools\mt-link\test\test_friends.py NEW FDP (MTL_TEST_FR_LIFE_SCALE=60: a private member's record
  taken by the head, then the member stopped: the head's gets of its key, counted from fake_dht.py's dump, 5-30 s apart at first,
  then 300 s apart once its age passes a scaled hour; the member started again: its card in the head's view within 300 + 40 s of
  its start) and FDM (a lookup whose first valid copy is answered at once by the fake DHT while its other nodes answer late: the
  record taken within 2 s of the get's start, `early=1`); the touched tests: test_friends whole (FDF ten passes), the selftest. On
  the real DHT: bep44_real.py support --n 2 with a probe built on v9.6p (the first copy taken under 2 s where v9.6o waited about 7 s).

### 10.13 The go-between: a fixed member makes a device's friends' DHT operations (open item B.52 (j); round 391; specified 27 Nov 2026 before its code, round 392)
- **Why (10.12):** every DHT node asked by both lookups of a pair's daily target sees both homes' addresses (12-26 measured); an
  adversary with about a thousand addresses would map most active pairs by address within a month. With a go-between the DHT sees
  the go-between's address next to a pair's target, never a home's.
- **The roles.** A *client* is every device whose friends' part is on (fr_part_rule: a head or a private member with a trusted key).
  Every device with `--friends`, `--dir` and `--device-key` keeps the list below whether its part is on or not (the choice reads
  only cards it holds: nothing on the wire), so its go-betweens are chosen before its first friends' operation (round 392).
  A *go-between* is a public member (its offer public, a published card) whose card offers a relay (field 14: its owner's yes to
  carrying strangers' traffic, 8d); a private device never is one (PRV-I2). It serves while its offer is public, a published card
  is held and its card's field 14 is on now (8d's offer on, not FULL, the last dial-back REACHABLE: 13.2). A client's friends' puts and gets (10.11, 10.12a) go
  through its go-between and are never made from its own address while one answers.
- **The list (GB-I1: fixed).** Three go-betweens chosen once and kept in `<--dir>/guards.txt` (a line each, in the list's order:
  `KEYHEX CHOSEN YOUNG ANSWERED NORELAY FULLDAY FULLRUN STRIKE1 STRIKE2`: the device key's 64 hex, the unix second it was chosen,
  its young mark (1 or 0), the unix second of its last answer, the unix second its newest card was first seen without field 14 (0:
  it offers one), the day of its last full refusal and the days in a row, the unix seconds of its last two strikes (0: none), so
  the six reasons' clocks outlive a restart; and a line `KEYHEX left UNIX` for each key that left by (1) to (5), never drawn again
  for 30 days; written by a rename at each change, its last answer at most every 10 minutes): the first that answers is used, the
  next two are its spares. Chosen among the member cards the node holds, the newest of a key: its view (10.3), its cores' views
  (5c), and the cache's hint cards (10.8: `D\hints\KEYHEX.card` of a `dir.cache` line, issued at most 30 days ago; a private device
  holds no core and no view, so these are its only ones: an invitation's, or its swarms' from its public time), that offer a relay, whose key the node first saw at
  least 7 days before (NEW `<--dir>/seen.txt`: a line each, `KEYHEX FIRST LAST`, the unix seconds each card key was first and last
  held at a look, at most 4,096 keys, the longest unseen dropped first, written by a rename every 10 minutes), or, while it holds
  none so old at all (a fresh install: no card offering a relay, not its own nor trusted, first seen 7 days before), at least 1
  hour (such a one is marked young in the file), that are not this device's own nor in its friends file, and no two in one IPv4 /16
  (the link's network bits: MTL_TEST_NET4_BITS in the lab) or IPv6 /32 by their field 11 (a card naming no address there is no
  candidate): drawn at random among those (never by a score an adversary could raise).
  With fewer than three candidates, the list holds what there is and is filled as candidates come (looked at 5 s after the start,
  then every 10 minutes). *Test switch (named):* MTL_TEST_GB_AGE_S=A (with MTL_TEST): the 7 days become A seconds and every other
  clock of the list and its checks alike (the 1 hour A/168, the 10 minutes A/1008 (the look's at least 1 s, seen.txt's write at least 10 s), a day A/7, 30 days 30A/7); the
  session's 30, 60 and 120 s are not scaled.
  A go-between leaves the list only when (1) it answered nothing for 30 days, (2) its card offered no relay for 7 days, (3) it
  refused this client (full) on 3 days in a row, (4) it was caught withholding (below), or (5) its key's evidence is held (there is no section
  5d: mt-node's evidence store holds a TWICE of it, 3a.4, `D\evidence`, 90 days, and the trust file's outvotes, 3a.3; integrity-spec's
  bans are mt-block's and reach mt-node as outvotes), or (6) it was chosen young and a candidate of 7 days that is not another
  entry of the list now exists (once: its place drawn among the 7-day candidates, itself included, and the new entry is not young);
  its place is filled at once by the rule above (a key that left by (1) to (5) is not drawn again for 30 days), the others keep
  their order. The list never changes for any other reason (a restart, a new address, a slow answer): each new go-between is one more chance of meeting a colluding one (GB-I2).
- **The session.** The client dials its go-between by the newest card it holds of it (link-path-spec 19's short contact; a card past
  its time as a hint, whose session carries the directory's datagrams) with its own day card (3a.1), never a published card (a
  private device's card would reach a stranger: FR-I3, PRV-I1), when its part has a DHT operation to make and no session is up:
  each go-between before the first up one (all three when none is up; the first spare too while a check waits for it), again 30 s
  after its last dial, the gap doubling to 10 minutes while it stays down, back to at once when it is up; a head's route dial of a
  go-between in its view (10.3) is that session too. A session that carried GOPs is kept 120 s with none, on both sides (the link's
  short contact idles 30 s, link-path-spec 19; a dial with maps keeps its 10 minutes). A go-between is *up* while that session is
  up and it has answered each of this client's operations within 30 s (one unanswered for 30 s makes it not up until it answers or
  its session is made again).
- **The frames (the directory's datagrams, user 1, over that session; type | 8 zero bytes | body, as 10.11's; 0x5A and 0x5B were
  free; a v9.6p node drops both):**

  | type | name | body | sent |
  |---|---|---|---|
  | 0x5A | GOP | op (u32) \| mode (u8: 1 get, 2 put) \| target (20) \| k (32) \| salt (8) \| for a put: seq (i64) \| sig (64) \| v (736) | by a client |
  | 0x5B | GRES | op (u32) \| status (u8: 0 done, 1 none, 2 full, 3 refused, 4 not ready) \| for a get done: seq (i64) \| sig (64) \| v (736); for a put done: the nodes that took it (u8, 1 or more: a put no node took, and a get that found no record, are 1) | by the go-between |

  Only 10.11's record goes through: a GOP of any other length, a salt not of 8 bytes, a v not of 736 bytes, a target that is not
  SHA-1(k | salt), or a put whose BEP 44 signature does not check under k is refused (3): the go-between is no general DHT proxy,
  and puts nothing its client could not have put itself. The shape is checked first (3), then the bounds (2). The go-between makes
  the lookup from its own DHT (dht_start_item, its 10.12a rules) and answers once it ends (a put: 1 s after, its nodes' answers
  counted), or at its first valid copy (10.12a (m)); its answer's record is checked again by the client (signature, seal, card:
  FR-I11). A node with `--dir` that is no go-between now (its offer private, no published card, no field 14) answers every GOP 2,
  alike whether private or public (PRV-I6: nothing it sends a stranger says PRIVATE); a go-between whose DHT knows no node answers
  4; a node without `--dir` drops both, as v9.6p.
- **The go-between's bounds (GB-I3).** At most 32 client sessions at once (by link key; the 33rd refused 2), at most one operation
  in flight and 8 queued a session (more refused 2), and at most 4 lookups a second for its clients in all; its clients' operations
  never delay its own (its FR-I8 queue first). Each operation's DHT bytes (about 12 KB) are counted on the meter's relay
  line (link-path-spec 20) instead of the network's, the session's (about 1 KB) on its partner's line as every session's. mt-node
  holds the month's ceiling, not mt-block's day commitment (member-offer-spec 16 is the member's): a go-between at FULL, or whose
  month has less room than 14 KB, refuses (2); the day's commitment is named, mt-block's. Its own friends' operations keep their
  0.5 s turn and its clients' have their own 0.25 s turn, so neither waits for the other. It keeps nothing of an operation after
  its answer: no log of targets, no count by client beyond the session's (a get answered at its first valid copy lets its lookup
  end, 25 s at most, and the lookup is dropped at its end). *Test switch (named):* MTL_TEST_GB_SESS_MAX=N (with MTL_TEST): the 32
  sessions become N (test_friends' ports hold 35 nodes, not 34; the selftest checks 32).
- **The client's turn (GB-I4: never blocked).** Its operations go to the first up go-between of its list, else its next; one refused
  (2, 3 or 4) or unanswered for 30 s goes to the next up one, and when every up one refused it, to them again 5 s later. An
  operation that no go-between answered (0 or 1) within 60 s of its start (all three off, full or refusing) is made by the client
  itself as v9.6p did, and starts a spell: while it lasts an operation that finds no go-between up is made at once by the client.
  With an empty list (no candidate yet: a young network, the lab) every operation is made at once by the client (nothing could
  answer it; the 60 s would only delay FR-I5): a spell too. Said once a spell (`FRIENDS: no go-between answers: the friends'
  records made from this device's own address (directory-spec 10.13)`), counted `direct=N` (every friends' operation made from its
  own address), and the spell ends at a go-between's first answer (0 or 1). A get a go-between answered `none` is a miss as before (10.12a's periods).
- **Withholding found.** (W1) once a day a key, a client reads its own record (it is the writer) through its first spare, against
  the newest of its puts the primary answered done that is over 10 minutes old (a put goes every 10 minutes, so its last is always
  younger than that): a record found there older than that put, or none, is a strike against the primary. (W2) a key whose gets
  through the primary found nothing (answered 1) for 24 h (counted for the go-between that answered them: a new primary's 24 h
  start again) is read once through the first spare; a newer record found there is a
  strike against the primary, and is taken as a get's when no get of that key is under way (it passed FR-I11's checks); asked before a W1 due at the same look. Two strikes in 7 days (an entry's second within
  7 days of its first): it is replaced. A check waits up to 60 s for the first spare's session; one it cannot make, refused or
  unanswered is no strike. A go-between whose answer's record does not check, or whose answer is of another shape, takes a strike
  too (FR-I11). Each check shows one target to one spare a day at most. A client's targets go only to the go-betweens of its list:
  to the primary, to a spare for its checks or while the go-betweens before it are not up or refused that operation (GB-I5).
  *Test switch (named):* MTL_TEST_GB_WITHHOLD=1 (with MTL_TEST): a go-between answers every get 1 and every put 0 with nothing put
  (so W2 and W1 both see it).
- **What each one sees (named).** The DHT: the go-between's address beside the targets, never the client's (GB-I6). A go-between:
  its client's address (as any member it talks to), the targets it puts and gets (random keys and salts) and their times, the count
  of its client's keys; never a key of the pair, a card, a friend's address, which target is whose friend, nor whether its client
  is a head or a private member (both make the same operations: PRV-I6 kept). A go-between that also
  serves the other device of a pair sees both addresses on one target: that pair is mapped by it alone; with three go-betweens drawn
  among N, about 9/N of pairs share one (named; the founder's trade). A go-between and a DHT watcher of one owner: as without it,
  for its clients. The provider of both homes' lines still sees the pair's sessions (10.12: nothing cheap hides that).
- **What the node shows:** the status line `GOBETWEEN list=N up=0|1 used=KEY8 ops=N none=N refused=N direct=N strikes=N
  serving=N served=N served_refused=N` (KEY8: the first 8 hex of the go-between's device key; list its entries, up whether one is up now,
  used the go-between of the last operation's GOP (a check's and a test's aside), ops the GOPs sent, none those answered 1, refused those answered 2, 3 or 4, strikes the
  strikes given, serving the client sessions held now, served the operations answered 0 or 1, served_refused those answered 2, 3
  or 4); its log: `GOBETWEEN: chosen (KEY8) (directory-spec 10.13)`, `GOBETWEEN: KEY8 replaced (WHY)`, `GOBETWEEN: KEY8 not up: the
  next`, the direct line above, and (round 392) `GOBETWEEN: KEY8 a strike (WHY)`, `GOBETWEEN: KEY8 refused a GOP (3): the next
  (directory-spec 10.13)` once, `GOBETWEEN: no guards.txt: the go-betweens are chosen as candidates come (directory-spec 10.13)`,
  `GOBETWEEN: guards.txt: N damaged lines dropped (directory-spec 10.13)`, `GOBETWEEN: seen.txt missing|damaged: every key's age
  starts now (directory-spec 10.13)`. The control line `gb test-gop short|target|sig` (with MTL_TEST only): a malformed GOP (a get
  a byte short, a get whose target is not SHA-1(k | salt), a put whose signature does not check) to the first up go-between, its
  answer logged `GOBETWEEN: KEY8 answered a test GOP: N`.
- **Failure cases:**

  | case | what is seen | what the node does |
  |---|---|---|
  | no candidate yet (a young network, the lab) | the list empty | direct at once, said (round 392: not after 60 s); the list filled as candidates come |
  | the primary off | its session down, no answer in 30 s | the next spare at once; dialled again 30 s, then up to 10 minutes apart; back to the primary at its first answer |
  | every up go-between refuses one operation | GRES 2, 3 or 4 from each | to them again 5 s later; made by the client 60 s after its start (GB-I4) |
  | a GOP to a private device, or to a public one that is no go-between now | its state | 2, both alike (PRV-I6); silence from a node without `--dir` |
  | all three off | none up for 60 s | direct, said once a spell, counted |
  | the primary full | GRES 2 | the next spare for this operation; a strike of (3) once a day |
  | a GOP refused (3) | a bug, or a go-between of another version | the operation made by the next; said once |
  | a go-between answers a record that does not check | FR-I11 | not taken; a strike |
  | the primary withholds a put | W1 | a strike; two in 7 days: replaced |
  | the primary withholds gets | W2 | a strike |
  | a go-between's card stops offering a relay | its card | kept 7 days, then replaced |
  | its key banned | the evidence store | replaced at once |
  | the client's address changes | its sessions | nothing: the list is by key |
  | the go-between's address changes | its card | dialled at its new card |
  | a stranger floods a go-between with GOPs | its bounds | refused 2 past them; its own operations first |
  | a GOP for a target not SHA-1(k \| salt), a wrong length or signature | the checks | refused 3 |
  | the guards file damaged or gone | its read | chosen again (said once); a damaged line dropped |
  | the seen file damaged or gone | its read | every key's age starts again (said once); the 1-hour rule meanwhile |
  | a fresh install | no key seen 7 days | go-betweens seen 1 hour, marked young; each replaced once by a 7-day one |

- **Invariants:** **GB-I1** a client's list changes only by the six reasons above; **GB-I2** no restart, address or slowness changes
  it; **GB-I3** a go-between's bounds (32 sessions, 1 in flight and 8 queued a session, 4 lookups a second, its line's day) hold, and
  its own operations come first; **GB-I4** a client's friends' operation is never blocked: a go-between, else its own 60 s after its start (at once with
  an empty list, or in a spell while none is up);
  **GB-I5** a client's targets go only to the three of its list, to a spare only for a check or while those before it are not up or
  refused that operation; **GB-I6** while a go-between answers, no friends' put or get leaves the client's own address (one leaves
  it only with an empty list, in a spell, or 60 s after its start with no answer); **GB-I7** a go-between puts only records whose BEP 44 signature checks under their k and whose
  shape is 10.11's, and keeps nothing of an operation after its answer.
- **Tests (round 392):** the selftest's line `go-between GB` (GOP and GRES built and read, every refused shape; the list's choice:
  ages, a fresh install's 1 hour and its young mark, the /16 rule, own and trusted keys left out, fewer than three; the six reasons,
  none other; the bounds); test_friends.py NEW FG1 (a head and a private member, each with a go-between among three public relay members: FD1's bound within 60 s, the fake
  DHT's log holds no query from either home's address for a friends' target, only the go-betweens'), FG2 (the primary stopped: the
  next spare within 30 s, the bound kept; the primary back: used again), FG3 (no go-between: direct after 60 s, said, counted), FG4
  (a go-between that answers `none` to every get (MTL_TEST_GB_WITHHOLD, a test switch): W2's strike and, with W1's, replaced; the
  new one from the rule), FG5 (32 clients and a 33rd refused 2; a malformed GOP refused 3), FGF (FG1's bound ten times).
  *The frame (round 392):* FG1, FG2, FGF and FG3 on a third model's block whose three public members are relays (MTD_TEST_REACHABLE,
  a test switch with MTL_TEST: the dial-back's verdict REACHABLE for a node with a held core, field 14 in a lone lab where no third
  device can dial back, 13.2's small swarm), the clients with MTL_TEST_GB_AGE_S=600 (their go-betweens chosen young 3.6 s after
  their cards are held); the clients' friends files written once their lists hold their go-betweens (the private members' cards
  from an invitation, `dir invite`: their only ones), so FG1 can say that no BEP 44 get or put came from a client's address (in
  this frame every BEP 44 item is a friends' record: no link partner by key); FG2's primary back: a trusted key with no device
  added to the head's file so that it makes gets; FG3: the three stopped, a fresh private member (an empty list: at once) trusted
  by the head, whose get is made by itself 60 s after its start; FG4 on its own block (MTL_TEST_GB_AGE_S=1008: a day 144 s and the 10 minutes 1 s, so that W2's day comes before W1's second,
  as on the network, where W1 runs 10 minutes after its put; under the look's 0.5 s the two came due at one moment): the
  withholding member first (MTL_TEST_GB_WITHHOLD=1), two honest ones, then a fourth once the list is full; the head's new first
  entry the fourth; FG5 with MTL_TEST_GB_SESS_MAX=2: three clients, the third refused 2 and its operations made by itself 60 s
  after their start; `gb test-gop` short, target and sig each answered 3.
- **Restated before its code (round 392's helper, 27 Nov 2026; tools\mt-link\patches\r392-spec.py):** (1) the cards a node holds
  gain the cache's hint cards: a private device holds no core nor view (10.10), so 10.13 as written gave it no go-between ever;
  (2) seen.txt's line holds the last time too ("the longest unseen dropped first" needs it); (3) guards.txt's line holds the six
  reasons' clocks (30 days without an answer, 7 days without field 14, the full days in a row, the strikes), else a device off every
  night never reaches them, and the keys that left; (4) the list is kept by every device with `--friends`, `--dir` and
  `--device-key`, its part on or not, so its first friends' operation already has a go-between (else GB-I6 is broken at every
  start); (5) an empty list goes direct at once: waiting 60 s for nobody delayed FR-I5 by 60 s at every start of a young network
  (test_friends' FD1-FDF, whose frame holds no relay member); (6) an operation's 60 s counts from its start, and 30 s unanswered moves
  it on: a dead member's session looks up for 60 s (`60 s without a packet`); (7) the dial by the day card (a published card would
  give a private device's card to a stranger), 120 s on both sides (the link's short contact idles 30 s), the gap of the dials;
  (8) the frames' header, a put no node took answered 1, a node that is no go-between answers 2, private or public alike (PRV-I6);
  (9) the line's day is mt-block's: mt-node refuses at FULL or under 14 KB of the month's room, the DHT bytes on the relay line;
  (10) reason (5): no section 5d exists: a TWICE kept or an outvote; (11) the 1-hour rule only when no 7-day candidate is held at
  all, reason (6) once, a key that left not drawn again for 30 days; (12) W1 against the newest put over 10 minutes old (the last put
  is always younger), W2's misses counted for the primary that answered them, W2 asked before a W1 of the same look, W2's record taken, a check never a strike when it cannot be made, GB-I5 with the next after a refusal;
  (13) the test switches and the tests' frame above.
- **As built and run (round 392's helper, 27 Nov 2026; mt-node v9.6q, tools\mt-link\out\mt-node-v96q-d.exe, the fourth build
  (-Repro), sha256 824b62e1087e94779914f621c30d2fb53b9e18e9cd7f31e338fba5dd048ed0ed; tools\mt-link\patches\r392-node.py on v9.6p,
  r392-tests.py):** the pure parts `gb_gop_make`, `gb_gop_read` (the shape and the BEP 44 signature: 3), `gb_res_make`,
  `gb_res_read`, `gb_line`, `gb_text`, `gb_parse` (guards.txt), `gb_seen_text`, `gb_seen_parse`, `gb_seen_put` (seen.txt),
  `gb_nets` (field 11's networks), `gb_draw` (the choice), `gb_reason` (the six), `gb_full_day`, `gb_admit` (the bounds); the
  go-between's `gb_in_op`, `gb_srv_state`, `gb_srv_tick` (the 0.25 s turn, an answer at a get's first valid copy or a put's
  answers, the lookup freed), `gb_srv_answer`; the client's `gb_cands` (the view, the cores' views, the hint cards), `gb_look`,
  `gb_fill`, `gb_replace`, `gb_strike`, `gb_item` and `gb_op_view` (fr_tick's puts and gets and fr_got read through them),
  `gb_route`, `gb_send`, `gb_direct`, `gb_in_res`, `gb_note`, `gb_checks` and `gb_check_done` (W1, W2), `gb_ctick` (30 s, 60 s),
  `gb_dial_one` and `gb_dial_tick` (the day card, 30 s to 10 minutes), `gb_start`, `gb_tick`, `gb_status`, `gb_control`, `gb_keep`
  (dc_tick's 120 s); Lookup's `gb`, `gb_free`, `put_ok`, `got_sig`; `meter_to_relay` (dht_send and dht_packet for a go-between's
  lookups); dir_reach_ok's MTD_TEST_REACHABLE; dir_dgram_in routes 0x5A to every node with `--dir` and 0x5B to a client. The
  selftest's line `go-between GB` (named beside an older line, `goodbye to measurers GB`, 5a.5: two lines with the code GB; since mt-node v9.7v that line is `goodbye to measurers GM`, open item G.27 (bz)). Four
  builds: the first failed to compile (two selftest names an older line's), the second ran fg-run1 (interrupted by the lab's
  session restart; FG4 failed: W1's second strike came before W2's, the frame's 10 minutes under the 0.5 s look; and its FG2
  passed for a fault of the test, its primary read from used=, which a check had set), the third ran fg-run2 (6 of 6) and fd-full
  (16 of 17: FG4, W2's misses counted against the next primary: mended), the fourth: the selftest 101 lines ok
  (results\r392\selftest-d.txt); FG4 alone 1 of 1 (fg4-run1: a W1 strike 2 s after P4's key, the W2 strike and the replacement
  145.0 s after it, W4 in W1's place); test_friends.py whole 17 of 17 (fd-full2: FD1 11.5 s, FD4 11.7 s, FD2 21 records of 736
  bytes and nothing of P in clear, FD3, FD5 to FD8, FDF 10 of 10 in 5.0-15.8 s, FDM 11.0 s, FDP; FG1 PG in HG's view 12.5 s after
  the files, an echo whole, no BEP 44 get or put from either home's address and 30 from the go-betweens', direct=0; FG2 the next
  30.7 s after P2's files, P2 in the view at 32.4 s, the primary used again 0.8 s after its restart; FGF 10 of 10 in 2.5-12.8 s,
  direct 0; FG3 direct 60.6 s after the get's start, said, the card at 72.7 s; FG4 replaced 145.1 s after; FG5 two sessions, the
  third client refused 2 and its operation made by itself 62.1 s after, three test GOPs answered 3); test_private 9 of 9 (PVF ten
  flips); test_dial 12 of 12 (DL1 to DL10, DL5b, DL9b). The FD cases' frame holds no relay member: every client's list stays
  empty, its operations made at once by itself (the direct line said once a client), as v9.6p made them.
- **Named, owed (round 392):** the go-between on the real DHT and between two homes (only fake_dht.py here: a measure,
  bep44_real.py through a member); a private device that wants no block and holds no hint card (never public, never invited) finds
  no go-between and makes its records itself, said (the program's first run gives it no invitation today: its cache, or an
  observer core for its own block, is the way, owed); reasons (1), (2), (3), (5) and (6) and the restart's list run in the
  selftest only, not in a process; the go-between's own operations first measured by the code's two turns, not under load; the day
  commitment (member-offer-spec 16) is mt-block's, mt-node knows the month's ceiling; a Mac and a Linux build; the whole list at
  the end (decision 216).

### 10.14 The block layer's step times to the head's view (mt-node v9.6u; round 438; open item G.33 (c), its mt-node half; 5c.11's order key (3) first; specified before its code)
- **Why.** A head's view of a block (5c: its 32 best of P) is ordered by its own measured round trip alone (03.8), and the
  draft 5c.11 (docs\head-view-draft-5c11.md; decision 226: to be built) orders by the head's own estimate of the block on a
  member: the block layer's measured step time + 2 x the one-way trip (round 362: trip only 37-41% of chains within 5% of the
  best, with the step times 67-71%). No path carried mt-block's measured step times to mt-node; this is that path, and the
  order key (3) of 5c.11 for P's members (the walk, B, the kept view and WATCH stay 5c.11's, not built).
- **The file:** `C\speeds.txt`, C the `--dir-cards` folder (the one mt-node writes the view's cards to and the head's mt-block
  reads: MT_BLOCK_CARDS), written by the head's mt-block (NAME.tmp, then renamed over NAME: 10.1's rule), read by mt-node within
  2 s of a change of its bytes (FS-I1's signature: dir_file_sig). No new option, nothing on the wire, nothing of it leaves the
  device. One line a measured (member, block): `KEYHEX MODELHEX FIRST LAST MS UNIX_S`: the key of the card in C the head chose
  that member by (64 lower-case hex; the file name's KEY), the block as field 6 names it (the model 32 hex, its first and last
  layer), MS the block's step time on that member in milliseconds (a decimal, 0 < MS < 60,000), UNIX_S when it was measured;
  '#' a comment; the first 4,096 good lines taken; a line that does not read skipped and counted (`bad=`); an entry measured
  more than 3,600 s before now not used (`old=`); two lines of one (key, block): the later UNIX_S. Under a template the block is
  the unit as the view names it (14): mt-block's half writes a line a unit it measured (named: a run's time over its units is
  mt-block's to divide).
- **The order key (5c.11 (3)):** a block's view orders P's measured members by their round trip (2 x the one-way trip) plus
  the step time in seconds: the entry of (that key, that block) when one is used, else the median of the used entries of that
  block, else 10 ms. Unmeasured keys last, then the head's own weight, then XOR, as before; DIR-I30's caps as before. With no
  file, or no entry of a block, every key of it gets the same 10 ms: the order is v9.6t's exactly (trip only).
- **Seen:** `dir status`'s NEW line `DIRSPEEDS file=yes|no lines=N used=U bad=B old=O` (used: the entries within the hour).
- **Failure cases:** no file, an empty one, one over 1 MiB (read to its first MiB): no entry, v9.6t's order; a damaged line:
  skipped, `bad=`; an entry of a key not in the view or of a block not wanted: kept, unused; an entry older than an hour: unused,
  `old=`; mt-block writing while mt-node reads: the rename makes each read one whole file.
- **What D.4 asked (round 439; open item D.4, closed by design):** "a member's card carries its measured trips to the members
  holding the units right after its own" (the founder, 12 Nov; rounds 148-148b: with trips each member measured itself the
  chosen chain was within 5% of the best 98-100% of the time). Not built as asked, by DIR-I19 (a head ranks only by its own
  measure): a trip in a card is the card's claim, which a member can make up and no head can check (D-R3), so it cannot order
  a chain. The same knowledge reaches the head by two ways it can check: its own trips and its block layer's step times in the
  view's order (this section), and 5c.11's near lists (a member's NEARA names the keys nearest it by its own measure; the head
  measures every named key itself before it enters the view; decision 226, G.33 (a)).
- **Invariant DIR-I71:** a head's view is ordered only by the head's own measures (its trips, its block layer's step times)
  and its own weights; no card's claim (field 8) and nothing another device says enters the order (DIR-I19 restated for 5c.11).
- **mt-block's half (its lane's; exact text for chain-spec 8 or 26):** "The head writes `<MT_BLOCK_CARDS>\speeds.txt` (directory-spec
  10.14) at most once every 10 s and only when it changed: one line a member it measured and a block of this conversation,
  `KEYHEX MODELHEX FIRST LAST MS UNIX_S`, the key the card it chose that member by (chain-spec 26.7's chose_key; the card file's
  KEY), MS its own measure of that block's step on that member (Cand::speed: the HELLO's figure until the member answered, then
  the median of its last 8 answers' compute times), UNIX_S its time; written as speeds.txt.tmp and renamed over speeds.txt; at
  most 4,096 lines, the newest kept; nothing from field 8."
- **Tests:** mt-node's selftest BS (the parse: a good line, every bad shape, 4,096; the order: a slow key behind a faster one of
  the same trip, the median for a key with no entry, 10 ms with none, the order with no entry equal to v9.6t's); test_disk.py's
  NEW DK6 (DK4's frame: node 0's view of 0-9 capped at 2 by the test switch MTD_TEST_VIEW_CAP=2 with MTL_TEST: two of the three
  holders in its view; a speeds.txt naming those two at 800 ms and the third at 5 ms: the third's .card in C within 5 s and one
  of the two .gone; DIRSPEEDS used=3).
- **As built and run (round 438, mt-node v9.6u; tools\mt-dir\patches\r438-dir.py, tools\mt-link\patches\r438-node.py):**
  mt-view.h's `order_key`, `step_median` and the Observer's `step`; dir-proto.h's `step_of`; mt-node's `dir_speeds_parse`,
  `dir_speeds_tick`, `dir_step_of`, DIRSPEEDS, the test switch MTD_TEST_VIEW_CAP; the selftest's BS. dir-emu is not rebuilt (its
  order unchanged with the hook unset: its own round). DK6 (test_disk on v9.6u): the capped view two holders 0.75 s after node
  0's new start, the third in 1.5 s after speeds.txt, one of the two out, `DIRSPEEDS file=yes lines=3 used=3`; on v9.6t (the
  measure) no cap and no file read: three holders, never two. **Found writing DK6 (named, a new leftover):** a run renames to
  `.gone` only the files it wrote itself (dir_cards_write's own table), so a head started again keeps the earlier run's `.card`
  and `.route` files in C until a card of the same name is written again; DK6 moves them aside first. mt-block reading C then
  may take a member of an earlier run (its card's time bounds it: an hour at most).
- **Built (round 520, mt-node v9.6x; open item B.56 (a); specified before its code):** at its start, once C is locked
  (dir.lock: no other node writes it) and before its first view is written, the node renames every file of C named as it
  names a view's files (10.3: `KEYHEX-FIRST-LAST.card` and `KEYHEX-FIRST-LAST.route`, KEYHEX 64 lower-case hex, FIRST and LAST
  decimals of 1 to 5 digits) to `.card.gone` and `.route.gone` (over an older `.gone` of that name). An earlier run's view is
  not this run's: its routes name the earlier process's in-process dials, which ended with it, and its cards were that
  run's choice; a restart is the moment the whole earlier view left (DIR-I8). Said once, when there was any:
  `DIR: N card(s) and M route(s) of an earlier run in C renamed .gone (directory-spec 10.14: this run's view starts empty)`,
  with `, K kept (a rename refused)` when some could not be renamed (held open by a reader, or the folder refuses): those
  are written over by this run's view if their card comes again, as 10.4's refused rename. Nothing else in C is touched:
  speeds.txt (mt-block's), `.tmp` files, `.gone` files, any other name (D's own day.card when C is D). The view then comes
  back from the swarms as at any start; mt-block reading C in between finds no card and waits ("not chosen from this read
  on": a head running across its node's restart keeps the members it joined, its sessions are its own).
- **Invariant DIR-I72** (one run's view): from the node's first view write on, every `.card` and `.route` of 10.3's names in
  C was written by this run of the node, or its rename was refused and said.
- **Its tests:** the selftest's NEW ER line (the name's shape: a 64-hex name with two layer numbers taken, with `.route`
  too; 63 hex, upper-case hex, a third dash, a 6-digit layer, an empty layer, `day.card`, `speeds.txt`, a `.card.gone` and a
  `.card.tmp` not); test_dirlocal.py NEW L5 (a head started on a cards folder holding an earlier run's KEY-0-15.card,
  KEY-0-15.route and KEY2-16-31.card beside speeds.txt, day.card, notes.txt and an old KEY2-0-15.card.gone: within 2 s of the
  start the three renamed `.gone`, the four others unchanged byte for byte, the line "2 card(s) and 1 route(s) of an earlier
  run"; then `dir want` and `dir feed` of L3's published card: KEY-0-15.card written again within 2 s, the published bytes;
  on the binary before written down: the three files kept). DK6's move aside stays (its own frame).

### 10.15 A link partner's route through its partner session (mt-node v9.7d; open item E.17 (d); round 531, 28 Nov 2026; specified before its code)
*Why: block-layer-spec 7z's E.17 (d) entry (round 461): a head's view card whose link key is a link partner's (a session made
by `seek`, the lab's `--peers` today, the owner's paired devices once the pairing by code ships: program-spec 10.4, N-R3) got
no `.route` (link-path-spec 19: one session a key, "a partner already"), so mt-block read its field 11 (an address the link
never dialled, which may not answer) and judged its class by its key alone: under `mine` such a device was no candidate.
mt-block's rule needs no change (the route's OWN token is its proof); the half that closes it is this one. Decided here
(decision 246, the lane's):*
1. **No dial.** A view card whose link key is that of a partner session (made by `seek`, not closing) is never dialled while
   that session stands (DIR-I81): the dial would be refused anyway, and a second session of one key is what 19 forbids.
2. **Its route, when this side listens on the session** (its `seek` gave maps): the card's field-18 port gets a map on that
   session as a dial's map would (a local address 127.0.1.x:PORT of the partner pool, one x a session; a map of that port the
   partner session already has, the owner's own, is used as it is), and the route is 10.3's line `IP PORT NET OWN`: NET by
   the session's address as the link sees it now (10.3's spelling), the `relay` mark and NET following the session at the
   0.5-s look (10.7), OWN 1 only by 3b's OWNQ, which a paired head now also sends over a partner session of the card's link
   key (3b.7's gate unchanged: the session up and its directory datagrams allowed). Written within the 0.5-s turn after the
   card entered the view.
3. **When this side only exposes on the session** (its `seek` gave allow): no stream can be opened from here (link-spec's
   seek: maps or allow, not both), so no route; said once a card ("its partner session only exposes here"), looked at again
   every 30 s (a session made again with maps then gives the route).
4. **The far side decides what it exposes:** a stream to a port its `allow` list lacks is refused there (link-spec 3's
   REFUSED), mt-block's connect fails, and its candidate rule treats the route as a dead one (unchanged). Named, a
   requirement on N-R3: the pairing by code must make an owner's head listen on its partner session and the member expose
   its served ports there (its `open-ports` list, link-spec 15), or the route is written and refused.
5. **The session ends** (the partner dropped, `drop NAME`, or its name made again): at the next 0.5-s look the route is taken
   off and its `.route` renamed `.route.gone` (DIR-I8's rule for a route whose way is gone; said once), the map's 127.0.1.x
   given back to the pool with the session; the card stays in the view and is dialled by 10.3 as any other's 30 s later (its
   key no longer a partner). A dial's own route keeps 10.3's behaviour (named: a dialled route whose session closed keeps its
   file until the next dial's answer).

**Failure cases**
| Case | Seen | Done |
|---|---|---|
| the partner session is not up yet | its map listens; a connection waits for the session as any map's | the route is written at once (as a dial's whose answer came); mt-block's connect waits or fails over |
| this side exposes only | no map can carry a stream from here | no route, said once, again in 30 s (3) |
| the far side does not allow the card's port | REFUSED there | the connect fails; the candidate rule as for a dead route (4); named for N-R3 |
| the card's field 18 is missing | no port | no route (10.3's rule) |
| the partner pool of 254 addresses is full | dc_map_add fails | no route, said, again in 30 s |
| the partner dropped | no session at the 0.5-s look | route off, `.route.gone` within 2 s, the address back to the pool (5) |
| a partner session goes through a relay | 10.7's look | the route marked `relay` (DIR-I40), as a dial's |
| a stranger's card names a partner's link key beside its own device key | its card passes the five steps (its own signature) and its route goes through the partner session | harmless: the member that answers there greets with the partner's key, not the card's (block-layer-spec I23: never used), and the partner's OWNP is signed by its own device key, so it never opens for the card's (3b: no OWN 1) |

**Invariants:** **DIR-I81** a view card of a partner session's link key is never dialled while that session stands.
**DIR-I82** a route through a partner session is written only while this side listens on it, and taken off (`.route.gone`)
within 2 s of that session's end.

**Tests:** mt-node's selftest NEW PR (pure `dir_partner_route_rule`: listen with a port gives a route, expose gives none and
says why, no port none, a gone session takes the route off); NEW test_meet.py M7 (M6's frame, P's `seek` allowing the card's
port 45452 where an echo listens, W listening: W's `dir want` 0-9 puts P's card in W's view and within 3 s its `.route` reads
four tokens through W's partner session, an echo through it whole; then `drop lab` on W: `.route.gone` within 2 s) and M7b (W's
`seek` exposing instead: no `.route` in 10 s, its log saying once "only exposes").

## 11. The directory's tests (plan 03's round 03.4; specified and built 17 Nov 2026, its runs gathered for the end)
The fixed rule (14 Nov): an automatic suite of every case and invariant. Six hundred mt-node processes do not fit beside
the timing tests, so the directory's protocol is written sans-IO and run in an emulator of hundreds or thousands of
nodes in one process; a small test of real processes covers the glue and the wire.

### 11.1 The sans-IO interface (tools\mt-dir\dir-proto.h)
- A node is given a time and a message from a key (`on_message(DirIn{t, from_key, bytes})`), a tick (`on_tick(t)`),
  and the owner's acts (`publish`, `leave`, `want`, `ask`, `contact`); it gives back messages to keys (`outbox()`) and
  events (`events()`: a card new, gone, lapsed, a swarm joined, an answer, a TWICE). The DHT is outside the node: a
  message to the key "dht" is a lookup ('G' get_peers, 'P' announce), its answer a message from "dht" ('g').
- Rules every body keeps (EMU-I1..I3 below): no clock but the time given; nothing sent but through the outbox; every
  map it walks ordered.
- **THIS ROUND'S BODY IS THE FRAME ONLY (a named shortcut, replaced by 03.5-03.8):** a card is flooded to the first 8
  keys a node knows and to the heads that asked it (`W`); a head asks once by `Q` and is answered by `A` (at most 16
  cards); a newcomer with no contact asks the DHT every 5 s and says `J` to what it finds; a goodbye is a card marked
  gone one sequence later. The card is a stand-in too (key, block, sequence, issue time, lifetime; 650 bytes counted on
  the wire): 03.7 puts mt-card.h's card in its place.

### 11.2 The emulator (tools\mt-dir\dir-emu.cpp; tools\mt-dir\build-emu.ps1 builds tools\mt-dir\out\dir-emu.exe)
- One virtual clock in microseconds and one queue of events ordered by (time, the order they were made): one seed, one
  run. The trace's BLAKE2b (every delivered message and every node event) is printed with every case.
- The devices (9a.2's numbers): a region (4), an ASN label (20), a router class: open 15%, cone 45%, strict 40%. A
  pair's one-way trip is fixed for the pair: 5-40 ms in one region, 60-150 ms across; each message times U(0.9, 1.1),
  drawn on its own. Loss a datagram (`--loss`).
- Sessions: nothing reaches a pair without one. It opens when the first message is sent: direct when a side is open
  (1 trip), introduced when both are cone (3 trips), relayed when a side is strict (1-20 s drawn, and a detour of
  5-40 ms a pair on every message after). Messages sent while it opens wait. A first message to a device that is gone
  is lost (the dial fails); a device that goes offline closes its sessions. Several blocks of one device share its
  sessions and its byte counts (I2).
- Bytes: 62 a datagram, 650 a card, 1,000 each way for a new session, the link's KEEP 87 bytes every `--keep-s` (1 s)
  each way on an open session, summed when it closes.
- **v5 (03.8): idle sessions close.** A session with no datagram either way for 30 s closes (02.15's short contact:
  closed after 30 s idle), but a standing one (a link partner's, WH1's `pre_session`); the next datagram opens it again
  at its class's cost. A swarm's links (probes every period) and an observer's (heartbeats every 10 s) never idle that
  long; a head's measuring contacts do: DIR-I29 is then measured as it would be on the link.
- **v5's stand-in card** gains `room` (field 9's free places; 2 unless a case sets it) and `claim` (field 8's speed claim,
  a multiple; HV3), carried on the wire as two bytes.
- Partitions: a group a device, nothing crosses between two times (P44 sets two groups by device index).
- The fake DHT: M nodes (`--dht-nodes`), Kademlia's tables (K 20, drawn from the ids really in each bucket, as
  tools\chain-sim\dirsim.py), one lookup path with alpha 3, a one-way trip of 20-150 ms a DHT node; BEP 5's storage: at
  most 100 entries a key a node, kept 30 minutes, a full list replaced at random; a get_peers answer: up to 50 entries
  from each of the 20 closest, in a shuffled order. Hostile DHT nodes (`--dht-hostile random|near|tight:SHARE`, as
  dirsim.py: 'near' grinds 20 ids closer than any honest one at the target, 'tight' 60 only as close as the 20 closest
  honest) answer with the hostile ids closest to the target, hide every honest entry and drop announcements.
- Hostile directory nodes (`--hostile KIND:SHARE`, a share of the swarm's members): mute (never relays), old-cards
  (relays and answers the oldest card it holds of a key), hide (to a head, only hostile cards), twice (two cards of one
  sequence), join-flood (five JOINs a minute at one honest contact), liar-suspect and fake-swarm (no effect on the
  frame's body: 03.6 and 03.5/03.8 give them something to lie about), flap (offline 30 s, online 30 s), and
  announce-flood:X:SHARE (X colluders' identities stored with each honest announce; I3f runs x10 and x100 with 2,000
  identities of three hostile nodes). The pass rules hold at 20%; 50% and 80% are run to report what broke.
- The memory guard (the guide's section 2): a case stops when 3,000,000 events are in flight (`--max-inflight`), and a
  part of I2 whose cards held would pass 6,000,000 (`--max-cards`, about 900 MB) is not started (its JSON says so).
  With the frame's body (a head holds the whole block), I2's swarm of 2,000 (12 million cards) is not run.
- **v14 (round 331's helper, 19 Nov; decision 155 (4); tools\mt-link\patches\v95t-emu.py): a message waiting for a session
  dies with it.** A message sent while its session was still opening waited inside the emulator and was delivered when the
  session came up even when its sender (or its receiver) had gone offline meanwhile: going offline closed the sessions, and
  the waiting message did not know (G.27 (e), d3; a crashed member's queued JOIN or ALIVE reached others after its crash).
  Now such a message carries its session's identity and is dropped (counted `wait_dropped`, in every case's line) when that
  session no longer stands at its delivery: it never left its sender. A message sent on a session already up is in flight
  and arrives as before. Also in v14: an act (a case's check, a world change) no longer triggers the idle sweep, so a case's
  checks change nothing in the world (v13's checks could move the sweep by microseconds); the `liar-suspect` switch ignores
  the others' rule about its own accusations (5a.8).
- **v15 (round 333's helper, 19 Nov; tools\mt-link\patches\v95u-emu.py): its version only.** The change is the protocol's
  5c.6 (mt-view.h, mt-node v9.5u); the emulator's own code is v14's, so a case's trace differs from v14's only where a
  head reads an answer against another draw than v14 did (the new rule takes no random draw).
- **v16 (round 335's helper, 19 Nov; decision 161; tools\mt-link\patches\v95v-emu.py): the protocol's 5a.9 (mt-dir's
  headers, mt-node v9.5v), HV4's figure (5c.7) and a hook that reads.** `Emu::on_out` sees each message a node sends before
  it is sent (HV4 reads its heads' asks to their honest entries with it; it changes nothing). HV4 counts the draws a head began
  while those asks waited on the session's opening as one, its old count kept (`honest_source_within_2_draws`) beside the new
  (`honest_source_within_2_draws_opening_as_one`, `heads_with_draws_on_one_opening`, `most_draws_on_one_opening`); HV4's random
  draws are v15's.
- **v17 (round 339's helper, 19 Nov; decision 174; tools\mt-link\patches\v95w-emu.py): its version only.** The change is the
  protocol's 5a.10 (mt-dir's headers, mt-node v9.5w): every case's trace may differ from v16's (the fill's NEIGHBOR carries a
  card, a deaf minute asks outside, a lone start sends its card to its contacts); no case's code or random draw changed.
- **v18 (round 341's helper, 20 Nov; decision 187; tools\mt-link\patches\v95x-emu.py): the protocol's 5a.11 and 5c.8, and
  the caches.** mt-dir's headers (mt-node v9.5x): a member alone JOINs its reachable contacts first, a high NEIGHBOR moves
  the neighbour that holds the guard, a new member's card goes eagerly along links that relay, a head's source proves it
  gives what it lists, a deaf minute asks a member it did not ask in 10 minutes. And make_swarm's members' caches are 5a.11 (2)'s: each member's 8 contacts drawn among the swarm's
  reachable devices (members and pool) when the world has 8 of them, else among all, by the same draws as before, each with
  its flag (v17: among all devices, about one in seven reachable). Every make_swarm world changes with them (its overlay
  forms around the reachable members); the cases that build their own members (I2, I5, SP4's two keys, RL1 and the others
  that draw their own contacts) keep theirs. No case's rule changed.
- **v19 (round 343's helper, 20 Nov; decision 192; tools\mt-link\patches\v95y-emu.py): the protocol's 5a.12 and 10.8 (3),
  and the drops counted.** mt-dir's headers (mt-node v9.5y): a quiet neighbour asked for our own card, dropped after three
  unanswered asks; a GOSSIP or IHAVE of our own key no longer counted as relaying; a member alone that JOINed each of its
  contacts once searches. Every case's line gains `drops`: over the honest members, the neighbours they dropped as silent
  (5a.9, 5a.10) and by the asks (5a.12), each split by whether the neighbour was honest or hostile (read from the nodes
  at the case's end; it changes nothing in the world). `--own-ask-s S` sets the asks' cycle (0: off; a diagnosis switch).
  No case's rule or random draw changed; every trace may differ from v18's.

### 11.3 The cases (each a JSON line: case, seed, pass, rule, measures, trace)
| Case | Setup | Pass rule | The frame's expected result |
|---|---|---|---|
| DE0 | 50 nodes, seed S twice, seed S+1 once | the two seed-S traces equal, the other differs | pass (passed at writing: the emulator's own check) |
| D-01 | 200 members, 10 heads, 100 joiners one every 6 s | every head has the joiner's card <= 2 s, 99 of 100 (**decision 150, v12:** the 2 s from its publication for an open joiner, from its first session to a swarm member being up for a cone or strict one; that opening reported and <= 11.2's 20 s; **v17, 5a.10 (4):** at 20% mute a lone joiner's card also goes to its other contacts; its misses there are joiners whose first session up is a mute's, their honest contacts relayed: named; **v18, 5a.11, 5c.8:** its caches reachable first, its card eagerly along relaying links, heads' sources that give nothing replaced; decision 186: the figure holds at 20% mute too) | only open joiners pass |
| D-02 | 200 members, 10 heads, 100 asks | the answer within one trip of the ask (x1.1, plus a relay's detour), nothing sent to a third party | pass |
| D-03 | 200 members, 10 heads, 50 goodbyes and 50 crashes | goodbye gone at every head <= 0.5 s; crash <= 5 s p95, <= 30 s max (**decision 154, v14:** the goodbye gone at every head that ranked the member <= 0.5 s in 95 of 100 head-trials, one goodbye at one such head a trial, and <= 1 s in all) | goodbye passes, crash fails (no failure detector) |
| D-04 | 200 members changing a card a minute, a head's first source crashes | the view right by sequence within 5 s in 99% of the checks, no card lapses while its member is online | (03.8) |
| D-05 | as D-04, the head's sources: honest, old-cards, hide; with `--hostile` also a share of the swarm's members (v28, round 521) | the view right by sequence within 5 s in 99% | (03.8) |
| D-06 | a pool of 400, 200 online, 10% leave (70% goodbye) and 10% arrive a minute, 35 min | 99% of the head-minutes right within 5 s (**decision 152:** the oracle orders last only what a source itself saw DEAD twice, 12.5; a joiner counted from its first session up, as D-01; **decision 154, v14:** a member demanded only after it stood 5 s without a break in the truth's TOP: the oracle sampled each second over the 5 s before the check, the samples intersected; **decision 202 (3), v22:** that TOP over every online member that published, a member demanded once its card is out 5 s) | fails (crashes) |
| D-07 | 200 members (announcers: the open ones), 100 newcomers with no cache | joined <= 10 s, 99 of 100 (**decision 154, v14:** a cone or strict newcomer counted from its first session to a member up, that opening reported and <= 11.2's 20 s, none in 60 s a fail; an open one from its start) | (03.5) |
| D-07n | every holder cone or strict, one open member of block 1 observing | joined <= 30 s, 99 of 100 (**decision 150, v12:** 95 of 100 within 30 s, every one within 60 s) | fails (M1 is 03.5's) |
| P44 | 400 of a pool of 800 online, churn as D-06, split in two from 300 s to 900 s | each half right while split; every view right from 990 s on (**decision 152:** D-06's oracle, its last and its joiners; **decision 154:** D-06's samples; **decision 202 (3), v22:** D-06's TOP) | fails |
| I2 | 600 devices in 4 swarms, 1,200 head devices observing all 4 (X = 6), a change every 10 min, 60 min; one swarm of 2,000 | mean sent and received <= 12,500 B/s, the busiest <= 2x; a head <= 512 cards; sessions <= N_DIR | fails (the flood; a head holds every card); round 702 (decision 262): run only when named (run_dir.py --only I2), out of the regular list (no result within 4 h on v24 and v34: G.27 (bv)) |
| I3 | 600 members, the open ones announce; 10,000 DHT nodes, 20% 'near' | >= 8 honest holders in 99% of 300 lookups | fails (one point, one path) |
| I3f | announce-flood x10 and x100, 300 new heads by the DHT | >= 1 honest source in 99%, a view >= 8 honest | fails |
| I5 | 600 members in 12 blocks over 20 ASNs, each ASN down 40 s in turn | every block keeps an online holder; the head drops the downed members <= 30 s | the first half passes, the second fails |
| I3b | 03.5: I3 with the density check off | as I3 | fails (predicted, as round 198): a control; round 702: run_dir.py says its FAIL "PASS (fails as designed)" and a pass "FAIL (passed: the control did not fail)" |
| WH1 | 03.5: 200 members, 100 heads with no cache, the DHT off, each with its link partner (a holder, a session that stands) | joined (a card from an entry) <= 2 s, 99 of 100 | (03.5) |
| SW1 | 03.6: 600 members, 20% liar-suspect, 60 min (50 honest observers every 2 s) | no honest member DEAD at an honest one > 30 s; false DEADs <= 5 an hour; DIR-I2 at every honest member | (03.6) |
| SW2 | 03.6: 600 members, 5% slow (2 s), 60 min | false DEADs <= 1 an hour (v22: 5a.15 is its cause's fix; v24: 5a.15 (2b) for a refuted death SYNC carries to members that saw its SUSPECT) | (03.6) |
| SW4 | 03.6: 200 members; 10 join-flood nodes in 3 networks at one contact (50 JOINs a minute), 2 min | its view >= 3 honest neighbours, never two of one network, every second (v22: 5a.13 is its cause's fix) | (03.6) |
| SW5 | 03.6: 200 members; X's active neighbours made liar-suspect and mute, 5 trials | X ALIVE again at every honest member <= 62 s after the attack began | (03.6); round 702: section 16's SW5 row (the self-check's period and its repeat, their code owed) |
| SW6 | 03.6: 200 members, 50 crashes of members with >= 3 neighbours, one every 6 s | DEAD (its card out) at every online member <= 2 s p95 (**decision 152:** <= 5 s p95, D-03's crash figure) | (03.6) |
| SW7 | 03.6: 200 members, a node asleep 20 s (no tick, nothing heard), 10 trials | no SUSPECT from it in its first second after; its incarnation raised by one | (03.6) |
| SP1 | 03.7: 600 members, 10% mute; 100 re-issues, one every 6 s from 300 s | every other honest online member holds the card <= 5 s after its issue, 99 of 100 (v9.5t: at 20% mute, 5a.7's silent neighbour dropped is its cause's fix; v9.5v: judged item by item, 5a.9; v9.5w: a member among mutes takes the offers with cards, asks outside in a deaf minute and judges by what that brought, 5a.10; v9.5y: a quiet neighbour asked for our own card, 5a.12) | (03.7) |
| SP2 | 03.7: 200 members re-issuing every 2 min; a member asleep 10 min, 5 trials | every card fresh at its wake in its store <= 10 s after | (03.7) |
| SP3 | 03.7: SP1 with 5% loss and no hostile member | as SP1 (DIR-I17; v9.5t: 5a.8's cut rule and 5b.4's second GRAFT are its causes' fixes) | (03.7) |
| SP3c | round 366 (dir-emu v25): SP3's world (600 members, 5% loss, no hostile member) and D-03's 10 heads; 30 crashes (offline, no LEAVE) one every 6 s from the 20th minute, each of an honest online member with >= 3 neighbours (SW6's draw), each followed 90 s | D-03's crash figure (DIR-I1): DEAD (its card out) at every online member, and gone at every head that ranked it at its crash (one head-trial a head), <= 5 s p95 and <= 30 s max; a crash not so within 90 s counts as never | (9a.9 (1): is every ticket holder voided by 5a's others' rule, DIR-I32?) |
| SP4 | 03.7: two swarms of 200, one device in both under one key, 5 heads observing both | its block-0 card at every member of swarm 0, its block-1 card at every member of swarm 1, both at every head; no TWICE | (03.7) |
| SP5 | 03.7: 200 members; one publishes a hand-over card (field 11 loopback) | held by no other node 30 s later | (03.7) |
| SP6 | 03.7: 200 members, 5 heads, 5% loss; a head's EXEV of 40,000 bytes, a member's EXVF, a forged EXVF sent by a member | the two at every honest online member and every head <= 10 s; the forged one held by nobody | (03.7) |
| HV1 | 03.8: 600 members, 20% `hide`, 50 heads, 60 min (**decision 154, v14:** each head given 8 contacts, as a real head's search gives 8 entries; 3 let a head start among hiders only) | every head's best 16 hold >= 8 honest members in 99% of head-minutes | (03.8) |
| HV2 | 03.8: 600 members over 20 networks, 50 heads | every head's view holds >= 2 networks (every minute from 120 s) | (03.8) |
| HV3 | 03.8: 60 members; a claimer (10 times the speed in its card) and its honest twin on one device; 20 heads | every head that measured both orders its view by its own measured trips only, and measures the two within 25% | (03.8) |
| HV4 | 03.8: 200 members; 10 `fake-swarm` nodes in their own swarm; 20 heads whose entries are 3 of them and 1 honest member | >= 1 honest source within 2 draws in every head (**v16, decision 161: the draws begun while its asks to its honest entry waited on that session's opening count as one, 5c.7**); the disagreement said | (03.8) |
| HV5 | 03.8: 200 members, 20 heads each knowing one member (a cache hint), 60 min | every slot but the cache's re-drawn >= 1; the cache's source the same key throughout while it answers | (03.8) |
| RB1 | 5c.19 B1: D-04's world; each head's slot 0 turned every 60 s from 60 s (a test switch), its new sessions opening in 1-20 s | DIR-I109 at every tick; no kept list's key out of P before its slot's new source's first TOP of that salt or 30 s while its card is held fresh and its member online; the view right within 5 s in 99% of the checks | (5c.19; its control `--recover 0` counts the gap) |
| RB2 | 5c.19 B2: D-04's world; at 60 s the three sources of every head crash at once | every head's three slots emptied at one moment within 26 s of their last word, three answering again by 110 s; no B2 at any other time | (5c.19; its control, the 30-s rule, fails the first part) |
| RB3 | 5c.19 B2's guard: D-04's world; each head's own line down 8 s, 9 s or 20 s from 60 s (the heads in turn; the line-down switch a test switch; round 922) | no B2 at any head, in either arm; every 8-s and 9-s head's sources at 120 s are its sources at 59 s (the 20-s heads' read only) | (5c.19) |
| RB4 | 5c.19 B3: D-04's world; at 50 s 20% of the members leave (goodbye) and 10% crash; at 60 s every head's sources crash | DIR-I111 at every take (an oracle); the takes of a device offline reported against the control's | (5c.19) |
| RB5 | 5c.19 B3 among liars: HV1's world with 20% `liar-suspect` in place of `hide` | HV1's rule; the liars' share of the heads' slots reported against the control's | (5c.19) |
**03.8 changes the head's side of the cases** (dir-emu v5; the rules as written here first): a head's "view" in D-01,
D-03, D-04, D-05, D-06 and P44 is its **ranked set** (5c); "right" is checked against an **oracle** (the same TOP rule
over the truth: the honest online members whose card is out at least 5 s, their 16 nearest a salt by XOR with the caps,
over the head's three salts): no member offline 5 s in the ranked set, and every member of the oracle's set held at its
latest sequence; D-05's checks start at the head's third minute (the hiding check's own 60 s and three heartbeats:
G.5 (f)); D-02 times OBSERVE to its first TOP; D-04 and D-05 set the head's three sources by a test switch
(`DirNode::set_sources`, named) so the case tests the failing source, and re-draws go through them; I2's head bound is
the written view (512), its store reported; I3f's sources are the Observer's.
`python tools\mt-dir\test\run_dir.py` runs them all at seed 1 and the hostile switches at 20%, 50% and 80% (each
with the case that shows it); results to tools\mt-dir\test\results.jsonl (`--out` for a round's folder).
**As built (dir-emu v11, round 326, 19 Nov; tools\mt-link\patches\v95q-emu-d02.py, -d03.py, -d05.py):** the cases' own
faults that round 325's first whole run showed, fixed as their rules are written above: D-02 asks one of the head's
sources (its session stands: the heartbeats; a contact's had closed idle, v5) with that source's own salts, and times
the first full TOP (a heartbeat in flight is not the answer); D-03's heads are those whose ranked set held the member at
its leave (not every store that held its card: a spare's or a draw's is held, never ranked, and no UPDATE about it
comes); D-05's oracle ranks its 20 hostile sources too (members of the swarm: they take places in every honest TOP);
(v11b, v95q-emu-d04.py) D-04 under `hide` is checked from the hiding count's own time as D-05 is (its given sources may
be hiders: none is counted in an hour's first 2 minutes, then 60 s and 3 strikes). The protocol's causes are 5a.3, 5c.3
and 5.1c (mt-node v9.5q); D-07n's helper is built as 5.1c says.
**As built (dir-emu v12, v12b and v12c, round 328, 19 Nov; tools\mt-link\patches\v95r-emu-cases.py, v95r-spares.py,
v95r-emu-twice.py):** decision 150 (the founder, 19 Nov
15:08) and the cases' own faults that round 327 showed, as their rules are written above: **D-01** counts its 2 s from an
open joiner's publication, and for a cone or strict joiner from its first session to a swarm member being up (the
emulator's sessions, `Emu::on_open`; the earliest one made after its card), reports that session's own opening
(`opening_*`, each <= 20 s, else a fail) and the time from the card to it (`card_to_session_*`: the joiner's JOINs to
offline contacts, the directory's own, before it); a joiner with no session to a member in 60 s is checked then (a
fail); **D-07n** passes with 95 of 100 within 30 s and every one within 60 s (`joined_in_60s`, `max_s`); **SP4**'s heads
are judged as 03.8 says for every head check, by the oracle: each head node of a block holds the key's card of that
block exactly when its oracle ranks it there (a head holds its ranked set, not a swarm: "both at every head" predates
03.8), never the other block's card, and at least one head ranks it in each block; 20 heads (with 5, seeds 1-3 each
ranked it in 2 head nodes of 10, and a seed whose 5 heads rank it in neither block would pass empty); **I5**'s head "drops" the downed members from its ranked set (5c), not
its store (a source's or a spare's card is held, never ranked: as D-03's v11 change); **RL1**'s 10% relays are 10% of the
members, drawn among the open devices (a relay is a reachable door: DIR-I25), the router classes unchanged (15% open:
round 327's case gave 68 offers of which 11 open, and no member could list 8); **SP6** reads the EXVF's t at 71 (5b.3).
(v12c, v95r-emu-twice.py) **the `twice` liar** shows its two cards in its JOINs and NEIGHBORs too, in turn, not only in
its GRAFT answers: its JOIN at its publication carried its first card, its contact spread that one, nobody GRAFTed from it
and its attack never took place; TW1 passed on v11b only through the 200 ms probes' churn, and failed on v12 (no TWICE
anywhere, seeds 1 and 2). The protocol's causes: 5a.4, 5b.3, 5c.4 and 12.10 (mt-node v9.5r).
**Decision 152 in the checks (dir-emu v13, round 329's helper, 19 Nov; tools\mt-link\patches\v95s-emu.py):** **SW6**
passes with DEAD at every online member <= 5 s p95 (D-03's crash figure; its measures unchanged). **D-06 and P44**: (1)
the oracle's TOP of a salt is computed once for each current source of the head that serves that salt (source i serves
salts i and i + 1), each with the keys **that source** holds last (its own DEADs twice in the hour: `DirNode::marked_last`,
the record its TOPs use), and the oracle's set is their union (the head ranks the union of its sources' lists); a salt
with no current source orders none last (no record to read: named); (2) a member that comes online during the case
(`go_on`) is in the oracle only from its card's publication when its device is open, and from its first session to a
swarm member's device being up when it is cone or strict (the earliest one made after it came online, `Emu::on_open`, as
D-01's v12 reference; with no such session within 60 s of coming online it counts from then, as D-01's v12 limit), each
with the check's 5 s; the members online from the start count from their publication as before. Every other rule of
D-06 and P44 is unchanged (no member gone 5 s ranked; every oracle member held, ranked). The checks read the world and
change nothing in it: a seed's trace is what the code gives without them. **Its smokes (19
Nov, not a verdict):** SW6 seeds 1 and 2 pass (p95 4.372 and 4.442 s: v12c's own figures, the same world: SW6 has no
head and no goodbye); D-06 for 6 minutes (`--minutes 6`, seed 1, 42 s of wall time): 14 of 20 head-minutes right (the
35-minute run is the verdict); DE0's trace on v13 8f5f5849.. (v12c add08121..: 5a.5's UPDATEs and 5c.5's reads change
the world).

**Decision 154 in the checks (dir-emu v14, round 331's helper, 19 Nov; tools\mt-link\patches\v95t-emu.py):** **D-03**'s
goodbye passes when the member is gone at every head that ranked it within 0.5 s in 95 of 100 head-trials (a head-trial: one
goodbye at one head whose ranked set held the member at its leave) and within 1 s in all; its line keeps the earlier figure
(`goodbye_all_heads_0_5s`) beside `goodbye_head_trials`, `within_0_5s`, `within_1s`, `goodbye_p95_s` and `goodbye_max_s`.
**D-06 and P44** demand a member only after it stood 5 s without a break in the truth's TOP: at T - 5, T - 4, ..., T - 1 and T
(the check) each head's oracle (decision 152's) is computed and the six sets intersected; the gone side is the check's own
(no member gone 5 s ranked), so the two windows are alike: a crash leaves the truth at once and a newcomer is listed in 1-2 s.
**HV1**'s heads are given 8 contacts (`make_swarm`'s `head_contacts`; HV2 keeps 3). **D-07**'s cone or strict newcomer counts
from its first session to a member's device being up (`Emu::on_open`, the earliest made after it came online; none in 60 s
a fail), that opening reported (`opening_*`, each <= 20 s, else a fail) with the time from its start to it
(`start_to_session_*`); an open one from its start; D-07n is unchanged (decision 150). The checks read the world and change
nothing in it. **Its smokes (19 Nov, not a verdict: dir-emu v14 and a candidate of the same source, one at a time, each
under 60 s; no hostile switch):** DE0's trace fadb1677.. (v13 8f5f5849..); D-03 seeds 1 and 2 pass: the goodbye within 0.5 s in
162 of 163 and 123 of 123 head-trials, within 1 s in all (the longest 0.507 and 0.488 s), the crash p95 4.087 and 4.399 s;
D-07 seeds 1 and 2 pass, 99 and 100 of 100 (p95 4.69 and 3.57 s from the reference, the slowest 13.35 s; each first session up
a direct one, 0.06 s at most, 2.8 s at most after the start); D-07n seeds 1 and 2, 98 and 98 within 30 s, all within 60 s;
D-01 seed 1 with 30 trials, 23 of 23; D-06 for 6 minutes, 20 of 20 head-minutes (v13: 14 of 20; the 35-minute run is the
verdict); SP3 with 200 members and 20 cards, seed 1 20 of 20 (v13 18), seed 2 19 of 20; SW6's p95 3.961 and 4.417 s; SW7, SP4,
D-02, AV1 and AV2 pass. **Two not passing:** HV4 seed 1, 19 of 20 heads (v13 20; seed 2 20); SP6 seed 1, the EXEV at none of
200 members (seed 2 passes): its head never took a source in 9 draws, every SAMPLE answer of an entry read against the draw
before it (5c.5's rule after one lost answer: the "at most once" of 5c.5's failure table does not hold while draws come
within 30 s of each other; read from the code and the head's events, not traced to the answer; G.27 (i)). The protocol's
pieces without v95t-graft.py pass SP6 seed 1 and with it fail: the second GRAFT changes the world, the chain is v9.5s's.
`wait_dropped` (11.2): D-03 113 and 87, D-06 123, SW6 46 and 49, the others 0.

**Round 358 in the checks (dir-emu v22, round 358's helper, 23 Nov; decision 202 (2), (3); tools\mt-link\patches\v96c-dir-emu.py):**
**D-06 and P44**: decision 154's samples read "the truth's TOP" through 03.8's oracle, which counts a member only once its card
is 5 s out; so for 5 s after a newcomer's card every honest source lists the newcomer (it holds it) while the truth's TOP still
holds the member it displaced, and that member was demanded although no honest source may list it. Decision 154's own words
("a newcomer is listed in 1-2 s") take the newcomer at once. On dir-emu v21, seed 1 (round 358's runs D-F on diagnostic copies,
their traces v21's), about 65 of D-06's 90 failures were such a member. The TOP the samples read is now over every online member
that published (a joiner from its first session up, decision 152), and a member is demanded once it stood 5 s in it and its own
card is out 5 s (a joiner's first session up 5 s); the gone side is unchanged. On v21's world (run F): D-06 288 of 310 head-minutes
(232 before), P44 29 of 100 split and 9 of 50 after (26 and 7). **TW1**: 3a.8's restatement (decision 202 (2)): the TWICE demanded
at every honest online member that took a card of the key (m6), `knew`, `knew_hold_twice` and `never_knew` in its line. The
checks read the world and change nothing in it. **Named (G.27 (bc)-(be)): P44's own faults, found by run F, not built:** (bc) its
first split check (330 s) comes 30 s after the cut, when a head first replaces a source across it (5c's 30 s of silence): 148 of
its failures; (bd) a member whose five neighbours all sit across the cut is accused by nobody on this side and stays ALIVE in its
stores through the split, taking TOP places; (be) after the heal the halves' cards do not come back within the 5 minutes checked.
**On dir-emu v22 (run I, results\r358):** TW1 PASS at seeds 1-3 (the members that knew the key 193, 198 and 198, every one holding
the TWICE; never_knew 7, 2 and 2; seed 1's trace v21's); D-06 307, 307, 306 (5a.14's runs); P44 4 of 100 split and 6 of 50 after,
7 and 5, 13 and 3 at seeds 1-3: FAIL, open on (bc)-(be), each a design question of its own (when a head may judge a cut, how a
member nobody on this side can probe leaves this side's stores, how the halves' records meet) for a round with a spec first.

**Round 359 in the checks (dir-emu v23, round 359's helper, 24 Nov; decision 204; tools\mt-link\patches\v96c-dir-emu23.py):** no
case's rule, oracle or random draw changed. The protocol's headers carry 5a.15 (2a). Every case's line gains `records`: over the
honest members, the records of an earlier life ignored (`old_life`, 5a.14), the records of a lower incarnation answered with the
ALIVE held (`beaten`, 5a.15) and those left unanswered (`unbeaten`, 5a.15 (2a)), read from the nodes at the case's end as `drops`
is (it changes nothing in the world). A seed's trace is v22's for as long as no record is left unanswered.
**On dir-emu v23 (24 Nov, results\r359; evidence, not a verdict):** every figure is v22's and 30 of the 31 lines carry v22's
trace: SW4 120 of 120 at seeds 1-3; TW1 PASS at seeds 1-3 (the members that knew the key 193, 198 and 198); D-06 307, 307 and 306;
P44 4 and 6, 7 and 5, 13 and 3 (FAIL, open on G.27 (bc)-(be)); SW2 0, 1 and 1 episodes (PASS, FAIL, FAIL: both traced, 5a.15's
round 359 paragraph, G.27 (bi)); the non-hostile list at seed 1 16 of 16 (SP6's trace moved: `unbeaten` 3); D-06 at 20% mute 168
(`beaten` 0: its fall against v21 traced there too, G.27 (bk)).

**Round 361 in the checks (dir-emu v24, round 361's helper, 24 Nov; decision 209; tools\mt-link\patches\v96d-dir-emu24.py):** no
case's rule, oracle or random draw changed. The protocol's headers carry 5a.15 (2b). `records` gains `beaten_seen`: over the
honest members, the answers to a record seen 30 s or more before (a part of `beaten`), read at the case's end as the others are. A
seed's trace is v23's for as long as no such repeat meets an ALIVE that beats it.
**On dir-emu v24 (24 Nov, results\r361; evidence, not a verdict):** SW2 0, 0 and 0 episodes (PASS at seeds 1-3; v23 0, 1 and 1);
SW4 120 of 120 and TW1 PASS at seeds 1-3 (v23's traces); D-06 302, 307 and 306 (seed 1 moved by one answered frame and the draw
after it: 5a.15 (2b)'s runs; seeds 2 and 3 v23's traces); P44 7 and 5, 9 and 5, 13 and 4 (FAIL, open on G.27 (bc)-(be)); the
non-hostile list at seed 1 16 of 16 (15 traces v23's; SP6's moved, `beaten_seen` 2).

**Round 366 in the checks (dir-emu v25, round 366's helper, 24 Nov; tools\mt-dir\patches\r366-emu25.py): NEW SP3c, crashes under
SP3's loss.** Why: round 363's model (9a.9 (1)) found that at 5% loss 5a's others' rule (an accuser named in two of X's refutations
within an hour counts nothing about X, anywhere, for an hour; DIR-I32, kept by 5a.8) voids every ticket holder of X within minutes, so
that X's crash is never detected: no accusation counted, no suspicion timer started. SP3c asks the same of mt-swarm.h itself. The case is
the row above; nothing in it is tuned to pass. Its rule is D-03's crash figure read both ways the cases read it: as SW6 (DEAD, its card
out, at every online member: the worst member a crash) and as D-03 at the heads (each head whose ranked set held the member at its
crash: one head-trial), <= 5 s p95 and <= 30 s max over the crashes; a crash not so within 90 s counts as never (its holders' tickets
lapse 180 s after their issue, and an accuser voided stays voided for the hour). The members that crash in the case are left out of
every other crash's count. Its measures (the case's line): the time until DEAD at every online member and at every ticket holder X had
at its crash (p50, p95, max, never), D-03's head-trials (p95, max, never); the crashes no online member held SUSPECT or DEAD at any
second of the 90; at each crash, X's ticket holders and those whose own accusation of X is voided where it is made (the pair
(X, holder) cut at the holder: 5a's rule drops a node's own SUSPECT before it is counted or sent), how many crashes had every holder so
voided and how many some; at the first crash and at the case's end, the distinct (subject, accuser) pairs cut at any online member and
the cuts a member holds; the honest members' own accusations, refutations and dropped records; DIR-I2's bytes (mean and busiest sent).
`--crash-log FILE` appends one JSON line a crash: X's degree, each holder's time and whether it is voided at itself, at how many members
each holder is voided, the members holding a cut about X and the accusers cut, the first second a member held X SUSPECT and the most
that did. Options: `--minutes M` the first crash (20), `--trials N` the crashes (30), `--heads N` (10; 0 none), `--nodes N` (600),
`--loss P` (0.05). The test reads each node's cuts from its Swarm through a member pointer taken in an explicit instantiation, where
C++ checks no access (a named test read: mt-swarm.h is unchanged, so mt-node's sources are too); the checks read the world and change
nothing in it. No other case's code, rule or random draw changed: every other case's trace is v24's.
**On dir-emu v25 (24 Nov, results\r366; evidence, not a verdict; each run registered in scratch before it ran):** SP3c FAIL at seeds
1 and 2. Seed 1: 25 of 30 crashes never DEAD at any member or head within the 90 s, and no member held the member SUSPECT at any
second of them (no timer started anywhere): at each, every ticket holder (five; one had four) had its own accusation voided at itself;
the other five crashes had exactly one holder not voided, so DEAD came by the suspicion timer's ceiling (20 s, C = 0) at 22.2-24.4 s;
144 of 149 holders voided, 141 of those pairs cut at 95% or more of the online members (the others at 40-84%); 2,825 distinct
(subject, accuser) pairs cut at the first crash (1,200 s), 2,805 of them held by a member on average; head-trials 23, 19 never. Seed 2:
22 of 30 never (every holder voided: 21 crashes with five, one with three), the other eight DEAD by the timer alone (one holder counted:
22.0-25.9 s; two: 15.9 s); 137 of 146 holders voided (135 of those pairs at 95% or more of the members), 2,816 pairs at the first
crash; head-trials 26, 18 never. The baseline (a scratch build in which the others' rule never cuts; seed 1): every crash DEAD at every
online member and at every head-trial (members p50 3.49 s, p95 7.93 s, max 10.9 s: FAIL by D-03's 5 s p95 alone; in four of its five
slowest crashes every holder went DEAD within half a second of the others, as a timer does: not traced), but the honest members
sent 27.7 kB/s against v25's 14.4 (both above DIR-I2's 12.5; not traced), with 15,198 refutations against 5,645. In that build 62
first-seen ALIVEs of the incarnation a SUSPECT held cleared it (none about a crashed member). The list on v25 (seed 1, twelve of round
361's sixteen lines: DE0, D-02, D-03, D-07, D-07n, SW6, SW7, SP4, SP6, HV4, AV1, AV2): every one PASS with v24's trace and figures;
D-01, SP1 and their plumtree lines owed, with SP3c at seed 3 and the baseline at seeds 2-3.

**Round 369 in the checks (dir-emu v26, round 369's helper, 24 Nov; decision 211; tools\mt-dir\patches\r369-emu26.py):** no case's
rule, oracle or random draw changed. The protocol's headers carry 5a.16 (mt-node v9.6g's). `--probe-tries N` and `--dead-floor-s S`
set SwarmConf's (as every timer). Every line gains `swim`: over the honest members, the flags taken (5a.16 (1)), the cuts said by a
raise, the DEADs at once held by the floor and the first-seen ALIVEs of the incarnation suspected kept SUSPECT (5a.16 (5)), read at
the case's end (it changes nothing in the world). SW1 and SW2 count the slow members' false-DEAD episodes apart
(`false_dead_episodes_slow`). A seed's trace is v25's only where no probe fails, no node is SUSPECT and no refutation names a cut
accuser: the third PING and the floor reach every case with a crash or a loss. One fault of the emulator, mended: its `fmt` cut a
line at 2,047 characters, and v26's case line (its version and `swim`) passed it (SP3c's first run; `fmt` now sizes itself; the
first build kept as tools\mt-dir\out\dir-emu-v26-first-build.exe, its run as results\r369\v26fb-SP3c-s1*, the same trace).
**On dir-emu v26 (24-25 Nov, results\r369; each run registered in scratch before it ran; evidence, not a verdict):** **SP3c FAIL at
seeds 1-3 by D-03's 5 s p95 alone: every crash DEAD at every online member and at every head-trial within the 90 s** (members_never
0, never_suspected 0, no holder's accusation voided, at every seed; v25: 25 and 22 of 30 never at seeds 1-2): the members' p50 4.86,
4.93 and 4.88 s, p95 6.27, 5.71 and 6.00 s, max 7.14, 6.05 and 8.18 s; the heads' p95 5.24, 5.64 and 5.78 s (max 5.52-5.82 s); the
honest members made 1,679-1,740 accusations and refuted 1,530-1,587 (v25 at seed 1: 20,452 and 5,645); a member sends 8.19-8.35 kB/s
(v25 14.4; round 366's build without the voiding 27.7), the busiest 21.8-25.6 kB/s; `floor_held` 10,489-13,499. **D-03 FAIL** (its
crash p95 5.39 s, max 5.67 s; v25 4.70 and 5.23 s; the goodbye as v25's) **and SW6 FAIL** (p95 6.01 s, max 6.89 s; v25 3.97 and
4.84 s). Apart (registered as run F): with no floor D-03 gives 5.30 s and SW6 5.36 s, so the third PING over 11.2's cross-region trips
is most of the rise (D-03: 0.59 of 0.68 s; SW6: 1.39 of 2.05 s); with two PINGs and no floor both give v25's traces and figures
exactly (02431ab5.., 0d08973c..): the flag and 5a.16 (5) leave a world with no cut and no same-incarnation ALIVE as it was. The other
fourteen of the sixteen lines at seed 1 PASS; D-01 (both), D-02, D-07, D-07n, SP1 (both), SP4, HV4 and AV1 keep v25's (v24's)
traces; DE0 (its two seed-1 traces equal), SW7 (`floor_held` 1,791), SP6 and AV2 moved, their figures within their rules. **SW2
FAIL, FAIL and PASS at seeds 1-3: 16, 18 and 0 false-DEAD episodes (15, 18 and 0 of them slow members'; longest 42, 10 and 0 s;
v24: 0 at every seed), and a member sends 22.5, 20.4 and 16.1 kB/s (v24 3.72, 3.66 and 3.46; the busiest 24.5-28.8 kB/s), the slow
members' mean LHM 5.82, 5.24 and 5.39 (v24 1.26, 1.07 and 1.11); 1.25-2.27 M flags taken, 899-1,749 cuts said by a raise: 5a.16's
What it costs, in the real code, worse than the model's.** **SW1 FAIL at seeds 1-3 by DIR-I2 alone:** no honest member DEAD at an
honest observer at any seed (0 episodes; the floor held no DEAD at once there: `floor_held` 0), but a member sends 52.6, 47.1 and 46.1
kB/s (the busiest 49.4-55.6 kB/s) against DIR-I2's 12.5. v25 at seed 1 (run B, registered before it ran) FAILs by it too: 42.6 kB/s
with no episode. SW1's world was over DIR-I2 before 5a.16 (it was not run to its end from v21 to v25), and the liars counted until
each subject's own cut add about a quarter at seed 1 (52.6 against 42.6 kB/s; 6.1 M flags taken; 3.1 M records answered by 5a.15
against v25's 0.8 M); wall time 5,956-7,026 s a seed (v25 5,979 s), about 5.5 GB of the emulator's memory (v25 the same).

**Round 372 in the checks (dir-emu v27, round 372's helper, 25 Nov; decision 213; tools\mt-dir\patches\r372-emu27.py):** no
case's rule, oracle or random draw changed. The protocol's headers carry 5a.17 (mt-node v9.6h's). `--answer-cap-s S` and `--ping-gap
G` set SwarmConf's (as every timer). `swim` gains `ans_taught`, `ans_late` and `ans_forgot`; every line gains `frame_bytes`: what the
honest members' devices sent (devices with no hostile node and no head), by frame type, by the events inside EVENTS, PING and ACK
frames (a refuting ALIVE apart), handshakes, KEEPs and raw datagrams, with their online seconds (read only; emulator-only code). A
seed's trace is v26's wherever no ACK comes after its PING's own timeout; in this emulator only a slow member makes one (a trip is at
most 1.1 times what `rtt_of` says, under the timeout's 200 ms; loss drops, it never delays).
**On dir-emu v27 (25 Nov, results\r372; each run registered in scratch before it ran; evidence, not a verdict):** with
`--answer-cap-s 0` D-03 and SW6 give v26's traces and figures (the off switch is v9.6g's probe). **SW2 PASS at seeds 1-3: 0, 0 and 0
false-DEAD episodes** (v26: 16, 18, 0; v24: 0, 0, 0), a member sends 3.37, 3.34 and 3.22 kB/s (the busiest 4.85-5.18; v26 22.5, 20.4,
16.1; v24 3.72, 3.66, 3.46), the slow members' mean LHM 0.00 at every seed (v26 5.24-5.82), flags taken 1,797-3,594 (v26 1.25-2.27 M),
probes answered late 257,629-486,254 (`ans_late`), 25-27 minutes a seed (v26 45-60). **SP3c's three traces are v26's exactly** (every
crash DEAD at every online member and head-trial; the members' p95 6.27, 5.71 and 6.00 s: FAIL by D-03's 5 s as on v26: open item 34
(l)), and **the sixteen lines of round 361's list at seed 1 all keep v26's traces** (14 PASS; D-03 5.39 s and SW6 6.01 s FAIL as on
v26). `frame_bytes` shows the emulator's KEEPs counted every second (`--keep-s` 1, 11.2) where G.5 (d) has mt-node send an idle
datagram-only session's KEEP every 25 s: 1.62 of SW2's 3.37 kB/s and 1.70 of SW6's 5.19 (the model counts 25 s since round 363);
named, the default unchanged (every earlier version's bytes count it so).
**Open item 34 (l) on dir-emu v27 (measured, not adopted: the founder's).** The two candidates the model's registered rule chose (9a.12):
the third PING sent with the second (`--ping-gap 0`) and a floor of 1.5 s, each on v27's rules otherwise; v27's own D-03 and SW6 at
seeds 2-3 beside the list's seed 1. Each cell: seeds 1, 2 and 3; p95 (max), s.

| Case | v27 (three PINGs, 2.5 s) | the third PING with the second | a floor of 1.5 s |
|---|---|---|---|
| D-03: a crash at the heads (rule 5 s p95, 30 s max) | 5.39 (5.67), 5.65 (6.55), 5.75 (5.94) | 5.47 (6.27), 5.25 (5.53), 5.31 (5.46) | 5.29 (5.50), 4.97 (5.50), 5.41 (5.54) |
| SW6: DEAD at every member (5 s p95) | 6.01 (6.89), 5.70 (6.24), 5.81 (5.98) | 5.06 (5.41), 5.02 (5.22), 5.19 (5.29) | 5.63 (5.89), 5.23 (5.57), 5.90 (5.94) |
| SP3c: the members (5 s p95); never | 6.27 (7.14), 5.71 (6.05), 6.00 (8.18); 0, 0, 0 | 4.90 (5.24), 5.08 (5.37), 5.20 (5.22); 0, 0, 0 | 5.60 (5.67), 6.47 (8.07), 5.90 (7.74); 0, 0, 0 |
| SP3c: the heads (5 s p95) | 5.24, 5.64, 5.78 | 4.87, 4.58, 5.06 | 5.46, 5.14, 5.30 |
| SP3c: a member sends, kB/s | 8.19, 8.35, 8.22 | 8.18, 8.16, 8.17 | 8.01, 8.30, 8.29 |
| SW2: false-DEAD episodes; a member sends, kB/s (the busiest) | 0, 0, 0; 3.37 (4.85), 3.34 (4.87), 3.22 (5.18) | 0, 0, 0; 3.44 (5.04), 3.35 (4.98), 3.23 (5.13) | 0, 0, 0; 3.37 (4.89), 3.32 (4.97), 3.22 (5.18) |

**What they show (measured, not adopted: the founder's, open item 34 (l)).** Neither candidate alone brings D-03, SW6 and SP3c's
members under 5 s p95 at every seed. The third PING sent with the second comes nearest: SW6 5.02-5.19 s and SP3c's members
4.90-5.20 s (under 5 s at seed 1), 0.6-1.4 s under v27's, its heads 4.58-5.06 s, D-03 5.25-5.47 s (v27's less 0.4 s at seeds 2 and
3, not at seed 1): it ends a crash's probe one PING timeout sooner, and over cross-region trips that timeout is most of what the
third PING added. The 1.5-s floor moves D-03 0.1-0.7 s (4.97 s at seed 2) and SW6 up to 0.5 s (at seed 3 0.1 s above v27's), and
SP3c's members by no constant amount (5.60-6.47 s; seed 2 above v27's): over cross-region trips the floor binds less than in the
model's one region, where it moved SS1 most (9a.12). Both keep every crash detected (never 0 at every seed) and SW2's 0 episodes
at v27's bytes; the floor's SW2 at seed 3 is v27's own trace (it never bound there). The two together are not a registered
candidate and were not run. **Run since (round 525, 28 Nov; decision 248 (k)), and taken (round 528, 5a.18):** together they
gave D-03 3.89-4.26 s, SW6 4.17-4.49 s, SP3c's members 4.35-4.50 s and heads 4.21-4.58 s p95, SW2 0 false-DEAD episodes, at
every seed and at v27's bytes: the first candidate meeting D-03's 5 s; mt-swarm.h's defaults since v9.7b.
**Open item 34 (m) on dir-emu v27, SW1 at seed 1 (26 Nov, 7,062 s; registered before it ran):** the trace v26's
(e3f00f31c9f6d059..; no member answers late there, so 5a.17 never engages: ans_taught 0) and v26's figures: 0 false-DEAD episodes,
an honest member 52.6 kB/s (the busiest 55.6). `frame_bytes` over its 473 honest members' 1,702,800 online seconds: EVENTS frames
85.3% of what they send; inside them refuting ALIVEs 38.0% of all and SUSPECTs 20.2% (plain ALIVEs 0.8%), and the rest of those
frames, 26.4%, their own and the datagram's headers (frames of few events each); refuting ALIVEs and SUSPECTs carried on PING and
ACK 4.8% and 2.4%; PING and ACK themselves 7.9%; KEEPs 3.6%, handshakes 1.0%; the view's and the spread's frames 2.2% together. So
the accusations of SW1's liars and the refutations each draws, flooded to the whole swarm, carry about 34 kB/s a member in the
events themselves and about 14 more in the EVENTS frames' headers, against DIR-I2's 12.5 kB/s for everything (5a.16 counts a liar
until its subject's own cut: flags taken 6.1 M, beaten records 3.1 M); the emulator's own accounting (KEEPs counted every second
where G.5 (d) has 25 s, handshakes) is under 5%. **The cause is the protocol's**, as registered. Named, not designed: a refutation
sent to its accuser's ticket holders rather than flooded to the swarm, or a liar cut sooner (5a.8's share); the founder's (item 34
(m)).
**Round 521 (dir-emu v28, the mt-node lane's helper, 28 Nov; open items B.56 (d), G.25 (b), (f) and (g); tools\mt-dir\patches\r521-emu.py,
tools\mt-link\patches\r521-tests.py):** (1) dir-emu v28 is built with the headers as they stand (mt-node v9.6x's): since v27 only
round 438's order key changed them (mt-view.h's `order_key`, dir-proto.h's `step_of`, 10.14); the emulator sets no step time, so
every key's step is 10.14's 10 ms default and a view's order is v27's (trip only): the same seed must give v27's trace in every
case but D-05 under `--hostile`, and that is the rebuild's check (DE0; D-04, D-05 without `--hostile`, HV3 and SP4 against v27's
traces, seed 1). build-emu.ps1 takes `-Name` (out\dir-emu-v28.exe; never over a binary a test may be using). (2) D-05 takes
`--hostile` as D-04 does: the switch on a share of the swarm's members (the case's two lying sources, old-cards and hide, as
before); v1-v27 dropped it (`HostileSw()`), so run_dir's (old-cards, D-05) line ran D-05 with no hostile member at all (G.25 (f)).
(3) run_dir.py's cap is a case's own: SW1 and I2 4 h, HV1 2 h, every other 1 h (what each took: SW1 7,062 s on v27, I2 no result in
4 h on v24, HV1 87-99 minutes on v24), `--cap-s` when given every case's; a TIMEOUT line names its cap; `--idle` starts dir-emu at
Windows' Idle priority class (a run over 30 minutes beside others' work) (G.25 (g)). (4) What G.25 (b) asked, "the oracle drops a
member the instant it leaves", is answered since dir-emu v14 (decision 154 (2)): the churn cases' oracle (D-06, P44) demands a member
only after it stood 5 s without a break in the truth's TOP, sampled each second over the 5 s before a check and intersected, so a
member that just left, and the one that replaces it in the truth's TOP, are demanded of no head for 5 s; and a ranked member is
wrong only once offline 5 s (`truth_gone`'s grace). The other users of the instant oracle, D-04 and D-05 (no churn: D-04's one
source dies at 60 s), check from 70 s and 192 s. No rule changed.

**Round 878 (dir-emu v48h, the mt-node lane's helper, 3 Dec 2026; tests owed 308; tools\mt-link\patches\r878-proto.py, a header
patch applied in a copy build only (decision 269's way), and r878-emu.py; specified before its runs): D-06's and P44's world
brought to mt-node's host, two options, each off by default.**
- **The gap (round 877's reads on dir-emu v48g, `--dht-log` and `--cache-log`, D-06 at seeds 1-3).** (a) `churn_case` never turns
  the case's DHT on (only D-07, D-07n, I3, I3b, I3f, AV1 and UN4 do), so every lookup a lone member sends is dropped
  unanswered: 160, 192 and 128 lookups, none a question or an answer. (b) A member's contacts are `make_swarm`'s draw of 8
  reachable devices, kept across every restart, where mt-node's host gives a new core the 64 hints of its last write
  (10.8 (1), (2)). Members whose every drawn contact was offline at their return: 5, 3 and 1. Each had a reachable online
  key in the cache its host would have written: 15-22 of 31-52 online. 183 stayed alone 121.9 s and 390 142.1 s at seed 1,
  and 85 stayed alone 96.9 s at seed 2. A first start, seed 2's 203, had all 8 drawn contacts offline and stayed alone
  83.1 s: no cache serves a first start, only a DHT that answers. Row 308's lone members are the emulator's world, not
  the protocol's.
- **`--host-cache 1`: each churned member's host (the swarm's members and pool; heads are never churned and keep v48g's
  world).**
  - **States.** A host holds its cache (an ordered list of hints, each a key, its network and its flag) and two times:
    the next 60-s tick and the next write. Its states are *online*, with both times set, and *offline*, with none.
  - **Events.**
    - (i) *The core made*, at the start for a member online at 0 (its ticks at 60 s), or at a return. A return makes a new
      process's core: its contacts, their flags and networks, its known devices and their cards are all forgotten
      (`DirNode::contacts_forget`, the emulator's only; nothing of mt-node calls it, since a new process starts with
      none). The cache's hints are then given before the restart and its card (10.8 (2): before its own card), and both
      times are set to the return plus 60 s.
    - (ii) *The 60-s tick* (mt-node's `dir_core_know`). Every hint is given as a contact (`contact(key, flag, "", network)`)
      and as a known device (`know`, asked `WHO` when a search runs, 5.1). The give comes before the write, as in
      `dir_core_tick`.
    - (iii) *The write*, at the core plus 60 s, then every 600 s (mt-node's `dir_cache_write`).
      - The node's own `cache_hints(64, 4)` come first, each with its view card's flag.
      - The older hints follow in their order while room is left, at 4 a network and 64 in all. None is a key the node
        holds DEAD, LEFT or quiet, and never its own.
    - (iv) *A goodbye* (`go_off` with a goodbye). The cache is written before the goodbye is said, as at mt-node's `quit`.
      The host is then offline.
    - (v) *A crash*. Nothing is written: the last write stands, up to 10 minutes old, as mt-node's. The host is then
      offline.
  - **At the start.** Each cache is the world's draw, with each drawn device's open flag: the cache a device came with.
- **`--world-dht 1`.** The case's fake DHT is on: 2,000 nodes (`--dht-nodes`), with D-07's paths and density, built before
  the world is drawn from its own random source. Reachable members' announces are stored, and 10.8 (3)'s search (a
  member alone that has JOINed each of its contacts once) finds entries.
- **Failure cases.**

  | Case | Done |
  |---|---|
  | A return with every hint offline | The lone fan (5a.7, 5a.25) JOINs 3 every 5 s: 64 hints take about 107 s. Then (3)'s search runs: with `--world-dht 1` the DHT's entries, without it none (v48g's world: alone until a member reaches it). |
  | A first start with its draw offline | The host has only the draw. With `--world-dht 1`, (3)'s search after the draw's 8 JOINs. |
  | A crash after a long silence | The last write's hints, up to 10 minutes stale. A hint held DEAD or LEFT is dropped at the next write, not at the give. |
  | P44's cut | The fake DHT is not split. NAMED: its answers may name members across the cut, whose datagrams the cut drops. A hint across the cut is JOINed and dropped like any offline one. |
  | A hint of 4 a network already, or 64 in | Left out at the write (the caps). |
  | A tick not on a whole second | Polled each whole second. NAMED: at most 1 s late. |
- **Invariants, checked by the run itself** (with `--host-cache 1` the case's measures gain `host_writes`, `host_returns`
  and `host_bad`; `host_bad` must be 0):
  - DIR-I56 over the emulator's cache. Each write, checked again from its hints alone, holds never the member's own key,
    no key twice, 64 at most, 4 a network at most, and none the node holds DEAD, LEFT or quiet at the write.
  - DIR-I59 in the world. A returned member's contacts are exactly its host's cache.
  - With neither option, every trace is v48g's.
- **Shortcuts (NAMED).**
  - A hint's card is not read: every hint is a member of the case's one block, so 10.8 (2)'s 30-day and block checks hold
    by the world.
  - The network is the device's ASN, the emulator's `net_of`, not the address's /16.
  - The ticks are polled each whole second.
  - The DHT is not split by the cut.
- **Tests (results\r870-r879\r878).**
  - D-06, seeds 1-3, with each option alone and with both; `--cache-log` and `--dht-log`.
  - D-06 seed 1 with neither option, against v48g's trace.
  - P44 seed 1 with neither option, against v48f's default trace, with the head and top reads.
  - P44 seeds 1-3 with both options, with the cache, head and top reads.
- **The reference world is the manager's decision.** Decision 266 (4)'s bars were measured in v48g's world: D-06's
  three-seed mean of 302.7 on v47, and P44's counts. Whether D-06 and P44 run with the host's cache and the DHT from now on,
  with their references measured again, is the manager's decision. Until then both options stay off by default and every
  earlier figure stands.
- **As run (3 Dec 2026, results\r870-r879\r878; dir-emu v48h; the clean build's SHA-256 28233C9A...3830EB).**
  - With neither option, the old world's traces: D-06 seed 1 eef4a956, P44 seed 1 ecabd62e.
  - `host_bad` was 0 in every run with `--host-cache 1`.
  - D-06, right head-minutes at seeds 1-3 (v48g: 301, 302, 305, mean 302.7):

    | Option | Right at seeds 1-3 | Mean |
    |---|---|---|
    | `--host-cache 1` | 307, 302, 302 | 303.7 |
    | `--world-dht 1` | 304, 302, 303 | 303.0 |
    | both | 304, 303, 305 | 304.0 |

  - Members alone: no return was alone over 60 s in any of the 9 runs. The one exception was a first start whose drawn
    contacts were all offline (`--host-cache 1` alone, seed 2: 145.7 s).
  - P44 with both options: "no source may list" fell to 0, 0 and 23 split lines (100 at seed 1 in the old world). The same
    members are now displaced instead: 157, 165 and 120 lines, mostly the truth's 16th or 17th key by XOR, pushed out by one
    or two untrue keys. Split right was 9, 7 and 23 (old world: 17, 19, 11); joined right 49, 44 and 45 (old world: 46, 44,
    49).
  - Row 308 is answered: the lone 120-140 s were the world's. P44's remaining class is row 291's displacement (round 890).
- **Decision 273 (3 Dec 2026, the manager): the reference world.**
  - (1) The reference world takes mt-node's host cache: leaving it out was the emulator's shortcut. dir-emu v48k (round 891;
    tools\mt-link\patches\r891-emu.py on v48j) makes `--host-cache 1` the default. `--host-cache 0` keeps v48g's world for
    comparisons, and no case but D-06 and P44 reads the option.
  - (2) `--world-dht 1` stays an option, off by default: a DHT that answers every lookup is an assumption about the public
    DHT, not mt-node's code. It joins the reference only once the lab nodes' own DHT logs give an answer rate it can model
    (a leftover).
  - (3) The new references:
    - D-06: 307, 302, 302 (mean 303.7), round 878's H1-H3.
    - P44: seeds 1-3 with the new default, measured in round 891.
    - Decision 266 (4)'s marks, rows 291's and 299's designs and the emulation list's next whole run are judged in this
      world. The old world's figures stay as history.
  - (4) r878-proto.py's `contacts_forget` goes to the tree only with an mt-node version (decision 269's way). Until then the
    dir-emu with the new default is built from a copy.

### 11.4 The real-process test (tools\mt-dir\test\test_dirnet.py, tools\mt-dir\test\fake_dht_many.py)
Eight mt-node processes on 127.0.0.1, two behind each of natbox.py's four kinds of router (full-cone, restricted,
port-restricted, symmetric), a fake DHT of 64 nodes in one process (fake_dht_many.py: each knows all the others and
answers with the 8 closest; BEP 5's storage; `--near KEY:N` for ground hostile ids), cards fed as files (03.2's
`--dir-own`): N1 all eight in one swarm, every `--dir-cards` holding the seven others <= 20 s; N2 one killed: `.gone`
<= 30 s; N3 a goodbye by `quit`: `.gone` <= 2 s. Timing cases: ten passes count. It waits for 03.2's mt-node (on an
older binary it says NOT READY). Ports 33000-34999 (03.4's 31000 is taken by other tests).

### 11.5 Invariants of the test frame
- **EMU-I1:** one seed, one trace (DE0 checks it on every build).
- **EMU-I2:** no message reaches a pair without its session, opened at its class's cost; no case's delays, losses or
  router classes are changed to make a case pass (they are written here first).
- **EMU-I3:** a body reads no clock and walks no unordered map (a review rule: the code says it at its top).
- **EMU-I4:** the emulator never holds more than its guard allows (the guide's section 2: never make Windows page).

Failure cases of the frame itself: an unknown case or option (exit 2, a line saying which); a case stopped by the
memory guard (its JSON `"memory_guard": true`, pass false); run_dir.py: an emulator that prints no JSON (NO RESULT
with its last error lines), a case over `--cap-s` (TIMEOUT).


## 12. A model's availability (plan 03's round 03.9, C.13; and B.15's directory side; specified 18 Nov 2026 before its code)
*The founder (17 Nov 00:50): a model with too few devices online is "not available"; "today nothing knows or says it".
A count of claims is a claim (the review's M9): the head says AVAILABLE or AT RISK only from holders it reached itself.*

### 12.1 The counts a head has for each block of a model
- **Claimed:** `members` and `with room` from its sources' TOP frames (5c: every TOP and heartbeat carries them), the
  **median** of the three (two: the lower; one: it): one source that hides or one that inflates moves nothing.
- **Reached:** the holders with room (field 9's first byte at least 1) of its ranked set (5c) that it measured itself
  (MPING answered: 5c's measure) within the last 10 minutes, and how many networks they come from (NET, else the card's
  address); a holder whose DEAD or LEAVE came is out of the ranked set at once. **Decided 18 Nov (delegated): a head
  measures its ranked members again every 9 minutes (`ViewConf::meas_again_s`, was 30)**, so a holder it holds stays
  reached; the cost at a head of 16 blocks x 32: about 1.3 kB/s each way (each measure opens a short contact: ~2 kB),
  under DIR-I2. The block layer's HELLO would count too: not given to mt-node (named).
- **Nearby:** reached holders whose measured round trip is at most 80 ms (one way 40 ms: latency-observability-spec A1's
  hop). **Fast** (HELLO figures that fit the between-words budget) is plan 04's: not here (named).
- **Measured:** a block is measured once a source of its draw answered (its first TOP).

### 12.2 The states (the worst block decides)
| State | When |
|---|---|
| AVAILABLE | every block: >= 2 reached holders with room, from >= 2 networks, one of them nearby |
| SLOW | every block reached as above, but some block with no nearby holder |
| AT RISK | some block with exactly 1 reached holder, or reached holders of one network only; or a block whose holders all went while its fresh search runs (**decided 18 Nov, delegated**: it was known; the search decides NOT AVAILABLE) |
| NOT AVAILABLE | some block with 0 reached and a fresh search (`WHO`, every point, the daytime regions, region 0: 5.1) started after it reached none found no holder |
| UNKNOWN | the head's own line is down (no directory datagram for 15 s), or some block never measured (and none NOT AVAILABLE) |
The rank, worse to better: NOT AVAILABLE, UNKNOWN, AT RISK, SLOW, AVAILABLE. **The fresh search:** when a block's reached
count falls to 0, its core starts a search at once (its head's `search_need`); a search that ends with no entry marks
the block `searched_none` until a holder is reached again. One search an episode.

### 12.3 The hysteresis
A worse state is taken after it held 10 s; a better one after 60 s; the first state after the start after 10 s (nothing
to flap from); NOT AVAILABLE is left only after 30 s at least (the 60 s of a better state hold it); never two changes
within 10 s (DIR-I22). "Held" is the time its candidate was the same at every tick (a tick a second in mt-node, 0.5 s in
the emulator).

### 12.4 What is said, and to whom
mt-node writes `D\models.status`: one JSON line a model this head wants (its blocks: the ones it wants of that model hash;
the model's layout is plan 04's 04.7), written again at a change of state and every 60 s:
`{"model": hex, "state": "AVAILABLE|SLOW|AT_RISK|NOT_AVAILABLE|UNKNOWN", "since": unix_s, "last_available": unix_s,
"blocks": [[first, last, claimed_members, claimed_with_room, reached, reached_nets, nearby], ...]}`; a change of state is
said in the log; `dir status` gains a line a model, `DIRMODEL <8 hex>.. state=S blocks=N reached=R claimed_room=C
changes=K`. **DIR-DISAGREE:** a block whose median claims 4 or more with room while the head reached none for 10 minutes
is said once in the log (an episode ends when it reaches one or the claims fall). The head's mt-block is told nothing
new; a question asked while NOT AVAILABLE is refused at once by the asking program (the app's: later). A conversation
running when its model drops: plan 04; asking owners for thin blocks: plan 05, from these counts.
- **Each block's own state (mt-node v9.6u; round 438; open item G.24 (a); specified before its code).** A model's line gains
  `"states": ["S", ...]` right after `"blocks"`: one state a block, in `blocks`' order, each the block's **own** state by 12.2
  and 12.3 as if the model were that block alone (its own first 10 s UNKNOWN, 10 s to get worse, 60 s to get better, 30 s to
  leave NOT AVAILABLE, NOT AVAILABLE only after its own fresh search found none, UNKNOWN while the head's line is down). The
  line's `state` stays the worst block's with the model's own hysteresis, unchanged. *Why:* under a template (14) every unit is
  a block of the line, and a head serves a run of units: its run's state is the worst of its units', not the model's, which
  counts the other runs' units too; v9.5p-v9.6t wrote the line's state only, so a head's mt-block took the whole model's state
  for its run (chain-spec 26.13, decision 148: "a block whose units are all listed takes its state"). *The readers (read 27
  Nov):* mt-block's `models_state` finds `"state"` by its key followed by `:` (so `"states"` is not it) and `models_units` reads
  `blocks`' arrays by position up to their closing bracket; mt-advice.h's `parse_status_line` reads `blocks`' seven numbers: an
  added key changes nothing for any of them. *mt-block's half (its lane's, chain-spec 26.13):* under a template a block whose
  units are all listed takes the worst of its units' `states` entries (rank, worst first: NOT_AVAILABLE, UNKNOWN, AT_RISK, SLOW,
  AVAILABLE), not the line's `state`; a line without `states` (mt-node before v9.6u) as today. *Test:* test_disk.py's NEW DK5 (in
  DK4's frame: node 0 holds and wants 0-9 and wants 10-19, which nodes 1 and 2 hold on disk only): its line's `states` has one
  entry a block, 10-19's NOT_AVAILABLE and 0-9's not, while the line's `state` is NOT_AVAILABLE; mt-node's selftest BS.
  *As built and run (round 438, as built in mt-node v9.6u, tools\mt-link\out\mt-node-v96u.exe, -Repro, SHA-256
  31387EE8999E422B98A10CC580A106C1D89993A07E9BFEC164942BDF97640896; r438-node.py):* `DirModel::own` (one avail::Model a block,
  12.3's hysteresis each), `"states"` in `dir_models_write`, a unit's change rewriting the file. DK5 63.4 s after the want:
  `[(0, 9) AVAILABLE, (10, 19) NOT_AVAILABLE]`, the line NOT_AVAILABLE (both wait for 10-19's fresh search, 12.10, about a
  minute); on v9.6t no "states" (the measure).
- **The search flag (mt-node v9.6y; round 522; open item B.47 (d)'s network half: the engine reads it, its P63 writing
  parts.txt and share_mb; specified before its code).** A model's line gains, right after `"states"`, `"search": ["W", ...]`,
  one word a block in `blocks`' order, and then `"searching": true|false`. The words:
  - `"no"`: the head reached a holder of the block with room within the last 10 minutes (12.1's reached of 1 or more): no
    search for it;
  - `"running"`: it reached none and no search of it has ended empty: its search for holders runs (the first, while its
    sources have not answered and the block is not measured; or 12.2's fresh search, started the second it reached none, every
    point and the daytime regions: 12.10), or a holder that search found is being measured;
  - `"none"`: it reached none, and its fresh search ended with no entry and no holder was reached since (12.10's
    `searched_none`, DIR-I23); it stays so until a holder is reached (`"no"`) or the block is no longer wanted (it leaves the
    line).
  `"searching"` is true while any word of the line is `"running"`. **When:** the file is written again within a second of any
  word's change (as at a change of state, and every 60 s), so a reader that reads it every second sees a search start and end.
  **Its readers:** the engine (program-spec's P63: "looking for holders" while `"searching"` is true, "no holder online" for a
  block whose word is `"none"`); the one-shot `--advice D` (12b.4: a block with none reached is NOT AVAILABLE's need when its word
  is `"none"`, AT RISK's when `"running"`; a line without `"search"`, v9.6x's and before, read as before); mt-block's
  `models_state` and `models_units` and mt-advice.h's other reads find their keys by name or position (`"state"` followed by
  `:`, `blocks`' arrays): an added key changes nothing for them (as round 438's `"states"`). **Failure cases:** the head's line
  down (12.3's UNKNOWN): the words as its cores' searches stand (a search with no answer ends as `"none"` only by 12.10's rule,
  every point asked); a model no longer wanted: its line gone; a block wanted again: its word from its first second; the file
  refused: said once (as before); a word other than the three in a file read by the one-shot: that block read as with no
  `"search"`. **Invariant DIR-I74** (the flag tells only what the head did): a block's word is `"none"` only after a fresh search
  of it ended with no entry and no holder was reached since, and `"no"` only while a holder with room is reached. **Tests:**
  the selftest's NEW SF line (the word of a block reached, of one that reached none with no search ended, of one whose search
  found none; `"searching"` of a line; the one-shot's read of each word, of an unknown word and of a line without the key);
  test_disk.py NEW DK7 (DK5's frame: node 0 drops 10-19, then wants it again: within 3 s its line's 10-19 word `"running"` and
  `"searching": true`, 0-9's `"no"`; within 120 s 10-19's `"none"`, `"searching": false`, its `states` entry NOT_AVAILABLE);
  test_advice.py NEW AD8 (an AT_RISK model, two blocks with none reached, one `"none"` and one `"running"`: the first advised as
  NOT AVAILABLE before the second as AT RISK; the same line without `"search"`: both AT RISK, as before).

### 12.5 A member that keeps coming and going (B.15): the directory's side
The head's own record decides (block-layer-spec I22's paragraph, the block helper's patch: the trust file's flaps, the
doubling out of 10 minutes to 2 h, 24 h after 3 conversations, nobody's flap when the head's own sessions fell together).
**The swarm's side:** a member that saw a key DEAD (no LEAVE) twice in one hour orders that key last in the TOPs it
serves for an hour (5c; `view::Cand::last`): an ordering, not an exclusion; a head's own measure still decides. The
emulator's oracle (D-06's and P44's checks) orders a key last for a salt only where a source of the head serving that
salt itself holds it so (**decision 152**, dir-emu v13: 12.5 is each member's own record, and no node knows another's
crashes; until v12c the oracle ordered last a device that crashed twice in the hour before, a truth no source holds).

### 12.6 Failure cases
| Case | Seen | Done |
|---|---|---|
| one source lies low counts | the median of three | no effect |
| one source answers 65,535 for a block with one real holder | the median; the reached count | AT RISK (AV3b) |
| a few hundred Sybil cards with room | they are claims; the head reaches few of them | the state from the reached count |
| all sources lie "none" | NOT AVAILABLE needs a fresh search | a lie costs one search; `WHO` and region 0's holders answer |
| a member flaps every 30 s | its DEADs; the better state's 60 s | the state changes at most once in 10 s and does not flap (AV2); its TOP place last |
| the head's line drops mid-answer | no datagram for 15 s | UNKNOWN (never NOT AVAILABLE: AV4) |
| a block's holders all leave | reached 0 | AT RISK while the fresh search runs; NOT AVAILABLE only when it found none (AV1) |
| a head restarts | its counts start again | UNKNOWN until measured (its trust file keeps the flaps: mt-block's) |

### 12.7 Invariants
- **DIR-I21** a member's flap is counted only by a head that saw it serve and lose it while its own other sessions stayed
  up (mt-block's half).
- **DIR-I22** a model's state changes at most once in 10 s.
- **DIR-I23** NOT AVAILABLE is never said without a search, started after the block reached none, that found no holder.
- **DIR-I34** AVAILABLE and AT RISK are said only from holders the head itself reached in the last 10 minutes.

### 12.8 Tests (written, gathered for the end)
mt-node's selftest AV (mt-avail.h's: the states, the median, the hysteresis) and HV (a key marked last); dir-emu v7's
NEW AV1 (a model of 4 blocks; block 3's three holders of three networks leave one by one: AVAILABLE -> AT RISK -> NOT
AVAILABLE, each worse change 10-11 s after its candidate began, NOT AVAILABLE after the fresh search found none; two
return: AVAILABLE 60-61 s after its candidate began; no UNKNOWN after the first state. **Changed while writing it
(delegated):** the plan's "each change 10-11 s after the count changed" cannot hold for NOT AVAILABLE, which DIR-I23 makes
wait for the search (about 35 s with the fake DHT), so its 10 s count from the search's end), AV2 (one of a block's two
holders offline 30 s and online 30 s: at most one change in 10 s, never back to AVAILABLE while it flaps), AV3 (the
three sources claim 0 while the head reaches 3 holders: AVAILABLE from its first state), AV3b (one source claims 65,535
for a block whose one real holder with room the head reaches: AT RISK from its first state), AV4 (the head's device cut
off 30 s: UNKNOWN in the cut, never NOT AVAILABLE, AVAILABLE again after); the suite's FL1-FL4 (the block helper's).

### 12.9 As built (18 Nov 2026: 03.9's mt-node and directory half; its runs gathered for the end)
- **NEW tools\mt-dir\mt-avail.h:** `avail::Block`, `block_state`, `model_state`, `Model` (the hysteresis, its changes,
  DIR-DISAGREE, its JSON line), `median3`, its selftest.
- **tools\mt-dir\mt-view.h:** `Cand::last` ordered after the rest; the Observer keeps each source's claimed counts
  (`claims`, `answered`) and each measure's time (`measured_at`); `meas_again_s` 540.
- **tools\mt-dir\dir-proto.h:** `avail_block` (12.1), the fresh search (`force_search_`, `last_none_t_`), `heard`, the
  DEADs of the last hour (`last_until_`), the hostile `counts_lie` (AV3, AV3b).
- **mt-node v9.5h** (tools\mt-link\patches\v95h-avail.py): the models' states every second, `D\models.status`,
  DIR-DISAGREE, `dir status`'s DIRMODEL line, the selftest's AV line. **dir-emu v7:** AV1-AV4, AV3b; the oracle's last.
- **Named, not built:** "fast" and the HELLO as a reach (plan 04); the model's layout (04.7: a model is the blocks a head
  wants); mt-block's flap patch (the block helper's: built 18 Nov in mt-block v2.62, block-layer-spec I22's paragraph "A
  member that keeps coming and going" and its As built; FL1-FL4 owed).

### 12.10 Measured once, and a fresh search that says when it found none (mt-node v9.5r; round 328, 19 Nov 2026; specified before its code)
- **The gaps (AV1 on dir-emu v11b, seeds 1 and 2).** (1) 12.1 says a block is measured **once** a source answered; the
  code asked whether a *current* source had answered, so when a block's holders all left (their LEAVEs took its sources)
  the block was "never measured" and the model UNKNOWN (510.5 s) where 12.2 says AT RISK while the fresh search runs.
  (2) The fresh search of a head that had joined before (its first TOP) stopped at the main points as "entered" (5.1's
  early end for a member that joined meanwhile), never as "found none", so `searched_none` never came and NOT AVAILABLE
  was never said (DIR-I23 kept, uselessly).
- **The rules.** Measured stays true from a source's first answer until the head stops observing the block (12.1 as
  written). A fresh search (12.2's, started when a block reached none) runs every point (the main ones, the daytime
  regions') whatever the node's earlier joining; ending with no entry, it marks the block `searched_none` (12.2 as
  written).
- **Tests (written 19 Nov):** AV1-AV4 and UN4 on dir-emu v12 (AV1: NOT AVAILABLE at 542.5 and 543 s, seeds 1 and 2,
  about 43 s after the third holder left: the search's 33 s and the 10 s of a worse state); mt-node's selftest AF (a head's Observer stays measured after
  its three sources left; a head core in memory that joined, reaching none, runs its fresh search over all 32 points and
  says `searched_none`).
- **As built (19 Nov, mt-node v9.5r; tools\mt-link\patches\v95r-view.py):** mt-view.h: `Observer::answered` (`answered_`,
  cleared at `stop`); dir-proto.h: `fresh_` (a search started by `force_search_` ignores the joined early end),
  `fresh_selftest`.

## 12b. What is said, and the adviser (plan 05's round 05.7, C.13's rest; specified 18 Nov 2026 before its code)
*03.9 (section 12) already makes the counts, the five states, the hysteresis, `D\models.status`, `dir status`'s DIRMODEL
and DIR-DISAGREE: nothing of it is made again here. Left: what the asking program is told (12b.1-12b.3, mt-block's) and
the network asking owners to hold the missing or thin blocks (12b.4-12b.7, mt-node's: member-offer-spec 7's adviser).*

### 12b.1 The conversation's status (mt-block's head; the asking program's one source; its words on screen are the program's)
- NEW `MT_BLOCK_STATUS_OUT=<path>`: one JSON line a change, appended and flushed (no temporary file: an append):
  `{"t": unix_ms, "conv": "<inst>", "state": "WRITING|PAUSED|RESUMED|ENDED|REFUSED", "model": "<32 hex>", "model_state":
  "AVAILABLE|SLOW|AT_RISK|NOT_AVAILABLE|UNKNOWN", "words": N, "why": "<text>", "last_available": unix_s}`.
- NEW `MT_BLOCK_MODELS_STATUS=<path>` (03.9's `D\models.status`): read at the head's start and every 10 s; the line whose
  `model` is the head's block's model hash (the 16-byte hash as 32 hex: 10.3's `dir want` spelling) gives `model_state`.
  A file older than 60 s (its modification time), missing, unreadable, or without the model's line: UNKNOWN.
### 12b.2 A question while NOT AVAILABLE
- The head writes REFUSED (`why` "the model is not available (since <since>)", `last_available` from the file) and ends
  before joining anyone (no HELLO to any member), exit code **6** (mt-block's modes use 0-5 on 18 Nov: read its `return`
  lines again when it is built; run_head itself returns 0 and 1 only).
- **AV-I4:** a REFUSED is written only on a NOT_AVAILABLE read from a file less than 60 s old. UNKNOWN (the head's own line
  down: 12.2) is never a refusal: the head tries as today.
### 12b.3 A conversation whose model drops, and a slow one
- The last holder of a block left with no replacement (04.10 stops at a word): PAUSED, `words` = the words kept, `why` =
  "block F-L has no holder online"; RESUMED when 04.10's resume starts; ENDED when the person ends it (or the head's own
  end). WRITING lines (one at the start, then one a change of `model_state`) carry `model_state`; SLOW is a note for the
  program, nothing in the work changes.
- **AV-I5:** PAUSED and RESUMED never change a word of the text (block-layer-spec I2: the journal).
### 12b.4 The adviser: its inputs (all already on the device: no new message, nothing about the owner leaves it)
| Input | Where | Read as |
|---|---|---|
| the models' states and block counts | mt-node's own head view (03.9: memory; the one-shot: `D\models.status`) | an UNKNOWN model gives no advice; a block not yet measured gives none |
| the blocks this device holds | the node's held blocks (10.2: its `--dir-own` hand-over cards; the one-shot: `D\pub\*.card`, field 6) | never advised again |
| the parts' sizes and manifests | NEW `D\parts.txt`, written by the program from the signed release's model-part targets (05.9's `kind` "model-part", 05.6's manifests): one line a part `MODELHEX FIRST LAST SIZE_MB MANIFEST` | a block with no line is never advised: there is nothing to fetch it by |
| the planner's share | the offer file's NEW key `share_mb` (05.2's file, written by the program; mt-node's NEW `--offer FILE`, read only) | 0 or absent = unknown: the size is shown, the owner compares |
- **Decided 18 Nov (delegated), against the plan's words:** the parts' sizes come from a line file the program writes, not
  from the manifests themselves (mt-node reads no JSON manifest: a hand-made parser of signed JSON is a risk for nothing;
  the program already holds the verified targets). The one-shot reads `D\models.status` as 12.4 writes it, which carries no
  search flag a block: a block with no holder reached is NOT AVAILABLE when its model is, else AT RISK (named). **Since v9.6y
  (round 522; 12.4's "The search flag")** a line's `"search"` decides it: `"none"` NOT AVAILABLE, `"running"` AT RISK; a line
  without it as before.
### 12b.5 The rule (member-offer-spec 7, exactly)
1. **Candidates:** every block of every known (not UNKNOWN) model in the view, measured, that this device does not hold,
   that has a parts line, whose size fits the share (size <= share_mb, or the share unknown). A device that holds a block of
   a model is advised a second block of it only when its share holds both (the held parts' sizes + this one <= share_mb;
   the share unknown: never).
2. **Its need:** NOT_AVAILABLE (no holder reached and a search found none: 12.2); AT_RISK (one holder reached, or holders of
   one network only, or none reached while its search runs); THIN (the rest).
3. **The order:** NOT_AVAILABLE, then AT_RISK, then THIN; inside each, fewer holders with room reached first (a chain's
   capacity is the minimum over its blocks: the thinnest block is where one more holder adds the most), then no holder
   nearby first (12.1's 80 ms), then the model and the first layer (a stable order). **v9.5n (decision 139):** inside
   each need, fewest holders with room reached first, **then the smaller part** (more parts placed in one share), then no
   holder nearby first (kept from the line above), **then the block's first layer**, then the model.
4. **At most 5 entries** over all models, **and the fill's beyond them (v9.5n), 64 in all** (named: a fill cut at 64,
   never met by a real share). **The hold:** an entry stays at least 10 minutes from when it was first advised (no
   flapping advice), unless this device now holds that block (the advice was taken); the entries still held take their
   places first, the best candidates fill the rest of the 5, then the fill's entries not listed yet, in the order.
5. **When:** recomputed every second in mt-node from its view; `D\advice.json` is written (a temporary file and a rename)
   only when an entry, its need, its count or its take changed, and at least every 60 s while it has entries.
6. **The fill (v9.5n; decision 139, the founder 19 Nov: "the priority always to the parts missing from the network and
   the least held: if it loads 10 layers, the 10 least spread")**: the candidates of 1. in the order of 3., walked once:
   one is **taken** when the held parts' sizes (every block this device holds, of every model; a held block without a
   parts line counts as the whole share) plus the parts taken so far plus it stay within the share; one that does not
   fit is skipped and the next tried. So the missing parts come before all, then the least held, until the share is
   full. **The share unknown (0):** a device that holds nothing takes the list's first entry only (as before the fill:
   the first advice, its 10-minute hold kept; the first entry still a candidate); a device that holds something takes
   none (it cannot know what fits). **The second-block rule** (1.)
   lives in the same walk: a second block of a model is taken only when the share holds the held ones, the taken ones
   and it. Each entry carries `take` 1 or 0. **The fill is advice, never an order:** the adviser only advises; the
   program does the loading (05.6, the owner's yes: decision 84 Q4, AV-I6), and the network never dictates what a member
   does on his own device. Named: the fill is not held (its marks follow the current order every second; the list's
   10-minute hold is the stability, and the program acts on a take only with the owner's yes); a fill is only as fine as
   the parts (decision 3's unit of 4 layers: decision 139's note); adjacent parts taken run as one block (no hop between
   them), which the chooser prices already (chain-spec 19.2).
### 12b.6 What is written, and asked
- `D\advice.json`: `{"t": unix_s, "share_mb": N, "fill_n": N, "fill_mb": N, "held_mb": N, "entries": [{"model": "<32
  hex>", "layers": "F:L+1" (the part's own spelling, LLAMA_MT_PART_LAYERS's), "first": F, "last": L, "size_mb": N,
  "state": "NOT_AVAILABLE|AT_RISK|THIN", "with_room": reached, "nearby": n, "why": "<text>", "manifest": "<the parts
  line's>", "since": unix_s, "take": 1|0}]}` (v9.5n: `fill_n` and `fill_mb` the fill's count and total, `held_mb` the
  held parts' sizes, `take` the fill's mark: 12b.5 (6)).
- `dir advice` (mt-node's control port): that JSON on one line (the fill's total and count in it), or `none`; `dir
  status`'s DIRADVICE line gains `fill=N fill_mb=X`; the one-shot's last line `the fill: N entries, X MB (held Y MB)`.
- `mt-node --advice D [--offer FILE]` (one-shot, no network): reads D's files (12b.4), the previous `D\advice.json` (its
  entries' `since`: the hold across runs), writes the new one, prints it, exits 0. `MTD_TEST_ADVICE_NOW=unix_s` (a test
  switch, named so in the code) sets its clock; the staleness of models.status is its modification time against it.
- **AV-I6:** advice never starts a download: mt-node writes a file and answers a line; the download is 05.6's with the
  owner's yes each time (decision 84 Q4).
### 12b.7 Failure cases
| Case | Seen | Done |
|---|---|---|
| models.status missing or older than 60 s (the one-shot) | its time | no entries: no advice from stale counts |
| a model UNKNOWN (the head's line down) | 12.2's state | none of its blocks advised |
| a parts line damaged (fields, hex, sizes) | the parse | skipped, counted (`bad_lines` in `dir advice`'s answer) |
| the offer file missing, or no `share_mb` | the read | the share unknown (0) |
| a block advised to many owners at once (a herd) | each entry carries `with_room` | the next view after the first new holder lowers the need; the 10-minute hold limits the churn; some downloads are wasted (named) |
| an owner who declines | nothing | the entry stays until the need moves |
| a hostile source inflating the claims | 12.1: the median, the reached count | the rule reads `reached` (the head's own measure), never the claims |
| the share full by the held parts (or a held part with no parts line) | 12b.5 (6)'s sum | nothing taken; the entries still listed, `take` 0 |
| a part too big for what is left of the share | the walk | skipped (`take` 0), the next tried |
| the order changes (a holder comes or goes) | every second | the takes follow it (not held: named); the list's hold keeps the entries |
### 12b.8 Tests (written, gathered for the end)
- mt-node's selftest ADV (mt-advice.h's: the order, the share and the second-block rule, the hold, two models and an UNKNOWN
  one, a block without a part, models.status's line and parts.txt read back).
- NEW tools\mt-link\test\test_advice.py (the plan's S3; the plan's tools\mt-dir\test\ place was another helper's on 18 Nov):
  `mt-node --advice D` on five synthetic folders: AD1 the order (NOT AVAILABLE, AT RISK, thinnest; at most 5); AD2 the share
  filter and the second block; AD3 the 10-minute hold across runs (MTD_TEST_ADVICE_NOW); AD4 two models, one UNKNOWN; AD5 a
  stale models.status gives none. SKIP on a binary without the ADV line.
- **v9.5n (the fill, decision 139; written 19 Nov, not run):** the selftest ADV's FILL part (a share of 1,000 MB, ten
  layers of 100 MB, over ten parts of one or two layers whose spreads run 0 to 9: the two missing parts, the one at risk,
  then the thinnest, the smaller part of two equally thin ones first, a 200 MB part skipped for the 100 MB one after it:
  exactly ten layers; with a held part of 200 MB: 800 MB taken; the share unknown: the first entry only, none when
  something is held); NEW case **AD7** in test_advice.py: the same through the one-shot (`take` marks, `fill_n` 6,
  `fill_mb` 1000; the held part's run; the share unknown).
- The suite's S1 and S2 (mt-block's half, 12b.1-12b.3): owed with mt-block's patch (the block helper's).
### 12b.9 As built (18 Nov 2026: 05.7's mt-node half; its runs gathered for the end)
- **NEW tools\mt-link\mt-advice.h** (the plan's tools\mt-dir place was another helper's on 18 Nov): `advice::Advice` (the
  candidates, the order, the share and the second-block rule, the 10-minute hold), `need_of`, the readers of
  models.status's line, parts.txt, the previous advice.json and the offer's share_mb, its selftest ADV.
- **mt-node v9.5l** (tools\mt-link\patches\v95l-advice.py; tools\mt-link\out\mt-node-v95l.exe, its selftest ok with the
  NEW ADV line): the adviser every second from the node's own view, D\advice.json, `dir advice`, `dir status`'s DIRADVICE
  line, `--offer FILE`, the one-shot `--advice D`. NEW tools\mt-link\test\test_advice.py (AD1-AD6) and run_list's `advice`
  entry (tools\mt-link\patches\v95l-tests.py).
- **Owed by mt-block** (the block helper's; nothing of it here): 12b.1-12b.3 (MT_BLOCK_STATUS_OUT, MT_BLOCK_MODELS_STATUS,
  REFUSED exit 6, WRITING/PAUSED/RESUMED/ENDED with 04.10) and the suite's S1, S2.
- **Named, not built:** the program that writes parts.txt and share_mb (05.2's offer file, 05.9's targets: the program
  session's P63); a block's search flag in models.status (12.4's format: the one-shot's reading of a block with none reached,
  12b.4; built in v9.6y, round 522: 12.4's "The search flag"); the Mac's
  package must carry mt-advice.h beside mt-node.cpp (tools\mt-link\mac\pack-node-mac.ps1 copies a fixed list).
- **The fill, as built (19 Nov 2026, decision 139; mt-node v9.5n: tools\mt-link\out\mt-node-v95n.exe; patch
  tools\mt-link\patches\v95n-fill.py; its runs gathered for the end):** mt-advice.h's `Entry::take`, `Conf::max_list` (64),
  the order's key (need, reached, the part's size, none nearby first, the first layer, the model), the fill after the
  list's hold and its 5 (`fill_n`, `fill_mb`, `held_sum_mb`), the taken entries joining the list, a change of a take
  rewriting advice.json, its JSON's `fill_n`, `fill_mb`, `held_mb` and each entry's `take` (its buffer 600 -> 1,200: a
  why and a manifest of 255 overran it, found while building), the selftest ADV's fill part; mt-node's DIRADVICE line
  `fill= fill_mb=`, the one-shot's `the fill: N entries, X MB (held Y MB)`; test_advice.py's NEW AD7. Named, not built:
  the program that acts on `take` (05.6, with the owner's yes); member-offer-spec 7's text of the fill (another helper's
  file: given to the coordinator).


## 13. Relays and reachability from the directory (plan 03's round 03.10; B.35's second way, INV-33; specified 18 Nov 2026 before its code)
- **With the economy's protocol (economy-protocol-spec 3.3, 4.2; noted in round 588):** a relay's carried bytes are paid as kind 2 counts.
*B.35: most announcers under the relays' DHT name are unreachable, so finding a working relay is slow; INV-33: a relay
whose router closed stops announcing only 24 h later (link-path-spec 8d). A member's reachability is proved by a third
device (AutoNAT's idea, libp2p; its v2 rule against amplification: a dial-back goes only to the asker's own observed IP),
and the cards' field 14 then names the members that are relays now. Plan 02 owns the node's own registrations (8c).*

### 13.1 The frames (user 1 of the sealed datagram; type (u8) | swarm id (8) | body; little-endian)
| Type | Name | Body | From, to |
|---|---|---|---|
| 0x40 | DIALBACK_REQ | nonce (16) \| port (u16) | the asker A to 3 of its active neighbours, from 3 networks, never young |
| 0x42 | DIALBACK_FWD | nonce (16) \| port (u16) \| family (u8: 4, 6) \| A's IP as N observes it (4 or 16) \| A's key (32) | N to one of its own active neighbours M |
| 0x43 | DIALBACK_SENT | nonce (16) \| status (u8: 0 sent, 1 refused) | M to N |
| 0x41 | DIALBACK_DONE | nonce (16) \| sent (u8: 1 a 'B' was sent, 0 none) | N to A |
The 'B', outside the sessions, from a socket other than M's door: `"MTD3"` | `'B'` | nonce (16): 21 bytes, smaller than
the request that caused it. **Decided 18 Nov (delegated), against the plan's frames:** FWD carries A's key (M refuses
when it holds a ticket of A: A sent to M, so A's router would let M in); SENT carries a status (N tries another M, 3 at
most); DONE carries whether a 'B' was sent (13.2).

### 13.2 The rules
- **A (the asker):** one core a device asks (mt-node: the first held block's, while the node has a STUN-mapped IPv4
  address; its door's port is the mapped one). A round: 3 active neighbours from 3 networks, never young (DIR-I30); with
  fewer than 2 such neighbours nothing is sent and it tries again in 5 s. Every 25 minutes (so a verdict is renewed inside
  its 30), and at once when the STUN-mapped address changes. A counts a 'B' only from an address it never sent to, nor any
  port of that IP (link-path-spec 8d's contacted set, `rm_stranger`).
- **The verdict (decided 18 Nov, delegated, against the plan's "2 of 3 or not reachable"):** REACHABLE when 2 'B's of 3
  came within 5 s of their DONEs; NOT REACHABLE when fewer came although at least 2 voters said a 'B' was sent and that
  'B' was not one from an address A sent to; otherwise (nobody could try: no M A never contacted, N's 10-minute limit, a
  relayed session with no observed IP) the round says nothing, the last verdict stands until its 30 minutes end, and A
  asks again once the voters' 10 minutes passed. In a swarm so small that A has sent to every member no third node
  exists, and "nobody could try" must not read as "closed".
- **N:** answers only an active neighbour; one request a requester and an IP in 10 minutes (more: ignored, counted); no
  observed IP (a relayed or IPv6 session: **IPv4 only, as 03.5's Q, named**): DONE with none sent; forwards to a random
  active neighbour M that is not A; M refuses: another M; none left, or no SENT in 5 s: DONE with none sent.
- **M:** refuses when A is itself, when it holds a ticket of A, when it ever sent to that IP (A would not count it), when
  it sent a 'B' to that IP in the last 10 minutes; else sends the 'B' to (the IP N observed, A's port) and answers SENT 0.
- **Field 14** is in a card only while the node's relay offer is on and its last dial-back, within 30 minutes, said
  REACHABLE (DIR-I25; 8d's PROVED no longer stands in for it), or, since round 530, two strangers' packets of two networks
  within 30 minutes and no dial-back said NOT REACHABLE after them (13.7); a change re-issues the card (10.2: field 14 is in its state).
  So a relay whose router closed loses field 14 within 25 minutes plus a round (the plan's 30); 8d's 24 h becomes that.
- **The announce rule** (5.1): a holder announces while 8d's PROVED or its last dial-back said REACHABLE.
- **`dir relays`:** up to 16 lines `KEYHEX KBIT NET TRIP_MS`: the cards of this node's swarms and observed swarms with
  field 14, by the node's own measured trip (a member: its session's; a head: its MPING), unmeasured (`-`) last, at most
  2 a network and 1 young key a network (DIR-I30); NET as 10.3 spells it (the session's, else the card's first IPv4
  address); `none` when empty. Plan 02's node registers with them in turn in place of, or before, the DHT name (its
  round: not here). A node with no swarm (a head only) lists its observed swarms' cards.

### 13.3 Failure cases
| Case | Seen | Done |
|---|---|---|
| A asks for a dial-back to another IP | not possible: no frame carries an IP from A | (by construction: DIR-I24) |
| A names another port of its own IP | its own address: it can only reach itself | the 'B' goes to A's IP only (DB4) |
| a hostile N names a victim's IP in FWD | M's limits: one 'B' an IP in 10 min, 21 bytes | no amplification |
| A's router filters by address alone | the 'B' comes from M, never contacted | NOT REACHABLE, rightly (DB5) |
| N has no neighbour A never sent to | M refuses; none left | DONE, none sent: the round says nothing |
| A asks every few seconds | N's 10-minute limit | ignored, counted |
| hostile voters never send a 'B' but say they did | fewer than 2 came, 2 said sent | NOT REACHABLE: A loses only its relay role; the next round asks 3 others |
| hostile voters say "sent" for a closed router | the 'B' must cross A's router | a lie in DONE alone counts nothing |
| a candidate relay refuses registrations | plan 02's 8c answers | plan 02 drops it; the next line |
| no candidate | `dir relays` says `none` | plan 02's DHT name, as today |

### 13.4 Invariants
- **DIR-I24** a dial-back packet goes only to the asker's IP as its neighbour observed it.
- **DIR-I25** field 14 is in a card only after a dial-back proved reachability within the last 30 minutes, or (round 530,
  13.7) after strangers' packets of two networks did within the last 30 minutes with no NOT REACHABLE verdict after them.
- **DIR-I79** (round 530) a witness counts only from a public IPv4 address that is not the node's own and that it never sent
  to (no port of that IP; a forgotten one only after 10 minutes), on its first door, its message's own check passed.
- **DIR-I80** (round 530) a witness that came before a NOT REACHABLE dial-back verdict never counts after that verdict.

### 13.5 Tests (written, gathered for the end)
mt-node's selftest DB (mt-dialback.h's: an open asker reachable by 3 of 3, the 'B' from the third node only; asked again
within 10 minutes: ignored, the verdict stands; a filtered asker NOT REACHABLE; a 'B' from an address it sent to a void
vote; an M holding the asker's ticket refuses; a verdict ends after 30 minutes); dir-emu v8's NEW RL1 (600 members, 10%
relays, every member asking: at 300 s every member's `dir relays` gives >= 8 candidates, every one on an open device, and
every verdict matches its asker's router); NEW tools\mt-dir\test\test_dialback.py (real mt-node, natbox.py, a swarm of 8
formed by invitations, MTD_TEST_DIALBACK_S = 30): DB1 (full-cone, offer on: REACHABLE <= 120 s, field 14 <= 10 s after),
DB2 (port-restricted: NOT REACHABLE, no field 14), DB3 (full-cone turned port-restricted: field 14 gone <= 40 s), DB4 (a
request naming another port, MTD_TEST_DIALBACK_PORT: a third process on 127.0.0.1 gets nothing while 'B's are sent), DB5
(address-restricted, eim: NOT REACHABLE, no field 14); the link's whole list once (any mt-node change).
**test_dialback's frame as round 347 found it (20 Nov, G.27 (aa); the cases' check lines unchanged):** three faults kept the
voters from voting, each fixed in the frame: (1) the eight held each other's hints and met in one mesh, so every member had
sent to every other (24 voters now join, kept apart from the four askers, the way in one way); (2) on one machine M's 'B'
leaves its unbound socket from 127.0.0.1 whatever its `--bind`, and every asker had sent to 127.0.0.1 (the STUN servers and
the fake DHT lived there): every 'B' would have been a void vote (the servers now at 127.0.0.3-5); (3) the four askers, their
offer on, announce themselves as relays on the DHT (link-path-spec 8d's TRIAL) and every `--open` member asks each relay it
finds its key at once (19a's welcome), so every member had sent to every asker within a second of its start (the voters now
look relays up on a DHT of their own). With the three fixed (results\r347\dialback-095646) DB2, DB4 and DB5 pass; DB1, DB3 and
DB6 still fail: in a swarm of 32 the members' own traffic (shuffle replies, passive checks, self-checks, deaf asks) leaves the
full-cone askers' neighbours' neighbours few members that never sent to them within a minute (n2: one vote of three in its
first rounds, none after; n0: none). **Named (a protocol question, not the frame's):** a relay-offering member is asked its key
by every open member that finds it under the relay name (8d, 19a: every relay found is registered with), so in a world of few
relays, or for the relays nearest the name's lookup, no stranger is left to vote for its dial-back, and its field 14 (DIR-I25)
cannot stand. **Restated (round 439; open items G.27 (aa), (ad)):** the cause read in 13.2's rules and round 347's run: a
'B' proves the asker reachable only from an address its router holds nothing for, so M refuses when it ever sent to the
asker's IP, and the asker voids a 'B' from an address it sent to; in a swarm where every member has exchanged packets with
the asker (round 347's 32: shuffles, passive checks, the relay welcomes of 19a), no witness is left, and the rounds say
nothing ("DONE, none sent": 13.3's row), so a full-cone asker stays without field 14. It is the frame's for (aa) (a small
swarm meets all-to-all within a minute) and the protocol's for (ad) (few relays: each relay is registered with by every
member that finds it; in a network of R relays and N members, each member registering with the 8 its lookup of the relay
name returns, a relay is asked by about 8N/R members, so witnesses run out only while R is near 8 or below, a new network's
first days or the lab's). Named, with a candidate not built (it changes field 14's evidence, DIR-I25, and 13.2's rules: a
round of its own, spec first): **a stranger's first packet as the proof** (an asker that gets a packet from a public IP it
never sent to, not its own and not of its home network, has a router that lets strangers in: exactly what a 'B' proves; in
the world of few relays every registration is such a packet), each such packet counted as one witness, the newest evidence of
either kind deciding, so a router that closes is still caught by the next dial-back that finds a witness. **Built
(round 530): 13.7.**

### 13.6 As built (18 Nov 2026: 03.10's code; its runs gathered for the end)
- **NEW tools\mt-dir\mt-dialback.h:** `dialback::DialBack` (the asker's rounds and verdicts, N's forwarding and limits,
  M's refusals and the 'B'), `b_packet`, its selftest. **tools\mt-dir\mt-swarm.h:** `holds_ticket`.
- **tools\mt-dir\dir-proto.h:** one DialBack a DirNode (`NodeConf::dialback`, `relay_offer`, `db`), the frames 0x40-0x43
  routed, a raw 21-byte 'B' to it, field 14 of the emulator's card by it, the announce rule, `relays(n)`, the hooks
  `observed_ip`, `send_b`, `door_port`, `addr_stranger`, `contacted_ip`.
- **mt-node v9.5i** (tools\mt-link\patches\v95i-dialback.py): the asking core, a new mapped address asks at once, the 'B'
  sent from a fresh socket and read on the door (IPv4), field 14 by the verdict, `dir relays`, `dir status`'s DIRDB line,
  the test switches MTD_TEST_DIALBACK_S and MTD_TEST_DIALBACK_PORT, the selftest's DB line. **dir-emu v8:** RL1 (a 'B'
  is a raw datagram: an open device takes it; the others only from a device they sent a raw datagram to in 30 s).
- **Named, not built:** the dial-back over IPv6; plan 02's use of `dir relays` for its 8c registrations; `--dir-quiet`
  (03.10's hook for plan 05's offer: its bytes are 03.1's SS5 first); a verdict lost when the asking core is made again.

### 13.7 A stranger's packet as a witness (mt-node v9.7c; open item B.56 (b); round 530, 28 Nov 2026; specified before its code)
*Why: 13.5's finding. A 'B' proves the asker reachable only from a device that never exchanged a packet with it, and where
every member has (a small swarm within a minute; a relay in a world of few relays, which every member that finds it under
the relays' name registers with: about 8N/R askers a relay), no such device is left, every round says nothing, and a
full-cone relay never gets field 14. Yet those very registrations are the proof a 'B' gives: a packet from an address the
asker never sent to came in through its router, so its router lets strangers in (endpoint-independent filtering, RFC 4787
5; with any other filter the packet is dropped). 8d's PROVED reads the same arrivals (its 24 h, not 30 minutes: 13.2 says
why it does not stand in). Decided here (decision 246, the lane's; 13.5's candidate taken whole):*
1. **A witness** is one arrival on the first door (the socket whose STUN-mapped port field 14 announces), over IPv4, from an
   address that is public (not of the home network, not a relay's stand-in, not IPv6), not the node's own public IP, and
   never sent to (8d's contacted set, `rm_stranger`: no port of that IP sent to, and a forgotten one only once it has been
   forgotten 10 minutes; while the set's hold is on, nobody is a stranger), of one of these kinds, each only once its own
   check passed:
   - (a) a relay registration 'R' (8c's MAC; under load its mac2 too): 8d's measure, read there unchanged;
   - (b) a member's welcome 'W' (its 8c MAC; under load its mac2) and (c) a stranger's seek 'S' (its seal opened) (19a);
   - (d) a stranger's first message 'J' (link-path-spec 19, DC-I6): its mac1 passed while its address was a stranger's,
     noted (at most 1,024 addresses, each 10 s), and its 'J' with a valid mac2 from the same address and port within those
     10 s (the cookie's answer is written as sent, so the address is read as a stranger's at its first 'J'; the mac2 then
     proves that address is the sender's).
   A witness gives its network (link-path-spec 19's: the /16) and its time; the newest of each network is kept, at most 64
   networks (the oldest goes), and one older than 30 minutes is forgotten.
2. **The strangers' verdict:** REACHABLE once witnesses of 2 networks or more are held within the last 30 minutes (the
   dial-back's `need`); its time is that of the witness that made it so, renewed by every later witness while 2 networks
   are held.
3. **The newest evidence decides:** while the strangers' verdict is newer than the last dial-back verdict, field 14's
   condition is that verdict within its 30 minutes; else the dial-back's, as before (13.2). A NOT REACHABLE dial-back
   verdict forgets every witness held (DIR-I80): after it, two new networks are needed. A REACHABLE one and a round that
   says nothing forget none.
4. The dial-back's rounds are unchanged (every 25 minutes, 3 voters of 3 networks, its silence saying nothing); a witness
   asks for no round.
5. `dir status`'s DIRDB line: `verdict=` stays the dial-back's own; NEW `wit=` (the networks held within 30 minutes),
   `wit_n=` (witnesses counted in the run, every kind), `reach=` (field 14's condition now: yes or no) and `by=`
   (`dialback`, `strangers` or `-`: which evidence decides now).

**Failure cases**
| Case | Seen | Done |
|---|---|---|
| the router closes (a filter turned on, a port-restricted router after a full-cone one) | no stranger's packet comes in any more | the witnesses age out in 30 minutes; a dial-back that finds voters says NOT REACHABLE sooner and forgets them: field 14 gone within 30 minutes and a tick, DIR-I25's bound as before |
| hostile voters say "sent" and send no 'B' (a NOT REACHABLE that lies) | the verdict forgets the witnesses | two new strangers of two networks bring field 14 back: the liars cost a relay at most the time to two registrations |
| one stranger only, or all of one network | 1 network held | no verdict by strangers (the 'B''s 2 of 3 kept as the bar) |
| a source address forged from the asker's own home network or path, below load ('R', 'W', 'S' carry no return check then) | a witness that no router let in | named: 8d's PROVED has the same limit; only a device on that network or path can do it, and it gains a relay announced that others find dead and drop (8c's rule); a 'J' counts only with its mac2 |
| a stranger's 'J' whose mac2 never comes (a forged 'J', B.41) | noted, never confirmed | forgotten after 10 s; nothing counted; the note costs 24 bytes, 1,024 at most |
| many strangers (a relay much asked) | witnesses of many networks | 64 networks kept, the newest; one witness a network renews the verdict |
| the contacted set forgets in bulk (its hold) | nobody is a stranger | no witness while the hold lasts (8d's rule) |
| a stranger behind the same carrier NAT (100.64/10) | not public | not a witness |
| a witness over IPv6, or on the second door or the home socket | not the first door's IPv4 | not counted (13.2's dial-back is IPv4 only, named there) |
| the asking core made again (a new held block first) | the core's DialBack is new | its witnesses start empty, as its verdict did (13.6's named loss) |
| an older node (before v9.7c) | reads no witness | its field 14 by the dial-back alone, as before; no wire change |

**Invariants:** DIR-I25 (restated), DIR-I79 and DIR-I80 (13.4).

**Tests:** mt-dialback.h's selftest DB gains the class's lines (witnesses of one network: no verdict; of two: REACHABLE and
the dial-back's own verdict unchanged; a NOT REACHABLE round after them: not reachable and none held; one new witness:
still not; a second network: REACHABLE; 30 minutes on: not; with no witness every verdict as before); mt-node's selftest NEW
WJ (the 'J' notes: a stranger's first 'J' noted and its mac2 'J' within 10 s counted once, at 11 s not, a known address
never noted, the cap); NEW test_dialback.py --wit (DB7: a lone asker, full-cone home, its offer on, no swarm neighbour so no
round can ask, and two registering members of two networks: `wit=2 reach=yes by=strangers` within 15 s of the second
registration, field 14 in its card file; then a port-restricted home (`--home pr`): no witness, `reach=no`). The emulator
does not model the witnesses (it has no registrations nor stranger handshakes: RL1 unchanged, named).

## 14. The directory by unit (plan 09's round 09.2; decision 140; units-spec 2, 3 and 8; specified 19 Nov 2026 before its code)
*Units-spec 1-3 say what a unit, a run and a slice are and that the directory keeps a swarm a unit. This section is the
directory's part exactly. The rule that makes it safe: a model without a template behaves exactly as before it (units-spec
7): every core, key, frame, file and line below is then the one sections 5-12b already give.*

### 14.1 The template on the device
- NEW `D\units.txt` (written by the program from the release's template, 09.1's `units.json`; mt-node only reads it): one
  line a model `MODELHEX U S0 L`, '#' a comment, CR and trailing blanks ignored: MODELHEX 32 lower-case hex (the 16-byte
  model hash as `dir want` spells it), U the unit's layers (1..255), S0 the first layer members serve, L the last layer
  + 1 (S0 < L <= 65,536), so K = ceil((L - S0) / U) units (at most 1,024), unit k = layers [S0 + kU, min(S0 + (k+1)U, L)).
  A damaged line, or a second line of a model already read, is skipped and counted (`units_bad`); at most 64 models.
- Read at the start and again within 2 s of a change of its time or size (as parts.txt, 12b.4). A model with no line has
  no template: its blocks are today's.
- **A range on the edges:** layers [F, T] (inclusive, as field 6 and `dir want` spell them) lie on a template's edges when
  F = S0 + aU and T + 1 = min(S0 + bU, L) for some a < b: the units [a, b).

### 14.2 The cores: one a unit
- **A unit's block:** the 20 bytes model (16) | lo (u16) | hi - 1 (u16) of its layers [lo, hi). Its core (the DirNode of
  5.1: one a held or wanted block) is that block's: its swarm id is 5.1's `"DNILE-SWARM1"` id over those 20 bytes, its
  meeting points 5.1's keys over them, its Q body and its WHO name them. So **a one-unit block has today's bytes exactly**
  (the swarm id, the points, the Q and the WHO of a block whose range is one unit are the unit's), and the swarm id is
  over (model hash, unit) as units-spec 3 asks: two templates of one model cut other units, other ids, never mixed.
- **Which cores a range gives** (`cores_of`): a model with no template, or a member's range off its template's edges (an
  older member, a whole-block card: units-spec 3): one core, the range's own (today's). A range on the edges: one core
  a unit of [a, b). A member's run over **R_MAX = 8 units**: none (14.3). A head's range off the edges: none (14.4).
- **A card in a core:** a core takes a checked card whose field 6 is its own block (today's), or whose range lies on the
  same model's template edges as a run [a, b) holding the core's unit k (a <= k < b) with b - a <= R_MAX; a run over
  R_MAX holding the unit is **refused** (counted `run_big` in the core's line, as `other_block` is: 5b.2), any other
  range is another block's (5b.2, unchanged). Inside the core such a card is "this block's" for every rule of 5a-5c and
  12 (the store, JOIN and NEIGHBOR's gate DIR-I38, the TOPs, SAMPLE, WHO's answer, the Q's answer, the counts).
- **The emulator's stand-in:** a card's run is its first unit's label and a span (units from it on); the span rides in
  the stand-in's last byte (bit 0 the observer flag, bits 1-7 span - 1), so a span-1 card is v9's bytes.

### 14.3 The member side: a run joins every swarm of its run
- A published card (10.2) is handed to every core of its range (14.2): a run of n units joins n swarms, n <= R_MAX; a
  member's lease, announces (5.1: each unit's 16 points), JOINs, TOPs and dial-back are each core's as before; the card
  is one card (one key, one sequence, field 6 the run's range), so every swarm holds the same bytes.
- **Refused, said once a file, counted:** a run over R_MAX (`run_big`: no swarm joined, the card stays in `D\pub`); a
  run any unit of which a held run of another hand-over file holds already (`overlap`: "never one unit twice",
  units-spec 1; its card is not handed to any core); more than 64 held cores in all (8 runs of 8: `cores_full`).
- **A run that changes** (the hand-over card's field 6 moved or shrank, units-spec 5): at its re-issue (10.2: a change of
  field 6 re-issues at once) the cores of units no longer in it stop holding (5.1's `dir_core_gone`: its card dropped, the
  core a head's again) and the new units' cores join; a run that goes GONE leaves every core it held.
- The dial-back's asking core is the first held core (13.2, unchanged); the push-sum (B4.1) runs in every held core (a
  swarm member that did not would lose its neighbours' mass): a run of n units runs n push-sums (named: n times a
  block's agg bytes).

### 14.4 The head side
- `dir want MODELHEX FIRST LAST` on a model with a template: the range must lie on its edges (else `bad: MODEL8.. is cut
  into units of U layers from S0 (units.txt): FIRST LAST is not on their edges`); it wants one core a unit. At most 16
  wants (as before) and **32 wanted cores in all** (`bad: 32 cores are wanted already`), so each core's chosen view keeps
  512 / 32 = 16 cards at least (units-spec 3's "16 a unit"; DIR-I2's 512). Two wants may share a core: it stays wanted
  while one of them holds it. `dir drop` of a want lets go each of its cores no other want holds (and its region step).
- **The view (10.3) by (key, card's range):** a core's chosen view puts its cards in the head's view by their own field
  6, so a run card seen in three units' views is **one entry and one file** (`KEYHEX-FIRST-LAST.card` of the run: one
  member, its key: units-spec 3); it leaves the view (`.gone`, DIR-I8) only when no wanted core's chosen view and no
  region step holds it any more. `dir feed` and dir_take take a card whose range a wanted core lies in.
- **The region step (5.1b) is a unit core's:** `dir region ... MODELHEX LO HI-1` of a wanted core (a unit, or today's
  block); on a want cut into units: `bad: the block is cut into units (units.txt): a region step is one unit's`; a run
  card holding the step's unit is the step's block's card.
- `D\models.status` (12.4): a model's `blocks` are its wanted cores, so a templated model lists its units; the state is
  the worst unit's (12.2, unchanged: a model is NOT AVAILABLE when one unit has no holder, units-spec 2).

### 14.5 The counts per unit (12.1 by unit)
A core's counts (claimed, reached, nearby, measured) are 12.1's over the cards it holds; a run card is held by every
core of a unit it holds, so **a run counts once in every unit inside it** (UN-I4) and never in a unit outside it.

### 14.6 The adviser over units (12b.5; decision 139's fill; units-spec 2)
- The candidates and the held set are cores: a held run is the held cores of its units; parts.txt carries one line a
  unit (09.1's one part a unit: `MODELHEX LO HI-1 SIZE_MB MANIFEST`). A unit inside a held run is never a candidate.
- **The adjacency tie (UN4):** in a model with a template, inside one need and one count of holders reached, a unit
  **adjacent to a held run** of that model (its lo is the run's hi, or its hi the run's lo) comes first, when the run
  with it stays within R_MAX; then 12b.5 (3)'s order as before (the smaller part, none nearby first, the first layer, the
  model). Adjacency is to the held runs only, never to units taken in the same walk (named: the walk stays one sorted
  order; at a tie the lower unit comes first anyway, so a fill from nothing takes consecutive units). A model without a
  template: the tie is not looked at (v9.5n's order exactly).
- The one-shot (`--advice D`) reads `D\units.txt` too: a held card's run is held as its units.

### 14.7 Failure cases
| Case | Seen | Done |
|---|---|---|
| no units.txt, or no line for a model | the read | today's blocks (units-spec 7) |
| a damaged line, a second line of a model | the parse | skipped, `units_bad` |
| units.txt changes while running | its time or size (2 s) | the wants and the published runs are resolved again: cores left and made; a core left drops its cards (DIR-I8) |
| a member's card off its template's edges | 14.2 | one core of its own range (an older member: named, a head with the template does not find it) |
| a run of 9 units | 14.2 | no swarm joined (`run_big`), said once |
| a card claiming a run of 9 units (hostile or old) | the core's check | refused (`run_big`), never stored or passed on |
| two hand-over runs sharing a unit | 14.3 | the later refused (`overlap`), said once |
| a head's want off the edges | the parse | `bad: ... not on their edges` |
| a 33rd wanted core | the count | `bad: 32 cores are wanted already` |
| a member's run shrinks | its re-issue | the cores it left stop holding; heads see its card go there (its LEAVE is 5a's) |
| a member's run moves while a head's session uses a unit it left | the head's join | mt-block's E_BAD_MESSAGE (units-spec 5; 09.3's) |

### 14.8 Invariants
- **UN-I4** (units-spec 6, made exact): a run card counts for every unit core of the run and only there, once a holder.
- **DIR-I42** a core stores, serves and counts only cards of its own block or of a run on its model's template edges that
  holds its unit and is at most R_MAX units; a member joins the swarms of its run's units and no other; a model without a
  template gives exactly the cores, ids and files of sections 5-12b.

### 14.9 Tests (written 19 Nov, NOT RUN: gathered for the end)
- mt-node's selftest **UN** (in memory): units.txt's lines (good, damaged, a second line of a model); a range on the edges
  and off them, the last unit short; a one-unit block's core key equal to the block's (so its swarm id); `cores_of` for a
  member (a run of 3: three cores; of 9: none) and a head (off the edges: none); a covered card, a run over R_MAX, another
  range; a DirNode of unit 1 taking a stand-in run card of units 0-2, refusing one of 9 units (`run_big` 1) and one of
  units 2-3; the adviser's UN4 below on made-up counts, and a model without a template keeping v9.5n's order.
- dir-emu v10's NEW **UN5**: a model of 10 units, 12 members in each unit's swarm, a member X holding the run of units
  2-4 (three DirNodes of one key on one device) and a member Y claiming a run of 9 units (units 0-8): at 180 s X's
  DirNodes each joined (an active neighbour), X's card held by every member of swarms 2, 3 and 4 and by no member of any
  other swarm, Y's by no node at all (`run_big` counted), and a head observing the 10 units holds and has measured X in
  units 2, 3 and 4 only (UN-I4); X's bytes a second are reported (three swarms: DIR-I2's figure, NOT VERIFIED at 8).
- dir-emu v10's NEW **UN4**: a model of 12 units of 100 MB, its holders reached 0, 4, 0, 1, 4, (held), (held), (held),
  5, 2, 3, 2 (each of its own network), the adviser's device holding the run of units 5-7 and a share of 1,000 MB; at
  240 s the head's own counts given to the adviser (mt-advice.h) fill exactly units 0, 2, 3, 9, 11, 10 and 4 (the
  missing, the one at risk, then the thinnest; unit 4, adjacent to the held run, before unit 1, equally thin, which the
  order without the tie takes: both said). Since round 800 (3a.5b, DIR-I87) the order without the template counts each
  block a run and stops at K_MAX (8) runs: units 0, 2, 3, 9 and 11 (dir-emu v46).

### 14.10 As built (19 Nov 2026, mt-node v9.5p: tools\mt-link\out\mt-node-v95p.exe; tools\mt-link\patches\v95p-units.py)
- **mt-node.cpp:** `units::` (Tmpl, `parse`, `run_of`, `unit20`, `cores_of`, `covers`, its selftest), `D\units.txt`
  read every 2 s (`dir_units_tick`), `dir_core_own` handing a run to each core (`DirOwn::cores`), `run_big`,
  `overlap`, `cores_full`, `dir_card_fill`'s covering run, `dir_want_cores` and the 32 cores, `dir_card_wanted`,
  `dir_vk_held` (one view entry a (key, card's range)), the region step's run card, the one-shot's units, `dir
  status`'s DIRUNITS line (only with a template), the selftest's UN line.
- **tools\mt-dir\dir-proto.h:** `R_MAX`, `Card::span` (the stand-in's last byte), `NodeConf::run0` and `span`, `mine`,
  `covers`, `run_big=` in the core's line, `units_selftest`. **tools\mt-link\mt-advice.h:** `Model::units`, the
  adjacency tie. **dir-emu v10:** UN4, UN5 (run_dir.py).
- **Found while building, decided:** a hand-over card whose field 6 changes leaves its old block's core (v9.5o left it
  held: the core of a block the member no longer served kept answering for it); dir-emu's `multi` (a key's second node,
  SP4) never held a key, since v4 (its own erase): fixed in v10, so SP4 runs again; mt-node's source needs MSVC's
  `/bigobj` from v9.5p (C1128 without it: built with `CL=/bigobj`; build-msvc.ps1 is the coordinator's to change).

## 15. A part on disk, and a holder asked to load (mt-node's half of member-offer-spec 17; the audit's finding 10; specified 19 Nov 2026 before its code)
- **With the economy's protocol (economy-protocol-spec 3.3; noted in round 588):** a part served from disk is paid as a kind 3 count.
*Member-offer-spec 17 says why and what (field 20, the owner's `load_on_ask`, the ask, the advice entry); this section is the
directory's part exactly. The rule that keeps it safe: an ask only ever writes advice; nothing in mt-node loads, and the
owner's word (`load_on_ask`) decides whether his parts on disk are named at all (DSK-I1).*

### 15.1 Field 20 in the published card
- **The program's list:** NEW `D\disk.txt` (the program's, mt-node only reads it): one line a part this device's program
  opened and identified on disk (DSK-I3: the program's word, named) `MODELHEX FIRST LAST WIDTH LOAD_S` (field 6's
  identity: the model's 16 bytes as 32 lower-case hex, first <= last <= 65,535, the width a u32; LOAD_S the seconds a load
  would take, 0..65,535, 65,535 unknown), '#' a comment; a damaged line skipped and counted (`disk_bad`); the first 8 good
  lines taken. Read again within 2 s of a change of its time or size.
- **The owner's word:** the offer file's key `load_on_ask` (member-offer-spec 12's file, `--offer FILE`: 1 lists, anything
  else or no offer file: 0, the default). With 0 the published card carries **no field 20**.
- **The field:** with `load_on_ask` 1, field 20 = the list's entries, each 26 bytes (the 24-byte identity | load seconds
  u16), in the list's order; an empty list: the hand-over card's own field 20 when it checks (the lab's mt-block member
  with MT_BLOCK_DISK_PARTS), else none. A card over 1,100 bytes loses field 12 first (10.2), then field 20's last entries
  one by one. A change of field 20 re-issues the card (10.2's state).
- **mt-card.h's field 20 (`F_DISK`):** a length of 26 x n, n 1..8; each entry's model not all zero bytes and its first layer
  at most its last; else the card is refused ("the parts on disk: ..."). A claim like field 6: the head checks the
  identity at the greeting (I17). `mt-card make ... disk=MODELHEX:FIRST:LAST:WIDTH:SECONDS` (up to 8) and `show`'s
  `20 on disk ...` line.

### 15.2 The ask: `dir load-ask MODELHEX FIRST LAST` (the asker's node)
- The line as `dir want`'s (the same parse; the part named by its first 20 bytes: model | first | last). Answers: `ok
  asked N KEY16,KEY16` (N 1 or 2, each key's first 8 bytes as hex); `none: no card held here names that part on disk
  (field 20)`; `busy: the holders of that part were asked in the last minute`; `bad: why`.
- **The holders:** every card in this node's cores' stores (held and wanted cores; never a hand-over card, never one of
  our keys) whose field 20 names the part and whose field 9 has room (first byte >= 1); one a key; ordered by this node's
  own measured trip (unmeasured last), then the key; the first, then the first of another network (the card's network:
  10.3's NET of its session, else its field 11's /16), else the next: **at most 2 a part a minute** (DSK-I2: a second
  `dir load-ask` of that part within 60 s is `busy`, nothing sent).
- **LOADASK** (a directory datagram, user 1, routed by its type before any swarm id): `0x61` | the part (24: its field 20
  entry's identity) | the asker (32: the key of the core that sends it, the one its session dialled with) | t (u64 unix
  ms) | expiry (u16 s, 120) | nonce (8, random) | sig (64) by the asker over `"DNILE-LOADASK1"` and every byte before it:
  139 bytes. Sent over the holder's session (else a short contact dialled from the card held: 5.1a's way).

### 15.3 The holder's node: advice, never a load
- A LOADASK is taken only when, in order: it is 139 bytes; it came over a session dialled with a card whose key is its
  asker (02.15's card at the handshake: the asker's card checked by its five steps; a session without a card: refused,
  `no_card`); its signature checks (`sig`); its time is within [now - 120 s, now + 120 s] and its expiry is at most 120 s
  and not past (`old`); its (asker, nonce) not seen in the last 120 s (`replay`; 4,096 kept); the part is one of this
  device's list (`not_mine`); this asker did not ask this part in the last 60 s (`rate`: one a part a minute an asker,
  the holder's own limit). Every refusal is counted (`dir status`'s DIRDISK), never logged a frame each.
- **Taken:** the part's ask record holds each asker's last time (10 minutes; 16 askers a part, 64 parts at most) and the
  latest expiry; the log says once a part an episode `DIR: asked to load MODEL8.. F-L by KEY8.. (member-offer-spec 17):
  in advice.json (load_on_ask N): nothing is loaded here`.
- **advice.json's NEW `"asked"` list** (after `entries`, only while a part has an ask in the last 10 minutes; rewritten at a
  change): `"asked": [{"model": "<32 hex>", "layers": "F:L+1", "first": F, "last": L, "width": W, "load_s": S, "asked": N,
  "since": unix_s, "until": unix_s, "load_on_ask": 0|1, "size_mb": X, "manifest": "<parts line's>"}, ...]`: N the askers in
  the last 10 minutes, since the first ask of the episode, until the latest ask's expiry, load_on_ask the owner's word as
  mt-node read it, size_mb and manifest from parts.txt's line of that range (0 and "" when none). A part this device now
  holds loaded (a held core of that block) leaves the list. The program (the runner) loads it when the owner's offer
  (`load_on_ask` 1) and room allow (DSK-I1; the runner's: not mt-node's). The one-shot `--advice D` has no asks (memory
  only: named).

### 15.4 The directory's state: `on_disk` in models.status (12.4)
A model's line gains `"on_disk": [[FIRST, LAST, N], ...]` after `blocks` (only when one is listed, so a line without parts
on disk is v9.5o's): each wanted block that this head reached no holder of (reached 0) and that N distinct keys of this
node's cores' stores name in field 20 without holding it loaded (not in that block's store). The state is unchanged (12.2:
NOT AVAILABLE after its search); the head may say "loading" (the program's). Named: a device that holds parts on disk and
none loaded has no card in any swarm (a card of a swarm needs field 6), so its disk is not seen. *Its reason (round 439; open
item G.22 (g)):* a card in a swarm says "I serve this block" (field 6, the head's greeting checks it: I17), and a swarm's
members, slots and bytes are those of devices that serve (DIR-I2, 5a); a device that serves nothing would take a place in
every swarm of its disk's parts for nothing a head can use until it loads. Such a device's first part comes from its own
adviser (12b: the parts its share should hold, written into advice.json; the program loads them), not from another head's
ask; once it serves one part, its card's field 20 names the rest of its disk and the asks reach it. **The one-shot `--advice
D`** (12b) has no asks by its nature: it reads a folder once and writes advice once, with no node running to take a LOADASK
(an ask needs a session, DIR-I43).

### 15.5 Failure cases
| Case | Seen | Done |
|---|---|---|
| the owner's `load_on_ask` 0, or no offer file | the offer's key | no field 20; an ask from an old card writes advice only, with load_on_ask 0 |
| a damaged disk.txt line | the parse | skipped, `disk_bad` |
| a card with a field 20 of 25 bytes, 9 entries, a zero model, first > last | mt-card's parse | the card refused |
| a forged LOADASK, or one signed by another key than its session's card | the signature, the session's card | refused (`sig`, `no_card`) |
| a replayed LOADASK | its (asker, nonce) | refused (`replay`); after 120 s its time (`old`) |
| an asker that floods | one a part a minute an asker | refused (`rate`), counted |
| an ask for a part this device does not list | its list | refused (`not_mine`) |
| a head asks again within a minute | DSK-I2 | `busy`, nothing sent |
| no card names the part | the stores | `none` (04.10's pause runs to its end, as today) |
| a holder that never loads (it cannot, or its owner says no) | nothing comes | the asker's chain stays paused; from 10 minutes after its first ask that holder is skipped for an hour, so the next ask picks the next holder (15.5a, DSK-I4; v9.5p-v9.6u: no skip record, and the pick, the nearest first, asked the same two every minute) |

### 15.5a A holder that does not load is skipped for an hour (mt-node v9.6v; round 440; open item G.22 (g), its second part; specified before its code)
The asker's node keeps, for each part and holder it asked, the time of its first ask (kept an
hour). A holder whose first ask of that part was 10 minutes ago or more (the ask's own life, 15.3: an advice entry lives 10
minutes), and less than an hour, and that still names the part on disk without holding it loaded (its card is not in that
block's store), takes no place in the pick; after the hour it is a candidate again. When every holder is so skipped, `dir
load-ask` answers `none: every holder that names it was asked 10 minutes ago or more and has not loaded it (skipped for an
hour)`. Counted: the DIRDISK line's NEW `skipped=`. **DSK-I4:** from one asker's node a holder is asked for a part it does not
load for at most 10 minutes in any hour. Pure: `disk::skip_of` (the selftest's RS line). *As built (round 440, mt-node v9.6v;
r440-node.py):* `disk::skip_of`, `dir_disk_first` (an hour, 4,096 at most), the skip in `dir_load_ask`, DIRDISK's `skipped=`;
the selftest's RS only: a process case needs a holder that does not load for 10 minutes (owed, not written).

### 15.6 Invariants
DSK-I1 (an ask only writes advice: mt-node never loads, starts or stops a member for it), DSK-I2 (at most 2 holders a part
a minute from one asker's node), DSK-I3 (field 20 lists only the program's list, and only with the owner's
`load_on_ask` 1); **NEW DIR-I43** a LOADASK is taken only over a session whose card key is its signer, within 120 s,
once a nonce, one a part a minute an asker.

### 15.7 Tests (written 19 Nov, NOT RUN: gathered for the end)
mt-card's selftest: field 20 of 26 bytes taken and read back, 25 bytes, 9 entries, a zero model and first > last
refused. mt-node's selftest **DK** (in memory): disk.txt's lines (8 taken, damaged skipped); field 20's bytes and read
back; a LOADASK made and taken; a wrong key, its session's card another key, an old one, a replay, a part not listed and
a second ask within a minute refused, each counted; the asked record's 10 minutes; the advice's `asked` list's JSON; the
asker's pick (room, two networks, at most two, our own key never); busy within 60 s; the on_disk count. NEW
tools\mt-dir\test\test_disk.py (DK2-DK4, test_dirnet.py's frame, four nodes behind full-cone homes, one block 0-9 held
and wanted by each, a fifth part 10-19 on disk at nodes 1 and 2 with `load_on_ask` 1, at node 3 with 0): DK2 node 0's
card view shows field 20 for nodes 1 and 2 only; DK3 `dir load-ask` of 10-19 at node 0: `ok asked 2` naming nodes 1 and
2; their advice.json `asked` entries <= 10 s, node 3's none; again at once: `busy`; DK4 node 0's models.status, wanting
10-19, says `"on_disk": [[10, 19, 2]]` once its search found none.

### 15.8 As built (19 Nov 2026, mt-node v9.5p; tools\mt-link\patches\v95p-disk.py)
mt-card.h's `F_DISK` and its check, mt-card.cpp's `disk=` and `show` (built as tools\mt-dir\out\mt-card-v95p.exe);
mt-node.cpp's `disk::` (the list, the field, LOADASK's bytes, the holder's checks and records, the asker's pick, its
selftest), `D\disk.txt` and the offer's `load_on_ask` read, field 20 in the published card, `dir load-ask`, LOADASK in and
out, advice.json's `asked`, models.status's `on_disk`, `dir status`'s DIRDISK line, the selftest's DK line;
tools\mt-dir\test\test_disk.py DK2-DK4.

## 16. The named limits, weighed (round 524, 28 Nov 2026; the mt-node lane's helper; decision 246: the lane decides and names it)
Each limit the open items still carried as "named" was read again against the code and the runs. A limit is kept when removing it
costs more than it saves or would open a worse door, and its reason is written here; one that a later round answered points at
it. No code changed in this round.

| Limit (open item) | Where named | Read again (the code, the runs) | Decided |
|---|---|---|---|
| a new install or a new network: every key young for 3 days (B.46 (c), first) | 3a.3 | built in round 522 (v9.6y, DIR-I73) | answered: the caps bind only on a record of age |
| the dial-back in a swarm of 8 may stay silent (B.46 (c), second; G.27 (aa), (ad)) | 13.5 | the asker contacted every member, so no witness is left | its own entry, B.56 (b) (the witnesses run out): not closed here |
| OW2's replay proven only by the selftest (B.46 (c), third) | 3b's tests | a replayed sealed packet is dropped and counted in real processes (test_v7's part 2, and S3: an accepted first message again refused, no new keys); "own" needs two signatures bound to this session (DIR-I26), checked by the selftest OW on every build | kept as it is: a process test of a captured OWN would need the sealed bytes out of the link (a test switch on the wire) and would test nothing those two do not |
| a region card is not observed: no TOP or UPDATE, it lapses within its hour (B.48 (b)) | 5.1b | a region card is a one-shot sample of a far region's members the head's block layer asked for (`dir region next`, its hops over 40 ms); observing it would hold a session to a far member a card, and a TOP from a far swarm's sources | kept: the head's block layer measures each at its HELLO (I23) and never chains a dead one; the card leaves within its hour; the block layer asks the step again while its hops stay slow |
| the core's view cut to 32 less the region cards sends measured cards `.gone` (B.48 (e)) | 5.1b | the cut keeps the core view's first by the head's own order (its measured trip and step time, 10.14) and drops its tail | kept: the cards cut are the slowest the head measured, the ones the region step was asked to replace; DIR-I2's 512 cards a head is the bound |
| a head signed under a root the device has not rotated to yet is missed (G.22 (f), second) | update-trust-spec 4d | a node checks a head only against its own trusted root (UT-I11); a head it cannot check is never kept or passed on | kept: taking an unchecked head would let any device stop every update (a fork claimed); the device's updater rotates its root at its next check (TUF's chain), and from then such heads are checked |
| the others' cut rule (two refutations) fires under loss (G.27 (b)) | 5a, 5a.8 | 5a.16 (2): two refutations alone void nobody since v9.6g; the others void an accuser only on X's flag | answered by 5a.16 (round 369; dir-emu v26-v27's SW2 and SP3c at 5% loss: no honest member voided) |
| clock skew against a record's time (G.27 (e)) | 5a.14, 5a.15 (2a) | a record's time against a card's issue: a skew of s lets an accusation made within s of a re-issue go uncounted where the new card is held, until the accuser's next one 10 s later; 5a.15 (2a) answers by the subject's own clock (its signed mark) | kept: the cost is one accusation 10 s late at some nodes, a crash still DEAD by the next; clocks are the device's (a skew over 60 s is told to its owner, 10.3's clock_off) |
| at 10% loss most links are cut (G.27 (f)) | 5a.8 | 5a.16 (3)'s three PINGs: about 0.7% refuted at 10% loss (0.19^3), under 5a.8's 3% line, which now falls at about 17% loss | answered at 10% by 5a.16; kept above 17%: a link that loses a sixth of its datagrams is not a neighbour worth its slot, its cut costs one refill |
| a liar that PINGs often stays under 3% (G.27 (g)) | 5a.8's table | its accusations count only with a ticket (DIR-I32), at most one an accuser a subject a 10 s, X's own cut bounds what it says of X, and since 5a.16 the others void it on X's flag | kept: what it buys is its own bytes spent on PINGs; it can never take X DEAD alone (C = degree - 1 confirmations, or the timer, refuted by X) |
| a swarm with fewer than 3 items a minute never judges a mute (G.27 (m)) | 5a.9 | 5a.12 (v9.5y): a quiet neighbour is asked for our own card, which judges it in a quiet swarm (SP1 at 20% mute 100 of 100 at seeds 1-5) | answered by 5a.12 |
| a mute that takes every item from us is kept (G.27 (m)) | 5a.9 | it relays nothing to us, but nothing of ours is lost: we push to every neighbour, it is one of five | kept: it costs one slot; the network cap (one a network) bounds how many such a liar holds |
| a partial relayer is never judged (G.27 (m), (t)) | 5a.9, 5a.12 | a neighbour that relays some ids and drops others answers the rule's three items a minute | kept: judging partial relaying needs a count of what each neighbour should have relayed, which no node knows (a GOSSIP's sender cannot tell a lost one from a held one); the spread's other paths (four other neighbours, SYNC every 60 s) carry what it drops |
| the emulator's memory 20-70% more at a swarm's start (G.27 (m)) | 11.2 | the emulator's, not the protocol's: its memory guard stops a run before it pages | kept, named in the emulator |
| an honest neighbour that lacked a card a SYNC brought is counted (G.27 (o)) | 5a.10 | its own neighbours were mutes: it brought nothing | kept: a false drop of a link that brought nothing; both sides refill |
| a quiet swarm's members ask outside nearly every minute (G.27 (o)) | 5a.10 | 18 bytes when the stores are one (a hash), about 1,000-2,100 asks a run of 600 | kept: that is the price of a deaf minute's check, under 1 B/s a member |
| an asked mute gives nothing (G.27 (o)) | 5a.10 | 5a.11 (5) | answered |
| clock skew on a card's issue time (G.27 (o)) | 5a.10 | as 5a.14's records (above) | kept |
| a liar that serves the asker's own card and relays nothing (G.27 (t)) | 5a.12 | partial relaying (above) | kept |
| a neighbour that turns mute after answering found in about 10 min 45 s in a quiet swarm (G.27 (t)) | 5a.12 | 5a.12's period (a GRAFT every 10 s to a neighbour quiet a minute, three unanswered) | kept: a quiet swarm has nothing to lose to a mute but its own card, which it also pushes to its other neighbours |
| 5a.12's false drops under loss arithmetic only, SP3 not run (G.27 (t)) | 5a.12 | measured since: SP3c (5% loss, 600 members, 60 min) on dir-emu v27, seeds 1-3: 1, 2 and 1 honest neighbours dropped by the asks a run (`drops.ask_honest`), each refilled | answered by measure: about one a run of a swarm of 600 at 5% loss |
| a key in two of our swarms is a contact of one core only (G.27 (v)) | 10.8 | the cache holds one line a key (64 in all, 4 a network) | kept: the other core reaches that device as a known device through the link's session to it (one session a peer) |
| a hint card that leaves the cache keeps its file (G.27 (v)) | 10.8 | `D\hints\` holds a card a key ever hinted (an invitation's 4, the cache's 64), never deleted (10.1: a file leaves by a rename) | kept: a returning key's file is written over; the folder grows by the keys this device was ever told of, about a kilobyte each; the program's data folder housekeeping is the program's |
| the emulator's caches ignore the 4-a-network cap in their draw (G.27 (v)) | 11.3's v18 note | the emulator's draw of a member's cache | kept, named in the emulator |
| an eclipsed member ranks from a smaller store (G.27 (ae), first) | 5c.9 | a held and wanted block's head view is its member core's store, which its neighbours fill (5c.9's reason: the store is exactly what an honest source serves) | kept: an eclipse of the member core needs one network a neighbour (five) and the passive view's 30, and the head still measures every member itself (DIR-I19); the second part (a block no longer held) built in round 523 |
| a member with no STUN answer and no relay is never dialled by a head (G.27 (ak)) | 10.9 | its card names no way in (10.9 (3)) | kept: nothing could reach it; it is dialled the moment a newer card names one |
| a dial that failed for want of the relay waits up to 30 s (G.27 (ak)) | 10.9 | the dial's 30-s retry | kept: a newer card of the key goes to the waiting dial at once (10.9's rule) |
| receivers older than v9.6a drop the way-in card until a SYNC (G.27 (ak)) | 10.9 | mixed versions | kept: the network's minimum version (update-trust-spec 5b, link-security-spec 9c) retires such receivers |
| a liar's dropped-and-regained field gives it two cards a 10 s (G.27 (ak)) | 10.9 | S-04's one card a 10 s, widened for a card that adds field 11 or 17 the held one lacked | kept: two cards a 10 s is the bound, each costing the liar its proof's day |
| a 20-s line for a start's death at its holder's first delivery (G.27 (bp)) | 5a.15 (2b) | weighed on the hour's figures: about 60 s sooner for one case a restart, for about 1,000 more answers a start, half of them wasted | not taken: the 30-s line stays; the case heals at the record's next delivery (a SYNC's 60 s), and the answers it would add are half wasted |
| (round 536) the region step is not modelled by dir-emu (B.48 (d)) | 5.1b | the step lives in mt-node.cpp (its lookups of the next region's meet points, its Qs, its cards beside the core's); dir-emu's world is one region's swarms and heads, its DHT a model of one region's meet points | kept: the step's every state is the real process's (tools\mt-link\test\test_region.py, real nodes and a fake DHT), and moving it into dir-proto.h would change no wire byte; the emulator gains it only with a model of several regions' DHTs, named for the night the regions are simulated |
| (round 536) the regions' own swarms and the step's points on the IPv6 DHT (B.48 (c)) | 5.1b | the step looks only on the IPv4 DHT, as the core's meet points do (B.44: meet points on the IPv6 DHT not built) | joined to B.44's IPv6 meet points: one design round for both (the same points, the same lookups, BEP 32's DHT), not two |
| (round 536) a private device that wants no block and holds no hint card finds no go-between (B.52 (j), its first gap) | 10.13 | its candidates were named: an invitation at the program's first run, or an observer core | decided: the invitation. Its cards are taken by `dir invite` (10.3) as hints whatever the device holds (built), so a go-between is found from the first invitation's members; an observer core would make a private device observe a block it does not want, which its owner did not ask for. The program's half (the invitation read at the first run, program-spec's): named for the program session; until it, such a device makes its own records (10.13's as built) |
| (round 536) a directory record of a key's age before A9 is turned on (G.20 (a)) | the audit's finding 21 | the record exists since round 522: D\weights holds each key's UTC days seen (mt-weights.h Weights::spans, 3a.3's record of age, DIR-I73), kept across runs | decided: A9 reads that record, never a vouched age (a key's age vouched by others is the liars' to grow). Its export (a file the block layer reads, KEYHEX and the first and last day seen, written once a minute) and A9's reading of it: one round of this lane and one of the block lane's, named; A9 stays off until both |
| (round 702) the 50% and 80% hostile lines (round 651 counted SP1's at mute and old-cards and SW1's at liar-suspect as misses) | 11.2, run_dir.py's frame | "the pass rules hold at 20%; 50% and 80% are run to report what broke": run_dir prints them REPORT, held or broke; round 702's F plan ran every hostile line round 651 had not (39 on dir-emu v34, seed 1) | kept: 20% is the design's line (DIR-I30's caps and the swarm's rules are sized for it); what broke at 50% and 80% is said in the findings, line by line, never counted as a miss |
| (round 702) SP1 among a majority of mutes (50% and 80%: reached_all 0 of 100) | 5b's DIR-I17 ("every honest member connected to its issuer through honest members") | dir-emu v35's reported set (round 702, E3, 50% mute, seed 1, round 651's trace): reached_connected 100 of 100; the members missing a card are exactly those with no honest path to its issuer over the active views (missing p50 2 = cut_off p50 2; one card whose issuer was itself cut off missed 318) | kept: DIR-I17 holds as written; an honest member whose five active neighbours are mutes is reached again only as 5a.9-5a.12 replace them (a neighbour quiet a minute dropped after three unanswered GRAFTs 10 s apart, a deaf minute asks outside); the case's rule counts every honest member, so at 50% and 80% it reports the cut-off members, not lost cards. **(round 710)** The other lines (round 702's E4-E6, dir-emu v35, seed 1): 80% mute, cut_off p50 26, reached_connected 97 of 100; 50% old-cards, reached_connected 98, missing p50 2 = cut_off p50 2; 80% old-cards, reached_connected 100, missing p50 15 = cut_off p50 15 (an old-cards member is cut from the honest paths as a mute is). The few connected members missing a card at its 5-s check (one or two a card, in 3 and 2 cards of 100, at 80% mute and 50% old-cards) are DIR-I17's 5-s bound over long honest paths (a lazy push costs a hop about three trips, IHAVE, GRAFT, the card): reported, not traced card by card; 10% mute (the rule's line) 100 of 100, to_last p95 2.4 s |
| (round 702) SW5: a death held at some honest members only (X's five neighbours lie and are mute) | 5a's self-check (one member a minute, by BLAKE2b of the key and the minute, outside the active view) | dir-emu v35, seed 1, 20 trials: X DEAD somewhere in 7; at the 60-s period back at every honest member within 62 s in 2 of 7, p50 102 s, max 161 s; at a 30-s period (`--selfcheck-s 30`) 6 of 7, p50 21.5 s, max 83 s: the self-check meets a holder only by chance, and the first one after the attack may come before any death | decided (decision 246; its code owed, the next round of this lane's list): the self-check every 30 s (its cost: one SELFQ and SELFA and at most one short contact a member a 30 s, about 0.6% of DIR-I2's 12,500 B/s), and a self-check that finds the node SUSPECT or DEAD is repeated 10 s later to another member, until one answers ALIVE (a death held at some members only is met again within seconds, not a period); SW5's rule kept (62 s) as the mend's target, SW1-SW7 rerun at one seed with it. **(round 710)** Built (round 707: 5a.20, mt-node v9.7p, dir-emu v37); SW5 at seed 1, 20 trials (round 707's G1): X DEAD somewhere in 2, back in time in 1, the other after 117 s; with round 702's E2 (30 s, no streak) 7 of 9 in time: not closed. The self-check still meets a holder of the false DEAD only by chance (X's own neighbours are the liars and mutes, so neither the accusation nor the holders reach X; the streak acts only after a hit). The design it points to, owed, one round, spec first: **a holder tries its DEAD again** (each member contacts one member it holds DEAD, not LEFT, at a fixed period, as HashiCorp Serf's reconnect to failed members; a member that answers learns it is held DEAD and refutes to the holder, whose flood carries it), which also answers P44's (be). **(round 711)** Designed: 5a.22 (its code owed: mt-node v9.7r, dir-emu v39) **(round 717)** Closed: 5a.22 built (round 712, mt-node v9.7r and dir-emu v39b after its mend: a try never before an entry's first age) and its rule 2's answer (round 714, v9.7s and dir-emu v40: a subject answers a holder's try of a record it has seen; round 712's code dropped such a record at its seen check, so v39b's tries left 3 of 9 deaths late, the latest 155 s); SW5 with 20 trials PASS at seeds 1-3 (2 deaths somewhere at each, the latest back at 26.5, 51.5 and 9 s), with the tries off v38b's figures (5 deaths, the latest 169.5 s). It passes with the self-check every 60 s too (round 715), but the period stays 30 s: D-06 was not better at every seed |
| (round 702) SW1: DIR-I2 broken by 20% liars (51.7 kB/s sent a member on dir-emu v34, the busiest 54.8; no false DEAD at all) | 5a's accusations and refutations, flooded (G.34 (m), traced in round 372: about 34 kB/s the accusations and the refutations each draws, about 14 more their EVENTS headers) | the DEAD rules hold (false_dead 0, longest 0 s); the bytes are the protocol's | designed (round 708): 5a.21, a liar flagged by three subjects voided everywhere and a subject raising nothing for an accusation nobody took (modelled: about 6 kB/s a member in SW1's world); built in mt-node v9.7q and dir-emu v38, closed when SW1 at seed 1 holds DIR-I2 there **(round 717)** SW1 on v40 (dir-emu v38b with round 708's mend, then v40 with 5a.22 and its answer), seed 1: DIR-I2 held (v38b 5,524 B/s sent a member, the busiest 6,804; v40 5,791 and 7,312: G.34 (m) answered) but the DEAD rules broken where v34 kept them: v38b 13 false-DEAD episodes an hour, the longest 608 s; v40 41 an hour, the longest 46 s (the rule: 5 an hour, none over 30 s). The cause, read from the counts: 5a.21 (2)'s subject is silent at its voided accuser's own copy, and an honest member that took the accusation before the void reached it holds the subject SUSPECT, then DEAD, until a copy forwarded to the subject or (v40) the holder's try at 20 s brings the subject's ALIVE back (v40: 664 tries, 552 answered): the tries make each death short, not rare. Not closed: the design it points to, owed, spec first: a member that takes an accusation it did not make sends that record to its subject at once (5a.22's try on SUSPECT, within the same per-member cap), so the subject's answer comes back inside the suspicion time and no DEAD follows; its cost in a real crash wave (D-06) to be weighed against the cap. At 50% (round 708's H13, v38b) REPORT: 10,831 B/s, 106 episodes an hour **(round 718)** Designed: 5a.23, the suspicion's try (a member that took another's accusation of a key it holds no ticket of sends the record to its subject 3 s +- 25% later, once a suspicion, inside 5a.22's cap, its tries first; the subject refuting a stale node's copy of a voided accuser's record sends it the void's proof); its crash-wave cost bounded at half the cap and counted by dir-emu v41 in D-06 and SW6; its code: mt-node v9.7t, dir-emu v41 |
| (round 702) D-06 short of its 99% by a few head-minutes (303 of 310 at seed 1; 303, 307 and 302 at seeds 1-3 on v34) | G.27 (ba), (bq): a head's first minutes with a just-drawn source, a crashed member still in a source's TOP | the range of v23-v24 (round 542): not the renewal fault's; the attribution of SS3's false removals (G.34 (c): a replaced source's lists dropped before the new source answers, 5c.4 (1)) is the same mechanism | not closed: one design question with G.34 (c) (keep a replaced source's list until the new source's first TOP of that salt, judged against 5c.4 (1)'s stale members), owed **(round 717)** Read again over seeds 1-3 (rounds 713-715): v34 303, 307, 302; v37 295, 297, 262; v39b 295, 300, 302; v40 306, 296, 300; v40 with the self-check every 60 s 287, 297, 306. A change that touches neither heads nor sources moves one seed's count by up to 20 head-minutes (G.27 (bm)): a version is judged on the three seeds' mean (v34 304.0, v40 300.7), never on one seed; none reaches 307 at every seed. Not closed: the design question above stands |
| (round 710) P44: each half's view wrong during the split and after the join (dir-emu v37, seed 1: split 12 of 100 right, joined 0 of 50; v34-v35: 6 and 12) | G.27 (bc)-(be): a head's first split check 30 s after the cut, when it first replaces a source across it; a member whose neighbours all sit across the cut accused by nobody on this side; the halves' cards not back within the minutes checked | round 707's G0 (round 706's view_why): of 88 wrong split checks, 88 lack demanded members of the head's own side in its view (absent p50 2, max 19), 10 hold some unranked, 3 still rank a member of its side gone 5 s; of 50 wrong joined checks, 50 lack members (p50 4, max 13); the other side still ranked p50 1 (max 9) and held ALIVE by a member of a side p50 8 (max 190; 54 on v35 before 5a.20's self-check every 30 s) | not closed: three design questions, each spec first: (bc) when a head may judge a cut (a source silent 30 s is replaced; the first check comes at that instant), (bd) how a member nobody on this side can probe leaves this side's stores, (be) how the halves' records meet (the holder's retry of SW5's row: designed in round 711 as 5a.22, its code owed); the joined 0 of 50 against v34's 12 is one seed on a changed world, named, not judged a regression **(round 717)** Read further (view_why's classes, rounds 713-714: each absent member by what the head's own sources hold): on dir-emu v39c the joined checks lacked the other side's members that the head's sources held ALIVE (231 of 237 absences); on v40, with 5a.22's tries and their answers, none of the other side is absent after the heal, and all 237 absences are the head's own side's members that one of its sources holds ALIVE with their card (none whose card outlived its life): (be) is answered for the swarm's records, and the joined failure now lies between a source and the head (the source's TOP lists or the head's fetch). v40, seed 1: split 18 of 100 (v39b 27), joined 0 of 50. Not closed: (bc), (bd) and that source-to-head gap, each a design round, spec first (the last to start by tracing one absent member through its source's TOP and the head's fetch) **(round 719)** The v40 reading above withdrawn in part: round 714's read had left the other-side count inside a comment (dir-emu v40 and v41 never counted it). Traced at the head (dir-emu v41b, seed 1, 5a.23 off: v40's trace f5b01613): of the 237 joined absences 236 are the other side's, 231 listed to the head by one of its sources now, 232 kept apart by the head's store, and its member table holds 7 of them DEAD or LEFT, 225 not at all (the DEAD records forgotten 600 s on, the store's mark of the kept card not). Designed in round 722 as 5c.14: a key new to an observer's TOPs goes first as its kept ALIVE, and an ALIVE above the incarnation a card was kept apart for ends the apart-keeping, the record held or forgotten. **(round 725)** Built in round 722 (mt-node v9.7u, dir-emu v42): joined 29, 42 and 40 of 50 at seeds 1-3 (was 0), the cards kept apart down to 13, 8 and 9 member-checks, the head holding ALIVE 24 of the 28, 8 of the 8 and 10 of the 13 absent members.Read from the code by the selftest tests owed 263 asked for: an ALIVE not above the kept incarnation takes the key ALIVE with its card apart, and the raise after it, ALIVE to ALIVE, told the store nothing; 5c.14 (4b) tells the store of a raise too (mt-node v9.7v, dir-emu v43). Left: seed 1's joined checks that rank a member gone 5 s, and (bc), (bd), each a design round. **(round 811)** On dir-emu v45 (5a.24) no after check ranks a member gone at seeds 1-3 (round 809); split right 3, 9 and 7, joined right 40, 35 and 37, every miss a member demanded and absent. Node 198 (rounds 728, 801) gave the design 5a.25: a member alone JOINs the members that reached it, its passive view and its fresh cards once its contacts are spent, and its goodbye goes to every session up (DIR-I100, DIR-I101; mt-node v9.8c, dir-emu v47); (bc) and (3) of 5a.25 left. |
