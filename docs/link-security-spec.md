# The link's security: specification (draft 1, 14 Nov 2026), mt-node v7 ("MTL3")

## ملخص بالعربي
- **المشكلة النهارده (المراجعة المستقلة L1, L2, L5, L9):**
  - التحية بس هي اللي ليها ختم. باقي الرسايل مفتوحة، واللي في نص الطريق يقدر يقراها أو يغيّرها أو يحقن فيها.
  - كل الأجهزة شايلة سر واحد، فلو اتسرق من جهاز واحد، الشبكة كلها انكشفت.
- **الحل (نفس اللي شغال في WireGuard، وعلى نمط Noise المعروف):**
  - **لكل جهاز مفتاح خاص بيه.** المفتاح السري عمره ما بيخرج من الجهاز، والمفتاح العام عادي يتبعت لأي حد.
  - **تحية بالمفاتيح** في رحلة واحدة رايحة جاية:
    - كل جلسة تطلع منها مفاتيح جديدة، فلو مفتاح اتسرق بعدين، الكلام القديم ميتفتحش.
    - اللي بيبدأ الكلام هويته بتتخبى عن اللي في النص.
    - التحية القديمة لو حد عاد بعتها بتترفض.
  - **كل رسالة متشفرة ومتختومة**، وليها عدّاد يمنع إن حد يعيد بعتها.
  - **أسماء المقابلة في الـDHT بتتغير كل يوم ولكل اتنين لوحدهم**، فمحدش يقدر يعدّ أعضاء الشبكة.
  - **الحسابات من مكتبة Monocypher المتراجعة**، والكود بتاعنا بيربطها وبس.
- **مفيش رجوع للرسايل المفتوحة.** الجهاز اللي معاه مفاتيح بيرفض أي طرف من غير تشفير، عشان محدش يقدر يجبره ينزل لمستوى أقل.
- **الحدود بوضوح:** ده بيحمي الكلام من اللي في الطريق. لكن العضو اللي بيحسب على الكلام لسه بيشوفه، وده موضوع الخصوصية (قرار 84: بعد ما كل حاجة تخلص).

## 1. Scope
- **Covered:** the packets between two nodes (UDP), their handshake, the devices' identities and keys, the DHT rendezvous names.
- **Not covered:**
  - what a member sees of the content it computes (privacy, decision 84);
  - the signed cards and the directory (their own spec, phase 4);
  - update signing (C4).
- **The library:** Monocypher 4.0.3 (tools\crypto\monocypher since plan 08.3, round 308, beside tools\crypto\dn-sign.h;
  vendored, never modified):
  - X25519 (key agreement, RFC 7748);
  - ChaCha20-Poly1305 IETF (AEAD, RFC 8439);
  - BLAKE2b (hash and keyed MAC, RFC 7693);
  - Ed25519 (signatures, for the cards later, RFC 8032).
  - Our code writes no primitive.
- **The hash and the random source outside the library (round 984; open item G.6):** SHA-256 (FIPS 180-4: the hellos'
  proof, the DHT names, the block layer's chains and records) is `tools\crypto\dn-sha256.h`'s `dncrypto::Sha256`, and the
  system's random bytes are `tools\crypto\dn-random.h`'s `dncrypto::os_random`: each written once for mt-node, mt-block,
  mt-card and every header they share. Before the round SHA-256 was written three times (mt-node.cpp, mt-block.cpp,
  mt-draw.h) and os_random twice (mt-node.cpp, mt-id.h); the removed texts are kept as files in the lanes' `old`
  folders, compiled by nothing.
  - **CR-I2:** a digest is the one the removed copies gave, for every input. Checked in every program's selftest
    (`dncrypto::sha256_selftest`): FIPS 180-4's examples, then every length from 0 to 300 bytes, whole and in pieces,
    against one digest folded outside the code (Python's hashlib).
  - **CR-I3:** the random source is the system's alone and the same call as before the move: on Windows
    `BCryptGenRandom` with the system's preferred generator, on every other system `getentropy` (256 bytes a call). A
    refused call is `false` to its caller; there is no fallback to a generator of the program's own. Its form is
    checked in every program's selftest (`dncrypto::os_random_selftest`: a short and a long draw answer true, fill
    their buffers and nothing past them, and two draws differ).
  - Not moved, named: the program's engine keeps its own of both in its system layer (the system's own SHA-256; on
    Linux `getrandom`, tried again when a signal interrupts it). Its source and its behaviour on a failure differ from
    the network's copy, so making them one is a decision and not a move of code.

## 2. Threats and requirements
- **The attacker:**
  - on the path (reads, drops, delays, replays, injects, reorders, forges any packet);
  - in the DHT (runs many nodes, announces false addresses);
  - holding one device's keys (a stolen laptop).
- **S1 Confidentiality:** nobody on the path reads a byte of any stream, control frame or KEEP.
- **S2 Integrity and authenticity:** a packet that was not sealed by the session's partner is dropped. A byte changed, or a packet forged, is never delivered or acted on.
- **S3 No replay:** a packet or a handshake message received again is dropped. Its counter is checked against a window.
- **S4 Forward secrecy:** a device's long-term key stolen later does not open past sessions (an ephemeral X25519 key on both sides of every handshake).
- **S5 One identity per device:**
  - each device has its own key pair;
  - a stolen key impersonates that device only;
  - removing its public key from the others' lists revokes it.
- **S6 No downgrade:** a node with keys never speaks plaintext. A handshake that does not complete brings no session.
- **S7 Identity hiding:** the initiator's identity is encrypted in the handshake, so a passive observer learns at most who the responder is.
- **S8 Unlinkable rendezvous:**
  - the DHT name two devices meet under is derived from both public keys and the day;
  - nobody without one of the two keys can compute it;
  - it changes daily;
  - a holder of one device's key learns only that device's partners (L5).
