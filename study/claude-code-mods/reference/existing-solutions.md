# Existing solutions for an agent progress board (A) and a model router (B)

Researched 2026-12-14. Every repo below was shallow-cloned and its README and hooks source read. Nothing was installed or run. "Claimed" marks a README statement I could not confirm in source.

## Answer

**A, agent progress board: nothing fits fully. Install agent-monitor to try it, then fork it.** [GarvitNangru/claude-code-mods `agent-monitor`](https://github.com/GarvitNangru/claude-code-mods/tree/main/mods/agent-monitor) is the closest standalone mod. It draws a progress bar above the prompt and a side pane with the plan and every subagent's model, context, step count, estimated cost and run time. It misses three things you asked for. Its plan comes from its own `progress` tool, not from TodoWrite. It shows each agent's latest context size, not cumulative tokens. It has no ETA. Its source is 712 lines, MIT, and was updated 2026-12-08, so it is a small fork.

```
/plugin install agent-monitor --marketplace GarvitNangru/claude-code-mods
```

If you want zero code today, pair it with [is-it-done-yet](https://github.com/gclbck-crealore/is-it-done-yet-mod). That mod reads TodoWrite and TaskCreate/TaskUpdate and shows "N of M" with a rate-based ETA, but it shows no subagents.

**B, model router: AutoMode is the only mod that does what you described, but it does far more than you asked.** [mralexivy/AutoMode](https://github.com/mralexivy/AutoMode) classifies each prompt with Haiku on your own Claude login (no key, no proxy). It moves easy prompts to Haiku or Sonnet and holds a switch unless the saving pays back the cache rewrite, which I confirmed in source. The cost is scope. Its "guardian" is on by default. It compacts with Haiku, cuts tool output over 12,000 characters, can end turns, rewrites piped test commands, denies git writes from subagents, and runs cheaper-model experiments on your own tasks. Turn the guardian and the adaptive experiments off before you trust any savings number.

```
/plugin marketplace add mralexivy/AutoMode
/plugin install automode@automode
```

**If you only want subagents routed, which is the cache-safe half, skip the mods.** Set `CLAUDE_CODE_SUBAGENT_MODEL=sonnet` (or `haiku`), which is built in and documented. No mod I found uses a Haiku classifier on your own login to pick each subagent's model. That mod is about 60 lines (see [Gaps](#gaps-a-small-custom-mod-or-fork-would-fill)).

## Why switching the main thread's model is the hard part

The mod reference for 2.1.346 states it directly. A model switch changes the request prefix, and on every model that "loses the prompt cache from that point on" (reference.md lines 282 and 292). The next main-thread request after a switch rewrites the whole conversation into the new model's cache. A subagent has its own thread, so picking its model at `agent.spawn` costs no cache at all. Two consequences shape the B table:

- **Per-step routing of the main thread is the worst case.** Each step that changes the model pays a full cache write. Routing that decides once per prompt and holds is cheaper. Routing that also requires the saving to beat the rewrite is the safest.
- **Subagent-only routing has no cache cost**, so a simple classifier is enough there.

`turn.step` lets a hook rewrite `model` per request (`next({ ...e, model })`, `TurnStepInput` in claude-code.d.ts line 22045). `$.model.classify(text, labels, { model })` defaults to "the engine's small fast model" and bills as a normal completion (d.ts lines 2044 and 3713).

## Idea A: agent progress board

Requirements: **Todo** = TodoWrite/Task progress as done / in progress / pending and "N of M". **Stages** = every subagent with running / done / waiting. **Tokens** and **Cost** = per subagent. **ETA**. **Pane** = live beside the chat.

| Candidate | Type | Todo | Stages | Tokens | Cost | ETA | Pane |
|---|---|---|---|---|---|---|---|
| agent-monitor (GarvitNangru) | mod | partial: own `progress` tool, plan as checklist, "2/4" | partial: running, finished, interrupted, failed; no waiting | partial: latest context and step count | yes, estimate from a price table | no | yes: band plus pane |
| savvy-progress (JohnnyVizz) | mod | partial: only from its own tool, which the savvy-flow skill calls | partial: running, done, failed, plus "planned" from savvy-flow | yes, cumulative per agent from `turn.step` | yes, estimate | no | yes |
| Flightdeck (scasella) | mod | no | partial: cards running/done, `max_tokens` flagged | yes: context and output tokens | no: session cost only, by design | no | yes, docked pane |
| reinwatch (sofumel) | mod | no | yes: running, done, stopped, with Stop button | yes: new tokens per agent | yes if you set `priceInput`/`priceOutput` | no | yes, pane plus band |
| moonlight mod-progress (v-amorim) | mod | partial: TaskCreate/TaskUpdate per loop; TodoWrite only as an icon | yes, incl. background shells; "waiting" only for its own GATES.md | yes | not confirmed | no | yes |
| Mission Control (dphase) | mod | yes: TodoWrite and TaskUpdate | partial: running agents with steps and current tool | no | no: session cost only | yes: per agent, median of past runs of the same type | yes, sidebar |
| is-it-done-yet (gclbck-crealore) | mod | yes: TodoWrite, TaskCreate/TaskUpdate, also markdown plans | no | session total only | session total only | yes: rate of tasks done | yes |
| Taskforge (ersinkoc) | mod | yes: kanban Pending / In progress / Done with owner agent | no | no | no | no | yes, sidebar |
| Deck (nvr0x5) | mod | yes: TodoWrite, Task tools, plan mode | partial: strip per agent with model, current tool, elapsed | no | no: daily/monthly spend | no: limit ETA only | partial: band above prompt |
| Claude HUD (jarrodwatts) | statusline plugin | yes: "(2/5)" line | partial: running/completed, model, elapsed | no | no | no | partial: status line below input |
| disler hooks observability | external web app | partial | partial | partial | no | no | no: browser, outside CLI |

### Details per candidate

**agent-monitor.** Repo [GarvitNangru/claude-code-mods](https://github.com/GarvitNangru/claude-code-mods), 34 stars, last commit 2026-12-08, MIT, 0 open issues, one maintainer. Built and tested on 2.1.292. Hooks: `agent.spawn`, `turn.step`, `turn.complete`, `prompt.compose`, `tool.describe`, `tool.check`, `ui.render`. Access: no `$.fs`, `$.process` or `$.http` calls in source; it calls `$.agent.list()`. The catalogue rates it reach L2 ("drives Claude") because it adds a tool and two sentences to the system prompt. That costs "a few hundred tokens to each request (they are cached)" (README), and Claude decides when to call it, so it "occasionally skips the bar". Agent rows come from `agent.spawn` and `turn.step` usage, so they are measured. Cost uses `USD_PER_MTOK` list prices with cache writes at the 1-hour rate.

**savvy-progress.** Repo [JohnnyVizz/claude-kit](https://github.com/JohnnyVizz/claude-kit/tree/main/plugins/savvy-progress), 485 stars, last commit 2026-10-13, MIT, tested on 2.1.286. 36 open issues, among them "named subagents (teammates) stay Running in the agents panel forever" (2026-11-11) and "band and agents panel not drawn in cloud sessions" (2026-10-17). Install: `/plugin marketplace add johnnyvizz/claude-kit` then `/plugin install savvy-progress@claude-kit`. Its `agent.spawn` hook appends a reporting brief to the prompt of `savvy-*` agents only. No fs, process or network calls. Per-agent tokens and cost come from `turn.step` (source lines 961-996). It is the best per-agent accounting I read, but the progress bar only works with savvy-flow.

**Flightdeck.** [scasella/claude-flightdeck](https://github.com/scasella/claude-flightdeck), 408 stars, v0.6.2 on 2026-11-19, MIT, needs 2.1.289+. Install: `/plugin marketplace add scasella/claude-flightdeck`, `/plugin install flightdeck@claude-flightdeck`, `/flightdeck`. It only observes. The README says it makes "no network requests, runs no processes, reads and writes no files", and grep found no such calls. It deliberately shows no per-agent cost ("the API has no per-agent cost"). No todo handling in source.

**reinwatch.** [sofumel/reinwatch](https://github.com/sofumel/reinwatch), 3 stars, last commit 2026-12-10, MIT, needs 2.1.333+. Install: `/plugin install reinwatch --marketplace sofumel/reinwatch`. Per-agent new tokens, active time, runaway warnings and a Stop that denies the agent's next tool calls. It keeps 30-day totals in `$.store`. README says no network, shell or model calls (not re-verified line by line).

**Mission Control.** [dphase/claude-mission-control](https://github.com/dphase/claude-mission-control), 3 stars, last commit 2026-10-27, **no license file**, so you may read it but not legally copy its code. Install: `/plugin install mission-control --marketplace dphase/claude-mission-control`. It has the only per-agent ETA I found: the median duration of the last 20 runs of the same agent type, shown only when the spread is small (source lines 270-285, 971-989). Risks: it calls Haiku after every turn to write a recap from recent messages (spends tokens), runs `git`, an inline `python` script over your transcript, and `open`/`xdg-open`.

**is-it-done-yet.** [gclbck-crealore/is-it-done-yet-mod](https://github.com/gclbck-crealore/is-it-done-yet-mod), 2 stars, last commit 2026-10-14, MIT, needs 2.1.287+. Install: `claude plugin marketplace add gclbck-crealore/is-it-done-yet-mod` then `claude plugin install is-it-done-yet@is-it-done-yet-mod`. Reach L1. It reads up to 250 markdown files in the project to find a plan, plus the task tools. ETA = elapsed time divided by progress gained (model.ts line 164). Its README carries a clear threat model.

**Taskforge.** [ersinkoc/claude-mods](https://github.com/ersinkoc/claude-mods), 26 stars, last commit 2026-10-20, MIT. A clean TodoWrite/TaskUpdate kanban that tags each card with the subagent that wrote it. Reach L1, draws only.

**Deck.** [nvr0x5/claude-deck](https://github.com/nvr0x5/claude-deck), 32 stars, last commit 2026-11-12, MIT, 2.1.286+. Install: `/plugin marketplace add nvr0x5/claude-deck`, `/plugin install deck@deck`. Reads TodoWrite and Task tools. Network: `$.http.fetch` to Open-Meteo, only if you set a city for the weather widget. Plays sounds; stores spend in `$.store`.

**Claude HUD.** [jarrodwatts/claude-hud](https://github.com/jarrodwatts/claude-hud), 29,377 stars, last commit 2026-12-08, MIT. It is a classic plugin that installs a status line command, not a mod. It needs Claude Code 2.1.260+ and Node 22.18+. Install: `/plugin marketplace add jarrodwatts/claude-hud`, `/plugin install claude-hud`, `/hud`. It parses the transcript JSONL, so agent rows have model and elapsed time only (`AgentEntry` in src/types.ts has no token fields). Runs in a Node process locked down with the permission model (claimed; the fence code exists in `fence.mjs`).

**disler/claude-code-hooks-multi-agent-observability.** 1,590 stars, last commit 2026-02-08, no license. Outside the CLI: shell hooks post events to a local server and a browser dashboard. Not beside the chat, and stale.

Also seen and not opened: Anthropic's official `session-report` plugin builds an HTML report from transcripts after the fact, not live. Catalogue entries `atc-progress`, `crab-band`, `live-status`, `session-radar`, `agent-deck` and several `savvy-progress` forks overlap the above, each under 10 stars.

## Idea B: model router

Requirements: **Classifier** = a cheap model (Haiku) classifies each request. **Cheaper** = easy work moves below Opus. **Cache** = how it handles the cache loss. **Granularity** = per turn or per step. **Subagents only** = can route subagents and leave the main thread alone. **Subscription** = works on a Claude plan without a proxy.

| Candidate | Type | Classifier | Cheaper | Cache | Granularity | Subagents only | Subscription |
|---|---|---|---|---|---|---|---|
| AutoMode (mralexivy) | mod | yes: Haiku judges via `$.model.complete` on your login | yes: Haiku / Sonnet / Opus ladder | yes: payback check, dwell, switch cap | decides per prompt, applies at every `turn.step`, re-plans mid-turn on compaction or cache expiry | partial: `subagentsEverySession` routes subagents while main routing is inactive; subagent model is rule-based, judge sets effort only | yes |
| claude-router (alexei-led) | mod | partial: external classifier (Jev default, Cloudflare, OpenAI, Valar) or local Ollama; no Haiku-on-login option found | yes | yes: vote streaks, payback and context-fit estimates | per turn, applied at `turn.step` | unclear: `subagentRouting` is separate, but manual mode also stops spawn routing (source line 3132) | yes, native; needs a classifier key or Ollama |
| model-router (promptadvisers) | mod | no: rules (read-only steps) | yes: Sonnet default, Haiku option | subagents mode is cache-safe; "steps/both modes can lose cache benefits" | per step | yes: `/router mode subagents` is the default | yes |
| agent-diet (VedantAndhale) | mod | no: by agent type | yes: Explore to Haiku by default | safe: subagents only | per spawn | yes | yes |
| subagent-models (escapeboy) | mod | no: fixed table per agent type | yes | safe | per spawn | yes | yes |
| switchboard (hamzafer) | mod | partial: external (Jev or OpenAI Decisions API), from the spawn's short label | yes | safe | per spawn | yes, subagents only | yes, plus a third-party key |
| use-haiku (midudev) | mod | no: you prefix a prompt with `_` | yes: that turn on Haiku | none; you pay a rewrite each way | per turn | no | yes |
| Built-in `CLAUDE_CODE_SUBAGENT_MODEL`, agent `model:`, `opusplan` | built in | no | yes | safe for subagents; `opusplan` switches at plan exit | per spawn; per mode | yes | yes |
| Claude Code Router (musistudio) | local proxy, outside CLI | partial: no classifier built in; Node.js script rules can call one | yes | not found in routing docs | per request (every step) | partial: the main model picks a subagent model from injected descriptions, via a prompt tag | risky: imports your Claude Code OAuth token |
| LiteLLM complexity router | gateway, outside CLI | partial: local heuristic by default, optional LLM classifier | yes | opt-in `cache_aware_routing` | per request | no | no: API keys |

### Details per candidate

**AutoMode.** [mralexivy/AutoMode](https://github.com/mralexivy/AutoMode), 278 stars, v0.12.0 on 2026-11-20, last commit 2026-11-21, MIT, 4 open issues. Needs 2.1.287+, README says tested on 2.1.318.
- **Cache handling (verified).** `hooks/lib/policy.ts` holds a switch unless the 25th-percentile saving over the expected remaining requests is more than 1.5 times the rewrite cost (`paybackFactor: 1.5`). It also needs 8 requests of dwell before a downgrade (`minDwellRequests`), allows at most 3 discretionary switches per task, and treats contexts under 20k tokens as cheap to switch. The band shows "↺ $0.07 to pay back" after a switch. The payback math credits claude-router and jev-router.
- **Granularity (verified).** `prompt.submit` sets a pending route. The v4 `turn.step` hook applies it to every request (`next({ ...e, model, effort })`, v4.ts line 1781). It re-plans mid-turn only on compaction or an expired cache.
- **Subagents (verified).** The `agent.spawn` hook sends built-in Explore to its own Haiku explorer agent. General-purpose agents in an Opus session go to Sonnet by rule. The Haiku judge picks only the effort there (v4.ts lines 2015-2036, 1232). With `subagentsEverySession`, subagents are routed even when main routing is inactive (v4.ts line 2008). Combined with `"activation": "picker"`, that should give subagent-only routing. That is my reading of the source, not tested.
- **Access.** Per its own README audit: `$.model.complete` 2 to 4 Haiku calls per new prompt; `$.fs` reads and writes in `~/.claude/plugins/data/automode/`; `$.process.run` for `chmod`, `rm -f` on its own files and read-only `git`; `$.env.get` checks whether `ANTHROPIC_API_KEY` is set; `$.turn.abort`. It makes no `$.http.fetch` calls. It ships six agents and a workflow.
- **Claims not verified.** "51% cheaper than plain Claude Code on Opus" comes from 5 sessions with one repetition per arm. "45% on 30 coding tasks" is also one repetition. The README itself calls this "a release signal, not a general law".

**claude-router.** [alexei-led/claude-router](https://github.com/alexei-led/claude-router), 55 stars, v1.38.0 on 2026-12-13, MIT, very active, needs 2.1.332+ (`MIN_CLAUDE_CODE`). Install: `claude plugin marketplace add alexei-led/claude-router`, `claude plugin install router@alexei-led-claude-router`. Defaults: Haiku for `micro` and `low`, Opus for `medium` and `high`. Risk: it sends your prompt and recent dialogue to the classifier you pick, which is typesafe.ai by default, unless you use local Ollama. Savings "are not measured" (README).

**model-router (promptadvisers).** [promptadvisers/claude-mods-starter-kit](https://github.com/promptadvisers/claude-mods-starter-kit), 24 stars, last commit 2026-10-02 (stale), LICENSE file is MIT. Install: `claude plugin marketplace add promptadvisers/claude-mods-starter-kit --scope user`, `claude plugin install model-router@claude-mods-kit --scope user`. Its subagent mode rewrites every subagent step to the cheap model at `turn.step`, so each subagent builds its own cache there. No classifier.

**agent-diet.** [VedantAndhale/claude-pro-kit](https://github.com/VedantAndhale/claude-pro-kit), 16 stars, last commit 2026-10-09, MIT. Sets a cheaper model on spawns of listed types (Explore by default) unless Claude named one. Reach L0, nothing sent anywhere. The built-in env var covers most of this.

**switchboard.** [hamzafer/claude-code-mods](https://github.com/hamzafer/claude-code-mods/tree/main/mods/switchboard), repo 557 stars, last commit 2026-11-25, MIT. Subagent-only, picks from a ladder with an external decision API within 4 seconds, falls back to no change, and shows per-subagent cost in `/route`. Reach L3: the spawn label leaves your machine.

**use-haiku.** [midudev/better-claude](https://github.com/midudev/better-claude), 326 stars, last commit 2026-12-13, MIT, 2.1.289+. Install: `/plugin marketplace add midudev/better-claude`, `/plugin install use-haiku@better-claude`. Manual, not a router, but it is the cleanest small example of per-turn `turn.step` rewriting.

**Built-in options.** From the [model configuration docs](https://code.claude.com/docs/en/model-config), read 2026-12-14. `CLAUDE_CODE_SUBAGENT_MODEL` sets the default model for subagents, teammates and workflow agents that name none; `CLAUDE_CODE_SUBAGENT_MODEL_FORCE` overrides even explicit ones. `opusplan` uses Opus in plan mode and Sonnet for execution. None classifies.

**Claude Code Router (CCR).** [musistudio/claude-code-router](https://github.com/musistudio/claude-code-router), 38,586 stars, v3.1.6 on 2026-11-21, MIT, 1,171 open issues, about 153k npm downloads in the last month. Install: `npm install -g @musistudio/claude-code-router@latest` or the desktop app; it listens on `127.0.0.1:3456`. It runs outside the CLI, so it sees every request, header and credential. Its subagent routing injects a model list into the `Agent`/`Task` tool description and has the main model write a `<CCR-SUBAGENT-MODEL>` tag. That changes the tool descriptions Claude Code sends and spends main-model tokens on the choice. Its provider import "reads local Claude Code OAuth credentials" to reuse your plan login. Expect breakage when Anthropic changes the client, and check your plan terms before you use it. An HN post from 2026-06-30 reports Claude Code fingerprinting third-party API routers (headline only). The README carries partner and affiliate links.

**LiteLLM.** [BerriAI/litellm](https://github.com/BerriAI/litellm), 65,042 stars, active. Its `complexity_router` scores each request locally on 7 weighted dimensions into 4 tiers. `cache_aware_routing` is opt-in and lets a warm model in the same or a higher tier win when cheaper. You run it as a proxy with API keys and point `ANTHROPIC_BASE_URL` at it, so it sees all traffic and does not use a Claude plan.

Also seen, not opened: Rayline ([Show HN, 2026-06-08](https://news.ycombinator.com/item?id=48448372)), a gateway that routes subagents to cheaper or on-device models. jev-router, jev-model-router, effort-pilot (routes effort, keeps the model unless you ask), Plagemes `smart-router`, `model-advisor` (suggests only), cablate `model-relay`, ucsandman `supervisor`, and alexandernicholson `agent-router` all appear in the catalogue, each under 120 stars.

## Gaps a small custom mod or a fork would fill

**A. Fork agent-monitor and add four things (about half a day).**
1. **Read TodoWrite and TaskCreate/TaskUpdate** in a `tool.call` hook instead of the `progress` tool. That removes the extra system-prompt text and the "Claude skips the bar" failure. Taskforge and is-it-done-yet (both MIT) show the parsing, including TodoWrite's lack of ids.
2. **Keep cumulative tokens per agent**, not just the latest context. Its `turn.step` hook already has `usage`; savvy-progress lines 961-996 show the sum.
3. **ETA, two kinds.** For todos, use elapsed time divided by tasks done (is-it-done-yet's rule). For agents, use the median past duration per `subagentType` kept in `$.store`. Mission Control has that idea but no license, so rewrite it rather than copy it.
4. **A "waiting" stage.** No candidate shows it, and the engine does not hand a mod a "deferred" flag. Infer it from a pending `tool.check` (waiting on you) or from a background agent with no `turn.step` for N seconds. Decide what "deferred" means to you before you build it.

**B. A subagent-only classifier mod (1 to 2 hours, about 60 lines).** One `agent.spawn` hook. Skip `e.resume` and any spawn where `e.model` is set. Call `$.model.classify(description + first 2k chars of prompt, ['haiku', 'sonnet', 'opus'])`, then `next({ ...e, model })`. Add a one-line band showing the pick. The main thread is never switched, so the cache is never lost. The cost is one Haiku request and roughly a second of latency per spawn. Nothing I found does exactly this on your own login. If you later want main-thread routing too, copy the payback rule from AutoMode's `policy.ts` (MIT) rather than inventing one.

**Version risk for both.** Every mod above was tested on 2.1.286 to 2.1.333. You run 2.1.346, and mods are early access, so expect to fix API drift in whatever you fork.

## Coverage notes

- Catalogue: karanb192/awesome-claude-code-mods `data/mods.json`, scanned 2026-12-01 against 2.1.333, 11,151 entries. Searched by description and hook events.
- Reddit through PullPush returned nothing after about 2026-10-13, so Reddit coverage is thin. No relevant posts turned up.
- Anthropic's official marketplace (anthropics/claude-plugins-official, plugin list read 2026-12-14) has no live dashboard or router plugin.
- Stars and dates were read from the GitHub API on 2026-12-14.

## Sources

Primary, local, read 2026-12-14:
- Mod reference and types for 2.1.346: `/private/tmp/claude-502/bundled-skills/2.1.346/bdfa015355f2a5002de2635ad9096037/plugin-authoring/reference.md` (lines 26-30, 282, 292, 305) and `types/claude-code.d.ts` (lines 2044, 3713-3725, 22045)
- Claude Code model configuration docs: https://code.claude.com/docs/en/model-config
- Background report: [mods-research.md](mods-research.md), sections 3 and 5

Catalogues and marketplaces, read 2026-12-14:
- awesome-claude-code-mods, 1,148 stars, data as of 2026-12-01: https://github.com/karanb192/awesome-claude-code-mods
- anthropics/claude-plugins-official, 49,813 stars: https://github.com/anthropics/claude-plugins-official

Idea A repos (source read; last commit date in brackets):
- agent-monitor [2026-12-08]: https://github.com/GarvitNangru/claude-code-mods/tree/main/mods/agent-monitor
- savvy-progress [2026-10-13]: https://github.com/JohnnyVizz/claude-kit/tree/main/plugins/savvy-progress
- Flightdeck [2026-11-18]: https://github.com/scasella/claude-flightdeck
- reinwatch [2026-12-10]: https://github.com/sofumel/reinwatch
- moonlight mod-progress [2026-12-10]: https://github.com/v-amorim/moonlight-claude-mods
- Mission Control [2026-10-27]: https://github.com/dphase/claude-mission-control
- is-it-done-yet [2026-10-14]: https://github.com/gclbck-crealore/is-it-done-yet-mod
- Taskforge [2026-10-20]: https://github.com/ersinkoc/claude-mods
- Deck [2026-11-12]: https://github.com/nvr0x5/claude-deck
- Claude HUD [2026-12-08]: https://github.com/jarrodwatts/claude-hud
- disler observability [2026-02-08]: https://github.com/disler/claude-code-hooks-multi-agent-observability

Idea B repos (source or docs read; last commit date in brackets):
- AutoMode [2026-11-21]: https://github.com/mralexivy/AutoMode
- claude-router [2026-12-13]: https://github.com/alexei-led/claude-router
- model-router [2026-10-02]: https://github.com/promptadvisers/claude-mods-starter-kit
- agent-diet [2026-10-09]: https://github.com/VedantAndhale/claude-pro-kit
- subagent-models [2026-10-09]: https://github.com/escapeboy/claude-code-kit
- switchboard [2026-11-25]: https://github.com/hamzafer/claude-code-mods
- use-haiku [2026-12-13]: https://github.com/midudev/better-claude
- Claude Code Router [2026-11-21]: https://github.com/musistudio/claude-code-router (routing doc: `docs/src/content/docs/en/configuration/routing.md`)
- LiteLLM complexity router README [read 2026-12-14]: https://github.com/BerriAI/litellm/tree/main/litellm/router_strategy/complexity_router
- npm `@musistudio/claude-code-router` downloads, 2026-11-13 to 2026-12-12: https://api.npmjs.org/downloads/point/last-month/@musistudio/claude-code-router

Hacker News (Algolia API, 2026-12-14):
- Claude Code Router, 2025-07-28, 160 points: https://news.ycombinator.com/item?id=44705958
- Show HN: Rayline routes Claude Code subagents to cheaper models, 2026-06-08: https://news.ycombinator.com/item?id=48448372
- Claude Code Is Quietly Fingerprinting China-Linked API Routers, 2026-06-30 (headline only): https://news.ycombinator.com/item?id=48730947
