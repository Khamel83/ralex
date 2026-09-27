<!-- janitor:begin:overview -->
<!-- janitor:fingerprint:overview sha256=7bba040a5668899a42f599c5f84cedb57b5864049a93136208518ad30af9e23a managed=150386141bcfd4dd03a2d7ec6aecae0e35153ee13d5f6cc4c1707cdbf91e5dc5 -->
# LLM-OVERVIEW — ralex
> Current compressed briefing. Updated 2026-09-25. Agent behavior is defined in `AGENTS.md`. This derived file is not an independent authority.

## What this repo is
`ralex` is a development repository configured with the K83 Framework and Agent OS (`buildermethods/agent-os`), implementing a structured, specification-driven development workflow designed for Claude Code and AI assistants. It integrates spec templates, persistent context and memory management across sessions and model switches, and agentic execution commands (`/yolo`, `/orchestrate`) alongside a large set of nested Model Context Protocol (MCP) server implementations and integrations.

## Machine & Host Ownership
- Checkout path: `/Volumes/2TB_SSD/GitHub/ralex` (mounted local storage volume).
- Runtime environments: Depends on local execution runtimes including Docker, Go (>= 1.24), Node.js (>= 18 / npm / npx / pnpm), and Python (>= 3.10 / uv).
- Service status: No remote deployments, live cloud instances, or running background daemons are established as active by repository evidence.

## What is actually built
- **Agent OS Architecture (`.agent-os/`)**:
  - `product/`: Product mission statements (`mission.md`, `mission-lite.md`), technology stack definitions, roadmaps, and decision logs.
  - `specs/`: Feature specification hierarchy (`spec.md`, `spec-lite.md`, `tasks.md`, and technical/database/API/test sub-specs).
  - `workflow/`: Process specifications for autonomous coding, context preservation across model switches, and MCP orchestration.
  - `instructions/`: Operational playbooks for product planning, spec authoring, task execution, and codebase analysis.
  - `templates/`: Templates for K83 specs, MCP integrations, and autonomous workflows.
- **K83 Framework Integration (`.k83/`)**:
  - Core framework files integrating Agent OS with Claude Code.
  - Declarations for six essential MCP servers: GitHub, FileSystem, Memory, Sequential Thinking, PostgreSQL, and Puppeteer.
- **Nested MCP Servers (`.k83/mcp-servers/`)**:
  - A deeply nested hierarchy of third-party and custom MCP server packages:
    - `buildkite-mcp`: Go-based MCP server providing access to Buildkite clusters, pipelines, builds, jobs, artifacts, and test suites.
    - `circleci-mcp`: Node.js/TypeScript MCP server exposing CircleCI pipeline inspection and failed job log retrieval.
    - `sentry-mcp`: Remote/stdio MCP server exposing Sentry debugging and event search capabilities (including AI-powered search via OpenAI).
    - `logfire-mcp`: Python/uv MCP server providing tools to inspect OpenTelemetry traces, exceptions, and run SQL queries against Pydantic Logfire.
    - `e2b-sandbox`: MCP server (JavaScript and Python editions) providing isolated code interpretation via E2B sandboxes.
    - `vectorize-mcp`: MCP server integrating Vectorize for vector retrieval, document extraction, and research workflows.
    - `zenml-mcp`: Python MCP server connecting to ZenML servers to query ML stacks, pipelines, runs, and artifacts.
    - `mcp-scheduler`: Python task scheduler MCP server for cron-scheduled shell commands, API calls, reminders, and LLM tasks.
    - `mcp-agent`: Python framework for constructing multi-agent systems and composable agent workflows using MCP.
- **Claude Code Integration Artifacts**:
  - `.claude/mcp_config.json`: Configuration for local MCP server integration.
  - `claude_context.md`: Auto-generated session context tracker for cross-session continuity.

## Canonical entry points
- **Claude Code Slash Commands**:
  - Autonomous Development: `/yolo "<task>"` (autonomous coding to completion), `/orchestrate "<task>"` (end-to-end spec, implementation, test, and fix).
  - Spec Management: `/spec "<requirements>"`, `/implement`, `/execute-tasks`, `/test-and-fix`.
  - Context & Memory: `/save-session "<note>"`, `/switch-model <model>`, `/memory-save "<info>"`, `/memory-recall "<query>"`.
  - Framework Utilities: `/agent-os-update`, `/git-smart commit`, `/web-test <url>`.
- **Key Configuration and Documentation Files**:
  - `.agent-os/README.md`: Operational guide for Agent OS workflows and directory layout.
  - `.k83/README.md`: K83 framework quickstart and slash command reference.
  - `.claude/mcp_config.json`: Configuration connecting Claude Code to configured MCP servers.
- **Server Execution Commands**:
  - Buildkite MCP: `docker run -it --rm -e BUILDKITE_API_TOKEN ghcr.io/buildkite/buildkite-mcp-server stdio`
  - CircleCI MCP: `npx -y @circleci/mcp-server-circleci`
  - Sentry MCP: `npx @sentry/mcp-server@latest` (stdio) or `pnpm dev` (HTTP on port 5173)
  - Logfire MCP: `uvx logfire-mcp@latest`
  - MCP Scheduler: `python main.py` (stdio) or `python main.py --transport sse --port 8080`
<!-- janitor:end:overview -->
