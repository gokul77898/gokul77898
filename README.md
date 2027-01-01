<p align="center">
  <img src="./assets/hero.svg" width="100%" alt="Gokul — Adaptive intelligence and systems engineering"/>
</p>

<p align="center">
  <a href="https://github.com/gokul77898/Synelra-">Research</a> &nbsp; · &nbsp;
  <a href="https://syntrum-research-board.slatestrawberry129.chatgpt.site">Research dashboard</a> &nbsp; · &nbsp;
  <a href="#featured-projects">Featured projects</a> &nbsp; · &nbsp;
  <a href="./TECHNICAL_NOTES.md">Technical notes</a> &nbsp; · &nbsp;
  <a href="./PROJECTS.md">Project directory</a> &nbsp; · &nbsp;
  <a href="#collaboration">Collaboration</a>
</p>

## Research direction

I'm exploring how intelligent systems can **learn from experience, retain useful knowledge and adapt to unfamiliar situations**. My work spans brain-inspired learning mechanisms, autonomous software agents, legal intelligence, and applied engineering.

<p align="center">
  <img src="./assets/research-map.svg" width="100%" alt="Synelra, Omilos and applied AI research directions"/>
</p>

<p align="center">
  <img src="./assets/evidence.svg" width="100%" alt="Selected documented research and live integration evidence"/>
</p>

## SYNELRA / brain-inspired learning

