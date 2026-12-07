# DeepNile: what a member sees of a user's words, and how little it keeps (the founder, 16 Nov ~16:00)

## ملخص بالعربي
- **العضو بيشوف إيه:** حالات النص اللي جوه الموديل في الطبقات اللي هو شايلها، مش الكلمات نفسها. بس الحالات دي ممكن
  تترجم لنص بدرجة ما، وده أسهل في أول طبقات وآخر طبقات.
- **اللي هنعمله:**
  1. جهاز المستخدم يمسك أول طبقات وآخر طبقات، فالعضو يشوف النص بس. وهنقيس لكل موديل الرأس لازم يمسك كام طبقة.
  2. محدش يشوف محادثة كاملة، والأعضاء بيتغيروا.
  3. أول ما الجلسة تخلص، ذاكرتها على الكارت والرامات تتصفّر، مش بس تتعلم إنها فاضية. ومفيش أي حاجة من كلام المستخدم
     تتكتب على الهارد أو في اللوج.
  4. أي تلاعب نقدر نثبته، الجهاز وصاحبه يتحظروا.
- **اللي مش هنقدر عليه، ونقوله بصراحة:** صاحب الجهاز لو عدّل البرنامج وقرا الرامات بتاعته، مفيش برنامج يقدر يكشف ده
  بثقة. الحماية الحقيقية الوحيدة لده هي هاردوير الحماية (TEE)، ودي مش موجودة في كروت الناس النهارده.

## 1. What a member holds of a conversation
- **The rows:** the hidden states that enter and leave its layers (n_embd numbers a word), for every word of the
  conversation, prompt included.
- **Its state:** the attention cache (keys and values) and the recurrent state of its layers, for the session's length.
- **Never:** the words themselves, the user's address (the link shows the head's device key and an address, not the
  user's identity beyond that), or the answer's words (the head picks them). Nor a head's key on its disk (plan 06's
  round 06.4: a member keeps a named head's key in memory for the session only, and its log names the head by 8 hex
  characters of a hash keyed with a secret of that member run: block-layer-spec I23, KEY-I3). Nor a list of the heads it
  served: the newcomers' record of capacity-spec A9 (when a head's key was first seen) is kept in memory only, each key by a
  hash keyed with that run's secret, and dies with the run (the audit of 19 Nov, finding 21: its first form wrote the keys to
  `<key file>.seen`).
- **The risk:** hidden states can be turned back into text (inversion); the first layers' states are close to the input
  words, the last layers' close to the next word. Middle layers are harder, not impossible.

## 2. The measures
- **With the economy's protocol (economy-protocol-spec 4.5, 9.1, 9.6; noted in round 588):** what the ledger's signers see (9.6: device keys, owner keys, payees, wallets and work by hour; never words, never addresses), the forwarder (9.1), and counts sealed on disk (4.5).
1. **The head keeps both ends (to measure, then a rule):** the user's device computes the first k and the last k layers
   (and the output). How large k must be is measured per model: the share of words an inversion model recovers from
   the states of each layer (open item A-C3, "exposure by layer"). Until measured: the head keeps the embedding and the
   output only (as today); the measure comes before any public member.
