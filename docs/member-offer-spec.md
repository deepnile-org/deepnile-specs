# The member's offer: raising and lowering what a device gives (design, draft 1, 14 Nov 2026)

## ملخص بالعربي (فكرة المؤسس، 14 نوفمبر، ومتصاغة)
- **الفكرة:** صاحب الجهاز يقدر من البرنامج يزوّد أو يقلّل اللي جهازه بيديه للشبكة في أي وقت: المساحة، والذاكرة، والكارت، والنت، والساعات.
- **الشرط:** الشبكة تقبل التغيير ده بشروط تخدمها هي فعلاً. وده ميخليش أي محادثة تقع، ومحدش يقدر يضحك على الشبكة ويقول إنه بيدي حاجة هو مش بيديها.
- **3 مستويات لكل جهاز:**
  1. **العرض:** اللي صاحب الجهاز سامح بيه، يعني الحد الأقصى بتاعه.
  2. **المقاس:** اللي البرنامج قاسه وثبت إن الجهاز يقدر يعمله فعلاً دلوقتي.
  3. **الالتزام:** اللي الشبكة بتعتمد عليه. له مدة إنذار قبل ما يقل.
  - الشبكة متعرفش غير المقاس والالتزام، عمرها ما بتصدّق العرض لوحده.
- **التزويد:**
  - بيتقاس الأول.
  - بعدين يعدّي فترة تجربة.
  - بعدين يتحسب.
  - المساحة الفاضية لوحدها ملهاش قيمة لحد ما يتحط فيها جزء من موديل الشبكة محتاجاه.
  - والبرنامج نفسه يقترح على صاحب الجهاز الجزء الأنفع في منطقته، والتنزيل مبيحصلش غير بموافقته.
- **التقليل:**
  - بيحصل بهدوء: الجهاز ميقبلش شغل جديد على طول، والشغل اللي ماشي يتسلّم لجهاز تاني في خلال مدة الإنذار (دقيقتين مثلاً).
  - ولو صاحب الجهاز داس "وقّف دلوقتي"، بيقف فوراً ودايماً. الشبكة بتعامله كجهاز خرج، وبتستبدله في نفس الخطوة.
- **قيود عشان الشبكة تفضل ثابتة:**
  - تغيير الالتزام مش أكتر من مرة كل كام دقيقة.
  - مفيش أولوية على حاجة اتعرضت ومحدش استخدمها.
  - اللي بيقطع التزامه كتير من غير إنذار، الشبكة بتقلل الاعتماد عليه بالتدريج.
- **البرنامج كمستشار لصاحب الجهاز:** بيقوله "بإمكانياتك دي تقدر تشيل كذا، ولو زوّدت 2 جيجا تقدر تشيل كذا وده ناقص في منطقتك". والأجهزة الضعيفة بتاخد أدوار تناسبها (توصيل، دليل، تخزين، مراجعة)، زي ما المؤسس طلب إن حتى جهاز 2 جيجا رام يشارك.
- **مكانها في الخطة:** المرحلة 4، مع تصميم السعة والدليل. فيها أسئلة للمؤسس في القسم 10.
- **أجهزتي وأجهزة أصحابي بس (القسم 18، 26 نوفمبر):** لما العرض يقول `"public": false` الجهاز بيخدم أجهزة صاحبه وأصحابه بس. الغريب اللي يطلب مكان بيترفض بنفس رد الجهاز المليان بالظبط، فمحدش يعرف إن الجهاز خاص. ولو اتقفل وفيه محادثة لغريب شغالة، بيبلّغه إنه ماشي زي التقليل بالظبط، والمحادثة متقعش.
- **سؤال صاحب الجهاز نفسه دايمًا ليه مكان (القسم 19، 27 نوفمبر):** "وقّف دلوقتي" والتقليل وعدد الأماكن ده اللي صاحب الجهاز بيديه للشبكة، مش لنفسه. فسؤال صاحب الجهاز من جهازه نفسه (بمفتاح الجهاز) بيتخدم حتى لو المشاركة واقفة أو الأماكن صفر. ولو كل الأماكن مليانة بأسئلة غرباء، أحدث واحد فيهم بيتنقل لجهاز تاني في نفس الخطوة، ومحدش بيعرف إن المكان راح لصاحب الجهاز.

## 1. What exists, and what this adds
- **The handoff already sets the frame:**
  - the owner's limits (6.2);
  - no reward for idle capacity (6.3);
  - measured profiles, and roles for weak devices (6.1, 6.4: a 2 GB machine must have a useful role);
  - flexible storage and no silent large download (7.1);
  - storage rewards for useful data only (8.1);
  - a member refuses what its device cannot do now (R5, I9, open items A).
- **This spec adds the dynamics:** what happens when an owner raises or lowers an offer while the device works for others. Who learns of it, when it takes effect, what is never broken, and what the network counts.

## 2. Principles
- **P1 The owner first.**
  - A "stop now" always works at once, from the app or by quitting it.
  - The network treats it as a member leaving: replaced in the same step (R1, M14).
  - The network never makes a device keep a promise against its owner.
- **P2 Measured, not declared.** The network relies only on what it measured (speed, room, uptime, stored data checked) and on commitments. An offer alone moves nothing.
- **P3 Only useful capacity counts.** Capacity counts for matching, priority and rewards only when it serves a need the network has. That means a block or shard in demand in the device's region, held and served.
- **P4 No change breaks a running answer.**
  - Lowering takes effect through a notice and a hand-over.
  - Raising takes effect after the device has proven it.
- **P5 Stability:** commitments do not flap. Changes are rate-limited and have hysteresis.
- **P6 One rule for all:** the rules are published and the same for every member. Nothing depends on who the member is.

## 3. The dials (the owner's offer)
- **With the economy's protocol (economy-protocol-spec 3.3, 9.1; noted in round 588):** each role's WU (3.3); a "forwarder" role added (9.1).
- **Compute:**
  - the card's share: VRAM, power cap, a "leave the card alone" switch;
  - processor threads.
- **Memory:** RAM given.
- **Storage:** GB given for model shards.
- **Network:** upload and download caps, a monthly data cap.
- **Time:** participation windows (for example 01:00-08:00), quiet hours.
- **Conditions:**
  - only when the owner is idle;
  - only on mains power (laptops);
  - a temperature ceiling;
  - pause while a game or a full-screen program runs.
- **Roles allowed:** member of a chain (a block), storage of shards, relay, directory, verifier (a same-kind follower that checks answers, I15).
- **Auto:** the app sets the offer itself, within the owner's ceilings, to what the device has free now (open item A.12's check, its owner's programs first).

