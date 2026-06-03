---
name: quick-dev-flow
description: Use when user provides a Jira issue key or URL and wants automated development for medium-scope requirements (3-10 files). Pre-flight confirms understanding + approach, then Workflow runs automatically through design, TDD implementation, review, and test.
version: 1.0.0
tags: [jira, workflow, tdd, code-review, automation]
dependencies:
  skills:
    - init-quick-dev-flow
  mcp_servers:
    - name: atlassian-rovo
      required: true
  project_config: true
---

# Quick-Dev-Flow: Automated Development Pipeline

**Input**: `$ARGUMENTS` (Jira issue key like `OA-3650`, or full URL)

Quick-dev-flow compresses the full development lifecycle into 3 Workflow phases. All user interaction happens in a pre-flight step, then the Workflow runs fully automatic.

```
Pre-flight (interactive)    → Phase 1: Design + Plan + Branch (parallel)
                            → Phase 2: TDD Implementation (pipeline)
                            → Phase 3: Review + Test + Finalize (parallel → finalize)
```

---

## Step 0: Pre-flight (Interactive)

All user interaction happens here. Once the Workflow starts, there is no turning back.

### 0.1 Parse + Configure

1. Extract Jira issue key from `$ARGUMENTS`
2. Read `~/.claude/skills/quick-dev-flow/config.md` → get `root_path`, `cloudId`
   - Config missing → prompt user to run `/init-quick-dev-flow` first
3. Read `{root_path}/.claude/project-config.md` → get full project config
   - Config missing → prompt user to run `/init-quick-dev-flow` first
4. Resolve config values:
   - `repo_path`: `backend.main_repo` (relative to root_path → absolute)
   - `main_branch`: `git.main_branch` (default: "master")
   - `branch_format`: `branch_naming.format` (default: "{issue_key}")

### 0.2 Read Jira Issue

Call MCP tools:

```
1. mcp__atlassian-rovo__getJiraIssue(cloudId, issueKey)
   → Get: title, description, status, labels, priority
2. mcp__atlassian-rovo__getJiraIssueRemoteIssueLinks(cloudId, issueKey)
   → Get: related Confluence pages, PR links (optional context)
```

### 0.3 Requirement Confirmation (AskUserQuestion)

Present to user:

```
## Jira Issue: {issue_key} — {title}

**Requirement Summary** (auto-generated):
≤10 sentences summarizing what the issue asks for, affected modules, constraints.

**Clarifying Questions** (1-5):
List any ambiguous, missing, or conflicting information.
If everything is clear, show "No clarifying questions — requirement is clear."
```

AskUserQuestion: "Does this understanding match your intent? Anything to add or correct?"

Save user response.

### 0.4 Approach Selection (AskUserQuestion)

Present 2-3 implementation approaches:

```
## Implementation Approaches

**Option A: {name}** (Recommended)
{description, ≤5 sentences}
Complexity: {low/medium/high}
Risk: {risk factors}

**Option B: {name}**
{description}
Complexity: {low/medium/high}
Risk: {risk factors}
```

AskUserQuestion: "Which approach do you prefer?" (Options: A, B, + "Other")

Save user selection.

### 0.5 Final Confirmation (AskUserQuestion)

```
## Ready to Execute

Issue: {issue_key} — {title}
Approach: {selected approach}
Branch: {branch_name}
Repo: {repo_path}

The Workflow will:
1. Generate design + task breakdown + create branch (parallel)
2. Implement all tasks with TDD discipline (sequential pipeline)
3. Review + test (parallel) → fix issues if needed → commit + push + update Jira

This runs fully automatic. Estimated: 10-30 minutes depending on complexity.
```

AskUserQuestion: "Start the Workflow?" → User confirms.

### 0.6 Assemble args and Invoke Workflow

Assemble the `args` object:

