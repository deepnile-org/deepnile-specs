# Pairing by a short code: the PAKE (specified 28 Nov 2026, round 585; open item G.32 (5); decided under decision 246; as built on the node: section 12, round 806)

## ملخص بالعربي
- لما صاحب الأجهزة يضيف جهاز جديد بكود قصير، الكود ده ضعيف (أرقام قليلة)، فلازم بروتوكول اسمه PAKE: أي تخمين غلط يتحسب
  محاولة على الخط، ومحدش يتصنّت ويجرّب الأكواد على جهازه.
- اخترنا CPace على X25519: المعيار اللي اختارته مجموعة التشفير في IRTF (CFRG) للحالة دي، الطرفين عارفين نفس الكود،
  ومن غير نقط ثابتة، وكل اللي محتاجه موجود عندنا في Monocypher.
- الكود 9 أرقام (428 913 705). الأرقام الأولى التلاتة بس هي مكان المقابلة على الشبكة بين بيتين، والتسعة كلهم سر الـ PAKE.
  جوه نفس البيت مفيش أي رقم بيبان. يعني اللي بيتجسس من برّه قدامه مليون احتمال و5 محاولات بس، وبعدها الكود بيموت.
- بعد الـ PAKE الجهازين بيطلعوا بسر قوي (32 بايت) ومفتاح الجهاز التاني، ويكمّلوا بالاقتران العادي (link-pairing-spec 6)
  من غير أي تغيير فيه. والجهاز الأساسي لازم صاحبه يدوس "موافق" على اسم الجهاز الجديد قبل ما الاقتران يخلص.

## 1. Scope
- **The problem (program-spec 10.4, PK-R1 to PK-R6):** an owner adds a computer by typing a short code shown on his home
  device. A short code has little entropy. Used as a key or hashed into anything sent, it can be tested offline against
  every possible value in a second. Used as a PAKE's password, each guess costs one online run against the device that
  shows it, and that device counts the runs.
- **What this spec gives:** from the code alone, the two devices end with (a) a 32-byte secret S known to them only and
  (b) each other's static link keys. Those are exactly link-pairing-spec's invite: from there its section 6 runs
  unchanged (the joiner's proof inside Noise IK, the peers file written before the answer, PA1 to PA7). Nothing of the
  tested pairing changes.
- **Who:** H, the home device (it shows the code; the owner approves on it: PK-R4); N, the new device (the owner types
  the code there). Friends' codes (program-spec 10.7) use the same protocol with a longer life (section 9).
- **Not here:** the owner key's signature over N's key after the pairing (directory-spec 3b.2, `dir owner pair-ask`)
  and the history key's delivery (program-spec 13): both run over the link once it is up, as today. *(Since mt-node v9.8j,
  12.8: for one owner's own computers both run in the pairing's own keys-only session, right after the link pairing: the
  owner's step. The PAKE's messages are unchanged.)*

## 2. The choice: CPace, X25519, SHA-512 (and why)
- **Balanced, not augmented.** Both devices hold the same code for five minutes; no server stores a password file. An
  augmented PAKE (OPAQUE, the CFRG's choice for client and server, built on RFC 9497's OPRF) protects a stored
  password against a server's theft: there is no stored password here. A balanced PAKE is the right class.
