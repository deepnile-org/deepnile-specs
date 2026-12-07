# Latency budgets, the ring, and observability: specification (draft 1, 14 Nov 2026; the review's H4 and M2)

## ملخص بالعربي
- **ميزانية السرعة:**
  - لازم يبقى مكتوب كل مرحلة من السؤال للإجابة مسموحلها بكام: من لحظة ما المستخدم يدوس لحد أول كلمة، وبين كل كلمة والتانية.
  - وأي سلسلة تتخطى الميزانية متتاخدش.
  - النهارده الرأس بيكلّم كل حتة لوحدها (شكل النجمة)، ودي رحلة رايحة جاية لكل حتة.
  - **الحلقة** (كل عضو يسلّم للي بعده على طول) بتشيل الرحلات دي، وده تصميمها.
  - السؤال الطويل (4000 كلمة) بيبقى 150 ميجا من نت الرأس، يعني دقيقتين على خط 10 ميجا. عشان كده:
    - السؤال الطويل يتبعت حتت ورا بعض،
    - والرأس يختار الأعضاء اللي النت عندهم أقوى،
    - و8 بت للأرقام (قرارك D5: بقياس محترم).
- **المراقبة من غير سيرفر مركزي:**
  - كل جهاز بيسجّل أرقامه هو: زمن الخطوة، والاستبدالات، والطوارئ، والاختلافات بين الأعضاء.
  - والشبكة بتجمّع المتوسطات من الأجهزة بطريقة "النميمة" (كل جهاز يقول للي جنبه)، من غير ما حد يشوف بيانات حد.
  - وده اللي التوزيع على مراحل (مستند التحديثات) بيعتمد عليه.

