# Paper Helper Docs (oh-my-opencode based)

[한국어 문서](README.ko.md)

The biggest cost in paper research is repeated manual work and review time. Re-running search, screening, and evidence checks slows decision-making.
This repository fixes `/paper` to a standard pipeline (retrieval-screening-deep-review-evidence audit) so teams can produce reliable outputs faster and reduce research turnaround time.
All setup guides, agent prompt templates, and config templates required for this workflow are included inside this folder.

## Origin (oh-my-opencode based)

This package is explicitly built on top of the `oh-my-opencode` agent system from the beginning.
It does not introduce a separate framework; it narrows and repackages the upstream agent architecture into a paper-only local workflow.
In practice, that means the orchestrator style, command-to-agent delegation model, and skill-driven execution pattern follow upstream conventions, while this repository provides a focused subset for `/paper` execution, reproducible local setup, and faster research operations.
Use this repository as a project-local operational layer of the `oh-my-opencode` approach, not as an unrelated standalone agent stack.

## Why this exists

- Reduce repeated search/screening/evidence-check work and shorten decision lead time.
- Increase output speed without sacrificing evidence quality.
- Let teams reuse the same execution standard quickly.

## What it provides

- A fixed orchestrator target: `paper-sisyphus`
- Command template for `/paper`
- A minimal local configuration template (`opencode.json` + `.opencode/*`)
- Installation prompt for agent-driven setup

## Included files (self-contained)

- `INSTALLATION_AI_PROMPT.md` (copy-paste setup prompt)
- `templates/README.md` (exact destination path for each template)
- `templates/opencode.json.example`
- `templates/oh-my-opencode.json.example`
- `templates/paper-command.md.example`
- `templates/paper-agent.md.example` (optional base prompt template)
- `docs/AGENT_ARCHITECTURE.md`

## Required local structure

```text
<project>/
  opencode.json
  .opencode/
    oh-my-opencode.json
    command/
      paper.md
```

## Template mapping

- `templates/opencode.json.example` -> `<project>/opencode.json`
- `templates/oh-my-opencode.json.example` -> `<project>/.opencode/oh-my-opencode.json`
- `templates/paper-command.md.example` -> `<project>/.opencode/command/paper.md`

You can also use `templates/README.md` for quick copy targets.

## Setup methods

1. Agent-driven: paste `INSTALLATION_AI_PROMPT.md` into your OpenCode session.
2. Manual: copy files from `templates/` to the target paths above.
3. After setup, run one smoke test `/paper` query and keep a PASS/FAIL report.

## Key rules

- Use `paper-sisyphus` (lowercase) for agent key and `subagent_type`.
- Keep `load_skills` as:
  `paper-librarian`, `paper-triage`, `paper-deep-dive`, `evidence-critic`.
- Fill API keys directly in local `opencode.json` placeholders.
- Never commit real keys.

## Validation

From project root:

```bash
opencode
```

Check:

1. `/paper` is listed.
2. `/paper <query>` returns delegated output.
3. Output includes source links.
4. Weak claims are marked `[verification-needed]`.
5. Save a final PASS/FAIL test report for the 4 checks above.

## Architecture and agent customization

- `docs/AGENT_ARCHITECTURE.md`

## License and attribution

- Upstream project: `oh-my-opencode`
- Upstream repository: `https://github.com/code-yeongyu/oh-my-opencode`
- Upstream package license (metadata): `SUL-1.0`
- Upstream license text: `https://github.com/code-yeongyu/oh-my-opencode/blob/master/LICENSE.md`
- Additional notices: `LICENSES.md`
