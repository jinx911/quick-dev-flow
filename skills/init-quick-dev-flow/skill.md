---
name: init-quick-dev-flow
description: Use when setting up quick-dev-flow for a project. One-command initialization — auto-detects tech stack, generates config files, and verifies prerequisites. Run once per project.
version: 1.0.0
tags: [quick-dev-flow, setup, initialization]
dependencies:
  skills: []
  mcp_servers:
    - name: atlassian-rovo
      required: true
---

# Init Quick-Dev-Flow

One-command initialization of the quick-dev-flow workflow for a project. Auto-detects tech stack, generates configuration, and verifies dependencies.

**Trigger**: user says "init quick-dev-flow" / "初始化 quick-dev-flow" / `/init-quick-dev-flow`

**Input**: `$ARGUMENTS` (optional, project path. Defaults to the current working directory)

## Workflow

```
1. Detect:   Scan project directory, identify tech stack, repo structure, database
2. MCP:      Verify atlassian-rovo connectivity, obtain cloudId
3. Generate: Create two config files
4. Verify:   Confirm all files are present and references are correct
```

---

## 1. Detect

Determine the project root path:

```
ARGUMENTS non-empty → use specified path
ARGUMENTS empty     → use current working directory
```

Run scans in the project root directory:

```bash
# Tech stack detection
ls composer.json package.json pom.xml build.gradle go.mod Cargo.toml 2>/dev/null

# Repo structure (multi-repo detection)
find . -name .git -maxdepth 3 -type d 2>/dev/null

# Frontend detection
cat package.json 2>/dev/null | grep -E '"react"|"vue"|"angular"|"svelte"'
ls */package.json 2>/dev/null

# Database detection
grep -r "DB_" .env 2>/dev/null
grep -r "database" config/ 2>/dev/null

# Docker detection
ls docker-compose.yml Dockerfile 2>/dev/null

# Git main branch
git symbolic-ref refs/remotes/origin/HEAD 2>/dev/null
```

Inference results:

| Detected | Inferred |
|----------|----------|
| `composer.json` + `"laravel"` | backend: laravel |
| `package.json` + `"react"` | frontend: react |
| `package.json` + `"vue"` | frontend: vue |
| `pom.xml` / `build.gradle` | backend: java/spring |
| `go.mod` | backend: go |
| `.env` with `DB_CONNECTION=mysql` | database: mysql |
| `docker-compose.yml` | docker: yes |
| Subdirectory with `.git` | multi-repo architecture |

---

## 2. MCP Verification

```
Call mcp__atlassian-rovo__atlassianUserInfo
  → Success: get user info, confirm MCP is available
  → Failure: AskUserQuestion "atlassian-rovo MCP is unavailable. Please check your settings.json configuration. Continue generating config files?"

Call mcp__atlassian-rovo__getAccessibleAtlassianResources
  → Obtain cloudId
```

---

## 3. Generate

### 3a. Flow Config `~/.claude/skills/quick-dev-flow/config.md`

This file is the quick-dev-flow process-level config, one copy per installation.

> If it already exists: read the current content, **preserve user-customized settings**, only update cloudId and root_path.

Generated content:

```markdown
---
name: quick-dev-flow-config
description: Quick-Dev-Flow process config. Project-specific info is in {root_path}/.claude/project-config.md.
---

# Quick-Dev-Flow Process Config

> This file only contains configuration for the quick-dev-flow workflow itself.
> Project-specific info (repos, databases, test environments, etc.) is in `{root_path}/.claude/project-config.md`.

---

## Jira Configuration

cloudId: "{auto_detected_cloudId}"

## Project Path

root_path: "{detected_project_path}"

## Branch Naming

branch_naming:
  format: "{issue_key}"
```

### 3b. Project Config `{root_path}/.claude/project-config.md`

This file is the project-level config, containing full information about repos, databases, test environments, etc.

> If it already exists: **do not overwrite**; prompt the user to manually merge missing fields.

> This file uses the same format as jira-flow's project config. If the user already has jira-flow initialized, the existing file is reused.

Generated based on detection results. Populate detected values using the `config.example.md` format. Minimal template:

```markdown
# {project_name} Project Config

> **Purpose**: shared project-level configuration for agents and skills. Consumers simply Read this file.

---

## Basic Info

root_path: "{project_path}"
tech_stack: { backend: "{backend}", frontend: "{frontend}", database: "{database}" }

## Repo Architecture

{Based on detection results: single repo or list of modules}

## Git Configuration

git:
  main_branch: "{master or main}"
  branch_naming:
    format: "{issue_key}"

## Database MCP

{Populate based on available MCP tools}

## Build Commands

build_commands:
  frontend: "{detected frontend build command}"
  backend: "{detected backend build command}"

## Jira Workflow

jira_workflow:
  testing_status: "测试中"
  auto_creates_sub: true
  sub_completion_status: "已完成"
  testing_note_template: |
    Change overview: <summary>
    Affected modules: <modules>
    Testing highlights: <key results>
    Prerequisites: <setup needed>
    Verification steps: <how to verify>

## Migration

migration:
  steps:
    - "{detected migration command}"
```

### 3c. Confirm

Before generating, display detection results via AskUserQuestion for user confirmation or correction:

```
Project path: {path}
Tech stack: backend={x}, frontend={y}, database={z}
Repo structure: {single-repo / multi-repo}
Main branch: {main/master}
cloudId: {auto_detected}

Additional config:
- Branch naming format: {format} (customizable)
- Test environment available? (optional, can be added later)
- Deploy branch? (optional)
```

### 3d. settings.local.json `{root_path}/.claude/settings.local.json`

> If it already exists: **do not overwrite**; skip.

Generate a minimal permission set based on the detected tech stack:

```json
{
  "permissions": {
    "allow": [
      "Bash(git:*)",
      "Bash(ls:*)",
      "Bash(find:*)",
      "Bash(grep:*)",
      "Bash(cat:*)",
      "Bash(curl:*)",
      {if Node.js: "Bash(npm run:*)", "Bash(npm install:*)", "Bash(npx:*)", "Bash(node:*)", "Bash(pnpm:*)"}
      {if PHP: "Bash(php artisan:*)", "Bash(composer:*)"}
      {if Docker: "Bash(docker exec:*)", "Bash(docker-compose:*)"}
      {if Java: "Bash(gradle:*)", "Bash(mvn:*)"}
      {if Go: "Bash(go run:*)", "Bash(go test:*)"}
    ]
  }
}
```

---

## 4. Final Validation

```
Checklist:
  [ ] ~/.claude/skills/quick-dev-flow/config.md — exists and cloudId is non-empty
  [ ] {root_path}/.claude/project-config.md — exists and root_path is correct
  [ ] {root_path}/.claude/settings.local.json — exists
  [ ] atlassian-rovo MCP — connected

Missing items summary (if any):
  [ ] Agent: xxx
  [ ] MCP: xxx
```

Display validation results + list of all generated file paths + missing dependency list.

---

## Notes

- Existing project config files are **not overwritten**; prompt the user to manually merge
- `project-config.md` may contain sensitive information (test environment credentials, etc.) — remind the user to add `.claude/` to `.gitignore`
- If the user also has jira-flow installed, both tools share the same `project-config.md` — no conflict
- To switch projects, re-run `/init-quick-dev-flow`
