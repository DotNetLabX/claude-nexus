# nexus

The stack-agnostic, self-contained core of **Nexus** — a multi-agent feature pipeline for Claude Code.

> **Name alternatives considered:** Gravity, Blade — in case of future rename.

It ships a coordinated team of specialized agents, always-on behavioral rules, reusable process skills, persona commands, and role checks. Nothing in here assumes a particular tech stack — the companion **nexus-dotnet** plugin (which depends on this one) layers .NET / EF code-pattern skills on top, and **nexus-vue** the Vue front-end skills.

## What's inside

| Component | Count | Notes |
|-----------|-------|-------|
| **Agents** | 8 | architect, developer, learner, po, solo, team-lead (`opus`); critic, reviewer (`sonnet`) |
| **Rules** | 21 (4 kernel + 11 on-demand + 1 prohibitions + 1 reply-form + 1 file-links + 1 prompt-form + 2 spawn-contract) | **Five** always-on tiers are injected at SessionStart, each as its own separately-capped payload (plugins have no auto-loaded `rules/`) — the kernel, the prohibitions envelope, the reply-form envelope, the file-links envelope (terminal sessions only) and the prompt-form envelope; the on-demand tier is delivered as a Read-Index instead; and the **spawn-contract** pair is not a SessionStart tier at all — it is delivered at *spawn* time, via `SubagentStart` — see *Design: where conventions live* below |
| **Skills** | 20 | 13 process recipes (planning, specs, architecture docs, review calibration, lessons, TDD, debugging, cleanup, verify roles, skill building, releases) + 7 artifact-format and entry schemas (implementation/questions/review/summary/lessons/proposal + KB entries) |
| **Commands** | 11 | 8 persona activators + `backlog` + `style` + `gear` |
| **Hooks** | 40 commands across 7 events, over 33 scripts | `inject-rules`, `restore-agent`, `inject-prohibitions`, `inject-reply-style`, `inject-file-links`, `inject-prompt-form`, `inject-question-switches`, `declarations-nudge` (SessionStart); `guard`, `pipeline-gate`, `prohibition-gate`, `test-entry-gate`, `owner-ask-gate`, `checker-effort`, `round-gate`, `audit-logger` (PreToolUse); `register-persona`, `learner-cadence`, `boundary-detector`, `registry-stamp-check`, `read-tracker`, `skill-tracker`, `handoff-tracker`, `lessons-tracker`, `config-advisor`, `register-owner-away`, `plan-check` (PostToolUse); `inject-verify-roles`, `inject-spawn-contract`, `inject-script-folder`, `inject-question-switches`, `handoff-tracker` (SubagentStart); `verify-gate`, `handoff-tracker`, `fix-record-gate` (SubagentStop); `handoff-tracker`, `stop-gate` (Stop); `register-persona`, `handoff-tracker` (UserPromptSubmit). `handoff-tracker` is registered five times, and `read-tracker`, `register-persona` and `inject-question-switches` twice each, which is why 40 commands cover 33 script names |

## Two ways to use an agent

1. **Subagent (native)** — the pipeline spawns agents via the Task tool. The team-lead orchestrates; agents hand off through files (`docs/specs/{slug}/...`) and route messages hub-and-spoke.
2. **Persona (`/nexus:<agent>`)** — the main thread *adopts* a role for the session (e.g. `/nexus:architect`). The command records the role per-session in `.claude/.personas.json` (keyed by session id, so concurrent sessions don't collide). `restore-agent` restores the role on `/compact` via a cap-safe pointer (role identity + agent-file path + re-read instruction + re-grounding block: context duties, summary-content-is-a-claim — the full body exceeds the platform's 10K hook-output cap, ADR-85) — the one event that drops it; `/clear` exits the persona, and an entry lives while its session's transcript keeps changing — it is pruned once that transcript is missing or unchanged for 16h (an entry with no transcript, 16h after it was recorded).

Pipeline entry points: `backlog` (triage) → `team-lead` (orchestrate) → `architect` (plan) → `developer` (implement) → `architect` done-check and `reviewer` (code review), side by side. `solo` is the lightweight path for 1–3 file changes, and inside a feature's run the first stop for a failing test or a bug. `po` shapes specs; `critic` cross-checks specs/plans; `learner` consolidates lessons.

## Design: where conventions live

