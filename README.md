# AURA Forge

A governed, adaptive workflow for AI-assisted engineering changes, with human oversight, risk-based policy gates, and reproducible evaluation.

## Repository status

This repository currently hosts the FitGPT codebase, the project whose agent workflow AURA Forge grew out of. The standalone framework code is being added. Until then, the demo video below shows the framework in action.

## The problem

AI coding agents are fast, but speed without control is a liability. An agent can produce a change that looks right, passes a quick glance, and still be wrong, wasteful, or unsafe to merge. Most agent setups have no real answer to three questions: which model should handle this change, what checks must it pass before a human trusts it, and what happens when it fails a check.

AURA Forge is my answer to those questions. I built it as my LaunchCode Agentic Engineering capstone (August to September 2026), growing it out of the agent workflow I had already built for FitGPT.

## How it works

- Routing: each engineering change is assessed for risk and complexity, then routed to the model and path that fit it, instead of sending everything to the biggest model by default.
- Policy gates: changes pass through risk-tiered gates. Low risk changes move quickly. High risk changes are held for human review before anything proceeds.
- Human in the loop: a person stays in charge of the decisions that matter. The system prepares, checks, and presents; the human approves.
- Fail closed: when a change fails a gate or a check errors out, the default is stop, not proceed. Nothing slips through on an error.
- Evaluation harness: routing and gate decisions are tested against a fixed evaluation set, so quality claims are measured the same way every run, not argued from anecdotes.
- Operations runbook: the workflow ships with a runbook covering how it runs day to day, what the failure modes are, and how a human takes over.

## Measured results

Evaluated on the capstone evaluation set, baseline agent workflow versus the same workflow with AURA Forge routing and gates:

| Measure | Baseline | With AURA Forge |
| --- | --- | --- |
| Evaluation quality | 44 / 48 | 48 / 48 |
| Model cost | baseline | down 19% |
| Model time | baseline | down 41% |

The quality went up while the cost and time went down, because harder changes got more scrutiny and easier changes stopped paying for capacity they did not need.

## Demo

Watch the capstone demo: https://youtu.be/WxEXCWC75vs

## Tech stack

Python, FastAPI ecosystem, LLM agents, MCP (Model Context Protocol).

## What I would do next

- Add per-change cost and latency reporting, so every routed change carries its own measured numbers.
- Extend the evaluation set with failure cases drawn from real runs, especially cases where the correct behavior was to stop.
- Package the policy gates as reusable configuration, so another project can adopt the gates without adopting the whole framework.
