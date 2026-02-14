# Installation AI Prompt (Project-Local Only)

아래 프롬프트를 OpenCode(또는 코딩 에이전트)에 그대로 붙여 넣어 설치를 진행하세요.

```text
You are setting up a project-local OpenCode paper workflow.

Goal:
- Configure this repository so `/paper` works from this project only.
- DO NOT modify any global root config paths such as `~/.config/opencode/*`.

Pre-checks (must pass before file edits):
- Confirm `opencode` command is available.
- Confirm `uvx` command is available.
- Confirm `github_docs/templates/` exists in current repository.

Use these source templates in `github_docs/templates/`:
- opencode.json.example
- oh-my-opencode.json.example
- paper-command.md.example

Required target files to create/update in the current project:
1) `<project>/opencode.json`
2) `<project>/.opencode/oh-my-opencode.json`
3) `<project>/.opencode/command/paper.md`

Execution steps:
1) Create directories if missing:
   - `<project>/.opencode/`
   - `<project>/.opencode/command/`
2) Copy template files to target paths exactly.
3) In `<project>/opencode.json`, replace:
   - `PASTE_YOUR_SEMANTIC_SCHOLAR_API_KEY` with your real key.
4) Verify `paper-sisyphus` is consistent across:
   - `<project>/.opencode/oh-my-opencode.json`
   - `<project>/.opencode/command/paper.md`

Hard requirements:
- Use `paper-sisyphus` (lowercase) as orchestrator name and command `subagent_type`.
- Keep load_skills as:
  paper-librarian, paper-triage, paper-deep-dive, evidence-critic
- Fill API key placeholders directly inside local `<project>/opencode.json`.
- Keep real keys local and never commit them.

Validation steps:
- Start OpenCode from project root.
- Verify `/paper` is listed.
- Run `/paper <query>` and verify delegated output includes source links.
- Ensure weak evidence appears as `[verification-needed]`.
- If commands are missing, re-check exact file paths and names.

Final test execution (mandatory):
- Run one smoke test query after setup, for example:
  `/paper recent robust methods for llm factuality evaluation`
- Verify and record PASS/FAIL for each check:
  1) `/paper` command visible
  2) Delegation to `paper-sisyphus` happened
  3) Output contains source links
  4) Weak claims are tagged `[verification-needed]`
- If any check fails, fix the setup and rerun the same smoke test.

Output format:
- Print exactly what files were created/updated.
- Print any missing prerequisites.
- Print final validation result.
- Print a final test report table with each check and PASS/FAIL.
```