- **Always-on kernel** → `rules/*.md`, injected every session via `inject-rules.js`, budgeted ≤9,200 assembled chars (ADR-91; the platform caps hook output at 10,000 — oversize is persisted to a file and never reaches the model).
- **Always-on prohibitions** → `rules/prohibitions/*.md`, injected every session as a **second, separate** SessionStart payload, budgeted ≤4,000 assembled chars. The platform caps each hook *output* independently, so this costs the kernel nothing. It carries stop-signs only — rules where the violation is a single wrong act, one line plus a pointer to the section that owns the procedure — plus one named affirmative duty; the kernel's tier-1 enumeration is non-recursive, so a subdirectory is invisible to it by construction. The small budget is the point: procedures belong on demand, and the next raise is a diet, not a raise.
- **Always-on reply form** → `rules/reply-style/*.md`, injected every session as a **third**, separate SessionStart payload, budgeted ≤1,000 assembled chars. One paragraph on the *form* of a reply: answer at the level the question was asked, and offer the held-back depth in one closing line rather than front-loading it. It has an **off switch** — set `replyStyle` to `"off"` in the project's `.claude/nexus-agents.json` (or run `/nexus:style off`) and this payload is not emitted at all; anything else, including a missing file or an unrecognised value, leaves it on. A user-set Claude Code output style takes precedence over the paragraph, which the paragraph itself says — the plugin never reads or overrides that setting. The reply-form envelope uses the same subdirectory mechanism as the prohibitions tier, and the same doctrine: the small budget is the point.
- **Always-on file links** → `rules/file-links/*.md`, injected as a **fourth**, separate SessionStart payload, budgeted ≤700 assembled chars with the folder line it adds. It is printed only in a terminal session and only while `features.clickableFileLinks` is not `false` — see *File links* below. Same subdirectory mechanism, so the kernel never reads it.
- **Always-on prompt form** → `rules/prompt-form/*.md`, injected as a **fifth**, separate SessionStart payload, budgeted ≤900 assembled chars. One paragraph on a prompt an agent hands you to paste into another session or repo: it sits in a plain three-backtick code block under a line naming where it goes (a file link past 40 lines or where it would hold a code block of its own), and holds only what the receiver cannot find for itself. It is printed in every session, whatever the entrypoint, and has no switch. Same subdirectory mechanism, so the kernel never reads it.
- **Spawn contract** → `rules/spawn-contract/*.md`, *not* a SessionStart tier at all: delivered at **spawn** time by the `SubagentStart` hook `inject-spawn-contract.js`, budgeted ≤3,000 assembled chars with each file ≤1,500. One block per spawn, chosen by audience — a **charter-less helper** (`general-purpose`, `Explore`, a custom name) gets `helper-contract.md`, which is the only carrier such a spawn has, because a SessionStart injection never reaches one; a **known pipeline role** gets `role-boundary.md`, which is reinforcement only and never a rule's sole carrier, since the agent files keep their own copies — bar one line: the known-sources line reaches spawned pipeline agents here alone, its owner `kb-navigation.md § Known sources`. Same pointer form as the prohibitions envelope: one imperative per line, each naming the section that owns it. The hook informs, it does not enforce — a synchronous hook decision is not honored for a background subagent's tool call, so nothing here is a gate.
- **On-demand rules** → `rules/on-demand/*.md`, *not* injected. The hook emits a **Read-Index** instead: one line per file, its path relative to the plugin root the payload states once + the file's `> Read when:` trigger. Read the file when its trigger fires.
- **Decision citations** → the `ADR-n` tags in the agents and rules are provenance pointers into the plugin's source repository's architecture record (where a rule means *your* project's decision register instead, it says so); `rules/on-demand/agents-workflow.md` § Glossary ships one-line meanings for the private terms and the most-cited decisions.
- **Coordination protocol & per-agent conventions** → **inlined directly into the agent files** (plugin agents can't `@`-import bundled files, and `${CLAUDE_PLUGIN_ROOT}` doesn't expand in agent/command markdown — a command's `` !` ``-preprocess line is the exception the plugin relies on, because the CLI runs that line and substitutes its output before the model sees the file). Each pipeline agent carries its own `## Coordination Protocol`; the team-lead also carries `## Operations`.
- **Project-owned docs** (`docs/architecture/`, `docs/conventions/`, `docs/kb/`) → agents **read the architecture and conventions indexes at start**, if present. For questions about behavior, they may read KB entries first and always read the code. Stack-agnostic by design; absent files are skipped.
- **On-demand recipes** → skills, invoked by name (architect → `create-implementation-plan`/`create-architecture-doc`; po → `create-feature-spec`; learner → `improve-flow`/`improve-skills`).

## Security

Claude Code's permission settings supply the general safety checks. Nexus asks before a push to
main or a file-tool write outside the session's folders. The write prompt explains how to link a
folder through Claude Code's added directories or the product plugin's setup. When nobody can
answer, Nexus refuses the action. In bypass or don't-ask mode Claude Code shows no questions, so the
agent's own question in the chat is the ask and Nexus lets the action through. Its role checks keep
each pipeline role within its file scope.

To protect password files, add `Read(./.env)` and `Read(./secrets/**)` to Claude Code's deny rules.

With `userConfig.token_audit` on (default off), `audit-logger.js` runs asynchronously and appends every tool call to `.claude/audit/{session_id}.log` (record-only; never blocks).

## Reply form

The always-on reply-form paragraph, delivered every session, shapes how replies are *formed*: answer at the level the question was asked — a product-worded question gets the outcome in plain words, a technical one gets a technical answer, a mixed one is treated as product — and offer the held-back depth in one closing line instead of front-loading it. Error reports, failing tests, security warnings, destructive-action confirmations and any decision the agent puts to you are exempt and keep their full content. Reply *form* only: reasoning, verification and tool use are untouched.

Ask for a "short version" and the agent rewrites the answer shorter: bullets stay bullets, points are dropped rather than merged, and every condition, cost, warning and error is kept.

It is on by default and controlled by one committed key, `replyStyle` in the project's `.claude/nexus-agents.json`. Only the literal string `off` turns it off — any casing, surrounding whitespace ignored. **Anything else leaves it on:** a missing file, a missing key, a value that is not a string, an unrecognised value, a file that cannot be read, or one that does not parse. A broken config never costs a session its rules, and nothing is injected into the session to complain about it — `/nexus:style` is where you find out.

| Command | Effect |
|---------|--------|
| `/nexus:style` | Reports the state the file resolves to, where that came from, and the config file's full path. Writes nothing. |
| `/nexus:style on` | Sets the key to `on` and prints the paragraph, so the rule applies for the rest of this session too. |
| `/nexus:style off` | Sets the key to `off` and prints the stand-down notice. |

Both writes behave the same way. Either one creates `.claude/nexus-agents.json` containing only that key if the file does not exist, and preserves every other key byte-for-byte if it does. If the key already holds the value you asked for — **or the file or key is absent, which is the same as `on`** — nothing is written and nothing is created; the report says *already on* / *already off*. If the file exists but does not parse, nothing is written at all and the command says why.

The **printed** half always runs, whatever the file half did: the key decides what the *next* session receives, while what the command prints takes effect immediately — this session's delivery was decided at its start and need not match the file. **A user-set Claude Code output style wins**, which the paragraph says itself; the plugin performs no detection of that setting and never edits it.

## File links

In a terminal session, a file path in a reply cannot be clicked, but a `file:///` link can. So each session started from a terminal is told to name the local files in its replies as links whose text is the file name and whose target is the `file:///` URL of the absolute path — `[plan.md](file:///…/docs/plan.md)` — with any line number as plain text after the link, and is handed its own folder as a ready-made link to build on. Only the main session's replies carry the links: spawned agents report to it, and it names the files to you. Files the agents write — plans, specs, summaries, code — keep repo-relative paths.

It applies only when Claude Code runs in a terminal; an IDE or the desktop app already makes `path:line` clickable and gets nothing. It is on by default: set `"features": { "clickableFileLinks": false }` in the project's `.claude/nexus-agents.json` to turn it off. Any other value, a missing key or file, or a file that does not parse leaves it on. Tested in Windows Terminal; in other terminals the worst case is a link that does not open.

## Feature switches

Most features here ship switched off. The `features` object in the project's `.claude/nexus-agents.json` holds their named switches, and each of those is off unless its value is the JSON `true` — a missing file, section or key, or any other value, leaves it off. One switch is the opposite: `clickableFileLinks` is on unless its value is the JSON `false`. To turn one on, ask the agent to set it, or add it yourself, for example `"features": { "planCutCandidates": true }`; every other key in the file stays as it is.

| Switch | What it turns on | Default |
|--------|------------------|---------|
| `planCutCandidates` | The architect marks the parts of a plan that could be deferred, both plan reviewers judge each one, and you keep or defer each at plan approval; a deferred part becomes a backlog row. | off |
| `compactReadGuard` | After a compact restores a main-session persona, Nexus privately reminds the agent which page of its role to read next. Reminders end when the role has been read or after 20 reminders. Tool calls continue normally. | off |
| `flowAtlas` | Agents may use `docs/flow-atlas/` as one of the repo's maps when the switch is on. The skill that builds the atlas checks the same switch. Off, agents skip the folder and nothing builds it. | off |
| `skillsPerStep` | The architect names every pattern skill a plan step touches, not only one; the developer opens each, the plan critic checks each step's files against the skills, and the code reviewer checks each step's code against the skills it names. | off |
| `pullRequests` | A feature finished on its own branch asks one question at the end: open a pull request on GitHub, or merge now. The pull request carries the run's code review, the run ends there, and nothing merges until a person says so. Off — or with no GitHub remote or no signed-in `gh` — the close asks about the merge alone. | off |
| `codexDirect` | On Windows with Codex installed through npm, jobs outside the developer and solo pipeline seats start Codex directly. On other setups those jobs use the Codex plugin's job runner. Because it depends on the machine, you can also set it as `"codexDirect": true` in your Claude Code profile's `nexus/profile.json`; a repo that sets the switch to `true` or `false` wins. | off |
| `technicalDecisionsByAgent` | The PO and the architect decide changes to how the work is built themselves — where a check lives, a pattern, a timing value — and show each one in the list of points at the end of the review conversation as a "Technical change" you can overrule; what users get, scope, cost, time and approvals are still asked, and so is any change the source tells them to ask about or that needs your permission. For a repo whose technology you would rather leave to them. | off |
| `clickableFileLinks` | In a terminal session, replies name local files as clickable `file:///` links — see *File links* above. Only the JSON `false` turns it off. | on |

### Your own switches

Set these keys once at the top level of `nexus/profile.json` in your Claude Code config folder
(`CLAUDE_CONFIG_DIR` or `~/.claude`). Each Claude Code profile has its own file. Nexus reads
`nexusQuestionStyle` and `questionsAsText` exclusively from that file at each session start. The
three switches default to off.

```json
{
  "nexusQuestionStyle": true,
  "questionsAsText": true,
  "autoRoutineQuestions": true
}
```

- `nexusQuestionStyle` puts the question first, then one short paragraph of why and facts in plain words.
  A check sends back a badly shaped question. Off, agents ask in Claude Code's own style. Either way,
  the recommended answer comes first with its confidence, questions are held while you are away, and a
  gear answers its own questions.
- `questionsAsText` shows a question that needs explaining with its explanation in the message. Reply
  with a letter or your own words. Requires `nexusQuestionStyle`.
- `autoRoutineQuestions` takes the recommended answers for routine process choices the gear leaves
  open while you are present, and reports what it chose. A boolean `features.autoRoutineQuestions`
  in the repo’s `.claude/nexus-agents.json` overrides the profile. Product, scope and approach
  choices still reach you, as do checkpoints whose findings argue against continuing by default.

## The decision review

When a feature runs while you are away, its close writes `docs/specs/{slug}/delivery/decision-review.md`: every decision the team took without you, one card each, with the options it had, the one chosen, why, who decided and how sure they were. The cards are grouped by phase (spec, plan, build, review, close), by who decided, by kind — business, product or technical — and by confidence, and the ones a record marks for you are listed first. Each card ends with a verdict line: write `ok`, or `overrule:` and your reason, then ask the PO or the architect to read the file, and each overrule becomes a backlog row, a fix or a spec change. A decision recorded with no alternative is one line after the cards. A program writes the file from the records the agents keep, so it adds no time to the run, and writing it again keeps every verdict you filled in. A run you attended, and a solo fix, write none.

## Install

```
/plugin marketplace add <path-or-url to claude-nexus>
/plugin install nexus@claude-nexus
```

Restart Claude Code to activate the plugin.

## Stack-specific work

For .NET / ASP.NET / EF Core / CQRS / DDD / FastEndpoints patterns, install **nexus-dotnet**, which declares `dependencies: ["nexus"]` (so it auto-installs this plugin) and adds the stack code-pattern skills plus convention files. For Vue / Pinia / Tailwind patterns, install **nexus-vue** the same way.
