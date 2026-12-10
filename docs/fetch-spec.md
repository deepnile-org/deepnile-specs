# DeepNile: releases and downloads that resume (the work order's item 14: open items E.1 and E.2)

## ملخص بالعربي
- **المشكلة الأولى (E.1):** كل مرة بنبني البرنامج من جديد، بصمة ملف الـDLL بتتغير، والباكدج بيشيك على بصمة واحدة ثابتة،
  فكل بناء محتاج باكدج جديد. **الحل:** كل إصدار ليه رقم وقايمة (manifest) فيها بصمة كل ملف. الباكدج بيشيك على قايمة
  الإصدار بتاعه هو.
- **المشكلة التانية (E.2):** صاحبك مسح الفولدر ونزّل 13.4 جيجا من الأول. **الحل:** التحميل بيتقسم حتت (16 ميجا)، وكل
  حتة بتتشيك ببصمتها قبل ما تتحسب. لو التحميل وقف في أي لحظة، بيكمل من آخر حتة سليمة. والملفات بتتحفظ في مكان ثابت
  برة فولدر البرنامج، فلو الفولدر اتمسح مش بنخسرها.
- **الهارد:** قبل أي تحميل، بنشيك إن المساحة الفاضية تكفي ويفضل منها هامش 2 جيجا. لو مش كفاية، بنرفض ونقول الأرقام،
  ومش بنبدأ.
- **ناقص ومتسمّي:** القايمة لازم تتوقّع بمفتاح الإصدار. المفاتيح عند المؤسس، والتوقيع لسه ما اتبناش (الجزء 8).

## 1. Why
- **E.1:** a rebuild changes a DLL's hash, and the package checks one fixed hash, so every rebuild needs a new package.
- **E.2:** a member who deleted the folder downloaded 13.4 GB again (the friend, 12 Nov). A download must resume and keep
  what it already has, in a place the member does not clean by mistake.
