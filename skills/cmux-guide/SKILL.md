---
name: cmux-guide
description: Operate the cmux terminal on macOS. Use for cmux workspaces, splits, surface targeting, embedded browser previews and sign-in, agent status, notifications, diffs, Vault, local-tmux sessions, cmux.json and custom sidebars. Also use when asked to show a running app beside the agent or reconnect to a background agent inside cmux. Not for standalone tmux, generic web testing or unrelated terminal tasks.
---

# cmux guide

Keep the user's focus, live processes and unrelated panes intact. For a question
or plan, inspect without changing state. For an action, choose the smallest
workflow below and verify its effect. A request to preview an app is not
permission to change global settings.

## Identify the target before acting

1. Check `cmux --version`, `cmux ping` and the relevant subcommand's `--help`.
   If the CLI or socket is unavailable, state which check failed. Do not loosen
   socket permissions, start another instance or silently use a different app.
2. Read `cmux --json identify`. `caller` is where the agent runs; `focused` is
   where the user is looking. They can differ even within one workspace. Honor
   an explicit destination; otherwise anchor work beside the agent to `caller`.
   If absent or ambiguous, inspect `cmux --json tree` and ask only if the
   project and target still cannot be resolved.
3. Inspect `cmux --json tree --workspace "$ws"`. A workspace contains panes;
   a pane can have multiple tabbed surfaces. Match the surface type and project,
   not a display name or list index. Re-resolve stale references after layout
   changes. Do not dump unrelated titles, URLs or terminal contents into chat.

In the examples, bind `$ws` and `$src` to confirmed workspace and source surface
refs, not the current selection. Use the actual returned IDs for new surfaces.

- To open a terminal beside the source, use
  `cmux new-split right --workspace "$ws" --surface "$src" --focus false`.
  Verify the new terminal in the tree. Prefer the harness for running commands;
  never type into an unknown foreground process, editor or agent prompt.
- To show a diff, choose the requested Git scope and the correct worktree.
  For example, `cmux diff --staged --cwd "$repo" --workspace "$ws" --surface "$src" --no-focus`
  shows the index, not unstaged edits. Check browser availability first. A diff
  request does not authorize staging or committing.

## Preview and test a web app

1. Reuse a verified project server or use the project's documented dev command.
   Confirm the actual listening URL and readiness; the requested port may have
   been taken. Check `cmux browser status --json` for disabled browsing or URL
   restrictions. Report a block rather than enabling the browser or bypassing
   policy. Offer a permitted alternative, distinguishing it from a cmux preview.
2. Reuse only a known task-owned browser surface. Otherwise create a split with
   `cmux --json browser open "$url" --workspace "$ws" --focus false`. Do not
   pass an existing surface to `open`: it can navigate that tab instead. Find
   the returned browser ref in the tree and confirm its URL and placement.
   Bind `$web` to that browser surface, not the source terminal.
3. Wait for a meaningful page element. Take an interactive snapshot, exercise
   the requested control and verify the resulting state, not just a successful
   click. Refresh element refs after navigation. For example, with a selector
   from the actual page and a fresh private output path:

   ```sh
   cmux browser "$web" wait --selector "$selector" --timeout 15
   cmux browser "$web" snapshot -i
   cmux browser "$web" click --selector "$selector"
   cmux browser "$web" snapshot -i
   cmux browser "$web" console list
   cmux browser "$web" errors list
   cmux browser "$web" screenshot --out "$shot"
   ```

4. Verify both the visible result and new console or page errors, even in a
   test plan. On reused tabs, compare with a pre-action baseline. Inspect images
   for layout issues. Keep sensitive content out of screenshots and reports;
   do not clear shared logs. Leave a requested preview visible. Close only
   disposable resources you created, not an existing dev server or user tab.

### Hand sign-in to the user

Confirm the site's origin and intended account. Pause automation and recording
before sign-in. Let the user enter credentials and complete MFA directly in the
browser, or use a supported interactive sign-in sheet. Do not promise Apple
Passwords autofill, request secrets in chat, inspect password fields or transfer
cookies. A profile separates browsing state, not agent privileges. Resume only
on confirmation, using a non-sensitive signed-in indicator. Stay within the
requested task even if the account permits more.

## Reconnect to an agent

Distinguish a live terminal from saved history. For a normal running agent,
locate its existing surface and offer its ref; focus it only on request. For
cmux-managed local tmux, inspect `cmux local-tmux list --json` and confirm
`cmux local-tmux status "$name" --json` against the project, live state and
clients. Prefer `--id` with the registry UUID if names are ambiguous.

An active tmux session may contain only a shell. Confirm the intended agent is
still running before sending input; do not infer that from `live` alone.

- For CLI interaction, give the user `cmux local-tmux attach "$name" --headless`
  to run in their own interactive terminal, not the agent's tool shell.
- For a GUI client, use `cmux local-tmux attach "$name" --workspace "$ws" --focus false`
  and verify the client and workspace. Avoid concurrent input. Detach just your
  client when done; do not close the session or detach other users.
- If the process is gone, say so. `cmux vault sessions --folder "$repo"` can
  locate history, not prove liveness. Starting, resuming or forking a session
  is a different action; do not substitute it for attaching.

## Publish useful progress

Check existing hooks and `cmux list-status --workspace "$ws"` first. For a
long task, choose a task-specific key and update it with
`cmux set-status "$key" "$summary" --workspace "$ws"`. Verify it in the same
workspace. Clear only that key with `cmux clear-status "$key" --workspace "$ws"`
when finished. Avoid duplicate notifications if hooks already announce the
same event. For a requested alert, target its source explicitly:
`cmux notify --workspace "$ws" --surface "$src" --title "$title" --body "$summary"`.
Use a short, non-sensitive message. CLI acceptance does not prove delivery.

## Change settings or sidebars

- Use `cmux config paths`, `cmux config get` with the specific key and the
  installed schema to distinguish defaults, Settings and file overrides. Resolve
  symlinks before editing; change the source without replacing the link. Preserve
  JSONC comments, unrelated bindings and existing user edits.
- Validate the edited file with `cmux config validate --scope global --path "$file"`
  or the project scope as appropriate. Reload with `cmux reload-config` only on
  success and check the effective value. If validation fails, correct your edit
  before applying it.
- Distinguish the native workspace list from custom JavaScript sidebars. Check
  `cmux right-sidebar mode` and the requested side. A glyph override is not a
  layout control. If unsupported, explain the tradeoff instead of replacing a
  native list, losing grouping or changing the app build without agreement.
- Include the activation step in a change plan: only after
  `cmux sidebar validate "$name"` passes, run `cmux sidebar reload "$name"`.
  Reload can affect other valid sidebars too. For a requested right panel, use
  `cmux right-sidebar set custom "$name" --workspace "$ws" --no-focus`.
  Check the actual UI, including relevant hover, selection and empty states.
  Capture just the panel with
  `cmux shot --window "$win" --region "$rect" --json`, using the target
  window and its panel bounds in points (`x,y,width,height`). Inspect the image; a
  successful reload cannot prove alignment.

## Report the result

Name the target, what changed, what you observed and any remaining user action.
Include a safe preview path or exact attach command when useful. Separate
verified results from proposed commands and explain blocked checks.

Examples follow the [cmux CLI contract](https://github.com/manaflow-ai/cmux/blob/12023d89f/docs/cli-contract.md)
and cmux 0.65.2 help. Prefer the installed version's help for available flags.
