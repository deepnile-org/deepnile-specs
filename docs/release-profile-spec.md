# DeepNile: the release profile and the child contract (round 381, 26 Nov 2026; written before the profile's file and its check; replaces the program's named shortcut SC-2)

## ملخص بالعربي
- **المشكلة:** المحرك (dn-engine) بيشغّل البرامج اللي تحته (mt-node وmt-block) من ملف مؤقت `--children` (الاختصار SC-2)،
  ومفيش ورقة واحدة بتقول كل برنامج بيتشغّل إزاي، بيقرا إيه، بيقف إزاي، وكل رقم خروج معناه إيه. وmt-block بيقرا 186
  مفتاح من البيئة وmt-node 52، منهم مفاتيح اختبار لازم عمرها ما توصل جهاز حد.
- **الحل:** ملف واحد موقّع مع كل إصدار، `profile.json`: لكل برنامج، المفاتيح اللي الجهاز الحقيقي بيشتغل بيها وقيمها،
  والمحرك بيحط دول بس ولا حاجة تانية (P-I14). ومعاه سكربت `check_profile.py` بيتأكد إن كل مفتاح في الملف موجود فعلاً
  في الكود، ومفيش ولا مفتاح اختبار.
- **الجرد:** كل مفتاح في الكود اتصنّف: في الملف، أو قيمته الافتراضية هي قيمة الإصدار، أو مستني حاجة تتبني، أو اختبار
  بس، أو داخلي، أو ميت. (القسم 6.)
- **هامش الذاكرة:** مقترح 3 جيجا فاضية دايماً قبل تشغيل أي جزء (القسم 7)، والقرار لصاحب المشروع.
- **الفروق:** 25 فرق بين الكود والمواصفات اتكتبوا زي ما هم من غير ما أحلّهم (القسم 3.7).
- **27 نوفمبر (الجولة 394):** نسخة الإصدار من mt-block ومكتباتها بتتبني إزاي اتكتب في update-trust-spec 4e، والجرد بقى
  بيعدّ كمان مفاتيح LLAMA_MT_* اللي مكتبة llama.dll بتاعة الإصدار بتقراها (القسم 4.7).
- **27 نوفمبر (الجولة 411، قرار 240):** مكتبات ggml بتاعة المعالج في الإصدار بقت بتتبني بـ clang (14 نوع بدل 9) ومعاها
  libomp.dll ورخصته بدل VCOMP140، بشرط إن سرعتها تتقاس الأول؛ mt-block.exe وllama.dll زي ما هم، ومفيش مفتاح اتغيّر (القسم 4.7).
- **27 نوفمبر (الجولة 412، قرار 241):** جزء NVIDIA في الإصدار بقى بيتبني بـ CUDA 12.9 لستة أجيال من الكروت (منهم 12.0،
  سلسلة 50)، ومعاه ملفات NVIDIA الثلاثة بتاعة 12.9 (القسم 4.7).
- **27 نوفمبر:** الطريقة القديمة للسؤال (رأس جديد لكل سؤال، SC-1) اتشالت من الملف، لأن المحرك بقى بيسأل عن طريق
  head-serve (القسم 3.4).

## 1. Scope and terms
- **In:** for every child the engine starts (mt-node, an mt-block member, an mt-block head as SC-1's one-shot until 27 Nov (3.4), and
  `mt-block head-serve`): how it is started, what it reads, how it says it is up, how it is stopped, every
  exit code and what the engine does about it, and its output; the profile's form, where it lives, how it is signed and
  checked; the audit of every switch the code reads; the memory guard's margin; the automatic check. **Not in:** the
  engine's code (the program's sessions build it from this); a switch's own meaning (its own spec); the llama.cpp copy's
  own switches beyond the two a member needs (difference D16).