- **S9 Denial of service:**
  - a handshake costs the responder work only once the initiator has proven it knows the responder's public key (the IK pattern's first message);
  - under load, a cookie (WireGuard's) makes an initiator prove its address first (later, section 9);
  - forged packets cost one AEAD check each and are dropped.
- **S10 Keys never leave the device in clear** and are never printed. A key file is readable by its user only.

## 3. Identities and keys
- **Each device:**
  - an X25519 static key pair (handshakes);
  - an Ed25519 key pair (signing cards; phase 4).
  - Kept in `<name>.key` beside the old secret file, mode 600 (Windows: the user only).
  - The device id is the first 16 bytes of BLAKE2b(static public key), shown as hex.
- **Who may talk to whom (lab, M0):**
  - each node has a peers file listing role → public key: `pc <hex>`, `mac <hex>`, `friend <hex>`;
  - a handshake from a key not in the list is refused;
  - public keys are not secret: they are shown, sent and committed freely.
- **The real network (phase 4):** any key may handshake. What a key may do is decided by the directory's signed cards and the block layer's identity checks (I17), not by a list.
- **The old shared secret:** used only once, to bring the lab's three devices from v6.5 to v7 (the pairing message of section 7), then removed.

## 4. The handshake (Noise IK: `Noise_IK_25519_ChaChaPoly_BLAKE2b`, as WireGuard's, prologue "MTL3 lab")
- **The initiator** knows the responder's static public key (from the peers file, or from the responder's card later).
- **Message 1 (initiator → responder):** `e, es, s, ss` plus a payload. The payload carries:
  - its role;
  - its time (TAI64N, as WireGuard) against replay;
  - its life number (v6.1's), and the flags it speaks.
- **Message 2 (responder → initiator):** `e, ee, se` plus a payload: its role, its life, its flags.
- **The second door (v7.1, 14 Nov; round 197b found it missing):**
  - both payloads end with the sender's second door when it has one: 'D', its public IPv4 (4 bytes) and port (2), as its STUN saw them. In v6 this address rode in the hello, signed with the shared secret; v7's first message replaced the hello and carried none;
  - the responder sends message 2 to message 1's source **and** to the initiator's second door;
  - each side then takes the other's second door from the payload, which is authenticated: no address is learned from anything in the clear (S2). From there, v6's split path (send to the partner's second door, take from its first socket) works sealed, as before;
  - *why:* on a home router that does not bring a reply back to the mapped port it came from, the answer to message 1 went only to that port and was lost. The link between the lab's PC and Mac works only by the split path.
  - Without a second door (a router that maps one port only), the payload carries none and message 2 goes to the source alone, as in v7.0.
- **Then two transport keys,** one each way (Noise's Split). The session's receiver indexes are random 32-bit numbers sent in the clear: each side names the session it expects the packet for. They are not secrets and are never trusted alone.
- **Replay of message 1:** the responder keeps, per initiator key, the greatest time accepted and refuses an older or equal one. A replayed message 1 never starts a second session.
- **Retries:** message 1 is sent again with a new ephemeral key after 1 s if no answer came, at most 20 times per 2 min (WireGuard's rhythm); then the node looks for the partner again (the DHT, v6.5's paths).
- **Rekey:**
  - a new handshake after 120 s or 2^60 packets, whichever comes first;
  - the old keys stay valid for 10 s more, so packets in flight still open;
  - a session's keys are erased (zeroed) 180 s after its last use.

## 5. Transport packets
```
"MTL3" | type (1) | receiver index (4) | counter (8, little endian) | AEAD(header as associated data, v6.5's body)
```
- **The body:** the same as v6.5's packet after its 10-byte header: DATA, ACK, KEEP with its echo, the frames, F_WINDOW. All of it is sealed.
- **The nonce:** the 64-bit counter, increasing for each packet a key seals. It is never reused: a key is retired before its counter could wrap.
- **The replay window:** a sliding bitmap of 2048 counters (RFC 6479). A counter below the window, or one already seen, is dropped silently. A packet is accepted only after its seal opened.
- **Sizes:** the AEAD adds 16 bytes and the header 18 (v6.5's was 10). MAX_FRAME shrinks by 24, so a packet still fits in 1,232 bytes (the safe IPv6/UDP size).
- **Order of checks:**
  1. the length;
  2. the type;
  3. the receiver index is a known session;
  4. the counter is inside the window and not seen;
  5. the AEAD opens;
  6. the window is updated;
  7. only then is anything of the body read or acted on (v6.5's on_data, on_ack, on_keep).

## 6. What stays clear, and why
- **In every packet:** the magic, the type, the receiver index and the counter, since a node needs them before it can open anything. They reveal that two addresses talk and how much. They do not reveal who the devices are (S7), nor any byte of the content.
- **The DHT messages (BEP 5):** they have to be readable by the DHT's nodes. They carry only the rotating names of S8 and addresses.
- **STUN:** public by its nature (our own address as others see it).

## 7. From v6.5 to v7 (the lab's three devices)
1. Each device makes its keys (`mt-node --make-keys <name>`) and shows its public key and device id. The secret key is never shown.
2. The lab's PC collects the three public keys into each device's peers file. The files are public, so they may go by the lab's file port or in a package for the other device.
3. The new binary starts on each device with `--keys` and `--peers`. It speaks only MTL3 to those peers (S6) and keeps v6.5's behaviour inside the sealed packets.
4. The old shared secret file is moved aside on each device.
5. The tests of section 8 pass first in the emulation, then on the devices: the same rounds as v6.5, plus the attacks of section 8.
- **15 Nov (v8.2):** the keys no longer go by hand. docs\link-pairing-spec.md: an invite given once, and the two devices learn each other's keys by themselves inside the sealed first message. Steps 1-2 above were the lab's way, not a network's.

## 8. Tests (all automatic; the timing ones ten times)
- **The selftest:** Monocypher's primitives against the published vectors:
  - RFC 7748 X25519 (section 5.2 and the 6.1 iteration);
  - RFC 8439 ChaCha20-Poly1305 (section 2.8.2);
  - RFC 7693 BLAKE2b ("abc");
  - a full Noise IK handshake between two in-process parties: both get the same keys, and a wrong static key gets nothing.
- **The emulation list (v6.5's), all of it, through MTL3.**
- **Attacks (a test proxy between two nodes, test_v7.py):**
  - a byte flipped anywhere in a packet: dropped, never delivered (counted);
  - a packet replayed, now or 10 min later: dropped;
  - a forged packet with a valid receiver index and counter: dropped;
  - a message 1 replayed: no second session;
  - a node with a key not in the peers file: refused;
  - a plaintext v6.5 hello to a v7 node: refused, no session (S6);
  - a captured session's traffic with the static keys revealed afterwards: still unreadable (S4).
    This is checked by keeping the ephemeral keys out of reach: the test shows the transport keys depend on them.
- **Rekey under load:** a 200 MB transfer across three rekeys arrives intact, in order, with no stall over 100 ms.
- **Speed:** the throughput and CPU of a 50 MB transfer, against v6.5, on this PC. The prediction: under 5% more CPU, the same throughput up to 100 Mbit/s.

## 8b. v7.0 as built (14 Nov, round 194)
- **Keys:** `mt-node --make-keys FILE` makes a key (from the system's own random source, never over an old file) and prints its public key and device id. `--keys FILE --peers FILE` turns MTL3 on.
- **Without keys** the binary is v6.5. The whole emulation list keeps covering the transport underneath. A node with keys never talks to one without (S6).
- **The sizes:** a sealed packet is the v6.5 packet plus 33 bytes (the 17-byte header and the 16-byte tag). The largest is 1,226 bytes, inside the 1,232 that every IPv6 path carries, so MAX_FRAME did not change.
- **Limits of v7.0, named:**
  - **Relays and introducers are off with keys:** their cards are proven by the shared secret. Relays came back keyed in v8.3 (link-path-spec 8c). **Introductions stay off with keys (plan 02's 02.10, decided 17 Nov):** a keyed introduction would hand a device's partners' addresses to each other (privacy: no device learns more than it needs), and its job (a rejoin without the DHT, B.1) is done by the partner cache with keys (v8.7b), the home record (v8.6) and the member relays (v9.2). With keys every "MTR1" packet is ignored and F_CARDS is sent only without keys; the shared-secret mode and v5's relay stay in the code for the tests that use them, their removal before the code is public being plan 08's.
  - **Our own echo (02.10, specified 17 Nov, built 17 Nov in mt-node v9.3l):** a packet on the home-network socket whose source is one of this node's own host candidates (our LAN address with our first or second socket's port) is our own broadcast come back: dropped before any check, counted `own_echo`, never in hs_bad or mac1_bad (since v8.8 a node's own 'J' fails mac1, so the echo is counted there today: NOT VERIFIED on the devices; SE1 reads both counters before the change). **SEC-I1:** our own echo never moves a security counter. *As built:* the check stands on the first socket too (a node whose first socket is on the home network's port hears its broadcast there), right after the receive, before the meter (link-path-spec 20) and any other look; our host candidates are looked up once a second; `own_echo=` in the session line's v7 part. *SE1 as written:* test_bcast.py `--echo`, with natbox's new `--bcast-echo 1` (the emulated router did not give a sender its own broadcast back; a real stack does): on the binary before, the run shows which counter the echo moved.
  - **The cost:** about twice v6.5's CPU at full speed (38.8 against 69.4 MB/s on this PC). Monocypher is portable C. A vectorized AEAD (libsodium's) is the later step if it matters. At home lines' speeds it limits nothing. **The trigger (02.10):** a faster AEAD when a measured line of a member passes 250 Mbit/s, or sealing takes more than 5% of a core at the measured peak (test_v7's Speed part once on the deployed version: a 50 MB transfer's throughput and CPU); any library is a download: the founder's yes first.
  - **The key file is protected only as the user's file:** the OS's protected store: section 9d (02.10; built in v9.3l: `--protect-keys`, Windows' DPAPI).

## 9a. The cookie under load (v8.8, WireGuard's; S9's second half; the work order's item 9; written 16 Nov)
(17 Nov, v9.3e: a relay's registration has the same door: docs\link-path-spec.md 8d, "The relay's front door".)
### ملخص بالعربي
- **المشكلة:** أول رسالة في المصافحة بتكلّف اللي بيرد عليها عمليتين X25519 قبل ما يعرف هي مين. لو حد غرّق الجهاز بيها
  (من عناوين مزيفة كمان)، الجهاز بيصرف وقته على حسابات من غير فايدة.
- **الحل (زي WireGuard):** كل رسالة أولى بتشيل mac1: بصمة بمفتاح الطرف التاني العام، بتتشيك قبل أي حساب تقيل، فالزبالة
  العشوائية بتتشال ببلاش. ولو الجهاز تحت ضغط، بيرد بـ"كوكي" مربوط بعنوان المرسل بدل ما يحسب، والمرسل بيبعت تاني ومعاه
  mac2 بالكوكي. كده يتأكد إن العنوان حقيقي وبيرد، قبل ما يصرف أي حساب.
- **التوافق:** الرسالة الجديدة نوعها 'J'. النسخ القديمة بتتجاهلها، فالجهاز الجديد بيرجع لـ'I' القديمة بعد 3 محاولات من غير رد.

### 9a.1 Messages
- **'J', a first message with its two MACs:** `"MTL3" 'J' | sender index (4) | Noise message 1 (as 'I') | mac1 (16) |
  mac2 (16)`.
  - mac1 = BLAKE2b-128 keyed with BLAKE2b-256("MTL3 mac1" | the responder's static public key), over everything
    before mac1. Anyone who knows the responder's public key can make it (public keys are not secret): it stops blind
    floods only, and costs the responder one keyed hash.
  - mac2 = BLAKE2b-128 keyed with the cookie, over everything before mac2; sixteen zero bytes when the initiator has
    no cookie younger than 120 s from this responder.
- **'C', the cookie reply:** `"MTL3" 'C' | the initiator's index from the 'J' (4) | nonce (24, random) | the sealed
  cookie (16 + 16)`, XChaCha20-Poly1305 with key BLAKE2b-256("MTL3 cookie" | the responder's static public key) and the
  'J''s mac1 as associated data: only the one who sent that 'J' (and knows the responder's key) opens it, and it
  answers that message only.
  - The cookie = BLAKE2b-128 keyed with the responder's cookie secret, over the 'J''s source address and port (as the
    responder saw them). The secret: 32 random bytes, a new one every 120 s; the previous one is still accepted.
- **'I' stays:** a v8.6 initiator's first message, without MACs, taken as today when the responder is not under load.

### 9a.2 The responder
- **Every 'J':** mac1 checked first (a keyed hash, no X25519); a wrong mac1: dropped, counted.
- **Not under load:** a 'J' with a right mac1 is answered as an 'I' (its mac2 not looked at). *Except a stranger's
  (v9.3m, open item B.41; link-path-spec 19, "A stranger's first message needs mac2"):* a 'J' whose static key is not
  a partner's needs mac2 for its source, load or not; without it a 'C' (one a second to a source) and nothing else,
  and a stranger's 'I' is dropped. Partners by `--peers` keep the rule above (CK-I4).
- **Under load** (more than MTL_HS_LOAD first messages, 20 by default, in the last second, 'I' and 'J' alike, counted
  before any check): a 'J' needs a right mac2 for its source (the current or the previous secret); without one it gets
  a 'C' (at most one 'C' per source address a second) and no X25519 is done. An 'I' under load is dropped (an old
  initiator cannot prove its address; it gets through as soon as the load is gone).
- Load ends by itself: the count is of the last second only.

### 9a.3 The initiator
- It sends 'J' (mac2 with its cookie for that responder, or zeros). A 'C' whose index is its pending handshake's and
  that opens with its last mac1: the cookie kept for 120 s; the next retry (section 4's rhythm, 1 s) carries its mac2.
- **An older responder:** a v8.6 node ignores 'J' (an unknown type). After 3 'J's without a message 2 the initiator
  sends 'I's for that partner (and goes on with them until a restart of either side: the rule is per session). A
  pairing joiner does the same (the inviter's public key is in the invite).

### 9a.4 Failure cases
| case | what happens |
|---|---|
| a flood of random packets typed 'J' | mac1 fails: dropped for a keyed hash each; no X25519 |
| a flood of right-mac1 'J's from false addresses (the attacker knows the public key) | under load: each gets a 'C' (rate-limited per address), no X25519; the 'C's go to the false addresses and nobody answers them |
| a flood from real addresses that answer the 'C' | each such address pays a round trip and its own X25519 to make a handshake count; the responder's X25519 is spent on reachable addresses only; S9 asks no more (WireGuard's line) |
| the real partner during a flood | it gets a 'C', retries with mac2 within 1 s, the handshake goes on (at most ~2 s late) |
| a 'C' replayed or for another handshake | it does not open (its associated data is that 'J''s mac1): ignored |
| the partner's address changes between the 'C' and the retry | the mac2 is wrong for the new address: one more 'C' |
| a v8.6 responder | 'J' ignored; 'I' after 3 tries (about 3 s late, once a session) |
| a v8.6 initiator ('I') during a flood | dropped until the load ends |
| the clock | nothing here depends on the clock but the 120 s rotation of the node's own secret |

### 9a.5 Invariants
- **CK-I1:** a responder under load does no X25519 for a first message whose source has not proven, with mac2, that it
  receives at its address.
- **CK-I2:** a 'J' with a wrong mac1 never costs an X25519.
- **CK-I3:** a 'C' tells nothing to anyone but the sender of that 'J' (sealed, bound to its mac1).
- **CK-I4:** without load, a v8.8 pair connects as a v8.7 pair does (the same handshake, the same times).

### 9a.6 Tests (tools\mt-link\test\test_cookie.py; in the emulation list)
- CK1 two v8.8 nodes, no load: up and sealed as before, the counters show 'J' sent and taken.
- CK2 a flood of 2000 random 'J's a second at a node: every one dropped by mac1 (the X25519 counter does not move); the
  real partner connects and a transfer is intact.
- CK3 a flood of right-mac1 'J's from 50 false addresses (a test sender that knows the public key): the node under
  load sends 'C's and does no X25519 for them; the real partner, restarted during the flood, comes back (with its
  mac2) within 5 s.
- CK4 a v8.8 node and a v8.6d node, both ways: up (the 'I' fallback after 3 tries), within 10 s.
- CK5 a 'C' replayed to another handshake: ignored.

## 9. Later (named, not in v7.0)
- The open network's identities from signed cards (phase 4), instead of the peers file.
- Keys in the OS's protected store (Windows DPAPI, macOS Keychain) instead of a file readable by the user.
- A node that can only be sealed, whatever its arguments; the clear and shared-secret modes' code out of the source: section 9g.

## 9b. Two first messages that cross (v9.0; open item B.30; found by round 271's CK4)
- **The fault:** both ends sent a first message at once; each answered the other's and, by answering, dropped its own
  pending one; the answer to its own then found nothing pending and was thrown away. Each end was left on the other's
  handshake, as its responder: two different keys, nothing opened until the next try (8 s). The rule of 9a.3's glare
  (the lower key keeps its own and answers none) holds only for 2 s from the start of its own series (round 207), and
  a v8.8+ node's first try is a 'J' that a v8.6d node ignores, so its 'I' comes after that.
- **The rule (v9.0):** an end that answers the partner's first message while its own is pending keeps its own pending
  when its key is the lower one (the lower key's handshake is the one both keep), or when the partner has never sent a
  'J' (it may be older than v8.8: such a node drops its own when it answers ours, so ours must complete). It takes the
  answer to its own when it comes and moves to that handshake as a rekey (the other end follows on the first packet).
  An end with the higher key, the partner speaking 'J', drops its own as before.
- **Cases:** two v9.0 ends crossing: both end on the lower key's handshake; a v9.0 end and a v8.6d end crossing: both end
  on the v9.0 end's handshake (the old end drops its own when it answers); a first message that never arrives: the
  other end's handshake stands, and the pending one completes later as a rekey.
- **Invariant:** two ends that both complete a handshake in a crossing end on the same one within one round trip.
- **Tests (tools\mt-link\test\test_crossing.py; in the list):** X1 two v9.0 nodes started at once with no glare
  window (MTL_TEST_GLARE_WINDOW_S=0, a test switch), ten times: up within 3 s each time; X2 a v9.0 node and a v8.6d
  node started at once, ten times, the old one on either side: up within 10 s each time; CK4 in the batch's 11 runs.

## 9c. The minimum-version statement on the link (v9.3f draft; decision 93; plan 02's 02.5; open item G.3's last line)
- **Why:** decision 93 (a protocol update is mandatory for every user) is built in the block layer (round 288:
  mt-block's greetings carry "pv" and "minver"; tools\mt-block\mt-minver.h). A device that runs only the link (a relay,
  a member between chains) never heard it, and an old link (the 77-byte relay registration, link-path-spec 8d's door)
  could never be retired.
- **The link's protocol version:** the network's one pv (update-trust-spec 5b: the link, the blocks and the directory
  together): MTL_PV = 1 in mt-node, as mt-block's MT_BLOCK_PV. A node that says nothing is pv 0.
- **The frame:** F_MINVER = 18, sealed, stream 0, once after every handshake (new keys included) and again when this
  node takes a newer statement (v9.3g; v9.3f sent it once a program run, so a partner that restarted never got it and
  judged a current node pv 0: round 305): pv (4 bytes, little-endian) | the statement (96 bytes, 5b's "DNV1" form) or nothing (4 bytes in all when
  the node holds none). An older node has no branch for kind 18 and ignores it.
- **The release key:** MTL_RELEASE_KEY (64 hex, the public half), else MT_BLOCK_RELEASE_KEY (one switch for the
  device's two programs). None given: no statement is taken (the lab's and the tests' case: the founder holds the
  network's keys, decision 86).
- **The file:** --minver FILE (mt-block's MT_BLOCK_MINVER format: the statement in hex, one line); read at the start
  and every 60 s (mt-block may have written a newer one); written by a temporary file and a rename.
- **Before the deadline:** nothing refused. A partner below the minimum: one log line a session ("PARTNER <role>:
  protocol <pv>, the network's minimum <N> from <date>"); this node below it: "update before <date>" once a start.
- **From the deadline on:** a node that holds the statement takes no session with a partner below the minimum. On the
  partner's F_MINVER (or 30 s after the last handshake without one: pv 0; the partner's pv is judged again from
  every handshake) it says the goodbye (the quit command's packet, to this session only), ends its own side of the
  session too and erases its sealed keys (v9.3f kept the session up and its keep-alives went on, round 305's T-MV3;
  v9.3g reset it but kept the keys, so the partner's packets under them brought it up again in a loop, round 306),
  and does not answer that key's first messages, nor send it any, for 10 minutes (MTL_TEST_MV_HOLD_S, a
  test switch), then tries again (the partner may have updated). Its own program never stops itself (the network
  never dictates what a device runs); a node below the minimum is refused by the others and says so in its log and
  its status ("minver: below ...").
- **Not carried, named:** the pairing (link-pairing-spec) and the relay's registration carry no pv: a relay passes
  sealed packets it cannot read; the two ends' session enforces.
- **Failure cases:** a statement another key signed, cut, or not "DNV1": ignored and counted (minver_bad), the
  session goes on (MV-I1); an older sequence: ignored; a higher sequence with a lower minimum: refused, the held one
  stays (MV-I2); an older partner (no F_MINVER): pv 0 after 30 s, refused only from a deadline whose minimum is above 0;
  the file damaged: started without one, the next session gives it; the clock far behind: enforced late (5b's named
  limit); both ends below and neither holds it: they work together until one hears it (5b).
- **Invariants:** MV-I1 to MV-I5 of update-trust-spec 5b for the link, and (MV-L1) a session refused for the version
  is closed by the goodbye, never by silence, on both sides: the partner's log says why; (MV-L2, v9.3g) two current
  nodes are never refused, whatever restarts or new keys come between them. MV-L1's order (v9.7m, round 700: the refusing node sends its own F_MINVER
  (its pv and the statement it holds) at once, outside the pacer and ahead of its queue, just before the goodbye, so the partner
  takes the statement and says why before the goodbye ends its session; round 650's T-MV3 on v9.7l: the partner's frame came
  before the refusing node's own F_MINVER had left its queue, the goodbye went at once, the reset emptied the queue, and the
  partner's log said only that the partner said goodbye). Named: a loss of that one packet (or of an earlier one it waits behind)
  leaves the partner the goodbye without its reason, never silence; the hold and the next try are unchanged.
- **Tests (tools\mt-link\test\test_minver.py):** T-MV1 a statement spreads over a session (B holds it after up, its
  file written); T-MV2 another key's or a cut statement ignored and counted, the session up; T-MV3 the deadline past,
  B at pv 0 (MTL_TEST_PV): A's goodbye within 2 s of B's frame, B's log names the version, B still runs, A answers B
  nothing for the hold; with B at pv 1 they come up; T-MV4 A new, B an older binary, the deadline ahead: up, "update
  before" logged; past: refused 30 s after up; T-MV5 a higher sequence with a lower minimum refused (MV-I2); T-MV6
  (MV-L2) both current, B restarts, new keys every 15 s: still up 40 s later, no goodbye, nobody judged pv 0.

## 9d. The device key file and the key at rest (plan 06's round 06.4 and plan 02's 02.10; specified 17 Nov; 02.10's half built 17 Nov in mt-node v9.3l, 06.4's mt-node half in v9.3m: "As built" in each part)
- **The key at rest (02.10):** on Windows a key file may hold a DPAPI blob (CryptProtectData, the user's scope,
  crypt32.lib, no admin): `"DNK1" 'D' | blob`; a plain file is 64 hex characters and a newline (today's form, still
  read). `mt-node --protect-keys FILE` writes FILE.dpapi from FILE, checks it reads back to the same public key, and
  moves FILE to FILE.plain-<date> (the lab never deletes; the installer, later, writes the protected form directly).
  On macOS the plain file with mode 0600 (written so since v7) stays; the Keychain is the installer's (it may show a
  dialog on the owner's screen: never from here). Named limit: DPAPI keeps the key from other users and from a disk
  read offline, not from a program running as the same user (as every user-scope store). The same format is read by
  tools\mt-block\mt-id.h's load_key (the member's key, later the owner key: plan 03). A blob made on another user or
  device: CryptUnprotectData fails, the program does not start ("its key file cannot be unprotected here").
  **SEC-I3:** a protected key file never holds the secret key's bytes in the clear.
- **A stream's plaintext (02.10; privacy-spec 5.4):** every buffer that holds a stream's plaintext uses a zeroing
  allocator (memory zeroed before it is returned, at every reallocation too, as libsodium's sodium_free and Botan's
  secure_vector do): Stream::outq, Out::pkt (the inflight packets kept for retransmission), the send queue, the
  out-of-order map, and LzEnc / LzDec's buffers. Strings shorter than the small-string size (15 bytes on MSVC) live
  inside the object: packets are larger, so the data paths are covered. Named limit kept: the system's socket buffers.
  **SEC-I2:** no freed block of a stream's plaintext keeps its bytes.
- `--device-key FILE`: the device's one key file (block-layer-spec I23, "One device, one key"): the 32-byte seed S,
  as 64 hex characters or (02.10) a DPAPI blob. The link's static X25519 secret is BLAKE2b-256 keyed with S over
  "DNILE-LINK-X25519-1" (`link_secret`, mt-id.h, which mt-node includes: one loader for both programs); the device's
  Ed25519 key comes from S as in mt-block. `--show-keys` prints the two public keys and nothing else.
- `--keys FILE` (a raw X25519 secret) stays for the lab's deployed nodes and the friend's link until each is
  redeployed; both given: exit 2. A partner's peers file names the link's public key as today, so a device that
  moves from `--keys` to `--device-key` gets a new link key: its partners' peers files change with it (never one
  without the other: the link drops, open item B.23's story).
- Test: test_devicekey.py (HK6): the two public keys `--show-keys` prints equal mt-block's and `link_secret`'s.
- **The mt-node half in detail (06.4; specified 17 Nov before v9.3m's code):**
  - `--device-key FILE` reads FILE with mt-id.h's `load_key` (one loader for the device's programs: its two forms, its
    16 KB bound, its wipes); the link's static secret is `link_secret(S)`, given by `load_key` before S is wiped; the
    link's public key is its X25519 public key. The node's log names the device id (as with `--keys`) and the device
    key's first 8 bytes in hex, once.
  - A missing FILE when a node starts: made by `load_key` as mt-block makes it (a new seed from the system's random
    source, 64 hex and a newline, never over another file, 0600 off Windows), logged "KEYS the device key file was made
    now". Whichever of the device's programs starts first makes the one key (KEY-I1). Decided here (the plan did not
    say): `--show-keys` never makes a file; a missing FILE is exit 1.
  - Exits and messages (stderr; stdout holds only `--show-keys`' two lines):

    | case | message | exit |
    |---|---|---|
    | `--device-key` and `--keys` both | "one key: --device-key or --keys" | 2 |
    | `--device-key` and `--secret-file` both | "--device-key or --secret-file, not both (v7 never falls back to the shared secret)" | 2 |
    | `--show-keys` without `--device-key` | "--show-keys needs --device-key FILE" | 2 |
    | the file damaged | `load_key`'s: "its key file FILE is damaged (64 hex characters expected)" or "... (too long for a key)" | 1 |
    | a DPAPI blob of another user or device | "its key file FILE cannot be unprotected here (DNK1: made for another user or device)" | 1 |
    | a DNK1 file off Windows | "its key file FILE is protected for Windows (DNK1): it cannot be read here" | 1 |
    | `--show-keys` and FILE missing | "its key file FILE cannot be read" (nothing made) | 1 |
    | FILE cannot be made or read at a start | `load_key`'s ("cannot be made", "could not be written", "cannot be read") | 1 |

  - `--show-keys` prints two lines and exits 0: "device key <64 hex>" (Ed25519, the key mt-block's "MEMBER key"
    prints) then "link key <64 hex>" (X25519, the key a partner's peers file names). Never the seed nor a secret.
  - The files that sit beside the key file (link-path-spec 14's partner and relay caches, 20's meter) take the device
    key file's name as they took `--keys`'s.
  - Named: `--protect-keys` given a device key file protects its 32 seed bytes rightly (`load_key` reads that form) but
    prints the X25519 key of the seed as if the seed were a link secret: a misleading line, not a wrong file (the
    installer, later, writes the protected form itself).
  - **As built (mt-node v9.3m, 17 Nov; tools\mt-link\patches\v93m-device-key.py; tools\mt-block\mt-id.h only read).**
    `dk_read(file, make, ...)`: a missing file with `make` off is refused before `load_key` is called (so `load_key`'s
    own "make it" never runs for `--show-keys`); otherwise `load_key(file, key, link_sk)` gives the device key and
    `link_secret(S)` straight into the node's static secret; the Ed25519 secret half is wiped at once (mt-node signs
    nothing with it yet: plan 03's card writer will). The conflicts are judged after every option is read, so their
    order on the command line does not matter; `--show-keys` answers before the node starts anything (no socket, no
    log line). The log at a start: "KEYS the device key file was made now: FILE" when it was, then "KEYS the device key
    <16 hex>... (its first 8 bytes)". `keys_file` takes the device key file's name after the load, so the caches and
    the meter sit beside it. Selftest "DK": `link_secret` on the public test seed 0..31 (mt-id.h's vector), the device
    key from the same seed, a file of it read back to both, a damaged one refused ("damaged"), a missing one not made
    (files in the system's temporary folder, removed after). Tests as written (NOT RUN): test_devicekey.py DK0-DK8
    (DK2, mt-block's own "MEMBER key" on the same file, only when given a model: it loads one).
- **As built, 02.10's half (mt-node v9.3l, 17 Nov; tools\mt-link\patches\v93l-meter-security.py).** `--device-key`
  (06.4) is not in mt-node: it is the block layer's helper's round (mt-id.h's loader); mt-node's `--keys` file is read
  by its own `key_file_read`, in the same form as mt-id.h's: 64 hex characters (the first 64 of the file, as before),
  or "DNK1" 'D' | a DPAPI blob whose clear text is the key's 32 bytes (what `--protect-keys` writes) or its 64 hex. A
  blob that does not open: the node does not start ("its key file ... cannot be unprotected here"); on macOS a DNK1
  file: "protected for Windows (DNK1): it cannot be read here". The clear text and the file's bytes are wiped once
  read. `--protect-keys FILE` refuses when FILE.dpapi exists (a key is never written over), checks the written file
  reads back to the same public key before moving FILE to FILE.plain-YYYYMMDD-HHMMSS, and prints the public key; on
  macOS it says Windows only. crypt32.lib by `#pragma comment` (Windows only). The selftest's "SE" line: a key
  protected, its blob holding neither the 32 bytes nor the 64 hex (SEC-I3), given back, a changed blob refused (said
  "not here" where DPAPI refuses, a service account).
- **As built, a stream's plaintext (v9.3l):** `zero_alloc<T>` (allocate: malloc; deallocate: crypto_wipe of the whole
  block, then free; counted), `zstring` and `zvector`. In it: Stream::outq, Out::pkt, the send queue, the out-of-order
  map, LzEnc's and LzDec's rings, LzDec's wire, zbuf, and the temporaries on the data path (a frame as it is made, the
  pump's packet, send_data's compressed blocks, recv_data's split block). The session's send, seal and stamp take
  either string (templates): a sealed node never copies a stream's plaintext into a plain std::string; without keys
  (v6.5 on the wire, nothing secret) a packet is copied once to go out. `static_assert`s at building name each
  container's type (SEC-I2 cannot be undone by a later edit without the build saying so); the selftest's "SE" line
  checks, by the allocator's own count, that a grown string, a queue, a map and a ring gave their blocks back through
  it. Named limits kept: the receive buffer and the opened packet's stack buffer (overwritten by the next packet, not
  freed; the stack one is wiped after use as before), the control frames' copies (ctl_in: candidates, cards, not a
  stream's data), and the system's socket buffers.
- **Tests as written (NOT RUN):** SE1 test_bcast.py `--echo` (8b); SE2 tools\mt-link\test\test_keystore.py (K1 protect:
  the file holds no key in clear, the plain one moved; K2 a node up and sealed with the protected key; K3 a changed
  blob: the node does not start; K4 protect again refused, nothing written over); SE3 the whole list, the matrix and
  the ten timing runs, with test_v7's Speed part against v9.3k (the plan's prediction: under 5% fewer MB/s).

## 9e. The key at rest on Linux and macOS (open item E.9; the program's M1 step 3, program-spec 29 and 51; specified 26 Nov before its code, round 377)
- **Why.** The program writes a device's key file and an owner's key file in the system's protected form (its os.h
  `seal_key`); every program that holds a key reads it with tools\mt-block\mt-id.h's `load_key` (mt-node's
  `--device-key`, mt-block, mt-card, the program's keycheck and ownercheck). 9d gave Windows the form 'D'. On Linux and
  macOS `load_key` refused every DNK1 file, so the program had no protected form to write there.
- **The forms** (the file's first five bytes name the form; SEC-I3 holds for each):

  | form | system | the file | where the secret is |
  |---|---|---|---|
  | `"DNK1" 'D'` and a DPAPI blob | Windows | 9d | the blob, opened by the user's DPAPI key |
  | `"DNK1" 'S'`, 32 lower-case hex, a newline | Linux | 38 bytes | an item of the Secret Service (freedesktop.org's API: gnome-keyring, KWallet's provider, KeePassXC's) |
  | `"DNK1" 'K'`, 32 lower-case hex, a newline | macOS | 38 bytes | a generic password item of the user's login keychain |

  The 32 hex are the item's id: 16 bytes from the system's random source when the key is sealed, so two key files (a
  device key, an owner key) never name one item. The file names the item and holds nothing else: the system holds the
  one secret. Not taken: a blob in the file under a key the keyring holds (two secrets where one does, and nothing
  gained: either way the key is lost with the keyring's item).
  - **'S':** the item lives in the user's default collection; its schema "org.deepnile.Key1" (libsecret adds its
    `xdg:schema` attribute and matches it), one attribute `id` (the 32 hex), its label the writer's ("DeepNile device
    key", "DeepNile owner key": nothing about the person or the device), its secret the seed's 64 lower-case hex.
  - **'K':** service "org.deepnile.key", account the 32 hex, data the seed's 64 lower-case hex. The item's access list
    (the programs that may read it with no question to the owner) is its writer's to give: the program's engine,
    mt-node, mt-block and mt-card by their signature's designated requirement, so an update signed by the same
    company reads it and nothing else does. A program that is not on the list is refused (below); it never asks.
- **Reading (`load_key`, `seed_from_bytes`; mt-node's `key_file_read` hands every DNK1 form but 'D' to it):**
  - **Linux.** libsecret (`libsecret-1.so.0`, 0.19 or later: `secret_password_search_sync`) is loaded at run time on
    the first 'S' file: no program gains a library at its link, and a system without libsecret runs and is told why.
    The search asks for the secret without unlocking (`SECRET_SEARCH_LOAD_SECRETS`, never `SECRET_SEARCH_UNLOCK`): a
    child never shows the owner a dialog. A locked keyring is said; the owner's program is the one that unlocks it:
    `keyring_unlock(bytes, file)` (mt-id.h), once at its start before any child, is the same search with
    `SECRET_SEARCH_UNLOCK` (libsecret may show the system's own unlock dialog; the secret it loads is wiped at once).
    Off Linux it is a step of nothing.
  - **macOS.** `SecItemCopyMatching` with no interface (`kSecUseAuthenticationUIFail`). Built only with `DN_KEYCHAIN`
    defined and `-framework Security -framework CoreFoundation` (the program's Mac round, plan 10b's M2, builds and
    tests it): a build without it reads no 'K' file and says so, so the Mac's packages of mt-node and mt-block build
    as before.
    **The keychain's own interaction off (round 984; open item E.19 (c), program-spec 129.6).** The query's key does
    not reach the access list of a login keychain item (the legacy form `SecAccessCreate` makes): a reader the list
    does not name brought macOS's question to the screen (ID16K's step 3). The reader, `kc_find`, therefore turns the
    keychain's user interaction off for its one call: `SecKeychainGetUserInteractionAllowed` read first,
    `SecKeychainSetUserInteractionAllowed(false)`, the call, then the state it read set back, whatever the call
    answered. The query keeps `kSecUseAuthenticationUIFail` beside it (the items of the other form).
    - The state is the process's, so the reader's calls go one at a time (a lock of its own). Named: another
      thread's keychain call that falls inside that one call is refused by the keychain where it would have asked;
      the program's writer reads back on its own thread, after its item is added.
    - The interaction cannot be turned off (the call's status is not success): the item is NOT asked for, and the
      answer is "the Keychain said N (DNK1K)" with that status. The reader never asks.
    - What changes for a reader: nothing while its item's list names it. A reader the list no longer names (an
      unsigned new build, program-spec 74) and a keychain that is locked answer `errSecInteractionNotAllowed`, which
      is "this program may not read it (DNK1K)", where a question came before.
    - **SEC-I10:** on macOS no read of a 'K' item shows the owner a question or a dialog.
    - WRITTEN, never compiled: the lab's PC has no macOS compiler. Its trial is ID16K once more on the Mac, then
      the Mac's builds of the node, the block server and the engine. The two calls are the legacy keychain's and
      marked deprecated by Apple with the rest of it (the item's form is that keychain's own); the compiler's notice
      of it is silenced at those two lines alone.
  - **Messages** (the program does not start; exit 1 where mt-node's other key messages are exit 1):

    | case | message |
    |---|---|
    | 'S' or 'K' damaged (not 32 lower-case hex then a newline or nothing) | "its key file FILE is damaged (DNK1S: an item's id expected)" ('K' alike) |
    | 'S' and no libsecret here | "its key file FILE names a key in the system's keyring (DNK1S), and libsecret is not on this system" |
    | 'S' and a libsecret older than 0.19 | "... (DNK1S), and this system's libsecret is older than 0.19" |
    | 'S' and no keyring answers (no session bus, no provider) | "its key file FILE names a key in the system's keyring (DNK1S), which does not answer here (WHY)" |
    | 'S', the item absent | "its key file FILE names a key the keyring does not hold (DNK1S: removed, or another user's)" |
    | 'S', the keyring locked | "its key file FILE names a key in a locked keyring (DNK1S): the owner's program unlocks it, never this one" |
    | 'S', the secret not 64 hex | "its key file FILE names a keyring item that holds no key (DNK1S)" |
    | 'K' in a build without `DN_KEYCHAIN` | "its key file FILE is kept in the macOS Keychain (DNK1K): this build cannot read it" |
    | 'K', the item absent / not allowed / other | "... the Keychain does not hold it (DNK1K)" / "... this program may not read it (DNK1K)" / "... the Keychain said N (DNK1K)" |
    | 'D' off Windows | 9d's: "its key file FILE is protected for Windows (DNK1): it cannot be read here" |
    | 'S' off Linux, 'K' off macOS | "its key file FILE is protected for Linux (DNK1S): it cannot be read here" ('K': "for macOS") |

- **Writing (one writer, in mt-id.h, for every program):** `seal_seed_keyring(seed, label, bytes, &no_keyring)` on
  Linux: (1) libsecret loaded and a search answered, else `no_keyring` and nothing written; (2) a new id; (3)
  `secret_password_store_sync` into the default collection (it may ask the owner to unlock or make the keyring: the
  writer is the program at its first run or an owner's command, never a child); (4) read back by the reader's own
  path to the same seed, else the item cleared and false; (5) the file's bytes given. The clear text is wiped on every
  path. macOS: the writer is the program's (os_mac, M2), since the access list names its own signature.
- **No keyring (a Linux device with no desktop session; the program's question):** not refused. The key stays in
  today's plain form, 64 hex in a file of mode 0600 in the owner's own folder, which is what OpenSSH, WireGuard and
  Syncthing keep on such systems; the writer learns it from `no_keyring` and the program says it in the device's
  details (decision 96: a weaker protection is labelled, never a stop; a headless Linux box is a main kind of sharer).
- **A keyring that never answers (open item E.9 (e), round P93, 4 Dec; written before its code).** libsecret's calls
  have no time limit of their own: a session bus whose daemon hung, or a provider that took the name and never
  answers, keeps its caller waiting for ever. Before P93 that caller was a child's start (a reader), the engine's
  first start (the writer) and each start's `keyring_unlock`. Two kinds of call, two rules:
  - **A call that cannot show the owner a dialog** (the reader's search with `SECRET_SEARCH_LOAD_SECRETS` alone; the
    writer's first search and its read back; the clear of a refused item; `keyring_unlock`'s first search) runs on a
    thread of its own, and its caller waits at most 5 s. No answer by then is case 3 of the reader's table, its WHY
    "no answer in 5 s".
  - **A call that may show the system's own dialog** (the writer's store into the default collection: it may ask the
    owner to unlock or make the keyring; `keyring_unlock`'s unlocking search) is made only after a search without a
    dialog answered in its 5 s, so a bus or a provider that does not answer at all is found in 5 s. It runs on a thread
    of its own and is waited for as long as the owner takes at the dialog, while the service still answers: every 5 s
    the caller asks the service a search with no dialog (an id no key has), itself waited for at most 5 s. A service
    that answers that search is alive and its dialog is with the owner: the wait goes on. A search not answered in its
    5 s ends the wait: "no answer in 5 s while its dialog was open". Not taken: a fixed limit on the dialog (an owner
    away from the screen at the first start would lose the protected form for nothing).
  - **What each caller says.** The reader: case 3's words. The writer: its first search not answered gives
    `no_keyring` (the plain form, labelled, as above); the service gone quiet during the store gives "the keyring did
    not store the key (no answer in 5 s while its dialog was open)", no file written, `no_keyring` false.
    `keyring_unlock`: its first search not answered gives case 3's words; the item found open gives "" with no
    unlocking search (nothing to ask); found locked, then the service gone quiet during the unlocking search, gives case
    3's words with that WHY.
  - **A call that answers after its caller stopped waiting.** Its thread ends by itself and touches nothing of its
    caller's; a secret it then holds is wiped before it ends. A store that then succeeds clears its own item (by its
    id), so no item stays that no key file names (SEC-I5), as long as the caller's process still runs. A process that
    ended first (a short command: `mt-node --protect-keys`, the test's driver) cannot clear it: such an item holds a seed
    no key file names, only in the owner's own keyring, and only after its service hung and came back during one store.
    Named, not cleared.
  - **The 5 s is fixed in the code.** A test build may set it shorter at its compile (`MT_ID_KEYRING_WAIT_MS`), never at
    run time: no switch a release could be given (P-I14).
  - **SEC-I8:** a caller of mt-id.h's keyring code never waits more than 5 s on a Secret Service that does not
    answer: at most 5 s when no dialog can be shown, and while a dialog is open, at most 10 s after the service last
    answered.
  - **At most one call at a time** (the network session's condition, 4 Dec).
    - A process runs at most one call of the keyring's, besides the one liveness search of a call with a dialog. So it
      has at most two of the keyring's threads, whatever the number of calls.
    - A call that finds another still running waits for it at most 5 s. Then it answers case 3 with the WHY "an earlier
      call to it has no answer yet", and starts nothing.
    - While any call still runs after its caller stopped waiting, every new call answers the same at once. A process
      whose keyring hung for good therefore answers every later call at once, and the writer keeps the plain form.
    - A stuck thread's late step (a store's clear of its own item) counts as its call until it ends.
  - **SEC-I9:** in one process the keyring's threads never number more than two, and no call starts while a call its
    caller stopped waiting for still runs.
  - **Tests** (test_keyring.sh): KR11 the fake service owns the name and never answers (`FAKE_SECRET_HANG=1`): the
    read, the seal and the unlock each end within 8 s with case 3's words, the seal with `no_keyring` and no file;
    KR12 a session bus that accepts its connection and never answers (a socket of the test's own): the same; KR13 the
    store's dialog answered after 12 s (`FAKE_SECRET_PROMPT_S=12`: CreateItem returns a prompt, completed 12 s later,
    the service answering meanwhile): the seal waits for it and succeeds, and the fake's log shows the searches asked
    meanwhile; KR14 the dialog open, then the service quiet (`FAKE_SECRET_PROMPT_S=12` with `FAKE_SECRET_HANG_AFTER=3`):
    the seal ends within 15 s with "no answer in 5 s while its dialog was open", no file; KR15 the unlock of an open
    item asks no Unlock and makes no unlocking search (the fake's log); KR16 KR12's bus, fifty reads in one process
    (the driver's `many`): the first ends at 5 s with "no answer in 5 s", the forty-nine others each within 300 ms with
    "an earlier call to it has no answer yet", and the process's thread count after the last read equals its count
    after the second (SEC-I9). KR11 to KR14 and KR16 count after ten passes each.
  A plain key stays plain until the owner's program (or `mt-node --protect-keys`) seals it once a keyring answers.
  A form sealed by the machine's TPM for headless systems (as `systemd-creds` does): 9e.1 below (designed in round
  515, revised and built in round P101).
- **`mt-node --protect-keys FILE` on Linux** (as on Windows, 9d): FILE.keyring written in form 'S', read back to the
  same public key, FILE moved to FILE.plain-<date> (never deleted); FILE.keyring there already: refused, exit 2; no
  keyring answers: "no keyring answers on this system (WHY): FILE kept as it was", exit 1. On macOS it still says
  the Keychain is the program's.
- **Invariants.** SEC-I3 for 'S' and 'K' (the file holds neither the seed's bytes nor its hex). **SEC-I4:** reading a
  key never shows the owner a dialog and never unlocks a store; only the owner's program may ask (a writer, or
  `keyring_unlock` at its start). **SEC-I5:** a sealed key's file
  is given only after the item reads back to the same seed; one file names one item.
- **Tests** (tools\mt-block\test\test_keyring.sh on Ubuntu: the system's own libsecret against a small Secret Service
  of the test's own on a private session bus, tools\mt-block\test\fake_secret_service.py; nothing downloaded): KR1
  sealed and read back, the file 38 bytes and SEC-I3; KR2 a locked item refused with no Unlock and no prompt asked of
  the service (SEC-I4), then `keyring_unlock` asks one Unlock and the read that follows finds the key; KR3 the item removed; KR4 a session bus with no provider: the reader says it, the writer says
  `no_keyring` and stores nothing; KR5 no session bus at all; KR6 no libsecret (the test switch `DN_TEST_SECRET_LIB`
  names a library that is not there; no release sets it, P-I14); KR7 the service gives back another secret: the
  writer refuses and the item is cleared (SEC-I5); KR8 the other systems' forms and a damaged 'S' on Linux; KR9 the
  structures mt-id.h declares for libsecret equal its headers' (sizes and offsets, compiled against libsecret-1-dev);
  KR10 `mt-node --protect-keys` on Linux where mt-node builds there. The real service (round 400, decision 228:
  gnome-keyring installed in the lab's WSL), tools\mt-block\test\test_keyring_real.sh: gnome-keyring-daemon
  (--components=secrets) on a private session bus with a home, a data folder and a runtime folder of its own, its login
  collection made and unlocked by a throwaway password: KRR0 the daemon owns the name and its default collection is
  unlocked; KRR1 as KR1; KRR2 the collection locked by Secret.Service.Lock: the read refused "in a locked keyring" within
  10 s, no hang on a prompt (the fake's count of Unlock and Prompt calls cannot be read from a real service); KRR2b the
  owner's login (gnome-keyring's own UnlockWithMasterPassword with the password, as a login's PAM module gives it: a headless
  session has no prompter) and the read finds the key again; KRR3 the item deleted by Secret.Item.Delete;
  KRR10 mt-node --show-keys on the sealed file gives the plain form's key. Owed: the Mac's 'K' (plan 10b's M2).

### 9e.1 The form 'T': a key sealed by the machine's TPM (open item E.9 (d); designed in round 515, 28 Nov; revised 4 Dec before its code, round P101)
- **What it gives.** On a Linux device with a TPM 2.0 and no keyring (9e's main case: a headless sharer), a key file
  that is useless off this machine. Its seed is sealed under the TPM's storage key, which never leaves the chip. It
  does not protect against a program running as the owner on this machine (no form here does: 'D', 'S' and 'K' open
  for the owner's session too). It protects the file copied away, a disk read elsewhere, and a backup.
- **The bytes:** `"DNK1" 'T'`, then a u16 LE length and the TPM2B_PUBLIC, then a u16 LE length and the TPM2B_PRIVATE.
  These are the sealed object's two parts, as TPM2_Create returns them, each with its own big-endian size in front.
  The whole file is at most 1,024 bytes. Nothing else is in it: no seed byte, no hex of it (SEC-I3).
- **No library (revised from round 515).** Round 515 loaded tpm2-tss's ESAPI at run time. mt-id.h now writes the TPM
  2.0 commands itself, as TPM 2.0 Library Part 3 lays them out (big-endian), to the kernel's resource manager
  `/dev/tpmrm0`, and reads the answers. Five commands cover the form: CreatePrimary, Create, Load, Unseal and
  FlushContext, each with the password session. No program gains a dependency, not even at run time. ESAPI's
  structures would have had to be declared by hand, as libsecret's are, and that is a larger surface than the five
  commands themselves.
  - Every answer is read whole: its 10-byte header, then up to the size the header gives. An answer shorter than its
    header says, longer than 4,096 bytes, or whose inner lengths run past its end is refused as "not understood".
  - Never `/dev/tpm0` directly: the resource manager keeps one process's handles from another's, and flushes a
    process's handles when it closes the device.
- **The session.** Every command uses the password session TPM_RS_PW with an empty password. A TPM whose owner set an
  owner password refuses CreatePrimary; then 'T' is not chosen, because the writer's test fails.
  - Not done, and named: a salted session that would encrypt the seed between the program and the chip. Its threat
    is someone listening on the board's TPM bus, a physical attack on the machine, which is outside what 'T' answers
    (the file taken away).
- **The storage key.** TPM2_CreatePrimary under TPM_RH_OWNER, with this template each time:
  - type ECC, nameAlg SHA-256;
  - attributes fixedTPM, fixedParent, sensitiveDataOrigin, userWithAuth, noDA, restricted and decrypt (0x00030472);
  - an empty policy;
  - symmetric AES-128 in CFB mode, scheme NULL, curve NIST P-256, kdf NULL;
  - an empty unique (x and y of size 0).
  This is the shape of the TCG Provisioning Guidance's ECC storage root key. The same template gives the same key on
  one TPM, derived from the owner hierarchy's seed, so nothing persistent is made or needed.
- **The sealed object.** TPM2_Create under that key:
  - type KEYEDHASH, nameAlg SHA-256;
  - attributes fixedTPM, fixedParent, userWithAuth and noDA (0x00000452);
  - an empty policy, **with no PCR in it**;
  - scheme NULL, an empty auth value;
  - the seed's 32 bytes as its sensitive data.
  No PCR was decided under decision 246: a firmware, boot loader or kernel update changes PCRs, and a device that
  loses its key loses its identity, its record and its pay. The threat 'T' answers is the file taken away, and the
  chip alone stops that.
- **Reading** (`seed_from_bytes`, so `load_key` and every reader through it):
  1. The file's lengths are checked first, before the TPM is touched.
  2. The same storage key is made again, then TPM2_Load and TPM2_Unseal run.
  3. Unseal must give exactly 32 bytes; anything else is "sealed by another TPM".
  4. Both handles are flushed, and the seed is used and wiped. Every buffer that held a command or an answer with
     the seed is wiped.
- **Every handle a call makes is flushed before the call returns, on every path** (SEC-I7). The resource manager's own
  flush at close is a second line, not the first.
- **The device.** `/dev/tpmrm0` is opened read-write by the user's own account, and only when the system lets it (the
  `tss` group on most distributions). Granting that is a system setting, the owner's setup, never the program's: no
  administrator rights are ever asked. The kernel's TPM driver bounds every command by its own timeouts, and the
  program waits at most 60 s for an answer (none: "no answer in 60 s", an answer not understood).
- **Busy.** TPM_RC_RETRY (0x922), TPM_RC_YIELDED (0x908) and TPM_RC_TESTING (0x90A) send the same command again after
  250 ms, at most 3 more times (about 1 s), then the call says so.
- **The writer** (`seal_seed_tpm`, mt-id.h's one 'T' writer). It seals, then reads the file's bytes back by the
  reader's own path to the same seed before giving them (SEC-I5). It says why not otherwise, and sets `*no_tpm` when
  no TPM answers here (no device, or the device refused), so the caller falls back.
- **The writer's order on Linux** (the program's `seal_key`, program-spec 102): 'S' when a keyring answers; else 'T'
  when the TPM seals and reads back; else plain, labelled. A keyring that answered and refused stays a refusal (9e).
  A plain or 'T' key is sealed again as 'S' only by `mt-node --protect-keys`, which reads any form `load_key` reads.
  It is never sealed the other way.
- **Who reads 'T'.** Every program through `load_key`: the engine, mt-node, mt-block, mt-card, keycheck and
  ownercheck. Each opens the TPM at its own start; an ECC storage key takes tens to a few hundred milliseconds on a
  hardware TPM. The network's programs read 'T' from their first versions built with this mt-id.h, and **a
  release's key-reading children are such versions** (program-spec 102.4).
- **Failure cases and messages.** The program does not start, exit 1, as 9e's. Each message begins "its key file FILE":
  - no TPM device: "... is sealed by this machine's TPM (DNK1T), and this system shows no TPM (/dev/tpmrm0)";
  - the device refused: "... is sealed by this machine's TPM (DNK1T), and this account cannot open it (/dev/tpmrm0):
    its owner's setup gives that access";
  - the device not opened for another reason: "... is sealed by this machine's TPM (DNK1T), and its device could not
    be opened (/dev/tpmrm0: WHY)";
  - the storage key refused (TPM2_CreatePrimary): "... is sealed by this machine's TPM (DNK1T), which refused to make
    its storage key (TPM code 0xNNN)";
  - TPM2_Load or TPM2_Unseal refused (another machine's file, or a TPM cleared): "... was sealed by another TPM, or
    this TPM was cleared: the key cannot be opened here (TPM code 0xNNN)";
  - the file damaged (shorter than its lengths, a length past its end, over 1,024 bytes, or bytes left over): "... is
    damaged (DNK1T)";
  - still busy after the retries: "... is sealed by this machine's TPM (DNK1T), which stayed busy (TPM code 0xNNN)";
  - an answer not understood, or a command not sent whole: "... is sealed by this machine's TPM (DNK1T), whose answer
    was not understood (WHY)";
  - off Linux: "... is sealed by a Linux machine's TPM (DNK1T): it cannot be read here".
- **SEC-I6:** a 'T' file opens only on the TPM that sealed it, and holds neither the seed's bytes nor its hex (SEC-I3).
- **SEC-I7:** no program ever creates a persistent TPM object, changes a hierarchy's auth, or needs administrator
  rights for 'T'. Every transient handle a call makes is flushed before it returns.
- **Tests.** tools\engine\test\test_tpm_linux.sh runs in WSL's Ubuntu as dn, against swtpm's TPM 2.0. WSL's kernel has
  no vTPM proxy, so swtpm serves its raw command channel on a Unix socket, and the test switch `DN_TEST_TPM_SOCKET`
  names that socket in place of `/dev/tpmrm0`. A socket has no resource manager, so TP7 sees any handle a call left.
  No release sets the switch (P-I14). swtpm and tpm2-tools are downloaded into the lab's WSL, under the standing yes
  of 3 Dec.
  - TP1: sealed and read back. The public key equals the seed's; the file's form and lengths are right; SEC-I3 holds
    on its bytes.
  - TP2: the file opened on another swtpm state is refused with its message (SEC-I6).
  - TP3: no TPM (the switch names a path that is not there). The reader gives its message; the writer sets `no_tpm`,
    and no file is made.
  - TP4: the device refused (a socket of mode 000). The same as TP3, with the refusal's message.
  - TP5: damaged files (cut after 'T', a length past the end, over 1,024 bytes, bytes left over). Each gives
    "damaged", and the TPM is never asked.
  - TP6: the writer's order through oscheck's `seal`. With no keyring and a TPM: 'T'. With neither: plain, labelled.
    With a keyring (the fake Secret Service of 9e's tests): 'S'.
  - TP7: after every case, swtpm holds no persistent and no transient handle (tpm2-tools' `tpm2_getcap
    handles-persistent` and `handles-transient`, by its swtpm TCTI) (SEC-I7).
  - TP8: busy. A proxy of the test's own answers TPM_RC_RETRY to the first two commands: the seal succeeds. Answering
    it always: refused "stayed busy" within 2 s.
  - TP9: an answer not understood. The proxy's answer gives a size past its bytes, or an inner length past its end:
    refused, no crash, no handle left.
  - TP10: mt-node built in a temporary folder from HEAD's sources: `--device-key FILE --show-keys` on a 'T' file gives
    TP1's public key.
  - TP11 (Windows): keycheck on a 'T' file says "cannot be read here".

## 9f. The sealed link's cipher, weighed (round 536, 28 Nov 2026; open item G.3's "a faster AEAD"; decision 246, the lane's)
*What was measured (round 194): the sealed link moves 39 MB/s where the unsealed one moved 69 MB/s, twice the CPU at full speed,
on one core of this PC between two nodes on the loopback (each packet sealed by one and opened by the other).* Decided:
1. **Kept: ChaCha20-Poly1305 (IETF) from Monocypher** (decision 83), one primitive on every system. 39 MB/s is 312 Mbit/s,
   three times a 100-Mbit home line and ten times a member's typical uplink: no member's link between two homes is bound by
   the cipher. Where it binds is one owner's devices on one home network at a gigabit, a case the release does not serve
   through the link today (a member reached on its LAN is still one member's line), named.
2. **What a faster one would be, and why none now:** AES-256-GCM on AES-NI and PCLMULQDQ (x86-64) and the ARMv8 crypto
   extensions (Apple's M chips) runs several times faster, but only through a vetted implementation: Windows' CNG and
   macOS's CommonCrypto have one, Linux's base system has none (libsodium or OpenSSL would be a new dependency, a download,
   and a second primitive beside Monocypher's on the same wire, with a negotiation and a downgrade to defend); a SIMD
   ChaCha20 written here would be a primitive of our own (link-security-spec's rule: none). So the cipher changes only
   with a library chosen for every system at once, named before it is used, and a wire version (the hello's flag) that
   both ends prove.
3. **Measured first, if it is ever raised again:** where the 30 MB/s went (the cipher's bytes, or the per-packet work around
   it: the nonce, the context's set-up and wipe, the copies), by a bench of seal and open on 1,200-byte packets beside the
   link's own count; a per-packet cost the cipher does not explain is mended before any cipher is changed.

## 9g. The sealed-only node (round 993, 10 Dec 2026; mt-node v9.8zj; open item G.3's last part; plan 12 step 5; written before its code; OFF by default)

### ملخص بالعربي
اختيار جديد `--sealed-only` مقفول افتراضيًا. لما يتفتح: العقدة ما تقومش من غير مفتاح (ولا بالسر المشترك ولا مكشوفة)،
وبترمي أي بطاقة أو تعريف من نظام v6.4 القديم (F_CARDS و F_INTRO) ييجي من شريك مختوم، وبتعد رسائل MTR1 اللي بترميها
أصلًا. من غيره العقدة بتبعت وبتكتب بالظبط زي v9.8zi. شيل كود الوضع المكشوف والسر المشترك من المصدر مستني إن 17 اختبار
في قائمة المحاكاة يتنقلوا للمفاتيح.

### 9g.1 What G.3 still held, and why an option
*Read from mt-node v9.8zi's code, 10 Dec.* The sealed form G.3 named as "the next step" is built for relays (v8.1, v8.3:
link-path-spec 8c), for members that relay (v9.2: 8d) and for a stranger's introduction by a member's relay (v9.3k: 19a). A
partner-to-partner introduction (v6.4) stays off with keys by decision (02.10, 17 Nov: it would hand a device's partners'
addresses to each other). What was still open:
- **(a) A clear start by arguments.** A node with neither --keys nor --device-key starts in v2's clear form (no secret) or in the
  shared secret's (--secret-file; --seek; a keyless --relay-serve or --intro-serve: v5's relay, v6.3's introducer). S6 ("a node
  with keys never speaks plaintext") holds per configuration only: a program whose profile lost its key argument would start a
  node that speaks in the clear, with no word of it.
- **(b) The receiving half of v6.4's introductions runs with keys.** With keys this node never SENDS an F_CARDS frame (`!v7`),
  but an F_CARDS frame that comes over a sealed session is still registered (the v5/v6.4 table relay_regs; the status line then
  says "introducing its partners: names=N"); two such cards that name each other (from two partners, or both from one) make
  this node send F_INTRO frames over its sealed sessions with the address it sees the cards' sender at (v6.4's work, which
  02.10 keeps off with keys); an F_INTRO frame whose card names one of this node's sessions (the partner's key id and this
  node's: both public) is checked against the keyed node's random local string (v7's "secret", never sent), always fails,
  and moves `bad_hellos`. No honest keyed node sends either frame; a modified partner can, and then a security counter moves
  by an authenticated partner's frame and this node does v6.4's work it should not.
- **(c) An "MTR1" datagram to a keyed node** is dropped (v7.0) but not counted: nothing tells that the old protocol is knocking.
- **(d) The code itself.** Plan 02 says the shared-secret mode and v5's relay are "removed before the code is public" (plan 08).
  The code is public since 7 Dec and still holds them: 17 scripts of the emulation list start nodes with --secret-file (the v5/v6
  transport tests underneath the sealed link). Removing the code before those scripts move to keys would break the owed list.
  So the removal is in two steps: this option now (what the release turns on), the code's removal after the trials (9g.6).

Changing (b) or (c) for every keyed node would change v9.8zi's behaviour, which this round may not do; so all of it is behind one
option. It changes no answer a person reads: it is a start rule and two drops.

### 9g.2 The option and its states
- `--sealed-only` (an argument, no environment name; no value). **OFF** (the default): none of 9g.3-9g.5 runs; every byte the node
  sends, writes and prints is v9.8zi's. **ON**: the three rules below for the whole run. There is no third state and no way to
  turn it off while the node runs (no control line).

### 9g.3 The start rule (before START is printed, before any socket or file is made)
- Refused, exit 2, with one line on stderr, when the option is on and:
  - neither --keys nor --device-key is given: `--sealed-only: this node has no key (give --device-key FILE or --keys FILE); a
    node with --sealed-only never starts in the clear nor on a shared secret (link-security-spec 9g)`;
  - --intro-serve is given: `--sealed-only: --intro-serve is v6.3's introducer, the shared secret's form; with keys a relay is
    --relay-serve (link-security-spec 9g)`.
- --secret-file with a key, and --pair, --seek, --open, --card, --dgram and --dir without one, are refused by the older rules
  first or after, with their own lines; the option adds no other refusal. A key file that cannot be read stays exit 1 (9d).
- Accepted: one line on stdout after the option's checks: `SEALED-ONLY: this node speaks only sealed (MTL3, MTR3); v6.4's cards
  and introductions and v5's MTR1 are dropped and counted (link-security-spec 9g)`.

### 9g.4 What is dropped (no new message; the bytes named are the old ones)
- **A datagram whose first four bytes are "MTR1"** (4D 54 52 31; then its type: R, S, F, D, I, r) on any socket: dropped where
  v7.0 drops it (the receive loop's first look at "MTR1"), now counted `so_mtr1`. Nothing is answered (as before).
- **A stream-0 frame of kind 8 (F_CARDS: n cards of 60 bytes, each my id 16 | partner id 16 | first door IPv4 4, port 2 |
  second door 4, 2 | 16 bytes of HMAC-SHA-256 over "MTR1 intro|" and the 44 before) or kind 9 (F_INTRO: one card of 60 |
  where the introducer saw its owner, IPv4 4, port 2)** that came inside an opened MTL3 packet: dropped in the main loop's
  intake of the session's control frames, before card_register or intro_take, counted `so_frames`. relay_regs, intros_sent
  and bad_hellos are not touched.
- Every other frame kind of that intake (F_CANDS 11, F_CANDS6, F_NAT, F_DOOR, F_FD, F_MINVER, F_BS, F_CARD, F_CARDANS, the
  beacon's three) is taken as before.

### 9g.5 What it says
- The status line's v7 part (after `own_echo=`) ends ` sealed_only=on so_mtr1=N so_frames=N` with the option on; nothing is added
  with it off (the line is v9.8zi's).

### 9g.6 Failure cases
1. Started with the option and no key: exit 2 before anything is made (9g.3); the program's profile is wrong and says so.
2. Started with the option and --intro-serve: exit 2 (9g.3).
3. A keyed partner of an older version (v6.4's sender is `!v7` only: none sends F_CARDS with keys) or a modified one sends
   F_CARDS or F_INTRO: dropped and counted; the session goes on; no table grows; no frame leaves this node because of it.
4. A flood of F_CARDS from one partner: each frame costs its opening (already paid by the session) and one compare; the counter
   is 64-bit; no memory grows.
5. MTR1 datagrams from anywhere (an old v5 node, a scan): dropped and counted, no answer, no table, no security counter.
6. A v6.5 clear hello to the node: refused as before (S6; `plain_refused`), the option changes nothing there.
7. The option given to a build that knows it not (v9.8zi and older): that node refuses the unknown argument at its start (the
   program's profile must not name it before its binary has it: the release profile's closed list, release-profile-spec 4).
8. The option on with --relay-serve and a key: a keyed relay (v8.1, MTR3) as before; v5's relay (MTR1) never runs (rule 9g.4).

### 9g.7 Invariants
- **SO-I1:** with the option off, no byte the node sends, writes or prints differs from v9.8zi's but the version (the three
  paths each start at a test of the option).
- **SO-I2:** with the option on, the node never runs without v7: it starts only with a key, and v7 is set before the first
  packet and never cleared (only the selftest's pure parts set it and give it back).
- **SO-I3:** with the option on, relay_regs (v5's and v6.4's table) stays empty and intros_sent stays 0 for the whole run, a
  keyed relay's too (with keys the MTR1 branch that fills it for a relay is never reached): no v6.4 introduction is
  received, made or passed (02.10's decision, both halves).
- **SO-I4:** with the option on, neither an MTR1 datagram nor an F_CARDS or F_INTRO frame moves hs_bad, bad_hellos, mac1_bad or
  plain_refused: only so_mtr1 and so_frames.
- **SO-I5:** a dropped frame is dropped after its packet's seal opened (it is the partner's own) and before any table is touched.

### 9g.8 Tests
- **The selftest (pure, no socket): M993.** The option off by default and its one name; the start rule's table (no key: refused;
  --device-key or --keys: accepted; --intro-serve with a key: refused; the option off: nothing refused, whatever else is
  given); the frame rule (8 and 9 dropped with the option on; every other kind of the intake's list kept; nothing dropped with
  it off); the datagram rule ("MTR1" and nothing else: "MTR3", "MTL3", a DHT message, STUN, three bytes "MTR" kept; nothing
  with it off); the status words empty with it off and the three counters' form with it on.
- **Owed (emulation; tools\mt-link\test\test_sealed_only.py, NEW, written in the round's notes, run with the trials):**
  SO1 a start with the option and no key: exit 2, the line, no socket bound (the port free right after); SO2 with
  --intro-serve and a key: exit 2; SO3 two keyed nodes with the option up and carrying a stream as without it (the session
  line's v7 part ends sealed_only=on so_mtr1=0 so_frames=0); SO4 a third, modified node (MTL_TEST_SO_SEND_CARDS: it sends
  F_CARDS and F_INTRO over its sealed session; a test switch, gated) to an option-on node: so_frames counts them, the status line
  has no "introducing its partners", bad_hellos 0, the stream intact; the same against an option-off node shows today's
  behaviour (the status line's "introducing its partners: names=2 introductions=N" and, where the receiver's session is a
  seek session, the DHT line's bad_hellos moved: the fault named in 9g.1 (b)); SO5 MTR1 datagrams sent by the test to an option-on node:
  so_mtr1 counts them, no reply; SO6 SO-I1: the emulation list's keyed tests once with the option on, and the whole list once
  with it off (the list's run on the final binary, decision 216).
- **9g.6's removal, after the trials:** the 17 scripts move from --secret-file to keys (each a keyed form of its own test, its
  checks unchanged); then the code of the clear and shared-secret modes (v2's clear form, the HMAC'd hellos, v5's relay, v6.3's
  introducer, v6.4's introductions, the "MTR1" branch) leaves mt-node.cpp for tools\mt-link\old (moved, never deleted) and
  `--sealed-only` becomes the only behaviour; the option stays accepted as a word that changes nothing.
