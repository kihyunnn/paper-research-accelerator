# Agent Architecture and Customization

This document explains the minimum architecture and the exact customization points for this paper workflow.

## 1) Runtime architecture (project-local)

```text
User prompt
  -> /paper command
  -> task delegation (`subagent_type: paper-sisyphus`)
  -> paper-sisyphus orchestrator
  -> skills pipeline
     1. paper-librarian (retrieval)
     2. paper-triage (screening)
     3. paper-deep-dive (full review)
     4. evidence-critic (claim audit)
  -> final response with source links and [verification-needed] for weak claims
```

Required files only:

- `<project>/opencode.json`
- `<project>/.opencode/oh-my-opencode.json`
- `<project>/.opencode/command/paper.md`

## 2) Where each behavior is defined

- `templates/opencode.json.example`
  - Plugin loading
  - MCP registration
  - API key placeholders (direct value placeholders)
- `templates/oh-my-opencode.json.example`
  - Agent registry
  - `paper-sisyphus` orchestrator prompt and skill bundle
- `templates/paper-command.md.example`
  - `/paper` command behavior and forced delegation

## 3) Safe customization guide

### 3.1 Allowed edits (recommended)

- Change model IDs in `paper-sisyphus` and helper agents.
- Tune orchestrator `prompt_append` wording for stricter output style.
- Add/remove helper agents in `oh-my-opencode.json` if they are still paper-workflow related.

### 3.2 Keep fixed (do not change unless you know why)

- Agent key name: `paper-sisyphus`
- Command delegation target: `subagent_type: paper-sisyphus`
- Core skill set:
  - `paper-librarian`
  - `paper-triage`
  - `paper-deep-dive`
  - `evidence-critic`

Changing these requires synchronized edits across:

- `<project>/.opencode/oh-my-opencode.json`
- `<project>/.opencode/command/paper.md`

## 4) API key policy in this docs pack

This docs pack uses direct placeholder values in `opencode.json` template.

Example:

```json
"environment": {
  "SEMANTIC_SCHOLAR_API_KEY": "PASTE_YOUR_SEMANTIC_SCHOLAR_API_KEY"
}
```

Rules:

- Replace placeholders only in your local project copy.
- Do not commit real keys.
- Rotate keys immediately if accidentally exposed.

## 5) Verification checklist

1. Run `opencode` from project root.
2. Confirm `/paper` is listed.
3. Run `/paper <query>` and verify delegated output.
4. Confirm source links are included.
5. Confirm weak claims are marked `[verification-needed]`.