2. **No whole conversation at one member:** the conversation's steps are split between members of one block, and its
   members change across conversations (the directory's choice, Phase 4).
3. **Deleted at once (P1):** when a session ends (goodbye, its idle limit, the head lost, a member stopping), its rows
   and its whole state are overwritten with zeros, on the card and in memory, before the slot serves anyone else; not
   only marked free. Our llama.cpp fork gets the call to zero one sequence's cells (`llama_mt_zero_seq`), the member
   calls it at a session's end. The head does the same with its own copies at the conversation's end.
4. **Nothing written (P2):** a member writes nothing of a user's rows or state to its disk or its log: its log names steps,
   sizes, times and hashes only. A test scans every file a member wrote for the rows' bytes.
5. **Banned on proof (P3):** bait in the hidden exams (integrity-spec section 8): data that, if it ever shows up outside,
   names the member that saw it; a proven leak bans the device and marks its owner key.
6. **Enclaves when people have them:** a member on hardware with a confidential-computing enclave (attested) may be
   preferred for privacy; today's consumer cards have none.

## 3. Invariants
- **P1** no state of an ended session survives in a member's memory or card beyond the end of its last call;
- **P2** no byte of a user's rows reaches a member's disk;
- **P3** the head keeps the layers that the exposure measure names, for each model.

## 4. Tests (to build with the measures)
- **Z1** a session ends: its cells read back as zeros (a test call reads them), the next session in the slot starts
  clean, and the other sessions' cells are untouched (their answers bit-identical, I2).
- **Z2** a member's files after a conversation: none holds any 64-byte run of the rows it was sent.
- **Z3** the exposure measure: for each layer of the 35B, the share of words an inversion recovers (with a published
  inversion method), as the rule's ground.
  **The method (plan 06's 06.12; specified and written 18 Nov, its runs gathered for the end: tests owed row 47).**
  - *The states:* for each boundary L in {1, 2, 4, 8, 12, 16, 24, 32, 36, 39}, the rows a member of a block starting
    at L would receive (the hidden state after layer L-1), at every position of a public text. Taken with the real
    head (`mt-block head <35B> L 1 <out> <port>`, MT_BLOCK_HEAD_NGL=0: only layers 0..L-1 read) and a row tap at the
    port (tools\integrity\row_tap.py: a stand-in MTB2 member that echoes the head's block, keeps the STEPs' rows and
    answers zeros; no model loaded; the head with MT_BLOCK_ID=0, a test switch: the tap has no key).
  - *The texts, never a user's:* training about 20,000 tokens of the project's own documents (the English specs and
    the Arabic of docs\tried-register.md), testing 5,000 more of the same kinds and 200 made-up turns of the decoy
    generator. The token ids from llama-tokenize on the head's exact prompt (its template), not the journal (the
    journal keeps steps, not the prompt's ids). A conversation the head drew as a hidden exam (its line "EXAM: ...")
    holds a made-up turn, not the chunk: void.
  - *The probes (floors):* (1) the input probe: a ridge from the row to the input token's embedding (token_embd),
    the nearest embedding by cosine, top-1 and top-5, English, Arabic and the decoys apart; (2) the logit lens
    (nostalgebraist 2020): the output norm and matrix on the row, the next input token's top-1 share; (3) the tuned
    lens (Belrose et al. 2023), approximated: a ridge from the row at L to the row at 39, then (2). Trained decoders
    (Vec2Text, Morris et al. 2023) recover more: the report says so.
  - *The rule it proposes (the founder confirms):* the head keeps the first k layers, k the smallest L whose input
    top-1 is under 5% in both languages, and the last j, j the smallest count whose boundary's lens top-1 is under 5%;
    then P3 and 2.1 name them for the 35B; every other model measured the same way before its first public member.
  - *Failure cases:* the memory guard refuses a boundary (free RAM): that L not measured; the page-file watchdog
    kills a head: that L not measured further; rows not finite or not covering the prompt: the chunk void; the ridge
    singular: a larger ridge, said; EX2 (the input top-1 at L = 1 above 90%) fails: the setup is wrong, nothing is
    concluded.
  - *Invariant* **EXP-I1:** the measure reads no user's words and changes no program the network runs.

## 5. Deleted at once (P1), as built (round 278)
### 5.1 Where a member holds a user's rows (mt-block on our llama.cpp fork)
Each step of a session passes through these copies; the member is not done with a step's rows until all are zeroed:
1. **mt-block:** the message as received (`in`, kept for the session), the step's batch (mt-block's copy into llama's
   batch), the answer (`out`, kept for the session);
2. **inside llama, for one decode:** the batch converted to the new form (llama_batch_compat's copy), the batch
   allocator's copy, the ubatch's copy (its data, also kept by the last graph for reuse), the graph's input tensor and
   every intermediate (the compute buffers, on the card or in RAM), the output buffer (read by mt-block after it);
3. **the session's state:** its cells in the attention cache (keys and values, every position of the conversation)
   and its cells in the recurrent cache (the state, and its rollback snapshots: a cell's rows in each group), on the
   card or in RAM; the pipeline's copies (M250) are other sequences of the same session, their cells too.

### 5.2 The rule
- **A transient copy is zeroed when it is released, in every decode:** llama's converted batch when it is freed, a
  ubatch's data when its last holder lets it go, the batch allocator's copies at the end of each decode; mt-block's
  batch copy after its decode. Zeroing writes through a call the compiler cannot drop (a store before a free is
  otherwise removed). A step's copies are zeroed at their used size when their decode ends (so an allocation's unused
  part never holds rows: a smaller copy later leaves zeros there, a larger one is a new allocation), cheap at every
  step (a 1-row step: 8 KB); mt-block's per-session vectors (`in`, `out`, resized at every step) over their whole
  allocation at the session's end.
- **At a session's end** (goodbye, the idle limit, an error, the head lost, the member stopping), in the model's turn
  (I20), before its slot is free:
  1. the session's sequence and its pipeline copies leave every cell; each cell left empty by that has its keys, values
     and recurrent rows (every snapshot group) overwritten with zeros (`llama_mt_zero_seq`); a cell another sequence
     still holds keeps its contents (it is zeroed when the last one leaves);
  2. the context's scratch (`llama_mt_zero_scratch`): the output buffer and the ubatch every kept graph holds for reuse
     (they may hold this session's last step), and every compute buffer of every scheduler the context owns (the
     graph's input and every intermediate of the last decodes), written with zeros in place after its backends finish
     (`ggml_backend_sched_mt_clear`, DeepNile's ggml-base); a compute buffer that is freed (a growing realloc, a size
     query, a scheduler freed or evicted) is written with zeros first (round 278b). The clear walks the allocator's own
     live buffers, never a graph's tensors (a graph kept from before a buffer was made again points at freed memory),
     and keeps the allocations, so a kept graph stays valid. It needs DeepNile's ggml-base.dll (the release's has
     neither call): its exports are the release's 699 names and the two new ones, checked against every importer by
     reading the DLLs (tools\mt-block\patches\r278b-abi-check.py);
  3. mt-block's `in` and `out`.
- **The member checks itself (`llama_mt_zero_audit`)** when its last open session ends (no step waits then; a test
  switch runs it at every end): the nonzero bytes in empty cells (attention and recurrent) and in the output buffer:
  0 both. Its log says the counts only, never data. A count that is not 0 is a fault: logged, the whole caches and the
  scratch cleared (llama_memory_clear with its data: no session is open), and the audit run again.

### 5.2b The head's copies (plan 06's round 06.11; specified 17 Nov; built 17 Nov, its tests owed)
- At a conversation's end, and at the head's exit, every context the head made (its own layers'; any drafter's) runs
  `llama_mt_zero_seq(ctx, -1)` and `llama_mt_zero_scratch(ctx)` (`head_zero`, mt-block.cpp, after 06.5's draw and
  before the process ends; with MT_BLOCK_ZERO_AUDIT set it prints "ZERO head (its end): audit N nonzero bytes"). The
  scratch call now also zeroes, over their whole capacity (resize to capacity, the fork's volatile wipe, resize back,
  as mt-block's `wipe_vec`), the head's host vectors in llama-context.h: `mt_halves_hbuf`, `mt_halves_hbuf2`,
  `mt_halves_mid_raw`, `mt_spec_hbuf`, `mt_spec_toks`, `mt_nextn_wire`, and copy_experts' `ids_data`.
- Why on the user's own device: the device is its owner's, but the card's memory a process frees is not promised
  zeroed to the next process (CUDA gives no such promise), and a device that asks and serves (open item A.17) holds a
  head beside a member: the head's copies must not outlive its conversation either.
- Failure cases: a context the head did not make (none); the head killed: nothing zeroed (the system's release: named,
  as for members, 5.4).
- **As built (17 Nov: mt-block v2.34 (plan 06.11), llama.cpp-mt-r278b\mt-block-r06-11.exe and that folder's new
  llama.dll; tools\mt-block\patches\r06-11-head-zero.py on the fork, r06-11-mt-block.py; its tests owed, 5.6):**
  - `head_zero` calls `llama_mt_zero_seq` on every sequence of every context (0 to its n_seq_max - 1), not once with -1:
    in the fork `zero_seq(-1)` zeroes only cells already empty, so the cells the conversation still held would stay. All
    contexts are zeroed first, then (MT_BLOCK_ZERO_AUDIT set, a test switch) each is audited, so a cache whose cells
    another context owns (the MTP layer's) is read after its owner was zeroed. The contexts: the front layers', the
    heads', the MTP layer's, the lab's local fallback, the writer's (decision 105 removed the writer from the network;
    its code stays in the lab, so its context is in the list). The head's own log: "ZERO head (its end): N contexts, C
    cells zeroed", or with the switch "ZERO head (its end): audit N nonzero bytes (...)"; a memory the zeroing or the
    audit does not know: "ZERO head FAULT (its end): ...".
  - Where: after the members' goodbyes (the I/O thread joined) and before the WORDS line of the head's log: the
    conversation's end. Plan 06.5's draw (when built) comes after it, so a decoy child loads its model only after this
    process zeroed and freed its own.
  - The scratch call also drops a pending next-step front half (its rows are `mt_spec_hbuf`'s; the conversation it was
    for has ended) before zeroing the seven vectors. Every one of them is written before it is read at each use, so the
    zeroing changes no number; MT_BLOCK_NUMERICS stays 1 (the compute path is unchanged; the whole suite's texts confirm
    it, owed).
  - An eighth copy found while building: the MTP layer's batch (`llama_batch_ext`: its `embd` and `state` hold the
    head's hidden rows). `llama_batch_ext_free` now zeroes both over their capacity, and the head frees its batch at its
    end. Its `tokens` are not zeroed: they are the words the head itself chose, and the element holds a set (a raw
    write would break it): named.
  - Named limits: mt-block's own head-side rows (the log of every message it sent, the answers it kept, its step
    vectors) are freed with the lab head's process (one answer a process; a process's freed RAM reaches another only
    zeroed by the system); the program's head (in-process, many conversations: not in these plans) must zero them at each
    conversation's end. A head ending on an error before its answer zeroes nothing, as a head killed.

### 5.3 Failure cases
- The memory is of a kind the zeroing does not know (not the attention cache, the recurrent one, the hybrid of both or
  the sliding-window pair): `llama_mt_zero_seq` answers -1; the member refuses to start (it cannot keep P1), said in
  its log.
- A cache that shares another's cells (the MTP head's): its data is zeroed by the call on the cache that owns the
  cells, with the same cells (named; not a member's case today: members hold no MTP head, and decision 101 keeps
  the MTP layer on the asking device: it stays named until a member holds an MTP head).
- The member is killed or crashes: what it held is released by the system and the driver, not zeroed by us (named
  limit below).
- A session ends while another's step is in the model: the zeroing waits for its turn (I20); the other session's
  cells and its answers are untouched (Z-I3).
- The compute buffers (round 278b; docs\zero-compute-design.md section 4):

| Case | What is seen | What the program does |
|---|---|---|
| F1 our llama.dll beside the release's ggml-base.dll | Windows: "entry point not found" at load | nothing loads (intended, Z-I4); the deploy scripts copy ours (setup\3-build-mt.ps1 copies build-mt's ggml-base.dll, the hard link moved aside first) |
| F2 a clear while a graph runs | none (prevented) | `ggml_backend_sched_mt_clear` synchronizes the scheduler's backends first |
| F3 a buffer type without `clear` (none at b12124) | a crash at the clear | loud by design; a new backend is checked with K2 before use |
| F4 a buffer the audit cannot read back (meta, tensor split) | the audit answers -1 | the member counts it a fault (fail closed); the clear still works on its sub-buffers |
| F5 RPC backend (MT_BLOCK_RPC) | the clear is RPC_CMD_BUFFER_CLEAR, queued before the next command | a dead link aborts it as it aborts the free; the server's own scratch is not ours (named) |
| F6 another session's step waits | that step is late by the clear's time (~2 ms on the card) | runs in the model's turn (I20); its text unchanged (Z-I3) |
| F7 several contexts (the head's target and drafter) | each its own schedulers | each calls llama_mt_zero_scratch (members have one context) |
| F8 a reserve mid-session frees a buffer | none | the vbuffer hook zeroes it before the free |

  Named shortcut: none. Named limit: the backends' private scratch (the CUDA pool, cuBLAS, the CPU work buffer, the
  MoE worker): plan 06's round 06.10 (278c), 5.4b.

