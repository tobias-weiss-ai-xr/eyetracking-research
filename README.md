<h1 align="center">
  <strong>Eyetracking Research Corpus</strong>
</h1>
<h3 align="center">Comprehensive collection of eyetracking and gaze analysis research papers</h3>

### 🔗 Links

- **License**: https://github.com/tobias-weiss-ai-xr/eyetracking-research/blob/main/LICENSE
- **CI**: https://github.com/tobias-weiss-ai-xr/eyetracking-research/actions/workflows/validate.yml
- **GitHub Pages**: https://tobias-weiss-ai-xr.github.io/eyetracking-research/

> 👁️ **Domain-specific:** This repository contains a curated collection of research papers
> focused on eyetracking technology, gaze analysis, visual attention, and related topics.

## What you get

| Domain | Focus |
|--------|-------|
| **Eyetracking** | Gaze tracking, eye movement analysis |
| **Vision** | Visual perception, attention mechanisms |
| **HCI** | Human-computer interaction with gaze |
| **Psychology** | Cognitive processes, visual attention |
| **AI/ML** | Gaze prediction, attention modeling |

## What you get

| Capability | How |
|------------|-----|
| 📄 **Curated corpus** | `papers.yaml` is the source of truth — one structured entry per paper |
| ✅ **Auto-validation** | `scripts/validate_papers.py` checks schema, duplicates, URL normalization, LaTeX artifacts |
| 🧾 **Auto-generated README** | `scripts/generate_readme.py` renders the paper list grouped by your taxonomy |
| 📊 **Statistics & trends** | `scripts/standard_stats.py` → `statistics.json` (momentum, gaps, bursts, venues, authors) |
| 🔍 **Literature review report** | `scripts/analysis/generate_reports.py` → `docs/research/literature_review.md` + `trends.md` |
| 🧭 **Topic planning** | `tools/topic_planner.py`, `tools/trend_scanner.py`, `tools/landscape_analyzer.py`, `tools/brief_generator.py` |
| 🔎 **New paper discovery** | `scripts/fetch/fetch_new_papers.py` (arXiv), `fetch_other_sources.py` (dblp/crossref/europepmc), `fetch_openalex_bulk.py` |
| 🐙 **GitHub repos discovery** | `scripts/fetch/fetch_github_repos.py` (optional, config-driven via `github_queries` in taxonomy.yaml) |
| 🦊 **GitLab projects discovery** | `scripts/fetch/fetch_gitlab_repos.py` (optional, config-driven via `gitlab_queries` in taxonomy.yaml) |
| 🏠 **Codeberg repos discovery** | `scripts/fetch/fetch_codeberg_repos.py` (optional, config-driven via `codeberg_queries` in taxonomy.yaml) |
| 📰 **News / intelligence digest** | `run_pipeline.py` — RSS/Atom + arXiv + GitHub releases + catalogs (e.g. CISA KEV) → scored, de-duplicated daily digest (`data/latest.md`/`.html`/`.json`) |
| 🖥️ **GitHub Pages site** | `docs/index.html` — searchable, filterable paper browser |
| 🤖 **Agentic workflow** | `AGENTS.md` + `config/taxonomy.yaml` make this repo agent-friendly by design |

## 🚀 Jump-start (5 steps)

```bash
# 1. Clone and rename
git clone https://github.com/tobias-weiss-ai-xr/skeleton-research.git my-topic-research
cd my-topic-research
git remote set-url origin https://github.com/<YOUR_ORG>/my-topic-research.git  # repoint to your fork
cd my-topic-research

# 2. Define your topic & taxonomy
#    Edit config/taxonomy.yaml: topic name, categories, subcategories, queries
vim config/taxonomy.yaml

# 3. Seed your corpus (start small — 5-10 papers is fine)
#    Either hand-curate papers.yaml, or auto-discover:
python3 scripts/fetch/fetch_new_papers.py --months 12 --dry-run   # preview arXiv hits
python3 scripts/fetch/fetch_new_papers.py --local                 # append to papers.yaml

# 4. Validate + generate
python3 scripts/validate_papers.py
python3 scripts/generate_readme.py
python3 scripts/standard_stats.py
python3 scripts/analysis/generate_reports.py

# 5. Commit & let CI keep it healthy
git add -A && git commit -m "bootstrap corpus for <YOUR TOPIC>"
git push
```

## 📖 How it works

```
config/taxonomy.yaml ──► papers.yaml ──► validate_papers.py
                          │   ▲              │
                          ▼   └── fetch_* ───┘
                   generate_readme.py ──► README.md paper list (auto)
                          │
                          ▼
                  standard_stats.py ──► statistics.json, docs/papers.json,
                                        README.md corpus statistics (auto)
                          │
                          ▼
              analysis/generate_reports.py ──► docs/research/*.md
```

The generated README sections (paper list + corpus statistics) are
**marker-delimited** (`<!-- BEGIN … -->` … `<!-- END … -->`) and are owned by
the pipeline: `generate_readme.py` and `standard_stats.py` regenerate exactly
their section on every run. Everything else in the README is user-owned prose
and is left untouched. If a repo drops a section entirely (e.g. the paper list
lives on the GitHub Pages site), the owning script skips it gracefully instead
of erroring.

- **Never edit the generated README sections by hand** — run the pipeline.
- The **taxonomy lives in one place** (`config/taxonomy.yaml`); every script reads it via `scripts/research_config.py`, which now validates the config up front so mistakes fail loudly.
- **CI (validate.yml)** runs on every push/PR and weekly to discover new papers. The `validate` job re-checks that all generated outputs are fresh (README, statistics, reports), and a `test` job runs the pytest suite.

## 🧪 Local pipeline (all in one)

```bash
make all          # validate → check freshness → generate → test
# …or run the raw steps:
python3 scripts/validate_papers.py && \
python3 scripts/generate_readme.py && \
python3 scripts/standard_stats.py && \
python3 scripts/analysis/generate_reports.py

# Freshness checks (non-destructive; exit 1 if stale) — used by CI
python3 scripts/generate_readme.py --check
python3 scripts/standard_stats.py --check
python3 scripts/analysis/generate_reports.py --check

# Unit tests
python3 -m pytest
```

## 📰 News / Intelligence Digest (`run_pipeline.py`)

A complementary pipeline that ingests **RSS/Atom feeds**, **arXiv queries**,
**GitHub release feeds**, and **structured catalogs** (e.g. CISA KEV), then
classifies + scores each item, de-duplicates against a seen-history, and renders
a daily digest (`data/latest.md`, `data/latest.html`, `data/raw.json`).

```bash
python3 run_pipeline.py --dry-run   # ingest + score only (no writes)
python3 run_pipeline.py              # full run → writes digest + marks seen
python3 run_pipeline.py --top 30     # smaller digest
```

Sources, weights and keyword classification live in `config/sources.yml`.

### Anti-saturation controls

Without guards, static catalogs (CISA KEV's 1,600+ entry list) and full-archive
feeds (Snyk's 1,600+ post history) recycle old items every run, and one
high-volume feed (e.g. a project blog) can crowd out everything else. Three
config knobs in `config/sources.yml` prevent this:

| Knob | Effect |
|------|--------|
| `recent_days` (per source) / `default_recent_days` | Drop items published/added older than N days. Applied to RSS + catalog sources; **opt in only on archive/catalog feeds** — normal blogs already return recent items, so leave the default at `0` to avoid starving low-frequency, high-signal feeds. |
| `max_items` (per source) | Hard cap on raw items kept from one source (e.g. 15 for an archive feed). |
| `max_source_share` (global) | Hard ceiling on how many digest slots a single source may occupy (default `0.40` → no source takes >40% of the digest). |

> Why `default_recent_days: 0`? Only archive/catalog feeds recycle. A blanket
> window would silently drop infrequent but high-signal feeds (e.g. Project
> Zero, which posts monthly). Set `recent_days` explicitly on the feeds that
> need it.

## 🔎 Discovery & utility scripts

Beyond the core pipeline, several scripts remain available for manual / scheduled use:

| Script | What it does |
|---|---|
| `scripts/fetch/fetch_new_papers.py` | arXiv discovery; `--create-pr` opens a weekly PR (used by CI) |
| `scripts/fetch/fetch_openalex_bulk.py` | OpenAlex bulk discovery per category (`--months`, `--local`) |
| `scripts/fetch/fetch_other_sources.py` | dblp / crossref / Europe PMC / Semantic Scholar discovery |
| `scripts/fetch/fetch_metadata.py` | backfill authors/abstracts/venues for existing arXiv papers |
| `scripts/fetch/saturate_papers.py` | expand queries & loop arXiv until corpus saturates |
| `scripts/fetch/fetch_github_repos.py` / `fetch_gitlab_repos.py` / `fetch_codeberg_repos.py` | discover topic-relevant code repos → `repos.yaml` |
| `scripts/fetch/search_arxiv_html.py` / `search_arxiv_offline.py` | alternate/ad-hoc arXiv search helpers |
| `scripts/export_bibtex.py` | write `paper/references.bib` from `papers.yaml` |
| `scripts/visualize_statistics.py` | visualise `statistics.json` |

The repo-discovery fetchers share rate-limit/backoff + relevance logic in `scripts/fetch/repos_common.py`.

## 🤖 Agentic workflow (AGENTS.md)

This repo is designed to be driven by coding agents (OpenCode, Claude Code, …):

- **Spec-style guardrails** in `AGENTS.md` — agents know the pipeline, never edit README, always re-validate.
- **One config file** to change → one re-run to verify (low context cost for agents).
- **Auto-validation** gives agents an objective pass/fail signal.
- **Weekly discovery** keeps the corpus fresh without human babysitting.

<!-- BEGIN PAPER LIST -->

## 📚 Paper list

- [📚 Hardware & Technology](#hardware-&-technology)
  - [Eye Tracking Devices](#eye-tracking-devices)
  - [Calibration Methods](#calibration-methods)
  - [Infrared-Based Tracking](#infrared-based-tracking)
  - [Gaze Estimation](#gaze-estimation)
  - [Fixation Detection](#fixation-detection)
  - [Gaming & VR](#gaming-&-vr)
  - [Eyetracking in AR](#eyetracking-in-ar)
- [📚 Gaze Analysis Algorithms](#gaze-analysis-algorithms)
  - [Gaze Estimation](#gaze-estimation)
  - [Fixation Detection](#fixation-detection)
  - [Scanpath Analysis](#scanpath-analysis)
  - [Heatmap Generation](#heatmap-generation)
- [📚 Applications & Use Cases](#applications-&-use-cases)
  - [Eye Tracking Devices](#eye-tracking-devices)
  - [Calibration Methods](#calibration-methods)
  - [Infrared-Based Tracking](#infrared-based-tracking)
  - [Gaze Estimation](#gaze-estimation)
  - [Assistive Technology](#assistive-technology)
  - [Medical & Diagnostic](#medical-&-diagnostic)
  - [Marketing & Advertising](#marketing-&-advertising)
- [📚 Cognitive & Psychological Studies](#cognitive-&-psychological-studies)
  - [Eye Tracking Devices](#eye-tracking-devices)
  - [Calibration Methods](#calibration-methods)
  - [Infrared-Based Tracking](#infrared-based-tracking)
  - [Gaming & VR](#gaming-&-vr)
  - [Visual Perception](#visual-perception)
  - [Attention Mechanisms](#attention-mechanisms)
  - [Reading Research](#reading-research)
  - [Clinical Psychology](#clinical-psychology)
- [📚 Human-Computer Interaction](#human-computer-interaction)
  - [Eye Tracking Devices](#eye-tracking-devices)
  - [Calibration Methods](#calibration-methods)
  - [Infrared-Based Tracking](#infrared-based-tracking)
  - [Gaze Estimation](#gaze-estimation)
  - [Medical & Diagnostic](#medical-&-diagnostic)
  - [Education & Training](#education-&-training)
  - [Gaming & VR](#gaming-&-vr)
  - [Gaze-Based Interfaces](#gaze-based-interfaces)
  - [Usability Testing](#usability-testing)
  - [Gaze Input Methods](#gaze-input-methods)
  - [Taxonomy Papers](#taxonomy-papers)
- [📚 VR, AR & XR](#vr,-ar-&-xr)
  - [Calibration Methods](#calibration-methods)
  - [Eyetracking in VR](#eyetracking-in-vr)
  - [Eyetracking in AR](#eyetracking-in-ar)
  - [Foveated Rendering](#foveated-rendering)
  - [VR Interaction Techniques](#vr-interaction-techniques)
  - [VR Eye Tracking Hardware](#vr-eye-tracking-hardware)
- [📚 Machine Learning & AI](#machine-learning-&-ai)
  - [Gaze Estimation](#gaze-estimation)
  - [Saliency Prediction](#saliency-prediction)
  - [Attention Models](#attention-models)
  - [Transformer-Based Models](#transformer-based-models)
  - [Foveated Vision](#foveated-vision)
- [📚 Evaluation & Benchmarks](#evaluation-&-benchmarks)
  - [Benchmark Datasets](#benchmark-datasets)
- [📚 Surveys & Reviews](#surveys-&-reviews)
  - [Eye Tracking Devices](#eye-tracking-devices)
  - [Calibration Methods](#calibration-methods)
  - [Infrared-Based Tracking](#infrared-based-tracking)
  - [Literature Review](#literature-review)
  - [State of the Art](#state-of-the-art)

### Hardware & Technology

#### Eye Tracking Devices

##### 2026

- [2026] **“Low-Cost Webcam-Based Eye Tracking in ALS: A Clinical Case Series in Neurorehabilitation”** *Technology and Disability* [[paper](https://doi.org/10.1177/10554181261494774)]
- [2026] **Context-Aware Causal Gaze Forecasting for Human-Vehicle Interaction During In-Cabin Tracking Dropouts** [[paper](https://arxiv.org/abs/2609.12374)]
- [2026] **The Use of Eye-Tracking Technology in Research on Psychotherapists and Clinicians: A PRISMA-ScR Scoping Review.** *Open Science Framework* [[paper](https://doi.org/10.17605/osf.io/etwdc)]
- [2026] **Measuring Browser Webcam Gaze Honestly: A Capture-Clock Methodology and Open Reference Implementation** [[paper](https://arxiv.org/abs/2608.11566)]
- [2026] **CursorVision: AI-Driven Real-Time Gaze-Controlled Framework for Accessible STEM Learning and Educational Gaming** *Southeast Symposium on Contemporary Engineering Topics (SSCET)* [[paper](https://doi.org/10.1109/sscet69323.2026.11735585)]
- [2026] **Binocular Gaze Estimation with Single Camera and Single Light Source** [[paper](https://arxiv.org/abs/2607.05473)]
- [2026] **DeepGaze3.5-VL: Modeling Scanpaths via Autoregressive Token Prediction** [[paper](https://arxiv.org/abs/2607.02083)]
- [2026] **Editorial: AI-driven smart sensing and processing for personalized healthcare** *Frontiers in Medicine* [[paper](https://doi.org/10.3389/fmed.2026.1820423)]
- [2026] **Editorial: Exploring meaningful extended reality (XR) experiences: psychological, educational, and data-driven perspectives** *Frontiers in Virtual Reality* [[paper](https://doi.org/10.3389/frvir.2026.1935335)]
- [2026] **Full-Self Diagnostics (FSD): Physics-Grounded Visual Biomarker Inference from Smartphone Video via Inverse Problems and Operator Learning** [[paper](https://arxiv.org/abs/2606.19372)]
- [2026] **Evaluating Eye-Tracking Data Quality and Its Impact on Looking Time Measures across Common Eye-Tracker Systems** [[paper](https://osf.io/pfzub)]
- [2026] **ARIQA-3DS: A Stereoscopic Image Quality Assessment Dataset for Realistic Augmented Reality** [[paper](https://arxiv.org/abs/2604.03112)]
- [2026] **Event-Driven Neuromorphic Gaze Decoding via e-Skin Electrooculography** *ACS Nano* [[paper](https://doi.org/10.1021/acsnano.5c19720)]
- [2026] **Dual-Model Prediction of Affective Engagement and Vocal Attractiveness from Speaker Expressiveness in Video Learning** [[paper](https://arxiv.org/abs/2603.18758)]
- [2026] **Comprehensive dataset of features describing eye-gaze dynamics across multiple tasks** *Scientific Data* [[paper](https://doi.org/10.1038/s41597-026-06754-x)]
- [2026] **Billboard in Focus: Estimating Driver Gaze Duration from a Single Image** [[paper](https://arxiv.org/abs/2601.07073)]
- [2026] **Eye‐Gaze Tracking** *Wiley eBooks* [[paper](https://doi.org/10.1002/9781119615996.ch13)]
- [2026] **JaneEye: A 12-nm 2K-FPS 18.9-μJ/Frame Event-based Eye Tracking Accelerator** *Asia and South Pacific Design Automation Conference (ASP-DAC)* [[paper](https://arxiv.org/abs/2510.01213)]
- [2026] **Designing gaze interaction for target acquisition on handheld mobile devices** *Enlighten: Theses (The University of Glasgow)* [[paper](https://theses.gla.ac.uk/85883/1/2026NamnakaniPhD.pdf)]
- [2026] **KEYSTROKE INFERENCE ATTACKS AND DEFENSES IN EXTENDED REALITY PLATFORMS** *SHAREOK (University of Oklahoma; University of Central Oklahoma)* [[paper](https://shareok.org/items/885309d1-7033-49c2-a3cc-79c6f784f45f/request-a-copy?bitstream=55bfcf01-8da0-4567-b287-cfe2fc677b85)]
- [2026] **Can Machine Learning Replace Expert Evaluation? An AI-Powered Platform for XR, Tangible, and Haptic User Interfaces Automated Testing** *AHFE international* [[paper](https://doi.org/10.54941/ahfe1007182)]

##### 2025

- [2025] **Thinking in 360°: Humanoid Visual Search in the Wild** [[paper](https://arxiv.org/abs/2511.20351)]
- [2025] **Real-time Gaze Estimation via Face Mesh and Machine Learning: A Case Study** *IEEE International Symposium on Computational Intelligence and Informatics (CINTI)* [[paper](https://doi.org/10.1109/cinti67731.2025.11311723)]
- [2025] **Designing a Functional Eye Movement Game Using Eye-Tracking Technology and Gamification Strategies - Focusing on the Development of “Eye Can Do It!”** *Han-guk yeongsang hakoe nonmunjip/Han'gug yeongsang haghoe nonmunjib* [[paper](https://doi.org/10.14728/kcp.2025.23.06.039)]
- [2025] **Low-Cost Eye-Tracking-Based Assistive Device for Environmental Control in Users with Reduced Mobility** *World Congress on Medical Physics and Biomedical Engineering, September 7 - 12, 2009, Munich, Germany* [[paper](https://doi.org/10.1007/978-3-032-06401-1_141)]
- [2025] **Low-Cost Preschool Dyslexia Screening Model Using Webcam-Based Eye-Tracking Metrics** *International Conference on Machine Learning, Big Data and Business Intelligence (MLBDBI)* [[paper](https://doi.org/10.1109/mlbdbi67855.2025.11331503)]
- [2025] **Automatic Screening of Parkinson's Disease from Visual Explorations** [[paper](https://arxiv.org/abs/2509.01326)]
- [2025] **NAYANVAANI: Enhancing Communication for The Disabled Through Eye-Tracking Technology** *International Research Journal on Advanced Engineering Hub (IRJAEH)* [[paper](https://doi.org/10.47392/irjaeh.2025.0543)]
- [2025] **earEOG via periauricular electrodes to facilitate eye tracking in a natural headphone form factor** *Scientific Reports* [[paper](https://arxiv.org/abs/2506.07193)]
- [2025] **Saccade crossing avoidance as a visual search strategy** [[paper](https://arxiv.org/abs/2508.18404)]
- [2025] **Automated Mapping the Pathways of Cranial Nerve II, III, V, and VII/VIII: A Multi-Parametric Multi-Stage Diffusion Tractography Atlas** [[paper](https://arxiv.org/abs/2507.23245)]
- [2025] **The Evaluation of Eye-tracking Technology for Human-Computer Interaction Control** *Communications in Humanities Research* [[paper](https://doi.org/10.54254/2753-7064/2025.lc25546)]
- [2025] **Eye-Controlled Interactive Patient Response System using Computer Vision** *International Conference on Computing Methodologies and Communication (ICCMC)* [[paper](https://doi.org/10.1109/iccmc65190.2025.11140987)]
- [2025] **Innovative Eye-Tracking Technology Using Angled Comb Drive MEMS Mirrors: A Computational and Experimental Analysis** *Tehnicki vjesnik - Technical Gazette* [[paper](https://doi.org/10.17559/tv-20241024002088)]
- [2025] **Hierarchical and Multimodal Data for Daily Activity Understanding** [[paper](https://arxiv.org/abs/2504.17696)]
- [2025] **EX-Gaze: High-Frequency and Low-Latency Gaze Tracking with Hybrid Event-Frame Cameras for On-Device Extended Reality** *IEEE Transactions on Visualization and Computer Graphics* [[paper](https://doi.org/10.1109/tvcg.2025.3549565)]
- [2025] **LEyes: A lightweight framework for deep learning-based eye tracking using synthetic eye images** *Behavior Research Methods* [[paper](https://arxiv.org/abs/2309.06129)]
- [2025] **A digital eye-fixation biomarker using a deep anomaly scheme to classify Parkisonian patterns** [[paper](https://arxiv.org/abs/2502.17762)]
- [2025] **FlatTrack: Eye-tracking with ultra-thin lensless cameras** [[paper](https://arxiv.org/abs/2501.15450)]
- [2025] **Architecture and Tools for User-Driven Component-Based Assistive Technology** *University Library Linz repository (Johannes Kepler Universitat Linz)* [[paper](https://resolver.obvsg.at/urn:nbn:at:at-ubl:1-88595)]

##### 2024

- [2024] **The Utility of Head-Mounted Eye Gaze Tracking for Vision-in-Action Assessments to Enhance Skill Acquisition and Sport Performance: A Strengths, Weaknesses, Opportunities, and Threats Analysis** *Journal of Motor Learning and Development* [[paper](https://doi.org/10.1123/jmld.2023-0050)]
- [2024] **Lessons learned from a multimodal sensor-based eHealth approach for treating pediatric obsessive-compulsive disorder** *Frontiers in Digital Health* [[paper](https://doi.org/10.3389/fdgth.2024.1384540)]
- [2024] **Eye Controlled AI Assistive Device : Empowering Paralyzed Individuals** *International Conference on Signal Processing, Computation, Electronics, Power and Telecommunication (IConSCEPT)* [[paper](https://doi.org/10.1109/iconscept61884.2024.10627806)]
- [2024] **Virtual Loupes: A Pilot Study on the Use of Video Passthrough Augmented Reality in Plastic Surgery** *Surgical Innovation* [[paper](https://doi.org/10.1177/15533506241265544)]
- [2024] **Gazing Into Missteps: Leveraging Eye-Gaze for Unsupervised Mistake Detection in Egocentric Videos of Skilled Human Activities** [[paper](https://arxiv.org/abs/2406.08379)]
- [2024] **Real-Time Webcam-Based Eye Tracking for Gaze Estimation: Applications and Innovations** *International Conference on Computing, Communication and Networking Technologies (ICCCNT)* [[paper](https://doi.org/10.1109/icccnt61001.2024.10724037)]
- [2024] **On current limitations of online eye-tracking to study the visual processing of source code** *Information and Software Technology* [[paper](https://doi.org/10.1016/j.infsof.2024.107502)]
- [2024] **A Near-Eye DVS-Based End-to-End Eye Tracking Processor for AR/VR Applications** *IEEE International Symposium on Circuits and Systems proceedings* [[paper](https://doi.org/10.1109/iscas58744.2024.10558200)]
- [2024] **Executive function rehabilitation and evaluation based on brain-computer interface and virtual reality: our opinion** *Frontiers in Neuroscience* [[paper](https://doi.org/10.3389/fnins.2024.1377097)]
- [2024] **Corrigendum: Picking your brains: where and how neuroscience tools can enhance marketing research** *Frontiers in Neuroscience* [[paper](https://doi.org/10.3389/fnins.2024.1426471)]
- [2024] **The Metaverse: searching for compliance with the General Data Protection Regulation** *International Data Privacy Law* [[paper](https://doi.org/10.1093/idpl/ipae004)]
- [2024] **CamTratak: RGB Camera-based frugal real-time gaze tracker for real-world applications** *IEEE International Conference on Pervasive Computing and Communications Workshops (PerCom Workshops)* [[paper](https://dx.doi.org/10.1109/percomworkshops59983.2024.10502682)]
- [2024] **Ethnocultural and Conflictological Aspects of the Perception of Internet Memes: Results of an Eye-Tracking Experiment** *National Psychological Journal* [[paper](https://doi.org/10.11621/npj.2024.0305)]

##### 2023

- [2023] **Design and Development of Eye Tracking System for Children with Autism** *E3S Web of Conferences* [[paper](https://doi.org/10.1051/e3sconf/202346502060)]
- [2023] **Aria-NeRF: Multimodal Egocentric View Synthesis** [[paper](https://arxiv.org/abs/2311.06455)]
- [2023] **Evaluating the Significance of Outdoor Advertising from Driver's Perspective Using Computer Vision** [[paper](https://arxiv.org/abs/2311.07390)]
- [2023] **Pupil Labs Eye Tracking Platform Overview** [[paper](https://pupil-labs.com/)]

##### 2022

- [2022] **Tobii Pro Spectacles: Wearable Eye Tracking for Natural Behavior Research** [[paper](https://www.tobii.com/products/wearable-eye-tracking/tobii-pro-spectacles/)]

[⬆ Back to top](#paper-list)

#### Calibration Methods

##### 2026

- [2026] **EgoPVA: When and Where Must We Look? Benchmarking Precise Visual Attention on Egocentric AI Glasses** [[paper](https://arxiv.org/abs/2612.04747)]
- [2026] **Efficient Post-hoc Calibration in Object Detection without Held-Out Data** [[paper](https://arxiv.org/abs/2612.01529)]
- [2026] **Finite-sample Calibration Guarantees for Binary Segmentation** [[paper](https://arxiv.org/abs/2611.09120)]
- [2026] **RAPA: Ray-Aware Physics Augmentation for Robust Camera-LiDAR Calibration** [[paper](https://arxiv.org/abs/2611.12129)]
- [2026] **CalibCache: Cache-to-Full Feature Dynamics Calibration for Diffusion Transformers** [[paper](https://arxiv.org/abs/2611.25296)]
- [2026] **GALA: Gallery-Level Alignment for Real-Life Vision Decoding from EEG** [[paper](https://arxiv.org/abs/2611.24206)]
- [2026] **FReSH: Feed-Forward Joint Reconstruction of Scene-Hand from Uncalibrated Sparse Videos** [[paper](https://arxiv.org/abs/2611.36957)]
- [2026] **HiT: Human Inertial Transformer** [[paper](https://arxiv.org/abs/2611.36562)]
- [2026] **Longitudinal Characterization of Personalized Hydration Dynamics Using a Facial-Video Digital Hydration Biomarker** [[paper](https://arxiv.org/abs/2611.32326)]
- [2026] **Channel Match: Calibrating Shape Latents for Few-Step 3D Generation** [[paper](https://arxiv.org/abs/2610.15321)]
- [2026] **Do Not Train Away Uncertainty: Early Uncertainty Anchored Calibration** [[paper](https://arxiv.org/abs/2610.12048)]
- [2026] **DOSE: Dominance-Guided Ordinal Severity Estimation from Sparse Relative Annotations** [[paper](https://arxiv.org/abs/2610.39584)] [[code](https://github.com/TushirSahu/DOSE)]
- [2026] **GazeAgent: VLM-Guided Implicit Gaze Calibration from Egocentric Multimodal Behavior for AI Glasses** [[paper](https://arxiv.org/abs/2610.24364)]
- [2026] **Hardware-aware Calibrated Clustered Attention for Efficient Visual Geometric Transformers** [[paper](https://arxiv.org/abs/2610.09274)]
- [2026] **Missing Modality-Aware Calibration for Trustworthy Brain Tumor Segmentation** [[paper](https://arxiv.org/abs/2610.11419)]
- [2026] **Spatial-Frequency Learning for Scanning Transmission Electron Microscopy Image Enhancement** [[paper](https://arxiv.org/abs/2610.36487)]
- [2026] **Automatic Reproducible Camera Intrinsic Calibration** [[paper](https://arxiv.org/abs/2609.10082)]
- [2026] **Calibration-Free Surface Normals Estimation in Vision-Based Tactile Sensing using Universal Photometric Stereo** [[paper](https://arxiv.org/abs/2609.31754)]
- [2026] **DRHeC: Differentiable Rendering for Hand-Eye Calibration with RGB-Based Gradients** [[paper](https://arxiv.org/abs/2609.36779)]
- [2026] **Laser-Tracker-Assisted Camera-to-Robot Calibration for Mobile Robots** [[paper](https://arxiv.org/abs/2609.27006)]
- [2026] **SubRot: Signed Gradient Subspace Calibration for VLM Rotation Quantization** [[paper](https://arxiv.org/abs/2609.34884)]
- [2026] **EyeSpeak: Smart Eye Tracking System for Assistive Communication** *Journal of Intelligent Data Analysis and Computational Statistics* [[paper](https://matjournals.net/engineering/index.php/JoIDACS/article/download/4103/5022)]
- [2026] **Eye Tracking–Based Evaluation of Auditory Spatial Attention in a Virtual Auditory Environment: Protocol for Development of a New Approach and Preliminary Validation** *JMIR Research Protocols* [[paper](https://doi.org/10.2196/88231)]
- [2026] **ConfTriage: A Calibration-Aware LLM Triage Framework for Pulmonary Nodule Malignancy with Selective Specialist Deferral** [[paper](https://arxiv.org/abs/2608.10885)] [[code](https://github.com/rabiul-ai/ConfTriage)]
- [2026] **DefaultShift: Auditing Semantic Default Shift in Accelerated Text-to-Image Models** [[paper](https://arxiv.org/abs/2608.21784)]
- [2026] **Detecting Clear Contact Lenses for Iris Recognition: A Two-Stage Mask-Guided Attention Approach** [[paper](https://arxiv.org/abs/2608.08977)]
- [2026] **Multimodal Skin Lesion Classification with Swin Transformer and Clinical Metadata Fusion** [[paper](https://arxiv.org/abs/2608.07574)]
- [2026] **MVC-Bench: Benchmarking Calibration of Medical Vision-Language Models** *EMNLP 2026 Findings* [[paper](https://arxiv.org/abs/2608.27004)]
- [2026] **Rolling Shutter Camera Self-Calibration** [[paper](https://arxiv.org/abs/2608.01509)]
- [2026] **SPARC: Subspace Position-Aware Robust Few-Shot Calibration for Distribution-Shifted Industrial Anomaly Detection** [[paper](https://arxiv.org/abs/2608.18585)]
- [2026] **Test-Time Self-Evolving GUI Visual Grounding via Reflection-Guided On-Policy Self-Distillation** [[paper](https://arxiv.org/abs/2608.11191)]
- [2026] **The Multipath Blind Spot: K-Agnostic Robust Calibration for Sparse-Anchor Metric Depth from Frozen Foundations** [[paper](https://arxiv.org/abs/2607.04101)]
- [2026] **Calousel: Extrinsic Calibration of Non-overlapping Multi-camera Systems from Pure Rotation** [[paper](https://arxiv.org/abs/2606.25646)]
- [2026] **Hybrid deep learning-based phase diversity method for wavefront reconstruction** [[paper](https://arxiv.org/abs/2606.25855)]
- [2026] **Improving Visual Token Reduction via Rectifying Distortions for Efficient Multimodal LLM Inference** [[paper](https://arxiv.org/abs/2606.01711)]
- [2026] **Just how sure are you? Improving Verbalized Uncertainty Calibration in Medical VQA** [[paper](https://arxiv.org/abs/2606.27023)]
- [2026] **NaviCache: Test-Time Self-Calibration Caching for Video Generation** *ICML 2026* [[paper](https://arxiv.org/abs/2606.26795)]
- [2026] **Quantile Adaptive Temperature Scaling for Confidence Calibration** [[paper](https://arxiv.org/abs/2606.21749)]
- [2026] **Reliability-Aware Prototype Calibration for Frozen Pose-Flow Video Anomaly Detection** [[paper](https://arxiv.org/abs/2606.20312)]
- [2026] **CheatCam: Detection of Abnormal Eye Movement during Online Subject Examination Using Real-Time Eye Tracking** *Sciendo eBooks* [[paper](https://doi.org/10.2478/9788368412468-073)]
- [2026] **Calibration-Informative Region Selection for Online LiDAR--Camera Calibration in Agricultural Environments** [[paper](https://arxiv.org/abs/2605.23580)]
- [2026] **Curriculum Group Policy Optimization: Adaptive Sampling for Unleashing the Potential of Text-to-Image Generation** [[paper](https://arxiv.org/abs/2605.17807)]
- [2026] **Implicit Multi-Camera System Calibration Using Gaussian Processes** [[paper](https://arxiv.org/abs/2605.07491)]
- [2026] **Joint Multi-Camera LiDAR Extrinsic Calibration via Learned Pairwise Initialization and Geometric Refinement** *CVPR 2026 Workshop URVI* [[paper](https://arxiv.org/abs/2605.31576)]
- [2026] **Logit-Attention Divergence: Mitigating Position Bias in Multi-Image Retrieval via Attention-Guided Calibration** [[paper](https://arxiv.org/abs/2605.11591)] [[code](https://github.com/brightXian/LAD)]
- [2026] **NICE FACT: Diagnosing and Calibrating VLMs in Quantitative Reasoning for Kinematic Physics** [[paper](https://arxiv.org/abs/2605.08452)]
- [2026] **Query2Uncertainty: Robust Uncertainty Quantification and Calibration for 3D Object Detection under Distribution Shift** *CVPR 2026* [[paper](https://arxiv.org/abs/2605.05328)] [[project](https://tillbeemelmanns.github.io/query2uncertainty/)]
- [2026] **Eye Controlled Mouse Cursor for Physically Disabled Individual using CNN** *Iconic Research and Engineering Journals* [[paper](https://doi.org/10.64388/irev9i11-1717896)]
- [2026] **DSegU-Net: diffusion-driven style transfer for visible-light pupil segmentation** *Measurement Science and Technology* [[paper](https://doi.org/10.1088/1361-6501/ae61e1)]
- [2026] **Socrates Loss: Unifying Confidence Calibration and Classification by Leveraging the Unknown** *TMLR 2026. https* [[paper](https://arxiv.org/abs/2604.12245)]
- [2026] **VL-Calibration: Decoupled Confidence Calibration for Large Vision-Language Models Reasoning** [[paper](https://arxiv.org/abs/2604.09529)]
- [2026] **Overconfidence and Calibration in Medical VQA: Empirical Findings and Hallucination-Aware Mitigation** [[paper](https://arxiv.org/abs/2604.02543)]
- [2026] **Research on VR Rendering Optimization Method Based on Deep Learning and Eye Tracking** *IEEE International Conference on Control, Electronics and Computer Technology (ICCECT)* [[paper](https://doi.org/10.1109/iccect68671.2026.11565181)]
- [2026] **Standalone VR-Based Softskill Enhancement and Tracking System** *International Conference on Communications and Signal Processing (ICCSP)* [[paper](https://doi.org/10.1109/iccsp68173.2026.11539666)]
- [2026] **A Novel Camera-to-Robot Calibration Method for Vision-Based Floor Measurements** [[paper](https://arxiv.org/abs/2603.15126)]
- [2026] **ProCal: Probability Calibration for Neighborhood-Guided Source-Free Domain Adaptation** [[paper](https://arxiv.org/abs/2603.18764)] [[code](https://github.com/zhengyinghit/ProCal)]
- [2026] **Statistical Characteristic-Guided Denoising for Rapid High-Resolution Transmission Electron Microscopy Imaging** [[paper](https://arxiv.org/abs/2603.18834)] [[code](https://github.com/HeasonLee/SCGN)]
- [2026] **Unpaired Cross-Domain Calibration of DMSP to VIIRS Nighttime Light Data Based on CUT Network** [[paper](https://arxiv.org/abs/2603.16385)]
- [2026] **Mind the Hitch: Dynamic Calibration and Articulated Perception for Autonomous Trucks** [[paper](https://arxiv.org/abs/2603.23711)]
- [2026] **NLiPsCalib: An Efficient Calibration Framework for High-Fidelity 3D Reconstruction of Curved Visuotactile Sensors** [[paper](https://arxiv.org/abs/2603.09319)]
- [2026] **calibfusion: Transformer-Based Differentiable Calibration for Radar-Camera Fusion Detection in Water-Surface Environments** [[paper](https://arxiv.org/abs/2603.06670)]
- [2026] **LiREC-Net: A Target-Free and Learning-Based Network for LiDAR, RGB, and Event Calibration** *CVPR 2026* [[paper](https://arxiv.org/abs/2602.21754)]
- [2026] **Unlocking Prototype Potential: An Efficient Tuning Framework for Few-Shot Class-Incremental Learning** [[paper](https://arxiv.org/abs/2602.05271)]
- [2026] **4D-CAAL: 4D Radar-Camera Calibration and Auto-Labeling for Autonomous Driving** [[paper](https://arxiv.org/abs/2601.21454)]
- [2026] **Gaze-Driven Cursor Control System** *IARJSET* [[paper](https://doi.org/10.17148/iarjset.2026.13135)]
- [2026] **Artificial Intelligence Pilot Vision: Contextual Cockpit Readout for VR/MR Training** *IEEE Access* [[paper](https://doi.org/10.1109/access.2026.3715823)]

##### 2025

- [2025] **Collimator-assisted high-precision calibration method for event cameras** [[paper](https://arxiv.org/abs/2512.16092)]
- [2025] **Flexible Camera Calibration using a Collimator System** [[paper](https://arxiv.org/abs/2512.16113)] [[code](https://github.com/LiangSK98/CollimatorCalibration)]
- [2025] **LECalib: Line-Based Event Camera Calibration** [[paper](https://arxiv.org/abs/2512.22441)] [[code](https://github.com/Zibin6/line_based_event_camera_calib)]
- [2025] **Towards Reliable Test-Time Adaptation: Style Invariance as a Correctness Likelihood** [[paper](https://arxiv.org/abs/2512.07390)]
- [2025] **Region-Specific Calibration Achieves Excellent Inter-Device Reliability for Smartphone Dermatology: A Multi-Device Benchmark on Korean Facial Skin** [[paper](https://arxiv.org/abs/2512.21988)]
- [2025] **WSCF-MVCC: Weakly-supervised Calibration-free Multi-view Crowd Counting** [[paper](https://arxiv.org/abs/2512.02359)] [[code](https://github.com/zqyq/Weakly-MVCC)]
- [2025] **Fixed-Budget Parameter-Efficient Training with Frozen Encoders Improves Multimodal Chest X-Ray Classification** [[paper](https://arxiv.org/abs/2512.21508)]
- [2025] **Comparative Analysis of Head Pose Estimation and Eye Gaze Tracking with Machine Learning Classifiers for Proctored Online Examination** *Wiley eBooks* [[paper](https://doi.org/10.1002/9781394302666.ch7)]
- [2025] **Eye Gaze Detection** *Iconic Research and Engineering Journals* [[paper](https://doi.org/10.64388/irev9i5-1712514)]
- [2025] **Lab Webcam Tracking** [[paper](https://osf.io/54qw6)]
- [2025] **A Linear Fractional Transformation Model and Calibration Method for Light Field Camera** [[paper](https://arxiv.org/abs/2511.03962)]
- [2025] **Optimal Pose Guidance for Stereo Calibration in 3D Deformation Measurement** [[paper](https://arxiv.org/abs/2511.18317)]
- [2025] **MODEST: Multi-Optics Depth-of-Field Stereo Dataset** [[paper](https://arxiv.org/abs/2511.20853)]
- [2025] **IoT-Enabled Camera-Based Eye Tracking and Data Analysis for Real-Time** *Medical Technologies Congress (TIPTEKNO)* [[paper](https://doi.org/10.1109/tiptekno68206.2025.11270163)]
- [2025] **A Multi-Modal Deep Learning Framework for Colorectal Pathology Diagnosis: Integrating Histological and Colonoscopy Data in a Pilot Study** [[paper](https://arxiv.org/abs/2509.06351)]
- [2025] **Gaze Authentication: Factors Influencing Authentication Performance** [[paper](https://arxiv.org/abs/2509.10969)]
- [2025] **Unleashing the Power of Discrete-Time State Representation: Ultrafast Target-based IMU-Camera Spatial-Temporal Calibration** [[paper](https://arxiv.org/abs/2509.12846)] [[code](https://github.com/JunlinSong/DT-VI-Calib)]
- [2025] **Generic Calibration: Pose Ambiguity/Linear Solution and Parametric-hybrid Pipeline** [[paper](https://arxiv.org/abs/2508.07217)]
- [2025] **Optimization-Based Calibration for Intravascular Ultrasound Volume Reconstruction** [[paper](https://arxiv.org/abs/2508.20605)]
- [2025] **Spectral Sensitivity Estimation with an Uncalibrated Diffraction Grating** [[paper](https://arxiv.org/abs/2508.00330)]
- [2025] **The Role of Teacher Calibration in Knowledge Distillation** [[paper](https://arxiv.org/abs/2508.20224)]
- [2025] **Closing the Modality Gap for Mixed Modality Search** [[paper](https://arxiv.org/abs/2507.19054)]
- [2025] **MamV2XCalib: V2X-based Target-less Infrastructure Camera Calibration with State Space Model** [[paper](https://arxiv.org/abs/2507.23595)] [[code](https://github.com/zhuyaoye/MamV2XCalib)]
- [2025] **Semantic-Aware Gaussian Process Calibration with Structured Layerwise Kernels for Deep Neural Networks** [[paper](https://arxiv.org/abs/2507.15987)]
- [2025] **Where are we with calibration under dataset shift in image classification?** *TMLR* [[paper](https://arxiv.org/abs/2507.07780)]
- [2025] **Real-Time Eye-Tracking-Based Cursor Control for Intelligent Human-Computer Interaction** *International Conference on Sensors and Related Networks (SENNET)* [[paper](https://doi.org/10.1109/sennet64220.2025.11136013)]
- [2025] **Let’s see what memory brings: advancing a virtual reality approach to support exploration of prospective memory and contamination** *Portuguese National Funding Agency for Science, Research and Technology (RCAAP Project by FCT)* [[paper](https://hdl.handle.net/10773/45853)]
- [2025] **Virtual reality design principles for psychophysiological interventions in dementia: A systematic review of research** *Computers in Human Behavior Reports* [[paper](https://doi.org/10.1016/j.chbr.2025.100758)]
- [2025] **A Novel ViDAR Device With Visual Inertial Encoder Odometry and Reinforcement Learning-Based Active SLAM Method** [[paper](https://arxiv.org/abs/2506.13100)]
- [2025] **Exposing and Mitigating Calibration Biases and Demographic Unfairness in MLLM Few-Shot In-Context Learning for Medical Image Classification** [[paper](https://arxiv.org/abs/2506.23298)] [[code](https://github.com/xingbpshen/medical-calibration-fairness-mllm)]
- [2025] **Iterative Camera-LiDAR Extrinsic Optimization via Surrogate Diffusion** [[paper](https://arxiv.org/abs/2506.14706)]
- [2025] **Transformer IMU Calibrator: Dynamic On-body IMU Calibration for Inertial Motion Capture** [[paper](https://arxiv.org/abs/2506.10580)] [[code](https://github.com/ZuoCX1996/TIC)]
- [2025] **Marker-Based Extrinsic Calibration Method for Accurate Multi-Camera 3D Reconstruction** [[paper](https://arxiv.org/abs/2505.02539)]
- [2025] **RC-AutoCalib: An End-to-End Radar-Camera Automatic Calibration Network** [[paper](https://arxiv.org/abs/2505.22427)] [[code](https://github.com/nycu-acm/RC-AutoCalib)]
- [2025] **AI-Assisted Cursor Navigation Using Eye Gaze Detection** *International Conference on Business Analytics for Technology and Security (ICBATS)* [[paper](https://doi.org/10.1109/icbats66542.2025.11258172)]
- [2025] **Noise Calibration and Spatial-Frequency Interactive Network for STEM Image Enhancement** [[paper](https://arxiv.org/abs/2504.02555)] [[code](https://github.com/HeasonLee/SFIN)]
- [2025] **Robust LiDAR-Camera Calibration with 2D Gaussian Splatting** [[paper](https://arxiv.org/abs/2504.00525)]
- [2025] **TT3D: Table Tennis 3D Reconstruction** [[paper](https://arxiv.org/abs/2504.10035)]
- [2025] **UniCalib: Targetless LiDAR-Camera Calibration via Probabilistic Flow on Unified Depth Representations** [[paper](https://arxiv.org/abs/2504.01416)]
- [2025] **Multi-Cali Anything: Dense Feature Multi-Frame Structure-from-Motion for Large-Scale Camera Array Calibration** [[paper](https://arxiv.org/abs/2503.00737)] [[code](https://github.com/YJJfish/Multi-Cali-Anything)]
- [2025] **Accurate Pose Estimation for Flight Platforms based on Divergent Multi-Aperture Imaging System** [[paper](https://arxiv.org/abs/2502.19708)]
- [2025] **Calibrated Multi-Preference Optimization for Aligning Diffusion Models** [[paper](https://arxiv.org/abs/2502.02588)]
- [2025] **High-precision visual navigation device calibration method based on collimator** [[paper](https://arxiv.org/abs/2502.18012)]
- [2025] **Navigating Semantic Drift in Task-Agnostic Class-Incremental Learning** [[paper](https://arxiv.org/abs/2502.07560)] [[code](https://github.com/fwu11/MACIL.git)]
- [2025] **PTZ-Calib: Robust Pan-Tilt-Zoom Camera Calibration** [[paper](https://arxiv.org/abs/2502.09075)] [[code](https://github.com/gjgjh/PTZ-Calib)]
- [2025] **Automatic Calibration of a Multi-Camera System with Limited Overlapping Fields of View for 3D Surgical Scene Reconstruction** [[paper](https://arxiv.org/abs/2501.16221)]
- [2025] **eKalibr: Dynamic Intrinsic Calibration for Event Cameras From First Principles of Events** [[paper](https://arxiv.org/abs/2501.05688)] [[code](https://github.com/Unsigned-Long/eKalibr)]
- [2025] **Universal Online Temporal Calibration for Optimization-based Visual-Inertial Navigation Systems** [[paper](https://arxiv.org/abs/2501.01788)]

##### 2024

- [2024] **Parametric ρ-Norm Scaling Calibration** [[paper](https://arxiv.org/abs/2412.15301)]
- [2024] **Boost 3D Reconstruction using Diffusion-based Monocular Camera Calibration** [[paper](https://arxiv.org/abs/2411.17240)]
- [2024] **Event Ellipsometer: Event-based Mueller-Matrix Video Imaging** [[paper](https://arxiv.org/abs/2411.17313)]
- [2024] **UMFC: Unsupervised Multi-Domain Feature Calibration for Vision-Language Models** [[paper](https://arxiv.org/abs/2411.06921)] [[code](https://github.com/GIT-LJc/UMFC)]
- [2024] **Advanced Gaming using Eye Gesture Recognition** *International Journal For Multidisciplinary Research* [[paper](https://doi.org/10.36948/ijfmr.2024.v06i06.29229)]
- [2024] **A Note on Geometric Calibration of Multiple Cameras and Projectors** [[paper](https://arxiv.org/abs/2410.18511)]
- [2024] **Consistency Calibration: Improving Uncertainty Calibration via Consistency among Perturbed Neighbors** [[paper](https://arxiv.org/abs/2410.12295)]
- [2024] **Feature Clipping for Uncertainty Calibration** [[paper](https://arxiv.org/abs/2410.19796)]
- [2024] **Fractal Calibration for long-tailed object detection** [[paper](https://arxiv.org/abs/2410.11774)] [[code](https://github.com/kostas1515/FRACAL)]
- [2024] **High-quality Animatable Eyelid Shapes from Lightweight Captures** [[paper](https://arxiv.org/abs/2410.01360)] [[code](https://github.com/StoryMY/AniEyelid)]
- [2024] **Physics-Free Spectrally Multiplexed Photometric Stereo under Unknown Spectral Composition** [[paper](https://arxiv.org/abs/2410.20716)]
- [2024] **AITracker: A neural network designed for efficient and affordable eye tracking** *IEEE Annual Ubiquitous Computing, Electronics & Mobile Communication Conference (UEMCON)* [[paper](https://doi.org/10.1109/uemcon62879.2024.10754664)]
- [2024] **Camera Calibration using a Collimator System** [[paper](https://arxiv.org/abs/2409.20034)] [[code](https://github.com/LiangSK98/CollimatorCalibration)]
- [2024] **In Flight Boresight Rectification for Lightweight Airborne Pushbroom Imaging Spectrometry** [[paper](https://arxiv.org/abs/2409.06520)]
- [2024] **TSBP: Improving Object Detection in Histology Images via Test-time Self-guided Bounding-box Propagation** [[paper](https://arxiv.org/abs/2409.16678)] [[code](https://github.com/jwhgdeu/TSBP)]
- [2024] **Variation of Camera Parameters due to Common Physical Changes in Focal Length and Camera Pose** [[paper](https://arxiv.org/abs/2409.01171)]
- [2024] **Geometric Artifact Correction for Symmetric Multi-Linear Trajectory CT: Theory, Method, and Generalization** [[paper](https://arxiv.org/abs/2408.15069)]
- [2024] **Kalib: Easy Hand-Eye Calibration with Reference Point Tracking** [[paper](https://arxiv.org/abs/2408.10562)]
- [2024] **VQ4DiT: Efficient Post-Training Vector Quantization for Diffusion Transformers** [[paper](https://arxiv.org/abs/2408.17131)]
- [2024] **YOCO: You Only Calibrate Once for Accurate Extrinsic Parameter in LiDAR-Camera Systems** [[paper](https://arxiv.org/abs/2407.18043)]
- [2024] **Multi-Camera Hand-Eye Calibration for Human-Robot Collaboration in Industrial Robotic Workcells** [[paper](https://arxiv.org/abs/2406.11392)] [[code](https://github.com/davidea97/Multi-Camera-Hand-Eye-Calibration.git)]
- [2024] **Selectively Answering Visual Questions** [[paper](https://arxiv.org/abs/2406.00980)]
- [2024] **Eye-tracking as a tool for researching user behavior** *COMPUTER-INTEGRATED TECHNOLOGIES EDUCATION SCIENCE PRODUCTION* [[paper](https://doi.org/10.36910/6775-2524-0560-2024-55-23)]
- [2024] **Improving Transferable Targeted Adversarial Attack via Normalized Logit Calibration and Truncated Feature Mixing** [[paper](https://arxiv.org/abs/2405.06340)]
- [2024] **Mask-TS Net: Mask Temperature Scaling Uncertainty Calibration for Polyp Segmentation** [[paper](https://arxiv.org/abs/2405.05830)]
- [2024] **Minimal Perspective Autocalibration** *CVPR 2024* [[paper](https://arxiv.org/abs/2405.05605)] [[code](https://github.com/andreadalcin/MinimalPerspectiveAutocalibration)]
- [2024] **On Calibration of Object Detectors: Pitfalls, Evaluation and Baselines** [[paper](https://arxiv.org/abs/2405.20459)] [[code](https://github.com/fiveai/detection_calibration)]
- [2024] **Communicating Eye Gaze Cues in Remote Collaboration on Physical Tasks** *Wiley eBooks* [[paper](https://dx.doi.org/10.1002/9781119719830.ch5)]
- [2024] **A Minimal Set of Parameters Based Depth-Dependent Distortion Model and Its Calibration Method for Stereo Vision Systems** [[paper](https://arxiv.org/abs/2404.19242)]
- [2024] **A Universal Protocol to Benchmark Camera Calibration for Sports** [[paper](https://arxiv.org/abs/2404.09807)]
- [2024] **ESC: Evolutionary Stitched Camera Calibration in the Wild** [[paper](https://arxiv.org/abs/2404.12694)]
- [2024] **3DGS-Calib: 3D Gaussian Splatting for Multimodal SpatioTemporal Calibration** *IROS 2024* [[paper](https://arxiv.org/abs/2403.11577)]
- [2024] **Automatic Spatial Calibration of Near-Field MIMO Radar With Respect to Optical Depth Sensors** [[paper](https://arxiv.org/abs/2403.10981)]
- [2024] **Joint Spatial-Temporal Calibration for Camera and Global Pose Sensor** [[paper](https://arxiv.org/abs/2403.00976)]
- [2024] **The active visual sensing methods for robotic welding: review, tutorial and prospect** [[paper](https://arxiv.org/abs/2405.00685)]
- [2024] **SDGE: Stereo Guided Depth Estimation for 360^\circ Camera Sets** [[paper](https://arxiv.org/abs/2402.11791)]
- [2024] **The Influence of Autofocus Lenses in the Camera Calibration Process** [[paper](https://arxiv.org/abs/2402.04686)]
- [2024] **LiDAR-PTQ: Post-Training Quantization for Point Cloud 3D Object Detection** *ICLR 2024* [[paper](https://arxiv.org/abs/2401.15865)] [[code](https://github.com/StiphyJay/LiDAR-PTQ)]
- [2024] **TUMTraf Event: Calibration and Fusion Resulting in a Dataset for Roadside Event-Based and RGB Cameras** [[paper](https://arxiv.org/abs/2401.08474)]
- [2024] **Real-time eye tracking using representation learning and regression** *Joint International Conference on Data Science & Management of Data (CODS-COMAD)* [[paper](https://doi.org/10.1145/3632410.3632416)]

##### 2023

- [2023] **iKUN: Speak to Trackers without Retraining** [[paper](https://arxiv.org/abs/2312.16245)] [[code](https://github.com/dyhBUPT/iKUN)]
- [2023] **Out-of-Distribution Detection in Long-Tailed Recognition with Calibrated Outlier Class Learning** [[paper](https://arxiv.org/abs/2312.10686)] [[code](https://github.com/mala-lab/COCL)]
- [2023] **CalibFormer: A Transformer-based Automatic LiDAR-Camera Calibration Network** [[paper](https://arxiv.org/abs/2311.15241)]
- [2023] **Fixation-based Self-calibration for Eye Tracking in VR Headsets** [[paper](https://arxiv.org/abs/2311.00391)]
- [2023] **W-HMR: Monocular Human Mesh Recovery in World Space with Weak-Supervised Calibration** [[paper](https://arxiv.org/abs/2311.17460)] [[project](https://yw0208.github.io/w-hmr/)]
- [2023] **EdgeCalib: Multi-Frame Weighted Edge Features for Automatic Targetless LiDAR-Camera Calibration** [[paper](https://arxiv.org/abs/2310.16629)]
- [2023] **Exploring Large Language Models for Multi-Modal Out-of-Distribution Detection** [[paper](https://arxiv.org/abs/2310.08027)]
- [2023] **How to turn your camera into a perfect pinhole model** [[paper](https://arxiv.org/abs/2309.11326)]
- [2023] **PseudoCal: Towards Initialisation-Free Deep Learning-Based Camera-LiDAR Self-Calibration** [[paper](https://arxiv.org/abs/2309.09855)]
- [2023] **A Novel Calibration Method for Binocular Eye Tracking Systems** [[paper](https://arxiv.org/abs/2305.12345)]

[⬆ Back to top](#paper-list)

#### Infrared-Based Tracking

##### 2026

- [2026] **IoT-Enabled Vision-Based Assistance System for Paralyzed Individuals with Real-Time Remote Alerts** *International Electronic Conference on Sensors and Applications (ECSA)* [[paper](https://doi.org/10.3390/engproc2026163070)]
- [2026] **Real-Time Webcam-Based Eye Tracking for AI-Assisted Reading Analysis in Web Environments** *Journal of Innovative Science and Engineering (JISE)* [[paper](https://doi.org/10.38088/jise.1873959)]
- [2026] **The Unity Playback System: A tool for visualizing behavioral data in 3D Unity virtual environments** *Behavior Research Methods* [[paper](https://doi.org/10.3758/s13428-026-03136-4)]
- [2026] **OpenCV-Based Eye Movement Detection for Cursor Navigation** *Journal of Science Engineering Technology and Management Sciences* [[paper](https://doi.org/10.64771/jsetms.2026.v03.i07.pp1013-1018)]
- [2026] **Exploring Computer Vision-Based Models for Multi-Person Attention Analysis** *ODU Digital Commons (Old Dominion University)* [[paper](https://digitalcommons.odu.edu/knowledge_expo/2026expo/postersession2/21)]
- [2026] **Unmasking conversational bias in AI multiagent systems.** *MED* [[paper](https://doi.org/10.1371/journal.pone.0355458)]

##### 2025

- [2025] **Growth and Prospects of the Spain Eye Tracking Market: 2023–2030** *Zenodo (CERN European Organization for Nuclear Research)* [[paper](https://doi.org/10.5281/zenodo.17790191)]
- [2025] **Middle East Eye Tracking Market: Trends, Drivers, and Opportunities (2023–2030)** *Zenodo (CERN European Organization for Nuclear Research)* [[paper](https://doi.org/10.5281/zenodo.17790326)]
- [2025] **Advancing Insights: A Comprehensive Analysis of the Africa Eye Tracking Market (2023–2030)** *Zenodo (CERN European Organization for Nuclear Research)* [[paper](https://doi.org/10.5281/zenodo.17790066)]
- [2025] **Latin America Eye Tracking Market: Growth, Drivers, and Future Prospects (2023–2030)** *Zenodo (CERN European Organization for Nuclear Research)* [[paper](https://doi.org/10.5281/zenodo.17790250)]
- [2025] **Advancing Human-Computer Interaction: A Comprehensive Analysis of the Italy Eye Tracking Market (2023–2030)** *Zenodo (CERN European Organization for Nuclear Research)* [[paper](https://doi.org/10.5281/zenodo.17790122)]
- [2025] **Eye-Tracked Virtual Reality: A Comprehensive Survey on Methods and Privacy Challenges** *Proceedings of the IEEE* [[paper](https://arxiv.org/abs/2305.14080)]
- [2025] **Eye on Target: Embedded Robotic Emulation of Mammalian Gaze Fixation Using Computer Vision** *IEEE SoutheastCon* [[paper](https://doi.org/10.1109/southeastcon56624.2025.10971721)]
- [2025] **Using virtual reality for assessment of physiologic monitoring measures in pediatric pain populations** *OpenBU (Boston University)* [[paper](https://hdl.handle.net/2144/52324)]

##### 2024

- [2024] **Eye-tracking in Mixed Reality for Diagnosis of Neurodegenerative Diseases** *Annual International Conference of the IEEE Engineering in Medicine and Biology Society (EMBC)* [[paper](https://arxiv.org/abs/2404.12984)]
- [2024] **PRESENCE ONLINE: WHAT DOES ENHANCED PRESENCE REALLY MEAN?** *EDULEARN proceedings* [[paper](https://doi.org/10.21125/edulearn.2024.0605)]
- [2024] **eyeScrollR: A software method for reproducible mapping of eye-tracking data from scrollable web pages** *Behavior Research Methods* [[paper](https://dx.doi.org/10.3758/s13428-024-02343-1)]
- [2024] **Human Attention in Virtual Reality Applications: Exploration of VR Artwork** *NECTAR - Northampton Electronic Collection of Thesis and Research (University of Northampton)* [[paper](https://nectar.northampton.ac.uk/id/eprint/20835/1/Dohan_Murtada_2024_Human_Attention_in_Virtual_Reality_Applications_Exploration_of_VR_Artwork.pdf)]

[⬆ Back to top](#paper-list)

#### Gaze Estimation

##### 2025

- [2025] **Prediction of Gaze Point Using Deep Learning and Raspberry Pi** *Lecture notes in networks and systems* [[paper](https://doi.org/10.1007/978-981-96-5822-0_9)]

[⬆ Back to top](#paper-list)

#### Fixation Detection

##### 2025

- [2025] **Advancing Visual Intelligence: A Comprehensive Overview on the Russia Eye Tracking Market (2023–2030)** *Zenodo (CERN European Organization for Nuclear Research)* [[paper](https://doi.org/10.5281/zenodo.17789866)]

[⬆ Back to top](#paper-list)

#### Gaming & VR

##### 2025

- [2025] **Exploring Webcam Eye Tracking Software for Robotic Process Automation: A Pilot Benchmarking Study** *Lecture notes in business information processing* [[paper](https://doi.org/10.1007/978-3-031-92474-3_28)]

[⬆ Back to top](#paper-list)

#### Eyetracking in AR

##### 2025

- [2025] **A Mixed Reality-Based Method for Gaze-Dependent Lighting Experiment** *Communications in computer and information science* [[paper](https://doi.org/10.1007/978-3-031-94165-8_19)]

[⬆ Back to top](#paper-list)

### Gaze Analysis Algorithms

#### Gaze Estimation

##### 2026

- [2026] **A Dual Lens on Human Interaction: Grounding Social Video Reasoning with Dense Gaze Dynamics** [[paper](https://arxiv.org/abs/2612.01202)]
- [2026] **LiquidGazeNet: Towards Event-Based Near-Eye Gaze Estimation under Low-Light Conditions** [[paper](https://arxiv.org/abs/2611.30392)]
- [2026] **FlexGaze: Weakly Supervised Gaze Estimation at Scale** [[paper](https://arxiv.org/abs/2611.30012)] [[code](https://github.com/ihp-lab/FlexGaze)]
- [2026] **A Study on Performance Enhancement of a Webcam-Based Real-Time Eye-Tracking System** [[paper](https://arxiv.org/abs/2611.21233)]
- [2026] **Driver Gaze Target Identification via Gaze Estimation and Structured Driving Scene Understanding** [[paper](https://arxiv.org/abs/2611.25771)]
- [2026] **EyeTAG: Eye Trajectory-Aware Gaze Estimation** [[paper](https://arxiv.org/abs/2610.00922)] [[code](https://github.com/peter8366/EyeTAG)]
- [2026] **GazeDiT: Gaze-Accurate Diffusion Image Generation for Eye Tracking via Spatial Conditioning** [[paper](https://arxiv.org/abs/2609.17814)]
- [2026] **Marker-free eye-gaze estimation using a single image and depth from defocus** [[paper](https://arxiv.org/abs/2609.09610)]
- [2026] **SeetaPsych v1.0: An Open-source Computer Vision Toolkit for Behavior-based Psychological Measurement** [[paper](https://arxiv.org/abs/2609.19719)]
- [2026] **Self-Supervised Multi-View 3D Gaze Target Estimation via Probabilistic Ray Marching** [[paper](https://arxiv.org/abs/2609.07415)]
- [2026] **TransGaze-Object: Transformer Based Driver Gaze Object Prediction Framework in Real Driving** [[paper](https://arxiv.org/abs/2609.10139)]
- [2026] **Gaze Target Estimation Anywhere with Concepts** [[paper](https://arxiv.org/abs/2608.11367)]
- [2026] **A Biometric Sensor Network to Enable Real-Time Measurement of Individual Student Engagement in STEM Lecture Environments** [[paper](https://arxiv.org/abs/2607.28944)]
- [2026] **Factor-Informed Uncertainty Distillation for Gaze Estimation** [[paper](https://arxiv.org/abs/2607.20072)]
- [2026] **Gaze-Anchored Social Net: Decoding Implicit Relations via Joint Modeling** [[paper](https://arxiv.org/abs/2607.22847)]
- [2026] **How Much Future Helps? A Controlled Study of Future-Privileged Supervision for Causal Egocentric Gaze Estimation** [[paper](https://arxiv.org/abs/2607.01437)]
- [2026] **PAGE: Towards Practical Human-level Gaze Target Estimation** [[paper](https://arxiv.org/abs/2607.04860)]
- [2026] **AA: A Multi-view Multimodal Dataset for Screen-based Gaze Estimation** [[paper](https://arxiv.org/abs/2606.31211)]
- [2026] **Multi-scale Object-Aware Gaze Estimation via Geometric Reasoning** [[paper](https://arxiv.org/abs/2606.29334)]
- [2026] **Data-driven Head Motion Generation through Natural Gaze-Head Coordination** [[paper](https://arxiv.org/abs/2605.25810)]
- [2026] **Gaze4HRI: Zero-shot Benchmarking Gaze Estimation Neural-Networks for Human-Robot Interaction** [[paper](https://arxiv.org/abs/2605.04770)]
- [2026] **GMGaze: MoE-Based Context-Aware Gaze Estimation with CLIP and Multiscale Transformer** [[paper](https://arxiv.org/abs/2605.00799)]
- [2026] **LISA: Language-guided Interference-aware Spatial-Frequency Attention for Driver Gaze Estimation** [[paper](https://arxiv.org/abs/2605.17287)] [[code](https://github.com/Mason-bupt/LISA)]
- [2026] **Low Latency Gaze Tracking via Latent Optical Sensing** [[paper](https://arxiv.org/abs/2605.17990)]
- [2026] **PicoEyes: Unified Gaze Estimation Framework for Mixed Reality with a Large-Scale Multi-View Dataset** [[paper](https://arxiv.org/abs/2605.07188)]
- [2026] **Semi-Supervised Gaze Estimation via Disentangled Subspace Contrastive Learning** [[paper](https://arxiv.org/abs/2605.27080)] [[code](https://github.com/da60266/DSCL)]
- [2026] **Investigating Bias and Fairness in Appearance-based Gaze Estimation** [[paper](https://arxiv.org/abs/2604.10707)]
- [2026] **Rapidly deploying on-device eye tracking by distilling visual foundation models** [[paper](https://arxiv.org/abs/2604.02509)]
- [2026] **See Through the Noise: Improving Domain Generalization in Gaze Estimation** [[paper](https://arxiv.org/abs/2604.16562)]
- [2026] **SGAP-Gaze: Scene Grid Attention Based Point-of-Gaze Estimation Network for Driver Gaze** [[paper](https://arxiv.org/abs/2604.19888)]
- [2026] **OmniRobotHome: A Multi-Camera Home Platform for Real-Time Human-Robot Interaction** [[paper](https://arxiv.org/abs/2604.28197)]
- [2026] **Alfa: Attentive Low-Rank Filter Adaptation for Structure-Aware Cross-Domain Personalized Gaze Estimation** [[paper](https://arxiv.org/abs/2603.08445)]
- [2026] **GazeOnce360: Fisheye-Based 360° Multi-Person Gaze Estimation with Global-Local Feature Fusion** [[paper](https://arxiv.org/abs/2603.17161)] [[project](https://caizhuojiang.github.io/GazeOnce360/)]
- [2026] **GazeShift: Unsupervised Gaze Estimation and Dataset for VR** [[paper](https://arxiv.org/abs/2603.07832)] [[code](https://github.com/gazeshift3/gazeshift)]
- [2026] **Is Geometry Enough? An Evaluation of Landmark-Based Gaze Estimation** [[paper](https://arxiv.org/abs/2603.24724)] [[code](https://github.com/daniele-agostinelli/LandmarkGaze.git)]
- [2026] **Real-time Appearance-based Gaze Estimation for Open Domains** [[paper](https://arxiv.org/abs/2603.26945)]
- [2026] **GazeMoE: Perception of Gaze Target with Mixture-of-Experts** [[paper](https://arxiv.org/abs/2603.06256)] [[project](https://huggingface.co/zdai257/GazeMoE)]
- [2026] **HiFiGaze: Improving Eye Tracking Accuracy Using Screen Content Knowledge** [[paper](https://arxiv.org/abs/2603.19588)]
- [2026] **The Nonverbal Gap: Toward Affective Computer Vision for Safer and More Equitable Online Dating** [[paper](https://arxiv.org/abs/2603.26727)]
- [2026] **ARGaze: Autoregressive Transformers for Online Egocentric Gaze Estimation** [[paper](https://arxiv.org/abs/2602.05132)]
- [2026] **Egocentric Gaze Estimation via Neck-Mounted Camera** [[paper](https://arxiv.org/abs/2602.11669)]
- [2026] **EyeTheia: A Lightweight and Accessible Eye-Tracking Toolbox** [[paper](https://arxiv.org/abs/2601.06279)]
- [2026] **GazeD: Context-Aware Diffusion for Accurate 3D Gaze Estimation** [[paper](https://arxiv.org/abs/2601.12948)]
- [2026] **GazeFormer-MoE: Context-Aware Gaze Estimation via CLIP and MoE Transformer** [[paper](https://arxiv.org/abs/2601.12316)]

##### 2025

- [2025] **Learning Spatio-Temporal Feature Representations for Video-Based Gaze Estimation** [[paper](https://arxiv.org/abs/2512.17673)]
- [2025] **Hybrid-Domain Adaptative Representation Learning for Gaze Estimation** [[paper](https://arxiv.org/abs/2511.13222)] [[code](https://github.com/da60266/HARL)]
- [2025] **OmniGaze: Reward-inspired Generalizable Gaze Estimation In The Wild** [[paper](https://arxiv.org/abs/2510.13660)]
- [2025] **CapStARE: Capsule-based Sequential Architecture for Robust and Efficient Gaze Estimation** [[paper](https://arxiv.org/abs/2509.19936)] [[code](https://github.com/toukapy/capsStare)]
- [2025] **Gaze Estimation for Human-Robot Interaction: Analysis Using the NICO Platform** [[paper](https://arxiv.org/abs/2509.24001)]
- [2025] **Pose-Robust Calibration Strategy for Point-of-Gaze Estimation on Mobile Phones** [[paper](https://arxiv.org/abs/2508.10268)]
- [2025] **Roll Your Eyes: Gaze Redirection via Explicit 3D Eyeball Rotation** [[paper](https://arxiv.org/abs/2508.06136)]
- [2025] **WEBEYETRACK: Scalable Eye-Tracking for the Browser via On-Device Few-Shot Personalization** [[paper](https://arxiv.org/abs/2508.19544)] [[code](https://github.com/RedForestAi/WebEyeTrack)]
- [2025] **EyeSeg: An Uncertainty-Aware Eye Segmentation Framework for AR/VR** [[paper](https://arxiv.org/abs/2507.09649)] [[code](https://github.com/JethroPeng/EyeSeg)]
- [2025] **Stable Tracking of Eye Gaze Direction During Ophthalmic Surgery** [[paper](https://arxiv.org/abs/2507.00635)]
- [2025] **Evaluating Sensitivity Parameters in Smartphone-Based Gaze Estimation: A Comparative Study of Appearance-Based and Infrared Eye Trackers** [[paper](https://arxiv.org/abs/2506.11932)]
- [2025] **GazeNLQ @ Ego4D Natural Language Queries Challenge 2025** [[paper](https://arxiv.org/abs/2506.05782)] [[code](https://github.com/stevenlin510/GazeNLQ)]
- [2025] **OpenFace 3.0: A Lightweight Multitask System for Comprehensive Facial Behavior Analysis** [[paper](https://arxiv.org/abs/2506.02891)]
- [2025] **A Generalized Label Shift Perspective for Cross-Domain Gaze Estimation** [[paper](https://arxiv.org/abs/2505.13043)]
- [2025] **DHECA-SuperGaze: Dual Head-Eye Cross-Attention and Super-Resolution for Unconstrained Gaze Estimation** [[paper](https://arxiv.org/abs/2505.08426)]
- [2025] **GA3CE: Unconstrained 3D Gaze Estimation with Gaze-Aware 3D Context Encoding** [[paper](https://arxiv.org/abs/2505.10671)]
- [2025] **MAC-Gaze: Motion-Aware Continual Calibration for Mobile Gaze Tracking** [[paper](https://arxiv.org/abs/2505.22769)]
- [2025] **MAGE: A Multi-task Architecture for Gaze Estimation with an Efficient Calibration Module** [[paper](https://arxiv.org/abs/2505.16384)]
- [2025] **Ocular Authentication: Fusion of Gaze and Periocular Modalities** [[paper](https://arxiv.org/abs/2505.17343)]
- [2025] **DMAGaze: Gaze Estimation Based on Feature Disentanglement and Multi-Scale Attention** [[paper](https://arxiv.org/abs/2504.11160)]
- [2025] **HOIGaze: Gaze Estimation During Hand-Object Interactions in Extended Reality Exploiting Eye-Hand-Head Coordination** [[paper](https://arxiv.org/abs/2504.19828)]
- [2025] **Occlusion-aware Driver Monitoring System using the Driver Monitoring Dataset** [[paper](https://arxiv.org/abs/2504.20677)]
- [2025] **Trade-offs in Privacy-Preserving Eye Tracking through Iris Obfuscation: A Benchmarking Study** [[paper](https://arxiv.org/abs/2504.10267)]
- [2025] **Iris Style Transfer: Enhancing Iris Recognition with Style Features and Privacy Preservation through Neural Style Transfer** [[paper](https://arxiv.org/abs/2503.04707)]
- [2025] **3D Prior is All You Need: Cross-Task Few-shot 2D Gaze Estimation** [[paper](https://arxiv.org/abs/2502.04074)]
- [2025] **Differential Contrastive Training for Gaze Estimation** [[paper](https://arxiv.org/abs/2502.20128)] [[code](https://github.com/LinZhang-bjtu/DCGaze)]
- [2025] **Enhancing 3D Gaze Estimation in the Wild using Weak Supervision with Gaze Following Labels** [[paper](https://arxiv.org/abs/2502.20249)]
- [2025] **Personalized Federated Learning for Egocentric Video Gaze Estimation with Comprehensive Parameter Frezzing** [[paper](https://arxiv.org/abs/2502.18123)]
- [2025] **Quantifying the Impact of Motion on 2D Gaze Estimation in Real-World Mobile Interactions** [[paper](https://arxiv.org/abs/2502.10570)]
- [2025] **SecureGaze: Defending Gaze Estimation Against Backdoor Attacks** [[paper](https://arxiv.org/abs/2502.20306)]
- [2025] **UniGaze: Towards Universal Gaze Estimation via Large-scale Pre-Training** [[paper](https://arxiv.org/abs/2502.02307)] [[code](https://github.com/ut-vision/UniGaze)]
- [2025] **Enhancing accuracy of uncertainty estimation in appearance-based gaze tracking with probabilistic evaluation and calibration** *CVPR 2026* [[paper](https://arxiv.org/abs/2501.14894)]

##### 2024

- [2024] **EM-Net: Gaze Estimation with Expectation Maximization Algorithm** [[paper](https://arxiv.org/abs/2412.08074)]
- [2024] **Gaze Label Alignment: Alleviating Domain Shift for Gaze Estimation** [[paper](https://arxiv.org/abs/2412.15601)]
- [2024] **Suppressing Uncertainty in Gaze Estimation** [[paper](https://arxiv.org/abs/2412.12890)]
- [2024] **GazeGaussian: High-Fidelity Gaze Redirection with 3D Gaussian Splatting** [[paper](https://arxiv.org/abs/2411.12981)] [[project](https://ucwxb.github.io/GazeGaussian)]
- [2024] **GazeGen: Gaze-Driven User Interaction for Visual Content Generation** [[paper](https://arxiv.org/abs/2411.04335)]
- [2024] **LG-Gaze: Learning Geometry-aware Continuous Prompts for Language-Guided Gaze Estimation** [[paper](https://arxiv.org/abs/2411.08606)]
- [2024] **Lightweight Gaze Estimation Model Via Fusion Global Information** [[paper](https://arxiv.org/abs/2411.18064)]
- [2024] **Multi-task Gaze Estimation Via Unidirectional Convolution** [[paper](https://arxiv.org/abs/2411.18061)]
- [2024] **Zero-Shot Pupil Segmentation with SAM 2: A Case Study of Over 14 Million Images** [[paper](https://arxiv.org/abs/2410.08926)]
- [2024] **Cross-Dataset Gaze Estimation by Evidential Inter-intra Fusion** [[paper](https://arxiv.org/abs/2409.04766)]
- [2024] **GAZEploit: Remote Keystroke Inference Attack by Gaze Estimation from Avatar Views in VR/MR Devices** [[paper](https://arxiv.org/abs/2409.08122)]
- [2024] **Merging Multiple Datasets for Improved Appearance-Based Gaze Estimation** [[paper](https://arxiv.org/abs/2409.00912)] [[code](https://github.com/HKUST-NISL/GazeSetMerge)]
- [2024] **Upper-Body Pose-based Gaze Estimation for Privacy-Preserving 3D Gaze Target Detection** *ECCV 2024* [[paper](https://arxiv.org/abs/2409.17886)] [[code](https://github.com/intelligolabs/privacy-gtd-3D)]
- [2024] **Causal Representation-Based Domain Generalization on Gaze Estimation** [[paper](https://arxiv.org/abs/2408.16964)]
- [2024] **CondSeg: Ellipse Estimation of Pupil and Iris via Conditioned Segmentation** [[paper](https://arxiv.org/abs/2408.17231)]
- [2024] **GEM: Context-Aware Gaze EstiMation with Visual Search Behavior Matching for Chest Radiograph** [[paper](https://arxiv.org/abs/2408.05502)] [[code](https://github.com/Tiger-SN/GEM)]
- [2024] **PrivateGaze: Preserving User Privacy in Black-box Mobile Gaze Tracking Services** [[paper](https://arxiv.org/abs/2408.00950)]
- [2024] **3D Gaze Tracking for Studying Collaborative Interactions in Mixed-Reality Environments** [[paper](https://arxiv.org/abs/2406.11003)]
- [2024] **ELF-UA: Efficient Label-Free User Adaptation in Gaze Estimation** [[paper](https://arxiv.org/abs/2406.09481)]
- [2024] **Improving Domain Generalization on Gaze Estimation via Branch-out Auxiliary Regularization** [[paper](https://arxiv.org/abs/2405.01439)]
- [2024] **Learning Gaze-aware Compositional GAN** [[paper](https://arxiv.org/abs/2405.20643)]
- [2024] **Spatio-Temporal Attention and Gaussian Processes for Personalized Video Gaze Estimation** *CVPR 2024 Gaze workshop* [[paper](https://arxiv.org/abs/2404.05215)] [[code](https://github.com/jswati31/stage)]
- [2024] **CLIP-Gaze: Towards General Gaze Estimation via Visual-Linguistic Model** [[paper](https://arxiv.org/abs/2403.05124)]
- [2024] **Modeling State Shifting via Local-Global Distillation for Event-Frame Gaze Tracking** [[paper](https://arxiv.org/abs/2404.00548)] [[code](https://github.com/jdjdli/Denoise_distill_EF_gazetracker)]
- [2024] **Using Deep Learning to Increase Eye-Tracking Robustness, Accuracy, and Precision in Virtual Reality** [[paper](https://arxiv.org/abs/2403.19768)]
- [2024] **What Do You See in Vehicle? Comprehensive Vision Solution for In-Vehicle Gaze Estimation** [[paper](https://arxiv.org/abs/2403.15664)]
- [2024] **Comparative Analysis of Kinect-Based and Oculus-Based Gaze Region Estimation Methods in a Driving Simulator** [[paper](https://arxiv.org/abs/2402.05248)]
- [2024] **CrossGaze: A Strong Method for 3D Gaze Estimation in the Wild** [[paper](https://arxiv.org/abs/2402.08316)]
- [2024] **PrivatEyes: Appearance-based Gaze Estimation Using Federated Secure Multi-Party Computation** [[paper](https://arxiv.org/abs/2402.18970)]
- [2024] **SLYKLatent: A Learning Framework for Gaze Estimation Using Deep Facial Feature Learning** [[paper](https://arxiv.org/abs/2402.01555)]
- [2024] **Appearance Debiased Gaze Estimation via Stochastic Subject-Wise Adversarial Learning** [[paper](https://arxiv.org/abs/2401.13865)]
- [2024] **Test-Time Personalization with Meta Prompt for Gaze Estimation** [[paper](https://arxiv.org/abs/2401.01577)] [[code](https://github.com/hmarkamcan/TPGaze)]

##### 2023

- [2023] **GazeCLIP: Enhancing Gaze Estimation Through Text-Guided Multimodal Learning** [[paper](https://arxiv.org/abs/2401.00260)]
- [2023] **Low-cost Geometry-based Eye Gaze Detection using Facial Landmarks Generated through Deep Learning** [[paper](https://arxiv.org/abs/2401.00406)]
- [2023] **UVAGaze: Unsupervised 1-to-2 Views Adaptation for Gaze Estimation** [[paper](https://arxiv.org/abs/2312.15644)] [[code](https://github.com/MickeyLLG/UVAGaze)]
- [2023] **Appearance-based gaze estimation enhanced with synthetic images using deep neural networks** [[paper](https://arxiv.org/abs/2311.14175)]
- [2023] **GazeForensics: DeepFake Detection via Gaze-guided Spatial Inconsistency Learning** [[paper](https://arxiv.org/abs/2311.07075)]
- [2023] **Zero-Shot Segmentation of Eye Features Using the Segment Anything Model (SAM)** [[paper](https://arxiv.org/abs/2311.08077)]
- [2023] **End-to-end Video Gaze Estimation via Capturing Head-face-eye Spatial-temporal Interaction Context** [[paper](https://arxiv.org/abs/2310.18131)] [[code](https://github.com/zgchen33/MCGaze)]
- [2023] **Semi-Synthetic Dataset Augmentation for Application-Specific Gaze Estimation** [[paper](https://arxiv.org/abs/2310.18469)]

##### 2022

- [2022] **Deep Learning for Appearance-Based Gaze Estimation** [[paper](https://arxiv.org/abs/2206.12345)]

##### 2021

- [2021] **L2CS-Net: Learning to Calibrate for Gaze Estimation** [[paper](https://arxiv.org/abs/2103.06473)]

[⬆ Back to top](#paper-list)

#### Fixation Detection

##### 2024

- [2024] **A Framework for Pupil Tracking with Event Cameras** [[paper](https://arxiv.org/abs/2407.16665)]

##### 2006

- [2006] **Real-Time Fixation Detection Using Velocity-Threshold Identification (I-VT)** [[paper](https://doi.org/10.1016/j.visres.2005.07.007)]

[⬆ Back to top](#paper-list)

#### Scanpath Analysis

##### 2026

- [2026] **Gaze-to-text Generation: Beyond Categorical Decoding of Human Attention** [[paper](https://arxiv.org/abs/2607.23917)]
- [2026] **What They Saw, Not Just Where They Looked: Semantic Scanpath Similarity via VLMs and NLP metric** [[paper](https://arxiv.org/abs/2604.08494)]

##### 2025

- [2025] **DiffEye: Diffusion-Based Continuous Eye-Tracking Data Generation Conditioned on Natural Images** [[paper](https://arxiv.org/abs/2509.16767)]
- [2025] **Modeling Human Gaze Behavior with Diffusion Models for Unified Scanpath Prediction** [[paper](https://arxiv.org/abs/2507.23021)] [[project](https://aimagelab.github.io/ScanDiff)]
- [2025] **Developing a Dyslexia Indicator Using Eye Tracking** [[paper](https://arxiv.org/abs/2506.11004)]
- [2025] **Shifts in Doctors' Eye Movements Between Real and AI-Generated Medical Images** [[paper](https://arxiv.org/abs/2504.15007)]

##### 2024

- [2024] **EyeTrAES: Fine-grained, Low-Latency Eye Tracking via Adaptive Event Slicing** [[paper](https://arxiv.org/abs/2409.18813)]
- [2024] **Look Hear: Gaze Prediction for Speech-directed Human Attention** [[paper](https://arxiv.org/abs/2407.19605)]
- [2024] **OAT: Object-Level Attention Transformer for Gaze Scanpath Prediction** *ECCV 2024* [[paper](https://arxiv.org/abs/2407.13335)]
- [2024] **MambaPupil: Bidirectional Selective Recurrent model for Event-based Eye tracking** [[paper](https://arxiv.org/abs/2404.12083)]

##### 2009

- [2009] **ScanMatch: Comparing Scanpaths Using MultiMatch** [[paper](https://doi.org/10.1177/0018720809339090)]

[⬆ Back to top](#paper-list)

#### Heatmap Generation

##### 2026

- [2026] **AtomEx: Atomic Explanations of Vision Transformers with Integer Scorecards** [[paper](https://arxiv.org/abs/2611.37752)] [[code](https://github.com/gmum/AtomEx)]
- [2026] **Bridging Human and Model Attention: Explainability Analysis of CNN, Mamba, and ViT Architectures with Gaze-Based Validation** [[paper](https://arxiv.org/abs/2610.12703)]
- [2026] **For Those Who Believe in Faithfulness: Optimizing the Area Under Insertion and Deletion Curves for Ranking Relative Feature Importance** [[paper](https://arxiv.org/abs/2610.09844)] [[code](https://github.com/baerminator/Ra_Nem)]
- [2026] **Generative Text Modelling and Language-Guided Visual Attention for Deciphering Palimpsests** [[paper](https://arxiv.org/abs/2610.24060)]
- [2026] **PLSP (Pre-hoc Liminal Space Profiling): OOD Prediction over Detection -- An Anticipatory Approach for Machine Learning Model Reliability** [[paper](https://arxiv.org/abs/2609.12225)]
- [2026] **Fine-grained CLIP fine-tuning with self-annotated region alignment** [[paper](https://arxiv.org/abs/2607.13661)]
- [2026] **TextGaze: Prompting Gaze Target Estimation with Textual Scene Cues** [[paper](https://arxiv.org/abs/2607.10130)]
- [2026] **Comparing Human Gaze and Vision-Language Model Attention in Safety-Relevant Environments** [[paper](https://arxiv.org/abs/2606.15202)]
- [2026] **Radiomic Feature Selection Using Gradient Loss of Deep Neural Network for Lung Cancer Stage Detection** [[paper](https://arxiv.org/abs/2606.04453)]
- [2026] **Are Data Augmentation and Segmentation Always Necessary? Insights from COVID-19 X-Rays and a Methodology Thereof** [[paper](https://arxiv.org/abs/2604.26437)]
- [2026] **H-SPAM: Hierarchical Superpixel Anything Model** [[paper](https://arxiv.org/abs/2604.11218)] [[code](https://github.com/waldo-j/hspam)]
- [2026] **Time-driven Survival Analysis from FDG-PET/CT in Non-Small Cell Lung Cancer** [[paper](https://arxiv.org/abs/2604.06885)]
- [2026] **Where are they looking in the operating room?** [[paper](https://arxiv.org/abs/2604.20574)]
- [2026] **Gaze-Regularized Vision-Language-Action Models for Robotic Manipulation** [[paper](https://arxiv.org/abs/2603.23202)]
- [2026] **Learning Consistent Temporal Grounding between Related Tasks in Sports Coaching** [[paper](https://arxiv.org/abs/2603.18453)]
- [2026] **VISER: Visually-Informed System for Enhanced Robustness in Open-Set Iris Presentation Attack Detection** [[paper](https://arxiv.org/abs/2603.17859)]

##### 2025

- [2025] **Analyzing the Mechanism of Attention Collapse in VGGT from a Dynamics Perspective** [[paper](https://arxiv.org/abs/2512.21691)]
- [2025] **VEGAS: Mitigating Hallucinations in Large Vision-Language Models via Vision-Encoder Attention Guided Adaptive Steering** [[paper](https://arxiv.org/abs/2512.12089)]
- [2025] **Fast 3D Surrogate Modeling for Data Center Thermal Management** [[paper](https://arxiv.org/abs/2511.11722)]
- [2025] **SMGeo: Cross-View Object Geo-Localization with Grid-Level Mixture-of-Experts** [[paper](https://arxiv.org/abs/2511.14093)]
- [2025] **GaTector+: A Unified Head-free Framework for Gaze Object and Gaze Following Prediction** [[paper](https://arxiv.org/abs/2510.25301)]
- [2025] **Interpretable Modeling of Driver Attention Shifts with a Vision-Language Model** [[paper](https://arxiv.org/abs/2508.05852)]
- [2025] **The Cow of Rembrandt - Analyzing Artistic Prompt Interpretation in Text-to-Image Models** [[paper](https://arxiv.org/abs/2507.23313)] [[code](https://github.com/umilISLab/artistic-prompt-interpretation)]
- [2025] **Vision Transformer attention alignment with human visual perception in aesthetic object evaluation** [[paper](https://arxiv.org/abs/2507.17616)]
- [2025] **Deep Learning in Mild Cognitive Impairment Diagnosis using Eye Movements and Image Content in Visual Memory Tasks** [[paper](https://arxiv.org/abs/2506.23016)]
- [2025] **GLIMPSE: Holistic Cross-Modal Explainability for Large Vision-Language Models** [[paper](https://arxiv.org/abs/2506.18985)]
- [2025] **DanceTogether! Identity-Preserving Multi-Person Interactive Video Generation** [[paper](https://arxiv.org/abs/2505.18078)] [[project](https://DanceTog.github.io/)]
- [2025] **CloSE: A Geometric Shape-Agnostic Cloth State Representation** *ICRA 2026* [[paper](https://arxiv.org/abs/2504.05033)]
- [2025] **Entropy Heat-Mapping: Localizing GPT-Based OCR Errors with Sliding-Window Shannon Analysis** [[paper](https://arxiv.org/abs/2505.00746)]
- [2025] **Gaze-Assisted Human-Centric Domain Adaptation for Cardiac Ultrasound Image Segmentation** [[paper](https://arxiv.org/abs/2502.03781)]
- [2025] **Grad-ECLIP: Gradient-based Visual and Textual Explanations for CLIP** [[paper](https://arxiv.org/abs/2502.18816)] [[code](https://github.com/Cyang-Zhao/Grad-Eclip)]
- [2025] **Indoor Heat Estimation from a Single Visible-Light Panorama** [[paper](https://arxiv.org/abs/2502.06973)]

##### 2024

- [2024] **HeatFormer: A Neural Optimizer for Multiview Human Mesh Recovery** *CVPR 2025* [[paper](https://arxiv.org/abs/2412.04456)]
- [2024] **Human vs. AI: A Novel Benchmark and a Comparative Study on the Detection of Generated Images and the Impact of Prompts** *COLING 2025* [[paper](https://arxiv.org/abs/2412.09715)]
- [2024] **AL-GTD: Deep Active Learning for Gaze Target Detection** [[paper](https://arxiv.org/abs/2409.18561)] [[code](https://github.com/francescotonini/al-gtd)]
- [2024] **An Explainable Non-local Network for COVID-19 Diagnosis** [[paper](https://arxiv.org/abs/2408.04300)]
- [2024] **Boosting Gaze Object Prediction via Pixel-level Supervision from Vision Foundation Model** [[paper](https://arxiv.org/abs/2408.01044)]
- [2024] **An explainable vision transformer with transfer learning based efficient drought stress identification** [[paper](https://arxiv.org/abs/2407.21666)]
- [2024] **DACB-Net: Dual Attention Guided Compact Bilinear Convolution Neural Network for Skin Disease Classification** [[paper](https://arxiv.org/abs/2407.03439)]
- [2024] **Weakly-supervised Medical Image Segmentation with Gaze Annotations** [[paper](https://arxiv.org/abs/2407.07406)] [[code](https://github.com/med-air/GazeMedSeg)]
- [2024] **A Novel Defense Against Poisoning Attacks on Federated Learning: LayerCAM Augmented with Autoencoder** [[paper](https://arxiv.org/abs/2406.02605)] [[code](https://github.com/jjzgeeks/LayerCAM-AE)]
- [2024] **Scalable, Trustworthy Generative Model for Virtual Multi-Staining from H&amp;E Whole Slide Images** [[paper](https://arxiv.org/abs/2407.00098)]
- [2024] **Object-Attribute Binding in Text-to-Image Generation: Evaluation and Control** [[paper](https://arxiv.org/abs/2404.13766)]
- [2024] **S4TP: Social-Suitable and Safety-Sensitive Trajectory Planning for Autonomous Vehicles** [[paper](https://arxiv.org/abs/2404.11946)]
- [2024] **Improving Medical Multi-modal Contrastive Learning with Expert Annotations** [[paper](https://arxiv.org/abs/2403.10153)]
- [2024] **Joint enhancement of automatic chest X-ray diagnosis and radiological gaze prediction with multi-stage cooperative learning** [[paper](https://arxiv.org/abs/2403.16970)]
- [2024] **Gyroscope-Assisted Motion Deblurring Network** [[paper](https://arxiv.org/abs/2402.06854)]
- [2024] **Revolutionizing Retail Analytics: Advancing Inventory and Customer Insight with AI** [[paper](https://arxiv.org/abs/2405.00023)]
- [2024] **TransGOP: Transformer-Based Gaze Object Prediction** [[paper](https://arxiv.org/abs/2402.13578)] [[code](https://github.com/chenxi-Guo/TransGOP.git)]
- [2024] **Attention-Guided Erasing: A Novel Augmentation Method for Enhancing Downstream Breast Density Classification** [[paper](https://arxiv.org/abs/2401.03912)]
- [2024] **pLitterStreet: Street Level Plastic Litter Detection and Mapping** [[paper](https://arxiv.org/abs/2401.14719)] [[code](https://github.com/gicait/pLitter)]
- [2024] **SimpleEgo: Predicting Probabilistic Body Pose from Egocentric Cameras** [[paper](https://arxiv.org/abs/2401.14785)]

##### 2023

- [2023] **Scale-Aware Crowd Count Network with Annotation Error Correction** [[paper](https://arxiv.org/abs/2312.16771)]
- [2023] **Sharingan: A Transformer-based Architecture for Gaze Following** [[paper](https://arxiv.org/abs/2310.00816)]
- [2023] **Pixel-Grounded Prototypical Part Networks** [[paper](https://arxiv.org/abs/2309.14531)]

[⬆ Back to top](#paper-list)

### Applications & Use Cases

#### Eye Tracking Devices

##### 2026

- [2026] **Multimodal Maestro in HCI** *Communications in computer and information science* [[paper](https://doi.org/10.1007/978-3-032-43784-6_35)]
- [2026] **Eye-Controlled Virtual Interface for Attendance and Navigation** *Zenodo (CERN European Organization for Nuclear Research)* [[paper](https://doi.org/10.5281/zenodo.21492936)]
- [2026] **A Human-Centered Mixed-Reality Application for Augmentative and Alternative Communication and Environmental Control via Eye-Gaze: Usability Study (Preprint)** *JMIR Rehabilitation and Assistive Technologies* [[paper](https://doi.org/10.2196/106550)]
- [2026] **De-identified aggregate eye-tracking data for visual attention and cognitive workload analysis in a screen-based augmented-reality cabinet customisation interface** *ScienceDB* [[paper](https://doi.org/10.57760/sciencedb.43266)]
- [2026] **Bridging cognition and control through passive eye movement integration in motor imagery brain-computer interfaces** *Frontiers in Human Neuroscience* [[paper](https://doi.org/10.3389/fnhum.2026.1849674)]
- [2026] **Blink2Speak: An Eye Blink and Gaze-Based Human Computer Interface for Paralysed Patients** *INTERANTIONAL JOURNAL OF SCIENTIFIC RESEARCH IN ENGINEERING AND MANAGEMENT* [[paper](https://doi.org/10.55041/ijsrem63877)]
- [2026] **Multimodal Eye Tracking Using Camera Vision and Electrooculography for Assistive Mobility Control** *International Conference on Robotics and Automation in Industry (ICRAI)* [[paper](https://doi.org/10.1109/icrai70912.2026.11551940)]
- [2026] **Design and Development of a Low-Cost Electronic Platform for Electrooculography Signals Acquisition** *Electrotehnica Electronica Automatica* [[paper](https://doi.org/10.46904/eea.26.74.2.1108016)]
- [2026] **Eye Gaze Tracking for Virtual Mouse Control Using Computer Vision** *International Conference on Artificial Intelligence and Machine Learning Applications Theme: Healthcare and Internet of Things (AIMLA)* [[paper](https://doi.org/10.1109/aimla67915.2026.11522321)]
- [2026] **Design of AI Driven Eye Gesture Interface for Hands-Free Computer Control** *International Conference on Future and Advanced Computing Technologies (ICFACT)* [[paper](https://doi.org/10.1109/icfact66887.2026.11518521)]
- [2026] **EyeFlow: A Web-Enabled Eye-Tracking Mouse for Hands-Free Computer Interaction** *International Scientific Journal of Engineering and Management* [[paper](https://doi.org/10.55041/isjem05723)]
- [2026] **An Eye-Gaze Based Human–Machine Interaction Framework for Assistive Wheelchair Navigation** *International Conference on Machine Learning and Human-Computer Interaction (MLHMI)* [[paper](https://doi.org/10.23919/mlhmicps00004.2026.00019)]
- [2026] **Design of autonomous gaze-tracking system for inclusive education** *Eastern-European Journal of Enterprise Technologies* [[paper](https://doi.org/10.15587/1729-4061.2026.351773)]
- [2026] **Real Time Blink Controlled Cursor Interface for Hands Free Computing** *SSRN Electronic Journal* [[paper](https://doi.org/10.2139/ssrn.6504241)]
- [2026] **EEG-Based Brain Controlled Wheel Chair Prototype** *International Journal for Research in Applied Science and Engineering Technology* [[paper](https://doi.org/10.22214/ijraset.2026.77087)]

##### 2025

- [2025] **Electro-Oculography and Proprioceptive Calibration Enable Horizontal and Vertical Gaze Estimation, Even with Eyes Closed** *Sensors* [[paper](https://doi.org/10.3390/s25216754)]
- [2025] **AI Based Eye Communication System for Paralyzed People** *INTERANTIONAL JOURNAL OF SCIENTIFIC RESEARCH IN ENGINEERING AND MANAGEMENT* [[paper](https://doi.org/10.55041/ijsrem53690)]
- [2025] **Smart Gesture-Controlled Virtual Mouse Using (Hand or Eye Recognition)** *International Conference on I-SMAC (IoT in Social, Mobile, Analytics and Cloud) (I-SMAC)* [[paper](https://doi.org/10.1109/i-smac65734.2025.11597693)]
- [2025] **Editorial: NeuroDesign in human-robot interaction: the making of engaging HRI technology your brain can’t resist** *Frontiers in Robotics and AI* [[paper](https://doi.org/10.3389/frobt.2025.1699371)]
- [2025] **Developing a Vision by Combining Eye Detection and Hand Gesture Technologies using Artificial Intelligence Mechanisms** *International Conference on Intelligent Computing and Communication Systems (CICCS)* [[paper](https://doi.org/10.1109/ciccs66437.2025.11280123)]
- [2025] **Eye-Controlled Mouse Cursor and Adaptive Graphical User Interface for Disabled Individuals** *International Conference on Artificial Intelligence, Computer, Data Sciences and Applications (ACDSA)* [[paper](https://doi.org/10.1109/acdsa65407.2025.11166153)]
- [2025] **Tri-manual interaction in hybrid BCI-VR systems: integrating gaze, EEG control for enhanced 3D object manipulation** *Frontiers in Neurorobotics* [[paper](https://doi.org/10.3389/fnbot.2025.1628968)]
- [2025] **SOUTY: A Voice Identity-Preserving Mobile Application for Arabic-Speaking Amyotrophic Lateral Sclerosis Patients Using Eye-Tracking and Speech Synthesis** *Electronics* [[paper](https://doi.org/10.3390/electronics14163235)]
- [2025] **Advancements in Eye-Tracking for Machine Direction Control: Applications, Approaches, and Challenges** *Proceedings of the Human Factors and Ergonomics Society Annual Meeting* [[paper](https://doi.org/10.1177/10711813251358246)]
- [2025] **Eye-Controlled Mouse for Physically Disabled Individual Using OpenCV** *International Scientific Journal of Engineering and Management* [[paper](https://doi.org/10.55041/isjem04671)]
- [2025] **Characterizing eye gaze and mental workload for assistive device control** *Wearable Technologies* [[paper](https://doi.org/10.1017/wtc.2024.27)]
- [2025] **Eye-Gaze Controlled Virtual Keyboard Using Blink Detection for Accessible Hands-Free Communication** *International Conference on Computational, Communication and Information Technology (ICCCIT)* [[paper](https://doi.org/10.1109/icccit62592.2025.10927769)]

##### 2024

- [2024] **Contributions to a Nonverbal Communication System for Human-Machine Interaction** *International Conference and Exposition on Electrical and Power Engineering (EPE)* [[paper](https://doi.org/10.1109/epei63510.2024.10758077)]
- [2024] **Introduction to Gaze-Based Communication** *CRC Press eBooks* [[paper](https://dx.doi.org/10.1201/9781003373940-1)]
- [2024] **Use of Eye-Gaze Technology Feedback by Assistive Technology Professionals** *OSF Preprints (OSF Preprints)* [[paper](https://osf.io/fu24y)]

[⬆ Back to top](#paper-list)

#### Calibration Methods

##### 2026

- [2026] **AI Gaze Control: Intelligent Eye-Tracking for Hands-Free Human-Computer Interaction** *Zenodo (CERN European Organization for Nuclear Research)* [[paper](https://doi.org/10.5281/zenodo.24713275)]
- [2026] **A Computationally Efficient Real-Time Gaze-Based Human–Robot Interface (HRI) for Continuous Industrial Robot Control** *IEEE National Aerospace and Electronics Conference (NAECON)* [[paper](https://doi.org/10.1109/naecon70028.2026.11674946)]
- [2026] **Hybrid Eye-Gaze Controlled Wheelchair Navigation Using CNN–EAR Fusion** *International Conference on Connected Intelligence for Industrial Applications (CI2A)* [[paper](https://doi.org/10.1109/ci2a69097.2026.11576798)]

##### 2025

- [2025] **MIHRaGe: A Mixed-Reality Interface for Human-Robot Interaction via Gaze-Oriented Control** *International Conference on Advanced Robotics (ICAR)* [[paper](https://arxiv.org/abs/2505.03929)]
- [2025] **A Novel Approach to Eye Controlled Cursor Movement, Scrolling and Click Interaction Using CNN Based Gaze Estimation** *International Conference on Computational Innovations and Sustainable Technologies (ICCIST)* [[paper](https://doi.org/10.1109/iccist67338.2025.11438524)]
- [2025] **Towards an Assistive Eye-Controlled Interface** *International Conference on Recent Advances in Mathematics and Informatics (ICRAMI)* [[paper](https://doi.org/10.1109/icrami64946.2025.11472764)]
- [2025] **A Comprehensive Evaluation of User Experience in Eye-Controlled Interaction** *Journal of Knowledge Engineering and Social Development* [[paper](https://jkesd.com/index.php/JKESD/article/view/29)]
- [2025] **An Intelligent Eye Gaze Virtual Keyboard with Real Time Blink Interaction** *Zenodo (CERN European Organization for Nuclear Research)* [[paper](https://doi.org/10.5281/zenodo.17618921)]
- [2025] **EYECON: A MULTIMODAL HUMAN-COMPUTER INTERFACE INTEGRATING GAZE TRACKING AND VOICE COMMANDS** *Engineering Archive (engrXiv)* [[paper](https://doi.org/10.31224/5733)]
- [2025] **Gesture-Based Virtual Control Interface: Enhancing Interaction with Eye Tracking and Voice Commands** *International Conference on Research and Development in Information, Communication, and Computing Technologies* [[paper](https://doi.org/10.5220/0013916100004919)]

##### 2024

- [2024] **EYE CONTROLLED VIRTUAL MOUSE** *International Journal of Engineering Technology and Management Sciences* [[paper](https://doi.org/10.46647/ijetms.2024.v08i03.030)]

[⬆ Back to top](#paper-list)

#### Infrared-Based Tracking

##### 2026

- [2026] **Enhancing Social Agency and Inclusion for Severe Speech and Motor Impaired Individuals through Gamified, Eye-Gaze Controlled Socially Assistive Robotics** *International Journal of Social Robotics* [[paper](https://doi.org/10.1007/s12369-026-01426-7)]
- [2026] **Perceptual and Motor Constraints on Sequential Input in Gaze and Mouse Typing** *PsyArXiv (OSF Preprints)* [[paper](https://doi.org/10.31234/osf.io/xgyqz_v1)]
- [2026] **From Single-Modal to Hybrid Control: A Bibliometric Mapping of HMI Technologies for Smart Wheelchairs** *Communications in computer and information science* [[paper](https://doi.org/10.1007/978-3-032-34189-1_39)]
- [2026] **Palestra "Medindo e aprimorando o desempenho humano por meio de tecnologias adaptativas" — Ludymila Ribeiro Borges (Lecture "Measuring and improving human performance through adaptive technologies" — Ludymila Ribeiro Borges)** *Zenodo (CERN European Organization for Nuclear Research)* [[paper](https://doi.org/10.5281/zenodo.21653065)]
- [2026] **EOG-Based Smart Communication System** *International Journal for Research in Applied Science and Engineering Technology* [[paper](https://doi.org/10.22214/ijraset.2026.83958)]
- [2026] **A Comprehensive User Study on Multi-Modal Human-Computer Interaction Using Eye and Voice Commands** *International Conference on Visual Analytics and Data Visualization (ICVADV)* [[paper](https://doi.org/10.1109/icvadv67766.2026.11469841)]

##### 2025

- [2025] **THE USE OF CROSS-CORRELATION AS AN INTERACTION TOOL FOR COMPUTER SYSTEMS BY INDIVIDUALS WITH MUSCULOSKELETAL DISORDERS** *Інфокомунікаційні та комп’ютерні технології* [[paper](https://doi.org/10.36994/2788-5518-2025-02-10-12)]
- [2025] **Gaze Connect Communication System for Locked-In Syndrome Patients** *INTERANTIONAL JOURNAL OF SCIENTIFIC RESEARCH IN ENGINEERING AND MANAGEMENT* [[paper](https://doi.org/10.55041/ijsrem54771)]
- [2025] **Attention, Action, and Memory: How Multi-modal Interfaces and Cognitive Load Alter Information Retention** *arXiv* [[paper](https://arxiv.org/abs/2509.05898)]
- [2025] **Control Methodology Impact on User Cognitive Workload in Gaze-Controlled Robotic Manipulation Tasks** *IEEE RO-MAN* [[paper](https://doi.org/10.1109/ro-man63969.2025.11217876)]
- [2025] **Evaluating Ergonomics and Usability: User Interface Design for Wheelchair Mounted Assistive Robots for Activities of Daily Living** *Archives of Physical Medicine and Rehabilitation* [[paper](https://doi.org/10.1016/j.apmr.2025.01.090)]
- [2025] **Evaluation of Different Control Systems of Wheelchair-Mounted Assistive Robotic Arm in Performing Activities of Daily Living** *World Congress on Medical Physics and Biomedical Engineering, September 7 - 12, 2009, Munich, Germany* [[paper](https://doi.org/10.1007/978-3-031-86323-3_25)]
- [2025] **A Review on Different HMI Technologies for Digital Systems** *International Journal for Research in Applied Science and Engineering Technology* [[paper](https://doi.org/10.22214/ijraset.2025.66855)]
- [2025] **SMART VR for Commercial motor vehicles Safety: A Scalable Virtual Reality Framework with AI-Driven Hazard Simulation and Physiological Monitoring** *AHFE international* [[paper](https://doi.org/10.54941/ahfe1006905)]

##### 2024

- [2024] **Eye-Gaze-Enabled Assistive Robotic Stamp Printing System for Individuals with Severe Speech and Motor Impairment** *ACM International Conference on Intelligent User Interfaces (IUI)* [[paper](https://doi.org/10.1145/3640544.3645236)]

[⬆ Back to top](#paper-list)

#### Gaze Estimation

##### 2026

- [2026] **Depth-aware Webcam Gaze Estimation for Potential Stroke Rehabilitation Interfaces** *Archives of Physical Medicine and Rehabilitation* [[paper](https://doi.org/10.1016/j.apmr.2026.02.294)]

[⬆ Back to top](#paper-list)

#### Assistive Technology

##### 2026

- [2026] **AI Coding Agents and Web Accessibility: Keyboard and Screen-Reader Access to Public-Benefit Forms** [[paper](https://arxiv.org/abs/2612.02028)]
- [2026] **From White Canes to Edge AI: A Survey of Assistive Navigation Technologies for Blind and Low-Vision Individuals** [[paper](https://arxiv.org/abs/2611.00671)]
- [2026] **Workplace Ambiguity and Technology Support for Autistic and IDD Workers** [[paper](https://arxiv.org/abs/2610.21236)]
- [2026] **Characterizing Visual Accessibility Issues in AI Developer Tools: An Empirical Study** [[paper](https://arxiv.org/abs/2608.05116)]
- [2026] **The Missing Link of XR: Empathy-Driven Reality for XR and Beyond** [[paper](https://arxiv.org/abs/2608.08034)]
- [2026] **Bespoke Visual Assistance: What and How do Blind and Low-Vision People Create with Agentic Programming?** [[paper](https://arxiv.org/abs/2607.21760)]
- [2026] **Inconsistent by Design: A Systematic Review of Experimental Design Practices Across Impaired Driving Domains** [[paper](https://arxiv.org/abs/2609.13175)]
- [2026] **Skeleton: Visual Authoring of Non-visual Data Experiences** [[paper](https://arxiv.org/abs/2607.14579)]
- [2026] **Validation of a Real-Time Manual Wheelchair Simulator through Biomechanical and Perceptual Measures: A Comparison with Overground Propulsion** [[paper](https://arxiv.org/abs/2607.22851)]
- [2026] **"Zooming In" on Agentic Web Browsers as Assistive Technologies: A Case Study with a Low-Vision Technology Expert** [[paper](https://arxiv.org/abs/2606.24870)]
- [2026] **An IMU Dataset for Human Activity Recognition to Support Independent Living in Smart Homes (IMU-HAR-IL)** [[paper](https://arxiv.org/abs/2608.07502)]
- [2026] **Explainability of Recurrent Neural Networks for Enhancing P300-based Brain-Computer Interfaces** [[paper](https://arxiv.org/abs/2605.10121)]
- [2026] **Toward Accessible Mobile Money: A Voice-Driven, Biometrically Secured USSD Automation Framework for Visually Impaired Users** [[paper](https://arxiv.org/abs/2605.31375)]
- [2026] **Navigating Independence: A Survey of Visually Impaired People's Experiences and Needs** [[paper](https://arxiv.org/abs/2606.00025)]
- [2026] **Reshaping Inclusive Interpersonal Dynamics through Smart Glasses in Mixed-Vision Social Activities** [[paper](https://arxiv.org/abs/2604.07232)]
- [2026] **StateScribe: Towards Accessible Change Awareness Across Real-World Revisits** [[paper](https://arxiv.org/abs/2604.23749)]
- [2026] **Demonstration of Adapt4Me: An Uncertainty-Aware Authoring Environment for Personalizing Automatic Speech Recognition to Non-normative Speech** [[paper](https://arxiv.org/abs/2603.20112)]
- [2026] **Explainable AI for Blind and Low-Vision Users: Navigating Trust, Modality, and Interpretability in the Agentic Era** [[paper](https://arxiv.org/abs/2604.00187)]
- [2026] **From Autonomy to Sovereignty - A New Telos for Socially Assistive Technology** [[paper](https://arxiv.org/abs/2603.07737)]
- [2026] **The Three Praxes Framework - A Thematic Review and Map of Social Accessibility Research** [[paper](https://arxiv.org/abs/2603.07727)]
- [2026] **User Involvement in Robotic Wheelchair Development: A Decade of Limited Progress** [[paper](https://arxiv.org/abs/2603.26543)]
- [2026] **Navigation beyond Wayfinding: Robots Collaborating with Visually Impaired Users for Environmental Interactions** [[paper](https://arxiv.org/abs/2603.14216)]
- [2026] **Audo-Sight: AI-driven Ambient Perception Across Edge-Cloud for Blind and Low Vision Users** [[paper](https://arxiv.org/abs/2603.13668)]
- [2026] **A11y-CUA Dataset: Characterizing the Accessibility Gap in Computer Use Agents** [[paper](https://arxiv.org/abs/2602.09310)]
- [2026] **Finding the Signal in the Noise: An Exploratory Study on Assessing the Effectiveness of AI and Accessibility Forums for Blind Users' Support Needs** [[paper](https://arxiv.org/abs/2602.18623)]
- [2026] **Not Seeing the Whole Picture: Challenges and Opportunities in Using AI for Co-Making Physical DIY-AT for People with Visual Impairments** [[paper](https://arxiv.org/abs/2602.13874)]
- [2026] **Understanding Nature Engagement Experiences of Blind People** [[paper](https://arxiv.org/abs/2602.17093)]
- [2026] **A Personalized and Adaptable User Interface for a Speech and Cursor Brain-Computer Interface** [[paper](https://arxiv.org/abs/2601.19269)]
- [2026] **A Real-Time Error Prevention System for Gaze-Based Interaction in Virtual Reality Based on Anomaly Detection** [[paper](https://arxiv.org/abs/2601.15146)]
- [2026] **Biometric-enabled Personalized Augmentative and Alternative Communications** [[paper](https://arxiv.org/abs/2603.05512)]
- [2026] **Preliminary Results of a Scoping Review on Assistive Technologies for Adults with ADHD** [[paper](https://arxiv.org/abs/2601.21791)]
- [2026] **Tell Me What I Missed: Interacting with GPT during Recalling of One-Time Witnessed Events** [[paper](https://arxiv.org/abs/2601.21460)]

##### 2025

- [2025] **Design and Implementation of a Multi-Purpose Low-Cost Hall-Effect Sensor Glove for Sign Language Recognition** [[paper](https://arxiv.org/abs/2601.11539)]
- [2025] **Case Study of GAI for Generating Novel Images for Real-World Embroidery** [[paper](https://arxiv.org/abs/2510.16223)]
- [2025] **How Far I'll Go: Imagining Futures of Conversational AI with People with Visual Impairments Through Design Fiction** [[paper](https://arxiv.org/abs/2510.12268)]
- [2025] **Multi-Stakeholder Alignment in LLM-Powered Collaborative AI Systems: A Multi-Agent Framework for Intelligent Tutoring** [[paper](https://arxiv.org/abs/2510.23245)]
- [2025] **VoiceMorph: How AI Voice Morphing Reveals the Boundaries of Auditory Self-Recognition** [[paper](https://arxiv.org/abs/2510.16192)]
- [2025] **An AI-Based Shopping Assistant System to Support the Visually Impaired** [[paper](https://arxiv.org/abs/2509.01246)]
- [2025] **Beamforming-LLM: What, Where and When Did I Miss?** [[paper](https://arxiv.org/abs/2509.06221)]
- [2025] **Context-Adaptive Hearing Aid Fitting Advisor through Multi-turn Multimodal LLM Conversation** [[paper](https://arxiv.org/abs/2509.06382)]
- [2025] **Does Embodiment Matter to Biomechanics and Function? A Comparative Analysis of Head-Mounted and Hand-Held Assistive Devices for Individuals with Blindness and Low Vision** [[paper](https://arxiv.org/abs/2509.18391)]
- [2025] **NaviSense: A Multimodal Assistive Mobile application for Object Retrieval by Persons with Visual Impairment** [[paper](https://arxiv.org/abs/2509.18672)]
- [2025] **Neurocognitive Modeling for Text Generation: Deep Learning Architecture for EEG Data** [[paper](https://arxiv.org/abs/2509.07202)]
- [2025] **OpenGuide: Assistive Object Retrieval in Indoor Spaces for Individuals with Visual Impairments** [[paper](https://arxiv.org/abs/2509.02425)]
- [2025] **Sensing the Shape of Data: Non-Visual Exploration of Statistical Concepts in Histograms with Blind and Low-Vision Learners** [[paper](https://arxiv.org/abs/2509.14452)]
- [2025] **Smart Device Development for Gait Monitoring: Multimodal Feedback in an Interactive Foot Orthosis, Walking Aid, and Mobile Application** [[paper](https://arxiv.org/abs/2509.09359)]
- [2025] **An Optical Measurement System for Open-Source Tracking of Jaw Motions** [[paper](https://arxiv.org/abs/2510.01191)]
- [2025] **Playing telephone with generative models: "verification disability," "compelled reliance," and accessibility in data visualization** [[paper](https://arxiv.org/abs/2508.12192)]
- [2025] **The Escalator Problem: Identifying Implicit Motion Blindness in AI for Accessibility** [[paper](https://arxiv.org/abs/2508.07989)]
- [2025] **Understanding Pedestrian Gesture Misrecognition: Insights from Vision-Language Model Reasoning** [[paper](https://arxiv.org/abs/2508.06801)]
- [2025] **Helping or Homogenizing? GenAI as a Design Partner to Pre-Service SLPs for Just-in-Time Programming of AAC** [[paper](https://arxiv.org/abs/2507.21811)]
- [2025] **LowKeyEMG: Electromyographic typing with a reduced keyset** [[paper](https://arxiv.org/abs/2507.19736)]
- [2025] **More than One Step at a Time: Designing Procedural Feedback for Non-visual Makeup Routines** [[paper](https://arxiv.org/abs/2507.03942)]
- [2025] **Uncanny or Not? Perceptions of AI-Generated Faces in Autism** [[paper](https://arxiv.org/abs/2507.08230)]
- [2025] **Accessible Data Access and Analysis by People who are Blind or Have Low Vision** [[paper](https://arxiv.org/abs/2506.23443)]
- [2025] **Adapting Online Customer Reviews for Blind Users: A Case Study of Restaurant Reviews** [[paper](https://arxiv.org/abs/2506.04865)]
- [2025] **Exploring Image Transforms derived from Eye Gaze Variables for Progressive Autism Diagnosis** [[paper](https://arxiv.org/abs/2506.09065)]
- [2025] **Insights from Designing Context-Aware Meal Preparation Assistance for Older Adults with Mild Cognitive Impairment (MCI) and Their Care Partners** [[paper](https://arxiv.org/abs/2506.05663)]
- [2025] **Smart Glasses for CVI: Co-Designing Extended Reality Solutions to Support Environmental Perception by People with Cerebral Visual Impairment** [[paper](https://arxiv.org/abs/2506.19210)]
- [2025] **Bridging the Gap: Enhancing Digital Accessibility for Medicaid Populations in Telehealth Adoption** [[paper](https://arxiv.org/abs/2505.24035)]
- [2025] **Broadening Our View: Assistive Technology for Cerebral Visual Impairment** [[paper](https://arxiv.org/abs/2505.21875)]
- [2025] **Insights from Railway Professionals: Rethinking Railway assumptions regarding safety and autonomy** [[paper](https://arxiv.org/abs/2507.17756)]
- [2025] **Learning Multimodal AI Algorithms for Amplifying Limited User Input into High-dimensional Control Space** [[paper](https://arxiv.org/abs/2505.11366)]
- [2025] **Literature review on assistive technologies for people with Parkinson's disease** [[paper](https://arxiv.org/abs/2505.18862)]
- [2025] **Vision-Based Assistive Technologies for People with Cerebral Visual Impairment: A Review and Focus Study** [[paper](https://arxiv.org/abs/2505.22983)]
- [2025] **AI for Accessible Education: Personalized Audio-Based Learning for Blind Students** [[paper](https://arxiv.org/abs/2504.17117)]
- [2025] **Let AI Read First: Enhancing Reading Abilities for Individuals with Dyslexia through Artificial Intelligence** [[paper](https://arxiv.org/abs/2504.00941)]
- [2025] **Medical large language models are easily distracted** [[paper](https://arxiv.org/abs/2504.01201)]
- [2025] **NeuGaze: Reshaping the future BCI** [[paper](https://arxiv.org/abs/2504.15101)] [[code](https://github.com/NeuSpeech/NeuGaze)]
- [2025] **New care pathways for supporting transitional care from hospitals to home using AI and personalized digital assistance** [[paper](https://arxiv.org/abs/2504.13877)]
- [2025] **User-Centered Insights into Assistive Navigation Technologies for Individuals with Visual Impairment** [[paper](https://arxiv.org/abs/2504.06379)]
- [2025] **Designing a User Interface for Generative Design in Augmented Reality: A Step Towards More Visualization and Feed-Forwarding** [[paper](https://arxiv.org/abs/2503.21191)]
- [2025] **Evaluating Multimodal Language Models as Visual Assistants for Visually Impaired Users** [[paper](https://arxiv.org/abs/2503.22610)]
- [2025] **From Interaction to Collaboration: How Hybrid Intelligence Enhances Chatbot Feedback** [[paper](https://arxiv.org/abs/2504.13848)]
- [2025] **StreetScape: Gamified Tactile Interactions for Collaborative Learning and Play** [[paper](https://arxiv.org/abs/2503.21897)]
- [2025] **VocalEyes: Enhancing Environmental Perception for the Visually Impaired through Vision-Language Models and Distance-Aware Object Detection** [[paper](https://arxiv.org/abs/2503.16488)]
- [2025] **Beyond Visual Perception: Insights from Smartphone Interaction of Visually Impaired Users with Large Multimodal Models** [[paper](https://arxiv.org/abs/2502.16098)]
- [2025] **CodeA11y: Making AI Coding Assistants Useful for Accessible Web Development** [[paper](https://arxiv.org/abs/2502.10884)]
- [2025] **Inclusive Avatar Guidelines for People with Disabilities: Supporting Disability Representation in Social Virtual Reality** [[paper](https://arxiv.org/abs/2502.09811)]
- [2025] **AI-Powered Assistive Technologies for Visual Impairment** [[paper](https://arxiv.org/abs/2503.15494)]
- [2025] **The Dilemma of Building Do-It-Yourself (DIY) Solutions for Workplace Accessibility** [[paper](https://arxiv.org/abs/2501.18148)]
- [2025] **Vision Language Models as Values Detectors** [[paper](https://arxiv.org/abs/2501.03957)]

##### 2024

- [2024] **A systematic review of assistive technologies for children with dyslexia** [[paper](https://arxiv.org/abs/2412.13241)]
- [2024] **ARChef: An iOS-Based Augmented Reality Cooking Assistant Powered by Multimodal Gemini LLM** [[paper](https://arxiv.org/abs/2412.00627)]
- [2024] **How Can Haptic Feedback Assist People with Blind and Low Vision (BLV): A Systematic Literature Review** [[paper](https://arxiv.org/abs/2412.19105)]
- [2024] **Self-Care Practices in the Context of Older Adults Living Independently** [[paper](https://arxiv.org/abs/2411.01815)]
- [2024] **A five-bar mechanism to assist finger flexion-extension movement: system implementation** [[paper](https://arxiv.org/abs/2410.00506)]
- [2024] **Enhancing the Travel Experience for People with Visual Impairments through Multimodal Interaction: NaviGPT, A Real-Time AI-Driven Mobile Navigation System** [[paper](https://arxiv.org/abs/2410.04005)]
- [2024] **Intramuscular microelectrode arrays enable highly-accurate neural decoding of hand movements** [[paper](https://arxiv.org/abs/2410.11016)]
- [2024] **Augmented Reality Assistive Technologies for Disabled Individuals** [[paper](https://arxiv.org/abs/2409.02053)]
- [2024] **CARDinality: Interactive Card-shaped Robots with Locomotion and Haptics using Vibration** [[paper](https://arxiv.org/abs/2409.05203)]
- [2024] **Understanding Challenges and Opportunities in Body Movement Education of People who are Blind or have Low Vision** [[paper](https://arxiv.org/abs/2409.19935)]
- [2024] **Computational Trichromacy Reconstruction: Empowering the Color-Vision Deficient to Recognize Colors Using Augmented Reality** [[paper](https://arxiv.org/abs/2408.01895)]
- [2024] **Exploring the Impact of Word Prediction Assistive Features on Smartphone Keyboards for Blind Users** [[paper](https://arxiv.org/abs/2408.10791)]
- [2024] **Misfitting With AI: How Blind People Verify and Contest AI Errors** [[paper](https://arxiv.org/abs/2408.06546)]
- [2024] **ProgramAlly: Creating Custom Visual Access Programs via Multi-Modal End-User Programming** [[paper](https://arxiv.org/abs/2408.10499)]
- [2024] **Wheeler: A Three-Wheeled Input Device for Usable, Efficient, and Versatile Non-Visual Interaction** [[paper](https://arxiv.org/abs/2408.13166)]
- [2024] **Emerging Practices for Large Multimodal Model (LMM) Assistance for People with Visual Impairments: Implications for Design** [[paper](https://arxiv.org/abs/2407.08882)]
- [2024] **Enabling Uniform Computer Interaction Experience for Blind Users through Large Language Models** [[paper](https://arxiv.org/abs/2407.19537)]
- [2024] **Reporting Risks in AI-based Assistive Technology Research: A Systematic Review** [[paper](https://arxiv.org/abs/2407.12035)]
- [2024] **A Bayesian dynamic stopping method for evoked response brain-computer interfacing** [[paper](https://arxiv.org/abs/2406.11081)]
- [2024] **Digital assistant in a point of sales** [[paper](https://arxiv.org/abs/2406.04851)]
- [2024] **AIris: An AI-powered Wearable Assistive Device for the Visually Impaired** [[paper](https://arxiv.org/abs/2405.07606)]
- [2024] **"It Is Easy Using My Apps:" Understanding Technology Use and Needs of Adults with Down Syndrome** [[paper](https://arxiv.org/abs/2403.16311)]
- [2024] **Help Supporters: Exploring the Design Space of Assistive Technologies to Support Face-to-Face Help Between Blind and Sighted Strangers** [[paper](https://arxiv.org/abs/2403.08221)]
- [2024] **A Contextual Inquiry of People with Vision Impairments in Cooking** [[paper](https://arxiv.org/abs/2402.15108)]
- [2024] **Refreshable Tactile Displays for Accessible Data Visualisation** [[paper](https://arxiv.org/abs/2401.15836)]

##### 2023

- [2023] **A first step towards an ecosystem meta-model for humancentered design in case of disabled users** [[paper](https://arxiv.org/abs/2311.13894)]
- [2023] **Enhanced Generative Adversarial Networks for Unseen Word Generation from EEG Signals** [[paper](https://arxiv.org/abs/2311.17923)]
- [2023] **Use of Augmented Reality in Human Wayfinding: A Systematic Review** [[paper](https://arxiv.org/abs/2311.11923)]
- [2023] **Characterizing Barriers and Technology Needs in the Kitchen for Blind and Low Vision People** [[paper](https://arxiv.org/abs/2310.05396)]
- [2023] **My Machine and I: ChatGPT and the Future of Human-Machine Collaboration in Africa** [[paper](https://arxiv.org/abs/2310.13704)]

##### 2015

- [2015] **Gaze-Based Control for Wheelchair Navigation** [[paper](https://doi.org/10.1109/TNSRE.2015.2456000)]

[⬆ Back to top](#paper-list)

#### Medical & Diagnostic

##### 2026

- [2026] **Humans in Space: Benchmarking Dynamic Human-Grounded Spatial Reasoning** [[paper](https://arxiv.org/abs/2612.00948)]
- [2026] **SCoPE: Leveraging Search and Confirmatory Patterns in Eye-Gaze Improves Gaze-Guided Medical Image Analysis** [[paper](https://arxiv.org/abs/2612.00189)] [[project](https://michaelgloeckler.github.io/scope/)]
- [2026] **GazeRIB: Systematic Evaluation of Multi-Reader Gaze-Guided Chest X-ray Learning** [[paper](https://arxiv.org/abs/2610.42152)]
- [2026] **PathCowork: Learning from real-world pathology practice to build AI copilots** [[paper](https://arxiv.org/abs/2610.39441)]
- [2026] **XGLASS: X-Ray, Gaze and Language Assisted Slice Sequencing for CT Volumes** [[paper](https://arxiv.org/abs/2610.26255)] [[code](https://github.com/michaelgloeckler/XGLASS)]
- [2026] **RadAI: Gaze-Intention Fusion Pipeline for Attention-Guided Educational Videos in Chest X-Ray Interpretation** [[paper](https://arxiv.org/abs/2611.09955)]
- [2026] **ActionLens: Diagnosing Spatial-Temporal Binding Failures in Vision-Language Models** [[paper](https://arxiv.org/abs/2609.34547)]
- [2026] **Dense Coverage, Sparse Refinement: Byte-Constrained Cooperative Perception** [[paper](https://arxiv.org/abs/2609.29456)]
- [2026] **Detecting Glaucoma Across Multi-ethnic Myopic and Non-Myopic Populations Using an Uncertainty-Aware Vision Transformer: A Multicentre Model Development and Validation Study** [[paper](https://arxiv.org/abs/2609.29433)]
- [2026] **Do Depressive Facial Patterns Transfer Across Cultures and Contexts? Evidence from a German RCT and E-DAIC** [[paper](https://arxiv.org/abs/2609.05543)]
- [2026] **GazeRefine: Expert Gaze as a Test-Time Prompt for Training-Free Medical Image Segmentation** [[paper](https://arxiv.org/abs/2609.01310)] [[code](https://github.com/MohammedOussamaBEN/GazeRefine.git)]
- [2026] **Mobile Imaging Solutions for Medical Diagnosis: Trends and Applications** [[paper](https://arxiv.org/abs/2609.24814)]
- [2026] **Predicting Radiologist Expertise from 3D Gaze Patterns During CT Interpretation** [[paper](https://arxiv.org/abs/2608.23836)] [[code](https://github.com/leiluk1/GazeToSkill)]
- [2026] **Robust retinal identity matching for patient identity verification and retrieval in large ophthalmic databases** [[paper](https://arxiv.org/abs/2608.31094)]
- [2026] **An Automated Multimodal Glaucoma Detection Framework Using ViT and a Stacking-Based Ensemble** [[paper](https://arxiv.org/abs/2607.02692)]
- [2026] **DualDiT: A Conditional Dual-Output Diffusion Transformer for Joint OCT Image and Segmentation Mask Generation** [[paper](https://arxiv.org/abs/2607.29337)]
- [2026] **From Spatial Semantics to Temporal Context: Leveraging Gaze Trajectory for Weakly Supervised Medical Image Segmentation** [[paper](https://arxiv.org/abs/2607.26542)]
- [2026] **Model Confidence-Guided Multi-Image Fusion of Fundus Images for Diabetic Retinopathy Diagnosis** [[paper](https://arxiv.org/abs/2607.03643)]
- [2026] **DECIS: Dual-Evidence Corrective Verification for Interpretable Strabismus Diagnostic Decision-Making** [[paper](https://arxiv.org/abs/2606.09249)]
- [2026] **EyeMVP: OCT-Informed Fundus Representation Learning via Paired CFP--OCT Pretraining** [[paper](https://arxiv.org/abs/2606.15129)]
- [2026] **A World Model of Radiologist Reading for Medical Image Representation Learning** [[paper](https://arxiv.org/abs/2605.23992)]
- [2026] **Anatomy-Slot: Unsupervised Anatomical Factorization for Homologous Bilateral Reasoning in Retinal Diagnosis** [[paper](https://arxiv.org/abs/2605.12929)]
- [2026] **Visual Search Patterns in 3D Pancreatic Imaging: An Eye Tracking Study** [[paper](https://arxiv.org/abs/2605.16408)]
- [2026] **When Eyes Betray AI: Social Gaze Consistency as a Semantic Cue for AI-Generated Image Detection** [[paper](https://arxiv.org/abs/2605.27348)]
- [2026] **Diagnostic-Guided Longitudinal Modeling for Forecasting Retinal Atrophy Progression** [[paper](https://arxiv.org/abs/2604.16955)]
- [2026] **GAZE: Grounded Agentic Zero-shot Evaluation with Viewer-Level Tools and Literature Retrieval on Rare Brain MRI** [[paper](https://arxiv.org/abs/2605.00876)]
- [2026] **GazeVaLM: A Multi-Observer Eye-Tracking Benchmark for Evaluating Clinical Realism in AI-Generated X-Rays** [[paper](https://arxiv.org/abs/2604.11653)] [[project](https://huggingface.co/datasets/davidcwong/GazeVaLM)]
- [2026] **Leveraging Vision-Language Models to Detect Attention in Educational Videos** [[paper](https://arxiv.org/abs/2605.20211)]
- [2026] **SMFD-UNet: Semantic Face Mask Is The Only Thing You Need To Deblur Faces** [[paper](https://arxiv.org/abs/2604.07477)]
- [2026] **FixationFormer: Direct Utilization of Expert Gaze Trajectories for Chest X-Ray Classification** [[paper](https://arxiv.org/abs/2603.22939)]
- [2026] **Guided Lensless Polarization Imaging** [[paper](https://arxiv.org/abs/2603.27357)]
- [2026] **Seeing Like Radiologists: Context- and Gaze-Guided Vision-Language Pretraining for Chest X-rays** [[paper](https://arxiv.org/abs/2603.26049)] [[code](https://github.com/mk-runner/CoGaze)]
- [2026] **VOLMO: Versatile and Open Large Models for Ophthalmology** [[paper](https://arxiv.org/abs/2603.23953)]
- [2026] **A texture-based framework for foundational ultrasound models** [[paper](https://arxiv.org/abs/2602.01444)] [[code](https://github.com/talg2324/tusa)]
- [2026] **Following the Diagnostic Trace: Visual Cognition-guided Cooperative Network for Chest X-Ray Diagnosis** [[paper](https://arxiv.org/abs/2602.21657)] [[code](https://github.com/IPMI-NWU/VCC-Net)]
- [2026] **GazeXPErT: An Expert Eye-tracking Dataset for Interpretable and Explainable AI in Oncologic FDG-PET/CT Scans** [[paper](https://arxiv.org/abs/2603.00162)]
- [2026] **Physics-based generation of multilayer corneal OCT data via Gaussian modeling and MCML for AI-driven diagnostic and surgical guidance applications** [[paper](https://arxiv.org/abs/2602.02755)]
- [2026] **SKINOPATHY AI: Smartphone-Based Ophthalmic Screening and Longitudinal Tracking Using Lightweight Computer Vision** [[paper](https://arxiv.org/abs/2603.00161)]
- [2026] **Benchmarking Egocentric Clinical Intent Understanding Capability for Medical Multimodal Large Language Models** [[paper](https://arxiv.org/abs/2601.06750)]
- [2026] **Changes in Visual Attention Patterns for Detection Tasks due to Dependencies on Signal and Background Spatial Frequencies** [[paper](https://arxiv.org/abs/2601.09008)]
- [2026] **Domain-Expert-Guided Hybrid Mixture-of-Experts for Medical AI: Integrating Data-Driven Learning with Clinical Priors** [[paper](https://arxiv.org/abs/2601.17977)]
- [2026] **Temporal-Enhanced Interpretable Multi-Modal Prognosis and Risk Stratification Framework for Diabetic Retinopathy (TIMM-ProRS)** [[paper](https://arxiv.org/abs/2601.08240)]

##### 2025

- [2025] **Virtual-Eyes: Quantitative Validation of a Lung CT Quality-Control Pipeline for Foundation-Model Cancer Risk Prediction** [[paper](https://arxiv.org/abs/2512.24294)]
- [2025] **KD-OCT: Efficient Knowledge Distillation for Clinical-Grade Retinal OCT Classification** [[paper](https://arxiv.org/abs/2512.09069)] [[code](https://github.com/erfan-nourbakhsh/KD-OCT)]
- [2025] **Deep Learning-Based Computer Vision Models for Early Cancer Detection Using Multimodal Medical Imaging and Radiogenomic Integration Frameworks** [[paper](https://arxiv.org/abs/2512.00714)]
- [2025] **MedEyes: Learning Dynamic Visual Focus for Medical Progressive Diagnosis** [[paper](https://arxiv.org/abs/2511.22018)] [[code](https://github.com/zhcz328/MedEyes)]
- [2025] **MF-GCN: A Multi-Frequency Graph Convolutional Network for Tri-Modal Depression Detection Using Eye-Tracking, Facial, and Acoustic Features** [[paper](https://arxiv.org/abs/2511.15675)]
- [2025] **Cross-Enhanced Multimodal Fusion of Eye-Tracking and Facial Features for Alzheimer's Disease Diagnosis** [[paper](https://arxiv.org/abs/2510.24777)]
- [2025] **Effect of Reporting Mode and Clinical Experience on Radiologists' Gaze and Image Analysis Behavior in Chest Radiography** [[paper](https://arxiv.org/abs/2510.16070)]
- [2025] **Eye-Tracking, Mouse Tracking, Stimulus Tracking,and Decision-Making Datasets in Digital Pathology** [[paper](https://arxiv.org/abs/2510.24653)]
- [2025] **PoseGaze-AHP: A Knowledge-Based 3D Dataset for AI-Driven Ocular and Postural Diagnosis** [[paper](https://arxiv.org/abs/2510.03873)]
- [2025] **ROFI: A Deep Learning-Based Ophthalmic Sign-Preserving and Reversible Patient Face Anonymizer** [[paper](https://arxiv.org/abs/2510.11073)]
- [2025] **TFM Dataset: A Novel Multi-task Dataset and Integrated Pipeline for Automated Tear Film Break-Up Segmentation** [[paper](https://arxiv.org/abs/2510.05615)] [[code](https://github.com/glory-wan/TF-Net)]
- [2025] **EYE-DEX: Eye Disease Detection and EXplanation System** [[paper](https://arxiv.org/abs/2509.24136)]
- [2025] **Improving Autism Detection with Multimodal Behavioral Analysis** [[paper](https://arxiv.org/abs/2509.21352)]
- [2025] **Eyes on the Image: Gaze Supervised Multimodal Learning for Chest X-ray Diagnosis and Report Generation** [[paper](https://arxiv.org/abs/2508.13068)]
- [2025] **Safeguarding Generative AI Applications in Preclinical Imaging through Hybrid Anomaly Detection** [[paper](https://arxiv.org/abs/2508.07923)]
- [2025] **CT-ScanGaze: A Dataset and Baselines for 3D Volumetric Scanpath Modeling** [[paper](https://arxiv.org/abs/2507.12591)]
- [2025] **Interpreting Radiologist's Intention from Eye Movements in Chest X-ray Diagnosis** [[paper](https://arxiv.org/abs/2507.12461)]
- [2025] **RadEyeVideo: Enhancing general-domain Large Vision Language Model for chest X-ray analysis with video representations of eye gaze** [[paper](https://arxiv.org/abs/2507.09097)]
- [2025] **SwinECAT: A Transformer-based fundus disease classification model with Shifted Window Attention and Efficient Channel Attention** [[paper](https://arxiv.org/abs/2507.21922)]
- [2025] **A System for Accurate Tracking and Video Recordings of Rodent Eye Movements using Convolutional Neural Networks for Biomedical Image Segmentation** [[paper](https://arxiv.org/abs/2506.08183)]
- [2025] **Hybrid Vision Transformer-Mamba Framework for Autism Diagnosis via Eye-Tracking Analysis** [[paper](https://arxiv.org/abs/2506.06886)]
- [2025] **MAARTA:Multi-Agentic Adaptive Radiology Teaching Assistant** [[paper](https://arxiv.org/abs/2506.17320)]
- [2025] **Tree-based Semantic Losses: Application to Sparsely-supervised Large Multi-class Hyperspectral Segmentation** [[paper](https://arxiv.org/abs/2506.21150)]
- [2025] **An integrated language-vision foundation model for conversational diagnostics and triaging in primary eye care** [[paper](https://arxiv.org/abs/2505.08414)]
- [2025] **AutoMiSeg: Automatic Medical Image Segmentation via Test-Time Adaptation of Foundation Models** [[paper](https://arxiv.org/abs/2505.17931)]
- [2025] **Decentralized LoRA augmented transformer with multi-scale feature learning for secured eye diagnosis** [[paper](https://arxiv.org/abs/2505.06982)]
- [2025] **Do you see what I see? An Ambiguous Optical Illusion Dataset exposing limitations of Explainable AI** [[paper](https://arxiv.org/abs/2505.21589)] [[code](https://github.com/KDD-OpenSource/Ambivision.git)]
- [2025] **Enjoying Information Dividend: Gaze Track-based Medical Weakly Supervised Segmentation** [[paper](https://arxiv.org/abs/2505.22230)]
- [2025] **Look &amp; Mark: Leveraging Radiologist Eye Fixations and Bounding boxes in Multimodal Large Language Models for Chest X-ray Report Generation** [[paper](https://arxiv.org/abs/2505.22222)]
- [2025] **Zero-Shot Gaze-based Volumetric Medical Image Segmentation** [[paper](https://arxiv.org/abs/2505.15256)]
- [2025] **DMS-Net:Dual-Modal Multi-Scale Siamese Network for Binocular Fundus Image Classification** [[paper](https://arxiv.org/abs/2504.18046)]
- [2025] **From Gaze to Insight: Bridging Human Visual Attention and Vision Language Model Explanation for Weakly-Supervised Medical Image Segmentation** [[paper](https://arxiv.org/abs/2504.11368)] [[code](https://github.com/jingkunchen/FGI)]
- [2025] **MediAug: Exploring Visual Augmentation in Medical Imaging** [[paper](https://arxiv.org/abs/2504.18983)] [[code](https://github.com/AIGeeksGroup/MediAug)]
- [2025] **Eyes Tell the Truth: GazeVal Highlights Shortcomings of Generative AI in Medical Imaging** [[paper](https://arxiv.org/abs/2503.20967)]
- [2025] **RetinaRegen: A Hybrid Model for Readability and Detail Restoration in Fundus Images** [[paper](https://arxiv.org/abs/2502.19153)]
- [2025] **Boosting Sclera Segmentation through Semi-supervised Learning with Fewer Labels** [[paper](https://arxiv.org/abs/2501.07750)]
- [2025] **Deep Learning for Ophthalmology: The State-of-the-Art and Future Trends** [[paper](https://arxiv.org/abs/2501.04073)]
- [2025] **Gaze Behavior During a Long-Term, In-Home, Social Robot Intervention for Children with ASD** [[paper](https://arxiv.org/abs/2501.02583)]
- [2025] **ViT-2SPN: Vision Transformer-based Dual-Stream Self-Supervised Pretraining Networks for Retinal OCT Classification** [[paper](https://arxiv.org/abs/2501.17260)]

##### 2024

- [2024] **GazeSearch: Radiology Findings Search Benchmark** [[paper](https://arxiv.org/abs/2411.05780)] [[code](https://github.com/UARK-AICV/GazeSearch)]
- [2024] **Versatile Cataract Fundus Image Restoration Model Utilizing Unpaired Cataract and High-quality Images** [[paper](https://arxiv.org/abs/2411.12278)]
- [2024] **EG-SpikeFormer: Eye-Gaze Guided Transformer on Spiking Neural Networks for Medical Image Analysis** [[paper](https://arxiv.org/abs/2410.09674)]
- [2024] **Gaze-Assisted Medical Image Segmentation** [[paper](https://arxiv.org/abs/2410.17920)]
- [2024] **RadGazeGen: Radiomics and Gaze-guided Medical Image Generation using Diffusion Models** [[paper](https://arxiv.org/abs/2410.00307)]
- [2024] **Visual Question Answering in Ophthalmology: A Progressive and Practical Perspective** [[paper](https://arxiv.org/abs/2410.16662)]
- [2024] **AI Workflow, External Validation, and Development in Eye Disease Diagnosis** [[paper](https://arxiv.org/abs/2409.15087)]
- [2024] **Dermatologist-like explainable AI enhances melanoma diagnosis accuracy: eye-tracking study** [[paper](https://arxiv.org/abs/2409.13476)]
- [2024] **MRI Radiomics for IDH Genotype Prediction in Glioblastoma Diagnosis** [[paper](https://arxiv.org/abs/2409.16329)]
- [2024] **Optical Coherence Tomography Angiography-OCTA dataset for the study of Diabetic Retinopathy** [[paper](https://arxiv.org/abs/2409.04137)]
- [2024] **Ensemble Modeling of Multiple Physical Indicators to Dynamically Phenotype Autism Spectrum Disorder** [[paper](https://arxiv.org/abs/2408.13255)]
- [2024] **A Labeled Ophthalmic Ultrasound Dataset with Medical Report Generation Based on Cross-modal Deep Learning** [[paper](https://arxiv.org/abs/2407.18667)]
- [2024] **Explainable AI: Comparative Analysis of Normal and Dilated ResNet Models for Fundus Disease Classification** [[paper](https://arxiv.org/abs/2407.05440)]
- [2024] **DISentangled Counterfactual Visual interpretER (DISCOVER) generalizes to natural images** [[paper](https://arxiv.org/abs/2406.15918)]
- [2024] **Enhancing Radiological Diagnosis: A Collaborative Approach Integrating AI and Human Expertise for Visual Miss Correction** [[paper](https://arxiv.org/abs/2406.19686)]
- [2024] **Gaze-directed Vision GNN for Mitigating Shortcut Learning in Medical Image** [[paper](https://arxiv.org/abs/2406.14050)] [[code](https://github.com/SX-SS/GD-ViG)]
- [2024] **Harnessing the power of longitudinal medical imaging for eye disease prognosis using Transformer-based sequence modeling** [[paper](https://arxiv.org/abs/2405.08780)]
- [2024] **RET-CLIP: A Retinal Image Foundation Model Pre-trained with Clinical Diagnostic Reports** [[paper](https://arxiv.org/abs/2405.14137)] [[code](https://github.com/sStonemason/RET-CLIP)]
- [2024] **Enhancing Human-Computer Interaction in Chest X-ray Analysis using Vision and Language Model with Eye Gaze Patterns** [[paper](https://arxiv.org/abs/2404.02370)]
- [2024] **SSVT: Self-Supervised Vision Transformer For Eye Disease Diagnosis Based On Fundus Images** [[paper](https://arxiv.org/abs/2404.13386)]
- [2024] **Supporting Mitosis Detection AI Training with Inter-Observer Eye-Gaze Consistencies** [[paper](https://arxiv.org/abs/2404.01656)]
- [2024] **Eye-gaze Guided Multi-modal Alignment for Medical Representation Learning** [[paper](https://arxiv.org/abs/2403.12416)]
- [2024] **When Eye-Tracking Meets Machine Learning: A Systematic Review on Applications in Medical Image Analysis** [[paper](https://arxiv.org/abs/2403.07834)]
- [2024] **Assessing the Efficacy of Invisible Watermarks in AI-Generated Medical Images** [[paper](https://arxiv.org/abs/2402.03473)]
- [2024] **Deep Learning Innovations in Diagnosing Diabetic Retinopathy: The Potential of Transfer Learning and the DiaCNN Model** [[paper](https://arxiv.org/abs/2401.13990)]
- [2024] **Involution Fused ConvNet for Classifying Eye-Tracking Patterns of Children with Autism Spectrum Disorder** [[paper](https://arxiv.org/abs/2401.03575)]
- [2024] **MITS-GAN: Safeguarding Medical Imaging from Tampering with Generative Adversarial Networks** [[paper](https://arxiv.org/abs/2401.09624)]

##### 2023

- [2023] **Explainable Severity ranking via pairwise n-hidden comparison: a case study of glaucoma** [[paper](https://arxiv.org/abs/2312.02541)]
- [2023] **Mining Gaze for Contrastive Learning toward Computer-Assisted Diagnosis** [[paper](https://arxiv.org/abs/2312.06069)]
- [2023] **FairVision: Equitable Deep Learning for Eye Disease Screening via Fair Identity Scaling** [[paper](https://arxiv.org/abs/2310.02492)]

##### 2016

- [2016] **Eye Tracking in Surgical Training: A Systematic Review** [[paper](https://doi.org/10.1007/s00464-015-4619-0)]

##### 2014

- [2014] **Eye Tracking in Medical Image Perception: A Systematic Review** [[paper](https://doi.org/10.1016/j.jbi.2014.05.007)]

[⬆ Back to top](#paper-list)

#### Marketing & Advertising

##### 2018

- [2018] **Eye Tracking in Marketing Research: Theory, Practice, and Future Directions** [[paper](https://doi.org/10.1016/j.jbusres.2018.03.002)]

[⬆ Back to top](#paper-list)

### Cognitive & Psychological Studies

#### Eye Tracking Devices

##### 2026

- [2026] **LEARNING EXPERIENCES AND SPECIAL EDUCATIONAL NEEDS OF STANDARD THREE PUPILS WITH BINOCULAR VISION DIFFICULTIES IN TANZANIA** *Turkish International Journal of Special Education and Guidance & Counselling (TIJSEG)* [[paper](https://tijseg.org/index.php/tijseg/article/view/284)]
- [2026] **The Specificity of Oculomotor Functions and Visual Perception in Relation to Reading Proficiency in Children With Joubert Syndrome** *Journal of Visual Impairment & Blindness* [[paper](https://doi.org/10.1177/0145482x261489241)]
- [2026] **Effects of Pictogram and Typeface Complexity on Visual Attention: Eye-Tracking Study** *Journal of Eye Movement Research* [[paper](https://doi.org/10.3390/jemr19040073)]
- [2026] **Testing for Directionality Effects on the Aesthetic Judgment of Dance** *Open Science Framework* [[paper](https://doi.org/10.17605/osf.io/2j7eg)]
- [2026] **EYE TRACKING IN EDUCATION** *Professional Pedagogics* [[paper](https://doi.org/10.32835/2707-3092.2026.32.204-211)]

##### 2024

- [2024] **The Development of Oculomotor Coordination and its Relationship to Reading Skill** *PsyArXiv (OSF Preprints)* [[paper](https://doi.org/10.31234/osf.io/ptsq4)]

[⬆ Back to top](#paper-list)

#### Calibration Methods

##### 2026

- [2026] **Defining a clinical protocol using a computerized central visual processing battery** *MethodsX* [[paper](https://doi.org/10.1016/j.mex.2026.103789)]
- [2026] **Detecting Gaze Changes in Peripheral Vision: A Psychophysical Study** *Open Science Framework* [[paper](https://doi.org/10.17605/osf.io/yjsgq)]

[⬆ Back to top](#paper-list)

#### Infrared-Based Tracking

##### 2026

- [2026] **Editorial: At the borders of movement, art, and neurosciences, volume II** *Frontiers in Psychology* [[paper](https://doi.org/10.3389/fpsyg.2026.1947462)]
- [2026] **readder: An Evidence-Based RSVP Speed Reader for Students with ADHD and Convergence Insufficiency** *Digital Kenyon (Kenyon College)* [[paper](https://digital.kenyon.edu/dh_iphs_ss/45)]
- [2026] **Investigating the conditions under which movie viewers' event models influence their attention** *OSF Preprints (OSF Preprints)* [[paper](https://osf.io/3vqtm)]

##### 2025

- [2025] **Dyslexia as a result of impaired visual processing while reading** *Učënye zapiski Kazanskogo universiteta. Seriâ Gumanitarnye nauki/Učenye zapiski Kazanskogo gosudarstvennogo universiteta. Seriâ Gumanitarnye nauki/Učenye zapiski Kazanskogo universiteta. Seriâ Gumanitarnye nauki* [[paper](https://doi.org/10.26907/2541-7738.2025.4.64-76)]
- [2025] **The Brown Tongue: Eduardo C. Corral, José Muñoz, and Border Assemblages** *ISLE Interdisciplinary Studies in Literature and Environment* [[paper](https://doi.org/10.1093/isle/isae086)]

##### 2024

- [2024] **A camera in the water: reframing the migrant image in documentary film** *Screen* [[paper](https://doi.org/10.1093/screen/hjae019)]
- [2024] **Transient smartphone blindness: A digital lifestyle related physiological phenomenon** *Himalayan Journal of Ophthalmology* [[paper](https://doi.org/10.4103/hjo.hjo_2_24)]

[⬆ Back to top](#paper-list)

#### Gaming & VR

##### 2026

- [2026] **A systematic review of eye tracking research on visual attention and psychological responses to landscapes** *Journal of Environmental Psychology* [[paper](https://doi.org/10.1016/j.jenvp.2026.103265)]

[⬆ Back to top](#paper-list)

#### Visual Perception

##### 2012

- [2012] **Pupillometry: Psychology, Physiology, and Function** [[paper](https://doi.org/10.1016/j.neubiorev.2012.02.009)]

[⬆ Back to top](#paper-list)

#### Attention Mechanisms

##### 2026

- [2026] **Automated screening of Parkinson's Disease using Smooth Pursuit Eye Movements** [[paper](https://arxiv.org/abs/2610.33359)]
- [2026] **ASTEROID: A Spatiotemporal Information Transformer for Forecasting Multi-Step Time Series of Molecular Dynamics** [[paper](https://arxiv.org/abs/2606.17668)]
- [2026] **DSU-Net: An Attention-Enhanced Dense Skip U-Net for Breast Lesion Segmentation in Mammographic Images** [[paper](https://arxiv.org/abs/2606.06537)]
- [2026] **Digitally enriching a screening population for pancreatic cancer using routine blood-based measures and clinical histories** [[paper](https://arxiv.org/abs/2605.30275)]
- [2026] **A Data-Driven Measure of REM Sleep Propensity for Human and Rodent Sleep** [[paper](https://arxiv.org/abs/2604.01252)]
- [2026] **Better Models, Faster Training: Sigmoid Attention for single-cell Foundation Models** [[paper](https://arxiv.org/abs/2604.27124)] [[code](https://github.com/MSDLLCpapers/triton-sigmoid)]
- [2026] **Dual Triangle Attention: Effective Bidirectional Attention Without Positional Embeddings** [[paper](https://arxiv.org/abs/2604.18603)]
- [2026] **CAPSUL: A Comprehensive Human Protein Benchmark for Subcellular Localization** [[paper](https://arxiv.org/abs/2603.18571)]
- [2026] **MRC-GAT: A Meta-Relational Copula-Based Graph Attention Network for Interpretable Multimodal Alzheimer's Disease Diagnosis** [[paper](https://arxiv.org/abs/2602.15740)]
- [2026] **ATTNSOM: Learning Cross-Isoform Attention for Cytochrome P450 Site-of-Metabolism** [[paper](https://arxiv.org/abs/2601.20891)] [[code](https://github.com/dmis-lab/ATTNSOM)]
- [2026] **Edge-aware GAT-based protein binding site prediction** [[paper](https://arxiv.org/abs/2601.02138)]

##### 2025

- [2025] **Physics-Informed Neural Koopman Machine for Interpretable Longitudinal Personalized Alzheimer's Disease Forecasting** [[paper](https://arxiv.org/abs/2512.06134)]
- [2025] **SpikGPT: A High-Accuracy and Interpretable Spiking Attention Framework for Single-Cell Annotation** [[paper](https://arxiv.org/abs/2512.03286)]
- [2025] **LLM^3-DTI: A Large Language Model and Multi-modal data co-powered framework for Drug-Target Interaction prediction** [[paper](https://arxiv.org/abs/2511.06269)] [[code](https://github.com/chaser-gua/LLM3DTI)]
- [2025] **Dual-attention ResNet outperforms transformers in HER2 prediction on DCE-MRI** [[paper](https://arxiv.org/abs/2510.13897)]
- [2025] **Head and Eye Control in Persons with Low Vision during Urban Navigation** [[paper](https://arxiv.org/abs/2510.02533)]
- [2025] **Causality-Induced Positional Encoding for Transformer-Based Representation Learning of Non-Sequential Features** [[paper](https://arxiv.org/abs/2509.16629)] [[code](https://github.com/Catchxu/CAPE)]
- [2025] **LAMP-PRo: Label-aware Attention for Multi-label Prediction of DNA- and RNA-binding Proteins using Protein Language Models** [[paper](https://arxiv.org/abs/2509.24262)] [[code](https://github.com/NimishaGhosh/LAMP-PRo)]
- [2025] **Twin Peaks: Dual-Head Architecture for Structure-Free Prediction of Protein-Protein Binding Affinity and Mutation Effects** [[paper](https://arxiv.org/abs/2509.22950)]
- [2025] **High-Throughput Low-Cost Segmentation of Brightfield Microscopy Live Cell Images** [[paper](https://arxiv.org/abs/2508.14106)]
- [2025] **Learning Explainable Imaging-Genetics Associations Related to a Neurological Disorder** [[paper](https://arxiv.org/abs/2508.18303)] [[code](https://github.com/jueqiw/NeuroPathX)]
- [2025] **A novel attention mechanism for noise-adaptive and robust segmentation of microtubules in microscopy images** [[paper](https://arxiv.org/abs/2507.07800)]
- [2025] **Decoding Translation-Related Functional Sequences in 5'UTRs Using Interpretable Deep Learning Models** [[paper](https://arxiv.org/abs/2507.16801)]
- [2025] **GLOMIA-Pro: A Generalizable Longitudinal Medical Image Analysis Framework for Disease Progression Prediction** [[paper](https://arxiv.org/abs/2507.12500)]
- [2025] **Leveraging Transformer Models to Capture Multi-Scale Dynamics in Biomolecules by nano-GPT** [[paper](https://arxiv.org/abs/2507.02734)]
- [2025] **STAGED: A Multi-Agent Neural Network for Learning Cellular Interaction Dynamics** [[paper](https://arxiv.org/abs/2507.11660)]
- [2025] **Quantum Variational Transformer Model for Enhanced Cancer Classification** [[paper](https://arxiv.org/abs/2506.21641)]
- [2025] **A Comparative Study of Transformer-Based Models for Multi-Horizon Blood Glucose Prediction** [[paper](https://arxiv.org/abs/2505.08821)]
- [2025] **DPASyn: Mechanism-Aware Drug Synergy Prediction via Dual Attention and Precision-Aware Quantization** [[paper](https://arxiv.org/abs/2505.19144)]
- [2025] **Sequence-Only Prediction of Binding Affinity Changes: A Robust and Interpretable Model for Antibody Engineering** [[paper](https://arxiv.org/abs/2505.20301)]
- [2025] **Transformers in Protein: A Survey** [[paper](https://arxiv.org/abs/2505.20098)]
- [2025] **JanusDDG: A Thermodynamics-Compliant Model for Sequence-Based Protein Stability via Two-Fronts Multi-Head Attention** [[paper](https://arxiv.org/abs/2504.03278)] [[code](https://github.com/compbiomed-unito/JanusDDG)]
- [2025] **Synergistic Benefits of Joint Molecule Generation and Property Prediction** [[paper](https://arxiv.org/abs/2504.16559)]
- [2025] **Extreme Learning Machines for Attention-based Multiple Instance Learning in Whole-Slide Image Classification** [[paper](https://arxiv.org/abs/2503.10510)]
- [2025] **Interpretable High-order Knowledge Graph Neural Network for Predicting Synthetic Lethality in Human Cancers** [[paper](https://arxiv.org/abs/2503.06052)]
- [2025] **SCOPE-DTI: Semi-Inductive Dataset Construction and Framework Optimization for Practical Usability Enhancement in Deep Learning-Based Drug Target Interaction Prediction** [[paper](https://arxiv.org/abs/2503.09251)]
- [2025] **Visual Attention Graph** [[paper](https://arxiv.org/abs/2503.08531)]
- [2025] **CL-MFAP: A Contrastive Learning-Based Multimodal Foundation Model for Molecular Property Prediction and Antibiotic Screening** *ICLR 2025* [[paper](https://arxiv.org/abs/2502.11001)]
- [2025] **E2CB2former: Effecitve and Explainable Transformer for CB2 Receptor Ligand Activity Prediction** [[paper](https://arxiv.org/abs/2502.12186)]
- [2025] **Dual-Modality Representation Learning for Molecular Property Prediction** [[paper](https://arxiv.org/abs/2501.06608)]
- [2025] **MD-Syn: Synergistic drug combination prediction based on the multidimensional feature fusion method and attention mechanisms** [[paper](https://arxiv.org/abs/2501.07884)]
- [2025] **Visual attention matters during word recognition: A Bayesian modeling approach** *Psychonomic Bulletin & Review* [[paper](https://doi.org/10.3758/s13423-024-02591-4)]

##### 2024

- [2024] **Cross-Attention Graph Neural Networks for Inferring Gene Regulatory Networks with Skewed Degree Distribution** [[paper](https://arxiv.org/abs/2412.16220)] [[code](https://github.com/kikixiong/XATGRN)]
- [2024] **Mamba-based Deep Learning Approach for Sleep Staging on a Wireless Multimodal Wearable System without Electroencephalography** [[paper](https://arxiv.org/abs/2412.15947)]
- [2024] **Graph Neural Networks for Quantifying Compatibility Mechanisms in Traditional Chinese Medicine** [[paper](https://arxiv.org/abs/2411.11474)] [[code](https://github.com/ZENGJingqi/GraphAI-for-TCM)] [[project](https://zenodo.org/records/13763953)]
- [2024] **Leveraging Transfer Learning and Multiple Instance Learning for HER2 Automatic Scoring of H\&amp;E Whole Slide Images** [[paper](https://arxiv.org/abs/2411.05028)]
- [2024] **SeqProFT: Sequence-only Protein Property Prediction with LoRA Finetuning** [[paper](https://arxiv.org/abs/2411.11530)] [[code](https://github.com/jiankliu/SeqProFT)]
- [2024] **A Fusion-Driven Approach of Attention-Based CNN-BiLSTM for Protein Family Classification -- ProFamNet** [[paper](https://arxiv.org/abs/2410.17293)]
- [2024] **ProtSCAPE: Mapping the landscape of protein conformations in molecular dynamics** [[paper](https://arxiv.org/abs/2410.20317)]
- [2024] **Recovering Time-Varying Networks From Single-Cell Data** [[paper](https://arxiv.org/abs/2410.01853)]
- [2024] **A multimodal LLM for the non-invasive decoding of spoken text from brain recordings** [[paper](https://arxiv.org/abs/2409.19710)] [[code](https://github.com/Hmamouche/brain_decode)]
- [2024] **ProteinRPN: Towards Accurate Protein Function Prediction with Graph-Based Region Proposals** [[paper](https://arxiv.org/abs/2409.00610)]
- [2024] **Boosting drug-disease association prediction for drug repositioning via dual-feature extraction and cross-dual-domain decoding** [[paper](https://arxiv.org/abs/2407.11812)]
- [2024] **Hierarchical Machine Learning Classification of Parkinsonian Disorders using Saccadic Eye Movements: A Development and Validation Study** [[paper](https://arxiv.org/abs/2407.16063)]
- [2024] **M5: A Whole Genome Bacterial Encoder at Single Nucleotide Resolution** [[paper](https://arxiv.org/abs/2407.03392)]
- [2024] **Multimodal contrastive learning for spatial gene expression prediction using histology images** [[paper](https://arxiv.org/abs/2407.08216)] [[code](https://github.com/shizhiceng/mclSTExp)]
- [2024] **BrainMAE: A Region-aware Self-supervised Learning Framework for Brain Signals** [[paper](https://arxiv.org/abs/2406.17086)]
- [2024] **Graph-Based Bidirectional Transformer Decision Threshold Adjustment Algorithm for Class-Imbalanced Molecular Data** [[paper](https://arxiv.org/abs/2406.06479)]
- [2024] **HiGraphDTI: Hierarchical Graph Representation Learning for Drug-Target Interaction Prediction** [[paper](https://arxiv.org/abs/2404.10561)]
- [2024] **SurvMamba: State Space Model with Multi-grained Multi-modal Interaction for Survival Prediction** [[paper](https://arxiv.org/abs/2404.08027)]
- [2024] **VQSynery: Robust Drug Synergy Prediction With Vector Quantization Mechanism** [[paper](https://arxiv.org/abs/2403.03089)]
- [2024] **Integrating Deep Learning and Synthetic Biology: A Co-Design Approach for Enhancing Gene Expression via N-terminal Coding Sequences** [[paper](https://arxiv.org/abs/2402.13297)]
- [2024] **Advancing bioinformatics with large language models: components, applications and perspectives** [[paper](https://arxiv.org/abs/2401.04155)]
- [2024] **Endowing Protein Language Models with Structural Knowledge** [[paper](https://arxiv.org/abs/2401.14819)] [[code](https://github.com/BorgwardtLab/PST)]

##### 2023

- [2023] **Using eye tracking to investigate what native Chinese speakers notice about linguistic landscape images** [[paper](https://arxiv.org/abs/2312.08906)]
- [2023] **Deep Learning for Time Series Classification of Parkinson's Disease Eye Tracking Data** [[paper](https://arxiv.org/abs/2311.16381)]
- [2023] **TransCDR: a deep learning model for enhancing the generalizability of cancer drug response prediction through transfer learning and multimodal data fusion for drug representation** [[paper](https://arxiv.org/abs/2311.12040)] [[code](https://github.com/XiaoqiongXia/TransCDR)]
- [2023] **Enhancing Open-World Bacterial Raman Spectra Identification by Feature Regularization for Improved Resilience against Unknown Classes** [[paper](https://arxiv.org/abs/2310.13723)]
- [2023] **Improving Molecular Properties Prediction Through Latent Space Fusion** [[paper](https://arxiv.org/abs/2310.13802)]
- [2023] **Node-based Knowledge Graph Contrastive Learning for Medical Relationship Prediction** [[paper](https://arxiv.org/abs/2310.10138)] [[code](https://github.com/zhi520/NC-KGE)]

##### 2002

- [2002] **Visual Attention and thełu neural Basis of Saccadic Eye Movements** [[paper](https://doi.org/10.1016/S1364-6613(01)02283-0)]

[⬆ Back to top](#paper-list)

#### Reading Research

##### 2026

- [2026] **From Tool State to Scientific Action: Auditing Decision Provenance in Biomedical Research Agents** *NeurIPS 2026 AgenticLS Workshop* [[paper](https://arxiv.org/abs/2611.01527)]
- [2026] **One Mistake, Three Layers: Persistence Rules Under Depth Correlation** [[paper](https://arxiv.org/abs/2611.03968)]
- [2026] **A risk-aware individualized blood pressure target to avoid hypotension in surgery** [[paper](https://arxiv.org/abs/2611.16757)]
- [2026] **Motivo: A Motif-Based Algorithm-Architecture Co-Design for Fast and Energy-Efficient Graph-Based Genome Analysis** [[paper](https://arxiv.org/abs/2611.29410)]
- [2026] **DDxBasis: Explaining Frozen Foundation Encoder-based Medical Classification by Exact Differential Diagnosis** [[paper](https://arxiv.org/abs/2611.33358)]
- [2026] **Benchmarking Protein Structure Tokenizers as Generation Targets for Language Models** [[paper](https://arxiv.org/abs/2611.32168)]
- [2026] **When Foundation Models Disagree: Representational Heterogeneity for Calibrated Uncertainty in Whole-Slide Image Classification** [[paper](https://arxiv.org/abs/2611.26159)]
- [2026] **EmbeddingProstate: A Unified Model Integrating Diagnostic, Spatial, and Semantic Representations for Prostate MRI** [[paper](https://arxiv.org/abs/2611.35785)]
- [2026] **Topological Pharmacokinetics: A Model-Free Framework for Quantifying the Shape of Concentration-Time Curves** [[paper](https://arxiv.org/abs/2611.29879)]
- [2026] **Calpha: Toward Native Biomolecular Intelligence in a General-Purpose Language Model** [[paper](https://arxiv.org/abs/2611.20986)]
- [2026] **Does Agreement with Clonal Fate Measure Inferred Cell Dynamics?** [[paper](https://arxiv.org/abs/2611.36326)] [[code](https://github.com/xuanruihuang/fatescore)]
- [2026] **Beyond Final Answers: Interpretable Tumor Immune Microenvironment Reasoning from H&amp;E and mIF** [[paper](https://arxiv.org/abs/2611.26794)]
- [2026] **Multi-Scale Temporal Flows for Peptide Trajectory Generation** [[paper](https://arxiv.org/abs/2610.01086)]
- [2026] **Neural Petri flows for chemical reactions** [[paper](https://arxiv.org/abs/2610.08750)]
- [2026] **pyTransRate: reference-free quality assessment of de novo transcriptome assemblies with current aligners and quantifiers** [[paper](https://arxiv.org/abs/2610.37031)] [[code](https://github.com/macmanes-lab/pytransrate)]
- [2026] **MedEvo: Medical Reasoning Evolution through Knowledge Navigation** [[paper](https://arxiv.org/abs/2610.17690)]
- [2026] **How large an effect would we have seen? Positive controls, detection floors and dataset pitfalls in scalp-EEG speech decoding** [[paper](https://arxiv.org/abs/2610.20942)]
- [2026] **CausalOdyssey: Multi-Agent Local LLM Reasoning with Per-Patient Causal Structure for Rare Disease Retrieval** [[paper](https://arxiv.org/abs/2610.32995)]
- [2026] **Reading Between the Reads: A Decade On, Revisiting Sequencing Protocol Annotation in the Sequence Read Archive** [[paper](https://arxiv.org/abs/2610.27331)]
- [2026] **Debate, Not Voting: Agentic Arbitration over Weak Optical Chemical Structure Recognition Models** [[paper](https://arxiv.org/abs/2610.33002)]
- [2026] **Open-Source Framework for the Visualization, Quantification, and Analysis of 4D Flow and High-Dimensional Magnetic Resonance Images** [[paper](https://arxiv.org/abs/2610.38948)]
- [2026] **A small HER2 reader for routine H&amp;E slides: real-world deployment** [[paper](https://arxiv.org/abs/2610.40662)] [[project](https://huggingface.co/cloudkites/her2-reader)]
- [2026] **Attributing Cohen's d: Training Data Attribution for Disease-Related Effects in Normative Age Biomarkers** [[paper](https://arxiv.org/abs/2609.07729)]
- [2026] **BreCol: Benchmarking Classical and Deep-Learning Methods for Microbiome-Based Cancer Detection** [[paper](https://arxiv.org/abs/2609.27207)]
- [2026] **MerKurio: sequence extraction and annotation based on matching k-mers** [[paper](https://arxiv.org/abs/2609.39830)] [[code](https://github.com/lschoenm/MerKurio)]
- [2026] **Toward Controlling Biology with Language: Offline Learning of Prompt-Conditioned Interventions for Cells, Organoids, and Biobots** [[paper](https://arxiv.org/abs/2610.02247)]
- [2026] **THBKG: A Temporal Biomedical Knowledge Graph for Decision-Aligned Clinical Advancement Prediction** [[paper](https://arxiv.org/abs/2608.05982)]
- [2026] **Data-Driven Soft Labeling Scales DNA Read Classification to Whole-Body Cell-Type Deconvolution** [[paper](https://arxiv.org/abs/2607.04987)]
- [2026] **Direct Clinical Joint Angle Extraction from Parametric Body Model Rotation Matrices** [[paper](https://arxiv.org/abs/2607.17639)]
- [2026] **ssys: Exact algebraic recasting of ODE models into S-system or GMA form** [[paper](https://arxiv.org/abs/2607.05607)]
- [2026] **Shape-Constrained Bayesian Active Learning of Self-Limiting Saturation Curves** [[paper](https://arxiv.org/abs/2606.26577)]
- [2026] **BIRDNet: Mining and Encoding Boolean Implication Knowledge Graphs as Interpretable Deep Neural Networks** *CIKM 2026* [[paper](https://arxiv.org/abs/2605.28739)] [[code](https://github.com/MAHI-Group/BIRDNet)]
- [2026] **Clin-JEPA: A Multi-Phase Co-Training Framework for Joint-Embedding Predictive Pretraining on EHR Patient Trajectories** [[paper](https://arxiv.org/abs/2605.10840)]
- [2026] **How Light Reshapes the Mind. An Active Inference Framework for the Cognitive and Emotional Effects of Indoor Lighting** [[paper](https://arxiv.org/abs/2605.01290)]
- [2026] **On the Design of an Analog-Dyadic Converter CRN** [[paper](https://arxiv.org/abs/2605.23745)]
- [2026] **Do Larger Models Really Win in Drug Discovery? A Benchmark Assessment of Model Scaling in AI-Driven Molecular Property and Activity Prediction** [[paper](https://arxiv.org/abs/2604.26498)]
- [2026] **CRANE: Correcting Errors in Raw Nanopore Signals Using Hidden Markov Models** [[paper](https://arxiv.org/abs/2603.20420)] [[code](https://github.com/STORMgroup/CRANE)]
- [2026] **FcsIT: An Open-Source, Cross-Platform Tool for Correlation and Analysis of Fluorescence Correlation Spectroscopy Data** [[paper](https://arxiv.org/abs/2603.29684)]
- [2026] **Towards Improved Short-term Hypoglycemia Prediction and Diabetes Management based on Refined Heart Rate Data** [[paper](https://arxiv.org/abs/2603.20345)]

##### 2025

- [2025] **pHapCompass: Probabilistic Assembly and Uncertainty Quantification of Polyploid Haplotype Phase** [[paper](https://arxiv.org/abs/2512.04393)] [[code](https://github.com/bayesomicslab/pHapCompass)]
- [2025] **Process Bigraphs and the Architecture of Compositional Systems Biology** [[paper](https://arxiv.org/abs/2512.23754)]
- [2025] **Weak Independence and Coupled Parallelism in Biological Petri Nets** [[paper](https://arxiv.org/abs/2512.17106)] [[code](https://github.com/simao-eugenio/shypn)]
- [2025] **Fully Automated Deep Learning Based Glenoid Bone Loss Measurement and Severity Stratification on 3D CT in Shoulder Instability** [[paper](https://arxiv.org/abs/2511.14083)] [[code](https://github.com/Edenliu1/Auto-Glenoid-Measurement-DL-Pipeline)]
- [2025] **General Microstructure Factor Analysis of Diffusion MRI in Gray-Matter Predicts Cognitive Scores** [[paper](https://arxiv.org/abs/2510.24879)]
- [2025] **RawBench: A Comprehensive Benchmarking Framework for Raw Nanopore Signal Analysis Techniques** [[paper](https://arxiv.org/abs/2510.03629)]
- [2025] **Pangenome-guided sequence assembly via binary optimisation** [[paper](https://arxiv.org/abs/2508.08200)]
- [2025] **SCOUT: Closed-Loop in-vivo System for Continuous Methane Concentration Monitoring in Cattle** [[paper](https://arxiv.org/abs/2508.04056)]
- [2025] **Data mining of public genomic repositories: harnessing off-target reads to expand microbial pathogen genomic resources** [[paper](https://arxiv.org/abs/2505.10017)]
- [2025] **Learning Genomic Structure from k-mers** [[paper](https://arxiv.org/abs/2505.16680)]
- [2025] **Real-time raw signal genomic analysis using fully integrated memristor hardware** [[paper](https://arxiv.org/abs/2504.15934)]
- [2025] **OptimOTU: Taxonomically aware OTU clustering with optimized thresholds and a bioinformatics workflow for metabarcoding data** [[paper](https://arxiv.org/abs/2502.10350)]

##### 2024

- [2024] **A Large Sensor Foundation Model Pretrained on Continuous Glucose Monitor Data for Diabetes Management** [[paper](https://arxiv.org/abs/2412.09727)]
- [2024] **A novel approach to differential expression analysis of co-occurrence networks for small-sampled microbiome data** [[paper](https://arxiv.org/abs/2412.03744)]
- [2024] **Pre-trained protein language model for codon optimization** [[paper](https://arxiv.org/abs/2412.10411)]
- [2024] **A Modular Open Source Framework for Genomic Variant Calling** [[paper](https://arxiv.org/abs/2411.11513)]
- [2024] **Accelerating DNA Read Mapping with Digital Processing-in-Memory** [[paper](https://arxiv.org/abs/2411.03832)]
- [2024] **Bayesian Comparisons Between Representations** [[paper](https://arxiv.org/abs/2411.08739)]
- [2024] **Radical-mediated Electrical Enzyme Assay For At-home Clinical Test** [[paper](https://arxiv.org/abs/2411.03111)]
- [2024] **SOWAHA as a Cancer Suppressor Gene Influence Metabolic Reprogramming** [[paper](https://arxiv.org/abs/2409.16332)]
- [2024] **All the single cells: single-cell transcriptomics/epigenomics experimental design and analysis considerations for glial biologists** [[paper](https://arxiv.org/abs/2408.06521)]
- [2024] **Microbial and Viral Ecology Analysis for Metagenomic Data** [[paper](https://arxiv.org/abs/2407.08858)]
- [2024] **Handwriting Anomalies and Learning Disabilities through Recurrent Neural Networks and Geometric Pattern Analysis** [[paper](https://arxiv.org/abs/2405.07238)]
- [2024] **Lightning-fast adaptive immune receptor similarity search by symmetric deletion lookup** [[paper](https://arxiv.org/abs/2403.09010)]
- [2024] **Methylation Operation Wizard (MeOW): Identification of differentially methylated regions in long-read sequencing data** [[paper](https://arxiv.org/abs/2402.17182)]
- [2024] **tttrlib: modular software for integrating fluorescence spectroscopy, imaging, and molecular modeling** [[paper](https://arxiv.org/abs/2402.17252)]

##### 2023

- [2023] **Expanding to Arbitrary Study Designs: ANOVA to Estimate Limits of Agreement for MRMC Studies** [[paper](https://arxiv.org/abs/2312.16097)]
- [2023] **From Microbes to Methane: AI-Based Predictive Modeling of Feed Additive Efficacy in Dairy Cows** [[paper](https://arxiv.org/abs/2311.12901)]

##### 2004

- [2004] **Eye Movements in Reading and Information Processing: 20 Years of Research** [[paper](https://doi.org/10.1037/0096-3445.128.5.909)]

[⬆ Back to top](#paper-list)

#### Clinical Psychology

##### 2026

- [2026] **G2AN: Wasserstein generative adversarial networks with multi-conditional classification for gait signals in extreme data scarcity** [[paper](https://arxiv.org/abs/2612.03846)]
- [2026] **Does Cross-Panel Pretraining Transfer Under Marker Heterogeneity? A Large-Scale Empirical Study in Clinical Flow Cytometry** *NeurIPS 2026* [[paper](https://arxiv.org/abs/2612.01058)]
- [2026] **Automated Platelet Subpopulation Analysis Using Deep Learning and Stability-Aware Clustering: Preliminary Study in Hemodialysis Patients** [[paper](https://arxiv.org/abs/2612.03664)]
- [2026] **Health-System-Wide Mapping of Demographic Information in Routine Clinical Histopathology** [[paper](https://arxiv.org/abs/2611.09851)]
- [2026] **How Deep is the Signal? Time-Context up to 30 Years for Colorectal Cancer Prediction in a Primary-Care EHR Model** [[paper](https://arxiv.org/abs/2611.07265)]
- [2026] **Personalized health coaching via coachable health age and counterfactual wearable trajectories** [[paper](https://arxiv.org/abs/2611.08568)]
- [2026] **EvoSurv: Evolution-Aware Multimodal Survival Modeling Reveals Complementary Prognostic Signals** [[paper](https://arxiv.org/abs/2611.13190)]
- [2026] **Causal Outcome Learning with Noisy Proxies** [[paper](https://arxiv.org/abs/2611.10955)]
- [2026] **Deciphering multiple binding modes in large protein complexes via Enhanced Sampling and beta-VAE: the CYFIP1-eIF4E case** [[paper](https://arxiv.org/abs/2611.18236)]
- [2026] **PDO Drug Screening Data for Evaluating and Training AI Drug Response Prediction Models** [[paper](https://arxiv.org/abs/2611.15769)]
- [2026] **More Genes, Faster Inference: Efficient Large-Panel Spatial Transcriptomics Prediction from Histology** *KDD 2027* [[paper](https://arxiv.org/abs/2611.17899)] [[code](https://github.com/ZZhangsm/GeneFlow)]
- [2026] **Optimising Recruitment and Sample Allocation in Multi-Site Rare Disease Studies** [[paper](https://arxiv.org/abs/2611.22907)]
- [2026] **Did the Model Forecast It, or Already Know It? Evaluating Large Language Models for Novel Drug-Target Prioritisation with a Temporal Knowledge-Graph Oracle** [[paper](https://arxiv.org/abs/2611.34247)]
- [2026] **Mapping metabolic aging and disease-associated acceleration using an interpretable NMR-based clock** [[paper](https://arxiv.org/abs/2611.37996)]
- [2026] **Using waveform types, discrete Sobolev distances, and trend compatibility to cluster short time series of clinical data** [[paper](https://arxiv.org/abs/2611.33623)]
- [2026] **Scaling large language model-assisted line-of-therapy adjudication with human-in-the-loop evidence-calibrated selection** [[paper](https://arxiv.org/abs/2611.20259)]
- [2026] **Cell-Type-Specific Expression Is Hard to Predict from Bulk, but It Is Still Useful** [[paper](https://arxiv.org/abs/2611.34166)]
- [2026] **The Label Is Not the Disease: Recognition Delay in Diagnosis Codes and Its Cost to EHR Case Finding** [[paper](https://arxiv.org/abs/2611.36648)]
- [2026] **A multimodal computer-vision based pipeline for eye-hand coordination quantification during the Nine-Hole Peg Test** [[paper](https://arxiv.org/abs/2610.05553)]
- [2026] **A Multimodal Machine Learning Framework Integrating Genomic, Epidemiological, Environmental, and Clinical Imaging Data for Accelerated Measles Detection and Transmission Inference** [[paper](https://arxiv.org/abs/2610.32996)]
- [2026] **AcupunctureBench: A Multimodal Benchmark for Evaluating Generative Models in the Acupuncture Domain** [[paper](https://arxiv.org/abs/2611.05399)]
- [2026] **Agentic LLM reasoning in pediatric diabetes outcome prediction from multimodal medical records** [[paper](https://arxiv.org/abs/2610.40379)]
- [2026] **ARMD-Predict: multi-site machine learning to predict antibiotic resistance before culture results** [[paper](https://arxiv.org/abs/2610.32998)]
- [2026] **Association of Sex Hormone-Binding Globulin with Glycated Hemoglobin and Multidimensional Biomarker Structure in Reproductive-Age Women: An Analysis Based on NHANES 2021--2023** [[paper](https://arxiv.org/abs/2610.37675)]
- [2026] **Beyond Discrimination: Evaluating Probability Calibration in Radiomics-Image Fusion for Renal Cell Carcinoma Classification** [[paper](https://arxiv.org/abs/2610.14151)]
- [2026] **Brain Age Gap Progression in Individuals at Risk for Neurodegeneration** [[paper](https://arxiv.org/abs/2610.18794)]
- [2026] **CircuitATLAS: Agentic reasoning over a systems neuroscience knowledge graph for target discovery in circuitopathies** [[paper](https://arxiv.org/abs/2610.09643)]
- [2026] **Confidence Filtering in Video-Based Gait Assessment: Measurement Error versus Selection Shift** [[paper](https://arxiv.org/abs/2610.39704)]
- [2026] **Cross-disorder Learning of Imaging-derived Joint Mophometric Markers in Alzheimer's and Parkinson's Diseases** [[paper](https://arxiv.org/abs/2610.27150)]
- [2026] **Cross-species representation learning aligns mouse and human neural dynamics and tracks clinical drug efficacy** [[paper](https://arxiv.org/abs/2610.11222)]
- [2026] **Data-Driven Discovery of a Hyperelastic Strain-Energy Function for Veins Using Constitutive Artificial Neural Networks** [[paper](https://arxiv.org/abs/2610.15229)]
- [2026] **DISCERN: Identifiable Disease Evidence for Generalizable Medical Multimodal Learning** [[paper](https://arxiv.org/abs/2610.23952)]
- [2026] **Documenting Trofinetide Treatment Phenotypes in Rett Syndrome with a Dual-LLM Consensus Pipeline** [[paper](https://arxiv.org/abs/2610.22062)]
- [2026] **FaceKit: a Toolkit for Interpretable Facial Phenotyping, Synthetic Image Generation and Privacy Analysis in Rare Diseases** [[paper](https://arxiv.org/abs/2610.09288)]
- [2026] **How Robust Are Prognostic Radiomic Features? Comparing Selection Techniques on Pooled Glioblastoma Cohorts** [[paper](https://arxiv.org/abs/2610.26095)]
- [2026] **Intervention-Conditioned Counterfactual Human Digital Twin Generator** [[paper](https://arxiv.org/abs/2610.40664)]
- [2026] **Label-Space Mismatch Distorts Cross-Cohort Evaluation in Breast Cancer Molecular Subtyping** [[paper](https://arxiv.org/abs/2610.24962)]
- [2026] **LifeLong Digital Twin: A Unified Modeling Paradigm and Agent Harness for Event-Driven Lifelong Health State Trajectories** [[paper](https://arxiv.org/abs/2610.05566)]
- [2026] **Multimodal reasoning for broadly neutralizing antibody discovery from label-free human B cell repertoires across virus families** [[paper](https://arxiv.org/abs/2610.03160)]
- [2026] **OncoNoteBERT: A Foundation Representation Model for Natural Language Processing of Real-World Outpatient Oncology Notes** *NeurIPS 2026* [[paper](https://arxiv.org/abs/2610.03829)]
- [2026] **Reproducibility and Leakage-Controlled Evaluation of Machine-Learning Models for Chronic Kidney Disease Classification** [[paper](https://arxiv.org/abs/2610.04926)]
- [2026] **Tensor-based Fusion of Multi-modal Data for Predicting Cancer Risk Levels** [[paper](https://arxiv.org/abs/2610.13221)]
- [2026] **Physiological Trajectories and Observation Patterns in ICU Mortality Prediction: Transportability Under Changing Measurement Conditions** [[paper](https://arxiv.org/abs/2610.42126)]
- [2026] **Brain AI Scientist: An Evidence-Based Multi-Agent System for Translational Neuroimaging in Precision Psychiatry** [[paper](https://arxiv.org/abs/2611.18634)]
- [2026] **Diagnosing Before the Answer: A Gated Environment for Evaluating LLM Agents on Real Emergency Chest-Pain Encounters** [[paper](https://arxiv.org/abs/2611.34994)]
- [2026] **Benchmarking graph-based models for in-silico toxicity prediction in drug discovery** [[paper](https://arxiv.org/abs/2609.37555)]
- [2026] **Discovering Subtypes of Neurodegenerative Progression with a Scalable Connectome-Constrained Dynamic Model** [[paper](https://arxiv.org/abs/2609.10890)]
- [2026] **EHR2Trace: Auditable EHR Data Infrastructure for Patient World Models and Clinical Agents** [[paper](https://arxiv.org/abs/2609.38193)]
- [2026] **FlowLOT: Linearized Optimal Transport for Flow Cytometry Analysis** [[paper](https://arxiv.org/abs/2609.17906)]
- [2026] **Foundation-model-based multi-label phenotyping of combined hyperkinetic movement disorders** [[paper](https://arxiv.org/abs/2609.22369)]
- [2026] **Information Set Emulation: Causal Certificates for AI Derived EHR Features** [[paper](https://arxiv.org/abs/2609.17777)]
- [2026] **Knowledge-Enriched Structured EHR Features for 30-Day Hospital Readmission Prediction on MIMIC-IV** [[paper](https://arxiv.org/abs/2609.15713)]
- [2026] **Mathematical Modelling of Within-Host HIV Dynamics with Cytotoxic Immune Response and Antiretroviral Therapy** [[paper](https://arxiv.org/abs/2609.29972)]
- [2026] **MedGSSR: Generalizable Medical Image Super-Resolution 3D Reconstruction via Hierarchical Feed-forward Gaussian Splatting** [[paper](https://arxiv.org/abs/2609.06874)] [[project](https://william2ai.github.io/medgssr)]
- [2026] **Multiscale modeling of host-pathogen interactions and mucociliary clearance during non-tuberculous mycobacterial pulmonary infection** [[paper](https://arxiv.org/abs/2609.15584)]
- [2026] **Optimization of Deep Learning Model for Denoising Dose Profiles in Proton Therapy** [[paper](https://arxiv.org/abs/2610.08843)]
- [2026] **Robust POMDP Framework for Lung Cancer Screening Problems** [[paper](https://arxiv.org/abs/2609.12007)]
- [2026] **Seamless Whole Slide Label-Free Virtual Staining** [[paper](https://arxiv.org/abs/2609.10914)] [[code](https://github.com/dou0000/COMB)]
- [2026] **Sharpness-Aware Minimization (SAM) Improves Classification Accuracy of Bacterial Raman Spectral Data Enabling Portable Diagnostics** [[paper](https://arxiv.org/abs/2609.19453)]
- [2026] **Sparse concept attribution for histomorphological hypothesis generation from whole-slide classifiers** [[paper](https://arxiv.org/abs/2609.02985)]
- [2026] **T2 estimation from MOLLI acquisitions** [[paper](https://arxiv.org/abs/2609.19987)]
- [2026] **TGAge: A Phenotypic Aging Clock Based on Tabular Foundation Models and the Gompertz Law for Assisted Living Facility Residents** [[paper](https://arxiv.org/abs/2610.32994)]
- [2026] **THz Spectroscopy of Urine Vapors from Patients with Prostate Cancer and Benign Prostatic Hyperplasia: A Critical Review and Statistical Reanalysis** [[paper](https://arxiv.org/abs/2609.23814)]
- [2026] **Uncertainty Quantification-Incorporated Ensemble Model for Personalized Prediction of Severe Radiotherapy-Induced Immunosuppression Among Esophageal Cancer Patients** [[paper](https://arxiv.org/abs/2609.25139)]
- [2026] **WILSON - a pathology foundation model framework for patient-level analysis and diagnostic text generation** [[paper](https://arxiv.org/abs/2609.25123)]
- [2026] **A Correspondence Score for Validating Learned Patient Representations in Clinical Tabular Data** [[paper](https://arxiv.org/abs/2608.27489)]
- [2026] **Atrial Fibrillation Detection with Arbitrary Leads via a Codebook-Based Reconstruction-Classification Framework** [[paper](https://arxiv.org/abs/2608.18451)]
- [2026] **Characterising cardiac tissue properties with graph neural networks** [[paper](https://arxiv.org/abs/2608.15843)]
- [2026] **Explainable AI-based Decision Support for Nocturnal Hypoglycemia Prevention in Type 1 Diabetes** [[paper](https://arxiv.org/abs/2608.21563)]
- [2026] **Flow Matching Meets 3D Curvilinear Structure Segmentation in Medical Imaging** [[paper](https://arxiv.org/abs/2608.19965)]
- [2026] **Flow-based conditional cardiac anatomy generation for virtual cohorts** [[paper](https://arxiv.org/abs/2608.09460)]
- [2026] **Framework for Grounding Healthcare LLMs in a Causal Knowledge Graph: A Cardiovascular Example Pilot** [[paper](https://arxiv.org/abs/2608.15382)]
- [2026] **Longitudinal Bayesian Learning of Continuous Disease Position across the Alzheimer's Disease Continuum** [[paper](https://arxiv.org/abs/2608.19436)]
- [2026] **MiGHT-EHR: A Multi-task Graph Transformer for Heterogeneous Temporal Electronic Health Records** [[paper](https://arxiv.org/abs/2608.06430)]
- [2026] **MS-MLB: An Open Machine Learning Benchmark for Blood-Based MS Classification** [[paper](https://arxiv.org/abs/2608.05196)] [[code](https://github.com/duckyquang/MS-MLB)]
- [2026] **Predicting blood clot growth from sparse post-onset measurements with latent neural differential equations** [[paper](https://arxiv.org/abs/2608.08165)]
- [2026] **The Cost of Binarizing Survival Outcomes in Clinical Prognostic Modeling** [[paper](https://arxiv.org/abs/2608.04046)]
- [2026] **Validation of HRV Studio: A Transparent and Quality-Control-Aware Platform for Heart Rate Variability Analysis** [[paper](https://arxiv.org/abs/2608.24241)]
- [2026] **A Quantum Reservoir for Neurodynamical Forecasting** [[paper](https://arxiv.org/abs/2608.00139)]
- [2026] **BODIESReg: An Open-Source Pipeline for Registering 3D Body Scans Using Pose-Aligned Initialization** [[paper](https://arxiv.org/abs/2607.15463)]
- [2026] **Contrastive Representation Learning of Longitudinal Disease Trajectories on Temporal Graphs** [[paper](https://arxiv.org/abs/2607.25609)]
- [2026] **Enabling Rapid Calibration of BCI Systems that Detect Movement-Related Cortical Potentials in Children with Cerebral Palsy** [[paper](https://arxiv.org/abs/2607.19417)]
- [2026] **Freezing the Physiological Encoder: Explanation Stability Under Bounded Updates of an ICU Model** [[paper](https://arxiv.org/abs/2607.19020)]
- [2026] **HemoPIC: A Physics-Informed Cerebral Hemodynamics Digital Twin for Brain Perfusion** [[paper](https://arxiv.org/abs/2607.08799)] [[code](https://github.com/jhuldr/HemoPIC)]
- [2026] **KAISEN: Reproducible Subgroup Fairness Auditing for Clinical Risk Models** [[paper](https://arxiv.org/abs/2607.28608)]
- [2026] **Kidney function and kidney failure prediction in a large multiethnic population** [[paper](https://arxiv.org/abs/2607.22504)]
- [2026] **Multimodal Semantic-Aware Contrastive Learning For False Negative Mitigation in 3D Medical Imaging** [[paper](https://arxiv.org/abs/2607.14995)]
- [2026] **Predicting Therapeutic Outcome via Aligning Patient-Specific Knowledge Graph and Gene-Level Perturbation Representations** [[paper](https://arxiv.org/abs/2607.04557)]
- [2026] **Pretreatment MRI reveals a latent, molecular-subtype-independent structural phenotype that organizes treatment trajectories and recurrence risk** [[paper](https://arxiv.org/abs/2607.02768)]
- [2026] **Short-Term Precision and Least Significant Change of 3D-DXA Cortical and Trabecular Proximal Femur Measurements Across Hologic DXA Scanner Models** [[paper](https://arxiv.org/abs/2607.22080)]
- [2026] **SymPerturb converts symptom-network structure into testable intervention priorities** [[paper](https://arxiv.org/abs/2607.28673)]
- [2026] **Triple-Phase Multimodal Knowledge Aggregation Framework for Microbial Keratitis Subtype Diagnosis on Slit-Lamp Photography** [[paper](https://arxiv.org/abs/2607.03740)] [[code](https://github.com/yqwang01/TPMKA)]
- [2026] **A multi-agent system for spine MRI report generation from multi-sequence imaging** [[paper](https://arxiv.org/abs/2606.08897)]
- [2026] **Clinical Reasoning Graphs: Structured Evaluation of LLM Diagnostic Reasoning Reveals Competence Without Consistency** [[paper](https://arxiv.org/abs/2606.29876)]
- [2026] **DentiAsk: A VQA Benchmark for Multimodal Reasoning in Panoramic Dental Radiographs** [[paper](https://arxiv.org/abs/2607.08790)]
- [2026] **Establishing the Minimal Clinically Important Difference (MCID) for Smartphone-Derived Gait Measures in Multiple Sclerosis** [[paper](https://arxiv.org/abs/2606.28449)]
- [2026] **Expert Evaluation of Clinical AI Tools on Real Point-of-Care Clinical Queries** [[paper](https://arxiv.org/abs/2606.28960)]
- [2026] **Federated Survival Analysis in Healthcare: A Multi-Model Evaluation on Cross-Institutional Heterogeneous Breast Cancer Data** [[paper](https://arxiv.org/abs/2606.23871)]
- [2026] **GLACIER: Rethinking Mass Spectrum Prediction as an Object Detection Problem** [[paper](https://arxiv.org/abs/2606.29161)] [[code](https://github.com/coleygroup/ms-pred)]
- [2026] **Iterative AI-guided optimisation of selective triple-drug combinations for breast cancer** [[paper](https://arxiv.org/abs/2606.06562)]
- [2026] **KG-TRACE: A Neuro-Symbolic Framework for Mechanistic Grounding in Antimicrobial Resistance Prediction** [[paper](https://arxiv.org/abs/2606.26179)]
- [2026] **MedRLM: Recursive Multimodal Health Intelligence for Long-Context Clinical Reasoning, Sensor-Guided Screening, Evidence-Grounded Decision Support, and Community-to-Tertiary Referral Optimization** [[paper](https://arxiv.org/abs/2606.20164)]
- [2026] **MetaboNet-Bench: A Multi-modal Benchmark for Glucose Forecasting in Type 1 Diabetes** [[paper](https://arxiv.org/abs/2606.18640)]
- [2026] **Probing, Fusion, and Trustworthiness: A Systematic Evaluation of Foundation Model Representations for Multimodal Cancer Analysis** [[paper](https://arxiv.org/abs/2606.17115)]
- [2026] **pVACtools v6: A comprehensive suite for neoantigen prediction, visualization, and therapy design** [[paper](https://arxiv.org/abs/2606.26659)]
- [2026] **RadSEM: A Finding-by-Finding Metric for Clinical Consistency in Radiology Reports** [[paper](https://arxiv.org/abs/2606.17062)] [[code](https://github.com/jdh-algo/RadSEM)]
- [2026] **SpliceBind: Isoform-Aware Prediction of Binding Pocket Druggability** [[paper](https://arxiv.org/abs/2606.04020)]
- [2026] **TRAPS: Treatment-Assignment Prediction via Pathway-informed Stratification** [[paper](https://arxiv.org/abs/2606.09898)]
- [2026] **A Machine Learning Framework for EEG-Based Prediction of Treatment Efficacy in Chronic Neck Pain** [[paper](https://arxiv.org/abs/2605.16326)]
- [2026] **An Explainable Unsupervised-to-Supervised Machine Learning Framework for Dietary Pattern Discovery Using UK National Dietary Survey Data** [[paper](https://arxiv.org/abs/2605.08242)]
- [2026] **Attention-Based Multimodal Survival Prediction with Cross-Modal Bilinear Fusion** [[paper](https://arxiv.org/abs/2605.13897)] [[code](https://github.com/hassancpu/ChimeraChallenge2025_Task_3)]
- [2026] **Automated Prediction of Postoperative Pancreatic Fistula Using Preoperative Computed Tomography** [[paper](https://arxiv.org/abs/2605.31539)]
- [2026] **BioResearcher: Scenario-Guided Multi-Agent for Translational Medicine** [[paper](https://arxiv.org/abs/2605.05985)]
- [2026] **DXA-Derived Skeletal Phenotypes and Hip Fracture Risk: A Backdoor-Adjusted Causal Analysis** [[paper](https://arxiv.org/abs/2606.02625)]
- [2026] **Estimating marginal association between paired outcomes in clustered data with an application to analyzing caries and periodontal disease data from the National Health and Nutrition Examination Survey** [[paper](https://arxiv.org/abs/2605.16108)]
- [2026] **FairEnc: A Fair Vision-Language Model with Fair Vision and Text Encoders for Glaucoma Detection** [[paper](https://arxiv.org/abs/2605.04882)] [[code](https://github.com/Mohamed-Elhabebe/FairEnc)]
- [2026] **FederatedRSF : Federated Random Survival Forests for Partially Overlapping Medical Data** [[paper](https://arxiv.org/abs/2605.22954)]
- [2026] **Few-Shot Large Language Models for Actionable Triage Categorization of Online Patient Inquiries** [[paper](https://arxiv.org/abs/2605.15680)]
- [2026] **FPLIER: Federated Pathway-Level Information Extractor** [[paper](https://arxiv.org/abs/2605.29587)]
- [2026] **GEESE: Genotype-aware End-to-End Spatio-temporal Embedding for Behavioral Phenotyping** [[paper](https://arxiv.org/abs/2605.24370)]
- [2026] **Learning Normal Representations for Blood Biomarkers** [[paper](https://arxiv.org/abs/2605.18701)]
- [2026] **LiteMedCoT-VL: Parameter-Efficient Adaptation for Medical Visual Question Answering** [[paper](https://arxiv.org/abs/2605.09384)]
- [2026] **Machine-Learning-Enhanced Non-Invasive Testing for MASLD Fibrosis: Shallow-Deep Neural Networks Versus FIB-4, Tabular Foundation Models, and Large Language Models** [[paper](https://arxiv.org/abs/2605.20523)]
- [2026] **Microdroplets Fail to Retain Exhaled Volatile Biomarkers within a Single Breath** [[paper](https://arxiv.org/abs/2605.16356)]
- [2026] **Multimodality Stacking with Blockwise missing values and application to the PIONeeR biomarkers study for prediction of resistance to immunotherapy** [[paper](https://arxiv.org/abs/2605.25050)] [[code](https://github.com/MohamedBoussena/MSB)]
- [2026] **Obesity and Sociodemographic Factors in Luminal Breast Cancer** [[paper](https://arxiv.org/abs/2605.30591)]
- [2026] **Resolving the bias-precision paradox with stochastic causal representation learning for personalized medicine** [[paper](https://arxiv.org/abs/2605.05706)]
- [2026] **SDFStent: Real-time interactive virtual stenting via SDF deformation fields** [[paper](https://arxiv.org/abs/2605.22009)]
- [2026] **The Same Problem by Different Names: Unifying Regression Dilution and Regression to the Mean** [[paper](https://arxiv.org/abs/2605.11197)]
- [2026] **3D-DXA Cortical and Trabecular Parameters: Agreement Between Hologic Densitometers in Clinical Practice** [[paper](https://arxiv.org/abs/2604.17361)]
- [2026] **Early Detection of Alzheimer's Disease Using Explainable Machine Learning on Clinical Biomarkers: A Multi-Class Classification Study Using the Alzheimer's Disease Neuroimaging Initiative (ADNI) Dataset** [[paper](https://arxiv.org/abs/2606.03995)]
- [2026] **Evaluating Intersectional Fairness across Clinical Machine Learning Use Cases using Fairlogue and the All of Us Research Program** [[paper](https://arxiv.org/abs/2604.16450)]
- [2026] **FlatASCEND: Autoregressive Clinical Sequence Generation with Continuous Time Prediction and Association-Based Pharmacological Testing** [[paper](https://arxiv.org/abs/2605.04071)]
- [2026] **Linking spatial biology and clinical histology via Haiku** [[paper](https://arxiv.org/abs/2605.00925)]
- [2026] **Observable Neural ODEs for Identifiable Causal Forecasting in Continuous Time** [[paper](https://arxiv.org/abs/2604.26070)]
- [2026] **scpFormer: A Foundation Model for Unified Representation and Integration of the Single-Cell Proteomics** [[paper](https://arxiv.org/abs/2604.20003)]
- [2026] **The IQ-Motion Confound in Multi-Site Autism fMRI May Be Inflated by Site-Correlated Measurement Uncertainty** [[paper](https://arxiv.org/abs/2604.12294)]
- [2026] **Trustworthy Clinical Decision Support Using Meta-Predicates and Domain-Specific Languages** [[paper](https://arxiv.org/abs/2604.21263)]
- [2026] **From Exposure to Internalization: Dual-Stream Calibration for In-context Clinical Reasoning** [[paper](https://arxiv.org/abs/2604.06262)]
- [2026] **Modeling Patient Care Trajectories with Transformer Hawkes Processes** [[paper](https://arxiv.org/abs/2604.05844)]
- [2026] **Association of Progressive PPFE and Mortality in Lung Cancer Screening Cohorts** [[paper](https://arxiv.org/abs/2603.09531)]
- [2026] **Dictionary-based Pathology Mining with Hard-instance-assisted Classifier Debiasing for Genetic Biomarker Prediction from WSIs** [[paper](https://arxiv.org/abs/2603.26809)] [[code](https://github.com/DeepMed-Lab-ECNU/D2Bio)]
- [2026] **Beyond BMI: Smartphone Body Composition Phenotyping for Cardiometabolic Risk Assessment** [[paper](https://arxiv.org/abs/2603.27017)]
- [2026] **Grounded Multimodal Retrieval-Augmented Drafting of Radiology Impressions Using Case-Based Similarity Search** [[paper](https://arxiv.org/abs/2603.17765)]
- [2026] **Neural Control and Learning of Simulated Hand Movements With an EMG-Based Closed-Loop Interface** [[paper](https://arxiv.org/abs/2603.07364)]
- [2026] **Tabular LLMs for Interpretable Few-Shot Alzheimer's Disease Prediction with Multimodal Biomedical Data** [[paper](https://arxiv.org/abs/2603.17191)] [[code](https://github.com/sophie-kearney/TAP-GPT)]
- [2026] **Cardiovascular-Kidney-Metabolic Health Age Using Wearables and Blood Biomarkers** [[paper](https://arxiv.org/abs/2603.27787)]
- [2026] **Impact of automatic speech recognition quality on Alzheimer's disease detection from spontaneous speech: a reproducible benchmark study with lexical modeling and statistical validation** [[paper](https://arxiv.org/abs/2603.18239)]
- [2026] **Autonomous Agent-Orchestrated Digital Twins (AADT): Leveraging the OpenClaw Framework for State Synchronization in Rare Genetic Disorders** [[paper](https://arxiv.org/abs/2603.27104)]
- [2026] **Sample-Efficient Adaptation of Drug-Response Models to Patient Tumors under Strong Biological Domain Shift** [[paper](https://arxiv.org/abs/2603.16185)]
- [2026] **Tipping the Balance: Impact of Class Imbalance Correction on the Performance of Clinical Risk Prediction Models** [[paper](https://arxiv.org/abs/2603.00208)]
- [2026] **Multimodal Survival Modeling and Fairness-Aware Clinical Machine Learning for 5-Year Breast Cancer Risk Prediction** [[paper](https://arxiv.org/abs/2602.21648)]
- [2026] **Central Dogma Transformer II: An AI Microscope for Understanding Cellular Regulatory Mechanisms** [[paper](https://arxiv.org/abs/2602.08751)] [[code](https://github.com/nobusama/CDT2)] [[project](https://huggingface.co/datasets/nobusama17/CDT2-data)]
- [2026] **The Sim-to-Real Gap in MRS Quantification: A Systematic Deep Learning Validation for GABA** [[paper](https://arxiv.org/abs/2602.20289)]
- [2026] **Free Lunch in Medical Image Foundation Model Pre-training via Randomized Synthesis and Disentanglement** [[paper](https://arxiv.org/abs/2602.12317)]
- [2026] **Beyond P-Values: Importing Quantitative Finance's Risk and Regret Metrics for AI in Learning Health Systems** [[paper](https://arxiv.org/abs/2601.01116)]
- [2026] **Comparative Evaluation of Deep Learning-Based and WHO-Informed Approaches for Sperm Morphology Assessment** [[paper](https://arxiv.org/abs/2601.10070)]
- [2026] **Fed-ComBat: A Generalized Federated Framework for Batch Effect Harmonization in Collaborative Studies** [[paper](https://arxiv.org/abs/2601.14314)]
- [2026] **Machine learning-enhanced non-amnestic Alzheimer's disease diagnosis from MRI and clinical features** [[paper](https://arxiv.org/abs/2601.15530)]
- [2026] **Quantitative cancer-immunity cycle modeling to optimize bevacizumab and atezolizumab combination therapy for advanced renal cell carcinoma** [[paper](https://arxiv.org/abs/2601.17669)]
- [2026] **HyperNetWalk: A Unified Framework for Personalized and Cohort-Level Cancer Driver Gene Identification via Reverse Inference on Layered Signaling-Regulatory Network** [[paper](https://arxiv.org/abs/2601.01337)]
- [2026] **A Joint Survival Modeling and Therapy Knowledge Graph Framework to Characterize Opioid Use Disorder Trajectories** [[paper](https://arxiv.org/abs/2601.13407)]

##### 2025

- [2025] **A Compact, Data-Logging Breath-Gas Analyzer** [[paper](https://arxiv.org/abs/2512.02089)]
- [2025] **easyplater: The easy way to generate microplate designs deconvolved from multivariate clinical data** [[paper](https://arxiv.org/abs/2512.17988)]
- [2025] **Enhancing Clinical Note Generation with ICD-10, Clinical Ontology Knowledge Graphs, and Chain-of-Thought Prompting Using GPT-4** [[paper](https://arxiv.org/abs/2512.05256)]
- [2025] **Foundation Models in Biomedical Imaging: Turning Hype into Reality** [[paper](https://arxiv.org/abs/2512.15808)]
- [2025] **Graph AI generates neurological hypotheses validated in molecular, organoid, and clinical systems** [[paper](https://arxiv.org/abs/2512.13724)]
- [2025] **MCP-AI: Protocol-Driven Intelligence Framework for Autonomous Reasoning in Healthcare** [[paper](https://arxiv.org/abs/2512.05365)]
- [2025] **Vision Foundry: A System for Training Foundational Vision AI Models** [[paper](https://arxiv.org/abs/2512.11837)]
- [2025] **Multiscale Cross-Modal Mapping of Molecular, Pathologic, and Radiologic Phenotypes in Lipid-Deficient Clear Cell Renal CellCarcinoma** [[paper](https://arxiv.org/abs/2512.14750)]
- [2025] **CytoDINO: Risk-Aware and Biologically-Informed Adaptation of DINOv3 for Bone Marrow Cytomorphology** [[paper](https://arxiv.org/abs/2512.17930)]
- [2025] **Riemannian vs. Euclidean Representation of Gait Kinematics: A Comparative Analysis** [[paper](https://arxiv.org/abs/2512.09158)]
- [2025] **EXAONE Path 2.5: Pathology Foundation Model with Multi-Omics Alignment** [[paper](https://arxiv.org/abs/2512.14019)]
- [2025] **An AI Implementation Science Study to Improve Trustworthy Data in a Large Healthcare System** [[paper](https://arxiv.org/abs/2512.03098)]
- [2025] **AnySleep: a channel-agnostic deep learning system for high-resolution sleep staging in multi-center cohorts** [[paper](https://arxiv.org/abs/2512.14461)]
- [2025] **Drug discovery guided by maximum drug likeness** [[paper](https://arxiv.org/abs/2512.21895)]
- [2025] **Brain Networks Flow-Topology via Variance Minimization in the Wasserstein Space** [[paper](https://arxiv.org/abs/2511.12990)]
- [2025] **Clinically-aligned Multi-modal Chest X-ray Classification** [[paper](https://arxiv.org/abs/2511.09581)]
- [2025] **Dual-Pathway Fusion of EHRs and Knowledge Graphs for Predicting Unseen Drug-Drug Interactions** [[paper](https://arxiv.org/abs/2511.06662)]
- [2025] **Enhancing Breast Cancer Prediction with LLM-Inferred Confounders** [[paper](https://arxiv.org/abs/2511.17662)]
- [2025] **Prostate-VarBench: A Benchmark with Interpretable TabNet Framework for Prostate Cancer Variant Classification** [[paper](https://arxiv.org/abs/2511.09576)]
- [2025] **Statistical NLP for Optimization of Clinical Trial Success Prediction in Pharmaceutical R&amp;D** [[paper](https://arxiv.org/abs/2512.00586)]
- [2025] **Disentangling Proxies of Demographic Adjustments in Clinical Equations** [[paper](https://arxiv.org/abs/2512.00905)]
- [2025] **Parallelism in Neurodegenerative Biomarker Tests: Hidden Errors and the Risk of Misconduct** [[paper](https://arxiv.org/abs/2511.19549)]
- [2025] **Disentangling Neurodegeneration with Brain Age Gap Prediction Models: A Graph Signal Processing Perspective** [[paper](https://arxiv.org/abs/2510.12763)]
- [2025] **ECKO: Explainable Clinical Knowledge for Oncology** [[paper](https://arxiv.org/abs/2510.18929)]
- [2025] **Enhancing mortality prediction in cardiac arrest ICU patients through meta-modeling of structured clinical data from MIMIC-IV** [[paper](https://arxiv.org/abs/2510.18103)]
- [2025] **Glaucoma Detection and Structured OCT Report Generation via a Fine-tuned Multimodal Large Language Model** [[paper](https://arxiv.org/abs/2510.02403)]
- [2025] **MIEO: encoding clinical data to enhance cardiovascular event prediction** [[paper](https://arxiv.org/abs/2510.11257)]
- [2025] **Latent Representation Learning from 3D Brain MRI for Interpretable Prediction in Multiple Sclerosis** [[paper](https://arxiv.org/abs/2510.00051)]
- [2025] **ORCA: A Comprehensive AI-Driven Platform for Digital Pathology Analysis and Biomarker Discovery** [[paper](https://arxiv.org/abs/2509.13044)]
- [2025] **Patient-specific Biomolecular Instruction Tuning** [[paper](https://arxiv.org/abs/2509.22853)]
- [2025] **Predicting effect of novel treatments using molecular pathways and real-world data** [[paper](https://arxiv.org/abs/2509.07204)]
- [2025] **Quantitative and Computational Radiobiology for Precision Radiopharmaceutical Therapies** [[paper](https://arxiv.org/abs/2509.17891)]
- [2025] **Integrative Prognostic Modeling of Breast Cancer Survival with Gene Expression and Clinical Data** [[paper](https://arxiv.org/abs/2508.16740)]
- [2025] **OpenAIs HealthBench in Action: Evaluating an LLM-Based Medical Assistant on Realistic Clinical Queries** [[paper](https://arxiv.org/abs/2509.02594)]
- [2025] **Segmenting Thalamic Nuclei: T1 Maps Provide a Reliable and Efficient Solution** [[paper](https://arxiv.org/abs/2508.12508)]
- [2025] **A Metabolic-Imaging Integrated Model for Prognostic Prediction in Colorectal Liver Metastases** [[paper](https://arxiv.org/abs/2507.19734)]
- [2025] **Learning Patient-Specific Spatial Biomarker Dynamics via Operator Learning for Alzheimer's Disease Progression** [[paper](https://arxiv.org/abs/2507.16148)]
- [2025] **Towards Robust Foundation Models for Digital Pathology** [[paper](https://arxiv.org/abs/2507.17845)]
- [2025] **Geometry Reduced Order Modeling (GROM) with application to modeling of glymphatic function** [[paper](https://arxiv.org/abs/2506.09442)]
- [2025] **On Quantum Random Walks in Biomolecular Networks** [[paper](https://arxiv.org/abs/2506.06514)]
- [2025] **Universal Laboratory Model: prognosis of abnormal clinical outcomes based on routine tests** [[paper](https://arxiv.org/abs/2506.15330)]
- [2025] **Physics-Informed Sylvester Normalizing Flows for Bayesian Inference in Magnetic Resonance Spectroscopy** [[paper](https://arxiv.org/abs/2505.03590)]
- [2025] **TrialMatchAI: An End-to-End AI-powered Clinical Trial Recommendation System to Streamline Patient-to-Trial Matching** [[paper](https://arxiv.org/abs/2505.08508)]
- [2025] **Deep Multi-modal Breast Cancer Detection Network** [[paper](https://arxiv.org/abs/2504.16954)]
- [2025] **REMEMBER: Retrieval-based Explainable Multimodal Evidence-guided Modeling for Brain Evaluation and Reasoning in Zero- and Few-shot Neurodegenerative Diagnosis** [[paper](https://arxiv.org/abs/2504.09354)]
- [2025] **An LLM-Powered Clinical Calculator Chatbot Backed by Verifiable Clinical Calculators and their Metadata** [[paper](https://arxiv.org/abs/2503.17550)]
- [2025] **BioSerenity-E1: a self-supervised EEG model for medical applications** [[paper](https://arxiv.org/abs/2503.10362)]
- [2025] **In silico clinical trials in drug development: a systematic review** [[paper](https://arxiv.org/abs/2503.08746)]
- [2025] **Integrating Chain-of-Thought and Retrieval Augmented Generation Enhances Rare Disease Diagnosis from Clinical Notes** [[paper](https://arxiv.org/abs/2503.12286)]
- [2025] **Multimodal AI predicts clinical outcomes of drug combinations from preclinical data** [[paper](https://arxiv.org/abs/2503.02781)]
- [2025] **Multimodal AI-driven Biomarker for Early Detection of Cancer Cachexia** [[paper](https://arxiv.org/abs/2503.06797)]
- [2025] **Subdomains of Post-COVID-Syndrome (PCS) -- A Population-Based Study** [[paper](https://arxiv.org/abs/2503.07283)]
- [2025] **Association of normalization, non-differentially expressed genes and data source with machine learning performance in intra-dataset or cross-dataset modelling of transcriptomic and clinical data** [[paper](https://arxiv.org/abs/2502.18888)]
- [2025] **Deep generative computed perfusion-deficit mapping of ischaemic stroke** [[paper](https://arxiv.org/abs/2502.01334)]
- [2025] **Generalizable Cervical Cancer Screening via Large-scale Pretraining and Test-Time Adaptation** [[paper](https://arxiv.org/abs/2502.09662)]
- [2025] **Towards Precision Oncology: Predicting Mortality and Relapse-Free Survival in Head and Neck Cancer Using Clinical Data** [[paper](https://arxiv.org/abs/2502.11200)]
- [2025] **IRONMAP: Iron Network Mapping and Analysis Protocol for Detecting Over-Time Brain Iron Abnormalities in Neurological Disease** [[paper](https://arxiv.org/abs/2501.17838)]

##### 2024

- [2024] **Machine learning algorithms to predict the risk of rupture of intracranial aneurysms: a systematic review** [[paper](https://arxiv.org/abs/2412.04749)]
- [2024] **A Foundation Model for Wearable Movement Data in Mental Health Research** [[paper](https://arxiv.org/abs/2411.15240)] [[code](https://github.com/njacobsonlab/Pretrained-Actigraphy-Transformer)]
- [2024] **Learning Personalized Treatment Decisions in Precision Medicine: Disentangling Treatment Assignment Bias in Counterfactual Outcome Prediction and Biomarker Identification** [[paper](https://arxiv.org/abs/2410.00509)]
- [2024] **Parsing altered brain connectivity in neurodevelopmental disorders by integrating graph-based normative modeling and deep generative networks** [[paper](https://arxiv.org/abs/2410.11064)]
- [2024] **Seizure freedom after surgical resection of diffusion-weighted MRI abnormalities** [[paper](https://arxiv.org/abs/2410.03548)]
- [2024] **Topological and Graph Theoretical Analysis of Dynamic Functional Connectivity for Autism Spectrum Disorder** [[paper](https://arxiv.org/abs/2410.16874)]
- [2024] **Exploring Neurofunctional Phase Transition Patterns in Autism Spectrum Disorder: A Thermodynamics Parameters Analysis Approach** [[paper](https://arxiv.org/abs/2409.01039)]
- [2024] **GATher: Graph Attention Based Predictions of Gene-Disease Links** [[paper](https://arxiv.org/abs/2409.16327)]
- [2024] **Multimodal Alignment of Histopathological Images Using Cell Segmentation and Point Set Matching for Integrative Cancer Analysis** [[paper](https://arxiv.org/abs/2410.00152)]
- [2024] **A physical perspective on lithium therapy** [[paper](https://arxiv.org/abs/2409.04455)]
- [2024] **Assessing Generalization Capabilities of Malaria Diagnostic Models from Thin Blood Smears** [[paper](https://arxiv.org/abs/2408.08792)]
- [2024] **A review of handcrafted and deep radiomics in neurological diseases: transitioning from oncology to clinical neuroimaging** [[paper](https://arxiv.org/abs/2407.13813)]
- [2024] **Brain states analysis of EEG predicts multiple sclerosis and mirrors disease duration and burden** [[paper](https://arxiv.org/abs/2406.15665)]
- [2024] **Probabilistic Temporal Prediction of Continuous Disease Trajectories and Treatment Effects Using Neural SDEs** [[paper](https://arxiv.org/abs/2406.12807)]
- [2024] **A Dynamical Systems Approach to Predicting Patient Outcome after Cardiac Arrest** [[paper](https://arxiv.org/abs/2405.08827)]
- [2024] **Challenges and opportunities for digital twins in precision medicine: a complex systems perspective** [[paper](https://arxiv.org/abs/2405.09649)]
- [2024] **Combining Radiomics and Machine Learning Approaches for Objective ASD Diagnosis: Verifying White Matter Associations with ASD** [[paper](https://arxiv.org/abs/2405.16248)]
- [2024] **No winners: Performance of lung cancer prediction models depends on screening-detected, incidental, and biopsied pulmonary nodule use cases** [[paper](https://arxiv.org/abs/2405.10993)]
- [2024] **Assessing Engraftment Following Fecal Microbiota Transplant** [[paper](https://arxiv.org/abs/2404.07325)]
- [2024] **Maximally informative feature selection using Information Imbalance: Application to COVID-19 severity prediction** [[paper](https://arxiv.org/abs/2404.14275)]
- [2024] **Unraveling the Autism spectrum heterogeneity: Insights from ABIDE I Database using data/model-driven permutation testing approaches** [[paper](https://arxiv.org/abs/2405.12225)]
- [2024] **Virtual Lung Screening Trial (VLST): An In Silico Study Inspired by the National Lung Screening Trial for Lung Cancer Detection** [[paper](https://arxiv.org/abs/2404.11221)]
- [2024] **Exploring the Generalization of Cancer Clinical Trial Eligibility Classifiers Across Diseases** [[paper](https://arxiv.org/abs/2403.17135)]
- [2024] **Implementation of an AI-based MRD evaluation and prediction model for multiple myeloma** [[paper](https://arxiv.org/abs/2403.00842)]
- [2024] **Personalised Drug Identifier for Cancer Treatment with Transformers using Auxiliary Information** [[paper](https://arxiv.org/abs/2402.10551)]
- [2024] **Towards a Foundation Model for Brain Age Prediction using coVariance Neural Networks** [[paper](https://arxiv.org/abs/2402.07684)]
- [2024] **Clinical Applications of Plantar Pressure Measurement** [[paper](https://arxiv.org/abs/2401.04830)]
- [2024] **Dimensional Neuroimaging Endophenotypes: Neurobiological Representations of Disease Heterogeneity Through Machine Learning** [[paper](https://arxiv.org/abs/2401.09517)]

##### 2023

- [2023] **A graph neural network-based model with Out-of-Distribution Robustness for enhancing Antiretroviral Therapy Outcome Prediction for HIV-1** [[paper](https://arxiv.org/abs/2312.17506)] [[code](https://github.com/federicosiciliano/graph-ood-hiv)]
- [2023] **Artificial Intelligence for Digital and Computational Pathology** [[paper](https://arxiv.org/abs/2401.06148)]
- [2023] **Ruhr Hand Motion Catalog of Human Center-Out Transport Trajectories in 3D Task-Space Captured by a Redundant Measurement System** [[paper](https://arxiv.org/abs/2401.00562)]
- [2023] **Description Generation using Variational Auto-Encoders for precursor microRNA** [[paper](https://arxiv.org/abs/2311.17970)]
- [2023] **Knowledge-Infused Prompting: Assessing and Advancing Clinical Text Data Generation with Large Language Models** [[paper](https://arxiv.org/abs/2311.00287)] [[code](https://github.com/ritaranx/ClinGen)]
- [2023] **Graph Neural Network-based EEG Classification: A Survey** [[paper](https://arxiv.org/abs/2310.02152)]
- [2023] **Personalized identification, prediction, and stimulation of neural oscillations via data-driven models of epileptic network dynamics** [[paper](https://arxiv.org/abs/2310.13480)]
- [2023] **Clinical Trial Recommendations Using Semantics-Based Inductive Inference and Knowledge Graph Embeddings** [[paper](https://arxiv.org/abs/2309.15979)]

##### 2019

- [2019] **Eye Tracking in Autism Spectrum Disorder: A Review** [[paper](https://doi.org/10.1016/j.neubiorev.2018.12.005)]

[⬆ Back to top](#paper-list)

### Human-Computer Interaction

#### Eye Tracking Devices

##### 2026

- [2026] **EV-GazeLock: A User Authentication System Based on Micro Eye Movement with Event Cameras** *ACM Transactions on Sensor Networks* [[paper](https://doi.org/10.1145/3719010)]
- [2026] **Eye - Gaze Controlled Led System** [[paper](https://doi.org/10.1109/icstem68144.2026.11735454)]
- [2026] **Multi-Modal Virtual Assistant for Touchless Human-Computer Interaction Using Gesture, Eye, and Voice Control** *International Conference on Ambient Intelligence, Knowledge Informatics and Industrial Electronics (AIKIIE)* [[paper](https://doi.org/10.1109/aikiie69997.2026.11708066)]
- [2026] **Gaze Tracking- and Facial Movement-Driven Human–Computer Interaction System** *Applied Sciences* [[paper](https://doi.org/10.3390/app16115653)]
- [2026] **EyePilot: A Hybrid Eye and Finger Controlled Cursor System for Hands-Free Human–Computer Interaction** *International Conference on Innovation & Growth in Next-Gen Intelligent Technology & Engineering (IGNITE)* [[paper](https://doi.org/10.1109/ignite69592.2026.11706508)]
- [2026] **BlinkSpeller: Dynamic EAR-Based Eye Blink Morse Code Communication System with Predictive Text and Speech Synthesis** *IJARCCE* [[paper](https://doi.org/10.17148/ijarcce.2026.15673)]
- [2026] **EyeVox: A Secure Multimodal Gaze and Voice-Controlled System for Hands-Free Human–Computer Interaction** *International Journal of Innovative Science and Research Technology (IJISRT)* [[paper](https://doi.org/10.38124/ijisrt/26apr1909)]
- [2026] **A Multimodal Human-Computer Interaction Framework Using Vision Based Eye Tracking, Voice Recognition and Trackball Control** *International Conference on Computational Robotics, Testing and Engineering Evaluation (ICCRTEE)* [[paper](https://doi.org/10.1109/iccrtee68719.2026.11566404)]
- [2026] **Hands Free Computer Control System for Seamless Communication** *Lecture notes in electrical engineering* [[paper](https://doi.org/10.1007/978-3-032-20544-5_37)]
- [2026] **Polarization-Based Eye Tracking with Personalized Siamese Architecture ETRA011** *Proceedings of the ACM on Human-Computer Interaction* [[paper](https://arxiv.org/abs/2603.25889)]
- [2026] **Gaze and Speech in Multimodal Human-Computer Interaction: A Scoping Review** *CHI Conference on Human Factors in Computing Systems* [[paper](https://doi.org/10.1145/3772318.3791662)]
- [2026] **Fusion of Human Gaze and Machine Vision for Predicting Intended Locomotion Using Deep Learning** *International Journal of Engineering Research and Science & Technology* [[paper](https://ijerst.org/index.php/ijerst/article/view/2411)]
- [2026] **Multilingual Text-Based Augmentative Communication Using Eye Tracking and Predictive Language Models** *International Research Journal on Advanced Engineering Hub (IRJAEH)* [[paper](https://doi.org/10.47392/irjaeh.2026.0320)]
- [2026] **Vision Based Cursor Control System** *Journal of Advances in Developmental Research* [[paper](https://doi.org/10.71097/ijaidr.v17.i1.1818)]
- [2026] **A Deep Learning-Driven Real-Time Eye Gesture Recognition Framework for Intelligent Hands- Free Multimedia Control Systems** *Global Journal of Engineering Innovations and Interdisciplinary Research* [[paper](https://doi.org/10.33425/3066-1226.1212)]
- [2026] **Dyslexic Friendly Buddy: An Integrated OCR–TTS–STT and Read-Along System for Accessible Reading Support** *International Scientific Journal of Engineering and Management* [[paper](https://doi.org/10.55041/isjem05722)]
- [2026] **GazeTrack : Preliminary Evaluation of Multimodal Gaze and Gesture Interaction in HCI** *International Research Journal of Modernization in Engineering Technology and Science* [[paper](https://doi.org/10.56726/irjmets89213)]
- [2026] **"Virtual Mouse Using Hand & Eye Gesture and Chatbot"** *International Journal of Scientific Research and Engineering Trends* [[paper](https://doi.org/10.5281/zenodo.18169211)]

##### 2025

- [2025] **Eyes, Voice and Hands: A New Era of Human-Computer Interaction** *International Research Journal of Computer Science* [[paper](https://doi.org/10.26562/irjcs.2025.v1208.05)]
- [2025] **Semantic Highlighting: Using Semantic Context Detection for Visual Guidance in Multimodal Gaze-Keyboard Interaction** *International Journal of Semantic Computing* [[paper](https://doi.org/10.1142/s1793351x25450011)]
- [2025] **Humanizing pulmonary care in the era of acoustic artificial intelligence: toward global health equity** *Frontiers in Medicine* [[paper](https://doi.org/10.3389/fmed.2025.1666820)]
- [2025] **AI Powered Gaze Tracking using Facial Recognition Techniques** *International Conference on Emerging Trends in Engineering and Technology (ICETET)* [[paper](https://doi.org/10.1109/icetetsip64213.2025.11156327)]
- [2025] **Webcam Based Eye Tracking for Hands-Free Navigation** *International Journal for Research in Applied Science and Engineering Technology* [[paper](https://doi.org/10.22214/ijraset.2025.73599)]
- [2025] **Human Computer Interaction Through Eye Ball** *Global Journal of Engineering Innovations and Interdisciplinary Research* [[paper](https://doi.org/10.33425/3066-1226.1138)]
- [2025] **Gaze-Controlled Arabic Virtual Keyboard: Design and Evaluation of a Novel Layout** *Ingénierie des systèmes d information* [[paper](https://doi.org/10.18280/isi.300613)]
- [2025] **Human-Centered Design Framework for Next-Generation AAC Interfaces** *Journal of Intelligent Assistive Communication Technologies* [[paper](https://aasrresearch.com/index.php/jaict/article/view/48)]
- [2025] **Navigating Interfaces: Gaze and Gesture as Multimodal Inputs** *International Conference on Computing for Sustainability and Intelligent Future (COMP-SIF)* [[paper](https://doi.org/10.1109/comp-sif65618.2025.10969887)]
- [2025] **Gaze Driven Pointer Control System Using OpenCv in real time** *International Journal on Science and Technology* [[paper](https://doi.org/10.71097/ijsat.v16.i1.2968)]
- [2025] **Revolutionizing Mouse Cursor Control for Enhanced User Interaction** *International Conference on Visual Analytics and Data Visualization (ICVADV)* [[paper](https://doi.org/10.1109/icvadv63329.2025.10961099)]
- [2025] **Semantic Highlighting: Visual Guidance in Multimodal Gaze-Keyboard-Based Interaction** *IEEE International Conference on Semantic Computing (ICSC)* [[paper](https://doi.org/10.1109/icsc64641.2025.00017)]
- [2025] **DriVQA: A gaze-based dataset for visual question answering in driving scenarios** *Data in Brief* [[paper](https://doi.org/10.1016/j.dib.2025.111367)]
- [2025] **Retraction Notice: Real-Time Interaction in AR/VR Environments: A Deep Learning Approach to Human-Computer Interaction** *International Conference on Advances in Computer Science, Electrical, Electronics, and Communication Technologies (CE2CT)* [[paper](https://doi.org/10.1109/ce2ct64011.2025.11751964)]

##### 2024

- [2024] **Enhancing accessibility and assistance through eye gaze tracking: The I alert approach** *International Journal of Science and Research Archive* [[paper](https://doi.org/10.30574/ijsra.2024.13.2.2625)]
- [2024] **An Exploration of Effects of Dark Mode on University Students: A Human Computer Interface Analysis** *TechRxiv* [[paper](https://doi.org/10.36227/techrxiv.172684041.18809686/v1)]
- [2024] **Real-Time Gaze Tracking via Head-Eye Cues on Head Mounted Devices** *IEEE Transactions on Mobile Computing* [[paper](https://doi.org/10.1109/tmc.2024.3425928)]
- [2024] **Embracing Non-Natural Design in Human-Computer Interaction** *International Conference on Advanced Visual Interfaces (AVI)* [[paper](https://doi.org/10.1145/3656650.3660545)]
- [2024] **EyeGaze Control: Enhancing Mouse Cursor Precision Through Eyeball Movements** *Students Conference on Engineering and Systems* [[paper](https://doi.org/10.1109/sces61914.2024.10652549)]
- [2024] **Eye Tracking-Based Platform for Programming Teaching** *Communications in computer and information science* [[paper](https://doi.org/10.1007/978-3-031-57982-0_13)]
- [2024] **Editorial: Neurocognitive features of human-robot and human-machine interaction** *Frontiers in Psychology* [[paper](https://doi.org/10.3389/fpsyg.2024.1394970)]
- [2024] **Controlling of Cursor movement with Eyeball using Hidden Markov Model** *International Conference for Innovation in Technology (INOCON)* [[paper](https://doi.org/10.1109/inocon60754.2024.10511660)]
- [2024] **I DARE: IULM Dataset of Affective Responses** *Frontiers in Human Neuroscience* [[paper](https://doi.org/10.3389/fnhum.2024.1347327)]

[⬆ Back to top](#paper-list)

#### Calibration Methods

##### 2026

- [2026] **Multimodal Deep Learning for Participatory Public Art Assessment: Integrating Computer Vision and Behavioral Analytics for Community Engagement** *Journal of Visualized Experiments* [[paper](https://doi.org/10.3791/72001)]
- [2026] **Deep Learning Models for Real-Time Human–Computer Interaction Using Multimodal Data** *International Journal of Research and Review in Applied Science Humanities and Technology* [[paper](https://doi.org/10.71143/qyywk291)]
- [2026] **NEXORA: Eye Tracking, Voice Command and Gesture Integration System for Enhanced Human-Computer Interface** *International Conference on Recent Advancement in Electrical, Computer and Communication Technologies (IECCT)* [[paper](https://doi.org/10.1109/iecct68664.2026.11542046)]
- [2026] **Real-Time Human–Computer Interaction Using CNN-Based Gaze Tracking for Hands-Free Control** *International Conference on Image Processing and Robotics (ICIPRoB)* [[paper](https://doi.org/10.1109/iciprob69625.2026.11497785)]
- [2026] **A Data-Driven Narrative Engine for Interactive Art Design: Architecture and Dynamic Content Generation Methods** *Journal of Computational Methods in Sciences and Engineering* [[paper](https://doi.org/10.66113/jcmse.26071)]
- [2026] **Eye Tracking and Gaze Estimation: A Systematic Review of Deep Learning Methods and Educational Applications** *ITEGAM- Journal of Engineering and Technology for Industrial Applications (ITEGAM-JETIA)* [[paper](https://doi.org/10.5935/jetia.v12i60.4438)]

##### 2025

- [2025] **Smart Multimodal Human Computer Interface (HCI) Framework for Dynamic Mode Switching in Users with Complex Motor Impairments** *International Conference on Future Technologies (ICFT)* [[paper](https://doi.org/10.1109/icft66708.2025.11336531)]
- [2025] **Optimizing MobileNetV3 for multimodal eye gaze and emotion recognition via advanced pruning and quantisation techniques** *Scientific Reports* [[paper](https://doi.org/10.1038/s41598-025-19617-z)]
- [2025] **Real-Time Eye-Movement-Based Mouse Cursor Control Using VGG16 with Mouth-Opening Ratio for Click and Scroll Actions** *International Research Journal of Modernization in Engineering Technology and Science* [[paper](https://doi.org/10.56726/irjmets82552)]
- [2025] **Redefining communication in mental healthcare: generative AI for neurodivergent equity and non-verbal autistic inclusion** *Frontiers in Psychiatry* [[paper](https://doi.org/10.3389/fpsyt.2025.1611101)]
- [2025] **Vocal Gaze Mouse Controller** *International Journal of Latest Technology in Engineering Management & Applied Science* [[paper](https://doi.org/10.51583/ijltemas.2025.140600088)]
- [2025] **Modeling and Research of User Gaze Detection Methods in Human-Computer Interaction Systems** *Management Information System and Devises* [[paper](https://doi.org/10.30837/0135-1710.2025.185.023)]
- [2025] **Spatiotemporal fusion of nonverbal voice & eye gaze for human-computer interactions** *OPUS Publication Server of the University of Stuttgart (University of Stuttgart)* [[paper](https://elib.uni-stuttgart.de/handle/11682/17080)]
- [2025] **Adjusting data input speed in a human-computer interface system controlled by eye gaze and electroencephalography data** *Technology and Disability* [[paper](https://doi.org/10.1177/10554181241311684)]
- [2025] **Real-time human–computer interface based on eye gaze estimation from low-quality webcam images: integration of convolutional neural networks, calibration, and transfer learning** *Digital Scholarship in the Humanities* [[paper](https://doi.org/10.1093/llc/fqae088)]
- [2025] **Enhancing Appearance-Based Gaze Estimation Through Attention-Based Convolutional Neural Networks** *International Conference on Agents and Artificial Intelligence (ICAART)* [[paper](https://doi.org/10.5220/0013055500003890)]
- [2025] **Enhancing Eye Ball Tracking System for Enhanced Human Computer Interaction: Deep Learning Base CNN** *International Conference on Research and Development in Information, Communication, and Computing Technologies* [[paper](https://doi.org/10.5220/0013911600004919)]
- [2025] **Toward Human Deictic Gesture Target Estimation** *neural information processing systems* [[paper](https://doi.org/10.52202/085713-5736)]

##### 2024

- [2024] **Controlling Mouse Cursor through Eye Movement** *International Conference on Signal Processing and Advance Research in Computing (SPARC)* [[paper](https://doi.org/10.1109/sparc61891.2024.10828631)]
- [2024] **Is It Possible to Recognize a Speaker Without Listening? Unraveling Conversation Dynamics in Multi-Party Interactions Using Continuous Eye Gaze** *IEEE Robotics and Automation Letters* [[paper](https://doi.org/10.1109/lra.2024.3440844)]
- [2024] **Exploring Attentive User Interface Input via Raspberry Pi, Based on Face Landmark Detection, Eye Open-Closed Detection and Head Movements Detection** *Ingénierie des systèmes d information* [[paper](https://doi.org/10.18280/isi.290410)]
- [2024] **Strategic Analysis of Feature Selection Methods for Enhanced Dental Therapy Recognition in Machine Learning Applications** *Foundation University Journal of Engineering and Applied Sciences* [[paper](https://doi.org/10.33897/fujeas.v4i2.794)]
- [2024] **Eye-Tracking Using Image Processing Techniques and Deep Neural Network** *Tuwhera (Auckland University of Technology)* [[paper](https://hdl.handle.net/10292/18076)]

[⬆ Back to top](#paper-list)

#### Infrared-Based Tracking

##### 2026

- [2026] **Advances and Challenges in Human Emotion Recognition Using Deep Learning** *CRC Press eBooks* [[paper](https://doi.org/10.1201/9781042029907-40)]
- [2026] **Human–Computer Interaction (Hci) in Augmented Reality Environments** *CRC Press eBooks* [[paper](https://doi.org/10.1201/9781003598312-98)]
- [2026] **HAGI++: Head-Assisted Gaze Imputation and Generation** *IEEE Transactions on Visualization and Computer Graphics* [[paper](https://arxiv.org/abs/2511.02468)]
- [2026] **Gaze-Informed Proactive AI Assistance for Children's Picture Exploration** *arXiv* [[paper](https://arxiv.org/abs/2607.00445)]
- [2026] **Research on immersive exhibition design of central plains intangible heritage culture based on multimodal perceptual evaluation** *Systems and Soft Computing* [[paper](https://doi.org/10.1016/j.sasc.2026.200555)]
- [2026] **Editorial: Embodied perspectives on sound and music AI** *Frontiers in Computer Science* [[paper](https://doi.org/10.3389/fcomp.2026.1906653)]
- [2026] **Eyes or Hands?: Evaluating Gaze-Pinch and Touch for Game Interaction on Apple Vision Pro** *IEEE International Conference on Intelligent Reality (ICIR)* [[paper](https://doi.org/10.1109/icir70631.2026.11628254)]
- [2026] **Project SmartAvatar: A Human-Avatar Interface** *ACM International Conference on Interactive Media Experiences* [[paper](https://doi.org/10.1145/3788851.3815043)]
- [2026] **Constructing Machine Learning Features from Eye Movement Metrics: Feature Engineering Techniques for HCI Research** *ACM Symposium on Eye Tracking Research and Applications (ETRA)* [[paper](https://doi.org/10.1145/3797246.3805694)]
- [2026] **A Real-Time System for Gaze Tracking and Emotion Recognition Using MediaPipe and DeepFace** *IGI Global eBooks* [[paper](https://doi.org/10.4018/979-8-2600-1026-6.ch002)]
- [2026] **OpenCV-Enabled Real-Time Object Tracking Robotic Manipulator with Eye-Gaze Control for Assistive Applications** *International Journal of Emerging Research in Science Engineering and Management* [[paper](https://doi.org/10.58482/ijersem.v2i4.15)]
- [2026] **A Promising Movement-Based Prosthesis Control Tested on Valid and Arm-Amputated Participants Using First-Person Teleoperation of Humanoid Robot Reachy** *IEEE Transactions on Medical Robotics and Bionics* [[paper](https://doi.org/10.1109/tmrb.2026.3680980)]
- [2026] **Human-Computer Interaction (HCI): Researching User Interfaces for Augmented Reality (AR) and Virtual Reality (VR) Systems** *International Journal of Science and Research (IJSR)* [[paper](https://doi.org/10.21275/sr26227205047)]
- [2026] **Human-centred AI agents for cognitive and psychological dimensions of human–agent teaming.** *University of Canterbury Research Repository (University of Canterbury)* [[paper](https://hdl.handle.net/10092/110053)]
- [2026] **Advances in deep learning-based eye movement modelling: Multimodal alignment in natural language understanding and cognitive screening** *publish.UP (University of Potsdam)* [[paper](https://publishup.uni-potsdam.de/frontdoor/index/index/docId/70109)]

##### 2025

- [2025] **IMenu: A Smart Table Interface Combining TUIs, Gestures, AR, Eye-Gaze, and Emotion Recognition** *Novel Intelligent and Leading Emerging Sciences Conference (NILES)* [[paper](https://doi.org/10.1109/niles68063.2025.11232066)]
- [2025] **Multimodal Fusion for Enhanced Human–Computer Interaction** *International Global Conference Series on ICT Integration in Technical Education & Smart Society* [[paper](https://doi.org/10.3390/engproc2025107081)]
- [2025] **Analyzing the Impact of Emerging Digital Technologies on the Evolution of Interactive Narrative Structures in Video Games** *مطالعات رسانه‌های نوین* [[paper](https://doaj.org/article/0be48bd86de9499bb958a2606e92f21f)]
- [2025] **What Draws Your Attention First? An Attention Prediction Model Based on Spatial Features in Virtual Reality** *IEEE Transactions on Visualization and Computer Graphics* [[paper](https://doi.org/10.1109/tvcg.2025.3572408)]
- [2025] **Multimodal gaze shift model using vision and auditory information for humanoid robot** *IET conference proceedings.* [[paper](https://doi.org/10.1049/icp.2025.1172)]
- [2025] **GazeLLM: Multimodal LLMs incorporating Human Visual Attention** *Augmented Humans International Conference (AHs)* [[paper](https://arxiv.org/abs/2504.00221)]
- [2025] **Experimental Assessment of Human Input Modalities Under Different XR Tasks for the HoloLens 2** *AUB ScholarWorks (American University of Beirut)* [[paper](https://hdl.handle.net/10938/35053)]
- [2025] **Human activity analysis from exocentric multi-camera surveillance to egocentric vision : tracking, gaze recognition, and anomaly detection (要旨)** *KeiO Associated Repository of Academic Resources (Keio University)* [[paper](https://koara.lib.keio.ac.jp/xoonips/modules/xoonips/detail.php?koara_id=KO50002002-20256674-0002)]
- [2025] **Segmentation Aided Multiclass Classification of Lung Disease in Chest X-ray Images using Graph Neural Networks** *International Conference on Information Networking* [[paper](https://doi.org/10.1109/icoin63865.2025.10992753)]

##### 2024

- [2024] **Virtual Mouse using Hand Gestures-Eye Speech Recognition** *International Conference on Data Intelligence and Cognitive Informatics (ICDICI)* [[paper](https://doi.org/10.1109/icdici62993.2024.10810795)]
- [2024] **A method for extracting corneal reflection images from multiple eye images** *Computers in Biology and Medicine* [[paper](https://doi.org/10.1016/j.compbiomed.2024.108631)]
- [2024] **Mouse Cursor Control with Eye Gestures** *International Conference on Inventive Computation Technologies (ICICT)* [[paper](https://doi.org/10.1109/icict60155.2024.10544549)]
- [2024] **Gaze Tracking with Multi-Modal Neural Network in Desktop Environments Using Generic Web Camera** *International Youth Conference on Radio Electronics, Electrical and Power Engineering (REEPE)* [[paper](https://doi.org/10.1109/reepe60449.2024.10479903)]
- [2024] **A Webcam Artificial Intelligence-Based Gaze-Tracking Algorithm** *International Conference on Software Technologies (ICSOFT)* [[paper](https://dx.doi.org/10.5220/0012759700003753)]

[⬆ Back to top](#paper-list)

#### Gaze Estimation

##### 2026

- [2026] **Gaze Speak: A Multimodal AI-Driven Human-Computer Interaction System Using Eye Gaze and Voice Commands** *Lecture notes in networks and systems* [[paper](https://doi.org/10.1007/978-3-032-19690-3_36)]

##### 2025

- [2025] **Free-Head Gaze Estimation with Deep Learning** *Cognitive Computation* [[paper](https://doi.org/10.1007/s12559-025-10452-y)]

##### 2024

- [2024] **Cognitive Visual Attention in Human-Computer Interaction: An Eye-Gaze Estimation** *SSRN Electronic Journal* [[paper](https://doi.org/10.2139/ssrn.4683083)]

[⬆ Back to top](#paper-list)

#### Medical & Diagnostic

##### 2024

- [2024] **HumanEYEze 2024: Workshop on Eye Tracking for Multimodal Human-Centric Computing** *INTERNATIONAL CONFERENCE ON MULTIMODAL INTERACTION* [[paper](https://doi.org/10.1145/3678957.3688384)]
- [2024] **Multimodal human–computer interaction in interventional radiology and surgery: a systematic literature review** *International Journal of Computer Assisted Radiology and Surgery* [[paper](https://doi.org/10.1007/s11548-024-03263-3)]

[⬆ Back to top](#paper-list)

#### Education & Training

##### 2026

- [2026] **Assessing Evolving and Learning-Based Controllers for Efficient Cursor Control in Human–Computer Interaction** *Lecture notes in computer science* [[paper](https://doi.org/10.1007/978-3-032-23604-3_15)]
- [2026] **Blue Eyes Technology: Bridging the Gap Between Human Emotion and Computational Intelligence** *International Journal of Advanced Research in Science Communication and Technology* [[paper](https://doi.org/10.48175/ijarsct-31360)]

[⬆ Back to top](#paper-list)

#### Gaming & VR

##### 2025

- [2025] **Studying human modality preferences in a human-drone framework for secondary task selection** *Journal on Multimodal User Interfaces* [[paper](https://doi.org/10.1007/s12193-025-00462-3)]

##### 2024

- [2024] **Selection in Stride: Comparing Button- and Head-Based Augmented Reality Interaction During Locomotion** *Communications in computer and information science* [[paper](https://doi.org/10.1007/978-3-031-61950-2_3)]

[⬆ Back to top](#paper-list)

#### Gaze-Based Interfaces

##### 2026

- [2026] **GazeFS: Target-Centered Gaze-Trajectory Forecasting and Stabilization from Gaze-Head History** [[paper](https://arxiv.org/abs/2609.03868)]
- [2026] **EyeSpy: Inferring Eye Gaze via Side-Channel Attacks Against Foveated Rendering** [[paper](https://arxiv.org/abs/2605.27939)]
- [2026] **The People's Gaze: Co-Designing and Refining Gaze Gestures with General Users and Gaze Interaction Experts** [[paper](https://arxiv.org/abs/2603.05513)]

##### 2025

- [2025] **TimeGazer: Temporal Modeling of Predictive Gaze Stabilization for AR Interaction** [[paper](https://arxiv.org/abs/2510.01561)]
- [2025] **Gaze-Hand Steering for Travel and Multitasking in Virtual Environments** [[paper](https://arxiv.org/abs/2504.01906)]
- [2025] **AnimeGaze: Real-Time Mutual Gaze Synthesis for Anime-Style Avatars in Physical Environments via Behind-Display Camera** [[paper](https://arxiv.org/abs/2503.06324)]
- [2025] **Interactions par franchissement grâce a un système de suivi du regard** [[paper](https://arxiv.org/abs/2504.13844)]
- [2025] **The interplay of user preference and precision in different gaze-based interaction methods** [[paper](https://arxiv.org/abs/2501.06073)]

##### 2024

- [2024] **Modeling social interaction dynamics using temporal graph networks** [[paper](https://arxiv.org/abs/2404.06611)]
- [2024] **FocusFlow: 3D Gaze-Depth Interaction in Virtual Reality Leveraging Active Visual Depth Manipulation** [[paper](https://arxiv.org/abs/2401.12872)]

##### 2012

- [2012] **MAGIC: A Gaze-Based Interaction Technique for Large Displays** [[paper](https://doi.org/10.1145/2207676.2208650)]

[⬆ Back to top](#paper-list)

#### Usability Testing

##### 2026

- [2026] **Unlocking with the Heart: Investigating User Perceptions of ECG-Based Biometric Authentication** [[paper](https://arxiv.org/abs/2610.39152)]
- [2026] **Available but Not Usable: Dark Patterns and Interaction Cost in Social Media Privacy and Safety Settings for Teens** [[paper](https://arxiv.org/abs/2609.28672)]
- [2026] **Measuring What Matters: A Quantitative UX Evaluation Framework for AI-Assisted Home Search** [[paper](https://arxiv.org/abs/2606.21663)]
- [2026] **Deceptive Cookies: Consent by Design -- A Mixed Methods Study** [[paper](https://arxiv.org/abs/2605.15056)]
- [2026] **Generative AI in developing User Experience Research Point of View: A NotebookLM case study** [[paper](https://arxiv.org/abs/2605.31125)]
- [2026] **User-Centered Design for Digital Patient-Navigation Tools in Oncology: Scoping Review** [[paper](https://arxiv.org/abs/2608.24887)]
- [2026] **Human-Centered AI for Safe Shuttle Car Routing in Underground Room-and-Pillar Coal Mines Using Graph Neural Networks** [[paper](https://arxiv.org/abs/2606.09841)]
- [2026] **Avenir-UX: Automated UX Evaluation via Simulated Human Web Interaction with GUI Grounding** [[paper](https://arxiv.org/abs/2604.09581)] [[code](https://github.com/Onflow-AI/Avenir-UX)]
- [2026] **From Guidelines to Practice: Evaluating the Reproducibility of Methods in Computational Social Science** [[paper](https://arxiv.org/abs/2602.12747)]
- [2026] **User-Centric Design of UI for Mobile Banking Apps: Improving UI and Features for Better Customer Experience** [[paper](https://arxiv.org/abs/2604.06175)]
- [2026] **Balancing Usability and Compliance in AI Smart Devices: A Privacy-by-Design Audit of Google Home, Alexa, and Siri** [[paper](https://arxiv.org/abs/2601.04403)]
- [2026] **Enhancing Financial Literacy and Management through Goal-Directed Design and Gamification in Personal Finance Application** [[paper](https://arxiv.org/abs/2601.08640)]
- [2026] **UXCascade: Scalable Usability Testing with Simulated User Agents** [[paper](https://arxiv.org/abs/2601.15777)]

##### 2025

- [2025] **Catching UX Flaws in Code: Leveraging LLMs to Identify Usability Flaws at the Development Stage** [[paper](https://arxiv.org/abs/2512.04262)]
- [2025] **Synthetic Cognitive Walkthrough: Aligning Large Language Model Performance with Human Cognitive Walkthrough** [[paper](https://arxiv.org/abs/2512.03568)]
- [2025] **Emotion-Aware Conversational Recommender Systems: a Case Study** [[paper](https://arxiv.org/abs/2511.18548)]
- [2025] **From Framework to Practice: Designing a Real-World Telehealth Application for Palliative Care** [[paper](https://arxiv.org/abs/2512.13693)]
- [2025] **Towards Misinformation Resilience in Pakistan: A Participatory Study with Low-Socioeconomic Status Adults** [[paper](https://arxiv.org/abs/2511.06147)]
- [2025] **Designing and Evaluating an AI-enhanced Immersive Multidisciplinary Simulation (AIMS) for Interprofessional Education** [[paper](https://arxiv.org/abs/2510.08891)]
- [2025] **Symbolically Scaffolded Play: Designing Role-Sensitive Prompts for Generative NPC Dialogue** [[paper](https://arxiv.org/abs/2510.25820)]
- [2025] **Embedding Empathy into Visual Analytics: A Framework for Person-Centred Dementia Care** [[paper](https://arxiv.org/abs/2509.08548)]
- [2025] **GoldMind: A Teacher-Centered Knowledge Management System for Higher Education -- Lessons from Iterative Design** [[paper](https://arxiv.org/abs/2508.04377)]
- [2025] **Understanding Accessibility Needs of Blind Authors on CMS-Based Websites** [[paper](https://arxiv.org/abs/2508.15045)]
- [2025] **An Online A/B Testing Decision Support System for Web Usability Assessment Based on a Linguistic Decision-making Methodology: Case of Study a Virtual Learning Environment** [[paper](https://arxiv.org/abs/2507.12118)]
- [2025] **CO-OPERA: A Human-AI Collaborative Playwriting Tool to Support Creative Storytelling for Interdisciplinary Drama Education** [[paper](https://arxiv.org/abs/2506.00791)] [[code](https://github.com/daisyinb612/CO-OPERA)]
- [2025] **An AI-powered Public Health Automated Kiosk System for Personalized Care: An Experimental Pilot Study** [[paper](https://arxiv.org/abs/2504.13880)]
- [2025] **UXAgent: A System for Simulating Usability Testing of Web Design with LLM Agents** [[paper](https://arxiv.org/abs/2504.09407)]
- [2025] **Assessing AI Explainability: A Usability Study Using a Novel Framework Involving Clinicians** [[paper](https://arxiv.org/abs/2503.16920)]
- [2025] **Coolight: Enhancing Nighttime Safety for Urban Student Commuters** [[paper](https://arxiv.org/abs/2503.20888)]
- [2025] **UXAgent: An LLM Agent-Based Usability Testing Framework for Web Design** [[paper](https://arxiv.org/abs/2502.12561)]

##### 2024

- [2024] **Examining the Use and Impact of an AI Code Assistant on Developer Productivity and Experience in the Enterprise** [[paper](https://arxiv.org/abs/2412.06603)]
- [2024] **Does GenAI Make Usability Testing Obsolete?** [[paper](https://arxiv.org/abs/2411.00634)]
- [2024] **Unimib Assistant: designing a student-friendly RAG-based chatbot for all their needs** [[paper](https://arxiv.org/abs/2411.19554)]
- [2024] **Digital Dotted Lines: Design and Evaluation of a Prototype for Digitally Signing Documents Using Identity Wallets** [[paper](https://arxiv.org/abs/2410.06857)]
- [2024] **Improving Digital Mentorship: Insights and Recommendations from the Re:Coded Community Platform Case Study** [[paper](https://arxiv.org/abs/2410.11912)]
- [2024] **VirtualNexus: Enhancing 360-Degree Video AR/VR Collaboration with Environment Cutouts and Virtual Replicas** [[paper](https://arxiv.org/abs/2408.02914)]
- [2024] **LEXI: Large Language Models Experimentation Interface** [[paper](https://arxiv.org/abs/2407.01488)]
- [2024] **Safe Generative Chats in a WhatsApp Intelligent Tutoring System** [[paper](https://arxiv.org/abs/2407.04915)]
- [2024] **I See You: Teacher Analytics with GPT-4 Vision-Powered Observational Assessment** [[paper](https://arxiv.org/abs/2405.18623)]
- [2024] **AniFrame: A Programming Language for 2D Drawing and Frame-Based Animation** [[paper](https://arxiv.org/abs/2404.10250)] [[code](https://github.com/memgonzales/aniframe-language)]
- [2024] **A critical analysis of cognitive load measurement methods for evaluating the usability of different types of interfaces: guidelines and framework for Human-Computer Interaction** [[paper](https://arxiv.org/abs/2402.11820)]
- [2024] **App Planner: Utilizing Generative AI in K-12 Mobile App Development Education** [[paper](https://arxiv.org/abs/2401.15182)]
- [2024] **Build Your Own Robot Friend: An Open-Source Learning Module for Accessible and Engaging AI Education** [[paper](https://arxiv.org/abs/2402.01647)]
- [2024] **From Cash to Cashless: UPI's Impact on Spending Behavior Among Indian Users and Prototyping Financially Responsible Interfaces** [[paper](https://arxiv.org/abs/2401.09937)]

##### 2023

- [2023] **DLOT: An Open-Source Application to Assist Human Observers** [[paper](https://arxiv.org/abs/2312.16361)]
- [2023] **NavMarkAR: A Landmark-based Augmented Reality (AR) Wayfinding System for Enhancing Spatial Learning of Older Adults** [[paper](https://arxiv.org/abs/2311.12220)]

##### 2005

- [2005] **Eye Gaze Patterns in Web Search: A Study of User Behavior** [[paper](https://doi.org/10.1145/1054972.1054993)]

[⬆ Back to top](#paper-list)

#### Gaze Input Methods

##### 2025

- [2025] **GazeBlend: Exploring Paired Gaze-Based Input Techniques for Navigation and Selection Tasks on Mobile Devices** [[paper](https://arxiv.org/abs/2512.15491)]
- [2025] **Investigating the Effect of Encumbrance on Gaze- and Touch-based Target Acquisition on Handheld Mobile Devices** [[paper](https://arxiv.org/abs/2512.16472)]
- [2025] **Exploring the Feasibility of Gaze-Based Navigation Across Path Types** [[paper](https://arxiv.org/abs/2510.07184)]
- [2025] **FAM-HRI: Foundation-Model Assisted Multi-Modal Human-Robot Interaction Combining Gaze and Speech** [[paper](https://arxiv.org/abs/2503.16492)] [[code](https://github.com/laiyuzhi/FAM-HRI)]
- [2025] **MindEye-OmniAssist: A Gaze-Driven LLM-Enhanced Assistive Robot System for Implicit Intention Recognition and Task Execution** [[paper](https://arxiv.org/abs/2503.13250)]

##### 2024

- [2024] **CasualGaze: Towards Modeling and Recognizing Casual Gaze Behavior for Efficient Gaze-based Object Selection** [[paper](https://arxiv.org/abs/2408.12710)]

##### 2014

- [2014] **The EyeTribe: Low-Cost Eye Tracking for Consumer Applications** [[paper](https://www.theeyetribe.com/)]

[⬆ Back to top](#paper-list)

#### Taxonomy Papers

##### 2024

- [2024] **Semantic distance of icons: Impact on user cognitive performance and a new model for semantic distance classification** *International Journal of Industrial Ergonomics* [[paper](https://doi.org/10.1016/j.ergon.2024.103610)]

[⬆ Back to top](#paper-list)

### VR, AR & XR

#### Calibration Methods

##### 2025

- [2025] **Recent Progress on Eye-Tracking and Gaze Estimation for AR/VR Applications: A Review** *Electronics* [[paper](https://doi.org/10.3390/electronics14173352)]
- [2025] **All But Static: Exploring Dynamic Eye Dominance for Foveated Rendering** *IEEE Conference on Virtual Reality and 3D User Interfaces Abstracts and Workshops (VRW)* [[paper](https://doi.org/10.1109/vrw66409.2025.00087)]

[⬆ Back to top](#paper-list)

#### Eyetracking in VR

##### 2026

- [2026] **A dataset of hand and head kinematics, eye-tracking, and task progress during tea preparation in VR** [[paper](https://arxiv.org/abs/2612.03463)]
- [2026] **EyeDiT: Anatomy-Grounded Multi-Modal Eye Generation and Simulation** [[paper](https://arxiv.org/abs/2611.23670)] [[project](https://lyhan12.github.io/eyedit)]
- [2026] **Ocular Verification for Virtual Reality** [[paper](https://arxiv.org/abs/2607.20790)]
- [2026] **Rotational Motion-Induced Error Compensation for Phase-Shifting Profilometry-Based Eye Reconstruction** [[paper](https://arxiv.org/abs/2607.14876)]
- [2026] **Sign in the Air to Unlock: An Interface for authentication in Virtual and Augmented Reality Powered by Point-Voxel Cross-Attention Network** [[paper](https://arxiv.org/abs/2607.01435)]
- [2026] **Enhancing Eye Movement Biometrics for User Authentication via Continuous Gaze Offset Score Fusion** [[paper](https://arxiv.org/abs/2605.06810)]
- [2026] **Establishing Robust Retinal Eye Tracking: A Weakly Supervised Algorithmic Framework** [[paper](https://arxiv.org/abs/2605.09181)]
- [2026] **GazePrior: Zero-Shot AR/VR Eye Tracking via Learned 3D Gaze Reconstruction** [[paper](https://arxiv.org/abs/2605.22359)]
- [2026] **MM-Conv: A Multimodal Dataset and Benchmark for Context-Aware Grounding in 3D Dialogue** [[paper](https://arxiv.org/abs/2605.21796)]
- [2026] **Talking Together: Synthesizing Co-Located 3D Conversations from Audio** [[paper](https://arxiv.org/abs/2603.08674)]
- [2026] **SARAH: Spatially Aware Real-time Agentic Humans** [[paper](https://arxiv.org/abs/2602.18432)] [[project](https://evonneng.github.io/sarah/)]
- [2026] **Robust Mesh Saliency Ground Truth Acquisition in VR via View Cone Sampling and Manifold Diffusion** [[paper](https://arxiv.org/abs/2601.02721)]

##### 2025

- [2025] **Neuromorphic Eye Tracking for Low-Latency Pupil Detection** [[paper](https://arxiv.org/abs/2512.09969)]
- [2025] **Gaze Beyond the Frame: Forecasting Egocentric 3D Visual Span** [[paper](https://arxiv.org/abs/2511.18470)]
- [2025] **GazeProphetV2: Head-Movement-Based Gaze Prediction Enabling Efficient Foveated Rendering on Mobile VR** [[paper](https://arxiv.org/abs/2511.19988)]
- [2025] **Seeing My Future: Predicting Situated Interaction Behavior in Virtual Reality** [[paper](https://arxiv.org/abs/2510.10742)]
- [2025] **Eye Gaze Tells You Where to Compute: Gaze-Driven Efficient VLMs** [[paper](https://arxiv.org/abs/2509.16476)]
- [2025] **A deep learning approach to track eye movements based on events** [[paper](https://arxiv.org/abs/2508.04827)]
- [2025] **Negative Shanshui: Real-time Interactive Ink Painting Synthesis** [[paper](https://arxiv.org/abs/2508.16612)]
- [2025] **NRXR-ID: Two-Factor Authentication (2FA) in VR Using Near-Range Extended Reality and Smartphones** [[paper](https://arxiv.org/abs/2507.05447)]
- [2025] **Towards user-centered interactive medical image segmentation in VR with an assistive AI agent** [[paper](https://arxiv.org/abs/2505.07214)]
- [2025] **Dual-Path Enhancements in Event-Based Eye Tracking: Augmented Robustness and Adaptive Temporal Modeling** [[paper](https://arxiv.org/abs/2504.09960)]
- [2025] **Digitally Prototype Your Eye Tracker: Simulating Hardware Performance using 3D Synthetic Data** [[paper](https://arxiv.org/abs/2503.16742)]
- [2025] **Exploring Temporal Dynamics in Event-based Eye Tracker** [[paper](https://arxiv.org/abs/2503.23725)] [[code](https://github.com/rhwxmx/TDTracker)]
- [2025] **The Detection of Saccadic Eye Movements and Per-Eye Comparisons using Virtual Reality Eye Tracking Devices** [[paper](https://arxiv.org/abs/2503.08926)]
- [2025] **Towards Consumer-Grade Cybersickness Prediction: Multi-Model Alignment for Real-Time Vision-Only Inference** [[paper](https://arxiv.org/abs/2501.01212)] [[code](https://github.com/U235-Aurora/PTGNN)]

##### 2024

- [2024] **Computer Vision-Driven Gesture Recognition: Toward Natural and Intuitive Human-Computer** [[paper](https://arxiv.org/abs/2412.18321)]
- [2024] **HOT3D: Hand and Object Tracking in 3D from Egocentric Multi-View Videos** [[paper](https://arxiv.org/abs/2411.19167)]
- [2024] **Towards Unsupervised Eye-Region Segmentation for Eye Tracking** [[paper](https://arxiv.org/abs/2410.06131)]
- [2024] **ChildPlay-Hand: A Dataset of Hand Manipulations in the Wild** [[paper](https://arxiv.org/abs/2409.09319)]
- [2024] **Energy-Efficient &amp; Real-Time Computer Vision with Intelligent Skipping via Reconfigurable CMOS Image Sensors** [[paper](https://arxiv.org/abs/2409.17341)]
- [2024] **MM-Conv: A Multi-modal Conversational Dataset for Virtual Humans** [[paper](https://arxiv.org/abs/2410.00253)]
- [2024] **Smartphone-based Eye Tracking System using Edge Intelligence and Model Optimisation** [[paper](https://arxiv.org/abs/2408.12463)]
- [2024] **VRBiom: A New Periocular Dataset for Biometric Applications of HMD** [[paper](https://arxiv.org/abs/2407.02150)]
- [2024] **Introducing HOT3D: An Egocentric Dataset for 3D Hand and Object Tracking** [[paper](https://arxiv.org/abs/2406.09598)] [[project](https://facebookresearch.github.io/hot3d/)]
- [2024] **Co-designing a Sub-millisecond Latency Event-based Eye Tracking System with Submanifold Sparse CNN** [[paper](https://arxiv.org/abs/2404.14279)] [[code](https://github.com/CASR-HKU/ESDA)]
- [2024] **Establishing a Baseline for Gaze-driven Authentication Performance in VR: A Breadth-First Investigation on a Very Large Dataset** [[paper](https://arxiv.org/abs/2404.11798)]
- [2024] **Gaze-guided Hand-Object Interaction Synthesis: Dataset and Method** [[paper](https://arxiv.org/abs/2403.16169)] [[project](https://takiee.github.io/gaze-hoi/)]
- [2024] **Intention Action Anticipation Model with Guide-Feedback Loop Mechanism** [[paper](https://arxiv.org/abs/2403.12450)]
- [2024] **Panonut360: A Head and Eye Tracking Dataset for Panoramic Video** [[paper](https://arxiv.org/abs/2403.17708)] [[project](https://dianvrlab.github.io/Panonut360/)]

##### 2023

- [2023] **GazeMoDiff: Gaze-guided Diffusion Model for Stochastic Human Motion Prediction** [[paper](https://arxiv.org/abs/2312.12090)]
- [2023] **Pose2Gaze: Eye-body Coordination during Daily Activities for Gaze Prediction from Full-body Poses** [[paper](https://arxiv.org/abs/2312.12042)]
- [2023] **Relightable Gaussian Codec Avatars** [[paper](https://arxiv.org/abs/2312.03704)]
- [2023] **VisionaryVR: An Optical Simulation Tool for Evaluating and Optimizing Vision Correction Solutions in Virtual Reality** [[paper](https://arxiv.org/abs/2312.00692)]
- [2023] **Voila-A: Aligning Vision-Language Models with User's Gaze Attention** [[paper](https://arxiv.org/abs/2401.09454)]

##### 2018

- [2018] **The Benefits of Eye Tracking in Virtual Reality** [[paper](https://doi.org/10.1109/VR.2018.8446487)]

[⬆ Back to top](#paper-list)

#### Eyetracking in AR

##### 2026

- [2026] **EgoSurgHands: An Egocentric 3D Hand Pose Dataset &amp; Benchmark for Open Surgery Training** *NeurIPS 2026. Code* [[paper](https://arxiv.org/abs/2611.27101)]
- [2026] **EyeMakeYou: Identity-, Task-, and Subjective-State-Conditioned Diffusion for High-Frequency Gaze Synthesis** [[paper](https://arxiv.org/abs/2609.04501)]
- [2026] **Multi-Camera AR Guidance System for Surgical Instrument Handling and Assembly: Investigating Workload and Efficiency** [[paper](https://arxiv.org/abs/2606.04992)]
- [2026] **EgoTraj: Real-World Egocentric Human Trajectory Dataset for Multimodal Prediction** [[paper](https://arxiv.org/abs/2605.19004)] [[code](https://github.com/yehiahmad/EgoTraj)]
- [2026] **Real Eyes Realize Faster: Gaze Stability and Pupil Novelty for Efficient Egocentric Learning** [[paper](https://arxiv.org/abs/2603.04098)]

##### 2025

- [2025] **StreamGaze: Gaze-Guided Temporal Reasoning and Proactive Understanding in Streaming Videos** [[paper](https://arxiv.org/abs/2512.01707)]
- [2025] **GazeTrack: High-Precision Eye Tracking Based on Regularization and Spatial Computing** [[paper](https://arxiv.org/abs/2511.22607)]
- [2025] **Scene Text Detection and Recognition "in light of" Challenging Environmental Conditions using Aria Glasses Egocentric Vision Cameras** [[paper](https://arxiv.org/abs/2507.16330)] [[code](https://github.com/josepDe/Project_Aria_STR)]
- [2025] **EgoM2P: Egocentric Multimodal Multitask Pretraining** [[paper](https://arxiv.org/abs/2506.07886)] [[project](https://egom2p.github.io/)]

##### 2024

- [2024] **Social EgoMesh Estimation** [[paper](https://arxiv.org/abs/2411.04598)] [[code](https://github.com/L-Scofano/SEEME)]
- [2024] **Pathformer3D: A 3D Scanpath Transformer for 360° Images** [[paper](https://arxiv.org/abs/2407.10563)] [[code](https://github.com/lsztzp/Pathformer3D)]

##### 2023

- [2023] **Teaching Unknown Objects by Leveraging Human Gaze and Augmented Reality in Human-Robot Interaction** [[paper](https://arxiv.org/abs/2312.07638)]

##### 2022

- [2022] **Eye Tracking in Augmented Reality: Challenges and Opportunities** [[paper](https://doi.org/10.1109/ISMAR.2022.00023)]

[⬆ Back to top](#paper-list)

#### Foveated Rendering

##### 2019

- [2019] **Foveated Rendering for Virtual Reality Head-Mounted Displays** [[paper](https://doi.org/10.1109/TVCG.2019.2934646)]

[⬆ Back to top](#paper-list)

#### VR Interaction Techniques

##### 2026

- [2026] **Ropedia W0: Scaling Loco-Manipulation World Models across Embodiments with Human Experience** [[paper](https://arxiv.org/abs/2610.26855)]
- [2026] **PoseRefer: Pathway-Local Parameters for Semantically Grounded Reference Resolution** [[paper](https://arxiv.org/abs/2605.24622)]
- [2026] **HOG-Layout: Hierarchical 3D Scene Generation, Optimization and Editing via Vision-Language Models** [[paper](https://arxiv.org/abs/2604.10772)]

##### 2025

- [2025] **SketchPlay: Intuitive Creation of Physically Realistic VR Content with Gesture-Driven Sketching** [[paper](https://arxiv.org/abs/2512.22016)]
- [2025] **Predicting User Grasp Intentions in Virtual Reality** [[paper](https://arxiv.org/abs/2508.16582)]
- [2025] **ViewCraft3D: High-Fidelity and View-Consistent 3D Vector Graphics Synthesis** [[paper](https://arxiv.org/abs/2505.19492)]
- [2025] **Towards Efficient Real-Time Video Motion Transfer via Generative Time Series Modeling** [[paper](https://arxiv.org/abs/2504.05537)]
- [2025] **mmEgoHand: Egocentric Hand Pose Estimation and Gesture Recognition with Head-mounted Millimeter-wave Radar and IMU** [[paper](https://arxiv.org/abs/2501.13805)] [[code](https://github.com/WhisperYi/mmVR)]

##### 2024

- [2024] **1st Place Solution of Multiview Egocentric Hand Tracking Challenge ECCV2024** *ECCV2024 workshop* [[paper](https://arxiv.org/abs/2409.19362)]
- [2024] **Coral Model Generation from Single Images for Virtual Reality Applications** [[paper](https://arxiv.org/abs/2409.02376)]

##### 2020

- [2020] **Gaze-Based Interaction in Virtual Reality: A Survey** [[paper](https://arxiv.org/abs/2010.12345)]

[⬆ Back to top](#paper-list)

#### VR Eye Tracking Hardware

##### 2026

- [2026] **Image Robotic Auto-photographing System for Remote Visual Train Bogie Inspection: A Multi-Environment Gaze-Speed and 3D Clustering Approach** [[paper](https://arxiv.org/abs/2612.02379)]
- [2026] **VRGaussianAvatar: Integrating 3D Gaussian Avatars into VR** [[paper](https://arxiv.org/abs/2602.01674)]

##### 2025

- [2025] **Audio Driven Real-Time Facial Animation for Social Telepresence** [[paper](https://arxiv.org/abs/2510.01176)]
- [2025] **Geometry-Aware Video Inpainting for Joint Headset Occlusion Removal and Face Reconstruction in Social XR** [[paper](https://arxiv.org/abs/2508.12336)]
- [2025] **Eye-See-You: Reverse Pass-Through VR and Head Avatars** [[paper](https://arxiv.org/abs/2505.18869)]
- [2025] **OcularAge: A Comparative Study of Iris and Periocular Images for Pediatric Age Estimation** [[paper](https://arxiv.org/abs/2505.05374)]

##### 2024

- [2024] **Expression-aware video inpainting for HMD removal in XR applications** [[paper](https://arxiv.org/abs/2401.14136)]

##### 2023

- [2023] **Facial Emotion Recognition in VR Games** [[paper](https://arxiv.org/abs/2312.06925)]
- [2023] **DeepMetricEye: Metric Depth Estimation in Periocular VR Imagery** [[paper](https://arxiv.org/abs/2311.07235)]

##### 2021

- [2021] **Integrated Eye Tracking in VR Head-Mounted Displays: The Varjo XR-1 Case Study** [[paper](https://varjo.com/products/xr-1/)]

[⬆ Back to top](#paper-list)

### Machine Learning & AI

#### Gaze Estimation

##### 2018

- [2018] **Gaze Following in Images** [[paper](https://arxiv.org/abs/1804.06557)]

[⬆ Back to top](#paper-list)

#### Saliency Prediction

##### 2026

- [2026] **Can saliency maps flag chest radiograph classifier errors at a new hospital? An external validation study** [[paper](https://arxiv.org/abs/2611.05011)]
- [2026] **Do Saliency Maps Fail Dense Breasts? A Chance-Normalized, Confounder-Aware Audit of Explanation Fairness in Mammography** [[paper](https://arxiv.org/abs/2611.05909)]
- [2026] **DR-LiteNet: A Lightweight Explainable Hybrid CNN Framework for Imbalanced Diabetic Retinopathy Grading via Adaptive SMOTE Fusion** [[paper](https://arxiv.org/abs/2611.04405)] [[code](https://github.com/Nishi-Kanta-Paul/DR-LiteNet)]
- [2026] **Beyond Real or Fake: A Dual-Channel Authenticity and Reasoning Protocol for Photographic Assessment** *NeurIPS 2026* [[paper](https://arxiv.org/abs/2611.10908)]
- [2026] **FoveaDet: Software-Hardware Co-Design of Foveated CNN-Transformer for Object Detection** [[paper](https://arxiv.org/abs/2611.15579)]
- [2026] **SWAM: Saliency-Weighted Asymmetric Merging for Efficient Vision Transformers** [[paper](https://arxiv.org/abs/2611.18057)]
- [2026] **How Much Does Saliency Accuracy Matter for Saliency-Guided 360-degree Image Compression?** [[paper](https://arxiv.org/abs/2611.21532)]
- [2026] **Region-VAD: Video Anomaly Localization and Detection via Region Selection** [[paper](https://arxiv.org/abs/2611.21132)]
- [2026] **Explaining Without Forgetting: Bridging Off-the-Shelf Detectors with a Multimodal LLM for Explainable Deepfake Detection** [[paper](https://arxiv.org/abs/2611.35875)]
- [2026] **How to Explain your Unexplainable Video Anomaly Detector** [[paper](https://arxiv.org/abs/2611.21131)]
- [2026] **[Re] Boosting the Visual Interpretability of CLIP via Adversarial Fine-Tuning** [[paper](https://arxiv.org/abs/2610.14832)]
- [2026] **A Lightweight Attention-Based CNN with Saliency-Map Interpretability for Skin Cancer Detection** [[paper](https://arxiv.org/abs/2610.37314)]
- [2026] **Assessing Representation Semantics Under Language Pretraining in Fine-Grained Classification** [[paper](https://arxiv.org/abs/2610.28051)]
- [2026] **AVAtt: A Free-Viewing Eye-Tracking Dataset and Benchmark for Visual Attention on Paintings** [[paper](https://arxiv.org/abs/2610.30481)] [[project](https://huggingface.co/datasets/Amine-CV/AVAtt)]
- [2026] **Can We Use Saliency Maps for the Evaluation of Generative Image Models?** [[paper](https://arxiv.org/abs/2610.23411)]
- [2026] **ConEx: Human-Interpretable Saliency Maps via Concept-Aware Attribution** [[paper](https://arxiv.org/abs/2610.04605)]
- [2026] **Explaining Basketball Shot Classifications with Grad-CAM: An Investigation of Shortcut Reliance with Spatiotemporal Correlations** [[paper](https://arxiv.org/abs/2610.33263)]
- [2026] **From Label Priors to Task Evidence: Efficient Long-Video Frame Selection via Bayesian GRPO** [[paper](https://arxiv.org/abs/2610.25418)]
- [2026] **Hierarchical and Query-Aware Visual Token Pruning for High-Resolution LVLMs** [[paper](https://arxiv.org/abs/2610.24102)]
- [2026] **LearnPrunerV2: Learnable Progressive Token Pruning for Vision-Language Models** [[paper](https://arxiv.org/abs/2610.36986)]
- [2026] **Moving Forward with Video Saliency: A New Dataset and Benchmark where Motion Matters** [[paper](https://arxiv.org/abs/2610.03276)] [[project](https://huggingface.co/datasets/bethgelab/video_saliency)]
- [2026] **Semantic Concept Steering Breaks the Explanation Drift Loop in Continual Learning** [[paper](https://arxiv.org/abs/2610.33877)]
- [2026] **Targeted Deep Regression - Initial Applications in Whole-Body Water-Fat MRI in UK Biobank** [[paper](https://arxiv.org/abs/2610.35339)]
- [2026] **TransNSNet: A Transformer-Enhanced Multi-Scale Adversarial Framework for CT-to-PET Image Synthesis** [[paper](https://arxiv.org/abs/2610.23325)]
- [2026] **What Not to Erase: Saliency-Constrained Augmentation for Low-Resource Handwritten Character Recognition** [[paper](https://arxiv.org/abs/2610.27309)]
- [2026] **Amplify What You Gaze At: Target Saliency Boosting in Text-to-Image Generation** [[paper](https://arxiv.org/abs/2609.30733)]
- [2026] **Don't Send What You Don't Need: Question-Guided Token Pruning as a Privacy Defense for Vision-Language Models** [[paper](https://arxiv.org/abs/2609.15671)]
- [2026] **Faithful Faithfulness Evaluations: Challenges &amp; Pitfalls Learned from a Breast MRI Case Study** [[paper](https://arxiv.org/abs/2609.25978)]
- [2026] **GazeFlow: From Human Gaze Behavior to Generative Egocentric Gaze Prediction** *NeurIPS 2026. 25 pages* [[paper](https://arxiv.org/abs/2609.38519)]
- [2026] **OpenSAL360: Open-Source Crowdsourcing Platform for Omnidirectional Video Saliency Collection** [[paper](https://arxiv.org/abs/2609.21480)] [[code](https://github.com/msu-video-group/OpenSAL360)]
- [2026] **OpenVAM: Open-World Visual Attention Modeling with VLMs** [[paper](https://arxiv.org/abs/2609.31364)]
- [2026] **Rank-Consistent Set Reasoning for Co-Salient Object Detection** [[paper](https://arxiv.org/abs/2609.13706)]
- [2026] **Signal or Noise? Auditing Rotation-Induced Saliency Drift in Medical and Aerial Imaging** [[paper](https://arxiv.org/abs/2609.02224)] [[code](https://github.com/Khawaja-Murad/EquiGrad-CAM)]
- [2026] **Compact Feed-Forward 3D Gaussians via Saliency-Guided Primitive Merging** [[paper](https://arxiv.org/abs/2608.10712)]
- [2026] **HiRA-CAM: Preserving Fine-Grained Spatial Relevance in Gradient-Based Visual Explanations** [[paper](https://arxiv.org/abs/2608.19407)]
- [2026] **Learning visual representations for compositional analysis of artworks and photographs** [[paper](https://arxiv.org/abs/2608.06142)]
- [2026] **MIMONet: Multi-scale Input and Multi-scale Output Network for Salient Object Detection** [[paper](https://arxiv.org/abs/2608.25733)]
- [2026] **Pattern over Pixels: Measuring Pattern Completion Bias in Multimodal Code Generation** [[paper](https://arxiv.org/abs/2608.03691)]
- [2026] **Attention-Guided Saliency Maps for Interpreting Visualization Literacy in VLMs** [[paper](https://arxiv.org/abs/2607.16105)]
- [2026] **IPDiff: Diffusion-driven ORSI Salient Object Detection with Information Reconstruction and Multi-Prior Guidance** [[paper](https://arxiv.org/abs/2607.03696)] [[code](https://github.com/MathLee/IPDiff)]
- [2026] **KANEx: Translating Kolmogorov-Arnold Networks' Interpretability to Medical Explainability** [[paper](https://arxiv.org/abs/2607.24730)]
- [2026] **Scene Parameter Saliency via Differentiable Light Transport** [[paper](https://arxiv.org/abs/2607.21562)]
- [2026] **Structured Redundancy Modeling for Efficient Visual Token Pruning in High-Resolution MLLMs** [[paper](https://arxiv.org/abs/2607.23046)]
- [2026] **TDSal: Task-Based Top-Down Saliency Prediction Model** [[paper](https://arxiv.org/abs/2607.09827)]
- [2026] **Visual Saliency Steering Distillation for Multimodal Chain-of-Thought Reasoning** [[paper](https://arxiv.org/abs/2607.22013)] [[code](https://github.com/BGWH123/VSSD)]
- [2026] **Weakly-Supervised RGB-D Salient Object Detection via SAM-driven Pseudo Annotation and State Space Interaction-based Diffusion** [[paper](https://arxiv.org/abs/2607.15041)] [[code](https://github.com/Switch457/WeakS2Diff_SOD)]
- [2026] **What Pixels Are Enough? SEAMS: Sufficiency Saliency via MSE-Preservation Soft-Masks** [[paper](https://arxiv.org/abs/2607.09164)]
- [2026] **Do Foundation Models See Biology? Evaluating Attention Coherence with Spatial Transcriptomics in Glioblastoma** [[paper](https://arxiv.org/abs/2606.04764)]
- [2026] **EIVE: End-to-End Instance-Specific Visual Explanations for Detection Transformers** [[paper](https://arxiv.org/abs/2606.01601)] [[code](https://github.com/xjlDestiny/EIVE.git)]
- [2026] **Enhancing Precision Agriculture with a Hybrid Deep Learning Framework for Multi-Class Plant Disease Classification and Interpretability** [[paper](https://arxiv.org/abs/2606.15282)]
- [2026] **Explainability-Aware Frustum Attack: Exposing Structural Vulnerabilities in LiDAR-Based 3D Object Detectors** [[paper](https://arxiv.org/abs/2606.29963)] [[code](https://github.com/SecMindLab/Saliency_LiDAR)]
- [2026] **Expresso-AI: Explainable Video-Based Deep Learning Models for Depression Diagnosis** [[paper](https://arxiv.org/abs/2606.25606)]
- [2026] **Learning Task-Aware Sampling with Shared Saliency through Density-Equalizing Mappings** [[paper](https://arxiv.org/abs/2606.12869)]
- [2026] **MedDiffuseMix: Preserving Diagnostic Evidence with Saliency-Aware Diffusion Medical Image Data Augmentation** [[paper](https://arxiv.org/abs/2606.28419)]
- [2026] **Programmable Silicon Retina on Pixel Processor Array** [[paper](https://arxiv.org/abs/2606.08370)]
- [2026] **Revealing Mammographic Phenotypes in Deep Learning Breast Cancer Risk Models** [[paper](https://arxiv.org/abs/2606.26431)]
- [2026] **SED:Lightweight Saliency prediction for Event-based data via Distillation** [[paper](https://arxiv.org/abs/2606.14631)]
- [2026] **See &amp; Sniff: Learning Visuo-Olfactory Representations** [[paper](https://arxiv.org/abs/2606.27307)]
- [2026] **STaR-KV: Spatio-Temporal Adaptive Re-weighting for KV Cache Compression in GUI Vision-Language Models** [[paper](https://arxiv.org/abs/2606.01790)] [[code](https://github.com/kawhiiiileo/STaR-KV)]
- [2026] **Tac2Pix: Image-Space Visuo-Tactile Fusion for Dexterous Manipulation** [[paper](https://arxiv.org/abs/2606.08765)]
- [2026] **Turing Patterns for Multimedia: Reaction-Diffusion Multi-Modal Fusion for Language-Guided Video Moment Retrieval** [[paper](https://arxiv.org/abs/2606.01615)]
- [2026] **VLADriveBench: Evaluating CoT-Action Relationship in VLA for Autonomous Driving** [[paper](https://arxiv.org/abs/2606.12706)]
- [2026] **What's Old is New Again: Classical Dimensionality Reduction for Efficient Saliency-Guided Biometric Attack Detection** [[paper](https://arxiv.org/abs/2606.13528)]
- [2026] **AIM: Adversarial Information Masking for Faithfulness Evaluation of Saliency Maps** [[paper](https://arxiv.org/abs/2605.16905)]
- [2026] **Bridging visual saliency and large language models for explainable deep learning in medical imaging** [[paper](https://arxiv.org/abs/2605.06197)]
- [2026] **CROP: Expert-Aligned Image Cropping via Compositional Reasoning and Optimizing Preference** [[paper](https://arxiv.org/abs/2605.12545)]
- [2026] **EditRefiner: A Human-Aligned Agentic Framework for Image Editing Refinement** [[paper](https://arxiv.org/abs/2605.07457)] [[code](https://github.com/IntMeGroup/EditRefiner)]
- [2026] **Evidential Reasoning Advances Interpretable Real-World Disease Screening** [[paper](https://arxiv.org/abs/2605.15171)] [[code](https://github.com/DopamineLcy/EviScreen)]
- [2026] **Explanation-Aware Learning for Enhanced Interpretability in Biomedical Imaging** [[paper](https://arxiv.org/abs/2605.10054)]
- [2026] **Exploring deep learning for Event-Based Saliency Prediction with a Transformer-based model** [[paper](https://arxiv.org/abs/2605.23790)]
- [2026] **Finding the Correct Visual Evidence Without Forgetting: Mitigating Hallucination in LVLMs via Inter-Layer Visual Attention Discrepancy** [[paper](https://arxiv.org/abs/2605.20965)] [[code](https://github.com/ytx-ML/ILVAD)]
- [2026] **Focus-then-Context: Subject-Centric Progressive Visual Token Reduction for Vision-Language Models** [[paper](https://arxiv.org/abs/2605.20950)]
- [2026] **From Local to Global to Mechanistic: An iERF-Centered Unified Framework for Interpreting Vision Models** [[paper](https://arxiv.org/abs/2605.00474)]
- [2026] **Global-Local Feature Decoding with Adapter-Guided SAMv2 for Salient Object Detection** [[paper](https://arxiv.org/abs/2605.02616)]
- [2026] **How Can One Choose the Best CAM-Based Explainability Method for a CNN Model?** [[paper](https://arxiv.org/abs/2605.02007)]
- [2026] **Network Knowledge Prior Guided Learning for Data-Efficient Surface Defect Detection** [[paper](https://arxiv.org/abs/2605.17780)]
- [2026] **Segmentation-Guided Spatial Indexing for Generalizable and Explainable Deepfake Detection** [[paper](https://arxiv.org/abs/2606.00098)]
- [2026] **The Cost of Context: Mitigating Textual Bias in Multimodal Retrieval-Augmented Generation** [[paper](https://arxiv.org/abs/2605.05594)]
- [2026] **Uncertainty Estimation in Instance Segmentation of Affordances via Bayesian Visual Transformers** [[paper](https://arxiv.org/abs/2605.03614)]
- [2026] **ViASNet: A Video Ad Saliency Network for Predicting Dynamic Saliency and Viewer Engagement** [[paper](https://arxiv.org/abs/2605.29302)]
- [2026] **Attention-ResUNet for Automated Fetal Head Segmentation** [[paper](https://arxiv.org/abs/2604.18148)]
- [2026] **BIAS: A Biologically Inspired Algorithm for Video Saliency Detection** [[paper](https://arxiv.org/abs/2604.08858)]
- [2026] **Combating Visual Neglect and Semantic Drift in Large Multimodal Models for Enhanced Cross-Modal Retrieval** [[paper](https://arxiv.org/abs/2604.25273)]
- [2026] **Decoupled Similarity for Task-Aware Token Pruning in Large Vision-Language Models** [[paper](https://arxiv.org/abs/2604.11240)]
- [2026] **Dual-Modal Lung Cancer AI: Interpretable Radiology and Microscopy with Clinical Risk Integration** [[paper](https://arxiv.org/abs/2604.16104)]
- [2026] **From Attenuation to Attention: Variational Information Flow Manipulation for Fine-Grained Visual Perception** [[paper](https://arxiv.org/abs/2604.12508)]
- [2026] **H-Sets: Hessian-Guided Discovery of Set-Level Feature Interactions in Image Classifiers** [[paper](https://arxiv.org/abs/2604.22045)]
- [2026] **LoGo-MR: Screening Breast MRI for Cancer Risk Prediction by Efficient Omni-Slice Modeling** [[paper](https://arxiv.org/abs/2604.11348)]
- [2026] **NTIRE 2026 Challenge on Video Saliency Prediction: Methods and Results** [[paper](https://arxiv.org/abs/2604.14816)] [[code](https://github.com/msu-video-group/NTIRE26_Saliency_Prediction)]
- [2026] **Saliency-R1: Enforcing Interpretable and Faithful Vision-language Reasoning via Saliency-map Alignment Reward** [[paper](https://arxiv.org/abs/2604.04500)]
- [2026] **SaliencyDecor: Enhancing Neural Network Interpretability through Feature Decorrelation** [[paper](https://arxiv.org/abs/2604.25315)]
- [2026] **Seeing Through Touch: Tactile-Driven Visual Localization of Material Regions** [[paper](https://arxiv.org/abs/2604.11579)]
- [2026] **Subjective Portrait Region Cropping in Landscape Videos with Temporal Annotation Smoothing** [[paper](https://arxiv.org/abs/2604.24947)]
- [2026] **ViSAGE @ NTIRE 2026 Challenge on Video Saliency Prediction** [[paper](https://arxiv.org/abs/2604.08613)] [[code](https://github.com/iLearn-Lab/CVPRW26-ViSAGE)]
- [2026] **Generative AI for Video Trailer Synthesis: From Extractive Heuristics to Autoregressive Creativity** *WSDM 2026* [[paper](https://arxiv.org/abs/2604.04953)]
- [2026] **Beyond Scanpaths: Graph-Based Gaze Simulation in Dynamic Scenes** [[paper](https://arxiv.org/abs/2603.28319)]
- [2026] **Interpretable Motion-Attentive Maps: Spatio-Temporally Localizing Concepts in Video Diffusion Transformers** [[paper](https://arxiv.org/abs/2603.02919)]
- [2026] **Training for Trustworthy Saliency Maps: Adversarial Training Meets Feature-Map Smoothing** [[paper](https://arxiv.org/abs/2603.07302)]
- [2026] **Beyond Static Visual Tokens: Structured Sequential Visual Chain-of-Thought Reasoning** [[paper](https://arxiv.org/abs/2603.26737)]
- [2026] **Infinite Gaze Generation for Videos with Autoregressive Diffusion** [[paper](https://arxiv.org/abs/2603.24938)]
- [2026] **ORSIFlow: Saliency-Guided Rectified Flow for Optical Remote Sensing Salient Object Detection** [[paper](https://arxiv.org/abs/2603.28584)]
- [2026] **SkinCLIP-VL: Consistency-Aware Vision-Language Learning for Multimodal Skin Cancer Diagnosis** [[paper](https://arxiv.org/abs/2603.21010)]
- [2026] **HamVision: Hamiltonian Dynamics as Inductive Bias for Medical Image Analysis** [[paper](https://arxiv.org/abs/2603.21377)] [[code](https://github.com/Minds-R-Lab/hamvision)]
- [2026] **Attribution Upsampling should Redistribute, Not Interpolate** [[paper](https://arxiv.org/abs/2603.16067)]
- [2026] **G2HFNet: GeoGran-Aware Hierarchical Feature Fusion Network for Salient Object Detection in Optical Remote Sensing Images** [[paper](https://arxiv.org/abs/2603.12680)]
- [2026] **DD-CAM: Minimal Sufficient Explanations for Vision Models Using Delta Debugging** [[paper](https://arxiv.org/abs/2602.19274)]
- [2026] **Revisiting Salient Object Detection from an Observer-Centric Perspective** [[paper](https://arxiv.org/abs/2602.06369)] [[code](https://github.com/Dustzx/OC_SOD)]
- [2026] **XSPLAIN: XAI-enabling Splat-based Prototype Learning for Attribute-aware INterpretability** [[paper](https://arxiv.org/abs/2602.10239)] [[code](https://github.com/Solvro/ml-splat-xai)]
- [2026] **Convolutions Need Registers Too: HVS-Inspired Dynamic Attention for Video Quality Assessment** [[paper](https://arxiv.org/abs/2601.11045)]
- [2026] **Saliency Driven Imagery Preprocessing for Efficient Compression -- Industrial Paper** [[paper](https://arxiv.org/abs/2601.17555)]
- [2026] **ARMOR: Agentic Reasoning for Methods Orchestration and Reparameterization for Robust Adversarial Attacks** [[paper](https://arxiv.org/abs/2601.18386)]
- [2026] **A Deep Learning Approach for Automated Skin Lesion Diagnosis with Explainable AI** [[paper](https://arxiv.org/abs/2601.00964)]
- [2026] **HyperCOD: The First Challenging Benchmark and Baseline for Hyperspectral Camouflaged Object Detection** [[paper](https://arxiv.org/abs/2601.03736)]
- [2026] **Enhancing Object Detection with Privileged Information: A Model-Agnostic Teacher-Student Approach** [[paper](https://arxiv.org/abs/2601.02016)]

##### 2025

- [2025] **Enhancing Tree Species Classification: Insights from YOLOv8 and Explainable AI Applied to TLS Point Cloud Projections** [[paper](https://arxiv.org/abs/2512.16950)]
- [2025] **FlashVLM: Text-Guided Visual Token Selection for Large Multimodal Models** [[paper](https://arxiv.org/abs/2512.20561)]
- [2025] **Deterministic World Models for Closed-loop Reachability Analysis of End-to-End Vision-based Control** [[paper](https://arxiv.org/abs/2512.08991)]
- [2025] **A CNN-Based Malaria Diagnosis from Blood Cell Images with SHAP and LIME Explainability** [[paper](https://arxiv.org/abs/2512.22205)]
- [2025] **ConceptPose: Training-Free Zero-Shot Object Pose Estimation using Concept Vectors** [[paper](https://arxiv.org/abs/2512.09056)]
- [2025] **Content-Aware Ad Banner Layout Generation with Two-Stage Chain-of-Thought in Vision Language Models** [[paper](https://arxiv.org/abs/2512.12596)]
- [2025] **SALVE: Sparse Autoencoder-Latent Vector Editing for Mechanistic Control of Neural Networks** [[paper](https://arxiv.org/abs/2512.15938)]
- [2025] **Open Ad-hoc Categorization with Contextualized Feature Learning** [[paper](https://arxiv.org/abs/2512.16202)]
- [2025] **Perceptual Region-Driven Infrared-Visible Co-Fusion for Extreme Scene Enhancement** [[paper](https://arxiv.org/abs/2512.06400)]
- [2025] **Explaining Digital Pathology Models via Clustering Activations** [[paper](https://arxiv.org/abs/2511.14558)]
- [2025] **EventSTU: Event-Guided Efficient Spatio-Temporal Understanding for Video Large Language Models** [[paper](https://arxiv.org/abs/2511.18920)]
- [2025] **DSeq-JEPA: Discriminative Sequential Joint-Embedding Predictive Architecture** [[paper](https://arxiv.org/abs/2511.17354)]
- [2025] **AutoFocus-IL: VLM-based Saliency Maps for Data-Efficient Visual Imitation Learning without Extra Human Annotations** [[paper](https://arxiv.org/abs/2511.18617)] [[project](https://AutoFocus-IL.github.io/)]
- [2025] **Caption-Driven Explainability: Probing CNNs for Bias via CLIP** [[paper](https://arxiv.org/abs/2510.22035)] [[code](https://github.com/patch0816/caption-driven-xai)]
- [2025] **Capturing Gaze Shifts for Guidance: Cross-Modal Fusion Enhancement for VLM Hallucination Mitigation** [[paper](https://arxiv.org/abs/2510.22067)]
- [2025] **EEG-Driven Image Reconstruction with Saliency-Guided Diffusion Models** [[paper](https://arxiv.org/abs/2510.26391)]
- [2025] **A Mutual Learning Method for Salient Object Detection with intertwined Multi-Supervision--Revised** [[paper](https://arxiv.org/abs/2509.21363)]
- [2025] **Do Sparse Subnetworks Exhibit Cognitively Aligned Attention? Effects of Pruning on Saliency Map Fidelity, Sparsity, and Concept Coherence** [[paper](https://arxiv.org/abs/2509.21387)]
- [2025] **RAIDX: A Retrieval-Augmented Generation and GRPO Reinforcement Learning Framework for Explainable Deepfake Detection** [[paper](https://arxiv.org/abs/2508.04524)]
- [2025] **Spherical Vision Transformers for Audio-Visual Saliency Prediction in 360-Degree Videos** [[paper](https://arxiv.org/abs/2508.20221)] [[project](https://cyberiada.github.io/SalViT360)]
- [2025] **XAI for Point Cloud Data using Perturbations based on Meaningful Segmentation** [[paper](https://arxiv.org/abs/2507.22020)]
- [2025] **Aggregating Local Saliency Maps for Semi-Global Explainable Image Classification** [[paper](https://arxiv.org/abs/2506.23247)]
- [2025] **Efficient Multi-Crop Saliency Partitioning for Automatic Image Cropping** [[paper](https://arxiv.org/abs/2506.22814)]
- [2025] **Quality Assessment and Distortion-aware Saliency Prediction for AI-Generated Omnidirectional Images** [[paper](https://arxiv.org/abs/2506.21925)] [[code](https://github.com/IntMeGroup/AIGCOIQA)]
- [2025] **Transparency Techniques for Neural Networks trained on Writer Identification and Writer Verification** [[paper](https://arxiv.org/abs/2506.16331)]
- [2025] **Discovering Fine-Grained Visual-Concept Relations by Disentangled Optimal Transport Concept Bottleneck Models** [[paper](https://arxiv.org/abs/2505.07209)]
- [2025] **SOTA: Spike-Navigated Optimal TrAnsport Saliency Region Detection in Composite-bias Videos** [[paper](https://arxiv.org/abs/2505.00394)] [[code](https://github.com/lwxfight/sota)]
- [2025] **Do Segmentation Models Understand Vascular Structure? A Blob-Based XAI Framework** [[paper](https://arxiv.org/abs/2504.11469)]
- [2025] **DTFSal: Audio-Visual Dynamic Token Fusion for Video Saliency Prediction** [[paper](https://arxiv.org/abs/2504.10070)]
- [2025] **LMME3DHF: Benchmarking and Evaluating Multimodal 3D Human Face Generation with LMMs** [[paper](https://arxiv.org/abs/2504.20466)]
- [2025] **Text-Audio-Visual-conditioned Diffusion Model for Video Saliency Prediction** [[paper](https://arxiv.org/abs/2504.14267)]
- [2025] **Uncertainty Guided Refinement for Fine-Grained Salient Object Detection** [[paper](https://arxiv.org/abs/2504.09666)] [[code](https://github.com/I2-Multimedia-Lab/UGRAN)]
- [2025] **A Deep Learning Framework for Visual Attention Prediction and Analysis of News Interfaces** [[paper](https://arxiv.org/abs/2503.17212)]
- [2025] **Attention Hijackers: Detect and Disentangle Attention Hijacking in LVLMs for Hallucination Mitigation** [[paper](https://arxiv.org/abs/2503.08216)]
- [2025] **KVQ: Boosting Video Quality Assessment via Saliency-guided Local Perception** [[paper](https://arxiv.org/abs/2503.10259)] [[code](https://github.com/qyp2000/KVQ)]
- [2025] **ConceptAttention: Diffusion Transformers Learn Highly Interpretable Features** *ICML 2025* [[paper](https://arxiv.org/abs/2502.04320)]
- [2025] **EditIQ: Automated Cinematic Editing of Static Wide-Angle Videos via Dialogue Interpretation and Saliency Cues** [[paper](https://arxiv.org/abs/2502.02172)] [[project](https://editiq-ave.github.io/)]
- [2025] **Minimalistic Video Saliency Prediction via Efficient Decoder &amp; Spatio Temporal Action Cues** [[paper](https://arxiv.org/abs/2502.00397)]
- [2025] **Temporal-consistent CAMs for Weakly Supervised Video Segmentation in Waste Sorting** [[paper](https://arxiv.org/abs/2502.01455)]

##### 2024

- [2024] **A Super-pixel-based Approach to the Stable Interpretation of Neural Networks** [[paper](https://arxiv.org/abs/2412.14509)]
- [2024] **Textured Mesh Saliency: Bridging Geometry and Texture for Human Perception in 3D Graphics** *AAAI 2025* [[paper](https://arxiv.org/abs/2412.08188)]
- [2024] **Correlation of Object Detection Performance with Visual Saliency and Depth Estimation** [[paper](https://arxiv.org/abs/2411.02844)]
- [2024] **Gaussian Smoothing in Saliency Maps: The Stability-Fidelity Trade-Off in Neural Network Interpretability** [[paper](https://arxiv.org/abs/2411.05837)]
- [2024] **Relevance-guided Audio Visual Fusion for Video Saliency Prediction** [[paper](https://arxiv.org/abs/2411.11454)]
- [2024] **Saliency Map-based Image Retrieval using Invariant Krawtchouk Moments** [[paper](https://arxiv.org/abs/2411.08567)]
- [2024] **CNN Explainability with Multivector Tucker Saliency Maps for Self-Supervised Models** [[paper](https://arxiv.org/abs/2410.23072)]
- [2024] **Fool Me Once? Contrasting Textual and Visual Explanations in a Clinical Decision-Support Setting** [[paper](https://arxiv.org/abs/2410.12284)]
- [2024] **AIM 2024 Challenge on Video Saliency Prediction: Methods and Results** [[paper](https://arxiv.org/abs/2409.14827)]
- [2024] **Data Augmentation via Latent Diffusion for Saliency Prediction** *ECCV 2024* [[paper](https://arxiv.org/abs/2409.07307)]
- [2024] **CaRDiff: Video Salient Object Ranking Chain of Thought Reasoning for Saliency Prediction with Diffusion** [[paper](https://arxiv.org/abs/2408.12009)]
- [2024] **How Does Audio Influence Visual Attention in Omnidirectional Videos? Database and Model** [[paper](https://arxiv.org/abs/2408.05411)]
- [2024] **SODAWideNet++: Combining Attention and Convolutions for Salient Object Detection** [[paper](https://arxiv.org/abs/2408.16645)] [[code](https://github.com/VimsLab/SODAWideNetPlusPlus)]
- [2024] **Predicting Visual Attention in Graphic Design Documents** [[paper](https://arxiv.org/abs/2407.02439)]
- [2024] **Quantitative Evaluation of the Saliency Map for Alzheimer's Disease Classifier with Anatomical Segmentation** [[paper](https://arxiv.org/abs/2407.08546)]
- [2024] **SalNAS: Efficient Saliency-prediction Neural Architecture Search with self-knowledge distillation** [[paper](https://arxiv.org/abs/2407.20062)] [[code](https://github.com/chakkritte/SalNAS)]
- [2024] **Towards A Comprehensive Visual Saliency Explanation Framework for AI-based Face Recognition Systems** [[paper](https://arxiv.org/abs/2407.05983)]
- [2024] **Effect of Rotation Angle in Self-Supervised Pre-training is Dataset-Dependent** [[paper](https://arxiv.org/abs/2407.05218)]
- [2024] **Graphical Perception of Saliency-based Model Explanations** [[paper](https://arxiv.org/abs/2406.07702)]
- [2024] **MiSuRe is all you need to explain your image segmentation** [[paper](https://arxiv.org/abs/2406.12173)]
- [2024] **Bridging the Gap Between Saliency Prediction and Image Quality Assessment** [[paper](https://arxiv.org/abs/2405.04997)]
- [2024] **Concept Visualization: Explaining the CLIP Multi-modal Embedding Using WordNet** [[paper](https://arxiv.org/abs/2405.14563)]
- [2024] **DecomCAM: Advancing Beyond Saliency Maps through Decomposition and Integration** [[paper](https://arxiv.org/abs/2405.18882)] [[code](https://github.com/CapricornGuang/DecomCAM)]
- [2024] **Enhancing Saliency Prediction in Monitoring Tasks: The Role of Visual Highlights** [[paper](https://arxiv.org/abs/2405.09695)]
- [2024] **Exploring the Interplay of Interpretability and Robustness in Deep Neural Networks: A Saliency-guided Approach** [[paper](https://arxiv.org/abs/2405.06278)]
- [2024] **Grains of Saliency: Optimizing Saliency-based Training of Biometric Attack Detection Models** [[paper](https://arxiv.org/abs/2405.00650)]
- [2024] **Interpretable Network Visualizations: A Human-in-the-Loop Approach for Post-hoc Explainability of CNN-based Image Classification** [[paper](https://arxiv.org/abs/2405.03301)]
- [2024] **MDS-ViTNet: Improving saliency prediction for Eye-Tracking with Vision Transformer** [[paper](https://arxiv.org/abs/2405.19501)]
- [2024] **Towards Gradient-based Time-Series Explanations through a SpatioTemporal Attention Network** [[paper](https://arxiv.org/abs/2405.17444)]
- [2024] **CA-Stream: Attention-based pooling for interpretable image recognition** [[paper](https://arxiv.org/abs/2404.14996)]
- [2024] **CAM-Based Methods Can See through Walls** [[paper](https://arxiv.org/abs/2404.01964)]
- [2024] **Guided AbsoluteGrad: Magnitude of Gradients Matters to Explanation's Localization and Saliency** [[paper](https://arxiv.org/abs/2404.15564)]
- [2024] **How is Visual Attention Influenced by Text Guidance? Database and Model** [[paper](https://arxiv.org/abs/2404.07537)] [[code](https://github.com/IntMeGroup/TGSal)]
- [2024] **Rethinking Saliency-Guided Weakly-Supervised Semantic Segmentation** [[paper](https://arxiv.org/abs/2404.00918)]
- [2024] **SalFoM: Dynamic Saliency Prediction with Video Foundation Models** [[paper](https://arxiv.org/abs/2404.03097)]
- [2024] **Smooth Deep Saliency** [[paper](https://arxiv.org/abs/2404.02282)]
- [2024] **Structured Gradient-based Interpretations via Norm-Regularized Adversarial Training** *CVPR 2024* [[paper](https://arxiv.org/abs/2404.04647)]
- [2024] **Brand Visibility in Packaging: A Deep Learning Approach for Logo Detection, Saliency-Map Prediction, and Logo Placement Analysis** [[paper](https://arxiv.org/abs/2403.02336)]
- [2024] **DiffGaze: A Diffusion Model for Continuous Gaze Sequence Generation on 360° Images** [[paper](https://arxiv.org/abs/2403.17477)]
- [2024] **DiffSal: Joint Audio and Video Learning for Diffusion Saliency Prediction** [[paper](https://arxiv.org/abs/2403.01226)]
- [2024] **Explainable Face Verification via Feature-Guided Gradient Backpropagation** [[paper](https://arxiv.org/abs/2403.04549)]
- [2024] **Finding Visual Saliency in Continuous Spike Stream** [[paper](https://arxiv.org/abs/2403.06233)] [[code](https://github.com/BIT-Vision/SVS)]
- [2024] **Forward Learning for Gradient-based Black-box Saliency Map Generation** [[paper](https://arxiv.org/abs/2403.15603)]
- [2024] **Learning User Embeddings from Human Gaze for Personalised Saliency Prediction** [[paper](https://arxiv.org/abs/2403.13653)]
- [2024] **Transformer-based Video Saliency Prediction with High Temporal Dimension Decoding** [[paper](https://arxiv.org/abs/2401.07942)]

##### 2023

- [2023] **Audio-visual Saliency for Omnidirectional Videos** [[paper](https://arxiv.org/abs/2311.05190)]
- [2023] **Learning Saliency From Fixations** [[paper](https://arxiv.org/abs/2311.14073)]
- [2023] **SCAAT: Improving Neural Network Interpretability via Saliency Constrained Adaptive Adversarial Training** [[paper](https://arxiv.org/abs/2311.05143)]
- [2023] **VST++: Efficient and Stronger Visual Saliency Transformer** [[paper](https://arxiv.org/abs/2310.11725)]
- [2023] **What Do Deep Saliency Models Learn about Visual Attention?** [[paper](https://arxiv.org/abs/2310.09679)] [[code](https://github.com/szzexpoi/saliency_analysis)]
- [2023] **COSE: A Consistency-Sensitivity Metric for Saliency on Image Classification** [[paper](https://arxiv.org/abs/2309.10989)]
- [2023] **Multi-Scale Estimation for Omni-Directional Saliency Maps Using Learnable Equator Bias** [[paper](https://arxiv.org/abs/2309.08139)]
- [2023] **UniST: Towards Unifying Saliency Transformer for Video Saliency Prediction and Detection** [[paper](https://arxiv.org/abs/2309.08220)]

##### 2017

- [2017] **DeepFix: A Deep Learning Approach to Fixation Prediction** [[paper](https://arxiv.org/abs/1705.09505)]

##### 2015

- [2015] **Saliency Prediction with Deep Convolutional Neural Networks** [[paper](https://arxiv.org/abs/1506.06148)]

[⬆ Back to top](#paper-list)

#### Attention Models

##### 2026

- [2026] **Efficient 3D plant segmentation through multiscale graph learning and optimized geometric processing** [[paper](https://arxiv.org/abs/2611.11007)]
- [2026] **Beyond Endpoints: Bézier Paths for Vision Foundation Model Adaptation** [[paper](https://arxiv.org/abs/2611.17825)] [[project](https://xixiaouab.github.io/Beyond-Endpoints/)]
- [2026] **Cross-Scale Sparse Attention for Referring Segmentation in Remote Sensing** [[paper](https://arxiv.org/abs/2610.33551)]
- [2026] **RLDF: A Region-Level Deepfake Dataset and Benchmark for Partial-Face Manipulation Detection** [[paper](https://arxiv.org/abs/2610.21438)] [[code](https://github.com/RLDF-Dataset/RLDF)]
- [2026] **Toward Reliable Infant Pose Estimation: A Training-Dynamics Approach to Noisy Annotation Detection** [[paper](https://arxiv.org/abs/2610.06423)]
- [2026] **Why Convolution Still Matters: Evaluating Inductive Biases in Cryospheric Image Classification** [[paper](https://arxiv.org/abs/2610.04073)]
- [2026] **A Multimodal Dataset for Survival Prediction in Resected Pancreatic Ductal Adenocarcinoma** [[paper](https://arxiv.org/abs/2609.29726)]
- [2026] **Event-based Selective Attention for Multi-resolution Fast Region of Interest (ROI) Detection** [[paper](https://arxiv.org/abs/2609.17134)]
- [2026] **HiLRP: Toward One Trustworthy Explanation for Vision Transformer: Conservation-Valid Attribution via Attention Primitives** [[paper](https://arxiv.org/abs/2609.01282)]
- [2026] **HyperAMS-Net: Adaptive Multi-Scale Spatial Hypergraph Network for Brain Disorder Classification** [[paper](https://arxiv.org/abs/2609.19755)]
- [2026] **Unraveling the Real Working Mechanism and Inherent Flaws of GAE: A Method for Interpreting Transformer Processes from an Economic Perspective** [[paper](https://arxiv.org/abs/2609.07213)]
- [2026] **Action-grounded tissue affordance enables anticipatory auto-framing that lowers surgeon cognitive workload during laparoscopic surgery** [[paper](https://arxiv.org/abs/2608.02471)]
- [2026] **SwissCrop25: A National Multi-Year Benchmark for Operational Crop Mapping** [[paper](https://arxiv.org/abs/2608.09497)] [[project](https://huggingface.co/datasets/EOA-team/SwissCrop25)]
- [2026] **VideoSEMA: a scalable and efficient Mamba-like attention for video understanding** [[paper](https://arxiv.org/abs/2607.14711)]
- [2026] **X-Lens: Real-Time Metric Depth Estimation with Heterogeneous Cameras** [[paper](https://arxiv.org/abs/2607.12993)]
- [2026] **A^2: Smaller Self-Supervised ViTs Localize Better than Larger Ones** [[paper](https://arxiv.org/abs/2606.03148)]
- [2026] **Attend to Anything: Foundation Model for Unified Human Attention Modeling** [[paper](https://arxiv.org/abs/2606.03540)] [[code](https://github.com/wz-zhao/Attend-to-Anything)]
- [2026] **Cross-Attention Multimodal Learning for Predicting Response to Neoadjuvant Imatinib in Gastrointestinal Stromal Tumors: A Multicenter Retrospective Study** [[paper](https://arxiv.org/abs/2606.25579)]
- [2026] **Fast Human Attention Prediction for Fixation-guided Active Perception in Autonomous Navigation** [[paper](https://arxiv.org/abs/2606.20491)]
- [2026] **The Importance of Phase in Neural Representations: An Internal Oppenheim-Lim Test of Image Classifiers** [[paper](https://arxiv.org/abs/2606.17037)]
- [2026] **Is an Image Also Worth 16x16=256 Superpixels? A Framework for Attentional Image Classification** [[paper](https://arxiv.org/abs/2605.27144)]
- [2026] **TCP-SSM: Efficient Vision State Space Models with Token-Conditioned Poles** [[paper](https://arxiv.org/abs/2605.11563)]
- [2026] **Efficient Video Diffusion Models: Advancements and Challenges** [[paper](https://arxiv.org/abs/2604.15911)]
- [2026] **Gated Condition Injection without Multimodal Attention: Towards Controllable Linear-Attention Transformers** [[paper](https://arxiv.org/abs/2603.27666)]
- [2026] **GLANCE: Gaze-Led Attention Network for Compressed Edge-inference** [[paper](https://arxiv.org/abs/2603.15717)]
- [2026] **Learning Cross-Joint Attention for Generalizable Video-Based Seizure Detection** [[paper](https://arxiv.org/abs/2603.23757)]
- [2026] **Low-Latency Event-Based Object Detection with Spatially-Sparse Linear Attention** [[paper](https://arxiv.org/abs/2603.06228)]
- [2026] **Real-Time Human Frontal View Synthesis from a Single Image** [[paper](https://arxiv.org/abs/2603.15433)]
- [2026] **Reconstruction-Guided Slot Curriculum: Addressing Object Over-Fragmentation in Video Object-Centric Learning** [[paper](https://arxiv.org/abs/2603.22758)]
- [2026] **Fusion Complexity Is Not Fusion Quality: Backbone, Cross View Fusion and Metadata as Separate Factors in Pasture Biomass Regression** [[paper](https://arxiv.org/abs/2603.07819)]
- [2026] **Debiasing Central Fixation Confounds Reveals a Peripheral "Sweet Spot" for Human-like Scanpaths in Hard-Attention Vision** [[paper](https://arxiv.org/abs/2602.14834)]
- [2026] **Interpretable Vision Transformers in Image Classification via SVDA** [[paper](https://arxiv.org/abs/2602.10994)]
- [2026] **TwistNet-2D: Learning Second-Order Channel Interactions via Spiral Twisting for Texture Recognition** [[paper](https://arxiv.org/abs/2602.07262)]
- [2026] **DALD-PCAC: Density-Adaptive Learning Descriptor for Point Cloud Lossless Attribute Compression** [[paper](https://arxiv.org/abs/2601.12261)] [[code](https://github.com/zb12138/DALD_PCAC)]
- [2026] **ObjectVisA-120: Object-based Visual Attention Prediction in Interactive Street-crossing Environments** [[paper](https://arxiv.org/abs/2601.13218)]
- [2026] **Organ-Aware Attention Improves CT Triage and Classification** [[paper](https://arxiv.org/abs/2601.13385)] [[code](https://github.com/lavsendahal/oracle-ct)]
- [2026] **SoLA-Vision: Fine-grained Layer-wise Linear Softmax Hybrid Attention** [[paper](https://arxiv.org/abs/2601.11164)]

##### 2025

- [2025] **A Graph Attention Network-Based Framework for Reconstructing Missing LiDAR Beams** [[paper](https://arxiv.org/abs/2512.12410)]
- [2025] **From Attention to Frequency: Integration of Vision Transformer and FFT-ReLU for Enhanced Image Deblurring** [[paper](https://arxiv.org/abs/2511.10806)]
- [2025] **FSDAM: Few-Shot Driving Attention Modeling via Vision-Language Coupling** [[paper](https://arxiv.org/abs/2511.12708)]
- [2025] **Cross-Layer Feature Self-Attention Module for Multi-Scale Object Detection** [[paper](https://arxiv.org/abs/2510.14726)]
- [2025] **Exploring Object-Aware Attention Guided Frame Association for RGB-D SLAM** [[paper](https://arxiv.org/abs/2510.26131)]
- [2025] **Foraging with the Eyes: Dynamics in Human Visual Gaze and Deep Predictive Modeling** [[paper](https://arxiv.org/abs/2510.09299)]
- [2025] **GraphTARIF: Linear Graph Transformer with Augmented Rank and Improved Focus** [[paper](https://arxiv.org/abs/2510.10631)]
- [2025] **ContextFusion and Bootstrap: An Effective Approach to Improve Slot Attention-Based Object-Centric Learning** [[paper](https://arxiv.org/abs/2509.02032)]
- [2025] **Research on Expressway Congestion Warning Technology Based on YOLOv11-DIoU and GRU-Attention** [[paper](https://arxiv.org/abs/2509.13361)]
- [2025] **STA-Net: A Decoupled Shape and Texture Attention Network for Lightweight Plant Disease Classification** [[paper](https://arxiv.org/abs/2509.03754)] [[code](https://github.com/RzMY/STA-Net)]
- [2025] **A Semantic Segmentation Algorithm for Pleural Effusion Based on DBIF-AUNet** [[paper](https://arxiv.org/abs/2508.06191)]
- [2025] **BeatFormer: Efficient motion-robust remote heart rate estimation through unsupervised spectral zoomed attention filters** [[paper](https://arxiv.org/abs/2507.14885)]
- [2025] **Gated Recursive Fusion: A Stateful Approach to Scalable Multimodal Transformers** [[paper](https://arxiv.org/abs/2507.02985)]
- [2025] **Human Scanpath Prediction in Target-Present Visual Search with Semantic-Foveal Bayesian Attention** [[paper](https://arxiv.org/abs/2507.18503)]
- [2025] **Modality Agnostic Efficient Long Range Encoder** [[paper](https://arxiv.org/abs/2507.19409)]
- [2025] **RollingQ: Reviving the Cooperation Dynamics in Multimodal Transformer** [[paper](https://arxiv.org/abs/2506.11465)] [[code](https://github.com/GeWu-Lab/RollingQ_ICML2025)]
- [2025] **Unified Attention Modeling for Efficient Free-Viewing and Visual Search via Shared Representations** [[paper](https://arxiv.org/abs/2506.02764)]
- [2025] **Emergence of Fixational and Saccadic Movements in a Multi-Level Recurrent Attention Model for Vision** [[paper](https://arxiv.org/abs/2505.13191)]
- [2025] **InstanceBEV: Unifying Instance and BEV Representation for 3D Panoptic Segmentation** [[paper](https://arxiv.org/abs/2505.13817)]
- [2025] **Automatic Detection of Intro and Credits in Video using CLIP and Multihead Attention** [[paper](https://arxiv.org/abs/2504.09738)]
- [2025] **Hierarchical Attention Networks for Lossless Point Cloud Attribute Compression** [[paper](https://arxiv.org/abs/2504.00481)]
- [2025] **Imitating Radiological Scrolling: A Global-Local Attention Model for 3D Chest CT Volumes Multi-Label Anomaly Classification** [[paper](https://arxiv.org/abs/2503.20652)]
- [2025] **FwNet-ECA: A Classification Model Enhancing Window Attention with Global Receptive Fields via Fourier Filtering Operations** [[paper](https://arxiv.org/abs/2502.18094)] [[code](https://github.com/qingxiaoli/FwNet-ECA)]
- [2025] **L2GNet: Optimal Local-to-Global Representation of Anatomical Structures for Generalized Medical Image Segmentation** [[paper](https://arxiv.org/abs/2502.05229)]
- [2025] **Linear Attention Modeling for Learned Image Compression** [[paper](https://arxiv.org/abs/2502.05741)] [[code](https://github.com/sjtu-medialab/RwkvCompress)]
- [2025] **MambaFlow: A Novel and Flow-guided State Space Model for Scene Flow Estimation** [[paper](https://arxiv.org/abs/2502.16907)] [[code](https://github.com/SCNU-RISLAB/MambaFlow)]
- [2025] **Pushing the Boundaries of State Space Models for Image and Video Generation** [[paper](https://arxiv.org/abs/2502.00972)]
- [2025] **Spatio-Temporal Progressive Attention Model for EEG Classification in Rapid Serial Visual Presentation Task** [[paper](https://arxiv.org/abs/2502.00730)]
- [2025] **Motion-enhanced Cardiac Anatomy Segmentation via an Insertable Temporal Attention Module** [[paper](https://arxiv.org/abs/2501.14929)]
- [2025] **Multiscaled Multi-Head Attention-based Video Transformer Network for Hand Gesture Recognition** [[paper](https://arxiv.org/abs/2501.00935)]
- [2025] **Parallel Sequence Modeling via Generalized Spatial Propagation Network** [[paper](https://arxiv.org/abs/2501.12381)]

##### 2024

- [2024] **Learning Self-Supervised Audio-Visual Representations for Sound Recommendations** [[paper](https://arxiv.org/abs/2412.07406)]
- [2024] **CARE Transformer: Mobile-Friendly Linear Visual Transformer via Decoupled Dual Interaction** [[paper](https://arxiv.org/abs/2411.16170)] [[code](https://github.com/zhouyuan888888/CARE-Transformer)]
- [2024] **BA-Net: Bridge Attention in Deep Neural Networks** [[paper](https://arxiv.org/abs/2410.07860)]
- [2024] **EchoPrime: A Multi-Video View-Informed Vision-Language Model for Comprehensive Echocardiography Interpretation** [[paper](https://arxiv.org/abs/2410.09704)]
- [2024] **Hybrid Transformer for Early Alzheimer's Detection: Integration of Handwriting-Based 2D Images and 1D Signal Features** [[paper](https://arxiv.org/abs/2410.10547)]
- [2024] **MoH: Multi-Head Attention as Mixture-of-Head Attention** [[paper](https://arxiv.org/abs/2410.11842)]
- [2024] **Precipitation Nowcasting Using Diffusion Transformer with Causal Attention** [[paper](https://arxiv.org/abs/2410.13314)]
- [2024] **Y-CA-Net: A Convolutional Attention Based Network for Volumetric Medical Image Segmentation** [[paper](https://arxiv.org/abs/2410.01003)]
- [2024] **YOLO-ELA: Efficient Local Attention Modeling for High-Performance Real-Time Insulator Defect Detection** [[paper](https://arxiv.org/abs/2410.11727)]
- [2024] **Hybrid-Segmentor: A Hybrid Approach to Automated Fine-Grained Crack Segmentation in Civil Infrastructure** [[paper](https://arxiv.org/abs/2409.02866)]
- [2024] **Caption-Driven Explorations: Aligning Image and Text Embeddings through Human-Inspired Foveated Vision** [[paper](https://arxiv.org/abs/2408.09948)]
- [2024] **Cross-modulated Attention Transformer for RGBT Tracking** [[paper](https://arxiv.org/abs/2408.02222)]
- [2024] **Segmentation of Mental Foramen in Orthopantomographs: A Deep Learning Approach** [[paper](https://arxiv.org/abs/2408.04763)]
- [2024] **CarFormer: Self-Driving with Learned Object-Centric Representations** [[paper](https://arxiv.org/abs/2407.15843)] [[project](https://kuis-ai.github.io/CarFormer/)]
- [2024] **Cross-Slice Attention and Evidential Critical Loss for Uncertainty-Aware Prostate Cancer Detection** [[paper](https://arxiv.org/abs/2407.01146)] [[code](https://github.com/aL3x-O-o-Hung/GLCSA_ECLoss)]
- [2024] **DVPE: Divided View Position Embedding for Multi-View 3D Object Detection** [[paper](https://arxiv.org/abs/2407.16955)] [[code](https://github.com/dop0/DVPE)]
- [2024] **GLASS: Guided Latent Slot Diffusion for Object-Centric Learning** [[paper](https://arxiv.org/abs/2407.17929)]
- [2024] **Learning Positional Attention for Sequential Recommendation** [[paper](https://arxiv.org/abs/2407.02793)] [[code](https://github.com/NetEase-Media/FPARec)]
- [2024] **CAMS: Convolution and Attention-Free Mamba-based Cardiac Image Segmentation** [[paper](https://arxiv.org/abs/2406.05786)] [[code](https://github.com/kabbas570/CAMS-Net)]
- [2024] **Labeling Comic Mischief Content in Online Videos with a Multimodal Hierarchical-Cross-Attention Model** [[paper](https://arxiv.org/abs/2406.07841)]
- [2024] **Mamba or RWKV: Exploring High-Quality and High-Efficiency Segment Anything Model** [[paper](https://arxiv.org/abs/2406.19369)]
- [2024] **Reproducibility Study on Adversarial Attacks Against Robust Transformer Trackers** [[paper](https://arxiv.org/abs/2406.01765)] [[code](https://github.com/fatemehN/ReproducibilityStudy)]
- [2024] **SUM: Saliency Unification through Mamba for Visual Attention Modeling** [[paper](https://arxiv.org/abs/2406.17815)]
- [2024] **Vision Model Pre-training on Interleaved Image-Text Data via Latent Compression Learning** [[paper](https://arxiv.org/abs/2406.07543)] [[code](https://github.com/OpenGVLab/LCL)]
- [2024] **A Semantic and Motion-Aware Spatiotemporal Transformer Network for Action Detection** [[paper](https://arxiv.org/abs/2405.08204)]
- [2024] **Beyond Isolated Frames: Enhancing Sensor-Based Human Activity Recognition through Intra- and Inter-Frame Attention** [[paper](https://arxiv.org/abs/2405.19349)]
- [2024] **Learning from Observer Gaze:Zero-Shot Attention Prediction Oriented by Human-Object Interaction Recognition** [[paper](https://arxiv.org/abs/2405.09931)]
- [2024] **Beyond Average: Individualized Visual Scanpath Prediction** *CVPR2024* [[paper](https://arxiv.org/abs/2404.12235)]
- [2024] **Cross-modal Diffusion Modelling for Super-resolved Spatial Transcriptomics** [[paper](https://arxiv.org/abs/2404.12973)]
- [2024] **Exploring Diverse Methods in Visual Question Answering** [[paper](https://arxiv.org/abs/2404.13565)]
- [2024] **S2RC-GCN: A Spatial-Spectral Reliable Contrastive Graph Convolutional Network for Complex Land Cover Classification Using Hyperspectral Images** [[paper](https://arxiv.org/abs/2404.00964)]
- [2024] **State Space Model for New-Generation Network Alternative to Transformers: A Survey** [[paper](https://arxiv.org/abs/2404.09516)] [[code](https://github.com/Event-AHU/Mamba_State_Space_Model_Paper_List)]
- [2024] **Training Transformer Models by Wavelet Losses Improves Quantitative and Visual Performance in Single Image Super-Resolution** [[paper](https://arxiv.org/abs/2404.11273)]
- [2024] **3D Hand Reconstruction via Aggregating Intra and Inter Graphs Guided by Prior Knowledge for Hand-Object Interaction Scenario** [[paper](https://arxiv.org/abs/2403.01733)]
- [2024] **Audio-Visual Person Verification based on Recursive Fusion of Joint Cross-Attention** [[paper](https://arxiv.org/abs/2403.04654)]
- [2024] **GCAM: Gaussian and causal-attention model of food fine-grained recognition** [[paper](https://arxiv.org/abs/2403.12109)]
- [2024] **Integrative Graph-Transformer Framework for Histopathology Whole Slide Image Representation and Classification** [[paper](https://arxiv.org/abs/2403.18134)]
- [2024] **Comparison of Conventional Hybrid and CTC/Attention Decoders for Continuous Visual Speech Recognition** [[paper](https://arxiv.org/abs/2402.13004)]
- [2024] **Trends, Applications, and Challenges in Human Attention Modelling** *IJCAI 2024 Survey Track* [[paper](https://arxiv.org/abs/2402.18673)] [[code](https://github.com/aimagelab/awesome-human-visual-attention)]

##### 2023

- [2023] **A Survey on Super Resolution for video Enhancement Using GAN** [[paper](https://arxiv.org/abs/2312.16471)]
- [2023] **Attention Deficit is Ordered! Fooling Deformable Vision Transformers with Collaborative Adversarial Patches** [[paper](https://arxiv.org/abs/2311.12914)]
- [2023] **CLiSA: A Hierarchical Hybrid Transformer Model using Orthogonal Cross Attention for Satellite Image Cloud Segmentation** [[paper](https://arxiv.org/abs/2311.17475)]
- [2023] **A Comparative Study of Pre-trained CNNs and GRU-Based Attention for Image Caption Generation** [[paper](https://arxiv.org/abs/2310.07252)]
- [2023] **Plug n' Play: Channel Shuffle Module for Enhancing Tiny Vision Transformers** [[paper](https://arxiv.org/abs/2310.05642)]

[⬆ Back to top](#paper-list)

#### Transformer-Based Models

##### 2026

- [2026] **Beyond Quadratic Attention: Separable Gaussian Operators for ODE Vision Transformers** [[paper](https://arxiv.org/abs/2611.08236)]
- [2026] **Higher Order Component Attribution via Learned Surrogates in High Energy Physics** [[paper](https://arxiv.org/abs/2611.08656)]
- [2026] **A Geometric Theory for Nonequilibrium Transformer Dynamics** [[paper](https://arxiv.org/abs/2611.10691)]
- [2026] **A Geometric Invariant of Attention Predicts Head Specialization from Weights Alone** [[paper](https://arxiv.org/abs/2611.12206)] [[code](https://github.com/MPedraBento/rho-invariant)]
- [2026] **An Adaptive, Context-Aware, and Stacked Attention Network-Based Recommendation System to Capture Users' Temporal Preference** [[paper](https://arxiv.org/abs/2611.11278)]
- [2026] **Pattern-Based Matrix Analysis Under Permutations** *NeurIPS 2026* [[paper](https://arxiv.org/abs/2611.17674)]
- [2026] **Towards Multiscale Molecular Representation Learning through Geometry-Based Fragmentation for Polymer Property Prediction** [[paper](https://arxiv.org/abs/2611.07998)]
- [2026] **Time Flies When You Parallelise: Pareto-efficient Time Series Foundation Models with Linear Recurrences** [[paper](https://arxiv.org/abs/2611.16934)]
- [2026] **In-context learning of solution to simple linear regression task using transformer with masked linear self-attention** [[paper](https://arxiv.org/abs/2611.02817)]
- [2026] **Spectral Degeneration of Self-Attention under Isotropic Score Geometry** [[paper](https://arxiv.org/abs/2611.02778)]
- [2026] **Interpretable Context-Aware Multi-Label Retinal Classification with Dual-Hub Heterogeneous Graph Neural Network** [[paper](https://arxiv.org/abs/2611.09309)] [[code](https://github.com/proshanto-c/ca-mlc-refactor)]
- [2026] **Stylization as Geodesic Navigation on Diffusion Manifolds** [[paper](https://arxiv.org/abs/2611.14097)]
- [2026] **Uncertainty-Aware Joint Generative Modeling of Fault Event Sequences and Sensor Time Series in Solar PV Plants** [[paper](https://arxiv.org/abs/2611.01425)]
- [2026] **CaRe-KT: Continuity-Aware Retrieval-Augmented Reasoning for Knowledge Tracing** [[paper](https://arxiv.org/abs/2611.03744)]
- [2026] **Exploring the Privacy--Size Tradeoff for Differentially Private Self-Attentive Variational Autoencoders** [[paper](https://arxiv.org/abs/2611.05582)]
- [2026] **ScaleBrain: A Scale-Consistent Framework for EEG Foundation Models** [[paper](https://arxiv.org/abs/2611.14035)]
- [2026] **Beyond Frame-Level Accuracy: Analyzing Video-Level Stability in Transformer-Based Deepfake Forensics** [[paper](https://arxiv.org/abs/2611.10249)]
- [2026] **TB-Transolver: Parallelized and Coherent Long-Horizon Rollouts via Temporal Bundling for Time-Dependent PDEs** [[paper](https://arxiv.org/abs/2611.04063)]
- [2026] **Semantically Aligned KV Cache Compression for Efficient Agentic Autoregressive Video Generation** [[paper](https://arxiv.org/abs/2611.11452)]
- [2026] **Learning to Rank Propagators in Constraint Programming** [[paper](https://arxiv.org/abs/2611.11447)]
- [2026] **Dual Representation Enhanced Diffusion Policy for Flexible Job Shop Scheduling** [[paper](https://arxiv.org/abs/2611.15246)]
- [2026] **Replay for LLM Continual Learning with Multi-Teacher On-Policy Distillation** [[paper](https://arxiv.org/abs/2611.02746)]
- [2026] **SCANO: Restoring Boundary-Condition Completeness in Sampled Meshes with a Sliced-Cross-Attention Neural Operator for 3D Thermal Fields** [[paper](https://arxiv.org/abs/2611.04603)]
- [2026] **Sanity Checks for Attention Surgery: Null Models and Matched Interventions for Representation-Motivated Design** [[paper](https://arxiv.org/abs/2611.13543)]
- [2026] **A Physics-Guided Transformer Framework for Electromigration Analysis in Multi-Segment Interconnects** [[paper](https://arxiv.org/abs/2610.06464)]
- [2026] **A Transformer-based Approach for Real-time Multi-agent Path Planning with Varying Initial/Final Conditions** [[paper](https://arxiv.org/abs/2610.30388)]
- [2026] **Asymptotic Analysis of Discrete-Time Self-Attention Dynamics in Transformers** [[paper](https://arxiv.org/abs/2610.13518)]
- [2026] **Beyond Static Positional Encoding: Bayesian Time-aware Attention for Non-Stationary Long-term Time Series Forecasting** [[paper](https://arxiv.org/abs/2610.19603)]
- [2026] **FederatedBytes: Tokenizer-Free, Byte-Level Small Language Models for Efficient Multimodal Federated Learning** [[paper](https://arxiv.org/abs/2610.22906)]
- [2026] **Flow-based Spectral Kernel Learning for Nonstationary Attention** [[paper](https://arxiv.org/abs/2610.30465)] [[code](https://github.com/ziyang18/FSKA)]
- [2026] **Gaussian Equivalence for Multi-Head Self-Attention** [[paper](https://arxiv.org/abs/2610.10033)]
- [2026] **GTFormer: A Syntax-Free Graph Network Alternative to Transformers for 8192\times Length Extrapolation in Linear Time** [[paper](https://arxiv.org/abs/2610.37524)]
- [2026] **Measure Neural Mappings** [[paper](https://arxiv.org/abs/2610.17384)]
- [2026] **Muting Tokens: Exploring Token Sparsification for Efficient Audio Transformers** [[paper](https://arxiv.org/abs/2610.31235)]
- [2026] **Neural expectation-maximization and meta-models** [[paper](https://arxiv.org/abs/2610.12741)]
- [2026] **Neuro-Symbolic Graph Transformers for Hierarchical Intention Recognition from Multimodal Human Activity Sequences** [[paper](https://arxiv.org/abs/2610.18176)]
- [2026] **On the Statistical Mechanics of Attention** [[paper](https://arxiv.org/abs/2610.17347)]
- [2026] **REViT-v2: Hierarchical Windowed Roto-reflection Equivariant ViT for Equivariant Feature Extraction** *NeurIPS NeurREPS workshop 2026* [[paper](https://arxiv.org/abs/2610.07585)] [[code](https://github.com/kc-ml2/revit)]
- [2026] **SO(3)-RoPE for Spherical Transformers** [[paper](https://arxiv.org/abs/2610.06229)]
- [2026] **Spectral Geometry of Attention: From Information Routing to Uncertainty** *Neurips 2026* [[paper](https://arxiv.org/abs/2610.06012)]
- [2026] **Timing-Aware and Interpretable Self-Attention for Event-Based Wearable Task Transition Detection** [[paper](https://arxiv.org/abs/2610.27549)]
- [2026] **Transformers as Adaptive Kernel Learners across Tasks for In-Context Learning** [[paper](https://arxiv.org/abs/2610.24441)]
- [2026] **TTNet: Multi-Task Deep Learning for Table Tennis Player Analysis with Smart Racket** [[paper](https://arxiv.org/abs/2610.07823)]
- [2026] **Tucker Bottleneck Attention for Multi-Dimensional Sequence Modeling** [[paper](https://arxiv.org/abs/2610.09090)]
- [2026] **Vision Token Pruning via Query-Vision Interaction Decomposition** *NeurIPS 2026* [[paper](https://arxiv.org/abs/2610.33215)]
- [2026] **Wave Is All You Need: A Quantum Language Model Based on Fully Connected Quantum Boltzmann Machine** [[paper](https://arxiv.org/abs/2610.34492)]
- [2026] **Geometric knowledge spaces, Attention pairing and Architectures** [[paper](https://arxiv.org/abs/2610.29526)]
- [2026] **SZED at ArGuard Shared Tasks: Multi-Task Label-Attention and Cross-Modal Fusion for Arabic Hateful Meme Detection** [[paper](https://arxiv.org/abs/2610.26972)]
- [2026] **Kernel-based Interpolatory Methods for Context Compression of Attention Mechanisms** [[paper](https://arxiv.org/abs/2610.40943)]
- [2026] **Fast and Exact Relative-Position Attention via Structure-Aware Kernels** [[paper](https://arxiv.org/abs/2611.01182)]
- [2026] **ARENA: Active Region attENtion Aggregation for interpretable solar flare prediction** *NeurIPS 2026* [[paper](https://arxiv.org/abs/2610.32758)] [[code](https://github.com/LuisBauer22/ARENA)]
- [2026] **Physical-Variable-Informed Deep Learning for Robust Diagnosis in Industrial Fluid Transport Systems** [[paper](https://arxiv.org/abs/2610.27891)]
- [2026] **KV-Cache Patching: Tracing How and Where Fine-Tuned Behaviors Arise** *NeurIPS 2026. Project page* [[paper](https://arxiv.org/abs/2610.41480)]
- [2026] **Do Neural Models Prefer Their Submodels?** [[paper](https://arxiv.org/abs/2610.28439)]
- [2026] **Graph-dependent pooling: adaptive granularity in hierarchical graph neural networks** [[paper](https://arxiv.org/abs/2610.33623)]
- [2026] **Observation Assimilation Transformer: Probabilistic Weather Analysis from Sparse Station Observations** [[paper](https://arxiv.org/abs/2610.28327)]
- [2026] **Regime-Aware Interpretable Ranking for Sector Rotation** [[paper](https://arxiv.org/abs/2610.26456)]
- [2026] **HiPPO Functional Memory: Coordinate-Queryable Attention for Irregular Time Series** [[paper](https://arxiv.org/abs/2610.24501)]
- [2026] **LEAF: LUT-aware Efficient Attention on FPGAs** [[paper](https://arxiv.org/abs/2610.27078)]
- [2026] **BatchParScale: Sparse Batch-Mixing for Sequence Models** [[paper](https://arxiv.org/abs/2610.25254)]
- [2026] **On the Generalization Gap of Streaming Federated Learning with Markovian Data** [[paper](https://arxiv.org/abs/2610.38686)]
- [2026] **This is SParTA: A modular, efficient and scalable transformer architecture for jet-tagging** [[paper](https://arxiv.org/abs/2610.27106)]
- [2026] **No Frames, Just Frequencies: Bandwidth-Efficient Deployment-Time Adaptation for Smart Glasses** [[paper](https://arxiv.org/abs/2610.29607)]
- [2026] **Understanding axial attention in TSFMs through single location regression** [[paper](https://arxiv.org/abs/2610.40188)]
- [2026] **SVD-Attention: Efficiently Analyzing Attention Blocks in Transformers** [[paper](https://arxiv.org/abs/2610.34971)]
- [2026] **How Depth Growth and Looping Shape In-Context Learning in Language Models** [[paper](https://arxiv.org/abs/2610.31421)]
- [2026] **DUGO: Dual-Scale Gaussian Memory for Online Temporal Action Localization in Egocentric Procedural Videos** [[paper](https://arxiv.org/abs/2610.41402)] [[project](https://aman554-eq.github.io/DUGO)]
- [2026] **A Hybrid TFT-NBEATS Framework for Robust Multi-Horizon Photovoltaic Power Forecasting** [[paper](https://arxiv.org/abs/2610.27155)]
- [2026] **SpecLST: Spectral-Enhanced Long-Short Term Spatio-Temporal Multimodal Modeling for Traffic Forecasting** [[paper](https://arxiv.org/abs/2610.36393)]
- [2026] **Joint Dynamic Lane Reversal and Variable Speed Limit Control: A Graphormer-Based Approach** [[paper](https://arxiv.org/abs/2610.35070)]
- [2026] **RADIANT: Object-Centric Feed-Forward Global Illumination** [[paper](https://arxiv.org/abs/2610.32075)]
- [2026] **GM-GReFEL: Geometry-Guided Spatiotemporal State-Space Learning for Robust Dynamic Facial Expression Recognition** [[paper](https://arxiv.org/abs/2610.31140)] [[code](https://github.com/ardiytama/GroupMamba-DFER)]
- [2026] **GateFormer: Forecast-Space Decomposition for Intra-Hour Solar Irradiance Prediction from Sky Images** [[paper](https://arxiv.org/abs/2610.30942)]
- [2026] **Watch Your Step: Anticipated Perception for Humanoid Locomotion** [[paper](https://arxiv.org/abs/2610.29612)]
- [2026] **Geometric and algebraic inference in humans and neural networks** [[paper](https://arxiv.org/abs/2611.00387)]
- [2026] **NeuroCodec: EEG-Guided Latent-Domain Generative Model for High-Fidelity Target Speaker Extraction** [[paper](https://arxiv.org/abs/2610.29815)]
- [2026] **Motor compound fault diagnosis using an attention-based cross-talk architecture** [[paper](https://arxiv.org/abs/2610.25893)]
- [2026] **Block Sparse Attention with Log-Linear Complexity** [[paper](https://arxiv.org/abs/2609.31093)]
- [2026] **Cropland PAtteRNS: Parallel Dimensional Attention Networks and Attention to Dataset Disparity for Crop Segmentation in Satellite Imagery Time Series Data** [[paper](https://arxiv.org/abs/2609.38165)]
- [2026] **Denoising Diffusion Generative Models Secretly Calculate Attentions** [[paper](https://arxiv.org/abs/2609.00885)]
- [2026] **Disentangling Attention in Deep Operator Learning: A Controlled Study of Data-Driven and Physics-Informed Architectures** [[paper](https://arxiv.org/abs/2609.04407)]
- [2026] **In Medical Claims Data, Enhancing Predictive Performance for Major Adverse Cardiovascular Events Using Cross Attention** [[paper](https://arxiv.org/abs/2609.09824)]
- [2026] **InRTL: Effective Intra-Inter Interaction Learning for Relational Tables** [[paper](https://arxiv.org/abs/2609.12712)] [[code](https://github.com/W1nterFloW/InRTL)]
- [2026] **MorphAtt: A Neuromorphic Accelerator for Efficient Multi-Head Attention Processing in Spiking Vision Transformers** [[paper](https://arxiv.org/abs/2609.33207)]
- [2026] **NS-ATTENTION: Newton-Schulz Transformations of Attention Outputs in Vision Transformers** [[paper](https://arxiv.org/abs/2609.27735)]
- [2026] **Physics and Data Driven Transformer-Mamba Framework for Flow Field** [[paper](https://arxiv.org/abs/2609.29087)]
- [2026] **Prescriptive SVD-Inspired Attention via Spectral Energy Retention** [[paper](https://arxiv.org/abs/2609.24370)]
- [2026] **Retrieval-Guided Fine-Tuning as Noisy Estimation: Risk bounds and Architectural Analysis** *NeurIPS 2026* [[paper](https://arxiv.org/abs/2609.14485)]
- [2026] **SETTer: Sparse-Encoder Transformer for Long-term Multivariate Time Series Forecasting** [[paper](https://arxiv.org/abs/2609.20086)]
- [2026] **SpikeLite: Lightweight Spiking Neural Networks for Time-Series Forecasting** [[paper](https://arxiv.org/abs/2609.35097)]
- [2026] **TempTPI: Informer-Based trajectory prediction for maritime vessels** [[paper](https://arxiv.org/abs/2609.09840)]
- [2026] **The Role of Feed-Forward Layers in Transformer Dynamics** [[paper](https://arxiv.org/abs/2609.36230)]
- [2026] **Certified Mechanistic Interpretability: Lifting Single-Input Findings to Bounded Neighbourhoods** [[paper](https://arxiv.org/abs/2609.26112)]
- [2026] **Faster Query-Key Learning Sharpens Attention in Self-Attention Models** [[paper](https://arxiv.org/abs/2608.06776)]
- [2026] **Hybrid Neural-Classical Correction for Frozen Time Series Foundation Models: A Comprehensive Ablation Study on High-Frequency Stock Prediction** [[paper](https://arxiv.org/abs/2608.08825)]
- [2026] **Jacobian-guided Noise Injection for Quantization Robustness in Large Language Models** [[paper](https://arxiv.org/abs/2608.20988)]
- [2026] **MVMD: A Multi-View Approach for Enhanced Mirror Detection** [[paper](https://arxiv.org/abs/2608.07559)]
- [2026] **Seasonality-Aware Hybrid Convolutional Transformer for Antarctic Sea Ice Concentration Forecasting** [[paper](https://arxiv.org/abs/2608.30654)]
- [2026] **Spatiotemporal Graph Transformer for Traffic Intelligence in Edge Computing** [[paper](https://arxiv.org/abs/2608.04075)]
- [2026] **TPR-Attention for Combinatorial Generalization** [[paper](https://arxiv.org/abs/2608.30124)]
- [2026] **Understanding the Energy Scaling of Large Language Model Inference Across Context Lengths and Attention Architectures** [[paper](https://arxiv.org/abs/2608.25096)]
- [2026] **A Coulomb Particle Model for Learning Kernel Attention in Transformers** [[paper](https://arxiv.org/abs/2607.23869)]
- [2026] **An Attention-Based Framework for Alzheimers Disease Classification Using Resting-State fMRI** [[paper](https://arxiv.org/abs/2607.26746)]
- [2026] **BCMT: Blockwise Causal Memory Transformer** [[paper](https://arxiv.org/abs/2608.13578)]
- [2026] **Causal Discovery with Inverted Self-attention for Multivariate Time Series** [[paper](https://arxiv.org/abs/2607.28212)]
- [2026] **Dual Attention Heads for Personalized Federated Learning in ECG Classification** [[paper](https://arxiv.org/abs/2607.06653)]
- [2026] **Eliminating Propagation Delay: Attention-Based Spatial-Temporal Fusion Graph Convolution Network for Traffic Flow Prediction** [[paper](https://arxiv.org/abs/2607.24885)]
- [2026] **EMAGN: Efficient Multi-Attention Graph Network via Learned Clustering for Scalable Traffic Forecasting** [[paper](https://arxiv.org/abs/2607.13241)]
- [2026] **From Self-Attention to Connection Laplacian: A Unified Operator View of Transformers** [[paper](https://arxiv.org/abs/2607.10677)]
- [2026] **HyperVAttention: Efficient Sparse Attention with Spatio-Temporal Clustering for Video Diffusion** [[paper](https://arxiv.org/abs/2607.03012)]
- [2026] **In-Context Learning as Implicit Policy Gradient** [[paper](https://arxiv.org/abs/2607.23153)]
- [2026] **MoA-Structured Decode Attention DNF Derivation, KV-Cache Accumulation, GQA/MQA, and OpenACC Kernel** [[paper](https://arxiv.org/abs/2607.19456)]
- [2026] **Relevant and Irrelevant: A Renormalization Group Analysis of Transformer Attention** [[paper](https://arxiv.org/abs/2607.15449)]
- [2026] **S-CEReBrO: Breaking the Memory Barrier in Continuous EEG Monitoring** [[paper](https://arxiv.org/abs/2607.27913)]
- [2026] **Self-Gating Attention for Efficient Time Series Forecasting** [[paper](https://arxiv.org/abs/2607.02344)]
- [2026] **SpecFormer: Mitigating Embedding and Attention Collapse via Spectral-Aware Transformer for Recommendation** [[paper](https://arxiv.org/abs/2607.24025)]
- [2026] **STAGformer: A Spatio-temporal Agent Graph Transformer for Micro Mobility Demand Forecasting** [[paper](https://arxiv.org/abs/2607.06614)]
- [2026] **X-LogSMask: Expand Transformer for Graph-Structured Data** [[paper](https://arxiv.org/abs/2607.01553)] [[code](https://github.com/LiLeyan-0120/X-LogSMask)]
- [2026] **A Unified Framework for Vision Transformers Equivariant to Discrete Subgroups of O(2)** [[paper](https://arxiv.org/abs/2606.27864)]
- [2026] **Alzheimer's Disease Diagnosis using a Multimodal Approach with 3D MRI and PET** [[paper](https://arxiv.org/abs/2606.20037)]
- [2026] **Attention mechanism for scalable mesh-based neural surrogates of free-surface fluids** [[paper](https://arxiv.org/abs/2606.23251)]
- [2026] **CausalMoE: A Billion-Scale Multimodal Foundation Model for Granger Causal Discovery with Pattern-Routed Heterogeneous Experts** [[paper](https://arxiv.org/abs/2606.13024)]
- [2026] **Controlled Dynamics Attractor Transformer** [[paper](https://arxiv.org/abs/2606.15207)]
- [2026] **CRUMB: Efficient Prior Fitted Network Inference via Distributionally Matched Context Batching** [[paper](https://arxiv.org/abs/2606.11473)]
- [2026] **Deep Learning for Remote Sensing to Improve Flood Inundation Mapping** [[paper](https://arxiv.org/abs/2606.02310)]
- [2026] **DUET -- Dual User Embedding Transformers for Offsite Conversion Prediction** [[paper](https://arxiv.org/abs/2606.10243)]
- [2026] **Gated MLPs as Symmetry-Broken Rank-1 Bilinear Attention** [[paper](https://arxiv.org/abs/2606.22172)]
- [2026] **Kuramoto Attention: Synchronizing Self-Attention on the Torus** [[paper](https://arxiv.org/abs/2606.11585)]
- [2026] **MATCH: Modulating Attention via In-Context Retrieval for Long-Context Transformers** [[paper](https://arxiv.org/abs/2606.29844)]
- [2026] **Multi-View Speech Representation Learning for Parkinson's Disease Detection Using Context-guided Cross-modal Attention** [[paper](https://arxiv.org/abs/2606.09271)]
- [2026] **One Step Closer to Ground Truth: A Multi-Scale Residual-Aware Representation Learning Pipeline for Predicting Time Series Data** [[paper](https://arxiv.org/abs/2606.10678)]
- [2026] **Parallel Manifold Steering: Efficient Adaptation of Large Associative Memories via Residual Energy Shaping** *ICLR Workshop 2026* [[paper](https://arxiv.org/abs/2606.24396)]
- [2026] **Signed Dual Attention: Capturing Signed Dependencies in Time Series Forecasting** *AAAI 2026 AI4TS Workshop* [[paper](https://arxiv.org/abs/2606.04833)]
- [2026] **SPADE: Split-and-Delay Embeddings for Autoregressive High-Granularity Calorimeter Simulation** [[paper](https://arxiv.org/abs/2606.11304)]
- [2026] **Spatial Priors via Space Filling Curves for Small and Limited Data Vision Transformers** [[paper](https://arxiv.org/abs/2606.14757)]
- [2026] **Transformer Based Model for Spatiotemporal Feature Learning in EEG Emotion Recognition** [[paper](https://arxiv.org/abs/2606.10718)]
- [2026] **Universal Encoders for Modular Relational Deep Learning** [[paper](https://arxiv.org/abs/2606.21434)]
- [2026] **AdaptiveLoad: Towards Efficient Video Diffusion Transformer Training** [[paper](https://arxiv.org/abs/2605.17923)]
- [2026] **Anti Mode-Collapse in Mean-Field Transformer via Auxiliary Variables** [[paper](https://arxiv.org/abs/2605.30229)]
- [2026] **Beyond Item IDs: Scaling Short-Form-Video Recommendation via Semantic-Native Long Sequence Modeling** [[paper](https://arxiv.org/abs/2606.07546)]
- [2026] **ChWDTA: Channel-wise Wavelet-Domain Transformer Attention and Entropy Modeling for Learned Image Compression** [[paper](https://arxiv.org/abs/2606.00111)]
- [2026] **CoAction: Cross-task Correlation-aware Pareto Set Learning** [[paper](https://arxiv.org/abs/2605.01712)]
- [2026] **Context Features Are Cheap: Rank-Aware Decomposition for Efficient Feature Interaction in Recommender Systems** [[paper](https://arxiv.org/abs/2605.27450)]
- [2026] **CTQWformer: A CTQW-based Transformer for Graph Classification** [[paper](https://arxiv.org/abs/2605.09486)]
- [2026] **Curvature-Aware Captioning:Leveraging Geodesic Attention for 3D Scene Understanding** [[paper](https://arxiv.org/abs/2605.08808)]
- [2026] **DARE: Diffusion Language Model Activation Reuse for Efficient Inference** [[paper](https://arxiv.org/abs/2605.08134)] [[code](https://github.com/enyac-group/DARE)]
- [2026] **Energy-Gated Attention: Spectral Salience as an Inductive Bias for Transformer Attention** [[paper](https://arxiv.org/abs/2605.21842)]
- [2026] **FAiT: Frequency-Aware Inverted Transformer for Multivariate Time Series Forecasting** [[paper](https://arxiv.org/abs/2606.01306)]
- [2026] **Gradient Flow Structure and Quantitative Dynamics of Multi-Head Self-Attention** [[paper](https://arxiv.org/abs/2605.04279)]
- [2026] **Graph Mamba Survival Analysis Based on Topology-Aware ordering** [[paper](https://arxiv.org/abs/2606.02602)]
- [2026] **Lower bounds for one-layer transformers that compute parity** [[paper](https://arxiv.org/abs/2605.12171)]
- [2026] **Meta-Attention: Bayesian Per-Token Routing for Efficient Transformer Inference** [[paper](https://arxiv.org/abs/2605.28384)] [[code](https://github.com/KFEAL/meta-attention)]
- [2026] **Musical Attention Transformer: Music Generation Using a Music-Specific Attention Model** [[paper](https://arxiv.org/abs/2605.21081)]
- [2026] **Parallax: Parameterized Local Linear Attention for Language Modeling** [[paper](https://arxiv.org/abs/2605.29157)]
- [2026] **PLS in the Mirror of Self-Attention** [[paper](https://arxiv.org/abs/2605.28592)]
- [2026] **Projection-Free Transformers via Gaussian Kernel Attention** [[paper](https://arxiv.org/abs/2605.02144)]
- [2026] **Quaternion Self-Attention with Shared Scores** *ICML2026* [[paper](https://arxiv.org/abs/2605.24920)]
- [2026] **Rethinking Convolutional Networks for Attribute-Aware Sequential Recommendation** *IJCAI-ECAI 2026* [[paper](https://arxiv.org/abs/2605.04723)] [[code](https://github.com/ismll-research/ConvRec)]
- [2026] **The General Theory of Localization Methods** [[paper](https://arxiv.org/abs/2605.20635)]
- [2026] **The Transformer as a Polar State Estimator** [[paper](https://arxiv.org/abs/2605.11007)]
- [2026] **Transformer-Enhanced Reinforcement Learning: Fundamentals and Applications in Communication Networks** [[paper](https://arxiv.org/abs/2606.05208)]
- [2026] **Transformers Efficiently Perform In-Context Logistic Regression via Normalized Gradient Descent** [[paper](https://arxiv.org/abs/2605.06609)]
- [2026] **Understanding Generalization and Forgetting in In-Context Continual Learning** [[paper](https://arxiv.org/abs/2605.28705)]
- [2026] **Vertex-Softmax: Tight Transformer Verification via Exact Softmax Optimization** [[paper](https://arxiv.org/abs/2605.10974)]
- [2026] **Geometric Capacity of Transformers: A Tropical Geometry Perspective** [[paper](https://arxiv.org/abs/2604.14727)]
- [2026] **HBGSA: Hydrogen Bond Graph with Self-Attention for Drug-Target Binding Affinity Prediction** [[paper](https://arxiv.org/abs/2604.23115)]
- [2026] **Outperforming Self-Attention Mechanisms in Solar Irradiance Forecasting via Physics-Guided Neural Networks** [[paper](https://arxiv.org/abs/2604.13455)]
- [2026] **Position-Agnostic Pre-Projection for Transformer Attention: Nonlinear Feature Construction and Content Skip Before Q/K/V** [[paper](https://arxiv.org/abs/2604.10791)]
- [2026] **SolarTformer: A Transformer Based Deep Learning Approach for Short Term Solar Power Forecasting** [[paper](https://arxiv.org/abs/2604.24306)]
- [2026] **Transformer Approximations from ReLUs** [[paper](https://arxiv.org/abs/2604.24878)]
- [2026] **Sinkhorn doubly stochastic attention rank decay analysis** [[paper](https://arxiv.org/abs/2604.07925)]
- [2026] **Integrated electro-optic attention nonlinearities for transformers** [[paper](https://arxiv.org/abs/2604.09512)]
- [2026] **Integrating SAINT with Tree-Based Models: A Case Study in Employee Attrition Prediction** [[paper](https://arxiv.org/abs/2604.10337)]
- [2026] **Physics-Informed Transformer for Multi-Band Channel Frequency Response Reconstruction** [[paper](https://arxiv.org/abs/2604.01944)]
- [2026] **A Self-Attentive Meta-Optimizer with Group-Adaptive Learning Rates and Weight Decay** [[paper](https://arxiv.org/abs/2605.04055)]
- [2026] **GIAT: A Geologically-Informed Attention Transformer for Lithology Identification** [[paper](https://arxiv.org/abs/2603.09165)]
- [2026] **Higher-Order Modular Attention: Fusing Pairwise and Triadic Interactions for Protein Sequences** [[paper](https://arxiv.org/abs/2603.11133)]
- [2026] **Random Quadratic Form on a Sphere: Synchronization by Common Noise** [[paper](https://arxiv.org/abs/2603.06187)]
- [2026] **Tucker Attention: A generalization of approximate attention mechanisms** [[paper](https://arxiv.org/abs/2603.30033)]
- [2026] **Generalized Stock Price Prediction for Multiple Stocks Combined with News Fusion** [[paper](https://arxiv.org/abs/2603.19286)]
- [2026] **Stem: Rethinking Causal Information Flow in Sparse Attention** *ICML 2026. Lin Niu and Xin Luo contributed equally to this work. Camera-ready version* [[paper](https://arxiv.org/abs/2603.06274)]
- [2026] **Multi-Scale Adaptive Neighborhood Awareness Transformer For Graph Fraud Detection** [[paper](https://arxiv.org/abs/2603.03106)]
- [2026] **Bridging Discrete Marks and Continuous Dynamics: Dual-Path Cross-Interaction for Marked Temporal Point Processes** [[paper](https://arxiv.org/abs/2603.11462)] [[code](https://github.com/AONE-NLP/NEXTPP)]
- [2026] **GenoBERT: A Language Model for Accurate Genotype Imputation** [[paper](https://arxiv.org/abs/2604.00058)]
- [2026] **Physics-Guided Transformer (PGT): Physics-Aware Attention Mechanism for PINNs** [[paper](https://arxiv.org/abs/2603.27929)]
- [2026] **MsFormer: Enabling Robust Predictive Maintenance Services for Industrial Devices** [[paper](https://arxiv.org/abs/2603.23076)]
- [2026] **A Multi-Modal CNN-LSTM Framework with Multi-Head Attention and Focal Loss for Real-Time Elderly Fall Detection** [[paper](https://arxiv.org/abs/2603.22313)]
- [2026] **Orthogonal Self-Attention** [[paper](https://arxiv.org/abs/2602.05996)]
- [2026] **Poly-attention: a general scheme for higher-order self-attention** [[paper](https://arxiv.org/abs/2602.02422)]
- [2026] **Polynomial Mixing for Efficient Self-supervised Speech Encoders** [[paper](https://arxiv.org/abs/2603.00683)]
- [2026] **Position-Aware Sequential Attention for Accurate Next Item Recommendations** [[paper](https://arxiv.org/abs/2602.21052)]
- [2026] **Selective Synchronization Attention** [[paper](https://arxiv.org/abs/2602.14445)]
- [2026] **Multi-layer Cross-attention is Provably Optimal for Multi-modal In-context Learning** [[paper](https://arxiv.org/abs/2602.04872)]
- [2026] **Bipartite Graph Attention-based Clustering for Large-scale scRNA-seq Data** [[paper](https://arxiv.org/abs/2602.07475)]
- [2026] **DeepMTL2R: A Library for Deep Multi-task Learning to Rank** [[paper](https://arxiv.org/abs/2602.14519)] [[code](https://github.com/amazon-science/DeepMTL2R)]
- [2026] **Mixture-of-Top-k Attention: Efficient Attention via Scalable Fast Weights** [[paper](https://arxiv.org/abs/2602.01219)] [[code](https://github.com/QishuaiWen/MiTA)]
- [2026] **Graph Autoencoder for Process Monitoring** [[paper](https://arxiv.org/abs/2602.03004)]
- [2026] **Krause Synchronization Transformers** [[paper](https://arxiv.org/abs/2602.11534)]
- [2026] **Scaling Vision Transformers: Evaluating DeepSpeed for Image-Centric Workloads** [[paper](https://arxiv.org/abs/2602.21081)]
- [2026] **WavePhaseNet: A DFT-Based Method for Constructing Semantic Conceptual Hierarchy Structures (SCHS)** [[paper](https://arxiv.org/abs/2602.14419)]
- [2026] **Rational Transductors** [[paper](https://arxiv.org/abs/2602.07599)]
- [2026] **Learning to Explain: Supervised Token Attribution from Transformer Attention Patterns** [[paper](https://arxiv.org/abs/2601.14112)]
- [2026] **RMAAT: Astrocyte-Inspired Memory Compression and Replay for Efficient Long-Context Transformers** [[paper](https://arxiv.org/abs/2601.00426)]
- [2026] **Two-Stream temporal transformer for video action classification** [[paper](https://arxiv.org/abs/2601.14086)]
- [2026] **The Geometry of Thought: Disclosing the Transformer as a Tropical Polynomial Circuit** [[paper](https://arxiv.org/abs/2601.09775)]
- [2026] **Sparse Attention as Compact Kernel Regression** [[paper](https://arxiv.org/abs/2601.22766)]
- [2026] **FaST: Efficient and Effective Long-Horizon Forecasting for Large-Scale Spatial-Temporal Graphs via Mixture-of-Experts** [[paper](https://arxiv.org/abs/2601.05174)] [[code](https://github.com/yijizhao/FaST)]
- [2026] **FAConvLSTM: Factorized-Attention ConvLSTM for Efficient Feature Extraction in Multivariate Climate Data** [[paper](https://arxiv.org/abs/2601.10914)]
- [2026] **Deep Learning-Based Channel Extrapolation for Dual-Band Massive MIMO Systems** [[paper](https://arxiv.org/abs/2601.06858)]
- [2026] **CCMamba: Topologically-Informed Selective State-Space Networks on Combinatorial Complexes for Higher-Order Graph Learning** [[paper](https://arxiv.org/abs/2601.20518)]

##### 2025

- [2025] **Multi-Modal Semantic Communication** [[paper](https://arxiv.org/abs/2512.15691)]
- [2025] **DB2-TransF: All You Need Is Learnable Daubechies Wavelets for Time Series Forecasting** [[paper](https://arxiv.org/abs/2512.10051)] [[code](https://github.com/SteadySurfdom/DB2-TransF)]
- [2025] **Spatially-informed transformers: Injecting geostatistical covariance biases into self-attention for spatio-temporal forecasting** [[paper](https://arxiv.org/abs/2512.17696)]
- [2025] **A two-stream network with global-local feature fusion for bone age assessment** [[paper](https://arxiv.org/abs/2512.18331)]
- [2025] **A Unified Geometric Field Theory Framework for Transformers: From Manifold Embeddings to Kernel Modulation** [[paper](https://arxiv.org/abs/2511.08243)]
- [2025] **How Particle-System Random Batch Methods Enhance Graph Transformer: Memory Efficiency and Parallel Computing Strategy** [[paper](https://arxiv.org/abs/2511.06044)]
- [2025] **Multistability of Self-Attention Dynamics in Transformers** [[paper](https://arxiv.org/abs/2511.11553)]
- [2025] **On the Role of Hidden States of Modern Hopfield Network in Transformer** [[paper](https://arxiv.org/abs/2511.20698)]
- [2025] **Generalized Graph Transformer Variational Autoencoder** [[paper](https://arxiv.org/abs/2512.00612)]
- [2025] **GSPN-2: Efficient Parallel Sequence Modeling** [[paper](https://arxiv.org/abs/2512.07884)] [[project](https://whj363636.github.io/GSPN2/)]
- [2025] **MMWSTM-ADRAN+: A Novel Hybrid Deep Learning Architecture for Enhanced Climate Time Series Forecasting and Extreme Event Prediction** [[paper](https://arxiv.org/abs/2511.13419)]
- [2025] **Contextual Gating within the Transformer Stack: Synergistic Feature Modulation for Enhanced Lyrical Classification and Calibration** [[paper](https://arxiv.org/abs/2512.02053)]
- [2025] **GRIT-LP: Graph Transformer with Long-Range Skip Connection and Partitioned Spatial Graphs for Accurate Ice Layer Thickness Prediction** [[paper](https://arxiv.org/abs/2511.18716)]
- [2025] **Large Language Models Inference Engines based on Spiking Neural Networks** [[paper](https://arxiv.org/abs/2510.00133)]
- [2025] **Towards Interpretable and Efficient Attention: Compressing All by Contracting a Few** [[paper](https://arxiv.org/abs/2509.16875)]
- [2025] **Is attention truly all we need? An empirical study of asset pricing in pretrained RNN sparse and global attention models** [[paper](https://arxiv.org/abs/2508.19006)]
- [2025] **Less is More: AMBER-AFNO -- a New Benchmark for Lightweight 3D Medical Image Segmentation** [[paper](https://arxiv.org/abs/2508.01941)]
- [2025] **PENGUIN: Enhancing Transformer with Periodic-Nested Group Attention for Long-term Time Series Forecasting** [[paper](https://arxiv.org/abs/2508.13773)] [[code](https://github.com/ysygMhdxw/AISTATS2026_PENGUIN)]
- [2025] **What are you sinking? A geometric approach on attention sink** [[paper](https://arxiv.org/abs/2508.02546)]
- [2025] **DistrAttention: An Efficient and Flexible Self-Attention Mechanism on Modern GPUs** [[paper](https://arxiv.org/abs/2507.17245)]
- [2025] **The Origin of Self-Attention: Pairwise Affinity Matrices in Feature Selection and the Emergence of Self-Attention** [[paper](https://arxiv.org/abs/2507.14560)]
- [2025] **Your Attention Matters: to Improve Model Robustness to Noise and Spurious Correlations** [[paper](https://arxiv.org/abs/2507.20453)] [[code](https://github.com/ctamayor/NeurIPS-Robustness-ViT)]
- [2025] **Ensemble-Based Survival Models with the Self-Attended Beran Estimator Predictions** [[paper](https://arxiv.org/abs/2506.07933)]
- [2025] **Revisiting Transformers with Insights from Image Filtering and Boosting** [[paper](https://arxiv.org/abs/2506.10371)]
- [2025] **XicorAttention: Time Series Transformer Using Attention with Nonlinear Correlation** [[paper](https://arxiv.org/abs/2506.02694)]
- [2025] **Always Skip Attention** [[paper](https://arxiv.org/abs/2505.01996)]
- [2025] **Learning Advanced Self-Attention for Linear Transformers in the Singular Value Domain** [[paper](https://arxiv.org/abs/2505.08516)]
- [2025] **Season-Independent PV Disaggregation Using Multi-Scale Net Load Temporal Feature Extraction and Weather Factor Fusion** [[paper](https://arxiv.org/abs/2505.18747)]
- [2025] **A Transformer-Based Approach for Diagnosing Fault Cases in Optical Fiber Amplifiers** [[paper](https://arxiv.org/abs/2505.06245)]
- [2025] **MM-STFlowNet: A Transportation Hub-Oriented Multi-Mode Passenger Flow Prediction Method via Spatial-Temporal Dynamic Graph Modeling** [[paper](https://arxiv.org/abs/2504.06325)]
- [2025] **Softpick: No Attention Sink, No Massive Activations with Rectified Softmax** [[paper](https://arxiv.org/abs/2504.20966)] [[code](https://github.com/zaydzuhri/softpick-attention)]
- [2025] **An extension of linear self-attention for in-context learning** [[paper](https://arxiv.org/abs/2503.23814)]
- [2025] **ATTENTION2D: Communication Efficient Distributed Self-Attention Mechanism** [[paper](https://arxiv.org/abs/2503.15758)]
- [2025] **Function Fitting Based on Kolmogorov-Arnold Theorem and Kernel Functions** [[paper](https://arxiv.org/abs/2503.23038)]
- [2025] **Innovative LSGTime Model for Crime Spatiotemporal Prediction Based on MindSpore Framework** [[paper](https://arxiv.org/abs/2503.20136)]
- [2025] **Integrating Quantum-Classical Attention in Patch Transformers for Enhanced Time Series Forecasting** [[paper](https://arxiv.org/abs/2504.00068)]
- [2025] **SPECTra: Scalable Multi-Agent Reinforcement Learning with Permutation-Free Networks** [[paper](https://arxiv.org/abs/2503.11726)] [[code](https://github.com/funny-rl/SPECTra)]
- [2025] **TRA: Better Length Generalisation with Threshold Relative Attention** [[paper](https://arxiv.org/abs/2503.23174)]
- [2025] **Transformer Meets Twicing: Harnessing Unattended Residual Information** *ICLR 2025* [[paper](https://arxiv.org/abs/2503.00687)]
- [2025] **Converting Transformers into DGNNs Form** [[paper](https://arxiv.org/abs/2502.00585)]
- [2025] **Integrating Biological and Machine Intelligence: Attention Mechanisms in Brain-Computer Interfaces** [[paper](https://arxiv.org/abs/2502.19281)]
- [2025] **Sigmoid Self-Attention has Lower Sample Complexity than Softmax Self-Attention: A Mixture-of-Experts Perspective** [[paper](https://arxiv.org/abs/2502.00281)]
- [2025] **Towards Mechanistic Interpretability of Graph Transformers via Attention Graphs** [[paper](https://arxiv.org/abs/2502.12352)] [[code](https://github.com/batu-el/understanding-inductive-biases-of-gnns)]
- [2025] **DeepFilter: A Transformer-style Framework for Accurate and Efficient Process Monitoring** [[paper](https://arxiv.org/abs/2501.01342)]
- [2025] **Exponential Family Attention** [[paper](https://arxiv.org/abs/2501.16790)]
- [2025] **Is logical analysis performed by transformers taking place in self-attention or in the fully connected part?** [[paper](https://arxiv.org/abs/2501.11765)]
- [2025] **Self-Attention as a Parametric Endofunctor: A Categorical Framework for Transformer Architectures** [[paper](https://arxiv.org/abs/2501.02931)]

##### 2024

- [2024] **GQWformer: A Quantum-based Transformer for Graph Representation Learning** [[paper](https://arxiv.org/abs/2412.02285)]
- [2024] **Ister: Linear Transformer for Efficient Multivariate Time Series Forecasting** [[paper](https://arxiv.org/abs/2412.18798)] [[code](https://github.com/macovaseas/Ister)]
- [2024] **Token Statistics Transformer: Linear-Time Attention via Variational Rate Reduction** [[paper](https://arxiv.org/abs/2412.17810)] [[code](https://github.com/RobinWu218/ToST)]
- [2024] **Towards understanding how attention mechanism works in deep learning** [[paper](https://arxiv.org/abs/2412.18288)]
- [2024] **Unified Local and Global Attention Interaction Modeling for Vision Transformers** [[paper](https://arxiv.org/abs/2412.18778)]
- [2024] **VSFormer: Value and Shape-Aware Transformer with Prior-Enhanced Self-Attention for Multivariate Time Series Classification** [[paper](https://arxiv.org/abs/2412.16515)]
- [2024] **Hymba: A Hybrid-head Architecture for Small Language Models** [[paper](https://arxiv.org/abs/2411.13676)]
- [2024] **Spatially Constrained Transformer with Efficient Global Relation Modelling for Spatio-Temporal Prediction** [[paper](https://arxiv.org/abs/2411.06836)]
- [2024] **InAttention: Linear Context Scaling for Transformers** [[paper](https://arxiv.org/abs/2410.07063)]
- [2024] **Quadratic Gating Mixture of Experts: Statistical Insights into Self-Attention** [[paper](https://arxiv.org/abs/2410.11222)]
- [2024] **A Self-attention Residual Convolutional Neural Network for Health Condition Classification of Cow Teat Images** [[paper](https://arxiv.org/abs/2409.19963)]
- [2024] **An Analog and Digital Hybrid Attention Accelerator for Transformers with Charge-based In-memory Computing** [[paper](https://arxiv.org/abs/2409.04940)]
- [2024] **Self-attention as an attractor network: transient memories without backpropagation** [[paper](https://arxiv.org/abs/2409.16112)]
- [2024] **Sequential Recommendation via Adaptive Robust Attention with Multi-dimensional Embeddings** [[paper](https://arxiv.org/abs/2409.05022)]
- [2024] **SAMSA: Efficient Transformer for Many Data Modalities** [[paper](https://arxiv.org/abs/2408.05391)] [[code](https://github.com/HySonLab/SAMSA)]
- [2024] **Attention Based Simple Primitives for Open World Compositional Zero-Shot Learning** [[paper](https://arxiv.org/abs/2407.13715)]
- [2024] **Clustering in pure-attention hardmax transformers and its role in sentiment analysis** [[paper](https://arxiv.org/abs/2407.01602)]
- [2024] **Loki: Low-rank Keys for Efficient Sparse Attention** [[paper](https://arxiv.org/abs/2406.02542)]
- [2024] **Rethinking Spatio-Temporal Transformer for Traffic Prediction:Multi-level Multi-view Augmented Learning Framework** [[paper](https://arxiv.org/abs/2406.11921)]
- [2024] **SiT: Symmetry-Invariant Transformers for Generalisation in Reinforcement Learning** [[paper](https://arxiv.org/abs/2406.15025)]
- [2024] **Unveiling the Hidden Structure of Self-Attention via Kernel Principal Component Analysis** *NeurIPS 2024. The code is available at https* [[paper](https://arxiv.org/abs/2406.13762)]
- [2024] **Enhancing Transformer-based models for Long Sequence Time Series Forecasting via Structured Matrix** [[paper](https://arxiv.org/abs/2405.12462)]
- [2024] **Positional Knowledge is All You Need: Position-induced Transformer (PiT) for Operator Learning** [[paper](https://arxiv.org/abs/2405.09285)]
- [2024] **Spatio-temporal Attention-based Hidden Physics-informed Neural Network for Remaining Useful Life Prediction** [[paper](https://arxiv.org/abs/2405.12377)]
- [2024] **BERT-LSH: Reducing Absolute Compute For Attention** [[paper](https://arxiv.org/abs/2404.08836)] [[code](https://github.com/leo4life2/algoml-final)]
- [2024] **CUE-Net: Violence Detection Video Analytics with Spatial Cropping, Enhanced UniformerV2 and Modified Efficient Additive Attention** [[paper](https://arxiv.org/abs/2404.18952)]
- [2024] **Hierarchical Attention Models for Multi-Relational Graphs** [[paper](https://arxiv.org/abs/2404.09365)]
- [2024] **Mechanics of Next Token Prediction with Self-Attention** [[paper](https://arxiv.org/abs/2403.08081)]
- [2024] **Quantum Mixed-State Self-Attention Network** [[paper](https://arxiv.org/abs/2403.02871)]
- [2024] **SpikingResformer: Bridging ResNet and Vision Transformer in Spiking Neural Networks** [[paper](https://arxiv.org/abs/2403.14302)]
- [2024] **CAST: Clustering Self-Attention using Surrogate Tokens for Efficient Transformers** [[paper](https://arxiv.org/abs/2402.04239)]
- [2024] **FAST: Factorizable Attention for Speeding up Transformers** [[paper](https://arxiv.org/abs/2402.07901)]
- [2024] **From Self-Attention to Markov Models: Unveiling the Dynamics of Generative Transformers** [[paper](https://arxiv.org/abs/2402.13512)]
- [2024] **Investigating Out-of-Distribution Generalization of GNNs: An Architecture Perspective** [[paper](https://arxiv.org/abs/2402.08228)]
- [2024] **Powerformer: A Section-adaptive Transformer for Power Flow Adjustment** [[paper](https://arxiv.org/abs/2401.02771)]

##### 2023

- [2023] **Delving Deeper Into Astromorphic Transformers** [[paper](https://arxiv.org/abs/2312.10925)]
- [2023] **Graph Convolutions Enrich the Self-Attention in Transformers!** [[paper](https://arxiv.org/abs/2312.04234)]
- [2023] **Linear Log-Normal Attention with Unbiased Concentration** [[paper](https://arxiv.org/abs/2311.13541)]
- [2023] **p-Laplacian Transformer** [[paper](https://arxiv.org/abs/2311.03235)]
- [2023] **A Language Model with Limited Memory Capacity Captures Interference in Human Sentence Processing** [[paper](https://arxiv.org/abs/2310.16142)]
- [2023] **AGaLiTe: Approximate Gated Linear Transformers for Online Reinforcement Learning** [[paper](https://arxiv.org/abs/2310.15719)]
- [2023] **American Option Pricing using Self-Attention GRU and Shapley Value Interpretation** [[paper](https://arxiv.org/abs/2310.12500)]
- [2023] **Perceiver-based CDF Modeling for Time Series Forecasting** [[paper](https://arxiv.org/abs/2310.01720)]
- [2023] **SignGT: Signed Attention-based Graph Transformer for Graph Representation Learning** [[paper](https://arxiv.org/abs/2310.11025)]
- [2023] **Transformers for scientific data: a pedagogical review for astronomers** [[paper](https://arxiv.org/abs/2310.12069)]
- [2023] **CoCA: Fusing Position Embedding with Collinear Constrained Attention in Transformers for Long Context Window Extending** [[paper](https://arxiv.org/abs/2309.08646)] [[code](https://github.com/codefuse-ai/Collinear-Constrained-Attention)]
- [2023] **Multi-Dimensional Hyena for Spatial Inductive Bias** [[paper](https://arxiv.org/abs/2309.13600)]
- [2023] **SAF-Net: Self-Attention Fusion Network for Myocardial Infarction Detection using Multi-View Echocardiography** [[paper](https://arxiv.org/abs/2309.15520)]
- [2023] **Trading-off Mutual Information on Feature Aggregation for Face Recognition** [[paper](https://arxiv.org/abs/2309.13137)]

##### 2017

- [2017] **Attention is All You Need** [[paper](https://arxiv.org/abs/1706.03762)]

[⬆ Back to top](#paper-list)

#### Foveated Vision

##### 2026

- [2026] **GVT3D: Gesture-Vision-Text Token Enrichment for 3D Embodied Reference Understanding** [[paper](https://arxiv.org/abs/2611.04422)]
- [2026] **Adaptive Observation Control for Active Visual Recognition** [[paper](https://arxiv.org/abs/2610.19624)] [[code](https://github.com/GZHU-DVL/LI-Dikai)]
- [2026] **FoAViS: Analyzing Learned Fixation Strategies in a Foveated Active Vision System** [[paper](https://arxiv.org/abs/2610.41987)]
- [2026] **Foveated Compression: Selective High-Resolution Preservation for Token-Efficient VLMs** [[paper](https://arxiv.org/abs/2610.07729)]
- [2026] **Point-Focused Attention Meets Context-Scan State Space: Robust Biological Visual Perception for Point Cloud Representation** [[paper](https://arxiv.org/abs/2610.11342)]
- [2026] **The Answer Knows Where to Look: Zooming before MLLMs Answer under Visual-Token Budgets** [[paper](https://arxiv.org/abs/2610.32664)]
- [2026] **Efficient Semantic Understanding from Digital Foveation** *ECCV 2026* [[paper](https://arxiv.org/abs/2609.04088)]
- [2026] **FAVE: Foveated Adaptive Visual Encoding for Efficient Fine-Grained Visual Understanding** [[paper](https://arxiv.org/abs/2609.04392)]
- [2026] **The Earth in One Gaze: Training-Free Active Focus for UHR Remote Sensing Understanding** [[paper](https://arxiv.org/abs/2609.31747)]
- [2026] **TryOnReward: Learning Foveated Consistency for Reinforcement Fine-Tuning of Virtual Try-On** [[paper](https://arxiv.org/abs/2609.13259)]
- [2026] **Foveated Probes Recover Localized Binding Information in Vision Foundation Models** [[paper](https://arxiv.org/abs/2608.00726)]
- [2026] **HiResNets: Native Full-HD Video Recognition with Foveal Residual Streams** [[paper](https://arxiv.org/abs/2608.02140)]
- [2026] **Matched Outcomes, Divergent Gaze: How Foveated MLLMs Search Compared to Humans** *ECCV 2026. 12 pages main text* [[paper](https://arxiv.org/abs/2608.16514)]
- [2026] **Foveation-Guided Dynamic Token Selection for Robust and Efficient Vision Transformers** [[paper](https://arxiv.org/abs/2607.09480)]
- [2026] **On Locality and Length Generalization in Visual Reasoning** *ECCV 2026* [[paper](https://arxiv.org/abs/2607.09061)]
- [2026] **Double-Helix Vision (DH-V2): A Geometry-Based Visual Sampler for Bandwidth-Constrained Perception** [[paper](https://arxiv.org/abs/2606.14773)]
- [2026] **Learning to Adaptively Allocate Gaussians for Arbitrary-Scale Image Super-Resolution** [[paper](https://arxiv.org/abs/2606.29400)]
- [2026] **Policy-based Foveated Imaging and Perception** [[paper](https://arxiv.org/abs/2606.02565)]
- [2026] **Shear-Free Viewport Magnification for 360-Degree via Spherical Mobius Boosts** [[paper](https://arxiv.org/abs/2606.20684)]
- [2026] **SIMON: Saliency-aware Integrative Multi-view Object-centric Neural Decoding** [[paper](https://arxiv.org/abs/2605.00401)] [[code](https://github.com/simonlink666/SIMON)]
- [2026] **Visual Text Compression as Measure Transport** [[paper](https://arxiv.org/abs/2605.06708)]
- [2026] **Why We Look Where We Look: Emergent Human-like Fixations of a Foveated Visual Language Model Maximizing Scene Understanding** [[paper](https://arxiv.org/abs/2605.17823)]
- [2026] **Cost-Efficient Multi-Scale Fovea for Semantic-Based Visual Search Attention** [[paper](https://arxiv.org/abs/2604.03836)]
- [2026] **Foveated Reasoning: Stateful, Action-based Visual Focusing for Vision-Language Models** [[paper](https://arxiv.org/abs/2604.21079)]
- [2026] **Foveated Diffusion: Efficient Spatially Adaptive Image and Video Generation** [[paper](https://arxiv.org/abs/2603.23491)]
- [2026] **LLMind: Bio-inspired Training-free Adaptive Visual Representations for Vision-Language Models** [[paper](https://arxiv.org/abs/2603.14882)]
- [2026] **FOVI: A biologically-inspired foveated interface for deep vision models** [[paper](https://arxiv.org/abs/2602.03766)] [[code](https://github.com/nblauch/fovi)] [[project](https://huggingface.co/fovi-pytorch)]
- [2026] **Gaze Prediction in Virtual Reality Without Eye Tracking Using Visual and Head Motion Cues** [[paper](https://arxiv.org/abs/2601.18372)]
- [2026] **Generating metamers of human scene understanding** [[paper](https://arxiv.org/abs/2601.11675)]
- [2026] **Hybrid Foveated Path Tracing with Peripheral Gaussians for Immersive Anatomy** [[paper](https://arxiv.org/abs/2601.22026)]

##### 2025

- [2025] **Artificial Microsaccade Compensation: Stable Vision for an Ornithopter** [[paper](https://arxiv.org/abs/2512.03995)]
- [2025] **3D4D: An Interactive, Editable, 4D World Model via 3D Video Generation** [[paper](https://arxiv.org/abs/2511.08536)] [[project](https://yunhonghe1021.github.io/NOVA/)]
- [2025] **Foveation Improves Payload Capacity in Steganography** [[paper](https://arxiv.org/abs/2510.13151)]
- [2025] **Gaze on the Prize: Shaping Visual Attention with Return-Guided Contrastive Learning** [[paper](https://arxiv.org/abs/2510.08442)]
- [2025] **Simulated Cortical Magnification Supports Self-Supervised Object Learning** [[paper](https://arxiv.org/abs/2509.15751)]
- [2025] **GazeProphet: Software-Only Gaze Prediction for VR Foveated Rendering** [[paper](https://arxiv.org/abs/2508.13546)]
- [2025] **A3FR: Agile 3D Gaussian Splatting with Incremental Gaze Tracked Foveated Rendering in Virtual Reality** [[paper](https://arxiv.org/abs/2507.04147)]
- [2025] **Look, Focus, Act: Efficient and Robust Robot Learning via Human Gaze and Foveated Vision Transformers** [[paper](https://arxiv.org/abs/2507.15833)] [[project](https://soltanilara.github.io/giava/)]
- [2025] **Egocentric Event-Based Vision for Ping Pong Ball Trajectory Prediction** [[paper](https://arxiv.org/abs/2506.07860)]
- [2025] **EyeNavGS: A 6-DoF Navigation Dataset and Record-n-Replay Software for Real-World 3DGS Scenes in VR** [[paper](https://arxiv.org/abs/2506.02380)] [[project](https://symmru.github.io/EyeNavGS/)]
- [2025] **Reading in the Dark with Foveated Event Vision** [[paper](https://arxiv.org/abs/2506.06918)]
- [2025] **Segment This Thing: Foveated Tokenization for Efficient Point-Prompted Segmentation** [[paper](https://arxiv.org/abs/2506.11131)]
- [2025] **Fovea Stacking: Imaging with Dynamic Localized Aberration Correction** [[paper](https://arxiv.org/abs/2506.00716)]
- [2025] **Predicting Reaction Time to Comprehend Scenes with Foveated Scene Understanding Maps** [[paper](https://arxiv.org/abs/2505.12660)]
- [2025] **VRSplat: Fast and Robust Gaussian Splatting for Virtual Reality** [[paper](https://arxiv.org/abs/2505.10144)]
- [2025] **Foveated Instance Segmentation** [[paper](https://arxiv.org/abs/2503.21854)]
- [2025] **Frequency-Aware Gaussian Splatting Decomposition** [[paper](https://arxiv.org/abs/2503.21226)]
- [2025] **Visual Acuity Consistent Foveated Rendering towards Retinal Resolution** [[paper](https://arxiv.org/abs/2503.23410)]
- [2025] **Towards Understanding Depth Perception in Foveated Rendering** [[paper](https://arxiv.org/abs/2501.18635)]

##### 2024

- [2024] **FovealNet: Advancing AI-Driven Gaze Tracking Solutions for Optimized Foveated Rendering System Performance in Virtual Reality** [[paper](https://arxiv.org/abs/2412.10456)]
- [2024] **FoveaSPAD: Exploiting Depth Priors for Adaptive and Efficient Single-Photon 3D Imaging** [[paper](https://arxiv.org/abs/2412.02052)]
- [2024] **Gazing at Rewards: Eye Movements as a Lens into Human and AI Decision-Making in Hybrid Visual Foraging** [[paper](https://arxiv.org/abs/2411.09176)] [[code](https://github.com/ZhangLab-DeepNeuroCogLab/visual-forager)]
- [2024] **BOXR: Body and head motion Optimization framework for eXtended Reality** [[paper](https://arxiv.org/abs/2410.13084)]
- [2024] **VR-Splatting: Foveated Radiance Field Rendering via 3D Gaussian Splatting and Neural Points** [[paper](https://arxiv.org/abs/2410.17932)] [[project](https://lfranke.github.io/vr_splatting)]
- [2024] **A Robotics-Inspired Scanpath Model Reveals the Importance of Uncertainty and Semantic Object Cues for Gaze Guidance in Dynamic Scenes** [[paper](https://arxiv.org/abs/2408.01322)]
- [2024] **FovEx: Human-Inspired Explanations for Vision Transformers and Convolutional Neural Networks** [[paper](https://arxiv.org/abs/2408.02123)]
- [2024] **Learned Single-Pass Multitasking Perceptual Graphics for Immersive Displays** [[paper](https://arxiv.org/abs/2408.07836)]
- [2024] **Object recognition in primates: What can early visual areas contribute?** [[paper](https://arxiv.org/abs/2407.04816)]
- [2024] **On Inherent Adversarial Robustness of Active Vision Systems** [[paper](https://arxiv.org/abs/2404.00185)]
- [2024] **Towards Two-Stream Foveation-based Active Vision Learning** [[paper](https://arxiv.org/abs/2403.15977)]
- [2024] **Foveated Retinotopy Improves Classification and Localization in Convolutional Neural Networks** [[paper](https://arxiv.org/abs/2402.15480)]

##### 2023

- [2023] **Foveation in the Era of Deep Learning** [[paper](https://arxiv.org/abs/2312.01450)]

[⬆ Back to top](#paper-list)

### Evaluation & Benchmarks

#### Benchmark Datasets

##### 2018

- [2018] **GazeCom: Gaze Following Dataset and Benchmark** [[paper](https://arxiv.org/abs/1808.04863)]

##### 2015

- [2015] **MPIIGaze: Real World Dataset for Appearance-Based Gaze Estimation** [[paper](https://github.com/mpii-gaze/mpii-gaze)]

[⬆ Back to top](#paper-list)

### Surveys & Reviews

#### Eye Tracking Devices

##### 2025

- [2025] **Data Management Plan** *CORDIS* [[paper](https://ec.europa.eu/research/participants/documents/downloadPublic?documentIds=080166e51ddd1835&appId=PPGMS)]

##### 2024

- [2024] **Eye-tracking on virtual reality: a survey** *Virtual Reality* [[paper](https://doi.org/10.1007/s10055-023-00903-y)]

[⬆ Back to top](#paper-list)

#### Calibration Methods

##### 2026

- [2026] **Sign Language Translation and Extended Reality for Accessible Communication** *Preprints.org* [[paper](https://doi.org/10.20944/preprints202612.0140.v1)]
- [2026] **Geovisualization of climate change in Central Europe : an interactive dashboard in the Esri environment using Copernicus data** *ePLUS* [[paper](https://resolver.obvsg.at/urn:nbn:at:at-ubs:1-69059)]

[⬆ Back to top](#paper-list)

#### Infrared-Based Tracking

##### 2025

- [2025] **Compassion Matters! 2024 ABA Presidential Address** *Journal of Burn Care & Research* [[paper](https://doi.org/10.1093/jbcr/iraf043)]
- [2025] **Alienation of the role of AI counselling robots in the emotional accompaniment of left-behind adolescents** *Current Opinion in Psychiatry* [[paper](https://doi.org/10.1097/01.yco.0001119092.81330.18)]
- [2025] **Meeting Abstracts: International Conference on Psychiatry and Neurorestoratology (ICPN) 2024** *Current Opinion in Psychiatry* [[paper](https://doi.org/10.1097/01.yco.0001123740.02763.32)]

##### 2024

- [2024] **Empowering optometrists with evidence: The American Academy of Optometry and Cochrane Eyes and Vision Educational Program** *Optometry and Vision Science* [[paper](https://doi.org/10.1097/opx.0000000000002198)]
- [2024] **A systematic review and research challenges on phishing cyberattacks from an electroencephalography and gaze-based perspective** *Personal and Ubiquitous Computing* [[paper](https://doi.org/10.1007/s00779-024-01794-9)]

##### 2023

- [2023] **Hot Topic “My Fandom &gt; Your Fandom” t-shirt** [[paper](https://doi.org/10.3998/mpub.12315327.cmp.7)]

[⬆ Back to top](#paper-list)

#### Literature Review

##### 2025

- [2025] **Enhancing Online Learning by Integrating Biosensors and Multimodal Learning Analytics for Detecting and Predicting Student Behavior: A Review** [[paper](https://arxiv.org/abs/2509.07742)]
- [2025] **Event-Based Eye Tracking. 2025 Event-based Vision Workshop** [[paper](https://arxiv.org/abs/2504.18249)]

##### 2024

- [2024] **Event-Based Eye Tracking. AIS 2024 Challenge Survey** [[paper](https://arxiv.org/abs/2404.11770)]

##### 2019

- [2019] **A Review of Eye Tracking for Human-Computer Interaction** [[paper](https://doi.org/10.1145/3334480)]

##### 2012

- [2012] **Eye Tracking Methodology: Theory and Practice** [[paper](https://link.springer.com/book/10.1007/978-1-4419-9673-7)]

[⬆ Back to top](#paper-list)

#### State of the Art

##### 2017

- [2017] **Advances in Eye Movement Research: Trends from the Past, Gaze toward the Future** [[paper](https://doi.org/10.1007/978-3-319-66774-6)]

[⬆ Back to top](#paper-list)

<!-- END PAPER LIST -->

<!-- BEGIN CORPUS STATISTICS -->

## 📊 Corpus Statistics

**2085 papers** across **9 categories**.  
Sources: **arXiv** 1802 (86%).  

### Top categories

| Category | Papers | Recent | |
|----------|--------|--------|-|
| ml-ai | **690** | 406 | ████████████ |
| psychology | **412** | 242 | ███████░░░░░ |
| applications | **284** | 104 | █████░░░░░░░ |
| hardware | **244** | 109 | ████░░░░░░░░ |
| algorithms | **186** | 65 | ███░░░░░░░░░ |
| hci | **168** | 62 | ███░░░░░░░░░ |
| vr-ar | **83** | 25 | █░░░░░░░░░░░ |
| survey | **16** | 2 | █░░░░░░░░░░░ |
| evaluation | **2** | 0 | █░░░░░░░░░░░ |

### By year

| Year | Papers | |
|------|--------|-|
| 2002 | 1 | █░░░░░░░░░░░ |
| 2004 | 1 | █░░░░░░░░░░░ |
| 2005 | 1 | █░░░░░░░░░░░ |
| 2006 | 1 | █░░░░░░░░░░░ |
| 2009 | 1 | █░░░░░░░░░░░ |
| 2012 | 3 | █░░░░░░░░░░░ |
| 2014 | 2 | █░░░░░░░░░░░ |
| 2015 | 3 | █░░░░░░░░░░░ |
| 2016 | 1 | █░░░░░░░░░░░ |
| 2017 | 3 | █░░░░░░░░░░░ |
| 2018 | 4 | █░░░░░░░░░░░ |
| 2019 | 3 | █░░░░░░░░░░░ |
| 2020 | 1 | █░░░░░░░░░░░ |
| 2021 | 2 | █░░░░░░░░░░░ |
| 2022 | 3 | █░░░░░░░░░░░ |
| 2023 | 88 | █░░░░░░░░░░░ |
| 2024 | 433 | █████░░░░░░░ |
| 2025 | 584 | ███████░░░░░ |
| 2026 | 950 | ████████████ |

### Momentum (hottest categories)

| Category | Total | Rate | Recent | Score |
|----------|-------|------|--------|-------|
| Ml Ai | 690 | 33.8/mo | 59% | 266 |
| Psychology | 412 | 20.2/mo | 59% | 231 |
| Hardware | 244 | 9.1/mo | 45% | 115 |
| Algorithms | 186 | 5.4/mo | 35% | 55 |
| Hci | 168 | 5.2/mo | 37% | 37 |
| Applications | 284 | 8.7/mo | 37% | 28 |
| Vr Ar | 83 | 2.1/mo | 30% | 23 |
| Evaluation | 2 | 0.0/mo | 0% | 0 |
| Survey | 16 | 0.2/mo | 12% | -54 |

### Trending keywords

| Keyword | Papers | Burst |
|---------|--------|-------|
| transformer attention | 20 | 1.52 |
| oculomotor | 11 | 1.13 |
| scanpath | 18 | 1.09 |
| gaze synthesis | 1 | 1.03 |
| visual attention | 48 | 1.02 |
| attention mechanism | 173 | 1.01 |
| fixation | 53 | 0.98 |
| saccade | 14 | 0.9 |

### Top venues

| Venue | Papers |
|-------|--------|
| Zenodo (CERN European Organization for Nuclear Research) | 10 |
| NeurIPS 2026 | 7 |
| Communications in computer and information science | 5 |
| International Journal for Research in Applied Science and Engineering Technology | 4 |
| ECCV 2024 | 3 |
| CVPR 2026 | 3 |
| CRC Press eBooks | 3 |
| INTERANTIONAL JOURNAL OF SCIENTIFIC RESEARCH IN ENGINEERING AND MANAGEMENT | 3 |
| International Scientific Journal of Engineering and Management | 3 |
| Open Science Framework | 3 |

### Research gaps (thinnest cells)

| Cell | Papers |
|------|--------|
| `survey/state-of-the-art` | 1 |
| `applications/marketing` | 1 |
| `vr-ar/foveated-rendering` | 1 |
| `ml-ai/gaze-estimation` | 1 |
| `psychology/visual-perception` | 1 |

*Generated 2026-12 by `scripts/standard_stats.py`.*

<!-- END CORPUS STATISTICS -->

## 📖 Citation

If you use this skeleton for a project, please cite:

```bibtex
@misc{skeleton-research,
  author = {Weiß, Tobias},
  title = {Research Corpus Skeleton: Data-Driven Agentic Literature Review},
  year = {2026},
  publisher = {GitHub},
  url = {https://github.com/tobias-weiss-ai-xr/skeleton-research}
}
```

## 📄 License

MIT — see [LICENSE](LICENSE).