- **The release's llama.cpp source (round 394, 4.7):** upstream 8bed7cf and tools\release\llama\llama-8bed7cf-r394.patch,
  515,818 bytes, SHA-256 9820b6fe340e138cb512369fc9605604e5e0cd6de638cf598dfce9455f872db5 (src\llama.cpp's work tree on 27 Nov
  12:58: 29 files), the source of section 6's llama.cpp rows. Since round 798 (2 Dec, open item E.14 (h)) the release's patch is
  tools\release\llama\llama-8bed7cf-r798.patch, 516,078 bytes, SHA-256 0b48c35b1da21ed3917316d7fa5f266faaa84323e966b01ae2eb0bc23156d395
  (src\llama.cpp's work tree on 2 Dec: round 394's 29 files with round 502's four lines in src/llama.cpp, D26); the profile's
  mt-block sources name it from the commit that holds it (tools\release\patches\r799-profile-unapplied.py, the manager's). Every
  row of section 6 reads at the same lines in both trees but LLAMA_MT_SETTINGS_FILE (the r798 patch's only). Since round 873 (3 Dec,
  decision 279 (4)) the release's patch is tools\release\llama\llama-8bed7cf-r913.patch, 527,367 bytes, SHA-256
  2d70d36b6cc1fa54fc5e8526ad9003c7c10606d9ee0ef2380f63ae893976e2f7: r798's with round 913's six files (src/llama-ext.h,
  src/llama-model.h, src/llama-model-loader.h, src/llama-model-loader.cpp, src/llama.cpp, src/llama-context.cpp: a head loads
  only its own layers by llama_mt_layers_for_next_model, an explicit call, no switch; 31 files, the two headers new in it; the
  others r798's bytes: experiments\r873-patch-compare.py), made by build-block.ps1 -Step patch from llama.cpp-mt-r913\src
  (src\llama.cpp's work tree copied with tools\mt-block\patches\r913-llama.py applied, a lab folder not in git); the profile's
  mt-block sources name it (tools\release\patches\r873-profile-block.py), and section 6's llama.cpp rows read in its tree: 38
  lines of 31 rows moved (36 in src/llama-context.cpp; LLAMA_MT_FUSED's and LLAMA_MT_SETTINGS_FILE's in src/llama.cpp;
  experiments\r873-lines.py), every other row at r798's lines. Since round 933 (3 Dec) the release's patch is
  tools\release\llama\llama-8bed7cf-r913b.patch, 538,313 bytes, SHA-256
  b131cc504f19de3f6ad1dcdba3935a6ca93dd88f901309a3ad7fff39dcb86bcc: r913's with round 913b's eleven files (src/llama-ext.h,
  src/llama-context.h, src/llama-context.cpp, src/llama-memory.h, src/llama-kv-cache.h, src/llama-memory-recurrent.h,
  src/llama-memory-hybrid.h, src/llama-kv-cache-iswa.h, src/llama-memory-hybrid-iswa.h, ggml/src/ggml-alloc.c,
  ggml/src/ggml-backend.cpp: a context's nextn rows from its creation by llama_mt_nextn_for_next_context, an explicit call, and
  the test hook llama_mt_context_buffers, in no public header; no switch: none of its lines reads the environment; 35 files, the
  four memory headers new in it; the others r913's bytes: experiments\r933-patch-compare.py), made by build-block.ps1 -Step patch
  from llama.cpp-mt-r913b\src (llama.cpp-mt-r913's source with tools\mt-block\patches\r913b-llama.py applied, a lab
  folder not in git); the profile's mt-block sources name it (tools\release\patches\r933-profile-block.py), and section 6's
  llama.cpp rows read in its tree (their lines carried by tools\release\cite_lines.py, C14).
- **The binaries this profile is for:** mt-node v9.6j (commit a50071d), mt-block v2.141 (round 378: head-serve; commit 5de4d57,
  built as llama.cpp-mt-r278b\mt-block-r378b.exe; head-serve's own cases HS1-HS16 16 of 16 on the CPU, f0981a0), and
  mt-card (not run by the engine: section 2). Round 382's update (26 Nov): mt-block v2.142 (commit 4fa9d3c: the
  offer's public, the node's control token, the user's text as plain text), MT_BLOCK_NODE_CTL and its token given to
  the member and the heads (N7, D19); the file:line of the rows it changed are v2.142's. Round 383's update (26 Nov):
  mt-block v2.143 (the member's state lines, exit 4 for a held door port, head-serve's open tail: N5, N2's mt-block
  half, N8). Round 380's update (26 Nov): mt-node v9.6k (commit c120712: N-R2, link-path-spec 22b, the members first and
  the public STUN server only a fallback; EV1's `fallback`), its `--stun` rows read again at c120712; mt-node's other
  file:line stay a50071d's. Round 384's update (26 Nov): mt-node v9.6l (commit 7a939ce: the offer's public, O-R1's
  mt-node half; exit 4 for a held port; the release keys as mt-block's; `--dir` a way to be reached; `testdrop` and
  `rebind` behind MTL_TEST; four switches removed: N1, N2's mt-node half, N3, N4, N6's mt-node rows), the rows it
  changed read at 7a939ce. Round 385's update (26 Nov): mt-node v9.6m (commit 2da1ed0: the friends' path, `--friends`,
  directory-spec 10.11; `{open}` widened). Round 386's update (27 Nov): mt-node v9.6n and mt-block v2.144 (commit b3edb44:
  `open-ports` on the control port, link-spec 15; the node's token read at each connection, block-layer-spec 8h). Round
  387's update (27 Nov): mt-node v9.6o (commit cf64854: link-path-spec 22c, the voices on the device's own address;
  no switch, option or exit changed; mt-node's file:line below stay the commits named). The
  rows round 385 changed read at 2da1ed0. Every file:line below is the code as
  read on 26 Nov 2026: mt-node.cpp at
  a50071d, mt-block.cpp at 5de4d57, tools\engine in the work tree (its uncommitted edits of 26 Nov included).
- **The final versions (round 985, 9 Dec):** mt-node v9.8ze and mt-block v2.246 (round 984's sources: one SHA-256 and one random source
  in tools\crypto, no byte of a frame changed), the versions section 6's Read-at lines and the profile's three `version`
  fields name; beside them, not children: mt-card r984, dir-emu v50j (a lab tool) and the engine 0.1.108 (the windows'
  frames unchanged). **How the profile cites a binary:** by its version line alone (4.1's `version`, checked at each start, RP-I5),
  never by a digest: a release's binaries are known by the signed `bin` targets made at the ceremony (4.3, program-spec
  97), and none exists yet. Round 984's builds (tools\mt-link\out\mt-node-v98ze.exe; mt-block-r984.exe and its form
  without the path to the ledger, mt-block-r984-nopay.exe) are lab builds:
  none is built by the release's call (update-trust-spec 4e), none carries a release key; their SHA-256 digests are in the
  round's result, not here, so that no lab digest is ever read as a release's. The profile stays release 0.0.0, unsigned.
- **Terms:** a *child* is a process the engine starts and watches (program-spec 1); a *switch* is an environment
  variable or a command-line option a child reads; the *profile* is `profile.json`; a *placeholder* is a `{name}` in a
  profile's value that the engine fills at each start (section 4.2); a *role* is one way a binary is started (mt-node's
  `node`; mt-block's `member`, `head`, `head-serve`).

## 2. What the engine starts, and what it does not
| Role | Binary | Kind | Started | One a | State |
|---|---|---|---|---|---|
| `node` | mt-node | server: watched, started again after an end | at every engine start, after the install check | device | ready |
| `member` | mt-block `member` | server | when the planner gives this device a part to serve (program-spec 7.3) | part served | ready |
| `head` | mt-block `head` | once: one question, never started again | at a question (SC-1, program-spec 6.3) | question | taken out of the profile on 27 Nov (P35 part 3, fb4328a: the engine 0.1.41 asks through head-serve; 3.4) |
| `head-serve` | mt-block `head-serve` | conversation: one conversation, never started again | at a conversation's first question | conversation | ready (round 378; HS1-HS16 16 of 16, f0981a0; HS-O1 to HS-O4 owed: tests-owed row 129) |

- **mt-card is not a child.** The engine compiles mt-card.h in for the owner's messages (dn_engine.cpp:34) and runs no
  mt-card process; mt-card's sources read no environment (mt-card.cpp and mt-card.h hold no `getenv`); it prints no
  version; program-spec 12.1 does not list it among a release's programs. The profile names it under `not_children`
  with that reason, and the check confirms that it reads no switch.
- **No other child.** `mt-block exam-verify` (the EXEV's check, decision 111) and `mt-block choose`/`layout` are commands
  of the lab today; none is started by the engine (named: exam-verify's place is the program's when exams run).

## 3. The child contract
### 3.1 Common to every child
- **The start (replacing SC-2).** The engine builds each child from the profile alone: the binary `{bin}/<binary>`, then
  `argv` (the role's words: mt-block's subcommand and its positional arguments), then `args` (options, in the profile's
  order), each placeholder filled (4.2). A value that fills to the empty string is left out, with its option; a flag
  (`"flag"`) is given only when its placeholder is true. No option or variable comes from anywhere else (P-I14).
- **The environment.** The child's environment is exactly: the profile's `base_env` for this system (the named system
  variables passed through from the engine's own environment, and PATH set to the profile's value), then the role's
  `env`, filled. Nothing else of the engine's environment reaches a child (RP-I1). *Today* the engine passes its whole
  environment (os_win.inc:292-294 gives CreateProcessW no environment block; os_linux.inc:246's execvp keeps `environ`)
  and its child has no environment of its own (dn_engine.cpp:261-278): difference D1.
- **Input and output.** Each child's standard error goes to its log, `<logs>\<role>-<day>.log` (dn_engine.cpp:546).
  Its standard output goes to a pipe the engine reads on a thread of its own, line by line (runner-spec 12's recorder's
  rule: a child never blocks on a full pipe): every line is written to the child's log, and the lines of the child's
  machine form (mt-node's `EV1 `, head-serve's JSON events) are also taken as events. head-serve's standard input is a
  pipe the engine writes; every other child's is the null device. *Today* every child gets the null device for its input
  and its log file for its output (os_win.inc:275-287; os_linux.inc:231): difference D8.
- **The tie.** A child is in the engine's job object (Windows: os_win.inc:300-310) or under its guard (Linux:
  os_linux.inc:215-276), so none outlives the engine by more than 2 s (P-I10, runner-spec 3). Unchanged.
- **The stop.** `stop.signal` `break`: Ctrl+Break to the child's own group on Windows (os_win.inc:322), SIGTERM to its
  group elsewhere (os_linux.inc:317); then `stop.wait_s` (10 s, runner-spec 6, dn_engine.cpp:561); then killed, the
  whole group (os_win.inc:323, os_linux.inc:318). A child with `stop.ops` is first asked by its own channel (head-serve's
  `close`; mt-node's `quit`), the signal only if it is still there after `stop.wait_s`.
- **When the engine asked the stop,** any exit code is a clean stop (STOPPED). The `exits` map says what an exit the
  engine did not ask for means (3.6).
- **The keys.** The engine makes the device key before any child (dn_engine.cpp:1997, `make_device_key`) in its
  protected form (dn_engine.cpp:309-321) and never starts mt-node or a member or a head before it exists: mt-node given a
  missing `--device-key` file makes a plain one (`dk_read` with make true: mt-node.cpp:4903-4911, 9133).

### 3.2 mt-node (role `node`; v9.6p)
- **Started as** `mt-node --udp {udp_port} --ctl {ctl} --ctl-token {ctl_token_file} --device-key ... ` with the 25
  options of the profile (mt-node's option loop: mt-node.cpp:8803-9110; an option it does not know: exit 2 at 9110).
- **It reads:** its options; the key file (`--device-key`, the protected forms by mt-id.h: link-security-spec 9d-9e);
  `--ctl-token`'s file once at the start (link-spec 11; mt-node.cpp:9279-9287); the offer file (`--offer`, read only; since v9.6l its `public` too, by its bytes every 0.5 s: directory-spec 10.10); the friends file (`--friends`, read only, since v9.6m: mt-block's rule, its time and size looked at every 0.5 s: directory-spec 10.11);
  its folders (`--dir`, `--dir-own`, `--dir-cards`, `--dir-evidence`), mt-block's trust file (`--dir-trust`, read
  only), the minimum-version statement's file (`--minver`, every 60 s), the update metadata (`--update-dir`); the card it
  dials with (`--card`, read again at every dial). Environment: no release switch (every MTL_* and MTD_* is a test switch
  or left at its default: section 6); since v9.6l the release keys from release-keys.txt beside the program, else the
  built-in list (update-trust-spec 3d; D14 closed), and the statement's file every 60 s whatever the sessions.
- **Up:** the control port answers. The check is `ctl-status {ctl}`: a connection, `auth <token>` and `status` lines,
  an answer within 2 s (link-spec 11: with a token the first line must be the token's, or the connection closes with
  nothing done). `EV1 start` is not "up": it is said at mt-node.cpp:9128, before the key, the folders, the sockets and the
  control port (9133-9289). A plain TCP connect, today's only check kind (dn_engine.cpp:635-640), proves a listening
  socket only (the system accepts into its queue while the loop is stuck) and costs a `late=` entry: difference D3.
- **Stopped by** `quit` on the control port (after `auth`; mt-node.cpp:7722) or the break signal (on_ctrl sets g_quit,
  mt-node.cpp:1206; SIGTERM: 1208): the directory's goodbye from every held core, BYE to every partner twice, the
  partners and the meter saved, `EV1 stop`, exit 0 (mt-node.cpp:9447-9460). 10 s, then killed.
- **Exit codes (read in main, mt-node.cpp:8784-9460):** 0 a clean stop (`quit`, Ctrl+Break, SIGTERM); 1 a start that
  failed: a key file unreadable (9133), the directory's folder held by another node (9191), its sequence file damaged
  (9192), the UDP port's bind with another error (9208), the control port's listen with another error (9289), no peer
  and no way to be reached (9161; since v9.6l `--dir` is one way: D15 closed); 2 its
  options refused: an unknown option (9110), no `--udp` (9123), a bad `--ctl-token` file, a non-loopback `--ctl` or
  `--status-tcp` with a token (9283-9287), options that do not go together (9112-9189), a path Windows cannot carry
  (8786, link-spec 10); 4 since v9.6l: a port the engine named that cannot be had, the first UDP socket's bind or the
  control port's bind or listen in use or refused (link-spec 13; mt-node.cpp:9808, 9901 at 7a939ce). Up to v9.6k a held
  port and a damaged file were one code (difference D5, closed for mt-node).
- **Its output:** for people, its log lines (tlog); for the engine, `EV1 {...}` lines on standard output, one a change,
  flushed (link-spec 12: start, partner, path, mapped, relay, meter, owner, fallback (v9.6k), stop; EV-I1 to EV-I4). The engine never
  parses a line for people (N-R4).
- **Commands the engine sends** (each connection: `auth <token>` then one command; link-spec 11): `status`, `dir status`,
  `dir own`, `dir owner pair-ask|revoke|succeed|status`, `dial <card> <port>`, `meter`, `quit` (mt-node.cpp:7691-7722);
  since v9.6n `open-ports <list>` (link-spec 15: the members' doors replaced with no restart, `ok N` or `err <why>` with
  nothing changed; every stranger's stream to a door no longer listed closed at once, so a door is taken out only after
  its member has exited; b3edb44).
  The control's test commands `testdrop` and `rebind` answer only with MTL_TEST since v9.6l, `?` without it, as `debug`
  does (link-spec 14; mt-node.cpp:8184 at 7a939ce; D20 closed). Since v9.6r (round 430; link-spec 16 (c), TEST-I2) a node
  started with the token answers only the program's commands (`status`, `quit`, `meter`, `open-ports`, `dir ...`, `dial`,
  `undial`, `dials`, `expect`) without MTL_TEST; the lab's (`shape`, `shape-peer`, `set`, `timer`, `peer`, `seek`, `drop`,
  `repunch`, `hint`, `relay`, `log`, `peerlog`, `srelays`, `gb`) are answered `?` (the CTL line's `not_program=`). Before exit
  4 the node writes EV1 `{"ev":"stop","why":"port_held","which":"udp"|"control"}` (16 (f)): the machine form of which port.

### 3.3 An mt-block member (role `member`; v2.141, v2.142 since round 382, v2.144 since round 386, v2.145 since round 389, v2.146 since round 393)
- **Started as** `mt-block member {part_file} {first} {port} {end}` (main: mt-block.cpp:13094-13108; run_member at 4918)
  with its profile's twelve variables: MT_BLOCK_KEY_FILE, MT_BLOCK_OFFER, MT_BLOCK_FRIENDS, MT_BLOCK_NODE_CTL,
  MT_BLOCK_NODE_CTL_TOKEN, MT_BLOCK_MINVER, MT_BLOCK_CARD_OUT, MT_BLOCK_NGL, MT_BLOCK_RS, LLAMA_MT_PART,
  LLAMA_MT_PART_LAYERS, MT_BLOCK_EVENTS (section 6 says why each; the two node variables since round 382, MT_BLOCK_EVENTS
  since round 383, MT_BLOCK_FRIENDS since the engine's friends file, e1fe204). Since round P146 (program-spec 146)
  also MT_BLOCK_OWN_KEYS, on a computer that has an owner: block-layer-spec 8s's file of the owner's other
  computers' keys. Since round P148 (program-spec 157) also MT_BLOCK_KEY_AGES: the file its node writes of the days
  each key was seen (directory-spec 10.16), read only; MT_BLOCK_NEWCOMERS is not given, so no age decides anything yet.
- **It reads:** the part file (read, never mapped: decision 200, P-I22; mt-block.cpp:214-215); the key file; the offer
  file at the start and every 2 s (member-offer-spec 12; mt-block.cpp:4926-4943); the statement file; the release keys
  (release-keys.txt beside it, update-trust-spec 3d); `<key file>.served` and `<key file>.proof` beside the key
  (4931-4933, 2922); the card's register in the system's temporary folder (plan 07.13).
- **Up:** its door answers: `tcp 127.0.0.1:{port}`. The door is bound only after the model's load, the own test and the
  rows table (listen at mt-block.cpp:5097; the load from 4981, the own test to 5004, the rows table 5022-5024), so
  `start_s` must cover the whole load: 120 s (runner-spec 11) until the start time is computed from the part's size
  (proposal E7). runner-spec 11 says the door "answers at once (I20)": difference D4. "MEMBER ready: ..." (5102) is a
  line for people.
- **Stopped by** the break signal (SetConsoleCtrlHandler, mt-block.cpp:5088; SIGTERM 5090): "MEMBER closing", every
  session's queue flushed for at most 2 s, every session told goodbye, exit 0 (member_polite_exit, 3878-3885). 10 s.
- **Exit codes (run_member, mt-block.cpp:4918-5121; main):** 0 a clean stop; 1 a start that failed: the model's load
  (4981), the block's end out of range (4985), the part refused (4994), the block's identity (4999), the own test's fault
  (5004), the key file (5061), no random bytes (5062), the door's port (5097); 2 refused before anything was read: a
  path Windows cannot carry (13096, block-layer-spec 8g) or a usage error (13109); 3 the share does not fit now (5010,
  5013) or the card's register is full (5029): a refusal (F10); 7 its backends cannot wipe (5074; decision 131). The
  held port was exit 1 like any failed start (D5); since v2.143 it is exit 4 (block-layer-spec 8i), `refused` (F09).
- **Its output:** lines for people (MEMBER, PLACES, LINE, PAGING, CARD, KEEP_WARM); since v2.143, with
  MT_BLOCK_EVENTS=1, its EV1 state lines beside them (block-layer-spec 8j, N5: start, ready, places, session, paging,
  give_way, keep_warm, public, stop_now, stop; EVM-I1 to EVM-I5).
- **Its own guards** (not the engine's): the fit on the card (member_fits: the file's share + 0.8 GB,
  mt-block.cpp:160-170); TIGHT under 2 GB of free RAM (3014); LOW under 2 GB + two places' cost (3065); the paging watch
  (member-offer-spec 14b). The engine's guard (7.3, section 7) comes before its start.
- **Its own device's head (since v2.145, round 389; member-offer-spec 19):** a head that proves this device's key (head-serve
  runs with the same MT_BLOCK_KEY_FILE) is served past the offer's `places` (0 too), a lowering and `stop_now`, in a free place
  of its context or, with none, in the place of the newest session of another head, ended by PREEMPTED; its places are never
  counted as the network's. So `stop_now` and a lowered `places` never refuse the owner's own question (program-spec 56's
  LA-R2). Its card (`{card_out}`, 4.2) is written only when the value is not empty (LA-R1).

### 3.4 An mt-block head, the one-shot (role `head`; SC-1; taken out on 27 Nov)
- **Taken out:** SC-1's one-shot head is taken out of the profile (27 Nov, P35 part 3, commit fb4328a): the engine 0.1.41 asks through
  head-serve's client (program-spec 52 part 3: ask.quote, ask.send, ask.stop, ask.watch) and starts no `mt-block head`.
  Its four switches of its own (MT_BLOCK_FLUSH, MT_BLOCK_PROMPT_FILE, MT_BLOCK_LAYOUT, MT_BLOCK_CUTS) are class T in
  section 6 since (the lab's suite runs `mt-block head`); the role's name stays in the closed list of roles (the
  engine's profile.inc and check_profile.py), so a lab profile may still carry one. D9, D10 and D18 went with it. The
  bullets below are the record of what the role was.
- **Started as** `mt-block head {model} {split} {n_gen} {out_file} {ports}` (main: mt-block.cpp:13108; run_head at
  7689) with its profile's fifteen variables (the node's two since round 382); the conversation is written whole as its prompt (MT_BLOCK_PROMPT_FILE),
  SC-1's named cost.
- **It reads:** the model file (its part file with a layout), the prompt file, the key file, the statement file,
  models.status (directory-spec 12b), the trust file and its evidence, the evidence folder; it writes the out file
  (HEAD, the events, END, WORDS, TEXT) and the status file (block-layer-spec 9b).
- **Up:** none (`check` none); its first status line `WRITING` says the conversation started.
- **Stopped:** it ends by itself when its answer ends. It has no break handler of its own (SetConsoleCtrlHandler is
  only in run_member: mt-block.cpp:5088), so the break signal ends it at once with the system's code: no BYE to its
  members, no zeroing of its own (D10). SC-1 has no stop of an answer; `ask.stop` kills it (named).
- **Exit codes:** 0 the answer ended (its out file says how); 1 a refusal or a failure (about 50 places in run_head,
  each with its line on the error stream); 2 a usage error or a path (main); 6 the model is not available
  (models.status NOT_AVAILABLE, fresh: mt-block.cpp:7821; F16). A head is never started again by the supervisor; the
  engine's own rules decide a retry (program-spec 9).
- **Its output:** the out file, flushed at each line with MT_BLOCK_FLUSH; the status file's JSON lines (9b: WRITING,
  PAUSED, RESUMED, ENDED, REFUSED).
- **Privacy, named (D18):** the prompt file holds the conversation's text in plain while the head reads it, and the out
  file holds the answer (its TEXT line). Both are written in `{data}/run` (this user's only) and removed by the engine
  when the head ends; still a plain copy on disk, against section 13's sealed history (HI7) and P-I37. SC-1 carries
  nothing shown to people (program-spec 6.3); head-serve's log holds no words (HS-I8).

### 3.5 mt-block head-serve (role `head-serve`; round 378, block-layer-spec 7z; adopted by program-spec 6.3 on 26 Nov)
- **Started as** `mt-block head-serve {log_file}` (main: mt-block.cpp:13107; run_head_serve at 11043), its standard
  input and output pipes; its environment the profile's eleven variables (the node's two since round 382; since round 450 also MT_BLOCK_CARDS and MT_BLOCK_FRIENDS, read for an open with `choose`: block-layer-spec 7z, HS-O1); what the conversation chooses (model, split,
  layout, cuts, reach, members, resume) comes in its `open` (7z). head-serve sets MT_BLOCK_LAYOUT and MT_BLOCK_CUTS
  itself from `open` and removes MT_BLOCK_TIER (mt-block.cpp:11060-11062). Since round P148 (program-spec 157) also
  MT_BLOCK_PROVEN_FILE: its own file, in the data folder, of the keys whose proofs it checked, kept across its runs.
- **Refused at its start** (one `end` failed `start`, exit 1; serve_refusal, mt-block.cpp:11029-11042): MT_BLOCK_TURNS_FILE,
  MT_BLOCK_PROMPT_FILE, MT_BLOCK_PREFIX_FILE, MT_BLOCK_TURN_GAP_MS, MT_BLOCK_JOURNAL, MT_BLOCK_RESUME other than 0,
  MT_BLOCK_WRITER, MT_BLOCK_PIPE 2 or more, MT_BLOCK_FORCE, MT_BLOCK_EXAM above 0. The profile gives none of them.
- **MT_BLOCK_EXAM is 0:** a named gap: closed before any device outside the lab serves real conversations (INV-13).
  Served conversations draw no exams yet (HS-O3). The program's session took it on that condition (the manager, 26 Nov).
- **Up:** `{"ev":"ready","version":...}` after the model's load and its warm-up (7z); `version` must begin with the
  profile's (RP-I5).
- **Stopped by** `{"op":"stop"}` (an answer) and `{"op":"close"}` or its input's end (the conversation): exit 0 within
  2 s (7z; HS5, HS7 on the stand-in); the break signal only after `stop.wait_s`.
- **Exit codes:** 0 after `close` or its input's end; 1 a refusal or a failure at its start (11045, 11049); else
  run_head's: 0, 1, 6 (7z). Its last event `end` with a `code` says why (closed, context, not_available, no_chain, lost,
  start, internal).
- **Its output:** the events of 7z, one JSON object a line, on its standard output; everything else on its standard
  error (HS-I1).
- **A difference (D11), closed:** `open` carried no tail, so the model's tail came from MT_BLOCK_TAIL in the
  environment (`{tail}`). Since v2.143 `open` carries it, and since the engine 0.1.41 (P35 part 3) the engine's open
  does (ask.inc); MT_BLOCK_TAIL is the code's fallback, given by no profile since 27 Nov (section 6: R).
- **The open's `tagkey` (v2.205, round 783; block-layer-spec 7z, hs-o3-design 8.1):** 64 lower-case hex (its 32 bytes) or
  null; anything else refused `bad_field` `tagkey` (mt-serve.h:296); kept in RAM only and wiped at the conversation's end,
  never in a line or a file (HS-I8). It is the engine's to send in every open, derived from its history key (hs-o3-design
  11.4, the program session's list), not the profile's: no variable, no placeholder, no audit row. With
  MT_BLOCK_EXAM_FIGURES set and no tagkey, head-serve says so once on its standard error and makes no tags (round 783).
- **Its decoy gate's offer and his figures (round 851, after the program session's word; hs-o3-design 8.3, 11.4):** its entry
  gains MT_BLOCK_OFFER `{data}/keys/device.key.offer` (read only, by the decoy's gate: its stop_why, hs-o3-design 3.4 (3); no
  key file's .offer default in head-serve) and MT_BLOCK_EXAM_FIGURES `{data}/D/exam-figures.txt` (his figures, counts only,
  read before `ready` and written at the process's end through a temporary file: block-layer-spec 8q HS3.3c3b1, FIG-I10;
  `{data}/D` exists, as for MT_BLOCK_MINVER). The engine collects nothing of that file in a problem report (hs-o3-design
  8.5) and runs one head-serve at a time (AS-E2: one writer).

### 3.6 The states, and what the engine does at each exit
The engine keeps program-spec 6.4's states; the code's names today are WAITING, STARTING, UP, STOPPING, BACKOFF,
REFUSED, REFUSED_STOPPED, CRASH_LOOP, STOPPED (dn_engine.cpp:252-258; D24 maps them). The profile's `exits` map, for an
exit the engine did not ask for, names one action of a closed list:

| Action | What the engine does | Today (dn_engine.cpp) |
|---|---|---|
| `again` | started again after 5.2's wait (1, 2, 4 ... 60 s); counted for the crash loop (5 starts in 10 minutes: 30 minutes stopped, DEGRADED, F08) | as written (591-603) |
| `refused` | REFUSED: not counted; started again after 60 s (runner-spec 11; F10) | as written for `exit_ok` codes (584-590) |
| `repair` | runner-spec 11b: the install check once (300 s at most), then started again at once; a second within 10 minutes: STOPPED until the engine's next start (NOWIPE, F11) | exit 7 is REFUSED_STOPPED at once, no repair, no "repair" field (578-583, 664-692): D2 |
| `stop` | REFUSED_STOPPED until the engine's next start; DEGRADED names the child (the binary refused its own start: a profile or a path it cannot carry) | not built (an exit 2 is `again` today, then a crash loop) |
| `end` | a once or conversation child's normal end: nothing restarted | not built (every child is a server: D9) |
| `end-failed` | the head's question failed; the engine's words for its case | not built |
| `end-unavailable` | F16: the model is not available | not built |

| Role | 0 | 1 | 2 | 3 | 4 | 6 | 7 | other |
|---|---|---|---|---|---|---|---|---|
| `node` | again | again | stop | | refused (a held port, F09: v9.6l; a new port drawn: 4.2) | | | again |
| `member` | again | again | stop | refused | refused (a held door port, F09: v2.143) | | repair | again |
| `head-serve` | end | end-failed | stop | | | end-unavailable | | end-failed |

(The one-shot `head` role's row, the same as head-serve's, left with SC-1 on 27 Nov: 3.4.) A member's or a node's unasked exit 0 (another program's signal) is `again`. A hard kill's code (1 on Windows by
TerminateJobObject; 128 + the signal elsewhere) is `other`.

### 3.7 Differences between the code and the specs (listed, not resolved)
Status (26 Nov 15:25): D1, D3 and D8 are closed for the node role by the program's round P35, part 1 (commit 1595954,
program-spec 52: the child's environment from the profile alone, `ctl-status` in place of the TCP connect, EV1 read
from a pipe), as the program session reports it; for the member and head roles they wait for P35's parts 2 and 3.

- **D1** P-I14 (program-spec 6.2, 19): "the engine sets exactly those and no other". The engine passes its whole
  environment to every child (os_win.inc:292-294; os_linux.inc:246) and its Child has no environment
  (dn_engine.cpp:261-278). Any MT_BLOCK_TEST_* in the user's own environment reaches the children today.
- **D2** runner-spec 11b and program-spec 5.2 and 6.4: exit 7 runs the repair once. The engine stops the child at once
  (dn_engine.cpp:578-583) and its children's file has no "repair" (664-692).
- **D3** program-spec 6.1 "it is up: the control port answers": the engine's only check is a TCP connect
  (dn_engine.cpp:635-640), which a stuck loop's listening socket still accepts; mt-node (since v9.6j) closes such a silent
  connection after 2 s and counts it `late=` (link-spec 11).
- **D4** runner-spec 11: a member's "door answers at once (I20), so a tcp check never waits for the model". The door is
  bound after the load, the own test and the rows table (mt-block.cpp:5097).
- **D5** program-spec 6.2 lists exits 0, 1, 3, 7: the code also has 2 (a path or usage: mt-block.cpp:13096, 13109) and
  a port held by another program is exit 1 like any failed start (mt-block.cpp:5097; mt-node.cpp:9208, 9289), so F09
  ("another program is using port {port}") cannot be told from the exit code. Closed in both: mt-block v2.143 (round 383,
  its door) and mt-node v9.6l (round 384, 7a939ce: the first UDP socket and the control port).
- **D6** program-spec 6.1's row "its protected form: `--protect-keys`": `--protect-keys` is a one-shot conversion that
  exits (mt-node.cpp:8812-8845); the engine writes the protected form itself (dn_engine.cpp:309-321) and `--device-key`
  reads it.
- **D7** program-spec 1: "the engine: the only process that reads a key". mt-node (mt-node.cpp:9133, 9194) and mt-block
  (mt-block.cpp:5060, 7947) read the device key's file themselves, as 6.1 and 6.2 give them; P-I1 (no key crosses the
  channel) holds, the term does not.
- **D8** program-spec 6.1 "the engine reads ... the status lines" and 7z's pipes: the engine gives every child the null
  device for its input and a file for its output (os_win.inc:275-287; os_linux.inc:231): EV1 lines are not read as they
  come and head-serve cannot run under the engine as it is.
- **D9** a head (SC-1) is one question: the supervisor starts every child again after any end (dn_engine.cpp:599-603). Gone with SC-1
  (27 Nov, 3.4): a question is head-serve's `ask.send` (program-spec 52 part 3).
- **D10** SC-1's head has no break handler (only run_member sets one: mt-block.cpp:5088): a stop kills it with no BYE
  and no zeroing of its own. Gone with SC-1 (27 Nov, 3.4).
- **D11** head-serve's `open` (7z) has no tail; MT_BLOCK_TAIL comes from the environment (mt-block.cpp:7704-7720).
  Closed in mt-block by round 383 (v2.143: open's `tail`, MT_BLOCK_TAIL the fallback); the engine's open is to carry it.
  Closed on 27 Nov: the engine 0.1.41's open carries it (P35 part 3), and the profile gives no MT_BLOCK_TAIL.
- **D12** program-spec 6.1 "commands: dial, dir status, dir own, dir owner ..., quit (c)": confirmed in control()
  (mt-node.cpp:7691-7722), with `meter`, `srelays`, `dials`, `undial`, `expect`, `relay`, `hint`, `rebind`, `testdrop`
  besides. Since v9.6r (round 430, TEST-I2): with the token `srelays`, `relay`, `hint` and the lab's other commands answer `?`
  without MTL_TEST; `meter`, `dials`, `undial` and `expect` are the program's and answer.
- **D13** program-spec 3 and 6.1: `--update-dir <data>/tuf` and `releases/<version>/release-keys.txt`. The engine's
  metadata folder is `<data>\updates\metadata` (update.inc:23-24; program-spec 42.1) and it writes release-keys.txt beside
  its own program (update.inc:102; 42.3). The profile follows the code. Since dn-engine 0.1.86 (round P98, program-spec
  98.5, MB-I4) the engine writes it to `<data>/updates/release-keys.txt`, never into a program folder, and the profile
  names it to mt-block (MT_BLOCK_RELEASE_KEYS) and mt-node (MTL_RELEASE_KEYS), class P (p98-profile-unapplied.py).
- **D14** update-trust-spec 3d: "mt-block and mt-node take a minimum-version statement signed by a key of that file".
  mt-node reads only MTL_RELEASE_KEY, else MT_BLOCK_RELEASE_KEY (mt-node.cpp:1269), the lab's and the tests' switches:
  no release-keys.txt, no built-in list (3d itself: "mt-node's list ... not built here"). A shipped mt-node takes no
  statement; decision 93's minimum rests on mt-block's alone. Closed in mt-node v9.6l (round 384, 7a939ce): the switch,
  else MTL_RELEASE_KEYS or release-keys.txt beside the program, else the built-in list (MT_RELEASE_KEYS_BUILTIN, written
  by the release's build as mt-block's).
- **D15** a device whose owner turned relaying off and that serves no one is refused by mt-node at its start
  (mt-node.cpp:9161, exit 1 "no peer in") unless `--card` is given; the profile gives it. Closed in mt-node v9.6l (round
  384, 7a939ce; link-spec 13, REACH-I1): `--dir` is a way to be reached.
- **D16** program-spec 6.2: "mt-block.cpp reads 192 distinct MT_BLOCK_* names and mt-node.cpp 44 MTL_*". Read by a
  `getenv` on 26 Nov: mt-block v2.140 185, v2.141 186 (192 counted names in comments: MT_BLOCK_REPRO is a build define,
  MT_BLOCK_WARM and MT_BLOCK_RS_AUTO are retired; MT_BLOCK_VERSION and MT_BLOCK_PV are constants); mt-node 47 MTL_*, 11
  MTD_TEST_* and MT_BLOCK_RELEASE_KEY (v9.6l: 41 MTL_*, four removed and MTL_RELEASE_KEYS new; v9.6m: 42, MTL_TEST_FR_HELLO_S new; v9.6p: 43, MTL_TEST_FR_LIFE_SCALE new; v9.6q: 46, MTL_TEST_GB_AGE_S, MTL_TEST_GB_SESS_MAX and MTL_TEST_GB_WITHHOLD new, and MTD_TEST_REACHABLE; v9.6w: 47, MTL_TEST_BS_ANY_SEEN new, and MTD_TEST_VIEW_CAP, MTD_TEST_ACK_DELAY_MS and MTD_TEST_ANSWER_CAP_S; v9.8a: MTL_PAKE_LIFE_S new, round 857); both read DN_TEST_SECRET_LIB through mt-id.h. mt-block's llama.cpp copy reads about
  100 LLAMA_MT_* of its own (src\mt-current) and some upstream LLAMA_* and GGML_*: not audited here but for the two a
  member needs; the clean environment (RP-I1) keeps every other one unset. Since round 394 (4.7) every LLAMA_MT_* the
  release's libraries read is audited, read in the release's patch file; upstream's own LLAMA_* and GGML_* still are not.
- **D17** runner-spec 11's member entry gives no LLAMA_MT_PART and no LLAMA_MT_PART_LAYERS; every part-file member the
  suite starts has them (tools\mt-block\suite\run_suite.py, class Member; release_check.py). NOT VERIFIED that a
  part-file member starts without them; the profile gives them.
- **D18** SC-1's prompt and out files: the conversation in plain on disk (3.4). Gone with SC-1 (27 Nov): head-serve
  takes the conversation on its input pipe, and its log holds no words (HS-I8).
- **D19** with mt-node's `--ctl-token`, mt-block v2.141 cannot speak to its node: MT_BLOCK_NODE_CTL has no token
  (mt-block.cpp:2621-2640): the member's meter falls back to its own count (said once: 3041-3046), the head's region
  step (9477) and its load-ask at a pause (9752) fail. Closed: round 382 added MT_BLOCK_NODE_CTL_TOKEN (v2.142,
  4fa9d3c) and the profile gives both to the member and the heads.
- **D20** mt-node's `testdrop` and `rebind` commands are not gated by MTL_TEST (mt-node.cpp:7723, 7696). Closed in
  mt-node v9.6l (round 384, 7a939ce; link-spec 14, TEST-I1): both answer `?` without MTL_TEST.
- **D21** program-spec 17 names a public address server as N-R2's fallback, but not the four public BitTorrent DHT
  servers mt-node asks at each start (its default --dht-boot, mt-node.cpp:3137) nor the public DHT itself, which learn
  the device's address too.
- **D22** program-spec 42.1: a release's target for a system is one file, the MSI; 5.3 and update-trust-spec 4f check the
  release's files one by one against signed targets. Where profile.json's own hash comes from is therefore open: 4.3
  proposes its own target.
- **D23** the profile's file is named in program-spec 3's table nowhere; `D/` gains `own/`, `cards/`, `evidence/`,
  `trust.txt`, `minver.txt`, `day.card`, `models.status`, and `run/` gains `ctl-token` and the heads' files (4.2).
- **D24** program-spec 6.4's states (STARTING, UP, HUNG, EXITED(code), REFUSED(code), STOPPED(why)) and the code's
  (dn_engine.cpp:252-258): HUNG is a log line then STOPPING with a restart (632); EXITED is BACKOFF; REFUSED_STOPPED is
  STOPPED(exit 7); CRASH_LOOP is STOPPED(a crash loop) for 30 minutes.
- **D25** runner-spec 11's member `start_s` 120 s and program-spec 5.2's "health every 5 s after a child's start time":
  a member whose load from a slow disk passes 120 s + 15 s is taken as hung and started again, its load lost each time
  (named; proposal E7).
- **D26 (round 394) llama.dll's settings file beside the model: a way around RP-I1.** The release's llama.dll, at every
  model load from a path (llama_model_load_from_file_impl, llama.cpp/src/llama.cpp:453 in round 394's patched tree; the call at 457
  in r798's, 465 in r913's), reads
  `<model file>.mt` when it exists and sets in its own process every `LLAMA_MT_*=value` line of it that the environment
  does not set already (llama_mt_apply_settings_file, src/llama.cpp:382-423 in round 394's tree, 387-432 in r913's; the lab's chat uses it: chat\settings\*.mt).
  So a file beside a member's part file, or beside head-serve's model, sets any switch of section 6's llama.cpp rows, the T
  ones too, past the profile's environment (P-I14, RP-I1, RP-I2). Not closed by the install check (update-trust-spec 4f
  moves aside only ggml*/llama* libraries). Proposed: (a) the copy's next patch makes the read a lab switch's (off in a
  release), and the release's patch file is made again under a new round's name; or (b) the engine and the install check
  move aside any `*.mt` beside a model or part file (the engine's side). Until one: named; the model room holds files the
  release fetched and checked, so the door needs a file someone placed by hand. Round 796: (a) is the route (round 502:
  tools\mt-block\patches\r502-llama-unapplied.py, the read only under LLAMA_MT_SETTINGS_FILE=1, not applied yet); the
  release's real build now refuses a llama patch whose read is open (update-trust-spec 4e "The release's real build in one
  call": repro-check.ps1 -Release, RB-I20; today's llama-8bed7cf-r394.patch is open), so r502 applied to src\llama.cpp
  with the lab's chat scripts' line, its load test passed, and a new release patch made (build-block.ps1 -Step patch) and
  committed come before the release's build.
  Closed in rounds 798-799 (2 Dec, the release lane's helper): r502 applied to src\llama.cpp (the read at src/llama.cpp:382-427 of
  the patched tree, its switch at 383, the call at 457), the lab's chat scripts' line LLAMA_MT_SETTINGS_FILE=1 after
  Install-MtSettings (tools\release\patches\r798-chat.py; the live build's llama.dll does not hold the name, so today's chat
  changes in nothing), the copy's llama.dll built in llama.cpp-mt-r798 and its load test (round 798: a .mt line unset without
  the switch and with =0, set with =1, a value the environment holds kept); the release's patch llama-8bed7cf-r798.patch made by
  build-block.ps1 -Step patch, round 394's and those four lines alone (experiments\r798-patch-compare.py), and repro-check.ps1
  says `D26: closed (a lab switch's)` for it. The switch is a T row of section 6 (never in a profile: C5), so the clean
  environment keeps it unset and a file beside a released model is read by nobody. Left: the commit that holds the patch, then
  tests owed 281 and 280. The release sets built before (tools\release\out\mt-block-r394 to -r579cb) keep the open read: none
  is a release.

## 4. The profile's form
### 4.1 The file
One JSON object (RFC 8259), UTF-8, at most 256 KiB, no key twice in an object. Its fields:

| Field | What |
|---|---|
| `form` | `"deepnile-release-profile"` |
| `form_version` | `1`. A field added later is ignored by an older engine; a field that changes meaning raises it |
| `release` | the release's version, `MAJOR.MINOR.PATCH`; `"0.0.0"`: made before any release (the lab's) |
| `made` | the day, `YYYY-MM-DD` |
| `spec` | this file's path in the source |
| `guard_margin_mb` | the memory guard's margin (section 7), an integer, 1024 to 65536 |
| `notes` | words for people; never read by the engine (any object may carry `note` or `notes`) |
| `base_env` | for `windows`, `linux`, `macos`: `pass` (names passed through from the engine's own environment when set) and `set` (names set to a value: PATH) |
| `children` | one object a role (below) |
| `not_children` | programs of the release that the engine does not start, each `{"name","why","sources"}` |

A child:

| Field | What |
|---|---|
| `name`, `role` | its name; `node`, `member`, `head` or `head-serve` |
| `program`, `binary` | `mt-node` or `mt-block`; the file under `{bin}` for `windows`, `linux`, `macos` |
| `version` | the binary's own version line, as its source's constant begins (`mt-node v9.6j`, `mt-block v2.141`) |
| `sources` | the files of the source whose switches it reads (the check's input); since round 985 every file its sources include, directly or through another, that reads the environment (C15, RP-I13): mt-block's entries name mt-draw.h, mt-wc.h and mt-inlog.h too |
| `state` | `ready`, or `in_progress` (built, its own tests owed; the engine starts it only with a test switch of its own, `--test`) |
| `kind` | `server` (watched, started again), `once` (one question), `conversation` (one conversation) |
| `argv` | the role's words after the binary (mt-block's subcommand and positional arguments); `[]` for mt-node |
| `args` | options in order: `{"opt","value"}` or `{"opt","flag"}` (given when the flag's placeholder is true) |
| `env` | `{"NAME": {"value": "...", "note"?: "..."}}` |
| `check` | `none`, `tcp HOST:PORT`, or `ctl-status HOST:PORT` (3.2) |
| `start_s` | the time before the first check (runner-spec 4) |
| `stop` | `{"signal": "break"|"none", "wait_s": 10, "ops": [...]}` (3.1) |
| `exits` | `{"<code>": action, ..., "other": action}` with the actions of 3.6 |
| `out` | `EV1` (mt-node), `lines` (people's lines only), `outfile` (SC-1), `json-events` (head-serve) |

### 4.2 The placeholders (a closed list; the engine refuses a profile with any other)
| Placeholder | Filled with |
|---|---|
| `{data}` | the data folder (program-spec 3) |
| `{bin}` | the folder of the release's programs, where the engine itself is |
| `{files}` | the folder of the release's data files (program-spec 98.2, round P98): a Mac bundle's Contents/Resources, where MB-I1 puts every set file whose name is not code (code: no `.`, or ending in `.dylib`), the profile and the shipped metadata; `{bin}` itself on Windows and Linux. Filled with every `{bin}` (the engine's release_files) |
| `{logs}` | the logs folder (program-spec 3) |
| `{env:NAME}` | the engine's own value of a variable its `base_env` passes (only in `base_env.set`) |
| `{udp_port}` | mt-node's UDP port: drawn once at the first start from 49152-65535 and kept in state.json; drawn again when mt-node exits 4 and its error line begins "bind udp N failed" (since v9.6l the code tells a held port, link-spec 13; which of the two ports, only the line's first words say: open item B.52; up to v9.6k exit 1 with that line) |
| `{ctl}` | `127.0.0.1:P`, P a free loopback TCP port the engine finds at the first start of mt-node and gives again at every later start: kept for the engine's run (since e30afe6; open item E.15 (f): a member's MT_BLOCK_NODE_CTL is an environment value, so a node started again must keep its port; mt-node's exclusive bind lets a node started again at once take its last port, round 384's review RS1-RS4); drawn anew only when mt-node exits 4 with a line beginning `control ` (a port held between the engine's look and mt-node's bind: exit 4 since v9.6l, 1 before), and then every running member is stopped and started again once the node is up, said in the log |
| `{ctl_token_file}` | `{data}/run/ctl-token`: 64 lower-case hex and a newline, 32 new random bytes written atomically into the same file before each start of mt-node, this user's alone (link-spec 11); removed at the engine's stop. Since mt-block v2.144 (round 386, b3edb44: block-layer-spec 8h, TOK-I4, TOK-I5) a member already running reads it again at each control connection, the last good token when the file holds none a moment, so a node started again needs no member restarted. Written by a rename over the file: on Windows MoveFileExW's replace fails while any program holds it open, so the engine renames with POSIX semantics (v2.144 reads with every sharing mode) or tries again (round 386's measure) |
| `{owner_key}` | `{data}/keys/owner.key` on the home device; empty elsewhere |
| `{own_keys_file}` | `{data}/keys/own-keys.txt` on a computer that has an owner and was not removed, else nothing (the variable is left out: 3.1): one 64-hex key a line, the owner's other computers that are not removed, never this computer's own key and never a friend's; written by the engine atomically wherever it writes the friends file, only when its bytes change, and left as it is while the node's list is not known (program-spec 146, round P146; block-layer-spec 8s) |
| `{key_ages_file}` | `{data}/D/ages`: the file this computer's node writes beside its weights file, the days each key was seen (directory-spec 10.16); the member reads it and nobody but the node writes it; a node that writes none leaves no file, which the member reads as "every key is new"; nothing in a one-shot (program-spec 157, round P148) |
| `{proven_file}` | `{data}/D/proven-head.txt`: head-serve's own file of the keys whose proofs it checked, kept across its runs; not the node's own `D/proven` (two programs never write one file); nothing in a one-shot (program-spec 157, round P148) |
| `{inlog_dir}` | `{data}/tmp/inlog`: the folder head-serve's sealed spill file of its kept input would be written in (chain-spec 27.10 (2)); made by the engine before the head starts; **no row of the profile uses it yet** (a folder given turns the spill on: the release's row, with the owner's word); nothing in a one-shot (program-spec 162.2, round P149) |
| `{friends_file}` | `{data}/keys/friends.txt`: one 64-hex key a line (member-offer-spec 18's form), the user's own devices' and his friends' device keys; written by the engine atomically before each start of a child of the profile, only when its bytes change (this user's alone: 0600 on Linux); today this device's own key alone, device.list (program-spec 10.4, N-R3) and friend.list (10.7) not built (open item B.52 (h)); empty with no device key (the program session's e1fe204); mt-node's `--friends` too since v9.6m (round 385, 2da1ed0) |
| `{portmap}` | `on` when the owner's `share.portmap` is true; else `off` (decision 89, P-I16) |
| `{month_mb}` | the owner's `share.month_mb` when above 0; else `off` |
| `{relay_offer}` | `off` when the owner's `share.roles` leaves out `relay`; his `share.up_kbit` when it is 64 or more; else empty |
| `{open}` | true while this device serves another person's head: the owner shares, or has a friend (decision 168 (1)); and since mt-node v9.6m (round 385) also while `{friends_file}` holds a key besides the device's own: a trusted head dials a private device by the friends' path as a short contact with its card, which only an open node answers (directory-spec 10.11; link-path-spec 19); O-R1 will narrow it |
| `{open_ports}` | the running members' door ports, comma separated; empty with none. Since mt-node v9.6n by link-spec 15's rule: at most 16, none twice, decimal without sign or leading zero, never the node's own control or status port (a bad list: exit 2); a change while the node runs goes by the control's `open-ports` (3.2), not a restart |
| `{port}` | a member's door port, chosen free by the engine |
| `{part_file}`, `{first}`, `{last}`, `{end}` | the member's part file and layers (`{end}` = `{last}` + 1) |
| `{part_layers}` | `{first}:{end}` when the part file holds only those layers; empty for a whole model file |
| `{ngl}` | the planner's: `99` with a usable card, `0` without (F40) |
| `{cpu_only}` | `1` on a device whose owner said not to use its card (decision 232; round 409: the member's and head-serve's MT_BLOCK_CPU_ONLY, block-layer-spec 8c, CB-I4: they leave the card wholly, no card library loaded); empty otherwise, which leaves the variable out |
| `{head_ngl}` | `0` on a device whose owner said not to use its card (decision 232; round 407: head-serve's MT_BLOCK_HEAD_NGL); empty otherwise, which leaves the variable out (the head's 99, then block-layer-spec 8c's room rule), as `{part_layers}` leaves LLAMA_MT_PART_LAYERS out. The head's `card` event (block-layer-spec 7z, round 407) says what it took |
| `{card_out}` | `{data}/D/own/{first}-{last}.card` for a member whose card the directory may list (a kept member, program-spec 56's LA-E1); empty for a member for asking on a computer whose offer says `public` true (its door is not in `{open_ports}`, LA-E2): mt-block writes no card with an empty MT_BLOCK_CARD_OUT (member_card returns at once, as since round 289). A card a kept member of the same layers wrote before (the same file name) is published by mt-node until its TTL (300 s) ends (dir_own_tick: "its hand-over card expired"), or no longer once the file is gone ("its hand-over file is gone"): proposed, the engine removes it when it starts a member for asking in that member's place (program-spec 56, LA-R1; round 389) |
| `{modelhex}` | the model of the member's run, for its units template (E.17 (a), rounds 461 and 480; block-layer-spec 7z, units-spec 8d): the model catalogue's units.json "model" (its SHA-256), its first 16 bytes as 32 lower-case hex, the MODELHEX of the model's line in `{data}/D/units.txt` (the engine writes that file for each model it can run before it starts a member or a head of it: directory-spec 14.1); the member's MT_BLOCK_UNITS_MODEL. head-serve takes it in each `open` instead (`"modelhex"`: one process, one model) |
| `{exam_share}` | head-serve's exam share (program-spec 81.2; hs-o3-design 8.3, block-layer-spec 8n): the text of the release's `{bin}/exam-share.txt` when it is 1 to 600 characters of digits, `:` and `,` after its outer spaces and line ends are dropped; `0` (no exams) with no such file or one that fails (the lab's); mt-block checks its grammar. Empty for a member |
| `{local_cards}` | `{data}/D/local`, the local cards' folder (decision 260; block-layer-spec 8m; program-spec 81.1): a member writes its local card there, head-serve reads them; never a folder mt-node is given. The engine makes it (and `{data}/D/wit`) before a member or head-serve starts; empty for the block-id one-shot |
| `{model}`, `{split}`, `{n_gen}`, `{out_file}`, `{ports}` | SC-1's head (taken out 27 Nov; the names stay in the closed list, the engine's): the head's file, its members' first layer, the answer's words at most, `{data}/run/head-<n>.out`, the members (mt-block head's form) |
| `{layout}`, `{cuts}`, `{tail}` | the model's layout file, cuts and tail (its catalogue: program-spec 46-47); empty when it has none. Unused by the profile since 27 Nov: head-serve takes them in `open` |
| `{prompt_file}`, `{status_file}` | `{data}/run/head-<n>.prompt` (SC-1's, unused since 27 Nov), `{data}/run/head-<n>.status` |
| `{log_file}` | head-serve's log, `{logs}/head-serve-<n>-<day>.log` |

### 4.3 Where it lives, and how it is signed
- In the release, beside the engine: `{bin}/profile.json`, installed by the MSI with every other file (program-spec 12.1).
  On the Mac the bundle splits the set (program-spec 98.1, MB-I1): code in Contents/MacOS (`{bin}`), the data files and
  profile.json in Contents/Resources (`{files}`); every data file below is `{files}/<name>` there, which is `{bin}/<name>`
  on Windows and Linux (round P98's tools/release/patches/p98-profile-unapplied.py).
- Beside it, `{bin}/exam-share.txt` (round 579; program-spec 81.2), the source of `{exam_share}`: build-block.ps1's collect
  puts the commit's tools\release\exam-share.txt in the CPU set after checking it by the engine's rule (its text "0" until
  hs-o3-design's release share with SX27's CAL table). `{bin}/beacon.json` and `{bin}/decoy-seed.txt` (hs-o3-design 11.4)
  beside them since round 790 (update-trust-spec 4e, "The source's files and the data files in {bin}"): the commit's
  tools\release\beacon.json (drand quicknet, hs-o3-design 2.5's file) and tools\integrity\decoy-seed.txt, each taken by the
  commit's own reading (bin-check: mtwit::cfg_of and blst's key checks; DecoySeed::load and its slots) before it is copied, and
  the share checked by head-serve's own grammar too; a commit without one: the set carries none, said. They ship unsigned
  here: the release's signature at the ceremony covers {bin}. MT_BLOCK_EXAM_SEED_FILE stays class W (MT_BLOCK_EXAM is 0 in
  the release) and mt-node's --beacon stays W until mt-node verifies quicknet (v9.7s refuses it without BLS: HS3.7's mt-node
  half).
- The release call judges these files for devices outside the lab (rounds 853-854; program-spec 85.5): repro-check.ps1
  -Block -Release runs check_profile.py --outside (C13, section 8) on the commit before any build and on the CPU set it made
  after the compare, and -CheckSet runs the second again where the set is signed (update-trust-spec 4e, "The outside
  check"). While exam-share.txt is "0" a -Release call stops there, before its builds.
- **Signed as its own target (proposed here, D22):** each release's targets.json lists `profile/profile-<version>.json`
  (`custom.kind` "profile", `custom.version` the release's), the same bytes as the MSI's copy. The release key signs it
  with the release (update-trust-spec 3b); dn_release.py's `targets` adds it (owed). Why its own target: the engine must
  check the very file it uses at each start, offline, by the locally trusted targets (signatures checked against the
  local root, the expiry not: update-trust-spec 4f's rule), and one MSI's hash cannot say which bytes inside it are the
  profile's.
- **Since program-spec 97: the `bin` kind's file (round 985, 9 Dec; open item G.49 (b) and (d)).** The profile is no target of
  a kind of its own: it is `bin/<form>/<version>/profile.json`, one file of the release's `bin` set (program-spec 97.1,
  round P89; D22 is closed that way, and the bullet above is the proposal's history). `dn_release.py targets --set DIR
  --set-files FILES.txt --form F` signs it with the set and refuses, before anything is written: a set whose profile names
  another release (BN-I1); a folder that holds anything but profile.json, the binaries its children name and FILES.txt's
  names, each with its line's size and SHA-256 (BN-I2); a set that fails `check_profile.py --outside --set DIR` (BN-I3).
  The set's two reports, FILES.txt and DEPENDS.txt (the check step's list of what each file imports, round 948), are never
  among its files: the staging takes FILES.txt's names alone, and a folder that holds either is refused by BN-I2's closed
  list, so neither is ever signed or installed.
- A build with no trusted root (every lab build: program-spec 42.1) uses the profile unsigned and says so once ("an
  unsigned profile: a lab build"); such a build never leaves the lab.

### 4.4 The engine's check before use (at every start, before any child)
1. Read `{bin}/profile.json` (256 KiB at most); parse it strictly (a key twice, a depth over 16, a number out of range:
   refused).
2. With a trusted root: its length and SHA-256 equal the trusted target's, else refused. (Round 985: since program-spec
   97.3 this is the install check's line for profile.json, `bin/<form>/<version>/profile.json`, made at every start before
   the profile is read; while that check holds, no profile is read and no child starts.)
3. Its form: `form`, `form_version` 1, `release` equal to the engine's own release (or "0.0.0" in a lab build only),
   every child's fields of 4.1 with their types, every placeholder in 4.2's list, every action in 3.6's list,
   `guard_margin_mb` within its bounds.
4. No name of a test's shape: no variable whose name holds `_TEST` (MT_BLOCK_TEST_*, MTL_TEST*, MTD_TEST_*,
   DN_TEST_*), none of the engine's own list of lab and test switches (section 6's T, I and X rows, compiled into the
   engine from this spec's table), no one-shot option (`--selftest`, `--make-keys`, `--protect-keys`, `--show-keys`,
   `--router-kind`, `--make-invite`, `--advice`, `--check-head`), and no child whose subcommand is mt-block's one-shot `block-id`
   (block-layer-spec 8k; round 453: the engine runs it itself, with the member role's environment, program-spec P55's LK-E5). A second
   line behind check_profile.py's.
5. Every `binary` exists in `{bin}`.
6. A refused profile: no child starts; DEGRADED("the profile"); the words of F12 (the release's files); asking stops
   too, since the head is a child (named).
7. At each child's start: its environment and its command line from the profile alone (3.1); its version from its first
   machine line (mt-node's `EV1 start`, head-serve's `ready`) equal to the profile's, else that child is stopped and
   DEGRADED names it. A member (and SC-1's head until 27 Nov) says no machine version line: their binaries are the install check's.

### 4.5 Failure cases
| Case | Seen | Done |
|---|---|---|
| no profile.json in `{bin}` | the read | refused (4.4.6); F14's words name the file |
| its bytes differ from the signed target | 4.4.2 | refused; the install check takes the file again from the store (5.3) |
| a field missing, of a wrong type, an unknown placeholder or action | 4.4.3 | refused |
| a test switch or a one-shot option in it | 4.4.4 | refused |
| a child's binary missing | 4.4.5 | refused |
| a child's version line differs from the profile's | 4.4.7 | that child stopped, DEGRADED names it |
| a placeholder that cannot be filled (no owner key on a paired device) | the start | the option or variable left out when the spec says empty is allowed; else that child not started, said |
| the user's own environment holds MT_BLOCK_* or MTL_* | the start | not passed (RP-I1) |
| a child exits 2 (its own start refused) | the exit | `stop` (3.6): DEGRADED; no crash loop of a start that cannot work |
| mt-node exits 4 (since v9.6l; 1 before) with "bind udp N failed" | the exit and its error line's first words | `refused` (3.6); a new `{udp_port}`, kept (4.2); `{ctl}` kept, new only when the line begins `control ` (4.2) |
| an `in_progress` role asked for without `--test` | the start | not started; asking went by SC-1 until 27 Nov, by head-serve since |

### 4.6 Invariants
- **RP-I1** a child's environment is the profile's `base_env` and its role's `env`, filled, and nothing else (P-I14).
- **RP-I2** no profile names a test or lab switch (section 6's T and I rows, every `_TEST` name and every `LAB_` name, such
  as LAB_MEM_CARD: program-spec 81.5), a dead one (X), a
  one-shot option, or a switch whose release value is the code's default (R) or that waits (W).
- **RP-I3** every variable and option a profile gives is read by that role's binary's source of the version the profile
  names, and every subcommand it gives exists there.
- **RP-I4** every placeholder is in 4.2's list; no value holds a path of the lab (`ai-lab`, a drive letter, `/c/`).
- **RP-I5** a child whose version line differs from the profile's does not run.
- **RP-I6** a build with a trusted root uses only a profile whose bytes are the signed target's.
- **RP-I7** every switch with an MT_BLOCK_, MTL_, MTD_ or DN_ name that a child's source reads, and every option of
  mt-node's parser, has a row in section 6's audit; a row whose switch the source does not read says what brings it
  (`coming in v...`).
- **RP-I8** every switch the audit puts in the profile (P, O) for a role is in that role's entry, with the audit's value.
- **RP-I9** no profile turns a guard off: `guard_margin_mb` is at least 1024, and MT_BLOCK_MEM_CHECK,
  MT_BLOCK_PAGING_PAGES and MT_BLOCK_HEAD_RAM_KEEP_GB are never in it.
- **RP-I10** mt-card's sources read no environment while the profile names it a program the engine does not start.
- **RP-I11** (round 931) every line section 6 cites as where a switch is read holds that switch's name in its code, in the sources of the versions the profile names; no citation carries another version (C14).
- **RP-I7 widened (round 394, 4.7):** LLAMA_MT_ is one of its prefixes: every LLAMA_MT_* name the release's libraries read
  has a row too.
- **RP-I12 (round 985)** an option of mt-node is one its `main` loop compares, or one a function that loop hands the
  argument to compares (an option reader: mt-node v9.8z's five and v9.8zb's one); RP-I3 and RP-I7 hold for both kinds.
- **RP-I13 (round 985)** every file a child's sources include, directly or through another, that reads the environment is
  one of that child's `sources`: no switch is read out of the check's sight (C15).
- **RP-I14 (round 985)** nothing untried is on in a release: no profile names an option or a variable of section 10's
  table whose trial is owed, whatever class a row of section 6 gives it (C5, the check's list of untried names); and
  nothing that could change a person's answer is turned on without the owner's word.

### 4.7 The binaries, as released (round 394; open item E.14 (b))
- **How they are built:** update-trust-spec 4e's "The release build of mt-block and the fork's libraries" (RB-I1 to RB-I8):
  llama.cpp's upstream 8bed7cf and one patch file kept in the tree with its SHA-256, in the fixed folder C:\dn-rel; mt-block
  from a commit, without the fake member; the CPU set (mt-block.exe, llama.dll, ggml.dll, ggml-base.dll, the nine
  ggml-cpu-<v>.dll, Microsoft's runtime) and the CUDA set (ggml-cuda.dll and NVIDIA's three runtime files: decision 227, a
  target fetched only by a device whose card is NVIDIA's and one of the five compute capabilities built) into
  tools\release\out\. The profile's `binary` stays `mt-block.exe`: both sets go in `{bin}` (the CUDA set only on such a
  device).
- **The CPU set's compiler (round 411; decision 240):** from round 411, once its speed is measured not slower than the
  MSVC set's (update-trust-spec 4e's "The CPU part with clang"), the CPU set's ggml-base.dll, ggml.dll and ggml-cpu-<v>.dll
  are clang 20.1.8's, fourteen variants (ivybridge, piledriver, cooperlake, zen4 and sapphirerapids beside the nine), with
  LLVM's libomp.dll and its licence LICENSE-LLVM-OpenMP in place of Microsoft's VCOMP140.DLL; mt-block.exe and llama.dll
  stay MSVC's. libomp reads its own OMP_* and KMP_* names: upstream's, not audited (D16), the clean environment (RP-I1)
  keeps them unset, as it keeps OMP_WAIT_POLICY. No switch, option or row of section 6 changes. **Measured (round 411):**
  faster for a step of one row (-3.4%) and for 512 rows (-11.9%), slower for every step of 2 to 8 rows (+4% to +14%; a step
  with the model's MTP guesses is about three rows): not taken; the founder is asked again, and the CPU set stays MSVC's.
- **The CUDA set's toolkit (round 412; decision 241):** from round 412 the CUDA set is built with CUDA 12.9.2's nvcc
  (NVIDIA's redistributable archives, update-trust-spec 4e's "The CUDA part with CUDA 12.9") and carries 12.9's
  cudart64_12.dll, cublas64_12.dll and cublasLt64_12.dll, for six compute capabilities: 7.5, 8.0, 8.6, 8.9, 9.0 and 12.0
  (sm_120a: ggml's own CMake makes 120 its arch-specific 120a). The CUDA set is fetched only by a device whose card is
  NVIDIA's and one of the six (a 12.1 card is not). Its runs on a card are owed (after the towers' training). **Built (round
  412):** 901,517,312 bytes (ggml-cuda.dll 129,741,824 with nvcc's compression; cublasLt64_12.dll 668,673,536 of the rest), against
  12.4's 1,242,749,440.
- **NVIDIA's terms for the CUDA set (round 586, docs\cuda-redistribution.md):** the three NVIDIA files ship byte for byte,
  loaded by mt-block alone, in a target fetched only on an NVIDIA card, with `NVIDIA-LICENSE-cudart.txt`,
  `NVIDIA-LICENSE-cublas.txt` and `CCCL-LICENSE.txt` beside them (their texts whole: the cuBLAS routines' and CUB's notices);
  never in a repository that opens; the kit's checks CR1-CR5 (owed with E.14 (i)).
- **The audit of the llama.cpp copy's own switches (section 6):** an LLAMA_MT_* switch the release's llama.dll or its ggml
  libraries read is one the patch adds (upstream 8bed7cf has no LLAMA_MT_* name; upstream's own names, 37 in the built sources'
  getenv calls (LLAMA_TRACE, the GGML_CUDA_* and GGML_CPU_* ones, OMP_WAIT_POLICY, some only in another processor's code),
  GGML_BACKEND_PATH among them (it loads a backend from a path: decision 131's door), are not audited: D16, the clean
  environment keeps them unset; audited since round 574: update-trust-spec 4e's "The libraries' own switches", 39 names in the
  compiled sources with their helpers' names, each with its effect and the release's setting, RB-I10). The rows are those of the patch's added lines in the files
  the release builds: `src/` (llama.dll) and `ggml/src/` but `ggml/src/ggml-rpc/` (GGML_RPC off); the patch's lines in
  `common/`, `tools/server/` and `examples/` are in no release library (LLAMA_BUILD_COMMON, _SERVER and _EXAMPLES off) and get
  no row. Each row's child is `mt-block` (llama.dll is loaded by it), its "Read at" the patched file's line
  (`llama.cpp/<path>:<line>` in C:\dn-rel\src), its class as the others' (most T: the lab's measures and stand-ins).
- **The check's source:** the profile's mt-block entries name the patch file
  (`tools/release/llama/llama-8bed7cf-<round>.patch`) in `sources` in place of src/mt-current's two copies (the live copy
  kept untouched by decision 118, not the release's source); check_profile.py reads a `.patch` source as the added lines of
  the files above (section 8).
- **mt-node's release build line, and the builds' defines (round 985; open item E.8 (a)).** mt-node is built for a release by
  `tools\mt-link\build-msvc.ps1 -Name <name> -Repro -ReleaseKeys <the ceremony's release-keys.txt>` (update-trust-spec
  4e; repro-check.ps1 builds it twice from one commit and compares). The defines its source tests, and who gives each:
  `MT_RELEASE_KEYS_BUILTIN` (given by -ReleaseKeys; without it the built-in list is empty, every lab build's);
  `MT_NO_PAY` (given by -NoPay: the path to the ledger of credits left out; a tree with no tools\ledger\dn-econ.h builds
  that form by itself, which is the published tree's; with the header and without the define the path is compiled in and
  still off without its options, section 10); `MTL_MAC_POWER` (the Mac's build line alone, when asked: the suspend notice,
  never compiled); `MTL_GATE_TEST_SWITCHES` (link-spec 14a: every `MTL_TEST_` and `MTD_TEST_` name reads as not set unless
  MTL_TEST is set), **given by no build script** *(round 986, decision 295: given now by the release's line: build-msvc.ps1
  `-Release`, implied by `-ReleaseKeys`, and repro-check.ps1 `-Release` for its two copies; every lab build without
  either is unchanged; the gated build's own selftest ran once (round 986), its whole list is owed to the end)*. The release line that gives it is the same call with
  `/DMTL_GATE_TEST_SWITCHES` among cl's defines for mt-node.cpp (`-DMTL_GATE_TEST_SWITCHES` on Linux and the Mac); it is
  not added in this round: link-spec 14a makes it a decision with the whole emulation list run behind it (about 55 test
  frames set MTL_TEST=1 first), and the gated build's own selftest has never run. Until then a release's mt-node is the
  ungated form, and these 24 test switches are read without MTL_TEST, owed to that gate: MTD_TEST_ADVICE_NOW,
  MTD_TEST_AGG_EPOCH_S, MTD_TEST_CLOCK_OFFSET_S, MTD_TEST_DIALBACK_PORT, MTD_TEST_DIALBACK_S, MTD_TEST_NOT_YOUNG,
  MTD_TEST_REGION, MTL_TEST_FD_NOSTUN, MTL_TEST_GLARE_WINDOW_S, MTL_TEST_IDLE_S, MTL_TEST_LOOPBACK_CARDS,
  MTL_TEST_MAP_POOL, MTL_TEST_MONTH, MTL_TEST_MV_HOLD_S, MTL_TEST_NET4_BITS, MTL_TEST_NO_FCARD, MTL_TEST_PAIR_DIE,
  MTL_TEST_PUBLIC, MTL_TEST_PV, MTL_TEST_RELAY_ANN_S, MTL_TEST_RELAY_PROOF_S, MTL_TEST_RELAY_RETRY_S,
  MTL_TEST_RELAY_TRIAL_S, MTL_TEST_V6. What keeps them out of a device meanwhile: each is a T row of section 6, so no
  profile names one (C5), and the child's environment is the profile's alone (RP-I1).
  mt-block's release line (build-block.ps1) gives `MT_BLOCK_REPRO`, `MT_DRAW_BLST` when the source names it, and
  `MT_RELEASE_KEYS_BUILTIN` with -ReleaseKeys; never `MT_BLOCK_WITH_FAKE` (RB-I2); it gives no `MT_NO_PAY`, so a commit
  whose include closure holds tools\ledger\dn-econ.h builds the counts of work in (`MT_WC_PAY`, set by mt-wc.h itself),
  off without MT_BLOCK_ECONOMY and its folder. Named, the release lane's with the release's commit: which of the two forms
  a release ships is not decided here; repro-check.ps1's mt-node copy takes no tools\ledger, so the form it builds twice
  is the one without the path. *(Decided since: decision 297, plan 12 Q48, and built in round 993R: the next point.)*
- **The release's form: no pay path until the economy opens (round 993R; decision 297; open item G.49 (h)).** A release
  ships mt-node and mt-block without the path to the ledger of credits. The private tree holds tools\ledger, so the form
  cannot be left to a file's absence alone.
  - *mt-block (build-block.ps1).* A switch `-Pay`, OFF. Without it: `-Step source` follows the include closure as before
    but takes no path under `tools/ledger/` (each one reached is written in SOURCE-FILES.txt's second line and in
    SOURCE.txt's line `mt-block's form (round 993R, NP-I1): the form without the pay path (decision 297; left out: ...)`,
    which the set's FILES.txt carries); `-Step block` gives `/DMT_NO_PAY` beside `/DMT_BLOCK_REPRO=1`; `-Step check`
    requires the set's own selftest to hold the text `not in this form (no pay path)` (round 976's line) when the
    source holds mt-xc.h. With `-Pay` (the day the economy opens, by the owner's word): the closure whole, no
    MT_NO_PAY, the line `the form WITH the pay path (-Pay)`. One build gives `-Pay` to every step or to none.
  - *mt-node (repro-check.ps1).* Its copy of the sources holds no tools\ledger (the form by absence, unchanged). With
    `-Release` and without `-Pay`, each of the two builds' selftest must hold `credits path PAY not in this build`,
    else `NOT A RELEASE` and exit 1. repro-check's `-Pay` is given on to build-block's steps; it does not add
    tools\ledger to mt-node's copy (named: the pay form of mt-node in a release is the economy's day's work).
  - *The set's check (repro-check.ps1, `-Release` and `-CheckSet`).* The FILES.txt line is read: `SET mt-block's form:
    without the pay path | WITH the pay path | none named (a set built before round 993R)`. WITH without `-Pay`: NOT A
    RELEASE SET. With `-Release` and without `-Pay`, anything but "without": NOT A RELEASE SET. Under `-CheckSet` alone a
    set naming no form is said, not refused (the installer's IN16 to IN18 sets are made by their tests and name none).
  - **Failure cases:** the closure reaches tools/ledger and a later edit puts it back in the archive list: the source step
    stops (NP-I1); the source folder holds tools\ledger at the block step (an older source step): stop, "-Step source
    again, or -Pay"; the line lacks MT_NO_PAY after the replace (the line's text changed): stop; the selftest lacks the
    no-pay text: the check stops (NP-I3); a source older than mt-xc.h (v2.146): no selftest text is required (that
    version has no pay path at all).
  - **Invariants.** NP-I1: without -Pay no file under tools/ledger is in the release's mt-block source. NP-I2: without
    -Pay the mt-block line holds /DMT_NO_PAY. NP-I3: without -Pay a set whose source holds mt-xc.h passes the check only
    when its own selftest says it has no pay path. NP-I4: a -Release call without -Pay passes only when both mt-node
    builds say their credits path is not built and the set names the form without the pay path; a set naming the form
    with it never passes without -Pay.
  - **Owed (built only, round 993R):** the next real build (tests owed 280's night list, or the release's -Release call)
    shows NP-I1 to NP-I4 in its log; a -Pay build once, to see the other branch; a set built before round 993R through
    -CheckSet: said, not refused.

### 4.8 The kit check: a package installs exactly its form's `bin` targets (round 993R; open item G.49 (b); program-spec 97.1)
- **Why.** program-spec 97.1 makes the duty per form: each form's package installs in `{bin}` exactly its form's `bin`
  targets, byte for byte. The engine's install check (97.3) then finds nothing to repair on a new install. A package
  that carried one other byte would make every first start repair itself, or run a file no signature covers.
- **The tool.** tools\release\kit_check.py, run with the release's .venv Python (python-tuf) on the signing computer,
  after the package is made (step 2 of 97.2's two steps) and before targets N+1 names it:
  `kit_check.py --msi P --targets T --root R --version V [--form windows]`. The Windows form only; the Mac's disk image
  and Linux's .run are named, not built (sections 93 and 91 unpack them their own way).
- **States.** READ (targets.json verified against root.json's targets role: signatures, not expiry, as dn_update.py's
  install check) -> UNPACKED (the package's Property, Component and File tables read by msilib; the cabinet taken out
  by the SDK's MsiDb and opened by Windows' expand into a folder under %TEMP%, removed in every case; nothing installed,
  no UAC) -> JUDGED: `KIT OK` and exit 0, or one MISS line each and exit 1; an input that cannot be read: `INPUT: ...`,
  exit 2, nothing judged.
- **What is compared.** The targets: every `bin/<form>/<V>/<name>` of kind `bin` and version V. The package's `{bin}`:
  the files whose component's folder is INSTALLDIR (msibuild's stage root, the engine's own folder: program-spec 89.2
  step 4). Other forms' and versions' targets, and the `program` and `cuda` targets, are not this package's.
- **The misses.** KK0 targets.json not verified by root.json; KK1 no bin target of this form and version; KK2 a
  `bin/<form>/<V>/` path that is not a bin target as 97.1 makes one (another kind or version in custom, a subfolder,
  no SHA-256 or length); KK3 a bin target the package does not install in `{bin}`, or installs with other bytes, or
  names in its File table without the bytes in its cabinet; KK4 a file of `{bin}` with a network name (profile.json,
  mt-*.exe, ggml*.dll, llama*.dll, libomp.dll, vcomp140.dll, the CUDA runtime's three, FILES.txt, DEPENDS.txt,
  exam-share.txt, beacon.json, decoy-seed.txt, release-keys.txt) that is no bin target of this release; KK5 two files of
  `{bin}` whose names differ only in case; KK6 the package's ProductVersion is not V. Names compare without case
  (Windows' disk).
- **Invariants.** KK-I1: KIT OK only when every bin target of the form and version is in `{bin}` with its length and
  SHA-256. KK-I2: KIT OK only when no file of `{bin}` with a network name is outside those targets. KK-I3: nothing is
  judged before targets.json is verified by the root the package carries. KK-I4: the check writes nothing but its own
  folder under %TEMP%, removed in every case, and asks for no right the user lacks. KK-I5: its --selftest (12 cases made
  in memory) passes before any use.
- **Owed.** A run on a lab package with a TEST root and TEST targets key (dn_release.py keygen in a folder outside the
  tree; named a test key, never the release's): the good package, one with a byte changed in the stage, one with the set's
  FILES.txt added; then on the release's own package at the key day. Whether the shipped package holds any file the
  network-name list catches that is not a target (e.g. a release-keys.txt beside the engine): read on the first real
  package (program-spec 98.5 puts release-keys.txt in the data folder, written by the engine).


## 5. Choices made here, and what is proposed
**Decided here (delegated; none changes what a user sees):** the form (4.1); the placeholders and how the engine fills
them, `{udp_port}` kept a device and `{ctl}` kept an engine run (4.2); the base environment's lists (the profile's
`base_env`: only the system's own variables, PATH set to the release's folder and the system's: NOT VERIFIED with a
card's runtime on a clean device: test RP-T3 owed); `ctl-status` as mt-node's check; the actions of 3.6; MT_BLOCK_RS 3
and MT_BLOCK_MTP auto (07.11's design with D.11's k = 2: no text changes, GC-I1); `--card` the day card; the profile's
own signed target (4.3).

**For the founder** (each changes what a user's device does, and no spec or decision settles it):
- **F1, the memory guard's margin: 3,072 MB** (section 7). **Decided, decision 222 (27 Nov).** member-offer-spec 15 says 1 GB; the lab keeps 6 GB.
- **F2, the public servers a device talks to at each start, named in the privacy notice** (**decided, decision 223, 27 Nov:** all named, no server of our own for now): Google's STUN servers (three
  options, N-R2's fallback, already decided to be named; since v9.6k asked only while the device is short of members,
  at once on a first start that knows none; round 380's helper proposes our own server on deepnile.net in their place,
  the notice then naming ours) and the four public BitTorrent DHT servers and the public DHT
  itself (D21), which program-spec 17 does not name. Recommended: name them all in the notice now; and the network
  sessions find the DHT's first nodes from members first, the public servers only as the fallback, as N-R2 does for the
  address.
- **F3, no hidden exams in stage A's profile** (**decided otherwise, decision 224, 27 Nov:** the exams are built before the launch; until then the lab's profile keeps MT_BLOCK_EXAM 0): MT_BLOCK_EXAM 0 for head-serve (the manager's named gap, INV-13) and for
  SC-1's head too (its draw uses the head's own random, which decisions 162 (2) and 167 (4) rule out). Decision 94's 5% is not run
  until HS-O3 and a verifiable draw exist; for his knowledge, before INV-13's gate.

**For the program's sessions (the engine):** E1 the clean environment (D1); E2 the output pipe and EV1 (D8); E3
`ctl-status` (D3); E4 the `once` and `conversation` kinds (D9); E5 exit 2 as `stop` (3.6); E6 the repair at exit 7
(D2: runner-spec 11b as written); E7 a member's `start_s` from its part's size and the disk's measured rate, at least
120 s (D25); E8 the profile's check (4.4) and its signed target (4.3); E9 the head's files in `{data}/run` removed at
its end (D18).

**For the network's sessions:** N1 mt-node reads release-keys.txt as mt-block does (D14); N2 a distinct exit code for a
port held by another program, in both binaries (D5); N3 `testdrop` and `rebind` behind MTL_TEST (D20); N4 mt-node's start
also accepts `--dir` as a way to be reached (D15); N5 a member's state lines in a machine form (as N-R4); N6 the X rows
of section 6 removed or named (the writer's seven, MT_BLOCK_SPEC and its rule, MT_BLOCK_MEM_CHECK, MT_BLOCK_RING_WAIT,
MTL_DEBUG, MTL_NO_HC, MTL_NO_J, MTL_NO_HOME_KNOCK); N7 MT_BLOCK_NODE_CTL_TOKEN, done (round 382, 4fa9d3c; the profile
gives MT_BLOCK_NODE_CTL and its token to the member and the heads); N8 head-serve's `open` carries the tail (D11). Round 383 (v2.143) did N2's mt-block half (exit 4), N5 and N8. Round 384 (mt-node v9.6l, 7a939ce) did N1, N2's mt-node half, N3,
N4 and N6's four mt-node rows (removed); N6's mt-block rows: MT_BLOCK_MEM_CHECK removed and MT_BLOCK_RING_WAIT a T row (round 466, mt-block
v2.170); the old guesser's two (MT_BLOCK_SPEC, MT_BLOCK_SPEC_RULE: decision 103) and the writer's six (decision 105) stay X rows, named, for
plan 08's cleanup (their code is the pipeline's sources: removed with its whole list, not one by one).

## 6. The audit: every switch the children read
**Classes.** P: in the profile, a fixed value or an engine path. O: in the profile, filled from the owner's settings or
the run. R: a release setting whose value is the code's default, so the profile does not name it. W: a release switch
that waits for something not built (named in the row), so the profile does not name it today. T: test or lab only,
never shipped (the row names the test or lab file that uses it). I: internal (mt-block sets it on itself or its own
child) or a one-shot command, never given by the engine. X: dead or unclear, never shipped; the row's proposal.
The task's four classes: (a) the release profile = P (with R and W, the release's other settings, and why); (b) test only
= T and I; (c) an owner setting = O; (d) dead or unclear = X.

**Counts (27 Nov, round 394: the llama.cpp copy's switches in; recomputed from the rows; the table below is the source the check reads):**

| What | P | O | R | W | T | I | X | All |
|---|---|---|---|---|---|---|---|---|
| mt-block variables | 26 | 4 | 42 | 17 | 143 | 3 | 8 | 243 |
| the llama.cpp copy's variables (llama.dll; round 394) | 2 | 0 | 0 | 0 | 72 | 1 | 0 | 75 |
| mt-node variables | 1 | 0 | 5 | 0 | 76 | 0 | 0 | 82 |
| mt-node options | 19 | 6 | 6 | 21 | 17 | 8 | 0 | 77 |
| all | 48 | 10 | 53 | 38 | 308 | 12 | 8 | 477 |

(Round 985, 9 Dec: recomputed from the rows, for mt-node v9.8ze and mt-block v2.246. Fifty-one rows are new: thirteen of mt-block (the three test switches rounds 964 and 966 left without a row, MT_BLOCK_TEST_DFIN_REFUSE, MT_BLOCK_TEST_NOWIPE_OWN and MT_BLOCK_TEST_SLOT_EST_MS; the three lab switches of the exams, MT_BLOCK_EXAM_PROJECTS, MT_BLOCK_EXAM_OUTCOME and MT_BLOCK_EXAM_CHOOSE, class W; and seven names two of its headers read, which no profile source named before: mt-wc.h's MT_BLOCK_ECONOMY, MT_BLOCK_ECONOMY_DIR and MT_BLOCK_ECONOMY_REQUIRE, W, and its two test switches, mt-inlog.h's MT_BLOCK_INLOG_DIR, W, and MT_BLOCK_INLOG_MB, R), seventeen test switches of mt-node (T) and twenty-one of its options (nineteen W, --opener-ttl R, --pay-intake-direct T), thirteen of them parsed by the option readers main's loop calls, which the check reads since this round (section 8). The table had also stayed three short since rounds P146 and P148 added MT_BLOCK_OWN_KEYS, MT_BLOCK_KEY_AGES and MT_BLOCK_PROVEN_FILE (P) without recounting. No row's class or value changed; no P or O row is new: section 10 holds the release value of every name added since the profile's last versions.)
(Round P98, 4 Dec, program-spec 98.6: MT_BLOCK_RELEASE_KEYS and MTL_RELEASE_KEYS made P with the data folder's release-keys.txt by tools/release/patches/p98-profile-unapplied.py, recomputed from the rows; no row added.)
(Recomputed from the rows by round 579's patch, 2 Dec: the program session's twelve T rows of P69 and round 579's thirteen rows in; round 762's two test switches by r579-profile2.py; the two of rounds 767 and 770 (MT_BLOCK_TEST_DECOY, MT_BLOCK_TEST_SLOT_MISMATCH) by round 793's r793-profile-spec.py, their rows and MT_BLOCK_TEST_HPARK_FAIL's read at v2.201's lines; round 777's MT_BLOCK_TEST_ANSWER_DELAY_MS by round 797's r797-profile-spec.py; round 798's LLAMA_MT_SETTINGS_FILE (the llama.cpp copy's lab switch of D26) by round 799's r799-spec.py; both plain rows since round 850 (HEAD cbcf9241 holds mt-block v2.205, and the profile's sources the r798 patch since dae65aae); rounds 779 and 782's MT_BLOCK_TEST_GATE_FREE_MB, MT_BLOCK_TEST_HELLO_DELAY_MS and MT_BLOCK_TEST_TIME_S (T) and MT_BLOCK_EXAM_FIGURES (W) by round 850's r850-profile-spec.py, with MT_BLOCK_OFFER's head-serve read, each at v2.205's lines; MT_BLOCK_EXAM_FIGURES made P head-serve and head-serve added to MT_BLOCK_OFFER's roles by round 851's r851-profile-vars-unapplied.py, after the program session took both; rounds 857, 859 and 860 by round 860's r860-profile-block.py: MTL_PAKE_LIFE_S (T, round 857) and --peers from T to P (round 859), which those two rounds left out of this table, and MT_BLOCK_TEST_METER_S and MT_BLOCK_TEST_READ_KBS (T, round 832's, read at v2.211's lines); round 862 by its r862-profile-block.py: MT_BLOCK_TEST_OWN_ONE (T, round 835's) and MT_BLOCK_TEST_PROMPT_HOLD_MS (T, round 842's), read at v2.213's lines; round 868 by its r868-profile-block.py: MT_BLOCK_TEST_KEEP_FAIL (T, round 886's), read at v2.220's line; round 933 by its r933-profile-block.py: MT_BLOCK_TEST_BUFS (T, round 913b's), read at v2.226's line; round 937 by its r937-profile-spec.py: DN_TEST_TPM_SOCKET (T, P101's mt-id.h), one row in mt-block's table and one in mt-node's, read at 6e72fd0f's line; round 953 by its r953-profile-spec.py: MT_BLOCK_TEST_FALLBACK (T, round 951's), read at v2.232's line.) (mt-node's variables 60 and T 54 since rounds 437-440's four test switches, 28 Nov, the manager; 56 and T 50 since round 392's four MTL_TEST_GB_* rows, committed in e5d2597 after round 394's count:
the line set to the rows again at 17:03 on 27 Nov by round 394's helper.) Round 394's count is the rows' own, recomputed when its
patch ran: MT_BLOCK_WRITER_MTP's X row was out of the work tree's
table then (decision 233's removal of 07.8's code, another session's change, not committed at 13:25), so mt-block's X is one
below the 11 of the line before; LLAMA_MT_PART and LLAMA_MT_PART_LAYERS move from mt-block's line to the llama.cpp copy's. The copy's 75 (74 before round 798's patch): every LLAMA_MT_* name the release's llama.dll reads (4.7: the patch's added lines in src/;
its ggml libraries read none): the two P a member is given, LLAMA_MT_SPLIT (I: mt-block sets it to 0 on itself before
every load) and 72 T: the lab's llama-server runs (the chain over RPC, its draft, the rows between devices), its measures and
dumps, and the expert cache (llama-moe-cache), which mt-block never makes. None is read by its name but through a getenv,
except LLAMA_MT_DRAFT_VOCAB and LLAMA_MT_MAIN_VOCAB (by mt_dv_init_s, which the check reads as one); a file beside the model
sets them only under LLAMA_MT_SETTINGS_FILE=1, a T of its own since round 798's patch (D26, closed: the lab's chat scripts set it,
a profile never, C5).

The mt-block variables: 189 MT_BLOCK_* names v2.143 reads (186 in v2.141; MT_BLOCK_NODE_CTL_TOKEN and MT_BLOCK_PROMPT_MARKS new in round 382, MT_BLOCK_EVENTS in round 383), the llama.cpp copy's LLAMA_MT_PART and LLAMA_MT_PART_LAYERS, and mt-id.h's DN_TEST_SECRET_LIB. The mt-node variables: 47 MTL_*, 11 MTD_TEST_*, MT_BLOCK_RELEASE_KEY and DN_TEST_SECRET_LIB (60). The options: the 54 of mt-node's option loop. By the task's four classes, from the table (27 Nov, rounds 390, 392 and 397; the figures here before them were 26 Nov's): (a) 35 in the profile (P 35, O counted in (c)), with 53 left at their default (R) and 15 waiting (W); (b) 185 test or lab only (T 174, I 11); (c) 7 from the owner or the run (O); (d) 10 dead or unclear (X; MT_BLOCK_WRITER_MTP gone in round 397).

Read at (round 931): lines where the code reads the switch (for an I row, also where it sets it), in the sources at the versions the profile names, as check_profile reads them (the work tree, or `--rev`): mt-block.cpp, mt-node.cpp, mt-id.h by their file names; a `llama.cpp/src/F:N` line numbered in the release's llama tree (upstream 8bed7cf with the patch the profile names), always one of the patch's added lines. Each cited line's code (its comment cut off) holds the row's name in double quotes, and no version follows a citation: C14 checks both (section 8, RP-I11), and tools\release\cite_lines.py carries the lines when a source moves. Before round 931 the column held mt-block.cpp v2.141's lines (5de4d57) and mt-node.cpp's at a50071d, with rows added later at their own versions, and 341 of its 348 mt-block.cpp and mt-node.cpp lines no longer held their name.

| Name | Child | Class | Roles | Value | Read at | Why, or the test that uses it |
|---|---|---|---|---|---|---|
| `DN_TEST_SECRET_LIB` | mt-block | T | - |  | mt-id.h:111 | mt-id.h's test switch (KR6); no release sets it; used by mt-block/test/test_keyring.sh |
| `DN_TEST_TPM_SOCKET` | mt-block | T | - |  | mt-id.h:310 | mt-id.h's test switch of the TPM-sealed key file (P101; link-security-spec 9e.1, program-spec 102), Linux only: the TPM's commands go to the Unix socket it names (swtpm's raw channel) in place of /dev/tpmrm0; set but empty, off; no release sets it (P-I14); used by engine/test/test_tpm_linux.sh |
| `LLAMA_MT_AHEAD` | mt-block | T | - |  | llama.cpp/src/llama-context.cpp:511, llama.cpp/src/llama-context.cpp:1082 | the lab's llama-server runs (the chain over RPC, its draft, the rows between devices, the card kept awake): mt-block carries its own rows; unset in the release; used by experiments/r204-08b-network.ps1 |
| `LLAMA_MT_ASYNC` | mt-block | T | - |  | llama.cpp/src/llama-moe-cache.cpp:1517 | the expert cache's (llama-moe-cache, the lab's 122B on one PC): inert in mt-block, which never sets moe_cache_size; unset in the release; used by chat/settings/Qwen3.5-122B-A10B-UD-Q4_K_XL-MTP.gguf.mt |
| `LLAMA_MT_DRAFT_SYNC_OWN` | mt-block | T | - |  | llama.cpp/src/llama-context.cpp:1082 | the lab's llama-server runs, round 118 (the chain over RPC, its draft, the rows between devices, the card kept awake): mt-block carries its own rows; unset in the release; used by experiments/r52-tail-samples.ps1 |
| `LLAMA_MT_DRAFT_VOCAB` | mt-block | T | - |  | llama.cpp/src/models/qwen35moe.cpp:793 | the lab's llama-server runs (the chain over RPC, its draft, the rows between devices, the card kept awake): mt-block carries its own rows; unset in the release; used by experiments/r52-tail-samples.ps1 |
| `LLAMA_MT_DRAFT_VOCAB_TYPE` | mt-block | T | - |  | llama.cpp/src/models/qwen35moe.cpp:745 | the lab's llama-server runs (the chain over RPC, its draft, the rows between devices, the card kept awake): mt-block carries its own rows; unset in the release; used by experiments/r52-tail-samples.ps1 |
| `LLAMA_MT_DUMP` | mt-block | T | - |  | llama.cpp/src/llama-context.cpp:1929, llama.cpp/src/llama-context.cpp:2609 | a lab measure or dump, round 69f (timings or rows to the log or a file); unset in the release; used by experiments/r52-tail-samples.ps1 |
| `LLAMA_MT_DUMP_LAYERS` | mt-block | T | - |  | llama.cpp/src/llama-context.cpp:1869, llama.cpp/src/models/qwen35moe.cpp:160 | a lab measure or dump (timings or rows to the log or a file); unset in the release; used by experiments/r76-first-word-real.ps1 |
| `LLAMA_MT_DUMP_ROUTER` | mt-block | T | - |  | llama.cpp/src/llama-context.cpp:1885, llama.cpp/src/llama-context.cpp:2938 | a lab measure or dump, round 113 (timings or rows to the log or a file); unset in the release; used by experiments/r113-122b-router.ps1 |
| `LLAMA_MT_DUMP_ROUTER_STEPS` | mt-block | T | - |  | llama.cpp/src/llama-context.cpp:1886 | a lab measure or dump (timings or rows to the log or a file); unset in the release; used by experiments/r113-122b-router.ps1 |
| `LLAMA_MT_DUMP_ROWS` | mt-block | T | - |  | llama.cpp/src/llama-context.cpp:2932 | a lab measure or dump, round 76 (timings or rows to the log or a file); unset in the release; used by experiments/r76-first-word-real.ps1 |
| `LLAMA_MT_DUMP_STEPS` | mt-block | T | - |  | llama.cpp/src/llama-context.cpp:1930 | a lab measure or dump (timings or rows to the log or a file); unset in the release; used by experiments/r76-first-word-real.ps1 |
| `LLAMA_MT_FORCE_PP` | mt-block | T | - |  | llama.cpp/src/llama-context.cpp:698 | the lab's llama-server runs, round 57 (the chain over RPC, its draft, the rows between devices, the card kept awake): mt-block carries its own rows; unset in the release; used by experiments/r52-tail-samples.ps1 |
| `LLAMA_MT_FUSED` | mt-block | T | - |  | llama.cpp/src/llama-graph.cpp:397, llama.cpp/src/llama.cpp:322 | the lab's llama-server runs (the chain over RPC, its draft, the rows between devices, the card kept awake): mt-block carries its own rows; unset in the release; used by experiments/r52-tail-samples.ps1 |
| `LLAMA_MT_GRAPH_KEEP` | mt-block | T | - |  | llama.cpp/src/llama-context.cpp:2777, llama.cpp/src/llama-context.cpp:4210 | the lab's llama-server runs, round 81 (the chain over RPC, its draft, the rows between devices, the card kept awake): mt-block carries its own rows; unset in the release; used by experiments/r52-tail-samples.ps1 |
| `LLAMA_MT_HALFLIFE` | mt-block | T | - |  | llama.cpp/src/llama-moe-cache.cpp:521 | the expert cache's (llama-moe-cache, the lab's 122B on one PC): inert in mt-block, which never sets moe_cache_size; unset in the release; used by experiments/r52-tail-samples.ps1 |
| `LLAMA_MT_HALVES` | mt-block | T | - |  | llama.cpp/src/llama-context.cpp:1990 | the lab's llama-server runs (the chain over RPC, its draft, the rows between devices, the card kept awake): mt-block carries its own rows; unset in the release; used by experiments/r52-tail-samples.ps1 |
| `LLAMA_MT_HALVES_HOOK_SLEEP_MS` | mt-block | T | - |  | llama.cpp/src/llama-context.cpp:2334 | the lab's llama-server runs (the chain over RPC, its draft, the rows between devices, the card kept awake): mt-block carries its own rows; unset in the release; used by experiments/r52-tail-samples.ps1 |
| `LLAMA_MT_HALVES_MAX_ROWS` | mt-block | T | - |  | llama.cpp/src/llama-context.cpp:1980 | the lab's llama-server runs (the chain over RPC, its draft, the rows between devices, the card kept awake): mt-block carries its own rows; unset in the release; no script of the lab names it now (its round set it by hand) |
| `LLAMA_MT_HALVES_NOREUSE` | mt-block | T | - |  | llama.cpp/src/llama-context.cpp:2227 | the lab's llama-server runs (the chain over RPC, its draft, the rows between devices, the card kept awake): mt-block carries its own rows; unset in the release; used by experiments/r52-tail-samples.ps1 |
| `LLAMA_MT_HALVES_TAIL` | mt-block | T | - |  | llama.cpp/src/llama-context.cpp:2333 | the lab's llama-server runs (the chain over RPC, its draft, the rows between devices, the card kept awake): mt-block carries its own rows; unset in the release; used by experiments/r52-tail-samples.ps1 |
| `LLAMA_MT_HALVES_TIME` | mt-block | T | - |  | llama.cpp/src/llama-context.cpp:2243, llama.cpp/src/llama-context.cpp:2844 | the lab's llama-server runs, round 69c (the chain over RPC, its draft, the rows between devices, the card kept awake): mt-block carries its own rows; unset in the release; used by experiments/r52-tail-samples.ps1 |
| `LLAMA_MT_IDLE_MS` | mt-block | T | - |  | llama.cpp/src/llama-context.cpp:3325 | the lab's llama-server runs (the chain over RPC, its draft, the rows between devices, the card kept awake): mt-block carries its own rows; unset in the release; used by experiments/r52-tail-samples.ps1 |
| `LLAMA_MT_IO_CHUNK_KB` | mt-block | T | - |  | llama.cpp/src/llama-moe-cache.cpp:2700 | the expert cache's (llama-moe-cache, the lab's 122B on one PC): inert in mt-block, which never sets moe_cache_size; unset in the release; no script of the lab names it now (its round set it by hand) |
| `LLAMA_MT_IO_LOG` | mt-block | T | - |  | llama.cpp/src/llama-moe-cache.cpp:3326 | the expert cache's (llama-moe-cache, the lab's 122B on one PC): inert in mt-block, which never sets moe_cache_size; unset in the release; no script of the lab names it now (its round set it by hand) |
| `LLAMA_MT_IO_PRIO` | mt-block | T | - |  | llama.cpp/src/llama-moe-cache.cpp:2722 | the expert cache's (llama-moe-cache, the lab's 122B on one PC): inert in mt-block, which never sets moe_cache_size; unset in the release; no script of the lab names it now (its round set it by hand) |
| `LLAMA_MT_IO_THREADS` | mt-block | T | - |  | llama.cpp/src/llama-moe-cache.cpp:2684 | the expert cache's (llama-moe-cache, the lab's 122B on one PC): inert in mt-block, which never sets moe_cache_size; unset in the release; used by chat/settings/Qwen3.5-122B-A10B-UD-Q4_K_XL-MTP.gguf.mt |
| `LLAMA_MT_LAYER_DEV` | mt-block | T | - |  | llama.cpp/src/llama-model.cpp:1785 | the lab's llama-server runs (the chain over RPC, its draft, the rows between devices, the card kept awake): mt-block carries its own rows; unset in the release; used by experiments/M253-rows-chain.ps1 |
| `LLAMA_MT_MAIN_VOCAB` | mt-block | T | - |  | llama.cpp/src/models/qwen35moe.cpp:797 | the lab's llama-server runs (the chain over RPC, its draft, the rows between devices, the card kept awake): mt-block carries its own rows; unset in the release; no script of the lab names it now (its round set it by hand) |
| `LLAMA_MT_MEASURE` | mt-block | T | - |  | llama.cpp/src/llama-context.cpp:2887 | a lab measure or dump, round 83 (timings or rows to the log or a file); unset in the release; used by experiments/r52-tail-samples.ps1 |
| `LLAMA_MT_MID_KEEP` | mt-block | T | - |  | llama.cpp/src/llama-context.cpp:2342 | the lab's llama-server runs (the chain over RPC, its draft, the rows between devices, the card kept awake): mt-block carries its own rows; unset in the release; no script of the lab names it now (its round set it by hand) |
| `LLAMA_MT_NEXTN_TAIL` | mt-block | T | - |  | llama.cpp/src/llama-context.cpp:3746, llama.cpp/src/models/qwen35moe.cpp:350 | the lab's llama-server runs (the chain over RPC, its draft, the rows between devices, the card kept awake): mt-block carries its own rows; unset in the release; used by experiments/M253c-mtp-long.ps1 |
| `LLAMA_MT_NEXTN_WIRE` | mt-block | T | - |  | llama.cpp/src/llama-model.cpp:3518 | the lab's llama-server runs (the chain over RPC, its draft, the rows between devices, the card kept awake): mt-block carries its own rows; unset in the release; used by experiments/r52-tail-samples.ps1 |
| `LLAMA_MT_OFFICE_AHEAD_IDLE` | mt-block | T | - |  | llama.cpp/src/llama-moe-cache.cpp:2731 | the expert cache's (llama-moe-cache, the lab's 122B on one PC): inert in mt-block, which never sets moe_cache_size; unset in the release; no script of the lab names it now (its round set it by hand) |
| `LLAMA_MT_OFFICE_FILE` | mt-block | T | - |  | llama.cpp/src/llama-moe-cache.cpp:2623 | the expert cache's (llama-moe-cache, the lab's 122B on one PC): inert in mt-block, which never sets moe_cache_size; unset in the release; used by chat/settings/Qwen3.5-122B-A10B-UD-Q4_K_XL-MTP.gguf.mt |
| `LLAMA_MT_OFFICE_FLOOR_MB` | mt-block | T | - |  | llama.cpp/src/llama-moe-cache.cpp:2697 | the expert cache's (llama-moe-cache, the lab's 122B on one PC): inert in mt-block, which never sets moe_cache_size; unset in the release; used by chat/settings/Qwen3.5-122B-A10B-UD-Q4_K_XL-MTP.gguf.mt |
| `LLAMA_MT_OFFICE_GB` | mt-block | T | - |  | llama.cpp/src/llama-model.cpp:2011, llama.cpp/src/llama-moe-cache.cpp:2618 | the expert cache's (llama-moe-cache, the lab's 122B on one PC): inert in mt-block, which never sets moe_cache_size; unset in the release; used by experiments/r311-122b-three.ps1 |
| `LLAMA_MT_OFFICE_PEEK` | mt-block | T | - |  | llama.cpp/src/llama-moe-cache.cpp:2687 | the expert cache's (llama-moe-cache, the lab's 122B on one PC): inert in mt-block, which never sets moe_cache_size; unset in the release; no script of the lab names it now (its round set it by hand) |
| `LLAMA_MT_OFFICE_PIN` | mt-block | T | - |  | llama.cpp/src/llama-moe-cache.cpp:2719 | the expert cache's (llama-moe-cache, the lab's 122B on one PC): inert in mt-block, which never sets moe_cache_size; unset in the release; no script of the lab names it now (its round set it by hand) |
| `LLAMA_MT_OFFICE_POLICY` | mt-block | T | - |  | llama.cpp/src/llama-moe-cache.cpp:2693 | the expert cache's (llama-moe-cache, the lab's 122B on one PC): inert in mt-block, which never sets moe_cache_size; unset in the release; used by tools/sim_office.py |
| `LLAMA_MT_OFFICE_WIN` | mt-block | T | - |  | llama.cpp/src/llama-moe-cache.cpp:2690 | the expert cache's (llama-moe-cache, the lab's 122B on one PC): inert in mt-block, which never sets moe_cache_size; unset in the release; no script of the lab names it now (its round set it by hand) |
| `LLAMA_MT_OPTIME` | mt-block | T | - |  | llama.cpp/src/llama-context.cpp:2706, llama.cpp/src/llama-context.cpp:2873 | a lab measure or dump (timings or rows to the log or a file); unset in the release; used by experiments/r52-tail-samples.ps1 |
| `LLAMA_MT_OUTPUTS_MAX` | mt-block | T | - |  | llama.cpp/src/llama-context.cpp:4341 | the lab's llama-server runs (the chain over RPC, its draft, the rows between devices, the card kept awake): mt-block carries its own rows; unset in the release; used by chat/settings/Qwen3.5-122B-A10B-UD-Q4_K_XL-MTP.gguf.mt |
| `LLAMA_MT_PART` | mt-block | P | member | `4:{first}:{end}` | llama.cpp/src/llama-context.cpp:246 | the llama.cpp copy's: the context is the member's part from its start (round 142b); as the suite's members are started (run_suite.py's Member) |
| `LLAMA_MT_PART_LAYERS` | mt-block | P | member | `{part_layers}` | mt-block.cpp:6696, llama.cpp/src/llama-model-loader.cpp:1134 | the llama.cpp copy's: a part file holds only [first, end) (round 142): {first}:{end} for a part file, left out for a whole model file (the suite's rule) |
| `LLAMA_MT_PEEK` | mt-block | T | - |  | llama.cpp/src/llama-moe-cache.cpp:2283 | the expert cache's (llama-moe-cache, the lab's 122B on one PC): inert in mt-block, which never sets moe_cache_size; unset in the release; no script of the lab names it now (its round set it by hand) |
| `LLAMA_MT_PEEK_CAND` | mt-block | T | - |  | llama.cpp/src/llama-moe-cache.cpp:2286 | the expert cache's (llama-moe-cache, the lab's 122B on one PC): inert in mt-block, which never sets moe_cache_size; unset in the release; no script of the lab names it now (its round set it by hand) |
| `LLAMA_MT_PREFILL` | mt-block | T | - |  | llama.cpp/src/llama-moe-cache.cpp:2703 | the expert cache's (llama-moe-cache, the lab's 122B on one PC): inert in mt-block, which never sets moe_cache_size; unset in the release; no script of the lab names it now (its round set it by hand) |
| `LLAMA_MT_PREFILL_AHEAD` | mt-block | T | - |  | llama.cpp/src/llama-moe-cache.cpp:2716 | the expert cache's (llama-moe-cache, the lab's 122B on one PC): inert in mt-block, which never sets moe_cache_size; unset in the release; no script of the lab names it now (its round set it by hand) |
| `LLAMA_MT_PRIOR` | mt-block | T | - |  | llama.cpp/src/llama-moe-cache.cpp:3287 | the expert cache's (llama-moe-cache, the lab's 122B on one PC): inert in mt-block, which never sets moe_cache_size; unset in the release; used by chat/settings/Qwen3.5-122B-A10B-UD-Q4_K_XL-MTP.gguf.mt |
| `LLAMA_MT_PROFILE` | mt-block | T | - |  | llama.cpp/src/llama-context.cpp:3335 | a lab measure or dump, round 79 (timings or rows to the log or a file); unset in the release; used by experiments/r52-tail-samples.ps1 |
| `LLAMA_MT_PROMPT_DECAY` | mt-block | T | - |  | llama.cpp/src/llama-moe-cache.cpp:3333 | the expert cache's (llama-moe-cache, the lab's 122B on one PC): inert in mt-block, which never sets moe_cache_size; unset in the release; no script of the lab names it now (its round set it by hand) |
| `LLAMA_MT_PROMPT_DECAY_CAP` | mt-block | T | - |  | llama.cpp/src/llama-moe-cache.cpp:3323 | the expert cache's (llama-moe-cache, the lab's 122B on one PC): inert in mt-block, which never sets moe_cache_size; unset in the release; no script of the lab names it now (its round set it by hand) |
| `LLAMA_MT_PROMPT_Q4` | mt-block | T | - |  | llama.cpp/src/models/qwen35moe.cpp:340 | the lab's llama-server runs, round 68s (the chain over RPC, its draft, the rows between devices, the card kept awake): mt-block carries its own rows; unset in the release; used by experiments/M253-rows-chain.ps1 |
| `LLAMA_MT_PROMPT_RING` | mt-block | T | - |  | llama.cpp/src/llama-moe-cache.cpp:2713 | the expert cache's (llama-moe-cache, the lab's 122B on one PC): inert in mt-block, which never sets moe_cache_size; unset in the release; no script of the lab names it now (its round set it by hand) |
| `LLAMA_MT_PROMPT_W` | mt-block | T | - |  | llama.cpp/src/llama-moe-cache.cpp:3336 | the expert cache's (llama-moe-cache, the lab's 122B on one PC): inert in mt-block, which never sets moe_cache_size; unset in the release; no script of the lab names it now (its round set it by hand) |
| `LLAMA_MT_REFRESH` | mt-block | T | - |  | llama.cpp/src/llama-moe-cache.cpp:2725 | the expert cache's (llama-moe-cache, the lab's 122B on one PC): inert in mt-block, which never sets moe_cache_size; unset in the release; no script of the lab names it now (its round set it by hand) |
| `LLAMA_MT_REFRESH_STEP` | mt-block | T | - |  | llama.cpp/src/llama-moe-cache.cpp:2728 | the expert cache's (llama-moe-cache, the lab's 122B on one PC): inert in mt-block, which never sets moe_cache_size; unset in the release; no script of the lab names it now (its round set it by hand) |
| `LLAMA_MT_RESEAT` | mt-block | T | - |  | llama.cpp/src/llama-moe-cache.cpp:515 | the expert cache's (llama-moe-cache, the lab's 122B on one PC): inert in mt-block, which never sets moe_cache_size; unset in the release; used by experiments/r52-tail-samples.ps1 |
| `LLAMA_MT_RESEAT_EARLY` | mt-block | T | - |  | llama.cpp/src/llama-moe-cache.cpp:518 | the expert cache's (llama-moe-cache, the lab's 122B on one PC): inert in mt-block, which never sets moe_cache_size; unset in the release; used by experiments/r52-tail-samples.ps1 |
| `LLAMA_MT_RING_AHEAD` | mt-block | T | - |  | llama.cpp/src/llama-moe-cache.cpp:2706 | the expert cache's (llama-moe-cache, the lab's 122B on one PC): inert in mt-block, which never sets moe_cache_size; unset in the release; no script of the lab names it now (its round set it by hand) |
| `LLAMA_MT_RING_AUTO_TOKENS` | mt-block | T | - |  | llama.cpp/src/llama-moe-cache.cpp:2709 | the expert cache's (llama-moe-cache, the lab's 122B on one PC): inert in mt-block, which never sets moe_cache_size; unset in the release; no script of the lab names it now (its round set it by hand) |
| `LLAMA_MT_RS_SEQ` | mt-block | T | - |  | llama.cpp/src/llama-context.cpp:288 | the lab's llama-server runs (the chain over RPC, its draft, the rows between devices, the card kept awake): mt-block carries its own rows; unset in the release; used by experiments/r07-7-draft-local.ps1 |
| `LLAMA_MT_SETTINGS_FILE` | mt-block | T | - |  | llama.cpp/src/llama.cpp:388 | the lab switch of D26 (round 502's change, built in round 798; in the release's llama patch since its version r798, tools/release/llama/llama-8bed7cf-r798.patch, which the profile's sources name since dae65aae; the same four lines in its version r913, named since round 873): llama.dll reads `<model file>.mt` beside a model it loads, and sets each LLAMA_MT_* line of it the environment does not set, only when this is exactly 1; never in a profile (it would reopen D26 past RP-I1), unset in the release by the clean environment; set by the lab's chat scripts (chat/*.ps1, round 798) |
| `LLAMA_MT_SPIN` | mt-block | T | - |  | llama.cpp/src/llama-context.cpp:3262 | the lab's llama-server runs (the chain over RPC, its draft, the rows between devices, the card kept awake): mt-block carries its own rows; unset in the release; used by experiments/r52-tail-samples.ps1 |
| `LLAMA_MT_SPLIT` | mt-block | I | - |  | llama.cpp/src/llama-context.cpp:4343, llama.cpp/src/llama-model.cpp:2010, mt-block.cpp:413 | set to 0 by mt-block itself before every load (load(): the llama-server chain's expert split never in mt-block); the lab's chat settings set it for llama-server |
| `LLAMA_MT_THREADS` | mt-block | T | - |  | llama.cpp/src/llama-moe-cache.cpp:1520 | the expert cache's (llama-moe-cache, the lab's 122B on one PC): inert in mt-block, which never sets moe_cache_size; unset in the release; used by experiments/M253-rows-chain.ps1 |
| `LLAMA_MT_VISITORS` | mt-block | T | - |  | llama.cpp/src/llama-moe-cache.cpp:2289 | the expert cache's (llama-moe-cache, the lab's 122B on one PC): inert in mt-block, which never sets moe_cache_size; unset in the release; no script of the lab names it now (its round set it by hand) |
| `LLAMA_MT_WAKE` | mt-block | T | - |  | llama.cpp/src/llama-context.cpp:3279, llama.cpp/src/llama-context.cpp:3283 | the lab's llama-server runs, round 127b (the chain over RPC, its draft, the rows between devices, the card kept awake): mt-block carries its own rows; unset in the release; used by experiments/M253-rows-chain.ps1 |
| `LLAMA_MT_WAKE_GAP_US` | mt-block | T | - |  | llama.cpp/src/llama-context.cpp:3239 | the lab's llama-server runs, round 130 (the chain over RPC, its draft, the rows between devices, the card kept awake): mt-block carries its own rows; unset in the release; used by experiments/r52-tail-samples.ps1 |
| `LLAMA_MT_WARM` | mt-block | T | - |  | llama.cpp/src/llama-moe-cache.cpp:1643 | the expert cache's (llama-moe-cache, the lab's 122B on one PC): inert in mt-block, which never sets moe_cache_size; unset in the release; used by experiments/M253-rows-chain.ps1 |
| `LLAMA_MT_WARM_FLOOR_MB` | mt-block | T | - |  | llama.cpp/src/llama-moe-cache.cpp:1648 | the expert cache's (llama-moe-cache, the lab's 122B on one PC): inert in mt-block, which never sets moe_cache_size; unset in the release; used by experiments/r52-tail-samples.ps1 |
| `LLAMA_MT_WARM_IDLE_S` | mt-block | T | - |  | llama.cpp/src/llama-moe-cache.cpp:1651 | the expert cache's (llama-moe-cache, the lab's 122B on one PC): inert in mt-block, which never sets moe_cache_size; unset in the release; used by experiments/r52-tail-samples.ps1 |
| `LLAMA_MT_WIRE` | mt-block | T | - |  | llama.cpp/src/models/qwen35moe.cpp:218 | the lab's llama-server runs (the chain over RPC, its draft, the rows between devices, the card kept awake): mt-block carries its own rows; unset in the release; used by experiments/M253-rows-chain.ps1 |
| `LLAMA_MT_WIRE_PROMPT` | mt-block | T | - |  | llama.cpp/src/models/qwen35moe.cpp:224 | the lab's llama-server runs (the chain over RPC, its draft, the rows between devices, the card kept awake): mt-block carries its own rows; unset in the release; used by experiments/M253-rows-chain.ps1 |
| `LLAMA_MT_WIRE_PROMPT_MIN` | mt-block | T | - |  | llama.cpp/src/models/qwen35moe.cpp:225 | the lab's llama-server runs (the chain over RPC, its draft, the rows between devices, the card kept awake): mt-block carries its own rows; unset in the release; no script of the lab names it now (its round set it by hand) |
| `MT_BLOCK_BATCH` | mt-block | R | - | `unset (off)` | mt-block.cpp:6668 | batching off by default (round 177, open item E-05) |
| `MT_BLOCK_BEACON` | mt-block | P | member, head-serve | `{files}/beacon.json` | mt-block.cpp:3537 | the release's beacon file (block-layer-spec 8p, 8n.1; hs-o3-design 11.4): the chains and keys a member's witness and head-serve check a beacon round by, read with each configuration (64 KiB at most); a file not there or not readable: the configuration without it; shipped in the CPU set since round 790 (the commit's tools\release\beacon.json, taken by mtwit::cfg_of and blst's key checks at the collect; unsigned until the release is signed); round 579; `{files}` since round P98 (program-spec 98.2: a Mac bundle's Contents/Resources, `{bin}` elsewhere) |
| `MT_BLOCK_BUDGET_MS` | mt-block | R | - | `unset (0: no budget)` | mt-block.cpp:10888, mt-block.cpp:12396 | the chooser's step budget; the speeds' budgets are stage B (program-spec 9.1b) |
| `MT_BLOCK_CANDIDATES` | mt-block | T | - |  | mt-block.cpp:10843, mt-block.cpp:11301 | the lab's candidates file; the network's candidates are mt-node's cards; used by mt-block/suite/run_suite.py |
| `MT_BLOCK_CARDS` | mt-block | P | head-serve | `{data}/D/cards` | mt-block.cpp:10843, mt-block.cpp:10877 | the node's --dir-cards view; since round 450 (v2.163, HS-O1) read by head-serve only for an open with `choose` (HS-I24): its cards within the reach are the candidates (HS-I23) |
| `MT_BLOCK_CARDS_POLL_MS` | mt-block | R | - | `unset (1000)` | mt-block.cpp:11704 | the cards folder read every second (directory-spec 10.3) |
| `MT_BLOCK_CARD_D` | mt-block | T | - |  | mt-block.cpp:4121 | the lab's proof difficulty; the network's D_MIN_NET otherwise; used by mt-block/suite/run_suite.py |
| `MT_BLOCK_CARD_DMIN` | mt-block | T | - |  | mt-block.cpp:10578, mt-block.cpp:11688 | the lab's card minimums; used by mt-block/suite/run_suite.py |
| `MT_BLOCK_CARD_KIND` | mt-block | T | - |  | mt-block.cpp:4122, mt-block.cpp:10579 | the lab's proof kind (with MT_BLOCK_CARD_D); used by mt-block/suite/run_suite.py |
| `MT_BLOCK_CARD_MARGIN_MB` | mt-block | R | - | `unset (320)` | mt-block.cpp:3659 | the card's own margin (plan 07.13; 320 MB until plan 01.5's G4); not the RAM guard's figure |
| `MT_BLOCK_CARD_OUT` | mt-block | P | member | `{card_out}` | mt-block.cpp:4113 | the member's hand-over card for mt-node's --dir-own (directory-spec 10.1); since round 389 `{card_out}` (4.2): empty for a member for asking whose offer says public true, so it writes none (LA-R1) |
| `MT_BLOCK_CARD_RESERVE_MB` | mt-block | T | - |  | mt-block.cpp:3712 | stands for the card's measured reserve (plan 07.13); used by mt-block/patches/r07-13-card-budget.py and mt-block/suite/test_own_card.py (EC2, round 846) |
| `MT_BLOCK_CARD_TTL` | mt-block | T | - |  | mt-block.cpp:4124 | the card's life; 300 s is the rule; used by mt-block/patches/r03-3-dmin.py |
| `MT_BLOCK_CHEAT` | mt-block | T | - |  | mt-block.cpp:6813 | a member that cheats, for the head's checks; used by mt-block/suite/run_suite.py |
| `MT_BLOCK_CHECK` | mt-block | T | - |  | mt-block.cpp:12522 | the check's draw forced (always, never, a chance); used by mt-block/suite/run_suite.py |
| `MT_BLOCK_CHECK_SEED` | mt-block | T | - |  | mt-block.cpp:12523 | the check's draw seeded; used by mt-block/suite/run_suite.py |
| `MT_BLOCK_CHOOSE` | mt-block | R | - | `unset (0)` | mt-block.cpp:10876, mt-block.cpp:12371 | the chooser (chain-spec 19.3): since round 450 head-serve's open with `choose` turns it on itself (19.3c); the variable stays `mt-block head`'s lab switch |
| `MT_BLOCK_CHOOSE_BAND` | mt-block | R | - | `unset (0.05)` | mt-block.cpp:10887, mt-block.cpp:12395 | the chooser's band |
| `MT_BLOCK_CHUNK` | mt-block | R | - | `unset (64)` | mt-block.cpp:6669 | a fixed chunk (D4, 14 Nov: never by load) |
| `MT_BLOCK_CMP` | mt-block | T | - |  | mt-block.cpp:10947, mt-block.cpp:11262 | a lab measure (refused with a tail); used by mt-block/suite/run_suite.py |
| `MT_BLOCK_COUNTERS` | mt-block | W | - | `{data}/D/counters` | mt-block.cpp:16217 | the means' counters (latency-observability B4.3); waits for the engine's agg.in writer (runner-spec 12) |
| `MT_BLOCK_CPU_ONLY` | mt-block | O | member, head-serve | `{cpu_only}` | mt-block.cpp:360 | 1 on a device whose owner said not to use its card (decision 232; round 409, block-layer-spec 8c, CB-I4: NGL 0, the CPU library alone, nothing registered); left out otherwise |
| `MT_BLOCK_CTX` | mt-block | R | - | `unset (2048)` | mt-block.cpp:11387, mt-block.cpp:12134 | the conversation's positions; its length is open item G.31 (HOLD); since v2.213 also read at the card event for its more_mb (round 842, block-layer-spec 8q HS3.3e1 (6)) |
| `MT_BLOCK_CUTS` | mt-block | T | - |  | mt-block.cpp:10855, mt-block.cpp:10855 | the layout's cuts, every block's first layer but the first's (SC-1); head-serve takes them in `open`; SC-1 taken out of the profile on 27 Nov (3.4): the lab's `mt-block head` only, used by mt-block/suite/run_suite.py |
| `MT_BLOCK_DELAY_MS` | mt-block | T | - |  | mt-block.cpp:5218, mt-block.cpp:6500 | a slow member (tiers T1-T3); used by mt-block/suite/run_suite.py |
| `MT_BLOCK_DISK_PARTS` | mt-block | W | - |  | mt-block.cpp:4181 | the lab's stand-in for the program's D\disk.txt (block-layer-spec 8e); load_on_ask is 0 by default |
| `MT_BLOCK_ECONOMY` | mt-block | W | - | `unset (off)` | mt-wc.h:65 | v2.237 (round 968; block-layer-spec 8l): 1 turns the signed counts of work between a head and its members on, only with MT_BLOCK_ECONOMY_DIR and in a build that holds the path to the ledger (4.7); unset, no statement of it is reached. Waits: never tried, its values the rules' (section 10); no profile names it |
| `MT_BLOCK_ECONOMY_DIR` | mt-block | W | - | `unset (off)` | mt-wc.h:66 | v2.237 (round 968; block-layer-spec 8l): the folder mt-block and its node share for the counts (the node's --pay-work names the same one); empty, the counts stay off whatever MT_BLOCK_ECONOMY says. Waits with it |
| `MT_BLOCK_ECONOMY_REQUIRE` | mt-block | W | - | `unset (a join with no ticket is served, uncounted)` | mt-wc.h:68 | v2.237 (round 968; block-layer-spec 8l): 1 refuses a join with no ticket or a failed one; the owner's question (open items, section I, 17). Waits with MT_BLOCK_ECONOMY; used by mt-block/suite/test_wc.py |
| `MT_BLOCK_EVIDENCE` | mt-block | R | - | `unset (MT_BLOCK_TRUST + .evidence.jsonl)` | mt-block.cpp:11652, mt-block.cpp:11694 | the outvotes' record, beside the trust file |
| `MT_BLOCK_EVENTS` | mt-block | P | member | `1` | mt-block.cpp:6622 | the member's EV1 state lines (block-layer-spec 8j, N5; EVM-I1 to EVM-I5): one line a change, no address or word; the lines for people unchanged (EVM-I5) |
| `MT_BLOCK_EVIDENCE_DIR` | mt-block | P | head-serve | `{data}/D/evidence` | mt-block.cpp:11656 | the network's penalties from the records (plan 06.9); mt-node's --dir-evidence fills it; since v2.195 (round 767, block-layer-spec 8q HS3.3c1, CO-I9) a decoy forced by MT_BLOCK_TEST_DECOY writes its log and record under its `decoys\<id>\` (v2.201's mt-block.cpp:11815): a test switch only, so a release writes nothing there |
| `MT_BLOCK_EXAM` | mt-block | P | head-serve | `0` | mt-block.cpp:10843, mt-block.cpp:10937 | a named gap: closed before any device outside the lab serves real conversations (INV-13). Served conversations draw no exams yet (HS-O3); the one-shot head's draw is its own random, which decisions 162 (2) and 167 (4) rule out |
| `MT_BLOCK_EXAM_CHILD` | mt-block | I | - |  | mt-block.cpp:10817 | set by the head on its own decoy (child_env) |
| `MT_BLOCK_PLANNED_CARD` | mt-block | W | - | `unset (off)` | mt-block.cpp:387 | v2.247 (round 987; plan 12 part 2 Q-A, decision 302, CARD-I1): the PCI bus id of the engine's planned card; with two cards or more the model's only device in every load; unset: not bound (one line says so with two cards). Waits: never tried, and not before its trial and the owner's word (section 10) |
| `MT_BLOCK_FEED_COMPACT` | mt-block | W | - | `unset (off)` | mt-block.cpp:514 | v2.248 (round 989; chain-spec 27.10 (3), plan 12 part 2 Q-C): "1": a joiner of the star fed the log's settled part one row a position. Waits: never tried, and not before its trial and the owner's word (section 10) |
| `MT_BLOCK_RESUME_KEPT` | mt-block | W | - | `unset (off)` | mt-block.cpp:515 | v2.248 (round 989; chain-spec 27.10 (3), Q-C): "1": a pause whose let-go members are joined again by their kept addresses, fed from their kept input, in place of the chain replay. Waits: never tried, and not before its trial and the owner's word (section 10) |
| `MT_BLOCK_ROWS_BITS` | mt-block | W | - | `unset (off)` | mt-block.cpp:520 | v2.248 (round 989; chain-spec 27.11 stage 3, Q-C): "16": the head rounds rows sent and answers used to bfloat16 (the wire keeps 4 bytes); else 32. Waits: never tried, and not before its trial and the owner's word (section 10) |
| `MT_BLOCK_KV_TYPE` | mt-block | W | - | `unset (off)` | mt-block.cpp:6616 | v2.248 (round 989; chain-spec 27.11 stage 3, Q-C): "q8_0": a member's places' caches at q8_0; else f16. Waits: never tried, and not before its trial and the owner's word (section 10) |
| `MT_BLOCK_OWN_SYS_ROOM` | mt-block | W | - | `unset (off)` | mt-block.cpp:516 | v2.248 (round 989; block-layer-spec 8r, plan 12 part 2 Q-D, G.20 (f2)): "1": with no card register (Linux, macOS) the own run's experts rule reads the room the system gives. Waits: never tried, and not before its trial and the owner's word (section 10) |
| `MT_BLOCK_REACH_NETWORK` | mt-block | W | - | `unset (off)` | mt-block.cpp:16346 | v2.249 (round 990; block-layer-spec 8q round 990 (1), NET-I1 to NET-I3): "1": head-serve takes the open's reach `network`, a stranger's card (class 4) ranked after every own or friend's candidate that passes its rules; unset: `network` refused `not_built` as before. Waits: never tried, and not before its trial and the owner's word (section 10) |
| `MT_BLOCK_EXAM_VECTORS` | mt-block | W | - | `unset (off)` | mt-block.cpp:14119 | v2.249 (round 990; 8q HS3.4d, VEC-I1 to VEC-I3): "1": the chain's class vector counted at answer 1 (the figures' line kind `v`), a drawn decoy's vector drawn from them; used only with MT_BLOCK_EXAM_CHOOSE. Waits: never tried, and not before its trial and the owner's word (section 10) |
| `MT_BLOCK_SUMMARY` | mt-block | W | - | `unset (off)` | mt-block.cpp:16346 | v2.249 and v2.250 (rounds 990 and 991; chain-spec 27.11 stage 4, SUM-I1 to SUM-I4): "1": the resume entry `summary` taken, and before a cut a hidden answer summarizes the dropped turns, the event `summary` sent; what a person is shown changes (the request's wording PROVISIONAL, LN-M4 the gate). Waits: never tried, and not before its trial and the owner's word (section 10) |
| `MT_BLOCK_EXAM_RESUME` | mt-block | W | - | `unset (off)` | mt-block.cpp:7259 | v2.251 to v2.253 (round 992; block-layer-spec 8q round 992 (1), RSM-I1 to RSM-I6): "1": a drawn decoy's history kept and written at its planned process break as resume.keep, the next process resumes it by the text path (D6); his figures' `x rshape`. Waits: never tried, and not before its trial and the owner's word (section 10) |
| `MT_BLOCK_EXAM_ROWS` | mt-block | W | - | `unset (off)` | mt-block.cpp:7260 | v2.251 to v2.253 (round 992; 8q round 992 (2) (a), RR-I1 to RR-I5): "1": every stranger block's input rows of a decoy recorded as sent into rows-<block>.dnrr by the decoy's writer thread; the second reading not built. Waits: never tried, and not before its trial and the owner's word (section 10) |
| `MT_BLOCK_FOLLOW_RANK` | mt-block | W | - | `unset (off)` | mt-block.cpp:901 | v2.254 (round 994; later-phase-spec 1.10 (a), C0-I2): "1": D1's release goes in ascending Tc, a follower over the bar kept while its member says a free place; FOLLOW lines. Waits: never tried, and not before its trial and the owner's word (section 10) |
| `MT_BLOCK_FOLLOW_KEEP_MS` | mt-block | W | - | `unset (off)` | mt-block.cpp:902 | v2.254 (round 994; later-phase-spec 1.10 (a)): the bar of MT_BLOCK_FOLLOW_RANK in ms, 1,000 unset; read only with it. Waits: never tried, and not before its trial and the owner's word (section 10) |
| `MT_BLOCK_RESERVE` | mt-block | W | - | `unset (off)` | mt-block.cpp:903 | v2.254 (round 994; later-phase-spec 1.10 (c), block-layer-spec HELLO's replace fields): n (0 unset): n places of a member only a replacing join takes (HELLO "replace", "chain_of", "epoch"; one a head key a minute, no A5 proof), HELLO_OK's free less n; a head's replacing join carries the fields. Waits: never tried, and not before its trial and the owner's word (section 10) |
| `MT_BLOCK_TAKEOVER_LOG` | mt-block | W | - | `unset (off)` | mt-block.cpp:904 | v2.254 (round 994; later-phase-spec 1.10 (d), chain-spec 7): "1": one TAKEOVER line per takeover (warm, polite, cold, replay) after the next word's STEPTIME line. Waits: never tried, and not before its trial and the owner's word (section 10) |
| `MT_BLOCK_TIER_P90` | mt-block | W | - | `unset (off)` | mt-block.cpp:905 | v2.254 (round 994; later-phase-spec 6.8 (a)): "1": the tier test on the 90th percentile of a candidate's last 64 answer times (16 or more), an unsteady one last in its tier. Waits: never tried, and not before its trial and the owner's word (section 10) |
| `MT_BLOCK_RELOAD_FAULTS` | mt-block | W | - | `unset (off)` | mt-block.cpp:906 | v2.254 (round 994; later-phase-spec 6.8 (b)): n (0 unset: off): the member's major faults a second over n on two readings while serving: the places not in use withdrawn as 14b's LOW, a RELOAD line. Waits: never tried, and not before its trial and the owner's word (section 10) |
| `MT_BLOCK_EXAM_CHOOSE` | mt-block | W | - | `unset (off)` | mt-block.cpp:7261 | v2.243 (round 978; block-layer-spec 8q, HS3.4b): "1" lets a decoy choose its own members from its block's candidates in place of his given ones; a lab switch until the exams run. Waits: never tried; used by mt-block/suite/test_exams.py |
| `MT_BLOCK_EXAM_FIGURES` | mt-block | P | head-serve | `{data}/D/exam-figures.txt` | mt-block.cpp:11390 | head-serve's figures of its person's use (round 782, v2.204, block-layer-spec 8q HS3.3c3b1 and 8o; hs-o3-design 3.6, 8.3): the DNFIG1 file read before ready (missing: the prior alone; over 1 MB or not DNFIG1: moved to `<path>.bad`, said) and written once at the process's end through a temporary file moved over it; counts only (FIG-I10 to FIG-I12), since v2.205 (round 783) with the keyed tags of a new conversation's first turn and system text when the open carries `tagkey` (FIG-I13); unset, nothing is counted or written; its folder must exist; one head-serve at a time (AS-E2), one writer. In head-serve's entry since round 851's tools/release/patches/r851-profile-vars-unapplied.py, after the program session took the variable (hs-o3-design 8.3, 11.4); used by mt-block/suite/test_exams.py SX45a-SX45d and SX38a-SX38c |
| `MT_BLOCK_EXAM_KEEP_GB` | mt-block | T | - |  | mt-block.cpp:16269 | a lab switch: the RAM kept free before a decoy (8 GB); no decoy runs while MT_BLOCK_EXAM is 0; used by mt-block/patches/r06-5-schedule.py |
| `MT_BLOCK_EXAM_OUTCOME` | mt-block | W | - | `unset (off)` | mt-block.cpp:7258 | v2.243 (rounds 978 and 979; block-layer-spec 8q, HS3.5a's wiring): "1" keeps a decoy's outcome (its end's counts in a file of its folder before anything is signed, the states KEPT, OPEN, RECORDED, DONE) and starts the helper that takes up an outcome a process left unfinished; a lab switch until the exams run. Waits: never tried; used by mt-block/suite/test_exams.py |
| `MT_BLOCK_EXAM_PROJECTS` | mt-block | W | - | `unset (off)` | mt-block.cpp:14112 | v2.242 (round 976; block-layer-spec 8q HS3.3e3 (2), PRJ-I1): "1" gives a decoy a project and an opening from the registry, with a generator of its own; a lab switch until the exams run. Waits: never tried; MT_BLOCK_EXAM is 0 in the profile (INV-13); used by mt-block/suite/test_exams.py |
| `MT_BLOCK_EXAM_SEED` | mt-block | T | - |  | mt-block.cpp:11328, mt-block.cpp:16257 | the decoy's draws seeded; since v2.195 (round 767) also the turns of the decoy MT_BLOCK_TEST_DECOY forces (v2.201's mt-block.cpp:11826); used by mt-block/suite/run_suite.py and test_exams.py |
| `MT_BLOCK_EXAM_SEED_FILE` | mt-block | W | - |  | mt-block.cpp:11326, mt-block.cpp:16260 | the decoy generator's seed file; waits with the exams (HS-O3, decisions 162 (2) and 167 (4)); the file itself ships in the CPU set since round 790 (`{bin}/decoy-seed.txt`, the commit's tools\integrity\decoy-seed.txt, taken by DecoySeed::load and its slot checks at the collect), so the exams' release names it with no other build; since v2.195 (round 767) the decoy MT_BLOCK_TEST_DECOY forces takes its turns from it too (v2.201's mt-block.cpp:11815; not run without it) |
| `MT_BLOCK_EXAM_SHARE` | mt-block | P | head-serve | `{exam_share}` | mt-block.cpp:10710, mt-block.cpp:11108 | head-serve's exam share (hs-o3-design 8.3, block-layer-spec 8n; program-spec 81.2): the engine gives the release's {bin}/exam-share.txt when it is 1 to 600 characters of digits, `:` and `,`, else `0` (no exams); a text mt-block's parse refuses: no exams, said once (EXAM share refused); round 579; since v2.213 also read at the card event: more_mb is 0 with the share off (round 842, block-layer-spec 8q HS3.3e1 (6)) |
| `MT_BLOCK_EXAM_TEXT` | mt-block | T | - |  | mt-block.cpp:11321, mt-block.cpp:11322 | a decoy's turn from a file; used by mt-block/suite/run_suite.py |
| `MT_BLOCK_EXAM_THIRD_S` | mt-block | R | - | `unset (60)` | mt-block.cpp:11319 | a decoy's third's wait (integrity-spec 9.5) |
| `MT_BLOCK_EXAM_THREE` | mt-block | I | - |  | mt-block.cpp:11318 | set by the draw on its own decoy (or by a test) |
| `MT_BLOCK_EXPERTS_CPU` | mt-block | R | - | `unset (on: the experts in RAM; the own run (head "-"): decision 268's rule, block-layer-spec 8r)` | mt-block.cpp:215, mt-block.cpp:248, mt-block.cpp:411, mt-block.cpp:11036 | a planner's choice later for the network's paths (plan 07.13); 0 puts them on the card; given, it wins over decision 268's rule (EXC-I3, round 846) |
| `MT_BLOCK_FAKE` | mt-block | T | - |  | mt-block.cpp:6682, mt-block.cpp:6684 | the fake member (a test build only: /DMT_BLOCK_WITH_FAKE); used by run/test_run.py |
| `MT_BLOCK_FAKE_KIND` | mt-block | T | - |  | mt-block.cpp:6599 | the fake member's kind; used by mt-block/suite/run_suite.py |
| `MT_BLOCK_FAKE_MS` | mt-block | T | - |  | mt-block.cpp:6598 | the fake member's figures; used by mt-block/suite/run_suite.py |
| `MT_BLOCK_FAKE_NOISE` | mt-block | T | - |  | mt-block.cpp:6600 | the fake member's noise; used by mt-block/suite/run_suite.py |
| `MT_BLOCK_FLUSH` | mt-block | T | - |  | mt-block.cpp:11264 | SC-1: the engine follows the out file for the words, so every line is flushed; head-serve's words go on its standard output; SC-1 taken out of the profile on 27 Nov (3.4): the lab's `mt-block head` only, used by mt-block/suite/run_suite.py |
| `MT_BLOCK_FORCE` | mt-block | T | - |  | mt-block.cpp:11593, mt-block.cpp:12347 | forced words (write-correct-spec 5); used by mt-block/suite/run_suite.py |
| `MT_BLOCK_FREEZE_CMD` | mt-block | T | - |  | mt-block.cpp:12109 | round 169's fault hook (the lab's Mac); used by experiments/r169-mac-member.sh |
| `MT_BLOCK_OWN_KEYS` | mt-block | P | member | `{own_keys_file}` | mt-block.cpp:2707 | v2.235 (block-layer-spec 8s, decision 236): a member whose card backend cannot wipe serves its own key and this file's keys alone; given since the engine writes the file (program-spec 146, round P146); left out on a computer with no owner, and the member then serves its own key alone |
| `MT_BLOCK_FRIENDS` | mt-block | P | member, head-serve | `{friends_file}` | mt-block.cpp:2677, mt-block.cpp:11295 | the friends' keys: since v2.142 the member's while its offer says public false (member-offer-spec 18, O-R1), given since the engine's friends file (e1fe204); since round 450 head-serve's too: the reach `friends` takes these keys' cards (block-layer-spec 7z, HS-I23); the head's use for a tier (tiers-fairness-spec 7, stage B) waits for that stage |
| `MT_BLOCK_FULL_IDLE_S` | mt-block | T | - |  | mt-block.cpp:6181 | a full member's idle time shortened; used by mt-block/suite/run_suite.py |
| `MT_BLOCK_GAPS` | mt-block | T | - |  | mt-block.cpp:12341 | the steps' gaps written (the suite's NT2); used by mt-block/suite/run_suite.py |
| `MT_BLOCK_HEAD_NGL` | mt-block | O | head-serve | `{head_ngl}` | mt-block.cpp:11029 | 0 on a device whose owner said not to use its card (decision 232; round 407); left out otherwise: the head on the card when its room allows (plan 07.13) |
| `MT_BLOCK_HEAD_RAM_KEEP_GB` | mt-block | R | - | `unset (3)` | mt-block.cpp:11105 | the head's own RAM kept free (07.15, HR-I1); the guard's margin is chosen to match it (section 7) |
| `MT_BLOCK_HEAD_WARM` | mt-block | R | - | `unset (1: on)` | mt-block.cpp:11181 | the head's warm-up (HW-I1) |
| `MT_BLOCK_ID` | mt-block | T | - |  | mt-block.cpp:11252 | 0: members named by address (the lab's old members; KEY-I4); used by mt-block/suite/run_suite.py |
| `MT_BLOCK_IDLE_S` | mt-block | R | - | `unset (120)` | mt-block.cpp:5192, mt-block.cpp:6177 | an idle session's end |
| `MT_BLOCK_INFLIGHT` | mt-block | R | - | `unset (1)` | mt-block.cpp:6666 | the member's pipeline copies (M250); the pipeline waits for its runs (decision 188) |
| `MT_BLOCK_INLOG_DIR` | mt-block | W | - | `{inlog_dir}` | mt-inlog.h:53 | v2.240 (round 973; chain-spec 27.10 (2)): the folder of the head's sealed spill of its kept input; a folder given turns the spill on, none keeps every row in RAM as before. Waits for its trial and the owner's word: 4.2 holds the placeholder since round P149 and no row of the profile uses it; used by mt-block/suite/test_inlog.py |
| `MT_BLOCK_INLOG_MB` | mt-block | R | - | `unset (256)` | mt-inlog.h:52 | v2.240 (round 973; chain-spec 27.10 (2)): the kept input's bound in RAM, an equal share a block; it acts only with MT_BLOCK_INLOG_DIR (no folder: nothing is spilled, whatever the figure) |
| `MT_BLOCK_JOIN` | mt-block | T | - |  | mt-block.cpp:12090 | a test hook: a member joined at a step; used by mt-block/suite/run_suite.py |
| `MT_BLOCK_JOURNAL` | mt-block | T | - |  | mt-block.cpp:11595, mt-block.cpp:12149 | the lab's resume across head restarts; head-serve refuses it and resumes from the engine's history (`resume`); used by mt-block/suite/run_suite.py |
| `MT_BLOCK_KEEP_WARM` | mt-block | R | - | `unset (on with a card)` | mt-block.cpp:6762 | the card kept awake (plan 07.12); the offer's keep_warm false stops it |
| `MT_BLOCK_KEY_AGES` | mt-block | P | member | `{key_ages_file}` | mt-block.cpp:2922 | v2.238 (round 970; directory-spec 10.16): the days each key was seen, read from the file this computer's node writes in place of this run's own memory; given since round P148 (program-spec 157); without MT_BLOCK_NEWCOMERS (not in the profile: A9 off) no age decides whom the member serves first |
| `MT_BLOCK_KEY_FILE` | mt-block | P | member, head-serve | `{data}/keys/device.key` | mt-block.cpp:2865, mt-block.cpp:4125 | one device key (P-I15; link-security-spec 9d-9e: the protected form) |
| `MT_BLOCK_KILL_CMD` | mt-block | T | - |  | mt-block.cpp:12109 | round 169's fault hook (the lab's Mac); used by experiments/r169-checks.sh |
| `MT_BLOCK_LAG` | mt-block | R | - | `unset (4)` | mt-block.cpp:11261 | the followers' lag |
| `MT_BLOCK_LAST_WAIT_MS` | mt-block | R | - | `unset (5000)` | mt-block.cpp:9342 | the last word's wait |
| `MT_BLOCK_LAYOUT` | mt-block | T | - |  | mt-block.cpp:10822 | the model's layout file (plan 04.7; SC-1); head-serve takes it in `open`; SC-1 taken out of the profile on 27 Nov (3.4): the lab's `mt-block head` only, used by mt-block/suite/run_suite.py |
| `MT_BLOCK_LINE_LEAD` | mt-block | T | - |  | mt-block.cpp:11869 | a lab switch, never set by the program (chain-spec 21.7); used by mt-block/suite/run_suite.py |
| `MT_BLOCK_LINE_MB` | mt-block | T | - |  | mt-block.cpp:3013 | stands for the line's commitment C; used by mt-block/suite/run_suite.py |
| `MT_BLOCK_LOCAL` | mt-block | T | - |  | mt-block.cpp:10865, mt-block.cpp:10936 | the lab's fallback (refused with a layout); used by mt-block/suite/run_suite.py |
| `MT_BLOCK_LOCAL_CARDS` | mt-block | P | member, head-serve | `{local_cards}` | mt-block.cpp:4113, mt-block.cpp:11726 | the local cards' folder, {data}/D/local (decision 260, block-layer-spec 8m; program-spec 81.1): a member writes its local card there, head-serve's choose reads them beside the view's; the block-id one-shot gets none; round 579 |
| `MT_BLOCK_MAX` | mt-block | R | - | `unset (3)` | mt-block.cpp:9976, mt-block.cpp:11298 | the live members a block at most |
| `MT_BLOCK_MEM_MARGIN_GB` | mt-block | R | - | `unset (0.8)` | mt-block.cpp:253 | the member's fit margin on the card (round 170); not the RAM guard's figure |
| `MT_BLOCK_MINVER` | mt-block | P | member, head-serve | `{data}/D/minver.txt` | mt-block.cpp:863 | the network's minimum-version statement's file, shared with mt-node's --minver (link-security-spec 9c) |
| `MT_BLOCK_MIN_RATE_KBS` | mt-block | R | - | `unset (64)` | mt-block.cpp:2035 | a message's slowest rate (I14) |
| `MT_BLOCK_MODELS_STATUS` | mt-block | P | head-serve | `{data}/D/models.status` | mt-block.cpp:10981 | mt-node's models.status (directory-spec 12b; block-layer-spec 9b) |
| `MT_BLOCK_MSG_FLOOR_S` | mt-block | R | - | `unset (10)` | mt-block.cpp:2034 | a message's floor (I14) |
| `MT_BLOCK_MTP` | mt-block | P | head-serve | `auto` | mt-block.cpp:421, mt-block.cpp:10886 | the guesser on the asking device (decisions 103-105); its count chosen at the chain's start (plan 07.11); k = 2 while the program's table is empty |
| `MT_BLOCK_MTP_FLIP` | mt-block | T | - |  | mt-block.cpp:12331 | PM2 (write-correct-spec 10.11): the answer's word numbers at which MTP's fresh guess is replaced, each once; since round 952 (v2.231) the value "every" replaces every fresh guess, each time it is made, with one line "PIPE: MT_BLOCK_MTP_FLIP=every (a test switch): ..."; used by mt-block/suite/test_pipe_head.py (PM2, FB1-FB4) |
| `MT_BLOCK_MTP_P` | mt-block | W | - |  | mt-block.cpp:12051 | the program's table of MTP hits, owed by plan 07.4 (block-layer-spec 7) |
| `MT_BLOCK_NETS` | mt-block | T | - |  | mt-block.cpp:8239 | the lab's networks file; used by mt-block/suite/run_suite.py |
| `MT_BLOCK_NEWCOMERS` | mt-block | T | - |  | mt-block.cpp:2861 | a lab switch, off until round 196's verdict; used by mt-block/suite/run_suite.py |
| `MT_BLOCK_NGL` | mt-block | O | member | `{ngl}` | mt-block.cpp:6632, mt-block.cpp:6688 | the planner's: 99 with a usable card, 0 without (F40) |
| `MT_BLOCK_NODE_CTL` | mt-block | P | member, head-serve | `{ctl}` | mt-block.cpp:4251, mt-block.cpp:13170 | the node's control address: the member's meter, the head's region step and its load-ask at a pause; with a token a loopback address only (block-layer-spec 8h; round 382, N7) |
| `MT_BLOCK_NODE_CTL_TOKEN` | mt-block | P | member, head-serve | `{ctl_token_file}` | mt-block.cpp:2774 | the node's control token, the engine's file of this start (link-spec 11; block-layer-spec 8h: TOK-I1 to TOK-I3; round 382, N7); read again at each control connection from v2.144 (round 386, b3edb44) |
| `MT_BLOCK_NOROOM_S` | mt-block | T | - |  | mt-block.cpp:11304 | the rule is 30 s; used by mt-block/suite/run_suite.py |
| `MT_BLOCK_OBSERVE` | mt-block | T | - |  | mt-block.cpp:6815 | plan 06.6; used by mt-block/suite/run_suite.py |
| `MT_BLOCK_OFFER` | mt-block | P | member, head-serve | `{data}/keys/device.key.offer` | mt-block.cpp:6640, mt-block.cpp:14218 (v2.205; 4927 at v2.141) | the owner's offer, read every 2 s (member-offer-spec 12); the key file's .offer is also the default. Since v2.203 (round 779, block-layer-spec 8q HS3.3c3a (1) (b), hs-o3-design 3.4 (3)) head-serve reads it too, its name once a process, for its decoy gate: the file's stop_why (battery, temperature, full_screen and meter close the gate; pause, idle, window and schedule hold; stop_now with no stop_why closes), its stat at every read and its bytes on a change or every 2 s; there no key file's .offer default (unset or no file: the gate holds); reached only under MT_BLOCK_TEST_DECOY=1 until HS3.3c3b2. head-serve's entry since round 851's tools/release/patches/r851-profile-vars-unapplied.py, after the program session took the variable (hs-o3-design 8.3, 11.4, read only); used at head-serve by mt-block/suite/test_exams.py SX44a-SX44f, SX18a and SX22a |
| `MT_BLOCK_OPENINGS` | mt-block | R | - | `unset (0: off)` | mt-block.cpp:6667 | off by default, a decision (plan 05.11) |
| `MT_BLOCK_OPENINGS_FILE` | mt-block | W | - |  | mt-block.cpp:11615 | the release's openings until 05.9's targets carry them (a named stand-in); openings are off |
| `MT_BLOCK_OWN_EVERY_H` | mt-block | R | - | `unset (6)` | mt-block.cpp:5175 | the member's own test every 6 h (10.6) |
| `MT_BLOCK_PAGING_PAGES` | mt-block | R | - | `unset (100)` | mt-block.cpp:4269 | the paging watch (member-offer-spec 14b); 0 would turn it off: never in a profile |
| `MT_BLOCK_PARK_RAM` | mt-block | R | - | `unset (on)` | mt-block.cpp:15815, mt-block.cpp:16107 | T_PARK sent (decision 143); 0 sends none |
| `MT_BLOCK_PARK_RAM_S` | mt-block | R | - | `unset (600)` | mt-block.cpp:5236 | a member's RAM park (chain-spec 25) |
| `MT_BLOCK_PARK_S` | mt-block | R | - | `unset (300)` | mt-block.cpp:13706 | a member's wait between turns (chain-spec 23.6) |
| `MT_BLOCK_PARTS` | mt-block | T | - |  | mt-block.cpp:11265 | an observability switch (plan 07.5); used by mt-block/suite/test_pipe_head.py |
| `MT_BLOCK_PAUSE_KEEP_S` | mt-block | R | - | `unset (110)` | mt-block.cpp:12538 | a pause's keep (chain-spec 23.3) |
| `MT_BLOCK_PAUSE_MAX_S` | mt-block | R | - | `unset (600)` | mt-block.cpp:12539 | a pause's end: not available (chain-spec 23.3) |
| `MT_BLOCK_PER_HEAD` | mt-block | R | - | `unset (2)` | mt-block.cpp:2392 | one head key's places at a member (I17) |
| `MT_BLOCK_PIPE` | mt-block | R | - | `unset (1)` | mt-block.cpp:10842, mt-block.cpp:10935 | D = 1; the pipeline waits for its runs (decision 188); head-serve refuses 2 or more |
| `MT_BLOCK_PLACES` | mt-block | R | - | `unset (4)` | mt-block.cpp:6636 | the owner's offer gives the places at the start and every 2 s |
| `MT_BLOCK_PLACE_CTX` | mt-block | R | - | `unset (MT_BLOCK_CTX's when above 2048, else 2048)` | mt-block.cpp:6627 | a member's positions a place, C_place (chain-spec 27.4, round 517): a multiple of 256 from 2,048 to 262,144 or the member does not start; the release names neither it nor MT_BLOCK_CTX; used by mt-block/suite/run_suite.py; round 579 |
| `MT_BLOCK_PREEMPT` | mt-block | T | - |  | mt-block.cpp:2862 | a lab switch, off until round 196's verdict; used by mt-block/suite/run_suite.py |
| `MT_BLOCK_PREFIX_FILE` | mt-block | T | - |  | mt-block.cpp:11579, mt-block.cpp:11597 | the lab's fixed prefix; head-serve refuses it; used by mt-block/suite/run_suite.py |
| `MT_BLOCK_PRESSURE_S` | mt-block | T | - |  | mt-block.cpp:11308 | the rule is 60 s; used by mt-block/suite/run_suite.py |
| `MT_BLOCK_PROBE` | mt-block | T | - |  | mt-block.cpp:10843, mt-block.cpp:11303 | D1's probe, a lab discovery source; used by mt-block/suite/run_suite.py |
| `MT_BLOCK_PROMOTE` | mt-block | R | - | `unset (on)` | mt-block.cpp:11299 | R2 |
| `MT_BLOCK_PROMPT_FILE` | mt-block | T | - |  | mt-block.cpp:11350, mt-block.cpp:16333 | SC-1: the whole conversation as its prompt, in {data}/run (its plain text on disk while the head reads it: a named cost of SC-1; head-serve refuses it); SC-1 taken out of the profile on 27 Nov (3.4): the lab's `mt-block head` only, used by mt-block/suite/run_suite.py |
| `MT_BLOCK_PROMPT_MARKS` | mt-block | T | - |  | mt-block.cpp:11348 | a lab switch (round 382, HS-O4): a prompt file read with the template's special words, as v2.141 read it; never with an exam or head-serve; used by mt-block/suite/test_public.py (T1) |
| `MT_BLOCK_PROVEN_FILE` | mt-block | P | head-serve | `{proven_file}` | mt-block.cpp:7713 | v2.238 (round 970): the head's file of the keys whose proofs it checked, read at its start and written as it checks; given since round P148 (program-spec 157) as the head's own file in the data folder, never the node's own D/proven |
| `MT_BLOCK_REDO_INFLIGHT` | mt-block | W | - |  | mt-block.cpp:12506 | decision 188: the fixed path, off until its runs pass |
| `MT_BLOCK_REGION_MS` | mt-block | R | - | `unset (40)` | mt-block.cpp:13170 | the core plan's 40 ms |
| `MT_BLOCK_RELEASE_KEY` | mt-block | T | - |  | mt-block.cpp:844, mt-block.cpp:860 | the lab's and the tests' key (update-trust-spec 3d); a release takes release-keys.txt and the built-in list; used by mt-block/suite/run_suite.py |
| `MT_BLOCK_RELEASE_KEYS` | mt-block | P | member, head-serve | `{data}/updates/release-keys.txt` | mt-block.cpp:861 | the release-keys file's path (update-trust-spec 3d): the engine writes it there after each verified refresh since dn-engine 0.1.86 (program-spec 98.5, MB-I4: never beside the program, where it broke a Mac bundle's seal and an update took it away; mt-block's own folder cannot be read on the Mac); a file not there: the built-in list (CK-4); round P98 |
| `MT_BLOCK_REPLAY_AHEAD` | mt-block | R | - | `unset (8)` | mt-block.cpp:12528 | the journal's steps ahead |
| `MT_BLOCK_REPROBE_S` | mt-block | T | - |  | mt-block.cpp:11305 | the rule is 60 s; used by mt-block/suite/run_suite.py |
| `MT_BLOCK_RESUME` | mt-block | T | - |  | mt-block.cpp:11596, mt-block.cpp:12150 | the lab's resume from a journal; head-serve refuses it; used by mt-block/suite/run_suite.py |
| `MT_BLOCK_RING` | mt-block | T | - |  | mt-block.cpp:10891, mt-block.cpp:11213 | a lab switch; the star is the default (plan 04.4); used by mt-block/suite/run_suite.py |
| `MT_BLOCK_RING_WAIT` | mt-block | T | - |  | mt-block.cpp:13274 | a lab switch with the ring: FORMING, 5 s at most, before step 0 (chain-spec 17.9c; round 466 removed step 4's stale "not built" line); used by mt-block/suite/run_suite.py |
| `MT_BLOCK_ROUTES` | mt-block | T | - |  | mt-block.cpp:5380 | a lab file of routes; used by mt-block/suite/run_suite.py |
| `MT_BLOCK_RPC` | mt-block | T | - |  | mt-block.cpp:250, mt-block.cpp:434 | the lab chain's RPC device (the Mac); not the network's member (runner-spec 11); used by experiments/r154c-ten.sh |
| `MT_BLOCK_RS` | mt-block | P | member | `3` | mt-block.cpp:543, mt-block.cpp:5306 | guesses taken back at the member: the head's auto count is at most rs - 1, and k = 2 while the program's table is empty (D.11); the head raises its own to 8 |
| `MT_BLOCK_SELFTEST_UNSET` | mt-block | I | - |  | mt-block.cpp:17259 | the selftest's own check of mt_unsetenv |
| `MT_BLOCK_SHARE_WEIGHTS` | mt-block | T | - |  | mt-block.cpp:296 | the lab's shared weights: a mapped file, which P-I22 and decision 200 keep out of a release; used by mt-block/suite/mem_head.py |
| `MT_BLOCK_SHORTEN` | mt-block | R | - | `unset (on)` | mt-block.cpp:12267 | the shortened conversation (chain-spec 23.5); 0 a lab switch |
| `MT_BLOCK_SPEC` | mt-block | X | - |  | mt-block.cpp:11198, mt-block.cpp:11199 | the old guesser (a draft model); the guesser is MTP only (decision 103). Proposal: remove it in plan 08's cleanup |
| `MT_BLOCK_SPEC_RULE` | mt-block | X | - |  | mt-block.cpp:12274 | the old guesser's rule (round 151); dead with MT_BLOCK_SPEC |
| `MT_BLOCK_STATUS_OUT` | mt-block | P | head-serve | `{status_file}` | mt-block.cpp:10980 | the head's status lines (block-layer-spec 9b): WRITING, PAUSED, RESUMED, ENDED, REFUSED |
| `MT_BLOCK_STEP_IDLE_S` | mt-block | T | - |  | mt-block.cpp:6180 | a step's idle time shortened; used by mt-block/suite/run_suite.py |
| `MT_BLOCK_TAIL` | mt-block | R | - | `unset (the open's tail)` | mt-block.cpp:10841, mt-block.cpp:10856 | the model's tail on the asking device (decision 101; chain-spec 20.2); head-serve's `open` carries no tail, so it comes from here (difference D11); since the engine 0.1.41 (P35 part 3, 27 Nov) its open carries the tail, so the profile gives none (D11 closed); the fallback is used by mt-block/suite/test_child_contract.py |
| `MT_BLOCK_TEST_ANSWER_DELAY_MS` | mt-block | T | - |  | mt-block.cpp:6502 | a test switch of HS3.3c2's cases (round 777, v2.202, block-layer-spec 8q, BYE-I1), read by a member: MS[:N[:K]] holds the N-th joined session's answers (0: every session) from its K-th step by MS ms (1 to 600,000), or MS:N:pK (round 917, v2.228, 8q HS3.3e2d (8) (ii); K 1 or more) only its answer to that session's K-th message of more than 8 rows; a malformed value said on stderr and not used; so that a member's answer reaches a session the head has parked after its BYE, or a later turn's prompt meets his op; used by mt-block/suite/test_exams.py SX25i (tests owed 272; its ten passes, 279), SX41n (3000:2:p2) and SX41q (3000:2:p1) |
| `MT_BLOCK_TEST_BACKDATE` | mt-block | T | - |  | mt-block.cpp:10716 | a test switch of HS-O3's exams (rounds 673-681; hs-o3-design 7); used by mt-block/suite |
| `MT_BLOCK_TEST_BAD_COUNT` | mt-block | T | - |  | mt-wc.h:302 | a test switch (named in the code; round 968, v2.237; block-layer-spec 8l): 1 makes every count's signature wrong; read only where the counts are on (MT_BLOCK_ECONOMY); used by mt-block/suite/test_wc.py |
| `MT_BLOCK_TEST_BAD_VOTE_SIG` | mt-block | T | - |  | mt-block.cpp:6203 | a test switch; used by mt-block/suite/run_suite.py |
| `MT_BLOCK_TEST_BEACON` | mt-block | T | - |  | mt-block.cpp:3531, mt-block.cpp:3575 | a test switch of HS-O3's exams (rounds 673-681; hs-o3-design 7); used by mt-block/suite |
| `MT_BLOCK_TEST_BOOTID` | mt-block | T | - |  | mt-block.cpp:3552 | a test switch of HS-O3's exams (rounds 673-681; hs-o3-design 7); used by mt-block/suite |
| `MT_BLOCK_TEST_BUFS` | mt-block | T | - |  | mt-block.cpp:481 | a test switch of round 913b (v2.226, block-layer-spec 7 (b) (29), (30), HR-I9), read once by a head: 1 lists in the head's log only (stderr; never an event, nothing to the program) its dry run's figures by context (compute and state bytes by buffer type, output bytes) and, when its contexts are made, at ready, at each answer's end and at a decoy's end, each context's buffers by owner (the context, compute, state or output, llama.cpp's buffer name, base and size), through llama_mt_context_buffers, the hook of round 913b's llama.dll; any other value or unset: nothing; it changes no context, event, answer or line but the listing's own; used by mt-block/suite/test_head_serve.py (HS25e) and experiments\r913b-lstall.py |
| `MT_BLOCK_TEST_C4_P` | mt-block | T | - |  | mt-block.cpp:12715 | a test switch; used by mt-block/suite/run_suite.py |
| `MT_BLOCK_TEST_CLOCK_MS` | mt-block | T | - |  | mt-block.cpp:3548 | a test switch of HS-O3's exams (rounds 673-681; hs-o3-design 7); used by mt-block/suite |
| `MT_BLOCK_TEST_CONV` | mt-block | T | - |  | mt-block.cpp:11255 | a test switch; used by mt-block/suite/run_suite.py |
| `MT_BLOCK_TEST_CONV_SELF` | mt-block | T | - |  | mt-block.cpp:13861 | a test switch of HS3.3b (round 762, block-layer-spec 8q): with MT_BLOCK_TEST_HPARK_SELF=1, head-serve's conversation object out and a fresh one live in each WAITING, then his back (without HPARK_SELF: ignored, said once); used by mt-block/suite/test_exams.py |
| `MT_BLOCK_TEST_CONV_SELF_MS` | mt-block | T | - |  | mt-block.cpp:13862 | a test switch of HS3.3b (round 762): how long the fresh object is held live, 0 to 60,000 ms, the lock free; used by mt-block/suite/test_exams.py |
| `MT_BLOCK_TEST_DAYS_LEFT` | mt-block | T | - |  | mt-block.cpp:4256 | a test switch; used by mt-block/suite/run_suite.py |
| `MT_BLOCK_TEST_DECOY` | mt-block | T | - |  | mt-block.cpp:14150 (v2.205; 11806 at v2.201) | a test switch of HS3.3c1 (round 767, v2.195, block-layer-spec 8q (7)): 1 forces one decoy between his turns in head-serve, run on its own thread in his pauses (its two turns from MT_BLOCK_EXAM_SEED_FILE, their draw seeded by MT_BLOCK_EXAM_SEED when it is set; its log and record under MT_BLOCK_EVIDENCE_DIR's `decoys\<id>\`; not run, said once, without either or with the writer on); since v2.203 (round 779, 8q HS3.3c3a) its gate reads MT_BLOCK_OFFER, MT_BLOCK_TEST_GATE_FREE_MB and MT_BLOCK_TEST_TIME_S at every decoy edge; unset, v2.205 starts no decoy and runs no gate; used by mt-block/suite/test_exams.py (SX15e-SX15g, SX25e-SX25i, SX28a-SX28c, SX44a-SX44f, SX18a, SX22a) |
| `MT_BLOCK_TEST_DFIN_REFUSE` | mt-block | T | - |  | mt-block.cpp:14643 | a test switch (named in the code; round 966, v2.236; block-layer-spec 8q HS3.3e2f (5)): 1 refuses D_FINISHING's HPARK out, nothing touched; used by mt-block/suite/test_exams.py |
| `MT_BLOCK_TEST_DIAL_DELAY_S` | mt-block | T | - |  | mt-block.cpp:5437 | a test switch; used by mt-block/suite/run_suite.py |
| `MT_BLOCK_TEST_DUMP_ROWS` | mt-block | T | - |  | mt-block.cpp:5613, mt-block.cpp:6498 | a test switch: every output's rows appended to the file it names (SK1), and since round 917 (v2.228, 8q HS3.3e2d (8) (iv)) a star session's answers too, as the ring's; used by mt-block/suite/run_suite.py and mt-block/suite/test_exams.py (SX13a) |
| `MT_BLOCK_TEST_FAKE_OK` | mt-block | T | - |  | mt-block.cpp:7134 | a test switch; used by experiments/r04-2-suite-fake.ps1 |
| `MT_BLOCK_TEST_FALLBACK` | mt-block | T | - |  | mt-block.cpp:12491 | a test switch of write-correct-spec 10.13 (round 951, v2.230; PL-F2's test): K (a whole number, 1 or more) makes the FALLBACK fall due at the first resolved step from step K on that had a mismatch while a later step was in flight, with its copy, whatever the window says; one line at the head's start "PIPE: MT_BLOCK_TEST_FALLBACK=K (a test switch): ..." and one at its step "PIPE: FALLBACK forced at step <k> (MT_BLOCK_TEST_FALLBACK=K, a test switch): ..."; FALLBACK's own line then reads "FALLBACK forced by MT_BLOCK_TEST_FALLBACK (a test switch): ..."; any other value said once and unused; used by mt-block/suite/test_pipe_head.py (FB4) |
| `MT_BLOCK_TEST_FLAP_S` | mt-block | T | - |  | mt-block.cpp:8328 | a test switch; used by mt-block/suite/run_suite.py |
| `MT_BLOCK_TEST_FORGE` | mt-block | T | - |  | mt-block.cpp:7131 | a test switch; used by mt-block/suite/run_suite.py |
| `MT_BLOCK_TEST_FREE_MB` | mt-block | T | - |  | mt-block.cpp:4546, mt-block.cpp:11106 | a test switch; used by mt-block/suite/run_suite.py |
| `MT_BLOCK_TEST_GATE_FREE_MB` | mt-block | T | - |  | mt-block.cpp:14236 | a test switch of HS3.3c3a (round 779, v2.203, block-layer-spec 8q HS3.3c3a (7) (a)), read by head-serve's decoy gate alone: the free memory in MB it takes in place of the device's (hs-o3-design 3.4 (4): 3,072 MB kept plus his copy; MT_BLOCK_TEST_FREE_MB stays the start check's), reached only under MT_BLOCK_TEST_DECOY=1; used by mt-block/suite/test_exams.py SX18a |
| `MT_BLOCK_TEST_HEAD_DECODE_FAIL` | mt-block | T | - |  | mt-block.cpp:11669 | a test switch (round 463, block-layer-spec 7, HD-I2): the head's N-th own decode fails; used by mt-block/suite/test_head_fatal.py |
| `MT_BLOCK_TEST_HELLO_DELAY_MS` | mt-block | T | - |  | mt-block.cpp:6251 | a test switch of HS3.3c3a's cases (round 779, v2.203, block-layer-spec 8q HS3.3c3a (7) (g)), read by a member: MS[:N] holds its HELLO_OK to its N-th joined session (0: every session) by MS ms (MT_BLOCK_TEST_ANSWER_DELAY_MS's parse with no third field; a malformed value said on stderr and not used), so that his op meets a decoy in JOINING; used by mt-block/suite/test_exams.py SX22a |
| `MT_BLOCK_TEST_HPARK_FAIL` | mt-block | T | - |  | mt-block.cpp:13859 | a test switch of HPARK (round 694, block-layer-spec 8q): 1 his set-back fails, 3 the save refused; 2 (round 768, v2.196, 8q HS3.3c2) the decoy's own set-back fails at its wake: the decoy CLOSED "its HPARK back failed", his HPARK out and back reading it as 0, his conversation on; used by mt-block/suite/test_exams.py (SX25b, SX25c, SX25e) |
| `MT_BLOCK_TEST_HPARK_SELF` | mt-block | T | - |  | mt-block.cpp:13858 | a test switch of HPARK (round 694, 8q, HS3.3a): HPARK with an empty decoy in each WAITING; used by mt-block/suite/test_exams.py |
| `MT_BLOCK_TEST_ID` | mt-block | T | - |  | mt-block.cpp:5289, mt-block.cpp:6204 | a test switch; used by mt-block/suite/run_suite.py |
| `MT_BLOCK_TEST_JD` | mt-block | T | - |  | mt-block.cpp:4233 | a test switch; used by mt-block/suite/run_suite.py |
| `MT_BLOCK_TEST_KEEP_FAIL` | mt-block | T | - |  | mt-block.cpp:14623 | a test switch of HS3.3e2c (round 886, v2.220, block-layer-spec 8q HS3.3e2c (3)), read at a decoy's prompt's abandon (its first prompt's, and since round 917, v2.228, 8q HS3.3e2d, a later turn's prompt's): 1 forces the room's refusal of the kept rows, 2 the lock's; any other value is said once in the decoy's log and unused; the decoy's log then reads "its catch-up's rows not kept: the room (or: the lock) (MT_BLOCK_TEST_KEEP_FAIL=N, a test switch)", its end line "no T_PARK: BYE to <n> sessions, its catch-up's rows not kept (...)" and the record's end "CLOSED: its catch-up's rows not kept at its prompt's end (...)" (a later turn's: "at its turn prompt's end"); his log's count line "EXAM DECOY: N prompts' catch-up rows not kept (the room a, the lock b)"; used by mt-block/suite/test_exams.py (SX18c, SX18d; a later turn's in SX18e) |
| `MT_BLOCK_TEST_LEAK` | mt-block | T | - |  | mt-block.cpp:6814 | a test switch; used by mt-block/suite/run_suite.py |
| `MT_BLOCK_TEST_LINE_JOIN_KB` | mt-block | T | - |  | mt-block.cpp:6050 | a test switch; used by mt-block/suite/run_suite.py |
| `MT_BLOCK_TEST_LOG_BOUND_MB` | mt-block | T | - |  | mt-block.cpp:5621 | a test switch; used by mt-block/suite/run_suite.py |
| `MT_BLOCK_TEST_LOG_CHAIN` | mt-block | T | - |  | mt-block.cpp:5612 | a test switch; used by mt-block/suite/run_suite.py |
| `MT_BLOCK_TEST_LOOPBACK_NET` | mt-block | T | - |  | mt-block.cpp:2342 | a test switch; used by mt-block/suite/run_suite.py |
| `MT_BLOCK_TEST_METER_S` | mt-block | T | - |  | mt-block.cpp:8025 | a test switch of HS3.3d1 (round 832, v2.208, 8q HS3.3d1): the node reader asks `meter` every N seconds (1 to 3,600) instead of 60; a bad value said once, 60 used; used by mt-block/suite/test_exams.py (SX47c) |
| `MT_BLOCK_TEST_MONO_MS` | mt-block | T | - |  | mt-block.cpp:3551 | a test switch of HS-O3's exams (rounds 673-681; hs-o3-design 7); used by mt-block/suite |
| `MT_BLOCK_TEST_NEXT` | mt-block | T | - |  | mt-block.cpp:4174 | a test switch; used by mt-block/patches/r04-6b-headstart.py |
| `MT_BLOCK_TEST_NONDET` | mt-block | T | - |  | mt-block.cpp:5093 | a test switch; used by mt-block/suite/run_suite.py |
| `MT_BLOCK_TEST_NOTICE_S` | mt-block | T | - |  | mt-block.cpp:3608 | a test switch; used by mt-block/suite/run_suite.py |
| `MT_BLOCK_TEST_NOWIPE_OK` | mt-block | T | - |  | mt-block.cpp:6797 | a test switch; used by mt-block/suite/run_suite.py |
| `MT_BLOCK_TEST_NOWIPE_OWN` | mt-block | T | - |  | mt-block.cpp:6798 | a test switch (named in the code; round 964, v2.235; block-layer-spec 8s): 1 stands for a card backend that cannot wipe (the lab has none), so the member serves its own key and MT_BLOCK_OWN_KEYS' keys alone; used by mt-block/suite/test_public.py |
| `MT_BLOCK_TEST_NO_COUNT` | mt-block | T | - |  | mt-wc.h:307 | a test switch (named in the code; round 968, v2.237; block-layer-spec 8l): N sends no count after the N-th answered step; used by mt-block/suite/test_wc.py |
| `MT_BLOCK_TEST_NO_LINE` | mt-block | T | - |  | mt-block.cpp:3012 | a test switch; used by mt-block/suite/run_suite.py |
| `MT_BLOCK_TEST_NO_NOTICE` | mt-block | T | - |  | mt-block.cpp:7130 | a test switch; used by mt-block/suite/run_suite.py |
| `MT_BLOCK_TEST_NO_VOTE_SIG` | mt-block | T | - |  | mt-block.cpp:6202 | a test switch; used by mt-block/suite/run_suite.py |
| `MT_BLOCK_TEST_NO_WIT` | mt-block | T | - |  | mt-block.cpp:6246 | a test switch of HS-O3's exams (rounds 673-681; hs-o3-design 7); used by mt-block/suite |
| `MT_BLOCK_TEST_OWN_FAIL` | mt-block | T | - |  | mt-block.cpp:5094 | a test switch; used by mt-block/suite/run_suite.py |
| `MT_BLOCK_TEST_OWN_HOLD` | mt-block | T | - |  | mt-block.cpp:5062 | a test switch; used by mt-block/suite/run_suite.py |
| `MT_BLOCK_TEST_OWN_ONE` | mt-block | T | - |  | mt-block.cpp:10828 | a test switch of round 835 (v2.212, block-layer-spec 8r): 1 runs the device's own run in one context (OWN1-I1: no front, block or heads call in a step); 0 or unset, the three contexts; refused with MTP, SPEC, head-serve, JOURNAL and RESUME; used by mt-block/suite/test_own_one.py and experiments\r839-own-arms.py, r843-own-arms.py |
| `MT_BLOCK_TEST_PAGING` | mt-block | T | - |  | mt-block.cpp:4270 | a test switch; used by mt-block/suite/run_suite.py |
| `MT_BLOCK_TEST_PROMPT_HOLD_MS` | mt-block | T | - |  | mt-block.cpp:15324 | a test switch of HS3.3e1 (round 842, block-layer-spec 8q HS3.3e1) and HS3.3e2d (round 917, v2.228, 8q HS3.3e2d (8) (i)): N[:K], a decoy's turn K's prompt (K 1 to 99; 1, its first, by default) waits N ms (1 to 600,000) before the hand-over's read, so his op meets it; any other value said once in the decoy's log, not used; read by a decoy's prompts only; used by mt-block/suite/test_exams.py (SX41a-SX41f; N:2 in SX41i, SX41p and SX46h) |
| `MT_BLOCK_TEST_PV` | mt-block | T | - |  | mt-block.cpp:859 | a test switch; used by mt-block/suite/run_suite.py |
| `MT_BLOCK_TEST_RAISE_FREE_MB` | mt-block | T | - |  | mt-block.cpp:4547 | a test switch of HS-O3's exams (rounds 673-681; hs-o3-design 7); used by mt-block/suite |
| `MT_BLOCK_TEST_READ_KBS` | mt-block | T | - |  | mt-block.cpp:2043 | a test switch of HS3.3d1 (round 832, v2.208, block-layer-spec 8q HS3.3d1 (g)): K[:N] makes a member read the step stream at K KB a second (N a joined session's order, 0 every one), its receive buffer 64 KB; a bad value said once, unused; unset, nothing changes; used by mt-block/suite/test_exams.py (SX47a) |
| `MT_BLOCK_TEST_REC_MAX` | mt-block | T | - |  | mt-block.cpp:10967 | a test switch (round 481, block-layer-spec 7z, HS-O2 (2a), HS-I34): an answer's record's bound in bytes below 64 KiB; used by mt-block/suite/test_restart.py |
| `MT_BLOCK_TEST_RESTART_PENDING` | mt-block | T | - |  | mt-block.cpp:2992 | a test switch; used by mt-block/suite/run_suite.py |
| `MT_BLOCK_TEST_ROOM_FAIL` | mt-block | T | - |  | mt-block.cpp:6694 | a test switch; used by mt-block/suite/run_suite.py |
| `MT_BLOCK_TEST_SAYS_REFUSED` | mt-block | T | - |  | mt-block.cpp:5282 | a test switch; used by mt-block/suite/run_suite.py |
| `MT_BLOCK_TEST_SEEN_DAYS` | mt-block | T | - |  | mt-block.cpp:2927 | a test switch; used by mt-block/suite/run_suite.py |
| `MT_BLOCK_TEST_SERVED_MB` | mt-block | T | - |  | mt-block.cpp:6652 | a test switch; used by mt-block/suite/run_suite.py |
| `MT_BLOCK_TEST_SERVE_FAULTS` | mt-block | T | - |  | mt-block.cpp:16391 | a test switch; used by mt-block/suite/test_head_serve.py |
| `MT_BLOCK_TEST_SHUTDOWN` | mt-block | T | - |  | mt-block.cpp:5719, mt-block.cpp:6531 | a test switch; used by mt-block/suite/run_suite.py |
| `MT_BLOCK_TEST_SKIP_ENDC` | mt-block | T | - |  | mt-block.cpp:10717 | a test switch of HS-O3's exams (rounds 673-681; hs-o3-design 7); used by mt-block/suite |
| `MT_BLOCK_TEST_SLOT_EST_MS` | mt-block | T | - |  | mt-block.cpp:15061, mt-block.cpp:15106 | a test switch (named in the code; round 966, v2.236; block-layer-spec 8q HS3.3e2e (4)): its W holds his pause's start while a slot waits, its E forces the estimate (the slot itself is not shortened); used by mt-block/suite/test_exams.py |
| `MT_BLOCK_TEST_SLOT_MISMATCH` | mt-block | T | - |  | mt-block.cpp:14434 (v2.205; 11917 at v2.201) | a test switch of HS3.3c2's D_FINISHING (round 770, v2.197, block-layer-spec 8q (5), FIN-I3): 1 changes one value of the front's rows computed again at a decoy's slot, so the byte compare with the rows sent differs and the decoy is CLOSED "slot mismatch"; used by mt-block/suite/test_exams.py SX25h (round 777: tests owed 277 done; its ten passes, 278) |
| `MT_BLOCK_TEST_SPEEDS_MS` | mt-block | T | - |  | mt-block.cpp:13177 | a test switch: the period of head-serve's speeds.txt (the rule: 10 s; 100 ms at least); used by mt-block/suite/run_suite.py |
| `MT_BLOCK_TEST_SQUEEZE` | mt-block | T | - |  | mt-block.cpp:4206 | a test switch; used by mt-block/suite/run_suite.py |
| `MT_BLOCK_TEST_STALE_SEND` | mt-block | T | - |  | mt-block.cpp:5614 | a test switch; used by mt-block/suite/run_suite.py |
| `MT_BLOCK_TEST_STEP_GAP_MS` | mt-block | T | - |  | mt-block.cpp:15320 | a test switch; used by mt-block/suite/run_suite.py |
| `MT_BLOCK_TEST_T1_MS` | mt-block | T | - |  | mt-block.cpp:5281 | a test switch; used by mt-block/suite/run_suite.py |
| `MT_BLOCK_TEST_TIME_S` | mt-block | T | - |  | mt-block.cpp:11359, mt-block.cpp:14210 | a test switch of HS3.3c3a and HS3.3c3b1 (rounds 779 and 782, v2.203 and v2.204, block-layer-spec 8q; hs-o3-design 7's _TIME_S), read by a head: the engine's close of a waiting head (program-spec AS-E2's 600 s) taken as N s, a number from 21 to 86,400 (else 600, said once in a decoy's log): the decoy's gate closes with under 20 s of it left (hs-o3-design 3.4 (5)), and his figures count a pause his close ends at N less 5 s or later as close600; used by mt-block/suite/test_exams.py SX44f and SX45d |
| `MT_BLOCK_TEST_TWO_WIT` | mt-block | T | - |  | mt-block.cpp:6221 | a test switch of HS-O3's exams (rounds 673-681; hs-o3-design 7); used by mt-block/suite |
| `MT_BLOCK_TEST_UPLINK_KBIT` | mt-block | T | - |  | mt-block.cpp:10890, mt-block.cpp:12398 | a test switch; used by mt-block/suite/run_suite.py |
| `MT_BLOCK_TEST_WIT_DELAY_MS` | mt-block | T | - |  | mt-block.cpp:6364 | a test switch of HS-O3's exams (rounds 673-681; hs-o3-design 7); used by mt-block/suite |
| `MT_BLOCK_TEST_WIT_NO_VS` | mt-block | T | - |  | mt-block.cpp:6246 | a test switch of HS-O3's exams (rounds 673-681; hs-o3-design 7); used by mt-block/suite |
| `MT_BLOCK_TEST_WREC_OUT` | mt-block | T | - |  | mt-block.cpp:3566 | a test switch of HS-O3's exams (rounds 673-681; hs-o3-design 7); used by mt-block/suite |
| `MT_BLOCK_TIER` | mt-block | W | - |  | mt-block.cpp:10938, mt-block.cpp:11289 | a speed tier: stage B (program-spec 9.1b); head-serve removes it |
| `MT_BLOCK_TIERS` | mt-block | W | - |  | mt-block.cpp:11290 | the tiers' table: stage B |
| `MT_BLOCK_TOKENS` | mt-block | T | - |  | mt-block.cpp:13791, mt-block.cpp:16304 | M251's; used by mt-block/suite/run_suite.py |
| `MT_BLOCK_TRUST` | mt-block | P | head-serve | `{data}/D/trust.txt` | mt-block.cpp:11651 | the head's memory of members (I22: the installed program gives its place); read by mt-node's --dir-trust |
| `MT_BLOCK_TURNS_FILE` | mt-block | T | - |  | mt-block.cpp:11586, mt-block.cpp:16332 | the lab's turns (chain-spec 19.4); SC-1 sends the whole conversation as its prompt; head-serve refuses it; used by mt-block/suite/run_suite.py |
| `MT_BLOCK_TURN_GAP_MS` | mt-block | T | - |  | mt-block.cpp:11585, mt-block.cpp:16335 | the lab's gaps between turns; head-serve refuses it; used by mt-block/suite/run_suite.py |
| `MT_BLOCK_UNAVAILABLE_MS` | mt-block | W | - |  | mt-block.cpp:12416 | a named parameter that plan 04.12's numbers set |
| `MT_BLOCK_UNITS_FILE` | mt-block | P | member, head-serve | `{data}/D/units.txt` | mt-block.cpp:2246 | the release's units templates (units-spec 8d; directory-spec 14.1), the file the engine writes for mt-node: a member's card names its run by MODELHEX and its slices count from S0; head-serve takes the line of the open's `modelhex` (E.17 (a), round 480, HS-I30) |
| `MT_BLOCK_UNITS_MODEL` | mt-block | O | member | `{modelhex}` | mt-block.cpp:2248, mt-block.cpp:10871 | the member's run's model (E.17 (a)); head-serve's is set from its open's `modelhex` (round 480), so the profile gives head-serve none |
| `MT_BLOCK_UNIT_LAYERS` | mt-block | T | - |  | mt-block.cpp:2245 | the unit's layers overridden; used by mt-block/suite/run_suite.py |
| `MT_BLOCK_UPLINK_MBPS` | mt-block | W | - |  | mt-block.cpp:10889, mt-block.cpp:12397 | the chooser's uplink (the owner's up_kbit later); waits with the chooser |
| `MT_BLOCK_V1` | mt-block | T | - |  | mt-block.cpp:786 | MTB1 heads (plan 06.4); used by mt-block/suite/run_suite.py |
| `MT_BLOCK_VERBOSE` | mt-block | T | - |  | mt-block.cpp:6548 | more lines in the log; used by mt-block/suite/test_head_serve.py |
| `MT_BLOCK_VERIFY_KEEP_GB` | mt-block | T | - |  | mt-block.cpp:19365 | exam-verify's RAM kept free (8 GB); exam-verify is not a child of the engine today; used by mt-block/patches/r06-7-evidence.py |
| `MT_BLOCK_VERIFY_MSG_S` | mt-block | T | - |  | mt-block.cpp:19392 | exam-verify's deadline; used by mt-block/patches/r06-7-evidence.py |
| `MT_BLOCK_VERIFY_START_S` | mt-block | T | - |  | mt-block.cpp:19375 | exam-verify's start; used by mt-block/patches/r06-7-evidence.py |
| `MT_BLOCK_WAIT_S` | mt-block | R | - | `unset` | mt-block.cpp:11973 | a join's wait (plan 05.4 A3); since round 450 also the start's wait for a card within the reach (chain-spec 19.3c) |
| `MT_BLOCK_WANT` | mt-block | R | - | `unset (2)` | mt-block.cpp:10885, mt-block.cpp:11297 | the live members a block wanted |
| `MT_BLOCK_WIT_DIR` | mt-block | P | member | `{data}/D/wit` | mt-block.cpp:3565 | the member's witness lock files (hs-o3-design 11.4: owner-only, a day's life; block-layer-spec 8p); the engine makes D/wit before the member starts (program-spec 81.1); round 579 |
| `MT_BLOCK_WRITER` | mt-block | X | - |  | mt-block.cpp:10843, mt-block.cpp:10934 | the writer, removed from the network (decision 105); head-serve refuses it. Proposal: plan 08's cleanup removes the writer and its six switches |
| `MT_BLOCK_WRITER_B` | mt-block | X | - |  | mt-block.cpp:11150, mt-block.cpp:11203 | the writer's (decision 105) |
| `MT_BLOCK_WRITER_FLIP` | mt-block | X | - |  | mt-block.cpp:12516 | the writer's test switch (decision 105) |
| `MT_BLOCK_WRITER_LEAD` | mt-block | X | - |  | mt-block.cpp:11207 | the writer's (decision 105) |
| `MT_BLOCK_WRITER_NGL` | mt-block | X | - |  | mt-block.cpp:9713 | the writer's (decision 105) |
| `MT_BLOCK_WRITER_WAIT_MS` | mt-block | X | - |  | mt-block.cpp:12514 | the writer's (decision 105) |
| `MT_BLOCK_XTOL` | mt-block | T | - |  | mt-block.cpp:11263 | a comparison tolerance; used by experiments/r191-mac-v2.sh |
| `MT_BLOCK_ZERO_AUDIT` | mt-block | T | - |  | mt-block.cpp:5002, mt-block.cpp:5011 | the zeroing audited; used by mt-block/suite/run_suite.py |
| `DN_TEST_SECRET_LIB` | mt-node | T | - |  | mt-id.h:111 | mt-id.h's test switch (KR6); used by mt-block/test/test_keyring.sh |
| `DN_TEST_TPM_SOCKET` | mt-node | T | - |  | mt-id.h:310 | mt-id.h's test switch of the TPM-sealed key file (P101; link-security-spec 9e.1, program-spec 102), Linux only: the TPM's commands go to the Unix socket it names in place of /dev/tpmrm0; no release sets it (P-I14); used by engine/test/test_tpm_linux.sh |
| `MTD_TEST_ACK_DELAY_MS` | mt-node | T | - |  | mt-node.cpp (dir_ack_delay_s; round 438) | a test switch (with MTL_TEST): a core's ACKs held N ms, the slow member of directory-spec 5a.17's real-process case; used by mt-dir/test/test_dirnet.py's N5 |
| `MTD_TEST_ADVICE_NOW` | mt-node | T | - |  | mt-node.cpp:14098 | a test switch; used by mt-link/test/test_advice.py |
| `MTD_TEST_AGG_EPOCH_S` | mt-node | T | - |  | mt-node.cpp:14126 | a test switch; used by mt-link/patches/v95m-agg.py |
| `MTD_TEST_ANSWER_CAP_S` | mt-node | T | - |  | mt-node.cpp (round 438) | a test switch (with MTL_TEST): the cores' answer cap of 5a.17 (0: off, v9.6g's probe), the measure; used by mt-dir/test/test_dirnet.py's N5 |
| `MTD_TEST_CLOCK_OFFSET_S` | mt-node | T | - |  | mt-node.cpp:6489 | a test switch; used by mt-dir/test/test_dirlocal.py |
| `MTD_TEST_DIALBACK_PORT` | mt-node | T | - |  | mt-node.cpp:9823 | a test switch; used by mt-dir/test/test_dialback.py |
| `MTD_TEST_DIALBACK_S` | mt-node | T | - |  | mt-node.cpp:9796 | a test switch; used by mt-dir/test/test_dialback.py |
| `MTD_TEST_NOT_YOUNG` | mt-node | T | - |  | mt-node.cpp:7549 | a test switch; used by mt-dir/test/test_disk.py |
| `MTD_TEST_REACH6` | mt-node | T | - |  | mt-node.cpp:13378 | a test switch (with MTL_TEST; round 977, directory-spec 5.1d): the IPv6 door taken as proved where no third device can dial back; used by mt-link/test/test_meet6.py |
| `MTD_TEST_REACHABLE` | mt-node | T | - |  | mt-node.cpp (dir_reachable; round 392) | a test switch (with MTL_TEST): the card's field 14 said with no third device to dial back (directory-spec 10.13); used by mt-link/test/test_friends.py's FG cases |
| `MTD_TEST_REGION` | mt-node | T | - |  | mt-node.cpp:6595 | a test switch; used by mt-link/test/test_region.py |
| `MTD_TEST_SHORT_ONE_S` | mt-node | T | - |  | mt-node.cpp:9696, mt-node.cpp:16714 | a test switch (with MTL_TEST; v9.8u, directory-spec 5a.27): the cores' 2.5 s as that many seconds, 0 for off; no test file names it |
| `MTD_TEST_VIEW_CAP` | mt-node | T | - |  | mt-node.cpp (round 438) | a test switch (with MTL_TEST): the view's size capped, so the step times' order (10.14, DIR-I71) decides who stays; used by mt-dir/test/test_disk.py's DK6 |
| `MTL_DROP_FROM_PORTS` | mt-node | T | - |  | mt-node.cpp:19236 | used by mt-link/test/test_relay.py and test_friends.py's FD8; since v9.6r read only with MTL_TEST (link-spec 16 (c)), said either way |
| `MTL_FIXED_PORT` | mt-node | T | - |  | mt-node.cpp:19118 | v6; a shipped node seeks no partners by secret, so its port rule is --udp and link-path-spec 23; used by mt-link/test/test_v7.py |
| `MTL_FW6` | mt-node | T | - |  | mt-node.cpp:19167 | used by mt-link/test/test_ipv6.py |
| `MTL_HS_LOAD` | mt-node | R | - | `unset (20)` | mt-node.cpp:1400 | the handshakes' load line (the cookie) |
| `MTL_NATBOX` | mt-node | T | - |  | mt-node.cpp:18493 | used by mt-dir/test/test_disk.py |
| `MTL_NO_HOME` | mt-node | T | - |  | mt-node.cpp:4782 | used by mt-link/test/test_bcast.py |
| `MTL_NO_SPLIT` | mt-node | T | - |  | mt-node.cpp:1577 | used by mt-link/test/test_split.py |
| `MTL_NO_V6` | mt-node | T | - |  | mt-node.cpp:17544, mt-node.cpp:19174 | used by mt-dir/test/test_owner.py |
| `MTL_PAKE_LIFE_S` | mt-node | T | - |  | mt-node.cpp (round 806) | a test switch (with MTL_TEST): a pairing code's life, and N's 5 minutes, N seconds (1 to 86,400; link-pake-spec 12.5); used by mt-link/test/test_pake.py's PK7 |
| `MTL_PORTMAP_LEASE` | mt-node | T | - |  | mt-node.cpp:18494 | used by mt-link/test/test_portmap.py |
| `MTL_REKEY_S` | mt-node | T | - |  | mt-node.cpp:19353 | only with MTL_TEST; used by mt-link/test/test_v7.py |
| `MTL_RELAY_BORROW` | mt-node | R | - | `unset (on)` | mt-node.cpp:3570 | RM5, RM6; 0 a test |
| `MTL_RELAY_QUEUE_MS` | mt-node | R | - | `unset (200)` | mt-node.cpp:3523 | the relay's queue Q (v9.3b) |
| `MTL_RELAY_REG_LOAD` | mt-node | R | - | `unset (50)` | mt-node.cpp:3363 | the relay door's load line |
| `MTL_RELEASE_KEY` | mt-node | T | - |  | mt-node.cpp:2043 (7a939ce) | the lab's and the tests' key (3d): when set, the only key; since v9.6l a release takes release-keys.txt and the built-in list (D14 closed); used by mt-link/test/test_minver.py |
| `MTL_RELEASE_KEYS` | mt-node | P | node | `{data}/updates/release-keys.txt` | mt-node.cpp:2045 (7a939ce) | v9.6l (3d), as mt-block's MT_BLOCK_RELEASE_KEYS: the release-keys file's path, written there by the engine since dn-engine 0.1.86 (program-spec 98.5, MB-I4; mt-node's own folder cannot be read on the Mac); a file not there: the built-in list; also used by mt-link/test/test_startrules.py; round P98 |
| `MTL_ROUTER` | mt-node | T | - |  | mt-node.cpp:1615, mt-node.cpp:1626 | used by mt-link/test/test_v7.py |
| `MTL_ROUTER_TU` | mt-node | T | - |  | mt-node.cpp:1626 | MTL_ROUTER's time unit (tests only); no test file names it |
| `MTL_STREAM_WIN` | mt-node | R | - | `unset (4 MiB)` | mt-node.cpp:1568 | a stream's window |
| `MTL_STRICT_PORT` | mt-node | T | - |  | mt-node.cpp:1804 | used by mt-link/test/test_rebind.py |
| `MTL_TEST` | mt-node | T | - |  | mt-node.cpp:1573, mt-node.cpp:2203, mt-node.cpp:16917 (7a939ce) | the gate of the test commands and switches (since v9.6l `testdrop` and `rebind` too, D20); used by mt-link/test/test_v7.py |
| `MTL_TEST_BCN_SPEED` | mt-node | T | - |  | mt-node.cpp:14976 | a test switch (with MTL_TEST): every time of the beacon keeper divided by it, 1 to 1,000 (link-spec 17.2); used by mt-link/test/test_beacon.py |
| `MTL_TEST_BS_ANY_SEEN` | mt-node | T | - |  | mt-node.cpp:2548 (round 437) | a test switch (with MTL_TEST): v9.6s's rule (every sender a path place), the measure of link-path-spec 16's B6; used by mt-link/test/test_freshdoor.py's FD6 --any-seen |
| `MTL_TEST_BS_NEAR` | mt-node | T | - |  | mt-node.cpp:2589 | a test switch; used by mt-link/patches/v96e-node.py |
| `MTL_TEST_CANDS_EXTRA` | mt-node | T | - |  | mt-node.cpp:2203 | a test switch; used by mt-link/test/test_forgedj.py |
| `MTL_TEST_CWND_MAX` | mt-node | T | - |  | mt-node.cpp:2930 | a test switch (with MTL_TEST; v9.7g, link-path-spec 21b): the congestion window held at most at it; used by mt-link/test/test_v65.py |
| `MTL_TEST_FD_NOSTUN` | mt-node | T | - |  | mt-node.cpp:4362 | a test switch; used by mt-link/test/test_freshdoor.py |
| `MTL_TEST_FRC_MEET_MAX` | mt-node | T | - |  | mt-node.cpp:8411 | a test switch (with MTL_TEST): the bound of meetings at a time, 1 to 8; used by mt-link/test/test_frcarry.py |
| `MTL_TEST_FR_BADHASH` | mt-node | T | - |  | mt-node.cpp:15942 | a test switch (with MTL_TEST): an offer made for another session's hash, as a replayed one is (FC5); used by mt-link/test/test_frcarry.py |
| `MTL_TEST_FR_CUT` | mt-node | T | - |  | mt-node.cpp:15939 | a test switch (with MTL_TEST): 1 and 2 send no FR_DONE, 3 ends the session at its FR_DONE (FC4); used by mt-link/test/test_frcarry.py and test_frinvite.py |
| `MTL_TEST_FR_DROP_OFFER` | mt-node | T | - |  | mt-node.cpp:15972 | a test switch (with MTL_TEST): the failing side's own offer and refusal not sent at the failure itself (FC27); used by mt-link/test/test_frcarry.py and test_frinvite.py |
| `MTL_TEST_FR_EARLY` | mt-node | T | - |  | mt-node.cpp:15671 | a test switch (with MTL_TEST; v9.8p): FC14 to FC16's early frames; used by mt-link/test/test_frcarry.py and test_frinvite.py |
| `MTL_TEST_FR_HELLO_S` | mt-node | T | - |  | mt-node.cpp:10162 (2da1ed0) | a test switch (with MTL_TEST): the FHELLO period (directory-spec 10.11); used by mt-link/test/test_friends.py |
| `MTL_TEST_FR_LIFE_SCALE` | mt-node | T | - |  | mt-node.cpp (fr_life_scale; round 390) | a test switch (with MTL_TEST): the two ages of the friends' gets' period divided by it (directory-spec 10.12a); used by mt-link/test/test_friends.py's FDP |
| `MTL_TEST_FR_UNCONF_S` | mt-node | T | - |  | mt-node.cpp:8412 | a test switch (with MTL_TEST): the 24 hours of a FRIEND not confirmed, in seconds; used by mt-link/test/test_frcarry.py |
| `MTL_TEST_GB_AGE_S` | mt-node | T | - |  | mt-node.cpp (gb_sc; round 392) | a test switch (with MTL_TEST): every clock of the go-between's list divided by it, the look at least 1 s (directory-spec 10.13); used by mt-link/test/test_friends.py's FG cases |
| `MTL_TEST_GB_SESS_MAX` | mt-node | T | - |  | mt-node.cpp (gb_sess_max; round 392) | a test switch (with MTL_TEST): the go-between's client sessions, 32 by default (directory-spec 10.13); used by mt-link/test/test_friends.py's FG5 |
| `MTL_TEST_GB_WITHHOLD` | mt-node | T | - |  | mt-node.cpp (gb_withhold; round 392) | a test switch (with MTL_TEST): a go-between that withholds its clients' puts and gets (W1, W2; directory-spec 10.13); used by mt-link/test/test_friends.py's FG4 |
| `MTL_TEST_GLARE_WINDOW_S` | mt-node | T | - |  | mt-node.cpp:5319, mt-node.cpp:19837 | a test switch; used by mt-link/test/test_crossing.py |
| `MTL_TEST_IDLE_S` | mt-node | T | - |  | mt-node.cpp:4983 | a test switch; used by mt-link/test/test_dial.py |
| `MTL_TEST_IGNORE_WINDOW` | mt-node | T | - |  | mt-node.cpp:1573 | a test switch; used by mt-link/test/test_v65.py |
| `MTL_TEST_INV_LIFE_S` | mt-node | T | - |  | mt-node.cpp:16129 | a test switch (with MTL_TEST): a keyed invite's life, 1 to 86,400 s (FI5); used by mt-link/test/test_frinvite.py |
| `MTL_TEST_INV_NO_MEET` | mt-node | T | - |  | mt-node.cpp:16127 | a test switch (with MTL_TEST): no meeting key, as v9.8r to v9.8t, FI15's baseline; used by mt-link/test/test_frinvite.py |
| `MTL_TEST_LOOPBACK_CARDS` | mt-node | T | - |  | mt-node.cpp:7539 | a test switch; used by mt-dir/test/test_disk.py |
| `MTL_TEST_MAP_POOL` | mt-node | T | - |  | mt-node.cpp:4984 | a test switch; used by mt-link/test/test_dial.py |
| `MTL_TEST_MONTH` | mt-node | T | - |  | mt-node.cpp:1715 | a test switch; used by mt-link/test/test_meter.py |
| `MTL_TEST_MV_HOLD_S` | mt-node | T | - |  | mt-node.cpp:1988 | a test switch; used by mt-link/test/test_minver.py |
| `MTL_TEST_NET4_BITS` | mt-node | T | - |  | mt-node.cpp:4985 | a test switch; used by mt-dir/test/test_disk.py |
| `MTL_TEST_NO_FCARD` | mt-node | T | - |  | mt-node.cpp:5420 | a test switch; used by mt-link/test/test_dial.py |
| `MTL_TEST_OPEN` | mt-node | T | - |  | mt-node.cpp:17893 | a test switch; used by mt-link/test/test_keepport.py |
| `MTL_TEST_PAIR_DIE` | mt-node | T | - |  | mt-node.cpp:3323 | a test switch; used by mt-link/test/test_pair.py |
| `MTL_TEST_PAY_CLOCK_ADD` | mt-node | T | - |  | mt-node.cpp:8665 | a test switch (with MTL_TEST; the path to the ledger, economy-protocol-spec 15): seconds added to its clock; no test file names it |
| `MTL_TEST_PAY_LIFE_S` | mt-node | T | - |  | mt-node.cpp:8667 | a test switch (with MTL_TEST; the path to the ledger): a sent entry's life in seconds; used by mt-link/test/test_pay.py |
| `MTL_TEST_PAY_START_S` | mt-node | T | - |  | mt-node.cpp:8668 | a test switch (with MTL_TEST; the path to the ledger): the first question to the ledger after that many seconds; used by mt-link/test/test_pay.py |
| `MTL_TEST_PAY_WATCH_S` | mt-node | T | - |  | mt-node.cpp:8669 | a test switch (with MTL_TEST; the path to the ledger): the watch's period, 1 s or more; no test file names it |
| `MTL_TEST_PUBLIC` | mt-node | T | - |  | mt-node.cpp:1798, mt-node.cpp:1832 | a test switch; used by mt-link/test/test_v7.py |
| `MTL_TEST_PV` | mt-node | T | - |  | mt-node.cpp:2042 | a test switch; used by mt-link/test/test_minver.py |
| `MTL_TEST_REC_HEAR_S` | mt-node | T | - |  | mt-node.cpp:7922 | a test switch (with MTL_TEST; v9.8q, directory-spec 3b.11): the listening time in seconds (RC7, RC12, RC13); used by mt-link/test/test_recnew_node.py |
| `MTL_TEST_REC_WAIT_S` | mt-node | T | - |  | mt-node.cpp:7919 | a test switch (with MTL_TEST; directory-spec 3b.11): the two days as that many seconds, its other waits by the same scale (RC2 to RC9); used by mt-link/test/test_recnew_node.py |
| `MTL_TEST_RELAY_ANN_S` | mt-node | T | - |  | mt-node.cpp:3431 | a test switch; used by mt-link/test/test_meter.py |
| `MTL_TEST_RELAY_PROOF_S` | mt-node | T | - |  | mt-node.cpp:3431 | a test switch; used by mt-link/test/test_portmap.py |
| `MTL_TEST_RELAY_RETRY_S` | mt-node | T | - |  | mt-node.cpp:3431 | a test switch; used by mt-link/test/test_portmap.py |
| `MTL_TEST_RELAY_TRIAL_S` | mt-node | T | - |  | mt-node.cpp:3431 | a test switch; used by mt-link/test/test_portmap.py |
| `MTL_TEST_STORE_LIFE_S` | mt-node | T | - |  | mt-node.cpp:5603 | a test switch (with MTL_TEST): the 180 s a stored door is kept after its last line, as that many seconds; used by mt-link/test/test_openports.py |
| `MTL_TEST_UN_SLOT_S` | mt-node | T | - |  | mt-node.cpp:6221 | a test switch (with MTL_TEST; v9.7i, link-spec 17.3): the uplink meter's bucket in seconds, 300 otherwise; used by mt-link/test/test_meter.py |
| `MTL_TEST_SO_SEND_CARDS` | mt-node | T | - |  | mt-node.cpp:1565 | a test switch (with MTL_TEST; v9.8zj, link-security-spec 9g.8): a keyed node sends two cards naming each other and an F_INTRO every 15 s, the sender SO4 needs; used by mt-link/test/test_sealed_only.py (owed, round 993) |
| `MTL_TEST_V6` | mt-node | T | - |  | mt-node.cpp:19167 | a test switch; used by mt-link/test/test_ipv6.py |
| `MT_BLOCK_RELEASE_KEY` | mt-node | T | - |  | mt-node.cpp:2043 (7a939ce) | read by mt-node after MTL_RELEASE_KEY (3d's one switch for both programs); used by mt-block/suite/run_suite.py |
| `--udp` | mt-node | P | node | `{udp_port}` | mt-node.cpp:18511 | required (exit 2 without); the engine keeps one port a device (section 5.1) |
| `--ctl` | mt-node | P | node | `{ctl}` | mt-node.cpp:18511 | a loopback address only with a token (link-spec 11) |
| `--ctl-token` | mt-node | P | node | `{ctl_token_file}` | mt-node.cpp:18511 | N-R1 (link-spec 11): the start's own token |
| `--minver` | mt-node | P | node | `{data}/D/minver.txt` | mt-node.cpp:18512 | the statement's file, shared with mt-block's MT_BLOCK_MINVER |
| `--portmap` | mt-node | O | node | `{portmap}` | mt-node.cpp:18513 | the owner's portmap (decision 89, P-I16): off unless he turned it on |
| `--status-tcp` | mt-node | T | - |  | mt-node.cpp:18514 | answers anyone; refused with --ctl-token; no test file names it |
| `--stun` | mt-node | P | node | `stun.l.google.com:19302` | mt-node.cpp:18514 (c120712) | the code's default, named (N-R2): since v9.6k the fallback (link-path-spec 22b), asked only while the device is short of members (3 s while one could answer, at once when none can), its name looked up only then; the privacy notice must name it (proposal F2) |
| `--stun2` | mt-node | P | node | `stun1.l.google.com:19302` | mt-node.cpp:18514 (c120712) | the code's second default with the default --stun, named (N-R2): the fallback's second server, for the router's kind when the members cannot tell it |
| `--stun6` | mt-node | P | node | `stun.l.google.com:19302` | mt-node.cpp:18514 (c120712) | the --stun name for IPv6 (the code's default), named (N-R2): since v9.6k asked only after 30 s with no partner's IPv6 path answering |
| `--peer` | mt-node | T | - |  | mt-node.cpp:18515 | v4's TCP forwarding (the lab's); no test file names it |
| `--peer-file` | mt-node | T | - |  | mt-node.cpp:18515 | v4's TCP forwarding (the lab's); no test file names it |
| `--connect-tcp` | mt-node | T | - |  | mt-node.cpp:18516 | v4's TCP forwarding (the lab's); no test file names it |
| `--listen-tcp` | mt-node | T | - |  | mt-node.cpp:18516 | v4's TCP forwarding (the lab's); no test file names it |
| `--timer-ms` | mt-node | R | - |  | mt-node.cpp:18517 | the system timer's resolution (v4.10) |
| `--protect-keys` | mt-node | I | - |  | mt-node.cpp:18518 | a one-shot command (it converts a key file and exits); the engine writes the protected form itself |
| `--make-keys` | mt-node | I | - |  | mt-node.cpp:18552 | a one-shot command; the engine makes the device key itself |
| `--device-key` | mt-node | P | node | `{data}/keys/device.key` | mt-node.cpp:18563 | one device key (P-I15); the engine makes it before any child (dn_engine.cpp make_device_key) |
| `--show-keys` | mt-node | I | - |  | mt-node.cpp:18563 | a one-shot command |
| `--router-kind` | mt-node | I | - |  | mt-node.cpp:18564 | a one-shot command |
| `--keys` | mt-node | T | - |  | mt-node.cpp:18565 | v7's key file (the lab's); a shipped node has --device-key; no test file names it |
| `--peers` | mt-node | P | node | `{data}/keys/peers.txt` | mt-node.cpp:18565 | the PAKE's partners file (link-pake-spec 12.1 (f), round 859): the keys of the owner's computers paired by a code; a missing file is no peer (read with fopen at the start), the node reachable by --dir; in the keys folder, so a device removed in Settings takes it with its keys |
| `--dir` | mt-node | P | node | `{data}/D` | mt-node.cpp:18566 | the node's directory folder (directory-spec 10.1) |
| `--dir-own` | mt-node | P | node | `{data}/D/own` | mt-node.cpp:18566 | the members' hand-over cards |
| `--dir-cards` | mt-node | P | node | `{data}/D/cards` | mt-node.cpp:18566 | the head's view |
| `--owner-key` | mt-node | O | node | `{owner_key}` | mt-node.cpp:18567 | the home device only (directory-spec 3b.2); left out elsewhere |
| `--dir-show-owner` | mt-node | W | - |  | mt-node.cpp:18567 | field 13 shown: the owner's choice, not built (directory-spec 10.2's 13) |
| `--offer` | mt-node | P | node | `{data}/keys/device.key.offer` | mt-node.cpp:18580 | the owner's offer, read only |
| `--friends` | mt-node | P | node | `{friends_file}` | mt-node.cpp:18575 (2da1ed0) | v9.6m (directory-spec 10.11): the devices this one trusts, the member's MT_BLOCK_FRIENDS file, read only by mt-block's rule |
| `--advice` | mt-node | I | - |  | mt-node.cpp:18580 | a one-shot command |
| `--dir-trust` | mt-node | P | node | `{data}/D/trust.txt` | mt-node.cpp:18581 | mt-block's trust file (MT_BLOCK_TRUST), read only |
| `--update-dir` | mt-node | P | node | `{data}/updates/metadata` | mt-node.cpp:18582 | the engine's TUF metadata folder (update.inc's up_meta); heads-heard.txt written there (difference D13) |
| `--check-head` | mt-node | I | - |  | mt-node.cpp:18583 | a one-shot command |
| `--dir-evidence` | mt-node | P | node | `{data}/D/evidence` | mt-node.cpp:18584 | plan 06's evidence folder, read by the head (MT_BLOCK_EVIDENCE_DIR) |
| `--pair` | mt-node | T | - |  | mt-node.cpp:18585 | v8.2's invites (the lab's); no test file names it |
| `--make-invite` | mt-node | I | - |  | mt-node.cpp:18586 | a one-shot command |
| `--secret-file` | mt-node | T | - |  | mt-node.cpp:18596 | v6's shared secret (the lab's); no test file names it |
| `--dht-boot` | mt-node | P | node | `router.bittorrent.com:6881,dht.transmissionbt.com:6881,router.utorrent.com:6881,dht.libtorrent.org:25401` | mt-node.cpp:18596 | the code's default, named: four public BitTorrent DHT servers learn the address at each start (proposal F2) |
| `--seek` | mt-node | T | - |  | mt-node.cpp:18596 | v6's partner search by a shared secret (the lab's); no test file names it |
| `--relay-serve` | mt-node | T | - |  | mt-node.cpp:18597 | a dedicated relay server (the lab's); no test file names it |
| `--relay` | mt-node | T | - |  | mt-node.cpp:18597 | a relay's address (the lab's); no test file names it |
| `--meter-ceiling-mb` | mt-node | O | node | `{month_mb}` | mt-node.cpp:18598 | the owner's month_mb; off when 0 (link-path-spec 20) |
| `--relay-offer` | mt-node | O | node | `{relay_offer}` | mt-node.cpp:18602 | off when the owner's roles leave out relay; his up_kbit when set; else left out (the code's 4,000 kbit, a guess: B.12) |
| `--intro-serve` | mt-node | T | - |  | mt-node.cpp:18609 | an introducer (the lab's); no test file names it |
| `--relay-cache` | mt-node | R | - | `unset (auto)` | mt-node.cpp:18609 | beside the key file |
| `--bind` | mt-node | R | - | `unset (every address)` | mt-node.cpp:18610 |  |
| `--partner-cache` | mt-node | R | - | `unset (auto)` | mt-node.cpp:18610 | beside the key file |
| `--open` | mt-node | O | node | `{open}` | mt-node.cpp:18611 | a flag: given while the device serves others (the owner shares, or has a friend: decision 168 (1)), and since v9.6m while its friends file holds a key besides its own (4.2; directory-spec 10.11); O-R1 waits |
| `--open-ports` | mt-node | O | node | `{open_ports}` | mt-node.cpp:18612 | the members' door ports; since v9.6n by link-spec 15's rule (a bad list: exit 2; b3edb44) |
| `--card` | mt-node | P | node | `{data}/D/day.card` | mt-node.cpp:18613 | the card the node dials with: the day card the node writes there (directory-spec 5.1); NOT VERIFIED that a head-only device dials with it end to end |
| `--dgram` | mt-node | T | - |  | mt-node.cpp:18614 | the sealed datagrams' local program (the lab's); no test file names it |
| `--dht6-boot` | mt-node | R | - | `unset (the --dht-boot names, for IPv6)` | mt-node.cpp:18615 |  |
| `--dir-kind` | mt-node | T | - |  | mt-node.cpp:18616 | a test switch (named in the code); no test file names it |
| `--dir-dmin` | mt-node | T | - |  | mt-node.cpp:18617 | a test switch (named in the code); no test file names it |
| `--selftest` | mt-node | I | - |  | mt-node.cpp:18618 | a one-shot command: the install check and check_profile.py's version line |
| `--beacon` | mt-node | W | - | `{bin}/beacon.json` | mt-node.cpp:18578 | v9.7k (link-spec 17.2): the release's beacon.json for the node's beacon keeper (hs-o3-design 11.4: the node's role gains it); waits for mt-node's own check of quicknet (v9.7s refuses bls-unchained-g1-rfc9380 without BLS: HS3.7's mt-node half); the file itself ships in the CPU set since round 790, unsigned until the release is signed; round 579 |
| `--bcn-test-chain` | mt-node | T | - |  | mt-node.cpp:18579 | a test tool (v9.7k, v9.7n; block-layer-spec 8n.1): KEY_HEX FROM COUNT FILE writes a test chain and ends; used by mt-link/test/test_beacon.py and beacon_relay.py |
| `--pay-signers` | mt-node | W | - |  | mt-node.cpp:18569 | v9.8s (round 960; economy-protocol-spec 15.1): the ledger's signers file; without it the whole path to the ledger is off. off in a release: never tried, and not before its trial and the owner's word (section 10); used by mt-link/test/test_pay.py |
| `--pay-forward` | mt-node | W | - |  | mt-node.cpp:18569 | v9.8s (round 960; economy-protocol-spec 15.2): this node forwards sealed entries for its link partners (with --pay-signers). off in a release: never tried, and not before its trial and the owner's word (section 10) |
| `--pay-intake-direct` | mt-node | T | - |  | mt-node.cpp:18571 | v9.8s (round 960): the lab's shortcut, named in the code (ADDRESS,KEY: the node dials the intake itself); never shipped; used by mt-link/test/test_pay.py |
| `--pay-work` | mt-node | W | - |  | mt-node.cpp:18570, mt-node.cpp:18573 | v9.8x (round 971; directory-spec 3b.13): the block layer's work folder (mt-block's MT_BLOCK_ECONOMY_DIR): earning on, with --pay-signers and --dir; in a build without the path to the ledger the word is said and the node goes on. off in a release: never tried, and not before its trial and the owner's word (section 10) |
| `--pay-tickets` | mt-node | W | - |  | mt-node.cpp:18570, mt-node.cpp:18573 | v9.8x (round 971; directory-spec 3b.13): LIMIT,STOCK, the tickets asked ahead; with --pay-work. off in a release: never tried, and not before its trial and the owner's word (section 10) |
| `--pay-answers9` | mt-node | W | - |  | mt-node.cpp:11734, mt-node.cpp:11736 | v9.8z (round 977; directory-spec 3b.13b): a ledger's answer checked with its parts 14 to 16, a BACK by the newer check, the denied list and the rules' active lines from the answer. off in a release: never tried, and not before its trial and the owner's word (section 10) |
| `--pay-evidence` | mt-node | W | - |  | mt-node.cpp:11734, mt-node.cpp:11736 | v9.8z (round 977; directory-spec 3b.13b): the block layer's evidence records carried to the ledger from the work folder. off in a release: never tried, and not before its trial and the owner's word (section 10) |
| `--pay-fwd-large` | mt-node | W | - |  | mt-node.cpp:11734 | v9.8z (round 977; directory-spec 3b.13b): a sealed entry of 1,025 to 2,048 bytes through a forwarder in two parts (PAY_FWDL). off in a release: never tried, and not before its trial and the owner's word (section 10) |
| `--pay-answers10` | mt-node | W | - |  | mt-node.cpp:11749, mt-node.cpp:11751 | v9.8zb (round 980; directory-spec 3b.13c): every answer of the ledger by its header's newer check, the denied list by pages (--pay-answers9 is on with it). off in a release: never tried, and not before its trial and the owner's word (section 10) |
| `--pay-kinds` | mt-node | W | - |  | mt-node.cpp:11749 | v9.8zb and v9.8zd (rounds 980 and 983; directory-spec 3b.13c to 3b.13e): the counts of seeding, relay and directory work, counted and carried, nothing settled. off in a release: never tried, and not before its trial and the owner's word (section 10) |
| `--suspend-notice` | mt-node | W | - |  | mt-node.cpp:18597 | v9.8v (round 965; directory-spec 5a): Linux reads the system's suspend signal from a `gdbus monitor` it starts, so every held core says its LEAVE first (Windows has the notice with no option; macOS only in a build with MTL_MAC_POWER). The owner's question (open items, section I, 23). off in a release: never tried, and not before its trial and the owner's word (section 10). Round 986 (decision 293): on Linux the notice is watched by default where gdbus is found; the option now only makes its absence said |
| `--no-suspend-notice` | mt-node | W | - |  | mt-node.cpp:18597 | v9.8zf (round 986; directory-spec 5a, DIR-I157): turns the suspend notice off on every system (decision 293 made it the default on Linux where gdbus is). absent in a release: the default stands (section 10) |
| `--dir-quiet` | mt-node | W | - |  | mt-node.cpp:18597 | v9.8w (round 969; directory-spec 13.8, DQ-I1 to DQ-I3): a quiet member: a view of 2, its own periods ten times longer, no observer served, nothing announced; with a relay offer the node refuses its start (exit 2). The owner's question (section I, 29). off in a release: never tried, and not before its trial and the owner's word (section 10) |
| `--dir-look` | mt-node | W | - |  | mt-node.cpp:18597 | v9.8zd (round 983; directory-spec 10.17.5, DIR-I151 to DIR-I156): the look for a model's holders (`dir holders`), never a want, its cards never in the view. off in a release: never tried, and not before its trial and the owner's word (section 10) |
| `--pay-pages-carry` | mt-node | W | - |  | mt-node.cpp:11759 | v9.8zg (round 986b; directory-spec 3b.13c, WK-I37 to WK-I40): the denied list's pages asked of and served to members on the session by card (PAY_DPGQ 0x7A, PAY_DPGA 0x7B), each checked alone by its proof before it is written; with --pay-answers10 and --pay-work. off in a release: never tried, and not before its trial and the owner's word (section 10) |
| `--dir-two-halves` | mt-node | W | - |  | mt-node.cpp:9777 | v9.8zh (round 986c; directory-spec 5c.23 as built, DIR-I146 to DIR-I148, DIR-I158 to DIR-I161): the head's view in two halves (the near lists NEARQ 0x3D / NEARA 0x3B, the walk, the kept view, WATCH 0x3C, MPONG's busy byte). off in a release: never tried, and not before its trial and the owner's word (section 10) |
| `--sealed-only` | mt-node | W | - |  | mt-node.cpp:1540 | v9.8zj (round 993; link-security-spec 9g, SO-I1 to SO-I5): a start only with a key and never as v6.3's introducer, v6.4's F_CARDS and F_INTRO from a sealed partner dropped before any table, MTR1 counted; the status words sealed_only, so_mtr1, so_frames. off in a release: never tried, and not before SO1-SO6 and the owner's word (section 10) |
| `--dir-dialback6` | mt-node | W | - |  | mt-node.cpp:13306 | v9.8z (round 977; directory-spec 13.6b): this computer's IPv6 door proved by a dial-back over IPv6, and a vote in others'. off in a release: never tried, and not before its trial and the owner's word (section 10) |
| `--dir-meet6` | mt-node | W | - |  | mt-node.cpp:13307 | v9.8z (round 977; directory-spec 5.1e): the meeting points on the IPv6 DHT as well, announced only with a proved IPv6 door. off in a release: never tried, and not before its trial and the owner's word (section 10) |
| `--relay-window-mend` | mt-node | W | - |  | mt-node.cpp:3712 | v9.8z (round 977; link-path-spec 8d): a relayed pair's bucket at half its share's Q; it changes every relay's burst (section I, 22). off in a release: never tried, and not before its trial and the owner's word (section 10) |
| `--opener-ttl` | mt-node | R | - | `unset (2 hops)` | mt-node.cpp:3714 | v9.8z (round 977; link-path-spec 8a): the hops an opener lives, 2 to 8; the code's 2 is the release's (nothing measures the hops; a value out of range: exit 2) |
| `--loop-qos` | mt-node | W | - |  | mt-node.cpp:3713 | v9.8z (round 977; link-path-spec 21c): macOS alone, the loop's thread asks the user-interactive class; never compiled. off in a release: never tried, and not before its trial and the owner's word (section 10) |
| `--dir-revoke-swarm` | mt-node | W | - |  | mt-node.cpp:8180 | v9.8z (round 977; directory-spec 5b.5, DIR-I130 to DIR-I136): kind 6, the owner's REVOKEs told in the swarms, each link acknowledged (section I, 28). off in a release: never tried, and not before its trial and the owner's word (section 10) |
| `--dir-layout-strict` | mt-node | W | - |  | mt-node.cpp:8181 | v9.8z (round 977; directory-spec 5a.31, DIR-I31): a published range off its model's units gets no swarm. off in a release: never tried, and not before its trial and the owner's word (section 10) |
| `--dir-recover` | mt-node | W | - |  | mt-node.cpp:9711 | v9.8z (round 977; directory-spec 5c.19): LIST turns parts 1 to 4 on for every head core (`off`, the default, none). off in a release: never tried, and not before its trial and the owner's word (section 10) |

## 7. guard_margin_mb: one figure for the memory guard's margin (open item G.32 (8))
- **What it is (program-spec 7.3):** no member or head is started unless what it will read fits the free memory less the
  margin; while it runs, the engine and the member watch the pages written out (member-offer-spec 14b).
- **The history:**
  - 16 Nov 12:23, this PC (31.6 GB of RAM, a 15 GB page file): bugcheck 0x154 after three or four 35B members of about
    8.7 GB each beside the 35B head filled the memory, Windows paged to the SSD, and its controller was reset 317 times
    in a week (results\manager-findings.md, "16 Nov 12:23"). The lab's rule since: tools\mt-block\suite\memguard.py starts
    no model process unless 6 GB stay free after it (round 259), and the network's rule A.12 (a member never takes a share
    that makes its device page) was named for the real program.
  - The member's own rules (round 284, member-offer-spec 14b): TIGHT under 2 GB free, the last resort
    (mt-block.cpp:3014); LOW under 2 GB + the cost of two places, a leading sign (3065); a raise refused when 2 GB would
    not stay free (4747); the paging watch at 100 pages a second.
  - The head's own (07.15, HR-I1): 3 GB kept free before its load (MT_BLOCK_HEAD_RAM_KEEP_GB's default 3).
  - The planner (member-offer-spec 15): the budget less 1 GB. The lab's servers: started only with 14 GB free, killed
    under 3 GB; the towers' guard stops a run under 2 GB.
- **Proposed: 3,072 MB, one figure for every child and every device.** Why:
  1. It equals the head's own rule (HR-I1): with less, the engine would start a head that then refuses itself.
  2. It sits above the member's own TIGHT (2 GB) with 1 GB for its LOW rule's two places; with 1 GB, a member started at
     the margin would be in TIGHT at once and give way: a start and a give-back in a loop, the churn R4 forbids.
  3. The 16 Nov crash came from paging under model processes: Windows' memory manager trims and writes pages out before
     the free figure reaches zero, so a thin margin is reached in practice by the owner's next program.
  4. 6 GB was this PC's for tests with several 35B processes and the test scripts beside them; a user's device keeps the
     running guard (the paging watch, 14b) as its second line, so the start's margin need not carry the lab's whole load.
  5. A share of the memory (10%, 20%) would take 6-13 GB from a 64-128 GB machine for no measured reason; small machines
     are bounded by the member's own rules anyway.
  - Named: a member whose two places cost more than 1 GB starts with LOW above the margin; it withholds the places not in
    use (14b), never pages. The card has its own margin (MT_BLOCK_CARD_MARGIN_MB, 320 MB, plan 07.13), not this one.
- **A proposal for the founder (F1):** it changes how much memory a user's device offers (2 GB less than member-offer-spec
  15's 1 GB). The profile carries 3,072 with its note until he answers; member-offer-spec 15's "minus 1 GB" follows his
  answer.

## 8. The check: tools\release\check_profile.py
- **What it reads:** the profile (tools\release\profile.json, or `--profile FILE`), this file's section 6 (this file, or
  `--spec FILE`), and each child's sources: the work tree's files (by default) or a commit's (`--rev REV`, by
  `git -c gc.auto=0 show REV:PATH`). The profile and the spec are always read from the files named, never at `--rev`: a
  check of a commit's profile is given that commit's two files (the release call does: update-trust-spec 4e's outside
  check). With `--outside`, the set (below). It starts no child, opens no port, writes nothing.
- **What it checks (each failure one `MISS <check> <what>` line):** C1 the JSON's form (4.1: one object, a key twice
  refused, every field and its type, no unknown field, `form`, `form_version` 1, `release` MAJOR.MINOR.PATCH, `made`
  YYYY-MM-DD, each role once, each child's `binary` for windows, linux and macos); C2 each child's version against its
  first source's constant (equal, or the constant begins with it and a space); C3 each variable read by a `getenv` (or
  its wrappers) in that child's sources; C4 each option in mt-node's option loop, each mt-block subcommand in its `main`,
  no positional word for mt-node and no option for mt-block; C5 no variable or option the audit classes T, I, X, R or
  W, no `_TEST`, `MTL_TEST` or `MTD_` name, no `LAB_` name (program-spec 81.5, round P69), no one-shot option and no
  one-shot subcommand (`block-id`, round 453); C6 each P and O row of the audit present in its roles' entries with the
  audit's value (RP-I8), and each variable and option the profile gives in a role its row names, with its value; C7
  every LLAMA_MT_ (since round 394), MT_BLOCK_, MTL_, MTD_ and DN_ name the sources read, and every option of the parser,
  in the audit (RP-I7), and every audit row read by the source or marked `coming in v`; C8 placeholders from 4.2's list
  (`{env:NAME}` only in base_env.set, for a name base_env passes), no lab path (RP-I4); C9 `guard_margin_mb` from 1024 to
  65536 and no guard named (RP-I9); C10 `base_env` names no switch and passes no PATH; C11 mt-card named under
  `not_children`, and no not_children source reads the environment (RP-I10); C12 every `exits` action from 3.6's list
  with an `other`, every child's `kind`, `state`, `out`, `program` and `check` of 4.1, the role and the program together,
  the stop's signal and wait.
