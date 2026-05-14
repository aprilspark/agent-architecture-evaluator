---
name: agent-architecture-evaluator
description: >
  Recommends the best AI agent architecture (single-agent, sub-agent orchestration, or multi-agent team)
  and work pattern (prompt chaining, routing, parallelization, orchestrator-worker, evaluator-optimizer)
  based on a context-boundary-centered decision framework. Use this skill whenever the user is planning
  an AI/agent project, deciding how to split work across agents, asking about agentic architectures,
  wondering whether to use multiple agents, or describing a project that involves coordinating AI tasks.
  Also trigger when the user mentions "agent team", "sub-agent", "multi-agent", "agent orchestration",
  "agentic workflow", or asks "should I use one agent or many?"
---

# Agent Architecture & Work Pattern Evaluator

## Why Context Boundaries, Not Roles

Splitting agents by role — "one plans, one executes" — causes information to decay at every
handoff. The planner knows why it made each decision, what alternatives it rejected, what edge
cases it worried about. The executor receives a lossy compression of that thinking, and the
result is lower quality than if one agent carried the full context from start to finish.

This is why the splitting criterion must be **context boundaries**: how much shared working state
do the tasks actually need? Tasks that read and write the same files or share in-memory state are
context-coupled — splitting them creates handoff loss. Tasks that operate on independent domains
with clean interfaces are context-isolated — splitting them creates parallelism without loss.

---

## Step 1: Agent Architecture Decision

### Decision Tree

Walk this tree in order. Stop at the first match.

```
1. Can the tasks' working context be physically or logically isolated?
   ├─ No — tasks share files, data models, or sequential interpreted dependencies
   │  └─► SINGLE AGENT
   │
   └─ Yes — continue ↓

2. Do the split tasks need to communicate or coordinate mid-execution?
   ├─ No — fully independent, only need final results aggregated
   │  └─► SUB-AGENTS (short-lived workers, compressed results)
   │
   └─ Yes — need ongoing coordination or shared state → continue ↓

3. Multi-module concurrent code changes with long-term synchronization?
   └─► AGENT TEAM + GIT WORKTREES (mandatory isolation)
```

### Architecture × Work Pattern Compatibility Matrix

| Work Pattern | Single Agent | Sub-agents | Agent Team | Core Mechanism |
|---|---|---|---|---|
| Prompt Chaining | ✓ Internal | ⚠️ High overhead | — | Sequential execution: output(N) → input(N+1) |
| Routing | — | ✓ Intent routing | ✓ Model routing | Classifier dispatches to one handler (1:1) |
| Parallelization | — | ✓ Embarrassingly parallel | ✓ Collaborative parallel | Simultaneous independent sub-tasks |
| Orchestrator-Worker | — | ✓ Info compression | ✓ Self-claim | Decompose → dispatch → aggregate (1:N) |
| Evaluator-Optimizer | ⚠️ Self-review | ✓ Unbiased review | ✓ Adversarial debug | Generate → evaluate → feedback → iterate *(composable)* |

Legend: ✓ Recommended | ⚠️ Possible but inefficient | — Not applicable

For the full evaluation criteria, risk factors, and implementation dependencies behind each
architecture and work pattern, read `references/ARCHITECTURE_RULES.md`.

---

## Step 2: Work Pattern Decision

After the architecture is selected, run this flow to pick the work pattern. If the chosen
architecture is **Single Agent**, skip to the Single Agent branch.

### Work Pattern Decision Flow

```
┌─ Architecture is Single Agent?
│  ├─ Yes → Reduced branch:
│  │  1. Tasks have sequential dependencies (A→B→C, output feeds next)?
│  │     ├─ Yes → Prompt Chaining (internal prompt chaining within the same context)
│  │     └─ No  → Independent execution
│  │
│  │  2. Need iterative improvement loop (generate → review → refine)?
│  │     └─ Yes → +Evaluator-Optimizer (self-review, ⚠️ confirm bias risk)
│  │
│  └─ No → Full branch (Sub-agents or Agent Team) ↓

1. Sequential dependencies (A→B→C, output(N)=input(N+1))?
   ├─ Yes → Prompt Chaining (chain sub-agents: each stage gets clean, focused context)
   └─ No → continue ↓

2. "Can one expert handle a work item from start to finish without needing
   another expert's output?" (work-item completeness test)
   ├─ Yes → Routing
   │   Core: NOT "break apart the task" but "find the right expert for each task"
   │   - Sub-agents: Intent routing (security→security-reviewer, perf→perf-optimizer)
   │   - Agent Team: Model routing (simple→Haiku, complex→Opus, saves 30-50% token cost)
   └─ No (work item must be split into pieces, handled separately, then reassembled) → continue ↓

3. Are the decomposed sub-tasks fully independent with zero interdependencies?
   ├─ Yes → Parallelization
   │   - Sub-agents: Embarrassingly parallel (zero communication, explore/modify independent files)
   │   - Agent Team: Collaborative parallel (Git Worktrees isolation, auto-block on dependencies)
   └─ No (sub-tasks have dependencies or need progress coordination) → Orchestrator-Worker
        - Sub-agents: Orchestrator dispatches research → workers return compressed summaries
        - Agent Team: Team Lead decomposes → shared task list → teammates self-claim + message

4. Need independent review, adversarial validation, or iterative optimization?
   └─ Yes → +Evaluator-Optimizer (layer on top of any base pattern above)
        - Sub-agents: Unbiased review (fresh context with no prior assumption contamination)
        - Agent Team: Adversarial debugging (3-5 teammates challenge each other's theories)
```

