# Quick-Dev-Flow

A Claude Code skill that orchestrates an automated development pipeline for medium-scope Jira issues (3-10 files). Uses the Workflow tool for deterministic multi-agent orchestration — design, TDD implementation, code review, testing, and finalization run fully automatic after a brief pre-flight confirmation.

## Architecture

```
/quick-dev-flow OA-3650

Pre-flight (interactive)           → Confirm requirement + select approach
Phase 1: Design + Plan + Branch   → parallel: architect-planner + branch-creator
Phase 2: TDD Implementation       → pipeline: one developer agent per task
Phase 3: Review + Test + Finalize → parallel: reviewer + tester → fix if needed → finalize
```

**Key differences from jira-flow:**

| | jira-flow | quick-dev-flow |
|---|---|---|
| Phases | 6 + 6 Gates | 3 (auto) |
| Agents | 7+ dynamic | 5 fixed |
| Interaction | 3 Checkpoints + 6 Gates | Pre-flight only |
| Orchestration | Team + SendMessage (Hub-and-Spoke) | Workflow pipeline/parallel |
| Dependencies | create-team, delete-team, git-ops, superpowers | atlassian-rovo MCP only |
| Recovery | state.json breakpoint | Atomic — fail and re-run |

## Quick Start

### 1. Install

```bash
cd quick-dev-flow
./install.sh
```

### 2. Initialize

```
/init-quick-dev-flow
```

Auto-detects tech stack, generates config files, verifies MCP connectivity.

### 3. Run

```
/quick-dev-flow OA-3650
```

Or with a full URL:
```
/quick-dev-flow https://your-domain.atlassian.net/browse/OA-3650
```

## Configuration

Two-layer config (simpler than jira-flow's three-layer):

| Layer | Path | Purpose |
|-------|------|---------|
| Flow Config | `~/.claude/skills/quick-dev-flow/config.md` | cloudId, root_path, branch naming |
| Project Config | `{root_path}/.claude/project-config.md` | Tech stack, repos, databases, tests |

**Note**: If jira-flow is also installed, both tools share the same `project-config.md` — no conflict, no duplication.

## Agent Roles

| Agent | Role | Model |
|-------|------|-------|
| `architect-planner` | Design + task breakdown (combined) | opus |
| `developer` | TDD implementation (backend + frontend) | sonnet |
| `reviewer` | Code review with severity grading | sonnet |
| `tester` | Test execution + evidence collection | sonnet |
| `branch-finalizer` | Commit, push, deploy merge, Jira update | sonnet |

## Exception Handling

Fail-fast with structured error reports. No Leader routing — agents self-fix what they can (max 2 attempts), escalate what they can't.

| Exception | Self-fix | Failure action |
|-----------|----------|----------------|
| Build/test failure | ≤2 attempts (developer) | Report BLOCKED |
| Review CRITICAL | 1 fix cycle | Report + end |
| Test bug | 1 fix cycle | Report + end |
| Git push failure | 1 retry | Report + end |

## Coexistence with jira-flow

quick-dev-flow is fully independent but coexists peacefully:

- Different skill names (`/quick-dev-flow` vs `/jira-flow`)
- Different agent names (`developer` vs `backend-developer`/`frontend-developer`)
- Shared project config format
- Independent flow config
- No shared state

**When to use which:**

| Scenario | Use |
|----------|-----|
| Complex feature, need interactive design discussion | `/jira-flow` |
| Medium feature, clear requirements, fast execution | `/quick-dev-flow` |
| Bug fix, small change (1-3 files) | `/quick-dev-flow` |

## Dependencies

| Type | Required | Details |
|------|----------|---------|
| **MCP** | atlassian-rovo | Jira/Confluence operations |
| **MCP** | playwright | Optional, for E2E testing |
| **MCP** | mysql/postgres | Optional, for database verification |

No skills, plugins, or team management dependencies required.

## License

MIT
