---
partOf: quick-dev-flow
version: 1.0.0
description: Project configuration example template. Reference this file to manually create <project-root>/.claude/project-config.md.
---

# Project Config Example

> This file is an example template for project configuration.
> In practice, `/init-quick-dev-flow` auto-generates it at `<project-root>/.claude/project-config.md`.
> Alternatively, manually copy this file and fill in actual values.
> This file uses the same format as jira-flow's project config — both tools can share it.

---

## Basic Info

root_path: "/path/to/your/project"
tech_stack: { backend: "laravel", frontend: "react", database: "mysql" }

## Runtime

# If using Docker:
docker: { container: "your-php-container", workdir: "/workspace/your-project/" }
artisan: 'docker exec your-php-container bash -c "cd /workspace/your-project && {cmd}"'

## Repository Architecture

# Single repo:
backend: { main_repo: "." }

# Multi-repo (uncomment and fill):
# backend: { main_repo: "backend/", modules_path: "backend/modules/" }
# frontend: { repo: "frontend/" }
# modules:
#   - { name: "module-a", desc: "Module A", path: "backend/modules/module-a/" }

## Git Config

git:
  main_branch: "master"  # or "main"
  branch_naming:
    format: "{issue_key}"
  commit_format: "<type>(<scope>): <description>"

## Deploy Branch (optional)

# If your project auto-deploys from a specific branch (e.g., "test" → staging):
# deploy_branch: "test"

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

## Database MCP

databases:
  main: { mcp: "mcp__your-db-name__mysql_query", desc: "Main database" }

## Test Environments

test_environments:
  default:
    url: "http://your-test-env.example.com"
    account: ""
    password: ""
    desc: "Default test environment"

## Build Commands

build_commands:
  frontend: "npm run build"
  backend: ""

## Migration

migration:
  steps:
    - "php artisan migrate --force"
  note: "Run only when migration files are created/modified"
