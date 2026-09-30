# 02 - Guides

The stage documents in [../01-Stages/](Stages-01-Plan-Intent) explain *what* happens at each point in the AI-native SDLC loop. The guides in this folder explain *how* to build the mechanisms those stages depend on: the files, settings, scripts, pipelines, and operating routines that turn the playbook into something a team can actually run.

Each guide is self-contained, links to the relevant stage documents and templates, and ends with a checklist. Where a guide shows Claude Code configuration (settings keys, hook payloads, skill and subagent frontmatter, GitHub Actions inputs), the syntax was checked against the Claude Code documentation at the time of writing. Anything that could not be confirmed is marked "verify against current docs". Products described as beta or research preview may change.

![The AI-native loop](https://raw.githubusercontent.com/wiki/ScimaxGlobal/ai-native-sdlc/images/01-ai-native-loop.svg)

---

## How the guides fit together

```mermaid
flowchart TB
    subgraph Context["Context: what Claude knows"]
      CM[CLAUDE-md-Guide]
      SK[Skills-Guide]
    end
    subgraph Enforcement["Enforcement: what Claude can do"]
      HK[Hooks-Guide]
      MS[Managed-Settings-Guide]
    end
    subgraph Scale["Scale and quality"]
      PS[Parallel-Sessions-and-Subagents]
      EV[Evals-Guide]
      PR[PR-Review-Guide]
    end
    subgraph Delivery["Delivery and operations"]
      CI[CI-CD-Integration-Guide]
      CB[Control-Bands-and-Anomaly-Detection]
      SEC[Recurring-Security-Scans]
      OC[Claude-On-Call-Guide]
    end
    ST[Source-of-Truth-and-Legacy-Systems]
    CM --> HK
    SK --> HK
    HK --> MS
    CM --> EV
    SK --> EV
    HK --> EV
    EV --> PR
    PR --> CI
    CI --> CB
    CB --> OC
    SEC --> EV
    OC --> EV
    ST -.-> PR
    ST -.-> CI
```

---

## The guides

### [CLAUDE-md-Guide.md](Guides-CLAUDE-md-Guide)
How to write and maintain the project instruction file that every Claude Code session reads. Covers the file hierarchy (managed, user, project, local, subdirectory, and `.claude/rules/`), starting from `/init`, what to include and leave out, the one-page rule, the "mistake twice" rule for growing the common-mistakes list, the verification block that defines "done", ownership and review, and full one-page examples for a Java/Spring payments service, a TypeScript/React customer portal, and a Python/FastAPI API. Ends with the anti-patterns that make CLAUDE.md files bloated or ineffective.

### [Skills-Guide.md](Guides-Skills-Guide)
How to turn inconsistently enforced institutional knowledge into versioned, centrally updated skills. Includes a decision table for choosing between a skill, CLAUDE.md, a prompt, and a hook; the anatomy of `SKILL.md` and its verified frontmatter fields; writing descriptions that trigger reliably; bundling deterministic scripts; testing triggering; distribution through plugins and a private marketplace; the policy-owner lifecycle; and three complete example skills (`secure-api-review`, `intent-writer`, `brand-ux-review`).

### [Hooks-Guide.md](Guides-Hooks-Guide)
How to enforce rules deterministically at the moment of action. Explains hook events, matchers, the JSON each hook receives on stdin, exit codes (0 allows, 2 blocks and sends stderr to Claude), and JSON decision output. Provides build-time guardrails (formatter on the changed file, protected paths, secret detection, test protection during bug fixes) and approval gates (production deploy gate, "ask" gates), all in both Bash and PowerShell, plus performance tips and a local testing approach.

### [Parallel-Sessions-and-Subagents.md](Guides-Parallel-Sessions-and-Subagents)
How one engineer supervises more than one stream of agent work. Covers parallel sessions in separate git worktrees (`claude --worktree`), splitting work by files to avoid collisions, starting with two or three sessions, and subagents defined in `.claude/agents/` with their frontmatter. Includes four example subagents (verifier, test-writer, doc-writer, security-reviewer) with least-privilege tool lists, and the governance that keeps this safe.

### [Evals-Guide.md](Guides-Evals-Guide)
How to regression-test agent configuration the way you regression-test code. Explains why CLAUDE.md, skills, hooks, prompts, and model changes need evals; how to build an initial suite of 20 to 50 real tasks; an eval JSON schema; runner and check scripts; CI gating on pass rate with critical subsets; the incident-to-eval loop; cost budgeting; and how to handle flaky evals without hiding regressions.

### [PR-Review-Guide.md](Guides-PR-Review-Guide)
How review runs in both directions: Claude reviews incoming PRs and addresses comments on its own PRs, while code owners keep the approval. Compares the managed Code Review service with `claude-code-action`, shows how to write `REVIEW.md` with tagged passes and an Important-vs-Nit severity model, how `@claude` fix requests work, how Claude babysits its own PRs to green, branch protection and CODEOWNERS, monthly tuning, and review metrics.

### [Managed-Settings-Guide.md](Guides-Managed-Settings-Guide)
How a regulated enterprise enforces policy that developers and repositories cannot override. Covers settings precedence, delivery mechanisms and file locations per OS (MDM, registry, system files, admin console), every control from the playbook with its rationale (deny and allow rules, bypass lockout, managed-only permission rules, OS sandbox with domain allowlist and fail-closed startup, credential protection, managed hooks only, marketplace lockdown, sideload blocking, managed MCP, minimum version), a full example `managed-settings.json`, a ring-based rollout plan, and a verification checklist.

### [CI-CD-Integration-Guide.md](Guides-CI-CD-Integration-Guide)
How to put Claude into the delivery pipeline without letting it past the production gate. Covers headless `claude -p`, the adoption sequence (read-only judgment first, then writes as PRs, then environment actions), sandboxing CI jobs, short-lived scoped tokens, agent identity, exposing deploy/status/rollback as environment-scoped MCP tools, autonomy tiers by environment, rehearsed one-command rollback, DORA metrics, and working examples for GitHub Actions and GitLab CI.

### [Control-Bands-and-Anomaly-Detection.md](Guides-Control-Bands-and-Anomaly-Detection)
How production signals re-enter the loop automatically. Introduces statistical process control, rolling mean and standard deviation, and all four Western Electric rules with charts; maps them to 1σ/2σ/3σ response tiers (log, read-only diagnosis, propose action through gates); shows a versioned `bands.yaml`; explains how to design a deterministic, unit-tested detector with no model in the detection path; the trigger layer; the `intent.md` output; and triage decisions that tune the bands.

### [Recurring-Security-Scans.md](Guides-Recurring-Security-Scans)
Why point-in-time security reviews drift and how to replace them with scheduled scanning whose findings flow through normal gates. Describes Claude Security as the playbook presents it (hosted, Claude Enterprise, public beta), setup and scheduling, triage by confidence with logged dismissal reasons, routing bounded findings to reviewed patches and wide findings to `intent.md`, exporting to existing trackers, vulnerability-class evals, and security metrics.

### [Claude-On-Call-Guide.md](Guides-Claude-On-Call-Guide)
How Claude acts as a first responder in an incident channel (Claude Tag in Slack, public beta per the playbook). Explains why the channel is the shared workspace and audit trail, which MCP connections to observability and operations to provide, how post-mortems become versioned lessons in a `lessons/` folder that future investigations read, how small fixes become PRs and large ones become intents, and provides a complete runbook written for both humans and Claude.

### [Source-of-Truth-and-Legacy-Systems.md](Guides-Source-of-Truth-and-Legacy-Systems)
How to coexist with Jira, ServiceNow, and similar tools without two competing originals. Explains the "one authoritative system per artifact" rule, the repo-authoritative and legacy-authoritative options, the minimum bidirectional linkage (record ID in artifacts, commit SHA in records), commit message conventions and how to enforce them, sync automation options, and a decision table.

---

## Which guide do I need?

| Role | Start with | Then read | Why |
|---|---|---|---|
| **Engineer** (individual contributor) | [CLAUDE-md-Guide](Guides-CLAUDE-md-Guide) | [Parallel-Sessions-and-Subagents](Guides-Parallel-Sessions-and-Subagents), [PR-Review-Guide](Guides-PR-Review-Guide) | Day-to-day effectiveness and how your work is reviewed |
| **Tech lead** | [CLAUDE-md-Guide](Guides-CLAUDE-md-Guide), [PR-Review-Guide](Guides-PR-Review-Guide) | [Skills-Guide](Guides-Skills-Guide), [Evals-Guide](Guides-Evals-Guide), [Parallel-Sessions-and-Subagents](Guides-Parallel-Sessions-and-Subagents) | You own CLAUDE.md and REVIEW.md and the quality bar |
| **Platform / DevEx engineer** | [Hooks-Guide](Guides-Hooks-Guide), [Evals-Guide](Guides-Evals-Guide) | [Managed-Settings-Guide](Guides-Managed-Settings-Guide), [CI-CD-Integration-Guide](Guides-CI-CD-Integration-Guide), [Skills-Guide](Guides-Skills-Guide) | You build the guardrails, the eval suite, and the pipelines |
| **Security engineer / AppSec lead** | [Managed-Settings-Guide](Guides-Managed-Settings-Guide), [Recurring-Security-Scans](Guides-Recurring-Security-Scans) | [Hooks-Guide](Guides-Hooks-Guide), [Skills-Guide](Guides-Skills-Guide) (secure-api-review), [PR-Review-Guide](Guides-PR-Review-Guide) | Policy enforcement, scanning, and security review |
| **Policy owner** (security, compliance, brand, UX) | [Skills-Guide](Guides-Skills-Guide) | [Hooks-Guide](Guides-Hooks-Guide) sections 1 and 7 | You own the words in a skill and sign off changes |
| **SRE / on-call lead** | [Claude-On-Call-Guide](Guides-Claude-On-Call-Guide), [Control-Bands-and-Anomaly-Detection](Guides-Control-Bands-and-Anomaly-Detection) | [CI-CD-Integration-Guide](Guides-CI-CD-Integration-Guide) (rollback, autonomy tiers) | Detection, first response, and closing the loop |
| **Release / change manager** | [CI-CD-Integration-Guide](Guides-CI-CD-Integration-Guide) | [Hooks-Guide](Guides-Hooks-Guide) (approval gates), [Source-of-Truth-and-Legacy-Systems](Guides-Source-of-Truth-and-Legacy-Systems) | Gates that must survive, and the audit trail |
| **IT / endpoint management** | [Managed-Settings-Guide](Guides-Managed-Settings-Guide) | [Hooks-Guide](Guides-Hooks-Guide) section 10 | Delivering and verifying policy on every machine |
| **Product owner / product ops** | [Source-of-Truth-and-Legacy-Systems](Guides-Source-of-Truth-and-Legacy-Systems) | [Skills-Guide](Guides-Skills-Guide) (intent-writer), [../01-Stages/01-Plan-Intent.md](Stages-01-Plan-Intent) | Where requirements live and how intents are written |
| **Engineering manager / director** | This README, [Evals-Guide](Guides-Evals-Guide) section 10, [CI-CD-Integration-Guide](Guides-CI-CD-Integration-Guide) section 12 | [Control-Bands-and-Anomaly-Detection](Guides-Control-Bands-and-Anomaly-Detection), [PR-Review-Guide](Guides-PR-Review-Guide) section 9 | Metrics, adoption order, and risk posture |
| **Compliance / audit** | [Managed-Settings-Guide](Guides-Managed-Settings-Guide), [Source-of-Truth-and-Legacy-Systems](Guides-Source-of-Truth-and-Legacy-Systems) | [PR-Review-Guide](Guides-PR-Review-Guide) section 7, [../04-Governance/Controls-Matrix.md](Governance-Controls-Matrix) | Evidence that controls hold |

---

## Suggested reading order for an adoption program

The playbook's resources are listed in a rough adoption order, and these guides follow the same logic: context first, then enforcement, then scale, then automation.

![Adoption roadmap](https://raw.githubusercontent.com/wiki/ScimaxGlobal/ai-native-sdlc/images/07-adoption-roadmap.svg)

1. **Foundation:** [CLAUDE-md-Guide](Guides-CLAUDE-md-Guide), [Managed-Settings-Guide](Guides-Managed-Settings-Guide) (baseline policy), [Hooks-Guide](Guides-Hooks-Guide) (build-time guardrails).
2. **Policy as skills:** [Skills-Guide](Guides-Skills-Guide).
3. **Quality at scale:** [Evals-Guide](Guides-Evals-Guide), [PR-Review-Guide](Guides-PR-Review-Guide), [Parallel-Sessions-and-Subagents](Guides-Parallel-Sessions-and-Subagents).
4. **Pipeline:** [CI-CD-Integration-Guide](Guides-CI-CD-Integration-Guide), [Source-of-Truth-and-Legacy-Systems](Guides-Source-of-Truth-and-Legacy-Systems).
5. **Close the loop:** [Control-Bands-and-Anomaly-Detection](Guides-Control-Bands-and-Anomaly-Detection), [Recurring-Security-Scans](Guides-Recurring-Security-Scans), [Claude-On-Call-Guide](Guides-Claude-On-Call-Guide).

## Templates referenced by these guides

| Template | Used in |
|---|---|
| [CLAUDE.template.md](Templates-CLAUDE-template) | CLAUDE-md-Guide |
| [REVIEW.template.md](Templates-REVIEW-template) | PR-Review-Guide |
| [intent.template.md](Templates-intent-template), [spec.template.md](Templates-spec-template), [plan.template.md](Templates-plan-template) | Skills-Guide, Control-Bands, Source-of-Truth |
| [skills/secure-api-review/SKILL.md](Templates-skills-secure-api-review-SKILL) | Skills-Guide |
| [agents/verifier.md](Templates-agents-verifier) | Parallel-Sessions-and-Subagents |
| [settings/project-settings.json](https://github.com/ScimaxGlobal/ai-native-sdlc/blob/main/03-Templates/settings/project-settings.json), [settings/managed-settings.json](https://github.com/ScimaxGlobal/ai-native-sdlc/blob/main/03-Templates/settings/managed-settings.json) | Hooks-Guide, Managed-Settings-Guide |
| [hooks/production-gate.sh](https://github.com/ScimaxGlobal/ai-native-sdlc/blob/main/03-Templates/hooks/production-gate.sh), [hooks/protect-tests.sh](https://github.com/ScimaxGlobal/ai-native-sdlc/blob/main/03-Templates/hooks/protect-tests.sh), [hooks/protect-paths.sh](https://github.com/ScimaxGlobal/ai-native-sdlc/blob/main/03-Templates/hooks/protect-paths.sh) | Hooks-Guide |
| [ci/agent-evals.yml](https://github.com/ScimaxGlobal/ai-native-sdlc/blob/main/03-Templates/ci/agent-evals.yml), [ci/claude-pr-review.yml](https://github.com/ScimaxGlobal/ai-native-sdlc/blob/main/03-Templates/ci/claude-pr-review.yml), [ci/triage-on-failure.yml](https://github.com/ScimaxGlobal/ai-native-sdlc/blob/main/03-Templates/ci/triage-on-failure.yml) | Evals-Guide, PR-Review-Guide, CI-CD-Integration-Guide |
| [evals/example-eval.json](https://github.com/ScimaxGlobal/ai-native-sdlc/blob/main/03-Templates/evals/example-eval.json), [evals/check.sh](https://github.com/ScimaxGlobal/ai-native-sdlc/blob/main/03-Templates/evals/check.sh) | Evals-Guide |
| [monitoring/bands.yaml](https://github.com/ScimaxGlobal/ai-native-sdlc/blob/main/03-Templates/monitoring/bands.yaml), [monitoring/detect_anomaly.py](https://github.com/ScimaxGlobal/ai-native-sdlc/blob/main/03-Templates/monitoring/detect_anomaly.py) | Control-Bands-and-Anomaly-Detection |

---

*Based on concepts from Anthropic's AI-Native SDLC Playbook; expanded guidance for implementation. Verify configuration keys against current Claude Code documentation.*


---
*Source: [`02-Guides/README.md`](https://github.com/ScimaxGlobal/ai-native-sdlc/blob/main/02-Guides/README.md)*
