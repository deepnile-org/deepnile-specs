# DeepNile: the specifications

How the DeepNile network works, written before its code. Each specification gives the states, the messages and their
bytes, every failure case and what happens in it, and the invariants that must always hold; the tests check those
cases and invariants again after every change. The code is in
[deepnile-network](https://github.com/deepnile-org/deepnile-network) and
[deepnile-program](https://github.com/deepnile-org/deepnile-program).

These are working documents, published as we write them. A section marked as a draft or as waiting is not built yet;
"as built" notes say where the code differs from the first text and why. The numbered decisions, rounds and open items
the texts cite are from our lab notes, which are not public yet.

## The link between devices

| Spec | What it covers |
|---|---|
| `link-spec.md` | the link itself: liveness, the two ends kept in step, flow control |
| `link-security-spec.md` | the link's encryption (Noise IK on Monocypher), keys and what an attacker can and cannot do |
| `link-path-spec.md` | how two devices find a path through home routers: tested, never guessed; relays when none exists |
| `link-pairing-spec.md` | how two devices learn each other's keys the first time |
| `link-pake-spec.md` | pairing by a short code (CPace) |
| `link-emulation-spec.md` | the emulation that runs whole networks of nodes, routers included, on one computer |

## Running a model across members

| Spec | What it covers |
|---|---|
| `block-layer-spec.md` | a model cut into blocks of layers, each served by a member; the head that chains them |
| `chain-spec.md` | chains of blocks on several members, rows passed member to member |
| `write-correct-spec.md` | writing and correcting: the guesser on the user's device and the network checking its guesses |
| `units-spec.md` | units and runs: what a device holds and what a chain uses |
| `capacity-spec.md` | capacity and admission: who gets served when the network is full |
| `tiers-fairness-spec.md` | speed tiers and a fair share of the work |
| `member-offer-spec.md` | how a member raises and lowers what its computer gives |
| `latency-observability-spec.md` | latency budgets, the ring of devices and what the network measures about itself |

## Finding members, trusting answers, keeping words private

| Spec | What it covers |
|---|---|
| `directory-spec.md` | the directory and identity: members' signed cards, how they meet and spread |
| `integrity-spec.md` | answers that cannot be trusted alone: hidden exams, outvotes and what a cheating member can achieve |
| `privacy-spec.md` | what a member sees of a user's words, and how little it keeps |

## Releases, updates and the device

| Spec | What it covers |
|---|---|
| `update-trust-spec.md` | how a device decides an update is genuine (TUF), reproducible builds |
| `release-profile-spec.md` | the release profile and the contract between the program and the network's programs |
| `fetch-spec.md` | releases and downloads that resume, every chunk verified |
| `runner-spec.md` | the runner that keeps a device's servers alive |

The program's own specifications (the engine, the window, the installer and problem reports) are in
[deepnile-program](https://github.com/deepnile-org/deepnile-program). Some texts here cite one more spec, on what the
network's economy asks of the protocol; it is not public yet.

## Licence

Apache License 2.0, copyright MT THEMES LTD: see `LICENSE`. The name DeepNile and its mark are not licensed.
Corrections and questions are welcome: see `CONTRIBUTING.md`; to report a security problem, `SECURITY.md`.

More: [deepnile.org](https://deepnile.org) (the open project) · [deepnile.net](https://deepnile.net) (the network) ·
[deepnile.com](https://deepnile.com) (the program)
