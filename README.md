# Code2Skill

<p align="center">
  <a href="https://arxiv.org/abs/2609.05571"><img src="https://img.shields.io/badge/arXiv-2609.05571-B31B1B?style=for-the-badge&logo=arxiv&logoColor=white" alt="arXiv 2609.05571" height="28" /></a>
  &nbsp;
  <a href="https://ant-intl.github.io/Code2Skill/"><img src="https://img.shields.io/badge/Project_Page-Code2Skill-0F4C81?style=for-the-badge" alt="Code2Skill Project Page" height="28" /></a>
  &nbsp;
  <a href="https://ant-international-research.github.io/developer-skill-hubs/"><img src="https://img.shields.io/badge/Explorer-DeveloperSkillHubs-0F766E?style=for-the-badge" alt="DeveloperSkillHubs" height="28" /></a>
  &nbsp;
  <a href="https://huggingface.co/datasets/ant-intl/DeveloperSkills-Code2Skill"><img src="https://img.shields.io/badge/Hugging%20Face-CodeSkillBank-FFD21E?style=for-the-badge&logo=huggingface&logoColor=FFD21E&labelColor=303030" alt="CodeSkillBank Dataset" height="28" /></a>
</p>

## Why Code2Skill?

Trajectory-based skill acquisition requires costly online rollouts inside target environments before an agent can learn reusable procedures, while document-derived skills rely on prose that lacks executable evidence. **Code2Skill** harvests battle-tested procedural knowledge directly from maintained source code (**19,769 GitHub repositories → 1,006,822 accepted records / 750,748 purpose cards**), verified via **source-body-blind code regeneration**—delivering **+11.7% relative average gain** (`42.90 → 47.90`, `57/72` wins, `9/9` on SWE-bench Verified) and outperforming trajectory-derived skill banks (**49.5** vs. **40.1** Oracle across 7/7 shared benchmarks).


Code2Skill turns source-code units into grounded, reusable procedural skill
records. It extracts a structured skill, challenges that abstraction through
source-body-blind code regeneration, checks the regenerated behavior against
the source, and retains accepted records with provenance and retrieval-facing
metadata.

This repository is a publication-oriented implementation aligned with
the paper **Grounded Skill Synthesis from Code at Scale for Agentic Intelligence** ([arXiv](https://arxiv.org/abs/2609.05571)).

## Pipeline

1. **Source-unit tagging** scores parsed functions, methods, command entry
   points, and file-level components for reusable procedural evidence.
2. **Skill extraction** emits one typed record: `atomic`, `composite`, or
   `pattern`.
3. **Source-body-blind regeneration** receives the skill and interface, but not
   the source body, repository name, or file path.
4. **Source-aware equivalence judgment** compares source and regenerated code.
5. **Adjudication** separates an unsupported skill from a failed regeneration.
6. **Feature tagging** creates one retrieval record per accepted skill using
   closed vocabularies.
7. **Purpose indexing** deterministically removes low-value records, groups
   records by `(task_family, intent_action, intent_target)`, and selects an
   existing representative for each group.

The judge is an LLM consistency check, not a proof of program equivalence.

## Install

```bash
python3 -m venv .venv
. .venv/bin/activate
python -m pip install --upgrade pip
python -m pip install -e .
```

The runtime has no third-party Python dependency. It calls an
OpenAI-compatible `/chat/completions` endpoint through the standard library.
It has no telemetry and does not upload repository content anywhere except the
model endpoint explicitly configured for a run.

## Run against a model endpoint

```bash
cp .env.example .env
# Fill the two values in .env, then load them into the current shell.
set -a
. ./.env
set +a

code2skill run /path/to/repository \
  --base-url "$CODE2SKILL_MODEL_BASE_URL" \
  --model your-model-name \
  --output-dir runs
```

Public model hosts are rejected by default. Add `--allow-public-model-url`
only when the endpoint is intentionally trusted.

To inspect the model-visible messages without making a model call:

```bash
code2skill show-prompts --stage regeneration
```

To build a new purpose index from accepted-record JSONL:

```bash
code2skill purpose-index accepted_records.jsonl purpose_index.jsonl
```

## Offline end-to-end example

The deterministic example client exercises every stage without network access:

```bash
PYTHONPATH=src python examples/offline_demo.py
```

It writes a complete run under `examples/output/`, including decisions,
accepted records, retrieval records, prompt/response traces, and a purpose
index.

## Output contract

Each run directory contains:

```text
manifest.json
summary.json
source_units.jsonl
decisions.jsonl
accepted_records.jsonl
rejected_records.jsonl
retrieval_records.jsonl
purpose_index.jsonl
purpose_edges.jsonl
traces/<data_id>/<stage>.json
```

`accepted_stage` is `equivalence` for direct accepts and `adjudication` for
adjudicated accepts. In the latter case, the skill is retained but the failed
regenerated code is not an accepted artifact.

See [docs/methodology.md](docs/methodology.md) for the paper-to-code mapping,
[docs/data-contract.md](docs/data-contract.md) for schemas, and
[docs/open-source-checklist.md](docs/open-source-checklist.md) for publication
gates.

## Resources

- [Project website](https://ant-international-research.github.io/developer-skill-hubs/)
- [DeveloperSkills-Code2Skill dataset](https://huggingface.co/datasets/ant-intl/DeveloperSkills-Code2Skill)

## Development

```bash
PYTHONPATH=src python -m unittest discover -s tests -v
python -m compileall -q src tests examples
```

## Release status

This is a pre-release codebase. An organization-approved open-source license,
public repository URL, archival DOI, and final paper identifier must be added
before publication. No license is implied by the current local repository.


## Citation

```bibtex
@misc{tong2026code2skill,
  title         = {Grounded Skill Synthesis from Code at Scale for Agentic Intelligence},
  author        = {Yongqi Tong and Pan Wang and Hang Wang and Jianshe Li and Xin Zhang and Jiang-Ming Yang and Wei Wu},
  year          = {2026},
  eprint        = {2609.05571},
  archivePrefix = {arXiv},
  primaryClass  = {cs.SE},
  url           = {https://arxiv.org/abs/2609.05571}
}
```
