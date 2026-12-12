# The link's paths: tested, not guessed (mt-node v8; draft 1, 14 Nov 2026; decision 87)

## ملخص بالعربي
- **ليه:** الوصلة النهارده ماشية بقواعد إحنا كاتبينها عن سلوك الراوتر: "الطريق التاني"، و"الفتّاحات" اللي المفروض تموت في السكة. كل راوتر بيتصرف بشكل مختلف بيكسرها:
  - جولة 133: الراوتر اللي أول باكت فيه بيقرر.
  - جولة 197ب: الرد ضاع.
  - النهارده: بعد ما الماك اتعمله ريستارت فضلت الوصلة في اتجاه واحد لحد ما أنا اتدخلت.
  - وجهازك والماك عمرهم ما سمعوا بعض جوه البيت.
- **الحل:**
  1. كل جهاز يجمع كل عناوينه: جوه البيت، والعنوان العام لكل بوابة، والعناوين اللي الطرف التاني شافه جاي منها.
  2. ويبعتها للطرف التاني جوه الرسائل المقفولة.
  3. والاتنين يجرّبوا كل الطرق برسائل اختبار صغيرة مقفولة، كل اتجاه لوحده.
  4. الطريق اللي يثبت إنه شغال هو اللي يتاخد، والأقرب الأول: جوه البيت، وبعدين المباشر، وبعدين الوسيط.
  5. لو الطريق وقف، يتحوّل للاحتياطي على طول. ولو الجهاز مبقاش مسموع، يجدد بواباته لوحده ويجرّب تاني.
  6. الوسيط آخر حل بس (قرار 87)، والوصلة بتسيبه أول ما تلاقي طريق مباشر.
- **الاختبار:** كل أنواع الراوترات اللي في المعيار (RFC 4787)، وكل اتنين منهم مع بعض، وكل اتنين ورا نفس الراوتر. وكل حالة بتتجرب: وهي جديدة، ولما جهاز فيهم يعمل ريستارت، ولما طريق يقع وسط نقل.

## 1. Why
- **The rules that broke, one router at a time:**
  - v6's split path (send from the first socket to the partner's second door, take on our own second door) and its openers (TTL 2, meant to die at the next router);
  - round 133's router ("the first packet of a pair decides");
  - round 197b (message 2 lost: v7.1 patched it);
  - open item B.20 (14 Nov 22:45): after the Mac's side restarted, this PC was heard by nobody for 8 minutes, on v7.0 and v6.4 alike, until its own restart. On a hairpin path (both devices behind the same router) an opener of TTL 2 may well arrive instead of dying;
  - the PC and the Mac never received each other's LAN broadcast, so they meet through the router from outside.
- **What mature systems do** (ICE, RFC 8445; Tailscale; libp2p):
  - gather every candidate address;
  - exchange them over an authenticated channel;
  - check pairs;
  - keep what works;
  - fall back to a relay;
  - restart the checks when paths die.
- **This spec:** the same, with each direction checked on its own, because some home routers let a path work one way only (round 133). The split path becomes one pair among the others, not a rule.

## 2. Terms
- **Socket:** one of this node's UDP sockets: the first, and the second door (and their IPv6 twins later). Each has an id (0, 1).
- **Candidate:** an address where this node may be reached, with its kind and the socket it belongs to:
  - **host:** a local interface's address and the socket's port. Not loopback, not link-local (169.254/16, fe80::/10);
  - **mapped:** the socket's public address, as STUN saw it;
  - **seen:** an address a sealed packet from the partner came from (peer-reflexive);
  - **relay:** a relay's address and an allocation id (section 8).
