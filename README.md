# js-security-audit

A coding-agent skill that turns your agent into a security auditor for JavaScript and TypeScript codebases. It orchestrates isolated agents through reconnaissance, coverage-led hunting, candidate validation, structured output, independent record verification, and target-neutral reporting.

It covers vanilla browser JavaScript and jQuery plugins, React and other front-end frameworks (Vue, Angular, Svelte), Node, Deno, and Bun services, Express/Fastify/Nest APIs, Next.js/Nuxt/Remix/SvelteKit apps, npm packages, Electron apps, serverless and edge handlers, and CMS admin or block-editor scripts.

This is a JavaScript-scoped derivative of [cloudflare/security-audit-skill](https://github.com/cloudflare/security-audit-skill) (the general `security-audit` skill), based on upstream commit [`c1c8a8c`](https://github.com/cloudflare/security-audit-skill/commit/c1c8a8c1471069fb0e188eeaff69b8e8db6564a8). The workflow, validators, and schema are unchanged from that commit. The JavaScript scope, `JS-AND-NODE.md`, and the JavaScript reconnaissance and attack-class items are additions. For targets with no JavaScript or TypeScript, use the upstream skill.

## What it does

The skill runs a structured audit in six phases:

1. **Reconnaissance** -- map architecture, trust boundaries, input surfaces, prior evidence, and deterministic coverage in `architecture.md` and `coverage-ledger.json`.
2. **Coverage-led hunting** -- assign isolated hunters from ledger units, record their checks, and use coverage critics to find gaps.
3. **Candidate validation** -- give every unique candidate to a fresh verifier that tries to disprove it.
4. **Structured output** -- write `confirmed`, `needs_validation`, and `rejected` records to `findings.json` and validate them against `report-schema.json`.
5. **Independent record verification** -- fresh agents verify final source claims. Material replacements receive another independent verifier.
6. **Target-neutral reporting** -- derive `REPORT.md`, `FINDINGS-DETAIL.md`, and `NEEDS-VALIDATION.md` from the verified records and coverage ledger.

In a mixed-language repository, a full audit is scoped to the JavaScript and TypeScript surfaces. Code in other languages is read wherever it holds a control a JavaScript path depends on, but other-language entry surfaces are recorded as `out_of_scope` rather than `covered`.

## Files

| File | Purpose |
|------|---------|
| `SKILL.md` | Setup, JavaScript scope, core principles, platform terminology, workflow overview, and audit anti-patterns |
| `JS-AND-NODE.md` | JavaScript ecosystem companion: vanilla DOM, React, runtime semantics, framework boundaries, and package toolchain classes |
| `RECONNAISSANCE.md` | Phase 1 reconnaissance prompts and synthesis instructions |
| `HUNTING.md` | Phase 2 orchestration, hunting methodology, and validation rules |
| `ATTACK-CLASSES.md` | Core, wildcard, and obvious-things attack prompts |
| `MEMORY-SAFETY-AND-BINARY.md` | Memory-safety, binary, and kernel hunting classes for native targets |
| `AI-AND-LLM.md` | Prompt-injection, agent/tool, and output-handling hunting classes for LLM-backed targets |
| `WEB-PROTOCOL-AND-AUTH.md` | HTTP request-framing, cache, and authentication-protocol hunting classes |
| `CLIENT-SIDE.md` | DOM-injection, messaging-trust, UI-redress, and prototype-pollution hunting classes |
| `SUPPLY-CHAIN-AND-RELEASE.md` | Dependency, CI, release, signing, update, plugin, and extension hunting classes |
| `CLOUD-AND-DEPLOYMENT.md` | IAM, infrastructure-as-code, container, serverless, ingress, and runtime-configuration hunting classes |
| `PROTOCOLS-RPC-AND-MESSAGING.md` | RPC, serialization, queue, broker, webhook, and streaming-protocol hunting classes |
| `RESOURCE-EXHAUSTION-AND-AVAILABILITY.md` | Shared resource, quota, queue, worker, and operator-spend hunting classes |
| `DATA-ISOLATION-AND-LIFECYCLE.md` | Tenant isolation, cache, search, export, backup, migration, deletion, and restore hunting classes |
| `DESKTOP-MOBILE-AND-LOCAL-IPC.md` | Native app, deep-link, webview, exported-component, helper, daemon, and local-IPC hunting classes |
| `VALIDATION-AND-REPORTING.md` | Phases 3–6 candidate validation, structured output, record verification, and reporting |
| `report-schema.json` | JSON schema for all three `findings.json` verdicts |
| `validate-findings.cjs` | Zero-dependency validator for `findings.json` in Phases 4 and 5 |
| `validate-findings.test.cjs` | Findings-validator tests |
| `validate-coverage-ledger.cjs` | Zero-dependency validator for `coverage-ledger.json` in Phases 1–5 |
| `validate-coverage-ledger.test.cjs` | Coverage-ledger validator tests |

## Installation

Install the skill with the [Skills CLI](https://skills.sh):

```bash
npx skills add https://github.com/vanshk141999/js-security-audit-skill \
  --skill js-security-audit
```

Use `--global` for a user-level installation:

```bash
npx skills add https://github.com/vanshk141999/js-security-audit-skill \
  --skill js-security-audit \
  --global
```

Run `npx skills --help` for agent-selection and non-interactive options.

## Usage

Start your coding agent in (or pointed at) the JavaScript or TypeScript codebase you want to audit, then ask it to do a security audit:

```
security audit this codebase
```

```
review ./src/components for XSS
```

```
do a full security review, output to ~/audits/my-app
```

The skill is guidance by default. Security questions, focused reviews, and triage use only the relevant parts of the skill and write no files. A full audit runs only when you explicitly ask to audit or pen-test a codebase, ask for a full, comprehensive, or end-to-end review, or request report artifacts. In full audit mode, an unspecified output directory defaults to `~/js-security-audit/<repo-name>/run-<N>`. The workflow writes inside the target repository only when you explicitly select a directory that version control ignores.

## Requirements

- A coding agent with a model that supports tool use and parallel sub-agents
- Node.js for the zero-dependency findings and coverage-ledger validators
- An OS-enforced sandbox for target-controlled builds, tests, processes, browsers, emulators, fuzzers, and fixtures. It must disable external networking, use a sanitized allowlisted environment, enforce resource limits, and allow writes only to assigned scratch paths. Without these controls, the workflow keeps the lead as `needs_validation` instead of executing target code.

## Design principles

- **Only confirm established boundary failures.** Keep a source-grounded blocked lead as `needs_validation` with its exact unresolved fact.
- **Adversarial validation.** The agent that checks a finding is never the agent that found it.
- **Severity requires impact.** Likelihood x impact, not deviation from a checklist.
- **Defense-in-depth gaps are not vulnerabilities.** If Layer A prevents the attack, the absence of Layer B is a hardening note.
- **Multiple runs improve coverage.** Repeated runs against the same repo are additive and target the gaps earlier runs left.

## License

MIT -- see [LICENSE](LICENSE). Derived from [cloudflare/security-audit-skill](https://github.com/cloudflare/security-audit-skill), copyright Cloudflare, Inc.
