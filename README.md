# Homayoun Safarpour

I research trustworthy AI at the University of Limerick, with the [AI-ERA research group](https://www.ul.ie/business/kbs-research/research-clusters/ai-era-research-group) and the [XTREME Living Lab](https://www.aixlab.ie/). My question is a practical one: when an AI system says it did the job, how can you check?

[Google Scholar](https://scholar.google.com/citations?user=0MimZZEAAAAJ&hl=en) · [ORCID](https://orcid.org/0000-0002-3206-5357) · [LinkedIn](https://www.linkedin.com/in/homayoun-safarpour/) · [Website](https://homayoun-safarpour.github.io/)

## Research

- **[Empirical Evaluation of Open Source Large Language Models for Paper Selection: Are LLMs Trustworthy Tools for Scoping Reviews?](https://conf.researchr.org/details/saner-2026/saner-2026-workshops-tutorials-track/39/Empirical-Evaluation-of-Open-Source-Large-Language-Models-for-Paper-Selection-Are-LL)** First author, IEEE SANER Companion 2026. We tested Mistral 7B, Llama 3.3 70B and GPT-4.1 on 25,149 paper titles, with expert validation.
- **[Large language models in clinical applications](https://pure.ul.ie/en/publications/large-language-models-in-clinical-applications/)** First author. Chapter in *Applications of Large Language Models (LLM) in Healthcare Systems*, CRC Press, 2025.
- **[Enhancing UAV Autonomous Navigation in Indoor Environments Using Reinforcement Learning and Convolutional Neural Networks](https://doi.org/10.1109/SISY62279.2024.10737528)** IEEE SISY 2024.

The full list is on [Google Scholar](https://scholar.google.com/citations?user=0MimZZEAAAAJ&hl=en).

## Tools

Open-source Python tools that check a recorded AI agent run.

| Question | Tool |
| --- | --- |
| Which of 24 checks does a run fail? Each check refers to the EU AI Act or an OWASP risk. | [Agent Assurance Gates](https://github.com/homayoun-safarpour/agent-assurance-gates) |
| Can a manager read what the agent did in one report? | [AI Use Audit](https://github.com/homayoun-safarpour/ai-use-audit) |
| Did the agent finish, or only say "done"? | [HOMI Gate](https://github.com/homayoun-safarpour/homi-gate) |
| Did it call a tool it must not use? | [Trace Gate](https://github.com/homayoun-safarpour/trace-gate) |
| Do the AI judges agree with each other? | [Judge Reliability Kit](https://github.com/homayoun-safarpour/judge-reliability-kit) |

The examples use synthetic data. A pass means the record met the rules. It does not mean the answer is right, and it is not proof of legal compliance.

[See a check catch something](https://homayoun-safarpour.github.io/refund.html) · [All projects](https://homayoun-safarpour.github.io/#projects) · [Test inventory](https://github.com/homayoun-safarpour/homayoun-safarpour/blob/main/EVIDENCE.md)

<details>
<summary>Nine more projects</summary>

- [Judge Drift Sentinel](https://github.com/homayoun-safarpour/judge-drift-sentinel) checks whether a judge changed how it scores the same answers.
- [RAG Eval Service](https://github.com/homayoun-safarpour/rag-eval-service) checks whether retrieval found the right documents.
- [Repro ML Pipeline](https://github.com/homayoun-safarpour/repro-ml-pipeline) checks whether a model run can be reproduced.
- [Agent Eval Workbench](https://github.com/homayoun-safarpour/agent-eval-workbench) scores scenarios using recorded tool calls.
- [Agent Constraint Auditor](https://github.com/homayoun-safarpour/agent-constraint-auditor) checks transcripts against declared rules.
- [Agent Loop Engine](https://github.com/homayoun-safarpour/agent-loop-engine) chooses one next action from test results and a backlog.
- [Agent Loop Field Guide](https://github.com/homayoun-safarpour/agent-loop-field-guide) provides templates for completion and stopping rules.
- [Judge Field Guide](https://github.com/homayoun-safarpour/judge-field-guide) catalogues evaluation tools.
- [AI Engineering Skill Range](https://github.com/homayoun-safarpour/ai-eng-skill-range) offers offline exercises with automatic feedback.

</details>

## Contribute

Start small. [Add one evaluation tool to the registry](https://github.com/homayoun-safarpour/judge-field-guide/issues/1) or [add JSON output to a signature check](https://github.com/homayoun-safarpour/repro-ml-pipeline/issues/3). Each issue describes how to verify the change.

If one of these tools helps you, a star on its repository helps others find it.
