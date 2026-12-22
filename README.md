<p align="center">
  <img src="./assets/hero-banner.svg" alt="R Anish Reddy — AI & Data Science Engineer, B.Tech AI & Data Science, IIIT Bangalore" width="100%" />
</p>

<p align="center">
  <a href="https://linkedin.com/in/anish-reddy-r-8a6243329">
    <img src="https://img.shields.io/badge/LinkedIn-Connect-8A1C32?style=for-the-badge&amp;labelColor=181B22&amp;logo=linkedin&amp;logoColor=E5A9B7" alt="LinkedIn" />
  </a>
  <a href="https://ieee-dataport.org/documents/provably-private-synthetic-ehr-cohorts-latent-diffusion-tabsyn">
    <img src="https://img.shields.io/badge/IEEE%20DataPort-10.21227%2F64c7--vj34-6E1423?style=for-the-badge&amp;labelColor=181B22&amp;logo=ieee&amp;logoColor=E5A9B7" alt="IEEE DataPort DOI: 10.21227/64c7-vj34" />
  </a>
  <a href="https://github.com/Anish-R-18">
    <img src="https://img.shields.io/badge/GitHub-Anish--R--18-8A1C32?style=for-the-badge&amp;labelColor=181B22&amp;logo=github&amp;logoColor=E5A9B7" alt="GitHub Profile" />
  </a>
</p>

<p align="center">
  <img src="./assets/section-divider.svg" alt="" width="100%" />
</p>

## About Me

I am **R Anish Reddy**, a **B.Tech AI & Data Science** student at **IIIT Bangalore** focused on building reliable machine learning research, privacy-preserving generative AI, computer vision pipelines, and scalable real-time and data systems.

I work across the full lifecycle—from designing reproducible experiments and statistical evaluations to shipping clean APIs, collaborative web apps, and benchmarked ETL infrastructure.

<p align="center">
  <img src="./assets/section-divider.svg" alt="" width="100%" />
</p>

## Research Experience & Recognition

