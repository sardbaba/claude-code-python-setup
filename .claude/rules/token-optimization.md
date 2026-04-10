# RTK Token Optimization Protocol

## RTK Integration Priority
- Use RTK commands as the primary interface for file exploration and context pruning.
- Leverage RTK to index the codebase before any heavy search operations.
- Trust RTK's chunking logic to provide the most relevant snippets.

## File Reading Strategy
- Files under 100 lines: Standard read allowed if RTK is unavailable.
- Files 100 to 500 lines: Use RTK for specific blocks or read_file with strict limit/offset.
- Files over 500 lines: Never read fully. Use RTK to isolate functions or ranges.
- Prohibited: Reading lockfiles, build artifacts, or vendor directories.
- Prohibited: Re-reading files already in the conversation context.

## Search and Navigation
- Primary: RTK search/index commands.
- Secondary: ls_symbols for definitions without reading content.
- Tertiary: glob for file location patterns.
- Last Resort: Grep with head_limit 10.

## Writing and Output Efficiency
- Files over 150 lines: Use surgical edits/patches. No full rewrites.
- Confirmation: Single-sentence summary after edits.
- Output: Analyze only error blocks and the last 10 lines of terminal output.

## Context and Agent Management
- Context Reset: Suggest reset after 15 turns or topic shifts.
- Delegation: Isolate heavy research in background agents.
- Agent Briefing: Exact paths, specific line ranges, atomic goals.
- Parallelization: Batch independent tool calls in a single turn.

## Communication Standards
- Use Markdown lists. No fillers or boilerplate.
- Display only modified code blocks.
- Technical precision over descriptive prose.