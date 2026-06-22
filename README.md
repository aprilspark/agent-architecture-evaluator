# Agent Architecture Evaluator

A Claude Code skill that recommends the best AI agent architecture **and** work pattern based on a context-boundary-centered decision framework.

## Two-Step Decision Framework

Instead of splitting by roles ("one plans, one executes"), this skill evaluates **context boundaries** to decide:

1. **Architecture**: Single Agent / Sub-agents / Agent Team
2. **Work Pattern**: Prompt Chaining / Classify-and-act / Fan-out-and-synthesize / Orchestrator-Worker / Adversarial verification / Generate-and-filter / Tournament / Loop until done

## Installation

### Option 1: Direct Copy

```bash
git clone https://github.com/aprilspark/agent-architecture-evaluator.git ~/.claude/skills/agent-architecture-evaluator
```

### Option 2: Claude Code Plugin

```bash
/plugin install https://github.com/aprilspark/agent-architecture-evaluator
```

## Usage

After installation, the skill auto-triggers when you ask about agent architectures or multi-agent organization. You can also explicitly invoke it:

- "我应该用几个 agent 来做这个项目？"
- "这个项目适合用什么 agent 架构？"
- "Should I use one agent or many for this project?"
- "agent team vs sub-agent — which one?"
- "classify-and-act vs orchestrator-worker"
- "generate-and-filter or tournament?"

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
- **Classify-and-act（原 Routing）**: A classifier dispatches a complete work item to the most appropriate specialized handler (1:1).
- **Fan-out-and-synthesize（原 Parallelization）**: Run many independent sub-tasks in parallel, then synthesize their outputs into one cohesive result.
- **Work-Item Completeness Test**: "Can one expert complete this from start to finish?" Distinguishes Classify-and-act (Yes → 1:1) from Orchestrator-Worker (No → 1:N).
- **Adversarial verification（原 Evaluator-Optimizer）**: A composable layer — independent agents critique output against a rubric to reduce self-preferential bias.
- **Generate-and-filter**: Spawn agents to produce diverse candidates, then filter/deduplicate against a rubric.
- **Tournament**: Competing solutions judged pairwise until one winner remains.
- **Loop until done**: Deterministic loop that spawns agents until a clear stop condition is met.

## Architecture × Work Pattern Matrix

| Work Pattern | Single Agent | Sub-agents | Agent Team |
|---|---|---|---|
| Prompt Chaining | ✓ Internal | ✓ Chain stages | — |
| Classify-and-act (Routing) | — | ✓ Intent routing | ✓ Model routing |
| Fan-out-and-synthesize (Parallelization) | — | ✓ Embarrassingly parallel | ✓ Collaborative parallel |
| Orchestrator-Worker | — | ✓ Info compression | ✓ Self-claim |
| Adversarial verification (Evaluator-Optimizer) | ⚠️ Self-review | ✓ Unbiased review | ✓ Adversarial debug |
| Generate-and-filter | — | ✓ Diverse generation | ✓ Solution pool |
| Tournament | — | ✓ Competitive judging | ✓ Panel judging |
| Loop until done | ✓ Self-loop | ✓ Spawn until condition | ✓ Team iteration |

## Examples

See the [Examples section in SKILL.md](SKILL.md#examples) for full project-specific recommendations covering:
- Todo App (Single Agent + Prompt Chaining)
- Monorepo Research (Sub-agents + Fan-out-and-synthesize)
- Three-Tech-Stack Product (Agent Team + Orchestrator-Worker)
- Code Review (Sub-agents + Classify-and-act + Adversarial verification)
- Multi-Stage Refactoring (Stage-by-stage pattern switching)
- Naming/Tagline Generation (Sub-agents + Generate-and-filter)
- API Design Selection (Sub-agents + Tournament)
- Production Bug Hunt (Sub-agents + Loop until done + Adversarial verification)

## Evaluation Results

| Metric | With Skill | Without Skill | Delta |
|---|---|---|---|
| Pass Rate | 100% (35/35) | 33% (9/27 baseline) | +67% |
| Architecture Accuracy | 5/5 | 3/5 | +2 |
| Work Pattern Accuracy | 5/5 | 0/5 | +5 |
| Two-Step Format | 5/5 | 0/5 | +5 |
| Misconception Callouts | 5/5 | 0/5 | +5 |
| Alternatives Considered | 5/5 | 0/5 | +5 |

> Note: Eval count increased from 27 to 35 with the addition of test cases for Generate-and-filter, Tournament, and Loop until done.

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
