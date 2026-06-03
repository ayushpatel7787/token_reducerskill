How the token-efficient-coding skill works
It's a 3-part token-reduction package for Claude Code (and Claude.ai). Each piece attacks token waste at a different layer.
1. SKILL.md — the behavior layer (24 rules)
The skill auto-loads on any coding/debugging/file-editing task (its description field is what triggers it). Once loaded, Claude follows 24 rules organized into 4 parts:

Part A — Behavior (Rules 1–15): Read files with view_range/grep instead of whole-file views, use str_replace instead of rewriting, skip preamble/postamble, batch independent tool calls, no unrequested files, stop when done.
Part B — Cache-friendly (Rules 16–19): Prompt cache only works on a stable prefix. So load stable files first, never edit CLAUDE.md mid-session (it lives in the cached prefix), use /clear between unrelated tasks, /compact proactively.
Part C — Model/reasoning sizing (Rules 20–21): Don't run Opus on Sonnet-class tasks; don't burn 30K thinking tokens on a rename.
Part D — Tool overhead (Rules 22–24): Prefer CLI to MCP, disable unused MCP servers, delegate verbose output to hooks/subagents.

2. CLAUDE.md.template — the per-project memory layer
A lean (~80-line) project memory file. The whole design point is that CLAUDE.md is reloaded into every session's cached prefix, so keeping it small and not editing it mid-session keeps the cache hit rate high (~90% input cost reduction). Workflow-specific stuff is pushed into separate skills that load on demand.
3. hooks/filter-verbose-output.sh — the tool-output layer
A PreToolUse hook for Claude Code. Before a Bash command runs, the hook reads the command via jq, pattern-matches it against noisy commands (pytest, npm test, go test, cargo build, docker logs, large cat *.log, webpack/vite builds), and rewrites the command to pipe through grep for errors/failures only. A 20K-token green-dots pytest run becomes ~200 lines of just failures. If no pattern matches, it passes through untouched (returns {}).

The hook returns a JSON object Claude Code understands:

{ "hookSpecificOutput": { "hookEventName": "PreToolUse", 
   "permissionDecision": "allow", "updatedInput": { "command": "<filtered>" } } }
