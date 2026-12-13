# Claude Code mods: what developers build, and which mods to build

Research date: 2026-12-13. Engine build read: Claude Code 2.1.346 (the bundled `plugin-authoring` skill and its `types/claude-code.d.ts`). Feature facts come from that skill and from code.claude.com. Usage claims come from community posts, each cited. Star counts were read with `gh api` on 2026-12-13.

Abbreviations used below: **REF** is the skill's long-form reference (`plugin-authoring/reference.md`), **DTS** is `plugin-authoring/types/claude-code.d.ts`, **EX** is `plugin-authoring/examples/`. All three sit under `/private/tmp/claude-502/bundled-skills/2.1.346/bdfa015355f2a5002de2635ad9096037/`. Line numbers refer to this build's copies.

## Coverage notes

- **Reddit.** reddit.com and old.reddit.com are refused by both the fetch tool and the search tool ("domains are not accessible to our user agent"). `curl` to reddit.com's JSON endpoints returned 403. Redlib mirrors returned 429 or a bot check. **The PullPush archive API worked** (`api.pullpush.io/reddit/search/submission/`). It returns post titles, dates and self-text. Its scores are frozen at scrape time (almost all read 1), so it gives no upvote signal, and many posts read `[removed]`. Coverage of mod posts thins after mid-October 2026. Seven Reddit posts are cited below, all read through PullPush.
- **X/Twitter.** Not reachable. x.com refuses the fetcher, nitter.net is offline, xcancel returns 451, and Thread Reader's search found nothing. No X post is quoted here. One search snippet says Boris Cherny announced mods on 2026-09-14; that is unverified.
- **Hacker News.** Read through the Algolia API (`hn.algolia.com/api/v1/items/<id>`), which gives exact dates and full comment text.
- **"Mods" is a real product name now.** Anthropic shipped mods in Claude Code 2.1.287 on 2026-10-01. Community material that names mods directly is plentiful, so this report does not have to lean only on pre-mod tools.
- **Two documents disagree on one budget number.** REF/DTS (build 2.1.346) say a hook's own-time budget is 10 s with a JIT and 40 s without one (DTS line 7890-7899). The docs' limits table says 40 s on v2.1.339 and later. The 2.1.341-era changelog line "Changed a mod's own code to run without a JIT" reconciles them: current builds run without a JIT, so 40 s applies.

## 1. Summary

