# DeepNile: the device's runner (the work order's item 14: open item C.6)

## ملخص بالعربي
- **المشكلة (C.6):** لما الشباك يتقفل، ممكن يفضل llama-server أو سيرفر الـRPC شغال، ماسك ملفات الـDLL والرامات. وسيرفر
  الـRPC على الماك علّق أكتر من مرة لما الطرف التاني مات (الجولات 54 و147 و154 و155).
- **الحل:** برنامج واحد على الجهاز (dn-run) هو اللي بيشغّل السيرفرات:
  - أي سيرفر شغّله بيموت معاه، حتى لو هو نفسه اتقفل بالعافية.
  - بيشيك على كل سيرفر كل 5 ثواني، ولو علّق بيعيد تشغيله.
  - لو سيرفر فضل يقع ويقوم، بيوقفه شوية ويقول، عشان الجهاز ميفضلش شغال على الفاضي.
  - عمره ما بيقتل برنامج هو مش اللي شغّله.

## 1. Why
- A closed window can leave llama-server or ggml-rpc-server running, holding the DLLs and their memory (C.6).
- The Mac's RPC server stopped answering after its client was killed (round 54) or stopped (147, 154, 155); at 05:38 on
  14 Nov the whole Mac went silent while a member loaded after a frozen one (154c). Nobody restarted it.
- A product needs one supervisor per device, with a watchdog.

## 2. What it does
- It starts the servers it is given (a JSON file: for each, a name, the command, a health check, its stop), keeps them
  tied to its own life, checks their health, restarts a dead or hung one, and stops them all on request.
- It runs one copy per device (a lock file in the store's folder, docs\fetch-spec.md section 2).

## 3. The tie: no server outlives the runner
- **Windows:** every server is started suspended, put in a job object that kills its processes when the job's last
  handle closes (JOB_OBJECT_LIMIT_KILL_ON_JOB_CLOSE), then resumed: the runner's end (a crash, a kill, the window
  closed) ends every server and every process a server started.
- **macOS and Linux:** every server runs under a small watcher (the runner itself, `--watch`) in a group of its own; the
  watcher ends the group when the runner's process is gone (it checks every 0.5 s). Linux also sets the parent-death
  signal. (A watcher killed by hand on purpose is the one way to orphan a server: named, not handled.)

## 4. Health
- Each server has a check: `tcp HOST:PORT` (a connection within 2 s) or `none` (alive is enough).
- Checked every 5 s once the server has had its start time (`start_s`, default 60 s: a model takes time to load).
- Three failures in a row (15 s): the server is hung: stopped (section 6) and started again.

## 5. Restarts
- A server that exits, or is stopped for its health, starts again after 1, 2, 4 ... 60 s (doubling; back to 1 s once
  it has been up 10 minutes).
- Five starts within 10 minutes: a crash loop: it is left stopped for 30 minutes and said so; then tried again.

## 6. Stopping
- On request (a "stop" line on the runner's local control port, Ctrl+C, or the system's stop): every server is asked
  to stop (Ctrl+Break on Windows, SIGTERM elsewhere), then killed after 10 s; the runner ends last.
