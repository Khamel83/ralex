# LLM-OVERVIEW — ralex
> Current compressed briefing. Updated 2026-09-13. Agent behavior is defined in `AGENTS.md`. This derived file is not an independent authority.

## What this repo is
Ralex (RalexOS) is an AI development environment configuration and integration framework designed to bridge Claude Code CLI with OpenRouter AI models (10 model integrations) and 22 Model Context Protocol (MCP) servers using Y-Router (and Claude Code Router / CCR). The project also contains archived legacy assets under `Old Ralex/` and `archive/`.

## Machine & Host Ownership
- **Homelab Contract (`homelab.yaml`)**: Declares project `ralex` as host `mba`, managed_by `unknown`, unit `ralex`, sync mode `pull-on-demand`, monitoring `standby`, health source `homelab-api`.
- No additional multi-host runtime information is configured in the status probe or source evidence.

## What is actually built
- **Y-Router / CCR Integrations**:
  - `setup-y-router.sh`, `setup-claude-code-router.sh`, `claude-functions.sh`: Shell setup scripts and environment helpers configuring Y-Router and Claude Code Router for multi-model switching (e.g., OpenRouter model configurations, Qwen Coder routing).
  - Config templates: `config/ccr.config.template.json`, `config/zen-test-with-mcp.json`, `config/redis.conf`.
- **RalexOS Shell Orchestration**:
  - `ralexos-complete.sh`, `test-ralexos.sh`, `run-comprehensive-tests.sh`, `demo.sh`: Orchestration and verification suite for RalexOS + MCP server connectivity and workflow validation.
- **Legacy & Archived Modules**:
  - `Old Ralex/ralex-integration-package/`: Python tooling including `state_manager.py` (cross-tool conversational state persistence via SQLite/JSON history parsing), `context_analyzer.py` (Agent OS structure and Git repository context analysis), and `methodology_engine.py` (task breakdown engine).
  - `Old Ralex/`: Contains JS/Python prototypes (`claude_code_response.js`, `buildkite-mcp`).
  - `archive/`: Shell distribution scripts (`integrate-opencode.sh`, `package-dist.sh`, `ralexos.sh`) and test artifacts.
- **Root Utilities & Docs**:
  - `factorial.py`: Utility Python script.
  - Comprehensive documentation suite: `README.md`, `V1_COMPLETE.md`, `CLAUDE_CODE_SETUP.md`, `CCR_QUICKSTART.md`, `CONTEXT.md`, `IMPLEMENTATION_STATUS.md`, `TODO.md`, `handover.md`, `claude.md`.

## Canonical entry points
- `setup-y-router.sh`: Sets up Y-Router integration for Claude Code with OpenRouter.
- `setup-claude-code-router.sh`: Configures Claude Code Router (CCR).
- `ralexos-complete.sh`: Execution script for the unified RalexOS runtime.
- `run-comprehensive-tests.sh` / `test-ralexos.sh`: Test suites for verifying model router and MCP integration.
- `homelab.yaml`: Homelab project contract defining service metadata and host target (`mba`).
