# Speed tiers and a fair share of the work: specification (draft 1, 14 Nov 2026; decision 86)

## ملخص بالعربي
- **4 مستويات سرعة:**
  - **أقصى سرعة:** جهاز واحد شايل الموديل كله، داتاسنتر أو أقوى جهاز.
  - **سريع:** سلسلة من جهاز أو اتنين.
  - **متوسط:** خليط.
  - **بطيء:** أجهزة ضعيفة متجمعة.
- **المستخدم بياخد سرعة المستوى اللي اختاره، ومحدش ينزّله لمستوى أقل من غير ما يختار.**
- **العدل بين الأجهزة:**
  1. جوه المستوى، الشغل بيتوزع بالقرعة على كل اللي عدّى حد السرعة، مش للأسرع.
  2. في السريع والمتوسط والبطيء، أجهزة البيوت الأول، والداتاسنتر ياخد بس اللي زاد عنهم.
  3. في أقصى سرعة، الكل بيتنافس عادي.
  4. سقف لكل مشغّل (شركة أو شبكة واحدة): اللي واخد 15% أو أكتر من أماكن مستوى في منطقة بييجي دوره بعد الباقيين. السقف ده ترتيب، مش رفض: لو مفيش حد غيره عنده مكان، بياخد الطلب. عمر ما حد هيستنى وفيه مكان فاضي يقدر يخدمه.
  5. الجهاز القوي ياخد شغل مستوى أقل بس لما المستوى ده نفسه يكون مزحوم، وبتمن المستوى ده.
  6. المكسب على حسب المستوى، مش على حسب السرعة.
- **الأسعار:** متغيرة مع الضغط، ودي بتاعة الاقتصاد ومش في المستند ده. المستند ده بيحدد مين ياخد الشغل.
- **قبل الكود:** محاكي بيقيس كام في المية من الشغل بيروح لأجهزة البيوت لما الداتاسنترات يبقوا نص القدرة، بكل قاعدة لوحدها.