- The runner never kills a process it did not start (R3): a port taken by another program is reported ("port 50052
  is held by another program"), never "fixed".

## 7. Its log
- One line for every start (with the process id), exit (with its code), health failure, restart, crash loop and stop,
  with the time: what the device's owner reads.
- With the flight recorder on (section 12), the same lines also go to the recorder as `runner-<hour>.log`, and each
  server's own output with them, bounded (O-I3).

## 8. Failure cases
| Case | Action |
|---|---|
| the runner killed hard, or its window closed | Windows: the job ends every server; elsewhere: the watchers end theirs within 1 s |
| a server exits | started again (section 5) |
| a server hangs (its check fails 3 times) | stopped and started again |
| a server ignores the stop | killed after 10 s |
| a crash loop | 5 starts in 10 minutes: 30 minutes stopped, said so |
| a server's port held by another program | reported; nothing killed |
| a second runner on the device | refused (the lock) |

## 9. Invariants
- **R1** no server outlives the runner by more than 2 s;
- **R2** a hung server is started again within 20 s of its check failing first;
- **R3** the runner kills only processes it started (and their children);
- **R4** a crash loop never churns: at most 5 starts in 10 minutes;
- **R5** every start, exit, failure and stop is logged.

## 10. Tests (tools\run\test_run.py; this PC; the Mac's and Linux's watcher when run there)
RN1 the runner killed hard: its servers (and a server's own child) gone within 2 s; RN2 a server that exits: started
again after ~1 s; RN3 a hung server (its port stops answering): started again within 20 s; RN4 a crash loop: 5 starts,
then stopped (the pause shortened by a test switch) and said so; RN5 stop: each server asked, one that ignores it killed
after 10 s; RN6 a port held by another program: reported, that program alive; RN7 a second runner refused.

## 11. Members under the runner (plan 04's round 04.11; specified 17 Nov from the plan; built 17 Nov, its tests owed)
- An mt-block member is one entry of the runner's JSON: `{"name": "member-<first>-<last>", "cmd": [<mt-block>,
  "member", <model>, <first>, <port>, <end>], "check": "tcp 127.0.0.1:<port>", "start_s": 120, "stop": "ctrl-break"}`;
  its door answers at once (I20), so a tcp check never waits for the model. A member that exits 3 (it refused: the
  share does not fit, round 170) is not a crash: the runner waits 60 s before starting it again and does not count it
  in the crash loop (NEW: an `"exit_ok": [3]` list a server may give).
- The runner's own start at the device's start is the installed program's (an autostart entry: the program's, not
  this plan's); in the lab the founder starts it.
- The watcher killed by hand on purpose stays runner-spec 3's named limit: a user who kills the watcher of his own
  server meant to; the systems' service managers (a Windows service, launchd, systemd) would close it and are the
  installer's (the program's).
- The lab's launchers: NEW: tools\run\lab-mac.json (the Mac's RPC server and, when started on purpose, its mt-block
  member) started on the Mac through the lab's control port (CLAUDE.md: changes on the Mac only that way or by the
  founder's paste); this PC's chat scripts stay as they are (they are the lab chain's: plan 07).
- ggml-rpc-server (the lab chain's server) is not the network's member: mt-block's member frees and refuses (I6, I9);
  the RPC server's fix is not planned (the lab chain only).
- tools\supervisor: supervisor.py and its plans files are retired (the block server's own takeover, rounds 154 and
  265, and the chain's, 04.4-04.5, replace a failover between llama-server plans); its README says so; relay.py stays
  as the suite's line-fault tool (CH17, LF2, LF5). Nothing moved or deleted.
- **As built (17 Nov, tools\run\dn_run.py):** a server's `"exit_ok": [codes]`: such an exit is logged `REFUSED`, its start
  taken out of the crash count (and out of an update's trial, 4's TRYING), and the server started again after 60 s
  (x the test factor); any other exit is a crash as before. `"stop"`: any word but `tcp` is the signal (CTRL_BREAK on
  Windows, SIGTERM to the group elsewhere), so the member's `"ctrl-break"` means it. `"off": true` keeps an entry
  written but not run. NEW tools\run\lab-mac.json: the Mac's RPC server (found under $HOME as the lab's Mac control script finds
  it; port 50052; exit 3 when it is not found, a refusal) and an mt-block member entry kept off with placeholders
  (VERSION, MODEL, FIRST, END) a round writes in. tools\run\test_run.py: RN8 (exit_ok: started again after 12 s at the
  test factor 0.2, no AGAIN, no crash loop) and RN9 (a fake member killed hard: started again within 2 s, its door
  answers; SKIP until 04.2's fake engine is in a build). tools\supervisor\README.txt says retired. Failure cases: an
  exit_ok exit five times in a row is no crash loop (it is refused each time, every 60 s: the member's share does not
  fit and its owner sees REFUSED); the runner on the Mac killed with its watcher: runner-spec 3's limit.

## 11b. A member that cannot wipe (decision 131; written 18 Nov 21:15, before its code)
- A server entry may name `"repair": [command...]` (the program's install check: update-trust-spec 4f). Exit 7 from that
  server (an mt-block member whose backends cannot wipe: zero-backends-design 10c) is a refusal, not a crash: the runner
  runs the repair command once (300 s at most; its exit and last line logged as REPAIR), then starts the server again at
  once. A second exit 7 within 10 minutes of the first: the server is stopped and stays stopped until the runner's next
  start (NOWIPE said once: the program tells its owner); a repair that exits 2 stops it the same way at once. Without a
  "repair" entry, exit 7 stops the server at once (NOWIPE).
- Invariant R-I8: a server that exited 7 is never started again without a repair run between, and never more than twice
  in 10 minutes.
- **The install check at the start and before a new release** (decision 131's layer 1, "at every start and after every
  update"; written 18 Nov 23:56, before its code): the config's NEW `"install_check": [command...]` (the program's
  `dn_update.py --check-install DIR`; "{release}" in it becomes the release folder, as in the selftest's command) runs
  (a) once at the runner's start, before any server starts, on the current release's folder, and (b) in an update's
  DRAINING, after the new release's selftest and before TRYING, on the new release's folder. Exit 0 or 4: go on (4 said:
  REPAIRED, each change in its output); exit 2, a timeout (300 s) or a start that fails: at the start, every server with a
  "repair" entry stays stopped (NOWIPE said once; the others start: a server that holds no one's words is not this rule's);
  in an update, the update rolls back (its "why": the install check). Without "install_check" nothing changes.
- Invariant R-I9: no server with a "repair" entry starts on a release whose install check has not passed in this
  runner's life (exit 0 or 4).
  - *A halt too (19 Nov 00:50, the audit's finding 17):* a halt that switches to the earlier release runs the install
    check on that release's folder before the server starts again; exit 2: the servers with a "repair" entry stay
    stopped (NOWIPE said), as at the start.

## 11c. A part loaded on an ask (the audit's finding 10, the runner's half; member-offer-spec 17; directory-spec 15.3; written 19 Nov 04:51, before its code)
- **Why:** a head whose block pauses asks holders of that part on disk to load it; their mt-node writes an `"asked"` entry
  into advice.json and never loads anything (DSK-I1). The device's program loads; in the lab, the runner is that program.
- **CONFIG's optional "asked":** `{"advice": D\advice.json, "offer": the offer file, "parts": [{"model": "<32 hex>",
  "first": F, "last": L, "file": PATH}], "member": {"cmd": [..., "{file}", "{first}", "{port}", "{end}", ...], "cwd",
  "env", "port_base": P, "max": 2, "start_s": 120, "stop": "ctrl-break", "exit_ok": [3]}}`. "parts" is this device's own
  list of its parts on disk (the program's, as mt-node's D\disk.txt); `{end}` is last + 1, `{last}` the last layer.
- **Every 5 s** it reads advice.json's `"asked"` list and the offer file. An entry is loaded when all hold: its `asked` is
  1 or more; its own `load_on_ask` is 1 **and** the offer file's `load_on_ask` is 1 now (the owner's word, read by the
  runner itself: RA-I1); its (model, first, last) is on "parts" (RA-I2); no asked member runs for it already; fewer than
  "max" asked members run (RA-I3); the offer's `places` is not 0 (no room, or DRAINING: nothing started).
- **The member:** a server named `asked-<model's first 8 hex>-<first>-<last>`, its cmd the template filled in, its port
  port_base + its slot (0 to max - 1, the lowest free), its check `tcp 127.0.0.1:<port>`; from then on every rule of the
  other servers (health, restarts, the crash loop, exit_ok, the flight recorder). Said: `ASKED <name>: started for N
  askers (member-offer-spec 17)`.
