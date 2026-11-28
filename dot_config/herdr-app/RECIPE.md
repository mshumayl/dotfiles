# Herdr layout

A dark gruvbox-material layout for running many Claude Code agents on this computer and on remote machines. Spaces and agents run down a 268 px left sidebar. Tabs sit in a bottom bar, like nvim's, next to live machine stats, Claude usage limits and the icons of the notes and the brief. Four tools:
- a diff panel that shows a change as files, as review steps grouped by Claude, or as call trees of the C# and Go functions it changes;
- a notes window, with a per-task "comms" file shared with the agent;
- a one-key brief of the shown tab's work: its PRs with checks and review, the comms file's open items, and each agent's last reply;
- a key that copies the focused terminal's last command and its output.

Every tool works on the shown tab's machine, whether that is this computer or a remote one. It needs Herdr 0.1.17 or later. The PR lists, review rounds, decisions and session forking are optional integrations, described last.

## Design rules

The look follows nvim: flat, square, text-sized, with no pixel spent on decoration. Every measurement below comes from these rules; anything added later must follow them too.

- **Square and flat.** Radius 0 on panes and windows. Separation is a 1 px line, never padding or a gap.
- **One bottom bar.** Tabs and every meter share a single 26 px row, like nvim's tabline and statusline. There is no top bar and no status bar.
- **No per-pane chrome.** Panes have no header, title bar or border of their own. Splits are a 1 px gap, and one 1 px `accent` border frames the whole terminal area.
- **Text-sized rows.** Sidebar, panel and diff rows are 20–22 px, icons 11–14 px, labels 10.5–13 px. The picker popup is the exception: 32 px rows.
- **Hidden until asked for.** Tools open on a key or an icon and are hidden otherwise: the right panel starts hidden, and the notes and brief are windows.
- **New things go into an existing row first.** A row of its own has to be earned: the meters take a second row only when the tabs need the room.

**Removed from Herdr's shipped `main` layout:**
- the root's 1 px `border` divider; the main column's `accent` border separates instead;
- the 42 px top tab bar (`tabs`, pill-shaped tabs), now the bottom bar;
- the 28 px status bar (`workspace-status`), now part of the same bottom bar;
- the 69 px sidebar footer (`workspace-chrome` with `footer: true`);
- the 30 px header on every pane (the `pane` mod), and each pane's own border and accent focus border;
- the work area's 8 px padding, the 8 px gaps between panes, and the 10 px pane corners.

This gives the terminals about 74 px more height with one pane, about 39 px more for each pane stacked below it (its 30 px header, 2 px of border, and a 1 px gap instead of 8), and 16 px more in each direction from the padding.

## Configuration

Values a build must make constants at the top of the file that uses them, never inline:

