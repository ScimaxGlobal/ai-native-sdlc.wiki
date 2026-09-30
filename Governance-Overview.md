# 04 - Governance

This folder explains how to keep an AI-native software delivery lifecycle **auditable, controlled, and measurable** once agents write most of the code. The core position, taken from the playbook this kit builds on, is simple: the control objectives your organization already has do not change. What changes is the *mechanism* that enforces each objective and the *evidence* that proves it was enforced.

In a traditional SDLC, most controls are people and meetings: a change advisory board, a reviewer reading every line, a QA gate at the end of a phase. In an AI-native SDLC, the same objectives are met by version-controlled artifacts (`intent.md`, `spec.md`, `plan.md`), policy encoded as skills, deterministic hooks, managed settings that engineers cannot override, branch protection, and telemetry. Humans stay in the loop at the gates where judgment matters.

![](https://raw.githubusercontent.com/wiki/ScimaxGlobal/ai-native-sdlc/images/04-control-layers.svg)

## Documents in this folder

| Document | What it answers | Primary audience |
|---|---|---|
| [Roles-and-RACI.md](Governance-Roles-and-RACI) | Who does what at each stage, and who is accountable for each artifact | Engineering leadership, process owners |
| [Controls-Matrix.md](Governance-Controls-Matrix) | How each traditional control objective is met by an AI-native mechanism, and what evidence it leaves | Security, compliance, internal audit |
| [Metrics-and-KPIs.md](Governance-Metrics-and-KPIs) | Which leading and lagging indicators to track per stage, and how to collect them | Engineering managers, platform team |
| [Adoption-Roadmap.md](Governance-Adoption-Roadmap) | How to roll out the model in phases, with entry and exit criteria | Transformation leads, platform team |
| [Maturity-Model.md](Governance-Maturity-Model) | Where your organization is today and what the next level looks like | Leadership, team leads |
| [Risk-Register.md](Governance-Risk-Register) | What can go wrong, how likely it is, and which mechanism mitigates it | Security lead, risk owners |
| [Audit-Evidence-Guide.md](Governance-Audit-Evidence-Guide) | What evidence each gate produces and how an auditor retrieves it | Auditors, compliance |
| [Change-Management-and-Training.md](Governance-Change-Management-and-Training) | How to bring people along: communication, training, champions | Change management, L&D, team leads |

## How governance fits into the loop

```mermaid
flowchart LR
    I[intent.md<br/>Plan] -->|PO merge| S[spec.md<br/>Design]
    S -->|PO sign-off,<br/>policy owners| P[plan.md<br/>Build]
    P -->|plan accepted| C[Code + tests]
    C -->|feedback loop<br/>+ evals| PR[Pull request]
    PR -->|code owner approval,<br/>release gate hook| PROD[Production]
    PROD -->|control band breach| I
    classDef gate fill:#fde68a,stroke:#b45309,color:#111;
    class PR,PROD gate;
```

Every arrow above is a gate that produces evidence. The documents in this folder describe who owns each gate, how it is enforced, and how to prove it ran.

## Reading order

1. Start with the [Controls-Matrix.md](Governance-Controls-Matrix) if you come from security or compliance.
2. Start with the [Adoption-Roadmap.md](Governance-Adoption-Roadmap) and [Maturity-Model.md](Governance-Maturity-Model) if you are planning a rollout.
3. Start with [Roles-and-RACI.md](Governance-Roles-and-RACI) if you need to explain the operating model to teams.

## Related material

- Playbook overview: [../00-Playbook/AI-Native-SDLC-Playbook.md](Playbook-AI-Native-SDLC-Playbook)
- Stage guides: [../01-Stages/](Stages-01-Plan-Intent)
- Implementation guides: [Managed-Settings-Guide.md](Guides-Managed-Settings-Guide), [Hooks-Guide.md](Guides-Hooks-Guide), [PR-Review-Guide.md](Guides-PR-Review-Guide)
- Checklists: [../06-Checklists/README.md](Checklists-Overview)
- Glossary and FAQ: [../07-Reference/README.md](Reference-Overview)

---

*Based on concepts from Anthropic's AI-Native SDLC Playbook; expanded guidance for implementation.*


---
*Source: [`04-Governance/README.md`](https://github.com/ScimaxGlobal/ai-native-sdlc/blob/main/04-Governance/README.md)*
