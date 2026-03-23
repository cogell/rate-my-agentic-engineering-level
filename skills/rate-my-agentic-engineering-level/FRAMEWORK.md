# The Five Levels of AI-Assisted Software Engineering

*Adapted from Dan Shapiro's framework, inspired by NHTSA driving automation levels.*

---

## Level 0 — Spicy Autocomplete

**You write. AI suggests.**

> GitHub Copilot, Tabnine, Codeium, Amazon Q autocomplete

- **Boost:** Faster typing. Tab-complete on steroids. Less context-switching to Stack Overflow.
- **Bottleneck:** You're still the only brain in the loop. AI accelerates your keystrokes, but every decision — what goes in each function body, what the boilerplate looks like, how to wire up the imports — is still yours.
- **To climb:** Stop accepting line-level suggestions and start giving AI whole tasks — a test file, a data migration, a docs page — and reviewing the output instead of writing it yourself.

## Level 1 — Assisted Tasks

**You architect. AI handles the chores.**

> ChatGPT, Claude.ai, Gemini — copy-paste workflows, one-off prompts in a browser tab

- **Boost:** Boilerplate, tests, docs, and glue code appear in minutes instead of hours. You stay in flow on the hard stuff.
- **Bottleneck:** You're still deciding what to delegate and when. Each task is a standalone request — you prompt, you wait, you paste. The overhead of task-slicing limits throughput.
- **To climb:** Move to an AI-native editor or agent workflow where the AI works *alongside* you in real-time. Give it read access to your codebase so it builds context instead of you re-explaining it every prompt.

## Level 2 — Paired Development

**You and AI build together, side by side.**

> Cursor (compose mode), Windsurf, Cline, Aider — AI-native editors with codebase context

- **Boost:** 2-5x throughput. You think, AI types. Feels like having a fast junior dev on every task.
- **Bottleneck:** *You are the bottleneck.* Every line still needs your eyes. Your review speed caps the team's output. **This level feels like the finish line — it isn't.**
- **To climb:** Separate thinking from typing. Before letting AI touch code, have it write a research doc and an implementation plan in markdown — files you can annotate, correct, and iterate on. Review the *plan*, not the code. Once the plan is right, the code becomes mechanical. This is the mindset shift that unlocks Level 3.

## Level 3 — Supervised Agent

**AI writes most of the code. You review all of it.**

> Claude Code, Codex CLI, Cursor (agent mode), Devin — terminal-native agents that run multi-step tasks

- **Boost:** 5-20x code output. Features land in hours that used to take sprints. The agent handles entire modules end-to-end.
- **Bottleneck:** Review fatigue. You're reading more code than you ever wrote. It's cognitively draining to QA work you didn't author, and the volume is relentless. This level *feels like regression*.
- **What this looks like in practice:** You develop an annotation cycle. The agent writes a plan. You review it in your editor and leave inline notes — *"use drizzle:generate for migrations, not raw SQL"* … *"no — this should be a PATCH, not a PUT"* … *"remove this section entirely."* You send it back: "address all the notes, update accordingly. **Don't implement yet.**" You repeat 3-6 times until the plan is airtight. Only then: "implement it all, mark each task complete as you go, run typechecks continuously, don't stop until done." Your role during execution shrinks to short corrections — a sentence, a screenshot, a pointer to existing code. You also start running multi-pass reviews — spawning "fresh eyes" reviewer agents against your PRDs and plans, each pass catching what the prior missed. Three or four rounds of independent review before a single line of code is written.
- **To climb:** Invest in automated validation — CI pipelines, integration tests, type checking, linting, canary deploys. Build the safety net that lets you stop reading every line and start trusting the system. The goal: replace your eyes with machines that catch the same things, faster. Start decomposing work into a dependency graph so agents can pick up tasks without you sequencing them.

## Level 4 — Autonomous with Oversight

**You write specs and strategy. Agents execute.**

> Parallel Claude Code agents in git worktrees, Mammoth pipelines, Beads task graphs, custom orchestration scripts

- **Boost:** 20-100x output. You manage a fleet of agents the way a tech lead manages a team. Ship features while you sleep.
- **What this looks like in practice:** You build a pipeline: PRD → implementation plan → task decomposition → parallel execution → docs graduation. The plan gets sliced into a dependency DAG — a graph of tasks with explicit blockers. Agents query for ready work (`bd ready`), claim a task, implement it in an isolated worktree, and move on. You launch waves of 4-8 agents in parallel, each in its own git branch, merging results between waves. A feature that would take a team two sprints ships in an afternoon. Your job is writing the PRD, annotating the plan, and reviewing the merge conflicts between agent branches.
- **Bottleneck:** Specification quality becomes the constraint. Garbage specs produce garbage software. Your skills shift from coding to requirements writing, test design, and validation. The annotation cycle from Level 3 still matters — but now you're annotating specs and acceptance criteria, not implementation plans. You also discover orchestration problems: which tasks can truly parallelize? How do you merge 6 worktrees cleanly? How do you catch when an agent goes off-spec before it wastes 20 minutes?
- **To climb:** Close the feedback loop end-to-end. Automated tests validate agent output. Monitoring catches regressions. Agents self-correct on failure. Encode the pipeline itself as a DAG (a `.dot` file, a workflow definition) so orchestration is automated, not ad-hoc. Remove yourself from the critical path entirely.

## Level 5 — The Dark Factory

**Specs go in. Software comes out. No human in the loop.**

> Custom internal platforms, CI/CD-integrated generation pipelines, self-healing deploys — mostly bespoke, not off-the-shelf yet

- **Boost:** Software at the speed and cost of infrastructure. Small teams (< 5 people) ship what used to require departments.
- **Bottleneck:** Trust. Tooling. Organizational willingness to accept that *nobody reads the code*. The code is an artifact, not a document — validated by tests, not by eyes. (StrongDM's AI division operates here today: no code review, ever. All effort goes to testing and validation tooling.)
- **To climb:** *There is no next level.* The work now is making this reliable, safe, and accessible beyond the small teams of elite engineers who can pull it off today.

---

**The trap:** Most teams plateau at Level 2 because it feels transformative. The real unlock starts at Level 3 — and it requires changing *what you do*, not just *how much AI you use*. The pattern is always the same: review shifts from code → plans → specs → validation systems. At every level, you let go of the thing you were reviewing and move one layer up.