| Constant | Default | Used by |
|---|---|---|
| `NOTES_DIR` | `~/notes` | notes (personal page) |
| `COMMS_DIR` | `$NOTES_DIR/agents` | notes, notes-agents-*, tab-brief |
| `PR_LISTS_DIR` | `$COMMS_DIR/prs` | claude-prs, tab-brief (optional PR lists) |
| `CHECKOUTS_GLOB` | `~/dev/*/` | tab-brief (main checkouts, matched by `origin`) |
| `LEDGER_NAME_FILE` | `~/.config/herdr-brief/ledger` | tab-brief (optional decisions) |
| `DOC_FOLDERS` | `docs`, `doc`, `documentation`, `openspec` | nvim-diff |
| `SYNC_BOX` (else `git config herdr.syncbox`), `SYNC_BOX_DEST` | none, `.local/bin` (under the box's home) | scripts/sync-box.sh |
| `MAX_STEPS` | 5 | nvim-diff |
| `SAMPLE` | 256 chars | nvim-diff (each end of a hunk that its key hashes) |
| `JOB_SECONDS` | 600 | nvim-diff (watchdog on a grouping job) |
| `MAX_DIFF_CHARS`, `MAX_HUNK_LINES` | 120000, 120 | nvim-diff (diff text sent to Claude) |
| `MAX_TASK_CHARS`, `MAX_PROMPTS`, `MAX_PROMPT_CHARS` | 8000, 25, 1200 | nvim-diff (task text sent to Claude) |
| `MAX_HIGHLIGHT` | 400000 chars | nvim-diff (largest patch passed to delta) |
| `MAX_GUESSES` | 3 | herdr-calls (functions a call may link to by name alone) |
| `RUN_GAP` | 4 h | tab-brief (optional review rounds) |
| `HISTORY` | 5000 lines | nvim-tabs copy-last (terminal history read) |
| `LAST_DIR` | `~/.cache/herdr-last` | herdr-shell.zsh, copy-last |
| `LIMITS_DIR` | `~/.cache/claude-code/rate-limits.d` | status line, usage-bars |
| `RECENT` | 6 h | usage-bars (other sessions listed in a tooltip) |
| `EVERY`, `LIMITS` | 10 s; CPU 70/90 %, memory and disk 80/90 % | sys-stats |
| `SESSIONS_MS` | 5000 | nvim-agents (Claude Code session lookup) |
| `FALLBACK` | 60 s | nvim-spaces (git re-check of repos in view) |
| `SLACK` | 48 px | nvim-tabs (extra room before the meters move back beside the tabs) |

## What you see

**Look.**
- **Theme:** set in `settings.json`, not on the layout: `"theme": "gruvbox-material-dark"`, `"appearance": "dark"`. The layout root sets no theme, colours or fonts. The accent `#ddc7a1` is the theme file's own `colors.accent`.
  - `themes/gruvbox-material-dark.json`: background `#1d2021`, foreground `#d4be98`, selection `#3c3836`, cursor `#d4be98`, `colors: { "accent": "#ddc7a1" }`. ANSI: `#504945 #ea6962 #a9b665 #d8a657 #7daea3 #d3869b #89b482 #d4be98 #7c6f64 #ea6962 #a9b665 #d8a657 #7daea3 #d3869b #89b482 #ddc7a1`.
  - `themes/gruvbox-light.json` (background `#fbf1c7`, foreground `#3c3836`, selection `#d5c4a1`; ANSI `#fbf1c7 #cc241d #98971a #d79921 #458588 #b16286 #689d6a #7c6f64 #928374 #9d0006 #79740e #b57614 #076678 #8f3f71 #427b58 #3c3836`) and `themes/gruvbox.json` (gruvbox dark, background `#282828`) are in the folder, but nothing selects them. The diff panel's line backgrounds and syntax colours are fixed dark-theme hex.
- **Font:** `settings.json` sets `font` and `ui_font` to "Iosevka Light", `font_ligatures: false`, and `zoom` 1.2.
- **Window:** `titlebar: "none"`, macOS traffic lights at `[12,16]`, root background `canvas`, `terminal_padding [14,12]`.
- All px below are at zoom 1.

**Left sidebar** (268 px; min 44, max 480; not resizable by divider). The column paints `chrome`; its three blocks paint `background` over it.
- **Brand strip.** 46 px, empty, `window_drag`, room for the traffic lights.
- **Spaces** (weight 1, min 90).
  - Header: 26 px, "Spaces", 11.5 px, `dim`.
  - Rows: 22 px, 1 px `input` line under each. The shown space is filled `accent` with `accent_foreground` text.
  - Each row shows the name (13 px, max 150 px) and a right-aligned `dim` tail "repo · branch". The repo is left out when the name says it; the branch is left out when it equals the name or is main/master.
  - Then `↑N` ahead in `ansi2`, and the space number (11 px `dim`).
  - **Machine headers** (22 px, 11 px `dim`; a 2 px `input` line above each but the first), once a remote machine exists. Each shows:
    - a server icon (remote) or monitor icon (this computer), at 13 px;
    - the name or "This computer", and the state when not connected (`asleep` when unknown);
    - when the machine was rebuilt, `rebuilt ·` and "Connect" (the header's only row then); when connected, a `+` button;
    - a 6 px dot (`ansi2` connected, else `dim`), and an 11 px fold chevron.
  - Remote machines come first by name, this computer last. A machine with no spaces shows a "New space there" row; one still loading shows "Loading…".
- **Agents** (weight 1, min 90, 1 px `border` line on top).
  - Header: 30 px, "Agents" (11.5 px `dim`), and a 14 px sort icon: clock = Priority, layers = Grouped by space.
  - Rows: 22 px, 1 px `border` line under each. Fill is `accent`+`40` when focused, `blocked`+`26` when blocked.
  - Each row shows:
    - in Priority view and on pinned rows, a 13 px server or monitor icon (`dim`) for the agent's machine first;
    - the name: a Claude Code session's `/rename` name, else the first 3 characters of its session id; for other agents, the tab name or title; `muted` when idle and not focused;
    - in Priority view and on pinned rows, `· <space>` in `dim`;
    - a fold chevron (with the count when folded) when it has sub-agents;
    - the time since the last state change (`<1m`/`Nm`/`Nh`/`Nd`, 11 px `dim`);
    - a status mark and a number (11 px `dim`).
  - Group headers: 24 px, 11 px; clicking one folds the group. Priority view: "Pinned", "Needs you" (`blocked`), "Done" (`done`), "Working" (`working`), "Idle" (`dim`), each with its count. Grouped view: one header per space, in sidebar order.
  - Panes running an agent that reports no status (a Claude Code session whose OSC 7501 reports stopped, or a background session shown with `claude attach`) get a row too, with a `?` mark, grouped with the idle ones.
  - Sub-agents are tree rows indented 39 px, 12.5 px text, with 1.5 px `input` tree lines.
  - With no agent, the list says "No agent status yet. …".
  - Below 160 px wide the sidebar draws a rail: Spaces rows show a number and `●`/`·`; Agents rows show a number and the status mark (blocked as `!`); a `»` button at the bottom restores `shared("sidebar.width")` (268 when unset).

**Main column.** A 1 px `accent` border around the terminals and the bottom bar.
- **Pane frame:** background `background`, radius 0, gap 1, `lone: true`, no header.
- **Bottom bar** (26 px, `chrome`). When the tabs need more room than the meters leave them, the meters move to a 26 px row of their own above the tabs (`stats-row`, an empty `chrome` filler then the same four meters); they move back once the tabs have their width plus `SLACK`. Left to right:
  - **Tabs** (fill, `window_drag`). Cells are full height and 12.8 px. The active tab is `accent` with `accent_foreground`; others are `raised`.
    - Each cell shows the program icon (14 px; its agent's, else the first pane's), the pane count when split, the name (max 170 px; ` Z` when zoomed), and an 8 px status slot.
    - The name: a tab someone named keeps its name. An unnamed tab running Claude Code shows the session's name as the agents list does (`shared("agents.sessions")`). Other unnamed tabs show their program's name.
  - **sys-stats** (250 px, 11.8 px text): CPU, memory and disk of the shown space's machine.
    - Each is a 13 px `dim` icon plus `used/total`: `3.2/10` busy cores, `18.2/32.0G`, `0.4/1.8T`. Busy cores always have one decimal; memory and disk numbers under 100 have one decimal, in G, or T from 1024 G.
    - Colours go `foreground` → `ansi3` → `blocked`. Thresholds: CPU 70/90 %, memory and disk 80/90 %.
    - Before the first reading it shows `…`, and `stats unavailable` when the look failed.
  - **notes** (52 px): a notebook icon and a message icon, 13 px. Each is `dim`, or `foreground` while its page is open.
  - **tab-brief** (26 px): a 13 px file-text icon, `dim`, or `foreground` while the brief is open.
  - **usage-bars** (420 px, 11.8 px text):
    - A keep-awake lock: closed on `accent` when on, `lock-open` in `dim` when off.
    - Then `5h` and `week`, each a label on `raised` and a 10-cell `█` bar (10 % a cell). Filled cells are `accent`, `ansi3` from 70 %, `blocked` from 90 %; empty cells are `selected`.
    - Then `NN%`, and the time to reset in `dim`: `2h 10m` under a day (`Nm` under an hour), else `Thu 14:00`. An expired window shows an empty bar and `—`.
    - Without any reading: `Claude usage: waiting for data`.

**Right panel.** Hidden by default; 368 px (min 280, max 900). A stack of the shipped `files` mod and the diff panel.

**Diff panel** (`nvim-diff`).
- **Header**, two rows on `chrome`:
  - **Branch row** (22 px, 11 px text): the branch, truncated (whole in its tooltip), then `vs <target>` in `muted` in branch mode.
  - **Toggle row** (30 px): two 28 px icon toggles, each showing its current state.
    - Mode: file-diff = uncommitted, pull-request = branch.
    - View, cycling: files icon, steps icon, calls icon (`calls.svg`, a small tree).
    - Then the pinned folder (if this tab has one), `N files`, `+add` in `ansi2` and `−del` in `ansi1`.
- **Files view.** A plain scrolling list of 22 px rows, height `max(44, min(files×22, 40 % of panel))`.
  - Each row: a status letter (A `ansi2`, D/U `ansi1`, M `blocked`), the folder in `dim`, the filename, `+n` in `ansi2` and `−n` in `ansi1`.
  - The open file's row is `accent`. At most 1000 files load; past that a note says "Showing the first 1,000 changed files".
- **Steps view**, top to bottom:
  - **Steps bar** (24 px, `chrome`): `<model> ▾`, then `generate`, `regenerate` or `cancel`, then a status line. The status reads `reading the task with haiku · 3s` then `grouping with haiku · 12s` (`working`), `rule-based grouping · generate for Claude's` (`dim`), `grouped for an older diff (haiku) · regenerate` (`ansi3`), `haiku · $0.012 · from PR, commits, 4 prompts` (`muted`), or the error (`ansi1`). Claude's one-sentence summary follows in 12.5 px.
  - **Step list:** each row is a `✓`/`○` tick, the number, the title, flag tags and `<n>f +a −d`, with a "why" line under it. It is as tall as its rows (25 px, 44 with a why line) up to 45 % of the panel, or the height dragged.
    - Flags are bordered tags: behaviour `ansi3`, schema `ansi5`, security/risk `blocked`, api `ansi4`, perf `ansi6`.
    - Other tags: `off task` `blocked`, `partly` `ansi3`, `skim` `dim`.
  - **Resize border** (6 px `chrome`, 2 px `input` top border): the drag handle between the list and the diff.
- **Calls view**, top to bottom:
  - **Calls bar** (24 px, `chrome`, 1 px `border` under it): `callers first ↓` or `callees first ↑`, then `follow ●` / `follow ○`, then a status line in `muted`: `14 functions · 9 calls · 2 by name only (?) · 1 unlinked · 812 ms`, plus `no parser for <lang>` and `N errors (see the log)` when they apply. It reads `reading the calls…` in `working` while the analysis runs, turns `ansi3` when a parser is missing or files failed, and shows a failed run's error in `ansi1`.
  - **Tree:** a virtual list of 20 px rows, as tall as its rows up to 45 % of the panel, or the height dragged on the same border as the step list.
    - **Sections** (bold `muted` title on `chrome`, the count in `dim`, a `▾/▸` chevron), in order: "Entry points" (callers first) or "Innermost changes" (callees first), "Wiring", "Standalone changes", "In call cycles", "Tests" (folded), "Test helpers" (folded), "Removed", then "Outside functions" (changed code in no function, open), "Docs" (changed files `isDoc` picks out, folded) and "Generated code" (folded).
    - **Function rows:** tree guides, one 14 px column per level, drawn as 1 px lines (`│`, `├`, `└` shapes) in `ansi4`, `ansi5`, `ansi8` by level, repeating. The parent's chevron takes its level's colour.
    - The name is coloured by what happened to the function: new `ansi2`, changed `ansi3`, removed `ansi1`. A constructor reads `new Name`. The owner follows in 11 px `dim`: Go `package.Type` (the package as written), C# the type.
    - Badges in 11 px: `×N` (`dim`, functions merged into one concept: an interface method, its implementation and test fakes), `?` (`ansi3`, linked by name only), `✓N` (`ansi2`, tests calling it), `←N` (`ansi4`, more than one caller), `+a` `ansi2`, `−d` `ansi1`.
    - A repeated function is an italic `dim` reference row: `↑ Name (shown above)`, or `↻ Name (calls back up)` in a cycle.
    - **File rows** (in the last three sections): the path, `+a`, `−d`.
    - The selected row is filled `accent` with `accent_foreground`.
  - **Diff:** the selected function's lines only, under a header row `Owner.Name · path:line`, with ` (removed)` for a removed function. A file row shows that file's lines outside functions, under `path · outside functions|docs|generated`.
- **Diff lines.** The terminal font at 11 px, in a virtual list of 20 px rows, at most 1500 lines a file (3000 rows a step or function) and 4000 characters a line.
  - Each row: a 30 px line number in `dim`, then delta-coloured text. Added rows have background `#32361a`, removed rows `#3c1f1e`.
  - Hunk rows are `raised`, with `▾/▸ @@…`.
  - In steps view each file gets a `chrome` header row: a viewed mark (`✓`/`○`), a fold arrow and the path.

**Notes window.** A window overlay at 0.5 × 0.6 of the window, `frame: "none"`, with a 1 px `accent` border.
- **Title bar** (26 px, `chrome`, 11.5 px, 1 px `border` under it): page cells `notes` and `agent` (the shown one `foreground`, the other `muted`), then a `dim` title (`notes · this computer`, or `agent · <machine> · <path under COMMS_DIR>`), then `×`.
- **Below:** the page's nvim, a live terminal.

**Tab brief.** A window overlay at 0.55 × 0.65, `frame: "none"`, with a 1 px `accent` border and 12.5 px text.
- **Header** (28 px, `chrome`): `brief`, then `<tab> · <machine>[ · gathering…]`, then the buttons `summarize`, `refresh` and `×`.
- **Sections** (11 px `dim` titles):
  - **WHERE:** repo and branch.
  - **PULL REQUESTS**, one row per PR: open PRs of the tab's branches first, then other open PRs, then merged or closed ones.
    - The label `<repo> #<n>` (150 px, weight 600), the repo less its owner's name as a prefix (`acme/acme-console` → `console`), and the ticket id (78 px `dim`; regex `[A-Z][A-Z0-9]+-\d+`, case-insensitive, upper-cased, from the title or branch).
    - A state chip: `open` `ansi4`, `draft` muted, `merged`/`closed` dim. A `this branch` chip in accent.
    - On open PRs, checks: `✓ 12` `ansi2`, `✗ 2 of 14` `blocked`, `… 3 of 14` `ansi3`.
    - On open PRs, review: `approved` (`ansi2`), `changes asked` (`blocked`) or `review needed` (`ansi3`).
    - `+a` `ansi2`, `−d` `ansi1`, and `↗`, which opens the PR.
    - On open PRs, a 12 px purpose line.
    - With no PR: "None on these branches or the agents' PR lists".
  - **OPEN ITEMS:** `○ item`, from the comms file's `- [ ]` lines.
  - **AGENTS:** status word (`working`, `blocked` coloured, else `dim`; `gone` when the agent ended), the session's first 3 characters, and the first line of its last reply (200 chars).

**Picker** (`cmd-k`). A popup at the top (40 px down), 640 wide and 0.8 high, background `popover`, 18 px padding.
- **Top:** a 15 px "Go to…" title with `Esc` at the right, then a 36 px input (radius 9) with a 1 px `accent` border.
- **Space headers:** an 18 px badge (radius 5) with the space's initial in white. Its colour is the space's `shared("space.colors")` entry mapped to fixed hex: `ansi6` `#22a99a`, `ansi3` `#e3814f`, `ansi4` `#5b8def`, `ansi5` `#8b7cf6`, `ansi2` `#3fae6a`, `ansi1` `#d9649a`; a space named `~` is `dim`.
- **Tab rows** (32 px, radius 7): a status glyph, the name, "needs you" or "finished", and the agent programs with `+N` sub-agents. It opens on the shown tab.
- **Last:** an "earlier: N quiet spaces" fold, then `+` action rows. The list shows at most 320 px and scrolls.

## How it behaves

**Agent statuses.**

| Status | Agents list | Tab cell | Picker | Spaces rail |
|---|---|---|---|---|
| working | 12 px spinner svg `.spin(900)` in `working` | braille frames `⠋⠙⠹⠸⠼⠴⠦⠧⠇⠏` at 90 ms | spinner | `·` |
| blocked | "Needs you" pill (18 px, 10.5 px semibold, `blocked`+`26`) in Grouped view and on pinned rows; a 14 px `!` square on `blocked`+`26` in Priority view and the rail; row tinted | `+` in `blocked` | `●` needs you | `●` `blocked` |
| done | 7 px dot in `done`, kept in Done until you leave the agent | `+` in `done` | `●` finished | `●` `done` |
| idle | 7 px ring, 1.5 px `idle` border | empty | `○` | `·` |

On the active tab's cell the marks take `accent_foreground`.

**Sidebar.**
- **Spaces:**
  - Click selects; right-click opens the shipped `menu` popup.
  - Drag reorders within a machine: the source dims to 0.5 and a 2 px `accent` line marks the drop (`space.move`).
  - Click a machine header to fold it (localStorage). `+` runs `space.new {machine}`; "Connect" runs `hc machine rm` then `hc machine add`.
  - Each space gets the least-used colour of `ansi6, ansi3, ansi4, ansi5, ansi2, ansi1`, kept in `shared("space.colors")`; a space named `~` gets none. The picker draws these colours.
  - The git tail comes from `git --no-optional-locks -c core.fsmonitor=false status --porcelain=v2 --branch` on the space's machine, where the space's first terminal is now. A 250 ms due-check re-runs it for a new place, after a command or an agent's turn ends there, and when a machine comes back. It also refreshes on `watchFolder` for local repos, and every 60 s as a fallback for repos in unfolded machines while the window is in front.
  - Machines are re-listed (`hc machine ls --json`) every 15 s.
- **Agents:**
  - Click runs `pane.focus`; a sub-agent row runs `terminal.peek`. Hovering swaps the duration for a pin button (`terminal.pin`).
  - The sort popup (200 × 140, "Sort agents") writes `shared("agents.sort")`. `setAgentOrder` keeps `cmd-]` and `cmd-[` in list order, pinned agents first.
  - Priority view sorts by urgency (blocked, done, working, idle; a parent takes its most urgent sub-agent's), then by the latest state change.
  - Durations redraw every 30 s. State-change times are kept in localStorage.
  - Session names come from `hc get <addr>` (foreground pid) and `~/.claude/sessions/<pid>.json` on the agent's machine, every 5 s. A name shows only when `nameSource` is `user`. The result is shared as `shared("agents.sessions")` for the tab bar, written only when it changes.

**Tabs.**
- Click selects; double-click runs `tab.rename`; dragging runs `tab.move`; right-click opens the menu; the scroll wheel cycles tabs.
- The right panel is remembered per tab (localStorage `panels`), and new tabs start with it closed.
- `ctrl-\ g` (`nvim-tabs.toggle-diff`) shows or hides the panel on the diff. `ctrl-\ d` (`nvim-tabs.focus-diff`) shows it and gives it the keyboard: the tab bar sets `shared("nvim-diff.focus")` to the time, and the panel, seeing a new value, focuses itself (a hidden panel gets no commands).
- **`ctrl-\ y` (`nvim-tabs.copy-last`)** copies the focused terminal's last command and its output to the Mac's clipboard, on either machine:
  - The terminal's zsh records the command (`commands/herdr-shell.zsh`, below) in `LAST_DIR/<terminal id>`, and on finishing writes `<exit code> <prompt lines> <prompts shown since>` to `<id>.end`.
  - The mod reads both files on the terminal's machine, then the terminal's text (`hc read <addr> --lines HISTORY --json`).
  - The output is the lines after the one the command was typed on (matched by the command's last 40, 16 or 6 characters, ending the row or followed by a right-hand prompt of two or more spaces), down to the next line starting with the same prompt prefix, less the prompt's other lines. Without a prefix (the command wrapped), the prompts at the bottom are counted off.
  - It copies `$ <command>`, the output, and `(exit N)` when non-zero, with `pbcopy`, and toasts `<command> · N lines` (` · exit N` when non-zero). Toasts also cover: no terminal focused, no command recorded (a shell started before the hook needs `exec zsh`), still running (`.end` empty), command not found in the history.
- When any terminal gets a new `herdr.diff` label, the tab bar opens the diff panel for that terminal's tab: at once if the tab is shown, else when it's next shown. The tab bar does it because a hidden panel's mod gets no commands.

**Diff panel.**
- **Which folder:** the tab's pin, else the focused pane's `cwd`, on that pane's machine. It refreshes every 10 s, and on `watchFolder` for local repos.
- **Modes:**
  - **uncommitted:** the working tree against HEAD, untracked files included.
  - **branch:** `merge-base(target, HEAD)..HEAD`. The target is the repo's saved base, else `origin/HEAD`.
  - Mode, view and model are global; bases are per repo.
- **Loading:** a change of folder, mode or target (a tab switch) clears the panel and starts a load at once; an older load still running drops its result.
  - In steps and calls views, git first fingerprints the whole diff on the repo's machine (`SIGNATURE`: the diff, plus untracked files' contents in uncommitted mode, piped to `git hash-object --stdin`). An unchanged fingerprint skips fetching and parsing the diff on the 10 s refresh.
- **Files view:** the first file opens on its own; clicking a file row opens it, and clicking the open one closes it. Clicking `@@` folds the hunk. Untracked files show as all-added lines.
- **Steps view:**
  - **Hunk keys.** Every hunk gets a key that survives position shifts: a hash of its path, line count, text length, and its first and last `SAMPLE` characters.
  - **Rule-based grouping until you generate.** Order: schema and migrations, then source folders, then tests, then config, lockfiles and generated files (marked skim), then docs. At most `MAX_STEPS` steps, plus a docs step.
  - **Generate** runs headless Claude on the repo's machine as an `hc run --no-parent --no-notify --rm --bg` job, with a `JOB_SECONDS` (600 s) watchdog:
    - The job folder is `~/.cache/herdr-diff-steps/<diff hash>-<model>`: `system.txt`, `schema.json`, `prompt.txt` and `run.sh`, written through `exec` in 60000-char pieces. The job writes `out.json`, `err.txt` and then `code`; the panel polls for `code` every 2 s, then removes the folder.
    - Command: `claude -p --output-format json --tools "" --no-session-persistence --strict-mcp-config --setting-sources "" --disable-slash-commands --model <haiku|sonnet|opus> --json-schema … --system-prompt …` (`claude` from `PATH`, else `~/.local/bin/claude`). Clicking `<model> ▾` cycles the model; haiku is the default.
    - Context it sends, clipped to `MAX_TASK_CHARS` (8000) in all:
      - the PR number, title and body (`gh pr view`);
      - `git log --no-merges base..HEAD` (4000 chars);
      - the Claude Code prompts typed since the base commit, from the transcripts of sessions started in that repo and of the shown space's Claude Code agents on that machine: the first prompt plus the last 24, 1200 chars each. Slash commands, tool results and Claude Code's own notices are left out.
    - The diff after it: each hunk under `### h<n> <path> <@@ header>`, cut to its first 100 lines past `MAX_HUNK_LINES` (120); past `MAX_DIFF_CHARS` (120000), hunks keep only their heading.
  - **Docs never reach the model.** `isDoc` is path-only: `.md/.mdx/.markdown/.rst/.adoc`, or any folder named in `DOC_FOLDERS`. Docs get their own last step, and a docs-only diff is grouped without Claude.
  - **The answer is fitted by hunk keys.** Unknown hunks go to "Changed since the grouping"; a diff-hash mismatch shows the stale note. Ids the model placed twice keep their first step; unplaced ids go to "Not placed by the model".
  - **Ticks and folds:** clicking a step's tick marks it reviewed. Clicking a file row folds it, and clicking its `✓` (left 24 px) marks it viewed and folds it. The viewed mark is keyed by the file's hunks, so a new edit clears it.
  - **Resizing:** drag the resize border to resize the list, between 25 px and panel − 120 px. Double-click resets it.
- **Calls view:**
  - **Analysis:** `herdr-calls <root> <old> <new|->` runs on the repo's machine (`~/.local/bin/herdr-calls`), once per diff fingerprint. Branch mode passes `merge-base HEAD`; uncommitted passes `HEAD -` (the empty tree when there is no HEAD).
    - It is an nvim Lua script (`nvim --headless -l`) using nvim-treesitter's `c_sharp` and `go` parsers from that machine's nvim data folder. It batches `git diff -U0` and `git cat-file --batch`, and parses both sides of every changed `.cs`/`.go` file.
    - A function is added (only on the new side, or every line of it added), deleted (only on the old side), or modified (a changed line falls inside it). Files saying `Code generated … DO NOT EDIT` or `<auto-generated` in their first 2000 characters are listed, not parsed.
    - A call links by its receiver's declared type: fields, properties, parameters, locals, `foreach` variables, casts, `this`/`base`, `var x = new T()`/`T.Create()`, `GetService<T>()`/`GetRequiredService<T>()`/`GetInstance<T>()`/`Resolve<T>()`, `using static`, base types, method return types (unwrapping `Task<T>`, `ValueTask<T>` and `Func<…, T>`); in Go, receivers, parameters, `var` specs, `x := T{}`/`NewT()`, struct field types (through embedded structs), and package imports. A type outside the changed set is looked up with one `git grep` of the repo's declarations, and its files parsed on demand.
    - A call whose receiver can't be typed links by name only (marked `guess`) when at most `MAX_GUESSES` changed functions share the name, and never for universal names (`Error`, `String`, `Close`, `Dispose`, `ToString`, …); otherwise it counts as unlinked.
    - It also scans the old versions of modified functions and removed functions' own bodies, so a removed function sits under the callers it had.
    - It prints JSON: `functions`, `calls {from,to,line,guess,old}`, `generated`, `unlinked`, `missing` (parsers), `errors`, `phases` (ms by phase), `ms`. About 1.4 s for a 30-commit branch of a large C# repo.
    - Wiring functions (outside test files, in a path with `Ioc`, `DiSetup`, `Startup`, `DependencyInjection` or ending `Program.cs`, or `Register*`/`Configure*` functions in a `Container` path) get the "Wiring" section. Tests are C# methods with `[Fact]`, `[Theory]`, `[Test]`, `[TestMethod]` or `[TestCase]`, and Go `Test*` functions in `_test.go` files. Test files are Go `_test.go` and C# paths with `Test.`/`Tests.`/`Test/`/`Tests/`.
  - **Concepts** (`calls.js`): functions one caller reaches by the same name, over typed links only, merge into one row (`×N`). A test fake's edges from production code, and production code's edges into test files, are skipped. Tests and test helpers fold into their own sections.
  - **Order:** callers first puts entry points (by how much they reach) at the top; callees first (`r`) puts the innermost functions first, as a stack trace reads. A function seen twice becomes a reference row; a cycle shows `↻`.
  - **Keys** (once the panel has the keyboard, `ctrl-\ d` or a click): `j/k` or arrows move, `l`/`h` open or close a node (or go to the child or parent), space folds, Enter opens in nvim with the keyboard, `r` flips the order, `f` toggles follow, Esc gives the keyboard back to the pane it came from (else the nvim it moved).
  - **Mouse:** a click on the chevron folds; elsewhere it selects; Cmd+click opens in nvim.
  - **Follow** (`follow ●`, saved): moving the selection moves an nvim in the shown tab that is inside the repo to the function's first changed line, while the keyboard stays in the panel. One jump runs at a time and the latest selection wins. A removed function has nothing to open.
  - **Jumping into nvim** uses the nvim's socket (found from the pane's pid), with `--remote-send` keys that leave terminal mode, `:edit` the file only when it isn't the current buffer, set a jump mark (`m'`), then `cursor(N,1)` and `zz`.
- **Cmd+click a line:** if an nvim in the shown space is inside the repo, it jumps there the same way, and that nvim gets the keyboard. Otherwise it opens `nvim +N <file>` in a new tab named after the file.
- **Cmd+Shift+click** copies a GitHub permalink, `blob/<sha>/<path>#L<n>`, at the commit that holds the line, and opens it if a remote branch has that commit. An uncommitted added line copies `<path>:<line>`.
- **`herdr-diff [folder] [--uncommitted|--branch] [--base <ref>|auto] [--files|--steps|--calls]`** (or `--follow`) points the panel at a folder from any terminal, including a remote machine's:
  - It finds its own terminal: the one on this machine whose shell or foreground program is an ancestor of the script, else (a Claude Code background session) the one started with `attach <first 8 of CLAUDE_CODE_SESSION_ID>` or `--resume <id>`.
  - It labels that terminal `herdr.diff={"id","folder","root","base","mode","view"}` (or `{"id","follow":true}`). `--base` must be a commit in the repo, else it exits 1.
  - The panel applies the request to that terminal's tab (its `herdr.tab` label) and answers with `herdr.diff.ack="<id> ok"` or `"<id> <error>"`.
  - The script polls every 0.25 s for up to 15 s and prints `Diff panel: <folder> (<mode>), base <ref>`; a refusal exits 1. Without an answer it prints the same line with `(sent; the panel takes it when this tab is next shown)` and exits 0.

**Notes.**
- **Personal page:** one local nvim on `NOTES_DIR`. Agents never read it.
- **Agent page:** the shown tab's comms file, on that tab's machine, named by `commands/notes-agents-path <folder> [session]`. The notes window, the tab brief and the hooks all call it, so they agree.
  - **Which folder:** with a session id, the last `"cwd"` its transcript recorded (`~/.claude/projects/*/<id>.jsonl`, last 200 lines). That follows an agent started in `~/dev` or the main checkout into a worktree. Without one, or before the transcript has one, the folder given.
  - **In git, on a branch of its own:** `COMMS_DIR/<repo>/<branch>.md`. `<repo>` is the basename of the `--git-common-dir`'s parent, so worktrees share it. Without a session, the default branch gets this form too, and a detached checkout gets `<repo>/detached.md`.
  - **With a session, outside git, or in a checkout of the default branch** (`origin/HEAD`, else `main` or `master`) **or a detached one:** `COMMS_DIR/sessions/<first 8 of the session id>.md`. Those are shared ground, not one piece of work.
  - **Without a session, outside git:** `COMMS_DIR/<folder name>.md`.
  - The session of a terminal comes from `commands/claude-session`: the pid's `~/.claude/sessions/<pid>.json` (following its `parkedJobId` to `~/.claude/jobs/<job>/state.json` when the session moved into a background job), else the id after `attach`/`--resume` in its command line.
  - New files start as `## for agent\n\n## for me\n`. "for agent" is the person's asks; "for me" is the agent's review items and questions.
  - The agent is told to write one-line `- [ ] …` / `- [x] …` items of at most 100 chars. `notes-agents-hook check` can enforce it as a PreToolUse `Edit|Write|MultiEdit` hook (exit 2 with the refused lines, for files under `COMMS_DIR`), but it is not installed, so nothing enforces it.
- **Clicks** (footer icons and title-bar cells) use the window. Clicking the shown page again closes it, and closing gives the keyboard back to the pane focused before.
- **Keys use pane mode:**
  - `ctrl-\ m` / `ctrl-\ a` put that page's nvim in the top half of the focused pane, with the keyboard: `terminal.keep {place:"down"}`, then `pane.swap {direction:"up"}`, then `pane.focus`.
  - Pressing the key again runs `terminal.park`, then `hc keep <addr>` once the pane is gone.
  - Personal notes from a remote tab use the window, because a pane must be on its terminal's machine.
- **While the agent window is open,** switching tabs shows the new tab's file.
- **The nvims are kept herdr-core terminals:** `hc run [--on m] --name notes|notes-agents --label herdr-notes=personal|agent --keep --bg --no-parent --no-notify`, found again by that label.
  - Each runs `while :; do nvim …; sleep 0.5; done`, so `:q` restarts it.
  - There is one comms nvim per machine, `nvim --listen ~/.cache/herdr-notes/agents.sock`, with `autoread` and a 1 s `checktime`. It switches files with `nvim --server <sock> --remote <file>`.
- **A save tells the agents:**
  - The comms nvim's `BufWritePost` bumps its terminal's label `herdr-notes.saved=<path>|<epoch>|<n>` (`hc label notes-agents …`).
  - The mod then types `I updated our comms file.` with `hc send` into the `claude-code` agents of the tab whose file that machine's comms nvim opened last (`shared("notes.commsTab")`).
  - A busy Claude Code queues it. A `blocked` agent waits until its prompt is answered, since typed text and Enter would answer it.
- **Claude Code hook** `commands/notes-agents-hook sync` (sh and jq, no model call), on SessionStart, UserPromptSubmit and PostToolUse `Edit|Write|MultiEdit`:
  - Keeps a seen copy per session in `~/.cache/herdr-notes/seen/<session>.md`, and the file's path in `<session>.path`.
  - The work's folder is `CLAUDE_PROJECT_DIR` (where Claude Code started), else the hook's `cwd`; `notes-agents-path` then follows the session's transcript.
  - SessionStart, when the file exists, tells the agent the file's path and the rules.
  - Each prompt adds the person's changed lines, `+`/`-`, at most 40. A session with no seen copy yet gets the path, the rules and the file's first 40 non-blank lines.
  - PostToolUse starts no program unless the file is newer than the seen copy (a `test -nt` fast path). The agent's own edits refresh the copy silently; the person's edits are added to the agent's context.

**Tab brief.**
- **Opening and closing:** `ctrl-\ t` or the icon opens it; the key, Esc or `×` closes it and gives the keyboard back.
- **Gathering:** the mod reads `mods/tab-brief/brief.sh` and runs it on the tab's machine as an `hc run --no-parent --no-notify --rm --bg` job, with the tab's pane folders and, for every pane terminal and agent, `<address>|<foreground pid>|<attach or --resume id>`. It writes `~/.cache/herdr-brief/job-*` plus `.err` and `.code`; the mod polls every 2 s, up to 180 s, then removes the files.
  - Its output is NDJSON: `repo`, `agent`, `link`, `comms` and `error` lines, plus a `qc` and a `decs` line for each open PR (the optional integrations read them; brief.sh asks GitHub for Copilot reviews on every open PR).
  - `error` says `gh is not signed in on this machine` when `gh auth status` fails.
  - The mod caches the last 20 tabs in `shared("tab-brief.cache")`, so a reopen shows at once and then refreshes.
- **PRs:** each pane repository's branch PR (`gh pr view`, once per repository root), plus the PRs on the agents' PR lists.
- **summarize:** one headless haiku call on the tab's machine (same flags as the diff panel, the PRs as the prompt argument, each body cut to 2000 chars) with a schema whose `url` is an `enum` of the open PRs' URLs. It returns one sentence of at most 25 words each, kept by a hash of title+body (`shared("tab-brief.purposes")`, newest 200).
  - Without it, the purpose is the title minus its conventional-commit prefix, plus the first sentence (240 chars) of the body's first paragraph that isn't a heading, comment, table or checklist.

**Footer stats.**
- **sys-stats:** in the copy of the shown row, a 1 s timer checks whether 10 s have passed for the shown space's machine, with one check running at a time; a new machine is looked at within 1 s. Each check runs `stats.sh` (read from the mod folder) there with `exec`.
  - macOS: `top -l 2`, `memory_pressure`, `sysctl hw.memsize`. Linux: `top -b -n 2`, `/proc/meminfo`.
  - Disk is `df -Pk $HOME`.
  - Tooltips show the busiest and largest 3 processes.
  - Clicks open a tab in the shown space running the first of btop, htop or top (htop sorted by CPU or memory, top by memory for the memory click), or `du -xh -d 1 "$HOME" | sort -h | tail -20` for disk.
- **usage-bars:** at start and every 30 s it reads every reading in `LIMITS_DIR` on this computer and on each ready remote machine (the limits are the account's; most sessions run on the box), and deletes files older than 8 days (`find -mtime +8`).
  - **Readings:** the Claude Code status-line command (`~/.claude/statusline-command.sh`, on every machine) keeps one file per session, `LIMITS_DIR/<session id>.json`: `{rate_limits:{five_hour|seven_day:{used_percentage, resets_at, at}}, at, session_id, cwd}`.
    - `at` is when the session last wrote its transcript (`stat` of `transcript_path`), so about when it last heard from the API, not when the status line redrew.
    - Each window keeps its own `at`, and a window the input leaves out keeps its last value (Claude Code sometimes omits `five_hour`).
    - The file is written atomically, and only when the readings change.
  - **Each bar** shows the newest reading for its window. Its tooltip says `as of <time> from <machine>:<cwd> <session>`, and lists other sessions from the last 6 h that report a different number (another account, or one gone quiet).
  - The lock runs `nohup caffeinate -d &`, and `pkill -f "^caffeinate -d$"` to turn off (macOS). It shows on while `pgrep -f "^caffeinate -d$"` finds one, checked at start, every 30 s and after a click; it always acts on this computer.

**Keys** (all `global`). There is a tmux-style `ctrl-\` prefix layer.
- **Panes:** `h j k l` move focus, `v` split right, `-` split down, `x` close, `z` zoom.
- **Tabs:** `c` new, `n`/`p` next/previous, `shift-t` rename, `shift-x` close.
- **Spaces:** `shift-n` new, `shift-w` rename, `shift-d` close.
- **Worktrees:** `shift-g`/`shift-o`/`shift-k` new, open or remove a worktree.
- **Panels and tools:** `b` sidebar, `g` diff panel, `d` diff panel with the keyboard, `m` personal notes, `a` comms, `t` tab brief, `y` copy the last command and output, `s` settings, `shift-/` help, `shift-q` quit.
- **Jumps:**
  - `1`–`9` the Nth agent in the agents list;
  - `q` previous agent;
  - `e` the next pinned agent, in list order, wrapping round;
  - `w 1`–`w 9` space in sidebar order;
  - `w q` previous space.
- **cmd keys:**
  - Tabs: `cmd-t`/`cmd-w`/`cmd-1..9`, `ctrl-tab`/`ctrl-shift-tab` and `cmd-shift-]/[` next/previous. **`cmd-q` = previous tab** (`nvim-tabs.previous`), not quit.
  - Spaces and agents: `cmd-n` new space, `cmd-alt-]/[` spaces, `ctrl-1..9` space by Herdr's order, `cmd-]/[` agents.
  - Panes: `cmd-d`/`cmd-shift-d` split, `cmd-shift-w` close, `cmd-alt-arrows` focus, `cmd-alt-shift-arrows` swap, `cmd-shift-enter` zoom.
  - App: `cmd-k` picker, `cmd-b` sidebar, `f2`/`shift-f2` rename tab/space, `cmd-shift-p` palette, `cmd-,` settings, `cmd-/` and `cmd-shift-/` help, `cmd-shift-l` next layout, `cmd-h`/`cmd-alt-h` hide/hide others, `cmd-=`/`cmd-+`/`cmd--`/`cmd-0` zoom.
  - Worktrees: `cmd-shift-g/o/k` new, open or remove a worktree, through the shipped `worktree` dialog.
- **Terminal section:** `cmd-c`/`cmd-v` copy and paste, `alt-left/right` send `ESC b`/`ESC f`, `alt-backspace` sends `^W`, `cmd-left/right` send `^A`/`^E`, `cmd-backspace` sends `^U`. `ctrl-v` is paste image.

**Picker actions.**
- Spaces with a status come first, blocked first of all; quiet spaces fold under "earlier" (opened by a click or by typing). `ctrl-d` closes the selected tab.
- Typing filters tabs by space, tab and agent program names; `↑`/`↓` move, Enter goes, Esc closes. The wheel scrolls the list and the selection follows.
- Actions, each shown while every typed word is in its label: new tab, new space (here, and `new space on <machine>` for each connected machine), fork claude session (see Optional integrations), toggle diff panel, toggle sidebar, add machine… (the shipped `machine-add` mod).

## Built from

**Layout** `layouts/main-usage.json` (root `row`, `cloned_from: {name: "main", version: "0.1.12"}`):

```
root row  (titlebar none, traffic_lights [12,16], background canvas, terminal_padding [14,12]; no divider, theme, colors or fonts)
├─ sidebar column 268 (min 44, max 480, resizable false, background chrome)
│  ├─ brand block 46 [nvim-chrome] window_drag
│  └─ sidebar-lists column
│     ├─ spaces block weight 1 min 90 [nvim-spaces]
│     └─ agents block weight 1 min 90 [nvim-agents]
└─ work column (resizable false)
   └─ work-body row
      ├─ main-col column (border 1 accent, resizable false)
      │  ├─ main block {tab:"active", pane:{background, radius 0, gap 1, lone true}}
      │  ├─ stats-row row 26 (hidden, resizable false, background chrome; shown when shared footer.rows = 2)
      │  │  ├─ stats-fill [nvim-chrome {fill:"chrome"}]
      │  │  ├─ sys-2 250 [sys-stats {row:2}]   ├─ notes-2 52 [notes {row:2}]
      │  │  ├─ tab-brief-2 26 [tab-brief {row:2}]   └─ usage-2 420 [usage-bars {row:2}]
      │  └─ tab-row row 26 (resizable false)
      │     ├─ tabs [nvim-tabs {position:"bottom"}] window_drag
      │     ├─ sys 250 [sys-stats]   ├─ notes 52 [notes]
      │     ├─ tab-brief 26 [tab-brief]   └─ usage 420 [usage-bars]
      └─ panel column 368 (min 280, max 900, hidden)
         └─ panel-body stack (active files): files [files] | changes [nvim-diff]
```

`settings.json` holds the look the layout leaves out: theme, appearance, fonts, ligatures, zoom.

**Mods** (each `mod.json` `{"place":"none"}`, some with a `title`):
- **Clones of shipped mods** (`mod.clone`, each `cloned_from` version 0.1.12):
  - `nvim-chrome` from `workspace-chrome` (an empty `background` block; `{fill:"chrome"}` paints `chrome`);
  - `nvim-spaces` from `spaces`;
  - `nvim-agents` from `agents` (its own copy with `{sortMenu:true}` draws the sort popup);
  - `nvim-tabs` from `tabs`;
  - `nvim-picker` from `picker` (`mod.json` overlay: popup, `at: "top"`, `offset: 40`, 640 × 0.8);
  - `nvim-diff` from `changes`.
- **New mods:** `sys-stats` (+ `stats.sh`), `usage-bars`, `notes` (its own copy with `{bar:true, page, title}` draws the window's title bar), `tab-brief` (+ `brief.sh`; its own copy with `{view:true, tab, name, machine}` draws the window), and three key launchers `worktree-new|open|remove` (`mod.json` overlay: popup 1 × 1). Each launcher closes its own overlay, then opens the shipped `worktree` dialog for the focused space and folder: `new` 460 × 280, `open` 560 × 480, `remove` 440 × 260.
- **Extra modules:** `nvim-diff/steps.js` (hunk parsing, keys, rule-based steps, the Claude schema, prompt and job script), `nvim-diff/calls.js` (concepts, sections, tree rows, a function's lines), `nvim-tabs/copy-last.js` (`cut` and `copyLast`).
- **`nvim-diff/mod.json`** has `"focusable": true`, so `pane.go` and `ctrl-\ d` can give it the keyboard. Its mod commands: `focus`, `mode:uncommitted|branch`, `view:files|steps|calls`, `generate` (steps view only).
- **Mod commands from keys:** `nvim-tabs.{previous, space-N, toggle-diff, focus-diff, copy-last}`, `nvim-agents.{agent-N, previous, next-pinned}`, `nvim-spaces.previous`, `notes.{personal, agent}`, `tab-brief.toggle`; the brief window also takes `tab-brief.close`.
- **Meter copies:** `sys-stats` and `notes` check their `props().row` (1 when absent) against `shared("footer.rows")` and stay idle in the hidden row; `tab-brief`'s key reaches only the shown copy. `usage-bars` has no check: both its copies read the limits every 30 s. `nvim-tabs` picks the row in `fit()`, from its own width and the tab strip's natural width, both from `on_size_change` (never per frame), and shows or hides the blocks with `layout.show`/`layout.hide`.
- **Icons:** each mod's own folder holds the svgs for the diff toggles (`file-diff`, `git-pull-request`, `steps`, `calls`), the notes icons (`notebook`, `message`), the meters (`cpu`, `mem`, `disk`) and the usage locks (`lock`, `lock-open`). The rest are the shipped `mods/workspace-chrome/` svgs, referenced by path: `spinner`, `chevron-down`/`-right`, `server`, `monitor`, `plus`, `branch`, `pin`/`pin-off`, `clock`, `layers`, `check`, `search`, `files`, `file-text`. `nvim-chrome/` holds copies of all of these, unused (only its `{footer:true}` variant, which this layout doesn't place, draws its own `settings.svg`).

**Commands** in `commands/`, plain sh with `hc`, `git` and `jq` unless noted. Each is linked into `~/.local/bin` on this computer and copied to the remote machine:
- `herdr-diff`;
- `herdr-calls <root> <old> <new|->` (nvim Lua, `#!/usr/bin/env -S nvim --headless -l`);
- `herdr-shell.zsh`, zsh, sourced, not run (below);
- `notes-agents-path <folder> [session]`;
- `notes-agents-hook sync|check` (only `sync` is installed);
- `claude-session <pid> [hint]`: reads `~/.claude/sessions/<pid>.json` (and its `parkedJobId`'s job), or takes the session named after `attach`/`--resume`;
- `claude-prs` and `qc-log`, for the optional integrations.

**Shell hook** `commands/herdr-shell.zsh`, sourced from `~/.zshrc` on the Mac and `~/.zshenv` on the box (whose `~/.zshrc` its system rebuild reinstalls):
- Acts only in an interactive zsh with `HC_TERMINAL_ID` set, and uses only builtins, so no process starts per command.
- `zshaddhistory` (put first in `zshaddhistory_functions`, always returning 0) keeps the line as typed. `preexec`'s `$1` is empty where a plugin swaps the history list (per-directory-history), and `$3` has aliases expanded.
- `preexec` writes the line to `LAST_DIR/<id>` and empties `<id>.end`.
- `precmd` counts prompts shown since, and, once a command was recorded, writes `<$?> <newlines in PS1 + 1> <prompts>` to `<id>.end`, returning `$?` unchanged.

**Claude Code hooks** in `~/.claude/settings.json`, on every machine that runs agents, each with `timeout: 10`:

| Event | Matcher | Command |
|---|---|---|
| SessionStart | — | `notes-agents-hook sync` |
| UserPromptSubmit | — | `notes-agents-hook sync` |
| PostToolUse | `Edit\|Write\|MultiEdit` | `notes-agents-hook sync` |

**Sync to a remote machine:** `scripts/sync-box.sh`, run by `.githooks/post-commit` (`git config core.hooksPath .githooks`), on `main` only. A failed sync prints a notice and the commit stands. With neither `SYNC_BOX` nor `herdr.syncbox` set it does nothing.
- It hashes each remote copy (`sha256sum`) of every name ever committed under `commands/`, and compares with `shasum -a 256` of every committed version. Names and the destination must be plain (`A-Za-z0-9._/-`), or it refuses.
- Each remote copy is handled by what it matches:
  - **Equal to HEAD:** skipped.
  - **Missing, or matching some committed version:** replaced by HEAD's (written to `.<name>.tmp`, `chmod 755`, then `mv`).
  - **Matching none:** edited on the remote and left alone, with a notice.
  - **Name no longer in `commands/`, matching a committed version:** removed.
- It uses `ssh -o ConnectTimeout=5 -o BatchMode=yes`. An unreachable machine is reported and caught up by the next run, and a second run changes nothing.

**Font:** `scripts/iosevka-light.py <Iosevka.ttc> fonts/` (fontTools).
- It maps Light→Regular, Light Italic→Italic, Medium→Bold and Medium Italic→Bold Italic, and exits with the faces it couldn't find.
- It renames the family "Iosevka Light" (PostScript `IosevkaLightHerdr-*`), drops name IDs 16, 17, 21 and 22, fixes `usWeightClass` 400/700, `fsSelection` and `macStyle`.
- Output: 4 TTFs in the home's `fonts/`, about 48 MB, gitignored.

**State:**
- **Shared:** `space.colors`, `agents.sort`, `agents.sessions`, `sidebar.width`, `sidebar.collapsed`, `footer.rows`, `notes.open`, `notes.commsTab`, `nvim-diff.focus`, and `tab-brief.{open,cache,asked,purposes,picks,sent}`. `nvim-tabs` also reads Herdr's `workspace.panels`.
- **Per-mod localStorage** (shared by copies with the same props since Herdr 0.1.17):
  - `nvim-tabs`: `panels`, `diff-requests`;
  - `nvim-diff`: `pins`, `mode`, `view`, `model`, `bases`, `ticks` (newest 500), `viewed` (newest 2000), `steps-height`, `calls-direction`, `calls-follow`, `job`, `requests`, and the saved grouping `steps:<machine>:<root>:<mode>`;
  - `nvim-agents`: `changed` (state-change times, dropped 30 days after the agent is gone), `pins` (old pins waiting for their terminal);
  - `nvim-spaces`: `machines.folded`, `machines.reconnecting`.

**Programs:**
- **Everywhere:** `git`, `jq`, `sh`, `zsh`, `nvim` 0.10+ with nvim-treesitter's `c_sharp` and `go` parsers installed (lazy.nvim's `~/.local/share/nvim/lazy/nvim-treesitter`), `hc`.
- **On machines running agents:** `claude`, plus `gh` signed in.
- **Local:** `delta` (`--color-only --syntax-theme=gruvbox-dark`, colours mapped to the nearest of 20 gruvbox-material hex; without it lines stay plain), `pbcopy`, `open`, `caffeinate`, `pgrep`/`pkill`, and `ssh` and `shasum` for the sync.
- **Remote machine:** `sha256sum`.
- **Optional:** btop or htop. No Python at run time; the font script needs Python with fontTools.

## Watch out

**Performance and redraws.**
- **Diff lines must be a virtual list.** A plain list of about 470 coloured lines cost about 16 ms of script per redraw, against about 1 ms virtual, and broke scrolling.
  - Virtual rows take no handlers: clicks come through `on_item_click(index)`, and modifiers and x come from an `on_mouse_down` on the wrapper.
  - Put the fold and viewed flags in the row key so changed rows rebuild.
  - Hover sticks in virtual rows, so file and step lists stay plain lists.
  - `herdr-app check` doesn't run virtual rows; check with `herdr-app shot`.
- **A click must redraw from what the mod already holds.** Never `await exec` before `notify()`.
  - Show the plain rows first and run delta in `cx.spawn`, notifying that spawn's `cx`. Cache the coloured steps.
  - Calling `notify()` on the handler's `cx` after an `await` waits for some unrelated redraw.
- **Git reads must not write `.git`** (`--no-optional-locks -c core.fsmonitor=false -c diff.autoRefreshIndex=false`), or the folder watch loops.
- **The mods' script engine is slow and time-limited.** Hashing every character of a 5 MB diff (557 files) ran past the time a script may take, every 10 s refresh started over, and the panel never loaded. Hash samples, and let git fingerprint the whole diff where the repo is.
- **Herdr before 0.1.16 ran its mod engine out of memory** after a few hundred hot reloads: blocks then showed "This view could not be re-rendered" with the detail `Null"null"`, until a restart. Build on 0.1.17 or later.

**Headless Claude.**
- **Headless `claude -p --json-schema` follows the schema, not the prompt.** Without an `enum` of hunk ids, haiku returned paths and `@@` headers as ids. Without `maxItems`, it ignored the step cap. Give every field that refers to the input an `enum`.

**Remote machines.**
- **`exec` is stopped after 30 s** unless given a `timeout`, which none of these mods passes. The brief's gathering and the diff panel's grouping run as `hc run --bg` jobs that write files, polled for. The brief's `summarize` is the exception: it runs `claude` with a plain `exec`, so it fails past 30 s.
- **`herdr-calls` needs the tree-sitter parsers where the repo is.** `nvim -l` doesn't load plugins, so the script adds lazy.nvim's nvim-treesitter folder to `runtimepath` itself; a machine without the `c_sharp` or `go` parser reports it in `missing`. macOS `git grep` has no `\b`: use `([^A-Za-z0-9_]|$)`.
- **Calls linked by name alone merge unrelated code.** Never merge concepts over guessed links, skip generated files, and cap guesses (`MAX_GUESSES`, universal names), or one common method name joins half the repo into one tree.
- **A remote shell's `~/.zshrc` may be rebuilt by its system config:** source `herdr-shell.zsh` from `~/.zshenv` there, guarded so a missing file does nothing.

**Windows and focus.**
- **Windows can't take the keyboard from a pane:** `pane.focus` doesn't reach a terminal inside an overlay. That's why the notes keys use pane mode, and only clicks use the window.
- **`overlay.close` doesn't close windows.** A window closes itself with `closeOverlay(props().overlay)`. Give it a `close` mod command as an escape hatch (`herdr-app do tab-brief.close`).
- **A mod reload re-runs `init`.** The footer copy forgets an open window's id, so its toggle opens a new one in place. Esc and `×` must close by the window's own id.
- **`terminal.keep` and `terminal.park` apply only after the machine replies,** so queue the follow-up steps (swap, focus, re-keep) for later renders. `terminal.park` also turns off core keep: run `hc keep` once the pane is gone.
- **Stop `on_mouse_down` on every control inside a window,** or a press drags the window.

**Agents and hooks.**
- **Never type into a `blocked` agent.** Text and Enter answer its permission prompt.
- **No Claude Code hook after every tool call.** A slow machine's process start (about 23 ms on a busy box) makes such hooks a tax. Hooks match narrowly and filter in shell before starting `jq`.
- **`hc send` from inside a Herdr terminal tags the text `<hc from=…>`.** Mods are outside terminals, so their sends arrive raw.

**Untrusted input.**
- **A diff's paths come from whoever wrote the branch.** Before sending one to nvim with `--remote-send`, double each `'` (it sits in a Vim string) and send `<` as `<lt>`. Otherwise a file named with `<CR>` in it types commands into nvim on a click, or in follow mode on just selecting its row.

**Keys.**
- **A key command reaches only a shown mod.** `cmd-q` (previous tab) and `ctrl-\ w N` live in the tab bar, which is always shown. The agent jumps (`ctrl-\ N`, `q`, `e`) and `ctrl-\ w q` live in the sidebar's mods: with the sidebar hidden (`cmd-b`), they do nothing.
- **Two space numberings.** `ctrl-\ w N` follows the sidebar (remote first); `ctrl-1..9` follows Herdr's order (this computer first).
- **`cmd-q` doesn't quit;** quit is `ctrl-\ shift-q`.
- **A hidden diff panel gets no key commands,** so `ctrl-\ d` lives in the tab bar, which shows the panel and signals it through shared state.
- **Follow mode must never take the keyboard.** Moving nvim through its socket leaves focus in the panel; only Enter and Cmd+click focus nvim.

**Assumptions.**
- **macOS is assumed locally** (`pbcopy`, `open`, `caffeinate`, `memory_pressure`); the remote machine is Linux (`stats.sh` handles both).
- **Shipped icon paths are relied on.** Most icons point into Herdr's `mods/workspace-chrome/`, which Herdr replaces on every start.
- **The diff colours assume a dark theme:** the line backgrounds and delta's mapped colours are fixed hex.
- **Claude Code paths are relied on:** `~/.claude/sessions/<pid>.json`, `~/.claude/projects/<slug>/<id>.jsonl`, and `~/.claude/jobs/<id>/state.json` with `forkParentSessionId`, `/fork` and `claude stop`.
- **A new personal mod needs `mod.json` before `main.js`.** Herdr docks a folder with only a `main.js` into the shown layout.

## Done when

**Layout.**
- `herdr-app check` passes for every mod, and `herdr-app status` shows no errors.
- The sidebar is 268 px with a draggable 46 px top that clears the traffic lights.
- Spaces show the "repo · branch ↑N" tail. With a remote machine, its header groups and folds its spaces.
- Dragging a space reorders it within its machine.
- An agent that is working spins, blocked sits under "Needs you" with a `!` (a "Needs you" pill in Grouped view), done shows a dot, and idle shows a ring. The agent's tab cell shows the matching mark.
- `ctrl-\ 1` focuses the first listed agent and `ctrl-\ q` goes back to the previous one. `ctrl-\ e` cycles the pinned agents. `ctrl-\ w 1` shows the first space in the sidebar, and `cmd-q` goes back to the previous tab.

**Diff panel.**
- `ctrl-\ g` toggles the diff panel per tab.
- In a repo with edits, it lists files and shows coloured lines on `#32361a`/`#3c1f1e` (`herdr-app shot`).
- `herdr-diff . --branch --base origin/main` from a remote terminal pins that tab only. Clicking the path unpins it. `--base nosuch` exits 1.
- In steps view, at most 5 rule-based steps show, plus Docs. `generate` shows `grouping with haiku · Ns`, then the titles, a summary and the cost. Editing a hunk afterwards shows "Changed since the grouping".
- Cmd+click jumps an open nvim to the line, and Cmd+Shift+click copies a `blob/<sha>/…#L<n>` link.
- On a Go or C# branch, the calls view lists entry points with coloured guide lines; a new function's name is green, a changed one yellow, a removed one red and placed under its old caller. `r` flips to callees first.
- With follow on and an nvim open in the repo, `j`/`k` move nvim to each function while the panel keeps the keyboard; Esc returns to the pane.
- A branch diff of several MB loads in steps view, and a 10 s refresh with no change re-reads nothing.

**Notes.**
- `ctrl-\ a` in a git tab opens `COMMS_DIR/<repo>/<branch>.md` as a focused pane above the current one, and pressing it again removes it.
- `:q` restarts the nvim.
- `:w` sends `I updated our comms file.` to the tab's Claude agents.
- An agent started in `~/dev` that moved into a worktree gets that branch's file; one in the default branch's checkout gets `sessions/<first 8 of its id>.md`.

**Tab brief.**
- `ctrl-\ t` opens the brief, and Esc returns focus.
- A branch with a PR shows its row with checks and review.
- A remote tab whose gather takes over 30 s still completes.

**Footer.**
- It shows `x/y` CPU, memory and disk for the shown space's machine, and changes within about 10 s of switching machines.
- The usage bars fill after a Claude status-line refresh on either machine, the tooltip names the session, and the lock toggles `caffeinate -d`.
- Narrowing the window until the tabs don't fit moves the meters to their own row; widening it moves them back.
- `ls` then `ctrl-\ y` copies `$ ls` and its output, on this computer and the remote one.

**Sync.**
- A commit on `main` that changes a command prints `sync-box: <name> → <host>:<dest>`. Running the script again prints nothing.

## Optional integrations

Each fits one way of working. Everything above works without them.

**PR lists:** a Claude session's own list of the PRs it works on, beyond its branch's PR.
- **Stored** in `PR_LISTS_DIR/<first 8 of session id>.json`, `{"prs":[url…]}`. `commands/claude-prs set <url>…`, run from the session (`CLAUDE_CODE_SESSION_ID`), accepts only `https://github.com/<owner>/<repo>/pull/<n>` URLs, de-duplicates them and writes the file atomically; no URLs empties the list. `claude-prs show` prints it (`{"prs": []}` when there is none).
- **Skill** `~/.claude/skills/pr-list/SKILL.md`, triggered by "update, set or show your PR list":
  1. Settles the list as full PR URLs.
  2. Runs `claude-prs set <url>…` with the whole list.
  3. Replies with one PR per line.
- **In the brief:**
  - Listed PRs show whatever their state: open ones after the open PRs of the tab's branches, merged or closed ones last.
  - A session with no list is asked once (`shared("tab-brief.asked")`, newest 100): `Update your PR list.` is typed with `hc send`, held while the session is blocked.
  - Its row reads `abc keeps no PR list · asked 14:05, waiting for it`, with an `ask again` button.
  - While the window is open, it checks every 3 s for 10 min and gathers again when the list appears.
- **Done when** a session with no PR list receives `Update your PR list.`, and after `claude-prs set <url>` the brief re-gathers and shows that PR.

**Review rounds:** for a review-loop skill named `quality-cycle`.
- **In the brief:** a QC line under each open PR that has rounds, such as `QC run 2 · clean · 14:05 → Tue 16:20 · Copilot 1 · Review 2 · Final 1 · 3 DEC` (`working` while running, `ansi2` when clean, else `dim`; `N DEC` counts the ledger's rows for the PR). Times read `14:05` today, `Tue 14:05` within 6 days, else `3 Nov 14:05`. Clicking the PR row shows the round table: run, phase, round, started, finished, result.
- **Copilot rounds** come from GitHub: `pulls/N/reviews` by a `copilot` login, `pulls/N/comments` for inline counts, and `issues/N/timeline` `review_requested` events.
- **Local review rounds** come from `commands/qc-log`, which appends to `~/.local/state/herdr-brief/qc-events.jsonl`:
  - `run` when the skill loads;
  - `review-start` when an Agent prompt names a `review.md` and `quality-cycle/<key>/round-<n>.md`;
  - `review-end` when that reviewer finishes. A background reviewer gets `review-launched` first, then `review-end` from SubagentStop, matched by `agent_id`.
  - It filters the input with a shell `case` before starting `jq`.
- **Hooks** in `~/.claude/settings.json`, each with `timeout: 10`: PreToolUse `Skill|Agent`, PostToolUse `Agent`, and SubagentStop, all running `qc-log`.
- **Matching to a PR:** review rounds by `<key>`, the PR's head branch with `/` as `-`; `run` events whose args name the PR number or whose `cwd` contains that key.
- **Runs** split at a logged `run` or a gap over `RUN_GAP`. Phases: Copilot, Review, then Final (Copilot after review). Status: `running`, `clean`, `open items` or `after review`.
- **Done when** after a `quality-cycle` run, `qc-events.jsonl` has `run`, `review-start` and `review-end` lines, and the PR shows its QC line.

**Decisions:** open decisions on a PR, answered from the brief.
- **What you see:**
  - An `N DEC open` chip in `ansi3` on the PR row.
  - An **OPEN DECISIONS** section: the id in `ansi3` (140 px), the question, `answered` (`ansi2`) or `sent · waiting` (`dim`, for a week after sending), then `<pr> · implementation|review · <date>`. A row whose file came along opens its decision page.
  - **Decision page** (in the same window): a 26 px bar with `‹ back`, the id, `N of M · <pr> · <source>`, and `‹`/`›`; the question as a 15 px heading, CONTEXT and ASKED, then the options as single-choice cards lettered A, B, … (the agent's pick tagged `agent's choice` in `ansi3`), a "Something else…" card with a text box, and the rest of the decision file folded.
  - **Answers bar** (30 px, `chrome`, under the brief and the pages while any answer waits): `N answers ready · DEC-…, DEC-…`, then `clear`, then `send to agent`. In place of the button it reads `no agent in this tab` (`dim`) or `agent is on a prompt` (`blocked`).
- **Where they come from:**
  - **Review decisions:** the rows of `<main checkout>/<ledger>/decisions/INDEX.md` with a `| owner/repo#N |` cell. `<ledger>` is the folder named in `LEDGER_NAME_FILE`; the main checkout is the folder under `CHECKOUTS_GLOB` whose `origin` is the PR's repo. Columns: id, question, status, date. An open row carries its `decisions/<id>-*.md` file.
  - **Implementation decisions:** the `docs/decisions/*DEC-*` files the PR changes since its fork point from `origin/<base>`, read in the main checkout's worktree of the PR's head branch. A file counts only when the PR opens it: it holds `- **Status:** open`, and was not already open at the fork point or on `origin/<base>`. The title line is `# DEC-id — question`.
  - They are sorted implementation first, then by id. `brief.sh` also sends each open decision's file text, for its page.
- **Answering:**
  - Clicking a decision opens its page. The options are parsed from the file; clicking a card picks it, and clicking it again unpicks it.
  - Answers live in `shared("tab-brief.picks")` until sent, so closing the window loses none.
  - **Keys on a page:** `←`/`→` between decisions, `1`–`9` an option, `0` "Something else…", Esc back to the brief.
  - **send to agent** types one line into the tab's agent with `hc send`: `Decisions from the tab brief: DEC-…: keep A (…); DEC-…: change to B (…); DEC-…: <text>.` It refuses while the agent is `blocked`. The agent ratifies, reverses or follows the text in its own chat; the brief never edits decision files.
- **Done when** picking options on two decision pages and pressing `send to agent` types one `Decisions from the tab brief: …` line into the agent.

**Fork a Claude session:** a picker action, **"fork claude session <name>"**, shown when the focused agent is Claude Code. `<name>` is the session's `/rename` name, else the first 8 characters of its id. The picker reads the session when it opens, since its tasks stop when it closes.
1. Opens a tab in the agent's space, in the session's folder, whose `sh` script types `/fork` into the agent (`hc send`).
2. Waits up to 30 s for the new background job in `~/.claude/jobs/*/state.json` whose `forkParentSessionId` is the parent.
3. Runs `claude stop <job>`, then `exec claude --resume <sessionId>` in the job's `cwd`. A background session (`claude attach`) reports no agent status, so the agent lists would miss it.
- **Done when** the action opens a tab whose forked session appears in the agents list.
