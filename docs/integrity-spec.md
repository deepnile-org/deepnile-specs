# DeepNile: answers that cannot be trusted alone (cheating and manipulation by members)

## ملخص بالعربي
- **اللي متغطي النهارده:**
  - عضو بيغش وفيه عضو تاني من نفس نوعه بيحسب نفس الخطوة: البصمتين بيتقارنوا، والأغلبية بتحكم، والغشاش بيطلع.
  - لو اللي غش هو الماسك نفسه، كلامه بيتشال من الشاشة ويتكتب من تاني صح (الجولة 270).
  - الأرقام البايظة، ونص الإجابة، والتجمّد، والانتحال: كله بيتمسك.
- **الفجوات:**
  1. العضو اللي بيجاوب لوحده محدش بيراجعه.
  2. اتنين تبع نفس الشخص ممكن يتفقوا على نفس الإجابة الغلط.
  3. عضو من نوع تاني ممكن يوجّه الكلام جوه هامش الـ0.25 من غير ما يتكشف.
  4. أرقام بيقولها العضو عن نفسه، زي "مفيش مكان"، ممكن تبعد اللي بيراجعه.
- **المبدأ:** الأمانة ييجي من مقارنة بالحرف مع عضو **من نفس النوع**. أي نوع تاني بيمسك الأعطال بس، مش الغش. ده
  هيتقاس بالأرقام في الجولة 274 على الـ35B الحقيقي.
- **التصميم:**
  - كل محادثة بيتختار لها مراجع من نفس النوع بالقرعة، والعضو مبيعرفش هي اتختارت ولا لأ.
  - المراجع بيتاخد من شبكة تانية وصاحب تاني.
  - قرار المراجعة عمره ما يعتمد على أرقام عضو واحد بيقولها عن نفسه.

- **الامتحانات المخفية (القسم 9، مسودة لسه هتتقرر معاك):** الرأس بيعمل محادثة وهمية بكلام مصطنع جديد كل مرة، مش كلام أي
  مستخدم، وبيبعتها لعضوين من نفس النوع من شبكتين مختلفتين، وكل رسالة فيها بتتقارن. ماشية بنفس الكود ونفس الرسايل،
  فالعضو مبيقدرش يفرّقها عن الشغل الحقيقي. العضو اللي بيغش على طول بيقع في أول امتحان (في المتوسط بعد 20 جلسة لو 5%
  من الجلسات امتحانات)، من غير ما عضو تاني يشوف كلام مستخدم، والدليل أي حد يقدر يعيد حسابه.
- **بصراحة:** اللي بيغش نادراً مش هيتمسك أسرع كتير من المراجعة بالقرعة، والعضو اللي يقدر يرجّع الأرقام لكلام ممكن يعرف
  إن الكلام مصطنع (نفس حد الخصوصية).
- **اختبار العضو لنفسه والنوع (القسم 10، مكتوب ولسه متبناش):** كل عضو أول ما يشتغل بيحسب أرقام معروفة للكل مرتين
  ورا بعض. نوعه بقى بصمة اللي حسبه، مش كلامه عن نفسه: الأجهزة اللي بتطلع نفس البايتات بالظبط بتراجع بعض. العضو
  اللي بيطلع نتيجتين مختلفتين بياخد نوع محدش شاركه فيه: محدش بيمتحنه ولا بيعاقبه، وبيفضل يشتغل. وأول غلطة للعضو
  بتتشال بدري لو عدّى اختباره بعدها.

## 1. What is checked today (docs\block-layer-spec.md I15, I17, section 7 item 5)
- Same kind: every answer's hash against the answer used; a clear majority decides; the minority is dropped and
  excluded for the conversation (M5); an outvoted lead's words are taken back and written again (M5b, M5c: round 270).
- Garbage (M4: not numbers), half an answer (M6), a trickle (M15), a freeze (M2), another model or block (M16), one
  member at two addresses (M17); a member whose answers never matched never leads.
- Other kinds: a tolerance of 0.25 a row (the relative distance of the rows); an honest pair differs by at most 0.074
  (round 266b, CPU against the card, 1001 steps).

## 2. The threats left (the engineering review's A-C2, critical)
- **T1, the lone member:** with no follower (the swarm full, decision D1), nobody computes the same messages: a member
  can answer anything that is not garbage.
- **T2, collusion:** two members of one operator give the same wrong answer: they agree, and outvote an honest third. In a chain (plan 04), two networks that work together across adjacent blocks can still tell each other the next block's receivers and copy hashes (chain-spec 5); the hidden exams examine both members of a decoy (9.3) and catch a copier of a wrong answer.
- **T3, steering inside the tolerance:** a member of another kind moves its rows a little (under 0.25) toward a word it
  chooses. It is never caught by the tolerance.
- **T4, figures that keep checkers away:** ROOM and PRESSURE (D1) come from what candidates report; one candidate saying
  "I refused a join" stops followers, so it stops the checks too.
- **T5, free identities:** many identities make T2 and hoarding cheap. In a chain (plan 04), two networks that work together across adjacent blocks can still tell each other the next block's receivers and copy hashes (chain-spec 5); the hidden exams examine both members of a decoy (9.3) and catch a copier of a wrong answer.

