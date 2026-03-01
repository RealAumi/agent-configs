# agent-configs

Configs and skills for AI coding agents.

## Structure

```
claude-code/
  skills/
    codex/       # OpenAI Codex CLI integration skill
    gemini-cli/  # Google Gemini CLI integration skill
```

## Claude Code Skills

### codex

Delegates coding tasks to [OpenAI Codex CLI](https://github.com/openai/codex) with session management, file context injection, and real-time progress output.

**Features:**
- Multi-turn sessions via `--session`
- Priority file references via `--file`
- Configurable reasoning effort and sandbox modes
- Real-time progress output (commands executed, agent messages)

### gemini-cli

Integrates [Google Gemini CLI](https://github.com/google-gemini/gemini-cli) for code generation, review, web search, and codebase analysis.

**Features:**
- Google Search grounding for up-to-date info
- Codebase architecture analysis via `codebase_investigator`
- 1M+ token context window for large file analysis

## License

MIT
