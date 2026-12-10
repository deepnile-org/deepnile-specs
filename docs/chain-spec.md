# The chain: blocks on several members, rows member to member (chain-spec)

**Written 17 Nov 2026 from plan 04's round 04.1, as revised by its independent review (C1, C2, M1-M8) and decisions
104-107; not yet built. Sections 1-7c, 13 and 14 are here; sections 8-12 come with plan 04's later rounds (8 the chooser,
04.6; 9-12 with 04.4-04.10). The rules count networks (decision 104: owners are hidden).**

## 0. Why
Work order 18.2/18.3 and the brief's hardest part: block-layer-spec 1 says "a chain of blocks repeats
it per block" and 13 names "the ring" as a later spec; latency-observability-spec A2 asks for its spec before code
(states, messages, a hop lost mid-step, a follower behind). Once rows go member to member, the head no longer sees the
answers it checks today (I15, I21, I22), nor the log it feeds joiners from (section 6). This round settles both, on
paper, before any code (the founder's fixed rule of 14 Nov).
line and its section 1's "a chain of blocks repeats it per block" become a pointer to it. Its content:

## 1. Terms
A *chain*: the head (the asking device: its front layers [0,s1), its tail [a,L] with the MTP layer and
the output, its guesser: the model's own MTP, decision 105) and N member *blocks* [s1,s2) ... [sN,a), each with a
lead and *hold* members (followers, and the checker of I21 when its block is drawn: which hold member is the checker
only the head knows). A *hop* b -> b+1 is *direct* (the lead of b sends its rows to the members of b+1 over *row
links*) or *via head* (the head receives the lead's answer and sends it on, today's path); one hop may mix them (b+1's
hold members fed via head when the lead's uplink cannot carry them: section 8). The *star* has every hop via head;
the *ring* every inner hop direct. *msg_id*: the message's index in the head's log + 1, the same at every block, on
every hop of a chain of N > 1 from 04.3 on (star hops too); HMem::next_id (a per-member counter) stays for N = 1.
*Epoch* e: a u32, one for the chain, that the head raises at every change of who sends what to whom, at every RESET
(04.10) and every REWIND (7c); every member gets every epoch's CHAIN. *ch*: 16 random bytes, new whenever the
members' sessions are made again (a start, a resume, a chain replay, a park's resume); (ch, epoch, msg_id) names a
message (a REWIND or RESET reuses ids with a higher epoch). A *network*: the candidate's NET as the head's link sees
it (03.2: the /16 or the /48; the candidates' `@tag` in the lab), never a card's claim; owners are hidden (decision
104), so every rule here counts networks. The asking person's *own* devices: those its node says are its own (03.11's
`dir own`; the lab: the candidates' tag `own`).

## 2. Shapes
A chain starts with every hop via head (no step waits for a dial: C-04's 2 s, M8); a hop becomes
direct between two steps once b's lead reports its link to b+1's lead UP (CHAIN_OK "up" 1) and the chooser (section
8) predicts it cheaper: a CHAIN of the next epoch moves it and 7a keeps it whole. Block 1's input always comes from
the head; the last block's lead always answers the head (its control connection carries the rows, as ANSWER today).
NEW lab switch MT_BLOCK_RING_WAIT=1 (named): the head waits for every link (FORMING, at most 5 s) and the ring runs
from step 0, for the cases that need it. The star as built (04.3): section 16.

## 3. States
A member's session (member side): JOINED (a star member, as today) -> CHAINED(e, role lead | hold) on
a CHAIN -> CHAINED(e', ...) on each CHAIN with e' > e (an older or equal epoch: ignored, said in its log). Its row
links, each: DIALING (the lab's route: 3 s; a dial by card: 02.15's 20 s) -> GREETED (LINK_OK checked) -> UP -> DOWN
(LINK_DOWN said to the head). A lead forwards each answer on its next links (the next lead's link first: 7a); a hold
member keeps its answer in its output log and forwards nothing. The head per chain: RUNNING (from the first CHAIN,
hops via head until their links are up) -> REPAIRING(b) (a TAKE, a FEED or a dispute's third at block b) ->
RUNNING; PAUSED (no member for a block: 04.10); with MT_BLOCK_RING_WAIT, FORMING (at most 5 s) before RUNNING. The
head per member: section 6's states, per block, unchanged.

## 4. Messages
(MTB2's 24-byte header `"MTB2" | u16 2 | u16 type | u32 msg_id | i32 pos0 | u32 n | u32 bytes`;
every message after a greeting carries the 16-byte tag of I23/285b; JSON payloads at most CTL_MAX 4096 bytes; type
10 is 05.2's T_NOTICE, built before this round's code):
| type | name | direction | payload |
|---|---|---|---|
| 11 | CHAIN | head -> member | JSON: "ch" (32 hex), "epoch", "block" (1..N), "role" ("lead" or "hold"; nothing else: a checker is "hold"), "lead" (the one key whose rows it computes in this epoch, 64 hex, or "head"), "warm" (at most one key: the first follower of b-1, whose link it accepts and keeps open without computing from it), "next" (a lead's only: up to 4 of {"key", "port": the receiver's door port from its HELLO_OK, "route": the lab's "127.0.0.1:port"}, the next block's lead first, or "head"), "via" (keys of next members the head feeds for it: section 8's feasibility), "gap" (msg_ids [first, upto) the head will feed this member: 7b), "from" (the msg_id this config holds from) |
| 12 | CHAIN_OK | member -> head | JSON: "epoch", "links": [{"key", "side" ("out" or "in"), "up" 0/1, "rtt_ms"}]: sent when every next link is UP or failed, and again when a link comes UP later; the receiving side reports the trip it measured at the greeting (the head takes the larger: m8) |
| 13 | REPORT | member -> head | binary, 120 bytes: u32 epoch (its config epoch, 7a), u32 flags (bit 0 forwarded, 1 held, 2 fed, 3 recomputed by REWIND), u8[16] h_out, u8[64] sig_out (its trailer signature over h_out), f32 comp_ms (a hint), u32 queue, f32 next_rtt_ms (a hint; 0: none), u32 0, u64 link_out_bytes, u64 link_in_bytes (since the last REPORT); header id/pos0/n: the message's; sent after the compute |
| 14 | TAKE | head -> member | JSON: "epoch", "from" (a floor for 7b's start: 1 + the highest msg_id any member of b+1 has sent a RECV or HAVE copy for), "same" (1: its kind is the lost lead's, so its bytes are the same, I2): it leads from 7b's start |
| 15 | FEED | head -> member | JSON: "to" (key), "port", "route", "log" ("in" or "out"), "first", "upto" (msg_ids, upto exclusive), "epoch" |
| 16 | DIGESTS | head -> member | binary: n entries of 28 bytes (u32 msg_id, i32 pos0, u32 n, u8[16] h); header n = entries <= 512; bytes = 28 n |
| 17 | AUDIT | head -> member | JSON: "msg", "log" ("out", the default, or "in": the rows it received); answered within max(2 s, 3 x its median REPORT delay) (I14) |
| 18 | AUDIT_ROWS | member -> head | binary rows, n x width x 4, as ANSWER (comp_ms and queue first); "out" rows must hash to its REPORT's h_out, "in" rows to its RECV's h_in |
| 19 | LINK_DOWN | member -> head | JSON: "key", "why" (broken, deadline, bound, wrong key, bad rows, not numbers, not the lead, no HAVE, gap, rows before their CHAIN, dial limit), "msg" when one is named, "hdr" (hex: the offending header and trailer, for "not the lead") |
| 20 | LINK_SIG | sender -> receiver | JSON: "key", "sig": the sender's Ed25519 signature (below) |
| 21 | FEED_BAD | member -> head | JSON: "from" (key), "msg": a fed message whose hash is not the digest's |
| 22 | RECV | member -> head | binary, 84 bytes: u32 epoch (the trailer's), u8[16] h_in, u8[64] sig_in (the sender's trailer signature; 64 zero bytes when the sender is the head itself, block 1); header id/pos0/n: the message's; sent by the reader thread the moment a message is whole and checked, before it waits for the model (M5) |
| 23 | HAVE | receiver -> its lead on the row link, and a copy to the head | binary, 20 bytes: u32 epoch, u8[16] h of the last message it holds whole; header id = that msg_id (0: none), pos0 and n its own (7b) |
| 24 | REWIND | head -> member | JSON: "epoch", "upto" (7c) |
| 25 | CARD | head -> member | binary, at most 1,200 bytes: a next member's card (02.15's "DNC1"), one message a card, before the CHAIN that names it; the member writes it to a file in its own folder and asks its node (MT_BLOCK_NODE_CTL, 05.3's name) `dial <file> <port>`; the answer `ok <address>` is that link's route (M8) |
**The FWD trailer (C1, M1).** Every rows message a CHAINED member sends (a STEP on a row link, its ANSWER on the
control connection, a STEP of a FEED) carries, after its rows and before its tag, 68 bytes: u32 epoch (the sender's
config epoch, 7a) | u8[64] sig, the sender's Ed25519 signature by its device key (I23; mtid::ed25519_sign) over
"MTB2-FWD1" | ch (16) | u32 epoch | u32 msg_id | i32 pos0 | u32 n | h (16); the header's bytes count it. The hash h:
the first 16 bytes of SHA-256 over the rows' bytes exactly as sent, the function the head already votes with
(on_answer's `sha256(rows.data(), nf * 4).substr(0, 16)`), so star and ring votes compare. A receiver checks, before
the message is queued for the model, in this order: the tag, the hash, the signature by the key its CHAIN names as
"lead", round 160's check (every value finite, |x| <= 1e6); a failure: not computed, LINK_DOWN "bad rows" or "not
numbers" with the msg. On a hop via head the head forwards the lead's trailer unchanged with the rows (RECV's sig_in
is always the lead's); the head's own rows (block 1's input) carry 64 zero bytes. Cost: one signature a message a
member, one check a message a receiver, 68 bytes a message a copy (NOT VERIFIED: mt-id's Ed25519 times on the
slowest device: 04.4's selftest prints them; tens of microseconds expected against steps of tens of milliseconds).
**The row link:** the sender dials ("route" in the lab; in the network its node's answer to `dial`) and sends HELLO
with "intent" "rows", "ch", "idv" 2, "eph"; the receiver answers HELLO_OK with "key", "eph", "sig" over "MTB2-LINK1"
and, each with its length before it: both eph, its key, the sender's key as its CHAIN names it (its lead or its warm
key), ch; the sender then sends LINK_SIG over the same text with its own key (both sides proved: the SIGMA pattern of
IKEv2's signature mode). The greeting binds ch and the two keys, never the epoch: a link outlives epochs (the trailer
carries the epoch). Tags as 285b with the labels "MTB2-TAG1 s>r" and "r>s". Then rows go as STEP (type 3, header id
= msg_id) with the trailer; HAVE and PONG go the other way; PING/PONG every 5 s keep the link and measure its trip. A
receiver takes a link only from its CHAIN's "lead" or "warm" key for that ch. On each CHAIN a member tells its node
the keys it expects (`expect <key hex> 60`, the line owed by 02.15: an expected key is not one of its 8 strangers a
minute) and dials at most 8 new keys a minute for one head (past it: LINK_DOWN "dial limit", the hop via head: m10).
- **Owed to plan 06 (m11):** AUDIT's "log": "in" lets the head pull a disputed message's input from a member before a
REWIND or a goodbye wipes it: an exam's evidence (integrity-spec E7, "every message's split and rows up to the failed
one") for a block whose rows the head never held. Plan 06 says when it pulls and how it keeps them.

## 5. Who checks what the head no longer sees
Every receiver sends a RECV for every message (what it received,
with the sender's signature) and every member a REPORT for every message it computed (what it computed, signed). The
head checks, per message and block b, in this order, on the RECVs (a bad forward is caught before b+1 computes it):
(C1) every RECV of b+1 holds the same h_in; (C2) that h_in equals the h_out of b's lead's REPORT; (C3) I15's vote over
h_out of b's members of the lead's kind (judge(): one vote a network, decision 104; a third asked; the redo, now a
REWIND: 7c); a match from a member whose network also holds a place in block b-1 or b+1 counts neither as
"confirmed" nor toward I22's clean checks (M4: it may have copied a hash its neighbour received); (C4) other kinds:
the head draws 1 message in 16 a block with its own random number, after the fact, and sends AUDIT to the lead and
to one other-kind member; AUDIT_ROWS compared under MT_BLOCK_XTOL as cross_check() does; (C5) the last block: the
head hashes and checks the rows it receives, as today; (C6) round 160's check at every receiver (the trailer above);
(C7) I21 per block: the head draws for each block on its own, with block-layer-spec I21's chance (1, or 1 in 4 under
pressure), whether that block is checked; I22's forced checks stay per member; the checker is a hold member fed by
b-1's lead like the others, and nothing on the wire says it is one (C2: so b+1's receivers tell b's lead nothing).
**Blame, only on statements that can be checked** (decisions 91, 98; C1):
| what the head holds | who is at fault | done |
|---|---|---|
| two valid signatures of one key over different h for one (ch, msg_id) with no RESET or REWIND reaching that msg_id between their epochs (two RECVs, or a RECV and the key's own REPORT) | the signer sent two versions, or reported what it did not send | dropped, I22's penalty; the two signed statements kept as the evidence (hashes only, no user's rows: anyone can check them); the version that stands is the one equal to its block's same-kind majority (C3), else the one b+1's lead holds: a hold member of b+1 that computed the other is released (no fault), b+1's lead that did: REWIND to that message (7c) |
| a RECV whose sig_in is not a valid signature of the lead its CHAIN named | the receiver lied | dropped, excluded for the conversation; no penalty (only the head saw it); nobody else touched |
| a LINK_DOWN "not the lead" whose trailer is a valid signature of the warm key for an epoch in which it had no TAKE | the warm member wrote first | dropped, I22's penalty (its own signature and the head's record of TAKEs) |
| a receiver's "bad rows" or "not numbers" | not known yet | nobody blamed (CH-I19); the head AUDITs that message at the lead: rows that hash to the lead's signed h and fail round 160's check: the lead dropped (I19, as round 160); rows that pass: the head forwards them itself (that receiver via head for the epoch); a receiver that says it against two different leads in one conversation is released, never penalized |
| AUDIT_ROWS that do not hash to the member's REPORT, or none within the deadline | the member | dropped, excluded for the conversation ("its audit rows are not what it reported", or frozen: I4) |
| C3: an outvote | as today | the outvoted member dropped and penalized; REWIND (7c), the words from it taken back |
| C4: two kinds differ over XTOL | a dispute (one against one, as I15's) | a third member (any kind, a network neither holds) is audited on that message: a hold member already in the block first, else a joiner fed b's input log up to it (04.5); the one over the tolerance against both others is dropped; if it led: TAKE, and the words from that message are taken back and written again (decision 106 (2)), by REWIND; no third within 60 s: nobody dropped, `XDISPUTE b%d msg %d: no third` counted (decision 96) |
**What is left (the true sentence, M4).** A REPORT proves a member knows a hash, not that it computed: in the ring
every member of b+1 holds b's answer. The adjacency rule (section 8, decision 106 (3)) and C3's discount keep one
network from vouching for itself; two networks that work together across adjacent blocks can still tell each other
the next block's receivers and copy hashes (integrity-spec T2, T5); the hidden exams examine both members of a decoy
(integrity-spec 9.3) and catch a copier of a wrong answer; a takeover exposes a member that holds no rows (CH32).
Plan 06 is told that a decoy must not give every block a twin (the count of hold members would say "exam").
**Considered and not taken:** checkers fed by checkers (a second chain of the leads' kinds, compared block by block:
leads never see a checker). After a divergence every later checker must be fed again, and a block without a checker
breaks the second chain and tells its feeder; the adjacency rule and the per-block draw cost less.

## 6. The journal per block
(a) The head: the token journal (MTBJ1) gets a version 2 (first line `MTBJ2 <prompt
hash> <cuts>`, and ` <layout hash>` once 04.7 exists; step lines unchanged; a NEW line `C <step> <epoch> <b>:<key16>,...` at every epoch: who led
each block, for the evidence and for a resume that prefers the same members); in memory a *digest log* per block
(msg_id, pos0, n, h_in agreed by C1-C2, the epoch it was set in): 32 bytes a message a block, never on disk; a RECV
or REPORT of an epoch below the last RESET's or REWIND's that reached its msg_id is old and never judged. (b) Each
member, per session: an *input log* (every message's rows as received, refused guess rows included: the same
shapes, I2) and an *output log* (every message's rows as computed), each bounded by ctx x (1 + g) x width x 4 bytes
(g = the guesses a step; the worst case is every guess refused: 48 MB a log at 2,048 x 2,048 with g = 2, 96 MB a
session, 384 MB for 4 sessions); the design is sized for 2,048 positions (MT_BLOCK_CTX above 2,048 is refused in a
chain); a STEP that would pass the bound is refused before it, plainly (ERROR(NO_ROOM) "its logs' bound": the head
releases the member, no fault); counted in its room (I9); locked in RAM where the system allows (VirtualLock after
SetProcessWorkingSetSize on Windows, mlock elsewhere), else said once in the member's log (privacy-spec 5.4's limit,
paged to disk, then covers them); wiped at the session's end with the session (P1, member_zero; Z2 on the ring: 04.5).
(c) Every member of block b holds the same input log (C1): any of them can feed a joiner of b exactly, whatever its
kind. A lead's output log is b+1's input log.

## 7. Replacement per block
Warm (a follower): the lead of b is declared lost (its control connection broke, a
LINK_DOWN "broken" from b+1 naming it, or no REPORT of a message within its compute deadline counted from its RECV
of it: I4, max(3 x its median compute, 250 ms)); the head picks b's first FOLLOWING member that owes nothing older
(I8's pick), sends CHAIN(e+1) to every member (b+1's naming the new lead) and TAKE(e+1) to the new lead; 7b gives
where it starts. Warm links (M6): only I8's first follower of b keeps a link to b+1's lead (opened at CHAIN, PING
every 5 s: B.13's "warm links to replacements"); another follower dials at its TAKE, and b+1's hold members are fed
via head until their links come UP. Cold (no follower): EMERGENCY (I8): a candidate is joined, sent DIGESTS of b's
input log and fed by FEED from a source chosen in this order: a member of b, then b-1's lead (its output log, valid
for the messages whose h_out equals the digest), then (no source holds a message) the whole chain replayed from the
head's own record as a resume is (block-layer-spec 9, replay ahead). The joiner checks each fed message against
DIGESTS before computing it (FEED_BAD otherwise: the source dropped, another source fed). A joiner goes live when
the head names it in b-1's lead's next (CHAIN e+1, "from" = the first message not fed).
*Round 994 (mt-block v2.254; docs/later-phase-spec.md 1.10; each off by default):* the pause a person sees at a
takeover is written as one line per takeover, `TAKEOVER b<b> warm|polite|cold|replay: loss seen at step k, next word
+ms (detect, decide, feed, first step)` (MT_BLOCK_TAKEOVER_LOG=1); under D1 the followers go in ascending Tc, the time
a cold replacement of their block would take (MT_BLOCK_FOLLOW_RANK=1); a replacement's join may take a member's
reserve place (MT_BLOCK_RESERVE). The feed split over several sources is specified there, not built (this section's
one source at a time stands: a fed joiner's hold cannot take a later contiguous piece).

## 7a. Epochs and order (M1)
Control messages and rows travel different paths, so arrivals are ordered by the
epoch, never by the head's send order. (1) Every CHAIN, RESET and REWIND carries the next epoch and goes to every
member of the chain. (2) A sender's *config epoch* is the epoch of the last CHAIN, RESET or REWIND that changed what
it sends or to whom; its trailers carry it (an unchanged lead keeps stamping its old epoch, so no receiver waits for
a CHAIN that changed nothing for it). (3) A receiver keeps E (the last epoch applied), its lead L and E_L (the epoch
whose CHAIN first named L; a RESET or REWIND at epoch R raises E_L to R). A rows message of epoch x from key s: x > E:
held until epoch x is applied (at most 1 s and the 32 MB queue; past it the link closed, LINK_DOWN "rows before
their CHAIN"); then s is not L: not computed (a warm key: LINK_DOWN "not the lead" with its trailer, 5's blame; a
former lead's late rows: dropped, the link kept); s = L and x < E_L: dropped as old, the link kept; s = L and
E_L <= x <= E: computed, in msg_id order. (4) A message with the (msg_id, h) of one held is dropped (sending again is
safe); a msg_id held with another h is dropped and said (the version held stands: 7b); a msg_id past the next one
expected is held while the CHAIN's "gap" says the head feeds the missing ones (at most 1 s), else LINK_DOWN "gap"
(no fault: that receiver via head). (5) Strict priority (M6): a lead's writer threads serve the next lead's link
first; a hold member's link sends a message only when the next lead's queue is empty (hold members may lag: I13
judges them, the checker at 8 times a follower's lag).

## 7b. Where a new lead starts (M1, M2)
When a CHAIN names a new lead L' for a receiver, the receiver sends HAVE on
its link to L' and a copy to the head. L' writes nothing before it holds the HAVE of every receiver whose link is UP
(at most max(250 ms, 3 x that link's trip); a link without it: closed, LINK_DOWN "no HAVE", that receiver via head).
start = max(TAKE's "from", every HAVE's msg_id + 1): the first message no member of b+1 holds. The version a member
of b+1 already holds is the message: nothing is rolled back and no block after b+1 ever sees a message twice. L'
writes from start on every link. A receiver r with HAVE_r + 1 < start lacks [HAVE_r + 1, start): with "same" 1 L'
writes them first from its output log (the same bytes, I2); with "same" 0 the head fills them (AUDIT "in" at a member
of b+1 that holds them, checked against its RECV; then fed STEPs on r's control connection, named in r's CHAIN as
"gap"). The text before a takeover is the old lead's kind's, after it the new one's (Q1, as RD2 says). A message is
replaced only when its sender is dropped for it on 5's evidence before any member computed it; once computed, only
by REWIND (7c).

## 7c. REWIND (M7)
The redo after an outvote at block b, message i (C3), and after a dispute's verdict against a
lead (C4): REWIND(e+1, upto = i) to every member of every block. A member clears its sequence (as RESET does),
computes its own input log's messages below upto again in their original shapes, cuts both logs at upto, and sends a
REPORT (flag 3) of the last one; the head checks that h_out against its digest log (the state is proved rebuilt). No
row on any line; no session or slot freed (under PRESSURE no block goes cold). Only the faulty member is dropped
(I22's penalty for an outvote); its block goes on with its follower (TAKE) or a joiner (FEED). The head keeps the
rows it received from the last block (its tail's input: its own user's data) and rebuilds its front and tail itself;
the words from i are taken back (RETRACT, decision 97). The whole chain's replay stays only where no log holds a
message (CH23).

## 7d. Details the ring's code fixes (plan 04's round 04.4) (specified 17 Nov from the plan, not yet built)
(The plan's line: chain-spec 4, 5, 7, 7a, 7b and 7c as written in 04.1. Details fixed here:)
- A member's session in a chain has one worker thread (today's member_v2 loop) fed by an event queue; each incoming
  connection bound to the session (the head's, and every row link) has a reader thread that checks a message whole
  (its tag; for rows the trailer's hash and signature and round 160's check), sends RECV on the head's socket under
  its send lock, applies 7a's epoch rules (a held queue for rows ahead of their CHAIN) and queues it. The queue is
  bounded (32 MB, I13): past it the reader closes its connection (LINK_DOWN for a row link; the head's: the session
  ends as today).
- Each outbound row link has its own queue (32 MB) and writer thread with I14's deadline a message (max(10 s, bytes /
  64 KB/s)); a link past its bound or deadline is closed and named in LINK_DOWN. Strict priority (7a (5)): a hold
  member's writer waits on one condition while the next lead's queue is not empty. A lead never waits for a slow
  receiver before its next compute (I5 on the member's side).
- The feasibility line of chain-spec 8 (built here, used by 04.6's chooser): steps a second x r x width x 32 x
  receivers <= 0.7 x the lead's uplink in bit/s; the uplink is the head's measure (the first message of 256 KB or more
  on that hop: bytes x 8 / (its RECV's arrival - the lead's REPORT's arrival - the hop's one-way trip)), unknown =
  1,000 kbit/s; a hop that does not fit gets its hold members fed via head ("via"), said once:
  `HOP b->b+1: %d receivers do not fit the uplink (%d kbit/s): via head`.

## 7e. The journal and the replacement per block, details (04.5) (specified 17 Nov from the plan, not yet built)
(The plan's line: chain-spec 6 and 7 as written in 04.1, plus:)
- **The polite exit (F-04, core plan 4.8):** a lead's BYE that arrives between two steps (its owner closing, or
  giving way: round 284's G2 says goodbye "between two steps") moves the lead before the next message is sent: CHAIN
  e+1 and TAKE from that message, and no step waits (no pause at all). A BYE in the middle of a step is a loss (warm
  TAKE).
- **The feed's source, chosen by the head:** (1) a FOLLOWING member of the same block (any kind: CH-I1 makes their
  input logs equal), the least loaded first; (2) b-1's current lead for the messages whose h_out of that lead equals
  the digest (the head knows every member's h_out per message); a message no source holds: (3) the chain replay. The
  head sends the joiner DIGESTS of [0, upto) first (512 entries a message), then FEED to the source. The joiner
  computes a fed message only after its digest matched; a mismatch: FEED_BAD, nothing computed from it.
- **The chain replay** (only where no log holds a message: an outvote is a REWIND, 04.4): every member of every block
  told goodbye and joined again under a new ch, the steps replayed from the head's record with the replay ahead
  (block-layer-spec 9, MT_BLOCK_REPLAY_AHEAD), the text not taken back (it stands): the star's redo code path without
  its RETRACT.
- **The dispute's fed third (M3):** a cross-kind dispute (chain-spec 5, C4) whose block holds no third member: a
  candidate of any kind from a network neither disputant holds is joined as a hold member, sent DIGESTS of b's input
  log up to the disputed message and fed by FEED (the sources above), audited on that message; the verdict as 04.4's
  (no third within 60 s: `XDISPUTE b%d msg %d: no third`, nobody dropped).
- **The logs wiped (m2):** a chain's end wipes both logs of every member (member_zero), Z2's rule on each member.
- **MTBJ2:** first line `MTBJ2 <prompt hash 32 hex> <cuts>` (04.7 appends the layout's hash); `S` lines as MTBJ1; `C <step> <epoch> <b>:<key16>,...`
  at every epoch. A resume reads MTBJ1 and MTBJ2 (MTBJ1: a one-block star). A resume with other cuts than the file's:
  refused ("RESUME: the journal's chain has other blocks: it starts from the beginning").
- Failure cases added to chain-spec 13: the source of a feed dies (the joiner's catch-up deadline, I11: the next
  source); the joiner dies while fed (J3: the next candidate); the feed is slower than its catch-up deadline (dropped,
  I11; the chain replay when no faster source exists); a resume whose members hold other blocks (WRONG_MODEL at HELLO).
- Invariants: CH-I6, CH-I7 (04.1); CH-I12 a polite exit between steps costs no step time (no step over 1.5 x the median
  around it).

## 8. Choosing the chain (04.6) (specified 17 Nov from the plan; made exact, piece by piece, in section 19)
- **With the economy's protocol (economy-protocol-spec 6.2; noted in round 588):** decision 106 (3) becomes: two devices of one network are never adjacent while a near-equal choice exists, except the asking person's own devices and his friends'.
(The plan's line: chain-spec, NEW section 8 "Choosing the chain"; latency-observability-spec A1's rule and L-I1 reworded in)
this round, before its code (m6 (a)): "a budget ranks chains and never refuses the best one; a hop over 40 ms sends
the head to the next region's cards first" and "L-I1: no chain is chosen whose predicted time between words exceeds
its budget by more than 10% while one within it exists".
- **Inputs, by trust (m8):** the head's own measures first: each candidate's HELLO_OK round trip, its measured answer
  times (Cand::speed), a live chain's hop times from RECVs (04.9), CHAIN_OK's trips (both ends; the larger), the
  uplinks it measured (04.4); a REPORT's comp_ms and next_rtt_ms and the cards' claims (field 8: t1, t512, uplink;
  field 12: up to 8 next-block keys with trips) are hints only, re-measured before the chain runs (03.8's trap).
- **The cost of a step of r rows** (r = the mean rows a step of the last 16 steps; at the start 1 + MT_BLOCK_MTP),
  times in ms, uplinks in kbit/s (bits / kbit/s = ms): compute(m) = t1 + (r - 1) / 511 x (t512 - t1) (expect_ms); a
  direct hop m -> m' (m' the next lead) = trip(m, m') / 2 + r x width x 32 / uplink(m): one copy, the next lead's
  link is served first (strict priority, chain-spec 7a); a hop via head = trip(m, head) / 2 + trip(head, m') / 2 + r
  x width x 32 / uplink(m) + r x width x 32 x receivers(b+1) / uplink(head) (M6 (5)); the ends alike: head -> block 1
  = trip / 2 + r x width x 32 x receivers(1) / uplink(head), the last block -> head = trip / 2 + r x width x 32 /
  uplink(last); the head's own front and tail measured on itself. uplink(m): the head's measure (04.4), else the card's
  field 8 (02.9's uplink_peak_kbit, the map's K12) as a hint, else 1,000 kbit/s (the low end of home lines, M6 (3)). An
  unknown trip makes that hop via head. NEW named input `uplink_mbps` (K12): a floor on a lead's uplink for long
  prompts that plan 07's 07.16 sets (its INV-30 rule: a prompt over 2,000 words prefers a lead over 20 Mbit/s);
  default 0 (no preference): a lead below the floor ranks after every lead above it.
- **The objective (M6 (4)):** at a conversation's start, the prompt's transfer (P x width x 32 x receivers(b+1) /
  uplink(lead of b) at each hop, the slowest counted, and the head's own to block 1) plus n_gen / words a step x the
  step; between answers, the step alone. A hop that fails 04.4's feasibility line gets its hold members via head
  (their bytes on the head's uplink in its cost), or that candidate is not taken for it.
- **The choice:** dynamic programming over the blocks in order (Dijkstra on the layered graph, as round 148's
  chainsim.py): best(b, m) = min over m' of best(b-1, m') + hop(m', m) + compute(m); K = 16 candidates a block (03.8's
  best by measure), at most 16 x 16 x (N-1) edges; the 32 best chains kept (a k-best DP). Among the chains within
  MT_BLOCK_CHOOSE_BAND (default 0.05) of the best, one at random weighted by 1 / cost (decision 86; the tier's bar is
  plan 05's parameter: a named hook).
- **Networks (C2, M4, m12; decisions 104, 106 (3)):** (1) no two devices of one network (chain-spec 1) in adjacent
  blocks, in any role, while another candidate within 15% of the cost exists: the DP runs without same-network edges
  between adjacent blocks; if its best is more than 15% above the full graph's, the full graph's is taken and
  `ADJACENT b%d-b%d: one network (no other within 15%)` written (C3's discount then applies); the asking person's own
  devices (chain-spec 1) are exempt; (2) among the kept chains within 15% of the best, the one whose leads span the
  most networks (own devices exempt), ties by cost; (3) followers: for each block up to WANT - 1 (D1 and PRESSURE
  unchanged), ranked by compute(m) + hop(lead of b-1, m), a network other than the lead's and the adjacent blocks'
  preferred within 15% (directory-spec 7, D-R6); never a device key already holding a place in this chain while
  another candidate exists; (4) I21's checker draw reads no claim and no line of any candidate (T4, M10).
- **The budgets (L-I1, m6, decision 106 (1)):** the time between words = predicted step / words a step (measured; 1
  before a measure); budgets MT_BLOCK_BUDGET_MS (named defaults: 150 ms when every inner hop is direct, 250 otherwise).
  A chain within its budget x 1.1 is preferred over every chain outside it; a hop with a measured trip over 40 ms
  sends the head to the neighbouring regions' cards (03.5) first; inside the graph the cost decides (the 40 ms is no
  edge rule). With no chain within the budget the best runs: `NO CHAIN within the budget: best X ms between words
  (SLOW)`, and its speed is shown (the program's view, 03.9's models.status). No upper limit: a "not available" line
  is set only after the first measure on real devices (decision 106 (1)); NEW named parameter
  MT_BLOCK_UNAVAILABLE_MS (unset: none) waits for 04.12's numbers.
- **Re-planning (C.4, C.5, D.4; m5):** mid-answer only replacements, I7's promotions and a hop's move between direct
  and via head (CH-I14). Between two answers the chooser runs again on fresh measures; a new chain is taken when its
  predicted step <= 0.8 x the current chain's predicted step (both by this section's model on the same r; the
  new one scaled by the current chain's measured / predicted, so a model that is 20% off cannot fake a gain) AND its
  predicted gain over the next answer (n_gen words) exceeds the move's cost (the new members fed the conversation so
  far: its bytes over the source's uplink plus its compute). The move: the new members join and are fed (04.5's FEED
  or the head's record), then CHAIN e+1; the old ones get BYE.
- **The conversation's turns:** NEW `MT_BLOCK_TURNS_FILE` (one user turn a line, JSON strings): after each answer
  (the end-of-turn word or n_gen) the head adds the next turn with the chat template and goes on in the same sessions
  (the members keep their state: no prompt again); `MT_BLOCK_TURN_GAP_MS` waits between turns (PING keeps sessions).
- Failure cases: every card of a block stale (no candidate: PAUSED, 04.10); the chosen chain fails at CHAIN_OK (a
  route down: that hop via head, or the next chain); two heads pick the same member at once (NO_ROOM: the next best for
  that block only); claims far from the measure (the measure wins: DIR-I19).
- Invariants: CH-I13 no chain is chosen on claims alone: every trip of the chosen chain is measured before its first
  step, and every uplink is measured or taken at the unknown 1,000 kbit/s; CH-I14 a chain changes mid-answer only by a
  replacement, an I7 promotion, or a hop moved between direct and via head (a link up, a link cut, the feasibility
  line); between answers only by the 20% rule; CH-I23 (04.1) holds for every chain chosen.

## 9. The asking device's part (04.7) (specified 17 Nov from the plan; made exact, piece by piece, in section 20)
(The plan's line: chain-spec, NEW section 9 "The asking device's part":)
- **The tail:** the head computes [a, L] after the last block, then the output and MTP on the tail's rows. NEW
  `MT_BLOCK_TAIL=<a>`; default a = L (one layer, decision 102's "the model's last layer"); `none` keeps today's shape (a
  lab switch, named, for comparisons). The last member's block is [s_N, a). Rollback: the tail's memory is cut at
  pos0 as the front's is. The guesser and the word's choice stay in the head (D.6: nothing of them is sent). Not a
  privacy measure (m7; chain-spec 9 says so): the model is public, and the last member, holding layer a - 1's output
  and the model's weights, can compute the word from the rows it sends; one layer is the default for decision 102's
  shape and speed (about 4 ms a row on this PC's CPU from round 146's 60 ms for 15 layers: NOT VERIFIED on a weak
  device); privacy-spec 2.1's k is unmeasured (A-C3).
- **The layout file:** NEW `mt-block layout <whole.gguf> <s1> <cuts> <a> <out.layout>` writes one line a block:
  `first last width identity` (block_identity()), the head's front and tail included, and a last line `layout <first 32
  hex of SHA-256 over the lines before>`. A head given NEW `MT_BLOCK_LAYOUT=<file>` takes each member block's identity
  from it (no member tensor needed in its own file) and checks its own front and tail against it at start. Named
  shortcut: the layout is trusted as the model file is today; its signature comes with plan 05's signed manifest
  (open item E.1b), which replaces it.
- **The head's file:** a part file with the token table, the output norm and matrix, layers [0, s1) and [a, L] and
  the MTP layer: NEW options of tools\mt-block\gguf_part.py, `--also LO:HI` (more ranges) and `--head` (the output
  matrix and the MTP layer's tensors); loaded with LLAMA_MT_PART_LAYERS=0:<s1>.
- **No weights to members (E.5), as an invariant:** CH-I15 nothing the head sends a member is a weight: MTB2 has no such
  message (STEP carries rows); each member reads its own block from its own disk (fetching it is plan 05's E.3b).
- Failure cases: a layout whose last line does not match its lines (refused at start); the head's own front or tail
  identity not the layout's (refused: the wrong file); a member whose HELLO identity is not the layout's (WRONG_MODEL,
  as today); MT_BLOCK_TAIL outside (s_N, L] (refused at start); a part file without the MTP layer and MT_BLOCK_MTP > 0
  (refused, as today's "the model has no MTP layer").
- The writer: none (decision 105 withdrew decision 101's "the writer from 16 GB"); the guesser is MTP alone.

## 10. The bytes on a member's line (04.8; the review's M10, the map's K2) (specified 17 Nov from the plan; made exact, piece by piece, in section 21)
(The plan's line: chain-spec, NEW section 10 "The bytes on a member's line" (the review's M10 and the map's K2):)
- **The head counts**, per member and conversation: the bytes it sent and received on the member's control session
  (the I/O thread adds each write and read: RECV, REPORT and the trailers included), plus the REPORTs'
  link_out_bytes and link_in_bytes (the row links). An event at each answer's end: `BYTES member %d (key %s): out
  %llu in %llu, this conversation`.
- **The member's figure:** HELLO_OK's `"line": {"metered": 0|1, "mb": N}` (05.3: what is left of the day's
  commitment C, i.e. C - served_24h); the card's field 16 carries C (03.8); the head takes the lower, and reads
  "line" again at each 60 s probe (M10 (5): HELLO_OK is once a session, and other heads spend the same figure).
  MT_BLOCK_LINE_MB stays only as the test hook when no offer file (05.2) exists.
- **A role's predicted bytes** (05.3's E, one function for head and member, with the role's out copies c: 0 for a
  hold member, 1 for a star member or the last block's lead, its receivers for an inner lead): E_role = 1.05 x 4 x
  n_embd x (P + W x (1 + g)) x (1 + c) + (72 + 284 + 68 x c) x steps (72: 05.3's headers and tags; 284: a chain
  member's RECV and REPORT with their headers and tags; 68: a trailer a copy), plus a reserve of one feed (the whole
  input log so far: M10 (3)).
- **The head's rules** (the lead's placement by the line, rule (1)'s second half, off by default since 21.7)**:** (1) a metered
  member is never given a role whose E_role exceeds its "mb" (CH-I16); it is
  placed where its bytes are fewest: a hold role first, the last block's lead next (one copy out), an inner lead last
  (M10 (1)); (2) I21's checker draw reads no "line" (I21's draw reads no member's report: T4, E11); a drawn member whose
  figure cannot hold the role refuses the join itself (LINE-I2) and the draw goes on; (3) 04.5's feed sources: a
  metered source last, and the feed's bytes counted against its figure before it is chosen (M10 (2)); (4) at 75% of a
  lone metered lead's figure the head joins its replacement as a hold member, fed from b-1's lead's output log, so
  that at 90% the move is a warm TAKE between two steps (M10 (4)); a hold member at 90% is released; neither is a
  fault or a flap.
- **The member's own guard** is 05.3's (a join refused when served_24h + E > C; a running session gets T_NOTICE
  `"why":"line"` and is handed over, never cut); this round adds no BYE guard of its own (K2).
- **No weights over a line** (CH-I15, 04.7); the lab chain's own count (LLAMA_MT_RPC_COUNT) stays plan 07's and 01's.
- Failure cases: a member whose "line" lies (claims unmetered: its own bundle; claims a smaller figure: it works less:
  the lie costs only the liar, 03.8); a T_NOTICE "line" from a lead (the 75% replacement takes over; none: 7's warm or
  cold path); an estimate too low (05.3: T_NOTICE absorbs it); the count overflows (u64: never in practice).
- Invariants: CH-I16 no metered member is given a role whose predicted bytes exceed its figure; CH-I17 every byte of a
  member's sessions with this head is in its conversation's count.

## 11. A chain over hours (04.9) (specified 17 Nov from the plan; made exact, piece by piece, in section 22)
(The plan's line: chain-spec, NEW section 11 "A chain over hours":)
- **Coming back (C.4):** a member lost keeps I19's exclusion (10 s, doubling) and 03.9's flap time; after it, the
  head's re-probe (every 60 s, MT_BLOCK_REPROBE_S) sees it again. Mid-answer it may join its block as a spare only when
  expected 20% faster than the block's slowest (I7) and lead only by I7's promotion (20% faster, twice, matched answers);
  between answers by the chooser's 20% rule (04.6). Nothing else moves a chain back.
- **A slow line (C.5):** each hop's time is measured every step on the head's own clock (M5, m8): the next block's
  lead's RECV of a message minus the lead's REPORT of it, corrected by each one's one-way to the head (RECV is sent on
  arrival, before the model: the next block's compute and queue are not in it). A REPORT's comp_ms and next_rtt_ms are
  hints, never this measure. A change mid-answer is made
  only when its saving over the answer's remaining words (n_gen minus the words so far, at the measured words a step)
  exceeds its cost, measured twice on the same steps: (a) a faster follower of the same block: I7's promotion (cost
  one step's timing wait); (b) a follower of the previous block with a faster warm link to this block: TAKE (cost one
  trip); (c) the hop via head when the direct hop's time exceeds the head's two one-ways by 20% (cost none). The 20%
  and "twice" thresholds stay named guesses until 04.12 measures real lines (C.5's own words).
- **OS restarts (C.7):** (a) with notice: the member's handler for the system's notice (Windows: the console's close,
  log-off and shutdown events; macOS and Linux: SIGTERM, today's member_sig) says BYE to every session at once; the
  head treats it as the polite exit (04.5: no pause between steps). (b) without notice: a loss (a warm TAKE, or the
  cold path). (c) after the restart the device's runner (04.11) starts the member again under the same key: (C.4).
  (d) a restart already pending on Windows (the Windows Update key `RebootRequired` present: read-only): NEW HELLO_OK
  field `"restart": 1`; the chooser gives such a member no lead while another candidate exists. Named: (d) on Windows
  only; macOS's pending restart is not read (NOT VERIFIED that a program can read it without admin).
- **A member that keeps coming and going (B.15, head side):** 03.9 decides what is a flap (`gone(..., 1)` after a join)
  and keeps it out 10 min x 2^(flaps-1). In a chain: a LINK_DOWN between two members whose control sessions with the
  head both stay up is a line fault, not a flap of either (its hop goes via head); a member with a flap in the last 7
  days whose flap time has passed may follow but does not lead while another candidate exists ("demoted, not banned":
  a follower that leaves costs nothing).
- **A new member found by the directory (B.13):** read_cards() (every 1 s after 03.2) adds the candidate; the spare
  rule (I7) joins it as a follower and I7's promotion makes it lead: R2 in a chain, with no MT_BLOCK_JOIN (which stays
  a test hook, named).
- Failure cases: a member that restarts in a loop (the runner's crash-loop rule, 04.11; the head's flaps); the shutdown
  notice arriving mid-step (a loss, as (b)); a slow line that recovers during the timing (the "twice" rule: no move).
- Invariants: CH-I18 a mid-answer change is made only on two measures that show it ends the answer sooner; CH-I19 a
  line fault between two live members is never counted against either member.

## 12. When the model or the context runs out (04.10) (specified 17 Nov from the plan; made exact, piece by piece, in section 23)
(The plan's line: chain-spec, NEW section 12 "When the model or the context runs out":)
- **Before asking:** a head given NEW `MT_BLOCK_MODELS_STATUS=<file>` (03.9's `<dir>\models.status`) refuses a question
  whose model is NOT_AVAILABLE before any member is used: `END: the model is not available now (C.13)`, as I16 refuses
  a long prompt. UNKNOWN or any other state: it tries.
- **PAUSED:** a block with no member and no candidate after the cold path's budget: the answer stops at the last word
  already resolved (the step in flight is dropped, nothing half-shown); the journal is flushed; `PAUSED: no member for
  layers X-Y (C.13)`; the other blocks' sessions are kept with PING up to MT_BLOCK_PAUSE_KEEP_S (default 110: under the
  members' 120 s idle limit), then told BYE; the head re-reads its cards and candidates every second. A holder found:
  joined, fed (04.5's sources, or the chain replay when the kept sessions were let go), `RESUMED after PAUSED: %.1f s`,
  and the answer goes on: its text equals the uninterrupted run's (CH-I2). After MT_BLOCK_PAUSE_MAX_S (default 600, a
  named parameter: what the user is shown meanwhile is the program's) the answer ends: `END: the model is not available
  (C.13); the journal is kept`, and MT_BLOCK_RESUME later goes on from it.
- **I18 in a chain:** MT_BLOCK_LOCAL stays the one-block lab switch it is (named); a chain never computes a member's
  block on the head; PAUSED is its answer (block-layer-spec I18 gets that line).
- **Shortened, not ended (B.18; the founder's question 1, reworded by the review's m9):** when the next step would
  pass the context (MT_BLOCK_CTX, the members' 2048 a session), the head keeps the conversation's first turn (the
  system prompt and the first user turn) and the newest whole turns, all of them inside half the context (the current
  answer always kept, cut from its start only when it alone is longer: named), sends RESET to every member (an epoch
  change: chain-spec 7a, so rows of the new prompt wait for it and a late REPORT of the old content is never judged),
  and sends the kept tokens as a new prompt through the chain (the replay ahead); `SHORTENED: %d positions dropped, %d
  kept`; the answer goes on. A cut inside an answer costs a replay of the kept half through the ring (about 8 MB a
  copy on every lead of the 35B, and tens of seconds of compute on CPU members): said to the founder with the question.
  Decision (the founder delegates design; reasons): half the context leaves room for at least 1,000 more positions
  before the next cut (one cut per long answer, not one a word), and whole turns keep the chat template valid;
  dropping the oldest turns first is what every chat program does with a full context. Until he answers, the head
  ends the answer as today (block-layer-spec I16, case H5).
- **Parked (E-12):** between turns the head keeps its sessions with PING up to NEW MT_BLOCK_PARK_S (default 300, a
  named parameter: a parked session holds a member's place; plan 05's capacity may lower it), then BYE to every member
  (`PARKED: the chain's sessions released`). The next turn chooses a chain again (04.6), joins it under a new ch (m1),
  replays the conversation from the head's record (the replay ahead), then the new turn.
- Failure cases: the block's holder comes back during the PAUSED's feed and dies again (PAUSED again; the pause's
  clock does not restart); a shortened prompt still longer than the context (only the first turn is longer: END as
  I16); models.status unreadable (tried as UNKNOWN, said once).
- Invariants: CH-I20 a PAUSED answer shows no word that a later RESUMED run would not show; CH-I21 a conversation is
  never ended by its length while its first turn and one newest turn fit the context.

## 13. Failure cases
(the case | what is seen | what the program does):
| case | seen | done |
|---|---|---|
| lead of b dies | its control link breaks; b+1's LINK_DOWN "broken" | warm TAKE in the same step (7, 7b); epoch + 1 |
| lead of b frozen | its RECV of i came, no REPORT of i within its compute deadline (I4, from the RECV) | dropped (I4), warm TAKE |
| hop b -> b+1 cut in silence, both alive | b's lead reported i, no RECV of i at b+1 within the hop deadline (3 x its median hop, >= 250 ms) | the hop via head (CHAIN e+1: b+1's lead "head", the head forwards with the trailer); no fault counted; the link re-dialed between answers |
| b+1's lead slow to compute (another head's prompt before it: 4 sessions, fair turns) | its RECV came, its REPORT later | I4 from its RECV, as the star's deadline today; never a hop fault (no via head) |
| a follower of b+1 behind (backlog > 4; the checker 32) | its RECVs late | dropped (I13); the lead's next without it (CHAIN e+1) |
| a lead's REPORT is not what it signed to a receiver | C2, with two signatures | dropped, I22 (5); warm TAKE; nothing rolled back |
| the lead sends two versions | C1, with two signatures | dropped, I22 (5); warm TAKE; a version unlike its block's majority already computed: REWIND |
| a receiver lies about h_in | its sig_in does not check | that receiver dropped, excluded; nobody else |
| a warm follower writes before its TAKE | LINK_DOWN "not the lead" with its trailer | the follower dropped, I22; the lead kept |
| rows that are not numbers | a receiver's LINK_DOWN "not numbers" | AUDIT at the lead: dropped (I19) if its signed rows fail; else the head forwards them |
| a follower's h_out differs | I15's vote | as today: majority, third; the redo by REWIND (7c) |
| other-kind garbage | an AUDIT over the tolerance | a dispute: the third (5); the words taken back (decision 106 (2)) |
| AUDIT_ROWS not what was reported, or late | the hash; the deadline | dropped, excluded (5) |
| a fed message is wrong | the joiner's DIGESTS check | FEED_BAD: the source dropped, another source |
| rows before their CHAIN | an epoch above the receiver's | held up to 1 s (7a), then the link closed |
| rows of an older epoch or a former lead | 7a | dropped; the link kept |
| rows of a ch the member was not told yet | no CHAIN for ch | held 1 s for the CHAIN, then the link closed |
| a receiver behind the new lead's start | its HAVE | its gap written (same kind) or fed by the head (7b) |
| TAKE while a link of the new lead is not UP | no HAVE on it | that receiver via head in the same epoch |
| a route answers with another key | the link's greeting | LINK_DOWN "wrong key"; that member not used |
| no row link can be made | CHAIN_OK "up" 0 | that hop stays via head; said in the head's log |
| the lead's uplink cannot carry every receiver | section 8's feasibility line | the hop's hold members via head ("via"); said |
| b's last member lost, no candidate | nobody to TAKE or feed | PAUSED (04.10), the answer stops at a word |
| an outvote at block b, message i | I15 | REWIND to i (7c); RETRACT |
| a member's logs at their bound | its ERROR(NO_ROOM) | released, no fault; another member (6) |
| one head makes many members dial one key | the dialers' limit; the receiver's `expect` | at most 8 new keys a minute a head (4); an unexpected dialer counted by 02.15's limits |
| the head dies | members' idle limit | every session freed (I6); its row links closed with it |

## 14. Invariants
CH-I1 every block's input for every message is the output of exactly one member of the previous
block, the same bytes at every member of the block, and no block receives one message with two contents; CH-I2 with
one kind a block, the text is one member a block alone's, through every TAKE, FEED, REWIND and epoch; CH-I3 a member
computes rows only from the lead its CHAIN names, of an epoch it has applied (7a), and an epoch only rises; CH-I4
every member's h_out of every message reaches the head signed and is judged as I15 judges in the star; CH-I5 for
every message, what b+1 received is what b's lead signed and reported, or that lead is dropped on two signed
statements; CH-I6 a fed message is checked against the head's digest before it is computed; CH-I7 a lead lost with a
follower that owes nothing older is replaced in the same step; CH-I8 the step waits only for the last block's lead's
rows (I5): RECVs, REPORTs, AUDITs and FEEDs never hold a step; CH-I9 a member's two logs are within 2 x ctx x (1 + g)
x width x 4 bytes a session and a row link's queue within 32 MB (I13); CH-I10 a hop is via head only when no direct
link exists, the lead's uplink cannot carry it, or it is cheaper; CH-I11 a member learns ch, its lead's and warm key,
its next's keys and cards only; CH-I22 nobody is penalized but on two signed statements of its own key, and nobody
is dropped on another member's unsigned word; CH-I23 two devices of one network are in adjacent blocks only when no
other candidate within 15% exists, or they are the asking person's own (section 8); CH-I24 nothing a member receives
tells it whether its block or the next is checked (the draw per block, the role lead or hold).
- **Named shortcuts:** the lab gives routes from mt-node's static seek maps (`map 127.0.0.1:P=Q`) through NEW
MT_BLOCK_ROUTES (the network: CARD and 02.15's `dial`); MT_BLOCK_WRITER (the lab's writer: removed from the network
by decision 105) and MT_BLOCK_PIPE >= 2 are refused in a chain of N > 1 (plan 07 builds the pipeline for MTP
alone); MT_BLOCK_LOCAL (I18) is refused in a chain of N > 1 (04.10 replaces it); MT_BLOCK_RING_WAIT (a lab switch).

## 15. The fake member (a test switch, named; 04.2; specified 17 Nov from the plan, not yet built)
- `MT_BLOCK_FAKE=1` on a member: it reads only the GGUF's tensor table and metadata (no llama model, no context): the
  block identity by block_identity() as today (so the head's HELLO check is the real one), n_embd from the metadata.
- Its rows: per session a state per position, S[p] = BLAKE2b-128(S[p-1] | split | last | the message's pos0 and n
  (i32, u32) | the row's index in the message (u32) | the input row p's bytes) (S[-1] = 16 zero bytes); output row p =
  0.5 x input row p + 0.5 x u, u the 2,048 floats in [-1, 1] of a xorshift64 seeded by S[p]. Deterministic; any lost,
  doubled, reordered or changed message changes every later row (I1 shows), and so does a feed or a REWIND that
  replays in other shapes (m4: the ring's new risk). A STEP at pos0 truncates S to pos0 (rollback, D = 1, as today).
- Its kind: `fake | <MT_BLOCK_VERSION>`; `MT_BLOCK_FAKE_KIND=<label>` gives another kind, and
  `MT_BLOCK_FAKE_NOISE=<x>` adds a relative difference x seeded by the label (another kind's ~2.7%: C4's audits).
- Its time: `MT_BLOCK_FAKE_MS=t1,t512` sleeps t1 + (n - 1) / 511 x (t512 - t1) ms a message (no CPU); its HELLO_OK
  says those figures. Defaults 40,400: a guess of a CPU member's order (round 146 measured 60 ms for a 1-row step
  of the 35B's 25-39 on this PC's CPU), named as a guess.
- Its room: the slots and every rule of section 8 of block-layer-spec unchanged (I6, I9 with the fake's own bytes, I20).
- Never in a release (m4): the fake is compiled only with NEW `/DMT_BLOCK_WITH_FAKE` (the test builds pass it); a
  build without it says `fake: absent` in its selftest and refuses MT_BLOCK_FAKE; a head refuses (WRONG_MODEL, "a fake
  member") a member whose kind starts with "fake" unless NEW `MT_BLOCK_TEST_FAKE_OK=1` is set on the head (a member
  never mixes fake and real).
- Failure cases: a file without the block's tensors (block_identity's error: it does not start); MT_BLOCK_FAKE with
  MT_BLOCK_NGL or MT_BLOCK_RPC (refused at start: one source of rows).
- Invariant FK-I1: a fake member's answers to the same messages in the same order are the same bytes on every run.
- **As built (18 Nov, mt-block v2.50 (plan 04.2), llama.cpp-mt-r278b\mt-block-r04-2.exe built with /DMT_BLOCK_WITH_FAKE;
  tools\mt-block\patches\r04-2-fake.py, r04-2-suite.py; experiments\r04-2-build.ps1, r04-2-suite-fake.ps1):** as above, with
  the choices the text left open, named: the width is `<arch>.embedding_length` and the last layer `<arch>.block_count -
  <arch>.nextn_predict_layers - 1` (the mini and the 35B: 41 - 1 - 1 = 39, last_layer()'s); every integer of S[p]'s input
  little-endian, split and last as u32; u from a xorshift64 (13, 7, 17) seeded by S[p]'s first 8 bytes, (x >> 11) x 2^-53 x 2
  - 1; MT_BLOCK_FAKE_NOISE x adds x x the row's RMS x sqrt(3) x a uniform [-1, 1] of a xorshift64 seeded by BLAKE2b-64
  ("DNILE-FAKE1" | label) xor S[p]'s last 8 bytes (so a row's relative distance is about x, the same for every member of the
  label); the kind `fake[ <label>] | <version>` (the noise is not in the kind); the time is slept inside the model's turn
  (fair_mutex) on a high-resolution waitable timer where Windows has one (Sleep is 15.6 ms coarse), so a fake member's
  sessions queue as a real member's do; a fake member keeps 2,048 positions a place (a real member's context), runs no own
  test, no give-way watch and no offer watch (no card, no model; its places fixed), writes its card when MT_BLOCK_CARD_OUT says
  so, and member_zero zeroes and audits its states (`ZERO session N (...): K cells zeroed; audit 0 nonzero bytes (a fake
  member's states)`). MT_BLOCK_TEST_FAKE_OK is read only in a build with the fake: a release head refuses every fake member.
  NEW test switch of the fake MT_BLOCK_CHEAT=skip:N (the session's message N, counted from 0, computed from zero rows: its
  chain differs from there on). **In a chained session too (round 332, mt-block v2.131; decision 156):** the ring's compute
  reads skip:N as the star's STEP does (the same count of the session's messages); the rows it computes from are zeros, its
  input log keeps the rows it received (a feed from it is honest), its REPORT and its copies are of what it computed. Before
  v2.131 a chained fake ignored skip (TR2, round 329: no outvote, no REWIND; CH33's lead the same, never run).
  The start's END line now names the layers (`END: no member could be joined at the start for layers X-Y`). The selftest's line: "fake member: FK-I1 ok, shapes seen, rollback ok" (three messages twice the same; ten rows
  as one message and as ten differ from row 0; a message computed again after a rollback gives its first rows), or "fake:
  absent" in a build without it.

## 16. The head of several blocks, in the star (04.3; specified and built 18 Nov)
The star of section 2: every hop via head, the base the ring builds on (04.4) and its fallback. block-layer-spec's rules
hold per block (I1-I24); this section says what the chain adds.
- **The command.** `head <model> <split> <n_gen> <out.txt> <members> [faults]`: `<members>` takes groups separated by
  `/`, one a block (`30001,30002/30011,30012`); NEW `MT_BLOCK_CUTS=s2,...,sN` gives the other blocks' first layers
  (block b is [s_b, s_b+1), the last ends at the model's last ordinary layer L). One group and no cuts: one block, as
  before. A member: `member <model> <split> <port> [<end>]` serves [split, end) (end absent: to L); its HELLO_OK's
  "last", its identity (block_identity(path, split, end - 1)), its card's field 6 and its "MEMBER ready: layers" line say
  end - 1. LLAMA_MT_PART takes `4:split:end` for a member's context from its creation.
- **The fork (src\mt-patch\patch_mt_r04-3-range.py):** NEW `llama_mt_set_part_range(ctx, lo, hi)`: every later decode
  builds layers [lo, hi) from the batch's hidden states (hi = n_layer is half 4, as llama_mt_set_part(ctx, 4, lo)); a
  middle part outputs every row after layer hi - 1 (no out_ids, no crop, no output norm, no wire cast at its end). NEW
  `llama_mt_part_for_next_context(half, lo, hi)`: the next context made on the calling thread is that part from its
  creation (half 1 [0, hi), 3 the heads, 4 [lo, hi), 0 the whole model), in place of LLAMA_MT_PART, then cleared (the
  review's M9: 04.7's head makes front, tail and heads in one process). The graph's parameters gain mt_end (0 = n_layer):
  every existing caller builds the same nodes as before. Only the Qwen3.5/3.6 MoE graph knows parts (r139's limit).
- **The head.** One Engine a block (its members, log, votes, deadlines from its own answers, policy, candidates, its
  reading of the cards of its block, its spare rule, its promotions, its releases); shared by the blocks (NEW
  HeadShared): one lock and its wake-up, the events file, the trust file and the evidence (I22: one memory of members a
  head), the network's penalties (integrity-spec 6b) and the I24 secret. A step: the front's rows to block 1 (its policy
  and its STEP when the step is sent, as before); when block b's answer is in, b's used answer, cut into the step's
  messages (the same pos0 and n), is block b+1's input (its policy, then its STEP, then its wait: I8's pick, EMERGENCY,
  a replacement joined in the step); the last block's rows go to the heads. MT_BLOCK_JOIN takes `b<k>:port@step`.
- **Ids and PING.** With N > 1 every STEP's id is the message's index in the head's log + 1, the same at every block
  (section 1); the head sends PING to every member of every block every 30 s from each block's I/O thread (m3).
- **The checks (C2, section 5's C7).** Each block draws on its own whether it is checked (I21's chance, the one crng:
  block 1's draw first, then blocks 2..N in order) and writes `CHECK b<k> step <s>: this block is checked | not
  checked (...)`; its checker is a hold member as I21 says; nothing a member receives says it. I22's forced checks stay
  per member.
- **An outvote at any block** is the whole chain's redo (block-layer-spec 7 item 5): every block's members join again
  and the head replays its record (the star's head holds every row); the outvoted member is its own block's. 04.4's
  REWIND replaces it.
- **Refused at the start with N > 1,** each with one line: MT_BLOCK_WRITER (decision 105), MT_BLOCK_PIPE >= 2 (plan
  07's), MT_BLOCK_LOCAL (04.10), MT_BLOCK_EXAM (the exams of a chain are drawn per block: plan 06) and MT_BLOCK_TIER
  (a chain's budget is 04.6's). MT_BLOCK_CMP: every block waits for all its members; the CMP lines compare the last
  block's members (their rows are what the heads read).
- **Failure cases:** a block with no member at the start (`END: no member could be joined at the start for layers
  X-Y`, its own layers); no member left for block b mid-answer (`b<k> END: no member for layers X-Y`, the answer stops);
  a member of another block given in a group (WRONG_MODEL at its HELLO: never used, I17); one device in two blocks (two
  processes, one key): allowed; cuts not rising, outside (split, L], or not one a group: refused at the start; the
  file's layer count not the model's: refused.
- **Invariants:** I1-I24 per block; CH-I1 and CH-I2 in the star (the head forwards exactly the used answer).
- **The events file.** Block 1's lines and the chain's own lines (STEPTIME, GAP, END of the answer, RETRACT, REDO, CMP)
  as before; the lines of blocks 2..N begin `b<k> `. A line `HEAD chain: N blocks in the star, layers ...` after the
  head's first lines.
- **As built (18 Nov 13:51; mt-block v2.60 (plan 04.3), llama.cpp-mt-r278b\mt-block-r04-3.exe built with
  /DMT_BLOCK_WITH_FAKE by experiments\r04-3-build.ps1, its llama.dll the new build with patch_mt_r04-3-range.py, round
  06.11's kept as llama.dll.before-r04-3; tools\mt-block\patches\r04-3-chain-star.py, r04-3-suite.py (CH1-CH8b);
  selftest ok, its line "chain: 3 blocks parsed ok; bad cuts refused ok; CH8b's seed 8"):** the choices the plan left
  open, named. (1) The blocks share one lock (HeadShared's mu and cv, the Engine's bound to them): the plan's trap "never
  two Engines' locks at once" cannot happen. (2) Block 1's lines carry no prefix (the plan: every line `b<k> `): every
  reader of a one-block log (the suite's parse(), the night batches) reads a chain's step lines unchanged; the suite's
  NEW cparse() reads the prefixes. (3) MT_BLOCK_EXAM and MT_BLOCK_TIER refused in a chain (not in the plan's list). (4)
  The head keeps every member layer of a chain on the CPU by a pattern from split to L (one block keeps round 145's
  pattern for split 25, as before). (5) MT_BLOCK_PROBE's addresses go to every block (a holder of another block is
  refused at its probe); a candidates line may end ` b=<first layer>` (that block's only). (6) Block 1's wait keeps its
  code (the writer, the pipeline and the local fallback, which a chain refuses); the later blocks' is NEW block_wait,
  the same rules without them. (7) MTP auto (07.11) sums every block's lead's table. (8) MTBJ1 journals and their resume
  work through every block (the words replay; a resume with other cuts is not caught until 04.5's MTBJ2). (9) The
  evidence file has no block field: CH6 checks the outvoted member's key in it. (10) CH6's lead cheats by the fake's
  `skip:20` (`noise:` has no "from step"). The new llama.dll is loaded by every older mt-block of the folder too (it adds
  two names and an inert field): mt-block-r07-8.exe's selftest passed under it.

## Before 04.4's code (plan 04's review: C1, C2 and M1)
Chain-spec 4 (the FWD trailer, RECV, HAVE, CHAIN's "role",
"lead" and "warm"), 5 (the checks on RECVs, the blame table, C7's draw per block), 7a and 7b are written in this
round, and 04.3 draws per block in the star already; 04.4 writes no row-link code before chain-spec holds them (its
"Depends on" says so).

## 17. The ring, exactly (04.4; specified 18 Nov 2026 before its code)
*Sections 4, 5, 7 (warm), 7a, 7b, 7c and 7d say what the ring does; this section fixes every byte, state, timer, failure
and invariant the code needs, and the order the code is built in. Where it refines an earlier section it says so.*

### 17.1 The code's steps (each its own mt-block version, each building with its selftest ok)
1. **The wire** (v2.63): the types 11-25, every binary message packed and read back with its size checks, the FWD
   trailer, the LINK1 transcript and the row link's tag keys, the dial limiter, the bounded logs. Pure code: no message
   is sent by anyone yet.
2. **The state machines, sans-IO** (v2.64): `RingRx` (a receiver's 7a rules: epochs, lead, held rows, gaps, doubles),
   `ring_start` (7b's start and gaps), `RingJudge` (the head's C1-C2 and section 5's blame table on RECVs and REPORTs).
   Each driven by the selftest through every case of 17.7.
3. **The member's I/O** (owed): member_v2's event queue (one worker; a reader thread per bound connection), CHAIN,
   CHAIN_OK, the row links (HELLO "rows", LINK_SIG, STEP with the trailer, HAVE, PING), RECV and REPORT, TAKE, REWIND,
   AUDIT, the logs; the test switches of plan 04.4.
4. **The head's I/O** (owed): `struct Chain`, chain_start, hop_up, RECV/REPORT/HAVE/LINK_DOWN/AUDIT_ROWS in on_msg,
   chain_judge, chain_take, chain_rewind, hop_fits, the step's wait on the last block only (CH-I8); MT_BLOCK_RING=0.
5. **The suite** (owed): CH9-CH20, CH26-CH39, CH43-CH45 and SK1 (plan 04.4's list), written once 3 and 4 are built.

### 17.2 Bytes (integers little-endian; MTB2's 24-byte header first; the 285b tag last on a tagged session)
- **Types:** 11 CHAIN, 12 CHAIN_OK, 13 REPORT, 14 TAKE, 15 FEED, 16 DIGESTS, 17 AUDIT, 18 AUDIT_ROWS, 19 LINK_DOWN, 20
  LINK_SIG, 21 FEED_BAD, 22 RECV, 23 HAVE, 24 REWIND, 25 CARD (section 4's table). A type a side does not expect in its
  state is ERROR(BAD_MESSAGE) "unknown type" and the connection's end, as today.
- **Sizes, checked before the payload is read** (a header whose `bytes` breaks its rule: the connection ends, nothing is
  read): JSON types 11, 12, 14, 15, 17, 19, 20, 21, 24: 1 <= bytes <= CTL_MAX (4,096); REPORT bytes = 120, n >= 1;
  RECV bytes = 84, n >= 1; HAVE bytes = 20; DIGESTS bytes = 28 x n, 1 <= n <= 512; CARD 70 <= bytes <= 1,200;
  AUDIT_ROWS bytes = n x width x 4 + 8 (comp_ms f32 and queue u32 first, as ANSWER), 1 <= n <= 512; a rows message
  (STEP or ANSWER) of a CHAINED sender: bytes = 8 (ANSWER only) + n x width x 4 + 68.
- **RECV (84):** u32 epoch (the trailer's) | h_in (16) | sig_in (64; zero bytes when the sender was the head itself).
  Header: id = msg_id, pos0 and n the message's.
- **REPORT (120):** u32 epoch (its config epoch) | u32 flags (bit 0 forwarded, 1 held in its output log, 2 fed, 3
  recomputed by REWIND) | h_out (16) | sig_out (64) | f32 comp_ms | u32 queue | f32 next_rtt_ms | u32 0 | u64
  link_out_bytes | u64 link_in_bytes. Header as RECV's.
- **HAVE (20):** u32 epoch (the receiver's E) | h (16) of the last message it holds whole (zero bytes with id 0). Header:
  id = that msg_id (0: none), pos0 and n its own.
- **DIGESTS:** n entries of 28: u32 msg_id | i32 pos0 | u32 n | h (16).
- **The FWD trailer (68)**, after the rows, before the tag: u32 epoch | sig (64). The signed text is fixed-size (65
  bytes): `"MTB2-FWD1"` (9) | ch (16) | u32 epoch | u32 msg_id | i32 pos0 | u32 n | h (16); h = the first 16 bytes of
  SHA-256 over the rows' bytes as sent (the head's vote hash). Signed by the sender's device key (Ed25519, I23).
- **The row link's greeting (refines section 4).** The sender (b's lead or warm member) dials and sends HELLO (type 1,
  JSON): `{"intent": "rows", "idv": 2, "ch": 32 hex, "eph": 64 hex, "key": its key 64 hex, "pv": its protocol version}`.
  The receiver answers HELLO_OK: `{"key": 64 hex, "eph": 64 hex, "sig": 128 hex}`; the sender answers LINK_SIG (type 20):
  `{"key": 64 hex, "sig": 128 hex}`. The text each signs: `"MTB2-LINK1"` then, each with its u32 length before it,
  eph_s, eph_r, key_r, key_s, ch, and last **its role, "r" or "s"**. *Decided 18 Nov (delegated): the role closes the
  text, so one side's signature never stands for the other's even when both ends are one device (one key in two blocks:
  section 16 allows it), a reflection the plain shared text would allow.* The tag keys: sh = X25519(own eph secret,
  their eph); k_sr = BLAKE2b-256 keyed by sh over `"MTB2-TAG1 s>r"` | eph_s | eph_r | key_r | key_s | ch; k_rs the same
  with `"MTB2-TAG1 r>s"`; counters from 0 each way (285b). A small-order X25519 point: no secret, the link refused.
- **JSON fields** (each checked: a field of the wrong type or out of range refuses the message: ERROR(BAD_MESSAGE)):
  CHAIN: ch (32 hex), epoch (1..2^32-1), block (1..N), role ("lead" | "hold"), lead (64 hex | "head"), warm (64 hex |
  ""), next (0-4 of {key 64 hex | "head", port 1..65535, route "127.0.0.1:P" or ""}), via (0-4 keys), gap ([first, upto)
  or absent), from (msg_id). CHAIN_OK: epoch, links [{key, side "out"|"in", up 0|1, rtt_ms >= 0}] (at most 8). TAKE:
  epoch, from, same 0|1. FEED: to, port, route, log "in"|"out", first, upto, epoch. AUDIT: msg, log "out"|"in".
  LINK_DOWN: key, why (one of section 4's eleven words), msg (optional), hdr (optional, at most 2 x (24 + 68) hex).
  FEED_BAD: from, msg. REWIND: epoch, upto.

### 17.3 States
- **A member's session:** JOINED -> CHAINED(E, role, L, E_L, warm, next) on its first CHAIN; each later CHAIN with
  epoch > E moves it (equal or older: ignored, logged `CHAIN epoch e ignored: not above E`). RESET and REWIND at epoch R:
  E = max(E, R), E_L = R. Gone: the session's end, as today (its logs wiped: member_zero).
- **A row link, the sender's side (RowOut):** DIALING (route: 3 s; a dial by card: 20 s) -> GREETED (HELLO_OK's
  signature checked against the key its CHAIN named) -> UP (LINK_SIG sent) -> DOWN (closed; LINK_DOWN to the head with
  the why). Its queue: 32 MB; its writer: I14's deadline a message, max(10 s, bytes / 64 KB/s).
- **A row link, the receiver's side (RowIn):** GREETING (HELLO checked: intent, ch = its CHAIN's, key its CHAIN's "lead"
  or "warm") -> WAIT_SIG (HELLO_OK sent; LINK_SIG within 5 s) -> UP -> DOWN. Rows on it go through RingRx (17.4).
- **The head, a chain:** FORMING (MT_BLOCK_RING_WAIT only, 5 s at most) -> RUNNING(e) -> REPAIRING(b, e) on a TAKE or a
  dispute's third -> RUNNING(e+1); PAUSED (04.10). A hop b->b+1 is VIA_HEAD or DIRECT; it goes DIRECT between two steps
  only after b's lead's CHAIN_OK says the link to b+1's lead UP and hop_fits(b); it goes back to VIA_HEAD at once on a
  LINK_DOWN of that link or a hop deadline (17.6).

### 17.4 RingRx: a receiver's rules for a rows message (7a, made exact)
Inputs: the message's epoch x (its trailer), its sender's key s, msg_id i, h. State: E, L, E_L, warm W, the former leads
F (keys that were L before), `have` (msg_id -> h of every message held whole), `next` (the lowest msg_id not held), the
CHAIN's gap [g0, g1), the held queue. In this order:
1. x > E: **HOLD** (at most 1 s and 32 MB in all; past either: **CLOSE** "rows before their CHAIN").
2. s is not L: s = W: **NOT_LEAD** (LINK_DOWN "not the lead" with the header and trailer; nothing computed); s in F:
   **DROP** (a former lead's late rows; the link kept); else **CLOSE** "wrong key".
3. x < E_L: **DROP** "old epoch" (the link kept).
4. i in `have`: the same h: **DROP** (sent again: harmless); another h: **CONFLICT** (dropped, said; the version held
   stands: 7b).
5. i > next: i - 1 inside [g0, g1) (the head feeds the missing ones): **HOLD** (1 s), else **CLOSE** "gap".
6. Else **COMPUTE** (in msg_id order; then `have`[i] = h, next = i + 1, held messages that became next are released).
A CHAIN applied releases every held message whose epoch is now <= E, each through the rules again. A message is never
computed twice, and never out of msg_id order (CH-I1, CH-I3).

### 17.5 Where a new lead starts (7b, made exact): `ring_start`
Inputs: TAKE's from (f), each UP receiver r's HAVE h_r (0: none), "same". start = max(f, max_r(h_r + 1)), at least 1.
Each r with h_r + 1 < start lacks [h_r + 1, start): with same = 1 the new lead writes them first from its output log
(the same bytes: I2); with same = 0 they are r's gap (the head fills them: AUDIT "in" at a receiver holding them, then
fed STEPs). The new lead writes nothing before every UP receiver's HAVE (max(250 ms, 3 x that link's trip)); a link
without it is closed (LINK_DOWN "no HAVE"; that receiver via head). Nothing is rolled back; no block after b+1 sees a
message twice.

### 17.6 The head's judgement (section 5, made exact): `RingJudge`
Per (block b, msg_id i), the head keeps each RECV (receiver, epoch, h_in, sig_in) of b+1's members and each REPORT
(member, epoch, h_out, sig_out) of b's members; the epoch of the last RESET or REWIND that reached i (a statement of an
epoch below it is old: never judged). When b's lead's REPORT and every UP receiver's RECV of i are in (or the hop
deadline passed), in this order:
- **C1:** every RECV's h_in the same. **C2:** that h_in = the lead's h_out. When both hold: nothing is verified (the good
  path costs the head no signature check), the digest log gets (i, pos0, n, h).
- Else the signatures are checked where the hashes disagree: (a) a RECV whose sig_in is not a valid FWD1 signature of
  the lead its CHAIN named over its h_in: **the receiver lied**: dropped, excluded for the conversation, no penalty
  (CH15); (b) two valid FWD1 signatures of the lead's key over two h for one (ch, i) at epochs with no RESET or REWIND
  reaching i between them (two RECVs, or a RECV and the lead's REPORT, whose sig_out is the lead's signature over its
  h_out): **the lead sent two versions**: dropped, I22's penalty at level 2 (decision 107 (3)); the two statements kept as
  the evidence (hashes and signatures only: anyone can check them); the version that stands is b's same-kind majority's,
  else the one b+1's lead holds; a hold member of b+1 that computed the other: released, no fault; b+1's lead that did:
  REWIND to i (CH14, CH27); (c) a LINK_DOWN "not the lead" whose header and trailer carry a valid FWD1 signature of the
  CHAIN's warm key for an epoch in which the head sent it no TAKE: **the warm member wrote first**: dropped, I22's
  penalty (CH28); (d) a receiver's "bad rows" or "not numbers": nobody blamed until AUDIT at the lead (section 5).
- **C3** (I15's vote over h_out of b's members of the lead's kind, one vote a network, the adjacency discount: a match
  from a network holding a place in b-1 or b+1 counts neither as confirmed nor toward clean checks); C4-C7 as section 5.
- **Deadlines:** the lead's REPORT of i within max(3 x its median compute, 250 ms) from its RECV of i (I4; else lost:
  warm TAKE); b+1's RECVs of i within the hop deadline, max(3 x the hop's median, 250 ms) from b's lead's REPORT of i
  (else the hop VIA_HEAD, no fault: CH-I19); the head's step waits only for the last block's lead's rows (CH-I8).
- **As built, fixed (round 340, phase 3; decision 180 (17), (20); mt-block v2.134):** (17) "every UP receiver's RECV" on a
  direct hop counts each FOLLOWING member of b+1 whose link from b's lead is UP (NEW pure `ring_owes_recv`), not only those
  the head's own log has sent message i: on a direct hop i enters b+1's log after b's answer is used, so v2.68-v2.133 judged
  the lead's REPORT alone at that moment (C1 and C2 "agreed" with no RECV), marked i done and dropped its REPORT: no lie of
  a lead or a receiver on a direct hop was ever caught (round 338d's CH13, CH14, CH15, CH26, CH27, CH29: 258 checks, 0
  faults), and the hop deadline's and a LINK_DOWN's AUDIT found no REPORT to check the rows against (CH17, CH38: "no feed
  came", the chain replay). (20) (c)'s epochs "in which the head sent it no TAKE" are read as the epochs in which it did not
  lead b: the head's CHAINs that name it b's lead count as its TAKEs (a former lead's rows in flight, signed for its own
  epoch, are no warm member's: CH32, after the slow rule's TAKE).

### 17.7 Failure cases (section 13's, with what each step of 17.1 checks)
| case | seen | done | checked in |
|---|---|---|---|
| a JSON field missing, of a wrong type or out of range | the parse | ERROR(BAD_MESSAGE); the session goes on | step 3 (the parse comes with the I/O) |
| a binary message of a wrong size | the header | the connection ends, nothing read | step 1 |
| a trailer whose signature is not its sender's | fwd_check | not computed; LINK_DOWN "bad rows" | step 1 |
| a greeting signature by the other role, or over another ch or key | link_check | the link refused ("wrong key") | step 1 |
| a ninth new key dialled for one head within a minute | the limiter | LINK_DOWN "dial limit"; that hop via head | step 1 |
| a log past its bound | RowLog | ERROR(NO_ROOM) "its logs' bound": released, no fault | step 1 |
| rows before their CHAIN, a gap, a double, a conflict, old epochs, a former lead, the warm key | RingRx | 17.4 | step 2 |
| a receiver behind the new lead's start; TAKE with a link not UP | ring_start; the HAVE wait | 17.5 | step 2 |
| a lead's two versions; a receiver's lie; a warm member first; RECVs agree and the lead's REPORT differs | RingJudge | 17.6 | step 2 |
| an old statement after a REWIND | RingJudge's epoch floor | never judged | step 2 |
| every other row of section 13 (deaths, freezes, a cut hop, slow lines, AUDITs, feeds) | the I/O | section 13 | steps 3-5 (CH9-CH45) |

### 17.8 Invariants (section 14's, and these)
- **CH-I25** a member computes a message only after its tag, its hash, its sender's FWD1 signature by the key its CHAIN
  names as lead, and round 160's check passed (17.4's rule 6 is reached only through rules 1-5).
- **CH-I26** a row link carries rows only after both greeting signatures checked, each over the text ending in its own
  role; a link's tag keys are its own (never a session's of the head).
- **CH-I27** the head checks a signature only where two hashes of one message disagree; every penalty rests on two
  signatures of the penalized key (CH-I22), never on a RECV whose own signature fails.
- **CH-I28** a message held for an epoch is held at most 1 s and the held queue at most 32 MB.

### 17.9 Tests
Step 1's and 2's selftest lines (`ring (plan 04.4, step 1)`: the LINK1 transcript signed and checked for both roles, a
reflected or changed one refused; FWD1 signed and checked, a changed byte refused; Ed25519 sign and verify times; every
binary message packed and read back, every wrong size refused; the dial limiter's ninth refused and its minute's end;
RowLog's bound; `ring (plan 04.4, step 2)`: RingRx through 17.4's every branch, ring_start's start and gaps, RingJudge's
four blame rows and the good path with no signature checked). Steps 3-5: plan 04.4's CH9-CH45 and SK1, as the plan
writes them.

### 17.9a Step 3, the member's I/O: the details the code fixes (specified 18 Nov 2026 before its code)
- **Chained mode.** A session runs exactly as the star's until its first CHAIN. From that CHAIN on it is chained: a NEW
  reader thread reads the head's messages (each header's size by 17.2's rule, then its tag) into the session's event
  queue; member_v2's thread becomes the worker that pops it; every row link's reader posts into the same queue. The queue
  is bounded (32 MB of rows); past it the connection that would overflow it is closed (a row link: LINK_DOWN "bound"; the
  head's: the session ends).
- **Every rows message of a chained session carries the 68-byte trailer**, the head's STEPs too: the head's own rows
  (block 1's input, or a gap it feeds) with 64 zero bytes as the signature (sender "head"), a forwarded lead's ANSWER
  with the lead's trailer unchanged (sender: the key its signature verifies with: the session's lead, warm key or a
  former lead, else the message is not computed: ERROR(BAD_MESSAGE) "a forwarded trailer not signed by a lead it knows").
  The reader checks, in this order, the tag, the size, the hash, the signature, round 160's check (a failure on a row
  link: LINK_DOWN "bad rows" or "not numbers", the link closed); then it sends RECV (84 bytes) to the head under the
  session's send lock, then queues the message (M5: the RECV leaves before the model).
- **CHAIN gains "send"** (refines 17.2): `"head"` (the lead answers the head: ANSWER with the trailer, 8 + rows + 68
  bytes; its links to "next" are dialled and kept with PING but carry no rows: the hop via head) or `"links"` (the lead
  writes STEP with the trailer on its links, the next lead's first: the hop direct). A hold member's "send" is ignored
  (it forwards nothing). A chain starts with every block's "lead" `"head"` and every lead's "send" `"head"` (section 2);
  hop_up (step 4) moves a hop by a CHAIN of the next epoch to b's lead ("send" "links") and to b+1's members ("lead" b's
  lead's key).
- **Every member of a chained session sends a REPORT** for every message it computed (its config epoch, flags, h_out,
  sig_out = its FWD1 signature over h_out, comp_ms, queue, its links' bytes since the last REPORT). Only a lead whose
  "send" is "head" sends ANSWER. Votes signed by 06.9b's statement (decision 112) are off in a chained session: REPORT's
  sig_out is the signed vote (exams are refused in a chain: section 16).
- **The idle limits** (7d's trap): the head's idle limit counts the head's messages (its PING every 30 s); the STEP
  limit (A1) is renewed by any rows message, from the head or a link.
- **Row links in the lab:** the route is CHAIN's "route", else NEW `MT_BLOCK_ROUTES` (a file, `KEY64 127.0.0.1:PORT` a
  line), else none (CHAIN_OK "up" 0: the hop stays via head). The CARD and the node's `dial` (02.15) are not built in this
  step (named). A sender dials at most 8 new keys a minute for one head (DialLimit: LINK_DOWN "dial limit"). A receiver
  takes a link (HELLO "rows") only for a ch it holds a chained session of, only from its CHAIN's "lead" or "warm" key.
- **Logs.** Each chained session keeps an input and an output RowLog in one arena each, reserved at its first CHAIN for
  ctx x (1 + g) x width x 4 bytes (g = 2: the spec's sizing; NEW test switch MT_BLOCK_TEST_LOG_BOUND_MB lowers it) and
  locked in RAM as the session's vectors are (privacy-spec 5.4; refused: said, it serves); zeroed and unlocked at the
  session's end. A message past the bound: ERROR(NO_ROOM) "its logs' bound" and the session's end.
- **HAVE:** when a CHAIN names a new lead for this receiver, it sends HAVE on its link from that lead (at once if the link
  is UP, else right after that link's greeting) and a copy to the head. **TAKE** at the new lead: it waits for the HAVE of
  every UP link (max(250 ms, 3 x the link's trip)); a link without one is closed (LINK_DOWN "no HAVE"); start =
  ring_start; with "same" 1 each receiver's gap is written first from the output log; then every message from start on.
- **REWIND:** the session's state cleared (member_zero, as RESET), the input log's messages below upto computed again in
  their shapes (their outputs replace the output log's), both logs cut at upto, RingRx.rewind, the config epoch = the
  REWIND's, REPORT (flag 8) of upto - 1. **AUDIT:** AUDIT_ROWS from the output (or input) log; a message not held: ERROR
  (BAD_MESSAGE) "not held".
- **Not built in this step (named; 04.5 and 02.15):** FEED, DIGESTS, FEED_BAD and CARD are answered ERROR(BAD_MESSAGE)
  "not built (04.5)" or "not built (02.15)"; a member's own node is never asked to dial.
- **Test switches (named):** MT_BLOCK_CHEAT `lieout:N`, `twoface:N`, `lie_in:N`, `pushfirst:N`, `die_after_report:N`,
  `die_after_first_receiver:N`, `lazy`, `nan:N`, `badaudit:K`, `noaudit` (plan 04.4's meanings; N a msg_id);
  MT_BLOCK_TEST_STALE_SEND=1 (after a freeze its old rows are sent again) and =2 (after the session's end it dials its old
  receivers once more with the old ch), MT_BLOCK_TEST_DIAL_DELAY_S, MT_BLOCK_TEST_DUMP_ROWS, MT_BLOCK_TEST_LOG_BOUND_MB,
  MT_BLOCK_TEST_LOG_CHAIN.

- **A chained session and its place's cut flag (round 463; open item G.29 (j)'s "ring_session does not check the place's cut flag";
  named, not built):** the star's session looks at its place's cut flag in its 250 ms slices (round 340: I17's takeover and A8's
  preemption end the old place within about 0.3 s, since a shutdown of a socket wakes no wait on Windows); ring_session's 50 ms loop
  does not, so a chained session whose place was taken back ends only when its reader sees its connection end. The ring is a lab switch
  (MT_BLOCK_RING, the profile's T: the release runs the star), so no release session meets it. Owed with the ring if it is ever chosen
  for the release: the same check in ring_session's loop (`if (S.cut[seq]) { why = "its place was taken back ...": end }`) and its case
  (X17r: a raw head joins, sends a CHAIN, joins again with the same instance: the chained session ends within 0.3 s, one place used).

### 17.9b Step 4, the head's I/O: the details its code must fix (specified 18 Nov 2026 before its code)
Each point is a choice the sections above leave open. **Built in step 4 (v2.66): the chained star (A)**: every hop via
head, the whole protocol on it (CHAIN to every member, the trailers, RECV, REPORT, CHAIN_OK, LINK_DOWN, HAVE, RingJudge's
C1-C2 and blame, a lead's change); its links are formed but carry no rows. **Owed to a step 4b (B)**: the hops made direct
(hop_up, the step on direct hops, chain_take), REWIND, AUDIT and the rest of the last point.
- **(A) "lead" and "lead_since"** (refines 17.2 and 17.9a): block 1's "lead" is "head"; block b's is b-1's lead's key
  whether the hop is via head or direct (on a hop via head the head forwards the lead's own trailer, so the receiver
  checks the lead's signature either way: section 4). NEW CHAIN field `"lead_since"`: the epoch from which that lead's
  rows are taken (its trailer's epoch on the first message it led); a receiver that newly applies a lead sets E_L to it
  (a member that joins late gets the chain's E_L, not its own first epoch). "head" has lead_since 1.
- **(A) A lead's change in the star:** when the answer the head uses for block b comes from another member than the
  CHAIN's lead (the star's failover, a promotion, EMERGENCY), the head sends CHAIN e+1 to every member naming it (its
  lead_since its answer's trailer epoch) before it forwards that answer's rows: `RING b%d: member %d leads (epoch %u)`.
- **The switch.** NEW MT_BLOCK_RING=1 (a lab switch, named) turns the ring on for a chain of N > 1; **decided (delegated):
  until CH9-CH45 pass, the default stays the star (MT_BLOCK_RING=0)** and the default flips in the round that passes them
  (plan 04.4 says the ring is the default and RING=0 the star: a named departure, so that a head of v2.66 without the switch
  runs exactly as v2.64's). MT_BLOCK_RING_WAIT=1 (section 2) needs MT_BLOCK_RING=1.
- **(A) chain_start** (in block 1's policy of step 0, after the start's joins): ch = 16 bytes from the system's random
  source; epoch 1; one CHAIN to every joined member of every block (role "lead" for the block's lead, its first FOLLOWING
  member in I8's order, else "hold"; "lead" as above; "warm": b-1's first follower after its lead; "send" "head"; a
  lead's "next": b+1's lead's key and route (its address "host:port" in the lab); the first follower's "next": the same
  key (its warm link); the last block's: none). The head's HELLO asks no signed votes ("vs") while the ring is on (REPORT's
  sig_out is the signed vote). (B) With MT_BLOCK_RING_WAIT=1 the head waits for every CHAIN_OK (FORMING, 5 s at most),
  then moves every hop whose link is UP direct before step 0; in step 4 MT_BLOCK_RING_WAIT is said not built and ignored.
  *(Round 466: built since step 4b, 17.9c's FORMING, whose case is CH19; step 4's line "MT_BLOCK_RING_WAIT is not built yet
  (chain-spec 17.9b (B)): ignored", said at the chained star's start before the FORMING it then did, is removed.)*
- **(A) A member that joins later** (a follower, a spare, a replacement) gets the chain's current CHAIN right after its
  HELLO_OK, before its first STEP; (B) a block whose hop in is direct takes **no new member** (its input never reaches the
  head; feeding a joiner is 04.5's): its policy waits, and EMERGENCY there moves the hop back via head first.
- **(A) The member's side, changed with step 4:** with "send" "head" every member of the block answers the head (a hold
  member too: the star's follower, so the star's failover and votes work unchanged on a hop via head); with "links" only
  the lead writes, on its links, and hold members REPORT only.
  *As built, fixed (round 342; decision 191 (4)):* a member named its block's lead by a later CHAIN while its hop out is via
  head (the lead's change above: the star's failover, EMERGENCY, a promotion, 22.4 (a)'s move, the lead after a REWIND; no
  TAKE comes: TAKE is chain_take's, a direct hop's) answers the head from that CHAIN's "from" on, as every member of a hop
  via head does; when hop_up later moves the hop direct it writes on its links from there, as the chain's first lead does.
  Only a member named lead by a CHAIN with "send" "links" writes nothing before its TAKE (7b). NEW pure `ring_fwd_from`.
  v2.66-v2.134b held every lead named after its first CHAIN to a TAKE: silent via head, and silent on its links after
  hop_up (the hop deadline fed its receivers, the head dropped it: "gave no answer within"). The chain replay masked it
  until round 340; then it ended FM's b1 and b2 cold cells (END, no member) and dropped CH16's and CH32's honest members.
  **CH-I93:** a chained member named its block's lead answers or writes every message it computes from its start (via head
  from its CHAIN's "from"; direct from its TAKE's start, or after hop_up from where the hop via head left off): no lead is
  ever silent. The selftest's "(round 342)" line.
- **(A) The trailer at the head:** every STEP to a chained member carries 68 bytes: for the head's own rows (block 1's input)
  the chain's epoch when the message was logged and 64 zero bytes; for a hop via head, the trailer of the ANSWER whose rows it
  forwards (kept with that answer: LogMsg gains `tr`). An ANSWER of a chained member is 8 + rows + 68 bytes: on_answer
  checks its trailer's FWD1 signature by the member's key over the rows' hash before anything else (a failure: dropped,
  "its trailer is not its signature"), and keeps it.
- **(A; B the parts on direct hops) RECV, REPORT, HAVE, CHAIN_OK, LINK_DOWN in on_msg:** a RECV of message i from member m sets m's deadline of i from
  now (I4 counted from its RECV) and goes to its hop's RingJudge; a REPORT goes to RingJudge and, for a member that sends
  no ANSWER (a hold member on a direct hop out), clears its owed message as an answer does and records Vote{kind,
  h_out} (C3; the lead's REPORT is the block's used answer there); CHAIN_OK records each link's state and trip; LINK_DOWN
  on a direct hop moves it back via head at once (the next STEP of b+1 comes from the head again) and names it
  (`HOP b->b+1 via head (LINK_DOWN why)`); a HAVE copy is logged.
- **(A) RingJudge a hop** (b -> b+1, its ch, every RESET/REWIND's floor; each message judged against the lead whose rows
  went on, kept with the message): judged at b's lead's REPORT plus the RECV of every chained member of b+1 that was sent
  it, else at the answer's end (late). Its verdicts: RECEIVER_LIED:
  that receiver gone(2) ("its RECV's signature is not its lead's"); TWO_VERSIONS: the lead penalized (I22, level 2, its two
  statements as the evidence line `{"two": {...}}`) and gone(2); REPORT_UNSIGNED: gone(1). `CHAIN CHECKS n` at the
  answer's end: the messages judged by C1-C2.
- **(B) hop_up(b) between two steps:** b's lead's CHAIN_OK says the link to b+1's lead UP, and hop_fits(b) (17's feasibility
  line: steps a second x r x width x 32 x receivers <= 0.7 x the lead's uplink; the uplink is unknown here (1,000 kbit/s)
  or MT_BLOCK_TEST_UPLINK_KBIT=b:kbit; its measure from RECV and REPORT times is 04.6's input, named): CHAIN e+1 to every
  member (b's: "send" "links"; b+1's: "lead" b's lead's key; hold members b+1 the uplink cannot carry: "lead" "head",
  fed by the head: "via"); `HOP b->b+1 direct at step k`.
- **(B) The step on direct hops:** per block, the head sends STEP only on a hop in via head; on a direct hop in it records
  the owed messages without sending (owe_only: the deadline starts at the member's RECV); it waits for a block's ANSWER
  only when its hop out is via head (the last block always: CH-I8); the used rows of a block on a direct hop out are not
  known to the head (its used answer is the lead's REPORT).
- **(B) chain_take(b):** a lead lost (gone) on a direct hop out, mid-step or between steps: b's first follower that owes
  nothing older (I8's pick) is named lead by CHAIN e+1 (b's members, and b+1's "lead" the new key) and TAKE (e+1, from =
  1 + the highest msg_id any member of b+1 has a RECV for, same = 1 when its kind is the lost lead's); `TAKE b%d start %u
  epoch %u` when its first REPORT after the TAKE comes. No follower: the hop goes via head and the block's EMERGENCY as
  today.
- **Not in step 4 (named; their CH cases are written in step 5 and owed):** REWIND at the head (an outvote at any block
  stays the star's whole-chain redo: CH33, CH34 wait for it), AUDIT and C4's draw, the dispute's third (XDISPUTE: CH16,
  CH43, CH43b), the AUDIT of a "not numbers" (CH38: the hop goes via head and the head checks the rows itself, as the
  star), the uplink's measure, CARD and `dial` (02.15).

### 17.9c Step 4b, its first piece: the direct hops (specified 18 Nov 2026 before its code)
17.9b's (B) points, made exact where they were open; built in v2.68. Its later pieces (4b's g and h) are the last list.
- **The uplink and hop_fits (decided, delegated):** a hop's feasibility line (17's: steps a second x r x width x 32 x
  receivers <= 0.7 x the lead's uplink) needs the lead's uplink, which a hop via head can never show (the head forwards
  there: its own line is measured, not the lead's). So an **unknown uplink lets the hop go direct**, and the uplink is
  measured there: each message of 256 KB or more on a direct hop gives bytes x 8 / (the first RECV of it at b+1 - b's
  lead's REPORT of it - half the head's trip to b+1's lead), the newest kept; a measure that fails the line sends the hop
  back via head (`HOP b->b+1: %d receivers do not fit the uplink (%d kbit/s): via head`, said once a hop). NEW test switch
  MT_BLOCK_TEST_UPLINK_KBIT=b:kbit (b the hop's first block, 1-based) fixes a hop's uplink. steps a second: 1000 / the
  median of the last 16 steps' times (1 before 4 steps); r: the mean rows a message of the last 16 steps; receivers: b+1's
  chained members. **All or nothing a hop (named):** a hop that does not fit goes via head whole; the "via" field that
  would feed only some hold members via head is not built.
- **hop_up:** between two steps (block 1's policy, from step 1 on), each hop b -> b+1 via head whose b's lead said its out
  link to b+1's lead UP (CHAIN_OK "up" 1, newest) and that fits goes direct: CHAIN e+1 to every member (b's members "send"
  "links": its lead writes on its links, its hold members REPORT only), `HOP b->b+1 direct at step k`. With
  MT_BLOCK_RING_WAIT=1 the head, at ring_start, waits for every lead's CHAIN_OK (FORMING, 5 s at most) and moves every hop
  that is UP direct before step 0 is sent.
  - **"Between two steps" made exact (round 332, mt-block v2.131; decision 156):** hop_up, and 22.4's slow rule with it, runs
    at a step's send only when no earlier step is in flight. A chain is D = 1 (16: MT_BLOCK_PIPE >= 2 refused), so in an
    answer every send has an empty flight and nothing changes; but a replay goes ahead (18.5's chain replay, 23.3's resume,
    23.6's unpark: up to MT_BLOCK_REPLAY_AHEAD steps in flight), and a hop made direct there let block b's lead write message
    i + 1 to b+1 while the head had not yet forwarded message i over the hop via head: b+1 saw a gap (PK1r, round 329: the
    unpark's replay, `LINK_DOWN gap (message 2)`, a hop back via head and direct again with steps in flight, a REPORT out of
    its order, PAUSED at step 0, END). Now the new ch's hops stay via head until the replay's flight is resolved, and go
    direct at the first send after it. **CH-I89:** hop_up's changes (a hop made direct; back via head on a LINK_DOWN, a
    failed measure or 22.4's slow rule) come only at a send with no step in flight; a lead lost (17.9d's TAKE, its
    EMERGENCY via head) keeps its own path.
  - **Its lead live, its links its own (round 395, mt-block v2.147; open item G.29 (l)):** hop_up moves a hop b -> b+1 via head
    direct only while b's lead is live (a member of block b, chained, not lost, its key known) and the UP it reads is that
    lead's own. A lead changed on a hop via head (the step's used answer another member's: `RING step k: member m (port p)
    leads this block`) drops the links its predecessor said UP; the CHAIN of that change brings the new lead's own CHAIN_OK,
    which says them again (a member sends one when every link is UP or failed, and again when one comes UP later: section 4).
    v2.68-v2.146 read the lead's number only: between a lead's loss and the next step's answer (which names the new lead) the
    hop could go direct with a lost lead, every receiver's link UP by its last CHAIN_OK (found by reading in round 342, never
    run: no case loses a lead between two steps on a hop that is UP and via head); and after a lead's change via head its
    predecessor's UP links stood until the new lead's first CHAIN_OK. **CH-I96:** a hop goes direct only on the CHAIN_OK of
    its live lead. Pure `ring_up_ok(direct, lead_live, all_up, slow)` (true only for a hop via head, its lead live, every
    receiver UP and no slow rule holding it; the fit is checked after it, as before). Failure case: a lead lost between two
    steps with no other member to lead: the hop stays via head and the star's rules carry the block (unchanged). Named: a
    receiver cut by the hop deadline (its key cut until a LINK_DOWN about it) stays cut under a new lead, as under chain_take.
    Tests: the selftest's line `(round 395)`; CH9, CH19, CH35 and CH26 as before.
- **The step on a direct hop:** block b+1's messages are logged without rows (its LogMsg has none) and owed without
  being sent (`owe_only`: the deadline from its RECV); block b's members owe no ANSWER: **a REPORT is the answer** of a
  member whose hop out is direct (its owed message cleared, its vote Vote{kind, h_out}, wait_step satisfied, its rows
  unknown to the head: `use()` gives no rows for that block); the head waits for each block's used answer in order, and
  for rows only from a block whose hop out is via head (the last block always). A chained member's ANSWER, REPORT or RECV
  that comes before the head logged its message (a fast ring outruns the head's bookkeeping) is **kept and taken when the
  message is owed** (in its order), never a broken protocol.
- **Back via head:** a LINK_DOWN from b's lead about b+1's lead, or from a member of b+1 about b's lead, on a direct hop:
  the hop is via head from the next step on (CHAIN e+1, `HOP b->b+1 via head (LINK_DOWN why)`); hop_up may move it
  direct again later (its link UP again).
- **Joins (named):** a block whose hop in is direct, or whose log holds a message without rows, takes no new member (a
  joiner could not be fed: 04.5's FEED); with no member left there, the answer ends as a block with no member does today.
- **The member's idle limit (refines 17.9a; decided, delegated):** a member on a direct hop hears its head only at the
  head's PING (every 30 s), so rows from its lead renew the head's idle limit too (CH36: MT_BLOCK_IDLE_S=10). I6 holds: if
  the head dies, block 1 gets no rows and every block's rows stop within one step; a frozen head's connection still ends
  the session at the limit. *As built, fixed (round 340, phase 3; decision 180 (21); mt-block v2.134):* v2.68 renewed the
  session loop's clock (t_head) with its lead's rows, but the session's reader of the head's connection kept its own
  deadline of MT_BLOCK_IDLE_S and ended the session at it (round 338d's CH36: every member's session ended at 10 s, rows
  still coming); the reader now waits in slices of 1 s until a message comes, the connection ends or the session ends,
  and the limit is the loop's alone.
- **Still owed (4b's later pieces):** the message in flight when a direct hop falls or its lead dies (AUDIT "out" at the
  lead, then fed via head; chain_take with HAVE and 7b), REWIND sent by the head, AUDIT and C4's draw, XDISPUTE, the warm
  member's blame (CH28), and their suite cases.

### 17.9d Step 4b, its second piece: the message in flight and the lead's takeover (specified 18 Nov 2026 before its code)
17.9b (B)'s chain_take and section 5's "AUDIT at the lead, then the head forwards", made exact for a direct hop b -> b+1.
- **A lead's links to every receiver (a fault of v2.68, named).** v2.68 gave b's lead one link, to b+1's lead: on a direct
  hop b+1's other members got no rows (never run, so never seen). A lead's CHAIN "next" now lists b+1's *receivers* (its
  chained members not lost: b+1's lead first, then I8's order), at most 4 (section 4); its warm member's "next" stays the
  first of them. A hop with more than 4 receivers stays via head (all or nothing a hop, 17.9c), said once a hop: `HOP
  b->b+1: %d receivers, more than a lead's 4 links: via head`. The hop is UP when b's lead's newest CHAIN_OK says UP its link
  to every receiver (each CHAIN brings a CHAIN_OK; a LINK_DOWN from b's lead takes that key out). Between steps, when b's
  lead's last "next" is not b+1's receivers now (a member joined b+1 while the hop was via head, or one was lost), hop_up
  sends a CHAIN of the next epoch.
- **CHAIN's "from" (refines 17.2).** The head writes the first message of the member's block that the CHAIN's config applies
  to (that block's log length + 1; 1 at the chain's start). A member whose "send" turns from "links" to "head" sends the head
  an ANSWER for every message from "from" on that its output log holds (it computed them under "links" before this CHAIN
  came: their receivers drop the head's copy as sent again, 17.4 rule 4), so a hop moved via head never loses a step's rows
  to the race between the CHAIN and the rows (the opposite race, "head" to "links": the hop deadline's feed below).
- **The hop deadline (17.6's, built).** For message i on a direct hop: every receiver's RECV of i is due by max(the time of
  b's lead's REPORT of i, the last TAKE on that hop + 250 ms) + max(250 ms, 3 x the hop's median), the hop's median the
  median of its last 16 (RECV - REPORT) delays (0 before any; a negative delay counted 0). A receiver past it lacks i: i is
  fed via head (below), and the hop goes via head from the next step: `HOP b->b+1 via head (the hop deadline) at step k`, no
  fault (CH-I19). A hop sent via head by the deadline (a link cut in silence) goes direct again only after b's lead said that
  link DOWN and then UP again.
- **A feed via head (mode A).** A receiver lacks message i: the hop deadline, a LINK_DOWN between b's lead and it, or its
  "bad rows" / "not numbers" about i. The head sends AUDIT {"msg": i, "log": "out"} to b's current lead (once a message: later
  lacking receivers join the same feed), only when that lead's REPORT of i is in. Its AUDIT_ROWS, checked in this order: the
  header's pos0 and n are i's; the rows hash to that REPORT's h_out (else: "its audit rows are not what it reported",
  dropped, excluded for the conversation); round 160's check (else: "its signed rows are not numbers", dropped, I19 as round
  160: CH38). Then each receiver still lacking i (no RECV of it yet) gets a STEP of i on its control connection, its trailer
  the REPORT's epoch and sig_out (the lead's own FWD1 signature over those rows: 17.4's rules take it as the lead's; a copy it
  already holds is dropped as sent again). The STEP adds no debt (it owes i already). The AUDIT's deadline: max(2 s, 3 x the
  median of the lead's block's last 8 step times) (I14); past it, or an ERROR in answer to it (a message it reported and
  cannot show: `lazy`, CH32): "its audit rows are not what it reported" (or "gave no AUDIT_ROWS within"), dropped, excluded
  for the conversation; a lead so dropped is lost (chain_take below).
- **As built, fixed (round 340, phase 3; decision 180 (18), (19); mt-block v2.134):** (18) a receiver's "bad rows" or "not
  numbers" names its message ("msg"): that message is AUDITed at once, as a lacking one (it reached the receiver before b+1's
  log held it, so "every message it has no RECV of" found nothing owed: round 338d's CH38 went to the chain replay instead
  of the AUDIT that drops the lead). (19) The step's wait for a direct hop's input (I4 from the RECV): a receiver with no RECV
  of the step's rows past its deadline while those rows reached its block (another receiver's RECV of them, or the head's
  own feed to it, mode A or B) gave no answer: dropped as I4 says ("gave no answer within"), its replacement as any lost
  member's; only when nothing shows the rows came is it "the rows never came" (the chain replay). Before it a frozen or cut
  lead of b+1 made the chain replay every time (CH12; FM's b2 frozen and cut cells with a cold candidate: END, no member).
- **chain_take(b) (17.9b (B), made exact).** When b's lead is lost (its session ended for any reason) while hop b is direct,
  or when b's used answer comes from another member than its lead: the new lead is the member whose answer the step used,
  else I8's pick (the first FOLLOWING member that owes nothing older; the checker only when no other is left). same = 1 when
  its kind is the lost lead's. from = 1 + the highest msg_id any receiver sent a RECV of (the head keeps each receiver's
  highest), at least 1. The head sends CHAIN e+1 to every member (the new lead: role "lead", send "links", its "next" the
  receivers; b's other members: its key in their CHAIN's warm when it is b's first follower; b+1's: "lead" the new key,
  "lead_since" e+1), then TAKE {"epoch": e+1, "from": from, "same": 0|1} to the new lead, and writes `TAKE b%d start %u epoch
  %u` (start: from; the new lead's own log says the start its receivers' HAVEs gave, 7b). Messages of hop b from "from" on are
  judged against the new lead (RingJudge's statement for them moved to its REPORT), the earlier ones against the lead that
  sent them. The epochs in which a key got a TAKE are kept (17.6 (c)). A lost member that is not b's lead, or a member that
  is not chained, never starts a TAKE; a used answer from a member already lost is no new lead.
- **The gaps when same is 0 (mode B, 7b).** Each receiver r whose highest RECV h_r is below from - 1 gets "gap" [h_r + 1,
  from) in its CHAIN e+1 (and in every later CHAIN while it still lacks one of them). For each message g of the gaps the head
  sends AUDIT {"msg": g, "log": "in"} to the receiver with the highest RECV (b+1's lead first); its rows must hash to that
  receiver's RECV h_in of g (else: "its audit rows are not what it reported", excluded); then a STEP of g to each receiver
  whose gap holds g, with the head's own trailer (the epoch, 64 zero bytes: sender "head", taken inside the CHAIN's gap: 17.4,
  decision 123 (3)). A RECV of a message the head fed with its own trailer is no statement of the lead: never judged.
  Messages before from are never fed from the new lead when same is 0 (its rows are another kind's: CH-I1).
- **No member to lead.** A lead lost on a direct hop with no member of b left to lead: the hop goes via head at once (CHAIN
  e+1; block b's EMERGENCY as the star's), and a message of b+1 whose rows only that lead had is lost: b+1's wait ends the
  answer, `b%d END: the rows of step %d never came over hop %d->%d (no member holds them): the answer stops here` (04.5's feed
  or the chain replay owed: named).
- **The step's wait on a direct hop in.** Block b+1's member's deadline (I4) counts from its RECV of the step's last message
  (17.6); before every RECV is in the wait goes on, at most its deadline + 10 s from the step's start (a hop deadline, an
  AUDIT and a TAKE fit in it); past that with a RECV still missing: the END line above (no fault: CH-I19).
- **The new lead's side (refines 17.9a).** At TAKE it waits for the HAVE of every link of its "next" that is not DOWN
  (dialling or UP, not only the UP ones), at most max(250 ms, 3 x its links' largest trip); then as 17.9a.
- **The receiver's side (refines 17.9a).** A rows greeting from a key that is neither its CHAIN's lead nor its warm key
  waits up to 1 s for a CHAIN naming it (the head's CHAIN e+1 and the new lead's dial race: 7a's second), then is refused.
- **Test switches (refine 17.9a):** MT_BLOCK_CHEAT `nan:N` puts the NaN into the output log too (the rows it signed are the
  rows it holds: CH38's AUDIT shows them); MT_BLOCK_TEST_STALE_SEND=1, after its stale copy, lets its writer work 1 s before
  the session acts on what came meanwhile (CH12: a resumed lead's old rows reach its old receivers).
- **A receiver's complaint (section 5, made exact).** A receiver that says "bad rows" or "not numbers" against two different
  leads in one conversation is released (BYE, 60 s), never penalized.
- **MT_BLOCK_ROUTES before the CHAIN's route (refines 17.9a; a lab file, named).** When a member's routes file names a key,
  that route is dialled whatever the CHAIN's "route" says: the lab's way to put a relay, or another member, on one link only
  (CH11, CH17, CH18); without the file nothing changes.
- **Failure cases.** the lead dies before any copy (CH30): TAKE, the HAVEs, start = from; it dies after the next lead's copy
  (CH31): from = i + 1, the hold member's gap fed by the head (same 0) or written by the new lead (same 1); it freezes (CH12):
  dropped at its deadline, TAKE; the new lead holds no rows (`lazy`, CH32): the hop deadline's AUDIT gets an ERROR: excluded,
  TAKE again; a link cut in silence (CH17): the hop deadline: fed via head, the hop via head; a receiver's "not numbers"
  (CH38): the AUDIT: rows not numbers, the lead dropped and TAKE; rows numbers, fed via head; a LINK_DOWN about a receiver
  the head already lost: ignored; the CHAIN that moves a hop arrives after the rows: "from"'s ANSWERs (links to head), the
  hop deadline's feed (head to links).
- **Invariants (17.9d).** CH-I7 (a lead lost with a follower that owes nothing older is replaced in the same step) on direct hops;
  **CH-I29** every message of a direct hop reaches every receiver, by its link or by a feed via head, or the answer ends:
  no receiver waits past its hop deadline + one AUDIT for a message a member of b holds; **CH-I30** the head feeds only rows
  that hash to a signed statement of their sender (the lead's REPORT, or a receiver's RECV whose signature checked).

### 17.9e Step 4b, its third piece: REWIND sent by the head (specified 18 Nov 2026 before its code)
7c made exact at the head; the member's side (do_rewind) is step 3's. With the ring on (MT_BLOCK_RING=1, N > 1) an outvote at
any block, a late one (decision 97) too, is a REWIND; the star's whole-chain redo stays for MT_BLOCK_RING=0 only.
- **upto.** The outvoted step so's first message (its id at every block: section 1): upto = step_first[so] + 1. The whole step
  is computed again from its first message, whichever of its messages was outvoted.
- **At the head, in this order, under its lock:** (1) the outvoted member penalized and dropped, as the star's (its block
  goes on with its follower: TAKE on a direct hop out, 17.9d; the star's lead change on a hop via head); (2) epoch R = e + 1;
  REWIND {"epoch": R, "upto": upto} queued to every chained member of every block; (3) its records cut at upto: each block's
  log, its steps' starts from so, its votes and used answers, each member's debts, kept rows and trailers from upto, the
  answers kept early, the messages it fed; the judges get the floor (R, upto) (RingJudge.rewound); each receiver's highest
  RECV becomes at most upto - 1; the hops' REPORT times, statements and leads from upto, the AUDITs and feeds of messages from
  upto are dropped; every block's dispute closed. Then (4) its own state, by cutting, never by computing again: the words
  from step so are taken back (`RETRACT so kc n`, decision 97); its front's and its guesser's contexts cut at step so's first
  position (their earlier positions depend only on the words before so, which stand); the heads' context is a step's own
  (cleared each step); the guesser's pending state, the words so far, their count and step so's position come from what the
  head kept at each step's send while the ring is on (n_embd floats, a position and two counts a step); step so's guesses
  are its record's (what the guesser gave then, from the same state); the record and the journal cut to so; step so is sent
  again. `REWIND step k: the answer used at step so (member m) was outvoted: ... rewinds to message upto (epoch R) ...`.
  - **(4) made exact (round 332, mt-block v2.131; decision 156): the front is cut when its memory allows the cut, else computed
    again from the record.** A front with recurrent layers (the Qwen3.5/3.6 hybrid's layers 0-24) keeps no state of earlier
    positions (only snapshots inside its last call, and only with MT_BLOCK_RS: MTP or the writer), so the cut is refused and
    v2.69-v2.130, which never read the cut's answer, ended the head at the next send (`rollback refused (front) at 119`, exit
    1: TR2 on round 332's first build, once the fake's skip:N reached the ring). Now a refused cut clears the front and
    computes it again from the record, steps 0 to so - 1 in their first shapes: each step's rows as the replay sends them
    (step 0: the segment's prompt; a turn's step: its u; else the word before and its guesses), in pieces of at most 512 rows,
    the step before's refused guesses dropped at each step's place as at its send. The same calls in the same order give the
    same state (the head's own CH-I63; the members compute their logs again too: 17.9j). Said: `REWIND: the head's front
    computed again from its record: steps 0-<so - 1>, <n> calls, <ms> ms (its memory keeps no earlier state; chain-spec
    17.9e)`; a record whose places do not end at step so's: END (a bug). Its cost: so steps of the head's own front (named).
    The guesser's and the tail's contexts are attention layers on today's models (the MTP layer, layer 39): their cut holds;
    a refused one still ends the head at its next use (named).
- **Old statements.** A statement of an epoch below R about a message from upto on (an ANSWER's trailer, a REPORT, a RECV) is
  old: ignored, never an answer, never judged (the ones in flight when the REWIND went out).
- **The member's proof (7c's "the head checks that h_out").** A member's REPORT with flag 8 (REWOUND) of message j (the last
  it computed again) is compared with its own answer to j before (its vote): the same: `REWOUND step k: member m (port p)
  rebuilt its state to message j`; another: dropped, "its state after the REWIND is not what it was (chain-spec 7c)"; a
  member of a nondeterministic kind (10.8) is not compared (said). A REWOUND REPORT is no answer and is never judged.
  Nothing waits for it (CH-I8).
- **RingRx's floor (refines 17.4 and step 2's rewind).** A REWIND at epoch R from upto adds the floor (R, upto) and keeps E_L:
  a rows message with msg_id >= upto and epoch < R is old (dropped, the link kept); one below upto keeps the lead's E_L (a
  member that lags takes the messages below upto signed before the REWIND). A RESET clears the floors.
- **Limits.** A fourth outvote in one answer ends it, as the star's (`END: ... a fourth outvote`). The prompt's step outvoted
  (upto 1): every member's state cleared (nothing below upto), the prompt sent again.
- **Failure cases.** a member that lags behind upto when the REWIND comes: it computes again what it holds below upto, then
  the rest as it comes (no gap: RingRx's floor); rows of the new epoch at a receiver before its own REWIND: held (17.4 rule 1)
  until the REWIND applies (CH33's delay); an ANSWER or REPORT of the old epoch after the REWIND: ignored; a member whose
  rebuilt state differs: dropped; the outvoted member was a lead on a direct hop: TAKE after the REWIND (its from at most
  upto).
- **Invariants.** **CH-I31** a REWIND ends no session and sends no row of a message below upto on any line; **CH-I32** after a
  REWIND at epoch R from upto, no statement of an epoch below R about a message from upto on is computed by a member or used
  by the head.

### 17.9f Step 4b, its fourth piece: AUDIT and C4's draw (specified 18 Nov 2026 before its code)
Section 5's C4 made exact. Where the head holds every member's rows (a block whose hop out is via head: every member answers
the head) the star's cross_check compares other kinds on every message and needs no draw; C4 is for a block whose hop out is
direct, where the head holds only REPORTs.
- **The draw.** For each message of block b whose hop out is direct when its used answer is taken, and which holds a chained
  member of another kind than its lead, the head draws with its own random number (I21's crng: MT_BLOCK_CHECK_SEED makes it
  repeatable), after the fact, with the chance 1/16 (NEW test switch MT_BLOCK_TEST_C4_P=<p>, named), whether that message is
  audited. Nothing the members received before tells them (CH-I24: the AUDIT comes after their REPORTs).
- **The pair.** b's lead and the first chained member of another kind (I8's order) that answered that message (its REPORT
  in): AUDIT {"msg", "log": "out"} to the lead at once, to the other as soon as its REPORT is in (at most 5 s after the draw;
  past it, or the other lost first, the draw lapses: said in the end line's count). Each AUDIT_ROWS is checked as 17.9d's
  (pos0 and n; its hash against that member's own REPORT, its vote, else "its audit rows are not what it reported", dropped,
  excluded for the conversation: CH43; round 160's check; its deadline, past it dropped, excluded, I4: CH43b; an ERROR in
  answer: excluded).
- **The comparison.** As cross_check: per row sqrt(|l - o|^2 / |l|^2), l the lead's rows, the worst row against MT_BLOCK_XTOL
  (0.25): within it the other member's cross-kind matches count (as the star's xmatches); over it: a dispute (17.9g). A pair
  whose member is lost before both rows are in is not compared.
- **The end line.** `RING C4: %d messages drawn, %d pairs compared, %d within the tolerance, %d over it, %d lapsed`, beside
  CHAIN CHECKS at the answer's end.
- **Failure cases.** the other kind's member lags (its REPORT later): its AUDIT waits for it, 5 s at most; it answers with
  other rows than it reported (`badaudit:K`): dropped; it never answers (`noaudit`): dropped at the deadline; the lead is
  lost before its rows: nothing compared; the hop goes via head before the draw: no draw (cross_check covers it).
- **Invariant.** **CH-I33** every compared row comes from an AUDIT_ROWS that hashed to its member's own signed REPORT (a
  member can never be compared on rows it did not sign).

### 17.9g Step 4b, its fifth piece: XDISPUTE, the cross-kind dispute and its third (specified 18 Nov 2026 before its code)
Section 5's C4 row made exact.
- **Opened** by a C4 pair over the tolerance (17.9f), or, with the ring on in a chain of N > 1, by cross_check over the
  tolerance on a block whose hop out is via head: there cross_check no longer drops the member that is not the used one by
  itself (plan 04.4's trap: it would drop an honest follower on a faulty lead's word); only a third decides. One dispute a
  message (a second pair of the same message joins nothing). N = 1 and the star (MT_BLOCK_RING=0) keep round 274's rule.
  `XDISPUTE b%d msg %u: member %d and member %d (two kinds) differ by %.3f a row (over %.2f): a third is audited`.
- **The third.** A chained member of the block other than the two, of any kind, from a network neither of the two holds (the
  candidates' network: section 1), that answered the message, the first in I8's order: AUDIT "out" (17.9f's checks: its rows
  must hash to its own REPORT or answer). None now: the head looks again at its every service (50 ms) for 60 s (a joiner fed
  b's input log is 04.5's: not built, named); then `XDISPUTE b%d msg %d: no third (nobody dropped; decision 96)`, counted. A
  third lost or dropped before its rows: the next one. One of the two lost meanwhile: the dispute ends, nobody else dropped.
- **The verdict.** With t the third's rows: d_a and d_o the worst row's relative distance of each of the two from t (rel_dist
  with t as the reference). Exactly one over the tolerance: that member is dropped, excluded for the conversation ("over the
  tolerance against two other members (chain-spec 5, C4)"), with no penalty (no signed statement says which kind is wrong);
  if its answer was the one used for that message (the lead), its block's dispute is set (that message's step, that member,
  `dispute_x`: the earliest stands) and the step loop's REWIND (17.9e) takes the words back from that step and writes them
  again (decision 106 (2)); its loss brings its block's TAKE (17.9d) or the star's lead change. Both within or both over:
  `XDISPUTE b%d msg %u: ... it settles nothing (nobody dropped; decision 96)`, counted. A same-kind outvote set later at an
  earlier step clears `dispute_x` (it is penalized as an outvote).
- **The end line** `RING XDISPUTE: %d opened, %d settled by dropping one, %d settled nothing, %d without a third`.
- **Failure cases.** the third's rows are not what it reported: it is dropped (17.9f) and the next third asked; no third of a
  third network: no verdict within 60 s; the dropped one led on a direct hop: TAKE, then (or before) the REWIND, whose upto
  bounds the TAKE's from.
- **Invariant.** **CH-I34** a cross-kind difference drops a member only when a third member of a third network sides against
  it on its own signed rows; nobody is dropped on one other member's rows alone.

### 17.9h Step 4b, its sixth piece: the warm member's blame (specified 18 Nov 2026 before its code)
17.6 (c) made exact at the head (CH28), and a fault of the receiver's reader fixed first.
- **A RECV is about the lead's rows (a fault of v2.65-v2.72, named; refines 17.9a and M5).** The reader sent a RECV for every
  rows message that passed its checks, a warm key's or a former lead's too: a warm member's push (or a former lead's late
  copy) would have reached RingJudge as the receiver's statement about message i, its signature not the lead's, and the head
  would have excluded an honest receiver as a liar. Now the reader sends the RECV at once only for rows of its CHAIN's lead or
  of the head; rows of another key get none at receipt (they are never computed: 17.4 rule 2), and a held message whose sender
  a later CHAIN names lead gets its RECV when it is computed (before its compute, as M5 wants).
- **LINK_DOWN "not the lead" carries "h"** (NEW optional field, 32 hex, refines 17.2's fields): the hash of the rows it got,
  beside "hdr" (their header, 24 bytes, and trailer, 68 bytes, in hex).
- **The head.** A LINK_DOWN "not the lead" from a member of block b+1 about key k of a member w of block b: "hdr" read (the
  MTB2 header, then the trailer: epoch and signature), "h" read; `warm_first` (17.6 (c)): k's FWD1 signature over (ch, the
  trailer's epoch, msg_id, pos0, n, h) checks and the head sent k no TAKE in that epoch: w wrote first. The evidence line
  `{"first": {"key", "ch", "msg", "pos0", "n", "epoch", "h", "sig"}}` goes to the evidence file (MT_BLOCK_EVIDENCE even
  without a trust file, as the two versions' line: hashes and a signature only, anyone can check it); I22's penalty
  (penalize: it needs MT_BLOCK_TRUST, as every penalty); w dropped, excluded for the conversation; its block's lead kept;
  `RING step %d: member %d (port %d) wrote rows of message %u signed for epoch %u, in which it had no TAKE`. A field that does
  not read, a signature that does not check, or a TAKE recorded for that epoch: nobody blamed (CH-I22: never on the
  receiver's word alone), said. The receiver keeps the link (17.4).
- **Failure cases.** a warm member that writes before its TAKE (`pushfirst:N`, CH28): blamed; a new lead's rows that reach a
  receiver before the CHAIN naming it (CH11's slow control connection): their epoch is above E, so they are held (rule 1),
  and their RECV is sent when they are computed; a former lead's late rows: no RECV, dropped (CH12).
- **Invariant.** **CH-I35** a receiver sends a RECV only about rows of the lead its CHAIN names (or of the head), and the head
  never blames a member on a LINK_DOWN whose signature it did not check itself.

### 17.9i Step 4b, its seventh piece: the version that stands; the suite's cases (specified 18 Nov 2026 before its code)
- **The version that stands after a lead's two versions (17.6 (b)'s second half, never built before: named).** When
  RingJudge finds b's lead signed two versions a and b of message i (penalized and dropped as step 4 built), the version that
  stands is the one more answers of b's members of the lead's kind hold (the head's votes for i: REPORTs on a direct hop out,
  ANSWERs on a hop via head; the lead's own is one), else (a tie, or no other answer in) the one b+1's lead received (its
  RECV), else none (said). Each receiver of b+1 whose RECV of i holds the other version: a hold member is released (BYE, 60 s,
  no fault: "released: it computed the version of message i that does not stand (chain-spec 5), no fault": CH14, CH27); b+1's
  lead gets its block's dispute set at i's step with no member to drop (`dispute_x`: no penalty), and the step loop's REWIND
  (17.9e) takes the words back from that step (`REWIND step ...: ... a lead's version that does not stand`).
  `ring::version_stands` is the rule; the selftest drives it through twoface's and lieout's statements.
- **The suite (written, not run; tools\mt-block\suite\run_suite.py by tools\mt-block\patches\r04-4l-suite.py).** CH11, CH12,
  CH14, CH16, CH17, CH18, CH27, CH28, CH30, CH31, CH32, CH33, CH34, CH38, CH43, CH43b and SK1 (NEW
  tools\mt-block\sketch_spread.py) as plan 04.4's TESTS write them, with these changes, named: CH11's and CH33's relay is on
  the head's connection only (the lead's link reaches the member by MT_BLOCK_ROUTES, 17.9d); CH12's frozen lead is resumed by
  the suite 3 s after its TAKE (a frozen process sends nothing: STALE_SEND's 2 s must pass) and block 3 says "a former lead's
  late rows" (17.4 rule 2 comes before rule 3) or "old epoch"; CH16's third network comes from the candidates file's tags,
  and its dispute may open at cross_check on the hop via head before the hop goes direct (17.9g); CH32's lead is slow
  (MT_BLOCK_FAKE_MS=200,2000) and killed 120 ms into step 40, so the lazy follower has computed that message before its TAKE
  (else its fresh compute is forwarded and nothing is exposed), with MT_BLOCK_PROMOTE=0 (the faster lazy one would lead;
  *round 342, decision 191 (5):* 22.4 (a), built in 04.9 after this case, moves the faster lazy follower to lead whatever
  MT_BLOCK_PROMOTE says (round 340's run A: `SLOW b2 step 24 ... (chain-spec 11 (a))`); its TAKE is the takeover that
  exposes it, and the TAKE again after its exclusion goes by I8's pick to the former lead, alive (17.9d). CH32's rule is
  that TAKE again (a TAKE that "leads after" the lazy one), the lazy one excluded and the text whole; the honest member's
  own TAKE needed the lead lost first, which nothing keeps since 22.4);
  CH33's three members are block 1's, not block 2's (with block 2's, the TAKE that follows the outvoted lead's drop waits for
  block 3's HAVE behind the same delayed connection, so block 3 would never hold rows before its REWIND), its members are fast
  (MT_BLOCK_FAKE_MS=5,50) and its relay waits 400 ms (block 3's REWIND must come after block 2's rows of the step sent
  again, which follow blocks 1's and 2's own recomputing); CH34's blocks 2 and 3 hold one member of one place
  (MT_BLOCK_PLACES=1) each, and its second head waits for them (MT_BLOCK_WAIT_S). The 4e case CH26 now accepts a direct hop's TAKE line as its follower's lead (17.9d).

### 17.9j Step 4b, its eighth piece: three faults of 17.9d-17.9e's code, fixed (specified 18 Nov 2026 before its code)
Found by reading v2.69-v2.74's code again after its pieces were built (nothing had run).
- **The first CHAIN's "next" (17.9d).** At the chain's start the head made each block's CHAINs in block order and marked a
  member chained only after its own CHAIN: block b's lead got its first CHAIN before b+1's members were chained, so its "next"
  was empty (FORMING never formed: CH19; the hops went direct a step late, after a refreshing CHAIN). Now ring_start marks
  every member to be chained first, then makes the CHAINs.
- **chain_take's new lead when every follower owes older (17.9d).** With no FOLLOWING member that owes nothing older, the
  takeover now takes EMERGENCY's pick (I8: the member with the least work left; it leads once it has computed what it owes:
  its TAKE's start waits for nothing it lacks) before it declares no member to lead.
- **A REWIND's grace (17.9e).** After a REWIND every member computes its input log below upto again before it answers the
  step sent again, so every deadline the head counts (I4's per member, the frozen check) gets a grace until that step is
  answered: max(2 s, 1.5 x (upto - 1) x the median of block 1's last 8 step times), for at most that grace + 10 s after the
  REWIND (said in the REWIND line). Without it the first lead to answer late would be dropped as frozen.
- **Invariant.** **CH-I36** a REWIND never makes the head drop a member for the time it takes to compute its own log again.

### 17.10 As built (18 Nov 2026)
- **Step 1 (mt-block v2.63 (plan 04.4 step 1), llama.cpp-mt-r278b\mt-block-r04-4a.exe by experiments\r04-4a-build.ps1,
  tools\mt-block\patches\r04-4a-wire.py; llama.dll unchanged; selftest ok):** the types 11-25 (a second enum: the first
  line, ending in T_NOTICE, is unchanged), namespace `ring`: `size_ok` (17.2's rule), RECV, REPORT, HAVE and DIGESTS packed
  and read (`*_pack`, `*_read`; REPORT's reserved u32 must be 0, its flags' unknown bits 0, its floats finite and not
  negative; DIGESTS' ids rising), `rows_hash`, `fwd_text` / `fwd_sign` / `fwd_check`, `sig_zero`, `link_text` (the role
  last) and `link_keys`, `DialLimit`, `RowLog` (by msg_id, its byte bound, `cut`, `wipe` zeroing). The selftest's line:
  `ring: LINK1 transcript signed and checked ok (a reflection refused), tag keys ok; FWD1 signed and checked ok; ed25519
  sign 33 us, verify 98 us; ...` (this PC; plan 04.4's prediction: sign under 100 us, verify under 200 us). Named: the
  JSON messages' parse and checks come with step 3 (their fields need the I/O's state); RowLog is not locked in RAM yet
  (step 3: VirtualLock with the session's other vectors).
- **Step 2 (mt-block v2.64 (plan 04.4 step 2), llama.cpp-mt-r278b\mt-block-r04-4b.exe by experiments\r04-4b-build.ps1,
  tools\mt-block\patches\r04-4b-machines.py; selftest ok):** `ring::RingRx` (17.4 exactly; `chain`, `reset`, `rewind`,
  `on_rows`, `release`; a COMPUTE is held whole at once: the caller computes in the returned order), `ring::ring_start`
  (17.5), `ring::RingJudge` (17.6: `report`, `recv`, `rewound`, `judge`, `done`; signatures checked only where hashes
  disagree, its `n_verified` counts them) and `ring::warm_first`. Decided while writing (delegated): (1) a message below
  `next` that is not held (cut by a REWIND, from the older version) is dropped as old; (2) a RESET clears the held
  sequence (msg_ids start again), a REWIND cuts it at upto; (3) a fed gap message comes from the sender "head" and is
  taken only inside the CHAIN's gap, whatever its epoch; (4) RingJudge late with every present statement agreeing says
  OK: the missing RECVs are the hop deadline's (the hop via head, no fault: CH-I19), never a verdict on a member; (5) a
  REPORT whose sig_out is not the lead's signature is its own verdict (REPORT_UNSIGNED: the lead broke the protocol;
  dropped, no penalty: CH-I22 needs two signatures).
- **Step 3 (mt-block v2.65 (plan 04.4 step 3), llama.cpp-mt-r278b\mt-block-r04-4c.exe by experiments\r04-4c-build.ps1,
  tools\mt-block\patches\r04-4c-member.py; selftest ok):** 17.9a as written. NEW in the code: `ring::J` (the strict JSON
  reader), `ring::chain_read` (CHAIN's fields and ranges; NEW field "send"), `RowLink`, `RingEv`, `RingSess` (one a chained
  session, found by its ch in `g_ring`), `ring_routes`, `ring_send_head`, `ring_link_down`, `link_send` / `link_read`,
  `ring_dial`, `rowout_run`, `ring_take_rows` (the checks, RECV, the queue), `member_rows`, `ring_head_reader`,
  `ring_session` (the worker: CHAIN, CHAIN_OK, HAVE, TAKE, REWIND, AUDIT, RESET, PING, the RingRx actions, compute, REPORT,
  forward, the idle limits, the test switches, the end); member_v2 reads a CHAIN's payload under its tag and hands the
  session over at its first CHAIN; member_conn sends HELLO "rows" to member_rows; `ring::RowLog` keeps its messages in one
  arena; `RxMsg::tok`. The selftest's line: `ring: CHAIN's JSON read and its bad fields refused ok; a row link over the
  loopback greeted ok (19.4 ms), a STEP's RECV and its queued message ok, a key not its CHAIN's refused ok` (two ends of
  one process, one key: the role byte's case). Decided while writing (delegated): (1) a member named lead by a later CHAIN
  writes nothing before its TAKE (the chain's first CHAIN's leads write from message 1, or its "from"); (2) a RESET in a
  chained session carries its epoch in the header's id; (3) a link with no route, or past the dial limit, is never dialled
  (LINK_DOWN "broken" or "dial limit"; CHAIN_OK lists it down); (4) a rows message the head forwards with a trailer no
  known lead signed is answered ERROR(BAD_MESSAGE) and not computed, the session kept; (5) MT_BLOCK_TEST_STALE_SEND=1 sends
  the last output again after 2 s with no event (a freeze); (6) the selftest starts the network itself (mt_net_init).
  Not verified: everything the selftest does not reach (TAKE, REWIND, AUDIT, the held rows' second, the cheats, the
  logs' lock at the real sizes): the suite's CH cases (step 5) are its tests.
  (Built again after one rename that keeps plan 07's anchor unique: the compute's clock is `t_comp`; the earlier builds
  of steps 3-5 are kept beside it as `*.before-anchor-1`.)
- **Step 4 (mt-block v2.66 (plan 04.4 step 4), llama.cpp-mt-r278b\mt-block-r04-4d.exe by experiments\r04-4d-build.ps1,
  tools\mt-block\patches\r04-4d-head.py; selftest ok):** 17.9b's points (A), the chained star: MT_BLOCK_RING=1 (N > 1;
  the default stays the star), `HeadShared`'s ring state (ch, epoch, each block's lead, warm key, route and lead_since,
  a RingJudge a hop, the lead each message's rows came from, every REPORT by message and key, `ring_try`),
  `Engine::ring_chain_js` / `ring_chain_one` / `ring_wrap`, `HMem::ring` and `tr_kept`, `LogMsg::tr` and `rows_tr`, the
  trailer on every STEP to a chained member and checked on every ANSWER from one, RECV, REPORT, CHAIN_OK, LINK_DOWN and
  HAVE read, `ring::chain_text` and `ring::head_trailer`; in run_head `ring_start`, `ring_warm`, `ring_chain_all`,
  `ring_try`, `ring_lead_check`, `ring_used_tr`, the chain's loop forwarding each used answer's trailer, `CHAIN CHECKS n;
  f faults found` at the answer's end. The member: CHAIN's "lead_since"; a hold member answers the head on a hop via head.
  The selftest's line: `ring: the head's CHAIN read back by a member ok (lead, lead_since, warm, next, route); a late
  joiner's E_L from lead_since ok; the head's own trailer ok`. Decided while writing (delegated): (1) a statement whose
  lead is missing at the answer's end is no verdict (J_NO_REPORT counted nowhere); (2) a lie by a receiver excludes it
  for the conversation (gone 2), no penalty (only the head saw it: section 5); (3) a lead's two versions: I22's penalty
  through penalize() (it needs MT_BLOCK_TRUST, as every penalty) and an evidence line `{"two": {"key", "ch", "msg",
  "pos0", "n", "a": {"epoch", "h", "sig"}, "b": {...}}}` in the evidence file (MT_BLOCK_EVIDENCE even without a trust
  file, as 03.3's TWICE); (4) the last block's lead change sends no CHAIN (nothing goes on from it). **Not built (17.9b
  (B)):** the direct hops (hop_up, the step on direct hops, chain_take, MT_BLOCK_RING_WAIT), REWIND at the head, AUDIT
  and C4, XDISPUTE, the warm member's blame (CH28), the uplink's measure: their links form and CHAIN_OK says them, but
  no row goes member to member yet, so the ring's speed (INV-29) is not reached.
- **Step 5 (mt-block v2.67 (plan 04.4 step 5), llama.cpp-mt-r278b\mt-block-r04-4e.exe by experiments\r04-4e-build.ps1,
  tools\mt-block\patches\r04-4e-version.py (the version only) and r04-4e-suite.py; selftest ok):** run_suite.py's
  NEW `ring_env`, `ring_checks`, `mlog`, `all_lines`, `ring_dropped`, `ch10_run`, `lie_in_case` and the cases CH9a (NEW:
  the chained star's baseline), CH10, CH13, CH15, CH20, CH26, CH29, CH39, CH44, CH45 for what steps 3 and 4 built;
  written, not run. **Owed to step 4b:** CH9, CH11, CH12, CH14, CH16-CH19, CH27, CH28, CH30-CH38, CH43, CH43b; SK1 (a
  measure of its own, with the card member and NEW tools\mt-block\sketch_spread.py, not written).
- **Step 4b, its first piece (mt-block v2.68 (plan 04.4 step 4b), llama.cpp-mt-r278b\mt-block-r04-4f.exe by
  experiments\r04-4f-build.ps1, tools\mt-block\patches\r04-4f-direct.py and r04-4f-suite.py; selftest ok):** 17.9c as
  written: `ring::fits`, chain_text's "send" "links", HeadShared's `ring_direct`, `ring_up`, `ring_kbit`,
  `ring_down_due`, `ring_rep_t`; Engine's `ring_in_direct`, `ring_out_direct`, `ring_rowless`, `owe_only`,
  `ring_report_answer`, `ring_early_take`; HMem's `early` and `early_recv`; the reader takes a chained member's ANSWER
  whatever is owed (kept when early); CHAIN_OK and LINK_DOWN read at the head; pump owes a message without rows; use()
  and cross_check() without rows; joins released into a block fed member to member; run_head's `ring_mark`,
  `ring_fits`, `ring_hop_up` (between steps, and FORMING for MT_BLOCK_RING_WAIT=1), the chain's loop logging a direct
  hop's messages without rows; the member's idle limit renewed by its lead's rows. The selftest's line: `ring: the
  feasibility line ok; CHAIN's send links ok`. Cases written, not run: CH9, CH19 (without the late member: named), CH35,
  CH36, CH37 (all or nothing a hop: named). Built twice: the first build, before the idle limit's change, kept as
  `mt-block-r04-4f.exe.before-idle-1`.
- **Step 4b, its second piece (mt-block v2.69 (plan 04.4 step 4b), llama.cpp-mt-r278b\mt-block-r04-4g.exe by
  experiments\r04-4g-build.ps1, tools\mt-block\patches\r04-4g-inflight.py; selftest ok):** 17.9d as written. NEW in the code:
  chain_text's other receivers, gap and "from"; `ring::hop_deadline`; RingJudge's `unreport`; HMem's `ring_fed`; Engine's
  `queue_fed`; HeadShared's `ring_up_keys`, `ring_cut_keys`, `ring_recv_hi`, `ring_recv_h`, `ring_hop_ms`, `ring_lost`,
  `ring_hop_dead`, `ring_take_from` / `_same` / `ring_t_take`, `ring_next_sent`, `ring_gap`, `ring_take_epochs`,
  `ring_accused`, `ring_feeds_n`, `RingAudit` and `ring_audits`, and run_head's hooks `ring_next`, `ring_service` (called at
  the end of every block's I/O loop), `ring_linkdown`, `ring_audit_rows`, `ring_audit_err`; in run_head `ring_rcv`,
  `ring_all_up`, `ring_next_stale`, `ring_audit_ms`, `ring_feed`, `ring_feed_lacking`, `chain_take`; ring_lead_check takes a
  direct hop's lead by chain_take; hop_up's 4-receiver rule and stale "next"; FORMING on every receiver's link; block_wait's
  direct-hop wait (returns -2 with its own END line); gone() marks a lost lead. The member: the TAKE's HAVE wait on dialling
  links, the key's 1 s at a rows greeting, "from"'s ANSWERs, MT_BLOCK_ROUTES first, nan:N's output log, STALE_SEND=1's second.
  The selftest's line: `ring: a lead's CHAIN to three receivers with a gap and its from read back ok; a feed's trailer from
  the lead's REPORT checked by the receiver's rule ok; a message's statement moved to a new lead ok; the hop deadline ok`.
  Decided while writing (delegated): (1) the head's service runs under the head's lock at the end of each block's I/O loop
  (every 50 ms at most), so a lead lost while the step waits on another block is taken over at once; (2) a message is fed via
  head at most twice (a receiver that never takes it waits for the END line); (3) the star's redo's goodbyes start no TAKE.
  - **Fed once a receiver (round 417; open item G.29 (m); specified 27 Nov 2026 before its code; mt-block v2.161):** a message
    the head fed to a receiver over a direct hop (mode A or B) is not AUDITed or fed to that receiver again while its RECV of it
    is owed: the hop deadline's service, a LINK_DOWN's feed of what a receiver lacks and an AUDIT's rows each skip it (HMem's
    NEW `ring_fed_any`, cleared from a rollback's message on, as `ring_fed`). v2.70-v2.160: the hop deadline's service looked
    every 50 ms and saw the message still lacking until the receiver's RECV of the head's feed came back, so a second AUDIT went
    to the lead and its rows were fed to nobody (`fed via head to 0 receivers`: round 340's FM-cut-b2-mid-cold) or to the
    receiver again (its duplicate dropped by its own rule: no word changed, a round trip and a message's rows spent). The
    "twice at most" of (2) is unchanged (a message's feeds to all its receivers). **CH-I100:** a receiver gets a message fed
    via head at most once while its RECV of it is owed. *Tests:* the fault matrix's FM-cut-b2-mid-cold: one AUDIT line and one
    "fed via head to 1 receivers" line for each message fed, the text the reference's.
    *As run (round 423's note of round 417's run, 27 Nov):* FM-cut-b2-mid-cold passed with no "fed via head to 0 receivers" line,
    but its message 32 had two AUDITs, each fed to one receiver: the cut lead of block 2 (dropped 5 s later, no answer), then its
    replacement, which joined after the first AUDIT had ended and lacked the same message. CH-I100 holds (each receiver fed once).
    *Named:* an AUDIT's rows go to the receivers that lack the message when they come back and are not kept for one that comes
    later; that one gets an AUDIT of its own (a round trip to the lead and the message's rows again). Keeping audited rows for
    receivers not yet there would hold rows at the head for a time nobody bounds; not built.
  Not verified: everything past the selftest (its cases come with the suite's piece).
- **Step 4b, its third piece (mt-block v2.70 (plan 04.4 step 4b), llama.cpp-mt-r278b\mt-block-r04-4h.exe by
  experiments\r04-4h-build.ps1, tools\mt-block\patches\r04-4h-rewind.py; selftest ok):** 17.9e as written. NEW in the code:
  `ring::floor_old`, RingRx's `floors` (its rewind keeps E_L; reset clears them), HeadShared's `ring_floors` and
  `ring_is_old`, HMem's `rewound_to`, Engine's `dispute_x` (for 17.9g's verdicts), the REWOUND REPORT's check and the old
  statements ignored in on_msg; in run_head `pos_at`, `hist_at`, `gen_at`, `pend_at` (kept at each step's send with the ring
  on), `chain_rewind`, and the step loop's REWIND before the star's redo (which stays for MT_BLOCK_RING=0). The selftest's
  line: `ring: RingRx's REWIND floor (old from upto, a lagging member's messages below it taken) ok; the head's floor ok`.
  Decided while writing (delegated): (1) unsent STEPs already queued to a member for messages from upto are not taken back
  (their tags are sealed in order): they arrive before the REWIND (one connection, in order), are computed, then cut by it;
  their answers are old (ignored); (2) the REWOUND REPORT is compared with the member's own earlier answer (its vote) rather
  than a digest log the head does not keep; no earlier answer: said, not compared. Not verified: everything past the
  selftest (CH33, CH34 are its cases).
- **Step 4b, its fourth piece (mt-block v2.71 (plan 04.4 step 4b), llama.cpp-mt-r278b\mt-block-r04-4i.exe by
  experiments\r04-4i-build.ps1, tools\mt-block\patches\r04-4i-c4.py; selftest ok):** 17.9f as written. NEW in the code:
  `ring::rel_dist`, RingAudit's `kind` and `ref`, HeadShared's `RingC4`, `ring_c4s` and its counts; in run_head
  `ring_vote_of`, `ring_audit_out`, `ring_c4_draw` (the chain loop, after a block's used answer), `ring_c4_service` (the head's
  service), `ring_pair_rows` (from the AUDIT_ROWS handler), a stub `ring_xdispute` that says the dispute (17.9g, the next
  piece, replaces it); the `RING C4:` end line; a REWIND drops the pairs from upto. The selftest's line: `ring: C4's distance
  (cross_check's) ok`. Decided while writing (delegated): the chance is MT_BLOCK_TEST_C4_P's (a test switch) or 1/16, drawn
  from I21's crng after every block's used answer, so a fixed MT_BLOCK_CHECK_SEED repeats the draws. Not verified: past the
  selftest (CH43, CH43b, CH16 are its cases).
- **Step 4b, its fifth piece (mt-block v2.72 (plan 04.4 step 4b), llama.cpp-mt-r278b\mt-block-r04-4j.exe by
  experiments\r04-4j-build.ps1, tools\mt-block\patches\r04-4j-xdispute.py; selftest ok):** 17.9g as written. NEW in the code:
  HeadShared's `RingXD`, `ring_xds`, its counts and the hook `ring_xd` (cross_check in a ring chain calls it instead of
  dropping); judge()'s outvote clears `dispute_x`; in run_head `ring_xd_third`, `ring_xd_verdict`, `ring_xdispute` (17.9f's
  stub replaced), `ring_xd_service` (the head's service), the third's rows in `ring_pair_rows`, the `RING XDISPUTE:` end
  line; a REWIND drops the disputes from upto. The selftest's line: `ring: XDISPUTE's verdict (0.424 and 0.020 from the third,
  tolerance 0.25) ok`. Decided while writing (delegated): (1) the third's rows are the reference of both distances (rel_dist
  with the third first); (2) the dropped member gets no penalty (no signed statement says which kind is wrong) but is
  excluded for the conversation; (3) one dispute a message. Not verified: past the selftest (CH16 is its case).
- **Step 4b, its sixth piece (mt-block v2.73 (plan 04.4 step 4b), llama.cpp-mt-r278b\mt-block-r04-4k.exe by
  experiments\r04-4k-build.ps1, tools\mt-block\patches\r04-4k-warm.py; selftest ok):** 17.9h as written. NEW in the code:
  `ring::not_lead_read`; RingEv's `recv_due` (ring_take_rows sends a RECV at once only for its lead's or the head's rows;
  act_on sends a due one before the compute); ring_link_down's `h_hex` and act_on's hash of a "not the lead"; in run_head
  `ring_warm_blame` (called from ring_linkdown for "not the lead"): warm_first, the `{"first": ...}` evidence line, the
  penalty, the drop. The selftest's line: `ring: a "not the lead" LINK_DOWN's header, trailer and hash read back ok; the warm
  member blamed only without a TAKE for its epoch ok`. Decided while writing (delegated): the blamed key may be any member
  of block b whose signature checks (the CHAIN's warm key at the receiver's time, which the head may have changed since);
  the TAKE epochs are those 17.9d's chain_take recorded. Not verified: past the selftest (CH28 is its case).
- **Step 4b, its seventh piece (mt-block v2.74 (plan 04.4 step 4b), llama.cpp-mt-r278b\mt-block-r04-4l.exe by
  experiments\r04-4l-build.ps1, tools\mt-block\patches\r04-4l-stands.py and r04-4l-suite.py; selftest ok):** 17.9i as
  written. NEW in the code: `ring::version_stands`; ring_try's two versions release a hold member of b+1 that computed the
  version that does not stand, or set b+1's dispute (no member, `dispute_x`) for its lead; the REWIND line names that reason.
  The selftest's line: `ring: the version that stands after two versions ok`. NEW tools\mt-block\sketch_spread.py (SK1's
  measure; standard library, numpy when present; checked on made-up rows only). run_suite.py's NEW `Relay`,
  `chain_head_bg`, `bg_wait`, `resume_pid`, `routes_path`, `routes_put`, `jlines`, `faulted`, `take_lines`, `dump_ids`,
  `once_each`, `fresh`, `first_diff`, `ch33_members`, `ch43_run` and the cases CH11, CH12, CH14, CH16, CH17, CH18, CH27,
  CH28, CH30, CH31, CH32, CH33, CH34, CH38, CH43, CH43b, SK1 (SK1 only when named: a measure with real members); CH26's
  check takes a TAKE line; lint_names.py clean; written, not run.
- **Step 4b, its eighth piece (mt-block v2.75 (plan 04.4 step 4b), llama.cpp-mt-r278b\mt-block-r04-4m.exe by
  experiments\r04-4m-build.ps1, tools\mt-block\patches\r04-4m-fixes.py; selftest ok):** 17.9j as written: ring_start marks the
  members chained before their CHAINs; chain_take's `pick(true)` after `pick(false)`; `ring::rewind_grace`, HeadShared's
  `ring_grace_ms` and `ring_grace_until`, set by chain_rewind and added by deadline_ms; the REWIND's ready line says the
  grace. The selftest's line: `ring: a REWIND's grace ok`. This is the binary every 04.4 case is meant to run on.
- **Step 4b's rest:** nothing of 17.9b (B) and 17.9c-17.9j is left unbuilt but what they name as not built (the per-receiver
  "via", CARD and `dial`, the fed joiner and the dispute's fed third: 04.5, 02.15); every case above and the 4e and 4f cases
  wait for their run.

## 18. The journal and the replacement per block, exactly (04.5; specified 18 Nov 2026 before its code)
*Sections 6, 7 (cold) and 7e say what plan 04's round 04.5 builds; this section fixes what the code needs, piece by piece,
each written here before its code, each its own mt-block version with its selftest line.*

### 18.1 The pieces, in order
- a. **MTBJ2** (18.2): the journal's version 2, its C lines, the resume's cuts check. mt-block v2.77 (plan 04.5).
- b. **The feed, the member's side** (18.3): DIGESTS kept, FEED answered by a feed link, a fed message checked against its
  digest before it is computed, FEED_BAD; the test switches `badfeed:N` and `slow:N:MS`. v2.78 (plan 04.5, its second piece).
- c. **The feed, the head's side** (18.4): the digest log per block; a joiner of a block whose hop in is direct (17.9c's
  release replaced): its CHAIN with the fed range as its gap, DIGESTS, FEED from 7e's sources in order, FEED_BAD and a
  source's death, the catch-up loop, the joiner live in b-1's lead's next; the cold path's budget. v2.79 (its third piece).
- d. **The chain replay** (owed): no log holds a message.
- e. **The polite exit** (owed): a lead's BYE between two steps moves the lead before the next message.
- f. **The dispute's fed third** (owed): 17.9g's "none now" joins and feeds a third.
- g. **The suite** (owed but CH25 and CH25b, which come with a): CH21-CH24, CH40, CH40b, CH41, CH42, FM
  (tools\mt-block\suite\fault_matrix.py).

### 18.2 MTBJ2 (piece a)
- **The first line** `MTBJ2 <prompt hash, 32 hex> <cuts>`: cuts are every block's first layer, comma-separated, block 1's
  (the head's split) first: `25,30,35`; a one-block head writes its split alone (`25`). A reader takes the first three
  tokens (04.7 appends ` <layout hash>`). Every head of this version writes MTBJ2, a one-block one too: an older mt-block
  reads it as "no journal of this prompt" and starts from the beginning (safe).
- **`S` and `R` lines** as MTBJ1.
- **`C <step> <epoch> <b>:<key16>,...`** (the ring on only: with it off there is no epoch): at every epoch the head makes
  (the chain's start, epoch 1; every CHAIN e+1 to every member; a REWIND's), one line: block 1's current step, the epoch,
  and for each block b (1..N) its lead's key, its first 16 hex characters (`-` for a block with no lead). The head makes
  these where it holds its lock, on any thread; they are kept in memory and written by the step loop's thread only, before
  each `S` line and at the end (the file has one writer). In the file a C line comes before the S line of the step it was
  made in.
- **Cut back** (the star's redo, or a REWIND to step so): the C lines of steps below so are kept; of the others only the
  newest, its step set to so (the chain as it stands); the file is written again in that order.
- **The resume** (MT_BLOCK_RESUME=1). The first line, by this prompt's hash: MTBJ2 whose cuts are the head's own: read;
  MTBJ2 of other cuts, or MTBJ1 with a head of N > 1 blocks: `RESUME: the journal's chain has other blocks (its cuts X,
  this head's Y): it starts from the beginning`, the file started again; MTBJ1 with N = 1: read as before (a one-block
  star's); another prompt's: as before (`no journal of this prompt`). C lines read, the last one kept and said:
  `RESUME: the journal's last chain: epoch E at step S (b:key16,...)` (evidence; a resume that prefers those members is
  04.6's chooser's input: the lab's members are its command line's, named). A C line that does not read is skipped and
  said once.
- **Failure cases:** a journal of other cuts (refused: from the beginning); MTBJ1 with N > 1 (the same); a damaged C line
  (skipped, said); a resume whose members hold other blocks (WRONG_MODEL at HELLO, I17, as today).
- **Invariant CH-I37:** a journal's steps are replayed only into a chain of the same cuts, so every replayed message goes to
  the block that computed it.
- **Tests:** the selftest's line `MTBJ2: the first line written and read back ok; other cuts and MTBJ1 with three blocks
  refused ok; MTBJ1 with one block taken ok; a C line written and read back ok, a damaged one refused ok`; the suite's CH25
  (F-07: the head killed after step 40 of a ring chain of three blocks with MT_BLOCK_JOURNAL, a new head with
  MT_BLOCK_RESUME=1 on the same members: `RESUMED: n steps replayed` with n >= 38, the text REF_FAKE_C3, the journal's first
  line MTBJ2 with cuts 25,30,35 and at least one C line) and CH25b (that journal resumed by a one-block head: the refusal
  line, no RESUMED line, an answer; the file's first line MTBJ2 with cuts 25).

### 18.3 The feed, the member's side (piece b)
- **DIGESTS** (type 16, head -> member; 17.2's bytes, ids rising inside a message): kept per chained session by msg_id (an
  id held already is replaced: the head's newest word), at most 8,192 entries; past it, or a DIGESTS that does not read:
  ERROR(BAD_MESSAGE) ("digests past their bound" or "a DIGESTS that does not read"), the message ignored. Wiped at the
  session's end. Each DIGESTS releases the fed messages that waited for it (below).
- **FEED** (type 15, head -> the source): `{"to": 64 hex, "port": 0-65535, "route": "a.b.c.d:p" or "", "log": "in" |
  "out", "first", "upto", "epoch"}` with 1 <= first < upto and epoch >= 1; a field missing, of a wrong type or out of
  range: ERROR(BAD_MESSAGE) "a FEED with a bad field", nothing sent. The source's worker takes the messages [first, upto)
  of the named log at once (a copy: the log is never read by another thread while it grows), each a STEP (type 3, header id
  = msg_id) with the source's own FWD1 trailer (its key, the FEED's epoch). A message of the range not held:
  ERROR(BAD_MESSAGE) with that msg_id, "not held (FEED)", nothing sent (the head takes the next source). Then a feed link:
  dialled at MT_BLOCK_ROUTES' route for "to" if the file names it, else "route" (none: ERROR "FEED: no route"); within the
  dial limit (8 new keys a minute for one head; past it: ERROR "FEED: dial limit"); greeted as a row link (17.2, roles
  "r" and "s") with HELLO `{"intent": "rows", "feed": 1, ...}`; the STEPs in order, each under I14's deadline (max(10 s,
  bytes / 64 KB/s)); then the link closed. A failure after the dial (the greeting, a deadline): ERROR(BAD_MESSAGE) "FEED:
  <why>" with the first msg_id not sent. The source logs `RING session %d: FEED to %s: messages %u-%u of its %s log (%zu
  bytes): <sent | why>`. A feed is no answer: it changes neither the source's logs nor what it owes.
- **The joiner's feed link (member_rows):** a HELLO "rows" with "feed": 1 for a ch it holds is taken from any key while
  that session's CHAIN has a gap open, else refused ("not fed now"). *Named:* the source's key is not told to the joiner
  before; what makes a fed message right is the head's digest of it (CH-I6), and a member of the chain that knows ch can
  only feed rows that match it, or be named in FEED_BAD. A fed link is not a link from a lead: no HAVE, no CHAIN_OK line.
  Each STEP on it: its tag, size, hash, the signature by the link's key, round 160's check; a failure: FEED_BAD (the source
  sent it) and the link closed. **No RECV** for a fed message (its statement is the head's digest, not a lead's).
- **The worker's check (CH-I6 made exact):** a fed message i whose digest is held: (pos0, n, h) equal: it enters RingRx as
  the sender "head" (taken inside the CHAIN's gap: COMPUTE in msg_id order), its REPORT flagged 4 (fed), and **it is never
  forwarded** (no ANSWER, no copy, whatever the CHAIN's "send": the head owes it nothing); not equal: FEED_BAD `{"from": the
  source's key, "msg": i}` to the head, the feed link closed, every message of that source still waiting dropped, nothing
  computed from it. No digest yet: held (at most 32 MB of rows a session; past it the feed link closed, FEED_BAD with that
  msg_id) until a DIGESTS brings it.
- **Test switches (named):** MT_BLOCK_CHEAT `badfeed:N`: the N-th message this member feeds (counted from 1 in its process)
  gets its last float + 1, signed (the joiner's check fails); `slow:N:MS`: in a chained session each message from msg_id N
  on is answered MS later (its REPORT and its copies after the compute and MS more; its RECV, sent at receipt, unchanged:
  plan 04.5's CH42 and FM's "very slow").
- **Failure cases:** FEED before DIGESTS (held; never computed unchecked: plan 04.5's trap); a digest that differs
  (FEED_BAD); a source that dies mid-feed (the link breaks: the joiner keeps what it computed, the rest is the head's:
  piece c); the joiner's session ends (its feed links closed with it); a FEED for a message not held (ERROR, nothing sent);
  a stranger that knows ch (only rows equal to the head's digests are computed).
- **Invariant CH-I38:** no fed message is computed before its pos0, n and hash equal the head's digest of it; a fed message
  gets no RECV and is never forwarded.
- **Tests:** the selftest's line `feed: FEED's JSON read and its bad fields refused ok; the digest check (equal, missing,
  different) ok; a feed link over the loopback greeted and its two STEPs queued as fed ok, a feed link with no gap open
  refused ok`; plan 04.5's CH21 and CH22 run it once piece c makes the head use it.

### 18.4 The feed, the head's side (piece c; specified 18 Nov 2026 before its code)
- **The digest log (section 6 (a), made exact).** The head keeps, per block b >= 2 (block 1's input is the head's own rows),
  `(msg_id -> pos0, n, h)`: set when RingJudge says OK for hop b-1 -> b (C1 and C2: every RECV and the lead's REPORT agree;
  h is that REPORT's h_out) and when a message of that hop is fed via head (17.9d's mode A: the rows checked against the lead's
  REPORT). A message whose rows the head holds (a hop via head) has the rows' own hash as its digest (computed when asked).
  Never on disk; cut at a REWIND's upto; a message with no OK judgement (two versions, a judgement still waiting) has no
  digest yet and is not fed until it has one.
- **The fed joiner (17.9c's release replaced).** A joiner of block b >= 2 whose hop in is direct, or whose log holds a
  message without rows, is **fed**: FEEDING, its catch-up deadline (I11, counting the bytes: max(10 s, 3 x (its expected
  replay of the log + the log's bytes at 64 KB/s))), its CHAIN at once (role "hold", lead b-1's lead, and **"gap" [1,
  4294967295)**: every message the head will feed it, open while it is fed), and in nobody's "next" (no lead writes to it;
  no RECV of it is owed; it is no receiver of the hop). Block 1 is never fed (the head holds its rows). A joiner of a block
  whose log holds rows only is fed by the head's own pump, as the star's (unchanged).
- **The feed's range.** The joiner is fed `[done, F)`: done the first message it has not REPORTed (1 at its start); F the
  first message of the block's step not answered yet (its used answer not in), else the block's log end + 1; cut at the first
  message with no digest yet. Fed messages are never answered (18.3): the step in flight reaches the joiner live, never fed.
- **The sources, in order (7e):** (1) a FOLLOWING chained member of block b (any kind; never the joiner, never another fed
  joiner) that holds the range's first message (it was given every message below its next and owes none of the range: its
  range ends at the first it lacks), the fewest owed messages first, then a member that is not the block's lead, then I8's
  order; its log "in"; (2) block b-1's current lead, log "out", for the messages whose answer of its own (its vote: REPORT
  or ANSWER hash) equals the digest (its range ends at the first that does not); (3) none: the joiner waits, said once a
  message (`RING step %d: b%d: no source holds message %u for member %d (chain-spec 18.4): it waits` ; piece d's chain
  replay is the answer). A source that failed this joiner (an ERROR to its FEED, its loss, an unchecked FEED_BAD) is not
  asked again for it.
- **The messages.** DIGESTS to the joiner first, the range's entries in messages of at most 512 (header n = entries), then
  FEED to the source: `{"to": the joiner's key, "port": its port, "route": its address "a.b.c.d:p", "log": "in" | "out",
  "first", "upto", "epoch": the chain's epoch now}`. One FEED outstanding a joiner. `RING step %d: FEED b%d: member %d (port
  %d) fed messages %u-%u from member %d (port %d) of block %d, its %s log (chain-spec 18.4)`.
- **Progress.** The joiner's REPORT flagged fed (flag 4) of message i moves done to i + 1 and is its vote on i (judged as
  any answer: I15). It is no answer and starts nothing else. A FEED is complete when done reaches its upto; then the next
  range, from the same rules (the catch-up loop: the log grew meanwhile).
- **Going live.** When done = F and no FEED is outstanding: the joiner is CATCHING, its next message F (the head owes it
  every message from F, as any member's: rows the head holds are sent, the others come from b-1's lead), its CHAIN of the
  next epoch carries no gap, and it is one of hop b-1 -> b's receivers: CHAIN e+1 to every member (ring_chain_all), b-1's
  lead's "from" being F. `RING step %d: member %d (port %d) of block %d is fed to message %u and goes live (its rows from
  message %u on come as its block's; %.0f ms after joining) (chain-spec 18.4)`. On a hop via head that is all (the head's
  pump). On a direct hop, **b-1's lead writes a receiver new in its "next" every message of its output log from the CHAIN's
  "from" on first** (refines 17.9a: those it computed before this CHAIN came), then what it forwards; the receiver drops a
  copy it holds as sent again (17.4 rule 4). A message still lacking past the hop deadline is fed via head (17.9d), as any
  receiver's.
- **FEED_BAD (refines 18.3's payload: NEW optional "hdr", 24 + 68 bytes in hex, and "h", 32 hex, as 17.9h's).** The joiner
  names the source's fed message whose digest differed, with its header, trailer and hash when the message read whole. The
  head: the source's FWD1 signature over (ch, the trailer's epoch, msg_id, pos0, n, h) checks and (pos0, n, h) is not the
  head's digest of that message: **the source signed rows that are not the chain's**: dropped, excluded for the conversation
  (gone 2), no penalty (one signed statement against the head's agreed digest: no two of its own); a lead so dropped is lost
  (TAKE, 17.9d). Anything else (no "hdr", a signature that does not check, the digest's own hash): nobody blamed (CH-I22),
  that source not asked again for this joiner. Either way the next source feeds from done.
- **The source's ERROR** to its FEED (`not held (FEED)`, `FEED: <why>`, `a FEED with a bad field`): no fault; the next
  source. **A source lost** (its session ended) while its FEED is outstanding: the next source from done.
- **The cold path's budget.** A block with no member left mid-step joins a replacement (I8's EMERGENCY); once greeted it is
  fed, and the step's wait for it lasts until its catch-up deadline (the I/O thread drops it past it, I11) and then its
  step's deadline (`max(its catch-up deadline, the step's cap) + its deadline`); the 5 s + connect + greeting budget covers
  only its greeting. A fed replacement lost meanwhile: the next candidate is joined (at most 3 a step's wait, J3).
- **A REWIND while a joiner is fed:** the joiner is released (BYE, 60 s, no fault; named: its digests and fed messages from
  upto would mix two versions); the policy joins another.
- **The hop's dead mark (a fault of 17.9d's code, named):** chain_take's "no member to lead" mark is cleared when the hop
  goes direct again (hop_up), else a later RECV missing at its first look ended the answer.
- **Failure cases:** no digest yet (the range waits for it); no source (said, waits: piece d); a source dies mid-feed (the
  next from done; what the joiner computed stands: its REPORTs said it); a FEED_BAD (above); the joiner dies (its record
  dropped; the policy or EMERGENCY joins the next); the joiner past its catch-up deadline (dropped, I11); a TAKE at b-1
  during the feed (b-1's new lead is source (2) where its answers match); a REWIND (above).
- **Invariants.** **CH-I39** a fed joiner computes no message the head has no digest of, and is fed only rows equal to it
  (CH-I6 at the joiner, the digest at the head); **CH-I40** a fed message is never an answer: the step in flight reaches a
  joiner live (its lead's rows or the head's), so every answer the head uses was computed as a lead's input; **CH-I41** a
  source is dropped for a feed only on its own signature over rows that are not the chain's.
- **Tests:** the selftest's line `feed (the head's side): the catch-up deadline counts the bytes ok; the sources' order ok;
  a FEED_BAD proven by the source's own signature ok, an unsigned one and the digest's own hash not ok; DIGESTS of 1,100
  entries in three messages ok`; plan 04.5's CH21 and CH22 (piece g).

### 18.5 The chain replay (piece d; specified 18 Nov 2026 before its code)
- **When.** Only where no log holds a message the chain needs (an outvote is a REWIND, 17.9e): (a) a fed joiner of a block
  with no FOLLOWING member left (the cold path) for which no source (18.4) holds message `done` for 2 s; (b) a block's wait
  on a direct hop in whose rows never came (17.9d's "no member holds them": the lead that alone held them is lost). A fed
  joiner with no source in a block that still has a FOLLOWING member is not needed there: it is released (BYE, 60 s, no
  fault), no replay. At most 2 chain replays an answer; past them (a)'s joiner waits for its catch-up deadline and (b) ends
  the answer as before (17.9d's END line).
- **How (the star's redo without its RETRACT, 7e).** The trigger is said, `RING step %d: %s: the chain replay (chain-spec
  18.5)`, and the step loop (at the block's wait, which returns at once) does: `REPLAY step %d: %s: no log holds a message
  the chain needs: every member of every block starts a new session under a new ch, steps 0-%d are replayed ahead and step
  %d is computed again; the text stands (chain-spec 18.5)`; every member of every block told BYE and joined again ("again:
  the chain replay's new session"; no penalty, no fault, no TAKE: the ring is stopped first); every block's records cleared
  as the redo's; the ring's state cleared (its REWIND floors, TAKE epochs, gaps, accusations, AUDITs, C4 pairs, disputes,
  fed joiners, the replay's due mark); the new sessions greeted (10 s at most); the head's own state back to the prompt; the
  journal = the record of every resolved step (so = their count), the journal file cut back to them; then the steps are
  replayed ahead (block-layer-spec 9, MT_BLOCK_REPLAY_AHEAD) and the ring starts again at step 0 (ring_start: a new ch, epoch
  1, a C line); the step that could not finish is computed again after them. No `RETRACT` line: the replay's words are the
  journal's (the replay keeps them where a member's differ: as the resume), so the text the user has seen stands. A block
  left with no member joins one at the replay's step 0 (its log is empty there: nothing to feed). `REPLAY: %zu steps to
  replay, ready in %.1f ms`.
- **Failure cases:** a third trigger in one answer (no replay: (a) waits for its deadline, (b) the END line); a member that
  does not come back to its new session (the replay goes on with the others; a block with none joins a candidate, else its
  END line); the trigger while no inner block waits (handled at the next inner block's wait).
- **Invariants.** **CH-I42** a chain replay never changes a word the user has seen (the journal's words are replayed) and
  never penalizes anyone; **CH-I43** after a chain replay no statement of the old ch is used (every session and the ring's
  state are new).
- **Tests:** the selftest's line `the chain replay: a cold fed joiner with no source waits 2 s then replays, a warm one is
  released, a third replay refused ok`; plan 04.5's CH23 (piece g).
- **The state a replay leaves (round 340, phase 3; decisions 188, the founder's, and 189; mt-block v2.134b).** **CH-I92**
  after any replay (this chain replay, the star's redo of 7e and write-correct-spec C.9, a resume) the first step that is
  not replayed continues from exactly the record's state: the head's own layers, every member's session and the guesser
  hold positions 0 to P - 1 of the record (P: the first step not replayed) and nothing else; nothing empties or moves a
  sequence between the replay's last step and that step (write-correct-spec 10.12's PL-J4, the star's side of it). The
  star's redo with steps in flight broke it on v2.133 (round 340's PJ2: its copies' "clear" flag also emptied the head's
  own layers at the first step in flight after the replay, and the text went wrong from word 15); fixed by dropping the
  copies alone, and until the fix's runs pass a redo ends the steps in flight for the rest of the answer (decision 188;
  MT_BLOCK_REDO_INFLIGHT=1 names the fixed path). This chain replay sets no such flag: it empties the head's own
  sequence before its replay, as the resume starts from none. Not yet checked (named, round 340): with steps in flight
  (D >= 2) it neither drops the head's copies and their tags nor restarts MTP's source as the redo does; no case runs a
  chain replay at D >= 2. Tests: PJ2 (the fallback) and PJ2i (the fixed path). *Round 342 (decision 191 (1)-(3)):* a chain
  refuses D >= 2 at the start (section 2: "the pipeline in a chain is plan 07's"), so this chain replay meets no copy and no
  MTP source: the note above is closed for today's chains. *Round 964 (mt-block v2.235; open item G.29 (j); built, not
  run):* the redo's return of the flight and the source (the resend dropped, the copies' tags and the copies alone emptied,
  MTP's source restarted or the writer reset, and decision 188's end of the steps in flight) is one piece of code
  (`flight_back`), and this chain replay calls it when a source is set, saying `REPLAY: the steps in flight end here: the chain
  replay and the rest of the answer go one step at a time (D = 1; decision 188; chain-spec 18.5)`. No start reaches that call
  today (a chain refuses the writer and D >= 2; head-serve refuses D >= 2; a head of one block never lets a paused session go,
  so it has no chain replay): it is there for the day plan 07 lets the pipeline into a chain. Whether blocks at D >= 2 can run
  together is plan 07's runs, not this. The star's redo on the fixed path still broke CH-I92 on v2.134b
  (PJ2i): the first step in flight after the replay went back by the last call's snapshots and its copy, made then, held
  the refused guesses' recurrent state; its resend restored it. Fixed for every replay, the resume's too: write-correct-spec
  10.5's copy rule (PL-J5: no copy after a rollback by the snapshots) and 10.6.4's step that has no copy (alone; its
  mismatch goes on from P's end, never from a copy).

### 18.6 The polite exit (piece e; specified 18 Nov 2026 before its code)
- **The member.** A member that leaves on purpose (its owner closing, round 284's G2 giving way, the test switch below) says
  goodbye **between two steps**: the message it computed last is on its way first (its links' queues empty, 2 s at most),
  then BYE on every session's control connection (member_goodbye_all, under each session's send lock and tag), and only then
  are its links closed (200 ms later: its receivers read what was sent). After G2's goodbye a chained session computes
  nothing more (ends: "it gave way to its owner's programs"), as member_v2's G2 already does.
- **Test switch (named, refines 18.3's list):** MT_BLOCK_CHEAT `bye:N` in a chained session: after its N-th computed message
  (counted from 1 in its session, as member_v2's bye:K), forwarded, the polite goodbye above, then the process ends.
- **The head.** A BYE from block b's lead (b < N, the ring started) is told apart, said once:
  `RING step %d: member %d (port %d), block %d's lead, said goodbye between two steps: its follower leads before the next
  message (chain-spec 18.6)` when it owes no message (every REPORT or ANSWER in), else `... said goodbye in the middle of a
  step: a loss (the warm TAKE, chain-spec 7)`. Either way: gone (4: kept out 10 s, no fault); on a direct hop out the
  takeover (17.9d's chain_take, at once in the same I/O pass: CHAIN e+1 to every member, TAKE to I8's follower, from = 1 +
  the highest RECV of b+1: nothing to write again between steps); on a hop via head the next step's first FOLLOWING member
  is used (I8) and named lead (17.9b (A)). No step waits for it (CH-I8, CH-I12).
- **A link that falls with a goodbye** (the leaving member's row links close after its BYE): a LINK_DOWN naming a key whose
  member said goodbye is no hop's fault: nothing moves via head, nothing is fed for it (its last message was delivered
  before its BYE; a message it did not deliver is the hop deadline's, 17.9d). Said once: `RING step %d: LINK_DOWN about
  member %d (port %d), which said goodbye: no hop change (chain-spec 18.6)`.
- **Failure cases:** a lead's BYE in the middle of a step (a loss: the warm TAKE, its receivers' gaps as 7b); a BYE with no
  follower left (EMERGENCY, the cold path: 18.4); its rows not delivered before the process ended (the hop deadline's feed
  via head, 17.9d); a hold member's BYE (gone 4, nothing else).
- **Invariant.** **CH-I12** (04.5) a polite exit between steps costs no step time: no step over 1.5 x the median of the
  steps around it.
- **Tests:** the selftest's line `polite exit: a lead's goodbye between two steps and in the middle of a step told apart
  ok`; plan 04.5's CH24 (piece g: `bye:30` on block 2's lead, no step from 28 to 32 over 1.5 x the median).

### 18.7 The dispute's fed third (piece f; specified 18 Nov 2026 before its code)
17.9g's "none now" (a joiner fed b's input log was named not built) made exact.
- **When.** A cross-kind dispute (17.9g) at block b, message i, finds no chained member of b other than the two, of a network
  neither holds, that answered i. Then, at the head's service, once a dispute: a **candidate** of block b (the candidates
  file, the cards: read once for it) not in use, not kept out, of a network neither disputant holds (Cand's network: its tag,
  else its /16; the lab: the candidates' `@tag`), any kind, the fastest expected first (unknown last, in their order), is
  joined as a member (`B.add`, reason `a dispute's third (chain-spec 18.7)`). Said: `XDISPUTE b%d msg %u: no member of a
  third network in the block: a candidate of network %s (port %d) is joined as its third (chain-spec 18.7)`.
- **Fed and audited.** It joins as any joiner: its CHAIN at once (a hold member); a block whose hop in is direct (or whose log
  holds a message without rows) feeds it by 18.4 (DIGESTS of b's input log, FEED from the sources in order), else the head's
  pump sends it the log (the star's way). Either way it computes message i (a fed REPORT or its answer: its vote on i), and
  17.9g's search finds it at the next service: AUDIT "out" at it, its rows checked against its own REPORT or answer, the
  verdict as 17.9g's (the third's rows the reference of both distances).
- **Its loss** before its rows (its greeting refused, its feed past its deadline, gone): the next candidate (not the same
  address again for this dispute). **No candidate** of a third network: said once (`XDISPUTE b%d msg %u: no candidate of a
  third network to join (chain-spec 18.7)`), the dispute waits its 60 s. The 60 s from the dispute's opening bound it all:
  past them, `XDISPUTE b%d msg %d: no third (nobody dropped; decision 96)` as before.
- **After the verdict** the joined third stays a hold member of b (named: the policy's WANT and its releases apply to it as
  to any follower).
- **Failure cases:** the third's rows are not what it reported (dropped: 17.9f; the next third, a member or a new candidate);
  one of the two leaves (the dispute ends, the joined one stays a member); the feed has no source (18.4/18.5: it waits, then
  the 60 s).
- **Invariant.** CH-I34 unchanged: a cross-kind difference drops a member only when a third member of a third network sides
  against it on its own signed rows; **CH-I44** a dispute's third is never of a network either disputant holds, joined or
  found.
- **Tests:** the selftest's line `the dispute's third: a candidate of a third network chosen (the fastest, unknown last; none
  of either disputant's network) ok`; plan 04.5's CH40 and CH40b (piece g).

### 18.8 The suite's cases (piece g; specified 18 Nov 2026 before its code)
Plan 04.5's TESTS as written, on fake members with the ring on, these details fixed (named):
- **CH21:** three blocks of one member (MT_BLOCK_WANT=1, MT_BLOCK_PROMOTE=0, MT_BLOCK_CHECK=never: the free candidate is
  neither a follower nor a checker before the kill), block 2's member killed at step 40 by the head's fault switch, a free
  candidate of block 2 in the candidates file: a `FEED b2` line, a `goes live` line, step 40 under the median + 2 s + the
  joiner's catch-up (its "after joining" ms; it goes live within step 40: 18.4's F), REF_FAKE_C3.
- **CH22:** CH21 with block 1's lead `badfeed:5` and a follower beside it: a proven FEED_BAD line naming that lead, the lead
  dropped, `TAKE b1`, the joiner live, the follower not dropped, REF_FAKE_C3.
- **CH23:** block 1's lead and a follower of another kind; the lead killed at step 20, block 2's lone member at step 40 (one
  free candidate): `no source holds message`, a `REPLAY step` line, `TAKE b1`, no RETRACT, and the text begins with CH23R's
  (the same run without the second kill, to step 39: n_gen 39); after step 39 another kind's history (reported, Q1).
- **CH24:** block 2's lead `bye:30` and a follower: the "said goodbye between two steps" line, a TAKE b2 (or "leads this
  block"), no step from 28 to 32 over 1.5 x the median of steps 18-27 and 33-42 (CH-I12), REF_FAKE_C3.
- **CH40:** CH16's block 2 without its third (the garbage lead of another kind, network n1; the honest member, n2) and a free
  candidate of kind "third" (noise 0.02) of network n3 in the candidates file; MT_BLOCK_TEST_C4_P=1: `is joined as its
  third`, the lead over the tolerance against both, RETRACT and REWIND, the honest member not dropped (the text reported).
- **CH40b:** no third candidate; MT_BLOCK_TEST_C4_P=0.2 and MT_BLOCK_TEST_STEP_GAP_MS=600 (the answer outlasts 60 s): an
  XDISPUTE, `no third (nobody dropped`, nobody of block 2 dropped, the answer complete (over 100 words).
- **CH41:** CH9's chain with every member's MT_BLOCK_TEST_DUMP_ROWS (the session's rows, known to the suite); after the
  chain's end no file the members or the run wrote (but the dumps) holds a 64-byte run of them, each member says `its logs
  zeroed` and a `ZERO ... (its end) ... audit 0` line. *Round 964 (mt-block v2.235; open item G.11; built, not run):* the
  logs' own line carries their audit: `RING session <s>: its logs zeroed (<n> floats) and unlocked; audit <z> nonzero bytes
  (chain-spec 18.8, CH-I108)`: after the zeroing and before the memory is unlocked and let go, every byte the two logs held
  since their last wipe is read back (what they hold now and what a REWIND's cut let go) and the bytes that are not zero are
  counted. **CH-I108:** a chained session's end says 0 nonzero bytes for its logs. CH41 reads it (written, not run).
- **CH42:** block 3's lead `slow:30:150` with a follower: not dropped, no `HOP 2->3 via head`; `slow:30:400`: dropped (I4
  from its RECV), still no such line; REF_FAKE_C3 both.
- **FM:** NEW tools\mt-block\suite\fault_matrix.py: the 135 cells and their rules as plan 04.5's FM, run only when named (as
  SK1: `-Only FM`, or one cell `FM-<fault>-b<k>-<moment>-<replacement>`), its table fault-matrix.json beside the suite's
  log. Named: "never a step of an old epoch" is not read; slow and bye at the prompt and at the opening are message 1 both;
  "cut" is the suite's Relay in front of the lead (the head and the row links reach it through the relay); "none"'s rule is
  an END line (04.10's PAUSED and its 5 s are not built).
- **Round 340, phase 3 (round 338d's first run of FM, CH10-CH42; decision 180 (22), (25)-(29)):** a silent fault (frozen,
  cut) is found by I4's deadline, whose floors are 2 s at a turn's step and 5 s for a block's only member (block-layer-spec
  I4): FM's "worst step" bound adds that floor for those cells (the frozen and cut b1 cells were over the bound by the floor
  itself); FM's slow cells with no replacement: a slow lead within the lone member's deadline stays (I4), so their rule is
  the whole answer with its text, no END (slow:1:2000 is 2 s a message). CH42's 150 ms half: its follower as slow as its
  lead (a faster follower made the lead lag five steps: the star's lag rule, not I4, dropped it). CH10 and CH31 count
  disputes without the chain's own summary line ("RING XDISPUTE: 0 opened ..."). CH23's other-kind member with
  MT_BLOCK_FAKE_NOISE 0.02 (a fake's kind label alone changes no row: the feed's digests matched). The test switch
  `die_after_first_receiver:N` sends message N to the next lead's link only (the hold members got it too: CH31 had no gap).

### 18.9 As built (18 Nov 2026)
- **Piece a (mt-block v2.77 (plan 04.5), llama.cpp-mt-r278b\mt-block-r04-5a.exe by experiments\r04-5a-build.ps1,
  tools\mt-block\patches\r04-5a-mtbj2.py and r04-5a-suite.py; selftest ok):** 18.2 as written. NEW in the code:
  `journal_cuts`, `journal_first`, `journal_c_leads`, `journal_c_read` (free functions before run_head); in run_head
  `jcuts`, `jcline`, `jc_lines`, `jc_add` (called by ring_start, ring_chain_all and chain_rewind, under the head's lock),
  `jc_flush` (before each S line, both of the step loop's paths, and before the journal's close), `journal_rewrite` (the
  REWIND's and the star's redo's cut back, which wrote MTBJ1 twice before). The selftest's line: `MTBJ2: the first line
  written and read back ok; other cuts and MTBJ1 with three blocks refused ok; MTBJ1 with one block taken ok; a C line
  written and read back ok, a damaged one refused ok`. run_suite.py's NEW `jfirst`, `jcount`, `steptimes`, CH25 and CH25b
  (CH25b makes its own three-block journal of 16 words, so it runs alone); lint_names.py clean; written, not run. Not
  verified: a resume with the ring on replays its steps ahead (MT_BLOCK_REPLAY_AHEAD) through direct hops for the first
  time in CH25 (04.3's resume was the star's). Plan 04.5's own CODE anchor (the journal's first line) follows the new
  text in docs\plans\04-chains.md.
- **Piece b (mt-block v2.78 (plan 04.5, its second piece), llama.cpp-mt-r278b\mt-block-r04-5b.exe by
  experiments\r04-5b-build.ps1, tools\mt-block\patches\r04-5b-feed.py; selftest ok):** 18.3 as written. NEW in the code:
  `ring::FeedMsg`, `ring::feed_read`, `ring::fed_check`; `RowLink::feed`, `RingEv::fed_src`, `RingSess::feeds`, `g_fed_n`;
  `ring_feed_bad`; `FedOut` and `feed_run` (the source's end); ring_take_rows' `fed` (no RECV, its source kept);
  member_rows takes a feed link while a gap is open; in ring_session the switches `badfeed` and `slow_n`/`slow_ms`, `dig`,
  `fed_wait`, `feed_close`, `fed_drop`, `fed_event`, `fed_release`, `feed_start`, DIGESTS and FEED answered (no more "not
  built (04.5)"), a fed message never forwarded, the feed links shut and the waiting fed rows zeroed at the session's end.
  Decided while writing (delegated): (1) member_rows now closes its connection under the session's lock and marks the
  link closed (before, the session's end could shut down a handle already closed, perhaps reused: never seen, named);
  (2) the source's close is graceful (its sending half shut, the joiner's close awaited up to 5 s), so the last fed STEP
  is not lost to a reset; (3) a fed message's trailer epoch is the FEED's, so a joiner whose CHAIN of that epoch is late
  holds it (17.4 rule 1) as any rows. The selftest's line: `feed: FEED's JSON read and its bad fields refused ok; the
  digest check (equal, missing, different) ok; a feed link over the loopback greeted and its two STEPs queued as fed ok
  (sent), no RECV ok; a feed link with no gap open refused ok`. Not verified: the worker's path (DIGESTS stored, the
  check, FEED_BAD, the release of waiting messages, the compute of a fed message, a real source's FEED from its logs,
  badfeed, slow): the selftest drives feed_run and member_rows only; plan 04.5's CH21, CH22 and CH42 run them once the
  head uses them (piece c).
- **Piece c (mt-block v2.79 (plan 04.5, its third piece), llama.cpp-mt-r278b\mt-block-r04-5c.exe by
  experiments\r04-5c-build.ps1, tools\mt-block\patches\r04-5c-headfeed.py; selftest ok):** 18.4 as written. NEW in the code:
  `ring::catchup_ms`, `ring::FeedCand`, `ring::feed_pick`, `ring::feed_bad_proven`; HMem's `ring_fj` and `fj_live`; HeadShared's
  `ring_dig`, `RingFJ` and `ring_fjs`, `ring_live_from`, the counts and the hooks `ring_fed_report` and `ring_feed_bad`;
  Engine::queue_ctl's count `n` (DIGESTS); in run_head `ring_digest`, `ring_fj_target`, `ring_fj_send`, `ring_fj_live`,
  `ring_fj_service` (called first in ring_service), `ring_fj_src_err` (from ring_audit_err); ring_try's digest at OK and its
  receivers without fed joiners or fed messages; ring_rcv without fed joiners; chain_take never names a fed joiner; the mode A
  feed's digest; chain_rewind releases a fed joiner and cuts the digests; hop_up clears the dead mark; block_wait's cap and its
  three replacements. The member: `ring_feed_bad`'s "hdr" and "h"; do_chain writes a new receiver its output log from "from"
  first. The selftest's line: `feed (the head's side): the catch-up deadline counts the bytes ok; the sources' order ok; a
  FEED_BAD proven by the source's own signature ok, an unsigned one and the digest's own hash not ok; DIGESTS of 1,100 entries
  in three messages ok`. Decided while writing (delegated): (1) the range's end F is the first message of the block's last
  step whose used answer is not in (a fed message is never an answer, so the step in flight reaches the joiner live: CH-I40);
  (2) one going-live rule for the warm and the cold joiner, at any time (the head's service), b-1's lead's CHAIN "from" F
  carrying the race between that CHAIN and its rows; (3) a FEED_BAD without the source's own signature drops nobody (the plan
  said "the source dropped"; CH-I22 forbids it on the joiner's word); a proven one drops it without a penalty (one signature of
  its own against the agreed digest); (4) source (2)'s range is where its own votes equal the digests; (5) a REWIND releases a
  fed joiner (named); (6) the fed REPORT is the joiner's vote (judged as any answer). Not verified: everything past the
  selftest (CH21, CH22 run it).
- **Piece d (mt-block v2.80 (plan 04.5, its fourth piece), llama.cpp-mt-r278b\mt-block-r04-5d.exe by
  experiments\r04-5d-build.ps1, tools\mt-block\patches\r04-5d-replay.py; selftest ok):** 18.5 as written. NEW in the code:
  `ring::no_source_verdict`, HeadShared's `ring_replay_due`, RingFJ's `t_none`, run_head's `replays`; ring_fj_send releases a
  warm joiner or marks the replay due; block_wait returns -3 (at its loop's top, in its direct-hop wait, and where 17.9d's END
  was while replays are left); the step loop's chain replay after the blocks' loop (`chain_replay`). The selftest's line:
  `the chain replay: a cold fed joiner with no source waits 2 s then replays, a warm one is released, a third replay refused
  ok`. Decided while writing (delegated): (1) 2 s without a source before a replay (a source may be on its way: a TAKE at
  b-1 runs in the same service); (2) at most 2 replays an answer; (3) the ring is stopped before the goodbyes (no TAKE) and
  every ring record cleared, ring_start making the new ch at the replay's step 0; (4) the replay's MTBJ2 C line of epoch 1
  comes after the journal's S lines (the redo's way). Not verified: past the selftest (CH23 runs it).
- **Round 317's race, fixed between pieces d and e (tools\mt-block\patches\r04-5x-whyrace.py, no version of its own: built
  in v2.81's binary):** a row link's `why` was a plain string its own thread wrote after `st` turned 2, read by other threads
  as soon as `st` changed (the step-3 selftest said "a key not its CHAIN's refused WRONG" in one run of 21 on v2.76). Now
  RowLink's `why_s` is behind `why_mu` (`set_why`, `why_now`); `st`'s exchange (down only once) unchanged; every reader (the
  step-3 and piece-b selftests) reads it under the mutex and waits, within its timeout, for it to be written.
- **Piece e (mt-block v2.81 (plan 04.5, its fifth piece), llama.cpp-mt-r278b\mt-block-r04-5e.exe by
  experiments\r04-5e-build.ps1, tools\mt-block\patches\r04-5e-politebye.py on r04-5x-whyrace.py; selftest ok, ten runs of it
  in a row ok with step 3's line):** 18.6 as written. NEW in the code: `ring::bye_kind`; HeadShared's `ring_byes` and
  `ring_bye_said`; on_msg's BYE of a lead told apart; ring_linkdown ignores a link that fell with a goodbye (a member gone
  with "said goodbye" in the last 10 s); the member: G2 in compute(), `bye:N` in a chained session (its links' queues
  emptied, 2 s at most, then member_goodbye_all, 200 ms, the process ends). The selftest's line: `polite exit: a lead's
  goodbye between two steps and in the middle of a step told apart ok`. Decided while writing (delegated): (1) the takeover
  itself is 17.9d's (chain_take runs in the I/O pass that read the BYE, before any later message of the head's), so the
  polite exit adds no message: its difference is the member's order (rows, BYE, links) and the head's not taking the links'
  fall as a hop fault; (2) "between two steps" = the lead owes no message at its BYE. Not verified: past the selftest
  (CH24 runs it; its timing rule needs ten runs). The first build of piece e is kept as
  `mt-block-r04-5e.exe.selftest-wrong-1`: the fix's first patch put a `//` comment before `s2.join()` on the same line, so the
  step-3 selftest left a joinable thread (std::terminate); the patch was corrected and the source derived again from HEAD.
- **Piece f (mt-block v2.82 (plan 04.5, its sixth piece), llama.cpp-mt-r278b\mt-block-r04-5f.exe by
  experiments\r04-5f-build.ps1, tools\mt-block\patches\r04-5f-third.py; selftest ok):** 18.7 as written. NEW in the code:
  `ring::ThirdCand`, `ring::third_pick`; RingXD's `joined`, `join_tried`, `none_said`, `cands_read`; run_head's
  `ring_xd_join`, called by ring_xd_service while no member can be the third and the 60 s last. The selftest's line: `the
  dispute's third: a candidate of a third network chosen (the fastest, unknown last; none of either disputant's network)
  ok`. Decided while writing (delegated): (1) the joined third is fed (or pumped) to the block's log end as any joiner, not
  only "up to the disputed message" (a fed message is never an answer, so feeding further changes nothing and it serves as
  a follower after); (2) it stays a hold member after the verdict; (3) one candidate at a time, the next only when it is
  lost. Not verified: past the selftest (CH40 and CH40b run it).
- **Piece g (mt-block v2.83 (plan 04.5, its seventh piece), llama.cpp-mt-r278b\mt-block-r04-5g.exe by
  experiments\r04-5g-build.ps1, tools\mt-block\patches\r04-5g-version.py (the version only, as 04.4's step 5) and
  r04-5g-suite.py; NEW tools\mt-block\suite\fault_matrix.py; selftest ok):** 18.8 as written. run_suite.py's NEW `st_ms`,
  `med_of`, `after_join_ms`, `ch21_run`, `ch23_run`, `ch40_run`, `ch42_run` and the cases CH21, CH22, CH23 (with CH23R),
  CH24, CH40, CH40b, CH41, CH42, and FM's driver (only when named); py_compile and lint_names.py clean; written, not run.
  This is the binary every 04.5 case is meant to run on (no new selftest line: the version only, as 04.4's step 5).
- **04.5's rest:** nothing of 18.2-18.8 is left unbuilt but what they name (04.10's PAUSED, the "idle" moment of FM, an old
  epoch's step in FM); the logs' own audit count was built in round 964 (18.8, CH-I108); every case above waits for its run.

## 19. Choosing the chain, exactly (04.6; specified 18 Nov 2026 before its code)
*Section 8 says what plan 04's round 04.6 builds; this section fixes what the code needs, piece by piece, each written here
before its code, each its own mt-block version with its selftest line. latency-observability-spec A1's rule and L-I1 are
reworded first (m6 (a)), as section 8 quotes them.*

### 19.1 The pieces, in order
- a. **The chooser** (19.2): `choose::` (pure, no clock, no I/O but its input and its random source): the cost of a step,
  the k-best DP, the networks' rules, the budget, uplink_mbps, a key twice, the band's draw, the followers, the 20% rule's
  test; the command `mt-block choose <graph.json>`; the selftest's five graphs (CS1b). mt-block v2.85 (plan 04.6).
- b. **The head's inputs and its chain at the start** (owed): Cand's uplink, t512 and next-block trips (the lab's field 12:
  NEW test switch MT_BLOCK_TEST_NEXT), the chooser over every block at a chain's start (who leads, who follows, the hops),
  the NO CHAIN and ADJACENT lines, MT_BLOCK_BUDGET_MS, MT_BLOCK_CHOOSE_BAND, MT_BLOCK_UPLINK_MBPS, MT_BLOCK_UNAVAILABLE_MS.
- c. **The turns** (owed): MT_BLOCK_TURNS_FILE and MT_BLOCK_TURN_GAP_MS (section 8): several answers in the same sessions.
- d. **Re-planning between answers** (owed): the chooser again on fresh measures, the 20% rule, the move (joined, fed, CHAIN
  e+1, BYE).
- e. **The suite** (owed): CS1 (its graphs dumped by chainsim.py's `--dump-graphs`, which tools\chain-sim's owner adds:
  the format below), CS2-CS8 and FM's idle cells.

### 19.2 The chooser (piece a)
- **With the economy's protocol (economy-protocol-spec 6.2; noted in round 588):** a candidate's "rel" (0 network, 1 own, 2 friend) in place of "own"; the mode (NORMAL, OWN_ONLY, FASTEST); NORMAL's first key, the network's share of the step's work.
- **Its input, a graph** (`choose::Graph`; the file of `mt-block choose`, one JSON object, at most 4 deep):
  `{"v": 1, "model": "full" | "r148", "width": W, "rows": r, "words": w, "prompt": P, "n_gen": G, "start": 0|1, "steps_s": S,
  "band": x, "budget_ms": B, "ring": 0|1, "uplink_mbps": U, "seed": n, "want": [w_1, ..., w_N],
  "head": {"kbit": k, "front_ms": f, "tail_ms": t},
  "cands": [{"b": 1..N, "key": "...", "net": "...", "own": 0|1, "t1": ms, "t512": ms, "kbit": k, "rtt": ms}, ...],
  "trips": [["key", "key", ms], ...], "expect": {"leads": ["key", ...], "step": ms, "adjacent": ["b1-b2", ...]}}`.
  N = the length of "want" (1..64; absent: the highest "b", one member a block). Defaults: model full, width 2,048, rows 1,
  words 1, prompt 0, n_gen 0, start 0, steps_s 1, band 0.05, budget_ms 0, ring 1, uplink_mbps 0, seed 1, head kbit -1, front
  and tail 0. A candidate: its block, its key (the device key's hex in the head; any name in a file; one key may be a
  candidate of several blocks: one device, two processes), its network ("" unknown: a network of its own), own (the asking
  person's own device, chain-spec 1), t1 and t512 (its HELLO_OK's, ms; t512 below t1 is taken as t1), kbit (its uplink as the
  head measured it, kbit/s; below 0 unknown), rtt (the head's measured round trip to it; below 0 unknown: it is no node of the
  graph, CH-I13). A trip: a round trip between two keys (symmetric; given twice, the larger: m8). A field of a wrong type or
  out of range, a candidate of a block outside 1..N, two candidates of one block with one key: the file refused (exit 2).
- **The cost of a step** (section 8's, made exact; ms; bits / kbit/s = ms): up(m) = kbit(m), or 1,000 when unknown (the
  head's too); B = r x W x 32 (r clipped to 1..512); recv_b = min(w_b, the candidates of block b in the graph);
  compute(m) = t1 + (r - 1) / 511 x (t512 - t1); in(m) (block 1's lead) = rtt(m) / 2 + B x recv_1 / up(head); a hop m -> m'
  (b's lead to b+1's): *direct* = trip(m, m') / 2 + B / up(m), possible when the trip is known and ring::fits(S, r, W, recv_b+1,
  kbit(m)) (an unknown uplink fits: 17.9c), *via head* = rtt(m) / 2 + rtt(m') / 2 + B / up(m) + B x recv_b+1 / up(head); the
  hop is direct when possible and not dearer than via head (CH-I10), else via head (all or nothing a hop: 17.9c);
  out(m) (the last lead) = rtt(m) / 2 + B / up(m); **step** = f + t + in(L_1) + compute(L_1) + the sum over b = 2..N of
  (hop(L_b-1, L_b) + compute(L_b)) + out(L_N); **between words** = step / w; **transfer** (start = 1 and P > 0: the prompt
  through the chain, pipelined: the slowest link counts) = the largest of P x W x 32 x recv_1 / up(head), every hop's P x W x
  32 x recv_b+1 / up(its sender: L_b when direct, the head when via head) and P x W x 32 / up(L_N); **objective** = transfer +
  G / w x step at a conversation's start, the step alone between answers.
- **The graph's nodes:** a block's 16 best candidates by compute(m) + rtt(m) / 2 (ties by key; 03.8's view gives 32: K = 16,
  section 8), the rest left out. A block with no node: no chain (`NO CANDIDATE b%d`; the head's PAUSED is 04.10's).
- **The DP (k-best, section 8):** over the blocks in order, each node keeps its 32 best partial chains, ordered by (dup, below,
  step so far, the keys from block 1 on), where dup counts leads whose key leads an earlier block too (section 8 (3): never a
  key twice while another candidate exists) and below counts leads whose up(m) is under uplink_mbps x 1,000 (0: none; an
  unknown uplink is 1,000 kbit/s); the last block's partials, completed by out(L_N), f and t, are the chains; the 32 best are
  kept (the list), then ordered by (dup, below, objective, keys). Costs within 1e-9 x the larger are equal (ties by key order).
  Named: the transfer re-ranks the 32 best steps only.
- **The networks (section 8 (1), (2)):** the DP runs twice: *restricted* (no edge between adjacent blocks' candidates of one
  network, "" never one network, unless both are own) and *full*. The restricted list is taken unless it is empty or its first
  chain's objective exceeds 1.15 x the full list's first; then the full list, and for each adjacent pair of its first chain's
  leads of one network (not both own): `ADJACENT b%d-b%d: one network (no other within 15%)`.
- **The choice, in this order** (decided while writing, delegated: L-I1 is an invariant, so the budget comes before every
  preference but a key twice): (1) the chains of the list with the least dup; (2) of them, those within the budget x 1.1
  (between words; the budget is budget_ms, else 150 with the ring on and 250 with it off: **one budget for every chain of a
  choice**, so a faster chain never ranks behind a slower one by its shape; section 8's "150 when every inner hop is direct"
  read as the ring's budget, A1's), none within: all of (1), and `NO CHAIN within the budget: best %.1f ms between words
  (SLOW)` (the best of (1)); (3) of them, the least below; (4) of them, within 1.15 x their best objective, those whose leads
  span the most networks (own leads each count as one of their own: "own devices exempt"); (5) of them, within (1 + band) x
  their best objective, one drawn at random weighted by 1 / objective (decision 86; band 0, or one chain: the first by
  objective and keys). The tier's bar (plan 05) is a named hook here, not built.
- **The followers (section 8 (3))**, block by block after the leads: up to w_b - 1 from the block's nodes but its lead, scored
  compute(m) + the cost of its input (block 1: in(m); else the hop from L_b-1 to m by the hop rule); avoided networks: the
  leads' of b-1, b and b+1 (an own candidate is never avoided); each pick: the best score among the candidates whose key holds
  no place in the chain yet (all, if none); of them, an unavoided one within 1.15 x that best first, else that best.
- **model "r148"** (CS1, round 148's chainsim): no networks, no budget, no band, no followers (recv 1), no via head (an unknown
  trip is no edge), no key-twice rule, and a hop between one key's candidates of adjacent blocks costs 0 (one device going on
  with the next layers: chainsim's member computing a run of units). chainsim's graph maps to it with a block a unit, a member a
  candidate of each unit it holds, its compute that unit's step_cost, rows 1 and W = 1,024 (W x 32 = its 4,096-byte row).
- **The 20% rule's test** (section 8's re-planning, m5): `move_pays(cur_pred, cur_meas, new_pred, words_left, w, move_ms)`:
  true when new_pred <= 0.8 x cur_pred AND (cur_meas - new_pred x cur_meas / cur_pred) x words_left / w > move_ms (cur_meas
  0: cur_pred; both predictions by this model on the same r). Piece d calls it.
- **`mt-block choose <graph.json>`** (no model, no network): prints `CHOOSE: N blocks, K nodes a block at most 16, model
  full|r148`, then the ADJACENT and NO CHAIN lines when said, then `CHOSEN: step %.4f ms, between words %.4f ms (budget %.0f
  ms: within|SLOW), objective %.4f ms; leads b1:KEY,...; hops 1->2 direct|via head,...; followers b1:KEY+KEY,...; networks
  %d`; with "expect": `EXPECT ok` or `EXPECT WRONG (...)` (leads equal, step within 1e-6 x it, the ADJACENT pairs equal).
  Exit 0 chosen (and EXPECT ok), 1 no chain or EXPECT WRONG, 2 the file refused.
- **Failure cases:** a block with no node (no chain: the head's PAUSED, 04.10); every node of a block of one network with its
  neighbours' (the full graph's chain, ADJACENT: never "no chain": 04.6's trap); every chain outside the budget (the best
  runs, SLOW); no trip known between two blocks (every hop via head); a key in two blocks with no other candidate (taken,
  dup 1); an unreadable file (exit 2).
- **Invariants:** **CH-I45** the chooser's chain is the least by (dup, below, objective) among the kept chains that pass the
  budget, but for the networks' 15% and the band's draw; **CH-I46** no chain is chosen whose between-words time exceeds its
  budget by more than 10% while a kept chain within it exists (L-I1); CH-I23 for the leads (the restricted DP) and the
  followers (preferred within 15%).
- **Tests:** the selftest's line `choose: 5 fixed graphs as expected (...); the 20% rule ok` (G1 the cost by hand, a direct
  hop and a cheaper via head; G2 the feasibility line; G3 adjacency within 15%, ADJACENT past it, own exempt; G4 the leads'
  networks and the budget, NO CHAIN; G5 the prompt's transfer, uplink_mbps, a key twice, the band's draw); CS1 (piece e).

### 19.3 The head's inputs and its chain at the start (piece b; specified 18 Nov 2026 before its code)
- **With the economy's protocol (economy-protocol-spec 6.1; noted in round 588):** MT_BLOCK_MODE gives the mode.
- **The switch (decided, delegated, as 17.9b's MT_BLOCK_RING):** NEW MT_BLOCK_CHOOSE=1 (a lab switch, named) makes the head
  choose its chain at the start by 19.2; **until CS2-CS8 pass, the default stays today's** (each block's first member given
  leads, I8's order is the given order), so every earlier case runs exactly as on v2.85; the default flips in the round
  that passes them. The other knobs, each named: MT_BLOCK_BUDGET_MS (0 or unset: 150 with the ring on, 250 in the star),
  MT_BLOCK_CHOOSE_BAND (0.05), MT_BLOCK_UPLINK_MBPS (07.16's uplink_mbps: 0, none), MT_BLOCK_UNAVAILABLE_MS (unset: none;
  04.12's numbers set it: set, and the chosen chain's predicted time between words above it, the answer ends before step 0:
  `END: no chain within MT_BLOCK_UNAVAILABLE_MS (%.0f ms): best %.1f ms between words: the model is not available at this
  speed (chain-spec 19.3)`).
- **When:** once, after every block's start (every member given greeted or failed: start_block), before step 0's policy (so
  I21's checker draw and the ring's CHAIN see the new order), any N >= 1.
- **The graph the head makes** (CH-I13: its own measures; claims only as hints that rank, never run): a node for every
  FOLLOWING member of every block that proved its key (its key's hex, its Cand's network and own, its HELLO_OK's t1 and t512,
  its HELLO_OK round trip as rtt, its uplink: NEW test switch MT_BLOCK_TEST_UPLINK_KBIT's entry `@<port>:<kbit>` (the member
  at that port, as if measured; the entries `b:kbit` stay 17.9c's, a hop's), else unknown); a block's want = its FOLLOWING
  members (every one receives on a direct hop); the trips: field 12 of each member's card (read_cards, NEW Cand::next_rtt:
  key -> ms, a hint, up to 8) between b's member and b+1's; the head: its uplink unknown (1,000 kbit/s), its front and tail 0
  (named: the same for every chain; the between-words figure leaves them out until piece d measures the step); rows 1 +
  MT_BLOCK_MTP (a number; "auto" counts 0 here), words 1, the prompt's tokens, n_gen, start 1, steps_s 1, ring as
  MT_BLOCK_RING, the seed from the system's random source. A node's tie-break is its place in the block's given order
  (NEW Node::ord, before the key), so equal members keep today's lead.
- **The card's field 12, the member's side (the lab's stand-in for its own measures):** NEW test switch
  MT_BLOCK_TEST_NEXT=`KEY64:ms[,KEY64:ms...]` (at most 8) writes field 12 into the member's card (MT_BLOCK_CARD_OUT): each
  entry its key (32 bytes) and the trip (u16 ms, at most 65,535). In the network a member measures them itself (owed:
  directory-spec 5c's next-block half, 04.7's layout).
- **What the head does with the choice:** each block's order becomes: the chosen lead, its followers in the chosen order,
  then every other member in its old order (I8's order: the lead first, its first follower the warm one); nothing is
  joined or released here (the policy's WANT, D1 and PRESSURE are unchanged). Lines in the events file (block 1's), after
  the chooser's own ADJACENT and NO CHAIN lines: `CHOOSE: step %.1f ms predicted (rows %.0f, the prompt %d), between words
  %.1f ms (budget %.0f ms: within|SLOW), leads b1:%s (port %d),...; hops 1->2 direct|via head,... (a direct hop goes direct
  when its link is up: section 2); networks %d (chain-spec 19.3)`. Every hop starts via head (section 2); hop_up moves it
  direct as before. No chain (a block with no node): `CHOOSE: no chain (%s): the given order stands`.
- **Owed to mt-node (named, not built: the head's node is not changed here):** "a hop with a measured trip over 40 ms sends
  the head to the neighbouring regions' cards first" needs the head's node to search another region (directory-spec 5.1,
  03.5) on mt-block's word: a control line `dir region next` or the like. Until then the head's view is its node's as today.
  **Built since:** mt-node's half in v9.5n (directory-spec 5.1b), mt-block's half in v2.122 (19.3b below).
- **19.3b The region step, mt-block's half (open item B.48 (a); directory-spec 5.1b's "What mt-block does"; specified 19 Nov
  2026 before its code):**
  - *When:* the head has MT_BLOCK_NODE_CTL (its node's control port, as 05.3's `meter`) and MT_BLOCK_CARDS (the region's cards
    come as any card). Between steps (block 1's policy, every 4th step from step 4: the measures need a few answers), each hop's
    measured trip: with one block, the head to block 1's lead (half its greeting's round trip); a direct hop of the ring, the
    median of the last 8 of the receiving lead's hop delays (22.4's measure); a hop via head, the two leads' half round trips
    added. A trip over MT_BLOCK_REGION_MS (40 ms: the core plan's figure; a lab switch, named, 0 asks at the first look) asks
    a region step for the blocks at both ends of that hop (with one block, block 1).
  - *The asking (never in the step's path):* each block's step runs in a thread of its own: `dir region next MODEL FIRST LAST`
    (the block's identity, its first and last layer) on the control port, one connection a line, its one-line answer read
    within 3 s; `ok step S regions A[,B]`: then `dir region status MODEL FIRST LAST` once a second until `state=done` (at most
    75 s: the node ends a step at 60 s); `busy:`: asked again at the next look 30 s later; `none:` (every step searched): this
    block asks no more in this conversation; `bad:` or no answer: said once, this block asks no more. A block asks again only
    after its last step is done and 60 s have passed, and only while a hop at its ends is still over the figure.
  - *The new cards:* the keys of the block's cards held when the step began are kept; at `done` the cards held then and not
    before are the step's; at the block's next policy the head joins at most 2 of them as followers (D1's room rule: only
    with room 2 and no pressure; a key in use or excluded is not joined), each measured at its greeting (I23) and by its
    answers; the chooser (MT_BLOCK_CHOOSE=1) prices them at its next re-plan between answers (19.5: its graph is the
    FOLLOWING members), and 22.4's slow rule may promote a faster follower without it.
  - *Lines (block 1's events):* `REGION b%d step %d: its hop at %.1f ms is over %.0f ms: the node is asked for the next
    regions' cards (directory-spec 5.1b)` (the node's answer comes later, in the thread); `REGION b%d: step %d (regions %s)
    done: %d taken, %d found, %d new card holders to measure (chain-spec 19.3b)`; `REGION b%d: step %d did not end within 75
    s: asked again later (chain-spec 19.3b)`; `REGION b%d: no more steps: <the node's answer> (chain-spec 19.3b)` once.
  - *Named:* the head's one-way trips are halves of round trips (a path's two ways may differ); a region card's member that
    the policy never joins (no room) is not priced; the step's cards are told apart by the time they came, not by a mark (the
    status line counts them, the folder does not say which are a region's).
    *(Round 421, open item G.20 (i).)* *The halves, not a fault:* a path's one-way time cannot be measured without the two
    ends' clocks set to each other, and no device sets its clock by another's here; half the round trip is the estimate every
    clockless measure takes (NTP's own), and the trigger only compares it with 40 ms, so a path whose two ways differ is judged
    by their mean, the cost a step of the star or a hop via head pays anyway (both ways are travelled). Where a one-way figure
    is measured it is used: a direct hop's receiving lead's own hop delays (22.4's), as above. *Not priced, named with its
    reason:* the chooser (19.5) prices FOLLOWING members only, by their measured answers and greetings: a card's figures are a
    member's own claims, a hint that ranks (CH-I13), never a price. A region card's holder the policy does not join stays in the
    block's candidates and is joined as any candidate when the block wants a member or has room (the step's first two at once,
    D1's room rule); probing every holder a step brings would cost each a greeting and a place's wait for a measure the
    hop's trigger does not need.
  - *Failure cases:* no MT_BLOCK_NODE_CTL (nothing asked); the node down (no answer: said once, no more); a step that never
  reaches done (75 s: given up, asked again later); a card of the step that fails its checks (not taken: read_cards' rules).
  - **CH-I72:** the region step never delays a step: no node line is sent or read in the step loop's thread.
  - *Tests:* the selftest's line (the answers read: ok's step and regions, busy, none, bad; the status line's state and
    counts); the suite's RG1 (a fake one-block chain, a stand-in control port written in the suite that answers `ok step 1
    regions 3,5` then `searching` twice then `done` with taken=2, MT_BLOCK_REGION_MS=0, MT_BLOCK_NODE_CTL its port: the REGION
    lines, the lines the stand-in got in order, the text the reference's).
  - *As built (19 Nov 2026: mt-block v2.122 (open item B.48), llama.cpp-mt-r278b\mt-block-rB48.exe by experiments\rB48-build.ps1;
    tools\mt-block\patches\rB48-region.py, rB48-suite.py (RG1, its RegionNode stand-in); its tests owed):* NEW
    `region_next_read`, `region_status_read` (pure), `node_ctl_ask` (one line, its first answer line, 3 s), `RegionJob`,
    `region_run` (the detached thread); run_head's `RegionBlk` a block (`rg`), `rg_ctl`, `rg_ms`, `region_tick` (from block 1's
    policy) and the fresh joins (each block's policy, after D1's room is read). With one block the hop is the head's to block
    1 (its lead's half round trip). Named: a step's thread may outlive its answer (it touches only its job; detached).
- **Failure cases:** no card or no field 12 (no trips: every hop priced via head); a member whose key is not proved yet (not
  a node); a block whose members all failed (start_block's END as today); MT_BLOCK_UNAVAILABLE_MS set and every chain slower
  (the END line above); a bad entry of a test switch (ignored, said once).
- **Invariants:** CH-I13 (the chain's first step runs on the head's own measures: every hop via head until CHAIN_OK measured
  its link); **CH-I47** with MT_BLOCK_CHOOSE unset the head's order and lines are v2.85's.
- **Tests:** the selftest's line `(plan 04.6, its second piece): the head's graph from three members and a card's field 12
  (the lead by the chooser, the given order on a tie, the trips from field 12, @port's uplink) ok; field 12 written and read
  back ok`; CS2-CS8 (piece e).

### 19.3c The start with no member given (round 450; block-layer-spec 7z's `choose`, HS-O1; specified 27 Nov 2026 before its code)
- **When:** head-serve's open with `choose` (block-layer-spec 7z), for each block whose list of given members is empty; the head's
  MT_BLOCK_CARDS is its node's view, and its cards within the open's reach are the only candidates (HS-I23). `mt-block head` always has
  a member a block (chain_parse refuses an empty group: CH-I103); a block with members given starts as before.
- **Where:** start_block, at the first turn (the joins read its words: 7z's `ready` before them), block by block in order.
- **The steps:**
  1. read_cards (its own pace, MT_BLOCK_CARDS_POLL_MS): every card of the block within the reach is a candidate (its address the route's,
     else field 11; its expected key the card's; its class, 7z);
  2. the I/O loop probes them (J8: 8 at once; a probe takes no place, I20); the start waits until each is verified or its probe failed,
     3 s at most after the first candidate was seen;
  3. while fewer than W = max(1, MT_BLOCK_WANT) members are joined or joining, the best candidate is joined, by join_best's order: a
     probed one by its expected answer time (t1 and the round trip), else after every probed one by its order; a relayed route after
     every direct one; never one in use, kept out by a fault, its card out of time, or refused by the line (21.4 (1a)); its reason
     `chosen at the start from its card (its reach: C; chain-spec 19.3c)`;
  4. a join that fails (no connection, another key than its card's, another model, a full or refusing member, no greeting in time) ends
     GONE with its exclusion (gone()'s codes: I19's doubling, this conversation, a full member's 10 s) and the next is joined at once
     (a spare), within the same start;
  5. the start ends when W are FOLLOWING, or when nothing is pending, one or more is FOLLOWING and no candidate may be joined now: the
     block starts with them (the policy joins the rest to WANT, D1);
  6. none FOLLOWING and none that may be joined now (an empty folder; every candidate tried and kept out: a full or busy member for its
     10 s or the seconds it said, another key or model for the conversation): the folder is read again (MT_BLOCK_CARDS_POLL_MS) and a
     candidate whose exclusion ended is joined again by step 3, within A3's wait (MT_BLOCK_WAIT_S, 60 s) from the block's start, said
     once (`CHOOSE b<k>: no card within this conversation's reach (R) that may be joined now (N within it): the folder read again for
     S s more (chain-spec 19.3c)`); past it `END: no member could be joined at the start for layers a-b (chain-spec 19.3c: N candidates
     within the reach R, T joins tried)`.
  A3's doubling with its jitter and the door's again (round 262's 0.5 s) stay the given members': a card's candidates are retried at
  their own exclusion's end, and have spares.
- **Then:** 19.3's choice over every block's FOLLOWING members (head-serve's `choose` turns it on as MT_BLOCK_CHOOSE=1 does: there is no
  given order to keep), and 19.5's re-plan before each later turn. A head with members given and no `choose` keeps MT_BLOCK_CHOOSE's
  rule (CH-I47).
- **Failure cases:** no card within the reach (the wait, then END: `end` failed `no_chain`); a card whose member is gone, lies about its
  key or model, is full or refuses (its join GONE, the next taken); every candidate busy (each again at its exclusion's end, within
  A3's wait, then END); a block of a chain with
  none while another has some (the END of that block: the whole start fails, every member told goodbye: a half-filled chain is never
  served); a kind-2 card whose proof waits (not a candidate until checked: read_cards' CARD-I2); the head's stop or close during the
  start (`END: the conversation was stopped or closed before its chain was up`).
- **Invariants:** **CH-I101** a block with no member given joins only candidates of its cards within the reach, each used only once its
  greeting proves its card's key (I23); **CH-I102** a failed join is replaced by the next candidate within the same start: the start
  ends with no member only when no candidate within the reach was left to try within A3's wait; **CH-I103** a block with members given
  starts as v2.162 does, and `mt-block head` refuses an empty group as before.
- **Named:** the probes' 3 s (a slow line's candidate may be priced by its order only); a candidate whose probe said it has no free
  place is tried in its turn (its refusal costs one greeting); W are joined at once, not one after the other (the start's time is one
  greeting's, not W); the slices are the open's under head-serve (26.7's choice of slices is `mt-block head`'s, not built for head-serve).
- **Tests:** block-layer-spec 7z's HC1-HC12 (tools\mt-block\suite\test_choose.py) and the selftest's line `(round 450)`.
- **As built and run (rounds 450-452; block-layer-spec 7z's as-built line holds the names):** start_block's steps 1-6 for a block with no
  member given, start_pick (join_best's order over the cards' candidates within the reach), read_cards and join_best moved before it
  unchanged; run 4 on mt-block v2.165: HC4 (a refused candidate replaced at once by the spare), HC5 (no card within the reach: the
  END after MT_BLOCK_WAIT_S), HC6 (a card that comes during the wait taken), HC7 (a half-filled chain refused whole), HC12 (a card whose
  member is gone: tried, failed, the block started with the other) as block-layer-spec 7z says; the regression of the moved code's cases
  (DC1, DC2, DC4, UN3b, UN3d, CS2, CS5, RG1) on the same binary: 8 of 8, and test_head_serve.py's HS1, HS2, HS8, HS27 8 of 8.

### 19.3d The head's own step and the demotion in the chooser (round 462; open items G.14 (e), G.15 (b), G.20 (b); specified 28 Nov 2026 before its code)
- **What was wrong:** the chooser's graph (19.2) has the head's own front and tail time (`front_ms`, `tail_ms`: 26.2's graph file reads
  them), but the head's own graphs (19.3's choice, 19.5's re-plan) left both 0: every predicted step and between-words figure was the
  members' part alone. And the chooser read no demotion: a lead it chose with a pending restart, a route through a relay or a flap in the
  last 7 days (demote_why) was moved by lead_demote at step 0 to its first follower that was not, so the chain that served was not the
  one chosen and priced (open items G.14 (e), G.15 (b), G.20 (b)).
- **The head's own step:** every chain of one head carries the same head (the asking device: decision 101), so its own time moves no
  ranking between two chains; it moves the budget's verdict (L-I1's filter at 1.1 x the budget: within or SLOW), the between-words
  figure the lines and the program read, MT_BLOCK_UNAVAILABLE_MS's END, and 19.5's 20% rule (a gain on the members' part is a smaller
  part of the whole step). Measured:
  - *at the start (19.3, and 19.3c's start under choose):* after the joins, before the choice, one pass of the chooser's rows (1 +
    MT_BLOCK_MTP's number, at most 8) through the head's front, its tail (when it has one) and its heads, on the warm-up's made-up words
    (the same seed), every context cleared after (as the warm-up's: P1); its time is the graph's `front_ms` (`tail_ms` 0: one figure,
    the head's whole own step). With MT_BLOCK_HEAD_WARM=0 (no warm-up: a lab switch) no pass and 0, as before.
  - *at a re-plan (19.5):* the median of the answer's last 8 steps' own time (plan 05.5's measure: the front at the send, the tail,
    heads and guesser at the resolve), now kept for every head (before, only with a tier); none yet: the start's.
  - Its line: the CHOOSE and REPLAN lines end with `; the head's own %.1f ms a step (chain-spec 19.3d)` before their section's mark.
- **The demotion:** a member that lead_demote would move at step 0 (demote_why: a restart pending on its device, its route through a
  relay, a flap in the last 7 days; with the lab switch MT_BLOCK_LINE_LEAD=1 also line_may_lead's refusal) is no lead in the chooser
  while its block has a candidate that is not: the DP's leads of that block are the others; it stays a candidate for that block's
  followers (19.2's rule over the whole block). Every candidate of the block demoted, or none: as before. So the chain chosen is the one
  that leads at step 0, and lead_demote finds nothing to move unless something changed between the choice and the step (said as
  before). The same rule at a re-plan (19.5): a lead demoted since the start is no lead in the new choice.
  - *The relay (G.20 (b)):* a route through a relay is one of demote_why's reasons, so the chooser now keeps a relayed member from a
    lead while a direct one may lead, as the step-0 demotion did; its measured round trip already priced the relay's path. The tier's
    order (tiers-fairness-spec 8) still ranks a relayed candidate as any: named for the tiers' stage B (a relayed candidate after the
    direct ones of its group, the hop's last resort: directory-spec 10.7), that spec being another lane's file; no tier is served before
    stage B (block-layer-spec 7z refuses `tier`).
  - *The line (G.15 (b)):* by decision 138 a metered line never costs the lead (MT_BLOCK_LINE_LEAD off by default), so the chooser's
    reading no line is that decision, not a fault; with the lab switch on, line_may_lead joins the demotion's rule above.
- **Failure cases:** no warm-up (the start's own step 0, said as 0.0); every candidate of a block demoted (the fastest leads; lead_demote
  "leads on" as before); a demotion that comes after the choice (a pending restart read later): lead_demote at its step as before.
- **Invariants:** **CH-I104** when a block has a candidate that is not demoted, the chooser's lead of that block is not demoted (the
  chain chosen is the chain that leads at step 0); **CH-I105** the head's own step is in every chain's predicted step and between-words
  figure of one head, alike, and changes no order between two of its chains; **CH-I48** and **CH-I80** stand (without the chooser no
  pass is made and nothing changes).
- **Tests:** the selftest's line `(round 462)`: a block of a fast demoted node and a slower one: the slower leads, the fast follows; both
  demoted: the fast leads; a graph's front_ms added to its chosen step and between-words, its choice the same as with 0. The suite
  (test_choose.py): HC21 under `choose` (reach mine), this device's member A fast with MT_BLOCK_TEST_RESTART_PENDING=1 and the own member
  B slower: the CHOOSE line's lead B, no LEAD line of a demotion at step 0, the text the reference; HC22 the CHOOSE line's head's own
  figure above 0 on the mini's CPU head, the REPLAN line before turn 2 carrying it too.
- **As built and run (round 462, 28 Nov 2026; tools\mt-block\patches\r462-spec.py, r462-block.py; test_choose.py HC21, HC22; NEW
  experiments\r462-regress.py):** mt-block v2.168 (llama.cpp-mt-r278b\mt-block-r462.exe, SHA-256
  0C2F8833B25D2C19A2CBBB2C1891DD7CB750E2FA64147C820E046537B11E3366): its selftest's line ok; HC21, HC22, HC1 and HC14 4 of 4 (results\r460-r479\
  r462\run1: the own member B led where v2.167 chose the faster A and moved it at step 0; the head's own 43.0 ms in CHOOSE and 40.2 ms in
  REPLAN; HC1's real members' answer the plain head's, so the start's pass moves no number); run_suite.py CS1-CS8b, UN3b, UN3d 15 of 15 (CS2's
  prediction 1251.6 ms against 1245.3 ms measured). Its cost, named: one pass of the chooser's rows through the head's own layers before the
  first step (about 40 ms on the mini's CPU head). Seen: HC21's chain, its lead now the slower member and the head's 43 ms added, said SLOW
  against the budget's 1.1 x 250 ms: the verdict is the whole step's.

### 19.4 The turns (piece c; specified 18 Nov 2026 before its code)
- **First, piece b's fault (19.9):** the choice reads the candidates file and the cards (read_cands) in place of the cards
  alone, so a lab member's `@tag` is its network when the chain is chosen.
- **The file:** NEW `MT_BLOCK_TURNS_FILE=<path>`: the user's next turns, one a line, each a JSON string (`"..."`, with the
  escapes \" \\ \/ \b \f \n \r \t and \uXXXX, a pair of them for one character above U+FFFF; written as UTF-8); blank lines
  skipped; at most 64 turns, each at most 64 KB. A line that is no JSON string, or past the bounds: refused at the start
  (`HEAD: MT_BLOCK_TURNS_FILE line %d: %s: refused at the start (chain-spec 19.4)`, exit 1). The first turn stays the head's
  prompt (its fixed test text, or MT_BLOCK_PROMPT_FILE's): the file holds the turns after it. Without the file nothing changes
  (the default run's text, lines and journal are v2.86's: 04.6's trap).
- **Refused with the file, at the start (each its line; named, not built here):** MT_BLOCK_WRITER and MT_BLOCK_PIPE >= 2 (a
  flight), MT_BLOCK_FORCE, MT_BLOCK_EXAM (> 0), MT_BLOCK_JOURNAL and MT_BLOCK_RESUME (a journal's S lines carry no turn's
  words: its replay would send the wrong rows), MT_BLOCK_PREFIX_FILE.
- **A turn:** when an answer ends (its end word, or n_gen words: the answer's own end) and a turn is left, the head does not
  end: the next step's rows are the answer's last word t when it was not fed yet (t itself the end word, or the n_gen-th
  word), then the turn's words: the tokens of `"\n<|im_start|>user\n" + turn + "<|im_end|>\n<|im_start|>assistant\n<think>
  \n\n</think>\n\n"` when the answer ended on an end word, `"<|im_end|>\n<|im_start|>user\n" + ...` after n_gen words (the
  chat template closes the answer); when the end word was a kept guess (fed already), the new step starts after it, without
  t. That step is a prompt step (no guesses; its last row's word is the new answer's first; with MTP every row's state fed
  as at step 0) at the conversation's next position, sent to the same sessions (the members keep their state: no prompt
  again), cut in messages of at most 512 rows as every step. `TURN %zu: %d words of the user's turn after %d positions (the
  text from character %zu) (chain-spec 19.4)`; n_gen counts each answer's words again from 0; the answers are written one
  after the other in the out file's TEXT (each turn's start in its TURN line), its TOKENS every word after the first prompt
  (the turns' words among them). `MT_BLOCK_TURN_GAP_MS` (0) waits before a turn's step (the head's PING keeps the sessions).
- **The turn's words are plain text (round 382, HS-O4; block-layer-spec 7z holds the rule):** the turn's tokens above are
  read by its pieces: the template's words (`<|im_start|>`, `<|im_end|>`, `<think>`, `</think>`) as the vocabulary's special
  words, the turn's text as plain words (parse_special off, cut inside any user-defined word's text it holds), the
  template's plain parts read with the text beside them as before. A turn that holds no special word's text gets the words
  it got before (HS-I14); a typed marker never becomes the template's word (HS-I15). The first turn the same, unless the lab
  switch MT_BLOCK_PROMPT_MARKS=1 reads MT_BLOCK_PROMPT_FILE's text with its markers (v2.141's reading).
- **Between turns nothing is said goodbye:** the answer's end (its last votes waited for, BYE to members owing nothing) is
  the conversation's last answer's only. A vote that outvotes a step after the first turn was added cannot be redone (the
  record holds no turn's words): `END: an outvote after a new turn: its redo is not built (chain-spec 19.4): the words from
  step %d on are not trusted; the conversation ends here`; likewise a chain replay (`END: a chain replay after a new turn is
  not built (chain-spec 19.4): the conversation ends here`). Named: piece d's re-planning and a later piece make the record
  carry turns. (Lifted by 23.4, mt-block v2.105: the record carries turns, both END lines removed.)
- **Failure cases:** a turn that does not fit the context (`END: turn %zu does not fit the context (%d positions): the
  conversation ends here (chain-spec 19.4)`, I16's way); a turn that does not read into words (END, said); an outvote or a
  chain replay after a turn (the END lines above); a bad file (refused at the start).
- **Invariants:** **CH-I48** without MT_BLOCK_TURNS_FILE the head's steps, lines and text are v2.86's; **CH-I49** a turn's
  step goes to the same sessions at the next position: no member is asked to hold a position twice, and no row of an earlier
  turn is sent again.
- **Tests:** the selftest's line `(plan 04.6, its third piece): the turns file read (the escapes, a surrogate pair, a bad
  line and the bounds refused) ok; a turn's text after an end word, after n_gen and after a kept guess ok`; CS3 (piece e).

### 19.5 Re-planning between answers (piece d; specified 18 Nov 2026 before its code)
- **When:** with MT_BLOCK_CHOOSE=1, at every turn (19.4) before its step is sent: the chooser runs again (section 8's
  re-planning; mid-answer only replacements, I7's promotions and a hop's move: CH-I14).
- **Its graph, on fresh measures (CH-I13):** the nodes are the chain's members now (every FOLLOWING member of every block
  that proved its key: the leads and their followers); each one's compute is its measured answer time less its round trip
  (Cand::speed - rtt, at least 0) when the head has measured it, else its HELLO_OK's t1 (t512 at least that); its round trip
  the head's HELLO_OK measure; the uplink of each block's current lead the hop's measure (17.9c's ring_kbit), MT_BLOCK_TEST_UPLINK_KBIT's
  `@port` above it; the trips: field 12's hints as at the start, and between two current leads of a direct hop its measured
  hop time (RECV - REPORT, the median of the last 16) twice (named: wire time included, a little above the round trip); rows the
  answer's mean rows a step, words its measured words a step (its words / its steps, at least 1), no prompt (start 0: the
  step alone is the objective).
- **The rule (m5):** cur_pred = the current chain's step on the same graph (`choose::eval_chain`: the DP's formula on the
  current leads), cur_meas = the answer's median step; the new chain is the chooser's; it is taken only when its leads differ
  and move_pays(cur_pred, cur_meas, new_pred, n_gen, words, move_ms) holds, move_ms = 0: **piece d moves only among the chain's
  members** (a follower holds the conversation's input log and computes every step: promoting it feeds nothing). A candidate
  that is no member yet joins as a follower by the policy's spare rule (I7) as before, and the next turn's re-plan may then
  choose it (named: joining and feeding new members for a move, with its cost, is not built here).
- **The move:** each block's order becomes the new lead, its followers, the rest (piece b's reorder), between two answers; a
  lead's change then goes the way an I7 promotion goes (the star's next step, or the ring's CHAIN e+1 and TAKE by
  ring_lead_check). The demoted lead stays a follower (named, a departure from section 8's "the old ones get BYE": it is a
  healthy member of the block; the policy's WANT releases spares as always).
- **Lines:** `REPLAN before turn %zu: the chain's step %.1f ms predicted, %.1f measured (rows %.1f, words %.2f a step), the
  best %.1f ms (leads %s): %s (chain-spec 19.5)` with `the same chain`, `moved (the 20% rule holds)` or `kept (the 20% rule:
  not 20% faster, or no gain over the next answer)`; `REPLAN before turn %zu: no chain (%s): kept`. Since round 462 (19.3d) both
  steps carry the head's own step and the line says it (`; the head's own %.1f ms a step`), and a demoted member is no lead in it.
- **Failure cases:** no measured step in the answer (cur_meas = cur_pred); the current chain has no edge in the graph
  (cur_pred unknown: kept, said); a block whose members all left (no node: no chain, kept, the policy's EMERGENCY as before).
- **Invariants:** CH-I14 (between answers only by the 20% rule; nothing moves mid-answer here); **CH-I50** a re-plan never
  changes a block's members, only its order.
- **19.5b A re-plan that moves to a new member (round 978; open item G.11; DESIGN ONLY, no code).** Piece d moves among
  the chain's members (CH-I50). This is the move 19.5 names as not built: a lead that is **no member yet**.
  *States of a block in a move (the head's; a member sees a join and a feed as any follower does):* STAY (its lead is the
  new chain's); JOINING_NEW (the chosen device joined as a follower, its greeting awaited at most 10 s, I7's spare join);
  FEEDING_NEW (it is fed the conversation's input log of this block from the start: 23.6's replay to one session, or
  27.10's kept input when the oldest messages were spilled; it answers each fed message and its answers are compared
  with the used answers the head kept: I2 makes an honest one's equal); READY_NEW (it follows: it holds the session);
  MOVED (the block's order puts it first, 19.5's move; the old lead stays a follower). The person's answer never waits
  for it: every state before MOVED runs **between two answers and across the next answers as a follower's catch-up
  does**, the old chain serving every step until MOVED; MOVED happens only between two answers (CH-I14).
  *Messages:* none new. JOIN with the conversation's conv, the feed's STEPs (the head's own, mode A), ANSWERs, then 19.5's
  reorder. *The rule:* the graph of 19.5 with one more node a block at most: the best candidate of that block that is no
  member (19.3's chooser over its cards, measured or by its HELLO_OK's figures), priced with **move_ms = 27.7's R**
  (`replay_price_ms`: built, round 970; B' is then the blocks with a new lead) in `move_pays`; taken only when the 20%
  rule holds and the saving over the next answer exceeds R (LN-I7; the verdict's fourth answer is built and waits).
  One new member a block, one block a re-plan (the feed's line is the head's uplink: two feeds at once halve each).
  *Failure cases:* the new one refuses or does not greet in 10 s (the move dropped, the candidate kept out as a failed
  join is, the re-plan's next turn chooses again); lost while fed (dropped; no bar beyond I19's); its fed answer differs
  from the used one (a dispute as any follower's: I15, the third's wait; the move dropped); his next turn arrives while it
  is fed (the answer runs on the old chain; the feed goes on behind it as a follower's catch-up, its line share bound by
  the pacing of 21); the conversation is cut (23.5) while it is fed (the feed restarts from the cut's log, or is dropped
  when R now exceeds the saving); the head pauses (23.3: the new member is a candidate of the pause like any); the
  conversation ends (BYE). *Invariants:* **CH-I109 (round 978, design):** a step of an answer is never served by a member
  that has not answered every fed message of the conversation with the used answers' hashes. **CH-I110:** a move's
  feed never delays a step of the person's answer: it is sent only on the feed's own session and under the line's share
  a follower's catch-up has. **CH-I111:** a re-plan joins at most one new member a block and feeds one block at a time.
  CH-I50 is then piece d's alone ("a re-plan without a move to a new member never changes a block's members").
  *What it needs before its code:* the measure of a feed's real time against R on a real line (R's uplink is the
  head's `uplink_net_kbit`, the link lane's figure), and LN-M5 for a feed from the kept input; its cases CS3n1 to CS3n5
  (a move taken; R over the saving: kept; the new one lost while fed; a turn during the feed; a fed answer that
  differs) are named here and written with the code. **It changes which member computes the person's steps, never what
  is computed (I2): no quality rule stops it; its timing is what the measure is for.**
- **Tests:** the selftest's line `(plan 04.6, its fourth piece): the current chain's step on a graph (G1's B-D 86) ok; the
  re-plan's verdict (the same chain, moved, kept by the 20% rule) ok`; CS3 (piece e).

### 19.6 The suite (piece e; specified 18 Nov 2026 before its code)
- **Two test inputs the cases need (code, named test switches):** MT_BLOCK_TEST_UPLINK_KBIT gains `head:<kbit>` (the head's own
  uplink as if measured: on the loopback the unknown 1,000 kbit/s would price every copy at 65 ms and no prediction could be
  checked; the head's own measure is 04.8's and 04.9's); a candidates file's tag `@own` makes that candidate the asking
  person's own device in the lab (chain-spec 1's "the lab: the candidates' tag own"; its network stays the tag "own").
- **The cases** (fake members, the three blocks of CH_BLOCKS, MT_BLOCK_CHOOSE=1 and MT_BLOCK_CHOOSE_BAND=0 but CS1; every
  member's and the head's uplink 10,000,000 kbit/s by MT_BLOCK_TEST_UPLINK_KBIT unless the case sets them; the star unless said):
  - **CS1:** `tools\chain-sim\chainsim.py --dump-graphs <dir> --graphs 20 --members 200 --seed S` for S = 1, 2, 3 (60 graphs,
    model r148, each with its "expect"; the dump is the chain-sim owner's), then `mt-block choose` on each: PASS when every one
    says `EXPECT ok` (exit 0). Named: 60 graphs where the plan said 400 (chainsim's trials; the coordinator's command).
  - **CS2:** two members a block, each block's first given through a Relay with `delay 20`, every member's time 400 ms
    (MT_BLOCK_FAKE_MS=400,400, so the head's own time is small beside the prediction, which leaves it out), n_gen 32: the CHOOSE
    line names each block's second member; the median measured step (steps 1 on) within 20% of the CHOOSE line's prediction;
    the text a prefix of REF_FAKE_C3. Named: no card in CS2 (a card would make its real address a candidate beside the relay's);
    field 12's read is the selftest's. **From round 348 (decision 194 (1)):** the prefix is read without the TEXT line's own
    line end (the suite read "... Dienaugawas\n" against REF_FAKE_C3's "... Dienaugawas anything...": every 32-word text
    failed, CS2 never passed; zero_case's prefix already left it out); and each relay's `stat` after the run must show bytes
    both ways (the relays' line said at the `delay` command, before any member connected, reads conns 0 by its nature: it
    proves nothing about the run).
  - **CS3:** blocks 1 and 3 one member, block 2 two (the first given through a Relay, `delay 0`, time 40 ms; the second 45 ms);
    MT_BLOCK_PROMOTE=0 (no I7 promotion mid-answer); a turns file of one turn; n_gen 32 an answer. At step 5 of turn 1 the
    suite sets the relay's `delay 60`: a REPLAN line `moved`, naming block 2's second member, a TURN 2 line, exit 0. CS3b: the
    same with `delay 5`: a REPLAN line `the same chain` or `kept`, no `moved`.
  - **CS4:** one member a block, each through a Relay with `delay 50`, the star (budget 250): `NO CHAIN within the budget`, the
    CHOOSE line `SLOW`, exit 0, the answer complete (128 words or its end word).
  - **CS5:** one key file for block 1's member and block 2's first given member, a second member of block 2 with its own key:
    the CHOOSE line's block 2 lead is the second (a key twice avoided), exit 0, the text REF_FAKE_C3.
  - **CS6:** block 1's member and block 2's first @netA, block 2's second @netB with 44 ms (within 15%): block 2's lead the
    @netB one, no ADJACENT; with the @netB one at 70 ms: the @netA pair and `ADJACENT b1-b2`; with the pair tagged @own and
    the other at 70 ms: the pair, no ADJACENT line. Block 3's member @netC.
  - **CS7:** every block's first member @netA (40 ms); blocks 2 and 3 a second member, @netB and @netC, at 42 ms: the leads
    span three networks (`networks 3`); CS7b with them at 100 ms: the three @netA members lead, `ADJACENT b1-b2` and
    `ADJACENT b2-b3`.
  - **CS8:** block 1 two members of one time, the first at 2,000 kbit/s, the second at 20,000 (@port), a prompt of more than
    512 positions (MT_BLOCK_PROMPT_FILE): block 1's lead the second; CS8b with a 16-word prompt: the lead reported (either
    passes).
  - **FM's idle cells (45):** NEW moment `idle` in tools\mt-block\suite\fault_matrix.py: a turns file of one turn and
    MT_BLOCK_TURN_GAP_MS=2000; its reference is the same two-turn run without a fault (once a suite run), which also gives
    the turn's step K (the step after 0 with more than one row). killed: the lead killed by the suite when the TURN line is
    seen; cut: the relay paused then; frozen: the head's fault `pid@K:freeze` (the gap's end, named); slow: `slow:K+1:2000`
    (the turn's first message); bye: `bye:K` (after turn 1's last message). The rules as the other moments', against the
    idle reference's text.
- **Failure cases (of the cases):** a dump that writes no file (CS1 FAIL, "0 graphs"); a relay that does not start (the case
  fails, said).
- **Tests:** the selftest's line `(plan 04.6, its fifth piece): head:kbit and @port read from the test switch ok` and the cases
  above (written, not run).

### 19.9 As built (18 Nov 2026)
- **Piece a (mt-block v2.85 (plan 04.6), llama.cpp-mt-r278b\mt-block-r04-6a.exe by experiments\r04-6a-build.ps1,
  tools\mt-block\patches\r04-6a-choose.py; selftest ok):** 19.2 as written. NEW in the code: namespace `choose` (after
  namespace ring): `Node`, `Graph`, `ChainPlan` (the plan's, with `predicted_ms` the step and the other figures beside it),
  `Choice`, `up_of`, `rows_of`, `bits`, `compute`, `trip_of`, `eq`, `in_cost`, `hop`, `one_net`, `Part`, `keys_less`,
  `part_less`, `plan_less`, `nets_of`, `plan_of`, `dp`, `choose_chain`, `move_pays`, `graph_read`, `describe`,
  `expect_check`; `choose_cmd` and the command `choose` in main and its usage line. The selftest's line: `choose: 5 fixed
  graphs as expected (G1 the cost by hand and a cheaper via head ok, G2 the feasibility line ok, G3 adjacency within 15%,
  ADJACENT past it, own exempt ok, G4 the leads' networks, the budget and NO CHAIN ok, G5 the prompt's transfer,
  uplink_mbps, a key twice, the band's draw, r148 ok); the 20% rule ok`; `mt-block choose` on G1's file printed its CHOSEN
  line and `EXPECT ok` (exit 0), a file of "v": 2 was refused (exit 2). Decided while writing (delegated): (1) the plan's
  `choose_chain(EB, rows, prompt_rows, band, budget, rng)` over the head's Engines is piece b's wrapper; the chooser itself
  takes a Graph, so the head, the command and the selftest give it the same input; (2) one budget a choice (19.2's order);
  (3) with no chain within the budget the networks' and the band's rules still pick among all (the NO CHAIN line names the
  best between-words time); (4) an own pair of one network is exempt only when both are own; (5) "" is no network (no
  adjacency rule, each counts as its own); (6) a hold member's uplink and trips are not costed (it never delays a step,
  CH-I8): the followers' rule alone places them. Not verified: past the selftest (CS1-CS8 come with pieces b-e).
- **Piece b (mt-block v2.86 (plan 04.6, its second piece), llama.cpp-mt-r278b\mt-block-r04-6b.exe by
  experiments\r04-6b-build.ps1, tools\mt-block\patches\r04-6b-headstart.py; selftest ok):** 19.3 as written. NEW in the code:
  `choose::Node::ord` (the tie-break before the key in keys_less, the 16 best and the followers; "ord" in a graph file),
  `choose::next_field`, `next_parse`, `uplink_ports`, `HeadNode`, `head_graph`, `reorder`; `Cand::next_rtt` (read_cards reads
  field 12); the member's card writes field 12 from MT_BLOCK_TEST_NEXT (`CARD: MT_BLOCK_TEST_NEXT: %d entries ignored` once
  for bad entries); in run_head, with MT_BLOCK_CHOOSE=1, the choice before the step loop. The selftest's line: `the head's graph
  from three members and a card's field 12 (the lead by the chooser, the given order on a tie, the trips from field 12,
  @port's uplink) ok; field 12 written and read back ok`. Decided while writing (delegated): (1) the choice runs just before
  the step loop (after read_cards' definition, which the start's code precedes), so MT_BLOCK_MTP's automatic count (07.11)
  is taken from the given order's leads before the choice (named: with MT_BLOCK_CHOOSE=1 and MTP auto the count may be the
  other lead's); (2) the head's own uplink is unknown here (1,000 kbit/s for every chain alike); (3) MT_BLOCK_UNAVAILABLE_MS
  ends the answer before step 0 (`END: no chain within MT_BLOCK_UNAVAILABLE_MS ...`); (4) the band's draw takes its seed from
  the system's random source (a test sets MT_BLOCK_CHOOSE_BAND=0 for a fixed choice). Not verified: past the selftest (the
  head's path runs only in CS2-CS8, piece e). **A fault found after the build (named; the next piece's first edit):** the
  choice reads the card folder (read_cards) but not the candidates file, so a lab member's `@tag` (its network in the lab)
  reaches the chooser only when step 0's policy reads that file; with MT_BLOCK_CHOOSE=1 and tags only in the candidates file,
  every loopback member is network 127.0 and every adjacent pair is said ADJACENT. The fix: read_cands (which reads the cards
  too) in place of read_cards at the choice. With the switch off (the default) nothing is affected. (Fixed in piece c.)
- **Piece c (mt-block v2.87 (plan 04.6, its third piece), llama.cpp-mt-r278b\mt-block-r04-6c.exe by
  experiments\r04-6c-build.ps1, tools\mt-block\patches\r04-6c-turns.py; selftest ok):** 19.4 as written. Piece b's fault fixed
  first (read_cands at the choice). NEW in the code: namespace `turns` (`put_utf8`, `hex4`, `str`, `read`, `text`); in run_head
  `turns`, `turn_next`, `turn_n`, `turn_k`, `turn_gap_ms`, the file's read and its refusals after the prompt's line;
  `Flight::turn`; the resolve's `pstep` (the prompt's step or a turn's) in place of `k == 0` at the heads, GAP, the MTP feed and
  the rows kept; no guesses at a turn's step; the answer's end (votes, BYE) only after the last turn; the two END guards (an
  outvote, a chain replay after a turn); the turn itself before the loop's last break. The selftest's line: `the turns file
  read (the escapes, a surrogate pair, a bad line and the bounds refused) ok; a turn's text after an end word, after n_gen and
  after a kept guess ok`. Decided while writing (delegated): (1) the answers follow one another in TEXT with no separator,
  each turn's start given by its TURN line's character count; (2) the turns' words go into the TOKENS line's history; (3) a
  late outvote at a turn's end is not waited for (the next turn starts at once; such an outvote meets the END guard); (4)
  MT_BLOCK_TURN_GAP_MS sleeps on the step loop's thread (the blocks' I/O threads keep their PINGs). Not verified: past the
  selftest (CS3 runs it). Plan 07's anchor of the GAP line (07.1's round) follows its new text (`pstep` in place of `k == 0`).
- **Piece d (mt-block v2.88 (plan 04.6, its fourth piece), llama.cpp-mt-r278b\mt-block-r04-6d.exe by
  experiments\r04-6d-build.ps1, tools\mt-block\patches\r04-6d-replan.py; selftest ok):** 19.5 as written. NEW in the code:
  `choose::eval_chain`, `choose::replan_verdict`; in run_head `ans_dt`, `ans_rows` (each answer's step times and rows, a turn's
  and a replayed step left out), the lambda `replan` (before the step loop), called by the turn's code before its step when
  MT_BLOCK_CHOOSE=1, `gen_ans`. The selftest's line: `the current chain's step on a graph (G1's B-D 86) ok; the re-plan's
  verdict (the same chain, moved, kept by the 20% rule) ok`. Decided while writing (delegated): (1) the checker is never a
  node of the re-plan (it never leads, I21); (2) a member's compute is its measured answer time less its round trip (Cand::speed
  - rtt), the head's measure, else its HELLO_OK's t1; (3) the current leads' direct hop is priced by its measured hop time twice;
  (4) the band's draw takes the system's random source (MT_BLOCK_CHOOSE_BAND=0 for a fixed choice). Not verified: past the
  selftest (CS3 runs it).
- **Piece e (mt-block v2.89 (plan 04.6, its fifth piece), llama.cpp-mt-r278b\mt-block-r04-6e.exe by
  experiments\r04-6e-build.ps1; tools\mt-block\patches\r04-6e-tests.py (the code), r04-6e-suite.py (run_suite.py), r04-6e-fm.py
  (fault_matrix.py); selftest ok):** 19.6 as written. NEW in the code: `choose::head_uplink` ("head:kbit", used by the choice at
  the start and the re-plan), read_cands' `@own`. The selftest's line: `head:kbit and @port read from the test switch ok`.
  run_suite.py's NEW `cs_fast`, `cs_env`, `cs_choose`, `cs_member`, `cs_cands`, `cs3_run`, `cs6_run`, `cs7_run`, `cs8_run` and
  the cases CS1, CS2, CS3, CS3b, CS4, CS5, CS6, CS6b, CS6c, CS7, CS7b, CS8, CS8b; fault_matrix.py's moment `idle` (`_idle_env`,
  `_idle_ref`: 180 cells with `-Only FM`, 45 of them idle). py_compile and lint_names.py clean; written, not run. Decided while
  writing (delegated): (1) CS2 has no card (field 12's read is the selftest's); (2) CS3 turns I7's promotions off, so the
  re-plan, not a promotion, makes the move; (3) CS3b passes on "the same chain" or "kept"; (4) the idle cells' frozen fault is
  the head's at the turn's step (the gap's end); (5) the idle reference is run once a suite run and its text is the cells'
  reference. This is the binary every 04.6 case is meant to run on.
- **04.6's rest:** nothing of 19.2-19.6 is left unbuilt but what they name: the 40 ms region step (mt-node's, owed), the move
  to a new member with its feed (joins stay the policy's spare rule), a redo or a chain replay after a turn (ends the
  conversation), the journal and the writer, pipeline, FORCE, EXAM and PREFIX_FILE with turns (refused), the head's own uplink
  measure (04.8, 04.9), MT_BLOCK_CHOOSE on by default (after CS2-CS8 pass).

## 20. The asking device's part, exactly (04.7; specified 18 Nov 2026 before its code)
*Section 9 says what plan 04's round 04.7 builds; this section fixes what the code needs, piece by piece, each written here
before its code, each its own mt-block version with its selftest line. L is the model's last ordinary layer (last_layer(),
gguf_last_layer(): block_count - nextn_predict_layers - 1; 39 in the 35B and the mini), s_N the last member block's first
layer (one block: the head's split).*

### 20.1 The pieces, in order
- a. **The tail** (20.2): MT_BLOCK_TAIL, the tail's context, its place between the last block's rows and the heads, its
  rollbacks, what a tail refuses. mt-block v2.90 (plan 04.7).
- b. **The layout and the head's file** (20.3): `mt-block layout`, MT_BLOCK_LAYOUT, the head's contexts made with their parts
  from their creation, a part file refused without a layout, MTBJ2's layout hash; tools\mt-block\gguf_part.py's `--also` and
  `--head`. mt-block v2.91 (plan 04.7, its second piece).
- c. **The suite** (20.4): TL0-TL4 (TL5 waits for 04.8's count), the mini's head file and layout made by a script; the head's
  peak line TL2 reads. mt-block v2.92 (plan 04.7, its third piece).
- d. **A fault of piece b, fixed** (20.5): MT_BLOCK_LOCAL with MT_BLOCK_LAYOUT refused. mt-block v2.93 (plan 04.7, its fourth
  piece).

### 20.2 The tail (piece a)
- **The switch.** `MT_BLOCK_TAIL=<a>`: the head computes layers [a, L] on the last block's rows, then the output and the
  guesser on the tail's rows; the last member block is [s_N, a): its members are started with end a (`member <file> s_N
  <port> a`, chain-spec 16), the head's HELLO says last a - 1, the block's identity is block_identity(s_N, a - 1), and its
  END and HEAD lines say layers s_N to a - 1. a must be a whole number in (s_N, L]; else refused at the start with one line
  `HEAD: MT_BLOCK_TAIL <value>: <why>: refused at the start (chain-spec 20.2)`. `none`, and the switch unset, is today's
  shape (no tail).
- **Its default (a departure from section 9, named):** unset is `none` in this version, not L. Layer L computed by the head
  instead of the last member is a new part boundary (round 149: differences "at rounding level"), so a text may move: the
  quality rule. TL1 measures it; the founder decides the default after it. With a layout (20.3) the tail is the layout's.
  **Decided (decision 230, 27 Nov 2026 12:50: the tail on by default; a word may at times differ at the rounding level,
  accepted) and built in round 410 (mt-block v2.156) for the network's head:** the default is section 9's a = L. A head-serve
  whose open names no tail, with MT_BLOCK_TAIL unset and no layout, takes a = L (block-layer-spec 7z, HS-I22); the release's
  layouts hold the tail (program-spec AS-R1) and the engine names it in every open. `mt-block head` keeps unset as none (the lab's
  comparisons: CH-I51 unchanged); TL1's measure stays owed (the words it may move are accepted).
- **Its context:** `tail = make_ctx(model, true, 1, 4, a, L + 1)` (chain-spec 16's per-context part: half 4 from a to the
  model's end, a member of [a, L]'s part from its creation), then member_set_part(tail, a, L); its embeddings on; its
  snapshots (n_rs_seq) MT_BLOCK_RS's, as the front's: a refused guess is taken back within the tail's last call, as the
  front's is.
- **Where it runs:** at every resolved step (the prompt's, a turn's, a replayed one), before anything reads the last block's
  rows: first the tail's memory cut at the step's first position pos0 (`llama_memory_seq_rm(tail, 0, pos0, -1)`: the step
  before's refused guesses go, as the front's go at the send), then the step's rows decoded at pos0.. in pieces of at most
  512 rows (I16), every row an output. The tail's rows replace the last block's for everything after (the heads, the GAP and
  FORCE lines, the guesser's states hn and mtp_feed); the last block's rows are wiped then (P1). Rows not n x width: `END:
  the last block's rows are not the step's (a bug)`. The tail's time counts in the head's own time (plan 05.5's h).
- **The head's state cut with the front's:** the star's redo and the chain replay clear the tail; the ring's REWIND cuts it
  at the rewound step's position; head_zero zeroes it ("the tail", Z-I6); the decoy's draw frees it with the other contexts
  (EX-I2).
- **The warm (07.15 (c))** takes the warm rows through the front, the tail and the heads (its line: "through its layers, its
  tail and its heads"); MTP auto's own times (07.11's hms) count the tail.
- **The head's room (07.13, 07.15 (b)):** head_card_need_mb and head_ram_need_mb count layers [a, L] as the head's own; the
  CPU pattern that keeps the members' layers on the CPU in the head covers [split, a - 1] only (one block with split 25: the
  layers listed one by one in place of round 145's "2[5-9]|3[0-9]"; a chain: chain_pat to a - 1).
- **Refused with a tail, each with one line** (`HEAD: <switch> with MT_BLOCK_TAIL: <why>: refused at the start (chain-spec
  20.2)`): MT_BLOCK_PIPE >= 2 (the steps in flight would need the tail's copies: plan 07's pipeline), MT_BLOCK_WRITER
  (decision 105), MT_BLOCK_LOCAL (the lab's fallback computes [split, L] from the head's own file: 04.10 replaces it),
  MT_BLOCK_CMP (its words pass each member's rows through the heads; with a tail each member's rows would need a tail state of
  their own: a lab measure, not built). Named shortcuts, each a line in the head's error output. *Read on 28 Nov (round 465; open
  item G.14 (c)):* MT_BLOCK_LOCAL and MT_BLOCK_CMP are lab switches (the release profile's T rows), never set by the program, so no
  release head meets their refusal while the tail is on by default (decision 230); MT_BLOCK_WRITER left with decision 105; the
  tail with steps in flight is the pipeline's own build (the tail's copies inside a flight, as the front's: 10.6.3), which waits
  for the pipeline's runs on the card (decision 188; the release runs D = 1 and head-serve refuses MT_BLOCK_PIPE >= 2).
- **Failure cases:** a out of (s_N, L] or not a number (refused); the tail's context not made (`HEAD: the tail's context
  (layers a-L) could not be made`, exit 1); the tail's rollback refused (`rollback refused (tail) at pos`, exit 1, as the
  front's); a member of the last block that serves to L (its HELLO's last is not a - 1: WRONG_MODEL, never used, as today).
- **Invariants:** **CH-I51** with MT_BLOCK_TAIL unset and no MT_BLOCK_LAYOUT the head's contexts, steps, lines and text are
  v2.89's; **CH-I52** in each of its lives (between two clears) the tail computes every kept position of the conversation
  once, in order, from the rows the last block's used member sent, and a refused guess's position is cut before it is
  computed again; **CH-I53** the guesser and the word's choice read only the head's own rows (the tail's, else the last
  block's as before): nothing of them leaves the head (D.6).
- **Tests:** the selftest's line `(plan 04.7): the tail's layer read (unset and none: no tail; 39 and 26 of 25-39; 25, 40, 3x
  and an empty value refused) ok`; TL1-TL3 (20.4).

### 20.3 The layout and the head's file (piece b)
- **The command** `mt-block layout <whole.gguf> <s1> <cuts> <a> <out.layout>`: <cuts> `s2,...,sN` or `-` (one block), <a> the
  tail's first layer or `none`. It reads the file's metadata and tensor table and each tensor's first and last 64 KB
  (block_identity()), never a model; it checks the shape as the head does (s1 in (0, L]; chain_parse's rules for the cuts;
  20.2's for a) and writes one line a part, `<first> <last> <width> <identity>` (decimal, decimal, decimal, 32 lower-case
  hex), the head's front `0 <s1 - 1>` first, then each member block, then the tail `<a> <L>` when a is given, then `layout
  <the first 32 hex of SHA-256 over the lines before, each with its LF>`. The width is `<arch>.embedding_length`. Exit 0
  written (its path and hash said), 2 refused (one line why).
- **The file's rules** (`layout_parse`, pure): at most 64 KB and 66 lines; a line's end LF or CR LF (the CR dropped before the
  hash); every line but the last four fields as above, the last `layout <32 hex>` equal to the hash of the lines before; at
  least two parts; the parts contiguous from 0 (each first the last before + 1); one width. Anything else: refused, why named.
- **`MT_BLOCK_LAYOUT=<file>` at the head** (read before the load): refused at the start with one line `HEAD: MT_BLOCK_LAYOUT
  <file>: <why>: refused at the start (chain-spec 20.3)` when the file breaks a rule above, its last part does not end at the
  file's L, its parts are not 1 + NB (no tail) or 2 + NB (a tail), the front is not [0, split - 1], a member block's first is
  not the head's (its cuts), or MT_BLOCK_TAIL is given and is not the layout's (`none` against a tail part, a number against
  none or another). Unset MT_BLOCK_TAIL takes the layout's. After the load: the width must be n_embd, and the front's identity
  (block_identity(the head's own file, 0, split - 1)) and the tail's ((a, L)) must be the layout's, else `HEAD: the layout's
  <front|tail> is not this file's (<theirs> against <this file's>): the wrong file: refused at the start (chain-spec 20.3)`.
  The member blocks' identities (each Engine's model_id) are the layout's: no member tensor is read (E.5). A line `HEAD
  layout: <file> (layout <hash>): <parts> parts; the members' identities from it, this file's front and tail checked (chain-spec
  20.3)` in the head's log.
- **The head's part file.** With MT_BLOCK_LAYOUT the head sets LLAMA_MT_PART_LAYERS=0:<split> before its load (r142: every
  tensor outside [0, split) optional, loaded when present); a value already set must be that one (else refused). Its contexts
  are made with their parts from their creation (the review's M9, chain-spec 16): the front half 1 [0, split), the heads half
  3, the tail half 4 [a, L + 1); the MTP context as before (its own graph type: it reads the MTP layer, the token table and the
  output; NOT VERIFIED on a part file until TL0).
- **No layout and no member layer in the file:** a head's file without any tensor of layer split (its tensor table, before the
  load) and without MT_BLOCK_LAYOUT is refused with one line: `HEAD: <file> holds no tensor of layer <split>: a head's part file
  needs MT_BLOCK_LAYOUT (chain-spec 20.3): refused at the start`.
- **MTBJ2:** with a layout its first line is `MTBJ2 <prompt hash> <cuts> <layout hash>`; a resume compares the whole rest of
  the line after the prompt hash with this head's (`<cuts>` or `<cuts> <layout hash>`): another layout, or a layout against
  none, is another chain (18.2's RESUME line, -1); an MTBJ1 journal with a layout too.
- **gguf_part.py:** `python gguf_part.py <model.gguf> <lo> <hi> <out.gguf> [--also LO:HI ...] [--head]`; `--also` adds the
  tensors of layers [LO, HI) (several allowed), `--head` adds `output.weight` and every tensor of the layers past L (blk.N, N
  > L: the MTP layer); `token_embd.weight` and `output_norm.weight` always; every key copied, byte for byte. The head's file
  of a chain with front [0, s1) and tail a: `gguf_part.py <whole> 0 <s1> <out> --also <a>:<L + 1> --head`.
- **Named shortcut:** the layout is trusted as the model file is today; its signature comes with plan 05's signed manifest
  (open item E.1b), which replaces it.
- **Failure cases:** a layout broken, of another shape, or of another model (its front's or tail's identity not this file's:
  refused); a member whose identity is not the layout's (WRONG_MODEL at its HELLO, as today); a part file without the MTP layer
  and MT_BLOCK_MTP > 0 (`MT_BLOCK_MTP: the model has no MTP layer`, as today); LLAMA_MT_PART_LAYERS set otherwise (refused).
- **Invariants:** **CH-I54** with MT_BLOCK_LAYOUT the head reads no tensor of a member block (its file need not hold one; the
  blocks' identities are the layout's); **CH-I55** a head whose own front or tail is not its layout's never sends a step;
  CH-I15 (section 9) unchanged: no message the head sends a member carries a weight (MTB2 has none; STEP carries rows).
- **Tests:** the selftest's line `(plan 04.7, its second piece): a 3-block layout of a fixed table checks; its hash, a changed
  line, a gap, two widths, a missing hash line, a CR LF file ok; its shape against the head's (the tail taken, a wrong cut and
  a wrong tail refused) ok; MTBJ2 with a layout hash read back, another refused ok`; TL0, TL2, TL4 (20.4).

### 20.4 The suite (piece c)
- **The files** (NEW experiments\r04-7-files.ps1, run once before the cases, under the memory guard: 6 GB free or it stops):
  models\r04-7-mini-head.gguf = `gguf_part.py models\r260-35b-mini-k16-mtp.gguf 0 25 <out> --also 39:40 --head` and
  models\r04-7-mini.layout = `mt-block layout <the mini> 25 - 39 <out>` (the binary of piece b or later). The suite reads
  them from LAB_SUITE_TAIL_HEAD and LAB_SUITE_TAIL_LAYOUT (those defaults); the cases run only when named (as Z1w's): they
  need the mini's files.
- **The cases** (the mini's whole file for the members: r261-suite-mini; the head on the CPU, MT_BLOCK_HEAD_NGL=0, in all):
  - **TL0:** the head with the part file and the layout, MT_BLOCK_MTP=2, one member [25, 39), 8 words: exit 0, its error
    output's `HEAD warmed: ... its tail and its heads` and `HEAD warmed: its MTP layer fed the same rows`, its log's `HEAD tail:
    layers 39-39` and `HEAD layout:` lines. The plan's "each context's reserve log names its own part" is the fork's own log:
    not checked here (named).
  - **TL1:** the same head (no MTP, MT_BLOCK_GAPS=1), 64 words, against its own reference: a one-member star run of the same
    member kind with the whole file and the head on the CPU (MT_BLOCK_HEAD_NGL=0), member [25, 39] (a departure from the
    plan's REF64, named: the suite's REF64 has the head on the card, a second change). PASS when the texts are equal; a
    difference is the quality rule's (FAIL with the first differing character: stop, the founder is told each moved word and
    its gap from the GAP lines).
  - **TL2:** TL1's head process: its peak working set (mapped and private pages in RAM) under the part file's size + 1 GB and
    under the whole file's size (never the whole file), read from its own line (below; psutil cannot see a peak between two
    readings).
  - **TL3:** TL1 with MT_BLOCK_MTP=2 (head and members MT_BLOCK_RS=3): the text equals the one-member star run with
    MT_BLOCK_MTP=2 (TL1's reference with the guesser); its guesses kept >= 50% (the WORDS line's GUESSED and KEPT).
  - **TL4:** (a) the part file without MT_BLOCK_LAYOUT: exit 1 and the line `holds no tensor of layer 25`; (b) the layout with
    one line changed and its hash not made again: exit 1 and `MT_BLOCK_LAYOUT`; (c) the layout with the front's identity
    changed and its hash made again (a layout of another model): exit 1 and `the wrong file`. None joins a member.
  - **TL5 (owed to 04.8; written with 04.8's piece a, 21.6):** the bytes the head sent each member over 128 words equal its
    rows x width x 4 plus headers, tags and control within 1% (CH-I15): it reads 04.8's BYTES lines.
- **The head's peak line (code, mt-block v2.92 (plan 04.7, its third piece)):** with a tail or a layout, after the WORDS line,
  `HEAD peak: working set <MB> MB, private <MB> MB; its file <MB> MB (chain-spec 20.4)` (Windows: GetProcessMemoryInfo's
  PeakWorkingSetSize and PeakPagefileUsage; elsewhere ru_maxrss for both; -1 unread). Without either, no new line (CH-I51).
  The selftest's line `(plan 04.7, its third piece): the process's peak working set read (<MB> MB) ok`.
- **Tests:** py_compile and lint_names.py clean; the cases written, not run.

### 20.5 A fault of piece b found after its build (piece d; specified 18 Nov 2026 before its code)
- **The fault:** with MT_BLOCK_LAYOUT and MT_BLOCK_LOCAL (the lab's fallback) a lost last member makes the head build
  `local = make_ctx(model, true)`: a context with no part on a model loaded with LLAMA_MT_PART_LAYERS, whose whole graph
  cannot be built (r142b's own words): at best "no local part", at worst a crash in the graph's build. Never run (no case
  sets both).
- **The rule:** MT_BLOCK_LOCAL with MT_BLOCK_LAYOUT is refused at the start with one line, `HEAD: MT_BLOCK_LOCAL with
  MT_BLOCK_LAYOUT: the lab's fallback computes the members' layers from this file, which need not hold them (04.10 replaces
  it): refused at the start (chain-spec 20.5)`. mt-block v2.93 (plan 04.7, its fourth piece).
- **Invariant:** **CH-I56** with MT_BLOCK_LAYOUT the head makes no context without its part (front, heads and tail with
  theirs; the MTP context its own graph type).
- **Tests:** the selftest's line `(plan 04.7, its fourth piece): MT_BLOCK_LOCAL with a layout refused (the rule's function)
  ok`; TL4 gains (d): MT_BLOCK_LOCAL=1 with the layout: exit 1 and `MT_BLOCK_LOCAL with MT_BLOCK_LAYOUT`.

### 20.6 The layout by units (plan 09.1; docs\units-spec.md 8c; specified 19 Nov 2026 before its code)
- **Why:** with units (units-spec 4) a chain's cuts are the chosen slices' edges (09.4), not fixed: a head of a part file (E.5)
  must know the identity of every slice it may take, and an identity is not made of its units' (block_identity hashes the
  slice's own tensors with its first and last layer).
- **The command:** `mt-block layout <whole.gguf> <s1> units:<U> <a> <out.layout>` (`units:<U>` in place of the cuts): the
  members' layers [s1, e), e = a (the tail's first layer) or L + 1 with `none`, cut into K = ceil((e - s1) / U) units of U
  layers from s1 (the last may be shorter), 1 <= U <= 4,096, 1 <= K <= 64; a by 20.2's rule against s1. It writes the front `0
  <s1 - 1>`, one line a unit, the tail `<a> <L>` when given (each `<first> <last> <width> <identity>`, as 20.3), then the line
  `units <U> <K> <R>` (R = min(K, 8): a run's most units, units-spec 3's R_MAX), then one line a slice of 2 to R consecutive
  units in the order (u rising, then v rising), `<first> <last> <width> <identity>`, then `layout <hash>` over every line before.
  Exit 0 written (`LAYOUT: <out> written: <n> parts, <K> units of <U> layers, <S> slices (chain-spec 20.6)`), 2 refused.
- **The file's rules (layout_parse with units):** 20.3's, and: at most one `units` line, written plainly, after at least two
  parts; 1 <= U <= 4,096, 1 <= K <= 64, 1 <= R <= 8; the parts are the front, then K units (unit k = [p + kU, min(p + (k+1)U,
  e)), p the first unit's first layer, e the last unit's last + 1), then a tail or none (K + 1 or K + 2 parts); after the units
  line exactly the slices of 2 to R units in that order, of the parts' width; at most 600 lines (a file without a units line
  keeps 66). A reader that takes no units (an older head, or a caller that asks for none) refuses a units file.
- **At the head (MT_BLOCK_LAYOUT of units):** 20.3's checks with the units' shape: the front [0, split - 1] (so the units
  start at split), the last part ends at L, MT_BLOCK_TAIL against the layout's tail as 20.3; every block's first layer
  (split and MT_BLOCK_CUTS) on a unit's first layer, every block 1 to R units: its identity the unit's line (one unit) or the
  slice's line; else `HEAD: MT_BLOCK_LAYOUT <file>: block <b> (layers <f>-<l>) is not 1 to <R> units of the layout: refused at
  the start (chain-spec 20.3)`. The front's and the tail's identities are checked against the file after the load (20.3).
  MTBJ2's first line carries the layout's hash (20.3): another layout, another chain.
- **Failure cases:** a units line out of range, a unit off its edges, a missing or extra slice, a slice of another width, more
  than 600 lines: the file refused (exit 2 at the command, refused at the start at the head); a cut off the units' edges or a
  block of more than R units: refused at the start.
- **Invariants:** **CH-I73** a head of a units layout reads no member tensor (CH-I54) and sends every block the identity its
  layout gives for that block's layers; **CH-I74** a layout without a units line is read, checked and used exactly as 20.3's
  (UN-I6).
- **Tests:** the selftest's line `(plan 09.1): a layout of 3 units and a tail written and read back; a block's identity by its
  units (one, two, three) ok; off the edges and over R refused; a units line out of range, a missing slice, a unit off its
  edges, a reader without units refused ok; its shape against the head's cuts ok`; tools\fetch\test_units_share.py (the
  parts, units-spec 8c).
- **As built (19 Nov 2026: mt-block v2.123 (plan 09.1), llama.cpp-mt-r278b\mt-block-r09-1.exe by experiments\r09-1-build.ps1;
  tools\mt-block\patches\r09-1-layout.py (the code) and r09-1-suite.py (UL1, UL1b); selftest ok; the cases written, not run):**
  20.6 as written. NEW in the code: `LayoutUnits`, `UNITS_R_MAX`, `layout_slice_spans`, `layout_text_units`, `layout_units_check`,
  `layout_span_id`, `layout_shape_units`, `layout_cmd_units`; layout_parse's optional `LayoutUnits *` (none: a units file
  refused, "this reader takes none"); layout_cmd's `units:<U>` (its usage line); in run_head `lay_un`, `lay_ids` (each block's
  identity: 20.3's line a block, or the units' line or slice), the line `HEAD layout of units: <K> units of <U> layers, slices of
  up to <R> units; each block's identity its units' line (chain-spec 20.6)` after the `HEAD layout:` line. Checked beside the
  build (no model): the command on a made-up 10-layer GGUF (`1 units:4 8`: the front, units 1-4 and 5-7, the tail 8-9, `units 4 2
  2`, the slice 1-7; `units:0` refused) and a layout of cuts as before. run_suite.py's NEW `ul_layout` and the cases UL1 (the
  units layout of the suite's model, a head of cuts 33 on it against the same head without it: the same text) and UL1b (cuts 31:
  refused at the start, nobody joined); py_compile and lint_names.py clean. Decided while writing (delegated): (1) the slices'
  identities are listed (an identity is not made of its units': block_identity hashes the slice's own tensors with its edges),
  at most 7 K lines; (2) R = min(K, 8) at the command, any 1-8 read; (3) a units file has at most 600 lines (a file without one
  keeps 66); (4) the layout's tail is a part, never a unit; (5) the head with a whole file and no layout computes every block's
  identity from its file as before (no template needed for I17). Not verified: UL1, UL1b (the suite), a units layout of a real
  model.

### 20.9 As built (18 Nov 2026)
- **Piece a (mt-block v2.90 (plan 04.7), llama.cpp-mt-r278b\mt-block-r04-7a.exe by experiments\r04-7a-build.ps1,
  tools\mt-block\patches\r04-7a-tail.py; selftest ok):** 20.2 as written. NEW in the code: `tail_parse`; in run_head `tail_a`
  (read after chain_parse, before the chain's CPU pattern), the tail's refusals, the one-block pattern listed layer by layer,
  `tail` (made after the front and the heads), its decode at the resolve (after `t_res0`, so its time is the head's own), its
  clears (the chain replay, the star's redo, the ring's REWIND), head_zero's "the tail", its free before a decoy; the `HEAD
  tail:` line after the head's first lines; head_card_need_mb and head_ram_need_mb take `tail_a` (default -1: their old
  results). The selftest's line: `(plan 04.7): the tail's layer read (unset and none: no tail; 39 and 26 of 25-39; 25, 40, 3x
  and an empty value refused) ok`. Decided while writing (delegated): (1) unset is `none` (the quality rule; chain-spec 9's
  default L waits for TL1 and the founder); (2) the tail's cut is at the resolve, from the step's own pos0 (at D = 1 the same
  place as the front's cut at the send); (3) the tail refuses MT_BLOCK_CMP rather than comparing rows without words; (4) rows
  of another size than the step's end the answer with a bug line (never a silent decode). Not verified: past the selftest
  (TL1-TL3).
- **Piece b (mt-block v2.91 (plan 04.7, its second piece), llama.cpp-mt-r278b\mt-block-r04-7b.exe by
  experiments\r04-7b-build.ps1, tools\mt-block\patches\r04-7b-layout.py and r04-7b-gguf-part.py (gguf_part.py); selftest ok):**
  20.3 as written. NEW in the code: `LayoutPart`, `layout_text`, `layout_hex32`, `layout_parse`, `layout_shape`, `gguf_width`,
  `gguf_has_layer`, `layout_cmd` and the command `layout` in main and its usage line; in run_head `lay_path`, `lay_on`, `lay`,
  `lay_hash` (the layout read inside the chain's block, after tail_parse, so the chain's CPU pattern ends at the layout's tail),
  the part file's refusal, LLAMA_MT_PART_LAYERS set by mt_setenv, the front and the heads made with their parts when a layout
  is given, the width and the front's and tail's identities checked after the load, E.model_id and each B.model_id from the
  layout, the `HEAD layout:` line, jcuts with the layout's hash; journal_first reads the whole rest of the first line (an
  MTBJ1 with a layout is another chain). gguf_part.py takes its options out of the arguments before its own argument line
  (unchanged, plan 04's anchor). The selftest's line: `(plan 04.7, its second piece): a 3-block layout of a fixed table checks
  ok; its hash, a changed line, a gap, two widths, a missing hash line, one part, a double space refused ok; a CR LF file ok;
  its shape against the head's (the tail taken; a wrong cut, a wrong tail, a wrong front refused) ok ok; MTBJ2 with a layout
  hash read back, another refused ok`. Checked beside the build (no model): gguf_part.py's new options on a made-up 6 KB
  GGUF (the head's call kept the token table, the output norm and matrix, layers 0-1 and 3 and the MTP layer 4 byte for
  byte, the member's call layers 2-3 and no output matrix, `--also 3:3` refused). Decided while writing (delegated): (1) a
  line of the file must be written plainly (one space, decimal numbers: the hash is over the text); (2) the layout's width is
  `<arch>.embedding_length`, checked against n_embd after the load; (3) the part file's refusal is by the tensor table (no
  blk.<split>.) before the load, so a whole file without a layout behaves as v2.90; (4) a set LLAMA_MT_PART_LAYERS of another
  value is refused rather than overwritten; (5) with a layout the front and the heads are made with their parts even from a
  whole file (the same graphs built later; only the reserve differs). Not verified: the load of a part file and the MTP
  context on it (TL0), everything past the selftest.
- **Piece c (mt-block v2.92 (plan 04.7, its third piece), llama.cpp-mt-r278b\mt-block-r04-7c.exe by
  experiments\r04-7c-build.ps1, tools\mt-block\patches\r04-7c-peak.py (the code) and r04-7c-suite.py (run_suite.py), NEW
  experiments\r04-7-files.ps1 (the mini's head file and layout, not run); selftest ok):** 20.4 as written (TL2 by the head's own
  peak line, written into 20.4 before the code). NEW in the code: `peak_wset_mb`, the `HEAD peak:` line. The selftest's line:
  `(plan 04.7, its third piece): the process's peak working set read (142 MB) ok`. run_suite.py's NEW `TL_HEAD`, `TL_LAYOUT`,
  `tl_head`, `tl_err`, `tl_log`, `tl_files`, `tl_env`, `tl_words`, `tl_first_diff`, `tl0_case`-`tl4_case` and the cases TL0,
  TL1, TL2, TL3, TL4 (only when named); py_compile and lint_names.py clean; written, not run. Decided while writing
  (delegated): (1) TL1's and TL3's references are their own star runs with the head on the CPU (the suite's REF64 has the head
  on the card: two changes at once), REF64 said beside; (2) TL2 reads the head's own peak (psutil would miss a peak between
  two readings); (3) TL4's "another model" is the mini's layout with its front's identity changed and its hash made again (no
  second model of that shape here); (4) the cases run only when named (the mini's files); (5) a missing file is the case's
  FAIL naming the script.
- **Piece d (mt-block v2.93 (plan 04.7, its fourth piece), llama.cpp-mt-r278b\mt-block-r04-7d.exe by
  experiments\r04-7d-build.ps1, tools\mt-block\patches\r04-7d-nolocal.py (the code) and r04-7d-suite.py (TL4 (d)); selftest ok):**
  20.5 as written: piece b's fault (MT_BLOCK_LOCAL with a layout: a context with no part on a part model) refused at the start.
  NEW in the code: `layout_refusal`, its refusal inside the layout's block before LLAMA_MT_PART_LAYERS is set. The selftest's
  line: `(plan 04.7, its fourth piece): MT_BLOCK_LOCAL with a layout refused (the rule's function) ok`. experiments\r04-7-files.ps1
  defaults to this binary. This is the binary every 04.7 case is meant to run on.
- **04.7's rest:** TL5 (04.8's count); the tail by default (the founder, after TL1); the tail with the pipeline (plan 07),
  with MT_BLOCK_CMP and with MT_BLOCK_LOCAL (refused, named); the layout's signature (plan 05's manifest, E.1b); the
  chooser's graph takes no measured front or tail time from the head (0 for every chain alike); the lab chain's half of E.5
  (llama-server reading the whole file) stays plan 07's.

## 21. The bytes on a member's line, exactly (04.8; specified 18 Nov 2026 before its code)
- **With the economy's protocol (economy-protocol-spec 4; noted in round 588):** the count message rides the line; the head signs counts for every member of a ring.
*Section 10 says what plan 04's round 04.8 builds (the review's M10, the map's K2; member-offer-spec 16 is 05.3's member
side, built in v2.44); this section fixes what the code needs, piece by piece, each written here before its code, each its
own mt-block version with its selftest line. The member enforces its own line (05.3's LINE-I2); everything here is the
head's count, its filter and its courtesy (the planned TAKE), never a rule over the member's device.*

### 21.1 The pieces, in order
- a. **The count** (21.2): the head's count of every member session, the BYTES lines, the member's own count at each
  session's end, one function for a role's predicted bytes. mt-block v2.94 (plan 04.8). Its cases: BY1 and 04.7's TL5.
- b. **The figure** (21.3): HELLO_OK's "line", the card's field 16, the head's figure for each member. v2.95 (plan 04.8, its
  second piece).
- c. **The roles** (21.4): section 10's rules (1)-(3): the head's join filter, the lead placed where a member's bytes are
  fewest, the checker untouched, the feed's sources. v2.96 (plan 04.8, its third piece). Its cases: BY2, BY5; L3 set again.
- d. **The guard** (21.5): rule (4), the replacement at 75% and the planned move at 90%. v2.97 (plan 04.8, its fourth
  piece). Its cases: BY3, BY4.

### 21.2 The count (piece a)
- **The head, per member session** (HMem, from its HELLO on, probes too, never said for a probe): `b_ctl_out`, every byte
  written on its control connection (flush_out: headers, payloads, tags; the greeting, CHAIN, PING, BYE and the rest);
  `b_ctl_in`, every byte read from it (read_in); `b_rows` and `b_steps`, the rows and STEP messages written whole (the
  pump's and the fed STEPs of 17.9d); `b_link_out` and `b_link_in`, the sums of its REPORTs' link_out_bytes and
  link_in_bytes. A REPORT's bytes are added once, when the message is whole and its tag checked, before on_msg (a REPORT
  kept early and taken later is not counted again); every REPORT that reads counts, an old one's (17.9e) too.
- **The member's two directions** (its line's view): out = b_ctl_in + b_link_out; in = b_ctl_out + b_link_in.
- **The line**, at the conversation's end (after CHAIN CHECKS when the ring is on), in each block's own events (`b<k> ` for
  blocks 2..N), for every member session that was greeted (its HELLO_OK read), lost ones too, in id order:
  `BYTES member %d (port %d, key %s): out %llu in %llu, this conversation (its control session: to the head %llu, from the
  head %llu in %llu STEPs of %llu rows; its row links by its REPORTs: out %llu, in %llu) (chain-spec 10)`, the key's first
  16 hex (`-` none). Named: with MT_BLOCK_TURNS_FILE the lines come once, at the conversation's end (section 10 says each
  answer's end: the count is the conversation's either way).
- **Named:** a lead's REPORT of a message goes before its copies (17.9a), so the copies of its last message are in no
  REPORT: the head's link figure lags one message's copies; the member's own count holds them (BY1's 1%).
- **The member's own count**, said at each session's end: a chained session (ring_session) `BYTES session %d: out %llu in
  %llu (its control session out %llu in %llu; its row and feed links out %llu in %llu) (chain-spec 10)`: every message of
  its control session after its first CHAIN both ways (ring_send_head; the head's reader: header, payload, tag; PING, PONG
  and BYE among them) and every byte of its row and feed links both ways (link_send, link_read); an unchained session
  (member_v2) `BYTES session %d: out %llu in %llu (STEPs in, ANSWERs out: 05.3's count) (chain-spec 10)`. Named: the
  greeting and the first CHAIN are in neither (05.3's count leaves the greetings out), nor PING, PONG and BYE before it.
  - **Every link of the session, and its LINE line (round 334, mt-block v2.132; decision 158):** a row link that a CHAIN
    closes (a "next" it no longer names) leaves the session's list with its bytes kept (`ring_outs_prune`: gone_out and
    gone_in, under the session's lock), and one sum (`ring_link_bytes`) gives both counts: the BYTES line's (every out and
    in link, the closed ones and the feed links too) and each REPORT's link_out_bytes and link_in_bytes (its out and in
    links, the closed ones too, not the feeds: as before, "since the last REPORT"). v2.94-v2.131 summed only the links still
    listed: a lead whose receiver changed lost that link's bytes from its own count, and its next REPORT's difference went
    below zero (a u64 that wrapped, so the head's sum fell back to the listed links' bytes). BY4 on v2.131: block 1's lead's
    link to block 2's first member, closed at step 94 after it carried 780,240 bytes, is in neither its own BYTES line (row
    links out 290,500) nor the head's (282,200). The session's `LINE session %d: %llu bytes served (%.2f MB in 24 h; ...)`
    line (member-offer-spec 16) says, for a chained session, its BYTES line's out + in: the bytes the session's messages
    added to the 24 hours' count (line_add: ring_send_head, the head's reader, link_send, link_read). v2.94-v2.131 said 0
    there (member_v2's own sum, which a chained session never adds to; BY4 on v2.131: "0 bytes served (4.03 MB in 24 h)",
    its BYTES line out 2,947,026 in 1,086,033). Named: a link's own thread may finish one send after the CHAIN closed it (a
    send on a socket shut both ways fails, so in practice none); the star's LINE line is unchanged.
- **A role's predicted bytes** (section 10's E_role and its reserve, one function for head and member):
  `line_role_bytes(n_embd, P, W, g, c, chained, rows, msgs)` = line_estimate(n_embd, P, W, g, c, chained) + 1.05 x (rows x
  n_embd x 4 + 108 x msgs) (the reserve of one feed: the input log so far, rows and messages; 108 = a fed STEP's header 24,
  trailer 68 and tag 16). **The role's copies** `line_role_copies(inner, lead, receivers)`: a member of an inner block of a
  ring (MT_BLOCK_RING=1, N > 1, not the last block): its receivers (b+1's members, at least 1) when it leads, 0 when it
  holds; every other member 1 (the star's members and the last block's answer the head, its hold members too: 17.9b (A)).
  Named: an inner block of a ring is priced direct from its start (its hops go direct within the first steps: section 2).
- **Failure cases:** a member lost mid-conversation (its line still said, its count to its loss); a REPORT that does not read
  (counted nowhere; the member dropped as before); a count's u64 (never in practice).
- **Invariant:** CH-I17 (section 10) made exact: every byte the head wrote to or read from a member's control connection,
  and every row-link byte its REPORTs gave, is in that session's BYTES line. From round 334: a member's REPORTs and its own
  BYTES line count every row link the session had, the ones a CHAIN closed included, and a chained session's LINE line says
  its BYTES line's out + in.
- **Tests:** the selftest's line `(plan 04.8): line: a role's prediction for fixed figures (a hold member, a star member, an
  inner lead of two receivers, a feed's reserve) ok`; BY1 and TL5 (21.6). From round 334: the selftest's line `(round 334)`'s
  third part (a closed link's bytes kept; the REPORT's sum without the feeds, the BYTES line's with them); BY4 (21.6): its
  member's LINE session figure equals its BYTES session out + in, above 0.

### 21.3 The figure (piece b)
- **The member says it.** Every HELLO_OK (a probe's and a join's) of a member with a figure gains `"line":{"metered":M,
  "mb":X}`: with 05.3's offer ceiling (month_mb > 0 or metered): M the offer's metered (0 or 1), X = max(0, C x 10^6 - the
  24 h's bytes) / 10^6 (rounded down to 0.01 MB; C 05.3's day's commitment), -1 while no C is known (metered, no ceiling);
  with no offer ceiling and NEW test switch `MT_BLOCK_LINE_MB=<MB>` (named: section 10's test hook "when no offer file
  exists"): M 1, X = max(0, MB - the 24 h's bytes / 10^6); it arms nothing of the member's own guard (05.3's join refusal and
  notice stay the offer's), so the head's rules alone act on it. Neither: no "line" (a member without a figure). NEW test
  switch `MT_BLOCK_TEST_NO_LINE=1`: no "line" whatever the offer (a member before v2.95: only its own guard acts).
- **The head reads it** at every HELLO_OK it gets, a join's and a probe's: the candidate (Cand) keeps the newest reading
  (`line_mb`, -1 none; `line_met`; its time). A member's figure F (MB, for this conversation) = X + its count so far (out +
  in of 21.2, in MB) at that reading: what it had left plus what this head took of it before (0 at its join), so a later
  reading lowered by other heads' spending lowers F. A probe's reading of a key in use renews that member's F (the head
  probes members in use with discovery: block-layer-spec D1).
- **The card's field 16** (read_cards, a hint): `Cand::card_c` (MB; -1 none, the 0xffffffff "metered, no ceiling" none) and
  its metered bit. **The lower wins:** F = min(F, card_c) when both are known; a card's metered bit makes the member metered.
- **The head's line** at a join with a figure (once a session): `LINE member %d (port %d): %s, %.2f MB for this
  conversation (its HELLO_OK: %.2f MB left%s) (chain-spec 10)` (`metered` or `a ceiling, not metered`; `; its card: %lld MB`
  when one is held).
- **Pure functions:** `line_read(js, met, mb)` (the field's types and ranges: anything else is no figure), `line_figure(mb,
  spent_mb, card_c)`, `line_used(count, F)` (count / (F x 10^6); F 0: 1).
- **Named shortcut:** without discovery (the lab's given members) nobody probes a member in use: its figure is its join's
  (section 10's re-read "at each 60 s probe" is the probe's, when one runs). *Read on 28 Nov (round 465; open item G.15 (c)):* under
  head-serve's `choose` (round 450) every member of another device is reached by its card, and read_cards reads every card again at
  each read of the folder (MT_BLOCK_CARDS_POLL_MS), its field 16 into the candidate's card_c, so the figure in use is renewed there
  (the lower of the join's F and the card's C: line_fig); the join's own figure alone stays for a member given by address with no
  card: this computer's own members (a loopback, no line spent) and the lab's lists. No probe of a member in use is needed for it.
- **Failure cases:** a "line" of a wrong type or out of range (no figure, said once); a reading older than the one held
  (the newest kept); a card of another key (not read: its candidate's card names the key).
- **Tests:** the selftest's line `(plan 04.8, its second piece): the line's figure (HELLO_OK's "line" read, bad ones refused;
  the card's C the lower; a re-read with this head's count) ok`.

### 21.4 The roles (piece c: section 10's rules (1)-(3))
- **E of a role** for a member of block b: line_role_bytes(n_embd, P, W, g, c, ring on, the rows of b's log so far, its
  messages so far), P the prompt's positions, W the head's n_gen (one answer: turns named), g its guesses a step (MTP's); c
  by 21.2. **Fits:** no figure, or E <= F x 10^6.
- **(1a) The join filter.** The policy's joins (block_policy's followers, spares, replacements and a third of one kind;
  join_best's EMERGENCY) skip a candidate whose reading does not fit its block's hold role, said once a candidate: `LINE
  b%d step %d: candidate %s:%d not joined: its line's figure %.2f MB cannot hold a hold role's %.2f MB (chain-spec 10,
  CH-I16)`. A candidate with no reading is joined (its HELLO_OK tells).
- **(1b) At a join's HELLO_OK** whose figure does not fit its block's hold role: released at once (BYE; gone 3: no fault, no
  flap): `released: its line's figure %.2f MB cannot hold a hold role's %.2f MB (chain-spec 10)`; a checker's join is not
  (rule 2: its join reads no line; the member refuses itself, LINE-I2).
- **(1c) The lead, between steps** (off by default since 21.7: only with MT_BLOCK_LINE_LEAD=1, a lab switch; each block's
  policy, before I21's checker logic): L, the block's first FOLLOWING member
  that is no checker. When L has a figure and (i) its lead role does not fit, or (ii) L is metered and another FOLLOWING
  member that is no checker, not leaving, not metered and fitting may lead, the best such other member (not metered first,
  then the largest margin F x 10^6 - E, then I8's order; at step 0 any, later one whose answers matched and never differed,
  and I22's may-lead) is moved first: it leads from the next step (the ring's CHAIN e+1 and TAKE by ring_lead_check, as any
  promotion): `LINE b%d step %d: member %d (port %d) leads, member %d (port %d) holds: %s (chain-spec 10, CH-I16)`, why `its
  line is metered` or `its line's figure %.2f MB cannot hold the lead's %.2f MB`. None: L leads on (said once a block: `...
  no other member can lead: it leads on (its own guard: member-offer-spec 16)`). The chooser (MT_BLOCK_CHOOSE=1) reads no
  line (named): this rule corrects its leads at step 0's policy.
- **(2) The checker:** I21's draw and the checker's join read no line (as built); (1b) skips a checker.
- **(3) The feed's sources** (18.4): FeedCand gains `metered` and `fits`; a source that does not fit its count plus the
  feed's bytes (1.05 x (the range's rows x n_embd x 4 + 108 x its messages)) is never asked; among the block's members an
  unmetered one first (then 18.4's order); b-1's lead only when it fits. Without figures 18.4's order is unchanged.
- **The 05.3 case L3 (named):** its member's figure (2 MB) would now be released by (1b) before its own guard acts; L3 sets
  MT_BLOCK_TEST_NO_LINE=1 on it (the member's own guard is what L3 tests).
- **Failure cases:** every candidate of a block too small (none joined: the block's END as with none); a block's only member
  metered and too small (it serves on: its own guard and notice, 05.3); a reading that lies (the liar's own bundle, section
  10).
- **Invariants:** CH-I16 (section 10) made exact: no member whose reading gives a figure is joined by the policy, kept after
  its HELLO_OK, or made lead between steps, for a role whose E exceeds its figure while another member or candidate fits;
  **CH-I57** I21's draw and the checker's join read no line (T4, M10).
- **Tests:** the selftest's line `(plan 04.8, its third piece): the line's roles (a role's copies; a hold member fits and an
  inner lead does not; the lead moved to an unmetered member; a metered feed source last, one that cannot hold the feed
  skipped) ok`; BY2, BY5 (21.6).

### 21.5 The guard (piece d: section 10's rule (4))
- **First, piece c's fault (21.9):** I7's promotion (block_promote) and 05.2's hand-over of a lead that gave notice
  (block_notice) take only a member that may lead by the line (`line_may_lead`): its figure holds the lead's bytes, and a
  metered one only when no FOLLOWING member that is no checker, not leaving and not metered is in the block (else (1c)
  would move the lead back at the next step).
  - **Never one under notice or at 90% (round 396, mt-block v2.148; open item G.29 (h)):** `lead_may` (I7's promotion, 05.2's
    hand-over, 22.4's slow rule) also refuses a member that gave notice (05.2: `leaving`) or is at 90% of its line's figure
    (`line_full`); the hand-over, the slow rule and 22.3's demotion skipped them by their own loops already, and 21.7's line
    lead (MT_BLOCK_LINE_LEAD=1) now skips one at 90% too (it skipped one under notice). v2.97-v2.147: I7's promotion by wins
    (two 20% gains on the same steps) could make such a follower the lead, and block_notice moved the lead on again at that
    step's end (named in round 334, never seen in a case): a lead's change, and on a ring its TAKE, for nothing. **CH-I97:** a
    block's lead is never moved to a member under notice or at 90% of its line's figure. Pure `lead_may_of(line_ok, leaving,
    line_full, demoted, other_may)`: true only when its line holds the lead's bytes, it gave no notice, it is not at 90%, and,
    demoted (22.3), while no member that is not may lead. What it can change: only a block with a member under notice or at
    90% (the suite's O2, O7, L3, BY2-BY5): a follower whose promotion could only hand the lead back is no longer promoted; the
    over-WANT release leaves it to block_notice as before (CH-I91). Tests: the selftest's line `(round 396)`; BY3, LF1, LF2 and
    LF6 as before (no case makes a follower under notice or at 90% win I7's two timings: named).
- Between steps (each block's policy, after (1c)), for each FOLLOWING member with F >= 0: u = line_used(its count, F); the
  state by `line_guard_state(u, lead, others)` (pure: 2 at u >= 0.90; 1 at u >= 0.75 for the lead with no other FOLLOWING
  member that is no checker and not leaving; else 0).
- **75%:** the block's lead with u >= 0.75 and no other FOLLOWING member that is no checker and not leaving: it counts as
  leaving for the policy's want, so one more is joined (reason `a replacement for the lead's line (chain-spec 10)`; on a
  direct hop in it is fed by 18.4), said once a member: `LINE b%d step %d: replacement at 75%%: member %d (port %d) has
  carried %.2f MB of its %.2f MB (chain-spec 10)`.
- **90%:** a member with u >= 0.90 is `line_full` (said once: `LINE b%d step %d: member %d (port %d) at 90%% of its line's
  figure (%.2f of %.2f MB) (chain-spec 10)`), and 05.2's notice path takes it as one that gave notice (block_notice): a lead's
  place goes at that step's end to a trusted follower that may lead (`PROMOTE step %d: the member on port %d leads from the
  next step: the lead (port %d) is at 90%% of its line's figure (chain-spec 10)`; the ring's TAKE between two steps); a member
  at 90% that does not lead is released by BYE once another serves (`RELEASE step %d: member %d (port %d) released: at 90%% of
  its line's figure (chain-spec 10) (t %.1f s)`, gone 3). Neither is a fault or a flap.
- **A T_NOTICE "line"** (05.3's own guard) is 05.2's notice, unchanged.
  - **The guard in a chained session (round 332, mt-block v2.131; decision 156):** member-offer-spec 16's "checked after
    every answer sent" holds in the ring too: a chained member checks its 24 hours' bytes against C after every message it
    computes (its REPORT sent, its copies queued), as the star's member after every ANSWER. v2.94-v2.130 checked a chained
    session only at the 60 s count, so a chained member could pass C by a whole answer without its notice (BY4, round 329:
    2.77 MB served against C of 2 MB, no notice, no hand-over).
- **The over-WANT release counts as the want does (round 334, mt-block v2.132; decision 158):** I7's release above WANT
  (block_promote, every 8th step from 16: block-layer-spec 7's "above WANT, after a timing, the slowest follower is
  released") counts a member only when `over_want_counts` holds: FOLLOWING, no probe, no checker, no notice given (05.2), not
  `line_full` (90%), and not the lead whose 75% replacement was joined (`line_75`). These are the members the policy's want
  counts (it counts the 75% lead out while it is alone, which joins its replacement). It releases the slowest member it
  counted, never the lead; a member under notice or at 90% is block_notice's to release (its own line, once another serves).
  v2.43-v2.131 (the notice from v2.43, the 75% and 90% lines from v2.97) counted every FOLLOWING member that is no checker,
  so a lead under notice or at 90% and the replacement the want joined for it made 2 against WANT 1: the replacement was released at the first 8-step check after it went live, and
  joined again by I7's "no member left" rule (round 258), its catch-up paid twice. BY4 on v2.131: live at step 56, released
  at 56, joined again at 64, handed over at 94. BY3 on v2.130 and v2.131: live at step 71, released at 72 (the lead's 90%
  line in the same step), handed over at 94. The 75% lead is round 334's addition to round 332's proposal. The want counts
  that lead again once its replacement follows (others 1), so with the replacement FOLLOWING and the lead between 75% and
  90% an 8-step check would have released the replacement. BY3 never showed it: its replacement went live one step before
  the lead's 90% line.
  - **What it can change:** only a block with a member under notice or with a line figure the head knows: the suite's O2,
    O7, L3 and BY4 (a T_NOTICE: lowered, memory, the line's own guard), BY2, BY2b, BY3 and BY5 (MT_BLOCK_LINE_MB), and L1
    (its card's C of about 190 MB, never reached in 128 words). In every other case `over_want_counts` holds for exactly
    the members v2.131 counted, and the release picks the same member. O3's head asks no notice (no T_NOTICE, no `leaving`).
    The policy's own count (block_policy) is unchanged: it already left these members out.
  - **CH-I91:** the over-WANT release counts only the members the policy's want counts, and releases only one it counted:
    the replacement of a member under notice, at 90%, or a 75% lead is never released over WANT while that member serves.
- **Named (a departure from the plan's BY3):** with (1c) the planned move comes as soon as the replacement may lead when the
  lead's figure cannot hold its role, before 90%; 90% is the move's latest point.
- **Failure cases:** no candidate for the replacement (the lead leads on to its own guard); the replacement lost (the policy
  joins the next); 90% before a follower may lead (the lead leads on: the head never cuts it). From round 334: a replacement
  that may not lead yet (no match, I22) stays beside the lead under notice or at 90%, one member over WANT, until it may
  (named: no longer released and joined again); a 75% lead that loses the lead (I7's wins, or (1c)) counts again and the
  next check may release it over WANT (it no longer leads).
- **Invariant:** **CH-I58** the head's line rules end a session only by a release (gone 3: never a fault, never a flap) and
  never leave a block without a lead. **CH-I91** (round 334, above).
- **Tests:** the selftest's line `(plan 04.8, its fourth piece): the line's guard (75% with a lone lead only, 90% for a lead
  and a hold member, no figure never) ok`; BY3, BY4 (21.6). From round 334: the selftest's line `(round 334)`'s first part
  (`over_want_counts`: a follower counts; a probe, one not FOLLOWING, a checker, one under notice, one at 90% and the lead its
  75% replacement serves do not); BY3 and BY4 also fail on any over-WANT release of their replacement (`(port P) released
  (N live, ...`).

### 21.6 The suite's cases (with their pieces; written, not run)
- **BY1** (piece a): three blocks of two fake members, the ring (ring_env), 128 words: six BYTES lines; each member's head
  figure (out + in) within 1% of its own BYTES session line; block 1's lead's out within 1% of its prediction from the
  STEPTIME rows (each step's rows x width x 4 + 108 a message, times 2 receivers from its hop's direct step on, 1 copy and 8
  bytes before; its REPORTs 160 and RECVs 124 a message); REF_FAKE_C3.
- **TL5** (piece a; 04.7's, only when named: the mini's files): TL1's head and member, 128 words: the member's BYTES "from
  the head" within 1% of its rows x width x 4 + 40 a STEP (CH-I15: nothing but rows and control).
- **BY2** (piece c): the ring; block 2 given two members, the first fast (MT_BLOCK_FAKE_MS=10,100) with MT_BLOCK_LINE_MB=2.5
  (a hold role fits, an inner lead does not), the second unmetered (40,400): the LINE line moves the lead to the second, the
  first holds (it REPORTs), REF_FAKE_C3. BY2b: the first with MT_BLOCK_LINE_MB=1 (no role fits): released at its join, no
  step of it.
- **BY5** (piece c): MT_BLOCK_CHECK=always, block 2's given member and its candidates all MT_BLOCK_LINE_MB=2.5 (two networks,
  one kind): a CHECK b2 line without "line", a checker of block 2 joined, REF_FAKE_C3.
- **BY3** (piece d): block 2's lone lead MT_BLOCK_LINE_MB=2, one free unmetered candidate of block 2: `replacement at 75%`
  (between 1.3 and 1.7 MB carried), block 2's lead moves to it (a LINE leads line or a 90% PROMOTE; TAKE b2), no FLAP line,
  I3 (no step over its limit), REF_FAKE_C3. From round 334 (CH-I91): and no over-WANT release of the replacement.
- **BY4** (piece d): block 2's lone member with 05.3's offer (C of 2 MB: L3's figures) and MT_BLOCK_TEST_NO_LINE=1, one free
  candidate: its T_NOTICE "line", handed over (a PROMOTE "gave notice"), and no "the notice ended" line in its log (the head
  released it first). Named (decided while writing the case): real members (CH7's two blocks of the mini, [25,33) and [33,40),
  the ring), the text REF128: a fake member runs no offer watch (section 15), so it never has a C nor gives notice.
  **C of 1 MB from round 332 (decision 156):** with C of 2 MB the notice came at step 89 of 128 (the member's 24 hours' bytes
  2.01 MB, once 21.5's guard ran in the ring) and the answer ended while the replacement was still being fed (18.4's catch-up:
  messages 1-94, then 95-123 at step 123): no hand-over could come. MT_BLOCK_TEST_SERVED_MB 93.5 (C = floor(95 - 93.5) = 1 MB)
  brings the notice near step 25. **From round 334 (decision 158):** and no over-WANT release of the replacement (CH-I91),
  and the member's LINE session figure equals its BYTES session out + in, above 0 (21.2).

### 21.7 The line's lead rule behind a lab switch (after 04.10's piece a; specified 19 Nov 2026 before its code)
- **The founder (19 Nov):** a metered line must not cost a member the lead. Whether a member's line is a metered bundle is not
  the network's business (it may be one its owner renews at once): a metered member leads like any other.
- **Off by default, behind NEW `MT_BLOCK_LINE_LEAD=1` (named: a lab switch, never set by the program):** 21.4's (1c) (the lead
  placed where a member's line carries least: a lead whose figure cannot hold the lead's bytes moved, a metered lead moved to an
  unmetered member that may lead) and 21.5's `line_may_lead` (I7's promotion, the notice's hand-over and 22.3's demotion refusing
  a member whose figure cannot hold the lead's bytes, and a metered one while an unmetered member could lead). **Decided while
  writing (delegated):** line_may_lead's figure refusal goes off with its metered one: a member whose own ceiling cannot hold
  the lead's bytes leads like any other and the guard (below) prepares its replacement before it reaches that ceiling; kept
  alone, that refusal would still cost a small figure the lead.
- **Kept, unchanged by default:** the member's own guard of its owner's ceiling (05.3, LINE-I2: the owner's own setting on his
  own device); 21.5's guard (75%: a replacement joined for a lone lead; 90%: the lead's place handed over between steps, a hold
  member released), so a chain does not break when a member reaches its owner's ceiling; 21.4's join filter (1a) and its release
  at the join (1b) (a member whose figure cannot hold even a hold role); (2) the checker reads no line; (3) the feed's sources
  (not the lead's place); the count (21.2) and the figure (21.3).
- **CH-I16 by default:** no member whose reading gives a figure is joined, or kept after its HELLO_OK, for a hold role whose bytes
  exceed its figure (1a, 1b); a lead's figure is guarded by 21.5's 75% and 90% (CH-I58), not refused. With MT_BLOCK_LINE_LEAD=1,
  CH-I16 as 21.4 wrote it.
- **The cases:** BY2 (the lead moved by (1c): the rule's own test, meaningless without it), BY2b and BY5 run with
  MT_BLOCK_LINE_LEAD=1; BY3 passes by the 90% PROMOTE without it (its rule took either already); BY1 and BY4 do not touch it.
- **Tests:** the selftest's line `(plan 04.8, its fifth piece): the line's lead rule off by default (MT_BLOCK_LINE_LEAD unset or
  0: off; 1: on, a lab switch) ok`; BY2, BY2b, BY3, BY5.

### 21.9 As built (18 Nov 2026)
- **Piece a (mt-block v2.94 (plan 04.8), llama.cpp-mt-r278b\mt-block-r04-8a.exe by experiments\r04-8a-build.ps1,
  tools\mt-block\patches\r04-8a-count.py and r04-8a-suite.py; selftest ok):** 21.2 as written. NEW in the code:
  `line_role_bytes`, `line_role_copies`; HMem's `b_ctl_out`, `b_ctl_in`, `b_rows`, `b_steps`, `b_link_out`, `b_link_in`,
  `b_greeted` and Out's `nr`; Engine's `line_report` (from msg_in and the tag's check, before on_msg); the BYTES lines after
  stop_all; RingSess's `ctl_out` and `ctl_in`, ring_session's BYTES session line; member_v2's `sess_in` and `sess_chained`
  and its BYTES session line. The selftest's line: `(plan 04.8): line: a role's prediction for fixed figures (a hold member
  1308396, a star member 2584152, an inner lead of two receivers 3895812 bytes; a feed's reserve 860500.2) ok`.
  run_suite.py's NEW `BYTES_RE`, `BY_KEYS`, `bytes_of`, `member_bytes`, `by1_case` (BY1) and `tl5_case` (04.7's TL5, only
  when named); py_compile and lint_names.py clean; written, not run. Decided while writing (delegated): (1) the BYTES lines
  come after stop_all, so every session is closed and its count final (the BYEs of stop_all among them); (2) a probe is
  counted and never said; (3) a member's direction (out, in) is its line's view, the head's two halves beside it.
- **Piece b (mt-block v2.95 (plan 04.8, its second piece), llama.cpp-mt-r278b\mt-block-r04-8b.exe by experiments\r04-8b-build.ps1,
  tools\mt-block\patches\r04-8b-figure.py; selftest ok):** 21.3 as written. NEW in the code: `line_hello_field` (member_hello_ok's
  "line"; MT_BLOCK_LINE_MB and MT_BLOCK_TEST_NO_LINE), `line_read`, `line_figure`, `line_used`; Cand's `line_mb`, `line_t`,
  `line_met`, `card_c`, `card_met` (read_cards reads field 16); HMem's `line_F`, `line_met`, `line_said`; Engine's `line_spent`,
  `line_fig`, `line_metered`, `line_take` (hello_ok, after the join proof's figure, for a join and a probe). The selftest's line:
  `(plan 04.8, its second piece): the line's figure (HELLO_OK's "line" read ok, bad ones refused ok; the card's C the lower and
  a re-read with this head's count ok) ok`. member-offer-spec 16 gets the HELLO_OK's field. Decided while writing
  (delegated): (1) X is rounded down to 0.01 MB; (2) a "line" whose object does not read is no figure, said once in the head's
  log for a member (a probe's quietly); (3) a card's field 16 alone (no "line") gives F = the card's C.
- **Piece c (mt-block v2.96 (plan 04.8, its third piece), llama.cpp-mt-r278b\mt-block-r04-8c.exe by experiments\r04-8c-build.ps1,
  tools\mt-block\patches\r04-8c-roles.py and r04-8c-suite.py; selftest ok):** 21.4 as written. NEW in the code: `LineCand`,
  `line_lead_pick` (pure); FeedCand's `metered` and `fits`, feed_pick's order (an unmetered source first, one that cannot hold
  the feed never, b-1's lead only when it fits); Engine's `line_P`, `line_W`, `line_g` (set with est_kb from the prompt's
  positions, n_gen and the guesses, copied to every block), `line_lead_said`, `line_cand_said`, `line_inner`, `line_E`;
  hello_ok's release (1b) before the pipeline's check; run_head's `line_cand_ok` (1a: block_policy's pool and join_best) and
  `line_lead` (1c: every block's at step 0 before the ring's start, each block's own after); ring_fj_send's `feed_b` and each
  source's line. The selftest's line: `(plan 04.8, its third piece): the line's roles (a role's copies; a hold member fits and
  an inner lead does not ok; the lead moved to an unmetered member ok; a metered feed source last, one that cannot hold the
  feed skipped ok) ok`. run_suite.py's NEW `by_cands`, `by2_run`, `by2_case` (BY2), `by2b_case` (BY2b), `by5_case` (BY5);
  L3's member given MT_BLOCK_TEST_NO_LINE=1; py_compile and lint_names.py clean; written, not run. Decided while writing
  (delegated): (1) E's P is the prompt's positions (the start's joins come after the prompt is read), W n_gen, g the guesses
  (MTP's or the pipeline's count, as est_kb's); (2) at step 0 any member may take a metered lead's place, later only one whose
  answers matched and never differed and that I22 lets lead; (3) a lead that cannot hold its role and has nobody to give it to
  leads on (said once): the head never leaves a block without a lead; (4) a warm TAKE (17.9d's chain_take) takes I8's pick
  at once and (1c) corrects it between steps (named). **A fault found after the build (named; piece d's first edit):** I7's
  promotion (block_promote) and the notice's hand-over (block_notice) read no line: a faster metered follower whose line
  cannot hold the lead's bytes would be promoted at the next 8-step check and moved back by (1c) at the next step, again and
  again (BY2's shape). Fixed in piece d.
- **Piece d (mt-block v2.97 (plan 04.8, its fourth piece), llama.cpp-mt-r278b\mt-block-r04-8d.exe by experiments\r04-8d-build.ps1,
  tools\mt-block\patches\r04-8d-guard.py and r04-8d-suite.py; selftest ok):** 21.5 as written, piece c's fault first. NEW in the
  code: `line_guard_state` (pure); HMem's `line_75`, `line_full`; run_head's `line_e_lead`, `line_may_lead` (block_promote's
  promotion and block_notice's hand-over), `line_guard` (block_policy, after its live count: a member at 90% no live one, the
  75% replacement's reason); block_notice takes a member at 90% as one that gave notice (its own PROMOTE and RELEASE lines).
  The selftest's line: `(plan 04.8, its fourth piece): the line's guard (75% with a lone lead only, 90% for a lead and a hold
  member, no figure never) ok`. run_suite.py's NEW `by_lone`, `by3_case` (BY3), `by4_case` (BY4, real members: 21.6);
  py_compile and lint_names.py clean; written, not run. Decided while writing (delegated): (1) the 75% and 90% shares are of
  F (21.3), counted by this head (the member's own bytes for other heads are in F's re-reads only); (2) a checker at 90% is
  released as any hold member (its line, not its role; the policy draws again); (3) a lead at 90% with no follower that may
  lead leads on (CH-I58). This is the binary every 04.8 case (BY1-BY5) and 04.7's TL5 are meant to run on.
- **Piece e (mt-block v2.103 (plan 04.8, its fifth piece), llama.cpp-mt-r278b\mt-block-r04-8e.exe by experiments\r04-8e-build.ps1,
  tools\mt-block\patches\r04-8e-linelead.py and r04-8e-suite.py; selftest ok; 19 Nov, after 04.10's piece a):** 21.7 as written.
  NEW in the code: `line_lead_switch` (pure); run_head's `line_lead_on` (MT_BLOCK_LINE_LEAD read once); `line_lead` ((1c)) returns
  at once and `line_may_lead` returns true while it is off. The selftest's line: `(plan 04.8, its fifth piece): the line's lead
  rule off by default (MT_BLOCK_LINE_LEAD unset or 0: off; 1: on, a lab switch) ok`. run_suite.py: BY2's and BY2b's by2_run and
  BY5 with MT_BLOCK_LINE_LEAD=1; py_compile and lint_names.py clean; written, not run. Decided while writing (delegated): (1)
  line_may_lead's figure refusal off with its metered one (21.7); (2) the switch is read once a head process; (3) the version
  string names plan 04.8 (its rules), the binary holds 04.10's piece a too. Not verified: past the selftest (BY2, BY2b, BY3, BY5).
- **The warm TAKE's pick (round 417; open item G.15 (g); specified 27 Nov 2026 before its code; mt-block v2.161):** chain_take,
  when no member is named to it, takes the first member of the block's order that I8 would take (FOLLOWING, no checker, owing
  nothing older; chained with a key; not a fed joiner) and that is under no notice (05.2's `leaving`), not at 90% of its line's
  figure (`line_full`) and may lead by the line (`line_may_lead`: true for every member while MT_BLOCK_LINE_LEAD is off); with
  none, I8's pick as before, then EMERGENCY's (a block is never left without a lead). v2.70-v2.160 took I8's pick at once: a
  metered follower whose line could not carry the lead's bytes got the TAKE and (1c) moved the lead at the next step, a second
  TAKE for nothing, and CH-I97's rule did not hold at a TAKE. With MT_BLOCK_LINE_LEAD off nothing moves but where a member gave
  notice or is at 90% (CH-I97 now at the TAKE too). **CH-I99:** a warm TAKE names a lead under no notice, not at 90% and that
  the line lets lead, whenever the block holds one.
  - *Its second path (round 422, mt-block v2.162; found by BY6 failing on v2.161):* a TAKE comes also from ring_lead_check, when
    the answer the step used for a block is another member's than its CHAIN's lead (I8's pick at the step: the fastest follower
    owing nothing older, after a lead's loss the usual way): that path named the used answer's member, so BY6's metered follower
    got the TAKE on v2.161 too. Now, when that member is under notice, at 90% or not let lead by the line, the TAKE names the
    warm TAKE's pick above instead (every FOLLOWING member of the ring holds the block's messages, so any of them can send its
    rows on); when that pick is the CHAIN's own lead, still live, no TAKE is made (the lead stays: one kind, the same rows);
    with no such member, the used answer's member as before. The step's answer is the used one either way (one kind: the same
    rows); only who sends the hop's rows on changes. Pure `take_to_of(who_may, pick, who, lead)`. The warm TAKE's pick takes, as
    21.4's rule (2) does for (1c)'s moves, at step 0 any member, later only one whose answers matched and never differed and that
    I22 lets lead (established by the head's record, or a checker for it): pure `take_qualified_of(k, matches, mism,
    established)`; none qualifies: I8's pick as before (round 417's text above said only "may lead by the line"). BY6 (round 417)
    kept the default WANT 2, so its unmetered third was released at step 16 and nobody but the metered follower could lead at
    step 30 (v2.160's and v2.161's "leads on ... no other member can lead" is then the rule's own answer): it takes
    MT_BLOCK_WANT=3 (r422-suite.py). *Tests:* the suite's BY6 (the ring, MT_BLOCK_LINE_LEAD=1; block 2: a fast
  unmetered lead, a faster-than-the-third metered follower of 2.5 MB (a hold role fits, the inner lead does not: BY2's), an
  unmetered third; the lead killed at step 30): the TAKE names the third, no "LINE b2 ... leads" line after it, the text the
  reference's, I3; on v2.160 the TAKE named the metered follower and (1c) moved the lead after it (written down). Named: no case
  gives a TAKE a member under notice (a notice and a lost lead in the same step).
  NEW BY7 (round 963, open item G.15 (g); written, not run): BY6's three members of block 2 with the lead alive, and LF2's delay
  (80 ms on the hop into block 2's lead from step 30), so the block's lead moves while the old one is still in the ring and the
  step's used answer is another member's than the CHAIN's lead (ring_lead_check's case without a lost lead): the text the
  reference's, a move after step 30, and no TAKE and no "leads this block" line naming the metered follower; whom the pick names
  is written down. Its premise (the used answer comes before the slow rule's own TAKE) is read in the code, not seen.
- **04.8's rest:** the chooser's graph reads no line (named: (1c) corrects its leads at step 0); a warm TAKE takes I8's pick
  and (1c) corrects it between steps *(built in round 417: "The warm TAKE's pick" above)*; est_kb in the join HELLO stays 05.3's star estimate (a role's E is not sent) *(round 421, open
  item G.15 (d): not a fault. A member's role is not known at its join and changes inside the conversation (I7's promotion, a
  TAKE, the line's own moves, a demotion), so no role's E exists to send then; the join's estimate is an admission figure
  (LINE-I2: a join is refused when it alone would pass what is left of the day's commitment C). What a role really costs is
  guarded by the member's own count after every answer it sends: past C, T_NOTICE "line" and the hand-over, never a cut
  (member-offer-spec 16), so a role whose bytes the star's estimate under-counts (an inner lead with several receivers) passes C
  by at most the steps between that answer and the hand-over, inside LINE-I3's bound of one day's C; one it over-counts (a hold
  member) may be refused a join it could have carried, the cheaper error for an owner's metered line. With MT_BLOCK_LINE_LEAD=1
  the head's own rule (1) (CH-I16) and rule (4)'s 75% and 90% guard place the roles by each figure as well.)*; the
  figure's re-read needs a probe of members in use (discovery only); the BYTES lines once a conversation with turns; every
  case waits for its run.

## 22. A chain over hours, exactly (04.9; specified 18 Nov 2026 before its code)
*Section 11 says what plan 04's round 04.9 builds; this section fixes what the code needs, piece by piece, each written here
before its code, each its own mt-block version with its selftest line. B.10 (a handshake in place of the 2.5 s wait) is 04.4's
CHAIN_OK and FORMING, built (17.9c), and 04.12's across homes: nothing of it here.*

### 22.1 The pieces, in order
- a. **The member's notice and its pending restart** (22.2): C.7 (a), (c), (d) on the member's side. mt-block v2.98 (plan 04.9).
- b. **The lead's demotions** (22.3): a pending restart, a recent flap (B.15's head side), at the head; CH-I19 as built. v2.99
  (plan 04.9, its second piece).
- c. **The slow line** (22.4): C.5, the hop and the ready time measured per member, slow_rule's three moves. v2.100 (plan 04.9,
  its third piece).
- d. **Coming back and the directory's new member** (22.5): C.4 and B.13 on a direct hop in (a REPORT's answer time); the suite
  LF1-LF6 (22.6). v2.101 (plan 04.9, its fourth piece).

### 22.2 The member's notice and its pending restart (piece a)
- **The system's notice (C.7 (a)).** Windows: the console handler (member_ctrl) names its event: `ctrl-c`, `ctrl-break`,
  `console's close`, `log-off`, `shutdown`; macOS and Linux: `SIGTERM`, `SIGINT` (member_sig). Either way NEW
  `member_polite_exit(why)`: `MEMBER closing: the system's %s: every session told goodbye (chain-spec 11, 18.6)`; every chained
  session's links' queues emptied (2 s at most: its last message on its way first), BYE on every session (member_goodbye_all),
  200 ms (its receivers read what was sent), the process ends. Once: a second notice waits for the first's end.
- **The trap (plan 04.9).** A console process that has user32.dll or gdi32.dll loaded gets no log-off and no shutdown event.
  mt-block imports neither (dumpbin /imports, 18 Nov: mt-block-r04-8d.exe, the folder's llama.dll, ggml.dll and ggml-base.dll
  import neither), but a backend or a system library may load one at run time (NOT VERIFIED). So at MEMBER ready (its model and
  backends loaded) the member looks (GetModuleHandleW): neither loaded: the console handler alone, said `MEMBER: the system's
  notice by its console handler (user32.dll and gdi32.dll not in this process) (chain-spec 22.2)`; either loaded: it loads
  user32.dll itself (the console's two events are lost already) and keeps a hidden top-level window on a thread of its own, its
  functions by GetProcAddress (mt-block keeps no import of user32): WM_QUERYENDSESSION answered TRUE (it never delays the
  system), WM_ENDSESSION with wParam TRUE: member_polite_exit(`log-off` or `shutdown` by lParam's ENDSESSION_LOGOFF); said
  `... by its console handler and a hidden window (%s in this process) (chain-spec 22.2)`. A window that cannot be made: said,
  the console handler stays.
- **After a restart (C.7 (c))** the device's runner (04.11) starts the member again under the same key: section 11's coming back.
- **A pending restart (C.7 (d)).** NEW `restart_pending()`: Windows: the key `HKLM\SOFTWARE\Microsoft\Windows\CurrentVersion\
  WindowsUpdate\Auto Update\RebootRequired` opened read-only (KEY_READ: nothing written; present 1, absent 0, unreadable -1);
  macOS and Linux -1 (not read: named; NOT VERIFIED that a program can read it there without admin). Read at most once a minute;
  every HELLO_OK (a probe's and a join's) gains `"restart":1` while it is 1. NEW test switch MT_BLOCK_TEST_RESTART_PENDING=1.
- **NEW test switch `MT_BLOCK_TEST_SHUTDOWN=<N>`:** after its N-th computed message of a session (a chained session: once its
  copies are queued, as bye:N; an unchained one: after its answer is sent, at its loop's next turn, its send lock let go), the
  notice's own path: member_polite_exit(`shutdown (MT_BLOCK_TEST_SHUTDOWN, a test switch)`).
- **Failure cases:** the notice in the middle of a step (a loss at the head: the warm TAKE, 18.6); a second notice (waits);
  the window not made (said; the console handler stays); the key unreadable (no "restart"); a system that ends the process
  before the goodbye (a loss: section 11 (b)).
- **Invariant:** **CH-I59** a member told by its system that it ends says goodbye on every session before it ends, its last
  computed message on its way first (2 s at most).
- **Tests:** the selftest's line `(plan 04.9): the system's events named (ctrl-c, ctrl-break, console's close, log-off,
  shutdown) ok; a pending restart read (yes|no|unread); user32.dll in this process yes|no, gdi32.dll yes|no`; LF3, LF4.

### 22.3 The lead's demotions (piece b)
- **The head reads "restart"** at every HELLO_OK: HMem's and Cand's `restart`.
- **A recent flap (B.15's head side).** From the trust file (03.9's fields): a member whose last flap (last_flap) is within 7
  days (MT_BLOCK_TEST_FLAP_S's scale) and whose flap time has passed (it was let in) is demoted ("demoted, not banned": a
  follower that leaves costs nothing). Without a trust file no flap is known (as I22).
- **The demotion, between steps** (each block's policy, after the line's (1c)): when the block's lead is demoted (a pending
  restart, or a recent flap), the first FOLLOWING member in I8's order that is no checker, not leaving, not demoted, may lead by
  the line (line_may_lead) and may lead (at step 0 any; later: its answers matched and never differed, and I22's may-lead) leads
  from the next step: `LEAD b%d step %d: member %d (port %d) leads, member %d (port %d) follows: %s (chain-spec 11)`, why `a
  restart is pending on its device` or `it came and went in the last 7 days (flap %d; demoted, not banned)`. None: it leads on
  (said once a block). I7's promotion and the notice's hand-over skip a demoted member while one that is not demoted may lead.
  The chooser reads no demotion (named): this rule corrects its leads at step 0.
- **CH-I19 as built (no code):** no LINK_DOWN ends a member's session (the hop goes via head; the one release on it, a
  receiver's complaint against two leads, is gone 3, never a flap); the plan's excl 5 has no caller and is not added (named).
- **Failure cases:** every member demoted (the lead stays); no trust file (no flap known); a restart that becomes pending
  mid-answer (seen at its next HELLO_OK only; a member in use is asked again only by a probe: named).
- **Invariant:** **CH-I60** a demoted member leads only while no member of its block that is not demoted may lead.
- **Tests:** the selftest's line `(plan 04.9, its second piece): the lead's demotion (a pending restart; a flap 3 days old let
  in, one 8 days old not, one still kept out not; every member demoted: none moved) ok`; LF4, LF5.

### 22.4 The slow line (piece c)
- **The measures, on the head's clock (M5, m8).** For a direct hop b -> b+1 and each member m of block b+1: its hop delay
  d(m, i) = its RECV's arrival - b's lead's REPORT arrival of message i (the RECV goes on arrival, before the model), and its
  ready time r(m, i) = its REPORT's arrival - b's lead's REPORT arrival (hop, queue and compute); the medians of the last 8
  messages (the plan's trap: never one). A REPORT's comp_ms and next_rtt_ms are hints, never these.
- **slow_rule(k)**, between steps, every 8th step from step 16 (I7's rhythm), for each hop b -> b+1 that is direct (L b's lead,
  L' b+1's lead), at most one move a hop a check, each only when its saving over the answer's remaining steps (n_gen - k,
  a word a step: named) exceeds its cost, and only on two checks in a row (CH-I18):
  - (a) **a faster member of block b+1:** a FOLLOWING member f (no checker, not leaving, not demoted, may lead by the line, its
    answers matched) whose ready time's median over the last 8 messages it shares with L' is <= 0.8 x L''s: f leads from the
    next step (the order: the ring's CHAIN and TAKE by ring_lead_check). Cost: one step's time. `SLOW b%d step %d: member %d
    (port %d) leads: ready %.1f ms against the lead's %.1f ms, twice (chain-spec 11 (a))`.
  - (b) **b's warm follower with a faster link:** W (b's first follower, its newest CHAIN_OK saying its link to L' UP with its
    trip t_W) when t_W / 2 <= 0.8 x the median of L''s hop delay, W may lead (as (a)) and W's own compute is not slower than L's
    (its REPORT - RECV medians, when both known): W leads block b from the next step (TAKE). Cost: one trip (t_W). `SLOW
    b%d step %d: member %d (port %d) leads: its link to block %d's lead %.1f ms against the lead's hop %.1f ms, twice (chain-spec
    11 (b))`. Named: the warm link's trip half stands for its hop (its uplink's time not in it: a guess until 04.12).
  - (c) **the hop via head:** when the median of L''s hop delay exceeds 1.2 x (rtt(L) / 2 + rtt(L') / 2) (the head's two
    one-ways, HELLO_OK's trips): the hop goes via head for 32 steps (NEW HeadShared `ring_slow_until`; hop_up leaves it via head
    until then, then direct again and measured again). Cost none. `HOP b->b+1 via head (slow: %.1f ms against the head's %.1f
    ms, twice; chain-spec 11 (c)) at step %d`.
- **The 20% and "twice"** stay named guesses until 04.12 measures real lines (C.5's own words). **A floor (decided before the
  code, delegated):** each move also needs a saving of more than 10 ms a step (NEW named parameter, `slow_verdict` and
  `slow_hop_verdict`): on one PC's loopback the head's one-ways and a warm link's half trip are a fraction of a millisecond, so
  20% alone would move every hop via head and every lead to its warm follower on a hop's own checking time; the head's own
  forwarding (a hop via head) is not in "the head's two one-ways" either. 04.12's numbers set the floor.
- **Recorded per member (HMem):** `recv_t` (its RECV's arrival by message), `hopd`, `ready`, `comp` (its REPORT - its RECV),
  each the last 64; `link_rtt` (its newest CHAIN_OK's trip of its out link to b+1's lead, UP); `slow_wins`, `warm_wins`.
- **Failure cases:** a slow line that recovers during the timing (the twice rule: no move); fewer than 4 shared messages (no
  verdict); the hop via head by (c) whose line recovers (direct again after 32 steps); a member lost between the checks (its
  wins dropped).
- **Invariant:** CH-I18 (section 11): a mid-answer change is made only on two measures that show it ends the answer sooner.
- **Tests:** the selftest's line `(plan 04.9, its third piece): slow_rule's verdicts (a faster member twice, once, under 20%;
  the warm link; the hop via head; a saving under its cost) ok`; LF2, LF2b.

### 22.5 Coming back and the directory's new member (piece d)
- **What exists (read in the code):** a lost member keeps I19's exclusion (gone 1: 10 s, doubling) and 03.9's flap time; the
  policy's re-probe (MT_BLOCK_REPROBE_S, 60 s) and the cards (read every MT_BLOCK_CARDS_POLL_MS) make it a candidate again or
  add a new one; the spare rule (I7: expected 20% faster than the block's slowest, every 8th step) joins it; on a direct hop in
  it is fed (18.4); I7's promotion (20% faster on 4 of 8 steps, twice, matched answers) makes it lead. MT_BLOCK_JOIN stays a
  test hook (named).
- **The gap (a fault of 17.9c's code, named):** a member whose hop out is direct answers by REPORT (ring_report_answer), which
  records no answer time: I7's TIMED, its promotion and the spare rule's "slowest" never see a member of an inner block of a
  ring. Now ring_report_answer records t_ans[k] = the REPORT's arrival - its message's t_out (its RECV on a direct hop in, the
  STEP's last byte on a hop via head): its queue and compute, as an ANSWER's.
- **Coming back after a flap:** piece b's demotion applies (it follows; it leads only when no member that is not demoted may).
- **The spare's release above WANT (round 348, decision 194 (5); specified 20 Nov 2026 before its code; NEW CH-I94):** a
  fault of I7's code found by LF6's first run. I7's release above WANT took "the slowest follower, never the lead" among the
  followers alone, and a spare joins only when it is expected 20% faster than the block's slowest, which is often its lead.
  Above WANT the spare was then the slowest follower or the only one, and the release took it at the first 8-step check after
  its join, before I7's second measure could promote it (LF6 on v2.135: joined at step 40 as a spare, `TIMED 48` 10.6 ms
  against the lead's 40.6 ms, wins 1, `RELEASE step 48 ... released (2 live, 1 wanted ...)`). B.13 could never work at WANT 1,
  nor at WANT 2 whenever the block's follower was faster than the spare. A spare with fewer than 4 timed steps was ranked
  slowest (1e9) and released first. Now, at each 8-step check (pure `over_want_hold`), the release passes over a follower on
  its way to lead:
  - (1) one that this check measured 20% faster than the lead (wins 1 or more) and that may lead now (its answers matched and
    never differed, I22's may-lead, lead_may): the next check promotes it, or its wins fall to 0 and it may be released there;
  - (2) a spare (joined by I7's spare rule: `a spare: expected ...`) that is not timed yet (fewer than 4 steps shared with the
    lead in the window), within 16 steps of its join.
  - It releases the slowest counted follower (CH-I91) that is not passed over; with none, nobody at this check. The block stays
    one member over WANT for at most two checks (16 steps). Once promoted, the old lead is a follower and the slowest, and the
    next check releases it, as before.
  - **Failure cases:** the passed-over follower lost (the next check as before); its wins back to 0 (it may be released at the
    next check); a spare still not timed 16 steps after its join (released, as before); a follower 20% faster that may not lead
    (I22: no checker of its kind; not passed over: released as before); a dispute's third or a replacement with no timing
    (not a spare: ranked slowest and released as before).
  - **CH-I94:** the release above WANT never takes a follower on its way to lead: one measured 20% faster than the lead at
    this check that may lead, or a spare not yet timed within 16 steps of its join. A spare joined to replace a slower lead
    can lead (I7, B.13).
  - **What it can change:** only a check with more counted members than WANT and a follower so passed over. In round 344's
    whole suite three cases released above WANT: LF6 (the fault), J7 (the spare at 535 ms against the lead's 116, timed, wins
    0: released as before; the follower at wins 1 was not the slowest) and AP3's reader (wins 0 on every follower): their
    releases are unchanged.
- **Failure cases:** a member that restarts in a loop (the runner's crash-loop rule, 04.11; the head's flaps); a returning
  member that is slower (never joined: the spare rule).
- **Tests:** the selftest's line `(plan 04.9, its fourth piece): a REPORT's answer time recorded (its RECV to its REPORT) ok`;
  LF1, LF6. From round 348: the selftest's line `(round 348): the release above WANT passes over a follower on its way to lead
  ... ok`; LF6, J7, AP3 again.

### 22.6 The suite's cases (with piece d; written, not run)
- **LF1 (C.4):** three blocks, block 2 two fake members (lead MT_BLOCK_FAKE_MS=10,100; follower 40,400), MT_BLOCK_REPROBE_S=5,
  the candidates file naming both; the lead killed at step 20 by the head's fault switch and started again at once on its port
  (the same key file): the follower leads (TAKE b2), the old lead joined again after its 10 s exclusion (a joins line) and
  promoted within 32 steps of its join (PROMOTE), REF_FAKE_C3. Timing: ten passes. **From round 348 (decision 194 (2)):** it
  leads again within 32 steps of its join by I7's PROMOTE or by slow_rule (a)'s `SLOW b2 ... (port P) leads` line, whichever
  comes first; the case says which. Block 2's hop in is direct, so 22.4 (a) measures the same gain on the ready times: on
  v2.135 `SLOW b2 step 64` came 15 steps after its join at 49, at the check where I7's TIMED would have given its second win
  (TIMED 56: 10.3 ms against 40.4, wins 1). Both are 22.5's "makes it lead"; LF1 asked for one of them only.
- **LF2 (C.5):** the ring, block 2 two members, the hop into block 2's lead through a Relay (MT_BLOCK_ROUTES on block 1's lead,
  as CH17) with `delay 80` from step 30: a SLOW b2 (a) line naming block 2's follower by step 62 (twice 20%), REF_FAKE_C3.
  **LF2b:** `delay 5`: no SLOW line. Timing: ten passes. **From round 348 (decision 194 (3)):** both relays with the fine timer
  (relay.py `--fine-timer`: the relay process asks Windows for a 1 ms timer period, timeBeginPeriod(1), for itself alone;
  nothing else changes) and LF2b's delay 2: no `SLOW b` line and no `via head (slow` line. Named: on Windows' default 15.6 ms
  tick the relay's `delay 5` waited about 16 ms (asyncio.sleep(0.005) measured 14.9-18.5 ms on this PC; with the 1 ms period
  6.0-7.5 ms), so on v2.135 block 2's lead's ready went from 41.0 ms to 60.4 against its follower's 41.0: 32% faster twice,
  over the 10 ms floor, and slow_rule (a) was right to move it (`SLOW b2 step 48`). With the fine timer a wait of 5 ms
  takes 6.0-7.5 ms and the relay adds about 1 ms more (round 348's LF2: the relayed lead's ready 122.1 ms against its
  follower's 41.0 for `delay 80`), so `delay 5` would sit at the rule's own bars (20% of the fake member's 41 ms is 8.2 ms;
  the floor 10 ms): `delay 2` keeps the hop 5-7 ms under both, (a)'s and (c)'s. LF2's `delay 80` stays 80 ms and about 1
  more. The other relay cases (CH11, CH33 and CH34's frame, CS2, CS3, CS3b, CS4) keep the default tick (their delays lie far
  from their rules' bars; named).
- **LF3 (C.7 (a)):** block 2's lead MT_BLOCK_TEST_SHUTDOWN=30 with a follower: its `MEMBER closing: the system's shutdown` line,
  the head's "said goodbye" line, no step from 28 to 32 over 1.5 x the median of steps 18-27 and 33-42, REF_FAKE_C3. Timing:
  ten passes.
- **LF4 (C.7 (d)):** block 1 two members, the first MT_BLOCK_TEST_RESTART_PENDING=1: a LEAD b1 line (`a restart is pending`)
  at step 0, the second leads, REF_FAKE_C3.
- **LF5 (B.15):** a trust file giving block 2's first member a flap 3 days old let in (flap_until past): a LEAD b2 line (`came
  and went`); a Relay on one direct hop (block 1's lead to block 2's lead) set to `drop`: no FLAP line, the hop via head (a HOP
  1->2 via head line), REF_FAKE_C3.
- **LF6 (B.13):** MT_BLOCK_CARDS: block 1's lead slow (40,400); at step 30 the suite writes a faster fake member's card
  (10,100) into the folder: it joins block 1 as a spare (no MT_BLOCK_JOIN) and is promoted by step 64, REF_FAKE_C3. Timing:
  ten passes. **From round 348 (decision 194 (5), CH-I94):** it leads by step 64 (a PROMOTE, or a SLOW line, as LF1) and it is
  never released above WANT (its `(port P) released (N live` line: none).

### 22.9 As built (18 Nov 2026)
- **Piece a (mt-block v2.98 (plan 04.9), llama.cpp-mt-r278b\mt-block-r04-9a.exe by experiments\r04-9a-build.ps1,
  tools\mt-block\patches\r04-9a-notice.py; selftest ok):** 22.2 as written. NEW in the code: `member_polite_exit` (after the ring's
  sessions; `g_exit_once`), `ctrl_name`, member_ctrl's event and member_sig's signal, `os_notice_proc`, `os_notice_start` (said at
  MEMBER ready: `MEMBER: the system's notice ... (chain-spec 22.2)`), `restart_pending` and `restart_pending_cached` (advapi32 by
  a pragma), HELLO_OK's "restart", MT_BLOCK_TEST_RESTART_PENDING, MT_BLOCK_TEST_SHUTDOWN (ring_session after its copies;
  member_v2's `sd_due` at its loop's next turn). The selftest's line on this PC: `(plan 04.9): the system's events named
  (ctrl-c, ctrl-break, console's close, log-off, shutdown) ok; a pending restart read (no); user32.dll in this process yes,
  gdi32.dll yes`. **Found by the selftest:** the selftest's process (its backends loaded) holds user32.dll and gdi32.dll though
  mt-block imports neither: on this PC a member's console handler would get no log-off and no shutdown event, so the hidden
  window is the path that carries them (the plan's trap, now seen; which library loads them: not read). Decided while
  writing (delegated): (1) with either library in the process the member loads user32.dll itself (the console's two events are
  lost already); (2) WM_QUERYENDSESSION is answered TRUE at once (the network never delays its owner's shutdown); (3) the key
  is read at most once a minute; (4) MT_BLOCK_TEST_SHUTDOWN in an unchained session acts at the loop's next turn (its send lock
  would otherwise deadlock the goodbye). Plan 04's CODE anchor on member_ctrl follows its new text. Not verified: a real
  log-off or shutdown (a window's WM_ENDSESSION cannot be sent by the suite: LF3 calls the same path by the test switch).
- **Piece b (mt-block v2.99 (plan 04.9, its second piece), llama.cpp-mt-r278b\mt-block-r04-9b.exe by experiments\r04-9b-build.ps1,
  tools\mt-block\patches\r04-9b-demote.py; selftest ok):** 22.3 as written. NEW in the code: `flap_demote`, `DemCand`,
  `demote_pick` (pure); HMem's and Cand's `restart` (hello_ok, after the line's reading; a probe's renews a member in use of its
  key); Engine's `lead_said`; run_head's `demote_why`, `lead_demote` (after the line's (1c) in each block's policy, every
  block's at step 0), `lead_may` (in place of piece d's line_may_lead at I7's promotion and the notice's hand-over: the line's
  rule, then the demotion). The selftest's line: `(plan 04.9, its second piece): the lead's demotion (a pending restart; a flap
  3 days old let in ok, one 8 days old not ok, one still kept out not ok, the switch's scale ok; every member demoted: none
  moved ok) ok`. block-layer-spec I22's flap paragraph gets the rule. Decided while writing (delegated): (1) the demotion comes
  after the line's (1c) and never moves the lead onto a member the line refuses (line_may_lead); (2) the 7 days follow
  MT_BLOCK_TEST_FLAP_S's scale, as 03.9's other times; (3) a restart that becomes pending mid-answer is seen at that member's
  next HELLO_OK only (named). CH-I19 as built: the plan's excl 5 is not added (no caller).
- **Piece c (mt-block v2.100 (plan 04.9, its third piece), llama.cpp-mt-r278b\mt-block-r04-9c.exe by experiments\r04-9c-build.ps1,
  tools\mt-block\patches\r04-9c-slow.py; selftest ok):** 22.4 as written, with its floor. NEW in the code: `shared_medians`,
  `last_median`, `slow_verdict`, `slow_hop_verdict` (pure); HMem's `recv_t`, `hopd`, `ready`, `comp`, `slow_wins`, `warm_wins`,
  `link_rtt` (the RECV and REPORT handlers; any member's CHAIN_OK for its out link to b+1's lead); HeadShared's `ring_slow_n`,
  `ring_slow_until`; run_head's `slow_rule` (block 1's policy, before ring_hop_up); hop_up leaves a slow hop via head until its
  step. The selftest's line: `(plan 04.9, its third piece): slow_rule's verdicts (a faster member ok; under 20%, a saving under
  its cost, under the 10 ms floor ok; the hop via head ok; the shared and last medians ok) ok`. Decided while writing
  (delegated): (1) the 10 ms floor (above, written before the code); (2) (a)'s cost is one step's time taken as the lead's ready
  median, (b)'s one trip (the warm link's), (c)'s none; (3) (c) goes through 17.9c's LINK_DOWN path (ring_down_due) so its line
  is hop_up's `HOP b->b+1 via head (slow: ...) at step k`; (4) the steps left are n_gen - k (a word a step: named). Not verified:
  past the selftest (LF2, LF2b).
- **Piece d (mt-block v2.101 (plan 04.9, its fourth piece), llama.cpp-mt-r278b\mt-block-r04-9d.exe by experiments\r04-9d-build.ps1,
  tools\mt-block\patches\r04-9d-answer.py and r04-9d-suite.py; selftest ok):** 22.5 as written. NEW in the code: `answer_dt` (pure,
  on_answer's rule); ring_report_answer records t_ans and Cand::speed. The selftest's line: `(plan 04.9, its fourth piece): a
  REPORT's answer time recorded (its RECV to its REPORT ok; none without a RECV, at the prompt's step or on a replayed step ok)
  ok`. run_suite.py's NEW `lf_join_steps`, `lf_promote_steps`, `lf1_case` (LF1), `lf2_run` and `lf2_case` (LF2, LF2b),
  `lf3_case` (LF3), `lf4_case` (LF4), `lf5_case` (LF5), `lf6_case` (LF6); py_compile and lint_names.py clean; written, not run.
  Decided while writing (delegated): (1) LF1 and LF6 stretch the answer with MT_BLOCK_TEST_STEP_GAP_MS (150 and 100 ms) so the
  10 s exclusion, the re-probe and two TIMED windows fit in 128 words; (2) LF5's relay is on the member that leads after the
  demotion (the follower), so the dropped hop is the live one; (3) LF2 turns I7's promotion off (MT_BLOCK_PROMOTE=0) so the move
  is slow_rule's. This is the binary every 04.9 case and every 04.8 case is meant to run on (it holds both).
- **04.9's rest:** the hidden window's path seen only by the selftest's modules (a real log-off or shutdown is not run); the
  chooser reads no demotion and no slow line (between answers it re-plans by 04.6's rule only); the 20%, "twice", 10 ms and 32
  steps are named guesses until 04.12's real lines; a restart pending mid-answer is seen at that member's next HELLO_OK only;
  macOS's pending restart is not read; the runner's start after a restart (C.7 (c)) is 04.11's; every case waits for its run.
- **Round 348 (20 Nov 2026; decision 194, delegated; mt-block v2.136 (round 348: CH-I94), llama.cpp-mt-r278b\mt-block-r154.exe
  by experiments\r154-build.ps1, SHA-256 771f9e3f..0ee0, llama.dll 41daea23.. unchanged; selftest exit 0):** round 344's
  first runs of LF1, LF2b, LF6 and CS2 (plan 04.9's and 04.6's cases had never run: rounds 338 and 338d were cut before
  them). tools\mt-block\patches\r154-spare.py: 22.5's release rule (NEW pure `over_want_hold`, HMem's `spare_k`, CH-I94;
  the selftest's line `(round 348)`, t348ok in the exit code). r154-relay.py: tools\supervisor\relay.py's `--fine-timer`
  (off by default). r154-suite.py: CS2 (19.6), LF1, LF2, LF2b, LF6 (22.6), GK2 (block-layer-spec 7), Z1 and Z1k's heads
  (privacy-spec 5.6). Round 342's changes (PL-J5, CH-I93, and the suite's CH32 rule, a TAKE after the lazy one) lie on none
  of these paths: CS2 runs the star; LF1's and LF2b's TAKEs are a direct hop's (no lead named later on a hop via head); LF6's
  move is block 1's I7.
  Runs (results\r348, each registered before it ran): CS2, LF1, LF2, LF2b and LF6 ten of ten each (run A and run D's nine
  passes: CS2's median 1,263.1-1,264.5 ms against 1,216 predicted, every relay carrying bytes both ways; LF1 leads again by
  SLOW at step 64 every time, 15 steps after its join at 49; LF2's follower leads at step 48; LF2b no SLOW line, no slow hop
  via head; LF6 joined at 40, PROMOTE at 56, the old lead released above WANT at 64, the spare never); J1, J7 (its slow spare
  released at 16 as before), BY3, BY4 (REF128) and AP3 once each. Not run: CS2 and the LF cases on another PC or a real line.

## 23. When the model or the context runs out, exactly (04.10; specified 19 Nov 2026 before its code)
*Section 12 says what plan 04's round 04.10 builds (open item C.13's head side, B.18's leftover, the inventory's INV-8 E-12,
block-layer-spec I18's named shortcut); this section fixes what the code needs, piece by piece, each written here before its
code, each its own mt-block version with its selftest line. The founder's question Q19 is answered (decision 110 (4): "a long
conversation drops its oldest whole turns, keeps the first, keeps half the context"): the shortening is built and on by
default; section 12's "until he answers, the head ends the answer as today" no longer holds.*

### 23.1 The pieces, in order
- a. **Before asking** (23.2): MT_BLOCK_MODELS_STATUS read at the start; a fresh NOT_AVAILABLE refused before any member is
  joined. mt-block v2.102 (plan 04.10). Its case NA3.
- (Not 04.10, between a and b: 21.7, the line's lead rule behind a lab switch, v2.103.)
- b. **PAUSED and RESUMED** (23.3): C.13's head side, I18 in a chain. v2.104 (plan 04.10, its second piece). NA1, NA1r, NA2.
- c. **The record carries turns** (23.4): a replay, a redo and a REWIND across a turn (19.4's limit lifted: parking and a redo
  after a shortening need it). v2.105 (plan 04.10, its third piece). TR1, TR2.
- d. **Shortened, not ended** (23.5): B.18. v2.106 (plan 04.10, its fourth piece). SH1, SH2, SH2b; H5 changed.
- e. **Parked** (23.6): E-12. v2.107 (plan 04.10, its fifth piece). PK1, PK1r, PK2.
- **The cases' names:** section 12's AV1-AV3, LC1 and LC2 are named NA1-NA3, SH1 and SH2 here (AV1-AV7 name dir-emu's and
  tools\release's cases, LC1-LC4 the lab chain's checks of docs\end-tests.md); PK1 and PK2 stay.

### 23.2 Before asking (piece a)
- NEW `MT_BLOCK_MODELS_STATUS=<path>` (03.9's `D\models.status`, directory-spec 12.4's lines; the reading is directory-spec
  12b.1's, which plan 05.7's status lines reuse): read once at the head's start, after every block's identity is known and
  before any member is joined (no connection, no HELLO: 12b.2).
- **The reading** (`models_state`, pure): every block is UNKNOWN when the file is missing, unreadable, empty, larger than 1 MB
  or older than 60 s by its modification time against the system clock (AV-I4's 60 s; a file "from the future", a clock
  stepped, is taken as fresh). A line is a JSON object; the line whose `"model"` (32 lower-case hex) is a block's identity (its
  model_id: the hash a card's field 6 and `dir want` carry) gives that block's state, `"since"` and `"last_available"`; a block
  with no line, or a line whose `"state"` is none of AVAILABLE, SLOW, AT_RISK, NOT_AVAILABLE, UNKNOWN: UNKNOWN; a line that does
  not read: skipped; two lines of one block: the last (mt-node writes the file whole, one line a model). **The head's state**
  (decided while writing, delegated: 12b.1 was written for one block): the worst of its blocks' by 03.9's rank (NOT_AVAILABLE,
  UNKNOWN, AT_RISK, SLOW, AVAILABLE).
- **NOT_AVAILABLE:** the head ends before joining anyone: `END: the model is not available now (C.13): models.status says
  NOT_AVAILABLE for layers %d-%d (block %s..) since %s, last available %s: refused before any member is used (chain-spec
  23.2)` (the file's unix seconds, `-` when absent), the same on stderr, the out file's `WORDS 0` lines as I16's refusal writes
  them, exit code **6** (12b.2's REFUSED code: run_head's other returns are 0 and 1, a member's 3 and 7; the status line REFUSED
  is 05.7's).
- **Any other state:** it tries, said once: `MODELS: models.status says %s for this head's blocks (%s) (chain-spec 23.2)`
  (each block's state), or `MODELS: models.status %s: UNKNOWN, tried (chain-spec 23.2)` (missing, unreadable, stale).
- **Failure cases:** a file being rewritten at the read (mt-node renames a whole file in: the old or the new is read); a line of
  another model (ignored); a stale NOT_AVAILABLE (UNKNOWN: tried, AV-I4).
- **Invariants:** AV-I4 (directory-spec 12b.2); **CH-I61** a refused question has joined no member (no HELLO left the head).
- **Tests:** the selftest's line `(plan 04.10): models.status read (NOT_AVAILABLE for one block of three: refused; AT_RISK with
  a block without a line: UNKNOWN, tried; a stale file: UNKNOWN; a bad line skipped) ok`; NA3 (23.7).

### 23.3 PAUSED and RESUMED (piece b)
- **When:** a block's wait for step k (block 1's in the step loop; block_wait for blocks 2..N) finds no member that can answer
  and no candidate it can join within the cold path's budget (5 s and the connect and greeting deadlines, as today), and
  MT_BLOCK_LOCAL is not set (a one-block lab head with it computes the block itself, as before). Today's `END: no member for
  layers X-Y` is replaced, one block or a chain alike (12b.3's S2 is a one-block head). The start's `END: no member could be
  joined at the start` is unchanged (a model that is not there at the start is 23.2's).
- **The step in flight** is not shown and waits in the block's log (a refinement of section 12's "dropped", named): no word of
  it was resolved (a step's words are resolved only after every block answered it), so nothing is half-shown; the holder that
  joins is fed the log as any joiner and computes the step in its own messages: the text goes on as the uninterrupted run's
  (CH-I2, I2).
- **PAUSED** (once a pause, in block 1's events without a prefix): `PAUSED: no member for layers %d-%d (C.13): the answer stops
  at word %d; step %d waits for a holder (chain-spec 23.3) (t %.1f s)`. The pause's clock starts then and stops only when that
  block answers a step again: a holder that joins and is lost before it answers leaves the same pause going (section 12: the
  clock does not restart).
- **The watch** (on the step loop's thread; the head's lock let go while it waits): every second the head reads its candidates
  (read_cands: the candidates file and the cards) and, with nobody on the way, joins the best free one (join_best: never one in
  a fault's exclusion, I19; a released one may come back, round 258), said `PAUSED: a holder of layers %d-%d is joined (port
  %d) after %.1f s (chain-spec 23.3)`; the block's wait then runs again (its cold path: the joiner fed as any joiner, its
  catch-up deadline, the EMERGENCY wait).
- **The other blocks' sessions** stay (the head's PING every 30 s; a member's own A1 rule ends a place without a STEP after
  120 s, 30 s while it is FULL: capacity-spec A1) up to NEW `MT_BLOCK_PAUSE_KEEP_S` (default 110, under A1's 120 s), then are
  let go: BYE to every member of every other block (gone, no fault), their addresses kept, said `PAUSED: the other blocks'
  sessions let go after %.0f s (MT_BLOCK_PAUSE_KEEP_S) (chain-spec 23.3)`. A member that ends its place itself meanwhile is lost
  as today (its block meets this section at the next step).
- **The resume:** before the let-go a holder found is joined into the kept chain (above). After it, a holder found starts the
  chain replay (18.5): every block's members, the let-go ones joined again by their kept addresses, in new sessions (under a new
  ch with the ring on), the head's record replayed ahead, the step computed again, the text standing (its REPLAY line names the
  pause); the paused block's holder is joined by its wait's cold path at the replay's step 0. The answer's chain replays stay 2
  at most, a pause's among them (named); in the star the same path (the redo's without its RETRACT).
- **RESUMED** when the paused block answers its first step after the pause: `RESUMED after PAUSED: %.1f s (layers %d-%d, step
  %d) (chain-spec 23.3)`.
- **The end:** NEW `MT_BLOCK_PAUSE_MAX_S` (default 600, a named parameter: what the person is shown meanwhile is the program's,
  05.7's status lines) after the pause began: `END: the model is not available (C.13): no member for layers %d-%d for %.0f s
  (MT_BLOCK_PAUSE_MAX_S); the journal is kept (chain-spec 23.3)`; the answer ends as at any END (its votes waited for, every
  member told goodbye, the out file's TEXT the words resolved); MT_BLOCK_JOURNAL's file holds every resolved step, so
  MT_BLOCK_RESUME goes on from it later (block-layer-spec 9).
  - **Made exact (round 332, mt-block v2.131; decision 156):** the pause's clock bounds every wait inside it. A holder joined
    or on its way (the watch's join, the block's EMERGENCY join) whose connection, greeting or first answer is not done at
    MAX_S does not hold the END back: no join is started past it, the cold path's and the member's waits end at it, and
    that member is not dropped as a fault (the answer ends; its END line says the pause's seconds). Why: in v2.104-v2.130
    those waits ran their own budgets (5 s + the connect and greeting deadlines; a refused connection on Windows takes about
    2 s), so the END came late by one or two joins: NA2 (round 329), its block's two killed members back as candidates when
    their 10 s exclusion ended at 9.9 s, each dialled in vain: END after 14.0 s where 23.7 wants 10-11 s. **CH-I90:** a
    pause ends by MT_BLOCK_PAUSE_MAX_S plus at most the step loop's own slice (a second), whatever a join in flight holds.
  - **The ring's wait for rows over a direct hop in too (round 334, mt-block v2.132; decision 158):** block_wait's wait for a
    step whose input came over a direct hop (17.9d: I4 counted from the RECV of the step's last message; the rows lost past
    the step's deadline + 10 s, or the hop dead) ends at the pause's end as the other waits do. Its verdict is one pure
    function, `din_verdict(now, every RECV in, the last RECV, D, its cap, the hop dead, the pause's end)`: the pause's end
    first (2: no fault, no `END: the rows of step %d never came ...` line, no chain replay asked; the wait gives way to
    pause_wait, which says the END), then the verdicts of v2.131 in their order (0: every RECV in and no REPORT within D after
    the last, the member dropped as before; -1: a RECV missing past the cap, or the hop dead: the chain replay or the END as
    before; 1: wait on). Its sleeps end at the pause's end too (pause_cap). With no pause of that block (the end 0) it is
    v2.131's wait. v2.131 left this wait on its own budget (decision 156 (4), named): a holder joined in a pause whose step
    came over a direct hop could hold the END back by the step's deadline and 10 s. CH-I90 holds for it. Its tests: the
    selftest's line `(round 334)`'s second part; NA1r passes through this wait inside its pause (its holder fed messages
    1-40 from block 1's out log, step 40's input over the direct hop 1->2) far from its 120 s end, so it checks the wait
    unchanged before the end. Named: no suite case reaches the pause's end inside this wait. *(Round 417, mt-block v2.161; open
    item G.29 (i): that end says its line, `RING step %d: a pause ended inside the wait for its rows over hop %d->%d (member %d,
    port %d): no fault, no chain replay (chain-spec 23.3, CH-I90)`; the suite's NA4 (named NA3 at first, a name the suite had:
    round 422) reaches it: NA1r's chain, MAX_S 10, the new
    holder of block 2 a slow fake member (400 ms a message) started at once, so its catch-up of 40 messages outlasts the pause:
    the line once, the END 10-11 s after PAUSED, no chain replay line, no `END: the rows of step` line.)*
  - **The watch's last resort (round 354, mt-block v2.137; decision 198 (5)-(10); specified 20 Nov 2026 before its code;
    block-layer-spec I19c):** when the watch finds no free candidate outside a bar (at its first look, at once when the
    pause begins, then every second), it joins one barred only by a loss
    (`pause_waive`, pure: none free outside a bar, not in use, the line's rule (21.4) passed, barred now, its bar no later
    than its loss's end `loss_until`, not waived before in this pause), the one it expects fastest (join_best's order),
    said `PAUSED: a holder of layers %d-%d is joined (port %d) after %.1f s: its bar for a loss (%.1f s left) waived, the
    block has no other candidate (chain-spec 23.3, CH-I95)`; that join's greeting passes its key's bar when it is a loss's
    (finite: never the conversation's). Once a pause for each block and candidate (the set cleared when a pause starts and
    at RESUMED). It is a join as the watch's others: its connection, greeting and feed inside the pause's clock (CH-I90);
    lost again, its doubled bar holds to the end. Not with a tier's request (TIER-I8's order reads the bars: named) and
    not after the let-go at KEEP_S (the resume is the chain replay, whose cold path waives nothing: named; by then a first
    loss's 10-80 s bars have ended). *(Round 421, open item G.29 (u), their reasons:* a tier's order (tiers-fairness-spec 8)
    takes only a member that can serve the tier now, and a loss's bar is that order's reading of "not now": waiving it inside the
    order would break TIER-I8 for every tier request, so a tier's paused block waits for its order's next free member or its END;
    after the let-go at KEEP_S the conversation's state at the members is gone and its resume is the chain replay, a cold start
    whose joins see no paused block to waive for, and a loss's bar of the first four losses (10 to 80 s) has ended by then.)*
    - Why: the bar is 10 s at a first loss, the suite's MAX_S 10 s too, and the doubling reaches 600 s, the default MAX_S,
      at the seventh: a block whose only holder dropped once paused to its END or raced it. H5 on v2.136 (rounds 350 and
      353): its holder joined again after 9.9 s, caught up, and END came 0.1 s later.
    - Considered and refused: (a) END held back while a joined holder catches up: MAX_S is the person's bound (CH-I90,
      decision 156), and a holder that joins in the last second with a catch-up of tens of seconds on a CPU member would
      hold it far past MAX_S again; (b) a bar capped by MAX_S (or its half): with the suite's 10 s it still brings the
      holder near the end, with 600 s it changes nothing before the seventh loss, while the watch's next look needs no
      figure; (c) no bar for a block's only holder: the bar would no longer choose when a fresh candidate comes during
      the pause, and a member that fails at once would be dialled every second until MAX_S.
    - **CH-I95:** a pause never waits out a loss's bar when that candidate is its block's only way back: it is tried at the
      watch's next look, once a pause; a candidate barred for the conversation, by a ban or past its loss is never tried.
      *A key's other addresses (round 499, open item G.29 (v); mt-block v2.179):* a loss's end goes with its key's bar (I19b) to
      every address that shows the key (its greeting, its card: a relay's route too), so a lost holder reachable another way is
      that last resort as well; before v2.179 the other address carried the bar and no loss's end, and was refused as barred
      past its loss (seen by reading in round 355). A key's exclusion for the conversation, a ban or a card's end carries none.
    - Tests: the selftest's line `(round 354, CH-I95)`; NEW PW1 (block 2's only member behind a relay that drops every
      connection at step 40 and takes new ones at once: one waived join, RESUMED within 5 s of PAUSED, no END, I1,
      REF_FAKE_C3) and PW2 (the relay kept down: one waived join and no second, the END 10-11 s after PAUSED, no RESUMED);
      NA1, NA1r, NA2 (each killed member tried once, refused; NA1's new member and NA2's END as before).
      NEW PW3 (round 963, open item G.29 (v); written, not run): one key behind two addresses. Block 2's only member is reached
      through two lab relays; the head starts with the first, the second is a candidate of the block (MT_BLOCK_WANT 1). The first
      drops every connection at step 40 and stays down: one waived join naming the second address, RESUMED within 5 s of PAUSED,
      no END, I1, REF_FAKE_C3. Before v2.179 the second address carried the key's bar and no loss's end: the END at MAX_S.
- **I18 in a chain:** MT_BLOCK_LOCAL stays the one-block lab switch it is (refused in a chain: 16); a chain never computes a
  member's block on the head; PAUSED is its answer (block-layer-spec I18's line).
- **Failure cases:** the holder lost during its feed (the pause goes on, its clock not restarted; the next candidate at the next
  second); a candidate that refuses (NO_ROOM, BUSY: gone as today, the next one); a candidate in a fault's exclusion (not joined
  before it ends, I19; from round 354 one barred only by a loss is its block's last resort, once a pause:
  CH-I95); every other block's sessions ended by their members' A1 rule before KEEP_S (their blocks pause in turn
  at the next step and join their candidates); the chain replay refused (a third replay of the answer, or, before 23.4, a replay
  after a turn: 18.5's and 19.4's END lines); MAX_S passed (the END above).
- **Invariants:** **CH-I20** (section 12) a PAUSED answer shows no word that a later RESUMED run would not show (a word is
  resolved only from every block's answer); **CH-I62** a pause holds no session of another block longer than
  MT_BLOCK_PAUSE_KEEP_S; AV-I5 (directory-spec 12b.3); **CH-I95** (round 354, above).
- **Tests:** the selftest's line `(plan 04.10, its second piece): the pause's clock (wait, let go at KEEP_S, end at MAX_S; one
  block lets nothing go) ok`; NA1, NA1r, NA2 (23.7).

### 23.3b The pause's load-ask (the audit's finding 10, mt-block's half (b); member-offer-spec 17; directory-spec 15.2; specified 19 Nov 2026 before its code)
- **When:** a block PAUSEs (23.3) and the head has MT_BLOCK_NODE_CTL (its node's control port, as 19.3b's).
- **What:** `dir load-ask <the block's identity> <its first layer> <its last layer>` (directory-spec 15.2's line, the block named by
  field 6's way: the paused block's model_id, split, last).
  - Sent at the pause's start and every 60 s while it lasts (every block's pause: a second block's keeps the clock).
  - One line on one connection, its first answer line read within 3 s (node_ctl_ask), on a thread of its own (detached; it
    touches only its job).
  - The pause's wait (every second) logs the answer once: `LOADASK b<b>: <the answer> (member-offer-spec 17)`, `no answer from
    the node` when none came.
  - Nothing waits on it. The pause's own clock (KEEP_S, MAX_S) and its candidates' reads stand, and a holder that loads comes as
    any holder does (23.3's join and RESUMED).
- **Its rate:** one ask in flight at a time, and the next 60 s after the last was sent (DSK-I2 is the node's: at most 2 holders a
  part a minute).
- **Named:** the ask names the paused block's own range; a disk part of a larger run is not that part (no slice by unit here);
  an answer still in flight when the pause ends is not logged.
- **Failure cases:** no MT_BLOCK_NODE_CTL (nothing asked); the node down (`no answer from the node`, asked again 60 s later); the
  node's `busy:`, `none:` or `bad:` (logged, asked again 60 s later).
- **Invariants:** **CH-I82** a load-ask never delays a step or the pause's clock (no node line in the step loop's thread);
  **CH-I83** without MT_BLOCK_NODE_CTL, or without a pause, the head's lines and steps are v2.127's.
- **Tests:** the selftest's line (block-layer-spec 8e's). The suite's DK1 (member-offer-spec 17's Tests):
  - setup: a fake three-block chain whose block 2's two members are killed at step 40; a stand-in control port records the
    lines it gets and answers `ok asked 1 0123456789abcdef`; MT_BLOCK_PAUSE_MAX_S=300;
  - wanted from the stand-in: a `dir load-ask` of block 2's identity, 30 and 34 at the PAUSED line, and one 55-75 s later;
  - wanted from the head: two `LOADASK b2: ok asked 1` lines; then a member of block 2 started by the case after the second
    ask: RESUMED, exit 0, the text the chain's reference.
- **As built (19 Nov 2026: mt-block v2.128 (the audit's finding 10); block-layer-spec 8e's As built; DK1 written, not run):**
  - 23.3b as written.
  - NEW: `LoadAskJob`, `loadask_run` (detached), `loadask_kind` (pure: the selftest reads directory-spec 15.2's four
    answers).
  - In run_head: `la_job`, `la_blk`, `la_next`; the ask is set due at the pause's start; pause_wait's loop sends and logs it.
  - Decided while writing (delegated):
    - (1) one ask in flight at a time;
    - (2) the answer is logged at the pause's next second;
    - (3) an answer still out when the pause ends is not logged;
    - (4) the ask names the paused block's own identity and range.
  - Not verified: DK1.

### 23.4 The record carries turns (piece c)
- **Why:** 19.4's turns left the head's record (`rec`, its replayable steps) without the turns' words, so an outvote after a
  turn and a chain replay after a turn ended the conversation (19.4's two END lines). Parking (23.6) replays the record of a
  conversation with turns, a pause's replay (23.3) may come after a turn, and a redo after a shortening (23.5) replays the
  record since the cut: each needs it.
- **A turn's step in the record** (jstep): NEW `turn` (1: a turn's step), `u` (its rows: the answer's last word when it was not
  fed, then the turn's words) and `ut` (1 when u's first row is that last word). A replayed turn's step: its rows u, no
  guesses, a prompt step (every row's state to MTP, its word from its last row), its place moved by |u| (a step's place moves by
  a + 1, a prompt step's by its rows); at its resolve, before its word: u from ut on into the history, the answer's words
  counted from 0 again, the turns' counters moved, `REPLAYED TURN %zu at step %d (chain-spec 23.4)` (a TURN line is said once a
  turn, the first time the turn is made).
- **A replayed answer's end** decides nothing while the record holds a next step (`more_replay`: k + 1 < the steps replayed):
  no turn is made and the conversation does not end there; at the replay's last step 19.4's rule runs as without a replay.
- **The redo (round 270) and the chain replay (18.5)** start the turns' counters at the record's start with the history and the
  text; 19.4's two END guards are removed.
- **The ring's REWIND to a turn's step** (17.9e): that step's rows are its record's u, it is a turn's step again, and the turns'
  counters are as at its send (kept per step beside pos_at).
- **Not changed (named):** MT_BLOCK_JOURNAL and MT_BLOCK_RESUME stay refused with a turns file (the journal file's S lines carry
  no turn's words). **Decided (round 510; open item G.18, under decision 246): the journal with turns is not built.** The journal is
  the one-shot head's tool of one answer (the lab's run_head); a conversation with turns is served by head-serve, and its resume
  after a restart is the engine's history with each answer's record (block-layer-spec 7z, HS-O2 (2a): the records carry this
  section's turn steps, HS-I31), so a second store of the same turns in the head's own file would be a second source of one truth.
- **A step cut at the answer's limit (round 481; two faults found while writing HS-O2 (2a), mended in v2.172):** round 340's PL-N1
  writes only w of a step's kept guesses when the answer's limit falls inside them (w <= a, its word t not written) and the head moves
  its place by w + 1; the record kept a and t alone, so a replay (the redo, 23.6's park, 23.3's pause, HS-O2 (2a)'s resume) placed the
  next step a + 1 after it whenever w < a, and the next turn's `ut` said 1 (the answer's last word first in u) though u held the turn's
  words alone, so the replayed history lost the turn's first word. Now the record keeps w (`jstep.w`, -1 when not cut): its place moves
  by w + 1 (rec_adv), its replay writes w guesses and not its word whatever the replayed answer's limit, and `ut` is 1 only when the
  answer's last word was written (not by a guess, not cut). Without guesses (a = 0) no step is ever cut this way, so every run without
  MTP or a writer is unchanged (the suite's cases); with guesses the replays after a cut answer now keep I2 (CH-I63).
- **Failure cases:** a REWIND to a turn's step (its u restores it); a turn's step replayed after a cut (its u is the segment's).
- **Invariants:** **CH-I63** a replay of the record sends every step's rows as they were first sent (a turn's step its u), so the
  new sessions hold what the first ones held (I2); CH-I49 (19.4) for sessions that never left.
- **Tests:** the selftest's line `(plan 04.10, its third piece): a turn's step in the record (its rows, its place, its words
  into the history) ok`; TR1, TR2 (23.7).

### 23.5 Shortened, not ended (piece d)
- **When:** a step about to be sent would pass the context (I16: its place + its rows > MT_BLOCK_CTX) with no step in flight
  (the replay ahead's flight resolved first, as today), or a turn's words would not fit after the answer (19.4's END today).
  Not in the writer's or MTP's pipeline (D >= 2: its END stays, named), not in a hidden exam (its END stays, named), and never
  with NEW lab switch `MT_BLOCK_SHORTEN=0` (named: today's END, for comparisons).
  "Not in a hidden exam" is read as the one-shot head's exam (MT_BLOCK_EXAM above 0, which head-serve refuses at its start). A
  served conversation's decoy (HS-O3: docs\plans\hs-o3-design.md 3.3 and its section 4's row) is a conversation of its own
  on the same members, and it is cut as a real conversation is (hs-o3-design 11.2's owed line, written in round 967).
- **The units** (token indices into the conversation H, the head's history): the first user message M1 = [0, F), F the index
  of the prompt's last `<|im_start|>` (answer 1's header; none: F = the prompt's length, named); turn j's unit U_j = [b_j,
  b_j+1), b_1 = F, b_j (j >= 2) the index of the `<|im_start|>` that opens turn j's user message (a turn's words begin
  "\n<|im_start|>user" or "<|im_end|>\n<|im_start|>user": 19.4; none in them: their first word, named); its answer from a_j
  (a_1 the prompt's length, a_j the end of turn j's words); the last unit ends at H's end.
- **The cut** (`shorten_plan`, pure), B = MT_BLOCK_CTX / 2 (room for 1,000 more positions in 2,048 before the next cut), J the
  current turn (a turn's words that did not fit: that new turn, its answer empty): kept = M1 + U_m ... U_J for the smallest m
  in [2, J] with |M1| + (|H| - b_m) <= B (whole turns: the template stays valid; the oldest dropped first, as every chat
  program does); none (the current turn alone too long): M1 + [b_J, a_J) + H[x, |H|) with x = max(a_J, |H| - r), r = max(1,
  B - |M1| - (a_J - b_J)) (the current answer cut from its start: named). **I16 at the end:** |M1| + (a_J - b_J) + 1 >=
  MT_BLOCK_CTX: `END: the first user message and the newest turn are %d positions, not under this conversation's context (%d):
  the conversation ends here (chain-spec 23.5)`.
- **The new prompt** K (the kept tokens) ends with H's last word (decided, not fed) or with the new turn's words. Every member of
  every block starts a new session (the chain replay's way: BYE, joined again by address, a new ch with the ring on); the
  head's front, heads, tail and MTP state are cleared and its record starts again with K as its prompt: K goes out as step 0 (in
  messages of at most 512, I16; no guesses; every row's state to MTP; its last row's word the next word). **Decided while
  writing (delegated), against section 12's "RESET to every member (an epoch change)":** a RESET in place would leave the head's
  per-block logs, digests, votes and feeds with positions that fall back to 0 inside a session (each assumes a session's
  positions only rise: a joiner fed across the RESET would be refused, ROLLBACK_REFUSED, and every message id after it would
  need a second numbering); new sessions cost one greeting a member once a cut (a cut every 1,000 positions or more) and reuse
  the chain replay's tested path. RESET stays the member's (round 278). **Confirmed (round 510; open item G.18):** under section 27 a cut is a recompute of
  the kept positions whichever way (the recurrent layers' state holds every position before it and cannot drop the oldest), so a
  RESET in place would save one greeting a member a cut and nothing of the recompute: new sessions stay the design.
- **The text and the words go on:** the words before the cut stand (the person saw them), n_gen counts the answer's words across
  the cut, the TOKENS line (a test switch) holds every word once, in the conversation's order. `SHORTENED: %d positions dropped,
  %d kept (the first user message's %d, %d newest whole turns%s) at %d positions (chain-spec 23.5)` ("; the current answer cut
  from its start" when it was); with MT_BLOCK_TOKENS=1 also `SHORTENED_TOKENS <K>`.
- **What the person sees (said with Q19):** the answer goes on past the context where it stopped before; from the cut on the
  model no longer sees the dropped turns (in one answer longer than half the context, the answer's own beginning): what it
  writes after the cut can differ from what a model with a longer context would write (the dropped part is forgotten, as in any
  chat program); the words before the cut never change. Its cost: K is computed again by every block (up to MT_BLOCK_CTX / 2
  rows: about 8 MB a copy on every lead of the 35B at 1,024 rows; tens of seconds of compute on CPU members).
- **The journal** (one answer: a turns file refuses it): a cut writes `K <x>` after the segment's S lines (K = the first prompt
  + H[x, |H|)); the new record's S lines follow, numbered from 0. A resume reads the segments: each segment's words from its S
  lines, its history its prompt and its words, the next prompt the first prompt and that history from x; the last segment is
  replayed with its prompt, the earlier segments' words are the text before it. A redo after a cut rewrites the journal file
  with the earlier segments' lines first.
- **Failure cases:** new sessions not all greeted within 10 s (as the chain replay: each block's wait meets it, its cold path,
  else 23.3's pause); a cut while an outvote waits for its redo (the redo first: the cut is made only at a send with nothing in
  flight); a second cut in one answer (allowed: each to half the context); the first message and the newest turn's header too
  long (I16's END above).
  - **The new sessions and the member's takeover (rounds 350 and 353; round 354, decision 198 (1)-(4)):** a member's new
    session at a cut comes while its old one may still be zeroing, so the member's I17 takeover meets it (the same instance
    and conv). Up to v2.136 that takeover could shut the new connection itself (block-layer-spec I17c: the old socket's
    number given again): the head saw it closed at once and the member's greeting could not be sent; with no other member
    of its block the answer PAUSED and, under I19's bar, ENDed (H5). Fixed in the member (v2.137, I17c); a member before it
    can still lose its new session there, a loss of that member (I19), and a paused block takes it back at the watch's next
    look (23.3's last resort, CH-I95).
- **Invariants:** **CH-I21** (section 12) as built: a conversation is never ended by its length while its first user message and
  the newest turn's header fit the context; **CH-I64** a cut never takes back a word shown and never sends a dropped token again.
- **Tests:** the selftest's line `(plan 04.10, its fourth piece): shorten: a fixed 6-turn history cut as the spec says (the first
  message and the newest whole turns; one answer longer than half cut from its start; too long: the end) ok`; SH1, SH2, SH2b, H5
  (23.7).

### 23.6 Parked (piece e)
- **When:** between two turns (19.4), while the head waits MT_BLOCK_TURN_GAP_MS after the turn's line (in the network: the
  person's time before the next question): NEW `MT_BLOCK_PARK_S` (default 300, a named parameter: a parked session holds a
  member's place; plan 05's capacity may lower it). A gap longer than PARK_S: at PARK_S, BYE to every member of every block,
  `PARKED: the chain's sessions released after %.0f s between turns (MT_BLOCK_PARK_S) (chain-spec 23.6)`, then the rest of the
  gap. A member's own A1 rule (120 s without a STEP) may end its place first: a block with no member left after the gap is a
  park too (`PARKED: block %d has no member after the gap (chain-spec 23.6)`). **Made exact by piece f (v2.111, specified
  19 Nov 2026 01:02 before its code):** only when one of that block's members said goodbye during the gap (A1's place ended, or
  its owner's goodbye); a block emptied by a fault (a member killed or cut) meets the turn's step as before (its EMERGENCY, its
  candidates, else 23.3's pause): a fault is no park, and FM's idle cells keep their rule.
- **The next turn:** every member released (and every one still in session: one ch for the chain) joins again by its address in
  a new session (a new ch with the ring on: m1); the record is replayed ahead (23.4: the turns' steps in it), the text, the
  history and the counters from the record's start; at the replay's last step 19.4's rule runs again (the gap waited once, the
  TURN line said once) and the turn's step goes out; `UNPARKED before turn %zu: %d members joined again in new sessions, %zu steps
  replayed ahead (chain-spec 23.6)`. With MT_BLOCK_CHOOSE=1 the re-plan (19.5) runs before the turn's step on the new sessions'
  measures (section 12's "chooses a chain again").
- **Named:** a park's cost is the record's rows once more on every block; a member that does not come back leaves its block to
  23.3's pause at the replay's step 0.
- **Failure cases:** a member gone during the gap (above); a replay that fails (the chain replay's and 23.3's paths); a gap under
  PARK_S (nothing parked: the same sessions).
- **Invariants:** **CH-I65** a parked conversation's next answer is the one its unparked run writes (the replay in the record's
  shapes: I2, CH-I63); **CH-I66** no session is held between turns longer than MT_BLOCK_PARK_S.
- **Tests:** the selftest's line `(plan 04.10, its fifth piece): the park's times (a gap under PARK_S: none; over it: at PARK_S)
  ok`; PK1, PK1r, PK2 (23.7).

### 23.7 The suite's cases (with their pieces; written, not run)
- **NA3** (a): the three blocks of CH_BLOCKS, one fake member each; a models.status the case writes, block 2's identity
  NOT_AVAILABLE and the others AVAILABLE, fresh: exit 6, the END line, no member's log with a JOIN, no STEPTIME. **NA3b:** the
  same file 70 s old: the head runs (its MODELS line UNKNOWN), exit 0, REF_FAKE_C3.
- **NA1** (b): the star, block 2 two fake members, MT_BLOCK_CARDS with every member's card; both of block 2's members killed at
  step 40 (the head's fault switch): the PAUSED line; 20 s after it the case starts a member of block 2 with its card in the
  folder: its join line, RESUMED within 1-5 s of its card, I1 (every step once), REF_FAKE_C3. **NA1r:** the same, the ring on.
  Timing (bounds): ten passes.
- **NA2** (b): NA1 with MT_BLOCK_PAUSE_MAX_S=10, MT_BLOCK_JOURNAL and no member started: the END line 10-11 s after the PAUSED
  line, exit 0; then a head with MT_BLOCK_RESUME=1 on that journal, given block 1's and 3's members and a new member of block 2:
  REF_FAKE_C3. Timing (bounds): ten passes.
- **The suite's default (named):** head(), chain_head() and chain_head_bg() set MT_BLOCK_PAUSE_MAX_S=10 unless the case sets it:
  a case that loses every member of a block ends 10 s later with 23.3's END line (FM's "none" cells: their END comes after the
  pause; fault_matrix.py's own comment "04.10's PAUSED is not built" is its owner's to change).
- **TR1** (c): the star, block 2 three fake members (WANT 3, MAX 3), a turns file of one turn, n_gen 48 an answer, block 2's lead
  MT_BLOCK_CHEAT=skip:N on a message of the second answer: a REDO line after the TURN 2 line, no END line, the text the same
  two turns' run without the cheat. **TR2:** the same with the ring (a REWIND after the turn).
- **SH1** (d): three blocks, one fake member each, MT_BLOCK_CTX=512, a turns file of 5 turns, n_gen 150 an answer,
  MT_BLOCK_TOKENS=1: a SHORTENED line or more, 5 TURN lines, no END line, exit 0, every SHORTENED_TOKENS line beginning with
  the PROMPT_TOKENS line's first F words (F from its SHORTENED line).
- **SH2** (d): one answer, n_gen 700, MT_BLOCK_CTX=512, MT_BLOCK_JOURNAL: a SHORTENED line with "cut from its start", WORDS at
  least 700, no END line, a K line in the journal. **SH2b:** SH2 again, its head killed once its journal holds a K line and 20 S
  lines after it; a head with MT_BLOCK_RESUME=1 on that journal and the same members: SH2's text.
- **H5** (d; block-layer-spec 10's case changed): MT_BLOCK_CTX=120, n_gen 300 on the real member: SHORTENED lines, no END line,
  WORDS at least 300; the member after it: REF64. **H5b:** the same with MT_BLOCK_SHORTEN=0: today's END line.
- **PK1** (e): three blocks, one fake member each, a turns file of one turn, n_gen 48 an answer, MT_BLOCK_TURN_GAP_MS=15000,
  MT_BLOCK_PARK_S=5: a PARKED line, an UNPARKED line, a second JOIN in every member's log, the text the same run's with
  MT_BLOCK_TURN_GAP_MS=0 (the reference, once). **PK1r:** the same, the ring on. **PK2:** MT_BLOCK_TURN_GAP_MS=3000: no
  PARKED line, the same text.

### 23.9 As built (19 Nov 2026)
- **Piece a (mt-block v2.102 (plan 04.10), llama.cpp-mt-r278b\mt-block-r04-10a.exe by experiments\r04-10a-build.ps1,
  tools\mt-block\patches\r04-10a-status.py and r04-10a-suite.py; selftest ok):** 23.2 as written. NEW in the code: `models_rank`,
  `models_state` (pure), `models_file_age_s` (the file's time against the system clock); in run_head the reading and the refusal
  after every block's Engine is made and before the members' block (no member added, no I/O thread started: CH-I61), its END
  line, the out file's WORDS 0 lines and `return 6`. The selftest's line: `(plan 04.10): models.status read (NOT_AVAILABLE for
  one block of three: refused ok; AT_RISK with a block without a line: UNKNOWN, tried ok; a stale file: UNKNOWN ok; a bad line
  skipped, a state not of the five UNKNOWN ok) ok`. run_suite.py's NEW `na_status`, `na3_case` (NA3, NA3b); py_compile and
  lint_names.py clean; written, not run. Decided while writing (delegated): (1) a chain's state is its worst block's; (2) the
  file is read once, after the model's load (every block's identity comes from the loaded file or the layout) and before any
  join; (3) a time ahead of the clock counts as fresh; (4) a line's `since` and `last_available` of 0 or none print `-`.
  **Changed by 05.7 (mt-block v2.108, block-layer-spec 9b):** the reading moved before the model's load (the identities from the
  file's tensor table or the layout), so (2) above no longer holds: a refused question loads nothing; the MODELS line is said
  once the events are open.
- **Piece b (mt-block v2.104 (plan 04.10, its second piece), llama.cpp-mt-r278b\mt-block-r04-10b.exe by experiments\r04-10b-build.ps1,
  tools\mt-block\patches\r04-10b-pause.py and r04-10b-suite.py; selftest ok):** 23.3 as written. NEW in the code: `pause_phase`
  (pure); run_head's `pause_keep_ms`, `pause_max_ms` (MT_BLOCK_PAUSE_KEEP_S, MT_BLOCK_PAUSE_MAX_S), `pause_t0`, `pause_blk`,
  `pause_k`, `pause_let`, `pause_again`, the lambdas `pause_wait` (the PAUSED line, the watch, the let-go, the END) and
  `pause_resumed` (the RESUMED line, from block_wait and block 1's use); block_wait's wait runs again after a holder found (its
  budgets from then); block 1's wait the same (`continue` of the step loop, the step's t_wait from then) and `pause_go` (its pause
  ending in the chain replay); the chain replay joins the let-go members again (`again after PAUSED`); today's two `END: no member
  for layers` lines replaced. The selftest's line: `(plan 04.10, its second piece): the pause's clock (wait, let go at KEEP_S ok;
  end at MAX_S ok; one block lets nothing go ok) ok`. block-layer-spec I18 gets its line. run_suite.py's NEW `na_members`,
  `na_new`, `na1_case` (NA1, NA1r), `na2_case` (NA2), and the suite's default MT_BLOCK_PAUSE_MAX_S=10 (`setdefault` in head,
  chain_head, chain_head_bg and tl_head); py_compile and lint_names.py clean; written, not run. Decided while writing
  (delegated): (1) a second block's pause while one is open keeps the first's clock (the answer stopped once); (2) at the let-go
  in the ring the head marks the ring not started (no TAKE for a lead let go: the resume is the chain replay, a new ch); (3) the
  let-go is a goodbye with no exclusion (gone 0), so the let-go members are joined again at once by the replay; (4) the END line
  gives the pause's seconds with one decimal (NA2's 10-11 s); (5) a pause in a hidden exam pauses alike (a decoy must look like
  work: E1). Not verified: past the selftest (NA1, NA1r, NA2; FM's "none" cells now END after the suite's 10 s pause).
- **Piece c (mt-block v2.105 (plan 04.10, its third piece), llama.cpp-mt-r278b\mt-block-r04-10c.exe by experiments\r04-10c-build.ps1,
  tools\mt-block\patches\r04-10c-turns.py and r04-10c-suite.py; selftest ok):** 23.4 as written. NEW in the code: `rec_rows`,
  `rec_adv`, `rec_hist` (pure); jstep's `turn`, `ut`, `u` (a turn's step recorded with the rows it was sent); run_head's `turn_ut`,
  `turn_made` (a turn made once: its TURN line and its gap), `tnext_at`, `tn_at` (beside pos_at, the ring on), `more_replay`; a
  replayed turn's step sent with its u as a prompt step, its place moved by its rows, at its resolve its words into the history,
  the answer's words from 0, the turns' counters moved and `REPLAYED TURN %zu at step %d (chain-spec 23.4)`; a turn made again at
  a replay's end says `REPLAYED TURN %zu at step %d (made again at the replay's end)` and waits no gap; the redo and the chain
  replay start the turns' counters at 0; the REWIND to a turn's step restores its u, turn_k and the counters; 19.4's two END
  guards removed. The selftest's line: `(plan 04.10, its third piece): a turn's step in the record (its rows ok, its place ok, its
  words into the history ok) ok`. run_suite.py's NEW `tr_turns`, `TR_REF`, `tr_ref`, `tr_case` (TR1, TR2); py_compile and
  lint_names.py clean; written, not run. Decided while writing (delegated): (1) a turn made again after a replay is said as
  REPLAYED TURN, never a second TURN line (the suite and FM read TURN lines once a turn); (2) the turn's gap is waited once a
  turn, the first time; (3) the journal file stays refused with turns (named, as 19.4). Not verified: past the selftest (TR1, TR2;
  CS3 and FM's idle cells run the turns' changed lines).
- **Piece d (mt-block v2.106 (plan 04.10, its fourth piece), llama.cpp-mt-r278b\mt-block-r04-10d.exe by experiments\r04-10d-build.ps1,
  tools\mt-block\patches\r04-10d-shorten.py and r04-10d-suite.py; selftest ok):** 23.5 as written. NEW in the code:
  `shorten_plan` (pure); run_head's `im_id`, `F0`, `t_b`, `t_a` (each turn's unit, pushed when a turn is made or replayed, cut back
  by a REWIND), the segment's `seg_pt`, `seg_text0`, `seg_gen0`, `seg_tnext0`, `seg_tn0`, `seg_tb0`, `seg_ta0`, `seg_start`,
  `tok_done`, `shorten_sw` (MT_BLOCK_SHORTEN), `jpre` (the journal's lines before the last cut: journal_rewrite writes them
  first), the resume's `rs_pt`, `rs_tok`, `rs_text`, `rs_gen`, `rs_cut` (the reader's K lines: `jsegs`); the lambda `shorten`;
  `cut_now` (before the dispute branches: the followers' votes on the last steps waited for, 2 s at most, then a cut only with no
  outvote pending); the cut before the next step and the cut with a turn's words; the redo, the chain replay and the REWIND from
  the segment's start; the TOKENS line across cuts; the journal opened for appending when it holds cuts. The selftest's line:
  `(plan 04.10, its fourth piece): shorten: a fixed 6-turn history cut as the spec says (the first message and the 2 newest whole
  turns ok; one answer longer than half cut from its start ok; too long: the end ok; a new turn's words with the newest turns ok)
  ok`. block-layer-spec I16 gets its line and case H5 its new rule. run_suite.py's NEW `sh_lines`, `sh1_case` (SH1), `SH_TEXT`,
  `sh2_case` (SH2), `sh2b_case` (SH2b), H5 changed (shortened, not ended; the member after it REF64), H5b (MT_BLOCK_SHORTEN=0);
  py_compile and lint_names.py clean; written, not run. Decided while writing (delegated): (1) new sessions in place of a RESET
  (23.5); (2) the cut is decided after a step's resolve, before the outvote's branches, the next step's rows taken as 1 + the
  most guesses (a cut may come up to that many positions early); (3) an outvote pending at a cut is redone first (the votes
  waited for 2 s); (4) the head's fault and join test switches count steps from the cut after it (the ones fired dropped,
  named); (5) H5 passes on "shortened, not ended" (its answer may end by its own end word before 300 words), H5b keeps the old
  rule. Plan 04.5's CODE anchor on the journal's first line follows its new text. Not verified: past the selftest (SH1, SH2,
  SH2b, H5, H5b).
- **Piece e (mt-block v2.107 (plan 04.10, its fifth piece), llama.cpp-mt-r278b\mt-block-r04-10e.exe by experiments\r04-10e-build.ps1,
  tools\mt-block\patches\r04-10e-park.py and r04-10e-suite.py; selftest ok):** 23.6 as written. NEW in the code: `park_at`
  (pure); run_head's `park_ms` (MT_BLOCK_PARK_S), `park_again` (the released members and those that said goodbye in the gap, by
  block); the turn's gap parked at PARK_S (the PARKED line; the ring marked not started first: no TAKE for a lead released); after
  the gap a block with no FOLLOWING member is a park too; the resume: every member (in session or in park_again) in a new
  session, the record replayed ahead from the segment's start, the UNPARKED line, the turn made again at the replay's end (23.4:
  its line and gap once); shorten's new sessions join park_again too (a cut with the turn's words after a park). The selftest's
  line: `(plan 04.10, its fifth piece): the park's times (a gap under PARK_S or equal: none; over it: at PARK_S) ok`.
  run_suite.py's NEW `pk_case` (PK1, PK1r, PK2; their reference tr_ref, the TR cases'); py_compile and lint_names.py clean;
  written, not run. Decided while writing (delegated): (1) a gap equal to PARK_S parks nothing (only a longer one); (2) the park's
  resume always replays the record (in the star the head could feed the log instead: one path for both shapes, named); (3) a
  member that said goodbye during the gap is joined again at the next turn; (4) the re-plan (MT_BLOCK_CHOOSE) runs again at the
  turn made again after the replay, on the new sessions' figures. This is the binary every 04.10 case is meant to run on (and
  04.8's BY cases: it holds 21.7's switch).
- **Piece f (mt-block v2.111 (plan 04.10, its sixth piece), llama.cpp-mt-r278b\mt-block-r04-10f.exe by experiments\r04-10f-build.ps1,
  tools\mt-block\patches\r04-10f-parkfix.py, on v2.110 (05.7, 05.8 and 05.10's mt-block halves came between); selftest ok):** 23.6's
  "made exact by piece f": NEW `park_block` (pure); the gap-end check parks an emptied block only when one of its members said
  goodbye in the gap. The selftest's line: `(plan 04.10, its sixth piece): a block emptied in the gap is a park only after a
  goodbye (no member and a goodbye: parked; no member by a fault: not; a member left: not) ok`. Why (found after piece e's build,
  named): FM's idle cells kill or cut a block's lead at the TURN line; with piece e's rule a block so emptied was parked and the
  whole record replayed, where the cells expect the turn's step to meet the fault (EMERGENCY, a cold candidate, or an END). This is
  the binary every case of 04.10, 04.8's BY cases, 05.7's MS1-MS2 and 05.8's CT1 are meant to run on (it holds them all).
- **The founder's word of 19 Nov 01:02, after these pieces were built:** a silent conversation parks in the member's RAM first
  (its state moved off the card, the next turn without a replay) and is released as 23.6's PARKED only after a while there
  (MT_BLOCK_PARK_RAM_S); that RAM step is not built here (owed with the audit's mt-block fixes): 23.6 is its release half.
  Built since: section 25 (mt-block v2.120).
- **04.10's rest:** the program's head (waiting for its user's next question, not a lab gap) calls the same park (named: the
  program's); the RESET in place of new sessions (23.5: not built, named); a journal with turns stays refused; MT_BLOCK_JOIN and
  the fault switches count steps from a cut after it; the 05.7 status lines (PAUSED, RESUMED, ENDED, REFUSED) are 05.7's; the
  stale "04.10's PAUSED is not built" comment in fault_matrix.py is its owner's; every case waits for its run.

## 24. A model held whole: its own user alone (decision 142; the audit of 19 Nov, finding 20; specified 19 Nov 2026 before its code)
- **The rule (decision 35, "a job that fits one device runs on one device", refined by decision 142):** (1) a device that holds
  a model whole answers its own user alone, with no member and no condition; the same for the owner's own paired devices and
  his friends' (decision 88's "own", 05.5's friends list): such a device holding the whole model may serve him as one member;
  (2) serving a stranger's request with the whole model on one member follows the trust rules already decided (the hidden
  exams and the ladder: integrity-spec; the tiers), and the asking device keeps its own front and output (and its tail: 04.7,
  privacy-spec 2.1), so no one member sees a whole conversation's rows; (3) the network never controls what a person does on
  his own device.
- **The own run (mt-block's half of (1)):** `mt-block head <model> <split> <n_gen> <out> -`: the member list "-" says no member
  is wanted. The program passes it when its device holds the model whole and has the room (the program's choice, not the
  network's). The head then:
  - checks that its file holds a tensor of every layer 0..last (one read of the file's tensor table), else refuses (below);
  - loads every layer where its own room puts them (block-layer-spec 8c's card rule, 7's RAM rule, each counted over the
    whole model: no layer is a member's), the experts as any head's (MT_BLOCK_EXPERTS_CPU);
  - joins, probes and greets no member, reads no models.status (no condition), draws nothing for integrity that needs a
    member (the I21 draw's line may still say "not checked": nobody else computes);
  - computes layers split..last itself from step 0, in a context of its own: I18's lab fallback made the program's path for
    this case. Named: it computes in three contexts with the rows between them (the front [0, split), the rest [split, last],
    the output) where one context would do; the cost is three graph launches a step and the rows copied on the device; one
    context is plan 07's to measure. MT_BLOCK_MTP's guesses (decision 101), the journal, the turns, the shortening and the
    status lines work as in a one-block run; MT_BLOCK_MTP=auto counts the head's own times only (named);
  - logs `OWN: this device holds the model whole (layers 0-%d): it answers its own user alone, no member (decision 142;
    chain-spec 24)` and at step 0 `step 0: this device computes layers %d-%d itself (decision 142: the model held whole;
    chain-spec 24)`.
- **Refused at the start (exit 1, before the model's load), each with its line `HEAD: no member wanted ("-") ...: refused at
  the start (chain-spec 24)`:** a layer the file lacks (`... but <file> holds no tensor of layer N: the model is not held
  whole`) or a file that cannot be read; MT_BLOCK_CUTS (a chain), MT_BLOCK_LAYOUT (a part file), MT_BLOCK_TAIL, MT_BLOCK_PIPE
  >= 2 (the local context keeps no copies: I18's named shortcut), MT_BLOCK_EXAM (a decoy must look like work at members),
  MT_BLOCK_WRITER (decision 105), MT_BLOCK_CANDIDATES, MT_BLOCK_PROBE or MT_BLOCK_CARDS (members wanted after all).
- **Not mt-block's here (named):** (1)'s second half, a friend's or an own device holding the whole model chosen as the one
  member: the chooser's (plan 04.6: one member whose blocks cover the model, by its route's OWN and the friends list); the
  one-member star already serves such a member, its integrity draw "not checked" when no other member of its kind exists
  (I21: the conversation goes on). (2) is today's star with one member. *Read on 28 Nov (round 465; open item G.20 (f)):* built
  since round 450: under head-serve's `choose` a member whose run is the whole block [split, last] (the device holds the model
  whole) is a card like any, taken within the reach (`mine`: its route's OWN; `friends`: the friends file) and joined as the
  block's member (19.3c); the head's own part (front, tail, heads) never leaves the asking device (decision 101). The three
  contexts of (1)'s first half stay named: one context would compute the same layers in another graph, so its text may differ
  from the chain's (a quality question: the founder's, with plan 07's measure on the card).
- **The text:** the same layers computed by the same code on the same device kind as a member's; the rows between the contexts
  are float32 as between a head and its members, so the text is the chain's (I2) when the prompt's first message fits one
  chunk (64 rows). A longer first message is decoded whole here (a member decodes it in chunks of 64: D4): its words may move
  near ties against a chunked member (round 180), named; the test owed compares with REF128.
- **Invariants:** **CH-I67** a head given "-" never joins, probes or greets a member; **CH-I68** a head given "-" whose file
  lacks a layer starts nothing (exit 1, before the model's load).

## 25. Parked in the member's RAM first (decision 143; the audit of 19 Nov, finding 19; network-core plan 4.7; specified 19 Nov 2026 before its code)
- **The rule (decision 143):** a silent conversation parks in the member's RAM first: after a turn the member moves the
  session's state (llama's per-sequence state: its attention cells and its recurrent state) from the card to its RAM and
  frees the card's share (its place: another head may take it); the next turn brings it back at once, with no replay. After
  MT_BLOCK_PARK_RAM_S in RAM (default 600 s), or sooner when the member's memory runs short (said), the session is released as
  23.6's park (BYE) and the next turn replays the conversation. 23.6 is the release half.
- **Why the head says when (a new control message):** the member cannot tell a turn's end from a slow step, and after a turn
  its cells may hold positions the head did not keep (the last step's refused guesses: MTP). A parked state can only come
  back as it was saved: the rollback snapshots of the last call (round 214) do not travel with it. So the head, at the start
  of a turn's gap, sends each member that said it parks **T_PARK** (type 26, a control message of 0 bytes, tagged as every
  control message, I23), its header's pos0 = **upto**: the positions the conversation keeps (the next turn's step begins
  there). The member rolls its session back to upto (the last call's snapshots: exact), then parks.
- **Who says it parks:** a member's HELLO_OK carries `"park":1` when it parks in RAM (not a batching member: its batches hold
  no sequence alone; MT_BLOCK_PARK_RAM_S above 0). A head sends T_PARK only to a member that said so; an older member gets
  nothing (it would read an unknown type as a broken protocol) and 23.6's BYE park at MT_BLOCK_PARK_S applies to it as before.
  The head sends T_PARK only in the star (the ring's sessions park by 23.6's BYE: named) and only with no step in flight
  (MT_BLOCK_PIPE 1). The head's lab switch MT_BLOCK_PARK_RAM=0 sends none (the PK cases of 23.7 keep testing the BYE park).
- **The member's park (in the session's own thread, between messages):** (1) upto must be within the session (0 <= upto <=
  its end) and the rollback to it possible (the last call's snapshots), else `PARK session %d refused: ...` and the state
  stays on the card; (2) the state's size (`llama_state_seq_get_size`) must leave 2 GB of free RAM, and the RAM it takes is
  locked (never paged to the disk: privacy-spec P2, Z-I7's rule), else refused alike (said); (3) the state copied
  (`llama_state_seq_get_data`; a fake member: its chain of 16-byte states), the card's cells zeroed and freed (member_zero:
  P1), the place released (its slot free for any join: its owner, head key, network, notice and tag state kept in the
  session's thread); log `PARK session %d: its state (%.1f MB, %d positions) in RAM, its place freed (decision 143; chain-spec
  25)`. The connection stays: PING is answered (PONG, tagged with the session's own counter), RESET drops the copy (zeroed)
  and the conversation starts again at its next STEP, a second T_PARK is nothing, BYE ends it, any other message ends it.
- **The next STEP (unpark):** a free place is taken as a join takes one (not while stopped or remade: member-offer-spec 14),
  the state set back into its sequence (`llama_state_seq_set_data`), the RAM copy zeroed and unlocked, the session's fields
  put back on that place; log `UNPARK session %d: its state back from RAM into place %d in %.1f ms (decision 143)`; then the
  STEP is checked and computed as any. No free place, or a state that does not set back: the session says BYE (released, said)
  and ends; its head meets a goodbye (23.6's replay, or its same-step replacement).
- **The release:** while parked the A1 idle rule does not apply (a parked session holds no place); at MT_BLOCK_PARK_RAM_S (a
  member's parameter, default 600 s), or when the member gives way to its owner (round 284's tight or squeezed memory: "sooner
  when the RAM runs short"), or at stop now: BYE, the copy zeroed, `PARK session %d: released after %.0f s in RAM (%s)
  (decision 143; chain-spec 25)`. Its head sees a goodbye in the gap: 23.6's "a block whose members said goodbye in the gap is
  a park" replays the record at the next turn.
- **With the witness messages (HS-O3; block-layer-spec 5's T_ENDC, T_WIT and T_WACK, and 8p; hs-o3-design 11.2's owed line,
  written in round 967):** in head-serve the answer's end goes first: the signed T_ENDC to each session, and each session's
  T_PARK only once its member's key has its T_WACK or 5 s from the T_ENDC have passed. Neither a T_ENDC nor a T_WACK is ever
  sent to a parked session (a parked member answers PING, RESET, STEP, T_PARK and BYE; any other message ends it); a first T_WIT that
  comes after its session's T_PARK is neither acknowledged nor listed (counted). A head without the witness messages parks as
  the next bullet says.
- **The head:** at a turn's gap (MT_BLOCK_TURN_GAP_MS in the lab, the user's wait in the program), before it waits: T_PARK
  (upto = the next step's pos0) to every member of every block that said park, `PARK: N members told to park the
  conversation in their RAM (upto P positions) (decision 143; chain-spec 25)`. At MT_BLOCK_PARK_S it releases by BYE only
  the members it did not tell to park (the others keep their RAM park); 23.6's PARKED line only when it released one. After
  the gap the turn's step goes to the parked members as to any (their unpark inside its deadline: named, the copy back of
  tens of MB is under 100 ms on a card; a slower one is a lag, I19).
- **Named:** a parked session counts as open for the context's remake when idle (member-offer-spec 14); a head that joins
  again in the same conversation while its session is parked gets a new session (the parked one is not its place any more:
  the takeover of I17 looks at places); the program's head calls the same at its own wait (the program's). A park never outlives
  its member's process nor its head's connection, by rule (round 460: block-layer-spec 7z's "A park across a restart", HS-O2): a
  member's restart costs its block's rows once more, a head's restart today's `resume`. *Read on 28 Nov (round 465; open item
  G.20 (c)):* the star and D 1 only: the ring is a lab switch (MT_BLOCK_RING, the profile's T) and the release's D is 1 (decision
  188), so every release session parks in its RAM; a head that joins again while its session is parked is a head whose connection
  ended, which in head-serve is a new head (HS-O2's (2b), rejected), so the parked copy is zeroed at that end; the park on a real
  member's state is verified: PR3 (round 332, v2.131: the text the gap-less run's, 317 characters) and round 460's HP4 (head-serve,
  real members: the answers the uninterrupted run's) and HP6 (head-serve's park in RAM at each `end` on a real member).
- **Built (round 510's reading; open item G.18):** decision 143's park is built (v2.120; v2.124's fault fixed in v2.131; PR3 on a
  real member), and so is the program's own park outside the lab's turn gap: head-serve sends T_PARK at each `end` (block-layer-spec
  7z; round 460's HP1 and HP3 on fake members, HP4 on real members of the mini: each a park in RAM at an `end` and its unpark).
- **Failure cases:** upto beyond the last call (refused, the state stays); the RAM short or the lock refused (refused); no
  place at the unpark (BYE); a set-back that fails (BYE, the place zeroed); the head gone while parked (the copy zeroed at the
  connection's end); stop now (BYE within its budget: the parked sessions are told by their own threads within a second).
- **Invariants:** **CH-I69** a parked conversation's next answer is the one its unparked run writes (the state set back byte
  for byte; the cells in the same order: a sequence's own stream); **CH-I70** a parked state never reaches the disk (locked)
  and is zeroed when it is dropped, released or taken back (P1, P2); **CH-I71** a member never holds a parked conversation in
  RAM longer than MT_BLOCK_PARK_RAM_S.
- **Tests:** the selftest's line (park_release's rules; a place saved and freed, then taken back on another slot, on a member
  state of two places); the suite's PR1 (three blocks of fake members, a turns file of one turn, MT_BLOCK_TURN_GAP_MS=15000:
  the PARK line at the head, a PARK and an UNPARK line at every member, no PARKED line, one JOIN a member, the text tr_ref),
  PR2 (the same with the members' MT_BLOCK_PARK_RAM_S=5: their release lines, the head's "PARKED: block ... said goodbye", a
  second JOIN at every member, the text tr_ref), PR3 (the real model, one member, the same turns: the text the gap-less run's:
  CH-I69 on a real state). PK1, PK1r and PK2 take MT_BLOCK_PARK_RAM=0.
- **As built (19 Nov 2026: mt-block v2.120 (decision 143), llama.cpp-mt-r278b\mt-block-r143.exe by experiments\r143-build.ps1;
  tools\mt-block\patches\r143-ramfold.py, r143-suite.py; its tests owed; llama.dll unchanged: llama_state_seq_get_size,
  _get_data and _set_data are the fork's own calls, read before the code: the recurrent memory's state_write writes the logical
  current state of a sequence whose rollback snapshots are pending and skips the layers it does not hold, and its state_read
  sets the rollback index back to 0):** NEW `T_PARK` (26), `park_ram_ms`, `park_ram_on`, `park_release` (pure), `SlotSave`,
  `slot_save`, `slot_restore`, `slot_save_wipe`; HELLO_OK's `"park":1`; the session loop's park (on T_PARK), its parked branch
  (PING, BYE, RESET, a second PARK; anything else ends it), its unpark (on a STEP), its release (in the 1-second wait: the A1
  rule and the head's idle limit do not apply while parked: a one-block head sends no PING), its end without a place; an
  error sent while parked takes neither its old place's send lock nor its tags. The head: `HMem::park_ok`, `ram_parked`,
  `queue_park`; the gap's T_PARK (the star, D 1, MT_BLOCK_PARK_RAM not 0) and its PARK line; 23.6's release at PARK_S skips
  a member told to park and its PARKED line needs one released; after the gap every `ram_parked` is cleared. Found while
  writing PR2 and fixed in its own build (v2.121, the audit's finding 11, a goodbye): the members that release themselves
  say goodbye in the gap, and 23.6's park joins them again by hand within 10 s; v2.112's greeting check by key refused them.
  Named: a parked session's tag counter goes on in its thread (its PONGs and its BYE are tagged as before); the unpark's time
  is inside the turn step's deadline (not measured: PR3); NOT VERIFIED on a real member: the state's size of a part's
  context (the attention cells of layers it does not hold may be counted) and the set-back's time (PR3).
- **A fault found by round 329 and fixed (round 332, mt-block v2.131; decision 156):** from v2.124 (plan 09.3's
  tools\mt-block\patches\r09-3-slice.py) the member's T_PARK branch saved and freed the place but never parked: that patch put
  a comment in the middle of the branch's last line, so `parked = true`, the park's clock, the last step's record (rp_pos0,
  rp_n) and the two vectors' wipe after it were comment text. The session then kept its old place number on a freed, zeroed
  place: its next STEP met an empty sequence (the fake: POS_OUT_OF_RANGE; the real member: no answer, the head drops it
  after 5 s, PAUSED, END), and its release at MT_BLOCK_PARK_RAM_S never ran (PR1, PR2 and PR3 in round 329: "PARK" and no
  "UNPARK"). v2.131 restores the line as section 25 says (the comment at its end). Named: no selftest line reaches the
  session's loop (it needs a head on a live connection); PR1, PR2 and PR3 are its tests.
- **Tests:** the selftest's line (`own_refusal`: every refusal and none); the suite's OW1 (the real model, `-`, 128 words:
  exit 0, the OWN line, no member started, the text REF128: the quality check), OW2 (the tail case's head part file with `-`:
  exit 1, its line names a layer, no load), OW3 (`-` with MT_BLOCK_CUTS: exit 1, its line).
- **As built (19 Nov 2026: mt-block v2.118 (decision 142), llama.cpp-mt-r278b\mt-block-r142.exe by experiments\r142-build.ps1;
  tools\mt-block\patches\r142-local.py, r142-suite.py; its tests owed):** NEW `own_refusal` (pure) and `gguf_first_missing`;
  run_head's `own_run` ("-"): its refusals and the whole file's check where chain_parse runs (no member group: one block of
  none); `local_ok` true; models.status not read; the card's and the RAM's needs over every layer
  (`head_card_need_mb(path, -1, ..)`, `head_ram_need_mb(path, 1 << 30, ..)`); the model loaded with no members' pattern on the
  CPU; no start_block; no replacement join in a step; the OWN line after the start and the step-0 line where I18's fallback
  makes its context. The per-step policy runs as in a one-block run with no member and no candidate (it joins nothing; its I21
  line may say "not checked"). OW1 needs the free RAM of the whole model's experts (the head reads them each word: 07.15's
  rule): a device without it is refused by HR-I1 ("HEAD cannot start"), the case VOID then.

## 26. The chooser over slices (plan 09.4; docs\units-spec.md 4; specified 19 Nov 2026 before its code)
- **With the economy's protocol (economy-protocol-spec 6.2; noted in round 588):** the same rel, mode and first key over slices.
*units-spec 4 says what the chooser becomes with units; this section fixes it. Today's blocks stay units-spec 7's degenerate
case: a graph without "units", and a head without MT_BLOCK_UNIT_LAYERS, are v2.124's exactly.*

### 26.1 The pieces
- a. **The chooser over units** (26.2-26.5): choose::'s units mode, `mt-block choose` on graphs with runs, the head's HELLO
  "layers" and its cuts on the units' edges (26.6), chainsim.py's dump with runs (UN1), the suite's UN1 and UN3 (given cuts).
  mt-block v2.125 (plan 09.4).
- b. **The head choosing its slices at the start** (26.7): the runs from the cards and probes before any block exists,
  the chooser over them, the blocks made from the chosen slices; UN3b. mt-block v2.126 (plan 09.4, its second piece).

### 26.2 The graph with runs (19.2's file, extended)
- NEW `"units": K` (1..64): the graph is over K units; then every candidate has NEW `"run": [a, b]` (whole numbers, 0 <= a < b <= K,
  b - a <= 8: units-spec 3's R_MAX) and no "b"; a graph without "units" has no "run" (each refused, exit 2, as a field of a wrong
  type). One key may have several runs (one device, several processes) but never two that share a unit (units-spec 1: never one
  unit twice): refused. "want" with units: absent, or one number (the members a slice: its lead and followers, 1..64).
  "expect" gains NEW `"slices": [[u, v], ...]` (the chosen slices in order).
- A candidate's t1 and t512 are its whole run's step (its HELLO_OK's: block-layer-spec 8d); compute(m) as 19.2.

### 26.3 The DP over units
- **A slice** [u, v) by node m (its run [a, b)): a <= u < v <= b; its compute `compute(m) x (v - u) / (b - a)` (named: a run's step
  even across its units until measured per unit, units-spec 9); its receivers `recv(u, v)` = min(want, the nodes whose run holds
  [u, v)), at least 1 (r148: 1).
- **The nodes:** for each unit u, the 16 best candidates whose run holds u by compute(m) / (b - a) + rtt(m) / 2 (ties by ord, then
  key); a unit with none: `NO CANDIDATE u<u>` (no chain). The nodes are the union (a node kept for one unit serves any slice of
  its run).
- **The state** (units-spec 4): partials whose last slice ends at unit e by node i, each kept to its 32 best by (dup, below, step,
  keys, the slices' ends). From one ending at u by m, a node m2 != m whose run holds u takes [u, v) for every v in (u, b2]: + hop(m,
  m2, recv(u, v)) (19.2's hop rule, r148's) + its compute; the first slice: in(m2) with recv(0, v); the chain's end at K: + out.
  **Never one node on two adjacent slices** (they are one slice: the DP's longer step covers it); one key on two slices (two
  processes of one device, adjacent or not) counts dup, as a key twice today (not in r148). below, the restricted DP (no edge
  between adjacent slices' leads of one network unless both own), the budget, the band, the networks' 15% act per slice edge as
  19.2 per block edge (CH-I45, CH-I46 unchanged).
- r148 with units is chainsim.py's best_chain exactly: its state (the next unit, the previous member), its member computing [u, v)
  of its run at step_cost(m, v - u) (even: step_cost is linear in the units), the same hops.

### 26.4 The choice, the followers
- 19.2's order (dup, the budget, below, the networks within 15%, the band) over the kept chains, unchanged. The followers of slice
  j: up to want - 1 of the nodes whose run holds the slice but its lead, by 19.2's rule with the slice's receivers.

### 26.5 `mt-block choose` with runs
- `CHOOSE: <K> units, <n> nodes a unit at most 16, model full|r148`; the CHOSEN line gains `; slices <u>-<v>:<key>,...` (u the
  first unit, v the end), its leads `b<j>:<key>` numbered by slice; EXPECT compares the slices too when given. Exit codes as 19.2.

### 26.6 The head with units (MT_BLOCK_UNIT_LAYERS=U; given cuts)
- **The cuts:** with U > 0 every block's first layer (split and MT_BLOCK_CUTS) is split + kU and every block holds at most 8 units;
  else `HEAD: MT_BLOCK_UNIT_LAYERS <U>: block <b> (layers <f>-<l>) <is not on the unit edges (units of <U> layers from <split>)|
  holds more than 8 units (R_MAX)>: refused at the start (chain-spec 26.6)`. The last block may end on a shorter unit.
- **The HELLO:** every probe and join carries `"layers":[<the block's first>,<its last + 1>]` (block-layer-spec 8d): a member whose
  run is the block serves it whole; one whose run holds it serves the slice; an older member (before v2.124) whose run is not the
  block answers WRONG_MODEL (never used), one whose run is the block ignores the field and serves it.
- **The identities:** each block's from the head's file (block_identity of its layers) or a units layout (20.6): a slice's identity
  is its layers' (SL-I3), so nothing else changes. **MTBJ2's cuts** are the blocks' first layers (journal_cuts): the slices' edges;
  a resume with other cuts is refused as today (18.2).
- Without MT_BLOCK_UNIT_LAYERS the head's checks and HELLOs are v2.124's.

### 26.7 The head choosing its slices at the start (piece b; specified 19 Nov 2026, 04:5x, before its code)
- **When:** MT_BLOCK_UNIT_LAYERS=U > 0, MT_BLOCK_CHOOSE=1, MT_BLOCK_CUTS unset or empty, members wanted (not "-"). The given
  members are one group (as without cuts today). Otherwise the start is v2.125's (CH-I80).
- **Where in the start:** in the chain's part of the start, after the layout's read and before the unit-edge check (26.6), the
  members' CPU pattern and the blocks' engines: before the model's load and before any block exists. The chosen slices then stand
  for MT_BLOCK_CUTS and the groups, so everything after (26.6's check, the identities, the engines, the joins with "layers", MTBJ2's
  cuts, 19.3's ordering inside each block) runs as with given cuts.
- **Refused at the start, one line each** (`HEAD: ...: refused at the start (chain-spec 26.7)`):
  - no MT_BLOCK_CARDS (a run is read from its card);
  - a MT_BLOCK_LAYOUT that is not a layout of units of U layers from split (a chosen slice's identity must come from it);
  - no chain: `HEAD: the chooser over slices: no chain (<the chooser's last line>)` (named: 04.10's PAUSED needs a running head;
    exit 1 here).
- **The template:** units of U layers from split to e (the tail's first layer, or L + 1); K = ceil((e - split) / U).
- **The runs (the cards):**
  - The folder is read once, in file-name order, at most 256 files and 64 nodes kept.
  - Each card is checked as read_cards checks it: steps 1-4 at the card minimums, a kind-1 proof at once, a kind-2 proof waited
    for at most 2 s (then not a node; named).
  - Its block field (identity, first, last, width) must be a run on the template: split <= first, (first - split) a multiple of
    U, last + 1 <= e, last + 1 = e or (last + 1 - split) a multiple of U, at most 8 units, the file's width.
  - Its identity must be this head's of [first, last]: block_identity of its own file, or the units layout's unit or slice line
    (I17 before any join).
  - A key whose run shares a unit with an earlier kept run of that key: the later dropped.
  - The address: the .route beside the card, else field 11 (IPv4, the lab).
  - Every card left out is said once: `CHOOSE units: the card <file>: <why>: not a node (chain-spec 26.7)`.
- **The given members:** an address no kept card names is said, `CHOOSE units: <host:port> has no card: its run is unknown: not a
  node (chain-spec 26.7)`, and is not a node.
- **The probes:** each node once, all at once (a thread each, 3 s at most): a v2 probe HELLO of its run's own identity, first and
  last (no "layers", inst "units-probe": a probe takes no place, I20).
  - Read from its HELLO_OK: its model, split and last must be the card's; t1 and t512 (t512 below t1 taken as t1); the round
    trip from the HELLO's send (after the connection) to its answer.
  - An ERROR, no answer or another block: not a node (said).
  - A node's key is its card's (a hint that ranks, CH-I13); the join proves the member's key (I23), but does not compare it with
    the card's (named). *(Compared since round 415, mt-block v2.159; open item G.23 (d): below.)*
  - **The chosen node's key at its join (round 415; open item G.23 (d); specified 27 Nov 2026 before its code):** `units_plan`
    gives, beside each slice's group of addresses, the keys of the cards it chose them by (the lead's, then its followers', in
    the group's order); before the joins each such address's candidate in its block carries that key (`chose_key`), and a greeting
    that proves another key ends there: the member is never used (`shows another key than the card the start chose it by (chain-
    spec 26.7, I23): never used`), as round 289's rule does for a card read_cards holds (DC2). The probe still reads no key (it
    prices the node; a liar is refused at its join, before any step). *Its failure case:* a liar chosen as a slice's only member:
    that slice has no member at the start and its block pauses (23.3), as any lost member's. **CH-I98:** a member chosen by a card
    at the start is used only when its greeting proves that card's key. *Tests:* the selftest's line `(round 415)` (units_plan's
    keys beside its groups); the suite's UN3d (fake members as UN3b's: A on 25-34 with its own card; B on 30-39 with none, and a
    card made by hand for B's run and address under another key file): the CHOOSE units line names B's address for 35-39, the
    head's line "shows another key than the card the start chose it by" for B's port, no step of B (B's log has no STEP), the
    answer not the reference's whole text (the block paused); on v2.158 the same run takes B and gives the reference's text
    (written down: the fault).
  - **The head's sockets are started before the first probe (round 332, mt-block v2.131; decision 156).** v2.126-v2.130 probed
    before run_head started its sockets (WSAStartup on Windows, after the model's load), so on Windows every probe's socket
    failed and every node was `its probe: no connection: not a node` (UN3b, round 329). Named: no selftest line can show it
    (the selftest's process has started its sockets before); UN3b is its test.
- **The graph (26.2):**
  - Global fields: units K, model full, the file's width, rows 1 + MT_BLOCK_MTP (a number; auto 0), words 1, the prompt 0
    (named: the prompt is read into words after the load, so this choice prices no prompt transfer), n_gen, start 1.
  - Switches: ring as MT_BLOCK_RING, band as MT_BLOCK_CHOOSE_BAND (0.05), budget as MT_BLOCK_BUDGET_MS, uplink_mbps as
    MT_BLOCK_UPLINK_MBPS, the head's kbit by the test switch's `head:`.
  - want [MT_BLOCK_WANT, 2 unset].
  - Each node: its key, its route's network and own, t1, t512, rtt, kbit by `@port`, ord its card's place, its run as units.
  - The trips: the nodes' field 12 (the larger of two).
- **The choice and the blocks:**
  - choose_chain (26.3-26.4). One block a chosen slice, in order: its first layer split + uU.
  - Its group: the lead's address, then its followers' (19.2's rule), each `host:port`; an address already in an earlier group is
    dropped there (one member process is one place a conversation, I17: two blocks of one head share inst and conv).
- **Lines (stderr at once; the events after the `HEAD chain` line):**
  - the cards' and probes' lines;
  - the chooser's own (NO CANDIDATE, ADJACENT, NO CHAIN within the budget);
  - `CHOOSE units: <K> units of <U> layers from <split>, <n> nodes; slices <u>-<v> (layers <a>-<b>) <key16> at <host:port>
    (+<f> followers),...; step %.1f ms predicted, between words %.1f ms (budget %.0f ms: within|SLOW) (chain-spec 26.7)`.
- **Named (left):**
  - A slice's spares from the cards of larger runs: read_cards takes a block's own identity only, so a slice's members are its
    chosen ones. *(Read on 28 Nov, round 465, open item G.23 (b): under a units template read_cards takes a card of the model whose
    run on the edges holds the block, 26.12, v2.129, its UN5b passed in round 329: a larger run's member spares a slice; without a
    template a card names its own run's identity by design, the release's template being E.17 (a)'s.)*
  - Re-cutting between conversations: 19.5's re-plan moves leads inside the blocks only. *(Read on 28 Nov, round 465, open item
    G.23 (c): between two conversations every head starts anew, `mt-block head`'s 26.7 at its start and head-serve's blocks at its
    open, so each conversation is cut afresh; inside one conversation a re-cut would give every block's members the conversation's
    rows again for their new slices, and is not built: named.)*
  - Per-unit measured steps (open item G.21 (e); named, round 465): a slice's compute is its node's measured run time times its
    share of the run's units (compute_slice), an estimate: a member's decode computes its layers in one graph and times them as
    one, so a per-unit measure would be K decodes at the member's start and a greeting field (not built). Its error: a short last
    unit is priced as a whole one, and a unit whose layers cost otherwise than the run's mean is priced at the mean. The release
    cuts no slice before a units template (E.17 (a)).
  - The card's key compared at the join. *(Built in round 415: CH-I98 above.)*
  - IPv4 card addresses only, as read_cards.
  - Not under head-serve (round 450): a served conversation's blocks are its open's, so 26.7's start never runs in head-serve (its
    cards within the reach are each block's candidates instead: 19.3c). *Since round 492 (E.17 (b); block-layer-spec 7z's "The
    head's own slices under the reach"): an open with `"cuts":"choose"` runs this choice at its first turn, over the cards within
    the open's reach only (HS-I37), unless the conversation's newest record gives its own slices (HS-I36).*
- **Failure cases:**
  - every card refused, or a unit no kept node holds (no chain: refused);
  - every probe failing (no node: no chain);
  - a given address without a card (said, not a node);
  - a kind-2 proof not checked within 2 s (not a node).
- **Invariants:**
  - **CH-I79** the start's slices tile the template, each inside its lead's and its followers' runs (UN-I1), and no address is in
    two blocks;
  - **CH-I80** without all of its conditions the start is v2.125's;
  - **CH-I81** no node is chosen whose card's identity is not this head's of its run's layers.
- **Tests:**
  - The selftest's line `(plan 09.4, its second piece): a card's run on the template (on the edges, a short last unit; off the
    edges, past the end, over 8 units refused) ok; the start's plan from three runs (the slices' firsts, the groups by address, a
    follower's address never in two blocks) ok; a unit no node holds: no plan ok`.
  - UN3b (the suite, fake members with cards): units of 5 from 25; A's run 25-34 (MT_BLOCK_FAKE_MS 40), B's 30-39 (60). The head
    has MT_BLOCK_CARDS, MT_BLOCK_UNIT_LAYERS=5, MT_BLOCK_CHOOSE=1, MT_BLOCK_CHOOSE_BAND=0, no cuts, and is given A and B. Wanted:
    the `CHOOSE units` line with slices 0-2 and 2-3; the `HEAD chain` line of layers 25-34 and 35-39; exit 0; the text UN3's
    fake reference.
  - UN3bn: the same without B's card: B said "has no card", no chain, exit 1.

### 26.8 Failure cases
- A unit with no node: no chain (`NO CANDIDATE u<u>`); a run past K or of more than 8 units, a key's two runs sharing a unit, "run"
  without "units": the file refused; every chain with a key twice: taken, dup 1 (19.2); the head's cut off the units' edges or a
  block of more than 8 units: refused at the start; a member that cannot serve the slice: BAD_MESSAGE or WRONG_MODEL at its
  HELLO (block-layer-spec 8d): not used, another tried (as today).

### 26.9 Invariants
- **CH-I75** (UN-I1) the chosen slices tile [0, K) in order, each inside its node's run; **CH-I76** (UN-I2) no node serves two
  adjacent slices, and one key serves two slices only as dup; **CH-I77** a graph without "units" gives v2.124's choice and lines
  (the same code path); **CH-I78** without MT_BLOCK_UNIT_LAYERS the head's checks and HELLOs are v2.124's.

### 26.10 Tests
- The selftest's line `(plan 09.4): two overlapping runs tile best with a slice inside one run (UN1's graph by hand: its slices and
  step) ok; r148 with units against every tiling of three small graphs ok; one node never on two adjacent slices, a key's two runs
  dup ok; a run past K, overlapping runs of a key, run without units refused ok; the head's cuts on the units' edges ok`.
- UN1 (the suite): `chainsim.py --dump-graphs <dir> --runs --graphs 20 --members 200 --seed S` for S = 1, 2, 3 (model r148, units,
  each graph's "expect" best_chain's over the kept nodes), then `mt-block choose` on each: PASS when every one says `EXPECT ok`.
- UN3 (the suite, fake members): units of 5 from 25 (25-29, 30-34, 35-39); member A's run [25, 35), member B's [30, 40);
  MT_BLOCK_UNIT_LAYERS=5, MT_BLOCK_CUTS=35: block 1 A's whole run, block 2 B's slice 35-39: exit 0, the text a fake chain's of
  members of exactly 25-34 and 35-39 (SL-I1); UN3c: MT_BLOCK_CUTS=33: refused at the start. UN3r: UN3 on real members (only
  when named): the text REF64's (one block's text: the cut moves no number, the rows cross as f32; a difference is the quality
  rule's: stop and tell the founder).

### 26.12 The head's cards and its node's lines under a template (decision 147; specified 19 Nov 2026 before its code)
- **When:** the head has its model's line (MT_BLOCK_UNITS_FILE with MT_BLOCK_UNITS_MODEL, units-spec 8d; under head-serve
  MT_BLOCK_UNITS_MODEL from the open's `modelhex` when it names one: block-layer-spec 7z, HS-I30, round 480). Otherwise v2.128's.
- **A card for a block** (read_cards, every block's; and 26.7's runs): its field 6 must name MODELHEX's 16 bytes, its width
  the block's. Its range must be a run on the template's edges (units-spec 8d's S0, U, L) of at most 8 units that holds the
  block's layers: first <= the block's first and the block's last <= last. Without a template, today's rule: field 6 equal to the
  block's identity, split, last and width.
  - 26.7's runs: the card's 16 bytes must be MODELHEX, where they were this head's identity of the run. The probe still asks
    with the head's identity of the run (its file or layout): a member of another model answers WRONG_MODEL, so it is no node
    (CH-I81 by the probe).
- **The node's lines name the model:** `dir region next|status <MODELHEX> <the block's first> <its last>` (19.3b) and `dir
  load-ask <MODELHEX> <first> <last>` (23.3b). Without a template, the block's identity, as before.
  - mt-block sends no `dir want`: the head's program does (directory-spec 10.3). *(Round 450: head-serve's event `want` names each block
    in this spelling for the engine, block-layer-spec 7z.)*
  - Named, a mismatch with directory-spec 14.4 (read only): mt-node answers a region step of a want cut into units with
    `bad: ... a region step is one unit's`. A block of two or more units then gets `bad:`, and 19.3b's rule stops its region
    steps (said once). A region step a unit is left.
- **The greeting:** unchanged (I17; block-layer-spec 8f's greet_matches). A card claiming the model, whose member holds another
  model's layers, is refused there and never used; its address is excluded as any WRONG_MODEL member's is.
- **Left (named):**
  - models.status (23.2): mt-node's line names MODELHEX and its units, and the head matches by its blocks' identities. Under
    a template no line matches, so 23.2's refusal does not fire. *(Since decision 148 the head matches by MODELHEX and the units:
    26.13 (2).)*
  - The status's "model" (block-layer-spec 9b) stays the block identity. *(Built in round 414, mt-block v2.158; open item G.24
    (b): under a template it is the MODELHEX.)*
- **Failure cases:** a card of another model hash, off the edges, over 8 units, another width, or a run that does not hold the
  block: not this block's (as another block's holder today); a lying card: refused at the greeting; a region step's `bad:` on a
  multi-unit block (named above).
- **Invariants:** **CH-I84** under a template the head takes a card for a block only by (MODELHEX, a run on the edges that holds it),
  and uses a member only after its greeting's block identity matched (I17); **CH-I85** without a template the head's card rule and
  lines are v2.128's.
- **Tests:**
  - The selftest's line (block-layer-spec 8f's).
  - UN5b (fake members, a template of U 5 from 25 to 40, every card in one folder: the stand-in for one unit's swarm view):
    - blocks 25-29 (member A), 30-34 (member B: run 30-39) and 35-39 (member D), MT_BLOCK_WANT=2;
    - member C (run 25-34, its card only) joins block 2 as its second member: the two runs 30-39 and 25-34 of one model meet in
      unit 30-34;
    - wanted: C's card taken by block 2 (its CARD line), C joined, exit 0, the text the same chain's without units.
  - UN5c, a lying card:
    - a fake member of the same run 25-34 on a made-up file of another model, with the template;
    - its card names MODELHEX; it is the only extra card;
    - wanted: block 2 tries it and refuses it at the greeting (WRONG_MODEL, the member's `the slice 30-34 is model` line);
      never used; exit 0; the text the reference's.
- **As built (19 Nov 2026: mt-block v2.129 (decision 147), llama.cpp-mt-r278b\mt-block-r147.exe by experiments\r147-build.ps1;
  tools\mt-block\patches\r147-field6.py and r147-suite.py; selftest ok; the cases written, not run):**
  - 26.12 and block-layer-spec 8f as written.
  - NEW: UnitsT's `model`; `units_tmpl`, `card_model_hex_of` (pure), `card_model_hex`, `card_block_for_of` (pure),
    `card_block_for`, `greet_matches` (pure).
  - Changed: member_card's field 6; disk_part's entries; read_cards' rule; units_nodes' rule (and its line: "its field 6 ...
    is not this head's model hash|identity"); the region step's line; the load-ask's line; Engine's greeting check (the same
    test, now by greet_matches).
  - The suite's cases, as built:
    - blocks 25-34 (A) and 35-39 (D), and in UN5b member C on the run 30-39 (it holds 35-39, not 25-34, so no block but block
      2 takes it);
    - the liar of UN5c on the same run 30-39 of a made-up file (its refusal names `the slice 35-39 is model`);
    - the reference: the same chain of members of exactly 25-34 and 35-39 without units.
  - Decided while writing (delegated): see the report's choices from 46.
  - Not verified: UN5b, UN5c.

### 26.13 Three guards (decision 148; specified 19 Nov 2026, 05:2x, before its code)
- **(1) One member in one block of a head:**
  - A block's candidate is not taken when another block of this head already uses it: a member there, joined or joining (not
    gone, not a probe), at that address, or whose proven key is the candidate's key (its card's or its greeting's).
  - The test sits in the block's `in_use`, which every candidate rule reads (join_best, the policy's pool and spares, the region
    step's joins, the pause's).
  - Said once a block an address: `b<b>: <addr> is block <o>'s member already: not a candidate here (one member in one block of
    a head; chain-spec 26.13)`.
  - Without units nothing is taken twice anyway: one identity, one block. The guard is general.
  - The members given at the start are not filtered: 26.7's CH-I79 keeps them apart, and a group given twice by hand is the
    operator's.
  - **Restated (round 513; open item G.37 (c); decided under decision 246 by the network's standard; specified 28 Nov 2026 before
    its code):** the guard is **one member process in one block of a head**, not one device key. A candidate is not taken for a
    block when another block of this head uses the same process: the same address and port, or, once greeted, the same proven key
    and the same instance (HELLO_OK's "inst": a member reached at a second address, a relay's, is the same process). A candidate
    whose key serves another block of this head through another process (the same device's member of another run: the release
    gives every member of a device the device's one key file) is a candidate there, ordered after every candidate whose key holds
    no place in this head's chain (each candidate rule's order: join_best, the policy's pool and spares, the region step's joins,
    the pause's), said once a block a key: `b<b>: <key16> serves block <o> through another member: taken only after every other
    device (chain-spec 26.13)`.
    - *Why one process, not one key:* the guard's reason is I17 (one place a conversation, per process: a second join of one
      conversation to one process would be its takeover of the first) and UN-I2 (one run, one block a head); neither holds across
      two processes, whose places, contexts and sessions are apart. Counting a key as one member made a block wait (23.3's PAUSED,
      then its END) while a device that could serve it was up: against R0's rule (never wait while a capable member exists).
    - *Why after every other device:* a device that leaves takes all its blocks at once (one loss becomes two replacements), and in
      the star every hop goes through the head, so two blocks on one device save no hop; diversity is then free and kept as an
      order. The chooser's rule (3) (19.2: "never a device key already holding a place in this chain while another candidate
      exists") is the same preference at the start, unchanged. Named: in the ring (a lab switch) an adjacent pair on one device
      would make its hop local; not taken (the release's D is 1, the star).
    - *What it does not change:* I21's checker draw (a checker from another network: never the same device), I15's compare (per
      block), the flap and ban records (by key: a key's ban covers every member of the device), the economy's counts (one channel a
      session).
    - **CH-I107:** a device's member serves a second block of one head only when no candidate of another device can serve that
      block now; and a block never waits while such a member of its layers is up with room.
    - *Tests (with the code):* UN5e UN5d's template with members C1 (run 25-29) and C2 (run 30-39) of one key file (two processes,
      two ports) and no other holder of 30-34 or 35-39: C1 joins block 1, C2 joins block 2 or 3, no "is block N's member already"
      line for C2, exit 0, REF_FAKE_C3; UN5f the same with a third member D (another key) of 30-39: D is taken for block 2 before
      C2 (the "taken only after every other device" line), C2 only for block 3 if D cannot; the selftest's line `(round 5xx:
      chain-spec 26.13): one process in one block (the same inst at a second address refused; the same key, another inst ordered
      after another key; no other: taken) ok`; UN5d unchanged (one member C on one run: one block).
- **(2) models.status under a template (23.2; directory-spec 12.4, 14.4, read only):**
  - mt-node's line names MODELHEX. Its "blocks" are the wanted cores, under a template the units `[first, last, claimed,
    claimed_room, reached, nets, nearby]`. Its "state" is the worst unit's; the line carries no state for each unit.
  - A head block takes the line's state when every unit of the block is listed there, else UNKNOWN.
  - The block named by a NOT_AVAILABLE refusal is the first holding a unit whose `reached` is 0, else the first of the worst.
  - Its since and last_available are the line's.
  - Without a template, matching by identity as before.
- **(3) The region step under a template (19.3b; directory-spec 14.4):**
  - A hop over the figure asks `dir region next|status <MODELHEX> <lo> <hi>` for one unit at each end. The earlier block gives
    its last unit (the unit holding its last layer); the later block gives its first unit ([first, min(first + U, L) - 1]).
  - With one block, the hop into it: its first unit.
  - A block asks one step at a time: the unit of whichever end asked first.
  - Never a multi-unit range. Without a template, the block's identity and range as before.
- **Failure cases:**
  - every candidate of a block used by another block: the block's want unmet (as with no candidate);
  - models.status listing only some of a block's units: UNKNOWN (no refusal);
  - mt-node's `bad:` on a unit step: 19.3b's rule (said once).
- **Invariants:**
  - **CH-I86** no member serves two blocks of one head through the policy (UN-I2 for one head; a member is one process: restated
    by round 513, CH-I107);
  - **CH-I87** under a template a region step names one unit;
  - **CH-I88** without a template, 23.2's matching and 19.3b's lines are v2.129's.
- **Tests:**
  - The selftest's line `(decision 148): one member in one block of a head (another block's address or key found) ok;
    models.status under a template (a block's units listed: the line's state; one missing: UNKNOWN; NOT_AVAILABLE named on the
    block with a unit none reached) ok; the region step's one unit at each end (the earlier's last, the later's first; no
    template: the block) ok`.
  - The suite's UN5d: a template of U 5; blocks 25-29, 30-34, 35-39 of fake members; MT_BLOCK_WANT=2; member C on the run
    25-39 with its card. C joins one block only (one JOIN line), and the other blocks say "is block N's member already"; exit
    0; the text REF_FAKE_C3.
  - MSU1: a stand-in models.status naming MODELHEX NOT_AVAILABLE, with unit 35-39's reached 0. The head refuses before any
    member (exit 6), its END line naming layers 35-39.
  - RG1u: the template; blocks 25-34 and 35-39; MT_BLOCK_REGION_MS=0; RG1's stand-in. The stand-in gets `dir region next
    <MODELHEX> 30 34` and `... 35 39`, and never `25 34`.
- **As built (19 Nov 2026: mt-block v2.130 (decision 148), llama.cpp-mt-r278b\mt-block-r148.exe by experiments\r148-build.ps1;
  tools\mt-block\patches\r148-guards.py and r148-suite.py (UN5d, MSU1, RG1u); selftest ok; the cases written, not run):**
  - 26.13 as written.
  - NEW: HeadShared's `engines` (set with more than one block); `UseRec` and `other_block_of` (pure); Engine's `other_blk`,
    `other_uses`, `other_said`; `models_units`; models_state's template arguments; `region_range_of` (pure), `region_range`.
  - The 04.10 selftest line (models.status) is unchanged ok (CH-I88).
  - Decided while writing (delegated): see the report's choices from 56.
  - Not verified: UN5d, MSU1, RG1u.

### 26.11 As built (19 Nov 2026)
- **Piece a (mt-block v2.125 (plan 09.4), llama.cpp-mt-r278b\mt-block-r09-4.exe by experiments\r09-4-build.ps1;
  tools\mt-block\patches\r09-4-chooser.py (the code), r09-4-chainsim.py (chainsim.py's `--runs`), r09-4-suite.py (UN1, UN3, UN3c,
  UN3r); selftest ok; the cases written, not run):** 26.2-26.6 as written. NEW in the code: choose::Node's `ua`, `ub`, Graph's
  `units`, `ex_slices_given`, `ex_slices`, ChainPlan's `slices`, Part's `ends`; `compute_slice`, `slice_nodes`, `slice_recv`,
  `dp_units`; choose_chain's units mode (`um`: the nodes a unit's 16 best by one unit's share, their union `all`, dp_units for the
  full and the restricted lists, the followers per chosen slice: `FN`, `FNo`, `FW`, `FR`); part_less, plan_less and the choice's
  sort break a tie of keys by the slices' ends (none without units: the old order); graph_read's "units", "run", the one-number
  want, a key's runs sharing a unit refused, "expect"'s "slices"; describe's `; slices u-v:KEY,...`; expect_check's slices;
  choose_cmd's `CHOOSE: <K> units, ...`; `unit_cuts_check` and its refusal at the head's start; the HELLO's `"layers"` with
  MT_BLOCK_UNIT_LAYERS. chainsim.py's NEW `cs1_graph_runs`, dump_graphs' `runs` (files un1-sS-gNN.json), `--runs`. Checked beside
  the build (no model): chainsim's dump with runs, seed 1, 6 graphs (12 units, every unit cut to 16), and `mt-block choose` on
  each with the scratch build of this source: 6 of 6 EXPECT ok, about 0.1 s each. The 04.6 selftest line (G1-G5) unchanged ok
  (CH-I77). Decided while writing (delegated): (1) the nodes are a unit's 16 best by its share (compute / the run's units +
  rtt / 2) and a kept node serves any slice of its run; (2) one "want" for every slice (the head's 26.7 will give it); (3) a
  slice's receivers are the nodes whose run holds it, up to want; (4) a key's two runs on two slices are a dup, as a key twice
  today (UN-I2 by the dup rule's order: never while a chain without one exists); (5) the head sends "layers" only with
  MT_BLOCK_UNIT_LAYERS; (6) the head's HELLO_OK check is today's (the member answers with the slice's model, split and last).
  **Left (piece b, 26.7):** the head choosing its slices at the start (UN3b), so MT_BLOCK_CHOOSE=1 with units is not built: with
  MT_BLOCK_UNIT_LAYERS and MT_BLOCK_CHOOSE=1 the head chooses among the given members of its given blocks as 19.3 (the blocks
  fixed by MT_BLOCK_CUTS). Not verified: UN1 (its 60 graphs), UN3, UN3c, UN3r. (Built since: piece b, below.)
- **Piece b (mt-block v2.126 (plan 09.4, its second piece), llama.cpp-mt-r278b\mt-block-r09-4b.exe by experiments\r09-4b-build.ps1;
  tools\mt-block\patches\r09-4b-start.py (the code) and r09-4b-suite.py (UN3b, UN3bn); selftest ok; the cases written, not run):**
  - 26.7 as written.
  - NEW in the code: `UnitNode`, `run_on_template` and `units_plan` (pure), `unit_probe`, `units_nodes` (the cards and the
    probes, a thread each).
  - In run_head: `us_lines`, and the choice in the chain's part of the start, before 26.6's unit-edge check and the CPU
    pattern. The chosen slices replace `firsts` and `groups`, and with a units layout `lay_ids` is made again for them.
  - The events get the start's lines after the `HEAD chain` line.
  - Decided while writing (delegated):
    - (1) the runs come from the cards only: a given address without a card is said and is no node;
    - (2) the probe takes no place and asks for no key (inst "units-probe"), its rtt timed after the connection;
    - (3) a kind-2 proof is waited for at most 2 s;
    - (4) no address is in two blocks: a lead's address twice means no chain; a follower whose address is taken is dropped;
    - (5) no chain refuses the start (exit 1), where 04.10's PAUSED would need a running head;
    - (6) the prompt is priced 0 at this choice;
    - (7) MT_BLOCK_RING is read from its switch, since the ring's other condition (NB > 1) is not known before the choice;
    - (8) 19.3's ordering then runs inside each chosen block, as with given cuts.
  - Not verified: UN3b, UN3bn.

## 27. Long conversations (open item G.31; decision 190; decision 248 (m) lifted its HOLD; round 508; specified 28 Nov 2026 before its code)
- **Why:** a chain is built for 2,048 positions a conversation (every member's place is made for 2,048: make_ctx; section 6's
  logs are sized for it; MT_BLOCK_CTX defaults to it), about 1,500 words, and a longer one is shortened (23.5). Decision 190: a
  long conversation is the normal on every device, not a strong device's; the models carry 262,144 positions (the GGUF's
  context_length of the 35B, the 122B and the 0.8B alike). Plan 10's chat and agent read files: tens of thousands of positions.
- **The target:** 32,768 positions a conversation on every device at the network's first release (decision 190's first figure),
  reached by stage 1 alone (27.3-27.9: no number of any computation changes); the design reaches 262,144 without a new protocol
  by stages 2-4 (27.10-27.11), each its own round, each gated where it changes numbers.

### 27.1 Terms
- **C**, the conversation's context: the positions a conversation may hold before a cut (23.5); one figure for the network, the
  release profile's MT_BLOCK_CTX (27.12 (1)). Above 2,048: a multiple of 256, at most the model's trained context (n_ctx_train).
  Up to 2,048 any value is taken as before this section (round 517's choice while writing its code, said here in round 967: the
  suite's cut cases run at 120 and 512, and a head of 2,048 or less makes its contexts at 2,048 and names no ctx at its joins).
- **C_place**, a member's positions a place: every place of a member holds C_place positions (NEW member variable
  MT_BLOCK_PLACE_CTX, default: MT_BLOCK_CTX's value when above 2,048, else 2,048; a multiple of 256 from 2,048 to 262,144, or the
  member does not start: its MEMBER line, as built in round 517). One stream a place (kv_unified off: 27.12 (2)).
- **P**, the positions a conversation holds now (the head's history H, its next step's pos0); **T**, a turn's new positions.
- **A(b)**, the attention layers of block b's slice (on the 35B and the 122B every fourth layer, full_attention_interval 4:
  layers 3, 7, 11, ..., and the MTP layer; the others are recurrent layers whose state is fixed, whatever P).
- **kv**, the cache's bytes a position an attention layer: 2 x head_count_kv x key_length x the cache type's bytes; on the 35B,
  the 122B and the 0.8B (2 KV heads of 256): 1,024 values, 2 KiB at f16 (the cache type today), 1,088 bytes at q8_0.
- **w**, a row's bytes on the wire: n_embd x 4 at f32 (today): 8 KiB on the 35B, 12 KiB on the 122B.

### 27.2 What a position costs, by part (computed from the GGUF metadata, 28 Nov; measured by LN-M1 before stage 1's release)
| Part | Grows with | The 35B at 2,048 | at 32,768 | at 262,144 |
|---|---|---|---|---|
| A member's place, a slice of 13 layers (3 attention layers) | P (its cells), C_place (its allocation) | 12 MiB + the fixed part | 192 MiB + the fixed part | 1.5 GiB + the fixed part |
| The fixed part of a place (10 recurrent layers: 32 heads of 128 x 128 at f32, 2 MiB a layer, and the conv state) | nothing | about 21 MiB x (1 + MT_BLOCK_RS's snapshots) | the same | the same |
| The whole model's cache (10 attention layers and the MTP layer: 22 KiB a position) | P | 44 MiB | 704 MiB | 5.5 GiB |
| The head's tail and MTP contexts (layer 39 and the MTP layer: 4 KiB a position) | C | 8 MiB | 128 MiB | 1 GiB |
| A turn's rows on the wire, a hop one way (w = 8 KiB) | T | 16 MiB for T = 2,048 | 256 MiB for T = 32,768 | 2 GiB |
| A decode step's cache reads on a member (3 attention layers) | P | 12 MiB | 192 MiB (about 10 ms at 20 GB/s on a CPU, under 1 ms on a card) | 1.5 GiB |
| Section 6's logs (the ring only), a session | C x (1 + g) | 96 MB | 1.5 GB | 12 GB |
  The 122B (12 attention layers and the MTP layer, w = 12 KiB): a slice of 12 layers holds 3 attention layers, the same 192 MiB a
  place at 32,768; its wire 1.5 x the 35B's. **Read from the table:** at 32,768 a member's place costs about 4 % of a 13-layer
  slice's weights (the 35B's Q4: about 5 GB), the head's contexts about 128 MiB: stage 1 fits every device that holds a slice. The
  wire is the hard part (decision 190 (c)): a turn's rows cross every block's hop twice in the star (2 x B x T x w through the head's
  line: B = 3, T = 10,000 on the 35B: 234 MiB up and 234 MiB down), and every replay sends the whole conversation again (27.7).

### 27.3 The context told at the join (stage 1)
- **The head:** C = MT_BLOCK_CTX (default 2,048: today's behaviour unchanged). **As built (round 517, mt-block v2.183's pure
  `ctx_refusal`; written here in round 967):** a C up to 2,048 is today's, any value, in the ring too: nothing is checked, every
  context the head makes holds 2,048 positions, and its joins carry no ctx. The checks act only above 2,048. Refused at the start
  (exit 1, before any member is used): C not a multiple of 256, or over the model's n_ctx_train when the model says one (`CTX: %d
  positions: %s (chain-spec 27.3): refused at the start`, the reason "not a multiple of 256" or "over the model's trained
  context"); in the ring (MT_BLOCK_RING=1) any C above 2,048 (the same line, its reason "over 2,048 in the ring (its logs hold
  2,048 positions a session: chain-spec 27.6)", named: until 27.6's window is built). This section's first text also refused a C
  under 512: not built, since the suite's cut cases use 120 and 512.
- **HELLO (a join):** NEW `"ctx":C` when C is not 2,048 (absent: 2,048, so every join of today's chains is byte for byte today's).
  Signed: hsig2's text (MTB2-HD2, block-layer-spec 5) gains `ctx=C` after open_n only when the field is present (absent: the same
  text as today, so a head of 2,048 and an older member still verify each other).
- **The member:** a join whose ctx is over its C_place is refused before a place is taken: ERROR(NO_ROOM), its text `positions: %d
  a place (chain-spec 27.3)` (its C_place; `JOIN refused: the conversation's %d positions over this member's %d a place (chain-spec
  27.3)` in its log); a probe gets
  its HELLO_OK as today. **HELLO_OK** carries NEW `"ctx":C_place` (outside the signature, after "pv", as "rs"; a member of 2,048 sends
  it too). The member's own check is the rule (LN-I1); HELLO_OK's figure is the head's to choose by (a lie there costs the liar a
  refused join or a refused step, nothing else).
- **The head's reading:** a candidate whose HELLO_OK has no ctx is a member of 2,048 (an older build); a candidate under C is not
  joined (`MEMBER %s: %d positions a place, under the conversation's %d: not joined (chain-spec 27.3)`), its card kept for other
  conversations; a NO_ROOM "positions" is the same, never a fault, never a flap, never I19's bar.
- **The card (the directory's half, owed by the directory lane; directory-spec 4a, mt-card.h, not this lane's files):** NEW field
  "ctx": the member's C_place, so the chooser (19.2, 26.7) leaves out a candidate under C before any greeting. Until it is built a
  candidate's C_place is learned at its greeting (one refused join a candidate a conversation, named).

### 27.4 The member's places at C_place (stage 1)
- **The context:** make_ctx makes places x C_place positions (today 2,048 x places), n_seq_max the places, one stream a place
  (kv_unified false), and seq_ctx = C_place. The fake member keeps C_place positions a place too (today 2,048).
- **Its room:** the context's memory is measured as today (the PLACES line: `PLACES %d: %d positions a place, %.0f MB a place`) and
  the room check (I9, CAP-I15, block-layer-spec 8c's one budget) counts it; a member whose room cannot hold the offer's places at
  C_place makes fewer (the highest count that fits, said: `PLACES: %d of the offer's %d at %d positions a place (its room) (chain-spec
  27.4)`); none fits: no place, `PLACES 0: its room holds no place of %d positions` and its card offers no place (a member that
  cannot serve the network's conversations serves none rather than fail inside one: LN-I1). A raise of the places (offer_raise)
  checks one place's measured MB at C_place, as today.
- **Exactness (I15, I21's compare):** a step's attention runs over n_kv = the session's used cells padded to 256 (the fork's
  llama_kv_cache::get_n_kv, read 28 Nov: min(the stream's cells, max(256, pad256(used)))), so two members whose C_place are both
  multiples of 256 and at least pad256(P) compute the same bytes whatever their C_place: LN-I2. Named: a batching member's n_kv is
  the largest of its batch's streams (as today, whatever C).
- **The park in RAM (25):** its state is the session's used cells (llama_state_seq_get_size): about P x 6 KiB on a 3-attention-layer
  slice plus the fixed part; the 2 GB free rule and the lock are unchanged (a 32,768-position state: about 200 MB).

### 27.5 The head's contexts at C, the cut and the line (stage 1)
- **Every context the head makes for the conversation holds C** (LN-I3): the front (C x (1 + its pipeline's spares)), the heads, the
  tail and the MTP context (today a fixed 4,096: C + 64, the guesses' room); I16's refusal reads C (a prompt of C positions or more
  is refused before any member, as today with 2,048); HR-I1's room check counts them at C.
- **The cut (23.5) at C:** unchanged, B = C / 2 (32,768: the kept half 16,384 positions, room for 16,384 more before the next cut).
  Its cost at C (said in its SHORTENED line's NEW tail `; %.0f MB a hop again`): the kept half once more through every block (the
  35B at 32,768: 128 MiB a hop each way at f32), once every C / 2 positions at most. A cut never happens below C (LN-I4).
- **head-serve's line bound** (block-layer-spec 7z: a line over 1 MiB is refused `too_long`): NEW max(1 MiB, 48 x C bytes) (32,768:
  1.5 MiB; 262,144: 12 MiB), so an open's resume of C positions with its records fits (LN-I5; the text about 4 bytes a position, a
  record about 20 bytes a step); the engine's own bound is the program's (program-spec 6.3).

### 27.6 The ring's logs (a lab switch; stage 1 refuses it above 2,048, its window is stage 2's)
- Section 6's input and output logs grow as C x (1 + g) x w: 1.5 GB a session at 32,768 on the 35B, locked in RAM. **The window
  (stage 2, designed, not built):** a log keeps full rows for its last W_LOG = 2,048 positions' messages and, for every older
  message, its 32-byte digest line alone (msg_id, pos0, n, its 16-byte rows hash: 6's digest log on the member's side); a check that
  asks an older message (an AUDIT draw, a XDISPUTE, a feed) is answered NEW ERROR(BEYOND_WINDOW) and the head judges nothing on it
  (LN-I6: never a fault, said `CHECK: message %u beyond the members' window (chain-spec 27.6): not judged`); a joiner of a session
  longer than W_LOG is not fed (04.5's feed) but takes 18.5's chain replay; the AUDIT's draw (C4) draws among the window's messages.
  Until stage 2, MT_BLOCK_RING with C above 2,048 is refused at the head's start (27.3).

### 27.7 The replays at P positions: what they cost, and the re-plan's price (stage 1)
- **What replays the whole conversation** (every row of P positions through every block, w x P a hop each way): a park released
  (23.6, 25's release after MT_BLOCK_PARK_RAM_S), a resume (head-serve's HS-O2 records, or the journal), a chain replay after a
  member's loss (18.5; the star's way to replace a member mid-conversation), a cut (its kept half), a pause's resume (23.3). Each says
  NEW `REPLAY: %d positions through %d blocks, %.0f MB a hop (chain-spec 27.7)` before its first message; its messages are 512 rows
  each under their own deadlines (no step's deadline counts the whole replay: never a fault by its length). The person waits; the
  program shows a resume's progress (its own; the `words` of the replayed answers are not sent again: HS-I31).
  **As built (round 970), mt-block v2.238; built, not run:** the head says the line at four places, each before the replay's
  first message: the chain replay (18.5: after its `REPLAY step` line; a pause's resume whose sessions were let go is this same
  replay, 23.3), a park's release (23.6), a cut (23.5: after its last SHORTENED line, P the kept positions) and a resume (the
  journal's, or head-serve's records: once the record is read, before the step loop). P is the head's own reckoning: its next
  position when the replay starts; at a resume, where no step has run yet, the prompt's positions and each recorded step's kept
  rows (a decode step its kept guesses and one, a turn's step its rows; the pure `replay_positions`). B is the head's count of
  blocks, the MB are P x w / 2^20 with w = n_embd x 4. The line is a log line: nothing reads it, no message, deadline or row
  depends on it. Not said: at the star's redo (it replays to the outvoted step, not the conversation: its own REDO lines stand)
  and at a single joiner's catch-up (one block's rows, not the chain's). Case LN13 (written, not run).
- **The re-plan between answers (19.5) prices the move (LN-I7):** a chain whose members do not hold the session costs the
  conversation's replay: R = 2 x B' x P x w over the head's measured line rate (chain-spec 21's figure) plus the new chain's compute
  of P positions (its members' t512 x P / 512); the re-plan takes it only when its step saving x the next answer's max_words exceeds
  R (`REPLAN: kept: the move's replay %.1f s over its saving %.1f s (chain-spec 27.7)`). At P = 0 (the first turn) R = 0: 19.5 as
  today.
  **As built (round 970), mt-block v2.238; built, not run:** pure `replay_price_ms` (R in ms: 2 x B' x P x n_embd x 32 bits over
  the head's uplink in kbit/s, an unknown uplink 1,000 as 19.2's, plus the sum of the new leads' t512 x P / 512; B' the blocks
  whose chosen lead is not a member FOLLOWING in this conversation) and the verdict's fourth answer (3: the 20% rule holds and
  the saving over the next answer does not exceed R), said by the line above after the REPLAN line. **What it changes today:
  nothing.** Every candidate of 19.5's re-plan is a member that follows in this conversation and so holds the session (a move
  to a new member with its join and feed is not built: 19.5's named limit), so B' is 0 and R is 0 at every call, and the
  verdict is the one of before this round. The rule waits in place for that move. The selftest's line "(round 970)" holds its
  cases (a price of 0 with no new block; 2,148 ms for 512 positions of width 1,000 at 16,000 kbit/s and a t512 of 100 ms; a
  move kept at a price over its saving and taken under it).
- **A member's loss in a long conversation** (stage 1): the chain replay (18.5) costs w x P a hop: 256 MiB at 32,768 on the 35B;
  minutes on a home line. Named against C.0's same second: the way to keep it is a warm hold member of the block (C.3's standby: it
  takes every step's rows as the lead does and holds the session; its bytes counted as E.6's), or stage 2's head-kept input (27.10).
  **Corrected (round 973), read in the code:** in the star this bullet's cost is not a member's loss's. The head has kept each
  block's input since the block layer's first version (Engine::log: every message a block was sent), and a block's new member
  (a joiner, I8's emergency joiner too) is fed that log alone by the head's pump, w x P x (1 + the refused guesses' share) on
  ONE hop, while the other blocks' sessions stand. The chain replay costs what this bullet says only where it is reached: in
  the ring (18.5), and in the star at a pause's resume after the other blocks' sessions were let go (23.3's
  MT_BLOCK_PAUSE_KEEP_S). 27.10 holds what stage 2 then adds.

### 27.8 Failure cases (stage 1)
| Case | Seen | Done |
|---|---|---|
| C over 2,048 and not a multiple of 256, or over n_ctx_train | the CTX line | exit 1 before any member (head-serve: `end` failed `bad_ctx` before `ready`) |
| C up to 2,048, any value (120, 512, 1,000, 2,000) | nothing | today's: no check, the contexts at 2,048, no ctx at a join (round 517) |
| the ring with C over 2,048 | the CTX line | exit 1 (named until 27.6's window) |
| a member's MT_BLOCK_PLACE_CTX under 2,048, not a multiple of 256, or over 262,144 | its MEMBER line | it does not start (exit 1) |
| a candidate's HELLO_OK says ctx under C, or none (an older member) | the MEMBER line | not joined, its card kept; the next candidate |
| a member refuses the join NO_ROOM "positions" | its line, the head's MEMBER line | the next candidate; none: 23.3's pause, then its END |
| a member's step past its C_place (a head that ignored HELLO_OK) | POS_OUT_OF_RANGE (today's) | the member's rule; the head's loss of that member, I19 |
| a member's room holds fewer places at C_place than the offer | its PLACES line | fewer places, its card says them |
| a member's room holds none | `PLACES 0` | no place: it serves no conversation (its card offers none) |
| the head's room cannot hold its contexts at C | HR-I1's "HEAD cannot start" | exit, as today |
| a turn that makes P pass C | 23.5 | the cut, B = C / 2 |
| an open's line over max(1 MiB, 48 x C) | refused `too_long` (op null) | as today, its bound by C |
| a replay of P positions on a slow line | the REPLAY line; each message under its deadline | the person waits; a deadline missed is a lag (I19) as today |
| two members of one kind with different C_place | nothing | the same bytes (LN-I2) |
| an old head (2,048, no ctx) and a member of C_place 32,768 | nothing | served at 2,048 as today |

### 27.9 Invariants (stage 1)
- **LN-I1:** no member is in a conversation's chain whose place holds fewer than C positions: refused at its join (its own check),
  never at a later step.
- **LN-I2:** a step's bytes do not depend on C or C_place (one stream a place; n_kv by the session's own cells): a conversation under
  every member's C_place writes the text it writes under any larger C (I2 across contexts).
- **LN-I3:** every context the head makes for a conversation holds C positions (front, heads, tail, MTP).
- **LN-I4:** a conversation under C is never cut (23.5 only at C; CH-I21 at C).
- **LN-I5:** an open of C positions with its records is never refused by the line's bound.
- **LN-I6** (stage 2): a check of a message beyond the members' window is never judged a fault.
- **LN-I7:** a re-plan moves a long conversation only when its saving over the next answer exceeds the move's replay.
- **LN-I8 (round 973; 27.10's, said exactly):** a block's member fed from the head's kept input is sent the messages its
  predecessor was sent: the same rows in the same messages, refused guesses and their rollbacks included (I2's ground).
- **LN-I10 (round 973):** a row of the kept input leaves RAM only after its sealed record is written whole to the spill; a
  write that fails loses nothing.
- **LN-I11 (round 973):** a row read back from the spill is byte for byte the row that was sent, in its message's place
  (the record's number, pos0, rows and width are under the tag), or nothing is fed from it: never a changed row.
- **LN-I12 (round 973):** the spill's key is made in the process, held in RAM alone and written nowhere; no row lies
  readable on a disk (privacy-spec P2's rule, the head's side); a spill file left by a process that ended is opened by nobody.
- **LN-I13 (round 973):** with no spill folder given, or a kept input under its share, a head differs from v2.239 by a
  counter and at most one log line.
- **LN-I14 (round 975):** a place of the spill file is given to a new record only after the record that held it died; no
  two live records' places overlap; every record is sealed under a number no other record of the process had, whatever
  place its bytes rest in.
- **LN-I15 (round 975):** a pause's let-go is brought forward only for a block whose log still holds a message that failed
  its read and fails it again at the pause's look; with no spill folder given no pause differs from v2.240's.

### 27.10 Stage 2: the head keeps each block's input (a member replaced without the whole replay; designed, not built)
- In the star the head sends every block its input and receives its output, so it can keep each block's input rows (the rows it
  sent block b at every step, refused guesses included: the same shapes, I2). A block's new member is then fed that block's input
  alone (STEPs of up to 512 rows from position 0, its answers thrown away but the last, as 18.4's feed from the head), the other
  blocks' sessions untouched: w x P on one hop, not 2 x B.
- **Where it is kept:** in locked RAM up to MT_BLOCK_INLOG_MB (default 256), beyond it in a spill file of the head's own folder,
  sealed by ChaCha20-Poly1305 under a key made at the conversation's start and held only in locked RAM (the file unreadable once the
  process ends: privacy-spec P2's rule for rows on disk restated as "never readable on disk"; the file removed at the conversation's
  end and at the next start); refused guesses' rows removed when a later step overwrites their positions (the log holds what the
  sessions hold: one row a position a block).
- **Failure cases:** the spill's disk full (said; the feed falls back to 18.5's chain replay); a sealed read that fails (the same); the
  head's restart (the key gone: the resume's replay, as today). **LN-I8:** a block's member fed from the head's kept input holds what
  its predecessor held (I2: the same rows in the same shapes). **Tests:** LN10 (three blocks of fake members, P = 6,000, block 2's lead
  killed: one FEED line, block 1's and 3's sessions unchanged (no second JOIN), the text the uninterrupted run's); LN11 (the spill:
  MT_BLOCK_INLOG_MB=1: the same, a spill file present during the run and absent after it, its bytes not the rows'); LN12 (a spill
  file whose bytes are changed: the chain replay, said).

- **Stage 2 read against the code, and what of it is built (round 973), mt-block v2.240; built, not run.**
  **(1) What the code already did.** The first bullet's "can keep" is what the star's head does and always did: Engine::log
  holds every message a block was sent, in the messages they were sent in (its rows in plain RAM, with no bound), and a
  joiner is FEEDING from it (the pump: the whole log from message 1, each message as it was sent, then CATCHING, then
  FOLLOWING), the other blocks untouched. The log is emptied where every session is made again (a cut, a park's release, the
  star's redo, the chain replay) and filled by that replay's own messages, so it always holds what the present sessions were
  computed from. LN10 is therefore a case of today's code. Stage 2 adds two things to it, judged apart.
  **(2) The bound and the spill: BUILT (tools/mt-block/mt-inlog.h, namespace mtil; the hooks in mt-block.cpp).**
  - **States of a kept message's rows:** IN RAM (as sent); SPILLED (its rows in the spill file, sealed; the log's entry keeps
    pos0, n, its input's SHA-256 (h_in, made before the rows leave: chain_at's own value) and the record's place); GONE with
    its log (a cut, a replay, the conversation's end: the record is dead; the file is closed and removed when no record of it
    lives).
  - **The figure:** MT_BLOCK_INLOG_MB (default 256; 0: no bound, the log as before this round) is the conversation's; each
    block's log has an equal share (the figure over the head's count of blocks). As built the RAM is counted, NOT locked
    (named: the head's log was never locked; locking 256 MB moves the process's working-set limits, privacy-spec 5.4's
    round 883, and wants a run): the rows are the asking person's own conversation on that person's own device.
  - **The moment:** at a step's submit, after its messages are in the log: while the block's rows in RAM pass its share, the
    OLDEST message that is not of the step being sent goes to the spill (never the step in flight). Its rows leave RAM only
    when the sealed record is written and flushed (LN-I10).
  - **The folder:** NEW MT_BLOCK_INLOG_DIR (no default; the program's to give: a profile row proposed to the program
    session, not added here). Without it nothing is spilled: `INLOG: this block's kept input passed its share of
    MT_BLOCK_INLOG_MB (%.0f MB of %.0f) and no folder is given (MT_BLOCK_INLOG_DIR): it stays in RAM (chain-spec 27.10)`,
    once a block.
  - **The file:** `inlog-<pid>-<16 hex>.sp` in that folder, one a head process (every block's and every parked
    conversation's records in it), opened at the first spill. A record: the rows' bytes sealed (n x width x 4) and the
    16-byte tag, at an offset the head keeps in RAM; nothing else is in the file (no header, no index: without the head's
    RAM it is noise). **The cipher as built:** XChaCha20-Poly1305 (Monocypher's crypto_aead_lock, the library the tree
    already links; this section's first text said ChaCha20-Poly1305: the same family, a 24-byte nonce), the key 32 random
    bytes of the system's made at the first spill, the nonce the record's number (a counter from 1, never used twice, a
    failed write's number included), the tag over the rows and `"DNIL1" | number (u64) | pos0 (u32) | n (u32) | width (u32)`.
    The key's page is locked in RAM (a refusal is said and tolerated), wiped at the process's end; never written (LN-I12).
    Removed: when its last record dies, at the process's end (atexit), and any `inlog-*.sp` of the folder at the next
    head's first spill (a file another live head holds open is not removable on Windows and stays readable through its
    handle elsewhere).
  - **Read back** (checked, whole, into RAM for the time of its use): when a joiner is fed the message (queue_msg), when a
    decoy's evidence takes the log's rows (exrw_make), when the lab's local fallback rebuilds its state from the log, when
    the bait reads a sent message.
  - **Failure cases (round 973).**
    | Case | Seen | Done |
    |---|---|---|
    | no folder given | the INLOG line above | the rows stay in RAM (v2.239's behaviour) |
    | the folder cannot be written, the disk is full, a write is short, no random bytes | `INLOG: this block's kept input is not spilled (%s): its rows stay in RAM (chain-spec 27.10)`, once a block | nothing leaves RAM; tried again after 60 s |
    | a sealed read fails (the file changed, cut or removed) | `INLOG: message %d of this block's kept input does not read from the spill (%s): nothing is fed from it (chain-spec 27.10)` | the joiner is told BYE and released without fault (60 s); the block's other members go on; a block with none: its next candidates are released the same way, then 23.3's pause, whose let-go comes at once (round 975, LN-I15, below: not at MT_BLOCK_PAUSE_KEEP_S), and the chain replay (which empties the log). Named: a head of one block has no let-go and no chain replay there: its pause ends at MT_BLOCK_PAUSE_MAX_S |
    | the same at a decoy's evidence | `EXAM EVIDENCE ...: not written: a message's kept rows do not read from the spill` | no record (decision 96: nothing stops) |
    | the same at the local fallback | `step %d: no member left, and the kept input does not read: no local part` | as "no local part" today |
    | the head's restart | nothing (the key is gone) | the resume's replay, as today; the old file removed at the next first spill |
    | the ring (MT_BLOCK_RING=1) | nothing | no spill: its logs are the members' (27.6), and it refuses C above 2,048 |
    | a parked conversation (8q) | nothing | its log's records go with it and come back with it |
  - **Dead records' places used again (round 975; mt-block v2.241; mt-inlog.h's Free; LN-I14).** A record dies with its
    message (a replay, a cut, a conversation's end, a parked conversation's or a decoy's end). Its place in the file (its
    offset and its length: the rows and the tag) goes to a list of free places held in RAM: a place is joined with a free
    neighbour on either side, and one that then ends at the file's end draws the end back instead of being kept. A new
    record takes the first free place that holds it (the rest of a larger place stays free), else the file's end. It is
    sealed under a NEW number as every record is: a number, and so a nonce, is never used twice, whatever place the bytes
    rest in. The tag does not cover the offset and needs not: a live record's place is never in the list (a place enters
    it at its record's death, once), so no read of a live record meets another record's bytes. A write that fails into a
    taken place gives the place back (what a short write left there is no record's). The list dies with the file. A record
    of an earlier file of the process (the file was closed at the process's end while a head still ran, and made again)
    frees nothing in the new one: each record carries its file's count. Said once a block: `INLOG: a dead record's place in
    the spill file is used again (a new record under a new number; chain-spec 27.10, LN-I14)`. Reached where one
    conversation's records die while another's live in the same process (head-serve: a decoy's end, a parked
    conversation's end): a plain head's log dies whole, and its file with it. The test one-shot `mt-block inlog-check`
    (named; it needs MT_BLOCK_INLOG_DIR) runs the store on a real file: six records, two places used again, the end drawn
    back, a changed record refused, the file removed with its last record.
  - **The pause of a block whose kept input does not read (round 975; mt-block v2.241; LN-I15).** Once a read of this
    block's kept input failed, no joiner of the block can be fed while that message stays in its log. A pause of that block
    (23.3) reads the message again at each look, checked; while it still fails, the other blocks' sessions are let go at
    that look instead of at MT_BLOCK_PAUSE_KEEP_S: `PAUSED: the other blocks' sessions let go at once (S s into the pause):
    this block's kept input does not read from the spill, so no holder can be fed it: N members told goodbye; a holder
    found starts the chain replay (chain-spec 23.3, 27.10)`. The chain replay it leads to is the one the pause reached at
    KEEP_S before, by the same code; nothing else of the pause moves (its END at MAX_S, its last resort, its load-ask). A
    message that reads again at the look (a passing fault of the disk) cuts nothing. Not cut, named: a block that still has
    a member (its joiners are released one by one, as before); the cold path's joins before the pause; a head of one block
    (it has no let-go).
  - **Named limits.** The file's size on the disk does not shrink while any record of it lives (its end is drawn back in
    the head's own count, and later records are written there). The share is equal a
    block, whatever each block's width. The counter is counted again when the log's storage moves; after a log emptied and
    filled to the same length between two steps it can be one message off (it decides when to spill, never what is fed).
  **(3) The log made smaller, and the feed cut again: NOT BUILT, by the quality rule.** The second bullet's "refused guesses'
  rows removed ... one row a position a block" and the first bullet's "STEPs of up to 512 rows from position 0" change the
  messages a fed member's session is computed from: its predecessor, and every other member of its block, computed the
  ORIGINAL messages (a prompt's messages, then a row and its guesses a step, with a rollback by the recurrent layers'
  snapshots wherever a guess was refused); a compacted feed computes 512 rows a batch with no rollback. I2 holds "because
  the log is replayed in its original messages", I15 compares the fed member's bytes with members holding original-message
  sessions, and LN-I8 itself says "the same rows in the same shapes". Whether a real member's bytes are the same under both
  shapes is not known by reading (the fork's n_kv padding is by used cells, 27.4, but a batch's arithmetic on a card and the
  snapshots' path are not proven shape-free): it is a MEASURE (NEW LN-M5: the 35B's slice, CPU and card, one conversation
  with refused guesses fed both ways, the session's every later answer compared byte for byte). Until it shows the bytes
  equal, the kept input holds the original messages, refused guesses included (more bytes: the price of exactness), and
  LN10's "one FEED line" reads as the joiner's catch-up lines. The same rule leaves out, named: feeding every block from its
  kept log at a pause's resume in place of 23.3's chain replay (other batches than today's would reach the logits after a
  pause). 27.6's window of the ring's logs is not touched (a lab switch).
  **(4) (round 989; plan 12 part 2 Q-C, decision 302; mt-block v2.248; BUILT, NOT RUN) Both of (3) built behind switches
  that are off.** Plan 12 part 2's rule: each stays off until LN-M5 and the part 2 comparison (the standard comparison set's
  texts with the switch off and on) show the texts identical with a measured gain; a text that differs: it stays off, the
  difference written down word for word, the owner told.
  - **The compacted feed (NEW MT_BLOCK_FEED_COMPACT=1).** Who: a joiner of a star block (its FEEDING), not a probe, not a
    decoy's session, not the ring, D = 1 (no pipeline). **The plan** (the pure `cf_plan`, at the join): F0, the first message
    of the log's two newest steps; Q, the lowest pos0 among the messages from F0 on (with D = 1 a step never starts below the
    step before it, so every rollback the joiner meets later lands at Q or above, inside messages fed as they were sent);
    for each position p < Q the newest message before F0 that holds p and its row there (one row a position: a refused
    guess's row replaced by the row that later took its position). No plan, fed as today and said `COMPACT FEED: not used
    (%s): fed as sent`: two messages or fewer; every message of the two newest steps; Q = 0; a message without rows (the
    ring's); a position below Q in no message.
  - **Its messages.** The compacted part as STEPs (type 3) of min(512, Q - a) rows from a = 0, 512, ... (pos0 a; the rows
    gathered from the log, read back from the spill where spilled), header id 0x40000000 + k (k from 0: no log index; a
    star member only echoes ids), sealed and tagged as any STEP; then the log's messages from F0 on, as sent. The member is
    unchanged (a STEP at its end position is a STEP). Its answers to the compacted STEPs: the header checked against the
    oldest one owed (id, n, pos0, size), its numbers by round 160's rule, its signature (a member that signs) over its own
    chain (below); their rows are not voted, compared or kept (no other member computed those messages); the work count
    counts their rows. Said once: `COMPACT FEED: positions 0-%d (%zu messages as sent) fed as %d rows in STEPs of up to
    512, then the newest %zu messages as sent; its catch-up answers checked, not compared (chain-spec 27.10 (3),
    MT_BLOCK_FEED_COMPACT)`, and `COMPACT FEED: its %d positions computed` at its last compacted answer.
  - **The chain.** A member's chain is of what it was fed (6c). The head keeps the joiner's own: the chain after the
    compacted STEPs, folded as each is queued, then the log's messages from F0 on folded onto it (`chain_for`); its answers
    to log messages are checked against that chain, and its kept vote (8p's 196 bytes) carries it. **Named:** its votes do
    not verify under the log's chain, so an evidence built from the log's chain (EXEV, DNEX2) leaves its vote out; its
    answers' hashes are compared as any member's (I15), which is LN-M5's question: an honest compact-fed member whose
    bytes differed would be outvoted. That is why the switch is off.
  - **Failure cases.** A compacted part's source does not read from the spill: the joiner released (BYE, no fault), as the
    feed's case of (2). The log emptied or shortened under F0 during the feed (a cut, a replay: every session is made
    again): the joiner released, `the log its compacted feed was planned on changed`, no fault. Its queue full (I13):
    FEEDING waits, as today. Its catch-up deadline (I11) as today (reckoned on the whole log: never shorter). A wrong
    answer header: the protocol broken, as today. The member lost: as today.
  - **The resume from kept logs (NEW MT_BLOCK_RESUME_KEPT=1).** 23.3's resume after the let-go: a holder found for the
    paused block is joined (join_best) and fed its block's kept input as any joiner; every member the let-go told goodbye
    is joined again by its kept address and fed its own block's kept input (the let-go never empties a log; only the chain
    replay does); no chain replay, no REPLAY line; said `PAUSED: a holder of layers %d-%d is joined (port %d) after %.1f s,
    and %d let-go members of the other blocks joined again, each fed from its block's kept input: no chain replay
    (chain-spec 27.10 (3), MT_BLOCK_RESUME_KEPT)`. The let-go may come again KEEP_S after that resume (KEEP counted from it;
    MAX_S still from the pause's start: CH-I90 unchanged). Not taken (today's chain replay): the ring; any block whose kept
    input does not read (LN-I15's case); no holder that join_best takes. A let-go member that does not come back: its
    block meets 23.3 at its wait (a second block's pause keeps the clock). **What it changes:** the step in flight and the
    blocks after the paused one are computed from the kept inputs instead of the replay's recomputed ones; nothing already
    shown is computed again.
  - **LN-I16:** with MT_BLOCK_FEED_COMPACT unset a joiner is fed the log from message 0 as sent (v2.247). **LN-I17:** a
    compacted feed sends every position below Q once, with the newest row the log holds for it, then every message from F0
    on as sent; no position at or above Q is in a compacted STEP. **LN-I18:** a compact-fed member is FOLLOWING only after
    every compacted STEP is answered and checked. **LN-I19:** with MT_BLOCK_RESUME_KEPT unset 23.3 is as in v2.247.
  - **Tests (owed):** LN13a (LN10's three blocks, MT_BLOCK_FEED_COMPACT=1, a conversation with refused guesses, block 2's
    only member killed: the COMPACT FEED line, its replacement FOLLOWING, the text the uninterrupted run's on the fake;
    LN-M5 on the 35B's slice decides the real bytes); LN13b (MT_BLOCK_RESUME_KEPT=1, MT_BLOCK_PAUSE_KEEP_S=5, block 2's
    only member killed and a holder given after 8 s: the let-go, then the kept resume's line, no REPLAY line, the other
    blocks' members FEEDING and FOLLOWING); LN13c (each switch unset: v2.247's events); then plan 12 part 2's comparison.
  **Tests (written, not run; tools/mt-block/suite/test_inlog.py):** LN10 (three blocks of fake members, a conversation of
  several turns, block 2's only member killed between two answers: its replacement fed, no second join in blocks 1 and 3, no
  REPLAY line, the text the uninterrupted run's); LN11 (the same with MT_BLOCK_INLOG_MB=1 and a folder: the INLOG line, a
  spill file present during the run and absent after it, no row's bytes in it, the text the uninterrupted run's); LN11n
  (MT_BLOCK_INLOG_MB=1 and no folder: the "stays in RAM" line, LN10's result); LN12 (LN11 with the spill file's bytes
  changed before the kill: the "does not read" line, the joiner released, no wrong word in what was written).
### 27.11 Stage 3 (16-bit rows, 8-bit caches) and stage 4 (the summary before a cut); beyond 32,768 (designed, not built)
- **Stage 3, a numerics change (the quality gate):** rows on the wire and in every log at bf16 (w halves: 4 KiB on the 35B), and the
  members' caches at q8_0 (kv 1,088 bytes: 47 % less), each a kind's numerics version of its own (the kind's hash names it: two
  members of different row widths never compare). Before either is on by default: decision 199's line (a word may differ only where
  it is under 0.10 below the plain run's top word at that step) measured on the card at 2,048, 8,192 and 32,768 positions (LN-M3),
  and the founder told exactly what changed (CLAUDE.md: a step that changes number precision stops the work; decision 248 (o)'s way).
  NEW profile row MT_BLOCK_ROWS_BITS (32 | 16; the release 32 until then) and the members' NEW MT_BLOCK_KV_TYPE (f16 | q8_0).
  **(round 989; plan 12 part 2 Q-C, decision 302; mt-block v2.248; BUILT, NOT RUN) Both behind their switches, off.**
  MT_BLOCK_ROWS_BITS=16 (a head): every row the head puts in a block's log (its submit: block 1's input from its front, each
  later block's from the answer used) and every answer it uses (so the last block's, to its tail) rounded to bfloat16 (to
  nearest, ties to even; inf and NaN kept), kept and sent as 32-bit numbers. **Named shortcut:** the wire and the logs keep 4
  bytes a number, so this measures stage 3's numerics (LN-M3's question), not its bytes; the halved wire needs the STEP's
  and ANSWER's size rules and a kind's numerics version: a later round, after LN-M3. Under the ring not applied (its
  trailers sign the rows as sent), said once; 32 or unset: as before; another value: said once, taken as 32. Not rounded,
  named: the lab's local fallback's and a decoy's D_FINISHING rows (the head's own computations). MT_BLOCK_KV_TYPE=q8_0 (a
  member): every context of its places made with K and V at q8_0 (a quantized V needs llama.cpp's flash attention: a
  backend that cannot gives no context, said as today's "its context could not be made"); its kind gains ` | kv q8_0` (I15:
  never compared by hash with an f16 member); f16 or unset: as before; another value: said, taken as f16. Named: its places
  are counted at f16's size (fewer than q8_0 allows). **LN-I20:** with both unset no row and no cache differs from
  v2.247's. Tests (owed): LN-M3 with each on, then plan 12 part 2's comparison (the standard set's texts).
- **Stage 4, the summary before a cut (decision 190 (d), the last resort):** when a turn arrives whose words with the answer's room
  (min(max_words, 1,024)) would pass C, and the sessions still have room for it (P + R_SUM <= C, R_SUM = 1,024), the head first
  writes a hidden answer on the same sessions (no replay: they hold the whole conversation): a NEW hidden turn asking the model, in
  the conversation's own template, for the dropped turns' summary in at most 300 words; then 23.5's cut keeps M1, a summary turn (the
  summary's words as a user message `Summary of the earlier conversation:` and an empty answer) and the newest whole turns, and the
  new turn. head-serve sends NEW `{"ev":"summary","turn":j,"dropped":[b,e],"text":"..."}` before the turn's first words (the person is
  shown it: the program's); a later resume carries it as NEW resume entry `{"summary":"..."}` in M1's place after M1. Inside an answer
  (the answer itself reaches C) the cut alone, as 23.5. Failure cases: no room (P + R_SUM > C: the cut alone, said); the summary over
  300 words (cut at 300: its step's limit); a member lost during it (its replay, then the summary again from the start of the hidden
  turn). On by default only after LN-M4 (the same 40 conversations of 40,000 positions cut with and without the summary, both texts
  written down for the founder: what the person sees changes). **LN-I9:** a summary never replaces a turn the person can still see as
  the newest (the kept turns are whole; the new turn is never summarized).
  **(round 978) Not built, and why it is not this round's:** its text does not put it behind the quality gate (27.12 (6): off until
  LN-M4 is shown), so its code may be written behind a switch that is off. It was left for a round of its own: it adds a
  hidden answer inside head-serve's turn (a step loop that writes for nobody), a NEW event the program must show and a NEW
  resume entry the engine must carry (the program session's closed lists first), and the first of these touches the
  person's own conversation's sessions. Nothing of it is in mt-block v2.243.
  **(round 990; plan 12 step 3; mt-block v2.249; PART BUILT, NOT RUN, off) Stage 4's names, its event, its resume entry and its
  kept plan built behind NEW `MT_BLOCK_SUMMARY=1` (read once a process; unset or any other value: off; no row of the release
  profile until LN-M4).** Specified here before its code. *The names (for the program's closed lists, before code that sends
  them is committed):* the event `{"ev":"summary","turn":<j>,"dropped":[<b>,<e>],"text":"<the summary>"}` (j the turn it
  comes before, as `end`'s; b and e the first and last dropped turn's numbers, 1 for the first turn of the conversation; the
  text RFC 8259 escaped as `words`), sent before that turn's first `words`; the resume entry `{"summary":"<text>"}`, at most
  one, right after the first entry (M1's turn), a string of 1 to 8,192 bytes of UTF-8 with no other field; the switch
  `MT_BLOCK_SUMMARY`. *The summary turn* (the cut's kept unit, as the head writes it in the model's own template): a user
  message `Summary of the earlier conversation:\n` + the text, and an empty answer. *The hidden turn's request* (the words the
  head asks the model with, a NEW user turn on the same sessions): `Summarize the conversation so far in at most 300 words.
  Keep every name, number, decision and open question. Write only the summary.` (the lane's wording, named: what the person
  sees is the summary it gives; LN-M4 judges it). *The kept plan* (pure, `shorten_plan_sum`): 23.5's plan with a summary unit
  of S positions: kept = M1 + the summary unit + U_m..U_J for the smallest m with |M1| + S + (|H| - b_m) <= B; none: 23.5's
  plan without a summary (the summary is dropped, said), never a cut answer with a summary. **As built:** (a) the open: with
  the switch on, a `summary` entry is taken in its place and becomes a resume turn (the summary turn: its text after the lead,
  an empty answer, no record) right after M1; with it off, such an entry is refused `bad_field` `resume` as before (an entry
  without `user`); a second `summary` entry, one not right after the first, one with another field, an empty or longer text:
  refused `bad_field` `resume`. (b) the event's writer (`hs::ev_summary`), the summary turn's text and the kept plan, each
  proved by the selftest's line. **Not built (named), so with the switch on no summary is ever made in a session:** the hidden
  answer itself, a step loop that writes for nobody inside the person's turn on his own sessions (the turn path of conv_loop:
  its stop, its replay after a member lost inside it, its record, the words' 300 bound), which this round could not make
  safely beside its four other pieces: a round of its own. Until it exists a cut is 23.5's alone, the switch on or off.
  **SUM-I1:** with the switch off the open, the events and every cut are v2.248's. **SUM-I2:** a summary turn is never the
  newest kept turn and never replaces a turn after the dropped ones (LN-I9). Cases (written, not run): LN14a (the switch on, an
  open with a `summary` entry after M1: `ready`'s used counts its turn, the first answer's prompt holds it after M1), LN14b (the
  switch off: `refused bad_field resume`), LN14c (a misplaced or doubled entry: refused).
  **(round 991; plan 12 step 3; mt-block v2.250; BUILT, NOT RUN, off) Stage 4's hidden answer built behind round 990's
  `MT_BLOCK_SUMMARY=1`.** Specified here before its code. **The request's wording (`sum_ask`, round 990's) stays PROVISIONAL:
  it shapes what the person is shown; the owner reads it before LN-M4's trial, and LN-M4 stays the gate for turning it on.**
  *Where:* the person's own conversation in head-serve only (never a decoy's, never the own run), with 23.5's cut on
  (MT_BLOCK_SHORTEN unset or not 0), no exam, no writer (MT_BLOCK_WRITER) and no journal; anything else: no summary, 23.5's
  cut as before. *The trigger, at his turn's intake:* P the place his turn starts at (his last answer's end), N his turn's words
  (19.4's turn, by its pieces), W = min(his answer's limit as taken, R_SUM): **due** when P + N + W > C (his words with his
  answer's room would pass C), P + R_SUM <= C (the room) and the hidden turn's own words H fit with the summary's 300 and a
  margin of 64 (H + 300 + 64 <= R_SUM = 1,024); P + N + W > C without the room: `SUMMARY: ... no room ...: the cut alone`
  (said; his turn goes on as 23.5's). *The hidden turn:* made right before his (one more entry of the turns, the request's text)
  and read as any later turn (19.4: the last answer's end, `<|im_start|>user\n` request `<|im_end|>\n<|im_start|>assistant\n
  <think>\n\n</think>\n\n`) on the same sessions (no replay). Its answer is written by the chain as any answer (its votes, its
  checks, a lost member's replay, an outvote's redo) but **told to nobody**: no `words`, `retract`, `end`, record, T_ENDC, park
  or figure of it; its limit is 300 of the model's words (the lab's "words", the vocabulary's tokens: a 300-word English summary
  may need about 400 and is then cut at 300: named, LN-M4 reads it). *At its end* (its last votes waited for 2 s, as before any
  cut: an outvote is redone first) his turn is made and the **summary cut** runs before his step: (1) the hidden turn's and its
  answer's positions taken out (from the hidden turn's `<|im_start|>` to his turn's; his unit moved to the hidden unit's place;
  the hidden entry out of the turns; the turn counters one back), and its answer's words out of the conversation's text; (2) the
  summary = those words with white space trimmed at both ends (at most 8,192 bytes, cut at a whole character); (3) the summary
  turn S = `<|im_start|>user\nSummary of the earlier conversation:\n` + summary + `<|im_end|>\n` + the empty answer's
  `<|im_start|>assistant\n<think>\n\n</think>\n\n<|im_end|>\n` (mtpr::history of one turn with an empty answer, the summary turn of round 990); (4) the kept
  plan `shorten_plan_sum` (round 990): K = M1's span + S + units m to J (the newest whole turns, his the last), the kept units'
  places after S; (5) every member in a new session with K as step 0, as 23.5's cut (one code: 23.5's tail made the lambda
  `cut_to`, which both cuts call); (6) `{"ev":"summary","turn":j,"dropped":[b,e],"text":...}` sent, j his turn's number as his
  `end` will give it, b = max(1, j - (J - 1)), e = max(b, j - (J - m)); then his answer's first step. S is no unit: a later 23.5
  cut keeps M1 and the newest whole turns and so drops it (a later summary is asked over the whole conversation, the old
  summary in it). **No plan with a summary** (the summary empty, its words do not read, or no m keeps K within C / 2):
  `SUMMARY: no summary kept (<why>)`, the hidden turn still taken out (1), then 23.5's cut over the conversation without it (no
  event). **The log:** counts only (HS-I8): `SUMMARY: the hidden turn made before turn <j> ...`, `SHORTENED with a summary: ...`
  (positions, turns, the summary's bytes and positions), never a word. **Failure cases:** a member lost in the hidden answer: its
  replay (23.4) as any answer's; the hidden answer then goes on from the replay's end, the replay having made the same steps
  again (chain-spec's "again from the start of the hidden turn" met by that replay: named); an outvote in it: the redo, as any
  answer's; his stop or close while it is written: read at his answer's first step (the hidden answer runs on to its end, at most
  300 steps: named); 23.5's END cases as before (the first user message and the newest turn not under C). **SUM-I3:** the hidden
  turn's and its answer's words never reach the engine but as the `summary` event's text, and K holds neither (after the cut no
  session or record holds them). **SUM-I4:** with MT_BLOCK_SUMMARY unset no hidden turn is made and every cut is v2.249's (cut_to
  is shorten's tail moved, its text unchanged). SUM-I1 and SUM-I2 hold as before. **Named:** the summary state (the hidden
  turn's index and its text's start) is not a field of the conversation object (HS_CONV_FIELDS): it is set at his turn's intake
  and cleared at the summary cut, and no swap falls between the two (a decoy runs in his pauses only). Cases (written, not run):
  LN14d (the switch on, a conversation near C with a turn that would pass it: the SUMMARY lines, the `summary` event before his
  first `words`, no hidden word in any `words`, his answer's step 0 K = M1 + S + the kept turns), LN14e (no room:
  the cut alone, said), LN14f (a member killed in the hidden answer: the replay, then the summary cut), LN14g (an outvote in the
  hidden answer: the redo, then the summary cut), LN14h (the switch off: v2.249's cuts, the comparison set's texts equal); then
  LN-M4 with the owner's reading of the request's wording.
- **Beyond 32,768 (65,536-262,144):** the members' places (1.5 GiB a 3-attention-layer place at 262,144 f16, 0.8 at q8_0: one place a
  card of 8 GB), the head's tail (1 GiB at 262,144) and the wire (2 GiB a hop for a 262,144-position replay at f32) set the figure;
  the release raises C when stages 2 and 3 pass and LN-M1/LN-M2 show the places' cost and the step's slowdown at 65,536 and 131,072
  (the founder's figure: decision 190's "more as (a)-(c) land").

### 27.12 Decided (under decision 246; round 508)
- (1) **One C for the network** (the profile's MT_BLOCK_CTX: 32,768 at launch, proposed to the manager as a profile row change; the
  program session takes it), not a figure per device: a conversation's length is unknown at its start, and moving it to members
  with longer places mid-way is a replay of everything (27.7); one figure lets any member serve any conversation.
- (2) **One stream a place, kv_unified off:** a unified pool would let short conversations lend their cells to long ones, but a
  session's attention would then run over cells laid out by other sessions' histories, and two honest members of one kind could
  differ in their bytes (I15, I21's exact compare): refused.
- (3) **Places at C_place, their count from the room:** C_place's memory is taken at the context's creation (llama.cpp allocates
  the cache whole), so a member at 32,768 holds fewer places than at 2,048 where its room is tight; at 4 % of a slice's weights
  this costs few places on any device that holds a slice.
- (4) **The ring refuses C above 2,048** until its window (27.6): its logs would lock 1.5 GB a session; the ring is a lab switch.
- (5) **16-bit rows and 8-bit caches** are designed here and stay off behind the quality gate (27.11).
- (6) **The summary** is built as stage 4 and stays off until LN-M4 is shown to the founder (what the person sees changes).

### 27.13 Tests (stage 1 unless named; written for its code round)
- The selftest's line `(round 5xx: chain-spec 27): the context's checks (C 4,096 ok; 1,000 refused: not a multiple of 256; 256
  refused; over n_ctx_train refused; a join's ctx over C_place refused NO_ROOM "positions"; hsig2's text with and without ctx; the
  line bound by C) ok`.
- **LN1:** three blocks of fake members (MT_BLOCK_PLACE_CTX=8192), the head MT_BLOCK_CTX=8192, a turns file of 4 turns of 400 words
  each (about 6,000 positions): no SHORTENED line, 4 TURN lines, exit 0, the text the same run's with one fake context
  (REF by the fake's own arithmetic, 15). **LN1b:** the same with MT_BLOCK_CTX=2048: SHORTENED lines (today's behaviour kept).
- **LN2:** LN1 with block 2's first candidate at MT_BLOCK_PLACE_CTX=2048 and a second at 8,192: the first not joined (its MEMBER
  line, or its NO_ROOM "positions"), the second joined, LN1's text. **LN2b:** block 2's only candidate at 2,048: 23.3's PAUSED, then
  its END (MT_BLOCK_PAUSE_MAX_S=10).
- **LN3:** an older member (MT_BLOCK_TEST_NO_CTX=1, a test switch: its HELLO_OK without ctx) under MT_BLOCK_CTX=8192: not joined;
  under 2,048: joined (today's).
- **LN4:** the head's refusals, as the suite has them since round 517: MT_BLOCK_CTX 4100 (exit 1, the CTX line "not a multiple
  of 256"); MT_BLOCK_RING=1 with 4,096 (exit 1, "in the ring"); MT_BLOCK_CTX 2000 (exit 0: up to 2,048 is today's). The first
  text's 1000 and 256 are not refusals (27.3, as built); 300000 over the trained context is the selftest's line (round 517).
- **LN5:** a join of ctx 8,192 whose hsig2 was made without ctx (MT_BLOCK_TEST_HSIG_NOCTX=1, a test switch): refused by its
  signature (the field is signed).
- **LN6:** SH1 at MT_BLOCK_CTX=4096 (and the members' 4,096): its SHORTENED lines at 4,096, each keeping at most 2,048.
- **LN7:** head-serve, an open whose resume holds about 5,000 positions (MT_BLOCK_CTX=8192, fake members): `ready`, the turn answered,
  no cut; the same open under 2,048: the cut's units (HS-I12's rule).
- **LN8:** a member's room for fewer places (MT_BLOCK_TEST_FREE_MB with MT_BLOCK_PLACE_CTX=32768 on a real member's slice, CPU, the
  card's backend out): its PLACES line says fewer, and its card's places agree.
- **LN9 (the night list: a real model, CPU, CUDA_VISIBLE_DEVICES=-1):** the 35B's members of two blocks at MT_BLOCK_PLACE_CTX=8192,
  one of them also at 16,384, a conversation of 3,000 positions: the same bytes of every step on both (LN-I2), and the text the one-
  context run's (the head's own run `-`, OW1's way) to 3,000 positions.
- **LN-M1 (a measure, written down):** a place's MB at 2,048, 8,192, 32,768 on the 35B's slice (its PLACES line) and the head's
  contexts' MB at the same; against 27.2's table. **LN-M2:** a member's step time at P = 1,000, 8,000, 30,000 (CPU and card: the
  card's run on the night list). **LN-M3:** stage 3's gate (27.11). **LN-M4:** stage 4's texts (27.11).
- Stage 2's LN10-LN12 (27.10); stage 3's and 4's cases with their code.
- **Round 973:** the selftest's line `selftest (round 973): the kept input's spill ...`; LN10, LN11, LN11n, LN12 as 27.10 (3)
  gives them (suite/test_inlog.py, written, not run); **LN-M5** (the measure the compacted feed waits for: 27.10 (3)).

## 28. The chain's gaps (open item G.11 (b); round 509; specified 28 Nov 2026 before its code)
- **Why:** plan 04.3's code (16's "as built" (3), (8), (9)) left a chain without what a one-block head has: exams and tiers
  refused at its start, an outvote's evidence line that does not say which block, MT_BLOCK_CMP comparing the last block only,
  and a resume with other cuts not caught. Each is closed or designed here.
- **(1) A chain's exams: HS-O3's, not a second design.** The release serves through head-serve, whose exams are HS-O3's
  (docs\plans\hs-o3-design.md, under review): a decoy of any number of blocks, each stranger block judged at the real checker
  share (its G5, 3.5). The one-shot head's (run_head's) MT_BLOCK_EXAM stays refused in a chain at its start (the lab's path; its
  line names this section from the code round that touches it); nothing of integrity-spec 9 is changed here. Decided under
  decision 246: one design of a chain's exams, HS-O3's; a second one in run_head would be a lab path the release never runs.
- **(2) A tier in a chain (tiers-fairness-spec 7's "for a chain of several blocks the sum is plan 04.6's", made exact):**
  - *The bar is a filter, not a budget:* under tier T (MT_BLOCK_TIER; head-serve's from its open at stage B) the chain's
    predicted time between words (19.2's cost: the predicted step over the words a step, the head's own h included as 19.3d's
    front and tail) must be at most 1000 / bar_T ms (R5 for a chain): the chooser (19.2, 26.7) drops every chain over it before
    its k-best choice; 19.2's budget (MT_BLOCK_BUDGET_MS) still ranks the chains left. No chain left: the wait, as R5's (`no chain
    of tier %s can serve: the best %.0f ms between words against %.0f (chain-spec 28)`; never a lower tier, never the best of the
    slower chains: 19.2's "NO CHAIN within the budget ... the best runs" does not apply under a tier).
  - *R4 for a chain:* a chain whose predicted time also meets the next tier up's bar is "above" T; it is chosen only when T is
    under pressure in the head's view (every chain of T alone has a block with no candidate with room, or PRESSURE's refusals of
    the last 60 s in one of its blocks); R0 for a chain: a request never waits while a chain of T has room in every block.
  - *Within a block:* the members of each chosen block are taken in tiers-fairness-spec 8's order among that block's
    candidates that keep the chain under the bar (R7 own and friends, R2 residential, R3 the operator's 15 %, R1 the drawn pair
    by room, R0 room first): the chooser fixes which device leads, the tier's order which of the block's equals.
  - *Mid-answer:* a block's member that drifts so that the chain's measured time passes the bar is I4's slow member (dropped,
    replaced from that block's candidates that keep the chain under it; 22.3's demotion otherwise); a chain that cannot be kept
    under the bar finishes the answer at its speed and the next answer chooses again (19.5): never a stop mid-answer.
  - *The receipt's lines (R6):* the end line's `tier=T` once a conversation, `own=1` per member drawn by R7, in each block's
    member lines.
  - *Refused at the start with N > 1 until built:* MT_BLOCK_TIER, as today. *Failure cases:* a tier table without T (refused at
    the start, as one block); no chain under the bar (the wait above); every chain under the bar has a block with no room (the
    wait, A3's estimate when 05.4's queue exists); a member's claimed t1 under its measure (the head's own measure decides: D-R3).
  - **TIER-I8c:** a head never runs a chain whose predicted time between words its own measures say is over the tier's bar.
  - *Tests (with the code):* TC1 three blocks of fake members, MT_BLOCK_TIER=fast with a table whose fast bar the fakes' chain
    meets: exit 0, the TIER line; TC2 the same with one block's only candidate slowed (MT_BLOCK_TEST_SLOW_MS, a test switch) so
    the chain misses the bar: the "no chain of tier" line, no member joined, the wait's end (exit 6 after MT_BLOCK_PAUSE_MAX_S);
    TC3 R4: a chain above T and one at T, T unpressed: the one at T chosen; TC4 a block of two equal candidates, one own (R7):
    the own one joined.
- **(3) The outvote's evidence line names the block** (block-layer-spec I22's evidence, its NEW fields): every line gains
  `"block":"<the block's identity, 32 hex>","first":F,"last":L` (the layers the member computed: the slice's under a template)
  and `"key":"<the member's key, 64 hex>"` beside its `"member"` address (the trust file goes by key, I23; "" when the session
  had no key: MT_BLOCK_ID=0, a lab switch). One block and a chain alike (one form: a reader never guesses). **CH-I106:** an
  outvote's evidence says which layers the outvoted member computed and under which key. *Test:* CH6 (its outvoted lead's line
  carries block 2's identity, first and last, and its key).
- **(4) MT_BLOCK_CMP: decided, a lab measure of the last block only** (named): it compares the members' rows where the heads
  read them (the last block's); an inner block's rows would each need a tail state of their own (16's (7)'s reason). No release
  path reads it (the profile gives it none, release-profile-spec's T row); its refusal with a tail stays. Decided under decision
  246: the integrity of inner blocks is I15's compare by kind and I21's checker (both every block), not a lab measure.
- **(5) A resume with other cuts: already caught, nothing to build.** The journal's MTBJ2 first line carries the cuts and a
  resume whose cuts differ starts from the beginning, said (18.2; mt-block.cpp: `RESUME: the journal's chain has other blocks`;
  the selftest's MTBJ2 line); head-serve's resume keeps the newest record's cuts or refuses a record without them under cuts
  choose (HS-I36, round 491; built in v2.175, round 492; HC23-HC27).
