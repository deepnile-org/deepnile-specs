# The block layer: specification (v2, 14 Nov 2026; v1 was the same day's first version)

## ملخص بالعربي
- الطبقة دي هي اللي بتقسّم الموديل على أجهزة:
  - **الرأس** هو جهاز اللي بيسأل. بيشيل أول طبقات وبيختار الكلمة.
  - **الأعضاء** شايلين باقي الطبقات، حتت متصلة.
  - لكل حتة عضو **أساسي** وعضو **ظل** أو أكتر.
- المستند ده بيحدد:
  - الرسايل بين الرأس والعضو (البروتوكول نسخة 2).
  - مراحل كل عضو جوه الرأس، وإيه اللي ينقله من مرحلة للتانية.
  - كل حالة فشل، ورد الفعل عليها.
  - **الثوابت** اللي لازم تفضل صح دايماً (القسم 4).
  - الاختبار الأوتوماتيك اللي بيشيّك عليهم بعد كل تغيير (القسم 11).
- نسخة 2 اتكتبت بعد المراجعة الهندسية المستقلة (docs\engineering-review.md) وأول تشغيلين للاختبار الأوتوماتيك. اللي اتغير:
  - كل اتصالات الرأس بالأعضاء بقت في خيط لوحده، ومفيش فيها أي انتظار.
  - كل رسالة ليها مهلة ثابتة، وكل طابور ليه حد أقصى.
  - إجابات الأعضاء اللي من نفس النوع بتتقارن ببعض.
  - الرسالة مبتزيدش عن 512 صف.
  - العضو مبيدخلش من غير ما يثبت هو مين.
  - الحساب على جهاز الرأس لوحده مبقاش دايم.
  - العضو اللي يتشال مبيرجعش على طول.
- قاعدة المؤسس (14 نوفمبر): المواصفات الأول، وبعدين الكود، وبعدين اختبار أوتوماتيك لكل الحالات. أي اختصار بيتسمّى اختصار، وليه ميعاد يتشال فيه.

## 1. Scope
- A model is split into contiguous blocks of layers.
- The **head** is the device of the person who asks. It runs the first layers, the guesser and the word choice.
- Each **member** runs one block.
- For each block, the head keeps a **lead**, whose answer is used, and **followers**. Followers are shadows that compute every step too, so one can take the step over at once.
- This spec covers one block with its members. A chain has N blocks, each as this spec says; the chain's own rules: docs\chain-spec.md (the star as built, plan 04.3: its section 16). The asking device's own part (the tail [a, L] with the output and the guesser, the layout file, the head's part file: plan 04.7): chain-spec 20; MT_BLOCK_TAIL is off by default, so one block of this spec still ends at L.
- Later specs (section 13):
  - the ring, where a member hands its rows to the next;
  - discovery beyond the addresses the head can reach (the directory over the DHT);
  - the encrypted link and per-device keys.

## 2. Requirements (the founder's)
- **R1:** A device that leaves is replaced at once: the step it was computing is answered by another member, in that step.
- **R2:** A faster device that appears is used at once: it is fed the conversation without a pause and takes the lead.
- **R3:** Nobody notices. No word changes because of the network (same kind of device), and no pause goes beyond the bounds of section 4. A quality change (another kind, guesses) happens only as the founder decided.
- **R4:** Nothing stays in the path between two devices: head and member talk directly, through the link program only.
- **R5:** The network never dictates a member's device. A member refuses work its device cannot do now, says why, and leaves its owner's programs alone.
- **R6:** Every case at every stage is closed (section 10) and checked automatically (section 11).
- **R7 (v2):** Hold with many heads, many members and hostile ones. One member, slow, frozen or lying, can cost one step at most, never the answer. It can never choose the words. It can never hold a member's room.

## 3. Terms
- **Step:** one exchange.
  - The head sends n rows (the hidden states after its layers) at positions pos0..pos0+n-1.
  - Each member answers n rows (after its block).
  - A step is sent as one or more **messages** of at most 512 rows each (I16).
  - A message is *owed* by a member from its sending until its whole answer has arrived.
- **Kind** of a member: its backend and build (CPU, CUDA, Metal; the program's build and numerics version).
  - Same kind and same message shapes give bit-identical answers (round 147c).
  - Other kinds differ by ~2.7% a row and move near ties (round 147).
  - *Measured, not said (docs\integrity-spec.md section 10, plan 06's round 06.2; built 17 Nov in mt-block v2.31, its tests owed):*
    the kind becomes "own" and D16, the first 16 hex characters of the digest of what the member's block computes,
    by its sessions' path, for public vectors made from the block's identity (twice at its start, again when idle),
    then section 8's modifiers (batches, chunks 64, shared weights). The device's name leaves it for HELLO_OK's "dev",
    the program's version leaves it too; a member whose two runs differ has a kind nobody shares.
  - *The numerics version (docs\integrity-spec.md 10.15, plan 06's round 06.3; built 17 Nov in mt-block v2.32, its
    tests owed):* the kind ends with " | n<N>" (MT_BLOCK_NUMERICS, raised by hand with any change of the compute path);
    I22's "established" counts the clean checks of the member's current kind only (the trust file's sixth field).
- **Log:** every message the head has sent in this conversation, with its pos0, its rows and the rows it kept (refused guesses are dropped by the next message's pos0).
  - The head also keeps the token ids of the text, in a journal (section 9).
- **Backlog** of a member: the messages it owes.
- **Deadline:** an absolute time, set once when a thing becomes due, never extended by partial progress.

## 4. Invariants (each is checked by the suite, section 11)
- **I1 Exactly once:** every step's answer used is the answer of one member to that very step (or the head's own, logged). No step is skipped; none is answered twice.
- **I2 Same text:** with members of one kind, the text equals the text of one member alone given the same prompt. This holds through every join, promotion, release, takeover and replacement, because the log is replayed in its original messages.
- **I3 Step time:** every step takes at most max(2 x median, median + 250 ms). The exceptions are the events of I4 and an *emergency* (I8), each logged with its cost.
- **I4 Detection:**
  - A member whose connection breaks is replaced in the same step.
  - A silent one is replaced after the deadline (3 x the median of the last 8 steps, at least 250 ms) when a FOLLOWING member exists, and after 5 s when it is the last.
  - A follower that still owes an older step is dropped as frozen after max(5 s, 4 x the deadline of the rows it owes) (round 267, B.27's H6: an 866-row prompt takes ~45 s on a CPU member; a fixed 5 s dropped an honest follower that finished the prompt a few seconds after the lead).
  - Only FOLLOWING members count. Members still being fed do not.
- **I5 The step loop waits for one thing only:** the lead's answer to this step.
  - All member I/O runs in its own thread, without blocking: connections, HELLOs, feeding joiners, reading followers, probes.
  - Every arrival is timestamped when it arrives.
- **I6 Resources:**
  - A session that ends frees its slot and memory at once, within 1 s of a close, reset or deadline. A session ends when it is closed, reset, or its head misses a deadline.
  - No slot leaks over 1000 sessions.
  - A member's memory stays flat.
  - **LINE-I1 (plan 05's round 05.3; member-offer-spec 16):** no message of the block protocol carries a weight: a member's
    block comes from its own disk (fetch-spec 6b, 6c), never from a head.
- **I7 Stability:**
  - A member is not taken and released again within 60 s unless it replaces a lost one. Precisely (16 Nov, round 258:
    J10 failed on every build because the code kept a released member out even then): when no member is left, between
    steps or in the middle of a step, a member this head released (above WANT, D1, PRESSURE) may be taken again at once;
    a member dropped for a fault keeps its I19 exclusion in every case.
  - A spare is joined only when it is expected to be faster than the slowest member, by 20%. From round 348 (chain-spec
    22.5, CH-I94): the release above WANT does not take it before its first timing (16 steps at most), nor, once it is
    timed 20% faster than the lead and may lead, before the second measure that promotes it.
  - A lead changes only on a 20% gain, measured twice on the same steps, by a member whose answers matched (I15), and never to
    a member under notice or at 90% of its line's figure (chain-spec 21.5, CH-I97; round 396).
- **I8 Takeover:**
  - A member takes a step over only if it owes nothing older. Otherwise the head declares an EMERGENCY: it waits for the member with the least backlog, within one budget per takeover (5 s), logged with its cost.
  - A joiner still catching up (FEEDING or CATCHING) is waited for within its own catch-up deadline (I11) and one step's deadline after it, whichever is later than the 5 s budget (round 269). Past its catch-up deadline the I/O thread drops it (I11). The reason: the budget was a guess from its greeting's figures (2 x its expected work left), and a replacement would have to replay the whole log, so dropping a joiner that is still catching up is never faster. J6's joiner, slowed by its busy device, caught up 5.2 s after joining and was dropped at 5.0 s (round 268's suite; round 267's took 4.64 s of the 5).
  - The head never computes the block itself in the design. That is a lab fallback only, named as one (I18).
- **I9 Room:** a member never loads a share that does not fit what its device has free now, counting its file already in memory. It refuses, with the figures.
- **I10 Messages:** a member checks every message before using it. A bad one ends that session only, never another session.
- **I11 Joiners:** a joiner reaches FOLLOWING within its catch-up deadline, or it is dropped (I19). The deadline is max(10 s, 3 x its expected replay time).
- **I12 Logging:** every change of a member's state is logged with the step, the member and the reason, in a form the suite reads.
- **I13 Bounded queues:**
  - A follower's backlog is at most 4 steps.
  - Every outbound queue is at most 32 MB and every inbound answer at most 512 rows.
  - A member past a bound is dropped, joiners included. It is never waited for.
- **I14 Absolute deadlines:**
  - Every message, in either direction, and every answer has one deadline. A member that trickles bytes cannot extend it.
  - On the member's side, a message must arrive whole, and an answer must be taken by the head, within max(10 s, bytes / 64 KB/s).
- **I15 Checked answers:**
  - **Same kind:** every answer of a member of the lead's kind is compared, by a hash of its bytes, with the answer used for that step.
  - **A mismatch is an event:**
    - With a third member of that kind, the majority decides. The member in the minority is dropped and excluded for the conversation.
    - **One vote a network (round 283, T2):** members of one network count as one vote (a network: the candidates list's
      @tag; in the network: NET as the head's link sees the member's address (directory-spec 10), and one vote for
      members whose public cards show the same owner key (field 13, shown only by an owner's choice); owner keys are
      never asked of members for this: decision 104; what is lost: two devices of one owner on two lines are two votes);
      a member with no network given counts alone. The third that
      settles a dispute is a member of the kind from a network neither side holds; with none, the dispute stays open and
      nobody is penalized (decision 96). (Before round 283 two cheaters of one network, with the same wrong bytes,
      outvoted an honest member 2 to 1 and it was penalized; found 16 Nov 19:05 while the hidden exams' X8 was written.)
    - If the lead was in the minority, the head goes back to that step and redoes the words from it.
    - With only two, both are suspect: neither is promoted, and a third is asked for.
  - **No match, no lead:** a member whose answers have never matched a same-kind answer is never promoted.
  - **Other kinds:** a tolerance per row catches gross garbage only. The tolerance is still to be measured; the honest difference is ~2.7% a row (round 147).
- **I16 Message size:**
  - A step is sent as messages of at most 512 rows. A replay uses the very same messages.
  - A prompt longer than the context is refused plainly, at the head, before any member is used.
  - *A conversation that reaches the context is shortened, not ended* (plan 04's 04.10, chain-spec 23.5, mt-block v2.106; the
    founder's Q19, decision 110 (4)): the head keeps the first user message and the newest whole turns inside half the context
    (the current answer cut from its start when it alone is longer), every member starts a new session and the kept tokens are
    sent as a new prompt; the words already written stand. It ends only when the first user message and the newest turn's header
    do not fit. MT_BLOCK_SHORTEN=0 (a lab switch) keeps the plain end; the pipeline (D >= 2) and a hidden exam keep it too.
- **I17 Identity:**
  - A member is used only after a HELLO_OK whose model hash, block range, width and kind the head has checked.
  - One member instance holds one place in one block: no fake backup.
  - *One place a conversation (plan 06's round 06.6; specified 17 Nov; built 17 Nov: mt-block v2.36 (plan 06.6),
    llama.cpp-mt-r278b\mt-block-r06-6.exe, tools\mt-block\patches\r06-6-conv.py and r06-6-suite.py; its tests owed):* a HELLO with intent "join"
    carries "conv", 16 hex characters, random for each conversation (a decoy's too: `mtid::os_random`, 8 bytes), the
    same when the head joins again after a lost connection. A member's takeover matches (the instance it was shown,
    conv); a HELLO without "conv" (a head of before) matches the instance alone, as before. One head key (06.4) holds
    at most MT_BLOCK_PER_HEAD places at one member (default 2; a member's parameter, plan 05 may set it from the offer):
    one more is refused NO_ROOM "this head holds its share here" (no fake backup, no hoarding by one head). Failure
    cases: a head that reuses one conv for two conversations: the second is a takeover and the first session ends (the
    head's own fault, its own loss); conv is in the HELLO only, never a STEP. **I17 (06.6's text):** one conversation
    holds one place at a member; one head key at most MT_BLOCK_PER_HEAD.
  - *Its old place ends at once (round 340, decision 180 (6); mt-block v2.133):* a takeover marks the old place's cut flag
    under the slot lock, then shuts its connection and waits (2 s) for the place; A8's preemption does the same (3 s,
    capacity-spec 3b). The old session's wait for its next message looks at the flag every 250 ms (slices of 1 s before)
    and ends its session ("its place was taken back (I17's takeover or A8's preemption): its connection cut"), so the
    place is free within about 0.3 s and the new connection takes it; the flag is false at every taking of a slot. Why: a
    socket shut by its own process wakes no wait on it on Windows (WSAPoll): round 338's X17 found the old place still
    held after the 2 s and a second place taken (free 3, then 2), and U4's newcomer refused while the victim's wait slept.
    Named: a chained session (ring_session, chain-spec 17) waits in its own loop and does not look at the flag yet; a
    parked session holds no place to take back. Tests: X17 (free places the same before and after the takeover), X16, U4.
  - *A place never names a closed socket (round 354, decision 198 (1)-(4); specified 20 Nov 2026 before its code; mt-block
    v2.137; NEW I17c):* a place's socket in the member's slot table is acted on (a takeover's or A8's cut, A8's PREEMPTED, a
    notice, a goodbye, stop now's cut) only while that place still names it, and a session stops naming its socket (its
    place's send lock, then the slot lock) before it closes it. Why: Windows gives a closed socket's number to the next
    socket the process makes (round 354's check on this PC: 50 of 50 when the accept came next). v2.36-v2.136 closed a
    session's socket first, zeroed its place (about 0.35 s on the CPU member) and only then let the place go, the closed
    number still in the table; a takeover in that time shut down whatever socket now had that number. At a SHORTENED cut
    (chain-spec 23.5) the head says BYE and joins again at once: when the new connection was accepted after the old one's
    close, it got the old number, and its own takeover shut it down. The head saw it closed at once (`is gone (its
    connection closed)`, I19's 10 s), and the member's `its greeting could not be sent` came after the zeroing (rounds 350
    and 353: H5 two runs of two on v2.136; SH1 once on v2.135 and once on v2.136). The member's code is the same in v2.135
    and v2.136 (round 348 changed the head's release above WANT, which H5's one member never meets); which of the two
    sockets the system made first is its own timing.
    - **The session's end:** its place stops naming the socket and keeps the closed number as `closed_sock` (for the
      takeover's line only, never acted on) until the place is let go; then the close, the zeroing and the release as
      before.
    - **The takeover:** the old place's cut flag under the slot lock as before; its socket shut only when the place names
      one (the old session's own, open). When it names none, the old session closed it already and is zeroing: nothing is
      shut, the wait for the place (2 s) as before, and the member says `TAKEOVER: the old session of this conversation
      (place N) had closed its connection already: nothing to cut (block-layer-spec I17c)`, with `; this connection holds
      the number the system gave back (a member before v2.137 cut it here: round 354)` when the new socket has the closed
      one's number.
    - **A8, the notice and the goodbyes:** PREEMPTED and every control message sent under a place's send lock go out only
      while the place names that socket; A8's cut, the lowering's goodbye cut and stop now's cut of a session that is
      writing are made under the slot lock, only while the place names that socket.
    - **I17c:** a member never acts on a socket its place no longer names, and a place never names a closed socket: a
      takeover or a preemption cuts the old session's own connection or nothing, never a newer one.
    - **Failure cases:** the old session already closed and zeroing when the HELLO comes (nothing cut; the wait); the old
      session still open (cut, as round 340 built); a zeroing longer than the takeover's 2 s (the new session takes another
      free place, or NO_ROOM with none, or "its share" with MT_BLOCK_PER_HEAD 1: named, G.29 (u)); a parked session (no
      place, nothing named); a v1 session (the same end). *(Round 421, open item G.29 (u), the 2 s's reason:* a place's zeroing
      writes that place's own state, its cells for 2,048 positions of the member's layers and its two vectors: about 0.35 s on
      this PC's CPU member of the mini (round 354), its time the place's bytes over the device's memory write rate, several GB a
      second on any device that can hold a share; so 2 s is passed only by a place many times larger on a far slower device, and
      then the head's next look (I19's loss, I19c's last resort) finds the place free. Waiting longer at every takeover would hold
      every new session's start for a case the next look already mends.)*
    - **Named:** a member before v2.137 keeps the fault *(round 421, open item G.29 (u): no released member is older than the
      release it came in, which carries a later mt-block, and update-trust-spec 5b's signed minimum version refuses older
      programs once raised: a fault of the lab's older binaries only, met by the suite's mixed-version cases)*, and a head cannot mend it from its side: the lost new session is
      that member's loss (I19), and a block left with no one gets it back by I19c. A head that dials again at once was
      considered and not built: its second connection meets the same race and only lowers the odds.
    - **Tests:** the selftest's line `(round 354, I17c)` (two loopback connections on one place: the first session's end,
      the second accepted after it, a send by the place's lock to the closed number refused, the takeover cutting nothing
      and the new connection still carrying a byte, whether the number was given again said); H5 and SH1 ten passes each;
      X16, X17, U4, O1, O1b, O2, O3, O7, L3, BY4, PK1, PK1r, PK2, TR1, TR2 once.
  - *The goodbye the same (06.6; integrity-spec E1):* in every conversation, real or decoy, a member that owes nothing
    at the answer's end gets its BYE at once; a member that still owes answers gets it when it has answered or at the
    end wait's limit (2 s for a real answer, 120 s for a decoy, as before). A lead in a decoy owes nothing at the end
    (its answers were used), so it sees the same goodbye as in real work; only a lagging twin sees a later one, as a
    lagging follower of real work does. **EX-I4:** at the end of an answer, a member that owes nothing gets its goodbye
    at once, decoy or not.
  - *The member's view (a test switch, named):* MT_BLOCK_OBSERVE=<file>: the member appends one line a message,
    `<ms since its session's greeting> <type> <msg id> <pos0> <rows>`, and the HELLO's fields but "inst", "conv",
    "eph" and "hsig" (which differ every time by design); never a row, never a byte of a payload (P2); an unwritable
    file: one line in its log, no observation, it serves.
  - *Tests (06.6):* X4 (integrity-spec 9.11; ten passes), X9, X16 a head process with two conversations at one member
    (MT_BLOCK_TEST_CONV gives the conv ids, a test switch): both hold a place, a third from the same key gets NO_ROOM;
    X17 a head of v2.28 (no conv) loses its connection and joins again: it takes its old place back.
  - *As built (06.6, mt-block v2.36), the choices the text above left open, named:*
    - the head's conv is 8 bytes of the system's random source as 16 hex, made once a head process (one conversation a
      process in the lab; a decoy's process has its own); MT_BLOCK_TEST_CONV gives it (a test switch, named). The redo
      (round 270) keeps it: its new sessions are the same conversation;
    - the member refuses a conv that is not 16 lower-case hex characters: ERROR BAD_MESSAGE "a bad conversation id";
    - the share is counted by the head's key only: a head that names no key (idv 2, before 06.4) is not counted (it has no
      name); a share refused is no pressure (the member's "refused a join lately", D1, is not set by it); the member's
      log says "JOIN refused: its head (head <8 hex>) holds its share here";
    - conv is not among MTB2-HD1's signed fields (the HELLO's signature format stays 06.4's, so members of v2.33-v2.35 still
      verify a v2.36 head): a forwarder that changed it would only change which place a takeover matches; the session's
      tags (TAG2) still need the head's one-time key. It goes into the signed fields with the greeting's next version;
      *(signed since round 416, mt-block v2.160, by a second signature beside MTB2-HD1: "The join's fields signed" below);*
    - the goodbye: the head's "BYE at once" is sent in the last step's wait (and in the writer's end wait), each pass, to
      every FOLLOWING member with nothing owed and the whole log sent; never while an outvote waits for its redo. A member
      told BYE so keeps its record: its session's close is no fault (no exclusion), its exam verdict is judged on what it
      answered, a redo after it takes it back (a new session), an outvote that comes after its BYE still penalizes it
      (and keeps it out of the conversation). Its log line: "owes nothing at the answer's end: BYE sent at once (EX-I4)";
    - the observe line ends with the session's slot (" s<n>"): two sessions at one member stay apart in one file;
    - X16 and X17 are written with the suite's own client (HELLOs signed by one head key, and a HELLO without conv, which
      is what a head before 06.6 sends), not with three head processes (the memory guard); X16 also checks that a real
      head's join HELLO carries conv (MT_BLOCK_TEST_CONV's value, through HKRec).
- **I18 No permanent fallback:**
  - Waiting for a member, and the lab's computing alone, end as soon as a member is FOLLOWING.
  - No connection the head finished is left unused while it holds a slot.
  - *In a chain (plan 04's 04.10; chain-spec 23.3; built in mt-block v2.104):* a chain never computes a member's block on the
    head; a block with no member and nobody to join PAUSEs (the answer stops at a word, the step waits for a holder, the
    candidates read every second; RESUMED when one answers; the end at MT_BLOCK_PAUSE_MAX_S, the journal kept). A one-block head
    pauses the same way; MT_BLOCK_LOCAL stays the one-block lab switch it is (refused in a chain).
- **I19 Exclusion:**
  - A member dropped (lag, a bad answer, a deadline, a catch-up deadline) is not joined again before its exclusion ends: 10 s, doubling on each repeat up to 10 min.
  - A member dropped for a mismatch is excluded for the conversation.
  - *By its key, not its address (the audit of 19 Nov, finding 11; I23 (d)):* every exclusion of this conversation (the
    doubling, the conversation's, a release's 60 s, a goodbye's 10 s) is kept by the member's key once a greeting proved
    it (I23), as well as by its address, and so is the doubling's count. When a key's exclusion is set, every candidate
    address that showed that key, or whose card names it, gets it at once; an address that shows it later (a card, a
    greeting) gets it then. A join whose greeting proves a key excluded for a fault or for the conversation is told BYE
    and not used, never counted as a fault of its own, and its address is kept out as long: event `step k: member m
    (port p) is excluded by its key (KEY16) at another address: not taken again for N s | in this conversation (I19, I23
    (d))`. A release's 60 s and a goodbye's 10 s follow the key on the join's list only (a released member is no fault:
    I7's spare rule; a goodbye is no fault, and the head adds such a member again by hand: 23.6's park, the start's retries).
    The record's bans (I22, the ladder) already go by key; this is the conversation's own exclusion. A member with no
    key (MT_BLOCK_ID=0, the lab's shortcut) is excluded by its address alone, as before. **I19b:** a member excluded in
    this conversation is never joined again in it at any address while its exclusion holds (I19c's last resort aside: a
    loss's bar alone, once a pause).
  - *A paused block's last resort (round 354, decision 198 (5)-(10); chain-spec 23.3, CH-I95; specified 20 Nov 2026 before
    its code; mt-block v2.137; NEW I19c):* the doubling's bar and a goodbye's 10 s choose among candidates; a paused block
    has none to choose from. Its watch (chain-spec 23.3) then joins one candidate whose only bar is a loss's (I19's
    doubling: its connection closed or broke, a deadline, a catch-up deadline; or a goodbye's 10 s), the one it expects
    fastest, at its next look (at once when the pause begins, then every second), once in that pause, and that join's
    greeting passes a loss's bar by the key (I19b) too. Never one barred for
    the conversation (a mismatch, an outvote, a key that failed its proof), by a ban (I22, B.15, the ladder), by its card's
    end or by a bench (any bar that ends after its loss's); never while a candidate outside a bar is free. Lost again in
    that pause, its bar, doubled, holds to the pause's end. Why: v2.104-v2.136 kept the bar inside the pause, so a block
    whose only holder dropped once could not have it back before 10 s, the suite's MT_BLOCK_PAUSE_MAX_S too: in H5
    (round 350) the holder came back at 9.9 s, caught up, and END came 0.1 s later. **I19c:** a loss's bar never holds a
    paused block's only way back: one candidate barred by a loss alone is tried at the watch's next look, once a pause;
    the bar keeps its length and its doubling for every choice that has another candidate.
  - *As built (19 Nov: mt-block v2.112 (the audit's finding 11) and v2.113 (the audit's finding 11, the same device),
    llama.cpp-mt-r278b\mt-block-r-audit-11b.exe; tools\mt-block\patches\r-audit-11-keyexcl.py, r-audit-11b-samedev.py,
    r-audit-11-suite.py (KX1); its tests owed):* each block keeps `kx` (key -> the latest end of its exclusions, of its
    fault and conversation exclusions, and the doubling's count); `gone()` notes there every exclusion it sets for a member
    whose key a greeting proved and carries it to every candidate address that showed the key (`c.key`) or whose card
    names it (`c.expect_key`), the doubling counted from the key's count; `exclude_conv` the same; a card read later
    carries it at once; a greeting (a probe's too) carries it to its address, and a join's greeting whose key is out for
    a fault or the conversation is told BYE and ended with no exclusion of its own (`gone(.., 0)`: never a fault, never a
    flap). Named: the refusal of a second address of a device that serves already (K6's "is the same device as member
    N") stays that address's alone (v2.113: v2.112 noted it by the key, which would have kept the serving device itself
    out once it left its place); a BUSY's "come back after" stays its address's (its door's word). v2.121 (the audit's finding
    11, a goodbye; tools\mt-block\patches\r-audit-11c-goodbye.py; llama.cpp-mt-r278b\mt-block-r-audit-11c.exe): v2.112 refused
    at the greeting a key out for a goodbye's 10 s too, which 23.6's park would meet when it joins again the members that said
    goodbye in the gap (found writing chain-spec 25's PR2): the greeting's refusal is for gone 1 and 2 only (`kx_fault`).
- **I20 The member's door:**
  - HELLO, PING and control are answered without waiting for the model.
  - A slot is held only by a session that asked to join, and it is freed on any deadline.
  - Pending HELLOs are bounded (16), with a 5 s deadline each. When the door is full, the OLDEST connection that has
    said nothing is closed to make room for the new one (round 262, open item B.29: twenty idle connections kept a real
    head out, and it ended its answer at the start; a real head greets at once, so it is never the oldest silent one).
  - A head tries a member it was given at the start again every 0.5 s, within its start window (10 s), when that
    member's door turned it away before its greeting (refused, or closed).
- **I21 Checked by sampling (docs\integrity-spec.md; round 275):**
  - The head draws, with its own random number, whether the conversation is checked: once the candidates it knows have
    answered their greeting (their figures read), at step 8 at the latest. The chance is 1 unless candidates from two
    networks or more say they refused a join lately (pressure), then 1 in 4. One network's word never lowers it (T4).
  - A checked conversation keeps a CHECKER: a member of the lead's kind (the same kind string: bit-identical answers,
    I2) from another network than the lead's, drawn at random among such candidates; a follower of the lead's kind from
    another network is one already (it takes the role at once, with an event "is the checker (I21)": round 300c; before,
    it was only counted, so the release could take it and the lead went unchecked: open item C.14, the night batch's X1).
    Its answers are compared by hash (I15). It is never promoted, never released (D1),
    not counted as a follower for WANT, and may lag 8 times a follower's lag. It serves a step only when no other member
    is left, and then it is the checker no more (another is drawn while the conversation is checked).
  - A member's network is the candidates list's tag ("host:port@net"; in the network: its directory card's provider
    network, Phase 4), else its address's /16 (in the lab every member is reached at a local address through the link,
    so the tag is what counts).
  - With no candidate of the lead's kind from another network, the log says the conversation is not checked for
    integrity now; another kind catches faults only.
  - A member cannot tell whether it is checked: a checker is a session like any other at another member, fed the whole
    log from the conversation's start, so it checks every step, those before it joined included.
  - A mismatch between the lead and the checker: a third member of the lead's kind is asked for (the candidates of that
    kind first) and settles it (I15); no follower is released while a dispute waits for its third; the loser is dropped
    and excluded; a lead outvoted is redone (section 7 item 5).
  - Test switches (named): MT_BLOCK_CHECK (always, never or a chance), MT_BLOCK_CHECK_SEED, and the member's
    MT_BLOCK_TEST_SAYS_REFUSED (a member that lies about refused joins). Cases V1-V5 (section 10).
- **I22 The head's memory of members (docs\integrity-spec.md section 6, decision 91; round 277):**
  - A head keeps a file of the members it has met (MT_BLOCK_TRUST; the installed program gives its place in the user's
    store; in the lab it is off unless given, so test runs never share it): for each member, its clean checks, its
    outvotes, and until when it is kept out. The member is named by what the head can rely on: in the network the
    device key its directory card names and the sealed link proves (Phase 4); in the lab its candidate address.
  - A clean check: a conversation in which a member's used answers were confirmed by a member of its kind (8 or more
    matches) and it was never in a dispute.
  - An outvote (I15) keeps the member out of this head's conversations for 24 hours, doubled at each new outvote, also
    across the head's restarts; the first is taken as a fault (its own test, to build on the member's side, ends it
    early), the later ones as cheating (the network's own penalties need the directory: section 6 of the integrity
    spec).
  - Each outvote is written as evidence (MT_BLOCK_EVIDENCE, beside the trust file): the time, the conversation's prompt
    hash, the message, its step and rows, the hash used and the majority's, every voter, and the steps the member
    served in that conversation (what the economy will not pay, decision 91). *Specified 28 Nov (round 509; chain-spec 28 (3),
    CH-I106; not built):* NEW `"block"` (the block's identity), `"first"` and `"last"` (the layers the member computed) and
    `"key"` (the member's key; "" without one), one form for one block and a chain. Only the head and the voters can compute
    it again: an answer depends on every earlier message of its session, a user's rows (corrected 16 Nov 18:30; a
    hidden exam's evidence, integrity-spec 9.6, is the first anyone can compute again).
  - A member with fewer than 50 clean checks never leads unchecked: a conversation it leads is checked whatever the draw
    (I21), until it has them.
    - **Broken in round 277's code (found 16 Nov 18:30, open item C.10):** when no candidate of its kind from another
      network exists, the head only says "not checked for integrity now" and the new member goes on leading. To
      fix: such a member does not lead (an established member leads and it follows, compared with the lead), and with
      no established member the conversation is unchecked and the head records it (the user is told nothing:
      decision 97).
  - **A member that keeps coming and going** (open item B.15; plan 03's round 03.9, its mt-block half; directory-spec 12.5;
    specified 18 Nov 2026 before its code). A member that leaves mid-work, again and again, costs every head a
    replacement each time; it is kept out for a time that doubles each time. This is no cheat (no penalty, no evidence,
    nothing paid back): it orders who serves.
    - *Who decides:* the head that saw it, from its own record (DIR-I10): its trust file. Never another node's report.
    - *What is a flap:* a member lost while it served this head's conversation: `gone(..., 1)` (I19's doubling: its
      connection broke or closed, a deadline, a lag, a protocol fault, rows that are not numbers) after it had joined
      (`t_join > 0`: set only where the member is accepted and fed, FEEDING; read in the code). Not a flap: a goodbye
      (`gone(..., 4)`: its owner took the device back, which the network never dictates), a release (3), a give-way
      goodbye (round 284: a goodbye), an exclusion for the conversation (2), a probe, a connection that never came up.
    - *The head's own outage is nobody's flap* (DIR-I21; the review's M12): a loss is held 10 s (`pending_flaps`); it
      counts only when no other member of this head (another key, any block) was lost within 10 s of it and at least one
      other member session of this head that was up at the loss did not end by a loss in that window. Members lost within
      10 s of each other count for none of them (the head's Wi-Fi, its sleep, its node's restart look exactly so); a head
      with no other session counts nothing. `flap_settle()` decides each step and once at the answer's end with what is
      known (before the trust file is saved), so a loss inside the last 10 s is neither lost nor counted twice.
    - *The time kept out:* 10 min x 2^(flaps - 1), at most 2 h while the flaps came from fewer than 3 separate
      conversations, at most 24 h after; a flap within 60 s of the last one is the same flap (one crash seen twice: one
      device in two blocks); 7 days with no flap set the count back to 0 (integrity-spec 6's forgiveness, shorter: this is
      no cheat). A conversation is one head run (a resume is another). Kept across the head's restarts (the trust file).
      `apply_ban` keeps it out until the later of `ban_until` and `flap_until`; the greeting's check says which
      (`is kept out by this head for N more s (B.15: it keeps coming and going ...)`). I19's in-memory doubling (the
      conversation) and the flaps (the days after) are two clocks: neither resets the other.
    - *The trust file's line* (12 fields; lines of 5 to 11 fields are still read, the missing ones 0): `KEY clean bad
      ban_until exams tag last_bad clean_at_bad flaps flap_until last_flap convs` (the last four: an int, unix ms, unix
      ms, an int: the separate conversations its flaps came from). mt-node's `--dir-trust` reads the first three.
    - *Events:* `FLAP member %d (port %d): kept out by this head for %.0f s (flap %d, from %d conversations) (B.15)`;
      `FLAP member %d (port %d): the same flap as its last ...: not counted again (B.15)`; `FLAP-NOT-COUNTED member %d
      (port %d): the head's own sessions fell together (another member lost within 10 s | no other session of this head
      stayed up) (B.15, DIR-I21)`.
    - *Test switch (named):* `MT_BLOCK_TEST_FLAP_S=s`: the doubling's base in seconds instead of 600; every time of the
      rule (60 s, 2 h, 24 h, 7 days) scaled by s / 600; the 10 s hold is not.
    - *Failure cases:* the head restarts (the flaps and times kept: the file); two sessions of one device lost together
      (one flap, the second "the same"); the answer ends inside the 10 s (settled at its end); the trust file not given
      (no flap is counted: off unless given, as I22); a member's key unknown (MT_BLOCK_ID=0: named by its address, a
      shortcut).
    - *Invariants:* DIR-I21 (a flap is counted only by a head that saw the member serve and lose it while its own other
      sessions stayed up); FL-I1 a goodbye, a release or a give-way goodbye is never a flap (a session its member cut at stop now while an
      answer was being written, 300 ms after the stop, is no goodbye: it is a loss and may be counted; member-offer-spec 14's
      Named says why it stays, round 421); FL-I2 a flap's time only grows
      within its caps, and only a counted flap moves it.
    - *Tests (written, gathered for the end):* the selftest's `flaps (plan 03.9)` line (the 5-, 8- and 12-field lines read,
      the 12 written; 10, 20, 40, 80, 120, 120 min in one conversation, then the 24 h cap from 3 conversations, the same
      flap, the 7 days, the switch's scale); the suite's FL1-FL4 (MT_BLOCK_TEST_FLAP_S=30: the plan's 3 s is too short for
      a real member's restart between two conversations).
    - *As built (18 Nov 2026; mt-block v2.62 (plan 03.9), llama.cpp-mt-r278b\mt-block-r03-9.exe by experiments\r03-9-build.ps1;
      tools\mt-block\patches\r03-9-flap.py, r03-9-suite.py; selftest ok):* as above. Named: the FLAP line gives seconds,
      not the plan's minutes (the test switch's times are seconds); `HMem::t_gone` (NEW) tells whether a session was up at
      the loss; the "demoted, not banned" rule after a flap (chain-spec 11, 04.9) is not built here.
    - *Demoted, not banned (plan 04.9's second piece, mt-block v2.99; chain-spec 22.3):* a member whose last flap is within 7
      days (this switch's scale) and whose flap time has passed follows and does not lead while a member of its block that is
      not demoted may lead (its block's policy between steps; I7's promotion and 05.2's hand-over skip it); with no such member
      it leads on. A member with a pending restart (its HELLO_OK's "restart") is demoted alike. CH-I60.
- **I23 A member is named by its key (work order 12, the engineering review's B5; round 285):**
  - *Why:* the head's memory of members (I22: the checks a new device owes, its ban, its exams) and one vote a
    network (I15) named a member by its address. An address proves nothing: (a) a cheater that answers at an
    established member's address takes its trust and leads unchecked; (b) it can answer wrongly "as" an honest member
    and get that member banned; (c) an honest member whose address changes (a router gives a new public port: open
    item B.8) loses its 50 clean checks every time; (d) a banned member comes back by changing its port.
  - *The device key:* an Ed25519 key pair made on the device at its first start from the system's own random source
    (never the program's), its 32-byte seed kept in a file only its owner reads (MT_BLOCK_KEY_FILE; the installed
    program gives one file for the link's node and the member, in the user's store). It never leaves the device. It
    names a device, not a person. Without the file a member makes a key for this run only and says so: every head
    then meets a new device every time (it never becomes established: safe, and useless to a cheater).
  - *The greeting:* a head's HELLO carries "idv" 2 and "eph", its one-time X25519 public key, fresh for this
    connection (the challenge). A member that knows "idv" answers HELLO_OK with "key" (its public key), "eph" (its
    own one-time X25519 public key) and "sig": its Ed25519 signature over "MTB2-ID2" and these fields, each with its length before it: the head's eph, the member's eph, the member's
    key, the model hash, the block's first and last layer, the width, the kind, the member's instance id, the head's
    instance id as this HELLO gave it, the intent. So a signature answers one HELLO only (a recorded one is refused:
    another challenge) and covers everything the member says it is.
  - *The head:* it checks the signature before the member is anything but a candidate. Right: the member's name is
    its key (64 hex characters; 16 shown in the logs) in the trust file, the evidence, the votes' owners ("mem:" and
    its key) and the kind matches. Wrong, or missing where the HELLO asked: the member is not used ("no identity"),
    whatever else it says; its address is not banned (an address proves nothing) and no key is blamed (a wrong
    signature names nobody).
  - *One key, one place:* two candidates that show one key are one device: the second is not taken beside the first
    (no fake backup, I17; the instance id did this, a value a cheater chooses).
  - *The trust file:* its lines are named by keys. A line named by an address (rounds 277-284) is not read: it proved
    nothing. A member's kind is a part of what it signs but not of its name: a device that changes its program keeps
    its key and its record (a ban follows the device).
  - *Old sides:* a member that does not know "idv" (before v2.21) answers without a key: a head given MT_BLOCK_ID=0
    (the lab's old members, the 122B's scripts) names it by its address as before, a *shortcut*, named; any other
    head does not use it. A head that sends no "idv" (before v2.21) gets today's HELLO_OK: the member loses nothing.
  - *The session after the greeting (round 285b):* the signature alone covers the greeting; a box in the middle that
    passed the greeting on to the honest member could answer the steps itself. So:
    - the two "eph" are one-time X25519 public keys (made for this connection, their secrets wiped once used); the
      greeting says "idv" 2 and the signed text starts "MTB2-ID2";
    - both sides compute the shared secret (all zeros: refused, "no identity") and from it two keys, one a
      direction: BLAKE2b keyed with the secret over "MTB2-TAG1 h>m" (or "m>h"), the head's eph, the member's eph
      and the member's key;
    - every message after the greeting, in both directions (STEP, RESET, BYE, PING; ANSWER, ERROR, BYE, PONG), is
      followed by 16 bytes: BLAKE2b keyed with its direction's key over a counter (the number of messages sent in
      that direction in this session, 8 bytes, not sent), the 24-byte header and the payload. The header's size
      field does not count the tag: every size check stays as it was;
    - a message whose tag is wrong is not used: the head drops the member ("a message's tag is wrong": replaced as
      a member that is gone, I1; nobody is banned, a wrong tag names nobody); the member ends the session (zeroed,
      its place free). So a step, an answer or a goodbye that is forged, changed, played again, dropped or moved
      fails: the counter is part of the tag;
    - a member's goodbye from its watch (round 284) and its answers share the session's counter under its send
      lock: never two messages with one counter;
    - *the cost, named:* two X25519 operations a greeting on each side; a tag over 8 KB a row (microseconds); a
      512-row prompt is 4 MB hashed once by each side (some ms). To be measured on the real chain: no visible
      change expected (tests-owed).
    - *Old sides:* a HELLO with no "idv" (the suite's plain client, a head before v2.21) gets a session without
      tags, as before; a head with MT_BLOCK_ID=0 takes a member without a key and without tags (the shortcut).
      There is no "idv" 1 in the field (v2.21 was never deployed).
    - *Tests:* K9 a box in the middle changes one byte of an answer: the head says the tag is wrong, drops that
      path, the text is the reference's; K10 it changes one byte of a step: the member ends the session ("a wrong
      tag"), the head replaces it, the text the reference's; K11 it plays an answer twice: refused; and every other
      case of the suite runs tagged.
  - *One device, one key (plan 06's round 06.4; specified 17 Nov; its mt-block half built 17 Nov in mt-block v2.33,
    llama.cpp-mt-r278b\mt-block-r06-4.exe, its tests owed; mt-node's `--device-key` with plan 02's next version):* the device key file is 64
    lower-case hex characters and a newline, the 32-byte seed S (today's form: every member keeps its name), or plan
    02.10's protected form `"DNK1" 'D' | DPAPI blob` (Windows), read by the same loader (mt-id.h's `load_key`). From S:
    the device key = Ed25519(S), as today; the link key's secret = BLAKE2b-256 keyed with S over the 19 bytes
    "DNILE-LINK-X25519-1" (`link_secret`: domain separation, as WireGuard and Noise derive keys with BLAKE2; neither key
    reveals the other or S). mt-node given `--device-key FILE` uses it (link-security-spec 9d); its `--keys FILE` (a raw
    X25519 secret) stays for the lab's deployed nodes ("the lab's old key files") until each device is redeployed, and
    the friend's link keeps it until his package. The two public keys are bound by the directory card's field 2 (plan
    03, signed by the device key); without a card, `mt-node --device-key FILE --show-keys` prints both public keys,
    never the secret. **KEY-I1:** one device has one secret seed; every key it shows derives from it.
  - *The head's name (06.4):* a head loads the same MT_BLOCK_KEY_FILE (none: a key for this run, as a member). Its
    HELLO gets "hkey" (64 hex, its Ed25519 public key) and "hsig": Ed25519 over "MTB2-HD1" then, each with its u32 LE
    length before it, the head's eph (32), hkey (32), the model hash, split, last and width (u32 LE each), the instance
    id it shows this member, the intent; "idv" becomes 3. The session's tag keys add hkey to their input ("MTB2-TAG2
    h>m" or "m>h" | the head's eph | the member's eph | the member's key | hkey), so a HELLO replayed by another device
    gives a session whose tags it cannot make: the head's possession of its eph secret is proven by its first tagged
    message (the binding of SIGMA's and TLS 1.3's handshakes). The member's signed greeting adds hkey ("MTB2-ID3"; the
    fields of "MTB2-ID2" then hkey). TAG2 and ID3 only when the HELLO said idv 3: a head of v2.28 (idv 2) and a member
    of this round still agree.
    - **The join's fields signed (round 416; open item G.8 (e); specified 27 Nov 2026 before its code; mt-block v2.160):** a
      head's join that names its conversation (`conv`) carries NEW `"hsig2"` (128 hex): Ed25519 by its key over NEW "MTB2-HD2"
      then, each with its u32 LE length before it, the whole MTB2-HD1 text of this HELLO, conv (the 16 hex as sent), vs, notice
      (each a u32 LE: 0 when absent), est_kb and open_n (each its decimal text as sent, "0" when absent) and pv (a u32 LE): the
      join's fields that were in no signature. MTB2-HD1 and its `hsig` are unchanged, so every member of v2.33 on checks the head
      as before and ignores `hsig2` (an unknown field). A member of v2.160 on, after hsig, checks hsig2 when it is there: wrong (or
      on a probe, or without conv): ERROR BAD_MESSAGE "no identity (the head's signature of its join's fields)", the session
      ended, no place taken, nobody banned (hsig's rule). **Required since round 496 (mt-block v2.177; open item G.8 (e)):** a
      join that names its conversation and carries no hsig2 is refused the same way (its log: `a join that names its conversation
      without hsig2 (MTB2-HD2): refused, no place taken (KEY-I5)`), so a forwarder that strips hsig2 and changes conv is caught.
      Round 416 had left it optional for heads before v2.160 and named the gap until the network's next protocol version
      (MT_BLOCK_PV 2); decided in round 496 (decision 246): no program of the network was released before its first release,
      so the network's first protocol version carries the rule itself and MT_BLOCK_PV stays 1. A member before v2.160 still
      ignores hsig2 (an unknown field). The pow, jch and
      minver fields are their own proofs and stay outside it; "layers" is in MTB2-HD1 already (split and last are the slice's).
      **KEY-I5:** a member of v2.160 on never takes a join whose hsig2 is there and does not prove the head's key over the join's
      fields as received; from v2.177 on, never a join that names its conversation without one. *Tests:* the selftest's lines (mt-id.h's keys line: MTB2-HD2's layout; `(round 416)`: a head's hsig2
      made and checked, a changed conv, vs, est_kb or pv refused); the suite's HK7 (a fake member; the suite's own client signs):
      (a) a join with conv and a wrong hsig2: ERROR "no identity (the head's signature of its join's fields)", no place taken;
      (b) the right one: HELLO_OK, one place taken; (c) no hsig2: HELLO_OK (a head before v2.160) up to v2.176, refused from
      v2.177 on (round 496: ERROR "no identity (the head's signature of its join's fields)", said, no place taken); (d) (b)'s hsig2 with conv
      changed: refused; (e) a head of v2.160 with a fake member of v2.156 (mt-block-r410.exe): served, the reference's text; and
      every suite case's joins carry hsig2 from this version on.
    - *The member with it:* checks hsig before anything else; keeps hkey in memory for the session (plan 05.5's
      RECEIPT-HOOK and A9's scores read it there); its log names a head only by 8 hex characters of BLAKE2b(a secret
      of this member run, hkey): a member's disk never holds a head's key (the head is a user's device: privacy-spec
      1). A head with no "hkey" (idv 2) is served as before, logged "unnamed head" (A9 scores it as new). A wrong
      hsig: ERROR "no identity (the head's signature)", the session ended, no place taken, nobody banned.
    - **KEY-I2:** a session with a named head is bound to that head's key: its tags cannot be made without the head's
      eph secret. **KEY-I3:** a member's disk never holds a head's key.
    - **A key's age from the directory's record (round 970), mt-block v2.238; built, not run (open item G.20 (a); capacity-spec
      3b's A9; directory-spec 16's row):** with NEW `MT_BLOCK_KEY_AGES=<file>` a member takes a head key's age for A9 from the
      file its node writes out of the node's own record of the days a key's card was seen (never an age somebody vouches for),
      and no longer from this run's memory. The form read is the node's file D/ages (directory-spec 10.16): a first line
      `DNAG1 DAY`, then one key a line, `KEYHEX FIRSTDAY LASTDAY DAYS` (64 lower-case hex; the UTC days, unix seconds / 86,400,
      of the first and the last sight, FIRSTDAY at least 1 and at most LASTDAY; DAYS, the days seen of the last 60, 1 to 60);
      a key's line of any other form is skipped and counted; a file whose first line is not DNAG1's is not taken at all. The
      age is now less FIRSTDAY's start, in days, never under 0 (LASTDAY and DAYS are checked and not used: A9's rule is the
      first sight, capacity-spec 3b); a key the file does not hold is new (age 0), and so is every key while the file does
      not open or is not DNAG1's (said once a change, `A9:`). The file
      is read again at most once a minute, at most 200,000 lines. Unset: the record in memory, as before. A9 itself stays
      behind MT_BLOCK_NEWCOMERS, off (decision 109 (1)) until the node's export exists and both are tried together. KEY-I3
      stands: the file is the node's list of keys whose cards it saw, written by the node; the member writes no key anywhere.
      **Named:** this round's first build read three tokens a line, from directory-spec 16's words, before 10.16 was
      written; the form above is the second patch's (r970-block2.py), in the binary that carries the round's name. A key the
      node has not seen for 60 days has no line and is new again (10.16); a head that never served has no card and so no record: it stays new at every member (directory-spec 16's
      decision, not mended here). Case NC3 (written, not run).
    - **The head's proven set kept (round 970), mt-block v2.238; built, not run (open item B.46 (b); directory-spec 3a.10):**
      with NEW `MT_BLOCK_PROVEN_FILE=<file>` a head keeps the keys whose proofs it checked across its runs, in the node's own
      form of D/proven: `KEYHEX KIND D` a line (KIND 1 or 2, D 0 to 255: the best proof checked). The file is read once, at
      the set's first question (a line that does not parse is skipped; for a key named twice the higher figures stand; the
      set's bound of 4,096 keys holds, the oldest lines out); a line is added when a new check passes or raises a key's
      figures; a file that held more lines than keys is written again whole (a new file beside it, then renamed over). A proof
      found false is not kept (in memory, as before). Unset: in memory only, as before. The file is the head's own word to
      itself: whoever can write it can spare a key its hash at this head and nothing else (the member's own checks and the
      card's signature are untouched). **PV-I1:** with the variable unset no file is read or written. Case PV1 (written, not
      run).
    - **A whole replay's line (round 970):** `REPLAY: P positions through B blocks, M MB a hop (chain-spec 27.7)` and the
      re-plan's price (LN-I7) are written as built in chain-spec 27.7.
  - *The lab's key files (06.4):* every script that starts a lab member or head gives MT_BLOCK_KEY_FILE outside the
    repository: on this PC `downloads\keys\<device>-<role>-<port>.key` (the program makes it at first start;
    downloads\ is never committed nor read by a session), on the Mac `$HOME/.deepnile/member-<port>.key` (0600, made
    by the program). The suite keeps a key a run except where a case needs one (K3-K5). **KEY-I4:** no lab script
    that runs a chain uses MT_BLOCK_ID=0 or MTB1.
  - *The shortcuts (06.4):* MTB1 is refused by default (ERROR VERSION, "this member speaks MTB2"); MT_BLOCK_V1=1 keeps
    it, a test switch named so, until plan 05's minimum-version deadline passes, then the code goes (plan 08's
    cleanup). MT_BLOCK_ID=0 stays a test switch (round 297's script and the suite's K7), named so in a comment.
  - *Failure cases (06.4):* a head with idv 3 and a wrong hsig: ERROR, session ended, no place taken; a head of before
    (idv 2): served, "unnamed head"; a replayed HELLO (another device): the first STEP's tag is wrong, the member ends
    the session (285b's rule); the key file damaged: the program does not start (as today); a DPAPI blob on another
    user or device: CryptUnprotectData fails, the program does not start ("its key file cannot be unprotected here");
    mt-node given both `--device-key` and `--keys`: exit 2, "one key: --device-key or --keys"; one key copied to two
    devices: two cards of one key, plan 03's TWICE evidence, nothing more here.
  - *Tests (06.4; the suite's cases HK1-HK6, its signing client ed25519.py signs "MTB2-HD1" for HK2):* HK1 a head
    with a key file and two members: each member's log has an 8-hex head name, different between the two, and never
    the head's 64 hex (KEY-I3); HK2 the suite's plain client sends idv 3 with a wrong hsig: ERROR "no identity", no
    place taken; HK3 a HELLO replayed from HK1's head: the member ends the session at the first STEP (KEY-I2); HK4 a
    head of round 300c (v2.28, idv 2) with this round's members: served, "unnamed head", the reference text; HK5 a v1
    client with and without MT_BLOCK_V1=1: refused, then served; HK6 `mt-node --device-key F --show-keys` and
    mt-block's "MEMBER key" on the same F: the Ed25519 keys equal, the X25519 key equals `link_secret`'s (KEY-I1; the
    link's list gets it as test_devicekey.py); and every case of the suite with idv 3.
  - *As built (06.4's mt-block half, 17 Nov; tools\mt-block\patches\r06-4-keys.py, r06-4-suite.py):*
    - the key file's loader (mt-id.h `seed_from_bytes`, `load_key`) reads up to 16 KB; a "DNK1" 'D' blob's clear text is
      the seed's 32 bytes or its 64 hex characters (whichever plan 02.10's `--protect-keys` writes: both read); on macOS
      and Linux that form says "its key file ... is protected for Windows (DNK1): it cannot be read here". `load_key`
      takes an optional `link_sk` that gets `link_secret(S)` before S is wiped: mt-node's `--device-key` calls the same
      loader (one copy of the code). `link_secret`'s value for the public test seed 0, 1, ..., 31 is in the selftest
      (34a96003...bfb6, Python's hashlib gives the same).
    - MTB2-HD1's "model hash" is the HELLO's "model" text (the block's 32 hex characters), as MTB2-ID2 signs it; split,
      last and width are u32 LE. A head's name in a member's log: BLAKE2b with a 4-byte output (8 hex), keyed with 32
      random bytes the member makes at its start: `JOIN session N: its head shows the instance id I (head h8)`, or
      `(an unnamed head: N so far)` for idv 2. The head's own log says `HEAD key: <64 hex>` (its own device's public
      key, on its own device).
    - The wrong or missing hsig's ERROR is BAD_MESSAGE with the text "no identity (the head's signature)"; the member's
      error log says it, without the key. The check runs before the model's (before anything, as specified).
    - **A choice the spec did not make:** a head of this round also takes a member before it (v2.21-v2.32: it reads
      idv >= 2 and signs MTB2-ID2 with TAG1 keys): the head checks MTB2-ID3 first, then MTB2-ID2; with ID2 the session's
      tags are TAG1 and its log says "signed MTB2-ID2 (a member before plan 06.4 ...)". Why: the deployed members and the
      suite's K12 (a head of each version with the other's member) keep working; the cost, named: a box in the middle
      that strips hkey and hsig from the HELLO (setting idv 2) makes a member of this round serve the head as "unnamed"
      (A9 scores it as new); it still cannot make the session's tags (no eph secret), so it gains no session. A head
      that refuses ID2 is plan 05's minimum-version step (decision 93), not this round's.
    - MTB1 off: a v1 connection's 16-byte header is read whole, then the member answers an MTB2 ERROR VERSION "this
      member speaks MTB2" and closes (a v1 head reads "MTB2" where it expects "MTB1": refused). With MT_BLOCK_V1=1 the
      texts say "MTB1 and MTB2" as before.
    - I24 by key: `shown_id` over the card's key's 32 bytes (`Cand::expect_key`, round 289's card), else the address as
      before; a key proved only by an earlier greeting of this process does not count (the first HELLO to a member would
      show another id than a later one: I17's place taken back would break).
    - The Mac's script (tools\mt-block\mac\build-mac.sh) gives its member `MT_BLOCK_KEY_FILE="$HOME/.deepnile/member-50052.key"`
      (the folder made 0700, the file 0600 by the program); it reaches the Mac only through a command the founder pastes
      (plan 01's 01.6). Left for the scripts of plans 01, 04 and 07 that start lab members or heads (KEY-I4): the line
      in the guide's section 2 (plan 08). Old experiments\ scripts that probe a member with MTB1 (rounds 159-185) need
      MT_BLOCK_V1=1 if they are ever run again.
    - Not built here: no suite case for I24 by key (the plan named none); the speed pair (one more signature a greeting
      on each side) joins tests-owed items 8 and 9's pair.
  - *Failure cases:* the key file unreadable or damaged: the member does not start (it never runs under another name
    silently); no random source: it does not start; a signature over another challenge, another key's signature, a
    key that is not a point, fields changed on the way (the kind, the block): all "no identity"; a member that shows
    one key now and another later at one address: two devices (the address is not the name); a trust file from
    before: its address lines are skipped and counted in one log line.
  - *Tests (the suite, cases K1-K7; a signing client in the suite, tools\mt-block\suite\ed25519.py, checked first
    against RFC 8032's vectors):* K1 the greeting verifies with the member's key and fails on any changed field; K2 a
    replayed HELLO_OK (another challenge) is not used by a head; K3 a member with a key file shows the same key after
    a restart, and without one another key each run; K4 the trust goes with the key: an established member on a new
    port is still established, and a new member at an established member's old address is new (it leads only
    checked: I22); K5 a ban goes with the key: an outvoted member on a new port is still kept out; K6 one key at two
    addresses holds one place; K7 an old member (no "idv"): not used, and used by address only with MT_BLOCK_ID=0.
  - *Round 340 (decision 180 (1), (2); round 338 the first whole run since plans 06.2 and 06.9b):* K5's ban is a
    cheater's (bad 2): a first outvote's (bad 1) is a bench that a fresh own test lifts (decision 91, BENCH-I1), so the
    member was taken. K7's test switch MT_BLOCK_TEST_ID=nokey makes a member that also never signs its votes (mt-block
    v2.133): since 6c it signed them when a join asked, and a head that proved no key for it (MT_BLOCK_ID=0) dropped it
    at its first answer ("broke the protocol (an unexpected message)": a signed answer is 64 bytes longer).
- **I24 A head shows each member another instance id (round 285):**
  - *Why:* a member keeps one place a head instance and gives it to whoever shows that instance id again (I17: a head
    that lost its connection takes its old place back). A head showed every member the same id, so a member that
    serves a head could take that head's place at any other member, again and again: its conversations cut.
  - *The rule:* a head makes a 32-byte secret at its start and shows each member BLAKE2b(the secret, that member's
    address), 16 hex characters. One member sees one id, always the same from this head's process; no member can
    compute what another sees.
  - *The limit, named:* the id goes with the address the head dials; a member reached again on a new address sees a
    new id, so the old place there stays held until its idle limit (120 s, I6). The directory's cards will name a
    member by its key (Phase 4): the id then goes with the key.
  - *Test:* K8: two members serve one head; the ids they log for it differ; a client that shows one member the id the
    other saw gets its own place, and the head's session there goes on.
  - *By key (plan 06's round 06.4):* a head that knows a member's key before dialing (its card, plan 03) shows it
    BLAKE2b(its secret, the member's key) instead of BLAKE2b(its secret, the address): the limit above ends with the
    cards (a member on a new address sees the same id).

## 5. Protocol v2 ("MTB2")
- **With the economy's protocol (economy-protocol-spec 4, 4.3, 4.5, 8.2; noted in round 588):** the count (a control message), the HELLO's "ptk" (the payer's ticket), the TURN notice (8.2), the member's states of 4.3, ERROR "no count" and "the ticket is spent"; KEY-I3's disk holds counts only sealed (4.5); RECEIPT-HOOK is replaced by the count.
Every message is a 24-byte header, then the payload.
```
magic "MTB2" | u16 version (2) | u16 type | u32 msg_id | i32 pos0 | u32 n | u32 payload_bytes
```
- **Types:**
  - head -> member: HELLO, STEP, RESET, BYE, PING;
  - member -> head: HELLO_OK, ANSWER, ERROR, BYE, PONG.
- **payload_bytes:** checked against the type before anything is read.
  - STEP: n x width x 4.
  - Control: at most 4 KB.
- **HELLO:** the payload carries:
  - the head's model hash, block (split, end) and width;
  - its instance id (random, per process start);
  - the intent: *probe* (who are you: no slot) or *join* (takes a slot if one is free);
  - "idv" 2 and "eph" (I23): the head asks for the member's key and gives its one-time key (its challenge).
  - from mt-block v2.33 (plan 06.4): "idv" 3, "hkey" (the head's Ed25519 key, 64 hex) and "hsig" (its signature over
    "MTB2-HD1": I23 "the head's name"); the member's HELLO_OK then signs "MTB2-ID3" and the session's tags are TAG2.
  - from mt-block v2.36 (plan 06.6), a join only: "conv", 16 hex characters, the conversation's id (I17: one place a
    conversation; not signed, as built there).
  - from mt-block v2.160 (round 416), a join with conv: "hsig2", the head's signature over "MTB2-HD2" (conv, vs, notice, est_kb,
    open_n and pv after MTB2-HD1's text: "The join's fields signed", section 4).
  - *Specified 28 Nov (round 508; chain-spec 27.3; not built):* a join whose conversation's context C is not 2,048: NEW "ctx":C,
    signed in hsig2's text after open_n only when present; a member whose places hold fewer positions (its C_place) refuses it
    ERROR(NO_ROOM), its text "positions: N a place", before a place is taken (LN-I1).
  - from mt-block v2.40 (plan 06.9b, decision 112), a join only: "vs":1, the head asks for signed votes
    (docs\integrity-spec.md 6c); sent in every join, real or decoy.
  - from mt-block v2.254 (round 994; later-phase-spec 1.10 (c), C0-I3), only with MT_BLOCK_RESERVE set (off): a join that
    replaces a lost member carries "replace":1, "chain_of" (the ring's ch in hex, the conversation's id, or "star"; 64
    characters at most) and "epoch" (the ring's epoch, or the step + 1 in a star); not signed. A member with
    MT_BLOCK_RESERVE=n gives it one of its n reserve places (no A5 proof) when its ordinary places are full, once a head
    key a minute; otherwise it is an ordinary join. A member that does not know the fields ignores them.
  - from mt-block v2.124 (plan 09.3), a probe or a join: "layers":[lo,hi], a slice of the member's run (section 8d); split, last
    and model are then the slice's.
  - from mt-block v2.43-v2.45 (plan 05.2-05.4), a join only: "notice":1 (it reads T_NOTICE: member-offer-spec 14),
    "est_kb" (its line estimate of the conversation: member-offer-spec 16), "pow" (16 hex: the join proof, when the
    member's HELLO_OK or refusal said a difficulty: capacity-spec 3b, A5). HELLO_OK gains "jd" (the difficulty, when
    above 0) and "vs":1 (06.9b); ERROR gains PREEMPTED = 10 (A8, behind MT_BLOCK_PREEMPT).
- **HELLO_OK:**
  - "key", "eph" and "sig" when the HELLO asked (I23): the member's name is its key, proved for this HELLO;
  - the member's model hash, block, width and kind (backend, build, numerics version);
  - its instance id;
  - free sessions, warm-up done or not, its measured step time for 1 row and for 512 rows.
  - *built 17 Nov in mt-block v2.31, its tests owed (docs\integrity-spec.md 10.5):* "own_t" (unix seconds of its last own test
    whose two runs gave the same bytes; 0 if none) and "dev" (the device's name: logs only, never compared), both
    before "version" and outside the signature; the kind is then its own test's (section 3), t1 and t512 its second
    run's.
  - *Plan 07's 07.11 (D.11, 18 Nov; mt-block v2.55, its tests owed):* `"rows_ms":[r1,..,r8]`, the member's own ms for a
    step of 1 to 8 rows (the median of three timed calls each, in its start after the own test and before "ready", on
    the public vectors of 10.12's own test, its sequence zeroed after: P1; not part of the kind: the own test's digest is
    unchanged), and `"rs":<n>`, the snapshots of the last call it keeps (MT_BLOCK_RS: n - 1 guesses can be taken back
    at D = 1). Both appended after "pv" (outside the signature, as "jd"). A fake member's table is its t1/t512 line. A
    head reads an older member (neither field) by its t1 and t512 line, as expect_ms() did; with a table, expect_ms()
    takes the table for a step of 1-8 rows.
  - *Specified 28 Nov (round 508; chain-spec 27.3; not built):* NEW `"ctx":C_place`, the positions each of its places holds
    (MT_BLOCK_PLACE_CTX; 2,048 today), after "pv" outside the signature; a head reads a HELLO_OK without it as 2,048.
- **HELLO errors:**
  - a mismatch: ERROR(WRONG_MODEL);
  - a full member: ERROR(NO_ROOM);
  - an unknown version: ERROR(VERSION), with the versions it speaks.
- **The model hash:** SHA-256 over the block's tensors (names, shapes, types and data), computed once at load. It is cached against the file's size and time. Two fine-tunes, or two files of one quant, never match.
- **STEP (pos0, n <= 512 rows) -> ANSWER (n rows):**
  - The answer's payload starts with the member's compute time and queue length, so its load comes with every answer.
  - **Rollback:** a STEP at pos0 drops what the session held from pos0 on (refused guesses). A member that cannot do this sends ERROR(ROLLBACK_REFUSED) and ends the session.
  - **The hash:** the head hashes every answer itself, from the bytes it received. The member is not asked for a hash.
  - **A signed session** (from mt-block v2.40: the join's HELLO said "vs":1, the member's HELLO_OK answered "vs":1,
    integrity-spec 6c): the answer's payload is comp_ms (4) | queue (4) | sig (64) | rows, the signature the member's
    vote (Ed25519 over "DNILE-VOTE1", the block, the head's key, conv, the kind's hash, the session's chain, pos0, rows
    and the answer's 16-byte hash); the head checks it on arrival and drops a member whose signature is wrong.
- **ERROR codes:** BAD_MESSAGE, POS_OUT_OF_RANGE, ROLLBACK_REFUSED, DECODE_FAILED, NO_ROOM, WRONG_MODEL, VERSION, BUSY, DEADLINE.
- **BYE:** either side leaving on purpose (a member's owner closing it, a head ending the conversation). The other side acts at once, without waiting for a timeout.
- **No message of this protocol carries a weight** (LINE-I1, plan 05's 05.3).
- **T_NOTICE (type 10; plan 05's round 05.2, specified 17 Nov; built 18 Nov in mt-block v2.43, its tests owed: member-offer-spec 14's "as built"; why "lowered", or "memory" from the paging watch, 14b):** member -> head, a control payload of at most 4 KB, tagged as every control message (I23): `{"leave_s":120,"why":"lowered"}`: the member will leave in leave_s seconds because its owner lowered its offer (member-offer-spec 14). Sent only to a head whose HELLO said `"notice":1` (a new field of the head's HELLO); an older head gets nothing and a BYE at the notice's end (it would read an unknown type as a broken protocol). The head marks the member leaving, joins a follower in the background, promotes a trusted follower at the next 8-step check if the leaving member leads, and releases the leaving member by BYE: never a fault. Types 11-25 are plan 04's chain messages.
- **T_ENDC (type 27, signed), T_WIT (type 28) and T_WACK (type 29) (HS-O3; designed in rounds 590-596: docs\plans\hs-o3-design.md
  2.6, eighth version; not built):** control payloads, tagged as every control message (I23), only in a session whose HELLO_OK
  said NEW `"wit":1` and `"vs":1` (a HELLO_OK with "wit" and no "vs" is read as one without "wit", counted; an older member gets
  none, as T_PARK's rule). Integers little-endian.
  - *T_ENDC,* head -> member, 122 bytes: `"DNEC3"` | j (u32: the answer's number in this head process for its conversation) | c
    (32) = BLAKE2b-256("DNILE-EXC2" | s), s fresh each time | form (u8: 1 D, 2 W) | n_h (u64: max(the head's clock's round, its
    node's newest verified round)) | n_vh (u64: that newest round, 0 none) | sig (64): Ed25519 by the head's device key over
    "DNILE-EXEC3" | the head's key (32) | the member's key (32) | conv (8) | j | c | form | n_h | n_vh (136 bytes). Once for each
    answer ended without a code, in every session (real, decoy, second reading), at the real timing (after the votes' wait, no
    step in flight, before that session's T_PARK or BYE), **only to a member that gave, by that wait, a signed vote (integrity-spec
    6c) of a step of that answer that verifies and began before its end**; never to a parked session; never twice for one j.
    conv is this conversation's id in this head process (4's join field: 8 random bytes every conversation draws at its first join
    in the process, the person's, each decoy's and each second reading's, the same in its rejoins), new in every process, a resumed
    conversation's too, never shared, so (head, conv) names one conversation of one process. The member checks the
    signature with the key the HELLO proved (hkey); one that fails gets no T_WIT (counted).
  - *T_WIT,* member -> head, 137 bytes, at once, one a key a (head, conv, j) whatever the device's sessions of that conversation
    (device-wide, by an atomic create of a lock file, so two member processes of one device key are one witness: the first
    T_ENDC that verified is answered, on its session; a later one is compared and counted when it differs): `"DNEW5"` |
    j (u32) | n_m (u64: round_at(its clock)) | n_vm (u64: its node's newest verified round, 0 none) | σ_vm (48: that round's
    signature, zeros with 0) | sig (64): Ed25519 by the member's device key over "DNILE-EXW5" | the head's key (32) | the member's
    key (32) | conv (8) | j | c | form | n_h | n_vh | n_m | n_vm | σ_vm (199 bytes). The member's stranger bit (the head's key
    neither its own nor in its MT_BLOCK_FRIENDS) is not in it: it goes only into the member's sealed j = 1 record
    (economy-protocol-spec 5.11). The member judges nothing else and refuses nothing.
  - *T_WACK,* head -> member, 110 bytes, at once for the first T_WIT of each key for its j, decided under one lock a (conv, j, key)
    across that key's sessions (a second, or a racing one, is neither acknowledged nor listed, counted): `"DNEA3"` | j (u32) | h (32: BLAKE2b-256 of the T_WIT's 137 bytes) | status (u8: 1 counted, 2 counted with its
    clock clamped, 3 late, 4 bad, 5 not a stranger) | arrival (u32: ms from the T_ENDC's send, the head's monotonic clock) | sig
    (64): Ed25519 by the head's device key over "DNILE-EXWA3" | the head's key | the member's key | conv | j | h | status |
    arrival (124 bytes). Never to a parked session: each session's T_PARK waits until its member's key has its T_WACK or 5 s from
    the T_ENDC have passed. A first T_WIT after those 5 s is acknowledged late (3) only on a session that did not park (the
    person's next op came first); after its session's T_PARK it is neither acknowledged nor listed (counted). The member checks it
    and keeps it with the signed T_ENDC and its T_WIT in its j = 1 record.
- **PING/PONG:** a head idle between two messages of the person sends PING every 30 s. A member drops a session that sent nothing for its idle limit (120 s by default), freeing the slot (I6). From plan 05's round 05.1 (specified 17 Nov, not yet built) a PING keeps a place only within the idle limit counted from the session's last STEP (section 8, "Places, shares and the idle limit").
- **msg_id:** increasing per session. An ANSWER carries the id of its STEP, so an answer can never be taken for another.
- **Security:** the link seals every packet between two devices by their keys (v7 on); a member listens on 127.0.0.1 only. The block layer's own: a member is named by its key and signs its greeting, and every message of a session carries a tag (I23, rounds 285 and 285b). The rows are not encrypted by the block layer (the link does it).
- **v1 ("MTB1", today's):** kept on the member's side for the heads of today until all are v2. A v1 head is a *shortcut*: it checks no identity. From mt-block v2.33 (plan 06.4) a member refuses it by default (ERROR VERSION, "this member speaks MTB2"); MT_BLOCK_V1=1 keeps it, a test switch, until plan 05's minimum-version deadline passes (then its code goes: plan 08).

## 6. A member's states, in the head
```
CANDIDATE --probe: HELLO_OK matches--> VERIFIED --chosen (join)--> FEEDING --log all out--> CATCHING_UP --backlog 0--> FOLLOWING <--> LEADING
   any state --broken / BYE / ERROR--> GONE         any state --deadline / bound / bad answer / mismatch--> DROPPED --> EXCLUDED(until t)
   FOLLOWING --above WANT, slowest--> RELEASED --> EXCLUDED(60 s)        CANDIDATE --no answer--> (asked again after 2, 4 ... 60 s)
   FEEDING / CATCHING_UP --catch-up deadline--> DROPPED                   VERIFIED --join failed--> CANDIDATE
```
- **FEEDING:**
  - The log goes out in its original messages, as fast as the connection takes them, bounded by I13's 32 MB. Messages wait in the head's log, not in the queue.
  - It gets no live rows until the log is all out; the steps it misses come through the log.
- **CATCHING_UP:** it gets live rows; its backlog falls to 0.
- **LEADING:** the first in order; its answer is the step's. A promotion moves a FOLLOWING member to the front (I7, I15).
- **EXCLUDED:** kept with its reason and its end (I19). It is not counted as alive or as a candidate.
- **Logging:** every transition is an event line (I12).

## 7. The head: the I/O thread, the step loop, the policy
- **The I/O thread** owns every member socket. The sockets are non-blocking and served by one poll loop, which:
  - writes each member's outbound queue as far as the socket takes it, and feeds the log to FEEDING members;
  - reads each member's bytes into its own buffer as they arrive. An answer is whole when its bytes are, with no reliance on the kernel's buffer (review B8);
  - timestamps every answer when it is whole and hashes it (I15);
  - enforces every deadline and bound (I13, I14), and drops a member that misses one, telling the step loop;
  - makes connections without blocking, with a 3 s connect deadline, and runs HELLOs and probes. Probes run in parallel, at most 8 at a time.
  - *Its end (plan 07's round 07.10 A; built 18 Nov in mt-block v2.48, its tests owed: HX1, HX2):* every way out of
    run_head after the I/O thread starts goes through `head_exit(rc)`: the writer's thread stopped, every member told
    goodbye, the loop stopped and joined, then rc. **HD-I1:** no path out of run_head leaves a joinable thread (before,
    a `return 1` there, such as "no member could be joined at the start", left the static Engine's thread joinable and
    the process aborted at its exit). M251's debug switches are gone with it: `mt-block debugrows`, MT_BLOCK_DEBUG_ROWS,
    MT_BLOCK_WRITER_FRESH (its default, off, kept), MT_BLOCK_RS_AUTO (its default kept: with the writer the snapshots
    on). A head that ends on such an error still zeroes nothing of its own copies (privacy-spec 5.2b's named limit).
  - *A decode of the head's own that fails (round 463; open items G.29 (j), D.14; specified 28 Nov 2026 before its code):* the three
    helpers of the head's own computation (dec_embd: rows into a context; dec_tokens: words into the front; rows: a context's output)
    ended the process by `exit(1)` from inside the step, past head_exit: with the I/O thread joinable the static Engine's destructor
    called std::terminate (0xC0000409 on Windows, an abort elsewhere: round 338b's PJ1 saw it), no member was told goodbye and under
    head-serve the engine got no `end`. A llama.cpp decode fails on a card out of memory, a position the recurrent layers refuse, or a
    bug: rare, never a member's doing (a member's own decodes answer false since round 159). Now every head (`mt-block head`,
    head-serve) has a fatal path from its start: such a failure says `HEAD: <what> failed (<code>): the head ends here, exit 1
    (block-layer-spec 7, HD-I2)` on its error stream, under head-serve emits its last event (`end` failed `start` while LOADING; else
    `end` failed `internal` with the open answer's turn, words and positions: HS-I10), flushes every stream (the head's log file
    too) and ends the process with exit 1 at once (std::_Exit: no static destructor runs, so no joinable thread aborts it). Its
    members see its connections end, as a killed head's: each session ends and is zeroed by its member (CH-I70; privacy-spec 5.2b's
    zeroing is the member's). Why not a return through head_exit: the helpers are called from some forty places of the step loop,
    several under the head's lock, so a code through each is a larger change than the fault, and a head that cannot compute owes its
    members no orderly goodbye (a lost connection is a session's end to a member). Outside a head (a member's process, the one-shots)
    the helpers end as before. **HD-I2:** a head's own decode that fails ends the process with exit 1, never an abort, and under
    head-serve its last event is an `end` with a code. *Its test switch:* NEW `MT_BLOCK_TEST_HEAD_DECODE_FAIL=N` (named; never in the
    profile): the head's N-th call of the three helpers after its I/O thread started answers as a failed decode (code -77). *Its tests*
    (NEW tools\mt-block\suite\test_head_fatal.py, a fake member, the mini's head on the CPU): HD1 head-serve, N 40 (inside the
    first answer): `end` failed `internal` its last event, exit 1, the error stream's HEAD line, the member's session ended (its BYTES
    line); HD2 `mt-block head`, the same N: exit 1, its line; HD3 written down: the same two on v2.168, which reads no such switch (they
    end ordinarily; the abort of a real failure is round 338b's PJ1 record, 0xC0000409); the selftest's line `(round 463)`: the switch's
    countdown (the N-th call fails, none before, none after).
    *As built and run (round 463, 28 Nov 2026; tools\mt-block\patches\r463-spec.py, r463-block.py; NEW tools\mt-block\suite\test_head_fatal.py):*
    mt-block v2.169 (llama.cpp-mt-r278b\mt-block-r463.exe, SHA-256 5E428C1A89D33B89F6383B9ED4E8836871FA99AA7B43149C105042C6369FFEE8): its
    selftest's line ok; HD1 and HD2 2 of 2 (results\r460-r479\r463\run1: head-serve's 19 words then `end` failed `internal`, exit 1, the
    HEAD line, the member's session ended; `mt-block head` exit 1), HD3 written down (v2.168 reads no such switch). The switch's audit row
    is tools\mt-block\patches\r463-profile.py's (the manager's). Not verified: the Linux and macOS builds' path (the same std::_Exit).
    *As built (round 689, mt-block v2.191; G.42 (d)):* round 676 checks the head's two contexts after they are made (one that could not be
    made: `HEAD: its front context could not be made ...` or `its heads' (the output's) context ...`, exit 1); round 685 ran the head under
    job caps of 4.4, 4.8, 5.2 and 5.6 GB and found one more path: at 5.2 GB llama.cpp's own check failed while a context was made
    (`ggml.c:1662: GGML_ASSERT(ctx->mem_buffer != NULL) failed`: ggml_init's malloc gave none) and ggml aborted (0xC0000409), as round
    643's card head did. So mt-block sets ggml's abort callback first thing in main: a check inside llama.cpp that fails prints ggml's
    message, then a head takes its fatal path (`HEAD: llama.cpp's own check (<message>) failed (0): the head ends here, exit 1`, head-serve's
    last event) and any other run says `MT-BLOCK: ... failed: this process ends here, exit 1` and ends with exit 1. **HD-I2** so reads:
    a head's own decode or a check inside llama.cpp that fails ends the process with exit 1, never an abort. Its test: round 685's four
    caps again (no abort code at any). Not covered: a failure that is no check (an access through a null pointer inside llama.cpp itself).
- **The step loop:**
  1. It builds the step's messages (I16) and hands them to the I/O thread, which queues them to every LEADING, FOLLOWING and CATCHING_UP member.
  2. It waits for one thing: the lead's whole answer, or the lead's failure.
  3. On a failure, the takeover (I8) goes to the first FOLLOWING member that owes nothing older.
     - If every FOLLOWING member owes older messages, it is an EMERGENCY: the one with the least backlog is waited for, within the 5 s budget (a joiner still catching up: within its catch-up deadline, I8).
     - If no member is FOLLOWING at all, the head waits for a joiner, within the budget, then ends the answer plainly ("END: no member for layers X-Y"). The conversation can resume later (section 9).
     - In the lab only, the head may instead compute the block itself, until a member is FOLLOWING (I18).
  4. Then the word, and the next step.
  5. **An outvoted step: the redo** (I15; the founder's decision, 16 Nov 13:36: "a word shows and is taken back").
     - **Trigger:** two or more members of the used answer's kind agree on an answer to a message, and the answer used
       for it differs (a clear majority). The step s of that message is the outvoted step. Votes come in the order the
       members answer, so the first one seen is the earliest; a later vote naming an earlier step moves s back.
     - **The member that gave the used answer** is dropped and excluded for the conversation (I19), as any outvoted one.
     - **The display:** the words from step s on are taken back: "RETRACT s c n" (step s; the text kept up to character
       c; n characters taken back), so a chat program removes them from the screen; then they are written again.
     - **The state, rebuilt exactly:** the words before step s stand (their answers were not outvoted). Every other
       member is told goodbye and joined again at once as a new session (the join path, section 6: a member's state
       cannot go back past its last call without copies, and the vote may come several steps late). The head clears its
       own front, heads and guesser, and replays steps 0 to s-1 from its own record of the answer (the words of every
       step, kept in memory: the same record as the journal's, section 9) with the replay going out ahead; then step s
       is computed afresh by the members that remain. Every step is sent in its original messages, so the text
       continues bit-identical with the honest members (I2): the final text is the one the honest members alone give.
     - **The journal file** (if any) is cut back to steps 0 to s-1.
     - **Faults and forced joins** given to a test fire once: those already fired do not fire again in the replay.
     - **Limits:** at most 3 redos an answer; a fourth outvote ends the answer as before ("END: ... outvoted"). With the
       writer (MT_BLOCK_WRITER) the redo is not in this draft (the journal with W is refused too, write-correct-spec
       10.6.1): the answer ends as before. With a third outvoted member while a redo replays, the redo starts again
       from the earliest outvoted step.
     - **Failure cases:** a member refuses the new session (full): it is lost, replaced as any lost member (I8); no
       member left: the answer ends plainly (section 9's resume stays possible). An outvote that arrives after the
       answer has ended (the followers' votes on its last steps came late): reported, and the answer stays as written
       (an open item: closing an answer only once its followers voted would delay every answer's end). The local fallback (I18) needs no
       special case: it rebuilds from the log, which the redo truncates.
     - **Invariants:** I2 (the text after the redo is the honest members' text), I15 (the outvoted member never answers
       again in this conversation), I5 (one wait at a time), I3 (the redo's pause is an event, logged with its cost).
     - **Tests:** M5b (the lead answers garbage at step 20 among three of one kind: RETRACT, then the reference's
       text), M5c (the same with a journal: the journal file cut back, and a resume from it gives the same text).
- **The policy:** it runs between steps, in the step loop, from the I/O thread's figures. It is deterministic and logged.
  - WANT is 2 FOLLOWING-or-LEADING members (a lead and a follower), at most MAX (3), **only while the swarm has spare room** (the founder's decision D1, 14 Nov).
    - **The swarm's free places, ROOM:** the sum of the free sessions that the verified candidates reported in the last 120 s, members in use included.
      - A member's HELLO_OK counts its free sessions after this head's own has been taken, so ROOM is what is left for other heads.
      - With a discovery source, every candidate is asked again every 60 s, in use or not. A probe takes no slot (I20).
      - A candidate that does not answer, or a member lost, counts nothing until it answers again. A follower this head released counts its own place back at once.
    - **Taking a follower:** only when ROOM ≥ 2, so that taking it still leaves a place for another head.
    - **Without that room,** WANT is 1: the lead only. A lost lead is replaced cold: a new member is fed the log, and that step is an EMERGENCY within its budget (I8). The pause costs a few seconds, against the half of the network's capacity followers take.
    - **Releasing a follower:** after ROOM has been 0 for 30 s, the swarm is full, and another head may be waiting for a lead. The slowest follower is released (never the lead, never a member given by hand). Its slot goes to whoever needs it.
    - **No oscillation:** the bar to take a follower (2) is above the bar to release one (0). The released follower's own place makes ROOM 1 at most, under the bar, so it is not taken again until others free places. Its release also keeps it out for 60 s (I7).
    - *A flaw found before r190 was built (14 Nov):* the first draft counted only candidates not in use. In a swarm of two, the follower was released after 30 s and taken again after 60 s, over and over.
    - Test switches (the defaults are the rule): MT_BLOCK_REPROBE_S (60) and MT_BLOCK_NOROOM_S (30).
    - **PRESSURE (mt-block r201, from the capacity simulator, round 196):**
      - *Why:* at 100k members ROOM is almost never 0 in a large swarm, so the rule above changed nothing (the same figures as followers always). Followers kept taking places while people waited in queues. Counting refusals instead served 1.43 times as many conversations, at the cost of more cold replacements (short pauses).
      - **A member's refusals:** a member keeps the time of the last join it refused for want of a free session (ERROR NO_ROOM). Its HELLO_OK says how long ago, "refused_s" (-1: never).
      - **The swarm is under pressure** when a verified candidate, in use or not, said within the last 120 s that it refused a join less than 60 s before.
      - **Taking a follower:** only with ROOM ≥ 2 **and** no pressure.
      - **Releasing a follower:** after ROOM 0 **or** pressure has lasted 30 s (the slowest follower, as above).
      - **No oscillation:** pressure lasts 60 s after the last refusal anywhere in the swarm. The released follower's own place ends no refusal by itself, and its 60 s exclusion (I7) holds too.
      - Test switch: MT_BLOCK_PRESSURE_S (60): the window, at the head.
  - A replacement is the fastest VERIFIED candidate not EXCLUDED: measured speed first, then the speed in its HELLO_OK.
  - A spare is joined only under I7's rule.
  - Above WANT, after a timing, the slowest follower is released. This works with every discovery source. From round 348
    (decision 194 (5); chain-spec 22.5, CH-I94): not a follower on its way to lead, one this timing measured 20% faster than
    the lead that may lead, or a spare not yet timed within 16 steps of its join; with only such followers, nobody at that
    timing (one member over WANT for two timings at most).
  - Promotion: 20% faster, twice, on the same steps, by a member whose answers matched (I15).
  - **The asking device's own room** (plan 07's 07.15 (b) and (c); decision 101; open items B.16, B.18; mt-block v2.58):
    - (b) Before its load the head counts what it would read on this device's CPU each word (every tensor of its layers
      on the CPU: with its layers on the card the experts, else all; the token embedding; the MTP layer's when MTP is
      asked; the member's layers kept on the CPU are never read: not counted), plus its contexts there as llama.cpp's own
      dry run reckons them (round 911, below; 256 MB with its layers on the card and 1 GB without, the named figures before it,
      kept only when the dry run fails), plus the writer's file if one is asked, plus a
      keep of 3 GB (the plan's; MT_BLOCK_HEAD_RAM_KEEP_GB, a lab switch, named; the lab scripts keep their own guards: the
      guide's 6 GB for a run's share). Short: the writer is left out first (MTP 3 instead, unless MTP was asked; one
      line); still short: refused at the start, `HEAD cannot start: not enough memory: <need> GB needed, <free> free`,
      exit 1 (before its I/O thread: no thread to join). **HR-I1:** no start that pages. The free memory: Windows'
      available memory (the standby pages counted: a conservative double count when the model's pages are cached);
      MT_BLOCK_TEST_FREE_MB=<MB> a test switch (named) gives it.
    - **The head's contexts reckoned (round 911; decision 278, the manager's (A) after round 889's read; specified before its
      code):** (1) **Why.** Round 889: at NGL 0 the head's contexts hold about 2,080 MB once a full batch runs (its recurrent
      states 502.5, its caches 88, three compute buffers 1,489, its outputs 3), against the 1 GB (b) named; the compute buffers,
      each reserved by llama.cpp for its largest batch (512 rows), are touched whole by the first full batch (a decoy's prompt
      in round 889's frame; any batch of his of as many rows, as his decoders ask every row's output). A figure below the need
      lets a device page (HR-I1) for every member; one above it refuses starts that fit. (2) **The rule.** After 8c's decision
      (its NGL) and before its load, the head reckons its contexts by llama.cpp's dry run, as 8r's own run does (own_card_dry):
      the model loaded with no_alloc (its metadata only: no weight read, nothing allocated) with the parameters its load will
      use (its NGL, MTP when asked, the experts' and the member's CPU patterns, MT_BLOCK_CPU_ONLY's device list, the extra
      buffers off with shared weights), then its contexts made on it as run_head makes them: the front (its rows out, 1 + D
      sequences with D >= 2), the heads' (the output), the tail's when chain-spec 20.2's tail is set, the own run's one under
      MT_BLOCK_TEST_OWN_ONE=1, the MTP context when MTP is asked (with a writer asked and MTP not, made too and kept apart
      for (b)'s left-out writer, MTP 3 instead; its failure there keeps that path's named figure); each at its part from its creation when a layout is on, and (round 913, (18)) whenever the head loads only its layers; at
      max(2,048, C) positions a sequence, n_batch and n_ubatch 512, the recurrent states run_head will set (MT_BLOCK_RS, at
      least MTP's + 1, or the writer's + 1). Its contexts' figure C_h: the sum over those contexts of llama.cpp's memory
      breakdown's context and compute bytes on this device's memory (the CPU's buffer types and the card's pinned host
      buffers), whole MB. Y = the tensors (b) counts + C_h. llama.cpp's info lines are silenced during it (its errors kept).
      (3) **A decoy's parked copy.** 8q HS3.3e1 (6)'s more_mb takes, in place of the named 1,024 / 256, P_d: the copy's
      contexts (the front, the heads', the tail's, the MTP context: as HPARK copies them) made in the same dry run with one
      sequence and one recurrent state each (n_rs_seq 0 since round 911b, (11); round 911's 1 made two), at the same lengths, their context bytes summed (one sequence's caches at the full
      length and one recurrent state: what llama.cpp's state copy of a full sequence holds; wherever the contexts live, the
      copy is in this device's memory). (4) **Failure cases.** The model's dry load returns nothing, a context's dry creation
      returns nothing, a breakdown names no buffer, or the model goes to an RPC device (MT_BLOCK_RPC, the lab's: not
      reckoned): the named figures kept (1,024 / 256 for C_h and P_d), one line in the
      head's log: "HEAD room: its contexts named at <N> MB: llama.cpp's dry run <why> (block-layer-spec 7, round 911)"; the
      start goes on (decision 96: a figure, not a gate of its own). No card device is no failure here (C_h needs none). The
      dry run's time (whole ms) is in the line that gives the figure: "HEAD room: its contexts <C_h> MB by llama.cpp's dry run
      (<n> contexts, <ms> ms); a decoy's parked copy <P_d> MB". (5) **Invariants.** HR-I2: Y counts every buffer llama.cpp
      reserves for the head's contexts on this device's memory (none named while the dry run reads). HR-I3: the dry run reads
      no weight and allocates no buffer (no_alloc; its model and contexts freed before the load). HR-I4 (the program session's
      requirement, through the manager): the `card` event, with this Y, is written before HR-I1's check, so a head that HR-I1
      then refuses has already told the engine its real need (`card`, then `end` failed `start`); HS25c checks it. HR-I1 and
      HS-I20 (one `card`, before the load) unchanged. (6) **What moves for the program.** The card event's Y (ram_mb, HG-R1) and the start's
      need (HR-I1) by C_h - 1,024 at NGL 0 and C_h - 256 with the card; more_mb (HS-O3) by P_d - 1,024 / P_d - 256; no field,
      event, name or order changes; the program reads the same fields. (7) **Named, not counted.** llama.cpp's output buffers
      (about 1 MB a context at their reserve; their growth for a batch's every row is named in round 889's read as private
      allocations committed and never resident; counted since round 911b, (10), whose read found them resident whole and those
      allocations other buffers); the member's layers a head loads with its file and never reads (b) counts
      none of them: read in round 889, the lab's whole-file frame, its model resident whole; decision 279: round 913 mends
      the load, not this figure: the head loads no tensor outside its part; done in round 913, (15)-(24)); a compute buffer llama.cpp reserves again at a later batch (round 889: 503 replaced by 497 and 489) differs
      from the dry run's by its graph (the measure reads by how much). (8) **The selftest.** Its round 911 line: hr_ctx_mb
      (pure) sums a breakdown's host context and compute bytes and leaves out the model's and the card's (a CPU buffer of 1 +
      2 MiB, a pinned one of 3, a card one of 5 and a model one of 7: 6 MB), the named fallbacks (1,024 at NGL 0, 256 with
      the card) and more_mb with a reckoned copy (213.6 MB: 214 + 16 + 32 = 262 at a context and a width of 2,048). (9) **The measure (decision 278).** On the CPU, with each of the lab's two models (the suites'
      r260-35b-mini-k16-mtp.gguf, and the network's Qwen3.6-35B-A3B-UD-Q4_K_XL-MTP.gguf with the head's layers, behind the
      memory gate): C_h against the head's resident pages after a full batch of his own (MT_BLOCK_HEAD_WARM=512: 512 rows
      through its layers and its heads) and, with the mini, after a decoy's prompt (round 889's frame); P_d against the copy
      the head's log names. The figure holds when the contexts' resident pages after the full batch are within C_h and C_h
      exceeds them by at most 10 %. Its cases: HS25 and the new HS25c (HR-I4: NGL 0 and MT_BLOCK_TEST_FREE_MB=1000: one
      `card` whose ram_mb is above the dry run's C_h, then `end` failed `start`, no `ready`, the refusal line, exit 1); SX41e
      (more_mb = the line's copy + the rows + 32, or the named figure's when the line says named); the neighbours SX41a, SX46a.
      **Round 911b (decision 281 (3); specified before its code):** (10) **The output buffers.** C_h adds each context's output
      buffer at the rows its batches ask for, by llama.cpp's own rule (llama_context::output_reserve in the copy's
      src\llama.cpp\src\llama-context.cpp, read there on 3 Dec): n_outputs_max = max(the outputs a batch asks, n_seq_max); floats
      of 4 bytes: n_vocab x it for the logits when the context has them (it gives no embeddings, or its reserve graph ends in the
      logits: graph_has_logits, set by the reserve at its creation and again at a later reserve), n_embd_out x it for its rows
      when it gives embeddings, the nextn rows n_embd_out x it when masked or x n_batch when not; grown at a batch that asks more,
      never shrunk; host memory (the CPU's buffer type, or the output device's host type: pinned), so on the CPU and with the head
      on the card alike; llama.cpp's breakdown leaves it out. The head's decoders (dec_tokens, dec_embd) ask every row's output and
      its batches go up to n_batch (512) rows (the warm-up's, his prompt's, a decoy's prompt's), so each context counts at 512 rows:
      the front its rows, and the logits too when it is made with no part (no layout: its reserve graph is the whole model's, and
      setting its part [0, split) after its creation makes no new reserve); the heads' the logits, and with MTP the nextn rows at
      n_batch (llama_set_embeddings_nextn(heads, true, false): unmasked); the tail's its rows (its part ends in rows); the own run's
      one context the logits; the MTP context the logits and its masked nextn rows at the one output a feed asks (mtp_feed and
      MtpSource ask the last row of each). At the lab's vocabulary (248,320) and width (2,048) with no layout: the front 489.0 MB,
      the heads' 485.0 (489.0 with MTP), the MTP context's 0.96: 974 MB without MTP, 979 with it; with a layout the front's is 4.0
      (since round 913, (18), a head with members makes its front at its part whether or not a layout is on: 4.0, so 489 MB without
      MTP and 494 with it; only the own run's front is made with no part).
      Round 911's read so explained: the 489.0 and 485.0 MB allocations resident from ready on (made by the warm-up's 512 rows) are
      the front's and the heads' output buffers (the front's holding room for logits it never computes); the 464.4 MB allocations
      committed and never resident are not output buffers (named, not counted: no page of them is resident). (11) **The parked copy
      as held.** llama_state_seq_get_data writes one recurrent state of a sequence (llama_memory_recurrent::state_write: one cell,
      the current one, in whichever rollback plane it lives), whatever n_rs_seq is; n_rs_seq counts the states kept besides the
      current one. P_d's measuring contexts take n_rs_seq 0 (llama.cpp's default: one state); round 911's 1 counted two (332
      against 206 MB on the mini at NGL 0). Only the dry run's measuring contexts change; the head's contexts, HPARK's copy and
      every answer stay as they are. (12) **The 35B's 348 MB (round 911), explained.** The lab's settings file beside the network's
      35B file (models\Qwen3.6-35B-A3B-UD-Q4_K_XL-MTP.gguf.mt, the chat scripts': LLAMA_MT_OUTPUTS_MAX=64 among its eight lines) is
      read by llama.cpp-mt-r278b's llama.dll at every load; LLAMA_MT_OUTPUTS_MAX makes llama.cpp reserve each context's compute
      buffer for 64 outputs (mt_reserve_outputs) where the mini, which has no settings file, reserves for 512: the logits' part of a
      compute buffer is 64 x 248,320 x 4 bytes (60.6 MiB) in place of 485 MiB, so 71.02 MiB a context against 503.02; the rest is
      the same (KV 40, RS 62.81 a state). Read by experiments\r911b-dryprobe.cpp (round 911b's lab read, no weight read): the
      35B's dry run with LLAMA_MT_OUTPUTS_MAX=512 gives the mini's 503.02. The release's llama.dll reads a settings file only under
      LLAMA_MT_SETTINGS_FILE=1 (round 798's switch, in the copy's tree, so round 913's dll too), which mt-block never sets: on a
      member's device the reserve is at 512 and the dry run is the need. Named, the lab's only: on r278b with that file, a context's
      compute buffer grows past its reserve at a batch that asks more than 64 outputs (the heads' at a full batch, to about 489 MB),
      which a dry run at the load's own parameters does not count; and such a head takes the file's other lines too
      (LLAMA_MT_THREADS=4 among them). (13) **The selftest.** Its round 911b line: hr_out_mb (pure) at a vocabulary of 248,320 and
      a width of 2,048, 512 rows: the front with no part 489.0, the heads' 485.0, their nextn rows with MTP 4.0 (n_batch), the MTP
      context's one row 0.955, the front at its part or the tail 4.0, n_seq_max above the rows taken (4 sequences, 1 row: 3.79);
      more_mb with the copy at one state (205.625: 206 + 16 + 32 = 254). The line: "HEAD room: its contexts <C_h> MB by
      llama.cpp's dry run (<n> contexts, <ms> ms); a decoy's parked copy <P_d> MB; their output buffers <O> MB of it by llama.cpp's
      rule at 512 rows (block-layer-spec 7, rounds 911 and 911b)" (C_h counts O). (14) **The measure.** (9)'s frames and reading
      (experiments\r911b-measure.py), an allocation named by a context's buffer only when its committed size is that buffer's size
      within the heap's page (-0.01 to +0.015 MB; round 911's 1 % named heap blocks near 1 MB as output buffers and one of 7.58 MB as
      a cache), the buffers being the error log's lines and (10)'s output buffers, which have no line once grown; judged where
      llama.cpp's buffers are held whole: the decoy run at its D_DONE (HPARK's swaps zero every compute and output buffer in place,
      llama_mt_zero_scratch, so each is written whole; round 911 read its 3,074 MB there). The plain run at ready is read, not
      judged: the MTP context is made after ready, and a compute buffer is touched only as far as its graph reaches until a wipe.
      P_d against the decoy's HPARK copies its log names (each at most P_d: they hold the places used, P_d the full length).
      **Round 913 (decision 279; specified before its code):** (15) **Why.** Under decision 200's load without mmap a head loaded every
      tensor its file holds: LLAMA_MT_PART_LAYERS (round 142) marks the tensors outside a part optional but loads them when present, so
      the members' layers were read and held though never computed (round 889's frame: 3,742 MB of model buffers against the head's
      part of 2,759 on the mini, its layers 25-39 being 983 MB; the network's 35B file would put about 22.2 GB in a head's RAM where its
      part is about 14.5). (b)'s rule (count only the layers read) becomes true by the load, not by the figure (decision 279 (2)).
      (16) **The call** (the copy of llama.cpp, decision 118; tools\mt-block\patches\r913-llama.py, in llama-ext.h):
      `llama_mt_layers_for_next_model(ranges, n)`: the next model loaded on the calling thread loads only the layers in its n pairs
      [lo, hi) (the file's "blk.<il>." numbers; the MTP layers at il >= n_layer); no tensor of another layer is created, read or
      allocated, whatever the file holds; the tensors of no layer (the token embedding, the output norm and matrix) load as before. The
      set is taken whole at the start of llama_model_load_from_file_impl, before any of its returns, used by that load only and
      cleared, whatever its outcome; n 0 clears a setting not yet used; refused (false, nothing set): ranges NULL with n above 0, n
      below 0 or above 64, a lo below 0, a hi not above its lo. The loader counts a tensor so left out as TENSOR_SKIP counts one (the
      tensor count's check holds) and writes one line for all of them: "done_getting_tensors: MT round 913: only the layers <spans>
      asked (llama_mt_layers_for_next_model): <n> tensors of <k> other layers (<a>-<b>) not loaded, <x> MiB". The model keeps the
      set; `llama_mt_model_layer_loaded(model, il)`: 1 a layer the set did not leave out (loaded as the file and load_mtp give it), 0
      one it left out, -1 il outside [0, the file's block count). No environment variable (decision 279 (2)) and no field of
      llama_model_params (an older mt-block passes the old structure).
      (17) **The head's set.** head_keeps (pure): a head with members asks (not the own run "-": its model held whole, decision 142;
      not under MT_BLOCK_LOCAL other than 0: the lab's takeover computes the members' layers from this file); the own run and the
      takeover load as before. head_keep_ranges (pure): [0, split); the tail's [a, last + 1) when chain-spec 20.2's tail is set; the
      MTP layers [last + 1, block_count) when MTP is asked (MT_BLOCK_MTP above 0 when the load runs, "MTP 3 instead" included; the
      dry run's when it makes the MTP context); adjacent pairs joined; none when the file's split, last layer or block count do not
      read. The same set as (b)'s count (head_ram_need_mb's): what the head reads is what it loads. With a layout (chain-spec 20.3)
      the same call (its part file holds no member layer; LLAMA_MT_PART_LAYERS stays as it was).
      (18) **Its contexts at their parts from their creation.** A context's reserve builds its part's graph only when the part is set
      at its creation (llama_mt_part_for_next_context); one made whole and set after reserves the whole model's graph, over layers not
      loaded. So a head that asks (17) makes its front at part 1 [0, split) and its heads' at part 3 from their creation, as a
      layout's head did (the tail at part 4 and the MTP context as before), and head_dry makes its measuring contexts (and P_d's copy
      contexts) the same way. What follows: the front reserves its part's compute (70.08 MB on the mini at 512 rows, against 503.02
      whole) and its output buffer holds its rows only (4.0 MB at 512 rows: (10)'s logits room it never computed is gone); the heads'
      compute 493.00 against 503.02. C_h falls by about 928 MB at the lab's vocabulary and width, with and without MTP; with the head
      on the card the front's output buffer (host memory) falls by 485. No answer changes: a step's graphs are the same (the part was
      set before any decode); only the reserve's sizes move.
      (19) **Failure cases.** The call refused or the file's counts unread: "HEAD: the layers it loads cannot be set (<path>: its block
      count <n>, its last layer <l>): refused at the start (block-layer-spec 7 (b), round 913)", exit 1, before the load. After the
      load the head reads llama.cpp's layers back (llama_mt_model_layer_loaded over the block count): one not as the set says, "HEAD:
      llama.cpp's layers are not the ones asked (layer <il>: <f>): refused at the start (block-layer-spec 7 (b), round 913, HR-I5)",
      exit 1; else one line, "HEAD load: its layers only: <spans> loaded; <spans> not (none read, none allocated) (block-layer-spec 7
      (b), round 913)". A context whose part reaches a layer not loaded is not made: its constructor throws, llama_init_from_model
      returns NULL with llama.cpp's error line "MT round 913: this context's layers <a>-<b> reach layer <il>, which its model did not
      load (llama_mt_layers_for_next_model): not made", and the head ends by HD-I2's line (its front or heads' context could not be
      made), exit 1; llama_mt_set_part and llama_mt_set_part_range refuse such a part (false: "set_part refused", exit 1). A load that
      never reaches llama.cpp (MT_BLOCK_RPC with MT_BLOCK_CPU_ONLY) leaves nothing set: the head clears the set after its load, and
      head_dry after its dry load (a refused call there is a dry run's failure, (4): the named figures). The writer's file (the lab's
      MT_BLOCK_WRITER) loads later and whole.
      (20) **Invariants.** HR-I5: a head that asks (17) holds no tensor of a layer outside its set (none created, read or allocated),
      and the layers llama.cpp reports are its set, or the start ends. HR-I6: no context of such a head reaches a layer outside its
      set: its creation fails loudly, never a reserve or a graph over a weight not loaded; llama_mt_set_part* refuse such a part.
      HR-I7 (decision 279 (4)): a load without the call (a member, the own run, MT_BLOCK_LOCAL, an older mt-block on round 913's
      llama.dll) creates and loads every tensor as before: a member case on the new dll gives the old dll's lines.
      (21) **What moves for the program.** The card event's ram_mb and HR-I1's need by C_h's fall ((18): about -928 MB at NGL 0, with
      and without MTP; with the card, -485 MB of host output buffer); more_mb unchanged (P_d's states are the same); no field, event,
      name or order changes. The head's process holds its part only (the mini 2,759 MB with MTP against 3,742; the network's 35B
      about 14.5 GB with MTP against about 22.2), which (b) already counted. The release ships one llama.dll for both of mt-block's
      roles (decision 279 (4)): mt-block v2.225 imports the call and needs it; the release lane moves its CPU set to round 913's tree
      after its commit.
      (22) **The selftest.** Its round 913 line: head_keep_ranges at a split of 25 of 40 with one MTP layer ({0, 25, 40, 41} with MTP,
      {0, 25} without; a tail from 38: {0, 25, 38, 41} and {0, 25, 38, 40}; empty when unread), head_keeps (the own run and
      MT_BLOCK_LOCAL=1 do not ask), the line's words ("0-24, 40"; left out "25-39").
      (23) **The measure (decision 279 (3)).** On the CPU with both models, each run behind the memory gate: the head's resident model
      bytes (the allocations whose committed size is a "model buffer size" line's within the heap's page, -0.01 to +0.015 MB, as (14);
      their resident pages at ready) equal its tensor part (the file's tensor sizes of its set and of the tensors of no layer, summed
      from the file) within 1 MB, and the loader's line's MiB equal the file's tensors of the layers left out within 0.01 MiB: the mini
      with MTP (MT_BLOCK_MTP=2) and without; the 35B without MTP and with MT_BLOCK_HEAD_WARM=0 (its part about 13.4 GB, so the drive
      rule's 6 GB stay free on the lab's PC; with MTP and a full warm-up its contexts would leave under 6 GB there: not run). Then
      (14)'s rule again on the mini (the decoy run at D_DONE, MTP 2): the contexts' resident pages at most C_h and C_h at most 10 %
      above them, with C_h's new figure, the front's output buffer at its part (4.0 MB) among (10)'s. Its cases: HS25d (NEW: the
      head's lines, a turn, exit 0), HS25c (the output figure at the head's parts: 489 MB at this vocabulary and width), HS25, SX41e,
      SX41a and SX46a (no answer changes); the member check (HR-I7): mt-block v2.224 (round 911b's binary, which never asks) on round
      913's llama.dll, SX46a and SX41a as on r278b's, and the load lines of its head and members (the buffers' sizes, the tensors'
      count) equal r278b's.
      (24) **The dll (a lab arrangement).** Round 913's llama.dll, ggml.dll and ggml-base.dll are built from a copy of the copy's tree
      (src\llama.cpp with its work tree: rounds 278c and 798 since r278b's dll) with r913-llama.py, in llama.cpp-mt-r913
      (build-mt's configuration; never a live folder); mt-block-r913.exe links against them there. The folder takes copies of r278b's
      CPU backends and runtime files, so the lab's runs on it compute with the same CPU code as on r278b. On that dll the lab's 35B
      settings file is read only under LLAMA_MT_SETTINGS_FILE=1 (round 798), which mt-block never sets: the 35B reserves at 512
      outputs there, as on a member's device.
      **Round 913b (specified before its code):** (25) **Why the heads' compute grew.** Round 913's measure read the heads' compute
      buffer at 497.01 MB where its reserve at creation, and the dry run, gave 493.00. Read in the code: run_head calls
      llama_set_embeddings_nextn(heads, true, false) once it has made the MTP context; the setter marks the context's reserve as needed
      (sched_need_reserve) and the next decode reserves again (sched_reserve), now with the nextn rows of every row: the part-3 graph
      keeps every row before the output norm (qwen35moe's mt_crop_before false) and adds out_ids' GET_ROWS after it, n_ubatch x n_embd x
      4 bytes (4.00 MiB at 512 x 2,048). The MTP context, made without its flags, reserves 497.02 at creation and 489.00 after its setter
      (true, true). Without MTP there is no setter and no growth (round 913's run without MTP: 493.00 throughout). The dry run read the
      reserve at creation and missed the 4 MB: a figure under the need, a fault however small (the drive rule). llama.cpp's compute
      figure (backend_buf_exp_size, which llama_get_memory_breakdown reads) is set only by sched_reserve, which no public call reaches in a
      dry run (llama_graph_reserve does not set it; a decode needs the weights): a dry run sees the graph the decodes build only if the
      context is made with it.
      (26) **The call** (the copy of llama.cpp, decision 118; tools\mt-block\patches\r913b-llama.py on round 913's patch; in llama-ext.h):
      `llama_mt_nextn_for_next_context(nextn)`: the next context made on the calling thread takes llama_set_embeddings_nextn's flags
      from its creation: 1 the nextn rows of every row (true, false), 2 of the rows whose output is asked (true, true); any other value
      clears a setting not yet used. Taken whole at the start of the context's constructor (whatever its outcome) and cleared;
      llama_init_from_model's checks that return before the constructor leave it set, so its caller clears it after each make. The
      constructor's reserve is then the graph its decodes build, its output buffer sized with the nextn rows from its first reserve;
      llama.cpp writes one info line, "llama_context: MT round 913b: nextn rows from the creation (every row|masked)". No environment
      variable and no field of llama_context_params (an older mt-block passes the old structure). A context made without the call is
      made as before (a member, the own run without MTP, an older mt-block on round 913b's llama.dll: decision 279 (4)'s rule).
      (27) **The head.** With MTP asked when its heads' context is made (MT_BLOCK_MTP above 0: "MTP 3 instead" and MTP auto's 7 are set
      before it) and an MTP layer in the model (heads_nextn, pure), run_head makes its heads' context with the call (1) and its MTP
      context with the call (2); its two llama_set_embeddings_nextn calls stay, with the flags each context already holds, so no reserve
      follows. Should MTP not be run after all (MT_BLOCK_MTP not above 0 where the MTP context would be made), the heads' flags go back
      off (llama_set_embeddings_nextn(heads, false, false): the smaller graph, a reserve that shrinks). The own run makes its heads and MTP
      context the same way (the same code). No answer changes: the graphs of a step are the ones round 913's head built after its setter,
      from its first step on; the warm-up (random rows, every sequence cleared after) runs on them from the start.
      (28) **The dry run.** head_dry makes its heads' context with the call (1) when MTP is asked and the model has the layer, and its
      MTP context with the call (2), as run_head makes them; with the MTP context counted apart (mtp_apart: "MTP 3 instead" possible), a
      second heads' context made with the call and its difference from the first counted with the MTP context (host_mtp_mb,
      card_mtp_mb; that context not made: the figure with MTP is the named one, (4)). own_card_dry (8r) makes the own run's heads and
      MTP context the same way. C_h with MTP then holds the heads' compute at their nextn graph (the mini's 493.00 to 497.00 MiB) and the
      MTP context's at its masked graph (497.02 to 489.00): about 4 MB under round 913's 2,145 (2,141 predicted), and every context's
      figure is its reserve as it is held. Without MTP nothing changes.
      (29) **A test hook (named as one).** For the lab's measure only: ggml-base's `ggml_backend_sched_mt_buffers` (beside round 278b's
      ggml_backend_sched_mt_* calls) lists a scheduler's compute buffers chunk by chunk; llama.cpp's `llama_mt_context_buffers` lists a
      context's buffers: each compute chunk of each of its schedulers, its memory's buffers (llama_memory_i::mt_buffers, a virtual that
      lists nothing unless overridden: the KV cache, the recurrent memory, the hybrid, the iSWA cache and the hybrid iSWA override it) and
      its output buffer, each with its role, its buffer's name, base and size, and whether its memory was listed whole (the listed
      buffers summing to its memory_breakdown; a kind that lists none of its own is named so, never guessed). Read only; neither is in a
      public header (llama declares the first, mt-block the second); nothing calls them but mt-block under MT_BLOCK_TEST_BUFS=1.
      (30) **MT_BLOCK_TEST_BUFS=1** (a test switch, read once; never in a profile: release-profile-spec C5; its T row comes with the
      profile's move to round 913b's dlls): the head's log (stderr) only, never an event or the program, gets from its dry run each
      context's compute and state bytes by buffer type (llama.cpp's breakdown) and its output bytes by (10)'s rule ("HEAD buffers
      (MT_BLOCK_TEST_BUFS, a test hook; block-layer-spec 7 (b), round 913b): the dry run: <context>; compute <type> <bytes>; state <type>
      <bytes>; output <bytes> (llama.cpp's rule)"), and from its contexts (the front, the heads, the tail, the own run's one context,
      the MTP context) at ready, when its contexts are made, at each answer's end and at a decoy's end, a line a buffer ("HEAD buffers
      (...): at <point>: <context> <compute|state|output> <buffer name> 0x<base> <bytes>") and a line a context ("...: at <point>:
      <context>: <n> buffers; its memory listed whole: yes|NO"). Off, nothing is read or written; on, the same contexts, events, answers
      and lines, the listing's apart (HR-I9).
      (31) **The measure by owner** (experiments\r913b-measure.py; round 913's naming by size replaced for the contexts). Each snapshot
      (VirtualQueryEx and QueryWorkingSet, as (14)) takes the listing the head wrote last before it (its log's size at the snapshot); an
      allocation is a context's only through a listed buffer whose range [base, base + size) lies in it; a buffer's resident bytes are
      its resident pages' overlap with that range (never above its size). Rule (14) by owner, at the decoy run's D_DONE (the mini, MTP 2):
      the listed buffers' resident bytes at most C_h and C_h at most 10 % above them, C_h taken unrounded from the dry run's lines (the
      HEAD room line's figure within 0.5 MB of it); and the dry run's figures equal what the contexts hold: each context's compute and
      state bytes by buffer name equal to the dry run's, its output buffer's bytes equal to (10)'s rule (the measure's head warms at 512
      rows, MT_BLOCK_HEAD_WARM=512, so its outputs hold the rule's rows from ready; with a smaller warm an output buffer stays under the
      rule's bytes until a batch asks 512 outputs, never above them); every memory listed whole. The model buffers keep (23)'s reading
      (one allocation each, of gigabytes).
      (32) **llama_model_size** returns the loader's bytes of the whole file (pimpl->n_bytes = ml.n_bytes, counted before any tensor is
      made), not the loaded part's: with round 913's set the model holds less than it says (round 913's P7: 3,742.03 MiB on the mini and
      22,170.47 on the 35B, against parts of 2,668.81 and 13,682.56). Only the copy's llama-server calls it
      (src\mt-current\server-context.cpp); mt-block and the program never do. It is not the head's memory: that is its model buffers
      ((23)).
      (33) **Invariants, cases, the dll.** HR-I8: with MTP, each of the head's contexts is reserved once, at its creation, at the graph
      its decodes build (llama.cpp's "reserving" lines: one a context made), and the dry run's figure of each context is its buffers'
      bytes. HR-I9: MT_BLOCK_TEST_BUFS changes no context, event, answer or line but the listing's own. Its cases: the probe
      (experiments\r913b-probe.cpp: Q1-Q6 dry on both models, Q7 the hook with the mini's weights), HS25e (NEW: with MTP, the switch off
      and on: the same events and answers, the same lines but the listing's, each context reserved once, every memory listed whole),
      HS25, HS25c, HS25d, SX41e, SX41a and SX46a (round 913's events word for word, on mt-block v2.226 and on v2.225 in round 913b's
      folder), the member check (a member's load lines and answers on round 913b's dll equal round 913's), the measure (31) on the mini
      with MTP 2 (the decoy run and the plain run) and without; on the 35B its dry figures against its contexts at ready (no MTP, warm 0,
      as round 913's) and with MTP at a turn where the drive rule allows. Round 913b's llama.dll, ggml.dll and ggml-base.dll are built in
      llama.cpp-mt-r913b from a copy of the copy's tree with round 913's patch (the copy then equal to llama.cpp-mt-r913\src)
      and round 913b's (experiments\r913b-build.ps1), with r278b's backends and runtime copied as round 913's folder (a lab
      arrangement); mt-block-r913b.exe (v2.226) links against them there and needs them (it imports llama_mt_nextn_for_next_context and
      the hook). What moves for the program: with MTP, C_h and ram_mb fall by about 4 MB (the MTP context's 8 less, the heads' 4 more),
      and the figure is the need; without MTP nothing.
      **Round 915 (specified before its code; decision 278 (3)):** (34) **Why.** 8c's need of a head on the card (head_card_need_mb)
      is the file's tensors it would put there plus 700 MB named for its contexts. Read in the code and the logs, both parts miss: (a)
      the file's part counts tensors the load never puts on the card: the token table (llama.cpp keeps the input layer on the CPU:
      515.31 MiB at the lab's vocabulary), the MTP layer's when MTP is not asked (round 913's set does not load it), and with a split
      other than 25 and no tail every member layer (its pattern knows 25 only; round 913's set loads the head's own); (b) the 700 MB
      stand where the contexts hold more: two of the mini's at their parts hold about 291 MiB of state each and 70 and 493 MiB of
      compute (round 913b's dry lines at NGL 0), and round 846 found the own run's process at 3,913 MB on the card where 8c said
      3,219. A figure under the need lets a head fill its card (decision 278 (5)).
      (35) **The need.** A head that would put its layers on the card (NGL above 0, the register open; the own run with every tensor
      on the card keeps 8r's D + M) asks N = D_m + D_x + M, all from llama.cpp's dry run of its load and contexts at the NGL it asks
      (head_dry, (2)-(4): no weight read, nothing allocated; its layers only, round 913's set; the experts' and the members' overrides as
      its load's): D_m its model's buffers on the card, counted once (the breakdown's model bytes on a card device's own buffer types,
      not its host type), D_x its contexts' state and compute there (hr_card_mb, as (2) reads them: the front, the heads, the tail,
      the own run's one context; the MTP context's when MTP is asked; and the own run's block context, which run_head makes at its
      first step (make_ctx(model, true), no part at its creation) and C_h never counted: its card bytes counted apart, card_local_mb),
      M = 8r's OWN_EXP_MARGIN_MB, 512 MB named (8r (5): the process's own CUDA runtime, BLAS workspace, pool and graphs beside the dry
      run's buffers; 154 MB measured on this card in round 846). The output buffers are host memory (the card's pinned host type) and
      stay in C_h, never in N; (2)'s copy contexts (P_d's) are freed in the dry run and never made in the run: not in N. **The
      fallback:** the dry run fails (its reason), finds nothing of the head on the card (D_m + D_x = 0: no card device in this process,
      CUDA_VISIBLE_DEVICES hiding it), or is not run (MT_BLOCK_RPC): head_card_need_mb's figure, the file's tensors and 700 MB named,
      as before round 915. head_card_need_of (pure) chooses.
      (36) **The order.** 8c's room is read first (before anything of this process is on the card, as 8r reads its own before its dry
      run), then the dry run at the NGL asked, then 8c's decision (the register's entry with N, the room rule). When the decision keeps
      the NGL, HR's C_h, P_d, ram_mb and more_mb come from that same dry run (one dry run, not two); when it takes NGL 0 (the room or a
      full register) the dry run runs again at 0 for C_h, as round 911 ran it; a head at NGL 0 given, MT_BLOCK_CPU_ONLY or no register
      runs one dry run at its NGL, as before. keep_on, keep_last, keep_n and mtp_asked are read before 8c's decision (they were read
      after it; nothing between reads or changes them). The register's waiting entry is taken after the dry run (about 0.4 to 1.1 s on
      the mini), where it was taken before round 911's dry run.
      (37) **Its lines.** The CARD lines keep their words up to the room and say where N comes from: "CARD: the head takes about <N> MB
      of the card <luid> (room <R> MB): <source> (block-layer-spec 8c, 7 (b) round 915)"; "CARD: the head needs about <N> MB of the
      card, <R> MB is room (its use, the register, the reserve, the margin): its layers on the CPU (MT_BLOCK_HEAD_NGL 0 by itself:
      block-layer-spec 8c); its need: <source> (7 (b), round 915)"; the full register's line as before. <source>: "llama.cpp's dry run
      <D> MB (its model <D_m> MB, its <n> contexts <D_x> MB) and 512 MB for the process's own runtime", or "the file's tensors and 700
      MB named for its contexts (llama.cpp's dry run <reason>|found nothing of it on the card)", or "8r's figure (its OWN card line)".
      Whole MB; card_mb is N rounded, as before. No new switch: MT_BLOCK_TEST_BUFS's dry lines (round 913b's (30)) already carry each
      context's card bytes ("(not host)").
      (38) **What moves for the program.** The card event's card_mb (HG-R1) is N: the mini's head-serve head (the card case, round
      911b's) about 3,080 MB without MTP and 3,620 with MT_BLOCK_MTP=2, where 8c said 2,677 for both; the own run with its experts on the
      CPU (test_own_card's EC2) about 4,276 where 8c said 3,219. A head whose N no longer fits its card's room takes NGL 0 by itself
      where the old figure let it on (its layers on the CPU: slower, never filling the card): only where the old figure was under the
      need. ram_mb and more_mb do not move (the same dry run at the same NGL); no field, event, name or order changes. The own run with
      every tensor on the card (8r) does not move.
      (39) **Named gaps.** (a) A head at NGL 0 still holds compute buffers on the card through llama.cpp's op offload (8c's named gap);
      card_mb is 0 there, as before. (b) The writer's path (MT_BLOCK_WRITER, the lab's: decision 105) dries its load with the MTP layer
      for "MTP 3 instead" and its MTP context counted apart: N counts that layer's weights on the card but not the MTP context's bytes
      there when MTP is not asked. (c) M is 8r's 512, measured on this card only (154 MB in round 846; this round's measure reads the
      head-serve head's own); another card's runtime, and the release's CUDA 12.9 set, are not measured. (d) The own run's C_h (round
      911) left out its block context's host bytes (its host compute, its state at NGL 0, its output buffer): its RAM need (HR-I1) was
      under by about 600 MB at NGL 0 on the mini (three whole-graph contexts of about 600 MB each in round 846's log, two counted).
      *Round 964 (mt-block v2.235; built, not run):* the dry run's block context (made as run_head's step makes it: embeddings, one
      sequence, no part at its creation) adds its breakdown's host rows to C_h, and its output buffer by round 911b's rule for a
      context made with no part (the front's own rule with one sequence: the whole model's reserve graph, its embeddings at 512
      rows); its card bytes stay apart ((35)'s D_x), and the HEAD room line counts it among its contexts. So an own run's RAM need
      rises by that context's figure (about 600 MB at NGL 0 on the mini by round 846's log; the figure itself is llama.cpp's, not
      measured in this round): an own run that started within that much of the free memory less its keep is refused where v2.234
      started it (HR-I1's refusal, its words unchanged). Nothing of an answer moves; the own run is not head-serve (no card event
      carries it). Owed: the measure on the CPU (the own run's resident memory against C_h) and MT_BLOCK_TEST_BUFS's dry line for
      this context (it has none: test_bufs' list names the front, the heads, the tail, the whole and MTP). *(Round 975, mt-block v2.241, open item G.20 (h): the dry run says this context's line too, its name `block`, in (30)'s form; the listings at "ready" and at a decoy's end name the five as before: this context is made at the own run's first step, after them.)* (e) A head under
      MT_BLOCK_LOCAL (the lab's fallback) makes the same block context at its first stall: not counted (the lab's). *(Round 975: read again and LEFT by the stop rule. Counted as the own run's is, this context's card bytes would join D_x under MT_BLOCK_LOCAL, and where the card's room is short 8c's rule would put the head's layers on the CPU: what a lab head computes on would change, and the suite's reference texts are a device's. Its host bytes alone could be counted without that; half a count is not built.)*
      (40) **Invariants, the selftest, the cases, the measure.** HR-I10: a head on the card (NGL above 0, the register open, not 8r's
      all-on-card figure) registers N = D_m + D_x + M from llama.cpp's dry run at that NGL, or the file's figure with its 700 when the
      dry run fails, finds nothing on the card or is not run; its CARD line says which; when 8c keeps the NGL, the dry run whose figures
      8c used is the one HR's C_h uses (one dry run). The selftest's round 915 line: head_card_dx and head_card_need_of (pure) with and
      without MTP, the own run's block context counted, the fallback on a failed dry run and on nothing on the card, the margin 512;
      card_need_words (pure): its three sources. Cases: HS25f (NEW, test_head_serve.py --card: LAB_MEM_CARD=1, the head's process on
      the card, MT_BLOCK_TEST_FREE_MB=1000 (refused before any load: no weight read, nothing held on the card), MT_BLOCK_TEST_BUFS=1,
      without MTP and with MT_BLOCK_MTP=2): its card_mb is the CARD line's N, N = D + 512 and D = D_m + D_x within 1 MB of the line's
      whole figures, D_x the dry lines' "(not host)" bytes within 1 MB, its contexts 2 and 3, one dry run (each dry line once, one HEAD
      room line), the refusal, exit 1; on the mini D_m within 1 MB of 1,422.37 MiB without MTP and 1,461.79 with it (the file's
      tensors its load puts on the card: layers 0-24 and the MTP layer with MTP, every tensor but the experts, the output and its norm)
      and ram_mb 1,753 and 1,821 (round 913b's card case); on the 35B its figures read. The card case (experiments\r911b-cardcase.py).
      test_own_card.py whole, its room 4,900 MB (EC2 and EC3: between the new need with the experts on the CPU, about 4,276, and D + M,
      5,448; round 846's 4,000 is under the new need), EC2 and EC3 also N at least the process's card bytes at its end (the EXC-I4
      line's), EC4 and EC5 reading 8r's figure's absence by its own words (round 911's HEAD room line and this round's CARD line name the
      head's dry run). HS25, HS25c, HS25d, HS25e and HS14 on the CPU (the card's block is not entered at NGL 0: nothing moves there);
      SX41e, SX41a and SX46a (round 913b's events but the version). The measure (experiments\r915-measure.py, round 913b's (31) with the
      head on the card): at the decoy run's D_DONE (the mini, MTP 2) the process's card memory X (Windows' "GPU Process Memory" counter,
      Dedicated Usage, as lib\card-fit.ps1 reads it) at least D (D_m + D_x unrounded, from the dry lines and the CARD line) and at most N,
      and X at most N at every snapshot of every run; each context's card buffers by owner (the test hook's listing, card buffers by the
      dry lines' "(not host)" names, kept out of the host checks) equal to its dry figures; the load's card model lines ("CUDA0 model
      buffer size") within 1 MB of D_m; the runs: the mini with MTP 2 (the decoy run and the plain run) and without MTP (the plain run).
      Read, not judged: (14)'s host rule on the card (C_h against the host buffers' resident bytes), the host model bytes, X - D (the
      runtime M stands for). mt-block-r915.exe (v2.227) builds against round 913b's tree and libraries (read only) in a new folder,
      llama.cpp-mt-r915, which holds copies of llama.cpp-mt-r913b's libraries, backends and runtime files byte for byte (a lab
      arrangement; no llama.cpp change).
    - (a) the 16 GB rule and MT_BLOCK_WRITER=auto: dropped by decision 105 (the writer is not the network's guesser).
    - (c) **MT_BLOCK_HEAD_WARM** (on by default: 64 rows; 0 off; N > 1: N rows, at most 512: round 176's 512 words by
      MT_BLOCK_HEAD_WARM=512): before the question, random words through the head's layers and its heads, and its MTP
      layer once made (zero states), then every sequence cleared (P1: nothing of a user in it). **HW-I1:** the first
      STEP's pos0 is 0 and every sequence of the head is empty before it (B.18's cold start: the first ~60 words 1.4x
      slower).
    - Tests: HR1 a writer with MT_BLOCK_TEST_FREE_MB at the need without the writer + 1 GB: the writer left out, said,
      MTP answers; HR2 MT_BLOCK_TEST_FREE_MB=1000: refused at the start, exit 1, no abort; HW1 words 1-60's ms a step
      within 10% of words 61-128's with the warm-up (ten passes; 1.3-1.5x without: a timing test); HW2 the texts with and
      without the warm-up equal byte for byte.
    - **As built:** tools\mt-block\patches\r07-15-head-room.py (head_ram_need_mb(), the check before the load, the warm-up
      of the front and the heads, then of the MTP layer). The suite's cases: tools\mt-block\patches\r07-15-head-room-suite.py.
    - *Fixed (round 340, phase 3; decision 180 (23); mt-block v2.134):* MTP at D = 1 keeps its b + 1 snapshots of the last
      call as at D >= 2 (MT_BLOCK_RS raised to b + 1 when lower or unset): "MTP 3 instead" set no snapshots, so the first
      refused guess's rollback was refused (round 338d's HR1: "rollback refused (front) at 40", exit 1). An MTP head asked
      with MT_BLOCK_MTP and no MT_BLOCK_RS had the same fault; every suite case gives MT_BLOCK_RS, so none met it.
  - **The guess count chosen at the chain's start** (plan 07's 07.11; open item D.11 with D.16's lesson; mt-block v2.55):
    MT_BLOCK_MTP=auto. Once, after the start's joins (one count an answer: no switch mid-answer, round 156: a step of
    another row count is slower, its graph built again), k* = argmax over k = 1..kmax of E_k / T_k:
    - E_k = 1 + sum over d <= k of p_1 x .. x p_d (the words a step is expected to give; p_d: 07.4's MTP hits by
      distance; MT_BLOCK_MTP_P=p1,..,p8 gives them; the program's own table is empty until 07.4 has measured them, a
      named gap: without p, k = 2, D.11's working choice);
    - T_k = the lead's ms for k + 1 rows (its rows_ms made monotone: the max so far; an older member's t1/t512 line) +
      its round trip + the head's own ms for k + 1 rows (its front and its heads, timed once on random words before the
      choice, then cleared: P1) + 2 ms a guess (MTP's pass, named: the plan's 1-3 ms on the card). One block here; a
      chain of several blocks (plan 04.3) sums its blocks' leads;
    - kmax = 7, and the lead's rs - 1 when it says rs (it cannot take back more guesses at D = 1).
    - The line `MTP auto: k <k> ...` names the choice and its inputs. A later joiner with a worse table: k stays; the
      next answer picks again. The head loads MTP as with MT_BLOCK_MTP=7 and keeps 8 snapshots on its own front.
    - **A resumed head-serve takes its records' count instead** (round 490, 7z's "Its count", HS-I35): when the open's resume
      carries records that check, the newest record's `k` is the count (1 to kmax), not chosen again; otherwise as above.
    - **GC-I1:** a text by decision 100's line as decision 199 widened it (a word less than 0.10 below the plain run's top,
      any word: write-correct-spec 5; the count changes the rows a step: 07.1's forced check).
    - Tests: GK1 a CPU member's HELLO_OK has 8 rising rows_ms (and rs); GK2 auto on the 35B with a CPU member: k within
      one of a fixed sweep's fastest (k = 1..5), words a second within 5% (a timing comparison: ten passes at night);
      **GK2 from round 348 (decision 194 (4)):** the sweep k = 1..5 as before, then auto with the suite's p (GK_P) and
      MT_BLOCK_TOKENS=1: PASS when auto's k is its own line's best (choose_k's argmax read back from the E_k/T_k figures
      the line prints, within their rounding), auto's words a second lie within 5% of the sweep's run at the same k on the
      same text, and auto's text passes 07.1's forced check (GC-I1, as GK4). The sweep's words a second, its texts by k and
      its fastest k are reported, not judged. Why: each k gives its own text (rounds 344 and 348 alike: k 1 and 3 REF128's,
      e468acb8; k 2 another, fa1d0427; k 4 and 5 a third, a12a5ea3, more repetitive: "It decides incoming packets to let
      in. It decides incoming packets ..."), so the sweep compares counts on different texts and its "fastest k" (k 4 both
      times, 34.97 and 34.31 words a second) is as much its text's as its count's: auto's k 2 (rounds 338 and 344) ran on
      k 2's own text within 1% of the fixed k 2 run (33.28 against 33.05). The old rule (k within one of the fastest, words
      a second within 5% of the fastest) asked more than this sweep can tell; its k 2-5 lie within 5.5% (round 344) and 6.2%
      (round 348) of the fastest, and near k swap places between runs (k 3 above k 2 in round 344, below it in 348).
      And the p: the suite's placeholder
      (0.85 falling by 0.10 a distance) is far below this model's rate on this prompt (round 344's k = 5 run kept 0.923,
      0.958, 0.913, 0.952 and 0.800 by distance, on k 5's own text), so choose_k, right by its inputs, takes k 2: a figure
      (07.4's G3 measures p; not built). Named: T_k is low by 2-11% at k 2-5 (round 344: 83.3 against 84.9 ms a step at
      k 2, 118.7 against 131.7 at k 4). A verdict across k needs every k on one text: MT_BLOCK_FORCE refused MTP until v2.234 (a
      forced run was a plain run). *Round 964 (mt-block v2.235; built, not run):* MT_BLOCK_FORCE (a test switch: no release
      profile gives it, head-serve refuses it at its start, a turns file refuses it) is taken with MT_BLOCK_MTP at D = 1. A step's
      guesses stay while each is the forced word at its place (pure `force_kept`: the forced text's last word is never a kept
      guess), and the step's own word is the forced one at its row, so every k writes the forced text and only the rows a step
      differ: the sweep on one text. FORCED lines: one for the step's own row as before (the row that resolves the step, where it
      was the last row of a plain step), and one for each kept guess that is not its row's own choice. Its start line: `FORCE: <n>
      words from <file>: a forced run with MTP's guesses (<k> a step): ...`; a plain forced run's line is unchanged. Still refused
      with MT_BLOCK_FORCE: a writer, MT_BLOCK_SPEC, MTP with MT_BLOCK_PIPE of 2 or more (the pipeline's source makes its own
      words ahead), MT_BLOCK_RESUME. With MT_BLOCK_FORCE unset no expression of a step changes (the kept count and the step's row
      are read as before). Case GK5 (written, not run): a plain run's words forced at k 1 to 5, one text, each k's words a
      second. **Not built, a quality step:** the program's own p table. Its figures are 07.4's G3 (a measure, not run); compiled
      in, they change the k that MT_BLOCK_MTP=auto takes (2 today), so the rows of every step of a person's answer, and by GC-I1
      each k writes its own text within decision 100's line: the words of an answer may differ from today's. It waits for G3's
      figures and the owner's word on the change.
      GK3 an r300c member with an auto head: k from t1/t512, no error; GK4 every run's text by 07.1's forced check.
    - **As built (18 Nov):** tools\mt-block\patches\r07-11-rows-ms.py (the member's rows_table(), its two HELLO_OK
      fields, the head's js_arr(), HMem's table, expect_ms(), choose_k() and its selftest, the start's choice);
      tools\mt-block\patches\r07-11-rows-ms-suite.py (GK1-GK4 into run_suite.py; GK2 is a timing case: `-Only GK2`
      alone, nothing beside it, ten passes).
- **Candidates from the directory's folder** (round 289, MT_BLOCK_CARDS; plan 03's round 03.2, the mt-block half of
  directory-spec 10.3). The head's own mt-node keeps the folder (`KEYHEX-FIRST-LAST.card`, the published bytes, and the
  same name `.route`); in the lab the members' own cards stand in for it. mt-block checks every card again by its five
  steps (DIR-I7) and takes only its block's holders (field 6).
  - *The read:* every MT_BLOCK_CARDS_POLL_MS (1000 ms; it was a fixed 5,000, which added up to 5 s to D-01's 2 s), at
    every step's policy and in an emergency (the read itself is cheap: a folder listing and files of at most 1,300 bytes).
  - *The route:* a `.route` beside a card (the card's file name with `.route` for `.card`) holds one line of four tokens
    `ADDRESS PORT NET OWN`: an IPv4 loopback address (127/8: the link's local end of 02.15's `dial`), a port 1-65535,
    NET (`a.b`, an IPv4 /16, or 12 lower-case hex digits, an IPv6 /48: the network as the head's link sees the member)
    and OWN (0 or 1: the head's node says the member is a device of its owner, 03.11; always 0 before 03.11). A valid
    route gives the address the head dials, and NET is the candidate's network for I21, I15's one vote a network and every
    chain rule (`net`, `net_given`, as the candidates file's `@tag` does), never field 10 (a claim); OWN is kept for the
    chooser (chain-spec 8: the asking person's own devices). No route: field 11 (the lab). A route that is not four valid
    tokens is refused, said once, and field 11 is used (a local fault of the node's file, not the member's: the card
    still checks).
  - *A card that leaves:* mt-node renames a card that left its view to `.card.gone` (and its route to `.route.gone`);
    mt-block reads only `.card`. A held key whose card is not in the folder at a read is held no more when its very card
    lies there renamed `.card.gone`, or when it is missing at two reads in a row (one miss may be a writer replacing the
    file: the lab's members remove and rename); its candidate's card ends then (not chosen from that read on: the 15 s
    exclusion of a card that ran out, renewed at every read), the event `CARD: the member K left the folder (...)`. A
    member in use goes on serving: a card leaving the view says nothing against the member.
  - *A card that comes back:* taken again only by its five checks, step 5 against the last card held for its key (an
    older one refused and said once; one of the same sequence and other bytes: both dropped, as a TWICE).
  - *A route that moves* (the key's address changes): the candidate at the old address loses its card at that read.
  - *A relayed route (the audit of 19 Nov, finding 5; directory-spec 10.7, DIR-I40; network-core plan 4.1, decision 87,
    link-path-spec 8b; specified 19 Nov 2026 before its code):* mt-node v9.5o writes a fifth token `relay` while the link
    carries that member's packets through a relay. mt-block reads it:
    - `route_parse` takes four tokens, or five whose fifth is exactly `relay` (then `CardRoute::relay` is true); anything
      else in a fifth place, or a sixth token, is refused as before (field 11 used, said once).
    - The candidate's `relay` follows its route at every read of the folder (MT_BLOCK_CARDS_POLL_MS, between steps: an
      answer being written never waits for it); a change is said once a change: `ROUTE: the member K at H:P is reached
      through a relay now: a hop's last resort (directory-spec 10.7)` or `... is reached directly again`.
    - **A relayed member is a hop's last resort:** among free candidates it ranks after every direct one (the joins of
      the step policy and of a replacement in a step take a direct candidate first, whatever its speed); and a relayed
      member follows and does not lead while a direct member of its block may lead: its route is one more reason of
      chain-spec 22.3's demotion ("its route goes through a relay"), so a lead whose route gained the mark gives its place
      at the next step's policy to the first direct follower that may lead, and one whose route lost it is a direct member
      again at once. With no direct member that may lead, the relayed member leads on, and the first time a block's hop
      goes through a relay the head says once `ROUTE relayed b%d step %d: member %d (port %d) carries the hop through a
      relay: no direct member of this block can lead (directory-spec 10.7)`.
    - *Named:* the chooser (MT_BLOCK_CHOOSE, off by default) does not price a relay (its graph has no relayed mark: plan
      04.6's to add); a ring's member-to-member links dial the CHAIN's routes, which a relay does not enter today (the
      relay is the link's, beneath the route).
    - **I25:** a relayed member never serves a block's hop while a direct member of that block may lead.
    - *Tests:* the selftest's line (`... 0 relay`, `... 1 relay` taken with relay true; `... 0 relays`, `... 0 relay x` and a
      six-token line refused; a four-token line relay false); the suite's DC7 (two carded members of one block, the lead's
      `.route` gains `relay` at step 30: the LEAD line naming the relay at the next step, the other leads, the text REF128;
      its `.route` loses it: the ROUTE line "directly again") and DC8 (one carded member, its route relayed: it serves, the
      `ROUTE relayed` line once, the text REF128).
    - *As built (19 Nov: mt-block v2.119 (the audit's finding 5), llama.cpp-mt-r278b\mt-block-r-audit-5.exe;
      tools\mt-block\patches\r-audit-5-relayroute.py, r-audit-5-suite.py (DC7, DC8, route_put); its tests owed, and DC5,
      DC6 again):* `CardRoute::relay`, `Cand::relay` (set at every read where the card's route is read: no route or a refused
      one leaves it false); a relayed candidate's score is its expected time plus 1e15 in the step policy's pool and in
      join_best (a tier's own order, MT_BLOCK_TIER, stands as it is: named); demote_why's new first reason after a pending
      restart; the `ROUTE relayed` line once a block (`card_said`). The selftest keeps plan 03.2's "route lines: 8 of 8" and
      adds "(the audit's finding 5): route lines with the relay mark: 7 of 7 as expected ok". The promotion of I7 and the
      notice's hand-over already skip a demoted member (lead_may), so they skip a relayed one too.
  - *Failure cases:* a route naming a port that answers with another key: I23 (the card's key is expected: never used,
    DC2's rule); a route that is not one line of four valid tokens: refused, field 11 used; a card file missing for one
    read only: still held; the folder unreadable: no change (the cards held stay until they run out).
  - *Tests (plan 03.2):* DC1-DC4 again; DC5 (a card whose field 11 names a dead port and whose `.route` names the
    member's port and the network `10.77`: the head joins it, the CARD line says the network, the text REF128); DC6 (the
    card renamed `.card.gone` while the head runs: the member never chosen from 2 s after; the replacement the other
    carded member; the text REF128).
  - *As built (18 Nov, mt-block v2.49 (plan 03.2), llama.cpp-mt-r278b\mt-block-r03-2.exe; tools\mt-block\patches\
    r03-2-cardroute.py, r03-2-suite.py):* as above. `cards_poll_ms` and `route_parse()`/`route_read()`; read_cards()
    keeps, beside the held cards, the last card of each key that left (`card_gone`, for step 5), each key's file
    (`card_file`, for the `.gone` look), its misses and its address in this read; `Cand::own` (read by 04.6). The
    selftest's line "route lines: 8 of 8 as expected". Two choices the plan left open, named: the second-read rule for a
    card missing without its `.gone` (the plan's text erases a held card at the first read that misses it: with the
    lab's remove-then-rename writer that would exclude a live member for 15 s on an unlucky read), and the loopback rule
    for a route's address (a route is the link's local end; a non-loopback address there is the node's fault).
- **Timing:** every step, from the arrival times. No step waits for a follower (review B11).

## 7z. head-serve: a head that serves a conversation (program-spec 6.3's H-R1 to H-R7; round 378; specified 26 Nov 2026 before its code)
*program-spec 6.3 asks mt-block for a head that stays up for a conversation, driven by the engine over its own standard input
and output; until it exists the engine asks by its named shortcut SC-1 (one `mt-block head` run a question, the whole
conversation as its prompt: it answers right and pays for the whole conversation at every turn). This section fixes that head.
Nothing of `mt-block head` changes: without `head-serve` every run's steps, lines and text are v2.140's (HS-I13).*

- **The process:** `mt-block head-serve <log file>`, one process a conversation, started by the engine with its standard input
  and output as pipes. Its environment is the release profile's (program-spec 6.2); what the conversation chooses comes in its
  `open`. The log file is the head's events file (the out file of `mt-block head`, its lines as there) without the
  conversation's words (HS-I8). Its exit code: 0 after `close` or its input's end; 1 a refusal or a failure at the start; else
  run_head's own (0 an ordinary end, 1 a failure, 6 models.status's refusal: 9b).
- **The channel:** UTF-8, one JSON object (RFC 8259) a line ended by `\n` (a `\r` before it is tolerated), at most 1 MiB a line,
  each way. Out goes nothing but those lines: at its start the process keeps its standard output for the channel alone and turns
  its own descriptor 1 to its standard error, so every other print (mt-block's, llama.cpp's) goes to the error stream, which the
  engine logs (HS-I1). A string out is escaped as RFC 8259 says (`\"`, `\\`, `\n`, `\r`, `\t`, `\b`, `\f`, `\u00XX` for the
  other control bytes); a byte of the model's words that is no part of a whole UTF-8 character goes out as `\ufffd` (one a byte),
  and a character that a word leaves half is held back until the next word completes it (an answer's end sends what is held).
  In, a line must be one well-formed JSON object of at most 16 levels with no key twice and well-formed UTF-8.
- **The states (the engine's view):**
```
NEW --open--> LOADING --ev card, ev ready--> READY --turn--> STREAMING --ev end (no code)--> WAITING --turn--> STREAMING ...
STREAMING --stop--> (at the end of the step in flight) ev end "stopped" --> WAITING
WAITING (its last end "stopped") --continue--> STREAMING (the same answer: its turn, its words go on) --ev end--> WAITING
NEW, READY, WAITING --close, or its input's end--> CLOSED (exit 0)
STREAMING --close, or its input's end--> ev end "stopped" "closed" --> CLOSED (exit 0)
LOADING --its input's end--> CLOSED at once (exit 0: no member joined, no word of a user computed)
any state --a failure--> ev end with its code --> CLOSED
```
  The rule: **an `end` with a `code` is the head's last event** (the process ends after it); an `end` without one leaves the
  conversation open in this head (HS-I10).
- **In (the engine to the head):**
  - `{"op":"open","model":"<path>","split":<int>,"layout":"<path>"|null,"cuts":[<int>,..]|"choose"|null,"tail":<int>|"none"|null,"reach":"mine"|"friends"|"network","tier":null,"members":[<entry>,..]|[[<entry>,..],..],"choose":false|true,"resume":[{"user":"..","answer":"..","rec":{..}|null},..]|null,"system":".."|null,"modelhex":"<32 hex>"|null,"record":false|true|null,"rec_max":<int>|null}`:
    `model` the head's file (its front and heads; with a layout its part file); `split` its members' first layer (mt-block
    head's split: not in program-spec 6.3's form, added); `layout` MT_BLOCK_LAYOUT's file; `cuts` MT_BLOCK_CUTS (every block's
    first layer but the first's; needed with more than one block), or `"choose"`: the head cuts its own slices (E.17 (b), round
    491: "The head's own slices under the reach" below); `members` one list of entries for one block, or one list a
    block (at most 8 blocks of 16); an entry `"<IPv4>:<port>"` (a port alone is 127.0.0.1's) or
    `{"addr":"<IPv4>:<port>","own":bool,"friend":bool,"relay":bool}`: the engine's word that the member is one of its owner's
    own devices, a friend's, or reached through a relay (the head counts them in `chain`, never names them); `resume` the
    conversation's earlier turns, oldest first, at most 64 (below). An unknown field is ignored (a newer engine); an unknown op
    is refused.
    - **`tail` (round 383; release-profile-spec D11, its N8; specified 26 Nov 2026 before its code):** the model's tail, the
      first layer of the asking device's own part after its members (chain-spec 20.2; the model's catalogue gives it,
      program-spec 46-47), or `"none"` for none. Absent or null: MT_BLOCK_TAIL from the head's environment, as before this field
      (the fallback, for an engine that does not send it; unset there too: round 410's default tail below). Refused `bad_field` `tail`: not an integer,
      `"none"` or null; an integer not above the last block's first layer (`cuts`' last, else `split`), or above 4095. The
      model's own range and a layout's tail are run_head's checks of MT_BLOCK_TAIL (chain-spec 20.2, 20.3): a tail outside the
      model's layers, or not the layout's, ends the head `end` failed `start` (after `open`, before `ready`), as a layout of
      another shape does. When the open names a tail, head-serve says it on its error stream, `HEAD-SERVE: the open's tail:
      <N|none> (MT_BLOCK_TAIL set from it; block-layer-spec 7z)`; an open without one says nothing new.
    - **The default tail (round 410; decision 230, 27 Nov 2026 12:50, open item G.14 (a): "the tail on by default: the asking device
      computes the model's last layers itself, so no member sees an answer's last step"; specified 27 Nov 2026 before its code):**
      an open that names no tail (absent or null), with MT_BLOCK_TAIL unset (or empty) in the head's environment and no layout,
      takes the tail a = L, the model's last ordinary layer (gguf_last_layer: block_count - nextn_predict_layers - 1; 39 in the 35B
      and the mini): one layer, as chain-spec 9 fixed it (decision 102's "the model's last layer") and the release's head file
      holds it (program-spec AS-R1's `--also <L>:<n>`); `HEAD-SERVE: no tail named: the default tail L (decision 230;
      MT_BLOCK_TAIL set from it; block-layer-spec 7z)` on its error stream, and MT_BLOCK_TAIL set from it (so every child started
      with its environment, an exam's decoy head, has the same tail). Its last block is then [s_N, L - 1]: the engine starts that
      block's members with end L (chain-spec 16, `member <file> s_N <port> L`). `none`, in the open or as MT_BLOCK_TAIL, keeps no
      tail (the lab's comparisons); with a layout, the layout's tail (20.3: unset MT_BLOCK_TAIL takes the layout's), as before.
      The engine names the tail in every open (program-spec: the template's tail, else `"none"`), so the default is for an opener
      that does not (an engine before 0.1.41, the lab's tests). `mt-block head` is not changed: unset stays none there (the lab's
      head, no release role since SC-1 left: release-profile-spec 3.4; CH-I51). *No default, said* (`HEAD-SERVE: no tail named: no
      default tail: <why> (block-layer-spec 7z)`, the head as without a tail): the last block starts at L (no layer is left above
      it); a switch a tail refuses is on (MT_BLOCK_LOCAL, MT_BLOCK_CMP: chain-spec 20.2; MT_BLOCK_PIPE >= 2 and MT_BLOCK_WRITER are
      refused by head-serve already); the file's layer count cannot be read (its load then fails). *Its failure case:* an opener that
      names no tail and starts its last block's members to the model's end: their HELLO's last is not L - 1, WRONG_MODEL, no member
      joins: `end` failed `no_chain` (the opener must name the tail it started its members for, as the engine does). Its numbers:
      layer L computed by the head is a new part boundary (round 149: "at rounding level"), so a word may differ from a run with no
      tail at a near tie: decision 230 accepts it.
    - **`system` (round 402; the program's PJ-R1, program-spec 9.6's system text; specified 27 Nov 2026 before its code):** the
      conversation's system text (a project's instructions), a string of at most 8 KiB (8,192 bytes of UTF-8); absent, null or
      `""`: none, and the prompt's bytes are today's (HS-I19). It is written by the model's own template in its system place,
      before the resumed turns and the first turn: `<|im_start|>system\n` + the text + `<|im_end|>\n`. It is counted in the
      positions like any text (`ready`'s used holds it; every `end`'s used after it), and it lies inside the first user
      message's span (M1: from position 0 to the first assistant header), which every cut keeps (23.5): the system text is never
      dropped by a cut. The engine gives it again at every `open` with `resume` (the head keeps nothing between processes). It is
      the user's own text: read as plain text by its pieces (the rule below, decision 219), so no special word forms from it (a
      typed `<|im_start|>` in it is plain words). Refused `bad_field` `system`: not a string (or null), or over 8,192 bytes.
      A system text whose positions with a turn's two more are not under the context refuses the start (8 KiB of plain text
      is about 2,000 positions, and today's context is 2,048; found by HS24's first run, whose `ready` said used 2,053 of
      2,048): `HEAD-SERVE: the system text is N positions, not under this conversation's context (L) with a turn's two more:
      refused at the start (block-layer-spec 7z, HS-I19)` on its error stream and `end` failed `start` before `ready`
      (HS-I4: no `ready` above its limit for it; no turn could ever fit, since every cut keeps it). The bytes' bound is the
      engine's to choose below the positions it reads in `ready` (named for the program: 8 KiB passes today's context).
    - **`modelhex` (E.17 (a), round 480: mt-block's half of the units template in the release, as the program session agreed;
      specified 28 Nov 2026 before its code):** the model's MODELHEX (units-spec 8d: the model catalogue's units.json "model", its first
      16 bytes as 32 lower-case hex), so the head reads the line of that model in MT_BLOCK_UNITS_FILE (the profile gives head-serve
      `{data}/D/units.txt`, the engine writes it: directory-spec 14.1). head-serve sets MT_BLOCK_UNITS_MODEL from it before run_head and
      says `HEAD-SERVE: the open's modelhex: <hex8>.. (MT_BLOCK_UNITS_MODEL set from it; block-layer-spec 7z, E.17 (a))` on its error
      stream; absent or null: the environment's MT_BLOCK_UNITS_MODEL (unset in the release: no template), nothing said. Refused
      `bad_field` `modelhex`: not a string or null, or a string that is not 32 lower-case hex (an upper-case letter, 31 or 33
      characters). *The template is read after the open (round 480):* up to v2.170 head-serve resolved units-spec 8d's template at its
      start (units_t, once a process), before any open could name its model; it is now resolved once the open is taken and its
      modelhex set, its UNITS lines on the error stream there (one open a process, so once). With the model's line the head is units-
      spec 8d's and chain-spec 26.12's as `mt-block head` with both variables: its split must be S0 and its members' end (the tail's
      first layer, or L + 1 with none) L, else `end` failed `start` before `ready`; its cuts on the unit edges (chain-spec 26.6), else the
      same; every greeting carries the block's `layers` (a member of a longer run on the edges serves it as a slice: block-layer-spec
      8d); with `choose` its cards are taken by (MODELHEX, a run on the edges of at most 8 units that holds the block: CH-I84), and
      `want` names MODELHEX with each block's first and last layer (directory-spec 14.4's `dir want` of a template: one core a unit).
      *Its failure cases:* units.txt without the model's line, or no MT_BLOCK_UNITS_FILE (units-spec 8d's "no usable line", said once:
      `UNITS: <file>: <why>: no template from it`): no template, today's exact identities (a card's field 6 the block's identity), so a
      longer run's card is not taken and `want` names the block identities; a member whose run is off the edges: its card is no block's
      under the template (not taken), its whole run served as today when it is given by address and equals the block; `modelhex` of
      another model than the open's file: with that model's line the template is engaged with its MODELHEX, the cards of this model name
      another MODELHEX and none is taken (a block with none within the reach: `end` failed `no_chain`), and a card that names that
      MODELHEX is used only once its greeting shows this block's identity (I17, greet_matches: the block identity, never the card's
      model hash), so a member of that other model is refused there (WRONG_MODEL); without that model's line, no template (the first
      case). *Why the open and not the environment:* one head-serve
      process serves one conversation of one model; the engine knows the model it opens (its catalogue) and the profile's environment
      is the same for every model, so the model's hash travels with the open as the file does. Its tests: the selftest's open shapes
      (round 480's line); HC17, HC17b, HC17c, HC18 (below).
    - **`record` and a resume entry's `rec` (HS-O2 (2a), round 481; the program session's half stores and returns them):** `true`
      asks for every answer's record in its `end` (below, "The record kept with the history"); `false`, null or absent: none, the events
      as v2.171's. Refused `bad_field` `record`: not a boolean or null. A `resume` entry may carry its answer's `rec` as an `end` gave it
      (an object, or null: none); an entry whose `rec` is neither is refused `bad_field` `resume`. The records' contents are checked by the
      head after the open (the model, the words): a record that does not check is no refusal (the text path, said).
      NEW `rec_max` (round 494, G.37 (b)): the most bytes of steps an answer's record may hold, 65,536 to 917,504 (896 KiB: an `end`
      with its record, and a resume of one such record with its texts, stay under the channel's 1 MiB line); absent or null: 65,536,
      today's. Refused `bad_field` `rec_max`: not an integer or null, or outside that range. The engine names what its history keeps.
    - **`tagkey` (HS-O3; designed in rounds 591-596, not built: docs\plans\hs-o3-design.md 3.6 and 8.1):** NEW
      `"tagkey":"<64 lower-case hex>"|null`, the hidden exams' tag key: the engine derives it from its history key (BLAKE2b-256
      keyed by the history key over "DNILE-EXTAG1") and sends it in every open; the head keeps it in RAM for its process only and
      never writes it to its log, its error stream or a disk (HS-I8), and the engine never writes it to its own logs, its problem
      reports or its history (program-spec's). Absent or null: no tags (the exams' repeat shares from the release's prior), said
      once on the error stream. Refused `bad_field` `tagkey`: neither 64 lower-case hex nor null.
      **As built (round 783, 8q "HS3.6's mt-block half"):** read by open_check into the open's 32 bytes; the "said once" line only
      while the head keeps his figures (MT_BLOCK_EXAM_FIGURES: without them no tag is made or read, and a line in every head-serve
      that has none would say nothing of use); the key wiped at the process's end.
    - **`choose` (round 450, HS-O1; open item E.16 (b): "the members of the owner's other devices and of friends are not given";
      specified 27 Nov 2026 before its code):** `true`: the head finds members itself, by the cards of its node's view (MT_BLOCK_CARDS,
      the node's `--dir-cards`), within the conversation's reach, for every block; `false` or absent: the engine's members alone, as
      before (HS-I24). With `true`, `members` is optional: absent or null, no member is given (every block's members from its cards);
      else its shapes as without, where a block's list may be empty (`[]` one block with none given; `[["127.0.0.1:41001"],[]]` the
      first block given this computer's member, the second none): the engine's own computer's members (its loopback doors, which no
      card of the view names: a private device's cards go to no swarm, directory-spec 10.10) given beside the cards. `split`, `cuts`,
      `layout` and `tail` as without: the blocks are the open's (the engine's plan); a block's candidates are the cards read_cards
      takes for it (7's rule; chain-spec 26.12: its identity, or under a template a run on the edges that holds it). Under head-serve
      the head never cuts its own slices (chain-spec 26.7 is `mt-block head`'s). Refused (nothing changes, HS-I11): `bad_field`
      `members` (a wrong shape, a block over 16; `[]` or an empty block without `choose`), `bad_field` `choose` (not a boolean),
      `not_built` `choose` while the head has no MT_BLOCK_CARDS (a profile before round 450: the refusal every head gave before it),
      `not_built` `reach` for `network` (stage B: a stranger is never joined). (Round 990: taken behind the lab switch MT_BLOCK_REACH_NETWORK=1, off: 8q "Round 990" (1).) At the start, one `end` failed `start`: `choose` with
      MT_BLOCK_CANDIDATES or MT_BLOCK_PROBE (the lab's lists, whose addresses no card proves: HS-I23).
      - *Who asks the node for the cards (decided, delegated): the engine alone.* The head sends no `dir want` and no `dir drop`
        (directory-spec 10.3); the engine does, on its own control connection. Why: (1) the node's wants are one set (at most 16, 32
        cores under a template: 14.4) that the engine uses too (models.status's blocks are the wanted cores: 12.4, 23.2): a head's
        `dir drop` at its end would drop the engine's want of the same block, and two writers of one set disagree, as two writers of
        the offer would (program-spec 7.2's one writer); (2) a view needs time to fill (a swarm's lookups and WHOs; the friends' path's
        FR-I5, 60 s in the lab and 120 s on the network), and only the engine can want a model's blocks before the conversation: at its
        quote, or for as long as the model is the asking model (program-spec 56's 600 s), so the cards are there when the person's
        turn comes; a head asking at its open would start that time then; (3) a head that crashes would leave wants that nobody drops;
        (4) chain-spec 26.12's standing rule ("mt-block sends no `dir want`: the head's program does"). The head's own control lines
        stay its blocks' actions inside the conversation (19.3b's region step, 23.3b's load-ask, 05.3's meter), which need the block
        wanted (directory-spec 5.1b, 15.2) and so presuppose the engine's want. *What the engine wants:* the `want` event's blocks
        (below): the head computes each block's identity in `dir want`'s spelling (card_model_hex: the template's MODELHEX, else the
        block's identity from its file or its layout: block_identity, the units layout's span line), one function in one program,
        never copied into the engine.
      - *The reach (HS-I23; member-offer-spec 18's head side):* a card's class, by its key (field 1, after the card's five steps) and its
        `.route`: **this device's** (the key the head's own, MT_BLOCK_KEY_FILE's: this device's members run with the same key file,
        member-offer-spec 19), **own** (its route's OWN token 1: the node's OWNQ proof that the member is a device of this device's
        owner, directory-spec 3b.2, DIR-I26), **a friend's** (a key of MT_BLOCK_FRIENDS, read by member-offer-spec 18's rule: the
        engine's `{friends_file}`, the owner's devices and his friends, FR-I1), else **a stranger's**. `mine` takes this device's and
        own; `friends` those and a friend's; no reach takes a stranger's. A card outside the reach is no candidate at all: never probed,
        joined or counted, said once a key (`CARD: the member K16 at H:P is <class> (reach R): not a candidate (block-layer-spec 7z,
        HS-I23)`). A candidate's greeting must prove its card's key (I23, round 289's rule, `shows another key than its card's`), so the
        class judged on the card is the member's. A key of the friends file that is one of the owner's devices counts as own only by
        its route's OWN (named: under `mine` it is not taken before its OWNQ is answered; the owner's devices pair by the owner key,
        program-spec 10.4). A friendship serves only both ways: a friend's private member serves the heads of the keys in its own file
        (member-offer-spec 18); one that does not name this device refuses the join as a full member would, and the next candidate is
        taken.
      - *The start (chain-spec 19.3c):* at the first turn a block with no member given reads its cards, lets the I/O loop probe the
        candidates within the reach (J8; 3 s at most for the lot), joins the best MT_BLOCK_WANT (2) by join_best's order, and joins the
        next at once in place of each that fails (a spare), until it has them or no candidate is left; with none within the reach it
        reads the folder again for A3's wait (MT_BLOCK_WAIT_S, 60 s), then ends `no_chain`. A block with members given starts as
        before. Then 19.3's chooser orders every block's members as MT_BLOCK_CHOOSE=1 does (there is no given order to keep), and 19.5's
        re-plan runs before each later turn. After the start the cards within the reach are every block's candidates as in `mt-block
        head` with MT_BLOCK_CARDS: the policy's followers to WANT, a lost member's replacement (sections 6-7), 22.4's faster member,
        19.3b's region step, 23.3's holder while PAUSED.
      - *A key that leaves the reach* during the conversation (its key taken out of the friends file, its route's OWN gone: a REVOKE):
        its card is no candidate from the next read (MT_BLOCK_CARDS_POLL_MS, 1 s), and a member of that key is handled as one that
        gave notice (member-offer-spec 14's path on the head's side), with one difference (round 451): it is released by BYE at the end
        of the step that saw it leave, as soon as any other member serves its block, the lead too. A lead is handed first to a follower
        that may lead (the notice's promotion); with none (the only other member the checker, which never takes a hand-over: I21), its
        release leaves the next step to the other member as any lead's goodbye does (the checker takes the step and is the checker no
        more: I8's pick, I21), so no row of the conversation goes to it after that step (HS-I25); the policy joins another within the
        reach in its place as for a lost member. *Its key kept out (round 452):* the moment its departure is read, its key is excluded for
        the conversation by I19b's exclusion by key (the conversation's own, past any waiver: CH-I95's last resort refuses it too) and
        its candidate's card ends at once, so neither the policy's spare rule, a replacement, a pause's holder nor another address of
        the key takes it again; a release alone keeps no exclusion (a released member may come back as a replacement: I7, round 258),
        and round 451's head joined the departed friend again at the next step while its card still held (HC9, run 3). Why not the notice's own way: a member's notice ends by its own BYE at its end (120 s),
        while a departure from the reach has no end on the head's side; the person who took the key out wants it out now, and the step
        loop already covers a lead's goodbye without a word changed (I1). Whether its card stays in the folder (its class is read again at each read) or
        leaves it with the key (the node takes a friends' entry out of the view when its key leaves the node's file, FR-I2): at each
        read of its cards the head reads its friends file again (friends_look: by its time and size), and a member it found as a
        friend's whose key is no longer there is handled so. *Its block's last (E.17 (f), round 461):* with no other member of its block it
        is released all the same, at the end of the step that saw it leave: its block meets the next step with no member, which is a lost
        member's case (sections 6-7): the policy's replacement from the candidates within the reach, else 23.3's pause (PAUSED, its
        candidates read every second, RESUMED with the record replayed to the holder; none within MT_BLOCK_PAUSE_MAX_S: `end` failed
        `not_available`). Up to v2.166 it served on until another was joined (round 451's choice: the answer not broken for it), which
        gave a key the person took out of his reach every row of the conversation to the answer's end whenever nobody else within the
        reach held its block: the person's choice (O-R1, "my own computers and my friends' only") outweighs an answer's pause. *Read
        between turns (round 461):* a departure made while the conversation waits for its person (the gap itself reads no card: the head
        reads its cards and its friends file once more at the turn, before its step: round 461's code) releases the member before the next
        turn's step is sent, its block's last too, so no
        word of a turn taken after its departure reaches it (the step in flight when a departure is read mid-answer is the only one
        that may: it left before the read).
      - *An own device that is a link partner by key (E.17 (d), round 461; shown to be mt-node's):* the reach's rule needs no change: an
        own device is taken under `mine` by its card's route saying OWN 1 (the node's OWNQ proof, directory-spec 3b.2). mt-node gives a
        trusted device that is also a link partner by key its view entry but no `.route` (directory-spec 10.11's named "a partner
        already"), so the head reads its card's field 11 for its address (not dialled through the link) and its class by its key alone
        (a friend's, as the friends file names it): under `mine` it is no candidate, under `friends` it is one at an address that may
        not answer. The half that closes it is mt-node's: a trusted link partner by key gets its entry with a route through its partner
        session, its OWN token from OWNQ as every route's. Named for both: no release device is a link partner by key until the pairing
        by code (program-spec 10.4, N-R3) makes the owner's devices so; then this is the release's case, so mt-node's half is owed
        before N-R3 ships.
      - *The units template in the release (E.17 (a), round 461: designed; mt-block's half built in round 480: the open's `modelhex` above; the profile's half,
        tools\mt-block\patches\r481-profile.py, the manager applies once the engine takes {modelhex}):* today
        MT_BLOCK_UNITS_FILE and MT_BLOCK_UNITS_MODEL are W in the profile, so a card names its run's exact identity (no template: field 6
        the block identity) and a block finds only members whose run is exactly that block: the engine's cuts must be the runs' edges of
        every device it would join. The shapes: (1) the member role's env gains `MT_BLOCK_UNITS_FILE` = `{data}/D/units.txt` (P: the
        file the engine writes for mt-node, directory-spec 14.1: `MODELHEX U S0 L` a line) and `MT_BLOCK_UNITS_MODEL` = NEW member
        placeholder `{modelhex}` (O: the run's model, the model catalogue's units.json "model" as its first 16 bytes in 32 lower-case
        hex, units-spec 8d), so the member's card names MODELHEX with its run (block-layer-spec 8f) and its slices count from S0;
        (2) head-serve's env gains `MT_BLOCK_UNITS_FILE` = `{data}/D/units.txt` only; (3) the open gains NEW `"modelhex":"<32 lower-case
        hex>"|null`: head-serve sets MT_BLOCK_UNITS_MODEL from it before run_head (absent or null: the environment's, unset in the
        release: no template), refused `bad_field` `modelhex` when it is neither; then the head's cards are taken by (MODELHEX, a run on
        the edges that holds the block: chain-spec 26.12), the `want` event names MODELHEX with each block's layers, and its shape must
        be the template's (split S0; its members' end, the tail's first layer, L); (4) the release's template: dn_units.py's L must be
        the tail's first layer, so the release cuts it with `dn_units.py cut ... --tail default` (round 570, units-spec 8b: decision
        230's tail, L = 39 on the 35B and the mini; UN-I9: a units.json that records its tail ends its units there; UN-I10: no
        release marks a model part of a template that records no tail; round 507's wording, `--last 39` before), else every head
        refuses its shape at the start (units-spec 8d); (5) the engine writes units.txt's line for each model it can run before it starts a member or a head of
        it. Its failure cases: units.txt without the model's line (said once; no template: today's exact identities); a member whose run
        is off the edges (its slices refused off the edges, its whole run served as today); `modelhex` of another model than the open's
        file (its cards name another MODELHEX: no card taken; the greeting's I17 check refuses a liar). Its tests (round 480): the
        selftest's open shapes; HC17 (a block of 30-34 under a template of U 5 from 25 to 40 takes a card of the run 25-34: its first
        turn served by it, the text the reference); HC18 (`modelhex` absent: no template, the same card not taken).
      - *The head's own slices under the reach (E.17 (b) with E.16 (b); designed in round 461, specified whole in round 491 before its
        code, built in round 492):* the engine's open names no cuts and the head cuts the members' layers itself, over the runs of the
        cards within the reach: how a computer asks a model whose blocks it does not hold (E.16 (b)). Its pieces:
        - *When:* `"cuts":"choose"` with `"choose": true` (without it refused `bad_field` `cuts`) and a units template in force
          (units-spec 8d: MT_BLOCK_UNITS_FILE with the open's `modelhex` line, or MT_BLOCK_UNITS_MODEL's; HS-I30). No template: the open
          taken, then `end` failed `start` (exit 1) with `HEAD-SERVE: cuts choose needs a units template (MT_BLOCK_UNITS_FILE and the
          open's modelhex): refused at the start (block-layer-spec 7z, E.17 (b))`. `members` is then one list or none: its addresses
          are candidates by their cards only, as chain-spec 26.7's given members (an address no kept card names is no node, said;
          with `members` null the cards are the node's view and, from decision 260, this computer's local cards: section 8m); a
          list of lists is refused `bad_field` `cuts` (a list a block needs cuts). `layout` none, or a layout of units of the template's
          U from split (26.7's refusal otherwise, `end` failed `start`). `tail` as any open; the template's L is the members' end.
        - *The want (at the open, before `card`, HS-I26):* every unit of the template from split to the members' end, each
          `{"model":"<MODELHEX>","first":lo,"last":hi}` (the last unit may be short): the engine's `dir want` of each, so its node keeps
          the cards of every run that holds one (directory-spec 14.4: a template's wants are its units). More than 32 units from split
          (the node's bound): `end` failed `start`, `HEAD-SERVE: cuts choose: N units from split, over the node's 32 wants: refused at
          the start (block-layer-spec 7z, E.17 (b))`.
        - *The slices, decided one of two ways (the conversation's slicing, for its whole life, HS-I36):*
          - (i) *The conversation's own:* the newest resume entry carries a record whose `cuts` lie on the template (each split + kU,
            rising, below the members' end, every slice at most 8 units: chain-spec 26.6's check): those are the blocks, before the
            load, as if the open had given them with no member (each block's members found by its cards within the reach: 19.3c's
            start, HS-I23 to HS-I25; a block with none joined within A3's wait: `end` failed `no_chain`). `SERVE: cuts choose: the
            conversation's slices from its newest record: layers a-b, c-d, .. (N given addresses taken by their cards only)
            (block-layer-spec 7z, E.17 (b))`. Its records are then checked as any (their `model` names these cuts).
          - (ii) *Chosen at the first turn:* otherwise (no resume, no record, or a newest record without `cuts` or with cuts off the
            template). The head starts as one block of [split, the members' end] with no member, loads, says `ready`; no record can
            check (its slices are not yet chosen), so a resume's records take the text path, `HEAD-SERVE: the resume's record of turn
            R does not check (its cuts): its text read again (D6)`, R the newest resumed turn. At the first turn, once the turn is taken
            (its answer is turn 1), chain-spec 26.7's choice runs: the cards of MT_BLOCK_CARDS whose runs lie on the template, each
            checked as 26.7 checks it, and only those within the open's reach (HS-I23 on 26.7's runs: `CHOOSE units: the card F: its
            key K16.. is C (reach R): not a node (block-layer-spec 7z, HS-I23)`); each kept node probed once (3 s at most); the chooser
            over slices (chain-spec 26.3-26.4, MT_BLOCK_WANT); the chosen slices become the blocks, each with its chosen lead and
            followers as its given members, each address with the key of the card it was chosen by (CH-I98). The lines are 26.7's
            (`CHOOSE units: ...` for the cards, the probes, the chooser, the choice), then `SERVE: cuts choose: N slices chosen at the
            first turn (layers a-b, ..) (block-layer-spec 7z, E.17 (b))`, then the `HEAD chain` line of the blocks. No chain: the folder
            read again every 2 s within A3's wait (MT_BLOCK_WAIT_S, 60 s), said once (`CHOOSE units: no chain within the reach R yet
            (<the chooser's last line>): the folder read again for S s more (block-layer-spec 7z, E.17 (b))`); then `END: no member
            could be joined at the start: the chooser over slices found no chain within the reach R (<its last line>) (block-layer-spec
            7z, E.17 (b))`, the turn's `end` failed `no_chain`, exit 1. A `stop` or a `close` while it chooses: `END: the conversation
            was stopped or closed before its chain was up (block-layer-spec 7z)`, the `end` stopped (closed).
        - *Its load:* the head's own layers only; every layer of [split, the members' end) kept off its device as a chain's are (the
          chain's CPU pattern), whatever the slices.
        - *What stays the open's choose:* the reach's rules (HS-I23 to HS-I25), a lost member replaced from the cards within the reach
          whose run holds its slice (chain-spec 26.12), 23.3's pause, `chain` and the notes. The slices are never cut again inside the
          conversation (19.5's re-plan moves leads only; chain-spec 26.7's named re-cutting).
        - *The records under cuts choose:* every record carries its head's `cuts` ((2a) above), so (i) gives a resumed conversation its
          own slices and its records check (their `model` the same) when every block is served again.
        - *Failure cases:* cuts choose without choose, or a list of lists: refused `bad_field` `cuts`; no MT_BLOCK_CARDS: refused
          `not_built` `choose` (the open's choose's rule); no template, over 32 units, a layout not of the template's units: `end`
          failed `start`, each said; (i) a slice with no member within the reach within A3's wait: `end` failed `no_chain`; (i) the
          newest record's cuts off the template: (ii), and its records do not check (`its cuts`); (ii) no card within the reach, a unit
          no kept node holds, every probe failing, or no chain within the budget: the folder read again within A3's wait, then `end`
          failed `no_chain`; (ii) a given address without a card: said, no node; (ii) a chosen member that proves another key at its
          join: never used (CH-I98), its block paused (23.3); a stop or close while choosing: `end` stopped.
        - *Named:* a conversation in (ii) whose slices could not all be served again after a restart takes the text path with a new
          choice only when the engine opens it without the records (the head never re-cuts a conversation's slices by itself, HS-I36);
          the models.status check before the load (chain-spec 23.2) reads the provisional block of (ii) (one block of the template's
          span: under a template its status line names MODELHEX).
        - *The engine's half (E.16 (b), program-spec's):* an open with `"choose": true`, `"cuts":"choose"` and the model's `modelhex`
          (its units.txt line written: P57) when the blocks of this computer's members do not tile the model; the `dir want` of each
          `want` unit (as for blocks today). Nothing else new.
        - *Tests (round 492; test_choose.py with `--units`, run 1 of round 480's units.txt: units of 5 from 25 to 40; fake members with
          cards; MT_BLOCK_WAIT_S 3):* HC23 two runs within reach `mine`, A 25-34 (this device's key) and B 30-39 (own by its route): the
          `want` of the three units, `CHOOSE units` with slices 0-2 and 2-3 (A 25-34, B 35-39), the `HEAD chain` line of 25-34 and 35-39,
          two answers done, the text the plain head's with MT_BLOCK_CUTS 35 on A and B, every record's `cuts` [35]; HC24 A 25-34 and a
          stranger's S 30-39 (its route to a counter) would complete the tiling: S not a node (its reach line), `end` failed `no_chain`,
          the counter never touched; HC25 a head opened with HC23's turn 1 and its record: `the conversation's slices from its newest
          record: layers 25-34, 35-39`, the records check, answer 2 and its record HC23's byte for byte; HC26 refusals: cuts choose
          without choose and with a list of two lists (`bad_field` `cuts` each), and with no template (no modelhex: `end` failed `start`,
          its line); HC27 turn 1's record with its `cuts` set to [33] (off the edges): `does not check (its cuts)`, the first turn's
          choice made (its `CHOOSE units` line), answer 2 done. The selftest's line `(round 492)`: the open's cuts choose (taken with
          choose; refused without, and with a list of lists), a record's `cuts` written and read (absent, bad shapes refused), a
          record's cuts on the template (on the edges, off them, a slice over 8 units, past the end, not rising).
      - *The log (the owner's; the events carry counts only: HS-I5):* `SERVE: choose: the members from MT_BLOCK_CARDS within the reach
        R (this device's key K16, the owner's devices by their route's OWN, N friends' keys) (block-layer-spec 7z, HS-O1)`; each CARD
        line names its candidate's class (`; its reach: this device's|own|a friend's`); each join's reason `chosen at the start from
        its card (its reach: C; chain-spec 19.3c)`; the refused cards' line above; the start's END names what it saw; the error stream's
        `HEAD-SERVE: want: ...` and `HEAD-SERVE: open: ... choose: the members from MT_BLOCK_CARDS within the reach R`.
  - `{"op":"turn","text":"..","max_words":<int>}`: the user's turn (1 byte to 64 KiB of UTF-8, a turns file's bound: chain-spec
    19.4); `max_words` the answer's most words (1 to 65,535; 1,024 when absent). **Exactly (round 408):** an answer that does not
    end by its end word, a stop or a failure has max_words words. Up to v2.153 it had one more (round 383's HS2: 41 words for 40):
    the step loop ends an answer when its words pass its limit (`mt-block head`'s n_gen N gives N + 1 words, unchanged: HS-I13),
    and head-serve took max_words as that limit; its limit is now max_words less one. A stop's limit (its words so far less one)
    and a continue's (its words so far less one, plus the continue's max_words) were limits already: a continue still adds
    exactly its max_words, and HS-I18 holds as written.
  - `{"op":"stop"}`: end the answer now (H-R5). `{"op":"close"}`: end the conversation (its input's end means the same).
  - **`{"op":"continue","max_words":<int>}` (round 401; the program's AT-R1, program-spec 9.2's STOPPED; specified 27 Nov 2026
    before its code):** the answer whose `end` said `stopped` goes on from where it stopped, as the same answer. `max_words`
    the words the continuation may add (1 to 65,535; 1,024 when absent or null). Taken only in WAITING right after an `end`
    with reason `stopped` and no code; refused (nothing changes, HS-I11): `wrong_state` before `ready`, in READY (no answer of
    this head yet, a head opened with `resume` included, unless its last entry is marked stopped: HS-O5 below, built in round
    954), while an answer streams, after an `end` with any other reason (`done`,
    `failed`; a `cut` always carries the code `context` and the head ends with it: HS-I10), after a later turn's answer (only
    the last answer can go on), and when a turn or a continue already waits; `bad_field` `max_words` (not an integer of 1 to
    65,535).
- **Out (the head to the engine), as they happen:**
  - **`{"ev":"want","blocks":[{"model":"<32 hex>","first":F,"last":L},..]}` (round 450, HS-O1, HS-I26):** once, with `choose`
    only, after the open is taken and before `card` (so the engine wants while the model loads; a start refused before it, by a switch,
    the file, the layout or the tail, has none: its `end` follows the open): every block of the open in order, its
    identity in `dir want`'s spelling (32 lower-case hex: the template's MODELHEX, else the block's identity: the 16 bytes its cards'
    field 6 must name) and its first and last layer. The engine sends `dir want <model> <first> <last>` for each (directory-spec 10.3;
    `ok` or `bad`, logged) and later `dir drop` with the same words, when it likes (the next head of the model reads the same view).
    It names no member, key, address or device (HS-I5): a block of the model. An engine before it skips an event of another kind.
  - **`{"ev":"card","ngl":N,"card_mb":X,"ram_mb":Y}` (round 407; the program's HG-R1; specified 27 Nov 2026 before its code):**
    once, after the head's card decision (8c: run_head's head_ngl, the card register's room) and its RAM figure (07.15 (b)'s
    head_ram_need_mb, HR-I1), before the model's load and before `ready`: where this head puts itself on its own device. N the
    layers it loads on the card: 99 (MT_BLOCK_HEAD_NGL's default: its layers on the card) or 0 (its layers on the CPU: 8c's room
    rule took 0, the register is full, MT_BLOCK_HEAD_NGL 0 is given, or round 409's MT_BLOCK_CPU_ONLY); another value only when
    MT_BLOCK_HEAD_NGL gives one. X the MB the head registered in the card's register as its share (8c's need: llama.cpp's dry run of its
    load and contexts on the card and 8r's margin of 512 MB, 7 (b) round 915; the file's tensors and 700 MB named when that dry run fails
    or finds nothing on the card), 0 at NGL 0 and with no register. Y the MB of this device's memory its part takes as
    07.15 (b) counts it (head_ram_need_mb: the tensors it reads on the CPU, the token table, its contexts as
    llama.cpp's dry run reckons them: 7 (b), round 911), without the keep (MT_BLOCK_HEAD_RAM_KEEP_GB: a margin, not a use) and without a writer (refused here); 0 when
    the file's tensor table cannot be read (its load then fails: `end` failed `start`). Whole MB, rounded. It names no card, no
    adapter and no device (HS-I5); the engine shows it to the device's owner or ignores it (an engine before it skips an event of
    another kind). *Its failure cases:* no register (no discrete adapter, or macOS and Linux, where 8c's register is not built):
    card_mb 0 and ngl as given (99 by default: llama.cpp may still put the layers on a card it finds, unregistered: 8c's named gap);
    the register full (a 17th process: 8c): ngl 0, card_mb 0; MT_BLOCK_HEAD_NGL given: ngl its value (0: nothing registered,
    card_mb 0; above 0: 8c's rule as for 99, card_mb the need at that NGL by the dry run at that NGL (7 (b), round 915), or the file's figure,
    which counts every layer: named). A start refused before the card decision (a switch, the file, the layout, the tail, models.status) has no `card`: its
    `end` follows the open; a start refused after it (not enough memory: HR-I1; the load) has the `card`, then its `end` failed
    `start`. The figures are the head's own estimates (llama.cpp's dry run and 8r's margin of 512 MB named, 7 (b) round 915; the 700 MB named only in
    the file's fallback); a head at NGL 0
    without MT_BLOCK_CPU_ONLY still holds compute buffers on the card through llama.cpp's op offload (8c: about 2 x 1,008 MiB with
    the 35B), never counted in card_mb (round 409 makes a head leave the card wholly).
  - *`card`'s `more_mb` (HS-O3; designed in rounds 590-596: docs\plans\hs-o3-design.md 8.2; its figure as built: 8q "HS3.3e's
    parts, and HS3.3e1" (6), round 841):*
    `{"ev":"card","ngl":N,"card_mb":X,"ram_mb":Y,"more_mb":M}`: M, whole MB, the most the process may grow above Y for the hidden
    exams (the larger of the person's and a decoy's head state at the context's full length, a decoy's objects, the rows kept for
    its tail and for a catch-up, and 32 MB); 0 when MT_BLOCK_EXAM_SHARE is 0 or absent. HS-I20's one `card` holds; an engine before
    it ignores the field (an unknown field is ignored); the engine counts Y + M as the head's memory.
  - `{"ev":"ready","version":"<MT_BLOCK_VERSION>","positions":{"used":U,"limit":L}}`: once, after the model's load and its
    warm-up, before any member is joined (the members are joined when the first turn comes, with its words: plan 05.11's
    open_n and 05.3's line estimate read them). U the resumed turns' positions (0 without), L the conversation's context
    (MT_BLOCK_CTX, 2,048 by default).
  - `{"ev":"chain","own":n,"friends":n,"members":n,"tier":null,"relay":bool}`: the chain that answers (every block's members
    serving it: FOLLOWING), once before the first words and again when one of its figures changes during an answer. Counts only.
    With `choose` (round 450) `own` counts this device's members and the owner's own devices' (a given one by the engine's mark, a
    found one by its class), `friends` the friends'; a stranger is never a member (HS-I23).
  - `{"ev":"words","turn":j,"text":"..","n":k,"ms":t}`: words to add at the end of answer j (1 the first turn's answer of this
    head); k the model's words (its tokens) whole in it; t the ms since the turn was taken. One a step, or none when the step's
    bytes are all held back.
  - `{"ev":"retract","n":k,"chars":c}`: the last k words told (c characters as the engine holds them: a `\ufffd` one each) are
    taken back (decision 97's "shown, then taken back"; decision 106 (2)); the right words follow as `words`. It may reach into
    an earlier answer (an outvote after the next turn began: the failure table); the `words` after it carry their own `turn`.
  - `{"ev":"note","kind":"replaced"|"cut"|"relay"}`: `replaced` a member serving the answer was lost and the answer goes on
    (program-spec F17); `cut` the conversation was shortened (chain-spec 23.5; F19); `relay` a member of the chain is reached
    through a relay (F03). H-R3's `redo` is not sent: the `retract` says it, and decision 97 wants no notice of a check.
  - `{"ev":"end","turn":j,"reason":"done"|"stopped"|"cut"|"failed","words":w,"ms":t,"positions":{"used":U,"limit":L}}`, and,
    when the head closes, `"code"`: `closed` (the engine's close or its input's end), `context` (I16: the conversation cannot go
    on in its context; reason `cut`), `not_available` (no holder of a block within MT_BLOCK_PAUSE_MAX_S, or models.status),
    `no_chain` (no member could be joined for the first turn), `lost` (the chain broke and could not be mended: a fourth outvote,
    rows that never came), `start` (a refusal at the start: a switch, the model file, the layout, the room), `internal` (a fault
    of the head). w the answer's words as the head counts them; U the positions the conversation holds after it (the next turn
    starts there). With the open's `record` true (HS-O2 (2a), round 481) an `end` without a code carries `"rec":{..}` last, the answer's
    record (below), unless its steps pass 64 KiB (then none, said on the error stream); an `end` with a code never carries one.
  - `{"ev":"refused","op":"open"|"turn"|"stop"|"close"|"continue"|null,"code":"<C>"}`, with `"field":"<name>"` for `bad_field` and
    `not_built`, and `"positions":{"need":N,"limit":L}` for a turn's `too_long`: the op did nothing (HS-I11). C: `bad_json` (not
    one JSON object, or no string "op": op null), `too_long` (a line over 1 MiB: op null; a turn that cannot fit even after the
    cut: op turn), `unknown_op` (op null), `bad_field`, `wrong_state`, `not_built`.
  - Nothing else. No event carries a member's key, address, port, network, device or kind, nor anything of a check, an exam or
    an outvote (H-R7; decisions 95, 97; P-I28, P-I31): the schema above is the whole of it (HS-I5).
- **What the head does with them** (nothing below changes a row: HS-I7):
  - `open`: checked (the failure table), then MT_BLOCK_LAYOUT, MT_BLOCK_CUTS and MT_BLOCK_TIER set from it (or removed), MT_BLOCK_TAIL from its `tail` when it
    names one (a layer, or `none`; else the environment's is kept: round 383), its
    members made the head's member list, and run_head started (its model loaded on the profile's card setting). With `choose`
    (round 450): `want` first; a block with none given takes its members from its cards at the first turn (chain-spec 19.3c).
  - The first turn (round 402: after the `system` text when the open gives one: `<|im_start|>system\n` + its text +
    `<|im_end|>\n`): the prompt is `resume`'s turns in the chat template (each `<|im_start|>user\n` + user + `<|im_end|>\n<|im_start|>assistant\n<think>\n\n</think>\n\n`
    + answer + `<|im_end|>\n`), then the turn as `mt-block head`'s prompt is made; then the joins (start_block), `chain`, step 0.
  - A later turn: when the answer ends (its end word, `max_words`, or a stop) the head waits for the followers' votes on its
    last steps (2 s at most, as at a last answer's end: round 286; no goodbye), says `end`, and waits for the next op; a turn
    then goes into chain-spec 19.4's path as a turns file's next line would (the same sessions at the next position: CH-I49),
    with 23.4's record, 23.5's cut and 23.6's park. Each answer keeps its own word limit (a replay across turns caps each
    answer by its own).
  - `stop`: the step loop looks at it when a step is resolved: the answer's word limit becomes its words so far, so it ends
    there as at `max_words` (its next turn's text closes it with `<|im_end|>`: 19.4's n_gen case); the step in flight when the
    stop was read is the answer's last (H-R5). A stop that comes as the answer ends on its own is dropped (the `end` says done).
  - `continue` (round 401): the stopped answer's word limit becomes its words so far plus the continue's `max_words`, and the
    step loop goes on with the step that answer would have made next (its last word fed at its next place, the guesses it had):
    no `<|im_end|>`, no user text, no TURN line; `SERVE: the answer of turn %d goes on after %.1f s (continue: at most %d words
    more after its %d) (block-layer-spec 7z)`. Its events: `chain` when a figure changed, `words` with the stopped answer's
    `turn` (`ms` from the continue's arrival), notes, one `end` of that turn: `words` the whole answer's (before and after the
    stop), `reason` done, stopped (it may go on again), or a failure's. The gap behind it is a turn's gap: the members told to
    park in their RAM at the `end` (decision 143) take the state back at its step; the members released by 23.6 after
    MT_BLOCK_PARK_S are joined again in new sessions and the record replayed ahead first (`UNPARKED before the answer of turn
    %d goes on: ...`, the same work as before a turn: the turn path's block is one lambda both call). At the context's end the
    continue is taken: its next step cuts the conversation as any answer's step there (23.5: `note` cut, the next `end`'s used
    below the last); the cut always fits, since the answer's own turn was taken with the first user message and its header
    under the context (HS-I12), so a continue is never `too_long`. With MT_BLOCK_SHORTEN=0 (a lab switch) it ends `end` cut
    `context`, as any answer there.
  - Named (round 401): continuing a resumed conversation's stopped answer (the engine restarted between the stop and the
    continue) was not built in round 401: its resumed answers were closed text (D6), so a resumed head refused a continue in
    READY; it was owed as HS-O5 (an open whose last resumed answer is left open, MT_BLOCK_PREFIX_FILE's way, its words under
    turn 1), and is built since round 954 (mt-block v2.233) as specified here.
    **HS-O5 specified (round 501, G.32 (10); designed before its code; built in round 954, mt-block v2.233: "As built" below):**
    - *The mark:* a `resume` entry may carry NEW `"stopped": true`, only on the last entry: the engine's word that this answer's
      last `end` said `stopped` with no code (program-spec section 64's STOPPED, kept with the history). `false`, null or absent:
      closed, as today. Refused `bad_field` `resume`: a mark not a boolean or null, or on an entry but the last.
    - *The ops after `ready`:* a `turn` closes the stopped answer as today (its text is a closed turn, D6, or its record's); a
      `continue` (round 401's shape, its `max_words` the words more) makes the stopped answer go on as the same answer: with no mark
      it is refused `wrong_state`, as today.
    - *With records that check (HS-O2 (2a)):* the replay goes to the last record's end (its last step cut at its limit is cut again,
      w + 1, as any replay), then the step loop goes on with the step the stopped answer would have made next (its last word fed
      at its next place, the guesses it had: round 401's path); no TURN, no user text, no `<|im_end|>`.
    - *Without (the text path, D6):* the prompt ends with the last answer's text after its assistant header and no `<|im_end|>`
      (MT_BLOCK_PREFIX_FILE's way, `answer_so_far`), and the continue's words follow it.
    - *Its events:* `words` with `turn` 1 (the turns number this head's answers: the continued answer is its first), `ms` from the
      continue's arrival; one `end` of turn 1 whose `words` count the whole answer's (before and after the stop, as round 401's);
      with the open's `record`, its `rec` the whole answer's record (from its first step), as a continued answer's end carries.
    - *Failure cases:* a mark on another entry, or not a boolean: refused `bad_field` `resume`; a continue with no mark: refused
      `wrong_state`; a record that does not check: the text path, said (HS-I33's line); the last answer's text and the continue's
      words over the context: cut by 23.5 at its next step, as any continue (never `too_long`: HS-I12's first turn was under it).
    - **HS-I39:** a continue of a resumed stopped answer goes on from that answer's own end: with records that check, the
      continuation the uninterrupted head writes after its own continue (HS-I31's members of one kind and count); without, the one a
      member gives the text (D6).
    - *Tests (when built):* HP17 an uninterrupted head (records on): turn 1 stopped after its first 12 words, then continue (40
      more) against a head closed after the stop and opened with turn 1 marked stopped with its record, then continue: its words
      the uninterrupted continue's byte for byte, its `end` the same words count and `rec`; HP18 the same without records: the text
      path's continuation, said nothing new; the refusals (a mark on the first of two entries, a mark "yes", a continue after an
      unmarked resume). The selftest's line: the mark's open checks.
    - *The engine's half (program-spec's):* the history keeps an answer's STOPPED state; a resume after a restart marks its last
      entry `"stopped": true` when the person can still continue it, and sends `continue` (not a turn) when the person presses it.
    - *As built (round 954, mt-block v2.233; mt-serve.h's `cont_ok` and `cont_limit`, mt-block.cpp's wait before the first turn):*
      - The mark is `true` and nothing else: `false` and null are taken on any entry (closed, as absent); `true` on an entry but
        the last, or a value of another kind, is refused `bad_field` `resume`. The head keeps the mark from `ready` until its first
        `turn` or `continue`: a turn closes the answer for good, and a continue after that turn's end is round 401's own.
      - The continue is taken in READY only (while the head loads it is refused `wrong_state`, as every op but stop and close). A
        head older than v2.233 does not read the key: it opens the resume as closed text and refuses the continue `wrong_state`. So
        the engine sends the mark only to a head whose `ready` names v2.233 or later.
      - With records that check: the replay runs the last record to its end, and the step loop goes on under the limit round 401
        gives (the words so far less one, and `max_words`). The end's `rec` is the uninterrupted head's but for its `p`, the
        process's number (round 786): 2 on the resumed head, 1 on the first. The spec's "the same `rec`" above reads "the same but
        for `p`". The turn after it has the uninterrupted head's text and record.
      - On the text path the words before the stop are counted by reading the answer's text again as tokens (this head never
        made them), and the end's `words` is that count and the new ones. With the open's `record` its `rec` starts with a cut
        (the steps before the stop are not this head's), as an answer cut mid-way.
      - Two cases the design did not name, both refused `wrong_state` with a line in the head's log, the mark dropped: the
        resume's only entry is the marked one and the open's cut (HS-I12) dropped its text, so there is no answer left to go on;
        and the text with the continue's header is not under the context.
      - The head's log says which way it went: "SERVE: the resume's stopped answer goes on as turn 1 (continue: at most N words
        more after its M; its record replayed to its end | from its text, D6)".
      - The figures (HS-O3) count it as the process's first answer: the resume's and the system text's shares as any first turn,
        no positions, language or tag of a new user text (there is none), and the words before the stop counted again in this
        process's total. No decoy line is written at this wait.
      - A cut record of one turn (round 963, mt-block v2.234; mt-serve.h's pure `units1`): until v2.233 a record made on the
        text path by a conversation of one turn did not check at the next open ("a cut's units": the units' check wanted two
        turns), so that open read the text again (D6); so did any record of a first answer cut from its start by chain-spec
        23.5. Such a record's words hold two "<|im_start|>" (the user's, the assistant's): its units are the first user message
        (F, to the assistant's header) and one unit from there whose answer starts after the header, the same figures the
        process that wrote it held. The next open now says its records check and replays it (HS-O2 (2a)), as for any resume
        whose records check; a turn after it is computed from the record's words, not from the text read again. Its checks
        are in the selftest's `(round 378)` line; HP18's last piece judges "its records check" (written, not run).
      - Its tests as they ran (round 954): HP17 three passes of three and HP18 three of three; HP17b (a whole turn before the
        stopped one) and HP17f (three guesses a step, a fake member) once each; HS19's refusals (a mark on the first of two, a
        mark "yes", a continue after an unmarked resume, a continue after a turn closed the marked answer); the selftest's line,
        11 cases. HP17m, the guesses with a real member, is owed: the head with its guesser did not fit the test PC's free memory.
  - `close`, or its input's end, while an answer streams: a stop, then the conversation's last answer's end (its votes waited
    for 2 s, none once its input is gone; BYE to every member; the zeroing: privacy-spec 5.2b; the end).
- **H-R4 (the members' places kept between turns), decided from what 04.10 and decision 143 give:**
  - At every `end` the head sends T_PARK (chain-spec 25) to every member that said `"park":1` (the star, D 1; MT_BLOCK_PARK_RAM=0
    sends none), upto the next turn's place: each keeps the conversation's state in its RAM with its card's place freed, and
    the next turn's step takes it back with no replay (CH-I69). A member lets it go after MT_BLOCK_PARK_RAM_S (600 s), or sooner
    when its memory runs short (its goodbye).
  - A member that does not park keeps its session until MT_BLOCK_PARK_S (300 s) of waiting, then gets BYE (23.6's PARKED).
  - The next turn after a release: every member joined again in a new session and the record replayed ahead (23.6's UNPARKED:
    the conversation's rows once more on every block, its named cost), then the turn. So a second question pays nothing within
    MT_BLOCK_PARK_RAM_S, and the conversation's rows once after it. The head's own state (its front, heads, tail, MTP layer)
    stays between turns: nothing is computed again on this device.
  - **A park across a restart (HS-O2; specified 28 Nov 2026 before its tests, round 460):**
    - *What a conversation's park is made of:* the members' states (each member's sequence state for its block: in its RAM after
      T_PARK, decision 143, else on its card in its session until MT_BLOCK_PARK_S); the head's own (its front, heads, tail and MTP
      layer, and the record of every step since the conversation's start or its last cut: chain-spec 23.4); and the conversation's
      words (the engine's history, sealed: program-spec 9). A member's process that ends takes its states with it; the head's process
      that ends takes the head's own and ends every member's session (their copies zeroed at the connection's end, CH-I70); the
      history outlives both.
    - *(1) A member's process restarts between two turns* (its program's update, a crash, its owner's restart; its program starts it
      again with the same key file at the same door). The head sees the session's connection end in the gap, no step in flight: its
      member GONE, a loss as a connection that ends mid-answer is; nothing is said to the engine in the gap (the conversation waits for
      its person). At the next turn's step:
      - a block that keeps another member (MT_BLOCK_WANT 2: its follower parked in its RAM or in session) gives the step to it, the
        lead handed over as I7 hands it; nothing is replayed to anyone; the policy joins a spare in the background as for any loss
        (chain-spec 18's feed) (HS-I28);
      - a block whose only member it was meets the step with none: its candidates (the open's members; with `choose` its cards within
        the reach), the restarted member at its address among them, joined in a new session and given the conversation's rows for
        that block before the step (chain-spec 18's feed; every block emptied: 23.6's replay of the record), or, none joining at once,
        23.3's pause, whose last resort waives the loss's bar (CH-I95); none within MT_BLOCK_PAUSE_MAX_S: `end` failed
        `not_available` (HS-I29).
      - *Its cost, named:* the conversation's rows once more on that block alone (the other blocks keep their parks): seconds on a
        card for a context of 2,048 positions.
      - *Not kept across the member's restart, by rule:* a member's parked state is never written to its disk, not even sealed
        (CH-I70 stands): (i) the member's disk is not the asking person's, and a seal's key would have to come back to that same
        member to open the state, so a seal buys nothing but the bytes on another's disk; (ii) a restart is often a new version, a
        new card setting or a new context, whose sequence state cannot be set back (llama_state_seq_set_data needs the same model,
        layers and context); (iii) the drive (no state written at every turn). Handing the parks from the old process to the new
        over the device, with no disk, is not built: both would hold the door's port at once, and a new version's state is not the
        old one's to take.
    - *(2) The head's process restarts* (the engine's restart, head-serve's crash, or the engine closing a waiting head: another
      conversation's turn on this computer, a turn whose parent is not its last answer, 600 s of waiting: program-spec AS-E2). Today a
      new head opens with `resume`, the turns as text: every member joined in a new session and the whole conversation sent as one
      prompt (the rows once more on every block and on the head's own layers); the old head's parks zeroed when its connections ended
      (CH-I70). Its next answer goes on from the text (D6) and may differ from what the old head would have written at a near tie, for
      two reasons: the answers' words read again from their text are not always the words the model wrote (a word cut otherwise, a
      byte of no whole character the channel wrote as U+FFFD), and a conversation computed as one prompt is not the record's shapes
      (I2 needs every step's rows as first sent: a step of several rows moves the numbers, round M251).
      - **(2a) The record kept with the history (HS-O2 (2a), round 481: built, mt-block v2.172; designed in round 460; the shapes made
        exact before the code, the program session's half the engine's history):** the open's `"record": true` asks for it; every `end`
        without a code then carries `"rec":{"v":1,"model":"<32 hex>","from":P,"k":K,"cuts":[..],"steps":[..]}`, the answer's
        record, tokens as decimal integers (`k` since round 490, `cuts` since round 492):
        - `model`: the first 32 hex of SHA-256 over `DNILE-REC1|`, then each block's identity (its file's tensor table, or its layout's
          line) with its first and last layer (`<id>:<first>-<last>;`), then `tail <a>` (the tail's first layer, -1 none): a record of
          another model, split, cuts, layout or tail is never replayed.
        - `from`: the position of the answer's first step: 0 for the conversation's first answer and for a record that starts with
          `{"cut":..}`, else the end of the answer before (the next turn's place).
        - `k` (round 490, G.37 (a)): the head's guesses' count when it wrote the answer, the most guesses one of its steps takes:
          MTP's count in force (MT_BLOCK_MTP's, auto's choice included), else MT_BLOCK_SPEC's, else 0. Optional on reading (an integer
          0-64; the records of v2.172-v2.173 have none: `v` stays 1); written in every record from v2.174.
        - `cuts` (round 491's design, built in round 492; E.17 (b)): the first layers of the head's blocks but the first's, in order
          (MT_BLOCK_CUTS's form; `[]` for one block), whatever its open's cuts were. `model` covers them already; written in clear so a
          head resumed under the open's `"cuts":"choose"` can take the conversation's own slices again (below). Optional on reading (an
          array of at most 7 rising integers above split; the records of v2.172-v2.174 have none); a record whose `cuts` are not that
          shape does not check (its shapes).
        - `p` (round 785, 8q "HS3.3c3b2a as built" (11)): the conversation's process index of the head that wrote the record: 1
          in a process whose open has no `resume`, else 1 + the largest `p` among the resume's records; written only when that
          index is known (an integer 1-1,000,000). Optional on reading (records before v2.206 have none: `v` stays 1); a `p` that is
          not such an integer is not read (the index unknown), the record's replay unchanged. It counts his figures' `h procs`.
        - `steps`, in order from the answer's first step to its last: `[a,t,[d..]]` a step (its guesses d, the guesses kept a, its word
          t; the conversation's first step, the prompt's, `[0,t,[]]`); `[a,t,[d..],w]` the answer's last step when its words were cut at
          its limit (round 340's PL-N1: w of its guesses written, 0 <= w <= a, its word t not written; the next step's place is w + 1
          after its own, not a + 1); `{"u":[..],"ut":0|1,"t":T}` a turn's step (chain-spec 23.4's rows u and ut, and its word T: the
          answer's first); `{"cut":[..]}` first, when the answer's segment starts at a prompt of its own: the kept words of a cut
          inside the answer (chain-spec 23.5: its step 0 follows, `[0,t,[]]`), or (made exact while writing) the prompt of a head that
          read its resume as text, or cut it at the open or at its first turn's taking (round 408): that prompt's words, so a later
          head replays from there and not from words read again.
        - The bound: the steps' JSON text of one answer (its cut included) at most B bytes, the open's `rec_max` (round 494), else
          64 KiB (65,536 bytes); over it no `rec`, and
          `SERVE: the answer of turn J's record is N bytes of steps, over its bound (B): no rec (block-layer-spec 7z, HS-O2 (2a))`
          (counts only); with one, `SERVE: the answer of turn J's record: S steps, N bytes of steps (...)`. NEW MT_BLOCK_TEST_REC_MAX=N (a test switch, named) lowers the bound to N bytes (round 494: to the smaller of N and B). The record is written to the channel
          only: never to the log, the error stream or any disk (HS-I8, HS-I34).
        - *The resume:* each entry may carry its answer's `rec` beside its text, `{"user":..,"answer":..,"rec":{..}}`. The segment is the
          newest resumed turn whose record starts with a cut, else the first; every resumed turn from the segment on must carry a record
          that checks (the turns before it need none: their texts stand, the cut's words hold what the model sees). A record checks
          when: `v` 1; `model` this head's; `from` 0 for the segment's (which starts with a cut, or, for the first resumed turn only, a
          prompt's step `[0,t,[]]`), each later one's the end of the one before (its from plus each step's advance: a prompt's step the
          prompt's positions (the conversation's first prompt: the open's system text and the first user turn, as the first head
          made it; a cut's: its words), a turn's step its rows, a step a + 1, a cut step w + 1); each later one starting with a turn's
          step and the rest plain steps (w on the last only, a at most the guesses, w at most a, the guesses at most `k` when it is given); every token in the vocabulary; no
          step after the answer's end word; the last record's end within the context; at most B bytes of steps each (the bound above; its
          why `over 64 KiB` at B 65,536, else `over its bound (B bytes)`); and the words its
          steps write (a step: its kept guesses then its word, an end word stopping it; a cut step: its w guesses; a prompt's or a
          turn's step: its word) give the answer's text by the channel's rule (each byte that is no part of a whole UTF-8 character one
          U+FFFD): the whole text, or for the segment's record that starts with a cut, its end (the words before the cut stand).
          A cut's words must have the template's units (M1, then each turn's user and assistant headers) for the next cut.
        - *Its replay:* `ready`'s used is the last record's end; at the first turn every member is joined in a new session as at any
          start (23.6's UNPARKED path: no member keeps a conversation's state across the old head's end, CH-I70) and the records go out
          as the replay ahead from step 0 (block-layer-spec 9: up to MT_BLOCK_REPLAY_AHEAD in flight), each step's rows as first sent
          (I2, CH-I63), the prompt the segment's (the conversation's first prompt, or the cut's words), each replayed answer with its
          own word limit (its words less one, so a cut step is cut again) and its words forced to the record's; no event of a replayed
          answer (no `words`, `retract` or `end`: the engine holds those answers already, HS-I32); at the replay's end the turn is
          made by 19.4's rule (its TURN line), and its answer is told as turn 1 (the turns number this head's answers, as today):
          the answer the uninterrupted head writes (HS-I31, members of one kind). `SERVE: the resume's records check: N resumed turns,
          replayed from turn S (K steps, P positions) (block-layer-spec 7z, HS-O2 (2a))` (counts only).
        - *Its count (round 490, G.37 (a), HS-I35):* the uninterrupted head goes on with the count it had when it wrote the newest
          record, so a head whose resume's records check goes on with that record's `k`:
          - under MT_BLOCK_MTP auto, when the newest record's `k` is 1 to kmax (section 7: 7, and each lead's rs - 1), it is the
            count: no choose_k, no timing of the head's own rows; `MTP auto: k K, the resume's newest record's count (of 1-M; block-layer-spec 7z, HS-I35)`;
          - under auto otherwise, choose_k as at any start, its line ending with why the record's count was not taken: `the
            resume's newest record carries no count (a record of v2.172-v2.173)`, `... was written with no guesses`, or `...'s count
            K is over this chain's most (M)`;
          - a count the profile fixes (MT_BLOCK_MTP N, MT_BLOCK_SPEC N, or no guesses) is never changed by a record (the owner's
            setting: a record follows auto's choice, it never overrides a fixed one; decided in round 490). When it is not the newest
            record's `k`: `SERVE: the resume's newest record was written with K guesses a step, this head takes N (its profile's
            count): its answers' steps other shapes, I2 holds within a count (block-layer-spec 7z, HS-I35)`.
          - The replayed steps are the records' own whatever the count (each step's rows as first sent); the count is the live
            steps' only.
        - *A record that does not check:* the text path as today (D6), said on the error stream: `HEAD-SERVE: the resume's record of
          turn N does not check (why): its text read again (D6)`, N the first resumed turn that does not, why one of: its shapes,
          another version, another model, its from (P, the end before Q), no record, its words are not the answer's text, a step after
          the end word, over the context, over 64 KiB, a cut's units, its cuts (under `"cuts":"choose"`, round 492: below) (HS-I33). A resume with no record says nothing new.
        - *An outvote at a replayed step* (a member's rows of a replayed step outvoted): the redo replays the whole record again with
          that member dropped, from the first turn's own step on recomputed: the resumed answers' words stand (they are the record's,
          which the replay forces), and the `retract` takes back only this head's own words (`REDO: the outvoted step N lies in a
          replayed answer ...: the record's words stand ...`). With the ring (a lab switch) its REWIND the same.
        - *Named:* a fixed count other than the records' `k`, and under auto a record of v2.172-v2.173 (no `k`), give the new
          answer's steps other shapes (I2 holds within a count; across counts a word may differ at a near tie, decision 100's rule),
          said ("Its count" above; G.37 (a) built in round 490); the system text is the open's (the engine gives
          the same at every open: a different one is caught only as a record's `from` when two or more turns are resumed); a record
          never crosses a model's change, a layout's or a tail's (its model); the cost is the conversation's rows once more on every
          block and on the head's own layers, as the text path's.
      - **(2b) The members' parks claimed by a new head: rejected.** A new head could take a parked state over only with its own
        state (front, tail, MTP layer, record) kept across its process too: the conversation's state written to the asking device's
        disk beside the history's seal, under a key the head would have to hold; and a member would keep a parked state after its
        session's connection ended (against CH-I70's copy zeroed then), claimable by a ticket: a conversation alive in another's RAM
        with no head. The gain is one replay of the rows at a head's restart. The engine keeping a waiting head longer (past 600 s,
        or two conversations' heads at once) is the program's choice of memory (program-spec AS-E2), not the protocol's.
- **`choose: true` (the head picks its members through the directory): built in round 450** (HS-O1; mt-block v2.163): the open's
  `choose` above, the event `want`, chain-spec 19.3c. v2.141-v2.162 refused it, `{"ev":"refused","op":"open","code":"not_built",
  "field":"choose"}`, as a head with no MT_BLOCK_CARDS still does. The engine's half (program-spec's, owed: E.16 (b)): MT_BLOCK_CARDS
  and MT_BLOCK_FRIENDS in head-serve's environment (the profile's `{data}/D/cards` and `{friends_file}`), the `dir want` of each
  `want` block, and an open with `choose` when the reach should take other devices than this computer's.
- **`reach: "network"` and a `tier`: refused** `not_built` (field `reach`, `tier`): stage B (program-spec 9.1b, 9.7). With
  `mine` and `friends` no speed bar applies; the reach is the engine's choice of members, logged by the head.
- **Refused at the start (one `end` failed `start`, exit 1):** MT_BLOCK_TURNS_FILE, MT_BLOCK_PROMPT_FILE, MT_BLOCK_PREFIX_FILE,
  MT_BLOCK_TURN_GAP_MS (the turns and the gaps are the engine's), MT_BLOCK_JOURNAL and MT_BLOCK_RESUME (a journal's S lines
  carry no turn: 19.4), MT_BLOCK_WRITER, MT_BLOCK_PIPE >= 2, MT_BLOCK_FORCE and MT_BLOCK_EXAM above 0 (19.4's list).
  **The hidden exams of a served conversation (HS-O3)** are designed in docs\plans\hs-o3-design.md (eighth version, round 596,
  on decisions 247, 249 (f), 250, 251, 252, 254, 256 and 258; integrity-spec 9.13), not built. Until HS3.1-HS3.7 are, a served conversation
  draws no decoy and the release profile gives head-serve MT_BLOCK_EXAM=0: a gap in the exams' cover, named, closed before any
  device outside the lab serves (INV-13, decision 224). MT_BLOCK_EXAM stays the lab's one-shot switch, refused here; the served
  exams read NEW MT_BLOCK_EXAM_SHARE (the formula's `E_MAX:E_MIN:N_SMALL:N_BIG:CAL`, CAL one number or the release's table of 40, one a (blocks, uplink class)), MT_BLOCK_BEACON (the release's drand chain
  file), MT_BLOCK_EXAM_SEED_FILE, MT_BLOCK_EXAM_FIGURES and MT_BLOCK_OFFER (its `stop_why`), and use the node's control port for
  its beacon rounds, its `meter` line and `unsend` (link-spec 17). **Every stream of every conversation it serves, the person's
  and a decoy's alike, goes under the link's own control, with no class (decision 254); it names no stream of the person's
  conversation to its node, ever.** The decoy runs in this process between the person's turns, on its contexts, only in his
  pauses, on no device a session of the person's conversation reached in this process (live, parked, released or lost); the
  person's own chooser (its first choice, a replacement, a re-plan, 23.6's rejoin, a cut's new sessions, a spare) skips any device
  holding a decoy's or a reading's session and any network of its strangers, and takes such a device only when it has no other
  candidate at once, after closing that decoy (BYE to all its members) and retiring its project and opening. It writes a decoy's
  and a reading's streams only from its I/O thread, in non-blocking pieces of at most 64 KB, never by the blocking send_by; at his
  op that thread stops only the messages of more than 8 rows and builds `unsend` from its own exact counts. His op is served at once (a decoy step in flight is rolled back, finished through every block, each of
  its forwards at most 8 rows, then by a slot); at his op the head asks its node to `unsend` the decoy's and reading's bytes not
  yet on the wire (but the rest of a begun message of at most 8 rows and a half-sent compressed block), and from his op to his
  answer's `end` it writes no byte of theirs but that step's (control messages under 1 KB aside: T_ENDC, T_WACK, T_PARK, BYE,
  PING, PONG); a decoy caught joining ends as a start that found no chain (BYE), and one left owing its member a prompt's rows (a
  stall: S inside a message, whatever the node discarded) is closed at once with every decoy of its project or opening, as at any
  other mark of the project (a prompt cut by a close, a second reading, a FAIL, a close for the host), none resumed, read again
  or fed to a replacement; a member lost mid-step at his op closes the decoy, and a replacement elsewhere joins and is fed only
  under the stall fit. No event names it (HS-I5): the design's 3.
- **`resume`** (section 9's "from the text alone"; decision D6): the earlier turns as text, read into words again as the first
  prompt: the continuation is the one a member gives that text (I2), and it may differ from what the first head would have
  written at near ties (D6). The resumed turns are the cut's whole turns (23.5): M1 the first user message, a unit each resumed
  turn, the new turn the last unit (each found by its `<|im_start|>`), so a long resumed conversation is cut as one that never
  stopped; its first message and new turn that do not fit: the turn refused `too_long`.
  - **A resume that does not fit (round 408; found by round 402's reading, 27 Nov: a resume longer than the context made `ready`'s
    used pass its limit, HS-I4; and a first turn whose prompt with its resumed turns was not under the context ended the
    conversation, `END: the prompt is N positions, longer than this conversation's context`, its `end` cut `context`, against
    the sentence above, HS-I12 and CH-I21; specified 27 Nov 2026 before its code):** chain-spec 23.5's cut is made where the
    resume does not fit, so a resumed conversation is cut as one that never stopped:
    (1) **at the open, before `ready`,** when the resumed turns' positions with a turn's two more are not under the context: the
    cut with no current turn, B = the context / 2: M1 (the first user message, the system text in it: round 402) and the newest
    whole resumed turns with |M1| + their positions <= B are kept, answer 1 and the older turns dropped (hs::open_cut: the
    smallest m in [2, J] of 23.5 with the turns as units); none fits: M1 alone. Its log's `SHORTENED: D positions dropped, K
    kept (the first user message's F, W newest whole resumed turns) at the open, before ready (block-layer-spec 7z, chain-spec
    23.5)` gives the engine a `note` cut before `ready`; `ready`'s used is K (<= limit: HS-I4);
    (2) **at the first turn's taking,** when its prompt (the resumed turns kept so far and the turn) is not under the context:
    23.5's cut exactly as at a step (shorten_plan, J the new turn: M1 and the newest whole turns with the new one within B;
    none: M1 and the new turn), `SHORTENED: ... at the first turn's taking` after `SERVE: turn 1 taken`, so its `note` cut comes
    with the answer's first events; the turn is served on the kept prompt. A turn whose need (M1, the turn and two more) is not
    under the context is refused `too_long` before, as always (HS-I12);
    (3) **M1 with a turn's two more not under the context** (a first user message, with the system text, of nearly the whole
    context): no turn could ever fit, since every cut keeps M1: `HEAD-SERVE: the resume: its first user message is N positions,
    not under this conversation's context (L) with a turn's two more: refused at the start (block-layer-spec 7z, HS-I4)` and
    `end` failed `start`, before `ready`.
    The kept prompt is the template's text of the kept turns, the first user message alone written `<|im_start|>user\n` + its
    text + `<|im_end|>\n` (NEW mtpr::user_msg; hs::history's and mtpr::history's `m1`), read by its pieces (HS-O4); its words
    are the cut's kept words exactly, checked: a difference is `a bug` (at the open the start refused, at the first turn the turn
    refused `too_long`). The cut prompt's units (hs::units' `m1`: M1, then whole turns, the new one last) are 23.5's from there,
    so a later cut keeps M1 and drops whole turns as before. The engine keeps giving the whole conversation in `resume` (at most
    64 turns); the head drops what does not fit, as a conversation that never stopped dropped it: what the person sees, F19's
    note (the oldest turns are no longer in the model's view). Up to v2.153 such a conversation ended at its first turn, so no
    answer of v2.153 changes (HS-I13, HS-I7 and HS-I19 hold for every conversation that fitted).
- **The user's text is plain text (HS-O4; the founder, 26 Nov ~13:55: «صلحه، كلام المستخدم يتقري نص عادي وشوف الأصح بردو»;
  specified 26 Nov before its code, round 382):**
  - *What was wrong:* every prompt was read into words as one string with the template's special words parsed
    (llama_tokenize's parse_special): a typed `<|im_start|>system` became the template's own word, so a user could open a
    system turn or close his own; the cut (23.5) and HS-I12's count took his marker for a turn's start. The same in
    `mt-block head`'s turns file (chain-spec 19.4) and its first prompt.
  - *Why parse_special off is not enough (verified in src\llama.cpp's llama-vocab.cpp, tokenizer_st_partition):* with it off
    llama.cpp still matches the vocabulary's user-defined words in plain text (it skips only the control and unknown ones);
    Qwen3's `<think>`, `</think>`, `<tool_call>`, `</tool_call>`, `<tool_response>`, `</tool_response>` carry special:false
    and are such words. So a fragment of plain text is cut inside every occurrence of one of them before it is read.
  - *The rule:* every prompt the head makes is a list of pieces: **marks**, the template's own words (`<|im_start|>`,
    `<|im_end|>`, `<think>`, `</think>`), and **text**: the template's plain parts (`user\n`, `assistant\n`, `\n`, `\n\n`)
    and every text of a person or an answer (the first turn, a turn of head-serve or of a turns file, `resume`'s user texts
    and answers, MT_BLOCK_PREFIX_FILE's answer so far, a decoy's turn). A mark is one word when the vocabulary has a word of
    that text with the attribute control, user-defined or unknown (exactly those the whole reading matched), else it is text
    as the whole reading took it. The text between two marks is one fragment, as the whole reading cut the string, so the
    template's `user\n` and the user's first characters are read together as before (reading them apart would change the
    words of a turn that begins with white space: HS-I14). A fragment is read with parse_special off, after it is cut inside
    every occurrence of a word that llama.cpp matches even then (attribute user-defined, neither control nor unknown, holding
    a character other than white space) at the first place inside it where a letter or digit follows another character
    (`<`|`think>`, `</`|`tool_call>`), else after its first character; each piece of a cut fragment is read apart, so no
    special word can form from a person's text. A word of one character, or of white space alone, is left as the vocabulary
    reads it (it marks nothing: named). A mark's LSTRIP or RSTRIP attribute strips the white space beside it as llama.cpp
    does; BOS and EOS where the vocabulary's add_bos and add_eos put them.
  - *A lab prompt file that holds markers on purpose:* MT_BLOCK_PROMPT_FILE's text is a user's text like any other; NEW
    `MT_BLOCK_PROMPT_MARKS=1` (a lab switch, named; no release profile sets it) reads the first prompt as v2.141 did (the whole
    string, its markers the template's words), said in the out file. Told apart by the switch alone, never by the file's content
    (a text that looks like a lab file is a user's). Head-serve refuses MT_BLOCK_PROMPT_FILE at the start already
    (serve_refusal), and an exam ignores it, so the switch cannot reach a served conversation or a decoy.
  - *The check at the start:* before any person's text is read the head reads five fixed samples both ways, the whole reading
    and the pieces (the default turn; a turn that begins with `\n\n` and a space and ends with white space; a resumed turn
    with its answer, then a turn; a turn in Arabic; a later turn's text after an end word and after n_gen): any difference
    refuses the start, `HEAD: the prompt's pieces read this vocabulary otherwise than its whole reading (sample %d): refused
    at the start (block-layer-spec 7z, HS-O4)`, exit 1 (head-serve: `end` failed `start`). It catches a vocabulary whose
    fragment read alone differs from the same fragment inside a whole reading (a metaspace "first" scheme, or any other rule
    of a vocabulary this head was not checked on).
  - *Where:* the first prompt (its words pt; the string, its hash and the journal unchanged), an exam's bait start, head-serve's
    first-turn count and each later turn's count, the turns' cut count and step: all through one reader, NEW
    tools\mt-block\mt-prompt.h (namespace mtpr: the pieces, the template's builders, the cut, the reader); its builders make
    the strings v2.141 made (hs::history, the first prompt, turns::text; the selftest compares them).
  - *Failure cases:* a typed special word's text (plain words, never its word); a half marker (`<|im_`, `im_end|>`: plain,
    as before); a marker formed across a turn's edge with the template's text (cut as any occurrence: the fragment is one);
    a mark the vocabulary has no special word for (text, as the whole reading took it); the start check's difference
    (refused); a turn read into no word (as before: `bad_field` text, or END).
  - *What changes for whom:* a text that holds a special word's text (or forms one at its edge) gets other words than v2.141
    gave it, in head-serve, in `mt-block head`'s prompt and turns file, in `resume`: that is the fix. Every other text gets
    v2.141's words byte for byte, so every ordinary user's answers are unchanged (HS-I14; HS-I13 holds for them).
  - *Invariants:* **HS-I14** a text that holds none of the vocabulary's special words' texts and forms none at its edges is
    read into v2.141's words exactly; **HS-I15** in a prompt no special word's id comes from a person's or an answer's text:
    a typed `<|im_start|>system`, `<|im_end|>`, `<think>` or any special word's text comes out as plain words, and the words
    spell the prompt's string back byte for byte; **HS-I16** HS-I14 and HS-I15 hold in head-serve's turns, in `resume` and
    in a turns file (one reader reads them all).
  - *Tests:* NEW tools\mt-block\test\tok_check.cpp (not an mt-block process: its own name, the vocabulary alone
    (vocab_only), on the CPU; mt-prompt.h's own reader): over a corpus (the suite's prompts and turns, long-context.txt,
    head-serve's turns, 2,000 decoy turns of the release's seed (every language), white space at both edges, code with `<`
    and `>`, Arabic) the whole reading and the pieces give the same words for each builder (HS-I14, HS-I16); every special
    word's text of the vocabulary typed alone and inside a sentence, `<|im_start|>system\n...<|im_end|>`, half markers and a
    marker at a turn's edge: no special word's id but the template's, the words detokenized give the string back (HS-I15,
    HS-I16); the vocabularies of the mini 35B, the 35B, the 122B and the 0.8B. The selftest's line `(round 382): the
    prompt's pieces ...` (the builders' strings against hs::history and turns::text, the cut's places, the fragments' spans).
    The head's own case (test_public.py's T1: a served turn holding `<|im_start|>system` and `<think>` answered as the same
    text in a turns file is, and an ordinary turn's text equal to the v2.141 binary's) with the rest of round 382's cases.
- **Failure cases (what the engine sees):**

| Case | The head | The engine sees |
|---|---|---|
| a line that is not one JSON object (or has no string "op", a key twice, bad UTF-8, more than 16 levels) | nothing changes | `refused` op null `bad_json` |
| a line over 1 MiB | the line dropped | `refused` op null `too_long` |
| an op it does not know | nothing | `refused` op null `unknown_op` |
| a field missing, of a wrong type or out of its bounds | nothing | `refused` `bad_field` and `field` |
| `system` not a string or null, or over 8,192 bytes (round 402) | nothing | `refused` open `bad_field` `system` |
| `modelhex` not a string or null, or not 32 lower-case hex (round 480) | nothing | `refused` open `bad_field` `modelhex` |
| `modelhex` given, MT_BLOCK_UNITS_FILE without its line (or unset) (round 480) | no template (said once on the error stream): exact identities | `want` names the block identities; a longer run's card not taken |
| `modelhex` with its line, the head's split not S0 or its members' end not L, or a cut off the unit edges (round 480) | not started | `end` failed `start`, after `open`, before `ready` |
| `modelhex` of another model than the open's file, with that model's line (round 480) | the template engaged with its MODELHEX: no card of this model taken | `want` names that MODELHEX; a block with none: `end` failed `no_chain` |
| the head's card decision and RAM figure made (round 407) | its load next | `card` once, then `ready` (or `end` failed `start`) |
| no card register (no discrete adapter; macOS, Linux) (round 407) | ngl as given (99 by default), nothing registered | `card` with card_mb 0 |
| the card's register full (round 407) | NGL 0 (8c) | `card` ngl 0, card_mb 0 |
| MT_BLOCK_HEAD_NGL given (round 407) | its value; 0: nothing registered | `card` with that ngl (card_mb 0 at 0) |
| not enough memory for the head (HR-I1), after its card decision (round 407) | not started | `card`, then `end` failed `start` |
| the system text's positions with a turn's two more not under the context (round 402) | not started | `end` failed `start`, after `open`, before `ready` |
| `tail` not a layer, `"none"` or null; at or below the last block's first layer, or above 4095 (round 383) | nothing | `refused` open `bad_field` `tail` |
| `open` twice, a `turn` before `open` or while an answer streams, a `stop` when none streams | nothing | `refused` `wrong_state` |
| a second `turn` while one waits (both sent before `ready`) | the first kept | `refused` turn `wrong_state` |
| `reach: "network"`, a `tier` | nothing | `refused` `not_built` and `field` |
| `choose: true` while the head has no MT_BLOCK_CARDS (round 450) | nothing | `refused` open `not_built` `choose` |
| `choose` not a boolean; with `choose` a block of more than 16 or `members` of another shape; `[]` or an empty block without it (round 450) | nothing | `refused` open `bad_field` (`choose`, `members`) |
| `choose: true` with MT_BLOCK_CANDIDATES or MT_BLOCK_PROBE (round 450) | not started | `end` failed `start`, exit 1 |
| `choose: true` taken (round 450) | its blocks' identities | `want` once, then `card` and `ready` |
| a card outside the reach (a stranger's; a friend's under `mine`) (round 450) | no candidate: never probed, joined or counted; said once a key | nothing |
| a block with no candidate within the reach at its first turn (round 450) | the folder read again within A3's wait (MT_BLOCK_WAIT_S, 60 s) | a card that comes is taken; else `end` failed `no_chain` |
| a candidate whose member is gone (its port closed), shows another key or model, is full or refuses (round 450) | that join GONE with its exclusion; the next candidate joined at once (a spare) | nothing |
| every candidate within the reach full or busy (round 450) | each joined again when its exclusion ends (a full member's 10 s, BUSY's own seconds), within A3's wait (MT_BLOCK_WAIT_S, 60 s) | the words wait; `end` failed `no_chain` if none in time |
| every candidate within the reach refusing for another reason (another key or model) (round 450) | kept out for the conversation; the folder read again within A3's wait | `end` failed `no_chain` unless a new card comes |
| a half-filled chain: one block finds no member at the start (round 450) | its END; every block's members told goodbye | `end` failed `no_chain`, exit 1 |
| a member found by its card lost mid-answer (round 450) | sections 6-7; its replacement from the cards within the reach | `note` replaced; the words go on |
| a slow member found by its card (round 450) | 22.4's faster member promoted; 19.3b's region step (its new cards within the reach only) | nothing |
| a key that leaves the reach mid-conversation (rounds 450, 451) | its card no candidate; its member released at the end of the step that saw it once another member serves its block, the lead too (a checker then takes the step: I21) (HS-I25) | a `chain` when the counts change |
| a key that leaves the reach while its member is its block's last (round 461, E.17 (f)) | released all the same at that step's end; the next step meets a lost member's case: a replacement within the reach, else PAUSED (23.3) | the words stop, then go on; none within MT_BLOCK_PAUSE_MAX_S: `end` failed `not_available` |
| a key that leaves the reach between two turns (round 461) | its member released before the next turn's step (its block's last too) | nothing new (the turn's words, after a pause if none is left) |
| a turn that cannot fit after the cut (the first user message, the turn's words and 2 over the context) | nothing (the conversation as it was) | `refused` turn `too_long` and `positions` |
| a resume whose turns with a turn's two more are not under the context (round 408) | cut at the open (23.5): M1 and the newest whole turns within half the context | `note` cut, then `ready` (used the kept positions) |
| a first turn whose prompt with its resumed turns is not under the context, its need under it (round 408) | cut at the turn's taking (23.5, the new turn the last unit) | `note` cut with the answer's first events, then the answer |
| a resume whose first user message (the system text in it) with a turn's two more is not under the context (round 408) | not started | `end` failed `start`, after `open`, before `ready` |
| a switch refused at the start | not started | `end` failed `start`, exit 1 |
| the model file, the layout or the room refused (run_head's refusals) | not started | `end` failed `start`, after `open`, before `ready` |
| the open's tail outside the model's layers, or not the layout's (round 383) | not started | `end` failed `start`, after `open`, before `ready` |
| no tail named, no MT_BLOCK_TAIL, no layout (round 410) | the default tail L (decision 230) | as with `tail` L |
| no tail named and the last block starts at L, or MT_BLOCK_LOCAL or MT_BLOCK_CMP on (round 410) | no tail, said | as with `tail` `none` |
| the default tail with members started to the model's end (an opener that named no tail) (round 410) | WRONG_MODEL: none joins | `end` failed `no_chain` |
| no member could be joined for the first turn | END | `end` failed `no_chain` |
| a member lost mid-answer, another takes the step | sections 6-7 | `note` replaced; the words go on |
| every member of a block lost, a holder found within MT_BLOCK_PAUSE_MAX_S | PAUSED, RESUMED (chain-spec 23.3) | the words stop, then go on |
| none found | END | `end` failed `not_available` |
| a member's connection ends between two turns (its process restarted, or gone) (round 460, HS-O2) | its member GONE, a loss; nothing in the gap | nothing in the gap |
| the next turn, another member of that block left (round 460) | the step to it from its own state; a spare in the background | the words (HS-I28) |
| the next turn, none left, the member back at its door (round 460) | joined again in a new session, the block's rows given before the step (chain-spec 18), or 23.3's pause | the words after the feed |
| the next turn, none back within MT_BLOCK_PAUSE_MAX_S (round 460) | PAUSED, END | `end` failed `not_available` (HS-I29) |
| the head's process ended between turns (round 460) | its members' parks zeroed at their connections' ends (CH-I70) | a new head with `resume` (D6), or with its records ((2a), round 481) |
| `record` not a boolean or null; a resume entry's `rec` not an object or null (round 481) | nothing | `refused` open `bad_field` (`record`, `resume`) |
| a resume whose records from the segment on check (round 481) | the records replayed ahead in their shapes at the first turn, every member in a new session | `ready` (used the last record's end); no event of a replayed answer; the turn's answer as turn 1 |
| a resumed turn's record that does not check: its shapes, version, model, from, words, end word, context, size, a cut's units (round 481) | the text path (D6), said on the error stream | as a resume without records |
| an answer's record over 64 KiB of steps (round 481) | no record, said | `end` without `rec` |
| an outvote at a replayed step (round 481) | the whole record replayed again without that member; the turn's answer from its first step | `retract` of this head's own words only, then the words |
| a stop or a close while PAUSED | END at once | `end` stopped `not_available` (a stop) or `closed` (a close) |
| an outvote within the answer, or within its 2 s after the last step | REDO (section 7, item 5) | `retract`, then the right words (no note) |
| an outvote after the next turn began | its redo across the turn (23.4) | `retract` into the earlier answer, then that answer's words (its `turn`) and the open answer's; one `end`, the open answer's (named: not in the suite: it needs a follower more than 2 s late) |
| a fourth outvote, rows that never came | END | `end` failed `lost` |
| a turn past the context | the cut (23.5) | `note` cut; the next `end`'s used below the last |
| the context's end with MT_BLOCK_SHORTEN=0 (a lab switch) | END | `end` cut `context` |
| a stop between two steps | at the end of the step in flight | that step's words at most, then `end` stopped (no code) |
| `continue` after an `end` stopped (round 401) | the same answer goes on (no user turn) | `words` of the same turn, one `end` |
| `continue` in NEW, READY (a resumed head too), STREAMING, after an `end` not `stopped`, or with a turn or continue waiting | nothing | `refused` continue `wrong_state` |
| `continue` with `max_words` not an integer of 1 to 65,535 | nothing | `refused` continue `bad_field` `max_words` |
| `continue` after MT_BLOCK_PARK_S of waiting (23.6's release) | the members joined again, the record replayed ahead | the words go on after the replay |
| `continue` at the context's end | the cut (23.5) at its next step | `note` cut; the next `end`'s used below the last |
| `close` or its input's end mid-answer | a stop, the last answer's end, BYE | `end` stopped `closed`, exit 0 |
| the engine killed (its pipes closed) | as its input's end; writes to its output fail and are dropped | nothing (the engine is gone); the process ends |
| its output broken, its input open | as its input's end | nothing |
| its input's end while loading | the process ends at once | exit 0 |

- **Invariants:**
  - **HS-I1** its standard output carries only events, each one whole line of one JSON object, in valid UTF-8.
  - **HS-I2** no listening TCP socket and no command from any socket: its standard input is its only command channel (the I/O
    loop's waker, a UDP socket of 127.0.0.1, only wakes the loop: a datagram's bytes are never read: named).
  - **HS-I3** a stop read by the head ends the answer at the end of the step in flight then: no word of a later step is told;
    `end` stopped follows within that step and the votes' wait (2 s at most); the next turn is served by the same chain.
  - **HS-I4** `ready` and every `end` carry `positions`, used at most limit; after a cut the next `end`'s used is below the
    last one's before it.
  - **HS-I5** every event is the schema's: its fields and their types above, and every string but `words`' text one of its
    listed values (H-R7: no key, address, port, network, device, kind, check, exam or outvote in any).
  - **HS-I6** (P-I17) the answers' text the engine builds (each `words` at the end of its turn's answer, each `retract`
    applied) equals, at every `end`, the head's own text (the answers' bytes, a half character as U+FFFD).
  - **HS-I7** the same turns with the same word limit give the same text as `mt-block head` given them in MT_BLOCK_PROMPT_FILE
    and MT_BLOCK_TURNS_FILE: no row of a step changes (no quality change). (Round 408: max_words N against `mt-block head`'s n_gen
    N - 1: an answer N words in both.)
  - **HS-I8** its log and its standard error hold no word of the conversation (the TEXT line is not written; MT_BLOCK_TOKENS, a
    test switch, aside).
  - **HS-I9** the process ends within 2 s of its input's end (P-I10), except inside a bounded wait of the chain (named: a
    redo's or a park's new sessions, 10 s at most; an EMERGENCY, 5 s; the step in flight).
  - **HS-I10** an `end` with a code is the last event; after an `end` without one, the next events are the next turn's (or a
    late `retract`).
  - **HS-I11** a refused op changes nothing (the state, the chain, the text).
  - **HS-I12** a turn's length never ends a conversation: a turn that could not fit after the cut is refused before anything
    is sent.
  - **HS-I13** without `head-serve` every run is v2.140's (its steps, lines and text).
  - **HS-I17** (round 383) the tail head-serve runs with is its `open`'s when the open names one (a layer or `none`), else
    MT_BLOCK_TAIL's from its environment; the same tail given either way gives the same run (nothing else reads it).
  - **HS-I22** (round 410) with neither (the open names no tail, MT_BLOCK_TAIL unset) and no layout, the tail is L, the model's
    last ordinary layer (decision 230), unless the last block starts at L or a switch a tail refuses is on; that run is the run
    of the same open with `tail` L (HS-I17); `mt-block head` without MT_BLOCK_TAIL is v2.155's (no tail: CH-I51).
  - **HS-I21** (round 408) an answer that ends neither by its end word nor by a stop, a cut or a failure has exactly its turn's
    max_words words (a continued one: its words before the stop and the continue's max_words); a resume of any length gives a
    `ready` whose used is at most its limit, and a first turn whose need fits is served, never ended by the conversation's length
    (HS-I12, CH-I21): the cut keeps M1 and the newest whole turns.
  - **HS-I20** (round 407) every head-serve start that reaches its card decision writes exactly one `card` event, after `open`
    and before `ready` (none after it); its ngl is the ngl its model is loaded with; its card_mb is 0 when its ngl is 0 and when
    no register entry was taken; its fields are the schema's (HS-I5).
  - **HS-I19** (round 402) an open without `system` (absent, null or `""`) gives the prompt v2.151 gave, byte for byte; with one,
    the prompt is that one with the system turn first, its text read as plain text (HS-I15), its positions in `ready`'s used and
    inside the span every cut keeps, and with a turn's two more under the context (else the start is refused).
  - **HS-I18** (round 401) an answer stopped and continued gives the text the same answer gives never stopped when its whole
    words are the same (the continue's `max_words` the unstopped answer's `end` words less the stopped `end`'s words): no row
    of a step changes (HS-I7), and a continue places no user turn (the positions after it are the answer's own). The next turn
    after it is the next turn of that unstopped conversation.
  - **HS-I23** (round 450) with `choose`, a member reached through a card is within the open's reach: under `mine` its card's key is
    this device's or its route says OWN 1, under `friends` also a key of MT_BLOCK_FRIENDS; never a stranger's; it is used only after its
    greeting proves that card's key (I23); no card outside the reach is ever a candidate (no probe, no join, no count).
  - **HS-I24** (round 450) an open without `choose` reads no card: its members, its policy and its lines are v2.162's whatever
    MT_BLOCK_CARDS and MT_BLOCK_FRIENDS hold.
  - **HS-I25** (rounds 450-452) a member whose key leaves the reach is never joined again in the conversation (its key kept out at once), and is released at the
    end of the first step after its departure was read, its lead or not, its block's last too (round 461, E.17 (f): its block then
    pauses for a member within the reach); a departure read between two turns releases it before the next turn's step, so no row of a
    turn taken after its departure reaches it.
  - **HS-I26** (round 450) with `choose`, `want` comes once, before `card`, naming every block of the open in order by the identity
    its cards' field 6 must name, with its first and last layer; none without `choose`; the head sends no `dir want` or `dir drop`.
  - **HS-I27** (round 460, HS-O2) a member's process that restarts between two turns never changes an answer: the next answer is the
    one the uninterrupted conversation writes (members of one kind: its block's rows given in their first shapes, or its follower's
    own state: I2, CH-I65).
  - **HS-I28** (round 460) a block that keeps a member through another's restart replays nothing: the next turn's step goes to that
    member's own state (its park).
  - **HS-I29** (round 460) a restart that leaves a block no member within MT_BLOCK_PAUSE_MAX_S ends the conversation with a code
    (`not_available`), never with another text.
  - **HS-I31** (round 481, HS-O2 (2a)) a head opened with a resume whose records check writes, for its first turn, the answer the
    uninterrupted head writes for that turn (members of one kind; the same guesses' count): every step of the records is replayed with
    its rows as first sent and at its first place (I2, CH-I63, CH-I65), and so is its record of that answer.
  - **HS-I32** (round 481) no event tells a replayed answer: between `ready` and the first turn's `end` every `words` and `retract`
    is the first turn's (turn 1), and no `end` comes but its.
  - **HS-I33** (round 481) a record that does not check changes nothing but the path: the resume is read as text (D6), and it is said.
  - **HS-I34** (round 481; its scope said in rounds 592-596: a record of the person's conversation; a hidden exam's decoy keeps its
    own synthetic record, no word or row of his, in the evidence folder: docs\plans\hs-o3-design.md 3.8) the head writes a record to no disk and no log (HS-I8), only into an `end` on its standard output; an
    answer's record is at most 64 KiB of steps (the open's `rec_max` since round 494), else there is none.
  - **HS-I38** (round 494, G.37 (b)) the head never sends a record over the open's bound nor replays one: a record is sent and checked
    against the same B, and B never takes an `end` line or an open line of one record over the channel's 1 MiB.
  - **HS-I35** (round 490, G.37 (a)) a head under MT_BLOCK_MTP auto whose resume's records check takes the newest record's `k` as its
    guesses' count when it is 1 to its kmax, so HS-I31 holds under auto too; a count fixed by the profile is never changed by a record,
    and every count not taken from a record is said.
  - **HS-I36** (round 491, E.17 (b)) a conversation under `"cuts":"choose"` has one slicing for its life: its newest record's `cuts`
    when they lie on the template, else the one chosen at its first turn; the head never cuts its slices again by itself.
  - **HS-I37** (round 491, E.17 (b)) no node of a first turn's choice lies outside the open's reach (HS-I23 on chain-spec 26.7's runs),
    and the chosen slices tile [split, the members' end), each inside its members' runs, no address in two blocks (CH-I79).
  - **HS-I30** (round 480, E.17 (a)) the template head-serve runs with is the line of the open's `modelhex` in MT_BLOCK_UNITS_FILE when the
    open names one, else the environment's MT_BLOCK_UNITS_MODEL's; with a line, a card is taken for a block only by (MODELHEX, a run on
    the edges that holds the block) and used only after its greeting's block identity matched (CH-I84, I17), and `want` names MODELHEX;
    an open without `modelhex` and an environment without MT_BLOCK_UNITS_MODEL run v2.170's (no template: CH-I85).
- **Named:** the user's words are plain text (HS-O4, settled in round 382: "The user's text is plain text" above); `ms` counts from the turn's arrival; `turn` numbers the answers of this head (a resumed conversation's first new
  answer is 1); without `choose` the reach is logged, not used (the engine chose the members); with it the reach is the head's rule for every
  card (HS-I23).
- **Tests** (tools\mt-block\suite\test_head_serve.py, the engine's side; fake members (the suite's LAB_SUITE_FAKE kind), the
  mini 35B head on the CPU (CUDA_VISIBLE_DEVICES=-1, MT_BLOCK_HEAD_NGL=0), every model process under memguard; the timing
  cases ten passes): HS1 open and ready, and every refusal before `open` (bad_json, unknown_op, wrong_state, bad_field,
  not_built for choose, network and a tier); HS2 three turns: `chain` once, `words`, three `end` done, used rising, each
  member's PARK and UNPARK and one JOIN (decision 143 at each end), the text the plain head's with the same prompt, turns
  file and n_gen (HS-I6, HS-I7); HS3 a stop (a member slowed by MT_BLOCK_DELAY_MS): `end` stopped with no code, at most the
  step in flight's words after the stop, the head's SERVE line within one step, then a turn served (HS-I3; ten passes);
  HS4 bad lines and wrong ops between and during answers, then a turn whose text is the reference's (HS-I11); HS5 its input's
  end between answers: exit 0 within 2 s, the member's session ended (HS-I9; ten passes); HS6 the engine killed mid-answer (a
  stand-in engine process killed hard): the head gone within 2 s, the member's session ended (P-I10; ten passes); HS7 `close`
  mid-answer: `end` stopped `closed`, exit 0 within 2 s (ten passes); HS8 the lead killed by the head's own fault switch
  (MT_BLOCK_TEST_SERVE_FAULTS, a test switch: the head's `pid@step` list) with a follower: `note` replaced, `end` done, the
  text the reference's; HS9 the only member killed, MT_BLOCK_PAUSE_MAX_S=3: `end` failed `not_available`; HS10 MT_BLOCK_CTX
  small: `note` cut, used falling, the conversation going on; a turn too long refused `too_long`, the next served; HS11
  `resume` (its used in `ready`; a cut that drops resumed whole turns; the text against a live run reported, not judged:
  D6); HS12 no TCP listener of its process (HS-I2); HS13 a marker phrase of a turn in no log and not on its standard error,
  no TEXT line (HS-I8); HS14 every case's every line by the schema (HS-I1, HS-I5); HS15 no mt-block process on the card
  (nvidia-smi's compute list), no CUDA device in its log. The selftest's line `(round 378): head-serve's channel ok (...)`
  (the JSON reader's cases, the writer's escapes, the UTF-8 cut, the op checks, the END line's code, the events' exact text,
  the resumed turns' units); tools\mt-block\test\serve_check.cpp: the same pure parts outside mt-block, and `serve_check
  serve`, a stand-in head on the same channel code (no model) for the channel's cases (the program's fake head may use it). Its
  positions are its own count (a string's bytes / 4, no model's words); a resume that leaves a turn no room is cut at the open by
  chain-spec 23.5's rule over that count, as the head's (round 495, G.35 (d): the first user message alone and the newest whole
  resumed turns within half the context; its first user message itself too long: `end` failed `start`); its case S26.
- **The open's tail, its tests (round 383, N8):** the selftest's line `(round 378)` gains the tail's open checks (a layer,
  `"none"`, null and absent taken; a string, a fraction, a bool, a list, the split, the last cut, 0 and 4096 refused `tail`).
  HS17 (test_head_serve.py's HS16 is the selftest's line), tools\mt-block\suite\test_child_contract.py's TL1-TL7: head-serve with the mini 35B's file named and no model loaded
  (each run ends before the load): TL1 every refused tail of the selftest's list sent as an `open`: `refused` open `bad_field`
  `tail` each, the head left in NEW, then `close`: exit 0 within 2 s; TL2 `tail` 999: `end` failed `start`, run_head's
  MT_BLOCK_TAIL line names 999 (the open's value reached run_head); TL3 `tail` 30 with MT_BLOCK_CMP=1: run_head's refusal of a
  tail with MT_BLOCK_CMP; TL4 no `tail`, MT_BLOCK_TAIL=x in the environment: run_head's refusal names x (the fallback); TL5
  `tail` "none", MT_BLOCK_TAIL=x, two blocks and MT_BLOCK_LOCAL=1: the chain's refusal of MT_BLOCK_LOCAL, no MT_BLOCK_TAIL line
  (the open's none won); TL6 `tail` null with MT_BLOCK_TAIL=x: as TL4; TL7 `tail` 30, MT_BLOCK_TAIL=999 and MT_BLOCK_CMP=1: as
  TL3 (the open's value won). The baseline, mt-block v2.142 (D11): TL4, TL5, TL6 and TL7 refused by the environment's
  MT_BLOCK_TAIL (x, x, x, 999), and an open with a bad tail and MT_BLOCK_TAIL=x not refused for its tail. Owed with a model
  head: a served conversation with a tail given by `open`, its words those of the same tail given by MT_BLOCK_TAIL (HS-I17).
- **The default tail, its tests (round 410):** the selftest's line `(round 410)` (default_tail: L above the last block's first
  layer; none when the last block starts at L, with MT_BLOCK_CMP or MT_BLOCK_LOCAL on, or with the layer count unread).
  test_head_serve.py's and test_public.py's opens name `"tail":"none"` (their references are `mt-block head`'s without a tail,
  their fake members serve to the model's end; the engine names the tail in every open too); NEW HS27 (fake members, the mini's
  head on the CPU): an open without `tail` and two fake members started with end 39 (`member <mini> 25 <port> 39`): the error
  stream's `no tail named: the default tail 39`, the log's `HEAD tail: layers 39-39`, a turn `end` done, and the answer equal to
  `mt-block head`'s with MT_BLOCK_TAIL=39 and the same members (HS-I22, HS-I7); HS27b an open without `tail` and a member to the
  model's end: no member joins, `end` failed `no_chain`; HS27c an open without `tail` and MT_BLOCK_TAIL=none in the environment:
  no default line, no `HEAD tail:` line, the answer the plain head's without a tail (the member to the end serves).
  test_child_contract.py's TL1-TL7 are unchanged (each names a tail or sets MT_BLOCK_TAIL).
- **max_words and a long resume, their tests (round 408):** the selftest's line `(round 378)` gains the answer's limit, the open's
  cut, a cut prompt's units and the first user message alone's template (37 checks), and NEW `(round 408)` the builders with the
  first user message alone against hs::history's strings, shorten_plan on a cut prompt's units; the start check reads a seventh
  sample (a resumed prompt with the first user message alone) both ways. test_head_serve.py (fake members, the mini's head on the
  CPU): its plain head's reference takes n_gen max_words - 1 (HS-I7 as amended); NEW HS28 a turn of max_words 40 and one of 1:
  each `end` says 40 and 1 words and the `words` events' n add up to them; HS18 as before (its unstopped answer of 40 words);
  NEW HS26 MT_BLOCK_CTX=256 and a resume of six turns of about 70 positions each: a `note` cut before `ready`, `ready`'s used at
  most 128 and above 0, the log's `at the open, before ready`, then a turn served (`end` done, no code, used at most 256); HS26b
  the same context and a resume whose first user message is about 300 positions: `end` failed `start`, no `ready`, the stderr
  line naming both figures, exit 1; HS26c the same context, a resume of about 120 positions and a first turn of about 90 (its
  need under the context, its prompt not): `ready` used as the resume's (no cut at the open), then `note` cut, the log's `at the
  first turn's taking`, `end` done; and HS26c on v2.153 (mt-block-r407.exe): `end` cut `context` (the fault, written down).
- **`card`, its tests (round 407):** the selftest's line `(round 378)` gains the event's exact text (33 checks), and NEW
  `(round 407)` card_ev_of's figures (ngl 0: card_mb 0 whatever the need; no register entry: 0; registered at 99: the need
  rounded; the RAM part rounded, -1 unread: 0). test_head_serve.py (fake members, the mini's head on the CPU): HS1 takes one `card`
  before `ready` (no other event but refusals); HS14's schema takes `card` (four whole numbers, card_mb 0 when ngl is 0); NEW
  HS25: (a) MT_BLOCK_HEAD_NGL=0 (the suite's): one `card` before `ready`, ngl 0, card_mb 0, ram_mb above 0 and within 52 MB of
  the log's `HEAD room: ... (its part P` (P in GB with one decimal), no `CARD:` line (no register entry), no `card` after `ready`;
  (b) MT_BLOCK_HEAD_NGL unset with MT_BLOCK_CARD_RESERVE_MB=1 and MT_BLOCK_CARD_MARGIN_MB=1000000 (the room below any need: the
  rule takes 0; the reserve given, so nothing is measured or written): one `card` ngl 0, card_mb 0, the log's `its layers on the
  CPU (MT_BLOCK_HEAD_NGL 0 by itself`; on a device without a discrete adapter (b) reads ngl 99, card_mb 0 (no register: said,
  not judged). serve_check's stand-in head writes `card` 0, 0, 0 before its `ready` (S1 takes it). The full register (a 17th
  process) is the selftest's (card_ev_of) and 8c's CB cases, not run here.
- **`system`, its tests (round 402):** the selftest's line `(round 378)` gains the open's system checks (a string, 8,192 bytes,
  null, `""` and absent taken; 8,193 bytes, a number, a list refused `system`; hs::system_text's string), and `(round 382)`'s
  the builders' strings with a system text (mtpr::first's against v2.141's string with the system turn before it); the start
  check reads a sixth sample (a first prompt with a system text) both ways. test_head_serve.py (fake members, the mini's head
  on the CPU): HS22 the system text (holding a typed `<|im_start|>user\n...<|im_end|>` and a marker phrase): `ready`'s used S
  above 0; a turn: its end's used less its words is S more than the same open's without a system; the marker in no log and not
  on the error stream (HS-I8); HS23 `resume` with the system text against the same resume without it: `ready`'s used S more,
  the SERVE line's first user message S more positions; with MT_BLOCK_CTX small a turn's cut: `note` cut, the conversation goes
  on (the system inside the kept span); HS24 the refusals: 8,193 bytes and a number refused `system`, then 8,192 bytes taken
  under MT_BLOCK_CTX 4096 (`ready`, its used under its limit); HS24b the same 8,192 bytes under the context of 2,048: `end`
  failed `start` and no `ready`, the stderr line naming both figures, exit 1. HS2 as before (no system: HS-I19's bytes). tok_check's eighth builder (the text as the system text): run owed.
- **`continue`, its tests (round 401):** the selftest's line `(round 378)` gains the continue's checks (taken absent, null and
  1 to 65,535; 0, 65,536, a fraction and a string refused `max_words`; the refusal's exact text). test_head_serve.py (fake
  members, the mini's head on the CPU): HS18 a turn of max_words 40 stopped after its fifth `words`, then `continue` with the
  unstopped answer's `end` words less the stopped `end`'s (that answer from another head of the same open and turn): the
  words after it under turn 1, one `end` (done, its words the unstopped one's), the whole text the unstopped answer's, no TURN
  line after the stop, the SERVE line said; then a second turn: its text the plain head's for both turns (HS-I18, HS-I7);
  HS19 the refusals: continue before `open` and in READY, in READY after `open` with `resume`, while streaming, after an `end`
  done, with `max_words` 0, twice at once (the second refused), and a stop, continue, stop, continue (both taken); HS20
  continue after 23.6's release (MT_BLOCK_PARK_RAM=0, MT_BLOCK_PARK_S=1, a 3 s wait): `PARKED`, then `UNPARKED before the
  answer of turn 1 goes on`, the text as HS18's; HS21 MT_BLOCK_CTX=160: a turn of max_words 400 stopped early, continued
  with 200 words: a `note` cut after the continue, `end` done with used below the last `end`'s, then a turn served. HS14's
  schema takes `continue` as a refused op. serve_check's stand-in head goes on with its words on a continue too.
- **`choose`, its tests (round 450; NEW tools\mt-block\suite\test_choose.py; the mini's head on the CPU, every process with
  CUDA_VISIBLE_DEVICES=-1 and memguard's guard; a member's card written by itself (MT_BLOCK_CARD_OUT, MT_BLOCK_CARD_D 8, the head's
  MT_BLOCK_CARD_DMIN 8) and copied into the head's folder; an own device's `.route` written beside its card with OWN 1; a card whose
  member must never be touched carries a `.route` to the case's counting listener, so a probe or a join would be counted):** the
  selftest's line `(round 450)` (the reach's classes and what each reach takes; chain_parse's empty group only for `choose`; the
  `want` event's text) and `(round 378)`'s `choose` opens (none given, null, `[]`, one block of two given, two blocks none given:
  taken; `[[]]` without choose, a member list of another type, a block count off the cuts: refused); HC1 the cards alone, real members
  of the mini on the CPU (MT_BLOCK_NGL 0): A with the head's own key file (this device's), B with its own key and its route's OWN 1
  (own); `choose`, no member, reach `mine`, tail none: `want` before `card` (one block, 25-39, the identity of A's card), `chain` own 2
  friends 0 members 2, `end` done, the answer the plain head's with A given (HS-I7); HC2 reach `mine` (fake members): A, F (a
  friend's key, in the head's MT_BLOCK_FRIENDS) and S (a stranger's, its route to the counting listener): A alone joined (own 1,
  members 1), F and S said not a candidate, F's log no JOIN of this head, S's listener 0 connections, the text the fake reference;
  HC3 the same folder, reach `friends`: A and F joined (own 1 friends 1), S's listener 0; HC4 a failing candidate replaced: reach
  `friends`, X a friend's member that is private and names no one in its file (it refuses this head as a full member), fastest
  (MT_BLOCK_FAKE_MS 5): X among the first two joined, refused, the third joined at once in its place, two members, the text the
  reference; HC5 no card within the reach (only S's, MT_BLOCK_WAIT_S 3): `end` failed `no_chain`, S's listener 0, exit 1; HC6 an
  empty folder at the turn and A's card copied into it 2 s later: A joined, `end` done; HC7 a half-filled chain (cuts 32; block 1 A1's
  card, block 2 only a stranger's, MT_BLOCK_WAIT_S 3): `end` failed `no_chain`, A1's session ended, exit 1; HC8 the lead lost mid-answer
  (the head's fault switch at step 12; A, F and B within `friends`, S not): `note` replaced, its replacement from the cards, S's
  listener 0, `end` done, the text the reference; HC9 a friend taken out of the head's friends file mid-answer: the REACH line, that
  member released (round 451: also when it leads and the only other member is the checker), another within the reach serving, the
  departed member joined once only and said REACH once (round 452), the text the reference; HC11 HC9 with the friend's card renamed `.card.gone` at
  the same moment (as the node takes a friends' entry out of the view): the REACH line, the release, the text the reference; HC10 the
  measure on v2.162 (mt-block-r422b.exe): HC1's
  open refused `not_built` `choose` (written down); an open with members given and no `choose` while MT_BLOCK_CARDS names HC2's folder:
  no CARD line, the given member alone (HS-I24); HC12 (added before its first run) a card whose member is gone (own by its route): tried
  at the start, "could not connect", this device's member alone serving. Round 461 (E.17): HC13 a REVOKE under `mine` (an own device's
  route rewritten with OWN 0 mid-answer, its member B and this device's A both serving): the REACH line for B ("is a friend's now" or "a
  stranger's"), its release, B joined once, `end` done, the text the reference (E.17 (e)); HC14 two turns under `choose` (A and B within
  the reach): a REPLAN line before turn 2, both answers the plain head's with a turns file (E.17 (g)); HC15 the only member, a friend's,
  taken out of the friends file mid-answer while no other card is within the reach, this device's card copied in 1.5 s later: REACH, its
  RELEASE as its block's last, PAUSED then RESUMED, this device's member joined, `end` done, the text the reference (E.17 (f)); HC16 a
  friend taken out of the friends file between two turns (this device's member serving beside it): "RELEASE before turn 2" for the
  friend before the head's TURN 2 line, no step line of the friend after it, `end` done, both answers the reference's (E.17 (f)). Round 480 (E.17 (a), real members of the mini on the CPU under a real units template
  made by tools\release\dn_units.py, U 5 from 25 to 40: units.txt's line `MODELHEX 5 25 40`, every member given MT_BLOCK_UNITS_FILE and
  MT_BLOCK_UNITS_MODEL as the profile's member role will be, head-serve MT_BLOCK_UNITS_FILE only): HC17 a chain of three blocks (cuts 30,
  35), blocks 1 and 3 given this computer's members of runs 25-29 and 35-39, block 2 none, the only card that of a member of the run 25-34
  (this device's key), the open's `modelhex` the template's: the UNITS line, `want` naming MODELHEX with 25-29, 30-34 and 35-39, that card
  taken for block 2 (its CARD line) and its member serving the slice 30-34, `end` done, the text the plain head's on the same members with
  both variables (MT_BLOCK_CUTS 30,35); HC18 the same open without `modelhex`: no template (its UNITS line), `want` naming the block
  identities, the card not taken, `end` failed `no_chain`; HC17b the same with `modelhex` another model's whose line units.txt holds:
  `want` naming that MODELHEX, no card taken, `end` failed `no_chain`; HC17c the refusals: `modelhex` in upper case and of 31 characters
  each `refused` open `bad_field` `modelhex` (nothing loaded), then a valid open whose cuts are 32 (off the edges): `end` failed
  `start`, exit 1.
- **HS-O2's tests (round 460; NEW tools\mt-block\suite\test_restart.py; the mini's head on the CPU; a member restarted as its program
  restarts it, the same key file at the same port):** HP1 (fake members) the only member parked in its RAM, killed in the gap and started
  again: the next turn `end` done, the restarted member joined, the two answers the uninterrupted run's (the plain head with a turns file)
  (HS-I27); HP2 HP1 with MT_BLOCK_PARK_RAM=0; HP3 two members of one block (MT_BLOCK_WANT 2), the lead killed in the gap and not started
  again: the follower joined no second time and unparked, no UNPARKED line, the answers the uninterrupted run's (HS-I28); HP4 HP1 on real
  members of the mini on the CPU (HS-I27 on real states); HP5 the only member killed in the gap, not started again, MT_BLOCK_PAUSE_MAX_S 3:
  `end` failed `not_available`, its last event, exit 1 (HS-I29); HP6 (written down, not judged) the head's restart on real members: a head
  closed after turn 1 and a new one opened with `resume` and turn 2, its second answer against the uninterrupted head's, the old head's
  parked state at its connection's end. (2a)'s, round 481 (real members of the mini on the CPU unless said; T3 "And what does a
  firewall add to that?", T4 "Give one example."; every head with `record` true): HP7 the uninterrupted head's three answers and records
  against a head closed after turn 1 and opened with turn 1's record (its `ready` used turn 1's end, its answer 2 and its record of it
  the uninterrupted head's byte for byte), and one closed after turn 2 and opened with both records (answer 3 and its record the same):
  HS-I31; HP8 the text path, said, for a record of another model, a gap in `from` (one more), a step that does not give the answer's text
  (a word changed), a broken record (a step that is a string), a record over 64 KiB of steps (padded), each its line naming the turn and
  why; and an entry whose `rec` is a string: `refused` open `bad_field` `resume`; HP9 a record across a cut (MT_BLOCK_CTX 160, four
  turns: the uninterrupted head's answer 3 cut, its record starting with the cut; a head opened with turns 1-3 and their records replays
  from the cut and writes answer 4 and its record as the uninterrupted head did); HP10 no event of a replayed answer in HP7's and HP9's
  resumed heads (HS-I32); HP7b (a fake member) MT_BLOCK_TEST_REC_MAX 100: an `end` without `rec`, the line said; HP12 the measure, written
  down (fake members, the head's own layers on the CPU): a conversation near 2,048 positions (four turns of 480 words), with MT_BLOCK_MTP 3
  and without guesses: each answer's steps, its record's bytes, bytes a step, the total, and the resume's open line it makes.
  Round 490 (G.37 (a), HS-I35; a real member of the mini on the CPU with MT_BLOCK_RS 8; every head MT_BLOCK_RS 8): HP15 the uninterrupted
  head under MT_BLOCK_MTP auto with no p (`MTP auto: k 2`, its records' `k` 2) against a head opened with turn 1's record under auto
  with MT_BLOCK_MTP_P 0.01 (choose_k alone would take 1): its line `k 2, the resume's newest record's count`, its answer 2 and its record
  of it the uninterrupted head's byte for byte (with `k` 2); HP15b (written down) the same resume under a fixed MT_BLOCK_MTP 3: the
  line `written with 2 guesses a step, this head takes 3`, its answer 2 against the uninterrupted one; HP15c (written down) under auto
  with p 0.01 and turn 1's record with its `k` taken out (a v2.172-v2.173 record): the records check, `k 1 ... carries no count`, its
  answer 2 against the uninterrupted one; HP15old (written down, `--old-exe`) HP15's resumed head on v2.173: its count and answer 2.
  Round 494 (G.37 (b), HS-I38; a fake member): HP16 with MT_BLOCK_TEST_REC_MAX 200 and the open's `rec_max` 65,536 an answer's
  record over 200 bytes is not sent (its line names the bound 200); with `rec_max` 131,072 and no test switch, the same answer's
  record is sent; opens with `rec_max` 65,535, 917,505, "x" and 1.5 refused `bad_field` `rec_max`. The selftest's line `(round 494)`:
  the open's rec_max taken and refused, the bound's choice (the open's, the test switch's lower), a record over 64 KiB checked under
  B 131,072 and its why under each bound.
- **As built and run (rounds 480-482, 28 Nov 2026; tools\mt-block\patches\r480-spec.py, r480-block.py, r480-suite.py, r480-suite2.py,
  r480-suite3.py, r481-spec.py, r481-block.py, r481-suite.py, r482-block.py, r482-suite.py, r482-suite2.py, r482-suite3.py, this file; NEW
  experiments\r480-run.py, r480-units.py, r480-compile-check.ps1, r482-regress.py; the profile's half, written and not applied:
  r481-profile.py):** round 480: mt-block v2.171 (the open's modelhex names the units template's model), llama.cpp-mt-r278b\mt-block-r480.exe
  (82D5DC30..), results\r480-r489\r480\serve_check-r480.exe (546A030C..). A real template of the mini made by tools\release\dn_units.py
  (cut U 5 from 25, check: 3 units; units.txt's line `026c59eb.. 5 25 40`); real members of the mini on the CPU, each with both
  variables: HC17c, HC18, HC17b PASS and HC17x written down in run 1 (the plain head on an exact member of 30-34 and no template gave the
  template chain's 148 characters byte for byte: a slice of a longer run on a real member computes as the block's own run, block-layer-spec
  8d, first on real states); HC17 FAIL there by the test's configuration (its member C had this device's key, which block 1's given member
  holds too: chain-spec 26.13's guard by key kept it out, "is block 1's member already"; two runs of one device holding a unit twice is what
  units-spec 1 refuses), PASS in run 2 with C another of the owner's devices (its own key, its route OWN 1): the card of the run 25-34 taken
  for block 30-34 by MODELHEX, its slice served, the text the plain head's with both variables. Named, decision 148's guard: a device's two
  members (one device key) serve two blocks of one head only when the engine gives both. Round 481: mt-block v2.172 (mt-block-r481.exe,
  9AF7BD46..; serve_check-r481.exe 091D855D..): its patch had put two statements behind its own comment (hs_tell's told text: every `words`
  of v2.172 carried the answer's whole text so far; and `mt-block head`'s MT_BLOCK_PROMPT_MARKS), seen in its run 1 (HP7 FAIL), never used
  again. Round 482: mt-block v2.173 (mt-block-r482.exe, B728E612..) restores both. Its runs: run 1 HP7, HP8, HP9, HP10, HP7b 5 of 5 on a
  real member (HP7: answers 2 and 3 of heads resumed with one and two records, and their records, the uninterrupted head's byte for byte;
  HP8: the five text paths, each said with its turn and why, and a string rec refused; HP9: MT_BLOCK_CTX 160, the records of turns 3 and 5
  starting with a cut, a head resumed with turns 1-3 replayed from turn 3's cut of 54 words and wrote answer 4 and its record as the
  uninterrupted head; HP10: only turn 1's events after ready; HP7b: the bound said, no rec); run 2 HP12, the figures (fake members, four
  answers of 480 words, 2,003 positions, no cut): without guesses 13.1 to 13.4 bytes a step, the four records 25,828 bytes, their resume's
  open line 33,894 bytes; with MT_BLOCK_MTP 3 (on a fake member no guess is ever kept: one word a step, the most a step with three guesses)
  24.7 to 24.8 bytes a step, 47,718 bytes, 55,853 bytes; on a real member with MT_BLOCK_MTP 3 (HP14's records) 2.6 to 3.5 words a step,
  24 to 38 bytes a step (its turn's step among them), 9 to 12 bytes a word. Run 3a: HP13 PASS on a real member with MTP 3 (answer 1's last
  step `[3,864,[760,8997,26731],2]`, cut at w 2 of a 3; a park's replay gave both answers of the uninterrupted head), and on v2.170
  (mt-block-r466.exe, written down) the same park's answer 2 differed from its own uninterrupted one from its first character: chain-spec
  23.4's fault seen before its mend; HP14 PASS (records with 72 guesses, 48 kept, a cut step: answer 3 and its record the uninterrupted
  head's); the regression HP1-HP5, HP11, TR1, SH1, PK1, PK2, HC14 PASS, HP6 as before; run 3b test_head_serve.py 27 of 27 (all but
  the timing cases and HS26c; HS14's 1,586 lines on the schema, no `rec` without the open's record). Decided while writing (delegated): a turn's
  step carries its word t and the answer's last step cut at its limit its w (the design's shapes made exact: the word and the place a
  replay needs); a head whose first prompt is not the conversation's first records it as a cut, so a later head replays from there
  instead of reading text again; the segment from the newest cut, the records before it not needed; an outvote at a replayed step redone
  from the first turn's own step (the record's words stand); the bound's line says its bound (MT_BLOCK_TEST_REC_MAX lowers it).
- **As built and run (rounds 460, 461 and 467, 28 Nov 2026; tools\mt-block\patches\r460-spec.py, r461-spec.py, r461-block.py, this file;
  NEW tools\mt-block\suite\test_restart.py, test_choose.py's HC13-HC16, experiments\r460-run.py):** round 460 built nothing: its runs
  showed the design's member half on the code as it was. HP1-HP5 on v2.166 (results\r460-r479\r460\run1; HP5's exit judgement a fault of
  the test: run_head's own exit after an answer's END is 0, mended) and 5 of 5 on v2.167 (r461\run2). The two paths, both seen: the pause's
  last resort waiving the restarted key's bar for a loss (HP1, HP2; HP4 in run 1), and the policy's replacement once that bar ran out (HP4 in
  run 2, a real member's longer restart: "to replace a lost member", EMERGENCY's wait for its catch-up); each join gave the record in its
  shapes ("the conversation so far (99 rows, 41 messages)"), and the answers were the uninterrupted run's on real members (282 characters,
  both runs). HP3: a follower kept its park and served with no second join (HS-I28). HP6, written down: on one short conversation a
  resumed head's second answer was the uninterrupted head's (D6 did not show there). HP11 (round 467, a chain of two blocks, block 2's
  member restarted; results\r460-r479\r467\run1 on v2.170): PASS: block 1's member kept its park (no second join, one UNPARK), block 2's
  restarted member was joined by the pause's last resort with block 2's rows alone ("99 rows, 41 messages"), the answers the uninterrupted
  chain's (336 characters). A figure for the cost: HP4's 99 rows on the CPU took the restarted real member 1.4 s to take (the 2,048
  positions' "seconds on a card" above is an estimate, not measured). Round 461: mt-block v2.167 (llama.cpp-mt-r278b\mt-block-r461.exe,
  SHA-256 569FB92CF2D0333D999E81B3AB38CFBCA9DCC2AAF43C6E606FE59C20DED10F2E): test_choose.py HC1-HC16 16 of 16 (r461\run1). Decided while
  writing (delegated): the departed last member released (the person's reach over an answer's pause); the turn path's read of the cards at
  the turn, the gap reading none; (2a) designed, not built (the reasons above); (2b) rejected.
- **As built and run (rounds 450-452, 27 Nov 2026; tools\mt-block\patches\r450-spec.py, r450-block.py, r451-spec.py, r451-block.py,
  r452-spec.py, r452-block.py, this file; NEW tools\mt-block\suite\test_choose.py, experiments\r450-run.py, experiments\r450-regress.py;
  experiments\r378-build.ps1 -Only mt-block and r407-serve-check-build.ps1):** mt-block v2.163 (round 450: head-serve's choose),
  llama.cpp-mt-r278b\mt-block-r450.exe (1E089A99.., superseded before any case: its selftest only) and mt-block-r450b.exe (B26AC650..,
  the friends pass added before its cases); v2.164 (round 451: a member outside the reach released, its lead too), mt-block-r451.exe
  (6FF27890..); v2.165 (round 452: a key outside the reach kept out), mt-block-r452.exe (E48193B8..); results\r450-r459\r450\
  serve_check-r450.exe (73C63AC1..). In the code: hs::Open::choose, open_check's shapes, hs::WantBlock, ev_want, Serve::want;
  reach_class_of, reach_takes, reach_name, release_now_of (pure); chain_parse's empty_ok; in run_head hs_choose and hs_reach, friends_look
  at the start and at each read, the want event before the card decision, MT_BLOCK_CARDS read under head-serve only with choose, 26.7
  never under head-serve; read_cards' friends pass and gate (REACH, the departed key kept out by kx_set), Cand::reach_cls, the CARD
  line's class; the lambdas read_cards to join_best moved before start_block unchanged, NEW start_pick; start_block's steps for a block
  with no member given; block_notice's release of a member outside the reach (HMem::reach_out); 19.3's choice and 19.5's re-plan on for
  choose; hs_look's counts by class; run_head_serve's two refusals. Verified: each binary's selftest (115 lines, none WRONG, "(round 450)"
  ok; serve_check's 38 checks); test_choose.py HC1-HC12, run 4 on v2.165 (results\r450-r459\r452\run4): 12 of 12 (HC1 with real members of the mini on the CPU, its answer the plain head's; HC2-HC12 with fake members, each text its reference's; runs 2 and 3 found the faults below); the regression on
  v2.165 (results\r450-r459\r452\regress1): run_suite.py DC1, DC2, DC4, UN3b, UN3d, CS2, CS5, RG1 8 of 8, test_head_serve.py HS1, HS2, HS8, HS27 with HS12-HS15 8 of 8, the stand-in's S1 and S14 2 of 2. Found by the runs and mended in the next round: round 450's HC9 and HC11 (the
  departed friend led and the other member was the checker: no release; round 451), round 451's HC9 (the departed friend joined again
  as a replacement; round 452); two faults of the test (the reference's stray bytes, the joins counted by their reason) mended before
  run 3. Decided while writing (delegated): the engine alone wants (the reasons above); the card wait is A3's MT_BLOCK_WAIT_S, no new
  variable; W members are joined at once, not one after the other; a probe that said no free place is tried in its turn; the chooser
  runs for choose whatever MT_BLOCK_CHOOSE says; a departed member is released at once, its lead too, and its key kept out for the
  conversation. NOT VERIFIED: a served conversation on mt-node's real view (two devices, the friends' path of directory-spec 10.11, the
  engine's `dir want`): owed with the program's half; under a units template (the release gives none: a block finds only members whose
  run is exactly that block); the 19.5 re-plan of a choose conversation across turns; HS-I25 for a key whose route's OWN goes (a REVOKE).
- **As built and run (rounds 407-410, 27 Nov 2026; tools\mt-block\patches\r407-block.py, r408-block.py, r409-block.py,
  r410-block.py, the suite's r407-tests.py, r408-tests.py, r410-tests.py; experiments\r378-build.ps1 -Only mt-block and NEW
  experiments\r407-serve-check-build.ps1):** mt-block v2.153 (round 407: head-serve's card event), llama.cpp-mt-r278b\mt-block-r407.exe,
  14DBBEFA..; v2.154 (round 408: max_words exactly, a long resume cut), mt-block-r408.exe, 16AEBBC3..; v2.155 (round 409:
  MT_BLOCK_CPU_ONLY, the card left wholly), mt-block-r409.exe, 187FC146..; v2.156 (round 410: the default tail), mt-block-r410.exe,
  F86157FE..; results\r407\serve_check-r407.exe and results\r408\serve_check-r408.exe. Verified: each binary's selftest (105 to 108
  lines, none WRONG; `(round 378)` 33 and 37 checks; the lines `(round 407)` to `(round 410)` ok); on v2.156, test_head_serve.py's
  HS1, HS2 (with HS12, HS13, HS15), HS4, HS8, HS11, HS18, HS25, HS26, HS26b, HS26c, HS27, HS27b, HS27c, HS28 and HS14, 18 of 18, and
  the stand-in's S1, S2, S4, S8, S14 on serve_check-r408, 5 of 5 (one pass each, fake members, the mini's head on the CPU); HS26c's
  open and turn on v2.153 ended `end` cut `context` (the fault round 408 mends); CB4's hidden-card half (8c) 3 of 3. Decided while
  writing (delegated): the card event comes before the RAM check's verdict, so a start refused for memory still says where the head
  would have put itself; the cut at the open is made only when the resumed turns leave a turn no room (a turn's two more: round
  402's bound), so a resume that fits is read as before; a resume's kept prompt is checked word for word against the cut's kept
  words; the default tail is head-serve's alone (`mt-block head` is the lab's comparisons' head). NOT VERIFIED: CB4 with the card
  visible (owed: the towers' training holds the card); a served conversation with the default tail on real members; a long resume
  on real members; tok_check's run of the first user message alone's builder (the start check's seventh sample reads it at every
  start of a head).
- **As built and run (round 383, 26 Nov 2026: mt-block v2.143, llama.cpp-mt-r278b\mt-block-r383.exe, 89b29ee8.., by
  experiments\r378-build.ps1; tools\mt-block\patches\r383-code.py):** in mt-serve.h NEW TAIL_ENV and TAIL_NONE, Open::tail,
  open_check's `tail` (after `cuts`, so the last cut is known), the selftest's eight refused tails and five taken ones (round
  378's line: 30 checks); mt-serve.h's four -Wmisleading-indentation lines braced (g++ 13.3 -Wall -Wextra: none left, four
  before); in run_head_serve MT_BLOCK_TAIL set from the open's tail and its error-stream line. Verified: TL1-TL7 and the
  v2.142 baseline, 12 of 12, no model loaded (results\r383\cc-run2); the channel's cases on serve_check built with this
  mt-serve.h, S1-S8 and S14 9 of 9 with round 378's figures (results\r383\hs-stub). NOT VERIFIED: a served conversation
  with the open's tail (a model head: owed).

- **As built (26 Nov 2026: mt-block v2.141 (round 378: head-serve), llama.cpp-mt-r278b\mt-block-r378b.exe by
  experiments\r378-build.ps1 (r370-build.ps1's cl line: the fake member's define, monocypher, the UTF-8 manifest; its first build
  mt-block-r378.exe had a fault found before any run, the end hook taking a park's replayed answer for the open one: moved to
  results\r378\superseded); tools\mt-block\patches\r378-spec.py, r378-head-serve.py, r378-asbuilt.py):** NEW tools\mt-block\mt-serve.h
  (namespace hs: the JSON reader and writer, utf8_cut, cp_count, open_check, turn_check, history, units, first_need, end_code, the
  events' builders, Serve (take_stdio, the reader thread, the queue of checked ops, the writer), selftest); in mt-block.cpp g_hs,
  Engine::ev's hand-over of its END and SHORTENED lines, start_block's and pause_wait's ends at a stop or a close, run_head's
  first-turn wait after the warm-up and its resumed prompt, the resumed turns' units, nstop(), tok_put, hs_back, hs_tell,
  hs_look, the resolve hook (the words, the notes, the stop, the end, T_PARK, the wait for the next op with 23.6's release at
  MT_BLOCK_PARK_S), the last answer's votes' wait none once its input is gone, no TEXT line, serve_refusal, run_head_serve,
  main's `head-serve`, the selftest's line `(round 378): head-serve's channel ok (29 checks ...)`. NEW
  tools\mt-block\test\serve_check.cpp (`serve_check selftest`; `serve_check serve`, the stand-in head) and
  tools\mt-block\suite\test_head_serve.py. Decided while writing (delegated): (1) `ready` before the joins (the joins read the
  first turn's words); (2) T_PARK at every `end`, decision 143's rule (its cost a copy out and back each turn); (3) the
  votes' 2 s wait before every `end`, with no goodbye; (4) a refused `open` leaves the head in NEW for another; (5) the
  words' `n` counts the words whose end is told, a held-back half character waits for its word; (6) a stop that crosses
  the answer's own end is dropped. Verified: serve_check's selftest and the channel's cases on its stand-in head (S1-S8,
  S14: 9 of 9, the timing ones ten passes). NOT VERIFIED: anything on mt-block-r378b itself (its selftest and HS1-HS15):
  no mt-block process may start while the towers session's guard runs (it stops the training).

## 8. A member's side
- **Load:** check the room first (I9). Compute the model hash (section 5). Warm up with one batch of 512 random rows before saying ready. Refuse with figures.
- **The door (I20):**
  - accept, HELLO, PING and control run on their own thread, with the slot table under its own lock.
  - Nothing at the door waits for the model.
  - RESET is lazy: the session's sequence is cleared inside its next turn on the model.
- **Sessions:**
  - Up to 4, each with its own sequence.
  - Turns on the model come in the order asked (fair).
  - Every message is checked (I10): pos0 against the session's end before it is queued.
  - Deadlines per message, in and out (I14). An idle limit (120 s; PING every 30 s).
- **Batching** stays off by default, and before it is turned on:
  - a batch that fails is retried job by job, so one session's bad message never ends another;
  - turns are counted in rows, not messages;
  - a batch's shape must not break I2. Sessions batched together are not bit-identical to the same sessions alone, so a member that batches must say so in its kind.
- **Chunking is on** (the founder's decision D4, 14 Nov: a word may change where the meaning stays).
  - A message longer than 64 rows is decoded 64 rows at a time, each chunk in its own turn on the model, so another session's step waits at most one chunk.
  - The size is fixed and never chosen by load. Every member of a kind computes in the same shapes, so same-kind answers stay bit-identical (I2, I15).
  - The size is part of the member's kind ("chunks 64"). MT_BLOCK_CHUNK=0 turns it off, as another kind.
  - Round 180's finding stands: a chunked member moves near ties against an unchunked one. That is why they are two kinds.
- **A repeated STEP (the audit of 19 Nov, finding 22; network-core-plan 4.6: a step sent again is answered with the same
  result and never computed twice):**
  - *What a repeat is:* a STEP of the star (a session not chained) whose pos0 and n are those of the session's last step,
    which ends at the session's end (pos0 + n = its end), and whose rows are that step's (BLAKE2b-256 of the rows; the old
    hash taken from the session's input vector, which still holds them, before the new rows are read: no copy of the rows
    and no hash on any other step).
  - *Its answer:* the answer the session still holds: its output vector, untouched since that step's answer was sent. It is
    sent as any answer (its tag, its signed vote over the same chain and hash, its line's bytes); nothing is computed and
    the sequence's state is not touched. Log: `REPEAT session %d: message %u (pos %d, %u rows) is its last step again:
    answered with the answer it computed, not computed twice (network-core-plan 4.6)`.
  - *Not a repeat:* a STEP at an earlier position (the session went past it: a rollback, computed as before; in a chain a
    REWIND's business), a STEP with other rows at the same place (a refused guess's correction), a session's first STEP, a
    STEP after a RESET.
  - *Computed again as before (named):* a member that batches (MT_BLOCK_BATCH=1: its batches' shapes can make a second
    computation differ from the first; its kind says "batches" already), a member under a test cheat (MT_BLOCK_CHEAT: its
    answer changed after the compute), a chained session (chain-spec 17.4 rule 4 drops a repeat there).
  - *Why the answer is the same as a second computation by default:* every sequence has its own KV stream (llama's
    kv_unified off), so rolling back the last step frees that stream's last cells and a second decode takes the same cells
    in the same shapes; the recurrent state comes back from round 214's snapshot. The copy is therefore what a second
    computation gives, without the work. Only one step back is kept: the last one.
  - *P1:* the copy is the session's own output vector (locked in RAM, Z-I7), zeroed with the session at its end; a RESET now
    zeroes the input and output vectors too (the conversation's last rows were left in them until the next step).
  - **REP-I1:** a session's repeated last step is never computed twice, and its answer is byte-identical to the first one.
  - *Tests:* the selftest's line; the suite's RP1 (the suite's own v2 client, no head: R at 0, R again, R2 at 0, R again, R
    again; the four answers to R byte-identical, R2's other, two REPEAT lines).
  - *As built (19 Nov: mt-block v2.114 (the audit's finding 22), llama.cpp-mt-r278b\mt-block-r-audit-22.exe;
    tools\mt-block\patches\r-audit-22-repeat.py, r-audit-22-suite.py; its tests owed):* `repeat_of_last` (pure) on the
    header; the old rows' BLAKE2b-256 only for a candidate, before the new rows are read into the same locked vector; the
    new rows' after their tag. The answer's comp_ms is the time actually spent (about 0: no compute) and its queue the
    member's; steps_done counts it as before (the test switches count it). Named: the star's head of today never sends a
    session its last step twice (its redo starts new sessions; the pipeline's resend, MT_BLOCK_PIPE >= 2, off, sends rows
    the session went past), so this guards a repeat from another head, a later head or a fault, and changes nothing in a run
    of today's head.
- **BYE** when its owner closes it.
- **It gives way to its owner's programs (round 284; work order 14, open item A.2; the founder: the network never
  dictates what a member does on its own device):**
  - *Why:* when the owner's own program needs the card (a game, an editor), Windows moves part of the member's memory
    from the card to RAM and every step slows (round 122: 500-600 MB moved in ~10 s, the speed halved), or the owner's
    program lacks room; and when the owner's programs need RAM, the PC pages to its disk (16 Nov: the drive's crash).
    Nobody noticed: the heads saw a slow member, the owner a slow game.
  - *The watch:* every 2 s the member reads its own process's memory on the card and in RAM for the card (Windows'
    counters "GPU Process Memory": dedicated and shared), and the system's free RAM. Its floor: its shared memory right
    after its warm-up (some is always there).
  - *Its states:* WHOLE; SQUEEZED (its shared memory 100 MB or more above its floor, two readings in a row: Windows has
    moved part of it out); TIGHT (the system's free RAM under 2 GB).
  - *Giving way, each step only when needed:*
    1. SQUEEZED or TIGHT: no new session (HELLO_OK "free" 0 and "giving_way" 1; a join refused "giving way to its
       owner"); the sessions it has go on, their answers' times telling their heads how slow it is (I7 moves them);
    2. SQUEEZED or TIGHT for 30 s: it says goodbye to every session between two steps (BYE: its heads take over at once
       from their followers, M14 and C0), computes no step after it and 0.5 s later ends every connection (each
       session zeroed, privacy P1); idle, its memory is free for Windows to give the owner;
    3. WHOLE for 60 s: it takes sessions again (no flapping: the owner's program may come back).
  - "Stop now" from its owner (the app; today its window closed) works at once, always (member-offer-spec).
  - *Never:* it touches no program of its owner's, never hides how slow it is, never holds the card the owner needs.
  - *Failure cases:* the counters unreadable (another system, no right): the free RAM alone (TIGHT only), said at the
    start; a squeeze under 30 s: no new session only; the readings jump (one stray reading): two in a row needed, 60 s
    whole to come back.
  - *Invariants:* (G1) SQUEEZED or TIGHT: no new session; (G2) 30 s of it: no session left within one step after;
    (G3) back only after 60 s WHOLE.
  - *Tests (the suite, cases G1-G3, MT_BLOCK_TEST_SQUEEZE=file: the readings say squeezed while that file exists, a
    test switch, named):* G1 a squeeze:
    a new join refused "giving way", the head's running session goes on; G2 30 s of it: BYE to the head, the head takes
    over from its follower, its text the reference's; G3 the squeeze over: after 60 s joins taken again. And G4, owed to
    a real card (overnight): a program that takes the card (tools\card-hog, or a native one) beside a card member.
- **Places, shares and the idle limit (capacity-spec A1, A2, A7; plan 05's round 05.1; specified 17 Nov, not yet built):**
  - *A place's states* (capacity-spec 3 without A8's preemption, which is 05.4's): FREE -> HELD at a join (t_msg and
    t_step = now) -> HELD renewed (any message sets t_msg; a STEP sets t_step too) -> FREE when: no message for 120 s
    (the rule before), or no STEP for L (L = 120 s; 30 s while FULL; round 340: while under load, below), or BYE, or a
    deadline (I14), or the connection reset, or its place taken back (I17's takeover, A8; round 340).
  - *FULL* (the member's own state): every place held AND a join refused within the last 60 s (`S.t_refused`).
  - *Under load, for the idle limit (round 340, decision 180 (7); mt-block v2.133):* L is 30 s while a join was refused
    for want of a place within the last 60 s (every place was held at that refusal), whether or not a place freed since:
    FULL latched for its minute, the "under load" A9 reads too (capacity-spec 3b). With FULL itself the first idle place
    to end made the member not full and every other idle place's limit went back to 120 s: which places ended depended on
    which session looked first (round 338's P2: one of two). A5's difficulty keeps FULL.
  - *An idle place* ends by the member's T_BYE (0 bytes; tagged when the session is, I23) and a log line `IDLE session
    %d: no STEP for %.0f s (limit %.0f s%s) (capacity-spec A1)` (", under load: a join refused N s ago"; ", the member is
    full" before round 340), then the connection closes.
    The head takes it as a member that left on purpose: no fault, no doubling. A head that keeps a conversation across
    questions (the program's) joins again at the next question and replays its journal (I2): the text exact.
  - *The places:* MT_BLOCK_PLACES (1-8; default 4, the number before; out of range or not a number: clamped, said).
    The arrays keep a compile-time maximum MEMBER_SEQS_MAX = 8; every loop runs to the number in use. At its start the
    member measures what a place costs (the core plan's E-06): the card's dedicated memory, else the process's private
    bytes, before and after making its context, and prints `PLACES %d: %d positions a place, %.0f MB a place
    (measured: card|process)` (-1 MB when it cannot read either). The offer (05.2) sets the number later.
  - *The share per network block (A2):* at a join the member counts its held places by the head's network, the TCP
    peer's /24 (IPv4) or /48 (IPv6); more than 4 from one network (decision 109 (1)): ERROR(BUSY) `over this member's
    share for one network (4 places): come back after 30 s (capacity-spec A2)` (E_BUSY = 8, defined before and now
    sent). A loopback peer (127.0.0.0/8, ::1) is "the link" and has no share: every head through mt-node's forwarded
    TCP arrives from 127.0.0.1, so the share by network waits for the link to tell the member its partner's network
    (a named shortcut; the hook is plan 02's: a line on mt-node's control port naming a forwarded connection's
    partner). The share per identity is I17's (one place a conversation; by key, MT_BLOCK_PER_HEAD).
  - *The head on BUSY:* the member gone as NO_ROOM, the candidate kept out for the seconds after "come back after"
    (30 s when absent): never a fault (I19's doubling is for faults).
  - *A7:* a session's positions are bounded by the context (2048 a place today; POS_OUT_OF_RANGE beyond), below the
    spec's 8,192; when plan 04's B.18 raises the context, MT_BLOCK_PROMPT_MAX (8192) bounds a session's prompt at the
    member.
  - *Failure cases:* a head that PINGs and never steps: BYE, the place FREE within 1 s more; the person reads a long
    answer (no question for 3 minutes): the member's BYE, the head joins again and replays; a full member held by idle
    heads: idle places end 30 s after their STEP; five heads from one /24: the fifth gets BUSY and tries another
    candidate.
  - *Invariants:* C-I1 (capacity-spec 5) for STEP-less places; **CAP-I8** a place held without a STEP for longer than
    L + 1 s does not exist; **CAP-I9** no network block (as the member sees it) holds more than 4 places at a member;
    **CAP-I10** a BUSY or an idle BYE never counts as a fault at the head (no FLAP, no doubling).
- **The room at the largest batch (open item A.19 (a), the founder 18 Nov 01:27: "the network must be smart enough to
  choose the split and the devices right and never fall"; specified 18 Nov with plan 05's round 05.1):**
  - *Why:* on the night of 17-18 Nov the lab chain's servers (llama.cpp's RPC servers, not this member) loaded their
    share, then died at the first answer: their working memory for the batch they were sent was never counted (round 164
    on the friend's card, 311d on his RAM).
  - *The rule:* a member's room counts its working memory for the largest message it will be sent (512 rows: I16), not
    only its weights. The member's own test (integrity-spec 10.3) already sends itself a whole 512-row message first,
    through the session's own path (its chunks, its copies), before "MEMBER ready" (round 06.2 replaced round 175's
    warm-up with it); and the context's compute buffers are reserved for a 512-row batch when it is made. So a member
    that cannot hold its work fails before it serves, never at a head's first answer.
  - *Failing it offers less, never stops:* a failure for room (its share does not fit the card, its context cannot be
    made, the warm-up's decode is refused) frees what it loaded and tries again with less: first fewer of its layers on
    the card (half each time; then none: the processor), then fewer places (half each time, down to one); each try is one
    line, "MEMBER room: <why>, with L layers on the card and P places: it tries again with L' and P' (open item A.19
    (a))". With nothing smaller left: "MEMBER refused: ..." and exit 3 (round 170's "refused: it does not fit now"). A
    NaN, a zeroing refused or a crash is a fault, not room: it does not start (OWN-I3). The card it then fills is its own
    to say in its card (field 8, its measures; field 4 the block it holds whole): a head chooses from those (A.19 (d),
    plan 04.6).
  - *Failure cases:* a member that batches (MT_BLOCK_BATCH) does not try again (its worker holds the first context:
    refused, exit 3, named); the card's counters unreadable (the measure only, not the ladder: a refused allocation is
    seen either way).
  - *Invariant:* **CAP-I16** (named CAP-I14 until round 584: capacity-spec's join proof holds that name) a member says
    "ready" only after its own 512-row message went through the path its
    sessions use, with the places and layers it then offers.
  - *Tests:* P6 a CPU member with MT_BLOCK_TEST_ROOM_FAIL=1 (a test switch: its first try ends as if the room were short)
    and MT_BLOCK_PLACES=4: one "MEMBER room" line, then ready with 2 places (free 2); P6b with 9: refused, exit 3.
- **As built, the two paragraphs above (18 Nov: mt-block v2.42 (plan 05.1), llama.cpp-mt-r278b\mt-block-r05-1.exe;
  tools\mt-block\patches\r05-1-places.py and r05-1-suite.py; experiments\r05-1-build.ps1; its tests owed: P1-P6b, F2, F3,
  F5 and the whole suite).** As specified, with these named:
  - *Two numbers of places:* `g_places_ctx`, the places the context was made for (MT_BLOCK_PLACES), and `g_places`, the
    places offered now (at most the context's; plan 05.2's offer lowers it without remaking the context). A join takes a
    place only while fewer than g_places are held; HELLO_OK's and the card's "free" is g_places less those held; the
    pipeline's spare sequences follow the context's places. The arrays hold MEMBER_SEQS_MAX = 8.
  - *The measure:* "PLACES n: s positions a place, M MB a place (the context T MB in all, its fixed part included;
    measured: card|process)": M is T / n, so it holds the context's fixed part (its compute buffers) spread over the
    places; the suite's P5 therefore compares what one more place costs (from 1 to 2 and from 2 to 4) rather than M
    (a departure from the plan's wording, which compared M). Off the card: Windows' private bytes; Linux and macOS the
    resident bytes (named). On the card the reading waits 1 s (its counters lag).
  - *The idle wait:* the next message is waited for with poll in slices of 1 s; once something came, its header is read
    whole (no header is cut between slices). The line "IDLE session %d: no STEP for %.0f s (limit %.0f s[, the member is
    full]) (capacity-spec A1)"; the BYE is tagged when the session is. The no-STEP limit is checked before the
    no-message limit, so with both at 120 s an idle place always gets its BYE.
  - *The share:* the join's peer address by getpeername; the network kept with the place; "JOIN refused (BUSY): its
    network N holds 4 places here" in the member's log. The head: "said ERROR BUSY: ..." (gone as NO_ROOM, exclusion 4),
    then "step k: member m (port p) is busy: kept out for S s, as it said (capacity-spec A2; not a fault: CAP-I10)".
  - *The room's ladder:* as specified; the backends are loaded once a process (load() may run again); with fewer layers
    on the card, round 170's room check (member_fits) scales the file's size by the share of the block's layers asked
    for the card (LLAMA_MT_PART_LAYERS gives the block's length before the first load). A refused call of the own test
    counts as room only when its code is DECODE_FAILED (or no rows came); anything else is a fault.
  - *Not built:* A7's MT_BLOCK_PROMPT_MAX (the context, 2,048 a place, bounds a session below 8,192: it waits for plan
    04's B.18); the share by the link's partner (plan 02's hook: every head through the link is "link" today).
- **Loading the model: no mmap (decision 200; specified and built 21 Nov: mt-block v2.138):**
  - Every model load in mt-block (the member's and the head's load(), the writer's) reads the tensors this process
    holds: llama's load mode none. It never maps the whole file.
  - The one exception is MT_BLOCK_SHARE_WEIGHTS=1 (round 259; a lab arrangement, named as one): several members of one
    device read one part file. There the load mode is mmap, so they share one copy of its pages, with no repack, as
    before.
  - Why: a process that maps a file larger than what it holds has the whole file counted against the device's
    memory. Round M253: the 35B mapped on this PC took the free memory from 19.4 GB to 1.3 GB in 11 s, and the
    watchdog stopped it.
  - The numbers computed do not change (round 264b): a member's kind and its own test stay as they were.
  - Round 170's room check already counts a non-sharing member's own copy (need = the block's share of the file),
    so it needs no change. *(Round 413: true of a share on the card only. A member with no layer on its card, and one whose
    experts stay on the CPU, passed that check at once; the next paragraph is their check.)*
- **A member's share in its device's memory (round 413; open item A.19 (b), the founder 18 Nov 01:27: "never fall, whatever
  each person's hardware"; the guide's section 2, rounds 311-311c: "a mapped model share is still memory"; specified 27 Nov
  2026 before its code; mt-block v2.157):**
  - *Why:* round 170's room check (member_fits) weighs a share against the card's free memory only. A member with no layer on
    its card (a CPU member, MT_BLOCK_CPU_ONLY, or a card the process cannot see) and one whose experts stay on the CPU
    (MT_BLOCK_EXPERTS_CPU, the default) passed it at once ("a CPU member maps its file: the system pages it as it needs",
    true before decision 200). Since decision 200 such a member reads its share into its own memory (load mode none), and with
    MT_BLOCK_SHARE_WEIGHTS=1 maps it: either way its pages are the device's memory. A share that did not fit was loaded and
    pushed the device into paging; 14b's watch then gives places back, but the weights are not a place.
  - *The rule:* before each load of 8's ladder, a member reckons what its share holds in this device's memory, from its file's
    tensor table: with no layer on the card (ngl 0, no card device in the process, or macOS, whose card shares the memory),
    every tensor of its file (what the load reads: LLAMA_MT_PART_LAYERS makes the others optional, and a present one is still
    loaded); with layers on the card, the tensors llama keeps on the CPU: the experts while MT_BLOCK_EXPERTS_CPU is not 0, the
    token embedding, and every layer below the card's (llama's rule: a layer L is on the card when L >= the file's block count
    + 1 - ngl; the output with any layer on the card). Needed: that share, less what of it is in memory already, plus its
    context and work's margin (MT_BLOCK_MEM_MARGIN_GB, round 170's 0.8), plus 2 GB kept for its owner's programs (round 284's
    TIGHT: a member that would start under it gives way at once); against the device's free memory now (mt_host_free_gb:
    Windows' available memory, the Mac's free and inactive pages, Linux's free pages; MT_BLOCK_TEST_FREE_MB a test switch,
    named, as the head's). *In memory already:* only with MT_BLOCK_SHARE_WEIGHTS=1 (the mapped pages are shared; a read copy
    is the process's own): macOS and Linux, the file's resident pages (round 178's mt_file_resident_gb); Windows, the whole
    share when another live process of this device holds the same file's share marker, a named section
    `Local\DeepNile.share.<16 hex>` (FNV-1a 64 of the file's absolute path in lower case, its size and its write time) that a
    sharing member makes at its first check and holds for its life; else none.
  - *Short:* no load. `MEMBER refused: its share does not fit this device's memory now (needs %.1f GB: its share %.1f GB, %.1f
    GB of it in memory already, its context's margin %.1f GB, %.1f GB kept for its owner's programs; %.1f GB free) (open item
    A.19 (b))` and exit 3 at once: fewer layers on the card put more of the share in memory and fewer places leave the weights
    as they are, so 8's ladder does not try again. *Fits:* `MEMBER memory (RAM): its share %.1f GB (%.1f GB of it in memory
    already: <how>), its context's margin %.1f GB, %.1f GB kept: %.1f GB needed, %.1f GB free (open item A.19 (b))`, then the
    card's check as before. GB here are 1024 MB, as the head's room line.
  - *Not checked, as before:* MT_BLOCK_RPC (the share is another device's), a fake member (no load). *(Round 466, the child contract's
    N6: MT_BLOCK_MEM_CHECK is read no more. Its 0 turned both checks off, and a guard is never turned off (decision 181 (3);
    release-profile-spec's RP-I9); no test or script set it. Its test: MF1, a real member with MT_BLOCK_TEST_FREE_MB=500 and
    MT_BLOCK_MEM_CHECK=0 refused at its start with exit 3, where v2.169 loaded it. As built and run: mt-block v2.170,
    llama.cpp-mt-r278b\mt-block-r466.exe, SHA-256 8602773D8BD0DAC2340014637557B8C71C2E3F08C9E905707E817D6C31809168: MF1 PASS (exit 3 in
    under a second; on v2.169 the member loaded and was ready: written down) and CH19 PASS with no "not built yet" line and one FORMING
    line in its head's log (results\r460-r479\r466\run1). The profile's rows are tools\mt-block\patches\r466-profile.py's (the manager's).)*
  - *Failure cases:* the file's tensor table unreadable (no figure: said, the check passes; the load then fails as before); the free
    figure unreadable (passes, said); the share marker not made (Windows: counted as no other holder: the whole share needed);
    another holder ending while this member loads (its pages may go: named; 14b's watch acts if the device pages); the MTP layer's
    tensors are counted though a member's load may skip them (a small over-count, named); on macOS and Linux a shared resident
    page the system also counts as free is subtracted twice (the lab's arrangement only, named); a head on the same device mapping
    the same file makes no marker (the member counts its share whole: an over-count, named).
  - **CAP-I15** (round 413): a member never starts a load whose share in its device's memory, less what of it is there already,
    with its context's margin and 2 GB kept, exceeds the device's free memory.
  - *Tests:* the selftest's line `(round 413)` (the fit's sum and verdict, an unread free figure passing; which tensors stay on the
    CPU at ngl 0, 99 and 4 with the experts on the CPU or not; the marker's name: its prefix, 16 hex, one name for two spellings
    of a path's case); experiments\r413-ram-fit.py with real members of the mini (models\r260-35b-mini-k16-mtp.gguf, a whole
    file of 3.9 GB: every tensor loaded), CUDA_VISIBLE_DEVICES=-1: MR1 MT_BLOCK_TEST_FREE_MB=2000: the refusal line, exit 3, no
    load (no "MEMBER ready", under 15 s); MR2 the same member without the switch: its RAM line (its share about 3.6 GB, none in
    memory already), MEMBER ready; MR3 two members of the mini with MT_BLOCK_SHARE_WEIGHTS=1 one after the other: the second's
    line says its share is in memory already (another holder of this file's share marker), both ready.
- **Keeping the card awake (decision 90; plan 07's 07.12; open item D.10, work order 10; specified and built 18 Nov:
  mt-block v2.56, its tests owed):** a waiting card drops its clocks and its next step runs ~20-25% slower after an 80 ms
  wait (rounds 126-129); the lab chain's head has LLAMA_MT_WAKE, the block server's member had nothing.
  - **MT_BLOCK_KEEP_WARM** (default 1 on a card member, 0 on a CPU member, a fake member or one on an RPC device; not
    MT_BLOCK_WARM, the start's warm-up). Plan 05's offer turns it off through its named hook `keep_warm` (the offer
    file's `"keep_warm": false`: the owner's "less power"; read at the start and at every change of the offer).
  - **States:** RESTING (no STEP for 3 s) and WARM (a STEP within 3 s). In WARM, 2 ms after a step's compute, a helper
    thread runs a 256 x 256 f16 product, again and again, on a **second backend instance** of the member's card (the
    first GPU device, as the kind's "dev" names it), its own stream and its own 512 KB, until a STEP comes; the STEP's
    compute waits for the product under way (~0.2 ms: rounds 127-128): a counter of the steps begun (all sessions) and
    a busy flag, both atomic (the helper sets busy, then looks at the counter; a step raises the counter, then waits
    while busy: one of the two always sees the other).
  - Failure cases: no second backend instance, or its 512 KB not allocated (the card full: 07.13): no helper, one line;
    a failed product: the helper stops for the process, one line. **KW-I1** the helper never touches the member's
    context or buffers (its own instance, its own tensors); **KW-I2** RESTING within 3 s of the last STEP.
  - NEW head test switch **MT_BLOCK_TEST_STEP_GAP_MS** (a test switch, named): the head waits that long before each STEP
    after the first (KW1's 80 ms).
  - Tests (experiments\r07-12-keep-warm.ps1, a card member of 25-39, a head on the CPU (MT_BLOCK_HEAD_NGL 0) with the gap
    80 and MT_BLOCK_PARTS 1, the switch flipped by the offer between runs): KW1 the PARTS comp with KEEP_WARM 1 is 15% or
    more below with 0 (the median of 256 steps), ten alternated pairs; KW2 the texts equal byte for byte; KW3 3 s after
    an answer the card's SM clock (nvidia-smi, once a second) is back at rest; KW4 the whole suite as before. KW1 and
    KW3 are timing tests: ten passes, nothing beside them.
  - **As built:** tools\mt-block\patches\r07-12-keep-warm.py (`struct KeepWarm`, its start after the member's room is
    settled, the step path's begin and end, the offer's hook, the head's gap); the member prints `KEEP_WARM: on (...)`
    or why not, and at each session's end `KEEP_WARM: <n> products, <m> steps waited for one`. The 2 ms are waited by
    yielding (Windows' Sleep is 15.6 ms coarse).

## 8b. Entries of repeated beginnings (27.3; plan 05's round 05.11; specified and built 18 Nov: mt-block v2.47, its tests owed)
- **Why (the founder's 27.3, 11 Nov):** a protocol of the network's own refers to what a device already holds. Most of
  it is done elsewhere (weights never sent: LINE-I1; the conversation's state at the member: only new rows cross; the
  computation by name: the lab chain's graph hash; the ring: 04.4). Left: the state of a published opening (the app's
  system prompt, a common document) computed once and kept by members, so the first word comes sooner. Not the answer's
  speed.
- **Which openings:** only those a model release lists (05.9's targets, `custom.deepnile.openings`: token ids; until
  then MT_BLOCK_OPENINGS_FILE, a JSON list of token-id lists, a named stand-in), n a multiple of 64 (the chunk: the rows
  after the entry start where they would start without it) and at most 512 (one message); never a user's own words (an
  entry made from them would let another head learn, by a faster first word, that someone asked the same: a timing
  channel: PFX-I3 is the honest head's rule).
- **The messages (as built: smaller than the plan's draft):** the head's join HELLO says `"open_n":n` when its prompt
  begins with a listed opening (n below the prompt's length). **Nothing else changes on the wire:** the head sends the
  same messages to every member, from message 0, entry or not, so the votes' chains (integrity-spec 6c), the evidence
  and the tags are untouched. The plan's `"open"` and `"open_have"` are not built: the head need not know whether a
  member holds an entry, since it sends the same rows either way (named).
- **At the member (MT_BLOCK_OPENINGS=K, 0-4 entries; 0 by default, off: a decision of this round until PF1 shows the
  texts the same):** at a session's first STEP (pos0 0, n rows or more) from a head that said open_n = n, with chunks on
  (n a multiple of the chunk), no pipeline copies and no batching, the member hashes the rows of positions 0..n-1 as
  received (SHA-256 of their float32 bytes: the entry's **name**, so a member names only rows it received: PFX-I2).
  *Used:* an entry of that name and n: its state (attention cells and the recurrent state, llama_memory_seq_cp from the
  entry's own sequence) copied into the session's sequence, its kept answer rows given for 0..n-1, the rest of the
  message computed from position n ("OPENING used n=N (entry k)"). *Made:* none: the message is computed as always and,
  after the chunk that ends at position n, the session's state is copied into an entry's sequence; its answer rows for
  0..n-1 are kept ("OPENING made n=N (entry k)"). The bytes answered are the same either way: the entry was computed by
  the same member in the same chunks (its kind is deterministic: KIND-I1).
- **Room:** entries live in their own sequences after the places' and the spares' (the context holds K more
  sequences); the least used is replaced and zeroed first (privacy-spec P1, though its content is public); a context
  made again (member-offer-spec 14) holds none.
- **The head reads its prompt before it joins its first members** (the prompt's block moved up unchanged), so the
  members given at its start hear open_n (and an exact est_kb, member-offer-spec 16).
- **Failure cases:** the member restarted (no entry: made again); an entry of another kind (each member's own: never
  shared); a hostile head that says open_n with other rows (its entry is under its own rows' name: nobody else's is
  touched); an opening of a length not a multiple of 64 or above 512 (the head's loader refuses it: "OPENINGS: an
  opening of N tokens refused: ..."); open_n not a multiple of the member's chunk, a chunk of 0, pipeline copies, a
  batching member (the entry is neither used nor made: the message computed as always); every entry being made at
  once (computed as always).
- **Invariants:** **PFX-I1** a text with an entry equals the text without it, byte for byte (the quality rule: any
  difference stops the work and goes to the founder); **PFX-I2** a member never uses an entry for rows whose hash is not
  its name; **PFX-I3** an honest head says open_n only for an opening of the release's list.
- **Tests:** PF1 (made, used, none: the three texts byte for byte; the first step's gain written, a timing check); PF2 (a
  hostile client's entry poisons nothing); PF3 (an opening of 100 tokens refused by the loader). Plan 07.10 part B names
  its own cases PF1-PF3 too: they need other names there.
- **As built (mt-block v2.47 (plan 05.11), llama.cpp-mt-r278b\mt-block-r05-11.exe; tools\mt-block\patches\
  r05-11-openings.py and r05-11-suite.py):** as above; MT_BLOCK_TOKENS=1 also writes the prompt's tokens
  ("PROMPT_TOKENS ..."), for the suite's PF1; the member's line "OPENINGS: K entries of repeated beginnings ..." at its
  start. NOT VERIFIED: the copy of a hybrid model's recurrent state by seq_cp at a chunk's end gives the same next rows
  (PF1 decides; M250's copies rest on the same call).

## 8c. One budget a device (plan 07's 07.13; open items A.17, A.7, A.12, A.2's whole-card watch, A.5; specified and built 18 Nov: mt-block v2.57, its tests owed)
- **Why:** round 297b put two heads and a card member on this 8 GB card: Windows moved memory to RAM, the member's steps
  took 2-5 s, and its watcher (its own process's counters only) saw nothing (A.17); CUDA's free figure is blind to other
  programs (A.7).
- **The card:** the discrete adapter (DXGI: the adapter with the most dedicated memory, not a software one), named by its
  LUID; its total is DXGI's DedicatedVideoMemory. **The whole card's use:** Windows' counter `\GPU Adapter Memory(luid_
  <high>_<low>_phys_*)\Dedicated Usage` (PDH, English names, no admin), never read more often than every 500 ms (its lag).
  **(round 987)** The card a member's model goes to on a device with two cards: `MT_BLOCK_PLANNED_CARD`, off by
  default (open item A.20, decision 302): 8q "Round 987: plan 12's answers in mt-block" (5).
- **The register:** every mt-block process that puts something on the card writes its share in a section named by the
  card (Windows: a named file mapping `Local\DeepNile.card.<LUID hex>` under a named mutex of the same name with
  `.lock`): 16 entries {pid, role (1 head, 2 member, 3 writer), MB, heartbeat (unix ms), waiting}; a process beats every
  2 s; an entry whose pid is dead or whose heartbeat is 10 s old is free. macOS and Linux: not built (a named gap; the
  Mac's member keeps round 178's check).
- **The reserve:** the card's whole use with nothing of ours, measured when the register has no live entry (the
  device's first start) and kept (the section's header, and a file `DeepNile.card.<LUID>.reserve` in the user's
  temporary folder: A.5, once a device); MT_BLOCK_CARD_RESERVE_MB gives it (a lab switch, named).
  - *The file is the section's (round 414; open item G.10 (f); specified 27 Nov 2026 before its code; mt-block v2.158):* a
    section of another name (the selftest's own, `.selftest.<pid>`) has its own file, `DeepNile.card.<LUID><its suffix>.reserve`,
    and the selftest gives its own section a reserve before it asks the room, so it measures nothing and writes no file.
    v2.57-v2.157: the file's name took no suffix, so the selftest measured the whole card and wrote the device's own file as a
    device's first start would: a selftest run while another program held the card wrote that program's use as the device's
    reserve, kept for the card's LUID (one boot). *Failure case:* a file left by v2.57-v2.157's selftests holds a figure no first
    start measured: it is moved aside by hand before a first start is measured again (the open item's own words). *Test:* the
    selftest's line `(round 414)`: its section's reserve file has the suffix in its name and is absent after the room was asked.
- **The room:** `room = total - margin - max(reserve + the register's MB, the whole card's use)`; margin 320 MB until plan
  01's 01.5 (G4) measures it (MT_BLOCK_CARD_MARGIN_MB, a lab switch, named). A share is taken only if it fits.
- **Order:** the device's own head first (its owner asked): a head registers its need as **waiting** before its load;
  while a head waits, a member on the card takes no new session (ERROR NO_ROOM "its device's own head waits for the
  card": CB-I2). A head that does not fit takes MT_BLOCK_HEAD_NGL=0 by itself and says so (round 296b's lab switch made
  this rule). A member already on the card gives way by round 284's path (no new session, its sessions told goodbye
  after 30 s); it does not give its memory back (a named limit: its context stays until it starts again).
- **A head's need** (round 915, decision 278 (3); 7 (b), round 915's (35)-(37)): llama.cpp's dry run of its load and contexts at
  the NGL it asks (its layers only, round 913's set; the experts and the members' layers where its load puts them), read after the room
  and before the decision: its model's buffers on the card once, its contexts' state and compute there (the MTP context's with MTP, the
  own run's block context), plus 8r's margin of 512 MB for the process's own runtime (named: 154 MB measured on this card in round
  846). When that dry run fails, finds nothing of the head on the card or is not run: the file's tensors it would put on the card
  (every tensor but the experts when they stay on the CPU, and but the member's layers kept on the CPU), plus 700 MB named for its
  contexts, as before round 915; the CARD line says which. The own run
  (head "-") with its experts on the card: 8r's need instead (llama.cpp's dry run and its margin; decision 268, round 846).
- **The watch** (the member's, every 2 s) reads the whole card's use: GIVE WAY (round 284's squeezed path) when the
  whole card's free (total - its use) falls under the margin, its own bytes changed or not (A.17).
- **A CPU member loads no card backend** (MT_BLOCK_NGL 0): its model's device list the CPU alone, and only the CPU
  backend loaded (the best of the folder's ggml-cpu variants by their own score, as ggml's own loader picks): **built
  behind MT_BLOCK_CPU_ONLY=1, off by default: a numerics question for the founder** (decided: decision 232, 27 Nov; made the
  switch of a device told not to use its card, for its member and its head, in round 409: below). Today's CPU member (MT_BLOCK_NGL 0)
  has the CUDA backend in its context, and llama.cpp's scheduler may compute a large batch of its CPU weights on the card
  (its op offload, 32 rows or more): its rows in a prompt message may then not be the CPU's own. Turning it off could
  change a CPU member's numbers and so its kind. NOT VERIFIED until CB4 runs (nvcuda.dll in a default CPU member's
  module list).
- **A head at NGL 0 holds the card too (round 348, decision 194 (6); found, not built: a numerics question for the founder,
  as MT_BLOCK_CPU_ONLY's).** A head with MT_BLOCK_HEAD_NGL=0, given or taken by itself under the rule above, keeps the CUDA
  backend in its contexts, and llama.cpp reserves its scheduler's compute buffer on the card for the op offload: round
  344's Z1 and Z1k heads, layers on the CPU, each `CUDA0 compute buffer size = 1008.41 MiB` twice (two contexts), about
  2 GB of the card a head, none of it in the register (a head at NGL 0 registers nothing). Z1's
  two heads beside the card member (3,771 MB) filled the 7,956 MB card to 7,824-7,888 MB: the member gave way (`the card's
  whole use ... leaves less than the margin`, then `Windows moved part of this member's card memory to RAM`), the case
  VOID; the card held 272 MB with nothing of ours (nvidia-smi, 20 Nov 09:2x). So on one device a head moved to the CPU by
  this rule can still make its own device's card member give way. Not changed here: the fix (a head at NGL 0 with the
  card's backend left out, or op offload off, or its compute buffers registered as the head's need) moves the prompt
  step's large products from the card to the CPU or changes the register's figures; the first two change the head's
  numbers. The suite's Z1 and Z1k hide the card from their heads (CUDA_VISIBLE_DEVICES=-1: privacy-spec 5.6); their
  reference text then differs from REF128's from word 6 (a near tie: round 348's Z1q, inside decision 103's line both ways),
  so the heads' backend changes a text by numbers alone, as MT_BLOCK_CPU_ONLY would change a member's. (Round 409: a head with
  MT_BLOCK_CPU_ONLY leaves the card wholly, below; a head at NGL 0 without it still holds the card: named, the lab's.)
- **A device told not to use its card (round 409; decision 232, 27 Nov 2026 12:50: "its member and its head leave the card
  wholly; their numbers may differ by tiny amounts, accepted; to build (MT_BLOCK_CPU_ONLY made real)"; open items G.10 (a) and
  G.29 (o); specified 27 Nov 2026 before its code):** `MT_BLOCK_CPU_ONLY=1` is the switch the release profile gives such a
  device's member and head-serve (from the owner's own setting: release-profile-spec 4.2's placeholder; the engine's, never the
  network's: the network never dictates what a member does on its own device). With it the process (a member, `mt-block head`,
  head-serve, and every child started with its environment: an exam's decoy head, exam-verify's member):
  1. puts no layer on the card: NGL 0 whatever MT_BLOCK_NGL or MT_BLOCK_HEAD_NGL say, said once when they asked more (`CPU ONLY:
     MT_BLOCK_NGL 99 taken as 0: this device's owner keeps its card (block-layer-spec 8c, decision 232)`; the head's line names
     its NGL, given or its default 99);
  2. loads only the CPU backend's library (the best of its folder's ggml-cpu variants by their own score: the one
     ggml_backend_load_all would pick, so a CPU kernel is the same as without the switch), no other (no ggml-cuda, no RPC, no
     Vulkan, no Metal), and gives llama.cpp an empty device list: no card backend in any context, so no op offload, no compute
     buffer and no pinned host memory on the card (v2.57-v2.154 put the CPU device itself in the list, which made two CPU
     backends in each context: never run, replaced);
  3. registers nothing: no entry in the card's register, no reserve measured, no card watch (its NGL is 0); its head's `card`
     event (7z) says ngl 0, card_mb 0, and a head waits for no room (CB-I2 never holds its device's members back for it);
  4. says once at its first load `CPU ONLY: the CPU backend alone (<the library's file name>); nothing of this process on the
     card (block-layer-spec 8c, decision 232)`;
  5. computes with the CPU's own numbers: a member's own test gives the kind its rows have (KIND-I1: another kind than a member of
     the same file whose big batches went to the card is possible), a head's text may differ at a near tie from the same head's
     at NGL 0 with the card's backend (round 348's Z1q): decision 232 accepts both.
  Unset or 0 (the default): v2.154's behaviour byte for byte (the lab's runs; a device whose owner lets its card be used, whose
  member or head may still be at NGL 0 by the room rules).
  *Failure cases:* no ggml-cpu library in the folder, or none loads (a static build): every library loaded as without the
  switch, the device list still empty (no layer, context or op offload on a card), said: `CPU ONLY: the CPU library could not be
  loaded alone: every library loaded, the model's devices none (the card's library is loaded: block-layer-spec 8c)`; macOS and
  Linux until v2.234: that fallback always (load_cpu_only read Windows' DLLs only). *Round 964 (mt-block v2.235; open items
  G.35 (a) and G.42 (e); code only):* the same rule there: each `libggml-cpu*` library (`.so`, `.dylib`) of the program's own
  folder is opened, asked its `ggml_backend_score` and closed, and the best alone is loaded (on macOS the folder is read from
  the program's own path for this alone); a build whose backends are linked in (no such library beside the program, or none
  that answers the score: the lab's static Mac build, and the lab's Linux builds today) keeps the fallback, said by the same
  line. NOT COMPILED in round 964: the lane has no Linux build script of mt-block (experiments holds mt-node's alone) and the
  Mac's build is the owner's to start; its first compile and CB4's run on a Linux or Mac build with loadable backends are owed.
  *(Round 975, mt-block v2.241, open item G.35 (a): the script exists, tools/mt-block/build-linux.sh, with two steps. `check` is
  g++'s reading of mt-block.cpp alone, nothing linked and no program started: it ran once on v2.241's source in the lab's Linux
  (g++ 13.3, C++17, -Wall): no error, with the ledger's header and with MT_NO_PAY given; the warnings are -Wall's on the lane's
  one-line style (indentation, a constructor's order), none read as a fault. So the POSIX branch of this section compiles. `build`
  (monocypher, blst's portable C, the link against a Linux build of the llama.cpp copy, then the selftest) has NOT run: no Linux
  library of the copy exists in the lab. The link, the selftest there and CB4's run stay owed.)*
  The numbers are the Windows rule's: the CPU library that computes is the one ggml's own loader would pick (decision 232); MT_BLOCK_RPC with
  MT_BLOCK_CPU_ONLY: `MT_BLOCK_RPC with MT_BLOCK_CPU_ONLY: the RPC device is a card: refused at the start (block-layer-spec 8c)`,
  no model loaded, exit 1 (head-serve: `end` failed `start`).
  **The backends' folder (round 507; D-K3, update-trust-spec 4e):** without MT_BLOCK_CPU_ONLY, mt-block loads its backends from
  its own folder only (`ggml_backend_load_all_from_path(<the folder of mt-block.exe>)`, not `ggml_backend_load_all()`, which also
  searched the current working directory: the engine starts its children in its own); GGML_BACKEND_PATH is still read after it
  (the release profile keeps it unset: RP-I1). Its folder unread (own_dir() empty: macOS, where it is not built, named): the old
  call. **CB-I5:** no library outside mt-block's own folder (and GGML_BACKEND_PATH's) is loaded as a backend. *Test:* NEW
  experiments\r507-dk3.py (a copy of ggml-rpc.dll named ggml-blas.dll, a backend name the folder lacks, in head-serve's working
  directory; the mini's head on the CPU with a fake member: after `ready` and a turn, no ggml-blas.dll in its module list; on
  v2.179 written down) and the selftest's line `(round 507)`.
  **CB-I4** with MT_BLOCK_CPU_ONLY=1 a process holds nothing on the card: no card library in its module list (Windows: no
  ggml-cuda.dll, nvcuda.dll, cudart64_12.dll, cublas64_12.dll), 0 MB of the card's dedicated memory (nvidia-smi's compute list
  without its pid), no entry in the card's register; with the card hidden (CUDA_VISIBLE_DEVICES=-1) its text is the same as
  without the switch (the card's library has no device then: the same CPU backend computes everything).
  *Tests:* the selftest's line `(round 409)` (cpu_only_ngl: 0 with the switch whatever is given, as given without; this
  process's switch said); CB4 widened, NEW experiments\r409-cb4.py: (a) with the card hidden (runnable while the card trains):
  head-serve with MT_BLOCK_CPU_ONLY=1 on fake members (the mini's head, MT_BLOCK_HEAD_NGL unset): its `CPU ONLY` lines (the NGL
  99 taken as 0, the CPU backend alone), `card` ngl 0 card_mb 0, no `CARD:` line, none of the four card libraries in its module
  list while it serves, its answer equal to the same head's without the switch (CB-I4's hidden-card text), whose module list holds
  ggml-cuda.dll (written down); a real member of the mini with MT_BLOCK_CPU_ONLY=1 and MT_BLOCK_NGL=99 (under the lab's CPU
  lock): `MT_BLOCK_NGL 99 taken as 0`, no `CARD:` line, no card library, `MEMBER ready`; (b) with the card visible (owed: after
  the towers' training, not before 28 Nov 12:45): the same member and head with the switch: no card library, its pid in no line
  of nvidia-smi's compute list, the card's dedicated use with it and after it within 64 MB of before it; and without the switch
  (the numerics question written down: whether nvcuda.dll loads in a default CPU member, the head at NGL 0's compute buffer on
  the card, each one's text against the switch's).
  **NGL 0 leaves the card (round 676, mt-block v2.187; open item G.42 (e); decided under decision 246):** the card night (rounds 640
  and 642) answered the numerics question above: without the switch, a head at MT_BLOCK_HEAD_NGL 0 and a default member (NGL 0) with
  the card visible loaded ggml-cuda.dll, showed their pid in the card's list, and the head pinned its whole mini as CUDA_Host with a
  1,008 MiB compute buffer on the card: a device that puts no layer on its card still took its memory and its compute for the big
  batches, which no offer's card_mb counts (member-offer-spec 20.2), with numbers neither the card's nor the hidden card's. So **NGL
  0 is the switch's path:** a member whose MT_BLOCK_NGL is 0 or not given (its default) and a head whose MT_BLOCK_HEAD_NGL is given
  as 0 leave the card wholly (the CPU library alone, the model's device list empty, nothing registered), unless MT_BLOCK_RPC names
  an RPC device (its model is there); its `CPU ONLY: the CPU backend alone (...)` line then adds `: its NGL is 0 (round 676: NGL 0
  leaves the card wholly)`. A device that wants its card's help sets NGL above 0. The rule is pure (cpu_only_of) and the selftest's
  line `(round 676)` holds its table. CB4's H2 (the head at NGL 0 without the switch) now holds no card library either, and its
  text equals H1's with the card visible too (both the CPU backend); a default member (M2) the same.
  **A head's context that cannot be made (round 676; G.42 (d)):** llama.cpp's "failed to allocate compute pp buffers" leaves
  llama_init_from_model's nullptr; the head checks its front, heads and tail contexts before using them and ends with `HEAD: its
  <name> context could not be made (...)` on its error stream, exit 1 (v2.146-v2.186 went on to llama_mt_set_part with the
  nullptr: an access violation, 0xC0000005, round 643).
- Failure cases: the counters unreadable (CUDA's free figure, the margin doubled, one line); the register full (the 17th
  process: a head takes NGL 0, a member does not start: exit 3); a crashed entry (freed by its heartbeat or its dead
  pid). **CB-I1** the register's MB + reserve never above total - margin at a share's taking (CB-I4, round 409: above); **CB-I2** no member's new
  session while its device's head waits for room; **CB-I3** never above total - reserve over 10 s (watched: a member
  gives way).
- Tests (tools\mt-block\patches\r07-13-card-budget-suite.py and experiments\r07-13-card-budget.ps1, the card cases in 01.5's
  card session): CB1 (A.17) round 297b's setting: the second head takes NGL 0 or is refused, the member's step never
  above 2x its median over 256 steps; CB2 (A.7) tools\card-hog takes 1 GB: the whole-card reading rises 1 GB +- 100 MB
  within 2 s and the member gives way under the margin; CB3 three processes registered, one killed: its entry free
  within 10 s; CB4 (A.12) a CPU member with MT_BLOCK_CPU_ONLY=1: no nvcuda.dll loaded, 0 MB of the card (and the same
  member without it: whether nvcuda.dll is loaded, written down: the numerics question); CB5 the whole suite as before.
- **As built (18 Nov):** tools\mt-block\patches\r07-13-card-budget.py: `namespace cardreg` (card, open, used_mb,
  room_mb, take, beat, drop, head_waiting, and the selftest's own section by another name), the head's check before
  its load, the member's entry after its start and its watch, the join's refusal, MT_BLOCK_CPU_ONLY. The register's
  entry of a process is also written to its log (`CARD: ...`).
- **As built and run (round 409, 27 Nov 2026: mt-block v2.155, llama.cpp-mt-r278b\mt-block-r409.exe, 187FC146..;
  tools\mt-block\patches\r409-block.py; NEW experiments\r409-cb4.py):** cpu_only_on and cpu_only_ngl (pure), load()'s switch for every
  process, the CPU library's file name said, the model's device list empty, run_member's and run_head's NGL taken as 0,
  member_backends' switch, MT_BLOCK_RPC with it refused; the selftest's line `(round 409)`. Verified on v2.156 (the same code) with the
  card hidden: head-serve with the switch loads none of ggml-cuda.dll, nvcuda.dll, cudart64_12.dll, cublas64_12.dll (36 modules), says
  both CPU ONLY lines (ggml-cpu-zen4.dll), its card event 0, 0; its answer the same head's without the switch byte for byte (which
  loads the four); a real member with the switch and MT_BLOCK_NGL=99: NGL taken as 0, the CPU backend alone, no CARD line, none of the
  four (39 modules), its own test bb8ea3dba464f6f1. NOT VERIFIED: the card visible (0 MB of it, no pid in nvidia-smi's list; the
  numerics question without the switch); macOS and Linux (the fallback: every library loaded, no device given).

## 8d. The member's slice (plan 09.3; docs\units-spec.md 4; specified 19 Nov 2026 before its code)
*A member serves a run (units-spec 1: consecutive units, its block [split, last] as today); a head may ask it for a slice of
that run, [lo, hi), for one session. Today's blocks are the degenerate case: no "layers", the whole run (units-spec 7).*
- **The HELLO (probe or join):** NEW `"layers":[lo,hi]`, two whole numbers: the slice. With it the HELLO's "split" is lo, its
  "last" hi - 1 and its "model" the slice's identity (so the head's signature, MTB2-HD1, covers the slice: no new signed field).
  Without it nothing changes: "split", "last" and "model" are the run's (today's check, byte for byte).
- **The member's checks, in order (after the head's signature, before any place is taken):** (1) "layers" not two whole numbers
  in 0..100,000: ERROR BAD_MESSAGE `a bad slice (layers: [lo, hi), two whole numbers)`; (2) not split <= lo < hi <= last + 1 of
  its run: BAD_MESSAGE `a slice outside my run (layers <lo>-<hi - 1>; this member's run is layers <split>-<last>)`; (3) NEW
  member switch MT_BLOCK_UNIT_LAYERS=U (the release's unit_layers, set by the member's program; unset or 0: no unit check,
  named: the lab's members): lo - split and, unless hi = last + 1 (a run's shorter last unit), hi - split must be multiples of U,
  else BAD_MESSAGE `a slice off the unit edges (units of <U> layers from <split>)`; (4) the HELLO's split and last not lo and hi
  - 1: BAD_MESSAGE `the slice's layers are not its split and last`; (5) the slice's identity, block_identity(its own file, lo, hi
  - 1, width) (the run's own when the slice is the whole run), against the HELLO's model: WRONG_MODEL `this member holds layers
  <split>-<last> of model <id>, width <w>; the slice <lo>-<hi - 1> is model <its id>` when they differ (I17 on the slice); an
  identity it cannot read: WRONG_MODEL `this member cannot read the slice's identity: <why>`.
- **The identity's cache:** one block_identity a slice (its tensors' first and last 64 KB read once), kept for later HELLOs; 64
  slices at most (then the cache starts again; named). The run's own identity is never read again.
- **HELLO_OK:** the slice's model, split and last (its greeting, MTB2-ID3, signed over them); its t1, t512 and rows_ms stay the
  run's (named: the head scales a run's step by the slice's share of it, units-spec 4).
- **The session:** the place keeps its slice (S.sl_lo, S.sl_hi; 0 the whole run), set when the place is taken (the join, the
  park's return) and cleared before the place is freed (its end, a park). Every decode of that place first puts the shared
  context on the slice's part, `member_set_part(ctx, lo, hi - 1)` (llama_mt_set_part_range; to the model's last layer half 4),
  only when the context's part is another (kept beside the context; a context made again is the run's): no llama.dll change.
  A slice that cannot be set: DECODE_FAILED for that step (ERROR, the session ends as on a failed decode).
- **The batching worker (MT_BLOCK_BATCH):** one batch holds jobs of one slice only: the queue's first job's; a job of another
  slice waits for the next batch (the order kept: FIFO).
- **Signed votes (06.9b):** the statement's block is the slice's (its identity, lo, hi - 1), as the head checks it.
- **Openings (05.11):** off for a slice session (an entry's state is the whole run's; named).
- **The fake member (chain-spec 15, a test switch):** its state chain hashes the slice's lo and hi - 1 where it hashed its split
  and last, so a fake on a run asked for a slice answers as a fake of that slice alone; its time is t x (hi - lo) / (its run's
  layers) (named: units-spec 4's even run).
- **Failure cases:** the five refusals above (no place taken, the connection closed); a slice whose part cannot be set
  (DECODE_FAILED); a slice of an old member (before v2.124: "layers" unknown): its split is not the run's, WRONG_MODEL, never
  used (the head finds another, as today).
- **Invariants:** **SL-I1** a slice session's every decode computes exactly the slice's layers (its part set before the decode);
  **SL-I2** without "layers" the member's checks, HELLO_OK, votes and decodes are v2.123's (no part call is made); **SL-I3** a
  slice's identity is block_identity of its layers in the member's own file, the same as a member of that slice alone shows (I17
  on the slice); **SL-I4** a batch never mixes two slices.
- **Tests:** the selftest's line `(plan 09.3): a slice read (inside the run, on unit edges, a short last unit, its split and last;
  absent: the run) ok; a bad one, outside, off the edges refused ok; a fake on a 3-unit run asked for its middle unit answers as a
  fake of that unit alone (UN2) ok; a place's slice and the run's ok`; the suite's UN2 (fake members: [25, 37) asked for [29, 33)
  against a member of [29, 33): the same answer bytes; outside and off the edges refused), UN2r (the same on real members, the
  suite's model; only when named).
- **As built (19 Nov 2026: mt-block v2.124 (plan 09.3), llama.cpp-mt-r278b\mt-block-r09-3.exe by experiments\r09-3-build.ps1;
  tools\mt-block\patches\r09-3-slice.py (the code) and r09-3-suite.py (UN2, UN2r); selftest ok; the cases written, not run):** 8d
  as written. llama_mt_set_part_range gives a slice's context without a llama.dll change: it sets the context's part (two
  integers) for every later decode, and the graph is built again when its part differs (graph_params' mt_split and mt_end), so
  one context serves places of different slices in turns. NEW in the code: `SliceShow`, `slice_read` (pure), `slice_unit`
  (MT_BLOCK_UNIT_LAYERS), `slice_of`, `member_part_on`, `member_part_g`, `slice_identity` (its cache `g_slice_ids`);
  member_state's `path`, `sl_lo`, `sl_hi`, `part_ctx`, `part_lo`, `part_hi`; mb_job's `lo`, `hi`; member_hello_ok's `sh`; in
  member_v2 the slice read before the identity's check (probe and join), the place's slice set at the join and the park's return
  and cleared before its end and a park; open_ok false for a slice; the votes' prefix the slice's; the fake's chain and time by the
  slice; a context made again (the offer's two places) forgets its part. run_suite.py's NEW `un_join`, `un_step`, `un2_case` and
  the cases UN2 (fake) and UN2r (real, only when named); py_compile and lint_names.py clean. Decided while writing (delegated):
  (1) the HELLO's split, last and model are the slice's ("layers" says it is a slice: the head's signature covers it unchanged);
  (2) HELLO_OK's times are the run's (the chooser scales them, 09.4); (3) the unit check only with MT_BLOCK_UNIT_LAYERS (the
  member's program sets it from the release; a lab member without it takes any slice inside its run); (4) the identity is read on
  demand and cached, not for every slice at the start (a run of 8 units has 36 slices); (5) a batch holds one slice (FIFO kept;
  two places of different slices are not batched together); (6) openings off for a slice. Not verified: UN2, UN2r (the suite), a
  real member's slice decode (UN2r is its first run).

## 8e. Parts on disk in the member's card (the audit's finding 10, mt-block's half (a); member-offer-spec 17; directory-spec 15.1; specified 19 Nov 2026 before its code)
- **When:** the member writes its card (MT_BLOCK_CARD_OUT) and has NEW `MT_BLOCK_DISK_PARTS=<folder>` (the lab's stand-in for the
  program's list, directory-spec 15.1's D\disk.txt).
- **Read once, at the card's first writing (DSK-I3):** every `*.gguf` there, in file-name order, the first 8 that identify.
  - A file's part is its layers: the lowest and the highest `blk.N` present, N at most its last ordinary layer
    (gguf_last_layer: the MTP layer is no member's).
  - Every layer between must be present.
  - Its width is `<arch>.embedding_length`; its identity is block_identity(file, first, last, width), the member's own way.
  - The entry is the identity's 16 bytes | first u16 | last u16 | width u32 | load seconds u16. The load time is 65,535,
    unknown (named: the program measures the disk's rate).
  - Said once a file: `CARD: MT_BLOCK_DISK_PARTS: <file>: layers <a>-<b> (block <id8>) listed (member-offer-spec 17)` or
    `...: <why>: not listed`.
- **The owner's word:** the offer file's NEW key `load_on_ask` (1 lists; 0, any other value, no key or no offer file: none). It is
  read again at every card writing, so the owner's change takes effect at the next card. With 0 the card carries no field 20.
- **The field:** `F_DISK` (mt-card.h's field 20, 26 x n bytes, n 1-8). A card over 1,100 bytes loses field 20's last entries
  one by one (directory-spec 10.2's room, after field 12 has gone).
- **Failure cases:**
  - a file that does not read, has no layer, or has a gap: not listed (said);
  - more than 8 parts: the first 8;
  - no offer, or load_on_ask 0: no field 20;
  - no part identified: no field 20.
- **Invariants:** DSK-I3 (only parts this member opened and identified); **DSK-I4** without MT_BLOCK_DISK_PARTS, or with
  load_on_ask 0, the card's bytes are v2.127's.
- **Tests:** the selftest's line `(the audit's finding 10): field 20's entry from a made-up part (its layers, width and identity;
  a gap and no layer refused) ok; load_on_ask read from an offer ok; a head's load-ask answers read ok` (with chain-spec 23.3b's);
  the suite's DK1b.
- **As built (19 Nov 2026: mt-block v2.128 (the audit's finding 10), llama.cpp-mt-r278b\mt-block-r-audit-10.exe by
  experiments\r-audit-10-build.ps1; tools\mt-block\patches\r-audit-10-disk.py and r-audit-10-suite.py (DK1, DK1b); selftest ok; the
  cases written, not run):**
  - 8e as written.
  - NEW: Offer's `load_on_ask`; `disk_entry_of` (pure), `disk_part`, `disk_field`; `offer_load_on_ask` (declared before
    member_card, defined after offer_read).
  - member_card's field 20, and its loop that drops field 20's last entries over 1,100 bytes.
  - Decided while writing (delegated):
    - (1) the parts are read once, at the card's first writing, and the owner's word at every writing;
    - (2) the load time is 65,535 (unknown);
    - (3) a part's layers are the blk.N present up to the last ordinary layer, a gap refused;
    - (4) only field 20 gives way to the card's room (mt-block's field 12 is a test switch's).
  - Not verified: DK1b, and a part on disk read by a running member.

## 8f. Field 6 under a units template (decision 147; units-spec 8d; directory-spec 14.2, read only; specified 19 Nov 2026 before its code)
- **When:** the member has its model's line: MT_BLOCK_UNITS_FILE with the line of MT_BLOCK_UNITS_MODEL, units-spec 8d. The
  override MT_BLOCK_UNIT_LAYERS alone is no template here.
- **The card:**
  - Field 6 is MODELHEX's 16 bytes | its run's first layer | its last | its width. Today it starts with the block identity's
    16 bytes.
  - Each field 20 entry (8e) is MODELHEX's 16 bytes | the part's first | its last | its width | the load seconds. The parts of
    MT_BLOCK_DISK_PARTS are taken as the member's own model's (named: the lab's stand-in; the program's D\disk.txt names each
    part's model).
  - Why: runs of one model meet in their units' swarms (directory-spec 14.2), keyed by those 16 bytes.
- **The greeting is unchanged (I17):** the HELLO's and HELLO_OK's "model" stays the block identity of the slice or run (8d), the
  member's from its own file. A card is a claim; a member whose file is another model's answers with another identity, and
  the head's check refuses it: WRONG_MODEL on the member's side, never used on the head's.
- **The head's check, made a pure function** (`greet_matches`): the HELLO_OK's model, split, last and width against the block's
  identity, split, last and width. The card's model hash is never compared there.
- **Without a template:** nothing changes (field 6 the block identity; SL-I2's and DSK-I4's bytes).
- **Failure cases:** a member's run off the template's edges: its card still names the model (mt-node gives it one core of its
  own range: directory-spec 14.2) and no units head takes it (26.12); a card that names the model but whose member holds
  another: refused at the greeting.
- **Invariants:** **SL-I5** under a template every card mt-block writes names the model by MODELHEX, and every greeting checks the
  block identity; **SL-I6** without a template the card's bytes are v2.128's.
- **Tests:** the selftest's line `(decision 147): a card written under a template carries MODELHEX, one without the identity ok; a
  head's card match by model hash and run (a run that holds the slice; another model, off the edges, over 8 units, another width,
  a run that does not hold it refused; no template: the identity alone) ok; a lying card refused at the greeting ok`; the suite's
  UN5b, UN5c (chain-spec 26.12).
- **As built (19 Nov 2026: mt-block v2.129 (decision 147); chain-spec 26.12's As built; selftest ok; the cases not run):** 8f as
  written. A template here means the file's line (units_tmpl: S0 from the file and its MODELHEX); MT_BLOCK_UNIT_LAYERS alone keeps
  the block identity in field 6.

## 8g. Paths on Windows (open item G.35; round 370; link-spec 10's rule for mt-block; specified 24 Nov, its build and tests owed)
- **The gap.** As link-spec 10: mt-block's names are narrow strings in the system's ANSI code page, so a path holding letters
  outside it (a Windows account named in Arabic: its `%LOCALAPPDATA%`) is not the one given. mt-block takes names from its command
  line (the model's GGUF, the parts) and from its environment (`MT_BLOCK_KEY_FILE`, `MT_BLOCK_TRUST`, `MT_BLOCK_EVIDENCE_DIR`,
  `MT_BLOCK_CARD_OUT`, `MT_BLOCK_STATUS_OUT`, `MT_BLOCK_UNITS_FILE` and the other `MT_BLOCK_*_FILE`), opens them by `fopen`
  (mt-id.h's `load_key`, decoy.h's) and hands the model's path to llama.cpp, whose `ggml_fopen` reads every path as UTF-8 and
  opens it by `_wfopen`: today a model's path that the code page carries but that is not ASCII is misread there too.
- **The rule.** link-spec 10's, with mt-block's sources of names: its Windows build links `tools\mt-block\utf8.manifest` (the
  same file as mt-node's: `activeCodePage` UTF-8; the code page is the process's, so llama.dll and ggml's DLLs read UTF-8 too);
  at its start, before anything is loaded, the command line (its own name aside: on Windows it finds itself by
  `GetModuleFileNameW`) and every `MT_BLOCK_*` variable must read back to their UTF-16 forms in UTF-8, or, in any other code page,
  hold ASCII only; otherwise exit 2 and one line, `refused at the start: ... (link-spec 10, P-I1)`. Its selftest gains link-spec
  10's paths line (P-T1), with the round trip through mt-block's own calls.
- **Invariant:** P-I1 and P-I2 (link-spec 10) for mt-block: a name it takes is the one it was given, UTF-8, or it has stopped at
  its start with exit 2, having loaded nothing.
- **As written (24 Nov, round 370; not built: another session's training on the graphics card stops itself if an mt-block
  process starts, until about 01:00):** tools\mt-block\patches\r370-paths.py (the start check, the selftest's line, the version)
  and experiments\r03-3-build.ps1's `/link` (the manifest), both NOT applied; owed: apply, build (a new name), its selftest, and
  a member with `MT_BLOCK_KEY_FILE` and its parts in a folder named with Arabic letters and a space (tests owed 123).
- **As built and run (round 374, 26 Nov):** r370-paths.py and the build's `/link` applied (d377ec4);
  llama.cpp-mt-r278b\mt-block-r370.exe, mt-block v2.140 (f890bdc6..): its selftest `paths ok` (65001); a member with
  its key in a folder named with Arabic letters and a space PASS (r157 FAIL, the baseline); the whole suite, PJ2,
  PJ2i, NT2, Z1q, GK4 on r154 and H5 and SH1 ten of ten PASS (rounds 374-374e, results\r374).

## 8h. The node's control port with a token (round 382; link-spec 11, mt-node v9.6j; specified 26 Nov 2026 before its code)
- **Why:** mt-node v9.6j started with `--ctl-token FILE` (the program's mode: program-spec 6.1's N-R1) closes every control
  connection whose first line is not `auth <its 64 hex>`, with nothing done and nothing answered (link-spec 11, CTL-I1).
  mt-block asks its node through MT_BLOCK_NODE_CTL (the node's control address: member-offer-spec 16's `meter`, chain-spec
  19.3b's region step, chain-spec 23.3b's `dir load-ask`): once the engine starts its node with a token, each would be refused.
- **The token:** NEW `MT_BLOCK_NODE_CTL_TOKEN=<file>`, the file the engine gives its node: 64 lower-case hex and an optional
  newline (`\n` or `\r\n`, as mt-node reads it). Read at the start of `member`, `head`, `head-serve` and `node-ask`,
  before anything is loaded or started (the start's check, below), and again at every control connection (round 386, v2.144:
  the next item). At the start, anything else in it (upper case, 63 or 65 hex, spaces, a second line, nothing), or a
  file that cannot be read: one line on the error stream, `MT_BLOCK_NODE_CTL_TOKEN: its file holds no control token (64
  lower-case hex expected): refused at the start (block-layer-spec 8h)`, exit 1 (the start's refusal, program-spec 6.2;
  head-serve says its `end` failed `start` first, as at its other refusals). With a token, MT_BLOCK_NODE_CTL must be a loopback
  address (a port alone, or `127.x.y.z:port`: mt-node's own rule, CTL-I3; the token never crosses a wire): else
  `MT_BLOCK_NODE_CTL with MT_BLOCK_NODE_CTL_TOKEN: a loopback address only (127.0.0.0/8): refused at the start
  (block-layer-spec 8h)`, exit 1. A token without MT_BLOCK_NODE_CTL is read and checked, and never sent.
- **Read again at every control connection (round 386, mt-block v2.144; the program's open item E.15 (f); the manager's
  decision of 26 Nov 22:58):** the engine keeps the node's control address (`{ctl}`) for its whole run and writes each node
  start's new token into the same file, atomically (a temporary file renamed over it), before that start (program-spec 52,
  CTL-E1). v2.142-v2.143 read the file once, so a member started before its node was started again kept the old token: the
  new node closed its `meter` unanswered (8h's wrong token) and its month's count fell back on its own until its next start.
  Now node_ctl_dial reads the file again for each connection, by the start's rule, after its connect and before its auth
  line:
  - a good token is used from that connection on, replacing the one held (its old bytes zeroed); one that differs from the
    last used is said once: `NODE-CTL: the node's control token changed: the new one used (block-layer-spec 8h)`;
  - a file missing, unreadable or damaged then (whatever the start's rule refuses) leaves the last good token in use, said
    once a spell: `NODE-CTL: MT_BLOCK_NODE_CTL_TOKEN's file holds no control token now (missing, unreadable or damaged):
    the last good one used (block-layer-spec 8h)`; when it holds a good one again: `NODE-CTL: MT_BLOCK_NODE_CTL_TOKEN's
    file holds a control token again (block-layer-spec 8h)`. The process never stops nor restarts for it.
  - The start's check is unchanged: a bad file, or a non-loopback MT_BLOCK_NODE_CTL with a token, is refused at the start
    (exit 1). Without MT_BLOCK_NODE_CTL_TOKEN nothing is read (TOK-I2).
  - **On Windows the file is opened with every sharing mode** (read, write and delete), so that this read never makes a
    writer's rename fail when the writer uses POSIX semantics. Measured on this PC (26 Nov 2026, round 386): MoveFileExW's
    replace (MOVEFILE_REPLACE_EXISTING) fails with error 5 while any program holds the target open, whatever its sharing;
    SetFileInformationByHandle's FileRenameInfoEx with REPLACE_IF_EXISTS and POSIX_SEMANTICS succeeds while a reader that
    shares delete holds it, and fails with error 32 against one that does not (fopen's sharing). The engine's writer is the
    program's: it retries a refused rename, or renames with POSIX semantics (named, not here). A reader never sees a torn
    file either way: the rename is whole.
  - **Its cost:** one open and at most 1 KB read a connection: a member asks once a minute (`meter`), a head's region step
    about once a second for 75 s at most, its load-ask once a minute.
  - **Its failure cases:** the file replaced while it is read: the old token or the new, each whole; a token the node does
    not hold (written before its node is up, or not yet written after): the node closes the connection with nothing
    answered, so the question is a node that does not answer (as a wrong token, below), and the next connection reads the
    file again; the file gone for good (the engine stopped and removed it: its members stop with it): the last good token,
    said once.
- **Every control connection:** one function dials them all (node_ctl_dial, under node_meter_used's `meter` and
  node_ctl_ask's region and load-ask lines); with a token its first line is `auth <hex>\n`, then the command's line, as
  link-spec 11 asks (the node takes both within its 2 s). The answer is read as before. Found by reading every socket
  mt-block opens: the other dials (ring_dial, the head's members, unit_probe, v2_connect) go to members, never to the node.
- **The token never leaves the process but to its node (TOK-I1):** no line, file, event or answer of mt-block holds it;
  the buffers that held it (the file's read, each auth line) are zeroed after use; the refusal names the variable, never the
  content. **TOK-I2:** without the variable every connection sends v2.141's bytes. **TOK-I3:** with a token every
  control connection's first line is the auth line. **TOK-I1 restated (round 386):** each read's bytes, each copy used for a
  connection and the held token's old bytes when a new one replaces it are zeroed; the `NODE-CTL` lines name the variable,
  never the content. **TOK-I4 (round 386):** a process started before its node's restart sends the new node's token from its
  first control connection after the file holds it, with no restart of its own. **TOK-I5 (round 386):** a missing,
  unreadable or damaged file after the start never stops the process, and no connection then sends anything but the last
  good token's auth line.
- **The test helper:** NEW `mt-block node-ask <word>...` (a test helper, named, as card-hold): one question on
  MT_BLOCK_NODE_CTL through the same function (`meter` through node_meter_used: `NODE-ASK: answered: used=%.3f MB`; any
  other line through node_ctl_ask: `NODE-ASK: answered: <its first line>`), exit 0; `NODE-ASK: no answer`, exit 4; a
  refusal at the start, exit 1. The member's own `meter` every 60 s is the same function; a fake member does not reach it
  (its watch of the line does not run: plan 04.2), so its own run is owed with L5's set-up (a real member, the node).
- **Failure cases:** the file missing, unreadable or damaged: refused at the start; a wrong token (another start's): the
  node closes with nothing answered, so the question is a node that does not answer (`meter`: three silences said once,
  then its last figure; the region step: `the node gave no answer`; load-ask: `no answer from the node`), never a fault of
  the conversation; a token given to a node started without one: the node reads `auth` as an unknown command and answers
  `?` (v9.6j: the token is not echoed), so the question fails as a bad answer (`meter`: no `used=`; the region step: `no
  more steps: ?`); a non-loopback MT_BLOCK_NODE_CTL with a token: refused at the start.
- **Tests:** the selftest's line `(round 382): the control token's file (64 hex with \n, \r\n or none; upper case, 63, 65,
  spaces, two lines, empty refused), its auth line, the loopback rule ok`; tools\mt-block\suite\test_public.py's K1 a v9.6j
  node started with `--ctl-token`: node-ask `meter` and `status` answered, a head's region step (MT_BLOCK_REGION_MS=0, a
  fake member) answered by the node (`no more steps: bad: this node runs without --dir`); K2 the same node, a token file of
  other 64 hex: node-ask no answer, the region step `the node gave no answer`, the node's `refused=` risen by both; K3
  damaged files (upper case, 63 hex, junk, empty) and a non-loopback MT_BLOCK_NODE_CTL: member, head, head-serve and
  node-ask each exit 1 with the line; K4 no token, a node without one: node-ask answered as v2.141 (TOK-I2); K5 the token's
  hex in none of mt-block's output, out files or events (TOK-I1). **Round 386:** the selftest's line `(round 386)`: the
  re-read's choice (a good token held, a new one said once, a bad spell said once and its end said, the last good kept
  through it) and the file's read (its bytes whole, a missing file not read); test_public.py's K6 (a node started again on
  the same control port with a new token written into the same file: a real member already running, the mini on the CPU,
  its line watch's `meter` every 60 s, has its next `meter` served by the new node, `served=` up and `refused=` 0 there,
  the member's "token changed" said once, its process the same; on v2.143 the same, the measure of what was wrong: the new
  node's `refused=` up and nothing served) and K7 (the same member then: the file damaged, then gone: its next `meter`s
  served with the last good token, "holds no control token now" said once; the file good again: "again" said once; no
  token's hex in the member's output: TOK-I1, TOK-I5).
- **As built and run (round 386, 26 Nov 2026; mt-block v2.144, llama.cpp-mt-r278b\mt-block-r386.exe, sha256
  cc26ac30e86962c253ab7a34a7b7120b7263ddb686db6ce9ed0532e906ae6be1, built by experiments\r378-build.ps1 as round 383's;
  tools\mt-block\patches\r386-block.py):** ctl_token_file_read (the one reader: CreateFileW with every sharing mode on Windows,
  fopen elsewhere; its buffer reserved, so no copy is left behind by a reallocation), ctl_token_pick (the choice, pure),
  ctl_token_now (the re-read, the held token behind a lock: node_ctl_dial runs on the member's watch, a head's region step and its
  load-ask threads), node_ctl_dial reading the file after its connect. The selftest 101 lines, exit 0, no WRONG, the line
  `(round 386)` ok. test_public.py (results\r386\pub-run5.txt): K1-K5 as before; K6 a real member's next `meter` served by its
  node started again on the same port, 59.9 s after that start, refused= 0, "token changed" once, the member the same process;
  K7 its next meters served with the last good token through a damaged file and a missing one (61.0 and 59.9 s), the file good
  again 60.1 s, each line once, no token's hex in its output; K6old (v2.143), the measure: the new node refused the member's
  `meter`, nothing of it served. g++ 13.3 -fsyntax-only in WSL: no error, no warning. NOT VERIFIED: a rename by the engine during
  a member's read with the programs themselves (the window is microseconds; the system's behaviour was measured with throwaway
  files only); a head's region step and load-ask across a node's restart (the same function, not driven here); the Mac.

## 8i. A door's port held by another program (round 383; release-profile-spec D5, its N2, mt-block's half; specified 26 Nov 2026 before its code)
- **What was wrong (read in v2.142):** a member whose door's port another program holds exits 1 (`listen N failed` on its error
  stream: run_member's bind and listen), the code of every start that failed (the model's load, the part, the block's
  identity, the own test, the key file: release-profile-spec 3.3), so the engine cannot tell F09 ("another program is using
  port {port}") from a start that cannot work: it starts the member again on the same port (3.6's `again`), its load lost each
  time, until its crash loop. The engine chooses `{port}` free, but a port can be taken between its look and the member's bind:
  the door is bound after the load (D4), up to minutes later.
- **The code: exit 4, "the door's port is not to be had".** Free in every role's table the engine starts (release-profile-spec
  3.6): a member's 0, 1, 2, 3, 7; a head's and head-serve's 0, 1, 2, 6; and mt-node's 0, 1, 2 (its own test's exit 9 aside), so
  mt-node's half of N2 can take the same number for its own ports (round 380's helper holds mt-node.cpp: named, not here).
  mt-block's tools that answer 4 (`node-ask`'s "no answer", `exam-verify`'s "not evidence") are never a child of the engine:
  named. A head and head-serve bind no given port (the head's waker is a UDP socket on a port the system picks; head-serve
  listens nowhere: HS-I2), so N2 has nothing more to do in mt-block.
- **When:** the door's bind or its listen (127.0.0.1:{port}) fails with the address in use (WSAEADDRINUSE on Windows, EADDRINUSE
  elsewhere) or with its access refused (WSAEACCES on Windows: a port another program bound for itself alone, SO_EXCLUSIVEADDRUSE,
  or one of the system's excluded ranges; EACCES elsewhere: a port under 1024). One line on the error stream, `MEMBER: port N
  cannot be had: another program is using it (the system's error E): exit 4 (block-layer-spec 8i)`, or with `the system
  refuses this program access to it (another program holds it for itself alone, or the system keeps it)`. Any other failure
  of the bind or the listen stays exit 1, its line as before (`listen N failed`). Nothing else changes: what the member did
  before its door (the load, the own test, the rows table, the card's register, its key) is as at exit 1.
- **What the engine does with it (for the program's sessions, proposed):** release-profile-spec 3.6's member row gains `4`: a
  new `{port}` drawn and the member started again at once, not counted for its crash loop; F09's words when a second draw is
  held too. The profile's `exits` and that spec's table are the manager's (owed).
- **Named, not changed:** the door is still bound after the load (D4), so a held port costs the load. Binding it before the
  load would make exit 4 come at once and cost nothing, but a door that accepts before its model is loaded changes what a TCP
  check and a head's HELLO see during a load (D4, D25, E7): the program's and this spec's together, later.
- **Invariants:** **PORT-I1** a member exits 4 only when its door's bind or listen failed with one of those two errors, never
  once `MEMBER ready` is said; **PORT-I2** every other failed start keeps its code (1, 2, 3, 7): none becomes 4.
- **Tests:** the selftest's line `(round 383)`: the door's code (in use and access refused: 4; another error, and none: 1);
  tools\mt-block\suite\test_child_contract.py: PH1 a fake member on a port another process holds listening: exit 4 and its line
  (mt-block v2.142's exit 1 and `listen N failed`: the baseline, D5); PH2 the port bound and not listening: exit 4; PH3
  (Windows) the port bound with SO_EXCLUSIVEADDRUSE: exit 4, the error named; PH4 PH1 with MT_BLOCK_EVENTS=1: `start` the only
  state line (8j); PH5 the same port once its holder has gone: `MEMBER ready`.
- **As built and run (round 383, 26 Nov 2026; mt-block v2.143):** NEW door_exit_code and door_held_why (pure); run_member's
  door reads the bind's or the listen's error (WSAGetLastError, errno) and exits 4 with its line, else 1 as before.
  Verified: the selftest's line; PH1-PH5 (results\r383\cc-run2): v2.142 exit 1 `listen N failed`, v2.143 exit 4, the
  system's error 10048 for a listening holder, a bound one and one bound with SO_EXCLUSIVEADDRUSE alike. NOT VERIFIED:
  WSAEACCES (a port in an excluded range: not met here); the Linux and macOS builds (no v2.143 build there).

## 8j. The member's state lines for the engine (round 383; release-profile-spec 5's N5; link-spec 12's form, the program's N-R4; specified 26 Nov 2026 before its code)
- **Why:** the engine must never parse a sentence written for a person (N-R4; link-spec 12). A member's lines (MEMBER, PLACES,
  JOIN, PARK, UNPARK, PAGING, GIVE WAY, KEEP_WARM, OFFER, PRIVATE ...) are for people; the engine would have to read them to show
  what the device does (ready, how many conversations it serves, why it takes none). Beside them, one line a change in a fixed
  form, as mt-node's EV1 lines.
- **The switch:** NEW `MT_BLOCK_EVENTS=1` (the release profile's member entry, its `out` then `EV1`; a lab run's choice): the lines
  below on the member's standard output. Unset, empty or `0`: none (v2.142's output). Any other value: none, and one line on
  the error stream at the start, `MT_BLOCK_EVENTS: 1 or 0 expected: the state lines are off (block-layer-spec 8j)` (the value is
  not repeated). Read by `member` alone, once at its start: a head says its state in its status file (9b) and head-serve on its
  channel (7z: its standard output is the channel's alone, HS-I1), so both ignore it.
- **The form:** link-spec 12's: a line that begins `EV1 ` then one JSON object (UTF-8; strings escaped as RFC 8259 asks), then a
  newline, written whole in one write and flushed at once. No line for people begins `EV1 ` (none of mt-block's does). `EV1` is
  the form's version: a field added later is ignored by an older reader; a field that changes meaning gets `EV2`. The table is
  the member's own (the engine reads a child's lines by the profile's `role`), and `start` names the role.
- **The events:**

  | `ev` | fields | when |
  |---|---|---|
  | `start` | `version` (MT_BLOCK_VERSION), `schema` 1, `role` "member" | once, first, as `member` begins (before its part is read and its model loaded) |
  | `ready` | `first`, `last` (its block's layers), `places` (offered), `public` (bool), `keep_warm`, with "off" `keep_warm_why` | once, its door bound, right after its lines for people of its ready (`MEMBER ready`, its kind, the system's notice) |
  | `places` | `offered` (0-8), `state` "committed", "lowering" or "offered" | the places offered or their state change (member-offer-spec 13-14: a lowering, its notice's end, a raise) |
  | `session` | `state` "joined", "parked", "unparked" or "left"; `sessions`, `used` | a head's session takes a place, parks in RAM with its place freed (decision 143), takes a place back, or ends |
  | `paging` | `state` "ok", "paging" or "low"; with "paging" and "low" `cap` | the paging watch's state or its cap changes (member-offer-spec 14b; open item A.19 (c)) |
  | `give_way` | `state` "off", "ram" or "card"; `bye` (bool) | the give way (round 284) begins, changes or ends, or its 30 s goodbye is said |
  | `keep_warm` | `state`; with "off" `why` | the card's helper's state changes (the owner's offer's keep_warm; a failed product) |
  | `public` | `public` (bool), `bad` (bool) | the offer's public as applied changes (member-offer-spec 18), or its value turns neither true nor false (`bad`: read as false, PUB-I7) or back |
  | `stop_now` | `on` (bool) | the owner's stop now applied, or ended (OFF-I1) |
  | `stop` | `why` "break", "system" or "test" | a clean stop (exit 0), the last event |

- **Their values:** `sessions` the heads' sessions open now (a parked one included; MTB1's test sessions too); `used` the places
  held now (a scheduled own test holds one for its seconds, only while no session is open: named); `cap` the places the paging
  watch leaves (0-8); `give_way` "ram" the system's free RAM under 2 GB, "card" the card's memory moved out (round 284's two
  causes), `bye` its 30 s goodbye said to every session; `keep_warm` "on" (the helper runs: its WARM and RESTING are its own),
  "waiting" (it runs; the owner's offer says keep_warm false), "failed" (a product failed: the helper stopped), "off" with `why`
  "cpu" (no layer on the card), "switch" (MT_BLOCK_KEEP_WARM 0), "rpc" (the model on an RPC device), "no_card" (no card device),
  "no_helper" (its second instance or its 512 KB could not be made) or "fake" (a fake member: chain-spec 15); `places`'
  "offered" is member-offer-spec 13's state before the start's measure (a member says `ready` after it: named, not expected);
  `stop`'s "break" the break signal, ctrl-c, the console's close, SIGTERM or SIGINT, "system" the system's log-off or shutdown
  (chain-spec 22.2), "test" a test switch's goodbye (MT_BLOCK_CHEAT bye:K, MT_BLOCK_TEST_SHUTDOWN).
- **When a line is written:** `start`, `ready`, `session` and `stop` where they happen. The six states (places, paging, give_way,
  keep_warm, public, stop_now) are compared with the values last said, by the offer's watch at the end of each of its looks
  (every 0.5 s, member-offer-spec 12; the thread that changes places, public and stop now itself) and at `ready`; each one that
  changed is said, in that order. So a change is said within 0.5 s of its watch's own change (the paging and give-way watches
  look every 2 s), and a state that changes and changes back between two looks is not said (named: they are states, not
  events). `ready` says places, public and keep_warm; places' state is taken as "committed", paging as "ok", give_way as "off",
  public's `bad` and stop_now as false, and any of them otherwise is said right after `ready`. Every line, and every figure in
  it, is made under one lock: lines never cross, and a session's counts are the member's when its line is written (they may
  already hold another session's change, whose own line follows it at once).
- **Privacy (EVM-I2, as link-spec's EV-I2):** no line holds an address, a port, a file's path, a key or a key's name, a head's name
  or instance, a conversation's id, a network, a device's name, the kind, or any word of a conversation: only the fields above,
  every string one of its listed values (`version` the binary's constant). The engine's logs may leave the device in a problem
  report (problems-spec).
- **Failure cases:**

  | Case | What the lines say |
  |---|---|
  | a start that fails (exit 1, 3, 4 or 7) | `start` alone; the exit code says why (8i; release-profile-spec 3.3) |
  | refused before `member` begins (exit 2: a path, the usage; exit 1: the node's control token's file, 8h) | no line |
  | the break signal after its handler is set and before the door is bound | `start`, then `stop` "break", no `ready` |
  | killed hard | no `stop` (the engine knows its own kill) |
  | MT_BLOCK_CHEAT's die_after_report and die_after_first_receiver (test switches: a member that dies, exit 0 with no goodbye) | no `stop`: they stand for a kill (named) |
  | its standard output closed or broken | the write fails and is dropped; the member serves on (as its lines for people) |
  | its standard output a pipe nobody reads | the write waits, as every line for people waits today (the engine reads its child's output: release-profile-spec D8) |
  | the stop while another thread's line waits on such a pipe | no `stop` if its lock is not had within 0.5 s; the member ends as before (named) |
  | MT_BLOCK_EVENTS another value | no line; its line on the error stream |
  | a fake member (chain-spec 15) | its places stay fixed (plan 04.2): no `places` line after `ready`; its paging, give-way and stop-now watches do not run; `keep_warm` "off" "fake"; its public and its sessions as a real member's |
  | a place taken back (I17's takeover, A8's preemption) | the old session's `left` and the new one's `joined`, each as it happens |
  | a ring's row link (chain-spec 17.2), a probe, a refused join | no line (no session takes a place) |

- **Invariants:**
  - **EVM-I1** every `EV1` line of a member is one JSON object of one event above, with its fields and no other; every string one
    of its listed values, `version` the binary's MT_BLOCK_VERSION.
  - **EVM-I2** no line holds an address, a port, a path, a key, a head's or a conversation's name, a network, a device or a word
    of a conversation.
  - **EVM-I3** a state is said once a change: no `places`, `paging`, `give_way`, `keep_warm`, `public` or `stop_now` line repeats
    the values last said for it (by its own kind of line, or by `ready`); once nothing changes, the last said values are the
    member's.
  - **EVM-I4** `start` first; `ready` at most once, after it; every other event after `ready` (`stop` may follow `start` alone);
    `stop` last: no line after it.
  - **EVM-I5** without the switch no `EV1` line is written; with it the lines for people are the same, line for line, as
    without it and as v2.142's (the switch adds lines, never changes one).
- **Tests:** the selftest's line `(round 383)`: each event's exact text (a quote in `version` escaped), the states compared (no
  change, no line; every state's line in its order; a cap changed alone; a cap or a goodbye with no paging or no give way says
  nothing; paging back to ok), the stop's why. tools\mt-block\suite\test_child_contract.py with fake members and raw heads (the
  suite's MTB2 greeting, no model): EV1 the lines' schema, `start` first with the binary's version, `ready` after `MEMBER ready`
  with its figures (EVM-I1, EVM-I4); EV2 a session joined, parked, unparked and left, then two at once, each line's counts
  (EVM-I3); EV3 the offer's public false, `0` and true: one `public` line each within 1.5 s, none repeated (EVM-I3); EV4 the
  break signal: exit 0, `stop` "break" the last line (EVM-I4); EV5 no address, port, path, key, head's instance or conversation id
  in any line of the runs (EVM-I2); EV6 the switch unset, `0`, `2` and `yes`: no line, and the error stream's line for the last
  two; EV7 the people's lines of one scenario (a join, a park, a step, a goodbye, public false and true, the break) the same on
  v2.142, on v2.143 without the switch and with it, its EV1 lines set aside (EVM-I5); EV8 MT_BLOCK_PLACES=2: `ready`'s places 2.
  Owed with a real member (a model loaded: not before the manager's word): `places` at a lowering and a raise, `paging` (by
  MT_BLOCK_TEST_PAGING), `give_way` (by MT_BLOCK_TEST_SQUEEZE), `stop_now`, and `keep_warm` "on", "waiting" and "off" "cpu".
- **As built and run (round 383, 26 Nov 2026; mt-block v2.143):** NEW in mt-block.cpp, pure: MevState, mev_b, mev_commit,
  mev_way, mev_paging, mev_start_js, mev_ready_js, mev_session_js, mev_stop_js, mev_diff, mev_stop_why; the writer and its
  state: g_mev, g_mev_mu, g_mev_ready, g_mev_done, g_mev_said, mev_write, kw_state, mev_now, mev_tick, mev_ready,
  mev_session, mev_stop; g_paging_ev (the paging watch's state and cap stored as one value, so a reader never sees one
  without the other), g_pub_bad, g_kw_off, KeepWarm's `failed` (set before `on` goes false). mev_tick twice in
  member_offer_watch (after the public's apply, where a fake member's look ends, and at the look's end); `session` lines in
  member_v1 (joined, left) and member_v2 (joined after its JOIN line, parked, unparked, left after the count's decrease);
  `stop` in member_polite_exit, the ring's bye:N and member_v2's bye:N. Decided while writing (delegated): (1) link-spec
  12's `EV1 ` prefix itself, the table the member's own and `role` in `start`; (2) the states compared only by the offer's
  watch (never by the paging watch's thread, which could see the offer's thread between its stores of the places and of
  their state); (3) give_way, stop_now, the public's `bad` and the places' state besides the brief's list (each a reason a
  member takes no session); (4) MTB1's test sessions counted and told as sessions; (5) the test switches' goodbyes say
  `stop` "test", the die_after_* switches none. Verified: the selftest's line; test_child_contract.py EV1-EV8
  (results\r383\cc-run2; EV2, EV3 and EV4 ten of ten; the break signal sent from the test's process; EV7 in run 2b, the
  scenario's 23 lines for people the same on v2.142 and on v2.143 without and with the switch). NOT VERIFIED (owed, a real
  member): `places` at a lowering and a raise, `paging`, `give_way`, `stop_now`, `keep_warm` other than off "fake"; SIGTERM's
  `stop` on Linux and macOS.
- **Run with a real member (round 464, 28 Nov 2026; tests owed T133; NEW tools\mt-block\suite\test_member_real.py; no code):** on
  mt-block v2.169 (results\r460-r479\r464\run1) a real member of the mini on the CPU: MR1 `start` first with the version, `ready` with
  keep_warm "off" and keep_warm_why "cpu"; MR5 `stop_now` on true and false within 0.52 s; MR6 `session` joined (1, 1) and left (0, 0);
  MR3 `paging` "paging" cap 0 after 2.9 s; MR7 head-serve with the open's tail 39 against MT_BLOCK_TAIL 39 on a real member of 25-38: the
  two answers the same 152 characters (HS-I17). MR2 and MR4 missed in run 1 by the test's own judgements (a raise within 10 minutes of a
  commitment change is refused by member-offer-spec 14's rule; the give way comes back after 60 s whole: round 284's rule), mended and run
  again on v2.170 (r464\run2): 2 of 2 (the raise refused and said, no `places` line offered 2; `give_way` "card" after 3.0 s, bye true
  after 30.3 s, "off" 62.4 s after the file's removal). Left (named): `keep_warm` on and waiting (the card); the raise after 10 minutes and paging's way
  back after 10 minutes of calm (long waits, not run); SIGTERM's `stop` and exit 4 on Linux and macOS.

## 8k. The one-shots, and `block-id` (round 453; the program's BI-R1, program-spec P55's LK-E5; specified 28 Nov 2026 before its code)
- **mt-block's one-shots** (a subcommand that does one thing and exits; none is a child of the release profile, RP-I2: release-profile-spec
  4.4's step 4): `selftest` (the pure parts' checks), `choose <graph.json>` (chain-spec 19.2), `layout <whole.gguf> <s1> <cuts|-> <a|none>
  <out.layout>` (chain-spec 20.3), `exam-verify` and `bait-find` (integrity-spec 9.6b, 9.7), and NEW `block-id`. `member`, `head` and
  `head-serve` are the long-lived ones.
- **Why `block-id`:** the program lists a run it keeps on disk (directory-spec 15.1's disk.txt; program-spec P55, LK-E5, DSK-I3) by the 24
  bytes of field 6 its member would carry, and before it only a member that had run knew them (its card). The program must not compute
  them itself: block_identity, the units layout's identity and the template's MODELHEX are mt-block's (one function in one program).
- **The command:** `mt-block block-id FILE FIRST END`: FILE a model file or a run's part file, FIRST the run's first layer, END its end
  (exclusive): the words of a member started as `member FILE FIRST PORT END`. Its environment is that member's (the profile's member role:
  LLAMA_MT_PART_LAYERS, and MT_BLOCK_UNITS_FILE, MT_BLOCK_UNITS_MODEL and MT_BLOCK_UNIT_LAYERS read as a member reads them: units_t); no
  other variable changes its line.
- **Its line (exit 0):** exactly one line on standard output, `BLOCKID <32 hex> <first> <last> <width>` (decimal, one space between,
  ended by `\n` alone: its standard output in binary mode on Windows too): the
  32 lower-case hex of field 6's first 16 bytes as member_card writes them (card_model_hex: under a template the template's MODELHEX,
  decision 147 and round 414; else the block's identity, block_identity(FILE, FIRST, END - 1, width)), first = FIRST, last = END - 1,
  width the file's `<arch>.embedding_length` (llama's n_embd, as gguf_width and the fake member read it). Field 6 is those 16 bytes | first
  (u16) | last (u16) | width (u32), little-endian (directory-spec 4a). Under a template the template's own `UNITS:` line may come on the
  error stream (units-spec 8d), as a member's does.
- **What it reads:** the file's tensor table and metadata (gguf, no_alloc) and the bytes block_identity reads (each tensor of [FIRST,
  END - 1]'s first and last 64 KiB): never the whole file. It loads no model, makes no context, opens no port, reads no key, offer or
  friends file, and writes no card or any other file.
- **Refused (exit 2, nothing on standard output, one line on the error stream `BLOCKID: <why>: refused (block-layer-spec 8k)`;
  gguf's own lines are silenced):** not exactly three words after `block-id`; FIRST or END not decimal layers; the file that cannot be
  opened, or whose tensor table cannot be read (not a GGUF, cut short); its layer count or width unknown; FIRST and END not 0 <= FIRST <
  END <= L + 1 (L the model's last ordinary layer: the member's own check, plan 04.3); a layer of [FIRST, END) with no tensor in the file
  (a part file of other layers: the member's load would fail); its identity unread (a read error).
- **Invariants:** **BI-I1** for one file, FIRST, END and environment, `block-id`'s line names exactly the 24 bytes of field 6 that a member
  started as `member FILE FIRST PORT END` writes on its card (MT_BLOCK_CARD_OUT); **BI-I2** it writes that one line and nothing else
  (no file, no port, no card), and on a refusal nothing on standard output and one line on the error stream.
- **Tests:** the selftest's line `(round 453)` (the line's form; the arguments' checks: END past L + 1, END not above FIRST, a word that is
  no number); NEW experiments\r453-block-id.py, real members of the mini on the CPU (MT_BLOCK_NGL 0), each card's field 6 parsed by
  mt-card.h's layout: BI1 the mini whole, 25 40, against a member `member <mini> 25 <port> 40`; BI2 a part file of the mini (gguf_part.py's
  layers 32-40, LLAMA_MT_PART_LAYERS 32:40) against a member on it; BI3 the mini 25 40 under a units template (a units file `MODELHEX 5 25
  40`, MT_BLOCK_UNITS_FILE and MT_BLOCK_UNITS_MODEL) against a member under the same: the line's hex the MODELHEX; BI4 the refusals: a
  missing file, a file that is no GGUF, END 41 on the mini, the part file from 25 (no tensor of layer 25): exit 2 each, stdout empty, one
  stderr line; and the binary before (v2.165) has no `block-id` (written down).
- **As built and run (round 453, 28 Nov 2026; tools\mt-block\patches\r453-spec.py, r453-block.py, this file; NEW experiments\r453-block-id.py
  and r453-run.py):** mt-block v2.166 (round 453: block-id), llama.cpp-mt-r278b\mt-block-r453.exe (EE3F938C..): blockid_line_of and
  blockid_args_of (pure), block_id_cmd, main's `block-id`, the usage line, the selftest's line `(round 453)`. Verified: its selftest (116
  lines, none WRONG); experiments\r453-block-id.py's BI1-BI4 4 of 4 (results\r450-r459\r453\bi1): the mini 25 40, a part file of its layers 32-39 (LLAMA_MT_PART_LAYERS 32:40) and the mini under a units template, each line the field 6 of a real member's card of the same run byte for byte (the template's case its MODELHEX), 0.29-0.38 s each; the four refusals exit 2, no standard output, one error line; v2.165 has no block-id (written down). The profile's half (release-profile-spec 4.4's step 4, check_profile.py's ONE_SHOT and its
  selftest's 18th change): r453-profile.py, the manager's to apply. NOT VERIFIED: on Linux and macOS (the same code; standard output's
  binary mode is Windows' alone).

## 8l. The work count in the block session (open item G.3's head key; economy-protocol-spec 4's kind 1; round 512; designed 28 Nov 2026, its code with the economy's phase; built in round 968, mt-block v2.237, behind MT_BLOCK_ECONOMY, every trial owed)
- **Why:** a member serves any head today (a stranger's or its owner's alike, by the same rules); the economy pays a worker by
  the counts its receiver signs (economy-protocol-spec 4, decision 162 (1): WCOUNT, signed by the side that received the work),
  and its section 4.2 leaves kind 1's carriage to this layer ("in the block layer's session (a control message, block-layer-spec
  5: owed)"). What the count needs of the head's key is already built: the member holds the head's key proven for this session
  (plan 06.4, v2.33: HELLO's "hkey" and "hsig" over MTB2-HD1; the session's TAG2 tags; HK1-HK5), and a count is valid only under
  that key. This section is the rest: the ticket at the join, the count's message, the member's checks and its bound.
- **The phase (decided under decision 246, round 512):** NEW member variable MT_BLOCK_ECONOMY (0: today's, a member serves any head
  and reads no ticket or count; 1: this section's rules for strangers' sessions). The release keeps 0 until the economy's phase
  (decision 160: after the whole list; decision 176: credits only); a profile row with the code (the program
  session's first). The head sends "ptk", "chn" and T_WCOUNT only to a member whose HELLO_OK said NEW `"wc":1` (an older member
  reads an unknown type as a broken protocol: the same rule as T_NOTICE's "notice":1 and T_PARK's "park":1).
- **As built (round 968):** one variable, MT_BLOCK_ECONOMY, read by the head and by the member alike (unset or 0: no field, no
  message, no file, no check: WC-I5); with 1 the program also needs MT_BLOCK_ECONOMY_DIR, the folder of 8l.7 (without it, or in
  a build without the ledger's header, the switch does nothing and one line on stderr says so). No release profile sets either.
  **Nothing stops work for lack of the economy (the owner, 9 Dec 2026):** by default a join without a ticket, or with one that
  fails a check, is SERVED AS TODAY, uncounted, and the member says why in one line; a head with no ticket to show joins as today
  and says so. The refusals `no ticket` and `the ticket` below are made only by a member whose owner set
  MT_BLOCK_ECONOMY_REQUIRE=1 (its own device's choice, never the network's). "Counting is on" for a session means: the member's
  HELLO_OK said `"wc":1`; only then is a count read, the bound kept, or a STEP held.
- **Own and friends (economy-protocol-spec 4.3's last line):** a session proven the owner's own (DIR-I26: its own device's head,
  member-offer-spec 19's `mine`) or a friend's (economy-protocol-spec 2.2's list, read from the node) carries no ticket and no count
  and has no bound (WC-I3). The member's view of own and friends is the node's (its control port's answer at the join, as 18's
  `public`); unknown: a stranger's.
  *As built (round 968):* the head's proven key against this device's own key, the file of its owner's other computers' keys
  and the keys it serves as a friend (the lists the member already holds for member-offer-spec 18 and 19); no question to the
  node at the join. A ticket shown by such a head is not read (said once).

### 8l.1 Messages
- **HELLO (a join), NEW `"ptk":"<230 hex>"`:** the head's PTICKET (economy-protocol-spec 4.4: 115 bytes), and **`"chn":"<32 hex>"`**:
  the channel's id (16 random bytes the head draws for this session, kind 1). Both signed (round 968: as built, a signature of
  their own, so that MTB2-HD1 and MTB2-HD2 and every join without them stay as they are): NEW **`"hsig3":"<128 hex>"`**, Ed25519
  by the head's key over the bytes `"MTB2-HD3"`, then each with its u32 LE length before it: MTB2-HD1's whole text for this
  HELLO, the `ptk` string as sent, the `chn` string as sent. A member that counts checks it before the ticket; a member that
  does not know the three fields ignores them (unknown fields of a HELLO are skipped, as "pow" and "ctx" were).
- **HELLO_OK, NEW `"wc":1`:** this member counts THIS session (round 968: said only when the join's ticket, channel and
  signature checked and the member knows its slice's units and their active parameters, 8l.7; else the field is absent and the
  session is today's), after "wit" outside the signature. A head that showed a ticket and reads no `"wc":1` sends no count and
  keeps the ticket for another join.
- **T_WCOUNT (type 30; head -> member; a control payload of exactly 222 or 262 bytes; tagged as every control message, I23):**
  the WCOUNT's bytes as economy-protocol-spec 4.2 gives them (kind 1). The member answers nothing (a count is kept or dropped;
  its effect is the bound below). The head sends one every COUNT_STEPS (16) steps or COUNT_ROWS (256) rows since its last count,
  whichever first, and a final one (flag 1) at the session's end before its BYE and at the epoch's end; it signs at a quarter of
  AHEAD (4.3), so an honest chain never waits.
  *As built (round 968):* signed by the head's own key (the receiver's, the key the session proved); the head counts a step when
  it has read the step's ANSWER and that answer passed its own checks (so the amount never passes what the member served); the
  final count is queued before every BYE the head sends in that session.
- **T_WCHAN (type 31, NEW in round 968; head -> member; a control payload of exactly 131 bytes; tagged):** a new channel in the
  same session: channel id (16 random bytes) | PTICKET (115). Sent at the epoch's change (the same ticket while it is valid for
  the new epoch and under half its limit, else another), and when the channel's price reaches half its ticket's limit (another
  ticket). Before it goes the old channel's final count when the member's clock rule would still take it. The member checks the
  ticket as at a join and the channel id as new, and starts the channel's states again; the rows it served and no count covered
  open the new channel on both sides (the head's first count there holds them, the member's `served` starts at them). A session
  does not end and re-join at midnight or at a ticket's limit when its head holds another ticket.
- **ERROR COUNT (code 11, NEW), its text one of:** `no ticket` (a stranger's join without "ptk" or "chn" under MT_BLOCK_ECONOMY=1);
  `the ticket` (4.4's checks failed: its key, its epoch, its head hash against the session's proven head key, the denied list),
  `the ticket is spent`, `no count` (COUNT_WAIT passed in WAITING), `bad counts` (three counts dropped in one session). The join's
  refusals come before a place is taken; the others end the session (the member's BYE after it).
  *As built (round 968):* `no ticket` and `the ticket` are sent only under MT_BLOCK_ECONOMY_REQUIRE=1 (else the join is served
  uncounted); `no count`, `the ticket is spent` and `bad counts` end a counted session and nothing else; the member closes the
  connection after the ERROR (its head replaces it as after any ERROR, I19).

### 8l.2 The member's states (a stranger's session, kind 1; economy-protocol-spec 4.3 made the member's)
```
OPEN --a count kept--> COVERED          COVERED --a STEP answered, served - counted < AHEAD--> COVERED
COVERED --served - counted reaches AHEAD--> WAITING (a STEP read is held, not computed)
WAITING --a count kept--> COVERED (the held STEP computed then)
WAITING --COUNT_WAIT (5 s) with none--> ENDED (ERROR COUNT "no count"; the head replaces it)
COVERED --amount x the price reaches the ticket's limit--> ENDED ("the ticket is spent"; the head opens a new channel: a new join)
any --three counts dropped--> ENDED ("bad counts")          any --the session ends--> CLOSED (its last count kept)
```
- **served:** the rows of every STEP the member answered in this session, refused guesses' rows included (it computed them: the
  same shapes, I2); a STEP held in WAITING is not served until computed. **counted:** the amount of the newest count kept.
  **AHEAD:** 1,024 rows (kind 1, economy-protocol-spec 4.3). OPEN holds as COVERED with counted 0 (the first AHEAD rows are the
  member's risk, by 4.3's design).
- **A count's check** (4.2's list, cheapest first; the first failure drops it, never stored, and counts one drop): the magic and
  size; kind 1; the epoch (its own +-1 near midnight UTC); the channel the session's "chn"; seq above the last kept; the worker key
  its own; the receiver key the session's proven head key (hkey: WC-I2); the ticket id the session's ptk's; the model and slice
  the session's (its block's identity, first, units); A the release's; the amount not below the last nor above served; tier and m
  the session's; the time within 10 minutes of its clock; the signature over the count's domain text (economy-protocol-spec 4.2). *As built
  (round 968):* the checks are the ledger's pure function's (its order and its fourteen reasons), called with the session's
  facts; the tier and m are not judged yet (8l.5).
  **The count's time against its own epoch (round 972).** After those checks a member holds one more, which the ledger's
  function does not make and the ledger's settlement does: the count's time lies in [S - 600, S + 86,400 + 600) seconds, S the
  start of the epoch THE COUNT names (its epoch x 86,400). Outside it the count is dropped (`dropped: its time is outside its
  own epoch (by more than 10 minutes)`) and counts one drop, as any failed check. The allowance is the 600 seconds of the
  count's clock rule (economy-protocol-spec 4.2 and 12b; the ledger's header's own constant, read from it, not copied), and the
  interval is the settlement's own line (economy-protocol-spec 17.3: "its time is outside its epoch"), so that a count a member
  keeps is never dropped by the ledger for its time. Without it a head could sign, near midnight UTC, counts its member kept
  and the ledger dropped: a count of yesterday's epoch timed more than ten minutes into today (the member's clock under ten
  minutes past midnight, the head's ahead), or a count of tomorrow's epoch timed more than ten minutes before it. An honest
  head never signs one: it signs a count in the channel's own epoch, or a final one within 600 seconds after that epoch's end
  (8l.1, 8l.6). The check is mt-wc.h's (`time_in_epoch`), made around the ledger's function, whose bytes and numbers stay.
- **Where a kept count goes (round 968, in place of the control command first written here):** into a file the node reads:
  `counts/<EPOCH>/<CHANNEL>.wc` in the folder of 8l.7, the channel's newest count alone, written whole beside it and renamed over
  it. The count, its ticket and the newest beacon round the member saw are SEALED there to the intake's key (economy-protocol-spec
  4.5, 17.2: the entry a counts file holds); the file's plain fields are those a counts file's row holds. No head's key is
  readable on the disk (KEY-I3, ECO-I19): this is why the file is not the count's plain bytes. The node puts the entry into
  its counts file and bundles it (its lane's half, owed); the member keeps the session's channel, its newest seq and amount in
  memory, dropped at the session's end (P1).

### 8l.3 Failure cases
| Case | Seen | Done |
|---|---|---|
| MT_BLOCK_ECONOMY=0 (until the economy's phase) | nothing | today's: every head served, no ticket read (decision above) |
| a stranger's join without ptk or chn (ECONOMY 1) | `COUNT join: not counted (no ticket shown)` | served as today, uncounted (round 968). Under MT_BLOCK_ECONOMY_REQUIRE=1: `COUNT join refused (no ticket)`, ERROR COUNT "no ticket", no place taken |
| a ticket of another head (its head hash is not the session's proven key's), an unknown ticket key, its epoch out of `valid`, a wrong or missing hsig3, a head that proves no key | `COUNT join: not counted (%s)` | served as today, uncounted (round 968). Under REQUIRE: `COUNT join refused (the ticket)`, ERROR COUNT "the ticket", no place taken. The denied list: `denied.txt`, read at the join when the folder holds one (round 973: 8l.12) |
| a channel id this member already holds this epoch (this run's list, and a kept count's file of that channel on the disk) | the same | the same: uncounted, or under REQUIRE refused "the ticket" (4.1: a worker refuses a channel it holds) |
| a count that fails a check | `COUNT session N: dropped: %s` | dropped; three in a session: ERROR COUNT "bad counts", the session ends |
| a count whose time is outside its own epoch by more than 600 s (round 972) | the same line, `its time is outside its own epoch (by more than 10 minutes)` | dropped, one drop of the three; never stored |
| a head that stops counting | `COUNT session N: a STEP held`, then nothing for 5 s | ERROR COUNT "no count", the held STEP not computed, the session ends; the head's loss of the member (I19) |
| a STEP after the channel's final count with no new channel (round 968) | the same line | ERROR COUNT "no count" at once |
| while a STEP is held: any message but a count or a new channel (round 968) | nothing | left unread behind the held STEP (its header is looked at, not taken); read in its turn when the STEP goes on |
| the ticket's limit reached | the count is kept, then the end | ERROR COUNT "the ticket is spent", the session ends. A head that holds another ticket opens a new channel at half the limit (T_WCHAN) and never comes here; one that holds none says so once and goes on to the limit |
| a count in a session of own or friends, or in any session whose HELLO_OK said no "wc" | `unknown type` | as built (round 968): types 30 and 31 are read only in a counted session; elsewhere they are an unknown message, as to every member before v2.237 (a head never sends one there) |
| the kept count cannot be written (no intake key in rules.txt, the folder, the disk, no random bytes) | `COUNT session N: not stored (%s)`, once a session | the count is still the bound's (kept in memory); the worker's loss is that count's pay, said |
| rules.txt unreadable or malformed at a join (round 968) | `COUNT join: not counted (this member's rules.txt: %s)` | uncounted (or refused under REQUIRE); the head, the same on its side: no ticket shown, said |
| the member's slice is not whole units of the template, or rules.txt names no active parameters for them (round 968) | the same, with its reason | the same: a count names units and their A, and neither side invents them |
| a head with no valid ticket in tickets.txt, or every one shown already (round 968) | `COUNT none: no ticket shown (%s): this session runs uncounted` | the join goes as today |
| the head's count cannot be signed, or no random bytes for a channel (round 968) | a line | that answer's rows are not counted; the next count covers what the head did count |
| a session that crosses midnight UTC | the final count, then a new channel | round 968: T_WCHAN in the same session at the first answer of the new epoch; the member's states start again with the rows not yet counted. A head with no ticket for the new epoch stops counting and says so; its member ends the session at its bound ("no count") |

### 8l.4 Invariants and tests
- **WC-I1:** under MT_BLOCK_ECONOMY=1 a member never computes more than AHEAD rows of a stranger's session beyond the newest count
  it kept (ECO-I17 on the member's side).
- **WC-I2:** a count is kept only when its receiver key is the session's proven head key (I23) and its channel the session's.
- **WC-I3:** no ticket and no count is asked in a session of the owner's own or a friend's.
- **WC-I4:** a join refused for its ticket takes no place.
- **WC-I5:** with MT_BLOCK_ECONOMY=0 the member's bytes and behaviour are today's (no field, no message, no check).
- **WC-I6 (round 968):** counting observes. No value a member computes, no row a head sends and no word a person reads depends
  on a count, a ticket or the bound: the head counts the size of an answer it already read and checked; the member counts the
  size of a step it already answered. The only effects are a STEP that is held and then computed unchanged, a session that
  ends (and is replaced as after any ERROR), and the pacing of WC-I7.
- **WC-I7 (round 968):** in a counted session a head queues a STEP only while the rows queued and unanswered plus the rows
  answered since its last signed count are under 512 (half of AHEAD), or nothing is unanswered. So before any STEP an honest
  head's member is at most 511 rows ahead of the newest count before that STEP in the stream, and never waits. The STEPs, their
  rows and their order are the same as without it; only the moment a STEP is queued moves.
- **WC-I8 (round 968):** a ticket is shown by one session of one head process at a time (the folder `used/<ID>`, made by the
  head that takes it), and a ticket whose join did not come to a counted session goes back to that process's spares.
- **Tests (with the code; fake members and the suite's own head):** WC1 a stranger's join with a valid ptk and chn and counts every
  16 steps: 64 steps served, every count kept, no WAITING; WC2 a head that stops counting at step 40 (MT_BLOCK_TEST_NO_COUNT, a test
  switch): WAITING after 1,024 rows, ERROR COUNT "no count" after 5 s; WC3 a count signed by another key: dropped; three: "bad
  counts"; WC4 the ticket of another head (its head hash changed): refused before a place; WC5 the ticket spent (a limit of 300
  rows at a price of one): ended "the ticket is spent"; WC6 an own session (the member's MT_BLOCK_MINE-style own key): no ptk asked,
  no count, no bound; WC7 a join without ptk under ECONOMY 1: "no ticket"; WC8 ECONOMY 0: the run's bytes the same as today's (a
  regression: the suite's A-cases); WC9 a channel id given twice in one epoch: refused. *As built (round 968):* the cases are
  written in tools/mt-block/suite/test_wc.py and not run yet (every trial is gathered at the end); WC4, WC7 and WC9 each run
  twice, with MT_BLOCK_ECONOMY_REQUIRE=1 (refused before a place) and without (served uncounted, the line said); MT_BLOCK_TEST_
  NO_COUNT=N stops the head's counts after its N-th answered step, MT_BLOCK_TEST_BAD_COUNT=1 makes every count's signature wrong
  (test switches, named); the lab's tickets come from the one-shot `mt-block wc-ticket` (a test one-shot, named). The selftest's
  line: `selftest (round 968): the work count (block-layer-spec 8l): ...` (rules.txt's forms, a slice's units and A, MTB2-HD3's
  text, the pacing's rule; and through the ledger's header with fixed test keys WC1's to WC5's and WC9's shapes in memory, a new
  channel at half the limit and at the epoch's change, the kept count's file opened with the intake's secret). In a build
  without the ledger's header the line says so in capitals and checks the first four alone.

### 8l.5 The tier and m (round 968)
- **How a member learns m: from the counts, and only there.** m is the head's signed word in each count (economy-protocol-spec
  4.2, 7.2): it is fixed for one answer and may change between answers, so no field of the join can carry it, and the session
  has no other message that could. What a member can hold before the first count is the band its own node computed
  (economy-protocol-spec 7.2: its own view of the load, of which a count's m must lie within a quarter).
- **What is built:** the head writes tier 0 (none) and m 1,000 (1x) in every count, because a block session is told neither
  the request's tier nor a load view today. The member judges neither field (the ledger's check is called with "any tier" and
  the band 0 to 65,535).
- **Why this cannot be settled in this lane, exactly:** (1) the band needs the member's own estimate of the load L and the
  capacity C, the directory's sums, which no program computes yet (economy-protocol-spec 7.2 names them; open); (2) the two
  texts disagree on what a member does with a count whose m is out of its band: economy-protocol-spec 4.2 says the count is
  dropped (which, three times, ends the session mid-answer), 7.2 says the worker serves the request to its end and refuses that
  head's next join. The second needs a per-head memory across sessions that is the node's; (3) the request's tier reaches the
  first head from the directory's matching and is not carried to a block session's HELLO.
- **When (1) to (3) are decided:** the node writes one line `m LO HI` into rules.txt and the tier into the join; the member's
  call gains them; nothing else of this section moves. Until then a head that writes a false m is caught by the sample of the
  ledger's side alone.
- **The three blockers, exactly: what is missing, and whose (round 972).**
  (1) *The member's band.* Missing: a number. economy-protocol-spec 7.2 gives m from L_m, the highest load of a model's units,
  each unit's load the swarm's sum of b x w over the sum of w (a counter of the directory's push-sum with a 5-minute epoch), and
  from the slow guard (the root's largest hourly sum over CAP, in META). No program computes b, w, the counter or L_u today, and
  M_MAX, L0 and W_CAP are the economy's numbers, not given. Whose: the counter is the DIRECTORY lane's (mt-swarm.h and mt-view.h,
  the node), b and w are the NODE's (from the counts it bundles), the numbers are the OWNER's with the economy (Q1). The block
  layer's part is one line to read (`m LO HI` in rules.txt) and two arguments of a call that exists: nothing to build before
  the line exists.
  (2) *What a member does with a count whose m is out of its band.* Missing: a decision between two texts. economy-protocol-spec
  4.2 lists "tier and m the session's" among a count's checks (a failed check drops the count, and three drops end the session
  in the middle of an answer); 7.2 says the member serves that answer to its end and refuses that head's next join for 60
  seconds with BUSY. They cannot both hold. Whose: the ECONOMY spec's writer, by the owner's word (member-offer-spec P4, "no
  change breaks an answer", points at 7.2). Whichever stands, 7.2's needs a memory of a head's key across sessions (60 seconds
  of it): the member holds no such list today, and a list of heads kept beyond a session is exactly what KEY-I3 watches (in
  memory alone it is allowed; it is the block lane's to build once the decision is written).
  (3) *The tier.* Missing: a carrier and a witness. A count names the request's tier (economy-protocol-spec 3.4: 0 none, 1 Max,
  2 Fast, 3 Medium, 4 Slow). The head that serves people (head-serve) REFUSES a tier at its start until the program's stage B
  (program-spec 9.1b), so the product's path has no tier to write: the PROGRAM lane's. A plain head knows its request's tier
  (MT_BLOCK_TIER, a row of its table). A member cannot know it: the tier reaches a head from its own user and the directory's
  matching, and no message of a join carries it; a field of the head's own in the HELLO would be the head's word twice (the
  join's and the count's), which checks nothing. What would make "the tier the session's" a check is a tier the member can
  hold against something it did not get from that head (the directory's answer for that ask, signed): the DIRECTORY lane's and
  the economy spec's, not designed.
- **Built of them (round 972): the head's own tier in its counts.** A plain head whose request has a tier writes it in every
  count of that process in place of 0: the row's name `max`, `fast`, `medium`, `slow` (any case) as 1, 2, 3, 4; another name
  (a table from a file may hold any): 0, as before. The member judges no tier, as before (the ledger's check is still called
  with "any tier"), and the ledger multiplies nothing by it (economy-protocol-spec 17.1). It is one byte of a signed count:
  no member computes differently for it and no head sends other rows. m stays 1,000.

### 8l.6 The head's side (round 968)
- **A channel a member session:** at a join (never a probe) of a conversation that is not chained, a head with
  MT_BLOCK_ECONOMY=1 takes a ticket (below), draws a channel id and shows both, signed. Counting is on for that member when
  its HELLO_OK says `"wc":1`. A decoy's sessions show tickets as his do (a member must not tell them apart, 8q).
- **The ticket:** from `tickets.txt` in the folder (8l.7), which the node writes: the first line that is a ticket of this
  head's key, valid in today's epoch, signed by the ticket key when rules.txt names one, and not shown already by any head
  process of this device (the head makes the folder `used/<ID>`; who makes it holds the ticket). With none: the session runs
  uncounted and says so.
- **The count:** kind 1; the worker key the member's proven key; the receiver key the head's; the model's hash, the slice's
  first unit and units by the units template; A the sum of those units' active parameters from rules.txt; the amount every row
  of every step whose answer the head read and checked (a repeated step's answer too: the member counts it the same). Signed
  every 16 answered steps or 256 rows, and final before a BYE.
- **The pacing:** WC-I7. Its price is a prompt's or a replay's feeding in pieces of at most 511 unanswered rows to a counted
  member (a measure owed); a step by step conversation is not touched.
- **A chained conversation is not counted yet (a leftover, named):** its work goes member to member and the head reads no
  answer of every member; its count needs the chain's own rule (economy-protocol-spec 5.2's commitment on the final count).
  A head whose conversation is chained shows no ticket and says so.

### 8l.7 The folder (MT_BLOCK_ECONOMY_DIR; round 968)
What the node (or the engine) writes for mt-block, and what mt-block writes for the node. Text files are lines ended by LF
(CR before it is dropped); hex is lower-case.
- **`rules.txt` (the node writes; read at every join and at every new channel; 256 KB at most):** lines of words separated by
  spaces; `#` starts a comment line; a line whose first word this build does not know is skipped (so the file can grow).
  `net CLUSTER POOL` (64 hex each, once, required: the network's two names, which the signatures' domain holds);
  `tkey EPOCH KEY` (a ticket key, 64 hex, for the tickets whose epoch is EPOCH, sixteen lines at most; **EPOCH 0: of every
  epoch, THE LAB'S SHORTCUT, named**: the release names each epoch's key); `intake KEY` (64 hex, once: the key kept counts are
  sealed to; without it a kept count moves the bound and is not stored); `active MODEL A0 A1 ...` (MODEL 32 hex as the units
  template names it; then one decimal figure a unit in the template's order: the release's active parameters, economy-protocol-
  spec 3.2). A malformed known line refuses the whole file (nothing is counted, said).
- **`tickets.txt` (the node writes; the head reads; 1 MB at most):** a ticket a line, 230 hex; other lines are skipped.
- **`used/<ID>` (the head makes; ID the ticket's id, 32 hex):** an empty folder: this ticket was shown. The node may read it to
  know what to refill; nothing removes one (a ticket is not shown twice, WC-I8).
- **`counts/<EPOCH>/<CHANNEL>.wc` (the member writes; EPOCH decimal, CHANNEL 32 hex):** the channel's newest kept count, binary,
  little-endian: `"DNKC1"` (5) | epoch (u32) | channel (16) | kind (u8) | seq (u32) | amount (u64) | A (u64) | the count's
  price in millionths of a work unit (u64) | the count's flags (u8; 1: final) | len (u16) | the sealed entry (len bytes: the
  count, its ticket and the member's newest beacon round, sealed to the intake key as a counts file's entry) | BLAKE2b-256 of
  every byte before it. Written as `<CHANNEL>.wc.tmp` and renamed. The node reads it when it seals an epoch's counts; a file
  whose hash fails is a write that did not finish and is read again later.
- **`rules.txt` gains `xkey KEY` (round 972; the node writes; 64 hex, once):** an X25519 public key of the node's own, to
  which a member seals what it hands over under 8l.9 (a witness's record holds its head's key: KEY-I3). The node holds the
  secret; how it keeps it (in memory alone, made again at each start; or derived from its device key) is the node lane's. A
  build of before round 972 skips the line (an unknown first word). Without it a member hands over no witness's record.
- **`claims/<EPOCH>/<ID>.xc` (round 972; a head and a member write; the node reads):** an exams' item for the node's bundle, a
  file an item: 8l.9 gives its bytes.
- **`denied.txt` (round 973; the node writes, when it holds the ledger's list; a member reads at a join; 1 MB at most):** the
  denied tickets' ids, an id a line, 32 lower-case hex (the 16 bytes a ticket carries as its id); `#` starts a comment line;
  any other line is skipped. No file: no ticket is denied (as before round 973). 8l.12 gives the rule.

### 8l.8 Shortcuts and leftovers, named (round 968)
- `tkey 0`: one ticket key for every epoch (the lab's). The denied list of tickets: read by the member from `denied.txt` when the node writes one (round 973: 8l.12); the node's writing of it is the node lane's.
- The tier and m: 8l.5. A chained conversation: 8l.6.
- A ticket's id shown to one member and then, after that member's end, the same head's next join takes ANOTHER ticket: the
  rest of the first ticket's limit is not used (simple and safe; a refill costs the head nothing but the reservation's wait).
- The member's list of channels it holds is this run's memory and the kept counts on the disk; a channel whose count was never
  kept and whose member restarted is not remembered (its head gains nothing by showing it again: no count of it exists).
- Every trial is owed: WC1 to WC9; the node's reading of the folder (economy-protocol-spec's cases with the node); the pacing's
  price on a counted prompt; the A-cases with the switch unset against v2.236's bytes.

### 8l.9 The exams' items handed to the node (round 972; economy-protocol-spec 18.1's items of a bundle's exams' part; mt-block v2.239, built, every trial owed)
- **Why:** the ledger takes an exam's claim (EXCLAIM, economy-protocol-spec 18.1) from the head's signed bundle, as an item of
  tag 1, and each witness's own record (WREC, 8n) from that witness's bundle, as an item of tag 2. The node makes and sends the
  bundles; mt-block makes the items. This section is how an item goes from mt-block to the node of its own device: a file, as
  a kept count does (8l.7). Behind MT_BLOCK_ECONOMY=1 and its folder, as all of 8l: unset, nothing here is read or written.
- **The file: `claims/<EPOCH>/<ID>.xc`** in the folder of 8l.7, beside `counts/`. EPOCH decimal; ID 32 lower-case hex. One item
  a file. Binary, integers little-endian:

  | bytes | field |
  |---|---|
  | 5 | `"DNXI1"` |
  | 4 | epoch (u32): the folder's EPOCH |
  | 1 | tag (u8): 1 an EXCLAIM, 2 a witness's WREC: the tag the node gives the item in the bundle's exams' part |
  | 1 | form (u8): 0 the item's plain bytes follow; 1 the item sealed to rules.txt's `xkey` follows |
  | 2 | len (u16): the length of what follows, 1 to 65,535 |
  | len | form 0: the item. Form 1: the item under the ledger's seal (economy-protocol-spec 0.3, the same seal as a kept count's entry: an ephemeral key (32), the ciphertext, a tag (16): the item's length and 48) to the `xkey` key |
  | 32 | BLAKE2b-256 of every byte before it |

  13 + len + 32 bytes. Written whole as `<ID>.xc.tmp` beside it and renamed over it. **ID** is the first 16 bytes of
  BLAKE2b-256(the tag's one byte | the item's PLAIN bytes), so one item has one name whatever its form, and written again
  it replaces itself. A file whose hash fails is a write that did not finish: read again later, as a `.wc` is.
- **EPOCH.** Tag 1: the record's own time (EXDRAW's t, unix ms) divided by 86,400,000: the ledger takes a claim only from a
  bundle of the epoch its record's time lies in (economy-protocol-spec 18.2), so the node puts the item into its bundle of
  that epoch. Tag 2: the UTC day of the member's clock when it kept the record. Named: a witness's record kept seconds after
  a midnight its head's record lies before sits in the next epoch's folder; which bundle a witness's record rides in, so that
  the ledger's run holds it beside its head's claim, is the node's and the ledger's (the item names its own head, conv and j).
- **Tag 1, the head's claim: plain (form 0).** The item is EXCLAIM's bytes (economy-protocol-spec 18.1), type 1: the head's
  EXDRAW with its outcome part, the decoy's channel ids (each decoy session's channel of 8l.6 and every later channel of that
  session, 16 at most), and a verdict a member: BLAKE2b with a 16-byte digest of the member's device key, then 1 PASS, 2 FAIL
  or 3 VOID, 16 members at most, each once. It is the head's own record on the head's own disk, which
  its evidence folder holds plain already (8n's `.exd`); no member's disk holds it.
  *A claim is made only when* the record parses as an EXDRAW whose draw gave an exam (its result 1) and that HAS its outcome
  part, the head's key is the record's, and the verdicts' counts of PASS, FAIL and VOID are the outcome part's three counts
  (what the ledger checks: a claim it would drop is not written). Refused otherwise, with its reason, and nothing written.
- **Tag 2, a witness's record: sealed (form 1), or not written.** The item is the WREC exactly as 8n gives it (448 bytes of
  kind 1, 87 of kind 2). A WREC begins with its head's key, and a member's disk never holds a head's key readably (KEY-I3,
  economy-protocol-spec's ECO-I19): the member seals the item to the `xkey` key (8l.7), with 32 fresh random bytes a seal.
  With no `xkey` line, no random bytes, or a folder that cannot be written, the member writes NO file and says so once a
  process (`XC wrec: not handed to the node (%s): kept in memory alone`); the record stays where 8p keeps it. **Who writes
  it: the witness's own program, for its own node,** at the moment it keeps the record (8p): never the head, which holds no
  WREC and must not (the stranger bit is the member's word, carried to the ledger alone). Every kept WREC is written, of a
  counted session or not: the ledger's check of a draw reads them all (economy-protocol-spec 5.11).
- **Sizes, and the 2,000-byte bundle (economy-protocol-spec 18.1's named limit).** One item a file, and the claim alone in the
  head's file: no witness's record ever rides beside a claim (each goes by its own witness's node), which is the simple and
  strict answer to "a record with four or more full witnesses does not fit". A bundle with no count holds one item of at most
  1,756 bytes (2,000 less the bundle's own 241 and the item's 3). A claim is 8 + the record + 2 + 16 a channel + 17 a member;
  a record is 327 + 361 a full witness + 37 a short one, and its outcome part 109 + 2 a block: with one channel and one
  member and one block judged, a record of three full witnesses fits (8 + 1,521 + 2 + 16 + 17 = 1,564), one of four does not (1,925). **The head never cuts a
  record to fit** (its bytes are signed, and its d reads every witness): a claim above 1,756 bytes is written all the same,
  whole, and the head says `XC claim: N bytes: over the 1,756 a bundle carries today; it waits in its file for the larger
  carriage (economy-protocol-spec 17.2)`. What the node does with it until that carriage exists is the node's. An item above
  65,535 bytes (a record of more than 180 full witnesses) has no place in an exams' part at all and is not written, said.
- **(round 979) Which channels a head's claim names, and a count's time against its record's.** The ledger's round L10
  gives back a decoy's paid channels by the ids its claim names (economy-protocol-spec 21.3): the head names every
  channel of the decoy's sessions on which it signed a count, and never changes a count's time for a decoy: 8q, "What
  the ledger's round L10 asks of the head".
- **What is NOT built, and why (found in the reading, round 972): the head's own call.** A head of today makes an exam's
  record as its draw part alone (8p: sealed when the draw is known, kept as a `.exd` for a "yes"). Nothing makes the outcome
  part (8n gives its bytes; no code calls its maker) and nothing gives a decoy's members a verdict: a decoy's end says "the
  verdicts HS3.5's" (8q). The ledger takes a claim only with an outcome part whose counts are the verdicts'. So no head can
  honestly claim today, and this round invents neither an outcome nor a verdict: the claim's maker and the file are built and
  checked as pure functions, and the head calls them when HS3.5 gives a decoy its verdicts and the decoy's end writes its
  outcome part (the call's place: the decoy's end, after the outcome part is appended to the `.exd`). Until then the maker is
  reached only by a test one-shot (below). A witness's record is real today and is wired.
- **The test one-shot (named; for the suite and for the end's trial of an epoch from files):** `mt-block xc claim <record
  file> <KEYHEX:V[,KEYHEX:V...]|-> [<CHANNELHEX[,...]>]` makes the claim's file from a record with an outcome part (the record's
  head key is taken as the caller's: the one-shot signs nothing and checks no signature); `mt-block xc wrec <wrec file>` hands
  one WREC over as a member does; `mt-block xc open <file> [<secret, 64 hex>]` prints a file's epoch, tag, form and item (a
  sealed one opened with the secret); `mt-block xc pub <secret, 64 hex>` prints the X25519 public key of a secret, for a lab
  `xkey` line. All need MT_BLOCK_ECONOMY=1 and the folder but `open` and `pub`; in a build without the ledger's header `claim`,
  `wrec`, `pub` and the opening of a seal say "not in this build".
- **Failure cases.**

  | Case | Seen | Done |
  |---|---|---|
  | MT_BLOCK_ECONOMY unset, or no folder, or a build without the ledger's header | nothing | no file, no line (XC-I1) |
  | a member keeps a WREC and rules.txt has no `xkey` line, or cannot be read | `XC wrec: not handed to the node (%s): kept in memory alone`, once a process | no file; 8p's memory as before |
  | no random bytes for the seal; the folder or the file cannot be written or renamed | the same line with its reason, once a process | no file (a `.tmp` may stay: the node reads `.xc` alone) |
  | the same item handed over twice | nothing | the same name: the file is replaced by the same item |
  | a record with no outcome part; a draw that gave no exam; verdicts whose counts are not the outcome's; a member twice; more than 16 members or channels; a key or a channel of a wrong size; a verdict that is not 1, 2 or 3 | the maker's reason (the one-shot: on stderr, exit 1) | nothing written (XC-I3) |
  | a claim above 1,756 bytes | `XC claim: N bytes: over the 1,756 a bundle carries today ...` | written whole; never cut |
  | an item above 65,535 bytes | `XC claim: N bytes: more than an item of a bundle can be: not written` | nothing written |
  | the node is not running, or reads nothing | nothing | the files wait; mt-block removes none and reads none back |

- **Invariants.** **XC-I1** with MT_BLOCK_ECONOMY unset nothing of this section is read, written or said. **XC-I2** no head's
  key is readable in a file a member writes here: a WREC is written sealed or not at all. **XC-I3** a claim is written only
  from a record with an outcome part whose counts are its verdicts', and no byte of a record is cut or changed to fit a size.
  **XC-I4** handing over observes: an item is written after its record exists, by code that record's making does not wait for
  in any way a session can see (the member writes after it has sent or missed its T_WIT and kept its WREC); a write that fails
  changes nothing but the one line. **XC-I5** one item a file, one name an item.
- **What the node does (its lane's; the words this side relies on):** it reads every `claims/<EPOCH>/*.xc` whose hash holds;
  opens a form 1 with its `xkey` secret; gives the item to the bundle's exams' part with the file's tag, in a bundle of the
  file's epoch signed by this device's key (the worker key: for tag 1 the record's head key, for tag 2 the witness the WREC
  names); and removes or moves the file when its bundle has its answer or its epoch is too old to be taken. A sealed file
  whose secret is gone (a node that keeps it in memory alone, started again) opens for nobody: that record is lost, which
  lowers a draw's label and faults nobody.
- **Tests (tools/mt-block/suite/test_xc.py; written in round 972, NOT RUN):** XC1 `xc claim` on a record with an outcome part
  built in the case: the file's frame, hash, name, epoch, tag 1, form 0, and the item byte for byte the case's own EXCLAIM;
  XC2 the maker's refusals (no outcome part, counts that differ, a member twice): exit 1, no file; XC3 the switch unset: no
  file, the one-shot says so; XC4 a record of four full witnesses: written whole, the line of 1,756; XC5 `xc wrec` with an
  `xkey` line: a form 1 file whose bytes hold no byte run of the head's key, opened by `xc open` with the secret to the same
  WREC; without the line: no file, the line said; XC5w (needs a witnessing session: a member of test_exams.py's SX6 run with
  the folder set) the same check on a real witness's file, by `--after`; WC10 the count's time against its epoch (a suite
  cannot steer a member's clock to a midnight: the case reads the selftest's line, whose fixed clocks are the check, and says
  so). The selftest's line: `selftest (round 972): ...` (the frame's make and read and four refusals; the time rule's eight
  cases; the tier's names; DNEX4, 8l.10; with the ledger's header: a claim made and read back by the ledger's own reader, its
  refusals, a WREC sealed, opened and found without its head's key, a count out of its epoch dropped and one inside kept, a
  head's tier in its count). In a build without the ledger's header the line says so in capitals and checks the first four.

### 8l.10 EXEV to the byte, for a ledger: DNEX4 (round 972; integrity-spec 6b, 9.6b; economy-protocol-spec 18.9; a format and its pure functions, tools/mt-block/mt-ev.h; nothing writes one in a session)
- **Why:** levels 3 and 4 of the ladder apply on EXEV evidence (integrity-spec 6b), and the ledger can take none today for two
  reasons its spec names (economy-protocol-spec 18.9): the record is made inside mt-block.cpp, not in a header another program
  can include; and level 3 counts accusers of three different networks, while no byte of a record says any key's network (the
  lab's stand-in is a file of the head's own, MT_BLOCK_NETS). DNEX4 is the record to the byte, in a header that needs mt-id.h
  and mt-draw.h alone (no ledger header: it is the published tree's), with each key's network inside what the accuser signs,
  and the DeepNile network's own two names inside the signature's text.
- **Nothing existing moves.** DNEX1 and DNEX2 (9.6b, 6c), their files, their gossip and the ladder that reads them are byte
  for byte what they were: no head writes a DNEX4, no reader of `.exev` files takes one, in this build. DNEX3 is not used here:
  7z keeps that name for a second reading's record (votes of two conversations, owed with HS3.5).
- **Bytes** (integers little-endian; the first fields are DNEX2's, in DNEX2's order, so a head fills a DNEX4 from what it
  holds for a DNEX2):
  `"DNEX4"` (5) | accuser key (32) | examinee key (32) | t (u64, unix ms of the verdict) | block (32: its identity's 32 hex
  characters as bytes) | split (u32) | last (u32) | width (u32, 1 to 65,536) | conv (8) | kind: len (u16) and its bytes |
  n_tok (u32, 4,096 at most) x token (u32) | n_msg (u32, 1 to 4,096) x (pos0 (u32) | rows (u32, 1 to 512) | SHA-256 of its
  input rows (32)) | failed (u32, below n_msg) | n_votes (u32, 64 at most) x (voter key (32) | the answer's hash (16) | the
  voter's signature of its vote statement (64; zeros: unsigned, the accuser's word) | **the voter's network (8)**) | SHA-256
  of the rows file EXRW (32) | **where the networks come from (u8)** | **the accuser's network (8)** | **the examinee's
  network (8)** | sig (64). 65,536 bytes at most.
  **A network (8 bytes):** type (u8) | 7 bytes: type 0 not known (7 zeros); 4 an IPv4 /16: its two bytes, then 5 zeros; 6 an
  IPv6 /48: its six bytes, then a zero; 1 a tag (the lab's networks by tag): the first 7 bytes of BLAKE2b-256 of the tag's
  text. Any other type, or a byte that should be zero and is not, is not a DNEX4. **Where from:** 1 the accuser's own link (the
  /16 or /48 of each key's address as the accusing head saw it: integrity-spec 5's NET); 2 the directory's cards (each key's
  provider network); 3 a file of the accuser's (MT_BLOCK_NETS: THE LAB'S STAND-IN, named).
  **sig:** Ed25519 by the accuser's key over `"DNILE-EXEV4"` | the cluster's name (32) | the pool's name (32) | every byte
  before the signature. The two names are rules.txt's `net` line (8l.7), the ones every message of the ledger carries in its
  signed text: a record signed in one network verifies in no other, and the same record of a test network is no evidence in
  the real one.
- **What its keys sign, said plainly.** The ACCUSER signs every network in the record, its own, the examinee's and each
  voter's: they are the accuser's word, as the record's votes of zeros are. A VOTER's own signature is over its vote
  statement (6c: `"DNILE-VOTE1"` and 172 bytes), which names no network, and that statement is not changed here: it is signed
  in every session of today's members, and changing it would change the bytes of a wire in use. So a ledger that counts
  "three networks" from DNEX4 records counts the accusers' words about networks. Whether that is enough for level 3 (an
  accuser that lies about its own network gains a vote of the three; one that lies about the examinee's or a voter's changes
  which verifier's word counts) is integrity-spec 6b's question and the owner's, not settled here; the byte "where from" is
  there so that a ledger can take only records whose networks come from a source it trusts.
- **The pure functions (mt-ev.h, namespace mtev):** `net_of_text` (a network's 8 bytes from the head's own text of it: `a.b`,
  12 hex digits, a tag, or empty) and `net_ok`; `ev_body`, `ev_seal` (signs), `ev_read` (the form alone, every bound above),
  `ev_check` (the signature under the two names), `ev_hash` (SHA-256 of the record: the name a penalty's record and a
  verification's record give an EXEV), `ev_votes` (which votes are their voters' own signed word, from the record alone: the
  chain over the messages 0 to failed and the statement rebuilt, as 6c; a second copy of that rule, compared in the selftest
  with mt-block.cpp's own on one record), `ev_from2` (a DNEX2's bytes into the fields, networks unknown).
- **Not here:** a verification's record with its verifier's network (EXVF, "DNXV1": a verifier's network has no witness but
  itself or the directory; the same question); the rows file (EXRW is not signed and is named by its hash: unchanged); who
  submits a DNEX4 to the ledger and in which statement (economy-protocol-spec's; the ledger makes every penalty by the lab's
  line today).
- **Invariants:** **EV4-I1** a DNEX4 that reads is signed over the two names: `ev_check` with other names fails. **EV4-I2** its
  votes' verdicts are those of the same record as a DNEX2 (the selftest's comparison). **EV4-I3** no session, file or gossip of
  this build carries a DNEX4.
  **(round 981)** EV4-I3 as it stands from v2.245: no session and no gossip carries a DNEX4; ONE file does, the evidence
  file of 8l.14, written only by a decoy's own head process with MT_BLOCK_ECONOMY on and its evidence file named. DNEX1
  and DNEX2, their files, their gossip and the ladder are still byte for byte what they were.

### 8l.11 Round 972's shortcuts and leftovers, named
- The head's claim is not called by a head (8l.9): it waits for HS3.5's verdicts and the outcome part's writing at a decoy's
  end. The decoy's channel ids are not gathered yet (each decoy session's channels of 8l.6): with that call.
- The `xkey` line and the reading of `claims/` are the node lane's (round 971). A node that writes no `xkey`: no witness's
  record leaves a member.
- A witness's record and its head's claim reach the ledger in two bundles of two devices; that both are in one run of the
  ledger is not arranged by this layer.
- DNEX4 is a format: no writer in a session, no reader in the ladder, no EXVF beside it; what a ledger may count from the
  accuser's word about networks is open (8l.10).
  **(round 981)** One writer now: 8l.14 (a file for this device's node, beside the DNEX2 a plain head's decoy writes). No
  reader in the ladder and no EXVF beside it, as before; what a ledger may count is as open as it was.
- The tier a plain head writes is its own word; head-serve writes none (8l.5).
- Every trial is owed: XC1 to XC5, XC5w, WC10; the node's reading of `claims/`; an epoch from files with a claim made by
  `xc claim` and a real witness's record; the A-cases with the switch unset against v2.238's bytes.

### 8l.12 Round 973: the denied tickets' list, rules.txt read once a change, a member that shows no key (mt-block v2.240; built, every trial owed)
- **The denied tickets' list (8l.3, 8l.8's leftover).** *The form, proposed to the node lane (named: the node writes nothing
  yet; it may take this form or change it, and the reader follows):* `denied.txt` in MT_BLOCK_ECONOMY_DIR as 8l.7 gives it.
  The node writes it from the ledger's list once that list's root in a proven META is not zeros (economy-protocol-spec
  17.3 names the list as waiting), checking the list against the root BEFORE it writes; it writes the file whole
  (`denied.txt.tmp`, renamed), and removes nothing a member holds. *The member:* at a join, after the ticket's own checks
  (its key, its epoch, its head) and before the channel is held, a ticket whose id is a line of the file is not taken:
  `COUNT join: not counted (a denied ticket (denied.txt: the ledger's list))`, served uncounted as any ticket that fails
  (refused only under MT_BLOCK_ECONOMY_REQUIRE=1). The file is read when its time or size changed since the last read. A
  file that is there and cannot be read whole (over 1 MB): no ticket is taken while it stands (`denied.txt cannot be read,
  or is over 1 MB`: the member cannot tell a denied ticket from a good one). The member trusts its own node's folder as it
  trusts rules.txt. **WC-I9:** a member holds no channel under a ticket its folder's `denied.txt` names. A ticket denied
  AFTER its channel was opened is not ended by this (named: the ledger's own rule for such a ticket stands, economy-protocol-spec's
  failure cases; ending a live channel on a list's change is a rule for the economy's lane; **(round 978)** that rule exists now,
  economy-protocol-spec 20.3 (c), and 8l.13 builds the member's side of it). The head does not read the file (its
  node gives it no denied ticket).
- **rules.txt read once a change (round 972's named leftover).** Where a member hands a witness's record over (8l.9) it
  reads rules.txt through a kept copy: read again only when the file's time or size differs from the kept read's; a read
  that fails is not kept. A join and a new channel read the file as before (8l.7's "at every join").
- **A member that will show no key says no "wc" (round 968's named corner).** A count names its member by the key the
  member's HELLO_OK shows. A member whose HELLO_OK will hold no key for this HELLO (the HELLO carries no idv of 2 or more
  or no one-time key, or the member's test switch MT_BLOCK_TEST_ID=nokey) reads no ticket: `COUNT join: not counted (this
  member shows this head no key (its HELLO_OK will hold none): a count could not name it)`, served uncounted, no channel
  held, no "wc" in its HELLO_OK; so it never waits at its bound for counts its head cannot sign. Under
  MT_BLOCK_ECONOMY_REQUIRE=1: refused as "the ticket". **WC-I10:** a HELLO_OK that says "wc":1 holds its member's key.
- **Left, named.** `mtev::ev_votes` stays a second copy of the vote's rule: making the two one is not a move of code (the
  live rule hashes with mt-block.cpp's SHA-256 over its own Exev struct, the header with mt-draw.h's over its own Ev;
  one copy puts the live vote's statement on code it never ran on): plan 08's, with a run.
- **Tests (written, not run; suite/test_inlog.py's second part):** WC11 (a member whose folder's denied.txt names the
  head's ticket: served, not counted, its line; the same ticket without the file: counted); WC12 (a member under
  MT_BLOCK_TEST_ID=nokey with the economy on and a head that shows a ticket: no "wc", its line, the session served and
  never held).


### 8l.13 Round 978: a ticket denied after its channel opened (economy-protocol-spec 20.3 (c); mt-block v2.243; built, every trial owed)
- **The rule.** A member that holds a channel reads its folder's `denied.txt` again (8l.12's reader: the file is read only when
  its time or size changed, else one look at the file's time) **after each count it keeps** on that channel. When the
  channel's ticket is a line of the list now: the ledger's `wbound_denied` ends the bound (state ENDED, end 4), the member
  says `COUNT session N: its ticket is in denied.txt now (the ledger's list): the channel ends (block-layer-spec 8l.13,
  WC-I11)` and ends the session as its other count endings do, with **ERROR "the ticket is denied"** (the text the
  ledger's header names for end 4). The count that was kept stays kept and stored: the ledger judges what a denied
  ticket's counts are worth, not the member.
- **When it is looked at, and when not.** Only after a T_WCOUNT that passed every check (never at a STEP, never on a timer:
  a session that gets no further count ends by its bound's own wait, as before). A T_WCHAN is checked as a join is (8l.12:
  a denied ticket opens no new channel; the drop's line). Behind MT_BLOCK_ECONOMY as all of this path; in the form without
  the pay path the call is a stub that says no.
- **Failure cases.** No `denied.txt`: nothing (as 8l.12). The list there and not readable whole (over 1 MB) **after** the
  channel opened: the channel goes on (named: at a join such a list takes no ticket; ending every live channel on a file
  that cannot be read would let a damaged file stop a member's work; the next readable list decides). The file changed
  back (the ticket no longer listed) after the end: the session is over; a new join shows a ticket again. A member with two
  sessions under one ticket: each ends at its own next count.
  **(round 979) The list not readable after the channel opened, case by case** (the behaviour is round 978's; the text
  is completed). (a) Over 1 MB, or a read that fails while the file is there (another program holds it; the disk's
  error): the look after a kept count answers "not known", **the channel goes on** and one look is made again after
  the next kept count; the member says nothing a count (no line: a damaged file would write one a count). (b) The
  file gone after the channel opened (the node writes it beside and renames: a reader never sees none between two
  lists; gone means removed): as no list: nothing is denied. (c) A list read whole whose lines are not ids: those
  lines are skipped (8l.12); the rest decides. (d) The list readable again and naming the ticket: the channel ends
  at that count (WC-I11 from that count on). Why (a) is not "end the channel": the member's own node's folder is
  trusted as rules.txt is, but a file that cannot be read says nothing about THIS ticket, and ending every live
  channel of a member on a file's damage would let one bad write stop its work; what the member may have served on
  a ticket that was denied meanwhile is bounded by its bound (8l.2) and judged by the ledger, which holds the list.
  At a JOIN the same file takes no ticket (8l.12): there nothing was served yet and refusing costs nothing. **WC-I12
  (round 979):** a list that cannot be read ends no channel and opens none.
- **WC-I11 (round 978):** a member serves no step on a channel after the count at which its folder's list named the
  channel's ticket. **Not changed:** what a member computes, a head's side (it reads no list), a session with no channel.
- **Test (written, not run):** WC13 and WC13n (suite/test_inlog.py's second part): a member with a counted session; the ticket's id
  written into its folder's denied.txt after the first count; at the next count its line and the head's log `ERROR` text
  "the ticket is denied"; the same run without the file's change ends as before.


### 8l.14 Round 981: the evidence file the node carries (directory-spec 3b.13b's `--pay-evidence`; open item G.30 (h); mt-block v2.245; BUILT for the plain head's decoy, NOT RUN; the served conversation's hidden exam: text only)
- **What was there, read before a line was written.** The node carries to the ledger each record it finds as
  `evidence/EPOCH/ID.ev` in the work folder (directory-spec 3b.13b; round 977) and names the block layer as the writer;
  no build wrote one (EV4-I3). A head makes a failed exam's record in ONE place: plan 06.7's DNEX2, at the end of a decoy
  that is a process of its own (`MT_BLOCK_EXAM=1`: the plain head's decoy child, started as that head's last act after
  the person's answer; head-serve refuses the variable). A served conversation's hidden exam (8q) ends with counts and a
  verdict (HS3.5a's wiring) and holds no record at all: see "The served conversation's exam" below.
- **Who writes, and behind what.** The ACCUSER's own head, on its own disk, for each DNEX2 it writes. Three things must
  hold, or nothing of this section is reached: (i) `MT_BLOCK_ECONOMY=1` with `MT_BLOCK_ECONOMY_DIR` (8l.7's folder, the
  node's work folder), in the form with the pay path (the form without it writes none: its switch reads off); (ii) the
  evidence's existing switch: the head's evidence file is named (`MT_BLOCK_TRUST`, or `MT_BLOCK_EVIDENCE`), the condition
  under which a DNEX2 is written at all; (iii) the process is a decoy (`MT_BLOCK_EXAM=1`). A member never writes one: a
  DNEX4 holds its accuser's key, and a head's key is never readable on a member's disk (KEY-I3; 3b.13b's own condition).
- **The record.** The DNEX2 just written, taken to the byte by `mtev::ev_from2` (8l.10: the same accuser, examinee,
  time, block, split, last, width, conversation, kind, tokens, messages, failed message, votes with their voters' own
  signatures, rows hash), then each key's network and where the networks come from, then signed again by the accuser's
  key under the network's two names (`rules.txt`'s `net` line, 8l.7) by `mtev::ev_seal`, which reads its own bytes back
  or gives nothing. The DNEX2, its rows file, its line in the evidence file and its copy in the ladder's folder are
  written first and are not changed by any of this (9.6b, 9.6c as they stand).
- **Each key's network (the rule; 8l.10's "where from").** The head holds a text for a member's network already: its
  candidate's (round 275: the candidates list's `@tag`; the route's NET its own node wrote beside a card, integrity-spec
  5's NET; else the /16 of the address it dialed), and, in the lab, `MT_BLOCK_NETS`' line for a key. A key's text is
  `MT_BLOCK_NETS`' line when the file names the key, else its candidate's. **The record's source is the examinee's:**
  3 (a file of the accuser's, THE LAB'S STAND-IN) when the examinee's text came from `MT_BLOCK_NETS` or is a tag; else 1
  (the accuser's own link). Under 3 every key's text is taken as it is (`net_of_text`: an IPv4 /16, an IPv6 /48, a tag;
  none: not known). Under 1 a key's network is taken only when its text is the candidate's own and reads as an IPv4 /16
  or an IPv6 /48 that can be routed between networks; a tag, a text from the lab's file, a loopback, private, shared,
  link-local or multicast range: NOT KNOWN (type 0). The accuser's own network: `MT_BLOCK_NETS`' line of its own key
  under source 3, else not known (a head does not know its own public address; its node does: named below). Source 2
  (the directory's cards) is written by no build. The texts are taken at the outvote, where the DNEX2's parts are kept.
- **The file, to the byte (3b.13b's table, repeated).** `"DNXV1"` (5) | epoch (u32 LE) | form (u8) 0 | len (u16 LE) | the
  DNEX4 (len bytes, 5 to 65,535) | BLAKE2b-256 of every byte before it (32). 12 + len + 32 bytes. Its place:
  `evidence/<EPOCH>/<ID>.ev` under the work folder; EPOCH decimal, the UTC day of the head's clock when it writes; ID 32
  lower-case hex, the first 16 bytes of SHA-256 of the DNEX4. Written whole as `<ID>.ev.tmp` in that folder, then renamed.
  `mtev::evf_make`, `evf_id`, and `evf_read` (the node's reader's rule, a second copy for the selftest; the node's own
  is the check).
- **A record's states at the head.** NONE (no DNEX2: nothing) -> MADE (the DNEX4 sealed and read back) -> WRITTEN (the
  `.ev` there under its name) | THERE (a file of that name already stood) | NOT WRITTEN (one of the failure cases; its
  line; the DNEX2 stands). The node's states follow (`.ev` waiting, `.ev.done` answered or refused): never the head's.
  The head writes once and never again: no retry, no later process (named below).
- **When it runs, and why no person's answer or wait can move.** Inline, where the DNEX2 and its rows are written today
  (the decoy's end, after its last vote's wait): that process was started for the decoy and serves no person (EX-I2,
  EX-I3: the person's own answer ended before the decoy's process began, in another process). No helper thread is
  needed for that reason, and none is added. The work is one read of `rules.txt` (its kept copy), one signature and one
  file of at most 65,579 bytes. The network texts are read at the outvote, in the same process, under the same three
  conditions. A head-serve process reaches none of it (it never holds `exam`).
- **Failure cases (each: one line `EXAM EVIDENCE member N (port P): its DNEX4 for this device's node: not written: WHY`,
  the DNEX2 and the decoy's verdicts stand, the head goes on).** The work folder is not there, or `rules.txt` is not
  readable or has no `net` line: not written (the two names are what the record is signed under; the head never makes
  the node's folder). `evidence/` or `evidence/EPOCH` cannot be made: not written. **A file of that name already
  there** (`ID.ev`, or the node's `ID.ev.done`): left as it is, said (`already there`); the same DNEX2 with the same
  networks under the same names gives the same bytes and so the same name (Ed25519 here is deterministic). The same
  record under another day's folder is not looked for (3b.13b: the ledger answers the second "seen"). **The disk full,
  or a write or a close that fails:** the `.tmp` is removed (the head's own unfinished file; if that fails too it stays
  and is no `.ev`: the node reads no name of 39 characters), not written. The rename fails: the same. **A record of
  65,536 bytes** (a DNEX4 may be that long; the file's length is a u16): not written, said with its size; a DNEX2 near
  its own limit grows by 8 bytes a vote and 17 once, so this is the DNEX2s of 65,400 bytes and more. The DNEX2 does not
  read as one or names another accuser (cannot happen from the head's own record; checked all the same): not written.
  The DNEX4 does not read back after its seal (a field out of 8l.10's bounds: the kind over 4,000 bytes is cut before,
  the tokens over 4,096 were refused before): not written. A record above 2,000 bytes is WRITTEN and said so: the node
  holds it as `large` until its path carries more (3b.13b).
- **Invariants.** **EVF-I1** a file this section writes is read by the node's rule (`evf_read`) under its folder's
  epoch and its own name, and gives back the record's bytes. **EVF-I2** the record in it verifies under `rules.txt`'s two
  names (`ev_check`) and under no others, and its votes' verdicts are the DNEX2's (EV4-I2). **EVF-I3** with
  `MT_BLOCK_ECONOMY` unset, with no evidence file named, or outside a decoy's own process, no byte of it exists and no
  statement of it runs; the DNEX2, its rows and its ladder copy are the same bytes with it and without it. **EVF-I4** a
  file whose name is there is never written over, and the head removes or renames no `.ev` and no `.ev.done`.
  **EVF-I5** the networks in a record are of ONE source, the byte's; a key whose text is of another source is written
  "not known", never mixed in. **EVF-I6** no member process writes an evidence file.
- **The served conversation's exam (8q): what is written here and what stops, with both readings of HS3.5d.** A hidden
  exam's FAIL is, by design 3.8, a first verdict that a second and a third reading follow, and only the third's outcome
  is evidence; HS3.5c (the readings) is not built and HS3.5d (the form of that evidence) is the owner's open decision.
  Today such a decoy keeps no vote's signature and no rows after its end, so there is nothing to put in a file.
  **If the decision is "DNEX4 in DNEX3's place":** the record of the third reading is a DNEX4 made at the outcome's
  helper (the state RECORDED, before DONE), and it goes through this section's writer unchanged (`evf_write` takes any
  DNEX4); what must be added is the decoy's kept votes and rows (HS3.5c's) and a rule for which conversation's votes the
  one `failed` message and its vote list hold (a DNEX4 has room for one conversation's). **If the decision is "DNEX3
  stays"** (an EXEV of two conversations' votes): the node's file reads only a record that opens `DNEX4` under form 0,
  so either the wrapper gains a form or a second magic (the node lane's and the ledger's to take, with the ledger's
  reader of kind 9), or a DNEX3 is carried as two DNEX4s that name each other (a field no DNEX4 has).
  Nothing of either is built. **Stopped here for the code.** **(round 987) Decided: DNEX4, one form (plan 12 Q51,
  decision 298):** built as 8q "Round 987: plan 12's answers in mt-block" (3) says; the reading's kept parts still wait.
- **Named shortcuts and limits.** (a) The networks' sources: the lab's file and the head's own dial; the directory's
  cards (source 2) are read by no build, and a head behind its own node's link sees a loopback address unless the node
  wrote a route, so outside the lab most networks are "not known" until source 2 or the node's word is taken. (b) The
  accuser's own network is not known outside the lab. (c) The epoch is the writing clock's day; a record's own `t` may be
  the day before (a decoy over midnight): the node sends by the folder, the ledger judges the record's time. (d) No
  retry: a record not written (a full disk) is not written later; its DNEX2 line stays in the evidence file, and a
  one-shot that makes the file from a kept DNEX2 is owed (it needs the networks, which the line does not hold). (e) Most
  real records are above 2,000 bytes (120 bytes a vote, 40 a message, 4 a token): they wait at the node as `large`. (f) A
  plan 06.7 FAIL is one conversation's clear majority (E6); the ledger does nothing on it today (economy-protocol-spec
  20.6), and what it may count is 8l.10's open question. (g) The head's decoy as a second process is itself plan 06.5's
  named lab shortcut.
- **Tests.** The selftest's line "(round 981)": the file's bytes against a vector made from the node's reader's rules
  outside this code (its 12 fixed bytes, its hash, its name), read back by `evf_read`, eight refusals (another epoch,
  form 1, a changed byte, a length that is not the file's, another name, a record that is not a DNEX4, a cut file, a
  record of 65,536 bytes not made); a DNEX2 made into a DNEX4 under both sources with the rule's cases (a tag under the
  link's source not known, a private range not known, a voter the file does not name), its signature under the two
  names, its votes' verdicts the DNEX2's. No file is written by the selftest. **Written, not run:** X10v
  (run_suite.py): X10's decoy with a noisy lead, the economy on with a folder that holds `rules.txt`, `MT_BLOCK_NETS`
  naming the three keys: one `.ev` under today's folder whose bytes the case reads by the table above, its record a
  DNEX4 of source 3 naming the cheater, the head's line; the same run with the economy unset: no `evidence` folder and
  the DNEX2 line as X10's; the same with no `rules.txt`: the "not written" line and the DNEX2 line. Owed and not
  written: the file read by a real node with `--pay-evidence` and answered by a ledger (PY27's real half).


## 8m. A local card: this computer's members for asking found by its own head (decision 260, ebb37b1e; round 519; specified 28 Nov 2026 before its code)
- **Why:** a member started only for asking (program-spec 56, LA-E2: its offer `public` true, its door not given, it serves this
  computer's own head alone) writes no card (LA-R1: MT_BLOCK_CARD_OUT empty, so the directory never lists places no other device can
  open). But head-serve under `"cuts":"choose"` takes members by their cards only (7z: "given addresses count only by their cards";
  chain-spec 26.7), so its own computer's members for asking were never candidates of its own head: the computer could not ask with
  the parts it holds unless it shared them. Decision 260: such a member writes a **local card**, to a local folder the node never
  publishes, and the head reads that folder by the same rules as any card.
- **The folder:** NEW variable `MT_BLOCK_LOCAL_CARDS=<folder>`, one name for both sides: a member writes its local card there; a
  head-serve reads it. The engine's value for both (proposed placeholder `{local_cards}`: `{data}/D/local`, a folder of the user's
  own data that mt-node is never given: not `--dir-cards`, not `D/own`), the program session's closed list first; **not** in
  tools\release\profile.json until then. Unset (today's, the lab's): nothing written, nothing read.
- **The member's side:** with MT_BLOCK_LOCAL_CARDS set, the member writes `<folder>\local-{first}-{last}.card`: the same card bytes
  as MT_BLOCK_CARD_OUT's (directory-spec 4a, sealed by its key, the same proof of MT_BLOCK_CARD_D, the same fields), with field 11
  its loopback address (127.0.0.1 and its port: the head dials it on this computer, no route, no door) and no field 18; written as
  .tmp and moved over the old one, again at every half of its time to live and at a change of its places or state, as its published
  card is (the same writer, a second path). Independent of MT_BLOCK_CARD_OUT: a kept member (sharing) may write both, a member for
  asking only the local one. At its clean end (BYE to all, stop now's end, its process's exit path) the local card is moved to
  `.card.gone` (never deleted: the head reads only `.card`); a crash leaves it until its time to live (3,600 s) or the member's next
  start over it.
- **The head's side:** head-serve, `"cuts":"choose"` with `members` null, reads `MT_BLOCK_LOCAL_CARDS` beside its node's view
  (MT_BLOCK_CARDS) every MT_BLOCK_CARDS_POLL_MS, each `.card` there by the very rules of a view's card: the cheap checks and the
  proof (check_but_proof), its time to live, its block (field 6, the template's MODELHEX), its kind, the reach (7z's HS-I23 to HS-I25:
  a local card's key is this device's, so it is class `own` under any reach; a card of another key found there is judged by its own
  key's class like any card), the greeting's key equal to the card's (I23, CH-I98), chain-spec 26.7's choice and 26.13's guards. A
  key with a card in both folders: one candidate (the view's card first; the local card's loopback address only when the view's has
  no route that answers). Nothing of a local card goes to the node (no `dir` line names it; DIR-I19's "the head's own measures"
  holds: its trips and steps are measured as any member's). With `members` given (a list), 7z's rule as before: those addresses
  by their cards only, the local folder's cards included as cards.
- **Failure cases:** the folder unset (today's); missing or unreadable (said once a minute, no local card read); a card there that
  fails a check (refused and said once, as a view card: `CARD refused (local-..)`); a stale card of a member that crashed (its
  greeting fails: I19's short bar on the address, its time to live ends it); a local card whose member is a kept member's twin on
  the same layers (one key, two processes: CH-I107's order); a card written while a head reads (the move makes each read whole);
  the node given the folder by mistake (a lab error: the node then publishes nothing of it unless the cards are of its view's wants
  and pass its checks; named, LCD-I1 is the engine's to keep by its values).
- **Invariants:** **LCD-I1** a local card is written only to MT_BLOCK_LOCAL_CARDS, which no node of the network is given (the
  engine's value), so no other device learns of a member for asking; **LCD-I2** a head takes a local card only by every rule a view's
  card meets (no check skipped for being local); **LCD-I3** with MT_BLOCK_LOCAL_CARDS unset a member's and a head's bytes are today's;
  **LCD-I4** a member for asking is found by its own computer's head under `"cuts":"choose"` whenever its local card is fresh and
  its places are free.
- **Tests (with the code; head-serve on the mini's head on the CPU, fake members):** LCD1 a member with MT_BLOCK_LOCAL_CARDS and no
  MT_BLOCK_CARD_OUT: its `local-25-39.card` in the folder, no card elsewhere; head-serve with cuts choose, members null, an empty
  MT_BLOCK_CARDS view and the same MT_BLOCK_LOCAL_CARDS: the member joined, the turn `end` done (on v2.183: `end` failed `no_chain`);
  LCD2 the local folder holding a card of another key under reach `mine`: not taken (HS-I24); LCD3 the member stopped cleanly: its
  card moved to `.card.gone`, the next open's turn `end` failed `no_chain`; LCD4 MT_BLOCK_LOCAL_CARDS unset: no file, the head's
  lines as before (LCD-I3); LCD5 a damaged file in the folder: refused once, the run goes on. The selftest's line `(round 5xx:
  block-layer-spec 8m): the local card's name and its field 11 (loopback), one candidate for a key in both folders) ok`.
- **As built (round 681, mt-block v2.188; tools\mt-block\patches\r681-block.py; test_choose.py's LCD1-LCD5 by r681-suite.py):** as written,
  with these decisions taken while building it (decision 246), named: (1) the member's writer is the published card's own (member_card),
  writing the same sealed bytes to a second path, so its proof is the published card's (kind 1 at MT_BLOCK_CARD_D in the lab; the
  network's kind 2 from `<key file>.proof2` otherwise: a member for asking waits for its node's proof as a sharing one does) and field 11
  is the lab writer's 127.0.0.1 and its port; (2) its folder is made if missing; (3) its clean end is member_goodbye_all without
  spare_own (BYE to all, a polite exit, the system's close), not stop now's (which keeps its own head's sessions, so its card stays);
  the move replaces an older `.card.gone` of the same name (the program's own runtime file); after it the writer never writes that card
  again; (4) the head reads the local folder only under head-serve's choose, after the view's cards, in the same loop (no check skipped),
  a key whose view card was taken this read taking no second candidate (local_card_take_of, pure); a folder that cannot be listed is
  said at most once a minute; (5) the selftest's line is `(round 681: block-layer-spec 8m): the local card's name, one candidate for a key in
  both folders (the view's) ok`; field 11 is not in it (the writer's, unchanged). MT_BLOCK_LOCAL_CARDS ({local_cards} = {data}/D/local)
  goes to the program session's closed list first, then tools\release\profile.json (G.40 (b)'s rest).

## 8n. The hidden exams' draw: its pure parts (HS-O3's piece HS3.1a, docs\plans\hs-o3-design.md 2.4-2.8 and 11.3; rounds 611-612; specified 28 Nov 2026 before its code)
- **What this is:** the parts of the draw that read no clock, socket or node: one copy in NEW `tools\mt-block\mt-draw.h`
  (namespace `mtdraw`, on mt-id.h's Ed25519 and Monocypher's BLAKE2b), for head-serve (HS3.1b, HS3.3), `mt-block draw-verify` and
  the test driver NEW `tools\mt-block\test\draw_check.cpp`; and a second implementation in Python, NEW
  `tools\mt-block\suite\draw_verify.py` (on the suite's ed25519.py and hashlib's BLAKE2b and SHA-256), which also holds the
  ledger's check. The two are compared byte for byte (SX2) and case for case (SX3, SX36, SX40). mt-draw.h carries its own SHA-256
  (FIPS 180-4, checked against its vectors in its selftest), a second copy beside mt-block.cpp's: named, the two move to
  tools\crypto with plan 08's cleanup (round 984: moved; `mtdraw::sha256` is a name for `tools\crypto\dn-sha256.h`'s, the one
  copy every program uses, link-security-spec's CR-I2; the digests are the same). Nothing here sends, writes a head's file or reads the node; the messages' and files' bytes,
  their checks and every rule of the draw are here, and their use is HS3.1b's (5's T_ENDC, T_WIT, T_WACK; 7z) and HS3.3's.
- **MT_BLOCK_EXAM_SHARE (its grammar; the profile's `{exam_share}`, release-profile-spec 3.5):** `0`, or exactly
  `E_MAX:E_MIN:N_SMALL:N_BIG:CAL`, each field decimal digits only (no sign, space or leading `+`), with 0 <= E_MIN <= E_MAX <= 999
  (permille; e below 1,000 keeps T_p's divisor positive), 0 <= N_SMALL < N_BIG <= 4,294,967,295 (N is a u32), and CAL either one
  integer 1,000-4,000 (every cell) or exactly 40 such integers separated by commas, the cell (B, U) at index (B - 1) x 5 + (U - 1)
  (blocks 1-8, each with uplink classes 1-5). `0`, absent, empty or E_MAX 0: no exams. A value that fails the grammar: no exams,
  said once on the error stream (`EXAM share refused: <why>`), never a stop (decision 96).
- **e(N) (economy-protocol-spec 5.3):** f = 0 when N >= N_BIG, else min(1,000, (N_BIG - N) x 1,000 / (N_BIG - N_SMALL)); e = E_MIN
  + (E_MAX - E_MIN) x f / 1,000; every division an integer one rounding down, every value non-negative.
- **T_p (2.4):** min(2^64 - 1, floor(e x CAL x 2^64 / ((1,000 - e) x 1,000))) for 0 <= e <= 999 and any CAL of 16 bits; e = 0
  gives 0. Exact: computed as X = e x CAL (below 2^26) against the divisor Y = (1,000 - e) x 1,000 (below 2^20): X >= Y gives 2^64 - 1;
  else the quotient's two 32-bit halves by long division (each partial remainder below 2^52). It is the 128-bit formula's value
  for every input (named: MSVC has no 128-bit integer; SX35 compares it with Python's integers at every bound). A decoy follows
  when u64le(d[0..8]) < T_p.
- **The cell (2.4):** B = the blocks of answer 1's chain, 1-8; a chain of more than 8 blocks takes B = 8 (named: the table has 8
  rows; a release that serves longer chains adds rows with its table). U from the node's `uplink_net_kbit` (link-spec 17.3): under
  3,000 kbit/s class 1, under 7,000 class 2, under 15,000 class 3, under 35,000 class 4, else class 5; `-`, absent or unreadable:
  class 3. CAL_c = the one CAL, or the table's entry for (B, U).
- **The beacon file (2.5; MT_BLOCK_BEACON, the release's `{bin}/beacon.json`):** read strictly: an object with `"v":2`; `"chains"`,
  1-4 objects, each with `"name"` (a string), `"hash"` (64 lower-case hex), `"key"` (192 lower-case hex), `"period"` (1-60),
  `"genesis"` (above 0), `"scheme"`, `"dst"` (a string), `"from_t"` and `"until_t"` (unix seconds; `until_t` 0 or above
  `from_t`); `"relays"` (strings; the node's, not read by mt-block); `"k"` (1-1,000), `"grid"` (1-100), `"v_wide"` (1-1,000),
  `"stall_s"` (60-86,400), `"window_s"` (600-86,400). Unknown fields are ignored; a missing or out-of-range one, a duplicate key,
  a nesting deeper than 4 or a file over 64 KB: no beacon (form W only), said once. The bounds on `v_wide`, `stall_s` and
  `window_s` are this section's (named: the design bounds only `k`, `grid` and the period). From the file: G = grid, K = k, V =
  v_wide, STALL_R = stall_s / the first chain's period (200 at 600 s and 3 s), the live-proof margin STALL_R / 2 (100 rounds);
  without a file the design's values (G 10, K 30, V 100, the margin 100). WIT_WAIT is 5,000 ms, fixed. A round's time is
  genesis + (n - 1) x period; the chain of a round is the one whose `from_t` <= its time and (`until_t` 0 or its time < `until_t`),
  the first so in the file's order.
- **The chains' schemes:** `bls-unchained-g1-rfc9380` (drand quicknet; its DST must be `BLS_SIG_BLS12381G1_XMD:SHA-256_SSWU_RO_NUL_`):
  a round of it is verified only with blst (SX-I9), which this build lacks until HS3.7: every check of such a round answers "no
  blst" (draw-verify exit 5; head-serve treats the file as no beacon, form W only, said once). **The test chain** (NEW scheme
  `dnile-test-blake2b-48`, **a named shortcut of the tests before HS3.7**): its `key` is a 32-byte test key (not all zero) then 64
  zero bytes; round n's 48 bytes are BLAKE2b-384 keyed by the test key over `"DNILE-TESTBCN1"` | SHA-256(n as 8 bytes big-endian);
  a round verifies when its 48 bytes equal that. Anyone holding the file can make its rounds: it proves the draw's logic and every
  check's path, never a beacon's unforgeability (blst's, HS3.7). The design's "Ed25519 test key behind the same interface" is
  replaced by it (decided under decision 246 in round 611): an Ed25519 signature is 64 bytes and every interface a round crosses
  holds 48 (the node's `beacon` line, T_WIT's σ_vm, the records' σ_r and σ_vm), and widening σ for a test scheme would test other
  layouts than the release's. head-serve takes a test chain only with the test switch MT_BLOCK_TEST_BEACON set (else no beacon,
  said), check_profile refuses that switch (8.3); draw-verify takes any chain of the file it is given and names a test chain's
  scheme in its output. **The mt-node lane's keeper (link-spec 17.2) verifies the same test scheme by this rule**, so a test
  keeper's rounds and a head's checks agree.
- **The round bound (named, decided in round 611):** every round field (n_h, n_vh, n_m, n_vm, r) is at most ROUND_MAX = 2^40 (drand's
  3-s rounds reach it in about 104,000 years), so no sum of the rules below wraps: a T_WIT with n_vm above it is bad (4); a record
  holding one fails the rules (exit 3); a head never commits one.
- **The commitment and the round rule (2.3, 2.7):** c = BLAKE2b-256("DNILE-EXC2" | s). The status of a T_WIT, decided at its first
  reading for its key (the pure `classify`): a T_WIT that is not the key's first for its j, or that came after WIT_WAIT on a parked
  session: none (neither acknowledged nor listed, counted); **bad (4)** when it is not 137 bytes, not "DNEW5", its j is not the one
  sent, its sig_W does not verify under the key the member's HELLO_OK proved over M_W rebuilt with the head's own sent c, form, n_h
  and n_vh, n_vm is above ROUND_MAX, or its σ_vm is neither (n_vm 0 with 48 zeros) nor a round that verifies on the chain of n_vm's
  time (a head with no verifiable chain cannot check a σ_vm: such a T_WIT is bad, named, the lab's case only since every release
  head has the file); **not a stranger (5)** when the open marks its member own or friend; **late (3)** after WIT_WAIT on a session
  not parked; else **counted (1)**, m = max(n_m, n_vm), when n_m <= max(n_h, n_vm) + V, or **counted, clamped (2)**, m = max(n_h, n_vm)
  + V. Form D is valid with at least one counted witness, r = gridceil(max(n_h, every counted m) + K), gridceil(x) = G x ceil(x / G).
  Form W is valid when committed W, at least one counted, and none counted with n_vm > n_vh + the live-proof margin (its σ_vm
  verified already as above); its set is every counted T_WIT in increasing key order, at most 255 (more than 255 counted: the first
  255 by key, named: no chain reaches it).
- **d, the result, the thirds (2.7):** D: d = BLAKE2b-256("DNILE-EXDRAW2D" | s | c | the chain's hash (32) | r (u64, little-endian) |
  SHA-256 of σ_r's 48 bytes); W: d = BLAKE2b-256("DNILE-EXDRAW4W" | s | c | k_W (u8) | each of the set: key (32) | n_m (u64) | n_vm
  (u64) | σ_vm (48) | sig_W (64)). A decoy follows when u64le(d[0..8]) < T_p; for each stranger block b of the decoy (b from 0), a
  third reading when BLAKE2b-256("DNILE-EXTHIRD1" | d | u32le(b))[0] < 64; d[16..24] is d_idle.
- **The records' bytes (2.6, 2.8; integers little-endian unless said):** T_ENDC 122, its M_E 136; T_WIT 137, its M_W 199 (with its
  "DNILE-EXW5"); T_WACK 110, its signed text 124; EXDRAW's draw part "DNXD6" 327 + 361k + 37q bytes and its outcome part "DNXO3"
  109 + 2b bytes, exactly as the design's 2.8; **its canonical order (decided in round 611):** full entries (statuses 1-3) in
  increasing key order, short entries (statuses 4, 5) in increasing h order, k and q each at most 255, so one draw has one record; a
  full entry of status 3 carries 196 zero bytes for its vote; the vote's 196 bytes are the witness's own vote statement's fields
  (block (32: its 32 hex characters) | split | last | width | SHA-256 of its kind | the chain | pos0 | rows | the answer's hash (16) |
  its signature (64)), its statement rebuilt as integrity-spec 6c's ("DNILE-VOTE1" | block | split | last | width | the head's key |
  conv | SHA-256 of the kind | the chain | pos0 | rows | the hash: 183 bytes) and verified under the entry's key; the draw part is
  signed over "DNILE-EXDRAW6" and its bytes before the signature, the outcome part over "DNILE-EXDRAW5O" and its own; a `.exd` file
  is the draw part, then the outcome part once the decoy ended. `model` (16) is opaque here (HS3.1b names what fills it). The
  open-draw file "DNXU4": the draw part's fields from the head's key to the short entries, without σ_r, the result and the
  signature, then the commitment's monotonic ms (u64) and the boot's id (16). The pending decoy "DNXP1": 78 bytes (c's first 16,
  model, d, drawn at, carried). WREC "DNWR3": kind 1, 448 bytes; kind 2, 87 bytes. **A wrecs file** (draw-verify's third
  argument): WRECs one after another, each told by the byte after "DNWR3"; anything else is not a wrecs file.
- **The files' life (2.8; the pure `keep` and `prune`):** a "no" writes nothing; a "yes" writes the `.exd` and one pending entry,
  owner-only, each written as a temporary file and moved over its name; an `.exd` is removed 30 days after its t; a pending entry 7
  days after its drawn at; at most 8 pending, a ninth removing the oldest (counted); an open draw removed at its result or when
  its window ends: the commitment's monotonic instant plus (r's time - the commitment's wall time) plus window_s, or, on another
  boot (its id differs), r's time plus window_s on the wall clock (named in the design). These are the program's own files in its
  data folder; their removal is the program's rule.
- **`mt-block draw-verify <record> [<beacon file>] [<wrecs file>]` (2.8), its order of checks (decided in round 611; each step's exit
  the first that fails):** (1) the record parses (its magic, counts, exact length, form 1 or 2, full entries' statuses 1-3 and
  short ones' 4-5, an outcome part's c16 equal to c's first 16): else 1; (2) the beacon: form D needs a chain for r's time in the
  given file whose scheme this build verifies, and every full entry with n_vm > 0 a chain for n_vm's time: else 5 (no verdict); σ_r
  and each such σ_vm verified: else 6; (3) the signatures: c = BLAKE2b-256("DNILE-EXC2" | s), the head's signature of the draw
  part and of the outcome part, each full entry's sig_W over its M_W rebuilt from the record, each counted entry's vote signature
  (when its vote is not all zero): else 2; (4) the rules: j = 1; every round field <= ROUND_MAX; keys and h in their canonical order
  and none listed twice; each status by its fields (1 within the clamp, 2 past it, 3 with its arrival above WIT_WAIT's 5,000 ms, 1
  and 2 within it); each counted entry with a vote, its pos0 below p1; form D with a counted entry and r = gridceil(max(n_h, every
  counted m) + K); form W with r 0, the chain's hash and σ_r zero, a counted entry and no live proof in its set; B 1-8 and U 1-5;
  with a table (draw-verify reads MT_BLOCK_EXAM_SHARE from its environment, as the head does: named, the design's command has no
  fourth argument), e = e(N) and CAL = the table's for the record's cell, without one the two said "not checked": else 3; (5) d
  and the result computed again equal the record's: else 4; (6) the WRECs (below): a contradiction U1-U7: else 7. Exit 0: the
  record holds, its label printed. σ before signatures, so a changed σ_vm reads 6 though it breaks the head's signature too
  (SX3); draw-verify also prints whether the head's signature of the draw part holds, so the ledger tells a lying head (it holds:
  unverified) from a damaged record (it does not: refused).
- **The ledger's check over the given WRECs (2.8, economy-protocol-spec 5.11):** a WREC applies only to the record of its own
  (head, conv) (SX-I46; others counted "not this record's"). A kind-1 WREC is used only when its sig_W verifies under its member
  key over its M_W (j 1) and its sig_E under the head's key over M_E rebuilt from M_W's fields; else it changes nothing (counted).
  Its T_WACK (110 bytes; zeros: none) is the head's when its signature verifies over its text with this record's head key, member
  key, conv and j 1 and its h is the WREC's own T_WIT's (the 137 bytes rebuilt from M_W and sig_W); else the WREC is "no T_WACK".
  **Unverified (exit 7):** (U1) a used WREC's M_W holds a c, form, n_h or n_vh other than the record's; (U2) its head's T_WACK's h
  is not in the record (a full entry's rebuilt T_WIT or a short entry's h), or listed with another status or arrival; (U3) a head's
  T_WACK of status 4 whose T_WIT is good (its sig_W, its fields (sig_E holds over them), its σ_vm: when n_vm > 0 and no chain verifies
  it here, U3 is not checked for it, said), or of status 1-3 whose T_WIT is bad; (U7) two used WRECs of one member key whose head's
  T_WACKs differ. (U4, U5 and U6 are the record's own rules, exit 3 above; the ledger's counts on answer 1, which U6 also reads, are
  not draw-verify's: named.) **The label:** 2 "witnessed" only when form D, no WREC lowers it and at least one used kind-1 WREC with
  the head's T_WACK is of a status-1 entry whose WREC bit is 1; else 1 "an honest head's draw, bounded by the cap", lowered by any
  of: form W; no WREC given; a status-2 entry in the record; a used kind-1 WREC with no T_WACK; a head's T_WACK of status 3; one of
  status 5 whose WREC bit is 1; a counted entry whose WREC bit is 0; an applied kind-2 WREC. **A kind-2 WREC applies** when its
  `steps` is at least 1: the stand-in, named, for the economy's sealed counts of that session showing a step of that (head, conv),
  which the WREC is sealed with (G.30); with the seal built, the counts decide and `steps` only says. No member raises a label;
  only the head's own signed contradiction makes a draw unverified.
- **Failure cases:** a record cut short, too long, or with a count that overruns it (exit 1); a WREC of another length or kind in the
  wrecs file (1: not a wrecs file); a beacon file that does not parse (form D: 5; draw-verify says why); a σ of a chain this build
  cannot verify (5); a T_WIT of another length, magic or j (bad); a round field above ROUND_MAX (bad, or exit 3); e of 1,000 or more
  (refused by the grammar); CAL outside 1,000-4,000 in the grammar (refused) and in T_p's own function any 16-bit value (exact); a
  chain longer than 8 blocks (cell 8); no `uplink_net_kbit` reading (class 3); more than 255 counted or 255 short entries (the first
  255 by order kept); a ninth pending entry (the oldest removed); a file that cannot be written (the draw stands, the record said
  "not kept" once; never a stop).
- **Invariants (beside the design's SX-I1, SX-I4, SX-I5, SX-I6, SX-I19, SX-I20, SX-I36, SX-I46, which these parts serve):** **DRW-I1**
  mt-draw.h and draw_verify.py give the same bytes and the same answer for every record, WREC, status, r, d, result and third (SX2);
  **DRW-I2** T_p equals the exact formula at every e 0-999 and 16-bit CAL, never above 2^64 - 1 (SX35); **DRW-I3** one draw has one
  record (the canonical order), and a record that holds under draw-verify has every status by its fields, its r by the rule and its
  result by d (SX3); **DRW-I4** draw-verify trusts no key but the record's head key, its entries' keys and the given file's chains,
  and reads no network; **DRW-I5** no sum of round fields wraps (ROUND_MAX); **DRW-I6** a test chain is taken by head-serve only
  under MT_BLOCK_TEST_BEACON and always named by draw-verify; **DRW-I7** a member's word (a WREC) only lowers a label; exit 7 only on
  a used WREC that the head's own signature binds (U1, U2, U3, U7) (SX36, SX40); **DRW-I8** a "no" leaves no file, a "yes" one `.exd`
  and one pending entry of the draw's numbers only, pruned at 30 and 7 days, at most 8 pending (SX24's pure half).
- **Tests (P frame; no model, no network, no card):** `draw_check selftest` (SHA-256's and BLAKE2b's vectors, the test chain, the
  grammar, e and T_p at the bounds, the cell, every record's round trip) and mt-block's selftest line `(HS-O3)` (the same checks
  once mt-block.cpp holds mt-draw.h); SX1 `draw_check sx1` (100,000 draws a form at e(N) for N 0, 500, 5,000, CAL 1,000 and 1,300 and a
  test table of four cells: the share within 3 sigma of T_p's, thirds 1/4 within 3 sigma); SX2 `draw_check gen` writes 1,000 records
  of both forms with 1-16 stranger blocks, `draw_verify.py --sx2` recomputes them; SX3 `draw_verify.py --sx3` (the design's cases,
  against both draw_check's verify and the Python's); SX4 `draw_check sx4` (10,000 random witness sets); SX24's pure half
  `draw_check sx24` (in a folder under the system's temporary one); SX35 `draw_check sx35` against `draw_verify.py --sx35`; SX36 and
  SX40 `draw_verify.py --sx36`, `--sx40` (SX40 also through draw_check's verify). The test chain throughout. The `(HS-O3)` line and
  `mt-block draw-verify` come with the first round of HS3.1b's code in mt-block.cpp (after round 517's build: the lane's hold on
  mt-block.cpp, mt-serve.h, mt-id.h and serve_check.cpp). **With mt-draw.h and mt-figures.h, mt-block.cpp's object passes COFF's 65,536
  sections (round 615: C1128): every MSVC line that compiles it takes `/bigobj`** (GCC and Clang have no such limit).

### 8n.1 The test chain in both programs, exactly (decision 261; round 671; specified 2 Dec 2026, mt-block's half built since round 612)
- **What this is:** decision 261 (29 Nov, the founder's (a)): one test chain for HS-O3 in mt-block and mt-node, with a 48-byte
  signature like quicknet's own. mt-block's `dnile-test-blake2b-48` (8n, round 611) stays as built; mt-node's round 540 test scheme
  (`test-ed25519-sha256`, a 64-byte Ed25519 signature: link-spec 17.2's "As built" (2)) is withdrawn, and its keeper's verify and
  its chain tool take this scheme (the mt-node lane's code and text). **A named shortcut of the tests before HS3.7:** the key that
  checks a round also makes every round, so it proves the draw's logic and every check's path in both programs, never a beacon's
  unforgeability (blst's, HS3.7). No release names it: mt-block's head-serve takes it only under MT_BLOCK_TEST_BEACON, mt-node's
  keeper only with MTL_TEST, and check_profile refuses both switches.
- **The scheme's name:** the ASCII string `dnile-test-blake2b-48`, exactly, in the beacon file's chain `"scheme"`.
- **The test key K:** 32 bytes, not all zero. **The file's `key` field:** 192 lower-case hex, K's 64 hex then 128 `0` characters
  (96 bytes, the length of quicknet's G2 key, so one parser and one field serve both schemes). A test chain whose key field has a
  non-zero byte in its last 64 bytes, or 32 zero bytes first, is refused (mt-block: no beacon, said once; mt-node: no keeper, said
  in its start line).
- **The message of round n** (1 <= n <= ROUND_MAX = 2^40): M_n = the 14 ASCII bytes `DNILE-TESTBCN1` followed by SHA-256 (FIPS 180-4)
  of n as 8 bytes big-endian: 46 bytes. The file's `"dst"` is not used by this scheme (a string of 1 to 255 bytes, read and kept;
  the lab's files write `-`).
- **The signature (the round's bytes):** σ_n = BLAKE2b (RFC 7693) with an output of 48 bytes and the key K (key length 32, the
  keyed mode of RFC 7693 2.5: the key padded to a 128-byte block as the first block) over M_n: 48 bytes. The randomness, as for
  quicknet, R_n = SHA-256(σ_n), 32 bytes (the draw reads only σ: 8n's d hashes SHA-256 of σ_r).
- **The check:** a round (n, σ) verifies when 1 <= n <= 2^40, σ is 48 bytes, and σ equals σ_n computed from the file's K. Nothing
  else: no group check, no DST. A plain comparison (nothing secret is compared: anyone with the file has K).
- **A chain's other fields:** `"hash"` 32 bytes the file's writer chooses (the two programs compare it, never derive it: mt-node's
  F_BCN_MODE carries its first 8 bytes, so a keeper on a test chain and one on quicknet never exchange rounds); `"period"`,
  `"genesis"`, `"from_t"`, `"until_t"` as any chain's (8n; a round's time genesis + (n - 1) x period).
- **On the wire and on the control port:** one length for both schemes: F_BCN_ROUNDS's σ is 48 bytes (S = 48 always; round 540's
  S = 64 for the test scheme is withdrawn); `beacon newest` answers `beacon <n> <96 hex> <age_ms>` and `beacon round <n>` answers
  `beacon <n> <96 hex>` for both (link-spec 17.2); T_WIT's σ_vm, EXDRAW's σ_r and its entries' σ_vm, the WREC: 48 bytes (8n).
- **The chain file** (what a test tool writes; what the tests' relay serves; what mt-block's MT_BLOCK_TEST_BEACON reads): UTF-8, LF
  line ends, no byte-order mark, one item a line, each line's words separated by one space:
  - `key <192 hex>`: the file's key field, as above; first, once (a reader that does not need it ignores it);
  - `round <n> <96 hex>`: round n's σ, n in decimal (no sign, no leading zero), the rounds in increasing n, each once;
  - `newest <n> <96 hex> <age_ms>`: only in a file given to MT_BLOCK_TEST_BEACON (the node's `beacon newest` answer it stands
    for, age_ms its age in ms); a tool writes none.
  A line of another first word is ignored (counted); a malformed `round` or `newest` line is ignored alone (counted), never the
  whole file. mt-block's MT_BLOCK_TEST_BEACON (8p) answers `beacon round <n>` from a `round` line and `beacon newest` from the
  `newest` line (none: `beacon none`); the file is read again at each ask.
- **mt-node's tool** (the mt-node lane's, with MTL_TEST; a tool, not a node): `mt-node --bcn-test-chain KEY_HEX FROM COUNT FILE`
  (KEY_HEX K's 64 hex; round 540's DST argument dropped, the scheme has none) writes the chain file: its `key` line, then COUNT
  `round` lines from FROM.
- **The vectors** (K = the bytes 01 02 03 ... 20 hex, i.e. 1 to 32; computed by mt-draw.h's test_round, whose selftest holds n 1 and
  10, and by Python's hashlib, equal):
  - the key field: `0102030405060708090a0b0c0d0e0f101112131415161718191a1b1c1d1e1f20` then 128 `0`;
  - M_1: `444e494c452d5445535442434e31cd2662154e6d76b2b2b92e70c0cac3ccf534f9b74eb5b89819ec509083d00a50`;
  - σ_1: `69826194f30054498c57c6f17832c15499fce69453afc88c3801f727f8e198c6d91d50c1019e633677b546ac7f966146`;
  - σ_10: `606f46f0214e7a17ba522f7bba020a7841b700a10b0dc3d159338d785a581d4e815e2b17d1f64c30f27d5d329663ce3e`;
  - σ_42: `34dac0bccf7d70d83c41b37aa1b5d5e311a0e6d2c6883f04af319a63d054af5b8f305ece393ba39e1d1e5b8b1789ccc9`;
  - σ_(2^40): `1b5fd2c2d161fa620d1a7a791d358e6c7eac6b069d2eefd0f5880238a8d55d65148748cb6d93622f21cf7cb78bb3c7aa`;
  - not verifying: σ_1 for n 2; σ_1 with its last byte changed; n 0 or 2^40 + 1 with any σ; a σ of 47 or 64 bytes.
- **Invariants. TC-I1:** both programs compute the same σ_n for every K and n and verify exactly the same rounds (the vectors; the
  cross case below). **TC-I2:** neither program takes the scheme outside its test switch (MT_BLOCK_TEST_BEACON, MTL_TEST), and no
  release file or profile names it. **TC-I3:** every place a round crosses holds 48 bytes in the tests as in the release, so the
  tests run the release's layouts. **TC-I4:** a round that fails is never kept, passed on or used in a draw (BK-I2; 8n's statuses).
- **Tests.** mt-block: the selftest's `(HS-O3)` line (σ_1, σ_10, a test chain's check), draw_verify.py's own (the same function in
  Python). mt-node (its lane): its selftest gains the vectors above, the four refusals and the key field's refusals; test_beacon.py's
  chain made by the changed tool; a cross case: the tool's file, with a `newest` line added, read by mt-block's MT_BLOCK_TEST_BEACON
  and its rounds checked by `mt-block draw-verify` (TC-I1), and a test keeper's `beacon round` answers checked by a head-serve of
  the test chain (SX9 and SX10's frame with the node, the mt-node lane's half once its keeper takes the scheme).

### 8n.2 Form D with blst (HS-O3's HS3.7, its mt-block half; round 680; specified 2 Dec 2026 with its code)
- **What this is:** drand quicknet's rounds (`bls-unchained-g1-rfc9380`, 8n's chains) verified in mt-block, so a release head makes form D
  draws and `draw-verify` checks their σ_r and σ_vm (hs-o3-design 2.5, 2.7, SX-I9). Decision 244's download (blst-0.3.17.crate,
  registered and fetched by the manager on 2 Dec 13:01, its SHA-256 c20659f9...87fe; LICENSE, git blob 261eeb9e...) was unpacked by
  experiments\r680-blst-unpack.py into results\r670-r699\blst-src\ (every member's path checked to stay inside; nothing of it run;
  each file's SHA-256 in results\r670-r699\blst-manifest.txt), and its C sources copied by experiments\r680-blst-vendor.py into NEW
  tools\mt-block\blst\ (src\*.c, *.h, blst_t.hpp; bindings\blst.h, blst_aux.h; LICENSE, Apache 2.0; SOURCE.txt with the version, the
  commit and every file's SHA-256). Not changed here.
- **The build (corrected in round 683):** on Windows blst is built as the crate's own build.rs builds it for an MSVC target: `src\server.c`
  compiled as C (no `__BLST_NO_ASM__`) and blst's Windows x86-64 assembly, the 13 files build\win64\*-x86_64.asm (copied by
  experiments\r683-blst-asm-vendor.py into tools\mt-block\blst\build\win64\, each checked against the manifest), assembled by ml64; their
  objects linked beside mt-block.cpp, which is compiled with `/DMT_DRAW_BLST`. MSVC cannot compile blst's portable C (round 680's miss:
  src\no_asm.h needs C99's variable-length arrays, its `#error "unsupported compiler"`); the portable C (`__BLST_NO_ASM__`) is for gcc
  and clang (macOS, Linux), where it builds. The assembly chooses mulx or mulq by cpuid.c at run time. Without MT_DRAW_BLST nothing changes (a quicknet round answers "no blst": form W only, draw-verify's
  exit 5), so the tree builds with the shared lines as they are. **The shared build lines** (experiments\r378-build.ps1's mt-block
  line, r480-compile-check.ps1's, and tools\release\build-block.ps1's, the release lane's) gain server.c's C compile and the define by
  the unapplied patch results\r670-r699\r680-buildlines-unapplied.py (the manager's to apply; the release line's reproducible flags
  on the C compile too; round 683: results\r670-r699\r683-buildlines-unapplied.py, with the assembly); until then a build with blst is
  experiments\r683-blst-build.ps1's (a copy of the tree).
- **The checks (SX-I9, hs-o3-design A.2's order), mtdraw::bls_why:** the key: 96 bytes (else 1), blst_p2_uncompress SUCCESS (2), not
  infinity (3), in G2 (4), re-compressed equal (5); the signature: 48 bytes (6), blst_p1_uncompress SUCCESS (7), not infinity (8), in G1
  (9), re-compressed equal (10); then blst_core_verify_pk_in_g2(key, σ, true, SHA-256 of n as 8 bytes big-endian, 32, the chain's DST,
  no aug) == BLST_SUCCESS (else 11); 0 verifies. verify_round answers V_OK on 0, V_BAD otherwise (n 0 or above ROUND_MAX: V_BAD
  first). The key is checked at every round's check (a few tens of microseconds: named, not cached). R_n = SHA-256(σ_n).
- **SX5 (tools\mt-block\test\blst_check.cpp, `blst_check sx5`):** round 42 with quicknet's pinned key verifies, its randomness
  8ada64...9ce3; refused, each with its reason: round 41 with 42's σ (11), the key with one byte changed, a G1 curve point outside the
  subgroup (x = 4: 9), the compression flag cleared (7), x not reduced (4 + p: 7 or 10), infinity as σ (8) and as the key (3), 47 and
  49 bytes (6), encode_to_curve in place of hash (`hash_or_encode` false: not SUCCESS; A.2's NOT VERIFIED settled by the vector); the
  same through a quicknet beacon file and verify_round, and mt-wit's cfg_of taking the chain; mt-draw.h's selftest with blst (the
  round 42 vector in it). **Not here, named:** the default chain's and evmnet's hashes and keys (not recorded in appendix A), a key on
  the G2 curve outside its subgroup (not constructed here). *Both closed:* round 772 constructed the G2 point (x = (2, 0), refused at
  4, also as a beacon file's key); round 830 refuses the two chains by their exact bytes (hs-o3-design A.5, from their /info read on 3
  Dec 2026): each chain's info as a beacon file's chain, refused at its key's length (48 and 128 bytes) before its scheme; each key at
  blst's checks, refused at 1; a 96-byte signature (the default chain's G2 form) refused at 6.
- **The release's beacon file** (`{bin}/beacon.json`, MT_BLOCK_BEACON): proposed, unsigned, as results\r670-r699\beacon-quicknet.json
  (quicknet's chain from appendix A.1, the drand.sh relays over HTTP and drand.cloudflare.com, k 30, grid 10, v_wide 100, stall_s
  600, window_s 7200); signed and shipped by the release lane (update-trust-spec), its check_profile line the program session's.
- **The mt-node lane's half (named):** its keeper's checks of quicknet (link-spec 17.2: the same SX-I9 order) with blst; the same
  vendored folder may serve it (its C object built once); its BK cases with a quicknet vector.
- **Invariants. BLS-I1:** with MT_DRAW_BLST a quicknet round is used only after every check above; without it never (V_NOBLS).
  **BLS-I2:** nothing of the crate is run; its C and its Windows assembly are compiled and assembled only from tools\mt-block\blst\, the
  manifest's bytes (round 683).
  **BLS-I3:** the test chain (8n.1) and quicknet never mix in one check: a round's chain is the beacon file's chain for its time (8n).

## 8o. The hidden exams' figures: their pure parts (HS-O3's piece HS3.2, docs\plans\hs-o3-design.md 3.6 and 3.6c; round 613; specified 28 Nov 2026 before its code)
- **What this is:** the figures a head keeps of its person's use and the rules that read them, with no clock, socket or model: NEW
  `tools\mt-block\mt-figures.h` (namespace `mtfig`, on mt-draw.h's BLAKE2b), for head-serve's exam loop (HS3.3) and its test driver
  NEW `tools\mt-block\test\figures_check.cpp`; and the population model NEW `tools\integrity\exam_population.py`, which writes the
  first CAL table (8n's `{exam_share}` CAL field). Their use (what is counted when, the gate, the plan's draw) is HS3.3's.
- **The figures file (MT_BLOCK_EXAM_FIGURES; 3.6):** UTF-8, LF, one item a line, written whole at a process's end as a temporary file
  moved over the old one (owner-only); its first line `DNFIG1`; then lines `<kind> <name> <values ...>` with values decimal (counts
  with at most 4 decimals): `h` a histogram (`h <name> <bin width> <total> <count of bin 0> ...`, its last bin open-ended), `s` a share
  (`s <name> <hits> <total>`), `l` a language's count (`l <id> <count>`, with `none-seed` and `none-short`), `t` a keyed tag (`t
  <kind> <16 hex> <count> <the unix day last seen>`), `p` a decoy project or opening (below), `r` the pause records (`r <ending>
  <count of bin 0> ... <count of bin 120>`, endings `op`, `close` and `close600`, bins of 5 s, the last one 600 s and over), `x` a
  decoy's realized figure (`x gaps <the last 50 realized excesses, ms>`, `x cut <tenth> <hits> <total>`, `x stall <member key hex>
  <stalls> <decoy sessions>`). Unknown kinds and names are kept as read and written back (a later version's lines survive an older
  head); a line that does not parse is dropped and counted; a file that does not start `DNFIG1` or is over 1 MB is not read (the
  release's prior alone, said once). Counts only: no text, row or trigram of his, no member's address.
- **Decayed counts (3.6):** every histogram, share and language count halves its weight every 200 samples (each sample multiplies the
  old counts by 2^(-1/200), then adds 1); a distribution is read with the release's prior of weight 50 (the counts plus 50 x the
  prior's shares, over the total plus 50). The release's prior is built into mt-figures.h (named: the design's 3.6c assumptions, a
  first prompt of 300 positions in 60% and 1,000 in 40%, a later turn of 80, an answer of 150 words, the LT pause law; replaced by a
  release's measured figures before any release outside the lab, with SX27's table).
- **The pause records (3.6):** a pause, from an answer's end to the next event of his conversation, is recorded with its length's
  5 s bin and how it ended: `op` (his next op), `close` (his `close` or the input's end) or `close600` (the engine's 600 s close, AS-E2);
  their weights halve every 2,000 pauses (each record multiplies all by 2^(-1/2000)), apart from the 200 of the other figures, so a
  head that has held 3,000 records keeps about 2,900 of weight (decided in the design, 3.6c (d)).
- **The stall fit (3.6, FIT_STALL 0.95):** for a part that must not be cut, of d seconds, at e seconds into a pause: eb = 5 floor(e
  / 5), hi = 5 ceil((e + d) / 5); n = the weight of records of length at least eb (any ending: their bins from eb / 5 on), k = the
  weight of `op` records whose bin lies in [eb / 5, hi / 5); the part fits only when n >= 52 and the one-sided 95% Wilson upper bound
  of k / n, (p + z^2 / 2n + z sqrt(p (1 - p) / n + z^2 / 4n^2)) / (1 + z^2 / n) with z = 1.645, is at most 0.05. A `close` or
  `close600` record is alive and never a stall (the decoy closes with the host). **The turn fit (3.6):** the whole turn of D
  seconds fits when n >= 1 and the weight of `op` records in [eb / 5, 5 ceil((e + D) / 5) / 5) over n is at most 1 - T, T = 1/2,
  raised to 2/3 and then 3/4 while the decoys' share of answers cut by his ops passes his stop share overall by 0 and by a
  quarter of it (named). Both are read again each second of a pause by the caller.
- **Stops per tenth (3.6):** his answers stopped at tenth t (0-9) of their length are a share each (`s stop<t>`); a plan stops a decoy
  answer at tenth t with chance max(0, his share at t - the decoys' share cut by his ops at t), at most one tenth drawn a plan.
- **The first prompt's length (3.6, the seventh review's 6):** drawn from his first-prompt histogram with each bin weighted by 1 /
  r(bin, cell), r the joined share of decoys of that band in this cell (the counters' `x join` lines once they exist; the model's
  table until then: exam_population.py writes it), a band of r under 0.05 left out (the cell counted skewed).
- **The shaped decoy turn (3.6, "decoy_turn's target length and language"; NEW `tools\mt-block\decoy-shape.h`, round 616):**
  `decoy_turn_shaped(seed, random, shape, length, &lang, &values)`: its language drawn from his counts of the seed's languages (the
  figures' `l` lines; the two "none" counts aside), or from the seed's own weights (the release's prior) when he has none counted or
  more than half of his counted turns are "none: not in the seed" (3.9 (13)); its length by up to 8 candidates of that language, each
  a template filled at random with k of the language's context clauses (k from 0 to min(7, their number), all different, in a random
  order) and its tail, the one whose length by the caller's measure is nearest the target taken (the first among equals); the caller
  measures in its own unit (head-serve: the model's tokens; the test: words). decoy.h's decoy_turn stays byte for byte as it was (the
  one-shot head's exams). **Named:** a target beyond what a template and its clauses reach gets the longest candidate (the seed's
  reach), and one under the shortest template the shortest (the seed's floor: round 618, after round 616's X5f at 8 words), both
  reported by X5f; the turn's words are the seed's, never his (E2).
- **Keyed tags (3.6, the open's `tagkey` of 7z):** a tag is BLAKE2b-64 keyed by the 32-byte tag key over the text's UTF-8 bytes, of
  two kinds (`sys`, a conversation's system text; `open`, a first turn); at most 64 a kind, each with its decayed count (halving
  every 200 of its kind) and the unix day it was last seen; a 65th replaces the one of least count (the oldest among equals). With no
  tag key (null or absent in the open) no tag is made, read or written (the file's `t` lines are kept as read), said once. The key
  lives in the head's RAM for the process only (HS-I8): no file, line or event carries it (SX38).
- **The decoys' projects and openings (3.6; one rule for every mark):** an active real cluster of a kind is a tag of that kind with a
  decayed count of at least 2 seen in the last 30 days. The registry keeps as many active decoy projects (`p sys ...`) and openings
  (`p open ...`) as the head has active real clusters of each kind (at most 64), each with its id (8 random bytes), the generator's
  seed for its text (16 bytes: the text is made again from the seed and never written), its target use count (drawn from the
  real clusters' decayed counts), its uses so far and its weight (the real cluster of its rank's count: decoy clusters interleave as
  real ones). A plan with a project draws one by weight. **A project or opening is retired at its target, unmarked, and at once at
  any mark** (a stall of a carrier, a prompt of a carrier cut by any close, a second reading of a carrier, a FAIL of one, a carrier
  closed for the host): `mark(id)` retires it and returns every decoy and plan that carries it; the caller closes each carrier
  (judged on what was answered, never resumed, read again or fed to a replacement) and draws every unsent plan again without it
  (its pieces dropped), before any later plan; a retired one is replaced while the active count holds. A JOINING end at his op sent
  no row and marks nothing. A retired id is never used again.
- **The trigram identifier (3.6):** each seed language's profile is the 300 most frequent character trigrams of the seed's own texts
  (its templates and slot values, lower-cased, every run of non-letters one space, a space before and after), ranked by count then
  by the trigram's bytes, made at the seed's load. A turn of at least 20 letters gets its own ranking the same way; its distance to a
  profile is Cavnar and Trenkle's out-of-place sum over its first 300 trigrams (|its rank - the profile's|, or 300 when the profile
  lacks it), over its largest value (300 x the trigrams counted), in [0, 1]; the nearest profile takes it when that distance is at
  most D_MAX (set by SX39; the release's), else "none: not in the seed"; a turn under 20 letters is "none: short". Counts only.
- **The population model and the first CAL table (3.6c, SX27; exam_population.py):** heads of every cell (B 1-8, U classes 1-5 at
  2, 5, 10, 20 and 50 Mbit/s) with varied figures (pause law LT or LN and a scale, the session-end scenario, an offer's available
  share of pauses, new heads whose records fill from none), each reading its own pause records by the stall fit and the turn fit
  above, 30 days; the decoys drawn at T_p's share with the cell's CAL, carried at most 8 for 7 days, a pause running the one that
  can start soonest, each at the first second, at or after the earlier decoy's end and its own ready time, at which its part and its
  turn fit (the rule read again at every second; round 618: round 614's first run started it at the later of those and the first
  fitting second, which a pause whose hazard rises does not allow); pass 1 at CAL 1,000 gives each cell's realized share r; CAL_c = min(4,000, max(1,000, round(1,000 / r)))
  (1,000 x the target over r at CAL 1,000); pass 2 with the table measures each cell's share against the target; a cell under 0.8
  of it at CAL 4,000 is **unserved**, listed apart with its share and never averaged in. It prints the table as the 40 values of
  8n's grammar. **Named:** a model of stated laws, not of measured use: the release's table comes from SX27 on measured figures
  (257 (c)); this one is the lab's first.
- **Failure cases:** a figures file missing (the prior alone), damaged (its bad lines dropped, counted), over 1 MB or of another first
  line (not read, said once), unwritable (the figures of the process lost, said once; never a stop); no tag key (no tags); a tag table
  full (the least replaced); a seed without a language profile (its turns "none: not in the seed"); a pause longer than 600 s (the
  last bin); fewer than 52 records alive (no part fits: nothing sent; counted "waits for the stall fit"); a mark of an id already
  retired (nothing more); a project's target reached while a carrier runs (retired unmarked; the carrier runs on).
- **Invariants:** **FIG-I1** the figures file holds counts only (no text, row, trigram or address of his) and never the tag key;
  **FIG-I2** a part the stall fit passes had n >= 52 and a Wilson upper bound of at most 0.05 on his own records; **FIG-I3** after
  `mark(id)` no plan or decoy carries id, and id is never drawn again (SX30's pure half); **FIG-I4** decayed weights never grow but
  by a sample, and a distribution read always sums to 1 with the prior; **FIG-I5** a turn of under 20 letters is never given a
  language; **FIG-I6** the same seed gives the same profiles on every machine (the ranking's order fixed); **FIG-I7** a line of a
  kind the head does not know is written back as read; **FIG-I8** the CAL table exam_population.py prints parses under 8n's grammar; **FIG-I9** a shaped decoy turn holds no word of his (E2) and
  is new and no line of the seed (E3), as decoy_turn's.
- **Tests (P frame; no model, no network, no card):** `figures_check selftest` (the file's round trip, decay, the prior, the Wilson
  bound against values computed by hand, the fit at its support, tags with and without a key, the registry, the identifier on
  fixed texts) and mt-block's selftest line once mt-block.cpp holds mt-figures.h; SX39 `figures_check sx39 <seed>` (held-out seed
  turns of every seed language and turns of languages the seed lacks, written for it: D_MAX set and both 95% shares reported); the
  fit's pure half `figures_check fit` against exam_population.py's estimator on the same records; SX30's pure half `figures_check
  sx30` (the registry under the design's sequence of marks); SX27's model `python -I tools\integrity\exam_population.py --out <dir>`
  (the table, the served and unserved cells, the population's share against e(N)); tools\integrity\test_decoy.py's NEW X5f (shaped
  lengths: for targets of 8 to 60 words, the median of |its length - target| / target at most 0.25 for targets between the seed's
  floor and its reach, both reported) and X5g (the language by his counts: ar 9 to en 1 within 5 points; more than half "none: not in the
  seed": the seed's weights within 5 points), with X5a-X5e unchanged.

## 8p. The hidden exams' messages in a session (HS-O3's piece HS3.1b, docs\plans\hs-o3-design.md 2.6-2.8; round 617; specified 28 Nov 2026 for its code round, not built)
- **What this is:** where section 5's T_ENDC (27), T_WIT (28) and T_WACK (29) live in head-serve and in a member, on 8n's pure parts
  (mt-draw.h's endc_make and endc_check, wit_make, classify, wack_make and wack_check, wit_lock_name, the records). Not built: the
  code round after round 615 (mt-block v2.184) builds it, with its cases.
- **HELLO_OK:** a member of this version adds `"wit":1` beside its `"vs":1`; the head reads "wit" only with "vs" (else counted "wit
  without vs") and keeps it on the member (HMem). An older member gets none of the three messages.
- **The head's commitment a (conv, j), its states:** `COMMITTING` (answer j ended without a code: the votes' wait of 2 s done, no step
  in flight) -> `AWAIT_WIT` (s drawn from the system's random source; c, the form and n_h and n_vh fixed; one T_ENDC sent on each
  session whose member said "wit" and gave a signed vote of a step of answer j that verified under its proven key with pos0 below
  p_j, the end position; the others counted "no vote, no T_ENDC") -> `CLASSED` at WIT_WAIT's end (5,000 ms by the monotonic clock from
  the first T_ENDC's send): j > 1, or j = 1 with no stranger in answer 1: s and c zeroed at once, counters only; j = 1 with a stranger:
  8n's round rule, then `AWAIT_R` (form D, the round not yet verified: waited for in the background, the conversation never waits;
  the process ending first writes the open draw) or `DRAWN` (the result: a "no" zeroed, counters only; a "yes" its EXDRAW and pending
  entry by 8n's files' life). A redo of answer j (a late outvote) sends no second T_ENDC for j.
- **Where in head-serve:** after the votes' wait of an answer's end and its `end` event, before the gap's T_PARK (7z's WAITING); each
  session's T_PARK waits until its member's key has its T_WACK (on any session of that key) or WIT_WAIT has passed; his next op in
  that time goes on at once (the session is then simply not parked, and a T_WIT read later on it is acknowledged late, status 3).
  The T_WITs are read by each session's reader (control payloads, I23's tag), classified at their reading under one lock a (conv, j,
  key) (8n's classify; the first of a key only), acknowledged at once on the session they came on, and kept with their status and
  arrival for the record. conv: his conversation's 8 bytes (run_head's E.conv, the same in its rejoins in the process); a decoy's and
  a second reading's their own, drawn at their first join (HS3.3).
- **The beacon's source:** the head and the member read the newest verified round and a grid round from their own node only, on its
  control port (MT_BLOCK_NODE_CTL and its token, section 8h): `beacon newest` and `beacon round <n>` (link-spec 17.2, the mt-node
  lane's HS3.1n), the member every 3 s in the background; a node that answers `?` or `beacon none`: n_vh (n_vm) 0, the head's form W.
  **The test switch MT_BLOCK_TEST_BEACON=<file>** (named, refused by check_profile): the node's answers read from a file of lines
  `newest <n> <96 hex> <age_ms>` and `round <n> <96 hex>` instead (re-read at each ask; a missing line is `beacon none`), its
  rounds those of 8n's test chain, and head-serve then takes a test chain in MT_BLOCK_BEACON (DRW-I6).
- **The member's commitment a (head, conv), its states:** `NONE` -> (the first T_ENDC of (head, conv, j) on any session whose sig_E
  verifies with the key the head's HELLO proved) `LOCKING`: the atomic create of `<MT_BLOCK_WIT_DIR>\<wit_lock_name(head key, conv,
  j)>` (O_CREAT | O_EXCL, CREATE_NEW on Windows; a file older than a day removed at the member's start, the design's 2.6: the
  program's own runtime files); the process that created it sends the T_WIT (n_m its clock's round, n_vm and σ_vm its node's, read every 3
  s) on that session and keeps, for j = 1, its kind-1 WREC (the T_ENDC's fields, its T_WIT, the T_WACK when it comes within 10 s
  and verifies, its reply ms, its stranger bit: the head's key neither its own nor in MT_BLOCK_FRIENDS); a process that finds the
  file sends nothing and keeps nothing for that j; a later T_ENDC of the same (head, conv, j) that differs in c, form, n_h or n_vh is
  counted "a second commitment" and answered by nothing. A session that served a step of the conversation and saw no T_ENDC that
  verified for the first answer it served keeps a kind-2 WREC (why 1 at a T_PARK, 2 at its end, 3 at a T_ENDC whose signature
  failed). The WRECs are sealed and submitted with the economy's counts (G.30, not built); until then they are kept in the
  member's memory for its process, and **the test switch MT_BLOCK_TEST_WREC_OUT=<folder>** (named, refused by check_profile)
  writes each as `<16 hex of BLAKE2b-64(its bytes)>.wrec` for the cases.
- **New variables, for the program session's closed list first (the profile is not changed here):** MT_BLOCK_WIT_DIR (proposed
  `{data}/D/wit`, owner-only; unset: the member answers no T_ENDC, counted "no lock folder", so two processes of one key can never
  both answer); MT_BLOCK_EXAM_SHARE and MT_BLOCK_BEACON (8n, the design's 8.3). The test switches of the design's 7 (NO_WACK,
  BAD_WACK, BAD_ENDC, SKIP_ENDC, WIT_DELAY_MS, BAD_VOTE, TWO_ENDC, TWO_WIT, EXAM_FORCE, CLOCK_MS, MONO_MS, BOOTID, BACKDATE) and the
  two named here (TEST_BEACON, TEST_WREC_OUT).
- **Failure cases:** a T_WIT of another length, magic or j (bad, 4); one with a bad signature or σ_vm (4, listed by its hash); a T_WIT
  from a key the open marks own or friend (5); a second of a key (not acknowledged, not listed, counted); one after its session's
  park (counted "after the park"); a T_ENDC to a parked session (never sent); a T_ENDC whose signature fails at the member (no
  T_WIT, kind-2 WREC why 3); a T_WACK missing or failing at the member (counted; the WREC holds none); the lock folder unwritable
  (no T_WIT, counted); the node's beacon stale or absent (form W; the member's n_vm 0); a session lost between T_ENDC and T_WIT (its
  key's absence changes nothing in the draw); his op during WIT_WAIT (his work first; the sessions not parked); the process ending in
  AWAIT_R (the open draw written).
- **Invariants:** the design's SX-I2, SX-I7, SX-I31, SX-I35, SX-I42 and SX-I46, each with its case below.
- **Tests (NEW tools\mt-block\suite\test_exams.py, the F frame: fake members and the mini's head-serve on the CPU, CUDA_VISIBLE_DEVICES=-1,
  MT_BLOCK_HEAD_NGL=0, under memguard):** SX6, SX7, SX8, SX9 and SX10 as the design's 7 writes them, the test chain throughout (8n),
  each member's WRECs read from MT_BLOCK_TEST_WREC_OUT, every record checked by `mt-block draw-verify` and draw_verify.py.
- **As built (round 673, mt-block v2.185; NEW tools\mt-block\mt-wit.h, its pure parts, with its driver tools\mt-block\test\wit_check.cpp
  and the selftest's line `(HS3.1b)`; tools\mt-block\patches\r673-block.py; NEW tools\mt-block\suite\test_exams.py):** as written above,
  with these decisions taken while building it (decision 246), each named:
  (1) **head-serve sends T_ENDC only with MT_BLOCK_EXAM_SHARE on** (E_MAX above 0): a process whose exams are off has no commitment (the
  release's profile always sets the share, INV-13 and check_profile), and the lab's runs without it are as before; (2) **the record is
  sealed at its result and no earlier than 10 s after the T_ENDC's send** (mtwit::SEAL_AFTER_MS), or at the process's end; a first
  T_WIT read after the seal is neither acknowledged nor listed (counted "after the record"), so a head never sends a T_WACK its record
  lacks (U2 never meets an honest head); (3) a T_WIT of an answer with no commitment open (neither the newest answer's nor answer 1's
  open draw) is neither acknowledged nor listed (counted), never "bad"; (4) T_PARK's wait polls every 20 ms, and with his next op waiting
  (the channel's NEW Serve::turn_waiting) no T_PARK goes to any session of the open commitment; (5) the member reads its node's newest
  round every 3 s in a thread of its own (only with MT_BLOCK_WIT_DIR set), and under MT_BLOCK_TEST_BEACON reads the file at each T_ENDC;
  (6) the lock file holds the first T_ENDC's 122 bytes, so a second commitment is told apart in any process of the device key; a lock
  that exists and cannot be read is "held" (counted), never a T_WIT; (7) **a kind-2 WREC is kept a session** (at most one), not a device
  (the design's "of its first session"): the ledger applies every kind-2 WREC of a member that answered a step, so a device's second adds
  nothing it would not count; (8) the WRECs are kept in memory, at most 256 (the oldest dropped, counted), until the economy's seal
  (G.30); (9) the record's `model` (16) is block 1's identity (its 32 hex as 16 bytes), N 0 and the epoch 0 (no META: the ledger is not
  built, so e is E_MAX); (10) U from the node's `meter` line's `uplink_net_kbit` (NOT VERIFIED against a node's line: none, `-` or no
  node is class 3); (11) the boot's id: Windows' BootId (the registry's count of the machine's boots), Linux's boot_id, macOS's
  kern.bootsessionuuid, hashed (BLAKE2b-128 over "DNILE-BOOT1" and its source); unknown: 16 random bytes a process (so the wall clock
  bounds the window); (12) an open draw is completed only by a head-serve of the same key (MT_BLOCK_KEY_FILE): another key's is left
  (counted); its round r is asked every second until it verifies or its window ends; (13) the design's "a decoy forced" is the share
  `999:999:50:5000:4000` (T_p = 2^64 - 1, so the record holds under draw-verify); MT_BLOCK_TEST_EXAM_FORCE is not built; (14) NEW test
  switches MT_BLOCK_TEST_NO_WIT (a member before v2.185) and MT_BLOCK_TEST_WIT_NO_VS ("wit" without "vs"), for check_profile's list;
  (15) SX6's bad-vote stranger: the head drops a member whose vote fails at its first such answer (VS-I1, MT_BLOCK_TEST_BAD_VOTE_SIG), so
  it gets no T_ENDC and keeps a kind-2 WREC of why 2 (its end), not why 1 (SX6's line corrected here); (16) SX6's one-sided friend: a
  member with a friends file serves only those heads, so one whose file lacks the head's key cannot serve it; test_exams.py's own and
  friend members have no friends file, so their bit is 1 where the open marks them (the one-sided case on the head's side).
  *Round 682 (v2.189), after round 673's run 2:* (17) head-serve takes up an earlier process's open draws (and reads its share, its beacon
  and its records' folder) once, before it says `ready`, not at its first turn (a process that got no turn completed none); (18) the
  test switch MT_BLOCK_TEST_WIT_DELAY_MS keeps the T_WIT and sends it from the session's own wait between messages when its time comes,
  the session serving its steps meanwhile (a sleep in the session's thread had let the head's deadline drop it), on a parked session
  with its place's saved tag counter; a T_PARK ends a T_WIT's wait only once it went.
  *Round 688 (v2.190), after round 673's run 4:* (19) a member keeps every answer's T_WIT apart: each its own send and its own wait
  for its T_WACK (10 s), a T_WACK matched by its j (one of no waiting j is checked against the oldest sent and fails, counted, as
  before); a later answer's T_ENDC no longer ends an earlier answer's wait (a T_WIT in flight while the head began its next turn at
  turn_waiting has its T_WACK come after the next T_ENDC); at most four wait at once, the oldest ending without its T_WACK (counted);
  a T_PARK and the session's end finish those sent, as in (18).

## 8q. The hidden exams' decoy in head-serve (HS-O3's piece HS3.3, docs\plans\hs-o3-design.md 3.1-3.9 and 11.3; round 693; specified 2 Dec 2026 before its code)
- **What this is:** head-serve's exam loop, the largest piece of HS-O3 (design 11.3's HS3.3, its 17 SX cases). It is built in five
  parts, in this order, each its own round (spec text here first, then its code as patch scripts, a new binary, its cases registered
  before they run); a part needs every part before it. The design's sections are the spec of each part's behaviour; this section
  says how each lands in head-serve and holds what the design leaves to the build.
  | Part | What it builds | Its cases | Needs |
  |---|---|---|---|
  | HS3.3a | HPARK: a conversation's state out of the head's contexts and back, in cells, with the rollback first (design 3.1), on his own conversation (no decoy yet: the test switch's empty decoy) | SX25a-SX25d (SX25's parts without a decoy) | HS3.1b |
  | HS3.3b | the conversation object: head-serve's per-conversation state (the record, the sessions, the guesser's state, the step vectors, the words told) gathered so that one process holds his and a decoy's, none read across (design 3.1's last paragraph) | SX15 (his events unchanged, no decoy run) | HS3.3a |
  | HS3.3c | the decoy's life and states, PENDING to RECORDED (design 3.2, 3.3, 3.8), on fake and real chains: the plan from the figures (8o), the soonest-start rule, the gate's local inputs (the offer's stop_why, free memory, 3.4), a close at every state, D_FINISHING through every block, the decoy's set-back failure (MT_BLOCK_TEST_HPARK_FAIL=2) | SX10b (the suite's SX44: round 763), SX12, SX15 (a decoy run), SX18, SX22, SX25 (its decoy half), SX28, SX32 | HS3.3b, HS3.2 |
  | HS3.3d | the I/O thread's non-blocking writer of 64 KB pieces, its stop at his op, the node's `unsend` (link-spec 17.1, mt-node's HS3.3n) and `unsend ?`, the node's `meter` and `uplink_net_kbit` in the gate (design 2.6, 3.4, 3.7) | SX11, SX16, SX37, SX43 (R and N: the link lane's shaped lines) | HS3.3c, HS3.3n |
  | HS3.3e | D_PROMPT's abandon and D_CATCHUP, the slot (design 3.7), the stalls and every mark closing its carriers, a replacement under the fit, one stranger block and the lab's candidates (design 3.5) | SX13, SX20, SX21, SX41 (SX16b's F half at night) | HS3.3d |
  The choosers by class vectors (HS3.4) and every stranger block judged with second and third readings (HS3.5) come after HS3.3e,
  as design 11.3 orders them.
- **HS3.3a, HPARK (design 3.1), when:** only in head-serve's WAITING (7z: his answer's `end` sent, its T_ENDCs sent (8p), no step in
  flight, his next op not yet read), and only at D 1 (MT_BLOCK_PIPE unset or 1: the step pipeline's copies are the pipeline's own
  state, as the members' T_PARK is sent at D 1 only; head-serve refuses D 2 or more at its start, 7z, so this is the second wall
  (amended in round 699)): at D 2 or more no swap, counted "HPARK refused: the pipeline's copies" (a
  named limit, as T_PARK's). A conversation whose chain runs as a ring (chain-spec 17) is refused the same way ("the ring").
- **The contexts:** the head's front context (its layers, sequence 0), its heads' context (the output, sequence 0), the tail's
  context (layers a to L, sequence 0) when the open names a tail, and the MTP layer's context (sequence 0) when MT_BLOCK_MTP is on.
  Nothing else of the head is in a context. The host side of the conversation (the guesser's last hidden row and next guesses, the
  record, the sessions, the step vectors) is HS3.3b's object: in HS3.3a it stays where it is (the empty decoy touches none of it).
- **The rollback before the save (design 3.1 (1), SX-I29):** each context goes back to the place its own next step would go back to,
  the conversation's place: the front, the heads and the tail to the next step's first position (the `used` of his answer's `end`),
  the MTP layer to the position its next feed starts at (its kept positions and the answer's last word stay; the guesses past them
  go). Each by llama_memory_seq_rm from that position on, which takes the recurrent state back by the last call's snapshots (round
  146's MT_BLOCK_RS). A rollback refused (beyond the last call's snapshots): no swap, nothing changed, counted "HPARK refused: the
  rollback" (the next step would have met the same refusal: never silent).
- **The save (design 3.1 (2)-(3)):** each context's sequence state size (llama_state_seq_get_size); their sum must fit the room, free
  memory less 2,048 MB (the member's park rule; 3.4 (4)'s more_mb comes with HS3.3c's gate); one buffer of that size locked against
  paging (lock_region, privacy-spec P2); each context's state copied in (llama_state_seq_get_data, its exact size, under the model's
  lock); only when every copy is whole, each context's sequence zeroed and removed (llama_mt_zero_seq) and its scratch zeroed
  (llama_mt_zero_scratch). A refusal at any of these (the size unreadable, the room, the lock, a short copy) leaves every context as
  it was (nothing is zeroed before every copy is whole), the buffer zeroed and freed, counted "HPARK refused: <why>".
- **The set-back (design 3.1 (4)):** each context's state set from its part of the buffer (llama_state_seq_set_data, its exact size);
  then the check: each context's state read again (get_data) equals its saved bytes (the same positions in the same order with the
  same data: SX-I29 as an outside reader can see it; the cell indices are llama.cpp's, its own stream a sequence); then the buffer
  zeroed and unlocked. A set-back that fails (a short set or a check that differs) loses his state: every context of the
  conversation cleared, the conversation marked lost, and his next op (`turn` or `continue`) ends at once `end` failed with code
  `internal` (7z's codes) and no word: the engine resumes it from its record (HS-O2), so his text never changes silently (design 3.1's
  risk, HP-I2). The process goes on (his `close` or the input's end as before).
- **The test switches (named; never in a profile, check_profile refuses each):** MT_BLOCK_TEST_HPARK_SELF=1, in each WAITING his state
  out and back at once (an empty decoy: HS3.3a's frame until HS3.3c's decoys); MT_BLOCK_TEST_HPARK_FAIL=1 his set-back made to fail
  (the check's copy changed by one byte), 3 the save refused (as a lock refused); 2 (the decoy's set-back) is HS3.3c's.
- **What is said:** to the log only (E.ev; never the channel: SX-I14), one line a swap: "HPARK out: <n> contexts, <MB> MB, the place
  <p> (block-layer-spec 8q)", "HPARK back: <n> contexts, the same bytes (<ms> ms in all)", or the refusal or the loss with its why.
- **Invariants:** HP-I1 (design SX-I29) every context rolled back to the conversation's place before it is saved, and set back to the
  same bytes, checked; HP-I2 never a wrong word: a set-back that fails ends his next op failed `internal`, no step ever runs on a
  part-set state; HP-I3 the copy locked against paging while it lives, zeroed before it is freed (P2, P1); HP-I4 a refused swap
  leaves every context as it was; HP-I5 no swap at D 2 or more, or on a ring.
- **HS3.3a's cases (tools\mt-block\suite\test_exams.py, frame F: fake members, the mini's head on the CPU, one pass each; their
  timing parts none):** SX25a MT_BLOCK_TEST_HPARK_SELF=1, MT_BLOCK_MTP 2, three turns: every WAITING's "HPARK back: ... the same
  bytes", and his three answers' text and words byte for byte those of the same run without the switch; SX25b with
  MT_BLOCK_TEST_HPARK_FAIL=1: the first WAITING's loss line, his second turn's `end` failed `internal` with no word, the close
  exit 0; SX25c with MT_BLOCK_TEST_HPARK_FAIL=3: every WAITING's refusal line, the texts byte for byte the plain run's; SX25d with
  MT_BLOCK_PIPE=2 (amended in round 699): head-serve's start refusal (7z: "HEAD-SERVE: MT_BLOCK_PIPE >= 2: refused at the start" in
  its error stream, never ready, its one `end` failed `start` with no word, exit 1), the plain run's events, no HPARK line: HP-I5
  holds by 7z's refusal, HPARK's own ("the pipeline's copies") checked by the selftest's table.
- **HS3.3b, the conversation object (design 3.1's last paragraph; specified in round 697):** head-serve's host state of one
  conversation gathered into one object, so that a process holds two (his and, from HS3.3c, a decoy's) and none is read across. The
  model and the contexts stay one (design 3.1: not a second set of contexts); HPARK (HS3.3a) swaps what the contexts hold, the
  object swap what the host holds. Its fields, by run_head's names (round 697's inventory of mt-block.cpp's run_head):
  - his turns and his resume: user, prompt, turns, turn_next, turn_n, turn_k, turn_ut, turn_made, n_stop, hs_rp, hs_rec,
    hs_rec_live, hs_rk_F, hs_rk_tb, hs_rk_ta, hs_prefix, hs_sys, hs_m1;
  - the place and the text: pt, np, phash, jcuts, text, used, worst, cur, pos, hist, drafts, gen, n_steps, n_guessed, n_kept, F0,
    t_b, t_a, seg_tb0, seg_ta0, seg_pt, tok_done, seg_text0, seg_gen0, seg_tn0, seg_tnext0, seg_start;
  - the guesser's host side: pends, pend_h, mtp_h, hn, mtp_next; the cost rule's figures acc_k, acc_t, t_row, t_hist, t_last;
    the answer's measures ans_dt, ans_rows, ct_steps, ct_first, ct_skip0;
  - the flight and the replay: fl, k_send, journal, jpre, the rs_ values, jc_lines, jc_done, t_replay, rec, text_at, redos,
    replays, k2r, cmp_from; the step vectors pos_at, hist_at, gen_at, pend_at, tnext_at, tn_at;
  - the pause and the park: the pause_ values, la_job, la_blk, la_next, park_again, rec_ans, rec_from, rec_cut_on, rec_cut_k,
    hs_base, hs_live_k0, hs_rep_lim;
  - the witness state (8p): wit_open, wit_last_j, wit_d (the head's witness table's `cur` and `draw` set from the incoming object
    at each swap);
  - what the engine was told: hs_told, hs_ends, tok_ends, hs_c, hs_lost, hs_crl, hs_stopped, hs_parked, hs_cont, hp_lost, hp_end;
  - the last resolved step: at WAITING the answer's last step is still the flight's front and its loop locals (k, n, t0, a, t,
    eog, keep, capped, more_replay) are read after the wait by the next turn: they are the object's, carried across the wait;
  - the engines' conversation (E's and each other block's engine; swapped under the engine's lock, its I/O thread reading the
    engine (amended in round 698)): conv, order, log, step_first, votes, used,
    used_rows, cur_step, n_ids, replay_end, prompt_hash, open_n, est_kb, the line_ values, check_drawn, checked, the told_ values,
    check_u, the dispute_ values, exam, the bait_ values, exam_prior, exev_pending, any_outvoted, the third_ values, n_emerg,
    n_takeover, kind_told, pipe_d, started; the conversation's exclusions (kx, each candidate's excl_keep); the head's shared
    ring state, flap_convs and n_end;
  - **not swapped, though the conversation's (amended in round 698): its sessions.** Head-serve's I/O thread serves every
    session at every moment, his parked members' too while a decoy runs (their T_WITs and the T_WACKs at once, a member's BYE or
    loss: 8p, design SX-I10). So each engine holds the sessions of every conversation of the process, each session tagged with
    its conversation's object; the I/O thread serves all of them; the step path, the joins, the parks and the replays read and
    write only the live conversation's. A session's own fields (its socket, keys, ids, its witness and park state) are its own
    and need no swap. Which other engine fields the I/O thread reads is listed by HS3.3b's code round (an inventory of the
    engine's I/O path): each is either swapped under the engine's lock or made the session's.
  - his channel's conversation (head-serve's open, maxw, turn_no, words, used, t_turn, t_stop, last_end, answer_open,
    last_stopped): his object's alone. A decoy's object has none: its turns come from its plan (design 3.2) and it never reaches
    the channel (SX-I14).
- **The process's, not the object's (decided under decision 246):** the model, its vocabulary and the four contexts (HPARK's); the
  batch and the host rows h, h2 and last, zeroed at every swap (they hold a step's rows: CO-I2); the end-of-turn token; the card's
  decision and register; the warm figure; the prompt reader; the I21 draw's probability and random (each conversation draws from
  the process's random, as two conversations of two processes do); the head's own speed (own_ms_hist, head_ms); the candidates and
  cards known (cands, card_held, card_gone, card_miss, t_cards: what the network is, not what a conversation did), each object's
  exclusions its own; the region job and the speeds writer; the status file and head_inst (the process's: a decoy writes no status
  line, design 3.9); the events log (his; a decoy's lines are HS3.3c's, to its own record); the engine objects themselves and
  their I/O threads; the test switches; the pipeline's depth (1 at any swap: HP-I5). Decided: the cost rule's figures are the
  conversation's, each object starting from the process's start values, because a decoy's guesses must be its own text's as a real
  conversation's are, and must not move his.
- **The swap:** one list, beside the object's definition, exchanges every field of the live state with the parked object's
  (std::swap of each; the inventory above is that list, in that order). The live state stays in run_head's own names (its 3,800
  lines unchanged: the smallest change to the code that serves every conversation today); the parked object is the only other
  copy. The order at a decoy's turn (HS3.3c): HPARK out his contexts, his object swapped out, the decoy's in, its steps, HPARK out
  the decoy's contexts, the objects swapped back, HPARK back his. A refused HPARK swaps no object (a decoy needs the contexts).
  Named: the list's completeness is not a thing the compiler can check (a local missed from it stays live and would be read
  across); SX15's decoy half (HS3.3c) is the check, his events equal with decoys forced.
- **The test switch (named; never in a profile, check_profile refuses it):** MT_BLOCK_TEST_CONV_SELF=1, with
  MT_BLOCK_TEST_HPARK_SELF=1: at each WAITING, after "HPARK out", his object swapped with a fresh one (every field at its start
  value), the scratch zeroed, the objects swapped back, then "HPARK back"; the log's line "CONV out and back: his object parked,
  a fresh one live, his back (block-layer-spec 8q, HS3.3b)" (as built in round 762: two lines and a hold, "HS3.3b as built" (10)).
- **Invariants:** CO-I1 every per-conversation datum is in the swap's list or is a session of its conversation; a parked object
  is touched by nothing but the swap, and its sessions by nothing but the I/O thread's serving (amended in round 698);
  CO-I2 no row of one conversation is in the other's step (the host rows and the batch zeroed at each swap); CO-I3 an object is
  swapped only at WAITING, after a whole HPARK out, and swapped back before HPARK back; CO-I4 his events and texts are not changed
  by the object (SX15).
- **HS3.3b's cases (test_exams.py, frame F as HS3.3a's):** SX15a three turns with a stop at the second and a continue after it,
  on the previous binary and on HS3.3b's: the channel's events equal but each event's ms; SX15b the same with
  MT_BLOCK_TEST_CONV_SELF=1 and MT_BLOCK_TEST_HPARK_SELF=1: each WAITING's "CONV out and back" and "HPARK back ... the same bytes",
  the events SX15a's; SX6a, SX7a and SX25a again (HS3.1b's and HS3.3a's paths unchanged). SX15's real chains and its decoy half
  are HS3.3c's.
- **HS3.3b as built (rounds 761-762; specified in round 761 before the code; decided under decision 246):**
  (1) **What head-serve's I/O thread reads of an engine (the inventory owed by round 698).** Its loop (io_loop) polls every session of
  `ms` and, for each one with something to read or write: connected and hello_ok (only for a CONNECTING or HELLO session: its join's
  HELLO and HELLO_OK read `conv`, `open_n`, `est_kb`, `model_id`, `kx`, `log`, `votes`, `used`, `pipe_d`, `started`, `kind_told`,
  `cur_step` and `cands`), read_in (the session's own buffers and keys; an ANSWER's header checked against the session's own `owed`,
  and `log[owed.front().idx]` only when it owes something), on_msg (T_WIT: wit_in, the witness table's commitments `cur` and `draw`;
  T_ERROR: the candidate (`cands`) and gone; T_NOTICE: the session's own leaving; T_BYE and every refusal: gone; the ring's messages
  only for a session on a ring), flush_out (the session's own queue and `owed`), pump (`log`, `n_embd`, `out_max`, then
  check_caught_up: `oldest`, `oldest_first`, `cancelled`, `cur_step`), tick (each session's deadline: `log`, `oldest`, `cancelled`,
  `recent` and the FOLLOWING count through behind and deadline_ms; the candidates' probes: `cands`, `in_use` over every session), gone
  (the session, the candidate's bars in `cands`, `kx` and each candidate's `excl_keep` and `excl_keep_fault`, `pending_flaps` and
  `flap_losses`, `cur_step` in its line), the PING of a chain's members (the session), and the ring's service (nothing with the ring
  off). Of these, the conversation's are `conv`, `open_n`, `est_kb`, `kx`, `log`, `votes`, `used`, `pipe_d`, `started`, `kind_told`,
  `oldest`, `oldest_first`, `cancelled`, `recent`, `cur_step`, the candidates' `excl_keep` and `excl_keep_fault`, and the witness
  table's `cur` and `draw`: each is swapped under the
  engine's lock (the one lock of every block, HeadShared's), and a parked session never reaches the code that reads the live ones:
  (3) below. The rest (`ms` itself, `cands` but the two `excl_keep` fields, `n_embd`, `out_max`, the trust and flap lists, the minimum
  version) is the process's.
  (2) **The sessions' tag.** Each session (HMem) carries `co`, its conversation's number (a probe -1: a probe is the process's, never
  parked); each engine carries `co_live`, the live conversation's number, swapped with the object's own `co`. A session is parked when
  its `co` is 0 or more and not `co_live`. A member's id stays unique across the process's conversations (`n_ids` is the engine's
  counter, never swapped), so by_id finds a session of either conversation and `order` (swapped) names the live conversation's alone.
  (3) **A parked session's serving.** pump and tick pass over it (it is fed nothing and has no deadline: it owes nothing, its whole
  log was sent before the swap: (4)); read_in and on_msg serve it as any session (a member at rest sends T_WIT, PONG, NOTICE, BYE or
  ERROR; an ANSWER fails the header check, it owing nothing, and is a broken protocol); wit_in classes its T_WIT against its own
  conversation's commitments, which the swap moves to the witness table's parked pair (`pcur`, `pdraw`), so a late T_WIT of his
  answer read while a decoy is live is his commitment's (CO-I6); gone of a parked session does at once the session's part (its socket
  closed, its queue, its state) and the network's (the candidate's bars `excl_until`, `excl_fault_until`, `excl_n`, `loss_until`,
  `free_s`, the flap's hold), its doubling counted on the candidate alone, and keeps its conversation's part (the key's exclusion in
  `kx`, the candidate's `excl_keep` and `excl_keep_fault`) in the session (`co_due`, `co_d`, `co_t`, `co_bykey`) until its
  conversation is swapped back, when the swap's settle applies it and writes the loss's line (CO-I5).
  (4) **The swap's precondition: the live conversation at rest.** Every session of the live conversation (each engine's, `co` equal to
  its `co_live`) is FOLLOWING with nothing owed and its whole log sent, or GONE; else no object is swapped, the log's line "CONV refused:
  block <b>'s member <id> (port <p>) is not at rest (<state>)" says why, and HPARK's back follows as without the switch. So no parked
  session is ever CONNECTING, HELLO, FEEDING or CATCHING, and none owes an answer.
  (5) **Round 697's list as built.** Not swapped: `n_ids` ((2)); the ring state (HP-I5 refuses a swap on a ring, so it is never live
  under a swap); `third_s` (a setting); a candidate's network bars ((8)). Swapped once a head, not per engine (HeadShared's, each engine
  holding a reference): `prompt_hash`, `flap_convs`, and `n_end` (its count exchanged). Added: `jf` (the journal file: head-serve
  refuses MT_BLOCK_JOURNAL, 7z, so it is none; a decoy's object has none), `cur_first`, `oldest`, `oldest_first`, `cancelled`,
  `last_used`, `recent` and `told_unchecked`, `told_new`, `three_said` (the step's own figures, in round 697's "the told_ values" and
  its loop's state). run_head's `prompt`, `phash`, `jcuts`, `n_stop`, `hs_base` and `hs_rep_lim` lose their const to be swapped (they
  are never assigned after their start: unchanged behaviour). The witness table's `cur` and `draw` are swapped with the object's pair
  and the outgoing pair set as the table's parked pair ((3)).
  (6) **The iteration's locals.** At WAITING the answer's last step's locals (k, n, t0, a, t, eog, keep, capped, more_replay, and the
  flight's front `s`, which is the object's `fl`) live in his iteration's frame; HS3.3b's swap is made and undone inside the WAITING
  block of that iteration, so they are never read across and are not in the object. Named for HS3.3c: a decoy that runs its own steps
  must keep his iteration's frame across them (the step loop made a callable run from his WAITING, its frame kept on the stack, or
  the locals moved into the object); HS3.3c decides it with its decoy's turn.
  (7) **A fresh object.** Every field value-initialized, then the start values that need no prompt: the -1s (turn_k, np, la_blk,
  pause_blk, pause_k, hs_live_k0, hs_c's three, each engine's told_open, dispute_step, dispute_mem, dispute_idx, dispute_a, dispute_b,
  last_used), the vectors sized by the blocks (park_again, pause_again), by the width (pend_h, mtp_h) and by the guesser's figures
  (acc_k at 1.0, acc_t at 2.0, t_row, t_hist, t_last at -1), line_P 512, pipe_d 1, t_replay now, and a new `co` for every engine. Its
  prompt's (user, prompt, pt, np, phash, F0, t_b, t_a, the seg_ values, cur, hist, rec_cut_k, n_stop, conv, open_n, est_kb) are
  HS3.3c's decoy start.
  (8) **The candidates' exclusions.** Each candidate's `excl_keep` and `excl_keep_fault` are the conversation's (swapped as one map,
  the address's two values, a missing one 0); its `excl_until`, `excl_fault_until`, `excl_n`, `loss_until` and `free_s` stay the
  process's: a member his conversation lost is barred for a decoy for the bar's time too (the network's view of the address). Whether
  a decoy that avoids his lost members is a tell is HS3.3e's (design 3.5's members), named here.
  *Round 964 (the mt-block lane's decision, open item G.36 (v); mt-block v2.235, built, not run):* a "this conversation" exclusion
  (excl 2) is the process's, whichever conversation set it, a decoy's too; it is not its object's alone. Why: (1) a member sees
  the same from a head after its fault whether a decoy or the person's conversation met it (that head never comes back to it), so
  a decoy's fault leaves no behaviour a member could tell a decoy by; (2) a member that broke the protocol or lost a takeover where
  it was examined is not then handed the person's words (I19's purpose; a decoy's verdict would be worth nothing otherwise). What
  the code lacked for that: a lift of a record's ban (BENCH lifted, LIFTED) set `excl_until` back to the LIVE conversation's
  `excl_keep`, so a lift during one conversation dropped another conversation's excl 2 on that address for the whole process.
  From v2.235 each candidate holds `excl_conv`, the latest excl 2 any conversation of the process set (never swapped), and a
  lift leaves max(`excl_keep`, `excl_conv`) (pure `excl_lift_to`). **CO-I12:** no lift of a record's ban ends a "this
  conversation" exclusion that any conversation of the process set. With one conversation `excl_conv` is never above
  `excl_keep`: nothing changes there. Named: the key's exclusion (`kx`, I19b) stays the conversation's own, as (8) says, so an
  address that shows its key only at its greeting is refused by the address's bar, not by the key's, in the other conversations.
  (9) **The step path's loops over the sessions** (the engine's submit, any_coming, deadline_ms, say_bye_all, bye_owing_nothing,
  bait_all and third_coming, and run_head's loops over each engine's `ms`: the joins, the parks, the T_ENDCs, the replays, the
  votes' waits) read every session today. In HS3.3b no step runs while a conversation is parked (its only parked window is inside
  WAITING, under the test switch), so they are left as they are; HS3.3c, whose decoy runs steps while his sessions are parked, filters
  each to the live conversation (CO-I1's other half), checked by SX15's decoy half. in_use and joined_at count every session of the
  process (a parked member's address is held, as another block's is: decision 148).
  (10) **The test switch as built:** MT_BLOCK_TEST_CONV_SELF=1 (with MT_BLOCK_TEST_HPARK_SELF=1; alone it is said and ignored): at
  each WAITING, after "HPARK out", the precondition (4), then his object swapped with a fresh one (7) ("CONV out: his object parked, a
  fresh one live (block-layer-spec 8q, HS3.3b)"), the scratch zeroed (the host rows h, h2 and last, the MTP layer's batch), the fresh
  object held live MT_BLOCK_TEST_CONV_SELF_MS milliseconds (a test switch: 0 by default, at most 60,000) with the lock free, the I/O
  thread serving his parked sessions, then swapped back, the parked losses settled ("CONV back: his object live again (<ms> ms
  parked; <n> parked losses settled) (block-layer-spec 8q, HS3.3b)"), then "HPARK back". Never in a profile (check_profile refuses
  every MT_BLOCK_TEST_ name).
  (11) **Invariants added:** CO-I5 a parked session's loss changes no live conversation's state: its conversation's part is applied
  when its own conversation is live again (SX15d); CO-I6 a parked session's T_WIT is classed against its own conversation's
  commitment, never the live one's (SX15c).
  (12) **The cases (test_exams.py, frame F as HS3.3a's):** SX15a three turns, a stop at the second and a continue after it, on the
  previous binary (v2.192) and on HS3.3b's: the channel's events equal but each event's ms; SX15b the same with
  MT_BLOCK_TEST_CONV_SELF=1 and MT_BLOCK_TEST_HPARK_SELF=1: at each WAITING "CONV out", "CONV back" with no loss and "HPARK back ...
  the same bytes", the events SX15a's; SX15c SX6h's frame (the exam share forced, a T_WIT 7 s late) with both switches and a hold of
  4,000 ms: the late T_WIT read in the hold and classed "after the park" against his commitment (SX6h's line), no "no commitment of it
  open" line, the other member's status 1 (CO-I6); SX15d two members, both switches and a hold of 6,000 ms, one member killed in
  the hold: its loss's line as a parked conversation's at once, its settle line at the swap back, before "CONV back", which counts it (CO-I5; round 765), turn 2 done with words by
  the other, exit 0; and SX6a, SX7a and SX25a again.
- **HS3.3c, its frame and its parts (decided in round 763 before its code, under decision 246; HS3.3b as built (6) and (9) named
  them):**
  (1) **How a decoy's steps keep his frame and their own: each conversation's step loop on a thread of its own, one running at a
  time (a baton).** run_head's step loop (its `for (;;)` after the start, WAITING inside it) becomes one lambda, `conv_loop`, made
  after the start and capturing the start's names by reference; his thread (run_head's) calls it as today. A decoy's start makes a
  thread that waits for the baton, and when it has it calls the same `conv_loop` with the decoy's object live (HS3.3b's swap).
  At his WAITING, after "HPARK out" and his object swapped out, his thread hands the baton to the decoy's thread and waits; the
  decoy's thread runs until a yield: its own WAITING (its next turn not due in this pause: D_GAP or D_PARKED) or a park between its
  steps (his op, a close, the gate closing: 3.3's edges), where it hands the baton back; his thread swaps his object in, "HPARK
  back", and serves his op. So every frame (his WAITING iteration's locals k, n, t0, a, t, eog, keep, capped, more_replay, his
  flight `s`; the decoy's own) stays on its own thread's stack, unmoved, and no iteration of the loop is entered in its middle.
  The two others named in HS3.3b (6) are refused: a nested call returns at the decoy's first park and loses the decoy's frame (the
  rest of its WAITING's iteration reads t, eog, gen and pos), and the locals moved into the object need a loop iteration entered in
  its middle (C++ forbids a jump past an initialization; the 900 lines of the loop rewritten as a state machine).
  (2) **The baton's rules (new invariant CO-I7):** exactly one conversation's thread runs head code (the loop, the contexts, the
  engines' step path) at any time; a thread runs only while its own object is live, the swap made by the thread that hands the
  baton over, under every engine's lock, before the other is woken; no lock is held across a handoff (a handoff is made only where
  the loop holds none: its WAITING's wait and between steps); the I/O threads serve both conversations' sessions throughout (HS3.3b
  (3)). The decoy's thread never outlives the process's close: at his close every decoy thread is woken with its Serve closing, ends
  as 3.3's close edge says within HS-I9's 2 s, and is joined before run_head's end.
  (3) **The returns.** The loop's own `return head_exit(1)` statements (12 today) and its `break`s that fall to the code after it
  (the conversation's end) keep their text: inside `conv_loop` a local `head_exit` hides run_head's, which on his thread is run_head's
  (unchanged: the process's exit) and on a decoy's thread ends the decoy (CLOSED: its members told BYE, judged on what was answered;
  3.3's "any decoy state" close), never the process. A fault of the decoy's own (a context refused its feed, a member's broken
  answer) so closes the decoy and his conversation goes on; a fatal of llama.cpp's (HD-I2's path) ends the process as today, his
  channel told by his Serve ((4)).
  (4) **The channel.** `g_hs` stays his Serve at all times (the channel's reader, head_fatal_fn's last event, the stop and the
  close). The loop and the start's lambdas it calls (hs_tell, hs_look, rec_answer, the end) read the live conversation's Serve
  through a pointer of the object, `cs` (his: `g_hs`; a decoy's: its own Serve with no output: its events written to no channel,
  its answer's end kept for its record (3.8), its wait_turn the yield of (1), returning its next turn from its plan when due or 0
  when the decoy is closed). Engine::ev's END-line note goes to `cs` (a decoy's END never sets his `last_end`).
  (5) **The lines.** The events log stays his (SX15: his log equal with decoys forced but for the decoy's absence; SX-I14: no
  "EXAM" anywhere in it or in the error stream). A decoy's lines go to its own record's log (3.8), never his: each engine's line
  sink is the live conversation's (swapped with the object), and a parked session's lines (read_in, on_msg, wit_in, gone: HS3.3b
  (3)) go to its own conversation's sink by its `co`.
  (6) **The step path's filters (HS3.3b (9)):** every loop over an engine's `ms` in the step path (the engine's submit, any_coming,
  deadline_ms, say_bye_all, bye_owing_nothing, bait_all, third_coming; run_head's joins, parks, T_ENDCs, replays and votes' waits)
  passes over a parked session (CO-I1's other half): a decoy's step never feeds, waits on, parks or says BYE to one of his members,
  nor his to a decoy's. Checked by SX15's decoy half and SX28 (his members never see a decoy message).
  (7) **The parts, each its own round with its cases registered before they run (HS3.3c is too large for one):**
  HS3.3c1, the frame and a forced decoy between his turns: (1)-(6); a test switch MT_BLOCK_TEST_DECOY=1 (named; never in a profile)
  that forces one decoy at the process's first WAITING, its plan fixed (two turns of decoy_turn's text, its most words 24, its gap 0),
  its members the open's own candidates (HS3.4's chooser by class vectors comes later: named shortcut), run PENDING, STARTING (one
  piece), JOINING, D_PROMPT, D_CATCHUP, D_STREAMING, D_GAP, its second turn in the next pause, D_DONE, JUDGING, RECORDED, parked only
  at a yield between its turns (D_GAP, D_PARKED; his op waits for the decoy's step in flight, at most one step's time: named, mended
  in HS3.3c2); cases SX15e-SX15g (his events and log with a decoy forced equal to the plain run's but each event's ms; the decoy's
  record written; no decoy message to his members and none of his to the decoy's) and SX28's first half (turn 1 in pause 1, turn 2
  in pause 2 from the members' parks).
  HS3.3c2, his op mid-step: D_STREAMING's park between steps at his op (T_ENDC, T_PARK with the step loop's upto), D_FINISHING (the
  swap at once with the decoy's contexts rolled back to the step's start, the step finished through every block on the I/O thread,
  its answers and votes collected; the slot's local work at the decoy's next pause until HS3.3e's slot), a member lost in
  D_FINISHING (CLOSED), MT_BLOCK_TEST_HPARK_FAIL=2 (the decoy's set-back fails: the decoy closed and judged, his conversation on);
  cases SX25e-SX25g (SX25's decoy half) and SX28's second half; SX12 (frame R) on the night list.
  HS3.3c3, the decoy's life from the draw: a yes's pending entry (HS3.1a's file) taken in a pause, the plan from the figures (8o),
  the soonest-start rule (3.2), the turn-fit rule, the gate's local inputs (3.4 (1), (3) with the offer's `stop_why` and its node's
  `meter` line, (4) free memory, (5) the engine's 600 s), a close at every state (3.3's close edges); cases SX44 (the design's
  SX10b, renamed: test_exams.py's SX10a-SX10c are HS3.1b's), SX18, SX22 and SX32.
- **HS3.3c1 as built (round 767, mt-block v2.195; decided under decision 246 before its code, after run_head's start read whole):**
  (1) **The sessions' two lists (new invariant CO-I8; 8q (6) made structural).** Each engine holds `ms`, the live conversation's
  sessions and the probes, and `ms_pk`, every parked conversation's sessions. `conv_swap` moves each session to its conversation's
  list (a session is still never swapped: HS3.3b's round 698 rule; its list follows its `co`), each list kept in its add order (a
  session's `seq`, given by `add`). The step path reads `ms` only, so a decoy's step cannot feed, wait on, park, count or say BYE
  to one of his sessions, nor his to a decoy's, in any of run_head's loops (about a hundred: one filter a loop, as round 763 wrote,
  would be a hundred chances of a miss). The I/O thread polls, reads, writes, pings and pumps both lists (HS3.3b (3); `pump` and
  the deadlines still pass a parked session over: `parked()` stays, the I/O path's check); `stop_all` (the process's end) says BYE
  to both. CO-I8: every non-probe session is in `ms` exactly when its `co` is the engine's `co_live`. I17's one-place check and
  `in_use` read `ms`: a decoy's session may share a device with his parked one in HS3.3c1 (the shortcut (9) names; HS3.4's
  X_host ends it).
  (2) **The lines' sinks (new invariant CO-I9; 8q (5)).** A line's conversation is a thread-local value the I/O thread sets to the
  session's `co` around each session's handling (connect, read, write, pump) and clears after (-1); `Engine::ev` writes to the sink of
  that conversation, or of `co_live` when none is set (the step thread's lines). His sink (co 0) is the engine's file as before;
  another conversation's is HeadShared's `sinks` entry for its co (its log and its Serve, which takes the END lines' note, 8q (4)),
  and a conversation with no entry writes to his (round 762's CONV_SELF test object, so SX15b is unchanged). A probe's lines (co -1)
  go to the live conversation's sink (named). CO-I9: no line of a session of one conversation is written to another's sink.
  (3) **cs and the channel (8q (4)).** `cs`, a run_head local made at its start (his: `g_hs`) and a field of the object, is read by
  the loop and the lambdas it calls (hs_tell, hs_look, hs_back, nstop, tok_put, rec_answer, wit_commit's marks, a PAUSED's end);
  `g_hs` stays his everywhere else. A decoy's Serve is an `hs::Serve` with no output (its events written nowhere; its `end_answer`
  keeps its state for the record). wit_commit's draw is his conversation's only (a decoy never draws: design 3.2).
  (4) **The baton and the yield (8q (1), (2)).** A decoy's state: its object (HConv), its Serve, its HPARK copy, a thread, the baton
  (0 his, 1 the decoy's) under its own mutex. **His WAITING** (after the T_PARKs, after the HPARK_SELF test when on), only when no op
  of his is queued and he is not closing: HPARK out his contexts (refused: no decoy in this pause), his sessions at rest
  (`conv_rest_why`, else HPARK back and no decoy), his object out and the decoy's in (`conv_swap`), the baton the decoy's, then the
  plan's next op in the decoy's queue (or, the first time, its thread made: its start); he waits for the baton; then HPARK back his
  (a failure: HP-I2's loss, as round 694's). **The decoy's WAITING** (its answer ended, its votes waited, its T_ENDCs and T_PARKs
  sent as any conversation's): it ends instead of yielding when its plan is done (D_DONE), his close is read, or its HPARK out or
  its rest is refused (CLOSED); else HPARK out its contexts into its copy, its object out and his in, the baton his, and it waits
  in its own Serve's `wait_turn` with no timeout (its Serve read through a pointer kept before the swap: after the swap the live
  names are his). When an op comes it does its own HPARK back (a failure: CLOSED, its contexts cleared). So each thread HPARKs its
  own state out before it hands over and back after it is woken; the swap is made by the thread handing over (CO-I7).
  (5) **His op while a decoy step runs (D_STREAMING's park at his op, here because c1's bound needs it).** The decoy's loop, after
  each resolved step, reads his Serve's `turn_waiting()` (an op queued, or his close) beside its own stop: its answer ends there
  "stopped", as a real stop between steps (T_ENDC, T_PARK with the step loop's upto), and it yields (D_PARKED); at a later pause
  of his its plan gives a continue of the rest of its most words (3.3's "D_PARKED to D_STREAMING for a planned continue"). The T_PARK
  loop's "his next op" reads his Serve on a decoy's thread too. So his op waits at most the decoy's step in flight and its votes'
  last answers (the bound named in (7); D_FINISHING, HS3.3c2, mends the step in flight).
  (6) **The decoy's start (STARTING, JOINING, D_PROMPT), on its thread with its object live, value by value:** its Serve takes its
  first turn (most words 24); `cs` its Serve; `user` the plan's first text; `hs_sys`, `hs_prefix` empty, `hs_m1` false; `prompt`
  "<|im_start|>user\n" + user + "<|im_end|>\n<|im_start|>assistant\n<think>\n\n</think>\n\n" and `pt`, `np` by mtpr::first's
  pieces (its string checked equal); `n_stop` the limit of 24 words; `F0` the last "<|im_start|>" in pt, `t_b` {F0}, `t_a` {np},
  `seg_tb0`, `seg_ta0` their copies; `seg_pt`, `cur`, `hist`, `rec_cut_k` pt; `seg_start` np; `phash`, `jcuts` as the start makes
  them; every engine's `conv` 16 new random hex characters, `est_kb`, `line_P`, `line_W`, `line_g` from np and 24 words (the start's
  formula), `open_n` 0, `check_u` from the start's `crng`; `E.prompt_hash` phash, `E.pipe_d` 1, `E.started` true; every other field
  its `conv_fresh` value (pos 0, no journal, no flight, no record: `open.record` false). Its members: each block's given addresses
  (the open's members, `groups`; one kept out by I22 skipped as at the start) added under its co ("given at the start (a decoy's,
  block-layer-spec 8q HS3.3c1)") and greeted within 10 s; a block with none FOLLOWING then: CLOSED. Then `hs_look(true)` and the
  loop, whose first step is its prompt.
  (7) **MT_BLOCK_TEST_DECOY=1 (a test switch, named; check_profile refuses every _TEST name).** One decoy, forced at the process's
  first WAITING where (4) lets one run, its plan fixed: two texts from `decoy_turn` (MT_BLOCK_EXAM_SEED_FILE, MT_BLOCK_EXAM_SEED its
  seed when given), each answer's most words 24, the gap 0 (its next turn at his next pause). Not run, with one line in his log
  ("TEST DECOY: not run: ..."), when MT_BLOCK_EVIDENCE_DIR, the seed file or a given member is missing, or the writer is on. In his
  log no other line of it (no "DECOY", no "EXAM"); its lines in `{evidence}/decoys/<id>/log.txt` (CO-I9), its record in
  `record.txt` there: its plan (each text's bytes, most words, gap), each answer's end (turn, reason, words, his pause), its
  sessions' count, its end (D_DONE, or CLOSED and why), and its thread's join time at his close. JUDGING: its votes are any
  conversation's (I21's checker share, the outvotes); the verdicts, EXEV and the trust file are HS3.5's (named).
  (8) **The returns and the close (8q (2), (3)).** Inside conv_loop a local `head_exit`: on his thread it closes the decoy then
  calls run_head's; on a decoy's it returns its code (CLOSED: "a fault of its own"; the fault's own stderr line, a bug's, stays as it
  was: named). At his close (conv_loop's end, his head_exit, and any other return of run_head by a guard) a decoy still waiting is
  woken with its Serve closing (its object swapped in by his thread), runs its close (its votes' wait, BYE) and is joined; its
  record names the join's milliseconds (HS-I9's 2 s). His contexts are not set back after that (his conversation ends).
  (9) **Named limits of HS3.3c1 (each its later part's):** the decoy's members are his (X_host, HS3.4); its start is not cut by
  his op (STARTING and JOINING's exits, HS3.3c3's close at every state; a fake member greets in milliseconds); a step in flight is
  waited for (D_FINISHING, HS3.3c2); its plan is fixed (HS3.3c3's draw and figures); no verdict (HS3.5); no park release by
  MT_BLOCK_PARK_S on a decoy's sessions (its wait has no timeout); the models.status line (every 10 s, process-wide) may be read
  on a decoy's thread.
  (10) **Cases (test_exams.py):** SX15e, SX15's run (three turns, a stop, a continue; one member) with the switch: his events equal
  to the plain run's but each event's ms, his T_PARK lines as many as the plain run's, no "DECOY" or "EXAM" in his log, the
  decoy's log and record written; SX15f, the same with two members: also no member id in both his log and the decoy's (CO-I9) and
  the decoy's sessions two; SX15g, the decoy waiting between its turns at his close: its record CLOSED at his close, joined
  within 2,000 ms, exit 0; SX28a (SX28's first half), his turns sent after the decoy's answer ends in each pause: its turn 1 in
  pause 1 and turn 2 in pause 2, each "done", each followed by its T_PARK line in its log, D_DONE, his three answers done.
- **HS3.3c2's first piece as built (round 768, mt-block v2.196; decided under decision 246):** MT_BLOCK_TEST_HPARK_FAIL=2 (a test
  switch, named in round 694 for HS3.3c) makes the decoy's own set-back fail at its wake as 1 makes his (hpark::back's check copy
  changed by one byte); the decoy is CLOSED there ("its HPARK back failed": its contexts cleared, its close run with its object live,
  its sessions told BYE, recorded), and his HPARK out and back read the switch as 0, so his conversation goes on with his own state
  set back (HP-I1). Case SX25e: SX25's three turns (one member, MTP 2) with the switch and a decoy forced, each next turn sent once
  the decoy has yielded or closed: his events equal to SX25's plain run's but each event's ms, the decoy's record's end "CLOSED: its
  HPARK back failed", no "HPARK LOST" and no "DECOY" in his log, exit 0. Left of HS3.3c2: D_FINISHING (the swap at once with a decoy
  step in flight), a member lost in it, SX25f-SX25g, SX28's second half, SX12 on the night list.
- **HS3.3c2's D_FINISHING as built (round 770, mt-block v2.197; specified in round 769 before its code, decided under decision 246):**
  (1) **When.** A decoy's D_STREAMING step (a step after its prompt: not its prompt's, not a turn's, not a replay; D 1, no ring, no
  writer, a decoy's only shape) waits for a block's answer and his op is queued (his Serve's turn_waiting: a turn, a continue, or his
  close): the wait ends at once. His Serve's reader now wakes the head's waits on a turn and a continue as on a stop and a close
  (wake_fn), and a decoy's step waits are cut into slices of at most 20 ms, so a wake lost between the check and the wait costs at
  most 20 ms (named). A decoy's prompt step or turn step (D_PROMPT) is waited for as in HS3.3c1 (its abandon, its drop and D_CATCHUP
  are HS3.3e's: named).
  (2) **The swap at once.** On the decoy's thread, no lock held: its contexts rolled back to the step's start (the place: the step's
  first position; the front's positions of this step go by this call's snapshots, the tail, the heads and the MTP layer to the same
  place: design 3.1 (1)) and saved (hpark::out, its room and lock as any HPARK); its object out and his in, and the finishing
  registered (the head's `fin_on`, its conversation's number, the step, its messages' places, the awaited block, member and deadline,
  each block's sessions then) in the same critical section as the engines' swap; the baton his; its thread waits there, its frame
  kept (D_FINISHING, then D_PARKED). An HPARK out refused there: the step waited for as HS3.3c1's ("D_FINISHING refused" in its log;
  named).
  (3) **The step finished on the I/O thread (the windows).** An event of a session of the finishing conversation is handled with that
  conversation live in every engine: the engines' halves, the head's shared prompt hash and flap set and the witness table's pair are
  exchanged with the parked object's under the one lock, the session served as any live one (its answer read, judged, its votes kept),
  then the driver, then the same exchange back, all in one hold of the lock (no run_head field is exchanged: no I/O thread reads one).
  The driver: the awaited block's member (the step loop's pick: the first FOLLOWING member owing nothing older; its deadline the step
  loop's, deadline_ms from the wait's start); its answer in: when the block is not the last, the answer's rows cut into the step's
  messages (at most 8 rows a message: a D_STREAMING step's) and submitted to the next block at once, so the forward is written to that
  block's sessions as the block before answers (design 3.3, decision 256 (1)); block_policy's per-step policy (lead demotion, a
  replacement's join, the cards' reads) is not run there: no member joins a decoy while he streams (design 3.3); the next block's
  member then awaited; the last block's answer in: done. Engine 1's I/O thread runs the driver in a window once a loop (at most 50 ms)
  while it is not done or closed, for the deadlines. Every other answer of the step is read in windows as any answer (the votes).
  (4) **A member lost in D_FINISHING:** a session of the decoy that was FOLLOWING at its start gone (its connection, a drop, an
  ERROR, its BYE), or the awaited member past its deadline (dropped as the step loop drops it): CLOSED at once in that window, BYE to
  every session of the decoy, no replacement (design 3.3: the hold forbids a join while he streams); its thread ends at his next pause
  or his close, its record's end "CLOSED: a member lost in D_FINISHING: <block>, <member>, <why>".
  (5) **The slot at the decoy's next pause (until HS3.3e's slot, design 3.7: named).** His next WAITING runs the decoy only when the
  driver is done or closed (else its log's "not run in his pause <p>: its step still finishing" and his state untouched); his object
  out, the decoy's in and the finishing cleared in one critical section; the decoy's thread wakes inside its step: its contexts set
  back (a failure: CLOSED as round 768's); the step's front rows computed again at the step's start and compared byte for byte with
  the rows sent (differing: CLOSED "slot mismatch", design 3.3; MT_BLOCK_TEST_SLOT_MISMATCH=1, a test switch, changes one value of the
  rows computed again); then the step goes on with the driver's members (their answers used now, use() and its judge on the decoy's
  thread; the forwards never sent twice) and its local work (the tail, the heads, the guesser) as any step's; its answer ends at that
  step, stopped (D_PARKED: T_ENDC and T_PARK at its WAITING, as a stop between steps), and a later pause continues it by its plan (the
  continue of HS3.3c1 (5)). The step's time, which holds the park, is kept out of the decoy's step-time figures (the members' answer
  times, the deadlines' recent, its cost rule, its answer measures).
  (6) **His close in D_FINISHING:** the decoy woken closing (his thread swaps it in, the finishing cleared), CLOSED ("his close, in
  D_FINISHING"), its sessions told BYE, joined within HS-I9's 2 s; its slot not run (design 3.3's "its slot first when its answers
  come within the close's 2 s" is HS3.3e's: named).
  (7) **New invariant CO-I10: no thread reads or writes an engine's conversation half (ENG_CONV_FIELDS, co_live, ms, ms_pk) without
  the head's one lock,** so a window's exchange is never seen half made. Its audit (experiments\r769-audit.py over run_head: every use
  of those fields and of the engine's methods that read them, with the lock the braces show open; its output in
  results\r760-r789\r769\audit.txt) found the step thread's unlocked reads of them: the step's answer time pushed to E.recent, CE.cmp
  twice, block_promote's B.cmp, dispute_eng at four places, wit_commit's E.conv; each is now under the lock. Engine::ev chose its sink
  by co_live: a thread's lines now go to its own conversation (a thread-local his thread sets to 0 and a decoy's thread to its number;
  an I/O thread's as before: its session's, else the live one's); END lines are counted in the head's n_end only when written to his
  sink (a decoy's END lines were counted while it was live and the count swapped back: now never).
  (8) **Invariants added:** FIN-I1 a decoy's step in flight at his op is never dropped and never stalls a block: its begun messages
  go whole, it finishes through every block, or the decoy is CLOSED with BYE to every session; FIN-I2 a window exchanges back what it
  exchanged within one hold of the lock, so every other holder of the lock sees his conversation live; FIN-I3 no decoy step resumes
  before its driver is done or closed, and none goes on when the slot's rows differ from the rows sent.
  (9) **Cases (test_exams.py):** SX25f, two blocks of fake members (each answer 1.5 s: MT_BLOCK_FAKE_MS), MTP 2, a decoy forced, his
  turn 2 sent once the decoy's step 1 has resolved: its log's "D_FINISHING" at block 1 with the place its step's start, the forward
  to block 2 and the last block's answer in, then in his next pause the slot "the same as sent" and its answer 1 stopped there; his
  events equal to the same two-block run's without the decoy; nothing of it in his log; exit 0. SX25g, one block of two such members,
  the decoy forced, one member killed once its log says "D_FINISHING": its record's end "CLOSED: a member lost in D_FINISHING", his
  four ends done, stopped, done, done with words, exit 0. Beside them SX25e, SX28a, SX15e and SX15a again (HS3.3c1's paths), and the
  selftest's round 770 line (wait_step's interrupt, a thread's lines to its own conversation, END counted only at his sink). Left of
  HS3.3c2: SX28's second half (a decoy's members' park released past MT_BLOCK_PARK_RAM_S, its planned end keeping its sessions until
  the parks' own timeouts or the host's close), SX12 on the night list.
- **HS3.3c2's D_FINISHING, round 773's mend (mt-block v2.199; specified before its code, decided under decision 246).** Round 770's
  runs (SX15e, SX25f, SX25g) found every D_FINISHING refused on the lab's model: llama.cpp's recurrent memory
  (src\llama-memory-recurrent.cpp) goes back only inside its last call's rows, never past that call's first row (a call of n rows keeps
  n - 1 snapshots), and a sequence's saved state holds no snapshot, only its state at its end. A recurrent or hybrid front holds the
  step's rows when his op comes, so it cannot be rolled back to the step's start; (2)'s "the front's positions of this step go by this
  call's snapshots" holds only for an attention front. The tail, the heads and the MTP layer hold nothing of the step yet (their rows
  are made at its resolve) and go to the step's start as (2) says.
  (2) amended, **the front:** the front's rollback to the step's start is tried first, alone. Taken (an attention front): the front is
  parked with the others as (2) says. Refused (its memory keeps no earlier state; nothing changed by the refusal): the front is not
  parked; hpark::out runs on the other contexts, and once their copies are whole the front's sequence is zeroed and emptied as
  HPARK's (P1; no copy of it is held while he streams). An HPARK out refused: the front untouched (no rows of it computed again: it
  did not go back), the step waited for as HS3.3c1's ("D_FINISHING refused" in its log, as before).
  (5) amended, **the slot's front:** a front that was not parked is computed again from the decoy's record in its first shapes up to
  the step's start (chain-spec 17.9e's way, front_calls: each recorded step's rows at its place, a step's first piece dropping the
  refused guesses of the step before, as a REWIND's); a record that does not end at the step's start: CLOSED ("slot: the front's
  record ends at <p>, not at the step's start <q>"). Then (5)'s check as written: the step's rows computed again at its start in the
  pieces they were sent in and compared byte for byte with the rows sent, now the check of the whole computation again (one value off
  anywhere before shows there). Its cost: the decoy's positions through the head's front layers, once, on the decoy's thread in its
  slot; its line names the calls and the milliseconds. His op that comes in that time waits for it (the slot is not cut: named; its
  measure is the line's milliseconds).
  **New invariant HP-I6: an HPARK copy is taken only at a place every one of its contexts can reach by its own rollback;** a context
  that cannot reach it is computed again from the record, never saved in the middle of its last call.
  **A session's answer while its conversation is parked** (outside a window: (3)'s windows make its conversation live) is never
  checked against the live conversation's log (the live log is another conversation's; round 770's late answer read his log by the
  decoy's index). After the head's BYE (a closed decoy's step in flight at its BYE, (4)): the session ends, no fault ("an answer after
  the head's BYE to its parked conversation"). With no BYE: "broke the protocol" as any answer not owed (no parked session owes one
  outside a window).
  **Cases:** SX25f's check that nothing of the decoy is in his log skips his head's version line (round 770's check counted its title's
  words "D_FINISHING" there); SX25f's slot line gains the front's calls and time; SX25f and SX25g again, beside them SX25e, SX28a, SX15e
  and SX15a; the selftest's round 773 line (the parked answer's rule, pure: after a BYE no fault, without one a protocol break, a live
  session's answer not this rule's; front_calls over a decoy's record: its prompt step with guesses, a plain step, a turn's step and a
  step whose words were cut, the place after them each step's rec_adv summed).
- **HS3.3c2's last piece, SX28's second half (round 774, mt-block v2.200; specified before its code, decided under decision 246).**
  (1) **A decoy's planned end as a left conversation's (design 3.2's D_DONE, SX28's "no BYE before the parks' own timeouts or the
  host's close").** Until now D_DONE told every session of the decoy BYE at once, which no conversation whose person stops coming does.
  Now at D_DONE (its plan's turns done) the head tells none of its sessions BYE: a session its last WAITING parked in its member's RAM
  (T_PARK) stays parked until the member releases it itself (its BYE at its MT_BLOCK_PARK_RAM_S, its owner's memory or its stop: "said
  goodbye", no fault, on the decoy's sink) or the host's close (say_bye_pk, HS3.3c1); a session that did not park (its member does not
  park) is released at MT_BLOCK_PARK_S after the decoy's end, as a left conversation's WAITING releases it (chain-spec 23.6), by the
  I/O thread (a parked session's release time; BYE, then its end with no fault: "released: its conversation left"). Its contexts are
  cleared at once (no turn is left to set them back for), its record and JUDGING as before. Every other end of a decoy (CLOSED: a
  fault, a refusal, his close) still tells its sessions BYE at once (named: those are the head's own ends, not a person's leaving).
  (2) **A decoy's next turn after its members released their parks** (its pause longer than the members' MT_BLOCK_PARK_RAM_S) goes
  23.6's way as any conversation's: at its wake its blocks have no member after the gap (they said goodbye in it), so its turn is a
  park's: its members joined again by their addresses and the conversation replayed to them before its turn's step. No new code:
  the decoy is run_head's conversation, its wake the gap's end.
  (3) **Case SX28b (test_exams.py):** one fake member whose MT_BLOCK_PARK_RAM_S is 3 (lowered), the decoy forced; his turn 1, the
  decoy's turn 1 in pause 1 (D_GAP), then 4 s (its members' parks and his released by the member itself), his turn 2, the decoy's
  turn 2 in pause 2 from that release (its log's "PARKED: block 1 has no member after the gap" and its answer 2 done), D_DONE, his
  turn 3, then 4 s (the decoy's last park and his released by the member), his close: his three answers done; the decoy's answers 1
  and 2 done; the member's log with no "its head said goodbye (parked)" (the old D_DONE's BYE) and at least three "released after"
  lines of MT_BLOCK_PARK_RAM_S; no "DECOY" in his log but its version line; exit 0. The release of a session that did not park at
  MT_BLOCK_PARK_S is in the code and the selftest's round 774 line (its time set only at D_DONE, only for a session not parked), its
  run with a member that does not park on the night list (SX28c: named).
- **SX28's second half, round 775's mend (mt-block v2.201; specified before its code, decided under decision 246).** Round 774's
  SX28b found (1) above keeping nothing: the conversation's last-answer path (plan 06.6's EX-I4: at the conversation's last answer,
  BYE at once to every member owing nothing, decoy or not) ran on the decoy's thread after its WAITING had parked its session and
  before D_DONE's end, and told that session BYE ("owes nothing at the answer's end: BYE sent at once (EX-I4)" in its log). A
  conversation whose person stops coming never reaches that path (it waits); so at a decoy's D_DONE that BYE is not sent (its votes'
  2 s wait kept), and (1) holds as written. EX-I4 stands for every conversation that ends by a close (his, a decoy's CLOSED).
  **CO-I9 mended for the deferred loss lines:** conv_settle (CO-I5: a session lost while its conversation was parked, its exclusions
  applied when the conversation is live again) wrote its line on the thread that swaps, so the decoy's thread, swapping his
  conversation back at its D_GAP and its D_DONE, wrote his sessions' loss lines (his member ids, his steps) into the decoy's log, a leak
  since round 767 (his log had none of the decoy's). Each such line now goes to its session's own conversation's sink, whichever thread
  swaps. **Cases:** SX28b reads the decoy's own EX-I4 line (no "BYE sent at once (EX-I4)" after its last answer: a member logs nothing
  when its head says BYE to a parked session, so round 774's check of the member's log was blind) and checks that every loss line in the
  decoy's log names a member that joined in it; SX28b, SX28a, SX15e, SX15f and SX15g again.
- **A member's line for a BYE to a parked session (round 963, mt-block v2.234; open item G.36 (p)).** A member whose head says BYE
  to a session parked in RAM wrote nothing on its standard output but that session's BYTES line (its reason went to the error stream
  alone, and only as its end line), so a case could not read the member's log for it (round 774's blind check). It now writes
  `BYE session N: its head said goodbye while it was parked in RAM (decision 143; block-layer-spec 8q, round 963)` before the
  session ends, N the place it held when it parked. A BYE to a session that is not parked writes no such line (as before).
  **Cases (written, not run):** test_child_contract.py's BP1 (a session parked, then BYE: the line once; a second session, not
  parked, then BYE: none); SX28b reads the member's log for it (none wanted there: no BYE reaches a parked session).
- **Round 963's other small mends, as built (mt-block v2.234; each a line of the selftest or a case written, none run):**
  (1) the own test's words name what failed when the zeroing returns false (docs\zero-backends-design.md 8, R9, designed in round
  405): "the zeroing refused: this member's memory is of a kind the zeroing ... does not know" only when a sequence was refused;
  "a backend's wipe failed (llama's log says which; zero-backends-design 4, OWN-I3)" when a backend's wipe failed; "a fake member's
  states not zeroed (N nonzero bytes)" for a fake member; the effect unchanged (the member takes no session, OWN-I3). (2) The
  `ZERO backends` line of MT_BLOCK_ZERO_AUDIT=2 (a test switch) gave the card's figure by asking the backends named "CUDA"; it now
  gives what every backend that is not the CPU's holds (the audit of all, less the CPU's own: pure `zb_card_of`), so a Metal or a
  Vulkan card is read too; the line's shape is unchanged, and beside a llama.dll without the zero calls it counts one limited
  backend where it counted two. (3) One list of the program's test switches at the top of mt-block.cpp (77 names: every
  MT_BLOCK_TEST_* and MT_BLOCK_CHEAT), each read named a test switch in a comment; tools\mt-block\suite\lint_switches.py checks
  the list against the sources both ways (no model, no binary). (4) serve_check.cpp's stand-in takes a `continue` in READY after a
  resume whose last answer is marked stopped as its turn 1, its words counted on from its own count of that answer's text (7z,
  HS-O5: the head's way). (5) The tier's rule of round 498 is named R8 in the code and the selftest's line (tiers-fairness-spec 8
  (4b); R6 there is the receipt's rule).
- **The head's BYE marked on every session, and the cases owed of HS3.3c2 (round 777, mt-block v2.202; specified before its code,
  decided under decision 246).** Writing the case tests owed 272 asks for (a member's late answer reaching a parked session) read the
  code: round 773's rule ("after the head's BYE: no fault") tests `bye_sent`, which only EX-I4's BYE to a member owing nothing sets
  (plan 06.6: its record stands for its verdict), and such a member has no answer in flight; every other BYE the head says to a
  session that stays open (`say_bye_all`: a decoy CLOSED by a fault, a refusal or his close, and a member lost in D_FINISHING; and
  `say_bye_pk` at the process's end) marks nothing. So (a) an answer in flight at such a BYE that reaches its session while its
  conversation is parked is classed "broke the protocol" (a fault; round 770's late answer was one); (b) the member's close after
  such a BYE is classed "is gone (its connection closed)", a fault with a 10 s exclusion (round 773's SX25g: the honest member 2 of
  the closed decoy, closing on its head's own BYE); (c) "never twice" (06.6) reads `bye_sent` only, so a decoy closed in
  D_FINISHING is told BYE again at its slot's end.
  (1) **The mark.** Every T_BYE the head queues to a session (queue_ctl, the one place) marks it `bye_told`; `bye_sent` keeps its
  meaning (told at the answer's end, owing nothing: EX-I4 and its verdict, unchanged). The parked-answer rule reads `bye_told`. A
  session's close (its connection closed or broken) after the head's BYE ends it with no fault: "closed its session after the
  head's BYE" (EX-I4's own line kept when `bye_sent`). say_bye_all and say_bye_pk pass over a session told BYE already, whatever
  BYE it was. New invariant **BYE-I1: no fault is counted against a session for its close, or for an answer it computed before it
  read the head's BYE, once the head has told it BYE** (a message that breaks the protocol otherwise, a wrong tag, a broken header,
  is still the fault it was).
  (2) **MT_BLOCK_TEST_ANSWER_DELAY_MS=MS[:N[:K]] (a test switch, named; the design's 7 lists it; check_profile refuses every
  _TEST name).** A member holds each answer of its N-th joined session (counted from 1 in the order its sessions joined, a probe not
  counted; 0 or absent: every session) from that session's K-th step on (1 when absent) MS milliseconds after it is computed, then
  sends it (1 <= MS <= 600,000; N >= 0; K >= 1; anything else: one line on its error stream, the switch not used). The session's
  thread waits (its later messages, a BYE too, read after the answer goes, as MT_BLOCK_DELAY_MS's). Its line "TEST ANSWER DELAY
  session S (its join N here): its answer to its step K held MS ms". The session's order is the shortcut for "a decoy member's
  answers" while a decoy's members are his (X_host, HS3.4: named); SX41 (HS3.3e) uses it as "the decoy's answers late".
  (3) **Cases (test_exams.py; F, fake members, one pass each):**
  SX28c (tests owed 271): one fake member that does not park (MT_BLOCK_PARK_RAM_S=0: its HELLO_OK says no "park"), the head's
  MT_BLOCK_PARK_S=3, the decoy forced: his turn 1, the decoy's turn 1 in pause 1 (D_GAP), his turn 2 at once, the decoy's turn 2 in
  pause 2, D_DONE; 4 s after it his turn 3, his close. Pass: his three answers done; the decoy's answers 1 and 2 done in pauses 1
  and 2; its D_DONE line "no session told BYE: 0 parked ..., 1 not parked released at MT_BLOCK_PARK_S (3 s)"; its log's "released:
  its conversation left (a decoy's planned end; MT_BLOCK_PARK_S" seen 2-6 s after the case saw D_DONE; no EX-I4 BYE after its
  answer 2; nothing of it in his lines; exit 0.
  SX25h (tests owed 277): SX25f's run (two blocks, D_FINISHING at block 1) with MT_BLOCK_TEST_SLOT_MISMATCH=1: the record's end
  "CLOSED: slot mismatch: step K's front rows at P ..." with K and P its D_FINISHING's step and place, no "the same as sent"; his
  events equal to SX25f's plain run's (FIN-I3: nothing of the mismatched step reaches him); nothing of it in his lines; exit 0.
  SX25i (tests owed 272): SX25g's run (one block of two members, one killed in D_FINISHING) with the other member's answers of its
  join 2 (the decoy's session) from its step 3 held 12 s (MT_BLOCK_TEST_ANSWER_DELAY_MS=12000:2:3): the decoy CLOSED "a member lost
  in D_FINISHING"; that member's step-3 answer reaches its session after the decoy's end, with its conversation parked
  and no window open: "sent an answer after the head's BYE to its parked conversation ... no fault" for that member, no "broke the
  protocol" and no "is gone (its connection closed)" in the decoy's log (BYE-I1); his ends done, stopped, done, done with words;
  nothing of it in his lines; exit 0. The case waits for that line (at most 40 s) before his close.
  Beside them SX25f, SX25g, SX25e, SX28b and SX15e (the BYE's paths, D_FINISHING, D_DONE, a decoy's run), and the selftest's round
  777 line (bye_close_rule; the parked-answer rule with the mark; the switch's parse and its rule).
- **HS3.3c3, its parts, and HS3.3c3a (round 778; specified before its code, decided under decision 246).** HS3.3c3 as 8q (7)
  wrote it (a yes's pending entry taken in a pause, the plan from the figures, the soonest-start rule, the turn-fit rule, the gate's
  local inputs, a close at every state) is two pieces of different kinds: the gate is read at the edges the forced decoy already has,
  while the life from the draw replaces the forced decoy's fixed plan and needs the figures kept. So:
  | Part | What it builds | Its cases |
  |---|---|---|
  | HS3.3c3a | the gate's local inputs (design 3.4 (1), (3), (4), (5)) read at every edge of a decoy built so far (its start at his pause, its wake, each step between, JOINING's wait, its WAITING before its next turn); a closed gate at each of those states (3.3's "the gate closing" edges); his op and his close in JOINING | SX44a-SX44e (the design's SX10b), SX18a (SX18's first case), SX22a (SX22's mid-JOINING) |
  | HS3.3c3b | the decoy's life from the draw: a yes's pending entry (8n's files) taken in a pause of a head-serve of its model (carried across processes, 7 days, at most 8); its plan drawn from the figures (8o: turns, lengths by the first prompt's 1 / r rule, most words, gaps, planned stops per tenth, language and project); the soonest-start rule among the pending (3.2); the turn-fit rule (3.6) before a turn and a continue; the figures recorded (his pauses with their endings, his turns, his answers' words and stops) and written at the process's end; JOINING's end back to PENDING with a new start (a new object) at a later pause; MT_BLOCK_TEST_DECOY kept as the forced plan | SX32, SX23's first half (carried, the oldest dropped), SX17's P half run in head-serve, SX22's mid-STARTING |
  Each its own spec round before its code. The node's `meter` line and `unsend ?` (3.4 (3)'s node half and (7)) stay HS3.3d's, with the
  node's other control-port reads (`uplink_net_kbit`, `unsend`): one reader of the node's control port in head-serve, not two
  (decided: 8q's table already gives HS3.3d the node's `meter` in the gate). (2) of 3.4 (the draw complete) and (6) (members by class
  vectors, off X_host) are c3b's and HS3.4's: the forced decoy has no draw and its members are his (named, as before).
  **SX12 (tests owed 276), decided:** it is written with HS3.3e, not before: hs-o3-design 3's risk table (its row 7, "an abandoned
  prompt leaves the decoy's tail behind") names "a turn after a cut in SX12" as D_CATCHUP's own check, and SX12's frame R needs real
  members of the mini 35B on the CPU (about 4 GB mapped and the head), which the night list holds.
- **HS3.3c3a as built (specified in round 778 before its code).**
  (1) **The gate, one read (`dk_gate`), "" when it holds, else the first reason closed,** in 3.4's order:
  (a) 3.4 (1): his conversation in WAITING (its last end with no code: not lost by HP-I2), no op of his queued (his Serve's
  `turn_waiting`), not closing. (b) 3.4 (3), the offer: MT_BLOCK_OFFER (its path; unset or no file: the offer holds nothing back,
  named: an engine without the offer file, the lab) read when its size or time changed and at most every 2 s, by member-offer-spec
  12's form (at most 4 KB, `v` 1, a `seq`); a file that does not read keeps the last good offer (member-offer-spec 14's rule), none
  read yet: holding. Closed when `stop_why` (an array of strings) lists `battery`, `temperature`, `full_screen` or `meter`, or a
  word not among the eight (`pause`, `battery`, `temperature`, `meter`, `schedule`, `idle`, `window`, `full_screen`), or when
  `stop_now` is true and `stop_why` is absent or not an array of strings (an older program); `stop_now` with `pause`, `idle`,
  `window` or `schedule` only holds. (c) 3.4 (4), free memory: the free RAM (MT_BLOCK_TEST_GATE_FREE_MB, NEW, a test switch the gate
  alone reads in its place: (7) (a)) at least 3,072 MB (decision 222) plus what the edge still has to take: at a start or a wake, the size of his HPARK
  copy about to be made (his contexts' sequence state sizes, llama_state_seq_get_size, summed); between steps, nothing more (the
  copies are held; HS3.3e's kept rows add theirs). (d) 3.4 (5): at least 20 s left before the engine's close of a waiting head
  (program-spec AS-E2: 600 s since his last answer's end; MT_BLOCK_TEST_TIME_S=N, a test switch, named, takes N s for it).
  (2) **Where it is read, and what a closed gate does there** (3.3's edges; 3.4's last line "a gate that closes during a decoy
  parks it"):
  - his pause, once the forced decoy is made (at his first pause whatever the gate reads: (7) (b)), before it is started or woken
  (dk_pause): closed, nothing done ("not run in his pause <p>: the gate: <why>" in the decoy's log);
  his state untouched (no HPARK out); a decoy parked between its turns stays parked, its plan kept.
  - JOINING (its members' greetings, at most 10 s): read each 50 ms beside his op and his close; either: BYE to every session it
  joined (no row was sent: no stall, 3.3), the forced decoy CLOSED "JOINING ended: <his op | his close | the gate: why>" (named: c3b's
  decoy goes back to PENDING with a new object instead; the forced one has one fixed plan, run once), its thread yields at once.
  - between its steps (D_STREAMING; the read every step, the offer file at most every 2 s): closed, the answer ends there "stopped"
  as a stop between steps (T_ENDC, T_PARK with the step loop's upto) and it yields D_PARKED, as at his op (HS3.3c1 (5)); a step in
  flight is finished on the decoy's thread first (decided: D_FINISHING is for his op, a person waiting; the gate has nobody waiting,
  and one step's local work ends at most one step later; named);
  - its WAITING before its next turn (D_GAP or D_PARKED, yielded): the next pause's read at dk_pause, as above;
  - D_PROMPT: read only between its steps; its prompt step and a turn's step are waited for as before (their abandon is HS3.3e's:
  named).
  (3) **The lines** go to the decoy's log only (CO-I9; SX-I14: nothing of it in his log or error stream): "the gate closed: <why>
  (design 3.4 (<n>))" when the reason changes (one line a change, not one a read), "the gate holds again" when it opens; an unknown
  stop_why word named once a process.
  (4) **Failure cases:** the offer file unreadable, too long or malformed: the last good offer kept (none: holding), said once; a
  stop_why that is not an array of strings with stop_now false: holding (it lists nothing that holds now), said once; the free
  memory unreadable: closed ("the free memory unread"); the clock of his last end unknown (no answer ended yet): no pause yet, no
  decoy (the gate is read only at a pause); MT_BLOCK_TEST_TIME_S not a number from 21 to 86,400: 600 (said once in the decoy's log).
  (5) **Invariants:** GATE-I1 no decoy edge that computes or sends (a start, a wake, a join, a step) is taken while the gate is
  closed as last read, the offer read at most 2 s before; GATE-I2 the gate never makes him wait: its read is a stat, at most a 4 KB
  file and a memory figure, never a member's answer, and it holds no lock across a read of the file.
  (6) **Cases (test_exams.py, F, one pass each):** SX44a the offer file with stop_now true and stop_why ["idle","window","pause",
  "schedule"]: the decoy runs as SX28a's (its answers 1 and 2 done in pauses 1 and 2, D_DONE); SX44b stop_why ["battery"]: not run
  in his pauses ("the gate closed: the offer: battery"), his three answers done, no decoy session at his member, exit 0; SX44c
  stop_now true with no stop_why: not run ("the offer stops all, with no stop_why"); SX44d stop_why ["sleepy"]: not run, the word
  named once; SX44e the offer written with stop_why ["temperature"] once the decoy's answer 1 has 4 steps (its STEPTIME 4 line),
  then cleared at his second pause: its answer 1 "stopped" in pause 1 (D_PARKED), a continue in pause 2 with the gate open again, its
  record's answers "1: stopped" then "1: done" or "stopped" with words at most 24 in all, his three answers done, exit 0; SX18a
  MT_BLOCK_TEST_GATE_FREE_MB=2000: not run ("the free memory"), his answers done; SX22a a member whose greeting waits 3 s
  (MT_BLOCK_TEST_HELLO_DELAY_MS, NEW, a member's test switch: its HELLO_OK held N ms, named) and his turn 2 sent once the decoy's
  log says JOINING: the decoy CLOSED "JOINING ended: his op", BYE to its joined sessions, his answer 2 done, exit 0.
  (7) **HS3.3c3a amended before its code (round 779, decided under decision 246).** (a) The gate's free memory reads NEW
  MT_BLOCK_TEST_GATE_FREE_MB (a test switch the gate alone reads), not MT_BLOCK_TEST_FREE_MB: the head's start check (7z) reads that
  one, and a figure under the gate's 3,072 MB refuses his own start before any pause (round 675's MT_BLOCK_TEST_RAISE_FREE_MB, a switch
  for one reader, the precedent). (b) The forced decoy is made at his first pause whatever the gate reads (its plan, its log, its
  record's place; its make reads no member and sends nothing, so GATE-I1 holds): a decoy never made would leave nothing to read, so a
  gate closed at every pause leaves its lines and, at his close, its record with "end: PENDING: not started (the gate: <why>)" (its
  last reason not run; "no pause of his ran it" when none was the gate's). (c) JOINING's end: its sessions still CONNECTING are dropped
  with no fault ("JOINING ended before its connection"), the others told BYE (the BYE passes over a session not connected): no session
  of a closed decoy is left live. JOINING's start says "JOINING: <n> sessions asked" in the decoy's log. (d) The offer file: its size
  and time read at every read of the gate, its bytes when either changed or 2 s passed since the last read of them (GATE-I1's 2 s); a
  file gone is no file (holding). (e) One line a change of the reason: the reason is the same across reads ("the free memory", not its
  figure); the line "the gate closed: <why> (design 3.4 (<n>))" gives the figures (the free memory, the copy). A word of stop_why not
  among the eight is named once a process in a line of its own ("a word not among the eight: <w>", printable ASCII, at most 40
  bytes), the reason "the offer: a stop_why word not known". (f) NEW case SX44f: MT_BLOCK_TEST_TIME_S=22 (the engine's close of a
  waiting head taken as 22 s): the gate closes about 2 s after his answer's end: the decoy's line "the gate closed: the engine's close
  of a waiting head near", and its answer 1 "stopped" or its record's end "CLOSED: JOINING ended: the gate: ..."; his three answers
  done, exit 0. (g) MT_BLOCK_TEST_HELLO_DELAY_MS=MS[:N]: MS ms (1 to 600,000) before the HELLO_OK of the member's N-th joined session
  (N 0 or absent: every session), read by MT_BLOCK_TEST_ANSWER_DELAY_MS's parse with no third field (malformed: one stderr line, not
  used); SX22a sets 3000:2 (its second session, the decoy's). A gate closed between steps sets the stop's clock (t_stop) as his op's
  does, so the stop's line gives its time.
- **HS3.3c3b's parts, and HS3.3c3b1 (round 780; specified before its code, decided under decision 246).** HS3.3c3b holds two
  pieces of different kinds: what the head counts of his use (each of his turns, answers and pauses, with no decoy at all) and the
  decoy's life drawn from those counts. The counts come first: a plan drawn from figures nobody wrote is the prior's alone. So:
  | Part | What it builds | Its cases |
  |---|---|---|
  | HS3.3c3b1 | his figures (8o) counted in head-serve: the file (MT_BLOCK_EXAM_FIGURES) read before `ready` and written at the process's end; his first prompt's and later turns' positions, his answers' words, his stops per tenth, his continues, his pauses with their endings, his turns a process, the resume and system shares | SX45a-SX45d |
  | HS3.3c3b2 | the decoy's life from the draw: a yes's pending entry (8n's files) taken in a pause of a head-serve of its model; its plan drawn from the figures (8o: turns, lengths by the first prompt's 1 / r rule, most words, gaps, planned stops per tenth, language by the trigram identifier with the seed's profiles, project and opening); the soonest start among the pending (3.2); the turn fit and the stall fit (3.6) before a turn and a continue; the decoys' own figures (`x gaps`, `x cut`); JOINING's end back to PENDING with a new object; MT_BLOCK_TEST_DECOY kept as the forced plan | SX32, SX23's first half, SX17's P half, SX22's mid-STARTING |
  Named for later pieces: the languages' counts (`l`) need the seed's profiles, which c3b2 loads for the plan: c3b2's; the keyed
  tags (`t`) need the open's `tagkey`: HS3.6's mt-block half; "processes a conversation" (`h procs`) needs the count of a resumed
  conversation's earlier processes, which its records do not carry: counted 1 for an open without `resume` and not counted for a
  resumed one until the records carry it (c3b2's, with the decoy's own resume); the chain-class vectors: HS3.4's; `x stall`: HS3.3d's.
- **HS3.3c3b1 as built (specified in round 780 before its code).**
  (1) **The file.** MT_BLOCK_EXAM_FIGURES (its path; unset: nothing counted, read or written, no line). Read once before `ready` by
  8o's read_figures: missing, the prior alone (no line); over 1 MB or a first line not `DNFIG1`: not read, the prior alone, one line
  "FIGURES: <path> not read (<why>): moved to <path>.bad; the prior alone (block-layer-spec 8q, HS3.3c3b1)" and the file moved to
  `<path>.bad` (one kept: an older .bad moved over), so the end's write never loses a damaged file unseen; read with dropped lines:
  one line "FIGURES: <n> lines dropped as unreadable". Written once at the process's end (after his last answer's end and his
  close; at the head's own exit on a failure too, when it was read or counted anything): 8o's write_figures, as a temporary file
  `<path>.tmp` moved over `<path>` (owner-only rights where the system has them: as 8n's files), lines of kinds this version does not
  use written back as read. A write that fails: one line "FIGURES: not written (<why>)"; the old file stays.
  (2) **What is counted, and when** (his conversation only: a decoy's thread counts nothing, CO-I9's sink rule for the counts):
  - at the open: `s resume` (hit when the open has `resume`), `s system` (hit when it has a system text, a resumed open too);
  - his first turn of the process: `h first` its prompt's positions (np: the system text and a resume's replay counted, 3.6);
    each later turn: `h later` its new positions (the turn's prompt part with its template, np less the place it starts at);
  - each of his answers' last end (an end "done", or an end "stopped" whose next op is not a continue; a continue's end is the same
    answer's end again): `h words` its words; the ten `s stop<t>` one sample each, a hit at t = min(9, floor(10 words / max_words))
    when it ended "stopped" by his stop, none when done (an answer ended by max_words is "done"); an end "failed" counts nothing;
  - each "stopped" end's next op: `s cont` (a hit when it is a continue, else a miss);
  - each pause (from an answer's end to his next op, a stop excepted, which comes only while an answer streams): `r` its length's
    bin and its ending: `op` (a turn or a continue), `close600` (his close or the input's end at or after the engine's close of a
    waiting head less 5 s: program-spec AS-E2's 600 s, MT_BLOCK_TEST_TIME_S's N in a test, named: the head reads the engine's close
    by its time) or `close` (any other close);
  - at the process's end: `h turns` his turns in it (each turn op that started an answer).
  (3) **Failure cases:** the file unreadable at the start: as missing, its error named once; a path whose folder is missing: not
  read, and the write fails with its line; his process ended by a failure before `ready`: nothing written (nothing counted); a
  head that fails mid-answer: written with what was counted (the failed answer not counted); two processes ending at once on one
  file: the later rename wins whole (each write is a whole file: no mixed lines; the engine runs one head-serve at a time, AS-E2).
  (4) **Invariants:** **FIG-I10** the file never holds a text, a token, a word or an address of his (counts only, 8o's FIG-I1 kept
  by the code that counts); **FIG-I11** a decoy's turns, answers and pauses never reach his figures (counted on his thread, from his
  Serve only); **FIG-I12** the counts never change what he gets: the events on the channel are the same with and without
  MT_BLOCK_EXAM_FIGURES (SX-I14), the file's read and write outside every answer (before `ready`, after his last end).
  (5) **Cases (test_exams.py, F, one pass each):** SX45a three turns as sx25fg_run's (T1; T2 stopped at its first words, then a
  continue of 4; T3) with MT_BLOCK_EXAM_FIGURES new: the file `DNFIG1`; `h first` total 1, `h later` total 2, `h words` total 3,
  `h turns` total 1 in bin 3, `s cont` 1 hit of 1, each `s stop<t>` total 3 with 0 hits, `s resume` and `s system` 0 of 1, `r op`
  weight 3, `r close` 1, `r close600` 0; none of T1's, T2's or T3's words in it; his events equal to the run's without the file;
  then a second process on the same file: every total grown, `h first` about 1.99 (8o's decay); SX45b a file with a line that does
  not parse and an unknown kind's line: "1 lines dropped", the unknown line written back, the rest counted on; SX45c a file whose
  first line is not DNFIG1: "not read", moved to .bad, a new DNFIG1 file written; SX45d MT_BLOCK_TEST_TIME_S=22 and his close
  after 18 s of waiting: `r close600` 1, `r close` 0.
- **HS3.6's mt-block half, and its tag key (round 783; specified before its code, decided under decision 246).** The half (design
  11.4: mt-block reads `tagkey`, `more_mb` and `stop_why`) is three parts of different times: `stop_why` was built in HS3.3c3a (the
  gate's offer read); `card`'s `more_mb` is the most the process may grow above ram_mb for the decoys' kept rows and copies (8.2), a
  figure that exists only with HS3.3e's kept rows and D_CATCHUP: built with HS3.3e (named; until then the `card` event is today's, and
  the engine's guard counts ram_mb alone: no decoy keeps rows yet); `tagkey` now, since his figures (HS3.3c3b1) are counted and its
  tags are their `t` lines. Decided out of 11.3's order (before HS3.3c3b2): the tags complete c3b1's counts on its frame and cases,
  and c3b2 needs a long spec round of its own (named).
  (1) **The read.** The open's `tagkey` (7z) by open_check: 64 lower-case hex, kept as its 32 bytes in the open in RAM; null or
  absent: none; anything else: refused `bad_field` `tagkey` (HS-I11: nothing changes). Never in a line, an event, the error stream
  or a file (HS-I8; SX38's check), wiped (zeroed) at run_head's end.
  (2) **What is tagged, and when** (8o's keyed tags, `Tags::see`, the unix day of the head's clock): at his first turn of a process
  whose open has no `resume` (a new conversation: a resumed one was tagged in its first process), with the figures kept and a key:
  kind `sys` over the open's system text when it has one, kind `open` over his first turn's text as the engine sent it. With no key
  (null or absent) and the figures kept: no tag made, the file's `t` lines kept as read, one line on the error stream "FIGURES: the
  open has no tagkey: no tags made (the repeat shares from the release's prior) (block-layer-spec 7z)" (no word of the exams'
  names in it: SX15's check). Without the figures: nothing, no line.
  (3) **Failure cases:** a key and no figures file: the key read and wiped, nothing tagged; a tag over a text of no bytes (an empty
  system text is none): none made; a 65th tag of a kind: 8o's rule (the least count, the oldest among equals, replaced).
  (4) **Invariants:** HS-I8 as 7z states it (the key in RAM only, for the process); **FIG-I13** a tag is made only over the open's
  own texts (its system text, his first turn) and only with the key: no other text of his is tagged, and none of a decoy.
  (5) **Cases (test_exams.py, F, one pass each):** SX38a an open with a tagkey and the figures kept, T1 only: the file's `t open`
  line (16 hex, count 1, today's day), no `t sys` line; the key's hex in none of his log, his error stream, his events or the
  file; a second process with the same key and T1: the same tag, its count about 1.99; a third with another key: a new tag beside
  it; SX38b `tagkey` "ABC": refused `bad_field` `tagkey`, and null accepted; SX38c no tagkey with the figures kept: the line once
  on the error stream, no `t` line in the file.
- **HS3.3c3b2's parts, and HS3.3c3b2a (round 785; specified before its code, decided under decision 246).** c3b2 (8q's table: the
  decoy's life from the draw) reads two kinds of input: his figures (c3b1, built) and the network's measures (his uplink's rate, the
  decoy members' greeting round trips and prompt rates, his downlink: HS3.3d's meter and the I/O thread's counts). The turn fit and
  the stall fit (design 3.6) read both. So:
  | Part | What it builds | Its cases |
  |---|---|---|
  | HS3.3c3b2a | the decoy's life from the draw on his figures: the pending entries of its model taken at his pauses; each one's plan drawn; the fits with the local estimate (below); the soonest start; the plan run; JOINING's end back to PENDING with a new object; the pending entry's end; the decoys' own figures `x cut` and `x gaps`; his turns' languages `l`; `h procs` of a resumed conversation by the records' `p` | SX46a-SX46f |
  | HS3.3c3b2b | the network fits, with HS3.3d: the local estimate's network part replaced by the node's `uplink_net_kbit`, the decoy members' measured greeting round trips and prompt rates (times 1.5) and his downlink; the stall fit's waits counted by cell; `x join` (the 1 / r table by cell) and `x stall` | SX17's P half on head-serve's plans, SX32 |
  Named for later pieces: **the decoys' projects and openings** (8o's registry, design 3.6) wait for the marks they must obey (a stall
  and a cut prompt: HS3.3e; a second reading and a FAIL: HS3.5; a decoy closed for the host: HS3.4): a project used before its marks
  exist could not be retired at one (FIG-I3 unenforceable), so c3b2a's decoys carry none (named: until then a decoy has no system
  text and a fresh opening; INV-13's gate holds every release); **several decoys alive at once in a process, and a decoy's resume by
  its record** (RESUME_PENDING; a planned process break) are HS3.4's (its X_decoy, its "carry and resume"); **STARTING's head-part
  pieces** are HS3.3e's with D_CATCHUP (the prompt's head part is computed in D_PROMPT's step, as the forced decoy's).
- **HS3.3c3b2a as built (specified in round 785 before its code).**
  (1) **When it runs.** In head-serve with MT_BLOCK_EVIDENCE_DIR (its draws' folder, 8n), MT_BLOCK_EXAM_SEED_FILE (a seed that loads:
  the turns' words), MT_BLOCK_EXAM_FIGURES (his pause records: no fit holds without them), the writer off, at D 1, no ring, and every
  block given members (the decoy's members are his given ones until HS3.4's chooser: named, as the forced decoy's). The draw's share
  is not needed (decided: a decoy is owed by its draw's "yes"; the share decides only whether a new draw is made). MT_BLOCK_TEST_DECOY=1
  keeps the forced plan (HS3.3c1 (7)) unchanged and no decoy from the draw runs beside it. With the figures kept but another input
  missing: no decoy from the draw in this process, one line in his log (the head's own file, never the channel: SX-I14) "EXAM DECOY:
  none from the draw in this process: <why> (block-layer-spec 8q, HS3.3c3b2a)".
  (2) **The pending entries (8n's files).** At his pause (his WAITING, his state untouched), while no decoy is alive in this process,
  the head lists `<evidence>/draws/pending/` (on a pause's first look and then at most every 2 s; at most 8 files of 78 bytes; no lock
  held: GATE-I2's kind): each file that parses as DNXP1, of its model (its `model` equal to this process's, block 1's identity as the
  draw's record names it, 8p), whose life is not over (its drawn at plus 7 days after the wall clock's now), and not ended in this
  process, is a candidate. A file that does not parse is left as it is (counted). An entry of another model is not touched (carried
  for a process of that model). The model unknown (no member joined yet): no candidate.
  (3) **The plan (design 3.2 and 3.6; mtfig::draw_plan, pure),** drawn for a candidate the first time it is looked at in the process,
  from his figures (the counts with the release's prior, 8o) and the head's random (the system's; MT_BLOCK_EXAM_SEED, the test switch
  the forced decoy reads, its seed), and kept in RAM for the process (a candidate carried into another process is drawn again there:
  nothing of it was sent):
  - its processes P: `h procs` read as a survival (11): S(1) = 1, S(p) = c[p] / (c[1] + 50) for p from 2 (the prior 50 at index 1),
    made non-increasing, P(P = p) = S(p) - S(p + 1);
  - its turns in this process n: a bin of `h turns` (1-63; bin 0 left out);
  - its language: decoy_shape_lang over his `l` counts (the seed's weights when he has none, or more than half "none: not in the seed":
    3.9 (13));
  - its first turn's positions: a band of `h first` drawn by draw_first_band with r = 1 in every band (named: `x join`'s 1 / r is
    c3b2b's, by cell), uniform in the band, at least 1; each later turn's: a band of `h later` the same way;
  - each answer's most words: a band of `h words` (16 words), uniform in it, from 2 to 2,048;
  - each answer's planned stop (8o's stops per tenth): p_t = plan_stop(his `s stop<t>` share, the decoys' `x cut` share at t, 0 with
    none counted); with chance min(1, the sum of the p_t) a tenth t drawn by the p_t (at most one an answer); its word w uniform among
    1 <= w < most words with tenth(w, most words) = t (tenth as c3b1's stop_tenth; none such: no stop); then a continue of the rest
    with chance his `s cont` share;
  - each gap before a later turn: a 5 s bin of his `op` pause records with the release's LT prior of weight 50 (P(bin b) = 1 / b - 1 /
    (b + 1) for b from 1 to 119, 1 / 120 the last, none in bin 0: 3.6c's law with its 5 s minimum), uniform in it, less the median of
    `x gaps` (the last 50 realized excesses), never below 0.
  The turns' texts are made with the plan: decoy_turn_shaped (decoy-shape.h) to the turn's target in the model's tokens, measured by
  the head's prompt reader (a first turn by its whole prompt, a later turn by its turn's template), 8o's seed's reach and floor named.
  The plan is cut to the context: the turns kept while the first prompt's positions, each answer's most words and each later turn's
  positions sum to at most ctx less 16, the first turn alone cut to half the context (named).
  (4) **The local estimate (named: c3b2b replaces its network part).** From his own conversation's measures in this process: t_step the
  median of his live steps' ms (the step loop's `ct_steps`, his object's), t_first the median of his first steps' ms (`ct_first`),
  pos_med the median positions of his turns (his first prompt's np, then each later turn's), w_step his words a step (his answers' words
  over his steps, at least 1). A turn of `pos` positions and `w` most words: D = t_first x pos / pos_med + w / w_step x t_step; a
  continue of `w` words: D = w / w_step x t_step; the stall fit's part: d = 1.5 x t_first x pos / pos_med, plus the joins' 0.3 s + 0.1 s
  a block (3.6c's stated figure) for a first turn (a later turn's sessions are parked: no join). The reason: his chain stands for the
  decoy's (c3b2a's decoy uses his members), and his uplink and downlink are inside these measures. No measure yet (no step of his
  resolved): no part starts (counted "no measure").
  (5) **The soonest start (design 3.2).** At his pause, e its elapsed seconds since his answer's end: the live decoy's next part, or,
  when none is alive, each candidate's first part; for each, its earliest second s, an integer second of the pause from e up to
  lim - 20 (gate 5: lim the engine's close of a waiting head, 600 s or MT_BLOCK_TEST_TIME_S), for a later turn also from its gap's
  end, at which 8o's turn fit holds for its D at T = turn_threshold(the decoys' cut share, his stop share; both over all tenths). The
  part of least s runs, the oldest drawn at among equal candidates; none: nothing in this pause (counted "no part fits"). The head waits
  on his thread (his state untouched, nothing sent) until s, his op or his close (either ends the pause's decoy work at once); then
  the gate (HS3.3c3a); then for a turn (a prompt's first send follows) 8o's stall fit for its d at the second then: not holding, read
  again each second (counted "waits for the stall fit") until it holds, his op, his close or lim - 20; holding: the start (a first
  turn: a new decoy, STARTING and JOINING as the forced decoy's) or the wake (a later turn, a continue). A continue needs the turn fit
  alone (design 3.6). The waits also end at his answer's end plus MT_BLOCK_PARK_S while one of his sessions is not parked in its
  member's RAM (so 23.6's release is never late); after that release the pause's decoy work goes on (5) again. The gate closed at
  a part's second: no part in this pause (its line in the live decoy's log when one is alive; none before a decoy exists). His
  next op's wait in a pause where a decoy from the draw may run (23.6's MT_BLOCK_PARK_S) is counted from the pause's start, not
  from the decoy's last yield (round 786: the forced decoy's as before, its cases unchanged).
  (6) **The plan run.** Its turn k with its text and most words; its planned stop: the step loop's stop between steps once its words
  reach w (his stop's path: T_ENDC, T_PARK with the step loop's upto; its end "stopped"), then its continue (the rest of its most
  words) as its next part when the plan drew one, else its next turn after its gap. A stop the plan did not draw (his op, the gate,
  D_FINISHING's slot: a cut) is followed by a continue of the rest with chance his `s cont` share, drawn at the cut. After each part
  the decoy yields (its HPARK out, its object out, the baton his), his HPARK back, then (5) again in the same pause: one long pause may
  run several parts of it, each with its own HPARK of his (the forced decoy keeps one op a pause: its cases unchanged). Its turns of
  this process done: P = 1, D_DONE (8q's SX28 second half: a left conversation's end); P > 1, CLOSED "a planned process break (its
  plan: P processes; its resume by its record is HS3.4's)" with its BYEs. His close while it is alive: CLOSED (his close).
  (7) **JOINING's end back to PENDING (design 3.3 and 3.7).** His op, his close or the gate closing in JOINING, or a block with no
  member FOLLOWING within its 10 s: its connecting sessions dropped, the others told BYE (HS3.3c3a (7) (c)), its contexts cleared, its
  object back, its record "end: PENDING: JOINING ended: <why>"; its candidate PENDING again with its plan, carried; a later pause starts
  it as a new decoy (a new object, a new conversation number, a new decoy folder); counted "JOINING ended". No row was sent: nothing
  is marked. **Later** is counted from the pause the ended decoy started in (its JOINING's; the decoy keeps it from its start), never
  from the pause of its retire (round 831): its candidate skips only the rest of that pause (the gate's or a block's JOINING end
  inside it), and the next pause may start it, also when the ended decoy is retired at that pause's start (his op ends JOINING
  between two pauses; the ended decoy is retired when his next pause begins). v2.206 counted from the retire, so the pause after
  his op skipped the candidate: round 786's SX46d, no second decoy; mended in v2.207.
  (8) **The pending entry's end.** A decoy whose JOINING was done (its prompt sent) is no more PENDING: its entry is moved from
  pending/ into its decoy folder as `pending.dnxp1` when the decoy ends (D_DONE or CLOSED), so 8n's bound of 8 counts the decoys still
  owed and HS3.4's resume finds its draw beside its record; a move that fails: one line in its log, the entry left (it may start again
  in a later process: named, counted). A JOINING end leaves it in pending/.
  (9) **The decoys' own figures (8o's `x` lines),** counted on the decoy's thread while it holds the baton (one thread runs head code
  at a time: CO-I7): `x cut <t> <hits> <total>` (t 0-9; NEW in the file's reader, an older head keeps the lines as read): at each
  decoy answer's last end (done; or stopped with no continue after it, read at its next part or at the decoy's end) one sample each
  tenth, a hit at t = tenth(words, most words) when that end is a cut (decided: every stop the plan did not draw, since a member sees
  his op's, the gate's and a slot's stops alike; the design's "stopped by his ops" read so); `x gaps`: at each later turn's wake its
  gap's realized excess over the gap the plan drew (ms, at least 0), the last 50 kept. The forced decoy counts none.
  (10) **His turns' languages (`l`; c3b1's named leftover).** With his figures kept and the seed loaded: each of his turns (his first
  and every later one) given to mtfig::identify over the seed's profiles (8o, made at head-serve's start from the seed) at D_MAX 0.6817
  (SX39's on the lab's seed, round 614: named, the release's set by SX39 on its seed), its id counted (`l <id>`, `l none-seed`, `l
  none-short`), every language count decayed by 8o's 200-sample rule (FIG-I4). No trigram or text of his kept (FIG-I10).
  (11) **`h procs` of a resumed conversation (c3b1's named leftover).** Each record carries `p` (7z (2a)): this process's index, 1 for an
  open without `resume`, else 1 + the largest `p` among the resume's records when one carries it; else unknown (an older head's
  records or none): no `p` written and nothing counted. `h procs` counts each process at its index (decided: a histogram of indices,
  read as the conversations' survival in (3); an index-1 sample is all that round 782's heads wrote, so their files read the same).
  (12) **The lines.** The decoy's own log (CO-I9; nothing of it in his log, his error stream or the channel: SX-I14): its plan
  ("PENDING: drawn from its entry <16 hex> (drawn at <unix ms>, <carried | of this process>): P processes, n turns here, language
  <id>; turn k: <target> positions (<made>), at most <mw> words[, a stop at word <w> (tenth <t>)[ then a continue]][, after a gap of
  <ms> ms]"), each start or wake "<STARTING | woken> in his pause <p> at second <s> (the turn fit: D <D> s at T <T>; the stall fit: d
  <d> s, n <n>, its bound <ub>)", a JOINING end, its end. His log: (1)'s line once, and at the process's end one line of the counts
  "EXAM DECOY: <c> candidates of its model, <s> started, <j> JOINING ended, <f> pauses where no part fitted, <w> waits for the stall
  fit, <m> without a measure, <b> files not a pending entry, <r> candidates dropped (block-layer-spec 8q, HS3.3c3b2a)" when a
  candidate or a bad file was seen (round 786: <r> counts (13)'s refused texts and failed starts, and a decoy that ended before
  its prompt went otherwise than by (7)'s causes; <f> and <m> once a pause). The decoy's log at each stop of its answer: "its
  answer <k> stopped at <w> of at most <mw> words (tenth <t>): <its planned stop | a cut (his op, the gate or a slot)>; <its
  continue of <n> words next | no continue>"; its plan line ends " (its plan cut to the context)" when (3)'s cut changed it, and
  "; its conversation <co>"; at its end "<its pending entry moved to <path> | its pending entry left in pending/: PENDING again
  with its plan | its candidate dropped for this process, its pending entry left>; RECORDED <its record>". Its record (the
  decoy folder's record.txt): its plan (processes, turns, language), each turn's positions, most words and text, each answer's
  end, its sessions and its end.
  (13) **Failure cases.** The pending folder missing or unreadable: no candidate (no line: nothing drawn yet). An entry gone between its
  list and its start (pruned; moved): not started; listed again later. A turn's text the prompt reader refuses: that candidate
  dropped for the process (carried), counted. Fewer than 52 records alive from the part's second: the stall fit never holds (FIG-I2),
  nothing sent. The seed or the figures failing to load at the first pause: (1)'s line. A decoy whose start fails before JOINING (no
  random, no folder): CLOSED, its candidate dropped for the process (carried). His op or his close while the head waits for s: the
  wait ends, nothing done.
  (14) **Invariants.** **DK-I1** a drawn decoy starts or wakes only at a second when the turn fit held for its part's D, and before a
  turn's first send the stall fit for its d (FIG-I2), the gate open as last read (GATE-I1); **DK-I2** at most one decoy alive in a
  process (until HS3.4), each pending entry the plan of at most one decoy at a time; **DK-I3** a JOINING end leaves its entry in
  pending/ and sent no row; an entry leaves pending/ only once its decoy's prompt went (moved, never removed by the head before its 7
  days); **DK-I4** no `h`, `s`, `r` or `l` line counts a decoy's turn, answer or pause (FIG-I11): the `x` lines alone carry a
  decoy's figures; **DK-I5** his events are those of the same run without the decoy (SX-I14; his texts byte for byte, HS-I7).
  (15) **Cases (test_exams.py, F, one pass each; fake members, the mini's head on the CPU).** FIGS, a figures file the case writes
  (DNFIG1: `h turns` 1,000 in bin 2, `h first` 1,000 in bin 1, `h later` 1,000 in bin 0, `h words` 1,000 in bin 1, every `s stop<t>`
  0 of 1,000, `s cont` 0 of 1,000, `r op` 1,000 in bin 0, `r close600` 100 in bin 120: two turns of 32-63 and 1-31 positions, 17-32
  words each, no planned stop, gaps under 5 s, every part fitting from the pause's second 5); the pending entry made by a first
  process's draw (SX6a's frame: one stranger member, the share 999:999:50:5000:4000, answer 1's draw "a decoy follows"); then a second
  process of the model on that evidence folder and FIGS, with no share (no new draw), MT_BLOCK_EXAM_SEED_FILE set:
  - SX46a (SX23's first half: carried, started in the new process's first open pause): in his pause 1 a decoy drawn from the entry
    ("drawn from its entry <its 16 hex>", carried), STARTING at second 5 or later, its two answers done in pause 1, D_DONE; the entry
    moved into its folder (pending/ empty; its pending.dnxp1 the entry's 78 bytes); `x gaps` one value; each `x cut` 0 of 2; no
    `h`, `s`, `r` or `l` sample of it (his turns' counts as the plain run's: DK-I4); his events EQUAL to the same second process's
    without the entry (DK-I5); exit 0;
  - SX46b (the soonest start; another model's entry): beside the entry, a copy with another 16 hex and drawn at one hour earlier,
    one with another model, and a 78-byte file not DNXP1: the first decoy is the older copy's; the other model's entry and the bad
    file still in pending/ as they were; the end line counts the bad file; exit 0;
  - SX46c (the stall fit's support): FIGS with `r close600` 30 and no `r op`: no decoy in pauses 1-3 (no decoy folder), the entry
    still in pending/, the end line's waits for the stall fit at least 1; his answers done, exit 0;
  - SX46d (JOINING's end back to PENDING): SX22a's frame (the member's greeting of its second join held 3 s), his turn 2 once the
    decoy's log says JOINING: its record "PENDING: JOINING ended: his op", the entry still in pending/; in pause 2 a second decoy from
    the same entry (a second folder, the same 16 hex), D_DONE, the entry moved into the second folder; exit 0. Round 833: the first
    decoy's log also says "1 not yet greeted: closed, no fault" and its held session's close; no log says "the same device as
    member"; the second decoy's log says "JOINING: 1 sessions asked";
  - SX46e (a cut and `x cut`): FIGS with `h words` 1,000 in bin 3 (49-64 words): his turn 2 once the decoy's answer 1 has 4 steps:
    its answer 1 cut in pause 1 (no continue: `s cont` 0), its turn 2 in pause 2, D_DONE; `x cut` a hit at answer 1's tenth (1 of
    2), 0 of 2 at the others;
  - SX46f (`l` and `h procs`): process A, an open with `"record": true`, its turn T46F ("What is the difference between the router
    my internet company gave me and the one I can buy in a shop?"), his close, a new figures file and the seed: his record's `p` 1,
    `h procs` 1 in bin 1, its `l` lines exactly `l en 1`; process B on that file resuming A's turn with A's record, its turn T2: its
    record's `p` 2, `h procs` bin 2 1 (bin 1 decayed once), its `l` lines exactly `l en` at 1 + k (A's decayed once, T2's added;
    the resume's turns not counted again), k 8o's 200 samples' decay; process C the same with A's record without `p`: no `p` in
    its record, `h procs` as B left it, its `l` lines exactly `l en` at (1 + k) k + 1. Round 831: T46F is computed, not guessed:
    mtfig::identify over the seed's profiles as (10) builds them puts it at 0.5194 from en (D_MAX 0.6817), T2 at 0.6148, and the
    suite's T1 at 0.7398, `none-seed` (round 786's third try found A's line `l none-seed 1`: T1's marker and router words are no
    seed template's; the case then held T1 English by mistake). A check stays exact: never "any label".
  Neighbours: SX28a, SX22a and SX44a (the forced decoy unchanged), SX6a (the draw and its pending entry), SX45a (his figures).
- **HS3.3d's parts, and HS3.3d1 (round 787; specified before its code, decided under decision 246).** 8q's table gives HS3.3d the
  I/O thread's writer of 64 KB pieces, its stop at his op, the node's `unsend` and `unsend ?`, and the node's `meter` and
  `uplink_net_kbit` in the gate; its cases SX11, SX16, SX37 (through the head) and SX43 are all R or N (real members of the mini 35B
  on the link lane's shaped lines A and B, ten passes each). So:
  | Part | What it builds | Its cases |
  |---|---|---|
  | HS3.3d1 | the node's reader (`unsend ?` once a process, `meter` every 60 s) and the gate's (3) node half and (7); the decoy sessions' writer of 64 KB pieces; the stop flag at his op and the I/O thread's acknowledgement between pieces; the hold until his `end`; the drop's command and its answers; a cut or an owed message closing the decoy as a stall | SX47a-SX47f (frame F, a fake node's control port in the suite) |
  | HS3.3d2 | `uplink_net_kbit` into the network fits, with c3b2b (the stall fit's network part) | c3b2b's |
  SX11, SX16, SX37's head half and SX43 go on the night list once HS3.3e is built (their shaped lines are the link lane's; SX11's
  D_PROMPT, D_CATCHUP and slot rows need HS3.3e). The node's `unsend` itself is built (mt-node v9.7l, round 541, DR1-DR11).
- **HS3.3d1 as built (specified in round 787 before its code).**
  (1) **Whose sessions:** a decoy's session is one whose conversation (HMem's co) is not his (his conversation is the first object,
  co 0); a probe is neither. Everything below touches decoy sessions only; his sessions are written as today (pieces of at most 1 MB,
  no stop, no hold, never named: DR-H1). A second reading's sessions (HS3.5) will join the decoys' rule when they exist.
  (2) **The writer:** the I/O thread alone writes a session's socket (today's flush_out: a non-blocking send on a socket polled for
  room); on a decoy's session each send is at most 65,536 bytes (a piece). Each queued message keeps its rows' count (NEW Out field
  `rows_n`: the log message's n for a prompt's, a replay's, a feed's or a step's rows, 0 for a control message); a message is **big**
  when rows_n > 8. Each decoy session counts `written` (NEW HMem field, the sum of the bytes its sends accepted since its connection
  opened: exact, since no other thread writes there) and keeps, for every message it began since that stream's last answer, its
  first and last offsets and rows_n (NEW, a short list cleared at each answer read: the stream's last answered offset is the end of
  the message last answered).
  (3) **The stop flag:** NEW, set by the thread that queues his op (a `turn`, a `continue`, a redo of his answer) before it wakes the
  step path, and cleared after his answer's `end` and its T_ENDCs (8p). The I/O thread reads it before each piece and each retry of a
  partial piece on a decoy session; at its first pass that sees it set it **acknowledges** it once (the stop): for each decoy session,
  a big message begun and not ended (0 < off < total) stops there (**a cut by the head**, S inside the message whatever the node
  holds); a big message not begun stays queued (**owed**). A message of 8 rows or fewer that is begun goes on to its end. The
  acknowledgement is a counter his op's thread may read; his op never waits on anything but the I/O thread's next pass (one piece at
  most, a non-blocking send).
  (4) **The hold (design 3.7):** from the stop until the flag is cleared, the I/O thread writes on a decoy session only (a) the rest of
  a message of 8 rows or fewer begun before the stop, (b) control messages of under 1 KB (T_ENDC, T_WACK, T_PARK, BYE, PING, PONG),
  and (c) the messages D_FINISHING's driver queues (the step in flight's forwards through every block: NEW Out mark `fin`); every
  other message stays queued until the flag clears (DR-H2). Its counts at his `end`, one line in the decoy's log when any byte went:
  "HOLD: during his answer <c> bytes of control, <f> of the finishing step's forwards, <r> of begun step messages' rests; <q> bytes
  held".
  (5) **The drop's command:** with MT_BLOCK_NODE_CTL set and the node's `unsend 1` known (9), right after the stop the I/O thread
  names each decoy session on which it wrote a big message since that stream's last answer (a cut one among them): one command
  `unsend <map ip>:<map port>/<source port>/<written> [...]`, at most 16 specs (more: the rest closed as a cut, counted), the map's
  address as the open gave the member (its host and port), the source port the local port of the head's own connection (NEW HMem
  field, read by getsockname once connected). It is sent and its answer read by a NEW helper thread (its own loopback connection,
  the node's token line first as node_ctl_ask sends it), so neither his op's thread nor the I/O thread ever waits on the node
  (DR-H4); the answer goes back to the I/O thread under the head's lock. With no node (MT_BLOCK_NODE_CTL unset: the lab's frames; the
  release always gives it, N7), nothing is between the head and its members: S is `written` for each such stream, n 0, no command.
  (6) **The answers, a line a spec:** `dropped <spec> <S> <n>`: S checked to lie between the stream's last answered offset and
  `written` (else counted "bad S" and the stream treated as cut); S inside a message (between its first and last offsets) is **a
  cut**; S at a message's end with S < `written` means whole messages discarded: **owed**; S = `written` with n = 0: nothing lost.
  `bad ring`: nothing was dropped, the stream's bytes all go: as S = `written` (counted "no drop at an op"). `bad no such stream`:
  the stream is gone (its session's loss is the I/O thread's as today), counted. `bad short <read>`: the node closed that stream: a
  member lost, as a cut. `bad syntax` or any other line, or no answer within 3 s of the command's send: every named stream closed (the
  head cannot know where it stands), as a cut.
  (7) **A cut or an owed big message (a stall, design 3.3; the shortcut until HS3.3e, named):** a decoy any of whose sessions holds a
  cut, or a big message owed (not begun at the stop, or discarded whole by the drop), is **stalled**: its cut streams are closed at
  once (the socket closed mid-message, as a real head that ends mid-message; the member lost "a cut at his op"), it is marked (NEW
  decoy field `stall`, under the head's lock), and at its next edge (the stop's own swap when the I/O thread's acknowledgement already
  found it, else D_FINISHING's end or its next pause's start) it is CLOSED: "CLOSED: a stall at his op: <its cause>"; its other
  sessions end as at any CLOSED (BYE, 3.3); its pending entry and record as c3b2a's at a close. **The shortcut:** HS3.3e's D_PROMPT
  abandon keeps a decoy whose every prompt message was written whole before his op (only its answers awaited) and D_CATCHUP owes its
  tail; HS3.3d1 has neither, so an owed message of any kind (a prompt's, a feed's) closes the decoy, which members see as a decoy
  closing at an op more often than a real head would (SX16 measures it once HS3.3e replaces this).
  (8) **After the flag clears:** a decoy not stalled has its held messages written again (the hold ends); nothing owed was dropped, so
  nothing is written twice and every kept byte is written once (DR-H3).
  (9) **The node's reader (one reader of the control port in head-serve, 8q's HS3.3c3 decision):** NEW, a thread started at the first
  gate read of the process when MT_BLOCK_NODE_CTL is set: `unsend ?` once (its answer `unsend 1` holds the gate's (7) for the
  process; any other answer, `?`, `bad`, or none within 2 s: (7) closed for the process, "the node offers no drop (design 3.4 (7)):
  no decoy in this process", counted "no drop", said once), then `meter` every 60 s (NEW test switch MT_BLOCK_TEST_METER_S, T class,
  1 to 3,600, the lab's shorter period): its line's `state=FULL` closes the gate's (3) node half ("the node's meter: the month's
  ceiling reached (design 3.4 (3))"), `state=OK` or `NEAR` holds it, and a line without `state=` or no answer keeps the last reading
  (none yet: holds; the offer's own `meter` word is the program's reading of the same ceiling), counted. The gate reads only the
  reader's last values (never the port: GATE-I2). Until `unsend ?` is answered the gate's (7) is closed ("the node's drop not yet
  known"); the first pause usually waits for it once. With MT_BLOCK_NODE_CTL unset: (7) holds and (3)'s node half holds, said once in
  the first decoy's log ("no node: nothing between the head and its members to drop").
  (10) **The gate's order (design 3.4):** (1), (3) the offer then the node's meter, (4), (5), then (7) the drop; (2) and (6) stay
  c3b's and HS3.4's as before.
  **Invariants:** DR-H1 no command of any kind names a session of his conversation (SX-I44); DR-H2 between the stop and the flag's
  clear no byte goes on a decoy session but (4)'s (a), (b) and (c); DR-H3 a decoy byte the head counted as written is either received
  by its member once or its stream is closed (a cut or an owed message never written again on that stream); DR-H4 his op's thread
  waits on the node never and on the I/O thread at most one pass; DR-H5 `written` equals the sum of the bytes the decoy session's
  sends accepted; DR-H6 a process whose node did not answer `unsend 1` starts no decoy; DR-H7 a send on a decoy session is at most
  65,536 bytes.
  **Failure cases:** the node down or stalled at the command (no answer in 3 s: (6)); the node restarted between `unsend ?` and the
  command (`?` or `bad` at the command: as (6)'s other line); a member's message deadline (I14) during the hold (a held message has
  not begun, so no deadline runs at the member; a begun step message's rest goes); the decoy's member gone meanwhile (`bad no such
  stream`); his op while a stop is already acknowledged (the flag is set once until his `end`); his close during the hold (the
  decoys close as at any close; the helper thread's answer then finds no decoy and is dropped); more than 16 named streams.
  **Its cases (test_exams.py, frame F; one pass each, decision 262):** a NEW fake node's control port in the suite (a loopback TCP
  server answering `unsend ?`, `meter` and `unsend ...` as each case scripts, and logging every line it is sent) and a NEW member
  switch MT_BLOCK_TEST_READ_KBS=<KB a second> (T class, a member reads its session at most that fast, so the head's socket fills):
  SX47a no node, the forced decoy's prompt message read at 64 KB/s and his turn 1 s into it: the head's own cut, the stream closed,
  "CLOSED: a stall at his op", his texts and events those of the same run with no decoy; SX47b the node answering `unsend ?` with
  `?`: no decoy in the process, the line once, his conversation as today; SX47c the node's meter FULL (MT_BLOCK_TEST_METER_S=1) then
  OK: the gate's (3) closed then holding, each line once; SX47d the node answering `dropped <spec> <written> 0` for a decoy whose
  prompt was written whole (its member's answers delayed 3 s, MT_BLOCK_TEST_ANSWER_DELAY_MS): no stall, D_FINISHING finishes, D_DONE;
  the command names only the decoy's sessions (its source ports none of his); SX47e the node answering `dropped <spec> <written -
  100> 100`: a cut, the stream closed, CLOSED; and the node silent: after 3 s the named streams closed, CLOSED; SX47f the hold: the
  decoy's HOLD line at his `end` with no byte but (4)'s, his first `words` after his op as in the plain run. The selftest: the piece
  rule on a socket pair (a 1 MB message to a decoy session in sends of at most 65,536 bytes, to his in one) and (6)'s parse of every
  answer form. Neighbours: SX28a (D_FINISHING), SX44a (the gate), SX46a (the drawn decoy), SX15e.
- **HS3.3d1, what its code settles (round 832; mt-block v2.208; decided under decision 246).** Where round 787's text above left a
  choice open or could not be built as written, the code does this, and this text binds:
  (a) **rows_n** is the queued message's existing rows' count (Out's `nr`: a log message's n, 0 for control); no new field.
  (b) **One acknowledgement for the head.** Every send of every block goes under the head's one lock, so `written` is exact. The
  stop is acknowledged once for all blocks' decoy sessions, in both lists (live and parked), by whichever I/O thread first sees the
  flag set: each I/O thread looks at the end of each pass (at most 50 ms apart) and before each write on a decoy session. One
  command to the node then names every stream of every block (at most 16).
  (c) **The flag.** Two counters in his Serve: the reader of his engine's lines adds one under the Serve's lock just before it
  queues a `turn` or a `continue` (a redo of his answer runs inside his op, 7z, so it is covered); after his answer's `end` and its
  T_ENDCs his thread clears it to "set less the ops still queued" (an op already queued keeps it set), and again at the start of
  each of his pauses (an op that ended another way). Set means the two differ.
  (d) **Queue order is kept.** A session's messages are tagged in queue order (285b), so nothing can overtake or leave its queue:
  only the front is written, and a held front holds all behind it. Hence (f): a stream with a cut or owed message is closed, never
  told BYE (a BYE would wait behind it for ever).
  (e) **(4)'s (c), D_FINISHING's messages** (Out's NEW mark `fin`): the forwards its driver queues (any size), and the step in flight's
  messages of 8 rows or fewer not yet begun when D_FINISHING starts (marked in its swap, every block). A big message of that step not
  begun at the stop stays owed.
  (f) **Closing a stream** with a cut or an owed message: with no fault (no exclusion, not a loss of the member), at once when it is
  not named in a command; when named, when its answer is applied or 3 s after the command (so the node can still find the stream to
  drop its bytes). A named stream writes nothing until its answer is applied. The decoy's other sessions get BYE at its CLOSED.
  (g) **A decoy session's send buffer** is 65,536 bytes (SO_SNDBUF; his stay 4 MB): what the system holds past the head's last piece
  is bounded to about 128 KB with no node, so the head's own cut can be seen (SX47a). NEW member test switch
  MT_BLOCK_TEST_READ_KBS=K[:N] (T class; K 1 to 1,000,000 KB a second; N the joined session's order, 0 or none every session): the
  member's listening socket's receive buffer 65,536 bytes and that session's step bodies read at most K KB a second (a slow reader:
  the head's socket fills); a malformed value said once on its error stream and not used.
  (h) **The answers.** One line a spec, read in the command's order within 3 s of its send. The node's line names the stream without
  `written`: `dropped <ip>:<port>/<source port> <S> <n>` (mt-node v9.7l's form); the name must be the spec's. S is judged against what the
  head held at the command: the stream's last answered offset a, `written` w, and each message begun since a (its first and last
  offsets). n is not checked.
  (i) **The judgement.** S < a or S > w: "bad S", as a cut. S = w: nothing lost. S strictly inside a begun message: a cut. Otherwise
  (at a message's boundary, below w): owed. `bad ring`: nothing lost (counted). `bad no such stream`: counted. `bad short <read>`:
  a cut. Any other line, a line missing, or none within 3 s: every named stream closed. A stream the head had already cut, or that
  held an owed message at the stop, is closed whatever the answer.
  (j) **The HOLD line** is written when an I/O thread first sees the flag clear (the hold's end), into the decoy's own log only, for
  each decoy conversation that had a session at the stop and one of its four counts above 0: "HOLD: during his answer <c> bytes of
  control, <f> of the finishing step's forwards, <r> of begun step messages' rests; <q> bytes held (block-layer-spec 8q, HS3.3d1
  (4))", q the bytes still queued on its sessions then. Each answer applied writes "DROP: block <b>'s member <ip>:<port> (source port
  <p>): `<the node's line>` (written <w>, answered <a>): <nothing lost | a cut | owed | no such stream | a failure: every named stream
  closed | bad S>" there too; a stream closed with no command writes "DROP: block <b>'s member <ip>:<port> (source port <p>): <its
  cause>; no node: closed".
  (k) **The stall's edges** ((7)'s "next edge", made exact). The cause kept is the first: "block <b>'s member <ip>:<port> (source port
  <p>): <a big message cut by the head | a big message not begun at his op (owed) | the node: <its word> | more than 16 streams named
  | its source port unknown>". The decoy, on its own thread: at its yield before its HPARK out; at D_FINISHING's start and its wake;
  at each turn of its step waits (block 1's and the later blocks'), which end its answer at once; at its end ("(its own end:
  <how>)" added). D_FINISHING's driver at each pass: CLOSED, its sessions told BYE. His thread, at the start of his next pause: the
  decoy, alive and stalled, woken closing with his contexts parked out and back around it (as at his close). Its end in every case
  "CLOSED: a stall at his op: <cause>".
  (l) **The reader.** `unsend ?` with 2 s; exactly `unsend 1` holds (7) for the process, anything else closes it and the reader stops
  (no decoy in this process, so the meter is not needed). Then `meter` at once and every MT_BLOCK_TEST_METER_S seconds (1 to 3,600;
  60 without it; a bad value said once on the error stream), its answer read until the port closes, 2 s or 64 KB, its last
  `state=` taken. The first gate read waits for `unsend ?`'s answer and, when it is `unsend 1`, for the meter's first reading too
  (round 834; its answer with a `state=`, without one, or none within its 2 s: read once), at most 2.5 s in all, in his pause (his op
  or close ends the wait): the first pause's one wait (9). The reader keeps the reading's state before it counts the reading, so a
  gate that sees the count sees the state. Round 787's "none yet: holds" is left only for a first reading not ended within the
  2.5 s. Why (round 834): v2.208 waited for `unsend ?` alone; the meter was asked only after that answer, so at the first pause it
  was most often not yet read and (3)'s node half held whatever the month's state: a decoy could start in a month whose ceiling is
  reached (the offer's own `meter` word aside), and SX47c's first pause was a race between two threads. The pure rule
  (dr_first_wait: wait while `unsend ?` is unanswered, or answered `unsend 1` with no meter reading yet) is in the selftest's round
  834 line.
  (m) **The lines.** The gate: (3)'s node half after the offer, "the node's meter: the month's ceiling reached (design 3.4 (3))";
  (7) after (5), "the node's drop not yet known (design 3.4 (7))" or "the node offers no drop: no decoy in this process (design 3.4
  (7))", with his log's one line "EXAM DECOY: the node offers no drop (design 3.4 (7)): no decoy in this process (block-layer-spec
  8q, HS3.3d1)"; no node: once in the decoy's log "no node: nothing between the head and its members to drop (block-layer-spec 8q,
  HS3.3d1 (9))". At his close, when a stop found a decoy session or a command went, his log: "EXAM DROP: <s> stops with a decoy
  session, <c> commands to the node, <h> streams cut, <o> owed (at the stop or by the node's answer), <z> named and nothing lost, <g> bad ring, <x> no such
  stream, <f> failures, <b> bad S, <v> over 16 or no source port (block-layer-spec 8q, HS3.3d1)".
  (n) **The helper thread** is one a process, started at the first command: a queue of commands under its own lock; each its own
  connection (3 s), the lines read, then the answers applied under the head's lock by the session's block and add order (a session
  gone meanwhile: nothing to do).
  (o) **The selftest** checks the pure rules: the piece (65,536 bytes a send on a decoy session, 1 MB on his), the stop's class of a
  queued message (DR-H1: a session of his conversation or a probe is never touched), every answer form's judgement, the meter's
  `state=`, and the flag's counting. Round 787's "a socket pair" is not made: a non-blocking send's length on Windows is not bounded
  by a socket pair's buffers, so it would test the system, not the rule; SX47a sees the cut through a real socket.
  (p) **The cases as built** (test_exams.py, frame F; a NEW fake node in the suite: a loopback TCP server, one command a connection,
  every line logged, its answers scripted by the case, `?` by default; one pass each, decision 262):
  - SX47a (no node): the forced decoy (dk_env), the member's session 2 read at 64 KB a second (READ_KBS=64:2): his turn 2 one second
    after the decoy's "JOINING done": its prompt (about 442 KB at seed 7) cut by the head; the decoy's end "CLOSED: a stall at his op:
    block 1's member ... a big message cut by the head"; a DROP line "no node: closed"; his events equal to the same run's with no
    decoy (the same member switch); exit 0.
  - SX47b: the node answers `unsend ?` with `?`: the forced decoy made (its folder, its log: dk_make runs before the gate) and never
    started: its log's "the gate closed: the node offers no drop: no decoy in this process (design 3.4 (7))" once, its record's end
    "PENDING: not started (the gate: the node offers no drop)"; "EXAM DECOY: the node offers no drop" in his log once; his events
    equal to the same node's run with no decoy; exit 0.
  - SX47c: `unsend 1`; MT_BLOCK_TEST_METER_S=1; the meter `state=FULL` until the case turns it to `state=OK` after his turn 1: the
    decoy's log says (3)'s node line once and "the gate holds again" once; the decoy runs in a later pause; exit 0.
  - SX47d (redefined from round 787's: no stall): `unsend 1`; the decoy's session's answers held 3 s from step 0
    (MT_BLOCK_TEST_ANSWER_DELAY_MS=3000:2:1, K counting its steps from 1): his turn 2 one second after "JOINING done" (its prompt written whole, its answer
    awaited); the node answers `dropped <name> <written> 0`: exactly one `unsend` command, one spec, its address the member's; the
    DROP line "nothing lost"; no "a stall" anywhere; his answer 2 done; exit 0.
  - SX47e: the same, the node answering `dropped <name> <written - 100> 100`: a cut, the DROP line "a cut", the decoy CLOSED as a
    stall; and a second run whose node never answers `unsend`: after 3 s "a failure: every named stream closed", CLOSED as a stall.
  - SX47f: SX25f's two-block frame with dk_env: his T2 while the decoy's step 2 is in flight: D_FINISHING forwards to block 2 during
    the hold; the HOLD line with f above 0; no stall; his events equal to SX25f's plain run's; exit 0.
  Neighbours: SX28a, SX44a, SX46a, SX15e, SX25f. Owed: SX11, SX16, SX37's head half and SX43 with real members (the night list).
- **A decoy's sessions not yet greeted at its end, and I17's head half by conversation (round 833; mt-block v2.209).** Round 831's
  SX46d found it, once v2.207 let the second decoy start in pause 2: that decoy asked no session. The chain of causes, read in its
  logs: (i) the first decoy's one session was in HELLO at its JOINING end (the case holds the member's HELLO_OK 3 s); dk_end tells
  BYE to every session not CONNECTING, but a session that has not greeted reads nothing of it before its HELLO_OK, so it stayed in
  the retired object's list, greeted 3 s later while his conversation was live, and was served as a parked session; (ii) the
  head's identity check at a greeting (I17: one place an instance; I23: one place a key) compared it with every session in `ms`,
  that is his live conversation's: "the same device as member 0 (another address): never a second place", gone with "this
  conversation" (excl 2); (iii) gone of a parked session sets the network's part at once (CO-I5's (3)), so the candidate's
  `excl_until` became the process's end for that address, and every later decoy's join skipped it (0 sessions asked). The rules:
  (1) **At every decoy end** (dk_end, D_DONE or not, and D_FINISHING's close), before its BYEs, each of its sessions that has not
  greeted (CONNECTING or HELLO) is closed at once: "its decoy ended before its greeting: closed (no fault; block-layer-spec 8q,
  round 833)", gone with no exclusion (excl 0: no bar, no doubling, its places unknown until it answers again). Why: a retired
  decoy's object is never live again (CO-I5's settle never runs for it), so a late greeting would hold one of the member's places
  for this head (I17's MT_BLOCK_PER_HEAD share) for a conversation that is over, and nothing would ever release it but the
  member's own timers. Closing a connection before its greeting is a plain end on both sides: the member's session ends, its place
  is free; no fault is counted anywhere. The decoy's line gains "; <n> not yet greeted: closed, no fault (round 833)" when n is
  above 0. His conversation never has such a session when it is parked (the swap's precondition (4): every session FOLLOWING with
  nothing owed, or GONE).
  (2) **I17's and I23's head half compares one conversation's sessions.** At a greeting the head looks for another live session of
  the same instance or key among the sessions of the greeting session's own conversation (its `co`, in `ms` or in `ms_pk`), never
  another conversation's: I17 is one place a conversation, and one head key at most MT_BLOCK_PER_HEAD places at a member (the
  member's rule), so a device serving his conversation and a decoy at once is the design (SX46a, SX28a), not a second place. After
  (1) no parked session greets in this build, so (2) changes no case that passed; it makes the check say what I17 says.
  (3) **Invariant added: CO-I11** no session of an ended decoy greets after its end, and a greeting is judged against its own
  conversation's sessions only (SX46d; the selftest's round 833 line checks the pure part: which sessions a decoy's end closes, and
  which sessions a greeting is compared with).
  (4) **Left as it is, named:** a parked conversation's "this conversation" exclusion (excl 2) still sets the candidate's
  network-wide `excl_until` at once (CO-I5's (3), round 762), so a decoy's own excl 2 (a broken protocol, a takeover's loser) keeps
  that address out of his conversation and of later decoys for the process. With (1) and (2) none of the lab's cases reaches it;
  whether a decoy's excl 2 belongs to its object alone (its `excl_keep`) was open item G.36's (v): decided in round 964 (the
  lane's decision, written at (8) of HS3.3b's "what its code settles", CO-I12): it stays the process's.
- **HS3.3d1's stop in a head of one block, a message queued during the hold, the stop's clock, and SX25f's pause (round 836;
  mt-block v2.211).** Round 834's run (SX47a-SX47f on v2.210) found these, read in its logs:
  (1) **The engines' list is every head's.** HeadShared's `engines` (decision 148: every block's engine, block 1's first) was
  filled by run_head only for a chain of two blocks or more; HS3.3d1's stop (its acknowledgement and classes), the hold's end and
  the node's answers walk that list, so in a head of one block his op's stop found no decoy session in v2.208-v2.210: nothing
  cut, owed or named, no command to the node, no DROP, HOLD or EXAM DROP line (round 834's SX47a, SX47d and SX47e; SX47f and SX25f,
  two blocks, worked). The hold itself was set all the same (the acknowledgement sets it before it walks the list), so a decoy
  message not yet written stayed queued. From v2.211 the list is set for every head before its blocks' chain code: block 1's
  engine, then blocks 2..N. Its two other readers (the I17 lookups across blocks) skip their own engine, so a list of one changes
  nothing for them. NEW invariant DR-H8: every block's engine is in the list the stop walks, a head of one block's included.
  (2) **A big message queued during the hold is owed at once.** (3)'s classes are read once, at the stop; a decoy whose step was
  being computed when his op came (D_PROMPT's prompt, a feed) queues its big message after the stop, and (4)'s hold kept it queued,
  so the member never had it and the decoy's own step deadline dropped that member ("gave no answer within 5000 ms: dropped (not
  taken again for 10 s)", round 834's SX15e and SX47a): a member blamed for bytes the head held. From v2.211 the I/O thread, at
  its look at a decoy session during the hold, treats a big message not begun (class 2: more than 8 rows, not D_FINISHING's) on a
  session neither stalled nor named as owed at that moment, exactly as one not begun at the stop: the session closed with no
  fault ("closed at his op: a big message not begun at his op (owed), queued during his answer"), counted owed, the decoy
  stalled (its end "CLOSED: a stall at his op: block <b>'s member <ip>:<port> (source port <p>): a big message not begun at his op
  (owed)"), its DROP line "...: a big message not begun at his op (owed); queued during his answer: closed". With a node nothing
  of it was written, so nothing is named. (k)'s cause list is unchanged. HS3.3e's D_PROMPT abandon replaces it with the rest of
  (7)'s shortcut.
  (3) **The stop's clock on a decoy stopped by his op.** Between its steps a decoy ends its answer at once when his op is queued
  (HS3.3c1's yield, round 767); that path never set the answer's stop clock, so its line "SERVE: the stop ends the answer at step
  <k> after <n> words, <ms> ms after it was read" gave the process clock (round 834's SX47d: 164,744,591.7 ms). From v2.211 the
  clock is set where that path reads his op, as the gate's stop sets it (HS3.3c3a (2)). A line's figure only.
  (4) **SX25f's frame waits for his pause 2.** The gate's (1) reads his op exactly (design 3.4 (1)): a decoy never starts a part of
  a pause in which his op is already queued. HS3.3c2's (9) SX25f wants D_FINISHING's slot in his next pause, but the case sent the
  continue at once on turn 2's end, so the slot ran only when his pause reached the gate's read before the continue reached his
  queue: v2.204 won that race of milliseconds in five runs (rounds 770-782), v2.210 lost it in two (SX25f and SX47f's same frame;
  round 832 added one take of the head's lock on that path, dk_stall_end's, likely the wider window, not measured). From round 836
  the case sends the continue only once the decoy's log says what it did in his pause 2 ("its slot in his pause 2" or "not run in
  his pause 2"), at most 30 s; its checks are unchanged. SX47f keeps the frame as it was (its check needs no slot).
  (5) **SX15e's and SX15f's look at his log.** Written in round 767, they refused any "EXAM" in his log; (m)'s "EXAM DROP: ..."
  line is his by design when a stop found a decoy session, which SX15e's frame now makes (his turn 2 at the decoy's JOINING end).
  From round 836 they allow at most one such line, of (m)'s form with 0 commands (no node in their frame), and refuse every other
  line with "EXAM" or "DECOY".
  (6) **The cases again.** No one-block decoy case had the stop before v2.211, so round 836 runs once each SX47a-SX47f, SX25f, SX25g
  and the one-block decoy cases his op meets: SX15e, SX15f, SX15g, SX28a, SX28b, SX28c, SX22a, SX44a, SX46a, SX46d.
  (7) **Named, not built:** a step message of 8 rows or fewer queued on a decoy session during the hold (his op inside the decoy's
  computation of a decode step, before its send) stays held by (4), and D_FINISHING then waits for block 1's answer to a message
  block 1 never had, until its deadline drops that member. None of the lab's cases reaches it (their his ops come after the step's
  send); whether such a message is D_FINISHING's (marked `fin` at its start) or owed was open item G.36's (w).
  *Round 964 (the mt-block lane's decision; NOT built):* it is D_FINISHING's, not owed. Why: (1) round 832's (e) already sends
  the step in flight's own messages of 8 rows or fewer that were not begun at the swap, and a message of the same step queued a
  moment later is that step's too: one rule for one step; (2) owed is a stall, the decoy's end, at a cost of one decoy for each
  op of his that falls inside a decoy's computation, while D_FINISHING costs him nothing (its object is out, his in, the baton
  his; the answer is collected on the I/O thread). Its code stays HS3.3e2f's own spec round (case SX41k), after HS3.3e2e: the
  path that leaves such a message unmarked after the swap's marking was read in round 964 and not traced to its line (dk_finish
  marks every message of the step not begun, of 8 rows or fewer, on the decoy's sessions; which queueing escapes it is that
  round's first reading), so nothing of it is built here.
- **HS3.3e's parts, and HS3.3e1 (round 841; specified before its code, decided under decision 246).** The table's HS3.3e row is
  five parts, each its own spec round before its code, in this order:

  | Part | What it builds | Its cases |
  |---|---|---|
  | HS3.3e1 | D_PROMPT at his op for a decoy's first prompt: (a) nothing of it sent: ended as JOINING's end; (b) every prompt message to the last block written whole: the abandon on D_FINISHING's frame without the front's rollback, the catch-up at its next pause; (c) a forward due: a stall at once; `card`'s more_mb | SX41a-SX41f |
  | HS3.3e2 | the slot's moments (design 3.7 (a)-(d)); the abandon's T_ENDC and T_PARK on the I/O thread at the last answer after the votes' wait; a later turn's prompt (decision 256 (2)) through (a)-(c); D_PROMPT read at the gate's closing; the room for the kept rows at the abandon (SX18's third part); G.36 (w) | SX41's slot rows, SX18c, SX13's catch-up row (its six parts: "HS3.3e2's parts" below, round 849) |
  | HS3.3e3 | a stall's project and opening retired, every decoy carrying either CLOSED (decision 256 (5)); (round 976) specified and built before HS3.3e2g, out of this table's order: "HS3.3e3, as specified and as built" below | SX21's frame-F rows: SX21f, SX21g |
  | HS3.3e4 | a lost member's replacement under the stall fit in a pause (I19's feed); (round 978) NOT BUILT, stopped at a measure: "HS3.4d, HS3.5c, HS3.5d, HS3.3e4 and HS3.3e5, where each stands" below | SX41's member-lost rows with a spare |
  | HS3.3e5 | one stranger block and the lab's candidates (design 3.5); (round 978) the lab's candidates are HS3.4b's pick; "one stranger block" waits for HS3.4d's vector: the same paragraph below | SX13, SX20 (frame R, night) |

  SX12 (tests owed 276) goes to the night list once HS3.3e2 is built (its frame R and D_CATCHUP's turn after a cut); SX16b's F half
  stays the night's. HS3.3d1's named shortcut G.36 (t) (any owed message closes the decoy) is replaced for a first prompt by
  HS3.3e1 and for a later turn's prompt by HS3.3e2.
  **HS3.3e1, as specified:**
  (1) **Where.** A decoy's first prompt: step 0 of its conversation (its only step without a turn before it; a later turn's prompt
  is a step with `turn`, HS3.3e2's). Until HS3.3e1 that step was waited for whole at his op (HS3.3c3a (2)); its stop's classes
  (HS3.3d1 (3)) closed it as a stall when a message was cut or owed.
  (2) **(a) Nothing of the prompt sent.** The decoy's thread computes the prompt's front (the design's STARTING work, done here in
  D_PROMPT); just before the prompt's messages are handed to block 1 it reads his close, his op (`turn_waiting`) and his op's
  stop flag, under the head's lock. Any of them: nothing is handed over, no row of the prompt is ever queued, and the decoy ends
  as at JOINING's end (3.3: no row was sent, not a stall): BYE to every session (a control message the hold lets go), a drawn decoy
  "PENDING: its prompt not sent: <his op | his close>" (its pending entry left in pending/, PENDING again with its plan, at a
  later pause, as c3b2a (7)'s JOINING end: the retire reads every end that begins "PENDING: ", a joined decoy's included), the
  forced decoy "CLOSED: its prompt not sent: ..." (its one plan, run once, as its JOINING end). A message handed over before his
  op but not begun at the stop is owed and stays a stall (HS3.3d1 (7)): its frames are sealed in their session's order (the tag's
  sequence), so a queued frame cannot be withdrawn without breaking the stream (named; the window is the I/O thread's next look,
  milliseconds). NEW test switch MT_BLOCK_TEST_PROMPT_HOLD_MS=N (T class, 1 to 600,000; read by a decoy's first prompt only;
  anything else unused, said once): the decoy's thread waits N ms after the prompt's front, before that read (the case's window).
  (3) **(b) The abandon.** His op (`turn_waiting`) cuts the wait of a decoy's first prompt as it cuts a D_STREAMING step's (8q
  HS3.3c2's D_FINISHING (1)), at block 1's wait and at a later block's; the stop's acknowledgement by the I/O thread is awaited first
  (at most 100 ms, as at a yield), so a prompt message cut or owed at the stop is read as a stall before anything else. When the
  block waited for is the last (block N of N), the
  frame is D_FINISHING's (the swap at once: his op served without waiting for the prompt's answers; the step finished on the I/O
  thread; its slot at the decoy's next pause) with three differences: (i) no rollback: every decoy context is parked by HPARK at
  the prompt's end (its front's work kept whole; nothing of the front is computed again, so the slot has no front rows to compare:
  FIN-I3 is not read for a prompt); (ii) no forward is ever written (the last block's answer is the step's last); (iii) the slot is
  the catch-up: HPARK back, then the step loop resolves step 0 on the last block's answer rows (kept by the I/O thread as every
  answer's): the tail, the heads and MTP, its first word, and the answer stops at that step (the stop read at the step, as
  D_FINISHING's slot), its T_ENDC and T_PARK with the step loop's own upto for a stop at step 0 (the design's "the prompt's end";
  the case reads the PARK line's upto). Its lines: "D_PROMPT's abandon at block <b>, the prompt (<n> positions): ..." at the cut,
  the I/O thread's "D_PROMPT's abandon: block <b>'s answer in ..." and "its catch-up in his pause <p>: ..." at the slot. His
  close before the slot: "CLOSED: his close, in its prompt's abandon (its catch-up not run)". A stall marked meanwhile (a message
  of the prompt cut or owed at the stop, HS3.3d1 (7)): CLOSED as there. A member lost before the answer: D_FINISHING's "a member
  lost" end. Named until HS3.3e2: the catch-up runs at the next pause where the gate holds (D_FINISHING's moment (d)), and its
  T_ENDC and T_PARK went after it until HS3.3e2b (round 885), which sends them on the I/O thread at the last answer, before the
  catch-up, as the design does; the kept rows
  were the I/O thread's, in RAM, not locked, no room read for them at the abandon (SX18's third part), until HS3.3e2c (round 886),
  which keeps them in locked RAM after reading their room, or closes the decoy at its prompt's end.
  (4) **(c) A forward due.** His op while a block before the last works on the prompt: that block's answer would make a prompt's
  forward (more than 8 rows) due to the next block, which the hold forbids (DR-H2): a stall at once, "CLOSED: a stall at his op:
  block <b+1> owed the prompt's rows (a forward block <b>'s answer makes due; design 3.3)", its sessions told BYE, its stall mark
  set (so the I/O thread and his op's stop read it as any stall); the retirement of its project and opening is HS3.3e3's (named).
  (5) **Unchanged:** the gate closing during a first prompt's wait still waited for its answer until HS3.3e2c (round 886) read it; a
  later turn's prompt is still waited for whole at his op (HS3.3e2's) until HS3.3e2d's code (specified in round 916, built in round 917); a refused
  HPARK out waits the step as HS3.3c1's.
  (6) **`card`'s more_mb (design 8.2), as built:** M = 0 when MT_BLOCK_EXAM_SHARE is unset or 0 (no decoy in the process);
  else a decoy's parked copy at the context's full length as llama.cpp's dry run reckons it (7 (b), "The head's contexts
  reckoned (round 911)" (3): P_d; the named 256 MB with its layers on the card and 1,024 without before it, kept only when the
  dry run fails) + the
  kept rows of a catch-up at the context's full length (MT_BLOCK_CTX x the model's embedding_length x 4 bytes, in MB, rounded up)
  + 32 MB; whole MB. A model whose embedding_length does not read: its rows counted at 8,192. The copy is reckoned since round
  911 (as ram_mb's contexts are). The event: `{"ev":"card","ngl":N,"card_mb":X,"ram_mb":Y,"more_mb":M}`,
  the field always written (0 included); HS-I20's one `card` holds.
  (7) **Invariants.** PR-I1: a decoy whose first prompt wrote no row to any member never ends as a stall. PR-I2: his op during a
  decoy's first prompt is served without waiting for that prompt's answers, whichever of (a)-(c) follows (a refused HPARK out
  excepted, as HS3.3c1's). PR-I3: a decoy that abandoned its prompt sends no step before its catch-up has resolved step 0 on the
  kept answer (SX-I41's half here). PR-I4: no prompt row is written to any member during his answer (a forward due is a stall,
  never a write: DR-H2). PR-I5: the catch-up's first word is the word an uninterrupted decoy chooses at step 0 for the same
  prompt and members (the same front state, the same answer rows). MORE-I1: `card` carries more_mb, 0 without the exams' share,
  once (HS-I20).
  (8) **The selftest.** Its round 842 line: more_mb_of (pure) gives 0 with the share off, 256 + 16 + 32 = 304 at the card, a
  context of 2,048 and a width of 2,048, 1,024 + 16 + 32 = 1,072 at NGL 0, a width that does not read counted at 8,192;
  pr_way (pure) gives (a) with nothing sent, (b) at the last block, (c) at a block before it.
  (9) **The cases (frame F: fake members, the mini on the CPU; once each):** SX41a one block of one member, the forced decoy, the
  decoy's prompt answer held 3 s (MT_BLOCK_TEST_ANSWER_DELAY_MS=3000:2:1), his turn 2 one second after the decoy's "JOINING done":
  the abandon's line, his first words of turn 2 before the I/O thread's line of the held answer (an order with a 3 s margin: a
  timing check, its ten passes on the night list), its
  catch-up in his pause 2, its answer 1 stopped, the PARK line's upto, his events equal to the plain run's, nothing of the decoy
  in his log, exit 0. SX41b the same in two blocks of one member each, block 1's prompt answer held: "CLOSED: a stall at his op:
  block 2 owed the prompt's rows", his events equal to the plain run's. SX41c one block, MT_BLOCK_TEST_PROMPT_HOLD_MS=4000, his
  turn 2 one second after "JOINING done": "CLOSED: its prompt not sent: his op", no DROP line, no stall in the decoy's log, his
  events equal. SX41d SX41a's frame and his close before the catch-up: "CLOSED: his
  close, in its prompt's abandon". SX41e the `card` event: more_mb 0 with MT_BLOCK_EXAM_SHARE unset, the formula's figure with it
  set (the open's member a fake one; the head stopped after its ready). SX41f SX46a's frame (a drawn decoy from a pending entry),
  MT_BLOCK_TEST_PROMPT_HOLD_MS=4000, his turn 2 one second after its "JOINING done": its end "PENDING: its prompt not sent: his op",
  "its pending entry left in pending/: PENDING again with its plan", the entry still in pending/, no stall, the EXAM DECOY line's
  starts and JOINING ends at least 1 each (a prompt not sent is counted with the JOINING ends), his events equal to SX46a's plain
  run's (round 842, amended before its build).
- **HS3.3e2's parts, and HS3.3e2a (round 849; specified before its code, decided under decision 246).** The table's HS3.3e2 row
  is seven parts (HS3.3e2g by decision 288 (3)), each its own spec round before its code, in this order. What the person waits comes first: round 848 read 1.57 s
  of his first words of a turn going to a decoy's prompt abandon in SX41a's frame against the same turn with no decoy, where
  design 3.7 bounds what he waits at 250 ms (SX11's frame, not this one), and the decoy's lines carry no times; where it goes is
  read before more of the abandon is built.

  | Part | What it builds | Its cases |
  |---|---|---|
  | HS3.3e2a | the abandon's times: his op's moment kept by his Serve; the swap at his op (D_PROMPT's abandon, D_FINISHING, a yield after his op stopped a decoy's answer), his pause's end and his op's taking say their times from it, in the decoy's log only | SX41a's and SX41b's readings (tests owed 313) |
  | HS3.3e2b | the abandon's end at the prompt's end (design 3.7): after the last answer and the votes' wait, T_ENDC and T_PARK with upto the prompt's end on the I/O thread's windows (the beacon's ask and the commitment prepared off the head's lock), the catch-up sending none | SX41a's T_ENDC and PARK rows before his pause 2 |
  | HS3.3e2c | the kept rows' room at the abandon (SX18's third part) and D_PROMPT read at the gate's closing (no op of his: its wait cut as at his op, its catch-up at moment (d)) | SX18c, SX41g |
  | HS3.3e2d | a later turn's prompt (decision 256 (2)) through HS3.3e1's (a)-(c); D_CATCHUP's turn after a cut (RESUMING's three ways went to hs-o3-design's HS3.4 row, with its resume: decision 288 (2), round 917) | SX41h-SX41j, SX41o-SX41q, SX46h, SX18e, SX13's catch-up row (SX13a); then SX12 (tests owed 276) to the night list |
  | HS3.3e2e | the slot's moments (a)-(c) (design 3.7) with their estimates (the step loop's measured ms a row of each context x (g + 1), the two swaps' measured ms); (b) under the 5th percentile of his measured network waits (the figures' histogram, 252's 7) | SX48a, SX48b, SX49 (round 966: the estimate, (a) and (d) built; (b) NOT built: SL-O2; (c) left: its (7)) |
  | HS3.3e2f | G.36 (w): a decoy's step message of 8 rows or fewer queued during the hold, marked D_FINISHING's at its start or owed (a stall), never left to a deadline | SX41k, SX41r (round 966: built: marked at the I/O thread's look; an earlier step's message stays held) |
  | HS3.3e2g | design 3.7's head part in pieces: STARTING's and D_TURN's pieces, his op read between them, at most one piece waited for; a piece sized by HS3.3e2e's measured ms a row within the slot's 40 ms (decision 288 (3), round 917); before its spec round, his op's wait measured during a decoy's 512-position front, on the CPU and on the card | its spec round's |

  Each part's rule, lines, invariants and cases are its own spec round's; the table names what each builds, not how.
  **HS3.3e2a, as specified:**
  (1) **Why, and what it is not.** Round 848's SX41a: his turn 2 taken at once after his pause's end ("taken after 0.0 s"), his
  first word 1.11 s after its taking (0.85 s in the plain run), 2.42 s after his op (0.85 s plain): about 1.3 s between his op and
  his pause's end, in the cut, the stop's acknowledgement, HPARK out, the swap, his HPARK back or elsewhere. HS3.3e2a reads it; it
  changes no behaviour (TM-I1). Not here: the abandon's end (HS3.3e2b), the slot's moments (HS3.3e2e).
  (2) **His op's moment.** hs::Serve keeps t_op: the head's steady clock (now_ms, mt-serve.h's, the same clock as mt-block's) when
  a turn or a continue was queued, set with dr_set under its mutex; -1 before any. Only his Serve's is read; a decoy's is never.
  op_after(t_op, t_from, t) (pure): -1 when t_op < 0 or t_op < t_from (no op of his in this pause), else the whole ms t - t_op.
  (3) **The lines (the decoy's log only, CO-I9).** (i) At D_PROMPT's abandon and at D_FINISHING, after the baton is his (its
  give: nothing more in his way), a NEW line "DECOY <id>: the swap's times: its wait cut <c> ms after his op; the stop's
  acknowledgement <a> ms; HPARK out <h> ms; the swap <s> ms; the baton his <b> ms after his op (block-layer-spec 8q, HS3.3e2a)":
  c from his op to the decoy's thread's entry to the finishing (its wait's cut read), a the acknowledgement's wait (a first
  prompt's only; 0 at D_FINISHING), h from its end to HPARK out's return (a D_FINISHING's front rollback in it), s conv_swap_with's
  call, b from his op to the give. A refused HPARK out (the step waited for as HS3.3c1's) or a stall read first writes none.
  (ii) At a yield when his op is queued (dk_yield: a decoy's answer stopped by his op between its steps, or ended while his op
  waits), after the give, a NEW line "DECOY <id>: the yield's times: its answer's stop read <c> ms after his op; its end <e> ms
  (the step's finish, the votes' wait, its T_ENDCs and T_PARKs); the stop's acknowledgement and its checks <a> ms; HPARK out <h>
  ms; the baton his <b> ms after his op (block-layer-spec 8q, HS3.3e2a)": c from his op to the decoy Serve's t_stop (its first
  part "its answer's stop not his (read <c> ms before his op)" when its stop was its plan's or the gate's, read before his op), e
  from t_stop (or his op, the later) to the yield's entry, a from it to HPARK out's call. (iii) His pause's end: the line "his
  HPARK back, the same bytes (<N> ms in all)" gains ", <m> ms after his op" when op_after reads his op in this pause (its start
  unchanged: the cases read it). (iv) His op's taking: after his turn's or his continue's SERVE line, when a decoy is live and
  op_after reads his op in the pause that ended, a NEW line in the decoy's log "DECOY <id>: his op taken <x> ms after it was
  queued (block-layer-spec 8q, HS3.3e2a)". His first word's time after the taking is his own `words` event's ms (7z).
  (4) **Invariants.** TM-I1: nothing waits on a time read here: each is one read of the steady clock where the code already runs,
  t_op one atomic read; no lock is taken that was not, and every line is written after the give (no line in his way but (iii)'s
  and (iv)'s, which his thread wrote before as well (iii) or writes after his op's SERVE line (iv)). TM-I2: his log, his events
  and his error stream are unchanged (CO-I9: the cases' "nothing of the decoy in his log" holds).
  (5) **The selftest.** Its round 849 line: op_after gives -1 with t_op -1, -1 with t_op before the pause's start, 250 for an op
  at 1,000 read at 1,250 from a pause begun at 900, and 0 at the op's own moment.
  (6) **The cases (frame F, once each, their checks unchanged).** SX41a's result line gains the swap's times (c, a, h, s, b), his
  HPARK back after his op and his op's taking after it; SX41b's (a stall at his op: no swap line) his HPARK back after his op and
  his op's taking. Read, not judged: tests owed 313's ten passes judge his first words; what the times show goes to G.36 (y).
  (7) **The swap's parts (round 880; decision 270).** Round 849 read SX41a's swap at his op as HPARK out of the decoy's 63.87
  MB in 629 ms and his HPARK back in 413 ms (1.09 s of a 1.30 s cost to his first words). Decision 270: the swap is measured
  before it is changed; design 3.7's 250 ms stays the target; privacy-spec Z-I6's audit and HP-I1 stay whole. So each swap's
  parts are read first. hpark::out and hpark::back take a last argument, hpark::Times (nullptr by default: every other caller as
  before), and time each part with the steady clock, nothing else changed (TM-I1): out's the rollback (its saved copy dropped
  and each context's sequence cut at the place), the sizes, the room's read (free_ram_mb), the copy's buffer (its allocation),
  its lock (lock_region), the copy (llama_state_seq_get_data), then clear_all's three, each summed over the contexts: the
  sequences zeroed (llama_mt_zero_seq), emptied (llama_memory_seq_rm) and the scratch zeroed (llama_mt_zero_scratch: the
  output buffer, the kept graphs' inputs, every scheduler's compute buffers, the head's host copies); back's the set-back
  (llama_state_seq_set_data), the read-back check (HP-I1: each context's size, its check copy's buffer and lock, the read, the
  compare), the check copy wiped and unlocked, a failed set-back's clear_all (its three as out's), the saved copy wiped and
  unlocked (drop). The lines (the decoy's log only, CO-I9): the swap's times line (3) (i) and the yield's (3) (ii) gain "; HPARK
  out's parts: the rollback <r>, the sizes <z>, the room <f>, its buffer <a>, its lock <l>, the copy <c> (<mb> MB), the
  sequences zeroed <q>, emptied <e>, the scratch zeroed <s> ms" before their closing reference; his HPARK back's line (3) (iii)
  (its start unchanged) gains "; its parts: the set-back <b>, the read-back check <k>, its copy wiped <w>, the saved copy wiped
  <d> ms" (and "the contexts cleared <q>/<e>/<s> ms" after a failed set-back). Each figure in ms with one decimal. The selftest's
  round 880 line: Times' two strings for a known Times (pure). The cases: SX41a and SX41b once each in frame F and once each with
  the head on the card (test_exams.py's NEW --head-card: the head's process without CUDA_VISIBLE_DEVICES=-1 and with
  MT_BLOCK_HEAD_NGL=99, the members as before; run with LAB_MEM_CARD=1 and the card listing no other model process); their
  checks unchanged, their result lines carrying the parts. Read, not judged; the cut is the next round's design (decision 270's
  step 2), and if the bulk is neither the zeroing nor the check, the manager is told before any design.
  (8) **HPARK's locked buffers (round 881; decision 271): withdrawn by decision 274 (round 883's figures).** The copies'
  buffers kept by the process, each locked once (his saved copy, a decoy's, the check's; HPB-I1 to HPB-I3; the test switch
  MT_BLOCK_TEST_HPARK_POOL), were specified in round 881 and never built (tools\mt-block\patches\r881-block.py, v2.217, never
  applied; the full text in r881-spec.py and round 881's registration). Round 883 found that round 880's lock was
  lock_region's trim (9): on v2.218 HPARK out takes 49 ms (its lock 0.5), the read-back check 28 and the decoy's cost to his
  first words 0.14 s, under design 3.7's 250 ms. Decision 270's cut of the zeroing ((7)'s next round) is withdrawn with it
  (decision 274 (2)): the whole scratch stays zeroed (27.6 ms). `card`'s more_mb counts one buffer as before; HP-I3 unchanged.
  (9) **The lock that trimmed (round 883; decision 272).** Round 880's "its lock" (448 ms) and most of the read-back
  check (442-475 ms) were not VirtualLock: lock_region's raise set the working set's maximum from the process's own limits,
  so Windows trimmed the head at every lock and unlock (the check locks once a context and unlocks between). privacy-spec
  5.4's "The lock that trimmed" and Z-I8 hold the fault, its reach and the fix (mt-block v2.218 on v2.216; v2.217 is round
  881's, registered and not built). With the fix the read-back check's four parts are timed, on
  today's path (its buffer: the previous context's copy unlocked and wiped, the next one's allocated; its lock; the read;
  the compare), so (7)'s "the read-back check" gains them. The swap's parts are
  read again on v2.218 (SX41a and SX41b on the CPU head, then SX41a once with the head on the card, with no page-file
  trigger and memguard naming nothing); from the CPU head's figures decision 274 withdrew (8) and decision 270's cut.

  **HS3.3e2b, as specified (round 885; specified before its code, decided under decision 246):**
  (1) **Why, and what it is not.** HS3.3e1 (3) named it: a first prompt's abandon (D_PROMPT's, HS3.3e1 (b)) sent its T_ENDCs
  and T_PARKs at its catch-up, through the step loop's end in a later pause of his; design 3.3 and 3.7 end it at its last
  answer, on the I/O thread: the votes waited, T_ENDC, T_PARK with upto the prompt's end, a catch-up owed. Round 883's SX41a:
  the prompt answered 2.4 s after his op, its PARK at its catch-up in his pause 2, after his answer 2's end (6.7 s after its
  taking); its member held the prompt unparked meanwhile, and a decoy's T_ENDC and T_PARK must come at a real answer's timing
  (design 3.8: after the votes' wait of at most 2 s). Not here: the kept rows' room and D_PROMPT at the gate's closing
  (HS3.3e2c), a later turn's prompt (HS3.3e2d), the slot's moments (HS3.3e2e). D_FINISHING's step (not a prompt) is unchanged:
  its driver stops at its last answer as before.
  (2) **The end, on the I/O thread's windows.** At dk_finish, on the decoy's thread with its object live, fin keeps its
  answer's j (turn_n + 1 - hs_base), its first step (rec_ans) and upto, the prompt's end (s.pos0 + its rows: the place HPARK
  out parked its contexts at). When the last block's answer is in (fin.done), a prompt's driver keeps HS.fin_busy and goes on,
  each step in a window (the head's lock held, the decoy live in every engine), once a loop (at most 50 ms) and at each event
  of its sessions:
  (a) **Its votes.** Its answer used at once (Engine::use, as the step loop uses a block's answer when it comes: its votes
  judged as they arrive; the catch-up's own use of it changes nothing more). The wait ends as the step loop's end's (round
  286's): pe_votes(owing, outvoted, ms, gone) (pure): 2 at an outvote (dispute_eng: the answer used outvoted by a clear
  majority); 1 when no FOLLOWING session of the decoy owes an answer, 2 s after its last answer, or at once when its Serve's
  input is gone; else 0, it waits. An outvote: no T_ENDC, no T_PARK; the end is the catch-up's (its redo, then the step loop's
  own end, as before this part), its line "D_PROMPT's abandon: an outvote in its votes' wait (<v> ms after its last answer):
  no T_ENDC, no T_PARK; its catch-up's redo and end (block-layer-spec 8q, HS3.3e2b (2) (a))".
  (b) **Its commitment** (MT_BLOCK_EXAM_SHARE on, the decoy's Serve not closing). Its own parts are made by wit_prep: s from
  the system, c, the beacon's newest round (wit_ask: the test chain's file, or the node's control port with 2 s at most), its
  check, the form, n_vh, n_h (with the test backdate) and the wall time, as 8p (2.6) makes them. wit_prep reads no engine and
  takes no lock; the step loop's end (wit_commit) calls it on its own thread as before, and the abandon on a helper thread of
  its own, started from the window with j, hk, p1 = upto and the decoy's conv (E.conv: its engines' halves are live in the
  window) set, its result read in a later window by one atomic flag. Once made, the T_ENDCs go as wit_commit sends them, one
  loop for both (wit_send): each FOLLOWING session that said "wit" and whose last signed vote is of this answer (its step at
  least rec_ans, its place before upto), the test switches MT_BLOCK_TEST_SKIP_ENDC, _TWO_ENDC and _BAD_ENDC as there; t0 at
  the send; never drawn (a decoy never draws: design 3.2); s wiped at once; g_wh.cur the commitment (the parked pair's once
  the window closes: CO-I6, so its sessions' T_WITs are classed against it and acknowledged at once by their T_WACKs). Its
  EXAM line is wit_commit's, in the decoy's log. No random bytes: wit_commit's line, no T_ENDC; no helper thread: no T_ENDC,
  said in the end line. A commitment begun for j is the only one for j (3).
  (c) **Its parks** (MT_BLOCK_PARK_RAM not 0, no ring, D 1: the step loop's end's conditions). Each FOLLOWING session that
  said park and is not parked is told T_PARK with upto, each after its key's T_WACK or WIT_WAIT's end (wit_waits, 8p); his op
  does not cut it (nothing of his waits on the I/O thread: the step loop's end leaves the rest unparked at his op only because
  his thread would wait). When none waits: the step loop's PARK line ("PARK: <p> members told to park the conversation in
  their RAM (upto <u> positions) ..."), then "DECOY <id>: D_PROMPT's abandon: its end at the prompt's end, on the I/O thread
  <e> ms after its last answer: the votes' wait <v> ms; <what>; T_PARK (upto <u>) to <p> sessions; its catch-up owed, sending
  none (block-layer-spec 8q, HS3.3e2b)", <what> one of "its T_ENDCs of answer <j> to <n> members (the commitment made off the
  head's lock in <m> ms)", "no commitment (MT_BLOCK_EXAM_SHARE off)", "no commitment (its Serve closing)", "no T_ENDC: no
  random bytes from the system", "no T_ENDC: no helper thread (<why>)"; fin.ended; HS.fin_busy cleared.
  (3) **The catch-up sends none.** At its catch-up (dk_finish's wake in his pause, its slot) with fin.ended: wit_last_j is at
  least j (one commitment for one j: a redo's or a continue's end sends none, wit_commit's own rule), and the step loop's end
  of that step skips the votes' wait, wit_commit and its T_PARKs; its line "its catch-up in his pause <p>: ..." gains "; its
  votes' wait, T_ENDCs and T_PARKs were its prompt's end's: none here (HS3.3e2b)". Its next turn's place (used_p) must be
  upto: else "DECOY <id>: a bug: its catch-up's place <x> is not where its members were told to park (<u>) (block-layer-spec
  8q, HS3.3e2b (3), PE-I3)", CLOSED at its yield (its object live), never handed over. An outvote's catch-up (fin.ended
  false) ends as before this part.
  (4) **His pause.** His pause while the end runs: the decoy not run, as D_FINISHING's step still finishing, with "not run in
  his pause <p>: its prompt's end still running (its votes' wait, T_ENDCs and T_PARKs on the I/O thread; block-layer-spec 8q,
  HS3.3e2b (4))"; its catch-up at a later pause (design 3.3: D_PARKED, then D_CATCHUP at a later pause). His pause never
  waits for it. Its end is bounded: the votes' 2 s, the beacon's ask's 2 s, WIT_WAIT's 5 s.
  (5) **Failure cases.** A stall read during the end (HS.dr_stall, HS3.3d1 (k)): CLOSED at once as in D_FINISHING (its
  sessions told BYE), the stall's check first at every step of the driver. A session lost after the last answer: no close
  (the sessions' check is D_FINISHING's before its last answer); the others get theirs as at a real end; its replacement is
  HS3.3e4's. His close during the end: fin_clear ends it where it is (the helper's result dropped with its shared state); the
  decoy CLOSED at his close, as HS3.3e1 (b). A vote read after the wait that outvotes the answer: the catch-up's (its redo),
  as a real head's after its end; no second T_ENDC for j (3). A member that never acknowledges: its T_PARK at WIT_WAIT's end,
  as at a real end.
  (6) **Invariants.** PE-I1: a first prompt's abandon's T_ENDCs and T_PARKs are sent once, by the I/O thread's windows, after
  its last answer and its votes' wait, never at an outvote and never by its catch-up; one commitment for one j. PE-I2: no node
  ask, no read of the system's random bytes and no wait runs under the head's lock or on the I/O thread: wit_prep on its
  helper thread; a window reads one flag and sends. PE-I3: the place its members park at (upto) is HPARK out's and its
  catch-up's next turn's place (used_p). PE-I4: his log, his events and his error stream are unchanged; every line of the end
  is in the decoy's log (CO-I9; SX-I14).
  (7) **The selftest.** Its round 885 line: pe_votes waits while a session owes under 2 s, goes on when none owes, at 2 s or
  at once when the input is gone, and an outvote ends it whatever else holds.
  (8) **The cases (frame F, once each).** SX41a, its checks kept: its PARK line once (upto the prompt's positions), between
  "the prompt answered" and its end line, both before "its catch-up in his pause 2"; the end line's <what> "no commitment
  (MT_BLOCK_EXAM_SHARE off)"; its catch-up "none here". NEW SX41l: SX41a's frame with the exam's share (MT_BLOCK_EXAM_SHARE
  999:999:50:5000:4000, the case's beacon file and test chain, its evidence folder) in both its runs: the decoy's EXAM line of
  answer 1 once (T_ENDC to 1 member, none without a vote, none without "wit"), its member's T_WIT acknowledged (its T_WACK
  line), then the PARK line once (upto the prompt's positions), then the end line (its T_ENDCs of answer 1 to 1 member), all
  before "its catch-up in his pause 2"; its answers, its end, his events against the plain run's and nothing of the decoy in
  his log as SX41a's. SX41a's frame stays tests owed 313's (its timing rows); SX41l is SX41a's T_ENDC row. Its baseline:
  SX41l on v2.218 fails on its order (its T_ENDC and PARK after its catch-up). The neighbours once each: SX41b, SX41c, SX41d,
  SX25f, SX47f, SX15e, SX28a and SX6a (wit_commit's parts made one function).
  (9) **Named limits.** MT_BLOCK_CMP's wait for every member's answer (a lab switch) is not made in the end. The end comes
  before the catch-up's work on step 0 (the tail, the heads, its first word), which a real head does before the end of an
  answer stopped at its first step: a decoy's T_ENDC and T_PARK come earlier than such a real answer's by that work's time
  (read in the cases' lines, not hidden). The helper thread is detached, as answer 1's draw: a process ending while it asks
  drops it.
  **HS3.3e2c, as specified (round 886; specified before its code, decided under decision 246):**
  (1) **Why, and what it is not.** HS3.3e1 left two things to this part. The rows an abandoned prompt keeps for its catch-up
  were the I/O thread's ordinary answer rows: in RAM, not locked, no room read for them, where design 3.7 keeps them "in locked
  RAM (within more_mb)" and design 4 says what follows when they cannot be kept (the room, the lock): the decoy CLOSED at the
  prompt's end, resumed later by its record, counted (SX18's third part). And the gate closing during a first prompt's wait
  waited for its answer, where design 3.3 gives D_PROMPT the same edges at his op and at the gate's closing. Not here: a later
  turn's prompt (HS3.3e2d); the slot's moments (HS3.3e2e: the catch-up still runs at the decoy's next run in which the gate
  holds); a step in flight of D_STREAMING at the gate's closing ((10)).
  (2) **The kept rows: their room and their lock, at the abandon.** At (b) (HS3.3e1 (3): the last block's wait cut), on the
  decoy's thread with no lock held, before HPARK out: the catch-up's rows R are the prompt's positions x the model's width x 4
  bytes (one member's answer: the one the catch-up reads), one buffer for each of the step's messages. Their room: the device's
  free memory at least 3,072 MB + R (design 3.4 (4)'s rule, gate_free_rule; a reading that fails counts as no room). Their lock:
  each buffer allocated at its message's size, then locked (lock_region: Z-I8, a lock never trims). Kept: the line "D_PROMPT's
  abandon: its catch-up's rows: <R> MB (<n> positions in <c> buffers), the room read (<F> MB free, 3,072 MB kept + <R> MB),
  locked in RAM (block-layer-spec 8q, HS3.3e2c (2))". At the last block's answer, on the I/O thread, before that answer is used
  (HS3.3e2b (2) (a)), the answering member's rows of each message are copied into its buffer (no allocation there: the sizes
  are the messages') and the buffer takes the place of the I/O thread's own copy; the catch-up reads them where it read the
  copy. Rows of another size than their message's (a bug): not kept, (3)'s end, "its answer's rows not the prompt's (a bug)".
  A buffer's lock is released once (KR-I2): when its last holder drops it, or at its decoy's end, whichever is first; its
  bytes are zeroed then.
  (3) **Not kept: CLOSED at the prompt's end (design 4).** No room, no lock, or the NEW test switch MT_BLOCK_TEST_KEEP_FAIL
  (T class; read at a first prompt's abandon only: 1 the room refused, 2 the lock refused; another value unused, said once in
  the decoy's log; its audit row in release-profile-spec the manager's): the line "D_PROMPT's abandon: its catch-up's rows not
  kept: <why>: its contexts cleared, not parked; CLOSED at its prompt's end (design 4; block-layer-spec 8q, HS3.3e2c (3))",
  <why> one of "the room (<F> MB free, under 3,072 MB kept + <R> MB)", "the room (the free memory unread)", "the lock (<the
  lock's words>)", "the room (MT_BLOCK_TEST_KEEP_FAIL=1, a test switch)", "the lock (MT_BLOCK_TEST_KEEP_FAIL=2, a test
  switch)". No HPARK out: every decoy context is zeroed and emptied (no copy is made where the room is short, KR-I3). The
  abandon goes on as (b): the swap, his op served; its line says "its <k> contexts cleared, not parked (its catch-up's rows not
  kept)" where it said HPARK out. Its end on the I/O thread runs as HS3.3e2b (2)'s, its votes' wait and its commitment
  included (its answer ended at the prompt's end without a code: SX-I7), but sends no T_PARK: each session, once its key's
  T_WACK came or WIT_WAIT passed (as a T_PARK waits), is told BYE, nothing being left to catch up; then the end line
  "D_PROMPT's abandon: its end at the prompt's end, on the I/O thread <t> ms after its last answer: the votes' wait <v> ms;
  <what>; no T_PARK: BYE to <s> sessions, its catch-up's rows not kept (<why>): CLOSED (block-layer-spec 8q, HS3.3e2c (3))",
  and the decoy's end "CLOSED: its catch-up's rows not kept at its prompt's end (<why>; its resume by its record is HS3.4's)".
  An outvote in its votes' wait: no T_ENDC (HS3.3e2b (2) (a)), BYE at once, the same end. At his next pause its thread wakes
  and ends (no HPARK back: nothing was parked); his close first: HS3.3e1's "CLOSED: his close, in its prompt's abandon".
  Counted: at his close, his log's NEW line, once and only when there was one: "EXAM DECOY: <n> prompts' catch-up rows not
  kept (the room <a>, the lock <b>): those decoys CLOSED at their prompt's end (block-layer-spec 8q, HS3.3e2c (3))". A drawn
  decoy's pending entry goes as any joined decoy's (moved to its folder; its resume HS3.4's).
  (4) **The gate's closing in D_PROMPT, no op of his (design 3.3).** A first prompt's two reads of his op read the gate too
  (design 3.4, as JOINING reads it), his close and his op first. (a) At the hand-over (HS3.3e1 (2)): closed, nothing is handed
  over, its end "PENDING: its prompt not sent: the gate: <why>" (a drawn decoy; PENDING again with its plan) or "CLOSED: its
  prompt not sent: the gate: <why>" (the forced one), as JOINING's end. In its wait at a block: every 50 ms at most, the head's
  lock released for the read and taken again (GATE-I2: no lock across the gate's read; as a condition wait releases it).
  (b) At the last block: the abandon as at his op, its line "D_PROMPT's abandon at block <b>, the prompt (<n> positions): the
  gate closed (<why>) while member <m> works (its deadline in <d> ms); ..." (the rest as his op's), its kept rows as (2) and
  (3), its end on the I/O thread as HS3.3e2b's, its catch-up at the decoy's next run in which the gate holds (design 3.7's
  moment (d) as HS3.3e1 built it). (c) At a block before the last: a stall at once, as at his op (design 3.3: the gate's
  closing with a forward due), its end "CLOSED: a stall at the gate's closing: block <b+1> owed the prompt's rows (a forward
  block <b>'s answer makes due; the gate: <why>; design 3.3; block-layer-spec 8q, HS3.3e2c (4))", its stall mark set, its
  sessions told BYE. At the gate's closing nothing of the I/O thread stops and nothing is dropped (the drop and the hold are
  his op's: design 2.6, 3.7): a prompt message being written goes whole, so (b) finds none cut or owed. His op or his close
  after a gate's abandon are as after his op's (HS3.3e1 (3)).
  (5) **The mend: an ended decoy's parked copy.** dk_end wipes and unlocks the decoy's parked copy (hpark::drop) when it holds
  one: a decoy that ended after HPARK out without HPARK back (his close in an abandon or in D_FINISHING, a stall at D_FINISHING's
  wake, a member lost, a slot mismatch) kept it, locked, until the process's end (v2.196-v2.219). Its line, only then: "DECOY
  <id>: its parked copy wiped and unlocked at its end (<mb> MB; block-layer-spec 8q, HS3.3e2c (5))".
  (6) **Unchanged.** His op's abandon, its stop, its stall and its lines; HS3.3e2b's end and its lines when the rows are kept;
  D_FINISHING; the gate's reads elsewhere (JOINING, between steps, his pauses); his log, his events and his error stream but
  (3)'s count line.
  (7) **Invariants.** KR-I1: a catch-up runs only on rows kept in locked RAM whose room was read at the abandon; else no
  catch-up: the decoy CLOSED at its prompt's end after its commitment (SX-I15's catch-up half). KR-I2: each kept buffer's lock
  is released exactly once, at its last holder's drop or at its decoy's end, and its bytes zeroed. KR-I3: a decoy whose rows
  are not kept parks no context. GC-I1: the gate's closing during a first prompt's wait ends it as his op does at the same
  moment ((a), (b), (c)), the gate read without the head's lock. GC-I2: the gate's closing stops nothing of the I/O thread and
  drops nothing. HP-I7: no ended decoy holds a parked copy.
  (8) **The selftest.** Its round 886 line: keep_rule (pure) keeps at 3,072 MB + R free and refuses under it, refuses an
  unread figure, and the switch's 1 and 2 refuse whatever is free; a kept buffer of 1 MB locked, released twice, unlocks once
  (its flag) and holds zeros after.
  (9) **The cases (frame F, the head on the CPU; once each).** NEW SX18c: SX41a's frame with MT_BLOCK_TEST_KEEP_FAIL=1: the
  rows' line "not kept: the room (MT_BLOCK_TEST_KEEP_FAIL=1, a test switch)" before the abandon's line, which says "cleared,
  not parked"; the end line "no T_PARK: BYE to 1 sessions"; no PARK line, no catch-up; its end "CLOSED: its catch-up's rows
  not kept at its prompt's end (the room"; his log's count line (1, the room 1, the lock 0); his events equal to the plain
  run's; no other line of the decoy in his log; exit 0. NEW SX18d: the same with MT_BLOCK_TEST_KEEP_FAIL=2 (the lock; the count
  line's lock 1). SX41a and SX41l: the rows' line "locked in RAM" once, before the abandon's line; their other checks kept.
  NEW SX41g: SX41a's frame with MT_BLOCK_OFFER and no op of his during the prompt: one second after "JOINING done" the offer's
  stop_why battery; its gate line; "D_PROMPT's abandon at block 1, the prompt (<n> positions): the gate closed (the offer:
  battery"; the rows locked; the PARK line (upto <n>) and the end line before "the gate holds again"; then the offer cleared and
  his turn 2; its catch-up in his pause 2, its answer 1 stopped there; no stall; his events equal to the plain run's (the same
  offer and its writes, no decoy). NEW SX41m: SX41c's frame (MT_BLOCK_TEST_PROMPT_HOLD_MS=4000) with the offer's battery one
  second after "JOINING done" and no op of his: "CLOSED: its prompt not sent: the gate: the offer: battery", no DROP line, no
  stall. NEW SX41n: SX41b's frame (two blocks, block 1's prompt answer held) with the offer's battery one second after "JOINING
  done" and no op of his: "CLOSED: a stall at the gate's closing: block 2 owed the prompt's rows". The neighbours once each:
  SX41b, SX41c, SX41d, SX44e, SX44f, SX25f, SX47f, SX15e and SX28a.
  (10) **Named limits.** A checker's answer rows of the prompt (a block of two members) stay the I/O thread's ordinary copy,
  unlocked and outside the room, until the catch-up's next step, as every answer's (more_mb counts one member's rows). A step
  in flight of D_STREAMING at the gate's closing is still waited for and then parked by the stop between steps (HS3.3c3a), not
  by D_FINISHING (design 3.3's edge; its wait is one step's deadline). A decoy CLOSED at its prompt's end is resumed by its
  record only once HS3.4 builds the resume.
  **A retired decoy's release (RD), as specified (round 888; specified before its code, the manager's go after
  round 887's read; privacy-spec P2 and the drive rule, 16 Nov):**
  (1) **Why.** Round 887 read five drawn decoys in one process (SX46a's frame): the head's private bytes rose 3.93 MB with each
  decoy retired and nothing of it was freed until his close (0.09 MB a pause with no decoy), about twice each decoy's rows by its
  STEPTIME lines. A retired decoy (run_head's dk_old, round 786: kept so that its sink stays open, CO-I9) kept its whole
  conversation object: each engine half's log (every message's input rows from its prompt on, which a live conversation keeps for
  a joiner's catch-up), its used answers' rows of its last steps and its other fields; and its sessions (parked in their
  members' RAM after D_DONE, or GONE) kept their input buffer at the size of their largest message (a message's body is read
  into a buffer sized at its header, whose capacity stays; gone() empties a session's queues and kept rows, not that buffer). A process retires at most one decoy a pause, with no end to their number: at a width of 5,120 and a turn of 1,000
  positions, tens of MB a decoy a block. The drive rule forbids a growth that can push pages to the page file. P2 is not at stake
  (a decoy's rows are its made-up text's, and mt-block writes none of them to a disk), but their pages are the process's.
  (2) **The release.** At a drawn decoy's retirement (dk_retire, his thread: its thread joined, its record written), before its
  RECORDED line, under the head's lock: (a) when the I/O thread's finishing does not name it (HS.fin_on false, or HS.fin_co
  another conversation's), its conversation object is moved out and its place takes a value-initialized object (no engine half,
  every field its start value); (b) each of its sessions (its conversation's number, in each block's lists, live, parked or
  GONE) that is not inside a message's body gives back its input buffer and its early answers (emptied, their capacity freed:
  the I/O thread reads under the same lock, and its next header sizes the buffer again); one inside a body keeps them, counted
  (the buffer is the message's); every one of its sessions gives back its kept answer rows (round 910: RD amended); (c) its texts and its ends (written in its record) are emptied. Then, with
  no lock held, the moved-out object is destroyed: every buffer it alone held is freed; a row buffer another holder still shares
  lives until that holder drops it (a GONE session's queues are empty; a parked
  session's queue lets a message's rows go once it is written). Freed, not zeroed ((6)). Its line, in the decoy's log (its sink
  still open): "DECOY <id>: released at its retirement: its conversation object (<r> MB of rows: <m> messages' input rows and
  <u> used answers' rows in <b> blocks) and <s> sessions' input buffers (<i> MB) and kept answer rows (<k> MB)[; <g> sessions
  inside a message keep their input buffers]
  (block-layer-spec 8q, RD (2))". When the finishing still names it (no path reaches it: a bug), "DECOY <id>: its conversation
  object kept at its retirement: the I/O thread's finishing still names it (block-layer-spec 8q, RD (2))", the object kept until
  run_head's end as before, (b) and (c) done. What stays in dk_old until run_head's end: its id, its conversation's number and its
  sink (CO-I9), its Serve, its joined thread's object and its plan's figures.
  (3) **The decoy log's words (round 886's result, (i)).** The I/O thread's line at the last answer of a first prompt's abandon
  ends "its rows kept for its catch-up (block-layer-spec 8q, HS3.3e1 (b))" only when the rows are kept; else "its rows not kept
  (<why>): no catch-up, its end at the prompt's end (block-layer-spec 8q, HS3.3e2c (3))".
  (4) **Unchanged.** The forced decoy (MT_BLOCK_TEST_DECOY: one a process, never retired) keeps its object until run_head's end
  as before (one decoy: no growth); every other line; his log, his events and his error stream.
  (5) **Invariants.** RD-I1: a retired decoy holds no row of its conversation and no buffer of its object, and its sessions hold
  no input buffer outside a message being read and no kept answer rows (round 910): what a process keeps for each retired decoy is a small fixed part (its id, its number, its sink, its
  Serve, its plan's figures), not its rows. RD-I2: the release moves under the head's lock and frees with none held.
  (6) **Named limits.** The freed rows are not zeroed (a decoy's made-up text's; KR-I2's zeroing is the locked kept buffers').
  A GONE session of his own conversation keeps its input buffer at its largest message's size until run_head's end (a session
  a member lost; network-open-items G.36). The decoy's working set beyond more_mb's figure (round 887) is the next round's read.
  (7) **The selftest.** Its round 888 line: conv_rows_mb (pure) counts two engine halves, a log of two messages of 3 rows each
  at a width of 2,048 and one used answer of 1 row: 0.0547 MB, 2 messages, 1 used answer; the halves' release (a swap with an
  empty list) frees a message's rows (a weak pointer to them expires) and leaves 0 MB.
  (8) **The cases (frame F, the head on the CPU; once each).** NEW SX46g: SX46a's frame with three pending entries (copies of
  one, distinct by their c, the oldest first) and four turns of his, each pause held until its decoy's release line: each
  decoy D_DONE, its "released at its retirement" line once, before its RECORDED line, its rows at least its STEPTIME rows x the
  width x 4 bytes, its sessions' input buffers 1 session, none inside a message; the head's private bytes at the third decoy's
  release at most 2 MB above the first's (1 MB a decoy; round 887: 3.93 MB); his ends done, exit 0. SX46d: the release line in
  each of its two decoys' logs (the first ended at JOINING: 0 messages). SX18c: the I/O thread's line "its rows not kept (the
  room (MT_BLOCK_TEST_KEEP_FAIL=1, a test switch)): no catch-up". The neighbours once each: SX46a, SX41a, SX41d, SX25f, SX47f,
  SX28a and SX15e.
  **RD amended (round 910; specified before its code, the manager's yes after round 888's result):** (1) **Why.** Round 888's
  SX46g: 1.19 MB a decoy left of round 887's 4.40 after the release. A retired decoy's sessions stay parked in their members' RAM
  after D_DONE (until the member's release or the host's close), so they are not GONE, and they keep their kept answer rows
  (HMem::rows_kept, the answers to its messages the head keeps for the step loop and the comparisons): the trim at the oldest
  step in flight runs over the live list (ms) only, not the parked one (ms_pk), and gone() is never reached while they are
  parked. (2) **The rule.** At (2)(b), under the same lock, every one of its sessions (live, parked or GONE, inside a message's
  body or not) gives back its kept answer rows: emptied; a row buffer the decoy's engine halves still share (used_rows) is freed
  with them at (2)'s destroy. Nothing reads a retired conversation's answers: its engine halves are gone, its step loop ended, and
  an answer of it arriving late is kept as any session's and named in (4). The rows, and the input buffers and early answers that
  round 888 freed under the lock (against RD-I2: mended here), move out under the lock and are freed after it with the object.
  The line gains "and kept answer rows (<k> MB)" (their floats x 4 bytes, before the release; a buffer the used answers share is
  counted in both). (3) **Invariants.** RD-I1 as amended above; RD-I2 now holds for every session's rows and buffers too.
  (4) **Named.** An answer of a retired decoy's parked session arriving after its release (none: its messages were
  all answered before D_DONE) would be kept until the session's end. (5) **The selftest.** Its round 910 line: rows_kept_mb (pure)
  counts a session's kept rows (two answers of 3 and 1 rows at a width of 2,048: 0.03125 MB) and a clear leaves 0. (6) **The
  cases.** SX46g again, its bound unchanged (the head's private bytes at the third release at most 2 MB above the first's), each
  release line naming its kept answer rows above 0 MB; SX46d (the first decoy's 0.00 MB), SX18c; the neighbours SX46a, SX41a and
  SX41d.
  **HS3.3e2d, as specified (round 916; specified before its code, decided under decision 246; its code after the release lane's
  round 936):**
  (1) **Why, and what it is not.** Decision 256 (2): a later turn's first step goes through D_PROMPT's path (design 3.3: D_TURN to
  D_PROMPT to D_CATCHUP to D_STREAMING), its rows a prompt's, its cut a stall. Until this part's code such a step is waited for
  whole at his op (HS3.3e1 (5): D_FINISHING's cut leaves out a step with `turn`), so his first words wait for the decoy's turn's
  answers, up to their deadline, where design 3.7 serves him at once. This part reads a later turn's prompt through HS3.3e1's
  three ways, at his op and at the gate's closing, and says how a decoy goes on after a catch-up. Not here: the slot's moments
  (HS3.3e2e: a catch-up still runs at the decoy's next run in which the gate holds); G.36 (w) (HS3.3e2f); a stall's retirement of
  its project and opening (HS3.3e3); the head part's pieces ((14)).
  (2) **Where.** A later turn's prompt: the step with `turn` past step 0, not a replay; its rows the answer's last word when it
  was written, then the turn's tokens (chain-spec 19.4). With the lab's template it is longer than 8 positions whatever its text
  (its marks: the answer's end, the user's opening and close, the assistant's opening and its empty thought); one of 8 or fewer
  would still go this way (decision 256 (2): a turn's rows are a prompt's, never a D_STREAMING step's). NEW pr_kind (pure): 0 an
  answer's step (D_STREAMING's) or a replayed step, 1 a first prompt (step 0), 2 a later turn's prompt. What HS3.3e1 (b) and (c),
  HS3.3e2a-c and RD say of a first prompt's wait, abandon, kept rows, end and catch-up holds for kind 2 from this part's code on,
  in the words of (4); where this part says otherwise ((3), (8)) it replaces them for kind 2.
  (3) **(a) Nothing of it sent: the turn owed (decision 288 (1)).** At the hand-over (HS3.3e1 (2)'s read: his close, his op and his op's stop flag
  under the head's lock; the gate after them without it, HS3.3e2c (4) (a)), a later turn's prompt with any of them hands nothing
  over. Its members hold its conversation up to its last answer's end (told T_PARK there where parks are on), so it does not end
  as JOINING's end (design 3.3: D_TURN at his op or the gate goes to D_PARKED, nothing sent). (i) **His op or the gate:** its
  thread parks holding the step: HPARK out of every decoy context at the turn prompt's end (its front's work kept whole, as
  (b)'s), the step's messages kept with it (computed once, never handed over), its object out, his in, the baton his; D_PARKED
  with its turn owed. Nothing is sent: no message of the turn, no BYE, no T_PARK (its members were told at its answer's end, where
  parks are on). Its line: "DECOY <id>: its turn <N>'s prompt not sent: <his op | the gate: <why>>; its <m> messages (<n>
  positions from <p0>) kept with its step, never handed over; HPARK out its <c> contexts at the turn prompt's end (<mb> MB); its
  object out, his in, the baton his; D_PARKED, its turn owed (block-layer-spec 8q, HS3.3e2d (a))". HPARK out refused: every decoy
  context zeroed and emptied, "CLOSED: its HPARK out refused at its turn <N>'s prompt: <why> (nothing of the turn sent: not a
  stall)", its sessions told BYE. (ii) **Its next run:** the forced decoy at its next pause (no plan op: its thread woken inside
  its step, as a slot's wake); a drawn decoy at a pause where the gate holds and its turn N's turn fit and stall fit hold, read as
  for that turn from the pause's start, its line "woken in his pause <p> at second <s> (the turn fit: ...; the stall fit: ...):
  its turn <N>'s prompt owed". Woken: HPARK back (failed: CLOSED as dk_wake's, not a stall), its stall mark read (none can be set:
  nothing was sent), then the hand-over's read again. Nothing of his: the kept messages handed over as computed, "DECOY <id>: its
  turn <N>'s prompt handed over in his pause <p>: HPARK back, the same bytes; its <m> messages as computed (block-layer-spec 8q,
  HS3.3e2d (a))", then its wait as any prompt's ((4), (5)); his op or the gate again: (i) again (each time a pause of his; never a
  stall). The step's own time (its STEPTIME line, its first word's figure) counts from its hand-over. (iii) **His close** at the
  read: "CLOSED: his close, its turn <N>'s prompt not sent (no row of it written to any member: not a stall; block-layer-spec 8q,
  HS3.3e2d (a))"; while the turn is owed, the same with "owed" for "not sent"; its sessions told BYE as at any close of his. A
  message handed over before his op but not begun at the stop stays owed, a stall (HS3.3e1 (2)'s named window).
  (4) **(b) The abandon.** His op or the gate's closing cuts a later turn's prompt's wait as a first prompt's (HS3.3e1 (3), the
  stop's acknowledgement first; HS3.3e2c (4) (b), the gate read every 50 ms without the lock). At the last block: D_FINISHING's
  frame with HS3.3e1 (b)'s three differences; the kept rows' room and lock as HS3.3e2c (2) (the turn's positions x the width x 4
  bytes), or not kept and CLOSED at its turn prompt's end as HS3.3e2c (3); its end on the I/O thread as HS3.3e2b (2): its votes'
  wait, the commitment of its answer's j (turn_n + 1 - hs_base; its first step the turn's), T_PARK with upto its turn prompt's end
  (the step's pos0 plus its rows: HPARK out's place, PE-I3). Its catch-up at its next run in which the gate holds: HPARK back, the
  turn's step resolved on the last block's kept answer (the tail, the heads and MTP, its answer N's first word), its answer
  stopped at that step, sending none (HS3.3e2b (3)). The lines are HS3.3e1's, HS3.3e2a's, HS3.3e2b's and HS3.3e2c's with "its turn
  <N>'s prompt (<n> positions from <p0>)" where a first prompt's say "the prompt (<n> positions)", "its turn prompt's end" where
  they say "its prompt's end" or "the prompt's end", HS3.3e2d (b) added to the abandon line's references, and the catch-up's "its
  catch-up in his pause <p>: HPARK back, the same bytes; its turn <N>'s prompt's front kept (no rollback, nothing computed again);
  step <k> resolved on <who>'s kept answer: the tail, the heads and MTP, its answer <N>'s first word; its answer stops at this
  step (block-layer-spec 8q, HS3.3e2d (b), PR-I3)"; a first prompt's lines stay byte for byte. His close before the catch-up:
  "CLOSED: his close, in its turn <N>'s prompt's abandon (its catch-up not run)".
  (5) **(c) A forward due.** His op or the gate's closing while a block before the last works on a later turn's prompt: a stall at
  once, as HS3.3e1 (4) and HS3.3e2c (4) (c): "CLOSED: a stall at his op: block <b+1> owed its turn <N>'s prompt's rows (a forward
  block <b>'s answer makes due; design 3.3; block-layer-spec 8q, HS3.3e2d (c))", at the gate "CLOSED: a stall at the gate's
  closing: block <b+1> owed its turn <N>'s prompt's rows (a forward block <b>'s answer makes due; the gate: <why>; design 3.3;
  block-layer-spec 8q, HS3.3e2d (c))"; its stall mark set, its sessions told BYE; its project's and opening's retirement HS3.3e3's
  (named, as HS3.3e1's).
  (6) **D_CATCHUP's turn after a cut.** A catch-up, a first prompt's or a later turn's, stops its answer at its prompt's step: a
  cut, not its planned stop. Its next op is drawn as after any cut (8q c3b2a (6): a drawn decoy's continue by his `s cont` share,
  else its next turn after its gap; the forced decoy's continue of 24 less its words) and goes on from upto, nothing of the prompt
  computed or sent again: a continue's first step at upto feeds the word the catch-up chose (with MTP's guesses as after any
  stop); a next turn's step at upto begins with that word (its turn_ut 1). Its members, told T_PARK upto at its prompt's end, get
  its next message at upto (PE-I3). This is the step loop's own path after a stop (no new code); (13)'s SX41h and SX41q compare it
  with an uninterrupted decoy's.
  (7) **RESUMING (design 3.3): specified, its code HS3.4's.** A decoy resumed from its record (RESUME_PREP, then RESUMING: new
  sessions, its record replayed ahead, then its next turn's prompt) sends its replay's messages as a prompt's. His op or the
  gate's closing there is read as at a later turn's prompt: (a) nothing of the replay handed over: its new sessions told BYE as a
  JOINING end (no row sent), RESUME_PENDING again; (b) every replay message to every block written whole: the replay ends on the
  I/O thread at its last answer as an answer's end (HS3.3e2b (2): its votes' wait, T_PARK upto the replay's end; its commitment's
  rule HS3.4's with the replay's), and the decoy parks with its next turn's prompt owed, as (3); once that prompt is handed over
  it is (4)'s and (5)'s; (c) a block owed a replay message's or a forward's rows: a stall, as (5). No decoy is resumed before
  HS3.4 builds its resume (HS3.3e2c (3): "its resume by its record is HS3.4's"), so RESUMING's code and its cases come with it
  (SX11's mid-RESUMING in frame R; its frame-F case HS3.4's). Decision 288 (2): hs-o3-design's HS3.4 row names it.
  (8) **The test switches, widened** (each T class: check_profile refuses it in a release profile; their audit rows the release
  lane's). (i) MT_BLOCK_TEST_PROMPT_HOLD_MS=N[:K]: K (1 to 99) the decoy's turn whose prompt is held (1, its first, the default:
  HS3.3e1 (2) unchanged; 2 its second turn's); read by the decoy's thread at each prompt's hand-over, a first or a later turn's,
  once a prompt (not again after a park); anything else unused, said once in the decoy's log. (ii)
  MT_BLOCK_TEST_ANSWER_DELAY_MS=MS[:N[:K]] gains MS:N:pK (K 1 or more): only the answer to the session's K-th message of more than
  8 rows is held (a decoy's first prompt 1 and its second turn's 2, when each is one message of 512 rows or fewer); read by the
  member at each answer, as before. (iii) MT_BLOCK_TEST_KEEP_FAIL: read at a later turn's prompt's abandon too (HS3.3e2c (3)'s "a
  first prompt's abandon only" becomes "a prompt's abandon"). (iv) MT_BLOCK_TEST_DUMP_ROWS=PATH: a member appends each answer's
  rows (the message's id and rows count, 4 bytes each, then the rows) from its head's star sessions too, not only from the ring's
  (SK1); read by the member at each answer.
  (9) **The conversation's hash (the decoy's log only; decision 288 (4): always written, no switch).** At each of a decoy's answers' ends (its yield, after its "answer <N>:
  ..." line; a last answer's before its D_DONE or its break) a NEW line "DECOY <id>: its conversation at answer <N>'s end: <t>
  tokens, their hash <h> (BLAKE2b-64 of its tokens as 4-byte little-endian ids; block-layer-spec 8q, HS3.3e2d (9))", over every
  token of its conversation so far (its prompt's, its turns' and its answers' words), h in 16 hex digits. NEW conv_hash (pure).
  Written always: it names no word and no row (the record already holds the decoy's turns' texts), and costs one hash of at most
  the context's tokens an answer.
  (10) **Unchanged.** A first prompt's three ways and their lines; his op's drop, its stop and its hold; D_STREAMING's and
  D_FINISHING's steps; the drawn decoy's plan, its fits for a turn not owed and its continues; every other line; his log, his
  events and his error stream.
  (11) **Invariants.** PR-I1 to PR-I5 hold for a later turn's prompt (kind 2) as for a first prompt: no row of it written, never a
  stall (PR-I1); his op served without waiting for its answers (PR-I2; a refused HPARK out at (b) excepted, as HS3.3c1's); no step
  before its catch-up resolved the turn's step (PR-I3); no prompt row written during his answer (PR-I4); the catch-up's first word
  is an uninterrupted decoy's at that step (PR-I5). NEW LT-I1: a turn's prompt not handed over at his op or the gate is handed
  over whole at its decoy's next run, as computed, or never (his close, a refused HPARK, its end); its members get no message of
  it before then and no BYE for it. LT-I2: a drawn decoy's owed turn is handed over only where that turn's turn fit and stall fit
  hold, as a turn's first send. LT-I3: a decoy holds at most one of a turn's kept messages and a catch-up's kept rows at a time (a
  catch-up is resolved before any later step: PR-I3), so more_mb's one kept-rows term counts either. GC-I1 holds for a later
  turn's prompt with (a)'s park in place of JOINING's end.
  (12) **The selftest.** Its line (the code round's): pr_kind gives 1 for step 0, 2 for a later turn's step, 0 for an answer's
  step and for a replayed one; answer_delay_parse reads "3000:2:p2" and refuses "3000:2:p0" and "3000:2:px", and with it the hold
  falls on the second message of more than 8 rows only; NEW prompt_hold_parse (pure) reads "4000" (K 1) and "4000:2" and refuses
  "4000:0", "4000:100" and "4000:x"; conv_hash of the tokens 1, 2 and 3 gives its fixed value (written in the line) and of no
  token BLAKE2b-64 of nothing.
  (13) **The cases (frame F: fake members, the mini on the CPU; once each).** Where a case compares its decoy's hash lines with a
  reference (the same frame, switches and seed, no op of his during the decoy's prompts; one reference run may serve SX41h, SX41i
  and SX41q), both run with MT_BLOCK_MTP 0, every step then one row: the fake member's rows hash their message's row count, so a
  reference with guesses could differ by their count alone, not by a fault. His events are compared with a plain run's (no decoy,
  the same turns and switches). NEW SX41h: one block of one member, its answer to the decoy's second prompt held 3 s
  (MT_BLOCK_TEST_ANSWER_DELAY_MS=3000:2:p2); his T1, the decoy's answer 1 done in pause 1; his T2; one second after "its turn 2"
  his T3: "D_PROMPT's abandon at block 1, its turn 2's prompt", its rows locked, its PARK line (upto the abandon line's p0 + n)
  and its end line before its catch-up; the catch-up in pause 3, its answer 2 stopped after 1 word; his T4: its continue in pause
  4, then D_DONE; its last hash line equal to the reference's at answer 2's end; his first words of T3 before the I/O thread's
  line of the held answer (an order with a 3 s margin: a timing check, its ten passes on the night list); his events equal;
  nothing of the decoy in his log; exit 0. Its baseline on v2.227 (no pK there: its hold from the turn's prompt's message on, that
  message's number read in the reference's observe file): no abandon line, his first words of T3 after the held answer. NEW SX41i:
  SX41h's frame with no answer held and MT_BLOCK_TEST_PROMPT_HOLD_MS=4000:2, his T3 one second after "its turn 2": "its turn 2's
  prompt not sent: his op" and "D_PARKED, its turn owed", no DROP line, no stall; in pause 3 "its turn 2's prompt handed over in
  his pause 3", answer 2 whole; at the member (MT_BLOCK_OBSERVE) the decoy's session's STEP of the turn's prompt once, at the "not
  sent" line's p0 with its n rows, and nothing of that session between answer 1's T_PARK and it; its hash at answer 2's end equal
  to the reference's; his events equal. NEW SX41j: SX41b's frame (two blocks of one member each), block 1's answer to the decoy's
  second prompt held (3000:2:p2), his T3 one second after "its turn 2": "CLOSED: a stall at his op: block 2 owed its turn 2's
  prompt's rows"; his events equal. NEW SX41o: SX41h's frame with MT_BLOCK_OFFER and no op of his during the turn: one second
  after "its turn 2" the offer's battery: "D_PROMPT's abandon at block 1, its turn 2's prompt (<n> positions from <p0>): the gate
  closed (the offer: battery"; the rows locked; its PARK and end lines before "the gate holds again"; then the offer cleared, his
  T3, its catch-up in pause 3; no stall; his events equal to the plain run's with the same offer and its writes. NEW SX41p:
  SX41i's frame with the offer's battery one second after "its turn 2" in place of his T3: "its turn 2's prompt not sent: the
  gate: the offer: battery" and "D_PARKED, its turn owed"; his close while the offer keeps the gate closed: "CLOSED: his close,
  its turn 2's prompt owed", no stall, no STEP of the turn at the member, its sessions told BYE; exit 0. NEW SX41q: SX41a's frame
  (his T2 during its first prompt, its catch-up in pause 2) with his T3 and T4: its continue in pause 3, its turn 2 in pause 4
  ((6): a continue and a turn after a catch-up); its last hash lines at answers 1's and 2's ends equal to the reference's; his
  events equal. NEW SX46h: SX46a's frame (a drawn decoy from a pending entry, its plan of two turns or more) with
  MT_BLOCK_TEST_PROMPT_HOLD_MS=4000:2 and his op one second after its "its turn 2": "its turn 2's prompt not sent: his op" and
  "D_PARKED, its turn owed"; at a later pause "woken in his pause <p> at second <s> (the turn fit ...; the stall fit ...): its
  turn 2's prompt owed", then "handed over"; no stall; his events equal to its plain run's. NEW SX18e: SX41h's frame with
  MT_BLOCK_TEST_KEEP_FAIL=1: its turn 2's rows "not kept: the room (MT_BLOCK_TEST_KEEP_FAIL=1, a test switch)", "cleared, not
  parked", the end line's "no T_PARK: BYE to 1 sessions", "CLOSED: its catch-up's rows not kept at its turn prompt's end"; his
  log's count line (1, the room 1, the lock 0); exit 0. NEW SX13a (SX13's catch-up row): SX41h's frame with the member's
  MT_BLOCK_TEST_DUMP_ROWS (its file in the case's folder): no 64-byte run of any dumped answer row of the decoy's session (each
  row's first, middle and last 64 bytes) in any other file under the case's folders (the decoy's log, record and evidence, his log
  and events, the figures, the member's own logs): no file holds a catch-up's kept rows. The neighbours once each: SX41a, SX41b,
  SX41c, SX41d, SX41g, SX41l, SX41m, SX41n, SX18c, SX46a, SX25f, SX15e and SX28a. SX12 (tests owed 276: frame R, a turn after a
  cut) goes to the night list once this part is built.
  (14) **Named limits.** The turn's head part is computed whole in its step before the hand-over's read, as a first prompt's
  (HS3.3e1 (2)): his op waits that computation (one llama call for a turn of 512 positions or fewer); design 3.7's head part in
  pieces with his op read between them (STARTING's and D_TURN's; 8q c3b2a named them HS3.3e's) is HS3.3e2g's (decision
  288 (3); network-open-items G.36 (ad) until it is built). The turn's kept messages are its step's rows in RAM, not locked, as every message's rows in the
  engines' logs (their size within more_mb by LT-I3). RESUMING's code is HS3.4's ((7)). A member lost while its turn is owed is
  read at its hand-over as at any step's send today (its replacement under the stall fit is HS3.3e4's). A stall's retirement of
  its project and opening is HS3.3e3's. SX11's mid-D_PROMPT of a later turn's prompt and SX12 are frame R's, on the night list.
  **HS3.3e2d as built (round 917; mt-block v2.228, mt-block-r917.exe; tools\mt-block\patches\r917-block.py, r917-suite.py,
  r917-spec.py):** as specified, with these choices. (a)'s park sets the decoy's mid flag beside its owed flag, so the forced
  decoy's pause, his close and a stall's end wake it as they wake D_FINISHING's wait; at a drawn decoy's pause an owed turn is
  read by that turn's turn fit and stall fit only (never as a slot); the hand-over's read runs again at each wake. At a later
  turn's prompt the gate's own words "his op" and "his close" stand as they are; a first prompt's "the gate: ..." words stay.
  His close in a later turn's abandon cites "HS3.3e1 (b), HS3.3e2d (b)". The test switches' own lines changed with their forms:
  MT_BLOCK_TEST_PROMPT_HOLD_MS's refusal "not N[:K] (N 1 to 600000, K 1 to 99): not used" (HS3.3e1 (2), HS3.3e2d (8) (i)),
  MT_BLOCK_TEST_ANSWER_DELAY_MS's "MS[:N[:K]] or MS:N:pK", the member's hold line with " (its message K of more than 8 rows)"
  under pK only; MT_BLOCK_TEST_DUMP_ROWS writes the ring's form at a star session (the message's id and rows count, then the
  rows) and names no session. A first prompt's lines are v2.227's byte for byte. The cases (test_exams.py, MT_BLOCK_MTP 0): his
  T3, and SX41o's offer, half a second after the member's hold line of the turn's prompt, not a fixed second after "its turn 2"
  (the step's 400 ms gap and its front come before the hand-over); SX41j without SX25f's MT_BLOCK_FAKE_MS; SX41q's hold
  3000:2:p1; SX13a reads every session's dumped rows (a superset of the decoy's); one reference (SX41h-ref) and one plain run
  serve SX41h, SX41i, SX41q and SX18e; SX41h-b is SX41h's baseline on v2.227. Its result: round 917's paragraph in
  results\manager-findings.md.

  **HS3.3e2e, as specified and as built (round 966; mt-block v2.236, mt-block-r966.exe; results\r966\r966-block.py, r966-suite.py,
  r966-spec.py; BUILT, NOT RUN: its binary's selftest alone ran, every case is owed to the end's run):**
  (1) **The slot's estimate (design 3.7), pure (slot_est_ms).** est = the front's ms a row x (n + rb) + the resolve's ms a row x n
  + 2 x a swap's ms, where n is the finishing step's rows, rb the rows a front that was not parked computes again from its record
  at the slot (HP-I6: the step's pos0 on a recurrent or hybrid front, 0 on an attention front), the front's and the resolve's ms a
  row the medians of the last 16 decode steps (8 rows or fewer, not a replay, not a slot's own) of this process, any conversation
  (one model, one set of contexts), and a swap's ms the median HPARK out plus the median HPARK back of the last 16 of each. Unknown
  (-1) until three such steps, one out and one back are measured. *The lane's decision:* the design's "each context x (g + 1)" is
  read as two measures, not four: the front is one call at the send, and the tail, the heads and the guesser run together at the
  resolve and are timed together there (plan 05.5's own split); a slot runs them the same way. The measures live in memory only: no
  file holds them and the figures file (DNFIG1) is untouched.
  (2) **Moment (d) made whole (SL-O3).** Until v2.235 a pause that found the slot's driver still busy said "not run in his pause N:
  its step still finishing" and did nothing more in that pause (round 770's (5), a named shortcut). From v2.236 his pause reads the
  driver again every 20 ms until his op, his close, his state's loss or the pause's bound (the drawn decoy's own bound; a forced
  decoy's MT_BLOCK_PARK_S), then runs the slot (a prompt's catch-up the same). Lines, in the decoy's log only: "its slot waits in
  his pause N: <why>; read again every 20 ms ..." once; then "its driver done <ms> ms into the wait of his pause N: its slot runs",
  or "not run in his pause N: <why> (<his op | his close | his state lost | the pause's bound> after <ms> ms of the pause's
  wait; ...)". (d) stays gated as built: the gate is read after the wait, before his HPARK out. His op is seen at most 20 ms after
  it is queued (the pause's own hold reads it every 50 ms).
  (3) **Moment (a): a slot at his op (SL-O1, SL-O4).** His thread, having taken his op from his queue (a turn or a continue), runs a
  waiting slot first when ALL hold: the decoy is inside a finishing (mid, not an owed turn), not stalled; its driver is done and
  not closed; the finishing is a D_STREAMING step (a prompt's catch-up is his pause's alone: the decode steps' measures do not
  price a prompt-sized resolve); the estimate is known and at most 40 ms; his sessions are at rest. Then, as his pause does: his
  HPARK out at his place, his object out and the decoy's in with the finishing cleared in the same critical section, the baton
  the decoy's; the decoy's slot (its HPARK back, its front's check, its resolve), its answer's stop, its yield; his HPARK back,
  the same bytes; his op goes on. (i) No gate is read (design 3.7: a slot is not gated); HPARK's own room rule stands, and its
  refusal leaves the slot to his next pause. (ii) While the slot runs his op is HELD: his Serve's op_held makes every read of "his
  op is queued" true (the decoy's own checks between its steps, the T_PARK loop, the gate), and a second turn or continue is
  refused wrong_state as with one queued. (iii) The stop flag stays set (his op was queued), so the decoys' hold stands through the
  slot: the slot sends no rows (its step's answers are in), only its end's control messages. (iv) *The lane's decision:* at a slot
  taken at his op the decoy's last step's votes are not waited for (the wait of 2 s, an exam's 120 s, is the pause's); a vote
  that comes later is read as any late vote. Why: his op must not wait for a follower's vote, and the vote's judgement is not
  lost, only later. (v) Lines, the decoy's log only: taken: "its slot at his op, in his pause N (moment (a)): its estimate <E> ms
  (step K: n rows, rb more of a front not parked; measured <M> ms), at most 40 ms; his op held; his HPARK out ...", the slot's own
  lines as in a pause, then "his HPARK back, the same bytes; its slot at his op took <ms> ms in all, <ms> ms after his op"; not
  taken: "its slot not taken at his op (his pause N): <its finishing closed | its driver not done | a prompt's catch-up | its
  estimate not known yet | its estimate over 40 ms | his sessions not at rest: ... | his HPARK out refused: ...>; ...; it waits
  his next pause". (vi) *Named:* on a recurrent or hybrid front rb is the whole record up to the step, so the estimate is over 40
  ms for any conversation past a few positions on the CPU (55 positions: 0.75 to 0.9 s, round 773) and (a) is not taken there: the
  slot waits his pause. That is the estimate doing its work, not a fault; (a) serves attention fronts.
  (vii) *Named, read in the code after the build:* the estimate prices the slot's computation and its swaps, as the design's
  formula does. It does not price the decoy's end after the slot: its end event, its T_ENDCs' queueing, and the yield's wait for
  the stop's acknowledgement (at most 100 ms, none when the I/O thread has already seen his op, which his op's own wake makes the
  usual case). The taken slot's last line says the whole ("took <ms> ms in all, <ms> ms after his op"): the end's run reads it
  against the 40 ms, and a figure over it is a finding for HS3.3e2g's measure, not a pass.
  (viii) **The decoy's end priced (round 975; mt-block v2.241; SL-O5; open item G.36 (ae)).** The estimate a slot at his op is
  judged by is (1)'s figure plus the decoy's end after the slot: the median of the last 16 yields of this process that were
  entered while an op of his was queued, each measured from the yield's entry to the end of its wait for the stop's
  acknowledgement (its end lines, a drawn decoy's next part, and that wait: 100 ms at most, DR-H4). While none is measured the
  bound itself, 100 ms, stands in its place, so no slot is taken at his op before one such yield was measured; such a yield
  comes without (a) (a decoy stopped by his op in a pause yields with his op queued), so the measure does not wait for the
  moment it prices. slot_with_end, pure. The forced estimate of (4) stays the whole figure. The lines of (v) say it: "... (step K:
  n rows, rb more of a front not parked; its end <E> ms[ (the bound: no yield under his op measured yet)]; measured <M> ms with
  its end)". Still not priced, named: the end event and the T_ENDCs' queueing between the resolve and the yield (the decoy
  thread's own work, no wait in it); the taken slot's last line stays the whole, read against the 40 ms at the end's run. What
  it changes for him: a slot at his op that v2.240 would take is left to his next pause when its end makes it pass 40 ms: his
  wait, never his words.
  (4) **The test switch MT_BLOCK_TEST_SLOT_EST_MS=E[:W]** (named, in the list; each 0 to 600000): E forces the estimate (the slot
  itself is not shortened: his op waits the real slot); W holds his pause's start up to W ms while a slot waits and nothing of his
  is queued, so a case's next op is in his queue before the pause reads it. A value of another form: one line, not used.
  (5) **The reading for (b).** After each slot of a D_STREAMING step the decoy's log says the slot's estimate, the ms its HPARK
  back and its front's check took, and the 5th percentile (nearest rank) of his last 200 decode steps' waits in this process (from
  the step's start to its resolve, less its front's compute; -1 under 20). Nothing acts on it.
  (6) **Moment (b) is NOT built (the lane's decision; SL-O2).** A slot in his own step's network wait would park his contexts
  while his front holds his step's rows. llama.cpp's recurrent memory keeps no state before its last call's first row and a saved
  sequence holds no snapshot (round 773, HP-I6): after such a slot his own refused guesses could not be rolled back, and his front
  would have to be computed again from his record on the way to his words. That is his rows computed a second time inside his
  answer (the owner's stop rule of round 966: nothing that could move a person's words or numbers is built), and seconds of his
  wait where the rule allows milliseconds. On an attention front the roll-back holds, but one rule for every front is kept until
  a measure shows what (b) would buy: HS3.3e2g's measure reads (5)'s line. slot_moment_ok keeps (b)'s rule as the design's table.
  (7) **Moment (c) is left, named.** A slot between two messages of his head part needs his conversation parked while his first
  message is with block 1: the engines' swap wants his sessions at rest, and an answer of his that came during the slot would have
  to wait for it on the I/O thread (no window exists for his sessions). It reaches only a prompt of his over 512 positions with a
  slot waiting. Its own part, after HS3.3e2g's measure. The design's (a) inside a decoy's own resolve (his op while the decoy
  computes its tail on answers already in) stays as built: that computation is waited for (the tail cannot go back before its
  call's first row).
  (8) **Failure cases.**
  | Case | Seen | Done |
  |---|---|---|
  | the driver still busy at his pause's start | "its slot waits in his pause N" | read again every 20 ms; the slot when it is done |
  | his op, his close or the bound during that wait | "not run in his pause N: ... (<which> after <ms> ms ...)" | nothing done; the slot waits (his op: moment (a) is read next) |
  | his op with the estimate unknown or over 40 ms | "its slot not taken at his op ..." | his op goes on at once; the slot at his next pause |
  | his op with the finishing a prompt's | the same, "a prompt's catch-up" | the same |
  | his HPARK out refused at his op | the same, "his HPARK out refused" | nothing touched; his op goes on |
  | his HPARK back fails after the slot | "HPARK LOST ..." (his log) | HP-I2 as at a pause: his op ends failed internal with no word |
  | his close during a slot at his op | the decoy's "CLOSED: his close ..." | the decoy ends, his contexts set back, his conversation closes as it would |
  | a second op of his during the slot | refused wrong_state | as with one queued (7z) |
  | the decoy ends inside the slot (a mismatch, a failed back) | its end's line | its object out by its own end, his HPARK back as at a pause |
  | the slot's step's vote comes after the slot | the late vote's own line | judged as any late vote |
  (9) **Invariants.** **SL-O1:** a slot is taken at his op only for a D_STREAMING step whose driver is done, with its estimate known
  and at most 40 ms and his sessions at rest; his contexts leave and return by HPARK at his place, the same bytes, so his answer's
  words and numbers are those of a run with no decoy (SX25's rule, at one more moment). **SL-O2:** no slot is taken at a moment
  where a context of his holds rows of a step of his in flight. **SL-O3:** while nothing of his is queued, a pause does not give a
  slot up because its driver is busy. **SL-O4:** from his op's taking to the slot's end his op reads as queued to every thread, and
  at most one op of his waits. **SL-O5 (round 975):** the estimate a slot at his op is judged by holds the decoy's end,
  measured or at its bound: with no yield under his op measured, no slot is taken at his op. (The names are SL-O*: SL-I1 to
  SL-I6 are the slices'.)
  (10) **Cases (test_exams.py; written, not run).** SX48a: SX25f's frame (two blocks), MT_BLOCK_TEST_SLOT_EST_MS=5:1500, the
  continue sent at once on turn 2's end: the slot at his op in his pause 2, his events the plain run's. SX48b: the same with 41:
  "not taken ... over 40 ms" at the continue and at T3, the slot in his open pause after T3 by (d). SX49: one block of two
  members, the decoy's session's answer to the step in flight held past his turn 2's end: "its slot waits in his pause 2", "its
  driver done", the slot in pause 2. Their timing premises are read from the code, not seen: each case says in its result whether
  its premise held. Owed again: SX25f, SX25h, SX41a (their pause lines pass the changed path).

  **HS3.3e2f, as specified and as built (round 966; open item G.36 (w); mt-block v2.236; BUILT, NOT RUN):**
  (1) **Traced (by reading v2.235).** Round 836's (7) named a decode step's message of 8 rows or fewer queued on a decoy session
  during the hold, "D_FINISHING then waits for an answer to a message block 1 never had". Read: the step's message is always
  queued (the submit) before the wait that enters D_FINISHING, and D_FINISHING's swap marks every message of that step not begun,
  of 8 rows or fewer, on the decoy's sessions (round 832's (e)). So whenever D_FINISHING is entered the message goes: that path
  was closed since v2.208, and (7) was written by analogy with the big message. What escapes the swap's marking: (a) D_FINISHING
  refused (its HPARK out refused): the step is then waited for whole, as HS3.3c1's, with its message held and every forward to a
  later block queued by the decoy's own thread during the hold; (b) a wait D_FINISHING is not asked in (an emergency wait, a wait
  capped by a pause's end, a replay step); (c) such a step's forwards to the later blocks. In each the message stays held, the
  member is dropped at the step's deadline for bytes the head held, and his op waits the whole of it.
  (2) **The mend (W-I1).** At the I/O thread's look during the hold (where round 836 put the big message's rule), a decoy
  session's front message that is a step message of 8 rows or fewer, not begun, not marked, on a session neither stalled nor
  named, whose conversation is live in the engine and whose step is that conversation's step in flight, is marked D_FINISHING's
  and written (round 964's decision: one rule for one step, wherever its message was queued). Pure: dr_small. Its line, once a
  decoy, in the decoy's log: "HOLD: block <b>'s member ...: a step message of 8 rows or fewer of the step in flight (step K),
  queued and not begun during his answer: D_FINISHING's, written (block-layer-spec 8q, HS3.3e2f, W-I1)". Its bytes count as the
  hold's D_FINISHING bytes.
  (3) **Why his answer is not touched.** The rule reads decoy sessions only (co above 0; DR-H1) and changes when a decoy's bytes
  go, never a session of his. It adds at most 8 rows a message of a step already in flight to the hold's traffic, the amount round
  832's (e) already lets through.
  (4) **Named, as before:** a small step message of an EARLIER step (a slow follower's backlog, a joiner's catch-up) not begun at
  the stop stays held until the hold's end (dr_small's 2, counted, nothing done). *The lane's decision, taken at the code and
  narrower than the round's registration (which said "owed"):* owed is the decoy's end, and a follower that merely lags would end
  a decoy that today only loses that follower's vote; the lead's answer, which is all his op can wait for, never depends on it. A
  parked conversation's small message is likewise left as it is (the swap marked its step's; nothing of his waits on the rest).
  (5) **The test switch MT_BLOCK_TEST_DFIN_REFUSE=1** (named, in the list): D_FINISHING's HPARK out refused with nothing touched
  (not a prompt's abandon), so a case reaches (1)'s (a).
  (6) **Invariant. W-I1:** during the hold, a step message of 8 rows or fewer of a live decoy conversation's step in flight is
  never held: no member of a decoy is dropped at a deadline for a message the head kept back.
  (7) **Cases (written, not run).** SX41k: SX25f's frame with the steps 2 s apart (MT_BLOCK_TEST_STEP_GAP_MS), his turn 2 inside
  the decoy's gap before its step 2's send: D_FINISHING entered after the send, no member lost, his events the plain run's (it
  pins (1)'s reading; v2.235 passes it too). SX41r: the same with MT_BLOCK_TEST_DFIN_REFUSE=1: "D_FINISHING refused", the HOLD
  line, the step waited for whole with no member lost, the decoy's answer stopped at its yield, his events the plain run's (v2.235
  would hold the message to its deadline).

- **HS3.3e3, as specified and as built (round 976; open item G.36; mt-block v2.242; BUILT, NOT RUN).** Built before HS3.3e2g
  (which waits for its measure) because nothing of it depends on the head part's pieces.
  (1) **What existed, and what did not.** mt-figures.h holds since round 613 the registry of the decoys' projects and
  openings (an id of 8 bytes, a seed of 16, a target count, its uses, its weight, retired or not), the one marking rule
  (`mark_all`) and the figures file's `p` and `g` lines. No session used them: until this round no decoy carried a project
  or an opening (c3b2a: "wait for their marks"), so no mark had anything to retire.
  (2) **The carrying, behind a lab switch.** NEW `MT_BLOCK_EXAM_PROJECTS=1` (read by head-serve's decoys from the draw; any
  other value or unset: off; **a lab switch, named: it stays off in every release until HS3.4's close for the host and
  HS3.5's second readings and FAILs give their marks too, SX-I45; it is no row of the release profile**). With it on, when
  a pending entry's plan is drawn (c3b2a (3)): the registry is first brought to his active clusters (`sync` for both kinds:
  as many active decoy projects and openings as he has active real clusters of each kind, at most 64, none while he has
  none); then four uniform numbers are drawn, always four, from a generator of the projects' own, seeded from the system's
  random bytes at the process's first draw (the decoys' generator is never touched by this part. **(round 979)** Round
  976 wrote here that it "is seeded with a fixed number": a misreading. The number 786 is its constructor's value
  alone; c3b2a (1) seeds it again at the process's first pause, before its first draw, from the system's random
  device, or from MT_BLOCK_EXAM_SEED in a test: "The decoys' generator and the number 786" below; with no random bytes
  from the system the plan carries no project and no opening): with the chance of his share of
  conversations with a system text (the figures' `s system`) the plan takes one active project, drawn by weight; with the
  chance of the **repeat share** of his first turns it takes one active opening. *The repeat share, the lane's reading:*
  the figures keep no such share, so it is the active `open` tags' decayed counts over every `open` tag's (a first turn
  that falls in an active cluster). **A project is a system text**: two to four of one language's context sentences of
  the release's seed file, their slots filled. **An opening is the plan's turn 1**: a template, one to three context
  sentences and a tail, as every decoy turn. Each text is **made again from its 16-byte seed at every use and never
  written for a project** (round 613's (6); an opening is a turn and lies in the decoy's record as every turn does): one
  generator a (seed, kind), the language drawn by the seed file's own weights (a function of the seed alone, so a
  project's text never changes when his figures do), never a line of the seed (E3: drawn again up to eight times, else no
  text and the plan carries none). The first prompt's positions are measured with the system text (c3b2a (3)'s reader),
  so the plan's turn 1 is shaped to its target less the project. The decoy's start gives the project as its
  conversation's system text (`hs_sys`, the conversation's own state: HS-I19's path, as a real conversation with a
  system text); its plan line names the ids ("its project <16 hex>", "its opening <16 hex>"), never a text.
  (3) **A use.** At a drawn decoy's end (its retire, on his thread), when a row of a prompt of its was handed over to a
  member (it joined and its first prompt was not ended as JOINING's end): each of its two ids counts one use; an id that
  reaches its target count is retired **unmarked** (3.6: plans that carry it run on).
  (4) **The mark.** At the same place the decoy's end is read by one pure function (`mtproj::mark_of`):

  | The decoy's end | Mark |
  |---|---|
  | no row of a prompt reached a member (a JOINING end; "its prompt not sent") | none (3.6: "sent no row and marks nothing") |
  | "PENDING: ...", "D_DONE ...", "CLOSED: a planned process break ..." | none |
  | "CLOSED: a stall ..." (at his op or at the gate's closing: every stall of HS3.3d1, HS3.3e1 (c), HS3.3e2c, HS3.3e2d) | **a stall** |
  | "CLOSED: his close" at its yield, or while it waited between its turns | none (a close between turns, as a real conversation's) |
  | a later turn's prompt never handed over ("no row of it written to any member", "nothing of the turn sent") | none |
  | "CLOSED: its catch-up's rows not kept ..." (closed at its prompt's END, HS3.3e2c) | none |
  | any other "CLOSED: his close ..." (in a prompt's abandon; his `close`, the input's end, AS-I2's and the engine's 600 s close all end as his close) | **its prompt cut by a close** |
  | any other "CLOSED: ..." of a decoy that sent rows (a member lost, a local refusal) | **a mark all the same** (named: wider than 3.6's list; the safe side) |

  The rows that mark nothing are named one by one and every other closed end marks, so an end whose words a later round
  changes or adds can only widen the marks. A second reading, a FAIL and a close for the host are marks their own callers
  give (HS3.5, HS3.4): `M_READING`, `M_FAIL`, `M_HOST` exist and nothing calls them yet.
  (5) **At a mark**, before any later decoy is planned (the retire runs on his thread, which alone starts decoys): the
  decoy's project and its opening are retired by the one marking rule (`mtfig::mark_all`) and never drawn again (`g`
  lines in the figures file once their `p` line is gone); **every plan of this process that carries either and has sent
  nothing is drawn again without it**: the id leaves the plan, a dropped opening's turn 1 is made again as a shaped turn
  of the plan's language, and its turn 1 is measured again (the plan's numbers, its turns, stops and gaps, carry no
  project and stay). The decoy's log: "MARK (<which>): its project <id> and its opening <id> retired; <n> plans of this
  process drawn again without them (design 3.6, SX-I45; block-layer-spec 8q, HS3.3e3)". The next `sync` replaces a retired
  one while his active count holds.
  (6) **"Every other decoy carrying either is CLOSED", today.** One decoy runs at a time and no decoy is parked across
  another's start or resumed by its record before HS3.4, so at a mark there is no second live decoy that could carry the
  id: the marked decoy itself has ended. The rule's call is in place for HS3.4: its carriers in states 1 to 3 (parked,
  resume-pending, running) go to `mark_all` beside the plans, and each id it returns in `closed` is ended "CLOSED: its
  project or opening marked". A pending entry carried into a **later process** is drawn again there from the registry
  as the figures file gives it, so a retired id is not drawn (the `g` lines).
  (7) **Failure cases.** The figures file not written at the process's end (c3b1's line): the registry's changes of this
  process are lost, so a project marked here is active again in the next process: named, the file's own failure; a mark
  is also in the decoy's log. The seed file changed between two processes: a project's text changes with it (its id and
  seed stay): named. A project whose language has fewer than two context sentences: no text, the plan carries no project.
  A text the prompt reader refuses: the plan is dropped for the process as c3b2a (13). The switch on with no figures file
  (FIG-I10's "off"): no decoy from the draw at all, as before.
  (8) **Invariants.** **PRJ-I1 (round 976):** with MT_BLOCK_EXAM_PROJECTS unset, a head draws the same numbers from the
  decoys' generator in the same order, gives every decoy an empty system text and its shaped turn 1, and writes the
  registry's lines as it read them: v2.242's decoys are v2.241's. **PRJ-I2:** a project's text is written to no file and
  no log (its id alone). **PRJ-I3 (SX-I45's part built here):** after a mark no plan of the process carries the marked id
  and the registry never draws it again. **PRJ-I4:** nothing here reads or changes a conversation of the person's: a
  decoy's texts alone.
  (9) **Named limits.** The language of a project or an opening comes from the seed file's weights, not from his counts
  of languages (the `p` line carries no language; a plan's own language, c3b2a (3), is his): a project may be in another
  language than its decoy's turns. The fillers' draws are the C++ library's own, so one head's project reads the same in
  every process on one system and not across two systems. The mark by an end's words (4) holds only while every end
  passes through the decoy's retire, which it does (dk_retire, dk_close). The use is counted at the decoy's end, not at
  the hand-over. SX16b's measure with projects on is owed before the switch is ever on outside the lab.
  (10) **Cases (written, not run).** SX21f: a drawn decoy with a project forced by figures of one active `sys` cluster and
  a system share of 1, two blocks, his turn 2 while block 1 works on its prompt (SX41b's frame): "CLOSED: a stall", the
  MARK line with its project's id, the figures file's `p` line of that id ending 1, and a second pending entry's plan
  line naming no project of that id. SX21g: the same with one block and his close during the prompt's abandon (SX41d's
  frame): the MARK line says "its prompt cut by a close". Both read his events against the run with the switch unset.
- **HS3.4's parts, and HS3.4a (round 976; specified here, HS3.4a's pure part built, NOTHING WIRED).** The table's HS3.4 row
  is four parts, each its own spec round before its code, in this order:

  | Part | What it builds | Its cases |
  |---|---|---|
  | HS3.4a | the two exclusion sets of a process and their rules, as pure functions (`mtproj::XSets`); then their keeping: every HELLO_OK of a session of his adds its key (and a stranger's NET) to X_host for good; every session of a decoy adds its key to X_decoy and its end takes it out | SX14's pure half (the selftest) |
  | HS3.4b | the decoy's chooser: a drawn decoy's members from head-serve's cards (HS-O1's `choose`, 7z) in place of his given ones, `decoy_may` refusing each candidate of X_host or of its strangers' networks; an own- or friend-class block with no such device outside X_host: back to PENDING, counted by class | SX14, SX33's rows |
  | HS3.4c | the host's chooser: every choice of his (the first, a replacement, a re-plan, 23.6's rejoin, a cut's new sessions, a spare) skips by `host_skip`; with no other candidate at once `host_takes` names the decoys to close (BYE to all their members, the mark M_HOST of HS3.3e3 (4)), then the device is his | SX23, SX29 |
  | HS3.4d | the chain-class vectors counted in the figures (a NEW line kind, one a model) and drawn for a decoy; several decoys pending and one resumed by its record (RESUME_PREP, RESUMING's three ways: HS3.3e2d (7)) | SX11's mid-RESUMING (frame R), SX14's vectors |

  **HS3.4a's pure part, as built** (mt-proj.h, namespace mtproj): `XSets` holds X_host (keys, and the networks of its
  strangers), which only grows, and X_decoy (key to its network when it is a stranger's), which a session's end shrinks.
  `decoy_may(key, net)`: 0 allowed, 1 a device of X_host, 2 a network of a stranger of X_host. `host_skip(key, net)`: 0
  take, 1 a device of X_decoy, 2 a network of a stranger of X_decoy. `host_takes(key, net, stranger)`: the keys of X_decoy
  to close at once (the device itself and every stranger of X_decoy on its network), taken out of X_decoy, the device put
  in X_host. A network that is not known ("") matches nothing. **XS-I1 (round 976):** no key is ever taken out of X_host.
  **XS-I2:** after `host_takes` the taken key is in X_host and no key it returned is in X_decoy. **Why nothing is wired:**
  the decoy's members are still his given ones (HS3.3c1's named shortcut (9)), so X_decoy would be a subset of X_host by
  construction and every decoy would be refused; the sets become true only with HS3.4b's chooser, which is head-serve's
  `choose` path given a second conversation: a round of its own.
- **HS3.5's parts, and HS3.5a (round 976; specified here, HS3.5a's pure part built, NOTHING WIRED).** The table's HS3.5 row
  is four parts:

  | Part | What it builds | Its cases |
  |---|---|---|
  | HS3.5a | the verdict on counts and the outcome part as pure functions; then, at a decoy's end, the head's count for each stranger block's examinee of the messages it answered, those a member of its kind from another network compared and those that differed; the outcome part appended to the draw's record; the head's claim called (8l.9) | SX19's verdict rows |
  | HS3.5b | I21's real checker share in a decoy with the lead's prompt (every stranger block by its class vector: HS3.4d's) | SX19 |
  | HS3.5c | a second reading: the block's input rows kept as sent, its reader chosen off X_host, the examinee's and the decoy's members' networks, the recorded steps fed at the recorded pace, its own checker; the mark M_READING; (round 979) the reading NOT BUILT; the states its outcome passes through are: "The outcome's resume states" below | SX21, SX33; SX19d to SX19g |
  | HS3.5d | the third reading in one of four; DNEX3 (an EXEV of two conversations' votes), or DNEX4 (8l.10) in its place, the integrity spec's to say; the mark M_FAIL; G.8 (c)'s idle verification on this evidence path | SX21's third rows |

  **HS3.5a's pure part, as built** (mt-proj.h): **the verdict** `verdict_of(answered, compared, mismatched, outvoted)`:
  FAIL when its kind outvoted it (E6's clear majority); PASS only when it answered one message at least and **every**
  message it answered was compared and matched; else VOID (nothing answered; one against one with no third; a message
  left uncompared, which a second reading settles). It is stricter than the one-shot exam's rule (integrity-spec 9.6,
  `exam_verdict`: PASS on one compared answer), as design 3.7 words it; a member lost or closed is judged on what it
  answered. **The outcome part** `outcome_make`: 2.8's DNXO3 fields from the draw's c, the decoy's id, the round of its
  first join, its turns and processes, its end, each block's class (2 own, 3 a friend's, 4 a stranger's: head-serve's
  reach classes) and how it was judged (0 not, 1 a live checker, 2 a second reading, 3 both), and one verdict a judged
  member; its PASS, FAIL and VOID counts are those verdicts' counts, so the claim maker's check (8l.9: "its verdicts
  are not its outcome part's counts") cannot fail on a record made here. *The outcome byte, the lane's reading (2.8 gives
  it no values):* 1 its plan's turns done or its planned process break, 2 closed at a mark, 3 closed otherwise. Refused
  with its reason: a c or an id of a wrong size, turns over 65,535, processes outside 1 to 255, an end outside 1 to 3, no
  block or more than 255, a class outside 2 to 4, a judgement outside 0 to 3, a verdict outside 1 to 3, more than 255 of
  one kind, a PASS or a FAIL with no block judged. `mtdraw::out_seal` signs it. The selftest makes a draw's record, makes
  and seals an outcome part of three verdicts (one of each), reads the whole record back by the draw's own reader with
  the signature checked, and in the form that has the pay path carries it through 8l.9's claim maker. **VD-I1 (round
  976):** a PASS is never given to a member with an answered message nobody of its kind from another network compared.
  **VD-I2:** an outcome part's three counts are the counts of the verdicts it was made from. **Why nothing is wired, as
  read in the code:** the head keeps for a member its matches, its confirmed answers and its mismatches, not the count of
  the messages it answered, so "every answered message compared" cannot be told at a decoy's end; a block's class is
  HS3.4d's vector (a forced or drawn decoy's members are his given ones); "how judged" beyond a live checker is HS3.5c's.
  A verdict written without them would be an invented record, and the ledger pays and withholds on it. So the head's
  claim (8l.9) is still called by the test one-shot alone.
- **HS3.5a's wiring (round 978; open items G.36 and G.30 (i); mt-block v2.243; BUILT, NOT RUN).** Behind the NEW lab
  switch `MT_BLOCK_EXAM_OUTCOME=1` (read once a process; any other value or unset: off; **a lab switch, named: no row of the
  release profile; it goes on in a release with HS3.5c's second readings, not before: until then every message no live
  checker compared makes a VOID**).
  (1) **The head's counts.** On the head's record of a member session (HMem), for a session of a **decoy's** conversation
  alone (its conversation number above 0; a session of the person's is never written to): `xo_ans`, the numbers of the
  messages it answered (one more at each answer that passed the answer's own checks, where its vote is recorded);
  `xo_cmp`, those of them that a member of its kind **of another network** gave the same hash for (where the head's
  comparison counts a match and a confirmation today, I15; "another network" by the vote's own owner rule, round 283: a
  given network's members are one); `xo_mis`, those where such a member gave another hash and no majority decided (the
  dispute's branch); `xo_chans`, the ids of its work count's channels (8l), kept when a channel rolls and when the
  session ends. The outvote stays the flag the head has (I22). **Nothing sent reads them**: no message, no vote, no
  judgement, no order of sends, no timer depends on a set that is only written; with the switch unset nothing is written.
  The head's own answer (no member's) compares nobody.
  (2) **A decoy's end.** At a drawn decoy's retire (his thread; 8q "HS3.3c3b2a as built" (8)), when it joined and a prompt
  of its was handed over: **his thread copies** the decoy's sessions' counts under the head's lock (both lists: live and
  parked; the sessions that ended too: a session's record stays until the process ends) and starts **a helper thread**,
  which alone does the file work and the signatures; his thread writes one line in the decoy's log and goes on. At
  "CLOSED: a planned process break" nothing is written: the outcome part is the decoy's end's, and a decoy that is to be
  resumed has not ended (the resume is HS3.4d's; until it is built such a decoy's record gets no outcome part and its
  claim is never made: named, the head's own cost; **(round 979)** its counts are kept now, in the state OPEN, and judged
  at its life's end: "The outcome's resume states" below). A decoy that never joined, or whose prompt was not handed over
  ("PENDING: ..."), has no end to record. A forced test decoy (MT_BLOCK_TEST_DECOY) has no draw and no record: nothing.
  (3) **The judgement** (pure: `xo_judge`, proved by the selftest's line "(round 978)"). *A session's class* by the rule
  the commitment uses for its strangers (8p; endc_send): own (2) when the open marks its address own or its card's reach
  class is this device's or own; a friend's (3) by the open's mark or the card's class; else a stranger's (4). *A block's
  class*: a stranger's when a session of its was a stranger's, else a friend's when one was, else own; a block with no
  session: no outcome part is made ("a block with no session"). *Who is judged*: every stranger-class session that showed
  a key; the sessions of one key are judged **together** (their answered, compared and differing messages summed, the
  outvote of any): one verdict a device, by `mtproj::verdict_of` (VD-I1: PASS only when it answered one message at least
  and every answered message was compared and matched; FAIL by the outvote; else VOID). A checker is judged as any member
  (design 3.5: "the reader is examined too"). A stranger-class session that showed no key is counted and not named. *How
  a block was judged*: 1 (a live checker) when a judged member of it has one compared message at least, else 0; 2 and 3
  are HS3.5c's. *The outcome byte* (round 976's reading, **to be confirmed by the design's owner**): 1 for "D_DONE", 2 when
  HS3.3e3's `mark_of` gives its end a mark, 3 for any other closed end. *Its turns*: the turns whose prompt it began; *its
  processes*: 1 (no decoy is resumed yet); *the round of its first join*: the head's clock round (`mtwit::clock_round`, no
  call to the node) read when its JOINING was done.
  (4) **The record.** The helper reads `{evidence}/draws/<16 hex of c>.exd` (the name the draw wrote it under, from the
  pending entry's c), checks that it parses, is this head's, said "yes", holds no outcome part and has the entry's c;
  makes the outcome part (`mtproj::outcome_make`), signs it (`mtdraw::out_seal`), reads the whole new record back by the
  draw's own reader, writes it beside the old one (`.exd.tmp`) and renames it over. Nothing of the draw part is changed
  (XC-I3). Its lines go to `outcome.txt` in the decoy's folder (the evidence folder's rights): one line a judged member
  (the session's number and port, its counts, its verdict: no key, no text), the blocks' classes and judgements, the
  record's path and size, the claim's line.
  (5) **The claim.** Only when the record was written, the form has the pay path and MT_BLOCK_ECONOMY is on with its
  folder (8l.7): `mtxc::claim_make` from the new record, the head's key, the judged members' channels (16 at most;
  **(round 979)** every channel of the decoy's sessions that a count was signed on, whoever its member: "What the
  ledger's round L10 asks of the head" below) and
  the verdicts by key; then `mtxc::hand_claim` writes `claims/<EPOCH>/<ID>.xc` (8l.9). Every refusal of the claim maker is
  a line ("OUTCOME: no claim: <why>") and no file: more than 16 channels or members, a claim the ledger's reader would
  refuse. With the economy off: "no claim: MT_BLOCK_ECONOMY is off"; in the form without the pay path: "no claim: this
  form has no pay path".
  (6) **Failure cases.** The record not there (pruned after its 30 days, or the draw's folder moved): "no record of its
  draw: no outcome part". The record another head's, a "no", or its c not the entry's: said, nothing written. An outcome
  part already there (a run made twice): said, nothing written, no second claim. The write or the rename fails: said;
  the old record stands whole (the `.tmp` beside it). No session of a block: said. The process ends while the helper
  works: run_head joins its helpers before it returns; a process killed leaves the old record or the new one, never a
  cut one (the rename). A vote that comes after the retire changes nothing (named: design 3.8 waits for every vote on the
  I/O thread; here the end is judged on what came, and a late vote's message stays "not compared": a VOID, never a PASS).
  (7) **Why the person's answer and wait cannot move.** The sets are written on a decoy's sessions only. His thread's
  part at the retire is a copy under the lock the retire already takes and a thread's start; the retire already writes
  the decoy's record file on that thread. The helper touches no engine, no socket, no context and no file of his.
  **OUT-I1 (round 978):** with MT_BLOCK_EXAM_OUTCOME unset no set is written, no helper starts and no file of the draws'
  folder is opened by a decoy's end. **OUT-I2:** a record's draw part is byte for byte the same before and after its
  outcome part. **OUT-I3:** a record gets one outcome part at most. **OUT-I4:** a claim names only members the outcome
  part's counts hold (the claim maker's own check). **OUT-I5:** his thread does no file work and no signature for an
  outcome part.
  (8) **Named limits.** The trust file's count of exams passed is not raised by a decoy's PASS here (the one-shot exam
  raises it: it would move the head's later choices; with HS3.5b's review; **(round 979)** read again and left so:
  "Round 978's three small points" below). A FAIL's evidence (EXEV, EXRW) is the
  outvote's own, as before. The exams.log of design 3.8 is the decoy folder's outcome.txt here. A session's earlier
  channels are kept only from the switch's on. Verdicts wait for no vote (above).
  (9) **Cases (written, not run).** SX19a: a drawn decoy of one block with two members given as plain addresses (a
  stranger's class), each with a key file of its own (two owners by the vote's rule), the draw and the decoy in one
  evidence folder under one head key, the switch on: outcome.txt holds two PASS lines, "its record's outcome part written", the record read by
  `mt-block draw-verify` exit 0, and his events equal the same run's with the switch unset. SX19b: the same with one
  member alone: one VOID ("an answered message nobody compared"), how judged 0. SX19c: SX19a with the economy's folder
  and switch: "its claim written" and its file; with MT_BLOCK_ECONOMY unset: "no claim: MT_BLOCK_ECONOMY is off".
- **HS3.4a's keeping, HS3.4b and HS3.4c's take (round 978; mt-block v2.243; BUILT, NOT RUN).** Behind the NEW lab switch
  `MT_BLOCK_EXAM_CHOOSE=1` (read once a process; unset: off; **a lab switch, named: no row of the release profile; in a
  release a decoy's own members need strangers within head-serve's reach, which the reach does not take yet (7z: mine,
  friends): stage B's**).
  (1) **X_host, kept.** Where a session's greeting proves its key (the HELLO_OK's check): a session of the person's
  conversation (number 0) puts its key in X_host for good, and its network when it is a stranger's (the candidate's
  network: its route's NET, its given tag, else its address's /16, as I21 reads it). Never taken out (XS-I1): a session
  parked, released or lost stays.
  (2) **X_decoy, read.** Not a kept set: at each question the head reads its sessions (every block's two lists): a device
  is in X_decoy while a session of a conversation above 0 that is not ended names its key or its address. So no end of a
  session can be missed (the set cannot go stale).
  (3) **The decoy's members (HS3.4b).** With the switch on a decoy (drawn or forced) joins, in place of his given
  members, **one candidate a block**: the block's candidates as head-serve holds them (under `"cuts":"choose"` the cards
  within the reach with their time left, 19.3c's rule; else every candidate of the block: the lab's candidates file and
  probe list), by the start's order (a measured one by its expected time, else its order; a relayed route last), never
  one in use, kept out, or refused by the line. **Refused for a decoy** (`xs_refuse`): a candidate whose key is not known
  (no card names one and no greeting proved one: it could be a device of his by another address), a device of X_host, a
  network of a stranger of X_host (`XSets::decoy_may`). While a decoy's conversation is the live one **every** choice of
  the head passes the same rule, because the rule is in the one question every chooser already asks (`in_use`): I21's
  checker, a second checker, a replacement, a spare, a dispute's third. So HS3.5b's "I21's real checker share with the
  lead's prompt" needs no code of its own: the step path draws I21's chance for the live conversation whichever it is
  (the decoy's start draws its `check_u` as a real start does) and its candidates pass (3). Two more guards: a join
  asked for a refused address ends at once ("never a decoy's member"); a greeting that proves a key or a network of
  X_host on a decoy's session ends that session, no fault, no bar.
  (4) **No candidate.** A block with no candidate that passes: nothing more is joined, JOINING ends ("no candidate of
  block N outside the host conversation's devices and networks"), a drawn decoy is PENDING again (c3b2a (7): its later
  pause), counted with the JOINING ends. A lead that refuses (NO_ROOM, BUSY) is not followed by "the chooser's next"
  inside one JOINING (named: the decoy is PENDING again and its next start picks again).
  (5) **The host takes at once (HS3.4c's half built).** With the switch on, at **every join of the person's
  conversation** (one place: the engine's `add`, so the first choice, a replacement, a re-plan's follower, 23.6's rejoin
  by address, a cut's new sessions, a spare, a checker): when a live session of a conversation above 0 holds that address
  or that key, or is a stranger's on that candidate's network (`XSets::host_takes`' rule), **that decoy is closed at
  once**: every session of its is told BYE in the same call, its conversation is marked (HS3.3d1 (k)'s mark, the cause
  "for the host: ..."), and at his next pause's start it is woken closing as a stalled decoy is ("CLOSED: a stall at his
  op: for the host: ..."), so HS3.3e3's mark retires its project and its opening (named in its MARK line as the host's
  close, `M_HOST`). His join goes on in the same call: **no wait** (252's 5 (c)). A decoy that ended at D_DONE and left
  its sessions parked at their members is closed the same way (its sessions told BYE; nothing left to wake).
  (6) **NOT built, named: the skip (HS3.4c's other half; decision 252's 5 (b)).** The design has his chooser *skip* a
  device of X_decoy while another candidate is there. That makes **which member serves the person depend on a decoy**:
  his chain could be a slower one than with no exam. Under this round's stop rule that is not built, even behind the
  switch, without the owner's word: the take alone keeps every invariant of 3.5 (no device ever holds both, none sees
  the two alternate, the decoy's label carried by nothing again) and leaves his choices exactly those of a head with no
  decoy; its price is decoys closed more often (SX27's cell counts it). **For the owner:** whether the skip is wanted.
  **(round 987) Decided, both in order (plan 12 Q49, decision 298), and built behind the same switch:** "Round 987:
  plan 12's answers in mt-block" (2); XS-I6 below is replaced there.
  (7) **Failure cases.** The switch on and no candidate beyond his given members: every decoy PENDING again (4). A
  candidate on the same /16 as a stranger of his with no tag (the lab on one computer): refused by its network; the lab's
  candidates carry `@tags`. The open's marks are read at each greeting and never written after the open. A decoy's member
  whose card names one key and whose greeting proves another of X_host: ended at its greeting (3). His join at a device a
  decoy holds while the decoy is in D_FINISHING: the decoy's sessions are told BYE at once and BYE-I1 makes an answer in
  flight no fault; its close follows at his pause.
  (8) **Invariants.** XS-I1 and XS-I2 as round 976's. **XS-I3 (round 978):** with MT_BLOCK_EXAM_CHOOSE unset no set is
  written, `in_use` and `add` ask nothing new, and a decoy's members are his given ones: v2.243 is v2.242. **XS-I4:** with
  it on, no session of a conversation above 0 is asked at a device or on a stranger's network of X_host (SX-I39's first
  half). **XS-I5:** with it on, after a join of the person's conversation no session of a conversation above 0 that was
  not told BYE holds that device or a stranger on its network (SX-I39's second half). **XS-I6:** the switch changes no
  choice of the person's conversation: his choosers read nothing of X_decoy.
  (9) **Why the person's answer and wait cannot move.** Unset: (XS-I3). On: his choosers are untouched (XS-I6); the take
  is a walk of the sessions under the lock his join already holds and a BYE queued to sessions that are not his; the
  decoy's close runs at his pause, where HS3.3d1's stall close already runs under 8q's bounds (CO-I and SL-O are not
  touched: no slot, no baton rule, no hold changes).
  (10) **Cases (written, not run).** SX14a: two blocks, his members given, two more candidates a block in the
  candidates file with tags, a forced decoy, the switch on: the decoy's JOINING line names 2 sessions, none at a port of
  his; its log holds no "given at the start". SX14b: the same with no candidate beyond his members: "PENDING" or "CLOSED:
  JOINING ended: no candidate of block 1 outside". SX14c: SX14a, then his block 1's member killed with the decoy's member
  as his only other candidate: his replacement joins it in the same step ("EXAM: a decoy closed for the host"), the
  decoy's log ends "for the host", no session of both conversations lives on one port at once (read from both logs).
  SX14d: SX14a with the switch unset: the decoy's sessions are his given ones (today's), his events equal v2.242's.
- **HS3.4d, HS3.5c, HS3.5d, HS3.3e4 and HS3.3e5, where each stands (round 978; nothing of them built).**
  **HS3.4d, the class vectors:** the figures would keep, a model, each real chain's answer-1 vector (one class a block,
  (3)'s rule of HS3.5a's wiring) with a decayed count, and a decoy would draw one with a stranger block at least and
  pick each block's lead in its class. Not built: head-serve's reach takes no stranger (7z), so every vector counted
  today has none and none could be drawn (design 3.5: "a vector with no stranger block is never drawn"); it comes with
  stage B's strangers. **HS3.4d, the resume by a decoy's record:** RESUME_PREP and RESUMING are states no code has
  (HS3.3e2d (7) gives their three ways); a round of its own, after the vectors. **HS3.5c, a second reading:** needs the
  decoy's record of each stranger block's input rows as sent and its step times (design 3.8: about 5 MB a block, on
  disk, the owner's rights), a conversation of one block that feeds them at the recorded pace, its reader chosen off
  X_host and the decoy's members' networks (HS3.4b's rule serves it), and the marks M_READING; not built: a round of its
  own (it adds a kind of conversation to head-serve). Until it is built "how judged" is 0 or 1 and an uncompared message
  is a VOID. **(round 979)** The reading is still not built; what its outcome needs to wait for it is ("The outcome's
  resume states" below). **HS3.5d:** the third reading comes after HS3.5c; **its evidence's form is a decision** (DNEX3 as design
  3.8 names it, or DNEX4 of 8l.10 in its place): the integrity spec's owner decides, nothing is built on either.
  **(round 981)** Still the owner's. What each answer means for the file the node carries is written in 8l.14 ("The
  served conversation's exam"): a DNEX4 goes through the built writer as it is; a DNEX3 needs a form the node's file
  does not read. The writer is built for the plain head's decoy alone (its DNEX2), which that decision does not touch.
  **HS3.3e4, a lost member's replacement under the stall fit:** the fit must hold "for its join and feed" (design 4);
  the feed's time is the line's (the rows of the whole decoy so far over the head's uplink), and the fits read the line
  only with c3b2b and HS3.3d2 (`uplink_net_kbit` on a real line: a measure of the link's lane). **Stopped at that
  measure.** Until then a member lost ends the decoy as today. **HS3.3e5:** "the lab's candidates" are HS3.4b's pick
  when the open gives no cards (3); "one stranger block" needs each block's class (HS3.4d's vector).
- **What the ledger's round L10 asks of the head (round 979; economy-protocol-spec 21.3, 21.5; open item G.30 (i); mt-block
  v2.244; BUILT, NOT RUN).** Read in the ledger's header (never edited from this lane): a claim of type 1 that is taken
  with its draw verified is kept with **the decoy's channel ids**; at each close a paid channel is given back to the head
  by the pool when (i) a kept claim names its id, (ii) its receiver is the claim's head and (iii) **its count's time is
  at or after the record's time** (the count's seconds against the record's t in whole seconds; the count is the
  channel's highest sequence). All of it behind `MT_BLOCK_EXAM_OUTCOME=1` (round 978's lab switch) and, for the claim,
  MT_BLOCK_ECONOMY.
  (1) **Which channels the claim names.** Round 978 named the channels of the JUDGED members alone (stranger-class
  sessions that showed a key). The ledger's rule is every channel the decoy cost its head: a channel at an own or a
  friend's device that held a ticket is paid as any (8l.2) and stayed the head's cost for good. Now: **every channel of
  every session of the decoy on which the head signed a count**, whatever the session's class (`XoOut::all`; the ids
  rising, each once). A channel a session opened and no count was signed on is left out and counted in a line (nothing
  was paid on it: a member can submit no count its head did not sign). More than 16 such channels: the claim maker
  refuses as before ("more than 16 channels": no claim, the record's outcome part stands; named: a decoy across many
  midnights or many half-used tickets).
  (2) **A count's time and the record's time.** A decoy's sessions are opened after its draw was made, and the draw is
  made after the record's time (the commitment's, 2.8), so with one clock that does not go back every count of a
  decoy's channel is timed after the record's t. It fails only when the head's clock went back between the commitment
  and a count (a correction of the system's clock, the owner's hand; in the lab MT_BLOCK_TEST_CLOCK_MS, which moves the
  commitment's clock and not the counts'). **The head never writes a count's time otherwise than its clock** (DCT-I1): a
  decoy's count timed "the later of the clock and the record" would stand still while the clock catches up, and a member
  that sees a count's time stand still knows a decoy (E8) and the second of its draw's commitment. Instead the head
  **keeps**, on a decoy's session alone, the time of the last count it signed on each channel (`xo_ct`: written where a
  T_WCOUNT is queued, a roll's final count and the BYE's final count too; read by nothing that is sent), and the helper
  compares each with floor(t / 1000) of the record: a channel whose last count is before it gets one line, `OUTCOME:
  the channel HHHHHHHH.. of member N: its last count is timed S s before its record's time: the ledger gives nothing
  back for it (the head's clock went back; economy-protocol-spec 21.3)`. The channel **stays in the claim** (it is the
  decoy's; the ledger's own rule then leaves it the head's cost and its commitment an answer).
  (3) **Failure cases.** No channel with a signed count (no ticket held; the economy off at the members): the claim
  names none; the ledger takes it as an exam and gives nothing back. A session whose channel is known and whose counts
  hold no time (none was signed): left out, counted. The claim written after its epoch's bundle went (a decoy that
  ends days after its draw: the claim's epoch is its record's day): the file is written into that epoch's folder all
  the same; whether the node sends a late item, and whether the ledger's late epochs still take it, are the node
  lane's and the ledger's (named, not solved here). The public form: no channel is known (the stub), no claim is made.
  (4) **Invariants.** **DCT-I1 (round 979):** no count's time is changed for a decoy: every count carries the head's
  clock at its signing, in every conversation. **DCT-I2:** a claim names only channels of its decoy's own sessions on
  which this head signed a count. **DCT-I3:** `xo_ct` is written on a decoy's session only, and only with the switch
  on; nothing sent reads it.
  (5) **Cases.** The pure rule is in the selftest's line "(round 979)" (an own-class session's channel named; a channel
  with no signed count left out; a count one second before the record's second said, one at it not). **NOT WRITTEN,
  owed and named:** SX19h, a drawn decoy whose member holds a ticket (its claim's file names the member's kept count's
  channel) and SX19i, the same with MT_BLOCK_TEST_CLOCK_MS an hour ahead at the head (the line, the channel still
  named): they need test_wc.py's tickets inside test_exams.py's served conversation, a frame no case has yet.
  **(round 981) Written, not run (test_exams.py's `run981`: run978's two processes with test_wc.py's folder, units and
  ticket one-shot; a join shows a ticket for any session of a head with the economy on, a decoy's too).** SX19h: two
  members with the economy on and a folder each, the head's key file written by the case so that its tickets name
  it: outcome.txt's claim line names one channel at least, the claim's file read by `xc open` holds exactly those
  ids, each is the channel of a count a member KEPT, and the members kept counts on other channels too (the
  person's sessions': not named); in the form without the pay path the case says so and judges the "no pay path"
  line. SX19i **in its state-file form**: SX19h's run, then outcome.keep set back to RECORDED with every channel's
  count time set to a second long before the record's, and a later process: the line "its last count is timed N s
  before its record's time" a channel, the channels still in the claim. **Not written, and what the harness lacks:**
  SX19i live (the head's clock set back between its draw and its decoy's counts): a count is timed by the system's
  clock, which no test switch moves (MT_BLOCK_TEST_CLOCK_MS moves the witness clock alone), and a draw made under a
  shifted witness clock is not known to complete against members whose clocks are not shifted (only a run shows
  it); no switch is added for it.
- **The outcome's resume states (round 979; open items G.36 and G.30 (i); mt-block v2.244; BUILT, NOT RUN; behind
  `MT_BLOCK_EXAM_OUTCOME=1` as all of the outcome).** *What this is and is not:* the table's HS3.5c, the second reading
  ITSELF, is not built (the paragraph above). What is built is what an outcome needs to live past the process that
  judged it: round 978's helper held a decoy's counts in memory alone, so a process that ended between the judgement
  and the record, or between the record and the claim, lost the outcome (a record without its part, or a part without
  its claim, for good), and a decoy closed at a planned process break lost its counts. A record gets one outcome part
  (OUT-I3), so the part must also be able to WAIT (for a resume today; for its last reading when HS3.5c is built): the
  states below are that wait's.
  (1) **The state file.** `outcome.keep` in the decoy's folder (the evidence folder's rights), text, written whole under
  a name of its own process and renamed over: line 1 `DNXK1 STATE ID C16 JROUND TURNS BLOCKS END DRAWN_AT PROC WROTE`
  (the state, 1 to 4; the decoy's id, 16 hex; its draw's c16, 32 hex; the round of its first join; its turns; its
  blocks; its end, 1 to 3; its pending entry's drawn-at in ms; the writing process's mark, 16 hex, random a process;
  the writing time, unix s); one line a session `s BLOCK ID PORT CLASS KEY|- OUTVOTED CHECKER ANSWERED COMPARED
  DIFFERING CHANNELS` (the three sets as numbers joined by commas, or `-`; the channels as `32 hex:the last signed
  count's time`, 0 for none, joined by commas, or `-`); in state 4 one line `w WHY`; the last line `end HEX`,
  BLAKE2b-256 of every byte before it. It holds members' public keys and channel ids, as the draw's record does; no
  text, no row, no key of the head.
  (2) **The states.** **KEPT (1):** a decoy's end, its counts on disk, nothing signed. **OPEN (2):** a planned process
  break: its counts on disk; the decoy has not ended. **RECORDED (3):** the record holds the outcome part. **DONE (4):**
  its claim's file is written, or nothing more will be (why, in its `w` line). Moves: none to KEPT or OPEN at the
  retire; OPEN to KEPT when its decoy's life is over (7 days from its entry's drawn-at: design 2.8) and nothing resumed
  it; KEPT to RECORDED when the record with its part is renamed over the old one; RECORDED to DONE at the claim's file,
  or at a "no claim" whose reason will not change in this state (the form has no pay path; the economy is off; the
  claim maker refuses); KEPT to DONE when no outcome part can be made (no record, another head's, a "no", a block with
  no session, another outcome part there). No state goes back.
  (3) **The helper's order** (one function, `xo_run`, for a fresh end and for a resume). The state file first (KEPT or
  OPEN), then the judgement (pure, from the file's counts: the same verdicts in any process), then the record (round
  978's steps; its temporary file under the process's own name), then the state RECORDED, then the claim, then DONE.
  Each step is the same function of the state file, the record and the head's key, and an Ed25519 signature of the same
  bytes by the same key is the same bytes: a step done twice gives the same file.
  (4) **A later process.** At head-serve's first pause, where the decoys from the draw are made ready (c3b2a (1); never
  before his first answer), with the switch on: his thread starts ONE helper thread; it lists the folders of
  `{evidence}/decoys` (4,096 at most), reads each `outcome.keep` and takes up every state 1, 2 or 3 that this process
  did not write and that was written more than 120 s ago (another live process's helper may be on a younger one). From
  KEPT: the judgement and the record; **a record that already holds the part this state would make** (its c16, this
  decoy's id, the three counts, the blocks' number) holds the part a process wrote before it ended: taken as RECORDED,
  not written again; one that holds another part: DONE, "another outcome part", no claim (OUT-I3). From RECORDED: the
  claim (its file's name is its content's hash: written again it is the same file). From OPEN before its life's end:
  nothing (no line; it waits for the resume, HS3.4d's, which will read this file and add its processes' counts); after
  it: "OPEN past its decoy's life and not resumed: judged on what was answered", then as KEPT, its end 1 (round 976's
  reading: a planned process break ends as "done"), its processes 1.
  (5) **Failure cases.** The state file cannot be written at the retire: said in outcome.txt; a decoy's end goes on in
  this process as round 978's (nothing to resume); a process break's counts are then lost as before round 979, said. A
  state file that does not read (cut, changed, its last line's hash wrong, its id not its folder's name): left as it
  is, counted, never judged from. The record's rename fails: the state stays KEPT and a later process tries again. The
  claim's file cannot be written (the folder gone, a full disk): the state stays RECORDED and a later process tries
  again. The economy off at the moment of the claim: DONE with "no claim: MT_BLOCK_ECONOMY is off"; **turning the
  economy on later makes no claim for an old DONE** (named: else every start would read every old state again). The
  record moved away by hand: DONE, "no record of its draw" (pruned it cannot be: 30 days against an OPEN's 7). Two head
  processes on one evidence folder: each skips the other's young files; if both work one state, both write the same
  bytes under temporary names of their own. The process ends while the resume works: its scan stops between two
  folders (run_head joins its helpers); a step in work ends as (3) says. More than 4,096 decoy folders: the rest are
  not read in this process (named; the folder's own cleaning is not built: design 3.8's "kept until its last reading
  is judged").
  (6) **Why the person's answer and wait cannot move.** With the switch unset: no file, no thread (OUT-I1 as before).
  With it on: his thread's part is round 978's copy under the lock and one thread's start at his first PAUSE (he is
  reading); every file, hash and signature is a helper thread's (OUT-I5 as before). No engine, socket or context is
  touched by a helper; nothing a helper writes is read by a send.
  (7) **Invariants.** OUT-I1 to OUT-I5 as round 978's. **OUT-I6 (round 979):** an outcome's state never goes back, and a
  DONE is never worked again. **OUT-I7:** a record's outcome part and its claim are the same bytes whichever process
  makes them (the state file's counts, the record, the head's key: nothing of a clock or of chance enters). **OUT-I8:**
  nothing is judged from a state file whose last line does not hold. **OUT-I9:** an OPEN outcome is never judged before
  its decoy's life is over.
  (8) **Named limits.** OPEN waits its whole 7 days because no resume is built: its claim then comes at or past the
  ledger's late epochs and may be dropped whole (the verdicts with it): the wait ends with HS3.4d's resume, not before
  (judging it earlier would judge a decoy that may still be resumed once the resume exists; left as the design has
  it). A "no claim" is final. The state file is never removed by the head (the decoy's folder's life is its own;
  **(round 981)** the folder with it is MOVED, whole, 30 days after its DONE: "A DONE outcome's folder" below). On a
  resume from RECORDED the verdicts' lines are not written to outcome.txt a second time; from KEPT they are.
  (9) **Cases (written, not run; test_exams.py).** SX19d: SX19a's run: the decoy's folder holds outcome.keep in state 4
  with two session lines and its `w` line. SX19e: the same, then the file set back to KEPT as another process would have
  left it (its mark and time changed, its last line made again) and a later process of one turn: outcome.txt says "taken
  up by a later process from its state KEPT" and "holds this outcome part already", the state is 4, the record's bytes
  are those before (OUT-I3). SX19f: SX19c's run, the file set back to RECORDED, a later process with the economy on:
  "from its state RECORDED", the claim's line a second time, its file there. SX19g: the file set to OPEN with a drawn-at
  of now: a later process writes nothing and the state stays 2; then with a drawn-at 8 days back: "OPEN past its
  decoy's life", the state 4.
- **A DONE outcome's folder: moved to the old folder (round 981; round 979's "never cleaned"; mt-block v2.245; BUILT, NOT
  RUN; behind `MT_BLOCK_EXAM_OUTCOME=1`).** A decoy's folder (`decoys/<id>` of the evidence folder: its log, its record,
  outcome.txt, outcome.keep) was never taken away, and the resume's scan reads 4,096 folders at most: a head of many
  decoys would stop taking up outcomes.
  (1) **The rule.** A folder may go when its state file READS (its last line holds), its name is the file's id, its
  state is DONE, the file is not this process's own, and its DONE was written **30 days** ago or more, by the time IN the
  file against this process's clock. It is MOVED, never deleted: one rename of the folder to `decoys-old/<id>` beside
  `decoys/`, nothing inside touched or read again. **30 days is THE LAB'S SHORTCUT, named:** a number chosen here (more
  than a decoy's 7 days and than the ledger's late epochs); how long a decoy's files are kept, and when the OLD folder
  itself may be emptied, are the owner's (design 3.8's rights of the evidence folder) and no code empties it.
  **(round 987) Decided (plan 12 Q53, decision 298): 30 days confirmed, and decoys-old's entries removed after 180 days:**
  "Round 987: plan 12's answers in mt-block" (4).
  (2) **Who does it and when.** The resume's helper thread (the outcome's resume states (4)): in its one scan it notes
  the folders that are due, and after the last unfinished outcome was taken up it moves them, one rename each, stopping
  between two when the process ends. His thread starts that thread at his first pause and goes on (OUT-I5): no rename,
  no file read and no wait is his.
  (3) **What is never moved.** A folder with no state file (a decoy that ended with the switch unset, or one still
  PENDING a resume): left, counted nowhere (named: such folders still fill the scan's 4,096). KEPT, OPEN and RECORDED
  (they are taken up, or wait). A DONE of this process. A file that does not read (counted "does not read", left for a
  person to look at). A DONE whose time is ahead of the clock (the clock went back: it waits).
  (4) **Failure cases.** `decoys-old` cannot be made: nothing is moved, every due folder counted "not moved". A folder
  of that id already in `decoys-old`: left where it is, counted "not moved" (never merged, never written over). The
  rename refused (a file inside held open by another program; another volume): left, counted, tried again by the next
  process. The process ends between two renames: each rename is whole or not at all; the rest waits for the next
  process. Two processes on one evidence folder: one's rename fails or finds the folder gone; neither loses a file.
  (5) **Invariants.** **OUT-I11 (round 981):** no file of a decoy's folder is deleted or changed by the cleaning; a
  folder leaves `decoys/` only whole, only by one rename, only into `decoys-old/`. **OUT-I12:** only a DONE outcome's
  folder is moved (OUT-I6: a DONE is never worked again, so nothing that could still be judged, recorded or claimed is
  out of the resume's reach). **OUT-I13:** with the switch unset no folder is ever moved.
  (6) **What the head says.** One line at the process's end, in his log, beside the resume's: `EXAM OUTCOME old folders:
  M moved to decoys-old (DONE for 30 days or more; never deleted), N due and not moved`.
  (7) **Cases (written, not run; test_exams.py).** The pure rule is in the selftest's line "(round 981)" (DONE at 30
  days: due; at 30 days less a second: not; KEPT, OPEN and RECORDED of any age: not; this process's own: not; a time
  ahead of the clock: not). SX19j: SX19a's run, the state file's time set 31 days back as another process's DONE, a
  later process of one turn: the folder is at `decoys-old/<id>` with the same file names and the same bytes of
  outcome.txt and the record, its folder no longer in `decoys/`, the line says 1 moved. SX19k: the same with 29 days: the folder
  stays, 0 moved; then the file set to KEPT 31 days back: taken up (not moved), the state 4, the folder still in
  `decoys/` after that process.
- **Round 978's three small points, settled in the text (round 979; no code).**
  (1) **A stranger session that showed no key** is counted and not named (the judgement, HS3.5a's wiring (3)): its
  block's class is a stranger's, it gives its block no "live checker" mark, it gets no verdict and no place in the
  claim, and outcome.txt says how many there were. Kept so: a verdict names a device by its key (the claim's key hash,
  8l.9), and a session that showed no key holds no channel (WC-I10), so nothing is paid or withheld on it. **OUT-I10
  (round 979):** no verdict and no claim entry is ever written for a session that proved no key. (Named: a block whose
  only strangers showed no key is "not judged"; in a release every member shows its key to a head that names itself.)
  (2) **The trust file's count of exams passed is not raised by a decoy's PASS.** Read again: design 3.8 lists the
  trust file among the records head-serve keeps and says nowhere that a decoy's PASS adds to it; the one-shot exam's
  rule (integrity-spec 9.6) is the one-shot's. The count is read by the head's later choices of members (I22's order),
  so raising it from decoys would make which member serves a person depend on his head's decoys: a decision of the
  design's owner, with HS3.5b's review, and under the stop rule nothing to build without his word. **No code.**
  (3) **denied.txt not readable after a channel opened:** 8l.13's failure cases, completed there (WC-I12): the channel
  goes on; the behaviour is round 978's.
- **The decoys' generator and the number 786 (round 979; no code but a comment).** Round 976 reported the decoys'
  generator "seeded with the fixed number 786". Read line by line: `dk_g(786)` is the object's construction (786 is the
  number of the round that wrote it); c3b2a (1) seeds it AGAIN at the process's first pause, at the moment the decoys
  are made ready, from MT_BLOCK_EXAM_SEED when a test gives one, else from 64 bits of the system's random device; the
  generator's users (a plan's draw, a decoy's language and its turns' texts, the continue drawn at a cut) are reached
  only from a candidate's listing or a drawn decoy's answer, both after that moment (a process that is not ready lists
  nothing and starts no drawn decoy). So no draw ever comes from 786, no suite case can rest on it, and there is
  nothing to replace. **Named, as it is:** the seed is 64 bits of the system's random device (the projects' generator
  takes 256 bits of the system's random bytes); a decoy's texts are its head's own conversation, made from the seed
  file, so what a longer seed would add is that a member which saw many decoys of one head in one process could not
  search the seed; widening it changes no person's answer and no test (the test seed stays): left for the design's
  owner to ask for.
- **The idle exam: its design (round 979; economy-protocol-spec 5.2, 5.4, 21.5; decision 167 (4); DESIGNED HERE, NO
  CODE).** The ledger's round L10 takes a claim of type 2 when its verifier says the record's idle draw holds (its
  facts' last field); mt-block's verifier has no such word because mt-block has no idle exam: design 2.4 and 2.7 keep
  d's bytes 16 to 23 "for d_idle" and say no more. This is its design for the block layer. Nothing of it is built, and
  four points of it are other lanes' or the owner's to settle first ((9)).
  (1) **Who draws, and when.** Only the head of a served conversation, from the ONE draw it already makes at the end
  of answer 1 of a real process (2.7): no new commitment, no new message, no new beacon round. With d that draw's
  value, **an idle exam follows when u64le(d[16..24]) < T_idle**, T_idle = floor(p_idle x 2^64 / 10,000), p_idle in
  ten-thousandths from the ledger's parameters of the epoch the record names (the rules' `exams.idle_draw_bp`, META's
  p_idle; a record that names no epoch, or parameters that give none: no idle draw). Bytes 16 to 23 are independent of
  bytes 0 to 7 (the decoy's) under the hash, and no member can foresee either (2.1). So only heads with real users
  examine (economy-protocol-spec 5.4: a device that only examines does not exist), and an idle exam is never started
  by a timer, by a head's wish or because a device looks idle.
  (2) **One exam a draw.** The ledger knows an exam by (head, conv, c): one record, one outcome part (OUT-I3), one
  claim. When the decoy's draw says yes, the record is the decoy's and no idle exam follows, whatever bytes 16 to 23
  say; when it says no and the idle draw says yes, the record is kept as a "yes" with **result 2** (today: 1, a decoy;
  a "no" keeps nothing) and its exam is the idle one; its claim's type is 2. The record's bytes are otherwise 2.8's.
  (3) **What an idle exam is.** A decoy as every other (8q whole: PENDING, his pauses, the slots, parked at his op,
  judged on what was answered: nothing of it runs while he is answered, by the same code), with one difference, in the
  choice of ONE member: the lead of one stranger block, drawn by the head's own random among that block's candidates
  that are **idle** and that this head has not examined in the last hour (the head's own memory of its exams by key;
  lost at a restart: named). Every other member (the other blocks, I21's checker of another network, a replacement)
  is chosen as for any decoy (HS3.4b's rule: off X_host and its strangers' networks). The examinee cannot tell it from
  real work (E1, E8).
  (4) **When a device is idle.** By its own signed card, as the head's view holds it at the decoy's start: every place
  free (the card's free places equal its places: 8's "free") and the card not ended. It is the member's own word, a
  card's age late; the head cannot prove it and does not need to: what a device gains by saying "idle" falsely, or by
  staying idle to collect exams, is bounded by the ledger's cap for a device and a day (IDLE_EXAM_CAP, ECO-I25), and a
  head gains nothing by calling a busy device idle (the pool gives back the same cost under the same cap). A candidate
  whose card shows no free count: not idle.
  (5) **What the verifier says** (`mt-block draw-verify`'s computation, and the ledger's idle word from it). Idle is
  true only when ALL hold: the record verifies as today (exit 0, or 7 as the ledger takes it); its result byte is 2;
  the parameters of the record's epoch give p_idle; u64le(d[16..24]) < T_idle with d computed again from the record;
  u64le(d[0..8]) >= T_p (the decoy's draw said no: else the record is a decoy's and its type is 1). Nothing of "the
  examinee was idle" is verified: it cannot be ((4)), and the cap is its guard. A verifier built before this computes
  the result as "decoy or not" and finds a result of 2 different (exit 4): the ledger drops such a claim, so no older
  build takes an idle exam by mistake.
  (6) **The outcome and the claim.** The outcome part as any decoy's (HS3.5a's wiring, the resume states); the claim
  of type 2 names the decoy's channels as "What the ledger's round L10 asks of the head" (1) says; the ledger gives
  back under IDLE_EXAM_CAP for the examinee device and the epoch, the excess the head's cost (21.5, as built there).
  (7) **Failure cases.** No idle candidate of any stranger block at the decoy's start: the exam is not run as an idle
  one and not run at all (never another member under an idle exam's name): its entry is PENDING again and ends with
  its 7 days, counted "no idle candidate". The chosen device refuses the join (BUSY, NO_ROOM: it was not idle): no
  fault, the entry PENDING again, that device not drawn again for the hour. The examinee takes real work during the
  exam: nothing (it is judged on what it answered). No p_idle held by the head at the draw: no idle draw in that
  process (counted), never drawn later (SX-I2: never a second chance). Both draws yes: the decoy alone ((2)). A head
  that claims type 2 for a record of result 1, or type 1 for a result of 2: the verifier's word does not fit the
  claim's type and the ledger drops it. A head that examines one device again and again: its hour rule is its own and
  not provable; the cap by device and day bounds the pay (named for the economy: a bound by head and examinee, if it
  is wanted).
  (8) **Invariants (for its build).** **IDLE-I1:** an idle exam exists only from a real answer's draw of a real
  process; no other path starts one. **IDLE-I2:** its draw reads d's bytes 16 to 23 and p_idle of the record's epoch,
  and nothing a head can choose after its commitment. **IDLE-I3:** one draw gives at most one exam; a record's result
  is 1 or 2, never both. **IDLE-I4:** an idle exam obeys every rule of a decoy: nothing of it runs while the person
  is answered, and his op parks or closes it as any decoy (CO-I, SL-O). **IDLE-I5:** the verifier says idle only from
  the record's own bytes and the epoch's parameters, never from a head's word. **IDLE-I6:** with no p_idle given
  (today: null in the rules) no head makes a record of result 2 and no claim of type 2.
  (9) **What must be settled before a line of code (why this stops at the text).** (a) The record's result value 2 and
  the verifier's word for it: the draw's format (8n) and suite/draw_verify.py, with the ledger's lane, which reads the
  verifier's facts. (b) p_idle's path to a head: today the share's figures reach a head by the release's table
  (MT_BLOCK_EXAM_SHARE) and the record names an epoch or 0; p_idle needs its place in one of them. (c) The card's free
  count read as "idle", and its age: the directory's field. (d) The owner's: IDLE_EXAM_CAP and p_idle are null in the
  rules; while they are, IDLE-I6 makes all of this unreachable. **Cases named for its build:** SX50a (a draw whose
  bytes 16 to 23 are under T_idle and whose bytes 0 to 7 are not: a record of result 2, draw-verify says idle), SX50b
  (both under: result 1, no idle exam), SX50c (no idle candidate: PENDING again, counted), SX50d (the examinee busy at
  the join: no fault), SX50e (a verifier of before: exit 4), SX50f (his op during an idle exam: SX11's rows).
  **(round 987, plan 12 Q1, decision 290)** (3)'s choice gains its order: see "Round 987: plan 12's answers in
  mt-block" (1) below.
- **Round 987: plan 12's answers in mt-block (10 Dec 2026; decisions 290, 298, 302; mt-block v2.247; BUILT, NOT RUN;
  each part off by default).** Written before the code; v2.247 with every switch unset is v2.246 in every session.
  (1) **Q1, the idle exam's examinee (decision 290; G.30).** The owner kept the stricter confirmation (a device never
  examined keeps its earnings unconfirmed) and added: the drawer gives a never-examined EARNING device the first idle
  draws, so "no exam was drawn" cannot last. In (3) above, the one member is chosen thus: **eligible** are the block's
  candidates whose card says idle ((4)) and that this head has not examined in the last hour (a time ahead of the
  clock: not eligible); of the eligible, those that are **earning** (they serve strangers' counted work: a stranger-
  class candidate of a head with the economy on) AND **never examined** form the first group, and the head's own random
  picks within the first group when it is not empty, else within all the eligible; none eligible: (7)'s PENDING again.
  `mtproj::idle_pick` (mt-proj.h, pure). **Named:** "never examined" is the caller's word; the only one a head has
  today is its own (no exam of that key in its trust file or in this process); the network's word (the ledger's count
  of passed exams by device, economy-protocol-spec 18.3) replaces it when the ledger publishes it (the ledger lane's).
  The idle exam itself still has no code: (9)'s four points stand and IDLE-I6 keeps it unreachable (p_idle and
  IDLE_EXAM_CAP are null in the rules), so nothing new runs; the selftest alone calls `idle_pick`. **IDLE-I7:** of the
  eligible, a never-examined earning device is chosen whenever one is eligible; the head's random never reaches past
  the first group while it holds one. Cases for the idle exam's build: SX50g (two idle candidates, one never examined
  and earning: it is the examinee at every seed), SX50h (none of the first group: any eligible, the hour's bar kept).
  (2) **Q49, HS3.4c's skip (decision 298; G.36 (ag)): both in order.** Behind the existing lab switch
  `MT_BLOCK_EXAM_CHOOSE=1`, and only while the person's conversation is live (number 0): every chooser of his that
  picks among candidates **ranks a device a decoy holds after every other candidate that passes the chooser's own
  rules**: `join_best` (its tier order too), `start_pick`, the paused block's last resort, the step's pool (sorted,
  then the held ones moved after the rest, each part in its order; the tier's order the same way), I21's checker and
  T2's second checker (drawn at random: the held ones dropped from the draw only when one that is not held stays).
  "Held" is round 978's take rule asked as a question (`xs_last`): a live session of a conversation above 0 names that
  address or its key, or is a stranger's on its network. When the held device is the only one that passes, it is
  chosen, and the `add` of round 978 (5) closes that decoy in the same call: **a person never waits** for an exam.
  Not ranked, named: the test's forced joins (MT_BLOCK_JOIN), a region step's card holders joined to be measured
  (chain-spec 19.3b: named keys), a dispute's third (ring's third list); each still takes the device at once by (5).
  **XS-I6 is replaced:** with the switch on, his choosers read X_decoy to rank, and only to rank. **XS-I7 (round
  987):** with the switch on and his conversation live, a chooser takes a held device only when no candidate that is
  not held passes its rules. **XS-I8:** the rank removes no candidate: every chooser finds a member exactly when it
  found one before (the person's wait and refusals cannot grow; his chain may be other than with no decoy, which is
  the price the owner chose). **Why behind the switch:** which member serves him can differ from a head with no
  decoy, and a member's kind can change the numbers: plan 12's rule (4). Cases (written, not run): SX14e (SX14a's
  decoy holding one of two free candidates of block 1, his replacement asked: he joins the other, no "closed for the
  host" line), SX14f (the held one the only candidate: joined at once and the decoy closed, as SX14c), SX14g (the
  switch unset: SX14d's events).
  (3) **Q51, a served exam's evidence: DNEX4, one form (decision 298; G.36 (af), 8l.14).** No DNEX3 is ever written.
  The record of a served conversation's exam is a DNEX4 of the DECIDING reading's ONE conversation (design 3.8: only
  the last reading's outcome is evidence): its messages, its failed message, its votes with their voters' own
  signatures, its rows file's hash, as that reading keeps them; each key's network by EVF-I5's rule; sealed under
  `rules.txt`'s two names (`mtev::ev4_served`, mt-ev.h); written by 8l.14's writer as it is (`evf_write`, through
  `evf_served`). **Where:** at the outcome's RECORDED state, when its outcome part holds a FAIL. **What is still
  missing, named:** the reading's kept parts (HS3.5c's, the second reading; HS3.5d's, the third): not built, so every
  such call has none and the outcome says one line, `OUTCOME EVIDENCE: no DNEX4 for this device's node: no reading's
  kept parts (...)` (with MT_BLOCK_EXAM_OUTCOME=1 and a FAIL only). Failure cases are 8l.14's, plus: a reading with no
  failed message among its messages, no vote, a vote of a wrong size, the accuser as its own examinee, a part of a wrong
  size: not written, said. **EVF-I7:** a served exam's evidence record holds one conversation's votes, never two.
  (4) **Q53, decoys-old emptied after 180 days (decision 298; G.36 (ag)).** "A DONE outcome's folder" (1)'s "no code
  empties it" is replaced: on the same helper thread, in each pass, BEFORE that pass's moves, every entry of
  `decoys-old/` that is a plain folder (never a link or a junction), whose own `outcome.keep` reads, names its folder's
  id, says DONE and was written **180 days** ago or more by the time in the file, is **removed** with all it holds
  (the program's own data on the member's device; the privacy notice says so: the program lane's text). An entry with
  no state file that reads, another id, a state other than DONE, or a time ahead of the clock: left and counted. At
  most 4,096 entries a pass. **This is a member's own data, not the lab's:** the lab's rule "move, never delete" is for
  the lab's own folder and is kept (the selftest works in the system's temp directory alone). **OUT-I14 (round 987):** only a
  `decoys-old` entry whose own state file says DONE for 180 days is removed; nothing in `decoys/` is ever removed;
  with MT_BLOCK_EXAM_OUTCOME unset nothing is removed. The process's end line now reads `EXAM OUTCOME old folders: M
  moved to decoys-old (DONE for 30 days or more), N due and not moved; R removed from decoys-old (DONE for 180 days or
  more), U left there unread`. Case (written, not run): SX19l (SX19j's moved folder, its time set 181 days back: gone
  at the next process, a 179-day one kept, a folder with no state file left).
  (5) **Part 2 Q-A, the engine's planned card (decision 302; A.20).** NEW variable `MT_BLOCK_PLANNED_CARD=<PCI bus
  id>` (`0000:01:00.0`, or `01:00.0` for domain 0; any case), **unset by default; no row of the release profile until
  its trial**. The engine plans for one card (program-spec 143.12: the most memory of its own, the first of equals);
  the two programs list cards from different lists (DXGI or sysfs against ggml's backends), so the bus id is the key
  both can read (ggml's `device_id`). With it given and **two cards or more** in the process: the GPU device whose bus
  id is the one given is the model's only device (`llama_model_params.devices`) in every load of the process (the
  member's and head's model, the own run's dry loads, the head's writer), and the card the process reads and names (its
  free memory for the fit, `card_free_mb`, the keep-warm helper, the kind's device text) is that one. **Not bound, one
  line each, the process as before:** unset (said only when two cards or more are seen: "not bound to the engine's
  planned card"); one card or none ("nothing to bind"); an RPC device; CPU ONLY; no card or more than one with that id.
  The engine's handing of the bus id (and its reading of it) is the engine lane's; the card registry's own adapter
  (8c: DXGI's adapter with the most dedicated memory, the engine's rule on Windows) is unchanged. **No two-card device
  is in the lab: it stays off and says so until one is tried** (part 2's comparison: the texts with it off and on).
  `card_pick` (pure). **CARD-I1:** with it unset no load is given a device list and no card is chosen otherwise than
  before. Case (owed, needs hardware): PCARD1 (a two-card laptop, the engine's planned card given: the member's CARD line
  names it, its steps run there, the comparison set's texts with it off and on).
- **Round 989: plan 12 step 3's items in mt-block, where each stands (10 Dec 2026; mt-block v2.248 builds part 2's switches
  only: chain-spec 27.10 (4), 27.11, 8r (14)).** **HS3.4d:** not buildable in this lane: head-serve's reach takes no stranger
  (7z), so no class vector with a stranger block exists to count or draw (design 3.5); it comes with stage B's strangers
  (the directory's and the node's lanes first); its resume half (RESUME_PREP, RESUMING) is a round of its own after the
  vectors. **HS3.3e5:** waits for HS3.4d's vector (round 978). **HS3.5c, the second reading:** a new kind of conversation in
  head-serve (one block, a reader off X_host and the decoy's members' networks, the recorded steps at the recorded pace,
  its own checker, the mark M_READING) and the decoy's record of each stranger block's input rows as sent (design 3.8,
  about 5 MB a block on disk): a round of its own, its spec first; with no stranger block in any decoy there is nothing for
  it to read yet. So round 987's DNEX4 for a served exam (its (3)) still has no reading's kept parts and writes nothing.
  **chain-spec 27.11's stage 4** (the summary before a cut): not built: a hidden answer inside head-serve's turn on the
  person's own sessions, a NEW event `summary` and a NEW resume entry `summary` (the program's closed lists first: the
  program lane adds both before code that sends them is committed) and its switch (proposed MT_BLOCK_SUMMARY, off; no profile
  row until LN-M4); a round of its own. **Q1's idle exam:** its examinee rule alone is built (round 987, mtproj::idle_pick);
  the draw itself (p_idle, IDLE_EXAM_CAP, its stranger session) has no code (IDLE-I6).
- **Round 990: plan 12 step 3 built in mt-block (10 Dec 2026; mt-block v2.249; each part behind a NEW switch that is off; with
  every new switch unset v2.249 is v2.248 in a session; BUILT, NOT RUN).** Specified here before its code.
  (1) **Stage B in head-serve: strangers by reach (program-spec 9.1's `network`; 7z's `not_built` `reach`).** NEW lab switch
  `MT_BLOCK_REACH_NETWORK=1` (read once a process at head-serve's start; any other value or unset: off; **no row of the
  release profile: decision 224's "nothing launches outside the lab before the exams are built" holds, and the price, the
  quote and the queue are the program's and the economy's, program-spec 9.7, open item G.30 (c)**). *Off:* the open's
  `"reach":"network"` is refused `not_built` `reach` as before. *On:* it is taken. **The classes:** a card's key is 1 this
  device's, 2 own (its route's OWN), 3 a friend's (MT_BLOCK_FRIENDS), and **4 a stranger's** (any other key of a node; under
  `mine` and `friends` such a card stays class 0, "not within the reach", as before). `reach_takes("network", c)` is true for
  1 to 4. A given member (the engine's entry) is a stranger when it is marked neither `own` nor `friend` (7z's rule, the lab's
  already). **The order (program-spec 9.1: "those first, the public network for what is missing"):** every chooser that joins a
  member of the person's conversation (start_pick at the start, join_best's replacement, the pause's last resort) ranks a
  stranger after every own or friend's candidate that passes its own rules: a rank, never a removal (`xs_rank` + 2; round
  987's decoy rank keeps its place inside each group: an own device a decoy holds comes before a free stranger, a stranger a
  decoy holds last). The rank is applied in the person's conversation only (co_live 0; a decoy's chooser has its own rule,
  (2) below) and only with the reach `network`. **A friend who leaves the friends file** is a stranger then, still within
  `network`: his session stays (no REACH release; 7z's HS-I25 release is `friends`'s). **The pay:** a stranger's session is
  counted by 8l's work count as built (MT_BLOCK_ECONOMY; the member serves uncounted and says so when the head shows none:
  8l), nothing new; the credits the person pays are the program's. **The log:** `SERVE: choose: ... within the reach network
  (... every stranger's card, ranked after the owner's and friends' devices: stage B, MT_BLOCK_REACH_NETWORK=1)`. Messages: none
  new (the HELLO, the join, the work count as built). **Failure cases:** the switch off and `network` asked: refused as
  before; no card of any class for a block: 19.3c's wait and `end` failed `no_chain` as today; a stranger refusing (NO_ROOM,
  BUSY): the next, as any candidate; a stranger that leaves: replaced as any member (no reach release). **NET-I1:** with the
  switch off no open with `network` is taken and no class 4 exists. **NET-I2:** in the person's conversation a stranger is
  never joined while an own or friend's candidate passes the same chooser's rules at that moment. **NET-I3:** the reach
  `network` never releases a member for its class. Cases (written, not run): HS40 (the switch on, two cards of block 1, an own
  one and a stranger's, `choose` true: the own one joined, its kill: the stranger joined as its replacement, the `chain` event's
  members 1), HS40b (the switch off: `refused not_built reach`), HS40c (a friend's key taken out of MT_BLOCK_FRIENDS under
  `network`: no REACH line, his session goes on).
  (2) **HS3.4d's class vectors (design 3.5; the table's HS3.4d, its first half).** NEW lab switch `MT_BLOCK_EXAM_VECTORS=1`
  (read once; off: nothing below, the figures' `v` lines read and written back as they are). **The count:** at answer 1 of
  the person's conversation of a process whose figures are kept (MT_BLOCK_EXAM_FIGURES), the head reads each block's
  FOLLOWING sessions of his conversation under its lock: a block's class is 4 when one of them is a stranger's (the class
  rule of xo_judge and endc_send: the open's marks, then the card's class), else 3 when one is a friend's, else 2; a block
  with none: no vector this process. The vector is the classes in block order (`"424"`); its model is the draw's record's
  model (16 bytes, as 32 hex). **The NEW line kind** of the figures file (8o, DNFIG1): `v <model 32 hex> <vector> <count>
  <day>`, one line a vector of a model, at most 64 vectors a model; a version before 990 keeps such lines as they are
  (FIG-I7). At a count, every vector of that model is multiplied by **0.98** (a half-life of about 34 processes: the lane's
  figure, named; the design gives no number) and the seen one gets 1 more and today's day; a vector under 0.01 is dropped;
  over 64, the smallest is dropped. A `v` line that does not read (a model not 32 hex, a vector not 1 to 8 of `2`, `3`, `4`,
  a count not a number): dropped and counted bad (8o's rule). **The draw:** when a drawn decoy's plan is made (dk_draw), it
  draws a vector of this model with as many blocks as this head has, **at least one `4` in it** (design 3.5: "a vector with no
  stranger block is never drawn"; HS3.3e5's "one stranger block"), with weight its count, from the decoys' generator. None:
  the candidate dropped for the process (its pending entry left: carried), counted "without a vector". **The chooser:**
  dk_pick takes for block b only a candidate whose class (`xs_class`) is the vector's class of b; none: JOINING ends with
  `no candidate of class <own|a friend's|a stranger's> for block b outside the host conversation's devices and networks`, the
  decoy back to PENDING (HS3.3c3b2a (7)), **counted by class** in the end line `EXAM VECTORS: ...`. It acts with
  MT_BLOCK_EXAM_CHOOSE=1 (dk_pick is HS3.4b's; without it a decoy's members are his given ones and the vector is drawn and
  said, not used). **Failure cases:** no figures kept: nothing counted, no vector, every candidate dropped "without a vector"
  (said once); a head with one block: vectors of length 1 (`"4"` alone is drawn); the own run (no member): nothing counted.
  **VEC-I1:** no vector without a `4` is ever drawn. **VEC-I2:** a decoy's member of block b is of the vector's class of b.
  **VEC-I3:** with the switch off no well-formed `v` line changes and no choice reads a vector. **Not built (named):** HS3.4d's second
  half, several decoys pending and one resumed by its record (RESUME_PREP, RESUMING's three ways, HS3.3e2d (7)): a round of
  its own after the vectors, as the table orders it; a carried decoy still starts as a new process's PENDING one. Cases
  (written, not run): SX14h (two processes of the person with a stranger block, the figures' `v` line counted twice and
  decayed), SX14i (a decoy drawn: its PENDING line names its vector, its block-1 member of that class), SX14j (no stranger
  in his chains: "without a vector", no decoy).
  (3) **HS3.3e5 (design 3.5, "one stranger block and the lab's candidates"):** built by (2): a drawn decoy's vector holds a
  stranger block (VEC-I1), and its candidates are HS3.4b's pick from head-serve's cards within the reach (with (1) on, the
  strangers' cards). Nothing else.
  (4) **HS3.5c, its first half: the deciding reading's kept parts (design 3.8), and Q51 fed (decision 298; round 987's
  (3)).** Behind `MT_BLOCK_EXAM_OUTCOME=1` (round 978's lab switch). When a member of a **decoy's** conversation (co above 0)
  is outvoted (I22's penalty, the same moment as the plain head's EXEV keeping, plan 06.7), the head keeps, on that session's
  record, the reading's parts exactly as 9.6b's EXEV takes them: its messages from the first to the failed one (pos0, rows,
  each input's SHA-256), their tokens, the failed message's number, the votes of its kind on it with their voters' own
  signatures, the rows of those messages as EXRW's bytes (exrw_make) and their SHA-256, the conversation's id, the block's
  identity, split, last, width, the kind, and each key's network text (EVF-I5's sources, as round 981's). At the decoy's
  retire they go with that session's counts to the outcome's helper thread (in RAM; never in outcome.keep). At the outcome's
  RECORDED state with a FAIL, the helper takes the first outvoted stranger-class session that has kept parts: writes the rows
  as `<decoy folder>/<rows hash>.exrw` (the owner's rights; a FAIL's rows become its EXRW, design 3.8), then hands the parts
  to round 987's evf_served (ev4_served, evf_write): the DNEX4 of the decoy's own conversation, its deciding reading while no
  second reading exists. `OUTCOME EVIDENCE: its DNEX4 for this device's node: written: ...`, or `no DNEX4 ...: <why>`.
  **Failure cases:** no session with kept parts (an outvote before this build's process, a taken-up OPEN outcome: the parts
  are RAM only): `no reading's kept parts in this process`; a message's rows that do not read from the spill: not kept, said;
  more than 4,096 tokens: not kept, said; an unsigned vote: ev4_served's `a vote of a wrong size`; the rows file not written:
  no DNEX4, said; MT_BLOCK_ECONOMY off: said. **EVF-I8:** a served DNEX4 holds the votes of one message of one conversation,
  the decoy's own, and its rows file's hash is the SHA-256 of the file written beside it. **Not built (named): the second
  reading itself** (a NEW kind of conversation in head-serve: one block, a reader off X_host and the decoy's members'
  networks, the recorded steps fed at the recorded pace, its own checker, the mark M_READING) and the record of every
  stranger block's input rows for it (design 3.8, about 5 MB a block on disk): a round of its own, its spec first (its states
  are "The outcome's resume states" above). So a message no live checker compared stays a VOID. Case (written, not run):
  SX19m (a forced outvote in a drawn decoy, MT_BLOCK_EXAM_OUTCOME=1 and MT_BLOCK_ECONOMY=1 with rules.txt: the .exrw in its
  folder, the .ev in the node's folder, read by a real node with --pay-evidence).
- **Round 991: plan 12 step 3's leftovers in mt-block (10 Dec 2026; mt-block v2.250; BUILT, NOT RUN; the piece built behind
  round 990's switch, off).** Specified here before its code.
  (1) **HS3.4d's resume half (RESUME_PREP, RESUMING): NOT BUILT, stopped with its readings.** What stands: a drawn decoy whose
  plan has more than one process ends at its planned break as `CLOSED: a planned process break` and its outcome is kept OPEN
  (outcome.keep, round 979); its pending entry is carried, and a later process starts it as a new PENDING decoy from turn 1. What
  the resume needs that no code holds: (a) **the decoy's record on disk** at its break: today its history (its prompt's and its
  answers' words, its turns' places, its answers' records) lives only in its conversation object in RAM; the folder's record
  file holds its turns' texts, never its answers; (b) a candidate state RESUME_PENDING read from that record at a later
  process's pause (its plan's next turn, its outcome's OPEN state taken up: OUT-I6 to OUT-I9); (c) RESUME_PREP: the record's and
  its next turn's head part computed in pieces under the gate, nothing sent; (d) RESUMING: new sessions and **a replay in the
  shape of a real resume** (head-serve's records replayed in their shapes, HS-I31 to HS-I34, or the text path's one prompt),
  drawn by the share of real resumes of each shape: a replay whose shape no real resume has would tell a member it serves a
  decoy (design 3.1); (e) its three ways at his op and the gate (HS3.3e2d (7)) and SX11's mid-RESUMING. (a) and (d) are the
  parts a member can see; neither may be guessed in a build-only round. Its next round: its spec first ((a)'s file and its
  seal, (b)'s states, (d)'s shapes and their share), then its code.
  (2) **HS3.5c's second reading: NOT BUILT, stopped with its readings.** What stands: an outvoted session's reading parts kept
  in RAM at its outvote (round 990 (4); at most 4,096 tokens; the first outvote of a session) and the DNEX4 of the decoy's own
  conversation. What the reading needs: (a) the record of **every stranger block's input rows as sent and their step times**
  for every drawn decoy (design 3.8: about 5 MB a block, on disk, the owner's rights), written as the steps go (not only at an
  outvote); (b) **a new kind of conversation** in head-serve: one block, no head part (no front, heads or tail), its reader chosen
  by HS3.4b's rule off X_host and the decoy's members' networks, the recorded STEP messages fed at the recorded pace, its
  answers compared row for row with the recorded ones by its own checker, the mark M_READING, the gate before each send (3.4:
  full_screen and the month's ceiling only), its stall rule (a recorded prompt message cut: the reading CLOSED, VOID); (c) the
  outcome's states while it waits (round 979's "The outcome's resume states") and its result into the outcome part (a compared
  message's PASS or FAIL in place of a VOID). (b) is a second session driver beside conv_loop; it cannot be made safely without
  a run in this round. Its next round: its spec first (the record's file, the reading's states and messages, its failures, its
  invariants), then its code.
  **Round 990's Q51 feed traced end to end (no change):** a decoy's member outvoted (Engine::penalize with co_live above 0 and
  MT_BLOCK_EXAM_OUTCOME=1) keeps its parts on its session (xo_sv, xo_rw, xo_nets: the messages to the failed one, their tokens,
  the votes of its kind with signatures, the EXRW bytes and their hash, the networks); the session stays in its block's list
  after it is gone (only finished probes are taken out), so at the decoy's retire its parts move into its XoSess with its class
  and its outvote; the helper at RECORDED with a FAIL takes the first outvoted stranger (class 4) with parts, writes
  `<rows hash>.exrw` in the decoy's folder, then evf_served's DNEX4 through evf_write into the node's folder. It covers a served
  conversation's exam as far as its deciding reading is the decoy's own. **Its limits, named:** no DNEX4 without a stranger in
  the decoy (MT_BLOCK_REACH_NETWORK off: none), with MT_BLOCK_ECONOMY off, past 4,096 tokens to the failed message, for a
  taken-up OPEN outcome (RAM only), or for a session's second outvote (the first kept); a message no live checker compared
  stays a VOID until (2).
  (3) **chain-spec 27.11 stage 4's hidden answer: BUILT behind MT_BLOCK_SUMMARY=1** (chain-spec 27.11's round 991 paragraph:
  the trigger, the hidden turn told to nobody, the summary cut, the event; SUM-I3, SUM-I4; the request's wording provisional).
  (4) **directory-spec 5c.23's three checks for mt-block (round 986c): all three hold, no change.** (a) read_cards takes every
  `.card` of MT_BLOCK_CARDS (and of MT_BLOCK_LOCAL_CARDS under choose) with no position, count or time rule: the only bound is
  proven2's eight new kind-2 proofs a read, which delays a card ("CARD waits") and never drops it. (b) The chain chooser
  (choose_chain) keeps a block's 16 best by compute + trip / 2 from its own HELLO_OK figures and measures, ties by the member's
  place in its block's order (members joined, not the folder) and then the key; start_pick and join_best rank by the measured
  answer time, else the HELLO_OK figures. **Named:** a candidate with neither (its probe not answered within start_block's 3 s)
  ranks after every measured one by its creation order, which is the order a first folder read met its card: a tie-break among
  unmeasured candidates only, never above a measured one (5c.23's B members are unmeasured by mt-block until probed, as A's).
  (c) speeds.txt writes a line only for a candidate with an answer it measured (step8, filled at an answer's arrival from the
  message's last byte out, never a replayed step's) and a card's key: a B member it never chose writes nothing (DIR-I71).
  Owed with the node's trial (round 986c's): a head with --dir-two-halves feeding mt-block's folder, a B member chosen by
  mt-block's own ranking.
- **Round 992: the two pieces round 991 stopped, each its spec first (10 Dec 2026; mt-block v2.253 (its earlier builds: v2.251 writing the rows record on the decoy's own thread, v2.252 the writer thread with two lines g++ warns of); every part behind a NEW lab
  switch that is off; with both unset a session is v2.250's: RSM-I6, RR-I5).** Written before the code. (1) is HS3.4d's resume
  half (design 3.2's "Resumed", 3.3's RESUME_PENDING, RESUME_PREP, RESUMING); (2) is HS3.5c's second reading (design 3.5, 3.8).
  (1) **HS3.4d's resume half: NEW lab switch `MT_BLOCK_EXAM_RESUME=1`.**
  *What a member may never learn (the rule every part below serves):* a resumed decoy is served to its members exactly as a real
  conversation resumed in a later process: new sessions joined as at any start (no member keeps a state across processes, CH-I70),
  then the history in one of the two shapes a real resume has (7z, HS-O2 (2a)): **the text path** (D6: one prompt message holding
  the system text, every resumed turn and its answer, and the next turn), or **the records shape** (the conversation's first
  prompt, then every recorded step replayed ahead in its first shape, then the next turn's step). The shape a decoy takes is drawn
  by the share of each shape among his own real resumes, so the share a member sees is the real one; a shape the build cannot
  make is never replaced by the other (that would raise the other's share): the decoy is then not resumed, as every decoy is today.
  Nothing a person sees changes: his conversation, its events and its text are untouched; his figures gain one line (below).
  - *The states (design 3.3, as built here):*
    ```
    D_GAP or D_PARKED --its plan's turns in this process done, its plan has more processes (CLOSED: a planned process break),
        every answer kept whole--> its record written (resume.keep, below); its outcome OPEN (round 979)
    (a later process, its first pause) --the scan (below) reads the record--> RESUME_PENDING (a candidate: its plan for this
        process drawn with the history's room, its shape drawn)
    RESUME_PENDING --its shape is the records shape (not built)--> dropped for this process (counted "records shape"); its record
        stays for a later process, its outcome OPEN
    RESUME_PENDING --a pause, the gate, the turn fit and the stall fit over its whole prompt hold--> RESUME_PREP (as STARTING is
        built: nothing sent; no head part in pieces, named) --> JOINING (new sessions; an end there: PENDING again with nothing
        sent, its record kept) --> RESUMING by the text path = D_PROMPT of one prompt (the history and its next turn): from
        there every state, edge and abandon is D_PROMPT's and its successors' as built (a stall at his op closes it at once and
        retires its project and opening: never resumed again)
    its answers here --> D_GAP, D_PARKED as any decoy's; at its next planned process break its record written again (the old
        turns and this process's); at any other end (D_DONE, CLOSED) its record moved to resume.used (never read again)
    RESUME_PENDING --its life passes (7 days from its draw), its project or opening retired, its model gone--> never started; its
        outcome judged by round 979's scan at its life's end
    ```
  - *(a) Its history as it goes (`MT_BLOCK_EXAM_RESUME=1` only):* at each answer's last end (its answer whole: not a stopped
    answer whose continue follows) the decoy keeps, in its object (RAM, synthetic: no word or row of his), the turn's text and
    the answer's words exactly as told to its sink (the conversation's told text from the answer's start: what an engine would
    hold as that answer's text). A retract that reaches back before the answer's start marks the history broken: no record.
  - *(b) Its record, `resume.keep` in its folder (text, as outcome.keep; written whole under this process's name, renamed over):*
    ```
    DNRK1 ID C16 DRAWN_AT PROCS NB MODEL LANG PROJECT OPENING VEC NONCE WROTE
    t USER_HEX ANSWER_HEX                     (one a turn, in order: the whole history, earlier processes' turns first)
    end HEX                                   (BLAKE2b-256 of every byte before it)
    ```
    ID the decoy's 16 hex (its folder's name); C16 its draw's 32 hex; DRAWN_AT its pending entry's ms; PROCS the processes left
    (1-32); NB its blocks (1-8); MODEL the 32 hex of the draw's model (dk_m32); LANG its seed language's id (1-32 of
    `A-Za-z0-9_-`); PROJECT and OPENING 16 hex or `-`; VEC its class vector or `-`; NONCE the writing process's 16 hex; WROTE
    unix s; each text as lower-case hex of its UTF-8 bytes (a user text not empty); 1 to 64 turns; the file at most 1 MiB.
    Written only at `CLOSED: a planned process break`, with the switch on, every answered turn kept whole, the model known, and
    the file within its bounds; else said in the decoy's log and nothing written (its outcome stays OPEN until its life's end, as
    before). Synthetic only: no word or row of his conversation is ever in it (HS-I34's scope).
  - *(c) RESUME_PENDING, the scan:* at each pause where the pending entries are listed (dk_scan), with the switch on, each folder
    of `<MT_BLOCK_EVIDENCE_DIR>/decoys` (at most 4,096 entries listed, at most 8 candidates a process) whose `resume.keep` reads is
    a candidate when: its seal and every field check; ID is the folder's name; MODEL is this process's; NB is this head's blocks;
    DRAWN_AT + 7 days is ahead of the wall clock; its PROJECT and OPENING are not retired in his figures (a retired one, by a mark
    or by its uses, is never resumed: SX-I45, named for the use-retired); the folder's `pending.dnxp1` reads as a pending entry of
    this model; it is not the live decoy's nor a candidate already. A file that does not read is left as it is (counted).
  - *(d) Its plan and its shape (drawn once a process, as any candidate's):* the shape first: the text path when u < the share of
    real resumes read as text (below), else the records shape. Then the history's positions H (the system text and every turn,
    read by the prompt reader as a real resume's) and `draw_plan_resumed`: the processes = PROCS; the turns drawn as draw_plan's
    within the context less H, every turn here a later turn (its positions from `h later`, never `h first`, whose counts are the
    first prompts with their history); a context left under 64 positions: dropped ("no room"). Each turn's text by the seed's
    shaped turn in LANG at its positions, measured as a later turn's; the first turn's figure (made[0], read by the fits) the
    whole prompt's positions (history + its turn), so the stall fit covers the whole message a cut would stall. Its language not
    in the seed, a text the reader refuses, or the whole prompt and its answer's room past the context: dropped, said.
  - *His figures' share (written only with the switch on):* NEW line `x rshape <hits> <total>`: at each of his processes opened
    with a resume, one sample, a hit when the resume was read as text (D6: no record, a record that does not check, the cuts not
    chosen), decayed as every share (HALF_FIG). The share used is (hits + 50 x 0) / (total + 50): its prior 0 (the lane's figure,
    named: no real resume seen, no decoy resumed by text). An older version keeps the line verbatim (FIG-I7: an `x` line it does
    not use); this one reads and writes it back.
  - *(e) RESUMING by the text path:* its prompt is `mtpr::first(history, its next turn, "", its system text)`, read as his text
    path's (D6), its units the cut's whole turns as his (chain-spec 23.5); its first answer's limit its plan's; its answers
    numbered from 1 (design 3.2's j). Every member sees one prompt message of that size, as a real text-path resume: the message,
    its pace, its joins and its abandon are D_PROMPT's as built (HS3.3e1, HS3.3e2b-d).
  - *(f) The outcome:* at the resumed decoy's end, with MT_BLOCK_EXAM_OUTCOME=1, its folder's `outcome.keep` in the state OPEN of
    its own ID is read and its sessions and turns are added to this process's before the helper takes them (its first join's
    round kept); one that does not read: judged on this process's alone, said. Its record.txt is appended to, never overwritten.
  - *Failure cases:* the record not written (the switch off; a turn not kept whole; a retract past an answer's start; over its
    bounds; no model; its folder not writable): said, the outcome OPEN as round 979's; the record cut, changed or of another model,
    blocks, project or life: not a candidate (counted, left); the records shape drawn: dropped for the process (counted); no
    room, its language gone, a text refused: dropped (said); its pending entry gone between the scan and its start: listed again
    later (dk_new's rule); JOINING ended: PENDING again, its record kept; a stall in its prompt: CLOSED, its project and opening
    retired, its record moved to resume.used; the host's close or a fault: CLOSED, its record moved to resume.used (design 3.2's
    "closed before its plan's end is resumed later" is not built: named); two head processes of one model on one device may both
    start the same record (as two may start one pending entry today: named).
  - *Invariants:* **RSM-I1** a resumed decoy's history reaches a member only in the text path's one prompt, after new sessions
    joined as at any start; never by a shape no real resume has. **RSM-I2** a decoy is resumed by text only with the probability
    of his own real resumes read as text; a records draw is never served by text. **RSM-I3** resume.keep holds the decoy's own
    turns and answers only; it is written only at a planned process break, read only when its seal, model, blocks, project and
    life check. **RSM-I4** a decoy whose project or opening was marked, or that stalled, is never resumed. **RSM-I5** the outcome
    of a resumed decoy holds every process's sessions once. **RSM-I6** with MT_BLOCK_EXAM_RESUME unset nothing above is reached:
    no history kept, no record written or read, no `x rshape` counted (a line read is written back as it was).
  - *Not built, named (the records shape, a round of its own):* the decoys' records (their answers' `rec`, the open's record for
    a decoy), the dk_start branch that sets the records path's fields (rec_plan over the decoy's records, the journal ahead, the
    later resumed turns), and above all **RESUMING's abandon with the replay ahead**: at his op the replay may hold up to
    MT_BLOCK_REPLAY_AHEAD steps in flight, and D_FINISHING finishes one step (its slot, its upto); a replay ahead cut at his op
    has no rule for the steps after the first (finished through every block, or a stall) and no slot for them. Its spec: each
    in-flight replay step finished through every block as D_FINISHING's (decision 256 (1)) with one slot over the last, or the
    replay ahead held to one step while a decoy replays (a pace a member would see: it must then be measured against a real
    replay's first). Until then the records shape is never served (RSM-I2). RESUME_PREP's head part in pieces is STARTING's as
    built (none), named.
  (2) **HS3.5c's second reading: NEW lab switch `MT_BLOCK_EXAM_ROWS=1` for its record; the reading itself not built.**
  - *(a) The record of every stranger block's rows (design 3.8), as the steps go:* at Engine::submit (the head's lock held) each
    message of a decoy's live conversation (co_live above 0) with its rows is queued with its log index, its step and its moment
    (the same rows buffer: no copy; at most 64 MB queued an engine, past it the message is not queued and the block's record is
    marked incomplete); at each of the decoy's answer ends (its yield, its object live) and at its end (dk_end) its thread takes
    the queues under the lock with each queued message's votes known then (the member's key and its answer hash), finds each
    block's class (its vector's, else a session of the block of class 4), and hands them to the decoy's own writer thread (started
    at its first hand-over, its jobs in order, joined at run_head's end before the decoy's log closes), which, no lock held and
    nothing of his waiting on it, appends each stranger block's messages to `rows-<block>.dnrr` of its folder; another block's
    are dropped (the hand-over at the end comes before the decoy is marked done, so dk_retire's move of the decoy never races it). Messages of another conversation number are
    dropped (counted).
    ```
    DNRR1 | width u32 | block u32 (1-8) | decoy id (8 bytes)                       (once, at the file's start)
    pos0 u32 | n u32 | step u32 | t_ms u64 | h_in (32: SHA-256 of the rows) | nv u16 | nv x (key 32 | hash 16) | rows (n x width x 4)
    ```
    little-endian; t_ms from the decoy object's creation (its steady clock); the rows as sent (bfloat16-rounded when
    MT_BLOCK_ROWS_BITS=16); at most 64 MiB a block's file (past it: no more records of that block, said once); the votes known at
    the flush only (a vote come later is not in it: counted in the line). A reader (the reading's round, the selftest's) checks
    each record's h_in.
  - *Invariants:* **RR-I1** only a decoy's messages are queued (co_live above 0): no row of his conversation is ever written
    (HS-I34). **RR-I2** no file is written under the head's lock. **RR-I3** a record's rows are the rows as sent and its h_in
    their SHA-256. **RR-I4** the queue holds at most 64 MB an engine and every queued buffer is released at the decoy's next
    answer end or its end. **RR-I5** with MT_BLOCK_EXAM_ROWS unset nothing is queued or written.
  - *(b) The reading itself (design 3.5, 3.3's last paragraph; HS3.5c): its spec, written here; NOT BUILT.*
    *States:* `R_PENDING` (a decoy's end left a stranger block with messages no live checker compared: a reading entry beside
    its record, its life 30 days) --a pause, the gate before each send (full_screen and the month's ceiling only: no compute),
    a reader of that block's kind chosen by HS3.4b's rule off X_host and off the decoy's members' networks--> `R_JOINING` (one
    session, one block, no head part: no front, heads or tail) --joined--> `R_PROMPT` (the record's prompt message under the stall
    fit, as a decoy's) --> `R_STEPS` (each recorded step message fed at its recorded pace: no sooner than its t_ms after the
    prompt's answer) --his op--> a step in flight ends on the I/O thread (its answer; no slot), parked; the rest later in a
    continue's shape; a recorded prompt message in flight: dropped (2.6), a stall, the reading CLOSED (VOID for its reader)
    --> `R_DONE` (every recorded message answered; BYE as a left conversation's) --> its result into the outcome part: each
    compared message PASS (the reader's answer hash the examinee's) or FAIL, in place of its VOID; a FAIL a mark (3.6) and its
    DNEX4 from the reading's own parts (HS3.5d's form, the owner's decision).
    *Messages:* the existing join (its conversation id its own), STEP messages of the record's rows as recorded, the answers and
    votes as any; the mark `M_READING` on its project and opening at the reading's start.
    *Failure cases:* no reader outside X_host and the networks (waits; its life); the reader lost (another, a later pause); a
    record whose h_in does not check (no reading: VOID); his op mid-prompt (a stall: CLOSED, VOID); the gate closing (parked).
    *Invariants owed:* RD-I1 the reader never belongs to X_host or a decoy member's network; RD-I2 its feed is the recorded rows
    and pace only; RD-I3 a reading's verdict replaces only its own messages' VOIDs; RD-I4 its stall is a mark.
    *What is missing (why it stops here):* a second session driver beside conv_loop, with its own sends on the I/O thread at a
    recorded pace, its own hold and drop at his op, its stall rule and its slot-free park; every one of them is what a member sees
    and must be measured against a real conversation's (SX11's reading rows, SX21, SX33) before it is called built. Its next
    round: the driver's code behind this record, then those cases.
- **The Mac's package of mt-block (round 976; open items G.6 and G.35 (a); WRITTEN, NEVER RUN ON A MAC).**
  tools/mt-block/mac/pack-block-mac.ps1 named nine files and was stale since round 615. It now follows mt-block.cpp's own
  include closure (every quoted include that resolves beside the including file, through tools/mt-dir, tools/crypto and,
  when the pay path is asked for with -Pay, tools/ledger's one header), takes Monocypher's C file and blst's sources with
  their licence, and its NEW `-List` prints the closure and writes nothing. tools/mt-block/mac/build-block-mac.sh
  compiles Monocypher and blst as C (blst from its portable C, __BLST_NO_ASM__, as build-linux.sh: the vendored folder
  holds the Windows assembly alone; blst's assembly for the Mac, build/assembly.S with build/mach-o/ and build/elf/ of
  the same blst v0.3.17, is a download that was not made: the draw's check is slower without it, nothing else), then
  mt-block.cpp with MT_BLOCK_WITH_FAKE and MT_DRAW_BLST, and with MT_NO_PAY when the package holds no ledger header; it stops when the selftest does not say the
  package's version or holds a WRONG line. Neither script has run on a Mac: its first build there is owed, through the
  lab's control port or a command the owner pastes, with his word. tools/mt-block/mac/build-mac.sh (round 169) stays
  where it is, stale, until that build passes (decision 248 (g)).

## 8r. The own run in one context (tests owed 309 and 312; decision 264 (4); round 835: specified and its code written; round 837: amended before its build, built and its cases run); the experts on the card (decision 268, tests owed 314; round 846)

Decision 142's own run (head "-": the model held whole, its own user alone) computes each step in three llama contexts: the front
(layers 0 to the split), the block (the rest, the lab's local path) and the heads (the output), with each step's rows copied
between them. Round 688 measured it at 2.04 times llama-completion's step on the card (28.32 ms against 13.87); decision 264 (4)
asks which part of the gap the three contexts are. This section adds the one-context run that measures it; if one context gives
most of the gap, the own run for its own user moves to one context once its forced check passes (decision 264 (2) and (4)).

- **The switch.** NEW MT_BLOCK_TEST_OWN_ONE (a test switch, named, T class; check_profile refuses it in a release profile), read
  once at the head's start: `1` the own run in one context (below); `0` the own run in its three contexts as without the switch,
  with the count line below (OWN1-I1's control); any other value, or the switch on a head with members: unused, said once on the
  error stream before the model's load ("MT_BLOCK_TEST_OWN_ONE without the own run, or not 0 or 1: not used").
- **Its refusals** (each a line on the error stream, "MT_BLOCK_TEST_OWN_ONE with <why>: refused at the start (block-layer-spec
  8r)", and exit 1, read with the own run's own refusals (CUTS, LAYOUT, TAIL, PIPE 2, EXAM, WRITER and discovery: chain-spec 24)
  before the model's load; only under `1`): MT_BLOCK_MTP or MT_BLOCK_SPEC above 0 (the one context has no guesser path yet),
  head-serve (its turns, resumes and parks are the three-context code's), MT_BLOCK_JOURNAL set or MT_BLOCK_RESUME on (a replay). So the
  one-context run is a plain run of one prompt, as tests owed 309's measure needs. Head-serve's refusal is reached by its pure rule
  only (own_one_refusal, the selftest's round 835 line): an open's members are addresses (mt-serve.h's open_check), so head-serve
  never runs a head "-".
- **The context.** One llama context over the whole model (no part set: every layer and the output), its sequence's positions
  g_ctx_per (2,048 unless C or C_place is above it), n_batch 512, n_ubatch 512, logits for every row, as make_ctx makes the
  others, made after the head's contexts. The front and heads contexts are still made and warmed (the start's checks read them) and
  then never called in a step; the one context is not warmed (named: its first step carries its warm-up; the measure takes the
  median of steps 1 on). Its memory (one sequence's cache for every layer and its compute buffers) is not in HR-I1's room figure:
  named, a test switch's run; the run's memory guard is the suite's.
- **The step.** The step's words are decoded in the one context in pieces of at most 512 rows (I16), at the step's positions; no
  rows are read or kept (each message's rows empty: no member, record or exam reads an own run's rows); the step is marked the
  head's own (a vote of the head itself, kind "the head itself (one context)", no rows, judged as the local path's); its word is
  the argmax of the step's last row; MT_BLOCK_GAPS and MT_BLOCK_FORCE read the one context's logits where they read the heads'
  today. The step's own time (the STEPTIME line) counts the one context's calls.
- **The count (OWN1-I1's check).** Under `0` or `1`, from the OWN line on, every call of the head's two decode helpers (dec_tokens
  and dec_embd: every computation of a head's context goes through one of them) is counted, the one context's apart from any
  other's; the output file's line after WORDS: "OWN1 calls: the one context <N>, any other <M> (block-layer-spec 8r, OWN1-I1)".
  Under `1` M is 0 and N the steps' pieces (one a step for a prompt of at most 512 positions); under `0` N is 0 and M three a step
  (front, block, heads). Counted only under the switch (two loads of an atomic a call otherwise).
- **Its lines.** At the start, after the OWN line: "OWN: one context (MT_BLOCK_TEST_OWN_ONE=1, a test switch; block-layer-spec
  8r): the whole model in one llama context; no front, block or heads call in a step". Failure cases: the context not made (no
  memory for its buffers): HD-I2's line "HEAD: the own run's one context could not be made ...", exit 1; a decode that fails: the
  head's decode failure path as today (its line, exit 1); a refused combination: its line, exit 1.
- **Invariants.** OWN1-I1: in a one-context run no step calls the front, block or heads contexts (the count line's M is 0; the
  step's lines name no local part). OWN1-I2: the one-context run's text equals llama-completion's at the same n_ctx, batch and
  ubatch, or every forced position is inside decision 103's 0.10 (decision 264 (2)); a position outside is told to the founder
  (decision 248 (o)).
- **The selftest.** Its round 835 line: own_one_refusal (pure) refuses MTP, SPEC, head-serve, JOURNAL and RESUME each alone with
  its own why, and takes a plain run.
- **The cases (NEW tools\mt-block\suite\test_own_one.py; the mini on the CPU, CUDA hidden, MT_BLOCK_HEAD_NGL 0, 16 words, one pass
  each):** OO1 the switch at 1: exit 0, the OWN one line once, the count line with M 0 and N equal to the STEPTIME lines, no
  "computes layers" line, a text; OO2 the switch at 0: exit 0, no OWN one line, the count line with N 0 and M three times the
  STEPTIME lines, the local path's "computes layers" line once; OO3-OO6 the switch at 1 with MT_BLOCK_MTP=3, MT_BLOCK_SPEC=2,
  MT_BLOCK_JOURNAL and MT_BLOCK_RESUME: the refusal line naming it, exit 1, within 30 s (before the load); OO7 the switch at 1 on a
  head with a member's address: the "not used" line once before the load.
- **The runs (tests owed 309; each in its own hold of the lab's CPU lock, on the card, the card listing no other compute
  process):** the own run in three contexts, the own run in one (MT_BLOCK_TEST_OWN_ONE=1), and llama-completion with
  `-c 2048 -b 512 -ub 512` (the own run's n_ctx, batch and ubatch), each three times over the same prompt, 128 words, greedy: the
  median step (the own runs' STEPTIME lines of steps 1 on; llama-completion's eval time) and words a second; then the forced check
  of the one-context run against llama-completion's text over 128 words (round 688's way, MT_BLOCK_FORCE with the switch).
- **The experts on the card for the device's own user (decision 268; tests owed 314; round 846, specified 3 Dec 2026 before its
  code).** Round 843 measured the own run with every tensor on the card 1.87 times as fast as with the experts kept on the CPU
  (round 145's rule: MT_BLOCK_EXPERTS_CPU unset keeps every `ffn_(up|down|gate)_exps` tensor in RAM), and its forced check against
  llama-completion's text had no FORCED line (decision 264 (2): another backend for the same file inside decision 103's line is not
  a quality change). Decision 268 (2): the own run puts every tensor on the card when the card's free memory holds the whole model,
  its contexts and a margin beside what the card already holds, the experts on the CPU otherwise, never by the driver's fallback
  to system memory.
  (1) **Where.** The own run only (head "-", decision 142, chain-spec 24), read once at the head's start, after its refusals and
  before its card register entry and its load (8c's order: the room is read before anything of this process is on the card). A
  member, a head with members, head-serve (it never runs a head "-": its members are addresses) and every decoy keep round 145's
  reading until plan 07.13's planner decides the network's paths (decision 268 (3); a member serving a stranger is compared byte
  for byte with a twin of its kind, decision 264 (3)).
  (2) **Not read** (round 145's reading, one line said): MT_BLOCK_EXPERTS_CPU given with any value (a test's or a planner's word
  wins: `0` the experts with the rest, anything else on the CPU; 8c's need and room rule as before); the head's NGL 0 (given, by
  MT_BLOCK_CPU_ONLY, or by NGL 0 itself: 8c, nothing of it on the card); no card for 8c's register (no discrete adapter found, the
  register not opened; macOS and Linux: not built, named, as 8c's register); no card device among the process's backends (the card
  hidden from CUDA, its runtime missing). In the last two the experts stay on the CPU as today.
  (3) **The room** (its first input): 8c's room as read for the head today, before the dry run and before anything of this
  process is on the card: total - margin (320 MB, MT_BLOCK_CARD_MARGIN_MB) - max(the reserve + the register's other entries, the
  whole card's use), or, with the card's counters unreadable, 8c's fallback (the margin doubled). It holds what the card already
  holds: another program (the whole card's use), a head-serve, member or head of this device (their register entries and their
  use). Nothing of theirs is moved or asked to give way by this rule.
  (4) **The need** (its second input): D, llama.cpp's own dry run of this run on the card. The model loaded with no_alloc (its
  metadata only: no weight read, nothing allocated; llama.cpp's own memory-fit path) at the head's NGL, as the run loads it (MTP
  when MT_BLOCK_MTP is above 0, the shared weights' setting) but with no experts' override (every tensor where its layer goes); on
  it the own run's contexts made as the run makes them: the front (rows out), the heads (no rows), the block's local context (rows
  out; under MT_BLOCK_TEST_OWN_ONE=1 the one context in its place, no rows), and the MTP context when MT_BLOCK_MTP is above 0 (its
  own n_ctx, max(4,096, the run's + 64)); each at the run's n_ctx (max(2,048, C)), n_batch and n_ubatch 512, its recurrent states
  as the run's (MT_BLOCK_RS, at least the guesses + 1 with MTP). D is the model's buffers on the card's buffer types, once, plus
  every context's cache and compute buffers on them (llama.cpp's memory breakdown of each context); host buffers (pinned or not)
  are not the card's (the pinned ones, H, are said beside D). Then the dry model and contexts are freed. Round 843's frame (the
  mini, three contexts, C 2,048): 3,136.3 + 3 x (40.0 + 62.8 + 497.1) = 4,936 MiB, H 515 + 3 x 10 MiB.
  (5) **The margin**, M = 512 MB (named): what the dry run does not count and the process still holds on the card, its CUDA
  runtime's own context, the BLAS library's workspace, the backend's memory pool for a step's temporary tensors and its graphs;
  on top of 8c's 320 MB inside the room (the counters' lag, another program's growth). Until the end line below has measured it on
  more cards and plan 01.5 measures the contexts.
  (6) **The rule.** Every tensor on the card when D + M <= the room; else the experts on the CPU. With them on the card: the head's
  register entry (8c) is D + M (waiting until loaded), its load has no experts' override, and its RAM figure (block-layer-spec 7,
  HR-I1) counts no expert tensor. With them on the CPU: everything as before the rule (8c's need without the experts; a head that
  does not fit takes NGL 0 by itself).
  (7) **Every case.** (a) It fits: every tensor on the card. (b) It does not fit: the experts on the CPU, the layers by 8c's rule as
  before. (c) The card shared (another program, or a head-serve, member or head of this device on it): its use and its entries are
  inside the room, so (a) or (b) follows from what is left. (d) The room cannot be read: (2), the experts on the CPU. (e) The dry run
  fails (the dry load or a dry context returns nothing, or no buffer of it is on the card): the experts on the CPU, its line naming
  it. (f) MT_BLOCK_EXPERTS_CPU given: (2). (g) A context C the head refuses (chain-spec 27.3): no dry run, the experts on the CPU;
  the head refuses C after its load as before (one load before that refusal, as today's). (h) The card taken by another program
  between the read and the load: a load or context that does not fit fails as any (llama.cpp's line, HD-I2's exit 1); the driver's
  fallback can still move memory then: the margins are the only guard (named, as 8c's own read-then-load). (i) The register full
  (16 processes): 8c's NGL 0 as before, the rule's choice then moot (nothing on the card).
  (8) **Its lines** (on the error stream at the start, and with 8c's CARD line in the output file): "OWN card: every tensor on the
  card (decision 268): the whole model and its <n> contexts need <D> MB by llama.cpp's dry run (<H> MB pinned in RAM beside it; <s>
  s), +
  <M> MB for the process's own runtime, <R> MB is room (the card's use, the register, the reserve, the margin) (block-layer-spec 8r)";
  "OWN card: the experts on the CPU (decision 268): <why> (block-layer-spec 8r)", the why one of "the whole model and its <n>
  contexts need <D> MB by llama.cpp's dry run, + <M> MB for the process's own runtime, <R> MB is room", "the card's room cannot be
  read (<no card for the register | no card device in this process>)", "llama.cpp's dry run failed (<what>)", "its context C
  is refused (below)"; "OWN card: MT_BLOCK_EXPERTS_CPU=<v> given: the experts <on the CPU | with the rest> as it says; decision
  268's rule not read (block-layer-spec 8r)"; nothing at NGL 0 (8c's and CPU ONLY's lines say it). At the end, in the output file
  after WORDS, for an own run whose rule was read: "OWN card at the end: this process holds <X> MB of the card and <Y> MB of card
  memory in the system's; the experts <on the card | on the CPU>, the figure <D + M> MB ("not read" without a dry run)
  (block-layer-spec 8r, EXC-I4)", or "OWN card at the end: the card's counters cannot be read here (block-layer-spec 8r, EXC-I4)"
  (Windows' GPU Process Memory counters: Dedicated and Shared Usage).
  (9) **Invariants.** EXC-I1: only the own run reads the rule; a member, a head with members, head-serve and a decoy load as round
  145 says. EXC-I2: the experts go to the card only when D + M fits the room read before anything of the process was on the card,
  never by the driver's fallback (decision 268 (2); the drive's rule of 16 Nov). EXC-I3: an explicit MT_BLOCK_EXPERTS_CPU wins in
  every process. EXC-I4: with the experts on the card the process's own card use at the end is at most D + M (a case's reading of
  the end line: the margin's check). EXC-I5: the own run's text with the experts on the card passes the forced check against
  llama-completion's text over the run's whole length (decision 264 (2)); a forced position outside decision 103's 0.10 is told to
  the founder before anything changes (decision 248 (o)).
  (10) **The selftest.** Its round 846 line: own_exp_way (pure) gives "not read" for a head that is not the own run, with
  MT_BLOCK_EXPERTS_CPU given, and at NGL 0; "on the CPU" with the room or the dry run unread; "on the card" at D + M equal to the
  room and below it; "on the CPU" 1 MB above it.
  (11) **The cases** (NEW tools\mt-block\suite\test_own_card.py; the mini on the card, LAB_MEM_CARD=1 and memguard's guard, the
  card listing no other model process, 16 words, one pass each): EC1 it fits (nothing set): the "every tensor on the card" line
  once, llama.cpp's CUDA0 model buffer the whole file but the pinned token table (no expert in a CPU buffer), the end line with X at
  most D + M, exit 0, a text. EC2 it does not fit, the free figure lowered by the lab's MT_BLOCK_CARD_RESERVE_MB (its T row: the
  card's reserve given) so that the room is about 4,000 MB, between the dense need and D + M: the "experts on the CPU" line naming
  D, M and the room, the CUDA0 model buffer without the experts (the layers still on the card), exit 0. EC3 the card shared: a
  `card-hold 2 <MB>` entry (a member of this device's register) sized so that the room is about 4,000 MB: as EC2, the room the
  entry's. EC4 MT_BLOCK_EXPERTS_CPU=1 given while it fits: the "given" line, the experts on the CPU, no dry run line. EC5
  MT_BLOCK_EXPERTS_CPU=0 given: the "given" line, every tensor on the card by the old path (8c's need with the experts). EC6 the
  network's path unchanged: a head with a member's address (a fake member of layers 25 on) and a real member of the mini on the
  card, nothing set: no OWN card line in either log, the head's and the member's loads with the experts on the CPU (their CUDA0
  model buffers without them). The selftest's line covers head-serve's way (it never runs "-").
  (12) **The measure** (tests owed 314; each run in its own hold of the lab's CPU lock, on the card, no other model process
  listed): experiments\r843-own-arms.py's form on the built binary: A the own run with MT_BLOCK_EXPERTS_CPU=1 given (round 145's
  placement), D the own run with nothing set (the rule: on this card, on the card), C llama-completion -c 2048 -b 512 -ub 512 -ngl
  99, three times each, 128 words, greedy; then the forced check of D's frame (three contexts, nothing set) against C1's text over
  all its positions (MT_BLOCK_FORCE; round 688's way).
  (13) **Named.** M's 512 MB until measured on more cards; the dry run costs one metadata read of the file and the contexts' dry
  creation at the start (a second or two, said by the case); (h)'s window; macOS and Linux keep the experts on the CPU (no register).
  (14) **macOS and Linux, behind NEW MT_BLOCK_OWN_SYS_ROOM=1 (round 989; plan 12 part 2 Q-D; open item G.20 (f2); decision
  302; mt-block v2.248; BUILT, NOT RUN; off by default).** Where no card register opens (macOS, Linux; a Windows device with
  no discrete card), the rule's room is read from what the system gives, through ggml's first GPU device
  (`ggml_backend_dev_memory`): on Linux the backend's figure (CUDA's cudaMemGetInfo, the driver's free memory; on a unified
  memory device ggml's own reading of the system's available memory), and with no figure (0 of 0) amdgpu's sysfs
  (/sys/class/drm/card0-7/device/mem_info_vram_total less mem_info_vram_used); on macOS Metal's recommendedMaxWorkingSetSize
  less the device's currentAllocatedSize. The room is that free figure less 8c's margin (MT_BLOCK_CARD_MARGIN_MB, 320); then
  (4) to (6) as on Windows: the dry run's need D plus M (512) within the room, every tensor on the card, else the experts on
  the CPU. The OWN card line ends `[the room read from <its source>, less 8c's margin of %.0f MB: MT_BLOCK_OWN_SYS_ROOM]`.
  Failure cases: no GPU device in the process, or no figure: the room unread, the experts on the CPU as before, the line
  says why. Named: the figure is read once, at the start, after the backend made its own context (the runtime already in
  the free figure); no register on these systems, so two processes of one device do not see each other's plans (the margin
  and M alone); round 987's MT_BLOCK_PLANNED_CARD is not read here (the first card). **EXC-I6:** with MT_BLOCK_OWN_SYS_ROOM
  unset macOS and Linux keep the experts on the CPU (v2.247); on Windows with a register it changes nothing. Cases (owed):
  EC7, Linux in WSL where a card is seen (the line's source, the decision, plan 12 part 2's comparison of the standard
  set's texts with it off and on); EC8, the same on the Mac (waits for the Mac).

## 8s. A card backend that cannot wipe: its owner's own devices only (decision 236; open item G.32 (1); round 964: specified before its code; mt-block v2.235, built, not run)
- **Why.** Decision 131 (docs\zero-backends-design.md 10c, Z-I6) made a member refuse to serve (exit 7) when any backend it
  would use cannot wipe what it computed. Decision 236 (27 Nov) narrowed it for cards: a device whose card's backend cannot
  wipe (Metal, Vulkan, ROCm until each is shown to) serves its owner's own devices only, never a stranger: decision 131 binds
  strangers' chains, an owner's own chain is his. Until v2.234 mt-block kept the wider refusal: such a device served nobody,
  its owner included.
- **The verdict (pure, `nowipe_verdict`), read once, before the member's threads and its door.** From the backend libraries
  the member would use (10c's list: the CPU's always, the card's with NGL above 0 and no MT_BLOCK_CPU_ONLY, RPC's with
  MT_BLOCK_RPC, any other kind that has a device) and the llama library's two zero calls:
  - **0, every head:** each library answers both `ggml_backend_mt_wipe` and `ggml_backend_mt_nonzero`, and llama has both calls.
  - **1, its owner's own devices only:** llama has both calls, and every library that does not answer both is a card's
    library (a device of the GPU type) whose registry name is not `CUDA`.
  - **2, it refuses to serve (decision 131's exit 7, its line unchanged):** llama lacks a call; or the CPU's or RPC's library
    cannot wipe (every member computes on the CPU's; RPC's sends rows to another device); or `CUDA`'s cannot (ours wipes, so
    one that does not is a damaged or foreign install: the program repairs it, layer 1).
  A fake member uses no backend: 0.
- **Whom it serves at verdict 1.** A head whose greeting names a key (idv 3, its hsig checked: I23) that is the member's own
  key or a key in NEW `MT_BLOCK_OWN_KEYS=<file>`: the keys of its owner's other devices, the file's form as MT_BLOCK_FRIENDS's
  (words; 64 hex a key, upper case read as lower; any other word skipped and counted; over 256 KB: damaged). Read at the
  start and again with the offer's watch when the file's time or size changed; no variable or no file: its own key alone;
  unreadable for a moment or damaged: the last good keys kept, said once. MT_BLOCK_FRIENDS is not read for this: a friend is
  not its owner, and his chain is a stranger's for decision 131. The offer's `public` changes nothing of it: true does not
  open the member, false adds no friend.
- **What every other head sees.** Exactly member-offer-spec 18's member whose offer says public false, to a head it does not
  serve (PUB-I2, PUB-I6): a join refused with the bytes a full member sends, a probe with free 0, an MTB1 head closed as when
  full, the outward difficulty by A5's rule with every place held, `private_refused` counted. Nothing says why: a head cannot
  tell such a member from a full one.
- **Its sessions.** Served as any session; at each end the zeroing runs as far as its backends allow and its ZERO lines name
  the card's library as a limit (D18's line), which is what decision 236 accepts for an owner's own chain.
- **A key taken out of MT_BLOCK_OWN_KEYS while its head is served:** told and released as member-offer-spec 18 tells a head
  that is no longer served (T_NOTICE "lowered" to a head that said notice, BYE at the notice's end; the PRIVATE lines).
- **Lines.** At the start: `MEMBER serves its owner's own devices only: its card's backend cannot wipe (<names>): decision 236
  (block-layer-spec 8s)`; `OWN KEYS: <n> keys read (MT_BLOCK_OWN_KEYS: ...)`, or `OWN KEYS: no MT_BLOCK_OWN_KEYS: its own key
  alone is served`, `OWN KEYS: no file: ...`, `OWN KEYS: its file cannot be read now: ...`, `OWN KEYS: its file is over 256
  KB: ...`, `OWN KEYS: <n> words that are no key skipped`.
- **Failure cases.**

  | case | what is seen | what the member does |
  |---|---|---|
  | a card library without the wipe, NGL above 0 | verdict 1 | serves its own key's and MT_BLOCK_OWN_KEYS's heads; a full member to every other |
  | the same at NGL 0 or MT_BLOCK_CPU_ONLY | the card's library is not in its list | verdict by the rest (0 with our CPU library): every head |
  | the CPU's library, RPC's, CUDA's, or llama's calls missing | verdict 2 | exit 7, decision 131's line |
  | both a card library (not CUDA) and the CPU's cannot wipe | verdict 2 | exit 7 |
  | no MT_BLOCK_OWN_KEYS, or its file gone | said | its own key alone |
  | an unnamed head (idv 2, MTB1) | no key | refused as by a full member |
  | a head named by a friend's key | not its owner | refused as by a full member |
  | MT_BLOCK_TEST_NOWIPE_OK=1 (a test switch, the lab's old folders) | as before v2.235 | serves every head with D18's named limit |

- **Invariants.** **Z-I9:** a member that uses a card backend which cannot wipe computes no step for a head whose greeting
  does not name, with a checked signature, the member's own key or a key of MT_BLOCK_OWN_KEYS; the verdict is taken before
  it listens and does not change in the process's life (a repaired install is a new start). **Z-I10:** verdict 2 is exactly
  decision 131's refusal as v2.234 made it for those libraries: this section lets no member serve that v2.234 refused, but a
  card library other than CUDA's, and that one for its owner alone. Z-I6 now reads: no member serves a stranger's session
  while any backend it uses cannot wipe.
- **The test switch.** MT_BLOCK_TEST_NOWIPE_OWN=1 (in the one list of the test switches; no profile gives it) stands for a
  card backend that cannot wipe: the member takes verdict 1's way whatever its libraries say (after verdict 2's refusal,
  unless MT_BLOCK_TEST_NOWIPE_OK lets the lab's old folders serve). The lab has no such backend: its CUDA wipes, the Mac's
  Metal since round P107, Vulkan since P107b (zero-backends-design 10d, 10e).
- **Named, not built.** (a) The member's card and its state lines still say what its offer says: a stranger's head finds it
  in the directory, asks and is refused as by a full member (wasted joins, no leak); the card and the state lines should
  carry "its owner's devices only" (the node's and the program's part: the program writes the offer and shows the state).
  (b) MT_BLOCK_OWN_KEYS is NEW: the program writes it from the owner's devices (directory-spec's owner record) and names it
  in its profile's closed list; until then such a member serves its own key alone, which is the device's own head. (c) No
  device of the lab reaches verdict 1 without the test switch.
- **Tests (written, not run).** The selftest's `(round 964)` line: the verdict's seven cases, whom such a member serves
  (five). test_public.py OW1 (own key and a key of MT_BLOCK_OWN_KEYS served; a friend's, a stranger's and an unnamed head
  refused with a full member's bytes; the two lines) and OW2 (no MT_BLOCK_OWN_KEYS: its own key alone). Owed beyond them: a
  device with a card backend that cannot wipe (none in the lab).

## 9. The head leaving and coming back
- **Crash or power cut:** the member sees the connection reset, or a missed deadline or the idle limit, and frees the slot (I6).
- **The person stops an answer:** the head keeps the session for the next question, or sends BYE.
- **The head comes back, on the same device:**
  - The head journals, after every step, the token ids of the text and the log's message split (an append-only file, flushed per step).
  - It replays the journal in its original messages, so the text goes on bit-identical with members of one kind (I2).
  - **The replay goes out ahead** (round 268): a journal step's words are known before its answer, so up to 8 replayed
    steps are in flight at once (MT_BLOCK_REPLAY_AHEAD, a named test switch: 1 is the replay one step at a time, as
    before). The members compute them back to back; the head still resolves every step in order (its heads, its guesser,
    the check against the journal), so nothing it builds from the answers changes.
    - Same shapes: every step is still its own messages at its own positions, and a step only ever rolls back into the
      message just before it, so a member needs no copies beyond the last call's (D = 1) and its state is bit-identical
      (I2). The head's own front computes the same messages in the same order.
    - A step that is not in the journal goes out only when the flight is empty: its guesses come from the last answer.
    - The replayed steps' times are not step times (they wait behind each other in the member): they feed neither the
      deadlines (I4), nor a member's speed, nor the timing of followers (I7), nor the guesser's cost rule. Each replayed
      step's deadline is the one with no recent steps: max(2 s, 3 x the expected time of its rows).
    - The oldest step in flight is the one waited for (I5); a member lost during the replay is replaced as in any step
      (I8): the replacement is fed the whole log so far, the steps sent ahead included. The lab's local fallback rebuilds
      its state from the log up to the oldest step's first message, then computes the steps in flight in order.
    - The context limit (I16) reached by a replayed step while others are in flight: nothing more is sent; the flight is
      resolved, then the answer ends as before.
    - The end of the replay is reported: "RESUMED: n steps replayed in t ms".
  - **With steps in flight** (the pipeline: write-correct-spec 10.6; plan 07's 07.9, mt-block v2.53): the journal holds
    the resolved steps only, by their place in the record, each with an `R <j> <pos0> <c>` line; the replay is the one
    above (D = 1), the pipeline's source set to P's end at its last step: write-correct-spec 10.12. The redo of an
    outvote with steps in flight (section 7 item 5) goes the same way.
- **The head comes back from the text alone** (another device, no journal): the text is tokenized again and sent as a prompt.
  - The continuation equals one member alone given that same text (I2).
  - It may differ from the answer the first head would have written: near ties, round 186's H4. That is the founder's decision D6.

## 9b. What the asking program is told (plan 05's 05.7, mt-block's side of directory-spec 12b.1-12b.3; specified 19 Nov 2026 before its code)
*directory-spec 12b says what the asking program is told; mt-node's half is built (12b.9). This section fixes the head's
half exactly; it does not repeat 12b.*
- **The status file:** NEW `MT_BLOCK_STATUS_OUT=<path>`, opened at the head's start for appending (no file, or one that cannot be
  opened: no status lines, said once on stderr); one JSON object a line, written and flushed at each change (12b.1):
  `{"t": unix_ms, "conv": "<inst>", "state": "WRITING|PAUSED|RESUMED|ENDED|REFUSED", "model": "<32 hex>", "model_state":
  "AVAILABLE|SLOW|AT_RISK|NOT_AVAILABLE|UNKNOWN", "words": N, "why": "<text>", "last_available": unix_s}` (`status_json`,
  pure: the strings cleaned of quotes, backslashes and control bytes, `why` at most 300 bytes; `last_available` 0 when unknown).
  `conv` is the head's instance id (inst: 16 hex, made before the model's load); `model` the identity of the block whose state
  is the head's (chain-spec 23.2's worst), else block 1's; `words` the current answer's words. *Under a template (round 414;
  open item G.24 (b), decision 147's leftover; specified 27 Nov 2026 before its code; mt-block v2.158):* with the model's line
  (MT_BLOCK_UNITS_FILE with MT_BLOCK_UNITS_MODEL: chain-spec 26.12) `model` is that line's MODELHEX (32 hex), the hash
  models.status names and `dir want` spells (directory-spec 12b.1), by which the head matches models.status already (decision
  148: chain-spec 26.13 (2)); a block's identity there names no line the program can find. Without a template, as before.
  v2.108-v2.157 wrote the block identity under a template too. Pure `status_model_of(tmpl, modelhex, block_id)`. Its tests:
  the selftest's line `(round 414)`; the suite's MSU2 (fake members, a template of U 5 from 25 to 40 for a made-up MODELHEX,
  models.status AVAILABLE for it, MT_BLOCK_STATUS_OUT): exit 0, every status line's `model` the MODELHEX and its `model_state`
  AVAILABLE, a WRITING and an ENDED line.
- **models.status, before the model's load:** chain-spec 23.2's reading moves before the head loads its model: every block's
  identity from the file's tensor table (block_identity, or the layout's), then the reading; a fresh NOT_AVAILABLE writes
  REFUSED (`why` "the model is not available (models.status: NOT_AVAILABLE since <since>)"), the out file's HEAD and END lines
  and `WORDS 0` lines, and exits **6** with no model loaded and no member joined (12b.2; AV-I4; CH-I61). Any other state: the
  head goes on and says its MODELS line in its events once they are open.
- **Every 10 s** while the conversation runs (at the step loop's turn) models.status is read again; a change of the head's state
  writes a WRITING line with the new `model_state` (12b.3: SLOW is a note for the program; nothing in the work changes).
- **The lines:** WRITING once before step 0 ("the conversation starts"), then at a change of model_state; PAUSED at chain-spec
  23.3's PAUSED line (`why` "block F-L has no holder online", words the answer's words kept); RESUMED at 23.3's RESUMED line;
  ENDED once at the head's end (`why` "the conversation ended", or 23.3's "the model is not available ..." when the pause ended
  it); REFUSED (above). A head that fails before its first step (a refusal at the start other than 23.2's, a member never
  joined) writes no ENDED line (named: its exit code and out file say it).
- **Failure cases:** the status file not writable (no lines: the work goes on); models.status unreadable or stale (UNKNOWN in
  every line); a disk full mid-conversation (a line lost; fflush's error not acted on: named).
- **Invariants:** AV-I4 and AV-I5 (directory-spec 12b): a REFUSED only on a fresh NOT_AVAILABLE; PAUSED and RESUMED never change a
  word (chain-spec CH-I20).
- **Tests:** the selftest's line `(plan 05.7): a status line (its fields, a quote and a control byte in "why" cleaned, an unknown
  last_available 0) ok`; MS1, MS2 (05.7's S1 and S2, renamed: S1 and S2 name the link's and others' cases): MS1, with the real
  member, models.status NOT_AVAILABLE and fresh: exit 6 in under 1 s, one REFUSED line, no JOIN at the member; the file 70 s
  old: it runs (UNKNOWN), REF128, a WRITING and an ENDED line. MS2, one real member and no candidate (MT_BLOCK_PAUSE_MAX_S=120): the
  member killed by the suite at step 40: a PAUSED line within 2 s with words 40 +/- 1; 20 s later a member started and named in
  the candidates file: a RESUMED line, the whole text REF128.
- **As built (19 Nov 2026; mt-block v2.108 (plan 05.7), llama.cpp-mt-r278b\mt-block-r05-7m.exe by experiments\r05-7m-build.ps1,
  tools\mt-block\patches\r05-7m-status.py and r05-7m-suite.py; selftest ok):** as written. NEW in the code: `status_json` (pure);
  run_head's `head_inst` (E.inst), `status_f`, `ms_on`, `ms_ids`, `ms_first`, `ms_last`, `ms_each`, `ms_who`, `ms_state`,
  `ms_since`, `ms_la`, `ms_why`, `ms_note`, `t_mread`, `status_model`, `status_end`, the lambdas `models_read` and `status_out`;
  the reading and the refusal before the model's load (the out file's HEAD, END and WORDS 0 lines written directly; exit 6),
  chain-spec 23.2's reading after the load replaced by its MODELS line; WRITING before step 0 and every 10 s at a change; the
  PAUSED, RESUMED and ENDED lines at chain-spec 23.3's points and the head's end. The selftest's line: `(plan 05.7): a status
  line (its fields, a quote and a control byte in "why" cleaned, "why" at most 300 bytes, an unknown last_available 0) ok`.
  run_suite.py's NEW `ms_status`, `ms_fresh`, `ms1_case` (MS1), `ms2_case` (MS2: the head's fault switch kills the member at step
  40, the PAUSED line timed from the KILL line); py_compile and lint_names.py clean; written, not run. Decided while writing
  (delegated): (1) `conv` is the head's instance id (12b.1's "<inst>"), made before the load; (2) `model` the block whose state is
  the head's, else block 1's; (3) `words` the current answer's; (4) RESUMED when the paused block answers again (12b.3's "when the
  resume starts" read as the answer going on); (5) the reading moved before the load, so a refused question costs no load (MS1's
  1 s: NOT VERIFIED that the process's own start, its libraries and backends, stays under it). Not verified: past the selftest.

## 10. Every case (status on 14 Nov, after suite run 1 on v1)
| # | Case | Detection / action | Invariants | Rounds | Status |
|---|---|---|---|---|---|
| M1 | member killed | connection broken: a follower takes the step | I1 I2 I4 | 140, 154, 169, 186 | pass (v1) |
| M2 | member frozen / line cut | deadline; a follower takes it | I4 | 141, 169d, 186 | pass (v1) |
| M3 | member slow | backlog > 4: dropped; the last one waited 5 s | I3 I13 | 150, 180, 186 | pass (v1) |
| M4 | member answers NaN / absurd | dropped at once, excluded | I1 I19 | 160, 186 | pass (v1); exclusion: v2 |
| M5 | member answers finite garbage fast | mismatch: never promoted; majority drops it | I15 | review B2 | **v2** |
| M5b | the lead answers finite garbage | outvoted by two of its kind: its words taken back (RETRACT) and written again from that step (section 7 item 5) | I15 I2 | review B2, 270 | pass (r270: the reference's text after the redo) |
| M5c | a resume from the journal an outvote left | the journal holds the honest words only | I2 | 270 | pass (r270) |
| V1 | a lone lead cheats a little (1% noise), the conversation checked | a checker of its kind from another network catches it; a third settles; redone | I21 I15 | 275 | pass (r275: 5 of 5; r277c's suite) |
| V2 | the draw: never / always with an honest lead | no checker / a checker, no dispute, the same text | I21 | 275 | pass (r275: 5 of 5; r277c's suite) |
| V3 | the checker's network | never the lead's network | I21 | 275 | pass (r275: 5 of 5; r277c's suite) |
| V4 | one member lies about refused joins | the chance stays 1; two networks: 1 in 4 | I21 (T4) | 275 | pass (r275: 5 of 5; r277c's suite) |
| V5 | the lead dies, only the checker left | the checker takes the step, the same text | I21 I8 | 275 | pass (r275: 5 of 5; r277c's suite) |
| V6 | an outvoted lead, the head's memory | penalized; its evidence written and checkable; kept out 24 h; not taken next time | I22 | 277 | pass (r277c) |
| V7 | a new lead | checked whatever the draw; one clean check counted | I22 | 277 | pass (r277c) |
| V8 | a lead with 50 clean checks | the draw decides | I22 | 277 | pass (r277c) |
| V9 | an outvote after the answer's last step | a redo: the words taken back and written again, the text the reference's, penalized (round 286; before: reported only) | I22 (C.8) | 277, 286 | owed (r286; r277c passed the old rule) |
| V13 | a follower of the lead's kind from another network given at the start, WANT 1, checked | it takes the checker's role, is never released, no other checker drawn, never unchecked, the reference's text | I21 (C.14) | 300c | owed (r300c) |
| M6 | member sends half an answer | absolute deadline | I4 I14 | 162, 186 | pass (v1) |
| M7 | member cannot take a refused guess back | its session ends | I1 | 162 | done (v1) |
| M8 | no room on the card / no card | refused with figures | I9 | 170, 174, 178 | done |
| M9 | member comes back after a crash | its loop restarts it; the head takes it back after its exclusion | I6 I19 | 169, 183 | v1; exclusion: v2 |
| M10 | fresh member | warm-up before ready | I3 | 175, 186 | pass |
| M11 | bad messages from the network | that session ends | I10 | 159 | done |
| M12 | full member | refuses; the head chooses another | I6 | 159 | v1; v2: NO_ROOM |
| M13 | several heads, a long prompt | fair turns; the last member waited 5 s | I3 I4 | 179, 180, 186 | pass |
| M14 | member leaves on purpose | BYE: replaced at once | I4 | - | v2 |
| M15 | member trickles bytes | absolute deadline per answer | I14 | review B12 | **v2** |
| M16 | another model, block or fine-tune answers | HELLO mismatch: never used | I17 | review B5 | **v2** |
| M17 | one instance at two addresses | one place only | I17 | review B5 | **v2** |
| J1 | faster member appears | fed in messages, promoted | I2 I3 I7 | 181c, 182, 186 | pass (v1) |
| J2 | joiner slow to read | bounded queue, catch-up deadline | I5 I11 I13 | 183b | v1 partly; **v2** |
| J3 | joiner fails while fed | dropped; the next candidate | I1 | - | to test |
| J4 | lead dies while the only follower is fed | EMERGENCY: wait within the budget (a joiner: within its catch-up deadline, r269) | I8 | 183c | v1; no case of its own in the automatic suite: its path is J6's |
| J5 | candidate port dead | connection in the I/O thread, 3 s deadline | I5 | 183c, 186, 188 | fail (v1); pass (r187: background) |
| J6 | takeover by a member with a backlog | EMERGENCY within the budget (a joiner: within its catch-up deadline) | I3 I8 | 183c, 186, 188, 269 | pass (r269: 10 of 10; 269b: a joiner 8 s behind takes the step where r268 ended the answer) |
| J7 | churn | exclusion; spare only if faster; release with every source | I7 I19 | 183b, 186 | **fail (v1): a dropped member joined again 4 steps later** |
| J8 | discovery | asked once, backoff; probes in parallel, no slot | I5 I20 | 184 | to test |
| J9 | joiner frozen after its log | bounded queue / catch-up deadline: dropped | I11 I13 | review B1 | **v2** |
| J10 | connection finished while computing alone | used at once | I18 | review B4 | **v2** |
| H1 | head crashes | the member frees the slot | I6 | 185, 186, 188 | pass (r186); r188: void (the PC's drive stalled) |
| H2 | head silent | idle limit / PING | I6 I14 | 162 | v1 600 s; v2 120 s + PING |
| H3 | person stops the answer | session kept or BYE | I6 | 185 | to test |
| H4 | head comes back | the journal replayed in its messages | I2 | 185, 186 | **fail (v1): text re-tokenized, one piece; v2: the journal** |
| H4c | head comes back, the replay ahead | 8 journal steps in flight; the same words as one at a time and as the run that never stopped | I2 I5 | 268 | pass (r268: 7 of 7; on one PC 27% faster) |
| H4b | head comes back from the text alone | goes on; may differ at near ties (decision D6) | - | 185, 186 | v2: reported, not required |
| H5 | conversation past 2048 | shortened, not ended (04.10, chain-spec 23.5: the first user message and the newest whole turns kept in half the context); H5b: MT_BLOCK_SHORTEN=0, the head ends it plainly | I16 | 176, 186, 04.10 | pass (the old rule); owed on v2.106 |
| H6 | prompt over 512 tokens | split into messages of 512 | I16 | review B3 | **v2** |
| H7 | prompt over the context | refused plainly at the head | I16 | review B3 | **v2** |
| H8 | head stops reading (link backed up) | the member's send deadline frees the slot | I6 I14 | review B6 | **v2** |
| D1 | member's door during a long decode | HELLO/PING answered at once | I20 | review B7 | **v2** |
| D2 | slow HELLOs from one device | bounded, 5 s each; no slot | I20 | review B6 | **v2** |
| F1 | room in the swarm (decision D1) | a follower taken ("spare room") | I7 | 14 Nov | r190 |
| F2 | no room (every other place held) | no follower; the lead alone; the text unchanged | I7 | 14 Nov | r190 |
| F3 | the room goes, then comes back | released after ROOM 0 for the limit; not taken again while ROOM < 2; taken again once places are free | I7 I19 | 14 Nov | r190 |
| F4 | chunks of 64 (decision D4) | a long prompt: the kind says it; the same text through two members of that kind; no mismatch | I15 I16 | 14 Nov | r190 |
| F5 | joins refused in the swarm while it still has room (PRESSURE) | the follower released after the limit; none taken while refusals go on; one again once they stop | I7 | round 196 | r201 |
| L1 | link drops and returns | the link program | - | 136, 171 | done |
| L2 | partner's whole system restarts after hours | the link's liveness | - | B.19 | open: link v6.5 |
| L3 | device paging | - | - | B.16 | open |
| Q1 | other kinds in one chain | near ties move | R3 | 147, 178 | accepted by the founder |
| Q2 | guesses | near ties move | R3 | 168 | accepted (14 Nov) |

## 11. The automatic suite (tools\mt-block\suite)
**Superseded for the current state by docs\HANDOFF-DeepNile.md (17 Nov 2026); kept for its history.** This section is 14 Nov's: the suite's state is docs\tests-owed.md (82 of 82 on mt-block v2.28, round 300c) and the order of the work docs\plans\99-map.md.
- One command runs every case of section 10 that can run on one PC. Members run on this PC with faults injected. The cases that need the Mac run when it is there.
- Each case reads the head's and members' event lines (I12) and checks the invariants it names.
- The result is a table of PASS / FAIL with the figures.
- It runs after every change to mt-block, as mt-node's emulation list does for the link.
- A timing case counts only after ten passes in a row.

## 12. Order of the work
**Superseded for the current state by docs\HANDOFF-DeepNile.md (17 Nov 2026); kept for its history.** This section is 14 Nov's: the suite's state is docs\tests-owed.md (82 of 82 on mt-block v2.28, round 300c) and the order of the work docs\plans\99-map.md.
1. ~~The suite on today's v1~~ (round 186: 10 of 14).
2. ~~Background connects and the two-pass takeover~~ (r187, round 188).
3. The head's I/O thread with bounded queues and absolute deadlines (I5, I13, I14, I11, I18). The 512-row messages (I16). Exclusion (I19) and the spare rule (I7). The journal (section 9). **Built (r189b, rounds 189a-c): selftest, two smoke runs with the same text; the suite not run yet.** Not yet in it: a step redone after a dispute the used answer lost (r189b ends the answer plainly instead).
4. The member's door (I20) and its deadlines (I14). **Built (r189b).**
5. Protocol v2 on both sides with identity (I17) and checked answers (I15); v1 kept for old heads. **Built (r189b).**
6. Every case in the suite, green ten times. Then the Mac and the friend get the build.

## 13. Later specs
**Superseded for the current state by docs\HANDOFF-DeepNile.md (17 Nov 2026); kept for its history.** The later specs named here are written: docs\directory-spec.md, plan 04's chain-spec (the ring), docs\link-security-spec.md (the link's keys), docs\capacity-spec.md.
- **The directory:** members' cards over the DHT, each carrying a block, model hash, kind, speed, load, free sessions and failure-domain tags. Cards are signed and have a time to live. The head looks them up at a conversation's start, when a member is lost, and between answers. This follows the architecture review: H1-H3, C2.
- **The ring:** members hand their rows to the next directly. Several blocks in one chain. Specified in docs\chain-spec.md (plan 04's 04.1, 17 Nov).
- **The link:** per-device keys and every packet encrypted (L1, L2).
- **Capacity and admission** (C1): the shadow policy under load is the founder's decision D1.
