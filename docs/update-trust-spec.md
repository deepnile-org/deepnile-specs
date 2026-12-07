# Update trust: specification (draft 1, 14 Nov 2026; the architecture review's C4)

## ملخص بالعربي
- **المشكلة:** الخطة النهارده (قرار 7) فيها مفتاح واحد على جهازك بيوقّع البرنامج اللي 100 ألف جهاز بيشغّلوه لوحدهم.
  - **لو المفتاح ده اتسرق:** اللي سرقه يقدر يبعت برنامج خبيث للشبكة كلها.
  - **لو نسخة فيها غلطة نزلت للكل في نفس الوقت:** الشبكة كلها تقع في ساعة، زي اللي حصل مع CrowdStrike في يوليو 2024.
- **الحل (زي نظام TUF المستخدم في أنظمة تحديث كبيرة):**
  1. **أكتر من مفتاح بأدوار مختلفة:**
     - **مفتاح جذري** مقفول برة النت، ومحتاج 2 من 3 أشخاص أو أجهزة يوقّعوا مع بعض.
     - **مفتاح للإصدارات.**
     - **مفتاح للوقت:** بيمنع إن حد يرجّع نسخة قديمة فيها ثغرة.
  2. **سجل علني للإصدارات** الأجهزة بتنسخه من بعض، فأي إصدار متخبي أو متغيّر بيتكشف.
  3. **بناء بيدّي نفس الملف بالظبط** لو اتعاد على أي جهاز، فأي حد يقدر يتأكد إن الملف طالع من الكود المنشور.
     - **بناء mt-block للإصدار (الجولة 394، 27 نوفمبر، 4e):** من llama.cpp الأصلي عند 8bed7cf وملف تعديلات واحد محفوظ ببصمته،
       في فولدر ثابت C:\dn-rel، من غير أي ملف من نسخة الشغل ومن غير العضو المزيف؛ جزء NVIDIA لوحده (قرار 227)؛ ومرتين
       لازم يدّوا نفس البايتات، واللي يختلف يتسمّى بسببه.
     - **جزء المعالج بـ clang (الجولة 411، قرار 240، 4e):** مكتبات ggml بتاعة المعالج بتتبني بـ clang 20.1.8 اللي في المعمل
       زي ما الإصدار الأصلي بيبنيها (14 نوع بدل 9، منهم zen4)، وmt-block.exe وllama.dll يفضلوا MSVC؛ بشرط إن سرعتها
       تتقاس الأول قصاد مكتبات MSVC، ولو طلعت أبطأ صاحب المشروع يتسأل تاني.
     - **جزء NVIDIA بـ CUDA 12.9 (الجولة 412، قرار 241، 4e):** من ملفات NVIDIA الجاهزة للتوزيع (nvcc وcudart وcuBLAS بس،
       من غير برنامج تثبيت ومن غير صلاحيات مدير)، متفكوكة جوه C:\dn-rel، عشان الملف يبقى فيه كود حقيقي لكروت سلسلة 50
       ومضغوط؛ وCUDA 12.4 بتاعة المعمل زي ما هي.
     - **ملف NVIDIA بنفس البايتات في كل بناء (الجولات 575-579، 4e):** تلات حاجات كانت بتغيّر ggml-cuda.dll من بناء للتاني:
       اسم ملف مؤقت، ورقم العملية، وقرار جوه مترجم NVIDIA (cicc) ماشي على أماكن الذاكرة اللي ويندوز بيغيّرها كل مرة.
       التلاتة اتشالوا بخيارات NVIDIA نفسها، والبناء بيتأكد بنفسه إنها وصلت لكل ملف؛ سرعة الكروت بالتغيير ده لسه هتتقاس.
     - **ملفات البناء والملفات اللي جنب البرنامج (الجولة 790، 4e):** البناء بقى ياخد كل ملف بيحتاجه mt-block من الـ commit
       نفسه (بيمشي ورا كل include)، ويشحن جنب البرنامج ملف beacon.json وملف بذرة الامتحانات، وكل ملف منهم بيتفحص بكود
       البرنامج نفسه قبل ما يتشحن؛ والبناء بيشغّل اختبار التوقيعات (SX5) واختبار mt-block الذاتي على اللي بناه قبل ما يقبله.
     - **بناء الإصدار الحقيقي بأمر واحد (الجولة 795، 4e):** أمر المقارنة بين بنائين (repro-check.ps1 -Block) بقى ياخد مفاتيح
       الإصدار اللي بتطلع يوم المراسم ويديها للبنائين الاتنين، وبيثبّت الـ commit باسمه الكامل للبنائين، وبيرفض يبني إصدار من
       commit ناقصه beacon.json أو بذرة الامتحانات أو exam-share.txt؛ وفيه وضع -Plan بيكتب الخطوات كلها من غير ما يبني حاجة.
       ومن الجولة 796 بيتأكد إن باتش llama.cpp هو اللي في الـ commit نفسه، وبيرفض يبني إصدار طالما llama.dll بتقرا ملف
       إعدادات جنب الموديل (D26) من غير مفتاح المعمل؛ يعني تعديل الجولة 502 وباتش جديد لازم ييجوا قبل بناء الإصدار.
  4. **التوزيع على مراحل:**
     - 1% من الأجهزة الأول، وبعدين 10%، وبعدين الكل.
     - بين كل مرحلة والتانية وقت انتظار، وبنراقب صحة الشبكة.
  5. **كل جهاز محتفظ بالنسخة اللي قبلها، ويرجعلها لوحده لو:**
     - البرنامج الجديد وقع كذا مرة ورا بعض،
     - أو اختباره الذاتي فشل.
  6. **زرار إيقاف** متوقّع بأكتر من مفتاح: يوقف أي إصدار في الشبكة كلها.
- **ده كله لازم يخلص قبل ما أي تحديث تلقائي يوصل لأي حد برة المعمل.**

## 1. Scope
- **Covered:** how a device learns that a release exists, decides it is genuine and current, takes it, runs it, and goes back when it fails.
- **Not covered:** the model files (their hashes are in the release metadata, and each block's identity is the block layer's). The payment side.

## 2. Requirements
- **U-R1 No single key:** no one key, stolen, can make devices run code. Releases need the release role. The roles themselves change only with a threshold of root keys (2 of 3), kept offline.
- **U-R2 Freshness:** a device refuses metadata older than its timestamp role's expiry (1 day). An attacker cannot hold back an update, nor replay an old release with a known flaw (TUF's freeze and rollback attacks).
- **U-R3 Transparency:** every release is in an append-only log, its root hash signed. Devices exchange the log's heads with peers. A fork, two different logs, is detected and stops updates.
- **U-R4 Reproducible:** a release builds bit for bit the same from its source tag, by any builder. At least two independent builders' hashes are in its metadata before it is signed.
- **U-R5 Staged:**
  - a release goes to cohorts by hash(device id) < p: 1%, then 10%, then 100%;
  - each stage holds for at least 24 h while the health signal (the observability spec) shows no rise in crashes, failed answers or mismatches;
  - the release role advances the stage.