### 5.4 What is not ours to zero (named limits)
The system's network buffers (the rows cross them in and out); the card driver's staging buffers for copies to the
card; mt-node's buffers on the link (the rows cross it decrypted on the member's own device): zeroed when freed from
plan 02's 02.10 version on (link-security-spec 9d), the system's socket buffers staying a limit; a member's owner
reading his own device (section 0's limit).
- **Pages (plan 06's round 06.11; specified 17 Nov; built 17 Nov, its tests owed):** mt-block locks a session's two vectors (`in` and
  `out`, up to 512 rows each) in RAM: on Windows `VirtualLock` over the vector's whole capacity after raising the
  working set's minimum by that size (`SetProcessWorkingSetSize`, its return value read: a minimum above what Windows
  grants fails quietly otherwise), `VirtualUnlock` before the vector is freed; `mlock`/`munlock` on macOS and Linux. A
  lock that fails is said once in the log ("not locked: <why>") and the member serves: a limit, not a stop (decision
  96's spirit). The caches (gigabytes on a CPU member) are not locked: the memory guard's margin keeps them in RAM. The
  system's pagefile encryption is the owner's setting, never changed by us (CLAUDE.md); the program may advise it
  (hook ADVISE-PAGEFILE, for the app).
  - *As built (17 Nov, mt-block v2.34):* at a session's start its two vectors are reserved whole (512 rows of the
    width: 4 MB each on the 35B), so no step's resize moves them (a resize within the capacity never does), then each is
    locked; the minimum is raised by the region and 128 KB (its partial first and last pages, with room), the maximum
    kept at least as high; at the session's end they are zeroed (`wipe_vec`), unlocked, and the minimum lowered back.
    The log: "LOCK session N: its two vectors (2 x 4.0 MB) locked in RAM (Z-I7)" at each session; a refusal: "LOCK
    session N: not locked: <why> (K sessions so far; it serves ...)" the first time and every 100th (Z-I7 is kept by the
    first line: a member whose locks are refused says so; later refusals are counted, not repeated). An MTB1 session
    (MT_BLOCK_V1=1, a test switch) does the same. Not locked, named: a step's transient copies (the chunk path's part,
    llama's batch copies: zeroed at each step, Z-I2) and the own test's vectors (public, 10.2). The selftest locks and
    unlocks 4 MB and says so ("lock 4 MB in RAM: ok", or "not here: <why>": a limit, it does not fail the build).
  - *The lock that trimmed (round 883, 3 Dec; decision 272):* from mt-block v2.34 (17 Nov, plan 06.11) to v2.216 the raise
    read `SetProcessWorkingSetSize(min + add, max(max, min + add) + add)`, with `min` and `max` the process's own limits
    (about 200 KB and 1.4 MB by default), not its working set; the unlock lowered both by `add`, and a refused VirtualLock put
    back the old pair. Windows trims a process whose working set is above a new maximum at once: every lock and unlock
    emptied the process to a few MB (a probe on 3 Dec: 79 MB to 3 MB in 4.8 ms) and put its unlocked private pages on the
    modified list, which Windows writes to the page file. A CPU member's or a head's caches were among them, so the lock
    meant to keep rows off the disk wrote others there, against P2 and the drive rule (16 Nov). Found by round 880's parts
    (the head's HPARK out "its lock" 448 ms, its read-back check 442-475 ms) and round 880's card run, which memguard stopped
    at the page file's 28,578 writes a second at his pause. Its reach: on a member, a session's two vectors at each session
    (Z-I7, MTB1 and MTB2), a chained session's two logs (the ring) and a parked conversation (decision 143); on a head,
    HPARK's saved copy and the read-back check's copy (once a context, unlocked between); the selftest's 4 MB. macOS and
    Linux never had it: `mlock` and `munlock` change no working-set limit and trim nothing.
  - *As fixed (round 883, mt-block v2.218):* the lock and the unlock read the working set first (`GetProcessMemoryInfo`)
    and never set the maximum under it. The lock raises the minimum by the region only (VirtualLock's quota) and the maximum
    to at least the working set + the region + 256 MB of room (other threads may grow between the read and the call). The
    unlock lowers the minimum by the region, and the maximum by the region only where it stays at least the working set +
    256 MB. A refused VirtualLock puts the minimum back the same way. Both limits are soft (`SetProcessWorkingSetSizeEx`
    with QUOTA_LIMITS_HARDWS_MIN_DISABLE | QUOTA_LIMITS_HARDWS_MAX_DISABLE). A hard maximum would make the process page
    against itself when it grows past it, and a hard minimum would hold physical memory from the whole system. Windows'
    default is soft; the flags are written down so no earlier call's carry over. A working set that cannot be read: the
    lock is refused (said as any refusal; the member serves, Z-I7's line), the unlock leaves the limits as they are (a
    minimum a little high, nothing trimmed). Z-I8. Its test: the selftest's round 883 line (the limits' pure cases; 256 MB
    touched beside a 64 MB region, the working set after the lock and after the unlock not under the one before, less 4 MB).

### 5.4b The rounds that close the rest (16 Nov 19:20; docs\zero-compute-design.md)
- (17 Nov: round 278b, the compute buffers, moved into 5.2 as built: tools\mt-block\patches\r278b-zero-compute.py,
  llama.cpp-mt-r278b. What stays of it for a member's device: our ggml-base.dll is built with MSVC where the release's
  is clang-built, so the whole suite's texts must come out the same with it before any member gets it (the founder's
  rule on quality); it imports VCOMP140.DLL where the release's imports libomp.dll (an update package carries the VC++
  runtime, or ggml-base is built the release's way); the lab's own deploy (setup\3-build-mt.ps1) copies ours before
  278b's sources reach src\mt-current.)
- **278c, inside the release's backends (not ours yet):** the CUDA memory pool (activations' copies, flash attention's
  partials), cuBLAS's workspace, and the CPU backend's work buffer (a member computes its experts on the CPU: expert
  inputs pass through it) are freed or reused, never zeroed; and the MoE worker's own CPU backend (llama-moe-cache.cpp).
  Closing them needs our own ggml-cuda and ggml-cpu builds with a wipe call; ggml-cpu built with MSVC instead of clang
  may change numbers (a quality decision, the founder's).
  *Designed 18 Nov (plan 06.10): docs\zero-backends-design.md*, with the draft patch tools\mt-block\patches\r278c-zero-backends.py
  and the unit test r278c-test-wipe.cpp, checked on scratch copies and not built.
  - The design: each of our libraries answers "ggml_backend_mt_wipe" and "ggml_backend_mt_nonzero" by proc address, and
    zeroes its scratch before every free. The VMM pool is wiped up to its high-water mark, and once after a growth over
    its whole mapped part. cuBLAS's workspace is already ggml's own (4 MiB on this card): no size change.
  - A release library is a named limit, logged once; a failed wipe is a fault (OWN-I3).
  - The build, the release's way, needs two downloads (the founder's): LLVM 20.1.8 (clang 20, 368 MiB) and CCCL v3.4.3.
  - Invariant Z-I5 (5.5); tests K8-K10, Z1w, Z1wc, Z1wl, T4c, SPD, T3c.
