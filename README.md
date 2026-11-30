# Iliya Angelov Radulov

**Materials physicist, currently learning to automate his own old job.**

[![Portfolio](https://img.shields.io/badge/Portfolio-iliya--radulov.github.io-orange)](https://iliya-radulov.github.io/)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-iliyaradulov-0A66C2?logo=linkedin&logoColor=white)](https://www.linkedin.com/in/iliyaradulov/)
[![Codeberg](https://img.shields.io/badge/Codeberg-iliya--radulov-blue?logo=codeberg)](https://codeberg.org/iliya-radulov)
[![ORCID](https://img.shields.io/badge/ORCID-0000--0001--8943--5083-A6CE39?logo=orcid&logoColor=white)](https://orcid.org/0000-0001-8943-5083)
[![Google Scholar](https://img.shields.io/badge/Google%20Scholar-profile-4285F4?logo=googlescholar&logoColor=white)](https://scholar.google.com/citations?user=iBSuLZwAAAAJ&hl=en)
[![Zenodo](https://img.shields.io/badge/Zenodo-publications-1682D4?logo=zenodo&logoColor=white)](https://zenodo.org/search?q=creators.orcid%3A%220000-0001-8943-5083%22)

**Status:** updated 30 November 2026. Fifteen preprints are published on Zenodo; the DOIs below are the permanent references.

---

## What this is, in plain language

I have spent 25+ years in physics and materials science: synthesis, characterization and experimental automation, mostly done by hand. Since 2026 I have been retraining in Python, data science and robotics. These are tools for one goal: closing the loop between materials prediction, synthesis and characterization.

Two tracks run in parallel:

- **Alloy lab database.** Open-source data infrastructure for alloy synthesis research: a relational database, composition screening, literature cross-checks, validated pipelines for XRD, VSM and SEM data, retrieval-augmented literature advice and CALPHAD feasibility screening with stated stop rules. Stages 1 to 5 are published; the final course project, *Closing the Loop*, ties the stages together.
- **Robot learning lab.** A self-built SO-101 arm trained with imitation learning (ACT) and then with SmolVLA, with its failures measured and written up rather than hidden. The latest paper is about checking the setup before blaming the model.

Both tracks are infrastructure. Connecting them to real materials synthesis has not been done yet, and I try to say so plainly.

## Publications

All papers are on Zenodo. The full list, with PDFs, is on the [Manuscripts page](https://iliya-radulov.github.io/manuscripts/manuscripts.html).

| Paper | Topic | DOI |
|---|---|---|
| Before Blaming the Model: Four Checks from What Looked Like Language Collapse in a Multi-Task SmolVLA | Robotics | [10.5281/zenodo.24658633](https://doi.org/10.5281/zenodo.24658633) |
| Getting SmolVLA to Run on a Low-Cost Arm: Training, Remote Inference, and a First Language-Conditioning Probe | Robotics | [10.5281/zenodo.23919529](https://doi.org/10.5281/zenodo.23919529) |
| Field Notes from a Low-Cost Robot Learning Lab: Hardware Churn, Software Whiplash, and What Actually Went Wrong | Robotics | [10.5281/zenodo.23259697](https://doi.org/10.5281/zenodo.23259697) |
| Distribution Mismatch, Lighting, and Background Generalization in a Low-Cost Imitation-Learning Pick-and-Place Policy | Robotics | [10.5281/zenodo.23212209](https://doi.org/10.5281/zenodo.23212209) |
| When Does a Trigger Reach a Robot Policy? Architecture, Fine-Tuning, and a Correctly Targeted Visual Backdoor | Robotics | [10.5281/zenodo.23143960](https://doi.org/10.5281/zenodo.23143960) |
| Alloy Database, Stage 5: A screening threshold with its scatter band | Alloy database | [10.5281/zenodo.24516682](https://doi.org/10.5281/zenodo.24516682) |
| Alloy Database, Stage 4, paper 3: Rebuilding a published description from its printed tables | Alloy database | [10.5281/zenodo.24515016](https://doi.org/10.5281/zenodo.24515016) |
| Alloy Database, Stage 4, paper 2: Stop rules written down before the answer | Alloy database | [10.5281/zenodo.24501700](https://doi.org/10.5281/zenodo.24501700) |
| Alloy Database, Stage 4, paper 1: An ensemble of open binary CALPHAD assessments quantifies the Nd₂Fe₁₄B feasibility threshold | Alloy database | [10.5281/zenodo.24039883](https://doi.org/10.5281/zenodo.24039883) |
| Alloy Database, Stage 3: Retrieval-Augmented Literature Advice and CALPHAD Feasibility Screening | Alloy database | [10.5281/zenodo.23666936](https://doi.org/10.5281/zenodo.23666936) |
| Alloy Database, Stage 2: Validated Multi-Instrument Characterization Pipelines | Alloy database | [10.5281/zenodo.23499416](https://doi.org/10.5281/zenodo.23499416) |
| Alloy Database, Stage 1: Composition Screening and Literature Cross-Referencing | Alloy database | [10.5281/zenodo.23156552](https://doi.org/10.5281/zenodo.23156552) |
| Retraining Matters More Than the Model: Day-Ahead Price Forecasting for Germany with Grid-Operator Data | Data science | [10.5281/zenodo.24082560](https://doi.org/10.5281/zenodo.24082560) |
| Eight Years Dead, One Week to Bring Back: Revival of a Makeblock Laser Plotter | Maker | [10.5281/zenodo.23207105](https://doi.org/10.5281/zenodo.23207105) |

## Projects

- [**Current projects**](https://iliya-radulov.github.io/projects/active/active.html): the alloy database, the SO-101 arm and its roadmap, data poisoning on a robot arm.
- [**Recent projects**](https://iliya-radulov.github.io/projects/recent/recent.html): the AIY Voice and Vision kits, Azure vs. open-source pipelines, Liane's Library.
- [**What I tinker with**](https://iliya-radulov.github.io/fragments/tinkering/tinkering.html): small tools and experiments, such as the Useless Tools, the Odenwald Monitor and Origin Data Rescue.
- [**Former projects**](https://iliya-radulov.github.io/projects/former/former.html): data analytics case studies and years of maker builds.
- [**Fragments**](https://iliya-radulov.github.io/fragments/active_fragments/active_fragments.html): shorter opinion pieces and ideas.

## Code

Software is released under the MIT licence. Where a tool was built with AI help, I say so.

| Repository | What it is | DOI |
|---|---|---|
| [my_db_project](https://github.com/iliya-radulov/my_db_project) | The alloy lab database: schema, calculators, characterization pipelines | [10.5281/zenodo.23155920](https://doi.org/10.5281/zenodo.23155920) |
| [UselessTools](https://github.com/iliya-radulov/UselessTools) | My personal toolbox of small scripts I use all the time: PDF viewer, image tools (Pillow), web scrapers, book analyzer, diagram-to-Mermaid converter, string art. Built with AI help (Claude) | [10.5281/zenodo.23153750](https://doi.org/10.5281/zenodo.23153750) |
| [origin_data_rescue](https://github.com/iliya-radulov/origin_data_rescue) | Recovers data from Origin project files (opj, opju) as CSV. Early and experimental | [10.5281/zenodo.24630331](https://doi.org/10.5281/zenodo.24630331) |
| [odenwald-monitor](https://github.com/iliya-radulov/odenwald-monitor) | Live map of 30 stations on five Odenwald rail lines, with delays and weather risk | [10.5281/zenodo.24631020](https://doi.org/10.5281/zenodo.24631020) |
| [lianes_lib_project](https://github.com/iliya-radulov/lianes_lib_project) | A library database in MySQL and Python with a Streamlit app, grown from a course assignment. Built with AI help (Claude) | [10.5281/zenodo.24695372](https://doi.org/10.5281/zenodo.24695372) |

## Background

- **Data Science and AI, WBS Coding School (Berlin), 2026–March 2027:** one-year intensive course, including a two-month practical internship. Some of my projects here come from the course, others are private.
- **PhD, Condensed Matter Physics:** Institute of Solid State Physics, Bulgarian Academy of Sciences (magnetic properties of rare-earth manganites)
- **MSc, Radiophysics and Electronics:** Sofia University "St. Kliment Ohridski"
- **Marie Curie Postdoctoral Fellowship:** IESL-FORTH, strongly correlated electronic systems
- **Postdoctoral Researcher:** TU Darmstadt, Functional Materials Lab
- **Senior Researcher:** Fraunhofer IWKS, functional materials R&D
- Research areas: magnetocaloric materials, magnetic and multiferroic oxides, structure–property relationships, lab-to-pilot-scale upscaling

**Toolbox:** Linux · Python · SQL · PostgreSQL · Docker · Git · LaTeX · LeRobot

## Where this is going

- ML-assisted prediction of materials synthesis routes
- Assisted and automated characterization, starting where I already know the physics
- Eventually, a closed loop between prediction, synthesis and characterization

The arm does autonomous pick-and-place in my lab, and the database has validated characterization pipelines and CALPHAD feasibility screening. Neither has yet been applied to a real materials synthesis problem. That is the next step.

## Contact

[Portfolio](https://iliya-radulov.github.io/) · [LinkedIn](https://www.linkedin.com/in/iliyaradulov/) · [Codeberg](https://codeberg.org/iliya-radulov) · [ORCID](https://orcid.org/0000-0001-8943-5083) · [Google Scholar](https://scholar.google.com/citations?user=iBSuLZwAAAAJ&hl=en) · [Zenodo](https://zenodo.org/search?q=creators.orcid%3A%220000-0001-8943-5083%22) · iliyaradulov@gmail.com

Based in Bad König, Germany.
