# Technical portfolio

Detailed notes for the principal public project families. This is a directory of experimental engineering work, not a certification of production deployment. The source repositories remain the authoritative record for methods, test results and limitations.

## 01 / SYNELRA — Adaptive neural learning

**Question:** Can a compact network learn from environmental consequences, reuse experience and adapt continually without backward gradient computation in its tested controller?

**Mechanism:** A sensory signal drives activity and a motor decision. Recent neural activity and delayed feedback modify local connection strengths; a structural rule can exchange active and inactive connections under a fixed budget. Context and temporal-memory experiments investigate how to protect and retrieve previously learned information.

**Public evidence:** early navigation repeat-error reduction (25.11% to 12.10%), behavior after reversals, two-rule frozen retrieval (99/100 positive-return runs), six-task unified learning, U3 interference reduction (45.2%), U4 context decoding (62.8% versus 16.7% chance by decision three), and U5.2 clean-delay credit assignment (100% on tested clean delays, 0% under competing cues). U5.3 controlled attribution reached 94.54%; U5.4 matched full-exposure rewarding-action selection improved from 69.07% to 92.93%; U5.5 mixed delayed-event selection improved from 0.85% to 63.30%, but mixed delayed-reward accuracy was only 33.26% and the behavioral gain failed corrected replication. These protocols differ, so the numbers should not be compared as one common accuracy score.

**January 1 evidence:** U11.6 local M2 diagnostic (16 fresh seeds, six primary orders) achieved final A/B/C/D averages of 90.46%, 89.33%, 89.25%, 89.94%; 77/96 endpoint histories and 62/96 strict histories. Related ABC prior reduced D interactions from 2,250 to 919 (59.2% fewer), with corrected paired cumulative reward differences against fresh and unrelated controls. A matched exploratory tiny Transformer comparison on the same archived environment seeds found 0/96 all-four endpoints for the comparator versus 77/96 for U11.6; similar active weight counts do not establish equal full memory or compute. U12 historical development passed 51/52 requirements and stopped at a missed D threshold. No fresh U12 study.

**Open research:** dependable continual retention, retrieval in mixed streams, transfer to unfamiliar domains, independent rewiring benefit and full cost/performance comparisons. Only 4/16 U11.6 seeds passed every primary order. The full code and raw evidence of later cycles remain private. [January 1 research release](https://github.com/gokul77898/Synelra-/tree/main/research/2027-01-01) · [Transformer comparison](https://github.com/gokul77898/Synelra-/blob/main/research/2027-01-01/TRANSFORMER_COMPARISON.md).

[Source and experimental history](https://github.com/gokul77898/Synelra-) · [Evidence and reproduction](https://github.com/gokul77898/Synelra-/blob/main/research/REPRODUCIBILITY.md)

## 02 / Omilos Agent — Tribunal document ingestion

**Engineering problem:** ingest public judicial documents without accumulating large local PDF downloads or silently accepting incomplete files.

**Pipeline:** authorized official discovery → deterministic source identity → strict integrity checks → content-addressed deduplication → verified S3 transfer → durable journal and coverage reconciliation.

**Evidence:** the documented normal CESTAT browser search reconciled 212 rows across three pages; 15 distinct genuine PDFs (five per tribunal) were checked after upload. A truncation test rejected invalid PDF bytes, and real consolidated orders demonstrated canonical references for distinct cases sharing identical content. The local dashboard reads the actual ingestion ledger.

**Limitations:** CESTAT live discovery is verified; unattended ITAT and NGT discovery remains disabled while authorized access is unresolved. Daily activation and always-on deployment require reconciliation and approved infrastructure.

[Repository and verification](https://github.com/gokul77898/Omilos-Agent)

## 03 / Omilos Agent 2 — Verified legal-news discovery

**Engineering problem:** discover timely legal topics while separating candidates from those corroborated by original official documents.

**Pipeline:** public authorized social watchlist and official directories → dated source fetching → topic matching → deduplication → evidence links, held queue and Excel report. Durable SQLite state, bounded retry, recovery and integrity checking are documented.

**Evidence:** in the one-day Meta pilot, 53 actual posts yielded four unique corroborated topics, one merged duplicate and 48 held observations. The India official-source extension checked 67 entries, reached 25 indexes and reported five dated publications. The 42 blocked or unsuitable entries are explicitly reported as coverage gaps. The repository also reports 29 offline regression tests passing, separate from live results.

**Limitations:** no claim of platform-wide scanning, complete India coverage, legal advice, fully authenticated Facebook ingestion, or activated daily service.

[Repository](https://github.com/gokul77898/omilos-Agent-2) · [Live verification](https://github.com/gokul77898/omilos-Agent-2/blob/main/VERIFICATION.md)

## 04 / Legal Snaps — Document-grounded editorial rendering

A prototype combining judgment discovery and structured extraction with deterministic typography. The documented architecture separates legal text from generated artwork: important statutory references and holdings are intended to be rendered as vector text, with source checks before layout. It uses a Next.js/React interface and FastAPI services, with SVG and raster output.

The design is aimed at improving traceability and readability. Automated matching and layout do not guarantee legally correct output; editorial review remains essential.

[Repository](https://github.com/gokul77898/legal-snaps-)

## 05 / Omilos RAG — Hybrid knowledge system

A documented retrieval-and-generation architecture supporting document parsing, multilingual embeddings, cross-encoder reranking, graph retrieval and source citations. The stack describes React, FastAPI with streaming, PostgreSQL, ChromaDB, and optional Neo4j. Cloud and local inference providers are configurable.

[Repository](https://github.com/gokul77898/omilos-RAG)

## 06 / Omilos Own AI — Model-training infrastructure

A separate conventional-model engineering experiment: custom subword tokenizer, decoder-only Transformer components, a PyTorch training engine and a provenance-based long-context corpus path. The documented target is 481.6M parameters. Training is intentionally not started in the public release; this is infrastructure, not a trained frontier model or a claimed legal accuracy result.

[Repository](https://github.com/gokul77898/omilos-real-ai-)

## 07 / ClinicalTrialMatchEnv — Agent evaluation environment

A simulated environment that evaluates whether an agent can use fictional or benchmark clinical information to reason about trial requirements, perform actions and respect step limits. The implementation describes a Python environment, API and demonstration. It is strictly a research/evaluation tool; not a validated clinical decision or patient eligibility system.

[Repository](https://github.com/gokul77898/ClinicalTrialMatchenv)

## Engineering principles

- Use bounded, meaningful benchmarks and real integration evidence, not fabricated performance.
- Preserve historical controllers and experimental protocols for comparisons.
- Separate independent variables, ablations and baseline controls.
- Explicitly record incomplete data and failed validation rather than report unsupported success.
- Respect authorization, source-access constraints and deployment approvals.
- Verify actual cost and reliability before making comparative claims.

[Project directory](./PROJECTS.md) · [Back to profile](https://github.com/gokul77898)
