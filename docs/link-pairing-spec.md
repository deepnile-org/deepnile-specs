# Pairing: how two devices learn each other's keys the first time (mt-node v8.2)

## ملخص بالعربي
- الاقتران هو أول مرة جهازين يتعرّفوا على بعض. بعد كده كل حاجة بالمفاتيح زي ما هي في v8.1.
- جهاز (اللي بيدعي) بيدي التاني دعوة مرة واحدة. الدعوة فيها مفتاحه العام وسر عشوائي طويل (128 بت على الأقل).
- التاني بيبعت أول رسالة في المصافحة المختومة ومعاها إثبات إنه عارف الدعوة. الإثبات جوه الرسالة المختومة، فمحدش في النص يقدر يشوفه.
- اللي بيدعي بيتأكد من الإثبات، ويحفظ المفتاح في ملف الشركاء قبل ما يرد. الدعوة بتموت بعد أول استخدام.
- مفيش حد بينقل مفاتيح بإيده، ومفيش سر بيتبعت على الخط أبداً.
- في المعمل: السر القديم اللي مع صاحبك هو الدعوة، والباكدج فيها المفتاح العام بتاع جهازك.

## 1. Scope
- **The problem:** v7-v8.1 need each side's public key in the other's peers file before the first handshake. In the lab
  the founder carried them by hand (docs\link-security-spec.md section 7). A network cannot ask its members to copy keys.
- **The answer:** an invite, given once from one device (the inviter) to the other (the joiner). After it, the two run
  v8.1 exactly as if the keys had been there from the start.
- **The same mechanism, later:** an owner adds a device of his own (docs\directory-spec.md: the owner key signs the new
  device's key after this pairing), and a member adds a friend (decision 88).
- **Not here:** short human codes. They need a PAKE to stop offline guessing; an invite here is long enough that
  guessing is hopeless. Specified in docs\link-pake-spec.md (round 585): CPace ends in an invite for section 6.

## 2. The invite
- **What it holds:** the inviter's static public key; a secret of 32 random bytes (made by `--make-invite`), or at least
  128 bits; the role each side will have; optionally an expiry.
- **How it travels:** once, outside the link. The lab: a package for the other device (pc.peers holds the inviter's key; secret.txt
  holds the secret he already has). The network (phase 4): one code or link, `mtl3-invite:` + base32 of the same fields.
- **Its file (the lab form):** the secret on the first line (hex or text, trimmed), optionally `expires <unix seconds>`
  on a later line. Shorter than 32 characters: refused at start.
- **Spent:** `<invite file>.spent` beside it, written once the pairing is done ("spent <unix time> <device id>"). An
  invite with a .spent file is never used again. The invite file itself is not moved: it may still be the old shared
  secret of a v6 node (the way back).

## 3. Who knows what, before
- **The joiner** knows the inviter's public key (from the invite), so it can begin Noise IK as in v8.1 (it is always the
  initiator of the first handshake).
- **The inviter** knows nobody's key for that role. It cannot begin a handshake; it waits for the joiner's first message.
- **Both** know the secret. Nothing derived from it is ever sent except the beacon's MAC and the proof (inside the
  sealed first message).

## 4. Options
- `--pair ROLE:FILE` on both sides: the session whose partner is ROLE pairs with the invite in FILE.
  - The partner's key is in the peers file: this side is the joiner.
  - It is not: this side is the inviter. Its peers file must be writable (the new key is added to it).
  - The .spent file exists and the partner's key is known: normal v8.1, the option does nothing.
  - The .spent file exists and the key is not known: the node says so at start and the session waits (a new invite is
    needed; nothing is guessed).
- `--peers FILE` may be empty (or missing) when every session it lacks is a pairing one.
- `--make-invite FILE`: writes 32 random bytes as hex (never over an existing file) and prints the line to give the joiner.

## 5. Finding each other before the keys
- **DHT names while pairing:** each side announces under, and looks up, names made from the invite:
  `HMAC-SHA256(secret, "MTL3 pair dht|" role "|" day "|" i)`, first 20 bytes, i = 0..2, `role` the announcer's own role,
  `day` the UTC day (as v7's names, S8). They are apart from v6's names (`"dht|" role`), so a v6 node with the same
  secret (the old friend node) never mixes in.
- **The beacon (inviter → anyone found):** the inviter has no key to make a first message with, so where a v8.1 node
  would send its hello it sends a beacon:
  `"MTL3B" | t_ms (8, little endian) | inviter's public key (32) | MAC16`, MAC16 = HMAC-SHA256(secret, "MTL3 pair beacon|"
  t_ms pk)[:16]. It opens the inviter's router toward the joiner (as a hello does).
- **The joiner on a beacon:** MAC good, the key the invite's, t within 120 s of its clock: it sends its first message to
  the beacon's source too (an address from an authenticated packet, S2). Anything else: dropped and counted.
- **The joiner, while pairing, uses both sets:** the invite's names and v7's (it knows both keys). Its inviter may hold
  its key already and look only under v7's names: it died after writing the key and before its answer arrived (round
  241, T5 found this: each side then looked under a different set, and they never met).
