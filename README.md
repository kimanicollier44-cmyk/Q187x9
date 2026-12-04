# Q187x9

![cover](https://raw.githubusercontent.com/kimanicollier44-cmyk/Q187x9/main/assets/cover.png)

**Quantum187 ×9 — 87 quantum repos merged + 1596 more to create. 1683 divisions. One engine.**
*By Darion Kellar · GitHub: kimanicollier44-cmyk/Q187x9*

Q187x9 is Quantum187 times nine. It keeps Quantum187's registry of 187
divisions **exactly** — the 87 live quantum repos from
kimanicollier44-cmyk (57 quantum-named repos, 23 quantum physics labs,
7 quantum-adjacent repos) merged as live divisions, plus Quantum187's
100 planned divisions — then adds the **Q187x2 wave** (divisions
188–374), the **Q187x3 wave** (divisions 375–561), the **Q187x4 wave**
(divisions 562–748), the **Q187x5 wave** (divisions 749–935), the
**Q187x6 wave** (divisions 936–1122), the **Q187x7 wave**
(divisions 1123–1309), the **Q187x8 wave** (divisions 1310–1496)
and the **Q187x9 wave** (divisions 1497–1683), every added division
a planned repo to create.

**1683 divisions total: 87 merged + 1596 planned**, organised into
**14 thematic lanes**, every division with the same data shape, served
by one generic engine and routed O(1) by id, name, or codename
(`Q187-001` … `Q187-1683`).

Pure Python standard library. Zero dependencies. Offline and
deterministic. **No live quantum hardware, no live chain, no cloud or
model API is ever called.** Planned divisions are a registry of repos
TO CREATE — they are labelled `planned` everywhere and are never
claimed to exist yet.

---

## What is this about? — 🧰 Tech Stack Badges & Full Architecture Tech Stack

![Python](https://img.shields.io/badge/Python-3.12-3776AB?logo=python&logoColor=white)
![stdlib](https://img.shields.io/badge/stdlib-only-2ea44f)
![dependencies](https://img.shields.io/badge/dependencies-0-cb3837)
![tests](https://img.shields.io/badge/tests-66_passing-2ea44f)
![CHECKS](https://img.shields.io/badge/CHECKS-3440%2F3440-2ea44f)
![divisions](https://img.shields.io/badge/divisions-1683-7c3aed)
![merged](https://img.shields.io/badge/merged-87-0e7c61)
![planned](https://img.shields.io/badge/planned-1596-e07b39)
![lanes](https://img.shields.io/badge/lanes-14-4361ee)
![Docker](https://img.shields.io/badge/Docker-ready-2496ED?logo=docker&logoColor=white)
![offline](https://img.shields.io/badge/offline-deterministic-0e7c61)
![latency](https://img.shields.io/badge/latency-0.25_us_mean-blue)
![CI](https://github.com/kimanicollier44-cmyk/Q187x9/actions/workflows/ci.yml/badge.svg)
![Docker Publish](https://github.com/kimanicollier44-cmyk/Q187x9/actions/workflows/docker-publish.yml/badge.svg)

> **Workflow badges — honest status:** the last two badges above point
> at this repo's real GitHub Actions badge URLs
> (`actions/workflows/ci.yml/badge.svg` and
> `actions/workflows/docker-publish.yml/badge.svg`). They return
> **404 today** and will only light up after Darion pastes `ci.yml` and
> `docker-publish.yml` into `.github/workflows/` on
> kimanicollier44-cmyk/Q187x9 and they run for the first time — the
> GitHub App cannot write workflow files, so that paste is the owner's
> step, same as on Quantum187, Q187x2, Q187x3, Q187x4, Q187x5, Q187x6, Q187x7 and Q187x8. Every
> shields.io badge above was live-verified HTTP 200 on 2026-11-27
> (12/12).

### 💻 Core Programming Languages & Core Systems

- **Python 3.12** — the whole system is ONE file, `main.py`
  (2,673 lines), pure standard library: `argparse`, `hashlib`, `json`,
  `os`, `statistics`, `sys`, `time`. Nothing else.
- **One in-memory division registry** — 1683 `_div()` records with an
  identical key shape (`id, lane, name, codename, status, source_group,
  purpose, model_type, inputs, outputs, key_metric`, plus `focus`,
  `baseline`, `keywords`), built once at import.
- **One generic engine** — `division_model()` serves all 1683 divisions
  with the same deterministic sha256-seeded scoring; `lane_model()`
  aggregates any lane. No division gets a bespoke code path.
- **SIx Core layer** — Neural Core 5-state machine (IDLE / LISTENING /
  THINKING / RESPONDING / LEARNING, illegal transitions raise),
  sha256 hash-chained audit ledger, 14 HOLD gates (ported patterns from
  Darion's SIx project).
- **Council layer** — Gemini Argon 4 Extended Thinking DECIDER model
  (MAP → MODEL → STRESS → DECIDE, thinking tiers 2048 / 8192 / 32768,
  tighten-only, sha256 trace). Names-only, offline: the API key is
  presence-checked by name only (`GEMINI_API_KEY`), its value is never
  read into logic or output, and no live call is ever made.

### ⛓️ Web3 & Infrastructure

- **None — offline by design.** Q187x9 makes no chain calls, opens no
  RPC connection, holds no wallet, and moves no money. There is no
  `web3`, no Monad or Ethereum client, and no chain figure is claimed
  anywhere in this build.
- The only Web3-adjacent content is *inside the registry as division
  names* inherited from the quantum fleet — for example the
  crypto-security lane's QKD, post-quantum crypto and quantum
  blockchain divisions — and every one of them is a local deterministic
  simulation model or a planned repo to create, labelled as such.
- A `live_chain_transaction` HOLD gate sits in the SIx gate layer, so
  even a *requested* live chain action is blocked by construction.

### ⚙️ Platform Support & Hardware Architecture

- **Any OS** that runs Python 3.12 or Docker: Linux, macOS, Windows.
- **x86_64 and ARM** — pure-Python stdlib, no compiled extensions.
- **No GPU, no network, no quantum hardware, no special hardware**
  required: it runs on a laptop, a Raspberry Pi-class board, or a slim
  container. "Quantum" in every division name means an offline
  simulation model — no QPU is claimed or used.

### ⚡ Low-Level Infrastructure & Performance

- **O(1) routing** — the registry is indexed by plain dicts on id
  (`BY_ID`), name (`BY_NAME`), codename (`BY_CODENAME`), lane
  (`BY_LANE`) and keyword (`_KEYWORD_INDEX`); a route lookup is a dict
  hit, not a scan.
- **Zero network latency by design** — no network calls and no disk I/O
  in any lookup path. Local lookups are measured, not assumed:
  `latency_self_test()` over 2,000 lookups measured **mean 0.25 µs,
  p95 0.28 µs** on the verification run for this README. No claim of
  literal 0.00 ms is made.
- **sha256 hash-chained audit ledger** — every cycle receipt is linked
  to the previous ledger entry; tampering breaks verification.
- **Deterministic cycle receipt** — one 1683-division pass always
  produces the same receipt:
  `a5ca2c0f542c9ef9640d024ed3f6168cdc51de6e259046bd9ac1d531e3db24f7`
  (mean score 82.22).

### 🛠️ DevOps & Build Tools

- **Docker** — `python:3.12-slim` image; the Dockerfile copies
  `main.py`, `README.md` and `ABOUT.txt` and runs the demo as its
  command. Hub image: `credkellar/q187x9:latest` (publishes after the
  owner's workflow paste + secrets, via `docker-publish.yml`).
- **pytest** — 66 tests pass in `tests/test_main.py` (dev-only tool;
  the runtime itself needs nothing).
- **Built-in CHECKS** — `python main.py checks` runs the full
  self-check suite: **3440/3440**, including the hard assertions
  (exactly 87 / 1596 / 1683, no duplicate names or codenames,
  divisions 1–187 identical to Quantum187's registry, divisions
  1–561 identical to Q187x3's registry, divisions 1–748 identical
  to Q187x4's registry, divisions 1–935 identical to Q187x5's
  registry, divisions 1–1122 identical to Q187x6's registry and
  divisions 1–1309 identical to Q187x7's registry and
  divisions 1–1496 identical to Q187x8's registry).
- **GitHub Actions** — `ci.yml` + `docker-publish.yml` are the owner's
  paste step into `.github/workflows/` (see the workflow-badge note
  above). The CI smoke-runs `checks, demo, six, argon, cycle, latency,
  divisions, merged, planned, lanes`.
- **Pillow** — used only by `make_cover.py` to generate the cover art.

### ☁️ Cloud Providers

- **NONE.** No cloud providers, no hosted APIs, no SaaS dependencies,
  no model APIs. The core runs fully offline and local. The Argon
  DECIDER seat is names-only: a cloud model *name* appears as a seat
  label, but no key value is used and no request ever leaves the
  machine.

---

## What this does? — Step-by-step

A full run, end to end, with real output captured from the shipped code
on 2026-11-27.

**Step 1 — Run the demo.** With no arguments, `main.py` prints the
whole fleet summary:

```bash
python main.py
```

```text
Q187X9 — 87 quantum repos merged + 1596 more to create: 1683 divisions, one engine.
Zero network latency — local in-memory core, measured microsecond lookups.

Q187X9 — 1683 divisions: 87 merged + 1596 planned, one engine

[Quantum Algorithms]
  004 QuantumAnnealer-Lab                                  [merged] QuantumAnnealer — merged live repo division
  021 QuantumGames-Lab                                     [merged] QuantumGames — merged live repo division
  030 QuantumMonteCarlo-Lab                                [merged] QuantumMonteCarlo — merged live repo division
  ...
```

**Step 2 — See the 14 lanes and their sizes.** Every lane, with its
division count (the counts sum to 1683):

```bash
python main.py lanes
```

```text
algorithms               Quantum Algorithms                         179 divisions
error-correction         Error Correction & Fault Tolerance         143 divisions
quantum-information      Quantum Information                        20 divisions
hardware                 Qubit Hardware & Control                   184 divisions
photonics-networks       Photonics & Quantum Networks               163 divisions
sensing                  Quantum Sensing & Imaging                  141 divisions
materials-many-body      Materials & Many-Body Physics              209 divisions
quantum-ai               Quantum AI & Learning                      116 divisions
crypto-security          Quantum Crypto & Security                  142 divisions
simulation-core          Simulation & Core Engines                  6 divisions
physics-frontier         Physics Frontier                           138 divisions
adjacent-systems         Quantum-Adjacent Systems                   2 divisions
chemistry-simulation     Chemistry & Simulation                     128 divisions
control-software         Control, Software & Compilers              112 divisions
```

**Step 3 — Split merged from planned.** `merged` lists the 87 live
repos; `planned` lists the 1596 repos to create, each labelled:

```bash
python main.py merged
python main.py planned
```

```text
MERGED — 87 live repos from kimanicollier44-cmyk
  001 ACD-QUANTUM                                          [merged] ACD QUANTUM — merged live repo division
  002 Quantum-Discord-Bot                                  [merged] Quantum Discord Bot — merged live repo division
  003 Quantum-Synthetic-Intelligence-Cynefin-Solver        [merged] Quantum Synthetic Intelligence Cynefin Solver — merged live repo division
```

```text
PLANNED — 1596 new quantum repos to create (registry only, not yet built)
  088 QuantumSearch-Lab                                    [planned] QuantumSearch — planned repo to create division
  089 QuantumSpinLiquid-Lab                                [planned] QuantumSpinLiquid — planned repo to create division
  090 FloquetEngineering-Lab                               [planned] FloquetEngineering — planned repo to create division
```

**Step 4 — Route to one division in O(1).** The router resolves a name,
codename, id or keyword through the dict indexes:

```bash
python main.py route QKD-Lab
```

```text
056 QKD-Lab (Q187-056) — Quantum Crypto & Security
Status: merged | Source group: A
Purpose: QKD — merged live repo division
Model: quantum simulation model | Focus: qkd
Inputs: division seed, lane parameter -> Outputs: division score, verdict label
Key metric: division score = 83 (STRONG)
```

**Step 5 — Inspect the ninth wave's boundaries** — the first and last
divisions of the Q187x9 wave, proof the registry really runs to 1683:

```bash
python main.py division 1497
python main.py division 1683
```

```text
1497 QuantumChromaticNumber-Lab (Q187-1497) — Quantum Algorithms
Status: planned | Source group: planned
Purpose: QuantumChromaticNumber — planned repo to create division
Model: quantum simulation model | Focus: quantumchromaticnumber
Inputs: division seed, lane parameter -> Outputs: division score, verdict label
Key metric: division score = 86 (STRONG)
```

```text
1683 QuantumCliffordSynthesis-Lab (Q187-1683) — Control, Software & Compilers
Status: planned | Source group: planned
Purpose: QuantumCliffordSynthesis — planned repo to create division
Model: quantum simulation model | Focus: quantumcliffordsynthesis
Inputs: division seed, lane parameter -> Outputs: division score, verdict label
Key metric: division score = 82 (STRONG)
```


**Step 6 — Score one whole lane:**

```bash
python main.py lane algorithms
```

```text
Quantum Algorithms — mean score 81.33
  004 QuantumAnnealer-Lab                                  division score: 67 (STEADY)
  021 QuantumGames-Lab                                     division score: 95 (STRONG)
  030 QuantumMonteCarlo-Lab                                division score: 90 (STRONG)
  032 QuantumOracles-Lab                                   division score: 79 (STEADY)
  033 QuantumPhaseEstimation-Lab                           division score: 77 (STEADY)
```

**Step 7 — Run one full cycle.** The engine scores all 1683 divisions
in id order and signs the pass with a sha256 receipt:

```bash
python main.py cycle
```

```text
Q187x9 cycle: 1683 divisions in id order (87 merged + 1596 planned), mean score 82.22, receipt sha256 a5ca2c0f542c9ef9640d024ed3f6168cdc51de6e259046bd9ac1d531e3db24f7
```

Run it again — you get the identical receipt. That is the determinism
guarantee the whole system is built on.

**Step 8 — Prove the latency claim.** The self-test times 2,000 local
registry lookups:

```bash
python main.py latency
```

```json
{
  "lookups": 2000,
  "mean_us": 0.25,
  "p95_us": 0.28,
  "note": "zero network latency — local in-memory core, measured microsecond lookups"
}
```

**Step 9 — Render the SIx Core layer:**

```bash
python main.py six
```

```text
SIx CORE — the core layer above Q187x9's 1683 divisions
Neural Core states: IDLE -> LISTENING -> THINKING -> RESPONDING -> LEARNING
  route_query() runs LISTENING->THINKING->RESPONDING; run_cycle() runs
  THINKING, LEARNING appends the cycle receipt to the audit ledger.
HOLD gates: 14 (SIx gate layer; names modelled)
Registry: 87 merged + 1596 planned = 1683 divisions
```

**Step 10 — Get the council verdict.** The Argon DECIDER grades the
cycle MAP → MODEL → STRESS → DECIDE and signs it with a sha256 trace.
Note what the stress stage does here: the base verdict is PROCEED, but
40 divisions score DEVELOPING, so the tighten-only rule pulls the
final verdict down to CAUTION and names every one of them:

```bash
python main.py argon
```

```text
ARGON DECIDER — Gemini Argon 4 Extended Thinking (Gemini Pro Thinking Extended)
Role: DECIDER | Engine: gemini-2.5-pro | Model: google/gemini-carbon-4-extended-pro-thinking
Pipeline: MAP -> MODEL -> STRESS -> DECIDE | Tier: 32768 thinking tokens (stakes=final)
Policy: tighten-only: may lower a verdict (PROCEED -> CAUTION -> HOLD) or add required actions; may never loosen a verdict, raise a score, or override an SIx HOLD gate
Live calls: none — offline deterministic model, names-only seat
Base verdict: PROCEED -> DECIDE verdict: CAUTION
Trace sha256: 0f0405ec7faa759718bf072135707b3e49a2d54d07bf36f10b5ba6ab182803c6
  Required: Lift DEVELOPING divisions before a PROCEED verdict: TensorNetwork-Lab, LevitatedOptomechanics-Lab, HashBasedSignature-Lab, QuantumAtmospheric-Lab, QuantumBlindComputing-Lab, QuantumBitCommitment-Lab, QuantumCalibration-Lab, QuantumBaconShor-Lab, QuantumAcoustoOptic-Lab, QuantumFederated-Lab, QuantumHiddenSubgroup-Lab, QuantumErasureQubit-Lab, QuantumAltermagnet-Lab, QuantumThermochemistry-Lab, QuantumDeviceIndependent-Lab, QuantumMEMS-Lab, QuantumTiltSensor-Lab, QuantumFewShotLearning-Lab, QuantumLabAutomation-Lab, QuantumWeightEnumerator-Lab, QuantumNoiselessSubsystem-Lab, QuantumSatelliteConstellation-Lab, QuantumSpinHallEffect-Lab, QuantumFreeEnergyCalculation-Lab, QuantumSoftHair-Lab, QuantumRealTimeFeedback-Lab, QuantumPhotonicWireBond-Lab, QuantumHallSensor-Lab, QuantumVariationalMonteCarlo-Lab, QuantumVehicleRouting-Lab, QuantumGermaniumVacancy-Lab, QuantumSpinMagnetometer-Lab, QuantumSpinGalvanic-Lab, QuantumHalfMetal-Lab, QuantumProjectedKernel-Lab, QuantumWaveParticleDuality-Lab, QuantumKlyachkoInequality-Lab, QuantumSparseSimulation-Lab, QuantumPyrochlore-Lab, QuantumUndeniableSignature-Lab.
  Required: Re-run the cycle after the DEVELOPING divisions improve.
```

**Step 11 — Verify everything.** The built-in suite re-checks the
whole system — registry shape, counts, router, models, ledger, gates,
decider:

```bash
python main.py checks
# CHECKS 3440/3440

python -m pytest -q
# 66 passed
```

## How does this work? — step by step

The same pipeline every run, in order:

1. **📥 Load** — `main.py` builds the 1683-record `DIVISIONS` registry
   at import: 1496 inherited divisions verbatim plus the 187 new
   Q187x9 wave divisions, every record the identical shape.
2. **🗂️ Index** — five dict indexes (`BY_ID`, `BY_NAME`, `BY_CODENAME`,
   `BY_LANE`, keyword index) are built once, so any later lookup is a
   single dict hit.
3. **🧭 Route** — a query (id, name, codename or keyword) resolves
   through the indexes in O(1); a miss returns `None`, never a scan.
4. **⚙️ Score** — the generic `division_model()` scores any division
   deterministically (sha256-seeded, 0–100, STRONG / STEADY /
   DEVELOPING); `lane_model()` aggregates a whole lane.
5. **🔁 Cycle** — `q187_cycle()` scores all 1683 divisions in id order
   and signs the pass with a sha256 receipt — the same receipt on
   every run.
6. **🧠 SIx Core** — the 5-state Neural Core walks the cycle
   (LISTENING → THINKING → RESPONDING → LEARNING), appends the receipt
   to the hash-chained audit ledger, and the 14 HOLD gates block
   gated actions by construction.
7. **🏛️ Council** — the Argon 4 DECIDER grades the cycle
   MAP → MODEL → STRESS → DECIDE, tighten-only: it can lower the
   verdict or add required actions, never loosen it, and signs a
   sha256 trace.
8. **✅ Prove** — `run_checks()` re-asserts the whole contract
   (3440 checks) and the pytest suite re-checks it from outside
   (66 tests): counts, identity with every earlier registry,
   uniqueness, gates, ledger, decider.

---

## Commands

```bash
python main.py              # demo
python main.py divisions    # all 1683 divisions by lane
python main.py merged       # the 87 merged divisions
python main.py planned      # the 1596 planned divisions
python main.py lanes        # lane counts (14 lanes, sum 1683)
python main.py lane algorithms        # one lane, scored
python main.py division 1683          # one division by id, name or codename
python main.py route QKD-Lab          # O(1) routing (alias: query)
python main.py cycle        # one deterministic 1683-division pass + sha256 receipt
python main.py latency      # local lookup self-test (microseconds)
python main.py six          # SIx Core layer (alias: core)
python main.py council      # council: SIx core + Argon verdict
python main.py argon        # Gemini Argon 4 DECIDER (alias: decider)
python main.py checks       # full CHECKS run (3440/3440)
```

---

## Explain each script — with a flowchart per script

### Master architecture

```mermaid
flowchart TD
    CLI["CLI - argparse modes: divisions, merged, planned, lanes, lane, division, route, cycle, latency, six, council, argon, checks, demo"]
    REG["DIVISIONS registry - 1683 records, identical shape: 87 merged plus 1596 planned, 14 lanes"]
    IDX["O(1) indexes - BY_ID, BY_NAME, BY_CODENAME, BY_LANE, keyword index"]
    ENG["Generic engine - division_model and lane_model, sha256-seeded deterministic scoring"]
    SIXC["SIx Core - Q187x9Core 5-state machine, AuditLedger hash chain, 14 HOLD gates"]
    ARGON["Argon DECIDER - MAP, MODEL, STRESS, DECIDE, tighten-only, sha256 trace"]
    CYCLE["q187_cycle - 1683 divisions in id order, sha256 receipt"]
    CHK["run_checks - 3440 checks"]
    CLI --> REG --> IDX --> ENG
    CLI --> SIXC --> CYCLE --> ENG
    CYCLE --> ARGON
    CLI --> ARGON
    CLI --> CHK --> REG
```

The core is a local in-memory registry. Lookups are plain dict hits by
id, name, codename and lane — **zero network latency** by design (no
network calls, no disk I/O in lookup paths), with measured microsecond
local lookups (`latency` mode runs the self-test; it never claims
literally 0.00 ms).

### `main.py` — the whole engine (2,673 lines)

![main.py](https://raw.githubusercontent.com/kimanicollier44-cmyk/Q187x9/main/assets/scripts/script-main.png)

Everything lives here. Top to bottom: the project constants and the
14-lane table (`LANES`, `LANE_TITLES`); the `_div()` record builder and
the 1683-entry `DIVISIONS` registry (divisions 1–187 are Quantum187's
registry verbatim — 87 merged in source groups A 57 / B 23 / C 7, then
100 planned; divisions 188–374 are the Q187x2 wave; 375–561 are the
Q187x3 wave; 562–748 are the Q187x4 wave; 749–935 are the Q187x5
wave; 936–1122 are the Q187x6 wave; 1123–1309 are the
Q187x7 wave; 1310–1496 are the Q187x8 wave;
1497–1683 are the Q187x9 wave, all planned); the registry
snapshots (`QUANTUM187_NAMES/LANES/STATUSES`,
`Q187X3_NAMES/LANES/STATUSES`, `Q187X4_NAMES/LANES/STATUSES`,
`Q187X5_NAMES/LANES/STATUSES`, `Q187X6_NAMES/LANES/STATUSES`,
`Q187X7_NAMES/LANES/STATUSES` and
`Q187X8_NAMES/LANES/STATUSES`) the
checks pin the inherited divisions against; the O(1) dict indexes; the generic `division_model()` /
`lane_model()` engine; `latency_self_test()`; the deterministic
`q187_cycle()`; the render functions behind every CLI mode; the SIx
Core (`Q187x9Core` state machine, `AuditLedger`, `verify_ledger()`,
`HOLD_GATES`, `gate_check()`); the Argon DECIDER (`argon_tier()`,
`tighten_verdict()`, `argon_decide()`, `council_verdict()`);
`run_checks()`; and the argparse `main()`.

```mermaid
flowchart TD
    A["Imports - argparse, hashlib, json, os, statistics, sys, time - stdlib only"]
    B["Constants - PROJECT, OWNER, LANES x14, LANE_TITLES, DIVISION_KEYS"]
    C["Registry - _div builder plus DIVISIONS tuple of 1683 records"]
    D["Snapshots - Quantum187 1-187, Q187x3 1-561, Q187x4 1-748, Q187x5 1-935, Q187x6 1-1122, Q187x7 1-1309 and Q187x8 1-1496 name, lane, status tuples"]
    E["Indexes - BY_ID, BY_NAME, BY_CODENAME, BY_LANE, keyword index"]
    F["Engine - division_model and lane_model, deterministic scores 0 to 100 with STRONG, STEADY or DEVELOPING verdicts"]
    G["Latency - latency_self_test times 2000 dict lookups in microseconds"]
    H["Cycle - q187_cycle scores all 1683 in id order and hashes the receipt"]
    I["SIx Core - state machine, AuditLedger, verify_ledger, 14 HOLD gates, gate_check"]
    J["Argon DECIDER - tier map, tighten-only combine, decide with sha256 trace"]
    K["Checks - run_checks asserts counts, uniqueness, wave identity, models, ledger, gates, decider"]
    L["CLI - main dispatches the 14 modes plus aliases core, query, decider"]
    A --> B --> C --> D --> E --> F --> G
    C --> I --> J
    F --> K
    G --> L
    I --> L
    J --> L
    K --> L
```

### `make_cover.py` — PIL cover generator (128 lines)

![make_cover.py](https://raw.githubusercontent.com/kimanicollier44-cmyk/Q187x9/main/assets/scripts/script-make-cover.png)

Regenerates `assets/cover.png` at exactly 2736×912. Pure Pillow with a
fixed seed (`random.Random(20261127)`), so the art is reproducible:
a dark grid and star field, violet/cyan accent bars, a quantum-orbit
emblem (nucleus plus three orbit rings) on the right, the title block
on the left — "Q187x9", the subtitle "1683 Divisions — 87 Quantum
Repos Merged + 1596 More To Create", the "SIx Core • Argon 4 DECIDER"
line —
then the 14 lane chips flow-wrapped underneath, and the bottom line.
Fonts auto-fit (`fit_font`) so text never overflows.

```mermaid
flowchart TD
    A["Seeded RNG 20261127 and canvas 2736x912, dark background"]
    B["Grid lines every 76 px plus 700-star field"]
    C["Accent bars - violet top, cyan bottom"]
    D["Orbit emblem - gold nucleus, three orbit rings, two halo rings"]
    E["Title block - Q187x9, subtitle, codename line, SIx Core and Argon 4 line"]
    F["14 lane chips - flow-wrapped rows with per-lane colours"]
    G["Bottom line - offline deterministic core, O(1) routing, sha256 receipt, by Darion Kellar"]
    H["Save assets/cover.png and print path and size"]
    A --> B --> C --> D --> E --> F --> G --> H
```

### `conftest.py` — pytest bootstrap (4 lines)

![conftest.py](https://raw.githubusercontent.com/kimanicollier44-cmyk/Q187x9/main/assets/scripts/script-conftest.png)

Four lines that make the test suite work from any working directory:
it inserts the repo root (its own directory) at the front of
`sys.path`, so `tests/test_main.py` can simply `import main`.

```mermaid
flowchart TD
    A["pytest starts and collects the repo"]
    B["conftest.py loads at the rootdir"]
    C["sys.path.insert 0 with the conftest directory"]
    D["tests can import main from any cwd"]
    A --> B --> C --> D
```

### `tests/test_main.py` — pytest suite (2,560 lines, 66 tests)

![tests/test_main.py](https://raw.githubusercontent.com/kimanicollier44-cmyk/Q187x9/main/assets/scripts/script-tests.png)

The suite is large because it embeds the full expected-name snapshots
it checks against. Its 32 test functions (66 tests with
parametrisation) cover: registry counts (exactly 87 / 1596 / 1683);
exact names, unique and in order; divisions 1–187 identical to
Quantum187's registry; divisions 1–561 identical to Q187x3's registry;
divisions 1–748 identical to Q187x4's registry; divisions 1–935
identical to Q187x5's registry; divisions 1–1122
identical to Q187x6's registry; divisions 1–1309
identical to Q187x7's registry; divisions 1–1496
identical to Q187x8's registry;
wave boundaries (187, 188, 374, 375, 561, 562, 748, 749, 935, 936,
1122, 1123, 1309, 1310, 1496, 1497, 1683); source groups and sequential ids;
identical key
shape across all 1683; lane membership and counts
(chemistry-simulation 128, control-software 112); O(1) index
completeness; router hits for merged and planned divisions and a clean
miss; latency sanity; cycle receipt determinism; every lane rendering;
the deterministic division model over all 1683; the SIx legal state
walk, illegal-transition raise, ledger verification and tamper
failure, gates, and `route_query()`; and the Argon tier mapping,
tighten-only rule with its stress controls, deterministic trace,
HOLD-gate forcing, the key-presence check that never leaks a value,
the full council picture, and a final `run_checks()` all-pass
assertion.

```mermaid
flowchart TD
    A["Registry tests - counts 87, 1596, 1683, exact unique names, first 187 identical to Quantum187, first 561 identical to Q187x3, first 748 identical to Q187x4, first 935 identical to Q187x5, first 1122 identical to Q187x6, first 1309 identical to Q187x7, first 1496 identical to Q187x8"]
    B["Wave and shape tests - boundaries 187, 188, 374, 375, 561, 562, 748, 749, 935, 936, 1122, 1123, 1309, 1310, 1496, 1497, 1683, source groups, equal key shape, lanes"]
    C["Router tests - O(1) indexes complete, hits on merged and planned, miss returns None, latency sane"]
    D["Cycle and render tests - receipt deterministic, all 14 lanes render, model deterministic for all 1683"]
    E["SIx tests - legal walk, illegal raises, ledger verifies, tamper fails, gates block, route_query"]
    F["Argon tests - tiers, tighten-only, stress controls rejected, trace deterministic, gates force HOLD, key never leaks"]
    G["Final gate - run_checks returns all pass"]
    A --> B --> C --> D --> E --> F --> G
```

### `Dockerfile` — container build (brief)

![Dockerfile](https://raw.githubusercontent.com/kimanicollier44-cmyk/Q187x9/main/assets/scripts/script-dockerfile.png)

Five effective lines: start from `python:3.12-slim`, set `/app` as the
working directory, copy in `main.py` (the whole engine), copy in
`README.md` and `ABOUT.txt`, and set the default command to run the
demo. No dependency installation step exists — there is nothing to
install.

```mermaid
flowchart TD
    A["FROM python:3.12-slim"]
    B["WORKDIR /app"]
    C["COPY main.py"]
    D["COPY README.md and ABOUT.txt"]
    E["CMD python main.py - the demo"]
    A --> B --> C --> D --> E
```

---

## Why is this cool? — 10 reasons

1. **Nine waves, one engine.** Quantum187, Q187x2, Q187x3, Q187x4,
   Q187x5, Q187x6, Q187x7, Q187x8 and Q187x9 collapse into a single file: 1683
   divisions behind one
   router instead of eight engines drifting apart.
2. **The whole fleet in one registry.** All 87 of Darion's live quantum
   repos — every lab he actually built and pushed — merged and
   queryable in one place.
3. **A 1596-repo roadmap, already indexed.** The planned divisions are
   not a wish list in a notebook: they have ids, codenames, lanes and
   scores today, ready to be built in waves.
4. **Perfectly even by construction.** Every division — merged or
   planned, famous or obscure — has the identical key shape, the same
   model, the same 2 checks. No second-class divisions.
5. **Deterministic to the hash.** Run the cycle a thousand times, get
   receipt `a5ca2c0f…` a thousand times. Every demo is reproducible,
   every claim re-provable.
6. **Microsecond routing at fleet scale.** O(1) dict-index lookups
   measured at ~0.25 µs mean — with 1683 divisions, not despite them.
7. **A real core, not a script.** The SIx Neural Core state machine,
   hash-chained ledger and 14 HOLD gates give the fleet an operating
   discipline most registries never have.
8. **A decider that can only say no.** The Argon DECIDER is
   tighten-only by construction — on this build's own cycle it pulled
   a PROCEED base verdict down to CAUTION over 40 DEVELOPING
   divisions. It can harden a verdict, never sweeten one.
9. **Zero dependencies, forever.** Pure stdlib means nothing to
   install, nothing to break, nothing to supply-chain. It will run in
   ten years exactly as it runs today.
10. **Auditable end to end.** Ledger chain, decision traces, 3,440
    built-in checks and 66 tests — every number in this README, the
    code re-proves on demand.

## What problems this solves? — 10 problems, 10 solutions

1. **Problem:** Darion's quantum work lives in 87 separate repos —
   there is no single place to see, count or query the fleet.
   **Solution:** one registry merging all 87 as live divisions behind
   one O(1) router, with lanes, scores and a cycle receipt.
2. **Problem:** Each expansion wave (187, then 374, then 561, then 748,
   then 935, then 1122, then 1309, then 1496, now 1683) would normally mean a fresh engine
   and eight diverging codebases.
   **Solution:** Q187x9 extends the inherited registries *verbatim* —
   divisions 1–187 are asserted identical to Quantum187 and divisions
   1–561 identical to Q187x3 and divisions 1–748 identical to Q187x4
   and divisions 1–935 identical to Q187x5 and divisions 1–1122
   identical to Q187x6 and divisions 1–1309 identical to Q187x7
   and divisions 1–1496 identical to Q187x8 by tests and checks,
   so history can never
   silently drift.
3. **Problem:** A 1596-item "repos to create" plan rots in a chat log
   and gets re-invented, duplicated or lost.
   **Solution:** the plan is data — 1596 planned divisions with ids
   Q187-088…Q187-1683, lanes and purposes, uniqueness enforced by
   hard checks (no duplicate names or codenames, ever).
4. **Problem:** Merged projects grow unevenly; favourite topics get
   rich models, the rest get stubs.
   **Solution:** one generic engine and one identical record shape
   for all 1683 divisions — same inputs, same outputs, same 2 checks
   each, balance proven by the suite.
5. **Problem:** "Fast" lookup claims are usually marketing.
   **Solution:** O(1) dict indexes plus a built-in latency self-test
   that prints the measured microseconds (mean ≈ 0.25 µs over 2,000
   lookups).
6. **Problem:** Fleet demos give different answers every run, so
   nothing can be verified or compared across waves.
   **Solution:** fully deterministic models — same input, same
   scores, same sha256 cycle receipt, every run, at every scale.
7. **Problem:** AI deciders can be talked into loosening a safety
   verdict.
   **Solution:** a tighten-only DECIDER — verdicts can only move
   PROCEED → CAUTION → HOLD, stress controls prove loosen and
   score-raise attempts are rejected, and SIx HOLD gates force HOLD
   outright.
8. **Problem:** No audit trail — after a run, nobody can prove what
   the system did or decided.
   **Solution:** a sha256 hash-chained ledger for cycle receipts and
   a sha256 trace on every council decision; tampering fails
   verification in tests.
9. **Problem:** Dependency rot — `pip install` breaks, packages
   vanish, fleet tools die.
   **Solution:** zero runtime dependencies; Python 3.12 stdlib only,
   plus a slim Docker image for a frozen environment.
10. **Problem:** Planned work gets oversold as finished work — a
    registry of ideas quietly becomes "1683 repos built".
    **Solution:** status is a first-class field: every division is
    `merged` or `planned`, the renderers label planned divisions
    "registry only, not yet built", and the counts are always stated
    as 87 merged + 1596 planned — never blurred.

---

## Who is this for? — 🎯

- **Darion Kellar** — the fleet owner: one place to see, count, score
  and route all 87 live quantum repos plus the 1596-repo build roadmap.
- **Future builders of the planned repos** — every planned division
  already has an id, codename, lane and purpose, so a repo can be
  picked up and built in wave order without re-planning.
- **Reviewers and auditors** — anyone who wants to verify a claim in
  this README can re-run `python main.py checks` and the test suite
  and watch the code re-prove it.
- **Contributors and collaborators** — one file, one record shape,
  one router: the whole system can be learned from `main.py` in one
  sitting.

## Who is this against? — ⚔️

Not a person — a set of failure modes this design fights by
construction:

- **🧩 Registry drift** — inherited divisions are asserted identical
  to every earlier engine's registry, so history cannot
  silently change.
- **👯 Duplicate or colliding repos** — hard checks reject duplicate
  names and codenames across all 1683 divisions.
- **📢 Oversold plans** — planned divisions are labelled `planned`
  everywhere; the counts are always stated as 87 merged + 1596
  planned, never blurred into "repos built".
- **🔓 Loosened safety verdicts** — the DECIDER is tighten-only and
  the SIx HOLD gates force HOLD; no prompt or parameter can sweeten
  a verdict.
- **📦 Dependency rot** — zero runtime dependencies: nothing to
  install, break, or supply-chain.
- **🧾 Unverifiable claims** — every headline number (counts,
  receipt, latency) is measured by the shipped code and re-provable
  on demand.

## Where to install this? — 📍

- **Any machine with Python 3.12+** — a laptop, a desktop, a small
  server, or a Raspberry Pi-class board; Linux, macOS or Windows.
- **Any ordinary working directory** — `git clone` it next to your
  other projects; no admin rights, no system changes, nothing
  installed globally.
- **Inside Docker** — the slim `python:3.12-slim` image runs it in a
  frozen container (see Step 8 below).
- **In CI** — the same `ci.yml` smoke run works on any GitHub Actions
  runner; the engine itself needs no network, no GPU and no quantum
  hardware anywhere it runs.

## How to install this? — Step by step

**Step 1 — Get the code.**

```bash
git clone https://github.com/kimanicollier44-cmyk/Q187x9.git
cd Q187x9
```

**Step 2 — Check your Python.** You need Python 3.12 or newer.
Nothing else — there are no packages to install for the runtime.

```bash
python --version   # 3.12.x or newer
```

**Step 3 — Run the demo.** The whole fleet in one pass: the registry
summary, all 14 lanes, and the division listing.

```bash
python main.py
```

**Step 4 — Explore the fleet.**

```bash
python main.py divisions     # all 1683 divisions by lane
python main.py merged        # the 87 merged live repos
python main.py planned       # the 1596 planned repos to create
python main.py lanes         # the 14 lanes and counts
python main.py lane sensing  # one lane, scored
python main.py route QKD-Lab # O(1) routing to one division
python main.py division 1683 # one division in detail
```

**Step 5 — Run a cycle and check the core layers.**

```bash
python main.py cycle    # 1683-division pass + sha256 receipt
python main.py latency  # measured lookup latency
python main.py six      # SIx Core layer
python main.py argon    # Argon DECIDER verdict + trace
python main.py council  # SIx core + Argon verdict together
```

**Step 6 — Verify everything.**

```bash
python main.py checks   # CHECKS 3440/3440
```

**Step 7 — (Optional) run the test suite.** pytest is the only dev
tool; install it only if you want the tests:

```bash
pip install pytest
python -m pytest -q   # 66 passed
```

**Step 8 — (Optional) run it in Docker.**

```bash
docker build -t credkellar/q187x9 .
docker run --rm credkellar/q187x9
docker run --rm credkellar/q187x9 python main.py checks
```

**Step 9 — (Optional) regenerate the cover.** Needs Pillow, dev-only:

```bash
pip install pillow
python make_cover.py   # rewrites assets/cover.png (2736x912)
```

## Requirements

- **Python 3.12+** — standard library only
  (`argparse, hashlib, json, os, statistics, sys, time`).
- **Zero runtime dependencies** — no network clients, no chain
  libraries, no quantum SDKs, nothing to `pip install` to run it.
- **pytest** — dev/test only, for `tests/test_main.py`.
- **Pillow** — only for regenerating the cover (`make_cover.py`).
- **Docker** — optional, for the slim container run
  (`python:3.12-slim`).

---

## FULL project structure tree

```text
Q187x9/
├── main.py                  # the whole engine (2,673 lines): 1683-division registry,
│                            #   O(1) indexes, generic model, cycle, SIx Core, Argon DECIDER, CHECKS, CLI
├── tests/
│   └── test_main.py         # pytest suite (2,560 lines, 66 tests incl. embedded name snapshots)
├── conftest.py              # pytest bootstrap (4 lines): puts the repo root on sys.path
├── make_cover.py            # PIL cover generator (128 lines) -> assets/cover.png
├── Dockerfile               # python:3.12-slim, CMD runs the demo
├── requirements.txt         # no runtime dependencies (notes only)
├── README.md                # this file
├── ABOUT.txt                # exactly-350-character repo description
├── .gitignore               # __pycache__ / *.pyc / .pytest_cache
├── assets/
│   ├── cover.png            # 2736x912 cover, 155,419 bytes (owner-uploaded binary)
│   └── scripts/             # per-script pics, 1600x800 (owner-uploaded binaries)
│       ├── script-main.png
│       ├── script-make-cover.png
│       ├── script-conftest.png
│       ├── script-tests.png
│       └── script-dockerfile.png
└── .github/
    └── workflows/           # owner-pasted (GitHub App cannot write workflows)
        ├── ci.yml
        └── docker-publish.yml
```

---

## Verified numbers

All measured on the shipped code, re-runnable on demand:

- **Divisions:** 1683 total — 87 merged (source groups A 57 / B 23 /
  C 7) + 1596 planned, in 14 lanes, codenames `Q187-001`…`Q187-1683`
- **Engine:** `main.py` 2,673 lines, pure Python 3.12 stdlib, zero
  runtime dependencies
- **pytest:** 66 passed · **CHECKS:** 3440/3440
- **Cycle receipt:** sha256
  `a5ca2c0f542c9ef9640d024ed3f6168cdc51de6e259046bd9ac1d531e3db24f7`,
  mean division score 82.22
- **Latency:** mean 0.25 µs, p95 0.28 µs (this README's verification
  run), 2,000 local lookups
- **Council:** Argon base verdict PROCEED → DECIDE verdict CAUTION
  (40 DEVELOPING divisions named), trace sha256
  `0f0405ec7faa759718bf072135707b3e49a2d54d07bf36f10b5ba6ab182803c6`
- **About:** `ABOUT.txt` is exactly 350 characters
- **Cover:** `assets/cover.png` is 2736×912, 155,419 bytes
- **Source:** github.com/kimanicollier44-cmyk/Q187x9

## Honest scope

- **87 merged, 1596 planned — never blurred.** The 87 merged divisions
  are Darion's real, live repos on kimanicollier44-cmyk. The 1596
  planned divisions are a **registry of repos TO CREATE**: they do not
  exist yet, are labelled `planned` in every output, and are not
  claimed as built anywhere in this project.
- Every division is an **offline simulation model** — deterministic
  sha256-seeded scoring over catalogue data. Nothing calls a live
  vendor, chain, cloud, or model API, nothing moves money, and no live
  quantum hardware is claimed or used. "Quantum" means local models
  only.
- The council seat is an **offline model too**: the Argon DECIDER is a
  deterministic local decision model under a names-only seat label
  (engine pattern `gemini-2.5-pro`). No Gemini API call is made; the
  key is presence-checked by name only and its value is never read,
  printed, or used in logic.
- The 14 HOLD gate **names are modelled generically** (the count and
  the gate pattern are grounded in Darion's SIx project; the name list
  is this build's own and is labelled as modelled in the code).
- **Zero latency means zero NETWORK latency**: the core is local and
  in-memory; local lookups are measured in microseconds and reported
  honestly by `latency_self_test()`. No claim of literal 0.00 ms is
  made.
- The workflow badges at the top return **404 until the workflows are
  pasted and run** — see the note in the Tech Stack section. The
  Docker Hub image `credkellar/q187x9:latest` likewise exists only
  after the first Docker Publish run lands.

By Darion Kellar.


## Gemini live door (DECIDER seat)

The Argon DECIDER seat now carries a **live Gemini door**, wired into
the existing single decider (`argon_decide()`) — there is no parallel
second Gemini feature. With a `GEMINI_API_KEY` present in the
environment (name only; the value is read at call time only and never
printed, logged or committed), `gemini_live_decide()` makes one real
`generateContent` call (stdlib urllib, model `gemini-2.5-flash` by
default, `GEMINI_MODEL` overrides) and folds the reply in
**tighten-only**: a Gemini reply can never loosen the decider verdict
or an SIx HOLD gate. With **no key the door is OFF and makes zero
network attempts**. Receipts carry request/response hashes only.

Status: **live-capable, key-gated / NOT verified-live** — the response
parser is tested with mocked responses only. Try it with
`python main.py gemini` (status, or pass prompt text for one call).
