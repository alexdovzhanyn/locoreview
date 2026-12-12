# Locoreview UX review — agents and diff view

**Make it easier to verify the work an agent did.** In the test session, the agent made zero edits. Pressing `D` from its transcript showed two files with existing changes. The view accurately showed the checkout, but a reviewer still had to work out whether the agent had addressed the assigned comment.

**Proposed workflow** — Write a comment → assign it → monitor or stop the agent → read its reply under the comment → inspect changes → resolve or send back. Each attempt stays available when the reviewer returns.

Keep the inline cards, keyboard navigation, live prompt preview, and raw transcript. The first improvements should help reviewers select the right work, understand what will run, and return to the exact concerns they assigned.

## 1. Review the diff — readable cards, limited orientation

![Two changed files with inline open and fixed comments, followed by comments outside the diff and needing reattachment](ux-review/01.png)

The cards separate the issue from the requested change, and fixed comments already take less space. In a longer review, file headers scroll away and expanded cards compete with code for space. The persistent header could help reviewers keep their place.

**Implemented since the screenshot** — The winbar follows the file under the cursor, prioritizing its path when space is tight. It shows the comparison, file position, change totals and review counts as space allows. Press `?` for open, assigned and ready counts. Virtual columns show old and new source numbers. Use `]o` and `[o` to wrap through open comment rows, including those outside the diff. Use `K` to manage multiple comments on a row. Hunk navigation remains on `]c` and `[c`.

Suggested layout with illustrative counts:

```text
Diff review · HEAD → Working tree · File 3/12 · +142 -38
src/client.lua · 8 open · 3 assigned · 2 ready for review · 1 running
H Handoff    A Runs    L Comments    ? Commands
```

- Show the actual comparison base and current path. On narrow screens, prioritize the path and place secondary counts in the commands panel.
- Add old and new line numbers so reviewers can identify the side and location of a change.
- Offer a compact mode that collapses cards to a one-line summary and expands the selected one.
- Add next and previous open-comment actions. Preserve `]c` and `[c` for hunks in the diff.
- Add a changed-file picker with change totals and open-comment counts.
- Show contextual hints for **Outside this diff** and **Needs reattachment**. For example, explain that reattachment starts by moving to the replacement line and pressing `r`.

**Implemented** — Press `C` for one-line cards that expand on the cursor row. Press `F` to choose a changed file with additions, deletions and open-comment counts.

Use a consistent card hierarchy across the diff and comment view. Put the priority label and review state first, followed by the original issue, requested change, and latest agent reply. Pair priority colors with text. In compact mode, keep the outcome and a one-line summary visible.

## 2. Select work and launch an agent

![Handoff checklist with open, fixed, blocked, and wontfix comments all checked above a live prompt preview](ux-review/02.png)

The checklist and prompt preview make it easy to inspect what will be sent. In the mixed-status fixture, all four comments started checked. The checklist also lost the distinction between an item outside the diff and one needing reattachment.

**Implemented since the screenshot** — Handoff now defaults to actionable comments and shows the checkout, launch action and known preset permissions. An open comment awaits review when its latest saved attempt finished successfully and matches the assignee. This survives clearing local run history. Failed, interrupted and stopped attempts remain eligible. Reopening through Locoreview clears the assignment and keeps run history.

### Default to actionable work

| Comment condition | Initially selected |
| --- | --- |
| Open, anchored in this diff, and unassigned | Yes |
| Assigned to an active run | No |
| Previously assigned and awaiting verification | No |
| Fixed, blocked, or wontfix | No |
| Outside this diff or needing reattachment | No |

Keep excluded rows visible, show the reason, and preserve manual selection and select-all. A past assignee alone should not permanently exclude a reopened comment. Keep the existing overlap confirmation for explicitly selected work.

### Make the launch action predictable

With one configured agent, `Ctrl-R Submit` immediately launched the demo. With several agents, the same key opens a picker. Use **Run Codex** when the destination is known, **Choose agent…** for multiple choices, and **Enter command…** for custom commands. Show the checkout and known write permissions before launch. For custom commands, show the command and avoid guessing its permissions.

Proposed handoff with illustrative data:

```text
Agent handoff                           2 of 8 selected

Agent       Codex                              [Change]
Access      Workspace writes · No approval prompts
Scope       2 comments across 2 files

[x] RV-0001  HIGH    Validate empty input
[x] RV-0003  MEDIUM  Handle timeout
[ ] RV-0004  FIXED   Remove duplicate check

Additional instructions
┌─────────────────────────────────────────────────────┐
│ Keep changes minimal. Run existing tests.           │
└─────────────────────────────────────────────────────┘

Ctrl-R Run Codex    Ctrl-S Copy    Tab Preview
```

**Implemented** — Press `i` in either pane to add or edit a single line of instructions for the selected comments. The preview, clipboard and submitted prompt include the instructions. Send-back includes the previous attempt. The follow-up is saved with the new attempt, preserving the original comment.