### Routing vs Orchestrator-Worker — Critical Distinction

These two patterns are most easily confused. Use the **work-item completeness test** to distinguish:

| Dimension | Routing | Orchestrator-Worker |
|---|---|---|
| Core logic | Classification & matching | Decomposition & synthesis |
| Relationship | 1:1 (whole task → one handler) | 1:N (split → multiple workers → reassemble) |
| Core value | Specialization + cost control | Complexity management + context purity |
| Diagnostic test | "Can one expert complete this from start to finish?" | "Must this work be split, separately processed, then reassembled?" |
| Metaphor | Hospital triage desk | Construction foreman |
| Typical scenario | Security audit → security-reviewer; simple task → Haiku | Notification system: API + DB + frontend developed in parallel |

**Key difference**: Routing is about *picking the right person for the job*. Orchestrator-Worker is about *breaking the job into pieces for multiple people*.

---

## Evaluation Process

### Step 1: Verify sufficient signal

Before recommending, confirm you can answer all three:

- **Context boundaries:** Do the tasks share files, data structures, or intermediate state?
- **Dependencies:** Chain (A→B→C), fan-out (A→B+C→A), or independent?
- **Scale:** How many files, modules, and deliverables?

If any are unclear, ask targeted questions before proceeding.

Questions to ask (pick what's missing):
- "Do these sub-tasks need to frequently share data or modify the same files?"
- "Can the tasks run in parallel, or does one's output feed directly into the next?"
- "Roughly how many files and modules are involved?"
- "Are these in the same codebase or different repos?"
- "When one task finishes, does the next need to understand what was done, or just use the output?"

### Step 2: Run the architecture decision tree

Map the project through the tree. The tree gives a clear architecture for most cases.

### Step 3: Run the work pattern decision flow

Based on the architecture selected in Step 2, walk the work pattern flow. Apply the **work-item
completeness test** to distinguish routing from orchestrator-worker. Check if evaluator-optimizer
is needed as a composable layer.

### Step 4: Deliver the recommendation

Use this output format. Every field must contain concrete, project-specific analysis.

**Output template:**

```markdown
# Architecture Diagnosis: [Architecture Mode] + [Base Pattern] [+ Evaluator-Optimizer]

## Step 1: Agent Architecture — [Single Agent | Sub-agents | Agent Team]

**Context Boundaries:** [tight/moderate/loose — describe what shared state exists and why]

**Dependencies:** [chain/fan-out/independent/interleaved — describe how tasks relate]

**Project Scale:** [small/medium/large — describe scope]

[2-3 sentences synthesizing the architecture recommendation]

## Step 2: Work Pattern — [Pattern Name]

**Why This Pattern for This Architecture:**
[Explain why this specific pattern works with the chosen architecture AND the task at hand.
 Not a generic pattern description — the connection must be specific to the project.]

**How Work Flows Through This Project:**
[Describe using the user's actual task names. Example for a code review system:
 "Incoming PR → classifier determines review type (security vs performance) →
  dedicated reviewer sub-agent processes it → results returned to user"]

**Pattern-Specific Risks in This Context:**
- [Specific risk for this architecture + pattern + project combination]
- [Specific risk 2]

**Why Not [Closest Alternative Pattern]:**
[One sentence explaining why the closest alternative was rejected]

## Pitfall Guide

### Risk Factors
- [Specific risk for this architecture in this project context]
- [Specific risk 2]
- [Specific risk 3]

### Implementation Critical Dependencies
- [Mandatory precondition, e.g. "Agent Team requires Git Worktrees for workspace isolation"]
- [Key dependency 2]

## Alternatives Considered
- [Architecture B]: [Why it's worse for this specific project]
- [Architecture C]: [Why it's worse for this specific project]
```

### Step 5: Call out misconceptions

If the user's description signals a common architecture or work pattern error, address it directly.

| User signal | Actual problem |
|---|---|
| "I have N tasks so I need N agents" | Task count is the wrong metric — context boundaries determine splits |
| "One agent plans, another executes" | Role-based splits cause information decay at handoff boundaries |
| "Sub-agents for parallel coding" | Parallel sub-agents writing code produce incompatible implicit assumptions |
| "Agent teams are always fastest" | Coordination cost (merge conflicts, 3-4x token spend) can negate parallelism gains |
| "Routing and orchestrator are similar" | Routing = "pick the right expert" (1:1); Orchestrator = "break the job apart" (1:N) |
| "Parallelization is always fastest" | Hidden shared state between parallel tasks produces incompatible results |
| "Evaluator-optimizer must be used alone" | It's a composable layer — can add review on top of routing, orchestrator, etc. |

### Step 6: Handle edge cases

| Situation | Response |
|---|---|
| Description too vague | Ask 2-3 targeted questions first |
| Mixed signals (tight coupling + large scale) | Recommend by context coupling, add "Scaling: migrate from X to Y when [trigger]" |
| User insists on suboptimal architecture | State specific risk: "Using [choice] on [context-coupled tasks] will likely cause [problem]. Mitigation: …" |
| Two architectures equally valid | Present both trade-offs, give lean recommendation, specify switching cost |
| Multi-stage project with different patterns per stage | Recommend stage-by-stage: "Stage 1: Sub-agents + Parallelization; Stage 2: Sub-agents + Orchestrator-Worker" |
| Routing vs Orchestrator-Worker unclear | Apply work-item completeness test: "Can one expert complete this from start to finish?" |

---

## Examples

**Example 1:**
Input: "I need to build a REST API with authentication, database models, and unit tests. It's a
medium-size project, about 20 files."

Output: Single Agent + Prompt Chaining. The authentication logic, database models, and tests all
share the same data model and import each other — this is tight context coupling (Single Agent).
The workflow has a natural sequential order: design the schema → implement the models → write tests
that depend on the models (Prompt Chaining). Using sub-agents for each stage would create massive
handoff loss (the test-writing agent wouldn't understand why auth was designed a certain way).
A single agent holding all the context produces more coherent code.

**Example 2:**
Input: "I have 5 research questions about different parts of a codebase. I need to understand
how the auth module works, how the database layer caches queries, what the API rate limiter does,
how the frontend handles errors, and how the CI pipeline is configured."

Output: Sub-agents + Parallelization. These are embarrassingly parallel research tasks with zero
dependency between them (Sub-agents). Each sub-agent explores independently and returns a compressed
summary. The main agent aggregates without polluting its context with exploration details from all
five investigations. Routing is not needed — all tasks are the same type (research). Orchestrator
is not needed — there is no coordination requirement between the tasks.

**Example 3:**
Input: "I need to simultaneously build a React frontend (login + dashboard), a Node.js backend
API, and a Python ML pipeline. Three different developers would normally work on these in parallel."

Output: Agent Team + Orchestrator-Worker. Three independent tech stacks with clear physical
boundaries (react-app/, api-server/, ml-pipeline/) justify the Agent Team. The work item
"build the notification system" must be split: API layer, database migration, and React components
cannot be completed by one expert from start to finish (orchestrator-worker, not routing).
Each agent owns a directory, works in an isolated worktree, and submits focused PRs. The Team
Lead decomposes tasks, maintains a shared task list, and teammates self-claim tasks as they
become available.

**Example 4 (Multi-stage):**
Input: "I'm refactoring a large e-commerce monolith. First I need to understand the current
system (research), then redesign the architecture (design), then implement the changes (coding),
then review everything (review)."

Output: Architecture depends on stage:
- Stage 1 (Research): Sub-agents + Parallelization — 5 independent research threads about
different modules, results compressed and returned.
- Stage 2 (Design): Single Agent + Prompt Chaining — design schema → design API → design migration
plan, all within one context for consistency.
- Stage 3 (Implementation): Agent Team + Orchestrator-Worker — frontend, backend, and database
changes in parallel via Git Worktrees, coordinated by Team Lead.
- Stage 4 (Review): Sub-agents + Routing + Evaluator-Optimizer — route to security-reviewer
or performance-reviewer based on change type, then add an independent evaluator for a
second-pass unbiased review.

---

## Reference

For full evaluation criteria, risk factors, work pattern details, and implementation dependencies
per architecture, read `references/ARCHITECTURE_RULES.md` when the decision tree alone is insufficient.
