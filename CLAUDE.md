# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Quick Start Commands

- **Install dependencies**: `uv sync`
- **Run the agent**: `uv run python agent.py`
- **View usage**: Type `exit` to quit the agent session

## Architecture Overview

This is a multi-agent research system built with the Claude Agent SDK. It uses a main agent that orchestrates three specialized subagents:

- **Main Agent** (`agent.py`): Orchestrates user requests and coordinates specialized subagents
  - Uses `haiku` model (cost-optimized)
  - Loads system prompt from `prompts/main_agent.md`
  - Configures subagent definitions and tools

- **Docs Researcher**: Finds and extracts information from official documentation
  - Tools: `WebSearch`, `WebFetch`
  - Model: `haiku`

- **Repo Analyzer**: Analyzes code repositories for structure and implementation details
  - Tools: `WebSearch`, `Bash`
  - Model: `haiku`

- **Web Researcher**: Finds articles, videos, and community content
  - Tools: `WebSearch`, `WebFetch`
  - Model: `haiku`

The main agent runs on the `sonnet` model for higher reasoning quality and controls which tools/subagents are available via `ClaudeAgentOptions.allowed_tools`.

## MCP Integration

- **Notion MCP Server**: Optional integration for accessing Notion databases
  - Requires `NOTION_TOKEN` environment variable
  - Started via `npx @notionhq/notion-mcp-server`
  - Only available if `NOTION_TOKEN` is set
  - Used tools: `mcp__notion__API-post-search`, `mcp__notion__API-patch-block-children`

## Key Files

- **`agent.py`**: Main entry point; sets up agent definitions, tool permissions, and orchestrates the conversation loop
- **`utils.py`**: Display formatting and subagent registry; handles colored output and tool call logging
- **`prompts/`**: Directory containing system prompts for each agent
  - `main_agent.md`: Instructions for the orchestrator agent
  - `docs_researcher.md`: Instructions for documentation research
  - `repo_analyzer.md`: Instructions for repository analysis
  - `web_researcher.md`: Instructions for web research
- **`pyproject.toml`**: Project metadata and dependency declarations (Python >=3.13, uv-managed)
- **`.env`**: Environment variables for API keys (see Security note below)

## Development Notes

### Environment Setup

1. The `.env` file stores sensitive credentials (API keys, tokens)
2. Required: `ANTHROPIC_API_KEY`
3. Optional: `NOTION_TOKEN` (only if using Notion MCP integration)

### Security

**⚠️ Important**: The `.env` file is currently tracked in git and contains a live API key. Before committing or pushing:
- Ensure `.env` is in `.gitignore`
- Never commit API keys or tokens to version control
- Use environment-specific `.env.example` files to document required variables without secrets

### Agent Model Selection

- Subagents use `haiku` (fast, cost-effective for delegated research tasks)
- Main agent uses `sonnet` (better reasoning for orchestration and synthesis)
- All agents run asynchronously via `ClaudeSDKClient`

### Tool Permissions

The main agent explicitly allows:
- Direct tools: `Skill`, `Task`, `Write`, `Bash`, `WebSearch`, `WebFetch`
- MCP tools: Notion API endpoints (if configured)
- Read-only tools (`Read`, `Grep`, `Glob`) are allowed by default

Subagents have scoped tool access defined in their `AgentDefinition` objects.

### Prompt-Driven Behavior

The main agent uses "skill-driven" workflows. If a skill is available that matches the user's request, the agent will follow that skill's instructions. Skills can direct the agent to use specific subagents for different information sources (docs → docs_researcher, repo → repo_analyzer, community → web_researcher).

## Testing Notes

- No formal test suite currently exists
- Agent behavior is tested interactively via `uv run python agent.py`
- When debugging agent behavior, check the formatted output from `utils.display_message()` which shows:
  - Which agent (main vs. which subagent) is producing output
  - Tool calls and their truncated inputs
  - Text responses

## Dependencies

- `claude-agent-sdk>=0.1.19`: Core Agent SDK for multi-agent orchestration
- `python-dotenv>=1.2.1`: Environment variable loading
- `asyncio>=4.0.0`: Async runtime (stdlib in Python 3.13+)

All managed via `uv` with lock file tracking (`uv.lock`).