- **Path:** one direction. A local socket, a remote address, and the direction (we send on it).
- **Valid:** a path is valid once a check sent on it was answered (by any return path) within the last 30 s.
- **Proven both ways** (v9.6e, section 16's B5; round 364): a valid path that, since it last became valid, had an echo come
  back on its own pair (to the socket it leaves from, from the address it goes to), sent by the partner from the socket its
  own path toward us leaves from (its second door answers a check from outside, but its path to that address leaves from
  its first socket: another pair). The partner's packet then crossed both routers on that pair, so the partner's own
  path there is open too and its next check on it passes. A path valid one way only (every echo came another way: the
  relay, the partner's nominated path) carries our direction (section 5) and says nothing of the partner's.

## 3. Messages (all sealed: v7's transport frames; nothing about paths is taken from anything in the clear, S2)
- **CANDS:** up to 8 candidates, each `kind (1) | socket id (1) | IPv4 (4) | port (2)`, plus a generation number.
  - It is sent in the handshake payloads (replacing v7.1's single second door).
  - It is sent again whenever a candidate changes: a new STUN mapping, a new interface, a renewal.
- **CHECK:** `id (4) | the sender's socket id (1) | the address it was sent to (6)`. Sent on one path.
- **ECHO:** `id (4) | the address the check came from (6) | the socket it arrived on (1)`.
  - It is sent on every path the answerer believes valid toward the checker, and on the reverse of the pair the check arrived on (the symmetric reply).
  - An ECHO validates the checked path for the checker. It also teaches the checker its own "seen" address.
- **Before a session exists:** Noise's first message is itself the first check. It goes from each socket to each remote candidate known from the DHT, the LAN, the partner cache and the relay (at most 20 addresses x 2 sockets, every 1 s for 10 s, then 2, 4 ... 30 s). Message 2 goes back on every path known from message 1's payload (v7.1's rule, generalized).

## 4. Checking
- **Pairs:** every local socket x every remote candidate, sorted by priority:
  1. host on the same private subnet;
  2. host on another private network;
  3. mapped (public);
  4. seen;
  5. relay.
- **Pacing:** one CHECK every 20 ms per session at most (ICE's Ta). Each pair is tried at 0, 0.5, 1, 2 and 4 s, then every 15 s while it is not valid.
  - Triggered checks go out at once: on a new CANDS, and on a sealed packet from an address not yet a candidate (that address becomes a "seen" candidate).
- **Keeping valid:** the nominated path (section 5) is kept valid by the transport itself: v6.5's echoed KEEPs are its checks. The standby is checked every 15 s. The others, every 60 s while the session is up (so a better path that appears, a LAN after a Wi-Fi change, is found).
  - *And our address on it (v9.6o, section 22c, LV-I5):* a first-socket path to a public partner address, the nominated one
    too, is also checked once its last echo is 90 s old, and every 15 s while that check goes unanswered. An echoed KEEP
    keeps the path valid but says nothing of our public address; the partner's echo is its voice there (section 22).

- **The second door sends real packets only inside the home** (the matrix, 15 Nov 00:30). Toward the outside it receives, and opens itself with openers that die on the way, as v6 did.
  - *Why:* a check is not only a test. On a router with round 133's quirk, a real packet from our second door that reaches the partner's router before the partner sent on that pair spoils the very pair the partner sends to us on.
  - So the paths from the second door go to home addresses only (no router between). Every outside path starts from the first socket.
- **The packet's size (P10; plan 02's 02.11, written 17 Nov):** the transport never sends a frame over MAX_FRAME (1,172
  bytes: mt-node.cpp's `MAX_FRAME = 1172`); sealed, a packet is 1,226 bytes (link-security-spec 8b), so 1,254 on an
  IPv4 wire and 1,274 on an IPv6 one: inside IPv6's minimum link MTU (RFC 8200: 1,280), the line QUIC also keeps (RFC
  9000 14: 1,200 bytes and up, no discovery needed below the minimum). So no path-MTU discovery is needed for the data.
  Two exceptions, named: the relay's forwarding form "MTR3F" adds 37 bytes (1,263 of payload, 1,291 on an IPv4 wire:
  over 1,280; a path that small fragments it), and nothing sets IPv4's don't-fragment bit, so a smaller path fragments
  instead of failing (NATs often drop fragments). The rule: a path whose checks pass but whose full packets never
  arrive is a dead path (the transport's loss rules already drop to the standby, P-I4); a measured case is the trigger
  for RFC 8899's packetization-layer discovery. No test (no such path in the lab; the emulation carries every size).

## 5. Choosing (each direction on its own)
- **Nominated:** the best valid send path by priority, then by measured RTT. Data and KEEPs go on it.
- **Standby:** the second best valid path, kept warm.
- **Switching up:** a better valid path replaces the nominated one only when it has been valid for 2 s and its RTT is not 20% worse. No flapping: at most one switch up per 10 s.

## 6. Repair
- **The nominated path stops** (v6.5's progress: no newer echo for 3 s, QUIET): every path proves itself again at once, and the first to answer carries the data (an ICE restart for this direction).
  - *Not the standby blindly (the matrix, 15 Nov):* a path kept "valid" by an old echo may lead to a partner that started again elsewhere. The PC kept sending to the dead process for 30 s. A fresh check costs one round trip.
- **No opener toward our own public address** (v8.0i). On a hairpin, v6's openers (TTL 2) arrive instead of dying, and on a router with round 133's quirk an opener that arrives first spoils the pair for good (open item B.20). Between two homes the openers stay: there they die on the way, as meant.
- **A renewal only when nothing of ours progresses for 6 s** (round 204): on the real router no check was ever answered while v6's way worked, and a renewal every 30 s cut the link each time.
- **An echo also goes by v6's way** while no path is nominated (round 204): on a quirk router the reverse of the check's pair is eaten.
- **One-way, this side unheard** (B.20): the partner is heard (sealed packets arrive) but no send path is valid for 6 s. Then **renew**:
  1. this node closes its sockets and binds new ones on new ports, so the router makes fresh mappings;
  2. it asks STUN again;
  3. it sends CANDS (the new generation) on every path it can, the relay included;
  4. it checks again.
  - At most once per 30 s. Logged with its cause. The session, its streams and its keys survive: only the sockets change.
- **Nothing either way for 10 s:** back to finding the partner (the DHT, the LAN, the cache, the relay), with v7's handshake retries. The streams wait, within v6.5's DOWN (60 s).

- **A partner that started again** (found by the matrix's baseline, round 202): it has no keys any more, so the sealed hellos of the side that did not restart reach nothing. Behind address-dependent routers, the restarted side's own first messages go to an address valid only toward the DHT.
  - So a session quiet for 2 s also sends its hellos as new first messages (WireGuard's rule).
  - If the partner did start again, it answers. If it did not, the handshake is a rekey.

## 7. The home network
- **Host candidates make the LAN work by unicast.** Each side learns the other's private addresses from CANDS, and checks them first.
- **The broadcast stays only as one more way to find a partner** before any session. It is never needed for the LAN path.
- **A limit found by the matrix (round 202):** two devices of one home, behind a router without hairpinning, whose
  broadcast is lost, never meet without a relay. The host candidates travel in the handshake, and the handshake needs a
  first contact: the only address of the partner known before it is its public one, which such a router does not loop
  back.

### 7a. The home addresses before the handshake (v8.6; the founder, 15 Nov: "it is the link's work, the base of the network"; round 246)
- **The record:** each side keeps, on the DHT, a BEP 44 mutable item that only its partner can read and only the two
  of them can write:
  - *the pair's secret:* X25519(our key, the partner's key): the same on both sides, known to nobody else;
  - *the signing key:* Ed25519 (RFC 8032), its seed HMAC-SHA256(pair secret, "MTL3 home sign|" UTC day). Both sides
    can sign: the item cannot be made by anyone else;
  - *the salt:* "MTL3h" and the first 8 bytes of the writer's device id: each side writes its own item;
  - *the target:* SHA-1(public key | salt) (BEP 44); it changes every day with the key (S8: nobody can follow a pair);
  - *seq:* the writer's clock in seconds (it grows across restarts);
  - *the value (bencoded string):* "MTL3H" | seq (8) | ChaCha20-Poly1305 of the writer's host candidates (section 2's
    CANDS body: host kinds only), keyed by HMAC-SHA256(pair secret, "MTL3 home seal|" day), the nonce from seq. The
    DHT's nodes see a sealed blob, never an address of ours.
- **Writing:** at the start, and again every 10 minutes while the session is not up (a BEP 44 "put" after a "get"
  traversal, to the 8 closest nodes that gave a token), and when our host candidates change.
- **Reading:** while the session is not up, a "get" of the partner's item with each lookup of its DHT names. An item
  whose signature fails, whose seq is older than one taken, or whose seal does not open is dropped and counted. The
  host candidates in it get the session's first messages as one more knock, beside the DHT's addresses (P-I6: a home
  path by unicast). They never take a place among the DHT's candidates, and nothing of v6's way (its address, its
  timers) changes for them: if the home path works, the answer comes back by it and the session is made as any.
  *(Round 246 found both: put first among the candidates, two dead home addresses in a home with no inside path took
  the fast places and reset the punch, and the restart never came back.)*
- **Not under the in-node router model of the tests (MTL_ROUTER):** its "two homes" share this machine's LAN, so a
  home address would join what the model keeps apart (round 246; as section 8a's rule).
- **Only with keys, and only when the partner's key is known** (no record for an inviter still pairing).
- **New pieces of code, each with its standard's vectors in the selftest:** SHA-1 and SHA-512 (FIPS 180-4), Ed25519
  sign and verify (RFC 8032; on Monocypher 4's own EdDSA functions: crypto_eddsa_scalarbase, _reduce, _mul_add,
  _check_equation).
- **Failure cases:**
  | case | what happens |
  |---|---|
  | the DHT's nodes do not support BEP 44 (many real ones do not) | no token or no item: nothing is taken; as v8.5. Measured on the real DHT before it is counted on (round 248: HOME's puts taken by 8 nodes, the partner's item got; round 388, directory-spec 10.12: the friends' 736-byte record taken by 127 puts of 128, median 7 of the 8 nearest holding it, found at once by the other device; of the nodes mt-node asks, BEP 42's, nearly all take BEP 44's get) |
  | a forged item (someone without the pair's secret) | its signature fails: dropped (home_bad) |
  | an old item replayed | its seq is not newer than the last taken: dropped |
  | the partner's host addresses changed since it wrote | its first messages to the old ones are lost; it writes again on change |
  | the two clocks on different UTC days around midnight | the reader tries today's key and yesterday's |
  | a node on another network in the same private range (two homes both 192.168.1.x) | the first messages to that address reach a stranger, who drops them (sealed, not its key); nothing is learned from it |
- **Invariants:** H-I1: no address of ours goes to the DHT in the clear. H-I2: an item is taken only with a good
  signature under the pair's key, a newer seq and an opened seal. H-I3: without keys, or without the partner's key,
  nothing is written or read.
- **Test:** the matrix's same:port-restricted-nh (no hairpin, the broadcast lost, the LAN's unicast working) without a
  relay: on v8.5b it never meets (the baseline, run first); on v8.6 up through the home path, both restarts back,
  transfers intact. Then the whole matrix and list.

## 8. The relay (decision 87: the last resort, automatic, for every member)
*Written again on 15 Nov 07:30, after the founder's words: "we build the network itself, not something of ours". A member never has to change anything on his own device or router. Where no direct path can exist, the network itself carries the pair through a third member, by itself.*
- **What it covers, by the matrix (round 203b):** the 11 pairs of a hard router (adm, symmetric) facing a port filter; two devices behind one router that loops nothing back; and the founder's own home, where every pair works one way only (r133-hairpin-nolan).
- **Who relays:**
  - any member that is reachable from outside without its own sending first. It knows it is: checks and hellos it never asked for reach it (measured, never claimed);
  - such a member may offer relaying (the member-offer spec: a ceiling of bandwidth, like any other offer);
  - it announces itself on the DHT under the relays' daily name, with its public key. In phase 4 its card is signed by its own key in the directory.
- **When a pair uses it:**
  - no direct path valid in a direction 10 s after the handshake began, or 10 s after the link went quiet;
  - and for the handshake itself, when no first message got through in 10 s.
  - *The first message sooner (mt-node v9.8zl, round 1002; link-spec 19):* the hellos themselves go through every live
    relay the session may use from 0.25 s of its age (v5: 3 s), one each 0.25 s, while it is not two-way; and a QUIET
    registers its pair again at once (a moved node's relay forwarded nothing from its new address until then: 8c).
- **How (all sealed; the relay never sees the content):**
  1. each side makes a v7 session with the relay: Noise IK to the relay's public key from its announcement. The relay knows each side by its static key;
  2. each side asks the relay to join them, by the pair: `JOIN (the partner's public key)`. The relay pairs the two sessions whose keys name each other, and only them;
  3. each side tells the partner which relay it uses: under the pair's daily DHT name (an announce of the relay's address), so the other side finds the same relay;
  4. the relay forwards the pair's own sealed MTL3 packets between the two sessions as they are. Only the relay's outer seal is its own;
  5. a relay forwards nothing for a key that did not JOIN, keeps a bandwidth ceiling for each pair (its owner's offer), and drops a pair unused for 120 s.
- **To the partner, the relay is a path** like any other: kind 5, the lowest priority. Checks go on it, and the transport's KEEPs keep it valid.
- **Leaving it:** direct checks go on every 30 s. The first direct path valid in a direction takes that direction off the relay within 1 s (P-I7).
  - *The session's own address too (round 244):* v6's hellos go to the session's address, not the nominated path. That address now follows the nominated path whenever one of the two is a relay path: off the relay when a direct path is nominated, back on it when the relay is. Before, the hellos kept going through the relay after the data had left it (P-I7 broken for them, IPv4 and IPv6 alike).
- **Who sees what:** the relay sees the two public addresses and the volume, never the content (sealed end to end by the pair's own keys). This is the D2 trade the founder accepted for this case only.
- **The base:** v5's relay code (its virtual addresses, its forwarding), whose cards were proven by the shared secret. With keys they are proven by the relay's key.

## 8a. Who sends first (v8.4; written in full 15 Nov, after the relay's fix; round 243)
- **The problem (round 133's quirk, open item B.20, the matrix's same:r133-hairpin-nolan):** on such a router a pair
  works only in the direction of the side whose packet reached the router first. A pair spoiled this way stays dead
  while anyone keeps trying on it (the router remembers a try for 120 s). Between two homes, v6's openers (TTL 2) open
  our second door without reaching the partner's router: they die on the way. Behind one router (a hairpin) they
  arrive, so v8.0i sends none there, and then the second door never opens toward the partner at all.
  - *What it costs today:* in a home with no inside path and no relay, a restart never comes back in the emulation
    (round 240's baseline: mac-restart and pc-restart never). The restarted side's first messages reach every pair of
    its partner's first. Each of those pairs is then spoiled for the partner's direction. The only pair left
    unspoiled is (the partner's first socket, our new second door), and nothing opens that door.
- **The rule (the hairpin case: a partner address whose IP is our own mapped public IP):**
  1. *Open first:* the first time this node knows such an address of the partner's first socket (the DHT, a CANDS, a
     first message), its second door sends one opening packet to it: `"MTL3O"` (5 bytes; every node drops it, it
     carries nothing). On the partner's router this marks the pair "from outside" for 5 s, and the packet is filtered
     (the partner never sent there). On ours it opens the second door toward that address for the mapping's life.
  2. *Say nothing for 6 s:* for 6 s after the opening (one more than the router's 5), this node's candidates leave out
     its second door's mapped address (the handshake payloads and F_CANDS). The partner cannot send toward that door,
     because it does not know it exists: the router's mark expires untouched.
  3. *Then tell:* after the 6 s the candidates carry the second door again (a F_CANDS of a new generation if a session
     exists). The partner checks the pair (its first socket → our second door) and is the first to send on it, so the
     pair works in the partner's direction: the direction that was dead.
  4. *Keep it open:* once a sealed packet from that address arrives on our second door (proof that the partner sent
     first there), the second door may send to it freely (an "MTL3O" every 30 s keeps the mapping alive; the partner's
     router lets it in: that pair is the partner's own). Before that proof, never more than the one opening packet,
     and a new opening only after 130 s of quiet toward it (the router's 120 s, plus margin).
- **When:** at the node's start and after a renewal (new sockets), for every partner address seen behind our own public
  IP. Between homes nothing changes: the openers (TTL 2) do the same job and die on the way.
  - *Not under the in-node router model of the tests (MTL_ROUTER):* it puts every node on 127.0.0.1 and has no hairpin, so
    every partner would look like one behind our own router (round 245 found it: the same lesson as round 203). The
    natbox model (MTL_NATBOX) has real homes, and the rule runs there.
- **Messages:** "MTL3O" only. No new sealed frame, no third device: the order is kept by time alone. (The relay's
  signal "I have sent on our pair", named in the first draft, is not needed for this case; named for later, if a router
  needs more than 5 s.)
- **Failure cases:**
  | case | what happens |
  |---|---|
  | the partner learns our second door within 6 s anyway (an old CANDS of ours, from before a renewal) | that generation's door is the old one: the rule is per socket, and a new socket's address was never sent |
  | the opening packet is lost | the pair is still unspoiled (nothing reached the partner's router); only our door is not open yet: the next opening after 130 s, or a renewal, opens it |
  | our mapped IP unknown (STUN failed) | no hairpin is detected; as v8.3 |
  | a router that marks "from outside" for longer than 5 s | the pair is spoiled for that direction; after 6 s without a valid send path the v8 renewal makes new sockets, and the rule runs again on them (named: such a router needs the relay's signal) |
  | both nodes start at once in one home | each opens its own second door first; each side's direction then has its own pair |
  | a router that does loop TTL 2 back between homes | not this rule's case: the openers stay as v8.0i has them |
- **Invariants:**
  - W-I1: our second door's mapped address is never sent before 6 s after its opening toward each hairpin partner address;
    a first message made before an opening (it is kept for 2 s, sent to every address) is never sent again once a hold
    began: it is made anew without the second door (round 246b found it: a first message made for the partner's home
    addresses carried the door to its public address too, before the opening, and the pair was spoiled);
  - W-I2: before a sealed packet from a hairpin partner address arrives on our second door, the second door sends it at
    most one packet per 130 s;
  - W-I3: between homes, v8.3's behaviour is unchanged (the matrix's other cells pass as before).
- **Test:** the matrix's same:r133-hairpin-nolan **without** a relay: up, the mac side restarted, the pc side restarted,
  each within 30 s, transfers intact (it never came back in round 240's baseline). Then the whole matrix (with and
  without the relay) and the list: nothing else changes.
- **The relay's signal "I have sent on our pair" (INV-34; 02.11):** stays named. Its trigger: a real home or a matrix
  cell where a hairpin pair is spoiled although the 6 s hold ran (the log shows the hold and then the spoiled
  direction). Then its spec first: a sealed frame through the relay to the partner, so the 6 s hold ends on the
  partner's signal instead of the clock.

- **The opener's hops (round 977, lane L, 9 Dec 2026; open item B.5; mt-node v9.8z; BUILT BEHIND `--opener-ttl N`, 2 BY
  DEFAULT, NOT RUN).** An opener lives two hops (v6): it passes the device's own router, which notes the way out, and
  dies at the next router. A device behind two routers of its own (a second box behind the provider's) loses it at
  the second box, before the outer router ever saw it, so its second door never opens there. `--opener-ttl N` (2 to
  8) sets the hops for every opener this node sends: such a device takes 3. Nothing measures the hops (a trace to the
  first public router would be a new kind of traffic: not built, named): the owner, or the program on his word, gives
  the number. The default is 2 and nothing changes without the option. *Named, the other half of B.5, not mended:*
  between two homes whose routers are N hops apart or less an opener of N hops reaches the partner's router and may
  shut that direction (round 133's quirk); a larger N makes that more likely, which is why the range ends at 8 and
  the default stays the smallest that works behind one router. The tests' router models (natbox, the in-node
  model) are given the same number. *Failure cases:* a value outside 2 to 8, or no number: the node ends with 2 and
  the option's line. *Tests (written, not run):* the selftest's part (2 and 8 taken; 0, 1, 9 and a negative
  refused; 2 with no option). No process case: natbox has one router a home (a home of two boxes is its own piece of
  the emulator, named).

## 8b. Fewer relays (the founder, 23:20: "has the relay no solution at all?")
No method connects every pair directly; WebRTC and Zoom relay a share of calls too. The share is cut by three measures:
- **Hard routers' ports by a birthday search (as Tailscale does):** when one side maps a new port for every destination (APDM), both sides open many ports at once (256 each, paced) until one pair meets. Most hard routers allocate ports in a way this finds within seconds. It is tried after the ordinary checks fail, before the relay.
- **IPv6:** no address translation, so paths open easily. Host and mapped candidates over IPv6 are gathered and checked as IPv4's are. Any two devices with IPv6 meet directly.
- **The network chooses around it:** a chain's members are interchangeable. A head that cannot reach a member directly takes another member holding the same block (the directory's top-K cards carry how each was reached). The relay is needed only:
  - to reach one device in particular (one's own device, a friend's);
  - or for a user's head that reaches no member directly at all.
- **UPnP, NAT-PMP and PCP (asking the router to open a port), opt-in only (decision 89, the founder 23:30):**
  - offered to the owner, never done by itself: "open a port automatically" asks the router, if it allows it, with the owner's yes;
  - beside it, written steps to forward a port by hand on the router's own page;
  - an opened port is a mapped candidate like any other (section 2);
  - the founder's rule of no UPnP still holds for the lab's own router.
- **The user knows when a relay carries him (decision 89):**
  - the app shows a small note beside the connection: "connected through a relay: a little slower";
  - beside it, a link "improve your connection", to the steps above;
  - the note goes by itself once a direct path takes over;
  - a member reached only through a relay is chosen less by heads (the directory's cards say how it was reached), so other users are not slowed. **Since v9.5o (the audit of 19 Nov, finding 5):** the head's `.route` says it with a fifth token `relay` while the link carries that member through a relay (directory-spec 10.7: what mt-block must read; in chains a relay is the last resort, network-core-plan 4.1).
- **The target, measured by the matrix (section 9), not assumed:** the relay used for under 3% of pairs, against the 5-10% usually quoted.

## 8c. The relay's registrations, one per pair (v8.3; open item B.21, found 15 Nov in round 240)
- **The fault in v8.1:** the relay kept one registration per device id (`relay_regs[id]`, with the one partner it named),
  and its freshness check was per id too. A device with two partners registers for each in turn, and each overwrote the
  last: the relay forwarded only for the partner named last. The other got nothing, with no signal. Every real member
  has many partners, so this is the protocol's fault, not the lab's. Step 2 above already says "by the pair": the code
  did not do it.
- **The rule (v8.3):**
  - a registration (`MTR3R`: its key, the partner's id, its time, its MAC) is kept under the pair: (its device id, the
    partner's id). Two partners of one device are two entries;
  - the freshness check (a time newer than the last, within 2 minutes) is per pair;
  - a packet to forward (`MTR3F` to, from) is passed only when the pair (from, to) is registered from the packet's own
    address and fresh (60 s), and the pair (to, from) is registered and fresh: the two name each other by construction;
  - at most 4096 pairs held; an entry unused for 90 s is dropped (as before, per pair now);
  - v5's and v6.4's tables (the shared secret's relay and the introductions) are not touched.
- **Invariants:** R-I1: a device's registration for one partner never changes what the relay does for another partner.
  R-I2: a packet is forwarded only between two keys that each named the other, from the address that registered.
  (Round 962, mt-node v9.8u: an invite's first contact uses this rule as it stands. One of the two keys is then a
  one-time meeting key both sides make from the invite's secret, directory-spec 3b.12; a relay cannot tell it from
  any other key and nothing of this section changes.)
- **Test (tools\mt-link\test\test_relay3.py):** one node with two partners, all three behind routers that leave no
  direct path (the relay must carry both pairs): both up through the relay; data through both pairs at once intact; one
  partner restarted while the other pair carries data: that pair untouched (R-I1). Run on v8.2b first, where it must
  show the fault, then on v8.3.

## 8d. The relay on members (v9.2 draft; the work order's item 15; decision 87)
- **Today (v8.3 to v9.1), a shortcut, named:** a relay is a node somebody started with `--relay-serve`. That is one
  particular device chosen by hand: against "every device does every job by itself". Nothing measures that it can be
  reached; its ceiling is a fixed 8 MB a second from one sender, nobody's offer.
- **The rule:** every node may relay. It does when (1) its owner's offer allows, and (2) it is measured that devices
  it never contacted reach it. Nothing is claimed, nothing is set by hand, nothing changes on a router.
- **The owner's offer (docs\member-offer-spec.md: a ceiling, like any other offer):** `--relay-offer KBIT` (the total
  it carries for others, kbit a second) or `--relay-offer off`. The default is 4000 (a guess, named: enough for one
  pair of a 35B chain at full speed; home uplinks are not measured yet, open item B.12; v9.3l, section 20: the lower of
  4000 and a quarter of the node's own measured uplink peak, once one is measured). The installed program shows
  it in its settings. `off`: the node never announces as a relay and forwards nothing for anyone.
- **The states (the node's status line says which):**
  - OFF: the offer is off.
  - NO: it cannot be a relay now: it has no public address yet, or its router gives another public port for every
    destination (two STUN answers from two servers differ), or its last trial ended without proof (tried again 6 h
    later, at once when its public address changes or when its router opened a port for it, section 15).
  - TRIAL: it announces under the relays' daily name and serves, for 30 minutes at most.
  - PROVED: a keyed registration (section 8c's, its check passed) arrived from an address this node had never sent
    any packet to (the same arrivals are the directory's dial-back witnesses since round 530: directory-spec 13.7). Proved for 24 h from the last such arrival; each new stranger renews it. After 24 h without one:
    TRIAL again.
- **What is measured:** "reached by a device I never contacted". The node keeps the set of addresses (IP and port)
  it has ever sent to on its public socket (bounded: the last 4096, an address forgotten is treated as contacted for
  10 minutes more). A packet from an address in the set proves nothing (its own sending opened that door); a keyed
  registration from an address outside it is the proof. A registration that fails its check proves nothing. Every
  node that looks for relays registers with the ones it finds (v5 on), so a reachable relay in TRIAL hears from
  strangers within minutes; an unreachable one hears nothing and stops.
- **Announcing and serving:** it announces (the DHT, every 10 min) only in TRIAL or PROVED. It serves whoever
  registers in every state but OFF: a node that knows it from its relay cache keeps it when the announce stops.
  `--relay-serve` stays as the lab's switch (always announces, as before), named.
- **The ceiling:**
  - the offer C is shared by the pairs that sent in the last 10 s: each pair's share is C / n, at least 64 kbit a
    second, counted with a token bucket a pair (one second's worth of burst);
  - a packet over its pair's share is dropped and counted: the pair's transport slows by itself (a drop is its
    signal), nothing else is told;
  - when n x 64 kbit would pass C, a new pair's registration is not answered ("full"): that pair takes another relay,
    as it does when a relay is silent. The pairs it has are not cut;
  - the relay's whole sending for others never passes C in any second (plus one packet).
  - **v9.3 draft (17 Nov, open item B.36; not built):** v9.2's drops leave the pairs at ~73% of C (RO5: 582 of 800
    kbit, the pairs 273 and 308), because the pairs' own transport reads every drop as a loss and halves its window.
    So a packet over its pair's share WAITS instead: each pair has a FIFO queue of at most Q = 200 ms of its share in
    bytes (share x Q / 8; never under 2 packets), drained as the pair's bucket refills; a packet that finds the
    queue full is dropped and counted as before. The pair's transport then sees its trip grow (at most Q) before it
    sees a loss, and its pacing (cwnd over srtt) settles near the share.
    - Its invariants: RM3 unchanged (never over C in any second, plus one packet); a pair's queue never over Q of its
      share; the queues together never over C x Q (25 KB at 4,000 kbit); a queued packet is sent within Q of its
      arrival or dropped (never late beyond Q); the order inside a pair is kept; one pair's queue never delays
      another's (each its own bucket and queue); a pair dropped (unused 120 s, "full", the offer off) loses its queue.
    - Its failure cases: a pair far over its share (3x): its queue full, the rest dropped as v9.2 (the same signal,
      only later); the share changing (n pairs to n+1): each queue keeps what it holds and drains at the new share
      (at most Q of the old share late); the relay's own clock jumping: the buckets' refill is capped at one second's
      worth, as before; memory: bounded by C x Q.
    - Q measured (17 Nov, round 298b; RO5, offer 800, two pairs): Q = 0 (v9.2) the whole 588 kbit, 50 ms 651-707, 200 ms
      796, 400 ms 794; the pairs in their band from 200 ms on; drops 4,505 / 3,616 / 1,273 / 1,366. 50 ms of a 400 kbit
      share is two packets: too short. v9.3b: Q = 200 ms. The bound "C x Q": 20 KB at 800 kbit, 100 KB at 4,000.
    - Its tests (test_relayoffer.py): RO5 again with the queue: each pair 300-460 kbit, the whole at least 90% of C
      over 20 s (720 of 800), RM3 held, both transfers whole; RO8 a pair sending 3x its share: drops counted, none
      of its packets later than Q + 10 ms after arrival, the other pair untouched (its own band); RO6 unchanged.
      (v9.3b: RO8 is asked inside RO5: the queue used and within C x Q; a late packet is dropped by design and counted.)
  - **v9.3d draft (17 Nov, rounds 301-301b; v9.3c was its first form): a pair may use what no other pair waits for.** v9.3b's RO5 ten times (round
    300a): the whole 698-793 kbit (mean 767), 2 runs of 13 under 720. In both low runs one pair's own transport had
    backed off (its losses) and the other was held at its own share: what one pair leaves of C / n is lost, because
    each bucket is its own. So: a packet over its pair's share (its bucket empty) still passes when (1) the whole of
    the last second plus this packet stays within C, and (2) no other pair has a packet waiting in its queue. It is
    "borrowed" (counted). A pair's own share keeps the first claim: a borrowed packet needs a packet's room under C,
    a packet of a pair's own share only that the second is not yet full (RM3 as before); and borrowing stops the
    moment another pair's packet waits. A pair that waits drains as before (its own bucket, the window).
    - **v9.3d, the leftover pacer (round 301b):** v9.3c checked a borrowed packet only against the last second's
      window. Its selftest RB failed: a borrower offered twice C filled the window in a burst; the window then freed
      only as fast as it had been filled a second before, so for ~0.5 s a second nothing passed and a quiet pair's
      packets were dropped late (a model of the rules: 2,880 of 5,000 bytes a second, 17 late). So a borrowed packet
      also needs the leftover pacer's tokens: the pacer refills at C, holds at most two packets or 10 ms of C
      (whichever is more), and every packet passed (its pair's own or borrowed) draws on it, down to -C. A borrower so
      takes only the rate the pairs' own shares leave, spread evenly, never a burst (the model: the busy pair 99% of
      what was left, the quiet pair all of its own, 0 late).
    - Its invariants: RM3 unchanged (the whole never over C in any second, plus one packet); (RM5) a pair passes over
      its share only while no other pair has a packet waiting, and never past C; (RM6) while two pairs both have
      packets waiting, neither passes more than its share (and its burst): borrowing never takes from a pair that
      wants its share. RM4 unchanged. Q, the queues and their bounds as v9.3b.
    - Its failure cases: a pair that bursts after a quiet spell finds the second filled by a borrower: it waits in its
      queue (at most Q) while the window slides; the borrower is held to its share meanwhile (RM6), so the waiting
      pair drains at least at its share. Many pairs, one borrowing: the same, each waiting pair stops the borrowing.
    - (RM7, v9.3d) what is borrowed in any 10 ms is at most what the pairs' own shares left of C in it, plus two
      packets: a borrower never fills the window ahead of the pairs that own it.
    - A test switch, named: MTL_RELAY_BORROW=0 (v9.3b's way, for the like-for-like measure). Selftest RB: two pairs,
      one at a tenth of its share, the other offering twice C: it passes at least 90% of what is left and the whole
      never over C in any second; with a packet of the quiet pair waiting, nothing is borrowed.
    - Its test (test_relayoffer.py RO5, ten times each way, round 301): the whole at least 90% of C in every run;
      each pair at least 300 kbit (75% of its share: never starved); a pair's upper bound is no longer 460 when the
      other one backs off (it uses what the other leaves): the 460 holds only while both wait (RM6).
  - **A stalled loop's time is not the queue's (mt-node v9.6v; round 440; open item B.37; specified before its code).**
    - *Found:* the queue's late rule counts a packet's wait from its arrival, so one turn of the relay's loop longer than Q
      (another program's burst on a busy home PC, the system's scheduler) makes every packet queued before it late at once,
      and the drain drops the whole queue (round 302's RO5 run 10: 686 of 734 queued packets dropped late, 557 kbit/s against
      765-795 quiet; round 380: RO5 missed about one run in eight on a quiet PC, its late drops high). Those packets waited
      for the loop, not for their pair's share; dropping them adds a loss (and the pair's transport halving its window) to a
      delay that has already happened.
    - *The rule:* the drain keeps the loop's stall time: when two of its turns are more than 20 ms apart (the loop turns
      every 2 ms asked, about 16 ms on Windows' default timer: 21, 21a), the gap beyond 20 ms is added to a running sum; a
      packet keeps the sum at its arrival; the wait the late rule counts is its age less the stall time since it arrived.
      So a packet still leaves within Q + 10 ms of the drain's own running time or is dropped (the queue's bound, the
      share's, unchanged), and a stall delays it without dropping it. A clock that goes back counts no stall.
    - *Why not a late bound in proportion to the share:* the queue's size is already the share's (share x Q bytes, never
      under two packets); what dropped the packets was the clock, not the bound.
    - *Seen:* the LOOP line's NEW `turn_max_ms=` (the longest time between two turns of the loop since the start) and
      `stalls=` (turns more than 50 ms apart); the relay line's NEW `q_stall_ms=` (the stall time not charged to the queues).
    - *Failure cases:* a long stall (seconds): the queued packets go out late, in order, and the pairs' transports may have
      sent some again (a duplicate is dropped by the receiver as any); no packet joins a full queue, so memory stays within
      C x Q; a pair dropped during the stall (unused 120 s) loses its queue as before.
    - *Invariant (RM8):* a packet waits in its pair's queue at most Q + 10 ms of the relay's running time; the time the loop
      stood still is never charged to a packet. (v9.3b's "never late beyond Q" now in running time.)
    - *Tests:* the selftest's NEW line RS (a stall of 300 ms between two drains drops nothing late and keeps the order; a
      packet held over its share for Q + 10 ms of running time is still dropped late; the charged wait with and without a
      stall; a clock that goes back); test_relayoffer.py RO5 ten times on a quiet PC and ten times beside a known load
      (experiments\r440-hog.py: one busy process a logical processor, normal priority, for the run's length), and ten times
      beside the load on v9.6u (the measure); then RO1-RO8 once (the relay's code touched).
    - *RM8 as built and run (round 440, 28 Nov 2026; mt-node v9.6v, tools\mt-link\out\mt-node-v96v.exe, -Repro, SHA-256
      65B18EA508413571526967CAAEA62D7E2F2CDCC09DB7F2647A6B627F407D86AD; r440-node.py):* `rm_stall_add`, `rm_charged_wait`,
      `RmQ::stall_in`, `q_stall_ms=`, `loop_note_turn`, `turn_max_ms=` and `stalls=`; the selftest's RS. RO5 on the quiet PC 10 of
      10 (789-797 kbit/s) and beside the load 8 of 10 on v9.6v, 10 of 10 on v9.6u: in all thirty runs the loop's longest turn
      16.2-17.5 ms, no stall, `q_stall_ms=0`: a CPU load on this PC does not stall the relay's loop (as round 172 found of the
      link's trips), so RM8 never acted; it stays the guard for a real stall (round 302's). Named, measured, not mended (two new
      leftovers): a quiet run drops 159-719 packets late from the late rule at Q itself (the queue's tail waits about Q and the
      drain turns every 16 ms on Windows' default timer); the two loaded misses (563 and 603 kbit/s) came with both pairs' rates
      falling together while the relay turned as quietly, so from the pairs' side under load. test_relayoffer 32 of 32 on v9.6v.
  - **The late bound by the drain's own turn (mt-node v9.7e; round 532; open item B.37's rest; specified before its code).**
    - *Found (round 440's quiet runs):* 159-719 packets of a run dropped late. A queue holds at most share x Q bytes (RM4's
      bound at arrival), so its last packet leaves about Q after it came; but the drain looks only at each turn of the loop
      (2 ms asked, about 16 ms on Windows' default timer: 21), so that packet leaves up to one turn later, past the late
      bound of Q + 10 ms, and is dropped after waiting the whole Q: a packet carried 200 ms for nothing, and the pair's loss
      signal Q late. The size bound already keeps the queue's wait at Q; the time bound's 10 ms was shorter than the turn
      that measures it.
    - *The rule (decided, decision 246, the lane's):* a packet is late when its charged wait (RM8's) passes Q plus the
      drain's own turn: the time since the drain's previous turn, at least 10 ms (v9.6v's bound on a fast loop) and at most
      20 ms (beyond which the gap is a stall, never charged: RM8). So a queue's packets still leave within one turn of their
      bound, and a sustained excess is dropped at arrival by the size bound (`q_full`), where the pair's transport learns of
      it at once, instead of at the queue's head after Q.
    - *Why not wake the loop when the head of a queue is due (21a's way for the pacer):* the drain's packets wait for their
      pair's tokens, refilled continuously; a wake at each one's due time would turn the loop at the pairs' packet rate on
      every relay, for a bound that one turn's slack already gives. Named: on a loop of 16-ms turns a queued packet's delay
      is quantized by up to 16 ms (as every packet the node sends on that timer: 21).
    - *Invariant RM8 (restated):* a packet waits in its pair's queue at most Q plus one turn of the drain (10 to 20 ms) of
      the relay's running time; the time the loop stood still is never charged to a packet.
    - *RO5 beside a load (decided, the second leftover):* round 440's two loaded misses (563 and 603 kbit/s) came with both
      pairs' rates falling together while the relay's loop turned as on a quiet PC (turn_max 16-17 ms, no stall,
      q_stall_ms 0): the senders' and receivers' processes of the test, starved beside 12 busy ones, not the relay. So RO5
      beside a load is judged by the relay's own counters (no stall, turn_max_ms within 5 ms of the quiet runs', late drops
      within the quiet runs' range) and its pairs' sum is reported, not judged; the quiet PC's 90% of C stays RO5's rule.
    - *Failure cases:* a turn of 20 ms or more: 20 ms of slack, the rest a stall (RM8); a clock that goes back: no gap, 10 ms;
      the first turn: 10 ms; a queue of one packet: as before.
    - *Tests:* the selftest's RS gains the slack (10 ms at no gap and at 2 ms, the gap itself at 16 ms, 20 ms at 30 ms) and a
      packet waiting Q + 13 ms at a 16-ms turn not late, at Q + 29 ms late; test_relayoffer.py RO5 ten times on the quiet PC
      on v9.7e and ten on v9.7d (the measure: `q_late=` and the whole), then RO1-RO8 once (the relay's code touched).
  - **The one-second window against a queue's tail (round 965, 9 Dec 2026; open item B.37's next cause; READ AND WRITTEN
    DOWN, NOT MENDED: the code of v9.8v is v9.7e's here).**
    - *The cause, exactly.* RM3 is checked where a packet leaves (`rm_pass`): the bytes of the last second, in 10-ms
      slots, must stay under C. A pair's own bucket is one second of its share deep. So a pair that was quiet, or under
      its share, for a part of a second may send up to a whole second of its share at once; with the other pairs at
      their shares the window then holds C bytes whose large part lies in a few slots, and nothing more may leave
      (not even inside a pair's own tokens: the window's check comes for every packet) until those slots are a second
      old. A packet that came into a queue meanwhile waits for the window, not for its pair's tokens: up to the
      burst's length, a second at the worst, against a late bound of Q (200 ms) and a turn. The queue's size bound
      (share x Q) cannot keep its wait at Q then, because the queue is not being drained at the share's rate. The
      tokens that come while the window is closed are kept (up to a second of them), so the pair bursts again when
      the window opens: under two pairs that both want more than their share the pattern holds itself up, and each
      closing of the window costs the queues' tails (`q_late`), which is what round 440's and round 532's quiet runs
      counted (159-719 and 219-553 a run) with no stall and a turn of 16 ms.
    - *What follows from RM3 as written.* With "never over C in any second" kept and a bucket of one second, a hold of
      up to the burst's length is forced: it is not a fault of the drain. Either the burst is bounded by Q, or RM3's
      second is given up for a shorter window (which RO5's "highest second" checks would then no longer mean), or the
      late drops are accepted as the price of the burst.
    - *The mend proposed, for a round of its own (it changes what every relay does with a burst: the owner's
      decision):* a pair's own bucket Q/2 of its share deep (two packets at least) instead of one second; what a quiet
      pair sends beyond it is RM5's borrowing, which is already paced at C by RM7 and gives way to a pair that waits.
      At a 400-kbit share that is 5 kB at once where it was 50 kB. Expected: the window never closes on tokens kept
      from a quiet spell, a queue drains at its share, its tail leaves within Q; a transfer's first second through a
      relay is slower when another pair waits. NOT VERIFIED by any model or run: the rule's own arithmetic on a clock
      of the selftest (as RS's) comes first, then RO5 ten times a binary (`--runs`, below).
    - *Test code (round 965, not run):* test_relayoffer.py `--runs N` repeats RO5 too (each run its own folder
      `ro5-N`, the sinks' counts started again), so the ten runs a binary that tests owed 236 asks for are one command.
  - **The pair's bucket at half its share's Q (round 977, lane L, 9 Dec 2026; open item B.37; mt-node v9.8z; BUILT BEHIND
    `--relay-window-mend`, OFF BY DEFAULT, NOT RUN: without the option every relay's burst is v9.8y's).** The mend
    proposed above, made exact before its code. The owner's word and a run decide whether it becomes the default.
    - *The rule.* A pair's own bucket holds at most `depth` bytes, where today it holds one second of its share:
      `depth = min(share, max(share x Q / 2, 2 x 1,428, the packet asked for))`. `share` is 8d's (the offer over the
      pairs that send, a pair's floor at least); Q is the queue's bound (200 ms: 100 ms of the share); 1,428 bytes is a
      full packet on the line (1,400 and 28 of headers); the last term is there so that a packet larger than the
      bucket can still leave. The bucket fills at the share's rate, as before; a new pair starts with a full bucket
      of that depth. Nothing else of 8d changes: RM3's second, RM4, RM5's borrowing (what a pair sends beyond its
      bucket while no other pair waits, paced at C by RM7), the queue's size bound (share x Q), RM8's late rule.
    - *The figures.* At a 400-kbit share (two pairs under an offer of 800): 5,000 bytes at once, where it was 50,000.
      At a pair's floor (64 kbit): 2,856 bytes (two packets), where it was 8,000. Over any second a pair's own tokens
      give at most its share and its depth: 55,000 bytes at 400 kbit, where a second after a quiet spell gave 100,000.
    - *With no queue* (`MTL_RELAY_QUEUE_MS=0`, v9.2's drops only): the option changes nothing (the depth is the share).
    - *Invariant RM9 (only with the option):* a pair's own tokens never hold more than Q/2 of its share (two packets
      at least); so the bytes all pairs may send from kept tokens in one instant are at most C x Q / 2 (or two packets
      a pair). Expected from it, NOT VERIFIED by a model or a run: the window of RM3 is no longer closed for a queue's
      whole bound by tokens kept from a quiet spell; whether the late drops (`q_late`) fall is RO12 against RO5.
    - *What it costs (named).* A transfer's first second through a relay carries less when another pair waits (its
      burst is 5 kB, the rest paced at its share); alone on the relay it borrows as before (RM5). A pair that sends in
      bursts under its share (an interactive session's 20 kB every second) now waits in the queue for what its
      bucket lacks, up to Q, where it passed at once.
    - *Failure cases.* The option on a node whose offer is off: nothing (no pair is carried). A share at the floor
      with a packet over 2,856 bytes on the line: the packet's own size is the depth. The pairs' count changing while
      a bucket is full: the bucket is cut to the new depth at the pair's next packet (as the share's change cuts it
      today).
    - *Said.* The relay's status line ends ` bucket=half-q` when the option is on, and only then.
    - *Tests (written, not run).* The selftest's part in the round's line: `rm_depth` off equals the share to the
      bit (400 kbit, the floor, no queue); on: 5,000 at 400 kbit, 2,856 at the floor, a 4,000-byte packet's own size,
      the share with Q 0; through `rm_pass` on a clock of its own, two pairs under 800, quiet 5 s, 200 packets
      offered in one instant: 40 pass with the option off (v9.8y's second of the share), 4 with it on.
      test_relayoffer.py **RO12** (`--only RO12`, repeated by `--runs`): RO5's two pairs at full speed through a
      member started with `--relay-window-mend`; RO5's checks hold (the whole at least 90 % of the offer, RM3's
      second, both transfers whole), the status line says `bucket=half-q`, and `q_late` is reported beside RO5's of
      the same binary (the measure: ten runs each, tests owed).
- **The relay's front door (v9.3e draft, 17 Nov, round 303; open item B.33).** Every member relays (the founder, 17
  Nov: no device is central), so every member's relay must not be a tool against itself or others. v9.3d had two
  holes: a registration ('R', 77 bytes) cost the relay one X25519 before anything was checked, and the key question
  ('K', 5 bytes) was answered with 37 bytes to anyone, a reflector for a forged source. The door is WireGuard's cookie
  (link-security-spec 9a) applied to the relay, and QUIC's anti-amplification rule (RFC 9000 8.1: never answer more
  bytes than were received) applied to the key question.
  - Messages (the old forms kept and still parsed; bytes of the UDP payload):
    | message | bytes, in order | meaning |
    |---|---|---|
    | key question, padded (new) | "MTR3" (4), 'K' (1), zero (32), flags (1) = 38 | flags bit 0: "I register with the door" |
    | key answer, new | "MTR3" (4), 'k' (1), the relay's public key (32), flags (1) = 38 | bit 0: "this relay wants mac1 and mac2"; only to a 38-byte question |
    | key question / answer, old | 'K' 5 bytes / 'k' 37 bytes (v8.1) | answered only while not under load, at most 1 a second a source address and 64 a second in all |
    | registration, new | the old 77 bytes ("MTR3" 'R', client key 32, partner id 16, time 8, MAC 16), mac1 (16), mac2 (16) = 109 | mac1 = BLAKE2b-128 keyed with BLAKE2b-256("MTR3 mac1" + the relay's key), over the first 77 bytes; mac2 = BLAKE2b-128 keyed with the cookie, over the first 93 bytes (16 zero bytes when the client has no cookie) |
    | cookie reply (new) | "MTR3" (4), 'c' (1), nonce (24, random), sealed cookie (16), tag (16) = 61 | XChaCha20-Poly1305 with key BLAKE2b-256("MTR3 cookie" + the relay's key), associated data the registration's mac1; the cookie is BLAKE2b-128 keyed with the relay's rotating secret (9a's, 120 s, the previous one still taken) over the source's address and port |
  - The relay, for every 'R', in this order (nothing before step 6 writes any state): (1) the offer on and a length of
    77 or 109; (2) counted in the last second's window before any check (MTL_RELAY_REG_LOAD, default 50: above it
    the relay is "under load"); (3) the time within 120 s and newer than the pair's last (read only); (4) a 109-byte
    'R': mac1, a keyed hash; wrong: dropped and counted; (5) under load: a 109-byte 'R' needs mac2 right for its
    source (the current or the previous secret), else a cookie reply (at most one a second to a source) and no
    X25519; a 77-byte 'R' under load: dropped and counted (an old client cannot prove its address: it gets in when
    the load is gone); (6) the MAC, with the X25519 result for that client key from a cache (at most 1,024 keys,
    the least recently used out; a key entered only after its MAC passed; wiped when the node ends), else one X25519,
    counted; (7) then as before (the pair's entry, PROVED, full, 'r').
  - The client: asks with the padded 'K'; a 38-byte 'k' with bit 0 marks the relay as one with a door (it then
    registers with 109 bytes, keeping the mac1s it sent in the last 2 s, at most 8); a 37-byte 'k' marks an old relay
    (77-byte registrations as before). A cookie reply from a known relay that opens with one of those mac1s: the
    cookie kept 120 s, and the client registers again at once with mac2.
  - Failure cases:
    | case | what is seen | what the relay does |
    |---|---|---|
    | random 109-byte 'R's | mac1 wrong | dropped for one keyed hash each; no X25519 |
    | right-mac1 'R's from false addresses (the relay's key is public) | under load, no mac2 | a cookie reply to each (one a second a source), no X25519; nobody answers them |
    | a flood from real addresses that answer the cookie | each pays a round trip and its own X25519 | the relay's X25519 goes to reachable addresses only (WireGuard's line) |
    | the real pair during a flood | its 'R' gets a cookie | its next 'R' (at once) carries mac2 |
    | short 'K's from a forged source | the 1 a second a source and 64 a second limits | at most 64 x 37 bytes a second reflected, none under load |
    | an old client, a new relay | 77-byte 'R' | taken without load, dropped under load |
    | a new client, an old relay | a 37-byte 'k' | 77-byte registrations as before |
    | a cookie reply replayed, or for another registration | it does not open | ignored, counted |
    | the client's address changes between the cookie and the 'R' | mac2 wrong | one more cookie reply |
  - Invariants: (RF-I1) a registration with a wrong mac1 never costs an X25519; (RF-I2) under load no X25519 for a
    source that has not proven with mac2 that it receives at its address; (RF-I3) a key answer is never longer than
    its question, except the old short question within its two limits and never under load; (RF-I4) without load a
    new pair registers in the same time as before (no added trip); (RF-I5) a cookie reply opens only for the sender
    of that registration (its mac1 is the associated data); (RF-I6) old and new clients and relays work together
    without load. Named: the short 'K' and the 77-byte 'R' are refused once the minimum-version statement names a
    version with the door as the least one.
  - Its tests (test_relaydoor.py): RD1 no load: the pair registers, no cookie replies, the transfer whole; RD2 random
    109-byte 'R's (2,000 a second for 5 s): mac1_bad counts them, the X25519s move by at most the pair's own; RD3
    right-mac1 'R's from 50 false sources for 8 s, the client restarted meanwhile: cookie replies sent, few X25519s,
    the client registered again with mac2 within 5 s (a timing case: ten passes); RD4 an old binary as client with
    the new relay, and as relay with the new client: each pair's transfer whole (RF-I6); RD5 1,000 short 'K's a
    second from one source: at most 6 answers to it, and no answer longer than its question but the short ones; RD6 a
    captured cookie reply sent again: counted as bad, nothing else changes. Selftest RD: a registration made and
    checked by two keys in the process, a flipped byte refused by mac1 with no X25519, a cookie reply opened only
    with its mac1, the cache's hit on the second registration.
- **The door in front of strangers (v9.3k; section 19a):** the 'k' flags gain bit 2, "this relay holds welcomes and
  introduces strangers"; the door's steps stand before the member's welcome ('W', mac2 under load as an 'R') and the
  stranger's ask ('S', mac2 always: an introduction makes a third device send to the asker's address).
- **To a pair nothing changes:** it finds relays under the same name, registers, and uses the ones that answer.
- **Who sees what:** as section 8: the two public addresses and the volume, never the content.
- **Failure cases:**
  - behind a router that lets only answers in (most homes): no stranger's registration arrives: NO after the trial;
  - an address-restricted router: a stranger's packet does not arrive either: NO;
  - the public address changes: TRIAL again at once (the old proof was the old address's);
  - proved, then its router closes (a lease ends): the pairs' registrations stop being answered from their side,
    they drop it as a silent relay; it stops announcing 24 h later at most (named: a shorter check needs a third
    device to dial back, as libp2p's AutoNAT does; specified below, "The dial-back", built with the directory);
  - an attacker that wants a node to believe it is reachable must reach it: then it is;
- **The dial-back (INV-33; plan 02's 02.11, specified 17 Nov; built in plan 03's round that first gives members
  sessions with strangers, its "who holds X" exchange; until then the 24 h above stays, named):** libp2p's AutoNAT,
  adapted. A PROVED relay asks a partner, over the sealed session, for a dial-back: frame F_DIALBACK (the next free
  stream-0 kind) = the relay's announced address (6) | a nonce (16). The partner passes it to a member of its own
  choosing that this relay never contacted (from its directory cards), and that member sends "MTR3P" | nonce (16) to
  the address. A 'P' with an issued nonce from an IP this node never sent to renews PROVED; no 'P' within 60 s for two
  requests in a row: TRIAL. At most one request every 10 minutes. A dial-back by the partner itself proves nothing (our
  router lets in every port of an IP we sent to: correction 2's rule). **DB-I1:** a dial-back counts only from an IP
  never sent to, with a nonce issued in the last 60 s. Tests (for plan 03's round): DB1 a PROVED relay whose emulated
  router stops letting strangers in (natbox restarted with `--filter apdf` after `eif`): TRIAL within 21 minutes (two
  requests); DB2 a 'P' from the partner's own IP: ignored (DB-I1).
  - an attacker that floods registrations: section 8c's check and the cookie (security spec 9a) stand before any
    state is kept; the pairs' table is bounded (C / 64 kbit entries);
  - two pairs that send at full speed through one relay: each gets its share, neither starves the other.
- **Invariants:**
  - (RM1) offer off: never an announce, never a forwarded packet;
  - (RM2) an announce as a relay only in TRIAL or PROVED (or with the lab's `--relay-serve`); PROVED only after a
    keyed registration from an address never sent to;
  - (RM3) bytes forwarded for others in any second <= C/8 + one packet; a pair's <= its share + its burst;
  - (RM4) a pair the relay already carries is not cut by a new pair's arrival.
- **Tests (the emulation; tools\mt-link\test\test_relayoffer.py; the times shortened by test switches, named:
  MTL_TEST_RELAY_TRIAL_S, MTL_TEST_RELAY_PROOF_S, MTL_TEST_RELAY_RETRY_S):**
  - RO1 an open node (no router) with the default offer: TRIAL, a stranger registers, PROVED;
  - RO2 a node behind a port-restricted router: TRIAL, no proof, NO; it announces no more;
  - RO3 the offer off: no announce, a registration is not answered, nothing forwarded (RM1);
  - RO4 the point of it all: a pair that no direct path can join (the matrix's hard pair) and a third member that is
    open, nobody started with `--relay-serve`: the pair's data goes through the member, whole and in order;
  - RO5 the ceiling: two pairs at full speed through a relay with offer 800: each between 300 and 460 kbit a
    second over 20 s, the relay's total never over 800 in any second (RM3), both transfers whole;
  - RO6 full: offer 128 (two pairs' floor): a third pair's registration is not answered, the first two go on (RM4);
  - RO7 the public address changes (the router's box restarted with another address): TRIAL again;
  - and the list, the matrix and the timing runs again (every change of mt-node).
- **Corrected while the code was written (16 Nov 20:34; the code is right where it differs from the lines above):**
  1. *"Never sent any packet to"* could not hold as written: a relay answers a stranger's key question before the
     registration comes. The answer to a key question is not written into the set; every other send is.
  2. *A stranger is judged by its IP, not its IP and port:* an address-restricted router lets in any port of an IP
     we sent to, so a new port of a known IP proves nothing. A packet from an IP we sent to keeps it remembered.
     Senders on our own network, or from our own public IP, are never strangers.
  3. *n, for the share and for "full",* is the pairs that sent in the last 10 s (not the registered ones: every
     node registers for every partner with every relay it knows, which would fill a relay at once). While full, an
     idle registered pair is not answered and its packets are not passed. Section 8c's table of 4096 registrations
     stays; the sending pairs' table is the bounded one (C / 64 kbit).
  4. *No keys, no relay:* the member relay is the keyed one (8c) only. v5's relay path is untouched.
  5. *A proof in NO:* after a failed trial a stranger's registration gives PROVED at once (on a hard router, or
     with no public address, it is ignored). One more reason for NO at the start: the router's kind is not
     measured yet (10 s at most), so a hard router never announces once before its second STUN answer.
  6. *`--relay-serve`* (the lab's switch) goes through the same code with an offer of 256000 kbit unless
     `--relay-offer` says otherwise; with `--relay-offer off` the node does not start (RM1).
  7. *The relay found is the partner itself* (possible now that every member may relay): a node does not register
     with it for that partner, nor take a path through it.
  8. *RM2 during a lookup:* if the state leaves TRIAL while the announce's lookup runs, nothing is announced.
  9. *Bytes counted:* the UDP payload passed plus 28 bytes of headers.
  10. *A fault of v9.0 fixed with it:* after the public address changed, the old second STUN answer was compared
     with the new first one for up to 25 s and an easy router was called hard (the partners were told "hard").
  11. *A fourth test switch,* MTL_TEST_RELAY_ANN_S (the announce's period). RO7 restarts the same emulated router
     with another public port (not another IP).
- **The address a relay announces after its router opened a port (v9.3f; B.34; plan 02's 02.3; written 17 Nov
  after the code, round 305: the design came from the plan, and this block is the plan's text checked against the code).**
  - The rule: while the router's mapping is live (section 15: MAPPED or RENEWING) and its external IP equals the
    node's STUN-mapped IP (`rs_mapped_live()`), the relay's announce is BEP 5's `announce_peer` with
    `implied_port=0` and `port` = the mapped external port, and the trial's address (rs_addr) is that address
    (`rs_announced()`). Otherwise as before: `implied_port=1`, rs_addr = the STUN-mapped address.
  - Why: with `implied_port=1` the DHT keeps the source port it sees, the router's ordinary mapping toward that DHT
    node; behind a port-restricted router the strangers then knock on a closed door. Routers that open a port inbound
    only (UPnP on many home routers: the node's own packets still leave by the ordinary mapping) show it; a PCP MAP
    whose port also carries the node's packets out hides it (round 305: natbox's `--pmp-inbound-only` is the first).
  - A hard router (two STUN answers differ) with a live mapping may relay: RFC 6887's MAP without a FILTER option
    lets any remote host in, so strangers reach the mapped port whatever the router does with other ports.
  - The node's own announces (its partners' names) are not changed: the mapped candidate already travels sealed in
    the handshake (section 15).
  - Failure cases: the mapping ends or a renewal fails: the next announce is implied again, rs_addr changes, TRIAL
    again (the old proof was the mapped port's); the mapped IP differs from the STUN IP: announced as before, one log
    line "the router's address is not ours: the mapped port is not announced"; the router restarted and mapped another
    port: TRIAL again at once; a DHT node that ignores implied_port=0: no proof, NO after the trial (nothing worse
    than without a mapping).
  - Seen late (open item B.39): the node learns of a router's restart only at its next renewal (half the lease: 30
    minutes by default), so a relay can stay announced at a port the restarted router no longer opens for that long.
    *v9.3m:* the router's announcement or a moved STUN answer asks again within seconds (section 15, "The router's
    restart, seen at once"); left late only a router that announces nothing and keeps our outside address and port.
  - The status line's relay part carries `announced=<address>`.
  - Invariants: **RA-I1** while a live mapping with our IP exists, the relay's announce names the mapped port and no
    other; **RA-I2** a proof counts only for the address the trial announced (a mapped-port proof ends with the
    mapping). Tests: test_portmap.py PM11-PM13.
- **Choosing among the relays found (v9.3f; B.35; plan 02's 02.4; written 17 Nov after the code, as the block above).**
  - Candidates: at most 16 (`RELAY_CAND_MAX`; was 6), the given ones (`--relay`) always kept. A candidate is asked its
    key (the padded 'K') every 2 s until it answers; one that has not answered within 10 s is dropped and remembered
    as silent for 10 minutes (a table of at most 256 addresses, the oldest out first); a silent one is not taken again
    from the DHT in that time. Asking is the probe: a relay we can reach answers; one behind a router that lets only
    answers in does not. A live one is asked again every 60 s (its state and its time kept fresh).
  - The answer's flags ('k', one byte): bit 0 "the front door", bit 1 "PROVED now". A 37-byte 'k' (no flags) ranks
    as TRIAL.
  - The rank (`relay_better`): the PROVED first, then the shortest time from 'K' to 'k'. Registered with: at most 6
    (`RELAY_REG_MAX`) of those with a key, the first 6 in rank; the loop registers in rank order, but a key that comes
    first is registered with at once (nothing waits for slower keys), so the first answers follow the keys' arrival,
    not the rank (round 305's RO10). The status line's `rank=` lists the picked in rank, "+P" on a PROVED one.
  - A node with keys and an offer above 0 starts without a partner (it relays and answers the DHT); with the offer
    off, no partner and no invite it refuses to start as before.
  - The directory (plan 03) is the later source: a card's relay field names relays without the DHT (a named hook,
    not built here).
  - Failure cases: 200 announced and 190 unreachable: each silent one dropped after 10 s, the 16 slots cycle through
    the rest; a relay answers 'k' but its 'r' never comes: it stays a candidate, retried at the 5 s rhythm, replaced
    when a PROVED one ranks above it; a PROVED flag from a modified program: nothing worse than a TRIAL relay (the
    pair uses it only if it carries packets: v81_relay_paths checks the path); no relay answers: the lookup every
    30 s while a pair needs one.
  - Invariants: **RC-I1** at most 16 candidates and 6 registered, the 6 in rank; **RC-I2** a candidate silent for
    10 s is not asked again for 10 minutes; **RC-I3** a node never registers with itself or with a pair's own end
    (correction 7 above kept). Tests: test_relayoffer.py RO9-RO11; the selftest "relay find".
- **Wrong above, and closed in v9.3e-v9.3f (B.33-B.35):** "the cookie stands before any state is kept" was false up
  to v9.3d (a registration cost the relay one X25519 before anything was checked, and the key question was answered
  to anyone); v9.3e's front door (above) makes it true. Up to v9.3e the address announced when the router opened a
  port was the STUN-mapped one, and a node kept 6 relay candidates; the two blocks above replace both.

- **(round 983) The relay's sums by pair and by direction, and an endpoint's by relay (mt-node v9.8zd; behind
  `--pay-kinds`, OFF by default; directory-spec 3b.13e (A); COUNTING ONLY; BUILT, NOT RUN but the self check).** A
  pair's place gains the `MTR3D` bytes sent toward each of its two ids and their numbers, added inside the pass at
  the one place a packet is charged (sent at once or after its wait in the pair's queue alike), the direction read
  from the packet's own `from` id; an endpoint adds what came from each relay on that relay's entry and what it gave
  each relayed route on the route's entry. **RM10:** the counting is never in a packet's path: one comparison of 16
  bytes and two integer additions on a place the pass already holds; no copy, no allocation, no search, no wait, no
  drop; the pass's answer is computed before it and does not read it; with the option off, one test of a flag. A
  pair's sums are folded by its two ids when its place is given back (the sweep, four times a second, outside any
  packet). Said by `dir pay kinds relay`. No count is signed: the tie from a relay key to a device key does not
  exist yet (3b.13e (A)'s point 1). OWED: 8d's speed measure with the option on against off, ten runs.

## 9. The router matrix (the emulation: every change runs it)
- **mt-node's emulated router (MTL_ROUTER) gains the standard behaviours (RFC 4787):**
  - mapping: endpoint-independent (EIM), address-dependent (ADM), address-and-port-dependent (APDM, "symmetric");
  - filtering: EIF, ADF, APDF;
  - hairpinning: on or off;
  - the mapping's lifetime: 30 s or 120 s;
  - port preservation: on or off;
  - round 133's "first packet decides" quirk;
  - and "openers arrive": a short path, where TTL 2 does not kill.
- **Router types:** about 8 realistic combinations of the above.
- **The test, for each pair of types, plus the same router behind both:**
  - a fresh start;
  - A restarts;
  - B restarts;
  - the nominated path dropped in the middle of a transfer;
  - a LAN available or not.
- **Expected:** direct wherever theory allows (everything except APDM on both sides, and APDM facing port-and-address filtering); the relay otherwise. Up within 10 s; up again within 15 s after either restart; no stream byte lost.

## 10. Invariants
- **P-I1:** every pair of router types gets a link within 10 s: direct, or the relay where no direct path can exist.
- **P-I2:** direct wherever a direct path exists (the expected table of section 9).
- **P-I3:** after either side restarts, up again within 15 s when a relay is reachable (it is the rendezvous: the restarted side registers at once), and within 30 s by the DHT alone (a lookup takes 4-9 s on the real DHT; measured 21 s in the emulation's slow DHT, round 207). B.20.
- **P-I4:** a nominated path that dies mid-transfer is replaced within 3 s. Every stream arrives whole, in order.
- **P-I5:** no path, candidate or address is taken from a packet in the clear.
- **P-I6:** on the same LAN, the path is a host path (not through the router), when the LAN lets unicast through.
- **P-I7:** the relay carries a direction only while no direct path is valid in it. Off it within 60 s of one becoming valid.

## 11. What stays
- v6.5's transport, liveness and windows; v7's handshake, transport, rekeys and names. This spec changes only where packets go.
- **Without keys** the binary stays v6.5 on the wire (the emulation list keeps covering it). Paths by checks exist only sealed.
- v8 talks to v8. The lab's three devices move together.

## 12. IPv6 (v8.5; the founder, 15 Nov: before section 7's pre-handshake candidates; round 244)
- **Why:** IPv6 has no address translation. A device's global address is reachable as it is, and a home's firewall opens
  for a pair as soon as the inside side sends. Two devices that both have IPv6 meet directly, so most pairs that need
  the relay over IPv4 (a symmetric router facing a port filter, carrier NAT) need nothing over IPv6. Section 8b's
  target ("the relay for under 3% of pairs") rests on it.
- **This PC has no global IPv6 address today** (15 Nov): the lab can test it only in the emulation until a device has one.
- **Scope of v8.5:** IPv6 as one more kind of path inside a session that exists already (made over IPv4, the relay
  included). Then the pair moves to IPv6 if it is better, and off the relay. Not in v8.5 (named, section 12's last part):
  the first contact over IPv6 alone (the DHT over IPv6, BEP 32), STUN over IPv6, NAT66.
- **The socket:** a third UDP socket, IPv6 only (IPV6_V6ONLY), bound to [::] on a fresh port (the first socket's rule:
  MTL_FIXED_PORT keeps its port). It exists only when the host has a global unicast address (2000::/3, not deprecated).
- **The candidates (kind 6, "host6"):** each global address of the host (at most 2; a temporary one counts, RFC 8981),
  with the socket's port. No "mapped" kind: no translation.
- **The message: F_CANDS6** (stream-0 frame 12), sealed: `generation (4) | n (1) | n x (kind (1), IPv6 (16), port (2))`.
  - It is sent once the session is up, again when a candidate changes, and again after every new handshake: a partner
    that started again holds none of ours (round 244 found it: the restarted side never learned the other's IPv6).
  - Not in the handshake payloads: a v8.1-v8.4 node would read its own candidates block wrongly. An unknown frame is
    ignored by every v8 node.
  - Nothing about IPv6 paths is taken from anything in the clear (P-I5).
- **Paths:** our IPv6 socket to each of the partner's host6 candidates. Inside the node a remote IPv6 endpoint has a
  stand-in IPv4 address from 240.0.0.0/8 (reserved, never routed; not 240.0.0.0/4, which holds 255.255.255.255, the home
  network's broadcast: round 248 found the broadcast hellos swallowed as IPv6 on the real PC), so the v8 machinery (checks, echoes, nomination,
  repair) is the same for IPv6 paths. It is a kind of its own, never a relay path (the relay's stand-ins are 0.0.0.0/8).
  - Priority: the same as a mapped IPv4 path (3), so the measured RTT decides between them.
  - The address fields of CHECK and ECHO on an IPv6 path are zero and ignored: no "seen" candidate comes from IPv6.
  - Packets sent to a 240/4 stand-in go out on the IPv6 socket to the real endpoint. Packets that arrive on the IPv6
    socket are given their stand-in, and only sealed ones are taken (S6).
- **Firewalls:** both sides check every pair (section 4's pacing). Each side's first check opens its own firewall, and
  the other's checks then get in: as a port-restricted router without translation.
- **Failure cases:**
  | case | what happens |
  |---|---|
  | one side has no IPv6 | no host6 candidate on that side; nothing changes |
  | a firewall that lets nothing in (inbound always blocked) | the IPv6 checks are never answered; IPv4 paths go on |
  | the global address changes (a new prefix, a temporary address rotated) | a new F_CANDS6 generation; the old path's checks fail and repair takes the new one |
  | the IPv6 socket's send fails (no route) | the path is never valid; counted, not retried faster than section 4's pacing |
  | more stand-ins than the table holds (4096) | the oldest unused one is dropped with its paths |
- **Invariants:** V6-I1: an IPv6 path is never treated as a relay path. V6-I2: no candidate or address comes from an
  IPv6 packet in the clear. V6-I3: a node without IPv6 behaves exactly as v8.4.
- **Test (tools\mt-link\test\test_ipv6.py, fw6box.py: a home firewall for IPv6 without translation):** a pair that
  needs the relay over IPv4 (symmetric facing port-restricted), both with IPv6 behind a firewall: up through the relay,
  then the IPv6 path nominated each way and the relay left within 60 s (P-I7); a transfer intact; one side's IPv6
  address changed: back on IPv6 within 10 s. A pair where only one side has IPv6: as v8.4.
- **Later (named):** the first contact over IPv6 (BEP 32's DHT over IPv6, the partner's IPv6 announces); STUN over IPv6
  (for NAT66, rare); the measurement on the real network once a device has IPv6.

## 13. Half-close (v8.7; open item B.7, L-21; the work order's item 8)
### ملخص بالعربي
- **المشكلة:** برنامج بيبعت طلبه وبعدين بيقفل اتجاه الإرسال بس (زي TCP: shutdown)، ومستني الرد. النهارده mt-node بيعتبر
  ده قفل للتيار كله، فالرد بيضيع. برامج الموديلات عمرها ما بتعمل كده، بس أي برنامج ملفات ممكن يعمله.
- **الحل:** فريم جديد F_FIN معناه "الاتجاه ده خلص"، والاتجاه التاني بيكمّل. التيار بيتقفل لما الاتجاهين يخلصوا، أو عند
  F_CLOSE (غلط أو رفض). F_FIN بيتبعت بس لشريك قال في الـhello إنه بيفهمه. الشريك القديم بيفضل زي النهارده بالظبط.

### 13.1 Terms
- A stream (section 3's v3 streams) has two directions. **Our direction:** the bytes our local program sends, read from
  its socket and sent to the partner. **Their direction:** the partner's bytes, written to our local program.
- **FIN (frame 13, F_FIN, on the stream's own id, no body):** the sender's direction is over; every byte of it was sent
  before the FIN (frames on one session are delivered in order and once: v7's transport).

### 13.2 Who speaks it
- The hello's flags byte gains **128 = "I speak half-close"** (its last free bit; the next feature, if any, gets a byte
  of its own after the life: a v8.6 node reads only the fields it knows). A node remembers the partner's bit as of its
  last hello (as v6.5's 64).
- Only to a partner that set the bit is a FIN sent; to any other, today's rule: our local side's end is an F_CLOSE.

### 13.3 States of one stream (each direction on its own)
- Our direction: OPEN -> (our local program ends its sending: recv() gives 0) -> FIN_SENT. A local read error (not "would
  block") is an abort: F_CLOSE, as today.
- Their direction: OPEN -> (F_FIN received) -> FIN_RECEIVED: once every byte of theirs that is queued for our program
  is written, our socket's sending side is shut (shutdown SD_SEND / SHUT_WR): our program reads its end.
- The stream ends (its socket closed, the stream forgotten) when **both** directions are over (FIN_SENT and
  FIN_RECEIVED, the queue written), or at once on F_CLOSE either way, or on a local write error (then F_CLOSE), as today.
- Our direction over does not stop reading their direction from the partner, nor writing it to our program; their
  direction over does not stop reading our program.

### 13.4 Every failure case
| case | what happens |
|---|---|
| the partner is v8.6 or older (no bit 128) | our end is an F_CLOSE, as today (the answer is lost there, as today; B.7 stays open for such a pair) |
| a FIN for a stream we do not have | ignored (it may have been closed already) |
| a second FIN on the same stream | ignored |
| DATA after the partner's FIN | a protocol error on that stream: it is closed (F_CLOSE), logged |
| our program aborts (a reset) after the partner's FIN | the local read or write fails: F_CLOSE, as today |
| both sides end their sending at once | each sends a FIN; each stream ends when its queue is written |
| the session goes down with a half-closed stream | as every stream today: closed with the session |
| a half-closed stream whose other direction never ends | it stays as long as both programs keep it (as TCP's); no new timer |
| the partner's bit changes (it restarted as an older version) | a new session: its streams are new; the rule is read per stream at our end's moment |

### 13.5 Invariants
- **H1:** every byte our program sent before its end reaches the other program before that program reads its end.
- **H2:** after a FIN, the other direction goes on until its own end or an F_CLOSE: no byte of it is lost.
- **H3:** with a partner without bit 128, the node's behaviour is v8.6's exactly.
- **H4:** a stream is forgotten only when both directions are over, or after an F_CLOSE.

### 13.6 Tests (tools\mt-link\test\test_halfclose.py; in the emulation list)
- HC1 a client sends a request, ends its sending, reads the whole answer (1 MB, sent by the server only after it read
  the request's end): intact through two v8.7 nodes.
- HC2 the other way: the server ends its sending first, the client keeps sending, then ends: both sides' bytes intact.
- HC3 a big request (8 MB) and a big answer (8 MB) with the end in the middle: intact, both ways.
- HC4 both sides end at once: both read every byte and their end; the stream is forgotten at both nodes.
- HC5 a v8.7 node with a v8.6 node (no bit 128): the v8.6 behaviour (the stream closes at the end; nothing hangs).
- HC6 the server aborts (a reset) after the client's end: the client sees its connection closed, nothing hangs.

## 14. The partner cache with keys (v8.7; open item B.22's third part)
- **Why:** with keys and no shared secret (v8.6d on, 16 Nov), no partner cache was written: its automatic name sat
  beside the secret file. So a restart waited for the DHT (16-36 s on the real network) to meet a partner it had just
  been talking to.
- **The rule:** the automatic names take the key file's when there is no secret file: `KEYFILE.ROLE.partners` (where
  each partner was last: its first socket and its second door) and `KEYFILE.relays`. Nothing else changes: the lines
  hold addresses only (never a key), and an address from a cache is a candidate to knock at, never trusted: the
  handshake decides (S2). These files hold real public addresses: never printed unmasked, never committed (as the
  secret-beside files before them).
- **Failure cases:** a stale or false address in the cache: its knocks go unanswered and the DHT finds the partner as
  before (no slower than without the cache); the file unwritable: no cache, as before; a partner's key changed (a new
  pairing): the address is knocked and the handshake refuses the old key.
- **Where it helps, and where it cannot (round 252):** a restarted node knocks its partner's cached address at once; the
  partner's router lets that in only if it accepts a new port of an address it already talks to (full cone,
  address-restricted). Behind a port-restricted or symmetric partner router the knock is dropped and the DHT (or the
  relay) still decides: no cache can open those routers. The cache is checked every second and written only when it
  changed (a node up for 3 s had none at 5 s: round 252).
- **Test:** the matrix's two-home cells with the slow DHT (lookups of ~10 s): restricted+port-restricted and
  full-cone+symmetric, the restarted "mac" side met again from its cache within 5 s (v8.6d: 10.9 s); where the
  partner's router is port-restricted or symmetric, as v8.6d.
- **Old and false addresses on the DHT, and a return through it alone (round 439; open items B.3, G.27 (aq); named, with
  their reasons):** a lookup of a partner's name returns every address announced under it within the DHT's store time
  (BEP 5 gives a peer no time and no signature: anyone may announce under a name), so the answer holds the partner's earlier
  lives and made-up ones (seven dead ones and some made-up beside the live one on 13 Nov). What the link does with them:
  each is one candidate among the others, knocked with a sealed hello and taken only by the handshake (S2), so an old or a
  false address costs a hello and its retries and nothing else, and every trusted address is tried, not the first four
  (v6.1; test_life.py's part 2: ten old addresses of each partner beside the live one, the two meet). What stays, by the
  DHT's nature and not the link's: an announce reaches the nodes nearest the name, and a lookup made just after it may
  not reach them, so where nothing else brings the two together the quiet side's own next lookup decides: the return
  through the DHT alone takes one or two of the quiet side's lookups, 8 s apart while it is not up (the scenario l30's R1:
  8.3 or 16.2 s on v9.5k and v9.6b alike, inside its 30 s; the real restarts of 13 Nov: about 6 s). Every other way is
  faster and goes first where it exists: this cache's knock (a router that takes a new port of a known address), the
  partners' introductions (6.4), a relay both ends register with (8, 8c, 8d: up through it in about a second), the home
  record (7a). So the DHT's old and false addresses are a cost bounded by one more lookup, not a fault; the l30 timings are
  its two cases, not a race in the link.

## 15. The router opens a port, with the owner's yes (v8.9 draft; decision 89; the work order's item 13)
- **Why:** behind two hard routers (a symmetric one on either side) no direct path opens and the relay carries the pair
  (section 8b). A router that maps a port on request (PCP, NAT-PMP, UPnP IGD) turns its home into one any partner can
  reach directly. Decision 89: offered to the owner, never done by itself; the founder's own router is never asked
  (no router settings in the lab, ever): the lab tests it in the emulation only.
- **The owner's yes:** a node asks its router only when started with `--portmap on`; the app sets it after the owner
  says yes ("open a port automatically"), and keeps that answer. Without it not one packet goes to the gateway's port
  5351 or to the discovery address 239.255.255.250:1900. Beside the switch, the app shows written steps to forward a
  port by hand (section 8b).
- **What is asked:** the node's first socket's inside port, UDP, for a lease of 3600 s (never a mapping without an end),
  renewed at half its lease. In this order, the first that answers wins:
  1. **PCP** (RFC 6887): MAP to the default gateway's port 5351, with a 96-bit nonce kept per mapping and the suggested
     external port = the inside port. Tries at 0.25, 0.5, 1 and 2 s (3.75 s in all), then the next protocol.
  2. **NAT-PMP** (RFC 6886): a router that answers PCP with version 0 ("unsupported version") is asked again in
     NAT-PMP: opcode 0 (its external address), then opcode 1 (map UDP). The same tries.
  3. **UPnP IGD:** SSDP M-SEARCH for an Internet gateway device (multicast, 2 tries a second apart); the description's
     URL is accepted only on the gateway's own address (never another host: no request goes anywhere a reply names);
     GetExternalIPAddress, then AddPortMapping (WANIPConnection, else WANPPPConnection) with the lease; on a router
     that refuses a lease ("only permanent leases supported", error 725) the node does NOT map without an end: it takes
     no mapping and says so.
- **The answer becomes a candidate:** the external address and port, kind "mapped by the router", announced as the
  mapped candidates are (section 2). Like every candidate it is only an address to check: the sealed checks decide
  (S2); the router is trusted to forward, nothing more.
- **States:** OFF (no yes) -> ASKING -> MAPPED (external address and port, lease, the protocol, PCP's epoch) ->
  RENEWING at half the lease -> MAPPED; or NONE (no protocol answered, or an answer not usable) -> asked again after
  10 minutes and after any change of the node's own address (section 6).
- **Failure cases, each with its action:**
  - no answer from the gateway (most homes): NONE; no candidate; nothing else changes;
  - an error answer (NOT_AUTHORIZED, NO_RESOURCES, UPnP's 718 conflict ...): the next protocol, then NONE; a conflict on
    the suggested port: a port the router picks;
  - the external address is not public (100.64.0.0/10, RFC 1918, a second router behind the ISP's): the mapping is
    useless outside; it is deleted and no candidate made ("the router is behind another one");
  - the router restarted (PCP's epoch went back, NAT-PMP's seconds-since-start went back, or a renewal answered with
    another port): mapped again at once and the candidate replaced;
  - a renewal fails: the candidate withdrawn at once, NONE, asked again later; paths that used it are repaired as any
    path (section 6);
  - the node's own address changes: the old mapping deleted (best effort), a new one asked;
  - a clean stop: every mapping deleted (PCP and NAT-PMP with lease 0, UPnP DeletePortMapping); a crash: the lease ends
    it within 3600 s.
- **Invariants:** (P1) no packet to the gateway's 5351 or to 1900 without the owner's yes; (P2) every mapping has an end
  (a lease of at most 3600 s); (P3) a mapped candidate is used only after a sealed check; (P4) answers are taken only
  from the gateway's address and the protocol's port, and PCP's only with the mapping's nonce; (P5) a clean stop
  leaves no mapping; (P6) the lab's own router is never asked: the lab never starts a node with `--portmap on` outside
  the emulation.
- **The emulation (natbox):** a home's router may answer PCP, NAT-PMP or UPnP IGD (`--pmp pcp|natpmp|upnp|none`, and
  `--pmp-lease-only 0|1` for a router that only maps without an end, `--pmp-cgnat 1` for one behind another). A mapping
  it grants lets anything in to that port, as a forwarded port does.
- **Tests (test_portmap.py, then in the list):** PM1 PCP: a mapping, and a partner behind a symmetric router meets this
  home directly where without it the relay carried them; PM2 NAT-PMP after PCP's version error; PM3 UPnP IGD; PM4 no
  protocol: NONE, the relay as before, no retry before 10 minutes; PM5 the renewal at half the lease (the lease
  shortened by a test switch); PM6 the router restarts: mapped again; PM7 a clean stop deletes it; PM8 without the
  owner's yes not one packet to 5351 or 1900 (counted by the natbox); PM9 behind another router: no candidate; PM10 a
  router that maps only without an end: no mapping. Then the whole list again (section 9) before any device gets it.
- **The router's restart, seen at once (v9.3m; open item B.39; specified 17 Nov before its code).** Up to v9.3l a node
  learned that its router restarted (and lost the opened port) only at its next renewal, half the lease: 30 minutes with
  the default 3600 s. Meanwhile a relay member stayed announced at a port the router no longer opened (8d's block on
  the announced address), and partners knocked on a closed door. Two signals tell it sooner:
  - *The router's own notice.* A PCP server sends unsolicited ANNOUNCE responses after it restarts (RFC 6887 14.1.3)
    and a NAT-PMP gateway its public-address response after a restart or an address change (RFC 6886 3.2.1), both to
    the all-hosts group 224.0.0.1, port 5350 (and a PCP server may send them to a client's own port too).
  - *Our own STUN answer.* A restarted router has also lost its ordinary mappings: the first socket's next STUN answer
    (every 25 s) shows another outside address or port, and so does a new address from the ISP.
- **Listening (only with the owner's yes):** with `--portmap on`, and only then (P1 unchanged), a node opens a socket on
  UDP 5350 (shared: SO_REUSEADDR, the system's own PCP client may listen there too) and joins 224.0.0.1 on it. Joining
  the all-hosts group sends nothing on the wire (RFC 2236 6: 224.0.0.1 is never reported) and nothing goes to the
  router: listening asks nothing of it. In the emulation (natbox) the socket is on the node's own address and tells the
  emulated router once, framed as every packet there ("NB1" to 224.0.0.1:5350, nothing inside), where to deliver.
- **Messages taken (on that socket, or on the first socket from the gateway's port 5351):**

  | message | bytes | its fields |
  |---|---|---|
  | PCP ANNOUNCE (RFC 6887 7.2, 14.1) | 24 or more: version 2, R bit and opcode 0 (0x80), reserved, result (0 = SUCCESS), lifetime (4), epoch time (4), reserved (12) | the epoch |
  | NAT-PMP public-address response (RFC 6886 3.2) | 12: version 0, opcode 128, result (2: 0 = success), seconds since start of epoch (4), the external IPv4 (4) | the epoch, the external address |

  Anything else there is dropped and counted; the answers to our own requests go on as before (pm_parse).
- **What the node does:**
  - an announcement whose source is not the gateway's address and port 5351: dropped, counted `ann_bad`, nothing asked
    (RFC 6886 3.2.1's own rule: a second router on the network must not move us);
  - from the gateway: the epoch checked as every answer is (RFC 6887 8.5, RFC 6886 3.6: the router's clock went back
    means it restarted and lost its mappings); NAT-PMP's external address compared with the one held;
  - MAPPED (or renewing) and the router restarted or its external address changed: the renewal is asked after a random
    wait of 0 to 5 s (RFC 6887 14.1.3: the home's devices must not all ask at once), then as a renewal is (its tries;
    an answer with another port is "moved": the candidate replaced, 8d's trial again, RA-I2). Logged once:
    "PORTMAP the router restarted (its announcement): asked again in N s";
  - NONE and the router was never heard, or its epoch went back: asked again after the same random wait (the 10
    minutes cut short: the router is there now); any other announcement in NONE: counted only;
  - an announcement that shows no restart (the RFCs send up to ten, over about two minutes): counted `ann_ok` only;
  - at most one ask every 10 s from announcements (a LAN device that forges the gateway's address gets one renewal of
    our own mapping every 10 s at most, and the router's true answer changes nothing).
  - **The STUN rule:** while `--portmap on`, when the first socket's STUN-mapped address changes (not at the first
    answer): MAPPED: the renewal asked after the random 0-5 s; NONE: asked again after it. At most one ask a minute
    from it (a mapping that flaps must not become a stream of requests to the router).
- **States:** unchanged (section 15's OFF, ASKING, MAPPED, RENEWING, NONE); an announcement or the STUN rule only moves
  the next renewal (MAPPED) or the next ask (NONE) earlier. The status line PORTMAP gains `listen=5350|no ann_ok=
  ann_bad= ann_acted= stun_asks=` (before `why=`, which stays last).
- **Failure cases:**

  | case | what is seen | what the node does |
  |---|---|---|
  | the router restarts and announces | an ANNOUNCE (PCP) or a public-address response (NAT-PMP) with the epoch gone back | renewal asked within 0-5 s; mapped again (P5's port or another: "moved") |
  | the router restarts and announces nothing (most homes' UPnP routers; many PCP ones) | the STUN-mapped address changes at the next STUN (at most 25 s) | asked again within 0-5 s of it |
  | the router restarts, announces nothing, and keeps the same outside address and port for us | nothing | the renewal at half the lease, as before (named: the only case left late) |
  | an announcement from another address (a second router, a device on the LAN) | not the gateway's | dropped, counted (ann_bad) |
  | a forged announcement with the gateway's address | the epoch "went back" | one renewal of our own mapping, at most every 10 s; the router's answer decides |
  | the RFCs' repeated announcements | the epoch continuous after the first | counted only |
  | port 5350 cannot be opened (held exclusively by another program) | bind fails | said once; the STUN rule and the renewal remain |
  | the group cannot be joined | setsockopt fails | said once; announcements sent to our port still taken |
  | the STUN-mapped address flaps | a change more than once a minute | at most one ask a minute from it |
  | `--portmap off` (the lab's devices) | | no socket on 5350, no group joined, nothing changes (P7) |

- **Invariants:** **(P7)** without the owner's yes no socket listens on 5350 and no group is joined; **(P8)** an
  announcement is acted on only from the gateway's address and port 5351, and its only effect is our own mapping's
  renewal (or the ask in NONE), at most once every 10 s; **(P9)** the STUN rule asks at most once a minute. P1-P6 hold
  unchanged: no packet goes to the router that the owner did not allow.
- **Tests (test_portmap.py, with the default lease of 3600 s; natbox gains `--pmp-announce 1` (the restart announced to
  every listener: PCP's ANNOUNCE or NAT-PMP's response, five times over 4 s), `--reset-maps 1` (a restart also forgets
  every ordinary mapping) and `--pmp-announce-spoof 1` (one announcement with epoch 0 from another address of the home,
  127.H.0.99:5351, 10 s after the start)):** PM14 PCP, the router restarts 20 s after the start and announces: the
  renewal within 6 s of the restart (natbox's `pmp_granted` 2), the node's log says why; PM15 the same with NAT-PMP;
  PM16 a PCP router that announces nothing but forgets its table (`--reset-maps 1`, no port preserved): the STUN answer
  moves, the router asked again within 32 s of the restart; PM17 the forged announcement: `ann_bad` 1, nothing asked
  (natbox's `pmp_asked` unchanged); and PM8 again: without the owner's yes no listener reached natbox (`ann_members` 0).
- **As built (mt-node v9.3m, 17 Nov; tools\mt-link\patches\v93m-announce.py; the tests' half v93m-tests.py).** What the
  text above left open:
  - The socket on 5350 is opened at the first turn of the router's state machine (`pm_tick`, which runs only with
    `--portmap on`), once; a failure is said once and not tried again in that run. It is joined on `--bind`'s address
    when one is given, else on any. Its packets are read once a turn of the loop (up to 16), counted as the network's
    in the meter (link-path-spec 20, MT-I1), then judged: anything that is not one of the two announcements is
    `ann_bad`.
  - The emulation's socket is on the node's own address; it sends natbox "NB1" to 224.0.0.1:5350 with nothing inside
    at its opening and every 30 s after (natbox may have started again). That frame is the emulation's framing, not a
    packet of the real protocol, and is not metered.
  - On the first socket, a PCP packet whose second byte is 0x80 (R and opcode 0) and a NAT-PMP opcode-128 response
    that arrive while MAPPED or NONE are taken as announcements (a PCP server may unicast its ANNOUNCE; a NAT-PMP
    gateway's gratuitous response may reach the client's port); before, they were ignored.
  - "The router never heard" is the router's clock never seen (no answer ever carried an epoch: a UPnP router has
    none, so an announcement from a gateway that only spoke UPnP asks nothing while MAPPED, and asks once in NONE).
  - A NAT-PMP announcement from the gateway gives the outside address the next NAT-PMP mapping names (it is the
    gateway's own public-address response).
  - The wait is drawn from the node's own seed (0 to 5 s in milliseconds); an ask moves the renewal (MAPPED, only when
    none is under way) or the next ask (NONE) earlier, never later. The log line is "PORTMAP <why>: asked again in
    N s"; the reasons are "the router restarted (its announcement: its clock went back)", "the router's outside
    address changed (its announcement)", "the router announced itself", "our outside address moved (STUN): the
    router may have restarted".
  - The status line: `PORTMAP state= proto= ext= lease_left= sent= answers= maps= deletes= listen=5350|no ann_ok=
    ann_bad= ann_acted= stun_asks= why=` (`listen=5350` in the emulation too: the socket's job, not its port).
  - Selftest "PA": the two announcements read, a MAP answer, a request, an error result and cut ones refused; the
    gateway's address and port only; a restart asks again within 5 s, a continuous announcement and a second one
    within 10 s count only; NONE asks again; the STUN rule once a minute; nothing at all without the owner's yes.
  - Not built, named: UPnP's own notices (SSDP NOTIFY ssdp:alive with a new BOOTID.UPNP.ORG): a UPnP router is
    covered by the STUN rule only.

## 16. The birthday search for hard routers (v9.0 draft; section 8b's first measure; the work order's item 16)
- **Why:** on v8.8, 13 of the router matrix's 54 pairs stay on the relay once settled (round 253b's run: the paths
  after the first transfer, results of matrix-050141; the matrix's "via" column is read at the first "up", when the
  relay is often first: it said 18). They are exactly:
  - **10 pairs the search can open:** one side maps per destination (adm, symmetric) and the other maps once but filters
    by port (port-restricted, port-restricted-nh, r133, r133-hairpin, r133-hairpin-nolan): neither can guess the
    other's port;
  - **3 pairs it cannot:** both sides map per destination (adm+adm, adm+symmetric, symmetric+symmetric): the relay.
  Every pair with a full-cone or a restricted side settles direct already (the hard side's packet arrives, its source
  becomes a "seen" candidate, and the answer goes back by the same mapping).
- **Who is hard:** each node learns its own router's mapping from two STUN destinations (the same outside port for both:
  endpoint-independent, "easy"; different: "hard"). A node says so in its candidates (a flag). Two hard sides: no
  search (the odds are about 1 in 16,000 a probe pair): the relay.
- **The search (an easy side E, a hard side H): the easy side goes first** (round 276, before its run):
  1. E sends probes to random ports of H's public address (the address H's router showed the STUN server), each port
     once, paced at 1000 a second, 2048 of them (about 2 s). Almost all die at H's router (no mapping there yet), but
     each one opens E's own router's filter toward that one port of H's address. When all are out, E asks H to open
     (F_BS, on the session's reliable stream, through the relay).
  2. H opens 256 extra sockets, paced (16 every 10 ms), and from each sends one opener to E's endpoint: each makes one
     mapping on H's router, open to E's endpoint only.
  3. An opener from a port E has probed passes E's router (E's probe opened its filter for it): E sees a sealed packet
     from H's address and that port, a path back ("seen", section 4), and checks it; the check passes H's mapping (it is
     open to E's endpoint) and reaches that socket of H, which answers. E's echo of the opener reaches H on the same
     socket: a path for H too.
  4. Both check the new path as any path (section 4: sealed checks decide, S2). **A hit is an echo that came back on the
     very pair its packet went out on** (both ways proven). E answers a check on that pair and on its nominated path
     too (section 4), so an echo can also come by the relay: that proves only that the packet arrived, one way; the pair
     is then checked at once as any candidate, and the packet's number waits for its own echo (v9.0b: v9.0 took the
     relay's echo for a hit, marked the relay a direct kind and stayed on it, round 276).
  5. **The extra sockets (B3):** none closes while the openers go out (v9.0b: v9.0 ran an earlier attempt's timer and
     closed sockets being opened: 288-480 openers an attempt, round 276); 5 s after the last opener, every extra socket
     closes but those in use: the one a session's nominated path uses, and one the partner's traffic (its data and
     KEEPs, not its checks) came in on within the last 5 s (each side nominates its own path, section 4, so one or two
     stay; v9.1: v9.0b counted the partner's checks too, and its standby checks every 15 s kept a third open: round
     276b's list); then the same every 5 s. A closed
     socket's paths go with it (a nominated one too: the next tick chooses again). The status shows the open ones.
  - Probes and openers are sealed checks (section 4's form: only the partner can open one, and only its echo proves a
    path); nothing else is taken from them (B1).
  - **Why the easy side first:** on a router with round 133's quirk (the founder's own: a pair whose first packet came
    from outside eats every packet of ours on it for 5 s, and for 120 s once we tried; natbox's q133), openers that
    arrived first would mark exactly the ports a probe could hit, and the router would eat those probes: the search
    would never succeed against the founder's kind of router. With the probes first, each such pair is "ours" before
    an opener comes. On a router without the quirk either order works; this one works on both.
  - The odds: 256 mappings among ~64,000 ports and 2048 distinct probes: 1 - (1 - 256/64000)^2048 = 99.97%.
- **When:** the easy side starts after the ordinary checks have failed for 3 s, while the relay carries the session (no
  gap); the session moves to the direct path once it is valid.
- **When it ends (B5; v9.6e, round 364, decision 210):** the easy side's probing, the hard side's opening, and the easy
  side's 3-s wait before an attempt end only on a direct path proven both ways (section 2): a hit (step 4), or any valid
  direct path whose echo came back on its own pair. A direct path of ours that is valid one way only (its echoes all came
  by the relay) carries our direction at once (P-I7) and ends nothing: the partner may have no direct path at all. The
  log says so once an attempt ("valid one way only: the search goes on").
  - *Why (round 360's birthday on v9.6c: 2 runs in 10 failed one cell each, symmetric+r133 and symmetric+r133-hairpin;
    read in round 364 from those runs' own logs):* the hard side's first socket has a mapping of its own toward the easy
    side's endpoint (its ordinary checks and hellos to the easy side's mapped address make it), and one of the easy
    side's 2048 probes may land on that very port (about 2048 of 64,512 ports: some 3% a cell). On an easy router with
    round 133's quirk the hard side's packets had reached it first on that pair, so the probe is eaten there, yet it
    opens the filter (natbox: "the attempt opens the filter, eaten or not"): from then on the hard side's checks come in,
    while every packet of the easy side's on that pair dies in its own router (natbox's log of the easy home: eaten 49 by
    the end). The easy side's echoes reach the hard side by the relay (section 3: an echo also goes on the answerer's
    nominated path), so the hard side's path is valid one way; v9.0-v9.6d nominated it and, its nominated path being
    direct, logged "a direct path is valid: opening stops (0 openers)" the moment it was asked to open. The easy side's
    fresh door (section 17) cannot open a partner that maps per destination and port, and its later attempts would end
    the same way: its direction stayed on the relay for good (P-I2, P-I7). Against an adm partner the same race was
    mended by the fresh door (its check to the door leaves from the one mapping the door's check is sent to), which is
    why only the symmetric cells failed. With B5 the opening goes on and an opener from a probed port hits, as in any
    attempt: both directions direct. The hard side keeps sending on its first socket's path (the better kind), and the
    easy side's traffic keeps the hit's extra socket open (step 5).
  - The same rule holds the other way round: an easy side whose own path is valid one way probes on and asks the hard
    side to open, or starts an attempt after its 3 s.
  - *Named:* a pair once proven both ways stays so while that path stays valid (its later echoes may come by any way):
    a direction that dies later on it is section 6's repair, not a new search. A hard side older than v9.6e still stops
    at once: against it the easy side's direction stays on the relay (each attempt within B2's budget).
    *Why the other direction has no emulated case (round 439; open item G.27 (bt)):* an easy side's path is valid one way
    when its checks reach the hard side and the answers on that pair die, which needs the hard side's own router to eat its
    answers on a pair the easy side opened (round 133's quirk on the hard side). Every emulated hard router (adm, apdm) makes a
    mapping only at an inside packet, so the pair that made it is the hard side's own and is never eaten there; a pair the
    easy side opens toward that mapping from another of its sockets gets in only through address filtering (adm with adf),
    and then the easy side still holds the first pair, valid both ways, unless its own router eats that one too (its own
    quirk, B6's case). So the case needs two quirks at once on two kinds of router none of the matrix has; the rule's code is
    the one B5's tested direction runs (`direct_both`, both sides), and the selftest's BW reads it on both sides. Named, not
    tested.
- **The openers the easy side gives a path place (B6; mt-node v9.6t, round 437; open item B.55; specified before its code):**
  - *Found (round 434's FD6 on v9.6s and v9.6r):* against an easy router that lets anything in (eif) and has round 133's
    quirk, once the hard side's packets came first (its first socket's checks to the easy side's mapped address got in,
    so that pair is the partner's and the quirk eats ours on it), the search ran and the easy side's direction stayed on the
    relay in 9 of 9 such runs: 2048 probes out, the hard side's 256 openers out, four hits on the hard side's extra sockets,
    yet the easy side validated nothing (`v8 paths=48 valid=1 checks=256 echoes=1`, the one valid path the relay). By the
    code: every sealed packet's source is a path back ("seen", section 4), up to a session's 48 paths (`add_path`); with eif
    every opener gets in, about 248 of the 256 from ports the easy side never probed, so the list fills with pairs whose
    checks the quirk eats, in their order of arrival; the few openers from probed ports (about 8 expected: 256 x 2048 /
    64,512) come after the list is full, are never checked, and the hard side's hits (the easy side's echoes on exactly those
    pairs, which pass) end its opening (B5) while the easy side has nothing. Round 437's trace (the test-only `paths` line
    below, on a node with the test switch below) shows the list; if it shows another cause, this section is written again.
  - *The rule:* from the moment the easy side asks the partner to open (F_BS, step 1's end) until 10 s after (the openers'
    160 ms, B3's 5 s, the round trip), a sealed packet that comes on the first socket from the partner's mapped address (the IP
    of the address step 1 probes) from a port **not among the attempt's 2048 probed ports**, and that no path holds yet,
    takes no path place. It is answered as any check (section 4: an echo on its own pair and on the nominated path) and
    counted (the session line's `bs ... unprobed=N`). Every other packet as before: another address, the relay, the second
    door, the extra sockets, a packet before F_BS or after the window, a pair a path holds already.
  - *Why nothing is lost:* behind a router that filters by port (apdf: the matrix's port-restricted, r133) such a packet
    cannot come in at all; behind one that filters by address or not at all, without the quirk, an opener from a probed port
    works exactly as any other, and the search's odds (the 99.97% above) are the odds that an opener comes from a probed
    port; with the quirk only those work. So the openers from probed ports are the attempt's sure ones behind every router,
    and the others only fill the list and spend checks.
  - *Named:* the 48-path cap stays; a probed opener that finds 48 paths held for other reasons still has no place (not seen
    in any test); a partner whose openers leave from another IP than the one probed (two outside addresses) gets no B6 (its
    openers are as before).
  - *A test switch (named):* `MTL_TEST_BS_ANY_SEEN=1` with MTL_TEST: v9.6s's rule (every sender a path), the measure of B6.
  - *Diagnostics (a test command, link-spec 14's TEST-I1):* `paths NAME` (answered `?` without MTL_TEST) gives one line a
    path of that session: `PATH8 i sock=S addr=A prio=P valid=0|1 both=0|1 tries=N rx_age=S probed=1|0|-` (`probed` on the
    easy side for a first socket's path from the partner's mapped IP while its last attempt's probed ports are held, so the
    list can be read after the window; `-` otherwise).
  - **B6 as built and run (round 437, 27 Nov 2026; mt-node v9.6t, tools\mt-link\out\mt-node-v96t.exe, -Repro, SHA-256
    3CBB39F8B3AF03645A3B60AC8EA451F254DAF2F79B1569EC05FEDCBB960D8732; r437-node.py):** `bs_unprobed_of` (pure),
    `Session::bs_t_asked`, `bs_probed_sorted`, `bs_unprobed`, `paths_dump`, the receive path's check, `unprobed=`; the selftest's
    OQ. The trace (FD6 with MTL_TEST_BS_ANY_SEEN=1, v9.6s's rule, ten runs): in the 3 runs with the signature the easy side held
    48 paths, 43 of them the partner's and every one from an unprobed port (probed=0, none valid), and its direction stayed on
    the relay; in the 7 others the list was full too and held 1-4 probed paths, which went valid: the cause read before the run,
    the list filled by the eaten openers. With B6 (FD6 ten runs a cell, 20): every run direct both ways in 2.1-3.2 s, the easy
    side's list 9-21 paths, 1-13 of them probed and every one valid but one (a cell's 1 of 2), `unprobed=` 111-290, no fresh
    door tried. FD5 9 of 9 and
    test_birthday's BS0-BS4 (round 437's hold 3) unchanged.
- **Budget (it must never look like an attack):** per attempt at most 256 openers and 2048 probes, all to one partner's
  address; one attempt a minute per pair, five an hour.
- **Failure cases:** no hit (a router that gives ports in a range the probes miss, or that limits new mappings): the
  relay stays, another attempt after a minute; H's sockets cannot all be opened (a limit of the system): the search
  with fewer (the odds lower, said in the log); H refuses to open (its own budget, or sockets of an earlier attempt
  still held): E's probes were spent, the next attempt after a minute; the partner speaks no v9.0: no search (no flag);
  a probe or opener not sealed by the partner: dropped, counted (as any packet, S2); a probe that opens the hard side's
  first socket's own mapping toward E on an easy router with round 133's quirk (B5's why): the hard side's direction
  direct one way at once, the search goes on (B5) and an opener hits; an easy router that lets anything in, with round 133's
  quirk, the hard side's packets first (B6's why): the openers from unprobed ports get in and take no path place, those
  from probed ports are checked and hit (v9.0-v9.6s: the list filled with the eaten ones, the easy side's direction on the
  relay).
- **Invariants:** (B1) nothing is taken from an opener or a probe but a candidate (the sealed checks decide); a path
  is valid only by an echo on its own pair; (B2) the budget above, never more: 256 openers and 2048 probes an attempt;
  (B3) an extra socket not in use (step 5) lives at most 5 s after the last opener, and no path is left on a closed
  one; (B4) the relay carries the session until a direct path is valid; (B5, v9.6e) the search (the easy side's probing
  and its wait, the hard side's opening) ends only on a direct path proven both ways (section 2): a path valid one way
  carries our direction and never ends it; (B6, v9.6t) from an attempt's F_BS until 10 s after, the easy side gives no path
  place to a packet from the partner's mapped address on a port it did not probe in that attempt (it still answers it).
- **Tests (the emulation; tools\mt-link\test\test_birthday.py, each node given two STUN servers):** BS0 three pairs that
  settle direct without a search, each with a hard side (full-cone+symmetric, restricted+adm,
  port-restricted+port-restricted), still do, with no attempt; BS1 the 10 pairs above: direct after the search; BS2 the
  3 pairs of two hard sides: no search, the relay; BS3 the budget (each side's own counts: at most 256 openers and 2048
  probes an attempt); BS4 the extra sockets: none left 6 s after but those in use (step 5: at most two); BS5 (v9.6e, round
  364; run by test_birthday.py --bs5 since round 521, open item G.27 (br)) BS1's ten pairs with MTL_TEST=1 and MTL_TEST_BS_NEAR=128 in the
  environment (a test switch: the easy side's first 128 probes are the 128 ports above the hard side's mapped one, where a
  router that gives ports in order puts the hard side's first socket's mapping toward the easy side; the rest at random,
  2048 in all, B2): B5's race made likely, both sides direct; on v9.6d's rule (a diagnostic build of v9.6e's source with
  that one line as before) the easy side's direction stays on the relay. Then the whole router matrix
  with a second STUN server (the search on, as on every real node: the default --stun is Google's and a second one goes
  with it), the path each of its 54 cells settles on (test_matrix.py --stun2 --settle), and the list.

## 17. The direction a round-133 router eats: a fresh door, both sending at once (v9.1; open item B.32)
- **Measured (round 276b, the first matrix read on both sides):** after the search, 37 of the 54 pairs are direct both
  ways; 3 (two hard sides) stay on the relay both ways; **14 are direct one way only**: in each, one side's router has
  round 133's quirk, the partner's packet reached it first on the pair, and that router now eats every packet of ours
  on it ("eaten" in its log), so our direction stays on the relay. v8.8 and v8.9 had the same (26 of 54 pairs with a
  relayed direction then: their matrices read one side). The founder's own router is of this kind.
- **The quirk's rule, both ways:** a pair works in A's direction if A's packet left A's router before any packet of
  B's arrived there on that pair; and, when B's router has the quirk too, in B's direction only if B's left first
  there. So with the quirk on one side the order is enough; on both, only packets that cross (each sent before the
  other arrives: within one trip) open the pair both ways.
- **The signature (no guess about the router), per path:** a path of our first socket to a partner address P whose
  sealed packets reach us from P (the partner's checks: P is a "seen" path, its last packet in the last 2 s), our own
  checks to P tried 4 times or more over 3 s or more with no echo at all, and no direct path of ours valid. The
  partner sent to us from P, so its own filter lets us in: our packets die in our own router. (A path that a hard
  partner's other mapping makes: the same signature on that seen path.)
- **The rule:**
  1. *Who:* the side that shows the signature (A), if its router keeps one outside address (section 16's "easy"; or not
     measured), the partner said it takes fresh doors (F_FD, once a session: v9.1), and its budget allows (one try a
     minute, five an hour, a partner). **And (v9.6s, round 431; open item G.27 (bs); D5) the partner did not say that its
     router maps per destination** (its F_NAT "hard", section 16): against a symmetric partner a door cannot open (the
     failure table's row: its check to F' leaves from a new mapping, and F's check is filtered at its router), and against
     any hard partner section 16's search is the way (its easy side starts it; B5 keeps it on until both ways are proven).
     v9.1-v9.6r tried the door there too: one socket and one STUN request a try, five an hour, for nothing. Such a
     signature is said once a session (`FD NAME: ... the partner's router maps per destination: no fresh door`) and
     counted (`fd ... hard=N` in the session's line: the signatures left to the search). A partner that said nothing of its
     router (older than v9.0: no F_NAT) is tried as before.
  2. *Open:* A opens a fresh door F (an extra socket, section 16's pool and its rules: B3) and asks the STUN server
     from it: F's outside address F' (its router has never seen a packet of the partner's on any pair of F).
  3. *Tell:* A sends F_DOOR (stream 0, through the session's nominated path: the relay) with F' and the delay d it
     will wait: half the relay path's measured round trip.
  4. *Cross:* the partner B adds the path (first socket -> F') and checks it at once. A adds (F -> P) and checks it d
     after sending F_DOOR. Each check leaves its own router before the other's arrives there (when d is within one
     direct trip of the relay's one-way time): the pair is open both ways, whichever router has the quirk.
  5. *Then:* as any path: valid by an echo on its own pair (section 16's B1), A's direction off the relay at once
     (P-I7); F stays while a nominated path uses it or the partner's packets come in on it (section 16 step 5).
  - A try that finds no echo in 6 s leaves the relay as it was; the next try comes a minute later, at most five an hour.
- **Messages (stream 0, ignored by older nodes):** F_DOOR = 16: 4 bytes of F's outside IPv4 address, 2 of its port
  (network order), 2 of d in milliseconds. F_FD = 17: one byte, 1 ("I take fresh doors"), sent once a session when up.
- **Failure cases:**
  | case | what happens |
  |---|---|
  | no STUN answer from F within 2 s | the try ends, F closes by its timer (B3), the relay stays |
  | the partner is older (no F_FD) | no try: the relay stays in that direction, as before |
  | our router maps per destination (hard) | no try (F' would not be the address the partner sees): section 16 covers hard routers |
  | F_DOOR lost or late | B's check comes late: with the quirk on B's side the pair may die for B: B's own path (its direction already works) stays; the next try a minute later |
  | the estimate d wrong by more than one direct trip | with the quirk on both sides one direction dies on F's pair; the try fails; the next one a minute later |
  | both sides show the signature | each opens its own door: two tries, each with its own budget |
  | the partner maps per destination and port (symmetric) | its check to F' leaves from a new mapping, which F's router never saw, and F's check to P is filtered at the partner's router (P is open to our first socket's endpoint only): no echo in 6 s, the relay stays in that direction; section 16's search is the way (B5: the hard side opens on while our direction has no path; round 364). **v9.6s (D5): no try** (its F_NAT says hard) |
  | a fake F_DOOR (not from the partner) | impossible: stream 0 is sealed by the pair's keys (S2) |
- **Invariants:** (D1) a path through a fresh door is valid only by an echo on its own pair (section 16's B1); (D2) at
  most one try a minute and five an hour, a partner, each one socket and one STUN request; (D3) the relay carries the
  direction until a path is valid (B4); (D4) nothing changes for a pair that has no signature (the 37 direct pairs); (D5,
  v9.6s) no try toward a partner whose F_NAT said its router maps per destination.
- **Tests (tools\mt-link\test\test_freshdoor.py and the matrix read on both sides):**
  - FD1 the 6 pairs of a port-restricted side and an r133 side: both directions direct (the r133 side through its
    fresh door), the budget kept, the extra sockets as section 16 step 5; a run whose first packets came in the order
    that opens both routers shows no signature and asks no door (D4): it proves nothing of the door, so the pair runs
    again, at most 3 runs, until one comes by the door (17 Nov, round 300b: round 299 had 1 such run of 6);
  - FD2 the pairs of two r133 sides (and same:r133-hairpin-nolan), the emulated routers 20 ms apart (natbox's
    delay), each 10 times: direct both ways each time (the crossing is timing: it counts after ten passes); and the
    pair symmetric+r133-hairpin 10 times: direct both ways with no door needed (the symmetric side makes no try, the
    r133 side then shows no signature: D4), at most one try a side (17 Nov: the test had asked this pair for a door);
    for every FD2 pair the door is not asked: two r133 sides whose first packets happen to cross are direct with no
    signature (round 295: 1 run of 70); the runs that came by a door are counted and said (17 Nov, round 295b);
  - FD3 an older partner (v9.0b): no F_DOOR sent, the relay as before;
  - FD4 no STUN answer from the fresh door: the try ends in 2 s, the relay as before, the socket closed;
  - FD5 (v9.6s, D5) the pairs of a hard side and an r133 side (symmetric+r133, symmetric+r133-hairpin, adm+r133), each
    `--runs` times (ten: the timing part): both directions direct (by section 16's search), no fresh door tried by either
    side (`tries=0` on both); the signatures left to the search said (`hard=`, information); on v9.6r the measure: the tries
    a hard partner cost counted;
  - FD6 (round 434, D5 in a real process) the pairs of a hard side and an `r133-eif` side (eim, eif and round 133's quirk: a
    router that lets anything in and still eats ours on a pair the other side opened; not one of the matrix's), --runs each:
    no fresh door tried by either side; the easy side's signatures left to the search said (`hard=`); on v9.6r the measure;
    **restated in round 437 (B6):** in every run both directions direct (the easy side off the relay) within 30 s of up, no
    fresh door tried by either side, the transfer whole; the signature runs counted (information): the case is shown only when
    at least 3 of its 20 runs had the signature, else it is written "not shown" and run again; with MTL_TEST_BS_ANY_SEEN=1
    (`--any-seen`) the measure (the easy side's direction on the relay in the signature runs, as v9.6s); then test_birthday's
    BS0, BS1 and BS2 (the search's code touched), and FD5; **read again after its runs (round 437):** with B6 the signature
    does not come in this frame at all (0 of 20): it was made by the eaten openers' own paths (packets from them, no echo on
    them), which B6 no longer takes; so the case is shown by the measure in the same frame (`--any-seen`: the signature and the
    relay in 3 of 10, the list of 48 unprobed paths in each) beside B6's 20 of 20 direct, and FD6's rule on a B6 node is the
    directions' alone;
  - **As built and run (rounds 431 and 434, 27 Nov 2026; mt-node v9.6s, tools\mt-link\out\mt-node-v96s.exe; r431-node.py):**
    `fd_may_try` (pure), `Session::fd_hard_said`, `fd_hard_n` and its line in `fd_tick`, the session line's `hard=`; the
    selftest's IA. FD5 30 of 30 on v9.6s and 9 of 9 on v9.6r: no signature at all in that frame (its r133 routers filter by
    port, so the hard partner's packets never reach the easy side; the search hit within 0.1-0.2 s), hence no try on either
    version; FD1-FD4 15 of 15 on v9.6s. FD6 (results\r430-r449\r434): the signature in 7 of 20 runs on v9.6s, each left to the
    search (hard=1) with no door tried in all 20; in 2 of 6 on v9.6r, each costing a try that opened nothing (ok 0); in every
    signature run on both versions the easy side's direction stayed on the relay, the other direct, the transfer whole: D5
    saves a try that cannot work and changes no outcome. FD6's own rule (the signature and both ways direct in every run)
    was wrong: 0 of 20 by it; kept as the record, its rule to be restated with the limit below settled.
  - **Named, found by FD6 (round 434):** against such an easy router (eim, eif, the quirk), once the hard side's packets came
    first, section 16's search does not open the easy side's direction (7 of 7 such runs on v9.6s, 2 of 2 on v9.6r): the
    search ran (2048 probes, 256 openers, hits on the hard side's extra sockets) and the hard side's direction went direct, the
    easy side's stayed on the relay (B4: carried, nothing lost). Read, not traced: with eif every opener gets in, most from ports
    the easy side never probed, so those pairs are the partner's and the quirk eats the easy side's checks back to them; the
    search's "easy side first" (16) assumes a router that filters by port. Whether real routers behave so is NOT VERIFIED.
    Proposed, not built: the easy side checks back only openers from ports it probed (a design round of section 16).
    **Settled by section 16's B6 (round 437, mt-node v9.6t):** the openers from unprobed ports take no path place in the
    attempt's window; FD6's rule restated (below).
  - then the whole matrix read on both sides: 51 of 54 direct both ways (only the 3 pairs of two hard sides on the
    relay), and the whole list again.
- **FD1's bound (INV-49; plan 02's 02.11, written 17 Nov):** three runs a pair; at 8% a pair runs again by chance, so
  a pair fails by chance about once in 2,000 of its runs. When a night's batch runs FD1 more than 200 pair runs (the
  matrix grown), the bound goes to 4 (once in 25,000): test_freshdoor.py's bound is one constant.

## 18. IPv6 as the first contact (v9.4 draft; named v9.3 until 17 Nov 12:40, when the relay's queue had taken v9.3; the work order's item 17; section 12's "later")
- **Today (v8.5 to v9.2):** IPv6 is one more path inside a session that was first made over IPv4 (section 12). A pair
  must meet over IPv4 first: through the IPv4 DHT, and where the routers are hard, through a relay. So:
  - a device whose IPv4 is behind a carrier's translation (most mobile networks, DS-Lite, 464XLAT) and whose IPv6 is
    direct still needs a relay to begin, every time;
  - a network with IPv6 only (no IPv4 route to the DHT's nodes) never begins at all;
  - the relay's share (section 8b's target: under 3% of pairs) counts the first contact too.
- **The rule:** a node that has a global IPv6 address looks for its partner, and is found, over IPv6 as well as over
  IPv4, from the start. Whichever first message gets through first makes the session; the other paths join it as
  candidates (section 12). A node without IPv6 behaves exactly as before (V6-I3).
- **The DHT over IPv6 (BEP 32):**
  - a second DHT, on the IPv6 socket: its own node table, its own lookups, the same node id. Its messages are the
    IPv4 DHT's with BEP 32's fields: `nodes6` (38 bytes a node: id 20, address 16, port 2), `values` of 18 bytes
    (address 16, port 2), `want` ["n6"] in its queries;
  - its bootstrap: the same names, resolved for AAAA (again every 30 s while none resolves, then every 10 min; the
    names that have no AAAA are skipped, said once);
  - the pair's daily name is announced and looked up on both DHTs (section 3's rule: the names come from the pair's
    keys; nothing else is published). The signed items (BEP 44) travel on both the same way;
  - what a lookup finds over IPv6 is the partner's IPv6 socket (its address and port as the DHT's nodes saw them):
    a candidate, nothing more. The handshake proves the partner (Noise IK); a false address costs one packet.
- **The first message over IPv6:** the handshake's first message goes from the IPv6 socket to every IPv6 candidate,
  with section 4's pacing and section 8a's rule of who sends first. Both sides look each other up, so both send: each
  side's own packet opens its own firewall, the other's then gets in (as a port-restricted router, no translation).
  A session made over IPv6 sends its IPv4 candidates inside (CANDS), so IPv4 paths are checked too and the best one is
  nominated as always.
- **STUN over IPv6:** one request from the IPv6 socket to the STUN server's AAAA address (RFC 8489's
  XOR-MAPPED-ADDRESS, family 2). The answer's address:
  - equals one of the host's global addresses: nothing to do (the usual case);
  - differs (the home translates prefixes, NPTv6, or NAT66): a candidate of kind 7 ("mapped6") with that address and
    port, sent in F_CANDS6 and used like a host6 one; the host's own global addresses are then not announced (they
    are not what the outside sees);
  - no answer: the host's addresses as they are.
- **Inside the node:** remote IPv6 endpoints already have stand-in IPv4 addresses (240.0.0.0/8, section 12). The IPv6
  DHT's nodes get stand-ins from their own range (241.0.0.0/8, never routed, a table of its own of 8192: a lookup
  touches hundreds of nodes and must not push the pairs' stand-ins out), so the DHT's code is one for both families.
- **Privacy:** an IPv6 address is the device's own, not a home's shared one. It is shown to the DHT's nodes the
  device talks to (as the IPv4 one is) and stored under the pair's daily name, which only the pair can compute. The
  system's temporary address (RFC 8981) is the one used to send when the system has one. Named, for the privacy spec:
  the relay, when used, hides neither family's address from the partner or the relay.
- **Failure cases:**
  | case | what happens |
  |---|---|
  | no global IPv6 address | no IPv6 DHT, no IPv6 candidates: as v9.2 (V6-I3) |
  | the bootstrap names have no AAAA, or the IPv6 DHT does not answer | IPv4 only, as today; tried again every 10 min; said once in the log |
  | one side has IPv6, the other has none | the IPv6 announce is never found by the other; the IPv4 ways as today |
  | a firewall that lets nothing in | the first messages over IPv6 get no answer; the IPv4 ways go on; no faster retries than section 4's |
  | the IPv6 address changes before the session is up | announced again at once under the day's name; the old one fails its handshake and is dropped |
  | both DHTs find the partner | both first messages go; the first answered makes the session, the other is a candidate (no second session: one a pair, v8.4's rule) |
  | an IPv6 DHT full of false nodes (it is smaller) | candidates only; each costs one packet; the lookup is bounded as the IPv4 one (its node table 2000) |
  | NPTv6 with no STUN answer | the host's own addresses are announced; the outside sees others: no IPv6 path, the IPv4 ways go on (as a firewall that lets nothing in) |
- **Invariants:** V6-I4: with no IPv4 route at all (both sides), a pair that has IPv6 on both sides meets without a
  relay. V6-I5: nothing found on either DHT is trusted before the handshake. V6-I6: one session a pair whichever
  family answered first. V6-I3 stays: a node without IPv6 is v9.2 bit for bit on the wire.
- **Tests (tools\mt-link\test\test_ipv6first.py; fake_dht6.py: the emulation's DHT over IPv6; fw6net.py's firewall):**
  - F6-1 both sides IPv6 behind firewalls, their IPv4 cut off entirely (no IPv4 DHT, no relay): the pair meets over
    IPv6 alone, a transfer whole (V6-I4);
  - F6-2 both families on both sides, hard IPv4 routers (the matrix's relay pair), no relay anywhere: up over IPv6;
  - F6-3 one side has no IPv6: as today (the relay or the search), nothing changed in its packets (V6-I3);
  - F6-4 the IPv6 DHT silent (no AAAA): IPv4 as today, the retry line once;
  - F6-5 the IPv6 address changes before the session is up: found again within 30 s;
  - F6-6 a translated prefix (the emulated firewall rewrites the prefix; STUN6 says so): the mapped6 candidate
    nominated;
  - F6-7 both DHTs find the partner: one session (V6-I6);
  - and the list, the matrix and the timing runs again.
- **Not in v9.4 (named):** the measure on the real network (this PC has no global IPv6 today: the Mac and the friend
  to be asked); BEP 42's node-id rule for IPv6 (built in v9.6w, round 442: 18a); a relay reached over IPv6 (its reason in 18a,
  round 442).

### 18a. The DHT over IPv6, exactly (v9.4a, plan 02's 02.6; specified 18 Nov before its code)
- **States.** The IPv6 DHT exists only while the node has keys or a secret (`dht_on`), a global IPv6 address and its
  IPv6 socket (`host6_ok`, V6), and `--dht6-boot` is not `off`. It is then: RESOLVING (no bootstrap node yet), READY
  (a bootstrap node or a known node), and each Lookup of family 6 runs as the IPv4 ones (asked, answered, failed,
  done). A node without IPv6 never enters any of them (V6-I3).
- **The messages** are the IPv4 DHT's (BEP 5, BEP 43's `ro`, BEP 44), sent from the IPv6 socket, with BEP 32's fields:
  - a query of family 6 carries `want` inside its arguments, in the sorted place: `get_peers` is
    `d1:ad2:id20:<id>9:info_hash20:<target>4:wantl2:n6ee1:q9:get_peers2:roi1e1:t2:<tid>1:y1:qe`; BEP 44's `get` is
    `d1:ad2:id20:<id>6:target20:<target>4:wantl2:n6ee1:q3:get...`; `announce_peer` and `put` carry no `want` (their
    answers hold no nodes). A query of family 4 is byte for byte v9.3m's (V6-I3).
  - an answer's `nodes6` is a string of 38-byte entries: id (20), IPv6 address (16), port (2, network order); a
    `values` entry of family 6 is 18 bytes: address (16), port (2). In an answer to a family-6 query `nodes` (26-byte
    IPv4 entries) and 6-byte values are ignored; in an answer to a family-4 query `nodes6` and 18-byte values are.
    An entry with port 0, the unspecified address (::), a multicast one (ff00::/8) or an IPv4-mapped one
    (::ffff:0:0/96) is dropped.
  - the node id is the IPv4 DHT's (one id for both, BEP 32 allows it). **BEP 42 for IPv6 is not in v9.4 (a named
    shortcut):** a family-6 node is counted as BEP 42's unchecked ones are (as a private IPv4 address is): its values
    count as votes, and the lookup's `only42` rule never prefers among family-6 nodes. What a lookup finds is only a
    candidate (V6-I5): a false one costs one handshake packet.
  - **BEP 42 for IPv6 (mt-node v9.6w; round 442; open item B.42; specified before its code):** a family-6 node passes when
    the first 21 bits of its id are those of CRC32C of the first 8 bytes of its address masked with 01 03 07 0f 1f 3f 7f ff,
    the first byte's top 3 bits set to the id's last 3 bits (r) (BEP 42's IPv6 rule; the IPv4 rule's arithmetic on 64 bits,
    as libtorrent writes it); a unique local (fc00::/7), link-local (fe80::/10) or loopback (::1) address is not checked (as
    a private IPv4 one). It is judged where the IPv4 rule is: a known node's at a lookup's start, an answering node's from
    its real address (its stand-in's, `d6_raw`), a `nodes6` entry's; so family-6 values count as votes only from passing
    nodes and `only42` prefers among them, as for family 4. The DHT6 status line gains `pass42=` and `fail42=` (answers
    from nodes that pass and fail). BEP 42 gives vectors for IPv4 alone: the selftest's NEW line F42 checks the rule on the
    IPv4 vectors' arithmetic (the shared CRC32C), an id made for a global address passing, one bit of its first 21 changed
    failing, the last three bits' role, and the private ranges unchecked.
    *As built and run (round 442, 28 Nov 2026; mt-node v9.6w, tools\mt-link\out\mt-node-v96w.exe, -Repro, SHA-256
    ADFE75C25CD377557B9E362749481371EA3DA367D7926D45FE421EA60D22B468; r442-node.py):* `bep42_ok6`, `bep42_ok_d6`, the three places,
    `pass42=` and `fail42=`; the selftest's F42. F6-1 on v9.6w as before, its DHT6 line `pass42=44 fail42=0` (the fake IPv6 DHT
    sits on unique local addresses, unchecked). On the real IPv6 DHT not measured (this PC has none).
  - **A relay reached over IPv6 (named, round 442; open item B.42):** not built, with its reason: the relay's messages (8c's
    registrations, 8d's door, 19a's welcome and introduction) carry IPv4 addresses (4 bytes and a port) and every relay
    member is reached on its IPv4 first socket; a pair with an IPv6 path needs no relay (two global IPv6 addresses behind
    stateful firewalls meet by section 18's first contact, the case IPv6 removes), so the relay is the IPv4 pairs' and stays
    IPv4; a relay over IPv6 is a change of 8c's and 19a's wire for a pair that has no other way only when both ends lack a
    common family, which IPv4 then carries.
- **Stand-ins.** A DHT6 node is `241.k` (k 1..0xFFFFFE, 24 bits; `is_d6s`), its own table `d6eps` of at most 8,192
  (the least recently used out; an index by address and port, so a packet's sender is found in O(log n)); the
  partners' IPv6 endpoints keep `240.k` (`v6eps`, 4,096, section 12). `241.255.255.255` is never given: it names "an
  IPv6 sender we never asked" for the meter and is dropped at the door. The bootstrap and the known nodes are kept as
  addresses (16 + 2), and a lookup takes their stand-ins when it starts (an evicted stand-in is never sent to).
- **The receive rule on the IPv6 socket** (replaces v8.5's "every sender gets a 240"): a packet that starts with
  `MTL3` gets its sender's 240 stand-in (the pairs' table, even when the same address is also a DHT6 node: V6-I7); any
  other packet gets the sender's 241 stand-in only if the node has one for it (a DHT6 node it asked, or its STUN6
  server: 18b), else `241.255.255.255`. At the door: `MTL3` from a 240, a bencoded `d` from a 241 we gave (with
  `dht_on`), STUN from the STUN6 server (18b); everything else is dropped after it is counted (the meter, MT-I1, and
  `unasked=` in the IPV6 status line). A DHT answer is then taken only by its transaction id and only from the node
  it was asked of (as on IPv4).
- **The bootstrap:** `--dht6-boot LIST` (host:port or [IPv6]:port, comma separated; `off`: no IPv6 DHT), default the
  `--dht-boot` list's names. Resolved for AAAA (getaddrinfo AF_INET6, no IPv4-mapped answers) in the helper thread, as
  the IPv4 names (K8: the loop never waits on a name): again every 30 s while none resolves, every 10 min after one
  did (a later empty answer keeps the list it had). One log line when the count changes, the first time included:
  `DHT6 bootstrap: N of the names have an IPv6 address` (said once while it stays 0).
- **Both announces and both lookups.** Every partner session (not a partner by card: `dk` 0) announces and looks up
  the pair's names (the 3 names in turn, as the IPv4 lines of the loop: `announce6 ROLE#i` and `find6 ROLE#i`) on the
  IPv6 DHT with the IPv4 DHT's rhythm (announce 0.5 s apart, again in 600 s when up and not relayed, else 60 s; an
  announce that reached nobody again in 1 s for 5 tries, then 30 s; look up every 8 s while down, 3 s while
  repairing, 300 s when up), from the start and whether or not the IPv4 DHT has a node. A session reset or a repair
  sets both families' timers to now. What a family-6 lookup finds (240 stand-ins) goes to the session's candidates
  (`add_cands`, the same two-lookup vote), so the first message goes out of the IPv6 socket. The joiner's names by
  keys (v8.2) stay IPv4. The home record (7a) is put and got on the IPv6 DHT too, while the IPv4 DHT has a node
  (`home put6`, `home get6`; its body is the IPv4 home addresses, so it is useful only beside IPv4).
- **The status:** `DHT6 known=<n> boot=<n> lookups=<n> found=<n> answers=<n> resolves=<n>` (only on a node with
  IPv6); the IPV6 line gains `dht6_standins=<n> unasked=<n>`.
- **Failure cases (added to 18's table):**
  | case | what happens |
  |---|---|
  | the 241 table full (8,192) | the least recently used node out (a lookup in flight touches its nodes, so they stay); a lookup that names more nodes than fit loses its farthest |
  | a DHT message from an IPv6 sender we never asked | `241.255.255.255`: counted, dropped (as an unknown transaction id on IPv4) |
  | a `nodes6` or `values` string not a whole number of entries | the whole entries read, the rest ignored (as `nodes` on IPv4) |
  | a family-6 answer carrying `nodes` (IPv4) | ignored |
  | `--dht6-boot` names nothing with an IPv6 address | RESOLVING: the line once, again every 30 s; the IPv4 ways as today |
  | the IPv6 socket's send fails | `fail=` counted; the node is marked failed after 2 s as on IPv4 |
- **Invariants (added):** **V6-I7** an IPv6 DHT node never takes a 240 stand-in (the pairs' table) and a pair's
  endpoint never a 241 one; a packet's family-6 sender gets a 241 only if this node asked it. V6-I3 (a node without
  IPv6 is v9.3m bit for bit on the wire) holds because no family-6 code runs without `host6_ok`.
- **Tests:** tools\mt-link\test\test_ipv6first.py (F6-1, F6-3, F6-4, F6-5, F6-7; F6-1 and F6-5 with `--runs 10`),
  tools\mt-link\test\fake_dht6.py (three BEP 32 nodes on fw6net), the selftest's D6 (a `nodes6` of three entries to
  three 241 stand-ins, an 18-byte value to a 240, a 26-byte `nodes` entry ignored, the two tables apart, the door's
  rule, the query bytes of both families).
- **As built (18 Nov, mt-node v9.4a: tools\mt-link\out\mt-node-v94a.exe, patch tools\mt-link\patches\v94a-dht6.py):**
  as above. `Lookup` holds its family (`fam`, on its second line), `dht_start` and `dht_start_item` take it; the query
  builders are `dht_q_get_peers` and `dht_q_get` (the selftest checks their bytes); `v6_class` is the receive rule;
  `dht6_session_tick` the session's family-6 lines; `boot_resolve6` the helper thread's AAAA. Not built (named): BEP
  42 for IPv6; the joiner's keyed names on IPv6; the relay's own lookups and announces on IPv6 (8d stays IPv4: a relay
  over IPv6 is not in v9.4). Tests written, not run (the founder's order of 17 Nov: the code first, the tests at the
  end).
- **A live pair's stand-in is never pushed out (v9.5o; the audit of 19 Nov 2026, finding 14; specified 19 Nov before
  its code).**
  - *The fault (v8.5-v9.5n).* Every IPv6 packet that starts with `MTL3` got a 240 stand-in before any check, in one
    table of 4,096 whose least recently used entry went when it was full, live pairs included, and the path that named
    the evicted stand-in was not dropped: its sends failed (`fail=`). One host sending small `MTL3` packets from many
    ports cut every IPv6 pair of a member, against V6-I7's own words (the code's comment: "never pushes a pair's
    endpoint out").
  - *The rule.* The 240 table has two kinds of entries:
    - **held:** an endpoint this node chose (a partner's sealed F_CANDS6, a DHT6 lookup's answer for its partner, a
      checked card's field 11) or one a session took (a path: any `add_path`, which for a received packet happens only
      after its seal opened; this is where an `MTL3` sender's entry becomes held). At most 4,096; when full, the least
      recently used held entry that no session uses (its address, a path, a candidate) goes; when every one is in use,
      the new endpoint is refused (counted: `v6_refused=`) and nothing is pushed out;
    - **fresh:** an `MTL3` sender's entry made by the receive rule, not yet taken by a session. At most 1,024, in a
      pool of their own: the least recently used fresh entry goes (`v6_fresh_out=`), never a held one.
  - A packet's sender is found by an index by address and port (O(log n); it was a walk of the whole table a packet).
  - *Failure cases:*

    | case | what happens |
    |---|---|
    | one host sends `MTL3` packets from many ports (a flood of new endpoints) | each takes a fresh entry; the 1,025th pushes out the oldest fresh one; every held entry, so every live pair, stays |
    | a real new partner's first packet among the flood | its fresh entry may be pushed out before its handshake ends: its next packet takes a new one (named: the flood delays a newcomer, never cuts a pair) |
    | 4,096 held entries, a new one wanted | the least recently used held one no session uses goes; if all are in use, the new one is refused and counted |
    | a session's path ends while its stand-in is held | it stays held until a full table finds it unused |

  - *Invariant V6-I7 (completed):* an IPv6 DHT node never takes a 240 stand-in and a pair's endpoint never a 241 one;
    a packet's family-6 sender gets a 241 only if this node asked it; **and a stand-in that a session uses (its
    address, a path, a candidate) is never pushed out, whatever arrives.**
  - *Tests (written 19 Nov, NOT RUN: gathered for the end):* the selftest's V7 line (a held pair's stand-in kept
    through 5,000 fresh `MTL3` senders, the fresh pool at 1,024; a fresh one taken by a session's path kept too; a full
    held table gives up an unused entry, never a used one, else refuses); test_ipv6.py's NEW part `flood` (two nodes up
    over IPv6 on fw6net, a third process sending `MTL3`-prefixed packets from 6,000 IPv6 ports to one of them for 30 s:
    the pair stays up over IPv6 throughout, `fail=` does not rise, a transfer intact), run_list's `ipv6flood`.
  - *As built (v9.5o; tools\mt-link\patches\v95o-v6pin.py):* `V6Ep::held` and `use`; `v6_by_ep` (the index), `v6_lru`
    (the fresh pool's order), `v6_standin(ip, port, held)` (the receive rule asks for a fresh one), `v6_hold` (called by
    `add_path`), `v6_used` (the sessions' scan, through a hook set after `sessions`), `v6_clear_all`; the IPV6 line's
    `v6_fresh=`, `v6_fresh_out=` and `v6_refused=`; the selftest V7.

- **The directory's meeting points on the IPv6 DHT (round 974, 9 Dec 2026; directory-spec 5.1d; DESIGNED, NOT BUILT).**
  **(round 977)** Built behind `--dir-meet6` and `--dir-dialback6`, both off by default, not run (directory-spec 5.1e
  and 13.6b). With an option on, the receive rule above asks the directory first, for three cases only: a 21-byte
  "MTD3B" packet (a dial-back's `B`: taken, never past the door, never counted `unasked`); a packet from an address
  one of the directory's `Q`s waits on (its stand-in); a stranger's 1,200 bytes on a node that announces on this DHT
  now (a fresh stand-in, one a second a /64). Disjoint lookups of family 6 exist (`dht_start_disjoint`'s family; a
  `nodes6` entry belongs to the path that taught it; 1,200 nodes a disjoint lookup as on IPv4). Not built: (3)
  below, the source address of an answer. With both options off this section's rule is unchanged.
  The directory's design for its meeting points on this DHT asks three things of this section when it is built, none
  of them built or run: (1) disjoint lookups of family 6 (3 paths and the density check with an N estimated on this
  DHT alone), in a queue of their own beside the pairs' single-path lookups, which do not change; (2) one more case
  of the receive rule above, only on a node that announces at a meeting point on this DHT: a 1,200-byte packet whose
  first byte is neither `d` nor `M` from a sender never asked is handed to the directory as a `Q`'s trial, inside the
  directory's own bound, its sender given a fresh stand-in and never a held one (V6-I7 as completed); (3) a packet
  sent in answer to one that arrived on the IPv6 socket leaves from the address that one came to (no source is
  pinned today). V6-I3 stands: a node without IPv6 runs none of it.

### 18b. STUN over IPv6 and the mapped6 candidate, exactly (v9.4, plan 02's 02.7; specified 18 Nov before its code)
- **States.** STUN6 exists only on a node with IPv6 (V6-I3) and is: RESOLVING (the server's AAAA in the helper
  thread), NONE (no AAAA, or `--stun6 none`, or `--stun none` with no `--stun6`: said once, tried again every 10 min),
  ASKING (a request out, its answer awaited), KNOWN (the last answer said our own address: no mapped6) or MAPPED6
  (the last answer said another address: mapped6 held).
- **The server:** `--stun6 HOST:PORT | [IPv6]:PORT | none`; default the `--stun` name resolved for AAAA (getaddrinfo
  AF_INET6, no IPv4-mapped answers). It gets a 241 stand-in (18a's table: it is a server we ask), made again at every
  request.
- **The request** (RFC 8489 Binding, 20 bytes): `00 01 | 00 00 | 21 12 A4 42 | transaction id (12)`, the id from the
  system's random source (os_random: an off-path sender must not guess it: V6-I8), sent from the IPv6 socket at the
  start (once resolved), again 3, 6 and 9 s later while no answer came, then every 10 minutes (a change of the host's
  IPv6 address restarts the node: v8.5 reads it at the start). The node keeps the ids of its last 4 requests for 30 s.
- **The answer** is taken only from the STUN6 server's address and port (the door: 18a), only as a success response
  (`01 01`) with the magic cookie and the transaction id of a request we sent less than 30 s ago (the id then
  forgotten: a replay is not ours), and only by its XOR-MAPPED-ADDRESS (0x0020) of family 0x02: port = the field XOR
  0x2112, the 16 address bytes XOR (the magic cookie `21 12 A4 42` then the request's 12-byte transaction id). An
  attribute that runs past the message, family 0x01 (an IPv4 address for an IPv6 request), no XOR-MAPPED-ADDRESS:
  refused and counted (`stun6_bad`). Other attributes (SOFTWARE, MESSAGE-INTEGRITY, FINGERPRINT) are skipped by their
  lengths (padded to 4).
- **mapped6:** an answer whose address and port equal the host's own (host6, the IPv6 socket's port) clears mapped6;
  another one (not ::, multicast or IPv4-mapped) becomes mapped6 (log line `MAPPED6 [addr]:port`). While mapped6 is
  held, F_CANDS6 carries `kind 7 | IPv6 (16) | port (2)` alone: the host's own global address is not sent (the outside
  does not see it; 18). The frame's bound stays 2 entries, its generation rises at each change, so every partner gets
  it again at once (section 12's rule). A v9.4 receiver takes kind 7 as kind 6 (a path of priority 3); a v9.3m or
  older one takes kind 6 only: with a translating home and an old partner there is no IPv6 path, the IPv4 ways go on
  (named: the partner's next version fixes it).
- **The status:** the IPV6 line gains `mapped6=<[addr]:port or -> stun6_sent=<n> stun6_ok=<n> stun6_bad=<n>`.
- **Failure cases (added to 18's table):**
  | case | what happens |
  |---|---|
  | an answer from another address or port | dropped at the door (it is no 241 we gave, or a DHT6 node's: not STUN to it) |
  | an unknown or old transaction id, or a replay of one taken | `stun6_bad`; nothing changes |
  | family 0x01 to an IPv6 request | `stun6_bad`; nothing changes |
  | no answer at all | the host's own address announced (as today); the outside may see another: no IPv6 path then (as a firewall that lets nothing in), the IPv4 ways go on |
  | the server has no AAAA | NONE, said once; tried again every 10 min |
  | mapped6 changes (the home's prefix renumbered) | a new F_CANDS6 generation; the old path's checks fail and repair takes the new one (section 12) |
- **Invariants (added):** **V6-I8** a mapped6 candidate comes only from a STUN6 answer to our own request (its
  transaction id ours, at most 30 s old, from the server's address: S2's rule, nothing in the clear taken otherwise).
- **Tests:** test_ipv6first.py's F6-2 (both families, hard IPv4 routers, no relay anywhere: up over IPv6 within 30 s,
  20 MB whole) and F6-6 (side a behind fw6net's `--npt fd00:61::/48=fd00:91::/48`: its STUN6 answer says fd00:91::,
  mapped6 held, the partner nominates the IPv6 path; with a v9.3m partner no IPv6 path, the relay as today); the
  selftest's S6 (RFC 5769 section 2.3's sample IPv6 response decoded to 2001:db8:1234:5678:11:2233:4455:6677 port
  32853; family 0x01 refused; another transaction id refused; a 40 s old one refused).
- **As built (18 Nov, mt-node v9.4: tools\mt-link\out\mt-node-v94.exe, patch tools\mt-link\patches\v94-stun6.py):**
  as above; `stun6_tick` (in the loop beside the IPv4 STUN line), `stun6_send`, `stun6_decode` (pure: the selftest's),
  `stun6_take`, `stun6_is` (the door's test); cands6_now puts kind 7 alone while mapped6 is held; v8_cands6 takes 6 and
  7 and drops a bad address. The heading of section 18 keeps "v9.4 draft" until the whole verification passes. Tests
  written, not run.

## 19. Dial by card (plan 02's 02.15; specified 17 Nov from the plan revised with plans 03's and 04's changes and decisions 104, 107; built 17 Nov in mt-node v9.3j, its tests written and gathered for the end: "As built" below)
A node today talks only to partners written before it starts (--peers, one --seek line a partner, each with its local
maps). A head must reach a member it knows only by its card (plan 03 gives cards; plan 04's ring needs member-to-member
links), a member must accept a head it never met, and the directory's probes need a small unreliable message inside a
session. "03's change N" names plan 03's "Changes owed by plan 02" item N; "04's (x)" plan 04's.
- The card (tools\mt-dir\mt-card.h, "DNC1"): F_KEY (the device's Ed25519 key), F_LINK (its link static key, X25519,
  32 bytes), F_PROOF, F_SEQ, F_TIME, F_ADDRS (its public addresses: family, address, port: the STUN-mapped IPv4 and
  its port, its temporary IPv6 addresses; never a home address: 03's change 9), F_RELAY (its relay offer). The card's
  signature by F_KEY over "DNILE-CARD1" and its body binds F_LINK to the device: dialing the link key from a checked
  card is dialing that device. A card lives up to 3,600 s (mt-card.h's `TTL_MAX`, raised by plan 03's 03.7: 03's
  change 7).
- **Two identities (03's change 2; decision 104 (2)).** A member's card (field 6, its blocks; a kind-2 proof at
  `D_MIN_NET`) and an observer card (03.3's day identity: no field 6, a kind-2 proof at `D_OBS_NET`). Every session
  the node opens as a head or an observer uses the day identity's X25519 key (derived from the day key as 06.4 derives
  the device's link key); link partners and the member role keep the device key. Until that second static key is
  built, a named privacy shortcut: the day card carries the device's link key (a head's sessions are linkable by it).
- Control commands (the control port, 127.0.0.1 only, as today's status):
  `dial <path to a .card file> <remote port> [as <own .card file>]` -> `ok <127.0.1.x:port>` (the local address the
  caller connects to; the link carries it to the remote node's 127.0.0.1:<remote port>) or `err <reason>`; `as` names
  the card the node sends as its F_CARD (a head's observer card: 03.8), else the device's own;
  `dial <card> - [hint] [as <own card>]` -> `ok` or `err <reason>`: a short contact (below), no local address;
  `undial <device id hex>` -> `ok`;
  `dials` -> one line a dialed partner (id, state, path, the local address or `-` for a short contact, idle seconds),
  path being `direct`, `relayed` or `repathing` (03's change 10, below);
  `expect <key hex> <seconds>` -> `ok` (04's (a), below).
- The node, on `dial`: the card checked by mt-card's rules (signature, then the proof at the network's minimum kind and
  d, F_TIME within 24 h, not a key the trust file excludes); then the partner added at run time (its link key as a
  known peer for this session only: the peers file is not written); contact as section 14's partner cache does
  (F_ADDRS first, then relays: the card's F_RELAY holders through 02.4); the local map from a pool
  (127.0.1.1-127.0.1.254, one port a remote port). `dial`'s 20 s (the failure cases) stays as it is: plan 04's chains
  start every hop via head and move a hop direct between two steps once its link is up, so nothing waits on a dial
  (04's (c); plan 04's review, M8).
- **The proof check (03's change 6).** The network's minimums are mt-card.h's `D_KIND_NET`, `D_MIN_NET` (a member's
  card) and `D_OBS_NET` (an observer card), written by 03.3; they replace the first draft's named `--card-d 31`. A
  kind-2 proof is one Argon2id (64 MiB, ~40-120 ms: 03.3), so a key's proof is checked once and remembered (the
  directory's `proven` set, in-process: `<dir>\proven` with `--dir`, in memory without), at most 8 new proof checks a
  second, one at a time in one 64 MiB work area; the signature is checked before the proof; a card whose proof waits
  is neither used nor served. F_TIME within 24 h stands (DL1-DL8's cards are unaffected: 03's change 7).
- **Short contacts (03's change 3).** `dial <card> -` opens a datagram-only session: no map from the pool, outside
  DC-I4's 254, closed after 30 s idle, at most 16 at once (for a 17th the oldest idle one is closed, as 03.8's DIR-I29
  row says; none idle: `err full`). The directory uses them for a head's pings, the self-check (03.6), `WHO` and
  `SAMPLE`.
- **Hints (03's change 4).** `dial <card> - hint` accepts a card past its time to live, at most 30 days old (its other
  checks as any card's), for a datagram-only session; nothing but the directory's frames passes on it until the
  partner's fresh card checks (03.2's `dir.cache` asks for that card first).
- **The open member** (`--open`, off by default in the lab; the network's program turns it on): a handshake from a
  static key the node does not know is answered, but no data and no map is served until the initiator's first stream
  0 frame F_CARD = 19 (its card, at most 1,200 bytes) checks: the card's F_LINK equals the handshake's static key, its
  signature and proof hold (a member's card, or an observer card: an observer card reaches only `--open-ports` and the
  directory's datagrams), and its pool's limits hold. A stranger may reach only the ports `--open-ports` lists (the
  member's block port), never the lab's maps. Since v9.6n the list also changes on the control port (`open-ports LIST`,
  link-spec 15): every stranger's session takes each change at once, a removed port's streams closed, an added one reached
  with no reset.
- **Two pools of strangers (03's change 5; S-04's link half).** Directory strangers (datagram-only sessions): at most
  48 at once, 32 new a minute, 4 a network a minute. Serving strangers (`--open-ports`): at most 16 at once, 8 new a
  minute, 2 a network a minute. At most 8 strangers of one network at once. A full pool closes the stranger idle
  longest among those of the lowest age (days seen, given by the directory). A network is the /16 of an IPv4 address,
  the /48 of an IPv6 one, as the link sees it (03.2's NET). This replaces the first draft's one pool ("at most 8 new
  strangers a minute, 2 a /16 a minute"). The start values are 03.1's to fix (directory-spec 5's table).
- **Expected keys (04's (a); plan 04's review, m10; decision 107 (2)).** `expect <key hex> <seconds>`: for those
  seconds a handshake from that static key is not a stranger: it takes none of the stranger pools' places (the 48 and
  the 16 stay whole for strangers) nor their counts (8 new a minute, 2 a network a minute), and is still served only on
  its checked F_CARD. A bound of its own: at most 16 `expect` lines alive at once (a 17th answered `full`), each ending
  at its seconds. A chain member's block layer gives its node, at each CHAIN, the keys that
  will dial it (its lead and its warm key: `expect <key hex> 60`, chain-spec 4), so one bad head cannot spend a
  member's stranger budget with other networks' dials.
- **The door port (04's (b)).** A member in a chain lists its door port in `--open-ports` (or, since v9.6n, `open-ports`: link-spec 15): the listening port its
  HELLO_OK's "door" gives and a CHAIN's "port" names (chain-spec 4). Plan 04's row links arrive there; without it every
  hop to that member stays via head.
- **The sealed datagram:** a new MTL3 packet kind D (at most 1,200 bytes of payload, sealed like data, never
  retransmitted, never ordered) between two nodes that have a session (a short contact's or a hint's too). Its first
  byte names the user (1 = the directory). **The directory is inside mt-node (03's change 1; plan 03's review, m10):**
  when mt-node runs with `--dir`, user 1 is handed in-process to the directory's core (03.2); `--dgram 127.0.0.1:P`
  gives datagrams to and takes them from a local UDP port, for tests and other users.
- **The path (03's change 10).** Each session's path is `direct`, `relayed` or `repathing` (the link trying another
  path); `dials` shows it and the directory reads it in-process: a probe over a relayed or repathing session never
  accuses before the link has tried another path (03.6). No session between non-neighbours is needed for probing
  (plan 03 removed SWIM's PING_REQ).
- **The directory's share (03's change 8; DIR-I29).** A device's directory holds at most N_DIR = 96 sessions (03.1
  fixes N_DIR): 5 a swarm (up to 8 swarms), 3 sources a wanted block, up to 16 observers served, 1 self-check, 16
  short contacts; DC-I4's places and pools hold them.
- Failure cases:
  | case | what is seen | what the node does |
  |---|---|---|
  | the card's signature or proof fails, or its proof is below the network's minimum kind or d | `dial`, F_CARD | `err the card does not check`; nothing sent (a stranger: dropped, counted) |
  | F_TIME older than 24 h | `dial` | `err the card is old` (the caller fetches a newer one) |
  | a hint's card older than 30 days | `dial <card> - hint` | `err the card is old` |
  | the handshake's key is not F_LINK | the session | dropped; counted; the key excluded 10 min |
  | no address answers in 20 s, no relay | `dial` | `err not reached` after 20 s; the partner forgotten (v9.6a, 19c: a card that names no way in for this node, with no session of its key, is answered so at once) |
  | a stranger sends no F_CARD in 5 s, or data first | the session | dropped; counted; no reply to its next tries for 60 s |
  | a hint's session sends anything but the directory's frames before a fresh card | the session | not delivered; counted |
  | more new strangers than a pool's rate allows (32 or 8 a minute; 4 or 2 a network a minute) | handshakes | not answered (as "full"), counted; an expected key is not counted in the serving pool's rate |
  | a pool full (48 or 16 at once; 8 of one network) | a new stranger's card checks | the stranger idle longest among those of the lowest age closed, the new one served |
  | more than 8 new proof checks in a second | F_CARD, `dial` | the rest wait in order, unchecked and unserved |
  | a 17th short contact | `dial <card> -` | the oldest idle short contact closed; none idle: `err full` |
  | the pool of maps full (254) | `dial` | the dialed partner idle longest is undialed first; none idle: `err full` |
  | a datagram over 1,200 bytes | `--dgram`'s port, the directory | dropped, counted (never split) |
- Invariants: (DC-I1) a dialed partner's link key is its checked card's F_LINK before any packet goes to it; (DC-I2)
  a stranger's session (an expected key's too) carries no data and no map before its card checks, and a hint's
  session carries nothing but the directory's datagrams before the partner's fresh card checks; (DC-I3) every map is
  on 127/8 only; (DC-I4) at most 254 dialed partners, 16 short contacts and 64 open strangers at once (48 directory
  strangers, 16 serving), the idle ones closed after 10 minutes (short contacts after 30 s); (DC-I5) a datagram is
  never retransmitted, never over 1,200 bytes, never delivered to a port not given by --dgram, nor to anything but the
  in-process directory (03's change 1).
- Named shortcuts: the trust file's exclusions are read from the file the directory writes (plan 03, 03.2-03.3);
  until it exists, no exclusions. The day card's link key until the second static key is built (above). Tests set
  their own minimum kind and d by test switches (03.3 names them: `--dir-dmin`, `--dir-kind`); the first draft's
  `--card-d 31` is gone (03's change 6).
- Tests: plan 02's 02.15 (DL1-DL9, DL5b, DL9b; test_dial.py), then the whole list, the matrix and the timing runs.
- **As built (mt-node v9.3j, 17 Nov; tools\mt-link\patches\v93j-dial.py; the card check through tools\mt-dir\mt-card.h,
  whose kind 2 and minimums plan 03's 03.3 wrote first: decision 107 (1)).** What the text above left open, and how
  the code closes it; where the code is stricter, it says so.
  - **The bytes.** F_CARD (stream 0, type 19) = kind (1: bit 0 "datagrams only", a short contact; the other bits 0) |
    the dialer's card (DNC1, 1,200 bytes at most). **F_CARDANS** (stream 0, type 20, new) = one byte, the member's
    answer: 0 taken, 1 the card does not check, 2 full (a pool's rate). The **sealed datagram**: "MTL3" | 'D' | the
    receiver's index (4, LE) | counter (8, LE) | sealed(user (1) | payload, 1,200 bytes at most) | tag (16): the
    session's own keys and counter (one window with the 'T' packets), the 17-byte header as associated data, sent on
    the nominated path, never resent, never ordered. **--dgram's local packets** (both ways, 127.0.0.1 only):
    "DG1" | the partner's id (32: its device key, or its link key for a partner written before the start) | user (1) |
    payload; mt-node takes them only from the port --dgram names, and says its own port in its log ("DGRAM: ... taken
    from it at 127.0.0.1:Q").
  - **The node's own card.** `--card FILE` names the card a node sends as its F_CARD when `dial` has no `as` (re-read at
    every dial: the directory renews it). Named: until 03.2 puts the directory in mt-node, a file. A dial with neither
    is `err no card of ours to send`.
  - **Roles.** A dialer takes the role "dial>" + the first 8 bytes of its link key in hex; an open member answers with
    "open<" + its own. A key may hold both at one node (our dial to it, its dial to us: plan 04's member-to-member
    links); the responder takes the role the first message's payload names when that role is this key's (before:
    the first role found for the key). A key written in --peers is never dialed (`err that key is a partner already`).
  - **The first contact behind a router that lets only answers in (a gap of the text above; a named shortcut; REMOVED
    in v9.3k: section 19a below replaces it, and nothing of it is kept behind a switch).** The
    card's F_ADDRS are knocked at once (a full-cone or address-restricted member, or an open one, answers). A
    port-restricted member drops a stranger's first message, and no relay can carry it: a relay passes only a pair
    that names each other (8c), and the member does not know the dialer's key before its handshake. So both meet on
    the DHT under names made from the **member's** link key and the UTC day: dial names D_i and open names O_i =
    BLAKE2b-512("MTL3 dial|" or "MTL3 open|" | the member's link key | day (u32 LE) | i (1))[0..20], i = 0..2. A dial
    not answered in 2 s announces under D_i (0.5 s apart, again every 20 s while not up) and looks up O_i every 4 s; an
    `--open` member announces under O_i (every 10 minutes) and looks up D_i every 3 s (every fourth, yesterday's: two
    clocks around midnight), and knocks each address found with "MTL3O" (5 bytes, which every node ignores) from its
    first socket: at most 32 a lookup, an address at most every 2 s. Its router then lets the dialer's next first
    message in. **Named, a privacy shortcut:** whoever holds a member's card can list the addresses that dialed it
    today (get_peers on its D names); it ends when the directory carries a head's knock to the member over a session
    the member already has (plan 03's swarms: 03.5-03.8). **Named, a gap:** a pair that no direct path can join (two
    hard routers) is not reached by a dial (`err not reached`); once a session is up, the relays carry it like any
    pair's (both register then).
  - **The proof check.** A key's proven kind and d are remembered (in memory: 100,000 keys, the oldest out; a false
    proof remembered too, 4,096); a later card of the key at or under them costs no hash. Kind 2 runs on one worker
    thread with its own 64 MiB, one at a time, at most 8 new a second; kind 1 (one BLAKE2b) on the loop. A dial whose
    card waits answers when its proof is checked (within the dial's 20 s). The minimums: a card with field 6
    (a member's) needs `D_MIN_NET`, one without (an observer's) `D_OBS_NET`, both of kind `D_KIND_NET` (mt-card.h:
    2, 14 and 5, measured: directory-spec 3); the test switches `--dir-kind K` and `--dir-dmin N` (one d for both).
  - **`dial`'s answers.** "ok 127.0.1.x:PORT" (one x a dialed partner, the port the remote port; where 127.0.1.x
    cannot be bound, macOS without an alias, 127.0.0.1 and a free port: still DC-I3) once the session is up **and**
    F_CARDANS 0 came; "ok" for a short contact. "err the card does not check", "err the card is old", "err not
    reached" (20 s; "(no answer to our card)" when up but unanswered), "err our card was refused", "err full" (our
    places), "err full (the member's)" (its rate), "err no card of ours to send", "err that key is a partner already",
    "err that card is this node's own", "err no local address for the map" (a new partner whose map failed is not
    kept). A dialed partner's map accepts nothing before the member took our card (counted `map_early`). A second
    `dial` of a key already dialed adds its map; a fresh card ends a hint (below); a short contact dialed with a port
    becomes a dialed partner: the dialer sends its card again with kind 0 and waits for F_CARDANS, and the member
    (the same device and link key, the proof already proven) moves it from the directory pool to the serving pool, by
    that pool's rate and places (found reading the code before any test: tools\mt-link\patches\v93j-upgrade.py).
    **Named, with its reason (round 433; open item B.52 (e)):** the upgrade keeps the identity the short contact was made
    with. A node whose `--card` is another identity than the one its directory cores' short contacts carry (a lab node given
    an observer card of its device key, while its cores dial with its day card, directory-spec 3a.1) cannot turn such a short
    contact into a dialed partner: its dial sends a card of another device key on a link key the member already holds a
    session of, and the member refuses it as another device's (19c's table; directory-spec 10.10's run 3: "its card again does
    not check"). By design: one link key carries one identity at a member (one session a peer, directory-spec 3a.1's named
    limit), so no link key can speak for two devices at once, and the day card stays unlinkable to the device key (3a.1). The
    release never meets it: the profile gives `--card` the device's day card (release-profile-spec 4.2), the identity its
    cores' short contacts carry; the lab's tests do the same since round 384 (test_private.py's heads, test_friends.py).
    An open member's look for dialers (every 3 s) is said in its log only when it finds one.
  - **The two pools are judged at the card** (the pool is known only from F_CARD's kind byte): a pool's rate spent is
    answered F_CARDANS 2 and the session closed (the text's "not answered" holds for the handshake's own brake: at
    most 40 new stranger handshakes a minute, 6 a network a minute, 16 waiting for their card at once; beyond, not
    answered, counted `hs_rate`). An expected key passes both. A stranger's network is the address its first message
    came from (/16; a test switch MTL_TEST_NET4_BITS for natbox's homes, all in 127.0/16); one that came through a
    relay counts as the relay's (named; a first contact cannot today).
  - **The stranger's card.** Counted from its session's going up: no F_CARD in 5 s: dropped, its key not answered for
    60 s; not up in 20 s: dropped; a card waiting for its proof over 60 s: dropped. A card checked stays checked for
    the session's life (its rekeys and resets: the same static key); the dialer sends its card again after every
    handshake (a repeat is ignored). A partner by card (either way) never takes F_LOGREQ, F_LOG, F_SHAPE (our log and
    our emulated line are ours); a datagram-only stranger reaches no port (its F_OPEN closed).
  - **Idle.** A dialed partner and a serving stranger: no stream open and nothing used (a stream's data, a map's
    accept, a datagram) for 10 minutes (MTL_TEST_IDLE_S, a test switch); a short contact and a directory stranger:
    30 s. "None idle" for a 17th short contact or a full pool of maps: none unused for 1 s. A partner by card that
    says goodbye is forgotten at both ends (whoever needs it dials again).
  - **KEEP on the directory's sessions (v9.5c, 18 Nov; decision 114's G.5 (d); directory-spec 5a).** A datagram-only
    session (a short contact, a directory stranger) with no stream and nothing in flight sends its KEEP every 25 s, not
    every second, and is not repaired by the link on its own: no QUIET at 2 s of silence (40 s instead), DOWN after 60 s
    without a packet as before. SWIM's probes are its failure detector (87 bytes a second each way on each of N_DIR's 96
    sessions, ~8.4 kB/s, was most of DIR-I2's 12,500 B/s). Its test owed: a short contact idle for 70 s stays up with 2-3 KEEPs each way and no QUIET line.
  - **Hints.** A hint's session passes the directory's datagrams (user 1) only, both ways, until a fresh card of that
    key is dialed (`dial <fresh card> -`: the directory asks the partner for it first, 03.2).
  - **`expect`.** The key is the link key (matched at the handshake) or the device key (matched at the card); at most
    86,400 s; 16 lines alive (the 17th `full`).
  - **`dials`.** A first line "DIALS dialed= short= strangers dir=N/48 serving=N/16 expected= waiting= expect_lines=",
    then one line a partner by card: `<id> <state> <path> <local or -> <idle s> <kind>`; id the device key's hex (before
    a stranger's card: "link:" and its link key's); state dialing | card | up | in | waiting | closing; path direct |
    relayed | repathing ("-" before up); kind full | short | hint | in | in-dir | in-serving | in-expected. The status
    has a "DIAL ..." line of counters, and lists the first 16 partners by card in full.
  - **Never kept, never registered.** A partner by card is never written to the partner cache (a stranger's address
    is not kept); no relay registration for a short contact, nor for a stranger before its card. *(v9.3k, 19a: a
    partner by card is registered at its pair relay only, never at the node's other relays; an introduced stranger
    there before its card.)*
  - **Test switches (named):** `--dir-kind`, `--dir-dmin`, MTL_TEST_IDLE_S (the 10 minutes), MTL_TEST_MAP_POOL (the
    254: DL8 with four members, not 255), MTL_TEST_NET4_BITS (a network's bits), MTL_TEST_NO_FCARD (a dialer that
    sends no card: DL4).
  - **The tests as written (tools\mt-link\test\test_dial.py; the list's entry `dial`, about 7 minutes; NOT RUN: the
    founder's order of 17 Nov, every round's code first):** DL1 two port-restricted homes, kind-2 cards at d 3; DL2;
    DL3 (the head's F_CARD by `as` names another link key); DL4 (and a stranger with no card, then its next try within
    60 s); DL5 (the ninth refused "full": see the pools above); DL5b (32 of 40); DL6 (15 s); DL7 (a datagram dropped by
    the member's `testdrop` while sent, never later; a hint's gate and a fresh card); DL8 (a pool of 3); DL9; DL9b
    (two minutes: 8 a minute).
- **A stranger's first message needs mac2 (v9.3m; open item B.41; specified 17 Nov before its code).**
  - *The fault (v9.3j-v9.3l).* An `--open` member answered a stranger's 'J' as link-security-spec 9a.2 answers any
    'J' without load: message 2 at once, to the source and to every candidate in its payload, then its session's
    sealed hellos for up to 20 s while the card was awaited. The 'J''s source is not proven: anyone holding a key of
    its own (keys cost nothing; a card is needed only later) could make a member send about 100 times the bytes it
    asked for to someone else's address (a reflector). The cookie (9a) asked for mac2 only under load.
  - *The rule (decided, delegated, 17 Nov: 19a's ST-I2 for the direct way too).* A first message whose static key is a
    stranger's is answered only when its mac2 proves its source: QUIC's rule against amplification (RFC 9000 8.1),
    WireGuard's cookie (9a) always on for strangers. "A stranger's": a key that is not a partner by `--peers`, not a
    pairing joiner with its invite's proof, that this node would take as a dialer (`--open` or an expected key, the
    payload's role its dialer role, not excluded), or a key of a stranger's session that exists already (an introduced
    stranger waiting for its first message, 19a; a stranger whose card checked, at each of its later handshakes).
  - *What the member does, in order (nothing before the last step makes state; the X25519s are 9a's, as for any 'J'):*
    (1) mac1, as 9a.2 (wrong: dropped, no X25519); (2) under load, mac2 before any X25519, as 9a.2; (3) the first message
    opened (Noise IK's read: its static key); (4) a stranger's 'J' without mac2 for its source (the current or the
    previous cookie secret): a cookie reply 'C' (9a.1's 65 bytes, sealed to that 'J''s mac1), at most one a second to a
    source address (9a's limit; one table for every cookie reply), and nothing else: no message 2, no session, no
    count of the strangers' brake; a stranger's 'I' (no MACs: it cannot prove its address): dropped, counted;
    (5) with mac2: 19's brake and session as before; message 2 goes to the source only. **Rewritten 19 Nov (v9.5o;
    the audit of 19 Nov, finding 13: the old text took a stranger's payload candidates as paths, checked at section 4's
    pace, and so contradicted DC-I6):** a stranger's payload candidates, its later F_CANDS and F_CANDS6, and the second
    door its payload or hellos name are not taken at all; its paths are only the addresses its sealed packets came from,
    and such a path is checked only as far as the stranger's own packets from it go (below: "A stranger's paths").
  - *The stranger (a dialer, v8.8's initiator code unchanged):* its first 'J' carries zero mac2 (no cookie yet); the
    'C' that opens with its last mac1 gives the cookie (120 s), and its next 'J' goes at once with mac2. A dial costs one
    round trip more, once per 120 s per member. An old dialer (v9.3j-v9.3l) does the same (9a.3 is v8.8's).
  - *A partner by `--peers` is never asked for mac2 without load:* CK-I4 holds (no added trip for the device's own
    partners); its address is not proven either, but its key is one the owner wrote, and its own sessions are its
    owner's (named).
  - *Messages:* none new ('J', 'C' and their bytes are 9a.1's).
  - *Failure cases:*

    | case | what is seen | what the member does |
    |---|---|---|
    | a stranger's right-mac1 'J' from a forged source (B.41's attack) | no mac2 for that source | one 65-byte 'C' a second at most to that address (smaller than the 'J', 137 bytes and more); nothing else; no state |
    | the real stranger, first try | zero mac2 | a 'C'; its next 'J' (at once) carries mac2: answered |
    | the stranger's address changes between the 'C' and its next 'J' | mac2 wrong for the new address | one more 'C' |
    | a stranger's 'I' | no MACs | dropped, counted (an open member's dialers are v9.3j or later: they speak 'J') |
    | a stranger whose card checked starts a new handshake (rekey, a restart) | its 'J' | mac2 needed again: a 'C' when its cookie is older than 120 s (one trip, the old keys carry meanwhile) |
    | an introduced stranger (19a) | its session waits | its 'J' needs mac2 as any stranger's: the knock and the relay proved nothing about the source of this packet |
    | a flood of strangers' 'J's from real addresses that answer the 'C' | each pays a round trip and its X25519s | 19's brake (40 a minute, 6 a network, 16 waiting) counts only proven ones (a forged source can no longer spend it) |

  - *Invariants:* **(DC-I6)** no message of a first contact goes to a stranger's unproven address but a cookie reply
    smaller than the message it answers, at most one a second to an address; no session and no count of the brake exist
    for a stranger before its mac2 checked. CK-I1 to CK-I4 hold (CK-I4 for partners by `--peers`).
  - *Tests (tools\mt-link\test\test_forgedj.py; the list's `forgedj`; NOT RUN: gathered for the end; run once on v9.3l
    first, the test of the test, where FJ1 must fail):* FJ1 a dialer behind natbox `--spoof-src` (every packet out
    leaves from another address, what comes back is counted there and never delivered): for 20 s of its dial, that
    address gets only 'C's, at most one a second from the member's address, fewer bytes than the dialer sent the
    member, and the member makes no stranger's session (`in_ok` 0, `dials` empty, `st_cookie` up); FJ2 the same dial
    without the spoof: "ok", one 'C' before (the member's `st_cookie` 1 or more), an echo whole; FJ3 a partner by
    `--peers` of that member comes up with no cookie sent (`c_sent` 0: CK-I4).
  - *As built (mt-node v9.3m, 17 Nov; tools\mt-link\patches\v93m-strangers-j.py; the tests' half v93m-tests.py,
    test_forgedj.py).* mac2 is now read for every 'J' with a right mac1 (two keyed hashes; before, only under load);
    under load nothing changed. "A stranger's" is `dc_stranger_may` (19's own checks before its brake: the payload's
    role is the key's dialer role, not our own key, not excluded, `--open` or an expected key, not a partner by
    `--peers`) or a session of kind 3 (a stranger's) for the key's role. The gate (`st_j_gate`): not a stranger:
    answered as before; a stranger's 'J' with mac2: answered; without: `ck_send_cookie` (9a's reply, now one function
    for both uses, one table `ck_last_c` for its one-a-second limit) and nothing else; a stranger's 'I': dropped. The
    DIAL line gains `st_cookie=` (cookie replies to strangers), `st_cookie_rate=` (held back by the second's limit) and
    `st_i=` (strangers' 'I's dropped). Message 2 of a stranger's handshake goes to its source only (its candidates and
    its second door are taken, not sent to). Selftest "SJ": the gate's table, the second's limit, the 65-byte reply
    against the least 'J' taken (137), who is a stranger (open or closed, the payload's role, our own key, an expected
    key). The dialer side needed no change (v8.8's 'C' handling: the cookie kept 120 s, the next 'J' at once).
- **A stranger's paths (v9.5o; the audit of 19 Nov 2026, finding 13; specified 19 Nov before its code).**
  - *The fault (v9.3m-v9.5n).* After mac2, the stranger's payload candidates became paths (up to 48, both doors for
    private addresses), each checked at 0.5, 1, 2 and 4 s, then every 15 s for the session's life; its F_CANDS and
    F_CANDS6 did the same later, and a second door named in its payload or hellos took the session's KEEPs and hellos
    before any path was proven. Every open member sent sealed checks to addresses a stranger chose, its own home network
    included: a small amplifier, against DC-I6 (and step (5)'s own text allowed it).
  - *The rule.* For a stranger's session (kind 3: a key that dialed us by card or was introduced, 19 and 19a):
    (a) its candidates are never taken: not from its first message's payload, not from F_CANDS, not from F_CANDS6
    (counted, said once a session); (b) the second door it names (payload or hello) is not taken: its KEEPs, hellos and
    data go to its proven source or to a proven path only; (c) its paths are only the addresses its sealed packets came
    from (section 4's "seen", unchanged), and **a path that has not answered is checked only on credit:** each sealed
    packet from that pair gives one credit (two at most); a check while the path is unanswered spends one. So what the
    member sends to an address the stranger did not prove by answering is never more, in packets, than what came from
    it. A path that answered (its echo came back) is checked at section 4's pace as any other; when it lapses (30 s
    without an echo), it is back on credit.
  - *Unchanged, named:* the session follows its partner's latest proven source (the roaming of v6-v8: the partner
    itself, holding the session's keys, can move its own session's address; the KEEPs then go there for at most K1's
    60 s, one a second, or one every 25 s on an idle datagram-only session), as WireGuard's endpoint roaming.
  - *Partners by `--peers` and dialed partners (kinds 0, 1, 2):* unchanged (their candidates are their owners' or those
    of the cards the member chose to dial).
  - *Failure cases:*

    | case | what is seen | what the member does |
    |---|---|---|
    | a stranger lists 48 candidates (a victim's addresses) in its first message | kind 3 | none taken; counted (`dc_cands_refused`) |
    | the same in a later F_CANDS or F_CANDS6 | kind 3 | the same |
    | a stranger's payload or hello names a second door | kind 3 | not taken: nothing goes there |
    | a stranger forges the source of its sealed packets (it holds the keys) | a new pair | one path, checked at most once a packet that came from it; never every 15 s unanswered |
    | a real stranger behind a router whose first packets are eaten (round 133) | its checks from that pair keep coming | each one gives a credit: the member checks back as often as the stranger checks |
    | a stranger's path answers | its echo | a proven path: section 4's pace |

  - *Invariant DC-I6 (rewritten):* no message of a first contact goes to a stranger's unproven address but a cookie
    reply smaller than the message it answers, at most one a second to an address; no session and no count of the
    brake exist for a stranger before its mac2 checked; **and for the whole life of a stranger's session, the packets
    the member sends to an address that never answered it are never more than the sealed packets that came from that
    address; a stranger's candidates and second doors are never sent anything.**
  - *Tests (written 19 Nov, NOT RUN: gathered for the end):* the selftest's SP6 line (a stranger's session in memory:
    its candidates, F_CANDS and F_CANDS6 not taken; a path seen from its packet checked once, again only after the
    next packet; an answered path checked at section 4's pace; a partner's candidates still taken); test_forgedj.py's
    NEW FJ4 (a dialer whose own candidates, by the test switch `MTL_TEST_CANDS_EXTRA` (named; with MTL_TEST: `ip:port,...`
    added to this node's candidates), point at a sink listening on 127.0.0.x: the sink gets nothing from the member in
    60 s; the dial "ok" and an echo whole).
  - *As built (v9.5o; tools\mt-link\patches\v95o-strangerpaths.py):* `Path8::cred`; `add_path` gives a stranger's new
    path credit 0; the sealed receive adds one (two at most); `v8_tick` skips an unanswered path without credit and
    spends one at its check; `v8_cands` and `v8_cands6` refuse a stranger's (`n_cands_refused`, said once); the second
    door of a stranger's payload and hellos not taken; `cands_refused=` on the session's line; the test switch; the
    selftest SP6.

### 19a. Strangers through the member's relays (v9.3k; open item B.40; specified 17 Nov before its code; built in mt-node v9.3k, its tests written and gathered for the end)
- **The gap (B.40).** A stranger (a head, an observer) holding a member's card knocks at the card's F_ADDRS. A member
  behind a router that lets only answers in (port-restricted: most homes) drops that first message; no relay could
  carry it (8c: a relay passes only a pair that names each other, and the member does not know the dialer's key before
  its handshake); two hard routers could not be dialed at all. v9.3j filled the first part with meeting names on the
  public DHT made from the member's link key: anyone holding the member's card could list the addresses that dialed
  it that day (heads, users' devices). That must not ship.
- **The idea.** The member's own relays (8d's picked six) are its front door for strangers. An open member registers
  at them with "strangers welcome"; its card names the best four of them with their keys (field 17); a stranger asks
  one of them, sealed, to introduce it; the relay, which would carry that pair anyway if no direct path exists (8's
  D2 trade, unchanged), tells the member the stranger's key and address, sealed; the member knocks that address once
  (its router then lets the stranger's first message in) and registers the pair at that relay; so does the stranger.
  The pair goes direct where the routers allow it (the knock is all the relay did), and is carried by that relay where
  they do not (two hard routers). This is libp2p's circuit-relay reservation with DCUtR's hole punch, on 8c's
  registrations and 8d's door instead of a stream protocol.
- **Who sees what.** The relay that introduces: the stranger's link key and public address, the member's id and
  public address (what it sees of any pair it carries). Nobody else learns of the dial from the link: nothing of it
  goes to the DHT, to another relay (the stranger asks the card's relays one at a time and stops at the first that
  introduces), nor to either end's other partners. On the wire the request hides the member's id (sealed to the
  relay). Named, what an observer of a line still sees: the stranger's link key and the relay's address in the clear
  (as in every 8c registration), so an observer of the stranger's own line learns that it asked that relay (a relay
  serves many members); and once the relay carries the pair, 8c's registrations and forwarding headers name both ids
  in the clear on each end's line to the relay (8c's form, unchanged; sealing them is a later version's).
- **B.40's record (round 439; open item B.40 closed):** its tests ran since: test_strangers ST1-ST8 (ST8 ten passes in rounds
  360 and 387, ST9 and ST9b in rounds 432 and 435), test_dial DL1-DL10 (DL1's first contact through the member's relay since
  v9.3k; run again in rounds 385 and 392), field 17
  in a published card and at every head (test_dirnet's N1b, 50 of 50 in rounds 357, 360 and 375). The two observer facts
  above stay named, with their reason: the stranger's link key and the relay's address are what any packet to a relay shows
  (its address is the card's, public by design; a relay serves many members, so asking it says little); the ids in 8c's
  registrations and forwarding headers are the two link keys (not the device keys, never an address), and sealing them needs
  a session of each end with the relay under the relay's key (8d's) carrying every registration and every forwarded header:
  a change of 8c's wire that every relay and every member must speak at once (an older relay would drop what it cannot
  read), so it goes with the next change of the relay's wire, as its first item. Until then an observer of a member's own
  line who also sees its relay's traffic learns which link keys that member talks to through it.
- **The card's field 17, "the strangers' relays"** (directory-spec 4a; mt-card.h `F_SRELAYS`; 16 is plan 03.8's line field): up to 4 entries of:
  family (1: 4 or 6), address (4 or 16), port (2), the relay's link key (32). A card with every field at its largest is
  1,190 bytes with four IPv6 entries (inside the 1,200). The member's node gives the field's value through its control
  port (`srelays`: `SRELAYS <n> <hex>`, the hex empty when no relay holds its welcome); the card's maker puts it in
  (`mt-card make ... srelays=HEX`). Named: mt-block's own card writer does not ask for it yet (a change in
  tools\mt-block, the block layer's), and the directory inside mt-node (03.2) will write it itself.
- **The keys.** Kp = BLAKE2b-256 keyed with X25519(the client's link key, the relay's link key) over "MTR3 seal": the
  shared secret of 8c's MAC (the relay's cache of 8d's door holds it). The seals are XChaCha20-Poly1305
  (Monocypher's `crypto_aead_lock`), a random 24-byte nonce, the associated data named in the table. MAC, mac1, mac2
  and the cookie reply are 8d's door's, over the bytes named.
- **Messages** (UDP payloads; numbers little-endian; addresses as 8c's: IPv4 (4) and port (2) in network order):

  | message | from, to | bytes, in order | size |
  |---|---|---|---|
  | key answer 'k' (8d) | relay, anyone | flags bit 2 (new): "this relay holds welcomes and introduces strangers" | 38 |
  | welcome 'W' | member, relay | "MTR3" 'W' \| the member's link key (32) \| time (8, unix ms) \| flags (1: bit 0 "strangers welcome"; 0 withdraws) \| MAC (16, over the first 46) \| mac1 (16, over the first 62) \| mac2 (16, over the first 78; zeros without a cookie) | 94 |
  | welcome's answer 'w' | relay, member | "MTR3" 'w' \| nonce (24) \| sealed: the member's address as the relay sees it (6) \| held (1: 1 held, 0 the table is full) \| the W's time (8) \| tag (16); associated data "MTR3w" | 60 |
  | stranger's ask 'S' | stranger, relay | "MTR3" 'S' \| the stranger's link key (32) \| nonce (24) \| sealed: the member's id (16: key_id of its link key) \| time (8, unix ms) \| flags (1: bit 0 "datagrams only: no carrying", a short contact) \| tag (16); associated data the first 37 bytes \| mac1 (16, over the first 102) \| mac2 (16, over the first 118: always needed) | 134 |
  | its answer 's' | relay, stranger | "MTR3" 's' \| nonce (24) \| sealed: status (1: 0 introduced, 1 the member is not here, 2 full: a rate) \| the S's time (8) \| the member's address as the relay sees it (6; zeros unless 0) \| the stranger's address as the relay sees it (6) \| tag (16); associated data "MTR3s" | 66 |
  | introduction 'i' | relay, member | "MTR3" 'i' \| nonce (24) \| sealed: the stranger's link key (32) \| its address as the relay sees it (6) \| the S's flags (1) \| stamp (8: the relay's unix ms, strictly rising in its run) \| tag (16); associated data "MTR3i" | 92 |
  | cookie reply 'c' (8d) | relay, client | as 8d's, its associated data the W's or the S's mac1 | 61 |

- **The relay** (every node whose offer is on, in every state but OFF: RM1; 02.9's FULL is OFF):
  - 'W', in this order, nothing before step 6 writing state: (1) 94 bytes; (2) counted in the door's second (load);
    (3) the time within 120 s and newer than this key's last W (read only); (4) mac1 (a wrong one: dropped, no
    X25519); (5) under load, mac2 for its source, else a cookie reply; (6) the MAC (the cached X25519, else one,
    counted); (7) the key's last time kept; a W from an address never sent to proves the relay as an 'R' does (8d);
    flags bit 0: the welcome kept as {the member's id, its address, its key, the time}, else removed; (8) 'w' sealed
    to the member: held 1, or 0 when 4,096 welcomes fresh within 90 s are held already. A welcome is fresh 60 s
    (the member renews it every 15 s); one quiet 90 s is dropped.
  - 'S': (1) 134 bytes; (2) counted; (3) mac1; (4) mac2 for its source, **always** (load or not: a cookie reply
    otherwise, at most one a second to a source, and nothing else): an introduction makes a third device send to the
    stranger's address, so that address is proven first (QUIC's rule against amplification, RFC 9000 8.1); (5) the
    seal opened with Kp (the cached X25519, else one, counted; kept in the cache only once it opened); (6) its time
    within 120 s and newer than this (stranger, member) pair's last; (7) the member's welcome held and fresh, else
    's' 1; (8) the member's rates: at most 40 introductions a minute, 6 a minute from one network (/16 of the
    stranger's address as seen; new strangers counted: "As built" below), else 's' 2; (9) 'i' to the welcome's
    address, then 's' 0 to the stranger. Carrying
    stays 8c's: the relay passes the pair only once both registered naming each other (R-I2).
- **The member** (`--open`, keys): to each of its picked six (8d) whose 'k' says bit 2: a W with every round of its
  registrations (every 15 s to a live relay, 5 s otherwise), with mac2 while it holds that relay's cookie. A 'w' that
  opens with Kp and names one of its last two W times: that relay holds its welcome (or does not) from now.
  `srelays` lists, in 8d's rank, the first four whose 'w' said "held" in the last 45 s. An 'i' is taken only from a
  relay it knows the key of, only if it opens with that relay's Kp, its stamp within 120 s of our clock and above the
  last stamp taken from that relay; then the stranger is judged as a stranger's handshake is (19's brake: `--open` or
  an expected key, not excluded, not a partner by --peers, 40 a minute, 6 a network a minute, 16 waiting); a
  stranger's session is made for its key (the state "waiting", no address: its handshake decides, its card after it,
  DC-I2 unchanged) with its pair relay, or the one it has gets this pair relay; then one knock, "MTL3O" (5 bytes,
  ignored by every node) from the first socket to the stranger's address as the relay saw it (at most once every 2 s
  an address; never toward our own public IP: v8.0i's hairpin rule, the relay carries that pair), and its
  registration naming the stranger at that relay (none for a short contact).
- **The stranger** (a dialer, `dial` with a port or `-`): F_ADDRS at once as before; then, the session not up 1 s
  after the dial (or repairing for 2 s), the card's field 17 in its order, one relay at a time (an entry whose key is
  ours or the member's is skipped): a relay from a card is kept apart from the node's own relays (never used for its
  other partners, never in its relay cache, never in 8d's rank); an 'S' to it every 1 s (its first one usually earns a
  cookie reply, and the next goes at once with mac2); no 's' 0 in 3 s, or an 's' 1 or 2: the next entry; after the
  last: none (the dial ends "err not reached" at its 20 s). An 's' that opens with Kp and names one of its last four S
  times, status 0: introduced: the member's address as the relay saw it becomes a candidate (one first message at
  once), that relay is the pair's, the stranger registers the pair there (none for a short contact), and an 'S' goes
  again every 2 s while the session is not up (each gives a new knock at the member). A partner by card uses its pair
  relay only: its registrations, its first messages and hellos through a relay, its relay paths (v81's rule) all go
  to that relay and to no other.
- **States, the dialer's** (the `dials` line's path stays as 19's): WAIT (from the dial; F_ADDRS) -> ASK i (the card's
  i-th relay asked) -> DONE (introduced by relay i: its pair relay) or NONE (no entry left, or the card has none). From
  DONE, repairing 2 s: the pair relay asked again; its 's' 1: ASK from the next entry. **The member's**: as 19's
  stranger (waiting, in), with or without a pair relay.
- **Removed, not kept behind a switch:** the DHT meeting point (the dial and open names, the member's announce and
  lookups, the dialer's announce and lookups). Nothing in the lab depends on it (only test_dial.py's DL1 dialed
  through it, and DL1 now goes through the member's relay), and a switch would keep the leak one flag away from any
  member.
- **Old and new together:** a v9.3j dialer and a v9.3k member: F_ADDRS only (the member no longer looks for dialers on
  the DHT); a v9.3k dialer and a v9.3j member: no field 17 on its card: F_ADDRS only; a v9.3j relay: no bit 2: never
  sent a W, never on a card. Named: a port-restricted member is dialed only when both ends are v9.3k or later.
- **Failure cases:**

  | case | what is seen | what happens |
  |---|---|---|
  | the member's card has no field 17 (no relay holds its welcome yet, an old card maker, an old member) | the dial | F_ADDRS only: an open, full-cone or address-restricted member answers; a port-restricted one: `err not reached` at 20 s |
  | the card's relay is gone, silent or unreachable from the stranger | no 's' in 3 s | the next entry |
  | the relay no longer holds the member's welcome (it restarted, the member moved) | 's' 1 | the next entry |
  | the member's or the stranger's network's rate at the relay spent | 's' 2 | the next entry (the member's own brake may still refuse it: "err not reached") |
  | random or forged 'S' | mac1 wrong | dropped for one keyed hash, no X25519, counted |
  | a right-mac1 'S' from a forged source (the relay's key is public) | no mac2 for that source | a 61-byte cookie reply (less than the 134 received), nothing else: no introduction, no X25519 |
  | an 'S' sealed with another key, or changed | the seal does not open | dropped, counted; nothing kept |
  | an 'S' replayed | its time not newer than the pair's last | dropped, counted |
  | an 'i' from anyone but a relay the member registered with, or changed | not from a known relay, or the seal does not open | dropped, counted; no knock, no session |
  | an 'i' replayed | its stamp not above the last | dropped, counted |
  | a hostile relay (it holds the shared key) | 'i's at will | bounded by the member's brake (40 a minute, 6 a network a minute, 16 waiting) and the knock's rule (5 bytes, an address every 2 s): nothing amplified, no data served (DC-I2) |
  | the stranger and the member behind one router (the relay sees one public IP) | the introduction | no knock toward our own public IP; the relay carries the pair |
  | two hard routers (a new port a destination) | the knock opens a port the stranger does not use | both registered at the pair relay: it carries the pair (8c, its ceiling 8d's) |
  | a short contact (flags bit 0) | the introduction | the knock; no registration at either end: no carrying (19's rule) |
  | the stranger's address changes after the introduction | its first messages come from a port the knock did not open | its next 'S' (2 s) gives a new introduction and a new knock |
  | the member restarts | its welcomes again within 5 s | the stranger's repair asks the pair relay again: 's' 1 until the welcome is back, then 0 |
  | the relay's table full (4,096 fresh welcomes) | 'w' held 0 | that relay is not put on the card |
  | a 'w' or an 's' forged or changed | the seal does not open | ignored, counted |
  | the member's clock and the relay's more than 120 s apart | every 'i' too old | none taken (counted `i_old`): the member is reached only by F_ADDRS until a clock is set (as a card's own 120 s, directory-spec 4a) |

- **Invariants:**
  - **ST-I1** no third party but the relay that introduced them learns from the link that a stranger dialed a member:
    nothing of a dial goes to the DHT, to another relay, or to either end's other partners; the request names the
    member only inside its seal to that relay; a stranger asks the card's relays one at a time and stops at the first
    that introduces it.
  - **ST-I2** a relay introduces only a stranger whose address mac2 proved (load or not); no message of this section
    goes to an unproven address with more bytes than it answers, and nothing makes a third device send to an
    unproven address.
  - **ST-I3** a member acts on an introduction only when it opened with the Kp of a relay it registered its welcome
    with, fresh and with a rising stamp; it then sends the stranger's address at most one 5-byte knock every 2 s,
    and nothing else before the stranger's own handshake.
  - **ST-I4** an introduction never serves anything: the stranger's session carries no data and no map before its card
    checks (DC-I2), and the member's brake counts it as a stranger's handshake.
  - **ST-I5** a partner by card is registered, and sends through a relay, only at its pair relay; a node's other
    partners are never registered at, nor sent through, a relay it took from a card.
  - **ST-I6** the relay's welcomes are bounded (4,096, swept at 90 s); its introductions to one member at most 40 a
    minute and 6 a minute from one network; R-I1 and R-I2 hold unchanged (a pair is carried only when both named
    each other).
  - **ST-I7** a node without `--open` sends no W, so it takes no 'i' (an 'i' is taken only from a relay we sent our
    welcome to; an expected key alone does not open that door: it is reached by F_ADDRS, or with `--open`); a relay
    with its offer off (or FULL, section 20) holds no welcome and introduces nobody (RM1).
- **As built (mt-node v9.3k, 17 Nov; tools\mt-link\patches\v93k-strangers.py; the card's half tools\mt-dir\patches\
  p19a-srelays.py).** What the text above left open, and how the code closes it:
  - **The relay's count is of new strangers.** An 'S' again from a stranger introduced to that member in the last
    minute is answered 0 and gives the member a new 'i' (a new knock) at most once every 1.5 s, without counting
    against the 40 and the 6 (`again=`); a dialer asks every 1-2 s, so counting each 'S' would have spent a network's
    six in seconds. At most 1,024 strangers remembered a member.
  - **A relay from a card** is kept in the node's relay list marked "card": at most 16 of them (one unused for 60 s
    makes room), never in 8d's rank, never in the relay cache, never used for the node's other partners. Found by the
    DHT or given by `--relay` too, it is the node's own (the mark cleared). Its key is the card's (the member signed
    it); another key answering at that address makes the entry skipped.
  - **Liveness:** a 'w' that opens marks the relay live (as an 'r' does), so a member with no partner at all still has
    live relays for its welcome; an open member looks for relays on the DHT with no partner too, every 30 s while
    fewer than two hold its welcome (else every 10 minutes). A partner by card no longer drives the node's own relay
    lookups (it uses none of them).
  - **The knock** goes neither to our own public IP nor to a home (private) address; an 's' 0's member address is
    taken as a candidate only when it is neither ours nor private.
  - **No withdrawal sent:** v9.3k never sends a W with flags 0 (the relay parses it); a welcome ends by silence (60 s).
  - **The status** gains a line `STRANGERS relay: welcomes= w_in= w_held= w_full= w_off= s_in= intros= again=
    not_here= st_rate= seal_bad= old= | member: open= held_at= w_sent= w_answers= i_in= i_taken= i_bad= i_old= i_brake=
    | dialer: asks= introduced= not_here= full= silent= none= answers_bad=`; the DIAL line loses `open_found=`;
    `knocks=` counts the introductions' knocks. The control line `srelays` answers `SRELAYS <n> <hex>`.
  - **Built against** tools\mt-block\mt-id.h as it stood (the block layer's helper was changing it the same evening:
    plan 06.4's DPAPI loader); mt-node uses none of its changed functions.
  - **The relay's log names no one (v9.3m; open item B.40's last line).** v9.3k's relay logged each introduction as
    "STRANGERS: a stranger (link key ...) introduced to a member (link key ...)": 8 bytes of both keys, so a relay's
    log file listed who dialed whom (a head is a user's device: privacy-spec 1). From v9.3m the line says counts only,
    "STRANGERS: an introduction (N new, M again in this run)", with no key, no id and no address; the status line's
    counters are unchanged. **(ST-I8)** a relay's log never names either end of a pair it introduces. The ends' own logs
    still name their own partner (the dialer its member, the member its stranger: their own sessions).
- **Selftest "ST"** (no socket, no wait): a W made as the member makes it and checked as the relay checks it (mac1, the
  MAC); an 'S' sealed and opened by the two keys, a changed byte refused, a third key's seal refused; 'w', 's', 'i'
  sealed by the relay and opened only by their client's key; field 17 written for four relays and read back, a fifth
  refused by mt-card.h's parse.
- **Tests (tools\mt-link\test\test_strangers.py; the list's entry `strangers`; written 17 Nov, NOT RUN: the founder's
  order of 17 Nov, every round's code first; each runs once on v9.3j first, the test of the test, where ST1-ST2 must
  fail):**
  - ST1 the point: a head behind a port-restricted router dials a member behind one, the member's card naming two open
    relays: "ok" within 20 s, an echo whole, the path `direct`, the first relay's `intros` 1, the second relay's
    `s_in` 0 and `intros` 0 (ST-I1), the member's knocks at least 1, no `announce_peer` at the fake DHT from either
    home (ST-I1: nothing of the dial on the DHT);
  - ST2 two hard routers (both symmetric): "ok", the path `relayed` through the first relay, an echo whole; the second
    relay carried nothing (ST-I5);
  - ST3 the door: 2,000 random 134-byte 'S's: the relay's `door_mac1_bad` up by them, its `door_dh` and `intros`
    unchanged; 50 right-mac1 'S's without mac2 (the test computes mac1 from the relay's public key): cookie replies
    (`door_c_sent` up), no introduction, the member's knocks unchanged (ST-I2);
  - ST4 the card's first relay does not hold the member: its 's' 1, then the second introduces: "ok";
  - ST5 seven heads of one network in a minute (open nodes, MTL_TEST_NET4_BITS=16 at the relay): six introduced, the
    seventh's 's' 2 (the relay's `st_rate` 1) and its dial "err not reached";
  - ST6 a short contact (`dial <card> -`) to a port-restricted member: "ok"; no pair registered at the relay by either
    end (its `pairs` 0; the head's log: "no carrying");
  - ST7 old and new (`--old BIN`, a v9.3j binary): a v9.3j head and a v9.3k port-restricted member: "err not reached"
    (named); a v9.3k member whose only relay is a v9.3j node: `srelays` empty after 30 s;
  - ST8 the head's router restarted (natbox again, new ports) while the pair is up direct: up again within 15 s through
    a new introduction (the relay's `again` at least 1); a timing case: ten passes (`--only ST8 --runs 10`). (Round
    357, decision 201: or through the pair relay's carrying, its `passed` up after the restart: on v9.3m and v9.6a the
    head's session comes BACK on relay:<the pair relay> at its QUIET and then goes direct, with no new introduction.)
  - And test_dial.py's DL1 on v9.3k goes through an open relay named on the member's card (on v9.3j as before).

- **A private device (mt-node v9.6l; O-R1's mt-node half, member-offer-spec 18; round 384, specified before its code).**
  While the owner's offer says `public` false (directory-spec 10.10), the node is not a relay for anyone: 8d's OFF with the
  reason `private`, as when the offer is off (RM1): it answers no key question, holds no welcome, introduces no stranger,
  carries no pair, announces nothing under the relays' name and gives no STUN answer to others (22b). It stays a client: its
  own sessions use the relays of others as before, and as an open member it still sends its welcomes to its own relays (the
  member's side above): only a holder of its card, which then goes no further than its link partners and whoever its owner
  gives it to (directory-spec 10.10 (3)), can name it there, and a stranger's head it is introduced to is answered by mt-block as by a
  full member. A relay cannot tell who stands behind a pair it carries (it sees two link keys), so a private device carries
  none, its owner's own pairs included: named. **ST-I9:** while private the node sends no 'k', 'w', 's' or 'i' and passes
  no packet for another's pair.

### 19b. Crossing dials by card (mt-node v9.5z; decision 193; round 347's helper, 20 Nov 2026; open item G.27 (z); specified before its code)
- **The gap (round 346's first dirnet run, results\r346\dirnet-081927, and the code).** Two members each holding the other's
  hint (two devices whose caches name each other, restarting together after a power cut) dial each other by card at the same
  moment. Each side holds the other's key under our own dial's role (`open<` + its key: 19's roles); the other's first
  message names its dialer role (`dial>` + its key), which is not yet in the key table (the stranger's session that would hold
  it is made only when the message is answered), so v9.5y took the message under our own dial's role and dropped it as "a role
  that is not its key's" (`hs_bad`). Both sides drop the other's, neither dial is ever answered ("err not reached" after 20 s at
  both), and the directory dials again 20 s later, both sides in step: again and again (hs_bad 724 at one node in 20 s; 4,006
  in 150 s in round 346's count). The same drop hits any dial of a key that dialled us first while our own dial to it lives (a
  head's dial with maps for a `.route`, after the member's short contact to it). 19's "As built" (v9.3j) took the payload's role
  only "when that role is this key's": the case of its dial being new while ours holds the key was not covered.
- **The rules.**
  - **LP-X1, the role.** A first message is taken under the role its payload names when that role holds this key (a partner,
    a later handshake of its dial to us, our dial's answer); else, when its payload names this key's own dialer role, it is
    **that key's dial to us: a stranger's dial**, taken by section 19's rules (`--open` or an expected key, the mac2 gate, the
    brake, its F_CARD), in a session of its own, whatever role our own dial to it holds; else our role for the key. A partner
    written in `--peers` keeps its own role (a dial by card from it is refused as before: `dc_is_partner`).
  - **LP-X2, the simultaneous open: the lower link key's dial goes first** (v8.1's glare rule, by key order, as TCP's
    simultaneous open and libp2p's tie-break settle one connection from two). When such a dial arrives (its mac2 checked)
    while our own dial to that key still waits for its handshake:
    - we hold the lower link key: its first messages are left unanswered within the glare window (2 s from our series'
      first message; `MTL_TEST_GLARE_WINDOW_S`, v9.0's test switch), counted (`crossed=HELD/...`), and answered after it (our
      messages may not reach it: a router that lets only its own answers in);
    - we hold the higher: it is answered at once, and our own dial yields when it is a short contact with no maps and no
      waiter asking a port (closed, "a crossing dial: the lower link key's goes first", counted `crossed=.../YIELDED`): its
      waiters are answered by the session that replaces it once that session is up and its card checked (`ok`), or `err not
      reached` after their 20 s; its datagrams wait for that session (the directory's queue, 20 s). **A dial with maps never
      yields** (its maps need our dialer role): both sessions are kept, each answered.
    - Nothing crosses a dial that is up: a second dial to a key we already reach is answered as any stranger's (its own
      session, as 19 always allowed: plan 04's member-to-member links).
    - **The directory never dials a key whose dial to us is being made** (a session of its link key waiting for its card): its
      datagrams wait for that session, so a lone start answered by a cached member does not open a second one.
  - **LP-X3, no retries in step.** The directory dials a key again after a gap drawn at each dial in 15-25 s (20 s × U(0.75,
    1.25), the node's own random source); before, a fixed 20 s kept two devices that started together in step forever.
- **Messages:** none new; no wire change (the first message, its payload's role, F_CARD and F_CARDANS as 19). The `DIAL` line
  gains `crossed=H/Y`.
- **Failure cases:**

  | Case | Seen | Done |
  |---|---|---|
  | two short dials cross | each side's first message names the dialer role of a key it dials | the lower holds, the higher answers and yields: one session, the lower's dial (DL10) |
  | a dial with maps crosses a short one | the same | the short one yields when its side is the higher; else both kept (two sessions, both answered) |
  | the lower's messages never reach the higher (its router lets only answers in) | no answer within the window | the lower answers the higher's dial after 2 s: one session, the higher's |
  | both sides past the window (a slow path) | both answer | the higher yielded its short dial: the lower's session for it gets no card and closes in 20 s ("not up in 20 s"); one session carries both ways |
  | the higher's yielded dial had a waiter | its session closed | answered `ok` by the replacing session, or `err not reached` after 20 s |
  | many devices restart together (a power cut) | their dials | crossings settled by key order; their retries spread over 15-25 s |
  | a first message whose payload names another key's dialer role | LP-X1 | not this key's role: dropped as before (`hs_bad`) |
  | a crossing dial introduced through one of our relays (19a) | its session made at the introduction | answered as before (both sessions kept: named) |

- **Invariants (NEW):** **LP-X1** a first message is never dropped for naming its own key's dialer role while our dial to that
  key lives; **LP-X2** two short dials that cross while both wait for their handshakes leave one session between the two
  devices, the lower link key's dial, and a dial with maps is never closed by a crossing; **LP-X3** the directory's dials of one
  key are never at a fixed period.
- **Tests (written 20 Nov):** mt-node's selftest XD (no socket: a first message naming the dialer role of a key we dial is a
  stranger's dial, `hs_role_of` "", WRONG on v9.5y's pick, which gave our dial's role; a role that holds the key kept, a
  partner's key its own role; `dc_cross`'s table: the lower holds within the window and answers after, the higher answers and
  yields a short dial, never one with maps, nothing crosses a dial that is up; 200 draws of the re-dial gap within 15-25 s, not
  all one); tools\mt-link\test\test_dial.py's NEW DL10 (two open members dialling each other's card at once, their first
  messages held by `testdrop` 0.3 s so both wait: three short pairs, both `ok` in 20 s, one session, the lower held and the
  higher yielded; one pair with maps against short: both `ok`, an echo through the map, one session or two by key order); and
  test_dirnet N1-N3, test_dialback (whose invitations crossed) on v9.5z.
- **As built (20 Nov, mt-node v9.5z; tools\mt-link\patches\v95z-cross.py):** `hs_role_of` (the first message's role, in place
  of the inline pick), `dc_cross` and `DX_ANSWER`/`DX_HOLD`/`DX_YIELD`, `hs_glare_s`, `dc_find_in`, `dc_dial_maps`, the counters
  `dc_n_cross_held` and `dc_n_cross_yield` (`crossed=` in the `DIAL` line), a yielded short dial's waiters answered by
  `dc_find_in`'s session, `dir_redial_gap` and `dir_dg_dialed` holding the next time, `dir_dg_send`'s wait for a dial to us
  being made, the selftest `xd_selftest` (XD). Named, not built: a crossing through a relay's introduction (19a) keeps both
  sessions; the know tick's 60 s (10.8 (2)) is still in step at devices that start together (it dials only through
  `dir_dg_send`, whose gap is drawn).

### 19c. A dial with no way in, and a newer card's way in (mt-node v9.6a; decision 196; round 351's helper, 20 Nov 2026; open item G.27 (ac); specified before its code)
- **The gap (round 349's run, results\r349\dirnet-103344, and the code).** A dial whose card names no address and no relay (a
  member's first card after its start, published before its STUN mapping and its relay's welcome: directory-spec 10.9) made a
  session with no candidate to send its first message to and no relay of its card to ask; nothing else could bring it up (no
  meeting point on the DHT since 19a; a partner by card uses its pair relay only; that member's own dial to us arrives as its
  own stranger's session, 19b's LP-X1). It answered "err not reached" after 20 s and held a place (a map, for a dial with maps)
  for nothing. And a dial that waited did not see a newer card of its key: a second `dial` found the session and added only
  its map, so a card that brought the member's relay 2 s later was not asked until the next dial.
- **The rules.**
  - (1) **A card's way in, for this node:** an IPv4 address of its field 11 with an address and a port (what 19's dial knocks), an
    IPv6 one when this node has IPv6 (18b), or an IPv4 strangers' relay of its field 17 whose key is neither ours nor the
    member's (19a's list). A `dial` (with a port, `-`, or `- hint`) of a card with none, while no session of its link key exists,
    is answered at once "err not reached (its card names no address and no relay we can use)": no session, no map, no 20 s;
    counted (`noway=` in the DIAL line). A dial of a key we have a session with (any state) is 19's as before: it uses that
    session, whatever the card names.
  - (2) **A newer card's way in:** a dial of a card whose link key has a session of ours being made (our dial: not up) and
    whose device key is that session's: the card's ways in that the session lacks are added: its addresses as candidates,
    knocked at once (as 19's F_ADDRS), its relays appended to the session's list (at most 4, as before; asked after those before
    it, one at a time, 19a; a list that had ended, NONE, asks the new ones at once); then the session's waiters count their 20 s
    again from then, once a session (counted `newer=`). The directory gives every newer card of a key whose dial waits to it
    this way (directory-spec 10.9 (3)). Nothing is added to a session that is up (its paths are its own), to a stranger's
    session (DC-I6: its candidates are never taken), or from a card of another device key.
- **Messages:** none new; no wire change. The DIAL line gains `noway=N newer=N`.
- **Failure cases:**

  | case | what is seen | what the node does |
  |---|---|---|
  | a card with no field 11 and no field 17 | `dial`, no session of its link key | `err not reached (its card names ...)` at once; nothing made |
  | the same card while our short contact to that key is up | a session of its link key | the dial uses it (19): `ok` (a map added for a dial with a port) |
  | an IPv6-only card at a node with no IPv6 | no way in for this node | as the first row |
  | a card whose only relays are ours or the member's | none left of field 17 | as the first row |
  | a newer card with the member's relay while our dial (its address only) waits | the session not up, the same device | the relay appended and asked in turn; the waiters' 20 s from now, once |
  | a newer card of another device key naming the same link key | another device | nothing added (a card of its own: its own dial) |
  | a liar's stream of newer cards with new addresses | each `dial` or hand-over | candidates added (each knocked once, as 19's), the 20 s renewed once: the dial ends 20 s after the first renewal at the latest |
  | a newer card for a session already up | up | nothing added |

- **Invariants (NEW):** **LP-W1** no session is made for a dial whose card names no way in for this node; **LP-W2** a dial's
  session takes addresses and relays only from checked cards of its own device and link key, while it is not up, and its
  waiters' 20 s are renewed at most once; a stranger's session never takes a card's addresses (DC-I6 unchanged).
- **Tests (written 20 Nov):** mt-node's selftest WI (directory-spec 10.9: the way in of five cards; a short dial of a card with
  none answered at once with no session made, WRONG on v9.5z's dial; a newer card for a waiting short dial adds its address and
  relay and renews the 20 s once, WRONG on v9.5z's); tools\mt-dir\test\test_dirnet.py's N1 and NEW N1b on v9.6a.
- **As built (20 Nov, mt-node v9.6a; tools\mt-link\patches\v96a-way.py):** `dc_ways`, `dc_dial_go`'s answer at once
  (`dc_n_noway`), `dc_dial_more` (`dc_n_newer`, the session's `dc_renewed`), `noway=` and `newer=` in the DIAL line, the selftest
  WI.

## 20. What a node counts, and the month's ceiling (plan 02's 02.9; open items E.6, B.12; specified 17 Nov; built 17 Nov in mt-node v9.3l, its tests written and gathered for the end: "As built" below)
- **With the economy's protocol (economy-protocol-spec 3.3, ECO-I15; noted in round 588):** the meter is the relay's cross-check of kind 2 counts, never a receipt.
A member's line may be metered (open item E.6: a bundle, ~2.3 GB went to the friend in one night); the offer's monthly
byte ceiling and the head's keeping under it are plan 05's and plan 04's; this section is the link's half: count every
byte, per month, across restarts, and stop carrying for others when the owner's ceiling is reached. It also measures
the device's own uplink (open item B.12: home uplinks are the narrow part).
- **The meter:** per partner key (its id, 16 hex characters of key_id) and per kind (own sessions; carried for others
  as a relay; "network" for DHT and STUN), the bytes on the wire both ways: the UDP payload plus 28 bytes of headers,
  every packet (handshakes, checks, KEEPs, retransmissions). Counted in usendto (every send) and at each door's
  recvfrom, attributed by the address to a session (its paths), to "relay" (the pairs the node carries) or to
  "network". Kept per calendar month (UTC) in a file beside the key: `KEYFILE.meter`, one line a month and key,
  `YYYY-MM <id | relay | network> <out> <in>`, rewritten every 60 s and at a clean stop (a temporary file and a
  rename). Lines older than 12 months are dropped.
- **Reading it:** the control command `meter` answers the current month's lines and `ceiling=<MB | off> used=<MB>`;
  the status gains `meter: month=YYYY-MM out_mb= in_mb= ceiling_mb= state=OK|NEAR|FULL`.
- **The ceiling (a hook for plan 05's offer, which owns the number and its meaning):** `--meter-ceiling-mb N` (both
  directions together, the month). NEAR at 90%: logged once. FULL at 100%: the node stops carrying for others (the
  relay as with the offer off: RM1, no announce, no forwarding) and says FULL; its own sessions are not cut by the
  link: what the device's own work may use is the block layer's decision (the head reads `meter` through the member's
  own program: plan 05). The next month: OK again.
- **The uplink (B.12):** `uplink_peak_kbit`, the highest 5-second average of all bytes the node sent while at least
  one session's transport was limited by its window (sending as fast as it may), kept in the meter file
  (`YYYY-MM uplink <kbit>`): a lower bound of the uplink, named as one. The relay offer's default (8d) becomes the
  lower of 4000 and a quarter of that peak, once a peak from at least 10 MB sent exists; `--relay-offer` given by the
  owner always wins.
- **Failure cases:**

  | case | what is seen | what the node does |
  |---|---|---|
  | the meter file is damaged or unreadable | parse fails | starts the month from 0, keeps the old file as `.meter.bad` (moved, not deleted), logs it |
  | the clock jumps a month | another YYYY-MM | a new line; the old month's line kept |
  | the node crashes | up to 60 s not written | at most 60 s of bytes lost from the count (named) |
  | a partner's key changes (a new device) | a new id | its own line |
  | FULL while carrying a pair | the relay stops | the pair moves to another relay or direct (as when a relay goes silent) |

- **Invariants:** **MT-I1** every byte this node puts on or takes from the wire is in exactly one line of the month;
  **MT-I2** at FULL the node forwards nothing for others (RM1's rule); **MT-I3** the ceiling never cuts the device's
  own sessions at the link (only the block layer decides its own work).
- **Tests (test_meter.py; MTL_TEST_MONTH=YYYY-MM, a test switch, sets the month):** MT1 a 50 MB transfer: A's line
  for B's key within 2% of B's line for A's key (out against in), and the sum of A's lines within 2% of what natbox
  counted for A's home (MT-I1); MT2 A restarted: the month continues from the file; MT3 another month: a new line, the
  old kept; MT4 a relay with `--meter-ceiling-mb 20` and a pair sending 40 MB through it: FULL at 20 MB +/- 1, nothing
  forwarded after (MT-I2), the pair finishes through another relay or direct; MT5 a 30 MB transfer at full speed:
  uplink_peak_kbit within 10% of natbox's shaped rate (ten passes), the relay's default offer a quarter of it.
- **As built (mt-node v9.3l, 17 Nov; tools\mt-link\patches\v93l-meter-security.py).** What the text above left open:
  - **Where a packet is counted:** every send in usendto (the one function every UDP send goes through: the first
    socket, the second door, the search's extra sockets, IPv6), the TTL openers beside it, and once after each door's
    receive (before anything else looks at the packet, but after our own broadcast come back is dropped: link-security-
    spec 8b's own echo is not wire traffic). Headers: 28 bytes on IPv4, **48 on IPv6** (the wire's own; the text's 28
    is IPv4's). Not counted, named: the router's UPnP exchange (TCP, a few hundred bytes at a mapping), the control
    port and `--dgram` (local only).
  - **The line:** the relay protocol's header first: our own "MTR3F" out and "MTR3D" in name the pair, so they are
    the partner's line (the id in the header: the first 8 bytes of its key's id); an "MTR3" message that this node
    answers or carries for others ('F' in, 'D' out, an upper-case request in, a lower-case answer out) is "relay"; our
    own asking of a relay (an upper-case request out, an answer in) is "network". Every other packet by its address,
    in a map from each session's addresses (where it was located, its paths, its candidates, what the DHT gave, its
    home addresses, the addresses seen) rebuilt every second; an address in no session is "network". A session with
    no key id (without keys) has no line of its own (named).
  - **The file:** `KEYFILE.meter` beside `--keys`; without `--keys`, counted in memory only. Read at the start: every
    line must be whole and right (a month, a known kind of line, numbers), else the whole file is damaged: moved to
    `.meter.bad` (or `.meter.bad-<unix time>` when that exists), the month from 0, logged. Written by
    `KEYFILE.meter.new` and one rename (replace_file), every 60 s and at the quit command's clean stop. "Older than
    12 months": a month 12 or more before this one.
  - **The ceiling:** MB are 1,000,000 bytes; checked once a second (so FULL may come up to a second's bytes late:
    MT4's +/- 1 MB; since v9.6h also at each packet carried for others, below). FULL is the relay with its offer off (`relay_on()`): no 'K' answered, no registration, no
    welcome nor stranger's ask (19a), nothing forwarded, the queues emptied, no announce; the relay's state OFF with
    the why "FULL: the month's ceiling is reached". The status line `meter: month= out_mb= in_mb= ceiling_mb= state=
    uplink_peak_kbit= lines= file=`; the control line `meter` ends with `ceiling=<MB|off> used=<MB> state=`.
  - **The uplink:** a 5-second slot counts when every look in it (four a second) found a session up and held back by
    its window (its last window-limited moment within two round trips); the slot's average is a candidate; the
    month's peak is kept (and written) once 10 MB were sent in such slots. The default offer comes from the newest
    month that has a peak: the lower of 4000 and a quarter of it, never under 64 kbit (8d's floor); `--relay-offer`
    or `--relay-serve` given: untouched.
  - **Test switch:** MTL_TEST_MONTH=YYYY-MM.
  - **Selftest "MT":** each kind of packet in its one line, the file read back as written and a damaged one moved
    aside (in the system's temporary folder, removed after), NEAR at 90%, FULL at 100% (the relay off, nothing
    announced), OK again; the offer from a peak of 8000 (2000), of 40000 (4000), and the owner's kept.
  - **Tests as written (tools\mt-link\test\test_meter.py; the list's `meter`; NOT RUN):** MT1-MT5 as above; natbox now
    counts the bytes it carries (`out_b`, `inb_b`) for MT1; MT4 gives R `--relay-offer 16000` (a quicker 20 MB) and
    starts the second relay only once R is FULL (so the pair cannot have chosen it before).
- **FULL takes the card's relay offer off too (v9.5o; the audit of 19 Nov 2026, finding 15; specified 19 Nov before its
  code).**
  - *The fault (v9.5i-v9.5n).* `relay_on()` honoured the meter, but the published card's field 14 (directory-spec 13.2:
    "this device offers a relay", the dial-back's verdict and the offer) did not: `dir_relay_f` read the offer and the
    dial-back only, and the meter's change of state re-issued nothing. Heads and members kept choosing a relay that
    refused everyone, each try costing a timeout.
  - *The rule.* Field 14 is published only while `relay_on()` (the offer on **and** the month not FULL) and the last
    dial-back said reachable (DIR-I25). It is part of the state whose change re-issues the card (directory-spec 10.2:
    after 5b's 10 s since the last issue): at FULL the next card (within 10 s, or at once if none went out in the last
    10) has no field 14; at the next month's OK the card gains it again the same way. The relay's own refusal (MT-I2)
    stays the guard meanwhile. Applies to the member's published cards (one a held block: each re-issued) and to the
    region and dial-back paths that read field 14 (13.2: candidates, `dir relays`), which only ever see the cards.
  - *Failure cases:* FULL with a card just issued: the next issue after 10 s carries no field 14 (named: up to 10 s of
    a card still offering; the relay refuses meanwhile, MT-I2); FULL and OK flapping at the ceiling's edge (bytes come
    and the month does not change: FULL stays FULL until the month ends, the meter never goes back within a month);
    a node with `--relay-serve` (the lab's switch): the same rule.
  - *Invariant MT-I4:* a card issued while this node is FULL never carries field 14.
  - *Tests (written 19 Nov, NOT RUN: gathered for the end):* the selftest's MF line (field 14's value with the offer on,
    reachable, OK: present; FULL: absent; the offer off: absent; not reachable: absent; OK again: present; the
    test switch FULL on and off); tools\mt-dir\test\test_dialback.py's NEW DB6 (DB1's node, full-cone, offer on,
    reachable with field 14: the test switch `meter test-full on` (named; with MTL_TEST: the meter says FULL whatever
    it counted; MT4 tests the count itself): field 14 gone from its published card within 15 s; `meter test-full off`:
    back within 15 s).
  - *As built (v9.5o; tools\mt-link\patches\v95o-fullrelay.py):* `dir_relay_f` reads `relay_on()` through
    `dir_relay_val` (the pure rule, the selftest's); the test switch `meter test-full on|off`; the selftest MF.
- **The map follows a new address at once (v9.6b; round 357's helper, decision 201; the round's MT1 miss; specified 23 Nov
  before its code).**
  - *The fault (v9.3l-v9.6a).* The map from an address to a session's line was rebuilt once a second (meter_tick). A
    packet from or to an address a session had taken since the last rebuild (its first address, a new path, a new
    candidate) went to "network" until the next second. MT-I1 held (each byte in one line) but not the line: in round
    356's MT1 on v9.6a, B's line for A held 13.8 MB of the 56.5 MB A counted for B (the 50 MB push ended 1.3 s after
    the session came up, mostly inside B's first second of A's address); round 357 saw 2.7 % in one run of three on
    v9.6a and none in three on v9.3l (the same code: how soon the push starts after the address is a race).
  - *The rule.* The map is rebuilt at the loop's next pass whenever a session's addresses change, and once a second as
    before. The change is seen by a signature looked at every pass of the loop: for each session with a partner's id,
    the session itself (so a new or ended session is a change), its located address, the address of each path, each
    of its first candidates, the counts of its other candidates, of the addresses it heard and of its home addresses,
    and its four single addresses (direct, introduced, second door, our address as it sees us). The 1-s rebuild keeps
    its own clock, with the ceiling's check (a burst of changes never delays NEAR or FULL). The status's `meter:` line
    gains `map_at_once=N`, the rebuilds a change made.
  - *Failure cases:* the packets a session takes in the same pass as the one that gave it its address (its first
    messages from a new address) stay "network" (named: one pass, at most the 512 packets a door reads in one pass);
    an address that takes another's place without changing one of the three counts (the heard list full at 256, a
    candidate past the first ones replaced) waits for the 1-s rebuild as before (named); a flood of changes costs one
    rebuild a pass at most, the signature a few words a session a pass.
  - *Invariant MT-I5:* a byte to or from an address that a session held at the loop's previous pass, with one of the
    changes above, is in that session's line (MT-I1 unchanged: every byte in exactly one line).
  - *Tests:* the selftest MA (a session with an id and no address; the map built; the session takes a located address,
    then a candidate, within the second: a packet from and to each counted in the partner's line, not network (v9.6a:
    network); nothing changed: no rebuild; the session ended: its address network at once); MT1 ten times (its rule as
    written: 2 % both ways and against natbox).
  - *As built (v9.6b; tools\mt-link\patches\v96b-meter.py):* `meter_addr_sig`, `meter_map_build`, `meter_map_look`
    (called before meter_tick's 0.25 s gate), `meter_n_at_once`; the selftest MA.
  - *MT5's frame (round 357; the node unchanged):* A runs with `--timer-ms 1` (section 21). The node's own line
    (`shape`) sends what it holds at the loop's passes; on Windows' default 15.6 ms timer a pass came every ~16 ms and
    the pump's 4 ms burst (~9 packets) held A at ~5.4 Mbit/s under the 8 shaped: the session was held by its pacing,
    never by its window (cwnd 35, inflight 9, ~3,000 packets queued), so no 5-s slot counted, on v9.3l as on v9.6a.
    Named: a test that shapes a line above ~5 Mbit/s with `shape` needs the same timer.
- **The ceiling looked at for each packet carried (v9.6h; round 375, 26 Nov 2026; specified 26 Nov before its code).**
  - *The fault (v9.3l-v9.6g; shown by v9.6h).* The ceiling was looked at once a second (As built above: FULL up to a
    second's bytes late, MT4's +/- 1 MB). While the relay was served once a tick, MT4's pair moved about 2.3-3.7 MB a
    second both ways and FULL came at 20.38-20.88 MB in every run of rounds 360-375. v9.6h's loop serves the relay when
    a packet is due (21a) and the relay reaches its offer: FULL said at 22.2-22.9 MB in 3 of 6 runs (round 375), against
    v9.6g's 5 of 5 at 20.38-20.56 in turn with them. MT-I2 held as written (nothing carried at FULL), but FULL came up
    to a second of the offer both ways late: a relay offering 100 Mbit could carry about 25 MB past its owner's ceiling.
  - *The rule.* Before a packet carried for others goes out (passed at once, or out of its pair's queue), the node looks
    at the month's bytes: if they and the packet's cost out (its UDP payload and headers) would pass the ceiling, the
    packet is dropped and counted (`ceil_drops=` in the status's `meter:` line) and not sent; at that look a month whose
    bytes have reached the ceiling is FULL at once (as the once-a-second look makes it), not at the next second. Its
    bytes in were counted at its arrival (MT-I1), so only its way out is looked at. The month's bytes are kept as a
    running sum beside the lines (each count adds to it; whenever the month's lines are looked up again, as at a new
    month, a load of the file or a selftest, it is taken again from the lines; the once-a-second look takes it again
    too), so the look is one comparison, not a sum over the lines. The once-a-second look stays for the rest (the
    node's own sessions, the network's bytes, NEAR, the month's turn).
  - *Failure cases:*

    | case | what is seen | what the node does |
    |---|---|---|
    | the pairs still send to a FULL relay | their packets arrive | counted in (MT-I1), never carried: the month's bytes pass the ceiling by what others send in before their pairs move on (named: the node cannot stop others sending to it) |
    | a packet at the ceiling's edge | its cost out would pass the ceiling | dropped and counted; its pair's transport takes it as loss, as any over-ceiling drop (8d) |
    | the node's own sessions, the DHT, STUN | bytes of its own | never refused (MT-I3); they can take the month past the ceiling by themselves (named, as before) |
    | the sum and the lines apart | a count outside meter_add | the sum taken again from the lines at the next look-up of the month's lines, and at the once-a-second look: never more than one second apart |

  - *Invariant MT-I2 restated:* the node sends no packet carried for others that takes the month's bytes past its
    ceiling, and it is FULL from the first look after the month's bytes reach it (a carried packet's look, or the
    once-a-second one).
  - *Tests:* the selftest MT gains: with a ceiling of 1 MB and 999,000 bytes counted, a carried packet costing 900 bytes
    passes the look and one of 1,100 does not (`ceil_drops` one more), the state not FULL; 1,000 bytes more counted in:
    the next look says FULL (the relay off) and refuses even one byte; the running sum equals the lines' after the
    counts; a month's lines emptied: the sum 0 and the look passes again. MT4's rule restated: R's own `METER FULL` line
    says FULL at 20 MB +/- 1 (the figure at the moment of FULL; the control line's `used` read after it also holds what
    the pair still sent in: said, not judged), nothing passed after (MT-I2), the push whole through R2 (MT-I3); ten runs.
  - *As built (v9.6h; tools\mt-link\patches\v96h-meter.py):* `meter_sum`, `meter_sum_ok`, `meter_ceil_drops`,
    `meter_room` (called by `rm_offer` first and by `rm_drain` before each queued packet); `meter_lines` takes the sum
    again at a new look-up; `meter_state_now` sets it from the lines; the status's `ceil_drops=`; the selftest MT's new
    part; test_meter.py's MT4 measure.

## 21. The loop's timer on Windows (`--timer-ms`; v4.10, its spec written 18 Nov 2026 with v9.5n's change: open item B.47 (b))
- **What it is:** `--timer-ms MS` (and the control line `timer MS`) asks Windows for a timer resolution of MS
  milliseconds for this process (`timeBeginPeriod(MS)`; 0: the system's default, the earlier request ended by
  `timeEndPeriod`), so the loop's idle waits end near the time they ask for (Windows' default tick is 15.6 ms). The
  status line `LOOP timer_ms= waits= asked_ms= got_ms= max_ms=` says what the waits really lasted. Other systems:
  nothing (their timers are fine already).
- **The opt-out (v9.5n):** Windows 11 may ignore a process's timer request, and slow its execution, while the process
  shows no window (its power throttling: link-emulation-spec 3.1 found netsim's 1 ms timer ignored, its packets 13-16 ms
  late, until netsim opted out). So the first time a resolution above 0 is asked (`--timer-ms`, or `timer`), mt-node
  opts itself out of that throttling as netsim does: `SetProcessInformation(GetCurrentProcess(), ProcessPowerThrottling
  (4), state, 12)` with the state's version 1, its control mask EXECUTION_SPEED | IGNORE_TIMER_RESOLUTION (0x1 | 0x4)
  and its state mask 0 (both off); the function looked up in kernel32 at run time (absent before Windows 8: nothing
  done). A Windows that refuses the timer flag (an unknown bit before Windows 11: NOT VERIFIED which builds refuse it)
  is asked again with EXECUTION_SPEED alone. Once a process (the opt-out stays for its life; a later `timer 0` ends the
  resolution only), said once in the log: `TIMER: power throttling off for this process (execution speed and timer
  resolution: link-path-spec 21)`, or `(execution speed only: this Windows refused the timer flag, error N)`, or `TIMER:
  power throttling not changed (error N): the timer may stay coarse while no window shows`, or `TIMER: no
  SetProcessInformation here (before Windows 8): power throttling not changed`. Only this process's own throttling,
  which Windows lets a process set for itself: no admin, no system setting, the owner's power plan and every other
  process untouched.
- **Failure cases:** SetProcessInformation missing: nothing done, said once; both calls refused: said once with the
  error, the timer asked anyway; `timer 0`: the resolution ends, the opt-out stays (harmless: the process runs as a
  windowed one would); another system: no call, no line.
- **Invariant:** **LOOP-I1** the opt-out touches only this process, only when a timer above 0 is asked, at most once a
  process; it never stops or slows the node (decision 96's spirit: a refusal is said and the work goes on).
- **Tests (written 18 Nov, not run):** the night's link runs read the start log's `TIMER:` line and `LOOP got_ms` of a
  hidden node started with `--timer-ms 1` (open item B.47 (b)'s check: predicted got_ms <= 2 ms where the wait asked 1
  ms; the node before v9.5n's figure on a hidden node was never measured: NOT VERIFIED that it was coarse). The
  selftest never calls Windows here (it would change the selftest's own process): its line TM checks the states the
  node would pass (12 bytes: version 1, the control mask 0x5 then 0x1, the state mask 0) and the class (4).
- **As built (19 Nov 2026, mt-node v9.5n: tools\mt-link\out\mt-node-v95n.exe; patch tools\mt-link\patches\v95n-timer.py):**
  `PtState`, `pt_state`, `pt_optout` (once a process, Windows only, SetProcessInformation looked up in kernel32) called by
  `set_timer` before `timeBeginPeriod` for any timer above 0 (`--timer-ms` and the control line `timer`); the selftest's
  TM line. Not run on a device or a hidden node yet: the `TIMER:` line and `LOOP got_ms` are the night's (B.47 (b)).

## 21a. The loop wakes when a packet is due (mt-node v9.6h; round 373's helper, 25 Nov 2026; open item B.47 (b); specified 25 Nov before its code)
- **The gap (the towers session's rounds M308 and M310; proven by round 373 on a local pair).** The node's loop is one
  `select` that asks 2 ms (0.5 ms while a shaped line holds packets). Arriving packets and readable local sockets wake it;
  nothing else does. A packet that waits for time alone leaves only at the loop's next pass:
  - the session's pacer (`Session::pump`): a packet goes with a budget of one; the budget refills at cwnd / srtt (twice
    that while cwnd < ssthresh) and is capped at the burst, 4 ms of that rate and never under 2 packets. A message of more
    packets than the burst sends the burst and leaves the rest for a later pass;
  - the tail-loss probe and the RTO (`Session::timers`), the relay's queues (`rm_drain`, section 8d) and the lab's shaped
    lines (`shaped_flush`, `shaped_recv`) are looked at once a pass too.
  On Windows' default timer a wait of 2 ms lasts to the next tick of 15.6 ms. So every Windows member's message over the
  burst waits for an ACK from the far end (one round trip) or the next tick, whichever comes first, once per burst, in
  each direction it sends. macOS and Linux honour the 2 ms, so there a paced packet waits 2 ms at most.
  - **Measured (round 373, results\r373\):** two nodes on this PC behind netsim's homes (a 10 ms round trip, netsim's own
    1 ms timer), windowless as a device's node runs, M310's method (60 random-byte pings a size, one at a time). With a
    collapsed window, as the live link had it (cwnd 8-14 after a lossy prelude; srtt 13-14 ms), the medians over ten
    passes, 8 / 3,000 / 6,000 / 12,000 bytes: **v9.6g at the default timer 13.9 / 23.8 / 41.4 / 79.5 ms**; v9.6g at 1 ms
    (`--timer-ms 1`) 13.9 / 13.9 / 21.4 / 32.2; the scratch v9.6h at the default timer 13.9 / 13.9 / 19.7 / 30.5 (and
    v9.6g in the same run 14.0 / 23.9 / 41.7 / 81.1). A fresh pair (cwnd 32, a burst of about 19 packets) carries every
    size within 1 ms of 8 bytes, but for two passes of ten at the default timer where the fast start ended at cwnd 32
    and 12,000 B took 24-29 ms. Single-packet messages never waited (0.0-0.1% of them above the 8 B median + 8 ms, in
    every condition).
  - **Why bigger messages are rate-limited:** past the burst the pacer spends cwnd / srtt. The live link had cwnd 4 (in
    its fast start after an RTO) rising to 9, and srtt 21-24 ms, on 25 Nov (results\chat-node\pc-node.txt, 19:26-19:34):
    about 380 packets a second in both states, 3.6 Mbit/s of 1,172-byte frames, a burst of 2 packets: M310's +4.8 ms a KB
    (3.3 Mbit/s). A window shrunk by losses does not grow back on a link that only exchanges messages: it grows only
    while it is full. At the default timer a Windows sender gets less still, at most a burst a pass. That rate is the
    congestion control's, not this section's: named in the open items (B.47 (g)), not changed here.
  - **Seen before, not mended:** round 77 named the lead ("a pause in the pacing may last a timer tick too"); round 357
    (decision 201) found MT5's bulk push held at 5.4 of its shaped 8 Mbit/s by the pacer's burst a pass at the default
    timer and gave the test's node `--timer-ms 1`; the node itself was not changed.
  - **What it does not explain:** M310's 512-2,000 B messages (one or two packets: within the burst) and one 8 or 256 B
    ping in three were also about 16 ms slow. By the code, a message within the burst never waits for a pass on either
    node, and the local pair saw none wait. That shape (packets over about 500 bytes delayed, most small ones not; the
    link's srtt of 21-24 ms against the 12.4 ms of its small path checks) is the line's or the Mac's: NOT VERIFIED which;
    M310's rerun after this PC's node is v9.6h, with the Mac's node's status beside it, is owed.
  - **Round 78 did not see it, and round 373 is not its repeat:** round 78 measured the chat's words a second over whole
    answers on round 77b's emulated line (shaped on the Mac's node), steps of ~108 ms in which the far end's packets
    kept waking this PC's loop and a few milliseconds a step stayed inside the noise; it did not measure one message's
    round trip by size, and its window was not shrunk (2-16 packets sent twice in an answer). The tick costs when one
    message goes at a time, nothing else arrives, and the window has shrunk below the message: then each burst waits
    for the next ACK or tick. Round 78's own conclusion (no gain in words a second there) stands.
- **The rule (LOOP-I2).** A packet that waits for time alone leaves at its due time, never at the next tick of the system's
  timer: the loop's wait ends at the earliest due time of all of them, and a system whose timer cannot end a wait that
  finely is given one that can. Nothing is armed while nothing is due: the idle waits stay as they were (Windows: one wait
  a tick; others: 2 ms).
- **The due times (`Session::next_due`, `loop_due`).**
  - The pacer: while the session is up, has a frame or a lost packet to send and room in its window (pipe < cwnd): when
    its budget holds a packet, `last_pump + max(0, 1 - budget) / rate`, the rate pump's own (`pace_rate`, v4.7's formula
    moved unchanged). A full window waits for ACKs, which wake the loop.
  - The tail-loss probe: `max(last_ack, the newest packet's send) + 1.25 srtt + 5 ms`, while something is in flight, srtt
    is known and no probe is out; the RTO: `the oldest packet's send + rto x its back-off` (`rto_lim`, moved unchanged),
    while it is not marked lost. Both 0.1 ms past timers' strict comparisons, so the pass that wakes does the work.
  - The relay's queues: their admission is each pair's tokens and the second's ceiling (8d), so a queue that holds a packet
    is looked at every 1 ms (`RM_DUE_S`) until it is empty; the queue drops what waited past its 200 ms.
  - The lab's shaped lines: their heads' times.
  - The loop's wait: the smallest of v9.6g's 2 ms (0.5 ms with a shaped line) and the time to the earliest due; 0 for a
    due time already past.
- **The fine wake on Windows (`fw_*`).** At its start the node makes a high-resolution waitable timer
  (`CreateWaitableTimerExW` with `CREATE_WAITABLE_TIMER_HIGH_RESOLUTION`, Windows 10 1803 and later), a UDP socket on
  127.0.0.1 connected to itself (only its own datagrams reach it), in the loop's read set, and one helper thread that
  waits on the timer and, each time it fires, sends one byte to that socket. Before each wait the loop arms the timer at
  the due time when one is within 20 ms (`FW_HORIZON`: a later one is armed by a later pass, and one comes at least every
  tick), keeps an armed time that moved by under 0.2 ms, and cancels it when nothing is due. After the wait it drains the
  socket (64 datagrams at most). The start line says `FINE: the loop wakes when a packet is due: a high-resolution timer
  (link-path-spec 21a)`, or `FINE: <why>: a packet that waits for time alone leaves at the loop's next pass, as before
  v9.6h`. On macOS and Linux there is no helper: `select`'s own timeout ends a wait finely.
- **The search's extra sockets (LOOP-I3).** Every socket the loop reads is in its read set. v9.0-v9.6g read the birthday
  search's and the fresh door's extra sockets (`bs_socks`) at each pass without watching them: a session nominated on an
  extra socket read every arriving packet at the next pass (a tick late on Windows). v9.6h watches them (POSIX: below
  FD_SETSIZE).
- **The states.** A pass ends in one of: IDLE (nothing due: v9.6g's wait, nothing armed, an armed time cancelled); DUE (a
  due time ahead: the wait shortened to it; on Windows the timer armed for it when within 20 ms); DUE NOW (a due time
  past: no wait). The helper: NONE (not Windows, or refused at the start: said once), WAITING (on the timer), FIRED (one
  byte sent; back to WAITING). Nothing goes on the wire: no message changes, no partner can tell.
- **Candidates, the cleanest chosen.**

  | Way | What it costs | Chosen? |
  |---|---|---|
  | (a) `select`'s timeout from the earliest due time, alone | nothing; enough on macOS and Linux; on Windows' default timer any wait under a tick still lasts to the tick (the measured 2.0 asked, 15.5 got) | yes, as the part every system runs |
  | (b) a high-resolution waitable timer on a helper thread that wakes `select` by a datagram to the loop's own socket | one thread, blocked while nothing is due; one loopback socket; one `SetWaitableTimer` call when a due time changes and one datagram when it fires; no setting of the machine changes; Windows 10 1803 and later only (older: as v9.6g, said); its wakes came 0.34 ms late on average (4.3 ms at worst, 0.04% over 2 ms) for a windowless process under Windows 11's power throttling (round 373) | **yes, on Windows** |
  | (c) the same timer with `WSAEventSelect` and `WaitForMultipleObjects` in place of `select` on Windows | no helper thread, but another loop on Windows than on the other systems; every socket (streams, maps, extra sockets: hundreds) registered on one shared event, accepted sockets inheriting it, the control port's reads changed; 64 handles at most a wait; a large change of the loop for the same timing | no |
  | (d) `timeBeginPeriod(1)` while a session carries data | the simplest (round 373: 12,000 B 32.2 ms against 79.5); but the machine's clock interrupt runs at 1 kHz while it is held (more power, fewer deep idle states: a laptop's battery; since Windows 10 2004 only this process's waits gain, the interrupt rate is the machine's), Windows 11 ignores it in a windowless process unless that process leaves power throttling's timer flag (v9.5n's opt-out also leaves EXECUTION_SPEED: the node then runs at full speed on battery), and it needs a hold time against flapping per message. Chromium does this on mains power only | no (the owner's `--timer-ms` stays, as section 21) |
  | (e) send at once where the data arrives | the stream's read already pumps in the same pass; what waits is the pacer's budget past the burst, so this means no pacing: bursts of a whole window at line rate into shallow home buffers (v4.7's reason for the pacer, harness_pace's case), and the probe, the RTO and the relay's queues would still wait for a tick | no |

- **Failure cases.**

  | Case | Seen | Done |
  |---|---|---|
  | Windows before 10 1803 | `CreateWaitableTimerExW` refuses the flag | said once (`FINE: no high-resolution timer here ...`), `fine=none`: v9.6g's behaviour |
  | the helper's socket or thread cannot be made | bind, connect or CreateThread fails | said once with the error, `fine=none`, as v9.6g |
  | the timer fires after the loop woke for something else | its datagram waits in the socket | the next `select` returns at once: one more pass (counted in `pokes`) |
  | the due time moves earlier | by 0.2 ms or more | armed again |
  | it moves later, or goes | the armed time fires early | one more pass; nothing due: cancelled |
  | a due time already past | the wait is 0 | the pass does the work: pump sends (its budget holds a packet by then), timers fires the probe or the RTO, the shaped line gives its head; so a past due time is gone after one pass (no spin) |
  | a relay queue holds packets | its due 1 ms ahead | a pass every 1 ms while it holds, 200 ms at most a packet |
  | a datagram from another program on the wake socket | not possible: the socket is connected to itself | (any would cost one pass) |
  | a bulk transfer | a due time nearly every pass | ACKs wake most passes; one `SetWaitableTimer` a pass at most |
  | the system sleeps | the timer is relative | it fires at the wake; K9's STALL as before |
  | `--timer-ms` set as well | both | harmless (section 21's costs, the owner's choice) |
  | macOS, Linux | no helper | `select`'s timeout; App Nap on macOS may stretch a timer of a hidden app: NOT VERIFIED for mt-node |
  | power throttling of a windowless process (EcoQoS) | measured on Windows 11 build 26200 | the high-resolution timer was honoured (0.34 ms late on average, 4.3 at worst); other builds NOT VERIFIED: `due_late_ms` says |

- **Invariants.**
  - **LOOP-I2** A packet that waits for time alone (the pacer, the tail-loss probe, the RTO, a relay's queue, a shaped
    line) leaves in the first pass after its due time, and that pass begins within 2 ms of it wherever the system gives a
    fine timer (macOS, Linux; Windows 10 1803 and later through the helper). A due wait over 2 ms late is counted
    (`due_late2`). Nothing is armed while nothing is due; the idle waits and their `LOOP` figures are v9.6g's.
  - **LOOP-I3** Every socket the loop reads is in its read set: a packet that arrived is read at once.
  - LOOP-I1 (section 21) is unchanged: v9.6h touches no setting of the process or the machine.
- **What it says.** `LOOP` keeps its first fields, now over the idle waits alone (v9.6g counted every wait that timed
  out, so its got_ms mixed the two: 7.0-9.4 ms on round 373's pair, where v9.6h's idle waits read 10.5-15.2), and adds `due_waits=` (the
  waits that had a due time ahead and woke at or after it), `due_late_ms=` and `due_late_max_ms=` (how late they woke),
  `due_late2=` (over 2 ms late), `fine=` (`waker` or `none`), `arms=` and `pokes=` (the timer set, its datagrams read).
- **What the program does.** Nothing: the engine passes no option for this, no `--timer-ms`, and sets no priority, no
  timer resolution and no power-throttling state on mt-node (every member gets the mend by its binary). It may read
  `fine=` and `due_late_ms=` for a problem report.
- **Tests.**
  - **LOOP-T1** (the selftest's LD line): the pacer's due time from a session's fields (CA and the fast start, a whole
    packet's budget at once, none without a queue, a window or a session up); the probe's and the RTO's times and the
    back-off; pump's burst of two and its next packet 2.5 ms later; a shaped line's head; on Windows the helper's whole
    path once (a timer armed 3 ms ahead wakes a `select` by its datagram within 100 ms; its figure said, not judged).
  - **LOOP-T2** (round 373's pair, ten passes): v9.6h at the default timer against v9.6g, M310's method after a lossy
    prelude: the 12,000 - 8 B difference at most 1.25 times v9.6g's at 1 ms and at most half of v9.6g's at the default
    timer; `due_late2` under 2%; in a 10 s idle spell the idle waits and the CPU as v9.6g's, the timer armed only for
    a frame in flight (round 373: 1-2 arms in 3 spells of 20).
  - **LOOP-T3** (round 432: run, 10 of 10; test_birthday.py --lt3): the birthday search's session nominated on an extra socket (test_birthday.py's): its round trip
    at the default timer within 2 ms of a session's on the first socket.
  - **LOOP-T4**: test_meter.py's MT5 (the lab's shaped line at 8 Mbit/s) at the default timer: within 10% of 8,000 kbit
    a second (round 357 found it near 5.4 Mbit/s there: the shaped line served once a tick).
  - **LOOP-T5** (owed, the founder's yes): M310's method on the live link after this PC's node is v9.6h, the Mac's node's
    status beside it: the PC's part of the waits gone (3,000 B and up), the line's part (512-2,000 B) unchanged.
  - The link's list parts that touch the loop, the pacer, the window, the relay's queue or the extra sockets, on v9.6h:
    stall, k4recv, halfclose, part6x20, life, split, split-slow, relay, birthday, relayoffer, meter, mesh (run_list.py).
- **As built (25 Nov 2026, in scratch only; the tree's mt-node.cpp waits for v9.6h's other half, directory-spec 5a.16):**
  tools\mt-link\patches\v96h-loop.py on HEAD 83741c0's mt-node.cpp: `Session::pace_rate`, `rto_lim`, `next_due`;
  `loop_due`, `line_due`, `RM_DUE_S`; `fw_open`, `fw_thread`, `fw_start`, `fw_arm`, `loop_woke`, `fd_fits`, `FW`; the loop's
  read set (the extra sockets, the helper's socket) and its wait; `LOOP`'s new fields; the selftest's LD line. A
  diagnostic build of it in scratch (SHA-256 4f9e0771..8620d; its selftest 85 lines, none WRONG, LD ok):
  - LOOP-T2 (round 373's run 2, ten passes against v9.6g, both at the default timer): 12,000 - 8 B 16.6 ms against
    67.3; 3,000 B +0.0 against +9.9; its due waits 27,616, 0.34 ms late on average, 4.3 ms at worst, 0.04% over 2 ms;
    the idle waits (631-636 in 10 s) and the idle CPU as v9.6g's, the timer armed in 3 idle spells of 20 (frames in
    flight); its CPU during a probe no higher (0.20-0.23 s against 0.25-0.27 s for the same 660 messages).
  - The twelve list parts: 12 of 12 PASS, once each (results\r373\list-diag\).
  - LOOP-T4: MT5 at the default timer 10 of 10 (uplink_peak_kbit 8,000-8,001 of 8,000 shaped); v9.6g there 0 of 3
    (no slot counted: its pacing, never its window, held it; the 30 MB push took 42-47 s, about 5.4 Mbit/s).
  - Owed: v9.6h built in the tree with 5a.16's headers, its selftest and the whole list (the timing parts ten times)
    before a device; LOOP-T3; LOOP-T5 (the founder's yes).
- **In the tree (round 375, 26 Nov 2026):** v9.6h built from the tree with this half, the directory's headers of rounds
  369 and 372 (directory-spec 5a.16, 5a.17) and section 20's ceiling at each carried packet
  (tools\mt-link\patches\v96h-loop.py, v96h-dir.py, v96h-meter.py; tools\mt-link\out\mt-node-v96h.exe 6D86CE3C..,
  -Repro: the same bytes from scratch and from the tree): its selftest 87 lines, LD ok; LOOP-T2 ten passes again with
  round 373's harness: 12,000 - 8 B 16.9 ms against v9.6g's 65.0, none of 27,822 due waits over 2 ms late, idle as
  v9.6g's: MENDED; LOOP-T4 (MT5 ten times) 8,000-8,004 kbit; the twelve list parts 10 of 12 on the build before the
  ceiling's mend (RO10's miss the test's, open item B.49; MT4's the relay now reaching its offer: section 20's mend).
  Owed: the whole list (tests owed 127), LOOP-T5 (the founder's yes).
- **LOOP-T3 run (round 432, 27 Nov 2026; mt-node v9.6s; tools\mt-link\patches\r432-tests.py: test_birthday.py --lt3 N):** each
  pass two cells, port-restricted+symmetric (the hard side's session nominated on its extra socket, `extra>`) and port-restricted+
  port-restricted (both `first>`), 200 messages of 64 bytes one at a time, 20 ms apart, at the default timer: 10 of 10 passes,
  the medians 0.42-0.53 ms against 0.40-0.45 ms, the difference -0.03 to 0.12 ms; on v9.6g (before LOOP-I3, the measure) 0 of 3,
  11.30-11.33 ms against 0.39-0.40 ms: a packet on an unwatched extra socket waited for the loop's next pass.

## 21b. A message after an idle spell goes as one flight (mt-node v9.7g; open item B.47 (g); round 534, 28 Nov 2026; specified before its code)
*Why: round 373 measured the pacer on a link that only exchanges messages (the live link's 512-2,000 B and larger ones): past
its burst of 4 ms of rate (two packets at least) a message goes at cwnd / srtt, and after losses cwnd stays low (it grows only
while the window is full, which a message-only link seldom fills), so about 380 packets a second, +4.8 ms a KB over 2 KB, on
every member. Three options were named; decided here (decision 246, the lane's):*
1. **The rule:** when a session has nothing in flight and nothing to send again, and its last flight was acknowledged at
   least max(srtt, 5 ms) ago, the first flight of what comes next may go at once up to min(cwnd, 10) packets (RFC 9002 7.7's
   limit on a burst: the initial window); the pacer's 4-ms burst holds again from the second packet in flight on. A bulk
   transfer never meets the condition (its window is never empty), so its pacing is unchanged.
2. **Why not regrow cwnd while application-limited:** RFC 7661 keeps a window that was validated, and grows none that was not:
   a window grown on a link that never filled it is a guess the next real burst pays for in loss. The window is not the cost
   here; the pacing of a small flight after idle is.
3. **Why not pace on min_rtt:** srtt above min_rtt is the queue the flow itself makes; pacing faster than its own queue drains
   makes that queue longer. A one-flight burst after idle needs no rate at all.
4. **The test switch MTL_TEST_CWND_MAX=N** (with MTL_TEST; named, a test switch): cwnd never above N, to hold the window low
   (as after losses) for the measure.
- **Failure cases:** a shallow buffer on the path (a throttled line): a burst of at most 10 packets after idle, the initial
  window's own risk, which every first flight already takes; a message larger than cwnd: the rest waits for acknowledgements
  as before (the window full, so it grows: the old rule); an idle spell shorter than srtt: no burst (the last flight's
  acknowledgements may still be coming).
- **Invariant LP-B1:** after an idle spell the first flight is at most min(cwnd, 10) packets at once; in a busy session the
  pacer's burst is 4 ms of rate, as before.
- **Tests:** the selftest's NEW PI (the rule's cases: 8 at a window of 8, 10 at 32, none 10 ms after a drain with srtt 22
  ms, none with something in flight, the 5-ms floor); test_v65.py NEW part 9 (L-K10: two nodes over a 20-ms emulated line
  each way (`shape`, `--timer-ms 1`), the window held at 8, a 12 KB message every 150 ms echoed 40 times: its round trips,
  every echo whole), on v9.7g against v9.7f; the live link's M310 (LOOP-T5) on the night list (the Mac).

## 21c. The loop's class on macOS (round 977, lane L, 9 Dec 2026; open item B.47 (b); mt-node v9.8z; CODE NEVER COMPILED: no Mac build of this source yet)
- **What is known.** macOS puts off the timers of a process it counts as background work (timer coalescing by the
  thread's quality-of-service class; App Nap for an application with no visible window). A node started from a
  terminal or by launchd is not an application in App Nap's sense, and its thread has no class of its own, so its
  short waits (the loop's 2 ms, 21a's wake) may be late on battery or under load. Not measured on the lab's Mac
  (B.47 (b): NOT VERIFIED whether M310's slow messages come from it).
- **The rule (only under `--loop-qos`, off by default; macOS alone, elsewhere the option is taken and does
  nothing).** At the first timer above 0 (`--timer-ms`, the control line `timer`), once a process, the loop's thread
  asks the system's user-interactive class (`pthread_set_qos_class_self_np(QOS_CLASS_USER_INTERACTIVE, 0)`, a plain C
  call of the system's own library: no Objective-C, no framework). Said once in the log (`TIMER: the loop's thread
  asks ...`), or the refusal with its error. Nothing else of the process changes; the proof's workers keep their
  background class (directory-spec 3a.2).
- **Not built, named.** App Nap proper is switched off by Foundation's activity call (Objective-C) or by the
  application's own defaults key, and a launchd job's class by its `ProcessType`: both are the installer's (the
  program's Mac lane), not the node's. No power assertion is taken: it would keep the owner's Mac awake, which the
  network never asks (the device belongs to its owner).
- **Invariant LOOP-I6:** without `--loop-qos` no thread's class is asked for; with it, only the loop's thread, once.
- **Tests:** none can be written here; on the Mac: the start log's `TIMER:` line and `LOOP got_ms` with and without
  the option, on battery (tests owed).

## 22. Our public address from the partners' word, STUN one voice among them (mt-node v9.5o; the audit of 19 Nov 2026, finding 8; specified 19 Nov before its code)
- **The gap.** The network-core plan (4.2) says the introducer tells a device its public address for both doors, so Google's
  STUN servers are not needed; decisions 7 and 38 say nothing may hang on one outside party. The only source of the
  mapped address was a STUN answer (Google's two servers by default), and no partner reported the address it saw. Every
  device's address went to Google, and the hairpin, hard-router and birthday logic hung on one outside service.
- **What a partner already says.** Every sealed P_ECHO (section 3) carries the address and port the check came from, as
  the partner saw it. A check we sent from our first socket to a partner's **public** IPv4 address (not a home address, not
  a relay's stand-in, not IPv6) is therefore an observation of our first socket's public mapping, made from that
  partner's network, and sealed (only the partner itself can lie in it). No new message.
- **The rule (the partners' word).**
  - Each such echo is kept as the observation of its partner's network (`dc_net_of` of the address the check went to: a
    /16, the tests' MTL_TEST_NET4_BITS); one observation a network (the newest), each valid 120 s. Since v9.6o it also
    counts only while its witness holds: the path it came by valid without a break since the echo (section 22c, LV-I1).
  - An address is **the partners' word** when observations of at least two networks name it (the same IP and port), and
    more networks name it than any other address. STUN's latest answer (at most 120 s old) counts as one more
    observer, the network "stun". A tie keeps the address held (no change on a tie).
  - The partners' word, when there is one, sets our mapped address (`MAPPED ip:port (the partners' word: N networks)`,
    with what a STUN change did: the relay registered again, our cards to partners, the seeking sessions announce
    again); a STUN answer that disagrees with a current partners' word is not taken (said once while they disagree).
    With no partners' word, STUN's answer sets it as before. With `--stun none`, the partners' word alone.
  - Hard routers: partners of different networks then see different ports and agree on none: there is no partners'
    word, and STUN's answers (two destinations: section 16) decide as before. Named: the partners' disagreement on ports
    was not used as the hard-router signal itself up to v9.6j; since v9.6k it is (section 22b: the router's kind from
    every voice's port, `--stun2` only a fallback).
  - **Named, not built (v9.5o; closed by section 22b in v9.6k, round 380):** the second door's public address stayed
    STUN's: the second door only receives (and opens itself with packets that die at the next router), so no partner
    sees it; since v9.6k a member asks it (22b), the fallback only while no member answers it. The default `--stun`
    stayed Google's as the node's first voice; since v9.6k `--stun` names only the fallback, asked when the members
    cannot be asked (22b). Which server ships as the fallback, if any, stays the founder's, with the installed program.
- **Failure cases:**

  | Case | Seen | Done |
  |---|---|---|
  | one partner lies about our address | one network | no partners' word from one network; with STUN and another partner agreeing elsewhere, outvoted |
  | partners of two networks lie together | two networks, more than any other | taken (named: two colluding networks among our partners can move our card's address; STUN and every honest partner outvote them) |
  | our router maps per destination (hard) | the partners disagree on ports | no partners' word; STUN as before |
  | the address changes (a new lease, a router's restart) | new echoes from two networks | the new partners' word within one check period of two partners (15 s); read in round 387: the nominated path was never checked (section 4), and the old echoes outvoted the new for 120 s: since v9.6o, section 22c |
  | no partners yet (a first start) | nothing to count | STUN as before; `--stun none`: no mapped address until two partners' echoes |
  | STUN disagrees with the partners' word | the comparison | the partners' word kept; said once while it lasts |

- **Invariant PW-I1:** with a partners' word current, the mapped address is the address observed by the most networks
  (at least two) among the partners and STUN; no single network, STUN included, moves it alone.
- **Tests (written 19 Nov, NOT RUN: gathered for the end):** the selftest's PW line (an echo's address read; one network:
  no word; two agreeing: taken; STUN as a third voice; a tie kept; an observation over 120 s old not counted; a per-
  destination router: no word); NEW tools\mt-link\test\test_partnerword.py (PW1: a node behind a full-cone natbox with
  `--stun none` and three partners on three networks (MTL_TEST_NET4_BITS=32): its MAPPED line names natbox's outside
  address within 30 s, from the partners; PW2: the same with a STUN fake that answers a false address: the partners'
  word kept, the disagreement said once), run_list's `partnerword`.
- **As built (v9.5o; tools\mt-link\patches\v95o-partners.py):** `pw_obs` (by network), `pw_note` (from `v8_echoed`, a
  check of our first socket to a public IPv4 partner), `pw_choose` (the pure rule), `pw_tick` (every second),
  `mapped_take` (what STUN's answer did, now one function with its source in the line), `stun_parse` defers to a current
  partners' word; the status's `pw=` on the PORTS line; the selftest PW.

## 22b. Our address from the members; the public server a fallback (mt-node v9.6k; the program's N-R2, decision 207; round 380's helper, 26 Nov 2026; specified before its code)
- **The gap (read in v9.6j).** The node's only outside voice on its own address was a STUN server named by `--stun`,
  Google's two by default (`stun.l.google.com:19302`, `stun1.l.google.com:19302`), and over IPv6 the same name's AAAA
  (18b). Every device showed its address to that company at its start, every 0.5 s while its address was unknown, every
  25 s after (every 2 s while a session repaired), from its first socket, its second door and each fresh door, and over
  IPv6 every 10 minutes. The founder decided (24 Nov 01:56, «أيوه، من الأعضاء», decision 207; program-spec 6.1 N-R2)
  that a device learns its address from the network's members, a public server only the fallback, named in the privacy
  notice (program-spec 17). Read on the way, and mended here: the IPv4 answers were taken without their transaction id
  (any STUN success from the server's address and port: 18b had the rule for IPv6 only); section 22's observations
  outlived a socket's renewal (a renewed node could take its old address back from them); the fallback's name was looked
  up at every start, so a device whose resolver is Google's public DNS showed its address to Google by the lookup alone.
- **STUN's five jobs, and who does each from v9.6k:**

  | job | v9.6j | v9.6k |
  |---|---|---|
  | (1) the first socket's public address (`MAPPED`) | the `--stun` server's answer; the partners' word (22) when two networks agree | the voices: the partners' sealed echoes (22) and the members' answers, one a network; the fallback one voice more, and only when it is asked (below) |
  | (2) the router's kind (`nat_hard`: sections 8d, 16, 17) | `--stun` against `--stun2`: the same port easy, another hard | every voice's port, by destination: two destinations that saw the same port easy, two that saw different ports hard |
  | (3) the second door's address (`DOOR2`; every node's, a keyed one too: its local secret keeps seek mode's gates; none only with MTL_NO_SPLIT) | `--stun` asked from the second door | the panel's first member asked from it; the fallback only while that goes unanswered |
  | (4) a fresh door's address (17) | `--stun` asked from the door | the panel's first member that answered in the last 60 s; else the fallback |
  | (5) the router's mapping kept alive | the 25-s request (2 s while a session repairs) | the same beat, to the members; the sessions' own packets as before |

- **The direction (the round's brief) judged.** Kept: STUN's Binding (RFC 8489) is the form, members answer it, and every
  client path of the node keeps working with another server list; no new message of the link. Changed, each for a reason:
  1. *Partners are voices by their sealed echoes, never asked by STUN.* A partner's P_ECHO already says where our check
     came from (22), sealed: only the partner can lie in it. A STUN answer is in the clear: a box on the path can rewrite
     it. Asking a partner by STUN would add a weaker copy of a voice the node already holds. The members asked by STUN
     are those the node reaches unasked (below), which the second door and the fresh doors need anyway: a partner behind
     a router lets in only the first socket's packets.
  2. *The router's kind from every voice.* The partners' echoes and the members' answers each name the port our router
     gave one destination: RFC 5780's mapping test with as many servers as there are voices. `--stun2` is a fallback.
  3. *A request is never smaller than its answer.* A member answers only a request at least as long as its answer (QUIC's
     rule, RFC 9000 8.1, as the relay's key question in 8d): the member request carries RFC 5780's PADDING (0x0026), 44
     bytes in all; the answer is 32 (IPv4) or 44 (IPv6). A plain 20-byte request (any other STUN client, v9.6j) gets
     nothing from a member.
  4. *The transaction id on IPv4 too*, from the system's random source, checked: 18b's rule (V6-I8) for both families.
  5. *The fallback's name is looked up only when it is first needed*, in the helper thread (as STUN6's), never at the start.
  The brief's order of servers (partners with public addresses, the relay cache's PROVED relays, the directory's cached
  members) becomes: the relays that answered our key question (PROVED first), then the directory's cached members marked
  reachable; the relay cache feeds the first (its addresses are asked their key at the start, 8d).
- **Who answers (the responder).** Every node whose relay offer is on and whose month's ceiling is not reached
  (`relay_on()`: RM1, MT-I2; the owner's offer is his word on what his device does for others, member-offer-spec), on its
  first socket and its IPv6 socket; never on the second door or an extra socket (they only receive: 16, 17). A node behind
  a router answers whoever its router lets in; whom to ask is the asker's choice (below). Nothing is kept of a request but
  its source's bucket. An answer is not "sent to" for 8d's measure (as the key answer: a stranger that asked our address
  and then registers still proves us reachable).
- **A STUN message, told apart from the link's packets on one socket** (`ms_form`, MS-I7): 20 to 548 bytes; its first
  two bits 00 (RFC 8489 6; RFC 7983's first-byte rule); the magic cookie `21 12 A4 42` in bytes 4-7; the length field
  (bytes 2-3) the size less 20, a multiple of 4; its attributes (type 2 bytes, length 2, the value padded to 4) ending
  exactly at the end. Every packet of the link begins with an ASCII letter (`M`: MTL2, MTL3, MTR1, MTR3, MTD3B; `d`: the
  DHT), first bits 01. The directory's Q is 1,200 bytes, and its answers come only from an address with a Q of ours
  waiting; a random packet passes the form with odds under 2^-48. The test runs after the router's port-mapping answers
  (by their source) and the lab's filters, before the directory's and the DHT's lines; on the IPv6 socket inside its
  receive rule (below).
- **The request a member answers:** `ms_form`, the type `00 01` (a Binding request), at least 32 bytes on IPv4 and 44 on
  IPv6, its source within the limits. **The member request** (what v9.6k sends to a member), 44 bytes:
  `00 01 | 00 18 | 21 12 A4 42 | id (12) | 00 26 | 00 14 | 20 zero bytes`. **The fallback request**, 20 bytes as before:
  `00 01 | 00 00 | 21 12 A4 42 | id (12)` (no attribute: a server that does not know PADDING, a comprehension-required
  type, would refuse it: RFC 8489 7.3.1). The id: 12 bytes from the system's random source (os_random), at every request.
- **The answer**, nothing else in it (no SOFTWARE: the program is not named). IPv4, 32 bytes: `01 01 | 00 0C | 21 12 A4
  42 | the request's id | 00 20 | 00 08 | 00 01 | port XOR 0x2112 | address XOR 0x2112A442`; IPv6, 44 bytes: `01 01 |
  00 18 | cookie | id | 00 20 | 00 14 | 00 02 | port XOR 0x2112 | address XOR (cookie | id)`: the source's address and
  port as the request came, to that source, from the socket it came in on.
- **The limits** (a forged source must get nothing worth having): a token bucket a source (an IPv4 address; an IPv6 /64)
  of 4 answers a second holding 8; one bucket for all sources of 200 a second holding 200; the sources' table at most
  4,096 (cleared when full: the all-sources bucket still holds). A request beyond a bucket: dropped, `limited`; too short:
  `short`; a STUN message that is no Binding request nor an answer: `bad`. So no answer is bigger than its request
  (MS-I4), and a victim whose address is forged gets at most 4 packets a second, each no bigger than what was sent.
- **The servers.** Each second the node lists them, in this order:
  1. the relays that answered our key question in the last 180 s ('k': we reached them unasked; v6's keyless relays:
     those live, 'r' answered in 45 s), PROVED first ('k' flag bit 1), then by the key question's round trip (8d's rank);
  2. the directory's cached hints marked reachable (`dir.cache`'s sixth field: the card's field 14, proven by a
     dial-back, directory-spec 13), in the cache's order (10.8).
  Never: an address of ours (our host's, our bound one, our held public IP: a router's hairpin answers with our own
  address), a home or private one (its answer is our inside address), a relay's virtual address, an IPv6 stand-in, a
  mute server. **Mute:** three requests from the first socket unanswered over at least 3 s: left out for 10 minutes (a
  table of 256; an old node, which drops a STUN request, is mute after 3 s). **The panel:** the first three in that order
  of three different networks (dc_net_of: a /16), filled while under two with others of different IPs.
- **The beat** (v9.6j's, unchanged): at the start, at once when the panel gains a server, every 0.5 s while our address
  is unknown (at most 20 times), every 2 s while a session repairs, else every 25 s (the mapping kept alive). At each beat
  each panel server gets one member request from the first socket, and the second door one to the panel's first. An
  answer is taken only from the address its request went to, on the socket it left from, with an id sent there in the
  last 30 s, once (MS-I6; the ids: at most 64, the oldest out).
- **The voices** (section 22 widened): each network's newest observation of our first socket's public address, valid
  120 s: a partner's sealed echo (22: a check of our first socket to a public IPv4 partner); a member's answer (its
  network); the fallback's answers, one voice (the network `fallback`: its first server's answers; one operator is one
  voice, as 22's "stun"; its second server's answers serve the kind alone). Beside the voices, a table of 64 keeps each
  destination's (its address and port) newest observation: the partners' echoes, the members' and both fallback servers'
  answers. An observation from a destination at our own public IP is not a voice (a hairpin). A socket's renewal
  (`rebind`, RENEW) forgets every observation, the kind and the ids (they were the old socket's). Since v9.6o every
  observation, a voice or a destination's, counts only while its witness holds (section 22c, LV-I1): read every rule below
  over the observations that count.
- **The address** (`ms_choose`, at every answer and every second):
  1. *the word:* an address named by at least two networks and by more networks than any other: taken (`MAPPED a (the
     partners' word: N voices)` when every one of them is a partner's echo, `(the fallback's word: ...)` when every one is
     the fallback's, else `(the members' word: N voices)`); when the word first names the address already held, said once
     ("held already");
  2. *no word:* the held address stays while the current observation of any destination names it (the destinations'
     table: a tie keeps it; a hard router's ports, one a destination, keep it, even with two servers in one network,
     whose network voice is only the newer of the two);
  3. *nothing held, or the held named by no current observation:* the newest observation's address (`(1 voice: ...)`,
     or `(N voices, no word: the newest, ...)`).
  A clear answer (a member's, the fallback's) that disagrees with a current word is not taken; said once a server while
  it disagrees (22's line; v9.6k's first build said it at each beat, run 1b), forgotten when the word ends.
- **The router's kind** (`ms_kind`, at every answer and every second; replaces v9.0's `--stun` against `--stun2`): from
  the destinations' table, each destination IP's newest current observation (two ports of one IP are one destination: a
  router that maps per destination IP gives them one port) that names our held public IP: two destinations that saw the same port: easy (0); two or
  more that saw different ports and no two the same: hard (1); else the kind stays as it was. It is unknown (-1) again
  when the held IP changes or the sockets are renewed (the kind is the router's behind that address). A liar can only
  claim another port (it cannot know which port another destination saw): it can make an easy router look hard, never
  the reverse, and two destinations that agree outvote it.
- **The fallback** (`--stun`, and `--stun2` when given; Google's two by default until the founder decides: the round's
  proposals). Asked from the first socket only while the first socket is **short of members** (no current member voice,
  a partner's echo or a member's answer; or the kind unknown with fewer than two member destinations current; since v9.6x
  current means its witness holds, or it is at most 30 s old: 22d) and only
  once that has lasted 3 s (since the start, or since the members fell short: MS-I2) while something could still answer:
  a relay candidate (answered or not yet), a reachable hint, a session (a partner sought, a dial). With none of them it
  is asked at once: nothing could answer, and waiting would only make the node late (v9.6k's third build waited 3 s for
  nothing: a lone member relay reached TRIAL 3 s late, after a stranger's relays lookup, whose next one is 30 s later:
  test_relayoffer's RO10, run 4). Then each fallback server gets a
  request at each beat; the moment the first socket is no longer short, none. The second door asks the fallback only
  while its member requests have gone unanswered for 3 s (or the panel has been empty 3 s after the start); a new first
  member of the panel gets its own 3 s (v9.6k's first build carried the old one's over and asked the fallback in the
  beat it first asked the new one: run 1b); a fresh door only when no panel server answered in the last 60 s.
  - *States:* UNUSED (no fallback configured, `--stun none`; or the first socket not short); WAITING (short, under 3 s, and
    something could answer); USED (short for 3 s or more, or short with nothing that could answer: asked at each beat).
  - *Said:* each USED after an UNUSED or a WAITING (the first of a run included): `STUN: short of members for 3 s (N
    server(s) known, V voice(s), D destination(s), the kind K): asking the fallback ... (link-path-spec 22b; the privacy
    notice names it)`, and its end: `STUN: the members answer
    ...: the fallback is no longer asked`. A door's request to the fallback: said, and counted apart (`fb_door`).
  - *The event* (link-spec 12's table): `fallback`, `state` "used" or "unused", `why` (for people): "used" when the first
    socket's or IPv6's fallback becomes USED or a door asks it, "unused" when neither is USED and no door asked it in the
    last 30 s (EV-I3: once a change).
  - *Its name looked up* (getaddrinfo, in the helper thread) when it is first needed; after a failure again every 10
    minutes (said once); never at the start.
- **IPv6 (`--stun6`, 18b).** The members over IPv6 are the partners' valid IPv6 paths (a 240 stand-in with an echo on it:
  section 12): STUN6 asks the first two of two /48 networks with the member request, at 18b's rhythm (at once, again 3
  and 6 s later while unanswered, then every 10 minutes; at once when the first such path changes); an answer is taken
  from that stand-in with an id sent to it in the last 30 s, once (V6-I8 widened to the members, MS-I6). The `--stun6`
  server (by default the fallback's name, for AAAA) only when a partner has an IPv6 path and no partner answered over
  IPv6 in the last 660 s (one period and a margin), for 30 s; looked up only then. The responder answers over IPv6 too
  (family 0x02, 44 bytes), from inside the IPv6 socket's receive rule, so no stand-in is made for a requester: 18a's door
  (V6-I2) is unchanged but for one thing: a STUN answer from a pair's endpoint we asked passes as that endpoint's stand-in.
- **The second door's address has no partner's word (round 442; open item B.51 (b); weighed, not built):** the first
  socket's address is voted by the partners' sealed echoes (22) and a lying fallback is outvoted there; the second door's
  comes from a STUN answer on it alone (a member's, else the fallback's after 3 s), so with no member answering a lying
  fallback names it. Weighed: the second door checks home addresses only (its paths are the private ones, section 4: a
  public sender's packet on it is taken as a path of the first socket), so no partner ever echoes a check of it from outside,
  and there is no sealed word to weigh; making one needs a public check from the second door, a new path kind, and behind a
  router that maps per destination the partner's word differs from the server's honestly. What a lie costs there: the hello's
  'R' (W-I1) names a second door that does not exist, so a partner's knocks to it are lost while the first socket carries
  the session (the second door is an extra way in, never the only one); the fallback is asked on the second door only after 3 s
  of unanswered member requests (or an empty panel), so a lying fallback acts only where no member answers. Named, with the
  first socket's rule (decision 221, choice 1) unchanged.
- **Its IPv6 parts in the emulation (rounds 441 and 443, 28 Nov 2026; open item B.51 (a); test_ipv6first.py's F6-8 on mt-node
  v9.6w):** with a v9.6w partner the node's member requests over IPv6 answered (srv6_sent 2, srv6_ok 2; the partner's served6
  2) and the `--stun6` server never asked in 45 s; with a v9.6j partner (no IPv6 responder) none answered (srv6_ok 0), the server
  asked 30.3 s after up ("asking the fallback": 22b's 30 s) and answering (stun6_ok 2). No mapped6 in either: the emulated
  firewall translates no prefix, and 18b takes none when the outside sees our own address.
- **`--stun none`:** no fallback at all (IPv4; and IPv6 unless `--stun6` names one): the members' voices alone; with no
  member, no address (as 22's `--stun none` with no partner). **`--router-kind`** (link-emulation-spec 12) is unchanged:
  a lab tool that names its own two servers.
- **What it costs.** A member's answer: 32 or 44 bytes for a request of 44; the asker: three 44-byte requests every 25 s
  (about 5 bytes a second); the responder's table: 4,096 entries at most.
- **Status:** a line `STUN servers=N panel=N asked=N answered=N mute=N voices=N dests=N kind=easy|hard|? fallback=
  unused|waiting|used fb_sent=N fb_ok=N fb_door=N served=N served6=N short=N limited=N bad=N srv6_sent=N srv6_ok=N
  fb6=unused|waiting|used`.
- **Failure cases:**

  | Case | Seen | Done |
  |---|---|---|
  | a first start (no cache, no relay found yet) | no server for 3 s while a partner is sought; nothing known and no partner sought | the fallback asked after the 3 s, or at once with nothing to wait for; said, the event "used"; members found later end it at the next beat ("unused") |
  | every known member an old node (v9.6j drops a STUN request) | three requests unanswered over 3 s, each | each mute 10 minutes; the fallback after the bound, said |
  | a member lies about our address | its network names another one | outvoted by two networks that agree (the partners' echoes count); alone and first, it is held until a second voice disagrees and a third agrees with that one (named: a held lie needs two honest voices to move it) |
  | a member lies about our port alone (to make us "hard") | its port differs | with two destinations that agree: easy; with it and only one other: hard (named: then no relay offer and the hard side's role in a search, until a third destination) |
  | two members of one network | one network | one voice (the newest) |
  | a forged answer (an off-path sender) | its id was not sent there | dropped, `bad` |
  | an answer replayed | its id taken already | dropped, `bad` |
  | our router maps per destination (hard) | each destination another port | no word; the held address stays while a voice names it; the kind hard from two destinations |
  | our address changes (a new lease) | the voices name the new one at their next answers | the word moves within one beat of two networks (25 s; 2 s while a session repairs); a hard router's held one when no current voice names it; read in round 387 (B.53): the fallback's last answer and a dead path's echo still counted and kept the old address two minutes: since v9.6o only the voices whose witness holds count (22c) |
  | a member answers, then goes | its requests unanswered | mute after 3 s; the next in order joins the panel and is asked at once |
  | the fallback's name does not resolve | the lookup fails | said once, tried again every 10 minutes; the members' voices only |
  | `--stun none` and no member | no voice | no address (as before with no partner) |
  | a flood of requests from one source (forged or not) | its bucket | 8, then 4 a second answered; the rest dropped, `limited` |
  | a flood from many sources | the all-sources bucket | 200 a second in all; the answers counted in the meter (MT-I1) |
  | a request of 20 bytes (v9.6j, any other client) | shorter than its answer | not answered, `short` |
  | the relay offer off, or the month full | `relay_on()` false | no STUN answered (as nothing is relayed) |
  | a socket renewed (RENEW, `rebind`) | a new port | every observation, the kind and the ids forgotten; asked at once |
  | a partner on our home network (its address private), or at our own public IP | not a public destination | no voice (22's rule; the hairpin rule) |
  | an IPv6 partner lies about our IPv6 address | one voice over IPv6 | taken as mapped6 (named: one voice; its own path still works by the seen address, others' checks to the false address fail, the IPv4 ways go on) |

- **Invariants:**
  - **MS-I1** (members first): while the first socket is not short of members, no request goes from it to the fallback;
    the second door asks the fallback only after 3 s of unanswered member requests (or an empty panel 3 s after the
    start), a fresh door only with no member answered in 60 s.
  - **MS-I2** (the bound): while something could answer (a relay candidate, a reachable hint, a session), the fallback
    is never asked by the first socket within 3 s of its falling short of members (the start included); with nothing
    that could answer it is asked at once.
  - **MS-I3** (said): every request to the fallback is counted; every period of its use is said once, with the
    `fallback` event, and its end too.
  - **MS-I4** (no amplification): a member's answer is never longer than the request it answers; a source gets at most
    8 + 4t answers in t seconds, all sources together 200 + 200t.
  - **MS-I5** (the word): PW-I1 widened: with a word current, our address is the one named by the most networks (at least
    two) among the partners, the members and the fallback; no single network moves it alone. Since v9.6o over the
    observations that count (22c, LV-I4).
  - **MS-I6** (the answer is ours): an answer is taken only from the address its request went to, on the socket it left
    from, with its id, at most 30 s old, once (V6-I8 for both families and for the members).
  - **MS-I7** (told apart): no packet of the link is read as STUN, and no STUN message reaches the link's, the DHT's or the
    directory's code.
  - **MS-I8** (the kind): hard only when two destinations saw our held IP with different ports and no two the same; easy
    only when two saw the same.
- **Tests:** the selftest's MS line (pure: the member request's 44 bytes; the answers for IPv4 and IPv6 read back by the
  client's own readers to the source; a 20-byte request, another type, a cut attribute, a length field that lies, a
  549-byte message and a first byte of 0x40 refused; `MTL3`, `MTR3K`, `d1:`, a 1,200-byte Q not STUN; the buckets: 8
  then 4 a second for one source, 200 for all, a short request; the panel: PROVED first then the quickest, then the
  hints, one a network, filled to two by IP; the address: one voice, a word, a tie keeping the held, the newest when the
  held is named by none, an old voice not counted; the kind: the same port easy, different hard, a liar's port with two
  agreeing easy, another IP not counted, an old one not counted; the fallback's states: short, 3 s, not short, none
  configured). NEW tools\mt-link\test\test_memberstun.py: MS1 the answer (no bigger, the source, short and bad refused,
  nothing named); MS2 the limits (one source's flood, many sources' flood, an asker answered after); MS3 members only (an
  easy home and a symmetric one, two members on two networks: the address and the kind from them, nothing to the fallback,
  no `fallback` event); MS4 the fallback (old members that drop STUN: mute, the fallback after 3 s and not before, said
  once, counted as the fallback counted it; a member given later: "unused", no more requests; MS4c a lone node, nothing
  that could answer: the fallback at once, "nothing to wait for" said once); MS5 a lying member and a
  lying fallback outvoted; MS6 a fresh door's address from a member with no fallback at all (port-restricted + r133: both
  directions direct); MS7 every EV1 line of the runs a known event of v9.6k's table, none with an address. The timing
  parts (MS3's "nothing to the fallback", MS4's bound) ten times. Then test_partnerword, test_relayoffer, test_dial,
  test_events, test_ctlauth, test_birthday and test_freshdoor once each on v9.6k (registered first).
- **As built (v9.6k; tools\mt-link\patches\r380-members-stun.py, on v9.6j):** the responder `ms_form`, `ms_type`,
  `ms_answer4`, `ms_answer6`, `ms_admit` (the buckets), `ms_serve4` (the first socket), `ms6_rx` (inside v6_class, the
  IPv6 receive rule; `v6_send_raw` sends its answer with no stand-in); the client `ms_request`, `ms_send` and its ids
  (`ms_tx`), `ms_in` (every STUN message of the first socket, the second door and the extra sockets: the dispatch's one
  line before the directory's), `ms_list_tick` (every second: the servers from `relays` (`t_k`, each 'k''s time) and
  `ms_hint_cands` (dir.cache), `ms_order`, `ms_pick`, the mute ones, `fb_tick`), `ms_beat` (v9.6j's beat; it takes the
  fallback's state as of that moment, `fb_tick`, so no beat asks the fallback in the second after the members began to
  answer: MS-I1; v9.6k's second build took the last second's), `fd_stun_send`
  (a fresh door's), `ms_choose` and `ms_kind` (pure), `ms_decide`, `ms_kind_update`, `pw_note` widened (the source, the
  destination, `ep_obs`), `fb_rule` (pure), `fb_ready` (the lookup in the helper thread, noticed at the loop's next pass: the fourth build noticed it at the
  next second, and test_relayoffer's RO10 lone member reached TRIAL 1 s after its start, after a stranger's first relays
  lookup, run 6b), `fb_ev_sync` (the event),
  `ms_renewed`, `ms_status_line`; IPv6: `stun6_member`, `stun6_to`, `stun6_take` checking where an answer came from,
  `stun6_tick` with the members first and the fallback's states. The rs_tick hold at the start waits for the kind from
  the members too. The selftest's MS line. Built as tools\mt-link\out\mt-node-v96k.exe (-Repro).
- **Named, not built:** a fresh door's request is the fallback's first need on a node that never needed it: the lookup
  starts then and that try has no answer (the next try, a minute later, asks); the IPv6 parts (the responder over IPv6,
  the partners asked over their IPv6 paths, the `--stun6` fallback's states) are checked by the selftest only, their
  emulation case (fw6net) owed; a node with no cache and no partner starts no relays' lookup for its address alone (it seeks
  relays when it seeks a partner or is an open member, 8d); the DHT's bootstrap servers (BEP 5's routers, `--dht-boot`'s
  default) see every node's address at its start (the privacy notice must name them as it names the fallback: the round's
  proposals); mapped6 is one voice (the failure table); the fallback's server, and whether a release ships one, are the
  founder's.

## 22c. The voices that still count: our address after a router's restart (mt-node v9.6o; open item B.53; round 387's helper, 27 Nov 2026; specified before its code)
- **The fault (test_strangers' ST8, found in round 386).** The head's router restarts while its pair is up direct, so its
  first socket gets a new public port; ST8 asks the pair up again within 15 s. It passed on v9.6j (up again after about
  6 s) and failed on v9.6m and v9.6n (round 386's run 4c); round 387's run 1 bisected it: v9.6j 3 of 3 (5.7, 5.8 and
  5.7 s), v9.6k, v9.6l, v9.6m and v9.6n 0 of 3 each, so it is v9.6k's (section 22b). Read in v9.6n's code and ST8's head log
  (results\r386\files\strangers-234358\st8h-0.out), the head's voices at the restart were three:
  1. *the fallback's:* it answered at the start (USED); once the members answered it was no longer asked (MS-I1), yet its
     last answer stayed one voice for 120 s (22b: "each network's newest observation, valid 120 s"): a voice that could no
     longer see a change;
  2. *the member's echo* (the pair's partner): its path died with the old mapping (the member's router lets in only what
     comes from the port it last saw); the session went QUIET 3 s after the restart and its paths were reset (section 6),
     but the echo still counted for 120 s;
  3. *the relay member's answer*, asked afresh at the repair's beat: the new address.
  Two voices of two networks named the old address against one for the new: "the members' word kept", the MAPPED line
  unchanged for about two minutes. With the fallback's voice gone, 22b's second step (no word: the held address stays while
  an observation names it) would still have held it until the partner's echo aged. v9.6j had one clear voice, STUN, asked
  at every beat, and with no partners' word it took STUN's answer, so it moved at once. On the network: a device behind a
  home router that restarts, or whose lease changes, would keep its old address in its published card (field 11), its
  hellos and its relay registrations for two minutes or more, unreachable directly and its strangers' dials failing.
- **Read on the way, the same root:** since v9.5o a partner's echo is renewed only by a check, and the nominated path is not
  checked (section 4: its echoed KEEPs keep it valid, and they carry no address). So a partner whose nominated path is the
  only valid first-socket path to its network (behind a router that drops what comes unasked to its second door, as most
  homes do) stops being a voice 120 s after that path's last check: in a long session the members alone vote, and a node
  whose only member lies takes the lie once its partners' echoes age (PW-I1's protection by the partners lapses). As
  measured in round 387 (runs 4b and 4c): where the partner's second door is open (outside every home), our first socket's
  path to it is a standby, checked every 15 s, and its echo renews the partner's voice on any version (PW3); with no second
  door, v9.6n took the lie (PW3b).
- **The principle.** An observation of our mapping is evidence only while its witness still shows that mapping: the path it
  was made on still carries both ways, or the server that made it is still asked and still answers. Evidence whose witness
  failed, or that is no longer asked for, is withdrawn. Withdrawal names no address: it only takes a voice out of the count,
  and 22b's rule decides with the voices left.
- **The rule (`lv_counts`, at every decision: every second and at every answer):** an observation (a network's voice in
  22b's count and a destination's entry in its table, both) counts only while:
  1. it is at most 120 s old (22, unchanged); and
  2. its witness has held without a break since it was made:
     - *a partner's echo:* the path it came by (our first socket to that partner address, in any session) is valid
       (section 2) and has been since before the echo (the path's "valid since" not after it). A repair (section 6, QUIET)
       resets every path of its session, so a session that goes QUIET withdraws its partner's voice at once; a path that went
       invalid and came back counts again only by a new echo;
     - *a member's answer:* the member has been on the panel without a break since before the answer (22b: asked at every
       beat), and no request we sent it after the answer has gone unanswered for 3 s;
     - *the fallback's answer* (either server's): the fallback has been asked (USED, 22b) without a break since before the
       answer. When the members suffice it is not asked, and its answers stop counting then.
  22b's count (one voice a network, the newest; the word; no word: the held address stays while an observation names it,
  else the newest) and its kind are read over the observations that count. With none counting, the held address stays.
- **The refresh (section 4 amended; `lv_refresh_due`):** a valid first-socket path to a public partner address is checked
  again once its last echo is 90 s old, the nominated path too, and every 15 s while that check goes unanswered (section
  4's pacing, a stranger's credit unchanged). So a partner whose path works stays a voice (90 + 15 < 120), and a partner
  that sees a new mapping of ours says so within 90 s even when nothing breaks. Its cost: one CHECK and its ECHO a partner
  every 90 s (under 2 bytes a second a partner).
- **Unchanged:** the servers, the panel, the beat, the buckets; the fallback's states and MS-I1 (whether the first socket is
  short of members still counted every observation of 120 s here, so when the fallback is asked did not change: named below;
  since v9.6x, 22d); the
  hairpin rule; a renewal's forgetting; mapped6. No new message, no wire change.
- **States of one observation:** COUNTING (at most 120 s old, its witness holding); WITHDRAWN (its witness broke: the path
  reset or invalid, the member off the panel or silent 3 s, the fallback no longer asked; it never counts again, only a new
  observation of that network or destination does); AGED (over 120 s; erased at 600 s, as before). A new observation of the
  same network (or destination) replaces it, COUNTING.
- **Said:** a MAPPED line that moves the held address where v9.6n's count would have kept it ends `; the voices for the old
  address no longer count (link-path-spec 22c)`; the STUN status line gains `counting=N withdrawn=N lv_moves=N` (the network voices that
  count; those at most 120 s old that do not; the moves so made).
- **Failure cases:**

  | Case | Seen | Done |
  |---|---|---|
  | our router restarts (a new port or IP), the partners' routers let in only the old port | their sessions repair within 3 s (section 6); the members, asked at the repair's beat, name the new | the partners' and the frozen fallback's voices withdrawn; the members' word, or the one member's voice, taken at its answer |
  | the same, the partners on open or full-cone routers | their echoes, checked again at the repair, name the new | their voices move: the new word |
  | the same, no session at all | the next beat | the members' answers at that beat (25 s) |
  | the same, the fallback the only voice (no member) | it is USED, asked at every beat | its answer taken, as v9.6j's STUN |
  | the fallback answered at the start; the members suffice now | it is not asked | its answers no longer count |
  | a member lies, the partners healthy | its network names another | outvoted by the partners (renewed every 90 s: LV-I5) and the honest members |
  | a member lies; one other voice that counts names the held address | a tie | held |
  | a member lies and is the only voice that counts | one voice | taken (the named weakness below) |
  | a partner's check lost once | the path still valid (its KEEPs) | its voice still counts; checked again 15 s later |
  | a partner's session repairs for the partner's own reasons (its router restarted) | its paths reset | its voice withdrawn until its next echo; nothing moves unless the voices left say so |
  | a member silent 3 s (gone, or its answers lost) | a request unanswered 3 s | its voice withdrawn (mute after three over 3 s, 22b) |
  | a member leaves the panel (muted, or others ranked before it) | not asked | its voice withdrawn |
  | a lying member ranks into the panel | one place a network | at most one honest member's voice withdrawn; the others and the partners hold (LV-I4) |
  | every observation withdrawn | nothing counts | the held address stays (LV-I2) |
  | a hard router | each destination its own port | as 22b, over what counts: the held kept while its own destination counts, else the newest |
  | a socket renewed | a new port | every observation forgotten (22b) |

- **Invariants:**
  - **LV-I1** (witnessed evidence): an observation counts only while it is at most 120 s old and its witness has held since
    it was made: the path it came by valid without a break; the member on the panel without a break and no request since
    unanswered for 3 s; the fallback asked without a break.
  - **LV-I2** (withdrawal names nothing): withdrawing an observation never sets an address. With nothing counting, the held
    address stays; a move needs an observation that counts (the word, or the newest when none that counts names the held).
  - **LV-I3** (a change taken): when the first socket's public address changes and every observer of the old one has lost
    its witness, the first observation of the new one that counts sets it, alone or as the word. With sessions through the
    restarted router that is one repair (3 s) and the beat that follows it (the panel asked at once): in ST8's frame within
    15 s of the restart.
  - **LV-I4** (no lone network; PW-I1 and MS-I5 kept): withdrawal follows only our own paths, our own requests, our panel and
    our fallback's state. Another network can take one panel place (one a network) and so withdraw at most one member's
    voice, never a partner's nor the fallback's, and it cannot make a path of ours fail. So with a word current no single
    network moves the address, and against one counting voice that names the held address it makes a tie, which keeps it.
  - **LV-I5** (refreshed): a valid first-socket path to a public partner address is checked whenever its last echo is 90 s
    old, and every 15 s while that check goes unanswered; a partner whose path stays valid stays a voice.
- **Weighed, not taken:**
  1. *A shorter life (30 s for every voice):* a dead witness would still hold the address 30 s, and the partners' voices on
     nominated paths would lapse four times sooner, lowering PW-I1's protection.
  2. *A round at each disagreement:* when a voice names another address, every voice asked again at once, and 3 s later only
     those heard since counted. It covers a partner whose path stays valid across a change of ours, which the rule here leaves
     to that partner's next check (90 s at most); none seen: a change of our mapping stops the partner's KEEPs reaching us,
     so the session repairs within 3 s. It costs a 3 s hold at every honest change, a check of every partner whenever a liar
     answers, and more states. Named, not built.
  3. *Forgetting every observation when sessions repair together* (as a renewal does): a Wi-Fi pause would forget the honest
     voices and let the first answer, a liar's too, decide.
  4. *Asking the fallback for a third voice whenever one voice alone would move the address, or two tie:* it closes the
     weakness below, but the public server would then see our address at every router restart and whenever a member lies;
     decision 207 puts it last. The founder's (round 387's report); not built.
- **Named weakness:** one honest voice and one lying network alone: when the honest one is withdrawn (its session repairing
  for its own reasons), the liar's address is the only one that counts and is taken, and the tie that follows when the
  honest voice returns keeps it (22b's "alone and first": two honest voices move it back). As before, two colluding networks
  can move the address (22). The short-of-members test still counted a member silent or off the panel for 120 s, so a node
  whose members all went quiet asked the fallback up to 120 s late (as v9.6k): asking it sooner shows our address to the
  public server sooner, a privacy question, not changed here; decided by decision 248 (a) and built in v9.6x: 22d.
- **Tests:** the selftest's LV line (pure: v9.6n's count of round 386's ST8, the fallback's and the partner's old voices
  against the member's new one, keeps the old address, and the rule takes the new; the old word dropped when its paths fail;
  a path valid again but not since the echo not counted; one lying network still cannot move a word of two, nor a tie; the
  fallback not asked not counted, asked since counted; a member silent 2.9 s counted, 3 s not; off the panel not counted;
  nothing counting keeps the held; the refresh due at 90 s on the nominated path, not under 90 s, not on a relay path, an
  IPv6 stand-in, a home address or an invalid path); test_strangers' ST8 ten runs (`--runs 10`; NEW `--st8-cap S`, the
  wait's bound, 30 s by default, for the measure on v9.6n); test_partnerword NEW PW3 (a lying member with three healthy
  partners, 150 s: the address never the lie; the partners' echoes renewed after 90 s; as built also the liar still asked in
  the hold's last 50 s), and as built PW3b, the same with partners that have no second door (MTL_NO_SPLIT=1: the nominated
  path the only one to each partner, so only the refresh renews its voice; counting= at least 4 on v9.6o); PW4 (X's router restarted, two partners behind port-restricted homes and one member) was not built:
  in that frame the partners look the restarted node up again on the DHT and renew their echoes, so it would not show the old
  voices' hold, while ST8's member never looks a stranger up (ST8 is the restart's case); then test_partnerword, test_memberstun
  (its timing parts ten runs), test_relayoffer, test_dial, test_events, test_ctlauth, test_birthday, test_freshdoor and
  test_strangers whole, once each.
- **As built (v9.6o; tools\mt-link\patches\r387-node.py, on v9.6n):** `lv_counts` (the pure rule), `lv_filter` (the
  witnesses read once a decision: every session's valid first-socket paths and their "valid since", the panel's `t_panel`,
  the fallback's `lv_fb_used_t`), `PwObs.d` (the witness's address: `pw_note`'s destination), `MsSrv.t_panel` (set by
  `ms_list_tick`), `lv_fb_used_t` (set by `fb_tick` at USED), `Path8.t_echo` and `lv_refresh_due` (`v8_tick`'s scheduler takes
  the nominated path once it is due; its next try 15 s later), `ms_decide` and `ms_kind_update` over what counts, the "kept"
  line's mask over what counts, the STUN line's `counting= withdrawn= lv_moves=`, the selftest's LV line. Built as
  tools\mt-link\out\mt-node-v96o.exe (-Repro), sha256 296bbb9ce13259a13a8d1e2a8b6fd62b27db22645d8434a6bac57c62514b0a5c.
  Measured in round 387 (results\r387\): ST8 10 of 10 on v9.6o, up again 4.7-4.8 s after the restart (v9.6j 5.7-5.8 s); on
  v9.6n the old address kept until 119.9, 120.3 and 119.9 s after it (run 3b, the wait's bound 150 s: the fallback's last
  answer aged at 120 s, then the partner's echo). Read in the logs: on v9.6o no word stood before the restart (the fallback no longer asked from
  the start's second second; the relay member first answered after the restart), so the partner's echo alone held the
  address, and the repair withdrew it: the member's answer moved it at once, "(1 voice: a member); the voices for the old
  address no longer count (link-path-spec 22c)". PW3 (a lying member on the panel, three healthy partners, held 141 s after
  the word): the lie never taken after the word on v9.6o (counting=4 at the end), and on v9.6n too, each partner's second
  door giving a standby path whose checks renewed its voice (run 4b: a miss of the reading above, mended there); PW3b (no
  second door): v9.6o kept the partners' word (each nominated path checked once more at 90 s, counting=4), v9.6n took the
  lie 120 s after the partners' only echoes (run 4c).

## 22d. Short of members by the session's liveness bound (mt-node v9.6x; round 520; open item B.54 (b); decision 248 (a); specified before its code)
- **Why.** 22b asks the fallback only while the first socket is short of members. v9.6k to v9.6w count a member's answer or
  a partner's echo as current for its whole life, 120 s, whether or not the member still answers or the partner's path still
  holds (22c's witnesses decide which voices name the address, not whether the node is short). So a node whose members all
  fell silent (gone, or their answers lost) asked the fallback up to 123 s late, and for those two minutes nothing outside
  spoke for its address: a router's restart in them was taken late. The fallback's privacy cost (the public server sees our
  address, decision 207) is the same whether it is asked at 30 s or at 120 s; the person's wait is not (decision 248 (a):
  speed first).
- **The rule** (`ms_short_keeps`, pure). One observation, a voice or a destination's, keeps the first socket from being short
  of members while it is at most 120 s old and its witness holds (LV-I1: a partner's path valid without a break since the
  echo; a member on the panel since its answer and no request unanswered 3 s), or, its witness broken, while it is at most
  30 s old: a silent member's last word counts 30 s at most (the session's own liveness bound), never 120. The fallback's
  answers never keep the node from being short (as 22b). Everything else of 22b unchanged: the 3 s wait from the moment the
  node falls short (MS-I2), the panel, the beat (25 s), the fallback's states, lines and events, the address's rules (22c).
- **States of one observation, for this test:** KEEPS (its witness holds, at most 120 s old); GRACE (its witness broken, at
  most 30 s old); OUT (its witness broken and over 30 s old, or over 120 s). A new observation of the same network (or
  destination) replaces it.
- **In time:** a member asked at every beat and answering stays KEEPS (25 s < 120 s). A member that falls silent is OUT at
  the later of its last answer + 30 s and its first unanswered request + 3 s; with every member so and no partner, the node
  is short then, and the fallback is asked 3 s later (MS-I2): at most 33 s after the last answer heard, and the second's
  tick (v9.6w: 123 s). A partner whose session holds stays KEEPS however quiet (its echo renewed at 90 s, LV-I5): a quiet live
  session is not silence.
- **Said:** the lines and events as before ("STUN: short of members for 3 s ..."; "the members answer ..."); the STUN status
  line's `voices=` and `dests=` are this test's counts (KEEPS and GRACE).
- **Failure cases:**

  | Case | Seen | Done |
  |---|---|---|
  | every member silent (gone, or its answers lost), no partner | their requests unanswered 3 s; their last answers age | short at most 30 s after the last answer, the fallback 3 s later (was 120 s) |
  | one member silent, another answering | the other's voice KEEPS | not short; the fallback not asked |
  | a partner's session repairing (its paths invalid a moment), no member | its echo in GRACE for at most 30 s | not short while it repairs (3 s); short only if it stays broken |
  | a partner's path valid, its echo 90 s old | its witness holds | KEEPS (LV-I5 renews it) |
  | the kind unknown and one member destination left | dests < 2 | short, as 22b |
  | the members answer again | KEEPS | "the members answer": the fallback no longer asked (MS-I1) |
  | a member taken off the panel (muted, or ranked after others) | its witness broken | GRACE 30 s at most from its answer; the panel's new member asked at the next beat |

- **Invariant MS-I9** (silence bounded): an observation whose witness has broken keeps the first socket from being short of
  members for at most 30 s after it was made. With every witness broken and nothing heard for 30 s the node is short, and the
  fallback is asked within MS-I2's 3 s (and the second's tick).
- **Weighed, not taken:** (1) LV-I1 alone (a silent member out at 3 s): the fallback 6 s after one lost answer of a lone
  member, so the public server would be asked at every Wi-Fi pause (decision 207's privacy at every lost packet); (2) v9.6k's
  120 s: decision 248 (a)'s reason above.
- **Tests:** the selftest's NEW SH line (pure: a witnessed observation of 119 s keeps, of 121 s not; a broken one of 29.9 s
  keeps, of 30.1 s not; the fallback's never, witnessed or not); test_memberstun.py NEW MS8 (a node X behind a full-cone home with two members of its own on two networks:
  the members' word, easy, no request at the fallback over the first 20 s; both members killed: the fallback's first request
  from X's home within 3 to 36 s of the kill on v9.6x, said once ("short of members for 3 s"), one `fallback` "used"; on the
  binary before written down, its cap 140 s: about 95 to 123 s expected), a timing part: ten passes (`--runs 10`); MS3, MS4
  and MS5 again beside it (members only; a mute member, then one given; a liar), ten passes each.

## 23. An open device keeps its first port between runs (mt-node v9.5o; the audit of 19 Nov 2026, finding 23; specified 19 Nov before its code)
- **The gap.** The network-core plan (4.2) says an open device keeps its first port between runs, so that a restart can be
  told to others at once (its card's field 11, the DHT's entries and the partners' caches stay right: 0.05 s against
  16 s in the core plan's emulation). v6 took a fresh first port at every start (a restarted node behind a filtering
  router must not meet the old mapping's state), and kept one only with MTL_FIXED_PORT set by hand (open item B.2 named
  it for the friend's node).
- **The rule.** A node that takes a fresh first port (it seeks partners, and MTL_FIXED_PORT is not set) and has a key file
  keeps `KEYFILE.port` beside it: one line `DNPORT1 PORT open UNIXTIME`.
  - **Written** (NAME.tmp, renamed) when this node has proved it is open: unsolicited packets reach it (section 8d's
    PROVED: strangers reached its relay door; or directory-spec 13's dial-back: reachable by three voters), with the first
    socket's port; again when the port changes; looked at once a minute. A node never proved open writes nothing.
  - **Read at the start:** a whole line, the word `open`, a port 1024-65535, at most 30 days old: the first socket is
    bound to that port, said ("PORTS: the first socket on UDP N, kept from the last run (an open device, link-path-spec
    23)"); a port that cannot be bound (taken) gives a fresh one, said; anything else (no file, damaged, older): a fresh
    port as before, a damaged file said once.
  - Nothing asks the router to open or keep a port (no UPnP, PCP or NAT-PMP: the founder's rule; section 15's port
    mapping stays the owner's choice, off by default): the port is kept on this device only, and an open router (or none)
    lets it in as it did.
- **Named:** a device that moves to a filtering router keeps its last port until the file is 30 days old (harmless: as
  MTL_FIXED_PORT; v6's fresh port mattered behind filtering routers, which never prove open, so they never write);
  the IPv6 socket's port stays fresh (its own rule, 18); the second door stays fresh.
- **Test switch (named):** `MTL_TEST_OPEN=1` with `MTL_TEST`: the node takes itself as proved open (the tests of the
  file; the proofs themselves are 8d's and 13's tests).
- **Failure cases:**

  | Case | Seen | Done |
  |---|---|---|
  | the kept port is taken by another program | bind fails | a fresh port, said; the file rewritten once the node proves open again |
  | the file is damaged | its parse | a fresh port; said once; rewritten when proved |
  | the file is over 30 days old | its time | a fresh port |
  | the node is never proved open (a filtering router) | no proof | no file: a fresh port every start, as v6 |
  | MTL_FIXED_PORT set | (the old switch) | `--udp`'s port, as before; no file read or written |

- **Invariant PORT-I1:** a node binds a kept first port only from a file it wrote itself after proving it is open, at
  most 30 days before; nothing of it asks the router for anything.
- **Tests (written 19 Nov, NOT RUN: gathered for the end):** the selftest's KP line (the line made and read back; a damaged
  one, `closed`, 31 days old and a port under 1024 refused; a file in the temporary folder written and read back);
  NEW tools\mt-link\test\test_keepport.py (KP1: a node with keys, a seek partner and `MTL_TEST_OPEN=1`: `.port` written
  within 70 s; killed and started again: its PORTS line's first port the same, "kept" said; KP2: the same without
  `MTL_TEST_OPEN`: no file, a new port at its restart), run_list's `keepport`.
- **As built (v9.5o; tools\mt-link\patches\v95o-keepport.py):** `port_keep_path` (`KEYFILE.port`), `port_keep_text`,
  `port_keep_parse` (the pure rule), `port_keep_tick` (once a minute: written when proved open), the bind at the start
  with its fallback; the test switch; the PORTS line's `kept=`; the selftest KP.

## 24. What the link tells the directory of a session's path: `repathing` ends (mt-node v9.6b; round 357's helper, decision 201; specified 23 Nov before its code)
Plan 02's change 10 (03's): each session's path is `direct`, `relayed` or `repathing` (the link trying another path), and
the directory reads it in-process: a SWIM probe over a relayed or repathing session never accuses before the link has
tried another path (directory-spec 5a: "no accusation until the link has tried another path"). This section fixes when
`repathing` ends; the directory's rule is unchanged.
- **The fault (v9.5c-v9.6a).** mt-node said `repathing` (path_of 2) for as long as a session was QUIET (the link's repair,
  v4.3-v4.4: nothing heard for 2 s, held 1 s): for a partner that died, until the link's RESET after 60 s without a
  packet. A dead member whose probes had not timed out twice before its sessions went QUIET was accused by no
  one for that minute: its card stayed in every view. Round 356's test_dirnet N2 (one node killed: .gone at every other
  node within 30 s) failed once in ten runs that way (every survivor's sessions to it QUIET 2-3 s after the kill,
  `suspects=0` in their status, no .gone in 30 s); in the nine others a probe had timed out before the QUIET (.gone in
  1.8-2.7 s).
- **The rule.** A session is `repathing` from its QUIET for `DIR_REPATH_S` = 5 s, the time the link's repair tries every
  other path: hellos to where it was, every trusted address, the home addresses and the candidates every 0.25 s, and
  through every live relay from 1 s after the QUIET. After that, or once BACK, the path is the session's own: `relayed`
  on a relay's virtual address, else `direct`; with no session of that key, `direct` (0) as before. So a probe that
  times out more than 5 s after a QUIET counts (its second PING, then SUSPECT, then DEAD by 5a's suspicion timeout).
- **Failure cases:**

  | case | what is seen | what happens |
  |---|---|---|
  | a partner dead | QUIET at 3 s, no BACK | probes accuse from 8 s after the last packet; DEAD by 5a's timeout (at most Tmax, 12 s in a swarm of 8); .gone within 2 s of DEAD (DIR-I8): within N2's 30 s |
  | a partner that moved, with a relay | BACK through the relay within 1-2 s of the QUIET | no accusation (as before) |
  | a partner that moved, no relay, found again by a DHT lookup longer than 5 s | QUIET longer than 5 s | it may be accused meanwhile; it refutes (an ALIVE with inc + 1) when it hears the SUSPECT through another member, or comes back by its JOIN: its card leaves the views and comes back (named: the price of knowing a death within half a minute) |
  | a session that flaps QUIET and BACK | each QUIET starts its own 5 s | as each |

- **Invariant LP-R1:** the link says `repathing` for a session at most 5 s after that session's last QUIET began; a
  session QUIET longer is read as its own path.
- **Tests:** the selftest RP (a session QUIET 1 s ago: 2; QUIET 6 s ago: 0 on a direct address, 1 on a relay's (v9.6a: 2
  while QUIET); up: its path; no session: 0); test_dirnet N2 ten times (with N1-N3, N1b, N1c), a timing case, on a quiet
  PC (no dir-emu running).
- **As built (v9.6b; tools\mt-link\patches\v96b-repath.py):** `DIR_REPATH_S`, `dir_path_val` (the pure rule, the
  selftest's), the directory core's `path_of` reads it.

## 25. The link's named limits, weighed (round 524, 28 Nov 2026; the mt-node lane's helper; decision 246: the lane decides and names it)
Read again against the code; no code changed in this round.

| Limit (open item) | Where named | Read again | Decided |
|---|---|---|---|
| a node counts its own LAN broadcast echo as a bad handshake (G.3's hs_bad) | link-security-spec 8b | built in v9.3l: our own host candidates' packets dropped before any check, counted `own_echo` (SEC-I1); run_list's `bcast-echo` (test_bcast.py --echo, SE1) | found built (round 524's reading): the item leaves |
| the link program does not carry the minimum-version statement (G.3's last line) | link-security-spec 9c | built in v9.3f-v9.3g: F_MINVER after every handshake, --minver FILE, the goodbye from the deadline (MV-L1, MV-L2); run_list's `minver` (test_minver.py) | found built: the item leaves; the release key itself is decision 248 (b)'s ceremony |
| a crossing dial through a relay's introduction keeps both sessions (G.27 (af)) | 19b | 19b's lower-key rule acts on the direct first messages; an introduced session is the relay's (19a), answered as before | kept: both sessions are answered; the idle one closes after 30 s (a short contact's idle) |
| the 60-s know tick still in step at devices that start together (G.27 (af)) | 19b | the tick dials only through `dir_dg_send`, whose gap is drawn | kept: no crossing comes of it |
| a slow path past the crossing window leaves a dangling session 20 s (G.27 (af)) | 19b | a map and a place for 20 s | kept: one dial's cost, bounded by the dial's 20 s |
| the dial-back's 'B' socket is unbound (G.27 (af)) | 19b | on a real device it leaves from the device's own address through its router (a new mapping: what the dial-back needs); only the one-machine frame (every node on a 127.x address, the fresh socket on none) sees it leave from 127.0.0.1 and pass no natbox | kept: a test frame's limit |
| DL10's "the lower held >= 1" misses a race 19b allows (G.27 (ai)) | test_dial.py DL10 | decided by decision 197 (round 352): the lower's holds are reported, not judged (`crossed(lo)[0] >= 0`); when the lower's own dial is up before the higher's first message reaches it, it has nothing to hold, and LP-X2's outcome, one session, is whole | answered (round 352): the item leaves |
| `shape` above about 5 Mbit/s needs --timer-ms on Windows (G.27 (as)) | 21a's record | the lab's shaping test tool sends at the loop's passes | kept: a test tool's limit, written where it is used |
| an address that replaces another without changing a counted list waits for the 1-s rebuild (G.27 (as)) | 20 (MT-I5) | the meter's map | kept: such a session's bytes may count as the network's class for a second at most |
| the second door's address is STUN's; the default fallback is Google's (G.19 (e)) | 22b | since v9.6k the members answer it, the fallback only after 3 s of unanswered member requests; B.51 (b) weighed in round 442 | kept as decided: the release's fallback stays Google's two (one operator, so our address is shown to one company, its second address giving the router's kind); a server of the network's own when its .net server carries UDP (named) |
| the IPv6 socket's and the second door's ports are not kept (G.19 (e)) | 23 | 23 keeps the first socket's port, the one partners' routers remember | kept: an IPv6 address needs no mapping kept (no NAT; a partner finds it by its hello), and the second door is a home-network door no outsider dials by a remembered port |
| a device that moves keeps its kept port up to 30 days (G.19 (e)) | 23 | a port number | kept: taken elsewhere, a fresh one (PORTS line) |
| the hiding count uses the head's own DEAD mark (G.19 (e)) | directory-spec 5c.2 | the head's own view (DIR-I19) | kept: the head judges by what it saw itself |
| the masks do not stop all of a device's neighbours pooling what they got; a swarm of two adds nothing to the means (G.19 (e)) | the means (tools\obs) | secure aggregation's known limit: a coalition of every neighbour but one can subtract | kept: the means carry counts of low sensitivity; a swarm of two is skipped |
| a stranger's session roams to its latest sealed source (G.19 (e)) | 19 | the sealed session's roaming | kept: by design (a moved device keeps its session); a source is taken only under the session's keys |
| a flood of new IPv6 senders can delay a newcomer's handshake (G.19 (e)) | 18a | the cookie under load (B.41's mac2) | kept: the cookie's one trip more under load is its price |
| the lab's PC and Mac reach each other on the LAN, so no partners' word between them (G.19 (e)) | 22 | the lab's own two homes since 27 Nov (the Mac on the second home's Wi-Fi) | answered by the lab's topology: they now cross two real homes |
