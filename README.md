# Hi, I'm Aitor Ruiz Rodríguez

**Applied Physicist · M.Sc. in Photonics · Instrumentation, Scientific Software & Industrial AI**

I am a physicist specialising in photonics, optical spectroscopy, and scientific software engineering at the **GELP Research Group (University of Oviedo)**. My work bridges physical instrumentation, experimental validation, automated testing, and quantitative modelling.

---

### Core Technical Focus

- **Instrumentation & Hardware Automation:** Python control and asynchronous hardware–software orchestration on **Raspberry Pi** (peristaltic pumps via **Modbus RTU**, **GPIO** valves, 6-way encoder multi-position valves and XYZ stages via Duet, StellarNet spectrometers), including pump–valve safety interlocks and interrupted sequence/calibration recovery.
- **Automated Testing, Scripting & Cloud:** Automated test suites in Python using **`unittest` / `unittest.mock`** and **`pytest`** (including `monkeypatch` and Flask `test_client`), Git version control, Linux workflows, **Bash** deployment/launch scripts, **Flask**, **DuckDB**, **Docker**, **Google Cloud Run**, **Firestore**, and **BigQuery**.
- **Quantitative Modelling & Experimental Validation:** Neural network and **PCA** models in **MATLAB** reducing 1,024 spectral inputs to three wavelength groups (`LOD < 1 ppm`), alongside matrix-effect analysis and experimental recovery validation against laboratory mass spectrometry (**ID-ICP-MS**) reference measurements.
- **Simulation & Industrial R&D:** Monte Carlo PET simulations for non-pure beta emitters in **GATE** (**I3M**), parallel execution of thousands of Monte Carlo simulations on the **UPV** cluster using Linux deployment scripts (Master's thesis), and material characterisation using **LIBS** and **LA-ICP-ToF-MS** in collaboration with industrial partners (**KHYS Group**).

---

### Background & Experience

- **GELP Research Group, University of Oviedo** *(Started Sep 2025)* — Project Researcher: portable plasma spectroscopy automation on Raspberry Pi, validation against ID-ICP-MS, neural network/PCA modelling in MATLAB, and contributions to collaborative Docker/Flask spectroscopic and cloud quantification platforms.
- **Instituto de Instrumentación para Imagen Molecular (I3M)** *(Nov 2024 – Sep 2025)* — Applied Physics Researcher: GATE simulations for non-pure beta PET emitters under Git version control.
- **Know How Innovative Solutions (KHYS Group)** *(Oct 2023 – Mar 2024)* — Applied Physics Researcher: LIBS and LA-ICP-ToF-MS material characterisation and university–industry liaison.
- **Education:** M.Sc. in Advanced Physics (Photonics), University of Valencia (2024–2025) · B.Sc. in Physics, University of Oviedo (2019–2024).

---

### Open-Source Portfolio

My active research repositories with the University of Oviedo are currently **private** to protect laboratory datasets, unpublished manuscripts, and internal infrastructure. I am preparing clean, public **synthetic-data editions** with automated CI test suites:

- `spectral-platform-demo` *(in preparation)* — Sanitised spectral ingestion, Flask/DuckDB web service, Docker packaging, and `pytest` suite with synthetic spectra.
- [`scgd-hardware-control-sim`](https://github.com/ruizaitor/scgd-hardware-control-sim) ([**Official Live Web Portal (QC Trials)**](https://lab-portal-474692018619.europe-west1.run.app/)) — Hardware-free Tkinter instrument-control UI demo mirroring the real SCGD-OES desktop application (Manual, Sample Test, Schedule Testing, Settings), paired with simulated hardware drivers, local BigQuery/Firestore upload & verification simulation, sequence recovery workflows, and `unittest`/Xvfb CI.

---

### Languages & Contact

- **Languages:** Spanish (native) · English (B2) · German (B2) · Basque (B1)
- **LinkedIn:** [Aitor Ruiz Rodríguez](https://www.linkedin.com/in/aitor-ruiz-rodr%C3%ADguez-a49859280/)
- **Email:** [aitorruizroguez@gmail.com](mailto:aitorruizroguez@gmail.com)