## Part A. Latency budgets (H4)
### A1. The budgets (a 122B chain of 3-4 blocks in one region; to be confirmed by measurement)
| Stage | Budget |
|---|---|
| A press to the request leaving the head (tokenize, the head's layers) | 150 ms |
| Finding the chain (cached cards; the directory only when the cache is stale) | 100 ms (2 s when stale) |
| The prompt through the chain (2,000 tokens) | 1.5 s on 50 Mbit/s uplinks |
| The first word | ≤ 2 s for 500 tokens of prompt; ≤ 5 s for 2,000 |
| Between words (the star, today) | 4 trips + compute: ≤ 250 ms in a region |
| Between words (the ring) | 1 trip around + compute: ≤ 150 ms |
| A takeover (I4) | ≤ 3 × the median step |

- **The rule** (reworded 18 Nov by plan 04's round 04.6, before its code: the review's m6 (a), decision 106 (1); chain-spec 8
  and 19.2 make it exact): a budget ranks chains and never refuses the best one; a hop over 40 ms sends the head to the next
  region's cards first. The time between words is the predicted step / the words a step (measured; 1 before a measure). The
  budget of a choice is MT_BLOCK_BUDGET_MS, else 150 ms with the ring on and 250 ms in the star (one budget for every chain of
  a choice); a chain within the budget x 1.1 is preferred over every chain outside it; with none within, the best runs and the
  head says `NO CHAIN within the budget: best X ms between words (SLOW)`. No upper limit: a "not available" line waits for the
  first measure on real devices (MT_BLOCK_UNAVAILABLE_MS, unset). *(The 14 Nov text, kept for its why: a chain whose measured
  trips, plus the members' compute, exceed the between-words budget is not chosen. A hop over 40 ms makes the head say "no
  chain here" for that region and look in the next.)*

### A2. The ring (the block layer's later spec)
- **Members hand their rows to the next member directly.** The last returns to the head. One trip around the chain per step, instead of a trip per block.
- **What it needs:**
  - each member knows its next (from the head's chain message);
  - the link between members (a session per pair, made at the chain's start; v7 keys);
  - the takeover rules (I4, I8) per hop instead of per block: the member before a lost one re-sends to the follower of the lost one.
- **Its spec comes before its code,** as the block layer's did: states, messages, every failure (a hop lost mid-step, a follower behind), invariants, the suite.

### A3. Prompt bytes
- A prompt of 4,000 tokens is 24 MB per block input on the 122B (bf16 would halve it, 8-bit quarter it).
- **The measures, in order:**
  1. pipelined prompt pieces (the 512-row messages already flow without waiting);
  2. choose the chain by uplink for long prompts;
  3. 8-bit rows on the wire, after the founder's rigorous test (decision D5: a small difference means speed wins).

## Part B. Observability without a central server (M2)
### B1. Each device
- **A flight recorder:** the last 24 h of its events, bounded to 20 MB. It holds steps, takeovers, emergencies, mismatches, drops, link events and crashes.
- **It stays on the device.** It is shared only by its owner's choice, for a bug report.
- **A head keeps, per release and per block:** the step p50 and p99, the takeovers per 1,000 steps, emergencies, mismatches, and the first-word time.

### B2. The network's view
- **Gossip aggregation (push-sum, Kempe, Dobra and Gehrke 2003):** every device keeps pairs of sums for each counter, and halves and swaps them with random peers. Every device converges to the network's means within minutes. Nobody sees another's raw figures.
- **The weights:** by identity age (the directory's weight). New identities cannot swing the means.
- **What the staged rollout reads** (update-trust U-R5): for each release, crashes per device-hour, failed answers per 1,000, mismatches per 1,000, and the step p99 against N-1's.
- **The coverage map:** from the swarms' cards (the directory). Which blocks are short where.

### B3. About users
- **Nothing about users is gathered by default.**
- Anything ever needed about use (how many questions, which languages) goes only through Prio-style aggregation. That means two non-colluding aggregators and no single party seeing any user's data. It is a special role, and the founder's decision.

### B4. Formats and frames (plan 05's round 05.8; specified 17 Nov, not yet built)
- **A correction first (frank):** push-sum
  as written (B2) sends a device's own sums in its first exchange, so a neighbour reads its raw figures, against O-I2.
  The fix: additive masking before the first exchange (the pairwise masks of Bonawitz et al., 2017, without their
  dropout recovery: a device that leaves mid-hour costs that hour's mean its share, named).
- **B1, the flight recorder:** the runner captures each server's output through a pipe into
  `<dir>\flight\<name>-YYYYMMDDHH.log` (UTC hour), keeps 24 files a server and 20 MB in all (the oldest file dropped
  first); its own log (runner-spec 7) likewise. It never leaves the device; a bug report is the owner's act (the
  program zips the folder when he asks: the program's).
- **B1, a head's counters:** NEW `MT_BLOCK_COUNTERS=<path>`: at each conversation's end the head merges into a JSON
  file `{"<version>|<block id>": {"conv": n, "steps": n, "step_hist": [16 counts], "first_word_hist": [16 counts],
  "takeovers": n, "emergencies": n, "mismatches": n, "failed": n}}`; the histograms' buckets are log-spaced from 1 ms
  (bucket i holds [2^i, 2^(i+1)) ms; the last one everything above 32 s), so p50 and p99 come from summed buckets.
  The runner adds `crashes` and `hours` per server and version (an exit other than its stop, and its running time).
- **B2, the network's means** (mt-node, per swarm, over its HyParView active view of plan 03.6): an hour is an epoch.
  At its start each device puts, per release and counter, `(s, w) = (value x a, a)`, a = its identity weight
  (min(1, age in days / 30): 03.3's, so new identities cannot swing the means); it then draws three masks r1, r2, r3
  (normal, standard deviation 10^6 x |value| + 1), sends `(r_j, 0)` to three random neighbours and keeps
  `(s - r1 - r2 - r3, w)`: the sums are unchanged, no single frame shows the value. Then every 10 s it halves its pairs
  and sends half to one random neighbour (push-sum, Kempe, Dobra and Gehrke 2003); the estimate is s / w.
- **The frame** (03's sealed datagram header; type 0x40, free in 03's table): `AGG | epoch (u32, unix hour) | n (u8 <=
  14) | n x (counter (u16) | release (u32: the release's sequence, 05.9) | s (f64) | w (f64))`, 2 + 4 + 8 + 8 = 22 bytes
  an item. Counters: 1 crashes a device-hour, 2 failed answers a 1,000, 3 mismatches a 1,000, 4-19 the step histogram's
  buckets, 20 the device count (value 1).
- **B3:** nothing about users, unchanged; a Prio-style role stays the founder's decision (not planned).
- **INV-4, the lab's page:** NEW: tools\obs\lab_status.py reads this PC's counters, models.status, advice.json, the
  runner's log and each lab node's `--status-tcp` answer, and writes one static HTML file where it is told (no server;
  the founder opens it); the Mac's figures only through its node's status port (nothing pasted on the Mac).
- **Failure cases:** a pipe that fills (the runner reads it on its own thread: a server never blocks on its output); a
  disk under 2 GB free (the recorder stops writing and says so once); a neighbour that never answers (its half lost:
  w lost with s, so the ratio stays right; named); a hostile device that sends a huge s (its weight is its age's, at
  most 1, and |s / w| above 10^9 is dropped); an epoch's frames arriving after the hour (dropped).
- **Invariants:** O-I1, O-I2 (latency-observability-spec); **O-I3** the recorder never holds more than 20 MB a device;
  **O-I4** the mass is kept: the sum of w over the swarm equals the sum of the weights put in, minus the shares of
  devices that left (the selftest's check).

### B4.1 Exactly, as built (18 Nov 2026, plan 05's round 05.8; three corrections to the text above, frank)
- **With the economy's protocol (economy-protocol-spec 7.2; noted in round 588):** a counter for the busy share (b x w, w) with a 5-minute epoch, the load's input.
- **Correction 1, the frame's type:** 0x40 was taken by 03.10's dial-back (DIALBACK_REQ, directory-spec 13.1: 0x40-0x43)
  after B4 was written. AGG is **0x60** (free: 0x01-0x14, 0x20-0x25, 0x30-0x39, 0x40-0x43, 0x50-0x56 are taken).
- **Correction 2, the masks:** masks of 10^6 x |value| make push-sum fragile: a device that leaves (or a frame lost)
  before its masks have mixed takes up to 10^6 values with it, and one hostile mask of that size ruins an epoch for every
  swarm of fewer than 10^6 devices; and no receiver can check a masked pair's size. **Decided 18 Nov (delegated):** a mask
  is normal with standard deviation 3 x vscale, clipped to +-10 x vscale, where vscale is the counter's typical size (2
  crashes a device-hour, 50 a 1,000, 0.5 for a fraction or the device count; vmax, the largest honest value, stays the
  check of a value). A neighbour then sees a device's value under noise of about 5 x vscale divided by its weight (three
  masks): O-I2 holds as a measure (R3c below), and a hostile mask moves a swarm's sum by at most 10 x vscale. Scaling
  the masks to vmax instead (60 crashes for values near 1) would slow the convergence for no privacy (written first, changed
  while building it). A loss before mixing still costs the epoch's mean that loss; an estimate outside [0, vmax] says it
  (the epoch is marked `spoiled` for that counter, not used); an error inside the range is the named limit (R3f).
- **Correction 3, the weight:** a device puts its own weight a in its own pair, and a mixed pair cannot be checked, so a
  hostile device claims a = 1. The weight therefore keeps honest new devices from moving the means, not hostile ones;
  what bounds a newcomers' army is the swarm's view (DIR-I30: one young key a network in an active view), so each device
  hears few of them. Named, not solved: push-sum is not Byzantine-robust; each hostile device moves a swarm's mean by at
  most (1 + 3 x 10) x vmax / N (its own pair at the top and three masks).
- **The counters, their vmax and their values a device-hour** (from `D\agg.in`, below): 1 crashes a device-hour (vmax 60);
  2 failed answers a 1,000 answers (1,000); 3 mismatches a 1,000 steps (1,000); 4-19 the step histogram's buckets as
  fractions of the hour's steps, bucket i = [2^i, 2^(i+1)) ms, the last everything above 32 s (1); 20 the device count
  (value 1, vmax 1). The release: a u32, MAJOR x 1,000,000 + MINOR x 1,000 + PATCH of the release the device runs (05.9's
  version; no lookup).
- **The epoch:** floor(unix seconds / 3,600) (`MTD_TEST_AGG_EPOCH_S`, a test switch, shortens it). At its start a device
  reads `D\agg.in` (lines `RELEASE COUNTER VALUE`, written by the runner every minute; a value outside [0, vmax] or a
  counter outside 1-20: the line skipped and counted), puts `(value x a, a)` with a = max(0.01, min(1, its device key's
  age in days / 30)) (the key file's time), and 20 s into the epoch (clocks a few seconds apart still agree on it) sends
  three masks `(r, 0)` per item, each to a random active neighbour, keeping `(s - sum r, w)`; with no active neighbour it
  keeps its own values out of that epoch (privacy first). From 30 s on, every 10 s (+-1 s of jitter), it halves every pair
  and sends the half to one random active neighbour. The estimate is s / w. A swarm joined in the middle of an epoch puts
  nothing of its own until the next one (its masks would come after the others' 90 s); it passes the others' halves.
- **The frame** (the directory's datagram, user 1): `0x60 | swarm id (8) | epoch (u32 LE) | n (u8, 1..14) | n x (counter
  (u16 LE) | release (u32 LE) | s (f64 LE) | w (f64 LE))`: 22 bytes an item, 322 at most.
- **What a receiver takes:** only from a key of that swarm's active view (`not_nbr`); only the current epoch, the next one's
  kept until it begins here (64 frames at most: `early`), any other dropped (`late`); a mask (w = 0) only in the epoch's
  first 90 s, |s| <= 10 x vscale, at most 3 from one sender a counter and release an epoch; a pair (w > 0) only with
  w <= 8 and |s| <= w x vmax + 40 x vscale; at most 8 frames a second from one sender (a half of many items takes several
  frames; more: dropped, `rate`). Anything else is dropped and counted (`bad`), never an error to the sender.
- **What it says:** `D\means.json` every minute and at an epoch's end: `{"epoch": E, "t": unix, "swarms": {"<model 8
  hex>-<first>-<last>": {"now": [[release, counter, estimate, w], ...], "last": {"epoch": E - 1, "items": [[release, counter,
  estimate, w, spoiled 0|1], ...]}}}}`; `dir status` gains a DIRAGG line (items, frames in and out, dropped by why). The
  rollout (05.10's `dn_release.py advance`) reads `last` (a finished epoch), never `now`.
- **The flight recorder (B1), in the runner:** a server whose entry has `"flight": true` and the config's `"flight":
  {"dir": D}` has its output read through a pipe by a thread of its own (a server never blocks on it) into
  `D\<name>-YYYYMMDDHH.log` (the UTC hour); at most 24 files a server and 20 MB in all (O-I3), the oldest file removed
  first (the recorder's own files only: `<name>-<10 digits>.log` in its own folder); under 2 GB free on that disk it stops
  writing and says so once. The runner's own log goes there too as `runner-YYYYMMDDHH.log`. `out` keeps working beside it.
  `MT_RUN_TEST_HOUR_S` (a test switch, named) makes an hour that many seconds. The runner also counts, a server and
  release, its crashes (an exit not asked by the runner) and its running hours, and writes `D\agg.in` every minute from
  them and from mt-block's counters file (`MT_BLOCK_COUNTERS`, the config's `"counters"` path, when it exists).
- **The lab's page (INV-4):** tools\obs\lab_status.py reads what it is given (`--dir` of the lab node: models.status,
  advice.json, means.json; `--counters`; `--runner-log`; `--status 127.0.0.1:PORT`, repeatable, each lab node's
  `--status-tcp`) and writes one static HTML file (`--out`); no server; every public IPv4 address it shows is masked
  (x.x.x.x); it refuses any path under downloads\.
- **Failure cases (added):** a device that leaves before its masks mixed (the epoch's mean spoiled for that counter,
  said by `spoiled`); a frame lost before mixing (the same); agg.in missing (the device sends nothing of its own and
  still passes others' halves: the network's mean is its devices' with figures); a clock far off (its epoch differs: its
  frames are dropped as `late` by the others: it costs only its own share).
- **Tests (written, gathered for the end):** mt-node's selftest AG (mt-agg.h's: 50 devices in memory, the mass kept to
  10^-9 (O-I4), every estimate within 1 % after 40 rounds, a hostile mask and a hostile pair refused); NEW
  tools\obs\agg-sim.cpp (`--selftest`, and the cases test_agg.py drives); NEW tools\obs\test_agg.py: R3a 1,000 devices,
  every estimate within 1 % of the weighted mean after 50 rounds (40 until round 313: the masks' noise is still mixing
  out there, the worst of 1,000 devices 0.14-1.08 % over 13 seeds; 45 rounds 0.065 %, 50 rounds 0.005 % on the worst seed;
  the rollout reads an epoch's end, about 350 rounds); R3b one release's crash value doubled at minute 0:
  every device's estimate shows at least 1.8 times the old mean within 30 simulated minutes (O-I1); R3c O-I2 as a
  measure: the correlation between the devices' values and what their first halves show is under 0.2 (1.0 unmasked);
  R3d the mass kept to 10^-9; R3e 10 % of devices gone after mixing (round 20): every estimate within 5 %; R3f 10 % gone
  before mixing (round 0), ten seeds: how many runs had an estimate more than 5 % off is said (the named limit), not
  hidden. NEW cases R1a and R1b in tools\run\test_run.py (the recorder: 24 files a server kept with an hour of 2 s; never
  above 20 MB with an hour of 10 s and 1 MB a second; the oldest removed; the runner's own log there too).

### B4.2 As built (18 Nov 2026: plan 05.8; its runs gathered for the end)
- **NEW tools\obs\mt-agg.h** (the plan's tools\mt-dir place was another helper's on 18 Nov): `agg::PushSum` (the epoch,
  the masks, the halves, the receiver's bounds and windows, the finished epoch's `last` with `spoiled`), `agg::sim` (an
  in-memory network a tick a second), its selftest AG. **NEW tools\obs\agg-sim.cpp** and **build-agg-sim.ps1**
  (tools\obs\out\agg-sim.exe: `--selftest` ok: 50 devices, 40 rounds, the largest error 1.8e-4, the mass to 6e-16).
- **mt-node v9.5m** (tools\mt-link\patches\v95m-agg.py; tools\mt-link\out\mt-node-v95m.exe, its selftest ok with the NEW AG
  line): one push-sum a held block's swarm over its active view, the frame 0x60 routed by its swarm id, D\agg.in in,
  D\means.json out, `dir status`'s DIRAGG, MTD_TEST_AGG_EPOCH_S.
- **tools\run\dn_run.py:** class Flight (the recorder: `"flight": {"dir"}`, a pipe and a thread a server, the runner's own
  log, the bounds, the 2 GB floor), class Means (D\agg.in every minute from the crashes and mt-block's counters file),
  MT_RUN_TEST_HOUR_S; runner-spec 12. **tools\run\dummy_server.py:** mode `print B`. **test_run.py:** R1a, R1b.
- **NEW tools\obs\test_agg.py** (R3a-R3f) and **tools\obs\lab_status.py** (INV-4's page: models, advice, means, a head's
  counters with p50 and p99 from the buckets, each lab node's status port, the runner's last lines; public addresses
  masked; nothing under downloads\ read or written).
- **Owed by mt-block** (the block helper's): `MT_BLOCK_COUNTERS` (B1: merged at each conversation's end, the 16-bucket
  histograms, takeovers, emergencies, mismatches, failed) and the suite's R2.
- **Named, not built:** a device that only asks (no held block) takes no part (its head's counters wait for a heads'
  channel); dropout recovery for the masks (R3f measures the cost); a mask is not acknowledged (a lost mask spoils that
  counter's epoch); the weight is a device's own claim (Correction 3). (05.10's `dn_release.py advance` reads D\means.json's `last` since
  18 Nov: update-trust-spec 4c "Advancing, exactly".)
  The rollout's inputs by counter number: 1 (crashes a device-hour), 2 (failed a 1,000), 3 (mismatches a 1,000), 4-19 (the
  step p99 from the summed buckets), 20 (the devices that took part).

### B4.4 A small active view: no single neighbour gets every mask (mt-node v9.5o; the audit of 19 Nov 2026, finding 18; specified 19 Nov before its code)
- **The gap.** B4.1 sends each of a device's three masks of an item to a random active neighbour and its first half to
  a random one; only "no neighbour" was guarded. With one neighbour, that neighbour got all three masks and the half,
  and recovered the value exactly (masks + 2 x half); with two, one of them got everything by chance (1 in 16 an item).
  In a swarm of two the counters leaked, against O-I2.
- **The rule.** (1) A device puts its own values into an epoch only when, at its masking time (20 s in), its swarm's
  active view holds **at least two** neighbours; with fewer it keeps its own values out of that epoch (privacy first,
  as B4.1 already did with none), counted (`held_back`), and still passes the others' halves. Its own pair is taken out
  exactly (what it put at the epoch's start), so masks and halves others sent it before stay in its sums (O-I4: the
  mass kept). (2) The three masks of an item go to **at least two different** neighbours (drawn at random; when all
  three drew one neighbour, the third goes to another, drawn among the rest). So every neighbour lacks at least one mask
  of every item, whichever neighbour the first half goes to, and whichever leaves the view meanwhile. (3) A pair whose
  weight is 0 (masks only, no half with weight yet) is not halved nor sent: a half of weight 0 would be taken as a mask by
  its receiver (B4.1's rule), counted against the sender's three, and refused after 90 s (mass lost); it waits in the
  sums until a weighted half of that item arrives.
- **Named:** the masks protect a device from any one neighbour, not from all of its neighbours pooling what they got
  (Bonawitz et al.'s threshold scheme is not built): in a swarm of three in a line, the middle device's two neighbours
  together recover its values. A swarm of two adds nothing of its own to the means (both devices hold back); the
  network's figure is the median across swarms (update-trust-spec 4c), so such swarms count only through the others.
- **Failure cases:**

  | Case | Seen | Done |
  |---|---|---|
  | a device with one active neighbour at 20 s | the view | its own values kept out of the epoch, counted; it passes the others' halves |
  | its neighbour had already sent it masks | (before 20 s) | kept in its sums; its own pair alone taken out |
  | three masks of an item drawn to one neighbour | the draw | the third to another neighbour |
  | the view shrinks to one after the masks went | (the half's time) | that neighbour holds at most two of three masks: nothing recovered |
  | an item a device holds masks of but no weight | w = 0 | not halved, not sent, until a weighted half of it arrives |

- **Invariant O-I2b:** no single neighbour ever holds all three masks of a device's item together with a half of its
  own pair, nor anything of the own pair of a device whose view held fewer than two neighbours at its masking time.
- **Tests (written 19 Nov):** mt-node's selftest AS (agg::small_selftest, also run by agg::selftest, so agg-sim
  `--selftest` and test_agg.py's first check run it: one neighbour: nothing of the device's value sent, a neighbour's
  mask received before kept; two neighbours: each gets one or two of the three masks of every item over 200 draws, never
  three, and a half of weight 0 never sent; three devices in a line: the two ends hold back, the middle one's estimate
  and its neighbours' are its own value, the mass kept, and neither neighbour alone recovers the middle one's value).
  **R3g (written 19 Nov 04:01, not run):** test_agg.py on `agg-sim --measure`, three runs of 1,000 devices (seeds 21 and
  22 at `--deg 1`, about a third of the devices with one neighbour; seed 23 at `--deg 2`): no device's item has its three
  masks all at the neighbour its first weighted half went to (`exposed` 0), every device's masks of an item reach two
  neighbours at least (`min_split` >= 2), and the devices that held back are those whose view held fewer than two
  (`held_back` = `small_view`, above 0 at `--deg 1`). The mass and the error are said, not checked (a device that holds
  back takes its own weight out: (1)). Named: the measure looks at the first weighted half only (later halves mix other
  devices' mass), and it counts structure, not a recovered figure.
- **As built (v9.5o; tools\mt-link\patches\v95o-aggsmall.py):** mt-agg.h's `PushSum` keeps its own pair (`mine_`),
  holds back under two neighbours (`held_back` in `Stats`), spreads the masks over two neighbours at least, skips pairs of
  weight 0 at a push; `small_selftest`; mt-node's AS line; `dir status`'s DIRAGG gains `held_back=`. R3g's half (19 Nov):
  mt-agg.h's `SimConf::on_deliver` (every frame the in-memory network delivers) and `SimOut`'s `held_back` and
  `small_view`; agg-sim.cpp's `--measure` (its last line `{"measure": 1, "exposed", "min_split", "masked", "held_back",
  "small_view", "max_rel_err", "mass_err_w"}`); tools\obs\out\agg-sim-r3g.exe (its --selftest ok at the build).

### B4.3 A head's counters, exactly (mt-block's half of B1; plan 05.8; specified 19 Nov 2026 before its code)
- **The switch:** NEW `MT_BLOCK_COUNTERS=<path>`; unset: nothing is counted or written.
- **When:** once a conversation (one head process: the lab's and the program's head run one), at its end (after every member's
  goodbye, before the out file's last lines); a head that ends before its first step (a refusal at the start: I16's, 23.2's) merges
  nothing (named).
- **The key:** `"<MT_BLOCK_VERSION>|<block 1's identity, 32 hex>"` (the release as its version string says it; a chain's head
  is keyed by its first member block, named: its other blocks' members are other devices').
- **The fields** (B1's, made exact): `conv` 1 a conversation; `steps` the steps counted in step_hist; `step_hist` the 16 buckets of
  every live step's time (a step after the first, not replayed, not a turn's first step; its STEPTIME's ms); `first_word_hist` the
  16 buckets of the time to each answer's first word (step 0's and each turn's step's STEPTIME ms); bucket i = [2^i, 2^(i+1)) ms
  for 1 <= i <= 14, bucket 0 everything under 2 ms, bucket 15 everything from 32,768 ms; `takeovers` the steps whose answer, in
  any block, came from another member than that block's previous step's because that one was lost (its session ended by a fault,
  a deadline, a loss or its own goodbye: not by a release, a park, a pause's let-go or a new session); `emergencies` the steps
  taken in EMERGENCY (any block); `mismatches` the I15 mismatches of every member of every block (their `mism`); `failed` 1 when
  the conversation's head wrote any END line (an answer that stopped short), else 0.
- **The merge** (`counters_merge`, pure): the file is one JSON object of such entries, read whole (at most 1 MB); an entry of the
  same key is added to field by field (the histograms bucket by bucket), every other entry is kept as it was; the result is
  written with its keys in order, one entry a line, to `<path>.tmp` and moved over the file (MoveFileEx with replace on Windows,
  rename elsewhere). A file that does not read (not this format) is kept aside as `<path>.bad` (moved, not deleted) and a new
  one begun, said once in the head's events.
- **The line:** `COUNTERS: merged into %s (%s): %d steps, %d first words, takeovers %d, emergencies %d, mismatches %d, failed %d
  (latency-observability-spec B4.3)`.
- **Failure cases:** two heads ending in the same instant on one device (each reads, adds and moves its file in: one's merge can
  be lost; named, the program runs one head a device at a time); an unwritable folder (said, nothing written); a file of
  another format (kept aside, above).
- **Tests:** the selftest's line `(plan 05.8): the counters (the buckets' edges; a merge into nothing, into its own entry and
  beside another kept; a file of another format refused) ok`; CT1 (the plan's R2, renamed: R2 names a requirement of
  block-layer-spec and others): three conversations of three fake blocks into one file: conv 3, each histogram's sum equal to
  its count (step_hist to steps, first_word_hist to 3); then a run with block 2's lead killed at step 30 and a follower
  (CH3's): takeovers 1 more.
- **As built (19 Nov 2026; mt-block v2.109 (plan 05.8), llama.cpp-mt-r278b\mt-block-r05-8m.exe by experiments\r05-8m-build.ps1,
  tools\mt-block\patches\r05-8m-counters.py and r05-8m-suite.py; selftest ok):** as written. NEW in the code: `CounterAdd`,
  `counters_bucket`, `counters_obj`, `counters_parse_obj`, `counters_merge` (pure); `HMem::lost` (set by gone() for excl 1, 2 and
  4); `Engine::n_emerg`, `n_takeover`, `last_used` (a takeover counted in use()); `HeadShared::n_end` (Engine::ev counts the lines
  whose format begins "END"); run_head's `ct_steps`, `ct_first`, `ct_skip0` (a cut's step 0, chain-spec 23.5, counted in neither)
  and the merge after the BYTES lines (a temporary file moved over the file; a file of another format moved aside to .bad). The
  selftest's line: `(plan 05.8): the counters (the buckets' edges ok; a merge into nothing, into its own entry and beside another
  kept ok; a file of another format refused ok) ok`. run_suite.py's NEW `ct_read`, `ct1_case` (CT1); py_compile and
  lint_names.py clean; written, not run. Decided while writing (delegated): (1) the key is the version and block 1's identity; (2)
  a takeover is a step whose answer came from another member than the block's previous step's because that one's session ended
  by a loss (gone 1, 2 or 4); a promotion, a release, a park or a new session is none; (3) `failed` is 1 a conversation with any
  END line; (4) a turn's first step counts as a first word, a cut's step 0 as neither; (5) the pipeline's resolved steps count as
  steps (their STEPTIME's ms). Not verified: past the selftest (CT1; dn_run.py's Means reading the file is the runner's, R1's).

## Invariants
- **L-I1** (reworded 18 Nov by 04.6, m6 (a)): no chain is chosen whose predicted time between words exceeds its budget by
  more than 10% while one within it exists (chain-spec 19.2's CH-I46). *(Before: no chain is chosen whose measured
  between-words time exceeds its budget by more than 10%.)*
- **L-I2:** the first word of a 500-token prompt is within 2 s in 95% of conversations in a region with enough members (to be measured, as a target).
- **O-I1:** a release whose crash rate doubles is visible in the network's means within 30 minutes.
- **O-I2:** no device's raw figures leave it without its owner's choice.
