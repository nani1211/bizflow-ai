# Agent contract
- Implement only the requested task ID in docs/TASKS.md. Read its prerequisites and acceptance criteria; open only relevant files. Never implement later tasks.
- Reuse existing patterns. No speculative abstractions, dependencies, refactors, formatting sweeps or duplicate components. Ask before changing stack, schema contracts outside task, or adding dependencies.
- All business data tenant-scoped; derive tenant and permissions server-side. Validate inputs; never trust client or voice tool identity. Use transactions for booking and payment invariants.
- No secrets, real customer data, fake success, placeholder production buttons or skipped tests. Test doubles only in tests or explicitly labeled dev mode.
- Run relevant tests, typecheck and lint; report actual results. If blocked, stop and state blocker. Do not keep retrying blindly.
- Keep output under 150 words: files changed, checks, blockers, next task. Update only current task status in docs/STATUS.md. Never mark done if checks fail.
- Do not deploy, push, spend money, or contact real customers without explicit permission.
