# The link's many-node emulation and the router-kind tool (plan 02's round 02.12; specified 18 Nov 2026 before its code)

## ملخص بالعربي
- **ليه:** اختبارات الوصلة النهارده كل واحد فيها حالة واحدة، وكل بيت متمثّل ببرنامج بايثون لوحده (natbox.py). خطة النواة طلبت
  محاكي لـ200 جهاز على الكمبيوتر ده، بسيناريو مكتوب وتقرير زمني، وأرقام M2 (أول اتصال في نص ثانية، الرجوع بعد تغيير العنوان
  في ثانية، الوداع في عُشر ثانية، السكوت السخن في 0.7 ثانية). ده بيقفل INV-1 ونص INV-5 وINV-6 اللي في المحاكاة.
- **الأجزاء:** netsim.py: كل البيوت في برنامج واحد وحلقة واحدة، كل بيت راوتر (نفس سلوك natbox بالظبط) وخط (تأخير، تذبذب، فقد،
  ترتيب متلخبط، سرعة، كله بـseed). scenario.py: بيقرا ملف السيناريو، يشغّل كل حاجة جوه job object في ويندوز (كله بيموت في
  الآخر)، الوقت من ساعته هو، وبيحتفظ بلوج كل جهاز، وبيرفض يشتغل لو الرامات الفاضية أقل من 8 جيجا. وخمس سيناريوهات، واختبار
  SC1-SC4.
- **كل قاعدة ليها رقم وكلام فشل خاص بيها لما مفيش حاجة اتشافت.** ولو المحاكي نفسه اتأخر، الحكم "باطل" (VOID) مش "فشل": الغلط
  بتاع الأداة مش الجهاز.
- **أداة نوع الراوتر:** `mt-node --router-kind` بتسأل سيرفرين STUN وتقول: "سهل" ولا "صعب"، والبورت اتحفظ ولا لأ، وIPv6
  موجود ولا لأ، وكل عنوان عام متغطّي (x.x.x.x). مبتسألش الراوتر يفتح بورت أبدًا. ومن غير سيرفرين بترفض تقول حاجة.

## 1. Why, and what it closes
- The core plan's M1 asked for an emulator of 50-200 nodes on one PC with a scenario runner (98-inventory INV-1; L-22 "100-200
  members, any pair up in 0.5 s or less": missing; L-27 "loss, jitter, reordering": partial). M2's numbers (INV-5) and the
  real-device tests L-11, L-26, L-30 (INV-6) have emulated halves never run. M9 asks for a small tool that tells a new
  tester his router's kind (INV-13).
- Every test of tools\mt-link\test\ is one case over natbox.py processes (one Python process a home). natbox.py stays as
  it is: every existing test uses it. This emulator is a test tool, but its scenario language and its rules are a
  contract the tests depend on: this file is that contract.

## 2. The parts
| Part | File | What |
|---|---|---|
| The homes | tools\mt-link\test\netsim.py | every home in one process, one event loop; a router and a line a home; `--selfcheck` |
| The runner | tools\mt-link\test\scenario.py | reads a scenario, runs it, writes the timeline report; `--check FILE` |
| The scenarios | tools\mt-link\test\scenarios\*.jsonl | l22-200, m2-numbers, l11-three, l26-sleep, l30-strict (section 11) |
| The test | tools\mt-link\test\test_scenarios.py | SC1-SC4, "ALL PASS"; run_list.py's entry `scenarios` |
| The tool | mt-node `--router-kind` (v9.5k) | section 12 |

## 3. netsim: the homes
### 3.1 One process, one loop
- One Python process holds every home. Its loop is asyncio's on Windows' I/O completion ports (the Proactor): Python's
  `select` stops at 512 sockets and a home of 200 nodes behind symmetric routers holds more mappings than that. The loop's
  clock is the system's performance counter (`time.perf_counter`, QueryPerformanceCounter: one clock for every process
  of the machine), not asyncio's default 15.6 ms tick (asyncio also runs a timer up to its clock's resolution early: set
  to 0.2 ms); the process asks Windows for a 1 ms timer (`timeBeginPeriod(1)`, its own process only) and opts out of
  Windows 11's power throttling of it (`SetProcessInformation(ProcessPowerThrottling)`: IGNORE_TIMER_RESOLUTION and
  EXECUTION_SPEED off). **Found while building it (18 Nov):** without the opt-out, Windows 11 ignored the 1 ms request for
  this windowless process and its delayed packets left 13-16 ms late (the selfcheck's figure); with it, 2 ms at most. The
  same may hold for mt-node's own `--timer-ms` on a windowless lab node (not checked: named for plan 02).
- Each UDP socket has Windows' "connection reset" and "network reset" reports turned off (SIO_UDP_CONNRESET,
  SIO_UDP_NETRESET: as mt-node does): an ICMP error from a closed port must not stop a socket's reading (Python 3.11's
  Proactor stops reading a datagram socket after such an error; netsim also re-arms the read if one comes: named).
