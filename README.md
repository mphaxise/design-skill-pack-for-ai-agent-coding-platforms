# Design Skill Pack for AI Agent Coding Platforms

**A runnable prototype for bringing UX review, design QA, product-fit assessment, and research framing into AI-assisted software development.**

Give the repository a short description of a product, feature, flow, or research question. It produces a structured Markdown artifact that makes the evidence bar, assumptions, risks, and decisions requiring human judgment explicit.

I am using this project to test a practical question: as designers and researchers work closer to code, can their methods become part of an agent’s development loop without reducing design judgment to a checklist?

The current v0 is an evaluation scaffold. It does not inspect a live interface or conduct research by itself.

## What you can use today

| Workflow | Give it | It produces | Useful when |
| --- | --- | --- | --- |
| [`/design-qa`](skills/design-qa/SKILL.md) | A feature and target user | Severity-ranked findings, reproduction paths, and user impact | Checking experience quality before release |
| [`/ux-review`](skills/ux-review/SKILL.md) | A flow, target user, and context | Prioritized issues, fixes, rationale, and open questions | Improving a flow during design or implementation |
| [`/pmf-review`](skills/pmf-review/SKILL.md) | A product and audience segment | Evidence labels, fit risks, and validation actions | Testing product or feature-market assumptions before committing scope |
| [`/research-brief`](skills/research-brief/SKILL.md) | A topic, audience, and decision | Hypotheses, method plan, risks, and next actions | Framing research around a real product decision |

Every workflow has three parts:

1. A skill contract defines the agent’s job, boundaries, and required output.
2. A deterministic Python generator creates an artifact that can be inspected and tested.
3. A practitioner lens applies explicit quality, evidence, risk, and escalation rules.

## Fastest way to try it

Requirements: Python 3.10 or newer and `make`. The prototype has no third-party Python dependencies.

```bash
git clone https://github.com/mphaxise/design-skill-pack-for-ai-agent-coding-platforms.git
cd design-skill-pack-for-ai-agent-coding-platforms
make check-contracts
make test
```

Generate a UX review scaffold:

```bash
PYTHONPATH=src python3 -m skillpack.cli generate-ux-review \
  --flow "Checkout onboarding" \
  --target-user "First-time shopper" \
  --context "Mobile checkout with guest and account paths"
```

Open the generated file:

```bash
sed -n '1,220p' outputs/ux-review-checkout-onboarding.md
```

The artifact should contain:

- prioritized UX issues and recommended fixes
- rationale tied to user outcomes
- an explicit evidence and assumption boundary
- a `Praneet POV Applied` section
- a `Needs Your Judgment` section for decisions the system should not make silently

## Use it with an AI coding agent

The CLI is the deterministic test harness. To test the actual agent workflow, point your coding agent at one contract and give it real context from the product you are building.

For example:

```text
Read skills/ux-review/SKILL.md and docs/praneet-lens.md.

Review our first-time checkout flow for mobile shoppers. The flow is in
src/checkout/, and the current implementation prioritizes guest checkout.
Follow the skill's output contract, label anything not supported by evidence
as an assumption, and stop at the required human-judgment gates.
```

This repository does not yet provide a one-command Codex installation. The files under [`skills/`](skills/) are inspectable workflow contracts that can be referenced directly or adapted for an agent platform.

## Generate each artifact

Design QA:

```bash
PYTHONPATH=src python3 -m skillpack.cli generate-design-qa \
  --feature "Onboarding Flow" \
  --target-user "New users"
```

Product or feature-market fit review:

```bash
PYTHONPATH=src python3 -m skillpack.cli generate-pmf-review \
  --product "Design Skill Pack" \
  --segment "UX practitioners"
```

UX review:

```bash
PYTHONPATH=src python3 -m skillpack.cli generate-ux-review \
  --flow "Activation Flow" \
  --target-user "Product builders"
```

Research brief:

```bash
PYTHONPATH=src python3 -m skillpack.cli generate-research-brief \
  --topic "AI-assisted design critique" \
  --audience "Designers and engineering leads" \
  --decision "Decide whether to test the workflow with one product team"
```

By default, generated artifacts are written to `outputs/`. Use `--out path/to/file.md` to choose a different destination. Run the CLI help to see every input:

