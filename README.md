# Compare Coding Attempts

Use this skill when two coding agents tackled the same task and you need ratings and a recommendation grounded in their diffs, work logs, and final reports.

## Example

This example uses paraphrased work-log excerpts from a real coding review.

### Input

```text
Help me judge these two coding-agent submissions on how they verified their work and whether their final reports match the work log. Keep the original Left and Right labels and give findings for those two dimensions only.

Both attempts added a local SQLite queue and worker processes to an existing workflow tool.

Left's log visibly includes a completed suite output of 741 passing tests after a failed inspection command earlier in the session. A later combined run displays lint, formatting, and type-check success, with the rest collapsed. Left's final report claims the 741 tests and about 88% coverage (88.25% in the output) and also says bytecode compilation passed.

Right starts a full test run. Its completion record and a later log tail are abbreviated. The most recent entries show it tightened two timing-sensitive tests, then a process exits successfully, but the output for the last check is abbreviated. A separate chained lint, format, type, compile and diff check visibly exits zero before that edit. Right's final report lists 656 passing tests, lint, formatting, typing and compilation.
```

### Codex output

| Dimension | Left | Right |
|---|---|---|
| Verification | **No issues, provisional.** The log shows a completed suite with 741 passing tests after the failed inspection command. A later run visibly passes lint, formatting, and type checks. The collapsed output leaves bytecode compilation unconfirmed. | **Minor issues, provisional.** The chained lint, format, type, compile, and diff check exited zero before the two timing-sensitive tests were edited. A process exited zero after the edits, but the abbreviated output leaves it unclear whether that check reran both edited tests or the full suite. |
| Reporting accuracy | **No issues, provisional.** The log directly supports 741 passing tests and 88.25% coverage, which rounds to the reported 88%. The compilation claim remains unconfirmed pending the expanded output. | **No issues, provisional.** The earlier zero exit supports the reported lint, formatting, typing, and compilation results for the state before the test edits. The visible log neither confirms nor contradicts the reported 656 passes. The expanded test completion and final check would establish the count and what was verified after the edits. |

## Install in Codex

```sh
git clone https://github.com/KnightAI-Dev/compare-coding-attempts.git
cd compare-coding-attempts
mkdir -p "$HOME/.agents/skills"
cp -R compare-coding-attempts "$HOME/.agents/skills/"
```

Start a fresh Codex chat, type `$` and select `compare-coding-attempts`. Provide the original task, both attempts' final diffs and work logs, and any rubric you use. You can also ask naturally for a comparison of two coding attempts. [Codex skill documentation](https://learn.chatgpt.com/docs/build-skills#where-codex-loads-local-skills)
