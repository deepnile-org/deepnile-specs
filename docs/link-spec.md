# The link: specification of v6.5 (14 Nov 2026): liveness, the two ends kept in step, flow control

## ملخص بالعربي
- الوصلة (mt-node) بتنقل البيانات بين جهازين في بيتين مختلفين.
- المراجعة المستقلة (docs\engineering-review.md، L3 و L4 و L6 و L7 و L8 و L10) لقت في نسخة 6.4 عيوب في **الصحة** نفسها، بعيد عن التشفير:
  1. **الجنب الهادي مبيحسّش إن الوصلة ماتت.** الجنب اللي مش بيبعت بيانات بيعتبر الوصلة سليمة طول ما فيه أي حاجة جاية من الطرف التاني، حتى لو مفيش بيانات بتعدّي فعلاً. ده اللي خلّى الماك ميحسّش بحاجة الصبح (عيب B.19).
  2. **الطرفين ممكن يتلخبطوا في العدّ.** لو طرف بدأ من الأول والتاني ماعملش كده، كل البيانات بتترمي من غير ما حد يقول.
  3. **مفيش حد للزحمة من ناحية اللي بيستلم.** برنامج بطيء على الجهاز التاني ممكن يخلي الذاكرة تكبر لحد جيجات.
  4. **حاجات أصغر:** بورت الحالة مفتوح للشبكة كلها، وفيه بحث DNS بيوقّف الوصلة كلها، والجهاز لما يصحى من النوم كل الوصلات بتقع مرة واحدة.
- نسخة 6.5 بتصلّح ده كله، وبتفضل بتتكلم مع أجهزة 6.4 من غير ما يقع حاجة. التشفير مرحلة لوحدها (قرار D3).

## 1. Scope and compatibility
- **Covered:** one session between two nodes (section 2 of the plan's 4.2): its liveness, its sequence spaces and its streams' flow control. Discovery, the DHT, relays and the split doors are unchanged.
- **Compatibility:** a v6.5 node meets a v6.4 node and works as v6.4 does.
  - Every new field rides where a v6.4 node ignores it: bytes after a KEEP's header, a hello flag v6.4 never reads, a frame type v6.4 never receives.
  - The new behaviour turns on only when both ends say v6.5 (hello flag 64).
- **Security** (per-packet authentication, per-device keys) is phase 3 and not here. Until then, every new field is as trustworthy as today's KEEP: anyone on the path can forge it. Section 7 says what a forger can do with them.

## 2. Terms
- **snd_next:** the next sequence number this side sends.
- **rcv_next:** the next one it expects to deliver.
- **snd_una:** the oldest it has sent that is not acknowledged (snd_next when nothing is in flight).
- **Progress:** evidence that the partner processes what this side sends:
  - an echo of one of this side's own KEEPs, sent within the last 3 s and newer than the last one echoed. A partner that stopped hearing us repeats its last echo, and a repeat is not progress (round 190);
  - or an acknowledgement that moves snd_una;
  - or data delivered in order from the partner.
- **A stream's window:** how many bytes of the stream the partner may still send before this side has passed them to its local program.

## 3. Invariants (each checked by a test of section 6)
- **K1 Liveness by progress.**
  - A session is healthy only while progress was seen within 3 s.
  - It goes QUIET (looks for the partner again; the streams stay) after 3 s without progress, even when packets still arrive.
  - It is reset (DOWN) after 60 s without progress, even when packets still arrive.
  - Its one exception (v9.8zk, round 1001): an idle datagram-only session (directory-spec G.5 (d): a directory session with no stream and nothing in flight) is never reset by it. Its KEEPs are 25 s apart, so no echo comes within 3 s; QUIET at 40 s without a packet, DOWN at 60 s without a packet and the directory's SWIM are its detectors. Its progress clock follows the last packet heard, so a stream opened later starts K1 from a fresh clock. (v9.5c to v9.8zj reset every such session 60 s after it came up: round 997's night counted 135.)
- **K2 The quiet side finds out too.** The side with nothing in flight learns of a one-way-dead link as fast as the busy side: its KEEPs must be echoed.
- **K3 The two ends stay in step.** Two impossible states are detected:
  - the partner expects data this side never sent (its rcv_next > our snd_next);
  - this side expects data the partner never sent (our rcv_next > its snd_next).
  - The trigger is seen in 3 KEEPs in a row spanning at least 2 s, so a KEEP overtaken by data does not count.
  - The session then resets and says why ("the two ends are out of step"); the partner resets on seeing the new life (v6.1).
  - Data is never dropped silently for longer than 5 s.
- **K4 Bounded receive memory.** With a v6.5 partner, the bytes a stream holds for its local program never pass its window (4 MB) plus one packet. The sender stops reading that stream's local socket instead. Other streams of the session go on. **Since v9.5o the receiver enforces it too (K4b, section 9):** until then only an honest sender kept it.
- **K5 Exactly once, in order.** Unchanged from v6.4: every byte a local program writes into a stream arrives once, in order, or the stream is closed and says why.
- **K6 The status port** listens on 127.0.0.1 unless an address is given explicitly.
- **K7 The window never outgrows what can be acknowledged precisely:** cwnd ≤ SACK_BITS (1024 packets: about 1.2 MB in flight, 160 Mbit/s at 60 ms).
- **K8 Nothing in the loop waits on the network's name service.**
  - Names are resolved by a helper thread (the DHT's bootstrap names).
  - The control port takes numeric addresses only, and says so.
- **K9 A stall of the node itself is not the partner's fault.**
  - A loop iteration that comes more than 2 s after the last one (a sleep, a debugger, a frozen disk) moves every session's progress and receive times forward by the stall, and says so (STALL).
  - The partner then has the usual 3 s / 60 s to show progress.

## 4. Messages (additions; little endian; v6.4's layout is unchanged)
- **The hello's flag 64:** "this node speaks v6.5" (KEEP echoes, stream windows).
  - It is sent in every hello of a v6.5 node.
  - A session uses the v6.5 behaviour once the partner's hello carried it.
- **KEEP:**
  - v6.4: the 10-byte header only.
  - v6.5 adds 16 bytes: `keep_id u32 | echo u32 | rcv_next u32 | snd_next u32`.
  - **keep_id:** this KEEP's number (increasing, never 0).
  - **echo:** the last keep_id received from the partner (0: none yet).
  - **rcv_next / snd_next:** the sender's own, when it sent the KEEP.
  - A v6.4 node ignores the extra bytes. A v6.5 node reads them only if the packet is 26 bytes or more.
- **KEEP timing:** both ends of an up session send one every 1 s, as in v6.4. So the echo of a KEEP comes back within about 1 s plus the trip, well inside K1's 3 s.
- **F_WINDOW = 10** (a frame on stream 0, in the data sequence, so it is reliable and in order): `stream u16 | max_offset u64`.
  - It means: you may send this stream's bytes up to max_offset (raw bytes, before compression).
  - It is sent when the stream's local program has taken more than a quarter of the window since the last F_WINDOW, and once at the stream's opening (offset 4 MB).
  - A v6.4 node never receives it: it is sent only to a v6.5 partner.
- **The sender's rule:**
  - It reads a stream's local socket only while sent_raw < max_offset.
  - Before any F_WINDOW, max_offset is 4 MB with a v6.5 partner and unlimited with a v6.4 one.

## 5. States (unchanged, with the new edges)
```
looking --hello both ways--> UP --3 s without progress (K1)--> QUIET (repairing; streams kept) --progress--> UP (BACK)
UP (warm) --0.45-0.7 s of silence, its probe unanswered (section 18)--> QUIET (warm: paths proved again; K1's repair at 3 s)
UP / QUIET --60 s without progress (never an idle datagram-only session: K1's exception)--> DOWN (reset: streams closed, a new life)
UP / QUIET --out of step (K3)--> reset ("the two ends are out of step"), a new life: the partner resets too
UP --the partner's goodbye--> reset (v6.4)          UP --the partner's new life (v6.1)--> reset
any --a loop stall over 2 s (K9)--> the same state, its timers moved forward
```
Every edge is a log line, as before.

## 6. Tests (the emulation list, plus these; each run ten times where timing decides)
- **L-K1 (B.19, one direction dead):**
  - A (busy) and B (quiet) up.
  - B→A packets are dropped from then on: both ends QUIET within 5 s of the drop. That is the worst case by design: the last real echo up to 1 s later (the KEEP interval), then 3 s without progress, then QUIET's 1 s confirmation. The test allows 0.5 s more for its own polling. v6.4 also notices through its "hears" flag, but only after the partner's 5 s; the test measures both versions.
  - The other direction dead: the same.
  - The direction back: both BACK, and a transfer passes.
- **L-K3 (out of step):**
  - A and B up and carrying data. A test command makes B's rcv_next jump (MTL_TEST only: `debug skew`).
  - Within 8 s both reset, saying why, come up again, and a transfer both ways arrives intact.
  - With v6.4 it is worse than a stop. B's acknowledgement then covers sequence numbers A never sent, so A takes everything in flight as delivered and drops it: data lost with no error (read from the code: on_ack's cumulative loop).
- **L-K4 (a slow program on the far side):**
  - 200 MB through one stream whose reader stops for 20 s, then reads again.
  - B's held bytes stay ≤ 4 MB + one packet the whole time (the status line).
  - Another stream of the same session goes on meanwhile.
  - Every byte arrives, in order.
- **L-K6:** `--status-tcp 50999`: nothing answers on this PC's LAN address; 127.0.0.1 answers.
- **L-K7:** a fast transfer: cwnd in the status never above 1024.
- **L-K8:** a control line with a name is refused; a DHT bootstrap name that takes 10 s to resolve leaves every step of a running session within its usual time.
- **L-K9:** a node suspended 10 s and resumed: STALL logged, no DOWN, the session UP (or QUIET then BACK) within 5 s, a transfer intact.
- **Mixed versions:** v6.5 ↔ v6.4 pairs pass test_mesh.py's transfers and test_comeback.py, and no new frame reaches the v6.4 side.

## 7. What a forger on the path can do with the new fields (until phase 3)
- **A forged KEEP with an out-of-step rcv_next/snd_next:** 3 of them over 2 s reset the session. That is a denial of service, the same as forging today's DATA or ACK, which can already break a session. It needs the cleartext session number, as today.
- **A forged echo:** it keeps a dead session looking alive. That is as today, where any packet does it.
- **A forged F_WINDOW:** it is not possible without forging DATA: it travels in the reliable sequence.
- **All of it closes with phase 3:** every packet authenticated, and these fields with it.

## 8. Building and the binaries
- mt-node v6.5 gets a new name (mt-node-v65.exe and so on), and its --selftest says "mt-node v6.5".
- No device gets it before the whole emulation list passes, plus the tests of section 6.
- The Mac builds its own (clang, as for mt-block). The friend gets it only in his next package, with the founder's yes.

## 9. The receive side keeps the window too (mt-node v9.5o; the audit of 19 Nov 2026, finding 3; specified 19 Nov before its code)
- **The gap.** K4 rested on the sender alone: it reads a stream's local socket only within the window the receiver said. The receiver appended every DATA frame to the bytes it held for its local program with no bound (`recv_data`); their size was only reported (`held=`). One modified partner (since link-path-spec 19, a stranger that dialed by card) could fill a device's memory until Windows pages to the system drive (the drive's rule).
- **The rule (K4b).** The receiver enforces what it said, counted in raw bytes (after decompression) from the stream's opening:
  - a stream may receive at most `max(4 MB, the last limit this side said in F_WINDOW) + 64 KiB`. The 64 KiB is one compressed block, the largest unit a sender puts through at once (an honest sender never passes the limit itself: it reads at most the room left);
  - a session holds at most 16 windows (64 MB) for its local programs over all its streams together (a partner opening many streams to a program that does not read). The count is the held bytes as the loop last summed them plus what came in since: it may over-count until the next pass, never under-count;
  - the bound applies to every sealed session (v7 and later: such a partner speaks v6.5 whatever its hello says; one that leaves out flag 64 is held to the first window, since no F_WINDOW goes to it) and to every v6.5 partner. **Named:** an unsealed v6.4 partner (the lab's old shared secret, no keys) stays unbounded, as before.
- **Past either bound (closed the spec's way, said once):** that stream's DATA is no longer taken (dropped and counted); what it held for its local program is let go (the bytes of a partner that broke the protocol are not delivered, as for data after its FIN, 13.4); F_CLOSE goes to the partner once; the local socket closes and the stream's one closing line says why: "the partner sent past the stream's window (link-spec K4b)" or "the session's held bytes passed 16 windows (link-spec K4b)". The session and its other streams go on. The status line counts it (`win_over=`, `over_drop=`).
- **What a stream's closing line counts (mt-node v9.6f; round 368, from round 360's night-link):** every stream's closing line says `N bytes in, M out, G given to the local program` (the first two as before, so every reader of them still matches): N every raw byte taken from the partner for the stream since it opened, M every byte sent to it, G the bytes written into the local program's socket. G counts what the system took, read by the program or not: a program that stops reading still has its system's buffers take what is written (B's send buffer and the program's receive buffer; Windows' loopback took at least 768 KiB within 0.03 s in round 360's part 8), and every window said is G + the window (K4). What the stream held for its program when it closed is N - G; N alone counts what was given too, and passes the bound by as much as was given.
- **Test switch (named):** `MTL_TEST_IGNORE_WINDOW=1` with `MTL_TEST`: this node's sender ignores the partner's window (the modified partner of the tests). Without `MTL_TEST` it does nothing.
- **Failure cases:**

  | Case | Seen | Done |
  |---|---|---|
  | a partner sends past a stream's window (a modified sender, or one that ignores F_WINDOW) | the stream's raw count passes its limit | that stream closed as above; the rest goes on |
  | a sealed partner whose hello leaves out flag 64 | `peer_v65` false, the session sealed | held to the first window (4 MB + 64 KiB a stream): no F_WINDOW raises it |
  | a partner opens many streams to a program that does not read | the session's held bytes pass 64 MB | the stream whose DATA would pass it is closed; the others go on |
  | DATA for a stream already closed this way | `over` | dropped, counted; nothing more is sent for it |
  | a stream's local program reads slowly, the sender honest | the window | as K4: the sender waits; nothing is closed |
  | the two ends run different `MTL_STREAM_WIN` (a test switch) | a sender with the larger window passes the receiver's | closed as above (named: both ends of a test set the same) |
  | a local program stops reading while its system's buffers still take what is written (v9.6f, round 368) | G grows, and the window said with it | nothing closed for it: an honest sender waits as K4 once the buffers are full; one that ignores the window is closed once N passes the window said + 64 KiB, the bytes held (N - G) within the window + 64 KiB; the closing line's N counts what was given too |

- **Invariant K4b:** with any partner but an unsealed v6.4 one, whatever it sends, the bytes a stream takes never pass `max(4 MB, its last F_WINDOW) + 64 KiB`, so the bytes it holds for its local program (taken and not yet given: N - G) never pass the window (4 MB) + 64 KiB, since every limit said is G + the window at its saying (v9.6f, round 368: said on the held bytes; the bound itself unchanged); and a session's never pass 64 MB plus one block.
- **Tests (written 19 Nov, NOT RUN: gathered for the end):** the selftest's RW line (a session in memory: an honest stream's window plus one block taken whole, in frames and in LZ4 blocks; one byte more closes it, F_CLOSE once, later DATA dropped; a window said raises the limit; the session's 64 MB; a sealed partner without flag 64 held to the first window; an unsealed v6.4 partner unbounded); NEW test_v65.py part 8 (L-K4b): A with `MTL_TEST_IGNORE_WINDOW=1` writes 64 MB into one stream whose program on B stops reading: B's `held_max` never above 4 MB + 64 KiB + one frame, B closes that stream (its line says "K4b" once, `win_over=1`), a second stream of the session echoes meanwhile; run_list's `k4recv`. **Its measure (round 368):** what B held, the larger of the status's `held_max` looked at every 0.1 s and the close line's N - G, never above the test's window (`MTL_STREAM_WIN`, 1 MB) + 64 KiB + one frame. Round 357 read N alone, which counts what the program's socket took too: round 360's night-link FAIL (1,900,544 bytes in, within 0.03 s) was that measure, not the node (G is not printed before v9.6f; against an older binary the test still reads N alone). **Since v9.6r (16 (bu)):** each stream keeps P, the most it held
  at once, said in its closing line (`P held at most`) and over the session in the status (`held_peak=`): the test reads K4b at
  its peak, not at a look or at the close.
- **As built (19 Nov, mt-node v9.5o; tools\mt-link\patches\v95o-window.py):** `Stream::over`; `Session::recv_room` (the two bounds; past one: `over`, the bytes let go, F_CLOSE once, `closing` with its why), called before every append in `recv_data` (plain frames, zstd blocks, LZ4 blocks), which now takes the stream's id; the session's held bytes summed in the loop's pass over its streams (`held_seen`) plus what came since (`held_added`); `win_over=` and `over_drop=` on the status line; the test switch in `stream_limit`; the selftest's RW.
- **As built (24 Nov, mt-node v9.6f; round 368; tools\mt-link\patches\v96f-node.py):** `Session::stream_line` (a stream's closing line, now with G; `stream_log` prints it), `Session::gave` (the loop's step that writes to the local program moved there unchanged: G, and a window said once a quarter of it was taken); the selftest's RW gains a program's socket that takes 3/4 of a window it never reads (N passes the window + one block, N - G does not, the closing line says G); test_v65.py part 8 measures N - G. No wire change.

## 10. Paths on Windows (mt-node v9.6g; open item G.35, round 370; specified 24 Nov before its code)
- **The gap (G.35; found by the program's session, program-spec 29; proven on mt-node v9.6f by round 370's run B).** A Windows program's narrow strings are in its process's code page, until v9.6g the system's ANSI code page (1252 on the lab's PC). Windows gives a program its command line in UTF-16; the C runtime cuts `argv` from the narrow copy (`GetCommandLineA`), where each letter that code page lacks is already a `?`. A path under a Windows account named in Arabic (or Chinese, or any script outside that code page), as the program's `%LOCALAPPDATA%` where its engine keeps `keys\device.key`, reached the node as another path: on v9.6f `--make-keys` ("cannot write"), `--device-key` in both forms (the DPAPI one too: "cannot be read"), a node's own key ("cannot be made"), `--secret-file` ("cannot read") and the `--dir` folders all failed, the last with a wrong reason ("held by another mt-node (dir.lock)"). Nothing was written at a wrong name only because `?` is not allowed in a Windows name; a best-fit letter (a Turkish `ş` read as `s`) is, and would be a silent other path.
- **How the binary takes and opens a path (P-I2).** A path is a narrow string in the process's code page, taken from the command line (and, for the selftest's temporary files, from TEMP) and from the names the node makes beside it, and opened by the narrow calls the code already uses: `fopen`, `_open`, `_stat64`, `remove`, `rename`, `CreateDirectoryA`, `CreateFileA`, `FindFirstFileA`, `MoveFileExA`, `RemoveDirectoryA`, and mt-id.h's `load_key`. On Windows the binary's manifest, `tools\mt-link\utf8.manifest` (`activeCodePage` UTF-8, linked in by build-msvc.ps1), makes that code page UTF-8 on Windows 10 1903 (build 18362) and later: `argv`, `getenv` and every one of those calls then carry any name Windows allows, but a name holding an unpaired UTF-16 surrogate, which UTF-8 cannot hold. The calls are unchanged. On macOS and Linux a path is bytes, UTF-8, as before: nothing changes there.
- **What it logs.** A path in a log line is those same bytes: UTF-8 on Windows wherever the manifest is honoured, and on macOS and Linux. **Named:** a console whose own output code page is not UTF-8 draws such letters wrong; a log file or a pipe holds them right. The node does not change the console's code page (that setting outlives the node, and the console is its owner's).
- **At the start (P-I1).** Before it reads any argument, on Windows, the node looks at its command line, its own name (`argv[0]`, which it never uses) aside:
  - in the UTF-8 code page: the narrow command line read back as UTF-8 must be the wide one Windows gave, letter for letter (it differs only where a name holds an unpaired surrogate);
  - in any other code page (an older Windows ignores the manifest; or a binary built without it): the command line must hold ASCII only. A name in another script could be carried by some code pages (Arabic in 1256), but its bytes would then not be UTF-8: the node's names and logs stay UTF-8 or ASCII on every Windows, and mt-block's llama.cpp reads a path as UTF-8 whatever the code page (8g).
  - Otherwise the node stops: exit 2, one line on stderr, `refused at the start: argument N (the value of --OPTION) holds ...` with what it holds and the code page, `(link-spec 10, P-I1)`, and what to do (other letters; or plain letters, or Windows 10 1903 or later). Nothing is read, made or sent before it; a one-shot command (`--make-keys`, `--show-keys`, `--selftest`) is refused the same way.
