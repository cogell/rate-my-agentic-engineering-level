# Rate My Agentic Engineering Level

An AI agent skill that assesses your AI-assisted software engineering maturity level (0-5) based on the [Five Levels framework](https://www.danshapiro.com/blog/2026/01/the-five-levels-from-spicy-autocomplete-to-the-software-factory/) — from Spicy Autocomplete to the Dark Factory.

It analyzes your actual workflows, not self-reporting: agent session history, project structure, tooling patterns, and git habits. Produces a scored assessment with evidence and concrete next steps to reach the next level.

Works with any toolchain — Claude Code, Cursor, Aider, Copilot, Devin, or whatever you use.

## The Five Levels

| Level | Name | You Do | AI Does |
|-------|------|--------|---------|
| 0 | Spicy Autocomplete | Write code | Suggest completions |
| 1 | Assisted Tasks | Architect | Handle chores (tests, docs, boilerplate) |
| 2 | Paired Development | Think and review every line | Type |
| 3 | Supervised Agent | Review plans and output | Write most of the code |
| 4 | Autonomous with Oversight | Write specs and strategy | Execute in parallel |
| 5 | The Dark Factory | Define requirements | Everything else |

## Install

With [skillshare](https://github.com/runkids/skillshare):

```bash
skillshare install github.com/cogell/rate-my-agentic-engineering-level/skills/rate-my-agentic-engineering-level
skillshare sync
```

Or manually copy `skills/rate-my-agentic-engineering-level/` into your agent's skill directory (e.g., `~/.claude/skills/`).

## Usage

Just ask your AI agent:

- "Rate my agentic engineering level"
- "What level am I?"
- "Assess my agentic engineering"
- "How automated am I?"

The skill will gather evidence from your environment, score you against the framework, and tell you exactly where you're plateauing and what to do next.

## What's Inside

```
skills/
  rate-my-agentic-engineering-level/
    SKILL.md        # Assessment process and scoring rubric
    FRAMEWORK.md    # The full Five Levels framework with boosts, bottlenecks, and climb strategies
```

## Credits

Framework adapted from [Dan Shapiro's Five Levels](https://www.danshapiro.com/blog/2026/01/the-five-levels-from-spicy-autocomplete-to-the-software-factory/) with commentary from [Simon Willison](https://simonwillison.net/2026/Jan/28/the-five-levels/) and practices from [Boris Tane's Claude Code workflow](https://boristane.com/blog/how-i-use-claude-code/).