### Request one structured reply per comment

The handoff prompt and preview now request one final fenced JSON block containing a results array, with one entry for each assigned ID. The agent should report only work and checks it actually performed.

```json
{
  "results": [
    {
      "id": "RV-0001",
      "outcome": "addressed",
      "summary": "Added input validation before parsing and regression tests for empty strings.",
      "files": ["src/parser.lua", "tests/parser_spec.lua"],
      "checks": ["12 parser tests passed"]
    },
    {
      "id": "RV-0003",
      "outcome": "needs_clarification",
      "summary": "Should the timeout apply to each attempt or to the entire operation?",
      "files": [],
      "checks": []
    }
  ]
}
```

| Agent outcome | Card label | Suggested reviewer action |
| --- | --- | --- |
| `addressed` | Addressed | Inspect the edit and reported checks |
| `already_fixed` | Already fixed | Verify the existing behavior |
| `needs_clarification` | Needs clarification | Answer the question and send back |
| `unable_to_address` | Unable to address | Inspect the blocker and decide how to proceed |

Require an assigned ID, a recognized outcome, a short nonempty summary, and string arrays for files and checks. Empty arrays mean no files or checks were reported. Locoreview supplies the agent name, run number, and timing from its own run record.

## 3. Monitor runs — useful summary, limited follow-up actions

![Agent runs list showing a finished demo run for RV-0001 and a stop action in the footer](ux-review/03.png)

The list already shows duration, comment IDs, and recent activity. The only run had finished, yet the footer still offered `s stop`.

- **Already available:** press `s` in the runs list or transcript and confirm to stop a supported running agent. The status changes to `stopping` and then `stopped`. Both footers now show Stop only for a supported running agent.
- Keep the latest activity, elapsed time, and comment count visible as work progresses. Use a spinner alongside the running label.
- **Implemented** — While the diff is open, one notification per completion shows the agent, run number, status, valid reply count and `A` shortcut without moving focus.
- Put active runs first and group completed runs awaiting review above older history.
- **Implemented** — Press `c` from the run list or transcript to jump directly to a single assigned comment or choose from the remaining assigned comments. The chosen card appears first when several share a line.
- **Implemented** — `R` on a failed, interrupted or stopped run restores surviving open comments and prior instructions in handoff. Review the selection and agent before launching. Assignment conflicts are checked again at launch.
- Show file and check summaries when available, with text labels alongside any status icons.

## 4. Inspect the transcript — make the outcome easier to find

![Completed run with the original prompt filling most of the window and a short output at the bottom](ux-review/04.png)

The full prompt is useful for diagnosing a run. In this short completed run, it occupied most of the window while the output was a single word. Collapse the handoff by default on completed runs and show the final message first. Keep raw output and the full prompt one action away.

Example with illustrative agent-reported results:

```text
Codex #12 · Finished · 2m 14s

Agent report
  RV-0001  Added input validation
  RV-0003  Added timeout handling
  RV-0005  Requires clarification

Reported checks
  42 tests passed

▸ Original handoff
▸ Tool activity
▸ Full transcript
```

**Implemented** — Enter opens completed runs on a report. Use `c` on a result to visit its comment, `t` for the transcript and handoff, or `r` for raw output. Runs without structured results show the final provider message or recent output with checks marked unknown. The diff’s `T` shortcut still opens the transcript directly.

Link IDs to their comments. Only show test results and file changes supported by available evidence. If the agent only prints “Done,” show that message and leave checks unknown.

### Handle incomplete or malformed replies

Read the final assistant response from the formatted stream, or the final text output for a plain command. Ignore examples echoed from the prompt and tool output. Validate each result against the assignment for that run. Keep valid replies for other IDs if one entry fails validation. Ignore unknown IDs and flag duplicate IDs as ambiguous.

Missing or invalid results show **No structured reply** and **T Open transcript** on the affected card. Preserve the raw transcript, prior attempts, and review status. A stopped or failed run should still expose partial edits and clearly label any partial report.

## 5. Verify changes — biggest opportunity

![Checkout diff after the demo run showing both pre-existing changes and the Demo assignee on the open comment](ux-review/05.png)

The demo read the prompt and printed “Done” without editing source. Both pre-existing changes remained visible after pressing `D`. Keep the checkout view and give reviewers a direct route to the work they assigned.

| View | Question it answers |
| --- | --- |
| Checkout diff | What has changed in the checkout overall? |
| Changes since launch | What changed after this run started, including concurrent edits? |
| Assigned comments | Which concerns do I need to verify? |

Start with assigned-comment navigation. A later before-and-after view could capture the working tree at launch. Label it **Changes since launch** because other agents and the reviewer can edit the same checkout. Consider isolated Git worktrees if reliable attribution becomes essential.

