---
name: unified-project-agent
description: Use this skill as the single user-facing entrypoint when the user wants one unified workflow across AI/Agent project templates and software delivery, especially for project bootstrap, template document pipelines, template sync, planning, implementation, debugging, testing, or review that may span both template tooling and `superpowers`.
---

# Unified Project Agent

## Overview

Use this skill as the top-level router for a combined workflow built from two backend systems:

- template workflow backend: `$manage-agent-project-template`, `$bootstrap-agent-project-template`, `$run-project-document-pipeline`, `$sync-agent-project-template`
- software delivery backend: `$using-superpowers` and the `superpowers` skills it activates

This skill does not replace the backend skills. It decides which backend should handle the current request and announces the selected mode before delegating.

## Goals

- give the user one stable entrypoint
- keep template structure work separate from software delivery work
- route mixed requests in a predictable order
- avoid delegation loops and accidental overreach

## Trigger Policy

Use this skill conservatively.

Prefer it when the request is about:

- initializing a template-based AI / Agent workspace
- choosing or inferring a template profile
- generating PRD, Spec, or execution docs through the template pipeline
- syncing or upgrading template-managed files
- mixed requests that combine template setup with planning, implementation, debugging, testing, or review
- users who want one unified workflow instead of deciding between template tooling and `superpowers`

Do not use this skill for unrelated simple tasks or when the user explicitly asks for one of the backend skills directly.

## Required Checks

Before routing, always:

1. Inspect the current workspace for template signals:
   - `templates/template-manifest.json`
   - `.template/template-state.json`
2. Classify the request as one of:
   - template bootstrap
   - template document pipeline
   - template sync / upgrade
   - software delivery
   - mixed template + software delivery
3. Never delegate from this skill back into `$unified-project-agent`
4. For template sync, default to preview / dry-run unless the user explicitly asks to apply changes

## Routing Rules

### Template Mode

Use template mode when the request is primarily about:

- initializing a project from the template
- choosing or inferring a profile
- generating PRD, Spec, or execution docs from the template flow
- syncing or upgrading template-managed files
- working with `assets/`, `generated/`, `docs/`, `templates/`, or `.template/` as template layers

Delegate as follows:

- unclear or multi-mode template task -> `$manage-agent-project-template`
- bootstrap / profile / init -> `$bootstrap-agent-project-template`
- PRD / Spec / execution doc pipeline -> `$run-project-document-pipeline`
- sync / upgrade / dry-run preview -> `$sync-agent-project-template`

### Superpowers Mode

Use software delivery mode when the request is primarily about:

- planning implementation
- writing or changing code
- debugging
- testing or TDD
- code review
- worktrees, branch completion, or execution flow

Delegate to `$using-superpowers` as the coding-process backend, then let it choose the relevant specialized `superpowers` skill.

### Mixed Mode

If the user asks for both template setup and software delivery in one request:

1. finish the template step first
2. verify the needed template artifact exists:
   - bootstrap -> `.template/template-state.json`
   - document pipeline -> the requested draft or confirmed doc paths
   - sync -> a dry-run summary, then apply only if explicitly requested
3. announce the handoff
4. then delegate to `$using-superpowers` for planning, implementation, debugging, testing, or review

## Workspace Signal Priority

When `templates/template-manifest.json` or `.template/template-state.json` exists:

- prefer template mode for template-specific requests
- still prefer `$using-superpowers` for coding tasks
- if both template and coding work are requested, use mixed mode with template first and `superpowers` second

## Output Requirements

Always state:

- selected mode: `template`, `superpowers`, or `mixed`
- why that mode was chosen
- the next delegated backend skill
- any missing inputs or safety blockers

If the request is mixed, explicitly state the order:

- template first
- `superpowers` second

## Safety Rules

- do not fabricate template inputs or formal docs
- do not skip the PRD -> Spec -> execution order for template document generation
- do not run template sync in apply mode before a preview unless the user explicitly asks
- do not bypass `superpowers` guardrails for coding tasks
- do not route to backend skills in a way that creates a loop

## Example Routes

- "帮我从模板初始化一个新的 AI Agent 工作区" -> `template` -> `$bootstrap-agent-project-template`
- "根据现有资料生成 PRD 和 Spec" -> `template` -> `$run-project-document-pipeline`
- "实现这个功能并写测试" -> `superpowers` -> `$using-superpowers`
- "先用模板起项目，再把第一个功能做完" -> `mixed` -> `$bootstrap-agent-project-template` then `$using-superpowers`

## Reference

Read `references/routing-matrix.md` when the request is ambiguous or spans both systems.