- **Decision 85 (14 Nov):** a member's share comes from the model's own published file, by HTTP range requests (only its
  block's tensors), pinned by revision and hash. The design here covers a share made of byte ranges (section 6).

## 2. Terms
- **Release:** a version (MAJOR.MINOR.PATCH) and its manifest. A new build is a new version.
- **Manifest:** JSON: `{"deepnile_manifest": 1, "version", "files": [entry...]}`. An entry: `path` (where it goes in the
  program's folder), `size`, `sha256` (the whole file), `chunk` (bytes a chunk, 16 MiB unless said), `chunks` (the sha256 of
  each chunk, in order), `sources` (a list of `{"url", "ranges"}`; `ranges` absent = the whole file, else a list of
  `[offset, length]` of the source whose concatenation is the file).
- **The store:** a folder per user outside the program's: Windows `%LOCALAPPDATA%\DeepNile\store`, macOS
  `~/Library/Application Support/DeepNile/store`, Linux `~/.local/share/deepnile/store`. A file is kept by its hash:
  `store/<first two hex>/<sha256>`; while it downloads: `<sha256>.part` and `<sha256>.state` (JSON: the chunks verified,
  the source's validator and size).
- **Install:** a file in the store is copied (or hard-linked) into the program's folder; deleting the program's folder
  loses nothing.

## 3. Releases (E.1)
- Every build gets a new version and a manifest of every file it ships, each with its hash.
- The program checks its files against its own version's manifest, at install and at start: a file that differs is
  named ("bin/ggml-cuda.dll: its hash is not release 0.3.1's") and taken again from the store or its source; never run.
- A rebuild needs no new package: only a new manifest, and only the changed files are downloaded (the others are in
  the store already, by hash).

## 4. A download (E.2)
- **Before any byte:** the free space of the store's disk must hold the bytes still missing plus a 2 GB margin (the
  drive is protected: a download never fills it). Else: refused with the figures ("needs 9.8 GB, 6.1 GB free").
- **Chunks:** each chunk is asked for with a Range request, hashed as it comes, and written to the .part file at its
  place; only a chunk whose hash matches the manifest is marked verified (the state file written after each one).
- **Resume:** a later run takes only the chunks not verified. A stop at any byte (a kill, a power cut, a lost line) loses
  at most the chunk in flight.
- **A server without ranges** (it answers 200 with the whole body): the body is read from the start; verified chunks are
  skipped over as they pass, the others hashed and written.
- **Retries:** a chunk that fails (a dropped connection, a short body, a wrong hash) is asked again after 1, 2, 4, 8, 16 s;
  after 5 failures in a row the source is given up for now (the next source, if any; else the download stops and says why,
  keeping every verified chunk).
- **The source changed** (its validator or size differs from the state's, or its bytes fail the hashes): the verified
  chunks stay (they are the release's bytes, by hash); the rest is asked again; a source whose bytes never match is given
  up ("the source's bytes are not this release's").
- **The end:** the whole file's hash is checked; then the .part is renamed to its final name (atomic) and the state file
  removed. A whole-file mismatch with every chunk verified (the disk changed it) re-checks the chunks on disk and takes
  the bad ones again.
- **Only the manifest's sources** are ever asked (no address from a reply, no redirect to another host).

## 5. Failure cases (each with its action)
| Case | Action |
|---|---|
| killed or cut mid-chunk | that chunk again on the next run; the rest kept |
| the program's folder deleted | the store keeps every file: install copies them again, nothing downloaded |
| the store deleted | downloaded again (the store is the member's own place; the program never cleans it) |
| no Range support | from the start, verified chunks skipped |
| a chunk with wrong bytes | that chunk again (5 tries, then the next source) |
| the source's file replaced | verified chunks kept; a source that never matches is given up |
| too little disk | refused before any byte, with the figures |
| a redirect to another host | refused ("a source may not send us elsewhere") |
| the manifest's own hash or signature wrong | nothing downloaded (section 8) |

## 6. A share of byte ranges (decision 85)
- An entry's source may list `ranges` of the published file: the file in the store is their concatenation, chunked and
  hashed as any file (the chunk hashes are DeepNile's, computed once from the published file at that revision, since the
  publisher gives only the whole file's hash).
- A range is asked in pieces of at most one chunk, so resume and verification are the same as for a whole file.

## 6b. A part file from the published GGUF (E.3b, E.5; plan 05's round 05.6; specified 17 Nov, built 17 Nov in the reference: tools\fetch\dn_share.py; the program's own: program-spec 45 and 47)
- **The part:** a list of layer ranges (`0:25` a member's block; for the asking device decision 101's tail too: the
  front layers, the model's last layer, the MTP layer, `output_norm.weight`, `output.weight`) plus always
  `token_embd.weight` and `output_norm.weight` (round 142c's reason). Its file is the same bytes
  tools\mt-block\gguf_part.py makes: every key of the source, the kept tensors' infos with new offsets, in the
  source's order of infos with the always-tensors first as gguf_part.py writes them, each tensor's data at the source's
  alignment.
- **Made where:** the release maker (the founder's side, with the published file at a pinned revision) runs
  `dn_share.py plan <local copy> <url> <layers>`: it reads the header (its own GGUF v3 reader: magic, version, tensor
  and key counts, the keys walked by their real lengths, the tensor infos, `general.alignment` or 32; never a fixed
  size, never trusted past the bytes given), hashes the local copy's bytes, and writes a manifest entry (section 2)
  whose `sources[0].ranges` are the kept tensors' data ranges (adjacent ones merged), its `chunks` the chunk hashes of
  their concatenation, and `"part": {"layers": "lo:hi[,lo:hi]", "keys_sha256": <hex of the source's key section>,
  "tensors": [[name, type, dims, size], ...]}`; the manifest is signed as any release's (05.9).
- **On the device:** dn_fetch.py fetches the ranges into the store (resume, verification, the 2 GB margin: section 4);
  `dn_share.py assemble <manifest> <store file> <out.gguf>` reads the source's key section by one more range request
  (its hash must equal keys_sha256), then writes the part GGUF; the member loads it with LLAMA_MT_PART_LAYERS=lo:hi;
  its block identity (I17: SHA-256 over the block's tensors) is the release's, so a changed source shows at once (the
  member computes it at its start; dn_share.py does not: named). Built 17 Nov (code first, not yet run):
  tools\fetch\dn_share.py (plan, assemble, show: its own GGUF v3 reader, GGML's block sizes copied from gguf-py's
  GGML_QUANT_SIZES; the key section copied verbatim and the tensor infos written as gguf_part.py's GGUFWriter writes
  them, so the two files are meant to be byte for byte the same: FT15 checks it).
- **The asking device's part (plan 04.7, chain-spec 20.3; 18 Nov):** gguf_part.py's `<whole> 0 <s1> <out> --also <a>:<L + 1>
  --head` keeps the always-tensors and `output.weight` first (in the source's order of infos), then layers [0, s1), [a, L]
  and the MTP layer L + 1 in the source's order: the same tensors in the same order as `dn_share.py plan ... 0:<s1>,<a>:<L + 2>
  ... --extra output.weight` (its `kept`), so FT15's byte-for-byte check covers the head's part too (not run). The head loads it
  with MT_BLOCK_LAYOUT (it sets LLAMA_MT_PART_LAYERS=0:<s1> itself); its block identities come from the layout, not the file.
- **Failure cases:** the source's header changed (keys_sha256 or a tensor's size differs): refused, "the source's file
  is not this release's"; a server without ranges (section 4: read from the start, only the part's bytes kept):
  refused after 1 GB read without a kept range (a 20 GB file would be read whole; a Range answer of 200 with the whole
  body is the same case); the disk too small: refused before any byte; the assembled file's block identity differs
  from the release's: removed from the install folder (the store's chunks are verified bytes and stay), said.
- **Invariants:** **SH-I1** a part file's tensors are byte for byte the source's (each chunk verified, F1); **SH-I2** the
  asking device and every member read only their parts' bytes from the source (no whole-file read unless the source has
  no ranges, and then not past 1 GB without a kept range).

## 6d. The parts by unit (plan 09.1; docs\units-spec.md 8c; specified 19 Nov 2026 before its code)
- A release with a template (unit_layers, units-spec 8b) is cut by `dn_share.py plan-units <local> <url> <units.json | U:s0[:L]>
  <out>`: one manifest of K + 1 byte-range entries of the published file: **the common part** (`"part": {"common": 1}`:
  token_embd.weight and output_norm.weight, fetched once for any run) and **one entry a unit** (`"part": {"unit": k, "lo",
  "hi"}`: its blk tensors only); every entry's part carries the key section's hash and place, the alignment, the source's size,
  its tensors, `"order"` (their indices in the source's table) and `"template"` (U, s0, L, K, the whole file's SHA-256).
- The device: `dn_share.py select <manifest> <A>:<B> <run manifest>` (the common entry and units A..B-1: what dn_fetch.py then
  fetches, section 4), then `dn_share.py assemble <run manifest> <store> <out.gguf> --run <A>:<B>`: the key section by one range
  request (keys_sha256 as 6b), the common tensors first, the units' in the source's order: the same bytes as gguf_part.py's
  `--run` file (UN-I5). A run is at most 8 units (R_MAX).
- `plan` and `assemble` without --run are 6b's, unchanged (UN-I6). SH-I1 and SH-I2 hold per entry: a device asks only its run's
  ranges, the common part's and the key section.
- Failure cases: a template of another file (its SHA-256 or arch), units that do not tile, a run of more than 8 units or with a
  unit missing from the manifest or the store, entries of different templates: refused, exit 2, one line why.
- Tests: tools\fetch\test_units_share.py US1-US3 (units-spec 8c), FT12-FT14 again (test_share.py: 6b unchanged).

## 6c. Members as a source (decision 85's fallback; 05.6; specified 17 Nov, built 17 Nov in the reference: dn_fetch.py's serve and holders; the program's downloader takes holders, its serve not yet: program-spec 45)
- A holder serves the files of its store by hash: `dn_fetch.py serve --store S --port P` (GET `/<sha256>` with Range;
  nothing outside the store; 127.0.0.1 only: a far device reaches it through the link's forward).
- A manifest source may be `{"url": "http://127.0.0.1:<port>/<sha256>", "peer": "<key hex>"}`, used only after the
  publisher's sources failed (section 4's five tries), only with the owner's yes for the size (decision 84 Q4:
  `--yes-mb N`, the largest download allowed without asking again; larger: refused before any byte, with the figure),
  and its bytes count against the line (plan 05's 05.3). F4 (no host outside the manifest) holds. (Named: the reference
  downloader also takes a publisher on 127.0.0.1, the tests' own server; the program's downloader allows 127.0.0.1 only
  for a peer source: fetch-spec 8.) A peer that serves wrong bytes: its chunks fail, the peer given up and never trusted again in that
  download; the publisher is not asked again in that run once a peer serves.
- **SH-I3** a peer source is asked only after the publisher failed and only with the owner's yes.
- Tests (tools\fetch\test_fetch.py, its local HTTP server, nothing from the internet): FT12 a GGUF made by the test
  (4 layers, 3 tensors a layer, random bytes, alignment 32): plan 1:3, fetch, assemble: every kept tensor's bytes equal
  the source's, and the server counted exactly the ranges' sum plus the key section (SH-I2); FT13 the source changed
  after plan: refused, nothing installed; FT14 the publisher down: the peer source used, the publisher not asked again;
  without `--yes-mb` large enough: refused before any byte (SH-I3); FT15 the suite's mini model served locally: plan
  25:40, fetch, assemble: a member on the assembled file shows the same block identity as on gguf_part.py's file of
  the same layers, and a head's text equals REF128 (SH-I1).

## 7. Invariants
- **F1** no byte is kept as verified unless its chunk's hash matched the manifest's;
- **F2** a verified chunk is never asked for again (unless the disk later changed it: the end's check);
- **F3** a download never leaves less than 2 GB free on the store's disk;
- **F4** no request goes to a host that is not one of the manifest's sources;
- **F5** a stop at any byte loses at most the chunk in flight;
- **F6** a file installed in the program's folder always has its version's hash (E.1).

## 8. What is left (named, not a shortcut presented as the design)
- **The manifest's signature (open item E.1b):** a release's manifest must be signed with the release key (Ed25519), and
  the program must refuse an unsigned or wrongly signed manifest. *Built, as update-trust-spec 3b says ("one format, not
  two: E.1b is TUF's targets signature"):* a manifest reaches the installed program only as a `model-manifest` target
  of the signed targets.json, verified by the engine's own TUF client before its bytes are kept (program-spec 46, MD-I1;
  a tampered manifest under its signed name is refused: test_models' MD8; the client's metadata checks: tuf-conformance);
  the program's files are `bin`, `cuda` and `program` targets of the same file (program-spec 97). The reference updater
  is dn_update.py (python-tuf's ngclient). **Left:** the release key itself, made at the key ceremony (decision 248 (b);
  the founder holds the private keys, the programs carry the public ones); until then nothing is published and every
  signed file in the lab is signed by a TEST key a test makes (engtest's repositories, named test keys). **Named, a lab
  tool:** dn_fetch.py's `fetch MANIFEST` takes a bare manifest it is given and checks every byte against it; it checks no
  signature and is never the program's way (the program has no path that loads a manifest from outside the signed
  targets).
- **Members as a source** (decision 85's fallback, when the publisher fails): built in the reference (dn_fetch.py's
  `serve`, and holders after the publisher within `--yes-mb`: 6c, FT14) and in the program's downloader as a client
  (program-spec 45: holders only after the publisher failed and within the owner's yes, SH-I3); the program's own
  `serve` (a holder serving its store) comes with sharing's parts (program-spec 45).
- **The reference implementation** is Python (tools\fetch\dn_fetch.py, the standard library only); the installed
  program's own is C++ (tools\engine\fetch.h and part.h: program-spec 45 and 47; tools\engine\test\test_fetch_cpp.py).

## 9. Tests (tools\fetch\test_fetch.py, a local HTTP server; no download from the internet)
FT1 a whole file, verified; FT2 killed at ~40%, resumed: only the missing chunks asked (the server counts the bytes);
FT3 the program's folder deleted: installed again from the store, nothing asked; FT4 a server without ranges; FT5 one chunk
served wrong once: only that chunk asked again; FT6 the source replaced by other bytes: given up, every verified chunk
kept, nothing wrong kept; FT7 too little disk (a test switch for the free space): refused before any byte, with the
figures; FT8 a share of two byte ranges, assembled and verified; FT9 the connection dropped in the middle of chunks again
and again: it finishes; FT10 (E.1) a file in the program's folder that is not its version's: refused and named, then
taken again from the store; FT11 a redirect to another host: refused.