- **Failure cases:**

  | Case | Seen | Done |
  |---|---|---|
  | a path with Arabic (any) letters, Windows 10 1903 or later | the code page 65001 | taken and opened as given (P-I2) |
  | the same on an older Windows (10 1809 and before; LTSC 2019 and Server 2019, build 17763, are still supported): the manifest ignored | the code page is the system's; the command line is not ASCII | refused at the start (P-I1): exit 2, the line names the argument, the code page and the build |
  | an older Windows whose own code page holds the letters (an Arabic system, 1256, an Arabic path) | the same | refused the same way (named: such a path would be carried, but in bytes that are not UTF-8; the program can give such a device a folder in plain letters) |
  | a name holding an unpaired UTF-16 surrogate (Windows allows it; UTF-8 cannot hold it) | the narrow line reads back with U+FFFD where the wide one has the surrogate | refused at the start, the line says so |
  | a binary built without its manifest (a build mistake), run on Windows 10 1903 or later | its selftest's paths line | WRONG (P-T1): the selftest fails; at the start it acts as on an older Windows (ASCII only) |
  | TEMP not carried (the selftest's temporary files; an older Windows and an account name outside its code page) | the selftest's paths line | WRONG: its temporary files would be another path |
  | an older Windows: a name made by another program in a folder the node lists (`FindFirstFileA`), outside the code page | a `?` in the listed name | that file is not opened (named: the node's own folders hold only the ASCII names it makes) |
  | a path longer than 260 characters | the system's limit | unchanged by this section (named: `longPathAware` needs a system setting too; not taken here) |

- **Invariant P-I1:** on Windows, a name the node takes from its command line is the one it was given, letter for letter, and is UTF-8 (or ASCII); or the node has stopped at its start with exit 2 and the line, having read, made and sent nothing. Never another path in silence.
- **Invariant P-I2:** where Windows honours the manifest, every path Windows allows and UTF-8 holds is opened, made, listed, renamed and removed as given, by every narrow call of the node and of the headers it builds with.
- **The other way, named and not taken:** UTF-16 calls behind one helper (`wmain` or `GetCommandLineW`, `_wfopen`, `_wstat64`, `CreateFileW` ...). It works on every Windows, but it is about 70 calls in mt-node.cpp alone (38 `fopen` among them), more in the headers it shares (mt-id.h, tools\mt-dir's) and about 80 in mt-block, and every new `fopen` would bring the gap back unless a lint test forbade it. The manifest is one line a binary, and the way llama.cpp's own tools take (its `common\win-app.manifest`, the same element); mt-block's llama.cpp already opens a model's path as UTF-8 (`ggml_fopen`). Also not taken: the manifest's `supportedOS` and `trustInfo` (they change other things than names; `/MANIFESTUAC:NO` keeps the linker from adding the second).
- **Tests:** the selftest's paths line (**P-T1**). Windows: the code page and Windows' build it sees (RtlGetVersion); not UTF-8 on build 18362 or later: WRONG; TEMP not carried: WRONG; in UTF-8, under TEMP, a folder and a key file named with Arabic letters and a space made (`CreateDirectoryA`, `fopen`, `MoveFileExA`), its size seen (`_stat64`), its name listed as written (`FindFirstFileA`), renamed, its seed read back to its key by `load_key`, a missing key made there by `load_key`, each name on disk the one meant (opened again by its UTF-16 name), all removed (`remove`, `RemoveDirectoryA`); an older Windows: ok, the round trip not run, the start's refusal named. macOS and Linux: the same round trip in bytes. NEW tools\mt-link\test\test_paths.py: PA1-PA5 in a plain folder and one named with Arabic letters and a space (`--make-keys`, `--show-keys` on a seed file and on its DPAPI form, a node with `--device-key` and the four dir folders, PA3b the dir folders alone, a node with `--secret-file`, nothing made outside the folders); PA6 a lone surrogate refused at the start; PA7 the selftest's line; with `--old EXE` (the same source built without its manifest: the stand-in for an older Windows, which ignores it) OL1 its selftest's line WRONG, OL2 the Arabic folder refused at the start (exit 2, nothing made), OL3 the plain folder passes. Against v9.6f the plain folder passes and the Arabic one fails (G.35's proof).
- **Building:** build-msvc.ps1 links the manifest (`/MANIFEST:EMBED /MANIFESTINPUT:utf8.manifest /MANIFESTUAC:NO`), with `-Repro` too (tools\release\repro-check.ps1 takes the manifest into its folders). The Mac and Linux builds are unchanged (no manifest there; the start check is Windows' only). Every other Windows binary the network ships takes the same manifest in its own folder and the same start check in its own code (block-layer-spec 8g for mt-block).
- **As built (24 Nov, mt-node v9.6g; round 370; tools\mt-link\patches\v96g-node.py):** NEW `tools\mt-link\utf8.manifest` (the one element); build-msvc.ps1 links it (`/MANIFEST:EMBED /MANIFESTINPUT /MANIFESTUAC:NO`, with `-Repro` too) and repro-check.ps1 takes it into its folders; `paths_args_check` (P-I1: the first thing `main` does on Windows), `paths_selftest` (P-T1: its line after BR's, its result in the exit code); no call that opens a file was changed. `tools\mt-link\out\mt-node-v96g.exe`, SHA-256 dad01d8d43731234e69ace78c512a5a36e75c6ac1ba2bef026e701d901b6d8bc (3,715,584 bytes), carries exactly that manifest (read back by the SDK's mt.exe); its selftest exit 0, no WRONG, `paths ok (... the code page 65001 (UTF-8) on Windows build 26200 ...)`. Two `-Repro` builds in two folders gave the same bytes (0f30b02c...), the manifest in them. Round 370's runs (results\r370\): v9.6f (run B) the plain folder passes and the Arabic one fails, each case as predicted (PA3b: "held by another mt-node (dir.lock)", a wrong reason); v9.6g (run A) 15 of 15; the same source built without its manifest (run O) its selftest WRONG, the Arabic folder refused at the start (exit 2, nothing made), the plain folder passes: 31 of 31 with A, and 31 of 31 in each of ten runs. Its log lines hold an Arabic path in UTF-8. mt-card's builds link `tools\mt-dir\utf8.manifest` (tools\mt-dir\patches\r370-manifest.py): a scratch build read a key and wrote a card at an Arabic path that HEAD's build could not open, and two `-Repro` builds of it gave the same bytes; its own start check waits for its next version. **Owed:** the whole emulation list on v9.6g before any device; the Mac's and Linux's builds (their round trip in bytes); test_paths.py in run_list.py; mt-block's (8g).

## 11. The control port, the engine's alone (mt-node v9.6j; the program's N-R1, program-spec 6.1; specified 26 Nov before its code, round 379)
- **What was wrong (read in v9.6i):** (1) `--ctl` is a TCP port on 127.0.0.1 with no token, and its commands include
  `quit`, pairing and revoking devices, dialing: any program of any user on the device could give them; (2) a control
  connection was read inside the node's loop, for up to 2 s, before anything else was served: a local program that
  connects and sends nothing held every partner's packets for 2 s, again and again (on Windows the read even spun the
  processor, the accepted socket being non-blocking); (3) the answer was sent the same way, up to 3 s.
- **`--ctl-token FILE`** (the program's mode; the release profile carries it): FILE holds 64 lower-case hex and an
  optional newline, the start's own token (32 random bytes the engine writes before each start, in its data folder,
  readable by the owner alone). It is read once at the start; anything else in it: exit 2 "--ctl-token FILE: 64
  lower-case hex expected". The node never writes, prints or logs it (CTL-I4).
  - With a token, a control connection's first line is `auth <the 64 hex>` and its second line the command. A missing
    or wrong first line closes the connection with nothing done and nothing answered (counted `refused=`); the
    comparison takes the same time for every wrong token.
  - With a token the control address must be a loopback one (127.0.0.0/8): else exit 2 "--ctl with --ctl-token: a
    loopback address only"; and `--status-tcp` (which answers anyone) is refused: exit 2 "--status-tcp answers anyone:
    not with --ctl-token (ask `status` on the control port)".
  - Without a token (the lab's nodes, as before): commands as today; the start line says "the control port has no
    token (the lab's)".
- **Every connection, with or without a token, is served outside the loop's wait (CTL-I2):** an accepted connection
  joins a table of at most 16 (the 17th closes the oldest: `dropped=`), with 2 s for its lines (one; two with a
  token). It is read when the loop's own wait says it has bytes, never waited for. Its lines in: the command runs and
  its answer joins a send table, written when the socket takes it, 3 s at most. 2 s with nothing whole: closed with
  nothing done (`late=`); without a token, a line that came with no newline and no end within 2 s is still taken (the
  lab's clients, as before). A first line over 4096 bytes: closed (`long=`).
- **A browser's request is never a command:** a first line that is an HTTP request line ("GET /", "POST /", ... or one
  ending " HTTP/1.0" or " HTTP/1.1") closes the connection with nothing done (`http=`), with or without a token. A web
  page can make the browser send to a loopback port; Redis closes such lines for the same reason.
- **Status:** a line `CTL token=on|off served=N refused=N late=N http=N long=N dropped=N waiting=N` (v9.6r: `not_program=N` at its end, 16 (c)).
- **Invariants.** **CTL-I1:** with a token, no command runs on a connection whose first line is not the token's.
  **CTL-I2:** the node's loop never waits on a control connection: a connection that sends nothing, or reads nothing,
  costs one entry of a table. **CTL-I3:** with a token, the control port is on a loopback address and no other port
  answers commands or status. **CTL-I4:** the token never leaves the node: no line, file or answer holds it.
- **Tests** (tools\mt-link\test\test_ctlauth.py; ten runs where timing decides): CA1 no token: `status` and `quit` as
  before; CA2 the token's line then `status`: answered; CA3 `status` alone with a token: closed, nothing answered,
  `refused=` 1; CA4 a wrong token then `quit`: the node runs on; CA5 sixteen connections that send nothing, opened
  again as each closes for 10 s, while another asks `status` every 100 ms: every answer within 100 ms on v9.6j (v9.6i
  beside it, as the measure of what was wrong); CA6 an HTTP request whose body is `quit`: the node runs on, `http=` 1;
  CA7 a line of 5,000 bytes: closed, `long=` 1; CA8 the refusals at the start (a damaged token file, a non-loopback
  `--ctl`, `--status-tcp`, each with `--ctl-token`: exit 2); CA9 the token's hex in none of the node's output, files
  or answers.

## 12. The state lines the engine reads (mt-node v9.6j; the program's N-R4, program-spec 6.1; specified 26 Nov before its code, round 379)
- **Why:** the engine must never parse a sentence written for a person. The node's lines for people stay as they are;
  beside them, one line a change in a fixed form.
- **The form:** on standard output, a line that begins `EV1 ` then one JSON object (UTF-8; strings escaped as JSON
  asks: `"`, `\` and every byte under 0x20), then a newline, flushed at once. No line for people begins `EV1 `.
  `EV1` is the form's version: a new field may be added to an event (a reader ignores what it does not know); a field
  that changes meaning gets `EV2`.
- **The events of EV1** (a field marked "for people" is words to show, never parsed):

  | `ev` | fields | when |
  |---|---|---|
  | `start` | `version` ("mt-node v9.6j"), `schema` (1) | once, before any other event |
  | `partner` | `name` (the session's name: a seek's first word, or a dial's), `partner` (the partner's name in the peers file; "" for a dialed member), `state` "up" with `via` "direct" or "relay", or `state` "down" with `why` (for people) | a session up; a session that was up reset (since mt-node v9.8e never for a keys-only session: link-pake-spec 12.7, KO-I4) |
  | `path` | `name`, `partner`, `via` "direct" or "relay" | an up session's path changes kind |
  | `mapped` | `known` true, `moved` false or true | the first address the device learns it has, and each change of it |
  | `relay` | `state` "off", "no", "trial" or "proved", `why` (for people; "" when none) | the member relay's state changes (link-path-spec 8d) |
  | `meter` | `month` ("YYYY-MM"), `state` "ok", "near" or "full", `used_mb`, `ceiling_mb` | the month's state changes (link-path-spec 20) |
  | `owner` | `what` "device_paired" with `device`; "paired" with `owner`; "pair_refused" with `why` (for people); "revoked" with `device` and `self` (true when this device); "devices" with nothing else (mt-node v9.8m, directory-spec 3b.9: the owner's computers changed, at most one a second; the engine then asks `dir owner devices`) | the owner's events (directory-spec 3b) |
  | `friend` | (mt-node v9.8n, directory-spec 3b.10) `what` "made", "ended", "devices", "name" or "confirmed", with nothing else: no key and no name (the engine then asks `dir friend list`); "devices" also when how many of a friend's devices are on changed, at most one a second | the owner's friendships changed on this device |
  | `invite` | (mt-node v9.8r, directory-spec 3b.12; built, not run) `side` "made" or "taken", `state` "waiting" (made), "looking" (taken), "signing", "done" or "failed"; `why` (failed: 3b.10's words of the step, or "your own invite", "cancelled", "expired", "used", "no link pairing", "peers file", "no random source"); since v9.8u (round 962, 3b.10 rule 4) `said` "other" beside a `why` that the other side told ("too many friends", "old owner", "clocks apart": its refusal, not this side's own finding; absent otherwise); `friend` (done alone: the other owner's key). Never the invite's text, its secret or a name | an invite's run changes state (`dir friend invite-new`, `invite-take`, `invite-cancel`, `invite-status`); at `done` the engine asks `dir friend list` |
  | `recnew` | (mt-node v9.8o, directory-spec 3b.11) `what` "waiting", "applied" or "cancelled"; since v9.8u (round 962) a "cancelled" carries `why`: "stop" (another computer said no), "stop-here" (this computer's own no), "removed" (this computer was removed), "recovery" (a SUCCEED of the owner is held), "owner" (paired to another owner); no key and no hash (the engine then asks `dir owner recstat`); "cancelled" also when a SUCCEED of the owner is taken while one waits | the owner's change of recovery words moved on this device: one without the current words began its two days here, the new record was taken, or a computer of the owner said no |
  | `pay` | (mt-node v9.8s, economy-protocol-spec 15.6; built, not run; only in a build that holds the path to the ledger of credits) `what` "balance", "history" or "stale", with nothing else ((round 971, mt-node v9.8x; directory-spec 3b.13) also `what` "floor" and "removed" with nothing else, "penalty" with `n`, "tickets" with `n` or `code`, "work" with `epoch`, `accepted`, `refused`); or `what` "send" with `id` (the first 16 hex of the transfer's id), `state` "waiting", "registered", "applied", "dropped", "refused" or "dead", and `code` (the ledger's refusal number of economy-protocol-spec 14.5 when refused, else 0). Never a key, an address or an amount | the owner's figures at the ledger changed on a proven answer (the engine then asks `dir pay status`); a page of the history asked by `dir pay history` came (the engine asks the same line again); an answer was refused because it proves an older root, or another root of the same epoch, than the one held (the figures stay); a transfer made by `dir pay send` moved on |
  | `fallback` | `state` "used" or "unused", `why` (for people) | the public address server (link-path-spec 22b's fallback) starts or stops being asked: "used" when no member can be asked (each period once), "unused" when the members answer again (v9.6k) |
  | `stop` | `why` "quit"; or (v9.6r, 16 (f)) `why` "port_held" with `which` "udp" or "control" | a clean stop, the last event; or a port the engine named that cannot be had: the last event before exit 4 (13, 16) |
  | `pake` | (v9.8a, link-pake-spec 12.3) `side` "home" or "new", `state` "showing", "looking", "found", "confirm", "pairing", "done" or "failed"; `tries_left` (home), `dropped` (new), `why` (failed: one of link-pake-spec 12.3's words; since v9.8j an own pairing's four more, 12.8: "no owner step", "another owner", "owner refused", "owner unanswered"); since v9.8n (directory-spec 3b.10) every event of a friend's code with its step carries `kind` "friend" (the pairing code's events carry no `kind`), its `state` is also "signing" (the friend's step), its `why` also "your own code", "bad offer", "clocks apart", "old owner", "too many friends" or "no answer", since v9.8u (round 962) with `said` "other" when that word is the other side's refusal told to this one (directory-spec 3b.10 rule 4), and its "done" carries `friend`, the new friend's owner key in full (64 hex) | a pairing by a short code changes state or count; never the code, the new device's name or system (`pake status` answers those to the engine) |

  `device` and `owner` are a key's first 8 bytes in hex (16 characters), as the node's lines for people name them.
- **Invariants.** **EV-I1:** every `EV1` line is one JSON object of one event above with its fields and no other.
  **EV-I2:** no event holds an address, a port, a file's path or any key but a 16-hex device id: the engine's logs may
  leave the device in a problem report (problems-spec). **EV-I3:** a change is said once: no event repeats a state
  that did not change. **EV-I4:** `start` first, `stop` last (v9.6r: at a clean stop, and before exit 4: 16 (f)).
- **Tests** (tools\mt-link\test\test_events.py): EV1 `start` first, every line one JSON object of a known event
  (EV-I1); EV2 a pair up: `partner` up on both nodes, `via` direct; EV3 a partner quits: `partner` down on the other,
  and the quitting node's `stop` last (EV-I4); EV4 a member relay's start: `relay` "trial"; EV5 a meter ceiling of 1 MB
  and 2 MB carried: `meter` "near" then "full", each once (EV-I3); EV6 `mapped` known once at the start; EV7 no address,
  port or path in any event of the run (EV-I2); EV8 the selftest's EV line: a quote, a backslash, a tab and a byte under 0x20 escaped; EV9
  the owner's events, in tools\mt-dir\test\test_owner.py's new OW7 (its pairing and revoke cases' nodes: "paired",
  "device_paired", "revoked").

## 13. The start: its exit codes, a held port, the ways to be reached (mt-node v9.6l; release-profile-spec D5 and D15, its N2 and N4; round 384, 26 Nov 2026; specified before its code)
- **What was wrong (read in v9.6k):** (1) a port held by another program was exit 1 like every start that failed (the first
  UDP socket's bind, `bind udp N failed`; the control port's listen, `control ADDR failed`), so the engine could not tell F09
  ("another program is using port {port}") from a start that cannot work, and read one line of the error stream to draw a new
  port (release-profile-spec 4.2, named there); (2) on Windows the control port's socket was bound with SO_REUSEADDR: when
  another program held the port with SO_REUSEADDR too, Windows let both listen on it (measured on this PC, 26 Nov: the second
  bind and listen succeed, two listeners on one port), so the engine's connection, the token in its first line, could reach
  the other program (CTL-I4); (3) a node with keys and no partner, no invitation, no relay offer, no `--open` and no `--card`
  was refused at its start ("no peer in"), though `--dir` makes it a directory node (D15).
- **The codes** (a start's end; a one-shot command such as `--make-keys` or `--router-kind` keeps its own):

  | code | when |
  |---|---|
  | 0 | a clean stop: `quit`, the break signal, SIGTERM |
  | 1 | a start that failed for any other reason: a key file unreadable, the directory's folder held by another node or its sequence file damaged, a bind or listen that failed with another error than code 4's, no way to be reached (below), the status port's or the datagram program's port |
  | 2 | its options refused: an unknown option, no `--udp`, a bad `--ctl-token` file, options that do not go together, a path Windows cannot carry (section 10) |
  | 4 | **new:** a port the engine named cannot be had: the first UDP socket's bind (`--udp N`) or the control port's bind or listen (`--ctl`) failed with the address in use (WSAEADDRINUSE on Windows, EADDRINUSE elsewhere) or with its access refused (WSAEACCES: a port another program holds for itself alone, or one of the system's excluded ranges; EACCES elsewhere: a port under 1024) |
  | 9 | MTL_TEST_PAIR_DIE's stop (a test switch) |

  4 is mt-block's code for its door (block-layer-spec 8i), free in mt-node's table (release-profile-spec 3.6).
- **The line:** at 4, one line on the error stream whose first words are exit 1's, so a reader of v9.6k's line still
  matches: `bind udp N failed: the port cannot be had: another program is using it (the system's error E): exit 4 (link-spec
  13)`, or `control ADDR failed: ...`; with WSAEACCES or EACCES the reason reads `the system refuses this program access to it
  (another program holds it for itself alone, or the system keeps it)`. Any other failure keeps exit 1 and its line as before.
- **The control port's socket on Windows: SO_EXCLUSIVEADDRUSE in place of SO_REUSEADDR.** The bind then fails whenever another
  socket holds the port, whatever that socket's options, and while the node holds it no other program can bind it. Elsewhere
  SO_REUSEADDR stays: on Linux and macOS it lets a restart take back a port its last run left in TIME_WAIT, and it never lets a
  second socket listen where another listens.
- **What comes before is unchanged:** what the node did before that bind or listen (the key read or made, the directory's
  folders, its lock, the day card) is as at exit 1. A kept port (link-path-spec 23) that is taken still gives way to a fresh
  one; the second door, the home network's socket and the IPv6 socket still go without theirs when they are taken: none of
  them is a port the engine named.
- **The ways to be reached (D15):** a node with keys starts when it has at least one of: a partner (`--peers`), an invitation
  (`--pair`), the relay's offer on, `--relay-serve`, `--open`, `--card` (it dials), or **`--dir` (new)**: a directory node
  publishes its hand-over cards (`--dir-own`), keeps a head's view (`--dir-cards`), makes its day card (directory-spec 3a.1),
  answers its owner's pairing (directory-spec 3b) and is asked by the engine to dial (`dial`, `dir`): each is a way it reaches
  or is reached. With none of them: exit 1, `no peer in FILE (role and public key a line), and no other way to reach or be
  reached (--pair, --relay-offer, --open, --card, --dir): link-spec 13`.
- **Failure cases:**

  | case | what is seen | what the node does |
  |---|---|---|
  | `--udp N` held by another program (bound, with or without SO_REUSEADDR) | WSAEADDRINUSE / EADDRINUSE | exit 4, its line |
  | `--udp N` in a range the system keeps, or held for itself alone | WSAEACCES / EACCES | exit 4, the access reason |
  | `--bind` names an address this host does not have | WSAEADDRNOTAVAIL / EADDRNOTAVAIL | exit 1, `bind udp N failed` (not a held port) |
  | the control port held by another program listening, bound only, or held for itself alone | the bind's or the listen's error | exit 4, its line |
  | the control port held by a program that bound it with SO_REUSEADDR (Windows) | v9.6k: both listen; v9.6l: WSAEADDRINUSE | exit 4 |
  | `--ctl` cannot be read as an address | no socket | exit 1, `control ADDR failed` (as before) |
  | the status port (`--status-tcp`, the lab's) held | its listen | exit 1, `status ADDR failed` (not a port the engine names) |
  | a kept port of an open device taken (link-path-spec 23) | its bind | a fresh port, said; no exit |
  | the key file unreadable, the folder's lock held, a damaged sequence file | as before | exit 1, as before (PORT-I4) |
  | keys and no partner, invitation, offer, `--open`, `--card` or `--dir` | the options | exit 1, its line |
  | keys and `--dir` only | the options | starts (v9.6k: exit 1) |

- **Invariants:** **PORT-I3** mt-node exits 4 only when the first UDP socket's bind or the control port's bind or listen failed
  with one of code 4's errors, never after its control port listens; **PORT-I4** every other start that fails keeps its code (1
  or 2): none becomes 4; **PORT-I5** on Windows no other socket shares the node's control port while it runs (its bind is
  exclusive; **round 965, open item B.52 (g):** on Linux and macOS the same holds by the system's own rule and needs no
  code: a second TCP listener on the same address and port is refused with "address in use" unless BOTH sockets set
  SO_REUSEPORT, which mt-node never sets; SO_REUSEADDR, which it sets there, only lets a port in TIME_WAIT be bound
  again and never shares a listening one (on Windows SO_REUSEADDR does share, which is why the Windows bind is
  SO_EXCLUSIVEADDRUSE). Read, not measured: test_ctlauth.py's CA10 binds the node's control port again from
  the test on any system and expects the refusal); **REACH-I1** a node with keys starts only with a way to reach or be reached, and `--dir` is one.
- **Tests:** the selftest's line `start rules SR` (the code of each bind error: in use and access refused 4, an address not
  here, a bad argument, a buffer shortage and none 1; the ways to be reached, `--dir` among them); NEW
  tools\mt-link\test\test_startrules.py (section 14's list ends it).

## 14. The test commands behind MTL_TEST; the switches nobody used, removed (mt-node v9.6l; release-profile-spec D20 and the X rows of its section 6, its N3 and N6; round 384; specified before its code)
- **`testdrop PORTS` and `rebind`** run only while MTL_TEST is set; without it each is an unknown command, answered `?` and
  doing nothing, as `debug`, `meter test-full`, `dir feed` and `dir unfeed` already were. Every test that sends them sets
  MTL_TEST=1: test_dial.py (DL7's member, DL10's two members), test_life.py, test_relay.py and test_rebind.py (each node);
  test_v65.py did already. MTL_DROP_FROM_PORTS, the environment's form of `testdrop` (test_relay.py), stays a test switch the
  release's clean environment leaves out (release-profile-spec RP-I1): named, not gated here. **Since v9.6r (16 (c)):** read only
  with MTL_TEST.
- **Removed, not kept behind MTL_TEST:** MTL_NO_HC (v8.7: half-close not offered), MTL_NO_J (v8.8: first messages as v8.7 sent
  them) and MTL_NO_HOME_KNOCK (round 246b's bisection): no test used them, and a switch nobody runs is behaviour a release
  carries untested. **MTL_DEBUG, removed too (the choice asked of N6):** it printed a session's congestion figures on the error
  stream every 0.1 s; the status's SESSION line carries the same figures (cwnd, srtt, what is in flight, retransmissions), the
  error stream is the engine's log of the child, not a trace's, and no test or tool read it. Kept as a test switch it would
  still be a second, unchecked way of printing a session's state.
- **Named, not changed here:** the lab's other commands the control port takes without MTL_TEST (`shape`, `shape-peer`,
  `set`, `timer`, `peer`, `seek`, `drop`, `repunch`, `hint`, `relay`, `log`, `peerlog`): with the token only the engine can
  send any of them (CTL-I1), and the engine sends none (release-profile-spec D12); gating each needs its tests found first.
  **Since v9.6r (16 (c), TEST-I2):** with a token and without MTL_TEST they are answered `?` and do nothing; without a token
  (the lab's nodes and the tests) as before.
- **Invariant TEST-I1:** without MTL_TEST, `testdrop` and `rebind` change nothing (no port dropped, no socket made again).
  Since v9.6t (round 437, link-path-spec 16's B6) `paths NAME`, a test command that reads a session's paths, is answered `?`
  without MTL_TEST too.
- **As built and run (round 384, 26 Nov 2026; mt-node v9.6l, tools\mt-link\out\mt-node-v96l.exe, the second build (-Repro), sha256 6ffae67ef8bde23934de4450a90f72ac547bbf8b3455e9a96f120b65991a2d85; tools\mt-link\patches\r384-node.py):**
  sections 13 and 14: `port_exit_code` and `port_held_why` (pure; mt-block's door_exit_code's rule), the first UDP socket's bind
  and the control port's `tcp_listen` (its error kept; SO_EXCLUSIVEADDRUSE on Windows) ending 4 with their lines,
  `start_reachable` (REACH-I1, `--dir` one of its ways), `test_cmd_gated` in `control`, the four switches' code taken out; the
  selftest's SR line. test_startrules.py (results\r384\sr-run1d.txt): 18 of 18; every holder of the control port (listening,
  SO_REUSEADDR and listening, bound only, SO_EXCLUSIVEADDRUSE) gives 10048 against the exclusive bind. The same cases on v9.6k
  (sr-run2.txt), the measure of what was wrong: 4 of 15; exit 1 at every held port, and beside a holder with SO_REUSEADDR
  v9.6k started and listened on the same port. The four tests that send `testdrop` or `rebind` run with MTL_TEST=1
  (tools\mt-link\patches\r384-tests.py). Named: a one-shot command that binds (`--router-kind`) keeps exit 1; the lab's other
  control commands stay ungated (14).
- **Tests:** the selftest's SR line (the two commands' gate, with and without MTL_TEST); test_startrules.py's TC cases; the
  four tests named above, run on v9.6l with MTL_TEST=1.

## 14a. Every test switch behind MTL_TEST: a build's choice, off (round 977, lane L, 9 Dec 2026; open item E.8 (a); mt-node v9.8z; BUILT BEHIND A COMPILE-TIME DEFINE THAT NO BUILD SCRIPT GIVES; its compile alone was checked)
- **The state.** Of the 61 test switches mt-node reads (the list at the head of mt-node.cpp, checked by
  test\lint_switches.py), 24 are read without MTL_TEST: the test frames set them alone. The release profile gives
  none of them, and a node's environment is its owner's, so nothing is open by them; but one rule for all is
  simpler to state: a test switch does nothing unless MTL_TEST is set.
- **The rule (only in a build compiled with `MTL_GATE_TEST_SWITCHES`).** Every read of an environment name of the
  two families (`MTL_TEST_` and `MTD_TEST_` followed by at least one character) gives "not set" unless MTL_TEST is
  set. MTL_TEST itself and every other name (the lab's `MTL_*` names of the second list) are read as before. It is
  one place: after the file's last include, the C library's read is routed through the rule for the rest of the
  file (the headers above it read no test switch), so a new switch is gated without a line of its own.
- **Without the define** (every build script today: build-msvc.ps1, the Linux and Mac lines) the file adds two pure
  functions and a constant and no read changes: the binary's behaviour is v9.8y's, the 24 stay "read without
  MTL_TEST" in the list, and lint_switches.py's verdict is unchanged.
- **Round 986 (10 Dec 2026; plan 12 Q34, decision 295): the release's build gives it.** tools\mt-link\build-msvc.ps1
  gains `-Release`, which gives `/DMTL_GATE_TEST_SWITCHES`; `-ReleaseKeys` (the release's line) gives it too; and
  tools\release\repro-check.ps1 `-Release` builds its two mt-node copies with it. Every lab build (no `-Release`, no
  `-ReleaseKeys`) is unchanged, so the test frames need no MTL_TEST of their own and lint_switches.py's rule stands.
  The gated build's own selftest ran (round 986); its whole emulation list is the end's (tests owed).
- **Turning it on is a decision with a whole list run behind it** (section I of the open items, 34). Then: (1) the
  build line gains `/DMTL_GATE_TEST_SWITCHES` (`-D` on Linux and the Mac); (2) the 24 lines of the list lose "read
  without MTL_TEST" and lint_switches.py's rule for the gate reads the define (today it looks for the gate's words on
  the reading line); (3) every test frame that sets one of the 24 for a node gives that node MTL_TEST=1 as well.
  By reading (round 977): the frames that set one of the 24 and set MTL_TEST for no node: scenario.py,
  fw6net.py, repeat_part6.py, test_advice.py, test_buildkeys.py, test_comeback.py, test_crossing.py,
  test_ctlauth.py, test_devicekey.py, test_events.py, test_heads.py, test_intro.py, test_invite.py, test_ipv6.py,
  test_ipv6first.py, test_keystore.py, test_matrix.py, test_memberstun.py, test_mesh.py, test_pair.py,
  test_partnerword.py, test_portmap.py, test_private.py, test_region.py, test_relay3.py, test_relaydoor.py,
  test_relayoffer.py, test_split.py (tools\mt-link\test) and the block suite's test_public.py. The frames that set
  MTL_TEST for some node already, each node's environment to be read one by one: test_birthday.py, test_dial.py,
  test_dirblock.py, test_forgedj.py, test_frcarry.py, test_freshdoor.py, test_friends.py, test_frinvite.py,
  test_keepport.py, test_life.py, test_meter.py, test_minver.py, test_openports.py, test_owndev.py, test_paths.py,
  test_pay.py, test_recnew_node.py, test_strangers.py, test_v65.py, test_v7.py (tools\mt-link\test) and
  test_dialback.py, test_dirlocal.py, test_dirnet.py, test_disk.py, test_meet.py, test_owner.py (tools\mt-dir\test).
  MTL_TEST also opens the test commands of section 14 on those nodes (`testdrop`, `rebind`, `test-suspend`, the
  debug words): a frame that relied on a command being unknown without it must be read again (named).
- **Invariant TEST-I2 (a gated build):** with MTL_TEST unset no name of the two families changes anything.
- **Failure cases.** A switch read before the gate's place: none (every read stands below it; a header that came to
  read one would escape the gate: lint_switches.py reads mt-node.cpp alone, named). A name spelled `MTL_TEST_` with
  nothing after it: not a switch. The selftest of a gated build was not run: a self check that sets one of the 24
  for itself without MTL_TEST would fail there (to be seen at the first gated build).
- **Tests (written, not run):** the selftest's part in the round's line (the rule on a clock of its own: a name of
  each family refused without MTL_TEST and given with it; MTL_TEST, another `MTL_` name and a foreign name
  untouched) and the build's word `gate=on` or `gate=off`; a compile of the gated form (cl /Zs, done). The whole
  list on a gated build with the frames changed: the decision's run.

## 15. The members' doors changed on the control port, with no restart (mt-node v9.6n; the program's N-R5, its open item E.15 (f); round 386, 26 Nov 2026; specified before its code)
- **What was wrong (read in v9.6m):** `--open-ports P,P` is read once, at the start, and nothing changes it after. The engine
  runs one mt-block member a run held whole, each with its own door (program-spec 52), so each time a member's door comes or
  goes it stops mt-node and starts it again (a shortcut named there, MB-E4). Each such restart drops every session the node
  holds (its partners, the members it dialled and the heads that dialled it, the directory's swarms and views, the relay's
  pairs), costs every first contact again, and gives the node a new control token, which a member started before kept
  (block-layer-spec 8h, until mt-block v2.144).
- **What the list gates (every use of `open_ports` in v9.6m, read):** (1) a stranger's session (one `dc_stranger` makes: a
  dialer with a card, an expected key, one our relay introduced; `dk` 3) takes a copy as its `allow` when it is made; (2) that
  session's `F_OPEN` is served only as a local connection to 127.0.0.1:PORT for a PORT of its copy, any other closed with its
  `REFUSED` line and an `F_CLOSE`; (3) the status's `DIAL` line shows the list (`ports=`), and (4) each such session's own
  status line its copy (`allow=`). Nothing else reads it: the lab's partners (`seek ... allow`, `peer`) keep the lists their
  own lines give; our own dials (`dial`: we are the dialer, the maps are ours) and the short contacts (datagrams only, no
  stream at all: DC-I2) never open a stream on this device; the published card's field 18 (the door a dialer names) is copied
  from the member's own hand-over card (directory-spec 10.2), never from the list; the ways to be reached (13's REACH-I1)
  count `--open`, not its ports. v9.6m's parse kept a port named twice and skipped, silently, an entry that was no port.
- **The command:** `open-ports LIST`, a control line as every other: with a token, the connection's second line after
  `auth <hex>` (11, CTL-I1); without one (the lab's), as before. It is the engine's, not a test's: no MTL_TEST (14).
  - **LIST** is `-` (no door), or ports separated by commas: each a decimal number from 1 to 65535 written without sign,
    space or leading zero; at most 16 ports (the serving strangers' pool is 16, link-path-spec 19, and a device runs one
    member a run held whole, each holding its layers in memory: the engine's guard, program-spec 52, keeps them far fewer);
    none twice; none the node's own control port, nor its status port (`--status-tcp`, the lab's); the whole LIST at most
    95 bytes (16 ports of five digits and 15 commas). The order is kept as given; the status shows it.
  - **Its answers:** `ok N` (N the number of ports now listed: 0 for `-`), or one line `err <why>` with one of these whys:
    `open-ports takes one list: P,P,... (1 to 65535) or - for none` (no list, or more than one word); `the list is longer
    than 95 bytes (16 ports at most)`; `a port is a number from 1 to 65535, without sign, space or leading zero`; `port N is
    listed twice`; `at most 16 ports`; `port N is this node's own control port` (or `status port`). An `err` changes nothing.
  - **What `ok` does, inside the command's own run** (one pass of the loop, before its answer is queued): the node's list is
    replaced; every stranger's session's `allow` is replaced by it (those waiting for their card and the short contacts too);
    every stream of such a session whose port is no longer listed is closed at once: its closing line logged (9's form, its
    why `its door left the open ports (link-spec 15)`), its bytes not yet given to the local program dropped, its local
    connection closed, `F_CLOSE` sent once (the dialer's local program sees its connection end), and the stream forgotten, so
    a `DATA` of it that comes later is dropped as any unknown stream's. A stream to a port that stays listed is untouched. A
    port added is reached by the next `F_OPEN` that names it, on a session already up or a new one: no reset, no new
    handshake, no new card. The same list again: `ok N`, nothing closed. One line in the log: `OPEN-PORTS <the new list>
    (was <the old>): N streams of strangers closed`.
  - **Not changed by it:** the lab's partners' own lists, our own dials and their maps, the directory's datagrams, the
    published card (its field 18 is the member's own: a member's new door comes with its new hand-over card, 10.2's
    re-issue).
- **A stranger's `F_OPEN` is always judged by the list (v9.6n):** v9.6m sent a stranger's `F_OPEN` that named no port (v2's
  three bytes) to the session's target when its list was empty: an address of nothing, which every system refuses. Now every
  `F_OPEN` of a stranger's session is judged by its list; one without a port is refused with its `REFUSED` line and an
  `F_CLOSE`.
- **`--open-ports` at the start** is the start's list, by the command's rule; an empty value or `-` is no door. A list the
  rule refuses, or the option given twice, is exit 2 (13's code for options refused) with one line
  `--open-ports LIST: <why> (link-spec 15)`, or `--open-ports given twice: one list (link-spec 15)`. (v9.6m added a second
  option's ports to the first's.) The engine's profile gives the running members' doors there (`{open_ports}`) and, from
  v9.6n on, can change them with the command: the program's side (program-spec 52's MB-E4, its shortcut replaced).
- **Status:** the `DIAL` line's `ports=` is the current list (`-` with none); at its end `ports_set=N ports_closed=N
  ports_refused=N` (the commands taken, the streams they closed, the lines refused). Ports only: no address there, nor in
  any answer.
- **States:** the node holds one list L, at the start `--open-ports`'s; `ok` is its only change. Every stranger's session's
  `allow` is L.
- **Failure cases:**

  | case | what is seen | what the node does |
  |---|---|---|
  | `open-ports` with no list, or with two words or more | the line | `err open-ports takes one list ...`; nothing changes |
  | a list over 95 bytes | the line | `err the list is longer than 95 bytes ...`; nothing changes |
  | an entry that is no port: empty (`80,`, `,80`, `80,,81`), a sign, a space, a letter, a leading zero, 0, over 65535 | the line | `err a port is a number from 1 to 65535 ...`; nothing changes |
  | a port twice | the line | `err port N is listed twice`; nothing changes |
  | 17 ports or more | the line | `err at most 16 ports`; nothing changes |
  | the node's own control port, or its status port | the line | `err port N is this node's own control port` (`status port`); nothing changes |
  | with a token: no token's line, or a wrong one | the connection | closed, nothing done, nothing answered (CTL-I1; `refused=`) |
  | the same list again | the line | `ok N`; no stream closed |
  | a port nothing listens on | a stranger's `F_OPEN` to it | the local connect refused, `F_CLOSE` (as v9.6m) |
  | a removed port's stream with bytes in flight either way | `ok` | closed at once: what was for the local program dropped; what it had sent before goes to the partner ahead of the `F_CLOSE` (one ordered flow of frames) |
  | a removed port's `F_OPEN` that comes after `ok` | the frame | `REFUSED`, `F_CLOSE` |
  | `--open` off | `ok` | the list kept, used by the expected keys' sessions (link-path-spec 19's `expect`: a chain's lead and warm key) |
  | a session waiting for its card | `ok` | its `allow` replaced; it has no stream yet (DC-I2) |
  | the lab's `seek` and `peer` sessions | `ok` | untouched |
  | `--open-ports` refused by the rule at the start, or given twice | the options | exit 2, its line |

- **Invariants.** **OP-I1:** a stranger's session opens a local connection only to 127.0.0.1:P for a P in the node's list
  as it is when its `F_OPEN` is read. **OP-I2:** after `ok`, every stranger's session's list is the new one. **OP-I3:** after
  `ok`, no stream of a stranger's session to a port outside the list is open or gives its local program a byte: each is
  closed before the answer is queued. **OP-I4:** an `err` changes nothing: the list, every session's list, every stream.
  **OP-I5:** the list holds at most 16 distinct ports from 1 to 65535 and never the node's own control or status port, at
  the start as after every `ok`. **OP-I6:** the command runs only as every command (CTL-I1); its answers and the status hold
  ports only. **OP-I7:** the lab's partners (`seek`, `peer`) and our own dials are untouched by it.
- **As built and run (round 386, 26 Nov 2026; mt-node v9.6n, tools\mt-link\out\mt-node-v96n.exe (-Repro), sha256
  17446b6f356b63863c5dc2109fdca7457cc0f3802655d8e064f9b4254376b633; tools\mt-link\patches\r386-node.py):** open_ports_parse (the
  one rule, for the start and the command), op_control (the command, inside the control line's own run), the gate's `dk == 3`,
  the DIAL line's three counts, --open-ports read after the options; the selftest's OP line (98 lines, exit 0, no WRONG, with and
  without MTL_TEST). test_openports.py 11 of 11 (results\r386\op-run2b.txt): an added door echoed 0.015 s after its `ok` on the
  session already up, a removed door's open stream ended under 1 ms after its own `ok` with its closing line's why, ten flips of
  ten (an added door 0.0-0.016 s, a removed one under 1 ms), the start's rule nine of nine. v9.6m (`--old`, op-run3.txt), the
  measure of what was wrong: 1 of 2, the command answered `?` and the added door refused. The touched tests once
  (results\r386\list4\): test_dial 12 of 12, test_forgedj 4 of 4, test_friends 9 of 9, test_private 9 of 9, test_ctlauth 10 of
  10; test_strangers 8 of 9, its ST8 missing on v9.6m alike (0 of 3 each) and passing on v9.6j (3 of 3): not this section's
  (after a router restart the partners' word kept the old mapped address: the manager's to weigh). Named: until the engine sends
  the command it still starts mt-node again when the doors change (program-spec 52's MB-E4, the program's); a stranger's `F_OPEN`
  naming no port is refused by the gate, seen in the selftest only (a dialer's map always names its port).
- **Tests:** the selftest's line `open ports OP` (the list's rule: `-` and an empty value none, the range's ends, the order
  kept, 16 ports of five digits, a 17th, each refused form, the control and status ports; `open-ports` on a stranger's
  session and a lab partner's in memory: the removed port's stream closed with one `F_CLOSE` and forgotten, the kept one
  untouched, the partner's list and stream untouched, an `err` changing nothing; a stranger's `F_OPEN` refused with no port
  and with a removed one, nothing connected). NEW tools\mt-link\test\test_openports.py: OP1 the start: a stranger's map to
  a listed door echoes, its map to another door is refused; OP2 an added door: `ok 2`, the same session's map to it echoes
  at once (the first bytes back within 1 s of `ok`), no reset, the first door's open stream untouched; OP3 a removed door:
  `ok 1`, its open stream closed within 1 s, a new stream to it refused, the other door untouched; OP4 the line without the
  token, or with a wrong one: nothing answered, `refused=` up, the list and the doors unchanged; OP5 each refused line: its
  `err`, the list and an open stream unchanged; OP6 `-`: every stream closed, new ones refused, then a door again; OP7 the
  same list again: `ok`, its stream untouched; OP8 the start's rule (exit 2 and the line for each refused list and for the
  option twice; `-` and an empty value start with none); OP9 a lab node with no token takes the command; OPF ten flips of a
  door, added and removed, each within 1 s (the timing part: ten passes). On v9.6m (`--old`: OP1 and OP2), the measure of
  what was wrong: the command answered `?` and the added door refused.

### 15a. The store door: `store-port N|-` (mt-node v9.8x; round 971, 9 Dec 2026; program-spec 147.5 part 1; specified before its code; BUILT, NOT RUN)
The program serves its store's files on a loopback door of its own (program-spec 147) and draws that door's port at
each opening. For a far computer's dial to reach it, the holder's node must admit the port as it admits a member's
door. A line of its own, so that the store never takes one of the members' 16 places.
- **The line (the program's token, as `open-ports`):** `store-port N` (N: 1 to 65535, written as an entry of
  `open-ports` is: no sign, no space, no leading zero) or `store-port -`. Answers: `ok N`, `ok -`; `err ` and why:
  `store-port takes one port (1 to 65535) or - for none`; `a port is a number from 1 to 65535, without sign, space or
  leading zero`; `port N is this node's own control port`; `port N is this node's own status port`; `port N is one of
  the open ports (a member's door)`. And `open-ports` refuses a list that names the store door: `port N is the store
  door (store-port)`. One port at most; a new N replaces the old one.
- **What it admits:** a stranger's session (a dial by card, 19) may open a stream to 127.0.0.1:N exactly as to a port
  of its list: the same `F_OPEN`, the same checks before it (the card, the proofs, the session's bounds), the same
  connection to this device alone. Nothing else changes: no card field names the door, no announcement is made, the
  lab's partners (`seek`, `peer`) and our own dials are untouched.
- **Only while the program says so (SP-I2).** The node forgets the door 180 s after the last `store-port N` (the
  program says it again every 60 s while its door is open; the same N again changes nothing and closes nothing). A
  door forgotten, replaced or set to `-` closes at once every stranger's stream to it, as `open-ports` does for a
  port that left its list, before the answer is queued. So a program that died leaves no port of this device open
  to strangers for longer than 3 minutes, and another local program that later listens on that port is not reached.
- **The status:** the `DIAL` line gains `store=N|-` at its end, then `store_set=`, `store_closed=`, `store_refused=`,
  `store_lapsed=` (counts).
- **Invariants.** **SP-I1** a stranger's session opens a local connection only to a port of its list or to the one
  store door, as each is when its `F_OPEN` is read (OP-I1 with one more port). **SP-I2** the store door is admitted
  only between a `store-port N` and the first of: `store-port -`, another N, 180 s without the line. **SP-I3** an
  `err` changes nothing. **SP-I4** the store door is never one of the open ports, nor this node's own control or
  status port.
- **Failure cases.** The program dies: the door lapses in 180 s; a stream open then is closed. The program draws a
  port that is a member's door: refused; it draws another. `open-ports` later names the store door: refused, the
  list unchanged. A node before v9.8x answers `?` to the line: the program reads that as "not admitted" and serves
  this computer alone, as today.
- **(round 974) Part 2 is built: 15b; part 3 of program-spec 147.5 is NOT built. Part 2 as round 971 designed it:** a fetching computer must learn who
  holds a file and at which door. As a field of the member's card: **field 21, the store door** (u16, the port a
  dialer names in `dial CARD PORT` for the store, beside field 18's member door), present only while the node holds
  a `store-port` and the card is issued again when it changes (at most once in 60 s, 10.2's rule for a card's
  re-issue; **(round 974) corrected: 10.2's rule is 10 s after the last card, m5, and that is what 15b builds**). The holder of a block's layers holds that block's units, so the card already says WHAT it holds
  (field 6); the field says only where. Against a record of holders by hash (a second way): the card costs no new
  message, no new store and no new lookup, and a fetching head already holds the cards of the members it would ask;
  the record would serve files no member's card names (a manifest, a release), which the publisher serves today.
  Named with it: the program draws a new port at each opening, so the field changes at each start of the program
  (a card a start: within 10.2's bound); and a card names a door that may have lapsed (the dial then finds the port
  refused and takes the next holder). Part 3 (a peer source made from the dial's address) is the program's.
- **Tests (written, not run but the selftest's).** The selftest's line M971: the line's forms, each refusal, a
  stranger's stream to the door kept by `open-ports`' change and closed by `-`, by another N and by the lapse; a lab
  partner's stream untouched; `open-ports` naming the door refused. tools\mt-link\test\test_openports.py **OP10**
  (on the control port alone: the line's answers, six refusals, `open-ports` naming the door refused, the DIAL
  line's `store=` and counts, and with MTL_TEST_STORE_LIFE_S=3 the door gone after 3 s of silence). OWED and not
  written: a stranger's dial through the door with real processes (a dialed pair as OP1's, a listener on the door).

### 15b. The store door on the member's card: field 21, and `dial CARD store` (mt-node v9.8y; round 974, 9 Dec 2026; open item E.3b; program-spec 147.5 part 2; 15a's design; specified before its code; BUILT, NOT RUN)
15a admits the program's store door for a stranger's dial; nothing told a fetching computer that a holder has such
a door, or its port. This is part 2: the holder's card says it, and a dialer names it by a word.
- **The field (directory-spec 4a, row 21; mt-card.h `F_STORE` and `store_door`).** Type 21, two bytes: the port
  (u16, little-endian, never 0) a dialer names for the holder's store. A reader takes it in that form alone: a
  field 21 of another length, or naming port 0, is "no store door", and the card is not refused for it (SP-I7).
  **An older reader is not disturbed, by reading the code:** a card's fields are type, length, value in rising
  order; mt-card.h's `parse` keeps every type and checks the size only of the types it names; no version names 21
  before this one, so every node, member and program before round 974 keeps the field as a type it does not know
  (the card tool's selftest has held such a type, 200, since round 287) and passes the card on with its signature
  whole. The cost is 5 bytes of the card's 1,200.
- **When the node writes it (SP-I5).** On a published card (directory-spec 10.2), only while all three hold: a
  `store-port N` is held (15a's SP-I2); the member is open to strangers (`--open`: only a stranger's session is
  admitted to the door, SP-I1, so a private member's door could not be reached by the card); and the card with
  the field stays within its 1,100 bytes after every other field is placed. The field is added last and
  displaces nothing: a card that would pass 1,100 bytes with it goes out without it (the `DIAL` line's
  `store_nofit`), never without field 12 or an entry of field 20 for its sake. **It is never copied from a
  hand-over card** (SP-I6): the block layer does not know the door, and a type 21 found in a hand-over file is
  dropped before the node's own word is placed.
- **The re-issue.** Field 21 is part of 10.2's state: when it appears, changes or leaves, the card is issued
  again by 10.2's own rule (m5: 10 s after the last card at the earliest). The program says the same N every 60
  s: nothing changes and nothing is issued. A door that lapsed (180 s without the line) leaves the next card.
- **The dialer: `dial CARDFILE store [as CARDFILE]`.** The word `store` in the port's place: the port is the
  card's field 21, read after the card's structure and used only once the card checked (its signature covers the
  field as every byte of the card). The answers are `dial CARDFILE PORT`'s own (`ok 127.0.1.x:PORT` once the
  stream is mapped). One new refusal: `err the card names no store door` (no field 21, or one not of the form):
  said from the card's structure, before the card is checked, and no count of a card's checks or of the store door
  moves (card_bad, old, store_nofit; the `DIAL` line's `dials` counts every dial line past its form, this one too:
  round 1001's reading of v9.8zj, which counts it so) (a card that does not read at all is `err the card does not
  check`, as before). The holder's side is 15a's: the stream opens only if the holder's
  node holds that door when the `F_OPEN` is read.
- **The status.** The `DIAL` line gains ` store_card=0|1` (the newest published card of this node names the door)
  and ` store_nofit=N` at its end, after `store_lapsed=`.
- **Invariants.** **SP-I5** field 21 is on a card this node publishes only while it holds a store door and is
  open to strangers, and it names that door. **SP-I6** field 21 is never copied from a hand-over card and never
  displaces another field of the card. **SP-I7** a field 21 that is not two bytes naming a port above 0 is no
  store door at any reader, and no reader refuses the card for it.
- **Failure cases.** The card names a door that lapsed or changed since (the program starts again and draws
  another port; a card lives up to an hour, re-issued within 10 s of the change at a holder that hears it): the
  dial finds the port refused at `F_OPEN` (`REFUSED ... a stream to port`), and the fetching program takes its
  next holder (the program's part 3). A holder behind a node before v9.8y: no field, `err the card names no
  store door`. A holder that is not open: no field. A hostile holder names any port of its own device: the
  dialer reaches only what that holder's node admits (its own open ports and its own store door), as with field
  18. A dialer before v9.8y: `store` is not a port, `err a port 1-65535, or -`.
- **Named, not built.** Part 3 of program-spec 147.5 (a `peer` source made from the dial's mapped address): the
  program's. A computer that holds files and no block publishes no card and is found by nobody (15a's second
  way, a record of holders by hash, stays unbuilt). The card says WHERE; which units the store holds beyond the
  holder's block is field 6's and field 20's word only. Each start of the program is one re-issue of the card.
- **Tests (written, not run but the selftest's).** The selftest's NEW line M974: the published card with a door
  held by an open member carries field 21 with that port and the same card without it is 5 bytes shorter; a
  private member's and a member's without a door carry none; a hand-over card's own type 21 is dropped; a card
  at its 1,100 bytes keeps every other field and goes without field 21, counted; the state's text moves when the door moves; the
  reader's forms (two bytes, three, port 0, none). mt-card r974's selftest holds the reader's forms too.
  tools\mt-link\test\test_openports.py **OP11** (on the control port and with the card tool: `dial CARD store`
  on a card with no field 21, on one with a field of three bytes and on one naming port 0 answers `err the card
  names no store door`; the `DIAL` line ends with `store_card=0 store_nofit=0`). The card tool is mt-card r974
  (`make ... store=PORT`, `show` names the field); an older tool makes the field with `x=21:HEX`. OWED and not written: a published card read back with
  the field while the program's line is held (it needs a hand-over member, as test_dirlocal's), and the dial
  through to a listener on the door (15a's owed case).
- **(round 980) The door's bytes counted, with `--pay-kinds` alone.** On a session by card the bytes of the streams
  to the store door are summed on both sides (the holder: what it sent; the dialer of `dial CARD store`: what came),
  for the counts of seeding of directory-spec 3b.13c. Without the option no sum is kept and a stream is what 15a and
  this section say.
- **(round 982) A card file's path that holds a space** is named by a quoted word on the `dial` line: 15c. The
  holders of a model's parts by the node's own line, `dir holders MODELHEX`: directory-spec 10.17.

### 15c. A card file's path that holds a space: a quoted word on the `dial` line (round 982) (mt-node v9.8zc; round 982, 9 Dec 2026; program-spec 161.3 and 161.7's "a path with a space"; specified before its code; BUILT, NOT RUN)
- **What was missing (read in v9.8zb).** The control line is cut into words at spaces, with no quote and no
  escape, and no line that names a file has another form. A card file in a folder whose path holds a space could
  not be named to `dial`: on a computer whose data folder is under such a path the program asked no holder.
- **The form (round 982).** On a line whose first word is `dial`, and on no other line, a word whose FIRST
  character is `"` is a quoted word. It runs to the next `"` that no backslash stands before. Inside it a space
  and a tab are part of the word, `\"` is one `"`, `\\` is one `\`, and a backslash before any other character
  is refused: a Windows path is written with each of its backslashes doubled. After the closing `"` the next
  character is a space or the line's end. The word's value is what stands between the quotes with the two
  escapes resolved; from there the line is read as before, so every place of the line takes a quoted word
  (`dial "CARDFILE" store as "CARDFILE"`), and a quoted `store`, `-`, `hint` or `as` is that word.
- **The unquoted form is unchanged.** A `dial` line that holds no `"` is cut exactly as before, by the same
  code. A `"` that is not a word's first character is an ordinary character, as before. What changes for a line
  an older program could send: a word that BEGINS with `"` was a file's name with that character in it (no
  Windows file has one; on the other systems a card file of that name read); it is now a quoted word. No line of
  the node's own, of the program or of a test names such a file.
- **The refusals** (each said before anything else of the line is read; no dial is counted, nothing is opened):
  | The line | The answer |
  |---|---|
  | a quoted word with no closing quote | `err dial: a quoted word with no closing quote` |
  | a backslash inside quotes before a character that is neither `"` nor `\`, or as the line's last character (`"a\"` at a line's end is the first refusal: its quote is not closed) | `err dial: in a quoted word a backslash stands before a quote or a backslash alone` |
  | a character other than a space right after the closing quote | `err dial: a space after a quoted word's closing quote` |
  | `""` | `err dial: an empty quoted word` |
  Every other answer is `dial`'s own (19 of link-path-spec, 15b): a quoted path that does not read is `err
  cannot read the card`.
- **Bounds.** The line's own (4,096 bytes with a token: section 11). A quoted word holds no line end (the line
  ends there, so the quote is not closed: the first refusal).
- **Invariants.** **CTL-I5** a control line with no `"` in it is cut into the same words by v9.8zc as by
  v9.8zb, and so is every line whose first word is not `dial`. **CTL-I6** a quoted word names what stands
  between its quotes and nothing else: no byte of it is read as a word's end, an option or a second word.
- **An older node.** It reads `"C:\a` as a word: `err a port 1-65535, or -` (the next word is no port), or `err
  cannot read the card` when the path holds no space. The program reads either as "this node has no quoted
  form" and leaves the holder, as 161.3 does today.
- **Not built.** Quoted words on the other lines that name a file (`dir invite FILE`, `dir owner succeed FILE`,
  the tests' `dir feed FILE`, `dial ... as FILE` is covered): their callers pass files of the node's own folders
  today; each gets the same form by the same function when a caller needs it. A name for a card of the node's
  own view that is no path (161.7's other way) is not built: the quoted path serves the same need with no new
  kind of name.
- **Tests (written, not run but the selftest's).** The selftest's NEW line M982 (its cutting part): a line with
  no quote cut as the old code cuts it (compared word by word on twelve lines, a tab and a `"` inside a word
  among them); a quoted word with spaces, with `\"` and `\\`, two quoted words on a line, a quoted `store`; each
  of the four refusals. tools\mt-link\test\test_openports.py **OP12**: on OP10's third process, a card with no
  field 21 in a folder named with a space: the unquoted line answers `err a port 1-65535, or -` (the old form's
  old answer), the quoted line `err the card names no store door` (the card was read), the same card through a
  path without a space quoted and unquoted the same answer, and the four refusals. OWED and not written: a dial
  that goes through to a holder from a quoted path (it needs OP11's owed pair).

### 15d. The lines of round 983: a look for a model's holders, the counting's two lines (round 983) (mt-node v9.8zd; round 983, 9 Dec 2026; directory-spec 10.17.5 and 3b.13e; BUILT, NOT RUN but the self checks)
*The link's part is small: one option, three forms of control lines, all the program's token. Their rules are the
directory's; they are listed here because 15b and 15c are where a program reads how a holder is dialed.*

- **`--dir-look`** (no argument; with `--dir D`; OFF by default). It allows `dir holders MODELHEX FIRST LAST`
  (directory-spec 10.17.5): the holders of a block of a model that nothing on this computer wants, found by a look
  that ends by itself after 600 s. Without the option that form answers `bad: the look is not on (--dir-look)`; a
  node before v9.8zd answers it `bad: dir holders MODELHEX`. A row's `card=holders/NAME.card` is a path under `D`
  with a forward slash on every system; the program dials `dial "D/holders/NAME.card" store` (15b; quoted by 15c
  when `D` holds a space). A look never puts a card in `--dir-cards` and never dials: the session exists only when
  the program dials a row.
- **`dir pay kinds relay`** and **`dir pay kinds directory`** (with `--pay-kinds`; directory-spec 3b.13e): the sums
  of relayed bytes by relay and direction, and of directory answers by neighbour. Counting only: no count of these
  kinds is signed or sent. `dir pay kinds` (three words) is round 980's line, unchanged (CTL-I7).
- **Invariant. CTL-I7** every control line of v9.8zc that is not `dir holders` with five words answers in v9.8zd as
  it did, with or without the two options; the two new four-word `dir pay kinds` forms answered the pay usage line
  before.

## 16. Small mends of the status, the control port and a stream's count (mt-node v9.6r; open items G.28 (a), B.52 (c), (f), G.27 (bu); round 430, 27 Nov 2026; specified before its code)
- **(a) The status's version.** Read in v9.6q: the status's block of the node's own figures says `VERSION v6.4` whatever the
  binary (v6's label, never changed since; the START line, EV1's `start` and the selftest say the right one). Now that line is
  `VERSION <the binary's version>` (`VERSION mt-node v9.6r`), the one string START, `start` and the selftest print. Nothing read
  the old label (searched 27 Nov: the link's and the directory's tests, the block suite, mt-block, the engine).
- **(c) With a token, the program's commands alone (TEST-I2).** Read in v9.6q: `testdrop` and `rebind` need MTL_TEST (14,
  TEST-I1); every other command is answered with a token or without. The lab's commands (`shape`, `shape-peer`, `set`, `timer`,
  `peer`, `seek`, `drop`, `repunch`, `hint`, `relay`, `log`, `peerlog`, and beside them `srelays` and `gb`) are the lab's and the
  tests' tools: the engine sends none of them (program-spec 6.1: `dial`, `dir ...`, `quit`; its code: `meter`, `open-ports`,
  `quit`; release-profile-spec D12), and mt-block's member and head send `meter`, `dir region next|status` and `dir load-ask`
  (read 27 Nov).
  - **The rule:** on a control connection of a node started with `--ctl-token` (the program's mode, 11), without MTL_TEST, a line
    whose first word is not one of **the program's commands** is answered `?` and does nothing, as an unknown command. The
    program's: `status`, `quit`, `meter`, `open-ports`, `dir` (every sub-command: the directory's own; its tests' `dir feed` and
    `dir unfeed` still need MTL_TEST), `dial`, `undial`, `dials`, `expect`, and, since section 17 (HS-O3; both words taken from mt-node v9.7k, round 540; `beacon` built there,
    `unsend` in v9.7l, round 541; v9.7k answers it `?` as any command it does not know),
    `beacon` and `unsend` (never `drop`, the lab's, which closes a whole partner session), and since mt-node v9.8a (link-pake-spec 12.2)
    `pake`. With MTL_TEST, or without a token (the lab's nodes
    and the tests: 11's "commands as today"), every command as before. `testdrop` and `rebind` need MTL_TEST in every case
    (TEST-I1, unchanged).
  - **Why the token, and not MTL_TEST alone:** a node with no token answers any local program (11): its `quit` and `dial` are
    open to that program anyway, so gating its lab commands would guard nothing, while every lab script and some twenty tests
    send them from nodes that take no MTL_TEST (test_split, test_meter, test_mesh, test_pair, test_private, test_lz, test_zs,
    test_v7, test_memberstun, harness2, harness3, harness_pace, netsim, repeat_part6, test_owner among them: read 27 Nov). With a
    token only the engine can send a line (CTL-I1), and the release always gives one (the profile's `--ctl-token`): there the
    list makes the program's set the only one a release answers, and a command added later is refused there until it is named
    here (closed by default). The tests that start nodes with a token (test_ctlauth, test_openports, test_public's K cases, the
    engine's suites) send only the program's commands (read 27 Nov).
  - **Inside the node:** its start's `--seek` and the compat `--peer` run `seek` and `peer` lines in the node itself, not from
    the control port: not judged by the rule.
  - **Counted:** the CTL line's NEW `not_program=N` (the lines this rule answered `?`).
  - **MTL_DROP_FROM_PORTS**, the environment's form of `testdrop` (14), is read only with MTL_TEST: without it, said once at the
    start (`TESTDROP: MTL_DROP_FROM_PORTS without MTL_TEST: ignored (link-spec 16)`) and nothing dropped; with it, said once
    (`TESTDROP <ports> (MTL_DROP_FROM_PORTS)`). Its users, test_relay.py and test_friends.py's FD8, set MTL_TEST already.
- **(f) Exit 4's state line.** Read in v9.6q: exit 4 says which port it was (the first UDP socket's or the control port) only in
  its error line's first words (13), a sentence for people the engine must not parse (12). Now, before exit 4, the node writes
  EV1 `{"ev":"stop","why":"port_held","which":"udp"}` (the first UDP socket's port, `--udp`) or `...,"which":"control"}` (the
  control port, `--ctl`), its last event; `start` came first (EV1's `start` is written at START, before either bind). It holds no
  port number and no address (EV-I2): the engine knows which ports it named. Exits 1 and 2 are unchanged (no state line); the
  error line stays as 13 writes it (a reader of it still matches).
- **(bu) A stream's peak (9).** Read in v9.6q: the status's `held_max` is the largest queue at the moment of the look, not a
  peak, and a stream closed within one look (0.03 s) is never seen by it; K4b's test reads it every 0.1 s and the closing line's
  N - G. Now each stream keeps **P, the most it held for its local program at once** (the largest `outq` after any append), its
  closing line says `N bytes in, M out, G given to the local program, P held at most` (the first three as before: every reader
  of them still matches), and the session's status adds `held_peak=` (the largest P of its streams, those closed too, since the
  session began). What the system's socket buffers take is outside P, as outside N - G (9, named).
- **Failure cases:**

  | case | what is seen | what the node does |
  |---|---|---|
  | a lab command on a token's connection, without MTL_TEST | its first word is not the program's | `?`, nothing done, `not_program=` + 1 |
  | the same with MTL_TEST | | as before |
  | a lab command on a node with no token | | as before (the lab's) |
  | `testdrop` or `rebind` without MTL_TEST | | `?` (TEST-I1) |
  | a `dir` line on a token's connection | `dir` is the program's | dir_control's own rules (`feed`, `unfeed`: MTL_TEST) |
  | an empty line or blanks only | no first word | `?` as before |
  | MTL_DROP_FROM_PORTS without MTL_TEST | the start | said once; nothing dropped |
  | the UDP port named held by another program | its bind | 13's line, EV1 `stop` `port_held` `udp`, exit 4 |
  | the control port named held | its bind or listen | 13's line, EV1 `stop` `port_held` `control`, exit 4 |
  | a kept port taken (link-path-spec 23) | its bind | a fresh port, as before: no exit, no `stop` |
  | a stream closed within one look | its peak | its closing line says P; `held_peak` keeps it |
  | a stream closed past its bound (K4b) | its bytes let go | P is what it held before the refused block (the refused bytes are never held) |

- **Invariants:** **TEST-I2:** a node started with a token and without MTL_TEST does nothing for a control line whose first word
  is not the program's. **EV-I4** restated (12): `start` first; `stop` last, at a clean stop and before exit 4. **K4b-P:** a
  stream's P never passes K4b's held bound (the window + 64 KiB), and `held_peak` is the largest P of the session's streams.
- **Tests:** the selftest's NEW line `small mends SM` (the version line; the rule's table: with no token every command, with a
  token and no MTL_TEST the program's nine and none of the fourteen others, with MTL_TEST every one, an empty line none; a
  stream's P through appends and gives, the closing line's P, `held_peak` over a closed stream; directory-spec 10.10's FS-I1
  signature); test_startrules.py's NEW SR10 (the UDP port held: the last EV1 line `stop` `port_held` `udp`, after `start`), SR11
  (the control port held by a listener: `control`), TC3 (a token, no MTL_TEST: `log 5`, `timer 2`, `shape 0 0`, `peerlog x`,
  `relay 127.0.0.1:9`, `srelays` answered `?`, `not_program=6`, and `status`, `meter`, `dials`, `dir status` (a `--dir` node)
  answered), TC4 (a token and MTL_TEST: `log 5` and `timer 2` answered), TC5 (no token, no MTL_TEST: `log 5` and `timer 2`
  answered, as v9.6q), TC6 (MTL_DROP_FROM_PORTS without MTL_TEST: the ignored line, no TESTDROP line; with MTL_TEST: the
  TESTDROP line), VR1 (`status`'s VERSION line is the START line's version); test_v65.py part 8 reads P from B's closing line
  (P within the window + 64 KiB + one frame, and P at least the status's `held_max` seen). On v9.6q (`--old`), the measure of
  what was wrong: SR10, SR11, TC3, TC6 and VR1 fail, TC4 and TC5 pass.
- **As built and run (round 430, 27 Nov 2026; mt-node v9.6r, tools\mt-link\out\mt-node-v96r.exe (-Repro), sha256
  cd59d29fd7d502d6e9a58d1253c8b085a99a30028733a90010f8461ace016f3e; tools\mt-link\patches\r430-node.py on v9.6q, r430-tests.py,
  NEW tools\mt-link\test\test_filesig.py):** `status_version_line`; `ctl_program_cmd`, `ctl_allowed` (pure), `ctl_first_word`,
  `ctl_not_program` and the rule in `ctl_serve` alone (the start's `--seek` and `--peer` lines call `control` directly); the
  MTL_DROP_FROM_PORTS gate at the start; `ev_emit` of `stop` `port_held` at the two exit-4 sites; `Stream::held_peak`,
  `Session::held_peak_max` and `note_held` after every append of `recv_data` (plain frames, zstd and stored blocks, LZ4 blocks),
  `stream_line`'s P, `v65_status`'s `held_peak=`; `dir_bytes_sig` and `dir_file_sig` by the bytes (directory-spec 10.10's FS-I1);
  the selftest's line `small mends SM`. Its selftest 102 lines, none WRONG. The runs (results\r430-r449\r430, one hold of the
  lab's CPU lock, 19:26:46-19:28:55): test_startrules SR1, SR2, SR7, SR10, SR11, TC1-TC6, VR1 12 of 12 (v9.6q, the measure: 2 of
  7, TC4 and TC5 only); test_filesig 2 of 2 (share_mb 0.58 s, load_on_ask 1.0 s after a write of the same size and time; v9.6q 0
  of 2: both kept); k4recv's part 8 with P: 1,114,112 held at most (the test's window + 64 KiB exactly), the status's held_max
  having seen 4,096 (the close 0.4 s after the start, between two looks); test_ctlauth 10 of 10, test_openports 11 of 11,
  test_relay all pass. Owed: the whole list at the end (decision 216); the release profile's rows (tools\mt-link\patches\
  r430-profile.py, written for the manager, not applied).

## 17. The drop of a decoy's unsent bytes (`unsend`), and the beacon keeper (HS-O3; designed in rounds 591-596, docs\plans\hs-o3-design.md 2.4, 2.5, 2.6 and 3.7, eighth version; decisions 250-252, 254, 256 and 258; for the mt-node lane: 17.3 built in round 538, mt-node v9.7i; 17.2 in round 540, v9.7k; 17.1 in round 541, v9.7l; their "As built" below)
*Why:* a head reaches its members through its node's loopback maps (link-path-spec 19), so a hidden exam's decoy shares the
node's uplink with the person's own conversation. Decision 254 (28 Nov) keeps every stream under this link's own control, the
person's and a decoy's alike, with no class: a class held by a delay target could hold the person's own stream at two packets a
round trip on ordinary lines (HS-O3's fifth review), and a decoy held apart from real streams would be told apart from them. The
person's speed is kept by when a decoy sends: only in his pauses, nothing written from his op to his answer's end (the head's
own rule), and at his op this node's discarding of the decoy streams' bytes it has not yet sent (17.1). And every device must
hold drand quicknet's rounds without any fetch that follows its owner's use (decision 247 (h)), at a cost its line bears (251's
8): 17.2. (Rounds 591-593's held class, `class <port> ...` with its window by RFC 6817 and its departures, is withdrawn by
decision 254; it was never built.)

### 17.1 `unsend`: a stream's unsent bytes discarded
- **The command** (the control port of section 11, with its token; a program word by 16 (c)): `unsend <spec> [<spec> ...]`, at
  most 16 specs, each `<map ip>:<map port>/<source port>/<written>`: the local address of a map of this node (a dial's map,
  link-path-spec 19's `ok <127.0.1.x:port>`), the source port of the local connection accepted on it (the node keeps each
  accepted connection's peer port), and the bytes the local program wrote to that connection in all, its writes stopped before
  the command and none in progress: **the count must be final** (HS-O3's head writes such streams in non-blocking pieces, so it
  is). A count that is not (a write still in progress) is the local program's fault and breaks only its own stream: the bytes the
  connection gives after the command are taken as the bytes from S. `unsend ?` answers `unsend 1`, the command's version. The word is `unsend` because `drop <partner>` is the lab's
  command that closes a whole partner session (16 (c)), never a program word.
- **For each spec, in order:** (1) the stream stops taking bytes from its local connection until its answer; (2) its frames not
  yet sent (in the session's send queue, never given a sequence number) are discarded, keeping whole any compressed block whose
  first frame was sent (a block's frames are pushed together, in one send_data call, so they are contiguous in the queue), so the
  partner's decoder stays whole; no other stream's frame is touched; (3) the node reads and discards from the local connection
  until it has read `written` bytes from it in all; (4) the stream's raw count (K4's, sent_raw) is set back to the bytes kept, S,
  and the session's byte counts lowered by the discarded bytes; (5) the answer line `dropped <map ip>:<map port>/<source port> <S>
  <n>`: the partner receives exactly the stream's raw bytes [0, S), then, from S, what the connection gives after the command; n
  the bytes discarded (0 when everything was already sent). The stream then takes its connection's bytes again. Bytes already
  sent (in flight, acknowledged or not, or lost and to be sent again) are the link's (K5): never touched.
- **Other answers, one line a spec:** `bad no such stream` (no stream accepted on that map from that port); `bad ring` (the
  stream's session packs with the LZ4 ring, a partner without zstd's standalone blocks, v4.7 or older: a discarded block would
  break the partner's ring; nothing done; NOT VERIFIED that any node of the network still is one); `bad short <read>` (the
  connection gave fewer than `written` bytes within 2 s: the stream closed, F_CLOSE, its why "unsend: the local side gave fewer
  bytes than written"); `bad syntax` (a spec malformed, more than 16, or a `written` below what the stream has read already). One
  spec's failure leaves the others' answers as they are.
- **Never waited on (CTL-I2):** its steps run in the loop's own passes; the answer is written when every spec is settled, within
  2 s.
- **What it never does:** it adds no frame, field or flag to the wire and changes no other stream's bytes; a stream never named is
  sent exactly as before (today's bytes and timing). A program that names a stream it does not own only breaks its own bytes:
  the control port answers the device's own programs only (CTL-I1, CTL-I3).
- **Status:** a line `UNSEND asked=N specs=N dropped_bytes=B kept_blocks=N none=N ring=N short=N bad=N`.
- **Failure cases:**

  | Case | Answer | After |
  |---|---|---|
  | no stream on that map from that port (closed, or the session reset meanwhile) | `bad no such stream` | nothing |
  | the session packs with the LZ4 ring | `bad ring` | nothing dropped; the stream goes on |
  | the connection gives fewer than `written` bytes within 2 s | `bad short <read>` | the stream closed |
  | a malformed spec, 17 specs, `written` below what was read | `bad syntax` | nothing |
  | every byte already sent | `dropped ... <S> 0`, S = written | nothing changes |
  | a block half sent at the command | kept to its last frame | S at that block's end |
  | the partner's window closed (K4) | its waiting frames discarded | sent_raw at S, the window exact |
  | lost packets awaiting their resend | untouched (they are on the wire) | resent by the link (K5) |
  | the node itself stalled (K9) | the answer late | the local program's rule (HS-O3's head closes the named streams after 3 s) |
  | `written` not final (a write still in progress at the command) | `dropped ... <S> <n>` by the count given | the rest of that write follows S: the partner's tag check (the local program's own) ends that session; only that stream is touched |

- **Invariants. DR-I1:** an `unsend` discards only frames of the named stream never given a sequence number, whole compressed
  blocks only. **DR-I2:** after `dropped S` the partner receives exactly the stream's bytes [0, S) and then the bytes the local
  connection gives after the command, once and in order (K5), given a final `written`. **DR-I3:** the stream's raw count is S after it, so K4's window
  holds (the partner's K4b never closes the stream for it). **DR-I4:** no byte, field, frame or flag on the wire tells a stream
  that had an `unsend` from another; a stream never named is sent as before. **DR-I5:** the node never waits on it (CTL-I2): its
  answer within 2 s. **DR-I6:** `unsend` is a program word by 16 (c)'s list; `drop` stays the lab's.
- **Tests** (tools\mt-link\test\test_unsend.py, NEW; natbox's 2 Mbit/s uplink with a router's 200 ms queue; ten runs where
  timing decides): DR1 a stream with 4 MB queued, `unsend` mid-transfer: S at a block's end, the partner's bytes exactly [0, S)
  then the bytes written again from S (the whole stream's hash), the shaper's capture after the answer holding only frames sent
  before the command and their resends; DR2 the same with zstd's split blocks, with stored blocks and without compression; DR3 a
  `written` above what the connection gives within 2 s: `bad short`, the stream closed; DR4 a session forced to the LZ4 ring
  (MTL_TEST's NEW `lz4-ring`, a test command, 14): `bad ring`, nothing dropped; DR5 an unknown stream: `bad no such stream`; 17
  specs and a malformed one: `bad syntax`; DR6 `unsend ?`: `unsend 1`; on a token's connection without MTL_TEST `unsend` and
  `beacon` answered, `drop` answered `?` (16 (c)); DR7 a capture of a stream with `unsend`s against one without: nothing differs
  but timing (DR-I4); DR8 two streams of one session, one named: the other's bytes and timing unchanged; DR9 an `unsend` while
  the partner's window is closed and while lost packets wait for their resend: the window exact after, the lost ones resent; DR10
  ten runs of DR1 with MTL_TEST's NEW `unsend-stall <ms>` (the answer held, a test command, 14) at 0 and 5,000: every hash right,
  the held answer after 5 s; DR11 a local program writing a stream in non-blocking pieces of 64 KB while the shaper keeps the
  node's queue full, `unsend` given with the bytes its sends accepted while a piece is half accepted: S and the partner's bytes
  exact (the whole stream's hash), ten runs; and once with a stale count (a blocking 1 MB write still in progress): the failure
  row's outcome, that stream alone.
- **As built (round 541, mt-node v9.7l; what 17.1 left to the lane, decided under decision 246):**
  (1) **The spec's stream:** at each accept on a map the node keeps the connection's local address (its map's, by getsockname)
  and the peer's port; a spec names the open stream whose three match, wherever its session is.
  (2) **The blocks in the queue:** every send_data call pushes one record (its frames, raw bytes and wire bytes; in a session
  without compression each frame is a record of its own, any frame a whole unit) beside its frames, and the pump counts the
  front record of a frame's stream down as the frame leaves the queue (one lookup a data packet; no byte on the wire changes),
  so a stream's records are exactly its blocks still queued, the first one partly sent when its count is below its frames. The
  drop keeps that block's queued frames, removes the stream's other DATA frames from the queue (no other frame, of this stream
  or any other, moves) and their records, and lowers sent_raw, the stream's sent count and the session's raw and wire counts by
  them (`frames=` counts the frames, `mismatch=` any queue that did not hold what the records said: none expected).
  (3) **Its read to `written`:** NEW per stream, the bytes read from its connection in all; after the drop the stream reads
  and discards until that count is `written`, then reads for the stream again at once (its answer line is fixed then; the answer
  is written when every spec of the command is settled, by the control port's own 3-s writer).
  (4) **`bad short <read>`:** <read> is that count when 2 s have passed since the command, or at once when the connection
  ended before `written`; the stream then ends (F_CLOSE, its why "unsend: the local side gave fewer bytes than written"), and
  nothing more is read from it.
  (5) **`bad syntax`** also for a stream named twice in one command, or named while an `unsend` of it is not settled; a command
  with no spec answers one `bad syntax`; more than 16 specs: every one `bad syntax`.
  (6) **Test command** (MTL_TEST only, 14): `unsend-stall <ms>` holds every later answer until <ms> after its command (0: off).
  **`lz4-ring` is not built:** a session made with the lab's seek flag `lz4` alone (lz4 without zstd) packs every block with the
  LZ4 ring already; DR4 uses one (named: one test command fewer, the same session).
  (7) **The status line** `UNSEND asked= specs= dropped_bytes= kept_blocks= none= ring= short= bad= frames= mismatch=`, always
  present (dropped_bytes counted when a spec is answered `dropped`).
  (8) **The tests as built** (tools\mt-link\test\test_unsend.py): two nodes on loopback, the sender's own emulated line
  (`shape 2 0`: 2 Mbit/s out, its queue 200 ms, the router's of 17.1), the receiver's local sink in the test; a stream tagged
  by its first 16 bytes. DR1 4 MB written, `unsend` 0.5 s on, then 64 KB of new bytes: the sink's bytes exactly [0, S) and the
  new ones (their SHA-256), ten runs; DR2 the same on zstd's split blocks (floats), stored blocks (random bytes) and plain ones
  (text), and on a session without compression; DR3 `written` 1,000 above what was written: `bad short`, the stream ended; DR4
  a session made with `lz4` alone: `bad ring`, nothing dropped, the stream whole; DR5 an unknown stream, 17 specs, a malformed
  one, an empty command; DR6 `unsend ?`, and on a token's connection without MTL_TEST `unsend ?` and `beacon newest`
  answered, `drop` `?`; DR7 (named, no packet capture in this frame) the receiver's bytes and its stream's closing line the
  same with an `unsend` as without one, for the same bytes kept; DR8 two streams of one session, one named: the other's bytes
  whole and its progress never paused 1 s; DR9 the sink not reading (the window closed, K4) and the line dropping (retx above
  0) at the command: the bytes exact once the sink reads again, no K4b close; DR10 DR1 ten times with `unsend-stall 0` and
  `unsend-stall 5000`: every hash right, the held answer 5-6 s after its command; DR11 64-KB pieces written non-blocking, the
  command given with the bytes the sends accepted while a piece is half accepted, ten runs, exact; then once a blocking 1 MB
  write still in progress at the command (a stale count): the sink's bytes [0, S) then the connection's bytes from the count
  on, and the session's other stream untouched.

### 17.2 The beacon keeper
- **`--beacon FILE`** (the release's beacon.json, v 2: the chain's hash, key, period, genesis, scheme, DST, relays, `k` (HS-O3's
  K, 30 rounds), `grid`, `v_wide`, `stall_s`, `window_s`): read at the start; a file that does not check (its scheme, its key not
  canonical, not in G2 or infinity, a period of 0, a grid of 0 or above 100, a `k` of 0 or above 1,000): no keeper, said in the
  start line; without the flag, no keeper (the lab's nodes, as before).
- **What it keeps:** the newest verified round, and every verified grid round (a round whose number is a multiple of `grid`, 10)
  n with newest - window_s / period < n <= newest: 240 grid rounds in 7,200 s, 241 rounds of 56 bytes, about 13.5 KB in RAM; the
  monotonic time of its last newly verified round (GetTickCount64, CLOCK_BOOTTIME, mach_continuous_time). **The window is counted
  from the newest verified round, never from the wall clock:** a round is kept when it verifies and is the newest or a grid round
  of the window; one below the window's floor is dropped; no round is dropped as "from the future" (drand signs a round only when
  it makes it). **Stale:** no new verified round for `stall_s` (600 s) of the monotonic clock.
- **Its mode** (NEW frame `F_BCN_MODE` on stream 0: mode u8; its number the lane takes from section 4's next free ones), sent at
  each session's start and when it changes: 1 keeps and serves (the default); 2 keeps and serves none (a metered line: the offer's
  `metered` true or `month_mb` above 0, member-offer-spec 16, read through `--offer`; **also at the month's ceiling**, the node's
  `meter` saying used >= month_mb: its polls and the pushes it takes, about 1-2 MB a day, are counted as the owner's own bytes,
  which the ceiling never refuses, LINE-I4, so it is never stale for the ceiling: decision 252); 0 none (no beacon file).
- **The relay, unconditionally:** every 15 s plus a uniform 0-5 s (mode 2: every 60 s plus a uniform 0-20 s), whatever its partners
  gave and whatever the device does, one relay of the file in turn: `GET /{hash}/public/latest`, and in the same moment at most 8
  `GET /{hash}/public/{n}` for grid rounds still missing in the window, newest first. Plain HTTP to the http:// relays (a round is
  checked by its signature, not by its transport); an https:// relay only by a node built with TLS (named). Never a request
  because a local program asked. A poll that fails or brings a stale round is followed by the next relay at the next poll only
  (so a node's newest can be two poll periods old: HS-O3 2.7 names it).
- **Partners, bounded:** NEW frames on stream 0 (numbers from section 4's next free ones): `F_BCN_ROUNDS` (count u16 | count x (n
  u64 | σ 48)): a push or a pull's answer, only rounds the sender holds verified; `F_BCN_PULL` (from u64 | count u16, at most 64):
  the grid rounds from `from` down. A node of mode 1, at each of its own polls, pushes the grid rounds it verified since its last
  push to each, at most 8 a frame, to at most 3 partners of mode 1 or 2, chosen at random each hour; a gap in its window is pulled
  from one partner of mode 1, at most one pull a minute; a pull is answered with at most 64 rounds, only by a node of mode 1. A
  node of mode 2 pushes nothing and answers no pull.
- **Checks, cheapest first:** a round whose 48 bytes equal the kept round of that number is dropped with no other check (a
  duplicate costs no pairing); any other is checked by HS-O3's SX-I9 (48 bytes; blst_p1_uncompress SUCCESS; not infinity; in G1;
  re-compressed equal; blst_core_verify_pk_in_g2 with the file's key, the DST and SHA-256 of n as 8 bytes big-endian) before it is
  kept or passed on; a round that verifies but is neither the newest nor a grid round of the window is not kept. A partner that
  sends 3 rounds that fail is cut from the beacon exchange for 24 hours (counted; its key in the log, never its address).
- **To the device, on loopback (section 11, its token; a program word by 16 (c)):** `beacon newest` answers `beacon <n> <96 hex>
  <age_ms>` (age by the monotonic clock) or `beacon none`; `beacon round <n>` answers `beacon <n> <96 hex>` (the newest or a kept
  grid round) or `beacon none <n>`.
- **Status:** a line `BEACON mode=0|1|2 ceiling=0|1 newest=N age_ms=N stale=0|1 rounds=N relay_ok=N relay_fail=N pushes=N pulls=N
  dup=N bad=N cut=N checks=N bytes_up=N bytes_down=N`.
- **Its cost (a 30-day month; the design's 2.5 table):** mode 1 with partners, about 91 MB up and 158 MB down (pushes 259,200
  grid rounds, each to 3 partners at the next poll, in at most as many frames: a frame carries every grid round newly kept
  since the last push, so one a pull or an ask brought late rides with the newest (1.18 grid rounds a frame in round 540's and
  round 650's BK9; round 700 restated this line, which said 259,200 frames); a frame of one round about 129 bytes on the wire,
  56 more for each further round; their ACKs, and as many received; 148,000 relay polls of about 250 bytes up and 700 down:
  the relay's header bytes NOT VERIFIED); a node with no partner up to 22 MB up and 60 MB down more (its grid rounds from the
  relay); mode 2 (metered, and at the ceiling) about 30 MB up and 60 MB down; mode 0 nothing; about 234,000 pairing checks (1-2 ms
  each).
- **Invariants. BK-I1:** the relay's requests follow the schedule alone (no request because of a partner, a local program or the
  device's use). **BK-I2:** a round is kept or passed on only after its checks; a duplicate is never checked. **BK-I3:** at most 3
  pushes a grid round, only by mode 1 and only at its polls; one pull a minute; 64 rounds a pull answer, only by mode 1. **BK-I4:**
  a partner with 3 failed rounds is cut for 24 hours. **BK-I5:** staleness by the monotonic clock and the window by the newest
  verified round: a wall-clock step changes neither. **BK-I6:** mode 2 sends no push and answers no pull; the ceiling changes no
  mode but 1 to 2, and never stops the polls.
- **Tests** (tools\mt-link\test\test_beacon.py, NEW, with a test chain whose rounds a test key signs; ten runs where timing
  decides): BK1 24 hours of emulated time with no local program, then with a head asking `beacon round` every 30 s: the relay's
  request intervals the same (KS under 0.1), all within 15-20 s; BK2 a partner pushing the same round 100 times: one check (the
  check counter); BK3 a partner pushing 3 forged rounds: cut, the 4th never read, the forged ones never passed on; BK4 50 partners:
  pushes at most 3 a grid round, at the polls; BK5 the node restarted: the window refilled by a pull and the relay's asks; BK6 the
  wall clock stepped by +3 h and -1 h: `stale` and what is kept unchanged; BK7 the relay answering late, a stale round, garbage
  and nothing: the next relay at the next poll, the schedule unchanged; BK8 the offer metered, then the meter at its ceiling: mode
  2 (no push, no pull answered, the polls every 60-80 s) in both, never stale; BK9 a day's polls, rounds pushed, frames and bytes by
  kind counted against the cost above (polls and rounds pushed within 5%, push frames at most the rounds pushed, bytes
  reported; round 700); BK10 a beacon file with `k` 0 and one with 1,001: no keeper, said.
- **As built (round 540, mt-node v9.7k; what 17.2 left to the lane, decided under decision 246):**
  (1) **Frames:** `F_BCN_MODE` = 21: `mode u8 | chain 8 bytes` (the first 8 bytes of the chain's hash: NEW beside 17.2's mode,
  so that a partner kept on another chain, a release's successor or a lab's test chain, is told apart: its frames are dropped
  unchecked, counted `other`, and nothing is pushed to it or pulled from it); `F_BCN_ROUNDS` = 22: `count u16 | count x (n u64 |
  σ S)`; `F_BCN_PULL` = 23: `from u64 | count u16`; little endian (section 4); S the signature's length, 48 bytes for both schemes
  (bls-unchained-g1-rfc9380's and the test scheme below: block-layer-spec 8n.1, TC-I3; round 540's 64 for its test scheme was
  withdrawn in v9.7n, round 701); at most 8 rounds a frame (a pull's answer in frames of 8); a ROUNDS
  frame whose length is not its count's, or a PULL that is not 10 bytes, is one failed round of its sender. Mode 0 is never sent:
  a partner that sent no mode is mode 0 (a node with no beacon file and an older node alike, both ignoring stream-0 frames they
  do not know), so a lab node with no `--beacon` puts no new byte on the wire.
  (2) **The scheme:** this build has no BLS (decision 244's download is HS3.7's): a file naming `bls-unchained-g1-rfc9380`
  (quicknet) gives no keeper, said in the start line. **The named test shortcut,** only with MTL_TEST: the scheme
  `dnile-test-blake2b-48` of block-layer-spec 8n.1, exactly as mt-block's (v9.7n, round 701; decision 261: one test chain for
  HS-O3 in both programs; round 540's `test-ed25519-sha256`, a 64-byte Ed25519 signature, withdrawn and refused as an unknown
  scheme): its `key` 192 lower-case hex, the 32-byte test key K's 64 hex then 128 `0` (a field whose last 64 bytes are not zero,
  whose K is 32 zero bytes, or of another length gives no keeper, said in the start line); M_n = `DNILE-TESTBCN1` followed by
  SHA-256 of n as 8 bytes big-endian (46 bytes), σ_n = BLAKE2b (RFC 7693) keyed by K, 48 bytes; a round verifies when 1 <= n
  <= 2^40 and its σ equals σ_n (a plain comparison: the file holds K); the file's DST is read and kept, not used (the lab's files
  write `-`); without MTL_TEST that scheme too gives no keeper. **A named shortcut of the tests before HS3.7:** the key that checks
  a round makes every round, so the tests prove the keeper's paths and layouts, never a beacon's unforgeability (blst's, HS3.7).
  `mt-node --bcn-test-chain KEY_HEX FROM COUNT FILE` (with MTL_TEST; a tool, not a node; round 540's DST argument dropped; FROM at
  least 1, FROM + COUNT - 1 at most 2^40) writes 8n.1's chain file (UTF-8, LF: `key <192 hex>`, then COUNT `round <n> <96 hex>`
  lines from FROM) and prints its key line: the tests' relay serves its rounds and mt-block's MT_BLOCK_TEST_BEACON reads it
  (8n.1's cross case).
  (3) **The file:** `v` 2; the first chain whose `until_t` is 0 (one chain kept: a successor comes with a new release's file,
  named); its hash 64 hex; a period of 1 to 86,400 s; a genesis at 0 or above; a DST of 1 to 255 bytes; `grid` 1-100, `k`
  1-1,000, `stall_s` above 0, `window_s` from one grid step to 7 days; at least one relay, each `http://` or `https://`.
  (4) **The relay client:** each poll's exchange runs in a helper thread (the loop never waits on a name or a socket: K8), with
  its deadline: 5 s after the poll's moment or 10 ms before the next poll's, whichever comes first; a name resolved in that
  thread, again after an hour or a failure; one TCP connection kept between polls, HTTP/1.1, no User-Agent (nothing that tells
  this program from another drand client), the requests one after another on it (`latest` first, then the asks); a connection
  the relay closed while idle is opened again once in the same poll. An answer is taken when it is 200 with a Content-Length or
  chunked body of at most 4 KB holding JSON's "round" and "signature" (2S hex), and an ask's round is the one asked; anything
  else, a refused or reset connection, or the deadline, fails the poll (what came before the failure is still checked and
  kept). An https:// relay is passed over at its turn (`https_skipped`; no TLS in this build, named); with no http:// relay no
  poll goes out, said once. A poll still running at the next poll's moment (its helper late) fails, and that moment sends no
  request (counted `skipped`: the schedule's moments are kept, never moved).
  (5) **A stale round:** the relay's `latest` is stale when its number is more than ceil(2 x 20 s / period) rounds (14 on
  quicknet; in mode 2, 2 x 80 s: 54) below what the keeper expects, its newest plus the whole periods of the monotonic clock
  since that newest was verified; with no newest yet, never stale. A stale answer counts `relay_stale` with the failures (the
  next relay at the next poll), its round still taken if it is of use.
  (6) **The asks and the pulls wait for the pushes:** a grid round missing in the window is asked of the relay, or pulled,
  only once it is at least 2 grid steps (20 rounds, about 60 s on quicknet) below the newest, so that partners' pushes come
  first (17.2's "none while partners fill the window"; a small network asks more: BK9 reports it); at most 8 asks a poll,
  newest first. A pull, at a poll's moment, at most once a minute, to one partner of mode 1 on the same chain chosen at random,
  names grid slots, not rounds to send: `from` the newest missing grid round and `count` the run of consecutive missing slots
  from it down (at most 64), so that an answer carries no round the asker holds; that poll's asks leave out the slots the pull
  names. A pull is answered by a node of mode 1 with those of the named slots it keeps (none: no frame), at most 64, and at most
  once a minute a partner (BK-I3's bound on the asker kept on the answerer too; the rest `refused`).
  (7) **The pushes:** at each poll's moment of mode 1, the grid rounds newly verified since the last push (the newest 8 when
  more), one frame to each target; up to 3 targets of mode 1 or 2 on the same chain, chosen at random each hour, a target that
  went (its session down, its mode 0, cut) replaced at the next poll. Mode 2 forgets them at its polls.
  (8) **The checks' order:** a round whose bytes equal the kept round of that number (the newest or a grid round) is a
  duplicate: nothing checked; one whose bytes differ from the kept round of its number is false (a BLS signature of a round is
  unique, and Ed25519's is deterministic): a failed round, nothing checked; one that can be of no use (not newer than the newest
  and not a missing grid round of the window) is dropped unchecked (`unused`); n = 0 fails; only the rest are checked
  (`checks`).
  (9) **A cut:** a partner by its link key (`dc_link_of`, its first 16 hex in the log), a lab partner by its name; its third
  failed round cuts it for 24 hours: the rest of that frame unread, its later beacon frames dropped (counted), nothing of it
  passed on; its count starts again after the cut.
  (10) **The clocks:** `age_ms`, `stale` and the cuts by the monotonic clock with sleep (GetTickCount64, Linux's
  CLOCK_BOOTTIME, macOS's CLOCK_MONOTONIC, which counts sleep there); the poll's moments by the loop's own clock. The wall clock
  is read once, for the status line's `lag_s` (the newest round's age by the chain's time, genesis + (n - 1) x period:
  information, never a decision); `beacon test-wall <s>` (MTL_TEST) shifts that reading alone, BK6's switch.
  (11) **The mode:** 2 when the offer file (`--offer`, read every 2 s) has `"metered": true` or a `month_mb` above 0, or the
  meter is FULL; else 1; each change said in the log and sent to every partner at once.
  (12) **The bytes:** `bytes_up`/`bytes_down` count the relay's payload (requests and answers, without TCP's own headers) and the
  beacon frames' payloads; the relay's also go into the meter's `network` line as the owner's own, each send and receive call
  counted with 40 bytes of headers (an estimate, named: the meter counts datagrams exactly and TCP by this estimate).
  (13) **Test switch and commands** (MTL_TEST only, named): `MTL_TEST_BCN_SPEED=k` (1-1,000) divides every time of the keeper
  (the polls and their spread, the deadline, at least 0.25 s, `stall_s`, the hour, the minute, the 24 hours) by k, so a day lasts
  86,400 / k s (the tests' relay makes its rounds every period / k); `beacon test-push <partner> <n> <copies>` (the kept round
  n, 8 copies a frame), `beacon test-forge <partner> <frames>` (a frame each with one forged round above the newest),
  `beacon test-pull <partner> <from> <count>` (a pull whatever the partner's mode), `beacon test-wall <s>`.
  (14) **The status line:** 17.2's fields in its order, then NEW `polls= skipped= asks= relay_stale= unused= other= cut_drops=
  from_partners= from_relay= pushed= answered= refused= https_skipped= relay= relay_up= relay_down= partners=<mode 1>/<mode 2>
  grid_new= lag_s=` (grid_new: the grid rounds newly kept); only on a node started with `--beacon`. `beacon round` and `beacon newest` answer from memory, never by a request.
  (15) **Not kept on disk:** a restart starts the window empty (BK5: refilled by a pull and the asks).
  (16) **The tests as built** (tools\mt-link\test\test_beacon.py, with the speed switch and the tests' relay
  tools\mt-link\test\beacon_relay.py): BK1 two halves of 600 polls each at k = 100 (about 3 hours of chain time each, not 24:
  named), the intervals' two-sample KS under 0.1 and each within 15-20 s scaled (3 ms of the loop's slack); BK2 100 copies of
  one round (13 frames): no check but of rounds newly kept, at least 99 duplicates; BK3 three forged rounds and a fourth frame:
  bad 3, cut 1, the fourth dropped, a third node never given them; BK4 one node with 50 partners: its push frames at most 3 a
  poll and its rounds pushed at most 3 a grid round newly kept (8 more at the edges); BK5 a restart: the window full again (237
  of 241 rounds or more: the grace's two newest slots may wait) by a pull and the asks; BK6 the test wall stepped
  +3 h and -1 h: `lag_s` moved by the steps, `stale`, the newest's growth and what is kept unchanged; BK7 two relays, the first
  answering late, stale, garbage and nothing in turn and the second nothing between them, then both answering: each failed
  poll's next request at the other relay, the intervals unchanged; BK8 the offer metered, then the meter FULL (`meter test-full
  on`): mode 2 in both, told to the partner, no push, a test pull refused, the polls 60-80 s scaled, never stale; BK9 a day at k =
  200, four nodes of mode 1 each the others' partner: polls 4,937 and rounds pushed 8,640 a node within 5% (2,880 grid rounds to 3 partners:
  BK-I3's bound reached), push frames at most 8,640 (+5%) and at most the rounds pushed (round 700: 8,640 frames was the cost
  table's upper bound, not its count: round 540's frames 7,362-7,431 and round 650's 7,392-7,458 carried 1.18 grid rounds each,
  their rounds pushed 8,709-8,760), the asks and the bytes by kind reported; BK10 `k` 0 and 1,001, the test scheme without MTL_TEST, quicknet's scheme: no keeper, said.

### 17.3 The uplink on the current network (`uplink_net_kbit`; HS-O3's exam cell, its seventh review's 6, decision 258)
- **What:** the `meter` line and its control answer gain NEW `uplink_net_kbit=<kbit>|-`: the highest 5-second average of all
  bytes the node sent while at least one session's transport was limited by its window (the measure of `uplink_peak_kbit`,
  link-path-spec 20), over the last 24 hours, counted only since the node's public address's NET (directory-spec 10, as STUN and
  its partners see it) last changed; `-` when no such 5 seconds has passed on this NET in that time. `uplink_peak_kbit` (the
  month's, a lower bound kept in the meter file) is unchanged.
- **Its state:** 288 five-minute maxima (24 hours) in RAM, cleared when the public NET changes and at the start; nothing of it on
  disk.
- **Why:** a head's exam cell reads the class of the line it is on now (HS-O3 2.4); the month's peak may be another network's or
  last month's.
- **Failure cases:** no window-limited 5 seconds yet on this NET: `-` (the head reads class 3); the NET changing back and forth
  (a phone's two networks): cleared at each change; a node that cannot tell its public NET (no STUN answer): the measure kept
  under the last NET known, said once.
- **Invariants. UN-I1:** `uplink_net_kbit` is never a figure of another NET than the current one. **UN-I2:** it is never above the
  highest window-limited 5-second average sent on this NET in the last 24 hours, and `-` before one exists. **UN-I3:** nothing of it
  is written to disk or leaves the device but on the control port (loopback, CTL-I3).
- **Tests** (tools\mt-link\test\test_meter.py, NEW cells; ten runs where timing decides): UN1 an 8 Mbit/s shaped line after a
  window-limited transfer: within 10% of 8,000; UN2 the public address moved to another NET (natbox's rebind): `-` at once, then
  the new line's rate; UN3 24 hours of emulated time with no window-limited sending: `-`; UN4 a node's start: `-` until a sample.
- **As built (round 538, mt-node v9.7i):** 288 buckets of `MTL_TEST_UN_SLOT_S` seconds (300 by default; a test switch with
  MTL_TEST, named: 288 x 0.05 s holds "24 hours" in 14.4 s) each holding the highest window-limited 5-s average that ended in it;
  the value the highest of the buckets of the last 288; NET by the link's own spelling (`dc_net_of` of the STUN-mapped address,
  the /16, or per address with MTL_TEST_NET4_BITS, link-path-spec 19); a NET change clears it (said once a change), no NET known
  keeps the last (said once); the selftest's NEW UN. UN1, UN3 and UN4 in test_meter.py's MT5 frame (MT5 reads UN4 before its
  push and UN1 after it; NEW MT6 with the switch at 0.05 s: UN3 14.4 s after the push). **UN2 owed** (named): natbox's homes keep
  one public IP each, so a rebind moves the port and not the NET; it needs a home whose public address moves to another network.

## 18. A warm session's silence (mt-node v9.7f; open item B.47 (c), G.27 (ap)'s R6; round 533, 28 Nov 2026; specified before its code)
*Section 17 is HS-O3's (its design names it). Why: the plan's target L-25 (docs\network-core-plan.md: a sudden exit of a
warm session found within 0.7 s; link-emulation-spec's R6) against K1's rule: a session goes QUIET after 2 s without a
packet and 1 s more (about 2.3-2.5 s in the scenarios, G.27 (ap)). K1's KEEP comes once a second and its echo rides the
partner's next KEEP, so no rule on KEEPs alone can see a silence in 0.7 s; a faster KEEP on every session would cost every
idle session (and the directory's 1,000 of them) four times the packets. A warm session, one carrying a stream's data, has
its own clock: its data and acknowledgements come every trip. Decided here (decision 246, the lane's):*
1. **Warm:** the session has an open stream, and its last packet from the partner came at most 1 s after the last stream
   data either way (a data packet received, or our data acknowledged), or our data is in flight. A datagram-only session
   (the directory's) is never warm: SWIM is its detector (5a).
2. **The probe:** on a warm session, once nothing has come from the partner for T1 = clamp(2 srtt + 4 rttvar, 0.20, 0.30) s,
   a KEEP goes with one more byte, its flags: bit 0 "answer at once"; at most one each T1. A node of v9.7f answers a KEEP
   with bit 0 at once with its own KEEP (its echo that KEEP's number) carrying bit 1 "an answer at once", at most 20 answers a
   second a session (a partner cannot make it send more). Older nodes read 16 bytes and ignore the 17th (1: every new field
   where an older node ignores it); they answer on their 1-s schedule.
3. **Known to answer:** a session learns its partner answers at once from the first KEEP with bit 1 that echoes one of its
   own (a probe is sent once 0.5 s after UP to learn it). Until then the warm rule never fires: an older partner keeps K1's
   rule alone (no false QUIET from a schedule that answers later).
4. **QUIET (warm):** on a warm session whose partner is known to answer, nothing from it for T1 + T2 (T2 = clamp(3 srtt + 4
   rttvar, 0.25, 0.40) s), so within 0.45-0.7 s of its last packet: QUIET at once, the line `QUIET NAME: a warm session's
   partner is silent (S s; link-spec 18): ...`. What it does is light: every path proves itself again (as K1's QUIET); no DHT
   lookup, announce or STUN ask (since v9.8zl one STUN ask and the pair's registrations, bounded: section 19 (2)). BACK
   when a packet comes after it (K1's other conditions as before). If the silence reaches
   K1's 3 s, K1's repair begins then (its lookups, said once: `QUIET NAME: ... (3 s): looking for it again now`).
5. **Unchanged:** an idle session (K1, 3 s), DOWN at 60 s, the BYE (0.1 s), the KEEP's 1-s schedule, the wire for older nodes.
- **Failure cases:** a pause of the partner's own program on a warm session (its node still answers): the flagged KEEP is
  answered, no QUIET; a pause of the partner's node itself or a lost probe and answer over 0.45-0.7 s: a QUIET that costs one
  round of path proofs and ends at its next packet (counted `wquiet=`); a flood of flagged KEEPs: 20 answers a second at most;
  a path whose trip jumps past 0.2 s: T1 and T2 grow with srtt (to 0.7 s at most), and a jump beyond it is a QUIET of one
  path proof; an older partner: K1 alone (3).
- **Invariants:** **LK-I1** a warm session whose partner answers at once and has gone silent says QUIET within T1 + T2 (at
  most 0.7 s) of its last packet. **LK-I2** a warm QUIET starts no DHT lookup or announce before K1's 3 s (restated by section 19 (2) in
  round 1002: its STUN ask and its pair's registrations are bounded there, LK-I6; from v9.7f to v9.8zk its repairing flag
  started v8.6's home record get at once, against this line). **LK-I3**
  a session never sends more than 20 answers at once in a second, and never one to a KEEP without bit 0.
- **Tests:** the selftest's NEW WS (the pure rule: T1 and T2 at a 20-ms and a 150-ms trip; a probe at T1 on a warm session,
  none on an idle or datagram-only one; QUIET at T1 + T2 only when known to answer; none before); the scenario m2-numbers
  (link-emulation-spec 11) with pF made warm by a probe from 28 s: R6 within 0.7 s, SC2 ten times; test_v65.py's K cases
  once (the KEEP touched).

## 19. A first contact and a moved node through a member relay (mt-node v9.8zl; open item G.27 (ap)'s R2 and R4; round 1002, 12 Dec 2026; specified before its code)
*Why: the plan's numbers (link-emulation-spec 11, the core plan's M2): a first contact within 0.5 s (R2, the median of the
easy pairs) and, with a member relay, a moved node's probe back within 1 s (R4). Measured on v9.8zj and v9.8zk (round 997's
night and after, results\t6\p3-link): SC1's R2 2.70-2.82 s, SC2's R4 3.33-3.58 s. Two causes, read in SC2's logs.
(A) A session that is not two-way sends its hellos through a relay only from 3 s after its start (v5's rule). A pair of
port-restricted homes whose later side the earlier one's DHT lookup did not find has no direct path until one side's packet
reaches the other: pA's first message came through the relay at 3.07 s, up 0.12 s later, direct 0.05-0.5 s after that.
(B) A moved node's registration at the relay names its old address, and the relay forwards nothing from the new one
(link-path-spec 8c: the source must be the registered one) until the node registers again; it does so when its public
address is measured as changed, and that STUN ask waited for K1's QUIET at 3 s (LK-I2). pC: the warm QUIET at 0.45 s,
nothing until K1's at 3.01 s, MAPPED (moved) 3.03 s, the relay path proven 3.19 s, the probe back 3.58 s. Found in passing:
a warm QUIET sets the session's repairing flag, which since v9.7f also started v8.6's home record get (link-path-spec 7a) at
once, so LK-I2 as written did not hold (pC's c1: a home get 0.04 s after its warm QUIET).*
1. **The relayed hello (A).** A session that is not two-way (we hear it and it hears us: v5's test, unchanged) sends its
   hello through each relay it may use (v5's set: live, passing, and ST-I5's for a partner by card) once it is at least
   D = 0.25 s old and its last relayed hello went at least P = 0.25 s before; once it is more than 3 s old, with every hello,
   as v5. Its age is v5's (it starts again at a newly trusted address, as before). The numbers: D is RFC 8305's connection
   attempt delay (250 ms recommended): the direct candidates, sent to at every hello from the start as before, have that
   long to answer first, which covers a direct round trip up to 250 ms. P holds the relayed copies to 4 a second a relay,
   below RFC 8445's pacing of a check each 50 ms (Ta). With the first 20 s's hellos each 0.1 s: one at 0.3, 0.6, ... 3.0 s,
   10 in the first 3 s; at most 12 at any cadence (0.25, 0.50, ... 3.00 s).
2. **A QUIET asks at once, within a bound (B).** At a QUIET, warm (18 (4)) or K1's:
   (a) the session's pair is registered again at once at every relay it may use (link-path-spec 8c's MTR3R, the same
       message, from wherever our socket now is; that session's alone, at the relays of ST-I5's set for it), at most once
       each Q = 5 s a session; right after each such registration the session's relay path through that relay is checked
       again (its tries from zero, its check due at once): a check sent from the new address before the relay held it was
       dropped, and the next would have waited the backoff (0.5 s);
   (b) at a warm QUIET our public address is asked (link-path-spec 22b's panel, at once), at most once each 5 s a node; K1's
       QUIET asks as before. A move the answer measures is a move as any (MAPPED, v4.1's announce, every registration
       again: v6.3);
   (c) nothing else: no DHT lookup or announce starts from a warm QUIET before K1's 3 s, v8.6's home record get and its timed
       put included (LK-I2, now true); a changed home record (a moved node's own) is written at once, as before;
   (d) in-flight data follows a path proven again: when a session within 3 s of a QUIET has data in flight and nominates a
       path after having none valid, what is in flight goes again at once on it (what a BACK does), once a QUIET. Without
       it, a BACK taken on the partner's packet before our own path was proven sent the window to the dead path, and it
       waited for the stream's timer.
3. **Unchanged:** the hellos to the direct candidates (every hello, from the start); P-I7 (a direct path proven takes the
   session off the relay within 1 s); v8.1's relay paths after 10 s without a direct one; the repair's relayed hellos at
   QUIET + 1 s; K1, the warm rule's T1 and T2, DOWN at 60 s; every message on the wire. Named, not weighed here: v5's rule
   after 3 s (a relayed hello with every hello, ten a second until 20 s, while not two-way).
- **States:** none new among the session's states (section 18's). Per session: the time of its last relayed hello; a
  registration owed by a QUIET, and the time of the last; the QUIET whose in-flight data went again. Per node: the time of
  the last warm QUIET's STUN ask. The warm QUIET's line says what it asked (below).
- **Messages:** none new, none changed (LK-I8): the relayed hello is v5's (the 'F' frame around the session's own first
  message), the registration 8c's MTR3R (77 or 109 bytes), the STUN request 22b's. The warm QUIET's line gains two plain
  endings, each when it was asked: `; its pair registered again at its relays` and `; our public address asked`.
- **What it costs, and why that is acceptable.** A relay: per side of a pair not two-way, at most 12 relayed hellos (one
  first message, about 0.3 KB with the relay's header) in the session's first 3 s, where v5 sent ten a second from 3 s until
  two-way; a pair two-way within 0.25 s sends none; a pair that can meet only through the relay stops at its UP (about
  0.3 s), so a relay carries fewer hellos for it than before. A relay that does not hold both sides' registrations drops
  each, unanswered (8c): nothing amplified, and nothing learned that it did not hold (the pair's registrations name both;
  only the timing is new). A QUIET: at most one registration a relay of ST-I5's set (six picked and the pair's own: 7
  messages) and one STUN round (the panel's three and the second door's one: 4 requests of 20 bytes), at most once each
  5 s. A false warm QUIET (a probe lost, the partner's node paused) costs that and one round of path proofs, nothing more;
  the lookups and announces, which reach the DHT's strangers, keep K1's 3 s.
- **Failure cases:**

  | Case | Seen | Done |
  |---|---|---|
  | the relay dead, or not live | relay_live false | no relayed hello and no registration there; a relay that died within its 45 s: at most 12 hellos and one registration lost a session |
  | the partner not registered at the relay (not started yet, another relay) | nothing comes | the relay drops each, unanswered (8c); the next goes P later; once it registers, the next is forwarded |
  | both paths answer (the direct first message arrives, and the relayed copy too) | the same first message twice | the second is a replay: dropped and counted (v7's TAI); the session is up by the first; P-I7 takes it to the direct path |
  | both sides begin at once (glare) | two first messages | the lower key's handshake is kept, as before |
  | a hostile relay | - | it may drop, delay or repeat what it forwards; it cannot read or forge it (sealed end to end), and nothing it sends makes us send more: the relayed hellos and the registrations follow our own clocks, bounded above |
  | a partner below v9.8zl | - | no wire change: our relayed hello reaches it from 0.25 s and it answers as on v5's relay path; one side's rule is enough for a first contact. If it is the side that moved, it registers again only at its own K1 (v9.8zk): that pair's R4 as before |
  | a relay below v9.8zl (any since v8.1) | - | the same messages: nothing changes for it |
  | a false warm QUIET | the partner's packet after it | BACK as in 18; its cost the bound above |
  | a moved node at a relay under load (8d's door) | the relay's cookie | the registration goes again with it at once (the existing rule): one trip more |
  | our new address's registration lost | no answer from the relay | the scheduled one (5 s while not live), or the next QUIET's after 5 s |
  | a panel member that is the paused partner | its STUN request unanswered | one request more; it is mute only after three over 3 s (22b) |
  | our public address not known yet at the relayed first message (the first second of a start) | - | its candidates lack it; they go again when it is known (v8's candidates each second when they change); the direct path follows (LK-I5) |
  | a direct-born session (no relay path among its paths) whose node moved | its warm QUIET | registered again at once (2a), so the repair's relayed hellos at QUIET + 1 s are forwarded: back in about 1.5 s. Named, not changed: moving those hellos to the warm QUIET would flip a merely paused partner's address to the relay at every false warm QUIET (LOCATED relay, the path event): its own round |

- **Invariants:**
  - **LK-I4** a session not two-way sends no hello through a relay before it is 0.25 s old, at most one through each relay
    in any 0.25 s until it is 3 s old (at most 12 a relay in its first 3 s), and none once two-way.
  - **LK-I5** the relayed hellos never hold back a direct path: every hello still goes to every direct candidate, and a
    direct path proven takes the session off the relay within 1 s (P-I7).
  - **LK-I6** a QUIET registers its session's pair again at most once each 5 s, at the relays of ST-I5's set for that
    session only; a warm QUIET asks STUN at most once each 5 s a node and starts no DHT lookup or announce (LK-I2 restated).
  - **LK-I7** in-flight data goes again on a newly proven path at most once a QUIET, and only within 3 s of it.
  - **LK-I8** nothing on the wire changes: an older node, relay or panel member sees only messages it knows.
- **Tests:** the selftest's NEW M1002 (the pure rules: no relayed hello before 0.25 s; one at 0.25 s with none before, none
  within 0.25 s of the last before 3 s, every hello after 3 s but not at 3 s exactly, none two-way; at hellos each 10 ms
  exactly 12 in the first 3 s, at each 100 ms 10; a QUIET's ask due at once, not at 4.9 s, again at 5 s; in-flight data again
  within 3 s of a QUIET only, once, only with data in flight; and directory-spec 5c.23's switch, DIR-I162). NEW
  scenarios\r1002-relayfirst.jsonl with NEW test_relayfirst.py (ten runs, a timing test; run_list's `relayfirst`): RF0 every
  process lived and no reset without a cause (R0, R9); RF1 five first contacts of port-restricted homes (four a side 0.5 s
  later, one both at once): R2's median within 0.5 s and each up within 1 s (R1); RF2 a pair up through the relay is off it
  within 3 s of its UP (LK-I5); RF3 the first 30-s status line says at most 12 relayed hellos a side (LK-I4); RF4 a v9.8zl
  node and a v9.8zk node, either starting first, up within 1 s (LK-I8; scenario.py's NEW node option `"old"` and `--old`);
  RF5 two pairs born on the relay, one side of each moved (the probe's side, then the other), the probe back within 1 s
  (R4); RF6 the moved node's first QUIET after the move comes within 1 s and says its pair registered again (when its
  new address was measured is reported, not judged: link-path-spec 22's voices decide it); RF7 a false warm QUIET (the
  partner frozen 1.5 s): QUIET within 0.7 s (R6), its line's two asks, no lookup, home
  record get or announce of the pair's names between it and BACK, BACK within 1 s of the resume, no new address. On v9.8zk
  (the control, the same file) RF1 and RF4 to RF7 fail by the measures above. SC2 (m2-numbers) and SC1 (l22-200), as every
  round's: R2 and R4 expected within their numbers now.
- **Also in v9.8zl:** the start line is the version alone (`START mt-node v9.8zl (...)`): its " (sealed: MTL3)" could never
  print, since the keys, read after it, set v7 (round 1001's finding; test_startrules reads both forms).
