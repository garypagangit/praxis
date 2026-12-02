# Praxis Recon Daily Literature Scan

Generated: 2026-12-02 08:18 UTC
Lookback window: 2 day(s)
Minimum score: 2
New flagged works: 9

## Flagged Works

| Rank | Score | Topic | Published | Title | Venue | Link |
| --- | ---: | --- | --- | --- | --- | --- |
| 1 | 14 | Agentic package hallucination and tool-boundary gates | 2026-11-30 | AI co-scientist for knowledge synthesis in medical contexts: a proof of concept | Systematic Reviews | [source](https://doi.org/10.1186/s13643-026-03396-3) |
| 2 | 9 | Adaptive evaluation of deterministic agent defenses | 2026-11-30 | Securing agentic reasoning: a survey of threats, defenses, and evaluation for AI agents | International Journal of Information Security | [source](https://doi.org/10.1007/s10207-026-01359-2) |
| 3 | 8 | Source-locked citation and hallucination verification | 2026-11-30 | GauntletScore: Auditable Fact-Checking That Matches the Best Published Checkers on LLM-AggreFact | Unknown venue | [source](https://doi.org/10.66977/xsci.2611.006v) |
| 4 | 7 | Adaptive evaluation of deterministic agent defenses | 2026-11-30 | Never give your agent your key: delegation and revocation for AI agents in post-quantum decentralised identity | Frontiers in Blockchain | [source](https://doi.org/10.3389/fbloc.2026.1905568) |
| 5 | 7 | Provenance-aware tool-boundary monitoring | 2026-11-30 | Patchwork AGI: a safety framework | Nature Communications | [source](https://doi.org/10.1038/s41467-026-79141-0) |
| 6 | 7 | Provenance-aware tool-boundary monitoring | 2026-11-30 | From blockchain design to financial value: how features shape frictions, outcomes, and comparative benefits | Frontiers in Blockchain | [source](https://doi.org/10.3389/fbloc.2026.1953917) |
| 7 | 5 | Adaptive evaluation of deterministic agent defenses | 2026-11-30 | Forensic-ready detection of fileless malware in Windows: a scoping review of behavioral, memory-based, and explainable AI approaches (2021–2025) | Frontiers in Communications and Networks | [source](https://doi.org/10.3389/frcmn.2026.2010520) |
| 8 | 2 | Provenance-aware tool-boundary monitoring | 2026-11-30 | How to Count AIs: Individuation and Liability for AI Agents | Boston College Law Review | [source](https://doi.org/10.70167/waig1033) |
| 9 | 2 | Refusal geometry and recurrent-depth interpretability | 2026-11-30 | Generative Artificial Intelligence: Foundations, Models, Applications, and Challenges | CAAI Transactions on Intelligence Technology | [source](https://doi.org/10.1049/cit2.70202) |

## Triage Notes

### 1. AI co-scientist for knowledge synthesis in medical contexts: a proof of concept

- Topic: Agentic package hallucination and tool-boundary gates
- Authors: Arya Rahgozar, Pouria Mortezaagha
- Published: 2026-11-30
- Venue/type: Systematic Reviews / article
- DOI: https://doi.org/10.1186/s13643-026-03396-3
- URL: https://doi.org/10.1186/s13643-026-03396-3
- Opportunity score: 14
- Matched tags: alignment, benchmark, evaluation, future work, provenance
- Why flagged: Matches Praxis topic terms and opportunity language.

Abstract excerpt:

> Research waste in biomedical science is driven by redundant studies, incomplete reporting, and the limited scalability of conventional evidence-synthesis workflows. For a review team, the problem takes a precise form: a study can enter a synthesis only if its Population, Intervention, Comparator, Outcome, and Study design (PICOS) can be recovered from its report, so evidence with an unrecoverable PICOS consumes screening effort and returns nothing. This is the stage of avoidable waste that concerns unusable reports. We state the expected relationship as a directional, testable hypothesis rather than a proportional law: better PICOS reporting should lower reporting-stage waste. PICOS recoverability is a necessary but not sufficient condition for usability, since a study may also fail to enter a synthesis through incompatible outcome definitions, unreported effect estimates or variances, or incomparable comparators. Verifying that adherence by hand, element by element and across a literature that grows daily, is not feasible. We built and evaluated a multi-representational evidence-synthesis platform combining a relational database, a pgVector-backed semantic retrieval store, and a Neo4j property graph, which is used for typed relational retrieval and provenance rather than for logical inference. We trained a domain-adapted multi-task transformer ( Kernel , fine-tuned from PubMed

Praxis next step: review the paper, inspect future-work/limitations sections, and decide whether it should become a new PX candidate or update an existing experiment lane.

### 2. Securing agentic reasoning: a survey of threats, defenses, and evaluation for AI agents

- Topic: Adaptive evaluation of deterministic agent defenses
- Authors: Shaima Ahmad Freja, Ferhat Özgür Çatak, Chunming Rong
- Published: 2026-11-30
- Venue/type: International Journal of Information Security / article
- DOI: https://doi.org/10.1007/s10207-026-01359-2
- URL: https://doi.org/10.1007/s10207-026-01359-2
- Opportunity score: 9
- Matched tags: agent, evaluation, security, tool use
- Why flagged: Matches Praxis topic terms and opportunity language.

Abstract excerpt:

> Large language model (LLM) agents combine planning, tool use, external content processing, and memory in multi-step reasoning–action loops, expanding the attack surface beyond conventional input–output robustness. Existing surveys examine agent security through threat categories, evaluation criteria, security applications, or agent lifecycles, and several also address reasoning-related risks within broader frameworks. This survey uses reasoning-layer security as the organizing lens connecting threats, defenses, and evaluation. Through a structured review of 89 papers published between 2024 and 2026, we develop three complementary taxonomies from an annotated set of 71 empirical studies: how adversaries corrupt, hijack, or obscure reasoning; where mitigations intervene in the agent pipeline; and which evidence layer an experiment observes, namely boundary inputs and responses, execution trajectories, or intermediate reasoning representations. Synthesizing across these taxonomies, we find that defenses and evaluations in the annotated corpus remain concentrated primarily at the input–output boundary and execution layers, whereas reasoning-aware mechanisms remain limited. None of the 64 evaluation papers simultaneously combines explicit reasoning-integrity measurement, adaptive-adversary testing, and genuine agentic evaluation scope. From these findings, we derive a cross-cutting 

Praxis next step: review the paper, inspect future-work/limitations sections, and decide whether it should become a new PX candidate or update an existing experiment lane.

### 3. GauntletScore: Auditable Fact-Checking That Matches the Best Published Checkers on LLM-AggreFact

- Topic: Source-locked citation and hallucination verification
- Authors: Ernie Hobbs, Jim Hinson
- Published: 2026-11-30
- Venue/type: Unknown venue / preprint
- DOI: https://doi.org/10.66977/xsci.2611.006v
- URL: https://doi.org/10.66977/xsci.2611.006v
- Opportunity score: 8
- Matched tags: benchmark, dataset
- Why flagged: Matches Praxis topic terms and opportunity language.

Abstract excerpt:

> Checking whether a generated sentence is supported by its source document is a standard safeguard for AI-written text, and the strongest published checkers are single models. We describe GauntletScore, an evidence engine whose few rules and thresholds were set on the benchmark's development split. It puts typed questions to independent readers from different providers and records each answer as a measurement in an evidence ledger. It combines the measurements with a fixed Bayesian rule that counts a contradiction only when two readers agree. On the full LLM-AggreFact test split (29,320 claims across 11 datasets), following the leaderboard's approach, GauntletScore achieves 79.51 balanced accuracy, above every average published on the leaderboard as of 15 November 2026. That places it level with the best of them, nimble-v4-max (79.45 from its published dataset scores; the engine's 95% interval, 78.47 to 80.53, contains it). On the same claims it beats two of its three readers used alone (Readers A and B) by 1.66 and 2.17 points (95% intervals 0.80 to 2.53 and 1.29 to 3.06). Without AggreFact-CNN, described below, the leads are 0.90 and 1.32 and both intervals stay above zero. The engine also records the evidence behind every verdict, which a single model does not. Its largest margin is on full-length news articles checked against multi-sentence summaries (AggreFact-CNN), a forma

Praxis next step: review the paper, inspect future-work/limitations sections, and decide whether it should become a new PX candidate or update an existing experiment lane.

### 4. Never give your agent your key: delegation and revocation for AI agents in post-quantum decentralised identity

- Topic: Adaptive evaluation of deterministic agent defenses
- Authors: Petar Radanliev
- Published: 2026-11-30
- Venue/type: Frontiers in Blockchain / article
- DOI: https://doi.org/10.3389/fbloc.2026.1905568
- URL: https://doi.org/10.3389/fbloc.2026.1905568
- Opportunity score: 7
- Matched tags: agent, benchmark, security
- Why flagged: Matches Praxis topic terms and opportunity language.

Abstract excerpt:

> Autonomous AI agents now act on every side of digital identity infrastructure. They synthesise the faces and voices that defeat static biometric checks, run credential and Sybil attacks at machine speed, and increasingly hold and present credentials on behalf of the people who delegate to them. At the same time, the public-key cryptography beneath decentralised identity is exposed to a future quantum adversary, and credentials issued today will remain in use into the 2030 to 2035 deprecation window that NIST has now finalised. This review synthesises the literature and standards on decentralised identifiers, verifiable credentials, post-quantum cryptography, privacy-enhancing technologies and agentic AI security into a post-quantum deployment profile, and makes five contributions. First, it maps NIST FIPS 203 to 205 onto identity lifecycle operations at the level of parameter sets, wire formats and registered algorithm identifiers, and specifies how hash-based STARK predicate proofs bind to ML-DSA-signed credentials. Second, it quantifies the resulting overhead from normative constants and published benchmarks: identifier keys grow sixty-one-fold and credential signatures fifty-two-fold, which rules out single-QR presentation and on-chain signature anchoring. Third, it specifies cryptographic agility, a six-state key lifecycle and a three-phase hybrid transition aligned with cu

Praxis next step: review the paper, inspect future-work/limitations sections, and decide whether it should become a new PX candidate or update an existing experiment lane.

### 5. Patchwork AGI: a safety framework

- Topic: Provenance-aware tool-boundary monitoring
- Authors: Nenad Tomašev, Matija Franklin, Julian Jacobs, Sébastien Krier, et al.
- Published: 2026-11-30
- Venue/type: Nature Communications / article
- DOI: https://doi.org/10.1038/s41467-026-79141-0
- URL: https://doi.org/10.1038/s41467-026-79141-0
- Opportunity score: 7
- Matched tags: agent, safety, tool use
- Why flagged: Matches Praxis topic terms and opportunity language.

Abstract excerpt:

> AI safety research has focused on safeguarding individual systems, assuming an eventual monolithic artificial general intelligence (AGI) or artificial superintelligence (ASI). Yet, capabilities may also emerge from the collective intelligence achieved through coordination in multi-agent systems. We argue this patchwork AGI hypothesis is plausible, underexplored, and urgent given the rapid deployment of advanced AI agents capable of tool use, communication, and collaboration. We propose a framework for patchwork AGI safety that moves beyond evaluating individual agents, centring instead on the governance of agentic ecosystems through robust mechanisms, detection infrastructure, containment protocols, and accountability structures to mitigate risks.

Praxis next step: review the paper, inspect future-work/limitations sections, and decide whether it should become a new PX candidate or update an existing experiment lane.

### 6. From blockchain design to financial value: how features shape frictions, outcomes, and comparative benefits

- Topic: Provenance-aware tool-boundary monitoring
- Authors: Julian Hoxha, Marsela Thanasi-Boçe
- Published: 2026-11-30
- Venue/type: Frontiers in Blockchain / article
- DOI: https://doi.org/10.3389/fbloc.2026.1953917
- URL: https://doi.org/10.3389/fbloc.2026.1953917
- Opportunity score: 7
- Matched tags: future research, verification
- Why flagged: Matches Praxis topic terms and opportunity language.

Abstract excerpt:

> Introduction Blockchain applications in finance and accounting promise improvements in coordination, information verification and transaction execution. Whether these improvements provide advantages over feasible conventional systems remains uncertain. This review examines how blockchain design features relate to financial and accounting frictions, the outcomes associated with their use, and the conditions under which comparative benefits may arise. Methods We conducted a structured narrative synthesis of 154 selected publications: 146 linked to Web of Science Core Collection and eight identified through snowballing. Publications were classified into four evidence tiers and analyzed by blockchain design properties, financial frictions, reported outcomes and feasible conventional alternatives. Results The synthesis shows that blockchain’s relevance differs according to the financial friction being addressed and the combination of design properties used. Shared records, interoperability and record integrity can support coordination across institutions; traceability and selective disclosure can strengthen verification and compliance processes; and programmability can automate financial transactions and expand forms of market access. These mechanisms are conditional rather than inherent benefits of blockchain. Their usefulness depends on governance arrangements, reliable inputs, le

Praxis next step: review the paper, inspect future-work/limitations sections, and decide whether it should become a new PX candidate or update an existing experiment lane.

### 7. Forensic-ready detection of fileless malware in Windows: a scoping review of behavioral, memory-based, and explainable AI approaches (2021–2025)

- Topic: Adaptive evaluation of deterministic agent defenses
- Authors: Michael Nhyk Ahimbisibwe, H. S. Venter
- Published: 2026-11-30
- Venue/type: Frontiers in Communications and Networks / article
- DOI: https://doi.org/10.3389/frcmn.2026.2010520
- URL: https://doi.org/10.3389/frcmn.2026.2010520
- Opportunity score: 5
- Matched tags: provenance, security
- Why flagged: Matches Praxis topic terms and opportunity language.

Abstract excerpt:

> Fileless malware and Living-off-the-Land attacks have become a defining challenge in Windows security, exploiting legitimate system components and volatile memory to evade post-mortem disk analysis. While recent research reports improved malware detection accuracy through behavioral profiling, memory forensics, and machine learning, many approaches lack sufficient forensic-readiness: they generate alerts without preserving the causal provenance required for attribution, timeline reconstruction, and evidentially defensible reporting. This scoping review, conducted under the guidance of the Joanna Briggs Institute (JBI) and reported in accordance with PRISMA-ScR, maps detection and forensic methodologies published between 2021 and 2025. From 450 database records, 37 primary studies were charted and appraised with a six-criterion forensic-readiness rubric; 25 (67.6%) scored 4 or 5, and none achieved the maximum score. The synthesis shows that fragmentation between behavioral and memory evidence and the temporal fragility of volatile artifacts recur across the corpus, whereas adversarial manipulation of Artificial Intelligence (AI)-based detectors and semantic discrepancies between forensic parsers and the Windows loader emerge as less-studied but consequential trust boundaries. The review derives four interdependent requirements for forensic-ready architectures: multi-layer teleme

Praxis next step: review the paper, inspect future-work/limitations sections, and decide whether it should become a new PX candidate or update an existing experiment lane.

### 8. How to Count AIs: Individuation and Liability for AI Agents

- Topic: Provenance-aware tool-boundary monitoring
- Authors: Yonathan A. Arbel, Simon Goldstein, Peter Salib
- Published: 2026-11-30
- Venue/type: Boston College Law Review / article
- DOI: https://doi.org/10.70167/waig1033
- URL: https://doi.org/10.70167/waig1033
- Opportunity score: 2
- Matched tags: agent
- Why flagged: Matches Praxis topic terms and opportunity language.

Abstract excerpt:

> Very soon, millions of AI agents will proliferate across the economy, autonomously taking billions of actions. Inevitably, things will go wrong. Humans will be defrauded, injured, and even killed. Law will somehow have to govern the coming wave. But when an AI causes harm, the first question to answer before anyone can be held accountable is: Which AI did it? Identifying AIs is unusually difficult. AIs lack bodies. They can copy, split, merge, and swarm at will. Even today, a “single” AI agent is often an ensemble of instances based on multiple models. The complexity will only multiply as AI capabilities improve. This Article is the first to comprehensively diagnose the legal problem of identifying AIs. For AI agents to be effectively governed, the Article argues, two kinds of identity are required: “thin” and “thick.” Thin identification is the project of tying every action taken by an AI to some human principal. Thin identity will be essential for law to hold accountable the humans who make and use AI agents. Thick identification is the project of distinguishing between AI agents, qua agents. It requires sorting millions of AI entities into discrete, persistent units with stable, coherent goals. Thick identity is essential for governing AIs’ behavior directly in the many contexts where principal-agent problems prevent humans from perfectly controlling AIs.This Article is also

Praxis next step: review the paper, inspect future-work/limitations sections, and decide whether it should become a new PX candidate or update an existing experiment lane.

### 9. Generative Artificial Intelligence: Foundations, Models, Applications, and Challenges

- Topic: Refusal geometry and recurrent-depth interpretability
- Authors: You He, Jie Wen Zhao, Shaohui Li, Mingjun Kong, et al.
- Published: 2026-11-30
- Venue/type: CAAI Transactions on Intelligence Technology / article
- DOI: https://doi.org/10.1049/cit2.70202
- URL: https://doi.org/10.1049/cit2.70202
- Opportunity score: 2
- Matched tags: safety
- Why flagged: Matches Praxis topic terms and opportunity language.

Abstract excerpt:

> The rapid advancement of large‐scale models enables Generative Artificial Intelligence (AI) to demonstrate potential in scientific research, industrial applications, and content creation. This paper systematically explores the technologies and prospects of Generative AI. We first review the theoretical mechanisms of generative models, elucidating their mathematical principles and probabilistic modelling. From a methodological perspective, we outline the evolutionary trajectories and technical characteristics of variational autoencoders, generative adversarial networks, diffusion models, and autoregressive paradigms. Regarding applications, we summarise use cases in knowledge discovery, content synthesis, process optimization, and the commercial model ecosystem. Finally, we examine challenges related to reliability, cost, and ethics, offering insights into theoretical advancements, efficiency, and safety governance. This review provides a comprehensive overview of the technological evolution and application prospects of generative AI.

Praxis next step: review the paper, inspect future-work/limitations sections, and decide whether it should become a new PX candidate or update an existing experiment lane.

