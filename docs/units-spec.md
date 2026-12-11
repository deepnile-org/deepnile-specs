# Units and runs: what a device holds and what a chain uses (decision 140; specified 19 Nov 2026, before its code)

Why: the founder's decision 139 (19 Nov): a device loads the parts missing from the network first, then the least held,
filling its share in that order ("لو مثلا هيحمل 10 طبقات بس يكونو اقل 10 طبقات انتشار علي الشبكه"). A share fills that finely
only when a model is cut into small parts. The first plan already said so (docs\network-core-plan.md, decision 3: "لكل موديل
قالب: وحدات ثابتة (مقترح: 4 طبقات). العضو يشيل عدد وحدات ورا بعض"). Today's code is the other way: a block is a fixed range (the
lab's 25-39), a member holds exactly one block, and a chain's cuts are the blocks' edges. This spec moves the network to
units and runs. Decision 140 (delegated: "الى تشوفه صح اعمله", 19 Nov 00:1x) adopts it; the plan is docs\plans\09-units.md.

## 1. Terms
- **The template of a model:** its layers cut into units of U layers (U = 4 by default, in the release's metadata: 05.9's
  targets, custom "unit_layers" on the model's first part; the last unit may be shorter). Unit k covers layers
  [s0 + k U, s0 + (k+1) U), where s0 is the first layer members serve (the head keeps [0, s0) and, with 04.7's tail, the
  last layers: they are no unit). K = the number of units.
- **A unit's part:** one model-part target of the release (05.6's part file, fetch-spec), one unit's tensors. Its
  identity: (model hash, k). The release signs every unit's part (05.9, E.1b).
- **A run:** consecutive units one device holds and serves in ONE mt-block process: [a, b) of units, its layers
  [s0 + a U, s0 + b U). A device may hold several runs of one model (two processes) when its share allows; never one
  unit twice.
- **A slice:** what one member computes for one session: units [u, v) inside its run, a <= u < v <= b. A chain is a
  sequence of slices that tiles the units [0, K) exactly, each slice by one member.

## 2. Holding: what a device loads (decision 139, the adviser)
- The adviser (mt-advice.h, directory-spec 12b) advises UNITS: NOT AVAILABLE first (no holder reached), then AT RISK,
  then the fewest holders reached; ties: a unit adjacent to a run the device already holds (it joins that run: no hop),
  then the lower k. Its fill (decision 139, v9.5n) takes units in that order while the share holds them. A device holds
  what its owner's program loads: the adviser advises, the program loads, the network never dictates (P1).
- The program loads advised units by 05.6's range requests (one part a unit), then (re)starts the device's mt-block
  member(s) with their runs; units that join a run already served extend it (the member restarts with the longer run
  between sessions: 05.2's notice hands its sessions over first).
- The counts (directory-spec 12.1): a run counts for every unit inside it. The states (12.2) are per unit; a model is
  NOT AVAILABLE when one unit has no holder.

## 3. The directory
*Exactly (09.2, 19 Nov, before its code): docs\directory-spec.md 14 (the template on the device, `D\units.txt`; a core a
unit whose 20-byte block is model | lo | hi - 1, so a one-unit block keeps today's swarm id; a run in every swarm of its
units; R_MAX refused; the head's cores and its one view entry a (key, run); the counts per unit; the adjacency tie).*
- **The card:** a member's card names its run as today's block does (model hash, first layer, last layer). Nothing new
  in the card's format: a run is a block whose edges lie on unit edges. A card whose range is not on unit edges (an older
  member, a whole-block release) is read as one run of one "unit" (today's behaviour: section 7).
- **The swarms:** one swarm a unit (the swarm id over (model hash, k)), so a holder of unit k is found by asking for k.
  A member joins the swarm of every unit in its run; a run is at most R_MAX = 8 units (32 layers at U = 4), so at most 8
  swarms a run (within N_DIR's 96 sessions: 8 runs of 8 at most; named: a device with more is capped by N_DIR, the
  adviser counts it). A card is spread in each of its units' swarms (03.7), a member's lease once a swarm.
- **A head's view (03.8):** for each unit, the best candidates by its measured trip (16 a unit, as today a block); a
  candidate seen in several units' views is one member (its key).

## 4. The chain: slices, the chooser
*Made exact (19 Nov): the chooser and the head's cuts in docs\chain-spec.md 26 (mt-block v2.125; the head choosing its slices at the
start, 26.7, owed), the member's slice in docs\block-layer-spec.md 8d (v2.124), the layout by units in chain-spec 20.6 (v2.123).*
- **The chooser (chain-spec 19.2) over units:** its blocks become units; a node is (member, its run [a, b)); a member is a
  candidate of every unit in its run. The DP's state is (the next unit u, the previous slice's member); from it a member
  whose run contains u computes [u, v) for any v in (u, b], at compute(m) x (v - u) / (b - a) of its measured whole-run
  step (named: a run's step taken as even across its units until measured per unit), and the hop to the next slice is the
  existing hop rule. One key in two slices: never (dup), unless the two slices are one slice (they are joined: a member
  never serves two slices of one chain). This is chainsim's model (its best_chain, CS1's r148) made the full chooser's:
  the networks' rules, the budget, the band and the followers act per slice edge as they act per block edge today.
- **The head's cuts:** a chain's cuts are its slices' edges (MT_BLOCK_CUTS lists them); 04.5's journal (MTBJ2) carries
  them; a resume with other cuts is refused as today.
- **The member's slice:** the head's join HELLO names the slice ("layers": [lo, hi), on unit edges, inside the run); the
  member makes the session's context with `llama_mt_set_part_range(ctx, lo, hi)` (04.3's call: the part from lo to hi) and
  checks lo and hi against its run (outside: refused, E_BAD_MESSAGE "a slice outside my run"). A HELLO without "layers"
  is the whole run (today's). The block identity checked by the head (I17) becomes (model hash, the slice's layers).
- **Followers and spares** are members whose runs contain the whole slice; a replacement (04.5) is any member whose run
  contains it; a slice may be cut again only between conversations (a re-plan: 04.6's 20% rule) never mid-answer.

## 5. Failure cases
- No member's run contains unit u: no chain (NOT AVAILABLE; 04.10's PAUSED when mid-answer).
- A member's run shrinks or moves between sessions (its owner unloaded units): its card changes; a head holding a session
  on a slice the member no longer serves gets E_BAD_MESSAGE at its next join and replaces it (04.5).
- A release whose model has no unit_layers: one unit a block (today's whole blocks), section 7.
- Two releases of one model with different U: different block identities (I17), never mixed in a chain.
- A slice that would cross a run's edge: never made (the chooser's state forbids it).

## 6. Invariants
- **UN-I1:** a chain's slices tile [0, K) exactly, each inside its member's run, no unit computed twice.
- **UN-I2:** no member serves two slices of one chain.
- **UN-I3:** a device's advised fill never holds one unit twice, and takes no unit of a lower priority while one of a
  higher priority fits its share (decision 139).