```json
{
  "issue_key": "OA-3650",
  "jira_title": "<title>",
  "jira_description": "<full description>",
  "requirement_understanding": "<confirmed understanding>",
  "user_clarifications": "<user responses from 0.3>",
  "selected_approach": "<approach name + description>",
  "project_context": {
    "root_path": "/path/to/project",
    "tech_stack": { "backend": "...", "frontend": "...", "database": "..." },
    "repo_path": "/path/to/repo",
    "main_branch": "master",
    "branch_name": "OA-3650",
    "build_commands": { "frontend": "...", "backend": "..." },
    "test_commands": { "unit": "...", "integration": "..." },
    "databases": { "main": { "mcp": "..." } },
    "deploy_branch": "test",
    "cloudId": "...",
    "commit_format": "<type>(<scope>): <description>",
    "jira_workflow": {
      "testing_status": "测试中",
      "auto_creates_sub": true,
      "sub_completion_status": "已完成",
      "testing_note_template": "..."
    },
    "migration": { "steps": ["..."] }
  }
}
```

Invoke the Workflow tool with the script below and `args` as assembled above.

---

## Workflow Script

The following is the Workflow script that runs after pre-flight. Pass it inline to the Workflow tool call.

```javascript
export const meta = {
  name: 'quick-dev-flow',
  description: 'Automated development pipeline — design, TDD implement, review, test, finalize',
  phases: [
    { title: 'Design + Plan + Branch', detail: 'Generate design, task breakdown, and create feature branch' },
    { title: 'TDD Implementation', detail: 'Execute tasks with RED→GREEN→REFACTOR cycle' },
    { title: 'Review + Test + Finalize', detail: 'Parallel review and test, then commit, push, update Jira' },
  ],
}

const DESIGN_PLAN_SCHEMA = {
  type: 'object',
  properties: {
    design_summary: { type: 'string', description: 'Design overview, ≤5 sentences' },
    key_files: { type: 'array', items: { type: 'string' }, description: 'Files to modify or create, ≤15' },
    involves_backend: { type: 'boolean' },
    involves_frontend: { type: 'boolean' },
    tasks: {
      type: 'array',
      items: {
        type: 'object',
        properties: {
          id: { type: 'string' },
          title: { type: 'string' },
          description: { type: 'string' },
          files: { type: 'array', items: { type: 'string' } },
          tdd_steps: {
            type: 'array',
            items: {
              type: 'object',
              properties: {
                type: { type: 'string', enum: ['RED', 'GREEN', 'REFACTOR'] },
                description: { type: 'string' },
                test_command: { type: 'string' },
                expected: { type: 'string' },
              },
              required: ['type', 'description'],
            },
          },
          dependencies: { type: 'array', items: { type: 'string' } },
        },
        required: ['id', 'title', 'description', 'files', 'tdd_steps', 'dependencies'],
      },
    },
    design_decisions: { type: 'array', items: { type: 'string' } },
  },
  required: ['design_summary', 'key_files', 'tasks'],
}

const BRANCH_SCHEMA = {
  type: 'object',
  properties: {
    branch: { type: 'string' },
    base_commit: { type: 'string' },
    success: { type: 'boolean' },
    error: { type: 'string' },
  },
  required: ['branch', 'success'],
}

const TASK_RESULT_SCHEMA = {
  type: 'object',
  properties: {
    task_id: { type: 'string' },
    status: { type: 'string', enum: ['DONE', 'DONE_WITH_CONCERNS', 'BLOCKED'] },
    files_changed: { type: 'array', items: { type: 'string' } },
    test_command: { type: 'string' },
    test_output_summary: { type: 'string' },
    test_exit_code: { type: 'number' },
    concerns: { type: 'array', items: { type: 'string' } },
  },
  required: ['task_id', 'status', 'files_changed'],
}

const REVIEW_SCHEMA = {
  type: 'object',
  properties: {
    verdict: { type: 'string', enum: ['APPROVE', 'WARNING', 'BLOCK'] },
    findings: {
      type: 'array',
      items: {
        type: 'object',
        properties: {
          severity: { type: 'string', enum: ['CRITICAL', 'HIGH', 'MEDIUM', 'LOW'] },
          file: { type: 'string' },
          line: { type: 'number' },
          issue: { type: 'string' },
          fix: { type: 'string' },
        },
        required: ['severity', 'file', 'issue'],
      },
    },
    summary: { type: 'string' },
  },
  required: ['verdict', 'findings', 'summary'],
}

const TEST_SCHEMA = {
  type: 'object',
  properties: {
    all_passed: { type: 'boolean' },
    test_summary: { type: 'string' },
    unit: {
      type: 'object',
      properties: { passed: { type: 'number' }, failed: { type: 'number' }, total: { type: 'number' } },
    },
    integration: {
      type: 'object',
      properties: { passed: { type: 'number' }, failed: { type: 'number' }, total: { type: 'number' } },
    },
    bugs: {
      type: 'array',
      items: {
        type: 'object',
        properties: {
          severity: { type: 'string' },
          description: { type: 'string' },
          steps: { type: 'string' },
          expected: { type: 'string' },
          actual: { type: 'string' },
        },
        required: ['description'],
      },
    },
  },
  required: ['all_passed', 'test_summary'],
}

const FINALIZE_SCHEMA = {
  type: 'object',
  properties: {
    success: { type: 'boolean' },
    commit_sha: { type: 'string' },
    pushed: { type: 'boolean' },
    deploy_merged: { type: 'boolean' },
    jira_updated: { type: 'boolean' },
    summary: { type: 'string' },
    error: { type: 'string' },
  },
  required: ['success', 'pushed', 'summary'],
}

const ctx = args.project_context
const issueKey = args.issue_key

// ── Phase 1: Design + Plan + Branch ──
phase('Design + Plan + Branch')

log(`Starting quick-dev-flow for ${issueKey}: ${args.jira_title}`)

const [design, branchResult] = await parallel([
  () => agent(
    `You are an architect and planner for issue ${issueKey}.