[**Research repository →**](https://github.com/gokul77898/Synelra-)

A small experimental learner exploring local reward-modulated plasticity, autonomous structural changes and continual learning without backpropagation in the tested controller. The goal is to discover learning mechanisms that reuse experience efficiently, not to claim human-like intelligence or a finished frontier model.

### Latest research — January 1, 2027

| Reported experimental finding | Scope |
| :-- | :-- |
| **919 vs 2,250 interactions** to acquire related D | U11.6: 59.2% fewer actions using A/B/C experience versus fresh; equal D exposure, 16 seeds |
| **90.46%, 89.33%, 89.25%, 89.94%** | U11.6 final held scores for A/B/C/D; 77/96 four-skill endpoint passes, 62/96 strict histories |
| **77/96 vs 0/96** all-four endpoints | Matched exploratory tiny Transformer comparator, six ABC→D orders; not independent replication |
| **89.31% vs 59.88%** on D | SYNELRA vs tiny Transformer last 100 training encounters after related ABC experience, 16 matched trials |
| **51/52** historical development requirements | U12 STOP: one D acquisition mean below 85%; no fresh diagnostic |

Positive related-task transfer is supported in the controlled experiments. **Reliable lifelong retention, generalized learning, independent rewiring benefit and actual compute or energy advantage remain unproven.** Only 4/16 U11.6 seeds met the strict acquisition and retention gate across all six primary orders. The tiny Transformer test used similar active weight counts and matched environment exposure, but did not match full memory or compute and cannot establish universal superiority.

[January 1 research results and charts](https://github.com/gokul77898/Synelra-/tree/main/research/2027-01-01) · [Transformer comparison](https://github.com/gokul77898/Synelra-/blob/main/research/2027-01-01/TRANSFORMER_COMPARISON.md) · [Research dashboard](https://syntrum-research-board.slatestrawberry129.chatgpt.site) · [Reproducibility](https://github.com/gokul77898/Synelra-/blob/main/research/REPRODUCIBILITY.md)

### How the learning architecture is intended to work

<p align="center">
  <img src="./assets/learning-loop.svg" width="100%" alt="Conceptual learning loop: sense, predict, act, evaluate and adapt"/>
</p>

The central hypothesis is that local plasticity and selective structural changes could build useful circuits from experience. The architecture does not yet reliably distinguish genuinely useful past experiences from distracting ones.

### Research evolution (public record)

| Experiment | Question investigated | Reported outcome |
| :-- | :-- | :-- |
| Early prototypes | Can local changes improve behavior? | Feedback learning and structural changes observed |
| U1–U2 | Can one network learn six skills? | Acquisition demonstrated; shared-weight interference identified |
| U3 | Can context protect earlier skills? | Destructive motor interference reduced by 45.2% |
| U4 | Can context emerge from experience? | 62.8% context decoding by decision three, vs 16.7% chance; interference persisted |
| U5.1–U5.2 | Is knowledge forgotten or inaccessible? | Frozen-weight interventions exposed a retrieval bottleneck; clean delays solved, competing cues failed |
| U5.3 | Can the network identify earlier responsible events? | 94.54% controlled identification, but only 53.61% rewarding action |
| U5.4 | Can predictions improve decisions? | Controlled action selection improved at matched exposure; mixed delayed reward regressed |
| U5.5 | Can the network avoid rewarding the wrong event? | Mixed event selection improved; mixed delayed reward 33.26%, no reliable replicated behavioral gain |
| U8–U10.2 | Why do learning and retrieval fail? | Causal diagnostics separated overwrites, wrong paths, incorrect reward timing and observational ambiguity |
| U11–U11.2 | Can related experience help new learning? | Related-task transfer demonstrated; 92/96 U11.2 endpoint histories, strict gate failed |
| U11.3–U11.6 | Can routing and learning remain reliable? | U11.6 preserved transfer and improved selected retrieval failures; strict reliability still failed |
| U12 | Can existing capacity safely absorb conflicts? | Historical gate stopped at 51/52; no fresh evaluation |

[Full January 1 research release](https://github.com/gokul77898/Synelra-/tree/main/research/2027-01-01) · [Earlier research](https://github.com/gokul77898/Synelra-/tree/main/research/2026-12-26)

### Next scientific milestones

- **P0:** retain all previously acquired skills while learning conflicting new skills, across orders and fresh seeds; preserve demonstrated related-task transfer.
- **P1:** validate learning and transfer on unfamiliar task families and compare with strong conventional and continual-learning baselines.
- **P1:** isolate independent rewiring benefit under equal capacity, and measure full compute, memory and energy.
- **P2:** test hardware-realistic constraints in simulation, then consider an FPGA prototype only after the software gates pass.

These are research objectives, not claims that the system already achieves them.

## Featured projects

| Project | What it explores | Status |
| :-- | :-- | :-- |
| [Synelra](https://github.com/gokul77898/Synelra-) | Experience-driven spiking network, local plasticity and continual learning | Research prototype |
| [Omilos Agent](https://github.com/gokul77898/Omilos-Agent) | Resumable tribunal judgment collection, PDF integrity and content deduplication | CESTAT live pipeline tested; daily deployment gated |
| [Omilos Agent 2](https://github.com/gokul77898/omilos-Agent-2) | India-focused legal-topic discovery, verification and Excel reporting | Live pilot; broader coverage pending |
| [Legal Snaps](https://github.com/gokul77898/legal-snaps-) | Editorial legal infographic generation | Application prototype |
| [Omilos RAG](https://github.com/gokul77898/omilos-RAG) | Hybrid retrieval, knowledge graphs and cited document chat | Engineering repository |
| [Omilos Own AI](https://github.com/gokul77898/omilos-real-ai-) | Custom tokenizer, decoder-only Transformer components and training engine | Training stack; no completed training claimed |
| [ClinicalTrialMatchEnv](https://github.com/gokul77898/ClinicalTrialMatchenv) | Clinical-trial matching agent evaluation environment | Research environment, not medical advice |

## Engineering work in detail

| System | Principal architecture | Documented evidence |
| :-- | :-- | :-- |
| Tribunal ingestion | Official discovery → PDF integrity → canonical dedup → S3 → journal | 15 genuine PDFs verified across three tribunals; CESTAT search exercised live |
| Legal-topic intelligence | Source collection → original official document → corroboration → Excel | 53 live social posts, four verified topics, 48 held; no comprehensive coverage claimed |
| Legal infographic engine | Primary legal text → structured claims → source checks → vector typography | Published implementation; editorial validation remains necessary |
| Hybrid RAG | Document parser → embeddings + graph → reranker → cited answer | Documented engineering architecture; no independent accuracy benchmark claimed |
| Model infrastructure | Tokenizer → decoder-only model → training engine | 481.6M target; public release does not claim completed training |

[Read the detailed technical portfolio and limitations →](./TECHNICAL_NOTES.md)

## Project evolution

| Period | Representative public work |
| :-- | :-- |
| 2024–2025 | Early Python and web projects; coding assistants, productivity interfaces and legal AI experiments |
| Early 2026 | Legal model architecture, agent evaluation environment and document retrieval systems |
| Mid 2026 | RAG and OCR systems, applied computing and interface experiments |
| September–October 2026 | Training infrastructure and editorial legal infographic work |
| December 2026 | Synelra neural learning research and live-tested Omilos automation pilots |
| January 2027 | SYNELRA U11.6 retention and transfer diagnostics; matched exploratory Transformer comparison |

## Engineering areas

- **Learning systems:** Python, C++, spiking models, reinforcement learning, temporal memory, experiment design.
- **AI applications:** retrieval and grounding, document processing, agent workflows and evaluation.
- **Software systems:** FastAPI, TypeScript, React, Next.js, SQLite, AWS S3, Git.
- **Exploration:** autonomous navigation simulation, interface prototypes and hardware/software study projects.

[Explore the categorized project directory →](./PROJECTS.md)

## Collaboration

I'm interested in peer collaboration on brain-inspired architectures, continual learning, local learning rules, and controlled benchmarks for memory and transfer. My preference is to start with a concrete, reproducible experiment that both collaborators can inspect, including negative results.

Open a discussion or issue in the relevant project repository. Research software and documentation may have separate licensing terms; consult the individual repository.

<p align="center"><sub>Build. Test. Learn. Preserve the evidence.</sub></p>