# Homayoun Safarpour

I research trustworthy AI at the University of Limerick and build Python tools for testing AI agents, retrieval systems and LLM judges.

**[Try the demos](https://homayoun-safarpour.github.io/#homi)** · [All 13 projects](https://homayoun-safarpour.github.io/#projects) · [Research](https://homayoun-safarpour.github.io/#research) · [Google Scholar](https://scholar.google.com/citations?user=0MimZZEAAAAJ&hl=en) · [ORCID](https://orcid.org/0000-0002-3206-5357) · [LinkedIn](https://www.linkedin.com/in/homayoun-safarpour/)

## The agent said “done”. Did it finish?

In [this two-line example](https://github.com/homayoun-safarpour/homi-gate/blob/main/examples/doppelganger.jsonl), the first record says the agent was cut off. The last one says it finished and gives a path to the result. **[HOMI Gate](https://github.com/homayoun-safarpour/homi-gate)** reads both records and fails the check. A dashboard that reads only the last line would miss the interruption.

[Compare three recorded runs](https://homayoun-safarpour.github.io/#homi) · [Read the tests](https://github.com/homayoun-safarpour/homi-gate/blob/main/tests/test_completion.py) · [Check CI](https://github.com/homayoun-safarpour/homi-gate/actions/workflows/ci.yml)

<details>
<summary>Reproduce the pass and failure locally with Python 3.11+ and Git</summary>

Run these commands in a fresh virtual environment. Both examples use synthetic data and work without a model key.

```bash
git clone https://github.com/homayoun-safarpour/homi-gate.git
cd homi-gate
python -m pip install -e .
homi-gate check-completion examples/pass.json
homi-gate check-completion examples/doppelganger.jsonl
```

The first check exits with `0`. The second deliberately exits with `1` and reports `record[0] truncated=true before final record`. A pass means the record meets the completion rules. The answer can still be wrong.

</details>

## What do you want to test?

| Question | Tool | Inspect an example |
| --- | --- | --- |
| Did the agent call a forbidden tool? | [Trace Gate](https://github.com/homayoun-safarpour/trace-gate) | [Replay the trace](https://homayoun-safarpour.github.io/#demo) |
| Which checks catch a planted fault? | [Agent Assurance Gates](https://github.com/homayoun-safarpour/agent-assurance-gates) | [Inspect a stale evaluation](https://github.com/homayoun-safarpour/agent-assurance-gates/blob/main/examples/bad/ACC-01/WHY.txt) |
| Did the judge change how it scores the same answers? | [Judge Drift Sentinel](https://github.com/homayoun-safarpour/judge-drift-sentinel) | [See the drift report](https://github.com/homayoun-safarpour/judge-drift-sentinel/blob/main/examples/synthetic_judge_only_OUTPUT.txt) |
| Did retrieval find the right documents? | [RAG Eval Service](https://github.com/homayoun-safarpour/rag-eval-service) | [Read the benchmark](https://github.com/homayoun-safarpour/rag-eval-service/blob/main/examples/BENCHMARK_REPORT.md) |
| Can I reproduce this model run? | [Repro ML Pipeline](https://github.com/homayoun-safarpour/repro-ml-pipeline) | [Compare run signatures](https://github.com/homayoun-safarpour/repro-ml-pipeline/blob/main/examples/benchmark_reproducibility.md) |

<details>
<summary>Seven more projects for evaluation, agent workflows and practice</summary>

- [Agent Eval Workbench](https://github.com/homayoun-safarpour/agent-eval-workbench) scores scenarios using recorded tool calls.
- [Agent Constraint Auditor](https://github.com/homayoun-safarpour/agent-constraint-auditor) checks transcripts against declared rules.
- [Agent Loop Engine](https://github.com/homayoun-safarpour/agent-loop-engine) chooses one next action from test results and a backlog.
- [Agent Loop Field Guide](https://github.com/homayoun-safarpour/agent-loop-field-guide) provides templates for completion and stopping rules.
- [Judge Reliability Kit](https://github.com/homayoun-safarpour/judge-reliability-kit) measures disagreement within and between judges.
- [Judge Field Guide](https://github.com/homayoun-safarpour/judge-field-guide) catalogues evaluation tools.
- [AI Engineering Skill Range](https://github.com/homayoun-safarpour/ai-eng-skill-range) offers offline exercises with automatic feedback.

</details>

[Explore the test inventory](https://github.com/homayoun-safarpour/homayoun-safarpour/blob/main/EVIDENCE.md) for the exact revisions and test files behind the portfolio.

## Contribute

Start small. [Add one evaluation tool to the registry](https://github.com/homayoun-safarpour/judge-field-guide/issues/1) or [add JSON output to a signature check](https://github.com/homayoun-safarpour/repro-ml-pipeline/issues/3). Each issue describes how to verify the change.

If you use one of these tools, a star on its repository helps others find it. Follow me here for new examples and releases.