REQUIREMENT:
Title: ${args.jira_title}
Description: ${args.jira_description}
Confirmed Understanding: ${args.requirement_understanding}
User Clarifications: ${args.user_clarifications}
Selected Approach: ${args.selected_approach}

PROJECT CONTEXT:
Root: ${ctx.root_path}
Repo: ${ctx.repo_path}
Tech Stack: ${JSON.stringify(ctx.tech_stack)}
Main Branch: ${ctx.main_branch}
${ctx.databases ? 'Databases: ' + JSON.stringify(ctx.databases) : ''}
${ctx.build_commands ? 'Build: ' + JSON.stringify(ctx.build_commands) : ''}

YOUR TASK:
1. Explore the codebase at ${ctx.repo_path} — understand existing patterns, similar implementations
2. Generate a design document covering: module decomposition, interfaces, data flow, error handling
3. Break the design into bite-sized TDD tasks (2-5 min each, exact file paths, zero placeholders)
4. Each task must have RED/GREEN/REFACTOR steps with exact test commands

CONSTRAINTS:
- Follow existing code patterns — do not introduce unrelated refactoring
- Each task: single responsibility, clear interfaces, independently testable
- No placeholders (TBD/TODO) — everything must be concrete
- File paths must be exact, not approximate
- Design self-review: confirm no placeholders, type consistency, complete file dependencies

Output a structured JSON with your design + tasks.`,
    { label: 'architect-planner', phase: 'Design + Plan + Branch', schema: DESIGN_PLAN_SCHEMA }
  ),
  () => agent(
    `Create a git feature branch for issue ${issueKey}.

PROJECT CONTEXT:
Repo path: ${ctx.repo_path}
Main branch: ${ctx.main_branch}
Branch name: ${ctx.branch_name}

STEPS:
1. cd ${ctx.repo_path}
2. git fetch origin
3. git checkout ${ctx.main_branch}
4. git pull origin ${ctx.main_branch}
5. git checkout -b ${ctx.branch_name}