- **The end:** an asked member keeps running after its asks end (it serves what it loaded, as a member the adviser
  advised; named: no unload when idle, the program's later); it is stopped when the offer's `load_on_ask` is no longer 1
  (`STOPPED <name> (the owner's offer no longer allows a load on an ask)`) and when the runner stops.
- **Failure cases:** advice.json missing or unreadable: nothing (said once); the offer unreadable: taken as
  `load_on_ask` 0, nothing loaded; asks while the owner says 0: `ASKED: N asks, the owner's offer says load_on_ask 0:
  nothing loaded`, once an hour; a part not on the list: `ASKED: <model 8> F-L is not on this device's list`, once an
  hour a part; its file missing: `ASKED: <file> missing`, once an hour, not started; "max" reached: said once an hour; the
  member's port held by another program: the HELD rule; the member exits 3: exit_ok's 60 s.
- **Invariants:** **RA-I1** a member is started on an ask only while the owner's offer says `load_on_ask` 1, and stopped
  when it no longer does (DSK-I1); **RA-I2** only a part on this device's own list is ever started; **RA-I3** at most
  "max" asked members run at once.
- **Tests (tools\run\test_run.py; dummy_server.py as the member):** RN12 an asked entry with the offer's `load_on_ask` 0:
  no member within 3 checks and the "says load_on_ask 0" line; set to 1: the member started within two checks, its port
  answers; a second entry for a part not on the list: never started, its line said; the offer back to 0: the member
  stopped. RN12b "max" 1 and two listed parts asked: one member, the "max" line.

## 12. The flight recorder and the means' input (plan 05's round 05.8; latency-observability-spec B4.1; built 18 Nov, its tests owed)
- **The recorder:** the config's `"flight": {"dir": F}` turns it on. Every server (but one whose entry says `"flight":
  false`) is started with its output on a pipe; a thread of its own reads it (a server never blocks on a full pipe) and
  writes it to `F\<name>-YYYYMMDDHH.log`, the UTC hour, and to its `out` file too when it has one; the runner's own log
  lines go to `F\runner-YYYYMMDDHH.log`. Bounds (O-I3): at most 24 files a name and 20 MB in all, the oldest removed first,
  the servers' files before the runner's own (round 314: a server writing 1 MB a second had erased the runner's small log
  of its starts and crashes, the record the recorder exists for; the runner's files go only when no server file is left
  to remove); a server may not be named "runner" (refused at the start); one hour's file alone above 20 MB is started
  again. It removes only files of its own form (`<name>-<10 digits>.log`) in
  its own folder. Under 2 GB free on that disk it stops writing and says so once. Nothing of it leaves the device; a bug
  report is the owner's act (the program zips the folder when he asks: the program's). Without `"flight"` nothing changes:
  `out` is opened as before.
- **The means' input:** the config's `"agg": {"out": D\agg.in, "counters": <mt-block's MT_BLOCK_COUNTERS file>, "release":
  "MAJOR.MINOR.PATCH"}` (the release defaults to the update state's current one). Every minute the runner writes mt-node's
  `D\agg.in` (a temporary file and a rename): `RELEASE COUNTER VALUE` lines over the trailing hour: counter 1 the crashes
  (exits the runner did not ask for, not an `exit_ok` refusal) in the last hour, at most 60; 2 failed answers a 1,000
  answers and 3 mismatches a 1,000 steps, the differences of the cumulative counters file against its snapshot of an hour
  before; 4-19 the step histogram's buckets as fractions of the hour's steps; 20 the device (1). RELEASE = MAJOR x 1,000,000
  + MINOR x 1,000 + PATCH.
- **Test switch (named):** `MT_RUN_TEST_HOUR_S` makes the recorder's hour and the means' window that many seconds.
- **Failure cases:** the folder cannot be written (the bytes are counted as dropped; the server runs on); the counters
  file missing or damaged (counters 2-19 left out of that minute's file); the disk under 2 GB (the recorder stops, said
  once); a server that writes faster than the disk (its pipe fills, its writes wait: the reading thread writes a chunk at a
  time; a server that writes 20 MB an hour keeps only its last 20 MB).
- **Tests:** test_run.py's R1a (24 files a server, its first removed, an hour of 2 s) and R1b (never above 20 MB, the first
  removed, 1 MB a second, an hour of 10 s; the runner's own file present).

## 13. A memory cap a server (open item A.18; round 967, 9 Dec 2026; written before its code; built, its tests owed)
- **Why.** A model server that takes more memory than the device has free makes the system page to its drive (rounds 274
  and 310: 20 GB to 0.2 GB in 11 s, faster than any poll; a drive worn by it reset 317 times in a week). A poll comes too
  late; a cap does not. The block suite has it since round 497 (tools\mt-block\suite\memguard.py); this is the runner's.
- **Nothing changes without it.** A config with no `mem_cap` and no server's `mem_cap_mb` or `mem_need_mb` runs exactly as
  before: no cap, no hold, no new log line (R-M2). The release's configs name none today; the lab's do.
- **The config.** Top level, optional: `"mem_cap": {"margin_mb": M, "min_mb": N}` (M default 6144, N default 1024): every
  server is capped at what the device has available when that server starts, less M. A server's own, optional:
  `"mem_cap_mb"`: a number above 0 (that many MB, whatever is available), 0 (this server has no cap), or `"avail"` (available
  less the margin, with no top-level entry needed); `"mem_need_mb"`: what the server is known to take in all, counted before
  it starts.
- **The hold (every system).** Before a start: with `mem_need_mb`, available less the need must leave the margin; in the
  `avail` way, available less the margin must be at least `min_mb`. Else the server is not started: `HELD <name> : memory:
  <why>: not started (checked again in 30 s)`, said once until it starts; never counted as a crash (R4 untouched).
- **The cap (Windows).** The server's job (section 3's, one a server) also carries JOB_OBJECT_LIMIT_JOB_MEMORY: the
  committed memory of the server and of every process it starts may not pass the cap in all. An allocation over it fails
  inside the server, which ends by its own error path; the runner sees an exit like any other (section 5). At a capped
  server's exit the runner logs `MEM <name> : its job's peak <P> MB of its cap <C> MB`: a fact for whoever reads the log, no
  verdict. At its start: `CAP <name> : <C> MB committed in all (<way>)`.
- **What the cap does not count (named).** (1) A file mapped and not copied (a model mapped, weights shared between
  processes): its pages are the device's memory but not the job's commit. `mem_need_mb` and its hold are for that; a lab
  model server over RPC reads its file and never maps it (the guide's rule). (2) On Windows a process's card allocations are
  charged to its commit (WDDM; round 677): a server that uses the card gets a fixed `mem_cap_mb` that holds its card bytes
  too, or 0; the `avail` way would count memory that never pages. (3) macOS and Linux: no cap is set (a shortcut, named: the
  watcher has no job; an address-space limit would count mapped files); the hold acts, and `NOTE <name> : no memory cap on
  this system: the hold alone` is said once a server.
- **Failure cases.**

| Case | Action |
|---|---|
| a bad value (a negative number, a word that is not `avail`, a margin or a minimum under 0) | the runner refuses the config at its start (exit 2), naming the server |
| the job cannot take the limit (Windows refuses it) | that server is not started (`ERROR`, again in 60 s): a cap asked for is never silently dropped |
| available less the margin under `min_mb`, or available less the need under the margin | the hold: not started, checked again in 30 s |
| a server passes its cap | its allocation fails; its exit is an exit (section 5: backoff, then the crash loop's pause); the MEM line says the peak |
| a server's child passes the cap | the same: the job counts every process of it |
| the device's memory is taken by another program after the start | nothing: the cap was set from what was available then (named: a cap is not a reservation) |
| an update's trial (update-trust-spec 4) whose server has a cap | an exit at the cap counts as any crash of the trial (3 within 10 minutes: rolled back); a hold is not a crash, and the trial's hour runs on while its server is held (named: a held hour proves nothing; no release config names a cap today) |

- **Invariants.** **R-M1** on Windows a server whose config asks for a cap never runs outside a job that carries it.
  **R-M2** a config that asks for none behaves as before this section, line for line. **R-M3** a hold starts nothing and
  kills nothing.
- **Pure parts and their selftest** (`python dn_run.py --selftest`; no process, no job made): `mem_cfg_error` (a config's
  bad values), `mem_plan` (none, a cap, or a hold, from the two entries and the MB available), `job_flags` (the tie alone;
  the tie with the limit), the limit structure's size (144 bytes on 64-bit Windows).
- **A test switch (named):** `DN_RUN_TEST_AVAIL_MB`: the MB available, in place of the system's figure: a number, or `@FILE`
  whose number is read at each start.
- **Tests owed (tools\run\test_run.py; written with this section, not run):** MC1 a server capped at 256 MB whose stand-in
  takes 512 MB: it exits, the MEM line is there, it is started again by section 5; MC2 the same cap, 64 MB taken: it
  stays up; MC3 `mem_need_mb` over what the switch says is available: HELD once, no start, then started when the switch's
  file says more; MC4 a config with no entry: no CAP, MEM or HELD line.
- **The lab's other half:** lib\lab-common.ps1's `Lab-MemCap` (a started process put in a capped job of its own) for the
  scripts that start a model server themselves; its pure parts by `Lab-MemSelftest`.
