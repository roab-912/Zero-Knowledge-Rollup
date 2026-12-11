# A Zero-Knowledge Rollup for Monetary Transactions

A research prototype for measuring how batching monetary transfers changes the cost of a Groth16 rollup, from local execution to an EIP-4844 submission on Ethereum Sepolia. Developed by Rémi Barbier in a CIFRE doctoral project (2024–2027), it is an experimental testbed, **not a production-ready validity rollup**: the current proof does not bind state roots or blob contents to the transfers.

## Start with a recorded result

**8,192 transfers in 4.67 seconds of Groth16 generation with rapidsnark**, averaged over 100 recorded attempts:

| Batch size | Generation backend | Mean generation time | Calculated generation throughput |
| ---: | --- | ---: | ---: |
| 8,192 transfers | rapidsnark (with snarkjs witness calculation) | 4.672569 s | 1,753.21 transfers/s |

The mean recomputed from the [100 raw timings](bench-out/20260301_113715/raw/rapidsnark_timings.json) matches the [summary CSV](bench-out/20260301_113715/rapidsnark_generate_summary.csv). Throughput is `8192 / mean_seconds`. The [campaign manifest](bench-out/20260301_113715/manifest.json) records 100 attempts per size, one warm-up, one second between attempts, Linux 6.12.48 / Debian 13 and Python 3.13.5; it does not identify the CPU or RAM configuration.

![Recorded mean generation time by batch size and backend](bench-out/20260301_113715/graph/latency_vs_circuit_size.png)

**This is generation throughput, not Ethereum settlement throughput.** The [generation harness](scripts/bench/generate_proofs.py) times witness calculation plus the prover command, including process/Docker overhead. It excludes local execution, DA encoding, KZG work, submission, inclusion and finality. Its legacy `os.system` calls do not enforce successful exit codes, so the timings alone are not 100 independently validated proofs. The manifest's old `figs/` paths differ from the retained figure above in `graph/`.

For a review in under five minutes: inspect the raw row for `n=8192`, compare the figure, then read the [circuit](scripts/circuit_template/circuit.circom) and [`submitBatch`](smart_contract/Rollup.sol). The offline commands below retrace the number and execute a small batch.

## As batches grow, which stage becomes limiting?

The historical campaign shows generation increasing with batch size while [local snarkjs verification](bench-out/20260301_113715/snarkjs_verify_summary.csv) remains around 0.58–0.59 seconds. At 8,192 transfers, [snarkjs generation](bench-out/20260301_113715/snarkjs_generate_summary.csv) takes about 28.84 seconds versus rapidsnark's 4.67 seconds. These timings do not establish the cause of the backend difference.

A separate [Experiment 3 campaign](bench-out/exp3/full_workflow/manifest.json) separates preparation, state computation, witness, proof, local verification and DA/persistence. Its [stage table](bench-out/exp3/full_workflow/figures/grouped_metrics.csv) contains ten repetitions per stage with 16,384 state accounts. In the [dominance table](bench-out/exp3/full_workflow/figures/dominance.csv), local verification is the largest measured phase for rapidsnark through N=1,024; proof generation is largest from N=2,048 through N=8,192. For snarkjs, proof generation is largest at every measured size. See the [stage-duration figure](bench-out/exp3/full_workflow/figures/01_stage_times.png) and [aggregation methodology](bench-out/exp3/full_workflow/figures/README.md).

This identifies the slowest **measured local phase**, not a proven network or hardware capacity limit. Experiment 3 uses independent synthetic transfers and excludes KZG, RPC, blob propagation, L1 inclusion and finality. Its split witness/proof protocol also differs from the historical combined timer. The runtime holds a lock throughout batch processing, including settlement: `N / sum(stage times)` is a local sequential estimate; `N / max(stage times)` assumes an overlapping pipeline that is not implemented. A single blob imposes a payload ceiling, but these results do not demonstrate that DA limits end-to-end throughput.

## Technical contribution and batch lifecycle

The implementation work connects a parameterized transfer circuit, persistent transaction ingestion, execution and recovery, two proving backends, blob publication and a Solidity verifier registry. The measurement harness then separates setup costs from recurring work and turns retained timings into comparisons of stage dominance. Circom/circomlib supply circuit components; snarkjs and rapidsnark implement Groth16; c-kzg-4844 supplies blob commitments; web3.py and eth-account provide Ethereum calls and signing.