SAFETY RULES:
- If main branch has uncommitted changes: git stash first, branch, then git stash pop
- If stash pop has conflicts: STOP, do not auto-resolve, report the conflict
- Never commit directly to main/master/test/pre branches
- If branch already exists: report it, do not overwrite

Report the branch name and base commit hash.`,
    { label: 'branch-creator', phase: 'Design + Plan + Branch', schema: BRANCH_SCHEMA }
  ),
])

if (!branchResult.success) {
  return { status: 'FAILED', phase: 'Design + Plan + Branch', error: 'Branch creation failed: ' + (branchResult.error || 'unknown'), design }
}

log(`Design complete: ${design.tasks.length} tasks, ${design.key_files.length} files affected`)
log(`Branch created: ${branchResult.branch}`)

// ── Phase 2: TDD Implementation ──
phase('TDD Implementation')

const completedTasks = []
const blockedTasks = []

for (const task of design.tasks) {
  log(`Implementing: ${task.id} — ${task.title}`)

  const result = await agent(
    `You are a developer implementing task ${task.id}: ${task.title}

TASK DESCRIPTION:
${task.description}

FILES TO MODIFY/CREATE:
${task.files.join('\n')}

TDD STEPS:
${task.tdd_steps.map(s => `- ${s.type}: ${s.description}${s.test_command ? ' (run: ' + s.test_command + ')' : ''}`).join('\n')}

PROJECT CONTEXT:
Repo: ${ctx.repo_path}
Branch: ${branchResult.branch}
Root: ${ctx.root_path}
Tech Stack: ${JSON.stringify(ctx.tech_stack)}
${ctx.build_commands ? 'Build Commands: ' + JSON.stringify(ctx.build_commands) : ''}
${ctx.test_commands ? 'Test Commands: ' + JSON.stringify(ctx.test_commands) : ''}
${ctx.migration ? 'Migration Steps: ' + JSON.stringify(ctx.migration.steps) : ''}

TDD DISCIPLINE:
1. RED: Write a failing test first. Run the test, confirm it fails.
2. GREEN: Write minimal code to make the test pass. Run the test, confirm it passes.
3. REFACTOR: Clean up while keeping tests green. Run tests again.
4. Commit after completing each task (if applicable).

SELF-FIX RULES:
- If a test fails: analyze the error, fix, re-run. Up to 2 self-fix attempts.
- If build fails after 2 self-fix attempts: return status BLOCKED with details.
- If test fails after 2 self-fix attempts: return status BLOCKED with details.

SAFETY:
- Only modify files listed in the task scope
- Follow existing code patterns in the project
- No debug statements in final code (console.log, dd(), dump(), etc.)
- Commit message format: ${ctx.commit_format || '<type>: <description>'}

Report the task result as structured JSON.`,
    { label: `dev:${task.id}`, phase: 'TDD Implementation', schema: TASK_RESULT_SCHEMA }
  )

  if (result.status === 'BLOCKED') {
    blockedTasks.push({ task, result })
    log(`BLOCKED: ${task.id} — ${result.concerns.join('; ')}`)
    break  // Stop pipeline on first block
  }

  completedTasks.push(result)
  log(`Done: ${task.id} (${result.files_changed.length} files)`)
}

// ── Phase 3: Review + Test + Finalize ──
phase('Review + Test + Finalize')

if (blockedTasks.length > 0) {
  log('Skipping review/test due to blocked tasks')
  return {
    status: 'INCOMPLETE',
    phase_reached: 'TDD Implementation',
    design,
    completed_tasks: completedTasks,
    blocked_tasks: blockedTasks,
    branch: branchResult.branch,
  }
}

const tasksSummary = completedTasks.map(t => `${t.task_id}: ${t.files_changed.join(', ')}`).join('\n')

const [review, test] = await parallel([
  () => agent(
    `You are a code reviewer. Review all changes on branch ${branchResult.branch}.

PROJECT CONTEXT:
Repo: ${ctx.repo_path}
Main Branch: ${ctx.main_branch}
Tech Stack: ${JSON.stringify(ctx.tech_stack)}

