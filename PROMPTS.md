# Copy/paste prompts
## First prompt (Plan mode, no edits)
Read AGENTS.md, docs/SCOPE.md, docs/ARCHITECTURE.md and T02 in docs/TASKS.md. Inspect repository structure and package scripts only. Identify existing code to preserve. Propose minimal T02 plan with files, commands, risks and acceptance checks. Max 250 words. Do not write code or install packages.

## Everyday implementation prompt (Agent mode)
Implement TXX only from @docs/TASKS.md. Follow AGENTS.md. Read only task-relevant files and architecture sections. Reuse existing code. Run focused tests plus lint/typecheck; update docs/STATUS.md with actual results. No unrelated changes. Stop on blocker. Report under 150 words.

## Review prompt (new chat, read-only)
Review git diff for TXX against its acceptance criteria and AGENTS.md. Check tenant isolation, authorization, input validation, concurrency and failure handling where relevant. Report only actionable defects with file:line, severity and smallest fix. Do not edit.

## Fix prompt
Fix only [defect/file:line]. Reproduce with one regression test, make smallest safe change, rerun relevant checks. No refactor or dependency change. Stop if root cause is unclear after two attempts; report evidence.

## Resume prompt
Read docs/STATUS.md and the next requested task in docs/TASKS.md. Check git status. Do not recap history or redo completed work. Implement only TXX if prerequisites pass; otherwise report blocker.

## UI prompt
For TXX, improve only its existing screen using shared tokens/components. Preserve data contracts and behavior. Include loading, empty, error, mobile and keyboard states. No new dependencies or unrelated redesign. Test changed screen.

## Release review prompt
Read T28 and relevant test evidence. Produce PASS/FAIL/BLOCKED for each gate. Do not deploy or mark unverified provider tests passed. List only release blockers and evidence paths.
