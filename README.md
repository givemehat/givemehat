# Rajnish Singh

**Undergraduate Researcher in Applied ML, Quantum Systems & Cloud-Native Infrastructure**  
B.Tech Computer Science & Engineering, Gautam Buddha University (2024–2028)

[Portfolio](https://givemehat.github.io/portfolio-website/portfolio.html) · [Google Scholar](https://scholar.google.com/citations?user=hU_r6MEAAAAJ) · [ORCID](https://orcid.org/0009-0000-7691-3939) · [LinkedIn](https://linkedin.com/in/rajnish-singh-a9a61022a) · [GitLab](https://gitlab.com/givemehat) · [Kaggle](https://www.kaggle.com/sirrajnish) · [PyPI](https://pypi.org/project/raj-devpulse-cli/) · [Email](mailto:rajnisihsingh@gmail.com)

---

### Experience & Recognition

- **AI/ML Research Intern** · _Technology Innovation Hub (TIH), IIT Guwahati_ (`Jun 2026 – Dec 2026`)  
  Built PyTorch training pipelines with custom augmentations (26% faster epochs, +4.2% validation accuracy) and an ONNX FP16 temporal convolutional network (TCN) for AUV battery SOH/RUL prediction (0.38 ms inference, 214 kB) under strict cell-disjoint splits.
- **IBM Qiskit Advocate** · _IBM Quantum_ (`Mar 2026 – Present`)  
  Benchmarked parameterized quantum circuits (VQC) and quantum kernel SVMs (QSVC) against classical baselines under NISQ depolarizing, thermal relaxation, and readout noise channels using Qiskit Primitives.
- **Quantitative Research & Competitions** · _WorldQuant BRAIN & Kaggle_  
  Gold-level quantitative researcher at WorldQuant BRAIN. On [Kaggle](https://www.kaggle.com/sirrajnish), ranked 989 / 7,142 (Top 14%) in Google's Gemma 4 Developer Agent Competition and 254 / 1,070 in Predicting Soil Grain Size Distributions.

---

### Verified Open-Source Contributions

- **IBM Qiskit (`Qiskit/qiskit-ibm-runtime`):** Merged typing cleanup ([#3610](https://github.com/Qiskit/qiskit-ibm-runtime/pull/3610)), plus reported and opened fix ([#3622](https://github.com/Qiskit/qiskit-ibm-runtime/issues/3622), [#3623](https://github.com/Qiskit/qiskit-ibm-runtime/pull/3623)) for `BlockBasePadder._get_node_duration` `AttributeError` on missing target properties.
- **CNCF OpenTelemetry:** 9 merged PRs across `opentelemetry-go` and `opentelemetry-go-contrib` covering OTLP exporters, SDK metrics, AWS resource detectors (Lambda, Elastic Beanstalk), and X-Ray config.
- **CNCF Meshery & Layer5:** Merged PRs in `meshery/meshery` ([#24638](https://github.com/meshery/meshery/pull/24638), [#24480](https://github.com/meshery/meshery/pull/24480)) and `layer5io/layer5` ([#8494](https://github.com/layer5io/layer5/pull/8494)); [Layer5 Design Pioneer](https://cloud.layer5.io/user/fc0a9c0a-fd2d-49ba-ab30-76591a6f8ea0?tab=badges) badge.
- **GitLab Ecosystem:** [GitLab Level 2 Contributor](https://contributors.gitlab.com/users/44878715) (560 pts, 55 reward credits), with active contributions across `gitlab-org/gitlab`, `gitlab-org/gitlab-runner`, `gitlab-org/ops/registry-conformance` ([!550](https://gitlab.com/gitlab-org/ops/registry-conformance/-/merge_requests/550) approved), `gitlab-org/terraform-provider-gitlab`, and `gitlab-org/quality/triage-ops`.
- **OpenBB, MCP & Verifiable AI:** Merged FastAPI validation fix ([#7842](https://github.com/OpenBB-finance/OpenBB/pull/7842)) in `OpenBB-finance/OpenBB`; MCP `repo_path_warning` fix carried & merged in `CodeGraphContext/CodeGraphContext` ([#1965](https://github.com/CodeGraphContext/CodeGraphContext/pull/1965), carrying #1935); receipt-bundle authorization fix merged in `HiveForensics-AI/knolo-core` ([#680](https://github.com/HiveForensics-AI/knolo-core/pull/680)).
- **Stellar / Soroban:** 19 merged PRs in Stellar Wave 11 plus 3/3 merged PRs in Stellar Wave 12 (`trustpay-escrow`: [#508](https://github.com/trustpay-escrow/trustpay-escrow/pull/508), [#509](https://github.com/trustpay-escrow/trustpay-escrow/pull/509), [#510](https://github.com/trustpay-escrow/trustpay-escrow/pull/510) — 600 pts).

---

### Selected Projects

| Quantitative Finance & Quantum Systems                                                                                                                                                                                                                                    | Security, Edge AI & Systems                                                                                                                                                                                                                                           |
| ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **[Quantum Dissipative Market Simulator (QDMS)](https://github.com/givemehat/qdms-quantum-market-simulator)**<br/>Models liquidity cascades via the Lindblad Master Equation in QuTiP with a FastAPI + React 19 dashboard (3.4x faster VaR convergence than Monte Carlo). | **[INDRAMESH](https://github.com/givemehat/INDRAMESH)**<br/>Post-quantum cryptographic risk scanner evaluating migration urgency via Mosca's Theorem against NIST FIPS 203/204 and emitting CycloneDX CBOMs (SIH Rank 1/80).                                          |
| **[NIFTY Volatility & Options Engine](https://givemehat.github.io/nifty-volatility-options-engine/)**<br/>Benchmarks HAR, Sector-HAR, PCA, and LightGBM over 3+ years of 5-min tick data with Diebold-Mariano tests and a DuckDB screener (<15 ms).                       | **[Multi-Sensor Neural Docking](https://github.com/givemehat/efficient-neural-docking)**<br/>INT8 quantized multi-sensor fusion and TinyML neural docking pipeline for resource-constrained aerial platforms ([Zenodo DOI](https://doi.org/10.5281/zenodo.24183694)). |
| **[Quantum Classifier Noise Resilience](https://github.com/givemehat/Noise_Resilience_Quantum_Classifiers)**<br/>Controlled empirical study comparing VQC and QSVC under depolarizing, thermal relaxation, and readout noise channels in Qiskit 2.x.                      | **[HyPQ-Mess](https://github.com/givemehat/quantum-project-1)**<br/>Hybrid post-quantum authenticated messaging protocol combining X25519, NIST ML-KEM-768 (Kyber), and AES-256-GCM.                                                                                  |

---

### Publications & Preprints

- **Efficient Multi-Sensor Neural Docking for Resource-Constrained Autonomous Systems: An Empirical Study on Aerial Platforms** — Rajnish Singh, Himanshu Patel · _Zenodo Open Research, Nov 2026_ · [DOI: 10.5281/zenodo.24183694](https://doi.org/10.5281/zenodo.24183694)
- **A Comparative Analysis of Variational and Kernel Quantum Classifiers Under Depolarizing Gate Stress in IBM Qiskit 2.5.2** — Rajnish Singh, Dr. Rakesh Kumar (GBU) · _Submitted to a peer-reviewed journal (minor revision received)_
- **Uncertainty-Aware Battery Health Prognostics for Autonomous Underwater Vehicles** — Rajnish Singh, Dr. Rakesh Kumar (GBU) · _Manuscript in preparation_
- **Safe Reinforcement Learning for Autonomous Aerial Navigation** — Rajnish Singh (mentored by Dr. Navneet Garg, NIT Delhi) · _Ongoing research_

---

### Technical Stack

- **Languages:** Python, Go, C++, TypeScript/JavaScript, Rust, Java, SQL
- **ML & Quantum:** PyTorch, TensorFlow, Scikit-learn, LightGBM, ONNX Runtime, Qiskit, QuTiP, OpenCV, DuckDB
- **Systems & Web:** FastAPI, React 19, Vue 3, Docker, Linux, GitHub Actions, PyTest, Jest, Stellar Soroban
