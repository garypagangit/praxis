# Praxis Recon Daily Literature Scan

Generated: 2026-12-10 01:09 UTC
Lookback window: 2 day(s)
Minimum score: 2
New flagged works: 12

## Flagged Works

| Rank | Score | Topic | Published | Title | Venue | Link |
| --- | ---: | --- | --- | --- | --- | --- |
| 1 | 16 | Adaptive evaluation of deterministic agent defenses | 2026-12-08 | SRGuard: Step-by-Step Reasoning Guard Against Indirect Prompt Injection in LLM Agents | arXiv | [source](https://arxiv.org/abs/2612.12436) |
| 2 | 13 | Provenance-aware tool-boundary monitoring | 2026-12-08 | Verifying student authorship through elaboration in assessment and admissions in the age of generative AI | Discover Artificial Intelligence | [source](https://doi.org/10.1007/s44163-026-02945-y) |
| 3 | 12 | Adaptive evaluation of deterministic agent defenses | 2026-12-08 | Evaluating Multi-Step Data-Leakage Attribution in Tool-Using AI Agents: A Reproducible Synthetic Testbed and Research Protocol | Iconic Research and Engineering Journals | [source](https://doi.org/10.64388/ire1726456) |
| 4 | 9 | Source-locked citation and hallucination verification | 2026-12-08 | NeuroLens: An Evidence-Grounded, Self-Updating Retrieval-Augmented Generation Workbench for Parkinson's Disease Literature | arXiv | [source](https://arxiv.org/abs/2612.12791) |
| 5 | 7 | Adaptive evaluation of deterministic agent defenses | 2026-12-08 | EconSecBench: Benchmarking the Economic Security of LLM Agents | arXiv | [source](https://arxiv.org/abs/2612.12320) |
| 6 | 5 | Provenance-aware tool-boundary monitoring | 2026-12-08 | Benchmarks as Measurement Instruments: Quantifying Signal and Noise for More Efficient AI Evaluations Under Distribution Shift | arXiv | [source](https://arxiv.org/abs/2612.12308) |
| 7 | 4 | Adaptive evaluation of deterministic agent defenses | 2026-12-08 | Augmenting Suricata alerts with large language models for SOC decision support: an empirical evaluation of performance, reliability, and robustness | Information Processing & Management | [source](https://doi.org/10.1016/j.ipm.2026.105394) |
| 8 | 4 | Adaptive evaluation of deterministic agent defenses | 2026-12-08 | LatentShield: Composable Latent Multi-Agent Systems with Decision-Boundary Monitoring | arXiv | [source](https://arxiv.org/abs/2612.12681) |
| 9 | 3 | Agentic package hallucination and tool-boundary gates | 2026-12-08 | Measuring the Mistakes: Evaluating Code Hallucinations in LLMs | arXiv | [source](https://arxiv.org/abs/2612.12651) |
| 10 | 3 | Adaptive evaluation of deterministic agent defenses | 2026-12-08 | Layered Role Authorization for LLM-Enabled Smart-Home Assistants: Execution-Time Enforcement Against Prompt Injection | arXiv | [source](https://arxiv.org/abs/2612.12274) |
| 11 | 2 | Agentic package hallucination and tool-boundary gates | 2026-12-08 | Privacy-Preserving Artificial Intelligence Architectures for Family-Tech Applications: Data Minimization, Secure Processing, and Safe Integration of Large Language Models (LLMs) | Universal Library of Multidisciplinary | [source](https://doi.org/10.70315/uloap.ulmdi.2026.0302009) |
| 12 | 2 | Provenance-aware tool-boundary monitoring | 2026-12-08 | Unlocking Agentic AI for Autonomous Accelerator Tuning and Complex Task Orchestration: Experimental Demonstration of New Capabilities Across Three Facilities | arXiv | [source](https://arxiv.org/abs/2612.12438) |

## Triage Notes

### 1. SRGuard: Step-by-Step Reasoning Guard Against Indirect Prompt Injection in LLM Agents

- Topic: Adaptive evaluation of deterministic agent defenses
- Authors: Qiang Yu, Chuanyi Liu
- Published: 2026-12-08
- Venue/type: arXiv / preprint
- DOI: not provided
- URL: https://arxiv.org/abs/2612.12436
- Opportunity score: 16
- Matched tags: adaptive attack, agent, provenance, security, tool call
- Why flagged: Matches Praxis topic terms and opportunity language.

Abstract excerpt:

> Indirect prompt injection (IPI) embeds malicious instructions in tool responses and induces large language model (LLM) agents to issue unauthorized tool calls. Existing defenses either leave a high attack success rate (ASR) or block most attacks at the cost of a marked drop in task completion. We propose SRGuard, which derives the verdict on each tool call through guided step-by-step reasoning. Security rules prefilled by the server constrain the reasoning space, and fixed provenance questions guide the auditor in tracing the sources of the call arguments and trigger words before it outputs a four-level verdict. The auditor, Qwen3-8B fine-tuned with low-rank adaptation (LoRA), and a defense server together constitute SRGuard. On the seven AgentDojo and AgentDyn suites, against 11 baseline defenses, SRGuard reaches an ASR of 0.8% to 2.3% on AgentDojo and 1.1% to 3.5% on AgentDyn, where its Utility exceeds that of CaMeL, DRIFT and Progent. The reasoning-based guard StepGuard reaches 5.6%-22.6% and 14.2%-29.8%, respectively; compared with it, SRGuard keeps a similar Utility under attack on AgentDojo and trades a lower Utility on AgentDyn for this ASR reduction. Under five white-box adaptive attacks, its ASR is 1.7% to 3.3%.

Praxis next step: review the paper, inspect future-work/limitations sections, and decide whether it should become a new PX candidate or update an existing experiment lane.

### 2. Verifying student authorship through elaboration in assessment and admissions in the age of generative AI

- Topic: Provenance-aware tool-boundary monitoring
- Authors: Karan Gupta
- Published: 2026-12-08
- Venue/type: Discover Artificial Intelligence / article
- DOI: https://doi.org/10.1007/s44163-026-02945-y
- URL: https://doi.org/10.1007/s44163-026-02945-y
- Opportunity score: 13
- Matched tags: agent, provenance, security, verification
- Why flagged: Matches Praxis topic terms and opportunity language.

Abstract excerpt:

> Institutions have responded unevenly to a systemic change in how academic work is produced: some procured AI-text detectors and built policy around them, others abandoned detection without settling what should replace it. This Perspective argues that detector-led adjudication is unreliable and misdirected, and that the response belongs at the level of architecture and governance rather than individual marking. It reports no new data. Drawing on a purposive integrative review of three literatures rarely read together (AI text detection, assessment security and oral assessment, and intermediaries in admissions), it develops four testable propositions and three provisional frameworks, keeping prior findings, propositions and recommendations distinct. Detection asks whether a machine contributed, but student and applicant work has long been shaped by parents, tutors, consultants and commissioned agents, so assistance is a continuum rather than a binary. The tractable question is not provenance but command, meaning epistemic command in assessment and, more narrowly, narrative command in admissions: whether the person can explain, evaluate and extend the claims in the submission. Structured elaboration is proposed to evidence that command; it is expected to depend less than detection on textual features but remains vulnerable to coaching, and whether it yields more valid, reliable or

Praxis next step: review the paper, inspect future-work/limitations sections, and decide whether it should become a new PX candidate or update an existing experiment lane.

### 3. Evaluating Multi-Step Data-Leakage Attribution in Tool-Using AI Agents: A Reproducible Synthetic Testbed and Research Protocol

- Topic: Adaptive evaluation of deterministic agent defenses
- Authors: Aman
- Published: 2026-12-08
- Venue/type: Iconic Research and Engineering Journals / article
- DOI: https://doi.org/10.64388/ire1726456
- URL: https://doi.org/10.64388/ire1726456
- Opportunity score: 12
- Matched tags: agent, benchmark, evaluation, provenance, security
- Why flagged: Matches Praxis topic terms and opportunity language.

Abstract excerpt:

> Tool using large language model (LLM) agents write and follow instructions in external documents, use tools, and remember information in multi-step reasoning. All these capabilities pose potential security threats like indirect prompt injection or disclosure of sensitive information by a series of agent actions. Prompt-injection attacks, agent-security benchmarks, adaptive long-horizon evaluation, information-flow control, and causal attribution are recent topics explored in existing research. The evaluation of agents' security and the reconstruction of information provenance, therefore, are not new contribution as a whole. This manuscript outlines a research protocol designed to explore if a leakage-specific definition of outcomes and trace-level attribution measure can facilitate reproducible comparisons across multi-step scenarios of data-leakage. The proposed protocol includes an operational definition of attempted disclosure, operational definition of completed disclosure, research questions, metrics for evaluation, baseline configurations, and a staged implementation plan that involves local mock tools and synthetic records. It also defines a deterministic simulator to be used for validating the implementation of ground truth labels and calculations of metrics. This is a preliminary simulator validation, neither testing real LLM agents nor verifying the effectiveness of a

Praxis next step: review the paper, inspect future-work/limitations sections, and decide whether it should become a new PX candidate or update an existing experiment lane.

### 4. NeuroLens: An Evidence-Grounded, Self-Updating Retrieval-Augmented Generation Workbench for Parkinson's Disease Literature

- Topic: Source-locked citation and hallucination verification
- Authors: Harshit Kumar, Saptarshi Bej
- Published: 2026-12-08
- Venue/type: arXiv / preprint
- DOI: not provided
- URL: https://arxiv.org/abs/2612.12791
- Opportunity score: 9
- Matched tags: benchmark, refusal
- Why flagged: Matches Praxis topic terms and opportunity language.

Abstract excerpt:

> The Parkinson's disease (PD) literature is growing faster than any single researcher can read: PubMed indexes more than 150,000 PD publications since 2000, and close to 11,000 appeared in 2025 alone. General-purpose large language models (LLMs) can summarise this literature fluently, but they often produce claims that cannot be traced to a source. We present NeuroLens, an open web workbench that couples a domain-specific retrieval-augmented generation (RAG) pipeline with literature analytics and an evidence-linked paper reader. NeuroLens indexes open-access PD full texts from PubMed Central using section- and table-aware chunking, retrieves evidence with a hybrid of dense vectors (bge-small-en-v1.5 in Qdrant) and BM25 fused with Reciprocal Rank Fusion, and re-scores candidates with an ONNX cross-encoder before a hosted LLM writes a structured answer in which every claim carries a numbered citation. Each citation resolves to the exact source passage, and one click opens the original paper at that passage, as a PDF with the match highlighted or as structured section-by-section text. When the retrieved evidence does not support an answer, the system says so instead of generating one. A scheduled job ingests newly published PubMed/PMC records daily or weekly, and an analytics workspace charts publication trends from 2000 to 2026 for 12 PD sub-fields. On a 30-question retrieval benc

Praxis next step: review the paper, inspect future-work/limitations sections, and decide whether it should become a new PX candidate or update an existing experiment lane.

### 5. EconSecBench: Benchmarking the Economic Security of LLM Agents

- Topic: Adaptive evaluation of deterministic agent defenses
- Authors: Samuele Marro, Vittorio Rivabella, Marcello Politi, Samir Salman, et al.
- Published: 2026-12-08
- Venue/type: arXiv / preprint
- DOI: not provided
- URL: https://arxiv.org/abs/2612.12320
- Opportunity score: 7
- Matched tags: agent, benchmark, security
- Why flagged: Matches Praxis topic terms and opportunity language.

Abstract excerpt:

> Agents entrusted with managing business operations are expected to act in the best interests of their companies. Even simple uses of agent capabilities, such as making a purchase, issuing a refund, or making changes to a contract, may have monetary consequences in case of mistakes or manipulation. We introduce EconSecBench, a benchmark of 48 scenarios to test the ability of LLM-based agents to complete economically consequential business requests, both benign and adversarial. We conduct an extensive empirical study evaluating 10 different language models across all scenarios and settings (for a total of 2,880 agent-environment episodes). We find that all ten models incur losses when subject to adversarial business interactions, with loss rates ranging from 5.6% to 74.3%, while nine models incur economic loss even in genuine settings. Together, our results highlight the importance of studying the economic security of business agents as a distinct challenge, involving both failure to successfully accomplish business tasks and falling victim to adversarial business interactions.

Praxis next step: review the paper, inspect future-work/limitations sections, and decide whether it should become a new PX candidate or update an existing experiment lane.

### 6. Benchmarks as Measurement Instruments: Quantifying Signal and Noise for More Efficient AI Evaluations Under Distribution Shift

- Topic: Provenance-aware tool-boundary monitoring
- Authors: Michael Hardy, Anka Reuel, Jodi M. Casabianca, Hansol Lee, et al.
- Published: 2026-12-08
- Venue/type: arXiv / preprint
- DOI: not provided
- URL: https://arxiv.org/abs/2612.12308
- Opportunity score: 5
- Matched tags: benchmark, evaluation
- Why flagged: Matches Praxis topic terms and opportunity language.

Abstract excerpt:

> AI evaluations increasingly inform model comparisons, deployment decisions, and governance, yet their scores are often interpreted without establishing how reliably they support those conclusions. We formulate evaluation reliability as a measurement problem and use Generalizability Theory to decompose variation into model signal and measurement error. We provide tooling to distinguish reliability for model comparisons from dependability of absolute performance on new, similar tasks, allowing practitioners to assess whether an evaluation can support an intended conclusion, how many tasks are needed, and whether additional effort should go toward more tasks, repeated runs, improved judging, or other evaluation conditions. Across 127 benchmarks, we find that reliability varies substantially with evaluation design and model population. In particular, reliability frequently declines as models improve and top-performing systems become more similar: among benchmarks with sufficient models, only 44% achieve $G\geq0.9$ for comparisons among the top ten models. We also show that reliable aggregate rankings can provide much weaker evidence about performance over small numbers of future, similar tasks. Finally, we derive a signal-informed item selector for the many-item, few-model regime common in AI evaluation. When selecting only 10% of benchmark items using weaker models and applying th

Praxis next step: review the paper, inspect future-work/limitations sections, and decide whether it should become a new PX candidate or update an existing experiment lane.

### 7. Augmenting Suricata alerts with large language models for SOC decision support: an empirical evaluation of performance, reliability, and robustness

- Topic: Adaptive evaluation of deterministic agent defenses
- Authors: Elijah M. Maseno, Yanxia Sun, Zenghui Wang
- Published: 2026-12-08
- Venue/type: Information Processing & Management / article
- DOI: https://doi.org/10.1016/j.ipm.2026.105394
- URL: https://doi.org/10.1016/j.ipm.2026.105394
- Opportunity score: 4
- Matched tags: evaluation, security
- Why flagged: Matches Praxis topic terms and opportunity language.

Abstract excerpt:

> Rule-based intrusion detection systems generate large volumes of alerts that require analysts to interpret technical event data, establish threat context, and determine appropriate response priorities. This study investigates the performance, reliability, and security boundaries of LLM-assisted alert interpretation within an AI-augmented Security Operations Centre framework integrating Suricata detection, CVE enrichment, GPT-assisted interpretation, visualisation, response caching, and analyst notification. Four controlled attack scenarios, comprising SSH brute force, FTP anonymous login, local file inclusion, and DNS TXT exfiltration, generated 1550 Suricata alerts, which were reduced to 14 investigation-relevant events through dashboard filtering. Quantitative evaluation was conducted on 100 balanced laboratory alerts across five repeated inference runs. GPT achieved a mean binary F1-score of 0.9960 and an attack-category exact-match rate of 0.9200, while severity exact match was lower at 0.5340. A deterministic signature-based baseline achieved perfect performance on the controlled task, indicating that the laboratory scenarios were readily handled through fixed mappings and limiting claims of detection superiority. External label-neutral evaluation on ToN-IoT produced substantially weaker malicious detection, with recall of 0.0968 under balanced conditions and 0.0960 under 

Praxis next step: review the paper, inspect future-work/limitations sections, and decide whether it should become a new PX candidate or update an existing experiment lane.

### 8. LatentShield: Composable Latent Multi-Agent Systems with Decision-Boundary Monitoring

- Topic: Adaptive evaluation of deterministic agent defenses
- Authors: Baicheng Chen, Anirudh Satheesh, Lingzhi Yuan, Drew Gjerstad, et al.
- Published: 2026-12-08
- Venue/type: arXiv / preprint
- DOI: not provided
- URL: https://arxiv.org/abs/2612.12681
- Opportunity score: 4
- Matched tags: agent, safety
- Why flagged: Matches Praxis topic terms and opportunity language.

Abstract excerpt:

> Latent communication lets language-model agents exchange continuous representations directly, but removes the textual handoffs inspected by conventional text-based monitors. We introduce LatentShield, which combines a two-scale communication architecture with safety monitoring at decision boundaries. Rather than propagate latent states through an entire agent graph, we partition the workflow into Multi-Agent Decision Units (MDUs): agents communicate in latent space within each MDU, while only token-space messages cross MDU boundaries. Each MDU ends at a designated decision node. Immediately before that node generates the unit's token output, LatentShield reads the contributor latent trajectory and predicts the risk of harmful compliance. A trainable readout applies learned-query attention to pool the variable-length trajectory and uses an MLP aligner to map the pooled representation into the hidden space of a frozen Llama Guard, without decoding the intermediate communication to text. If the risk score exceeds a validation-selected threshold, LatentShield adds a safety instruction before generation. Across the five backbones, LatentShield achieves the lowest mean failure rate among the evaluated latent-monitoring methods while retaining competitive benign utility overall. On Qwen3-4B, it reduces mean failure rate by 36.2% relative to unguarded LatentMAS. A monitor trained on on

Praxis next step: review the paper, inspect future-work/limitations sections, and decide whether it should become a new PX candidate or update an existing experiment lane.

### 9. Measuring the Mistakes: Evaluating Code Hallucinations in LLMs

- Topic: Agentic package hallucination and tool-boundary gates
- Authors: Ishan Kavathekar, Sriharini Margapuri, Kritin Maddireddy, Adithya Addepalli Casichetty, et al.
- Published: 2026-12-08
- Venue/type: arXiv / preprint
- DOI: not provided
- URL: https://arxiv.org/abs/2612.12651
- Opportunity score: 3
- Matched tags: hallucination
- Why flagged: Matches Praxis topic terms and opportunity language.

Abstract excerpt:

> Large Language Models (LLMs) have shown strong capabilities in generating code from natural language, leading to their widespread adoption in modern software development through tools such as GitHub Copilot, Cursor, and Codex. However, these models are prone to generating code that often appears functional but deviates from the user's intended requirement, a phenomenon known as code hallucination. Previous works on code hallucination have primarily examined code generation tasks, leaving other coding tasks underexplored. In this work, we conduct a systematic study of code hallucinations across four coding tasks, including code generation, debugging, refactoring, and editing. Furthermore, to analyze model behavior across programming languages, we study hallucinations in three widely adopted languages used in real-world systems: Python, C++, and Java. Finally, we introduce the Code Reliability Index (CRI), a task-agnostic and language-agnostic metric designed to quantify hallucination severity and code quality to assist practitioners in assessing the reliability of LLMs. Our results reveal that logic hallucinations constitute the majority of failures across tasks, reaching rates as high as 76.4%, while other hallucination types occur at rates of at most 20%. These findings suggest that, despite the widespread integration of LLMs into software development workflows, they remain in

Praxis next step: review the paper, inspect future-work/limitations sections, and decide whether it should become a new PX candidate or update an existing experiment lane.

### 10. Layered Role Authorization for LLM-Enabled Smart-Home Assistants: Execution-Time Enforcement Against Prompt Injection

- Topic: Adaptive evaluation of deterministic agent defenses
- Authors: Shazid Bin Zaman, Sohan Gyawali, Ciprian Popoviciu, Yili Jiang, et al.
- Published: 2026-12-08
- Venue/type: arXiv / preprint
- DOI: not provided
- URL: https://arxiv.org/abs/2612.12274
- Opportunity score: 3
- Matched tags: policy gate
- Why flagged: Matches Praxis topic terms and opportunity language.

Abstract excerpt:

> Large language model (LLM)-enabled smart-home assistants translate natural-language requests and contextual information into operations that change the state of Internet of Things (IoT) devices. Prompt injection can manipulate these systems into proposing unauthorized or unintended operations. This paper presents a layered authorization architecture that separates natural-language interpretation from device execution. Identity and household-role information remain under application control, and an external policy gate checks each proposed action against the authenticated user's permissions immediately before dispatch. We evaluate four local instruction-tuned models, Llama 3.2 3B, Mistral 7B Instruct v0.3, Qwen2 7B Instruct, and Qwen3 4B Instruct 2507, in 11,520 simulated trials covering direct and indirect prompt injection, privilege escalation, and benign household tasks. Role metadata supplied to the LLM without external enforcement still allowed 93 of 120 forbidden role-action probes to execute. By contrast, configurations with execution-time authorization recorded zero targeted attack successes in 1,200 adversarial trials each. Benign-task completion nevertheless differed between these configurations: 73.5% (353/480) for the configuration with pre-inference controls and context rewriting, compared with 96.7% (464/480) for authentication and final authorization operating on 

Praxis next step: review the paper, inspect future-work/limitations sections, and decide whether it should become a new PX candidate or update an existing experiment lane.

### 11. Privacy-Preserving Artificial Intelligence Architectures for Family-Tech Applications: Data Minimization, Secure Processing, and Safe Integration of Large Language Models (LLMs)

- Topic: Agentic package hallucination and tool-boundary gates
- Authors: Ihor Taldenko
- Published: 2026-12-08
- Venue/type: Universal Library of Multidisciplinary / article
- DOI: https://doi.org/10.70315/uloap.ulmdi.2026.0302009
- URL: https://doi.org/10.70315/uloap.ulmdi.2026.0302009
- Opportunity score: 2
- Matched tags: security
- Why flagged: Matches Praxis topic terms and opportunity language.

Abstract excerpt:

> The quick adaptation of artificial intelligence (AI) into family-tech solutions has revolutionized the process by which families receive personalised support, educational assistance, smart home management, and digital wellbeing services. AI-based family tech keeps on enhancing based on more sophisticated machine learning models and Large Language Models (LLMs) to make smart suggestions based on personal data. Nonetheless, such systems handle very sensitive information such as information about children, family behaviours, health-related information and personal communications and posing a major privacy, security and ethical issue. This study explores the issues relating to family data protection in AI-supported contexts and delves into the methods in which privacy-aware AI architectures can aid in facilitating a safer uptake of technology. This research will assess how data minimisation, secure processing mechanisms, and responsible integration of LLM can be used to create reliable family-tech applications. In particular, the study examines the current threats to privacy, evaluates privacy-preservation technologies and suggests a conceptual architecture framework of secure AI implementation. The study uses a qualitative secondary research approach, which will rely on the peer review of the literature, regulatory frameworks, and industry reports. The thematic analysis approach w

Praxis next step: review the paper, inspect future-work/limitations sections, and decide whether it should become a new PX candidate or update an existing experiment lane.

### 12. Unlocking Agentic AI for Autonomous Accelerator Tuning and Complex Task Orchestration: Experimental Demonstration of New Capabilities Across Three Facilities

- Topic: Provenance-aware tool-boundary monitoring
- Authors: Gianluca Martino, Zhe Zhang, Zihan Zhu, Ryan Roussel, et al.
- Published: 2026-12-08
- Venue/type: arXiv / preprint
- DOI: not provided
- URL: https://arxiv.org/abs/2612.12438
- Opportunity score: 2
- Matched tags: agent
- Why flagged: Matches Praxis topic terms and opportunity language.

Abstract excerpt:

> Autonomous AI agents built on large language models have begun to carry out scientific work, but they are not generally trusted to control large experimental facilities, such as particle accelerators. At accelerators, online optimizers are available in many control rooms and have been demonstrated on well-defined tuning problems. But the work around each run is still manual. An operator judges the machine state, chooses the task, sets variables, constraints, algorithm and hyperparameters, and decides what to do with the result. So these tools are used less than they could be. We call this the "orchestration gap." We close it by giving these decisions to an agent built with the Osprey framework, in which a large language model calls tools. The agent drives optimizers, and an operator approves each plan first. We tested the same software stack on a different task at each of three facilities. At LCLS, the agent chose algorithms and hyperparameters and extended the tuning step by step to quadrupoles along the linac, increasing the FEL pulse intensity. At FACET-II, it ran the injector start-up tasks in sequence and decided after each one whether to repeat it, completing start-up faster than operators typically do. At the ALS, it assessed whether the injector needed tuning, then planned and carried out a refinement of the RF phases that increased the transfer-line charge. In each cas

Praxis next step: review the paper, inspect future-work/limitations sections, and decide whether it should become a new PX candidate or update an existing experiment lane.

