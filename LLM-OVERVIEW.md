# LLM-OVERVIEW — ralex
> Current compressed briefing. Updated 2026-10-04. Agent behavior is defined in `AGENTS.md`. This derived file is not an independent authority.

## What this repo is

RalexOS — a shell-script-driven integration layer that wires Claude Code (Anthropic CLI) to OpenRouter models via Y-Router, plus a curated set of 22 MCP servers. The repo also contains an archived k83 framework / Agent-OS integration package (Python modules for cross-tool state management, context analysis, and task methodology) and a distribution archive. V1 (Y-Router + 10 OpenRouter models + MCP ecosystem) is confirmed working per commit `af893ac` and README. A V2–V4 roadmap with 390 atomic tasks was documented in commit `9b85d95` but is not yet implemented. The repo was reorganized and the original k83 framework moved to `Old Ralex/` in commit `0db8a29`. A homelab project contract (`homelab.yaml`) was added in commit `ba7504e`, declaring lifecycle `development` and monitoring state `standby`.

## Machine & Host Ownership

Per `homelab.yaml`: production host is `mba`, managed_by `unknown`, unit `ralex`, sync_mode `pull-on-demand`. No other multi-host information is available in the repository.

## What is actually built

### Active subsystem — Y-Router + OpenRouter + MCP

- **Y-Router integration** (`setup-y-router.sh`): Configures Claude Code to route API calls through Y-Router, enabling use of non-Anthropic models while preserving a Claude Code Pro subscription. Supports seamless mid-conversation model switching via `/model <name>`.
- **Claude Code Router (CCR)** (`setup-claude-code-router.sh`, `config/ccr.config.template.json`): Local proxy that intercepts Claude Code API requests and forwards them to OpenRouter. Config template defines model mappings and routing rules.
- **10-model OpenRouter integration**: GPT-5 Nano, Kimi K2, Qwen3 Coder, Gemini 2.5 Flash, Gemini 2.0 Flash, GPT-4o Mini, Claude 3.5 Sonnet, and others. All support tool calling.
- **22 MCP servers**: filesystem, memory-bank, sequential-thinking, github-integration, playwright-testing, sentry-monitoring, k83-framework, mcp-orchestrator, and 14 additional specialized servers. Configured via `config/zen-test-with-mcp.json`.
- **Complete setup script** (`ralexos-complete.sh`): Orchestrates full environment setup.
- **Demo** (`demo.sh`): Demonstrates the integrated environment.
- **Test infrastructure** (`run-comprehensive-tests.sh`, `test-ralexos.sh`): Shell-based test runners. CI/CD workflows were disabled in commit `3f7e8c9` due to breakage; V1 tests were added as replacement.

### Archived subsystem — k83 framework / Agent-OS integration package (`Old Ralex/`)

- **`state_manager.py`**: Cross-tool conversational state manager. Detects which AI dev tool was used last, exports conversation history, formats into universal format, writes to project-specific file. Uses SQLite for storage. Core of context-aware state management for k83.
- **`context_analyzer.py`**: Agent-OS context analyzer. Reads project structure, git context, project state, current spec, and next task. Outputs JSON context object for consumption by other Agent-OS modules.
- **`methodology_engine.py`**: Applies Agent-OS task breakdown methodology. Implements three-phase methodology producing `TaskBreakdown` dataclass with phases, micro-tasks, estimated time, and success criteria.
- **`claude_code_response.js`**: ES6+ user data processing utility with input validation, destructuring, and error handling. Appears to be a sample/response file, not core framework code.
- **`ralex-integration-package/`**: Directory containing the above Python modules plus additional integration code.

### Archive (`archive/`)

- **`ralexos.sh`**, **`ralexos-dist.zip`**, **`integrate-opencode.sh`**, **`package-dist.sh`**: Older distribution and packaging scripts for RalexOS.
- **`comprehensive_test_20250812_205810/`**: Test run artifacts including a sample Flask app (`app.py`) with in-memory task list (GET/POST `/tasks` routes).
- **`test-prompts.json`**, **`zen-test.json`**: Test prompt definitions.
- **`SUMMARY.md`**, **`readme.md`**: Archive documentation.

### Configuration files

- **`config/ccr.config.template.json`**: Claude Code Router configuration template.
- **`config/redis.conf`**: Redis configuration (likely used by Y-Router or MCP servers for caching/session state).
- **`config/zen-test-with-mcp.json`**: MCP server configuration for zen testing.
- **`homelab.yaml`**: Homelab project contract (schema `homelab.project/v1`). Declares project metadata, runtime (host `mba`, unit `ralex`), monitoring (state `standby`), health checks (empty), observability (event sink `homelab-api:/observations`, evidence policy `sanitized`), dependencies (none required/optional), secrets (broker consumer `ralex`), and docs index.