1. **Prepare a batch.** [`main.py`](main.py) starts the rollup with a 15-second batching interval and the snarkjs backend. [`Sequencer`](classes/Sequencer.py) accepts `POST /add_transaction` on `127.0.0.1:5000`; [`TxPool`](classes/TxPool.py) persists transactions in SQLite/WAL. Selection keeps unique senders, rounds down to a power of two and marks selected rows included. The configured maximum is 32,768, independent of which circuit sizes actually exist.
2. **Execute and prepare inputs.** [`Executor`](classes/Executor.py) applies transfers to a state copy. [`State.hash()`](models/State.py) hashes sorted balance JSON with SHA-256; it is not a Merkle root. [`BatchInput`](classes/BatchInput.py) writes balances before and after the entire batch into the circuit input arrays.
3. **Generate and check a proof.** The [Circom template](scripts/circuit_template/circuit.circom) is instantiated per batch size, compiled, and given a Groth16 setup and verification key. [`Prover`](classes/Prover.py) uses snarkjs `fullprove`, or snarkjs witness calculation followed by rapidsnark, and invokes local snarkjs verification. Outputs are `proof.json`, `public.json` and an archived proof. The public output is one validity flag.
4. **Publish data with the call.** [`DataAvailability`](classes/DataAvailability.py) serializes a batch ID, count and length-prefixed transaction JSON, then compresses it with zlib level 9. [`L1Client`](classes/L1Client.py) packs 31 payload bytes per field element into one 131,072-byte blob (126,976 usable bytes), computes its KZG commitment/proof and versioned hash with `ckzg`, and signs a type-3 transaction carrying both blob and `submitBatch` calldata.
5. **Verify on Sepolia and persist.** [`Rollup.sol`](smart_contract/Rollup.sol), Solidity 0.8.24 / Cancun, checks the previous root and `blobhash(0)`, calls the registered Groth16 verifier, stores the supplied next root and emits `BatchSubmitted`. [`ZKRollup`](classes/ZKRollup.py) writes the DA archive, compressed payload and atomic snapshot after successful submission. With no configured L1 client/rollup it commits locally instead; that is not settlement.

### What the proof actually binds

| Object | Established by the implementation |
| --- | --- |
| Transfer checks | For each private tuple: sufficient source funds and positive amount via 64-bit comparators, source/destination inequality, and debit/credit equalities contribute to the public `isValid` output. There is no signature check or authenticated account membership. |
| A sequence of state transitions | Not established by the circuit: there are no constraints chaining one transfer's balances into the next. The input writer uses whole-batch before/after balances, so dependent transfers or shared recipients can fail the intended per-transfer equalities. The benchmark uses independent transfers. |
| State roots | Neither root is a circuit input. Solidity checks `stateRootBefore == stateRoot`, then accepts the supplied `stateRootAfter` after proof verification. It does not prove that the transfers produced that root. |
| Blob contents | The contract compares the supplied versioned hash with the transaction's first blob hash. No circuit commitment links those bytes to its private transfer tuples or roots. It also permits the zero-hash equality when no blob is attached. |
| Validity flag | Python accepts a nonzero public output, but Solidity does **not** require `input[0] == 1`; verifying a proof of an output of zero is not the same as requiring all transfer checks to pass. |

These boundaries follow directly from the [circuit](scripts/circuit_template/circuit.circom), [input writer](classes/BatchInput.py), [Python prover](classes/Prover.py) and [contract](smart_contract/Rollup.sol). They prevent treating this prototype as a secure monetary settlement system.

## Reproduce locally, starting with saved evidence

All commands below start at the repository root. The first two paths need only Python 3.11+ and its standard library; no credentials, Ethereum endpoint, Docker or paid service is needed.

### 1. Recompute the headline (offline)

```sh
python -c "import json,statistics; from pathlib import Path; r=next(x for x in json.loads(Path('bench-out/20260301_113715/raw/rapidsnark_timings.json').read_text()) if x['n']==8192); m=statistics.mean(r['timings']); print(len(r['timings']), m, 8192/m)"
```

Expected: `100 4.6725692233070735 1753.2110512430252`. Compare with the [CSV](bench-out/20260301_113715/rapidsnark_generate_summary.csv) and [throughput figure](bench-out/20260301_113715/graph/throughput_vs_circuit_size.png). This recomputes an aggregate; it does not regenerate proofs.

### 2. Run the supplied two-transfer fixture (offline)

```sh
python scripts/bench/measure_rollup_local.py --size 2 --rep 1 --workdir bench-out/readme-example/local --output bench-out/readme-example/local.json
```

The [worker](scripts/bench/measure_rollup_local.py) transfers one unit from accounts `0` and `1` to `2` and `3`. Expected final balances: `999999, 999999, 1000001, 1000001`. It records 15 successful local stages in `local.json`, writes `local/input.json`, `local/batch/batch_1.json`, `local/blob/blob_1.bin` and `local/snapshot.json`, and uses its own SQLite database. It generates neither a SNARK nor an L1 transaction. This path was exercised with Python 3.14 on Windows during this README revision.

