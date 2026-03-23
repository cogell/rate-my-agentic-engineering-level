---
name: rate-my-agentic-engineering-level
description: >-
  Assess the user's AI-assisted software engineering maturity level (0-5) by
  analyzing their actual workflows, habits, and automation patterns. Works with
  any toolchain — focuses on behaviors, not specific tools. Produces a rated
  scorecard with evidence and concrete next steps. Use when user says "rate my
  level", "what level am I", "assess my agentic engineering", or "how automated am I".
---

# Rate My Agentic Engineering Level

Assess where someone falls on the Five Levels of AI-Assisted Software Engineering (Spicy Autocomplete → Dark Factory). Rate based on **behaviors**, not tools — the same level can be reached with different stacks.

## Process

### Step 1: Gather Evidence

Use whatever sources are available. Not all will exist — use what you can find.

**Conversation and history (best signal):**
- If `cass` is available, search agent session history (use `--robot` flag)
- If not, review the current conversation and any prior context
- Look at git log for commit patterns (single-author vs agent-assisted, commit frequency, branch patterns)

**Project structure (good signal):**
- Look for planning docs in any form: `plans/`, `docs/`, `*.md` design docs, ADRs, PRDs, RFCs
- Look for task tracking: issue trackers, TODO files, kanban boards, dependency graphs
- Look for agent configuration: `CLAUDE.md`, `AGENTS.md`, `.cursorrules`, `aider.conf`, `.github/copilot-instructions.md`, or equivalent
- Look for CI/automation: `.github/workflows/`, test suites, linting configs, pre-commit hooks

**Ask the user directly if evidence is thin.** A short interview beats guessing:
1. "Walk me through how you built the last feature end-to-end."
2. "When you start a new task, what's the first thing you do with AI?"
3. "Do you review every line of AI-generated code, or do you have other checks?"
4. "Have you ever had multiple AI agents working on different parts simultaneously?"

### Step 2: Score Against Behavioral Signals

For each level, look for **positive signals** (behaviors present) and **absence signals** (expected behaviors that aren't there). The question at each level isn't "what tools do they use?" but "what does the human do vs. what does the AI do?"

| Level | Core Question | Positive Signals | Absence Signals |
|-------|--------------|------------------|-----------------|
| **0** | Does AI write any of your code? | Tab-completion, inline suggestions, copy-paste from chat | No agent tools, no whole-task delegation, AI is a search engine |
| **1** | Do you give AI whole tasks? | "Write me a test for X", "Generate the migration", discrete task hand-offs | Each task is a fresh prompt with no shared context, copy-paste between AI and editor |
| **2** | Does AI work alongside you in real-time? | Codebase-aware agent, interactive pairing, AI proposes + human approves line by line | Human reviews every line, never lets agent run unattended, no planning artifacts |
| **3** | Do you review plans instead of code? | Written plans/specs before implementation, annotation cycles, "don't implement yet" guards, multi-pass reviews, agent runs end-to-end then human reviews output | Human still manually sequences all work, no task decomposition, no parallel execution |
| **4** | Do agents execute from specs with minimal intervention? | Spec-driven pipelines, task dependency graphs, parallel agent execution, wave/batch processing, human writes requirements not code | Human still initiates every agent run, no automated validation gates, orchestration is manual |
| **5** | Does software ship without human review of code? | Automated pipeline from spec to deploy, validation-only feedback loops (tests, monitoring, not eyes-on-code), agents self-correct on failure | — |

### Step 3: Produce the Scorecard

```
## Your Agentic Engineering Level: [N] — [Level Name]

**Level names:** 0=Spicy Autocomplete, 1=Assisted Tasks, 2=Paired Development,
3=Supervised Agent, 4=Autonomous with Oversight, 5=The Dark Factory

### Evidence

**Level [N] behaviors observed:**
- [specific behavior with source — what you saw, not what tool they used]
- [specific behavior with source]

**Level [N+1] behaviors partially present:**
- [emerging patterns — things they do sometimes but not consistently]

**Level [N+1] behaviors missing:**
- [what's absent — be specific about the behavior gap, not the tool gap]

### Where You're Plateauing

[Name the bottleneck in terms of what the human is still doing that they
could stop doing. Frame it as the constraint on throughput, not a moral failing.]

### To Reach Level [N+1]

[3-5 concrete next steps. Focus on workflow changes, not tool adoption.
Each step should describe a behavior shift:
  - "Before writing code, write a plan doc and iterate on it 2-3 times"
  - "Let the agent run for 15 minutes without interrupting"
  - "Replace line-by-line review with automated tests + spot checks"
NOT tool recommendations like "install X" or "use Y"]
```

### Rating Rules

- **Rate on consistent behavior.** The level is where they *usually* operate, not the peak they've touched once. A good heuristic: "if I watched them work on 5 different tasks, what would I see most often?"
- **Half-levels are valid.** "Level 3.5" means solid Level 3 with emerging Level 4 patterns that aren't yet habitual.
- **Context matters.** A solo dev and a team lead show different patterns at the same level. Side projects vs. production codebases have different risk profiles that affect how high someone operates.
- **The plateau is the insight.** The most valuable part of the assessment is identifying *why* they're stuck — the specific bottleneck. Get this right and the next steps write themselves.
- **No evidence = interview.** If you can't find history or project signals, ask the user directly. A 4-question interview (Step 1) gives you enough to rate.

See [FRAMEWORK.md](FRAMEWORK.md) for the full level descriptions with boosts, bottlenecks, and climb strategies.