- **Head-side copies 278 does not zero** (the user's own device): specified by plan 06's round 06.11 (17 Nov, not
  yet built), below in 5.2b.

### 5.5 Invariants
- **Z-I1** after a session's end returns, no cell that held only its positions has a nonzero byte in its keys, values
  or recurrent rows;
- **Z-I2** no transient copy of a step outlives its decode call (or, for mt-block's own, its step) unzeroed, but the
  output buffer (until the session's end) and the compute buffers (until the next decode or the session's end,
  whichever is first; never freed unzeroed: round 278b);
- **Z-I3** the zeroing never changes another session's cells: its answers bit-identical (I2).
- **Z-I4 (278b)** the program that zeroes is the program that loaded: a llama.dll that needs the zeroing calls never
  loads beside a ggml-base.dll without them (Windows refuses the import).
- **Z-I6 (06.11)** at a conversation's end, and at the head's exit, the head's contexts pass the same audit a member's
  do: 0 nonzero bytes in empty cells and the output.
- **Z-I7 (06.11)** a member's per-session vectors are locked in RAM, or its log says they are not.
- **Z-I8 (round 883; decision 272)** a lock never trims: no lock or unlock (mt-block's `lock_region`, `unlock_region`) takes a
  page out of the process's working set; every page it held before the call is held after it (the maximum never set under
  the working set read just before, with 256 MB of room; both limits soft). On macOS and Linux mlock and munlock trim nothing.
- **Z-I5 (278c; designed 18 Nov and built the same evening: docs\zero-backends-design.md 5, 10 and 10b; its tests:
  tests-owed rows 54 and 77)** after a session's end, no backend buffer
  this program owns holds its rows (the CUDA pools' whole mapped part, the cuBLAS workspaces, the CPU work buffers, the
  MoE worker's copies and work buffer); a backend whose library it does not own, or a llama.dll without round 278c's
  two calls (zero-backends-design 10b's D18), is named in the log as a limit; our
  libraries never free such a buffer unzeroed.
  Decision 131 (18 Nov): a member never serves on a backend that cannot wipe (exit 7 before it listens; Z-I6 in
  zero-backends-design 10c); only the head names such a backend as a limit.

### 5.6 Tests (round 278)
- **Z1** the mini 35B, one member (on the card), two sessions A and B; A 64 words, B 64 words alongside; A ends: the
  audit counts 0 nonzero bytes in empty cells; B goes on 64 words more: its text the reference's word for word (Z-I3);
  B ends: the whole audit 0 (cells and output).
- **Z1c** the same with the member on the CPU (the caches in RAM).
- **Z1p** the same with the pipeline's copies (MT_BLOCK_INFLIGHT=2): every copy's cells zero after the end.
- **Z2** a session whose rows are a known pattern: after its end no file the member wrote holds a 64-byte run of them.
- **Round 278b's (the compute buffers; built 17 Nov, tests owed):**
  - **K1-K7** the unit test (tools\mt-block\patches\r278b-test-zero-compute.cpp; the CPU, no model; exit code 0): K1
    after a compute the buffers hold rows (the control); K2 after `ggml_backend_sched_mt_clear` no nonzero byte, the
    bytes written equal to the buffers' size; K3 the allocated graph still valid: computed again with no new
    allocation, the same result bit for bit; K4 a growing realloc frees the old buffer zeroed (a spy buffer type reads
    it at its free; it held rows just before); K5 a scheduler freed: its buffers zeroed at their free; K6 a compute
    buffer in several chunks: every chunk zeroed and counted; K7 two backends of one buffer type share one buffer:
    counted and zeroed once. The controls: K1, K4's and K5's "held rows just before" (the buffers held rows, so a 0
    means zeroed, not empty); and the same exe beside the release's ggml-base.dll does not load at all (Z-I4: it
    imports the two new names), so K4 and K5 cannot be run against the release's library (plan 06's T1 said they
    would fail there).
  - **Z1k** Z1 on the card with MT_BLOCK_ZERO_AUDIT=2 (the heads on the CPU; the card member's own 128-word reference
    first; from round 348, decision 194 (6), Z1's and Z1k's heads also see no card, CUDA_VISIBLE_DEVICES=-1: at NGL 0 each
    head still reserved about 2 GB of the card for llama.cpp's op offload, and two of them beside the card member filled
    the 8 GB card, so the member gave way and both cases were VOID in round 344; block-layer-spec 8c. The new frame's
    reference differs from the old frame's (round 344's, REF128's text) from word 6, " smart gate" against " gatekeeper": the
    heads' 37-row prompt step on the CPU alone; round 348's diagnostic Z1q: that one word changed, 0.0075 apart in the old
    frame and 0.0799 in the new, inside decision 103's line both ways; reported to the founder): at both ends
    `ZERO before ...: compute X nonzero of Y bytes` with X > 0 and Y > 0 (the control: the
    compute buffers held the last step), `ZERO after ...` with 0 nonzero of Y > 0 bytes; both end audits 0; no FAULT;
    A's end while B is open; A the reference's start, B the reference (its own).
  - **Z1kc** the same with the member on the CPU, against the suite's REF64/REF128; **Z1kp** the same with the
    pipeline's copies (MT_BLOCK_INFLIGHT=2).
  - Two sessions interleave (timing-dependent): ten passes each before they count. Then the whole suite with the new
    folder's mt-block: every reference text byte-identical to round 300c's (the quality rule; ggml-cpu and ggml-cuda
    import numeric helpers from ggml-base).
- **Round 06.11's (specified 17 Nov):** **Z1h** a head on the CPU (MT_BLOCK_HEAD_NGL=0) with MT_BLOCK_ZERO_AUDIT=1, 64
  words: "ZERO head (its end): audit 0 nonzero bytes", its text the reference's (Z-I6); **Z1hc** the same with the head
  on the card (MT_BLOCK_HEAD_NGL=99) and the member on the CPU: audit 0; **LK1** a member, two sessions of 512-row
  prompts: "locked" in its log for both, no "not locked" line (Z-I7); **Z2b** Z2 again with this round's member: no
  file holds the rows. (The plan's Z1hw, the writer's context, is withdrawn: decision 105 removed the writer; a head
  with any other context of its own, a drafter, runs Z1h with it.)
  - *As written (tools\mt-block\patches\r06-11-suite.py, 17 Nov; not run):* Z1h's text is compared with its own
    reference, a head of the same setting (the CPU head) without the audit switch, since REF64 is a card head's (whether
    a CPU head gives REF64 too is logged, not a rule); Z1hc against REF64 (the reference's own setting); LK1 with the
    suite's long prompt (more than 512 positions) twice, 16 words each; Z2b is Z2 on this round's member and also needs
    its session's "LOCK ... locked" line. The pagefile itself is not scanned (a locked page never reaches it: Z2b scans
    the files the member wrote).

## 6. What the link shows (plan 06's round 06.11; specified 17 Nov; inventory INV-36)
- **A member sees** the head's link key and its address (link-security-spec S5) and, from plan 06's round 06.4, the
  head's device key in memory for the session (block-layer-spec I23: never on its disk, KEY-I3). A head's address is a
  user's: no member log keeps it beyond its session (in the lab the member's log shows the 127.0.0.1 forward; in the
  network the link's status names partners: plan 02's business, link-path-spec).
- **A relay sees** both partners' public addresses and the volume and timing of their traffic, never the content: the
  pair's own sealed packets pass through it (link-path-spec 8c, 8d). With IPv6 (the v9.4 draft, link-path-spec 18) a
  relay hides neither family's address from the partner or from the relay.
- **Not hidden, named:** who talks to whom, when and how much, from a relay's or a router's view (traffic analysis);
  hiding it would need mixing or onion routing, against "nothing stays in the path between two devices" (the founder's
  speed rule): not planned.