## 3. The principle
Integrity comes only from an exact check: a member of the same kind (the same backend, build and shapes: bit-identical,
I2) computes the same messages and the hashes are compared. A member of another kind catches faults, never cheating: it
cannot be told apart from steering. Round 274 measures how far inside the tolerance steering works on the real 35B.
- **Never a stop (decision 96, the founder, 16 Nov 18:55: "the most important thing: none of this blocks the work on the
  network; we must not make it so hard that nobody can work"):** a check that cannot be made never stops a
  conversation: it goes on, never refused; the head records it as unchecked in its own figures (the user is told
  nothing: decision 97, section 7). So:
  - a lead nobody of its kind can check: an established member leads if one is here, else the conversation runs
    unchecked (C.10); a new member always works (it follows, and leads once checked);
  - an exam with no twin is VOID: nothing waits, nobody is penalized; a rare kind works, unexamined;
  - the checks take a bounded share: exams 5% (decision 94; 15% while the network is small, falling to 5%: decisions
    167 (6) and 243), sampling's draw falls to 1 in 4 under pressure (I21):
    capacity first;
  - nothing asks a member or a user to do anything by hand: a member's own test at its start takes seconds, once;
  - the network's first days, with few members, run mostly unchecked and say so; the checks grow with the members.

## 4. The design (to build; each part gets its tests before it counts)
1. **Checks by sampling (T1):** every conversation gets a checker with a probability p: 1 while the swarm has room for
   followers (followers of the lead's kind are checkers already), 1/4 under pressure. The head draws it with its own
   random number; a member cannot tell whether it is checked (a checker joins as any follower, may lag behind, and
   serves nothing). A member that cheats in a share f of its conversations is caught after about 1/(p f) of them.
2. **The checker's choice (T2):** drawn at random among candidates of the lead's kind, never from the lead's network
   (another network: NET, the /16 or the /48 as the head's link sees it; owner keys are hidden from the network:
   decision 104; what is lost: two devices of one owner on two lines are two networks).
3. **No single report decides a check (T4):** the draw of point 1 counts PRESSURE only when candidates from two networks
   report it, and never reads ROOM. D1's own follower rule is unchanged: one liar can cost a conversation its followers
   (speed, backup), never its check.
4. **After a mismatch:** while the answer runs, the redo (round 270); after its end, reported (open item C.8); a third
   member of the kind settles who lied; the liar is excluded by this head and (Phase 4) reported with the evidence (the
   message and the hashes).
5. **Other kinds (T3):** an answer checked only by another kind counts as unchecked for integrity; the head prefers a
   checker of the lead's own kind, and says when it has none.
6. **Free identities (T5):** a price under load and a costly identity: the economy's (the founder's).

## 5. Round 274: steering inside the tolerance, measured on the real 35B
- The real 35B (models\Qwen3.6-35B-A3B-UD-Q4_K_XL-MTP.gguf) writes round 215's three answers on this PC alone; the final
  hidden state after the output norm is taken at every position of each answer (llama-server, --embeddings, pooling
  none); its output weights are read from the file. Nothing goes through the network.
- For each position: the cheapest relative change of the last member's row (the measure of the tolerance) that makes
  the head's word another one: (a) any other word (the second-best: the cheapest), (b) a chosen word among the top 10.
  The direction is the first-order best one (the gradient through the output layer, kept on the norm's sphere); a real
  attacker can do as well or better, so the shares found are a floor of what an attacker can do.
- Reported: the share of positions changed at a relative change of 0.01, 0.02, 0.05, 0.074 (the honest maximum), 0.10
  and 0.25 (the tolerance).

## 6. Penalties (decision 91, the founder, 16 Nov 15:50: "I agree with all of it; the money withheld goes back to the network")
- **With the economy's protocol (economy-protocol-spec 1.1, 5.3, 9.2, 9.11; applied in round 587):** "the economy's payee" below is
  the payee of its 1.1; decision 99's vesting is V days by formula (5.3: 30 while the network is small, falling to 7), its
  "3 hidden exams passed" counted by the ledger from the EXCLAIMs' verdicts; level 4's money is the ledger's (9.2's step 8),
  and the owner is told by its PENALTY record (9.11).
- **A wrong answer is not yet a cheat:** bad memory or a hot card can make an honest device answer wrong. The first
  outvote of a device is a fault: it is benched (no head uses it) until it passes its own test, and its owner is told
  to check it; no other penalty. Repeated outvotes are cheating.
- **Penalties hang on what is costly:** the device key's age and checked work (directory-spec 3a), and the economy's
  payee with its reputation and earnings (decision 88), never only a fresh device key (decision 104: the owner key is
  hidden; two devices of one owner on two lines are two votes).
- **Nobody is punished on one head's word:** a report is evidence anyone can check by computing again (the message,
  the hashes of the answers, the third member's), and a network-wide penalty needs reports from several networks.
- **The ladder:**
  1. in the conversation (built): dropped and excluded, its words taken back and written again (round 270);
  2. the head (I22, round 277): the head uses the device no more for 24 hours, doubled at each new outvote, kept in
     the head's own file across its restarts;
  3. the network (with the directory, Phase 4): after three failed hidden exams reported by different networks, the
     device is kept out of the whole network for a time, and its payee is marked by the economy (decision 104);
  4. money (with the economy, the founder's): the steps it served in a conversation it cheated in are not paid; the
     earnings of that period are withheld and **go back to the network**; its reputation goes back to zero.
- **Levels 3 and 4 only on evidence anyone can compute again** (decision 98, 16 Nov 19:18: the founder left it to
  Claude, "whatever you see"): a hidden exam's (its text made up, its rows public: section 9.6). An outvote in a real
  conversation rests on a user's words, which only that head and the voters hold: it costs the member that head's trust
  only (levels 1 and 2). A cheater is not spared by this: one that cheats in real work fails an exam soon (about 20
  sessions at 5%, decision 94), and that evidence is public. What it prevents: a made-up head accusing honest members
  with claims nobody can check, to ban them or take their money.
- **Appeals, all automatic (no person judges; decision 98):**
  1. *time:* a head's ban ends by itself (24 h, doubled at each new outvote);
  2. *its own test:* a first outvote is a fault: the device passes its own test (public vectors, twice) and works again;
  3. *computing again:* the accused asks members of its kind from other networks to compute an exam's evidence again;
     if they side with it, the penalty is erased and those who outvoted it are penalized instead (they lied);
  4. *forgiveness:* a month of clean checks with no outvote brings the doubling back to its start;
  5. *money waits:* withheld earnings go back to the network only after a week, the time to appeal.
- **Earnings vest before they can be withdrawn (decision 99, the founder, 16 Nov 19:22: "he cannot withdraw his money
  until we are sure he is not a cheater, so if he is caught the network holds it"):** a session's earnings are the
  member's at once (shown as pending) but can be withdrawn only when both hold: a week has passed (the appeal window)
  and the member has passed 3 hidden exams since (about 60 sessions at 5%: a member that cheats every time fails
  within 59 sessions in 95% of cases). A new member's first earnings also wait for its 50 clean checks (I22). A
  penalty of level 4 takes the earnings not yet vested (back to the network); vested money stays the member's. For an
  honest member it is a steady lag, never a stop (decision 96): each week's earnings come free a week or so later.
- **New devices are checked every time:** a device's answers count as checked only after about 50 clean checks; until
  then every conversation it leads gets a checker, whatever the pressure (I22). A throwaway identity must serve
  honestly, checked, for a long time before it has any chance to cheat unseen.

## 6b. Levels 3 and 4 and the appeals (plan 06's round 06.9; specified 17 Nov; built 17 Nov, its tests owed: "as built" below)
Levels 1 (in the conversation) and 2 (the head's own ban, I22) are built; this section specifies level 3 (the whole
network keeps a device out after failed exams reported by three networks), the appeals "computing again" (3) and
"forgiveness" (4), and names the hooks of level 4 and "money waits" (5) for the economy.
- **The verification record `EXVF`** (made by `mt-block exam-verify --sign <key file>`, by a device whose member is of
  the evidence's kind): "DNXV1" (5) | SHA-256 of the EXEV (32) | the verifier's key (32) | the verifier's kind (2 + n)
  | outcome (1: 0 agrees with the majority, 2 agrees with the accused; the other outcomes make no record) | t (8, unix
  ms) | sig (64) by the verifier over "DNILE-EXVF1" and every byte above. Under 300 bytes.
- **Who verifies, and how much:** a member that holds an EXEV naming its own kind verifies it in its idle time (no
  session open, the own test's schedule: 10.6), at most 4 a day (MT_BLOCK_VERIFY_PER_DAY), oldest first: a bounded
  share (decision 96). In the lab: by hand or by the suite, with the folder below.
- **Level 3 (the network):** a node counts an EXEV against its examinee when its signature holds and at least one
  EXVF with outcome 0 comes from a network that is neither the accuser's nor the examinee's. When a device's counted
  EXEVs come from accusers of three different networks, every head keeps it out for 7 days, doubled at each new level-3
  event, counted from the newest counted EXEV's time (a time every node computes alike from the records alone, never
  from its own clock's reading time), and its payee is marked by the economy: a count `owner_marks` kept by the device
  key, which the economy and plan 05's A9 read (hook OWNER-MARK; field 13 is shown only by an owner's choice: decision
  104). Two EXEVs from one accuser about one device count as one.
- **The lab's stand-in (a named shortcut, as round 289's cards):** MT_BLOCK_EVIDENCE_DIR, a folder of `<hex>.exev`
  and `<hex>.exvf` files; the head reads it at its start and every 60 s (the newest 10,000 files at most, said so);
  plan 03's gossip replaces the folder with the same bytes (two gossip kinds: EXEV and EXVF).
- **Appeal 3, computing again:** an EXEV with EXVFs of outcome 2 from two networks other than the accuser's is false:
  it never counts; its accuser is kept out by every head for 7 days ("a false accusation", doubled each time), and each
  voter that sided with the majority hash in it gets an outvote at the head that reads it ("lied in an exam's
  evidence"): appeal 3's "those who outvoted it are penalized instead"; and the member it accused has the ban and the
  outvote it caused lifted at every head that reads it (decision 111: the honest third outvoted by two colluding
  networks in a decoy is cleared this way). EXVFs that disagree (0 and 2 from different
  networks): the EXEV does not count until a third network's EXVF settles it; a verifier whose EXVF is outvoted by two
  others gets an outvote (E6's rule applied to verifiers).
- **Appeal 4, forgiveness:** a trust line keeps the time of its last outvote (a seventh field, `last_bad`; an eighth,
  `clean_at_bad`, the clean count then; old lines: 0). 30 days after it, with at least one clean check since, its
  outvote count returns to 0 (the next outvote is "a fault" again). Level 3's doubling forgives the same way after 90
  days with no counted EXEV.
- **Level 4 and appeal 5 (the economy's; named hooks):** the head writes in its own figures "LEVEL4 <member key> <EXEV
  hashes>" when level 3 is reached (hook LEVEL4: the economy withholds what has not vested, decision 99); "money
  waits" (a week and 3 exams passed since) needs each member's passed exams: the head's figures keep, per member key,
  the exams passed per week, given out only aggregated and a week late (E8; hook EXAM-PASS-REPORT). No code here pays
  or withholds anything. The owner of a device penalized at level 3 or 4 is told by the ledger's PENALTY record
  (economy-protocol-spec 9.11: the device, the level, the amount, the evidence, the date its window ends; round 584).
- **Two signed statements (plan 04's chain-spec 5):** two valid signatures of one key over different hashes for one
  message of one chain (two RECVs, or a RECV and the key's own REPORT, with no RESET or REWIND between their epochs)
  prove that the key sent two versions or reported what it did not send. They hold hashes and signatures only, no
  user's rows, and anyone with the key can check them. They cost the signer I22's penalty at the head that holds them
  and stay at level 2 (decision 107 (3)): no level-3 or level-4 step rests on them and LAD-I3 stands as written.
- **A level-3 device that returns** after its time is taken again, as new for leading (its clean checks start again:
  KIND-I5's rule). A device that makes a new key escapes level 3 and starts as new (I22's 50 checks, never leading
  unchecked): the cost T5 names; the economy's mark of its payee is what follows the person (decision 104).
- **Failure cases:** an EXEV with a bad signature in the folder: ignored, counted once in the head's log; an EXVF from
  the accuser's own network: not counted; the folder huge (an attack): the newest 10,000 read, said so, plan 03's
  carrier limits per accuser.
- **Invariants:** **LAD-I1** level 3 and above rest only on EXEVs confirmed by a verifier of a third network
  (decision 98); **LAD-I2** a false EXEV costs its accuser what it would have cost the accused (rewritten by 6c,
  decision 112: a false EXEV costs whoever signed its false votes; an unsigned vote costs nobody); **LAD-I3** nothing of
  levels 3-4 reads a real conversation's evidence (round 277's lines and the two signed statements stay at level 2).
- **Tests (round 06.9; the lab's networks are @tags in MT_BLOCK_CANDIDATES, round 283: "networks by tag" in every
  result line):** L3a three EXEVs about one cheater from accusers of n1, n2, n3, each with an EXVF outcome 0 from n4:
  a fresh head with MT_BLOCK_EVIDENCE_DIR logs "LEVEL3" and "LEVEL4" for that key and does not take it; L3b only two
  networks: not kept out; L3c three EXEVs from one network: not kept out; AP3 X10d's false EXEV with EXVFs outcome 2
  from n4 and n5: it does not count, its accuser is kept out, its voters outvoted; AP4 a trust line with bad = 1,
  last_bad 31 days ago and one clean check since: the next outvote says "taken as a fault"; AP4b the same at 29 days:
  "cheating".
- **As built (17 Nov: mt-block v2.39 (plan 06.9), llama.cpp-mt-r278b\mt-block-r06-9.exe; tools\mt-block\patches\
  r06-9-ladder.py and r06-9-suite.py; its tests owed).** Where the text above was open, or had to change, named:
  - *EXVF:* the bytes above, at most 512 (a kind of at most 400 characters); made by `exam-verify ... --sign <key file>`
    (the key loaded as a member's: a file not there is made) for the verdicts 0 and 2 only, written beside the EXEV it
    verified as <hex of its SHA-256>.exvf; "VERIFY: signed by <key> (outcome N): <file>".
  - *The rules (ladder_eval: the records alone, the same at every node; the selftest checks them on records it makes):*
    one record a verifier (its newest); one vote a network; a network whose verifiers said both counts for neither
    (named); an outcome 0 counts from a network neither the accuser's nor the examinee's, an outcome 2 from any network
    but the accuser's (the examinee's own may say it was right, as the text says). An EXEV is **counted** when a network
    says 0 and none says 2, or two or more say 0 and more than say 2; **false** when two or more say 2 and more than
    say 0; else **open** (a split waits for a third network). Settled with a split, the losing side's verifiers each get
    an outvote at the reading head (E6's rule applied to verifiers).
  - *Level 3:* a member's counted EXEVs in time order; an event each time accusers of three different networks have
    gathered (then the gathering starts again); a gap of more than 90 days with no counted EXEV starts the events and the
    gathering again (the doubling forgiven). Kept out until the newest counted EXEV's time plus 7 days x 2^(events - 1).
  - *A false accusation:* its accuser kept out until the settling time (the newest of the EXEV's time and its counted
    outcome-2 EXVFs' times: the text left "from when" open; the EXEV's own time would let a slow verification end the ban
    before it began) plus 7 days x 2^(false EXEVs - 1).
  - *Applied:* the bans by key: at a greeting whose key is proved ("is kept out by the network for D more days (level 3:
    three networks' exams | a false accusation; its key ...)": BYE, not taken in this conversation) and in apply_ban.
    The outvotes ("lied in an exam's evidence (appeal 3)", "verified an exam's evidence falsely ...") and the lift
    (decision 111: where this head is the false EXEV's accuser, the accused's outvote count less one and its ban ended;
    a ban of another outvote that was running ends with it: the record keeps one ban time a member, named) change this
    head's trust file once each: <MT_BLOCK_TRUST>.ladder keeps what was applied. Without a trust file they are not kept
    (said once). The head's log: "LEVEL3 member <16 hex>: ...; kept out until <UTC>", "LEVEL4 <key> <EXEV hashes>" (hook
    LEVEL4), "OWNER-MARK member <16 hex>: owner_marks N" (hook OWNER-MARK), "FALSE ACCUSATION <16 hex>: ...", "LIFTED
    member ...", "PENALTY member <16 hex> (by key): ...", "LADDER: ..." for ignored records and the 10,000 cut.
  - *The folder:* MT_BLOCK_EVIDENCE_DIR read before any member is joined and then every 60 s in the step loop; each
    file read and its signature checked once (again if its size or time changes); a head writes its own EXEVs there.
    A key's network: MT_BLOCK_NETS, "<key> <network>" a line (the lab's stand-in for the directory cards' provider
    network: networks by tag); a key without a line counts alone.
  - *The trust line:* eight fields (the seventh last_bad, unix ms; the eighth clean_at_bad); old lines read with 0
    (never forgiven: no time known); forgiveness applied at load ("TRUST: N members forgiven ..."). Round 06.3's KR2
    now checks eight fields after a save.
  - *Not built, named:* the members' own verification in their idle time (MT_BLOCK_VERIFY_PER_DAY: members receive no
    EXEV before plan 03's gossip; the lab verifies by hand or by the suite); EXAM-PASS-REPORT's weekly split (the trust
    file's exams column is the count; the split is written with the economy's report); the payee's mark beyond the log
    line (the economy's).
  - **UNSETTLED (found while this was built): the votes in an EXEV are the accuser's word, not the voters'.** A
    member's answer is tagged for its session (a key the head shares), not signed, so the votes cannot be proved to
    anyone else. Two consequences of the rules as written: (1) a lying head can frame members: an EXEV that names honest
    voters beside a made-up majority hash, found false, gives each of them an outvote at every head that reads it (AP3
    passes exactly so: its examinee, whose vote the forger replaced, is outvoted), while the liar's own cost is a key
    it can throw away (a head needs no reputation); (2) in decision 111's case the honest head the two networks deceived
    is kept out as a false accuser (LAD-I2 as written). Recommended (the founder's or the main session's): the member
    signs each answer's hash with its device key (a field of every ANSWER, real work too: E1 holds), so an EXEV carries
    the voters' own signatures; then (1) the outvote for "lied" rests on the voter's signature, and (2) a false EXEV
    whose majority votes are all signed by others is the voters' lie, not the accuser's. A protocol change: its own round.
    **Settled by decision 112: section 6c (round 06.9b, mt-block v2.40) replaces the rules above where they differ.**

## 6c. Votes signed by their voters (decision 112; plan 06's round 06.9b; specified 18 Nov from the block helper's draft of 17 Nov 23:10; built 18 Nov, its tests owed: "as built" below)
6b's EXEV carried the votes as the accusing head wrote them, so a lying head could frame honest voters (AP3 passed by
outvoting them) and, in decision 111's case, the honest head two colluding networks deceived was kept out as a false
accuser. From this section on a vote is its voter's own signed word; a vote without a signature that checks is the
accuser's word: it can lift the accused, never outvote a voter, never ban the accuser.
- **Asking (the greeting, block-layer-spec 5):** a head from mt-block v2.40 adds `"vs":1` to every join HELLO it sends,
  real or decoy (E1: the field never tells an exam). A member answers `"vs":1` in its HELLO_OK only to a join from a
  named head (idv 3, hkey, its hsig checked: I23) that carries a 16-hex conv: the session is then *signed*. A probe
  never is. An old head sends no field (the member signs nothing); an old member answers none (the head takes its
  answers unsigned); exam-verify's plain client does not ask. A HELLO_OK that says `"vs":1` to a head that did not ask
  is a protocol break (dropped, exclusion 1).
- **The ANSWER of a signed session:** payload = comp_ms (4) | queue (4) | **sig (64)** | rows; payload_bytes = 8 + 64 +
  n x width x 4 (the head's size check before anything is read: any other size is a protocol break); the session's tag
  (I23, round 285b) covers the whole payload, the signature included.
- **The chain** (what the voter was fed, in one hash): each signed session keeps 32 bytes, zero at its start and at a
  RESET; for each STEP received whole and its tag right, before it is computed: chain = SHA-256("DNILE-CHAIN1" | chain |
  pos0 u32 | rows u32 | SHA-256 of the STEP's rows as float32 bytes). Every member of a conversation is fed the head's
  log from its message 0 in order (block-layer-spec 6, FEEDING), so the head computes the same chain over its log, and
  anyone computes it again from an EXEV's message list (pos0, rows, h_in): nothing else is needed.
- **The vote statement,** Ed25519 by the member's device key (the key its HELLO_OK proved), integers little-endian, 183
  bytes: "DNILE-VOTE1" (11) | block (32: the HELLO's model id, its 32 hex characters as bytes) | split | last | width
  (3 x u32) | the head's key (32: the HELLO's hkey) | conv (8 bytes) | SHA-256 of the kind string its own HELLO_OK said
  (32) | the chain after this STEP (32) | pos0 u32 | rows u32 | the answer's hash (16: SHA-256's first 16 bytes of the
  rows it sends, the head's own comparison since round 189).
- **Why each part:** the head's key: another head cannot copy one exam's evidence under its own name (one exam would
  become three accusers: LAD-I1); conv: one conversation's votes are not another's; the kind: a lying head cannot claim a
  wrong kind so that verifiers of another kind "confirm" a FAIL (E4); the chain: a lying head cannot feed a voter one
  history and write another into the EXEV; the block: the votes are about one block of one model.
- **The head checks every signature on arrival, in every signed session, real work and decoys alike:** a wrong one
  drops the member as a protocol break (I19's exclusion 1, as a wrong tag): "its answer's signature is wrong (decision
  112): dropped", the answer neither used nor counted. Checking only in decoys would let a cheater that always signs
  wrongly be VOIDed out of every decoy and never reach level 3.
- **DNEX2, the EXEV's second version** (9.6b's table with two fields added): "DNEX2" | accuser | examinee | t | block |
  split, last, width | **conv (8)** | kind_len, kind | n_tok, tokens | n_msg, messages | failed | n_vote, votes, each:
  key (32) | hash (16) | **sig (64; 64 zeros: unsigned)** | rows_hash | sig by the accuser over "DNILE-EXEV2" and every
  byte before it. A head from v2.40 writes DNEX2 only; DNEX1 still parses, every vote unsigned. Under 65,536 bytes as
  before (64 votes at most: 7 KB of votes).
- **A vote counts as signed** when its sig is not 64 zeros and verifies under its voter's key over the statement
  rebuilt from the record alone (the chain over the messages 0..failed, the failed message's pos0 and rows, the
  record's block, split, last, width, accuser, conv and kind). Anything else is **unsigned**. A signature that does not
  verify cannot come from an honest head (it checked each on arrival): named, and counted as unsigned (a choice made
  here: refusing the whole record would keep the accused's ban at the liar's own head; weighing it against the accuser
  is left to the main session, decision).
- **exam-verify:** says "VERIFY: votes: S of N signed by their voters (decision 112); the examinee's own: signed |
  unsigned"; the majority hash is taken from the signed votes other than the examinee's when there are any, else from
  all (as 9.6b).
- **The ladder (6b's rules, changed):**
  - an EXEV **counts** toward level 3 only when the examinee's own vote is signed (LAD-I4): an unsigned examinee vote is
    the accuser's word, and a liar could write a wrong hash beside an honest member's key and let the honest majority
    "confirm" it;
  - found **false** (two networks say "the accused"): the accused's outvote and ban from it lifted where this head
    accused, even on unsigned votes (decision 111, as built); every other **signed** vote whose hash differs from the
    examinee's (the one an outcome 2 recomputed) gets "lied in an exam's evidence" at the reading head; unsigned votes
    outvote nobody;
  - the accuser is kept out as a false accuser only when its own key signed a false vote in that EXEV (a head is never
    a voter today, so a head of v2.40 is never kept out this way); verifiers outvoted by two networks as 6b.
- **Old members (v2.33-v2.39) and old heads** keep working; levels 1 and 2 are unchanged. An old member's votes are the
  accuser's word: as voters they can lift the accused, as examinees they never reach level 3. The gap closes only at
  the next raise of the protocol version with a minimum statement (decision 93: pv covers the link, the blocks and the
  directory together: the release's decision, not mt-block's alone).
- **Cost (for the founder):** per message the member hashes the input (the chain) and its answer (two SHA-256 passes)
  and makes one signature; the head hashes each message's input once (shared by every member) and checks one signature
  per answer. The selftest measures both for a 512-row message of the 35B's width (2,048) and for one row. No text,
  precision or batching changes: the rows are untouched.
- **Failure cases:**

  | Case | What is seen | What the program does |
  |---|---|---|
  | a member signs wrongly (a fault, a cheat) | the check on arrival fails | dropped as a protocol break (exclusion 1); its answer neither used nor counted |
  | a member says vs, the head did not ask | HELLO_OK with "vs":1 to a probe or a HELLO without it | dropped (exclusion 1): it would send answers of another size |
  | a man in the middle strips "vs" | the sizes differ (64 bytes) | the session breaks (as any change: the tags and the link already refuse it) |
  | an old member | no "vs" in HELLO_OK | its answers taken unsigned; its votes the accuser's word |
  | an old head | no "vs" in HELLO | the member signs nothing |
  | a forged vote in an EXEV (a hash changed, its signature kept) | its signature does not verify | unsigned; it outvotes nobody (MT_BLOCK_TEST_FORGE does exactly this) |
  | the examinee's vote unsigned | DNEX1, an old member, or a forged one | never counted toward level 3; can still be found false (the accused lifted) |
  | a RESET mid-session | the member's chain zero | the head's log restarts with it (as built: the head sends no RESET; a redo opens new sessions) |

- **Invariants:** **VS-I1** in a signed session no answer is used or counted before its signature was checked;
  **VS-I2** no "lied" outvote (appeal 3) rests on an unsigned vote; **LAD-I4** no EXEV counts toward level 3 unless its
  examinee's own vote is signed; **LAD-I2 (rewritten)** a false EXEV costs whoever signed its false votes; an unsigned
  vote costs nobody.
- **Tests:** VS1 the selftest's vote block (a vote signed and checked, a changed bit refused, the times printed); VS2
  members sign, the text unchanged (REF128); VS3 an old member (MT_BLOCK_TEST_NO_VOTE_SIG=1, a test switch) beside one
  that signs: both used, the text unchanged; VS4 a member that signs wrongly from its third answer
  (MT_BLOCK_TEST_BAD_VOTE_SIG=3, a test switch): dropped there, the follower takes the step, the text unchanged; VS5 a
  v2.39 head with v2.40 members: nobody signs, the text unchanged; X14 decision 111's case: "lied" for n1 and n2 (signed),
  n3 lifted, no FALSE ACCUSATION of the deceived head; X14b the same with old colluders (MT_BLOCK_TEST_NO_VOTE_SIG on
  n1 and n2): n3 lifted, nobody "lied", no FALSE ACCUSATION; AP3 the forged EXEV: no "lied", no FALSE ACCUSATION,
  nobody penalized, not counted; L3d three EXEVs whose examinee does not sign: no LEVEL3; X10f DNEX2 by a second
  implementation (Python: the chain, the statement, the signatures).
- **As built (18 Nov: mt-block v2.40 (plan 06.9b), llama.cpp-mt-r278b\mt-block-r06-9b.exe; tools\mt-block\patches\
  r06-9b-votes.py and r06-9b-suite.py; experiments\r06-9b-build.ps1; its tests owed).** As specified above, with these
  named:
  - *The member:* the session is signed only when the join's HELLO is named (hsig checked), its conv is 16 hex and it
    says "vs":1; HELLO_OK gets ",\"vs\":1" after its other fields; the statement's fixed part is made from the kind its own
    HELLO_OK says (js_str of what it sends), so the head's m.kind and the member's are one string. Its JOIN line adds
    "; its votes signed (decision 112)". The chain is updated after the STEP's tag is checked, before the leak test switch
    and the compute; a RESET zeroes it.
  - *The head:* its join HELLO carries "vs":1 beside conv (probes never); HELLO_OK's "vs":1 is taken only from a member
    that signed MTB2-ID3 (06.4's greeting with this head's key) in a join; one event a member: "step N: member M (port
    P) signs its votes (decision 112)" or "... does not sign its votes (a member before mt-block v2.40 ...)". Each log
    message's input hash and chain are made once (Engine::chain_at, LogMsg's h_in and chain), the first time a member
    that signs answers it, and the EXEV reuses the input hash.
  - *The evidence:* DNEX2 only; its log line says "V votes (S signed by their voters: 6c)". MT_BLOCK_TEST_FORGE keeps the
    original signatures beside the changed hashes (they then fail: unsigned), the draft's first choice.
  - *The ladder:* LadderOut counts the confirmed EXEVs whose examinee did not sign (`unsigned_exm`), said once: "LADDER: N
    exam evidence records confirmed, but their examinee's vote is not its own signed word ...: not counted toward level 3
    (LAD-I4, decision 112)". The votes' checks are made once a file (with its signature check) and kept with it.
  - *SHA-256:* whole 64-byte blocks are taken straight from the input (no copy through the buffer): the same digests (the
    selftest's FIPS vectors and the own test's known answer e99e200d95ded2bb unchanged), faster.
  - *Measured (the selftest, this PC, 18 Nov 02:10; the best of three):* a 512-row message of width 2,048: the member
    21.9 ms (its two SHA-256 passes 21.9 ms, the signature 0.04 ms), the head 11.0 ms (the input's SHA-256 10.9 ms, once a
    message for every member; the check 0.10 ms an answer); one row: the member 0.08 ms, the head 0.12 ms. The draft's
    estimate (20-60 ms a 512-row message) holds at its low end; a decode step costs a tenth of a millisecond.
  - *X10f:* the selftest's fixed EXEV is DNEX2 with two votes signed (seeds 0x11 x 32 and 0x22 x 32) and one unsigned;
    "exev 9513ddf7dc2f6cb3 ok" on v2.40. The suite's Python builds the same bytes (the chain, the statement, the
    signatures by its own ed25519.py): checked once when the patch was written (a scratch run of the function alone, no
    model): the same 16 hex.
  - *Not verified:* every VS case and the changed AP3, X14 (gathered for the end); the POSIX paths (MSVC only).
## 7. What the user is told: nothing about checks (decision 97, the founder, 16 Nov 19:00)
- **The founder:** "we don't need to write 'checked' or 'not checked' at all; it makes no difference for the user to know
  anything." No mark, no notice, no choice about checks on the user's screen.
- **What stays, because it is the answer itself:** a word a cheater put in is taken back and written again, on the
  screen, by itself, with no message (the founder's "shown, then taken back", 16 Nov 13:36: the redo).
  - *After the answer's end* (the followers' votes on its last steps came late: open item C.8): the head writes the
    answer again from the outvoted point by itself, the same way (built as round 286, mt-block v2.23: its tests owed).
- **What the head keeps for the network only:** checked or not, outvotes, exams: in its own figures and the members'
  trust (I22), never on the user's screen.
- (Before this decision: a quiet line where words changed, a notice and a button after a late outvote, a small mark
  "checked / not checked" and an "always checked" choice. All dropped.)

## 8. The founder's requirements (16 Nov ~16:00: "this is the part that can bring the network down, and trust in it")
- **Catch a cheater at once, not only by sampling.** The only way to check every step at once, at chat speed, is two
  members of one kind on every step: twice the computation (the network carries half the users). Proofs of inference
  (zkML) take minutes a word on a large model; enclaves (TEE) are not on people's cards. So the design adds **hidden
  exams** to the sampling: steps whose right answer is known (computed for each kind by trusted members, from public
  text, never users' words), slipped by heads into ordinary work at random moments, that a member cannot tell from real
  work: a member that cheats as a habit fails its first exam, with no second member needed. With: new devices always
  checked (I22), established ones sampled and examined, "always checked" for work that matters. (To design and build.)
- **Privacy.** A device belongs to its owner: a changed program reading its own memory or card cannot be detected
  reliably by any software, least of all open-source software. What the network does:
  1. a member sees as little as possible: the user's device keeps the first and the last layers, so members see only
     middle states; how many layers it must keep is measured per model (open item A-C3: exposure by layer);
  2. no member sees a whole conversation (members split and rotated);
  3. **deleted at once:** when a session ends, its state (the cache on the card and in memory, the rows) is zeroed and
     freed, and nothing of a user's words is ever written to a member's disk or log (our code guarantees it; to build:
     the zeroing);
  4. **banned on proof:** any tampering the network can prove bans the device key; the economy marks its payee (decision
     104); planted bait in the exams (data that, if it ever shows up anywhere, names who leaked it) can give that proof.
     (To design.)

## 9. Hidden exams (a draft, 16 Nov: section 8's requirement designed; its share decided: 5%, decision 94, and 15% while
   the network is small, decisions 167 (6) and 243; the rest to decide with the founder, then build)

### 9.1 What an exam is
- **A decoy conversation:** a head holds a whole conversation with a synthetic user, through its own code (the step
  loop, its guesser, the policy, I15's and I21's checks), and every message the examinee answers is compared with an
  answer of its kind. Nobody reads the text; nothing reaches any user.
- **Not a step inside a user's conversation:** a step's answer depends on everything the session holds (the cache and
  the recurrent state of every earlier position: privacy-spec 1), so only a member that computed the same conversation
  knows it: that is I21's checker, with its privacy cost. Taking a session back to position 0 for an exam step, then
  sending its log again, costs the whole log, and no real head does it (a real rollback takes back refused guesses
  only: block-layer-spec 5 and 9): the member would see it.
- **A whole conversation checks every message:** a member that cheats on a share s of its messages (one word in a
  hundred, to steer) is caught by one decoy of L messages with the chance 1 - (1 - s)^L.
- **It also measures** that a member holds the block it claims (ideas-backlog 1) and is the kind it says (9.12).
- **Decided in principle on 7 Nov:** decoy conversations that double as canaries (decision 52), canaries and honeytokens
  (37, 56), canary markers from several auditors (50), checks of the checkers (58) (docs\COMMON_Claude_Handoff.md:
  1295-1316). This section is their design in the block layer.

### 9.2 The words: an exam's rows without any user's words
- **The head's own rows:** the head turns text into a member's input rows with its own first layers (privacy-spec 2.1),
  as for its user. An exam needs only text, and its rows carry the head's own kind, as its real conversations' do.
- **Never a fixed text:** one text gives bit-identical rows on one kind of head (I2), and the model is public, so a
  member can compute the rows of every published text and match an exam exactly, with no inversion at all. Every
  exam's user text is new: drawn at random, used once, never a seed verbatim (E3).
- **How it is made:** the release carries a public seed file (topics with weights, names, places, numbers, styles,
  languages; fetch-spec, its signature open item E.1b). The head draws slots at random. With a writer (W: mandatory
  where the device holds it, ideas-backlog 2) W writes the user's turn, on the head; without one, a grammar fills a
  random template (10^12 turns or more), and a decoy's own answer may give that head's later decoys their turns ("write
  five questions about ..."), each used once. Follow-up turns are made the same way from the decoy so far.
- **Like the head's own users:** prompt lengths, turns, pauses between turns and languages follow the head's own figures
  (counts and times only, kept on the user's device, never sent); a new install uses the release's defaults. The chat
  template and the app's system prompt are those of every real conversation.
- **Weighted toward what a steerer would steer:** public affairs, health, money, products, named people.
- **No user's words (E2):** the generator reads the seed file, the head's random numbers and the decoy so far, only.

### 9.3 The right answer, and who knows it
Integrity comes only from an exact comparison within one kind (section 3, I2). Another kind, within the tolerance (0.25
a row; an honest pair at most 0.074, round 266b), catches faults only and cannot see steering (T3, round 274). So an
exam is judged by its kind only (E4).

| Option | Cost | What leaks | Verdict |
|---|---|---|---|
| (a) **a twin:** a second member of the examinee's kind, from another network, gets the same decoy | two sessions a decoy, both examined: one session an exam | nothing: the twin cannot tell a decoy either | **the default** |
| (b) **a pool** computed in advance by trusted devices | the reference, then the exam (each used once: a member remembers rows it saw): twice (a) | the pool sits at every head that delivers it, and a cheater can run a head; its rows are the pool device's, not the head's; a pool keeper is a centre (decision 38) | **no**; public vectors for a member's own test only (decision 91), never an exam |
| (c) **the head itself** computes the block, as the examinee's kind | the head's device | nothing | **where it can** (the founder's "no second member needed"); strong devices only |

- **The twin:** drawn as I21's checker (the examinee's kind, another network; never by owner key: decision 104), one
  with 50 clean checks with this head first, else any. Both are examined: a mismatch brings a third of the kind from a third
  network (I15), and the minority fails, whichever it is.
- **Colluders (T2):** a twin of the same operator agrees with a wrong answer. Another network makes it rarer; one decoy
  in four goes to three members of the kind; (c) where it can.
- **The head itself (c):** only through the member's own path (the same build, backend and 64-row chunks), declaring
  that kind, and shown bit-identical with a member before it counts. The lab's fallback is another kind today (9.12).
- **Examinable kinds (E13):** a kind counts only once its honest members give the same bytes for public vectors (several
  devices, twice each); never a batching kind (block-layer-spec 8). With no twin of its kind from another network, a
  decoy is not started ("EXAM VOID: no member of its kind"), and each kind's voids are reported.

### 9.4 What a member sees, and how an exam matches it
- **With the economy's protocol (round 587):** the table's row "what follows" is the count (economy-protocol-spec 4) and, in every
  final count, the answer's commitment (ECO-I26): a member gets the same for an exam as for real work.
A decoy is a real conversation of the head's program with a synthetic user: no message, field, value or size exists
only in exams, and the member's program has no exam path (E1).

| The member sees (mt-block.cpp:751-818) | In a decoy | Hidden | Checked by (round 06.6) |
|---|---|---|---|
| HELLO: model, block, width, version, intent, the head's instance (1136-1139) | the same code and instance | yes: one place a conversation from round 06.6 (block-layer-spec I17's "conv") | X16, X17 |
| the head's device key and address (link-security-spec S5) | the head's own device and link | yes, but linkable (below) | X4 (the HELLO's fields) |
| messages: types, ids, pos0, rows (512 at most), guesses, rollbacks | the same step loop and guesser | yes | X4 |
| step times | the head's own work a step | yes | X4 (gaps within 20%) |
| prompt length, turns, pauses, PING every 30 s, the end (BYE, idle) | the head's own figures | yes, in distribution | X4; the goodbye: EX-I4 |
| its role: a lead from the start, a follower fed the log in a burst, a checker | the same policy as real work | yes | X9 |
| how often it is chosen, by which heads | the examinee chosen as a real lead would be ("exams follow the work") | yes | X12 |
| the hour | in the user's idle gaps between his own answers | yes, if spread so (E11) | - |
| the rows' content | new synthetic text through the head's own layers | from matching, yes; from inversion, no | - (A-C3) |
| what follows: pay, receipt, reputation | as for real work | yes (E8) | - (the economy) |

- **The decoy given a text (a test switch, named; round 06.6):** MT_BLOCK_EXAM_TEXT=<file>: the decoy's user turn read
  from the file instead of the generator (X4 only: E2 is a property of the generator, not of this switch). X4: two
  members with MT_BLOCK_OBSERVE, run R a real head with prompt P and MT_BLOCK_CHECK=1, run D a decoy given P: for each
  member the same sequence of (type, pos0, rows), the gaps within 20%, the lead's goodbye under 2.5 s in both (ten
  passes; Z2's scan with MT_BLOCK_OBSERVE set: no payload byte in the observe file).
- **As built (17 Nov: mt-block v2.36 (plan 06.6), llama.cpp-mt-r278b\mt-block-r06-6.exe; its tests owed):** the rows of
  the table marked X16, X17 and EX-I4 are block-layer-spec I17's "as built" (one place a conversation, the share a head
  key, the goodbye at once). MT_BLOCK_EXAM_TEXT is read as raw bytes, as MT_BLOCK_PROMPT_FILE is (so R and D give the
  same prompt), and needs no seed file. X4's "no payload byte" is checked by the observe file's lines: every line one of
  the two known forms (a HELLO's fields, or "ms type id pos0 rows s<slot>"); its two timing parts are counted over the
  passes (LAB_SUITE_X4_PASSES, 10). The goodbye's gap is read at the member: from its last STEP to its BYE.
- **Flat odds (E11):** the code is open, so a cheater knows every rule. If the chance of an exam varied with anything a
  member sees (a new head, its first sessions, the hour, load, pressure), it would cheat where the chance is low. It is
  the same for every session; it reads no member's report (T4) and stays under pressure, where sampling falls to 1 in 4.
- **What cannot be hidden:**
  1. **content, from a member that inverts rows to text:** it may tell a synthetic user from a person and cheat only on
     people. Exams are hidden as well as users' words are, no better (privacy-spec 2.1, open item A-C3);
  2. **linkable heads:** with one key a device, a member, and more so cheaters pooling what they see, can follow one
     head's sessions. Decoys copy the head's own patterns; a fresh identity a conversation (decision 33's
     unlinkability) would remove it;
  3. **a cheater that cheats on chosen content only** is caught by exams only if decoys hold that content; sampling of
     real work (I21) stays;
  4. **a member learns an exam only by failing it,** and pays the ladder each time (E8);
  5. **two live conversations of one head** (round 583; restated in rounds 592-596 by the HS-O3 design's eighth version,
     docs\plans\hs-o3-design.md 3.5 and 3.9 (2)): while a decoy runs, the person's own conversation is parked at its members
     (decision 143), and a device with two live conversations is rare in real use (AS-I2: one head a computer). A decoy
     therefore never takes a device, by its key, that a session of the person's conversation reached in the head's process
     (live, parked, released or lost, of any class), nor a network of its strangers (E9; decisions 250 and 251), and the
     person's own chooser skips a device that holds a decoy's session and its network, and takes one only when it has no other
     candidate at once, after closing that decoy and retiring its project and opening, so no device ever holds both or sees the
     two alternate. Members pooling what they see across
     the person's chain and the decoy's still can: two networks working together, the residue T2 and decision 111 leave. A
     ring holding a share f of the members has one in a chain of k with the chance 1 - (1 - f)^k (f = 5%, k = 4: 19%), and
     it then skips cheating on that decoy (named).

### 9.5 How often, the cost, who pays
- **With the economy's protocol (round 587):** the draw is verifiable (economy-protocol-spec 5.2; for a served conversation the
  HS-O3 design's form D or W, decisions 244 and 247), the examinee still chosen by the head's own random source (E11); e by
  formula (5.3: the rate below); the money comes from the pool (decision 167 (4)): EXAM_FUNDING is settled; idle exams
  (5.4); a decoy credited at no more than the hour's median m of real counts (5.5).
- **The rate:** a share e of every member's sessions are exams: 15% while the network is small, falling by
  economy-protocol-spec 5.3's formula (N, the active owners) to 5% (decision 94, the founder, 16 Nov 18:29; decision 167
  (6)'s stricter checks while small, confirmed for these exams by decision 243, 28 Nov; restated in round 583). In the
  release e is MT_BLOCK_EXAM_SHARE in permille from its signed profile, the same for every head of a protocol version
  (E11; ECO-I27). For a served conversation the head computes e by that formula, N from the META of the root two epochs
  back (none, so N = 0 and e = 15%, until the ledger exists), and the release's CAL calibrates the draw so that the realized
  share of exam sessions meets e (docs\plans\hs-o3-design.md 2.4, eighth version, round 596, with the release's CAL table per (blocks, uplink class)). Each
  head adds decoys at about e of its own conversations, its examinee chosen as for real work, so each member gets about
  e, whatever its speed.
- **How soon:** a member that cheats on every session fails its first exam, on average after 1/e sessions:

| e | The network's cost | Sessions to the first exam, mean | 95% within |
|---|---|---|---|
| 2% | about 2% | 50 | 149 |
| 5% | about 5% | 20 | 59 |
| 10% | about 10% | 10 | 29 |
| 15% (while small) | about 15% | 6.7 | 19 |

- **A rare cheater:** whatever share of sessions it cheats in, it gets about 1/c cheated sessions before one is checked,
  c = 1 - (1 - p)(1 - e), p the draw of I21 for the conversations it leads. An established lead under pressure (p = 1/4,
  e = 5%): about 3.5 (4 without exams). Frankly, exams barely speed up the catch of a rare cheater; what they add: no
  user's rows shown to a second member, a check that does not fall under pressure, every message of a session checked,
  and evidence anyone can check (9.6). The penalty (decision 91: the period's earnings) must outweigh those sessions.
- **The cost:** e of the members' capacity (both members of a decoy are examined, so no reference is paid for twice);
  about e of the head's own work (in its user's idle gaps, under its owner's ceiling: R5); 8 KB a row (the 35B) to each
  of two members. A constant share: it grows with the members, no faster.
- **Not wasted:** a passed decoy's text is checked, public and nobody's: training data for the network's guesser
  (docs\tried-register.md:447, D7) with no user's words.
- **Paid exactly like real work (decision 95, the founder, 16 Nov 18:35):** the same receipt and the same pay for every
  session, exam or not, so nothing a member gets ever tells it which session was an exam. (At 18:32 the founder first said
  "no rewards: they are for the network's security"; Claude advised against: the 5% is spent either way, by the network
  or by the members working it unpaid; unpaid exams need a hidden settlement, a sensitive centre, and still leak where a
  member has few sessions: a new member paid for 2 of its 3 sessions knows one was an exam, and new members are the ones
  examined most; he chose to pay them.) Where the money comes from (a small share of each price, or issuance) is the
  economy's, the founder's. The head's user pays nothing for a decoy (no user consumed it).

- **As specified for the code (plan 06's round 06.5; 17 Nov; built 17 Nov, its tests owed: below, "as built"):**
  - *The share:* e = 0.05 (decision 94; the lab's value in 06.5's code, the release's e is the rate above). A head
    draws after each real answer it ends: a decoy follows with the chance
    p = e / (1 - e) = 0.0526, so decoys are e of the sessions it starts. The draw uses the head's own random source
    (`mtid::os_random`, 8 bytes; `std::mt19937_64(seed ^ 0x45584d4452415731)` when MT_BLOCK_EXAM_SEED is set, a test),
    reads nothing any member said (refusals, pressure, kinds, times: E11), and is the same under pressure (sampling
    falls to 1 in 4 there; exams do not).
  - *Three in one of four:* a second draw at the same moment: with chance 1/4 the decoy asks for two checkers of the
    examinee's kind, the second from a network neither the examinee nor the first twin holds (T2; the child sets
    MT_BLOCK_MAX to 4). With none such it runs with one twin (decision 96) and says "EXAM: no third network for this
    decoy".
  - *In a chain (plan 04; its review's C2 (4); restated in round 583, and in rounds 591-596 by the HS-O3 design's third to
    eighth versions, its 3.5, on decisions 247 (g), 249 (f), 250, 251, 252, 254, 256 and 258):* with only the examinee's block twinned, a member
    would be examined at e / B of its sessions in a chain of B blocks, below decision 94's share. In the star (head-serve's chain,
    MT_BLOCK_RING off: a lead never sees its block's followers and no member sees another block) a decoy follows the head's real
    chains block by block: strangers only on the blocks its real chains give strangers (own and friends' devices where they
    serve, never a device a session of the person's conversation reached in the head's process), and every stranger block is
    examined. Each stranger block's checker is drawn by I21's own rule at I21's own moment (the real checker share: 1, or 1 in 4
    under pressure), so a member's view is a real conversation's; a block whose examinee answered messages that no member of its
    kind compared (I21 left it unchecked, its checker joined after the decoy's end or was lost) gets a **second reading** later: a
    conversation of that one block, its member of the examinee's kind from another network, fed the recorded steps exactly (I2),
    itself examined; and one block in four a third reading (T2). Each member is so examined at e of its sessions. In the ring
    (later), where a lead can count the next block's receivers, only the examinee's block (drawn uniformly among the B) gets the
    twin, and the decoy's share is raised to q = min(1, B x e) of the sessions (p = q / (1 - q)) (decision 249 (e); named: its
    cost, B x e of the chain's work, weighed before a served chain uses the ring). A stranger block with no member of its kind
    outside the person's networks and devices: the decoy waits, carried (VOID "no member of its kind" only for a decoy that ends).
  - *Users first (E9; restated in round 583: decisions 245 and 247 (b), (e), (f)):* the decoy starts only after the real
    answer has ended and its goodbyes were sent, and runs in the pause while the person reads (decision 245), never while
    his answer is being written. At his next turn a running decoy is parked (its head-side state kept, its members holding
    it as any conversation whose person did not come back) and goes on in a later pause (247 (b)); a decoy still starting
    (its prefill, in pieces with the gate checked between them) is abandoned at once on his op, at a close or when the
    gate closes (247 (f)); a drawn decoy that cannot start in this process is carried to the head's next pause or process
    (247 (e)). **An abandoned or closed decoy is judged on what was answered** (the hook EXAM-ABANDON): PASS when every
    message its members answered was compared and matched (one at least); FAIL by a clear majority of the kind (E6);
    else VOID (nothing compared, a member lost, one against one with no third within 60 s). An abandon depends on the
    person alone, never on a member (E11), and a hundred compared steps stay a hundred steps of evidence. (Until round
    583 it was VOID for every member; the head-serve mechanism is docs\plans\hs-o3-design.md 3.3 and 3.7's, eighth version,
    round 596: his op is served at once, the decoy's step in flight rolled back to its start and finished later by a slot after
    it has gone through every block, so he never waits on a decoy member and no block is left owed its input; every stream, his
    and the decoy's, goes under the link's own control with no class (decision 254); the decoy sends only while he reads, at his
    op his node drops the decoy's bytes not yet on the wire, and while his answer streams no decoy byte is written or forwarded
    but that step's (the hold); a decoy left owing a member a prompt's rows then (a stall) is closed at once with every decoy of
    its project or opening, as at any other mark of the project (a prompt cut by a close, a second reading, a FAIL, a close for
    the host), none resumed, read again or fed to a replacement, a plan carrying it drawn again; a lost member's replacement joins
    only under the stall fit, and a loss mid-step at his op closes the decoy; and a decoy's prompt sends only when his pause is
    very likely (0.95) to outlast its joins and prompt, so in some cells (a slow uplink, several blocks, a long first prompt)
    decoys seldom run: named, the design's 3.6c; its head part runs while he reads under only-idle, window, pause, schedule and
    a metered line below its ceiling, and not under battery, temperature, full_screen or at the month's ceiling: decisions 250,
    251, 252, 254, 256 and 258.)
  - *Where it runs (a named lab shortcut):* mt-block's head is one answer a process; its decoy is a second head process
    the first starts as its last act, after its own model is freed (never two of the head's models at once), at
    below-normal priority, with the same arguments and environment plus MT_BLOCK_EXAM=1 (and MT_BLOCK_EXAM_THREE 0 or
    1), MT_BLOCK_PROMPT_FILE and MT_BLOCK_PREFIX_FILE cleared (no user's text in a decoy: E2), its log in
    `<the answer's file>.decoy.txt` (never the user's file), its examinee drawn by the real policy. One line in the
    answer's own log: "EXAM DRAWN: a decoy follows" (decision 97: the user never sees it). A head that is itself a
    decoy never draws. The program's head runs it in-process.
  - *The third's wait:* in a decoy, a dispute (one against one) with no third member of the kind joined within
    MT_BLOCK_EXAM_THIRD_S seconds (default 60) ends the decoy: VOID for both (E6), "EXAM VOID member m: one against
    one, no third within 60 s". A real conversation keeps its own rule (it goes on; decision 96).
  - *Paid like work (decision 95):* the receipt a member gets (plan 05.5's RECEIPT-HOOK) is made by the one function
    every session uses, with no argument that says "exam"; where the money comes from is the economy's parameter
    EXAM_FUNDING (the founder's).
  - *Switches:* MT_BLOCK_EXAM absent or 0: no decoys (the lab's default: the suite never meets a decoy it did not ask
    for); 1: this run is a decoy; strictly between 0 and 1: the chance p (a test value; the program's default is
    decision 94's, set by its release configuration). Parsed as a number (`atof`): `atoi("0.05")` would be 0, a
    chance read silently as "no exam". MT_BLOCK_EXAM_SEED (the decoy's text and, now, the draws), MT_BLOCK_EXAM_THREE,
    MT_BLOCK_EXAM_THIRD_S.
  - *The selftest:* 100,000 draws of the seeded draw at 0.0526: "exam draw: N of 100000, three M", passing when N is
    5263 +- 300 and M is N/4 +- 150.
- **As built (17 Nov: mt-block v2.35 (plan 06.5), llama.cpp-mt-r278b\mt-block-r06-5.exe; tools\mt-block\patches\
  r06-5-schedule.py and r06-5-suite.py; its tests owed):**
  - The draw comes after the answer's goodbyes, its votes and its copies' zeroing (privacy-spec 5.2b), and before the
    answer log's WORDS and TEXT lines: TEXT stays the log's last line (every reader takes all after it as the text),
    so "EXAM DRAWN: a decoy follows (its log ...)" is written before it. Two uniform numbers of 53 bits a draw; the
    seeded generator is std::mt19937_64(seed ^ 0x45584d4452415731). The selftest's 100,000 draws (seed 1): 5269, three
    1314; seed 7's first draw 0.4358 (X12's 0.999 draws a decoy, X12b's 0.0001 none).
  - Before the decoy's process starts, the head frees its contexts and its model, then checks the free RAM: at least
    its own peak private memory and 8 GB more (MT_BLOCK_EXAM_KEEP_GB, a lab switch: the drive's rule); less, or a
    process that cannot start: "EXAM DRAWN, but the decoy did not start: ..." (no decoy, nobody penalized).
  - The decoy's process: the same arguments but the out file (<file>.decoy.txt, its .stdout and .err beside it), only
    its three standard handles inherited (Windows: PROC_THREAD_ATTRIBUTE_HANDLE_LIST; POSIX: posix_spawn), below-normal
    priority (POSIX: setpriority 10 in the child, which MT_BLOCK_EXAM_CHILD=1 marks). Two choices beyond the text above,
    named: MT_BLOCK_JOURNAL and MT_BLOCK_RESUME are cleared too (the journal is the user's conversation's record: E3),
    and the fault spec (a test hook of the real answer: its processes) is not passed. The answer's stdout names the
    decoy's process ("HEAD: the decoy's process N"): the suite adds it to the processes it kills.
  - Three in one of four: the second checker is joined at the step the first is present or on its way, chosen with
    I21's generator (MT_BLOCK_CHECK_SEED) among candidates of the examinee's kind from a network neither holds; none:
    "EXAM: no third network for this decoy". MT_BLOCK_MAX=4 is set for such a decoy; NOT VERIFIED that it matters (a
    checker is joined without the MAX bound: only spares read it).
  - The third's wait starts at the decoy's first one-against-one dispute and is checked at each step; "a third on its
    way" is any member but the two, not gone, of the disputed kind (or not greeted yet). The end: "END: EXAM one
    against one since t S s and no third member of its kind within N s: the decoy ends here (E6) (t T s)"; each
    disputant's verdict: "VOID ... one against one, no third within N s (E6)". A decoy that ends before the wait
    passes keeps today's reason ("no third settled it").
  - **UNSETTLED (X14, found while writing its case):** a decoy with three of the kind cannot fail two colluding
    networks. Under round 283's one vote a network the examinee (n1) and a twin (n2) that give one wrong answer are
    two votes against an honest third's one: the third is outvoted and penalized (T2 says it: "they agree, and outvote
    an honest third"); 9.9's row "examinee and twin wrong alike ... caught when a third ... is drawn" does not hold.
    X14 as first written was expected to FAIL. **Settled by decision 111 (17 Nov, delegated):** the decoy's own verdict
    stays the networks' (one vote a network): the honest third is outvoted there and takes level 2 at that head only;
    the evidence then turns it. The EXEV the head writes (9.6b) is recomputed by members of the kind from other
    networks (6b's EXVF); two of them finding that it "agrees with the accused" make it false (appeal 3): the two
    colluders get an outvote each ("lied in an exam's evidence"), and the wrongly penalized member's ban and outvote
    from it are lifted at every head that reads the false EXEV (6b). So two colluding networks win one decoy's local
    verdict and lose at the network's level. Later, where a head holds the room, it may compute the examinee's block
    itself (9.12's option c) and decide the decoy at once (named, not built). X14 moves to round 06.9 (it needs EXVF):
    its pass rule there: after the verification, n1 and n2 outvoted, n3 cleared. Written so in round 06.9
    (tools\mt-block\patches\r06-9-suite.py, mt-block v2.39), its test owed.

### 9.6 After a failed exam
- **Verdicts (the head's, for each member of a decoy):** PASS (every message compared and matched; with 8 or more, also
  a clean check of I22); FAIL (a clear majority of its kind against it, or the head's own computation as its kind); VOID
  (lost, dropped for lag or a deadline, a dispute with no third within 60 s, no twin of its kind): never a penalty.
- **The evidence (E7):** I22's (the time, the message, its step and rows, both hashes, every voter, the steps served),
  plus what lets anyone compute it again: the decoy's tokens, the head's kind, every message's split and rows up to the
  failed one (public data, 8 KB a row). `mt-block exam-verify` recomputes it with any member of the kind. A real
  outvote cannot be checked so: it needs the session's earlier rows, which are a user's.
- **The ladder (decision 91), unchanged:** the first FAIL is a fault (I22's 24 h, ended early by its own test; its owner
  told); the next ones are cheating (48 h, doubled each time); the network's step needs reports from three networks, and
  an exam's is the report anyone can verify (a false one is proven false); then the money.
- **False positives:** a broken card fails exams as it fails real work: a fault, which its own test finds; a slow member
  is VOID, never FAIL (bytes are judged, not time); another kind is never judged (E4); a nondeterministic build shows
  in its own test (one input, two answers) and makes its kind unexaminable, not its members guilty.

### 9.6b The evidence (plan 06's round 06.7; specified 17 Nov; built 17 Nov: mt-block v2.37 (plan 06.7), llama.cpp-mt-r278b\mt-block-r06-7.exe, its tests owed: "as built" below)
Decision 98: the network's penalties (levels 3 and 4) rest only on evidence anyone can compute again: a failed exam's
(its text made up, its rows public). Round 277's evidence line names the rows but does not hold them; this part gives
the evidence its bytes, its signature, its rows and the tool that computes it again. Plan 03 carries it between
networks (its 03.7: a gossip kind of its own).
- **Two parts:** the record (small, signed, carried) and the rows (large, fetched by their hash).
- **The record `EXEV`,** bytes in order, every integer little-endian:

  | Field | Size | Meaning |
  |---|---|---|
  | magic | 5 | "DNEX1" ("DNEX2" from mt-block v2.40: conv (8) after width and a signature (64) in each vote: section 6c) |
  | accuser | 32 | the examining head's device key (block-layer-spec I23, round 06.4) |
  | examinee | 32 | the failed member's key |
  | t | 8 | unix ms of the verdict |
  | block | 32 | the block identity's bytes as both sides' HELLOs carry it |
  | split, last, width | 3 x 4 | the block's first and last layer, the row width |
  | kind_len, kind | 2 + n | the examinee's kind string (section 10.4): the verifier must be of it (E4) |
  | n_tok, tokens | 4 + 4 x n_tok | the decoy's token ids (made-up text: E2); at most 4,096 |
  | n_msg | 4 | the messages up to and including the failed one |
  | per message | 4 + 4 + 32 | pos0, rows, SHA-256 of its input rows (float32 bytes) |
  | failed | 4 | the index of the failed message |
  | n_vote, votes | 4 + n x (32 + 16) | each voter's key and its answer's hash: the 16 bytes the head compares (SHA-256's first 16 bytes of the answer's rows; a verifier compares the same truncation). Corrected 17 Nov while 06.7 was built: the first text said 8 bytes ("SHA-256's first 16 hex"), a misreading of the head's code, which since round 189 compares `sha256(rows).substr(0, 16)` of the raw digest: 16 bytes |
  | rows_hash | 32 | SHA-256 of the rows part |
  | sig | 64 | Ed25519 by the accuser over "DNILE-EXEV1" and every byte above |

  An EXEV is under 64 KB (4,096 tokens at most): plan 03's carrier can bound it.
- **The rows `EXRW`:** "DNXR1" (5) | n_msg (4) | per message: pos0 (4) | rows (4) | rows x width x 4 bytes. Named by
  rows_hash. 8 KB a row on the 35B: a decoy of 600 positions is about 5 MB: never gossiped; kept by the accuser for 30
  days and given to anyone who asks by its hash. The rows are the log as sent (refused guesses and rollbacks
  included), never a cleaned copy: the member's state was what was sent.
- **Kept in the lab:** the record as a line `{"exev":"<hex of EXEV>"}` appended to MT_BLOCK_EVIDENCE (beside round
  277's lines, which stay for real outvotes); the rows in `<MT_BLOCK_EVIDENCE>.rows\<rows_hash hex>.exrw`.
- **Carried (plan 03):** EXEV through the swarm as a gossip of its own kind (plan 03 gives the number; the message id:
  the accuser's key | t); a node that wants to check fetches EXRW from the accuser by rows_hash over the sealed link
  (hook EVIDENCE-FETCH, plan 03 or 02 builds it); in the lab, a copied file.
- **Computed again: `mt-block exam-verify <exev> <exrw> <model> <split>`.** It checks the signature, the rows' hash
  and each message's input hash; starts this device's own member (`mt-block member` on the first free local port from
  47000, with the caller's MT_BLOCK_NGL and MT_BLOCK_EXPERTS_CPU, under the memory guard) and refuses to judge if that
  member's kind differs from the record's; otherwise it replays the messages exactly as sent (a lower pos0 is a
  rollback, as the member handles any) as a plain MTB2 client, hashes its answer to the failed message and stops the
  member with BYE. Outcomes and exits:

  | outcome | exit |
  |---|---|
  | "VERIFY: agrees with the majority" (the FAIL stands) | 0 |
  | "VERIFY: no verdict: my kind is <k>, the evidence's <k'>" | 1 |
  | "VERIFY: agrees with the accused" (the evidence is false: the accuser and the voters lied; section 6, appeal 3) | 2 |
  | "VERIFY: agrees with neither" (a fault on this side: no verdict) | 3 |
  | "VERIFY: not evidence" (a bad signature), "the rows are not the evidence's", or the model's block identity differs | 4 |
  | "VERIFY: cannot compute here" (a member that cannot start: memory) | 5 |

- **In a chain (plan 04: members forward rows; the head holds only their hashes):** for a FAIL in a block b after the
  first, the head pulls the examinee's input for each message up to the failed one with plan 04's AUDIT "log": "in"
  from a member of b (every member of b holds the same input log, chain-spec 6 (c)), checks each against the h_in
  the members' RECVs reported (signed by b-1's lead) and writes them into EXRW. When: at the decoy's verdict, before
  the REWIND of chain-spec 7c or any goodbye (both wipe the logs): the REWIND waits for those AUDITs, each within
  AUDIT's deadline (I14). Until plan 04's chain is built every exam is a star (the head feeds every block).
- **A real conversation's outvote** keeps round 277's line, carried nowhere (it rests on a user's rows: decision 98).
- **Invariants:** **EV-I1** an EXEV or EXRW holds no byte of any user's words or rows (only a decoy's); **EV-I2** a
  verdict of exam-verify comes only from a member of the evidence's kind; **EV-I3** an EXEV whose signature does not
  verify is never carried or counted.
- **Tests (round 06.7):** X10 X1's run (a habitual cheater in n1, an honest twin n2 and a third n3) with
  MT_BLOCK_EVIDENCE set, then exam-verify with an honest CPU member's settings: an exev line and its .exrw, exit 0;
  X10b one byte of X10's tokens changed: exit 4; X10c X10 verified with MT_BLOCK_CHUNK=0 (another kind): exit 1; X10d
  a false accusation forged by a test head (MT_BLOCK_TEST_FORGE=1, a test switch: it penalizes the honest twin and
  writes its evidence): exit 2; X10e the evidence files scanned for the bytes of the suite's real reference prompt:
  none (EV-I1). The EXRW of X1's decoy under 2 MB on the mini (width 2048: 8 KB a row, under 250 rows).
- **As built (17 Nov: mt-block v2.37 (plan 06.7), llama.cpp-mt-r278b\mt-block-r06-7.exe; tools\mt-block\patches\
  r06-7-evidence.py and r06-7-suite.py; its tests owed).** Where the text above was open, or had to change, named:
  - *The bytes:* as the table, with each vote's hash 16 bytes (the correction in the table). "block" is the block
    identity's 32 hex characters as the HELLOs carry them (32 bytes). "tokens" are each message's input words in the
    log's order (so n_tok is the sum of the messages' rows, refused guesses and rollbacks included): with the head's own
    layers anyone can compute every message's input rows again from them, not only see that the text was made up (E2).
    A record is at most 65,536 bytes and 4,096 words; a longer one is not written ("not written: ..." in the head's
    log; round 277's line stays). exev_parse refuses anything longer, a damaged size, or a signature that does not verify
    (EV-I3). The votes are those of the examinee's kind (the ones I15 counted), with each voter's key.
  - *When:* the parts are kept at the outvote (the log up to the failed message, its votes), since a redo (round 270)
    clears the log; the record and its rows are written at the decoy's end, after its verdicts. In a star the head holds
    every row itself, so the goodbyes do not wipe anything it needs (the chain's "before any goodbye" is plan 04's, when
    members forward rows). A head that crashes first writes nothing (9.9). The head's log: "EXAM EVIDENCE member m (port
    p): N messages to the failed one, W words, V votes; the record B bytes, its rows <16 hex> (R bytes) (9.6b)".
  - *exam-verify:* reads the record raw ("DNEX1" first), or the first `{"exev":"<hex>"}` line of an evidence file, or
    the hex alone. Its checks before anything is loaded: the signature, the votes (the accused's hash and a majority
    against it: the hash most voters other than the examinee gave; the record names no network, so a verifier cannot
    count one vote a network again: named), the rows' hash and each message's input hash, the split given, the model's
    block identity (from the file's tensor table, no load). Then a RAM check (its member's need, about 2 GB with shared
    weights or the file's size more without, plus MT_BLOCK_VERIFY_KEEP_GB, 8, kept free: the drive's rule; a lab
    switch, named), the member as a child process ("member <model> <split> <port>", the caller's environment but
    MT_BLOCK_CARD_OUT: a verifying member offers nothing to the network; on Windows in a job that ends it with
    exam-verify), its output in <exev>.member.txt and .err; a probe until it answers (MT_BLOCK_VERIFY_START_S, 600), its
    kind compared (EV-I2), a join (a plain MTB2 client: no key, untagged; a conv of its own), the messages replayed as
    sent (each within MT_BLOCK_VERIFY_MSG_S, 600), its answer to the failed message hashed, BYE, the member stopped. A
    refused message, a missing answer or a broken session: "agrees with neither (a fault on this side ...)", exit 3.
  - *MT_BLOCK_TEST_FORGE=1 (a test switch, named; X10d):* a lying head: in a decoy, the twin's first matching answer is
    "outvoted" by a made-up majority hash (SHA-256 of "DNILE-FORGED" and its own), the twin penalized and its evidence
    written with every other voter's hash replaced by the made-up one.
  - *X10f (added):* the selftest builds an EXEV of fixed fields signed by the test seed 0..31 and prints its SHA-256's
    first 16 hex ("exev 52275d98fbe2ae17 ok" on v2.37); X10f builds the same bytes in Python (struct, hashlib, the suite's
    ed25519.py) and compares: the format checked by a second implementation (it matched when the code was written).

### 9.7 Bait (P3)
- **Rows (feasible now, exact):** every exam message's rows are unique (E3). The head keeps their hashes and Z2's
  64-byte signatures with the members it sent them to; a dump of hidden states (a dataset sold) that holds them names
  those members.
- **One member, not a pair:** a twin gets the same rows. To name one, a decoy forks at a random late step and each
  member gets its own last user turn (unchecked: bait only), or (c) is used.
- **Text markers (feasible to plant, unknown to catch):** a unique fake name, address or number in a user turn shows up
  outside only if the leaker turns rows back into text well enough; A-C3's measure says how well. A deterrent, and a
  proof when found.
- **Honeytokens (decision 56):** decoy logins, watched mail addresses and wallets catch a member that uses what it read,
  published or not. They need watched services run by many (decision 38): later, with the founder.
- **Proof rules (decision 50; handoff 25.13):** a marker's hash is written when it is issued (the head's record now, the
  directory or a ledger later), so none is invented after; a first hit is a moderate penalty, a severe one needs hits
  from independent examiners.
- **The limit:** bait catches members that leak in bulk. A snooper that reads one user and never leaks or uses anything
  is not caught (handoff 25.22).
- **As specified for the code (plan 06's round 06.8; 17 Nov; built 17 Nov, its tests owed: "as built" below):**
  - *The bait record:* for every decoy, at its end and before its members are told goodbye, one line appended to
    `<MT_BLOCK_EVIDENCE>.bait`: `{"t": unix ms, "head": the head's key, "decoy": SHA-256 of the decoy's user turn (hex),
    "values": [the turn's numbers of 5 or more digits, its name-slot values and its codes (decoy.h's {code:N}, round 514: a rare
    marker of 6-12 of Crockford's letters and digits), each as SHA-256 hex], "members":
    [{"key": a member key, "msgs": [[pos0, rows, "<16 hex: the first 8 bytes of SHA-256 of each row's first 64
    bytes>", ...], ...]}]}`. Hashes only: no row and no text. The head keeps its decoys' texts in its own
    `<...>.bait.text`, readable only by its owner: the line's time and hash are the commitment, the text shows it later.
  - *Finding:* `mt-block bait-find <dump> <bait file>` hashes every 4-byte-aligned 64-byte window of the dump (the first
    8 bytes of its SHA-256) and looks it up among the rows' fingerprints; each hit prints the member keys that got that
    row and the decoy's time. `mt-block bait-find --text <text> <bait file>` hashes every run of 5 or more digits and
    every word pair, and (round 514) every run of 6 or more letters and digits inside a word that holds both, upper-cased, and looks
    them up among "values". Both print hashes and keys only.
  - *What it catches (named limits):* rows leaked as float32 bytes, verbatim; another format (fp16, quantized, a model
    trained on them) is not found by the rows' bait; the values find text only if the leaker turned rows back into
    words well enough (A-C3's measure, round 06.12). The fork (one member a bait) needs a second user turn, which the
    one-answer lab head lacks: hook BAIT-FORK for the program's multi-turn head; until then a bait names the pair
    (examinee and twin), and a three-member decoy's names three.
  - *Proof rules (decision 50):* a hit is evidence when its line was written before the dump's earliest time (the
    record's time; later its hash in the directory: hook BAIT-PUBLISH for plan 03); a first hit costs the named members
    level 2 at this head (I22's outvote, "a leak"); level 3 needs hits from bait records of heads of three networks
    (round 06.9's rule).
  - *Failure cases:* the bait file unwritable: one line in the head's log, the decoy goes on (decision 96); a dump with
    no hit: nothing; a row two decoys share: impossible by E3, and if ever, both lines are printed.
  - *Invariants:* **BAIT-I1** the bait record holds hashes only, never a row or a user's byte; **BAIT-I2** a bait line
    is written before the decoy's members are told goodbye (its time precedes any leak).
  - *A test switch (named):* MT_BLOCK_TEST_LEAK=<file>: a member appends each STEP's rows raw to the file (X11 only).
  - *Tests:* X11 (9.11); X11b bait-find on a real run's leaked rows: 0 hits; X11c bait-find --text on the decoy's own
    text: its values found, the pair named; X11d the bait file scanned for the decoy's text and any 64-byte run of its
    rows: none (BAIT-I1); D5 tools\integrity\test_decoy.py unchanged (the generator's text is the same).
- **As built (17 Nov: mt-block v2.38 (plan 06.8), llama.cpp-mt-r278b\mt-block-r06-8.exe; tools\mt-block\patches\r06-8-bait.py
  and r06-8-suite.py; tools\mt-block\decoy.h; its tests owed).** Where the text above was open, or had to change, named:
  - *The values:* decoy_turn gives, optionally, every slot it fills (its kind and value; a money slot its amount's
    digits); collecting them draws nothing, so the same seed gives the same turn (900 turns of three seeds compared byte
    for byte with the driver of before when it was built; D5 checks it again). The record's values: the name slots
    (name, person, place, product) and the numbers of 5 digits or more. Frankly, the seed makes them weak: its names are
    common first names and places, and its numbers of 5 digits or more are money amounts of 10,000 and more, among 470
    amounts: one value found in a text names nothing; bait-find --text says "(one: weak)" or "(two or more: strong)".
    Rare markers (a made-up name, a long number) are a change of the seed file (the release's, E3), not of this code.
  - *Which rows:* the plan's trap said to skip the template's fixed prefix; that is not enough: a row depends on every
    word before it, so the rows of a turn's first words equal those of any text that begins alike, a real user's too
    (a false hit on an honest member's leak of a real conversation, and X11b would fail). The bait's rows start at the
    turn's end: the position of the <|im_end|> after it (counted by tokenizing "<|im_start|>user\n" + the turn +
    "<|im_end|>"); every later row depends on the whole made-up turn (E3). A msgs entry is [the first kept row's
    position, the kept rows, their fingerprints]. A row narrower than 64 bytes gets no bait (said once).
  - *When (BAIT-I2):* a decoy writes a line at its last step's wait, at a redo (round 270: before its goodbyes), at each
    release (D1, WANT: before that member's BYE) and at its end for whatever is left; each line holds, for each member,
    the messages sent to it since its last line. A member dropped without a goodbye (lag, a deadline) is named in the
    next line. The head's log: "EXAM BAIT: a line for N members, R rows (B bytes) (9.7)".
  - *Where:* <MT_BLOCK_EVIDENCE>.bait (MT_BLOCK_EVIDENCE defaults to <MT_BLOCK_TRUST>.evidence.jsonl); none given: no
    bait (one line in the head's log; the decoy goes on). The turn itself, once a decoy, in <...>.bait.text, opened 0600
    where the system has file modes (Windows: the folder's rights).
  - *bait-find:* the dump read in 64 MB pieces, every 4-byte-aligned 64-byte window fingerprinted; its first line says
    the windows and the time at 2 million a second; then one line a decoy: "BAIT HIT: decoy <16 hex> of t <ms> (head <16
    hex>): N row windows found, given to <key16>, <key16>" (every member that got any of the rows found), and "BAIT: H
    hits in D decoys". --text: every run of 5 or more ASCII digits and every word, pair and triple of words (the
    spec's pairs, with singles for one-word names and triples), the punctuation of both scripts stripped from a word's
    ends; one line a decoy with any value found, its members those of all its lines.
  - *MT_BLOCK_TEST_LEAK=<file> (the member, a test switch, named):* every STEP's rows appended raw, after the step's tag
    is checked; the member's log says so at its start. Never in a release's default.
  - *D5* runs test_decoy.py with tools\mt-block\out\decoy_gen-r06-8.exe (decoy_gen_main.cpp unchanged, the new decoy.h).

### 9.8 States (the head's; a member has none)
- **Before DRAWN (round 587):** the commitment's states come first (economy-protocol-spec 5.6: ANSWERED, COMMITTED, then DRAWN or
  NOTHING).
```
DRAWN --the examinee by the real policy, a twin of its kind from another network--> READY
DRAWN --no member of its kind from another network--> VOID (not started)
READY --the decoy runs: the step loop, the check forced, every vote waited for--> JUDGING
JUDGING --all matched--> PASS (each)        JUDGING --a clear majority--> FAIL (the minority), PASS (the rest)
JUDGING --one against one--> DISPUTED --a third answers--> FAIL / PASS      DISPUTED --60 s, no third--> VOID (both)
any state --a member lost, or dropped for lag or a deadline--> VOID (that member)
READY --the person's turn--> PARKED --a later pause--> READY: the decoy's next turn (decision 247 (b))
READY, its prefill not done --the person's op, a close, the gate closing--> ABANDONED: judged on what was answered (9.5)
every end --> RECORDED: the trust file (exams, clean checks, bans), the evidence (FAIL), the bait record, the aggregate
```
- **Events (I12), in the head's own log only:** "EXAM step k: member m (port p) examined, twin t, kind K", "EXAM PASS |
  FAIL | VOID member m: why". The trust file gets an exams column (its old lines still read).
- **A decoy waits for every vote at its end** (nobody waits for it), where a real answer waits 2 s (section 7): there is
  no late outvote in an exam.

- **Before DRAWN (round 06.5):** `the real answer ended --the draw, p = 0.0526--> DRAWN (a child head) | nothing`;
  `the draw failed to start a child (memory guard, the process) --> nothing (one log line; counted)`.

### 9.9 Failure cases
- **With the economy (round 587):** economy-protocol-spec 5.7's rows hold here too (a stall drawn by form W, a backdated round, a claim
  with no draw, a head that skips a decoy it drew, e within an epoch, the idle cap).
| Case | What happens |
|---|---|
| the examinee answers wrong; a third is found | it FAILs, the twin and the third PASS; its evidence; the ladder |
| the twin answers wrong | the twin FAILs (both are examined) |
| one against one, no third within 60 s | VOID for both; each examined again soon, with another twin |
| examinee and twin wrong alike (one operator) | a false PASS; caught when a third or an honest twin is drawn (one decoy in four has three) |
| no member of its kind from another network | the decoy is not started: VOID; the kind's voids counted |
| the examinee refuses the join (NO_ROOM) | another examinee by the policy; nothing held against it |
| the examinee lost (BYE, crash, lag, a deadline, a trickle) | dropped as in real work (I19); VOID, never FAIL |
| rows that are not numbers | dropped at once (M4); a FAIL (the first one a fault) |
| a member that lies about its kind | it fails against a twin of the kind it claims: FAIL |
| a kind with no other member (by chance or on purpose) | never examined; its answers count as unchecked (I21) |
| a nondeterministic build | its own test shows it; its kind unexaminable; no penalty |
| a member that tells exams by their content (inversion) | not caught by exams; sampling of real work (I21) stays |
| the examining head crashes | the members free their slots (I6); nothing recorded |
| a cheating head reports a false FAIL | its evidence, computed again, proves it false; the network's step needs three networks |
| the decoy reaches the context | it ends plainly, as a real answer does (I16) |
| a member leaks rows or text | the bait record names its receivers; with the fork, it alone |
| a member this head's own conversation holds | not examined by this head then (E9) |
| a member or a network that served the person's conversation in this process | never a decoy's member (E9; 9.4's fifth) |
| the person's turn while a decoy runs | the decoy parked, its next turn in a later pause (decision 247 (b)) |
| the person's op while the decoy is still starting, a close, the gate closing | abandoned at once; judged on what was answered (9.5) |
| a new install (no figures of its own) | the release's default figures |

### 9.10 Invariants
- **With the economy (round 587):** EX-I1's decision to run a decoy is ECO-I21's (the commitment, its witnesses, the
  beacon), the examinee's choice still the head's; E8 gains ECO-I26 (every answer with network work carries a commitment).
- **E1 The same messages:** an exam uses only messages, fields, values, sizes and orders that a real conversation of the
  same head uses, made by the same code; the member's program has no exam path.
- **E2 No user's words:** an exam's text comes only from the release's seeds, the head's random numbers and the members'
  answers.
- **E3 Never twice:** every exam's user text is new and used once; none is a seed verbatim; it shares with real
  conversations only the template and the system prompt. In a served conversation (9.13) a head's own decoy projects
  (system texts) and openings, made by its generator, are reused across that head's decoys: as many active at once as the head
  has active real clusters, used by the real clusters' use shares, each until a count drawn from the real clusters' counts and
  retired after any second reading, FAIL or stall of a decoy that used it, every decoy carrying it closed at any mark (decisions
  247 (a), 250, 251, 254, 256, 258); none is a seed line verbatim or shared across heads, and the bait's rows start after them (9.7).
- **E4 Its kind judges:** a verdict comes only from members of the examinee's kind from other networks, or from the head
  computing as that kind; another kind never passes or fails an exam.
- **E5 Every message:** every message the examinee answered is compared before the verdict; a PASS needs all matched.
- **E6 No single word:** a FAIL needs a clear majority of its kind (I15) or the head's own computation; one against one
  is VOID.
- **E7 Checkable by anyone:** a FAIL's evidence lets anyone with a member of the kind compute it again, and holds
  nothing of any user.
- **E8 No trace:** what a member gets for an exam (its receipt, reputation, every message to its end) equals a real
  conversation's, its pay too (decision 95);
  exam results leave the head only aggregated and delayed, or as a FAIL's evidence.
- **E9 Users first:** a head runs no decoy while its user's answer is being written, nor at a member, or a network,
  that served its own conversation in this process (round 583), nor on any device that a session of that conversation reached
  in this process, live, parked, released or lost (rounds 591-596, decisions 250-252); its user's op never waits on a decoy
  member; at its user's op the node drops the decoy's bytes not yet on the wire, and while its user's answer streams no decoy
  byte is written or forwarded but the step in flight's (rounds 592-596, decisions 252, 254, 256 and 258); its user's own conversation is never classed or held
  (decision 254); at a member a decoy is one session among others (fair turns, I3), under its owner's ceiling.
- **E10 A FAIL is an outvote:** it enters decision 91's ladder as one (I22); a VOID never penalizes.
- **E11 Flat odds:** the chance that a session is an exam is the same whatever a member can observe; it reads no
  member's report (T4).
- **E12 Bait names its readers:** every exam message's rows are unique and recorded with the members that got them.
- **E13 Examinable kinds only:** exams count for a kind only once its honest members are shown bit-identical.
- **E14 Real heads only:** only a head that carries its own users' conversations sends exams, at a share of them (a
  device that only examined would be known by its key).
- **EX-I1 (06.5):** the decision to run a decoy and the choice of its three members depend only on the head's random
  source. **EX-I2:** a decoy never starts before the real answer's end, never holds the head's model twice, and never
  draws another decoy. **EX-I3:** a decoy's text and log never reach the user's file. **EX-I5 (restated in round 583; in rounds 591-596):** in a chain
  a member is examined at e of its sessions: in the star every block a stranger serves in the head's real chains is examined,
  its checker by I21's real share and a block left unchecked given a second reading (9.5, 9.13); in the ring only the
  examinee's block gets a twin, every other block checked by the per-block draw of real work, and the decoy share is
  B x e (9.5).

### 9.11 Tests (the mini 35B suite, tools\mt-block\suite\run_suite.py)
- **With the economy (round 587):** X15 becomes ED1 (economy-protocol-spec 5.10); X12 is rewritten on a test beacon.
New switches, named: the head's MT_BLOCK_EXAM (1: this run is a decoy, its user's text from the generator, the check
forced, every vote waited for; a chance: after its answer the head runs a decoy with that chance: the schedule),
MT_BLOCK_EXAM_SEED, MT_BLOCK_EXAM_THIRD_S (60); test only: MT_BLOCK_EXAM_TEXT (a given text, X4), MT_BLOCK_EXAM_ANY_NET
(a twin from any network, X8's control), the member's MT_BLOCK_OBSERVE (each message's type, pos0, rows and arrival
time; never data) and MT_BLOCK_TEST_LEAK (it writes the rows it gets to a file, X11). Existing: MT_BLOCK_CHEAT,
MT_BLOCK_CHUNK=0 (another kind), MT_BLOCK_TEST_SAYS_REFUSED, MT_BLOCK_CANDIDATES with networks, MT_BLOCK_TRUST. E8, the
first half of E9 and E14 are checked with the app and the receipts (Phase 4). X4's timing counts after ten passes.

| # | Case | Pass | Checks |
|---|---|---|---|
| X1 | a habitual cheater (noise:0.01, network n1) examined; an honest twin (n2) and third (n3) | "EXAM FAIL" for it, PASS for the others; PENALTY "taken as a fault"; the evidence holds the decoy's tokens and rows | E5 E6 E10 |
| X2 | an honest examinee and twin | PASS for both; votes compared = messages answered; exams and clean checks +1 in the trust file; its text the same decoy's (seed) through one member alone (I2) | E1 E5 |
| X3 | the only other member is another kind (MT_BLOCK_CHUNK=0) | "EXAM VOID: no member of its kind"; no step sent; no penalty | E4 E13 |
| X4 | the member's view (MT_BLOCK_OBSERVE): a real head with prompt P, then a decoy given P | the same types, pos0 and rows in the same order; the same HELLO but the instance; the medians of the gaps between steps within 20% | E1 |
| X5 | the generator: 1000 decoy turns (seeds 1-1000); a marker planted in the head's prompt file and journal | all different; none a seed line; the marker in none; the lengths follow the release's figures (KS distance under 0.1) | E2 E3 |
| X6 | an honest examinee, a cheating twin (noise:0.01), no third | a DISPUTE, then VOID for both after the wait; no penalty | E6 E10 |
| X7 | X1's member examined again (the same trust file) | FAIL "taken as cheating"; kept out 48 h | E10 |
| X8 | cheaters A and B in n1 (the noise's fixed seed: the same wrong rows), honest C in n2 | A's twin is C, never B: A fails. Control (MT_BLOCK_EXAM_ANY_NET=1, C absent): twin B, a false PASS: the rule is what catches it | E4 (T2) |
| X9 | a real head and another head's decoy at one member at once | the real text the reference's word for word, its steps within I3; the decoy in its own session | E9 |
| X10 | `mt-block exam-verify` on X1's evidence alone, with an honest member of the kind | the majority's hash, not the accused's | E7 |
| X11 | a leaking member (MT_BLOCK_TEST_LEAK) examined, with and without the fork | its file's rows map through the bait record to the decoy's two receivers; with the fork, to it alone | E12 |
| X12 | the schedule (MT_BLOCK_EXAM a chance, a fixed seed) with members of two networks saying they refused joins | whether a decoy runs, and its examinee, the same as without them | E11 |
| X13 | a member that answers one input twice differently (noise:1e-6, a nondeterministic card) | its own test says so at load; its kind not examinable; no exam penalizes it | E13 |
| X12b | MT_BLOCK_EXAM=0.0001, seed 7 (round 06.5) | no "EXAM DRAWN", no decoy file | E11 |
| X6b | X6's setup, MT_BLOCK_EXAM_THIRD_S=5 (round 06.5) | VOID for both "no third within 5 s" within 20 s of the dispute; no PENALTY | E6 |
| X14 | MT_BLOCK_EXAM=1, MT_BLOCK_EXAM_THREE=1; examinee n1 cheating, twin n2 cheating the same way (one operator), third n3 honest; then the EXEV verified by members of n4 and n5 (round 06.9's EXVF; decision 111) | the third drawn from n3 joins; at the decoy the two networks' majority stands (n3 outvoted there); after the verification the EXEV is false: n1 and n2 each get an outvote ("lied in an exam's evidence"), n3's ban from it lifted | E4, T2, LAD-I2 |
| X15 | the selftest (round 06.5) | the draw line within its bounds | EX-I1 |

Built 17 Nov, not run (round 06.5: tools\mt-block\patches\r06-5-suite.py, mt-block v2.35): X12, X12b, X6b, X14 (UNSETTLED: 9.5's
"as built"), X15; X6b runs 128 words (a decoy of 64 may end before a 5 s wait), X14 uses seed 1's decoy.
Built 17 Nov, not run (round 06.6: tools\mt-block\patches\r06-6-suite.py, mt-block v2.36): X4 (its ten passes inside the case), X9,
X16, X17 (block-layer-spec I17's "as built").
Built 17 Nov, not run (round 06.7: tools\mt-block\patches\r06-7-suite.py, mt-block v2.37): X10, X10b, X10c, X10d, X10e, X10f (9.6b's
"as built").
Built 17 Nov, not run (round 06.8: tools\mt-block\patches\r06-8-suite.py, mt-block v2.38): X11 without the fork (named: hook
BAIT-FORK), X11b, X11c, X11d, D5 (9.7's "as built").
Built 17 Nov, not run (round 06.9: tools\mt-block\patches\r06-9-suite.py, mt-block v2.39): X14 written again by decision 111 (round
06.5's version replaced: the decoy's majority stands, then the EXEV verified by n4 and n5 is false: n1 and n2 outvoted, n3's ban
lifted), L3a, L3b, L3c, AP3, AP4, AP4b (6b's "as built"); KR2 checks the trust line's eight fields (twelve since plan 03.9:
round 340, decision 180 (4)).
First run (round 338, the whole suite on v2.132): every exam-verify the suite ran said "cannot compute here": its own member
refused to serve (decision 131: the lab's backends cannot wipe) because the suite's verify() did not give it the test switch its
members get (MT_BLOCK_TEST_NOWIPE_OK); X10, X10c, X10d, X14, X14b, L3a, L3d and AP3 failed by it, before any of their own checks
(round 340, decision 180 (13): the switch given). X11 and X11c: the decoy of seed 12 ended at its fifth word (0.7 s), before its
twin joined, so its bait named one receiver; the cases now name the decoy's receivers by its own log, the leaker among them
(decision 180 (14); E12's rule unchanged: every exam message's rows are recorded with the members that got them).

### 9.12 What it needs elsewhere
- **With the economy (round 587):** the beacon (economy-protocol-spec 5.1: drand, decision 244).
- **One place a conversation, not a device (I17):** a member keeps one place a head instance (mt-block.cpp:762-767),
  and the instance becomes the device key's fingerprint (block-layer-spec 5): a head could not hold a decoy beside its
  own conversation at one member, and members could follow all its sessions.
- **Receipts that name neither exams nor checks** (ideas-backlog 3 lists "the steps checked and how" and "the exams it
  passed").
- **A kind measured, not said:** a member names its own kind (HELLO_OK); a unique kind escapes every exact check, and
  exams measure a kind only where a twin of it exists. Specified by section 10; built 17 Nov (plan 06's round 06.2,
  mt-block v2.31), its tests owed.
- **The member's own test** (decision 91): public vectors for its kind, run twice; it also shows a kind bit-identical.
  Specified by section 10; built 17 Nov (plan 06's round 06.2, mt-block v2.31), its tests owed.
- **The head's block as a member's kind** (option c): today's lab fallback votes as "the head itself" and decodes whole
  messages, not 64-row chunks (mt-block.cpp:1419-1427, 2091-2100).
- **A numerics version in the kind:** the kind holds the whole program version (mt-block.cpp:878), so every release
  splits the kinds and leaves fewer twins and checkers.
- **The ring** (block-layer-spec 13): an examinee and its twin need the same input rows; the upstream lead feeds both.
- **The order to build:** the generator (X5); the exam mode on I21's code (X1-X3, X6-X8, X12); the member's view (X4,
  X9); the evidence and its verifier (X10); bait (X11); the member's own test (X13).

### 9.13 A served conversation's hidden exams (HS-O3; designed in rounds 590-596, 28 Nov 2026: docs\plans\hs-o3-design.md, eighth version, on decisions 247, 249 (f), 250, 251, 252, 254, 256 and 258; not built)
- **Where it applies:** a head that serves a conversation (`mt-block head-serve`, block-layer-spec 7z). There this section and the
  design hold for the draw, the abandon and the chain, and 9.8's states are the design's 3.3. The one-shot head keeps 9.5.
- **The draw (decisions 162 (2), 224, 244):** one a head process, at its first answer (j = 1) when a stranger served it. A
  commitment c = BLAKE2b-256("DNILE-EXC2" | s) at every answer's end in a T_ENDC the head signs (block-layer-spec 5), sent to the
  members that voted in that answer, witnessed by the answer's stranger members (T_WIT, one a device: each signs c with
  its clock's round n_m and its node's newest verified round n_vm with that round's signature;
  its own bit saying the head is a stranger to it goes only into its sealed record), the first T_WIT of
  each key acknowledged at once by the head (T_WACK, signed over its hash, status and arrival), and never a park before it. Form
  D: drand quicknet's grid round r, the first multiple of 10 at or after max(n_h, each counted witness's m) + 30, m its proven
  n_vm and its clock at most 100 rounds past max(n_h, n_vm); d =
  BLAKE2b-256("DNILE-EXDRAW2D" | s | c | the chain's hash | r | SHA-256 of the round's signature). Form W, the witnesses'
  signatures alone, only when the head's node verified no new round for 600 s of its monotonic clock; voided only by a witness's
  verifying signature of a round more than 100 rounds newer than the head's; never labelled "witnessed". A withheld or late
  T_WIT changes nothing in the draw; no single member voids one. Never in the other form, at another answer or in another
  process. `mt-block draw-verify` checks a record from public data and computes its label: "witnessed" only for form D with the
  witnesses' own records (WREC: the head's signed T_ENDC, the T_WIT, the T_WACK) and none against it; a member's word alone
  lowers it to "an honest head's draw, bounded by the cap", which costs nobody; only the head's own signed contradiction makes
  a draw unverified (economy-protocol-spec 5.11).
- **The rate (decision 243):** e(N) by economy-protocol-spec 5.3's formula, 150 permille falling to 50, N from the root two epochs
  back (0, so 150, until the ledger exists); the threshold calibrated by the release's CAL table, one number a (blocks, uplink
  class), so the realized share meets e (the design's SX27) in every cell the pauses serve; the cells they cannot serve, where
  decoys seldom run whatever the CAL, are named and reported apart (the design's 3.6c: most cells under the reviews' pause
  models, almost none when half of sessions end left idle), so the table and the published list come from measured pauses
  (decision 257 (c)), those members examined by I21's live checks alone.
- **The decoy (decisions 245, 247 (b), (e), (f), 250, 251, 252, 254, 256, 258):** in the head process on its own contexts, in the pauses while the
  person reads, his state and the decoy's swapped in RAM after each is rolled back to its place (set back in its own cells);
  parked at each of his ops at once (a step in flight rolled back to its start, finished through every block and then by a slot that never makes him
  wait on a decoy member; an abandoned prompt's tail done by a catch-up before the decoy's next step) and continued in a later
  pause; carried to a later pause or process of the same model when it cannot start; closed and resumed as his conversations
  are. Its prompt's head part is made in pieces before any join; every stream, his and its, goes under the link's own control
  with no class (decision 254); it sends only while he reads, a prompt only when his pause is very likely (0.95) to outlast its
  joins and prompt; at his op the node drops its bytes not yet on the wire, and none of its bytes is written or forwarded while
  his answer streams but its step in flight's through every block; a decoy left owing a member a prompt's rows then (a stall)
  is closed at once with every decoy of its project or opening, as at any other mark of the project (a prompt cut by a close, a
  second reading, a FAIL, a close for the host), a plan carrying it drawn again; a lost member's replacement joins and is fed
  only under the fit, and a member lost mid-step at his op closes the decoy. Its head part runs while he reads under only-idle, window, pause, schedule and a metered
  line below its ceiling, its bytes counted as his own; battery, temperature, full_screen and the month's ceiling stop it (a
  second reading, with no compute, only full_screen and the ceiling).
- **Its members (E9; 9.5's chain rule):** the head's real chains' classes, never a device a session of the person's conversation
  reached in the head's process; the person's chooser skips a device holding a decoy's session and its network, and takes one
  only by closing that decoy; I21's real checker share; a
  second reading for a block left unchecked; a third reading in one block of four.
- **Its shape (9.2):** the head's own figures, counts only, kept on the device (lengths, turns, gaps, stops by tenth, continues,
  resumes, languages by a character-trigram identifier with a language the seed lacks counted apart, the shares of system texts
  and repeated openings counted by tags whose key the engine derives from its history key and gives in the open, never on disk);
  decoys' own projects and openings, as many as the head's active real clusters (E3).
- **Judged on what was answered:** PASS when every message the examinee answered was compared (by its checker or a second
  reading) and matched; FAIL by a clear majority of its kind (E6); else VOID (E10).
- **The beacon:** the device's node keeps the newest verified round and the grid rounds of its last two hours (counted from that
  newest round, never from the wall clock) on a fixed schedule (one relay every 15-20 s whatever happens, 60-80 s on a metered
  line and at its ceiling, counted as the owner's own bytes; pushes to at most 3 partners at its polls, none on a metered line;
  pulls of at most 64; duplicates compared before any check; a partner cut after 3 bad rounds); a head or member reads them on
  loopback only; a round is used only when canonical, not infinity, in G1, and verified with blst's min-sig core verify, the
  DST BLS_SIG_BLS12381G1_XMD:SHA-256_SSWU_RO_NUL_ and SHA-256 of the round as 8 bytes big-endian.
- **Invariants and cases:** the design's SX-I1 to SX-I49 and SX1 to SX43 (with SX10b and SX16b). 9.11's X15 and the economy's ED1
  are replaced by SX1.

## 10. The member's own test and the kind (specified 17 Nov 2026: plan 06's round 06.2; built 17 Nov: mt-block v2.31 (plan 06.2), llama.cpp-mt-r278b\mt-block-r06-2.exe, tools\mt-block\patches\r06-2-own-test.py and r06-2-suite.py; its tests owed, 10.12)

### 10.1 Why
- Every exact check (I15, I21, the exams of section 9) rests on one fact: two members of one kind give the same bytes
  for the same messages (block-layer-spec I2). Today a kind is what a member says: "CPU <the processor's name> |
  mt-block v2.28 (round 300c) | chunks 64" (mt-block.cpp, run_member). A member that says a kind nobody else has
  escapes every exact check (open item C.10); a broken or nondeterministic card says the kind of a good one; and every
  release splits the kinds (open item C.12).
- Decision 91 gives every member its own test: public vectors, computed twice at its start (section 6, appeal 2).
  This section makes its result the kind: two members share a kind exactly when their blocks computed the same bytes
  for the same public vectors, twice each. E13 (9.10) is then met by construction: a twin is a member whose own test
  gave the same bytes.
- It also ends a first fault's bench early (decision 91: "benched until it passes its own test": 10.7), and gives the
  lab a digest to compare one device with itself across runs (plan 01's K11 on the Mac).
- **Not a proof against a cheater:** a member can compute the vectors honestly and cheat elsewhere. The own test
  measures sameness and faults; cheating stays the job of the checks (I15, I21) and the exams (section 9).
- **Never a stop (decision 96):** the test runs only when the member has no session; a member whose test shows it
  nondeterministic still works (unexamined); nothing waits for it at any head.

### 10.2 The public vectors
- For a member of block B with its block identity `id` (the "model" its HELLO_OK carries: 32 lower-case hex
  characters, the first 128 bits of the block's SHA-256: mt-block.cpp, block_identity), row r (0 to 650) and element
  e (0 to n_embd - 1):
  ```
  H(r, q) = SHA-256( "DNILE-VEC1" | id | LE32(r) | LE32(q) )        q = floor(e / 8)
  u       = LE32( bytes 4j .. 4j+3 of H(r, q) )                     j = e mod 8
  x[r][e] = ((u >> 8) - 2^23) * 2^-21                                a float32
  ```
  "DNILE-VEC1" is its 10 ASCII bytes, `id` its 32 ASCII bytes, LE32 a 4-byte unsigned little-endian integer: 50
  bytes hashed, one SHA-256 for eight elements (the file's own SHA-256, the one mt-block selftest checks). x lies in
  [-4, 4); it equals ((u >> 8) * 2^-24 * 2 - 1) * 4.
- **Exact everywhere:** (u >> 8) - 2^23 is an integer of magnitude at most 2^23, so its conversion to float32 is
  exact, and a product by a power of two is exact. It is computed so (an int32, converted, times 2^-21): the same
  bytes on every platform, compiler and library (OWN-I1).
- **Never a library generator:** not `std::normal_distribution`, `std::uniform_real_distribution` or any other: their
  output differs between MSVC, libstdc++ and libc++ (v2.28's warm-up, `std::mt19937 g(4242)` with a normal
  distribution in run_member, would give the Mac other rows).
- The rows are made by the member from its own block's identity, at each own test, and wiped after it (wipe_vec).
  They are never sent or received, and hold nothing of any user. The name "DNILE-VEC1" names this formula and the
  run of 10.3: another layout gets another name (and so other digests: no kind spans two layouts).

### 10.3 The run, twice
- **The calls.** One own test is two runs. A run is these 13 calls, in this order, on one sequence, the positions
  contiguous from 0 (651 rows, positions 0-650; the vectors' row r at position r):

| Calls | Rows each | pos0 | What it stands for |
|---|---|---|---|
| 1 | 512 | 0 | a prompt's whole message (8 chunks of 64 on a chunked member); its time is t512 |
| 2 | 64 | 512 | one whole chunk |
| 3 | 37 | 576 | a message's or a chunk's last part: shorter than a chunk, longer than 8 rows |
| 4-10 | 8, 7, 6, 5, 4, 3, 2 | 613, 621, 628, 634, 639, 643, 646 | a step with guesses (on the card, 1 to 8 rows run other kernels than more rows: src\llama.cpp\ggml\src\ggml-cuda\mmvq.cuh, MMVQ_MAX_BATCH_SIZE 8) |
| 11-13 | 1 | 648, 649, 650 | a plain step; t1 is the median of their three times |

- **The session's path.** Each call goes the way a session's STEP goes (mt-block.cpp, member_compute): its chunks of
  S.chunk rows, its pipeline copies (MT_BLOCK_INFLIGHT), the batching worker when the member batches, and the output
  rows read as an answer's (rows_ok). A run's first call starts from an empty sequence, as a new session's does (its
  sequence and its copies cleared). So the bytes a kind names are the bytes a session gets for those shapes (KIND-I1).
  The member's cheat switches (MT_BLOCK_CHEAT: test only) act on sessions' answers and never on the run.
- **Finite:** every output value is checked; one that is not finite (NaN, Inf) fails the run.
- **The digest:** D = SHA-256 over every output value of the run as IEEE-754 binary32, little-endian (the bytes an
  ANSWER carries), call after call, row after row, element after element. D16 = its first 16 lower-case hex
  characters (64 bits).
- **Zeroed:** after each run, the run's sequence and its copies leave every cell and the scratch is zeroed, as at a
  session's end (mt-block.cpp, member_zero: llama_mt_zero_seq, llama_mt_zero_scratch; privacy-spec 5, P1; its log
  line `ZERO session <s> (the own test): ...`). Z1's audit
  counts nonzero bytes in empty cells, so a sequence left behind would fail Z1. The vectors and the outputs are wiped.
  A zeroing that answers -1 (memory of a kind it does not know) fails the run, as it stops v2.28's start.
- **Twice:** run 1, zeroed, run 2, zeroed. The two D equal: the test passed, the member is deterministic for these
  calls. They differ: it is not, and its kind is shared with nobody (10.4).
- **Its figures:** run 2's call 1 time is the member's t512, and the median of its calls 11-13 its t1 (said in
  HELLO_OK and the card: the head's first deadlines, block-layer-spec 5). They replace v2.28's warm-up (one unchunked
  512-row decode of random rows, then three 1-row calls at positions 0-2: mt-block.cpp, run_member). On a chunked
  member t512 now counts the 8 chunks a real 512-row message costs (longer deadlines, never shorter); t1 is measured
  at positions 648-650. OT4 bounds the start's time and t1.
- **The log** (the suite reads these lines):
  - `MEMBER own test: <D16>, both runs the same (512 rows in <t512> ms, one row <t1> ms; <s> s in all)`
  - `MEMBER own test: the two runs differ (<D16 of run 1>, then <D16 of run 2>): its kind is shared with nobody`
  - `MEMBER own test failed: <why>` (a call refused, a value not finite, the zeroing refused)
  - a scheduled test (10.6) writes the same lines with "own test (scheduled)" in place of "own test", or
    `MEMBER own test (scheduled): a session opened: left for later`; with the hold switch below, once,
    `MEMBER own test (scheduled): held (a test switch)`; a kind it changes: `MEMBER kind: <kind> (its own test
    changed it)`. "MEMBER warmed" is no longer written; "MEMBER ready" and "MEMBER kind" are, as today, after the
    start's test.
- **Test switches** (each named "a test switch" in a code comment; deterministic, no generator):
  - MT_BLOCK_TEST_NONDET=1: every value of run 2's output multiplied by (1 + 2^-20) before the digest (about 1e-6
    relative: a nondeterministic card; X13); =2: every value of both runs of every scheduled test so multiplied (a
    card that changed under the member; OT6);
  - MT_BLOCK_TEST_OWN_FAIL=1: a NaN in run 1's last row at the start; =2: the same at the first scheduled test (OT7);
  - MT_BLOCK_TEST_OWN_HOLD=<file>: a scheduled test waits before its call 4, not holding the model, while the file
    exists (OT5).

### 10.4 The kind
- **Its form.** The head compares the whole string, byte for byte, as today (mt-block.cpp: the check's draw, the
  votes, checker_for; nothing there changes, only the string's content):
  ```
  kind  = first [" | batches"] [" | chunks " C] [" | shared weights"]
  first = "own " D16                        both runs the same
        | "nondeterministic " D16 " " R8    the two runs differ: D16 is run 1's; R8 is 8 lower-case hex characters
                                            from the system's random source, new at each such test
  ```
  The modifiers are today's, in today's order (mt-block.cpp, run_member): batches when MT_BLOCK_BATCH=1, chunks C when
  S.chunk > 0 (64 by default), shared weights when MT_BLOCK_SHARE_WEIGHTS=1. From plan 06's round 06.3, ` | n<N>`
  (the numerics version) follows them. At most 200 bytes (the directory card's F_KIND); under 80 in practice.
- **What leaves it:** the device's name ("CPU " and the processor's description, the card's backend name and
  description, or "RPC " and its address) moves to HELLO_OK's "dev" (10.5). The program's version leaves it too: a
  release that leaves the arithmetic alone no longer splits the kinds (open item C.12; 06.3 adds the numerics version
  for what the vectors cannot see).
- **The modifiers are said, not measured:** the run alone cannot show batching (alone, a batch holds one job). A lie
  in them can only make a kind nobody else shares, or claim one whose bytes the member must then match (I15).
- **The same kind:** two members of one block with one kind computed the same bytes for the vectors, twice each, and
  set their session paths alike. In the lab the CPU members are expected to be one kind and a card member another
  (round 266b: rows about 2% apart); OT1 and OT2 check it.
- **Signed as today:** the greeting's signature covers the kind (mtid::greeting; block-layer-spec I23), so it covers
  D16; the signed text's format is unchanged.
- **The card** (directory-spec 4a, F_KIND) carries the kind as it is, and so no longer names the device. "dev" is not
  on the card: the card has no field for it (directory-spec 4a's to add if ever wanted).

### 10.5 HELLO_OK: "own_t" and "dev"
- The payload stays one JSON object in a control message (type HELLO_OK, at most 4096 bytes: CTL_MAX). Two fields are
  added before "version"; nothing is removed, renamed or moved:
  ```
  {"v":2,"model":"<id>","split":S,"last":L,"n_embd":W,"kind":"<kind>","inst":"<16 hex>","free":F,"refused_s":R,
   "inflight":I,"warm":1,"t1":T1,"t512":T512,"own_t":OT,"dev":"<dev>","version":"<version>","desc":"<desc>",
   "giving_way":G,"key":"<64 hex>","eph":"<64 hex>","sig":"<128 hex>","pv":P[,"minver":"<hex>"]}
  ```
  - "own_t": a JSON integer: the unix time in seconds, by the member's clock, at which the last own test whose two
    runs gave the same digest ended; 0 if none has (a member whose runs differed at its start says 0).
  - "dev": a JSON string: the device's name the kind used to hold (cleaned as every string there: no '"', no '\', no
    control byte), at most 160 bytes. Logs only: a head never compares it, never votes by it and never writes it in
    the trust file or the evidence.
  - "warm" stays 1; "kind", "t1" and "t512" are the own test's (10.3, 10.4).
  - Its size: the member builds the object up to "giving_way" in a 1024-byte buffer (mt-block.cpp,
    member_hello_ok); with the kind at most 200 bytes, the model's description at most 159 and dev at most 160, that
    part stays under about 820 bytes. A longer field would cut the object and lose the key's fields that follow it
    ("shows no key"): the bounds are kept, or the buffer grows with them.
- **Not signed:** "own_t" and "dev" are outside the signed text. Named: "own_t" is the member's word in any case
  (10.7); signing it would change the greeting's format for every head. The link seals every packet between two
  devices (block-layer-spec 5, Security).
- **Old sides:** a head before this round ignores both fields and compares kinds as before. A member before it sends
  neither: the head reads own_t 0 and no dev; that member's kind holds its version ("... | mt-block v2.28 ..."), so it
  never shares a kind with a member of this round (no twin across the change, as at every release before it).

### 10.6 When it runs
- **At the start:** once the block is loaded and its identity computed, before the door opens and before "MEMBER
  ready", on the sequence of slot 0 (no session can exist: the door is not open). The batching worker, when the member
  batches, starts before it. It always runs: MT_BLOCK_WARM (v2.28's switch to skip the warm-up) is retired, since a
  member without its own test has no kind.
- **Again, scheduled:** MT_BLOCK_OWN_EVERY_H hours (a setting: 6 by default; 0 = at the start only; a fraction is
  allowed, for tests) after the last completed own test (both runs ran, the same or not), at the first moment when no
  session is open (g_sessions 0), no session has ended in the last 60 s, and the member does not give way to its owner
  (block-layer-spec 8, G1). The member's watch (round 284's) starts it in a thread of its own, so the watch goes on
  reading every 2 s and giving way is seen during the test. It takes one free slot for its sequence (not counted in
  g_sessions; HELLO_OK says one free session fewer while it runs) and takes the model in turns, as a session does
  (I20: fair turns). At each of its turns on the model it first looks: a session open, or the member giving way, and it
  stops there, zeroes what it computed, frees its slot and changes nothing (`a session opened: left for later`); it is
  tried again at the next quiet minute. A session that joins during it waits for one of its calls at most (one chunk
  on a chunked member).
- **Its result:** both runs the same: own_t moves, t1 and t512 become run 2's, and a new D16 changes the kind at once
  (the log line; the card's next writing carries it). The two runs differ: the kind becomes "nondeterministic ..." and
  own_t stays. A run failed: the member takes no new session (HELLO_OK "free" 0; a join gets ERROR(NO_ROOM) "its own
  test failed") until an own test passes, tried again after min(10 minutes, the period); a session that joined during
  it goes on, its head judging its answers (M4, I15).
- **The kind changes only where no session sees it:** the result (S.kind, S.t1, S.t512, own_t) is written under the
  slot table's lock, and only if no slot but its own is in use at that moment (else it is dropped, as above); every
  reader (the greeting, the card's writer) reads them under that lock. So a session's greeting shows the kind that
  holds to the session's end (KIND-I3).
- **Why scheduled at all:** a driver update or a failing card changes what a device computes while its member runs;
  the schedule makes the kind follow, and lets a benched member pass its test without a restart (10.7).

### 10.7 The fault's bench (decision 91; section 6, appeal 2)
- A member's first outvote with a head is a fault: I22's 24 h, "taken as a fault" (mt-block.cpp, penalize: 24 x
  2^(outvotes - 1) hours). Decision 91: it is benched until it passes its own test.
- **The rule (the head, at a greeting whose key is proved, I23):** with t this head's record of the member (the trust
  file), if t.bad = 1, the ban still runs (t.ban_until later than now) and own_t x 1000 > t.ban_until - 24 h (its own
  test passed after the ban began), the bench is lifted:
  - the record's ban ends now: t.ban_until = now, and the trust file is written (t.bad stays 1; the clean checks, the
    exams and the evidence line are unchanged);
  - the exclusion the record gave the candidate is withdrawn; an exclusion of this conversation (I19: a mismatch, a
    deadline) stays;
  - the head's log: `BENCH lifted: member port <p> passed its own test after its fault (decision 91)`.
- t.bad of 2 or more is never lifted by own_t: those outvotes are cheating (48 h, doubled each time), and time ends
  them (appeal 1).
- **Named:** "own_t" is the member's word (its clock, not signed). It buys a cheater nothing it would not get 24 h
  later, and its next outvote is cheating whatever it says. A member whose clock is behind waits the 24 h.
- The member is not told that a head benched it (that head's goodbye carries no reason). It passes its test again at
  its next start or scheduled test, else the 24 h end the ban. Decision 91's "its owner is told to check it" is met
  by the device's own test (decision 108: the owner is told only what the device found itself; 10.13).

### 10.8 The head, and a kind nobody shares
- **No new rule:** a kind is a string compared whole (KIND-I1). A member whose kind nobody else in reach shares:
  - is checked by no member of its kind (I21: "no candidate of the lead's kind from another network ... not checked
    for integrity now"); another kind catches faults only (I15's tolerance);
  - leads as I22 lets an unchecked member lead (C.10, round 280: a new one follows an established one; with no
    established member the conversation runs unchecked and the head records it);
  - is never examined: its decoy is VOID ("no member of its kind from another network": mt-block.cpp, exam_verdict),
    never a penalty (E13, 9.9);
  - serves: nothing stops (decision 96).
- **Nondeterministic:** such a kind by construction (KIND-I2). The head says so at the member's first greeting in the
  conversation: `KIND member <id> (port <p>): its own test gave two answers (nondeterministic): no twin, unexamined`. A
  label in the head's own log only (decision 97: the user is told nothing).
- **What the head reads:** "own_t" (for 10.7) and "dev" (its log only) beside "kind" (mt-block.cpp, hello_ok). A
  member's kind is read at its greeting and never changed in a session (today's code: a member's kind is set at its
  greeting only, and a second greeting is refused). A trust file keeps working: a member's name is its key, not its
  kind (I23).
- **A kind that changed between a probe and a join** (a scheduled test in between): the join's greeting decides. A
  checker drawn by its earlier kind that shows another one at its join is no checker of the lead's kind, and another
  is drawn (today's draw counts a checker only while its kind is the lead's).

### 10.9 States (the member's; the head has none for it)
```
LOADED  --run 1, zeroed, run 2, zeroed: the same--> SERVING (kind "own D16", own_t now)
LOADED  --the two runs differ--> SERVING (kind "nondeterministic D16 R8", own_t 0)
LOADED  --a run failed--> NOT STARTED (exit 1; no "MEMBER ready")
SERVING --the period passed, no session for 60 s, not giving way--> TESTING (one slot held)
TESTING --a session opened, or giving way (seen at its next turn)--> SERVING (nothing changed; tried at the next quiet minute)
TESTING --the same--> SERVING (own_t now; kind "own D16'": changed when D16' differs)
TESTING --the two runs differ--> SERVING (kind "nondeterministic ...", own_t as it was)
TESTING --a run failed--> OUT OF ORDER (no new session) --min(10 min, the period), quiet--> TESTING
```

### 10.10 Failure cases
| Case | What is seen | What the program does |
|---|---|---|
| the two runs differ (a hot card, a nondeterministic build, MT_BLOCK_TEST_NONDET=1) | "the two runs differ" | kind "nondeterministic ...", own_t unchanged; it serves; no twin, never examined (E13), never penalized for it; a later scheduled test may give "own" again |
| a run fails at the start (a call refused, no row, out of memory) | "MEMBER own test failed: <why>" | the member does not start (exit 1) |
| a value not finite in a run's output | the same | a failed run |
| the zeroing answers -1 (memory of a kind it does not know) | the same | a failed run: it does not start (P1, as v2.28's start) |
| a scheduled run fails | "MEMBER own test (scheduled) failed: <why>" | no new session until an own test passes (HELLO_OK free 0; a join refused NO_ROOM "its own test failed"); tried again after min(10 min, the period); a session that joined during it goes on, judged by its head (M4, I15) |
| a session opens during a scheduled test | "a session opened: left for later" | the test stops at its next turn and changes nothing; the session waited one call at most; tried at the next quiet minute |
| the member must give way during a scheduled test | the same | the same (G1 first) |
| the card changes between the two runs (a fault from heat, a driver reset) | the runs differ | as "the two runs differ" |
| the card changes later (a driver update) | the next scheduled test gives another D16 | the kind changes at once, while no session is open; new greetings and the card carry it |
| the period is 0 and the card changes | nothing | the start's kind stays: its answers mismatch its twins' (I15: a fault, benched); a restart measures again |
| a member says a D16 it did not compute | nothing at the greeting | it fails against twins of the kind it claims (I15, 9.9): an outvote, or an exam's FAIL |
| a member makes its kind unique on purpose (says one, or runs a nondeterministic build) | a kind nobody shares | 10.8: never a twin, never examined; it leads only as I22 lets an unchecked member (until 06.3 an established member keeps its clean checks across the change: limit L3) |
| a member built by someone else (another compiler, other flags) | another D16 | another kind: it works, checked only by members of that build |
| two members differ only in "dev" | the same D16 | one kind: they check each other (the point of it) |
| two devices share a D16 but differ on a shape or a context length the run lacks | mismatches between members of one kind in real work | I15: a dispute; a third settles it and the honest minority is outvoted (limit L2) |
| an old member (v2.28 or before) | no own_t, no dev; a kind with its version in it | own_t read as 0 (no bench lift); never the kind of a new member; it works as before |
| an old head | it ignores own_t and dev | it compares kinds as before: new members of one D16 check each other |
| a candidate's kind changes between its probe and its join | the join's greeting shows another kind | the join's greeting decides (KIND-I3); a checker drawn by the old kind is no checker; another is drawn |
| own_t after the ban's start through a clock ahead, a lie, or a change on the way (it is not signed) | "BENCH lifted" | the fault's 24 h end early; the next outvote is cheating, 48 h (BENCH-I1) |
| the member's clock is behind | no lift | the 24 h end the ban (appeal 1) |
| a benched member never tests again (busy at other heads, never quiet for a minute) | no lift | the 24 h end the ban |

### 10.11 Invariants
- **KIND-I1 Measured, not said:** a member's kind is made only of the digest of what its block computed for the
  public vectors through its session's path (10.3) and the modifiers that name how that path is set; its device's
  name and its program's version are never in it. Two honest members of one block share a kind exactly when both
  passed their own test with the same D16 and the same modifiers.
- **KIND-I2 Unrepeatable, unshared:** a member whose two runs differ has a kind no other member has (it holds 32
  random bits, new at each such test); its own_t does not move; it is never a twin, never examined (E13) and never
  penalized for it.
- **KIND-I3 One kind a session:** a head reads a member's kind at a greeting and never changes it for that session; a
  member changes its kind only while none of its slots but the test's own is in use, under the lock its greetings read
  it under, so every session's greeting shows the kind that holds to the session's end.
- **KIND-I4 Nothing of a user's; users first:** the own test reads and writes no row of any session; it starts only
  while no session is open (before the door opens, or after 60 s with none); at its next turn on the model after a
  session opens, or after its member must give way, it stops and changes nothing; it leaves its sequence and the
  scratch zeroed (P1) before its slot is free; it changes no step of any session.
- **OWN-I1 The same vectors everywhere:** the vectors are a function of the block's identity, the row and the
  element only, made with SHA-256 and integer arithmetic, exact in float32: every platform, compiler and library
  makes the same bytes.
- **OWN-I2 Repeatable, or not passed:** own_t moves only when both runs of one own test completed with the same
  digest; a run that failed, differed or was stopped leaves own_t as it was.
- **OWN-I3 A failed test serves nothing new:** a run that fails (a call refused, a value not finite, the zeroing
  refused) stops the member at its start, and later lets it take no new session until an own test passes.
- **OWN-I4 Seconds at the start:** on the mini (CPU), the start (load to "MEMBER ready") takes at most 6 s more than
  mt-block v2.28's, and t1 is within 10% of v2.28's warm-up figure. *(Round 340, decision 180 (3): 2 s until then, an
  estimate never measured (10.12's OT4 row); round 338 measured 4.5 s more on this PC, twice: the own test 3.5 s (its 13
  calls twice, each small call's fixed cost the estimate left out) and plan 07.11's rows table 1.3 s, which came after
  this invariant. A device's start still grows with its speed: on the full 35B part's CPU member several times this.)*
- **BENCH-I1 A first fault only:** a head ends a member's ban early only when that ban is the member's first outvote
  with it (bad = 1) and the member's greeting, its key proved, shows own_t after the ban began; the lift erases no
  outvote and no evidence (bad stays 1: the next outvote is cheating); a later ban is never lifted by own_t.
- KIND-I5 (the record by kind) and KIND-I6 (one numerics version, one set of bytes): 10.15 (plan 06's round 06.3).

### 10.12 Tests (the mini 35B suite, tools\mt-block\suite\run_suite.py; the night's batch)
| # | Case | Pass | Checks |
|---|---|---|---|
| OT0 | `mt-block selftest` (no model): the vectors for the block id "0123456789abcdef0123456789abcdef", rows 0-2, width 16 | its line "own vectors <16 hex>" (the first 16 hex characters of SHA-256 over the 48 values' bytes) equals the known answer the suite's Python reference (hashlib, struct) computes from 10.2: **e99e200d95ded2bb** (computed 17 Nov when the round was built; v2.31's selftest prints it); the Mac's build prints the same | OWN-I1 |
| X13 | a member with MT_BLOCK_TEST_NONDET=1, a second honest member, the head with exams on (MT_BLOCK_EXAM=1) | its log says the runs differ; its kind starts "nondeterministic"; its HELLO_OK own_t 0; the head's "KIND ... nondeterministic" line; the exam VOID for it ("no member of its kind"); no PENALTY line; the conversation's text the reference | KIND-I2, OWN-I2, E13 |
| OT1 | two CPU members, each started twice | four "MEMBER own test:" lines with one D16, each "both runs the same"; every kind exactly "own <D16> \| chunks 64" (with " \| shared weights" after it: the suite's members share their weights, LAB_SUITE_SHARE=1); HELLO_OK's dev starts "CPU" and own_t falls inside the start; a 64-word answer through both: same-kind matches, no mismatch, the reference text | KIND-I1, OWN-I2 |
| OT2 | one CPU member, one card member (MT_BLOCK_NGL=99) | two different D16, each "both runs the same" (C.11: round 266b's 2% a row) | KIND-I1 |
| OT3 | a member outvoted once (X1's setup), its trust file kept, the member started again | the head's next conversation takes it ("BENCH lifted"); the trust line: bad 1, ban_until the lift's time; a second outvote then gives "cheating" and 48 h. Control: the same without the restart (own_t before the ban): "is kept out by this head", no lift | BENCH-I1 |
| OT4 | the time, on the mini (CPU) | the start (load to "MEMBER ready") at most 6 s longer than mt-block v2.28's (round 340, decision 180 (3); 2 s before: round 338 measured 6.0 s against 1.5 s); t1 within 10% of v2.28's warm-up figure. *An estimate when built (17 Nov), NOT VERIFIED:* the own test computes 651 rows twice (the 512 in chunks of 64) where the warm-up computed 515 once, about 2.5 times the work: on the mini (its warm-up 512 rows in 0.47 s, results\suite-mini) about 1.3 s more, inside the bound; on the full 35B part's CPU member (512 rows in 3.1 s, results\suite) about 5 s more: the bound holds for the mini only, a device's start grows with its speed. OT4 prints both starts | OWN-I4 |
| OT5 | a member with MT_BLOCK_OWN_EVERY_H=0.01 (36 s) and MT_BLOCK_TEST_OWN_HOLD=<file>; once it logs that its scheduled test holds, a head's 64-word conversation joins; then the file is removed; after the conversation, the file is not made again | "a session opened: left for later"; the conversation's text the reference, its steps within I3; after it (36 s since the last test and 60 s with no session): "own test (scheduled)" with the start's D16, the kind unchanged, a ZERO line after it; no scheduled test line between the session's JOIN and its end | KIND-I4, KIND-I3 |
| OT6 | a member with MT_BLOCK_TEST_NONDET=2 and MT_BLOCK_OWN_EVERY_H=0.01; the suite greets it (hello) before and after its first scheduled test, then a head holds a conversation with it | kinds "own A" then "own B", A not B; "MEMBER kind: ... (its own test changed it)"; the conversation's CHECKED line names kind B | KIND-I3 |
| OT7 | MT_BLOCK_TEST_OWN_FAIL=1; then a member with MT_BLOCK_TEST_OWN_FAIL=2 and MT_BLOCK_OWN_EVERY_H=0.01 | (1) "MEMBER own test failed", exit 1, no "MEMBER ready"; (2) "failed" (scheduled), then HELLO_OK free 0 and a join refused "its own test failed", until the next scheduled test passes; then a join is taken | OWN-I3 |
| all | every older case | passes with the new kinds (the suite compares kinds only through the head; F4 still finds "chunks 64"); every reference text unchanged; Z1 passes | KIND-I4 |

### 10.13 Limits (named), what is UNSETTLED, what comes after
- **L1 Not a proof against a cheater** (10.1).
- **L2 What the run covers:** 1 to 8, 37, 64 and 512 (in chunks) rows, at positions 0 to 650. Not a long context (a
  kernel chosen by the cache's length), not a rollback (a rollback copies state and computes nothing), not several
  sessions batched. Two devices that agree there and differ elsewhere share a kind wrongly, and their honest members
  then mismatch in real work (10.10). The lab looks for it (plan 06's 06.13: the Mac, then the friend's card); the
  remedy is a new layout ("DNILE-VEC2": new kinds for every member), its cost said first.
- **L3 Until 06.3 is built** (its code was built 17 Nov in mt-block v2.32, right after this round's v2.31: L3 holds
  for a v2.31 binary only, and closes when 06.3's tests pass)**:** (a) a release that changes only a long context's arithmetic keeps its D16, so this
  round goes to no device without 06.3's numerics version (the lab's suites only); (b) a member's clean checks follow
  its key, not its kind: an established member whose kind becomes one nobody shares (a broken card with a new D16, a
  nondeterministic build on purpose) leads unchecked, as an established member does today with a said kind (06.3's
  KIND-I5 closes it).
- **L4 own_t is the member's word** (10.7).
- **L5 A rare honest device has no twin:** it is never examined and never checked exactly; it works (decision 96).
- **Settled by decision 108 (17 Nov, delegated):** the owner is told only what the device's own test found, never a
  head's verdict (a bench says no reason: exams stay indistinguishable, decision 95). A failed run: "your device stopped
  taking work: its own check failed; check the model file, the graphics driver, the card's temperature and any
  overclock" (work again by itself when a check passes). Two runs that differ: "your device works, but its card does
  not give the same result twice; check the card's temperature, any overclock and the driver". Until the app: the
  status line and the log; in the app a notice on the device's page, never a pop-up, at most one a day a case, gone
  when a check passes, never anyone's text nor the test's numbers.
- **After:** plan 06's round 06.3 adds ` | n<N>` to the kind, and KIND-I5 (the record by kind) and KIND-I6 (one
  numerics version, one set of bytes) to this section.

### 10.14 Choices made here (where plan 06's brief for round 06.2 was open, or had to change)
- The block identity is 32 hex characters, not the brief's 64: it is what the HELLO carries (block_identity keeps the
  first 128 bits).
- One SHA-256 gives eight elements, not one: about 170,000 hashes for a 2048-wide block instead of 1.3 million (on
  the order of a second with the file's SHA-256: an estimate, NOT VERIFIED), against OT4's 2 s; just as portable.
- The run has 13 calls and 651 positions, not the brief's 6 and 580: steps with guesses (2 to 8 rows: on the card
  other kernels than 1 row and 64) and a part shorter than a chunk (a partial tile) were not in it; without them two
  devices could share a D16 and differ on a guessed step. Three 1-row calls, not four: t1 stays the median of three,
  as in v2.28's warm-up.
- The run goes through the session's own path (member_compute), not a bare decode: the bytes a kind names must be the
  bytes sessions get (chunks, copies, the batching worker).
- The test switches multiply by (1 + 2^-20) instead of adding random noise: deterministic, the same on every platform.
- A lift ends the ban in the record (ban_until set to the lift's time) instead of skipping it at each greeting: every
  reader of the ban (apply_ban, the greeting's check, the head's later processes) then agrees, and a head that serves
  many conversations in one process withdraws an exclusion it gave at an earlier greeting.
- A scheduled test waits for a minute with no session, holds one slot and stops at its next turn when a session
  opens: no session waits more than one of its calls (users first).
- A failed scheduled test takes no new session until one passes (tried again after min(10 minutes, the period)): the
  running member's form of "it does not start".
- MT_BLOCK_WARM is retired: a member without its own test would have no kind; nothing in the repository sets it (only
  mt-block.cpp reads it).
- "dev" stays off the directory's card: the card has no field for it, and a head needs it in its log only.
- **As built (17 Nov, mt-block v2.31):** a scheduled test looks (a session open, giving way) before each of its 13
  calls, not inside one: a 512-row call on a chunked member is 8 turns on the model, so a session that joins during
  that call shares its turns fairly (each of its steps waits one chunk at most, I20) and the test stops before its next
  call. The batching worker starts before the start's own test (it started after the door before), so a batching
  member's run goes through the batching path. A head prints a CHECKED line only for a member whose answers were
  compared: in OT6 the changed member follows a lead of another kind. The bench lift withdraws the record's exclusion by
  keeping the conversation's own exclusions apart in the candidate (`excl_keep`), the ones gone() and a card's end set.

### 10.15 The numerics version and the record by kind (specified 17 Nov 2026: plan 06's round 06.3; built 17 Nov: mt-block v2.32 (plan 06.3), llama.cpp-mt-r278b\mt-block-r06-3.exe, tools\mt-block\patches\r06-3-numerics.py and r06-3-suite.py, tools\mt-block\suite\release_check.py and long-context.txt; its tests owed; open item C.12)
- **Why.** After 10.4 the program's version is out of the kind, but the vectors cover 651 positions (10.3): a release
  can change a kernel that runs only at long contexts (CUDA's flash attention picks kernels by the cache's length) and
  keep D16. So the kind also carries a numerics version, raised by hand when the compute path changes, and every
  release proves that an unchanged numerics version means unchanged bytes.
- **The number.** `MT_BLOCK_NUMERICS`, an integer constant in mt-block.cpp beside MT_BLOCK_VERSION, starting at 1. The
  kind ends with ` | n<N>` after the modifiers (10.4's grammar: `kind = first [modifiers] " | n" N`). It is raised in
  the same commit as any change to: src\llama.cpp (the fork), our ggml-base or ggml-rpc, the graph mt-block builds,
  the chunk size or how a message is split, the backend libraries a release ships. A change of the protocol, the
  policy, the integrity code or the link leaves it alone.
- **The release check** (tools\mt-block\suite\release_check.py; owned by plan 05's signed updates, which runs it as a
  step before signing; its tests are here). `release_check.py --old <binary> --new <binary> [--old-dir D] [--new-dir D]`
  runs each binary as one member alone, from its own folder (its working directory there, never beside the other's
  DLLs), with a head of the same binary run as the suite runs it, on the suite's model (LAB_SUITE_MODEL and
  LAB_SUITE_PART, as run_suite.py reads them), on three texts: the suite's reference prompt for 128 and for 64 words of
  answer and the long-context text (tools\mt-block\suite\long-context.txt: 512 words of prompt, 64 words of answer).
  `--kind card` puts the member on the card and the heads on the CPU (round 296b's way); `cpu` (the default) is the
  suite's. Each model process starts under the lab's memory guard (memguard.py). For each text it prints `SAME` or
  `DIFFERS at char k`, reads both kinds' `n<N>` (the member's "MEMBER kind:" line), and exits:

  | the bytes | N | exit | meaning |
  |---|---|---|---|
  | SAME on all three | unchanged | 0 | release |
  | SAME on all three | raised | 0 | allowed (a cautious raise costs twins for a while) |
  | DIFFERS on any | raised | 0 | release; the new kind meets no old twin (two kinds until decision 93's deadline) |
  | DIFFERS on any | unchanged | 1 | refused until N is raised |
  | either kind without `n<N>` (a binary before 06.3) | - | by the bytes alone | the first release after 06.3 |
  | any | lowered | 1 | refused (as built: N never goes down; not in the first draft of this table) |
  | a text that did not come out (a binary that cannot run, a head refused, the long text over the context) | - | 2 | not run, said; never `SAME` |

  It runs for each kind the lab has (the CPU, the RTX 4060; the Mac when present). A text that DIFFERS is a quality
  change: the founder hears which text and which character before the release goes (the quality rule).
- **The long-context text.** Made once by a rule and committed (no download): 512 words, word i made of 2 + (byte 0
  mod 3) syllables, syllable k the table's entry (byte 1 + k mod 64), the bytes those of SHA-256("DNILE-LONG1" | i as
  u32 LE); the table: the 16 consonants b d f g k l m n p r s t v z h y each with the vowels a e i o (64 syllables,
  written in release_check.py); words joined by a space, a new line after every 16th. Its SHA-256
  (b16c195353efee7b30e9e074d17ddd397beadacb346488581bcd7becc9e3d73c, of the text after the file's first line; a CRLF
  checkout read as LF) is written in the file's first line and in release_check.py, which refuses a file that does not
  match (exit 2: the texts compared must be the same everywhere); `release_check.py --make-long` makes it (refusing to
  overwrite), `--selfcheck` checks the file against the rule and the exit table, no model. It means nothing; it only
  fills the cache to the lengths where other kernels run. (Corrected when built: the first draft said 2,048 words; a
  member's session and the head hold 2,048 positions (make_ctx, MT_BLOCK_CTX), a made-up word takes about 2-3, and the
  head refuses a prompt over its context. 512 words should fill about 1,000-1,500 positions: NOT VERIFIED until the
  first run, and a text that does not fit is exit 2, said.)
- **The record by kind (KIND-I5).** "Established" (I22's 50 clean checks) counts the clean checks of the member's
  current kind only. The trust file's line gets a sixth field, the kind's tag: the first 16 hex characters of
  SHA-256(the whole kind string). (The plan said the kind's first 24 characters; a "nondeterministic" kind's D16 does
  not fit in 24, and two kinds can share a prefix: the tag is exact and of fixed size.) `established(m)` also requires
  the tag to equal the member's current kind's; a clean check of a member whose tag differs sets the tag and restarts
  the count at 1. The key, its bans, its outvotes (bad) and its exams are kept whatever the kind: a device that changes
  its kind cannot shed its record, and cannot switch to a kind nobody shares and lead unchecked. An old line (five
  fields) reads as the tag "unknown", which no kind has; it is written back with six. The file is still written through
  a ".tmp" and a rename (trust_save). The head's log says how many lines had no tag (`TRUST: N members of <file> have
  clean checks of an unknown kind ...`); I22's "a lead with fewer than 50 clean checks is always checked" counts the
  current kind's too (a lead whose tag differs is checked whatever the draw). When a clean check restarts a count that
  was not 0, the head's log says `KIND member <id> (port <p>): another kind than its N clean checks' (KIND-I5)`. The
  suite's older cases that make a member established by a trust line (V8, V10, V12, K4) write the sixth field from the
  member's kind (kr_tag), since a five-field line no longer establishes anyone.
- **Failure cases.**

  | case | what is seen | what happens |
  |---|---|---|
  | a release forgets to raise N and the bytes changed | DIFFERS with N unchanged | release_check.py exits 1: no release |
  | members of an old N and of a new N in one network | two kinds | no twin across them; each kind checked within itself until the old ones update (decision 93's deadline) |
  | a lab member built from a modified source with the same N | its D16 differs (10.3) | another kind (KIND-I1); the release check is not its |
  | an established member restarted with another setting (another kind) | the tag differs | its clean count restarts; it does not lead unchecked; its bans and outvotes stay |
  | a trust file of v2.28 (five fields) | no tag | "unknown": nobody established until checked again; nothing lost on save |
  | the long-context file changed or cut | its SHA-256 differs | release_check.py refuses to run (exit 2) |
  | the old binary cannot run (a missing DLL) | no text | exit 2, said; never "SAME" |

- **Invariants.** **KIND-I5** a member leads unchecked only on 50 clean checks of the kind it now has; its key's bans,
  outvotes and exams survive any change of kind. **KIND-I6** two releases with one N give the same bytes for the three
  texts on every kind the release check ran.
- **Tests** (run_suite.py's KR cases; release_check.py's RC cases): KR1 an established member (a trust file with 50
  clean checks of its kind) restarted with MT_BLOCK_CHUNK=0 (another kind): it does not lead unchecked (V10's
  "established member leads" does not name it), its bans unchanged (KIND-I5); KR2 round 300c's trust file (five
  fields): read, every line "unknown", six fields after a save (twelve since plan 03.9: round 340), nothing lost; RC1 release_check.py with this round's
  binary as both --old and --new: SAME three times, exit 0; RC2 --old mt-block v2.28 (llama.cpp-mt-r278) and --new
  this round's (llama.cpp-mt-r278b): the three texts SAME (no arithmetic changed since), the kinds differ in form only,
  exit 0 by the bytes (KIND-I6's first evidence).
