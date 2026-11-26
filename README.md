# PQ-FL-IDS: Post-Quantum Safe Federated Intrusion Detection for 6G Edge Networks

[![ACM DL](https://img.shields.io/badge/ACM%20DL-10.1145%2F3842721.3850217-0085CA.svg)](https://doi.org/10.1145/3842721.3850217)
[![Python](https://img.shields.io/badge/Python-3.10-blue.svg)](https://www.python.org/downloads/release/python-3100/)
[![TensorFlow](https://img.shields.io/badge/TensorFlow-2.15.0-orange.svg)](https://www.tensorflow.org/)
[![Flower](https://img.shields.io/badge/Flower-v1.7.0-green.svg)](https://flower.dev/)
[![NIST FIPS 203](https://img.shields.io/badge/PQC-ML--KEM--512%20(FIPS%20203)-purple.svg)](https://csrc.nist.gov/pubs/fips/203/final)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

> **Published at CyberNet 2026 (co-located with ACM MobiHoc '26, Tokyo, Japan)**  
> *PQ-FL-IDS: A Post Quantum Safe Federated Edge Intrusion Detection Scheme underlying 6G*  
> **Paper (ACM Digital Library):** [https://doi.org/10.1145/3842721.3850217](https://doi.org/10.1145/3842721.3850217)

---

## Overview

PQ-FL-IDS is a post-quantum safe, differentially private federated Intrusion Detection System (IDS) for 6G edge networks that integrates **real (non-simulated) NIST FIPS 203 ML-KEM-512** with **Differentially Private Stochastic Gradient Descent (DP-SGD)**, validated across two IoT security benchmarks.

In 6G edge networks, federated learning allows intrusion detection models to train across distributed edge nodes without centralising raw traffic. However, the model updates exchanged during federation remain vulnerable to **harvest-now-decrypt-later** attacks from future quantum-capable adversaries as well as sample-level inference by an honest-but-curious aggregator. PQ-FL-IDS addresses this with:

- **ML-KEM-512** (NIST FIPS 203) + **HKDF-SHA256** + **AES-256-GCM** hybrid encryption of every model update
- **Per-round ephemeral keypairs** (with immediate secret-key deletion) providing Perfect Forward Secrecy (PFS)
- **DP-SGD** with formal Rényi Differential Privacy (RDP) accounting to bound record-level leakage
- **<0.003% cryptographic overhead** relative to training time and **0% PQC accuracy penalty**

---

## Key Results

All results are averaged over **5 independent runs × 40 FL rounds × 3 conditions**:

| Condition | Description |
|-----------|-------------|
| **A** | Baseline FL (no encryption, no DP) |
| **B** | ML-KEM-512 + AES-256-GCM (with per-round PFS) |
| **C** | ML-KEM-512 + AES-256-GCM + DP-SGD (σ=1.1, C=1.0, δ=10⁻⁵) |

### ToN-IoT — 1D-CNN + FedAvg (4-class, 2-client)

| Metric | A | B | C |
|--------|---|---|---|
| Accuracy (R40) | 0.9755 ± 0.0005 | 0.9755 ± 0.0005 | 0.9670 ± 0.0010 |
| PQC overhead | — | 0.500 ± 0.058 ms | 0.460 ± 0.040 ms |
| PQC overhead (%) | — | 0.002% | 0.002% |
| Payload size | 235.3 KB | 236.8 KB (+1.5 KB) | 236.8 KB (+1.5 KB) |
| ε (R40) | — | — | 1.263 (q = 0.00348) |

### CICIoT2023 — MobileNetV2-1D + FedProx (7-class, 2-client)

| Metric | A | B | C |
|--------|---|---|---|
| Accuracy (R40) | 0.7612 ± 0.0071 | 0.7699 ± 0.0024 | 0.4199 ± 0.0369 |
| PQC overhead | — | 1.497 ± 1.107 ms | 0.989 ± 0.194 ms |
| PQC overhead (%) | — | 0.001% | 0.001% |
| Payload size | 739.4 KB | 742.9 KB (+3.5 KB) | 742.9 KB (+3.5 KB) |
| ε (R40) | — | — | 0.912 (q = 0.000914) |

### Scalability (5-client Topology, E = 2 local epochs)

- **ToN-IoT (5-client):** PQC overhead remains at **0.002%** (0.484 ms in Cond. B; 0.508 ms in Cond. C), and Condition C reaches **0.9692 ± 0.0025** accuracy. Cumulative ε rises from 1.263 to **3.071** due to a higher subsampling rate (`q = 0.00871`) and `E = 2` local epochs.
- **CICIoT2023 (5-client):** PQC overhead remains at **0.001%** (1.662 ms in Cond. B; 1.855 ms in Cond. C), and Condition C reaches **0.465 ± 0.053** accuracy at **ε = 2.130** (`q = 0.00320`).

### Privacy–Utility Tradeoff (CICIoT2023, 2-client)

| σ | Local Epochs (E) | ε (R40) | Accuracy | Privacy Regime |
|---|------------------|---------|----------|----------------|
| 1.1 | 1 | 0.912 | 0.420 ± 0.037 | Strong (ε < 3) ✅ |
| 0.8 | 2 | 2.412 | 0.490 ± 0.035 | Strong (ε < 3) ✅ |
| 0.5 | 2 | 12.554 | 0.530 ± 0.034 | Weak |
| 0.3 | 2 | 139.484 | 0.586 ± 0.016 | Nominal only |

**Recommended operating range: σ = 0.8–1.1, ε = 0.9–2.4.**

---

## Architecture

Each FL round follows four stages (Algorithm 1):

```
Server                              Client k
──────                              ────────
KeyGen() → (pk_t, sk_t)
Broadcast pk_t, w(t)        ──────►
                                    Train with DP-SGD
                                    Encaps(pk_t) → (ct_k, ss_k)
                                    HKDF-SHA256(ss_k) → sym_key
                                    AES-256-GCM.Encrypt(sym_key, w_k)
                            ◄──────  Send (ct_k, enc_k)
Decaps(sk_t, ct_k) → ss_k
Decrypt → w_k
Aggregate (FedAvg / FedProx)
DELETE sk_t  ← PFS
Update RDP accountant
```

DP-SGD is applied **strictly before** encryption — the payload is already privacy-bounded before entering the communication channel.

---

## Tech Stack

| Component | Choice | Version |
|-----------|--------|---------|
| Language | Python | 3.10 (strict — liboqs incompatible with 3.12) |
| Federated Learning | Flower / gRPC | v1.7.0+ |
| ML Framework | TensorFlow / Keras | 2.15.0 |
| Post-Quantum Crypto | liboqs (C library) | v0.15.0-rc1 |
| PQC Python bindings | liboqs-python | v0.14.0 |
| PQC Algorithm | ML-KEM-512 (NIST FIPS 203) | — |
| Symmetric cipher | AES-256-GCM (`cryptography.hazmat`) | — |
| Differential Privacy | `tensorflow-privacy` | 0.9.0 |
| Privacy Accounting | `dp_accounting.rdp.RdpAccountant` | — |
| Hardware | AMD Ryzen 9 6900HX, 16 GB DDR5 | CPU-only† |

†RTX 3070 Ti GPU present on host but intentionally unused — CPU-only execution approximates GPU-less edge hardware.

> **Note:** `liboqs` C v0.15.0-rc1 and Python bindings v0.14.0 have a known version mismatch. Both implement the NIST FIPS 203 final standard and the warning is non-blocking.

---

## Datasets

Neither dataset is included in this repository. Download and preprocess separately.

### ToN-IoT
- Source: [UNSW Sydney ToN-IoT](https://research.unsw.edu.au/projects/toniot-datasets)
- 36,714 rows, 19 features, 4 classes (capped at 10,000 samples/class; C&C minority class has 6,714 rows)
- Preprocess: `python preprocess.py`

### CICIoT2023
- Source: [CIC IoT Dataset 2023](https://www.unb.ca/cic/datasets/iotdataset-2023.html)
- 70,000 rows, 39 features, 7 balanced classes (10,000 samples/class)
- Preprocess: `python preprocess_ciciot2023.py`

Both preprocessing scripts use **Dask streaming** to respect RAM constraints — never load the full dataset into memory.

---

## Installation

### Prerequisites

- Python 3.10 (strictly — not 3.11 or 3.12)
- `liboqs` C library v0.15.0-rc1 built and installed
- WSL2 Ubuntu 22.04 recommended (development environment)

### liboqs C Library

```bash
sudo apt install cmake gcc ninja-build libssl-dev
git clone --branch 0.15.0-rc1 [https://github.com/open-quantum-safe/liboqs.git](https://github.com/open-quantum-safe/liboqs.git)
cd liboqs && mkdir build && cd build
cmake -GNinja -DOQS_MINIMAL_BUILD=ON ..
ninja && sudo ninja install
```

### Python Environment

```bash
python3.10 -m venv venv_pq
source venv_pq/bin/activate
pip install -r requirements.txt
pip install liboqs-python==0.14.0
```

### Verify PQC Setup

```bash
cd src
export PYTHONPATH=.
python -c "import oqs; kem = oqs.KeyEncapsulation('ML-KEM-512'); print('ML-KEM-512 OK')"
```

---

## Usage

All commands run from the `src/` directory with `PYTHONPATH=.`:

```bash
cd src
export PYTHONPATH=.
```

### Single Benchmark Run

```bash
# ToN-IoT, 2 clients, 40 rounds
python benchmark_runner.py \
    --dataset toniot \
    --num-clients 2 \
    --num-rounds 40 \
    --noise-multiplier 1.1

# CICIoT2023, 2 clients, 40 rounds
python benchmark_runner.py \
    --dataset ciciot2023 \
    --num-clients 2 \
    --num-rounds 40 \
    --noise-multiplier 1.1
```

### Full 5-Run Benchmark (Paper Results)

```bash
nohup python -u benchmark_runner.py \
    --dataset toniot \
    --num-clients 2 \
    --num-rounds 40 \
    --num-runs 5 \
    --noise-multiplier 1.1 \
    > benchmark_toniot.log 2>&1 &
```

### Privacy–Utility Tradeoff Sweep

*(Note: In the paper, σ = 1.1 uses 1 local epoch while σ ∈ {0.8, 0.5, 0.3} use 2 local epochs.)*

```bash
for sigma in 1.1 0.8 0.5 0.3; do
    python benchmark_runner.py \
        --dataset ciciot2023 \
        --num-clients 2 \
        --num-rounds 40 \
        --noise-multiplier $sigma
done
```

### Custom Data Path

```bash
python benchmark_runner.py \
    --dataset toniot \
    --data-path /path/to/custom/toniot_balanced.parquet \
    --noise-multiplier 1.1
```

---

## Project Structure

```
quantum-safe-ids/
├── src/
│   ├── benchmark_runner.py       # Orchestrates multi-run experiments
│   ├── server_node.py            # Flower server: keypair gen, aggregation, PFS
│   ├── fl_core/
│   │   └── edge_client.py        # Flower client: DP-SGD + ML-KEM encapsulation
│   ├── pqc_utils.py              # ML-KEM-512 + AES-256-GCM hybrid encryption
│   ├── kyber_manager.py          # Per-round ephemeral keypair management
│   ├── ids_cnn.py                # 1D-CNN for ToN-IoT
│   ├── mobilenet_ids.py          # MobileNetV2-1D (LayerNorm) for CICIoT2023
│   └── data_streamer.py          # Dask-based streaming data loader
├── notebooks/
│   └── 2_0-Feature-Engineering.ipynb
├── models/
│   └── v1_baselines/
├── preprocess.py                 # ToN-IoT preprocessing
├── preprocess_ciciot2023.py      # CICIoT2023 preprocessing
├── requirements.txt
└── .gitignore
```

---

## Reproducing Paper Results

The exact results in the paper require:

- 5 independent runs per condition
- 40 FL rounds per run
- 3 conditions: A (baseline), B (PQC only), C (PQC + DP-SGD)
- DP params: `σ = 1.1`, `clip C = 1.0`, `δ = 1e-5`, batch size `b = 32`
- Privacy accounting: `dp_accounting.rdp.RdpAccountant` with `SelfComposedDpEvent`

> **Important:** Do not use `compute_dp_sgd_privacy` — it is broken in `tensorflow-privacy` 0.9.x. All privacy accounting uses `RdpAccountant` directly.

Expected runtimes on AMD Ryzen 9 6900HX (CPU-only):
- ToN-IoT: ~25 s/round → ~17 hours for a full 5 × 40 × 3 run
- CICIoT2023: ~150 s/round → ~100 hours for a full 5 × 40 × 3 run

Run with `nohup` and log output for overnight execution.

---

## Implementation Notes

### Why LayerNorm Instead of BatchNorm

MobileNetV2-1D uses `LayerNormalization` throughout instead of `BatchNorm`. BatchNorm statistics couple per-sample gradients across minibatches, which invalidates the per-sample gradient isolation required by DP-SGD and destabilizes federated aggregation. In preliminary experiments, BatchNorm produced a **~31% accuracy ceiling**; replacing it with LayerNorm resolved both issues and restored ~77% non-DP convergence (0.7699 at Round 40).

### Why ε Scales with Client Count

With fixed DP hyperparameters, ε grows faster at 5 clients (`ε = 3.071` on ToN-IoT) than at 2 clients (`ε = 1.263`). This is driven by the larger subsampling rate `q = b / n_k` — splitting a fixed dataset across more clients shrinks per-client partitions `n_k`, increasing `q` and weakening privacy amplification by subsampling (compounded by `E = 2` local epochs in the 5-client runs). In physical 6G deployments where each device generates independent local traffic, per-device `q` remains stable regardless of federation size.

### Perfect Forward Secrecy

The server generates a **fresh ML-KEM-512 keypair every round** and deletes the private key (`sk_t`) immediately after aggregation. Compromise of one round's key reveals nothing about past or future rounds.

---

## Comparison with Related Work

| Framework | Real PQC | DP | Per-Round PFS | PQC Overhead |
|-----------|----------|----|---------------|--------------|
| **PQ-FL-IDS (ours)** | ✅ ML-KEM-512 | ✅ ε=0.9–2.4 | ✅ | **0.001%–0.002% (<0.003%)** |
| Nayak et al. (SPCSJ 2025) | ✅ Kyber+Dilithium | ✅ | ❌ | 18.7% |
| Beskar / Zhang et al. (IEEE TDSC 2025) | ✅ Static lattice key | ✅ | ❌ | not reported |
| Edge-QSFL (IEEE TCE 2026) | ❌ Qiskit-simulated | ✅ | ❌ | not reported |

PQ-FL-IDS achieves **9,350× lower PQC overhead** than Nayak et al. (0.002% vs. 18.7%).

---

## Citation

If you use this codebase or build upon PQ-FL-IDS, please cite our ACM MobiHoc '26 (CyberNet Workshop) paper:

```bibtex
@inproceedings{lucky2026pqflids,
  author    = {Lucky, Husain and Bhattacharya, Pronaya and Chen, Mu-Yen and Chui, Kwok Tai and Gupta, Brij B. and Gadekallu, Thippa Reddy},
  title     = {PQ-FL-IDS: A Post Quantum Safe Federated Edge Intrusion Detection Scheme underlying 6G},
  year      = {2026},
  isbn      = {979-8-4007-2975-1},
  publisher = {Association for Computing Machinery},
  address   = {New York, NY, USA},
  url       = {[https://doi.org/10.1145/3842721.3850217](https://doi.org/10.1145/3842721.3850217)},
  doi       = {10.1145/3842721.3850217},
  booktitle = {The Twenty-seventh International Symposium on Theory, Algorithmic Foundations, and Protocol Design for Mobile Networks and Mobile Computing (MobiHoc '26)},
  numpages  = {6},
  location  = {Tokyo, Japan}
}
```

---

## License

MIT License — see [LICENSE](LICENSE) for details.

---

## Acknowledgements

- **Authors & Supervision:** Husain Lucky and Dr. Pronaya Bhattacharya (Amity University Kolkata), Mu-Yen Chen (NCKU), Kwok Tai Chui (HKMU), Brij B. Gupta (Asia University / VIZJA University), and Thippa Reddy Gadekallu (LPU)
- **Funding:** Supported by the National Science and Technology Council (NSTC), Taiwan, under Grant No. 115-2221-E-468-009
- [Open Quantum Safe (`liboqs`)](https://openquantumsafe.org/) for ML-KEM-512 implementation
- [Flower Federated Learning Framework](https://flower.dev/)
- [TensorFlow Privacy](https://github.com/tensorflow/privacy) for DP-SGD
