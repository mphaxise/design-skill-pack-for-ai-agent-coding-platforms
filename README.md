# Design Skill Pack for AI Agent Coding Platforms

**UX and product-design workflows that help coding agents evaluate the experience they are building—not only whether the code works.**

This Codex-first skill pack experiments with bringing stronger UX review, product discovery, research framing, and design QA into agent-assisted software development.

## The product gap

AI coding agents are increasingly capable at implementation and code review, but product teams still need stronger support for questions such as:

- Is the experience understandable and usable?
- Does the proposed feature solve a meaningful user problem?
- What evidence supports the design decision?
- Where should an agent act autonomously, ask for input, or stop?
- How can design judgment be encoded without flattening it into a generic checklist?

This repository treats those as product and interaction-design problems, not just prompt-engineering tasks.

## Current skill set

- **`/design-qa`** — identify usability, interaction, accessibility, and experience-quality risks
- **`/pmf-review`** — examine product–market and feature–market assumptions
- **`/ux-review`** — critique a flow from the user’s perspective and prioritize improvements
- **`/research-brief`** — turn an emerging product question into a structured research brief

The v0 establishes explicit role boundaries and security constraints for each skill, then implements working artifact-generation paths so the system can be tested rather than discussed only in theory.

## Design principles

- Preserve uncertainty and evidence quality instead of manufacturing confidence.
- Separate product judgment from implementation correctness.
- Make recommendations inspectable and open to human review.
- Ask for user input only when ambiguity materially changes the output.
- Treat the practitioner’s operating lens as a visible design choice, not hidden objectivity.
- Start with small working probes before committing to platform-scale architecture.

## Try it

Validate the role contracts:

```bash
make check-contracts
```

Run the test suite:

```bash
make test
```

Generate a research brief:

```bash
PYTHONPATH=src python3 -m skillpack.cli generate-research-brief \
  --topic "Codex-first Design Skill Pack" \
  --audience "UX practitioners and PMs"
```

Generate the other skill artifacts:

```bash
PYTHONPATH=src python3 -m skillpack.cli generate-design-qa \
  --feature "Onboarding Flow" \
  --target-user "New users"

PYTHONPATH=src python3 -m skillpack.cli generate-pmf-review \
  --product "Design Skill Pack" \
  --segment "UX practitioners"

PYTHONPATH=src python3 -m skillpack.cli generate-ux-review \
  --flow "Activation Flow" \
  --target-user "Product builders"
```

Generated artifacts are written under `outputs/`.

## Decision trails

The project also explores making product and design judgment more visible through structured decision logs.

```bash
PYTHONPATH=src python3 -m skillpack.cli log-decision \
  --skill /research-brief \
  --stage strategy-gate \
  --decision "Choose confidence-first brief scope" \
  --rationale "Current cycle prioritizes trust and clarity" \
  --confidence 0.82 \
  --needs-user-input \
  --tags lens,strategy \
  --milestone v0-personalization
```

Build the evolving playbook from those logs:

```bash
PYTHONPATH=src python3 -m skillpack.cli build-playbook
```

## Repository structure

- `docs/`: strategy, planning, role boundaries, and review artifacts
- `skills/`: skill specifications and operating guidance
- `src/`: executable helpers for the working MVP workflows
- `tests/`: automated checks
- `logs/`: design and product decision trails
- `outputs/`: generated review and research artifacts

## What this experiment is testing

The larger question is whether coding agents can become better product collaborators when UX research, design critique, and evidence calibration are built into their workflows—and where human interpretation must remain decisive.