## 1. Scope
- **Covered:** how a request of a tier finds its members, and how the work of each tier is shared among the members able to do it.
- **Not covered:** the prices and the payments (the economy, the founder's own).

## 2. The tiers (the 122B; the bars are assumptions until measured)
| Tier | Chain | The bar (measured words per second for one user) | Who can serve it |
|---|---|---|---|
| Max | 1 device holding the whole model | at least 40 | a data center's node, the strongest home devices |
| Fast | 1-2 | at least 20 | strong home devices (and higher) |
| Medium | up to 4 | at least 8 | ordinary devices (and higher) |
| Slow | any | at least 2 | any device (and higher) |
- **Measured, not claimed:** a member's tier is the highest whose bar its measured speed meets. The speed is measured by heads (the directory's D-R3), and a member below its tier's bar for a day is moved down.
- **A request names its tier.** It is served at that tier or not at all. When its tier has no room, the person gets the wait (the capacity spec's A3), and may choose a lower tier.

## 3. Rules of the share
- **With the economy's protocol (economy-protocol-spec 3.4, 6.2; noted in round 588):** R5 holds except in OWN ONLY, where own and friends' devices serve at any speed (decision 168 (3); mixed chains keep R5); R6: the tier rides in every count (3.4); T-I4: except OWN ONLY.
- **R1, chance within a tier:** among the members of a tier with a free place, a head draws at random, weighted by free places. Two choices, as in the capacity spec's A6, then the one with more room. Being faster than the bar buys no more work.
- **R2, homes first below Max:** in Fast, Medium and Slow, members on residential networks are drawn first. Members on hosting networks (data centers: their ASNs are public, classified by the directory) are drawn only when no residential member of that tier has room. In Max, everyone is drawn alike.
- **R3, the operator cap, as a priority, never a refusal (the founder, 22:50):** an operator holding 15% or more of a tier's places in use in a region is drawn after the others, not instead of them. An operator is an ASN, a declared organization, or one network block (a /24, a /48).
  - When nobody else has room, it takes the request. No one who wants to use the network is told no while a place that can serve it is free.
- **R0, no idle place while someone waits:** R2, R3 and R4 only order the choice. A request never waits while a member able to serve its tier has a free place: the help from above (R4) begins with the first request that waits.
- **R4, help from above, only under pressure:** a member of a higher tier takes a lower tier's request only when that lower tier is under pressure in the region: requests waiting, or a join refused in the last 60 s. It is paid the lower tier's price.
  - *Not whenever it is idle (the founder's first form):* then data centers would take the homes' work in every quiet hour, the very monopoly this spec prevents.
- **R5, never down:** a request is never served by a lower tier than it asked.
- **R6, by tier, not by speed:** a member earns the price of the tier of the request it served, whatever its own tier.

## 4. Invariants (checked by the simulation of section 6)
- **T-I1:** with no pressure, every residential member's share of its tier's work is within ±30% of its share of the tier's places.
- **T-I2:** with hosting operators at half of all places, residential members still do at least 80% of the Fast, Medium and Slow work they have places for.
- **T-I3:** an operator above 15% of a tier's places in use in a region gets a new request only when no member under its share has room.
- **T-I7 (R0):** no request waits while a member able to serve it has a free place, sampled every 30 s.
- **T-I4:** no request is served below its tier. Every request served from above is paid at its own tier.
- **T-I5:** under pressure in a lower tier, help from above cuts its waits at least in half against no help.
- **T-I6 (reported):** the share data centers take when they pose as homes (residential proxies). The target: under a quarter of the residential tiers' work, with disguised capacity at half.

## 5. Failure cases
- **A data center claims to be a home:** its ASN gives it away unless it uses residential proxies.
  - Then R3's network-block cap and the identity weight (the directory's D-R4) bound it.
  - Its share is measured (T-I6), not assumed away.
- **A member claims a higher tier:** its measured speed decides (D-R3). A head that sees it miss the bar drops it at once (the block layer's I4) and reports it to the swarm.
- **A tier empty in a region:** the request waits with an estimate, or takes another region's chain if the latency budget allows, or the person chooses a lower tier.
- **Help from above starves the higher tier:** a higher-tier member keeps the places its own tier is using. It helps only with places free in its own tier, and a lease ends the help when its tier needs the place back (60 s).

## 6. Before any code: the simulation (tools\chain-sim\tiersim.py)
- **The members:** residential devices of three strengths, the strongest home devices able to hold the whole model, and data-center nodes. Their shares are set per run.
- **The demand:** an evening curve over the four tiers.
- **The variants:**
  - the allocation: fastest-wins, random, random with the cap, homes first with the cap;
  - help from above: none, whenever idle, only under pressure;
  - data centers posing as homes.
- **It reports:** the share of each tier's work and earnings by class, the residential members' spread (its Gini), the waits by tier, and T-I1 to T-I6.

## 7. The tier table of a model (28.1; plan 05's round 05.5; specified 17 Nov, not yet built)
- **First, the verdict:** round 200's seeds against its four registered predictions; the founder is told the share the
  homes earned with data centers at half the places (his question of decision 86). If homefirst+pressure misses T-I2
  (80%) or T-I7, say so and stop: the rules change in the spec before any code.
  - *The verdict (round 551, 28 Nov 2026; results\r550-r569\r200, 48 runs at 20,000 homes, seeds 1-3, on tiersim's
    speed-only change r551, its outputs proved the registered code's byte for byte; read by experiments\r551-verdict.py; T-I2
    read, before the runs, as the Slow, Medium and Fast work the homes had places for: that work less the place-seconds a
    data center took while a home able to serve the request had room):* homefirst+pressure with data centers at half the
    places holds T-I2 (1.0 at every seed, by the order's construction; 0.873-0.876 by the strict reading that counts the
    peak's work beyond the homes' places) and T-I7 (0 samples with a request waiting while a member able to serve had
    room); the homes earned 65.9-66.2% (Gini 0.37), at 30% data centers 67.7-67.9%. Round 200's predictions: (1), (2), (3)
    met at every seed (random+idle: the homes 37.1-37.2%; no help from above: about 105,000 left in 3 hours while data
    centers had room); (4) missed in its first half: data centers posing as homes did 17.5-17.8% of the work (at most 16.5%
    of the Slow, Medium and Fast work), under T-I6's quarter; the age weight cut it to 16.4-16.7%. **The gate opens:** the
    head's order (sections 8-9, mt-block v2.46) needs no rule changed first. Named: posing as homes, data centers take 16% of
    the lower tiers' work while a true home has room (R2 cannot tell them; T-I2 by the same reading 0.836-0.844).
- **The tier table (28.1: every model its own conditions):** in the model's release metadata (05.9's targets, field
  `tiers`), until then a file `MT_BLOCK_TIERS=<path>` (NEW): `{"model":"<hash>","tiers":[{"name":"max","bar_wps":40,
  "len_max":1},{"name":"fast","bar_wps":20,"len_max":2},{"name":"medium","bar_wps":8,"len_max":4},{"name":"slow",
  "bar_wps":2,"len_max":0}]}` (the 122B's draft bars, assumptions until measured; len_max 0 = any). The price of a tier
  is the economy's named parameter `TIER-PRICE(model, tier, pressure)`: no field for it here.
- **The request's tier:** `MT_BLOCK_TIER=max|fast|medium|slow` (NEW; default: none, today's behaviour). The app's
  choice is the program's; the head only obeys it.
- **A candidate can serve tier T** when the head's own measure says so (D-R3): `expected(c) <= 1000 / bar_T - h`, h =
  the head's own measured ms a step (its own layers, MTP, the output). For a chain of several blocks the sum is plan
  04.6's (the same bar, the chain's measured total).

