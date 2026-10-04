# LLM-OVERVIEW — ralex
> Current compressed briefing. Updated 2026-09-27. Agent behavior is defined in `AGENTS.md`. This derived file is not an independent authority.

## What this repo is
Ralex (RalexOS) is an integration layer and local runtime configuration environment that connects the Claude Code CLI with OpenRouter-hosted language models (including GPT-5 Nano, Kimi K2, Qwen3 Coder, Gemini 2.5/2.0 Flash) and a 22-server Model Context Protocol (MCP) ecosystem via Y-Router / Claude Code Router (CCR). Per `homelab.yaml`, it is cataloged as a service in the `development` lifecycle under the `homelab` domain with monitoring currently in `standby`.

## Machine & Host Ownership
- **Target Host**: `mba` (per `homelab.yaml` runtime configuration).
- **Execution Unit**: Managed unit `ralex` with deployment sync mode set to `pull-on-demand`.
- **Telemetry & Secrets**: Observability events route to `homelab-api:/observations` under a sanitized evidence policy; secret broker consumer is registered as `ralex`.
- No additional multi-host distribution or active cluster nodes are configured; the live status probe is disabled.

## What is actually built
- **Router & Proxy Infrastructure**:
  - `setup-y-router.sh` & `setup-claude-code-router.sh`: Shell automation scripts establishing routing layers to intercept Claude Code CLI traffic and proxy model requests to OpenRouter.
  - `config/ccr.config.template.json`: Configuration template defining model mappings, routing logic, and runtime switching (`/model <model_name>`) across 10 supported model profiles.
  - `config/redis.conf`: Redis configuration supporting caching and state persistence.
- **MCP Ecosystem Integration**:
  - `config/zen-test-with-mcp.json`: Configuration defining MCP server connectivity and tool schemas across 22 integrated servers (including `filesystem`, `memory-bank`, `sequential-thinking`, `github-integration`, `playwright-testing`, `sentry-monitoring`, `k83-framework`, and `mcp-orchestrator`).
- **Automation & CLI Helpers**:
  - `ralexos-complete.sh`: Core environment initialization and orchestration script.
  - `claude-functions.sh`: Shell helper utilities wrapping direct Claude CLI execution and routing parameters.
  - `demo.sh`: Interactive demonstration harness for model switching and tool-calling validation.
- **Test & Validation Harnesses**:
  - `run-comprehensive-tests.sh` & `test-ralexos.sh`: Automated test runners verifying CLI proxying, model response fidelity, and tool call routing.
  - `factorial.py`: Standalone Python script (`factorial`, `simple_factorial`) used as a local sandbox target for agent tool execution.
  - `archive/comprehensive_test_20250812_205810/sample_project/app.py`: Flask testing application exposing task management endpoints (`GET /tasks`, `POST /tasks`).
- **Legacy Framework (`Old Ralex/` & `archive/`)**:
  - `Old Ralex/ralex-integration-package/state_manager.py`: `StateManager` module interfacing with local SQLite and JSON stores to export, normalize, and load conversational contexts across heterogeneous AI CLI tools.
  - `Old Ralex/ralex-integration-package/context_analyzer.py`: `AgentOSContextAnalyzer` module parsing project structures, git metadata, and task specifications.
  - `Old Ralex/ralex-integration-package/methodology_engine.py`: `MethodologyEngine` implementing structured three-phase task breakdowns (`TaskBreakdown` dataclass).

## Canonical entry points
- **Environment Setup**: `setup-y-router.sh` and `setup-claude-code-router.sh` for router provisioning.
- **Execution & Orchestration**: `ralexos-complete.sh` for full system startup; `claude-functions.sh` for interactive shell aliases and runtime execution.
- **Verification & Testing**: `run-comprehensive-tests.sh` and `test-ralexos.sh` for functional routing and MCP validation.
- **Project Contract & Documentation**: `homelab.yaml` (homelab project specification), `README.md` (architecture and features), `CCR_QUICKSTART.md`, and `CLAUDE_CODE_SETUP.md`.