- **U-R6 Local rollback:** every device keeps N-1. It goes back by itself after 3 crashes in 10 minutes, or a failed selftest after an update, then reports it (locally, and in the health signal).
- **U-R7 Halt:** a halt signed by 2 of the 3 root keys stops a release everywhere within an hour. Devices on it go back to N-1.
- **U-R8 The model too:** a release names the model files and blocks it serves, by hash. Numerics versions change only in scheduled epochs (the review's M1).

## 3. Roles and metadata (TUF)
- **root:** keys for every role and the threshold. 2 of 3 offline keys sign it. It expires in a year and is rotated before that.
- **targets:** the release (files, their hashes, the builders' attestations, the stage). Signed by the release key, kept on a hardware token.
- **snapshot:** the versions of all metadata. Signed by the snapshot key.
- **timestamp:** the current snapshot. Re-signed every few hours by an online key that can do nothing else.
- **A device:**
  - starts from the root it shipped with;
  - walks root updates one by one;
  - checks every signature, expiry and version;
  - then fetches targets from peers (content-addressed), checking every hash.

## 3b. The metadata, exactly (plan 05's round 05.9; specified 17 Nov, not yet built)
- **The format is TUF 1.0's own** (the TUF specification v1.0.x: root.json, targets.json, snapshot.json,
  timestamp.json; keys `ed25519`, signatures over the canonical JSON of `signed`), so any vetted TUF client checks it.
  Thresholds and expiries: root 2 of 3 keys, 365 days; targets 1 key (on a hardware token), 30 days; snapshot 1 key,
  7 days; timestamp 1 online key that signs nothing else, 1 day (U-R2).
- **DeepNile's fields** in each target's `custom` (TUF's place for an application's data): `{"deepnile": 1,
  "version": "MAJOR.MINOR.PATCH", "pv": N, "minver": "<the 96-byte DNV1 statement in hex, or empty>", "stage":
  "0.01"|"0.10"|"1.0", "stage_since": "<UTC, ISO 8601>", "builders": [{"who", "sha256"}, {"who", "sha256"}], "kind":
  "program|model-part", "part": {...} (05.6's), "tiers": [...] (05.5's)}`. The stage is a string: TUF signs canonical
  JSON, which has no floating-point numbers (round 313: a float stage made every targets file unsignable; the updater reads
  it with float()). No float anywhere in signed metadata. The target's own `length` and `hashes.sha256` are the file's; fetch-spec's
  manifest becomes the list of targets of one version (one format, not two: E.1b is TUF's targets signature).
- **The client:** the reference updater is python-tuf's `ngclient` (the TUF project's reference implementation; a
  download: the founder's yes, Needs the founder, Q2), wrapped by NEW: tools\fetch\dn_update.py; it refreshes the
  metadata from a mirror the release names, then hands each target to dn_fetch.py's chunked download (resume, F1-F6).
  (17 Nov: deepnile.net is one such mirror, the founder's; never the only one, never a trust root: 05.13.)
  No metadata check of our own in Python. The installed program's own client is the program's (it uses a vetted TUF
  client in its own language: go-tuf, tough or python-tuf).

## 3c. The key ceremony (the founder's checklist; 05.9)
- **3c, the key ceremony (the founder's checklist; he runs it, Claude never holds a key):**
  1. a computer that has never been on a network or a freshly installed one with networking off; the tool
     `dn_release.py keygen` copied on a USB stick with its SHA-256 written on paper;
  2. three root keys made there, each on its own USB stick (encrypted by a passphrase he chooses), each stick's public
     half printed; two sticks in two places, the third with a person he trusts (INV-17's backup; his choice, Q3);
  3. root.json signed by two of the three there; the targets key made on the hardware token (or a fourth stick until a
     token is bought: his decision, Q3); snapshot and timestamp keys made for the online signer;
  4. the public halves copied into the repository (NEW: tools\release\root.json), the private halves never on a
     connected computer;
  5. a recovery sheet (paper): which stick is where, how to rotate a lost root key (two remaining sign a new root
     without it: `dn_release.py root-rotate`), what to do if the targets key is lost (root signs a new one).

## 3c2. The ceremony as it will be run, and the online signer (the program's session, 26 Nov 00:58, before its code)
The founder, 26 Nov: «اتعامل» (handle it; the server's part with the sites' session). There is no date: everything
opens at once when everything is finished, so the ceremony comes at the very end, shortly before the first release
(root lasts a year, targets 30 days). 3c's checklist stands; this is how it is carried out.

- **What he needs on the day:** four USB sticks for the keys (root 1, 2, 3 and targets) and a fifth for the kit; paper
  and a pen (a key's public half and its id are 64 hex each: written by hand is enough); an offline computer: one never
  on a network or freshly installed with networking off (3c.1). This PC with its cable out and Wi-Fi off is the weakest
  acceptable choice, and it is named as weaker.
- **The kit** (NEW: tools\release\make-kit.ps1, run on this PC; nothing is downloaded): one folder for the fifth stick.
  It holds Python 3.11.9 copied from this PC's own install (the interpreter tools\release\.venv runs) with the packages
  dn_release.py needs (tuf, securesystemslib, cryptography), dn_release.py, ceremony.ps1 with ceremony.bat to start it,
  and SHA256SUMS.txt. make-kit.ps1 prints SHA256SUMS.txt's own hash for the paper.
- **ceremony.bat, step by step.** Each step waits for his Enter, says which stick goes in, and shows what to write on
  the paper:
  1. The checks: this computer has no route out (no default route for IPv4 or IPv6, whatever adapters exist), and
     every kit file matches SHA256SUMS.txt. Either failing stops it.
  2. The four keys: root1 onto stick 1, root2 onto stick 2, root3 onto stick 3, targets onto stick 4, each by
     `dn_release.py keygen` into `<stick>\deepnile-keys\`, encrypted by a passphrase he types twice. The passphrase is
     never written anywhere. Each public half is also copied into the kit's `public\`, and its id is shown for the paper.
  3. The snapshot and timestamp public halves: made on the online signer before the day (below), brought in the kit's
     `public\`.
  4. root.json v1: `root-new` (three root keys with threshold 2, targets, snapshot, timestamp), signed with root1 and then
     root2 (sticks 1 and 2 in turn), checked by `verify`, and written to the kit's `public\root-v1.json`.
  5. The recovery sheet, shown on screen to copy by hand: which stick holds which key, the key ids, and how to rotate a
     lost key (3c.5).
  Back on this PC, only `public\` is copied into tools\release\ (UT-I6). The installer then ships that root.json
  beside the engine (program-spec 42.1's first trust), and release-keys.txt follows from it (3d).
- **The online signer** (on mt-apps-server, beside /var/www/deepnile/updates/; the server is the sites' session's, so
  the script is mine and the timer and its place are theirs):
  - The snapshot and timestamp keys are made there, their passphrase in a file only root reads.
  - A timer re-signs timestamp.json every 6 hours (it expires in a day: four chances a day) and snapshot.json every 3
    days (it expires in 7). Each is a new version, published by a rename, the timestamp last.
  - These keys can sign nothing else (3b). A stolen one can at most freeze updates or hold an old snapshot within the
    expiries; root and targets keys never touch a connected computer.
- **A release, after the ceremony:**
  1. This PC builds the MSI and the unsigned targets.json (`dn_release.py targets`).
  2. A stick carries targets.json to the offline computer, where `sign` signs it with the targets key (stick 4).
  3. Back on the PC, deploy\updates.ps1 uploads the MSI and the signed targets.json to the server's staging.
  4. The server's signer appends it to the public log and makes the snapshot and the timestamp.
  5. Both clients check the staged whole (tufclient.exe and dn_update.py) before anything is published, in the safe
     order. The handshake proposed to the sites' session (26 Nov 01:20): the upload goes into a staging copy that is
     not served; online_sign.py runs on it there; its metadata comes back to the PC for the two clients' check on the
     loopback; then the publish (targets, then the metadata, timestamp.json last, each by a rename). **The 6-hour timer
     skips while a staging copy exists** (a lock file): otherwise its timestamp could take the staged one's version,
     and every client would refuse the staged release as a rollback.
- **Consistent snapshots** (26 Nov 01:22, the sites' session's note, taken; written before its code): the real root
  says `consistent_snapshot: true` (`dn_release.py root-new --consistent`, which the kit's ceremony passes). Then a
  snapshot and a targets file are served as `N.snapshot.json` and `N.targets.json` and never rewritten, a target as
  `dirname/<sha256>.basename`, and only `timestamp.json` changes in place. A client caught between two publishes
  always finds the exact files its timestamp names (without it, a check that read the new timestamp and the old
  snapshot was refused and tried again: safe, but a window). online_sign.py reads the newest root's flag and writes
  both the numbered name and the plain one (the plain name only for tools that read "the current one"); the upload
  puts each MSI under its hashed name. tuf.h and python-tuf already read this layout (TUF 1.0 section 5.5); the lab's
  update suite keeps its plain-name repositories (UP1-UP25), and CE1 and CE4 run the consistent layout end to end.
- **His choices on the day** (3c's Q3, asked then with an everyday example): who keeps the third root stick; whether
  the targets key stays on a stick or moves to a hardware token later (a root rotation, 3c.5).
- **Invariants:**
  - **CE-I1** no private root or targets key is ever on a computer with a route out (the kit refuses to run there).
  - **CE-I2** only public files come back under the lab's tree (UT-I6).
  - **CE-I3** Claude never sees a passphrase or a private key: he runs the kit himself; the keys stay on the sticks.
  - **CE-I4** a kit file changed after make-kit.ps1 made it: the kit refuses (its hashes).
  - **CE-I5** (26 Nov 01:28) the real online keys sign real metadata only, never a test repository's: a timestamp
    they signed for a test, at a high version and a long expiry, would be valid for every real device after the
    launch, and taken as newer it would freeze real updates until it expired. Rehearsals use throwaway online keys of
    their own (on the server: `/etc/dn-updates/test-keys/`), removed after.
- **The server, as the sites' session set it up (26 Nov, the founder's yes):** `/opt/dn-updates/venv` (tuf 7.0.1,
  securesystemslib 1.6.0, cryptography 44.0.3, as this PC's release tools); `/opt/dn-updates/tools/release`
  (dn_release.py, online_sign.py) and `/opt/dn-updates/tools/fetch` (merkle.py), the lab's relative layout;
  `/etc/dn-updates/keys` (the real snapshot and timestamp keys, encrypted, mode 600) and `/etc/dn-updates/pass` (their
  passphrase, mode 600, never printed), owned by the system user `dn-updates` in 700 folders; `/var/lib/dn-updates`
  for the log's working file, outside anything served. Their public halves wait in `D:\tmp\deepnile-online-pub\` for
  the kit stick. The timer and its lock come with the sites' session's install script.
- **The publisher, as built (26 Nov, the sites' session: sites\deploy\UPDATES.md, commits a06c79c and 738272b):**
  rehearsed on both test repositories on the loopback test path, every verifier exiting 0 or 2 where it should; the
  throwaway keys shredded. The founder's release command, at the end: `powershell -File
  sites\deploy\updates.ps1 -Target public -Online -Release <folder> -IAmTheFounder` (the first time with
  `-TrustedRoot <root.json>`). **online_sign.py runs only through that staging or the 6-hour timer, never by hand on
  the live folder.** The server's copies of online_sign.py and dn_release.py are the lab's from commit 1a495ff on
  (consistent snapshots: online_sign.py writes the numbered N.targets.json and N.snapshot.json itself, refusing a
  numbered file with other bytes).
- **Tests (before the day; NEW: tools\release\test_kit.py):**
  - CE1 the kit, run end to end with test passphrases into temporary folders standing for the sticks: its root.json
    is taken by tufclient.exe and by dn_update.py with a release signed by its targets key.
  - CE2 a route out (a test switch stands for it): refused at step 1.
  - CE3 a kit file changed: refused at step 1.
  - CE4 the online signer's re-sign on the test repository (timestamp v+1, snapshot v+1): both clients take it, and the
    next client check asks for the new timestamp.

## 3c3. The release-day script, completed (round 571, 28 Nov 2026; decision 248 (b); written before its code)
*Decision 248 (b), the manager under decision 246: the network's keys are made on release day by a ceremony script built
now, offline, with the founder; the private keys only on his own media; the programs carry the public keys; until then a
statement is taken only from a key given by hand. 3c2's kit (make-kit.ps1, kit\ceremony.ps1 and ceremony.bat, test_kit.py
CE1-CE4) is that script; this section closes what it left, so that every user of the keys has what it needs on the day.*
- **The keys and their users (none new):** root1-root3 (root.json, 2 of 3), targets (the release key of 3d and 5b), snapshot
  and timestamp (the online signer's, 3c2, made on the server before the day). Their users: E.1b's manifests and every
  release file are targets signed by the targets key (3b, fetch-spec 8); G.3's minimum-version statement (5b) is signed by
  the targets key, which every program takes from release-keys.txt or its built-in list (3d, UT-I5); G.14 (d)'s layout and
  G.21 (d)'s units layout ride in the release's model manifest (units-spec 8c's head entry carries the layout's text and its
  hash), itself a target: signed by the targets key with it. No other key is needed, so none is made.
- **Where a private key may go (CK-1, NEW):** only to a stick the founder names at its step, by its drive letter, and only
  when that drive is: a letter; not this computer's system drive (`%SystemDrive%`: a key on the offline computer's own disk
  would stay on a computer that may later go online); not the kit's own drive (3c2); of drive type 2 (removable) or 3 (a disk:
  a USB disk reports so), never 4 (network), 5 (CD), 6 (RAM) or 0-1 (unknown, no root); and empty of keys for a new key
  (3c2). Each refusal names its reason (`STOPPED: E: is this computer's system drive ...`); nothing is written. In the tests
  (DN_KIT_TEST_STICKS), a folder stands for each stick and is refused when it lies inside the kit. The rule is a pure function
  of (letter, type, system drive, kit drive), so the tests check it on made-up drives (DN_KIT_TEST_DRIVE_CASES, a test switch
  read only with DN_KIT_TEST_STICKS); reading a real drive's type (Win32_LogicalDisk) is named as untested here.
- **No passphrase from the environment (CK-2, NEW):** dn_release.py takes DN_RELEASE_PASS when it is set (the tests' way). On
  the day a stray DN_RELEASE_PASS would sign with a passphrase nobody typed and that sits in every child's environment: the
  ceremony's first check, before the route check, refuses to run when DN_RELEASE_PASS is set and DN_KIT_TEST_STICKS is not
  (`STOPPED: DN_RELEASE_PASS is set ...`). A passphrase is typed into getpass (no echo) and written nowhere; dn_release.py runs
  with `-I -B` (no user site, no bytecode); no step prints a private key, a seed or a passphrase.
- **What the programs carry (CK-3, NEW):** besides root-v1.json and release-keys.txt (3c2), the ceremony writes
  `public\FINGERPRINTS.txt` by NEW `dn_release.py fingerprints --root root.json --keys NAME=P.pub.json,... --out F`:
  - a first comment line; then `root <file> sha256 <64 hex> version <N> expires <ISO 8601> consistent <True|False>`;
  - one line a key in the order given, `key <name> keyid <64 hex> ed25519 <64 hex> roles <role,...>` (the TUF key id, the raw
    32-byte public key, the root's roles holding it);
  - last, `release-keys <hex>[,<hex>...]`: the targets keys, the same as release-keys.txt's lines and the exact value of the
    build define `MT_RELEASE_KEYS_BUILTIN` (3d).
  - Refused (exit 2, nothing written): a name that is not lower-case letters and digits, a name or a key given twice, a key
    that is not the root's, a root key not given, a key that is not ed25519 with 64 lower-case hex, an output that exists.
- **The programs' builds take them (CK-4, NEW):** tools\release\build-block.ps1 gains `-ReleaseKeys <release-keys.txt>`:
  its step block compiles mt-block with `/DMT_RELEASE_KEYS_BUILTIN=\"<hex>,...\"` (1 to 16 keys, each a line of 64
  lower-case hex, else a stop) and checks that mt-block.exe holds the first key's text; without it, the build is round 394's
  (the list empty: a statement only from the switch, as today). mt-node's release build (tools\mt-link\build-msvc.ps1) is the
  mt-node lane's: the same define from the same file (built in round 529: `-ReleaseKeys <release-keys.txt>`, the same checks, the
  count and the file's SHA-256 said; its test tools\mt-link\test\test_buildkeys.py: RK1 a build with two throwaway keys says
  "minver-keys: 2 from the built-in list", RK2 a build without them "0 from none"). The installer ships root-v1.json as `root.json` beside
  the engine (program-spec 42.1's first trust) and the engine writes release-keys.txt beside the programs after a verified
  refresh (3d): the program session's, unchanged.
- **The minimum-version statement from the stick (CK-5, NEW):** `mt-card minver make` reads a mt-id key file (a 64-hex seed or
  a protected form), never the targets key's encrypted PEM, so on the day the statement could only be signed by writing the
  targets key's seed into a plain file. NEW `dn_release.py minver --key targets.key --seq N --min PV --deadline UNIX
  [--issued UNIX] --out FILE` signs 5b's statement with the stick's key (its passphrase as every signing): "DNV1", the
  sequence (u64), the minimum (u32), the deadline (u64), the issued time (u64, now when not given), little-endian, then the
  Ed25519 signature over "DNILE-MINVER1" and those 32 bytes (RFC 8032, as mt-id.h's); written as 192 lower-case hex and a LF,
  the same bytes `mt-card minver make` writes for the same key and fields. Refused (exit 2, nothing written): a number out
  of its range, an output that exists (a statement is never written over), a key that is not Ed25519. It does not keep a
  held statement: MV-I2 (the minimum never goes down) is the devices' rule; the founder's paper keeps the last sequence.
- **Failure cases:** a stick refused by CK-1 (stopped, named, nothing written: put in the right stick, start again);
  DN_RELEASE_PASS set (stopped before the route check); fingerprints refused (stopped before the recovery sheet: the kit's
  public\ has root-v1.json and release-keys.txt but no FINGERPRINTS.txt, and the kit is not reused: 3c2's rule, a new kit);
  a minver refused (nothing written).
- **Invariants:** **CK-I1** every private key the ceremony makes is written only into `<stick>\deepnile-keys\` of a stick
  CK-1 accepted; **CK-I2** after the ceremony no file of the kit, of the ceremony's temporary folder or of its screen output
  holds any private key in any form (its 32 bytes raw, in hex of either case or in base64, its encrypted PEM's lines, the
  words PRIVATE KEY) or any passphrase (UTF-8 or UTF-16); **CK-I3** FINGERPRINTS.txt's keys are exactly root-v1.json's, and its
  release-keys line is release-keys.txt's; **CK-I4** a statement made by dn_release.py minver is byte for byte the one
  mt-card minver makes for the same key and fields, and is taken by `mt-card minver show` with the targets key only.
- **Tests (test_kit.py, throwaway keys and passphrases in a temporary folder outside the lab; never run with real keys):**
  - CE1 (changed): public\ also holds FINGERPRINTS.txt;
  - NEW CE5: FINGERPRINTS.txt against root-v1.json, the six pub.json files and release-keys.txt (CK-I3); a statement made with
    CE1's stick targets key by `dn_release.py minver` taken by `mt-card minver show` with the targets key, refused with root1's,
    byte for byte the statement `mt-card minver make` makes from the same key (its seed decrypted by the test, in the test's
    own folder) and fields (CK-I4); a second minver to the same file refused;
  - NEW CE6: after CE1's ceremony (its own TEMP folder), every file of the kit and of that TEMP folder and the ceremony's
    whole output searched for each of the four keys in every form CK-I2 names and for the passphrase: none found; each
    stick holds exactly its key and its public half; no key file anywhere in the test's folder but the four sticks and the
    online signer's stand-in (CK-I1);
  - NEW CE7: a stick folder inside the kit refused, no key made; DN_RELEASE_PASS set without the test switch: stopped at the
    first check, no key made (run with -NonInteractive); CK-1's rule on made-up drives (a removable stick and a disk taken, a
    lower-case letter taken; the system drive, the kit's drive, a network, a CD and an unknown type, and a letter of two
    characters each refused with its reason).
  - The build define (CK-4): cl given build-block.ps1's form of the define compiles a program whose MT_RELEASE_KEYS_BUILTIN is
    exactly the two keys' text (a check of the quoting; mt-block's own build with real keys comes on the day).

## 3d. The release key in the programs (05.9)
- **3d, the release key in the programs (5b's shortcut replaced):** the build script writes the targets key's public
  half from the root.json it ships with into the program (`MT_RELEASE_KEYS_BUILTIN`, a compile-time list of 32-byte
  hex); the updater, after a verified refresh, writes `<dir>\release-keys.txt` (the targets keys of the current
  root, one hex a line); mt-block and mt-node take a minimum-version statement signed by a key of that file, or, when
  it is absent, of the built-in list. `MT_BLOCK_RELEASE_KEY` and `MTL_RELEASE_KEY` stay as the lab's and tests'
  switches (named), taking precedence when set. A rotated targets key reaches old programs through the file; a stolen
  one can raise the minimum (a denial, seen in the log) but never lower it (MV-I2) and never install code (the root
  chain).
- **As built in mt-block (18 Nov: mt-block v2.41 (plan 05.9), llama.cpp-mt-r278b\mt-block-r05-9.exe;
  tools\mt-block\patches\r05-9-relkeys.py, r05-9-suite.py; its tests owed: UP4, N1, N2, N5).** MinVer holds the keys of
  one source, in this order: `MT_BLOCK_RELEASE_KEY` when set (only it: a malformed value gives no key, as before);
  else the release-keys file, `MT_BLOCK_RELEASE_KEYS=<path>` or, without it, `release-keys.txt` in the program's own
  folder (the updater's `--install` folder; on macOS the program's folder is not read here: the variable only, named);
  else the built-in list `MT_RELEASE_KEYS_BUILTIN` (a compile-time string, 64 hex a key by commas, the build script's
  /D from the root.json the release ships with: empty in every lab build, so the lab takes statements only from the
  switch, as before). The file: one key a line (commas and spaces also separate), at most 16; an entry that is not 64
  lower-case hex is skipped and counted; a file with no key counts as absent (the built-in list then). It is read again
  when its time changes, looked at once a minute at most (a rotated key reaches a running member without a restart).
  A statement is taken when one of the keys verifies it ("MINVER: a statement no release key signed (or a damaged one)
  was ignored (MV-I1)" otherwise). The logs: "MEMBER release keys: N from <source> (M entries not a key, skipped)" and
  the head's "MINVER release keys: ...". The selftest parses a list (two keys among two entries that are not keys) and
  reads a statement signed by its second key, refusing a third key's ("release keys ok"). mt-node's list is plan 02.5's
  LinkMinVer (the same order), not built here.
- **mt-node's list (mt-node v9.6l; release-profile-spec D14, its N1; round 384, specified before its code), mt-block's order
  and rules:** `MTL_RELEASE_KEY` when set and not empty, else `MT_BLOCK_RELEASE_KEY` (the lab's and the tests' one switch for
  the device's two programs, as before: when set, only it; a malformed value gives no key); else the release-keys file,
  `MTL_RELEASE_KEYS=<path>` (new, a lab's and tests' switch like mt-block's MT_BLOCK_RELEASE_KEYS; a release leaves it unset)
  or, without it, `release-keys.txt` in the program's own folder (the engine writes it beside the programs: program-spec 42.3;
  on macOS the folder is not read here, the variable only, named as mt-block's); else the built-in list
  `MT_RELEASE_KEYS_BUILTIN` (the same compile-time define as mt-block's, empty in every lab build). The file: one key a line
  (commas, spaces and tabs also separate), at most 16, an entry that is not 64 hex skipped and counted, a file with no key
  counted as absent (then the built-in list); read again when its time or size changes, looked at once a minute at most (a
  rotated key reaches a running node with no restart: the statement's file is read again every 60 s, 9c). A statement is
  taken when one of the keys verifies it; otherwise "MINVER: a statement the release key did not sign (or a damaged one) was
  ignored (MV-I1)" as before. The log: `MINVER release keys: N from <source> (M entries not a key, skipped)` at the start and
  at each change; the status gains a line `minver-keys: N from the switch|the file|the built-in list|none (M not a key)` (no
  path in it). Failure cases as mt-block's above; **UT-I5** holds for mt-node too. Tests: the selftest's line `release keys
  RL` (a list of two keys among two entries that are not keys, a statement signed by the second taken, a third key's refused,
  the switch first and alone, a file of no key read as absent); test_startrules.py's RK cases (a copy of the binary with a
  release-keys.txt beside it; `MTL_RELEASE_KEYS`; the switch first; a key rotated in the file taken by a running node).
  **As built and run (round 384, 26 Nov 2026; mt-node v9.6l, tools\mt-link\out\mt-node-v96l.exe, the second build (-Repro), sha256 6ffae67ef8bde23934de4450a90f72ac547bbf8b3455e9a96f120b65991a2d85):** `lmv_parse_keys` (mt-block's
  parse_keys), `lmv_keys_pick` (pure: the switch, the file, the built-in list, none), `lmv_keys_load`, `lmv_keys_fresh`,
  `lmv_own_dir` (GetModuleFileNameA under the UTF-8 manifest; /proc/self/exe elsewhere), `lmv_take` over every key of the list,
  the status's minver-keys line, the selftest's RL line. Found by test_startrules.py's RK6 on the first build (sr-run1c.txt: 0 of
  10 nodes took a rotated key): the statement's file was read again only by an up session's tick (Session::v8_tick returns before
  mv_tick while a session is not sealed), so a node with no partner up never read it again; the second build reads it from the
  main loop too, every 60 s whatever the sessions, and takes its statement again only when its bytes or the keys changed (a
  refused statement said once, not once a minute). On the second build RK1-RK6 pass (sr-run1d.txt; RK6 10 of 10, each 59.6-60.5 s
  after its start); v9.6k reads no file (sr-run2.txt: RK1 "key off").
- **Failure cases:** a target with a hash that differs (refused: F1); metadata past expiry (refused: U-R2, the device
  says "no fresh metadata: updates wait"); a root signed by one key (refused: threshold); release-keys.txt edited by
  hand (his own device, his own harm: only his program takes the edited keys); the built-in list empty (the lab:
  statements only from the switch, as today); the clock far behind (expiries checked late: 5b's named limit, kept).
- **Invariants:** UT-I1, UT-I2 (update-trust-spec 5); **UT-I5** no program takes a statement signed by a key that is not
  in release-keys.txt, the built-in list or the lab's switch; **UT-I6** no private key is ever written under the lab's tree
  (the tools refuse an output path inside the repository).

## 4. States of a device's update
```
CURRENT(N) --signed release for its cohort--> FETCHED --hashes ok--> STAGED --restart--> TRYING(N+1)
TRYING --selftest ok, 1 h without 3 crashes--> CURRENT(N+1)        TRYING --3 crashes / selftest failed--> ROLLED_BACK(N), reported
any --signed halt--> back to the halted release's predecessor
```
- **Exactly (plan 05's round 05.10; specified 17 Nov, not yet built):**
  - **The device's states:** CURRENT(N) -> (a verified targets.json names N+1, the device's cohort is in its stage, and
    the owner's choice allows) FETCHED (every file in the store, F1) -> STAGED (copied into `<dir>\releases\<N+1>\`,
    N kept) -> DRAINING (the runner lowers the member's places to 0 through the offer file: 05.2's T_NOTICE hands every
    session over; at most 120 s) -> TRYING(N+1) (the runner stops N, starts N+1, runs its selftest) -> CURRENT(N+1)
    after 1 h with fewer than 3 crashes; TRYING -> (3 crashes in 10 min, or the selftest failed) ROLLED_BACK(N): N
    started again, counter 1 of 05.8 raised, the log says why; any -> (a halt naming the running version) N-1 within the
    next refresh. The owner's choice: the offer file's NEW key `"updates": "auto" | "ask"` (default auto: ideas-backlog
    6.4); "ask" stops at STAGED and writes `<dir>\update-waiting.json` (version, deadline of its minver if any) for the
    program to show; the program's yes is the same file with `"yes": true`.
  - **Failure cases:** a power cut during STAGED or TRYING (the runner starts N if N+1 never passed its selftest: the
    state file says so); DRAINING with no head answering (the 120 s end: BYE, as 05.2); a device whose cohort never
    comes (stage 1.0 reaches it); a minver deadline before its cohort's stage (the release role must stage it first:
    `advance` refuses a minver deadline earlier than 48 h after stage 1.0, Q4); a halt of N with no N-1 kept (the device
    stops serving and says why: its owner reinstalls; named).
  - **Invariants:** UT-I3, UT-I4 (update-trust-spec 5); **UT-I7** an install never ends a session without its hand-over
    (S-03); **UT-I8** a device runs only a version whose targets are in the log it checked; **UT-I9** nothing is
    installed on a device whose owner chose "ask" without the program's yes.

## 4b. The lab, until then
The lab's PC builds and sends; nothing updates by itself. That is today's state and stays so until this spec is built. No device outside the lab runs auto-updates before it (the review's C4).

## 4c. Cohorts, stages and the halt (05.10)
- **Cohorts (U-R5):** u = the first 8 bytes of SHA-256("DNILE-COHORT1" | the device key) as an integer / 2^64; a device
  takes a release when u < its target's `stage`. Stages 0.01, 0.10, 1.0; each held at least 24 h.
- **Advancing a stage** (the founder signs; never automatic): `dn_release.py advance` prints, from 05.8's means, N's
  and N-1's crashes a device-hour, failed answers and mismatches a 1,000, the step p99; it proposes the next stage only
  if each is at most 1.1 x N-1's (the numbers his to change, Q4) and 24 h passed.
- **Advancing, exactly (18 Nov, open item B.47 (e); written before its code):** `advance --old T --stage S --out X
  --means F[,F...] --prev V [--ratio 1.1] [--hold-h 24] [--override REASON]`.
  - N is T's release (`custom.version`, MAJOR.MINOR.PATCH; anything else refused), V is N-1's; each becomes 05.8's u32
    (MAJOR x 10^6 + MINOR x 10^3 + PATCH).
  - The means: each F is a lab node's `D\means.json` (latency-observability-spec B4.1). Only `last` is read (a finished
    epoch), never `now`; a spoiled item or one with w <= 0 is skipped and counted. One swarm reported by several files
    counts once (the median of its files' estimates). The network's figure is the median across swarms: one hostile or
    broken swarm cannot move it alone (push-sum is not Byzantine-robust: B4.1).
  - The figures: counters 1 (crashes a device-hour), 2 (failed answers a 1,000), 3 (mismatches a 1,000). The step p99 is
    computed per swarm: buckets 4-19 (each the median across that swarm's files), normalised to sum 1; the p99 is the
    upper bound 2^(i+1) ms of the first bucket where the running sum reaches 0.99 (the last bucket: "over 32 s", which
    counts as 65,536 ms). The network's p99 is the median across swarms. Counter 20 (the devices) is printed, never judged.
  - The verdict: each of the four at most ratio x N-1's. The rule is strict: N-1 at 0 lets N only 0. A missing figure, for
    N or for N-1, fails. The hold: T's `custom.stage_since` (UTC, ISO 8601; `targets` and `advance` write it) at least
    hold-h hours ago; a T without it fails. S must be the stage right after T's (0.01, then 0.10, then 1.0).
  - A failed verdict: REFUSED, exit 2, no file written, every failed point named. `--override REASON` writes the stage
    anyway: the reason is printed and kept in every target's `custom.override` (the founder's decision, on the record;
    the signature is still his). The figures are printed in every case.
- **The halt (U-R7):** root.json's `custom.deepnile.halted` lists halted versions; a root needs 2 of 3 keys, so a halt
  does. Every device refreshes its metadata every 30 min (+/- 5 min of jitter): a halt reaches the online devices
  within the hour (UT-I4).
- **A model's new version (P47):** a model release's parts are new block identities (I17): a head never mixes them
  (WRONG_MODEL, as built); a member keeps serving the old until the new one's coverage (05.7's counts) reaches the
  old one's in its region, then the program offers to drop the old (the owner's choice).

## 4f. The install check (decision 131: a device runs our backends; written 18 Nov 21:15, before its code)
- `dn_update.py --check-install DIR` (with the usual --metadata-dir, --store; --mirror and --targets-url when online):
  at every program start and after every update. It takes the targets from a refresh, or, offline, from the local
  metadata verified against the local root (signatures checked, expiry not: the install's integrity, not freshness).
- (a) Every target of the release that lies in DIR: its SHA-256 against the signed one; a missing or different file is
  installed again from the store (ngclient's cached copy, downloaded when online and not cached), through a temporary
  name and a rename. (b) Every file in DIR that is a backend or llama library by its name (`ggml*.dll`, `llama*.dll`,
  and `libggml*`, `libllama*` with .so or .dylib) and is no target of the release: moved to DIR\aside\<UTC time>\,
  never deleted (the owner can look). Nothing else in DIR is touched (models, the offer, the logs).
- Exit 0: the install is the release's, nothing changed. 4: repaired (each change printed: INSTALLED again, MOVED
  aside). 2: could not verify or repair (no trusted metadata, a target not in the store offline, a move refused):
  nothing more changed, said; the runner keeps the member stopped.
- Invariant UT-I10: after exit 0 or 4, every backend and llama library in DIR is a signed target's bytes.

## 4d. The public log (05.10)
- **The public log (U-R3, RFC 9162's Merkle tree):** every targets.json version is a leaf (SHA-256(0x00 | its canonical
  bytes)); nodes SHA-256(0x01 | left | right); the signed tree head (size, root, time) rides in timestamp.json's
  custom field; the updater checks the consistency proof from the last head it kept to the new one (RFC 9162
  2.1.4) and keeps the new head; mt-node passes the heads it heard in the directory's gossip (03.7's GOSSIP, kind 9 "a
  tree head": 7 is the EXVF's; mt-node's side exactly below) into `heads-heard.txt` of the updater's folder; two heads of
  one size with different roots = a fork: updates stop (the device keeps running its version, the log says "two release
  logs seen: updates stopped").
- **The targets in the log, exactly (19 Nov 00:52, the audit's finding 4: UT-I1 and UT-I8 were not enforced):** the release
  appends the SIGNED targets.json's bytes (as the mirror serves them) to the log after signing it, then makes the
  timestamp with the log's head, then publishes `log/inclusion-<size>.json` (`dn_release.py log-inclusion --log L
  --targets T --out P`: {"index", "size", "proof"}, RFC 9162 2.1.3). The updater, after the consistency check: fetches
  that proof for the head's size and checks it against the trusted targets.json's own bytes and the head's root; a proof
  missing or wrong: `REFUSED: targets.json is not in the public log (UT-I8): updates stopped`, nothing installed. A
  timestamp with no log head after this device kept one: `REFUSED: the release log disappeared: updates stopped`. A
  device that never kept a head and gets none (a release made before the log): it goes on, saying `LOG: none (UT-I8 not
  met)`, unless `--require-log` (the program's production setting) refuses it. mt-node's side: the next point.
- **mt-node's side, exactly (19 Nov 2026, the audit's finding 4: UT-I1's "the log shows the theft"; specified before its
  code).** A head counts only when the release signed it: a head anyone could make would let one hostile device stop
  every update (dn_update.py stops at any line of heads-heard.txt with the head's size and another root). So the gossip
  carries the signed timestamp.json itself, and every node checks it before it keeps, passes on or writes anything.
  - **The folder:** NEW `--update-dir M`, the updater's `--metadata-dir` (dn_update.py reads `M\heads-heard.txt`
    there, lines 108-112): mt-node reads `M\root.json` (the device's trusted root: its timestamp role's ed25519 keys and
    threshold) and `M\timestamp.json` (the device's own head), each again within 2 s of a change of its time or size,
    and writes `M\heads-heard.txt`. Without `--update-dir`, or without a root it can read, mt-node keeps, passes on,
    speaks and writes no head (named: no check, no head).
  - **The check (a head is "checked"):** the timestamp.json bytes (at most 2,048) parse as JSON (objects, arrays,
    strings whose only escapes are `\"` and `\\`, integers, true, false, null; anything else, or depth over 16:
    refused); its `signed` re-encoded canonically (securesystemslib's: keys sorted, no whitespace, `"` and `\` escaped)
    carries valid ed25519 signatures (`signatures[].sig`, 128 hex) of at least the root's timestamp threshold of
    distinct keyids of its timestamp role; `signed._type` is "timestamp"; `signed.custom.deepnile.log` holds `size`, an
    integer >= 1, and `root`, 64 lower-case hex. Expiry is not checked (an expired signed head still proves what the
    release signed). A head that fails is never kept, passed on or written (a missed fork at worst, never a false one).
  - **The item (kind 9, `K_HEAD`, carried in pieces as an EXEV, 3 at most):** `"DNTH1"` | speaker (32: the device key)
    | t (u64 unix ms) | n (u16) | the timestamp.json's bytes (n <= 2,048) | sig (64) by the speaker over `"DNILE-HEAD1"`
    and every byte before it. A node takes one only when the speaker's signature and then the head check pass (DIR-I36's
    rule: nothing kept or passed on unchecked); by (speaker, t) as every item, 4 new a speaker an hour passed on (since v9.6z
    counted apart from the speaker's evidence, 8 heads a speaker kept: directory-spec 5b's "The signer's caps a kind"), kept 24
    hours (not the evidence's 90 days), at most 256 head items a swarm (the oldest head goes first; evidence never
    crowded out).
  - **Spoken:** the device's own checked head is offered to every core this node holds or observes when it changes, and
    again every 6 hours unless two other speakers' items of the same (size, root) came in those 6 hours (the swarm
    knows it already). A checked head heard in one swarm is offered as it is (the speaker's item, not signed again) to
    every other core within 2 s (64 waiting at most), so heads cross swarms.
  - **Kept and written:** one record a (size, root): at most 2 roots a size (a third is not kept: two already prove the
    fork, counted), at most 64 sizes (the largest kept); `M\heads-heard.txt` (NAME.tmp, then renamed) rewritten at each
    change: one line `SIZE ROOT` a record, sizes ascending, the size in decimal, the root 64 lower-case hex, LF (exactly
    what dn_update.py's two-token read takes). Two roots of one size: said once in the log ("two release logs seen:
    size N"), `forks=` in `dir status`'s NEW DIRHEADS line (`kept= sizes= forks= own= spoken= heard= refused= relayed=
    written=`).
  - **The one-shot:** `mt-node --check-head M FILE`: FILE checked against `M\root.json`: `HEAD SIZE ROOT` and exit 0, or
    `REFUSED: why` and exit 1 (the interop test with dn_release.py's own files).
  - **Failure cases:** a forged head (no release key) or one signed by a key not in the device's root: refused, counted;
    a replayed old signed head: kept as what it is (a smaller size; consistent heads are no alarm); a head signed under
    a newer root this device has not yet: refused (missed until its updater rotates; named); a flood of items: the
    speaker's 4 an hour and 256 a swarm; a speaker that lies about another's head: it cannot (the release's signature);
    the release key and the timestamp key stolen: two signed roots of one size reach the victims, which is the fork this
    point exists to show (UT-I1); a split view never gossiped across (a victim alone in its swarms): named, the limit of
    gossip.
  - **Invariant UT-I11:** heads-heard.txt holds only heads signed by the device's trusted root's timestamp threshold;
    nothing in the directory's gossip can stop an update without the release's own signature.
  - **Tests (written 19 Nov, NOT RUN: gathered for the end):** mt-node's selftest TH (in memory: a root and two
    timestamp.json texts made and signed in the test, canonical forms against hand-written ones; a missing signature,
    a key outside the role, the threshold of 2, an escape, a float, a damaged hex, size 0: refused; the item's speaker
    signature, a forged one refused; the table's 2 roots a size and 64 sizes; the file's lines); NEW
    tools\mt-link\test\test_heads.py (run_list's `heads`): HT1 dn_release.py's own root and timestamp with a log made in
    a temporary folder: `--check-head` says the size and root; HT2 a byte of the signed part changed, or a second
    timestamp signed by a key outside the root, one with no log: REFUSED; HT3 four nodes (test_dirnet.py's frame: each
    behind its own full-cone home, the fake DHT, one block held and wanted by each), `--update-dir` folders sharing that
    root, three holding a timestamp of log A and one of log B (size 3 each, two roots): within 90 s every node's
    heads-heard.txt holds both size-3 lines and its DIRHEADS says forks=1.
- **As built (19 Nov 2026, mt-node v9.5p; tools\mt-link\patches\v95p-heads.py):** mt-node.cpp's `thead::` (the strict
  JSON parse, the canonical form, `root_keys`, `head_check`, the item's make and read, its selftest), `--update-dir`,
  `dir_heads_tick` (the files, the own head spoken, the relays, heads-heard.txt), DIRHEADS, `--check-head`, the
  selftest's TH line; tools\mt-dir\mt-spread.h's `K_HEAD` (pieced, 3 pieces, kept 24 h, 256 a swarm, the host's
  `item_ok` before keeping); tools\mt-dir\dir-proto.h's `item_ok` hook (unset: no head taken, as in the emulator);
  tools\mt-link\test\test_heads.py HT1-HT3 and run_list's `heads`.

## 4e. Reproducible builds (05.10)
- **Reproducible builds (U-R4):** the build scripts compile with `/Brepro` and `/pathmap:<tree>=.` (MSVC) so two builds
  of a tag give the same bytes; the target's `builders` lists two builders' SHA-256 before the founder signs (who the
  second builder is: Q4; the lab's stand-in, two folders on this PC, is named as not independent).
- **Exactly, as built (18 Nov 2026, plan 05.10's flags):**
  - **The flags:** `cl ... /Brepro /experimental:deterministic /pathmap:<tree>=.` for every C and C++ source, `link ...
    /Brepro`; no `/Zi` and no `/DEBUG` (no PDB, so no PDB path: 05.10's trap), the C objects in a folder of their own
    and linked in name order. **Found while building it:** cl 19.44 ignores `/pathmap` without `/experimental:deterministic`
    (its warning D9007); with it, no warning. No source of these programs uses `__DATE__`, `__TIME__` or
    `__TIMESTAMP__` (searched 18 Nov; `/experimental:deterministic` warns on them if one comes).
  - **Where, each behind a switch or in a new script (a default build is unchanged):** mt-node:
    `tools\mt-link\build-msvc.ps1 -Name N -Repro` (objects in out\obj-msvc-repro); mt-card: NEW
    `tools\release\build-repro.ps1 -What mt-card -Name N` (tools\mt-dir\build.ps1's line copied: that folder was another
    helper's; output tools\release\out\); agg-sim: `tools\obs\build-agg-sim.ps1 -Repro`. The live setup\ scripts are not
    touched. **mt-block's** (its experiments\rNNN-build.ps1, the block helper's): the same three flags on its `cl` line and
    `/Brepro` after its `/link`; the llama.cpp fork's libraries it links (llama.lib, ggml*.lib, built by CMake) need
    `/Brepro /experimental:deterministic /pathmap` in CMAKE_C_FLAGS and CMAKE_CXX_FLAGS and `/Brepro` in the linker flags of
    their own build, or mt-block's bytes follow theirs (not done: named).
  - **The check (UD7):** NEW `tools\release\repro-check.ps1 [-Commit C]`: the commit's sources only (git archive) in two
    folders under %TEMP%, each built by the three scripts above; the SHA-256 of each pair compared (the .exe only); each
    mt-node's selftest read; `ALL SAME` and exit 0, else `DIFFERS` and exit 1.
  - **Measured while building (a build check, not UD7):** in one folder, two `-Repro` builds of each gave the same bytes:
    mt-node v9.5m b5041dde.., mt-card 47f1c609.., agg-sim 304a6e30.. (and mt-node's hash was the same before
    `/pathmap` worked: no build path is in it); each one's selftest ok. Two folders (UD7) wait for the commit.
  - **mt-block's flags (plan 05.10's mt-block half; specified 19 Nov 2026 before its code):** experiments\r03-3-build.ps1 (the
    script every rNNN-build.ps1 of mt-block calls) gains `-Repro`: its `cl` line then carries `/Brepro /experimental:deterministic
    /pathmap:<tree>=.` and `/DMT_BLOCK_REPRO=1`, its objects go to tools\mt-block\out\obj-repro (mt-block.cpp's, then
    monocypher.c's: linked in that order), and `/Brepro` follows `/link`; without `-Repro` its commands are the same as before (a
    default build is unchanged). The binary's selftest says which it is: `(plan 05.10): built with the reproducible flags:
    yes|no`. The fork's libraries it links (llama.lib, ggml*.lib) stay as built (not reproducible: named above). The check: two
    `-Repro` compiles of one source into two folders give the same bytes (a build check; UD7's two folders and commits stay
    repro-check.ps1's, which does not build mt-block yet: named). **As built (19 Nov 2026):** r03-3-build.ps1's `-Repro` (its
    BUILT.txt line says "and the reproducible flags (-Repro)"); mt-block v2.110 (plan 05.10), tools\mt-block\patches\
    r05-10m-repro.py (the selftest's line only), llama.cpp-mt-r278b\mt-block-r05-10m.exe by experiments\r05-10m-build.ps1 with
    `-Repro`, its selftest ok (`built with the reproducible flags: yes`). Measured (a build check): v2.110's source compiled twice
    with these flags in two scratch folders gave the same bytes (42baab85..; the absolute source path mapped by /pathmap), no
    warning. Not done (named): repro-check.ps1 building mt-block; the fork's libraries with the flags. (Done since round 575:
    repro-check.ps1 -Block, below in "ggml-cuda.dll reproducible"; the fork's libraries carry the flags since round 394.)
  - **Named:** the second builder is the founder's clean Windows machine (decision 110, Q25); two folders on this PC are
    not independent (one compiler, one machine); the Visual Studio version is part of what must match (the builders
    write it beside their hash: `cl` prints it).
- **The release build of mt-block and the fork's libraries (round 394; open item E.14 (b); decisions 118, 131, 227; specified
  27 Nov 2026 before its script, tools\release\build-block.ps1).** Until it no release build of mt-block existed: the lab's
  llama.cpp-mt-r278b mixes three builds, and every mt-block-rNNN.exe in it carries /DMT_BLOCK_WITH_FAKE (chain-spec m4).
  - **The llama.cpp source:** upstream ggml-org/llama.cpp at commit 8bed7cfb999cebc03d2cc5b78911026a8d57549a (the lab copy's
    base) and ONE patch file, `tools\release\llama\llama-8bed7cf-<round>.patch`: the copy's `git -c core.autocrlf=true diff
    --binary --no-color --no-ext-diff --no-renames 8bed7cf` (the lab's private patches, decision 118: never upstream), kept in
    the tree with its SHA-256 in `<patch>.sha256` (`<64 lower-case hex>  <file name>`, LF). A patch file is never rewritten:
    a change of the copy is a new patch under a new round's name. What `git diff` does not carry is not in the release: the
    copy's untracked files (on 27 Nov examples\expert-trace\, a lab tool, whose one line in examples\CMakeLists.txt is in
    the patch and harmless with the examples off; ggml\src\ggml-rpc\ggml-rpc.cpp.r51bak, a backup). Its making (`-Step
    patch`, the lab only) is checked: every file the patch touches, applied to 8bed7cf, equals the copy's work-tree file with
    CRLF read as LF.
  - **Never a working tree:** the build takes 8bed7cf by `git -c core.autocrlf=false archive` (the blobs' own bytes, whatever
    the builder's git settings) from a clone's object store (in the lab src\llama.cpp's, read only: never written), extracts
    it into the fixed folder, checks the patch's SHA-256 against its .sha256, runs `git apply --check`, then `git apply`.
    mt-block's sources are a commit's: `git -c core.autocrlf=false archive <commit>` (HEAD by default) of
    tools/mt-block/{mt-block.cpp, decoy.h, mt-id.h, mt-minver.h, mt-serve.h, mt-prompt.h, utf8.manifest},
    tools/mt-dir/mt-card.h and tools/crypto; never the work tree (another session may be editing it). The commit's id is in
    the build's list.
  - **The fixed folder `C:\dn-rel`** (short: every path under 260 characters): `src` (8bed7cf and the patch), `b-cpu` and
    `b-cuda` (the two CMake trees), `blk` (mt-block's commit files and its objects), `tmp` (TEMP and TMP of every step: nvcc
    writes its own intermediate files there). A build starts only where the folder does not exist (`-Step source` refuses
    one that does; a used one is moved aside to `C:\dn-rel-aside\<name>`, never deleted). Every builder uses this folder:
    nvcc has no /pathmap, so what it writes of a path is the same between builders only in the same folder.
  - **The tools, part of what must match (refused when another):** MSVC 14.44.35207 (cl 19.44.35227; Visual Studio 2022),
    CUDA 12.4.131 (the CUDA part only), CCCL v3.4.3 at commit 5fb1013e3c6f72877a2ebd30f54fe5158d64eec4 (the tag upstream's
    windows-cuda line names for CUDA 12.4; the lab's clone of 18 Nov, downloads\cccl-v3.4.3, given to CMake by
    FETCHCONTENT_SOURCE_DIR_CCCL). Written in the list, not refused: CMake and Ninja (Visual Studio's own: 3.31.6-msvc6,
    1.12.1) and git (archive and apply only): they choose no flag the binaries keep (NOT VERIFIED with another version).
    FETCHCONTENT_FULLY_DISCONNECTED ON in both trees: the build downloads nothing (RB-I6).
  - **The CPU part (b-cpu):** `cmake -G Ninja`, CMAKE_BUILD_TYPE Release, BUILD_SHARED_LIBS ON, GGML_BACKEND_DL ON,
    GGML_CPU_ALL_VARIANTS ON, GGML_NATIVE OFF, GGML_OPENMP ON (MSVC's own runtime, VCOMP140.DLL), GGML_CUDA OFF, GGML_RPC OFF,
    LLAMA_BUILD_COMMON, LLAMA_BUILD_TESTS, LLAMA_BUILD_EXAMPLES, LLAMA_BUILD_TOOLS, LLAMA_BUILD_SERVER and LLAMA_BUILD_APP OFF,
    LLAMA_CURL and LLAMA_OPENSSL OFF; targets ggml-base, ggml, llama and the CPU variants upstream's CMake makes with MSVC:
    x64, sse42, sandybridge, haswell, skylakex, cannonlake, cascadelake, icelake, alderlake (nine; under MSVC it leaves out
    ivybridge, piledriver, cooperlake, zen4 and sapphirerapids, so a processor of those kinds loads the best of the nine it
    can run, by ggml's own score).
  - **The CUDA part (b-cuda), a target of its own (decision 227):** the same generator and type, GGML_BACKEND_DL ON, GGML_CPU
    OFF, GGML_CUDA ON, GGML_NATIVE OFF, GGML_RPC OFF, the same LLAMA_* OFF, GGML_CUDA_CCCL_VERSION v3.4.3,
    CMAKE_CUDA_ARCHITECTURES `75-real;80-real;86-real;89-real;90-real`; target ggml-cuda only (its own ggml-base is built as
    its dependency and must be the CPU part's bytes: checked). **Compute 12.0 is not in it:** CUDA 12.4's nvcc knows
    compute_50 to compute_90 only (`nvcc --list-gpu-arch`, 27 Nov); sm_120 needs CUDA 12.8 or later (upstream's CMake adds
    120a-real only from 12.8). Proposed, for the founder (decision 227 names 12.0): (a) add `90-virtual`, compute_90's PTX,
    which the driver of a 12.0 card compiles at the first load and keeps in its cache (a slow first start, no Blackwell-only
    instructions, a larger file: measured when built), or (b) a CUDA 12.8 or later toolkit (a download: his yes first), which
    also changes the code of every other generation (another compiler): a round of its own. Decision 241 takes (b): "The
    CUDA part with CUDA 12.9" below. Until one is taken, a device
    whose card's compute capability is not one of the five must not be given the CUDA part (NOT VERIFIED what ggml-cuda does
    there; expected: "no kernel image" at the first kernel, ggml's abort).
  - **The flags (this section's, on the fork's libraries too):** CMAKE_C_FLAGS `/DWIN32 /D_WINDOWS /Brepro
    /experimental:deterministic /pathmap:C:\dn-rel=.` and CMAKE_CXX_FLAGS the same with `/EHsc` (CMake's defaults kept);
    CMAKE_SHARED_LINKER_FLAGS, CMAKE_MODULE_LINKER_FLAGS, CMAKE_EXE_LINKER_FLAGS and CMAKE_STATIC_LINKER_FLAGS
    `/machine:x64 /Brepro`; Release's own `/O2 /Ob2 /DNDEBUG`; no /Zi and no /DEBUG (no PDB, no PDB path). CUDA:
    CMAKE_CUDA_FLAGS `-D_WINDOWS -Xcompiler="/EHsc /Brepro /experimental:deterministic /pathmap:C:\dn-rel=."` (nvcc's host
    compile of the C++ it generates in TEMP, which is inside the folder). nvcc itself has no flag for its own paths and names
    (its device code's `__FILE__`, the names of its intermediate files): the fixed folder is its only answer, and what still
    differs is measured by the check and named with its cause.
  - **mt-block:** `cl /nologo /O2 /EHsc /std:c++17 /MD /W3 /utf-8 /bigobj /D_CRT_SECURE_NO_WARNINGS /D_WINSOCK_DEPRECATED_NO_WARNINGS
    /DMT_BLOCK_REPRO=1 /Brepro /experimental:deterministic /pathmap:C:\dn-rel=. /Fo<obj>\ /I src\include /I
    src\ggml\include /I src\src mt-block.cpp monocypher.c /Fe:mt-block.exe /link /Brepro /MANIFEST:EMBED
    /MANIFESTINPUT:utf8.manifest /MANIFESTUAC:NO llama.lib ggml.lib ggml-base.lib ws2_32.lib ntdll.lib`: r03-3-build.ps1's
    -Repro line without /DMT_BLOCK_WITH_FAKE, against the CPU part's import libraries. The release binary has no fake member
    (chain-spec m4): its selftest's plan 04.2 line says so, and the script checks it.
    /bigobj since round 670 (2 Dec 2026): with mt-draw.h and mt-figures.h (HS-O3) the object passes COFF's 65,536 sections
    (C1128, round 615); it changes the object file's format, not the code. With blst (round 579, after the mt-block lane's
    round 683; block-layer-spec 8n.2), when the source's mt-block files name MT_DRAW_BLST (mt-draw.h, since round 680): the source step takes
    tools\mt-block\blst from the commit; in the same hold as mt-block's cl and before it, blst's src\server.c by `cl /nologo /c
    /O2 /MD /W3 /Brepro /experimental:deterministic /pathmap:C:\dn-rel=.` and each build\win64\*-x86_64.asm by `ml64 /nologo /c
    /Cx` (as blst's own build.rs builds it for MSVC), every object linked beside, and `/DMT_DRAW_BLST` on mt-block.cpp; a source
    that names it without blst's folder or its assembly: stopped; one that does not name it (v2.146): the line as above.
    The source's files: from round 790 every file the commit's mt-block.cpp reaches by its quoted includes, followed from the
    commit ("The source's files and the data files in {bin}" below), beside the fixed ones.
  - **What it gives, in `tools\release\out\mt-block-<name>\` (the CPU set) and `...\mt-block-<name>-cuda\` (the CUDA
    set):** the CPU set: mt-block.exe, llama.dll, ggml.dll, ggml-base.dll, the nine ggml-cpu-<v>.dll, exam-share.txt (round
    579, program-spec 81.2: the commit's tools\release\exam-share.txt, head-serve's exam share, checked by the engine's rule
    at the collect, a text the engine would turn into "0" stopping the build; "0" until hs-o3-design's release share with
    SX27's CAL table; a commit without it: none, said), beacon.json and decoy-seed.txt (round 790: the commit's
    tools\release\beacon.json and tools\integrity\decoy-seed.txt, each checked at the collect by the commit's own code: "The
    source's files and the data files in {bin}" below), and Microsoft's runtime
    copied from Visual Studio's redist folder (Microsoft.VC143.CRT and Microsoft.VC143.OpenMP: VCOMP140.DLL, MSVCP140.DLL,
    VCRUNTIME140.DLL, VCRUNTIME140_1.DLL, those the set imports; Microsoft's Distributable Code); the CUDA set: ggml-cuda.dll
    and NVIDIA's cudart64_12.dll, cublas64_12.dll and cublasLt64_12.dll from CUDA 12.4's bin (nvcuda.dll is the driver's,
    never carried; NVIDIA's EULA read word for word in round 586, docs\cuda-redistribution.md: the three files are
    redistributable as part of our application, unmodified, for NVIDIA cards only, never under an open-source licence,
    with NVIDIA's two licence files and CCCL's carried beside them; its checks CR1-CR5).
    Each set's FILES.txt: one line a file (name, bytes, SHA-256, where it comes from), then the source's identity (8bed7cf, the
    patch's SHA-256, mt-block's commit) and the tools' versions.
  - **The check (UD8, `-Step compare`):** two builds of one source, each in the fixed folder (the first's folder moved aside
    before the second starts), give the same bytes for every file of both sets; a file that differs is named with its cause
    (its PE fields and sections compared: a time stamp, a GUID, a checksum, a path). Named: two builds on one PC are not two
    builders (one compiler, one machine; the second builder is the founder's clean machine, Q25, which fetches 8bed7cf from
    upstream itself: a download on that machine, its owner's).
  - **What it needs at run time (`-Step check`):** `dumpbin /dependents` of every file of both sets: every import is a file of
    its own set (the CUDA set's may be the CPU set's ggml-base.dll and ggml.dll), the system's (System32 of a clean Windows 10
    or 11: KERNEL32, ADVAPI32, WS2_32, ntdll, dxgi, psapi, pdh, the UCRT's api-ms-win-crt-*, and the like), or the driver's
    nvcuda.dll for the CUDA set; checked against E.14 (c)'s list. No file holds `ai-lab` or a `Users\` path: searched in
    the bytes.
  - **Invariants:** **RB-I1** the release's llama.cpp libraries come from 8bed7cf and the one named patch, nothing from a
    working tree; **RB-I2** no release mt-block carries the fake member, and its selftest says so; **RB-I3** mt-block's
    sources are a named commit's; **RB-I4** two builds of one source in the fixed folder give the same bytes, but for files
    named with their cause; **RB-I5** every import of a release file is in its set, the system's or the driver's; **RB-I6**
    the build downloads nothing; **RB-I7** it writes nothing outside C:\dn-rel, C:\dn-rel-aside and tools\release\out
    (src\llama.cpp, build-mt and the llama.cpp-mt* folders never) and never uses a card (CUDA_VISIBLE_DEVICES=-1 for every
    process it starts; nvcc only compiles); **RB-I8** no release file holds a path of the lab or the builder's user name.
  - **Failure cases:** the patch's SHA-256 not its .sha256's, or `git apply --check` refused: stop, nothing built; the fixed
    folder exists at `-Step source`: stop (move it aside first); MSVC, CUDA or CCCL not the named ones: stop; a configure log
    that names a download: stop; the CPU variants not MSVC's nine: stop; mt-block's commit not the named version: stop; an
    output folder that exists: stop (a new build gets a new name); free memory under the floor (5 GB by default) while a piece
    builds: that piece's ninja and its children killed, and calling the step again goes on where ninja stopped; the lab's CPU
    lock (`-Lock`) held by another: the step waits, looking every 30 s, and each piece takes and gives it back.
  - **Named, for the manager (not taken here):** (1) the CPU part's compiler (taken by decision 240: "The CPU part with
    clang" below): MSVC here (one compiler for every library,
    this section's flags as written, the compiler of the lab's build-mt) against clang 20.1.8 as upstream's own Windows
    release builds its CPU line (fourteen variants, the five above too; the lab's r278c of 18 Nov did it with
    tools\llvm-20.1.8); (2) compute 12.0 (above; taken by decision 241: "The CUDA part with CUDA
    12.9" below); (3) the kit takes the two sets (open item E.14 (a), (c)): make-kit.ps1 and
    dn_release.py are the program session's.
  - **As built (27 Nov 2026, round 394):** tools\release\build-block.ps1 (steps patch, source, cpu, cuda, cpu-cuda, block,
    collect -Set both|cpu|cuda, check, compare, aside); the patch file tools\release\llama\llama-8bed7cf-r394.patch, 515,818
    bytes, SHA-256 9820b6fe340e138cb512369fc9605604e5e0cd6de638cf598dfce9455f872db5 (29 files); mt-block from commit de1659d
    (v2.146). Build A (tools\release\out\mt-block-r394\ and ...-r394-cuda\; its folder kept as C:\dn-rel-aside\r394) and
    build B (...\mt-block-r394b\ and ...-r394b-cuda\; C:\dn-rel kept): every file the same bytes but ggml-cuda.dll
    (aca94262dc0a8fb4.. against cea62e9adc59a9b9..; 18,717 of its 668,610,560 bytes: .nv_fatb, .text, .pdata, .rdata and the
    time stamp /Brepro makes from the content). Of its 147 objects two differ, each for its own cause: ggml-cuda.cu.obj, by
    MSVC's lambda names in the host C++ nvcc generates (MSVC names a lambda by a hash that takes in the file, and that file is
    nvcc's temporary tmpxft_<process id>_... with a new name at each compile; /pathmap maps the folder, not that name), which
    then order the DLL's code; and fattn-tile-instance-dkq128-dv128.cu.obj, inside its sm_75 cubin only (its other four
    generations the same): the machine code nvcc made for compute 7.5 from one source differs. RB-I4 holds for the CPU set and
    the copied files; for ggml-cuda.dll it does not, its two causes named (D2 below). Proposed (not done): (a) the lambdas of
    ggml-cuda.cu's host code made named functions or functors in the copy's next patch (a source change: its own round), or
    nvcc made to give its host file a fixed name (none of nvcc 12.4's options read here does: NOT VERIFIED that none does); (b)
    the sm_75 code changes now and then, not at every compile (D2: two more compiles of the object gave A's sm_75 cubin, so
    three of four alike; ggml-cuda.cu.obj differed at all four): a builder compares a ggml-cuda.dll that differs by compiling
    the objects that differ again, and the cause (nvcc's ptxas or cicc, under load or not) is NVIDIA's to say: named.
    The CPU set: mt-block.exe 2,323,968 bytes (a8d2484f085a65c6377722a8d42c609c7e4b3374fb35b328bd493719ce831209), llama.dll
    3,421,696 (64e2fce5ab73d57c..), ggml.dll 60,416 (f063fee50a94d7ad..), ggml-base.dll 702,976 (a1e35e1463dbdd1a..), the nine
    ggml-cpu-<v>.dll 858,112 to 1,194,496 bytes each (9,758,208 in all), MSVCP140.DLL, VCRUNTIME140.DLL, VCRUNTIME140_1.DLL and
    VCOMP140.DLL (Microsoft's, 14.44.35112); 17,192,480 bytes for the 17 files. The CUDA set: ggml-cuda.dll 668,610,560 bytes
    (aca94262dc0a8fb4..), cudart64_12.dll, cublas64_12.dll and cublasLt64_12.dll (NVIDIA's, 574,138,880 together): about 1.24 GB,
    more than the lab's 612 MB ggml-cuda for every card (that one is mostly PTX: compute 5.0 to 9.0 virtual with 8.6 and 8.9
    real; this one is five generations' machine code and no PTX, and CUDA 12.4's nvcc has no -compress-mode). The run-time
    list (-Step check): mt-block.exe imports llama.dll, ggml.dll, ggml-base.dll, MSVCP140, VCRUNTIME140, VCRUNTIME140_1 and the
    system's (KERNEL32, ADVAPI32, WS2_32, dxgi, pdh, bcrypt, CRYPT32, the UCRT's api-ms-win-crt-*); ggml-base and every
    ggml-cpu-<v> import VCOMP140; ggml-cuda.dll imports ggml-base.dll, cudart64_12, cublas64_12, nvcuda.dll (the driver's) and
    the CPU set's MSVCP140 and VCRUNTIME140(_1); cublas64_12 imports cublasLt64_12: E.14 (c)'s list, with Microsoft's four named.
    No file holds "ai-lab", "dn-rel" or the user's name; cublas64_12.dll (NVIDIA's own build) holds "Microsoft Visual Studio".
  - **Found while building it (as built, beside the words above):** (1) ggml's own CMake makes the CPU variants dependencies of
    ggml.dll (GGML_BACKEND_DL), so the whole CPU part is one ninja call: 77 s at -j 6 on this PC; (2) nvcc's host flags are
    given as its comma list, `-Xcompiler=/EHsc,/Brepro,/experimental:deterministic,/pathmap:C:\dn-rel=.` (no quotes to pass),
    and LLAMA_BUILD_UI and LLAMA_CONNECT are off too; (3) ggml's commit reads "unknown" (no git above the folder), the same for
    every builder; (4) under MSVC upstream's CMake gives the icelake and cannonlake variants no GGML_AVX512_VBMI, so ggml's score
    ranks them with cascadelake and skylakex, and a processor with VBMI loads ggml-cpu-cascadelake.dll (seen on this PC's Ryzen 5
    7500F): upstream's, named; (5) the CUDA part, 147 objects, takes about 27 minutes at -j 6 (two holds of the CPU lock); its
    tree builds its own ggml-base.dll, the CPU set's bytes; (6) mt-block's compile (one cl process, 105-120 s) needs no lock;
    (7) a configure started by Start-Process -Wait waited 10 minutes for a compiler helper the configure left running: the script
    waits for cmake itself.
  - **The text (the quality rule, for the founder):** the release binary's texts differ from the lab binary's (mt-block-r393.exe
    in llama.cpp-mt-r278b) on the mini at word 6: "A home router acts like a gatekeeper..." against "...like a smart gate..."
    (results\manager-findings.md, round 394). The diagnostic: the release's own llama.dll, ggml-base.dll and ggml.dll with the
    lab's 5 Nov ggml-cpu-zen4.dll give the lab's text; with our MSVC haswell, icelake or cascadelake the release's. So the CPU
    backend moves it (MSVC on 8bed7cf with the copy's ggml-cpu.cpp against upstream's clang release build of 5 Nov with AVX-512
    BF16); which of the compiler or the source: owed (the copy's own clang build of 18 Nov, llama.cpp-mt-r278c's
    ggml-cpu-zen4.dll, would split them). The founder's: whether the release's CPU line stays MSVC (named (1) above) and whether
    this text is taken.
- **The CPU part with clang (round 411; decision 240; specified 27 Nov 2026 before the script's change).** Decision 240
  takes named proposal (1): the CPU line as upstream's own Windows release builds it, on one condition, its speed measured
  against the MSVC set first (the measure below); if clang is slower the founder is asked again and the MSVC line above
  stays. mt-block.exe and llama.dll stay MSVC's (the tree b-cpu and blk as above, unchanged) unless a measure says
  otherwise. The MSVC line above stays in the script as it is (`-Cpu msvc`, the default until the manager moves it).
  - **The tool, part of what must match (refused when another):** clang 20.1.8 (`clang --version`'s first line `clang
    version 20.1.8`, its target x86_64-pc-windows-msvc), the lab's tools\llvm-20.1.8 (no download: decision 240), with its
    own lld-link and llvm-ar; the headers and libraries are MSVC 14.44.35207's and the Windows SDK's (vcvars, as the MSVC
    line: one STL for both compilers). clang.exe's SHA-256 is written in the list. As upstream: `clang` and `clang++`, the
    GNU-style driver, through upstream's own cmake/x64-windows-llvm.cmake, never clang-cl: under clang-cl CMake sets MSVC
    and ggml's CMake takes its MSVC path (the nine variants, no zen4).
  - **The tree `b-clang`:** `cmake -G Ninja`, CMAKE_TOOLCHAIN_FILE `C:/dn-rel/src/cmake/x64-windows-llvm.cmake` (its
    `clang` found on PATH, so the LLVM folder is put first on PATH and the compiler CMake found is checked: its path is that
    folder's), CMAKE_BUILD_TYPE Release (CMake's `-O3 -DNDEBUG` for clang, as upstream's), BUILD_SHARED_LIBS ON,
    GGML_BACKEND_DL ON, GGML_CPU_ALL_VARIANTS ON, GGML_NATIVE OFF, GGML_OPENMP ON and GGML_OPENMP_FETCH ON (upstream's:
    LLVM's libomp), GGML_CUDA OFF, GGML_RPC OFF, the LLAMA_* above OFF and LLAMA_BUILD_BORINGSSL OFF,
    FETCHCONTENT_FULLY_DISCONNECTED ON; targets ggml-base, ggml and the fourteen variants ggml's CMake makes with clang: x64,
    sse42, sandybridge, ivybridge, piledriver, haswell, skylakex, cannonlake, cascadelake, icelake, cooperlake, zen4,
    alderlake, sapphirerapids (refused when another list).
  - **OpenMP without a fetch (RB-I6):** GGML_OPENMP_FETCH downloads LLVM's installer unless its three files are already in
    `b-clang\_deps\llvm-openmp-20.1.8-x64`, and its licence unless that file has ggml's pinned SHA-256: the script places
    the four before the configure. libomp.lib, libomp.dll and omp.h from tools\llvm-20.1.8 (libomp.dll SHA-256
    a12116ba72d1d6820407cf30be23da04ce79d6bb8a71a5ee71759c5a1faa6f1c, the 5 Nov upstream release's own; libomp.lib
    7fc644ff5c7ff8cc5ab69c1301371a1fb6f3c7a6bef25b82155c609527de956c; omp.h
    098fc2aa433072427dc68d8c289ca14fc871142e615e0064614419bb9bc15905: refused when another) and LICENSE.TXT, OpenMP's
    licence (ggml's own pin fdad1758a9e1f9d5a81e18879b3406772115edc92c24bfa36b70c654f325e8e4; in the lab read from
    llama.cpp-mt's LICENSE-LLVM-OpenMP, the 5 Nov release's copy, never written; another builder takes LLVM's tag
    llvmorg-20.1.8 openmp/LICENSE.TXT, a download on that machine). ggml's CMake copies the dll and the licence into bin
    as libomp.dll and LICENSE-LLVM-OpenMP.
  - **The flags:** CMAKE_C_FLAGS and CMAKE_CXX_FLAGS `-mno-incremental-linker-compatible -ffile-prefix-map=C:/dn-rel=.`
    (the first is what clang-cl's /Brepro means: no time stamp in an object; the second does /pathmap's work for
    `__FILE__`, the separators either way); CMAKE_SHARED_LINKER_FLAGS, CMAKE_MODULE_LINKER_FLAGS and CMAKE_EXE_LINKER_FLAGS
    `-Xlinker /Brepro` (CMake links through clang with `-fuse-ld=lld-link`); no -g (no PDB, no debug directory); llvm-ar
    writes no time stamp by default. clang is deterministic for one source without /experimental:deterministic's
    switch (no `__DATE__`, `__TIME__` or `__TIMESTAMP__` in the patched ggml\ and src\: searched, 27 Nov).
  - **The CPU set from round 411 (`-Cpu clang`):** mt-block.exe and llama.dll (MSVC's: blk and b-cpu), ggml-base.dll,
    ggml.dll and the fourteen ggml-cpu-<v>.dll (clang's: b-clang), libomp.dll and LICENSE-LLVM-OpenMP (LLVM's, as upstream's
    release carries them; the licence is a file of the set), and Microsoft's runtime those the set imports (VCOMP140.DLL no
    longer, unless a file imports it). b-cpu's own ggml-base.dll, ggml.dll and nine variants are still built (llama's link
    needs their import libraries) but are not in the set.
  - **Two compilers meet at ggml-base.dll and ggml.dll:** llama.dll and mt-block.exe, linked against b-cpu's import
    libraries, load clang's DLLs by name. They meet at ggml's C interface (GGML_API, extern "C") and the MSVC x64 ABI that
    clang's target keeps, with one STL (MSVC 14.44's headers in both). **RB-I9:** every name a release file imports from a
    DLL of its sets is among that DLL's exports (`dumpbin /imports` against `/exports`, -Step check), so a missing or
    renamed symbol is found at the build, not at a member's start. ggml-cuda.dll (MSVC's) meets clang's ggml-base.dll the
    same way (upstream's windows-cuda zip carries ggml-cuda.dll alone, beside its windows-cpu zip's clang ggml-base.dll):
    with `-Cpu clang` the CUDA tree's own ggml-base.dll is no longer the CPU set's bytes, and the check is RB-I9's.
  - **The measure (decision 240's condition):** the same mini (models\r260-35b-mini-k16-mtp.gguf) and a real member of
    its layers 25 on, on this PC's processor (a Ryzen 5 7500F: the clang set loads its zen4 variant, the MSVC set
    cascadelake), started ten times from each set's folder, the two interleaved (the order turned at every pass), under
    the lab's CPU lock, every process with CUDA_VISIBLE_DEVICES=-1, by NEW experiments\r411-speed.py; the figures the
    member prints at its start: its rows table's 1-row and 8-row times (block-layer-spec 5: a step of one word and of
    eight) and its own test's 512 rows. On each of the 1-row and the 512-row figures, clang is **slower** when the median
    of its ten is more than 2% above the MSVC set's, **faster** when more than 2% below, **the same** between; the count
    of passes where clang's figure is below MSVC's in the same pass is written beside. Decision 240's condition holds when
    neither figure is slower. Then the texts (decision 239: each binary its own reference): `test_own.py --only W2` from
    the clang set's folder, its reference text (ref-32-0) and its own head's text against the MSVC release's
    (results\r394\own-release-run1, "...a gatekeeper...") and the lab binary's (own-lab-run1, "...a smart gate..."):
    either of the two is decision 239's near tie; any other text is put to the founder before anything else.
  - **Failure cases:** clang not 20.1.8 or not the LLVM folder's (on PATH or as CMake found it); the variants not the
    fourteen; an OpenMP file not its pin; a configure log that names a download; an import name not among its DLL's
    exports (RB-I9); `-Cpu clang` collected without b-clang built: stop, nothing collected. clang slower by the measure:
    the script is not changed back, the set is not taken into the kit, and the founder is asked again (decision 240).
  - **As built (27 Nov 2026, round 411):** tools\release\build-block.ps1's -Cpu clang, steps clang and cpu-clang, collect -Cpu clang
    and check's RB-I9; the source round 394's (8bed7cf, llama-8bed7cf-r394.patch, mt-block de1659d, v2.146). Two builds,
    A (tools\release\out\mt-block-r411\, its folder kept as C:\dn-rel-aside\r411) and B (...-r411b\, C:\dn-rel-aside\r411b):
    every one of the 23 files the same bytes; mt-block.exe and llama.dll round 394's bytes (a8d2484f085a65c6..,
    64e2fce5ab73d57c..). The set: mt-block.exe, llama.dll, ggml.dll 87,040 bytes (c80b60df1e41de65..), ggml-base.dll 865,280
    (31962c03ded9a84d..), the fourteen ggml-cpu-<v>.dll 941,056 to 1,900,032 bytes (20,416,512 in all), libomp.dll 768,000
    (a12116ba..), LICENSE-LLVM-OpenMP 19,741 (fdad1758..), MSVCP140.DLL, VCRUNTIME140.DLL and VCRUNTIME140_1.DLL: 28,634,301
    bytes (the MSVC set 17,192,480 in 17 files). ggml-base and every variant import libomp.dll (KERNEL32 and PSAPI its own
    imports); RB-I5 and RB-I9 hold (1,888 names, each among its DLL's exports); no file holds "ai-lab", "dn-rel", the
    user's name or "Microsoft Visual Studio". The clang part builds in 55 s at -j 6. The selftest from the set's folder:
    102 lines, none WRONG, "here: CPU wipes". **The measure (results\r411\speed):** on this PC's Ryzen 5 7500F (the clang set
    loads zen4, the MSVC set cascadelake), ten interleaved starts each: the 1-row step 20.56 ms against 21.29 (-3.4%, clang
    faster in 6 of 10 passes), the own test's 512 rows 2,527.5 ms against 2,868 (-11.9%, 10 of 10): the rule's two figures,
    so by its letter the condition holds; but every step of 2 to 8 rows is slower with clang: +8.5%, +4.9%, +8.9%, +3.9%,
    +13.6%, +12.7%, +10.5% (faster in 0 to 3 passes of 10), and a member's step with the model's MTP guesses is about three
    rows (MT_BLOCK_MTP auto, k = 2). The lab binary's 5 Nov upstream clang zen4 showed the same shape in round 394. So
    clang is **not taken**: put to the founder again (decision 240), the script's default stays -Cpu msvc. Not separated:
    the variant's few-row kernels against LLVM's OpenMP runtime (clang's own cascadelake alone against MSVC's would split
    them). The own test's hash: clang zen4 bb8ea3dba464f6f1 (the 5 Nov zen4's), MSVC 2bdf5dd36ae3189d. **The texts:**
    W2 PASS against its own reference; its text the lab binary's ("...like a smart gate...") word for word, the MSVC
    release's the other (decision 239's near tie).
- **The CUDA part with CUDA 12.9 (round 412; decision 241; specified 27 Nov 2026 before the script's change).** Decision 241
  takes proposal (b) of "Compute 12.0 is not in it" above: the newest CUDA 12 that builds sm_120, so the CUDA set carries
  real code for NVIDIA's 50 series and nvcc's own compression. `-Cuda 12.9.2` (the default stays `12.4`, round 394's line,
  until the manager moves it).
  - **The toolkit, part of what must match (refused when another):** CUDA 12.9.2 (NVIDIA's manifest redistrib_12.9.2.json,
    54,261 bytes, SHA-256 236b051e6c7915a31ed9da369ea74ddb5b0fbf77eb1dffc10640e7ce6ed10257): nvcc 12.9.86 (`nvcc --version`:
    V12.9.86), cudart 12.9.79, cuBLAS and cuBLASLt 12.9.2.10, as NVIDIA's redistributable archives, never its installer:
    cuda_nvcc-windows-x86_64-12.9.86-archive.zip (126,917,884 bytes, SHA-256
    227b109663b5e57d2718bcabb24a4ba0d9d4e52d958e327dc476f7c28691be85), cuda_cudart-windows-x86_64-12.9.79-archive.zip
    (3,521,238, 179e9c43b0735ffe67207b3da556eb5a0c50f3047961882b7657d3b822d34ef8) and
    libcublas-windows-x86_64-12.9.2.10-archive.zip (549,731,131, 62782c354e1536118caab8fe5fd295ac5fd9076e4814aba0bdaf032fe2b833ae),
    the sums the manifest's, pinned in the script. In the lab they are in downloads\cuda-redist-12.9.2 (the founder's yes,
    decision 241; never committed); another builder fetches the same three from
    developer.download.nvidia.com/compute/cuda/redist/ and the same sums check them. In CUDA 12 nvcc's archive holds its crt
    headers and nvvm's cicc (they are split only from 13.0). Not taken: cuda_cccl (CCCL stays v3.4.3, the clone, as
    upstream's 12.4 and 13.4 lines both name it; nvcc reads its own include folder after CCCL::CCCL's), and what upstream's
    action installs beside that ggml-cuda includes nothing of (nvrtc, nvtx, profiler_api, nvprof, the Visual Studio
    integration: its #include lines searched, 27 Nov). A part the build proves it needs is pinned the same way first.
  - **Unpacked, not installed (`-Step toolkit`, after `-Step source`):** each archive checked (its size and SHA-256), then
    unpacked by the system's tar into C:\dn-rel\tmp and its one top folder's contents (bin, include, lib, nvvm and the like)
    merged into `C:\dn-rel\cuda`. Each archive's own LICENSE (NVIDIA's terms as that component carries them; cudart's is
    not the bytes of nvcc's and cuBLAS's, which are one) is kept as `LICENSE-<component>` (LICENSE-cuda_nvcc,
    LICENSE-cuda_cudart, LICENSE-libcublas); any other file two archives both hold is kept once when the bytes are the same,
    else the step stops. No installer, no admin, no change to the system's PATH or CUDA_PATH, no driver; the lab's CUDA 12.4 is not
    touched. The build's own processes run without the CUDA_PATH variables (so nothing of it reads the 12.4 folder they
    name), CMake is given CMAKE_CUDA_COMPILER `C:/dn-rel/cuda/bin/nvcc.exe` and CUDAToolkit_ROOT `C:/dn-rel/cuda`, and
    every CUDA path in the tree's cache is checked to be under C:/dn-rel/cuda. Nothing in the unpacked folder runs but nvcc
    and the parts nvcc starts itself (cudafe++, cicc, ptxas, fatbinary, nvlink). The toolkit lies in the fixed folder, the
    same path for every builder, and moves aside with its build.
  - **The architectures:** CMAKE_CUDA_ARCHITECTURES `75-real;80-real;86-real;89-real;90-real;120-real` (decision 227). ggml's
    CMake makes `120-real` its arch-specific `120a-real` (its own rule: 12X code runs on later 12.x cards, 12Xa does not, and
    Blackwell's FP4 tensor instructions need 12Xa), so compute 12.0's code is sm_120a: the RTX 50 series and the other 12.0
    cards run it; a 12.1 card (GB10) does not, and must not be given the set (a card outside the six). Checked in the tree:
    the CUDA objects' commands name `compute_120a`.
  - **The compression:** from CUDA 12.8 ggml's CMake gives nvcc `-compress-mode=size` (GGML_CUDA_COMPRESSION_MODE's default,
    upstream's): kept, and ggml-cuda.dll's size is written against round 394's 668,610,560 bytes.
  - **The rest as the CUDA part above:** MSVC 14.44.35207 as nvcc's host compiler, the same CMAKE_CUDA_FLAGS,
    GGML_CUDA_CCCL_VERSION v3.4.3, the same targets and pieces (each hold under about 30 minutes).
  - **The set:** ggml-cuda.dll, and cudart64_12.dll, cublas64_12.dll and cublasLt64_12.dll from C:\dn-rel\cuda\bin (12.9's,
    never CUDA_PATH's). The CPU set beside it is the one `-Cpu` names; with clang, RB-I9 checks ggml-cuda.dll's imports
    against the CPU set's ggml-base.dll.
  - **What a device's driver needs (NOT VERIFIED here: the card trains):** by NVIDIA's minor version compatibility, code
    built with a CUDA 12 toolkit that needs no PTX JIT (this set carries no PTX) runs on any CUDA 12 driver (on Windows
    527.41 or later); a 12.0 card's driver is of the 570 line or later anyway. The card run owed checks it on this PC's
    RTX 4060 (compute 8.9).
  - **The check (UD8):** two builds compared as above, and round 394's two causes looked for again by name: MSVC's lambda
    names in ggml-cuda.cu.obj's host code (nvcc's temporary file's name in the hash) and
    fattn-tile-instance-dkq128-dv128.cu.obj's sm_75 cubin.
  - **Owed after the towers' training (not before 28 Nov 12:45), on this PC's card:** a real member of the mini with the
    CUDA set beside the CPU set (its layers on the card), its own test, rows table and W2's texts (decision 239: each binary
    its own reference), no "no kernel image" in its log; the sm_120a code itself needs a 12.0 card (none in the lab).
  - **Failure cases:** an archive not of its size or SHA-256: stop, nothing unpacked; C:\dn-rel\cuda present at -Step
    toolkit, or two archives holding one path with different bytes: stop; nvcc not V12.9.86; a CUDA path in the tree's
    cache outside C:/dn-rel/cuda; no `compute_120a` in the tree's commands: stop.
  - **As built (27 Nov 2026, round 412):** tools\release\build-block.ps1's -Cuda 12.9.2, -CudaRedist and -Step toolkit (and
    -Step cpu-cuda's -Pre list; the lab's lock through lib\cpulock.py, the manager's fair queue); the three archives downloaded
    on 27 Nov into downloads\cuda-redist-12.9.2 (680,170,253 bytes, each the manifest's size and SHA-256), unpacked as 168 files
    (1,156,114,982 bytes in C:\dn-rel\cuda). The configure: "NVIDIA 12.9.86 with host compiler MSVC 19.44.35227.0",
    "Replacing 120-real ... with 120a-real", every object -compress-mode=size and compute_120a, no other toolkit in the cache;
    147 objects, 2,038 s of CUDA compiling at -j 6 in build A (three holds) and 1,786 s in build B (two). The CPU set
    -Cpu msvc (round 411's clang went back to the founder): round 394's bytes. Two builds, A (tools\release\out\
    mt-block-r412\ and ...-r412-cuda\, C:\dn-rel-aside\r412) and B (...-r412b\ and ...-r412b-cuda\, C:\dn-rel): every file
    the same bytes but ggml-cuda.dll, 129,741,824 bytes (785d6cbb16ac7814..) against 129,742,336 (293c77d123fd8b52..), 19.4% of
    round 394's 668,610,560 for six generations; with the compression one changed entry moves all after it (95,224,037 bytes
    differ). The CUDA set: ggml-cuda.dll and 12.9's cudart64_12.dll 583,680 (760c38928bbe5759..), cublas64_12.dll 102,518,272
    (52ce5ba0ec5327d3..), cublasLt64_12.dll 668,673,536 (71705a7cf0923f4a..): 901,517,312 bytes (round 394's 1,242,749,440). Of
    147 objects 6 differ: ggml-cuda.cu.obj by MSVC's lambda names (36; nvcc 12.9's host file is still
    tmpxft_<process id>_..._ggml-cuda.compute_120a.cudafe1.cpp), and five fattn-tile objects by one or two generations' machine
    code (dkq128-dv128 sm_75 and sm_90, dkq320-dv256 sm_75, dkq512-dv512, dkq64-dv64 and dkq96-dv96 sm_80; never sm_86, sm_89 or
    sm_120a): round 394's two causes, the second wider. RB-I5 and RB-I9 hold, against the MSVC ggml-base.dll and against round
    411's clang one (ggml-cuda.dll's 46 names from ggml-base among its exports); only cublas64_12.dll holds "Microsoft Visual
    Studio". **D3 (the first cause's fix, measured, not applied):** with nvcc's `-keep -keep-dir <a folder in C:\dn-rel>` its
    host file is <keep-dir>\ggml-cuda.compute_120a.cudafe1.cpp, and two compiles of ggml-cuda.cu.obj were the same bytes
    (1,777,500 bytes, 179b096c3d6890a9..); the keep folder holds every intermediate (about 70 MB for that object alone).
    Proposed: -keep -keep-dir C:/dn-rel/tmp/keep for ggml-cuda.cu (the copy's next patch) or for every object (CMAKE_CUDA_FLAGS),
    then two builds again; the second cause has no option found (ptxas or cicc's, NVIDIA's to say) and stays named. The CUDA
    set's runs on a card are owed (the towers trained on it).
  - **The libraries' own switches, audited (round 574, 28 Nov 2026; open item E.14 (k), D16; decided by the release lane under
    decision 246).** *What was read:* every source the release trees compile (C:\dn-rel\b-cpu's and b-cuda's build.ninja: 213
    files) and every local header they include (398 files in all), for each environment name read or written by getenv,
    _putenv_s, setenv or the CUDA backend's helpers (ggml_cuda_env_flag, _int, _set, ggml_cuda_ar_env_u64):
    experiments\r574-audit-switches.py, its listing results\r570-r579\r574\switches.txt. 39 upstream names (round 394's "37"
    counted the getenv calls of the whole source, other processors' and backends' among them, and not the helpers' names) and 67
    LLAMA_MT_* names of the patch (release-profile-spec 6 has their rows). *The rule that holds them all:* RP-I1 (a child's
    environment is the profile's base_env and its role's env, nothing else) keeps every one of them unset in the release, so each
    takes the default the release was built and measured with; none is given by the profile (D-K1 below).
    | Name | Read at (C:\dn-rel\src) | Its effect | The release |
    |---|---|---|---|
    | GGML_BACKEND_PATH | ggml/src/ggml-backend-reg.cpp:594 | after the search, loads any library at that path as a backend | **never** (decision 131's door; unset by RP-I1; a backend that cannot wipe makes a member refuse to serve, exit 7: zero-backends-design 10c) |
    | GGML_DISABLE_VULKAN | ggml-backend-reg.cpp:131 | skips Vulkan's registration | unset; no Vulkan library in the release: no effect |
    | GGML_NO_BACKTRACE, GGML_BACKTRACE_LLDB | ggml/src/ggml.c:159, 168; ggml.cpp:17 | on an abort, Linux and macOS fork and start gdb or lldb on the process for a backtrace; Windows does not | Windows: unset, no effect. Linux and macOS: proposed GGML_NO_BACKTRACE=1 in their profiles' base_env (D-K5: a crash must not start a debugger on a process that holds a stranger's rows) |
    | GGML_SCHED_DEBUG, GGML_SCHED_DEBUG_REALLOC | ggml-backend.cpp:2222, 2229 | the scheduler's splits printed | **never** (a log of the graph; unset) |
    | GGML_META_DEBUG | ggml-backend-meta.cpp:448 | the meta backend's debug prints | **never** (unset) |
    | GGML_CPU_DISABLE_FUSION | ggml-cpu/ggml-cpu.c:3954 | the CPU backend's op fusion off | unset (fusion on: the measured line; off changes rows: decision 103's rule) |
    | GGML_CPU_TILED_MM, GGML_CPU_TILED_MM_FORCE | ggml-cpu/tiled/tiled.cpp:577, 588 | the tiled matrix product on (default) or off; FORCE takes it always (upstream: test only) | unset (on where profitable, the measured line); FORCE never |
    | KMP_BLOCKTIME | ggml-cpu/ggml-cpu.c:3933-3939 | ggml sets it to 200 ms when unset (LLVM's libomp reads it; MSVC's VCOMP140 does not) | unset by the profile; with the MSVC CPU set no effect; with clang's libomp ggml's own 200 ms |
    | OMP_WAIT_POLICY | ggml-cpu/ggml-cpu.c:3928 (a comment: not read by ggml) | read by the OpenMP runtime itself | unset (the runtime's default), as OMP_NUM_THREADS and every OMP_* (the runtime's, kept unset by RP-I1) |
    | GGML_CUDA_DEVICES | ggml-cuda/ggml-cuda.cu:266 | uses only the first N cards | unset (all cards; a device told not to use its card is MT_BLOCK_CPU_ONLY's, decision 232) |
    | GGML_CUDA_ALLREDUCE, GGML_CUDA_AR_COPY_THRESHOLD, GGML_CUDA_AR_COPY_CHUNK_BYTES, GGML_CUDA_AR_BF16_THRESHOLD | ggml-cuda.cu:1609; allreduce.cu:423-435 | the reduction across several cards of one process (Windows: internal) | unset (a member's tensor split is not used: one card a process) |
    | GGML_CUDA_CUBLAS_COMPUTE_TYPE, GGML_CUDA_MMQ_PREC | ggml-cuda.cu:2121; mmq.cu:95 | cuBLAS's and MMQ's precision | unset (the defaults the texts were measured with; any other changes rows: decision 103) |
    | GGML_CUDA_DISABLE_GRAPHS, GGML_CUDA_GRAPH_CHUNK_SIZE, GGML_CUDA_GRAPH_OPT, GGML_CUDA_GRAPH_DEBUG | common.cuh:1298; ggml-cuda.cu:3350, 5609, 3236 | CUDA graphs (on), their chunk (512 nodes), a graph reordering (off), debug prints | unset (graphs on, as the lab measured; GRAPH_OPT off; DEBUG never) |
    | GGML_CUDA_PDL | common.cuh:1716 | programmatic dependent launch on cards that have it (on unless 0) | unset (on): upstream's default; its runs on a 9.0 or 12.0 card are owed with the CUDA set's |
    | GGML_CUDA_DISABLE_FUSION | ggml-cuda.cu:173 | the card's op fusion off | unset (on: the measured line) |
    | GGML_CUDA_ENABLE_UNIFIED_MEMORY | ggml-cuda.cu:158 | the card's buffers in unified memory, spilling to RAM unseen | **never** (the member's memory guard and its offer count the card's memory: a silent spill would make both wrong) |
    | GGML_CUDA_NO_PINNED | ggml-cuda.cu:163 | no pinned host buffers | unset (pinned, the measured line) |
    | GGML_CUDA_REGISTER_HOST | ggml-cuda.cu:168; set by the patch's src/llama-moe-cache.cpp:2576 | host buffers registered with the card; the patch's expert office sets it for its own process when that office is on | unset by the profile; the office is a lab switch (LLAMA_MT_OFFICE_*, T rows), off in the release, so never set there |
    | GGML_CUDA_P2P | ggml-cuda.cu:178 | peer copies between cards | unset (one card a process) |
    | GGML_OP_OFFLOAD_MIN_BATCH | ggml-cuda.cu:183 | the batch from which a CPU-held op is computed on the card (32) | unset (upstream's 32, the measured line; decision 232's whole-card leave is MT_BLOCK_CPU_ONLY's) |
    | LLAMA_ATTN_ROT_DISABLE, LLAMA_KV_ROWS_DISABLE, LLAMA_GRAPH_REUSE_DISABLE | src/llama-kv-cache.cpp:302; llama-context.cpp:455, 478 | the attention rotation, the KV rows, a graph's reuse, each off | unset (on: the texts' line; off changes rows or speed: decision 103) |
    | LLAMA_TRACE, LLAMA_BATCH_DEBUG, LLAMA_KV_CACHE_DEBUG, LLAMA_GRAPH_INPUT_DEBUG, LLAMA_GRAPH_RESULT_DEBUG, LLAMA_DSV4_COMPRESS_DEBUG | llama-model-loader.cpp:552; llama-batch.cpp:16; llama-kv-cache.cpp:374; llama-graph.h:112; llama-graph.cpp:1482, 1061; llama-kv-cache-dsv4.cpp:739 | the loader's tensor trace, the batches, the cache, a graph's inputs and results printed | **never**: the graph's inputs and results are a person's tokens and rows, which no log may hold (privacy-spec); unset by RP-I1 |
    - *Not switches but found in the same reading (D-K3, D-K4):* `ggml_backend_load_all()` (mt-block.cpp's `load`, every start
      without MT_BLOCK_CPU_ONLY) looks for `ggml-<backend>-*.dll` and `ggml-<backend>.dll` of fifteen backend names in the
      program's own folder **and in the current working directory**; the engine starts the profile's children with no working
      directory of their own (tools\engine\profile.inc's `start(cmd, "", ...)`: the engine's own), so a library that happens to lie
      in that folder is loaded. Decision 131's check makes a member refuse a backend that cannot wipe, so nothing is served on it
      silently, but the device then serves nothing. Decided: **D-K3** mt-block's release line loads its backends from its own
      folder only (`ggml_backend_load_all_from_path(<the folder of mt-block.exe>)` in place of `ggml_backend_load_all()`: the
      working directory leaves the search; GGML_BACKEND_PATH is still read after it and stays unset by RP-I1): the mt-block lane's
      file, owed there; **D-K4** the engine starts every profile child with `{bin}` as its working directory (the program
      session's: release-profile-spec 3.1's E1 row).
    - *NVIDIA's and Microsoft's own libraries* (cudart, cuBLAS, the driver, the C runtime) read their own variables
      (CUDA_VISIBLE_DEVICES, CUDA_LAUNCH_BLOCKING, CUDA_MODULE_LOADING, CUDA_CACHE_*, ...): not ggml's, not audited by name; RP-I1
      keeps them unset (the card's driver is the device's own).
    - *Decided (decision 246, the release lane):* **D-K1** no upstream switch is given by any profile: each default is the line the
      release's texts and speeds were measured on, or its feature is absent from the release; **D-K2** the ones marked never above
      are never set by a profile or a test of the release (a privacy or memory-guard hazard): proposed as section 6's X rows of
      release-profile-spec (the manager's file), so check_profile.py refuses them; **D-K5** Linux's and macOS's profiles give
      GGML_NO_BACKTRACE=1 (proposed: the profile's base_env is the program session's and the manager's).
    - *Invariant:* **RB-I10** every environment name the release's libraries read has a row here or in release-profile-spec 6,
      checked again by `experiments\r574-audit-switches.py --check-spec docs\update-trust-spec.md` at each new patch or
      upstream commit (a name with no row: listed, exit 1; its row before the release).
  - **ggml-cuda.dll reproducible (round 575, 28 Nov 2026; open items E.14 (g) and B.47 (f); decided by the release lane under
    decision 246; written before its code).** *Why:* two builds of one source gave every file the same bytes but ggml-cuda.dll
    (rounds 394 and 412), so a second builder could not confirm the CUDA set, the largest file the network ships (RB-I3 broken
    for it). Three causes were found (the third in rounds 576-578); all three are taken out in the release line:
    - *The first (MSVC's lambda names):* nvcc's host file is its temporary `tmpxft_<process id>_...cudafe1.cpp`, and MSVC names
      a lambda by a hash that takes in that file's name. With `-keep -keep-dir C:/dn-rel/tmp/keep` the host file is
      `<keep>\<stem>.compute_120a.cudafe1.cpp`, the same name at every compile (D3: two compiles of ggml-cuda.cu.obj the same
      bytes). build-block.ps1's NEW `-CudaKeep on` (the default) puts both options in CMAKE_CUDA_FLAGS, so every object has them;
      the keep folder is in the fixed folder, so its path is every builder's. The 147 objects' stems are distinct (checked in
      round 412's tree), so the objects compiled at once never share a kept file. The folder holds every intermediate of every
      object (162,686,983 bytes for one fattn-tile object of six generations, round 572's D4: some GB for the 147, the build
      says the figure); build-block.ps1 makes it before the configure, says its size after the build, and a NEW floor stops
      any heavy piece while C: has under `-FreeGB` (30) GB free (the lab's rule). It goes aside with its build folder.
    - *The second (cudafe++'s module id; found by round 572's D4, not ptxas's as rounds 394 and 412 guessed):* the preprocessed
      source is the same at every compile, but cudafe++ writes a module id for the translation unit,
      `_<hash>_<length>_<file name>_<hash>_<N>` with N a per-process number (the process id: 24016, 22272, 13628 in three
      compiles), and puts it into every internal-linkage name of the device code it hands to cicc; cicc's optimisation of the
      large fattn-tile kernels then gives other code now and then (sm_86's PTX in four forms out of five compiles, its cubin in
      two; other generations at other times). ptxas is not the cause: one PTX gives one cubin in every copy. The mend, nvcc's
      own: `-frandom-seed <seed>` ("will be used to replace random numbers used in generating symbol names and variable names
      ... to generate deterministically identical ptx and object files"; nvcc passes it to cudafe++ and to every cicc).
      build-block.ps1's NEW `-CudaSeed 0x444e494c` (the default; `''` leaves nvcc's own numbering) puts `-frandom-seed=<seed>`
      in CMAKE_CUDA_FLAGS. *One seed for every object, decided:* NVIDIA asks for a seed per file so that two translation units
      never share a module id; here each module id keeps its file's name and two hashes of it, so they stay distinct, and the
      objects are not device-linked to each other (no -rdc: each carries its own fatbin), so a shared internal name could not
      meet another anyway. build-block.ps1 checks it after the build: every object's module id in the keep folder, no two alike,
      else a stop. `-frandom-seed` is not passed to MSVC (nvcc passes it to GCC and Clang only). Neither mend changes what
      the code computes: the names of internal symbols and the host file's name only.
    - *The third (cicc's gap-filled loads; rounds 576-578, 2 Dec; decided by the release lane under decision 246):* with both
      mends, round 575's two builds still gave 4 of 888 PTX other bytes from one cicc input (two reached the cubin: fattn-tile
      dkq128-dv128 at sm_86 and dkq256-dv256 at sm_89; ptxas folded the other two back to one cubin). cicc alone on one input
      varies by itself, whatever the machine's load (round 576 on dkq128's sm_86: 3 forms in 10 runs one after the other, 3 in
      12 at once, about one run in five off the usual form), and under Windows' debug heap it gives a new form nearly every run
      (10 in 10): its choice follows the addresses of its own objects, which Windows places anew at every start, and no setting
      a builder has holds them still (the process mitigation policy that turns bottom-up ASLR off still leaves the heap at
      another low address at each start, and a copy of cicc.exe without DYNAMICBASE changed nothing). Every form but the usual
      one holds `.pragma "used_bytes_mask N"` lines, and every run without one gave the usual form (40 of 106 runs on dkq128,
      15 of 34 on dkq256): the varying choice is which chains of loads cicc fills out across a gap with a wider load whose
      unused bytes the mask names. The mend is cicc's own switch `vect-fill-gaps=false` ("Should Loads be introduced in gaps to
      enable vectorization"), given through nvcc as `-Xcicc=--Xopt,-vect-fill-gaps=false`: under the debug heap (84 runs, their heap at 84 addresses) it
      gave one form in all 18 runs of each of the four objects that varied, with no mask line, and each the mask-free form the
      builds had already made (round 578); the same through --Xllc and on the normal heap. Switches that did not take
      it out (round 577): disable-ldst-upsizing, disable-nvptx-load-store-vectorizer, the optimizer's memory-search limits.
      build-block.ps1's NEW `-CudaGaps off` (the default; `on` leaves NVIDIA's filling, for a comparison) puts it in
      CMAKE_CUDA_FLAGS; refuses a toolkit whose cicc.exe does not hold the switch's name (cicc goes on with exit 0, silently,
      after a switch it does not know: round 577's W arm); and counts the tree's CUDA commands: every object's carries it (one
      FLAGS line an object in build.ninja), else it stops. *What it changes, decided:* the objects whose loads cicc filled out
      the same way every time (62 of build B's 888 PTX: argsort, cumsum, the fattn-mma and fattn-tile objects at compute_120a, others) now
      load the bytes they use without the filled-in ones (45 of those PTX hold no mask line now, 17 fewer or as many: the masks of
      other passes, below), so their PTX and cubins differ from round 575's; the values loaded
      are the same (the filled bytes were never used), so no text can change; for the objects that varied, the mend gives the
      form the usual compile gave. The speed of those kernels on a card is not measured here (the card is the towers' and the
      night list's): owed, the CUDA set built with -CudaGaps off against one with on, the same text and a step time within the
      noise, else back to the manager. *Taken for every object, decided:* not only for the four that varied, because the cause
      is the filling's own order, and an object that did not vary in two builds is not shown never to vary. *The masks of other
      passes (round 579):* with the switch, 17 of a whole build's 888 PTX still hold used_bytes_mask lines (argsort compute_75 2,
      cumsum at four generations 1, top-k at six 2 or 3, mmq-instance-q6_k at six 130 each), made by another of NVIDIA's passes:
      the same bytes in round 575's two builds, and one form in 10 runs each under the debug heap (round 579's residue measure);
      not a cause. The first RB-I13 (no PTX with a mask line) stopped round 579's first compare on them and was rewritten; the
      build counts them after the CUDA part and writes the number down, never a stop.
    - *B.47 (f), the check:* NEW `repro-check.ps1 -Block -Name N -Commit X -Version 'mt-block v2.NNN' [-Cuda 12.9.2] [-Lock L
      -Who W] [-Piece 75] [-Jobs 6] -Log <folder>`: two release builds of mt-block and the fork's CMake libraries, one after the
      other in C:\dn-rel by build-block.ps1 (source, toolkit, cpu-cuda, block, collect, check; build A moved aside), then its
      compare: `REPRO <file> SAME <sha256>` or `DIFFERS` for every file of both sets, `ALL SAME` and exit 0 when all are. It
      stops at the first step that fails (named, with its log); C:\dn-rel present at its start: refused (a used folder is moved
      aside by hand first, never deleted). The lab's stand-in for two builders stays named (one machine; the founder's clean
      machine is the second builder, decision 110's Q25). Round 795 adds -Release, -ReleaseKeys and -Plan and names the commit
      once for both builds: "The release's real build in one call" below.
    - *Failure cases:* a CUDA tree configured before the mends (its commands lack them): stopped at the CUDA part, a new build
      folder; a tree whose commands hold a mend this call did not ask for: stopped; C: under the floor: stopped before the piece
      (the build goes on when called again); a build whose ggml-cuda.dll still differs: compare names each object's section
      that differs (experiments\r412-objdiff.py on the two trees), and the release waits for its cause. Round 579: a toolkit
      whose cicc.exe does not hold vect-fill-gaps with -CudaGaps off: stopped before the configure; a tree configured before
      round 579 (its commands lack the switch), one whose commands carry it for some objects only, or one holding it against
      -CudaGaps on: stopped at the CUDA part, the two counts named (a new build folder); PTX with mask lines after the build:
      counted and written down, the build goes on (the masks of other passes); -CudaKeep off: no PTX kept, the masks not counted.
    - *Invariants:* **RB-I11** the release line's CUDA objects are compiled with all three mends (build-block.ps1 refuses a
      tree without them); **RB-I12** two builds of one source by repro-check.ps1 -Block give every file of the CPU set and of the
      CUDA set the same bytes (RB-I3 now for ggml-cuda.dll too); **RB-I13** (round 579) every CUDA object's command of a release
      build carries -Xcicc=--Xopt,-vect-fill-gaps=false (build-block.ps1 counts them in the tree's build.ninja: as many as the
      objects, before any is built).
    - *Tests:* repro-check.ps1 -Block of the commit of the release lane's tree at round 575 (mt-block v2.146's source line as
      rounds 394 and 412: -Commit de1659d -Version 'mt-block v2.146', CUDA 12.9.2): ALL SAME, ggml-cuda.dll among them; the
      keep folder's size and the build's times written down; the set's runs on a card owed with round 412's (the night list:
      the card trains the towers until about 23:45). Round 579: the narrow proof first (experiments\r579-proof.ps1: the two
      objects that differed compiled ten times each through the release tree's own ninja, configured by build-block.ps1 -Step
      cuda-configure: every compile the same object bytes, no used_bytes_mask line in any of their PTX), then repro-check.ps1
      -Block once with the same source line: ALL SAME, ggml-cuda.dll among them; the refusal cases on the tree it leaves
      (experiments\r579-cases.ps1: -CudaGaps on against a tree with the switch, a cicc.exe without the switch's name, one
      object's command without it: each stopped, nothing built; the built tree: goes on, the counts written). Passed
      (round 579, 2 Dec): the narrow proof 10 compiles of each object the same; repro-check.ps1 -Block -Name r579c ALL SAME,
      21 files (the CPU set's 17 round 575's, NVIDIA's three, ggml-cuda.dll 0a2eba26.. in both builds and in the first
      compare's stopped build A); the four refusal cases pass. On the same tree, round 579's after-run
      (experiments\r579-after.ps1): the block step with the blst lines on a source without MT_DRAW_BLST gives the same
      mt-block.exe (a8d2484f..); the collect without an exam share (none in the set, said), with "0" (shipped, its FILES.txt
      line), with a letter (stopped) and with spaces and CR LF around a good text (shipped as its bytes); the blst branch
      itself waits for the release's commit (tests owed 253, open item E.14 (j)).
  - **The source's files and the data files in {bin} (round 790, 2 Dec 2026; open item E.14 (i) and (j); decided by the release
    lane under decision 246; specified before its code).** E.14 (j): the release's mt-block will be a commit of today's line
    (v2.194 at HEAD 18ea74c8), whose mt-block.cpp includes headers round 394's fixed list lacks (mt-draw.h, mt-figures.h,
    mt-wit.h and, through mt-draw.h, blst's bindings): a list kept by hand falls behind at the next header. E.14 (i): a member
    and head-serve read `{bin}/beacon.json` (MT_BLOCK_BEACON) and head-serve's exams read `{bin}/decoy-seed.txt`
    (MT_BLOCK_EXAM_SEED_FILE; hs-o3-design 11.4), and no release script shipped either.
    - **The source's files, followed from the commit:** -Step source takes three fixed names (mt-block.cpp, utf8.manifest,
      and tools\crypto, whose monocypher.c is compiled; round 394's six headers are no longer listed: the closure reaches
      them), then every file the commit's mt-block.cpp reaches by its quoted `#include` lines: each read from the commit (`git
      show <commit>:<path>`), its name resolved against the including file's folder, followed through every file it reaches
      (tools\mt-dir\mt-card.h, mt-id.h, tools\crypto\dn-sign.h, blst's bindings\blst.h and blst_aux.h). A name the commit
      does not hold there is llama.cpp's when one of the release source's include folders (src\include, src\ggml\include,
      src\src) holds it; else it is written down as not followed (a `__has_include` branch the release line does not take,
      as mt-id.h's flat-package "dn-sign.h" and mt-card.h's "mt-id.h"). Every quoted include is read, under any `#if`: the
      closure is a superset of what the compile opens, and the compile judges the rest (a file it needs and lacks: C1083,
      the build stops). Nothing comes from the working tree. SOURCE.txt lists every file taken with how it was reached.
      decoy-shape.h is not taken: it is decoy_gen's (round 616), and no mt-block file includes it.
    - **The data files in {bin}, beside exam-share.txt:** `beacon.json` from the commit's tools\release\beacon.json (NEW in
      round 790: the bytes of results\r670-r699\beacon-quicknet.json, 627 bytes, SHA-256 b1e9a1ec16375b8d.., hs-o3-design
      2.5's file: drand quicknet with appendix A.1's hash and key, its four relays, k 30, grid 10; a record under results\ is
      never a source of what ships: the release's inputs live in tools\release beside profile.json and exam-share.txt), and
      `decoy-seed.txt` from the commit's tools\integrity\decoy-seed.txt (integrity-spec 9.2's public seed, 8,204 bytes at HEAD,
      SHA-256 0080ad21115f093c..). Each is taken by -Step source when the commit holds it and put in the CPU set by -Step
      collect after bin-check takes it; a commit without it: the set carries none, said (MT_BLOCK_BEACON then names a file not
      there: no beacon, form W only, and check_profile refuses such a release outside the lab: INV-13). A file bin-check
      refuses stops the build, as a bad exam-share.txt does (the half-made set left, named). Both ship unsigned here: the
      release's signature (its targets, signed with the founder's keys at the ceremony, 3c) is what covers every file of {bin};
      FILES.txt says so on their lines.
    - **bin-check (NEW tools\release\bin-check.cpp: part of the build line, as build-block.ps1 is; never shipped):** -Step
      block builds it in its hold from this file and the commit's tools\mt-block headers (`/I <the source's tools\mt-block>`),
      with blst's objects and /DMT_DRAW_BLST when the source names MT_DRAW_BLST, into C:\dn-rel\blk\chk\bin-check.exe.
      `bin-check what` names the checks the source allows: seed always (decoy.h, since round 282); share and beacon when the
      commit holds mt-wit.h (v2.185 on). One line out: "ok: ..." with exit 0, or "refused: <why>" with exit 1.
      - share <file>: the engine's rule (program-spec 81.2: ASCII spaces, tabs and line ends dropped at both ends, then 1 to
        600 characters of digits, ':' and ','), then head-serve's own grammar (mtdraw::parse_share, as wit_setup parses
        MT_BLOCK_EXAM_SHARE): a text head-serve would refuse ("EXAM share refused": no exams, silently) stops the build; "0"
        ships as no exams.
      - beacon <file> [<unix seconds>]: read as wit_cfg reads MT_BLOCK_BEACON (mtdraw::read_file, 64 KiB at most) and taken
        by mtwit::cfg_of without the test switch (a test chain refused: DRW-I6; quicknet only in a build with blst); every
        non-test chain's key through blst's five key checks in bls_why's order (its length, its encoding, infinity, in G2,
        canonical: hs-o3-design 2.5's start check), driven by 48 zero bytes as the signature, which must then fail at its
        encoding (7) and nowhere else; a chain of quicknet's hash (52db9ba7..) verifies appendix A.1's round 42 with the
        file's own key and DST (so the key is drand's, not only a point of G2); and one chain's window holds the given
        time, the build's clock by default (else every draw would be form W from the first day).
      - seed <file>: DecoySeed::load as head-serve's exam reads MT_BLOCK_EXAM_SEED_FILE; every `{slot}` of every template
        and every clause value is one of decoy_fill's own kinds (num:A-B with B >= A, year, pct, money, code:N with N 6 to 12)
        or a kind with values in its language, and no `{` or `[` is left open (else a turn shows the slot's name: an exam a
        member can tell); each language's space at least 10^12 turns (decoy_space_log10, integrity-spec 9.2, test_decoy's
        X5e); 1,000 turns of seed 20261116 none a seed line (E3) and none holding `{`, `}`, `[` or `]` (X5a's rule).
    - **The build checks what it built:** with blst, -Step block also builds the commit's tools\mt-block\test\blst_check.cpp
      (taken by -Step source with blst) against the very blst objects linked into mt-block.exe, and runs `blst_check sx5`:
      any line holding the word WRONG in capitals (a check's mark of failure) or an exit other than 0 stops the build (its
      lines in logs\sx5.txt). -Step check runs the CPU set's mt-block.exe `selftest` from the set's own folder (the working
      folder C:\dn-rel\tmp\selftest, every MT_BLOCK_* and LLAMA_MT_* variable removed from its environment, the card
      hidden): exit 0, no line holding the word WRONG in capitals (a line's own lower-case "wrong", as in "wrong key" or "a
      wrong cut", is no failure: round 791), the `selftest (HS-O3)` line present when the source holds mt-draw.h, and the
      set's files the same names, sizes and bytes after it; its lines in logs\selftest-<name>.txt.
    - *Failure cases:* a quoted include the commit lacks and llama's folders lack: written down, the build goes on (the
      compile judges it); the commit unreadable by git show: stopped at the source step; beacon.json in a commit whose
      mt-block has no mt-wit.h (it reads no beacon file): stopped at the collect; bin-check missing at a collect that has a
      file to check (a block step of an older script): stopped, "-Step block builds it"; bin-check refusing a file: stopped,
      its line named; blst_check missing from a source naming MT_DRAW_BLST: stopped at the block step; SX5 or the selftest
      failing, or the selftest leaving a file in the set: stopped, its log named.
    - *Invariants:* **RB-I14** every file of the release's mt-block source comes from the commit, and every file its
      mt-block.cpp reaches by a quoted include that the commit holds is in it (SOURCE.txt lists them); **RB-I15** every data
      file in the CPU set was taken by the commit's own reading of it (bin-check, built from the commit's headers) before it
      was copied; **RB-I16** a release mt-block with blst is collected only after the commit's SX5 passed on the objects
      linked into it; **RB-I17** a set is checked only after its own mt-block.exe's selftest passed in that folder and left
      it unchanged.
    - *Tests:* experiments\r790-cases.ps1 on the tree a trial build of HEAD's commit leaves (round 791; tests owed 253): the
      closure's list against the commit's own includes; the block step's SX5 and the check step's selftest; the collect with
      the commit's files and with planted bad ones (a beacon with a test chain, one with a key changed in one byte, one with a
      key not in G2, one whose only chain retired before now, a seed with a slot no value fills, a seed with an unclosed `{`,
      a share head-serve refuses), each stopped by its own line, and the good ones shipped with their FILES.txt lines. A key
      on the curve outside G2 had no file until round 772's vector (tools\mt-block\test\vectors\g2-outside-subgroup.json: a
      twist point of x = (2, 0) outside the subgroup; round 791's key with a digit changed was refused at its encoding, not
      there): round 794 (experiments\r794-bincheck.ps1, tests owed 273) built bin-check as the block step builds it, with
      blst, from HEAD 7eeffbbb's files: `bin-check beacon <the vector>` exit 1 with "refused: the chain g2-outside-subgroup's
      key: the key not in G2 (blst; hs-o3-design 2.5)", the commit's beacon.json taken by the same build, blst_check's SX5 19
      of 19 on the same objects.
    - *Named:* (1) mt-node reads the same file (--beacon) and is not checked here: v9.7s refuses quicknet without BLS
      (HS3.7's mt-node half, the mt-node lane's), so --beacon stays W in release-profile-spec 6; when the node has BLS the
      collect gains its reading too. (2) MT_BLOCK_EXAM_SEED_FILE stays W (MT_BLOCK_EXAM is 0 in the release); the seed
      ships now so the exams' release needs no other build. (3) The beacon's chains are pinned by this file and by appendix
      A.1 only: a successor chain (2.5's retired path) comes with a new file and its own vector, written beside A.1.
  - **The release's real build in one call (round 795, 2 Dec 2026; open item E.14 (j), tests owed 280; decided by the
    release lane under decision 246; specified before its code).** The release's mt-block and the fork's libraries are two
    builds of the chosen commit compared by repro-check.ps1 -Block. Before round 795 that call had three gaps: the ceremony's
    targets keys (CK-4, build-block.ps1 -ReleaseKeys) had no way into it, so the day's build would have been steps run by
    hand outside the compare; it gave each step -Commit as written, so a -Commit HEAD that moved during the builds' hour and
    three quarters (another session's commit) would have built two different sources; and it built a commit without the
    release's data files with no word (the collect says "none" in a log). Now:
    - **The commit, named once:** -Commit is resolved to its full 40-hex name before any step, and that name is given to
      every step of both builds. Its mt-block.cpp's MT_BLOCK_VERSION is read from the commit (git show) and must equal
      -Version or begin with it and a space (build-block.ps1's source step's rule, now before the first step); the three
      data files of {bin}, tools\release\beacon.json, tools\integrity\decoy-seed.txt and tools\release\exam-share.txt (all
      three since 823ef24d), are looked up in it (git ls-tree) and each said: `COMMIT holds <path>: yes|no`.
    - **-Release (the release's own call):** a commit without one of the three stops the call before any step (without
      -Release the "no" is said and the call goes on: the lab's compares of older commits, rounds 575 and 579, stay possible);
      after the compare, each of the three must have its line in the CPU set's FILES.txt.
    - **-ReleaseKeys <release-keys.txt>:** the ceremony's public file (3c3, CK-4), checked before any step as the block step
      checks it (1 to 16 lines, each 64 lower-case hex; else a stop), its count and SHA-256 said, its full path given to the
      block step of both builds (the same file: two builds of one mt-block.exe). Without it the build is a trial of the
      release line (mt-block takes a statement only from the switch, as every lab build), said with -Release.
    - **-Patch <the llama patch> (round 796):** the fork's patch on llama.cpp 8bed7cf that both builds' source step applies
      (build-block.ps1's -Patch; default tools\release\llama\llama-8bed7cf-r394.patch, build-block.ps1's own default: the
      two move together), checked before any step: the file present and its .sha256 equal to it (else a stop, as the source
      step would); `PATCH <name> <sha256>: the commit's own: yes|no`, yes when its git blob is the commit's
      tools\release\llama\<its name> (the bytes built are the bytes the commit names); `PATCH D26 (...): open` when its
      llama_mt_apply_settings_file reads `<model>.mt` with no LLAMA_MT_SETTINGS_FILE gate, `closed (a lab switch's)` when the
      gate is there, `no read` when the read is gone (release-profile-spec D26, route (a): round 502's
      tools\mt-block\patches\r502-llama-unapplied.py; a text check: the gate's own proof is r502's load test). Its full
      path is given to the source step of both builds (the same file). With -Release a patch that is not the commit's own,
      or whose D26 line says open, stops the call before any step.
    - **-Plan:** the same checks, then every build-block.ps1 call of both builds and the compare written out, one line each
      (`PLAN <side> <step>: powershell ...`, the user's folder masked), and `PLAN: nothing built, nothing written`, exit 0; no
      step runs, no lock is taken, no folder is made (not -Log, not C:\dn-rel, not tools\release\out); C:\dn-rel present is
      said, not a stop. -Log is not needed with -Plan.
    - **After the compare:** `DATA <file> <bytes> <sha256>` for each of the three as the CPU set's FILES.txt names it, or
      `DATA <file> none`; with -Release a none ends the call `NOT A RELEASE SET`, exit 1, whatever the compare said.
    - **The outside check (round 853, 3 Dec 2026; open item G.36 (c), program-spec 85.5; hs-o3-design 8.3 and 11.4, INV-13,
      decision 224; decided by the release lane under decision 246; specified before its code, round 854):** a release set
      runs on devices outside the lab, so head-serve must be given an exam share that is on and a beacon file (program-spec
      85's C13, `check_profile.py --outside`). With -Release, repro-check.ps1 runs the checker twice, each time on the
      commit's own profile, spec and sources: `python tools\release\check_profile.py --rev <the full name> --profile <the
      commit's tools/release/profile.json> --spec <the commit's docs/release-profile-spec.md> --outside [--set <folder>]`.
      The two files are the commit's blobs written byte for byte to %TEMP%\dn-outside-<process>-<n>.json and .md and removed
      before the call goes on, in every case: the work tree's profile and spec may hold another session's change the commit
      does not (the checker reads --profile and --spec from files, never at --rev: release-profile-spec 8).
      - *The checker:* the work tree's tools\release\check_profile.py (its own folder gives it the lab's root: it cannot run
        from a copy), said as `OUTSIDE check_profile.py <sha256>: the commit's own: yes|no` (yes when its bytes are the
        commit's blob, as the llama patch's own line); one that is not the commit's own stops a -Release call: the verdict is
        the commit's own checker's (RB-I18's one commit). It runs under -Python (default `python`, the one on PATH; a second
        builder's machine may name `py` or a full path).
      - *Before any step:* after the llama patch's lines and before C:\dn-rel's, the check with the commit's tools/release as
        the set (no --set: the files build-block.ps1's collect will copy into the CPU set; exam-share.txt and beacon.json are
        both there). Each line the checker writes is said with `OUTSIDE ` before it; anything but a pass (exit 0, its `PASS:`
        line, no `MISS` line) stops the call before any step: `STOP: -Release, and check_profile.py --outside on the commit:
        <why> (RB-I21)`, the why naming the checks that missed (C13 among them) or what kept the checker from a verdict. A
        commit whose exam-share.txt is "0" (today's, until hs-o3-design's release share with SX27's CAL table, G.36 (e)) stops
        in seconds, not after 1 h 45 min of builds.
      - *-Plan with -Release:* the same check, and the same stop (exit 1, no PLAN line). Chosen over "said, and the plan goes
        on": the check judges the commit (its profile, its sources, its data files), which nothing between the plan and the
        call changes, so a plan that ended 0 would promise a call that stops at once; -Plan's exit 0 means the call would
        start its first step (RB-I22), as every other check before it already does (the version, the data files, the keys,
        the llama patch). C:\dn-rel present stays said, not a stop: it is this PC's state, which the runner changes before
        the call.
      - *After the compare (with -Release):* the DATA lines as before, then the set's own checks on the CPU set's folder
        (tools\release\out\mt-block-<Name>, the folder the DATA lines read): (1) its FILES.txt names the commit (`# mt-block:
        commit <the full name>`, build-block.ps1's collect line); (2) each of the three data files in the folder has its
        FILES.txt line's bytes and SHA-256 (the DATA lines then say what C13 read); (3) the checker with `--set <the folder>`;
        (4) the CUDA set beside it (`<folder>-cuda`) holds no file of the CPU set's names, FILES.txt aside (each set's record
        of itself; where the kit puts it is E.14 (i)'s). Any failure ends the call `NOT A RELEASE SET: <every reason>`, exit 1,
        the checker's lines shown; with all four and an ALL SAME compare: `RELEASE SET: <folder> (commit <the full name>)`,
        exit 0. Without -Release: the DATA lines only, as before.
      - *Why --set is given the CPU set's folder alone:* `{bin}` on a device is the CPU set, and on a device whose NVIDIA card
        is one of the six capabilities the CPU set and the CUDA set together (release-profile-spec 4.7: both go in `{bin}`).
        C13 reads exam-share.txt and beacon.json, which the CPU set alone carries (the CUDA set is ggml-cuda.dll and NVIDIA's
        three files). The CUDA folder given to --set would miss for want of files it is not meant to carry, a wrong question;
        the CPU folder's verdict is the NVIDIA device's exactly when no CUDA file replaces a CPU file in `{bin}`, which (4)
        checks. No CUDA set beside the folder is said, not a miss (whether both sets were built is the compare's).
      - *-CheckSet <the CPU set's folder> -Commit X [-Python P] (a call of its own):* the four after-the-compare checks alone,
        on a set already built, with the DATA lines: `SET OK: <folder> (commit <the full name>)`, exit 0, or `NOT A RELEASE
        SET: <every reason>`, exit 1. The release's last step (the kit and its signature, E.14 (i)) runs it on the folder it
        signs, so a set moved or changed after its build is judged where it is signed (program-spec 85.5); it is also how the
        end check is tested without a build. It never makes a set a release set by itself: it judges again a set that a
        -Release call made and judged. X not a commit, or -CheckSet with -Block: a STOP, exit 1.
      - *Named:* the call does not run the checker's own --selftest: the own-ness rule pins the checker the commit holds,
        whose 31 cases are run when it changes (P74). The checker judges the profile as the engine will use it; the files'
        signature is the ceremony's (3c3), after this check.
    - **The call (the night list; tests owed 280; the day's build is the same call with -ReleaseKeys and a new -Name, after
      the ceremony):** first `python tools\release\check_profile.py --rev X` (PASS with 0 misses: the profile the kit carries
      names X's mt-block and mt-node), then `powershell -NoProfile -ExecutionPolicy Bypass -File tools\release\repro-check.ps1
      -Block -Release -Plan -Name rNNN -Commit X -Version 'mt-block v2.NNN' -Cuda 12.9.2 -Lock "$env:TEMP\deepnile-lab-cpu.lock"
      -Who 'release rNNN' -Piece 75 -Jobs 6 -Patch tools\release\llama\llama-8bed7cf-rNNN.patch` (its lines read), then the
      same without -Plan and with `-Log <a results folder>`.
      It needs: C:\dn-rel absent; C: with 30 GB free at each heavy piece (-FreeGB; each build's keep folder is about 15 GB,
      build A's kept in C:\dn-rel-aside); CUDA 12.9.2's three archives in downloads\cuda-redist-12.9.2 and CCCL v3.4.3 in
      downloads\cccl-v3.4.3 (both there since rounds 412 and 394); no card (CUDA_VISIBLE_DEVICES=-1: nvcc only compiles);
      each heavy piece under the lab's CPU lock, about 1 h 45 min with the lock's queue (round 579: each build's holds about
      12, 23 and 2 minutes). It gives tools\release\out\mt-block-rNNN\ and mt-block-rNNN-cuda\ (and rNNNb's), ALL SAME over
      every file of both sets (with the three data files the CPU set holds 20 files, the CUDA set 4), the DATA lines, each
      build's SX5 and selftest in its logs; build B's tree stays in C:\dn-rel, moved aside after (`build-block.ps1 -Step
      aside -Name rNNNb`).
      Before it (round 796): D26 closed in the release's llama patch. Today's llama-8bed7cf-r394.patch says `PATCH D26:
      open` (llama.dll reads `<model>.mt` beside any model it loads and sets its LLAMA_MT_* lines past the profile), so a
      -Release call stops on it. First r502-llama-unapplied.py applied to src\llama.cpp with the lab's chat scripts' line
      (LLAMA_MT_SETTINGS_FILE=1, the manager's), the copy's llama.dll built and r502's load test passed (a .mt line not set
      without the switch, set with it); then `build-block.ps1 -Step patch -Patch tools\release\llama\llama-8bed7cf-rNNN.patch`
      (the copy's whole work tree against 8bed7cf, a new round's name, never over an old file) and the new patch with its
      .sha256 committed; that commit, or a later one, is the release's -Commit, and the call's -Patch names the new file.
      Done in rounds 798-799 (2 Dec, the release lane's helper): tools\release\llama\llama-8bed7cf-r798.patch, 516,078 bytes,
      SHA-256 0b48c35b.. (round 394's patch and round 502's four lines in src/llama.cpp, nothing else:
      experiments\r798-patch-compare.py), made after r502 was applied to src\llama.cpp, the chat scripts' line
      (tools\release\patches\r798-chat.py) and the load test of the copy's llama.dll (llama.cpp-mt-r798, 6 of 6). The call
      names it by -Patch; build-block.ps1's and repro-check.ps1's default stays the r394 patch (round 394's and round 579's
      builds are made again with it), so a -Release call without -Patch still stops at D26. The commit that holds it is
      dae65aae (3 Dec); `repro-check.ps1 -Block -Release -Plan ... -Patch tools\release\llama\llama-8bed7cf-r798.patch` on it
      passed (tests owed 281, the manager, 3 Dec 00:13, results\r790-r799\t281\plan.txt: `the commit's own: yes`, `D26 ...:
      closed (a lab switch's)`, 13 step lines and the compare), and round 852 made the same plan on HEAD cbcf9241 with
      -Version 'mt-block v2.205' (experiments\r852-plan.ps1, results\r850-r859\r852\: the same lines; without -Patch the
      r394 default stops at D26; -Version 'mt-block v2.201' stops at the version). Round 873 (3 Dec, the release lane's helper;
      decision 279 (4)) moved the release's patch to tools\release\llama\llama-8bed7cf-r913.patch, 527,367 bytes, SHA-256
      2d70d36b.. (r798's with round 913's six files and nothing else, experiments\r873-patch-compare.py; made by -Step patch
      from llama.cpp-mt-r913\src, the profile's mt-block sources naming it since then), so every call below names it by -Patch
      in place of the r798 patch, and experiments\r873-plan.ps1 makes round 852's plan with it on the commit that holds it (the
      step lines without -Release, the -Release call stopping at round 854's C13). Round 933 (3 Dec, the manager) moved it
      again, to tools\release\llama\llama-8bed7cf-r913b.patch, 538,313 bytes, SHA-256 b131cc50.. (r913's with round 913b's
      eleven files and nothing else, experiments\r933-patch-compare.py; made by -Step patch from llama.cpp-mt-r913b\src;
      mt-block v2.226 calls round 913b's llama_mt_nextn_for_next_context and llama_mt_context_buffers, which the r913 patch
      lacks), and experiments\r933-plan.ps1 makes the same plan with it. Left: the night's call (tests owed 280) on the
      release's chosen commit, its -Version that commit's mt-block and its -Patch the patch that commit's profile names (the
      r913b patch since round 933; this read "the r798 patch" until round 933), after `check_profile.py --rev` of that commit
      (PASS with 0 misses; round 850's profile against cbcf9241's sources does).
      Since round 854 (the outside check above) the -Release call runs `check_profile.py --outside` itself and stops at C13
      before any step while the commit's tools\release\exam-share.txt is "0", so tests owed 280 is split (decided under
      decision 246). Tonight its reproducibility half: the same call without -Release (the spec allows it: without -Release a
      data file's "no", the llama patch's own and D26 lines are said and the call goes on, and no check_profile.py runs), its
      -Plan first, then with -Log: ALL SAME over both sets (CPU 20 files, CUDA 4), the three DATA lines said, SX5 and the
      selftest in each build's log; then `repro-check.ps1 -CheckSet tools\release\out\mt-block-rNNN -Commit X` on the set it
      made, which must end `NOT A RELEASE SET` with exactly one reason, C13's miss of the share "0" (FILES.txt naming X, the
      data files as their lines and the CUDA set apart each holding on a real set). The -Release call itself (tests owed 286)
      waits for the commit that holds SX27's table; its two builds are that commit's own (a set built without -Release is
      never shipped as a release set: RB-I20 and RB-I21 judge only the -Release call's sets).
    - *Failure cases:* -Commit not a commit: stopped before any step; -Version not the commit's: stopped before any step;
      -Release and a data file the commit lacks: stopped before any step, the file named; a -ReleaseKeys file missing, with no
      key or more than 16, or a line not 64 lower-case hex: stopped before any step; C:\dn-rel present: stopped (with -Plan:
      said); a step that fails: stopped as before, its log named; -Release after the compare with a data file not in
      FILES.txt: NOT A RELEASE SET, exit 1. Round 796: a llama patch missing, or its .sha256 missing or not its SHA-256:
      stopped before any step; -Release and a patch that is not the commit's own, or whose D26 line says open: stopped
      before any step. Round 853 (the outside check), before any step with -Release (-Plan too) a STOP, after the compare and
      with -CheckSet `NOT A RELEASE SET`, each with its reason: tools\release\check_profile.py missing, or not the commit's own;
      the commit without tools/release/profile.json or docs/release-profile-spec.md; -Python not found; the checker's exit 2
      (an input it could not read: its `INPUT:` line said), never a pass; its exit 1 with `MISS` lines (the misses' checks
      named: C13 for a share "0", a share the grammar refuses, no exam-share.txt, no beacon or one that is not one JSON
      object); any other end (no `PASS:` or `FAIL:` line: a crash); after the compare and with -CheckSet also: FILES.txt
      naming no commit or another, a data file in the folder that is not its FILES.txt line (missing, other bytes), a CUDA
      file with a CPU set's name. The temporary files removed in every case. A file of the set that cannot be read is C13's
      miss, never an input error (program-spec 85.2).
    - *Invariants:* **RB-I18** the two builds of one compare build the same commit, named once by its full name, and are
      given the same -ReleaseKeys file or none and the same llama patch file (round 796); **RB-I19** -Plan starts no
      build-block.ps1 step, takes no lock and makes no folder; **RB-I20** with -Release no step starts unless the commit
      holds the three data files, its version is -Version's and the llama patch is the commit's own with its D26 line not
      open (round 796), and the call ends 0 only when the CPU set's FILES.txt names all three; **RB-I21** (round 853) with
      -Release no step starts unless the commit's own checker passes the commit's own profile, spec, sources and
      tools/release with --outside, and the call ends 0 only when, after an ALL SAME compare, the CPU set's folder passes it
      with --set, its FILES.txt names the commit, each data file in it is its FILES.txt line, and the CUDA set holds none of
      its names (program-spec 85's OUT-I1 for the set the release ships); **RB-I22** (round 853) -Plan with -Release ends 0
      only when every check the call makes before its first step passed (C:\dn-rel present aside: said), and its only writes
      are the two temporary files, removed before it goes on; without -Release no check_profile.py runs and the call is as
      before round 853.
    - *Tests:* round 795 (experiments\r795-plan.ps1, -Plan only, nothing built): on HEAD with -Release, the three files held
      and 13 step lines and the compare, every step given the commit's full name, the block lines with -Lock and without
      -ReleaseKeys; with a throwaway release-keys.txt of two keys (made in the test's folder, never a real key) both block
      lines carry its full path and no other line does; a keys file with an upper-case line, -Version not the commit's,
      -Release on 92267a2d (no beacon.json): each stopped before any step line; 92267a2d without -Release: its "no" said and
      the plan written; -Cuda 12.4: no toolkit line; no case made a folder. Round 796 (experiments\r796-plan.ps1, -Plan
      only): HEAD without -Release: the r394 patch `the commit's own: yes` and `D26: open`, exactly the two source lines
      carrying its full path; HEAD with -Release: stopped at D26 before any step line; a throwaway text holding the gate
      (made in the test's folder, built by nobody): `closed`, `the commit's own: no`, its path in both source lines, and
      with -Release stopped as not the commit's own; an exact copy of the r394 patch in another folder: the commit's own (by
      its bytes); a missing patch, a .sha256 that differs, none: each stopped; 92267a2d and -Cuda 12.4 as round 795; no
      case made a folder. The real call runs at night (tests owed 280), after D26's change. Round 854
      (experiments\r854-outside.ps1; no build, no lock: git reads, the checker, small files in its results folder): HEAD
      with -Release -Plan and the r798 patch: every line before the outside check as round 852's, the checker the commit's
      own, one `OUTSIDE MISS C13` line for the share "0", the STOP naming C13, no PLAN line; the same without -Release: no
      OUTSIDE line, the plan as round 852's; a commit whose checker is not the work tree's (252797c9, before P74): stopped as
      not the commit's own, the checker not run; -CheckSet on sets made in the test's folder with HEAD's name in their
      FILES.txt: a share 150:50:50:5000:1000 with HEAD's beacon.json and seed and a CUDA set of four other names: SET OK;
      the share "0": NOT A RELEASE SET, the C13 miss its only reason; a beacon that is not JSON: the same; a data file
      changed after its FILES.txt line, FILES.txt naming another commit, a data file's line missing, a CUDA file named
      exam-share.txt: each NOT A RELEASE SET with its own reason and C13 passing; -Python a file that does not exist, a
      stand-in that writes an `INPUT:` line and exits 2, one that exits 1 with no verdict line: each NOT A RELEASE SET with
      its own reason; a copy of repro-check.ps1 in a folder with no check_profile.py: the same; -CheckSet with -Block and
      with a -Commit that is not one: STOP; no temporary file left, no folder made outside the test's, the tree's
      tools\release files unchanged. Owed (tests owed 280's half, at night): -CheckSet on the real CPU set the half builds.

- **UT-I1:** with the release key stolen, but not 2 root keys, no device runs a release outside the published log. The log shows the theft.
- **UT-I2:** metadata older than its expiry is refused. An old release is never installed over a newer one.
  - *Enforced (19 Nov 00:50, the audit's findings 6 and 7, docs\audit-1119.md):* dn_update.py installs a target only when
    its version (MAJOR.MINOR.PATCH) is not older than the version the install folder's release-targets.json names for the
    same path (an older one: `REFUSED <path>: version X is older than the installed Y (UT-I2)`, nothing of it installed);
    the runner never stages a version older than its current one (`UPDATE refused: X is older than the current Y`). UT-I9:
    an "ask" device's yes names its version (update-waiting.json's "version" equal to the staged one and "yes" true);
    a yes for another version is no yes (the file rewritten for the new one, yes false), and a yes is used once (the
    runner rewrites it to false when DRAINING begins).
- **UT-I3:** a release that crashes at start reaches at most the first cohort's 1%. Every device of that cohort is back on N-1 within 10 min.
- **UT-I4:** a halt reaches 99% of online devices within an hour.

## 5b. The mandatory minimum version (decision 93, the founder, 16 Nov: "a new protocol update is mandatory for every user of the network"; round 288)
*The enforcing half, built before the updates themselves (sections 3-4): it needs one signed statement and two fields
in a greeting. How a device gets the new program is sections 3-4's; that it cannot take part without it is this one.*
- **The protocol version (pv):** one number for what a program speaks to the network (the link, the blocks, the
  directory together). It goes up only when an older program must not stay (a security hole, a change old programs
  cannot follow). It is 1 from round 288 on; a program that says none is 0. The card carries it (directory-spec 4a,
  field 15).
- **The statement:** "from the deadline on, the network's minimum is N".
  `"DNV1"` (4) | sequence (u64) | minimum pv (u32) | deadline (u64, unix seconds) | issued (u64) | signature (64):
  Ed25519 by the release key over "DNILE-MINVER1" and the 32 bytes before it. 96 bytes; numbers little-endian.
- **The release key:** its public half is fixed in the program. Today none is fixed (the founder has not made the
  network's keys yet: he holds them, section 3): a program takes no statement at all unless one is given to it
  (MT_BLOCK_RELEASE_KEY, the lab's and the tests' switch, named). One fixed key is a *shortcut*, named: section 3's
  chain (root, 2 of 3, then the release key) replaces it when the updates are built.
- **A device keeps the statement with the highest sequence it has checked** (MT_BLOCK_MINVER, a file beside its key).
  It takes a new one only if: the signature is the release key's; its sequence is higher; its minimum is not lower
  than the one held (the minimum never goes down: no way back to a version with a hole); its deadline is not later
  than the held one's when the minimum is the same (a deadline is never pushed away by an old statement played again:
  the sequence already forbids it; said for clarity).
- **How it spreads:** every sealed link session (link-security-spec 9c: the frame F_MINVER, v9.3f draft) and every greeting of the block layer carries the sender's pv and the statement it holds (HELLO and
  HELLO_OK: "pv", "minver"). Each side checks the other's statement and keeps it if it is newer. So a statement
  reaches a device at its first greeting with any device that has it; the founder gives it to one device and the
  network has it within the time devices take to talk (the directory's gossip will carry it too).
- **Before the deadline:** nothing is refused. A device below the minimum says in its log, once a start, "update
  before <the date>" (the app shows it; a device set to update by itself has done so already: section 4).
- **From the deadline on:** a device that holds the statement takes no session with a device below the minimum:
  - a member answers a join below it with ERROR(VERSION) and the statement itself in the error's text (the old
    device learns why, and from when); a probe is still answered (its HELLO_OK carries the statement);
  - a head does not use a member below it ("below the network's minimum: never used until it updates");
  - the device below the minimum is not stopped by its own program (the network never dictates what a member does on
    his own device): it is refused by the others, and says so in its log.
- **A security hole:** a deadline hours away, or already past: enforced at once by everyone the statement reaches.
- **What it does not do:** it does not install anything (sections 3-4); it does not prove a peer's pv (a device that
  lies about its version only meets the incompatibility itself; a member's pv is inside what it signs, I23); it
  cannot reach a device that talks to nobody.
- **Failure cases:** a statement signed by another key, cut, or not "DNV1": ignored, counted, the greeting goes on; an
  older sequence: ignored; a higher sequence with a lower minimum: refused, said in the log (a stolen key cannot
  lower the minimum); the device's clock far behind: it enforces late (named: a clock is the device's own; the
  directory's cards already refuse a clock 2 minutes off); the statement's file damaged: the device starts without
  one and takes it again from its first greeting; two devices that both lack the statement after the deadline: they
  work together until one of them hears it.
- **Invariants:** MV-I1 a statement the release key did not sign changes nothing; MV-I2 the minimum a device holds
  never goes down; MV-I3 from the deadline on, no session between a device that holds the statement and a device
  below its minimum; MV-I4 before the deadline nothing changes but the two fields; MV-I5 a greeting with a device that
  holds a newer statement leaves this device holding it.
- **Tests (the block suite, N1-N6; the statements made by the tool mt-card minver with a key of the test's own):**
  N1 a member that holds a statement gives it to a head, that head's next greeting gives it to another member (MV-I5),
  each keeps it in its file; N2 a statement signed by another key, and a cut one: ignored, the conversation whole
  (MV-I1); N3 after the deadline a member below the minimum is not used and the text is the reference's from the
  other member; a head below the minimum is refused by a member with ERROR(VERSION) and learns the statement
  (MV-I3); N4 before the deadline both are used, the old one's log says "update before" (MV-I4); N5 a higher sequence
  with a lower minimum is refused, the held one stays (MV-I2); N6 the tool: a statement made, shown, checked, a
  changed byte refused.

## 6. Model files and model releases (decision 85, 14 Nov)
- **Where the files come from:** a member fetches its share from the model's own source (Hugging Face): only its block's tensors, by HTTP range requests (GGUF's header gives each tensor's offset). The file is pinned by revision and hash.
- **The fallback:** when the source is down or slow, members that hold the block serve it. They hold it anyway to serve answers: no extra storage, no reward. Every tensor is checked against its hash before use.
- **A model release:**
  - a new model, or a changed one (a fine-tune), is a release like any other (sections 2-4). Its metadata names every tensor's hash, per block;
  - a member that holds a block fetches only the tensors whose hash changed. The rest stays;
  - a model release lists its parts' manifests (fetch-spec 6b: each part's ranges, its key section's hash and its
    tensors), signed with the release (plan 05's 05.6);
  - the staged rollout applies (U-R5). Old and new blocks are different block identities (I17), so a chain never mixes them;
  - the old release stays served until the new one's coverage reaches the old one's (the directory's coverage map). Only then do members drop the old.
- **Distribution among members as the main path** waits for a model of the network's own (decision 85).

## 7. Before code
- **The tests in an emulated swarm of 1,000 devices:**
  - a stolen release key;
  - a frozen timestamp;
  - a crashing release;
  - a halt;
  - two logs.
- **Then the code** (on a vetted TUF implementation, not ours, for the metadata checks), and a decision for the founder: who holds the 3 root keys.

## Note from the program's session (25 Nov 18:46)
The founder chose, for the installed program's own client (3b's "a vetted TUF client in its own language"): «(أ)
نكتبه بنفسنا»: the engine's own C++ TUF client, vetted by passing the TUF project's conformance suite (tuf-conformance),
mirroring tools\fetch\dn_update.py's behaviour. Its spec: docs\program-spec.md 42. Nothing of this file changes; the
program reads 3b to 5b as they are.
