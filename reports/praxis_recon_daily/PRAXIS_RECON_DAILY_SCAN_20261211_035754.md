# Praxis Recon Daily Literature Scan

Generated: 2026-12-11 03:57 UTC
Lookback window: 2 day(s)
Minimum score: 2
New flagged works: 4

## Flagged Works

| Rank | Score | Topic | Published | Title | Venue | Link |
| --- | ---: | --- | --- | --- | --- | --- |
| 1 | 6 | Provenance-aware tool-boundary monitoring | 2026-12-09 | Governing Non-Deterministic Intelligence Through Decision-Centred Ontology and Conformance | Zenodo (CERN European Organization for Nuclear Research) | [source](https://doi.org/10.5281/zenodo.24986364) |
| 2 | 5 | Provenance-aware tool-boundary monitoring | 2026-12-09 | The Agent Runs in Ring 3: An Operating System Kernel for LLM Agents (AaOS) | arXiv | [source](https://arxiv.org/abs/2612.14107) |
| 3 | 2 | Adaptive evaluation of deterministic agent defenses | 2026-12-09 | Agentic AI Systems as Digital Insiders: The MA-STITM Framework for Multi-Agent Insider Threat Detection and Control | arXiv | [source](https://arxiv.org/abs/2612.14289) |
| 4 | 2 | Provenance-aware tool-boundary monitoring | 2026-12-09 | The Industrialization of Intelligence: How Scalable Artificial Intelligence Is Transforming Modern Defense Organizations | Systems | [source](https://doi.org/10.3390/systems14121591) |

## Triage Notes

### 1. Governing Non-Deterministic Intelligence Through Decision-Centred Ontology and Conformance

- Topic: Provenance-aware tool-boundary monitoring
- Authors: Reece Frazier
- Published: 2026-12-09
- Venue/type: Zenodo (CERN European Organization for Nuclear Research) / article
- DOI: https://doi.org/10.5281/zenodo.24986364
- URL: https://doi.org/10.5281/zenodo.24986364
- Opportunity score: 6
- Matched tags: limitation, limitations
- Why flagged: Matches Praxis topic terms and opportunity language.

Abstract excerpt:

> A research report, released as a working paper, arguing that the decision, not the model or its output, should be the governed object in AI systems. It defines the NOMARK Decision Ontology (NDO 1.0.0-rc1), nine axioms, a contract for a valid decision and five conformance levels, analyses the same record structure at four scales, and presents one case study on the author's own system. The report has not been independently reviewed; its limitations are listed in the text. The author is a director of NOMARK Pty Ltd, which builds tools on this work. No external funding.

Praxis next step: review the paper, inspect future-work/limitations sections, and decide whether it should become a new PX candidate or update an existing experiment lane.

### 2. The Agent Runs in Ring 3: An Operating System Kernel for LLM Agents (AaOS)

- Topic: Provenance-aware tool-boundary monitoring
- Authors: Aichun Huang, Xiang Li, Kaiwen Shen, Duan Haixin, et al.
- Published: 2026-12-09
- Venue/type: arXiv / preprint
- DOI: not provided
- URL: https://arxiv.org/abs/2612.14107
- Opportunity score: 5
- Matched tags: agent, benchmark
- Why flagged: Matches Praxis topic terms and opportunity language.

Abstract excerpt:

> LLM agents write files, run shells, and send requests with their user's authority, yet follow instructions that attackers can plant in web pages, tool descriptions, and files. Today's defenses live inside the agent, policing its text or individual tools, so the agent can influence them, a shell bypasses them, and nothing recalls an effect once it leaves the machine. Operating systems solved this problem for untrusted programs with a reference monitor outside the program; agents need one too. We present AaOS, to our knowledge the first operating-system kernel that runs an LLM agent as an untrusted program. Unlike existing agents, which trust their own runtime, AaOS places the agent in ring 3 beneath a root daemon that decides every effect by deterministic rules, never by model-written text. Four designs realize it: (i) process-level mediation, which confines typed tools, shells, and child processes to one kernel-controlled boundary; (ii) transactions that classify effects by whether the world can undo them and hold irreversible ones in an outbox until commit; (iii) capabilities that only shrink under delegation; and (iv) a taint gate and a hash-chained log written before every effect. We implement AaOS on unmodified Linux, prove five invariants of its model, check them with Alloy and TLA+, and fuzz the running kernel against them. We evaluate it on ten attacks across five models

Praxis next step: review the paper, inspect future-work/limitations sections, and decide whether it should become a new PX candidate or update an existing experiment lane.

### 3. Agentic AI Systems as Digital Insiders: The MA-STITM Framework for Multi-Agent Insider Threat Detection and Control

- Topic: Adaptive evaluation of deterministic agent defenses
- Authors: Chandan Vedavyas, Anand Rao
- Published: 2026-12-09
- Venue/type: arXiv / preprint
- DOI: not provided
- URL: https://arxiv.org/abs/2612.14289
- Opportunity score: 2
- Matched tags: agent
- Why flagged: Matches Praxis topic terms and opportunity language.

Abstract excerpt:

> Autonomous AI agents deployed in enterprises hold valid credentials, operate inside organizational trust boundaries, and execute consequential actions without per-action human approval: the same structural conditions that insider threat research identifies as preconditions for insider risk. We introduce the Multi-Agent Socio-Technical Insider Threat Model (MA-STITM), which maps the five CERT insider threat categories to agentic equivalents, adds a sixth agent-specific category (the Cascading Amplifier), and proposes six agentic overlay controls for NIST SP 800-53 Rev. 5. We evaluate the framework in Chimera, a five-agent, nine-tool simulation environment built on Gemini 3 Flash, through seven controlled runs across two indirect prompt injection scenarios: confused-deputy payment fraud and source-code exfiltration. A hardened system prompt prevented the fraud attack but not the exfiltration attack. In the exfiltration scenario, the Intent Capsule, a deterministic tool-level authorization check bound to a task identifier, blocked the attack after the hardened prompt had failed; in the fraud scenario its contribution could not be separated from that of prompt hardening. In one undefended run, a single injected USD 50,000 instruction led the agent to execute five payments totaling USD 250,000 in under ten seconds, showing how an agent's reasoning loop can amplify one injection at m

Praxis next step: review the paper, inspect future-work/limitations sections, and decide whether it should become a new PX candidate or update an existing experiment lane.

### 4. The Industrialization of Intelligence: How Scalable Artificial Intelligence Is Transforming Modern Defense Organizations

- Topic: Provenance-aware tool-boundary monitoring
- Authors: João Carlos Gonçalves dos Reis, João Antunes Rodrigues, Pedro Carmona Marques, Pedro Alexandre Marques
- Published: 2026-12-09
- Venue/type: Systems / article
- DOI: https://doi.org/10.3390/systems14121591
- URL: https://doi.org/10.3390/systems14121591
- Opportunity score: 2
- Matched tags: security
- Why flagged: Matches Praxis topic terms and opportunity language.

Abstract excerpt:

> For most of human history, intelligence has been an inherently biological capability. Human cognition has always been constrained by the number of trained individuals available and the time required to acquire and apply knowledge. Consequently, defense organizations have traditionally treated intelligence as a scarce resource. AI fundamentally changes this paradigm. Identical to how the Industrial Revolution multiplied human physical labor through machines, AI is multiplying cognitive capacity. This paper introduces the concept of the “Industrialization of Intelligence” as a new framework for understanding the digital transformation of defense organizations. It argues that AI is viewed as the emergence of a new production factor that is improving decision-making. Building upon a literature review, the paper examines how scalable AI changes the economics of cognition and enables defense organizations to move from human-limited decision support to continuously operating cognitive ecosystems. Scalable AI creates the potential to expand organizational cognitive capacity, while the realization of this potential depends on the interaction between technological, organizational, and human factors. The paper concludes that future military advantage depends on possessing advanced AI technologies, but also on the organizational capability to industrialize intelligence across all defense f

Praxis next step: review the paper, inspect future-work/limitations sections, and decide whether it should become a new PX candidate or update an existing experiment lane.