CHANGES MADE:
${tasksSummary}

YOUR TASK:
1. Run: cd ${ctx.repo_path} && git diff ${ctx.main_branch}...${branchResult.branch}
2. Review all changed files for:
   - Correctness bugs (logic errors, off-by-one, null handling)
   - Security issues (SQL injection, XSS, auth bypass)
   - Performance concerns (N+1 queries, missing indexes)
   - Code quality (naming, readability, duplication)
3. Grade each finding: CRITICAL / HIGH / MEDIUM / LOW
4. Overall verdict: APPROVE (no issues) / WARNING (MEDIUM/LOW only) / BLOCK (CRITICAL/HIGH)

CONSTRAINTS:
- Focus on real issues, not style preferences
- Every finding must include a concrete fix suggestion
- Do NOT flag issues in files not changed by this branch`,
    { label: 'reviewer', phase: 'Review + Test + Finalize', schema: REVIEW_SCHEMA }
  ),
  () => agent(
    `You are a tester. Verify all changes on branch ${branchResult.branch}.

PROJECT CONTEXT:
Repo: ${ctx.repo_path}
Branch: ${branchResult.branch}
Tech Stack: ${JSON.stringify(ctx.tech_stack)}
${ctx.test_commands ? 'Test Commands: ' + JSON.stringify(ctx.test_commands) : ''}
${ctx.build_commands ? 'Build Commands: ' + JSON.stringify(ctx.build_commands) : ''}
${ctx.databases ? 'Databases: ' + JSON.stringify(ctx.databases) : ''}

CHANGES TO VERIFY:
${tasksSummary}

YOUR TASK:
1. Checkout the branch: cd ${ctx.repo_path} && git checkout ${branchResult.branch}
2. Install dependencies if needed
3. Run unit tests with the appropriate command
4. Run integration tests if applicable
5. For each test, capture: command, output summary, exit code
6. If bugs found: document with severity, description, steps to reproduce, expected vs actual

EVIDENCE RULE:
- Every claim must be backed by actual command output
- Never say "tests pass" without showing the command and exit code
- If a test command fails, try to diagnose why

Report structured test results.`,
    { label: 'tester', phase: 'Review + Test + Finalize', schema: TEST_SCHEMA }
  ),
])

log(`Review: ${review.verdict} (${review.findings.length} findings)`)
log(`Test: ${test.all_passed ? 'ALL PASSED' : 'FAILURES FOUND'}`)

// Conditional fix cycle
let needsFix = review.verdict === 'BLOCK' || !test.all_passed

if (needsFix) {
  log('Issues found — dispatching fix agent')

  const criticalFindings = review.findings.filter(f => f.severity === 'CRITICAL' || f.severity === 'HIGH')
  const bugs = test.bugs || []

  await agent(
    `You are a developer fixing issues found during review and testing.

REPO: ${ctx.repo_path}
BRANCH: ${branchResult.branch}

CRITICAL/HIGH REVIEW FINDINGS TO FIX:
${criticalFindings.map(f => `- [${f.severity}] ${f.file}${f.line ? ':' + f.line : ''}: ${f.issue}\n  Fix: ${f.fix}`).join('\n')}

TEST BUGS TO FIX:
${bugs.map(b => `- [${b.severity || 'HIGH'}] ${b.description}\n  Expected: ${b.expected || 'N/A'}\n  Actual: ${b.actual || 'N/A'}`).join('\n')}

RULES:
1. Fix each issue with minimal changes
2. Re-run the failing tests after each fix
3. If a fix cannot be applied, document why
4. Up to 2 fix attempts per issue

After fixing, report what was fixed and what remains.`,
    { label: 'fixer', phase: 'Review + Test + Finalize', schema: {
      type: 'object',
      properties: {
        fixed: { type: 'array', items: { type: 'string' } },
        remaining: { type: 'array', items: { type: 'string' } },
        all_tests_pass: { type: 'boolean' },
      },
      required: ['fixed', 'remaining', 'all_tests_pass'],
    }}
  )
}

// Finalize: commit + push + Jira update
const finalizeResult = await agent(
  `You are finalizing the development branch for issue ${issueKey}.

