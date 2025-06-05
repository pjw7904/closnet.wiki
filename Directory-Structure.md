
## Repository tour

> **TL;DR**  
> `python -m closnet` → parses CLI + JSON → builds a folded-Clos topology → autogenerates per-node configs → boots Mininet with protocol-specific switch subclasses → *(optional)* runs an experiment harness → produces logs & metrics.

---

### 1  Top level

| Path | Purpose |
|------|---------|
| **`closnet/`** | Importable Python package – all runtime code lives here |
| **`docs/`** | Sphinx-based developer docs & architecture diagrams |
| **`test/`** | Pytest suites and miniature topologies for CI |
| `install.sh` / `prep.sh` | Convenience scripts: dependency install & cleanup |
| `compile_mtp.sh` | Builds the native Meshed Tree Protocol (MTP) daemon |
| `experiment.json` | Minimal example of an experiment spec |
| `requirements.txt` | Pinned Python dependencies |

---

### 2  `closnet/` – core package

| File | Role |
|------|------|
| `__main__.py` | CLI entry point – chooses *interactive* vs *experiment* mode |
| `ConfigParser.py` | Merges CLI flags & JSON, validates parameters |
| `ClosGenerator.py` | Builds folded-Clos graphs with NetworkX |
| `NodeConfigGenerator.py` | Renders Mako templates into per-node configs |
| `TrafficGenerator.py` | Wrapper around `iperf` + `tshark` for synthetic traffic |
| `Experiment.py` | Injects failures, timestamps events, copies logs |
| `ExperimentAnalysis.py` | Common analysis helpers |

*(Switch subclasses such as `BGPSwitch.py` and `MTPSwitch.py` also live here; they launch protocol daemons inside their own namespaces.)*

---

### 3  `closnet/protocols/` – pluggable control planes

