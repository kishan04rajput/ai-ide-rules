---
name: skill-agy-subagent
description: Use Google Antigravity CLI (`agy -p`, the user's Google AI Pro plan) as Claude Code's subagent for any task that is simple but token-heavy - searching or tracing the codebase, reading/summarizing big files, logs, diffs or pasted docs, mechanical or plan-defined code edits, boilerplate, fixtures. Claude keeps the conversation, judgment, plans and review; AGY does the heavy lifting and returns a compact answer. Prefer this over Claude subagents (Explore, general-purpose) for such tasks. Use also when the user says /agy or "delegate to agy". Only in Claude Code on a machine with `agy` installed and logged in; not in claude.ai chat.
---

# skill-agy-subagent: AGY as Claude Code's subagent

## The rule
**If a task is simple but would consume a lot of tokens, delegate it to AGY. If it needs judgment or this conversation's context, do it yourself.**

| Delegate to AGY | Keep in Claude |
|---|---|
| Codebase search across many files, "where is X used", tracing a flow | Talking with the user, brainstorming, decisions, plans |
| Reading/summarizing large files, logs (e.g. `local-folder/FE.log`), diffs, long docs | Reviewing AGY's output; root-cause debugging |
| Mechanical or plan-defined edits, boilerplate, fixtures/test data | Anything small: one `grep`, a 1-2 file read, a ≤5-line edit (cheaper to do directly) |
| Repetitive multi-file changes | Anything needing the user's credentials or secrets |

- The user's workflow rules still apply. AGY never edits before the user has approved the plan, or explicitly said to make the change.
- Fallback: if `agy` is missing, out of quota or fails twice, use Claude subagents (`Explore` / `general-purpose`) and tell the user.

## Hard rules (Antigravity terms + safety)
- Only call the unmodified official `agy` binary. Never read, copy or forward anything in `~/.gemini/` (OAuth creds, account files). No proxies or shims.
- Give AGY complete, self-contained tasks, so it runs its own agent loop. It is not a raw completion API.
- **One `agy` call at a time**: no parallel bursts.
- Nobody commits or pushes: AGY never runs git, and Claude never commits.

## 1. Preflight (once per session)
1. `AGY_BIN="$(command -v agy || echo "$HOME/.gemini/bin/agy")"; "$AGY_BIN" --version`
   - If it is missing, tell the user to install the Antigravity CLI and log in once interactively. Then use the fallback.
2. `"$AGY_BIN" usage`
   - On an auth error, tell the user to run `agy login`.
   - If the 5-hour or weekly limit is near 0%, tell the user and use the fallback.
3. In the target repo, run `git status --porcelain` and save it as the baseline.
   - If an edit task's target file already has uncommitted changes, ask the user first.
4. `"$AGY_BIN" conversations clean --older-than 7d --yes`
  - Deletes only saved AGY conversations not modified for 7+ days (age is by MODIFIED time, not creation). Conversations open in another `agy` instance are treated as active and kept.
  - Never pass explicit conversation IDs, `--min-size` or `--keep-recent` here, and never delete a `conversation_id` from the current session (needed for fix-ups).
  - If it fails, note it in the report and continue; cleanup never blocks the task.

## 2. Invocation (same for every task)
Headless runs cannot prompt for permission. A command outside the allow-list is **auto-denied, and AGY usually stops with an empty response**. Always pass this read-only allow-list (`rg` may not be installed):

    AGY_SETTINGS='{"permissions":{"allow":["command(grep)","command(find)","command(ls)","command(cat)","command(head)","command(tail)","command(wc)","command(sort)","command(uniq)","command(cut)","command(tr)"]}}'

    cd <repo root> && "$AGY_BIN" -p "$(cat "$TASK_FILE")" \
      --mode accept-edits --settings "$AGY_SETTINGS" \
      --output-format json --print-timeout 15m \
      > "$RESULT_FILE" 2> "$RESULT_FILE.err"

- `TASK_FILE` / `RESULT_FILE` go in the session scratchpad, else `mktemp "${TMPDIR:-/tmp}/agy.XXXXXX"`. Never in the repo.
- Run with Bash `run_in_background: true` and wait for the completion notification; do not poll. Typical runs take 10-40s.
- Never use `--dangerously-skip-permissions`, and never add write-capable commands to the allow-list (`sed`, `awk`, `xargs`, `npm`, `git`, `node`, …).
- **Lint, tests and type checks are run by Claude**, never by AGY.

## 3. Task file templates
AGY has none of this conversation's context. Every task file starts with the shared header, then one body.

**Shared header**

    # Task
    <goal in 1-3 sentences, and why>
    # Repository
    Working directory: <absolute path>. Read and follow first: <instruction files that apply, e.g. AGENTS.md, docs/ai-rules/ui.md>
    # Tool rules
    - Shell commands allowed ONLY: grep, find, ls, cat, head, tail, wc, sort, uniq, cut, tr. Anything else (rg, git, npm, node, sed, xargs, redirects to files) is blocked.
    - If a command is denied, continue with allowed commands and still give your answer.
    - Never run git. Never create temp/scratch files in the repo.

**Read / search / summarize body**

    # Question
    <exact question, with identifiers: symbols, files, routes, log markers>
    # Constraints
    - READ-ONLY: do not edit, create or delete any file.
    - Do not paste whole files; quote at most 3 lines per finding.
    # Answer format (required)
    ## Answer
    <direct answer, <= 15 lines>
    ## Evidence
    - <repo-relative path>:<line> - <what it shows>
    ## Not checked / uncertain
    - <item, or "None">

**Write / edit body**

    # Files in scope
    - <path>: <what changes>   (create only new files listed here)
    # Do not touch
    - <paths/areas>
    # Steps
    1. <ordered, concrete steps with identifiers>
    # Edge cases
    - <...>
    # Constraints
    - Edit only files in scope; minimal changes; match existing style; no unrelated refactors/reformatting.
    - No new dependencies; do not edit package.json / lockfiles / Gemfile unless in scope.
    - If something is ambiguous or impossible, do the safe part and report the rest; do not guess.
    # Final report (required, last thing in your response)
    ## Files changed
    - <path>: <summary>
    ## Not done / uncertain
    - <item, or "None">

## 4. Check the result (always)
1. Parse the JSON (`jq`, else `python3 -I -c`): `status`, `response`, `conversation_id`, `denied_actions`, `usage.total_tokens`.
2. **Failure if any of these hold:**
   - `status` is not SUCCESS
   - `response` is empty
   - `denied_actions` is non-empty
   - the required answer/report section is missing
   - timeout
   Then read `.err`, fix the task file (usually AGY tried a blocked command, so name the allowed ones explicitly) and retry **once**. After that, use the fallback.
3. **Read tasks:**
   - `git status --porcelain` must equal the baseline. If it doesn't, report the change to the user and never silently revert.
   - Spot-check 1-2 `Evidence` lines yourself (`sed -n '<line>p' <file>`) before acting on the answer.
4. **Edit tasks:**
   - Run `git status` + `git diff` against the baseline. Every changed file must be in "Files in scope"; report out-of-scope changes and ask the user.
   - Check against the plan: steps done, edge cases handled, repo rules followed.
   - Run the project checks for the changed scope yourself (e.g. `npm run lint`; `bundle exec rubocop <files>`).
   - Trust the diff, not AGY's report.

## 5. Fix-ups
Resume the same conversation instead of cold-starting:

    "$AGY_BIN" -p "<precise fixes: file:line, error text, expected result>" --conversation "<conversation_id>" \
      --mode accept-edits --settings "$AGY_SETTINGS" --output-format json --print-timeout 15m

Do at most **2** fix-up rounds. Then report the remaining issues to the user and ask whether to fix them directly or re-spec.

## 6. Report to the user
- One line saying the task was delegated to AGY, plus duration and Gemini tokens from `usage`.
- The result: for read tasks the answer + key `file:line`s (spot-checked); for edit tasks, the files changed + lint/test output.
- Potential bugs or risks, or "No potential issues and bugs found."
- Delete the task/result temp files. Never commit.
- Mention how many AGY conversations the preflight cleanup removed (or "0").

## Untested
- Web research (`search_web`, `read_url_content`) may need extra permissions. If `denied_actions` appears, report it and do the research yourself.