## 4. Three levels and the card
- **With the economy's protocol (economy-protocol-spec 7.1; noted in round 588):** field 9 is for matching only, never the load.
- **Offer:** the owner's ceilings. Kept on the device; it is not in the card.
- **Measured:** what the device showed it can do now. It is in the card, signed, with a time to live:
  - speed by message size (HELLO_OK's figures);
  - room for each model's blocks;
  - upload measured;
  - shards held and checked.
- **Commitment:** what the network may rely on, and for how long. It is in the card:
  - the block(s) it serves and the shards it holds;
  - its sessions;
  - its window;
  - its notice (how long it keeps serving after it announces a lowering).
- **What the head and the directory use:**
  - they choose and rank by commitment and measured figures, never by offer (P2);
  - the card's measured figures are capped by what other members measured of it (H2 of the architecture review: trips measured, not estimated).

## 5. Raising (the device gives more)
1. The owner raises a dial. Nothing is announced yet.
2. **Measure:**
   - the room check (I9), at the new level;
   - a short benchmark of the role (block steps, a storage read and write, an upload test).
   - A failure says why ("your card has 6.1 GB free now, the block needs 8.5").
3. **Advise:** the app shows what the new level makes possible: the blocks and shards it can now hold, and which of them the coverage map of the device's region marks as short. The owner chooses.
   - A shard is downloaded only with the owner's yes for that size (handoff 7.1), within the data cap, from peers.
4. **Probation:** a new or raised capacity serves first where a failure costs nothing:
   - as a follower in chains (its answers checked, I15);
   - as a second copy of a shard.
   - After N hours of answers that matched, it counts fully and can lead.
5. **Commit:** the card gets the new commitment. The directory spreads it; heads may now choose it.

## 6. Lowering (the device gives less)
- **The ordinary way (a dial lowered):**
  - **at once:** the device takes no new session, no new shard, no new role beyond the new level;
  - **within the notice** (default 2 min): its running sessions are handed over. The head joins a replacement in the background, and the device says BYE when the replacement has caught up (spec block-layer M14, J1). The answer never stops;
  - **storage:** shards are dropped least-needed first (the coverage map). Each is announced as gone in the card before it is deleted, and kept until the announcement has spread (the card's time to live).
- **"Stop now":** at once, everything (P1). The head replaces it in the same step (M1, M14). Nothing is lost but the work in flight.
- **Lowering below a commitment inside its notice is not a fault. "Stop now" is not a fault either.** What counts against a member is a commitment broken often without notice (section 8).

## 7. The network says what is useful (the app as an adviser)
- **With the economy's protocol (economy-protocol-spec 3; noted in round 588):** "what it earns" is WU by kind and credits, never the capacity offered.
- **Minimum useful units per model and role:** for example the 35B's block 25-39 needs 8.5 GB of a Mac's memory or X GB of VRAM. The app shows the steps that matter, instead of letting an owner give 7 GB that hold nothing.
- **Regional need:** the coverage map (the directory, H1) says which blocks and shards are short near the device. Suggestions follow the need, so capacity goes where it helps.
- **Weak devices:** a role that fits (relay, directory, small shards, verification of small steps), never "not useful" (handoff 6.4).
- **What it earns:** the app shows what the device actually did (steps served, shards served, hours committed and kept). It never shows the offered capacity (handoff 6.3).

- **The adviser's exact rule (plan 05's round 05.7; specified 17 Nov, not yet built; the conversation's status and the
  refusal go into directory-spec 12b with the code):**
  - **The adviser** (computed on the device, from what the device already holds: no new message): NEW
    `<dir>\advice.json`, rewritten on a change of models.status, at most 5 entries, each `{"model", "layers":
    "lo:hi", "size_mb", "state", "with_room", "why", "manifest"}`, in this order: blocks NOT AVAILABLE, then AT RISK,
    then the model's thinnest blocks (fewest holders with room in the region: a chain's capacity is the minimum over its
    blocks, so the thinnest block is where one more holder adds the most), only blocks whose size fits the planner's
    share (05.2: the offer file's NEW key `share_mb`, written by the program; 0 = unknown: the size shown, the owner
    compares). An entry stays at least 10 min (no flapping advice). The owner chooses; the download is 05.6's with his
    yes (decision 84 Q4: never automatic).
  - **Several models:** each its own lines and entries; a device that already holds a block of a model is not advised a
    second block of the same model unless its share holds both.
  - **AV-I6:** advice never starts a download (decision 84 Q4: the owner's yes each time).
  - **As built (18 Nov 2026, plan 05.7, mt-node v9.5l):** docs\directory-spec.md 12b holds the rule exactly as built (the
    inputs, the order, the hold, D\advice.json, `dir advice`, the one-shot `--advice D`); the parts' sizes come from
    `D\parts.txt` (a line a part, written by the program from the signed release), not from the manifests themselves.
  - **v9.5n (19 Nov, decision 139: "the priority always to the parts missing from the network and the least held"):** the
    order inside each need (fewest holders with room reached, then the smaller part, then no holder nearby, then the
    block's first layer, then the model) and the fill (the share filled in that order, a `take` mark on each entry, 64
    entries at most; advice, never an order: AV-I6) are directory-spec 12b.5's (3), (4) and (6), exactly as built.

## 8. Constraints that keep the network stable and fair
- **With the economy's protocol (economy-protocol-spec 8; noted in round 588):** "priority comes from service delivered" becomes one queue in arrival order; service earns WU.
- **Rate:** a commitment changes at most once every 10 min, except for "stop now" and lowering.
- **Hysteresis:** Auto raises only when the room has been free for 5 min, and lowers at once.
- **Minimum hold for shards:** a shard fetched is kept at least 7 days unless the owner insists. Insisting is not a fault: it only costs the download it wasted.
- **Broken commitments:** a member that leaves without notice often is trusted less, gradually (§27.1's graduated penalties).
  - It gets less priority and a longer probation.
  - Its measured figures are checked more often.
  - Never a ban for an honest owner who uses "stop now" rarely.
- **No priority from capacity offered and not used** (handoff 6.3). Priority comes from service delivered (C1's contributors' priority, measured locally).
- **Identity:** commitments are tied to the device's key (phase 3). A device cannot reset its record by changing address. The cost of a new identity (C2) keeps that from being cheap.

## 9. States of a device's role (each change is an event the device logs and its card carries)
```
OFFERED --measured ok--> PROBATION --N hours matched--> COMMITTED --dial lowered--> LOWERING (notice) --handed over--> OFFERED
   any --"stop now" / crash--> GONE (replaced at once)        PROBATION/COMMITTED --check failed--> OFFERED (says why)
```

## 10. Questions for the founder (decisions, not mine)
**Answered on 14 Nov** (the handoff's decisions 83-84):
- Q1: 2 min.
- Q2: yes, the amount is the economy's.
- Q3: 7 days, rewarded per 7 days kept.
- Q4: by hand. The owner chooses each model's shards, shown against his limits and his device's most. This replaces section 5's step 3: the app advises and never downloads by itself.
- Q5: no time-based probation for now. The rule that a member leads only after a matching answer stays.
- **Q1:** the notice on lowering. 2 min is proposed: enough to hand over a chain, short enough not to annoy.
- **Q2:** does a commitment kept earn more than the same work without one? This is the economy (handoff 8, 13).
- **Q3:** the minimum hold for a downloaded shard: 7 days is proposed.
- **Q4:** may Auto mode accept a shard download by itself, within a monthly data cap the owner set once, or must every download be asked for? Handoff 7.1 says no silent large downloads; Auto would need the owner's standing yes.
- **Q5:** how long the probation lasts before a raised device can lead a chain.

## 11. Where it goes in the work
- **Phase 4 (the scale designs),** with the directory and capacity specs. The card's fields (section 4), the coverage map (section 7) and the choice by commitment are the directory's.
- **The block layer already has the pieces lowering needs:** BYE (M14), the background join and catch-up (J1), and the replacement in the same step (M1). Nothing in it changes.
- **The app and installer (open item E.4) carry the dials and the adviser.**
- **Its tests come with its code:**
  - a dial lowered mid-answer: the answer never stops;
  - "stop now": replaced in the same step;
  - a raise that fails its measure: refused with figures;
  - a flapping Auto: rate-limited;
  - a shard dropped: announced before it is deleted.

## 12. The offer file (plan 05's round 05.2; specified 17 Nov, not yet built)
- **The offer file** (written by the program people install with a temporary file and a rename; read by mt-block every
  2 s, by mt-node for its own fields: plan 02's hooks): `MT_BLOCK_OFFER=<path>` (NEW), by convention
  `<key file>.offer`. One JSON object, UTF-8, at most 4 KB:
  `{"v":1,"seq":N,"stop_now":false,"places":4,"card_mb":0,"ram_mb":0,"roles":"block,relay,verifier",
  "up_kbit":0,"month_mb":0,"metered":false}`. seq (u64) rises at every change; card_mb/ram_mb 0 = "what is free";
  up_kbit 0 = no cap; month_mb and metered are 05.3's. Unknown keys are kept and ignored (the app may add its own).
  NEW (19 Nov, section 17) `"load_on_ask": 0|1`, **default 0** (absent = 0): 1 lets a part this device holds on disk be
  listed in its card (field 20) and loaded when a head asks; read by mt-node (field 20, the holder's mark) and by the
  runner (runner-spec 11c, RA-I1: it loads only while the file says 1).
  NEW (26 Nov, section 18) `"public": true|false`, **default true** (absent = true): false serves its owner's own heads
  and his friends' only (program-spec 7.2's O-R1); any other value is read as false.
  NEW (27 Nov, round 403; the program's E.15) `"places_runs": {"<first>-<last>": n, ...}`: one device's members of several runs
  read one offer file, each its own number of places. A key is a run as the member's card file names it (`{first}-{last}.card`,
  release-profile-spec 4.2: its split and its last layer, decimal, e.g. `"25-39"`); its value the places that member offers.
  A member takes its own run's entry as its places; with no entry for its run, or no `places_runs` key, it takes `places` as
  before (**absent: today's bytes**). An entry that is not an integer from 0 to 8 (a fraction, a string, a bool, null, below 0
  or above 8), a `places_runs` that is not an object, or a file that names `places_runs` but is not one strict JSON object
  (RFC 8259: no key twice, every string well-formed): read as absent for that run, said once until it is read well again,
  `OFFER: places_runs: <why>: read as absent for its run <first>-<last> (member-offer-spec 12)`; the rest of the file is read as
  before (a damaged file, "v" not 1 or no "seq", keeps the last good offer: section 14). Another run's entry never changes a
  member's places. The member's places, wherever they come from, follow section 14's rules for that member alone (below).
  **The MB a place** the program reads is the member's `PLACES` line on its standard output at its start: `PLACES <n>: <p>
  positions a place, <m> MB a place (...)` (block-layer-spec 8; a fake member prints no MB); EV1's `places` event (block-layer-spec
  8j) carries the places offered and the commitment's state, never an MB figure.
  The conditions (window, only idle, mains, temperature, full screen) are the program's: it writes `stop_now` or
  lowers `places` when one fires (a named hook, so one rule serves every app).
  NEW (28 Nov, rounds 591-596; HS-O3, decisions 250-252, 254, 256 and 258) `"stop_why": ["pause"|"battery"|"temperature"|"meter"|"schedule"|
  "idle"|"window"|"full_screen", ...]`: every condition holding now, whether or not it sets `stop_now`
  (`full_screen` and `schedule` only lower `places` and never set it, yet the hidden-exam gate below must see them), in the
  program's order (pause, battery, meter, schedule, idle, full_screen: program-spec 84.3; temperature and window once it
  measures them; a reader takes the list as a set); an empty list, or absent, only when none holds (3 Dec, P73); `meter` means the month's ceiling of section 16 is reached (used >= month_mb). A member reads nothing of it
  (its `stop_now` is unchanged). Only a head's hidden-exam gate does (docs\plans\hs-o3-design.md 3.4): a decoy is the device's own
  conversation's protection, so its head part runs while the person reads under `idle`, `window`, `pause` and `schedule`, and on
  a metered line below its ceiling (its bytes counted in the month as the owner's own questions' are: LINE-I4; sent under the
  link's own control as his own conversation's, with no class: decision 254), and not under
  `battery`, `temperature`, `full_screen` or `meter` (the owner's hardware, a game or a video in front, and his money past his own
  ceiling); a second reading, which loads no compute, stops only under `full_screen` and `meter`. The head also reads its node's
  `meter` line (as a member does, below) and stops at the ceiling by it too. A file with `stop_now` true and no `stop_why` (an
  older program) closes that gate; an unknown word in the list is read as a stopping one (said once). mt-node, which reads this
  file through `--offer`, takes `metered` and `month_mb` for its beacon keeper's mode: on a metered line it serves no other
  device's beacon, and at the month's ceiling it goes on polling drand's relay, its bytes (about 1-2 MB a day) counted as the
  owner's own, which the ceiling never refuses (LINE-I4; link-spec 17.2).

## 13. The commitment in the card (05.2)
- **The levels:** the offer (the file; never in the card: member-offer-spec 4); the measured (field 8: one row ms, 512
  rows ms, uplink kbit: the uplink from mt-node's `uplink_peak_kbit`, plan 02.9, 0 until then; field 9: free places);
  the commitment, NEW **field 19, commit** (8 bytes, one spelling): places committed (u8) | state (u8: 0 OFFERED,
  (17 Nov, delegated: field 17 was taken first by mt-node v9.3k's strangers' relays (link-path-spec 19a, built in mt-card); the offer's commitment was then field 18. With field 17 at its largest a card is 1,190 bytes: the commitment's 8 bytes and its header must still fit the 1,200 (directory-spec 4a; field 7's 200 bytes are the slack).) (18 Nov: field 18 was taken by the door port (plan 03.2, mt-node v9.5a: F_PORT, 2 bytes, committed 02:32); the offer's commitment is field 19. With fields 16 (plan 03.8's 5 bytes), 17 (four IPv6 relays), 18 and 19 all at their largest a card would be 1,214 bytes, over the 1,200: field 7, the kind, is cut from 200 bytes at most to 180 (a decision of round 05.2, for the main session to record: the kinds members say are 50-90 bytes), and the largest card is then 1,194 bytes (mt-card-r05-2's selftest builds it).)
  1 COMMITTED, 2 LOWERING) | notice seconds (u16, 120: decision 83) | since (u32, unix s of the last change). A
  head's candidate whose card says LOWERING is not joined (as a card with no room).
- **The states** (member-offer-spec 9, now exact): OFFERED (measuring) -> (the measure passes) COMMITTED -> (places
  lowered) LOWERING -> (every session above the new number handed over, or 120 s) COMMITTED at the new number; any ->
  (stop_now, a crash) GONE; COMMITTED -> (a measure fails) OFFERED, said why. Spec 9's PROBATION is not the member's
  to know: decision 84 (Q5) dropped the time-based probation, and "leads only after a matching answer" is each head's
  own record (I15, I22 as built), so the card carries no probation state.
- Field 19 is written into directory-spec 4a's table with this round's code (plan 03's 03.8 adds field 16 on the same
  lines: field 19 goes after 16, 17 and 18, never in their place; directory-spec 4a is the directory helper's file: its
  lines for field 19 and field 7's 180 bytes are owed there, said in round 05.2's report).

## 14. Raising, lowering by notice, stop now (05.2; block-layer-spec 5's T_NOTICE)
- **Raising** (places up, or card_mb/ram_mb up): (1) the room check at the new level: free memory (the card's when the
  member is on the card, else RAM) >= new places x the MB a place (05.1's measure) + 1 GB margin, else the log line
  `OFFER: raise to %d places refused: needs %.0f MB, %.0f MB free` and the state stays; (2) not before 10 min since
  the last change of the commitment (member-offer-spec 8); (3) applied when the member is idle (no session): the
  context is made again for the new number (KV memory is allocated with the context; NOT VERIFIED that no other
  thread holds S.ctx while idle: read member_watch and the warm keeper of decision 90 before writing it).
- **Lowering:** at once, no join beyond the new number (ERROR(NO_ROOM) "lowering (its owner's offer)"); for each
  session above it, the member sends NEW **T_NOTICE** (type 10; control payload, at most 4 KB, tagged as every
  control message under I23): `{"leave_s":120,"why":"lowered"}`, only to a head whose HELLO said `"notice":1`
  (NEW field in the head's HELLO); to an older head it sends nothing (it would read an unknown type as a broken
  protocol and count a fault) and says BYE at the notice's end. The head that gets T_NOTICE: the member is
  `leaving`; WANT counts one more while it is (a follower is joined in the background, J1); at the next 8-step check
  a trusted follower that may lead (I22) is promoted at once if the leaving member leads (no `wins` needed), and the
  leaving member is released first, by BYE (`gone(..., 3)`, the release's own path, never a fault). At the notice's
  end the member says BYE whatever happened; the head's same-step replacement covers it.
- **Stop now:** `stop_now: true`: every session gets BYE within 1 s, no join until the file says false (round 284's
  `member_goodbye_all` and `member_end_all`, reused). Not a fault (member-offer-spec 6); 03.9's FLAP is for a member
  lost without a BYE.
  - *Whatever a send holds (the audit of 19 Nov, finding 12; OFF-I1 made exact):* the goodbyes never wait behind an
    answer being written. They take 300 ms at most in all: each session's send lock is tried until then; a session whose
    lock is free gets its BYE (sent by the same 300 ms); a session whose lock is still held (an answer being written to a
    head that reads slowly: up to max(10 s, its bytes at 64 KB/s) before) has its connection cut at once (shut both ways:
    the answer's send fails, the session ends and its thread zeroes it, P1), log `STOP session %d: an answer was being
    written: its connection cut (OFF-I1)`; 100 ms later every connection left is ended (`member_end_all`). From the
    watch's read of the file every session ends within 0.4 s, so within 1 s of the file's change (the watch looks every
    0.5 s).
  - *No step after the stop:* a session that sees stop now computes nothing more: a STEP read after it ends the session
    before its rows are computed, and an answer computed while the stop came is not sent (the BYE went first); log
    `session %d ended ...: its owner stopped it (stop now: OFF-I1)`. The chained sessions (chain-spec 17) the same.
  - *Named:* a head whose session was cut mid-answer saw no BYE: it replaces the member in the same step as for any loss,
    and its record may count a flap (block-layer-spec I22, B.15) for it. The owner's stop comes first (P1: the network
    never dictates what a member does on its own device); only an answer still being written after 300 ms is cut, which
    a head reading at the link's pace never meets.
    *(Round 421, open item G.20 (d), the reason it stays:* a session is one ordered stream, and the answer's bytes already in
    it come before anything sent after them: a BYE cannot pass an answer being written, and waiting for that answer's end
    would hold the stop past OFF-I1's second, which is the owner's (P1). Nor can the cut say itself afterwards in a way a head
    could take: any later word of the member ("that loss was my owner's stop") is its own claim, and a claim that spared a
    flap would spare every flap. What the flap costs the member is bounded: this head keeps it out 10 minutes at a first
    flap, doubling with each flap again up to 2 hours in one conversation (24 hours once its flaps come from three
    conversations), and a flap let in within 7 days moves it from leading at step 0 (block-layer-spec B.15, FL-I2); it is
    never a ban; and only a head reading slower than the link's pace meets the cut at all. FL-I1 is written to match: a cut
    session is no goodbye.)*
  - *As built (19 Nov: mt-block v2.115 (the audit's finding 12), llama.cpp-mt-r278b\mt-block-r-audit-12.exe;
    tools\mt-block\patches\r-audit-12-stopnow.py, r-audit-12-suite.py (O1b); its tests owed):* `member_goodbye_all(300)`:
    the sessions whose send lock is free told first, then each held lock waited for until the 300 ms end, else cut; 100 ms;
    `member_end_all`. The bye:K test switch, the give-way's goodbyes and the polite exit keep the old wait (no bound: not
    OFF-I1's). The star's loop and the ring's look at the stop beside the give-way's flag; the star's also after a compute.
    A cut session's own log line is its send's failure ("its answer was not taken within its deadline"), the STOP line names
    the cut. The selftest checks the bound with two loopback sessions (one lock held 800 ms): under 450 ms.
- **Per member: `places_runs` (round 403, mt-block v2.150):** each member is its own process with its own commitment, so
  every rule above holds for each member on its own run's number: a raise not within 10 min of that member's last change
  (OFF-I5), a lowering at once and by notice to that member's sessions (OFF-I2 per member), its context made again when it is
  idle. A change of another run's entry is a new `seq` for every member reading the file: a member whose own number is the same
  says its OFFER line and changes nothing (no commitment change, so no 10-minute clock starts). The line names the entry when it
  is used: `OFFER: seq N: places P (its run <first>-<last>'s entry), stop now ...`; at the start the PLACES line's note says
  `(its owner's offer: P, its run <first>-<last>'s entry)`. Without an entry for its run both lines are as before.
  - **One member taken out by notice:** the program sets that member's entry to 0: the member lowers to 0 places at once (no
    join; every session above 0 told by T_NOTICE, its BYE at the notice's end: OFF-I2), and the program stops that member's
    process once its EV1 `session` event says `"sessions":0` (block-layer-spec 8j). Its own device's head's session is never
    told (member-offer-spec 19: it is no network place).
- **27.1 settled:** "the member cannot take those resources back while a job runs" is overruled by the founder's later
  rule (CLAUDE.md: the network never dictates what a member does on his own device; member-offer-spec P1). What stays:
  the resources are taken up front (the places' memory with the context, the card kept warm while a chain runs:
  decision 90), lowering goes through the notice, and the graduated penalty is 03.9's doubling for a member lost
  mid-work without a BYE (a goodbye, a notice, a stop now: never counted; a stop now's session cut while its answer was being
  written is the one case seen as a loss: section 14's Named, round 421). The integrity ladder (decision 91) is for
  cheats only.
- **Failure cases:**

| case | what is seen | what the program does |
|---|---|---|
| the file missing | open fails | today's behaviour (places from MT_BLOCK_PLACES; COMMITTED after the start's measure) |
| the file damaged, or v not 1 | parse fails | the last good offer kept; `OFFER: the file is damaged: the last good offer kept` once |
| seq lower than the one held | an old file put back | ignored, logged once |
| a raise twice in 10 min | the commitment's since | refused, `OFFER: the commitment changed %d s ago (10 min between raises)` |
| a lowering while LOWERING | a lower number | the lower one wins; the notice's end does not move |
| T_NOTICE to a head that left | send fails | the session ends as today |
| the head promotes nobody in 120 s (no candidate) | the notice ends | BYE; the head's cold replacement from its journal (D1) |
| stop_now and back within 10 s | two changes | both done; the second is a raise: its 10 min rule applies |
| `places_runs` has no entry for its run, or no such key (round 403) | nothing to read | `places` as before (today's bytes) |
| its run's entry not an integer from 0 to 8; `places_runs` not an object; the file naming it is not strict JSON | the entry not read | read as absent for its run (`places`), said once |
| another run's entry changes | a new seq, its own number the same | the OFFER line only; no commitment change |
| its run's entry set to 0 | a lowering | the notice to its sessions; the program stops the member at EV1's sessions 0 |
- **Invariants:** **OFF-I1** stop_now ends every session within 1 s; **OFF-I2** after a lowering the member never holds
  more sessions than the new number for longer than the notice + 1 s; **OFF-I3** a head never gets T_NOTICE unless
  its HELLO said `"notice":1`; **OFF-I4** the offer itself never leaves the device (no field, no message carries it);
  **OFF-I5** the commitment changes upward at most once in 10 min; **OFF-I6** a lowering through the notice never
  changes a word of the answer (the hand-over is the promotion and replacement already tested, I1); **OFF-I8** (round 403)
  a member's places are its own run's `places_runs` entry when the file holds one it reads, else `places`: another run's entry
  never changes them, and a file without the key is read as before.
- Tests (the suite's O1-O7 and test_card.py's C17 (C9 was its first name: C9, C10 and C14 are plan 03.3's); plan 05's 05.2 holds their set-ups):
  - O1 stop now: a head, a lead and a follower (REF128); at step 40 the lead's offer file gets `stop_now: true`: its
    BYE within 1 s, the follower leads from the same step, the text = REF128, no step lost (check_I1).
  - O2 lowering with notice (`MT_BLOCK_TEST_NOTICE_S=20`): a head with a lead and one candidate free; at step 30 the
    lead's file says `places: 0`: T_NOTICE seen in the head's log, a follower joined, promoted, the lead released by
    BYE before 20 s; the text = REF128; the longest step under 3x the median (no pause).
  - O3 the same with a head started with `MT_BLOCK_TEST_NO_NOTICE=1` (a test switch: the HELLO without "notice"): no
    T_NOTICE sent; BYE at 20 s; the same-step replacement; the text = REF128.
  - O4 raising: places 1 -> 2 while a session runs: not applied (log "when idle"); after it ends, a probe says free 2
    within 5 s; a raise to 3 at once after: refused (10 min).
  - O5 a raise that does not fit (`MT_BLOCK_TEST_RAISE_FREE_MB=500`, places 8): refused, the line with both figures. *Round 675 (G.40 (a)):*
    the raise's own switch (a test switch, named): since round 413 the start check (CAP-I15) reads MT_BLOCK_TEST_FREE_MB too, and O5's
    500 MB stopped its member at its start, before the raise; MT_BLOCK_TEST_RAISE_FREE_MB is read by the raise alone (mt-block v2.186).
  - O6 a damaged file, then an older seq: both ignored, one line each, the places unchanged.
  - C17 (test_card.py) a card with field 19: make, show, check; a 7-byte field 19 refused.
  - (round 403) the selftest's line `(round 403)`: its own entry, another run's, no entry, no key, a junk entry (a fraction, a
    string, a bool, null), out of range (-1, 9; 0 and 8 taken), places_runs not an object, a file that is not strict JSON, no
    run known, a damaged file still refused. OR1 three real members on the CPU (the mini) reading one file (places 4;
    places_runs `25-31` 2, `32-<last>` 3, `0-9` 7): their probes say free 2, 3 and 4 (the third has no entry), the PLACES
    lines name the entries of the first two. OR2 (O2's way): the lead of run `25-<last>` and a member of run `32-<last>` read one
    file; at step 30 the lead's entry goes to 0, the other's stays 2: T_NOTICE, the spare promoted, the lead released, the text
    REF128; the other member's free 2 before and after, its OFFER line for seq 2 and no lowering.
  - Command: experiments\r261-suite-mini.ps1 -Exe llama.cpp-mt-r278\mt-block-rNNN.exe -Only O1,O2,O3,O4,O5,O6,M1,J1
    (~30 min); `python tools\mt-dir\test_card.py` (~1 min). O2's pause bound is a timing check: ten passes. The whole
    suite in the night after this round (before 05.3).

- **As built, sections 12-14b (18 Nov: mt-block v2.43 (plan 05.2), llama.cpp-mt-r278b\mt-block-r05-2.exe;
  tools\mt-block\patches\r05-2-offer.py and r05-2-suite.py; mt-card's part tools\mt-dir\patches\p05-2-commit.py,
  tools\mt-dir\out\mt-card-r05-2.exe; experiments\r05-2-build.ps1 and r05-2-card-build.ps1; its tests owed: O1-O7, M1,
  J1, C17 and the whole suite).** As specified, with these named:
  - *The file:* MT_BLOCK_OFFER, else <MT_BLOCK_KEY_FILE>.offer when that file exists; looked at every 0.5 s (its time
    and size) and read when either changed (the "every 2 s" of section 12, made faster so stop now ends every session
    within about a second of the file's change: OFF-I1). Read once before the context is made, so the owner's places
    size it at the start (0 places: a context of one, none offered). Lines "OFFER: seq N: places P, stop now ..., card ...
    MB, RAM ... MB, roles ... (... OFF-I4)", "OFFER: the file is damaged: the last good offer kept", "OFFER: an older offer
    was put back (...): ignored". card_mb and ram_mb are read and kept (the planner's, section 15: the member obeys
    "places"); up_kbit is mt-node's; month_mb and metered are round 05.3's.
  - *The watch's first held offer (round 340, decision 180 (8); mt-block v2.133):* the offer read at the start is the
    watch's held offer, so its seq rules from the first look. Before, the watch began with none and took the first good
    file it read as new: round 338's O6 put a damaged file within the watch's first half second, then an older seq (3
    under the start's 5), which was taken ("OFFER: seq 3", lowered to one place) instead of "an older offer was put back:
    ignored". The start's own line for its offer stays "OFFER: its owner's offer is read from ..." (no "OFFER: seq" line
    for it now: the watch reads the same seq again and says nothing).
  - *Two numbers of places (round 05.1's):* a lowering lowers the places offered at once; the context keeps its
    sequences until no session is open, then is made again for the places offered (the others' memory freed for the
    owner). A raise within the context's places is at once (its memory held since the start: no room check); beyond them,
    the room check and the context made again when idle; while it is made, joins are refused ("its places are being
    changed (its owner's offer)") and HELLO_OK says free 0. After a context is made again, the member's own test runs at
    the next quiet minute (the kind measured again: KIND-I1; NOT VERIFIED that a context of another number of sequences
    computes a sequence alike: the own test says). A batching member keeps its context (named).
  - *The 10-minute rule:* the start is no change (a raise soon after the start is allowed); every lowering and raise is
    one (`since`).
  - *Lowering:* the newest sessions above the number are told; T_NOTICE `{"leave_s":N,"why":"lowered"|"memory"}`; the
    member's lines "OFFER: lowered to P places (...): A sessions above it, T told by notice (N s; ...)", "OFFER: the
    notice ended: S sessions told goodbye (OFF-I2)", "OFFER: committed at P places". A join refused while LOWERING:
    NO_ROOM "lowering (its owner's offer)"; while stopped: "its owner stopped it (stop now)"; neither counts as pressure
    (S.t_refused is not set).
  - *A member whose start took places back for room (A.19 (a))* keeps that number as a cap until it starts again (the
    owner's offer does not raise past it).
  - *The head:* its join HELLO says "notice":1 (with conv and vs; decoys too: E1); T_NOTICE read as a control message
    ("step k: member m (port p) gives notice: it leaves in N s (why)"); one that gave notice counts no more as live (one
    more joined in the background); at each step's end (not the 8-step check: sooner, named) a lead that gave notice hands
    its place to a trusted follower that may lead ("PROMOTE step k: ... the lead (port p) gave notice"), and a leaving
    member that does not lead is released by BYE once another serves ("RELEASE step k: ... it gave notice"). A head with
    MT_BLOCK_TEST_NO_NOTICE=1 says no "notice" and reads T_NOTICE as a broken protocol, as a head before 05.2 did.
  - *The card:* field 19 (section 13's 8 bytes), written every time the card is; its state OFFERED while the member's own
    test failed; `since` 0 until the first change. Field 7 written at most 180 bytes (the cut named in section 13).
  - *Not built:* the head reading field 19 (a LOWERING member's HELLO_OK already says free 0, so it is not joined: the
    card's field is for the directory's views, plan 03); directory-spec 4a's lines for fields 19 and 7 (the directory
    helper's file).

## 14b. Its own paging watched (open item A.19 (c); specified 18 Nov with plan 05's round 05.2)
- **Why:** on 17-18 Nov the 122B's mapped experts and the office together made Windows write 75,000 pages a second to its
  page file (rounds 311-311c); a device must give places back before its system pages, never after (the founder 18 Nov
  01:27: "never fall, whatever each person's hardware").
- **The readings (every 2 s, the member's own watch):** the pages its system writes to its page file a second (Windows'
  counter Memory\Pages Output/sec; macOS the VM's pageouts; Linux /proc/vmstat's pswpout), and the free memory. Unreadable
  counters: the free memory alone, said once.
- **The rules:** PAGING (100 pages a second or more, two readings in a row: MT_BLOCK_PAGING_PAGES, a lab switch, 0 turns
  the watch off): one place in use is given back by notice (the offer lowered to the places in use less one, why
  "memory"), at most once every 10 s while it lasts; LOW (the free memory under 2 GB + the cost of two places, two readings:
  a leading sign, above round 284's TIGHT at 2 GB, which stays the last resort): the places not in use are withdrawn (no
  new session; no notice needed); 10 minutes with neither: back to the owner's offer, which is then a raise (its 10-minute
  rule and room check apply). The places given back free their memory once no session is open (section 14's context made
  again for the places offered).
- **Failure cases:** the counter cannot be read (another system, no right): the free memory alone; paging caused by a
  program the member cannot help (it holds no session): nothing to give back, nothing done (round 284's give-way acts at
  TIGHT); a stray reading: two in a row needed.
- **Invariant:** **OFF-I7** while its system pages, the member takes no new session and gives back one place in use every
  10 s, by notice, never cutting an answer.
- **Test:** O7 a lead whose member's readings say paging (MT_BLOCK_TEST_PAGING=<file>, a test switch) at step 30: T_NOTICE
  with why "memory", the follower promoted, the lead released, the text unchanged.

## 15. The planner's rules (INV-24; 05.2: spec only, the program runs it)
- **The planner (INV-24, spec only; the program runs it):** a device's budget = its memory (card, then RAM) minus the
  owner's own use measured over the last 10 min, minus the asking device's own part when its owner asks (decision 101:
  the guesser and the model's last layer, MTP layer and output; the 16 GB rule: plan 07; one budget for a head and a
  member on one card: open item A.17, plan 07), minus 1 GB; the share it may offer = the rest, rounded down to whole
  places of a block it can hold (member-offer-spec 7's "minimum useful units").

## 16. A metered line (open item E.6; plan 05's round 05.3; specified 17 Nov, not yet built)
"filled by the member: member-offer-spec 16".
- **The ceiling:** the offer's `month_mb` (both directions, every byte the device's DeepNile programs put on or take
  from its line in a calendar month, UTC: the owner's own questions included, since a bundle does not ask whose they
  were) and `metered` (true: field 16 is written with bit 0 set). month_mb 0 and metered false: no field 16, no limit.
- **Who enforces:** the member, on its own device (the owner's line; the network never dictates). A head only filters
  (it never asks a member whose field 16 cannot hold its estimate) and counts (plan 04.8); it is never trusted to keep
  another device's ceiling.
- **The month's use:** mt-node's `meter` answer, `used=<MB>` of the current month (plan 02.9), read by the member every
  60 s from `MT_BLOCK_NODE_CTL` (NEW: the node's control address, host:port; with the node's control token, MT_BLOCK_NODE_CTL_TOKEN: block-layer-spec 8h). No node (the lab's members on
  127.0.0.1): the member's own count of what it served this month (a named stand-in: it misses the relay's and the
  owner's own bytes), kept in NEW `<key file>.served` (`YYYY-MM <bytes>`, rewritten every 60 s).
- **The day's commitment** (field 16's u32), recomputed every 10 min:
  `C = floor(max(0, 0.95 x month_mb - used_mb) / days_left)`, days_left = the days of the UTC month from today on
  (today counted). The 5% is the link's own (keepalives, the DHT) and the owner's questions; named, to be measured by
  05.12. C is never raised more than once in 10 min (OFF-I5's rule) and lowered at once.
- **The member's 24-h window:** the bytes it served (every STEP's header, tag and rows in; every ANSWER's header,
  8 bytes, rows and tag out; in a chain (plan 04.4) also its row links' bytes both ways, rows, trailers and HAVE, and
  the RECVs and REPORTs it sends: what E_role below counts), in 24 hourly buckets. A join is refused (ERROR(NO_ROOM) `the line's commitment for
  today is used (member-offer-spec 16)`) when served_24h + the session's estimate > C; a running session gets 05.2's
  T_NOTICE when served_24h > C (`"why":"line"`), so the answer is handed over, never cut.
- **The estimate** (the head's and the member's, one formula): a session of P prompt positions and W answer words with
  g guesses a step costs `E = 1.05 x 2 x 4 x n_embd x (P + W x (1 + g)) + 72 x steps` bytes (rows both ways in f32;
  72 = the two headers, 8 bytes and two tags; 1.05 the link's sealing and packets, named, to be measured: L1).
  A head that does not know W uses its n_gen; g is 0 without guesses, the MTP's or the writer's count otherwise.
  **In a chain** (plan 04; its review's M10; the map's K2) a role's bytes take its out copies c (0 a hold member, 1 a
  star member or the last block's lead, its receivers for an inner lead): `E_role = 1.05 x 4 x n_embd x (P + W x (1 +
  g)) x (1 + c) + (72 + 284 + 68 x c) x steps` (284: a chain member's RECV and REPORT with their headers and tags; 68:
  the FWD trailer, one a copy). E above is c = 1 without the chain's control bytes. One function in mt-block,
  `line_estimate(P, W, g, c, chained)`, gives both: the member's join check here and the head's filter (04.8).
- **At the ceiling (used >= month_mb):** C = 0: field 16 says 0; no join; the node stops relaying (02.9's FULL); the
  owner's own questions go on (02.9's MT-I3). The next month: back by itself.
- **Weights never cross a member's line (the protocol's rule):** MTB2 has no message that carries a weight; a member's
  block comes from its own disk, fetched from the model's source by range requests (05.6, decision 85) or, when the
  source fails, from holders (decision 85's refinement) only with the owner's yes for that size (decision 84, Q4),
  and that download counts against month_mb (the node counts it). In the lab chain (llama-server with RPC, a lab
  program) the same rule's first form is round 292b's `LLAMA_MT_RPC_NOSEND_WEIGHTS=1` with `LLAMA_MT_RPC_COUNT=1`
  and the link guard (the guide, section 2): the lab's scripts that load over another home's line set all three.
- **Failure cases:**

| case | what is seen | what the program does |
|---|---|---|
| the node does not answer `meter` | 3 tries in 60 s fail | the last used_mb + the member's own count since; logged once |
| the node's month differs from the member's clock | another YYYY-MM | the node's month wins (it holds the file) |
| a head ignores field 16 and joins | the member's window | refused by the member (it enforces) |
| an estimate too low (a long answer) | served_24h passes C mid-answer | T_NOTICE, the hand-over (05.2); C's 5% absorbs the rest |
| the owner raises month_mb mid-month | a new offer seq | C recomputed at once (a raise: the 10-min rule applies to C) |
| the `.served` file damaged | parse fails | moved to `.served.bad`, the month from 0, logged |
| month_mb set and metered false | the offer | a ceiling without the card's flag: allowed (the owner's choice) |

- **Invariants:** **LINE-I1** no message of the block protocol carries a weight; **LINE-I2** a member never takes a
  join whose estimate exceeds what is left of its day's commitment; **LINE-I3** what a member serves in a month never passes
  0.95 x month_mb by more than one day's C (the formula's bound: each day's C is what is left over the days left); **LINE-I4** the owner's own questions
  are never refused for the ceiling.
- Field 16 (directory-spec 4a) is filled by the member by this section; its line in 4a is written with the code (plan 03's rounds edit that table).
- **As built (18 Nov: mt-block v2.44 (plan 05.3), llama.cpp-mt-r278b\mt-block-r05-3.exe; tools\mt-block\patches\
  r05-3-line.py and r05-3-suite.py; mt-card's field 16 tools\mt-dir\patches\p05-3-line.py, tools\mt-dir\out\
  mt-card-r05-3.exe; its tests owed: L1-L4, test_card.py's C18, the whole suite).** As specified, with these named:
  - *The count:* every STEP taken in (24 + its rows + its tag) and every ANSWER sent (its header, 8 bytes, its
    signature (06.9b) when signed, its rows, its tag), into 24 hourly buckets keyed by the hour of the clock and into the
    month (UTC; a new month starts from 0). The greetings, PING, PONG and BYE are not counted (under 1 KB a session).
    Each session's end: "LINE session s: B bytes served (M MB in 24 h; the day's commitment C MB)", when a ceiling is set.
  - *The month's use:* every 60 s, mt-node's `meter` answer ("used=<MB>" in its last line: link-path-spec 20, v9.3l)
    when MT_BLOCK_NODE_CTL is set; three silences said once, then its last figure plus the member's own count since;
    else the member's own count (kept in <key file>.served; a damaged one moved to .served.bad; none without a key file).
    Megabytes are 10^6 bytes, as the node's.
  - *C:* recomputed every 60 s (the spec's 10 min is the raise's bound, kept: a higher C waits 10 min since the last
    raise; a lower one is taken at once); "LINE: the day's commitment C MB (the month M MB, used U MB, D days left)".
  - *The join's estimate (a decision of this round):* the head's join HELLO carries NEW `"est_kb"`, its own
    line_estimate for the conversation (its prompt's length once read; the members it joins at the start, before the
    prompt is read, get 512 positions: named) and its n_gen words; a member uses it when given (a head that lies low is
    caught by the 24-h count and its notice), else its own default (512 positions, 128 words). The estimate is the star's
    (one copy out, c = 1), the role's E being unknown at the join (round 421, open item G.15 (d): chain-spec 21's 04.8's rest
    says why that is no fault). A refusal: "JOIN refused
    (the line): ..." in the member's log, NO_ROOM "the line's commitment for today is used (member-offer-spec 16)" (not
    pressure: S.t_refused is not set).
  - *Past C mid-answer:* checked after every answer sent; the sessions are told by T_NOTICE with why "line" through 05.2's
    lowering (the line's cap of 0 places); the cap is lifted when the 24 h's bytes are back under C (then a raise: 05.2's
    rules).
  - *Field 16:* written when the offer says metered or a month_mb; plan 03.8's rounding down to a power of two (privacy;
    so L1 reads 128 where the plan's first text said 190) and 0xffffffff for "metered, no ceiling" (no C yet). mt-card
    got F_LINE (5 bytes, a constant beside F_SRELAYS: plan 03.8's anchor on the field enum's line left as it was).
  - *line_estimate* takes the width first: `line_estimate(n_embd, P, W, g, c, chained)` (the spec's five, with the
    block's width); steps = W + 1 at most.
  - *L5, as round 964 found it (9 Dec 2026; this line said "Not built" until round 967):* the member's half is built
    since 05.3: with MT_BLOCK_NODE_CTL set it asks the node's control port one line, `meter`, and reads the answer's
    `used=<MB>` as its month's bytes (the node's per-partner meter, link-path-spec 20: `ceiling= used= state=`); a node
    that does not answer three times is said once ("LINE: the node (..) does not answer `meter`") and the member goes on
    from the node's last figure and its own count since. Case L5s is written (round 964; not run): a metered member
    beside a stand-in node that answers `meter` with 20.0 MB: field 16 from the node's figure, the member's line naming
    it, the stand-in asked at least once. Owed: L5 itself, with a real node (below). The head's filter is plan 04.8's
    (the next line).
  - *Plan 04.8 (chain-spec 21.3, mt-block v2.95):* every HELLO_OK of a member with a ceiling carries `"line":{"metered":M,
    "mb":X}`, X what is left of C (C x 10^6 less the 24 h's bytes, in MB; -1 while no C is known); with no offer ceiling the
    test switch MT_BLOCK_LINE_MB=<MB> stands for C (metered, arming nothing of this section's guard: the head's rules alone act
    on it), and MT_BLOCK_TEST_NO_LINE=1 says no "line" (a member before v2.95). The member's own count of each session is said
    at its end (`BYTES session ...`, chain-spec 21.2); this section's guard, its count and its LINE lines are unchanged.
- Tests (plan 05's 05.3):
  `relay_count(port_in, port_out)` that forwards both ways and counts bytes).
  - L1 a metered member (month_mb 200, days_left 1) behind the counting relay: the card's field 16 = 190 MB (+/- 1); a
    conversation of REF128: the member's served bytes within 1% of the relay's count; E computed for P and W within
    10% of the count (the 1.05 measured: the figure into the findings).
  - L2 `MT_BLOCK_TEST_SERVED_MB=199`, month_mb 200, days_left 1: C = 0; field 16 says 0; a join refused with the line
    reason; a second member serves; text = REF128.
  - L3 C set so that the first conversation passes it at about word 60: T_NOTICE `"why":"line"`, handed over to
    another member before the notice ends, text = REF128.
  - L4 an unmetered offer: no field 16 in the card; nothing refused.
  - L5 (after plan 02.9 is built) with the node: `--meter-ceiling-mb 50`, the member's `MT_BLOCK_NODE_CTL` set: the
    member's used_mb = the node's within 1 MB after a 20 MB transfer through the node.
  - Command: experiments\r261-suite-mini.ps1 -Exe llama.cpp-mt-r278\mt-block-rNNN.exe -Only L1,L2,L3,L4 (~20 min);
    L5 in the night after 02.9's version passes its own list. Not timing tests.

## 17. Parts on disk, and a holder asked to load (the audit of 19 Nov, finding 10; network-core plan 4.3, M5, P40; specified 19 Nov 2026; mt-node's half built 19 Nov in v9.5p, directory-spec 15; the runner's in round 323, runner-spec 11c; mt-block's in v2.128, block-layer-spec 8e and chain-spec 23.3b)
- **The gap:** the core plan's card holds, per model, the layers loaded now, those on disk and the current load, and a missing
  piece is asked of a member that holds it on disk. Today's card has one field 6, the block loaded; nothing names a part on a
  disk, and 04.10's PAUSE waits for a loaded holder only: a unit nobody has loaded is "not available" while devices hold it on
  disk and could load it in seconds.
- **The card (mt-card.h's, tools\mt-dir: the directory helper's file, not changed here):** NEW field 20 `F_DISK`: at most 8
  entries of 26 bytes, each a part's identity as field 6 writes its block (the model's 16 bytes | first u16 | last u16 | width
  u32: 24 bytes) and the seconds a load would take (u16: the part's size over the disk's read rate the program measured; 65,535
  unknown), only the parts the owner's offer lets be loaded on an ask (below). The current load is fields 9 (free places) and
  19 (the commitment) already: no new field for it. Its checks: a length of 26 x n, n 1-8, every entry's model of 16 bytes
  nonzero, first <= last; a claim like field 6 (the head checks the identity at the greeting: I17).
- **Who writes it:** the device's own card: mt-node's published card from the program's list of its parts on disk, and in the
  lab mt-block's MT_BLOCK_CARD_OUT from NEW MT_BLOCK_DISK_PARTS=<folder> (every .gguf part there identified by
  block_identity(), as the member's own block is). A part is listed only once the program has opened and identified it.
- **The seconds a load would take (round 415; open item G.23 (e); specified 27 Nov 2026 before its code; mt-block v2.159):**
  the disk's read rate is the member's own: the size of its own file over the time its load of it took (load mode none reads
  every tensor it holds: decision 200), measured once a process, at its first load that succeeded; a part's seconds are its file's
  size over that rate, rounded up, at most 65,534. Unknown (65,535, as before) when no read was measured: a fake member (no load),
  MT_BLOCK_SHARE_WEIGHTS=1 (the load maps the file and reads nothing then), a load under 50 ms. Named: a file already in the
  system's cache loads faster than the disk reads, so the seconds are then too few (a lower figure; the next start measures
  again); the load's time includes its repack and its context's buffers, so the rate is a little under the disk's. The device's
  program (mt-node's published card) measures its own; this is the lab's card's figure. The line `CARD: MT_BLOCK_DISK_PARTS: <file>:
  layers F-L (block <8 hex>) listed, a load about S s (member-offer-spec 17)` says it (`unknown` for 65,535).
- **The owner's word:** NEW offer key `load_on_ask` (member-offer-spec 12's file; 0 or 1). **Default 0** (named, the
  network never dictates what a member does on his own device: decision 96's spirit; for the founder to change): with 0 the
  card lists no part on disk and an ask only writes advice.
- **The ask:** a head whose block PAUSEs (chain-spec 23.3) with MT_BLOCK_NODE_CTL set sends its node NEW `dir load-ask MODEL
  FIRST LAST` at the pause's start and every 60 s while paused (one line, as 19.3b's), its answer logged once (`LOADASK b%d:
  <answer> (member-offer-spec 17)`); nothing waits on it (the pause's own clock stands). The node (mt-node's half, NEW) picks
  at most 2 holders whose card's field 20 names that part, with room (field 9), of two networks when it can, and sends each
  a NEW directory message LOADASK (the part's identity, the asker's card key, an expiry of 120 s; signed by the asker's node
  key; at most one a part a minute from one asker, and a holder's node drops more). The holder's node checks the signature,
  the key its session shows as the asker (its card at the handshake), the time, the nonce, the rate and its own
  `load_on_ask`, and writes an urgent entry into the device's advice file (advice.json's `"asked"` list, directory-spec
  15.3: one entry a part, its `asked` the askers in the last 10 minutes; with `load_on_ask` 0 an ask is still written,
  marked 0, and the runner never loads it); it never loads anything itself.
  The device's program (the runner: it starts members) loads the part and starts a member for it when its owner's offer and
  room allow (decision 139: the program loads; the adviser advises); the new member's card (field 6) reaches the asker's view
  by the usual paths and 23.3's RESUMED follows.
- **The directory's state (mt-node's, directory-spec 12b's models.status):** a block with no holder loaded but N with it on
  disk is NOT_AVAILABLE, and the model's line gains `"on_disk": [[F, L, N], ...]` (directory-spec 15.4; a new field; the head may say "loading" to its user: the program's).
- **mt-block's half (built 19 Nov in v2.128: block-layer-spec 8e, chain-spec 23.3b; its tests owed):** (a) the member writes field 20 from
  MT_BLOCK_DISK_PARTS with `load_on_ask` 1; (b) the head's `dir load-ask` at a pause (a thread of its own, as 19.3b's);
  nothing else (the resume is 23.3's).
- **Failure cases:** no disk holder (the pause ends at its maximum, as today); the owner's `load_on_ask` 0 (no part listed;
  an ask writes advice only); a holder that loads after the pause ended (the next question finds it); a forged or replayed
  LOADASK (its signature and expiry; it can only write advice); an asker that floods (one a part a minute an asker, dropped
  beyond, counted in the holder's log); a field 20 that names a part the device cannot load (it never comes; that asker skips
  that key for an hour: named, the asker's own record; not built).
- **Invariants:** **DSK-I1** an ask never makes a device load what its owner's offer does not allow (advice only); **DSK-I2**
  a head asks at most 2 holders of a part a minute; **DSK-I3** field 20 names only parts the device's program opened and
  identified.
- **Tests (with mt-node's half):** mt-card's field 20 (make, show, check; a 25-byte entry refused); mt-node's LOADASK
  (signature, expiry, rate, the advice entry) on its emulated network; the suite's DK1 (a fake chain whose block 2 has no
  member, a stand-in control port that records `dir load-ask` lines: one at the PAUSED line and one 60 s later, the text after
  a member started by the case, 23.3's RESUMED); the runner's load on an advice entry (tools\run's own test).

## 18. Public or own and friends' only (O-R1; program-spec 7.2; specified 26 Nov 2026 before its code, round 382)
- **Why:** program-spec 7.2 requires of the offer file a key that says "my own computers and my friends' only" (O-R1). A
  non-sharer still serves his own chain and his friends' (decision 168 (1)); a device with `disk_as_memory` on must serve no
  stranger (decision 181); and nothing a member answers may show one owner's devices to another (decision 104). Before this
  section mt-block had no such switch (program-spec 7.2's NOT VERIFIED, now read: it had none).
- **The key:** the offer file's `"public": true|false` (section 12), **absent = true** (every offer written before it means
  what it meant). Written by the engine alone (program-spec 7.4's PRIVATE: `on` false or `disk_as_memory` true). Read with the
  rest of the offer by the watch (every 0.5 s, the file's time and size: section 14's as built), under section 14's rules: a
  damaged file keeps the last good offer (its `public` too), an older `seq` put back is ignored, a missing file changes
  nothing. A value other than the literal `true` or `false` (a number, a string, null) is read as **false**, said once
  (`OFFER: "public" is neither true nor false: read as false (member-offer-spec 18)`): a damaged value never opens the device
  to strangers (PUB-I7). The offer itself still never leaves the device (OFF-I4).
- **Whom it serves while `public` is false (the served heads):** a head that proved its device key in its greeting (MTB2-HD1,
  idv 3: member_v2 checks hsig before anything else, I23) and whose key is (a) this device's own (the same device's head runs
  with the same key file) or (b) in NEW for the member `MT_BLOCK_FRIENDS=<file>`: the engine's file of the user's own devices'
  and his friends' device keys, the same file and meaning the head already reads for its tier order (tiers-fairness-spec 7:
  "own"). A head that names no key (idv below 3; an MTB1 head under the test switch MT_BLOCK_V1) cannot be known: not served.
  - *The file:* words separated by white space; each word of 64 hex characters is a key (upper case read as lower); any other
    word is skipped, counted and said once a read (`FRIENDS: %d words that are no key skipped (member-offer-spec 18)`). Read
    at the start and again whenever its time or size changes (looked at with the offer, every 0.5 s); a file over 256 KB is
    damaged: the last good set kept, said once; a file that is there but cannot be read now (a moment's lock by another
    program, a scanner): the last good set kept, said once, read again at the next look (a friend is never dropped for a
    failed read: his session would be handed over for nothing); no variable or no file: no friend (its own key alone), said
    when `public` is false. A friend removed from the file is a stranger from the next look on (his sessions told as below).
  - *Not changed by it:* a row link (chain-spec 17.2) serves a chain one of its sessions was told by its own head (a ch not
    told is refused already), so it follows its session's head; the card (field 9 and the rest) is mt-node's to leave out of
    the public cards (below).
- **What a head it does not serve sees (PUB-I2): exactly a full member.** The join goes through every check a join meets
  (the minimum version, the giving way, its own test, the card, the line, the join proof, its head's share, its network's
  share, the newcomers' quarter, stop now, a lowering), each answering as it would; where a free place would be taken, it is
  refused as a member with every place held is: ERROR E_NO_ROOM, the words `every session of this member is in use`, the
  same header and send as a full member's. A8's preemption never runs for it. Its probe's HELLO_OK (and every HELLO_OK it
  gets) says `"free":0`, `refused_s` from the later of the member's own last refusal and its last refusal of a head it does
  not serve, and the join proof's `jd` and `jch` from the outward difficulty (below); every other field as to anyone. A
  parked session of such a head (decision 143) is refused its UNPARK as without a free place (BYE). The T_NOTICE it may get
  (below) says `"why":"lowered"`: to its head it is a lowering. Nothing it receives says "private".
- **Never its own pressure (PUB-I6):** a refusal of a head it does not serve sets none of S.t_refused (D1's pressure, A8's
  window, A9's quarter, CAP-I8's 30 s idle limit) nor A5's count of the minute: a stranger who knocks never shortens the
  owner's own idle sessions nor makes his newly installed device a refused newcomer. It moves the outward view alone: its
  clock (the HELLO_OK's `refused_s` above) and its count of the minute.
- **The outward difficulty:** once a minute with A5's own tick: while `public` is false, A5's rule (+2 when more joins were
  refused in the minute than it has places and it is full, -2 otherwise, 0 to 22 bits) taken with "full" true (to a head it
  does not serve every place is held) over the minute's refusals of both kinds; while `public` is true it equals A5's.
  `MT_BLOCK_TEST_JD` fixes both. Its change said `LOAD: the difficulty shown to heads it does not serve %d bits (%d of their
  joins and %d others refused in the minute) (member-offer-spec 18, O-R1)`. A head it does not serve pays a proof exactly
  when a full member would make it pay one. A fake member (plan 04.2) runs no A5 tick: both stay 0.
- **`public` turns false while a stranger's session runs:** at once no new place for a head it does not serve. Every 0.5 s
  while `public` is false the watch looks at the sessions in places: each whose head it does not serve is told it leaves
  the way a lowering tells a session (section 14, the next point where a member can leave without harming the conversation:
  OFF-I6): T_NOTICE `{"leave_s":N,"why":"lowered"}` (N = 120 s, decision 83; MT_BLOCK_TEST_NOTICE_S) to a head whose HELLO
  said `"notice":1`, nothing to an older head (OFF-I3); the head joins a follower in the background, hands the lead to a
  trusted follower and releases this member by BYE (the release's own path, never a fault); at the notice's end the member
  says BYE whatever happened and the head's same-step replacement covers it. A session told counts as leaving for a
  lowering (S.noticed: a lowering tells nobody else on its account); a session a lowering told already is not told twice
  (its end is the earlier of the two). A parked session of such a head (no place, between turns: decision 143) is released at
  once by its BYE, as a park's release (harmless: the head's next turn joins elsewhere). Sessions of the heads it serves are
  never touched (PUB-I3). Stop now, a lowering and the line act as before, beside it.
- **`public` turns true again:** nothing is reopened (PUB-I5): a session told keeps leaving (its BYE at its notice's end, if
  its head has not released it before); new joins of every head are taken again.
- **The member's own lines** (its log, the owner's; never a head's key):
  - `OFFER: public false: only its own and its friends' heads are served (%zu friends' keys and its own) (member-offer-spec 18,
    O-R1)`; `OFFER: public: every head is served again; a session told it leaves stays told (member-offer-spec 18, O-R1)`;
    at the start, `OFFER: public false at the start: ...` the same.
  - `PRIVATE session %d: its head is not its owner's nor a friend's: told by notice it leaves in %d s (member-offer-spec 18,
    O-R1)`; `PRIVATE session %d: ... it leaves at its notice's end, %d s (its head said no notice, or a lowering told it)`;
    `PRIVATE: the notice ended: %zu sessions told goodbye`; `PARK session %d: released after %.0f s in RAM (its head is not
    its owner's nor a friend's: member-offer-spec 18, O-R1)`; `UNPARK session %d refused: its head is not its owner's nor a
    friend's (member-offer-spec 18): released`.
  - **The count:** `private_refused` (u64, since the start): every join of a head it does not serve that it refused for that
    (the final "in use"), an MTB1 head's connection closed for it, and an UNPARK refused for it. No line a refusal (a flood
    never fills the log); once a minute in which it rose: `PRIVATE: %llu joins refused in the minute, private_refused=%llu
    (heads that are not its owner's nor his friends', told as a full member's) (member-offer-spec 18, O-R1)`. The engine
    reads it there (program-spec 7.4's PRIVATE row: why the device shares less).
- **mt-node's half (round 384, mt-node v9.6l; directory-spec 10.10, link-path-spec 19a's note; specified before its code):**
  mt-node reads `public` from the same file by this section's rule (PRV-I4). With `public` false its published cards go to no
  swarm (no JOIN, no gossip, no meeting point, no Q, no stranger's WHO answered with them), its relay serves no one (8d's OFF,
  `private`), and its link partners by key, its owner's devices and his friends (program-spec 10.4, 10.7), still get its card
  in the answer to their WHO (the friends' path, as far as mt-node goes: no head's view takes it yet, directory-spec 10.10 (3),
  named and owed). Before v9.6l a private device's card could still bring strangers' joins;
  this section answers them as a full member, so nothing was served, but the card was seen: named, closed by v9.6l.
- **mt-node's friends' path (round 385, mt-node v9.6m; directory-spec 10.11):** mt-node reads this section's friends file too,
  `--friends FILE` (the profile's `{friends_file}`), by the rule above (mt-block's code copied: FR-I1), so the keys the member
  serves are the keys whose heads can find it: a private device and each trusted device keep a sealed record for each other on
  the DHT, a trusted head dials it, proves its device key over that session (FHELLO), and takes its cards (FCARD) straight into
  its view with a route. The device's own devices count only through the file (the engine's device.list, owed with N-R3): an
  OWNQ proof is not trust (directory-spec 10.11's reasons).
- **The head's side: its reach (round 450; block-layer-spec 7z's `choose`, HS-O1, HS-I23):** a head that finds its members by their
  cards reads the same friends file (MT_BLOCK_FRIENDS, the profile's `{friends_file}`) by this section's rule (friends_parse and
  friends_look, the member's own code) to know whom it may join: reach `mine` the cards of this device's key and of the owner's devices
  proven by their route's OWN (directory-spec 3b.2); reach `friends` those and the file's keys; never another. The two programs read one
  file by one rule: a private member serves the heads of its file's keys (its own aside), a head joins the members of its file's keys.
  A friendship serves both ways only when each device's file names the other (the program's FRIEND, program-spec 10.7, writes both); a
  one-sided entry: the friend's private member answers the head's join as a full member (PUB-I2) and the head takes its next candidate
  (chain-spec 19.3c). A key taken out of the file is no candidate from the head's next read of its cards, and a member of it serving is
  released at the end of the step that saw it once another member serves its block, the lead too (HS-I25, round 451), its block's last
  too (round 461: its block then pauses for one within the reach), and before the next turn's step when its departure is read between
  turns (round 461); its key is kept out for the rest of the conversation (round 452).
- **Failure cases:**

| case | what is seen | what the member does |
|---|---|---|
| `public` absent | the offer | public (every offer before this section) |
| `public` neither true nor false | the offer | read as false, said once (PUB-I7) |
| the offer file damaged, or missing later | parse fails / open fails | the last good offer kept, its `public` too (section 14) |
| an older `seq` put back | its seq | ignored, its `public` too |
| `public` false at the start | the start's offer | no stranger from the first join |
| MT_BLOCK_FRIENDS absent, or no file | open fails | its own key alone, said when `public` is false |
| the friends file over 256 KB | its size | damaged: the last good set kept, said once |
| the friends file there but not readable now | open fails | the last good set kept, said once; read again at the next look |
| a word that is no key | the read | skipped, counted, said once a read |
| a friend removed mid-session | the file read again | a stranger from then on: told at the next look (0.5 s) |
| a forged `hkey` (a friend's key, no secret) | hsig fails | ERROR "no identity" (I23), before any of this |
| an unnamed head (idv below 3) | no key | not served: a full member's refusal |
| an MTB1 head (MT_BLOCK_V1, a test switch) | no key | its connection closed, as when full |
| a stranger's probe | HELLO_OK | free 0, the outward refused_s and jd |
| a stranger's parked session | the watch | released at once by its BYE |
| a stranger's UNPARK in the same half second | slot_restore | refused as without a free place (BYE) |
| T_NOTICE to a head that left | its send fails | the session ends as today |
| an older head (no `"notice":1`) | its HELLO | nothing sent; BYE at the notice's end; the head's same-step replacement |
| `public` false, true, false within a notice | three reads | a session told stays told; nothing told twice |
| a lowering and `public` false together | both | each session told once; it leaves at the earlier end |
| a stranger floods the door | many joins | each refused as a full member's; no line each; the outward difficulty rises |

- **Invariants:** **PUB-I1** while `public` is false no head outside its own key and MT_BLOCK_FRIENDS's keys is given a
  place, and none keeps one past its notice's end + 1 s; **PUB-I2** what a head it does not serve receives is what a full
  member sends: the refusal's type, code and words byte for byte, `free` 0, a notice's why `lowered`; no field of any
  answer says the device is private (decision 104); **PUB-I3** a served head's session is never told, cut or ended by
  `public`; **PUB-I4** a stranger's session ends only through the notice (the head's release, or the notice's end BYE):
  no word of its answer changes (OFF-I6); **PUB-I5** `public` true again reopens nothing that was told; **PUB-I6** a
  refusal of a head it does not serve is never the member's own pressure; **PUB-I7** a value of `public` other than true
  reads as false.
- **Tests:** the selftest's line `(round 382): public read (true, false, absent, a number, a string, null, "truex"); the friends
  file's words (64 hex either case, junk skipped, over 256 KB damaged); the served head (its own key, a friend's, a stranger,
  an unnamed head); A5's rule for the outward difficulty ok`; tools\mt-block\suite\test_public.py (fake members, the mini
  35B's head on the CPU, every process under memguard's guard): P1 a stranger's join at a private member refused with the
  bytes a full member sends a second head (type, code, words), its probe free 0 where a friend's says the member's free
  places, its refused_s after the refusal under 5 s as the full member's; an unnamed head refused alike; P2 a real head with the member's
  own key file and one whose key is in MT_BLOCK_FRIENDS served, their text the public reference's; a stranger's head refused
  (`every session of this member is in use` in its log), no JOIN in the member's log for it; P3 two members (A, whose offer
  turns `public` false at the answer's step about 10, and B, public) and two heads at once (a friend's on A, a stranger's on
  A and B): the stranger's head logs A's notice, hands over and releases A, its text the reference's; the friend's head no
  notice, its text the reference's; A's PRIVATE session line names one session; P4 `public` true again after P3's notice:
  that session still leaves, a new stranger's join is served; P5 a stranger's head with MT_BLOCK_TEST_NO_NOTICE=1 and
  MT_BLOCK_TEST_NOTICE_S=8: no T_NOTICE, A's BYE at 8 s, B leads, the text the reference's; P6 a stranger's parked session
  (a turns file with MT_BLOCK_TURN_GAP_MS and the park in RAM): released at once, the next turn served by B, the text the
  reference's; P7 `"public": 0` read as false (a stranger refused); a friends file with a junk word (skipped, counted, the
  friend served); P8 a friend removed from the file mid-answer: his session told at the next look; P9 the friends file
  changed while another program holds it open with no sharing (2 s) mid-answer: the line "cannot be read now", the friend's
  session not told, the file read once it is free. About 20 min; P3, P5, P6, P8 and P9 depend on where the change falls in
  an answer: they count after ten passes (`--passes 10`).

## 19. The device's own head: always a place (LA-R2; program-spec 56; round 389; specified 27 Nov 2026 before its code)
- **Why:** the offer's `places`, a lowering (section 14) and `stop_now` are what the owner gives the network (P1: the network
  never dictates what a member does on its own device). Before this section they refused his own question too: a join took a
  place only while `stop_now` was false and the places used were under `places` (mt-block.cpp:4868 and 4899 at 6d89a77), so a
  computer that shares and whose owner paused it (program-spec 7.4's OWNER), or whose places 7.4 lowers to 0 (BATTERY, HOURS,
  BUSY, FULL_SCREEN), refused the question of its own owner (program-spec 56, LA-R2).
- **Its own head:** a head whose greeting proved (idv 3, hsig checked before anything else: I23) the member's own key, the key
  of MT_BLOCK_KEY_FILE (the same device's head runs with the same key file: section 18 (a)). A friend's key and the owner's other
  devices' keys are other heads to this member: each device does its own work, and their asking can go to the network. An
  unnamed head (idv below 3) or an MTB1 head is never its own. Loopback is not asked: every head through the link's forwarded
  TCP comes from 127.0.0.1 too (peer_net's "link"), so only the key tells; the key file stays on its device (a data folder
  copied to a second computer makes that computer's head this member's own too: named, the same owner's).
- **What its own head's join passes (OWN-I1):** the offer's places (0 too), a lowering, stop now, the newcomers' quarter (A9),
  its network's share (A2), the join proof (A5: none asked of it, and its HELLO_OK carries no `jd`), the line's commitment
  (section 16; since round 393 its session's bytes are not counted in the line's day either: they cross no line, its head being on
  the same device; the ring's row links to other members are counted as every link's), and the wait for
  the device's own head for the card (CB-I2: it is that head). What it still meets, as every join: the greeting, the model and
  slice, the minimum version, the conversation's id, the giving way (G1, round 284: the member has left the device to its
  owner's other programs; the head goes to its other members), its own test (OWN-I3 of plan 06.2: a member whose test failed
  serves nobody), its head's share (I17, MT_BLOCK_PER_HEAD), the takeover of its own conversation, and a context being made
  again (refused "its places are being changed (its owner's offer)": a remake runs only while no session is open, seconds).
- **Its place (OWN-I2):** one of the places the member's context holds (g_places_ctx, at least 1: a lowering to 0 makes the
  context again for 1, section 14's freeing). A free one if any. Else the newest session of another head (the latest join; a
  session of an MTB1 head excepted, it reads no ERROR) is ended for it: ERROR PREEMPTED to that head with the words `preempted:
  come back after 60 s (member-offer-spec 19)` (nothing that names the owner: decision 104), its place taken as A8 takes one (the
  victim's session sees its cut flag, ends and frees the place; waited for 3 s). That head counts PREEMPTED as it counts NO_ROOM
  (gone(..., 4): never a fault, CAP-I10) and goes on with its other members in the same step, so no word of its answer changes
  (I1, OFF-I6); a head with no other member for the block loses that answer (the owner first: P1, named). A parked session
  holds no place and is not touched. With no other head's session to end (every place its own head's), refused `every session
  of this member is in use`, never its pressure (D1).
- **Not the network's (OWN-I3):** its own head's places never count as the network's. The network may take `places` less the
  network's used, and no more than the context's free places: the card's free count, another head's HELLO_OK `free`, FULL
  (capacity-spec A1), A5's "under load", A8, A9, the lowering's count and its notice (section 14), the notice's end and the
  paging cap (14b) read the network's places alone. A refusal of its own head is never the member's pressure.
- **Untouched by the offer (OWN-I4):** a lowering never tells its own head's session (OFF-I2 reads: no more sessions of other
  heads than the new number past the notice); stop now's goodbyes and cut spare it (OFF-I1 reads: every session of another head
  ends within 1 s), and its steps go on being computed and sent past stop now (the star's loop and the ring's); A8 never ends it;
  its parked session is never released by stop now, and its UNPARK takes a free place past places and stop now (none free: as
  without a free place, BYE; its head's next turn joins, which may end another head's session as above). It ends as any session
  ends: its end, its idle limit, the giving way's goodbye (G2), the member's exit.
- **HELLO_OK to its own head:** `free` the context's free places, or 1 when none is free and another head's session holds a
  place; 0 while the member gives way, its own test failed or its context is being made again; no `jd`; every other field as to
  anyone. To another head, `free` the network's (above).
- **The member's lines:** after the JOIN line, `OWN: session %d: its own device's head, served past the offer (%s)
  (member-offer-spec 19)` when it passed any of them (`places N`, `stop now`, `lowering`), else the JOIN line alone;
  `OWN: session %d of another head preempted for its own device's head (member-offer-spec 19)`; the stop's `OFFER: stop now:
  every session of other heads told goodbye; %d of its own device's head kept (OFF-I1, member-offer-spec 19)` (with none kept, the
  line as before: `OFFER: stop now: every session told goodbye (OFF-I1)`).
- **Failure cases:**

| case | what is seen | what the member does |
|---|---|---|
| its own head while `places` is 0 | its key, the offer | a free place of the context (1 at least) |
| its own head while stop now | its key | served; its steps computed and sent |
| stop now while its own head's session runs | the watch | other heads' sessions told goodbye or cut; its own kept |
| a lowering while its own head's session runs | the watch | it is neither counted nor told |
| every place held by other heads | its own head's join | the newest other head's session PREEMPTED, its place taken within 3 s |
| every place held by its own head | its join | I17's share first; else `every session of this member is in use`, no pressure |
| the preempted session's place not freed in 3 s | the wait | refused `every session of this member is in use` (the head tries again) |
| a forged own key (no secret) | hsig fails | ERROR "no identity" (I23), before any of this |
| a friend's head, or the owner's other device | its key | another head: the offer applies |
| an unnamed or an MTB1 head | no key | another head |
| its own head while giving way | G1 | refused "giving way to its owner's programs" (as before) |
| its own head after its own test failed | OWN-I3 | refused "its own test failed" (as before) |
| its own head while its context is made again | g_remaking | refused "its places are being changed (its owner's offer)" |
| its own test holds the context's one place | its HELLO_OK | `free` 0 for its seconds (no session to end); the head's next probe |
| its own head's answer on a metered member | the line's day | its session's bytes not counted (round 393); another head's counted |
| its own head's parked session at stop now | the stop | kept; its UNPARK past stop now |
| its own head's UNPARK with no free place | slot_restore | BYE (its next turn joins again) |

- **Invariants:** **OWN-I1** its own head's join is never refused for `places`, a lowering, stop now, A2, A9, A5 or the line;
  **OWN-I2** while its context holds a place that is not its own head's, its own head's join gets one (a free place, else the
  newest other head's, ended by PREEMPTED); **OWN-I3** its own head's places never count as the network's, and the network is
  never offered more places than the context has free; **OWN-I4** stop now, a lowering and A8 never end, tell or cut its own
  head's session; **OWN-I5** no answer to another head says a place went to the owner (the PREEMPTED words are neutral; its
  `free` is the network's count); **OWN-I6** only a head that proved the member's own key passes anything here (I23 first).
- **Tests:** the selftest's line `(round 389)`: its own key (its own, a friend's, a stranger's, an unnamed head), the network's
  free places with its own head's places beside them (places 2 of a context of 2, one its own and one another's: 0; places 0 of
  a context of 1, none held: the network 0, its own head 1), the victim (the newest other head's; none when every place is its
  own head's; an MTB1 session never). tools\mt-block\suite\test_own.py (members of the mini's layers 25 on: fake ones for W1, W4,
  W7 and W8, real ones on the CPU for W2, W3, W5 and W6, since a fake member acts on no offer read after its start; its head on
  the CPU; every process under memguard's guard): W1 the offer's places 0: its own head's raw join served, a stranger's refused
  `every session of this member is in use`, the probes' free 1 and 0, no `jd` to its own; W2 stop now at the start: its own
  head (a real head with the member's key file) served, its text the reference's; a stranger's join refused "its owner stopped
  it (stop now)"; W3 stop now mid-answer at A (places 2): a stranger's head on A and B told goodbye at A within 1 s and its text
  the reference's (B), its own head's on A not, its text the reference's, the stop's line names 1 kept; W4 A's one place held by
  a stranger's head (A and B): its own head joins A, the OWN line, the stranger's head goes on with B, both texts the
  reference's; W5 a lowering to 0 mid-answer of its own head: no notice to it, its text the reference's; W6 its own head parked
  between two turns, stop now in the gap: its UNPARK at A, both turns the reference's; W7 a forged own key: "no identity"; W8
  (LA-R1) a member with an empty MT_BLOCK_CARD_OUT writes no card and says no CARD line, one with a path writes its card. W3,
  W4, W5 and W6 depend on where the change falls in an answer: ten passes (`--passes 10`). W9 (round 393) a real member metered
  (month_mb 1000): its own head's answer leaves its line's day at 0.00 MB (its LINE session line), a stranger's head's answer after
  it raises it; on v2.145 (`--old-exe`) its own head's answer counted (the measure).

## 20. Draft 1 made exact (open item A.16; round 511; specified 28 Nov 2026 before its code)
- **Why:** sections 3-9 are draft 1 (14 Nov); sections 12-19 built most of it, piece by piece, and the open item still read "the
  design goes with the directory in phase 4". This section says where each part of the draft stands, and specifies what was left
  of the member's half: four of the offer file's dials that mt-block reads (round 05.2's `OFFER:` line prints them) and never
  applied.

### 20.1 Draft 1, part by part
| Draft 1 | Where it stands |
|---|---|
| P1 stop now at once | built: 14's stop now (OFF-I1, v2.115), the program's quit |
| P2 measured, not declared | built: the heads choose by their own measures (D-R3, tiers-fairness-spec 7) and by field 19's commitment, never the offer (OFF-I4) |
| P3 only useful capacity | built: the adviser (7's exact rule; directory-spec 12b, mt-node v9.5l) |
| P4 no change breaks an answer | built for places (14's notice, OFF-I2, OFF-I6); for the dials of 20.2-20.4 by the same notice (OFF-I10) |
| P5 rate and hysteresis | built: a raise not before 10 min (14 (2)); a lowering at once; Auto's 5 minutes of free room: the planner's (15, the program's) |
| 3 compute: the card's share | specified: card_mb (20.2) |
| 3 compute: a power cap | decided, not offered: setting a card's power limit needs the system's administrator rights, which the network's program never asks (CLAUDE.md's rule for the lab, the program's for every member); a temperature ceiling (the program's condition) covers its purpose |
| 3 compute: "leave the card alone" | the program's: it starts the member with MT_BLOCK_CPU_ONLY=1 (block-layer-spec 8c, CB-I4; Windows built, macOS and Linux G.35 (a)); mt-block cannot move loaded weights off the card live, so no key of the file says it |
| 3 compute: threads | specified: NEW "threads" (20.4) |
| 3 memory: RAM given | specified: ram_mb (20.2) |
| 3 storage: GB for shards | the runner's and the directory's (section 17, runner-spec 11c; a part downloaded only with the owner's yes, decision 84 Q4); not mt-block's |
| 3 network: upload and download caps | mt-node's: up_kbit paces the link's sends (link-spec's, the mt-node lane's; named, owed there), and the card's measured uplink (field 8) is the lower of the measure and up_kbit; mt-block's bytes all go through the node |
| 3 network: a monthly cap | built: section 16 (month_mb, metered; LINE lines, W9) |
| 3 time and conditions | the program's: it writes stop_now or lowers places when one fires (section 12's hook) |
| 3 roles allowed | specified for "block" and "verifier" (20.3); relay and directory are mt-node's |
| 3 Auto | the planner's (section 15, INV-24; the program runs it) |
| 4 three levels | built: the offer (the file, OFF-I4), the measured (fields 8, 9), the commitment (field 19, section 13) |
| 5 raising: measure, advise, probation, commit | measure: 14 (1)'s room check and the context's measure at its remake (the PLACES line); no role benchmark: a place more does not change a step's speed, and every head measures every step (decided); advise: 7; probation: dropped (decision 84 Q5), "leads only after matching answers" is each head's record (I22's 50 clean checks); commit: field 19 |
| 6 lowering: at once, within the notice; shards | built for places (14); for the dials of 20.2-20.4 the same; shards: section 17 and the runner's |
| 7 the adviser | built (7's exact rule) |
| 8 broken commitments | built: the head's flap record (block-layer-spec B.15, FL-I1, FL-I2: never a ban) |
| 9 states | built: field 19's OFFERED, COMMITTED, LOWERING (13); GONE is a card that is not renewed |

### 20.2 The memory given: card_mb and ram_mb (the member's half; NEW)
- **The figures** (each measured once at the member's start, after its load and its context): **W**, its weights' memory where they
  are (on the card: the adapter's dedicated use after the load less before it, block-layer-spec 8c's counter; on the CPU: its slice's
  tensors' bytes, read from the GGUF, mapped or read: a mapped share is still memory, 00-guide's rule); **p**, the MB a place (the
  PLACES line's, its fixed part shared out: block-layer-spec 8). A figure not measured (the counter unreadable, a fake member): the
  dial is applied on the places alone, said once: `OFFER: card_mb (or ram_mb) not applied: its weights' memory not measured
  (member-offer-spec 20.2)`.
- **card_mb > 0, a member on the card:** the places it may hold, A_card = floor((card_mb - W) / p), at least 0; **ram_mb > 0:** on a
  CPU member A_ram = floor((ram_mb - W) / p); on a card member ram_mb bounds its parked states (25's park in RAM: a park whose state
  would bring the session states held in RAM over ram_mb is refused, said, and the session's place kept on the card as before the
  park). 0 = "what is free": today's rules alone (the room check, the paging watch).
- **The member's places** = the least of the offer's (or places_runs'), A_card or A_ram, and the paging watch's cap (14b): one rule,
  every source lowering through section 14 (a lowering by notice, never a cut: OFF-I10; a raise by 14 (1)-(3), its 10-minute rule
  included). Each change says `OFFER: card %lld MB: %d places (its weights %.0f MB, a place %.0f MB) (member-offer-spec 20.2)` (or
  `RAM`).
- **A dial under its weights and one place** (A = 0): no place; `OFFER: card %lld MB holds no place (its weights %.0f MB, a place
  %.0f MB): no place until it is raised (member-offer-spec 20.2)`; the member stays up with field 9 at 0 free places and field 19
  LOWERING then COMMITTED at 0; it never unloads its weights by itself (the program's planner restarts it elsewhere if it wants:
  section 15). A raise of the dial gives its places back by 14's raising.

### 20.3 Roles (the member's half; NEW)
- `roles` present and not empty, without `block` (a comma list, compared whole word, case as written): the member offers no place
  (places 0 by the same path as 20.2: running sessions handed over by notice, no new join: ERROR(NO_ROOM) "its owner's offer gives
  no block role"); `OFFER: roles %s: no block role: no place (member-offer-spec 20.3)`. Absent or empty: every role (today's).
- **verifier** is not separate (decided under decision 246): a checker computes the same block as a follower and is joined as one
  (I15, I21's draw); a member cannot tell a checker's session from a follower's, and a refusal it could make would itself be a tell
  (integrity-spec's T4). A list with `verifier` and without `block` is read as having no block role (no place), said.

### 20.4 Threads (NEW key)
- NEW offer key `"threads": n` (an integer 0-256; 0 or absent: the member's default, today's). The member's compute threads =
  min(n, the device's logical processors), applied live by llama_set_n_threads on its context between two messages (never while one
  is computed), said `OFFER: threads %d (member-offer-spec 20.4)`. A value out of range or not an integer: read as absent, said once.
  Its step times change with it; the heads see them in their own measures (D-R3); its card's field 8 is measured again at its next
  card (the own test's figures are the start's: named).

### 20.5 Failure cases, invariants, tests
- **Failure cases:** a dial below the weights (20.2: no place); a figure not measured (the dial on places alone, said); a dial
  raised while sessions run (14's raise: applied when idle); a dial that flaps (each lowering at once, each raise behind the
  10-minute rule: 8's rate); a damaged file (14: the last good offer kept); threads 0 or above the processors (the default, or the
  processors); a park refused by ram_mb (the place kept on the card: the head sees no park line from it; 23.6's BYE park after
  MT_BLOCK_PARK_S as for a member that does not park).
- **OFF-I9:** a member never takes a join that would bring its places in use above the least of its dials' places (20.2-20.3).
- **OFF-I10:** a dial lowered never cuts an answer: every session above the new places is handed over by T_NOTICE (OFF-I2's path).
- **OFF-I11:** a member whose roles give no block role holds no place after its notice ends.
- **OFF-I12:** a member's parked states in RAM never pass ram_mb (when given).
- **Tests (run_suite.py, fake and real members; with the code):** O8 a real member on the CPU (CUDA_VISIBLE_DEVICES=-1) with
  ram_mb set to its weights plus two places' MB: its OFFER line says 2 places, a third join refused NO_ROOM; O9 ram_mb lowered to
  its weights plus one place while two sessions run: one T_NOTICE "lowered", one session handed over, both texts unchanged; O10
  ram_mb under its weights: "holds no place", no join, the member still up; O11 roles "relay,verifier": no join, the line; O12
  threads 1 then 4 (a real member, CPU): its step times rise then fall, both texts the same; O13 a card member's park over ram_mb
  refused (MT_BLOCK_TEST_FREE_MB-style switch NEW MT_BLOCK_TEST_W_MB, a test switch: W given), the next turn's text the reference's.
  The selftest's line `(round 5xx: member-offer-spec 20): the dials' places (card 6,000 W 5,000 p 300: 3; under W+p: 0; roles
  without block: 0; threads 0, 300, 2.5 read as the default; the least of four sources) ok`.

### 20.6 Decided (under decision 246; round 511)
- (1) No power cap among the dials (it needs administrator rights; a temperature ceiling serves the owner instead).
- (2) No "leave the card alone" key: the program restarts the member CPU-only (weights cannot move live).
- (3) No role benchmark at a raise: the room check and the context's measure are the raise's measure; speed is the heads'.
- (4) `verifier` is not a role of its own for mt-block (a checker is a follower; a refusal would tell).
- (5) A dial under the weights leaves the member up with no place rather than unloading it (P1: the owner's program decides).
- (6) up_kbit is mt-node's to pace (named for the mt-node lane: link-spec's section on the offer, not this lane's file).
