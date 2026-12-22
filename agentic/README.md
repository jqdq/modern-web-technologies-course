# Agentic coding with OpenCode

## What's in this folder

- `.agents/skills/skill-demo/SKILL.md` — an annotated scaffold used in task 8.
  It is deliberately unrelated to the homework.
- `opencode.json` — empty `mcp.servers`, ready for the Selenium entry.
- This README

## Before the demo

1. Install [OpenCode Desktop](https://opencode.ai/desktop)
2. Install Selenium MCP once, so the MCP demo does not stall:
   ```sh
   pip install "selenium-mcp==1.4.0" "mcp<2"
   ```
   Chrome must be installed (not Chromium); the package fetches ChromeDriver on
   first run. The `mcp<2` pin is not optional: `selenium-mcp` 1.4.0 imports
   `mcp.server.fastmcp`, which mcp 2.x removed.

`opencode.json` in this folder already has an empty `mcp.servers`; add the
Selenium entry there.

## The UI, in one table

Start the session in the folder you want to work in, then stay in this interface.

| You type | What it does |
|---|---|
| `@` | Search and attach a file; `@index.html#20-45` adds a line range |
| `!` | Shell mode; the output stays in the session |
| `/` | Slash commands (`/models`, `/agents`, `/sessions`, `/undo`, `/redo`, `/mcps`, `/reload`) |
| `Shift+Tab` | Cycle agents (Plan ↔ Build) |
| `Esc` | Interrupt the current turn; also leaves shell mode |
| `Enter` while it works | Steer the active turn |
| `Ctrl+X`, then `Enter` | Queue a prompt for later |
| `Ctrl+O` | Recent sessions and projects |
| `Ctrl+P` | Command palette for everything else (only the CLI) |

## Docs

- [OpenCode intro](https://opencode.ai/docs/)
- [Agents (Plan/Build)](https://opencode.ai/docs/agents/)
- [AGENTS.md](https://opencode.ai/docs/instructions/)
- [Skills](https://opencode.ai/docs/skills/)
- [MCP servers](https://opencode.ai/docs/mcp-servers/)
- [UI keybinds and commands](https://opencode.ai/docs/cli/tui/)
- [CLI: sessions, export, stats](https://opencode.ai/docs/cli/commands/)
- [Selenium MCP](https://github.com/nayakprashant/selenium-mcp-server)
- [Selenium](https://www.selenium.dev/)
- [Matt Pocock's skills](https://github.com/mattpocock/skills)
- [LMArena](https://lmarena.ai/), [Artificial Analysis](https://artificialanalysis.ai/),
  [SWE-bench](https://www.swebench.com/), [Terminal-Bench](https://www.tbench.ai/)

## Tasks for today

1. **Models.** Closed vs open weights vs open source; what LMArena, Artificial
   Analysis, SWE-bench, and Terminal-Bench measure; pick by privacy, cost, task.
2. **CLIs.** Claude Code, Codex, Gemini, Mistral Vibe, OpenCode, pi; free
   `opencode/...` models. Note on the European providers
3. **Tic-tac-toe: prompt, loop, permissions, plan.** Build one `index.html`:
   - 3×3, X starts, click to place, status line;
   - win detection for rows, columns, diagonals; draw;
   - stop after a win or draw; New game resets;
   - `data-testid` and aria-labels for cells, status, reset;
   - no dependencies.

   Plan mode, read → propose → tool → observe → repeat, approve/deny, `Esc`.
4. **Token economics.** Input/output/cache; subscription vs per-token; `/new` between tasks.
5. **Files, undo, fork.** `@` files, `!` shell, `/undo`, `/redo`, `Ctrl+P` →
   fork, `/sessions`.
6. **`AGENTS.md`.** Commands, gotchas, decisions; keep it short; nested files;
   `CLAUDE.md` fallback.
7. **MCP.** Add Selenium, `/mcps`. Ask the agent to test the app. Tool
   schemas cost context; servers run code.
8. **Skills.** Matt Pocock's set; open `.agents/skills/skill-demo/SKILL.md`;
   name/description/body; copy it and make a small unrelated skill.
9. **Turpentine.** `AGENTS.md`, skills, MCP; one small issue; review; commit.

## Building a skill (short guide)

A skill is a folder with a `SKILL.md`:

```text
.agents/skills/skill-demo/
└── SKILL.md
```

The `name` and `description` are advertised to the model every session; the body
loads only when the skill is relevant. That is the whole trick: cheap to keep
around, detailed when needed.

Start from the scaffold in `.agents/skills/skill-demo/` and replace the
placeholders.

1. **Pick a repeatable procedure**, not a fact. "Play Wordle through Selenium"
   is a skill. "This project uses Vue" is an `AGENTS.md` line.
2. **Write the description as a trigger.** Say when to use it, in the words a
   user would use: "Use when asked to play, test, or demo a Wordle page."
3. **Body order**: preconditions, the steps, constraints, failure modes, what
   "done" looks like. The scaffold follows exactly that shape.
4. **Keep it under ~100 lines.** Link to references instead of pasting them.
   Long skills cost context and get skimmed.
5. **Test it in a fresh session** by asking for the task, not by naming the
   skill. If it does not load, the description is wrong or the path is wrong.
6. **Iterate on failure**: add the selector that broke, the retry rule, the
   thing the agent guessed wrong. That is how the homework skill gets its "do
   not read the answer" line.

Placement:

- project: `.opencode/skills/<id>/SKILL.md`
- project compatibility: `.agents/skills/<id>/SKILL.md` (the scaffold lives here)
- global: `~/.config/opencode/skills/<id>/SKILL.md`
- global compatibility: `~/.claude/skills/`, `~/.agents/skills/`
- `.agents/skills/` is also how the vendored Matt Pocock set is installed
  (`npx skills update`).

Do not:

- duplicate `AGENTS.md` inside a skill,
- put secrets or API keys in it,
- write a novel the model will never finish reading,
- rely on context the skill does not carry (paths, URLs, selectors).

| Thing | Loaded | Use it for |
|---|---|---|
| `AGENTS.md` | Always | Commands, gotchas, decisions, conventions |
| Skill | On demand | A procedure with steps and failure modes |
| Command | When you type it | A workflow you want to trigger yourself |

## Homework: Wordle, Selenium MCP, and your own skill

Self-contained. Work in a new folder.

**Needs:** OpenCode (desktop app is fine), Python 3.10+, Chrome.

**Include:**

- A single `index.html` Wordle: six guesses, five letters, a word list of at
  least 40; green/yellow/gray with duplicates scored correctly (APPLE/PUPPY);
  invalid input does not use a guess; win/loss with the answer revealed on loss;
  New game; no console errors.
- A visible, labelled input (`aria-label` or `placeholder`) and a submit
  button; Enter submits; input disabled at the end.
- Each tile's `aria-label` includes its letter and state.
- A `?answer=apple` hook for testing.
- Selenium MCP connected in `/mcps` and used on the game.
- A skill at `.opencode/skills/play-wordle/SKILL.md` (or
  `.agents/skills/play-wordle/SKILL.md`) with `name` and a `description` that
  says when to use it; a procedure using `open_browser`, `open_url`,
  `get_interactive_elements`, `type_into_element`, `click_element`,
  `get_accessibility_tree`/`get_page_text`, `take_screenshot`; a Wordle strategy;
  a rule forbidding reading the answer; a "done" report with guesses, attempts,
  result, and screenshots.
- Session transcript: run `/export` inside the session
