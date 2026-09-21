# LLM-OVERVIEW — ralex
> Current compressed briefing. Updated 2026-09-19. Agent behavior is defined in `AGENTS.md`. This derived file is not an independent authority.

## What this repo is
Ralex (RalexOS - Y-Router Edition) is an orchestration and proxy configuration harness enabling Anthropic's Claude Code CLI to interface with third-party language models hosted on OpenRouter alongside an ecosystem of Model Context Protocol (MCP) servers. The project reached a verified V1 milestone integrating multi-model routing (including GPT-5 Nano, Kimi K2, Qwen3 Coder, and Gemini Flash variants) and 22 MCP tools without requiring direct Anthropic API key access. Active V1 development is formally closed, with legacy Agent OS / K83 framework components archived in `Old Ralex/` and `archive/`, and subsequent multi-phase roadmaps (V2–V4) remaining unbuilt planning artifacts.

## Machine & Host Ownership
- **Production Host:** `mba` (declared via `homelab.yaml`).
- **Runtime Configuration:** Managed as unit `ralex` with `pull-on-demand` synchronization under the `homelab` owner domain; service lifecycle marked as `development` with monitoring set to `standby`.
- **Telemetry / Ingestion:** Configured to push sanitized operational evidence to `homelab-api:/observations` with secret brokering allocated to `ralex`.
- **Host Topology:** Single-host deployment; no additional or multi-host targets exist in the configuration.

## What is actually built
- **Y-Router & Claude Code Router (CCR) Proxy Layer:**
  - Setup and proxy dispatch scripts (`setup-y-router.sh`, `setup-claude-code-router.sh`, `ralexos-complete.sh`) configuring local routing proxies that translate Claude Code CLI requests into OpenRouter OpenAI-compatible payloads.
  - Model switching routines allowing inline model migration (`/model <model-alias>`) across 10 configured endpoints (GPT-5 Nano, Kimi K2, Qwen3 Coder, Gemini 2.5/2.0 Flash, GPT-4o Mini, Claude 3.5 Sonnet, etc.).
  - Configuration mapping templates (`config/ccr.config.template.json`) and shell hooks (`claude-functions.sh`) maintaining routing state across sessions.
- **MCP (Model Context Protocol) Integration & Infrastructure:**
  - Standardized integration harnesses defining 22 MCP servers (`config/zen-test-with-mcp.json`), providing tool execution coverage across filesystem operations, sequential thinking, GitHub integration, Playwright browser automation, Sentry monitoring, k83-framework, and orchestrator utilities.
  - Redis cache configuration (`config/redis.conf`) supporting local persistence and session routing cache.
- **Homelab Service Contract:**
  - `homelab.yaml`: Adheres to schema `homelab.project/v1`. Governs deployment targets (`mba`), health check references (`source: homelab-api`), observability sink targets (`homelab-api:/observations`), sanitized evidence policies, and secret consumer permissions (`ralex`).
- **Archived & Legacy Subsystems (`Old Ralex/` & `archive/`):**
  - `Old Ralex/ralex-integration-package/state_manager.py`: `StateManager` module interfacing with SQLite and local history files to detect prior AI development tooling sessions and normalize conversation logs into a project context file.
  - `Old Ralex/ralex-integration-package/context_analyzer.py`: `AgentOSContextAnalyzer` module inspecting Git context, project layout, and specification documents to produce structured state snapshots.
  - `Old Ralex/ralex-integration-package/methodology_engine.py`: `MethodologyEngine` module and `TaskBreakdown` dataclass executing a 3-phase decomposition of development tasks into atomic micro-tasks.
  - `Old Ralex/claude_code_response.js`: Filter and validation utility (`processUsers`) for user object collections with `minAge`, `department`, and `active` filters.
  - `archive/comprehensive_test_20250812_205810/sample_project/app.py`: Flask testing mock exposing `/tasks` GET and POST REST endpoints using an in-memory array.
- **Test Harnesses & Demonstration Scripts:**
  - `test-ralexos.sh` and `run-comprehensive-tests.sh`: Validation suites testing routing responses and MCP tool calling against target LLMs.
  - `demo.sh`: Interactive demonstration harness for the Y-Router Claude Code workflow.
  - `factorial.py`: Standalone algorithmic reference file implementing `factorial` and `simple_factorial`.
  - `contact-form.html`: Static mockup interface.

## Canonical entry points
- **Environment & Proxy Setup:**
  - `setup-y-router.sh`: Automated installer and configuration script for Y-Router proxy integration.
  - `setup-claude-code-router.sh`: Setup script initializing Claude Code Router (CCR) proxies and OpenRouter mappings.
  - `ralexos-complete.sh`: Complete bootstrap script for deploying the full RalexOS runtime environment.
- **Shell Utilities & Runtime Control:**
  - `claude-functions.sh`: Shell helper functions providing session management and runtime model switching (`/model <model-alias>`).
- **Configuration Manifests:**
  - `config/zen-test-with-mcp.json`: Primary configuration declaring the 22 active MCP server definitions.
  - `config/ccr.config.template.json`: Template definition for Claude Code Router endpoint translation and model mapping.
  - `homelab.yaml`: Production project contract declaring host, health check, telemetry, and secret specifications.
  - `config/redis.conf`: Redis cache configuration for local routing and session storage.
- **Testing & Verification:**
  - `test-ralexos.sh`: Verification script checking routing viability and model availability.
  - `run-comprehensive-tests.sh`: Comprehensive test runner evaluating model responses and MCP tool calling.
  - `demo.sh`: Live interactive demonstration harness for Claude Code proxy routing.
- **Documentation & Architecture Specs:**
  - `README.md`: Primary entry point outlining V1 features, model lists, and MCP server capabilities.
  - `CCR_QUICKSTART.md` & `CLAUDE_CODE_SETUP.md`: Setup guides for Claude Code Router configuration.
  - `V1_COMPLETE.md` & `IMPLEMENTATION_STATUS.md`: Milestones, status documentation, and operational verification records.