- **Summer Research Intern — Multimodal Perception Lab, IIIT Bangalore** *(Jun 2026 – Present)*
  Conducting eye-tracking and gaze-modeling research comparing Autism Spectrum Disorder (ASD) and Typically Developing (TD) visual attention patterns, including neural temporal point process scanpath modeling in [ASD-ScanPath](https://github.com/Anish-R-18/ASD-ScanPath) on the Saliency4ASD and Gaze4ASD datasets with reproducible evaluation and statistical validation.
- **IEEE DataPort Publication (2026)**
  Co-author of *"Provably Private Synthetic EHR Cohorts via Latent Diffusion (TabSyn)"* — **[DOI: 10.21227/64c7-vj34](https://ieee-dataport.org/documents/provably-private-synthetic-ehr-cohorts-latent-diffusion-tabsyn)**, developed for the IEEE DataPort Hackathon 2026 ([SynthoGen-AI](https://github.com/Anish-R-18/SynthoGen-AI)).
- **Datathon Finalist — Data-Driven Policy Innovation, Synergy (IIIT Bangalore)**
  Built a UDISE+ (2023–2025) school infrastructure and student retention analytics framework featuring a custom Priority Rank Score (PRS) and visual dashboards ([Data-Driven](https://github.com/Anish-R-18/Data-Driven) · *Team Project*).

<p align="center">
  <img src="./assets/section-divider.svg" alt="" width="100%" />
</p>

## Featured Projects

### 1. [ASD-ScanPath](https://github.com/Anish-R-18/ASD-ScanPath)
`Individual Project` · `Deep Learning Research` · `Eye-Tracking`

Extends [TPP-Gaze](https://github.com/phuselab/tppgaze) (WACV 2025 neural temporal point process using a frozen DenseNet201+CoordConv encoder and Transformer+LSTM history encoder) with a minimal, zero-initialized 1,024-parameter ASD/TD group conditioning embedding (`nn.Embedding(2, 512)`).

- Two-phase fine-tuning on **Saliency4ASD** and external likelihood/behavioral evaluation on **Gaze4ASD** (MultiMatch, statistical testing, and corrected coordinate mapping).
- Automated reproducibility and verification scripts cross-checking **44 cited numbers** and regenerating **35 demo scanpaths** exactly.
- Reports both positive fine-tuning gains and inconclusive/negative conditioning effects transparently *(research use only; non-diagnostic)*.

**Stack:** `Python` · `PyTorch` · `TorchVision` · `NumPy` · `SciPy` · `OmegaConf` · `Matplotlib`

---

### 2. [SynthoGen-AI](https://github.com/Anish-R-18/SynthoGen-AI)
`Team Project (4 Contributors)` · `Generative AI` · `Healthcare Privacy`

End-to-end synthetic Electronic Health Record (EHR) generation and auditing suite comparing **TabSyn** (latent diffusion), **TabDDPM**, **TVAE**, and **CTGAN** across Diabetes MCDD, Framingham Heart, and Synthea EHR datasets, with DP-SGD epsilon ablation, fairness auditing, and a Groq LLM-powered Prompt-to-Patient dashboard.

- **Verified Results:** Up to **94.59% TSTR accuracy** (TabDDPM on Diabetes) and **84.79%** (TabSyn and TVAE on Framingham) with **0 exact-match privacy breaches** across all models and datasets.
- **Publication:** **[IEEE DataPort (DOI: 10.21227/64c7-vj34)](https://ieee-dataport.org/documents/provably-private-synthetic-ehr-cohorts-latent-diffusion-tabsyn)** · **Demo:** [Streamlit App](https://synthetic-data-generation-for-social-good.streamlit.app)

**Stack:** `Python` · `PyTorch` · `SDV` · `SDMetrics` · `Anonymeter` · `XGBoost` · `Scikit-learn` · `Streamlit` · `Plotly` · `Groq API`

---

### 3. [SyncDraft](https://github.com/Anish-R-18/SyncDraft)
`Individual Project` · `Real-Time Collaborative Systems` · `Full-Stack`

Real-time collaborative document editor supporting **Git-style branch-based drafting**, SHA-256 password-protected draft rooms, live presence, and one-click merge-to-main.

- Uses **Yjs CRDT** with **Remirror (ProseMirror)** for conflict-free collaborative editing on the frontend.
- Powered by an ASGI WebSocket relay built with **Django Channels**, **Daphne**, and **Redis** for isolated room synchronization.

**Stack:** `TypeScript` · `React` · `Vite` · `TailwindCSS` · `Yjs (CRDT)` · `Remirror` · `Django` · `Django Channels` · `Daphne` · `Redis` · `WebSockets`

---

### 4. [skillmarket](https://github.com/Anish-R-18/skillmarket)
`Individual Project` · `Full-Stack Marketplace` · `Concurrency Control`

Multi-vendor service marketplace engineered around **concurrency-safe slot booking** to prevent double-booking under simultaneous requests.

- Wraps overlap checks and booking creation inside **MongoDB multi-document transactions** (handling `WriteConflict` with `409 Conflict`) alongside optimistic locking for status transitions.
- Includes JWT access/refresh authentication, Stripe integration, rate limiting, Recharts provider analytics, Jest + Supertest race-condition tests, Docker, and GitHub Actions CI.

**Stack:** `JavaScript` · `Node.js` · `Express.js` · `MongoDB` · `Mongoose` · `React` · `Vite` · `TailwindCSS` · `Zustand` · `TanStack React Query` · `Recharts` · `Jest` · `Docker`

---

### 5. [Traffic-Rule-Violation-Detection-for-Two-Wheelers](https://github.com/Anish-R-18/Traffic-Rule-Violation-Detection-for-Two-Wheelers) *(Traffic Sentinel AI)*
`Team Project (3 Contributors)` · `Computer Vision` · `MLOps`

Cascaded two-wheeler traffic violation pipeline (motorcycle/rider detection → helmet classification → license plate localization + EasyOCR) powered by 3 custom **YOLOv11** models exported to **ONNX Runtime** and served via FastAPI and Docker.

- **Verified Results:** **mAP50 of 0.763 (full) / 0.838 (helmet) / 0.935 (plate)** with **~1.8× faster CPU inference** (~2.5s ONNX vs. ~4.5s PyTorch).
- **My Contribution:** Docker containerization (`Dockerfile`, `.dockerignore`), frontend UI (`main.js`, `style.css`), and project documentation.
- **Demo:** [Hugging Face Spaces](https://hv-123-traffic-sentinel-ai.hf.space/)

**Stack:** `Python` · `PyTorch` · `YOLOv11` · `ONNX Runtime` · `OpenCV` · `EasyOCR` · `FastAPI` · `Docker`

---

### 6. [NoSQL_proj](https://github.com/sparshagra/NoSQL_proj) *(NASA HTTP Log Multi-Engine ETL)*
`Team Project (Collaborator Repository)` · `Big Data` · `ETL Systems`

Unified comparative ETL and analytical reporting framework over **3,461,613** NASA HTTP log records guaranteeing semantic equivalence across **MongoDB**, **Apache Hive**, **Apache Pig**, and **Hadoop MapReduce**, persisting aggregated outputs and execution metadata in **PostgreSQL** with CLI and web reporting.

- **My Contribution:** Implemented the **MongoDB ingestion and `$regexFind` aggregation pipeline** (fastest benchmarked engine at **~190s** across 3.46M records), contributed Phase 1 contract components, Hive/Hadoop container fixes, and CLI unit tests.

**Stack:** `Python` · `MongoDB (PyMongo)` · `Apache Hive` · `Apache Pig` · `Hadoop MapReduce` · `PostgreSQL` · `Docker`

<p align="center">
  <img src="./assets/section-divider.svg" alt="" width="100%" />
</p>

## More Projects

### [HVAC-Final](https://github.com/Anish-R-18/HVAC-Final)
`Individual Project` · `Deep Reinforcement Learning`

Smart grid-aware multi-room HVAC optimization built as a custom **Gymnasium** environment modeling weather, occupancy, dynamic electricity pricing, and solar generation, benchmarking Rule-Based, DQN, and PPO controllers (up to 1M steps).

- **Verified Benchmark (`results/report.txt`):** **PPO** achieved the highest mean reward (`-1.87` vs. `-4.27` rule-based); **DQN** achieved the lowest total energy cost (`131.81` vs. `213.29`) and highest solar utilization (`91.6%` vs. `73.9%`).

**Stack:** `Python` · `PyTorch` · `Gymnasium` · `Stable-Baselines3` · `NumPy` · `Pandas` · `Matplotlib`

<p align="center">
  <img src="./assets/section-divider.svg" alt="" width="100%" />
</p>

## Technical Skills

| Category | Technologies |
| :--- | :--- |
| **Languages** | Python, TypeScript, JavaScript, SQL, HTML/CSS |
| **ML, Deep Learning & RL** | PyTorch, TorchVision, Scikit-learn, XGBoost, Gymnasium, Stable-Baselines3, Hugging Face Transformers, SentencePiece |
| **Computer Vision & Generative AI** | YOLOv11 (Ultralytics), ONNX Runtime, OpenCV, EasyOCR, SDV, SDMetrics, TabSyn, TabDDPM, Anonymeter, Groq API |
| **Data Science & Visualization** | NumPy, Pandas, SciPy, Matplotlib, Seaborn, Plotly, Jupyter |
| **Backend & Real-Time Systems** | Django, Django Channels, Daphne (ASGI), FastAPI, Node.js, Express.js, WebSockets, REST APIs, JWT |
| **Frontend** | React, Vite, TailwindCSS, Yjs (CRDT), Remirror, Zustand, TanStack React Query, Recharts, Streamlit |
| **Databases & Big Data** | MongoDB (Mongoose, PyMongo), PostgreSQL, Redis, SQLite, Apache Hive, Apache Pig, Hadoop MapReduce |
| **DevOps & Testing** | Docker, Docker Compose, Git, GitHub Actions, Pytest, Jest, Supertest, Vercel, Railway, Hugging Face Spaces |

<p align="center">
  <img src="./assets/section-divider.svg" alt="" width="100%" />
</p>

## GitHub Contributions

<p align="center">
  <img src="https://streak-stats.demolab.com/?user=Anish-R-18&amp;background=0D0F12&amp;border=2A2E38&amp;stroke=2A2E38&amp;ring=8A1C32&amp;fire=D48A9B&amp;currStreakNum=F4F5F7&amp;sideNums=F4F5F7&amp;currStreakLabel=E5A9B7&amp;sideLabels=C8CDD6&amp;dates=8E96A4&amp;hide_border=false" alt="GitHub Contribution Streak for Anish-R-18" width="495" />
</p>

<p align="center">
  <img src="https://ghchart.rshah.org/8A1C32/Anish-R-18" alt="GitHub Contribution Graph for Anish-R-18" width="100%" />
</p>

<p align="center">
  <img src="./assets/footer-wave.svg" alt="R Anish Reddy — AI & Data Science Engineer, IIIT Bangalore" width="100%" />
</p>