For older retained application output, inspect [batch 2](batch/batch_2.json), its [compressed payload](blob/blob_2.bin) and [archived proof](proofs/proof_2.json). These files alone do not provide a receipt or a complete proof-verification bundle.

### 3. Regenerate the stage analysis (offline after dependency installation)

```sh
python -m pip install numpy matplotlib scipy
python scripts/analysis/exp3.py --from bench-out/exp3/full_workflow --outdir bench-out/readme-example/figures
```

Expected: stage/grouped CSVs, dominance tables, figures and a methodology README in the new output directory. This uses recorded data. See [Experiment 3 instructions](scripts/analysis/README_exp3.md) for detailed versus grouped views and measurement exclusions. The older [graph script](scripts/analysis/generate_graph_from_bench_out.py) regenerates the historical figures using its hard-coded campaign path; it additionally needs `scienceplots` and writes into that campaign's `graph/` directory.

The analysis regeneration was also exercised during this revision. Existing checks cover [pool atomicity, persistence and concurrency](scripts/bench/test_txpool.py) and [stage aggregation and crossover calculations](scripts/analysis/test_exp3.py):

```sh
python -m unittest discover -s scripts/bench -p test_txpool.py
python -m unittest discover -s scripts/analysis -p test_exp3.py
```

Both suites passed during this revision (7 pool tests; 11 analysis tests with 1 skipped because an optional historical dataset is absent). These are not a security audit or an end-to-end settlement test.

### 4. Acquire a new proof experiment

Use Linux (or WSL) for process-level CPU/RAM/I/O measurements. Install Python dependencies from [requirements.txt](requirements.txt), Node.js 18+, snarkjs 0.7.x and Circom 2.x on `PATH`. The repository [Dockerfile](scripts/bench/rapidsnark/Dockerfile) records Circom 2.2.2, snarkjs 0.7.5 and Node 22 as a concrete toolchain reference. Python requirements specify minimum versions, not a locked environment; `psutil` enables additional resource collection and `scienceplots` is used by the legacy generation/plot scripts.

```sh
python -m pip install -r requirements.txt
python -m pip install psutil scienceplots
python scripts/bench/measure_zk_resources.py --sizes 1,2 --prover snarkjs --rapidsnark-mode off --repeat 3 --rollup-local --out-dir bench-out/readme-new
python scripts/analysis/exp3.py --from bench-out/readme-new --outdir bench-out/readme-new/figures
```

The collector generates circuits and setup material under the output directory, then records witness, proof, local verification and local rollup stages. Setup is separate from recurring batch timings. Expect a manifest, command logs, `steps.csv`, raw samples and derived figures. Tool installation requires downloads; once installed, this experiment does not need Sepolia or a wallet. Circom is absent in the README revision environment, so this full generation path was not executed here.

**Circuit artifacts are not shipped in Git:** [`.gitignore`](.gitignore) excludes `circuits/*`, R1CS, witnesses and keys. Use `--skip-setup --circuits-dir <complete-circuit-directory>` only after generating them. To scale up, use `--max-exponent 13`; for native rapidsnark add `--prover both --rapidsnark-mode native --rapidsnark-bin /path/to/prover --require-rapidsnark`. Keep workload, state-account count and machine configuration explicit when comparing campaigns.

<details>
<summary>Additional experiment and runtime instructions</summary>

The legacy [generate_proofs.py](scripts/bench/generate_proofs.py) reproduces the combined timing protocol, but its current defaults are **25 attempts and five-second sleeps**, not the retained campaign's 100 and one second. Set `attempts=100`, `sleep_between=1.0`, the size list and `warmup=True` to match that manifest. It requires complete `circuits/<N>` inputs/keys and a running `debian_rapidsnark` container exposing the prover and circuit directories under `/mnt/projet`. It overwrites per-size proof outputs. Do not mix its combined timer with Experiment 3's proof-only column.

The [environment generator](scripts/bench/generate_environments.py) provides the per-size circuit/setup workflow (`python scripts/bench/generate_environments.py circuits 6` covers powers of two through 64); the resource collector above offers an isolated output directory and logs. These are development ceremonies, not independently conducted trusted setups.

The [Docker guide](scripts/bench/rapidsnark/README.md) explains process versus host-wide resource attribution. Its old `scripts/rapidsnark` command paths are stale. Files now live under `scripts/bench/rapidsnark`; the [Compose file](scripts/bench/rapidsnark/docker-compose.yml) also needs its repository mount corrected from `../..:/work` to `../../..:/work` before using its wrapper from this layout.