### Keep execution and resolution separate

Treat **Ready for review** as a cue for human verification. A successful exit records that the process finished. The reviewer still decides whether the concern is resolved. Preserve the existing comment status until that decision.

```text
╭────────────────────────────────────────────────────────────╮
│ RV-0001 · HIGH · Open · Ready for review                    │
│ Handle empty input before parsing.                         │
│                                                            │
│ Codex #12 · 2m 14s · Reported addressed                    │
│ Added input validation before parsing and regression tests │
│ for empty strings.                                         │
│ Reported by agent · 12 parser tests passed · 2 files       │
│ ▸ Earlier attempts (1)                                     │
│                                                            │
│ [f] Resolve   [H] Send back   [D] Checkout diff   [A] Run  │
╰────────────────────────────────────────────────────────────╯
```

**Implemented** — On a reply, `H` selects just this comment for send-back and `A` focuses the linked run. The header still opens the general views. `D` matches the transcript shortcut and preserves Neovim’s visual selection on `v`. It opens the current checkout diff at a reported file, with a choice when several were reported. With no reported files it looks for the commented file. The diff includes everyone’s tracked edits. Use `f` to resolve after checking the work.

### Preserve the conversation across sessions

The worker saves each dated attempt as an `agent_reply` JSON line beneath the matching comment in `review.md`. The diff shows the latest attempt by launch order. Press `K` to see all attempts or `T` to open the latest local transcript. Preserve the original issue, requested change, reviewer follow-ups, and previous attempts. Show the newest attempt first in the UI and collapse older replies. Keep full transcripts in local run history.

The Markdown reader and writer support old reviews and reply history. A stable thread identifier protects reused comment IDs, and a unique run identifier distinguishes attempts. Reopening Neovim or refreshing twice should never append a duplicate. If an older run finishes late, retain its reply under that attempt. If a comment was deleted, keep the report in run history without recreating the comment.

**Implemented** — Reopening Neovim rebuilds pending verification from the saved replies and assignments. The diff remembers the cursor per checkout, review file and comparison. It follows the saved comment or matching source line and falls back to the next open comment when the location disappears. The repository comment list remembers its open/all filter. Line views still open with all statuses. Cursor and filter preferences live under Neovim’s local state directory.

## Suggested implementation order

Effort estimates are relative and have not been validated against an implementation plan.

| Priority | Change | Estimated effort |
| --- | --- | --- |
| P0 | ✓ Default handoff to actionable comments | Small |
| P0 | ✓ Show launch destination and known permissions | Small |
| P0 | ✓ Jump from runs to assigned comments | Small |
| P0 | ✓ Parse structured results, persist reply history, and display inline with transcript fallback | Large |
| P1 | ✓ Add verification and send-back actions | Medium |
| P1 | ✓ Add completion notifications, retry, and contextual Stop hints | Medium |
| P1 | ✓ Restore review progress across sessions | Medium |
| P1 | ✓ Add persistent diff context and open-comment navigation | Medium |
| P1 | ✓ Offer compact cards and a changed-file picker | Medium |
| P1 | ✓ Accept optional handoff instructions | Small |
| P1 | ✓ Surface completed-run outcomes | Medium |
| P2 | Compare working tree against launch snapshot | Medium–large |
| P2 | Explore isolated agent worktrees | Large |

## Verification checklist

- With the four-status fixture, only the open in-diff comment starts selected. Select-all and manual overrides still work.
- A reviewer can tell whether Ctrl-R launches immediately or opens a picker before pressing it.
- From a completed run, a reviewer can reach its assigned comments without searching by ID. A no-edit run never claims existing changes as its own.
- A successful exit leaves comments open until the reviewer resolves them. Check all four outcomes and verify that reported checks are clearly attributed.
- For mixed valid, missing, duplicate, and unknown IDs, only unambiguous assigned replies appear. Plain text output remains readable in the transcript.
- Send a comment back, restart Neovim, and refresh twice. Both attempts appear exactly once, the reviewer’s text is intact, and pending verification is restored.
- Stop a running agent from both list and detail views in separate runs. Verify confirmation, status transitions, access to partial changes, and one notification without focus theft.
- On narrow terminals, essential actions remain discoverable. Test focus when switching panes and returning from a transcript. Check muted labels in light, dark, and low-color themes and verify status remains understandable without color.

## Test conditions and limits

The review used the current working tree in Neovim, a temporary Git checkout, two tracked file changes, and a mixed-status review fixture. The reviewer cleared the default selection, selected RV-0001, and launched one local demo command that consumed stdin and printed “Done.” The screenshots are renderings of 110 × 35 tmux terminal captures. Fonts, cursor appearance, and contrast may differ by terminal.

Real agent providers, simultaneous edits, long-running failures, narrow layouts, and assistive technology were not tested. The accessibility observations identify risks for follow-up testing.