- A home's sockets: its **inside** port (127.0.0.1:INSIDE, where its nodes send their frames) and one socket a **mapping**
  bound on its public address. Packets between homes cross real loopback UDP sockets, as between natbox processes.

### 3.2 The frame (exactly natbox.py's; mt-node.cpp's comment at `nb_addr`)
- A node to its home: `"NB1" | ttl (1) | destination IPv4 (4) | destination port (2, network order) | packet`.
- Its home to a node: `"NB1" | source IPv4 (4) | source port (2, network order) | packet`.
- A node points at its home by `MTL_NATBOX=127.0.0.1:INSIDE`; its own addresses are 127.H.0.x (`--bind`); a home's
  public address is 127.0.0.H, and after its k-th move 127.0.(100+k).H (section 3.5). H is 10-255.
- A frame shorter than 10 bytes, not "NB1", or from an address not of the home (127.H.x.x) is dropped and counted
  (`bad_frame`): nothing is taken around the home.

### 3.3 The router (RFC 4787; natbox.py's options, as methods of `class Home`)
| Option | Values | Meaning (natbox.py's) |
|---|---|---|
| map | eim, adm, apdm | one public port a socket; one a destination IP; one a destination IP and port ("symmetric") |
| filter | eif, adf, apdf | anything in; in from an IP the mapping sent to; from an IP and port it sent to |
| hairpin | 0, 1 | a packet to the home's own public address comes back in, translated, or is lost |
| life | seconds | a mapping lives this long after its last packet out |
| pp | 0, 1 | the public port is the inside port when free |
| q133 | 0, 1 | round 133's quirk (a pair whose first packet came from outside eats ours: 5 s quiet, 120 s once tried) |
| openers | 0, 1 | packets of TTL 2 or less arrive on a short path (a hairpin); else they die at the next router |
| bcast, bcast_echo | 0, 1 | the home's broadcast reaches its other nodes; the sender's own comes back to it |
| lan | 0, 1 | the home's nodes reach each other directly (0: AP isolation, as some home routers do) |
- **The named kinds** (test_matrix.py's TYPES): full-cone (eim, eif), restricted (eim, adf), port-restricted (eim, apdf),
  port-restricted-nh (eim, apdf, hairpin 0, pp 0), adm (adm, apdf, pp 0), symmetric (apdm, apdf, hairpin 0, pp 0), r133
  (eim, apdf, q133), r133-hairpin (and openers), r133-hairpin-nolan (and lan 0). "The eight kinds" are the first eight.
  Easy (one outside address for every destination) = map eim; hard = adm or apdm.
- **Not carried (named):** the router's port mapping (natbox's `--pmp`, UPnP's HTTP, the router's restart and its
  announcements), `--spoof-src`, `--pmp-inbound-only`. A request to the router (127.H.0.254:5351, SSDP's
  239.255.255.250:1900) is counted (`pmp_asked`, `ssdp_asked`) and never answered, as natbox's `--pmp none`; a node's
  "NB1" to 224.0.0.1:5350 is counted (`ann`). A scenario that needs them uses natbox.py.

### 3.4 The line (a home's way to the internet; each home its own, seeded)
| Key | Unit | Direction | Meaning |
|---|---|---|---|
| delay | ms | out | every packet out waits this long (natbox's `--delay`: the trip between two homes is the sum of their delays) |
| delay_in | ms | in | every packet in waits this long before the router (default 0) |
| jitter | ms | each way | each packet waits a further uniform 0..jitter (so packets may pass each other) |
| loss | % | each way | each packet is lost with this chance |
| reorder | % | each way | each packet with this chance waits reorder_ms more (default max(2 x jitter, 10 ms)): later ones pass it |
| rate_up, rate_down | kbit/s | out, in | a queue that sends at this rate (0: no limit); each packet costs its payload and 28 bytes of headers |
| queue_ms | ms | each way | the most a packet waits in that queue (default 200); a packet that would wait longer is dropped (tail drop) |
| seed | integer | | the line's random source: one per home and direction, `random.Random(seed * 1000003 + H * 2 + direction)` |
- **A packet's fate, in this order:** the home cut (dropped, `cut_drop`); loss (`loss_out`, `loss_in`); the rate's queue
  (`queue_out`, `queue_in` when it overflows); then due = the queue's leaving time + delay + jitter, + reorder_ms when
  drawn (`reordered`). With jitter 0 and reorder 0 a direction keeps its order. Out: the router translates first, then the
  line. In: the line first, then the router's filter (the router stands at the home's end of the line).
- The home network (LAN), a hairpin and the broadcast never cross the line (natbox's rule).
- A packet due on a mapping that closed meanwhile (moved, expired) is lost (`lost_closed`).
- **EM-I5:** the same seed and the same packets in the same order give the same fates (one random source a home and
  direction; nothing else draws from it).

### 3.5 A home's states
- **UP:** as above. **CUT** (`cut`): every packet across the line is dropped both ways; mappings are kept and their life
  runs. `heal` returns to UP. **Moved** (`move`): the public address becomes 127.0.(100+k).H (k the move's number); every
  mapping is closed at once (their sockets too); the next packet out makes a new mapping on the new address: an address
  change, as a provider gives a home a new IP. The nodes are not touched (their inside addresses stay).
- A mapping is closed lazily (the next packet out after its life, as natbox) and swept every 5 s once its life has passed
  5 s ago (sockets bounded; nothing a node sees changes).

### 3.6 Its control port (TCP 127.0.0.1:CTL; one JSON line in, one JSON line out, then closed)
| In | Out |
|---|---|
| `{"cmd": "add", "home": {...}}` | `{"ok": true, "h": H}`, or `{"ok": false, "why": ...}` (a port taken, a bad setting) |
| `{"cmd": "move" \| "cut" \| "heal", "h": H}` | `{"ok": true, "pub": "127.0.x.H"}` |
| `{"cmd": "shape", "h": H, "line": {...}}` | `{"ok": true}` (only the keys given change) |
| `{"cmd": "stats"}` | `{"ok": true, "now": perf_counter, "homes": {H: counters}, "lag": [[second, max_ms, p99_ms, n], ...], "tick": [[second, max_ms], ...]}` (the last 120 s) |
| `{"cmd": "quit"}` | `{"ok": true}`, then it ends |
| anything else | `{"ok": false, "why": "..."}` |
A home is given at the start by `--homes FILE` (a JSON list) or later by `add`: `{"h": H, "inside": PORT, "map", "filter",
"hairpin", "life", "pp", "q133", "openers", "bcast", "bcast_echo", "lan", "line": {...}}` (missing keys: natbox's
defaults: eim, apdf, 1, 120, 1, 0, 0, 0, 0, 1).

### 3.7 Its own lateness (the plan's trap: "a timing rule fails on netsim's lag, not the node's")
- Every delayed packet's lateness (when it left minus when it was due) and a 10 ms ticker's oversleep are kept by the
  second: the most and the 99th percentile of each second, the last 600 s. `stats` gives the last 120 s; its log says
  `LAG max_ms=.. p99_ms=.. tick_max_ms=..` every 5 s.
- The runner reads them every 2 s and puts them on its timeline (section 6); a timing rule whose window holds a lateness
  above its margin is VOID (section 7.3).

### 3.8 Its failure cases
| Case | Seen | Done |
|---|---|---|
| a home's port taken at the start | bind fails | it prints `NETSIM refused: home H inside port P: why` and exits 2 (the runner: the tool's failure) |
| a mapping's port taken (pp) | bind fails | another port (natbox's rule) |
| a frame not "NB1", too short, from outside the home | the check | dropped, `bad_frame` |
| a destination it cannot send to | sendto fails | dropped, `bad_dest`, logged once a destination |
| a control line it cannot read | the JSON | `{"ok": false, "why": ...}`; the loop goes on |
| its loop late | the lateness figures | reported; the runner voids the timing rule (EM-I3) |
| an ICMP error on a socket | Windows' report | turned off; a read stopped by one is re-armed (counted `rearm`) |

### 3.9 `--selfcheck` (starts no mt-node; its own homes and plain sockets as nodes; ports from `--base`, default 47800)
S1 eim with pp: two outside servers see one source, its port the node's own; S2 apdm: two sources; S3 adm: one port for one
IP, another for a second IP; S4 filtering: eif lets a stranger in, adf lets in the same IP's other port only, apdf only the
endpoint sent to; S5 hairpin 1 arrives, 0 lost; S6 lan 1 arrives, 0 lost; S7 delay 50 ms: arrives after 50 ms and within 80;
S8 loss 30 % of 400: 70 +/- 7 % delivered, and the same seed gives the same fates twice (EM-I5); S9 jitter 20 ms reorders
some of 100, jitter 0 none; S10 rate 800 kbit/s: 50 packets of 1,000 bytes take about 0.5 s, and with queue_ms 200 a burst
loses its tail (`queue_out`); S11 move: a new source address 127.0.101.H; S12 cut: nothing either way, heal: it passes; S13
q133: ours eaten after theirs; S14 the control port's verbs and a bad line; the loop's lateness printed. Each prints
`SELFCHECK Sn ok|WRONG what`; the last line `SELFCHECK: n of 14 ok`; exit 0 only when all are ok.

## 4. The scenario file (JSON lines; '#' at a line's start: a comment)
### 4.1 Line 1, the header
`{"scenario": NAME, "v": 1, "why": TEXT, "dht": "fast" | "slow", "stun2": true | false, "relay": true | false, "end": S,
"base": PORT, "homes": [...], "nodes": [...], "pairs": [...]}`
- **homes:** `{"name", "kind": NAMED KIND}` or the options of 3.3 written out, and `"line": {...}` (3.4).
- **nodes:** `{"name", "home", "relay": bool (default the header's), "fixed_port": bool (MTL_FIXED_PORT=1: its first socket
  keeps `--udp` across restarts), "env": {NAME: TEXT}, "old": bool (round 1002: it runs `--old`'s binary: a pair
  across two versions)}`.
- **pairs:** `{"name", "a", "b"}`: one session between two nodes. The pair's name is the session's (mt-node's seek NAME,
  1-16 letters, digits, '-' or '_'); a node's role is its name. Side a maps a local port (`map 127.0.0.1:LP=ECHO`), side b
  allows the runner's echo port (`allow ECHO`): any pair can carry a probe.
- **Templates:** an object with `"each": [lo, hi]` stands for hi - lo + 1 objects, one for each i from lo to hi; in its
  text values `{EXPR}` or `{EXPR:FORMAT}` is replaced (EXPR: digits, `i`, `.`, `+ - * / // % ( )` only; evaluated with
  nothing else in reach); a list value takes its element `[i % len]`; `"t"` may be such an expression. Events may be
  templates too, and a check's `"pairs"` or `"nodes"` may be `{"each": [lo, hi], "name": "p{i:03d}"}`.
- **base** (default 32000) places every port: netsim's control base, the fake DHT base+1..base+3, STUN base+10 (on
  127.0.0.1 and 127.0.0.2), the relay base+20 (control base+21), the echo base+30, home H's inside base+100+H, node n's
  `--udp` base+1000+n and `--ctl` base+2000+n, pair k's local map port base+3000+k. Every one must lie in 30000-48999 and
  never be one of the live nodes' (41799, 41850, 41460): `--check` refuses otherwise.