- **UN-I4:** a unit counts for every holder whose run contains it, once a holder.

## 7. Today's blocks as the degenerate case
A release with unit_layers = the block size (or none) gives K blocks of one unit each and runs of one unit: every rule
above reduces to today's (a block = a unit = a run = a slice). So the change is backward compatible, and the lab's suite
(one block 25-39) keeps working unchanged.

## 8. Tests (written with the code; run at the end)
- UN1 (the chooser, `mt-block choose` on graphs with runs): a graph where two overlapping runs tile best only with a
  slice taken inside one run: the chosen slices, the step; chainsim's best_chain on the same template agrees (CS1's way).
- UN2 (the member): a member on a 3-unit run asked for its middle unit computes the same rows as a member loaded with
  that unit alone (the part's own numbers: byte for byte, the quality rule).
- UN3 (the suite): a chain of 3 units over two members (runs [0, 2) and [1, 3)): slices [0, 2) and [2, 3), the text
  REF64's; the same with the head choosing (MT_BLOCK_CHOOSE=1).
- UN4 (the adviser): a share of 10 units' worth over units of different spreads: the fill takes the missing first, then
  the least held, an adjacent unit on a tie (decision 139's AD case extended).
- UN5 (the directory, emulation): a member with a run of 3 units joins 3 swarms; the counts per unit; a run of 9 units
  refused (R_MAX).
- UN4 and UN5 exactly (09.2): directory-spec 14.9 (dir-emu v10's UN4 and UN5, mt-node's selftest UN).

## 8b. 09.1 exactly: the release's template (written 19 Nov 00:2x, before its code)
- **With the economy's protocol (economy-protocol-spec 3.2; noted in round 588):** units.json carries each unit's "active" parameters (the WU's A), signed by the release's targets (plan 05.9).
- NEW `tools\release\dn_units.py cut <model.gguf> <U> <s0> <outdir> [--last L]`: K = ceil((L - s0) / U) units, unit k
  the layers [s0 + kU, min(s0 + (k+1)U, L)); L = the model's last ordinary layer + 1 (block_count less the MTP layers:
  gguf_part.py's LAST + 1) unless given. For each unit it runs gguf_part.py (the member's part file: every key, the
  unit's blk tensors, token_embd and output_norm as every part has), named `unit-<k>.gguf`, and writes
  `<outdir>\units.json`: `{"v": 1, "model": <the whole file's SHA-256>, "arch", "unit_layers": U, "s0", "last": L, "K",
  "units": [{"k", "lo", "hi", "file", "bytes", "sha256"}, ...]}`. A unit file that exists already is refused (a new
  folder each time); U < 1, s0 < 1 (the head keeps layer 0 at least: a member's part never starts at 0, as
  llama_mt_set_part_range and dn_share refuse; 19 Nov, was s0 < 0), s0 >= L, or a file without block_count: refused, exit
  2; `check` refuses a units.json whose s0 is under 1 the same way.
- `dn_units.py check <outdir>`: every unit file's size and SHA-256 against units.json; the units tile [s0, L) with no gap
  or overlap; exit 0 or 1 (each fault named).
- dn_release.py `targets` gains `--units <units.json>`: every target whose local file is one of its unit files gets
  custom "kind": "model-part", "unit": k, "lo", "hi", "unit_layers": U, "model": the whole file's SHA-256 (all
  integers and strings: canonical JSON, 3b); a target not in the template keeps its own kind.
- Tests (test_units.py, made-up GGUF files only, never a model): UT1 a 10-layer file cut at U = 4 from s0 = 1: units
  [1,5), [5,9), [9,10), each part's blk tensors byte for byte the whole file's, the always-tensors in each; UT2 check: a
  changed byte, a missing file, an overlap each refused; UT3 targets --units marks the three, a program target untouched,
  canonical JSON signs it (test_release's signing path).
- **The release's template and its tail (round 570, 28 Nov 2026; open item E.17 (a)'s last part; decision 230; written before its
  code).** *Why:* with the tail on by default (decision 230: the asking device computes the model's last ordinary layer itself,
  block-layer-spec 7z's default tail a = Lf - 1, Lf the file's last ordinary layer + 1), the members' runs end at a, so the
  release's template must end there: L = a (8d: a head refuses a template whose L is not its members' end). Cut with today's
  default (L = Lf), every head of the release would refuse its shape at the start, or, with a layout made to match, the last layer
  would be computed by a member (the privacy decision 230 is for). Nothing stops either mistake today; this makes the tail a
  recorded, checked fact of the template.
  - `cut ... [--tail default|none|<a>]` (NEW): `default` is decision 230's tail, a = Lf - 1 (one layer: 39 on the 35B and the
    mini); `<a>` an integer with s0 < a < Lf (a longer tail, the lab's); `none` is L = Lf (no tail: the lab's comparisons).
    `--last L` stays (its old spelling): L < Lf records the tail a = L, L = Lf records none, L > Lf is refused (before: not
    refused, and gguf_part.py then cut parts without the layers past the file's end). `--tail` with `--last`, a `--tail` that
    is not one of the three forms, or an a outside (s0, Lf): refused, exit 2, nothing written. Without either the cut is
    today's (L = Lf, no tail), so an old caller's template is unchanged (round 480's experiments\r480-units.py among them).
  - units.json gains two fields: `"tail"`, the tail's first layer a (an integer, then `"last"` is a) or the string `"none"`;
    and `"layers"`, Lf. "v" stays 1: every reader takes its own fields only (dn_share.py's template, gguf_part.py --run,
    dn_release.py's --units, the engine's part.h through the manifest's template, which keeps its five fields: UN-I6 holds,
    the manifests of a template are the same bytes with and without the two fields).
  - The CUT line says the tail: `CUT: K units of U layers from s0 to L - 1 -> ...; the tail a-(Lf - 1) on the asking device`
    or `...; no tail (the members compute the model's last layer)`.
  - `check` (NEW rule): with "tail" an integer, "last" must equal it and be under "layers"; with "none", "last" must equal
    "layers"; any other "tail", or "layers" not an integer above "last" - 1, is a fault, named. A units.json without "tail"
    (cut before round 570) is said once, `no tail recorded (cut before round 570)`, and is not a fault (its units are checked
    as before). The CHECK line names the tail.
  - dn_release.py `targets --units` (NEW rule): refused, exit 2 (dn_release.py's Refused), nothing written, when units.json
    records no tail: no "tail", or "none", or a "tail" that is not its "last": `the template records no tail on the asking
    device (decision 230): cut it with --tail default (units-spec 8b)`. A release's model parts are therefore cut for the tail
    or not released; the lab's templates without one stay usable everywhere else.
  - *Failure cases:* the tail outside (s0, Lf), --last past Lf, both options, an unknown form: refused at the cut; a units.json
    whose tail and last disagree, or whose "layers" is not the file's: check's fault (cut again); a template without a tail
    given to targets --units: refused.
  - *Invariants:* **UN-I9** a units.json that records an integer tail ends its units at it ("last" = "tail" < "layers");
    **UN-I10** no release's targets.json marks a model part of a template that records no tail.
  - *Tests (test_units.py):* UT5 the 10-layer file (Lf 10) cut at U 4 from 1 with `--tail default`: units [1,5), [5,9),
    "tail" 9, "layers" 10, "last" 9, check passes, the CUT line names the tail 9-9; `--tail 7`: [1,5), [5,7); `--tail none`:
    UT1's three units, "tail" "none"; `--last 9`: "tail" 9; `--last 11`, `--tail 1` (not above s0), `--tail 10` (not under
    Lf), `--tail x`, and `--tail 9 --last 9`: each refused, exit 2, no unit written. UT6 check: a units.json whose "tail"
    is 8 with "last" 9, and one whose "tail" is "none" with "last" 9: each a fault; an old units.json without the two fields:
    "no tail recorded" and exit 0. UT3 (changed): its template cut with `--tail default`; and NEW in it: targets --units of
    UT1's template (no tail recorded) refused with "records no tail", nothing written.

## 8c. 09.1's rest exactly: a run's part file, the parts by range requests, the layout (written 19 Nov 04:1x, before its code)
- **The template** is units.json as dn_units.py cut writes it (8b): U, s0, L ("last"), K, the units' [lo, hi), the whole file's
  SHA-256 ("model"), "arch". A **run** [A, B) of it is 1 to R_MAX = 8 consecutive units, 0 <= A < B <= K: layers
  [lo_A, hi_(B-1)).
- **gguf_part.py `<model.gguf> --run <units.json> <A>:<B> <out.gguf>`** (in place of `<lo> <hi>`): the member's part file of
  that run: exactly `gguf_part.py <model.gguf> lo_A hi_(B-1) <out.gguf>`'s bytes (every key, the run's blk tensors,
  token_embd and output_norm). Refused (exit 1, one line why, nothing written) when: units.json does not read or its v is
  not 1; its units do not tile [s0, L) from k = 0 (a gap, an overlap, a k out of order); A:B is not 0 <= A < B <= K or holds
  more than 8 units; its "arch" is not the file's; its L is past the file's last ordinary layer + 1 (block_count less the MTP
  layers). The whole file's SHA-256 is NOT compared (a full read of the file; named: a wrong file shows at the member's start,
  its block identity against the head's, I17). `--run` with `--also` or `--head`: refused (the head's file is 04.7's).
- **dn_share.py's parts by unit (fetch-spec 6d):** NEW `plan-units <local> <url> <template> <out manifest> [--version V]
  [--chunk N] [--prefix P]`: <template> a units.json or `U:s0[:L]` (L unset: the file's last ordinary layer + 1, read from its
  own header: `<arch>.block_count` less `<arch>.nextn_predict_layers`). It writes one manifest of K + 1 entries: the
  **common** part (token_embd.weight and output_norm.weight: one download for every run) and **one entry a unit** (the unit's
  blk tensors only), each a byte-range entry of fetch-spec 6 with `"part"`: the source's key section (keys_sha256, kv, n_kv),
  its alignment and size, `"tensors"` ([name, type, dims, size] in the entry's order), NEW `"order"` (each tensor's index in
  the source's table) and NEW `"template"` ({"unit_layers": U, "s0", "last": L, "K", "model": the local copy's SHA-256});
  the common entry has `"common": 1`, a unit's `"unit": k, "lo", "hi"`. A units.json whose "model" or "arch" is not the local
  copy's, whose units do not tile, or a U:s0:L out of range (U < 1, s0 < 1, s0 >= L, L past the file's): refused, exit 2.
  `plan` is unchanged (a release without unit_layers: the same manifest as before, byte for byte).
- NEW `select <manifest> <A>:<B> <out manifest>` (the device's side, from the release's checked manifest): the common entry
  and the run's units only (dn_fetch.py fetches every entry of a manifest: a run fetches its own). NEW `assemble ... --run
  <A>:<B>`: the run's part file from the common entry and the units A..B-1 in the store: the key section by one range request
  (its hash keys_sha256, as today), the common tensors first, then the units' tensors in the source's order (by "order"):
  byte for byte `gguf_part.py <whole> --run <units.json> A:B`'s. `assemble` without --run of a manifest of units: refused
  (today's rule: one part entry). Refused (exit 2): a missing or repeated entry of the run, entries of different templates,
  key sections or alignments, more than 8 units, a store file missing or of another size.
- **The layout by units (chain-spec 20.6):** `mt-block layout <whole.gguf> <s1> units:<U> <a> <out.layout>` writes the front,
  the K units of [s1, a or L + 1) and the tail, then `units <U> <K> <R>` and every slice of 2 to R = min(K, 8) units with its
  identity, so a head of a part file (E.5) knows the identity of any slice a chain may take (I17's identity is the slice's
  layers', block_identity(lo, hi - 1), the same from any file that holds them: 09.3). A head of MT_BLOCK_LAYOUT takes cuts on
  its units' edges only, each block 1 to R units.
- **Failure cases:** as listed above, each with its line; a units manifest given to an older assemble (one part entry):
  refused there (its rule); a units layout given to an older head (v2.122): refused there ("line K+2 is not ...").
- **Invariants:** **UN-I5** a run's part file is the same bytes however it is made (gguf_part.py --run, gguf_part.py lo hi,
  dn_share.py assemble --run); **UN-I6** without a template every tool's output is today's byte for byte (plan, assemble of one
  part, gguf_part.py lo hi, a layout of cuts).
- **Tests:** NEW tools\fetch\test_units_share.py (made-up GGUF files only, its local HTTP server): US1 a 10-layer file, U 4 from
  s0 1: plan-units makes 1 + 3 entries; select 0:2; fetch; assemble --run 0:2: byte for byte gguf_part.py's `1 9` and `--run
  0:2` files, every kept tensor the source's; only the run's ranges and the key section asked (SH-I2); US2 a release without
  units: plan's manifest the same as before (its entry's fields, FT12's way) and assemble of a units manifest without --run
  refused; US3 refusals: a run of 9 units, a missing unit, a template of another file, units that overlap, gguf_part.py --run
  out of range. The selftest's line (chain-spec 20.6).
- **As built (19 Nov 2026, 04:2x):** tools\mt-block\patches\r09-1-gguf-part.py (gguf_part.py's `--run`), r09-1-share.py (dn_share.py's
  `plan-units`, `select`, `assemble --run`, read_header's "ints"), NEW tools\fetch\test_units_share.py: US1-US3 3 of 3 PASS (US1:
  the assembled run, gguf_part.py's `1 9`, its `--run 0:2` and 6b's part 1:9 the same bytes; 3,997 bytes asked = the run's
  ranges 3,872 + the keys 125); FT12-FT14 again inside US2; tools\release\test_units.py UT1-UT3 3 of 3 again. mt-block's half:
  chain-spec 20.6's As built (v2.123). Decided while writing (delegated): (1) the common part is one entry (token_embd and
  output_norm fetched once for any run), each unit's entry its blk tensors only; (2) `select` derives a run's manifest from the
  release's (dn_fetch.py fetches a manifest whole); (3) dn_share.py's template refuses s0 < 1 (a member's part begins after the
  head's front: llama_mt_set_part_range refuses a first layer 0), where dn_units.py cut takes s0 0 (named); (4) gguf_part.py
  --run does not hash the whole file (I17 at the member's start shows a wrong file).

- **The head's entry (the program's AS-R1, open item E.16 (a), program-spec 52's part 3b; the network's manager, 27 Nov 04:45:
  the program session builds both halves; specified 27 Nov 04:44-04:46 by the PC's clock, before its code).** A model is asked on a
  device that holds, besides its members' runs, the asking device's own part (chain-spec 9, 20.3): the head's file and its layout.
  Both now come with the release, one more entry of the manifest of units.
  - `plan-units <local> <url> <template> <out> --head --layout <file>`: after the units, one entry `"head": 1`. Its tensors are
    those `gguf_part.py <whole> 0 <s0> <out> [--also <a>:<Lf>] --head` keeps, less the common entry's two (a the template's
    `last`, Lf the file's last ordinary layer + 1; `--also` only when a < Lf), in gguf_part's order (output.weight when the file
    has one, then the blk tensors in the source's order), with `"order"`, `"layers"` (`0:<s0>`, and `,<a>:<Lf>` with a tail) and
    `"layout"`: the text of the layout `mt-block layout <whole> <s0> units:<U> <a|none> <file>` wrote (chain-spec 20.6). Checked
    before anything is written: at most 64 KiB and 600 lines; its last line `layout <32 hex>`, the first 32 hex of the SHA-256 over
    the lines before, each ended by LF (a CR before it dropped); its first line `0 <s0 - 1> ...`; a line `<a> <Lf - 1> ...` exactly
    when a < Lf; one line `units <U> <K> <R>` with the template's U and K. The identities in it are mt-block's to check, at the
    head's start (20.3). `--head` without `--layout`, `--layout` without `--head`, a file with no tensor for the head: refused, exit
    2, nothing written.
  - `select <manifest> head <out>`: the common entry and the head entry (what a device fetches to ask).
  - `assemble <manifest> <store> <out> --head`: the head's file from the common and the head entries: the key section by one
    range request (its hash the release's), then the tensors named token_embd.weight, output_norm.weight and output.weight, then
    the others, each group in the source's order: byte for byte gguf_part.py's file (**UN-I7**, UN-I5 for the head). Refused,
    exit 2, nothing written: no head entry, or two; a head entry of another release (its template, key section or alignment);
    a store file missing or of another size; `--head` with `--run`.
  - A manifest without a head entry: every tool as before (UN-I6).
  - **Tests** (test_units_share.py): US4 a 12-layer made-up GGUF with one MTP layer and output.weight, U 4 from s0 1 to a 9 (a tail
    of layers 9-10): plan-units --head --layout: the head entry's tensors and layers; select head; fetch; assemble --head: byte for
    byte gguf_part.py's `0 1 --also 9:11 --head`; only the common's and the head's ranges and the key section asked; US5 refused, nothing
    written: a layout whose hash is wrong, of another s0, without its tail line, with a tail line where there is none, of another U;
    --head without --layout; assemble --head of a manifest without a head entry, with two, with a head of another template; --head
    with --run.
  - **The memory to ask, `ask_mb` (round 573, 28 Nov 2026; open item G.32 (2), decided by the manager under decision 246; written
    before its code).** *Why:* a device that holds a model's runs can ask it only if it also holds the head (04.7's part file: its
    weights mapped, its context and its scratch at the release's context length); the engine must say before a question whether this
    computer can ask the model, and today it guesses from the head file's size (program-spec 67, CK-E5: the file x 1.1 until it has
    measured one head). The release measures it once, when it is made (the models are chosen at the very end, so the measure is
    the release's step then), and carries the figure.
    - *The line:* the head entry gains `"ask_mb": N` beside `"head": 1`, `"layers"` and `"layout"`: N an integer from 1 to 4,194,304
      (4 TiB), the megabytes (1,048,576 bytes) a head of this release needs to ask the model, its file's weights mapped, its context
      and its scratch at the release's context length. Not in the template's five fields: the common entry's and the units' entries
      are the same bytes with and without it (UN-I6).
    - *Where it comes from:* `dn_units.py cut ... --ask-mb N` writes `"ask_mb": N` into units.json (refused, exit 2, nothing
      written: not an integer of digits, 0, over 4,194,304, given twice); `dn_units.py check` names it (`to ask: N MB`) and counts a
      units.json whose ask_mb is present and not such an integer as a fault; without it, says `no ask_mb recorded (a reader treats the
      model as askable)` and is not a fault. `dn_share.py plan-units ... --head --layout <file>` copies units.json's ask_mb into the
      head entry; with a template given as U:s0[:L], `--ask-mb N` on plan-units gives it (refused without --head, or out of range;
      both given and different: refused). The plan-units half is tools\fetch's (r573-share.py, written for its owner, not applied
      here; its case US6 with it).
    - *The reader (the engine, the program session's):* with ask_mb, the model is askable on this computer when its free memory less
      the profile's guard_margin_mb (release-profile-spec 7) is at least N (and its card's, when its head uses the card: the
      engine's own rule); the engine shows "this computer can ask it" or "needs <N / 1024 rounded up> GB to ask". A head entry
      without ask_mb (a release made before round 573, a template cut without it), or with one that is not an integer from 1 to
      4,194,304: the model is treated as askable (the engine's guess of today stands) and that is said once, `no ask_mb in the
      release: treated as askable (units-spec 8c)`. It never refuses a question for want of the figure.
    - *Failure cases:* a wrong value at the cut (refused there); a damaged units.json (check's fault); a manifest without the field
      (the reader's rule above); a figure measured too low (the head starts and the memory guard stops it, as for any start: the
      figure is the release's to measure again, a new release).
    - *Invariants:* **UN-I11** a head entry's ask_mb, when present, is the integer the release maker gave (dn_units.py's or
      plan-units'), never one a tool made up; **UN-I12** without ask_mb every tool's output is round 570's (UN-I6 for the head entry).
    - *Tests:* UT7 (test_units.py): `--tail default --ask-mb 3072` records `"ask_mb": 3072`, check exit 0 naming it; `--ask-mb` 0,
      4194305, x, -5 and twice each refused, exit 2, nothing written; check of a units.json whose ask_mb is the string "3072": a
      fault; of one without it: exit 0, "no ask_mb recorded". US6 (test_units_share.py, with r573-share.py): plan-units --head of a
      units.json with ask_mb 3072 gives the head entry `"ask_mb": 3072` and the other entries unchanged; `--ask-mb` with U:s0:L
      the same; without either, no field; `--ask-mb` without --head refused.
    - **How the release measures it (round 932, open item G.45; the manager's decisions (a)-(e) of 3 Dec 2026 under the
      founder's delegation; specified before its code).** *Why:* the lines above say "measured by the release" and none said
      how, so the maker typed a number. llama.cpp's own memory breakdown misses the output buffers (round 911: about 1 GB with
      MTP at 512 rows); since mt-block v2.224 (round 911b) the head reckons its own need and says it in its `card` event before
      its load (block-layer-spec 7z HS-I20, 7 (b) (10)-(14), 8q), within 0.64 % of the resident pages (round 911b's measure).
      - *The measure:* ask_mb's figure is `ram_mb + more_mb` of the `card` event that the release's own mt-block gives as
        head-serve at NGL 0 (MT_BLOCK_HEAD_NGL 0 and MT_BLOCK_CPU_ONLY 1: the profile's `{head_ngl}` and `{cpu_only}` for an
        owner who keeps his card): ram_mb the head's tensors read on the CPU, its contexts by llama.cpp's dry run and the
        output buffers by llama.cpp's rule; more_mb the hidden exams' growth (0 with the set's exam share off). Both are whole
        MB already (ram_mb is the reckoning's lround, at most 0.5 MB under it: named); their sum is the figure, nothing
        rounded again. It is what the engine counts as the head's memory (7z: "the engine counts Y + M") and what the head's
        own HR-I1 compares with the free memory less its keep (3 GB, the profile's guard_margin_mb).
      - *Its named limits:* (1) it is the memory every device can rely on: the head with its layers on the CPU, as on a
        device with no card, a card too small for it (8c's room rule takes NGL 0), or an owner who keeps his card. A device
        whose head uses its card needs less RAM (its layers there: round 913's mini with MTP 2 gave ram_mb 1,821 on the card
        against 4,904 at NGL 0). The card case is the engine's own rule (the reader above: "and its card's, when its head uses
        the card"); the release's figure never counts a card. (2) It is this computer's CPU backend's reckoning; another
        system's (a Mac's) may differ: not measured. (3) The process's own code, libraries and runtime are not in ram_mb (inside
        the guard margin, as for HR-I1).
      - *The step:* `python tools\release\measure_ask.py --exe <the release's mt-block> --head <the head's file> --split <s0>
        --tail <a|none> [--layout <file>] --model <the whole model> --out <measure file> [--profile <profile.json>] [--logs
        <folder>] [--card-s S] [--stop-s S]`, run by the release maker once the head's file and its layout are made
        (gguf_part.py `--head`, the head entry's assemble byte for byte by UN-I7; `mt-block layout`) and before
        `dn_units.py cut ... --ask-mb N`.
        - First (refused, exit 2, no child started, nothing written): the profile reads as strict JSON with one head-serve
          entry, its argv `head-serve {log_file}`, every value of its env a string and base_env's entry for this system
          there (its binding, below; round 934), every placeholder of it and of base_env's one the step fills (below);
          the binary's bytes hold that entry's version followed by ` (` (MT_BLOCK_VERSION's form); the head, the layout and
          the model files exist; the measure file does not exist yet, its folder does; s0 from 1 to 4,095; the tail a layer
          above s0 or `none`.
        - It hashes the binary, the profile, the head, the layout and the whole model (SHA-256), then starts the binary as the
          profile's head-serve entry starts it (release-profile-spec 3.1), twice, one at a time: `<exe> head-serve {log_file}`,
          its standard input and output pipes, its standard error a file, a group of its own (the break reaches it alone); its
          environment exactly base_env's for this system (the names it passes, when set here, and PATH as it sets it) and the
          entry's variables filled, a value filled to the empty string left out (RP-I1). The placeholders are filled for a lab
          run in a temporary folder the step makes and removes whatever happens: `{data}` and `{logs}` there (with `keys`, `D`,
          `D\cards`, `D\local`, `D\wit`, `D\evidence` and `run` made, as the engine makes them); `{bin}` the binary's folder;
          `{files}` by the engine's rule (program-spec 98.2: `{bin}` itself, a Mac bundle's `Contents/Resources` when `{bin}` is
          its `Contents/MacOS`; round P157c, the profile's MT_BLOCK_BEACON being `{files}/beacon.json` since P146);
          `{ctl}` `127.0.0.1:P`, a port nobody serves; `{ctl_token_file}` `{data}\run\ctl-token` with a token made for this run
          (never shown); `{status_file}` and `{log_file}` in `{data}\run` and `{logs}`; `{friends_file}` an empty file;
          `{local_cards}` `{data}\D\local`; `{exam_share}` by the engine's rule from `{bin}\exam-share.txt`
          (tools\engine\profile.inc's exam_share_value, exactly since round 935: no file, an unreadable one or one larger
          than 1,024 bytes gives 0; ASCII spaces, tabs and line ends dropped at both ends; then 1 to 600 characters of
          digits, `:` and `,`, else 0; round 932's step took the first 1,024 bytes of a longer file, where the engine gives 0).
        - One test switch, named, the only variable beyond the profile's: MT_BLOCK_TEST_FREE_MB=1. Why: the card event comes
          after the card's decision and the RAM figure and before the load, but nothing in run_head reads the channel between
          the two, so a `close` sent at the card is taken only after `ready`: without the switch the step would load the whole
          head (its RAM, and in the second run its card). With it HR-I1 refuses right after the card (`end` failed `start`,
          exit 1): no weight read, nothing held on the card. The figure is made before the switch is read (mt-block.cpp v2.225,
          run_head: card_ev_of before the free memory's check).
        - The first run: `{head_ngl}` 0 and `{cpu_only}` 1, its card the figure. The second: both empty, so both variables
          left out (MT_BLOCK_HEAD_NGL's 99, then 8c's room rule): its card recorded beside the first, for the record only.
        - The open, as the engine's: `{"op":"open","model":<head>,"split":<s0>,"layout":<file>|null,"cuts":null,"tail":<a>|"none",
          "reach":"mine","tier":null,"members":["127.0.0.1:<P>"],"choose":false,"resume":null,"system":null,"modelhex":null,
          "record":null}`: one block, one member address never dialled (a head joins its members at the first turn, which
          never comes); no modelhex (8d's template sets the members' slices, not the head's memory).
        - The context: the profile's. Today the entry names no MT_BLOCK_CTX (check_profile's C5 refuses one: an R switch), so
          mt-block's default, 2,048 (7z's `ready`); the measure file says which.
        - Each run: the card event within `--card-s` (the entry's start_s, 60 s, by default); then the child's end by itself
          within `--stop-s` (the entry's stop.wait_s, 10 s); else the entry's stop: `close` and the input's end, then the break
          after `--stop-s`, then killed after `--stop-s` more. The measure file says how each child ended.
        - On success it prints `ASK: <N> MB to ask ...` and the card run's line, writes the measure file through a temporary
          file beside it, and exits 0. It writes nothing else (with `--logs`, the runs' events, error streams, head logs, opens
          and environments, each folder of the user's masked as `<user>`, the token never): nothing into units.json, a
          manifest or the profile. The maker gives `--ask-mb N` by hand (UN-I11 stands).
      - *The measure file:* one JSON object, `"form":"deepnile-ask-measure","v":2` (round 934; round 932's `"v":1` has every
        field below but `entry`), of exactly these fields: `made` (UTC);
        `exe` (name, bytes, SHA-256, the profile's version and the binary's whole version string); `profile` (name, SHA-256,
        its head-serve version, `ctx` and where it came from); `head` and `layout` (name, bytes, SHA-256; layout null without
        one); `split`; `tail`; `model` (the whole model's SHA-256, as units.json's `"model"`); `exam_share` (`{"value":
        <text>, "from": <text>}`: the value the head ran with, 1 to 600 digits, `:` and `,`, `"0"` with the exams off, and
        where it came from); `switch`; `cpu` and `card` (each: the NGL variables it had, its card event, the head's dry line
        and its refusal line, how it ended, its `end` event, its exit code, the milliseconds to the card and from it to the
        end, its `ready` events, whether a `HEAD load:` line came, its lines that were not events; `card` may instead be
        `{"failed": <why>, "ended": .., "exit": ..}`); `entry` (round 934: `{"sum": <SHA-256>, "bound": {..}}`, its binding
        below); `ask_mb`; and `sum`, the SHA-256 of all the rest as canonical JSON (keys sorted, no spaces, ASCII). File
        names only, never a folder.
      - *Its binding (round 934, open item G.46; the manager's order of 3 Dec 2026):* a figure is its binary's at its
        settings (round 913b moved the mini's by 4 MB at the lab's settings; the profile's settings against the lab's moved
        it by 1.4 GB), so a measure names what made it and the check compares that with the release's profile. Not with
        profile.json's SHA-256: every profile round adds a note, and a hash of the whole file would stale every measure for
        nothing (the file keeps it under `profile` as a record, never compared). The bound part, held whole in
        `entry.bound`: `system` (the system the step ran on); the head-serve entry's `version`; its `sources`, sorted (the
        llama patch named there builds the libraries beside the binary: round 933 moved it with the version, but a patch
        can move alone); its `argv` and `args`; its `env` as name to value, every `note` left out (MT_BLOCK_MTP, a context,
        any switch the head reads); and base_env's `pass`, sorted, and `set` for that system (PATH decides which libraries
        load). `entry.sum` is the SHA-256 of the bound part as canonical JSON (as `sum`'s). Not bound, so a change there
        leaves a measure good: the entry's notes, name, role, program, binary, state, kind, check, start_s, stop, exits and
        out (names, and the step's or the engine's own limits and readings: none reaches the head); every other entry; the
        profile's form, form_version, release, made, spec, notes, guard_margin_mb (the head's own 3 GB is in its code, and
        ask_mb holds no margin), base_env's note and not_children. Bound by name, not by bytes: the libraries (the profile
        names none by hash; the patch names their source, and a new round never reuses a patch's name). The exam share is
        not in the bound part: it is a file of the release set, not of the profile (its own check, next). The reader reads
        both forms, each by its exact fields and its seal: a v1 measure is read so that the check says what it names (its
        version) beside its form, and it never passes (it names no entry).
      - *Its exam share (round 935, open item G.47; the manager's order of 3 Dec 2026):* more_mb is 0 with the exams off,
        and the decoy's parked copy, a catch-up's kept rows and 32 MB with them on (block-layer-spec 8q HS3.3e1 (6)); a
        release for devices outside the lab ships a share that is on (check_profile's C13, INV-13), so a measure made at the
        lab's share 0 would undercount every head's ask by that much. The share is a file of the release set,
        `exam-share.txt` in the folder that will be `{bin}` (program-spec 81.2), so the check reads it there: `--set <dir>`,
        by default tools\release beside dn_units.py, the same set and the same default as `check_profile.py --outside
        --set` (program-spec 85.2). Not beside the units: the units are model parts published apart from the program's
        files, and a second copy of the share beside them could disagree with the one shipped. The set's file is read by
        the engine's rule (as the step reads `{bin}`'s, above) and its value compared with the measure's
        `exam_share.value`, text for text: it is the input the head ran with, as the entry's env values are compared; a
        test of "on or off" alone would be a second copy of mt-block's grammar (mt-draw.h's parse_share); a new share costs
        one measure of seconds. A `--set` that is not a folder is refused: a mistyped folder would read as no file, share
        0, and pass a measure made at 0.
      - *The check (decision (d); bound to the profile since round 934, to the release set's share since round 935):*
        `dn_units.py check <outdir> --measure <file> [--profile <file>] [--set <dir>]` (the profile by default
        tools\release\profile.json, the release's; the set by default tools\release) reads the file by measure_ask.py's one
        reader, the profile by the step's own reader and the set's exam-share.txt by the engine's rule, and compares. The
        units.json's ask_mb at least the measure's and the measure the profile's and the set's: said (`to ask: N MB, at
        least the measure's M MB (<file>), made with this profile's head-serve (<version>, entry <sum>..), at the release
        set's exam share "<v>"`). Faults (BAD, exit 1, each said): a measure whose exam share is not the release set's
        (`it ran with exam share "<v>" (<from>); the release set gives "<v'>" (<from'>)`); below it; no ask_mb
        recorded; a measure of another model (its `model` not units.json's); a measure made with another version than the
        profile's head-serve entry's (`it was made with <v>; the profile's head-serve names <v'>`); a v2 measure whose bound
        part differs from the profile's for the measure's system, each difference named (`sources`, `argv`, `args`, `env
        <name>` with both values or `absent`, `base_env pass`, `base_env set <name>`); a v1 measure (`it is of form v1
        (round 932), which names no head-serve entry`). REFUSED, exit 2, nothing compared: the file unreadable, over 1 MB, not
        strict JSON (a key twice), not the form or of a version other than 1 and 2, its sum wrong, a field missing, unknown
        or of another type, no model, ask_mb not from 1 to 4,194,304 or not its `cpu` card's ram_mb + more_mb, that card not
        at NGL 0 with card_mb 0; a v2's entry not `{sum, bound}`, its bound part with a field missing, unknown or of another
        type, its system unknown, its sum not its bound part's, its version not the exe's; the profile unreadable or not
        strict JSON, without exactly one head-serve entry of an mt-block version, without base_env for a v2 measure's
        system, or with a value of that entry's env that is not a string; the measure's exam_share not `{value, from}` of
        strings, its value not 1 to 600 digits, `:` and `,` (round 935); a `--set` that is not a folder (round 935).
        `--measure`, `--profile` or `--set` twice or without a file, or `--profile` or `--set` without `--measure`: exit 2.
        Without `--measure` every line is as before (UN-I12).
      - *Failure cases:*
        - no card event within `--card-s` (a binary that hangs, a dry run that never ends, lines that are not events):
          exit 1, the child stopped by the ladder above, nothing written;
        - the child ending before its card (a refusal before the card's decision: the file, the layout, the tail,
          models.status, a switch; a crash): exit 1, its last error lines said (masked), nothing written;
        - the open refused (a `refused` event): exit 1, the child closed;
        - a card event with a field missing (ngl, card_mb, ram_mb, more_mb) or not a whole number of 0 or more, or the first
          run's not at NGL 0 with card_mb 0: exit 1;
        - the head's contexts named rather than reckoned (`its contexts named at`: llama.cpp's dry run failed), or no dry line:
          exit 1 (a named guess is not a measure);
        - a child that goes on after its card (a binary that does not refuse under the switch): stopped by the ladder; its
          card stands (made before the load), the file says how it ended;
        - a binary that is not the profile's mt-block: refused before any start (above);
        - the second run failing: `card` records `{"failed": <why>}`, the figure stands (decision (c)), said;
        - the measure file damaged after it was written: the check refuses it (above);
        - a measure made at another exam share than the release set's (the lab's 0 against a release whose share is on:
          more_mb 0, lower than a head with exams needs; a share on against a set at 0; another table): the check says a
          fault naming both (round 935); the maker measures with the binary in the release's set, the folder check_profile
          `--outside --set` reads, as the engine will run it;
        - a new mt-block, or head-serve settings changed: the figure is that binary's at those settings; the check says a
          fault (BAD) for a measure whose version or bound part is not the profile's (round 934), so the release measures
          again; a profile changed only outside the bound part (a note, another entry) leaves the measure good;
        - the head's file not cut from `--model`: not checked by the step (the head checks its layout's identities at its
          start, so a head file and a layout of other models refuse it; with no layout nothing ties them): named.
      - **UN-I13** (1) a measure's ask_mb is `ram_mb + more_mb` of a `card` event at NGL 0 that the named binary gave as
        head-serve with the profile's environment and the one named test switch, never a number typed or made up; (2) the
        step writes its measure file only, and only on success (UN-I11: a release's ask_mb is the maker's); (3) a units.json
        checked with `--measure` holds an ask_mb of the same model at least the measure's, from a measure of the profile's
        head-serve (6), or the check says a fault; (4) the child's environment holds nothing of the step's own beyond the
        profile's base and entry and the switch (RP-I1); (5) the temporary folder is gone when the step ends, whatever
        happened; (6) (round 934) a measure passes the check only when its version is the profile's head-serve version and
        its bound part equals the profile's for the measure's system (so its entry sum is the profile's); nothing of the
        profile outside the bound part changes the check's answer, and a v1 measure never passes; (7) (round 935) a
        measure passes the check only when its `exam_share.value` is the release set's share by the engine's rule, text for
        text, and the step gives the head the share the engine would give it from the same `{bin}`.
      - *Tests:* UT8 (test_units.py): check `--measure`: equal (exit 0, both named), above (exit 0), below (BAD naming UN-I13,
        exit 1), no ask_mb (exit 1), another model (exit 1), a measure without a model (refused, exit 2), damaged (not JSON,
        its sum wrong, a field missing, ask_mb not the card's sum, the card at NGL 99: each REFUSED, exit 2), `--measure`
        twice and without a file (exit 2), a missing file (exit 2); since round 934 its measures are v2, bound to today's
        profile, and since round 935 at the default set's share. UT9 (round 934, test_units.py): faults (BAD naming UN-I13
        (6), exit 1), each difference named: a measure of
        another version (that line alone), MT_BLOCK_MTP changed, MT_BLOCK_CTX added, argv, args, the sources' patch,
        base_env's PATH, a name base_env passes, a v1 measure of the profile's version (its form alone) and of another (both
        lines), today's measure against a profile whose MT_BLOCK_MTP changed; passing (exit 0): a measure made on another
        system (bound to the profile's base_env for it), today's measure against a profile whose notes, other entries and
        unbound fields all changed (its lists and its env reordered); REFUSED, exit 2, nothing compared: a profile not JSON,
        with two head-serve entries, of a version not mt-block's, without base_env for the measure's system, with an env
        value that is not a string, a missing file; `--profile` twice, without a file, without `--measure` (exit 2).
        UT10 (round 935, test_units.py) `--set`: faults (BAD naming UN-I13 (7), exit 1, both values said): a measure at 0
        against a set whose share is on, one on against a set without the file, one against another share, one against a
        set whose file holds that share and spaces past 1,024 bytes (the engine's 0); passing (exit 0, the share named):
        equal shares, a measure at 0 against a set whose file is only spaces, one whose file holds a letter, the long file,
        a measure at tools\release's share without `--set` (the default); REFUSED, exit 2, nothing compared: a `--set` that does not exist, one that is a file, a measure whose exam_share
        value holds a letter; `--set` twice, without a folder, without `--measure` (exit 2).
        test_measure_ask.py, stand-in heads (Python scripts that hold the profile's version string, started by the step's
        own start with only the command changed): MA1 the figure and the file (the stand-in as the profile's version under
        the switch; ask_mb its sum; the sum holds; the card run recorded; nothing else written; the temporary folder gone;
        since round 934 v2, its entry the profile's bound part, the env's values without their notes); MA2 the child's
        environment and open (exactly the profile's names, a
        variable of the test's own absent, the switch present, no placeholder left, MT_BLOCK_CTX absent, the two runs'
        NGL variables, PATH from `{bin}`, the token's form, the open's fields); MA3 no card within the limit (silent, and
        lines that are not events); MA4 the child ending before its card (an exit, an `end` first); MA5 a card with a field
        missing, a string, a fraction; MA6 refused before any start (no version string, another version, the measure file
        there already, a head file missing, a tail below the split), no child started, nothing written; MA7 the contexts
        named, no dry line; MA8 a
        first card at NGL 99, a card_mb not 0; MA9 the open refused; MA10 a child that ignores its close and the break
        (killed; the figure stands); MA11 the second run failing (exit 0, `card` failed); MA12 the reader (a good file; not
        JSON, not an object, another form, a version other than 1 and 2, its sum wrong, a field missing, ask_mb not the
        card's sum, the card at NGL 99, ask_mb 0, a key twice, over 1 MB, no model; since round 934 a v2 without its entry,
        a v1 with one, its entry's sum not its bound part's, its entry's version not the exe's, its entry with a field
        unknown, its system unknown, an env value not a string; since round 935 an exam_share not `{value, from}` and one
        whose value holds a letter: each refused; and since round 934 a v1 file read); MA13 a
        child that ends at its close after its card (the figure, "by its close"; its `--logs` masked, no token, no passed
        value); MA14 (round 934) the step's binding: a profile whose notes and unbound fields changed (its lists and its env
        reordered) gives the same entry sum; one whose MT_BLOCK_MTP is 2 another, and the child runs with it; an env entry
        without a string value refused before any start, no child, nothing written; MA15 (round 935) the step's share by the
        engine's rule: no file gives 0, a good share and spaces past 1,024 bytes 0, the same to exactly 1,024 bytes the
        share, spaces and a line end around a share the share, a letter 0, a folder of that name 0, each said in the
        file's exam_share and given to the child as MT_BLOCK_EXAM_SHARE. The real runs: round 932 (results\r930-r939\r932), round 934
        (results\r930-r939\r934: v2.226, and the check of its measure and of round 932's) and round 935
        (results\r930-r939\r935: v2.226 with a share on, more_mb; the check's share fault both ways).

## 8d. The units template's one source (open items G.21 (f), G.22 (b); specified 19 Nov 2026, 05:0x, before its code)
- **Why:** mt-node v9.5p reads the template from the program's `D\units.txt` (directory-spec 14.1); mt-block took U from a lab
  switch (MT_BLOCK_UNIT_LAYERS) and counted the edges from the head's split or the member's run's first. One source now:
  the same file.
- **The switches (head and member):**
  - NEW `MT_BLOCK_UNITS_FILE=<path>`: the file, in directory-spec 14.1's format and rules: `MODELHEX U S0 L` a line, '#' a
    comment, CR and trailing blanks ignored, MODELHEX 32 lower-case hex, 1 <= U <= 255, S0 < L <= 65,536, K = ceil((L - S0) / U)
    <= 1,024. A damaged line, a model's second line, or a 65th model is skipped and counted.
  - The file is read once, at the start (named: mt-node reads it again within 2 s; a member's template changes with its
    restart, as its run does: section 2).
  - NEW `MT_BLOCK_UNITS_MODEL=<MODELHEX>`: which line is this device's model. It is the release's model hash, the first 16 bytes
    of units.json's "model" as 32 lower-case hex, the hex directory-spec 14.1 matches exactly. It is given, not computed:
    neither a member nor a head holding a part file can hash the whole file, and the program that wrote the file knows which
    model it starts.
- **The template taken:** the line of exactly that MODELHEX gives U, S0 and L. Said once: `UNITS: model <hex8>: units of <U>
  layers from <S0> to <L - 1> (<file>; units-spec 8d)`.
- **MT_BLOCK_UNIT_LAYERS** stays only as a named lab override:
  - alone, it gives U, counted from the head's split or the member's run's first (v2.124-v2.126's way);
  - with a line, the line wins; when its U differs from the line's, said once: `UNITS: MT_BLOCK_UNIT_LAYERS <u> differs from
    <file>'s line of model <hex8> (U <U>): the file's (units-spec 8d)`.
- **No usable line** (the file unreadable or over 64 KB, MT_BLOCK_UNITS_MODEL unset or not 32 lower-case hex, no line of that
  model): said once, `UNITS: <file>: <why>: no template from it (units-spec 8d)`. Then the override applies, if any; else no
  units.
- **Using the template:**
  - The member's slice rule (block-layer-spec 8d) counts the edges from S0: lo - S0 a multiple of U; hi = L or hi - S0 a
    multiple of U; still inside its run.
  - The head's split must be S0, and its members' end (the tail's first layer, or L + 1) must be L. Else it is refused at the
    start: `HEAD: MT_BLOCK_UNITS_FILE's template of model <hex8> (U <U>, S0 <S0>, L <L>) is not this head's shape (split
    <split>, its members' end <e>): refused at the start (units-spec 8d)`.
  - Then chain-spec 26.6's cut check and 26.7's start choice count from split = S0 to end = L, as before.
- **Named (a flag for the network's design):**
  - directory-spec 14 keys the template by field 6's 16 bytes, so every run of one model must carry the same 16 bytes there.
  - mt-block's member writes field 6's 16 bytes as its block identity (block_identity of its own range), as every card has
    since round 289. Two runs of one model therefore differ there, and mt-node's units never engage for mt-block's cards.
  - Making field 6 carry the model hash when a template is in play touches mt-node's cores, the head's card matching
    (read_cards, 26.7's runs) and I17's split from it. It is not done here: the founder or the coordinator decides it.
  - Decision 148 (05:27): one member in one block of a head, models.status by MODELHEX and the units, a region step a unit: chain-spec
    26.13 (mt-block v2.130).
  - **Decided since: decision 147** (19 Nov 05:16). With the model's line in play, a card's field 6 and its field 20 entries
    carry MODELHEX's 16 bytes with the range. The head takes cards and asks its node by MODELHEX and a slice's range. I17
    stays the block identity at the greeting. Made exact in block-layer-spec 8f and chain-spec 26.12 (mt-block v2.129).
- **Failure cases:**
  - the file damaged or of another model: no template from it (said), the override or none;
  - the override differing: the file's (said);
  - the head's shape not the template's: refused at the start;
  - a member's run off the template: its slices refused off the edges, and HELLOs without "layers" are served as today.
- **Invariants:**
  - **UN-I7** with a units file's line, every unit edge mt-block uses (the member's slice check, the head's cuts, 26.7's
    template) is the line's;
  - **UN-I8** without MT_BLOCK_UNITS_FILE and MT_BLOCK_UNIT_LAYERS, nothing changes (v2.126).
- **Tests:**
  - The selftest's line `(the units template's one source): the units file read (comments, CR, trailing blanks, a damaged line
    and a model's second line counted, the model's line found, out of range refused) ok; the file and the override (alone, the
    same, different: the file's) ok; a slice's edges from S0 ok`.
  - The suite's UF1: fake members 25-34 and 35-39 and a head, all with a file of U 5, S0 25, L 40 and MT_BLOCK_UNIT_LAYERS=4.
    Wanted: the members' and the head's `differs` line, the cut at 35 taken, exit 0, the text the same chain's without units.
  - UF1b: the cut at 33, refused at the start ("not on the unit edges (units of 5 layers from 25)").
- **As built (19 Nov 2026, 05:0x: mt-block v2.127 (the units template's one source), llama.cpp-mt-r278b\mt-block-rG21f.exe by
  experiments\rG21f-build.ps1; tools\mt-block\patches\rG21f-units.py and rG21f-suite.py (UF1, UF1b); selftest ok; the cases
  written, not run):**
  - 8d as written.
  - NEW: `UnitsT`, `units_hex32`, `units_parse` and `units_merge` (pure), `units_t` (resolved once, said once; called by
    main for `member` and `head`).
  - `slice_unit` now returns units_t's U.
  - slice_read's `org` and `tend` (the template's S0 and L; -1 the run's split and last + 1, so a call without them is
    v2.126's).
  - The head's shape check (split = S0, end = L) comes before 26.7's start choice.
  - Decided while writing (delegated):
    - (1) the model's line is chosen by MT_BLOCK_UNITS_MODEL;
    - (2) the file is read once, at the start;
    - (3) field 6's 16 bytes are not changed (the flag above);
    - (4) with no usable line the override applies;
    - (5) the head refuses a shape that is not the template's, rather than counting from its split.

## 9. Not here (named)
- The program that loads the advice and restarts members (not planned yet: 08).
- Per-unit measured steps (the chooser takes a run's step as even across its units until measured).
- Moving a running member's run without a restart.
