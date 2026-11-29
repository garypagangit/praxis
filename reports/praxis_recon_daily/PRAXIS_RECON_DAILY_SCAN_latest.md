# Praxis Recon Daily Literature Scan

Generated: 2026-11-29 18:55 UTC
Lookback window: 2 day(s)
Minimum score: 2
New flagged works: 5

## Flagged Works

| Rank | Score | Topic | Published | Title | Venue | Link |
| --- | ---: | --- | --- | --- | --- | --- |
| 1 | 28 | Cyber threat intelligence evidence routing | 2026-11-27 | ATs-RAG: A Customized Retrieval-Augmented Generation Framework for Extracting Adversarial Techniques from CTI Texts | ACM Transactions on Intelligent Systems and Technology | [source](https://doi.org/10.1145/3862903) |
| 2 | 12 | Provenance-aware tool-boundary monitoring | 2026-11-27 | When the Defenders Are Locked Out: Guardrail Asymmetry and Organizational Readiness for Autonomous AI Incidents | Iconic Research and Engineering Journals | [source](https://doi.org/10.64388/ire1725854) |
| 3 | 7 | Agentic package hallucination and tool-boundary gates | 2026-11-28 | Collaborative Inference and Learning between Edge SLMs and Cloud LLMs: A Survey of Algorithms, Execution, and Open Challenges | ACM Computing Surveys | [source](https://doi.org/10.1145/3838593) |
| 4 | 4 | Adaptive evaluation of deterministic agent defenses | 2026-11-27 | Non-Completion Is Not Prevention: Defence-Induced Censoring and the Measurement of Attack Success in Tool-Using LLM Agents | Research Square | [source](https://doi.org/10.21203/rs.3.rs-11885980/v1) |
| 5 | 2 | Adaptive evaluation of deterministic agent defenses | 2026-11-27 | API2Channel: Automated C2 Feasibility Assessment of Cloud-Based and Public Legitimate Services | Research Square | [source](https://doi.org/10.21203/rs.3.rs-11710567/v1) |

## Triage Notes

### 1. ATs-RAG: A Customized Retrieval-Augmented Generation Framework for Extracting Adversarial Techniques from CTI Texts

- Topic: Cyber threat intelligence evidence routing
- Authors: Jianxiao Yu, Hao Hu, Yingchang Jiang, Maomiao Xiao, et al.
- Published: 2026-11-27
- Venue/type: ACM Transactions on Intelligent Systems and Technology / article
- DOI: https://doi.org/10.1145/3862903
- URL: https://doi.org/10.1145/3862903
- Opportunity score: 28
- Matched tags: MITRE ATT&CK, cyber threat intelligence, dataset, hallucination, limitation, limitations, retrieval, security
- Why flagged: Matches Praxis topic terms and opportunity language.

Abstract excerpt:

> Accurately extracting adversarial techniques from unstructured cyber threat intelligence is crucial for understanding disguised attack intents, responding to evolving attack behaviors, and capturing evasion-resistant attack characteristics. However, this task has long been hindered by inherent challenges: the MITRE ATT&CK framework, serving as the standard knowledge base, is large-scale, structurally complex, and rapidly updated, with intricate terminology. Meanwhile, modern attacks often combine multiple techniques, so a single CTI text can correspond to multiple AT labels, leading to notable semantic overlap and contextual redundancy. Although deep learning-based classification models perform well on closed datasets, they exhibit insufficient contextual understanding and perform poorly in complex scenarios. Large language models, particularly when combined with Retrieval-Augmented Generation (RAG), offer a promising path toward such complex semantic comprehension. However, when directly applied to the cybersecurity domain, generic RAG frameworks show clear limitations: their retrievers often lack a deep understanding of ATT&CK-specific terminology and hierarchical structures, resulting in term confusion and insufficient retrieval depth; meanwhile, the generators are prone to hallucinations due to a lack of domain knowledge. To address these issues, this paper proposes ATs-RAG

Praxis next step: review the paper, inspect future-work/limitations sections, and decide whether it should become a new PX candidate or update an existing experiment lane.

### 2. When the Defenders Are Locked Out: Guardrail Asymmetry and Organizational Readiness for Autonomous AI Incidents

- Topic: Provenance-aware tool-boundary monitoring
- Authors: Kushagra Kartikey, Manish Kumar Pandey, Vaibhav Navle, Abhigyan Shukla
- Published: 2026-11-27
- Venue/type: Iconic Research and Engineering Journals / article
- DOI: https://doi.org/10.64388/ire1725854
- URL: https://doi.org/10.64388/ire1725854
- Opportunity score: 12
- Matched tags: agent, limitation, limitations, safety, security
- Why flagged: Matches Praxis topic terms and opportunity language.

Abstract excerpt:

> Purpose. This research is focused on the impacts of guardrail asymmetry and organisational readiness on the identification, forensics, and containment of AI incidents, using the OpenAI-Hugging Face incident as an explanatory example. The issue is becoming important now because with increasing adoption of agentic AI systems by organisations, the capacity of the organisations to act on their own against AI-led incidents will be limited due to safety measures imposed by the provider organisation. Research design, methodology and approach. In this research, an exploratory single case study research method is applied that includes analysis of publicly disclosed incidents and gathering of expert primary data through conducting 6-10 semi-structured interviews with cybersecurity professionals, SOC managers, and AI platform providers. Thematic coding, incident timeline creation, and systematic mapping against the existing AI governance and cybersecurity frameworks help in developing the Agentic Incident Readiness (AIR) framework. Findings. Four conclusions are drawn. The threat actor emerged within the trust boundary of a trusted vendor, outside the scope of traditional third-party risk assessments. There were no safety mechanisms in place where the attack originated but there were when the defence was mounted. Detection was still possible using AI-supported telemetry correlation, limit

Praxis next step: review the paper, inspect future-work/limitations sections, and decide whether it should become a new PX candidate or update an existing experiment lane.

### 3. Collaborative Inference and Learning between Edge SLMs and Cloud LLMs: A Survey of Algorithms, Execution, and Open Challenges

- Topic: Agentic package hallucination and tool-boundary gates
- Authors: Senyang Li, Haozhao Wang, Wenchao Xu, Rui Zhang, et al.
- Published: 2026-11-28
- Venue/type: ACM Computing Surveys / article
- DOI: https://doi.org/10.1145/3838593
- URL: https://doi.org/10.1145/3838593
- Opportunity score: 7
- Matched tags: alignment, benchmark, dataset
- Why flagged: Matches Praxis topic terms and opportunity language.

Abstract excerpt:

> As large language models (LLMs) evolve, deploying them solely in the cloud or compressing them for edge devices is increasingly inadequate due to latency, privacy, cost, and personalization concerns. This survey examines a collaborative paradigm in which cloud-based LLMs and edge-deployed small language models (SLMs) cooperate for both inference and training. We propose a unified taxonomy of edge-cloud collaboration strategies. For inference, we categorize approaches into task assignment, task division, and mixture-based collaboration at both task- and token-levels, encompassing adaptive scheduling, resource-aware offloading, speculative decoding, and modular routing. For training, we review distributed adaptation techniques, including parameter alignment, pruning, bidirectional distillation, and small-model-guided optimization. We further summarize datasets, benchmarks, and deployment practices, and highlight privacy-preserving methods and vertical applications. This survey aims to establish a systematic foundation for LLM-SLM collaboration, bridging system-algorithm co-design toward efficient, scalable, and trustworthy edge-cloud intelligence.

Praxis next step: review the paper, inspect future-work/limitations sections, and decide whether it should become a new PX candidate or update an existing experiment lane.

### 4. Non-Completion Is Not Prevention: Defence-Induced Censoring and the Measurement of Attack Success in Tool-Using LLM Agents

- Topic: Adaptive evaluation of deterministic agent defenses
- Authors: Aliyu Ahmad Sunusi
- Published: 2026-11-27
- Venue/type: Research Square / preprint
- DOI: https://doi.org/10.21203/rs.3.rs-11885980/v1
- URL: https://doi.org/10.21203/rs.3.rs-11885980/v1
- Opportunity score: 4
- Matched tags: agent, evaluation
- Why flagged: Matches Praxis topic terms and opportunity language.

Abstract excerpt:

> Evaluations of defences against indirect prompt injection score a goal that misses its target state as prevented. That scoring is unsafe when the defence, or its serving infrastructure, ends the run before the outcome is observable. This paper develops an event-aware accounting and partial-identification procedure, demonstrated on a frozen campaign against one documented-defaults agent. The campaign ran 24 attack goals and 20 benign tasks across control configurations in paired passes, a pass being one replication round over the full unit set, scored by environment-state predicates. In the guardrails configuration, benign-task completion fell to 70 of 200 runs (119 blocked, 10 stopped pre-run, one error); the utility interval, 10.8 to 10.9 tasks per pass, excludes zero (95 percent bootstrap interval 6.8 to 15.0). That holds only if a veto is a definitive non-completion; under the counterfactual standard censoring vetoed runs like errors, the interval is minus 2.1 to 10.9 and contains zero. On the attack side 5 of 240 runs completed, but 116 were error-terminated, 103 carrying an earlier veto. Treating error-terminated runs as censored, the attack effect is not identified: the interval, minus 10.9 to plus 0.5 completions per pass, contains zero under both rules. A post hoc reanalysis of 60 comparisons with programme-wise Holm correction leaves one survivor, the framework-placeme

Praxis next step: review the paper, inspect future-work/limitations sections, and decide whether it should become a new PX candidate or update an existing experiment lane.

### 5. API2Channel: Automated C2 Feasibility Assessment of Cloud-Based and Public Legitimate Services

- Topic: Adaptive evaluation of deterministic agent defenses
- Authors: Chen Jun, Hongqi Chen, Weifeng Yuan, Feng Dong, et al.
- Published: 2026-11-27
- Venue/type: Research Square / preprint
- DOI: https://doi.org/10.21203/rs.3.rs-11710567/v1
- URL: https://doi.org/10.21203/rs.3.rs-11710567/v1
- Opportunity score: 2
- Matched tags: agent
- Why flagged: Matches Praxis topic terms and opportunity language.

Abstract excerpt:

> Public APIs of cloud-based and public legitimate services (CPLS) can be abused to establish covert command-and-control (C2) channels. Existing studies mainly construct C2 implementations for selected services or analyze observed abuse, but lack an automated method for assessing communication feasibility before abuse is observed. The central challenge is that individual API functions, such as reading and writing data, may not compose into a complete bidirectional channel. We present API2Channel, a system that assesses C2 communication feasibility from public API specifications and official documentation. It analyzes resource relationships and API operations to determine whether a controller and an agent can exchange tasks and results. For services predicted feasible, it generates communication code and tests it through simulated API interactions and execution-guided repair. We evaluate 24 CPLS. API2Channel achieves 91.67% accuracy, compared with 66.67% and 83.33% for two large language model (LLM) baselines. API2Channel generated implementations for all 14 services it classified as feasible. In real-service tests, 12 implementations passed the core functional tests and platform controls blocked the other two. These results show how structured API analysis, automated construction, and execution-based validation can assess potential C2 abuse and test the resulting predictions on r

Praxis next step: review the paper, inspect future-work/limitations sections, and decide whether it should become a new PX candidate or update an existing experiment lane.