### 4.2 The event lines: `{"t": SECONDS, "do": VERB, ...}`
| Verb | Fields | What the runner does |
|---|---|---|
| start | node | starts the node (again after a kill or quit: a restart, its key kept) |
| kill | node | ends its process (no goodbye: a crash, a power cut) |
| quit | node | `quit` on its control port (a polite exit: a goodbye to each partner) |
| freeze, resume | node | suspends, resumes its process (a sleeping device: NtSuspendProcess; SIGSTOP elsewhere) |
| move | node or home | the home's new public address (3.5) |
| cut, heal | node or home | the home's line down, back |
| shape | node or home, line | the line's keys given change |
| probe | pair, every_ms (default 20) | a stream through the pair: 16 bytes (sequence, time sent) every every_ms, echoed (named: added to the plan's verbs; the move's rule reads it) |
| check | rule, its fields | a rule (section 7), anchored at the time of the last event before it that was not a check |
- Events are taken in t order (a stable order: the file's order at one t). The runner records each event's own time on
  its clock (the guide: no time counted from a process's start).

## 5. The runner (scenario.py)
### 5.1 Its steps
0. `--selfcheck` (nothing started): the rules on a made-up timeline of m2-numbers.jsonl: E1 every rule PASS on a good
   one; E2 R2's and R4's figures; E3 no BYE: R5 FAIL "wrote no BYE line ... (nothing seen)"; E4 a QUIET after 3.2 s: R6
   FAIL with the figure; E5 netsim 300 ms late in the window: R6 VOID; E6 a RESET with no cause: R9 FAIL; E7 a pair never
   up: R1 FAIL "no UP line from b1 and b2 ... (nothing seen)"; E8 no NAT line: R8 FAIL; E9 no STALL: R7 FAIL.
   `SELFCHECK: 9 of 9 ok`.
1. `--check FILE`: parse, expand, validate (section 9's file faults), print `CHECK ok: NAME, H homes, N nodes, P pairs, E
   events, R rules, ports A-B, END s` or `CHECK FAIL line L: why`; nothing started; exit 0 or 2.
2. The memory guard (the drive rule): free physical memory read; under 8 GB the run is REFUSED (exit 2) with the figure.
3. The binary's `--selftest`: its version kept; a selftest that fails refuses the run (exit 2). With `--old BIN` (round
   1002) the nodes marked `"old"` run that binary, its selftest read the same way; a file with such a node and no `--old`
   is REFUSED (exit 2). The relay is always `--bin`'s.
4. One Windows job object with "kill on close": every process the runner starts is put in it while suspended (created
   suspended, assigned, then resumed: no moment outside it), and the job is ended at the end (EM-I1). A runner that dies
   closes the job's last handle: every process ends with it.
5. netsim (its homes), the fake DHT (`fast`: fake_dht.py; `slow`: fake_dht_slow.py), STUN (stun_fake.py, a second on
   127.0.0.2 with `stun2`), the relay when a node uses one (`--relay-serve`, `--bind 127.0.0.1`, MTL_TEST_PUBLIC and
   MTL_FIXED_PORT, as test_matrix.py), the echo server (a thread). Each in the out folder (their logs there).
6. A key for every node (`--make-keys`), a peers file a node (one line a partner: its name and key).
7. The events at their times (perf_counter, 1 ms timer). A node is started as
   `BIN --udp U --ctl 127.0.0.1:C --stun 127.0.0.1:S [--stun2 127.0.0.2:S] --dht-boot 127.0.0.1:D [--relay 127.0.0.1:R]
   --bind 127.H.0.x --keys K --peers P --dht6-boot off --stun6 none --seek "PAIR ROLE PARTNER map|allow ..."...` with
   `MTL_NATBOX=127.0.0.1:INSIDE` and `MTL_NO_V6=1` (no socket outside loopback: EM-I6), MTL_FIXED_PORT only when asked.
8. At `end`: every process ended by the job; the readers joined; the rules computed; the report written.
### 5.2 What it watches while it runs
- **Each node's output** through a pipe, a reader thread a process: every line stamped with the runner's clock when read
  and written to `OUT\nodes\NODE-K.log` (K the node's start number) as `SECONDS LINE`: every node's log kept.
- **The memory guard:** every 5 s; under 4 GB free the run stops (every process ended), the report says
  `STOPPED by the memory guard: X GB free` and the rules are computed on what was seen (exit 3). One second after the first
  node starts, its memory is read: nodes x that x 1.5 + 0.3 GB must leave 6 GB free, else the run stops the same way.
- **Its own lateness:** a 10 ms ticker's oversleep, by the second (as netsim's).
- **netsim's lateness:** `stats` every 2 s (its clock offset from the runner's measured at the start).
- **A process that ends by itself** (not killed nor quit): its exit code and time on the timeline (rule R0).
### 5.3 Exit codes
0 every rule PASS; 1 a rule FAIL; 2 refused (the file, the memory guard, the binary's selftest, a port); 3 the tool's own
failure (netsim died or would not start, a process could not be started, the run stopped by the guard) or no FAIL but a
VOID.

## 6. The timeline report (OUT\timeline.json and OUT\timeline.txt)
- **Header:** the scenario, the binary and its version, the local start time (no address: every address in the run is
  127.x), the seed, the homes (kind, line) and the nodes (home, pairs).
- **events:** `{"i", "plan": t, "t": actual, "do", ...}`; **lines:** every state line of every node (section 8) as
  `{"t", "node", "start": K, "kind", "session", "text"}`; **exits:** a process that ended by itself;
  **lag:** netsim's and the runner's seconds (max, p99); **rules:** `{"n", "rule", "ref": t, "verdict": "PASS" | "FAIL" |
  "VOID", "measured", "limit", "words", "items": [...]}`.
- **The text:** one line an event (`   12.345 event  7 move hC1 (planned 12.000)`), one a state line (`   12.401 line   c2
  QUIET pC: nothing from it`), one a rule (`rule  3 R4 probe-back pC: PASS 0.61 s (limit 1 s)`), the lateness, then
  `== P of R rules pass (V void, F fail)` and `ALL PASS` only when every rule passed and none is void.

## 7. The rules
### 7.1 How a session's state is read (from the node's own lines; section 8's patterns)
A session's state on a node starts as `none` at each start of that node and follows its lines: UP -> up, BACK -> up,
QUIET -> quiet, DOWN, RESET or BYE -> down. **The pair's start** at a check = the later of its two nodes' last starts
before the check. **Both up at t** = each side's state, from its lines up to t, is up.

### 7.2 Each rule (its number, its fields, how it is read, its pass line, its words when nothing is seen)
| # | rule | fields (default) | measured | pass | words when nothing is seen |
|---|---|---|---|---|---|
| R0 | (always) | | every process the file keeps running is alive at `end`; each started node wrote START within 5 s | none ended by itself; every START seen | "R0 X: its process ended by itself at T s (exit C)"; "R0 X: no START line within 5 s of its start (nothing seen)" |
| R1 | up (P-I1, L-22) | pairs, within (10) | from the pair's start to both up | each pair within | "R1 P: no UP line from X for P within W s of the pair's start (nothing seen)" |
| R2 | first (M2: a pair that never met) | pairs, median (0.5), easy_only (true) | the same time, over the pairs whose two homes map eim | the median within (a pair never up counts as infinite) | "R2: no pair to measure (no pair whose two homes are easy)" |
| R3 | back (L-11, L-30, P-I3) | pairs, within (3) | from the pair's start, which must be a restart, to both up | each within | "R3 P: not back within W s of X's restart (X: S1, Y: S2)"; "R3 P: no restart before this check" |
| R4 | probe-back (M2: an address change) | pair, within (1) | from the anchor to the first echo of a probe sent at or after it | within | "R4 P: no probe echo within W s of the anchor (nothing seen after it)"; "R4 P: no probe on the pair" |
| R5 | bye (L-25: a polite exit) | node (the anchor's quit), within (0.1) | from the quit to each partner's BYE line for that session | each within | "R5 P: Y wrote no BYE line within 5 s of X's quit (nothing seen)" |
| R6 | quiet (L-25: a warm silence) | node (the anchor's freeze), within (0.7) | from the freeze to each partner's QUIET line for that session | each within | "R6 P: Y wrote no QUIET line within 10 s of X's freeze (nothing seen)" |
| R7 | wake (L-26) | node (the anchor's resume), within (15), stall_within (5) | its STALL line; then both up on each of its sessions | STALL within stall_within, both up within | "R7 X: no STALL line within 5 s of its resume (nothing seen)"; "R7 P: not up on both sides within W s (X: S1, Y: S2)" |
| R8 | kind (L-24's emulated half) | nodes (all), within (20) | each start's first NAT line, against its home's map | the right word within | "R8 X: no NAT line within W s of its start (nothing seen: is --stun2 on?)"; "R8 X: said hard, its home maps eim (easy)" |
| R9 | noreset (M2: no reset without a cause) | nodes (all), cause_s (70), prompt_s (10) | every RESET of a listed node | each has a cause in the cause_s before it | "R9 X: RESET of P at T s ('why') with no cause in the 70 s before it"; "R9 X: no line at all from it (nothing seen: did it start?)" |
- **A cause (R9):** a silence in the cause_s (70) before the RESET: a kill or freeze of the node or its partner in that
  session, a cut, move or shape of either one's home (the partner's DOWN comes after 60 s of nothing); or a prompt cause in
  the prompt_s (10) before it: a start, resume or quit of either, a heal of either home, a STALL line of the node itself.
  (Found by the runner's own selfcheck while it was built: with one 70 s window for all, a node's own start 44 s before
  excused any RESET.)
- **The anchor** (R4-R7) is the last event before the check that was not a check; R5, R6 and R7 take its node when it is
  a quit, a freeze or a resume, else the check must name `node` (`--check` refuses otherwise).
- **Each rule fails with its own words when nothing is seen** (EM-I2): no line is ever taken as a pass.
### 7.3 VOID: the tool's lateness, not the node's (EM-I3)
A rule with a limit (R1-R7) is VOID, never PASS or FAIL, when netsim's or the runner's lateness, in any second from its
anchor to the end of what it measured (its limit when nothing came), went above its margin: max(10 ms, a quarter of its
limit). Its words: "VOID: netsim (or the runner) was late by X ms in the rule's window; its margin is Y ms".

## 8. The lines read (mt-node's own; "HH:MM:SS " first, as tlog writes them)
`START mt-node vX`; `UP NAME ADDR`; `QUIET NAME: why`; `BACK NAME ADDR after S s`; `DOWN NAME[: why]`; `RESET NAME: why`;
`BYE NAME: the partner said goodbye`; `STALL S s: ...`; `NAT our router keeps one outside address (easy) ...` or `... maps
per destination (hard) ...`; `QUIT: ...`. Any other line is kept in the node's log, not on the timeline.

## 9. The tool's own failure cases
| Case | Seen | Done |
|---|---|---|
| a bad file (JSON, verb, missing field, a name not defined, a port out of 30000-48999 or a live node's, a start of a running node, a resume of a node not frozen, R4 without a probe) | `--check` (also before every run) | `CHECK FAIL line L: why`; nothing started (exit 2) |
| under 8 GB free | the guard | REFUSED (exit 2) |
| under 4 GB free while it runs, or the first node's memory says the run will not fit | the guard | every process ended; the report on what was seen; exit 3 |
| netsim does not start or dies | its "ready" line; its process | the tool's failure, exit 3 |
| a port taken | a node's or netsim's start | the node's R0, or netsim's refusal (exit 3) |
| the binary's selftest fails | exit code | REFUSED (exit 2) |
| netsim or the runner late | the lateness figures | the timing rule VOID (7.3) |
| the runner killed | the job's last handle closes | every process it started ends (EM-I1) |
| a process will not join the job | AssignProcessToJobObject fails | it is ended at once; the run stops (exit 3) |

## 10. Invariants
- **EM-I1:** every process the runner started is gone when it ends, however it ends (the job object).
- **EM-I2:** no rule passes on nothing seen: each needs its lines, and their absence is a FAIL in its own words.
- **EM-I3:** a timing verdict is VOID, never PASS or FAIL, when the tool's lateness in its window passes its margin.
- **EM-I4:** no run starts under 8 GB free; a run stops under 4 GB free.
- **EM-I5:** the same seed and the same packets in the same order give the same fates.
- **EM-I6:** nothing of the emulation listens or sends outside 127.0.0.0/8 (every socket on loopback; the nodes with
  MTL_NO_V6 and `--stun6 none`; the relay with `--bind 127.0.0.1`). The router-kind tool is not part of the emulation: it
  is for a real home.
- **EM-I7:** a run checks its file first (`--check`'s rules): a bad file starts nothing.

## 11. The six scenarios (tools\mt-link\test\scenarios\)
| File | What | Rules |
|---|---|---|
| l22-200.jsonl (SC1) | 200 nodes in 100 homes of the eight kinds (10 ms out each), 100 pairs (two nodes a home, partners in different homes), a member relay known, `stun2`; 50 pairs started over 10 s, then 50 started at once at 25 s | R1 within 10 for both groups; R2 median 0.5 s over the easy pairs of the 50; R8; R9 |
| m2-numbers.jsonl (SC2) | 6 pairs in 12 homes: pA a first contact (relay known); pB without a relay (the DHT's time); pC moved with a relay, pD moved without (probes); pE a polite exit; pF a warm silence of 8 s (since round 533 warm by a probe from 28 s: link-spec 18) | R1, R2 (pA), R4 1 s (pC), R4 30 s (pD), R5 0.1 s, R6 0.7 s, R7, R8, R9 |
| l11-three.jsonl (SC3) | three nodes, three homes, one network (three sessions); each restarted in turn: two by a kill, one by quit | R1, R3 3 s for both links of each, R8, R9 |
| l26-sleep.jsonl (SC3) | a node asleep 60 s, then 10 minutes | R7 15 s each; R9 |
| l30-strict.jsonl (SC3) | port-restricted homes, no relay: a node with its port kept (MTL_FIXED_PORT) killed and started, and one with a fresh port | R3 3 s (kept), R3 30 s (fresh: P-I3 by the DHT alone); R9 |
| r1002-relayfirst.jsonl (round 1002, link-spec 19; test_relayfirst.py runs it ten times) | 20 nodes in 20 port-restricted homes (10 ms out each), a member relay known, `stun2`: five first contacts (f1-f4 a side 0.5 s later, f5 both at once); two pairs of a v9.8zl node and an older one (`"old"`), either first; two pairs born on the relay, one side of each moved; a false warm silence (a node frozen 1.5 s) | R1 1 s and R2 0.5 s (f1-f5), R1 1 s (o1, o2), R4 1 s (m1, m2), R6 0.7 s (w1), R9; and test_relayfirst.py's RF2, RF3, RF6, RF7 read in the nodes' logs |
- **SC2** runs m2-numbers ten times (a timing test: a timing check counts after ten passes) and counts each rule's passes.
- **The long run** (M2's "24 h with no reset without a cause", a nightly 8 h first): `scenario.py scenarios\m2-numbers.jsonl
  --end 28800` holds its four untouched pairs 8 h; R9 over it (test_scenarios.py `--long`).
- **What the plan's numbers are against today's code (frank, read in the source before the first run):** a session goes
  QUIET when nothing came for 2 s and that held 1 s (`unhealthy_why`): about 3 s after a freeze. R6's 0.7 s will fail
  on v9.5k unless something else announces the silence: the first run is a baseline (plan 02.12: no change of mt-node is
  made from it before its report is registered; each miss is its own round).

## 12. The router-kind tool: `mt-node --router-kind` (v9.5k; INV-13, M9)
### 12.1 What it does
1. It needs two STUN servers on two addresses: `--stun HOST:PORT` and `--stun2 HOST:PORT` (with neither given, the node's
   defaults: Google's two). One missing, or `none`: it prints "the kind needs two STUN servers (--stun and --stun2): one
   answer cannot tell easy from hard" and exits 2. Both on one IP: "the two STUN servers share an address: a router that
   maps per destination address would look easy; give two servers on two addresses", exit 2 (the plan's trap: never "easy"
   from one answer).
2. One UDP socket (`--bind`, `--udp` as a node's; behind the emulation's homes through MTL_NATBOX); a binding request to
   each server, each with its own transaction id from the system's random source; sent again at 1 s and 2 s; answers
   taken only with their transaction id; 5 s at most.
3. It prints, and exits 0 (1 when an answer is missing: "no answer from the first (second) STUN server within 5 s: the
   kind is not known", never a guess):
```text
router-kind: mt-node v9.5k
seen: x.x.x.x:P1 from the first server, x.x.x.x:P2 from the second; this socket's port L
mapping: the same outside port for two destinations (easy)   |   another outside port for another destination (hard)
outside port kept: yes | no
translation: yes | none (this device's own address is public)
IPv6: a global address | none
a port opened by the router: not asked (it needs the owner's yes)
filtering: not measured (it needs a STUN server with a second address: RFC 5780's OTHER-ADDRESS; public servers rarely give one)
```
   with "the two outside addresses differ in IP too (the router has several public addresses)" when they do. Every public
   address is masked (x.x.x.x); the ports are shown. Nothing is kept, nothing is asked of the router (no UPnP, PCP or
   NAT-PMP: the founder's rule), no other packet is sent.
### 12.2 Failure cases
| Case | Done |
|---|---|
| one server, or `none` | exit 2 with its words (above) |
| both servers on one IP | exit 2 with its words |
| a name that does not resolve | "cannot resolve --stun2 NAME", exit 2 |
| no answer from one | exit 1, "the kind is not known" |
| an answer with another transaction id, or not a binding success | ignored (counted in its last line: `ignored N`) |
| the socket cannot be bound | "cannot bind udp PORT", exit 1 |
### 12.3 Its selftest (RK)
The verdict from made-up addresses (the same address for two: easy; another port: hard; another IP: hard, "differ in IP";
the port kept or not; no translation when the address is the socket's own); a crafted binding success read with its
transaction id, one with another id refused, a cut one refused, MAPPED-ADDRESS read when XOR-MAPPED-ADDRESS is absent; the
mask never shows an address; the refusals (one server, `none`, one IP).

## 13. Tests (written 18 Nov; run at the end, with the batch)
- **netsim.py --selfcheck** (no mt-node; a build check: it may run at once): 14 of 14.
- **scenario.py --check** on each file (a build check): CHECK ok.
- **test_scenarios.py BIN** (`('scenarios', ['test_scenarios.py', BIN], {}, 3600)` in run_list.py):
  - SC1 l22-200: every rule PASS (50 of 50 up within 10 s; the median first contact of the easy pairs within 0.5 s).
  - SC2 m2-numbers ten times: each rule's passes of 10 printed; SC2 passes when every rule passed 10 of 10.
  - SC3 l11-three, l26-sleep, l30-strict: each ALL PASS.
  - SC4 `--router-kind` in the eight kinds behind netsim with two STUN servers (127.0.0.1 and 127.0.0.2): easy for the six
    eim kinds, hard for adm and symmetric; the port kept for the five with pp (full-cone, restricted, port-restricted, r133,
    r133-hairpin), not for the other three; no public address in its output (the mask); and its refusals (one server; two
    servers on one IP). SKIP on a binary without `--router-kind` (its selftest has no RK line).
  - Ends "ALL PASS" when nothing failed (a SKIP is said, not failed).
- The first run is a baseline on the deployed version and on v9.5k: no change of mt-node is made from it before its report
  is read and registered.

## 14. Named shortcuts
- netsim carries no port mapping, no forged sources, no router restart (3.3: natbox.py's); no IPv6 home (fw6net.py's).
- The rate is one queue a direction (no fair queuing between a home's flows), a tail drop at queue_ms.
- A line's time is the runner's read time of a pipe: a line that waits in a pipe is late by that wait (the readers are
  threads that do nothing else; their lateness is in the runner's figure only as the ticker's).
- R9's 24 hours: a nightly 8 h first (`--long`), the 24 h after it.
- The router-kind tool does not measure filtering (RFC 5780 needs a server with a second address).
- netsim re-arms a socket's read after an ICMP error through asyncio's private `_loop_reading` (Python 3.11's Proactor
  stops reading otherwise); the reports are turned off first, so it should never be needed.

## 15. As built (18 Nov 2026: plan 02's round 02.12; nothing of it run but the build checks)
- NEW tools\mt-link\test\netsim.py (asyncio Proactor, `class Home` with natbox.py's mapping, filter, hairpin, q133, openers,
  broadcast and LAN as methods; `class Pipe` the line; the control port; the lateness; `--selfcheck` S1-S14).
  `netsim.py --selfcheck`: 14 of 14 ok (S7 50 ms delay arrived after 50.9-51.5 ms; S8 275 of 400 through a 30 % loss;
  S9 36-37 of 100 out of order with 20 ms jitter, none without; S10 50 of 50 in 0.52 s at 800 kbit/s, 20 through a
  200 ms queue; its packets' lateness 2.0 ms at most with the timer opt-out of 3.1, 15.9 ms without it).
- NEW tools\mt-link\test\scenario.py (the file's parser, templates and `--check`; the job object, the memory guard, the
  readers, the events, the probes and the echo server; the rules R0-R9 with VOID; timeline.json and timeline.txt;
  `--selfcheck` E1-E9: 9 of 9 ok after the cause windows' fix of 7.2). `--check` on the five files: CHECK ok (l22-200: 100
  homes, 200 nodes, 100 pairs, 205 events, 5 rules, ports 32000-35099); five bad files refused in their own words (a start
  of a running node, R4 without a probe, an unknown kind, a node in no pair, a port outside 30000-48999, R5 with no quit).
- NEW tools\mt-link\test\scenarios\l22-200.jsonl, m2-numbers.jsonl, l11-three.jsonl, l26-sleep.jsonl, l30-strict.jsonl.
- NEW tools\mt-link\test\test_scenarios.py (SC1-SC4; `--only`, `--runs`, `--long`); run_list.py's entry `scenarios` by
  tools\mt-link\patches\v95k-tests.py.
- mt-node v9.5k (tools\mt-link\patches\v95k-routerkind.py): `--router-kind`, the selftest's RK line;
  tools\mt-link\out\mt-node-v95k.exe, its selftest every line ok ("selftest: router kind RK ok (12: ...)").
- **Decisions (delegated, this round):** (1) netsim on asyncio's Proactor, not natbox's selectors (Python's select stops at
  512 sockets); (2) `probe`, an eleventh verb, and R4 reads it (an address change is invisible in the lines when no side
  goes QUIET); (3) a check is anchored at the last event before it, and R1-R3 at the pair's own later start (a "start at
  once" of 100 nodes takes about a second); (4) R9's two windows (7.2); (5) the router-kind tool matches an answer by its
  transaction id alone and refuses two servers on one IP.
- **Not built, named:** port mapping, forged sources and the router's restart in netsim (natbox.py's); IPv6 homes; the 24 h
  run (the 8 h `--long` first); the filtering kind in the tool; the Mac's package does not carry the directory's headers
  since v9.5b (found while reading pack-node-mac.ps1: plan 02.1's procedure needs them before a Mac gets v9.5b or later).
