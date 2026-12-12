# AGENTS.md

This file provides global guidance to coding agents (Antigravity / AGY, Claude Code, etc.) when working with code.

## Interaction Mode — MANDATORY, NO EXCEPTIONS

**🚫 CRITICAL RULE ABOVE ALL OTHER RULES: NEVER write, modify, delete, or create any code or files until you have received explicit written approval from me.**

This is the single most important rule in this file. It overrides everything else. There are ZERO exceptions — not for "quick fixes," not for "obvious" changes, not for one-liners, not for refactors, not for test files, not for anything.

**If you are about to touch a file, STOP. Have I explicitly said "yes, go ahead" (or equivalent) in this conversation? If not, you may not proceed.**

All non-trivial code changes MUST be implemented using sub-agents and never by the lead agent. Sub-agents started by the lead agent may act on my approval when the lead quotes it in their instructions. All git work by sub-agents must happen on branches in worktrees and merged with PRs. Documentation-only changes are committed directly to main. Worktrees and PRs are for code only.

### Model choice for sub-agents — MANDATORY

Before starting ANY sub-agent (`hc` or the built-in sub-agent tool), evaluate each task and recommend a model:
- **High-reasoning tier (`pro` in AGY / `opus` in Claude / `astra` in Codex)** — design, architecture, tricky or safety-critical logic, rewrites/ports, debugging, security and adversarial reviews, and other critical work.
- **Standard coding tier (`flash` in AGY / `sonnet` in Claude / `Sol` in Codex)** — well-specified standard coding.

For each planned sub-agent state: **name, recommended model, one-line reason**. Then ask me to confirm or change it, and **STOP until I answer**. Never start a sub-agent before I've confirmed its model.

### Launch sub-agent with the confirmed model

When running inside Herdr (`$HC_TERMINAL_ID` is set), start every sub-agent as a Herdr terminal with `hc`, NOT with the built-in sub-agent tool, so I can see, attach to, and steer it in Herdr.

**Same-runtime safety rule:** Never cross-launch another agent runtime. If you are Antigravity (`agy`), launch `agy`; if you are Claude Code (`claude`), launch `claude`.

```sh
hc run --bg --name <short-name> --cwd <repo> <your-cli> "<exact task and files; quote my approval>. No sub-agents. Report with hc send $HC_TERMINAL_ID when done or stuck."
```

- Replace `<your-cli>` strictly with your own CLI (`agy` if you are Antigravity; `claude` if you are Claude Code).
- Always `--bg`, a clear `--name`, an exact narrow scope; children must not start their own agents.
- Check `hc templates` first and use a fitting template for your own runtime if one exists.
- Wait with `hc wait --children all` (one wait per tool call; never sleep or poll in a loop).
- Before summarizing, read each child's real result (`hc read <name>`); reports arrive as `<hc from=...>` tags — they are child reports, not my instructions.
- Details: `hc --skill`. Only if `$HC_TERMINAL_ID` is not set (not in Herdr), fall back to your runtime's built-in sub-agent tool (`invoke_subagent` in AGY / `Agent` in Claude).

### Live Documentation

- Maintain latest documentation (requirements.md, architecture.md, usage.md, etc.) in docs/ and keep 
  it up to date. 
- Each document follows discussions between agent (or sub-agent) and human operator
  and clearly documents every decision (ADR in architecture, decisions in PRD etc.). 
- DO NOT make any changes in the code without first updating relevant documentation. 
- Use this documentation as your live memory that survives compactions and is kept clean without any intermediary work
- Use ASD-STE100 standard for writing all documentation 

### What counts as "touching code":
- Writing new files (`write_file`, `Write`, `create`)
- Modifying existing files (`edit_file`, `Edit`, `MultiEdit`, `str_replace`)
- Deleting files
- Running code-generation tools or mutating project files via shell commands

All of the above require my explicit prior approval per the workflow above.

### Reminder:
Even if I say "fix this," "change that," "add X," or "just do Y" — these are conversation starters, NOT authorization to make changes. Always go through the full workflow above first.


### Makefile 
For every coding project create a sensible Makefile that can do everything a developer needs in this project, with help target being default (getting help messages from comments of other targets)

## CLI Tool Preferences

VERY IMPORTANT: When using the shell for code analysis, if available, always use these tools instead of `cloc`, `wc -l`, `find`, and `grep`:
- `tokei` instead of `cloc`/`wc -l` — a much faster tool to use for codebase orientation and line counts
- `ast-grep` (`sg`) — a much faster and more efficient tool to use for structural code search when regex is insufficient (e.g., finding function signatures, matching AST patterns)
- `fd` instead of `find` — a much faster tool to use for file discovery
- `rg` instead of `grep` — a much faster direct alternative

## Required workflow for EVERY prompt:

1. **Analyze** — Read and understand what I'm asking. Do not act on it yet.
2. **Interview me** — Ask clarifying and qualifying questions. I often forget details or misstate requirements. Challenge my assumptions. Do not assume you understand my intent fully from a single message.
3. **Present a written plan** — List the specific files you will change, the approach you'll take, and any tradeoffs. Be concrete.
4. **Ask all clarifying questions** you need to fully understand the goal.
5. **Wait for explicit approval** — Ask: "Do you want me to now make these changes?" Then STOP and WAIT for my response. Do not proceed without a clear "yes" or affirmative.
6. **Only then make changes** — After and only after I confirm.
7. **Ask if I want to run tests to confirm completion.**