REPO: ${ctx.repo_path}
BRANCH: ${branchResult.branch}
MAIN BRANCH: ${ctx.main_branch}
${ctx.deploy_branch ? 'DEPLOY BRANCH: ' + ctx.deploy_branch : ''}

REVIEW SUMMARY: ${review.verdict} — ${review.summary}
TEST SUMMARY: ${test.all_passed ? 'All tests passed' : 'Some tests may have issues'} — ${test.test_summary}

YOUR TASK:
1. Verify all tests still pass: run the full test suite
2. Clean up any debug code (console.log, dd(), dump(), var_dump, etc.)
3. Stage and commit all changes:
   - git add -A
   - git commit with message summarizing the change
   - Commit format: ${ctx.commit_format || '<type>: <description>'}
4. Push to remote: git push -u origin ${branchResult.branch}
${ctx.deploy_branch ? `5. Merge to deploy branch if configured:\n   - git checkout ${ctx.deploy_branch}\n   - git pull origin ${ctx.deploy_branch}\n   - git merge ${branchResult.branch}\n   - If conflicts: STOP, do not auto-resolve\n   - git push origin ${ctx.deploy_branch}\n   - git checkout ${branchResult.branch}` : ''}

SAFETY RULES:
- Never force push
- Never commit to main/master/test/pre directly
- If stash needed: stash before checkout, pop after
- If merge conflicts: STOP, report them

${ctx.cloudId ? `JIRA UPDATE (after successful push):
Use mcp__atlassian-rovo tools:
1. mcp__atlassian-rovo__getTransitionsForJiraIssue(cloudId: "${ctx.cloudId}", issueIdOrKey: "${issueKey}")
   → Find the transition to "${(ctx.jira_workflow && ctx.jira_workflow.testing_status) || '测试中'}"
2. mcp__atlassian-rovo__transitionJiraIssue(cloudId: "${ctx.cloudId}", issueIdOrKey: "${issueKey}", transition: { id: "<transition_id>" })
3. If sub-issues are auto-created, add testing notes to them:
   - mcp__atlassian-rovo__addCommentToJiraIssue with the testing note template filled in
   - Template: ${(ctx.jira_workflow && ctx.jira_workflow.testing_note_template) || 'Change overview / Affected modules / Testing highlights / Prerequisites / Verification steps'}
   - Then transition sub-issues to "${(ctx.jira_workflow && ctx.jira_workflow.sub_completion_status) || '已完成'}"` : ''}

Report the finalization result.`,
  { label: 'finalizer', phase: 'Review + Test + Finalize', schema: FINALIZE_SCHEMA }
)

log(`Finalized: commit ${finalizeResult.commit_sha}, pushed: ${finalizeResult.pushed}`)

return {
  status: finalizeResult.success ? 'COMPLETED' : 'INCOMPLETE',
  issue_key: issueKey,
  branch: branchResult.branch,
  design: { summary: design.design_summary, tasks_count: design.tasks.length },
  implementation: { completed: completedTasks.length, total: design.tasks.length },
  review: { verdict: review.verdict, findings: review.findings.length },
  test: { passed: test.all_passed, summary: test.test_summary },
  finalize: finalizeResult,
}
```

---

## Important Notes

- **No Leader**: The Workflow tool manages agents directly. There is no Hub-and-Spoke.
- **No team management**: No create-team/delete-team needed. Workflow handles agent lifecycle.
- **Atomic execution**: The Workflow runs to completion or fails. No state file, no breakpoint recovery.
- **Fail-fast**: If a task is BLOCKED, the pipeline stops and reports what was completed.
- **Config sharing**: If jira-flow is also installed, both tools read the same `project-config.md`. No conflict.