### Documentation files

- **`README.md`**: Primary docs — Y-Router edition overview, V1 features, model list, MCP server list.
- **`INSTALL.md`**: Installation instructions.
- **`CLAUDE_CODE_SETUP.md`**: Claude Code-specific setup guide.
- **`CCR_QUICKSTART.md`**: Quick start for Claude Code Router.
- **`IMPLEMENTATION_STATUS.md`**: Implementation status tracking.
- **`V1_COMPLETE.md`**: V1 completion notes and technical insights.
- **`handover.md`**: Handover documentation.
- **`claude.md`**: Claude-specific configuration/instructions.
- **`claude-functions.sh`**: Shell functions for Claude integration.
- **`contact-form.html`**: Contact form (likely for a web component or demo).
- **`factorial.py`**: Simple Python factorial implementation (test/demo file).

### Retired / stranded

- **V2–V4 roadmap** (390 atomic tasks): Documented in commit `9b85d95` but not implemented. Do not treat as active production.
- **CI/CD workflows**: Disabled in commit `3f7e8c9` due to breakage. Not functional.
- **OpenCode single-file setup**: The original LLM-OVERVIEW described this as "OpenCode with MCP support" but the repo has pivoted to Y-Router + Claude Code. The `archive/integrate-opencode.sh` is the only remaining OpenCode artifact.

## Canonical entry points

| Entry point | Purpose |
|---|---|
| `setup-y-router.sh` | Configure Y-Router for Claude Code + OpenRouter |
| `setup-claude-code-router.sh` | Set up Claude Code Router local proxy |
| `ralexos-complete.sh` | Full environment orchestration |
| `demo.sh` | Demonstrate integrated environment |
| `run-comprehensive-tests.sh` | Run full test suite |
| `test-ralexos.sh` | Run RalexOS-specific tests |
| `config/ccr.config.template.json` | CCR configuration template |
| `config/zen-test-with-mcp.json` | MCP server configuration |
| `homelab.yaml` | Homelab project contract and runtime declaration |
| `README.md` | Primary documentation index |
| `Old Ralex/ralex-integration-package/state_manager.py` | Cross-tool state management (archived k83) |
| `Old Ralex/ralex-integration-package/context_analyzer.py` | Agent-OS context analysis (archived k83) |
| `Old Ralex/ralex-integration-package/methodology_engine.py` | Task breakdown methodology (archived k83) |

<!-- janitor:brief-provenance
{"body_sha256": "8a77069fcad887422c7658498e191f12570efe16a0a5ec15affc0fb5836edb5c", "default_branch": "main", "generated_at": "2026-10-04T13:11:25+00:00", "input_dirty": true, "input_hashes": {"LLM-OVERVIEW.md": "0d95b0eecfdf0c29b934b5919086e214f110c8fddbb1fd2c6a9461cf5dec3872", "Old Ralex/claude_code_response.js": "4996a3eea4a1a214cb301cd81cd76642f97988e83d874da469212ce031918cc6", "Old Ralex/ralex-integration-package/context_analyzer.py": "fd5b06bfb2f30bfffd2edee37233a11abb0ddd4bdc1a05e523bccad20f53f9ae", "Old Ralex/ralex-integration-package/methodology_engine.py": "e56389a14608d255fa16e41cedcca5f889183f73bd312c1b5abf23e25ad6f150", "Old Ralex/ralex-integration-package/state_manager.py": "8ff2a27600550026e3fb57ec95d2d7bbd5faba2dfa44981bacfb74f22d9dcbcb", "README.md": "c3b6f3954d1f680cfeebea552064bc349f676bf192427ccdc456f8739e074fda", "archive/comprehensive_test_20250812_205810/sample_project/app.py": "35e6b8b808a655872f59943045780ddc073385db33eca2d4877c82af8d6df74d", "factorial.py": "e88722b08e45382aaec5b404ebe2b6c942f6ca54a91c1e6147ac815c511582fe", "homelab.yaml": "2c5225d49742e85b72b2cd1cbfbbaf7a9736f1d78f2eed7fa5d2da4c2790207e"}, "lifecycle": "archived", "observed_default_branch_sha": "5e2a48f1763ec86971a1a43d83c1fec7b08302e8", "origin_repository": "Khamel83/ralex", "prompt_sha256": "e639151e13bf95883afb40964a3c4af7bd703fa6d48097e19e3a1de520d3c1b0", "repository": "Khamel83/ralex", "repository_id": "R_kgDOPRnMZA", "schema": "janitor.brief/v1", "source_observed_at": "2026-10-04T13:10:37+00:00", "source_sha": "ba7504e7eba3a6c391e65420d50d1715c3fa8c42", "source_status": "dirty_inputs", "visibility": "public"}
-->
