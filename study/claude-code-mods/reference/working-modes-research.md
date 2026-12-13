# Claude Code modes: what developers use, and which custom modes to add

Research date: 2026-12-13. Feature facts come from Anthropic's docs at code.claude.com. Usage claims come from community posts, each cited.

## Coverage gaps

- **Reddit:** both the search tool and the fetch tool refuse reddit.com. No Reddit thread was read, so this report has no Reddit evidence. Hacker News, blogs, and GitHub stand in for it.
- **X/Twitter:** x.com returns HTTP 402 to the fetcher. Boris Cherny's January 2026 thread was read through a Thread Reader mirror and cross-checked against InfoQ's write-up. No other X posts were read directly.
- **HN dates:** Hacker News pages show relative dates ("8 months ago"). Dates below marked "approx." are worked out from those relative dates plus the item IDs.
- **Docs move fast:** the current docs describe features at roughly v2.1.330. Some community complaints refer to older behavior. Where a complaint has since been fixed, the table says so.

## Summary

1. **Plan first, then let it run.** This is the most-cited pattern. Boris Cherny starts "most sessions" in plan mode and switches to auto-accept once the plan is right ([thread mirror](https://threadreaderapp.com/thread/2007179832300581177.html), Jan 2026). HumanLayer's research→plan→implement ([Aug 2025](https://www.humanlayer.dev/blog/advanced-context-engineering)), Superpowers ([Oct 2025](https://blog.fsck.com/2025/10/09/superpowers/)), and Every's compound engineering plugin all formalize it. The dissent is real: Armin Ronacher and Peter Steinberger skip plan mode and keep their own plan file or a plain conversation instead.
2. **Fewer permission prompts.** Developers split between YOLO (`--dangerously-skip-permissions`, ideally in a container) and pre-approved allowlists. Anthropic has since made **auto mode** (a classifier that judges each tool call) the default for terminal sessions. HN is split on whether the classifier is safe enough ([HN, approx. Aug 2026](https://news.ycombinator.com/item?id=49239021)).
3. **Parallel sessions in worktrees.** Running 3 to 10 sessions at once is now normal among heavy users (Cherny, incident.io, Neil Kakkar, Steinberger). The pain point moved from writing code to reviewing and merging it: "My four agents finished in 25 minutes. Reviewing and merging their work took me three hours" ([Towards AI, Nov 2026](https://pub.towardsai.net/i-ran-4-claude-code-agents-in-parallel-the-bottleneck-was-me-f596bc7f393e)).
4. **Verification loops beat prompting.** Cherny calls giving Claude a way to check its work the most important tip, worth "2-3x" quality. Tests, Stop hooks, TDD Guard, and browser checks all serve this.
5. **Hooks for rules that must hold.** The common hooks are a PostToolUse formatter, a PreToolUse guard against `rm -rf` and force-push, and desktop notifications. Anthropic's own best-practices page now says that if a CLAUDE.md line keeps getting ignored, it belongs in a hook.
6. **Statusline for cost and context.** ccusage (19.9k stars) and ccstatusline (13.8k stars) are among the most-starred community tools. Developers want token, context, and quota numbers on screen at all times.
7. **Long unattended runs.** Ralph loops, `/loop`, `/goal`, and Stop hooks all keep Claude going without a human. Users report quota burn and broken builds when these runs have no checks ([HN dynamic workflows, approx. Jun 2026](https://news.ycombinator.com/item?id=48311705)).
8. **Output styles serve a smaller, loyal group.** When Anthropic announced in Oct 2025 that output styles would be deprecated, users objected and the feature was kept ([issue #10671](https://github.com/anthropics/claude-code/issues/10671)). Learning and Explanatory are aimed at onboarding and learning.

The strongest unmet need is visibility. Developers want to know what the agent is reading, what it costs, and what changed. The backlash in February 2026, when Claude Code collapsed file reads into "Read 3 files", is the clearest evidence ([The Register, 2026-02-16](https://www.theregister.com/2026/02/16/anthropic_claude_ai_edits)).

## How a "mode" is built in Claude Code

Claude Code has no single "mode" object. A working style is a bundle of these controls:

| Control | Changes | Doc |
|---|---|---|
| Permission mode (`default`/Manual, `acceptEdits`, `plan`, `auto`, `dontAsk`, `bypassPermissions`) | What runs without asking | [permission-modes](https://code.claude.com/docs/en/permission-modes) |
| Output style | System prompt: role, tone, format | [output-styles](https://code.claude.com/docs/en/output-styles) |
| Effort level, `ultrathink`, model, fast mode | How hard and how fast it thinks | [best-practices](https://code.claude.com/docs/en/best-practices#change-the-model-and-effort), [fast-mode](https://code.claude.com/docs/en/fast-mode) |
| Hooks | Deterministic actions at lifecycle events | [hooks-guide](https://code.claude.com/docs/en/hooks-guide) |
| Statusline | What you see at all times | [statusline](https://code.claude.com/docs/en/statusline) |
| Subagents, `--agent`, skills | Who does the work and with which tools | [sub-agents](https://code.claude.com/docs/en/sub-agents), [skills](https://code.claude.com/docs/en/skills) |
| Settings profile (`--settings file.json`) | Swaps hooks, permissions, and style together | [best-practices](https://code.claude.com/docs/en/best-practices#run-claude-from-a-script) |

A custom mode is therefore a shell alias such as `claude --settings .claude/modes/experiment.json --permission-mode plan`. The settings file sets the hooks, the statusline, and `outputStyle`. Plugins can package the bundle ([plugins overview](https://code.claude.com/docs/en/plugins/overview)).

## Modes and patterns table

| Mode / pattern | What it is | Who uses it and why | Benefit | Complaints and failure modes |
|---|---|---|---|---|
| **Plan mode** | Read-and-research mode. Edits through Claude's file tools are "usually blocked" until you approve a plan. `Shift+Tab` cycles to it. [Doc](https://code.claude.com/docs/en/permission-modes) | Cherny: "Most sessions start in Plan mode (shift+tab twice)... A good plan is really important!" ([mirror](https://threadreaderapp.com/thread/2007179832300581177.html)). incident.io: you can "confidently leave Claude running in plan mode" ([Jun 2025](https://incident.io/blog/shipping-faster-with-claude-code-and-git-worktrees)). HN: "Plan mode can work, but human-tighten the plan first" ([Ask HN, approx. Jun 2025](https://news.ycombinator.com/item?id=44362244)). | Cheap course correction. Reviewing a 200-line plan beats reviewing 2,000 lines of code (HumanLayer). | Read-only was enforced by prompt, not by the tool layer: "There is no other enforcement from what I can tell" ([Ronacher, Dec 2025](https://lucumr.pocoo.org/2025/12/17/what-is-plan-mode/)). There are many bug reports of edits made during plan mode ([#2467](https://github.com/anthropics/claude-code/issues/2467), [#35128](https://github.com/anthropics/claude-code/issues/35128), [#42218](https://github.com/anthropics/claude-code/issues/42218), [#43662](https://github.com/anthropics/claude-code/issues/43662)). The current docs still warn that shell commands run during planning can change files. Ronacher and Steinberger skip it ([Steinberger, approx. Oct 2025](https://steipete.me/posts/just-talk-to-it)). |
| **Auto-accept edits** (`acceptEdits`) | File edits and common filesystem commands inside the working directory run without prompts. [Doc](https://code.claude.com/docs/en/permission-modes) | The second half of Cherny's plan-then-execute loop. incident.io ran "auto-edit mode" before adopting plan mode. | You review diffs, not each edit. | Before plan mode, incident.io described "hoping you didn't come back to a mess". It also got switched on silently after plan approval in older versions ([claudeissues #2988](https://claudeissues.com/issue/2988-feature-request-prevent-auto-accept-mode-from-automatically-enabling-when-exitin), unverified on GitHub). |
| **Default / Manual (ask) mode** | Asks before most edits and shell commands. Since v2.1.283, terminal sessions start in `auto`, so Manual must be chosen explicitly. [Doc](https://code.claude.com/docs/en/permission-modes) | Retr0id: "I manually approve everything", mainly to stop it building unrequested features. bradfa uses it to "effectively pair program" ([HN auto-mode thread](https://news.ycombinator.com/item?id=49239021)). | Full control. Catches drift early. | Permission fatigue. Anthropic's docs say it directly: "after the tenth prompt you start approving without reading" ([best-practices](https://code.claude.com/docs/en/best-practices#change-the-permission-mode)). danielbln: "I just cannot approve seven trillion approval prompts and stay sane." |
| **Auto mode** (classifier) | A separate classifier model approves or blocks each action. It blocks force pushes, production deploys, and `curl \| bash`, and falls back to prompts after 3 blocks in a row or 20 in total. It is the default now. [Doc](https://code.claude.com/docs/en/permission-modes) | Cherny recommends it over permission rules. He says the team found it "performs better in practice" given limited human attention ([HN, approx. Nov 2026](https://news.ycombinator.com/item?id=50408126)). bradfa calls it "an improvement over my previous 'manual all the time' mode". | Few prompts, with some safety net. | "The classifier will gleefully approve these types of commands because guess what, it's also Claude" (dgunay). tonis2 calls it "sometimes overwhelmed and really slow". OJFord and markasoftware say it gives no defined guarantees compared with a sandbox ([HN](https://news.ycombinator.com/item?id=50408126)). |
| **Bypass / YOLO** (`--dangerously-skip-permissions`) | Everything runs except deny rules and protected removals. The docs say to use it in isolated containers or VMs only. It refuses to run as root. [Doc](https://code.claude.com/docs/en/permission-modes), [devcontainer](https://code.claude.com/docs/en/devcontainer) | Willison: it "genuinely feels like a completely different product", but "do it in a sandbox" ([Oct 2025](https://simonwillison.net/2025/Oct/22/living-dangerously-with-claude/)). Ronacher uses a `claude-yolo` alias and suggests Docker ([Jun 2025](https://lucumr.pocoo.org/2025/6/12/agentic-coding/)). krzyk: "if I need to babysit I might as well do it myself". Cherny uses it only for long sandboxed tasks. | Speed. No babysitting. Required for overnight runs. | Users report deleted home directories and wiped drives ([HN, approx. Dec 2025](https://news.ycombinator.com/item?id=46268222)). Commenters note that "there's an infinite amount of ways to delete a file", that mounting the Docker socket breaks isolation, and that Claude sometimes works around its own sandbox. |
| **`dontAsk`** | Denies anything that would prompt. Only pre-approved tools run. Meant for CI. [Doc](https://code.claude.com/docs/en/permission-modes) | Little community discussion found. It appears in Anthropic's unattended-run checklist ([best-practices](https://code.claude.com/docs/en/best-practices#let-claude-run-without-you)). | Deterministic boundary for scripts. | Unverified in community use. |
| **Output styles** (Default, Proactive, Concise, Explanatory, Learning, custom) | Change the system prompt for the whole session. Custom styles are Markdown files in `.claude/output-styles/`. `keep-coding-instructions: true` keeps the engineering prompt. [Doc](https://code.claude.com/docs/en/output-styles) | Shipyard: Learning is "really beneficial for junior engineers looking for a pair programming setup" ([Oct 2025](https://dev.to/shipyard/pair-programming-with-claude-code-using-output-styles-1l5j)). A curator calls them "probably the most awesome feature of Claude Code" ([repo](https://github.com/hesreallyhim/awesome-claude-code-output-styles-that-i-really-like)). Users wanted to replace the coding prompt for DevOps and business work ([#10671](https://github.com/anthropics/claude-code/issues/10671)). | Switch persona or verbosity without repeating it in every prompt. | Not enforced, since a style is only an instruction. A custom style drops the default engineering instructions unless you set `keep-coding-instructions`. Explanatory and Learning use more output tokens. The Oct 2025 deprecation scare was reversed on 2025-11-02. |
| **Effort / thinking** (`/effort low..max`, `ultrathink`) | Effort is the main control for how long Claude thinks. Phrases like "think hard" are now plain prompt text. `ultrathink` still raises one turn. The default is `medium`. [Doc](https://code.claude.com/docs/en/best-practices#change-the-model-and-effort) | Cherny used "Opus 4.5 with thinking for everything" because it needs less steering. Community guides argue `max` often hurts ([MindStudio](https://www.mindstudio.ai/blog/claude-code-effort-levels-max-mode-trap), not read in full). | Spend thinking where edge cases hide. | Defaults changed several times, and blogs disagree on what `ultrathink` does. Anthropic says `max` "tends to overthink" on ordinary tasks. |
| **Fast mode / model switching** | `/fast` makes Opus up to 2.5x faster at a higher price per token. `/model` switches model. Haiku is suggested for simple subagents. [fast-mode](https://code.claude.com/docs/en/fast-mode) | Ronacher used only Sonnet in mid-2025. Klaassen reportedly uses different models per phase (secondary source, unverified). Little first-hand community data on `/fast`. | Shorter interactive loops. | Switching model mid-session invalidates the prompt cache, so the next turn is slow and uncached ([prompt-caching doc](https://code.claude.com/docs/en/prompt-caching)). Pricing differs between doc snapshots, so check the live page. |
| **Subagents** | Workers with their own context and tool list. Explore and fork run automatically. Custom agents live in `.claude/agents/`. [Doc](https://code.claude.com/docs/en/sub-agents) | Cherny's code-simplifier and verify-app agents. HumanLayer uses subagents mainly to keep the parent context clean. Superpowers sends each task to a subagent with review between tasks. | Clean context, parallel work, and a reviewer that cannot edit. | Steinberger: "Don't waste your time on stuff like... subagents". He prefers separate terminals for visibility. Anthropic says they cost tokens and can be slower than doing the work inline. |
| **Parallel sessions + worktrees** | `claude -w name`, `.worktreeinclude`, agent view (`claude agents`), and `/batch`. [worktrees](https://code.claude.com/docs/en/worktrees), [agents](https://code.claude.com/docs/en/agents) | Cherny runs 5 local and 5-10 web sessions. incident.io runs "four or five". Neil Kakkar went "from getting overwhelmed by two parallel branches to running five worktrees at once" and gives each worktree its own port range ([Mar 2026](https://neilkakkar.com/productive-with-claude-code.html)). claude-squad (9k stars) wraps tmux and worktrees. | Throughput on independent tasks. | Review becomes the bottleneck (25 minutes of agent work, 3 hours of review). Port and dev-server collisions. Steinberger went back to a single folder. HN: "my brain gets so fried" ([HN, approx. Mar 2026](https://news.ycombinator.com/item?id=47494890)). |
| **Agent teams / dynamic workflows** | Teams: a lead plus teammates with a shared task list. Experimental and off by default. Workflows: a script Claude writes to run many subagents. [agent-teams](https://code.claude.com/docs/en/agent-teams), [workflows](https://code.claude.com/docs/en/workflows) | Jarred (Bun): workflows "make Claude more effective at complex long-running tasks". Intility: Claude resolved merge conflicts well and teams suited small tasks ([Feb 2026](https://engineering.intility.com/article/agent-teams-or-how-i-learned-to-stop-worrying-about-merge-conflicts-and-love-git-worktrees)). | Scale on audits and migrations. | Syntaf "maxed out my ~5hr cap in" 18 minutes with 62 subagents. "You can view it... but you can't interact with it" (afro88) ([HN](https://news.ycombinator.com/item?id=48311705)). Teams do not isolate teammates in worktrees. |
| **Background jobs** | Background bash, background subagents, `/tasks`, and Monitor. [agents](https://code.claude.com/docs/en/agents) | Mostly discussed as part of parallel and loop setups. Little stand-alone community discussion. | The main conversation keeps moving. | Easy to forget they consume tokens ([best-practices](https://code.claude.com/docs/en/best-practices#keep-cost-and-context-down)). |
| **Hooks** | Shell, HTTP, prompt, or agent handlers on 30+ events: PreToolUse, PostToolUse, Stop, Notification, PreCompact, SessionStart, WorktreeCreate, and more. [Doc](https://code.claude.com/docs/en/hooks-guide) | Cherny: "We use a PostToolUse hook to format Claude's code." postalcoder: "a PreToolUse hook to block all `rm -rf` commands" ([HN](https://news.ycombinator.com/item?id=46268222)). TDD Guard (2.4k stars) blocks implementation without a failing test ([repo](https://github.com/nizos/tdd-guard)). | Guarantees that CLAUDE.md cannot give. | Blocklists are leaky. Steinberger says a determined model gets around them: "no hook will stop them". Anthropic: "If you ever find yourself at forty of them, most are probably preferences." |
| **Notifications** | `Notification` hook (`permission_prompt`, `idle_prompt`). [Doc](https://code.claude.com/docs/en/hooks-guide#get-notified-when-claude-needs-input) | Cherny relies on system notifications to run 5 sessions. | Lets you leave sessions alone until they need you. | Hashimoto argues the opposite: "turn off agent desktop notifications... it was my job as a human to be in control of when I interrupt the agent" ([Feb 2026](https://mitchellh.com/writing/my-ai-adoption-journey)). |
| **Statusline** | A script that receives JSON: cost, context %, 5-hour and 7-day rate limits, prompt-cache hit ratio, effort, worktree, PR state. [Doc](https://code.claude.com/docs/en/statusline) | ccusage 19.9k stars ([repo](https://github.com/ryoppippi/ccusage)), ccstatusline 13.8k stars ([repo](https://github.com/sirmalloc/ccstatusline)), plus many gists combining both. | Always-on view of cost, context, and quota. | Rate-limit data appears only after the first API response. Older versions reported the context size wrongly for 1M-context models. |
| **`/loop`, `/goal`, Ralph, long runs** | `/loop` reruns a prompt on an interval or at a pace Claude chooses (session-scoped, expires after 30 days). `/goal` runs until a small model judges the condition met. Cloud and Desktop scheduled tasks run outside any session. [scheduled-tasks](https://code.claude.com/docs/en/scheduled-tasks), [goal](https://code.claude.com/docs/en/goal) | Ralph: "In its purest form, Ralph is a Bash loop" ([Huntley, Jul 2025](https://ghuntley.com/ralph/)). Cherny uses a Stop hook or the ralph-wiggum plugin for long tasks. Hashimoto's "End-of-Day Agents" only report back: "I would NOT allow agents to respond". | Work continues while you are away. | Huntley: "deterministically bad in an undeterministic world". He would not use it in an existing codebase and warns you may "wake up to a broken codebase". Quota burn (HN). |
| **Headless / CI** (`claude -p`, GitHub Action) | One-shot runs with `--max-turns`, `--max-budget-usd`, `--bare`, and `--output-format stream-json`. [headless](https://code.claude.com/docs/en/headless), [github-actions](https://code.claude.com/docs/en/github-actions) | Cherny tags `@claude` on PRs to update CLAUDE.md. Practitioner posts describe scheduled jobs that open PRs ([DEV](https://dev.to/raxxostudios/headless-claude-code-5-things-i-run-from-my-github-actions-1mm4), not read in full). | Automation without a terminal. | Runs can fail silently. A `-p --worktree` run leaves its worktree behind for you to clean up. |
| **TDD-style** | Write a failing test, implement, refactor. It is the classic Anthropic workflow. | HN naiv: "ask it to write tests first, then the code". Superpowers enforces red/green. TDD Guard enforces it with hooks. | Gives Claude a check to run. Reduces overconfident claims that the code works. | "Models deleting tests or piling on scaffolding when tests fail" (WorldMaker, [HN](https://news.ycombinator.com/item?id=45107962)). Changing a DB schema to make a test pass. |
| **Spec-driven** (OpenSpec, spec-kit, Kiro, PRD→plan) | A spec artifact comes before code. OpenSpec runs propose → apply → archive ([repo](https://github.com/Fission-AI/OpenSpec), about 77k stars). | Böckeler tested Kiro and spec-kit. HN commenters keep a spec in every prompt because CLAUDE.md gets ignored. | Persistent intent that survives context resets. | Kiro was "like using a sledgehammer to crack a nut". "I'd rather review code than all these markdown files." "I frequently saw the agent ultimately not follow all the instructions" ([martinfowler.com, Oct 2025](https://www.martinfowler.com/articles/exploring-gen-ai/sdd-3-tools.html)). |
| **Research → plan → implement (RPI)** | Separate context windows per phase, with "frequent intentional compaction" to keep usage at 40-60%. | HumanLayer shipped about 35k lines on a 300k-line Rust codebase in roughly 7 hours ([Aug 2025](https://www.humanlayer.dev/blog/advanced-context-engineering)). Compound engineering adds a "compound" step that saves what was learned ([repo](https://github.com/EveryInc/compound-engineering-plugin)). | Keeps quality up on large codebases. | Shallow research misses deep dependencies (HumanLayer's own parquet-java failure). Process overhead. |
| **Review modes** | `/code-review` (local), ultrareview (cloud, multi-agent), read-only reviewer subagents, writer/reviewer sessions. [code-review-local](https://code.claude.com/docs/en/code-review-local), [ultrareview](https://code.claude.com/docs/en/ultrareview) | HN sunir uses "multiple forward and backward passes" and a code-review agent. conwy builds reusable review checklists ([HN](https://news.ycombinator.com/item?id=47494890)). | A reviewer that has not seen how the code was written. | zarzavat: "1 real bug and 6 hallucinated bugs". Unread 1,000-line PRs. |

## Recurring pain points

**Not knowing what the agent is doing.** Claude Code v2.1.20 collapsed file reads into "Read 3 files (ctrl+o to expand)". Developers objected: knowing "what context Claude is pulling helps me catch mistakes early", and one called it "an idiotic removal of valuable information" ([The Register](https://www.theregister.com/2026/02/16/anthropic_claude_ai_edits), [symmetrybreak.ing, 2026-02-11](https://symmetrybreak.ing/blog/claude-code-is-being-dumbed-down/), [issue #21345](https://github.com/anthropics/claude-code/issues/21345)). Anthropic repurposed verbose mode to show file paths and kept the condensed view as the default. disler's hook-based observability dashboard (1.6k stars) says "Without observability, you're vibe coding at scale" ([repo](https://github.com/disler/claude-code-hooks-multi-agent-observability)). Dynamic workflows give progress you "can't interact with".

**Context loss.** Many posts report work lost after auto-compaction ([example list](https://dev.to/mikeadolan/claude-code-compaction-kept-destroying-my-work-i-built-hooks-that-fixed-it-2dgp), not individually verified). HumanLayer's answer is a 40-60% usage target with written artifacts carried between phases. The current docs add a 1M window, a `SessionStart` hook with the `compact` matcher to re-inject context, and a warning that conversational instructions such as "don't push" "can get lost when the conversation compacts" ([best-practices](https://code.claude.com/docs/en/best-practices#change-the-permission-mode)).

**Cost and token visibility.** ccusage and ccstatusline exist because users want this. Users hit the "Claude Max limit for the first time" with workflows, and one "maxed out my ~5hr cap in" 18 minutes ([HN](https://news.ycombinator.com/item?id=48311705)). On API billing: "I could not spend $5 on a one hour coding session" ([HN, 2025-08-11](https://news.ycombinator.com/item?id=44864185)). Built-in answers now include `/usage` (broken down by skill, subagent, and MCP), statusline `cost.*`, `rate_limits.*`, `prompt_cache`, and `--max-budget-usd`.

**Runaway edits and unwanted scope.** Users report edits in plan mode (GitHub issues above). Claude reverts requested changes, deletes tests to get green, and writes "convoluted implementations when simpler ones clearly exist" (sukit, [Ask HN](https://news.ycombinator.com/item?id=44362244)). Destructive commands: "I never let an AI agent delete anything on its own" ([HN](https://news.ycombinator.com/item?id=46268222)).

**Permission fatigue.** The docs and HN agree: manual approval decays into rubber-stamping. The fixes in use are allowlists (`/permissions`, `/fewer-permission-prompts`), auto mode, or YOLO in a container. A Nov 2026 thread showed the risk of "don't ask again": rules written to `settings.local.json` ended up committed to 1,122 public repos with secrets in them ([HN](https://news.ycombinator.com/item?id=50408126)).

**Merging parallel work.** Review takes longer than generation. Same-file edits collide. Dev servers fight over ports. Agent teams share one checkout. Workarounds in use: one worktree per agent with its own port range (Kakkar), a fresh session that works out merge order (Intility), and non-overlapping tasks (nprateem on HN).

**Trust in "done".** pron: "I can't trust it to tell me whether it was able to do what I asked or not" ([HN](https://news.ycombinator.com/item?id=44864185)). This is why verification loops, Stop hooks, and `/goal`'s separate evaluator exist.

## Candidate new custom modes

What is already built in: auto mode, plan mode, `/goal`, `/loop`, `/code-review`, agent view, `/batch`, the Learning and Explanatory styles, `/usage`, and OpenTelemetry export ([monitoring](https://code.claude.com/docs/en/monitoring-usage)). Do not rebuild these. The gaps worth filling are the ones built-ins only partly cover: a per-experiment record, a readable activity trail, and a plan gate the tool layer enforces.

Your repo already has `.claude/rules/` and OpenSpec skills but no `.claude/output-styles/`, `.claude/hooks/`, or statusline. Every mode below fits next to those.

Effort scale: S is under 2 hours, M is half a day, L is more than a day.

### Ranked

**1. Experiment mode (experimentation + observability). Effort: M.**
- **What it does:** each run is one experiment. It starts in its own worktree with a name, a written hypothesis, and fixed settings (model, effort, permission mode). When it ends, one JSONL record goes to `study/<topic>/learning-records/` or similar: experiment id, settings, duration, cost, tokens, cache hit ratio, lines added and removed, files touched, test result, and a one-line outcome you type. Comparing "plan mode vs. not" or "effort high vs. medium" then becomes a query over records, not a memory.
- **Primitives:** `claude -w exp-<id>`; a settings profile; a statusline showing experiment id, `cost.total_cost_usd`, `context_window.used_percentage`, and `prompt_cache.hit_ratio`; a `SessionEnd` hook that reads the statusline JSON fields and `transcript_path` and appends the record; a `UserPromptSubmit` or `SessionStart` hook that refuses to start without a hypothesis file; an optional output style that ends each turn with "observed vs. expected".
- **Evidence the need is real:** HN argues commits and PRs are "a lousy metric" and that "'I'm doing more PRs' is not evidence that AI is working" ([HN](https://news.ycombinator.com/item?id=47494890)). ccusage's star count shows people want cost data. torben-friis asks for measurements because perceived productivity may differ from real productivity.
- **Built-in overlap:** `/usage` and OpenTelemetry give totals and do not tie them to a hypothesis or an outcome. This mode adds that link.

**2. Glass-box mode (awareness). Effort: S.**
- **What it does:** a readable, always-on trail of what the agent touched. A `PostToolUse` hook on `Read|Grep|Glob|Edit|Write|Bash` appends one line per call (time, tool, path or command, subagent) to `.claude/activity.log`. You `tail -f` it in a split pane. The statusline shows the last 3 files touched plus a count of edits and shell commands this turn. A custom output style (`keep-coding-instructions: true`) opens each turn with a one-line intent ("Reading X to find Y") and closes with a list of changed files.
- **Primitives:** hooks, statusline, output style.
- **Evidence the need is real:** the Feb 2026 collapse backlash, [#21345](https://github.com/anthropics/claude-code/issues/21345), disler's dashboard, and Steinberger's reason for preferring terminals over subagents ("complete control and visibility over the context").
- **Built-in overlap:** verbose mode now shows file paths, and Ctrl+O expands detail, so the gap is smaller than in February. The log file adds persistence and filtering, and covers subagents and parallel sessions, which verbose mode does not.

**3. Hard-gated plan→build mode (control). Effort: M.**
- **What it does:** a plan gate that the tool layer enforces instead of the prompt. A `PreToolUse` hook denies `Edit|Write` outside `openspec/` or `plans/` until the active plan file contains an `Approved:` line that you added yourself. A `Stop` hook blocks finishing until tests and typecheck pass, or until every box in the OpenSpec `tasks.md` is ticked. A deny rule blocks `git push`.
- **Primitives:** hooks (exit code 2), permission deny rules, and your existing OpenSpec propose/apply skills.
- **Evidence the need is real:** Ronacher found plan mode is prompt reinforcement only. The GitHub issues about edits in plan mode, jaggederest's "oh no I shouldn't have modified that file", and HumanLayer's "a bad line of a plan could lead to hundreds of bad lines of code" all point the same way.
- **Built-in overlap:** plan mode itself, and the best-practices Stop-hook recipe. Built-in plan mode may already be strict enough on your version. Test it first: ask for an edit in plan mode ten times and count how many get through. Build this only if some do.

**4. Unattended-run profile (control + orchestration). Effort: S.**
- **What it does:** one settings file that answers Anthropic's five unattended-run questions. It combines `auto` or `dontAsk`, a `/goal` with a turn clause, `--max-budget-usd`, a Stop hook that runs tests, PreToolUse guards for `rm -rf`, force-push, and secret paths, a worktree, and a `Notification` hook that pings you only when the run finishes or is blocked.
- **Evidence the need is real:** the Ralph failure modes, the home-directory deletions, and Cherny's sandbox-only use of skip-permissions.
- **Built-in overlap:** mostly built in. The value is having it as one reviewed file rather than ad-hoc flags. Write this one even though it is not novel.

**5. Context-hygiene mode (awareness). Effort: S.**
- **What it does:** the statusline turns amber at 40% and red at 60% context use, following HumanLayer's 40-60% target. A `PreCompact` hook writes `state.md` with the goal, decisions, open files, and next step. A `SessionStart` hook with the `compact` matcher re-injects it.
- **Evidence the need is real:** the compaction-loss posts and HumanLayer.
- **Built-in overlap:** auto-compaction and the 1M window make this less urgent than in 2025. The documented re-inject recipe already exists ([hooks-guide](https://code.claude.com/docs/en/hooks-guide#re-inject-context-after-compaction)). Low novelty.

**6. Reviewer mode (control). Effort: S.**
- **What it does:** `claude --agent reviewer` runs a main-thread agent limited to `Read, Grep, Glob`. Its output style asks for findings only, each with a file, a line, and a failing scenario.
- **Evidence the need is real:** hallucinated bugs and unread PRs.
- **Built-in overlap:** `/code-review` and ultrareview already exist, and the best-practices page includes this exact reviewer agent. Build it only if you want your rules (`software-design-principles.md`) applied as review criteria.

**7. Parallel-merge assistant (orchestration). Effort: L.**
- **What it does:** a `WorktreeCreate` hook assigns a port range and copies `.env` into each worktree. A skill reads all open worktree branches, finds overlapping files, proposes a merge order, and opens one integration session.
- **Evidence the need is real:** the 25-minute vs. 3-hour gap, Kakkar's port ranges, and Intility's merge-order session.
- **Built-in overlap:** `.worktreeinclude`, agent view, and `/batch` cover setup and dispatch, but not merge planning. Build it last. It pays off only once you routinely run three or more sessions.

**Not worth a custom mode:** learning or explanatory teaching (the built-in Learning and Explanatory styles cover it), "think harder" (use `/effort` and `ultrathink`), and scheduling (`/loop` and cloud scheduled tasks).

### Top 3 for your goal

Experiment mode, glass-box mode, and the hard-gated plan→build mode. The first two are mostly hooks plus a statusline, so they are cheap to build and easy to undo. The third is worth building only if your own test shows built-in plan mode still lets edits through.

## Sources

### Primary: Anthropic docs (read 2026-12-13)
- Permission modes: https://code.claude.com/docs/en/permission-modes
- Best practices (moved from anthropic.com/engineering/claude-code-best-practices): https://code.claude.com/docs/en/best-practices
- Output styles: https://code.claude.com/docs/en/output-styles
- Statusline: https://code.claude.com/docs/en/statusline
- Hooks guide: https://code.claude.com/docs/en/hooks-guide
- Run agents in parallel: https://code.claude.com/docs/en/agents
- `/goal`: https://code.claude.com/docs/en/goal
- `/loop` and scheduled tasks: https://code.claude.com/docs/en/scheduled-tasks
- Fast mode: https://code.claude.com/docs/en/fast-mode (pricing differs between doc snapshots)
- Docs index: https://code.claude.com/docs/llms.txt
- Output styles kept, maintainer reply 2025-11-02: https://github.com/anthropics/claude-code/issues/10671

### Anthropic staff, in their own words
- Boris Cherny thread, 2026-01-02 approx.: https://x.com/bcherny/status/2007179832300581177 (read via https://threadreaderapp.com/thread/2007179832300581177.html)
- InfoQ summary, 2026-01-10: https://www.infoq.com/news/2026/01/claude-code-creator-workflow
- Hannah Stulberg on Cherny, 2026-01-14: https://hannahstulberg.substack.com/p/claude-code-for-everything-how-the
- Cherny on auto mode vs. permission rules, HN approx. Nov 2026: https://news.ycombinator.com/item?id=50408126

### Hacker News threads
- Ask HN: How do you actually use Claude Code effectively? (approx. Jun 2025): https://news.ycombinator.com/item?id=44362244
- Claude Code is all you need (2025-08-11): https://news.ycombinator.com/item?id=44864185
- A staff engineer's journey with Claude Code (2025-09-02): https://news.ycombinator.com/item?id=45107962
- Claude CLI deleted my home directory (approx. Dec 2025): https://news.ycombinator.com/item?id=46268222
- How I'm productive with Claude Code (approx. Mar 2026): https://news.ycombinator.com/item?id=47494890
- Dynamic workflows in Claude Code (approx. Jun 2026): https://news.ycombinator.com/item?id=48311705
- Auto mode is now the default (approx. Aug 2026): https://news.ycombinator.com/item?id=49239021

### Practitioner blogs
- Armin Ronacher, agentic coding recommendations, 2025-06-12: https://lucumr.pocoo.org/2025/6/12/agentic-coding/
- Armin Ronacher, what is plan mode, 2025-12-17: https://lucumr.pocoo.org/2025/12/17/what-is-plan-mode/
- incident.io, worktrees, 2025-06-27: https://incident.io/blog/shipping-faster-with-claude-code-and-git-worktrees
- Geoffrey Huntley, Ralph, 2025-07-14: https://ghuntley.com/ralph/
- HumanLayer, advanced context engineering, 2025-08-29: https://www.humanlayer.dev/blog/advanced-context-engineering
- Jesse Vincent, Superpowers, 2025-10-09: https://blog.fsck.com/2025/10/09/superpowers/
- Shipyard, output styles, 2025-10-09: https://dev.to/shipyard/pair-programming-with-claude-code-using-output-styles-1l5j
- Peter Steinberger, Just talk to it, approx. Oct 2025: https://steipete.me/posts/just-talk-to-it
- Simon Willison, living dangerously, 2025-10-22: https://simonwillison.net/2025/Oct/22/living-dangerously-with-claude/
- Birgitta Böckeler, SDD tools, 2025-10-15: https://www.martinfowler.com/articles/exploring-gen-ai/sdd-3-tools.html
- Mitchell Hashimoto, AI adoption journey, 2026-02-05: https://mitchellh.com/writing/my-ai-adoption-journey
- symmetrybreak.ing, collapsed output, 2026-02-11: https://symmetrybreak.ing/blog/claude-code-is-being-dumbed-down/
- Intility, agent teams and worktrees, 2026-02-12: https://engineering.intility.com/article/agent-teams-or-how-i-learned-to-stop-worrying-about-merge-conflicts-and-love-git-worktrees
- Neil Kakkar, productive with Claude Code, 2026-03-16: https://neilkakkar.com/productive-with-claude-code.html
- Towards AI, 4 agents in parallel, 2026-11-07: https://pub.towardsai.net/i-ran-4-claude-code-agents-in-parallel-the-bottleneck-was-me-f596bc7f393e

### News
- The Register, collapsed tool output, 2026-02-16: https://www.theregister.com/2026/02/16/anthropic_claude_ai_edits

### GitHub: community tools and issues (star counts as of 2026-12-13)
- ccusage, 19.9k stars: https://github.com/ryoppippi/ccusage
- ccstatusline, 13.8k stars: https://github.com/sirmalloc/ccstatusline
- claude-squad, 9.0k stars: https://github.com/smtg-ai/claude-squad
- OpenSpec, about 77k stars: https://github.com/Fission-AI/OpenSpec
- TDD Guard, 2.4k stars (now superseded by Probity): https://github.com/nizos/tdd-guard
- Hooks observability dashboard, 1.6k stars: https://github.com/disler/claude-code-hooks-multi-agent-observability
- Compound engineering plugin: https://github.com/EveryInc/compound-engineering-plugin (README not read in full)
- Output styles collection: https://github.com/hesreallyhim/awesome-claude-code-output-styles-that-i-really-like
- Tool output verbosity request: https://github.com/anthropics/claude-code/issues/21345
- Plan mode edit bugs: https://github.com/anthropics/claude-code/issues/2467, https://github.com/anthropics/claude-code/issues/35128, https://github.com/anthropics/claude-code/issues/42218, https://github.com/anthropics/claude-code/issues/43662

### Seen in search results only, not read in full (unverified)
- Compaction-loss posts on dev.to, for example https://dev.to/mikeadolan/claude-code-compaction-kept-destroying-my-work-i-built-hooks-that-fixed-it-2dgp
- Effort-level guides: https://www.mindstudio.ai/blog/claude-code-effort-levels-max-mode-trap
- Headless CI write-up: https://dev.to/raxxostudios/headless-claude-code-5-things-i-run-from-my-github-actions-1mm4
- Auto-accept after plan approval: https://claudeissues.com/issue/2988-feature-request-prevent-auto-accept-mode-from-automatically-enabling-when-exitin