- **C14 (round 931): the lines section 6 cites.** Each `F:N` in an audit row's Read-at cell, where F is the file name of a source of the row's child (the `sources` of the profile's children of that program: mt-block.cpp, mt-id.h, mt-serve.h and mt-prompt.h for mt-block; mt-node.cpp and mt-id.h for mt-node), read as C3 reads it, or `llama.cpp/src/...`, a file of the child's `.patch` source numbered in the patched file by the hunks' new starts. Line N exists (a llama.cpp line: it is one of the patch's added lines), and its code part (the line without its `//` or `/* */` comment, strings kept) holds the row's name in double quotes. A file that is no source of the child, or a version in brackets right after a citation, is a miss too: the column has no version but the profile's. Each miss names the row, the citation and what is wrong (no such file among the child's sources, no such line, not an added line, the name not on it, a version after it). Cells other than Read-at are not read (RP-I11).
- **Round 985: the option readers, the include closure, the untried names.** (1) *The option readers (C4, C7; RP-I12).* Since
  mt-node v9.8z some options are compared outside `main`: its loop hands the argument to a function (`NAME(a` or `NAME(a,
  next)`) defined as `static bool NAME(const std::string & a`, which compares it (`a == "--x"` or `a != "--x"`) and
  answers whether it took it. The check's list of mt-node's options is the names `main`'s loop compares and the names each
  such function compares, from its definition's line to the first line that is `}` alone; before this round thirteen options
  had no row and no miss said so. (2) *C15, the include closure (RP-I13).* From each child's sources that are not a
  `.patch`, every `#include "F"` is followed: F beside the including file, else under tools/crypto, tools/mt-block,
  tools/mt-dir, tools/mt-link, tools/obs or tools/ledger, read as the sources are (the work tree, or `--rev`); a name found
  in none of them is another tree's (llama.cpp's, zstd's) and is not followed. A file so reached whose code holds a
  `getenv` and that is not one of the child's `sources` is a miss, named with the child. So a switch a header reads is in
  C3's and C7's sight: mt-wc.h's five names and mt-inlog.h's two had none before. (3) *The untried names (C5; RP-I14).* The
  check holds a closed list, UNTRIED: the options and variables of section 10 whose trial is owed. A profile that names
  one is a C5 miss whatever section 6's row says, so a row moved to P or O by mistake does not turn one on; a name leaves
  the list in the round that registers its trial's result and, where it changes what a person's device does, the owner's
  word. Today's list: the twenty-one options of section 10 and MT_BLOCK_ECONOMY, MT_BLOCK_ECONOMY_DIR,
  MT_BLOCK_ECONOMY_REQUIRE, MT_BLOCK_INLOG_DIR, MT_BLOCK_INLOG_MB, MT_BLOCK_EXAM_PROJECTS, MT_BLOCK_EXAM_OUTCOME,
  MT_BLOCK_EXAM_CHOOSE and MT_BLOCK_NEWCOMERS; round 986b adds --pay-pages-carry, MT_BLOCK_PLANNED_CARD,
  MT_BLOCK_FEED_COMPACT, MT_BLOCK_RESUME_KEPT, MT_BLOCK_ROWS_BITS, MT_BLOCK_KV_TYPE and MT_BLOCK_OWN_SYS_ROOM; round 992R
  adds --dir-two-halves, MT_BLOCK_REACH_NETWORK, MT_BLOCK_EXAM_VECTORS and MT_BLOCK_SUMMARY; round 995R adds --sealed-only,
  MT_BLOCK_EXAM_RESUME, MT_BLOCK_EXAM_ROWS, MT_BLOCK_FOLLOW_RANK, MT_BLOCK_FOLLOW_KEEP_MS, MT_BLOCK_RESERVE,
  MT_BLOCK_TAKEOVER_LOG, MT_BLOCK_TIER_P90 and MT_BLOCK_RELOAD_FAULTS.
- **C13 (`--outside`, program-spec 85; round P74; hs-o3-design 8.3 and 11.4, INV-13, decision 224):** the profile will run
  on devices outside the lab. head-serve's environment names `MT_BLOCK_EXAM_SHARE`; with `{exam_share}` the set's
  exam-share.txt is read by the engine's rule (its first 1,024 bytes, ASCII spaces, tabs and line ends dropped at both
  ends, 1 to 600 characters of digits, `:` and `,`; program-spec 81.2), a literal value is taken as it is; the text must
  hold mt-block's grammar (block-layer-spec 8n, mt-draw.h's parse_share): `E_MAX:E_MIN:N_SMALL:N_BIG:CAL`, the first four
  digits alone (at most 10, at most 4294967295), E_MAX from 1 to 999, E_MIN not above E_MAX, N_SMALL below N_BIG, CAL one
  value or 40 comma-separated, each from 1,000 to 4,000; no file, `0`, an empty text, E_MAX 0, or any text the rule or the
  grammar refuses is a miss, its reason named. head-serve's environment names `MT_BLOCK_BEACON` with a value that is not
  empty; when the value is `{bin}/NAME`, the set holds NAME and it is one JSON object (read strictly). The set: `--set DIR`,
  the folder that will be `{bin}`, or without it tools\release in the work tree, or at `--rev` the commit's
  tools/release; only a name of 1 to 100 of `A-Z a-z 0-9 . _ -` is read, from a folder at most its first 1 MiB. A file of
  the set that cannot be read is
  a C13 miss, never an input error (program-spec 85.2). Without `--outside` nothing of C13 runs and the result is as before
  P74 (OUT-I2).
