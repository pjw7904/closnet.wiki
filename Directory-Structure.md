
## Repository tour

> **What to Know Quickly (TL;DR)**  
> `python -m closnet` → parses CLI or JSON depending on the mode run → builds a folded-Clos topology → autogenerates per-node configs → boots Mininet with protocol-specific switch → *(optional)* runs an experiment harness → produces logs & metrics.

---

### 1  Top level

| Path | Purpose |
|------|---------|
| **`closnet/`** | Importable Python package – all runtime code lives here. |
| **`docs/`** | Currently architecture diagrams, any formal code documentation would also go here. |
| **`test/`** | Basic Mininet tests for custom switches, nothing protocol-related. |
| `install.sh` / `prep.sh` | Convenience scripts: dependency install & cleanup. |
| `compile_mtp.sh` | Another convenience script: builds the Meshed Tree Protocol (MTP) daemon and places it in the correct location. |
| `experiment.json` | Example of an experiment file. |
| `requirements.txt` | Python dependencies for Closnet installation. |

---

### 2  `closnet/` – core package

| File | Role |
|------|------|
| `__main__.py` | Program entry point – runs in *interactive* or *experiment* mode and utilizes other Closnet code to build the network and the per-node configuration |
| `ConfigParser.py` | Parses CLI flags for interactive mode & JSON for experiment mode, validates parameters |
| `ClosGenerator.py` | Builds folded-Clos graphs using the NetworkX package and supplied user input |
| `NodeConfigGenerator.py` | Renders Mako templates into per-node configuration files that are installed on the Mininet switches. |
| `TrafficGenerator.py` | Wrapper around `scapy` + `tshark` for testing client traffic |

---

### 3  `closnet/protocols/` – Pluggable Control Planes
```
protocols/
├── bgp/
│ ├── config/ BGPClosConfig.py
│ ├── mininet_switch/ BGPSwitch.py
│ ├── analysis/ BGPAnalysis.py
│ └── templates/ bgp_conf.mako
└── mtp/
├── config/ MTPClosConfig.py
├── mininet_switch/ MTPSwitch.py
├── analysis/ MTPAnalysis.py
└── templates/ mtp_conf.mako
```

* **Extensible design** – add another protocol by duplicating the folder pattern (e.g., `ospf/`) and wiring it into `__main__.py`.

---

### 4  `closnet/templates/`

Protocol-agnostic Mako templates (e.g., a base FRR skeleton) shared across implementations.  
Protocol-specific templates live alongside their respective protocol.

---

### 5  `docs/` and `test/`

* **`docs/`** – Build with `make html` for browsable API docs and diagrams.  
* **`test/`** – Fast CI tests that spin up tiny two-tier fabrics.

---

### How it all fits together

1. **Configuration**  
   CLI flags and/or JSON → `ConfigParser` → argparse namespace.

2. **Topology build**  
   A `<Protocol>ClosConfig` subclass (`BGPClosConfig`, `MTPClosConfig`, …) calls `ClosGenerator` to lay out the folded-Clos graph and populate node metadata.

3. **Config rendering**  
   `NodeConfigGenerator` walks the graph and expands per-node templates into `/tmp/*.conf`.

4. **Mininet boot**  
   Switch subclasses (`BGPSwitch`, `MTPSwitch`, …) start the appropriate daemons (FRRouting, native MTP binary) inside their namespaces and load those configs.

5. **Experiment mode (optional)**  
   `Experiment.py` disables an interface, waits for reconvergence, gathers logs.  
   Protocol-specific `*Analysis.py` modules compute convergence time, blast radius, and traffic loss.

6. **Results**  
   Logs and metrics land in `logs/<protocol>_<topology>_<timestamp>/`—ready for plotting or inclusion in papers.