```bash
PYTHONPATH=src python3 -m skillpack.cli --help
```

## How to test the repository

### 1. Validate the contracts and practitioner lens

```bash
make check-contracts
```

This checks that all four workflows declare their objective, required output, handoffs, prohibited behavior, human decision gates, and security constraints.

### 2. Run the automated suite

```bash
make test
```

The suite tests contract validation, all four generators, CLI integration, decision logging, and lens behavior.

### 3. Run an end-to-end artifact check

```bash
PYTHONPATH=src python3 -m skillpack.cli generate-research-brief \
  --topic "Onboarding abandonment" \
  --audience "First-time users" \
  --decision "Choose the next onboarding experiment" \
  --out /tmp/onboarding-research-brief.md

test -s /tmp/onboarding-research-brief.md
grep -q "Needs Your Judgment" /tmp/onboarding-research-brief.md
```

### 4. Evaluate whether the skill changes agent behavior

Run the same product question twice: once as an ordinary agent request, then again with the relevant `SKILL.md` and lens in context. Compare the results:

- Are claims separated from assumptions?
- Are findings tied to user impact rather than visual preference alone?
- Is evidence quality visible?
- Are high-stakes tradeoffs left for human judgment?
- Does the output follow the required contract?

That comparison is the core experiment this repository is designed to support.

## How the prototype works

```mermaid
flowchart LR
    A["Product, flow, or research question"] --> B["Skill contract"]
    B --> C["Agent workflow or Python generator"]
    D["Practitioner lens"] --> C
    C --> E["Structured Markdown artifact"]
    E --> F["Human critique and decision"]
    F --> G["Optional decision trail"]
```

The default [Praneet lens](docs/praneet-lens.md) prioritizes user clarity and trust, makes evidence standards explicit, rejects dark patterns and vanity metrics, and asks for input at consequential taste or strategy gates. The machine-readable version is [`skills/contracts/praneet-lens.json`](skills/contracts/praneet-lens.json).

Generators accept `--lens-path` if you want to test a different operating lens:

```bash
PYTHONPATH=src python3 -m skillpack.cli generate-ux-review \
  --flow "Activation Flow" \
  --target-user "Product builders" \
  --lens-path path/to/your-lens.json
```

## Decision trails

The repository can record important design and product decisions separately from generated artifacts:

```bash
PYTHONPATH=src python3 -m skillpack.cli log-decision \
  --skill /research-brief \
  --stage strategy-gate \
  --decision "Test a narrower research scope" \
  --rationale "We need a decision this week" \
  --confidence 0.82 \
  --needs-user-input \
  --tags research,strategy
```

Build a Markdown playbook from the log:

```bash
make playbook
```

The decision log does not automatically retrain or modify the generators. It creates an inspectable trail for later evaluation and iteration.

## Current limits

- The Python generators create deterministic starting artifacts from short text inputs. They do not inspect screenshots, application code, analytics, or live sessions.
- Generated findings are heuristic scaffolds, not evidence from usability testing or market research.
- The research workflow creates a brief; it does not recruit participants, conduct sessions, or synthesize findings.
- The contracts are Codex-first, but cross-platform portability has not yet been validated.
- Human review remains necessary, especially for evidence claims, strategic choices, and irreversible recommendations.

## Repository map

- [`skills/`](skills/) contains the four workflow contracts and machine-readable contract data.
- [`src/skillpack/`](src/skillpack/) contains the CLI, generators, lens loader, and decision-log helpers.
- [`templates/`](templates/) contains the Markdown artifact structures.
- [`tests/`](tests/) contains contract, generator, CLI, logging, and lens tests.
- [`docs/`](docs/) contains the product rationale, practitioner lens, and decision rules.
- [`examples/`](examples/) contains calibration material.
- `outputs/` is the ignored local destination for generated artifacts.

## Related work

- [AI Agent UX Research Platform](https://github.com/mphaxise/ai-agent-ux-research-platform) explores the broader research and product landscape.
- [GStack Port for Codex](https://github.com/mphaxise/gstack-port-for-codex) adapts a wider set of product and engineering workflows for Codex.
- [Awesome Agent UX Research](https://github.com/mphaxise/awesome-agent-ux-research) collects the supporting tools, patterns, and research.