For full runtime operation, install `requirements.txt` and supply `.env`:

| Variable | Use |
| --- | --- |
| `INITIAL_BALANCE`, `NB_INITIAL_WALLET` | Initial balance per account and account count; use integer-valued balances for circuit experiments. |
| `EPOCH` | Number of batches per local archive rotation. |
| `WS_ADDRESS` | Sepolia HTTP(S) or WebSocket RPC endpoint. A hosted provider may require an API key; no particular paid provider is required by the code. |
| `WALLET_PRIVATE_KEY`, `WALLET_ADDRESS` | Signing key and corresponding test address; deployment and submission need Sepolia test ETH. |
| `TRUSTED_SETUP_PATH` | Path to the local [KZG setup file](trusted_setup.txt), separate from Groth16 circuit setup. |
| `CIRCUIT_<N>_ADDRESS`, `ROLLUP_ADDRESS` | Deployed verifier addresses and rollup address. |

The original KZG setup source is `https://raw.githubusercontent.com/ethereum/c-kzg-4844/main/src/trusted_setup.txt`.

Deployment uses solc 0.8.24 (downloaded by py-solc-x if absent), Cancun EVM, one verifier per size and a rollup initialized from the configured balance JSON. It registers verifiers and writes addresses to `.env` and the rollup ABI to disk. **The current [deployment script](scripts/chain/deploy_contracts.py) and [inspection script](scripts/chain/inspect_rollup.py) resolve `PROJECT_ROOT` to `scripts/`, one level too shallow.** Correct that root to `Path(__file__).resolve().parents[2]` before using their intended commands:

```sh
python scripts/chain/deploy_contracts.py --sizes 1,2,4,8,16,32,64
python main.py
```

In another terminal:

```sh
python scripts/chain/send_transaction.py
python scripts/chain/inspect_rollup.py
```

`--skip-existing` skips already configured verifier deployments; it still deploys a new Rollup. The [load generator](scripts/chain/send_transaction.py) currently sends one transfer, configurable via its round constants. `main.py` requires matching circuits under `circuits/<N>` and starts the API as well as the batching loop. Preserve existing archives and snapshots when preparing a fresh run: the runtime restores `storage/last_committed.json`, falling back to the latest batch archive, before considering initial balances. A fresh deployment must have a matching local state; divergence produces a warning, not reconciliation.

[Batch-cost measurement](scripts/bench/measure_batch_cost.py) records gas/receipt data; [settlement-latency measurement](scripts/bench/measure_settlement_latency.py) exercises the on-chain path. Both require network access, configured contracts, proof artifacts and a funded test signer. They are distinct from the offline generation benchmark. No live deployment or submission was performed for this README.

</details>

## Prototype limits

- The proof/root/blob gaps above, missing transaction signatures, and absent deposits/withdrawals make this unsuitable for mainnet funds. There is no audit result claimed here.
- The sequencer is centralized. Python balances use floating point; the circuit operates over a finite field with comparator assumptions, not a complete fixed-point monetary model.
- One blob permits at most 126,976 compressed payload bytes in this encoder. The transfer count that fits depends on the data and compression; 8,192 is a benchmark size, not a guaranteed blob capacity.
- [`Prover`](classes/Prover.py) ignores shell exit codes and bases acceptance on the public-output file; stale files or failed commands are a reliability risk.
- Selected transactions are marked included before execution/settlement. Failure paths do not automatically requeue them. L1 confirmation and local archive/snapshot persistence are not one atomic commit; crash recovery can diverge from chain state.
- Development setup contributions are scripted. Independently trusted ceremony material, a complete authenticated state-transition circuit and robust settlement/recovery remain work to do.

## Documented Sepolia instances

These are the addresses recorded in the previous README, preserved as historical test references (chain ID 11155111). Current bytecode, availability and correspondence with this source revision have not been independently revalidated here.

