# Product Design Guide

This guide helps teams turn a hackathon idea into a product that judges and users can understand.

## Product Brief Template

```md
# Product Brief

## Product Name

## User

## Problem

## Current Workaround

## Product Promise

## Core Workflow

## Success Metric

## Non-Goals

## Demo Path

## Risks and Assumptions
```

## Discovery Questions

- Who has the problem?
- When does it happen?
- What do they do today?
- What is expensive, slow, confusing, or risky about the current workflow?
- What would make the user say the prototype is useful?
- What can be simulated for the demo?
- What must be real?

## Design Outputs

Teams should produce at least three of these:

- User journey.
- Wireframe or screenshot.
- API sketch.
- Data model.
- Architecture diagram.
- Decision log.
- Demo script.

## Architecture Diagram Template

```mermaid
flowchart LR
  User["User"] --> UI["Prototype UI"]
  UI --> API["API or Gateway"]
  API --> Service["Service / Buildly Component"]
  Service --> Data["Data Store"]
  AI["AI Assistant / MCP Tool"] --> API
```

## Decision Log Template

```md
# Decision Log

## YYYY-MM-DD: Decision Title

Decision:

Why:

Alternatives considered:

Risks:

Follow-up:
```

## Design Quality Checklist

- The first screen makes the product purpose obvious.
- The demo follows one coherent user story.
- Empty, loading, error, and success states are considered.
- The team can explain what is real and what is mocked.
- The product does not require hidden setup to understand.
- The architecture supports the demo without pretending to be production-ready.
