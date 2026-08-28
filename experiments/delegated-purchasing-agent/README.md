---
id: ATL-EXP-001
title: Delegated Purchasing Agent
artifact_type: experiment
status: proposed
classification: public
version: 0.1
created: 2026-08-28
updated: 2026-08-28
authors:
  - Brad Tumy
related_experiments: []
public_sources: []
publication_status: published
---

# Delegated Purchasing Agent

A small reference agent that attempts a simulated purchase on behalf of a person.

## Why this experiment

Purchasing forces the trust model to become concrete. The agent needs credentials, but credentials alone do not establish the spending purpose, budget, approved merchant, human owner, required approval, evidence, or revocation behavior.

## Questions to test

- How is the agent distinguished from its owner and operator?
- How is authority delegated and constrained?
- Where do OAuth credentials fit in the agent profile?
- When is human approval required?
- What evidence should accompany the transaction?
- How can authority be revoked immediately?
- Who is accountable when the outcome is wrong?

## Initial scenario

The human asks the agent to purchase an approved office item within a fixed budget from an approved merchant. No real purchase or payment data is used in the first version.

## Outputs

1. Agent profile
2. Delegation record
3. Policy decision
4. Approval event
5. Simulated transaction receipt
6. Evidence bundle
7. Revocation test