**What a mod is.** A mod is a plugin whose `hooks/hooks.json` names one hooks module that exports `register(on, options)`. Each `on(event, matcher?, hook)` adds a hook of shape `($, e, next)`, chained like Koa middleware: call `next(e)` to pass, `next({...e, ...})` to rewrite, or return without `next` to answer the event yourself (REF lines 7-24). The module runs in its own environment with no DOM and no Node. Everything outside it (screen, files, processes, network, models, agents) goes through `$` (REF line 23; DTS header lines 1-40). Mods launched in Claude Code 2.1.287 on 2026-10-01 ([Anthropic blog](https://claude.com/blog/claude-code-mods), [CHANGELOG](https://github.com/anthropics/claude-code/blob/main/CHANGELOG.md)) after a public design thread opened on 2026-09-03 ([issue #91870](https://github.com/anthropics/claude-code/issues/91870), 289 comments). Anthropic's own `/diff`, AGENTS.md loading and the security guard now ship as mods.

**Why it matters for you.** Before mods, every customization ran outside the CLI: a statusline script, a shell hook, a tmux pane tailing a log, a separate app reading `~/.claude/projects/*.jsonl`. Anthropic's launch post puts it plainly: "hooks can't rewrite events, draw new UI, or replace features. Mods can." A mod sees every tool call with structured input, every model request's token usage, every subagent's id, and can draw a pane or a band in the CLI itself.

**Strongest demand signals.**

1. **Usage, cost and cache awareness is the biggest category by far.** Pre-mod, ccusage (19.9k stars), Claude HUD (29.4k), ccstatusline (13.8k) and Claude-Code-Usage-Monitor (8.8k) exist for it. Post-mod, the most-starred mods in the first weeks were cache and usage meters: cache-tax (516), Nate Herk's Cache Keeper (207), agent-usage-guard (102, Show HN 28 points). The trigger is a specific pain: a resumed session with a cold prompt cache burning the 5-hour window in minutes ([HN, 2026-10-22](https://news.ycombinator.com/item?id=50198936)).
2. **Seeing what the agent is doing.** The Feb 2026 "Read 3 files" collapse backlash ([#21151](https://github.com/anthropics/claude-code/issues/21151), 186 reactions; [The Register](https://www.theregister.com/2026/02/16/anthropic_claude_ai_edits)) carried straight into mods: filetree (553 stars) highlights files as Claude reads them, flightdeck (407) shows every permission check and subagent.
3. **Guards that cannot be talked around.** Heavy hook users in #91870 run 42 to 116 shell hooks each and say regex over a raw Bash string leaks ("`-C`/`-c` prefixes, `eval`, heredocs all get past it"). Mods give structured `tool.call` input and a fail-closed `.catch`.
4. **Runaway subagents and fan-out.** "Maxed out my ~5hr cap in 18 minutes" with 62 subagents ([HN](https://news.ycombinator.com/item?id=48311705)). Mods answer with reinwatch, agent-usage-guard and agent-flow.
5. **One place for many sessions.** claude-squad (9.0k), vibe-kanban (29.0k), cmux (29.2k), Conductor and crystal all exist because people run 3 to 10 sessions and lose track. Mods can now talk back to a running session ([CrewTower](https://www.producthunt.com/p/crew-tower/claude-code-mods-let-other-apps-talk-to-a-running-session-here-s-what-i-built-with-one)), but a mod lives inside one session, so a multi-session manager is still mostly an outside job.

**The real risk to name first.** Mods are not sandboxed. A user's mod can read and write files, spawn processes, make network requests, spend model usage, and, on a personal plan without the `sec-default` guard, approve tool calls your deny rules would stop ([docs overview](https://code.claude.com/docs/en/plugins/mods/overview)). The second risk is attention: Dan McAteer's "next steps" mod fired on 99 of 111 turns and he started skimming past it ([Latent Space, 2026-10-21](https://latent.space/p/claude-mods)). Every mod you add competes for the same glance.

**Top 5 mods to build** (sketches in section 5):

1. **Experiment ledger** (experimentation + observability): one record per run with hypothesis, settings, tokens, cost, cache, tool counts, diff size and your verdict, plus a pane that compares runs. Nobody in the catalogues I read has built this.
2. **Glass box** (awareness): a live pane of what each agent read, edited and ran, grouped by turn and subagent, with paths on the tool rows themselves.
3. **Done gate** (control): tracks whether tests ran after the last edit, flags "done" claims that are not backed by a test run, offers a one-press "run the checks" button.
4. **Plan gate** (control): blocks `Edit`/`Write` outside plan folders until you approve the plan in a band, then shows task progress from your OpenSpec `tasks.md`.
5. **Agent board with caps** (orchestration): a pane of running subagents with per-agent tokens and time, caps on fan-out and runaway loops, and Stop buttons.

## 2. What a mod can do

### The model in one paragraph

Events cover tool calls, prompts, the system prompt, what the interface draws, the turn's start, steps and completion, the session's lifecycle, subagents, version control, telemetry and every `$` call itself (REF lines 26-31; DTS event map lines 5856-6995). Hooks run in registration order across plugins, with organization tiers (`prepend`, `append`) above the user's (REF lines 108-111). A hook that throws or overruns is skipped and the chain goes on, unless its `.catch` answers (REF line 137). So **a guard fails open by default**; write it `on(...).catch(($, e, next) => next.called ? next(e) : { deny: 'why' })` to fail closed (REF line 137; EX `tool-call.ts`).

### Capability map

| Surface / API | What it enables | Limits | Source |
|---|---|---|---|
| `ui.render` on `Pane` + `$.ui.open({ id, title })` | A pane beside the transcript with text, buttons, inputs, selects, Markdown, Raster sparklines, Images. Docked in fullscreen, inline otherwise. `placement: "full"` takes the whole window. `wait: true` makes a modal that returns a value. | Opened unasked only from 144 columns (110 after the person opened it once). Terminal, Desktop, VS Code; not mobile. Redraw throttled to 10/s (30/s for a shown pane). State must live in `$.state`, not module variables, or a hot reload loses it. | REF lines 211-212, 241, 245; DTS `ui.open` line 3428; [reference: render sites, limits](https://code.claude.com/docs/en/plugins/mods/reference); EX `pane.tsx` |
| `ui.render` on `AbovePrompt` | One row per plugin above the prompt (the "band"). Hide or reorder rows with `AbovePromptList`. | Shares one tree budget with every other mod's row; one invalid tree used to blank all rows (Capital and Compute report). | REF line 211; EX `band.tsx`; [Capital and Compute, 2026-10-03](https://capitalandcompute.net/md/claude-code-dashboard-mods.md) |
| `BesidePrompt`, `Underlay`, `Welcome`, `Placeholder` | A cell right of the prompt; an ambient layer in blank cells; replace the logo; replace the "Try ..." hint. | Fullscreen terminal and Desktop only, v2.1.331+. | REF lines 211, 440 |
| `ui.render` on `StatusLine` | Rewrite or extend the status line under the prompt from inside, with `Box`/`Text`/`Link` around `await next(e)`. | Terminal; cut at `e.props.maxRows`. | REF line 211 |
| `ui.render` on `ToolUse`, `ToolResult`, `ToolGroup`, `UserMessage`, `AssistantMessage`, `Spinner`, `CodeBlock`, `Ask`, `CommandRow`, `AgentRow` | Annotate or replace Claude Code's own rows: add the path to a collapsed Read row, explain a permission ask above the prompt, render a fenced block as a chart, count tool calls in the spinner. | `Ask` and `AskUserQuestion` keep the engine's own prompt and answers; a hook only adds above. `CodeBlock` is terminal-only and must answer fast. | REF lines 211, 228-232; DTS `RenderComponent` line 14616; [overview example](https://code.claude.com/docs/en/plugins/mods/overview) |
| `ContextMenu` | Rows in the Desktop app's right-click menu, by what was under the pointer. | Desktop only; slow answers miss the menu. | REF line 211; EX `menu.tsx` |
| `$.ui.toast`, `$.ui.status`, `$.ui.log`, `$.ui.notice`, `$.ui.notify` | Transient lines, a status entry, a line on an open permission dialog, a native OS notification through the person's own channel. | Toasts queue behind other plugins'; `notify` has no surface under `-p`, the SDK or Desktop. 2,000 chars on the terminal. | REF lines 236, 306; DTS lines 3350, 3373, 3397 |
| `$.theme.set`, `$.audio.play/speak` | A full colour theme and backdrop; sounds and speech. | Themes draw in Desktop and mobile only; "The terminal and editors draw no look". | [look.md](/private/tmp/claude-502/bundled-skills/2.1.346/bdfa015355f2a5002de2635ad9096037/plugin-authoring/look.md) lines 1-10; EX `look.ts`; DTS lines 3572, 3751, 3767 |
| `$.command.register` + `command.run` | A `/command` that runs your function at once, even mid-turn, with no Claude turn. Can quote the mouse selection into the prompt. | Cannot take a built-in command's name; the register call throws (Capital and Compute hit this with `/usage`). | REF lines 412-436 |
| `tool.call` | Observe, rewrite, block (`{ deny }`) or answer any tool call, MCP tools included, with structured input per tool. | Fails open unless `.catch` refuses. Rewriting the input means the model sees what it asked for, not what ran, unless you tell it ([#91870, poteat](https://github.com/anthropics/claude-code/issues/91870)). | EX `tool-call.ts`; DTS line 5856; REF line 137 |
| `tool.check`, `tool.judge`, `tool.run` | Answer the permission decision; audit the call that is really about to run (after PreToolUse and permission); serve your own tool. | `tool.run` is hooked by exact name only. Where `sec-default` loads, a user mod cannot loosen managed deny rules. | REF lines 463-472; DTS lines 5875-5929, 20992 |
| `prompt.submit`, `prompt.compose`, `prompt.section`, `prompt.context`, `tool.describe` | Rewrite or drop the submitted prompt; change system prompt sections and tool descriptions. | A changed system prompt or tool description loses the prompt cache and earlier thinking. It waits for a new thread or a compaction unless you pass `breakPromptCache: true` and pay the cost. New context should go in a new row with `$.session.append`. | REF lines 280-292; DTS lines 6173, 6245-6271 |
| `session.append` | Every row the conversation keeps passes through it: redact secrets from tool results before they are stored or sent. | Pinned blocks (thinking, tool_use) are put back; a row cannot be refused. | REF lines 249-263 |
| `$.session.append({ type: "user" })` | Add a note the model reads next request, labeled as from your plugin. Named rows (`notes.recap`) can carry JSON data and get their own render site. | Text blocks only. Not the person's words; the model reads it as a reminder. | REF lines 265-271 |
| `$.state`, `$.store` | Per-session state that redraws its readers on change; `lasts: "transcript"` survives resume and rewind. `$.store` persists across sessions with compare-and-set versions. | A render hook may not write state. `$.store` is 4 MiB of JSON total. | REF lines 212, 278; [reference limits](https://code.claude.com/docs/en/plugins/mods/reference) |
| `$.clock.now/sleep/after/every` | Timers for background work, started from `session.start`. | `every` timers stop at a hot reload. `sleep` counts against the hook budget. | REF lines 294-304; DTS line 2294, 4992 |
| `turn.start`, `turn.step` (stream), `turn.complete`, `session.measure`, `$.session.usage()` | Per-request streaming chunks; per-turn usage; context fill, rate-limit windows, cost estimate and prompt-cache warmth (`isWarm`, `expiresAt`) on every change; a full `/context`-style breakdown on demand. | Cost is a client-side estimate: label it so. No event fires on cache expiry; set a timer from `expiresAt`. | REF lines 305, 307, 313; DTS lines 6877, 6960-6981, 18476, 17649 |
| `$.agent.spawn`, `$.agent.list`, `$.agent.limits`, `$.agent.register`, `$.agent.call`, `agent.spawn`, `agent.report`, `agent.offer` | Start subagents (or forks of a running agent) from code, list every agent with status and parent, define new agent types, run a tool as an agent, change a starting agent's model, refuse a spawn, read or swallow an agent's report before the parent sees it. | Spawns from hooks count toward the depth cap. Agents run as background tasks; `$.ui.view` moves the main view to one only on the person's own press. | REF lines 335-355, 474-480; DTS lines 4515-4660, 6114-6161, 193 |
| `vcs.isolate`, `vcs.status`, `vcs.release`, `vcs.list`, `vcs.diff` | Decide where an `isolation: "worktree"` agent works, answer `/diff` for a non-Git VCS, list working copies. | You own the copy you make; the engine deletes nothing of a mod's. | REF lines 317-319, 482-486 |
| `session.send`, `session.receive`, `$.prompt.submit`, `$.session.load` | Messages to and from other sessions and agents; queue a prompt that starts a turn when idle (or joins the running turn with `wait: false`); resume, clear, branch or rewind. | `$.session.load` is terminal-only. `consent` on `$.prompt.submit` needs the person's press. | REF lines 304, 329, 357; DTS lines 6789-6845 |
| `$.model.complete/stream/fork/classify` | Side calls to a model: a cheap classifier, a summary of the last turn, or a fork over the session's cached transcript at low effort. | Billed to the session; counts in `/usage`. A fork at a different effort can rewrite the whole cache entry. | REF line 305, 321-323; DTS lines 3616-3725 |
| `$.fs`, `$.process.run/spawn/open`, `$.http.fetch/stream`, `$.mcp.call` | Read and write files, run host commands by argv (no shell), hold a long-lived child, fetch over HTTP or a Unix socket, call MCP tools. | 4 MiB per read/write chunk and per HTTP body; 30 s default timeouts. `$.fs.write` is not atomic. Mod processes run **outside** the Bash sandbox unless you pass `{ sandbox: true }`. | REF lines 306-311, 331-333; DTS lines 4661, 5014-5130; [reference limits](https://code.claude.com/docs/en/plugins/mods/reference) |
| `$.telemetry.log({ to: "collector" })`, `telemetry.*` | Send your own records to the person's OpenTelemetry collector. | Nothing is sent where no collector is set up. | REF line 31 |
| `engine.create` | Add a noun to `$` for other mods (a shared API with a types contract), or withhold nouns from mods below you. | One spelling only; validate refuses others. Withholding is refused in the user tier. | REF lines 68-124 |
| `claude plugin validate`, `claude plugin test`, hot reload | Static listing of what a mod hooks and calls; tests against the real engine on each surface; save-to-reload with `--plugin-dir`. | Validate is "a check authors and listings run, not a guarantee and not a security boundary". | REF lines 3-5, 124, 130-139 |

### Where mods run, and what they cannot do

- **Surfaces.** Hooks run in the terminal, Desktop's Code tab, VS Code, `claude -p`, the SDK, Remote Control and cloud sessions. Drawing appears only in the terminal, Desktop and VS Code (extension 2.1.299+); `-p` and the SDK draw nothing; mobile gets `Backdrop` only ([docs overview: Where mods run](https://code.claude.com/docs/en/plugins/mods/overview); [reference: render sites](https://code.claude.com/docs/en/plugins/mods/reference)). An October Reddit post said the band never showed in VS Code ([r/ClaudeCode, 2026-10-10](https://reddit.com/r/ClaudeCode/comments/1x298pv/)); the current docs list `AbovePrompt` for VS Code, so check your extension version.
- **No ambient I/O.** No Node, no DOM, no `setTimeout`, no `require`, no dynamic `import()` (DTS header; REF line 14). This is what lets `claude plugin validate` list every call a mod makes ([docs](https://code.claude.com/docs/en/plugins/mods/overview)).
- **Not a sandbox.** Through `$` a mod reaches files, processes, network and models with your permissions. "Mods aren't sandboxed" ([docs](https://code.claude.com/docs/en/plugins/mods/overview)). The design thread was explicit: "Our prerogative is not to restrict what plugins can do; that's your org admin's job. The point is that there's no _ambient_ support" ([poteat, #91870, 2026-09-03](https://github.com/anthropics/claude-code/issues/91870)).
- **The sent prefix is fixed.** A mod cannot change what the model already received in a thread without losing the cache (REF lines 280-292).
- **Budgets.** 40 s own-time per hook on current builds, 50 ms for all `ui.key` hooks per key, 30 s of `$` calls per `ui.render` (DTS line 7870-7899; [reference limits](https://code.claude.com/docs/en/plugins/mods/reference)).
- **Practical limits developers hit:** no cell-size info for pixel art, 4 MB file reads, and 256-colour rounding on old macOS Terminal ([pixelband, r/ClaudeCode, 2026-09-28](https://reddit.com/r/ClaudeCode/comments/1wsltwe/)); reserved command names, a shared band that one bad tree could blank, slow `gh` calls ([Capital and Compute, 2026-10-03](https://capitalandcompute.net/md/claude-code-dashboard-mods.md)).

## 3. What developers already build or use

Categories: **A** awareness, **O** observability, **C** control, **Or** orchestration, **X** experimentation, **E** ergonomics. "Out" means it runs outside the CLI; "mod" means it is a mod.

| Tool / customization | Cat. | Why people use it (evidence) | Adoption (2026-12-13) | What a mod could do better, or can't |
|---|---|---|---|---|
| ccusage (out) | O | Reads `~/.claude/projects` JSONL to total tokens and cost by day and session ([earlier report](working-modes-research.md)) | 19.9k stars, since 2025-05 | A mod gets usage live from `session.measure` and `turn.complete` with no log parsing. Cross-machine history is still easier outside. |
| ccstatusline (out) | A | "Display model info, git branch, token usage, and other metrics in your terminal" ([README](https://github.com/sirmalloc/ccstatusline)) | 13.8k stars | A `StatusLine` hook draws the same from inside. A pane fixes "too crowded to read at a glance" ([Capital and Compute](https://capitalandcompute.net/md/claude-code-dashboard-mods.md)). |
| Claude HUD (plugin + statusline) | A | "shows what's happening: context usage, rate limits, active tools, running agents, and todo progress" ([README](https://github.com/jarrodwatts/claude-hud)) | 29.4k stars, since 2026-01 | Needs Node 22 and a statusline command. A mod sees tool calls and agents directly and can draw a pane, not one line. |
| Claude-Code-Usage-Monitor (out) | O | "I kept slamming into Claude Code limits mid-session and couldn't find a quick way to see how close I was getting" ([Show HN, 2025-06-19](https://news.ycombinator.com/item?id=44317012), 245 points) | 8.8k stars | `$.session.usage().rateLimits` gives the real 5h and 7-day percentages; the monitor had to guess limits. |
| cache-tax (mod) | O, C | "Keep Claude Code's prompt cache warm during breaks and show the estimated cost before a cold send" ([repo](https://github.com/karanb192/cache-tax)) | 516 stars, since 2026-09 | Already a mod. Warming costs tokens. |
| Cache Keeper, Recording Mode, Goal Meter, Collision Guard (mods) | O, C, A | Cache warmth and cold-restart cost; masking keys on screen while recording; `/goal` progress bar; asks before editing a file another open chat changed in the last 30 min ([README](https://github.com/nateherkai/claude-code-mods)) | 207 stars; forked into cache-status ([r/ClaudeCode, 2026-10-10](https://reddit.com/r/ClaudeCode/comments/1x298pv/)) | Already mods. Collision Guard is the only cross-session control mod I found. |
| agent-usage-guard (mod) | C | "After consuming my whole usage window in a few minutes multiple times, I realised I needed a hook to... prompt me before submitting when cache had expired and content is too big" ([Show HN, 2026-10-22](https://news.ycombinator.com/item?id=50198936)) | 102 stars | Already a mod; holds fan-out and churn before spend. |
| flightdeck (mod) | O, A | "live agent dashboard in your terminal: context and cost, advisor timeline, every permission check, subagent cards and swimlanes" ([README](https://github.com/scasella/claude-flightdeck)) | 407 stars, since 2026-10-02 | Already does most of a generic dashboard. Observes only; changes no tool call. |
| filetree (mod) | A | "a live pane that shows which files Claude reads and edits, with git status, diffs... and guarded paths" ([repo](https://github.com/data-goblin/claude-code-filetree)); a similar Reddit mod: "I wanted a better file tree next to the chat without switching to an editor" ([r/ClaudeCode, 2026-10-04](https://reddit.com/r/ClaudeCode/comments/1wxcnzs/)) | 553 stars | Needs fullscreen and 110+ columns for the sidebar. |
| rich-statusline (mod) | A | "how full my context is and what's filling it, how close I am to the 5h and weekly limits, and which repo, branch, worktree and PR I'm in" ([r/ClaudeAI, 2026-10-05](https://reddit.com/r/ClaudeAI/comments/1wyjfm6/)) | Reddit post; no star data | Overlaps HUD and statusline tools. |
| Capital and Compute's 10 dashboard mods | A, O | Repo mod because Claude "was still working as if on main"; memory mod because auto memory past the limit is "dropped without a warning"; MCP tab because unused tools are "sent with every request" ([2026-10-03](https://capitalandcompute.net/md/claude-code-dashboard-mods.md)) | Not open source | Shows the shape a personal dashboard takes: one row per concern, a pane per detail. |
| context-meter, plan-meter, done-gate, secret-guard (mods) | A, C | "Twelve were marked complete before the latest code changes had been run or tested"; "I wanted the information from `/context` always visible" ([TDS, 2026-10-30](https://towardsdatascience.com/claude-code-mods-custom-hooks-to-fix-my-biggest-ai-coding-frustrations/)) | Blog | Done-gate "runs without a model, so it costs no tokens". |
| reinwatch (mod) | Or, C | Background tasks view lacks "per-agent new-token counts", runaway warnings and per-agent Stop inside a workflow ([README](https://github.com/sofumel/reinwatch); [Show HN, 2026-11-11](https://news.ycombinator.com/item?id=50452047)) | 3 stars | Already a mod; requires 2.1.333+. |
| agent-flow, subagent-ledger, "named subagents" (mods) | Or, O | Live tree of subagents beside the transcript ([agent-flow](https://github.com/Charlie0113-T/claude-agent-flow)); a pane that lists named subagents ([r/ClaudeAI, 2026-10-07](https://reddit.com/r/ClaudeAI/comments/1wzqp1o/), text removed) | 32 stars | Small projects; the demand is clearer than the adoption. |
| disler's hooks observability dashboard (out) | O | "Without observability, you're vibe coding at scale" ([repo](https://github.com/disler/claude-code-hooks-multi-agent-observability)) | 1.6k stars | Needed a server plus a hook per event. A mod reads the same events in process; it still needs an outside server to aggregate many sessions. |
| Shell hook collections (out) | C | 42 to 116 hooks per heavy user; "35 of those 42 hooks cannot emit a non-zero exit" (DareDev256); "Bash guard is regex over a raw string" (puretensor); Windows spawn cost 86-99 ms per hook (deafsquad) ([#91870](https://github.com/anthropics/claude-code/issues/91870)) | karanb192/claude-code-hooks 596; disler hooks-mastery 4.0k | Mods give typed input, typed failure (`.catch`), and in-process dispatch ("a p99 of 50μs per hook", poteat). |
| TDD Guard (out, hooks) | C | "When your agent tries to skip tests or over-implement, TDD Guard blocks the action" ([README](https://github.com/nizos/tdd-guard)) | 2.4k stars; now Probity | A mod could show red/green state in a band and use `tool.call` on structured input; the judgement model call stays the same. |
| claude-squad (out) | Or | "Manage instances and tasks in one terminal window... Each task gets its own isolated git workspace" ([README](https://github.com/smtg-ai/claude-squad)) | 9.0k stars | A mod lives in one session. It can spawn worktree-isolated subagents (`vcs.isolate`), but it cannot manage other top-level sessions' terminals. |
| Vibe Kanban (out) | Or | "I was feeling pretty useless working synchronously with coding agents. The 2-5 minutes that they take... often led me to distraction and doomscrolling" ([Show HN, 2025-07-11](https://news.ycombinator.com/item?id=44533004), 195 points) | 29.0k stars | Board across many agents and tools; a mod cannot replace it. |
| Conductor, crystal (out apps) | Or | "Create parallel Claude Code, Codex, and Cursor agents in isolated workspaces" ([conductor.build](https://www.conductor.build/)) | crystal 3.1k (now Nimbalyst) | Same as above. |
| cmux (out terminal) | Or, A | "Claude Code's notification body is always just 'Claude is waiting for your input' with no context" ([Show HN, 2026-02-19](https://news.ycombinator.com/item?id=47079718), 198 points) | 29.2k stars | A mod can send `$.ui.notify` with real context (which task, which question). It cannot be the terminal. |
| CrewTower notch app + mod | Or | Hooks "could never talk back"; the mod adds follow-ups, stop and compact from the notch ([Product Hunt](https://www.producthunt.com/p/crew-tower/claude-code-mods-let-other-apps-talk-to-a-running-session-here-s-what-i-built-with-one)) | No data | Shows the pattern for outside apps: a small mod as the bridge, over a local socket. |
| claude-code-log, claude-code-viewer (out) | O | Render transcript JSONL as HTML ([repo](https://github.com/daaain/claude-code-log)) | 1.3k each | A mod can read `$.session.messages()` live; history browsing across sessions stays easier outside. |
| prompt-rail, better-rewind, replay-theater (mods) | E, A | A rail of past prompts to hover and jump to ([repo](https://github.com/oikon48/prompt-rail)); `/replay` steps through the last turn's edits (Anthropic sample) | 83 stars; playground 1.7k | Already built. |
| transcript-redactor, honmoon-redact, secret-box (mods) | C | Swap secrets for placeholders in tool output before Claude reads them ([Capital and Compute list](https://capitalandcompute.net/md/best-claude-code-mods.md)) | ray-amjad repo 144 stars | Uses `session.append`, which shell hooks could not do cleanly. |
| terminal-browser (mod) | E | "A real browser inside your terminal" ([repo](https://github.com/zenbu-labs/terminal-browser)) | 5.4k stars, the most-starred mod repo | Not related to your goals, but shows panes can host heavy UI. |
| Mindful-Claude, pixelband, cc-arcade, Clawd office (mods) | E | Pass time while a turn runs; "Zero tokens, nothing leaves your machine" ([pixelband](https://reddit.com/r/ClaudeCode/comments/1wsltwe/)) | Mindful-Claude 112 | Signals that people want the waiting time used. The "Bring Back Buddy" issue (2,129 reactions, [#45596](https://github.com/anthropics/claude-code/issues/45596)) says the same about companionship, not productivity. |
| Built-in mods: `/diff`, You should know, easel charts, agents-md | A, O | `/diff` pane; a side agent flags missed things ("saved me from discarding work unintentionally", [Latent Space](https://latent.space/p/claude-mods)); auto charts for time-series MCP results | Built in | Do not rebuild. Read their source as examples ([anthropics/claude-code/mods](https://github.com/anthropics/claude-code/tree/main/mods)). |

**Catalogue size.** karanb192/awesome-claude-code-mods scanned 6,092 mods in 3,048 repos on 2026-10-22 ([Capital and Compute](https://capitalandcompute.net/md/best-claude-code-mods.md)) and 9,562 mods on 2026-12-01 ([README](https://github.com/karanb192/awesome-claude-code-mods), 1.1k stars). Capital and Compute's curated table of 61 mods is the best map of what exists: usage meters, context meters, activity panes, PR/CI watchers, guards, redactors, and a long tail of toys.

## 4. Pain points mods could fix

1. **Cold-cache and quota surprises.** "After consuming my whole usage window in a few minutes multiple times" ([HN](https://news.ycombinator.com/item?id=50198936)); "maxed out my ~5hr cap in 18 minutes" ([HN](https://news.ycombinator.com/item?id=48311705)); quota not visible in the CLI ([#13585](https://github.com/anthropics/claude-code/issues/13585), 135 reactions). Mod fix: `session.measure` gives `promptCache.expiresAt` and `rateLimits`; a `prompt.submit` hook can hold a cold, large send. Already well served by cache-tax, Cache Keeper and agent-usage-guard.
2. **Not seeing what was read or touched.** "No indication of WHICH file... User must expand every single Read" ([#21151](https://github.com/anthropics/claude-code/issues/21151)). Mod fix: a `ToolUse` render hook can put the path on the collapsed row; a pane can list files per turn. Partly served by filetree and flightdeck.
3. **"Done" that wasn't tested.** "Twelve were marked complete before the latest code changes had been run or tested" ([TDS](https://towardsdatascience.com/claude-code-mods-custom-hooks-to-fix-my-biggest-ai-coding-frustrations/)); "I can't trust it to tell me whether it was able to do what I asked" ([HN, 2025-08-11](https://news.ycombinator.com/item?id=44864185)). Mod fix: track Bash test runs vs. edits; flag at `turn.complete`.
4. **Plan mode that doesn't hold.** Plan mode is prompt reinforcement, not tool-layer enforcement ([Ronacher, 2025-12-17](https://lucumr.pocoo.org/2025/12/17/what-is-plan-mode/)); several GitHub issues report edits during plan mode ([earlier report](working-modes-research.md)). Mod fix: `tool.call` deny with a fail-closed `.catch`.
5. **Leaky shell-hook guards.** Regex over raw Bash strings; hooks that fail silently; per-hook process spawn cost ([#91870](https://github.com/anthropics/claude-code/issues/91870)). Mod fix: structured input, `.catch`, in-process dispatch, `$.fs.stat(..., { resolve: true })` for a `realPath` allow-list (REF line 307).
6. **Runaway subagents and workflows you "can't interact with."** ([HN](https://news.ycombinator.com/item?id=48311705)). Mod fix: `agent.spawn` caps, `turn.step` token counting by `agentId`, a pane with Stop. Partly served by reinwatch.
7. **Many sessions, no context in notifications.** cmux's founder on "Claude is waiting for your input" with no context ([HN](https://news.ycombinator.com/item?id=47079718)); "How do you find which Claude pane is waiting on you when you run several in tmux?" ([r/ClaudeAI, 2026-09-30](https://reddit.com/r/ClaudeAI/comments/1wtrh34/), text removed). Mod fix: `$.ui.notify` with the actual question; `$.store` as a shared board across your own sessions (Cache Keeper's `/board` does this).
8. **Parallel edits colliding.** Same-file edits and review bottleneck ([Towards AI, 2026-11-07](https://pub.towardsai.net/i-ran-4-claude-code-agents-in-parallel-the-bottleneck-was-me-f596bc7f393e)). Mod fix: Collision Guard's pattern (shared `$.store` of recent edits, `tool.call` ask). Merging and review stay a human job.
9. **Statusline overload.** One line "became too crowded to read at a glance" ([Capital and Compute](https://capitalandcompute.net/md/claude-code-dashboard-mods.md)). Mod fix: band plus pane.
10. **Attention cost of mods themselves.** "Every mod I add is another piece of information I need to give my attention to" ([Latent Space](https://latent.space/p/claude-mods)). Design rule: quiet by default, show only on change or threshold.

## 5. Candidate mods

Effort: **S** under 2 hours, **M** about half a day, **L** more than a day. All rely on `$.state` atoms for anything drawn (REF line 212) and register commands in `session.start` (EX `pane.tsx`).

### Awareness

**A1. Glass box: what the agent touched (rank 2). Effort M.**
- *Shows:* a pane of the current and last turns, grouped by agent: files read, files edited (with +/- lines), commands run with exit status, MCP calls. Paths also appear on collapsed `Read` rows.
- *APIs:* `tool.call` (record `tool`, input path or command, `e.agentId`, then the result after `await next(e)`); `turn.start` to open a turn group; `ui.render` on `Pane` and `ToolUse`; `$.state` atom with a `shape` tag; `$.command.register('/glass')`; optional `$.fs.write` of a JSONL trail for later queries.
- *Evidence:* #21151, The Register, disler's dashboard, filetree's 553 stars.
- *Overlap, frankly:* flightdeck and filetree already cover most of this. Install them first. Build your own only if you want the trail persisted per experiment (it feeds A-X1) or grouped by subagent the way you think.
- *Risks:* noise; keep the pane opt-in and the band one line.

**A2. Session compass. Effort S.** Band with branch, worktree, linked PR, dirty file count, and the goal you set with `/goal-note`. APIs: `$.vcs.detect`, `$.process.run(['gh', ...])` on a 5-minute `$.clock.every`, `AbovePrompt`. Evidence: Capital and Compute's repo mod; where-am-i. Overlap: statusline already shows branch; low novelty.

**A3. Cross-session collision warning. Effort S.** Already built as Collision Guard. Install it rather than build.

### Observability

**O1. Request-level token and cache chart. Effort M.**
- *Shows:* a `Raster` sparkline per request of input, cached-read and output tokens, and cache warmth countdown; turn totals in the band.
- *APIs:* `turn.step` streaming hook (async generator, `yield* next(e)`) for per-request usage, `session.measure` for context, cache and rate limits, `$.clock.after` from `promptCache.expiresAt`, `ui.render` `Pane` with `Raster`, `$.ui.blit` for cheap repaints.
- *Evidence:* the docs' own suggested first mod ("a pane that charts how full your context is after each request", [overview](https://code.claude.com/docs/en/plugins/mods/overview)); usage tools' star counts.
- *Overlap:* token-weather, context-bar, cctop, flightdeck, `/usage`. Good learning mod, low novelty. Fold its data into X1 instead of shipping it alone.

**O2. Prompt and tool drift radar. Effort S.** Records the system prompt sections and tool list hash at each `prompt.compose` / `tool.list` and flags a change. Exists (drift-radar, 0 stars). Useful for experiments that compare versions.

**O3. OTel span exporter. Effort M.** `$.telemetry.log({ to: "collector" })` per tool call and turn with durations. Only worth it if you already run a collector; the built-in OpenTelemetry export covers most of it.

### Control

**C1. Done gate (rank 3). Effort S to M.**
- *Does:* tracks the last `Edit`/`Write` time and the last test or typecheck run (Bash commands matching your configured patterns, with exit code). At `turn.complete`, if edits came after the last green run, shows a red band "edits since last test run: 4 files" with a **Run checks** button. The button calls `$.prompt.submit` with `consent` and a fixed prompt, so it is your turn, not an automatic one. Optional strict mode: a `classic.Stop` hook that returns a block reason.
- *APIs:* `tool.call` on `Edit|Write|Bash` (inspect `e.command`, read `isError` after `next`), `turn.complete`, `AbovePrompt`, `$.prompt.submit`, `userConfig` for test patterns.
- *Evidence:* TDS done-gate; Cherny's verification-loop tip in the [earlier report](working-modes-research.md); TDD Guard's 2.4k stars.
- *Overlap:* `/goal` and Stop-hook recipes exist. This version costs no tokens and is visible, which they are not.
- *Risks:* pattern matching on commands misses custom runners; make patterns configurable.

**C2. Plan gate (rank 4). Effort M.**
- *Does:* while a plan is "open", `tool.call` denies `Edit`/`Write`/`NotebookEdit` outside `openspec/` and `plans/` with a reason the model reads. A band shows "Plan: draft, 0/7 tasks" and an **Approve** button; after approval the band shows task progress parsed from the active OpenSpec change's `tasks.md`.
- *APIs:* `tool.call` with `.catch(($, e, next) => next.called ? next(e) : { deny })` to fail closed; `$.fs.stat(path, { resolve: true })` for a `realPath` allow-list; `$.fs.read` of `tasks.md` on `tool.call` of Edit to that file; `$.state` with `lasts: "transcript"` so approval survives resume; `AbovePrompt` + `Button`; `/plan-gate` command.
- *Evidence:* Ronacher on plan mode; plan-mode edit bugs; TDS plan-meter ("I had to keep opening the files to check progress"); goalpost-guard.
- *Overlap, frankly:* test built-in plan mode first (the earlier report's ten-try test). If it holds on your build, keep only the progress band.
- *Risks:* `Bash` can still write files (`sed -i`, `>`). Either deny Bash writes by pattern (leaky) or accept the gate as a guard for file tools only.

**C3. Secret redaction. Effort S.** `session.append` on `tool-result` and `attachment` doors with `$.session.redact`. Exists (transcript-redactor, honmoon). Your repo memory says the root `.env` holds real keys, so install one rather than build.

**C4. Spend and fan-out guard. Effort M.** Exists as agent-usage-guard and cache-tax. Install.

### Orchestration

**Or1. Agent board with caps (rank 5). Effort M.**
- *Shows:* a pane of cards, one per agent from `$.agent.list()`: type, description, status, parent, tokens and active time, tools called; a **Stop** button and a **View** button.
- *Does:* refuses a new spawn past N concurrent or N per turn (`agent.spawn` returns `{ deny }`), warns when one agent repeats the same tool call 5 times.
- *APIs:* `agent.spawn` (count, cap, skip `e.resume`), `turn.step` keyed by `agentId` for tokens, `tool.call` with `e.agentId`, `agent.report` to mark done and keep the report's first line, `$.agent.limits()`, `$.ui.view({ agentId })` from the button, `Pane`.
- *Evidence:* "62 subagents" quota burn and "can't interact" ([HN](https://news.ycombinator.com/item?id=48311705)); reinwatch's "Why" list.
- *Overlap:* reinwatch and agent-flow do parts; Claude Code's background tasks view lists tasks. Build it if you plan multi-agent experiments, because X1 can then record per-agent cost.
- *Risks:* how to stop a running agent from a mod is the part to verify in DTS before you promise a Stop button; reinwatch does it, so it is possible on 2.1.333+.

**Or2. Fan-out launcher. Effort L.** `/fanout <task file>` spawns one subagent per task with `$.agent.spawn` in worktrees (`isolation: "worktree"`), tracks them on the Or1 board, and at the end lists changed files per worktree with `$.vcs.status`. Evidence: Kakkar and Cherny run 5+ parallel tasks. Overlap: `/batch`, agent teams and dynamic workflows already do dispatch. Build only after Or1, and only if `/batch` does not fit.

**Or3. Follow-up queue. Effort S.** A pane where you type the next prompts while Claude works; each goes in with `$.prompt.submit({ wait: false })` or after the turn. Claude Code already queues typed messages, so value is small.

**Or4. Session inbox. Effort M.** Use `session.receive` and `$.session.send` to pass notes between your own sessions, shown in a band. CrewTower shows the outside-app version. Skip unless you run several sessions daily.

### Experimentation

**X1. Experiment ledger (rank 1). Effort M.**
- *Does:* `/exp start "hypothesis"` names an experiment and snapshots settings; the run collects metrics; `/exp end pass|fail "note"` writes one record; a pane compares records.
- *APIs:* `$.command.register`; `$.state` with `lasts: "transcript"` for the open experiment; `$.session.model()`, `$.session.version()`, `$.session.usage()`; `turn.complete` usage and `session.measure` for tokens, cost estimate and cache; `tool.call` counts (edits, reads, Bash, failures); `agent.spawn` count; `$.vcs.diff({ isStatOnly: true })` at the end; `session.end` (1.5 s budget) as a fallback writer; `$.fs.write` of JSONL into `study/<topic>/learning-records/` (one file per record, since `$.fs.write` is not atomic) or `$.store` for the index; a `Pane` table with a `Raster` bar per metric.
- *Evidence:* HN commenters call PR counts "a lousy metric" and ask for measurement ([HN](https://news.ycombinator.com/item?id=47494890)); usage-tool demand; your own repo's `learning-records/` convention.
- *Overlap:* `/usage` and OpenTelemetry give totals with no hypothesis or verdict attached. No catalogue entry I read does this.
- *Risks:* cost is an estimate; label it (REF line 305). Keep the record free of secrets, since the model can read transcript data (REF line 269).

**X2. Model and effort A/B router. Effort M.** For a tagged experiment, rewrite `agent.spawn`'s `model` for subagents, or set effort; the ledger records which arm ran. APIs: `agent.spawn` `next({ ...e, model })` (docs reference "Subagent starts"). Risk: switching the main thread's model loses the cache; route subagents only.

**X3. Prompt variant switcher. Effort S.** `prompt.section` adds one experimental section, toggled by a command. Costs a cache rebuild on every toggle (`breakPromptCache`), so toggle per new session only.

### Ranking

| Rank | Mod | Group | Effort | Novelty vs. existing |
|---|---|---|---|---|
| 1 | Experiment ledger (X1) | Experimentation, observability | M | High |
| 2 | Glass box (A1) | Awareness | M | Low to medium; flightdeck and filetree overlap |
| 3 | Done gate (C1) | Control | S-M | Medium |
| 4 | Plan gate (C2) | Control | M | Medium; test plan mode first |
| 5 | Agent board with caps (Or1) | Orchestration | M | Medium; reinwatch overlaps |
| 6 | Request-level token chart (O1) | Observability | M | Low; fold into X1 |
| 7 | Model/effort A/B router (X2) | Experimentation | M | Medium |
| 8 | Fan-out launcher (Or2) | Orchestration | L | Low; `/batch` overlaps |
| Install, don't build | cache-tax or Cache Keeper, agent-usage-guard, transcript-redactor, Collision Guard, flightdeck | | | |

### Top 5 sketches

**1. Experiment ledger.** `session.start` registers `/exp` and opens nothing. `/exp start "plan mode cuts rework"` writes an atom `{ id, hypothesis, startedAt, model, version, permissionMode }` with `lasts: "transcript"`, and the band shows one dim line: `exp-014 · 12m · 210k tok · $1.80 est · 37 calls`. Hooks on `tool.call` (count by tool and by success), `turn.complete` (add `usage`), `session.measure` (latest context and cache figures) and `agent.spawn` (count) update the atom through `update()`. `/exp end pass "needed 2 corrections"` calls `$.vcs.diff({ isStatOnly: true })` for files and lines, then writes `learning-records/exp-014.json` with `$.fs.write` and appends the id to a `$.store` index. `/exp list` opens a pane: one row per experiment, columns for tokens, cost, calls, files, lines and verdict, with a `Raster` bar for tokens so outliers stand out. A `session.end` hook writes a partial record marked `unfinished` if you forget `/exp end`.

**2. Glass box.** One `tool.call` hook records `{ turn, agentId, tool, target, ok }` where `target` is the file path, command head or MCP tool name, and writes it after `await next(e)` so the result is known. A `turn.start` hook bumps the turn number. The pane (`/glass`) shows the current turn first: a header line per agent (`main`, then each subagent's description from `$.agent.list()`), and under it `R src/app.ts`, `E src/app.ts +12 -3`, `$ pnpm test (exit 1)`. Older turns collapse to one line each. A `ui.render` hook on `ToolUse` for `Read` appends the basename to the collapsed row so you do not need ctrl+o. The atom keeps the last 500 entries; an optional JSONL trail goes to `.claude/activity/<session>.jsonl` for X1 to read.

**3. Done gate.** `userConfig` holds test patterns such as `^(pnpm|npm) (run )?test`, `^pytest`, `^uv run pytest`, `^tsc`. `tool.call` on `Edit|Write|NotebookEdit` stamps `lastEditAt` and adds the path to a dirty set. `tool.call` on `Bash` matches the command, awaits `next(e)`, and on success stamps `lastGreenAt` and clears the dirty set, or on failure stores the failing command. `turn.complete` decides the band: green `checks pass after last edit`, amber `3 files edited since last check run` with a **Run checks** button, red `last check failed: pnpm test` with **Show** and **Fix** buttons. **Run checks** calls `$.prompt.submit({ text: 'Run the project checks and report results only.', consent })` from the press. It never blocks by default. Strict mode adds a `classic.Stop` hook that blocks once with the reason, so the model runs the checks before it stops.

**4. Plan gate.** State: `{ status: 'off' | 'draft' | 'approved', change, approvedAt }` with `lasts: "transcript"`. `/plan-gate on <change>` sets `draft`. While `draft`, a `tool.call` hook on `Edit|Write|NotebookEdit` resolves the target with `$.fs.stat(path, { resolve: true })` and denies anything whose `realPath` is outside `openspec/changes/<change>/` or `plans/`, with the reason "Plan gate: the plan for <change> is not approved yet. Edit only the plan files." Its `.catch` denies when the hook itself failed. The band reads `Plan gate: draft · openspec/changes/<change>` with **Approve** and **Off** buttons. **Approve** sets `approved` and posts a `$.session.append({ type: 'user' })` note "The user approved the plan; implementation may start." After approval the band reads `Plan: 4/9 tasks` from the change's `tasks.md`, re-read after each edit to that file.

**5. Agent board with caps.** `agent.spawn` counts live agents (skipping `e.resume`), returns `{ deny: 'agent cap 4 reached; wait for one to finish' }` past `userConfig.maxConcurrent`, and otherwise passes. A `turn.step` generator forwards every chunk with `yield* next(e)` and, on the usage chunk, adds tokens to the map keyed by `e.agentId`. `tool.call` with `e.agentId` counts calls and keeps the last call's signature to spot five identical calls in a row. `agent.report` marks the agent done and keeps the report's first line. The pane (`/agents-board`) shows one card per agent: `Explore · "map the auth code" · running · 84k tok · 3m · 41 calls` with **View** (`$.ui.view({ agentId })`) and **Stop**. A warning row appears at the top when an agent repeats calls or passes the token cap, and `$.ui.notify` fires once for it.

## 6. Sources

### Read in full

**Primary: engine build 2.1.346 (local files)**
- `plugin-authoring/reference.md` (REF), `look.md`, `types/claude-code.d.ts` (DTS, grepped), `examples/pane.tsx`, `band.tsx`, `tool-call.ts`, `menu.tsx`, `look.ts`, under `/private/tmp/claude-502/bundled-skills/2.1.346/bdfa015355f2a5002de2635ad9096037/`

**Primary: Anthropic**
- Customize Claude Code with mods, 2026-10-01: https://claude.com/blog/claude-code-mods
- Mods overview (docs, read 2026-12-13): https://code.claude.com/docs/en/plugins/mods/overview
- Mods reference, limits and render sites (docs, read 2026-12-13): https://code.claude.com/docs/en/plugins/mods/reference
- CHANGELOG, 2.1.287 "Added Claude Mods" and later mod entries: https://github.com/anthropics/claude-code/blob/main/CHANGELOG.md
- Design thread "Mods - make Claude 10x more extensible", opened 2026-09-03, 289 comments, first ~60 read: https://github.com/anthropics/claude-code/issues/91870
- Built-in mod sources: https://github.com/anthropics/claude-code/tree/main/mods
- Sample mods (token-weather, blast-radius, replay-theater), repo created 2026-09-25, 1.7k stars: https://github.com/anthropics/claude-code-playground/tree/main/claude-code/mods

**Blogs and articles**
- Dan McAteer, Claude Mods, Latent Space, 2026-10-21: https://latent.space/p/claude-mods
- Chien Vu Minh, Claude Code Mods: custom hooks to fix my biggest AI coding frustrations, Towards Data Science, 2026-10-30: https://towardsdatascience.com/claude-code-mods-custom-hooks-to-fix-my-biggest-ai-coding-frustrations/
- Capital and Compute, Best Claude Code mods and where to find them, 2026-10-02, updated 2026-10-24: https://capitalandcompute.net/md/best-claude-code-mods.md
- Capital and Compute, Claude Code dashboard mods: the set we built and use, 2026-10-03: https://capitalandcompute.net/md/claude-code-dashboard-mods.md
- yage.ai, Claude Code mods vs. DSH, 2026-10-03 (first half read): https://yage.ai/share/claude-code-mods-dsh-en-20261003.html
- Jamie Tanna, Avoiding being a meat proxy with Claude Code mods, 2026-11-03: https://www.jvt.me/posts/2026/11/03/honest-claude-meatproxy/
- Said Altan, CrewTower mod, Product Hunt, approx. 2026-10: https://www.producthunt.com/p/crew-tower/claude-code-mods-let-other-apps-talk-to-a-running-session-here-s-what-i-built-with-one
- Conductor site (no dates on page): https://www.conductor.build/

**Hacker News (via Algolia API)**
- Show HN: agent-usage-guard, 2026-10-22, 28 points: https://news.ycombinator.com/item?id=50198936
- Show HN: Reinwatch, 2026-11-11: https://news.ycombinator.com/item?id=50452047
- Avoiding being a meat proxy with Claude Code mods, 2026-11-04: https://news.ycombinator.com/item?id=50365976
- Show HN: Claude Code Usage Monitor, 2025-06-19, 245 points: https://news.ycombinator.com/item?id=44317012
- Show HN: Vibe Kanban, 2025-07-11, 195 points: https://news.ycombinator.com/item?id=44533004
- Show HN: cmux, 2026-02-19, 198 points: https://news.ycombinator.com/item?id=47079718
- Claude Code: everything you can configure that the docs don't tell you, approx. 2026-06, 326 points (no mod discussion): https://news.ycombinator.com/item?id=48318174

**Reddit (via the PullPush archive; scores not reliable)**
- Claude Mod: VS Code style file explorer pane, r/ClaudeCode, 2026-10-04: https://reddit.com/r/ClaudeCode/comments/1wxcnzs/
- Mod with a richer statusline view, r/ClaudeAI, 2026-10-05: https://reddit.com/r/ClaudeAI/comments/1wyjfm6/
- Forked Cache Keeper into cache-status plus a VS Code status bar, r/ClaudeCode, 2026-10-10: https://reddit.com/r/ClaudeCode/comments/1x298pv/
- pixelband: animated pixel art above the prompt, r/ClaudeCode, 2026-09-28: https://reddit.com/r/ClaudeCode/comments/1wsltwe/
- Titles only (body removed): named subagents pane, r/ClaudeAI, 2026-10-07: https://reddit.com/r/ClaudeAI/comments/1wzqp1o/ ; mod that hands work to Codex and Gemini, r/ClaudeAI, 2026-10-12: https://reddit.com/r/ClaudeAI/comments/1x466ia/ ; which tmux pane is waiting, r/ClaudeAI, 2026-09-30: https://reddit.com/r/ClaudeAI/comments/1wtrh34/

**GitHub repos and issues (stars read 2026-12-13)**
- awesome-claude-code-mods, 1,147 stars, created 2026-09-15: https://github.com/karanb192/awesome-claude-code-mods
- cache-tax, 516: https://github.com/karanb192/cache-tax
- nateherkai/claude-code-mods, 207: https://github.com/nateherkai/claude-code-mods
- agent-usage-guard, 102: https://github.com/rbartoli/agent-usage-guard
- reinwatch, 3: https://github.com/sofumel/reinwatch
- flightdeck, 407: https://github.com/scasella/claude-flightdeck
- claude-code-filetree, 553: https://github.com/data-goblin/claude-code-filetree
- hamzafer/claude-code-mods, 557: https://github.com/hamzafer/claude-code-mods
- terminal-browser, 5,386: https://github.com/zenbu-labs/terminal-browser
- prompt-rail, 83: https://github.com/oikon48/prompt-rail
- claude-agent-flow, 32: https://github.com/Charlie0113-T/claude-agent-flow
- ray-amjad/claude-code-mods, 144: https://github.com/ray-amjad/claude-code-mods
- Claude HUD, 29,374: https://github.com/jarrodwatts/claude-hud
- ccusage, 19,868: https://github.com/ryoppippi/ccusage
- ccstatusline, 13,784: https://github.com/sirmalloc/ccstatusline
- Claude-Code-Usage-Monitor, 8,835: https://github.com/Maciek-roboblog/Claude-Code-Usage-Monitor
- claude-squad, 8,970: https://github.com/smtg-ai/claude-squad
- vibe-kanban, 28,988: https://github.com/BloopAI/vibe-kanban
- cmux, 29,170: https://github.com/manaflow-ai/cmux
- crystal (now Nimbalyst), 3,133: https://github.com/stravu/crystal
- TDD Guard, 2,401: https://github.com/nizos/tdd-guard
- disler hooks observability, 1,590; hooks-mastery, 4,004: https://github.com/disler/claude-code-hooks-multi-agent-observability, https://github.com/disler/claude-code-hooks-mastery
- karanb192/claude-code-hooks, 596: https://github.com/karanb192/claude-code-hooks
- claude-code-log, 1,284: https://github.com/daaain/claude-code-log
- Issue #21151 "No indication of WHICH file for READ tool", 2026-01-27, 186 reactions: https://github.com/anthropics/claude-code/issues/21151
- Issue #13585 "Add Quota Information Access to Claude Code CLI", 2025-12-10, 135 reactions: https://github.com/anthropics/claude-code/issues/13585
- Issue #45596 "Bring Back Buddy", 2026-04-09, 2,129 reactions: https://github.com/anthropics/claude-code/issues/45596

**Carried over from the earlier report** (read there in full; see [working-modes-research.md](working-modes-research.md) for the full list): The Register 2026-02-16, Ronacher 2025-12-17, HN dynamic workflows (48311705), HN "How I'm productive" (47494890), HN "Claude Code is all you need" (44864185), Towards AI 2026-11-07.

### Seen in search snippets only (unverified)
- Boris Cherny announcing mods on 2026-09-14 (search snippet; X not reachable)
- The New Stack, "No reason why everyone should have an identical Claude experience" (headline only; body did not load): https://thenewstack.io/anthropic-claude-code-mods-plugins/
- explainx, "1,740 public mods" three days after launch: https://explainx.ai/blog/claude-code-mods-community-extensions-2026
- Claude Skins interface mod; cryptobriefing; GIGAZINE (2026-10-02); levelup.gitconnected "Claude Code just got mods"; python.plainenglish "9 mods worth installing"; uxplanet "5 best Claude Code mods"; MindStudio and Better Stack mod guides; StationX guide; docs.kanaries.net "15 community examples"
- VS Code pane bug report "#101403" and Browser-pane feature request "#100202" (claudeissues.com mirror only): https://claudeissues.com/issue/101403-bug-vs-code-extension-mod-pane-never-draws-but-ui-open-resolves-isplaced-true
- Reddit titles without bodies: "What are some useful usecases for Claude Mods?" (r/ClaudeCode, 2026-09-14), "Live architecture diagram that lives in a side pane" (r/ClaudeAI, 2026-10-04), "Made Clawd a little office that lives in a pane" (2026-10-02)
