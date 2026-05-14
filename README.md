# Agent Architecture Evaluator

A Claude Code skill that recommends the best AI agent architecture **and** work pattern based on a context-boundary-centered decision framework.

## Two-Step Decision Framework

Instead of splitting by roles ("one plans, one executes"), this skill evaluates **context boundaries** to decide:

1. **Architecture**: Single Agent / Sub-agents / Agent Team
2. **Work Pattern**: Prompt Chaining / Routing / Parallelization / Orchestrator-Worker / Evaluator-Optimizer

## Installation

### Option 1: Direct Copy

```bash
git clone https://github.com/aprilspark/agent-architecture-evaluator.git ~/.claude/skills/agent-architecture-evaluator
```

### Option 2: Claude Code Plugin

```
/plugin install https://github.com/aprilspark/agent-architecture-evaluator
```

## Usage

After installation, the skill auto-triggers when you ask about agent architectures or multi-agent organization. You can also explicitly invoke it:

- "我应该用几个 agent 来做这个项目？"
- "这个项目适合用什么 agent 架构？"
- "Should I use one agent or many for this project?"
- "agent team vs sub-agent — which one?"

## Output Format

The skill produces a two-step recommendation:

```markdown
# Architecture Diagnosis: [Architecture] + [Work Pattern]

## Step 1: Agent Architecture — [Single Agent | Sub-agents | Agent Team]
**Context Boundaries:** ...
**Dependencies:** ...
**Project Scale:** ...

## Step 2: Work Pattern — [Pattern Name]
**Why This Pattern for This Architecture:** ...
**How Work Flows:** ...
**Pattern-Specific Risks:** ...
**Why Not [Alternative]:** ...
```

## Key Concepts

- **Context Boundaries**: The core splitting criterion. Tasks sharing files/data are context-coupled → Single Agent. Tasks with clean interfaces are context-isolated → Sub-agents or Team.
- **Work-Item Completeness Test**: "Can one expert complete this from start to finish?" Distinguishes Routing (Yes → 1:1) from Orchestrator-Worker (No → 1:N).
- **Evaluator-Optimizer as Composable Layer**: Can be added on top of any base pattern (Routing+Evaluator, Orchestrator+Evaluator, etc.)

## Architecture × Work Pattern Matrix

| Work Pattern | Single Agent | Sub-agents | Agent Team |
|---|---|---|---|
| Prompt Chaining | ✓ Internal | ⚠️ High overhead | — |
| Routing | — | ✓ Intent routing | ✓ Model routing |
| Parallelization | — | ✓ Embarrassingly parallel | ✓ Collaborative parallel |
| Orchestrator-Worker | — | ✓ Info compression | ✓ Self-claim |
| Evaluator-Optimizer | ⚠️ Self-review | ✓ Unbiased review | ✓ Adversarial debug |

## Examples

See the [Examples section in SKILL.md](SKILL.md#examples) for full project-specific recommendations covering:
- Todo App (Single Agent + Prompt Chaining)
- Monorepo Research (Sub-agents + Parallelization)
- Three-Tech-Stack Product (Agent Team + Orchestrator-Worker)
- Code Review (Sub-agents + Routing + Evaluator-Optimizer)
- Multi-Stage Refactoring (Stage-by-stage pattern switching)

## Evaluation Results

| Metric | With Skill | Without Skill | Delta |
|---|---|---|---|
| Pass Rate | 100% (27/27) | 33% (9/27) | +67% |
| Architecture Accuracy | 5/5 | 3/5 | +2 |
| Work Pattern Accuracy | 5/5 | 0/5 | +5 |
| Two-Step Format | 5/5 | 0/5 | +5 |
| Misconception Callouts | 5/5 | 0/5 | +5 |
| Alternatives Considered | 5/5 | 0/5 | +5 |

## File Structure

```
agent-architecture-evaluator/
├── SKILL.md                    # Main skill definition
├── references/
│   └── ARCHITECTURE_RULES.md   # Detailed evaluation criteria
├── evals/
│   └── evals.json              # Evaluation test cases
└── README.md                   # This file
```

## License

MIT
