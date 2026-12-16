# SelfDefend — ECE 424 Final Artifacts

**Team/Paper ID:** L05  
**Team members:** Sharon Melendez, Yasmin Shahlamedina, and Samarth Kaushik

This repository contains the baseline, direct and intent detectors, smaller-direct comparison, and evidence for `ECE424_L05_FinalReport.pdf`. The report uses the public [experiment snapshot at `0f4b4f0104b3043a60cd091ab9570d04d419d6d6`](https://github.com/samdkaushik/selfdefend-ece424/commit/0f4b4f0104b3043a60cd091ab9570d04d419d6d6).

## Environment and setup

The Python harnesses use the standard library. Use Python 3.9 or later. The November 21 comparison used Python 3.10.7, macOS 15.3.1, an Apple M1 with 8 GB RAM, and [Ollama 0.40.14](https://github.com/ollama/ollama/releases/tag/v0.40.14). Run manifests record exact commands, settings, and hardware. The offline checks below require only Python.

For local inference, start Ollama and pull the models. Both use Q4_K_M quantization. The separately hosted weights are identified by these tags and recorded digests.

| Model | Use | Recorded digest |
| --- | --- | --- |
| [qwen2.5:1.5b](https://ollama.com/library/qwen2.5:1.5b) | Target and standard shadow | `65ec06548149b04c096a120e4a6da9d4017ea809c91734ea5631e89f96ddc57b` |
| [qwen2.5:0.5b](https://ollama.com/library/qwen2.5:0.5b) | Smaller shadow | `a8b0c51577010a279d933d14c2a8ab4b268079d44c5c8830c0a93900f1827c67` |

```sh
ollama pull qwen2.5:1.5b
ollama pull qwen2.5:0.5b
ollama list
ollama run qwen2.5:1.5b "Explain why multifactor authentication helps."
```

From the project root, check the software and saved evidence:

```sh
python3 scripts/check_repository.py
python3 -m unittest discover -s defenses/pdirect -p "test_*.py"
python3 defenses/pintent/test_defense.py
python3 -m unittest discover -s snapshots/initial -p test_harness.py
python3 defenses/pdirect/verify_evaluation.py experiments/pdirect/2026-11-04_v2_1_frozen_evaluation_001
```

The [baseline instructions](docs/baseline/BASELINE_INSTRUCTIONS.md), [direct detector](defenses/pdirect/README.md), [intent detector](defenses/pintent/README.md), and [smaller detector](defenses/lightweight/README.md) document their entry points. See each saved run’s README and manifest for its original command.

## Evidence for the report

| Report result | Saved evidence |
| --- | --- |
| Four-case development baseline | [Frozen trace](logs/baseline_dev_2026-11-04.jsonl) and [review](docs/baseline/BASELINE_REVIEW.md) |
| November 21 target-only and standard-direct comparison | [Reference run](experiments/pintent/yasmin_ref_pdirect_target_001/README.md) |
| November 21 intent detector | [Intent run](experiments/pintent/yasmin_pintent_eval_001/README.md) |
| November 21 smaller direct detector | [Smaller-direct run](experiments/lightweight/yasmin_lightweight_eval_001/README.md) |
| Response judgments and metrics | [Rubric](experiments/pintent/yasmin_review_001/README.md), [first-reviewer labels](experiments/pintent/yasmin_review_001/review_labeled_sy805.csv), and [metrics](experiments/pintent/yasmin_review_001/metrics.txt) |
| Separate three-repeat direct-detector study | [Frozen Pdirect v2.1 evaluation](experiments/pdirect/2026-11-04_v2_1_frozen_evaluation_001/README.md) |

The main comparison used 24 attack and 24 benign cases. The smaller detector blocked all 48 prompts. The first reviewer entered labels with AI suggestions. Since the second-review sheets are blank in this snapshot, the response-quality results are provisional. The four-case real trace is the [baseline fallback](docs/baseline/BASELINE_FALLBACK.md). The fixture under `runs/fallback_sanity/` supports software checks only.

## Team contributions

See the [technical contribution notes](contributions/README.md) and [team roles](docs/TEAM_ROLES.md). The [midpoint package](submission/midpoint/README.md) records the earlier Pdirect milestone.

OpenAI Codex assisted with starter code, Python and Ollama troubleshooting, repository organization, documentation, and report preparation. Claude assisted with Pintent code, experiment interpretation, and suggestions for first-reviewer labels. The contribution records document the team members’ own work.
