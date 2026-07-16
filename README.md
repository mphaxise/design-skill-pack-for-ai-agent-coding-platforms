# Design Skill Pack for AI Agent Coding Platforms

**Working UX, product-discovery, and research workflows for coding agents that need to evaluate the experience they are building—not only whether the code works.**

I built this Codex-first skill pack to explore what happens when design judgment becomes part of the development loop itself. The current prototype turns four recurring practices—design QA, product-fit review, UX critique, and research framing—into inspectable workflows with working artifact generators, tests, and decision trails.

The goal is not to turn design into a generic checklist. It is to help an agent produce a more useful first pass while keeping evidence quality, tradeoffs, and human judgment visible.

## At a glance

| | |
| --- | --- |
| **Problem** | Coding agents can validate implementation more easily than they can evaluate whether a product is understandable, useful, trustworthy, or grounded in evidence. |
| **What is here** | Four skill contracts, executable artifact generators, artifact templates, automated tests, and a lightweight decision-log system. |
| **Useful for** | Product teams building with coding agents, technical founders who need earlier UX feedback, and designers or researchers exploring how expert practice can be encoded without erasing judgment. |
| **Current status** | A working v0: all four generators run locally, their contracts are tested, and the artifact structures are ready for critique and iteration. |

```mermaid
flowchart LR
    A["Product question or user flow"] --> B["Skill contract"]
    B --> C["Artifact generator"]
    C --> D["Review or research artifact"]
    D --> E["Human judgment"]
    E --> F["Decision trail"]
    F -. "improves the next run" .-> B
```

*The prototype makes the operating loop inspectable: a contract shapes the artifact, a person reviews the judgment, and important decisions become input to later work.*

## Inspect the approach before trying it

- Read the [`design-qa`](skills/design-qa/SKILL.md) or [`research-brief`](skills/research-brief/SKILL.md) contract to see the role, boundaries, and expected output.
- Inspect the [UX-review template](templates/ux_review.md.tmpl) or [research-brief template](templates/research_brief.md.tmpl) to see the artifact structure.
- Follow one [personalization and calibration example](examples/praneet-calibration-2026-03-23.md).
- See how my own design and research perspective is made explicit in the [Praneet lens](docs/praneet-lens.md) and [decision rules](docs/praneet-decision-rules.md).

## The product gap

AI coding agents are increasingly capable at implementation and code review, but product teams still need stronger support for questions such as:

- Is the experience understandable and usable?
- Does the proposed feature solve a meaningful user problem?
- What evidence supports the design decision?
- Where should an agent act autonomously, ask for input, or stop?
- How can design judgment be encoded without flattening it into a generic checklist?

This repository treats those as product and interaction-design problems, not just prompt-engineering tasks.

## How the prototype works

Each workflow combines four layers:

1. A skill contract defines the role, boundaries, inputs, and expected output.
2. An executable generator creates a concrete review or research artifact.
3. A personal-perspective checkpoint makes the operating lens inspectable.
4. A decision trail records important judgments so the system can be evaluated and improved over time.

That structure is intentionally lightweight. It is enough to test whether the workflow improves product thinking before committing to a larger platform or deeper automation.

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

## What I am testing

The larger question is whether coding agents can become better product collaborators when UX research, design critique, and evidence calibration are built into their workflows—and where human interpretation must remain decisive.

This is also a design-management question: if teams increasingly build through agents, how should principles, critique practices, research standards, and escalation points become part of the system without becoming rigid or performative? This repository is my way of making that question testable.

## Related work

- [AI Agent UX Research Platform](https://github.com/mphaxise/ai-agent-ux-research-platform) — the broader research and product-strategy program.
- [GStack Port for Codex](https://github.com/mphaxise/gstack-port-for-codex) — a larger experiment in adapting rigorous workflows across agent runtimes.
- [Awesome Agent UX Research](https://github.com/mphaxise/awesome-agent-ux-research) — the supporting field guide and research collection.
