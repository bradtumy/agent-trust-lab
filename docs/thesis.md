---
id: ATL-THESIS-001
title: Agent Trust Lab Thesis
artifact_type: thesis
status: working
classification: public
version: 0.1
created: 2026-08-28
updated: 2026-08-28
authors:
  - Brad Tumy
related_experiments:
  - ATL-EXP-001
public_sources: []
publication_status: published
---

# Agent Trust Lab Thesis

AI agents are becoming actors in digital systems. They can communicate, retrieve data, invoke tools, spend money, and make decisions on behalf of people and organizations. Existing security controls remain essential, but they do not fully explain whether an agent should be trusted to perform a particular action in a particular context.

## Working position

Agent identity and OAuth are better together.

OAuth credentials can be part of an agent profile. They describe a grant of access, but not the complete trust relationship. A useful agent trust model must also answer:

1. What is this agent?
2. Who owns or operates it?
3. On whose behalf is it acting?
4. What is it authorized to do right now?
5. What evidence will make the action understandable and accountable later?

## Trust model

Agent trust is the combination of:

- **Identity** — the agent, owner, operator, and relevant human principal
- **Authority** — the delegated powers and their limits
- **Intent** — the task or outcome the agent is pursuing
- **Policy** — the rules governing the action
- **Evidence** — the record supporting verification and accountability
- **Lifecycle** — issuance, change, suspension, revocation, and retirement

This is a working model. The lab will test it through concrete agents and revise it when experiments expose gaps.
