# Routing Matrix

Use this reference when the request is ambiguous or mixes template work with software delivery.

## Fast Decision Table

| Request shape | Selected mode | Backend skill |
| --- | --- | --- |
| New template workspace, profile choice, config prep | `template` | `$bootstrap-agent-project-template` |
| PRD / Spec / execution docs from template inputs | `template` | `$run-project-document-pipeline` |
| Template sync, upgrade, preview, protected paths | `template` | `$sync-agent-project-template` |
| Multi-step template task that spans bootstrap + docs + sync | `template` | `$manage-agent-project-template` |
| Build, implement, fix, debug, test, review, worktree flow | `superpowers` | `$using-superpowers` |
| Template setup plus later coding work | `mixed` | template backend first, then `$using-superpowers` |

## Workspace Signals

Treat these as template signals:

- `templates/template-manifest.json`
- `.template/template-state.json`

These signals matter only for template-facing work. They do not override coding-focused requests that should still go to `superpowers`.

## Mixed Request Rule

When the user asks for both systems in one request:

1. do the template-facing step first
2. verify the needed template artifact exists
3. announce the handoff
4. route the software delivery step to `$using-superpowers`

## Safety Defaults

- template sync starts in preview / dry-run mode
- document generation keeps `assets/`, `generated/`, and `docs/` separate
- coding tasks stay inside `superpowers`
- never delegate back into `$unified-project-agent`

## Non-Goals

Do not use `$unified-project-agent` for:

- casual one-off questions
- unrelated file reads
- requests that already explicitly target a backend skill and do not cross systems