- **Its end:** after the MISS lines, one line `PASS|FAIL: <n> children, <v> variables and <o> options checked against
  <REV or the work tree>[, for devices outside the lab (the set: <DIR or tools/release>)]; <m> miss(es)`; exit 0 with no
  miss, 1 with any, 2 with an `INPUT: <what>` line and nothing else when a child's source cannot be read (in the work tree
  or at `--rev`) or its `main` is not found. Section 6's table that cannot be parsed is a C7 miss. A profile or spec file
  that cannot be opened or decoded, or a profile that is not JSON, ends in Python's own error (exit 1, no `FAIL:` line):
  a caller takes only exit 0 with its `PASS:` line as a pass (update-trust-spec 4e's outside check does).
- **A `.patch` source (round 394, 4.7):** a source whose path ends in `.patch` is read as the added lines (`+`, not `+++`)
  of the files under `src/` and `ggml/src/` but `ggml/src/ggml-rpc/`; its removed and context lines are not read.
- **Its own test (`--selftest`, with `--rev` when given):** 41 lines since round 985 (33 at round 931; counted in the code:
  the profile as it is, thirteen C13 cases, twenty-seven changes), each PASS or FAIL, then `selftest: <passed> of <lines>`,
  exit 0 only with all. The profile as it is gives no miss. Eleven C13 cases, each with a set made in memory and C13 on:
  the share `0`, `0:0:50:5000:1000` (E_MAX 0), `150:50:50:5000:999` (a CAL below 1,000), `150:50:50:5000` (four fields),
  601 characters, no exam-share.txt, head-serve without MT_BLOCK_BEACON, a beacon that is not JSON: each a C13 miss; and
  `150:50:50:5000:1000` with a CR LF, a 40-value table, a literal value in head-serve's MT_BLOCK_EXAM_SHARE: no C13 miss.
  Then 21 changes, made in memory, each giving at least one miss of its own check: a test switch added (C5), a name no
  source reads (C3), an option the parser lacks (C4), a one-shot option (C5), a child's subcommand the one-shot `block-id`
  (C5; round 453), an unknown placeholder (C8), a lab path (C8), a wrong version (C2), a margin of 512 (C9), a P switch
  taken out of its role (C6), an R switch set (C5), an unknown exit action (C12), a required field missing (C1), an audit
  row taken out (C7), a llama.cpp copy's row taken out (C7; round 394), a switch in `base_env` (C10), an unknown
  subcommand (C4), a key twice (C1), a lab switch LAB_MEM_CARD in the member (C5; P69), MT_BLOCK_NGL's first mt-block.cpp line moved to line 1 (C14; round 931), LLAMA_MT_WAKE's llama.cpp line moved to line 1, off the patch's added lines (C14). The selftest reads the profile
  and the spec as the real run does; its C13 cases need no `--outside`. Added since that list was written: two C13 cases of round P88 (a good share padded past
  1,024 bytes: a miss; padded to exactly 1,024: none), three C8 cases of rounds P146 and P148 (the own keys file's, the
  key ages file's and the proven file's placeholder under another name), and round 985's three: an option an option reader
  parses with its audit row taken out (C7), mt-wc.h taken out of the member's sources (C15), and --dir-quiet given to the
  node with its row made O in memory (C5, by the untried list alone).
- **To replay:** `python tools\release\check_profile.py` (the work tree) and `python tools\release\check_profile.py
  --selftest`; on a commit: `--rev <commit>`; for devices outside the lab: `--outside` (with `--set <the folder that will
  be {bin}>`; today one C13 miss on tools\release, the share "0" until SX27's table, G.36 (e)). The release runs it itself:
  `repro-check.ps1 -Block -Release` on the commit's own profile and spec before any build and on the CPU set's folder after
  the compare, `repro-check.ps1 -CheckSet <the CPU set's folder> -Commit <commit>` at the signing (update-trust-spec 4e,
  "The outside check", rounds 853-854). It must be run again whenever a child's version changes or its source gains a
  switch: a new binary gets a new profile (plan 10a's seam). When a source's lines moved, cite_lines.py (below) carries section 6's lines first (C14).
- **Carrying the lines (tools\release\cite_lines.py; round 931):** `python tools\release\cite_lines.py [--rev REV] [--from REV] [--write]` reads the spec, the profile and the sources as check_profile does (its functions), and for each citation C14 refuses finds the same line of code in the target (the work tree, or `--rev`). The old line: the cited line at `--from` (default: the last commit that changed this file; a llama.cpp line in the patch `--from`'s profile names), which must hold the row's name; if it does not, the commits that brought that citation into this file are tried, oldest first. The new line: among the target's lines that hold the name, the one whose text, trimmed, equals the old line's, if only one does; if several do, the one at the same place among them as the old line among its equals at the old revision, when both hold as many. A version in brackets right after a citation is dropped. It prints one line per citation carried (row, old, new) and one per citation it cannot carry (row, old, and the target's lines that hold the name), changes only Read-at cells, writes the spec only with `--write` (line endings kept), and exits 0 when C14 has nothing left, 1 otherwise; what it cannot carry is carried by hand and named in the round's result.

## 9. What waits
- The engine's side (E1-E9), its head-serve client among them (program-spec 6.3), and its tests (program-spec 20's CT1, CT4 and CT6 against a fake child that prints its
  environment: RP-T1 the environment is the profile's and nothing else; RP-T2 a profile with a test switch refused;
  RP-T3 the base environment carries a card's runtime on a clean device, Windows and Linux).
- The network's side (N1-N8); round 382's MT_BLOCK_NODE_CTL_TOKEN.
- head-serve's owed items HS-O1 to HS-O4 (tests-owed row 129); HS-O3's exams end MT_BLOCK_EXAM's named gap.
- The founder's answers F1-F3: given (decisions 222-224, 27 Nov).
- The profile's target in dn_release.py (4.3): built in round P89 as a file of the `bin` kind (4.3's round 985 bullet); its
  first real use is the release's own set, at the ceremony.
- Round 985 (9 Dec): the gate of mt-node's test switches in a release's build line, and the 24 names it would close (4.7; open
  item E.8 (a)); every trial section 10 names; the engine's own compiled list of names it refuses in a profile (4.4 step 4)
  brought to section 6's new T and W rows and section 10's options (the program's lane); check_profile.py's whole run and
  selftest on the commit that holds this round, once at the end.

## 10. What was added since the profile's last versions, and its release value (round 985, 9 Dec 2026)
The profile last named mt-node v9.8l (round 930) and mt-block v2.232 (round 953); it now names v9.8ze and v2.246. This
table is every option, variable and build define the sources gained between them, read in the sources (the option loop and
its readers, every `getenv` of the children's sources and of the headers they include, every define a `#if` tests), not
taken from the rounds' reports. **The rule:** nothing untried is on in a release, and nothing that could change a person's
answer is on without the owner's word. Every name below is off in the source unless said otherwise, none was ever tried
(its round built it and ran the binary's own selftest alone), so the release value of each is ABSENT: the profile gains no
row for any of them, and check_profile's untried list refuses one that appears (section 8). The three marked GIVEN were put
in the profile by the program's rounds P146 and P148, before this round: they are named here as found, not changed.

| Name | Program | Since | What it turns on | In the source, without it | Release value |
|---|---|---|---|---|---|
| `--pay-signers FILE` | mt-node | v9.8s (round 960) | the path to the ledger of credits: the ledger's signers file (economy-protocol-spec 15.1) | off: no question to the ledger, nothing sent | ABSENT |
| `--pay-forward` | mt-node | v9.8s (round 960) | this node forwards sealed entries for its link partners (15.2) | off | ABSENT |
| `--pay-intake-direct ADDRESS,KEY` | mt-node | v9.8s (round 960) | the lab's shortcut, named in the code: the node dials the intake itself | off | ABSENT (class T: never shipped) |
| `--suspend-notice` | mt-node | v9.8v (round 965) | Linux: the system's suspend signal read from a `gdbus monitor` the node starts, a LEAVE said first | off on Linux (Windows has the notice with no option); since v9.8zf on by default on Linux where gdbus is found (decision 293), the option then only says its absence | ABSENT (decision 293: the default is the answer) |
| `--no-suspend-notice` | mt-node | v9.8zf (round 986) | the suspend notice off on every system | the notice as above | ABSENT (decision 293) |
| `--dir-quiet` | mt-node | v9.8w (round 969) | a quiet member: a view of 2, periods ten times longer, nothing announced, no relay offer (directory-spec 13.8) | off | ABSENT (section I, 29) |
| `--pay-work DIR` | mt-node | v9.8x (round 971) | earning: the block layer's work folder read and carried to the ledger (directory-spec 3b.13) | off: nothing new said, sent, read or written | ABSENT |
| `--pay-tickets LIMIT,STOCK` | mt-node | v9.8x (round 971) | tickets asked ahead of the heads' use | off | ABSENT |
| `--pay-answers9` | mt-node | v9.8z (round 977) | the ledger's answers by the format-2 check, the denied list and the active lines from the answer (3b.13b) | off: the older checks | ABSENT |
| `--pay-evidence` | mt-node | v9.8z (round 977) | the block layer's evidence records carried to the ledger | off | ABSENT |
| `--pay-fwd-large` | mt-node | v9.8z (round 977) | a sealed entry of 1,025 to 2,048 bytes through a forwarder in two parts | off: 976 bytes at most | ABSENT |
| `--dir-dialback6` | mt-node | v9.8z (round 977) | the IPv6 door proved by a dial-back over IPv6 (directory-spec 13.6b) | off: IPv4's alone | ABSENT (its trial needs two devices with global IPv6 addresses) |
| `--dir-meet6` | mt-node | v9.8z (round 977) | the meeting points on the IPv6 DHT as well (5.1e) | off | ABSENT |
| `--relay-window-mend` | mt-node | v9.8z (round 977) | a relayed pair's bucket at half its share's Q (link-path-spec 8d) | off: one second of its share | ABSENT (section I, 22: it changes every relay's burst) |
| `--opener-ttl N` | mt-node | v9.8z (round 977) | the hops an opener lives, 2 to 8 (link-path-spec 8a) | 2 | ABSENT: the code's 2 (class R) |
| `--loop-qos` | mt-node | v9.8z (round 977) | macOS: the loop's thread asks the user-interactive class (21c) | off; never compiled | ABSENT |
| `--dir-revoke-swarm` | mt-node | v9.8z (round 977) | kind 6: an owner's REVOKEs told in the swarms (5b.5) | off: the push every 10 minutes | ABSENT (section I, 28) |
| `--dir-layout-strict` | mt-node | v9.8z (round 977) | a published range off its model's units gets no swarm (5a.31) | off | ABSENT |
| `--dir-recover LIST` | mt-node | v9.8z (round 977) | 5c.19's parts 1 to 4 for every head core | `off` | ABSENT |
| `--pay-answers10` | mt-node | v9.8zb (round 980) | the ledger's answers by its header's newer check, the denied list by pages (3b.13c) | off | ABSENT |
| `--pay-kinds` | mt-node | v9.8zb, v9.8zd (rounds 980, 983) | seeding, relay and directory work counted and carried; nothing settled (3b.13c to 3b.13e) | off | ABSENT |
| `--pay-pages-carry` | mt-node | v9.8zg (round 986b) | the denied list's pages carried among members, each checked alone (directory-spec 3b.13c) | off | ABSENT |
| `--sealed-only` | mt-node | v9.8zj (round 993) | a sealed node only: no start without a key or as v6.3's introducer, v6.4's cards and introductions from a sealed partner dropped, MTR1 counted (link-security-spec 9g) | off: as v9.8zi (SO-I1) | ABSENT (SO1-SO6 owed; then the profile gives it, its own round) |
| `--dir-two-halves` | mt-node | v9.8zh (round 986c) | the head's view in two halves: near lists, the walk, the kept view, WATCH, MPONG's busy byte (directory-spec 5c.23) | off: the view as v9.8zg's (DIR-I158) | ABSENT (dir-emu's HN1-HN4, swarmsim's piece 10 and the nodes' trial owed) |
| `--dir-look` | mt-node | v9.8zd (round 983) | the look for a model's holders, `dir holders` (10.17.5) | off | ABSENT |
| `MTL_GATE_TEST_SWITCHES` (a build define) | mt-node | v9.8z (round 977) | every test switch reads as not set unless MTL_TEST is set (link-spec 14a) | not defined: 24 test switches read without MTL_TEST | GIVEN by the release's line since round 986 (decision 295: build-msvc.ps1 -Release or -ReleaseKeys; repro-check.ps1 -Release); lab builds unchanged; its whole list owed (4.7) |
| `MTL_MAC_POWER` (a build define) | mt-node | v9.8v, v9.8z (rounds 965, 977) | the Mac's suspend notice (IOKit) | not defined; never compiled | NOT GIVEN |
| `MT_NO_PAY` (a build define) | mt-node, mt-block | v9.8s, v2.237 (rounds 960, 968) | leaves the path to the ledger out of the build; a tree without the ledger's header builds so by itself | not defined in the lab's tree | the release lane's, with the release's commit (4.7); in either form the path is off without its options |
| `MT_BLOCK_OWN_KEYS` | mt-block | v2.235 (round 964) | a member whose card backend cannot wipe serves its own key and this file's keys alone (block-layer-spec 8s) | unset: its own key alone | GIVEN since round P146 (`{own_keys_file}`, left out on a computer with no owner); never tried |
| `MT_BLOCK_ECONOMY` | mt-block | v2.237 (round 968) | 1: the signed counts of work between a head and its members (8l) | off: no statement of it is reached | ABSENT |
| `MT_BLOCK_ECONOMY_DIR` | mt-block | v2.237 (round 968) | the folder of the counts, shared with the node's --pay-work | empty: the counts off | ABSENT |
| `MT_BLOCK_ECONOMY_REQUIRE` | mt-block | v2.237 (round 968) | 1: a join with no ticket refused | off: served, uncounted | ABSENT (section I, 17) |
| `MT_BLOCK_KEY_AGES` | mt-block | v2.238 (round 970) | the days each key was seen, from the node's file, for the newcomers' rule | unset: this run's own memory; read only inside the newcomers' rule | GIVEN since round P148 (`{key_ages_file}`); it decides nothing while MT_BLOCK_NEWCOMERS is absent, and that one stays ABSENT |
| `MT_BLOCK_PROVEN_FILE` | mt-block | v2.238 (round 970) | head-serve's file of the keys whose proofs it checked, kept across its runs | unset: no file, each run proves anew | GIVEN since round P148 (`{proven_file}`); never tried |
| `MT_BLOCK_INLOG_DIR` | mt-block | v2.240 (round 973) | the head's kept input spilled, sealed, to a file of this folder beyond its bound (chain-spec 27.10 (2)) | no folder: every row stays in RAM | ABSENT (4.2's `{inlog_dir}` is used by no row) |
| `MT_BLOCK_INLOG_MB` | mt-block | v2.240 (round 973) | the bound, in MB | 256; acts only with the folder | ABSENT: the code's 256 (class R) |
| `MT_BLOCK_EXAM_PROJECTS` | mt-block | v2.242 (round 976) | "1": a decoy's project and opening from the registry (8q HS3.3e3) | off | ABSENT |
| `MT_BLOCK_EXAM_OUTCOME` | mt-block | v2.243, v2.244 (rounds 978, 979) | "1": a decoy's outcome kept and taken up again by a later process (8q, HS3.5a) | off | ABSENT |
| `MT_BLOCK_EXAM_CHOOSE` | mt-block | v2.243 (round 978) | "1": a decoy chooses its own members (8q, HS3.4b) | off | ABSENT |
| `MT_BLOCK_PLANNED_CARD` | mt-block | v2.247 (round 987) | the model bound to the engine's planned card by its PCI bus id (decision 302, CARD-I1) | not bound | ABSENT (no two-card device in the lab; the engine's handing is the engine lane's) |
| `MT_BLOCK_FEED_COMPACT` | mt-block | v2.248 (round 989) | "1": the compacted feed of a joiner (chain-spec 27.10 (3)) | off: the log fed as it was sent | ABSENT (plan 12 part 2's comparison owed) |
| `MT_BLOCK_RESUME_KEPT` | mt-block | v2.248 (round 989) | "1": the resume from kept logs (27.10 (3)) | off: the chain replay | ABSENT (part 2's comparison owed) |
| `MT_BLOCK_ROWS_BITS` | mt-block | v2.248 (round 989) | "16": rows and answers rounded to bfloat16 at the head (27.11 stage 3) | 32 | ABSENT (part 2's comparison owed) |
| `MT_BLOCK_KV_TYPE` | mt-block | v2.248 (round 989) | "q8_0": a member's caches at q8_0 (27.11 stage 3) | f16 | ABSENT (part 2's comparison owed) |
| `MT_BLOCK_OWN_SYS_ROOM` | mt-block | v2.248 (round 989) | "1": the own run's room from the system on Linux and macOS (8r, G.20 (f2)) | off | ABSENT (part 2's comparison owed) |
| `MT_BLOCK_REACH_NETWORK` | mt-block | v2.249 (round 990) | "1": head-serve's reach `network`, strangers ranked after own and friends' (8q round 990 (1)) | `network` refused `not_built` | ABSENT (HS40's trial owed; the price and the queue are the program's and the economy's) |
| `MT_BLOCK_EXAM_VECTORS` | mt-block | v2.249 (round 990) | "1": the exams' class vectors (8q HS3.4d) | off: no vector counted or drawn | ABSENT (the exams' trials owed) |
| `MT_BLOCK_SUMMARY` | mt-block | v2.249, v2.250 (rounds 990, 991) | "1": the summary before a cut, its event and resume entry (chain-spec 27.11 stage 4) | off: 23.5's cut alone; a `summary` entry refused | ABSENT (LN-M4 and the owner's reading of the request's wording first: what a person is shown changes) |
| `MT_BLOCK_EXAM_RESUME` | mt-block | v2.253 (round 992) | "1": a decoy's resume kept on disk and sent as text (8q round 992 (1)) | off: a decoy ends with his process | ABSENT (RS1-RS6 owed) |
| `MT_BLOCK_EXAM_ROWS` | mt-block | v2.253 (round 992) | "1": a decoy's stranger blocks' rows recorded (8q round 992 (2) (a)) | off: nothing recorded | ABSENT (RW1-RW4 owed) |
| `MT_BLOCK_FOLLOW_RANK` | mt-block | v2.254 (round 994) | "1": D1's releases by Tc, followers kept (later-phase-spec 1.10 (a)) | off: D1 as v2.253 | ABSENT (FR1-FR2, C0-M1 to C0-M4 owed) |
| `MT_BLOCK_FOLLOW_KEEP_MS` | mt-block | v2.254 (round 994) | the follower rank's bar, ms | 1,000; read only with MT_BLOCK_FOLLOW_RANK | ABSENT (with FR1) |
| `MT_BLOCK_RESERVE` | mt-block | v2.254 (round 994) | n places for replacing joins only (later-phase-spec 1.10 (c)) | 0: no reserve | ABSENT (RV1-RV2 owed) |
| `MT_BLOCK_TAKEOVER_LOG` | mt-block | v2.254 (round 994) | "1": the TAKEOVER line (1.10 (d), chain-spec 7) | off: no line | ABSENT (TK1 owed) |
| `MT_BLOCK_TIER_P90` | mt-block | v2.254 (round 994) | "1": the tier test on the 90th percentile (6.8 (a)) | off: the tier's mean as v2.253 | ABSENT (TP1 after F3-M2) |
| `MT_BLOCK_RELOAD_FAULTS` | mt-block | v2.254 (round 994) | n: the RELOAD watch over n major faults a second (6.8 (b)) | 0: off | ABSENT (RL1 with F3-M1; the 200 a guess) |

- **Thirty-five rows:** twenty-one options and two build defines of mt-node, one define of both programs, eleven variables
  of mt-block. **Twenty-two test switches** came in the same rounds, each a T row of section 6 and never in a profile:
  mt-node's MTD_TEST_REACH6, MTD_TEST_SHORT_ONE_S, MTL_TEST_FRC_MEET_MAX, MTL_TEST_FR_BADHASH, MTL_TEST_FR_CUT, MTL_TEST_FR_DROP_OFFER, MTL_TEST_FR_EARLY, MTL_TEST_FR_UNCONF_S, MTL_TEST_INV_LIFE_S, MTL_TEST_INV_NO_MEET, MTL_TEST_PAY_CLOCK_ADD, MTL_TEST_PAY_LIFE_S, MTL_TEST_PAY_START_S, MTL_TEST_PAY_WATCH_S, MTL_TEST_REC_HEAR_S, MTL_TEST_REC_WAIT_S, MTL_TEST_STORE_LIFE_S (each read only with MTL_TEST); mt-block's MT_BLOCK_TEST_NOWIPE_OWN, MT_BLOCK_TEST_DFIN_REFUSE,
  MT_BLOCK_TEST_SLOT_EST_MS, MT_BLOCK_TEST_BAD_COUNT and MT_BLOCK_TEST_NO_COUNT.
- **Not switches, so not in the table:** the control port's new words (`dir pay ...`, `dir holders`, `dir revoke-swarm`,
  `dir layout`, `store-port`): the engine sends a word only where its own round built the caller (program-spec), and each
  answers `err` or nothing new while its option is absent; dir-emu's options (a lab tool, never in a release); the
  engine's and the ledger tool's own options (not children of this profile).
- **No row of the model's run changed:** MT_BLOCK_RS, MT_BLOCK_MTP, MT_BLOCK_CTX, MT_BLOCK_PLACE_CTX, MT_BLOCK_PIPE,
  MT_BLOCK_BATCH, MT_BLOCK_CHUNK, MT_BLOCK_INFLIGHT, MT_BLOCK_NGL, MT_BLOCK_HEAD_NGL, MT_BLOCK_CPU_ONLY and
  MT_BLOCK_EXPERTS_CPU keep section 6's classes and values; round 985 only carried their Read-at lines.