- **CPace** (draft-irtf-cfrg-cpace, the CFRG's selected balanced PAKE in its 2019-2020 PAKE selection): its generator is
  derived from the password and the session, so it needs no fixed points made "with nothing up the sleeve" (SPAKE2, RFC
  9382, needs two such points M and N, and its security leans on nobody knowing their discrete logarithms); one message
  each way; proven secure in the universal-composability model; and on Curve25519 it costs one hash-to-curve and two
  scalar multiplications a side.
- **The suite: CPACE-X25519-SHA512** as the draft defines it: X25519 for the group (Monocypher 4.0.3's crypto_x25519,
  vendored in tools\crypto), Elligator2 for the map to the curve (Monocypher's crypto_elligator_map), SHA-512 for the
  hash (tools\crypto\dn-sign.h's, written for Ed25519 and checked against FIPS 180-4's vectors). Every primitive is in
  the tree: no download.
- **Pinned (round 803, 3 Dec 2026):** draft-irtf-cfrg-cpace-21 (23 April 2026, the latest; not an RFC), read from the CFRG's
  own text (the copy in downloads\cpace-draft-21\, never committed); its sections 6.3, 7.2, 8.1-8.2 and appendices A.1-A.5 are the
  rules below, and the code passes every vector of its X25519 suite (PK0). Monocypher's crypto_elligator_map is RFC
  9380's Elligator 2 with Z = 2 but reads 254 bits, where the draft's field element has 255 (B.1.1's has bit 254 set):
  the code reduces the element r mod p and, when it is 2^254 or more, maps p - r instead; the map depends on r only
  through r^2, so the point is the same (named in tools\mt-link\mt-pake.h; PK0's B.1.1 checks it). If a later draft or
  the RFC changes a vector, the pin moves only by a spec patch and PK0's new vectors.
- **Rejected:** a code hashed into the link's invite (offline-testable: PK-R1 forbids it); SRP (augmented, old, and its
  group handling is a known source of faults); J-PAKE (several rounds and zero-knowledge proofs for nothing more here).

## 3. The code
- **Nine decimal digits,** shown in three groups: `428 913 705`, read aloud easily, typed on any keyboard. Made by H
  from its system's random source: d1 to d9, each uniform over 0-9 (a uniform draw of 10^9, no modulo bias).
- **The meeting group** is d1 d2 d3 (1,000 values): it says where the two meet across homes (section 4.2). It is visible
  to anyone who watches the DHT, by design. **The secret** is all nine digits: CPace's password is the whole code. So an
  attacker who watches every meeting point still faces 10^6 values with at most 5 online tries: 5 in a million a code,
  the strength program-spec 10.4 asked of its 6 digits. On one home network nothing of the code is visible at all.
- **Why nine, not six (a change asked of program-spec 10.4, the program session's):** with six digits there is no way to
  meet across homes from the code alone without revealing part of it: whatever the two devices compute from the code
  to find each other, anyone can compute for every code, and a device seen at one meeting point gives its code away.
  Three digits more pay for the meeting and leave the secret at six digits' strength. A code on one home network could
  be six, but H cannot know where N will be when it shows the code: one form for both.
- **Its life:** 5 minutes from when H shows it (PK-R2), or until 5 wrong tries, or one success, whichever first. H shows
  the number of wrong tries as they happen. A dead code is never used again (H keeps the dead codes of the last hour and
  never draws one of them again).

## 4. Finding each other (PK-R3, PK-R5)
### 4.1 On one home network (no internet needed)
- N sends, every second for the code's life, a query to the LAN's broadcast and to the PAKE's local-scope group, both at
  the fixed UDP port 41797 (section 12.1 (a): each device's own port is drawn at random, so the query cannot go to H's):
  **PKQ** = `"DNPK1"` | `'Q'` | nN (16
  random bytes, new for each query) | 16 zero bytes: 38 bytes, the size of its answer. Nothing of the code.
- Every H showing a code answers with **PKH** = `"DNPK1"` | `'H'` | nN (echoed) | nH (16, H's random for this code's
  life) to the query's source. Nothing of the code.
- N tries every H that answered, one at a time in the order found (section 12.1 (d)). On a home network that is one H.

### 4.2 Across two homes
- **The meeting point:** MP(w) = the first 20 bytes of BLAKE2b-256("DNPK-MEET1" | d1 d2 d3 | w (u64, little endian)), w =
  floor(unix time / 300). Both sides use the DHT as the link does for its names (BEP 5's announce_peer and get_peers on
  20-byte names; link-pairing-spec 5): each side announces under MP(w) of the current window and the next while its code
  lives, and looks up MP(w - 1), MP(w) and MP(w + 1) (clocks 5 minutes apart still meet). Section 12.1 (b): written first
  with H alone announcing, a router that filters by address (restricted, port-restricted) never let N's PKP in, H never
  having sent toward N.
- **Opening the routers:** each side sends, to every address the lookup gives, **PKP** = `"DNPK1"` | `'P'` | its nonce (N:
  nN; H: nH) | the other's nonce if it has one (zeros else), once a second for 20 s, as link-pairing-spec 5's beacon does:
  the first packets open each router toward the other. H's opener, and its answer to a PKP, is a PKH (nN echoed; zeros
  in an opener sent to an address the lookup gave): section 12.1 (b).
- **A relay (PK-R5):** where no direct path opens (both routers symmetric), the PAKE's datagrams ride a relay member
  under a meeting registration: both register at a relay that both reach, by the pair id BLAKE2b-128("DNPK-RELAY1" |
  MP(w)), and the relay forwards between the two registrations only, as it forwards a keyed pair's packets (link-path-spec
  8). Named, owed to link-path-spec 8 (the mt-node lane's file): the relay's meeting registration, its ceilings (proposed: 2
  registrations a pair id, 8 meeting pairs a relay, 64 KB a pair) and its own tests. Until it exists, two homes both behind symmetric
  routers pair by the link instead (section 9's invite link).

## 5. The run (the messages exactly)
Every PAKE datagram begins `"DNPK1"` (5 bytes) and a type byte; integers little endian; sid = nN | nH (32 bytes).
- **CPace's inputs:** PRS = the code's nine ASCII digits; CI = `"DNPK1"` | `"pair"` or `"friend"` (section 9); sid as
  above (it binds the run: both nonces are fresh); ADa = ADb = empty. The generator g = draft 21's
  calculate_generator (8.1-8.2): gen_str = lv_cat("CPace255", PRS, zero_bytes(len_zpad), CI, sid), lv_cat writing each
  field after its length in LEB128, len_zpad = max(0, 128 - 1 - len(prepend_len(PRS)) - len(prepend_len("CPace255")))
  (108 for the nine digits); SHA-512(gen_str)'s first 32 bytes read as a little-endian u with bit 255 cleared
  (RFC 7748's decodeUCoordinate); g = Elligator 2 of u (RFC 9380, Z = 2; section 2's note on Monocypher's map).
- **PKA (N → H):** `"DNPK1"` | `'A'` | sid (32) | Ya (32) | padding (64 zero bytes): 134 bytes. Ya = X25519(ya, g), ya a
  fresh scalar. Padded so that H's answer is never bigger than what started it (no amplification toward a forged source:
  link-path-spec 19a's rule).
- **PKB (H → N):** `"DNPK1"` | `'B'` | sid | Yb (32) | tagB (16): 86 bytes. K = X25519(yb, Ya); a K of all zeros (a
  low-order Ya; X25519 ignores bit 255 of Ya, as RFC 7748 says) is refused (no answer, the try counted). ISK =
  SHA-512(lv_cat("CPace255_ISK", sid, K) | lv_cat(Ya, ADa) | lv_cat(Yb, ADb)): draft 21's 7.2 with its
  initiator-responder transcript (transcript_ir: N, who sends PKA, is the draft's A and H its B; the messages fix the
  roles, so the ordered transcript_oc is not used). tagB = BLAKE2b-128 keyed with BLAKE2b-256("DNPK-KCB1" |
  ISK), over sid | Ya | Yb.
  - **The try is counted here:** H takes one of the code's 5 tries the moment it sends PKB, and gives it back only when
    the run's PKC proves the code (below). A run whose PKC never comes within 10 s stays counted: an attacker that checks
    tagB against its one guess and stays silent has still spent the try (CPace lets a run test one code only).
  - **Repeats and limits (round 805):** a PKA that repeats an open run's sid and Ya gets that run's PKB again and takes no
    try. No answer and no try for: the same sid with another Ya; a PKA within 1 s of the last one taken; a 5th open run;
    a PKA when every try left is held by an open run. A low-order Ya keeps its sid as a closed run, so its repeats cost
    nothing more. The code dies at its 5th wrong try only when no run is open (an open run may still give its try back).
- **PKC (N → H):** `"DNPK1"` | `'C'` | sid | tagA (16) | sealed(kA, N's static link key (32) | a length byte and N's name (up to
  64 bytes, UTF-8) | a length byte and its system (up to 32); a payload of any other shape is a wrong PKC). N's K = X25519(ya, Yb); a K of all zeros (a low-order Yb: the draft's 7.2, A aborts
  too) is treated as a wrong tagB. N checks tagB first; a wrong tagB: N drops H (a wrong H or a wrong code) and sends
  nothing more to it. tagA = BLAKE2b-128 keyed with BLAKE2b-256("DNPK-KCA1" | ISK), over sid | Yb | Ya. sealed(k, m) =
  XChaCha20-Poly1305 (Monocypher's crypto_aead_lock) with a random 24-byte nonce in front, key k, no associated data;
  kA = BLAKE2b-256("DNPK-SEALA1" | ISK).
- **H on PKC:** tagA good: the try is given back, the code is spent for any other run (one success: PK-R2), and H shows
  the owner "Add this computer? <name>, <system>" (PK-R4). Wrong tagA or a seal that does not open: the try stays counted.
- **PKD (H → N), only after the owner's approve:** `"DNPK1"` | `'D'` | sid | sealed(kB, H's static link key (32) | 1):
  kB = BLAKE2b-256("DNPK-SEALB1" | ISK). On the owner's refusal: PKD with 32 zero bytes in place of the key and a 0 byte in place of the 1 (33 bytes
  either way; the run
  ends, "failed: not approved" on both).
- **The invite they now share:** S = BLAKE2b-256("DNPK-INVITE1" | ISK). H opens an invite for the role N (S, N's key
  expected, expiry the code's end + 60 s); N, holding H's key from PKD, is the joiner: link-pairing-spec 6 runs exactly as
  written (Noise IK, the 'P' proof under S, the peers file written before the answer). Its PAIRED line ends the pairing;
  `device.pair {"state":"done"}` on both.
- **Timers:** PKA answered within 1 s or tried again (the same sid, at most 3 times); PKC due within 10 s of PKB; the
  owner's approve within the code's life; the link pairing within 60 s of PKD.

## 6. States
H (one code at a time):
```
IDLE --device.pair.new--> SHOWING (the code made; LAN answers on; MP(w) announced; tries 5)
SHOWING --PKA (at most 1 a second, 4 runs at once)--> RUNNING(sid): PKB sent, a try taken
RUNNING --PKC good--> CONFIRM (the try given back; every other run refused)    RUNNING --PKC bad, or none in 10 s--> SHOWING (the try kept)
SHOWING --the 5th wrong try, or 5 minutes--> DEAD ("failed": why)
CONFIRM --the owner approves--> PAIRING (PKD with the key; the invite open)    CONFIRM --refuses, or the code's end--> DEAD (PKD 0)
PAIRING --link-pairing-spec 6's PAIRED--> DONE        PAIRING --60 s--> DEAD (the invite closed, nothing kept)
```
N:
```
IDLE --device.pair.enter(code)--> LOOKING (PKQ on the LAN; MP(w), MP(w - 1) looked up; PKPs sent)
LOOKING --an H's PKH or PKP--> RUNNING(H): PKA sent
RUNNING --PKB with a good tagB--> CONFIRMED: PKC sent      RUNNING --tagB wrong, or 3 PKAs unanswered--> LOOKING (that H dropped)
CONFIRMED --PKD with a key--> PAIRING (the joiner, link-pairing-spec 6)     CONFIRMED --PKD 0, or the code's end--> FAILED
PAIRING --PAIRED--> DONE      LOOKING --the code's end (5 minutes after the first try)--> FAILED ("not found")
```

## 7. Failure cases
| Case | What happens |
|---|---|
| a wrong code typed | N's runs get wrong tagBs; N drops each H; H counts a try for each run; the home device shows the count |
| an eavesdropper on the LAN or the DHT | it sees nonces, Ya and Yb: CPace's messages test no code offline (PK-I1); across homes it learns the meeting group (3 digits) |
| an attacker that runs PKA with guesses | one try a run; the code dies at the 5th; its success at most 5 in 10^6 across homes, 5 in 10^9 on the LAN |
| an attacker that runs PKA and keeps silent after PKB | the try stays counted (5) |
| an attacker that floods H with PKAs | 1 a second, 4 at once: the code dies within its tries; the owner sees the wrong tries and makes a new code (a denial, named; never a pairing) |
| a fake H answering N's queries or at the meeting point | its PKB's tagB fails at N (it cannot know the code); N drops it; nothing of N's is sent to it (PKC only after a good tagB) |
| two honest pairings in one meeting group at once (1 in 1,000 a window each) | each N may run against the other H; a run against the wrong H costs that H one try and N nothing; N goes on with the next |
| a forged source address in PKA | PKB is smaller than PKA (no amplification); the try is counted (named: a forger can burn tries, as a flooder can) |
| a low-order Ya or Yb (K all zeros) | refused; counted as a wrong try |
| PKD lost | N repeats PKC every 2 s (the same sid); H answers again with the same PKD |
| the owner approves a device he did not expect | the pairing ends with it (PK-R4 makes him the last check: the name and system shown) |
| clocks more than 5 minutes apart | the LAN path is unaffected; across homes each side looks up three windows; beyond that "not found" |
| H restarts while SHOWING | the code is lost with it (never kept on disk: PK-R6); N fails "not found"; a new code |
| both routers symmetric, no relay registration yet | "not found" across homes (section 4.2's named gap) |

## 8. Invariants (each checked by a test of section 10)
- **PK-I1** nothing sent or announced lets anyone test a code value offline, but the meeting group, by design.
- **PK-I2** every PKB sent takes one try of its code; a try is given back only by a PKC that proves the code.
- **PK-I3** a code brings at most one device: after a proving PKC, no other run of that code reaches CONFIRM.
- **PK-I4** no static key, name or system leaves either device before the other's key confirmation (N's after a good tagB,
  H's after a good tagA and the owner's approve).
- **PK-I5** the pairing ends only by the owner's approve on H (PK-R4); the PAKE alone never adds a key to the peers file.
- **PK-I6** the code, ISK, S and the keys of the run are never written to a log, a file or the problem reports (PK-R6);
  logs say counts and states only.
- **PK-I7** after PKD, link-pairing-spec's PA1 to PA7 hold unchanged (the invite S is the only input).
- **PK-I8** no PAKE datagram is answered with more bytes than the one that caused it.

## 9. Friends' codes, and the invite link
- **A friend's code** (program-spec 10.7: one use, 24 hours): the same protocol with CI's `"friend"`, a life of 24 hours,
  H announcing under each window's MP(w) in turn, and the same 5 tries in all. After PKD the two owners' nodes are link
  partners; FRIEND's signatures (economy-protocol-spec 2) follow on the link. The 24 hours give an attacker no more tries.
- **The invite link** (`deepnile://pair/...` or `deepnile://friend/...`): a full link-pairing-spec invite (the inviter's key
  and a 32-byte secret), no PAKE needed, for the owner who can carry a link (a message to himself, a QR code between two
  screens). It works across any two routers once a relay can carry a keyed first contact (round 962, mt-node v9.8u: directory-spec 3b.12's meeting key carries it, built, not run).
  **`deepnile://friend/`: designed and built in round 959 (mt-node v9.8r; built, not run): directory-spec 3b.12.** Its
  text is `k` and 120 base32 characters (the inviting home's link key, the secret, its end, a check); one use, 24
  hours; no code, no PAKE, no confirmation; after the link pairing, 3b.10's step. It sits beside the two codes in
  slots of its own (one made, one taken). The relay's part is NOT built and is named there: a relay registers a
  pair of known keys (link-path-spec 8c), and the inviting home does not know the taker's key before the first
  message, so two homes with no direct path do not meet by an invite today; 3b.12 writes what is missing (a one-time
  meeting key made from the secret). `deepnile://pair/` is not built.

## 10. Tests (tools\mt-link\test\test_pake.py, NEW at the code's round; natbox homes as test_pair.py)
- **PK0** draft 21's vectors of the X25519 suite, byte for byte (tools\mt-link\mt-pake.h's selftest): A.1.2 and A.1.4
  (prepend_len, lv_cat); B.1.1 (the generator string, its hash, the decoded field element and g: Monocypher's map with
  section 2's p - r step); B.1.2-B.1.4 (Ya, Yb, K at both sides); B.1.5-B.1.6 (both transcripts and both ISKs: the
  pairing uses B.1.5's); B.1.10 (s times u0-ub: u0-u5 and u7 refused, q6 and q8-qb as printed, bit 255 set in u6 and
  u8-ub).
- **PK1** one home network, no internet (no DHT reachable): the right code: CONFIRM within 3 s, approve, PAIRED; the peers
  files hold each other's keys; a transfer intact (PK-I5, PK-I7).
- **PK2** two homes (port-restricted and restricted routers): the right code through the meeting point: PAIRED (PK-R3).
- **PK3** a wrong code: no CONFIRM; H's tries 4 left after one run; five wrong runs: DEAD "5 wrong tries" (PK-I2, PK-R2).
- **PK4** an attacker's PKA and silence after PKB: the try counted after 10 s (PK-I2).
- **PK5** a fake H at the meeting point and on the LAN: N never sends it a PKC; the real H pairs (PK-I4).
- **PK6** the owner refuses: PKD 0; nothing in either peers file (PK-I5).
- **PK7** the code's 5 minutes pass: DEAD; a PKA after it unanswered.
- **PK8** a second N with the right code after a first CONFIRM: refused (PK-I3).
- **PK9** a passive capture of a whole run (the test keeps every datagram): a dictionary of 10^6 codes tried against it by
  the test's own CPace finds nothing (PK-I1, a property check: no message holds a code-only value). As built (12.6): the
  capture is searched for every value computable from a code and the public sid alone, for the right code.
- **PK10** sizes: every answer no larger than its request (PK-I8); a forged source gets no more bytes than it sent.
- **PK11** the node's log and status lines of a whole run hold no digit group of the code, no ISK, S or key (PK-I6).
- **PK12** a low-order Ya: refused, a try counted.
- Then the link's whole list once at the end (decision 216); the timing parts (PK1, PK2) ten times.

## 11. Owed elsewhere (none applied here; each by the session that owns the file)
- **program-spec 10.4** (the program session's): the code is nine digits in three groups (section 3); `device.pair`'s
  states map to section 6's (looking = LOOKING, found = CONFIRMED, confirm = H's CONFIRM, done, failed with why: "wrong
  code", "5 wrong tries", "not found", "not approved", "expired").
- **link-pairing-spec 9** (the mt-node lane's): its "short human codes, with a PAKE (CPace, RFC 9497's family)" points
  here; RFC 9497 is OPAQUE's OPRF, not CPace's family (tools\docs-patches\r585-pairing.py, not applied).
- **link-path-spec 8** (the mt-node lane's): the relay's meeting registration (section 4.2).
- **The code** (mt-node, the mt-node lane): the PAKE layer before the pairing (a new file beside mt-node.cpp, the house's
  way), the engine's control lines for device.pair (section 12.2; the lab's tests use the same lines: a code on a command
  line is seen by every process of the system and on standard output it is in the log, PK-I6, so there is no `--pake-show`
  or `--pake-enter`); PK0-PK12.

## 12. As built in mt-node v9.8a (round 806, 3 Dec 2026; specified before its code)
The run of sections 5-7 is tools\mt-link\mt-pake.h's PakeH and PakeN (sans-IO; mt-pake 3 adds the code's life as a field and
the proving run's sid); the node gives them its sockets, its clock, its random source and its DHT.

### 12.1 The gaps closed while wiring it (the text above changed where marked)
- **(a) The LAN query's port.** The program draws each device's UDP port at random (program-spec section 52), so N cannot
  know H's. H, while SHOWING, holds a second UDP socket on the fixed **port 41797** (bound to any address, so that a
  broadcast reaches it) and joins the IPv4 local-scope group **239.255.77.80** (RFC 2365's 239.255.0.0/16: a site's own
  scope, no registration) there. N sends PKQ from its first socket to 255.255.255.255:41797 and to 239.255.77.80:41797
  (TTL 1). That socket takes PKQ alone, and only from a private source (the home network); H answers PKH from its first
  socket, so the whole run goes on there. The port is taken exclusively (Windows: SO_EXCLUSIVEADDRUSE): if another
  program holds it, H's LAN answer is off for that code (`lan=no`) and the meeting point alone serves. Named: 41797 is a
  user port not registered with IANA (a request, or a decision to keep it so, owed before the release); and one interface:
  the broadcast and the group leave by the system's default interface only (a device on two networks queries the one of
  its default route; the meeting point covers the other when the internet is there).
- **(b) Both sides meet at the point.** Each announces under MP(w) and MP(w + 1) of its own clock (again every 60 s, and at
  once when w changes) and looks up MP(w - 1), MP(w) and MP(w + 1) in turn (a new lookup when the last ended, 2 s apart
  at least). Two clocks less than 5 minutes apart are at most one window apart, so each side's lookups hold the other's
  announce. Each side sends its opener to every address found (never to its own mapped address; 64 addresses a code at
  most): N's PKP (a fresh nonce of its own, then zeros), H's PKH with nN zeros, once a second for 20 s from when the
  address was first found. **An address found again (round 965, mt-node v9.8v; open item E.20 (g)'s code half; BUILT,
  NOT RUN):** before v9.8v an address was tried for its 20 s and never again while the code lived (300 s), so a path
  that opens late (a router's mapping made by the other side's later openers, a lookup that kept finding the same
  home) was never tried a second time. Now an address that a lookup or an announce's answer gives AGAIN, 40 s or more
  after its last burst began, gets a new burst of 20 s: so 20 s of rest at least between two bursts, 6 bursts an
  address a code at most (120 s of openers in the code's 300 s), the 64 addresses unchanged; an address not found
  again gets nothing more. One opener a second an address, as before: the most a code sends is unchanged per second
  and at most six times as much in all. The cause of E.20 (g) itself (a reply that never arrives) is not mended by
  this and waits for its capture. (round 977, lane L, 9 Dec 2026: read again; no further code is exact without the
  capture. What it must decide, on the home's side and the new computer's at once: (1) does the home's PKH leave the
  home's router from the same public address and port that the opener was sent to; if not, the home's router maps by
  destination and a new computer behind a port filter can never take the answer: the mend is then a meeting through
  a third address both reach (the relay's way, as the invite already has), not a longer burst; (2) if it does, does
  the PKH arrive at the new computer's router at all: if not, something on the way drops it (a carrier's translation
  between the two homes) and the mend is the same third address; if it arrives and is not passed in, the new
  computer's router wants the home's answer from the exact port its own opener went to, and the two sides' openers
  are crossing on different ports: then the mend is in which socket each side's opener leaves from, to be read in
  the code with the capture beside it. A fresh node's STUN kind on both sides at that moment is part of the capture.) Counted: `again=` on the PAKE's status line (bursts begun after the first). Test (written, not run): test_pake.py **PK24** `--parts 24` (a silent address announced at a code's meeting point: openers in the first 24 s, almost none from 26 to 38 s, a new burst after 40 s, `again=` 0 at 35 s and 1 or more at 68 s, 5 at most at the code's end).
  H answers a PKP with a PKH (nN echoed). N takes a PKH as "an H here" when its nN is one of
  N's own nonces of the last 30 s, or zeros. H ignores a PKH, N a PKP: two H's, or two N's, of one meeting group find each
  other's announces and pass each other by.
- **(c) The sid's halves.** N's sid is the PKH's nN (or a fresh 16 bytes for a PKH with zeros) then its nH. H answers no
  PKA whose sid's second half is not its own nH (counted `bad_sid=`, no try taken): both halves fresh for every run.
- **(d) One run at a time on N** (section 6's states; 4.1 said 4 at once): the H's found wait in order, 8 at most; an H
  dropped (a wrong tagB or a low-order Yb, or 3 PKAs unanswered) is never tried again for this code (its nH and its
  address kept), and the next one runs. A PKB or PKD is taken only from the address of the H being run.
- **(e) The names after PKD.** link-pairing-spec's sessions are named by roles. Each side names a device by `d` and the
  first 8 bytes of its link key's device id in hex (17 characters): H's session is `seek NAME <H's name> <N's name> TAIL`
  and N's `seek NAME <N's name> <H's name> TAIL`, so the two sessions' roles are each other's and link-pairing-spec 5's
  names meet. H opens an invite for N's name in memory: S as 64 hex characters, until the code's end + 60 s, N's key
  expected (a good proof from any other key: refused, `pair_bad=`). N writes H's key into its peers file (a new file
  renamed over it, as PA4) before its first message, then takes the invite. Each session gets the other's address from
  the run as its first candidate (as the lab's `hint`), so on one home network the link pairing needs no DHT. An invite of
  the PAKE has no file: no .spent is written; it is spent in memory at its pairing and never kept across a restart (a node
  restarted before PAIRED has lost the pairing: a new code). If PAIRED does not come within 60 s of PKD: H drops its
  session and the invite (nothing was written: PA4's write comes only with the proof); N drops its session, the invite
  and H's line from its peers file (the file written again without it).
- **(f) A peers file is needed.** `pake show` and `pake enter` need --keys or --device-key and --peers FILE (as
  link-pairing-spec 4's inviter), else `err`. Owed to the program session, named: the release profile gives mt-node
  `--peers {data}/keys/peers.txt`, and the engine maps device.pair to 12.2's lines and 12.3's events.
- **(g) N's own clock.** N fails 5 minutes after `pake enter` when no H was ever found (section 6's "5 minutes after the
  first try" counts from the enter when nothing was tried), with why "wrong code" if some H was dropped at its tagB, else
  "not found".

### 12.2 The control lines (section 11's port of link-spec; a program's word by link-spec 16 (c))
- `pake show NAME [friend] [TAIL...]` (H): a new code, its life 5 minutes (24 hours with `friend`: CI `"DNPK1friend"`,
  section 9). NAME and TAIL are the seek the link pairing will make (TAIL: `map LHOST:LPORT=RPORT` or `allow P,P...`, `lan
  P`, `lz4`, `zstd`, as link-spec's `seek`; read when the code is made, its session made at the owner's approve). **No TAIL
  at all (mt-node v9.8e, 12.7):** a keys-only session, the link pairing alone, no forward. The
  answer is `code DDDDDDDDD life S`: the code goes to the engine in this answer alone, never to a log, a status or an
  event (PK-I6). A code dead in the last hour is never drawn again (section 3; its BLAKE2b-256 kept, not the code).
- `pake enter CODE DEVNAME SYSTEM NAME [friend] [TAIL...]` (N; no TAIL: keys-only, 12.7): CODE the nine ASCII digits; DEVNAME (at most 64 bytes) and
  SYSTEM (at most 32) percent-encoded UTF-8, no byte under 0x20 nor 0x7f once decoded; answer `ok`.
- `pake approve yes|no` (H, in CONFIRM): `ok`; else `err not waiting for the owner`.
- `pake status`: the status's PAKE line (12.4); in H's CONFIRM it ends with `name=<pct> system=<pct>`, what the owner
  is shown (PK-R4). The status every 30 s never holds the name.
- `pake cancel`: the pairing ends at once (H: failed "cancelled", its code dead; N: failed "cancelled"); `ok`.
- One pairing a node: `show` or `enter` while one runs: `err a pairing is under way (pake cancel first)`. Any other
  mistake: `err <why>`, nothing changed.
- **(mt-node v9.8j, 12.8)** `pake show NAME own` and `pake enter CODE DEVNAME SYSTEM NAME own`: an own pairing (keys-only, then
  the owner's step); `pake key`; `pake history HEX` (H) and `pake history` (N).

### 12.3 The events (link-spec 12's EV1: NEW `pake`)
`{"ev":"pake","side":"home"|"new","state":S}` with S one of `showing` (H), `looking` (N), `found` (N's CONFIRMED),
`confirm` (H's CONFIRM: the engine then asks `pake status` for the name and system), `pairing`, `done`, `failed`; H's
carry `tries_left`, N's `dropped` (the H's dropped at their tagB: "the code may be wrong" to show), `failed` a `why`:
"wrong code", "5 wrong tries", "not found", "not approved", "expired", "cancelled", "no link pairing", "peers file", "no
random source"; since v9.8j (12.8) an own pairing's "no owner step", "another owner", "owner refused" and "owner
unanswered". One event a change of any of its fields (EV-I3). No code, name, system, address or key (EV-I2, PK-I6).
program-spec 10.4's states: looking = looking, found = found, confirm = confirm, done, failed with its why.

### 12.4 Limits and counts
- H answers PKQ and PKP with PKH, 38 bytes for 38 (PK-I8), at most 2 a second a source address and 32 a second in all
  (`limited=`). PKQ and PKP are exactly 38 bytes with their last 16 bytes zero; a PAKE datagram of a wrong size or type,
  or one that comes when no pairing runs, is counted `bad=` and never answered.
- The status line: `PAKE side=... state=... why=... tries_left=N wrong=N dropped=N runs=N lan=yes|no|- dht=yes|no
  found=N q_out=N q_in=N p_out=N p_in=N h_out=N h_in=N a_in=N b_out=N c_in=N d_out=N bad=N bad_sid=N limited=N`.
- **The path that answered, in the log (round 962, mt-node v9.8u; open item E.20 (f); built, not run).** N's line at
  `found` ("an H confirmed the code") and H's line at `confirm` ("the code proved by a run") each end with the way
  the two met: "by the home network (UDP 41797)" when N's query on the home network was the one answered (N: the PKH
  echoed a nonce of a PKQ it sent; H: the run's source address is one whose PKQ it answered on that port), else "by
  the meeting point" (a PKP's nonce, or an H's own opener). A log line alone: no event, no status field and no byte
  on the wire changes; no address is written. A friend's code that is approved by itself writes no confirm line, as
  before. The log lines of an invite's run (directory-spec 3b.12) begin `INVITE:` and never `PAKE:` since v9.8u
  (four of the step's lines began `PAKE:` in v9.8r-v9.8t; an invite runs no PAKE).

### 12.5 Named shortcuts and limits (not the design's end)
- The relay's meeting registration (4.2, PK-R5) is still owed to link-path-spec 8: two homes both behind symmetric routers
  pair by the invite link (section 9) until it exists.
- A test switch, named: with MTL_TEST, MTL_PAKE_LIFE_S=N makes a code's life (and N's 5 minutes) N seconds (PK7).
- (a)'s port and its one interface, (e)'s invite lost at a restart: named above.

### 12.6 The tests as built (tools\mt-link\test\test_pake.py; natbox homes as test_pair.py)
- **PK0** and **PKR** (mt-pake.h's unit run, now in the node's selftest) and **PKN** (the node's: MP's vectors, the
  names, the percent decoding, the code's form, the control's refusals) are selftest lines.
- PK1-PK12 as section 10, each against two or more nodes behind natbox routers (one home with its broadcast for PK1 and
  the LAN cases; two homes, port-restricted and restricted, through the fake DHT for PK2). The test plays the attacker and
  the fake H itself, in the home, from raw datagrams (PK4, PK5, PK10, PK12). PK9: natbox's capture of every datagram of a
  run is searched for every value computable from a code and the public sid alone (the code's digits as text and as
  numbers, the generator string, its hash, the field element and g by the test's own CPace, its g checked first against
  B.1.1), for the right code: none found means no dictionary can test a code against these messages but by breaking X25519
  (CPace's proof); a dictionary of 10^6 codes would compute the same values for each code and only the right one could
  match, so the right code's values replace it (named). PK11 reads both nodes' whole output and status for the code (nine
  digits, the three groups as shown, its last six) and their private keys; ISK, S and a run's scalars are never known to
  the test, so it checks that no PAKE line holds a hex run of 32 bytes or more.

### 12.7 A keys-only pairing for one owner's own computers (mt-node v9.8e; decision 265; round 816, 3 Dec 2026; specified before its code)
*The need.* The program pairs its owner's own computers so that each learns the other's key (program-spec 92.3: NAME
`own-<8 hex>`, no TAIL); it forwards nothing between them. v9.8a-v9.8d refuse a TAIL with neither `map` nor `allow` (12.2's
tail check), and with a token the engine can send neither `seek` nor `drop` (link-spec 16 (c), TEST-I2): it can neither make
such a session nor end one.
*Read in v9.8d before the design.* (a) PAIRED is taken at the Noise messages (link-pairing-spec 6): the inviter's at the
joiner's first message, before its answer leaves; the joiner's at that answer, or at a first message of the inviter's under
its key; never at a hello, so a session's number plays no part in it. (b) A session goes up only on a hello of the partner
carrying the session's number, not 0, with its hear flag; the number is drawn by the listen side (a `map`) and taken from its
hello by the expose side (an `allow`). With neither side listening nor exposing both numbers stay 0: PAIRED would still come,
"up" never. (c) The glare rule (v8.1: crossing first messages, the lower key's kept for 2 s) needs both keys; before the
inviter's PAIRED only the joiner holds one, so only the joiner begins; after it either may (a rekey), as any session.

**The rule.**
1. **The form.** `pake show NAME [friend]` and `pake enter CODE DEVNAME SYSTEM NAME [friend]` with nothing after NAME (or after
   `friend`): the pairing's session is **keys-only**. A TAIL with any word keeps 12.2's check; `lz4`, `zstd` or `lan P` alone
   stay refused (a TAIL that forwards nothing names no packing). The form is each side's own (failure cases).
2. **The session.** Made by the node where 12.1 (e) makes it (H at the owner's approve, N at PKD), in memory, by the
   in-process line `seek NAME ME PEER keys home|new`: a word of the node's own; the control port's `seek` stays the lab's
   (TEST-I2 unchanged; with MTL_TEST or no token the lab may type it too; after `keys` nothing but `home` or `new`). H's
   (`home`) takes the listen side's number (a fresh odd one) and N's (`new`) the expose side's (0 until H's hello brings
   H's), so (b)'s hellos bring it up as any pairing session. It holds no map socket, no allowed port, no LAN port, no
   packing; a stream opened toward it, from either side, is refused (`REFUSED NAME: a stream on a keys-only session`,
   closed at once), and neither side opens one (no map). Its candidates and the run's address (12.1 (e)'s hint) as for
   any pairing session.
3. **Its end, by the node itself** (each side, at every pass of the loop): (i) a **sealed goodbye** of the partner (a hello
   with v6.4's goodbye flag that opened under the session's keys: only the partner can make it; a plain packet is never taken
   by a keyed session): ended at once; (ii) **up for 2 s**: up proves that both sides hold both keys (H goes up on a sealed
   hello of N's, which N can make only once it has H's answer; N on H's hello saying it hears N); (iii) **its pairing's
   cap**: N 10 s after its PAIRED (it holds H's key, and H wrote N's before it answered, PA4); H **60 s after its PAIRED**;
   (iv) **150 s after it was made** (a backstop: PKD's 60 s to PAIRED, then H's 60 s); (v) the pairing's failure: 12.1 (e)'s
   drop, as before (N's written line taken out). Ended by (ii)-(iv) with its keys up: its goodbye twice (sealed, as a dial's
   close in link-path-spec 19), then its streams, place and role freed and its keys wiped; the peers files' lines stay (they
   are the pairing's result). Logged `KEYS-ONLY NAME: ended (why; ...)`, counted (the PAKE line's NEW `ko_ended=`).
   **Why H waits for N.** H's PAIRED comes at N's first message, before N has H's answer. Had H dropped its session there and
   that answer been lost, N's next first messages (every 2 s, with the proof) would find no session for N's role at H and go
   unanswered; N's 60-s rule (12.1 (e)) would take H's line out of N's peers file while H kept N's key. While H's session
   lives, v8.1's rule answers each of them (a proof for a role whose key is held is ignored and the message taken by the key:
   link-pairing-spec 6's last bullet). (i) and (ii) both prove that N has its answer; (iii)'s 60 s outlast N's own window
   (N's 60 s count from its PKD; H's PAIRED comes after N's first message, which N sends after its PKD).
4. **Never across a restart.** The session is made in memory and never written (12.1 (e): a PAKE's invite has no file); a
   node restarted holds no keys-only session; the peers file's line is all that stays.
5. **What it shows.** The status's SESSION line says `keys` where a session says `listen` or `expose`. EV1 sends no `partner`
   and no `path` event for it (it carries none of the program's traffic; the pairing is told by `pake` alone: `pairing`, then
   `done`). The PAKE line gains `tail=keys|forward` and `ko_ended=N`. The PAKE's states are unchanged: each side says `done`
   at its PAIRED (12.1 (e)); its session may live after it by rule 3.
6. **The directory.** A keys-only session is never a link partner's session for directory-spec 10.15 (DIR-I81): a card of its
   key is routed or dialled as any other key's.

**Failure cases.**

| Case | What happens |
|---|---|
| H's answer to N's first message lost | N's first message again 2 s later; H's session still lives and answers it (v8.1's key rule); N's PAIRED; both end by (i) or (ii) |
| N's sealed hellos never reach H after N's PAIRED (the path breaks then) | N ends at (iii), 10 s; H at (iii), 60 s; both peers files hold both keys (H's PA4, N's 12.1 (e)) |
| H's PAIRED never comes (N's first messages lost, a wrong proof) | 12.1 (e)'s failure at 60 s: N's line out, H's invite closed, both sessions dropped (v) |
| the joiner killed after its PAIRED, before its goodbye | H ends at (iii), 60 s; N's restart holds no session; both files hold both keys |
| the inviter killed right after writing N's key (link-pairing-spec 7's case) | its restart knows N's key but makes no session; N's first messages go unanswered, N fails "no link pairing" at 60 s and takes H's line out; H keeps N's key (named: a stale line on H; a new code heals it: H then knows N's key, 12.1 (e)'s `knew`, no invite, the session up by the key) |
| a stream opened toward it (a buggy or hostile partner) | refused and closed (rule 2, KO-I1) |
| a plain goodbye from a forged source | never taken (a keyed session takes sealed packets only) |
| H keys-only and N with a TAIL (or the reverse) | the pairing as before; the keys-only side ends its own session by rule 3; the other side's session, with its forward, stays and keeps seeking (its owner's form; named) |
| a `pake show` or `enter` of a NAME whose keys-only session still lives (up to 60 s after `done`) | that session ended first (`a new pairing of its name`), then the new pairing begins |
| a new pairing (another NAME) with the same partner while its keys-only session lives | ended at that pairing's start of the link pairing (`a new pairing of its partner`): never taken as the new pairing's session (it would end by rule 3 under it) |
| `pake show NAME lz4` (a packing alone), or `lan P` alone | `err` (the tail check), nothing begun |
| a key known before (12.1 (e)'s `knew`: a computer paired again) | no PAIRED (no invite): the PAKE's `done` at up, as before; the session ends by (i), (ii) or (iv) |

**Invariants.** **KO-I1:** a keys-only session carries no stream: it opens no local port and every stream toward it is
refused. **KO-I2:** the inviter's keys-only session lives until the joiner's sealed goodbye, until it has been up 2 s, or until
60 s after its PAIRED, whichever comes first: never ended by its PAIRED alone. **KO-I3:** no keys-only session outlives 150 s
from its making, nor a restart. **KO-I4:** EV1 never names a keys-only session in a `partner` or `path` event.

**Tests** (tools\mt-link\test\test_pake.py; NEW with v9.8e). **PK13** one home network, no DHT, both sides keys-only (NAME
`own-<8 hex>`, no TAIL): `done` on both; each peers file holds the other's key; each side's SESSION line said `keys` while it
lived; each node's log has `KEYS-ONLY NAME: ended`, within 10 s of its `done`, and the SESSION line is gone; no EV1 `partner`
or `path` event names it on either node (KO-I4); `pake status` says `tail=keys ko_ended=1` on both. **PK14** PK13's two nodes
restarted on their files: no session of that name on either (KO-I3), both peers files as before. **PK15** H keys-only, N with
PK1's map (both sides then listen, so the session never goes up: the mixed form's worst case): `done` on both, both keys
written; H's SESSION line said `keys`; H's session ended `60 s after its pairing`, 57 to 66 s after its `done` (KO-I2's cap in
a process), while N's session with its map stays. **PK16** `pake show ft lz4`, `pake show ft lan 5` and `pake enter CODE NAME
SYSTEM ft zstd`: `err TAIL...`, no pairing begun; the control port's `seek NAME ME PEER keys` and `seek ... keys home lz4`:
`bad seek arguments`; `seek ... keys new`: OK, its SESSION line says `keys`, `drop` takes it. The selftest's PKN
NEW checks: the empty TAIL taken and a packing or `lan` alone refused; the in-process word `seek ... keys home|new` read, and
`keys` with anything else not; the end's rule on a session in memory (up 1.9 s not due, 2 s due; N 10 s and H 60 s after
PAIRED; 150 s from its making; a sealed goodbye at once; a session with a TAIL never). Named, not proven by a process case:
KO-I1's refusal (no peer of ours sends a stream to it), (iii)'s 60 s with H's answer lost (it needs a filter dropping one
datagram; PK15 proves the 60 s themselves) and (iv)'s 150 s (the selftest's).

### 12.8 The owner's step: an own pairing gives N the owner's signature and the history key (mt-node v9.8j; open item E.20 (d), the program's round P84; round 870, 3 Dec 2026; specified before its code)
*The need.* After a keys-only pairing (12.7) the two computers hold each other's link keys and nothing more. The program's
round P84 needs two things after it (program-spec 10.4's last paragraph, 13 and 92; plan 10c's G3: "one of your computers"
is true only with both): (1) the owner key's signature over N's device key, directory-spec 3b.2's OWNASK and OWNSIG, so that
N holds field 13 and the OWNREC in its `<device key file>.owner`; (2) the history key, 32 bytes that H's engine seals for N
(program-spec 13), carried to N's engine.

*Read in v9.8i before the design (the program session's three gaps, E.20 (d)).* (a) `dir owner pair-ask` sends OWNASK to
every session with dk 0 that is up, and a keys-only session has dk 0; the owner's node takes an OWNASK over any dk-0
session, a keys-only one included (12.7's rule 6 keeps it out of directory-spec 10.15's routing only). So an OWNASK sent
while the keys-only session lives would reach H. But that session ends 2 s after up, and N's `done` comes at its PAIRED,
before that up: a race, not a way. (b) Nothing gives N the owner key: the OWNREC travels only inside an OWNSIG, which needs
the ask first. (c) No node message and no control line carries the history key. (d) Found beside them: a device takes an
OWNSIG from any partner within 60 s of its ask without comparing the OWNSIG's owner with the owner it asked, so any partner
that is an owner's node could make an unpaired asking device its own (directory-spec 3b.8 closes it for every case).

**The choice.** The owner's exchange runs inside the pairing's own keys-only session, over its sealed directory datagrams
(user 1), right after the link pairing and before the session ends. That is the one moment when the two nodes hold a
session that both static keys authenticate, whose partner the code and the owner's approve chose, with nothing between the
two devices but the session's own path (direct, or a relay that sees sealed bytes only, as for any session). It keeps
OWNASK and OWNSIG exactly as 3b.1 defines them and adds three frames (directory-spec 3b.8). Its cost: the session lives two
round trips longer (H's offer, N's ask, H's two answers, N's confirmation), three frames, the word `own` on the two pake
lines, two control words (`pake key`, `pake history`) and one rule on the session's end.

**Rejected, with what each costs:**
- **(R1) Inside the PAKE's own messages** (PKC carrying N's device key and an OWNASK, PKD the OWNSIG and the history): it
  changes CPace's tested run (PK0-PK16) and its sizes (PKD would outgrow PKC: PK-I8), brings the directory's messages into a
  layer whose scope (section 1) leaves them out, sends them before Noise has authenticated the two static keys, and a
  friend's code (the same run, section 9) must never carry them.
- **(R2) `dir owner pair-ask` over a lasting link partner's session:** the program keeps none between its own computers
  (decision 265 (2); with a token the engine can neither `seek` nor `drop`, link-spec 16 (c)); a dial by card needs a card of
  H's that a private device does not give strangers (directory-spec 10.10); and N would still lack the owner key.
- **(R3) An OWNASK that names no owner** (zero bytes for "whoever holds this session"): it changes the signed bytes decided
  on 18 Nov (3b.1) and makes an ask that any owner's node would take. H's offer costs half a round trip and keeps OWNASK.
- **(R4) The node sealing the history key itself** (the engine handing it the plain 32 bytes): the network-facing process
  would then hold the key that opens every conversation. With the engine's seal the nodes carry ciphertext only
  (program-spec 10.1: the history key leaves the engine only sealed).
- **(R5) The step implied by every keys-only pairing** (no new word): a keys-only pairing for any other use (the lab's
  PK13-PK16) would start an enrolment nobody asked for, and a node without an owner key could only fail late. The word
  makes each side's intent explicit and its refusal immediate.
- **(R6) A lasting session between one owner's computers** for the step and later for the history's sync (program-spec
  13's "their partner session, whenever they meet"): decision 265 (2) keeps none. That sync is a round of its own (named).

**The rule.**
1. **The form.** `pake show NAME own` (H) and `pake enter CODE DEVNAME SYSTEM NAME own` (N) make an own pairing. `own` is the
   last word, right after NAME. It takes no TAIL (the session is keys-only, 12.7) and no `friend` (a friend's code is
   another owner's, section 9). H's line needs `--owner-key` (the owner's node, directory-spec 3b.2); else `err own needs
   --owner-key (the owner's home device)`. N's line needs `--dir` and `--device-key` (its OWNASK is signed by the device key,
   and its `.owner` is written beside that key's file); else `err own needs --dir and --device-key`. Each side's form is its
   own (the failure cases).
2. **The PAKE and the link pairing** run as 12.1-12.7 say, unchanged. The session is 12.7's keys-only session, marked own on
   each side whose form is `own`.
3. **The step begins** on each side where a pairing without `own` says `done`: at its link pairing's end (12.1 (e): its
   PAIRED, or the session up for a key known before). The PAKE's state stays `pairing` until the step ends; then `done`, or
   `failed` with the step's why. One pairing a node (12.2) still holds: no `pake show` or `enter` while the step runs.
4. **The messages** (directory-spec 3b.8 holds their bytes; each one a directory datagram, user 1, over this session alone):
   - **H**, once the session is up: **OWN_OFFER** (its OWNREC), at once and every 1 s until N's first OWNASK.
   - **N**, at the first OWN_OFFER whose OWNREC checks: if N is paired to another owner (its `.owner`) and holds no SUCCEED
     naming the offered one (3b.2), it fails at once with "another owner" and sends nothing more. Else **OWNASK** naming the
     OWNREC's owner key, at once and every 1 s until it holds both answers.
   - **H**, at each OWNASK that checks under its owner key (3b.1): the device key kept in `D\owner\devices` (3b.2), then
     **OWNSIG** (field 13 over N's device key, then H's OWNREC) and **OWN_HIST** (the engine's bytes, or none). Both go at each
     OWNASK, the same bytes each time (Ed25519's signature is deterministic).
   - **N** takes the OWNSIG when its field 13 is by the offered owner over N's own device key and its OWNREC is that owner's
     (3b.2's checks; its `.owner` written whole, a file renamed over the old one). It takes the first OWN_HIST. Holding both,
     N says `done` and sends **OWN_FIN** = BLAKE2b-256("DNILE-OWNFIN1" | the OWNSIG | the OWN_HIST's bytes), at once and every
     1 s until the session ends (rule 6).
   - **H**, at an OWN_FIN equal to its own computation over what it sent: `done`.
   - **Since mt-node v9.8m (directory-spec 3b.9, rule 2; specified 8 Dec 2026, not built):** at each OWNASK that checks H
     also makes the new computer's device record and sends, after the OWNSIG and the OWN_HIST, one OWN_DEV (0x5F) for each
     of the owner's computers that is not removed; N holds its answers only when it also holds that many records, its own
     and the home's among them. OWN_FIN's bytes do not change. `pake show NAME own` is refused with `err own: 32 computers
     already` while the owner has 32.
5. **The timers** (each side's own; one value, 20 s). The session up within 20 s of the step's beginning. H: N's first OWNASK
   within 20 s of the session's up, then N's OWN_FIN within 20 s of that OWNASK. N: H's first OWN_OFFER within 20 s of the
   session's up, then both answers within 20 s of that OWN_OFFER. A wait that runs out: `failed`, with why "no owner step"
   before the exchange began (no offer at N, no ask at H) and "owner unanswered" after.
6. **The session's end** (12.7's rule 3, for an own pairing's session): (i) the partner's sealed goodbye, at once; the step's
   end: H at its `done` or `failed`, N at its `failed`, at once; N 10 s after its `done` (its OWN_FIN repeated meanwhile,
   against a lost one); (iv) 150 s after it was made (KO-I3, unchanged). 12.7's (ii) (up 2 s) and (iii) (10 s and 60 s after
   PAIRED) do not apply to it: the step's own timers bound it. Its longest life: 60 s from PKD to PAIRED (12.1 (e)), 20 s to
   up, 20 s to the ask, 20 s to the confirmation, N's 10 s: 130 s, under (iv)'s 150 s. Ended by the step on either side: its
   goodbye twice, sealed (12.7's close). The partner's goodbye while the step runs ends the step at once, with the why that
   rule 5 gives at that moment.
7. **A failed step undoes nothing that was already valid:** the peers files' lines (the link pairing's result, 12.7), H's
   `D\owner\devices` line (an OWNASK that checked), N's `.owner` (an OWNSIG that checked). A new code heals it: 12.1 (e)'s
   `knew` (no invite, the session up by the key, the step again), and an OWNSIG of the same owner is taken again (3b.2).
8. **The control lines (12.2's port; the program's words, link-spec 16 (c)):**
   - `pake key`: `key <64 hex>`, the other side's static link key: H knows it from its CONFIRM (the proving PKC), N from
     PKD; kept until the next pairing begins. Before that: `err no key yet`. The engine seals the history key for N's link
     key (its bytes are program-spec 13's).
   - `pake history HEX` (H, an own pairing in CONFIRM, before `pake approve yes`): the engine's sealed history key, 1 to
     512 bytes as lower-case hex; `ok`. Given again in CONFIRM, it replaces the first. Anywhere else, or bytes of another
     form: `err`, nothing kept. When none was given by the approve, OWN_HIST carries no bytes and N's engine reads
     `history none`.
   - `pake history` (N, after an own pairing's `done`): `history <hex>` once, and the node wipes the bytes; `history none`
     when H sent none; a second read, a failed pairing, a pairing that is not own, or before `done`: `err no history here`.
     The bytes are kept in memory only, never in a log, a status, an event or a file, and wiped at their read, at the
     next pairing's start and at the node's exit.
   - `pake status`: the PAKE line gains, before CONFIRM's `name=` and `system=`, `own=yes|no ostep=-|up|offer|ask|done|failed
     o_out=N o_in=N o_bad=N` (`up` waits for the session up; `offer`: H offering, N waiting for the offer; `ask`: N asking,
     H waiting for the confirmation; `o_bad` counts the OWN frames refused by 12.8 and 3b.8).
   - `pake cancel` while the step runs: `failed` "cancelled", the session ended with its goodbye, nothing undone (rule 7).
9. **The events (12.3, link-spec 12).** The `pake` states are unchanged. `failed`'s why gains "no owner step", "another
   owner", "owner refused" (N refused the OWNSIG for any other reason: its `.owner` not writable, a signature that does not
   check, another owner than offered) and "owner unanswered". The `owner` events as 3b: "device_paired" on H at the first
   OWNASK taken in the step, "paired" on N at the OWNSIG taken, "pair_refused" on N at a refusal, each once a step. No event
   holds the OWNREC, field 13, the history's bytes or a key (EV-I2).
10. **What a keys-only session carries:** an own pairing's session carries the step's five frames and no other OWN frame; a
    keys-only session of a pairing without `own` carries no OWN frame at all; `dir owner pair-ask` and the REVOKEs' push skip
    every keys-only session (directory-spec 3b.8). The step's frames over any other session are refused.

**What the node expects of the engine (program-spec's own text is the program session's):** on H, `pake show NAME own`; at
`confirm` (the name and system shown from `pake status`), at the owner's "Add": `pake key`, the history key sealed for that
key, `pake history HEX`, then `pake approve yes`; H's `done` means N holds the owner's signature and the history's bytes. On
N, `pake enter CODE DEVNAME SYSTEM NAME own`; at `done`, `pake history` once (and `pake key` for H's link key if its seal uses
it); the bytes opened and kept in the protected form; the owner key and field 13 are in `<device key file>.owner`.

**Failure cases.**

| Case | What happens |
|---|---|
| H without `--owner-key` asked `own`; N without `--dir` or `--device-key` asked `own`; `own` with `friend` or with a TAIL | `err`, nothing begun |
| H `own`, N without it (the engine's slip, or N older than v9.8j) | N's session takes no OWN frame (`o_bad`), ends by 12.7 (up 2 s) with its goodbye, and N says `done` as a keys-only pairing with no `.owner`; H's step fails at that goodbye: "no owner step" |
| N `own`, H without it (or H older than v9.8j) | H says `done` as a keys-only pairing and its session ends by 12.7 with its goodbye; N's step fails at the goodbye (or at its 20 s): "no owner step", no `.owner` |
| N already paired to another owner, no SUCCEED of it | N fails "another owner" at the first offer, before any OWNASK (its device key never goes to that owner's node: OWS-I7); H fails "no owner step" at N's goodbye; the program's "Join my other computers instead" is a round of its own (decision 267 (1)) |
| an OWN_OFFER whose OWNREC does not check, or a second one of another owner | refused (`o_bad`); N's 20 s go on |
| an OWNASK that does not check under H's owner key | refused (`o_bad`), no answer; H's 20 s go on |
| an OWNSIG not by the offered owner, not over N's device key, or `.owner` not writable | N fails "owner refused" at once (inside a sealed session it is a fault, never a stranger's) |
| an OWN_HIST over 512 bytes, or a second one with other bytes | the first kept; the others refused (`o_bad`) |
| H's two answers lost | N asks again each second; H answers each with the same bytes; after 20 s N fails "owner unanswered" |
| N's OWN_FIN lost each time | N `done` (it holds both); H fails "owner unanswered" 20 s after the OWNASK; each keeps what was valid (rule 7); a new code heals |
| an OWN_FIN that differs from H's computation | refused (`o_bad`); H's 20 s go on (a fault: the session's AEAD lets no byte change on the way) |
| the session never up after PAIRED (the path broke) | each side whose step began fails "no owner step" after 20 s |
| H or N restarted during the step | the restarted node holds no session and no pairing (12.7 rule 4; the engine's `node_gone`); the other side's timers end its step |
| the owner cancels on either side during the step | `failed` "cancelled", its goodbye; the other side's step fails at that goodbye |
| a datagram of the step repeated (the network's, or a replay inside the session) | every step message is idempotent: the same OWNASK gets the same answers; N keeps its first offer, OWNSIG and OWN_HIST; H's `done` comes once |
| an OWN frame of the step over another session (a partner's, a dial's), or any OWN frame over a keys-only session that is not an own pairing's | refused (`o_bad`); never an OWNSIG (v9.8i's race closed) |
| (round 871, found in the code) an own pairing whose partner already holds a lasting session (not keys-only; decision 265 (2) keeps none between one owner's computers) | `failed` "no owner step" at the link pairing's start, before anything is written: the step never runs over another session (rule 10) |
| (round 871) an OWNASK of another device key than the step's first | refused (`o_bad`); H's answers stay the first device's |
| `pake history HEX` outside an own pairing's CONFIRM, odd or upper-case hex, over 512 bytes; `pake history` on N before `done`, after a failure or twice | `err`, nothing changed |

**Invariants.**
- **OWS-I1:** the step's frames (OWN_OFFER, OWN_HIST, OWN_FIN, and OWNASK and OWNSIG over a keys-only session) go only over
  the keys-only session of an own pairing, between that side's PAIRED and the session's end; a keys-only session of any other
  pairing carries no OWN frame.
- **OWS-I2:** N asks only the owner that its own pairing's session offered, and takes an OWNSIG only of that owner over its
  own device key.
- **OWS-I3:** the OWNREC, field 13 and the history's bytes never leave the sealed session but into N's `.owner` (3b.2's file)
  and `pake history`'s one answer on N: never a log, a status, an event, another answer or another file.
- **OWS-I4:** an own pairing says `done` on N only when N holds an OWNSIG by the offered owner over its device key (its
  `.owner` written) and the OWN_HIST; on H only when N's OWN_FIN proves that N holds exactly what H sent.
- **OWS-I5:** each side of an own pairing ends `done` or `failed` within 130 s of its PKD, and its session within 150 s of
  its making (KO-I3).
- **OWS-I6:** a failed step undoes nothing that was valid and writes nothing partial.
- **OWS-I7:** N never sends its OWNASK (its device key) to an owner's node whose OWNSIG it would refuse for being another
  owner's: it fails first.
- **OWS-I8** (directory-spec 3b.8, every case): a device takes an OWNSIG only of the owner it asked.

**Tests** (tools\mt-link\test\test_pake.py, NEW with v9.8j; the nodes with `--device-key` and `--dir`, H with `--owner-key`
and its `.ownrec` made by mt-card's `owner new`):
- **PK17** one home network, no DHT, both sides `own`, the history given in CONFIRM (random bytes the test keeps): `done` on
  both (N's first); each peers file holds the other's key; N's `dir owner status` says `paired=` H's owner and its `.owner`
  file holds two lines; H's `D\owner\devices` holds N's device key; N's `pake history` gives the test's bytes, a second read
  `err`; `pake key` on each gives the other's link key; EV1 `owner` "device_paired" on H and "paired" on N, once each; the
  `pake` states in order on both; `own=yes ostep=done` on both; H's session ended "its owner's step done", N's by H's goodbye
  or its 10 s, both within 12 s of N's `done`; no line of either node's output, status or events holds the history's hex,
  the OWNREC's or field 13's, nor a PAKE or owner line a hex run of 32 bytes or more (OWS-I3, PK-I6).
- **PK18** the mixed forms: (a) H `own`, N without: N `done` with no `.owner`, H `failed` "no owner step" within 25 s of
  its approve; (b) N `own`, H without (H with `--owner-key`): H `done`, N `failed` "no owner step" within 25 s, no `.owner`.
- **PK19** N paired to another owner (its `.owner` made by mt-card's `owner pair` under a second owner key): N `failed`
  "another owner", H `failed` "no owner step"; H's `D\owner\devices` without N's key; N's `.owner` unchanged byte for byte
  (OWS-I6, OWS-I7).
- **PK20** the refusals: `pake show NAME own` on a node without `--owner-key`, `pake show NAME own friend`, `pake show NAME
  own allow 5`, `pake enter ... NAME own` on a node without `--dir`: `err`, no pairing begun; `pake key` before any pairing:
  `err`; on H in CONFIRM `pake history` with odd hex, upper-case hex and 513 bytes: `err`; `pake history HEX` on H after the
  approve and on a pairing without `own`: `err`; `pake history` on N before `done`: `err`.
- **PK21** no history given: both `done`; N's `pake history` says `history none`, then `err`.
- **PK22** the race closed: a keys-only pairing without `own` on both sides (H with `--owner-key`): N's `dir owner pair-ask
  OWNERHEX` sent while the keys-only session is up answers `bad: no link partner is up`; no `.owner` on N.
- **PK23** PK17's two nodes restarted on their files (N's `.owner` read at the start: `paired=` the owner), a second own
  pairing between them (the `knew` path): `done` on both, a new history's bytes delivered, N's `.owner` still the owner's.
- **The selftest's PKN** NEW checks (OWS): each timer at 19.9 s not due and at 20 s due, N's 10 s; the end rule on an own
  session in memory (not at up 2 s, not at PAIRED + 10 s or + 60 s; at the step's end; at 150 s); the frames' sizes (OFFER
  141, FIN 32, HIST 0-512); OWN_FIN's hash against a vector; the refusals (an offer with one byte changed, an OWNSIG of
  another owner than asked, a FIN over another history). The OW line: OWS-I8's asked-owner check.
- PK17 and PK18 ten times (their checks of time); test_dirlocal L1-L10, test_pake PK1-PK16 and tools\mt-dir\test\
  test_owner.py's OW0 (the partners' ask, now with OWS-I8) once on v9.8j.

**Named (limits, not the design's end):** the REVOKEs N's owner made before N joined reach N at its first OWNQ (3b.2's hash),
not in the step; an observer of the session's datagrams can tell an owner's step by their sizes (nothing of their content);
the step needs v9.8j on both sides (the failure cases); the history's sync between one owner's computers (program-spec 13)
and the sessions it needs are a round of their own.
