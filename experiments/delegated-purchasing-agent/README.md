---
id: ATL-EXP-001
title: Delegated Purchasing Agent
artifact_type: experiment
status: validation
classification: public
version: 0.1
created: 2026-08-28
updated: 2026-08-28
authors:
  - Brad Tumy
related_experiments: []
public_sources:
  - https://github.com/bradtumy/tokenator
publication_status: published
---

# Delegated Purchasing Agent

A small reference agent that attempts a simulated purchase on behalf of a person.

## Current status

The first private reference implementation is complete and its 24 automated tests pass. It combines Tokenator on-behalf-of authorization, a purchasing-agent MCP client, and a Merchant MCP server that acts as the OAuth resource server and policy enforcement point.

A live three-process validation run is still pending. The implementation and setup guide remain private until that run succeeds and the code passes the publication review. This page documents the experiment without implying that a public reference implementation is available.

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

## Implemented scenario

The human asks the agent to purchase an approved office item within a fixed budget from an approved simulated merchant. The agent receives constrained on-behalf-of authority, searches the catalog through MCP, creates an immutable proposal, and pauses for human approval when the amount exceeds the configured threshold.

The merchant binds approval to the exact SHA-256 action digest, rechecks authority before execution, simulates the order, and produces attributable evidence. No real purchase or payment data is used.

## Outputs

1. Agent profile
2. Delegation record
3. OAuth on-behalf-of token with human and agent identity
4. Merchant policy decision
5. Exact-action approval event
6. Simulated transaction receipt
7. Evidence bundle
8. Revocation and adversarial tests

## Limits

The current implementation does not establish production-grade human consent, durable revocation, replay protection, payment safety, or production MCP session behavior. Tokenator is used as an educational authorization server, consistent with its public project scope.

## Next validation

Run Tokenator, the Merchant MCP server, and the purchasing agent together from a clean workstation. Capture the successful evidence bundle and failure results before considering the implementation ready for public release.
