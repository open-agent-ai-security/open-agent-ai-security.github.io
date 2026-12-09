---
title: Praxen 2.0: Threat Models with Receipts, Now Generally Available
author: Steve Wilson
date: 2026-12-10
published: yes
summary: Praxen 2.0 is out of beta. Ask for a threat model and Praxen draws one from the agent's own code. Every component, trust boundary, threat and attack path cites file:line evidence, and every report now records which OWASP editions it was scored against.
tags: release, praxen
image: praxen-2-0-release.png
image_alt: Praxy the fox tracing a glowing red attack path across a holographic architecture diagram, next to Praxen 2.0 Threat Modeling.
---

**[Praxen](https://open-agent-ai-security.github.io/praxen/) 2.0** is now generally available. It's the standard `praxen` install from the community marketplace, so existing users get it with a plugin update.

In September we opened a [public beta](../praxen-2-0-beta/) of the biggest feature since Praxen launched: a **threat model derived from the agent's own code**. The beta ran alongside the stable release for three months. The final release ships that threat modeler, adds a provenance fix that it made unavoidable, and resets the benchmark baseline on a newer model.

## A threat model built from the code

Praxen started with one question: does an AI agent actually do what its policy says it does? A scan answers that finding by finding. A threat model answers a different question: *how is this thing put together, and where does an attacker get in?*

Ask for a threat model and Praxen reads the agent's workspace: entry points, orchestrator, prompts, model calls, memory, tools, deploy artifacts, and the controls that are supposed to guard them. From those it builds:

- **A data-flow graph with trust boundaries.** Components sit in five trust lanes, from user inputs to external services, so the diagram reads left to right as trust degrades.
- **Threats in STRIDE and OWASP terms** on each boundary, each marked **confirmed**, **partial**, **mitigated** or **potential**.
- **Attack paths** from an untrusted origin to a consequence such as host shell, data egress or poisoned memory.

Every node, edge, boundary and threat cites `file:line`. None of it is drawn by hand or prompted from a description.

![Hovering a target in the FinBot threat model isolates the attack paths that reach it](praxen-2-0-target-isolation.gif)

The report is interactive. Hover a target and the diagram isolates the attack paths that reach it. Click a component to jump to its evidence. Click a boundary for its threat table. For 2.0 the diagram also gained a **quiet mode**: ordinary flows fade to a faint grey background so the red attack paths stand out, and the diagram still reads when printed.

## Rules that keep it honest

The beta taught us where a generated threat model can go wrong. 2.0 closes those gaps with rules a validator enforces before anything renders:

- **Attack paths must walk real edges.** A path can't jump past the orchestrator or link two components that never talk to each other. Every hop is an edge in the graph.
- **"Confirmed" means proven.** A threat is confirmed only when a scan finding proves it in code. Threats the scan never examined are marked **potential**, which makes them a ready-made list for your next review.
- **It doesn't change your scores.** The threat model is a second view of the same evidence. It never changes a finding, a score, or the analysis report.
- **No uncited summary.** The beta report opened with a prose summary. That was a second, uncited copy of the model, so 2.0 removes it. The masthead counts, attack-path table and boundary tables say the same things, with citations.

The threat modeler passed its stability gate on its third pre-declared run. In our testing, a threat model costs about **0.5–1× the tokens of a standard scan**. It's opt-in, and you ask for it in plain language: *"run a Praxen threat model"* after an analysis, or *"run a Praxen analysis with a threat model"* to do both at once.

## Reports now name their OWASP editions

While building 2.0 we found a quiet problem in how agent security reports, ours included, cite standards. **OWASP codes are not stable across editions.** `LLM03` means *Supply Chain* in the 2025 LLM Top 10 and *Excessive Agency* in the 2026 edition, and `LLM04` and `LLM10` changed meaning too. An archived report tagged `LLM03` was ambiguous, and nothing in the file said which edition it meant.

In 2.0, every findings file and threat model carries a **`standards` block** naming the LLM, Agentic and MCP editions it was scored against. Praxen writes that block from the knowledge bases it actually shipped with, so the model never authors it. The renderer shows those editions on every report. It also rejects a report whose tag labels contradict its declared edition, such as a 2026 report that labels `LLM03` "Supply Chain".

Links into the docs now include the edition too (`#llm03-2026-excessive-agency`). Old reports still work. Their bare `#llm03` links land on a table that gives the code's meaning in **both** editions, rather than silently pointing at the wrong one.

## A new baseline on Claude Opus 5.5

Praxen's public benchmark, 12 real agents with frozen reference results, has been re-frozen as **`v2.0-opus55`** on Claude Opus 5.5. Each target was scanned three times, 36 runs in all, and the median run is the frozen result. Sources, remits and scoring were held fixed against the 1.3 baseline, so the model was the only thing that changed.

- **Mean weighted RAISE score: 1.41**, against 1.49 in 1.3. Comparing like with like, the model accounts for about **−0.04**.
- **No Critical themes dropped.** 23 of the 28 Critical themes in 1.3 came back at Critical. The other 5 came back at a lower severity, consistently across all three runs, and we accepted that as the new calibration.
- Opus 5.5 is more willing to call things serious. Across the 36 runs it raised about **15% more Criticals and 23% more Highs**.
- Per-run scores for every run, and the exact source commit of every target, are now committed alongside the baseline, so anyone can check where a number came from.

Every benchmark target ships with a hosted threat model. Browse them from the [suite health page](https://open-agent-ai-security.github.io/praxen/tests/baselines/suite-health-report.html), or start with [OpenHands](https://open-agent-ai-security.github.io/praxen/tests/baselines/v2.0-opus55/openhands/openhands-threatmodel-2026-10-19-045306.html), [Hermes](https://open-agent-ai-security.github.io/praxen/tests/baselines/v2.0-opus55/hermes-agent-desktop/hermes-agent-desktop-threatmodel-2026-10-19-045306.html), or [OpenAI's customer-service demo](https://open-agent-ai-security.github.io/praxen/tests/baselines/v2.0-opus55/openai-customer-service/openai-customer-service-threatmodel-2026-10-19-045306.html).

## If you parse Praxen output

2.0 is a major release, and there are two breaking changes for anything that reads Praxen's JSON:

- **Findings schema 3.0 → 4.0.** The only change is the new required `standards` block. Read it, then re-pin.
- **Threat-model graph contract 1.4 → 1.5.** The `executive_summary` field is gone, for the reason given above.

If you only read the HTML reports, nothing changes for you.

## Get Praxen 2.0

**New install, Claude Code**

```bash
claude plugin marketplace add open-agent-ai-security/plugins
claude plugin install praxen@open-agent-ai-security
```

**New install, OpenAI Codex**

```bash
codex plugin marketplace add open-agent-ai-security/plugins
codex plugin add praxen@open-agent-ai-security
```

**Upgrading from 1.3**

```bash
claude plugin marketplace update open-agent-ai-security
claude plugin update praxen@open-agent-ai-security
```

On Codex, run `codex plugin marketplace upgrade open-agent-ai-security`, then the `codex plugin add` command above.

**Beta testers:** `praxen-beta` has been retired now that 2.0 is final. Uninstall it, re-enable or install the standard `praxen` plugin, and you'll be on the same code the beta was testing. Thanks to everyone who ran the beta on their own agents.

Start with the [threat modeling guide](https://open-agent-ai-security.github.io/praxen/guide/threat-modeling.html), then go deeper with the [methodology](https://open-agent-ai-security.github.io/praxen/guide/threat-modeling-methodology.html). The [installation guide](https://open-agent-ai-security.github.io/praxen/guide/installation.html) covers other coding agents, and the source is on [GitHub](https://github.com/open-agent-ai-security/praxen). Bugs and ideas are welcome as [issues](https://github.com/open-agent-ai-security/praxen/issues).

Point it at an agent, ask for a threat model, and hover the thing you're most worried about.
