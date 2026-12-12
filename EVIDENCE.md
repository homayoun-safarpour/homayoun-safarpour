# Test inventory

On 12 December 2026, the 13 projects below contained **1,313 Python test functions** in 103 files. Each link opens the tests at the revision counted. The CI links open individual successful runs so you can inspect what each workflow actually ran.

A function can generate several test cases or be skipped. This count measures source definitions. It says nothing about code coverage or real-world model performance.

| Project | Test directory at revision | Files | Functions | CI run |
| --- | --- | ---: | ---: | --- |
| [homi-gate](https://github.com/homayoun-safarpour/homi-gate) | [`50bd53f6`](https://github.com/homayoun-safarpour/homi-gate/tree/50bd53f68f5f45a3d10a518ffd6e113756da7502/tests) | 11 | 149 | [View run](https://github.com/homayoun-safarpour/homi-gate/actions/runs/46502011378) |
| [trace-gate](https://github.com/homayoun-safarpour/trace-gate) | [`22e02975`](https://github.com/homayoun-safarpour/trace-gate/tree/22e029750a3f8180bd00a2fb09f4df843d8497ba/tests) | 21 | 203 | [View run](https://github.com/homayoun-safarpour/trace-gate/actions/runs/47380717571) |
| [agent-assurance-gates](https://github.com/homayoun-safarpour/agent-assurance-gates) | [`6aa83116`](https://github.com/homayoun-safarpour/agent-assurance-gates/tree/6aa83116f8edc3218cf47d84ec410ed4004dade4/tests) | 6 | 308 | [View run](https://github.com/homayoun-safarpour/agent-assurance-gates/actions/runs/46935321640) |
| [judge-drift-sentinel](https://github.com/homayoun-safarpour/judge-drift-sentinel) | [`f0b3d323`](https://github.com/homayoun-safarpour/judge-drift-sentinel/tree/f0b3d323bcebb6dd3ba78f495c3f382d0c53f500/tests) | 13 | 165 | [View run](https://github.com/homayoun-safarpour/judge-drift-sentinel/actions/runs/46502086075) |
| [rag-eval-service](https://github.com/homayoun-safarpour/rag-eval-service) | [`ef1e4d6d`](https://github.com/homayoun-safarpour/rag-eval-service/tree/ef1e4d6da409feae1044f4fbff22ecbba58c561b/tests) | 8 | 71 | [View run](https://github.com/homayoun-safarpour/rag-eval-service/actions/runs/46534520488) |
| [repro-ml-pipeline](https://github.com/homayoun-safarpour/repro-ml-pipeline) | [`fb9488e9`](https://github.com/homayoun-safarpour/repro-ml-pipeline/tree/fb9488e986441f9bd1d1980b13cdab1d6560c5a6/tests) | 6 | 31 | [View run](https://github.com/homayoun-safarpour/repro-ml-pipeline/actions/runs/46534503570) |
| [judge-reliability-kit](https://github.com/homayoun-safarpour/judge-reliability-kit) | [`96b0b8d3`](https://github.com/homayoun-safarpour/judge-reliability-kit/tree/96b0b8d32be3360780daa9d1eac99cfcc4443baf/tests) | 5 | 50 | [View run](https://github.com/homayoun-safarpour/judge-reliability-kit/actions/runs/46502104026) |
| [agent-eval-workbench](https://github.com/homayoun-safarpour/agent-eval-workbench) | [`5f767f95`](https://github.com/homayoun-safarpour/agent-eval-workbench/tree/5f767f95ca51e1027850b6d74f1cf0ebe1b57412/tests) | 4 | 26 | [View run](https://github.com/homayoun-safarpour/agent-eval-workbench/actions/runs/46502127024) |
| [agent-constraint-auditor](https://github.com/homayoun-safarpour/agent-constraint-auditor) | [`fa181f40`](https://github.com/homayoun-safarpour/agent-constraint-auditor/tree/fa181f407919e1db05ff47241e65e8d937dbd87b/tests) | 8 | 188 | [View run](https://github.com/homayoun-safarpour/agent-constraint-auditor/actions/runs/46500574698) |
| [agent-loop-engine](https://github.com/homayoun-safarpour/agent-loop-engine) | [`b09cff42`](https://github.com/homayoun-safarpour/agent-loop-engine/tree/b09cff42c21d48f6433859aa9f965f0ea29623b9/tests) | 7 | 32 | [View run](https://github.com/homayoun-safarpour/agent-loop-engine/actions/runs/46502027772) |
| [agent-loop-field-guide](https://github.com/homayoun-safarpour/agent-loop-field-guide) | [`5f2b99ee`](https://github.com/homayoun-safarpour/agent-loop-field-guide/tree/5f2b99eeff20dafbe06fbc0147143b056af5bab0/tests) | 2 | 14 | [View run](https://github.com/homayoun-safarpour/agent-loop-field-guide/actions/runs/46502047188) |
| [ai-eng-skill-range](https://github.com/homayoun-safarpour/ai-eng-skill-range) | [`10a64ae2`](https://github.com/homayoun-safarpour/ai-eng-skill-range/tree/10a64ae2ce3c41975741db85b005544221462a65/tests) | 4 | 34 | [View run](https://github.com/homayoun-safarpour/ai-eng-skill-range/actions/runs/46502068771) |
| [judge-field-guide](https://github.com/homayoun-safarpour/judge-field-guide) | [`67cc3bb3`](https://github.com/homayoun-safarpour/judge-field-guide/tree/67cc3bb3ed49e783eb49e7180bf82cd582868b4a/tests) | 8 | 42 | [Prior revision](https://github.com/homayoun-safarpour/judge-field-guide/actions/runs/47883043735) |
| **Total** | | **103** | **1,313** | |

The Judge Field Guide workflow updated the registry after the listed CI run. Its test directory links to the newer revision.

## Reproduce a count

Check out the linked revision of a project, then run this Python code from its root. It parses files without importing or executing them. It counts top-level functions named `test_*` and methods with that prefix on top-level `Test*` classes, including asynchronous definitions.

```python
import ast
from pathlib import Path


def is_test(node):
    return (
        isinstance(node, (ast.FunctionDef, ast.AsyncFunctionDef))
        and node.name.startswith("test_")
    )


files = sorted(Path("tests").rglob("test_*.py"))
total = 0
for path in files:
    module = ast.parse(path.read_bytes(), filename=str(path))
    for node in module.body:
        if is_test(node):
            total += 1
        elif isinstance(node, ast.ClassDef) and node.name.startswith("Test"):
            total += sum(is_test(child) for child in node.body)

print(len(files), "files,", total, "test functions")
```

[Back to the portfolio](https://homayoun-safarpour.github.io/#projects) · [Compare the HOMI Gate examples](https://homayoun-safarpour.github.io/#homi)