## 8. The head's order (05.5)
- **The head's order** (NEW `tier_order`, applied to the free pool before join_best and before the WANT loop's pool):
  (0) R5: drop candidates that cannot serve T; (1) R7: the user's own devices and his friends' (card field 13's owner
  key equal to the user's, or in his friends list: plan 03.11) first; (2) R2: residential before hosting (the hosting
  ASN list is a download, the founder's: until it exists every candidate is "residential", named); (3) R3: an operator
  (the head's NET of the candidate: /24 or /48 as 03.2 names it) holding 15% or more of this head's in-use places of
  tier T in its region last; (4) R1 within a group: two candidates drawn at random weighted by free places (card field
  9), the one with more room taken; a tie in room: the first drawn (round 340, decision 180 (11); "then the faster"
  before it, which against R1's "being faster than the bar buys no more work" gave the fastest of a drawn pair the work
  always and the slowest never: round 338's T2, four equal members of one PC first 10, 6, 4 and 0 times of 20, by their
  measuring noise). (5) R4: a candidate whose measure also meets the next tier up is
  "above" T; it is drawn only when T is under pressure in the head's view (no candidate of T alone with room, or
  PRESSURE's refusals from the last 60 s among them); R0: a request never waits while any candidate that can serve T
  has room. (6) R0 in the order (round 340, decision 180 (12)): a candidate that said it has no free place comes after
  every one with room, whatever its group, each part in its order (it would refuse, and the request would wait for it).
  (4b) R8 (round 498, open item G.20 (b); mt-block v2.178; named R8 in round 963, mt-block v2.234: R6 is the receipt's rule): within
  each group, a candidate whose route is a relay's (its card's `.route` through a relay, directory-spec 10.7: a hop's last resort)
  comes after the group's direct ones, each part drawn by (4)'s rule; (6) still puts every candidate with room before every one
  without. **TIER-I10:** a relayed candidate is ordered before a direct one of its group only when that direct one has no free
  place (R0). Tests: the selftest's line `(round 498)`.
- **Failure cases:** no candidate can serve T (the wait with the head's log line `no member of tier %s can serve`, A3's
  estimate when 05.4's queue exists; never a lower tier: R5); a candidate's measure drifts below T's bar mid-answer
  (I4: dropped as slow today; replaced from T's group); a tier table missing a tier (that tier refused at the start,
  logged); a friend's device that is slow (R5 first: own or not, it must meet the bar).
- **Invariants:** T-I1 to T-I7 as the simulation's; **TIER-I8** a head never joins a candidate that its own measure says
  cannot serve the request's tier; **TIER-I9** R2, R3, R4 and R7 only order: with a free candidate that can serve T,
  the head never waits (R0).

## 9. Own devices and friends (decision 88; 05.5)
- **With the economy's protocol (economy-protocol-spec 2.2, 6.2; noted in round 588):** R7 by mode: own proven in the session (directory-spec DIR-I26) or a friend's device list (2.2), not card field 13 (also open item H.7).
- R7 (the order's step 1 above): the user's own devices and his friends' first: card field 13's owner key equal to the
  user's, or in his friends list (plan 03.11); a friend's or an own device still meets the tier's bar first (R5).
- **The receipt's tier (R6, decision 88):** the head's end-of-conversation line gains `tier=T` and, per member,
  `own=1` when R7 drew it: the inputs of the economy's receipt (INV-23's named hook `RECEIPT-HOOK`), nothing paid here.

## 10. As built, sections 7-9 (18 Nov: mt-block v2.46 (plan 05.5), llama.cpp-mt-r278b\mt-block-r05-5.exe; tools\mt-block\patches\r05-5-tiers.py and r05-5-suite.py; its tests owed: T1-T3, F1, F5, the whole suite)
- **THE GATE'S VERDICT IS MISSING:** round 200's three seeds were not run (the simulators are paused) and no verdict is in
  the findings: section 7's "First, the verdict" has not happened; the founder has not been told the homes' share. The
  code is written as specified and acts only when a request names a tier (MT_BLOCK_TIER); without it the head is the
  same as before. If the verdict changes the rules, the code follows the spec's change.
- **The table:** MT_BLOCK_TIERS, else the draft table above (assumptions); len_max is read and kept, not used (a chain's
  length is plan 04.6's). A tier the table lacks: the head does not start ("refused at the start").
- **h,** the head's own ms a step: its front layers' time at the send and its heads' and guesser's at the resolve, the
  median of its last 8 steps (0 before the first: the first joins are judged on the members' own figures alone).
- **The order (tier_order):** as section 8, with these named: a measure unknown cannot serve (R5: such a candidate is
  probed first, I20); an own device (MT_BLOCK_FRIENDS, a file of member keys: the lab's stand-in for plan 03.11's owner
  key and the friends list) comes first even when it also meets the tier above (it takes no place from others); every
  candidate is residential (no hosting list); the operator is the candidate's network as the head knows it (the @tag,
  else its /16 in the lab: plan 03.2's /24 or /48 later), its share counted over this head's members in use; R1 is the
  two-choice draw by free places, so a candidate's chance of coming first is that rule's (the selftest checks it against
  the exact chances, not against the free-place weights: the plan's wording of the check was the weights'); the head's
  draw is seeded from the system's random source.
- **Where:** the WANT loop's pool (the order is final: never sorted again) and join_best (the same-step replacement); "no
  member of tier T can serve (tiers-fairness-spec 8, R5)" said once while none can. TIER-I8 holds for the members the
  head chooses; the members given to it by hand at its start are joined as before (the user's own choice: named).
- **The receipt (R6):** "RECEIPT tier=T (h N ms a step)" and "RECEIPT member m (port p) own=0|1 rows R" before WORDS.
- **Test switch:** MT_BLOCK_TEST_T1_MS (named): a member's HELLO_OK says this one-row time (with MT_BLOCK_DELAY_MS its
  answers are that slow), so the suite can make members of other speeds.
- **Round 340 (decisions 180 (11) and (12); mt-block v2.133):** 8's (4) tie and (6) built in tier_order; the selftest's
  line "(round 340)" checks the tie (two of equal room, one three times faster: first about half the time over 10,000
  seeds) and the order (two of T with no free place after one above T with room). T2 now 24 conversations, each of four
  first 1-13 times (the exact multinomial: a fair draw fails it about 0.6% of the time; plan 05's 2-8 of 20 fails about
  22%, not under 1% as plan 05 said). T3's second half needs a request that waits: under pressure D1 takes no follower
  of any tier, so its lead is lost at step 4 with both slow members held full and refusing: the fast one replaces it.
