---
name: tern-omp-team
description: Discover and coordinate existing OMP sessions in Tern on the same host. Use when asked to find OMP peers in the current Tern tab or session, group related sessions by moving their live panes, message a specific OMP peer, or copy or hand off a saved OMP session to a known host. Does not discover or message peers on remote hosts or run a background coordinator.
---

# Tern OMP Team

Run these workflows on demand. Use Tern for layout, OMP peer messaging for live conversations, and OMP session transfer for saved conversations. A Tern session contains tabs and panes; an OMP session is a separate conversation with its own ID. Grouping panes does not merge conversations or turn independent OMP instances into subagents.

## Discover local peers

1. From an OMP session inside Tern, use Bash to check `TERN_PANE` and run `tern ls --json`. The calling pane must appear in exactly one tab for `same tab` or `same session` requests. Do not substitute the focused pane, title, or current directory for the caller's pane. If the scope cannot be resolved, stop and explain why.
2. Flatten the layout without losing parent IDs. For the current CLI shape:

   ```sh
   tern ls --json | jq -c '
     .sessions[] as $session | $session.tabs[] as $tab | $tab.blocks[] |
     {session: ($session.id | tostring), sessionName: $session.name,
      tab: ($tab.id | tostring), tabName: $tab.name, pane: (.id | tostring)}'
   ```

   Filter by the caller's exact tab ID for `same tab`, or its exact Tern session ID for `same session`. Exclude the caller. If the installed command's shape differs, inspect its output and adapt; do not widen the scope. Here `local` means the host and daemon the calling OMP runs on, even if a Tern desktop elsewhere displays its pane.
3. Read `agent://peers?all&json` using OMP's `read` tool, not an `omp -p` subprocess. For each candidate pane, run `tern process "$pane_id" --json`. Match the foreground PID, or the direct child PID for a pane running OMP directly, to a unique live peer with a nonempty `sessionId`. Check the returned pane ID and reject conflicting matches; do not parse `omp --fork` or `--resume` arguments as the active session ID. If process metadata is insufficient and OMP Session Board is installed, use its live `tern.pane`, `backend.pid`, and `sessionId` as a fallback only when they agree with the live peer roster and the Board heartbeat is no more than 120 seconds old. Its records are in `v1/sessions/` under `$OMP_SESSION_BOARD_DIR`, else `${XDG_STATE_HOME:-$HOME/.local/state}/omp-session-board`. Do not depend on the Board or use title/CWD to fill a missing identity.
4. Report the title, OMP session ID, Tern session/tab, pane ID, and current PID for confirmed matches. Distinguish an empty result from panes you could not identify. Read `session://<session-id>` with a bounded turn range only if the user asks for context or if it is needed to determine relevance.

## Group existing panes

- Find candidates by a shared issue or task ID, or use the exact sessions the user selected. A title or a shared repository alone is not enough. If group membership or destination remains ambiguous, show the candidates and ask which to move. The Tern tab or session is the group; do not create a separate team registry.
- Keep the user-selected tab's pane as the anchor. If the user requested a new tab or session, use `tern new tab <session>` or `tern new session <name>` and resolve its new anchor by ID from the result and a fresh layout. Use the calling pane's session only when that is the requested scope.
- Recheck source pane identity and the exact destination before moving. Keep panes on the same host. To group beside an anchor, use the pane-to-pane form documented by `tern move --help`; prefer numeric pane IDs over a mutable tab index:

  ```sh
  tern move "$source_pane" right-of "$anchor_pane" --json
  ```

  Skip panes already in the destination tab. For a request to group by session without requiring a shared tab, panes already in that session also need no move. Do not close a pane or restart OMP to simulate a move. After each operation, reread the layout and confirm the same pane is in the intended destination; report partial results and stop on an unexpected layout. Do not silently switch to a different window, focus a pane, or recreate a session when a move is refused.

## Message an OMP peer

1. Select one or more exact OMP session IDs within the requested scope. Refresh the roster and the pane/session association immediately before each send: a restart can change the PID, and `/new` or `/resume` can change the conversation without changing the PID. Skip missing, opted-out, or changed targets. Never broadcast to `agent://all`.
2. Use OMP's `write` tool with `agent://<pid>` and a short, scoped message. Include the task or question, what to return, and whether any action rather than a status reply was requested. For a response, ask the peer to reply once to the sender via OMP peer messaging. Do not forward whole histories or unrelated tool output.
3. Separate delivery from acknowledgement and task completion. Use the reply when it arrives; if there is no reply yet, report that state. Do not infer success from silence or automatically resend after a timeout. Do not simulate input with `tern send` or scrape terminal output as a peer messaging fallback.

## Copy or hand off a saved session

This is an explicit file transfer to a known, authorized host and checkout, not live pane migration. Confirm unclear source/destination paths or whether the user wants a copy or a handoff. Archives may contain prompts, source excerpts, tools' output, and images. Keep them private and transfer only to the approved destination over an existing authenticated channel.

1. Identify the exact persisted source file and its OMP session ID. On the source, use `omp session lease --json -- "$session_id"`. Require a stopped source before packing so the archive is stable. If the source is the calling OMP, have the user exit it normally and complete the transfer from another OMP or shell. Do not kill it or treat an `unknown` lease as free.
2. Use `omp session pack "$session_file" "$archive"` in a private temporary directory. Transfer the archive to the destination using the approved SSH or Tern file-transfer route. Do not copy only the JSONL or transfer OMP credentials. Check any pack warnings before continuing.
3. On the destination, check the intended checkout and OMP profile and check that no live OMP owns the incoming session ID. Run `omp session unpack "$archive" --cwd "$destination_cwd"`; use its returned path and note if the destination already had a divergent copy and unpack made a fork. The archive does not include the checkout, uncommitted work, or live jobs.
4. For **copy**, leave the source unchanged. If the user wants both copies to continue independently, start the destination with `omp --fork "$unpacked_file"`, unless unpack already forked it. A snapshot alone does not need to start OMP.
5. For **handoff**, resume the exact unpacked file with `omp --resume "$unpacked_file"`. Verify the resumed session ID and working directory on the destination. If unpack forked the session, report the divergence and do not mark the source without resolving it with the user. Only after a successful handoff and a fresh source lease check, run `omp session moved "$session_file" --to "$destination_label"` on the source. This marks it stale; it does not delete it. If the destination cannot be verified, leave the source unmarked. Remove only the temporary archives created for the transfer.

## Boundaries

Do not discover, contact, or route messages to peers on another host. Do not create background watchers, mailboxes, or automatic recovery state. Cross-host discovery and messaging, and coordination that survives an agent exit or restart, are research topics rather than runtime capabilities of this skill.
