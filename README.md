# cascading-failure-prediction

Graph-aware machine learning for **proactive** cascading-failure prediction in cloud microservices. Instead of waiting for threshold-based alerts to fire *after* a failure has propagated, this project uses live service-dependency-graph features and two ML models (Random Forest + LSTM) to forecast **which service will fail next** and **how many seconds earlier** the warning arrives compared with standard Prometheus threshold alerting. The research artefact is a fully reproducible open dataset of 80 chaos-engineering experiments on a public Kubernetes benchmark — a response to the reproducibility gap in current microservice-reliability literature.

![Python](https://img.shields.io/badge/python-3.11-blue)
![Kubernetes](https://img.shields.io/badge/kubernetes-1.29-326CE5)
![Azure AKS](https://img.shields.io/badge/cloud-Azure%20AKS-0078D4)
![License](https://img.shields.io/badge/license-Apache%202.0-green)
![Status](https://img.shields.io/badge/status-in%20progress-orange)

---

## Architecture

```
┌─────────────────────────────────────────────────────────────┐
│                   Layer 4 — Dashboard                       │
│         Grafana + custom Python API (risk scores)           │
└──────────────────────────┬──────────────────────────────────┘
                           │ failure probabilities per service
┌──────────────────────────┴──────────────────────────────────┐
│               Layer 3 — Prediction Engine                   │
│    Random Forest │ LSTM │ NetworkX graph features           │
└──────────────────────────┬──────────────────────────────────┘
                           │ metrics + graph features
┌──────────────────────────┴──────────────────────────────────┐
│                Layer 2 — Observability                      │
│   Prometheus (5s) │ OpenTelemetry (traces) │ Grafana        │
└──────────────────────────┬──────────────────────────────────┘
                           │ scrape + traces
┌──────────────────────────┴──────────────────────────────────┐
│                Layer 1 — Infrastructure                     │
│  Azure AKS │ Online Boutique (11 svc) │ Chaos Mesh │ k6     │
└─────────────────────────────────────────────────────────────┘
```

---

## Key results

> **Warning lead time: TBD seconds** (measurement in progress).
> Experiments are run, models are trained, and the lead-time headline number is published here once the 80-experiment dataset is complete.

| Approach | Precision | Recall | F1 | Median warning lead time (s) |
|---|---|---|---|---|
| Threshold alerting (baseline) | TBD | TBD | TBD | 0 (reference) |
| Random Forest + graph features | TBD | TBD | TBD | TBD |
| LSTM + graph features | TBD | TBD | TBD | TBD |

Full result methodology and per-scenario breakdown: see [Results](../../wiki/Results).

---

## How to reproduce

```bash
# 1 — Clone and install
git clone https://github.com/GUNA123456/cascading-failure-prediction.git && cd cascading-failure-prediction && pip install -r requirements.txt

# 2 — Deploy the testbed on AKS (creates cluster, installs Online Boutique + Chaos Mesh + Prometheus + Grafana + OpenTelemetry)
make deploy

# 3 — Run all 80 experiments, train models, write results
make reproduce
```

Full details and prerequisites: [Getting Started](../../wiki/Getting-Started).

---

## Full documentation

See the **[project wiki](../../wiki)** for complete documentation:

- [Home](../../wiki/Home) — project overview and navigation
- [Research Question](../../wiki/Research-Question) — aim, objectives, hypothesis
- [Architecture](../../wiki/Architecture) — four-layer system design
- [Dataset](../../wiki/Dataset) — 65,000-row open labelled dataset
- [Experiment Design](../../wiki/Experiment-Design) — chaos scenarios and controls
- [Tech Stack](../../wiki/Tech-Stack) — every tool, pinned versions
- [Getting Started](../../wiki/Getting-Started) — prerequisites, install, reproduce
- [ML Models](../../wiki/ML-Models) — Random Forest + LSTM details
- [Results](../../wiki/Results) — metrics, plots, statistical tests
- [FAQ](../../wiki/FAQ) — common questions
- [References](../../wiki/References) — bibliography
- [Supervisor Notes](../../wiki/Supervisor-Notes) — academic context
- [Changelog](../../wiki/Changelog) — release history

---

## Citation

If you use this dataset or codebase in your own research, please cite:

```bibtex
@mastersthesis{pesari2026cascading,
  title        = {AI-Assisted Cascading Failure Prediction in Cloud Microservices
                  Using Dependency Graph Analysis},
  author       = {Pesari, Gunadeep},
  school       = {Nottingham Trent University},
  year         = {2026},
  type         = {MSc Dissertation},
  note         = {MSc Cloud and Enterprise Computing},
  url          = {https://github.com/GUNA123456/cascading-failure-prediction}
}
```

Harvard style:

> Pesari, G. (2026) *AI-Assisted Cascading Failure Prediction in Cloud Microservices Using Dependency Graph Analysis*. MSc Dissertation. Nottingham Trent University. Available at: https://github.com/GUNA123456/cascading-failure-prediction

---

## License

Code: **Apache 2.0** — see [LICENSE](LICENSE). Dataset: **CC-BY 4.0**. Use freely, cite when publishing.

---

## Author

**Gunadeep Pesari** · MSc Cloud and Enterprise Computing · Nottingham Trent University · Supervisor: Dr Jon Robinson · Module: COMP40311 Major Project / COMP40321 Research Methods.
# cascading-failure-prediction