| Component        | Batch size *N* | Address                                                                                                                          |
| ---------------- | -------------- | -------------------------------------------------------------------------------------------------------------------------------- |
| Rollup           | —              | [`0x795B914CE8fCd84B81e93F740a12F90B7941Ba84`](https://sepolia.etherscan.io/address/0x795B914CE8fCd84B81e93F740a12F90B7941Ba84) |
| Groth16Verifier  | 1              | [`0xb33b27Ca3c02923858e9a32Af4A00c9F41F03F54`](https://sepolia.etherscan.io/address/0xb33b27Ca3c02923858e9a32Af4A00c9F41F03F54) |
| Groth16Verifier  | 2              | [`0xBeeBAA7266c0Ba5534Bb249767E1EC8E77b16526`](https://sepolia.etherscan.io/address/0xBeeBAA7266c0Ba5534Bb249767E1EC8E77b16526) |
| Groth16Verifier  | 4              | [`0xA46FF549F61D29C8553dB863DdB73D5659Da5FCD`](https://sepolia.etherscan.io/address/0xA46FF549F61D29C8553dB863DdB73D5659Da5FCD) |
| Groth16Verifier  | 8              | [`0x9483FE50F3759Ae4f52050fAde2C1d22114A3DA7`](https://sepolia.etherscan.io/address/0x9483FE50F3759Ae4f52050fAde2C1d22114A3DA7) |
| Groth16Verifier  | 16             | [`0x5B3df957a4d6a802F460136292c6C3C75f2d49BD`](https://sepolia.etherscan.io/address/0x5B3df957a4d6a802F460136292c6C3C75f2d49BD) |
| Groth16Verifier  | 32             | [`0x4fa879Dd6220d43EDF80de874eFd0F44138A1AAf`](https://sepolia.etherscan.io/address/0x4fa879Dd6220d43EDF80de874eFd0F44138A1AAf) |
| Groth16Verifier  | 64             | [`0x6411AaDC22fda639905c2e252AD12c620bCc5e58`](https://sepolia.etherscan.io/address/0x6411AaDC22fda639905c2e252AD12c620bCc5e58) |

Use the rollup's `BatchSubmitted` events and [Sepolia Blobscan](https://sepolia.blobscan.com/) to investigate submissions and available blob data. No verifier addresses above size 64 are pinned here.

## Paper, credits and reuse

The repository includes the manuscript **“Modeling Batch Scalability in Ethereum Rollups: Amortization, Bottlenecks, and Optimal Batch Size”**, by Remi Barbier and Francoise Sailhan: [LaTeX source and bibliography](paper/main.tex). It develops the batching model and distinguishes amortization, stage timing and resource bottlenecks. Publication venue/status is not established by this README. Scientific references remain in the manuscript bibliography.

This work was conducted under a CIFRE doctoral grant (Convention Industrielle
de Formation par la Recherche), partnering Vistory with the host academic
laboratory. The implementation depends on `circom`, `snarkjs`, `rapidsnark`,
the `c-kzg-4844` reference implementation of EIP-4844 polynomial commitments,
and the `web3.py` and `eth-account` toolchains; their authors are gratefully
acknowledged.

The vendored [circomlib](scripts/circuit_template/circomlib/README.md) retains its upstream credits and licensing notices. Individual source files also contain license headers; the repository-level reuse notice below is preserved as written.

<details>
<summary>License and reuse — all rights reserved; no open-source licence granted</summary>

**Copyright © Rémi Barbier. All rights reserved.**

This repository is published for the purposes of transparency, peer review,
and reproducibility. **No open-source licence is granted.** The absence of a
permissive licence (such as MIT, Apache-2.0, BSD, or GPL) is intentional:
this work is *not* free or open-source software in the legal sense of those
terms, and the author retains the entirety of the rights conferred by the
French *Code de la propriété intellectuelle* and, where applicable, the
Berne Convention.

Permitted, without prior written consent:

* viewing the source on this hosting platform;
* citing this work in academic or professional publications, with proper
  attribution to the author and a stable reference to this repository;
* executing the code locally for the **sole purpose of personal study,
  scientific verification, or reproduction of any results published herein**,
  in a private, non-commercial setting;
* quoting short excerpts (limited and non-substantial, in the sense of *fair
  use* / *courte citation*) within a properly attributed publication.

Not permitted, absent prior written authorisation from the author:

* redistribution, in source or compiled form, in whole or in part;
* the production of derivative works (forks, ports, refactorings,
  translations, integrations into other codebases);
* any commercial use, whether direct or indirect, including in
  proof-of-concept pilots, internal tooling, or hosted services;
* the use of this work, in whole or in part, to train, fine-tune, or
  otherwise inform the behaviour of automated systems (machine-learning
  models, code-generation models, retrieval-augmented systems);
* the removal or alteration of authorship, copyright, or licensing notices.

Requests for any use beyond the permissions enumerated above must be
addressed in writing to the author; such requests will be considered on a
case-by-case basis.

This notice is provided in good faith and is not intended to be exhaustive;
no clause of this section shall be construed to grant, by implication,
estoppel, or otherwise, any licence under any patent, trademark, copyright,
or other intellectual property right, except as explicitly stated above.

</details>