- **After the pairing:** both use v7's names (by both keys), as any keyed session.

## 6. The pairing handshake
- **The joiner's first message** is v8.1's (Noise IK: `e, es, s, ss` and the payload) with one block more in the payload,
  right after the time: `'P' | proof (16)`, proof = HMAC-SHA256(secret, "MTL3 pair proof|" joiner_pk inviter_pk tai)[:16].
  It sends it while its invite is not spent.
- **The inviter, on a first message from a key it does not know:**
  1. the session for the role the payload names is pairing (no key, invite open and not expired); else refused as in v8.1;
  2. the proof checks; else refused, `pair_bad` counted;
  3. the time is within 10 minutes of its own clock and newer than any it took; else refused (`v7_replays`);
  4. the new key is written to the peers file (a new file beside it, then renamed over it: never a half-written file);
     if that fails, refused (`pair_nowrite`) and nothing is kept;
  5. the .spent file is written;
  6. the key is taken (role → key), the session's names become v7's, `PAIRED <role> device <id>` is logged;
  7. then the first message is answered exactly as v8.1 does (the glare rule, the candidates, the keys).
- **The joiner, once a sealed session with the invite's key is up** (its first message answered, or a first message of
  the inviter's taken: the inviter knew its key already): it writes its .spent file, logs `PAIRED`, and stops sending
  the proof and using the invite's names.
- **Any later first message with a proof** for a role that already has a key: the proof is ignored and the message is
  taken or refused by v8.1's rules alone (the key decides). A proof for a role whose key differs: refused,
  `pair_taken` counted (someone else holds this invite: a leak to look into).

## 7. Failure cases
| case | what happens |
|---|---|
| wrong secret | the proof fails: refused, `pair_bad`; nothing written; the joiner keeps trying (it cannot tell) |
| beacon with a wrong MAC or key | dropped, `pair_beacon_bad`; no address learned |
| invite spent, a stranger tries it | refused (`pair_taken` if the role has a key) |
| two joiners, one invite | the first whose proof checks is kept; the second is refused (`pair_taken`) |
| the inviter dies after writing the key, before answering | after its start it knows the key and looks under v7's names; the joiner announces there too (section 5); whichever first message is taken, the joiner then writes its .spent |
| the joiner dies before the answer | its invite is not spent: it sends the proof again; the inviter knows its key and ignores it |
| the peers file cannot be written | refused (`pair_nowrite`), logged; nothing half-kept |
| a first message replayed | the time check (per role, and 10 minutes against the clock) refuses it; a replay could only ever bring the right key |
| an expired invite | the inviter refuses (`pair_expired`); the joiner still tries (it may not know the expiry) |
| the old v6 node with the same secret | the names differ; its hellos are v6 (in clear) and v8 drops them (S6) |
| clocks more than 10 minutes apart | pairing refused (`pair_clock`), logged on the inviter; v8.1 itself has no such need |

## 8. Invariants (each checked by a test)
- **PA1:** a key is taken for a role only after a proof of an open, unexpired invite for that role.
- **PA2:** an invite brings at most one key (spent after the first).
- **PA3:** a role's key is never replaced by a pairing.
- **PA4:** the key is in the peers file on disk before the answer leaves.
- **PA5:** the secret never leaves the device; only the beacon's MAC and the sealed proof are derived from it.
- **PA6:** the joiner pairs only with the invite's key (IK: the answer opens only for that key).
- **PA7:** after pairing nothing differs from v8.1: the same session, names by keys, the invite unused at the next start.

## 9. Later (named, not in v8.2)
- the invite as one code or link (phase 4's app), with its expiry;
- short human codes, with a PAKE so a code cannot be guessed offline: specified in docs\link-pake-spec.md (round 585:
  CPace on X25519 with SHA-512, a nine-digit code, its result an invite for section 6). RFC 9497, cited here before, is
  the OPRF that OPAQUE uses, not CPace's family;
- the owner key signing the new device's key after pairing (docs\directory-spec.md);
- a cookie (WireGuard's) against floods of first messages, for pairing and v8.1 alike.

## 10. Tests (tools\mt-link\test\test_pair.py, behind natbox homes as test_matrix)
- **T1:** inviter (our home) and joiner (another home): paired and sealed; the inviter's peers file holds the joiner's key;
  both .spent files; a transfer intact (PA1, PA4, PA6).
- **T2:** after T1, the invite file moved aside on both: each side restarted in turn, up again with keys (PA7).
- **T3:** a joiner with a wrong secret: no session in 30 s, `pair_bad` > 0, peers file unchanged (PA1).
- **T4:** after T1, a stranger (its own key) with the right secret: refused, `pair_taken` > 0, peers file unchanged (PA2, PA3).
- **T5:** the inviter killed right after writing the key (test hook): after its restart, up with keys; the joiner's
  .spent written (PA4).
- **T6:** the inviter's peers file read-only: refused, `pair_nowrite` > 0, nothing kept.
- **T7:** an expired invite: refused (`pair_expired`).
- **T8:** a beacon with a wrong MAC: no session, `pair_beacon_bad` > 0.
- Then the whole emulation list again (run_list.py), as every mt-node change; the timing ones ten times.
