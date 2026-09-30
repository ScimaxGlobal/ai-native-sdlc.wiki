# AI-Native SDLC — Playbook & Implementation Kit

A complete, implementation-ready documentation kit for running the software delivery lifecycle with Claude and
Claude Code, based on Anthropic's article
[*The AI-Native SDLC Playbook*](https://claude.com/blog/the-ai-native-sdlc-playbook) and expanded with detailed
how-tos, governance material, checklists, working templates and diagrams.

![The AI-native SDLC loop](https://raw.githubusercontent.com/wiki/ScimaxGlobal/ai-native-sdlc/images/01-ai-native-loop.svg)

## The idea in one paragraph

Coding agents have made writing code cheap. The bottleneck has moved to every stage that still runs at human
speed: planning, review, security, release governance and operations. An AI-native SDLC keeps the old control
objectives but swaps in new mechanisms. Each stage produces a **version-controlled artifact** that the next stage
reads (`intent.md → spec.md → plan.md → code + tests → PR`). **People own the gates, agents own the work between
them.** Production signals flow back in as new intent, so the lifecycle becomes a **loop**, not a line.

## How this kit is organised

| Folder | What's inside | Start here if you… |
|---|---|---|
| [`00-Playbook/`](Playbook-AI-Native-SDLC-Playbook) | **The playbook** — the complete end-to-end narrative, principles, all six stages, governance, metrics, roadmap | want the whole picture |
| [`01-Stages/`](Stages-Overview) | One deep-dive per stage: roles, prerequisites, step-by-step how-to, prompts, worked example, metrics, entry/exit criteria | are running a specific stage |
| [`02-Guides/`](Guides-Overview) | How-to guides for each mechanism: `CLAUDE.md`, skills, hooks, subagents, evals, PR review, managed settings, CI/CD, control bands, scans, on-call, source of truth | are building the machinery |
| [`03-Templates/`](Templates-Overview) | Copy-paste templates and **working scripts**: artifact templates, filled examples, skills, subagents, settings, hooks, CI workflows, evals, anomaly detection | want to install it in a repo |
| [`04-Governance/`](Governance-Overview) | RACI, controls matrix, metrics & KPIs, adoption roadmap, maturity model, risk register, audit evidence, change management | own risk, compliance or the rollout |
| [`05-Diagrams/`](Diagrams-Overview) | Nine SVG diagrams (+ PNG renders) used throughout | need visuals for a deck or wiki |
| [`06-Checklists/`](Checklists-Overview) | Readiness assessment, stage-gate checklists, security review, platform setup, repo onboarding, incident-to-eval | want to check you're ready |
| [`07-Reference/`](Reference-Overview) | Glossary, FAQ, prompt library, sources and further reading | need a definition or a ready prompt |

## The six stages at a glance

| # | Stage | Artifact produced | Human gate | Key mechanism |
|---|---|---|---|---|
| 1 | [Plan](Stages-01-Plan-Intent) | `intent.md` | Product owner merges | Claude interviews the originator; template as a skill |
| 2 | [Design](Stages-02-Design-Spec) | `spec.md` | PO signs off; policy owners resolve flags | Org policies encoded as skills |
| 3 | [Build](Stages-03-Build-Plan-Mode) | `plan.md`, code, tests | Engineer accepts plan | Plan mode, `CLAUDE.md`, skills, hooks, parallel worktrees, subagents |
| 4 | [Test](Stages-04-Test-Feedback-Loops-and-Evals) | Verified change, eval results | CI green; eval threshold | Self-verification loops, continuous evals |
| 5 | [Deploy](Stages-05-Deploy-Review-and-Gates) | Reviewed PR, release | Code owner approves; named manager releases | Two-way AI review, approval-gate hooks, managed settings, CI/CD via MCP |
| 6 | [Maintain](Stages-06-Maintain-Close-the-Loop) | New `intent.md`, post-mortems, evals | Service owner triages | Control bands, scheduled scans, Claude on call |

## Suggested reading paths

- **Executive (30 min):** [Playbook](Playbook-AI-Native-SDLC-Playbook) §1–3 and §11–14 →
  [Adoption Roadmap](Governance-Adoption-Roadmap) → [Maturity Model](Governance-Maturity-Model)
- **Product owner (1 h):** Playbook §4–6 → [Stage 1](Stages-01-Plan-Intent) → [Stage 2](Stages-02-Design-Spec) →
  [Prompt Library](Reference-Prompt-Library)
- **Engineer (2 h):** Playbook §7–9 → [Stage 3](Stages-03-Build-Plan-Mode) → [CLAUDE.md guide](Guides-CLAUDE-md-Guide) →
  [Parallel sessions & subagents](Guides-Parallel-Sessions-and-Subagents) → [Templates](Templates-Overview)
- **Platform / DevEx (half day):** [Hooks](Guides-Hooks-Guide) → [Managed settings](Guides-Managed-Settings-Guide) →
  [Evals](Guides-Evals-Guide) → [CI/CD](Guides-CI-CD-Integration-Guide) → [Platform setup checklist](Checklists-Platform-Setup-Checklist)
- **Security & compliance:** [Controls Matrix](Governance-Controls-Matrix) → [Risk Register](Governance-Risk-Register) →
  [Audit Evidence](Governance-Audit-Evidence-Guide) → [Security Review Checklist](Checklists-Security-Review-Checklist)
- **SRE / on-call:** [Stage 6](Stages-06-Maintain-Close-the-Loop) → [Control bands](Guides-Control-Bands-and-Anomaly-Detection) →
  [Claude on call](Guides-Claude-On-Call-Guide)

## Quick start: install into a pilot repository

1. Read [`03-Templates/README.md`](Templates-Overview) and copy the recommended layout into the repo.
2. Run `/init` in Claude Code, then trim the result using [`CLAUDE.template.md`](Templates-CLAUDE-template).
3. Copy `.claude/settings.json` from [`settings/project-settings.json`](https://github.com/ScimaxGlobal/ai-native-sdlc/blob/main/03-Templates/settings/project-settings.json) and the
   scripts in [`hooks/`](https://github.com/ScimaxGlobal/ai-native-sdlc/tree/main/03-Templates/hooks). Make them executable.
4. Add [`REVIEW.md`](Templates-REVIEW-template) and the [PR review workflow](https://github.com/ScimaxGlobal/ai-native-sdlc/blob/main/03-Templates/ci/claude-pr-review.yml).
5. Capture your first feature as an `intent.md` using the [worked example](Templates-examples-intent-claims-status) as a guide.
6. Walk it through the stages with the [Stage-Gate Checklists](Checklists-Stage-Gate-Checklists).

## Running example

Every stage document follows the same feature end to end — an insurer's **claims status self-service** portal
panel, motivated by status calls consuming roughly a third of contact-centre time — so you can see how one idea
becomes `intent.md`, `spec.md`, `plan.md`, code, a reviewed PR, a gated release and finally a monitored service.

## Attribution and disclaimer

Concepts are drawn from Anthropic's *The AI-Native SDLC Playbook* (credited contributors: Jim Blackhurst,
Will Steuk, Jamal Arif). This kit's prose, templates, scripts and diagrams are an independent implementation aid,
not official Anthropic documentation. Product features described as beta were so at the time of the source
article. Configuration keys and CLI flags change — verify against the current
[Claude Code documentation](https://code.claude.com/docs/en/overview) before production rollout. Compliance
mappings are indicative and not legal advice.


---
*Source: [`README.md`](https://github.com/ScimaxGlobal/ai-native-sdlc/blob/main/README.md)*
