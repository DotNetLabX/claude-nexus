# nexus — Changelog

## [2.4.185] — 2026-12-07
- PATCH bump.
  - agent instruction/behavior change
  - shipped command changed
  - hook behavior/enforcement change
  - rule (on-demand tier — read on trigger)
  - rule (always-on prohibitions envelope — injected every session)
  - skill change (create-implementation-plan)
  - skill change (questions-format)
  - skill change (summary-format)
  - estate raise: plugins/nexus/agents/architect.md 224564→226531 B — F533-UsableWork: purpose line, close purpose check and its record, usable-when ask, three owner-away choices (owner rulings 2026-12-07)
  - estate raise: plugins/nexus/agents/solo.md 42134→42521 B — F533-UsableWork: purpose line, close purpose check and its record, usable-when ask, three owner-away choices (owner rulings 2026-12-07)
  - estate raise: plugins/nexus/agents/team-lead.md 223828→227724 B — F533-UsableWork: purpose line, close purpose check and its record, usable-when ask, three owner-away choices (owner rulings 2026-12-07)
  - estate raise: plugins/nexus/rules/on-demand/agents-workflow.md 144138→146613 B — F533-UsableWork: purpose line, close purpose check and its record, usable-when ask, three owner-away choices (owner rulings 2026-12-07)
  - estate raise: plugins/nexus/rules/prohibitions/prohibitions.md 4033→4092 B — F533-UsableWork: purpose line, close purpose check and its record, usable-when ask, three owner-away choices (owner rulings 2026-12-07)
  - estate raise: plugins/nexus/skills/create-implementation-plan/references/plan-template.md 20867→21813 B — F533-UsableWork: purpose line, close purpose check and its record, usable-when ask, three owner-away choices (owner rulings 2026-12-07)
  - estate raise: plugins/nexus/skills/questions-format/references/standard-questions.md 42668→47414 B — F533-UsableWork: purpose line, close purpose check and its record, usable-when ask, three owner-away choices (owner rulings 2026-12-07)
  - estate raise: plugins/nexus/skills/summary-format/SKILL.md 13971→15416 B — F533-UsableWork: purpose line, close purpose check and its record, usable-when ask, three owner-away choices (owner rulings 2026-12-07)

## [2.4.184] — 2026-12-07
- PATCH bump.
  - agent instruction/behavior change
  - shipped command changed
  - hook behavior/enforcement change
  - estate raise: plugins/nexus/agents/architect.md 224249→224564 B — F534: times rule (team lead, architect pointer) and the no-ask merge of the default branch into the feature branch
  - estate raise: plugins/nexus/agents/team-lead.md 222974→223828 B — F534: times rule (team lead, architect pointer) and the no-ask merge of the default branch into the feature branch

## [2.4.183] — 2026-12-07
- PATCH bump.
  - agent instruction/behavior change
  - shipped command changed
  - hook behavior/enforcement change
  - rule (on-demand tier — read on trigger)
  - skill change (create-implementation-plan)
  - skill change (questions-format)
  - estate raise: plugins/nexus/agents/architect.md 221757→224249 B — F532-RemovalTags: removal tags (tag home, check D, Builds on row, reader checks)
  - estate raise: plugins/nexus/agents/critic.md 38216→39252 B — F532-RemovalTags: removal tags (tag home, check D, Builds on row, reader checks)
  - estate raise: plugins/nexus/agents/learner.md 78850→79892 B — F532-RemovalTags: removal tags (tag home, check D, Builds on row, reader checks)
  - estate raise: plugins/nexus/agents/po.md 68589→69163 B — F532-RemovalTags: removal tags (tag home, check D, Builds on row, reader checks)
  - estate raise: plugins/nexus/agents/reviewer.md 33872→34795 B — F532-RemovalTags: removal tags — the tag's one home (kb-navigation), check D, the Builds on row, and the plan and code readers' tag checks
  - estate raise: plugins/nexus/agents/team-lead.md 221604→222974 B — F532-RemovalTags: removal tags (tag home, check D, Builds on row, reader checks)
  - estate raise: plugins/nexus/rules/on-demand/agents-workflow.md 143491→144138 B — F532-RemovalTags: removal tags (tag home, check D, Builds on row, reader checks)
  - estate raise: plugins/nexus/rules/on-demand/codex-dispatch.md 59623→61701 B — F532-RemovalTags: removal tags — the tag's one home (kb-navigation), check D, the Builds on row, and the plan and code readers' tag checks
  - estate raise: plugins/nexus/rules/on-demand/kb-navigation.md 4954→9601 B — F532-RemovalTags: removal tags — the tag's one home (kb-navigation), check D, the Builds on row, and the plan and code readers' tag checks
  - estate raise: plugins/nexus/skills/create-implementation-plan/SKILL.md 44856→44974 B — F532-RemovalTags: removal tags (tag home, check D, Builds on row, reader checks)
  - estate raise: plugins/nexus/skills/create-implementation-plan/references/plan-template.md 20189→20867 B — F532-RemovalTags: removal tags (tag home, check D, Builds on row, reader checks)
  - estate raise: plugins/nexus/skills/questions-format/references/standard-questions.md 42065→42668 B — F532-RemovalTags: removal tags (tag home, check D, Builds on row, reader checks)

## [2.4.182] — 2026-12-06
- After a compact, a persona is told in hidden context — never on the owner's screen — which lines of its role file to read next, until it has read them all: one Read returns at most 25,000 tokens, so a role file arrives in pages and an agent could stop after the first. Nothing is ever refused. Behind `features.compactReadGuard` (off by default). Coverage counts only whole lines a Read returned, of one file revision; nested Code Mode reads are not credited; both reminder hooks run in the background, so no Read waits; a re-run or changed persona clears it; it stops after 20 reminders per compact, logged to `violations.log`.
- PATCH bump.
  - hook behavior/enforcement change

## [2.4.181] — 2026-12-06
- The architect, team-lead and PO agent files no longer carry generated copies of the on-demand rule sections; each points to the home section and carries a short generated limits block of the hard-rule lines its seat acts on (the critic-rounds block stays whole in the architect and PO files). architect.md 279 KB → 222 KB and team-lead.md 301 KB → 222 KB, both under the Read tool's 256 KB limit, so a role file re-read after a compact is no longer refused; it still arrives in about four pages of the tool's 25,000-token read, which the restore pointer's read-in-parts line (2.4.178) covers. Each home section now ends with an id'd limits section; the learner and solo carry those limits beside their full blocks.
- PATCH bump.
  - agent instruction/behavior change
  - shipped command changed
  - rule (on-demand tier — read on trigger)
  - estate raise: plugins/nexus/agents/learner.md 76233→78850 B — F520-AgentFileShrink: each home rule section gains a generated limits section of its stop-sign lines with their conditions; learner and solo carry those limits beside the full blocks they already had. Net estate change is a ~165 KB shrink (architect, team-lead, po).
  - estate raise: plugins/nexus/agents/solo.md 41732→42134 B — F520-AgentFileShrink: each home rule section gains a generated limits section of its stop-sign lines with their conditions; learner and solo carry those limits beside the full blocks they already had. Net estate change is a ~165 KB shrink (architect, team-lead, po).
  - estate raise: plugins/nexus/rules/on-demand/agents-workflow.md 140040→143491 B — F520-AgentFileShrink: each home rule section gains a generated limits section of its stop-sign lines with their conditions; learner and solo carry those limits beside the full blocks they already had. Net estate change is a ~165 KB shrink (architect, team-lead, po).
  - estate raise: plugins/nexus/rules/on-demand/codex-dispatch.md 58226→59623 B — F520-AgentFileShrink: each home rule section gains a generated limits section of its stop-sign lines with their conditions; learner and solo carry those limits beside the full blocks they already had. Net estate change is a ~165 KB shrink (architect, team-lead, po).

## [2.4.180] — 2026-12-06
- With questions as text on, an attended main session that ends its turn on a home-made lettered question — options A/B/C… that the closing "Stopped — needs you" line names, with no question line of the text form for them — is sent back once to ask it in the text form (F522). The check runs inside the existing end-of-turn hook, reads at most the last 256 KB of the transcript, and lets the turn through whenever it cannot read the final message whole; spawned agents, headless and owner-away runs are not checked. The main session's start line now names where the text form lives.
- PATCH bump.
  - hook behavior/enforcement change
  - rule (on-demand tier — read on trigger)
  - estate raise: plugins/nexus/rules/on-demand/research-before-asking.md 49348→49458 B — F522: the text form names its end-of-turn check

## [2.4.179] — 2026-12-06
- The automatic short version (F513's Stop hook and its MessageDisplay filter) is removed on the owner's ruling. Saying "short version" now asks for one: the reply form points to `rules/on-demand/reply-forms/short-version.md`, which keeps the long answer's bullets and never writes more than two or three lines of plain text in a row.
- PATCH bump.
  - shipped command changed
  - hook behavior/enforcement change
  - rule (on-demand tier — read on trigger)
  - rule (always-on reply-form envelope — injected every session)
  - estate raise: plugins/nexus/rules/on-demand/reply-forms/short-version.md 0→1314 B — adhoc-ShortVersionOnRequest: the automatic short version is removed; the owner asks for it by saying 'short version' (reply-form sentence + on-demand rule with a bullet-shape fix), owner 2026-12-06
  - estate raise: plugins/nexus/rules/reply-style/reply-form.md 641→780 B — adhoc-ShortVersionOnRequest: the automatic short version is removed; the owner asks for it by saying 'short version' (reply-form sentence + on-demand rule with a bullet-shape fix), owner 2026-12-06

## [2.4.178] — 2026-12-05
- Every spawned nexus pipeline role, developer and solo included, is now told at spawn where the plugin's on-demand rules folder is, so the `→ {file}.md §` pointers in its agent file resolve — before, only the main session got that path. After a compact, the restore pointer now says a role file too big for one Read (the architect and team-lead files are over the tool's 256 KB limit) is read in parts through its last line.
- PATCH bump.
  - hook behavior/enforcement change

## [2.4.177] — 2026-12-04
- The short-version Stop hook now sends one line naming an on-demand rule file (`rules/on-demand/hook-prompts/short-version.md`) instead of its 12-line instruction, which Claude Code printed in full on the owner's screen under "Stop hook reported a problem".
- PATCH bump.
  - hook behavior/enforcement change
  - rule (on-demand tier — read on trigger)
  - estate raise: plugins/nexus/rules/on-demand/hook-prompts/short-version.md 0→1438 B — adhoc-ShortVersionOneLine: the short-version instruction moved out of the Stop hook's on-screen message into an on-demand file (owner, 2026-12-04)

## [2.4.176] — 2026-12-04
- F513: after a long free-form answer (150+ prose words) in an attended main session, a Stop hook asks the agent for a short version written after the work; replies in a Nexus format (topic tables, idea rounds, Decide/Read topics, question forms) are never touched. `/nexus:style off` turns it off with the reply form.
- PATCH bump.
  - shipped command changed
  - hook behavior/enforcement change
  - rule (on-demand tier — read on trigger)

## [2.4.175] — 2026-12-03
- PATCH bump.
  - with auto routine questions on and the owner present, the "plan only" question takes its recommended option instead of being asked (adhoc-PlanOnlyAuto, owner ruling 2026-12-03)
  - agent instruction/behavior change
  - shipped command changed
  - skill change (questions-format)
  - estate raise: plugins/nexus/agents/architect.md 279398→279409 B — adhoc-PlanOnlyAuto: the architect resolves the plan only question instead of asking it (owner, 2026-12-03)

## [2.4.174] — 2026-12-02
- PATCH bump.
  - agent instruction/behavior change
  - shipped command changed
  - hook behavior/enforcement change
  - rule (on-demand tier — read on trigger)
  - rule (always-on prohibitions envelope — injected every session)
  - skill change (create-implementation-plan)
  - skill change (declare-verify-roles)
  - skill change (questions-format)
  - skill change (summary-format)
  - estate raise: plugins/nexus/agents/architect.md 274629→279398 B — F508: auto answers routine questions - the rule, its kept marks and the ask sites that follow it
  - estate raise: plugins/nexus/agents/developer.md 55183→55357 B — F508: auto answers routine questions - the rule, its kept marks and the ask sites that follow it
  - estate raise: plugins/nexus/agents/learner.md 75165→76233 B — F508: auto answers routine questions - the rule, its kept marks and the ask sites that follow it
  - estate raise: plugins/nexus/agents/po.md 95998→97504 B — F508: auto answers routine questions - the rule, its kept marks and the ask sites that follow it
  - estate raise: plugins/nexus/agents/solo.md 41079→41732 B — F508: auto answers routine questions - the rule, its kept marks and the ask sites that follow it
  - estate raise: plugins/nexus/agents/team-lead.md 295989→300915 B — F508: auto answers routine questions - the rule, its kept marks and the ask sites that follow it
  - estate raise: plugins/nexus/rules/on-demand/agents-workflow.md 138812→140045 B — F508: auto answers routine questions - the rule, its kept marks and the ask sites that follow it
  - estate raise: plugins/nexus/rules/on-demand/research-before-asking.md 47696→49348 B — F508: auto answers routine questions - the rule, its kept marks and the ask sites that follow it
  - estate raise: plugins/nexus/rules/prohibitions/prohibitions.md 3971→4033 B — F508: auto answers routine questions - the rule, its kept marks and the ask sites that follow it
  - estate raise: plugins/nexus/skills/create-implementation-plan/references/plan-template.md 20101→20189 B — F508: auto answers routine questions - the rule, its kept marks and the ask sites that follow it
  - estate raise: plugins/nexus/skills/declare-verify-roles/SKILL.md 18410→19486 B — F508: auto answers routine questions - the rule, its kept marks and the ask sites that follow it
  - estate raise: plugins/nexus/skills/questions-format/references/standard-questions.md 39065→42144 B — F508: auto answers routine questions - the rule, its kept marks and the ask sites that follow it
  - estate raise: plugins/nexus/skills/summary-format/SKILL.md 13915→13971 B — F508: auto answers routine questions - the rule, its kept marks and the ask sites that follow it

## [2.4.173] — 2026-12-01
- PATCH bump.
  - skill change (plugin-feedback)
  - estate raise: plugins/nexus/skills/plugin-feedback/SKILL.md 5179→6028 B — F502-SessionExperiences: the new session-experiences skill (nexus-pro) and the plugin-feedback skill's seam to it, plan steps 10 and 12

## [2.4.172] — 2026-11-30
- PATCH bump.
  - agent instruction/behavior change
  - shipped command changed
  - hook behavior/enforcement change
  - rule (on-demand tier — read on trigger)
  - estate raise: plugins/nexus/agents/architect.md 274064→274629 B — F497-CodexFamilyNames: Codex family names resolve to the newest listed version; the rules and the generated agent copies say how a family is read, compared case-insensitively and launched
  - estate raise: plugins/nexus/agents/learner.md 74756→75165 B — F497-CodexFamilyNames: Codex family names resolve to the newest listed version; the rules and the generated agent copies say how a family is read, compared case-insensitively and launched
  - estate raise: plugins/nexus/agents/po.md 95589→95998 B — F497-CodexFamilyNames: Codex family names resolve to the newest listed version; the rules and the generated agent copies say how a family is read, compared case-insensitively and launched
  - estate raise: plugins/nexus/agents/team-lead.md 295424→295989 B — F497-CodexFamilyNames: Codex family names resolve to the newest listed version; the rules and the generated agent copies say how a family is read, compared case-insensitively and launched
  - estate raise: plugins/nexus/rules/on-demand/agents-workflow.md 138656→138812 B — F497-CodexFamilyNames: Codex family names resolve to the newest listed version; the rules and the generated agent copies say how a family is read, compared case-insensitively and launched
  - estate raise: plugins/nexus/rules/on-demand/codex-dispatch.md 57817→58226 B — F497-CodexFamilyNames: Codex family names resolve to the newest listed version; the rules and the generated agent copies say how a family is read, compared case-insensitively and launched
  - estate raise: plugins/nexus/rules/on-demand/pipeline-guardrails.md 37008→37238 B — F497-CodexFamilyNames: Codex family names resolve to the newest listed version; the rules and the generated agent copies say how a family is read, compared case-insensitively and launched

## [2.4.171] — 2026-11-30
- PATCH bump.
  - F495-QuestionSwitchesPerUser: `nexusQuestionStyle` and `questionsAsText` are read only from your profile — top-level keys of `nexus/profile.json` in your Claude Code config folder, off unless the JSON `true` — and no longer from a repo's `features`. A new session-start and spawn line reports both; a repo that still sets the old keys is told once per start where they moved. A profile with a byte-order mark now reads.
  - hook behavior/enforcement change
  - rule (on-demand tier — read on trigger)
  - estate raise: plugins/nexus/rules/on-demand/research-before-asking.md 47624→47696 B — F494-QuestionsAsText added the text form (+4,938 B); F495-QuestionSwitchesPerUser moves its two switches from the repo to the person's profile and names the line that reports them (+72 B)

## [2.4.170] — 2026-11-30
- PATCH bump.
  - agent instruction/behavior change
  - shipped command changed
  - rule (on-demand tier — read on trigger)
  - skill change (create-architecture-doc)
  - estate raise: plugins/nexus/agents/developer.md 55152→55183 B — F496-MapsThenCode: the three navigation agents each state in one clause that maps may come first and the code is always read, since a spawned agent may not open the rule; the pre-edit reads name both documents and code; the README lines follow
  - estate raise: plugins/nexus/agents/solo.md 41019→41079 B — F496-MapsThenCode: the three navigation agents each state in one clause that maps may come first and the code is always read, since a spawned agent may not open the rule; the pre-edit reads name both documents and code; the README lines follow
  - estate raise: plugins/nexus/rules/on-demand/kb-maintenance.md 8200→8227 B — F496-MapsThenCode: the three navigation agents each state in one clause that maps may come first and the code is always read, since a spawned agent may not open the rule; the pre-edit reads name both documents and code; the README lines follow

## [2.4.169] — 2026-11-29
- PATCH bump.
  - agent instruction/behavior change
  - shipped command changed
  - hook behavior/enforcement change
  - rule (on-demand tier — read on trigger)
  - skill change (questions-format)
  - estate raise: plugins/nexus/agents/architect.md 273495→274259 B — F494-QuestionsAsText: questions that need explaining are written as text behind questionsAsText
  - estate raise: plugins/nexus/agents/developer.md 55059→55152 B — F494-QuestionsAsText: questions that need explaining are written as text behind questionsAsText
  - estate raise: plugins/nexus/agents/learner.md 74693→74756 B — F494-QuestionsAsText: questions that need explaining are written as text behind questionsAsText
  - estate raise: plugins/nexus/agents/po.md 95416→95589 B — F494-QuestionsAsText: questions that need explaining are written as text behind questionsAsText
  - estate raise: plugins/nexus/agents/solo.md 41005→41019 B — F494-QuestionsAsText: questions that need explaining are written as text behind questionsAsText
  - estate raise: plugins/nexus/agents/team-lead.md 295064→295424 B — F494-QuestionsAsText: questions that need explaining are written as text behind questionsAsText
  - estate raise: plugins/nexus/rules/on-demand/agents-workflow.md 138417→138656 B — F494-QuestionsAsText: questions that need explaining are written as text behind questionsAsText
  - estate raise: plugins/nexus/rules/on-demand/research-before-asking.md 42686→47624 B — F494-QuestionsAsText: questions that need explaining are written as text behind questionsAsText
  - estate raise: plugins/nexus/skills/questions-format/SKILL.md 8791→9026 B — F494-QuestionsAsText: questions that need explaining are written as text behind questionsAsText
  - estate raise: plugins/nexus/skills/questions-format/references/standard-questions.md 38841→39065 B — F494-QuestionsAsText: questions that need explaining are written as text behind questionsAsText

## [2.4.168] — 2026-11-29
- PATCH bump.
  - agent instruction/behavior change
  - shipped command changed
  - hook behavior/enforcement change
  - rule (on-demand tier — read on trigger)
  - estate raise: plugins/nexus/agents/architect.md 273325→273495 B — F493 - the folder of finished work is deleted at the end: one rule paragraph, its pointers and the campaign's two passages
  - estate raise: plugins/nexus/agents/solo.md 40823→41005 B — F493 - the folder of finished work is deleted at the end: one rule paragraph, its pointers and the campaign's two passages
  - estate raise: plugins/nexus/agents/team-lead.md 293217→295064 B — F493 - the folder of finished work is deleted at the end: one rule paragraph, its pointers, the codex-dispatch sentence and the campaign's two passages
  - estate raise: plugins/nexus/rules/on-demand/agents-workflow.md 136741→138417 B — F493 - the folder of finished work is deleted at the end: one rule paragraph, its pointers, the codex-dispatch sentence and the campaign's two passages
  - estate raise: plugins/nexus/rules/on-demand/codex-dispatch.md 57754→57817 B — F493 - the folder of finished work is deleted at the end: one rule paragraph, its pointers, the codex-dispatch sentence and the campaign's two passages

## [2.4.167] — 2026-11-29
- PATCH bump.
- `features.pullRequests` (off by default) decides pull requests. On, every lane that closes on a branch — team lead,
    architect, a main-session solo — asks one question, pull request or merge, before anything is pushed, and a pull
    request ends the run. Off or absent, no pull request question and today's merge and push questions.
  - **`prTail` is gone, with no fallback:** a repo that set `prTail: true` sets `"features": { "pullRequests": true }`.
  - The worktree of a pull request is removed by the session that merged it, once GitHub reports it merged.
  - No session asks for, offers or suggests publishing or deploying the software.
  - agent instruction/behavior change
  - shipped command changed
  - rule (on-demand tier — read on trigger)
  - rule (always-on prohibitions envelope — injected every session)
  - skill change (edit-shipped-plugin-skill)
  - skill change (questions-format)
  - estate raise: plugins/nexus/agents/architect.md 272295→273325 B — F428-MergeOrPullRequest: the pull request flag and its one question on every lane, the always-on publish rule, and the rule-file cleaning check
  - estate raise: plugins/nexus/agents/solo.md 39698→40823 B — F428-MergeOrPullRequest: the pull request flag and its one question on every lane, the always-on publish rule, and the rule-file cleaning check
  - estate raise: plugins/nexus/agents/team-lead.md 292469→293217 B — F428-MergeOrPullRequest: the pull request flag and its one question on every lane, the always-on publish rule, and the rule-file cleaning check
  - estate raise: plugins/nexus/rules/on-demand/agents-workflow.md 136660→136741 B — F428-MergeOrPullRequest: the pull request flag and its one question on every lane, the always-on publish rule, and the rule-file cleaning check
  - estate raise: plugins/nexus/skills/edit-shipped-plugin-skill/SKILL.md 16272→16649 B — F428-MergeOrPullRequest: the pull request flag and its one question on every lane, the always-on publish rule, and the rule-file cleaning check
  - estate raise: plugins/nexus/skills/questions-format/references/standard-questions.md 37185→38841 B — F428-MergeOrPullRequest: the pull request flag and its one question on every lane, the always-on publish rule, and the rule-file cleaning check

## [2.4.166] — 2026-11-29
- PATCH bump.
  - Specs, plans and their reviews are written in the main checkout on the default branch, with no branch or worktree
    question; the build settles the tree right before its first developer, and a feature keeps one tree.
  - The approved plan is committed on the default branch before a separate tree is cut, or moved there in a repo that
    merges through pull requests. A build with the owner away opens its own worktree instead of switching the shared
    folder, and a developer's step commit names the round's tree.
  - agent instruction/behavior change
  - shipped command changed
  - hook behavior/enforcement change
  - rule (on-demand tier — read on trigger)
  - rule (always-on prohibitions envelope — injected every session)
  - skill change (questions-format)
  - estate raise: plugins/nexus/agents/architect.md 271970→272295 B — F492-PlanOnMain: planning elects no tree, one tree per feature, the transfer rule and the away worktree
  - estate raise: plugins/nexus/agents/po.md 95201→95416 B — F492-PlanOnMain: planning elects no tree, one tree per feature, the transfer rule and the away worktree
  - estate raise: plugins/nexus/agents/solo.md 39391→39698 B — F492-PlanOnMain: planning elects no tree, one tree per feature, the transfer rule and the away worktree
  - estate raise: plugins/nexus/agents/team-lead.md 290650→292469 B — F492-PlanOnMain: planning elects no tree, one tree per feature, the transfer rule and the away worktree
  - estate raise: plugins/nexus/rules/on-demand/agents-workflow.md 134897→136660 B — F492-PlanOnMain: planning elects no tree, one tree per feature, the transfer rule and the away worktree
  - estate raise: plugins/nexus/rules/prohibitions/prohibitions.md 3960→3972 B — F492-PlanOnMain: planning elects no tree, one tree per feature, the transfer rule and the away worktree
  - estate raise: plugins/nexus/skills/questions-format/references/standard-questions.md 37016→37185 B — F492-PlanOnMain: planning elects no tree, one tree per feature, the transfer rule and the away worktree

## [2.4.165] — 2026-11-28
- PATCH bump.
  - The seat box's two `ps` lookups (process start time, process session) now start hidden like every other start the
    run loop can reach, so the campaign's hidden-start check passes again.

## [2.4.164] — 2026-11-28
- PATCH bump.
  - skill change (improve-skills)
  - estate raise: plugins/nexus/skills/improve-skills/SKILL.md 14441→14539 B — F490-SkillToolsUpdate: the skill check's two new warnings named in improve-skills and evaluate-skill

## [2.4.163] — 2026-11-26
- The core guard no longer refuses a push to `main` or a write outside the session's folders in an attended session in bypass or don't-ask mode, where Claude Code shows no hook question: the agent's own question in the chat is the ask. A helper, a headless run or the owner-away mark is still refused with the way out, other modes still ask, and the role checks are unchanged (adhoc-GuardAsksInBypass, owner ruling 2026-11-26).
- PATCH bump.
  - hook behavior/enforcement change

## [2.4.162] — 2026-11-25
- The core guard keeps two limits and drops its own safety list (F426): a push to `main` and a write outside the session's folders, its working copies and its linked repos are asked where a person can answer, and refused with the way out (the `!` prefix, or how to link the folder) where nobody can; the role checks always run and now cover Dart files. The install-time `security_mode` setting is gone: a team that chose `hardened` loses its blocks (deletes outside the project, admin rights, force-push, hard reset, remote scripts, publishing, secret files) — Claude Code's own permission settings cover those. The close's push question is asked for `main` only, and with the owner away `main` stays local and the owed push is listed. A main-session product owner may start a read-only helper for a fact about the code. Known limits are listed in ADR-193.
- PATCH bump.
  - plugin.json metadata change
  - agent instruction/behavior change
  - shipped command changed
  - hook behavior/enforcement change
  - rule (on-demand tier — read on trigger)
  - skill change (create-feature-spec)
  - skill change (questions-format)
  - estate raise: plugins/nexus/agents/architect.md 271927→271970 B — F426-PoPublishFeedback: the push to main is asked where a person can answer and held and listed elsewhere; the product push confirms the named destination; a main-session PO may start a read-only code-fact helper (plan steps 6, 7, 9 and review fix rounds 1-2); the guard's safety list and security setting are removed elsewhere
  - estate raise: plugins/nexus/agents/po.md 94201→95201 B — F426-PoPublishFeedback: the push to main is asked where a person can answer and held and listed elsewhere; the product push confirms the named destination; a main-session PO may start a read-only code-fact helper (plan steps 6, 7, 9 and review fix rounds 1-2); the guard's safety list and security setting are removed elsewhere
  - estate raise: plugins/nexus/agents/solo.md 39347→39391 B — F426-PoPublishFeedback: the push to main is asked where a person can answer and held and listed elsewhere; the product push confirms the named destination; a main-session PO may start a read-only code-fact helper (plan steps 6, 7, 9 and review fix rounds 1-2); the guard's safety list and security setting are removed elsewhere
  - estate raise: plugins/nexus/skills/create-feature-spec/SKILL.md 8994→9007 B — F426-PoPublishFeedback: the push to main is asked where a person can answer and held and listed elsewhere; the product push confirms the named destination; a main-session PO may start a read-only code-fact helper (plan steps 6, 7, 9 and review fix rounds 1-2); the guard's safety list and security setting are removed elsewhere
  - estate raise: plugins/nexus/skills/questions-format/references/standard-questions.md 36973→37016 B — F426-PoPublishFeedback: the push to main is asked where a person can answer and held and listed elsewhere; the product push confirms the named destination; a main-session PO may start a read-only code-fact helper (plan steps 6, 7, 9 and review fix rounds 1-2); the guard's safety list and security setting are removed elsewhere

## [2.4.161] — 2026-11-25
- PATCH bump.
  - hook behavior/enforcement change
  - rule (on-demand tier — read on trigger)
  - estate raise: plugins/nexus/rules/on-demand/codex-dispatch.md 56276→57754 B — F475-CodexSeatDatabaseTests: § Seat job states how a seat's test call the container engine refused is handed to the host during the job (spec rules 9 and 12)

## [2.4.160] — 2026-11-24
- The architect looks up the developer and solo seat before every start in its own lanes, so a Codex seat is never started as Claude; additions put to the owner to keep or drop show how rare their case is and what they cost to build.
  - agent instruction/behavior change
  - shipped command changed
  - skill change (questions-format)
  - estate raise: plugins/nexus/agents/architect.md 271916→271927 B — adhoc-AdditionScoresSeatLookup: the architect looks up the developer and solo seat before every start; additions put to the owner carry rarity and effort scores
  - estate raise: plugins/nexus/skills/questions-format/references/standard-questions.md 36803→36973 B — adhoc-AdditionScoresSeatLookup: the architect looks up the developer and solo seat before every start; additions put to the owner carry rarity and effort scores

## [2.4.159] — 2026-11-24
- Clarify how POs write criteria that exercise the change, keep unresolved scope or solution choices open, and turn feedback points into optional flows.
  - agent instruction/behavior change
  - shipped command changed
  - skill change (create-feature-spec)
  - estate raise: plugins/nexus/agents/po.md 94106→94201 B — F468-ClearerTickets: qualify criterion research and open choices, define the feedback flow, and point product skills at the resolved layout.
  - estate raise: plugins/nexus/skills/create-feature-spec/SKILL.md 8663→8994 B — F468-ClearerTickets: qualify criterion research and open choices, define the feedback flow, and point product skills at the resolved layout.
  - estate raise: plugins/nexus/skills/create-feature-spec/workflows/Template.md 10765→13203 B — F468-ClearerTickets: qualify criterion research and open choices, define the feedback flow, and point product skills at the resolved layout.

## [2.4.158] — 2026-11-24
- PATCH bump.
  - agent instruction/behavior change
  - shipped command changed
  - hook behavior/enforcement change
  - rule (on-demand tier — read on trigger)
  - estate raise: plugins/nexus/agents/architect.md 271772→271916 B — adhoc-CodexDirectProfile: the codexDirect switch can also be set in the user's profile; one sentence in codex-dispatch § Time limit and fallback, mirrored into the four agents that include it
  - estate raise: plugins/nexus/agents/learner.md 74620→74764 B — adhoc-CodexDirectProfile: the codexDirect switch can also be set in the user's profile; one sentence in codex-dispatch § Time limit and fallback, mirrored into the four agents that include it
  - estate raise: plugins/nexus/agents/po.md 93962→94106 B — adhoc-CodexDirectProfile: the codexDirect switch can also be set in the user's profile; one sentence in codex-dispatch § Time limit and fallback, mirrored into the four agents that include it
  - estate raise: plugins/nexus/agents/team-lead.md 290842→290986 B — adhoc-CodexDirectProfile: the codexDirect switch can also be set in the user's profile; one sentence in codex-dispatch § Time limit and fallback, mirrored into the four agents that include it
  - estate raise: plugins/nexus/rules/on-demand/codex-dispatch.md 56132→56276 B — adhoc-CodexDirectProfile: the codexDirect switch can also be set in the user's profile; one sentence in codex-dispatch § Time limit and fallback, mirrored into the four agents that include it

## [2.4.157] — 2026-11-24
- F471-LiveViewOneShape: a Codex job's running file (`.claude/audit/codex-running/`) also names the model the start resolved, `null` where none, at the companion, direct and seat starts — one more field; no reader loses anything.

## [2.4.156] — 2026-11-24
- PATCH bump.
  - agent instruction/behavior change
  - shipped command changed
  - hook behavior/enforcement change
  - rule (on-demand tier — read on trigger)
  - estate raise: plugins/nexus/agents/architect.md 271464→271772 B — F470-CodexDirectJobs: the direct Codex route in codex-dispatch.md and its generated copies in four agents
  - estate raise: plugins/nexus/agents/learner.md 74267→74620 B — F470-CodexDirectJobs: the direct Codex route in codex-dispatch.md and its generated copies in four agents
  - estate raise: plugins/nexus/agents/po.md 93609→93962 B — F470-CodexDirectJobs: the direct Codex route in codex-dispatch.md and its generated copies in four agents
  - estate raise: plugins/nexus/agents/team-lead.md 290534→290842 B — F470-CodexDirectJobs: the direct Codex route in codex-dispatch.md and its generated copies in four agents
  - estate raise: plugins/nexus/rules/on-demand/codex-dispatch.md 55623→56132 B — F470-CodexDirectJobs: the direct Codex route in codex-dispatch.md and its generated copies in four agents

## [2.4.155] — 2026-11-23
- PATCH bump.
  - skill change (edit-shipped-plugin-skill)
  - estate raise: plugins/nexus/skills/edit-shipped-plugin-skill/SKILL.md 15805→16272 B — adhoc-RuleBoyScout: the rule check before changing a shipped rule replaces the no-patching line

## [2.4.154] — 2026-11-23
- PATCH bump.
  - agent instruction/behavior change
  - shipped command changed
  - rule (on-demand tier — read on trigger)
  - rule (always-on kernel — injected every session)
  - skill change (questions-format)
  - skill change (review-format)
  - skill change (summary-format)
  - estate raise: plugins/nexus/agents/reviewer.md 33759→33872 B — F465-ThreeReviewsThreeFixes: the limit is one short rule; agents, rules and skills are 3.3 KB smaller than before the feature
  - estate raise: plugins/nexus/rules/workflow-core.md 4874→4894 B — F465-ThreeReviewsThreeFixes: the limit is one short rule; agents, rules and skills are 3.3 KB smaller than before the feature

## [2.4.153] — 2026-11-23
- PATCH bump.
  - agent instruction/behavior change
  - shipped command changed
  - rule (on-demand tier — read on trigger)
  - rule (always-on kernel — injected every session)
  - skill change (questions-format)
  - skill change (review-format)
  - skill change (summary-format)
  - estate raise: plugins/nexus/agents/architect.md 272370→274924 B — F465-ThreeReviewsThreeFixes: the limit becomes 3 reviews and 3 fixes; dispatch sites stop at the last fix, and one catalogue entry is added
  - estate raise: plugins/nexus/agents/critic.md 38214→38219 B — F465-ThreeReviewsThreeFixes: the limit becomes 3 reviews and 3 fixes; dispatch sites stop at the last fix, and one catalogue entry is added
  - estate raise: plugins/nexus/agents/learner.md 74265→74270 B — F465-ThreeReviewsThreeFixes: the limit becomes 3 reviews and 3 fixes; dispatch sites stop at the last fix, and one catalogue entry is added
  - estate raise: plugins/nexus/agents/po.md 93607→93612 B — F465-ThreeReviewsThreeFixes: the limit becomes 3 reviews and 3 fixes; dispatch sites stop at the last fix, and one catalogue entry is added
  - estate raise: plugins/nexus/agents/solo.md 39345→39350 B — F465-ThreeReviewsThreeFixes: the limit becomes 3 reviews and 3 fixes; dispatch sites stop at the last fix, and one catalogue entry is added
  - estate raise: plugins/nexus/agents/team-lead.md 292114→295962 B — F465-ThreeReviewsThreeFixes: the limit becomes 3 reviews and 3 fixes; dispatch sites stop at the last fix, and one catalogue entry is added
  - estate raise: plugins/nexus/rules/on-demand/agents-workflow.md 135674→137886 B — F465-ThreeReviewsThreeFixes: the limit becomes 3 reviews and 3 fixes; dispatch sites stop at the last fix, and one catalogue entry is added
  - estate raise: plugins/nexus/rules/on-demand/codex-dispatch.md 55623→55806 B — F465-ThreeReviewsThreeFixes: the limit becomes 3 reviews and 3 fixes; dispatch sites stop at the last fix, and one catalogue entry is added
  - estate raise: plugins/nexus/rules/on-demand/rule-check.md 16403→16638 B — F465-ThreeReviewsThreeFixes: the limit becomes 3 reviews and 3 fixes; dispatch sites stop at the last fix, and one catalogue entry is added
  - estate raise: plugins/nexus/rules/workflow-core.md 4870→4874 B — F465-ThreeReviewsThreeFixes: the limit becomes 3 reviews and 3 fixes; dispatch sites stop at the last fix, and one catalogue entry is added
  - estate raise: plugins/nexus/skills/questions-format/references/standard-questions.md 36808→38199 B — F465-ThreeReviewsThreeFixes: the limit becomes 3 reviews and 3 fixes; dispatch sites stop at the last fix, and one catalogue entry is added
  - estate raise: plugins/nexus/skills/review-format/SKILL.md 32328→32843 B — F465-ThreeReviewsThreeFixes: the limit becomes 3 reviews and 3 fixes; dispatch sites stop at the last fix, and one catalogue entry is added
  - estate raise: plugins/nexus/skills/summary-format/SKILL.md 13927→14104 B — F465-ThreeReviewsThreeFixes: the limit becomes 3 reviews and 3 fixes; dispatch sites stop at the last fix, and one catalogue entry is added

## [2.4.152] — 2026-11-23
- PATCH bump.
  - rule (on-demand tier — read on trigger)

## [2.4.151] — 2026-11-22
- PATCH bump.
  - hook behavior/enforcement change

## [2.4.150] — 2026-11-22
- PATCH bump.
  - hook behavior/enforcement change

## [2.4.149] — 2026-11-22
- PATCH bump.
  - hook behavior/enforcement change

## [2.4.148] — 2026-11-22
- PATCH bump.
  - hook behavior/enforcement change
  - rule (on-demand tier — read on trigger)

## [2.4.147] — 2026-11-22
- PATCH bump.
  - agent instruction/behavior change
  - shipped command changed
  - hook behavior/enforcement change
  - estate raise: plugins/nexus/agents/architect.md 271587→272370 B — F455-SoloPresentsFirst: a delegated solo presents its approach first and gets one answer (solo.md delegated-brief paragraph and its never-do bullets; architect.md hand-off paragraph)
  - estate raise: plugins/nexus/agents/solo.md 37684→39345 B — F455-SoloPresentsFirst: a delegated solo presents its approach first and gets one answer (solo.md delegated-brief paragraph and its never-do bullets; architect.md hand-off paragraph)

## [2.4.146] — 2026-11-22
- PATCH bump.
  - hook behavior/enforcement change: the summary gate's critic-record check reads the round's declared
    worktree, as the test-evidence and registry checks do, not the main checkout's carried-over copy.
  - hook behavior/enforcement change: `lessons-append.js` makes its temporary file beside `lessons.md`, so a
    Codex seat in a worktree can still write the file after another role's lesson lands.

## [2.4.145] — 2026-11-22
- PATCH bump.
  - agent instruction/behavior change
  - shipped command changed
  - hook behavior/enforcement change
  - rule (on-demand tier — read on trigger)
  - rule (always-on prohibitions envelope — injected every session)
  - skill change (questions-format)
  - estate raise: plugins/nexus/agents/architect.md 269846→271587 B — F453-SpeedModelSetup: the speed preset's ordered job lists, the author check by exact model, a Codex model on every Codex start and speed's builder seats are stated in the presets rule, the Codex dispatch rule and every reader-pair passage (agents, workflow, catalogue), plus the panel and research starts under speed; owner-approved plan, 2026-11-21
  - estate raise: plugins/nexus/agents/learner.md 72743→74265 B — F453-SpeedModelSetup: the speed preset's ordered job lists, the author check by exact model, a Codex model on every Codex start and speed's builder seats are stated in the presets rule, the Codex dispatch rule and every reader-pair passage (agents, workflow, catalogue), plus the panel and research starts under speed; owner-approved plan, 2026-11-21
  - estate raise: plugins/nexus/agents/po.md 92085→93607 B — F453-SpeedModelSetup: the speed preset's ordered job lists, the author check by exact model, a Codex model on every Codex start and speed's builder seats are stated in the presets rule, the Codex dispatch rule and every reader-pair passage (agents, workflow, catalogue), plus the panel and research starts under speed; owner-approved plan, 2026-11-21
  - estate raise: plugins/nexus/agents/team-lead.md 290566→292114 B — F453-SpeedModelSetup: the speed preset's ordered job lists, the author check by exact model, a Codex model on every Codex start and speed's builder seats are stated in the presets rule, the Codex dispatch rule and every reader-pair passage (agents, workflow, catalogue), plus the panel and research starts under speed; owner-approved plan, 2026-11-21
  - estate raise: plugins/nexus/rules/on-demand/agents-workflow.md 135506→135747 B — F453-SpeedModelSetup: the speed preset's ordered job lists, the author check by exact model, a Codex model on every Codex start and speed's builder seats are stated in the presets rule, the Codex dispatch rule and every reader-pair passage (agents, workflow, catalogue), plus the panel and research starts under speed; owner-approved plan, 2026-11-21
  - estate raise: plugins/nexus/rules/on-demand/codex-dispatch.md 54849→55731 B — F453-SpeedModelSetup: the speed preset's ordered job lists, the author check by exact model, a Codex model on every Codex start and speed's builder seats are stated in the presets rule, the Codex dispatch rule and every reader-pair passage (agents, workflow, catalogue), plus the panel and research starts under speed; owner-approved plan, 2026-11-21
  - estate raise: plugins/nexus/rules/on-demand/pipeline-guardrails.md 33287→37008 B — F453-SpeedModelSetup: the speed preset's ordered job lists, the author check by exact model, a Codex model on every Codex start and speed's builder seats are stated in the presets rule, the Codex dispatch rule and every reader-pair passage (agents, workflow, catalogue), plus the panel and research starts under speed; owner-approved plan, 2026-11-21
  - estate raise: plugins/nexus/rules/prohibitions/prohibitions.md 3940→3960 B — F453-SpeedModelSetup: the speed preset's ordered job lists, the author check by exact model, a Codex model on every Codex start and speed's builder seats are stated in the presets rule, the Codex dispatch rule and every reader-pair passage (agents, workflow, catalogue), plus the panel and research starts under speed; owner-approved plan, 2026-11-21

## [2.4.144] — 2026-11-21
- PATCH bump.
  - agent instruction/behavior change
  - shipped command changed
  - hook behavior/enforcement change
  - rule (on-demand tier — read on trigger)
  - estate raise: plugins/nexus/agents/architect.md 269480→269846 B — F443-SeatEndFromRealRun: the Codex developer/solo seat runs codex exec in a Windows job object (the box) - codex-dispatch.md Seat job says how the box starts, ends, holds its own limit and is cleaned up, and the generated Codex blocks in four agents carry the seat route's lines
  - estate raise: plugins/nexus/agents/learner.md 72377→72743 B — F443-SeatEndFromRealRun: the Codex developer/solo seat runs codex exec in a Windows job object (the box) - codex-dispatch.md Seat job says how the box starts, ends, holds its own limit and is cleaned up, and the generated Codex blocks in four agents carry the seat route's lines
  - estate raise: plugins/nexus/agents/po.md 91719→92085 B — F443-SeatEndFromRealRun: the Codex developer/solo seat runs codex exec in a Windows job object (the box) - codex-dispatch.md Seat job says how the box starts, ends, holds its own limit and is cleaned up, and the generated Codex blocks in four agents carry the seat route's lines
  - estate raise: plugins/nexus/agents/team-lead.md 290200→290566 B — F443-SeatEndFromRealRun: the Codex developer/solo seat runs codex exec in a Windows job object (the box) - codex-dispatch.md Seat job says how the box starts, ends, holds its own limit and is cleaned up, and the generated Codex blocks in four agents carry the seat route's lines
  - estate raise: plugins/nexus/rules/on-demand/codex-dispatch.md 50489→54849 B — F443-SeatEndFromRealRun: the Codex developer/solo seat runs codex exec in a Windows job object (the box) - codex-dispatch.md Seat job says how the box starts, ends, holds its own limit and is cleaned up, and the generated Codex blocks in four agents carry the seat route's lines
  - estate raise: plugins/nexus/rules/on-demand/pipeline-guardrails.md 33073→33287 B — F443-SeatEndFromRealRun: Codex seat jobs run in a Windows job object — codex-dispatch § Seat job/Availability/Time limit describe the box, its end and the legacy release; the generated availability and liveness blocks carry the seat exemption into four agents; pipeline-guardrails opens the developer and solo seats on Windows

## [2.4.143] — 2026-11-21
- PATCH bump.
  - agent instruction/behavior change
  - shipped command changed
  - hook behavior/enforcement change
  - rule (on-demand tier — read on trigger)
  - estate raise: plugins/nexus/agents/architect.md 268300→269480 B — F451-CodexLostJobEarly: a lost Codex job fails at the early window
  - estate raise: plugins/nexus/agents/learner.md 71209→72377 B — F451-CodexLostJobEarly: a lost Codex job fails at the early window
  - estate raise: plugins/nexus/agents/po.md 90551→91719 B — F451-CodexLostJobEarly: a lost Codex job fails at the early window
  - estate raise: plugins/nexus/agents/team-lead.md 289020→290200 B — F451-CodexLostJobEarly: a lost Codex job fails at the early window
  - estate raise: plugins/nexus/rules/on-demand/codex-dispatch.md 49309→50489 B — F451-CodexLostJobEarly: a lost Codex job fails at the early window

## [2.4.142] — 2026-11-21
- PATCH bump.
  - agent instruction/behavior change
  - rule (always-on kernel — injected every session)
  - skill change (improve-flow)
  - skill change (improve-skills)
  - skill change (plugin-feedback)
  - skill change (questions-format)
  - shipped command changed
  - estate raise: plugins/nexus/agents/learner.md 71109→71209 B — F449: plugin-feedback skill; feedback entries carry the need, not a fix
  - estate raise: plugins/nexus/skills/improve-skills/SKILL.md 14370→14441 B — F449: plugin-feedback skill; feedback entries carry the need, not a fix
  - estate raise: plugins/nexus/skills/plugin-feedback/SKILL.md 0→5179 B — F449: plugin-feedback skill; feedback entries carry the need, not a fix
  - estate raise: plugins/nexus/skills/questions-format/references/ask-words.md 3261→3311 B — F449: plugin-feedback skill; feedback entries carry the need, not a fix

## [2.4.141] — 2026-11-21
- PATCH bump.
  - rule (always-on prompt-form envelope — injected every session)
  - estate raise: plugins/nexus/rules/prompt-form/prompt-form.md 844→897 B — adhoc-PromptFenceColored: prompts use only the plain three-backtick fence the owner's screen colors; a prompt that would hold a code block goes to a file

## [2.4.140] — 2026-11-20
- PATCH bump.
  - agent instruction/behavior change
  - hook behavior/enforcement change
  - rule (on-demand tier — read on trigger)
  - skill change (implementation-format)
  - skill change (summary-format)
  - shipped command changed
  - estate raise: plugins/nexus/agents/architect.md 267375→268300 B — F447-RulesInReviewWindow: rule work runs in the review window — the no-rule-list rule check, no clock inside the feature and the close's cut, draft-and-publish module summaries, the gate's committed-register read
  - estate raise: plugins/nexus/agents/developer.md 55053→55166 B — F447-RulesInReviewWindow: rule work runs in the review window — the no-rule-list rule check, no clock inside the feature and the close's cut, draft-and-publish module summaries, the gate's committed-register read
  - estate raise: plugins/nexus/agents/solo.md 37659→37684 B — F447-RulesInReviewWindow: rule work runs in the review window — the no-rule-list rule check, no clock inside the feature and the close's cut, draft-and-publish module summaries, the gate's committed-register read
  - estate raise: plugins/nexus/agents/team-lead.md 287284→289020 B — F447-RulesInReviewWindow: rule work runs in the review window — the no-rule-list rule check, no clock inside the feature and the close's cut, draft-and-publish module summaries, the gate's committed-register read
  - estate raise: plugins/nexus/rules/on-demand/agents-workflow.md 135184→135506 B — F447-RulesInReviewWindow: rule work runs in the review window — the no-rule-list rule check, no clock inside the feature and the close's cut, draft-and-publish module summaries, the gate's committed-register read
  - estate raise: plugins/nexus/rules/on-demand/rule-check.md 12086→16403 B — F447-RulesInReviewWindow: rule work runs in the review window — the no-rule-list rule check, no clock inside the feature and the close's cut, draft-and-publish module summaries, the gate's committed-register read
  - estate raise: plugins/nexus/skills/implementation-format/SKILL.md 19978→20061 B — F447-RulesInReviewWindow: rule work runs in the review window — the no-rule-list rule check, no clock inside the feature and the close's cut, draft-and-publish module summaries, the gate's committed-register read
  - estate raise: plugins/nexus/skills/summary-format/SKILL.md 13926→13927 B — F447-RulesInReviewWindow: rule work runs in the review window — the no-rule-list rule check, no clock inside the feature and the close's cut, draft-and-publish module summaries, the gate's committed-register read

## [2.4.139] — 2026-11-20
- PATCH bump.
  - agent instruction/behavior change
  - shipped command changed
  - hook behavior/enforcement change

## [2.4.138] — 2026-11-19
- PATCH bump.
  - agent instruction/behavior change
  - shipped command changed
  - hook behavior/enforcement change
  - rule (on-demand tier — read on trigger)
  - rule (always-on prohibitions envelope — injected every session)
  - estate raise: plugins/nexus/agents/architect.md 264754→266509 B — F445-CodexWatchWakes: a Codex job wakes nothing; interactive sessions wait on Codex reviews and done checks in the background; the end-of-turn wait line only for work that wakes the session
  - estate raise: plugins/nexus/agents/learner.md 69552→71109 B — F445-CodexWatchWakes: a Codex job wakes nothing; interactive sessions wait on Codex reviews and done checks in the background; the end-of-turn wait line only for work that wakes the session
  - estate raise: plugins/nexus/agents/po.md 88994→90551 B — F445-CodexWatchWakes: a Codex job wakes nothing; interactive sessions wait on Codex reviews and done checks in the background; the end-of-turn wait line only for work that wakes the session
  - estate raise: plugins/nexus/agents/team-lead.md 283223→284978 B — F445-CodexWatchWakes: a Codex job wakes nothing; interactive sessions wait on Codex reviews and done checks in the background; the end-of-turn wait line only for work that wakes the session
  - estate raise: plugins/nexus/rules/on-demand/agents-workflow.md 134046→134357 B — F445-CodexWatchWakes: a Codex job wakes nothing; interactive sessions wait on Codex reviews and done checks in the background; the end-of-turn wait line only for work that wakes the session
  - estate raise: plugins/nexus/rules/on-demand/codex-dispatch.md 47554→49309 B — F445-CodexWatchWakes: a Codex job wakes nothing; interactive sessions wait on Codex reviews and done checks in the background; the end-of-turn wait line only for work that wakes the session
  - estate raise: plugins/nexus/rules/prohibitions/prohibitions.md 3850→3940 B — F445-CodexWatchWakes: a Codex job wakes nothing; interactive sessions wait on Codex reviews and done checks in the background; the end-of-turn wait line only for work that wakes the session

## [2.4.137] — 2026-11-19
- PATCH bump.
  - hook behavior/enforcement change
  - rule (on-demand tier — read on trigger)
  - estate raise: plugins/nexus/rules/on-demand/research-before-asking.md 42623→42778 B — adhoc-AskGateNameAndReason: the contract names the slug confirmation exception and says a refusal quotes what failed

## [2.4.136] — 2026-11-19
- PATCH bump.
  - rule (on-demand tier — read on trigger)
  - estate raise: plugins/nexus/rules/on-demand/research-before-asking.md 42092→42623 B — adhoc-PlainOwnerQuestions: owner questions treat a sent file as unread

## [2.4.135] — 2026-11-17
- PATCH bump.
  - F440-RuleWorkCapped: the close's rule check has one home (`rules/on-demand/rule-check.md`), a tool writes its record, and every pass ends at its time limit — 10 minutes to check and up to 5 for a ruling, and after the merge no register or summary write starts past 10 minutes. What a limit cuts stays in the feature's record and on one backlog row for a finishing run, and never blocks the close or asks the owner. The agent files point at the home instead of repeating it, `close-run.js` names the next call after `--until merge-in`, and the summary gate lets through a row a cut explains (ADR-189). It needs `nexus-miner` 0.1.17, of this release, for the tools.
  - agent instruction/behavior change
  - shipped command changed
  - hook behavior/enforcement change
  - rule (on-demand tier — read on trigger)
  - skill change (summary-format)
  - estate raise: plugins/nexus/agents/architect.md 264354→264754 B — F440-RuleWorkCapped: the rule check's copies become pointers to its one home; a ruling is written in two halves, the record's through the tool, and carries the pass token; the close is reported before the after-close work
  - estate raise: plugins/nexus/rules/on-demand/agents-workflow.md 133977→134046 B — F440-RuleWorkCapped: the rule check's procedure moves to one on-demand home, rules/on-demand/rule-check.md, written for the tool that runs each pass; team-lead.md keeps pointers and shrinks
  - estate raise: plugins/nexus/rules/on-demand/rule-check.md 0→12086 B — F440-RuleWorkCapped: the close's rule check gets one on-demand home, written for the tool that runs each pass: its rows, its record, its time limits, the pass token and the unlock rule
  - estate raise: plugins/nexus/skills/summary-format/SKILL.md 12821→13457 B — F440-RuleWorkCapped: the architect's lanes point at the rule check's home and report the close before the after-close work; summary-format gains the line for rules a time limit cut

## [2.4.134] — 2026-11-17
- PATCH bump.
  - F438-CodexAgentSeats: a pipeline seat can be set to Codex as a write-enabled job checked from outside — built, and shipped shut: the developer's and the solo's rows of the seat table read `not yet`, so no seat job starts until a seat job's end can be confirmed on a real Codex server. One shared reader now reads every Codex entry; a Codex call that only reads job files no longer keeps leftover servers alive.
  - A log `nexus-pro` reads gained information and lost no reader (ADR-136): the hand-back log may carry rows marked `engine: "codex"` and the skill log lines marked `via: "brief"`; `nexus-pro` 0.1.69, of this release, reads both forms.
  - agent instruction/behavior change
  - shipped command changed
  - hook behavior/enforcement change
  - rule (on-demand tier — read on trigger)
  - skill change (implementation-format)
  - estate raise: plugins/nexus/agents/architect.md 261947→264354 B — F438-CodexAgentSeats: pointers to the seat job, Codex as an author family, the done check of a Codex-built round
  - estate raise: plugins/nexus/agents/learner.md 68994→69552 B — F438-CodexAgentSeats: pointers to the seat job, Codex as an author family, the done check of a Codex-built round
  - estate raise: plugins/nexus/agents/po.md 88436→88994 B — F438-CodexAgentSeats: pointers to the seat job, Codex as an author family, the done check of a Codex-built round
  - estate raise: plugins/nexus/agents/team-lead.md 288817→291035 B — F438-CodexAgentSeats: pointers to the seat job, Codex as an author family, the done check of a Codex-built round
  - estate raise: plugins/nexus/rules/on-demand/agents-workflow.md 133129→133977 B — F438-CodexAgentSeats: pointers to the seat job, Codex as an author family, the done check of a Codex-built round
  - estate raise: plugins/nexus/rules/on-demand/codex-dispatch.md 36262→47617 B — F438-CodexAgentSeats: pointers to the seat job, Codex as an author family, the done check of a Codex-built round; fix round 1: a held end's checks wait for its confirmed end, and seat-release drops the safety copies only with --close; fix round 2: a tree git cannot list is a disclosed miss, and the confirming call carries late step-run records; fix round 4: a held tree is released once every process of the job is gone; step 21: the seat job section opens saying no role is a seat today
  - estate raise: plugins/nexus/rules/on-demand/pipeline-guardrails.md 27600→33126 B — F438-CodexAgentSeats: the seat table, the seat job's rules and the write posture's seat exception; step 21: the developer and solo rows read not yet, with the reason
  - estate raise: plugins/nexus/skills/implementation-format/SKILL.md 19720→19886 B — F438-CodexAgentSeats: the seat table, the seat job's rules and the write posture's seat exception

## [2.4.133] — 2026-11-16
- PATCH bump.
  - agent instruction/behavior change
  - rule (on-demand tier — read on trigger)
  - shipped command changed
  - estate raise: plugins/nexus/agents/architect.md 261843→261947 B — F441-ConfirmOnlyOnChange: the brainstorm skill states when the confirm question is asked, what it recommends and that its own text says why; the architect, PO and core-rule sentences are reworded to match
  - estate raise: plugins/nexus/agents/po.md 88332→88436 B — F441-ConfirmOnlyOnChange: the brainstorm skill states when the confirm question is asked, what it recommends and that its own text says why; the architect, PO and core-rule sentences are reworded to match
  - estate raise: plugins/nexus/rules/on-demand/research-before-asking.md 42077→42092 B — F441-ConfirmOnlyOnChange: the brainstorm skill states when the confirm question is asked, what it recommends and that its own text says why; the architect, PO and core-rule sentences are reworded to match

## [2.4.132] — 2026-11-15
- PATCH bump.
  - agent instruction/behavior change
  - shipped command changed
  - hook behavior/enforcement change
  - estate raise: plugins/nexus/agents/architect.md 261836→261843 B — F436-OneTestRunAtATime: the handover's tied-run call carries --wait, so it waits its turn on the machine
  - estate raise: plugins/nexus/agents/team-lead.md 288810→288817 B — F436-OneTestRunAtATime: the handover's tied-run call carries --wait, so it waits its turn on the machine

## [2.4.131] — 2026-11-15
- PATCH bump.
  - agent instruction/behavior change
  - shipped command changed
  - hook behavior/enforcement change
  - rule (on-demand tier — read on trigger)
  - estate raise: plugins/nexus/agents/architect.md 261380→261836 B — F437-CodexModelPerJob: a helper job's Codex entry may name the Codex model its runs are sent
  - estate raise: plugins/nexus/agents/learner.md 68538→68994 B — F437-CodexModelPerJob: a helper job's Codex entry may name the Codex model its runs are sent
  - estate raise: plugins/nexus/agents/po.md 87876→88332 B — F437-CodexModelPerJob: a helper job's Codex entry may name the Codex model its runs are sent
  - estate raise: plugins/nexus/agents/team-lead.md 288354→288810 B — F437-CodexModelPerJob: a helper job's Codex entry may name the Codex model its runs are sent
  - estate raise: plugins/nexus/rules/on-demand/codex-dispatch.md 35645→36262 B — F437-CodexModelPerJob: a helper job's Codex entry may name the Codex model its runs are sent
  - estate raise: plugins/nexus/rules/on-demand/pipeline-guardrails.md 27112→27600 B — F437-CodexModelPerJob: a helper job's Codex entry may name the Codex model its runs are sent

## [2.4.130] — 2026-11-15
- PATCH bump.
  - agent instruction/behavior change
  - shipped command changed
  - hook behavior/enforcement change
  - estate raise: plugins/nexus/agents/solo.md 36576→37169 B — F429-TiedRunAndSoloFence: a solo's do-not-touch list never stops its lessons or its record

## [2.4.129] — 2026-11-15
- PATCH bump.
  - agent instruction/behavior change
  - shipped command changed
  - rule (on-demand tier — read on trigger)
  - skill change (create-implementation-plan)
  - estate raise: plugins/nexus/agents/architect.md 260691→261380 B — F434-MinerRunByDeveloper: the semantic-model miner can be started by a developer on a plan step; its questions go to the architect (cited evidence only) and the owner, kept open with the owner away; a skill that stops for answers gets its own build slice
  - estate raise: plugins/nexus/agents/team-lead.md 288222→288354 B — F434-MinerRunByDeveloper: the semantic-model miner can be started by a developer on a plan step; its questions go to the architect (cited evidence only) and the owner, kept open with the owner away; a skill that stops for answers gets its own build slice
  - estate raise: plugins/nexus/rules/on-demand/agents-workflow.md 131942→133129 B — F434-MinerRunByDeveloper: the semantic-model miner can be started by a developer on a plan step; its questions go to the architect (cited evidence only) and the owner, kept open with the owner away; a skill that stops for answers gets its own build slice
  - estate raise: plugins/nexus/skills/create-implementation-plan/SKILL.md 44452→45153 B — F434-MinerRunByDeveloper: the semantic-model miner can be started by a developer on a plan step; its questions go to the architect (cited evidence only) and the owner, kept open with the owner away; a skill that stops for answers gets its own build slice

## [2.4.128] — 2026-11-13
- PATCH bump.
  - agent instruction/behavior change
  - shipped command changed
  - hook behavior/enforcement change
  - rule (on-demand tier — read on trigger)
  - skill change (create-implementation-plan)
  - skill change (declare-verify-roles)
  - skill change (implementation-format)
  - skill change (review-format)
  - skill change (summary-format)
  - estate raise: plugins/nexus/agents/developer.md 54501→54718 B — F427-TestAfterMerge: tests before the merge and one full run after it — the close order in every seat's text, the premerge role, the campaign's full run and its fix session
  - estate raise: plugins/nexus/agents/reviewer.md 33340→33391 B — F427-TestAfterMerge: tests before the merge and one full run after it — the close order in every seat's text, the premerge role, the campaign's full run and its fix session
  - estate raise: plugins/nexus/agents/solo.md 36105→36576 B — F427-TestAfterMerge: tests before the merge and one full run after it — the close order in every seat's text, the premerge role, the campaign's full run and its fix session
  - estate raise: plugins/nexus/rules/on-demand/agents-workflow.md 131353→131942 B — F427 fix round 1: the premerge role in the roster enumerations, and a busy retest
  - estate raise: plugins/nexus/skills/create-implementation-plan/SKILL.md 44393→44452 B — F427-TestAfterMerge: tests before the merge and one full run after it — the close order in every seat's text, the premerge role, the campaign's full run and its fix session
  - estate raise: plugins/nexus/skills/declare-verify-roles/SKILL.md 17947→18410 B — F427-TestAfterMerge: tests before the merge and one full run after it — the close order in every seat's text, the premerge role, the campaign's full run and its fix session
  - estate raise: plugins/nexus/skills/implementation-format/SKILL.md 19555→19720 B — F427-TestAfterMerge: tests before the merge and one full run after it — the close order in every seat's text, the premerge role, the campaign's full run and its fix session

## [2.4.127] — 2026-11-12
- adhoc-ReadListVisible: in an interview walk the Read turn asks by a plain line ("go on", or name the points you disagree with) instead of a question box, and a reply that opens a box keeps its text above the box to about eight lines, so the open box no longer hides it
  - agent instruction/behavior change
  - shipped command changed
  - rule (on-demand tier — read on trigger)
  - estate raise: plugins/nexus/agents/architect.md 260825→260892 B — adhoc-ReadListVisible: the Read turn opens no question box, and a reply that opens one stays short above it (about eight lines), since an open box hides longer text
  - estate raise: plugins/nexus/agents/po.md 87809→87876 B — adhoc-ReadListVisible: the Read turn opens no question box, and a reply that opens one stays short above it (about eight lines), since an open box hides longer text
  - estate raise: plugins/nexus/rules/on-demand/research-before-asking.md 41849→42077 B — adhoc-ReadListVisible: the Read turn opens no question box, and a reply that opens one stays short above it (about eight lines), since an open box hides longer text

## [2.4.126] — 2026-11-11
- PATCH bump.
  - agent instruction/behavior change
  - shipped command changed
  - hook behavior/enforcement change
  - estate raise: plugins/nexus/agents/architect.md 260686→260825 B — F422-CloseCommand: the close's plain sequence runs as one command (close-run.js) — item 5's command paragraph, the Push gate line, the fast lane's Close clauses, and the usage-record skill's two writes at a command close
  - estate raise: plugins/nexus/agents/team-lead.md 286260→288865 B — F422-CloseCommand: the close's plain sequence runs as one command (close-run.js) — item 5's command paragraph, the Push gate line, the fast lane's Close clauses, and the usage-record skill's two writes at a command close

## [2.4.125] — 2026-11-11
- F423-UsageRecordTruth: the hand-off log gains one key — a developer's hand-back that ends its range carries `range_end`, the range's last step, so that step's work can be told apart from what follows it; a hand-back that is itself a step checkpoint never carries it. The log only gains information: no reader loses anything, and a reader that does not know the key reads the record as before (ADR-136)
  - hook behavior/enforcement change

## [2.4.124] — 2026-11-11
- F420-FreshSessionLeanStart: after a standalone plan, the full-team option means a new session, started from a ready prompt, and the role hook warns when an architect session becomes the team lead; a developer loads each mapped skill once per conversation, reads the plan and the build record once, and leaves a short range note for the next developer
  - agent instruction/behavior change
  - shipped command changed
  - hook behavior/enforcement change
  - skill change (create-implementation-plan)
  - skill change (implementation-format)
  - skill change (questions-format)
  - estate raise: plugins/nexus/agents/architect.md 259617→260686 B — F420-FreshSessionLeanStart: a short range note for the next developer, and the reading rule that points at it
  - estate raise: plugins/nexus/agents/developer.md 52135→54501 B — F420-FreshSessionLeanStart: a short range note for the next developer, and the reading rule that points at it
  - estate raise: plugins/nexus/agents/team-lead.md 285617→286260 B — F420-FreshSessionLeanStart: a short range note for the next developer, and the reading rule that points at it
  - estate raise: plugins/nexus/skills/create-implementation-plan/SKILL.md 44363→44393 B — F420-FreshSessionLeanStart: a skill loaded once counts for a developer's later steps; plan and build record read once
  - estate raise: plugins/nexus/skills/create-implementation-plan/references/plan-template.md 20071→20101 B — F420-FreshSessionLeanStart: a skill loaded once counts for a developer's later steps; plan and build record read once
  - estate raise: plugins/nexus/skills/implementation-format/SKILL.md 17494→19555 B — F420-FreshSessionLeanStart: a short range note for the next developer, and the reading rule that points at it
  - estate raise: plugins/nexus/skills/questions-format/references/standard-questions.md 37019→37067 B — F420-FreshSessionLeanStart: a full-team build starts in a new session, from a ready prompt

## [2.4.123] — 2026-11-10
- PATCH bump.
  - agent instruction/behavior change
  - shipped command changed
  - hook behavior/enforcement change
  - rule (on-demand tier — read on trigger)
  - estate raise: plugins/nexus/agents/architect.md 258919→259617 B — F419-FableForReadersAndPlanners: the Fable split per role — Model presets table gains Need and Why columns and one row per seat; helper-site model rule stated once; done-check model wording in the rules and agents
  - estate raise: plugins/nexus/agents/learner.md 68193→68538 B — F419-FableForReadersAndPlanners: the Fable split per role — Model presets table gains Need and Why columns and one row per seat; done-check model wording in the rules and agents
  - estate raise: plugins/nexus/agents/po.md 87464→87809 B — F419-FableForReadersAndPlanners: the Fable split per role — Model presets table gains Need and Why columns and one row per seat; done-check model wording in the rules and agents
  - estate raise: plugins/nexus/agents/team-lead.md 284909→285617 B — F419-FableForReadersAndPlanners: the Fable split per role — Model presets table gains Need and Why columns and one row per seat; helper-site model rule stated once; done-check model wording in the rules and agents
  - estate raise: plugins/nexus/rules/on-demand/agents-workflow.md 130998→131353 B — F419-FableForReadersAndPlanners: the Fable split per role — Model presets table gains Need and Why columns and one row per seat; done-check model wording in the rules and agents
  - estate raise: plugins/nexus/rules/on-demand/codex-dispatch.md 35552→35654 B — F419-FableForReadersAndPlanners: the Fable split per role — Model presets table gains Need and Why columns and one row per seat; done-check model wording in the rules and agents
  - estate raise: plugins/nexus/rules/on-demand/pipeline-guardrails.md 22844→27112 B — F419-FableForReadersAndPlanners: the Fable split per role — Model presets table gains Need and Why columns and one row per seat; helper-site model rule stated once; done-check model wording in the rules and agents

## [2.4.122] — 2026-11-10
- The test-entry gate reads a script file for a raw test command on a developer seat only: a solo runs any
  script again (the owner's publish among them); a script the command itself writes is still judged
  - hook behavior/enforcement change

## [2.4.121] — 2026-11-10
- Model presets per Claude Code profile: Standard (today's models) or Fable (every started agent on Fable 5.2 at medium); /nexus:model-preset; every model choice in one table
  - agent instruction/behavior change
  - shipped command changed
  - hook behavior/enforcement change
  - rule (on-demand tier — read on trigger)
  - rule (always-on prohibitions envelope — injected every session)
  - skill change (create-implementation-plan)
  - skill change (questions-format)
  - skill change (review-format)
  - skill change (summary-format)
  - estate raise: plugins/nexus/agents/architect.md 257874→258919 B — F418-ModelSetsPerProfile: model presets per profile — one § Model presets section holds every model choice; every other passage names roles
  - estate raise: plugins/nexus/agents/learner.md 67351→68193 B — F418-ModelSetsPerProfile: model presets per profile — one § Model presets section holds every model choice; every other passage names roles
  - estate raise: plugins/nexus/agents/po.md 86622→87464 B — F418-ModelSetsPerProfile: model presets per profile — one § Model presets section holds every model choice; every other passage names roles
  - estate raise: plugins/nexus/agents/reviewer.md 33333→33340 B — F418-ModelSetsPerProfile: model presets per profile — one § Model presets section holds every model choice; every other passage names roles
  - estate raise: plugins/nexus/agents/team-lead.md 283538→284909 B — F418-ModelSetsPerProfile: model presets per profile — one § Model presets section holds every model choice; every other passage names roles
  - estate raise: plugins/nexus/rules/on-demand/agents-workflow.md 130411→130998 B — F418-ModelSetsPerProfile: model presets per profile — one § Model presets section holds every model choice; every other passage names roles
  - estate raise: plugins/nexus/rules/on-demand/codex-dispatch.md 35019→35552 B — F418-ModelSetsPerProfile: model presets per profile — one § Model presets section holds every model choice; every other passage names roles
  - estate raise: plugins/nexus/rules/on-demand/pipeline-guardrails.md 15984→22844 B — F418-ModelSetsPerProfile: model presets per profile — one § Model presets section holds every model choice; every other passage names roles
  - estate raise: plugins/nexus/rules/on-demand/research-before-asking.md 41760→41849 B — F418-ModelSetsPerProfile: model presets per profile — one § Model presets section holds every model choice; every other passage names roles
  - estate raise: plugins/nexus/rules/prohibitions/prohibitions.md 3823→3850 B — F418-ModelSetsPerProfile: model presets per profile — one § Model presets section holds every model choice; every other passage names roles
  - estate raise: plugins/nexus/skills/create-implementation-plan/references/plan-template.md 20061→20071 B — F418-ModelSetsPerProfile: model presets per profile — one § Model presets section holds every model choice; every other passage names roles
  - estate raise: plugins/nexus/skills/questions-format/references/standard-questions.md 36442→37019 B — F418-ModelSetsPerProfile: model presets per profile — one § Model presets section holds every model choice; every other passage names roles
  - estate raise: plugins/nexus/skills/review-format/SKILL.md 32326→32333 B — F418-ModelSetsPerProfile: model presets per profile — one § Model presets section holds every model choice; every other passage names roles
  - estate raise: plugins/nexus/skills/summary-format/SKILL.md 13728→13738 B — F418-ModelSetsPerProfile: model presets per profile — one § Model presets section holds every model choice; every other passage names roles

## [2.4.120] — 2026-11-10
- PATCH bump. adhoc-SpreadFactAsk: when a plan's steps would edit the same fact — a value, a rule, a name — in several files, the architect puts the spread to the owner before writing the step list (consolidate it into one home first, or edit the copies) and never decides that alone.
  - agent instruction/behavior change
  - shipped command changed
  - estate raise: plugins/nexus/agents/architect.md 257353→257874 B — architect: ask before editing a spread fact (owner, 2026-11-10)

## [2.4.119] — 2026-11-10
- PATCH bump. adhoc-FileLinkLabels: in a terminal session, a reply names a local file as a markdown link whose text is the file name and whose target is its `file:///` URL — `[plan.md](file:///…/docs/plan.md)` — instead of the bare URL; the line number stays plain text after it.
  - hook behavior/enforcement change
  - rule (always-on file-links envelope — injected in terminal sessions)
  - estate raise: plugins/nexus/rules/file-links/file-links.md 537→568 B — adhoc-FileLinkLabels: replies name a file as [file name](file:/// URL) instead of a bare URL (owner, 2026-11-10)

## [2.4.118] — 2026-11-09
- PATCH bump. F417-WaitForOwnHelpers: a spawned agent no longer hands back while background work its answer needs still runs, and a coordinator resumes an agent whose last message says it is still waiting.
  - `agents-workflow.md` § All Agents: the self-backgrounded-build rule is widened to any background work a spawned agent's hand-back needs (a build, a test run, a helper agent, a wait on one) — a shell job in the foreground under a bounded timeout, a helper agent spawned in the foreground, and where the platform runs it in the background anyway, the agent stays in the turn until the helper has finished and its result is taken in, never ending the turn on a wait alone; a timer or watch left on purpose is named in the hand-back. The coordinator side: a status-line hand-back is a stranded lane, resumed at once.
  - The final-message rule in the seven agent files (architect, critic, developer, learner, po, reviewer, solo) and the helper spawn contract say it; the architect's lanes treat a spawned agent's status-line hand-back as the size check's stall branch, and the fast lane's checker pass is waited for; `team-lead.md`'s runtime caveat points at the widened rule.
  - Estate growth across the feature: about 3.7 KB over 10 shipped files (reasons recorded in the baseline).
  - agent instruction/behavior change
  - shipped command changed
  - rule (on-demand tier — read on trigger)
  - estate raise: plugins/nexus/agents/architect.md 257326→257353 B — F417-WaitForOwnHelpers: fix round 1
  - estate raise: plugins/nexus/rules/on-demand/agents-workflow.md 130258→130411 B — F417-WaitForOwnHelpers: fix round 1

## [2.4.117] — 2026-11-09
- PATCH bump.
  - hook behavior/enforcement change

## [2.4.116] — 2026-11-09
- PATCH bump.
  - agent instruction/behavior change
  - shipped command changed
  - F414-StepCommitsInArchitectLanes: the architect's lanes send the developer's git rule as one of two fixed lines — a build dispatch keeps the step commit through the commit helper, a fix-round or hand-up dispatch rules it out — and the developer reads a blanket "no git writes" as leaving a plan step's commit, while an instruction that names the step commit is still followed. Architect-led builds in per-step repos made no step commit in 61 of 138 features because their dispatch forbade every git write.
  - estate raise: plugins/nexus/agents/architect.md 255805→256362 B — F414-StepCommitsInArchitectLanes: the fast lane's two verbatim git lines and the developer's reading rule for a blanket git ban
  - estate raise: plugins/nexus/agents/developer.md 51566→52014 B — F414-StepCommitsInArchitectLanes: the fast lane's two verbatim git lines and the developer's reading rule for a blanket git ban

## [2.4.115] — 2026-11-09
- PATCH bump.
  - agent instruction/behavior change
  - shipped command changed
  - hook behavior/enforcement change
  - rule (on-demand tier — read on trigger)
  - rule (always-on prohibitions envelope — injected every session)
  - skill change (questions-format)

## [2.4.114] — 2026-11-09
- PATCH bump.
  - hook behavior/enforcement change

## [2.4.113] — 2026-11-09
- PATCH bump.
  - agent instruction/behavior change
  - shipped command changed
  - hook behavior/enforcement change
  - rule (on-demand tier — read on trigger)
  - skill change (create-feature-spec)
  - skill change (critic-calibration)
  - estate raise: plugins/nexus/agents/architect.md 254486→255823 B — F411: the spec lists its parts
  - estate raise: plugins/nexus/agents/po.md 85521→86501 B — F411: the spec lists its parts
  - estate raise: plugins/nexus/rules/on-demand/agents-workflow.md 129013→129719 B — F411: the spec lists its parts
  - estate raise: plugins/nexus/skills/create-feature-spec/SKILL.md 8352→8663 B — F411: the spec lists its parts
  - estate raise: plugins/nexus/skills/create-feature-spec/workflows/Template.md 8907→10765 B — F411: the spec lists its parts

## [2.4.112] — 2026-11-08
- a repo can run its helper jobs with no agent — `discovery`, `audit` and the new `general` — on Codex, with an effort per job; a helper job waits with `watch`, is never cut for going quiet while its worker lives, falls back to its Claude model when Codex fails, and records its Codex session (F408)
  - **needs nexus-pro 0.1.57 or later** (ADR-136): older usage records count a `helper` Codex job that names a plan or spec as a review reader, and read no window from `watch`; publish nexus-pro first
  - agent instruction/behavior change
  - shipped command changed
  - hook behavior/enforcement change
  - rule (on-demand tier — read on trigger)
  - estate raise: plugins/nexus/agents/architect.md 254275→254486 B — F408-CodexFirstHelpers: the general helper job, a Codex fallback column, the Helper job section and the helper kind in the time-limit block
  - estate raise: plugins/nexus/agents/learner.md 66964→67230 B — F408-CodexFirstHelpers: the general helper job, a Codex fallback column, the Helper job section and the helper kind in the time-limit block
  - estate raise: plugins/nexus/agents/po.md 85237→85521 B — F408-CodexFirstHelpers: the general helper job, a Codex fallback column, the Helper job section and the helper kind in the time-limit block
  - estate raise: plugins/nexus/agents/team-lead.md 284609→284875 B — F408-CodexFirstHelpers: the general helper job, a Codex fallback column, the Helper job section and the helper kind in the time-limit block
  - estate raise: plugins/nexus/rules/on-demand/codex-dispatch.md 32765→35019 B — F408-CodexFirstHelpers: the general helper job, a Codex fallback column, the Helper job section and the helper kind in the time-limit block
  - estate raise: plugins/nexus/rules/on-demand/pipeline-guardrails.md 14389→15984 B — F408-CodexFirstHelpers: the general helper job, a Codex fallback column, the Helper job section and the helper kind in the time-limit block

## [2.4.111] — 2026-11-07
- a red .NET complete run names all its failures (a helper project with IsTestProject false is no test project; each failure points at its test file), and a re-run by name of each failed test closes the feature (F404)
  - hook behavior/enforcement change

## [2.4.110] — 2026-11-07
- A feature inside an epic now meets the close checks a top-level feature meets: the passing complete run, the lessons write and the unruled-rows check. The step-number check and a feature's own delivery folder are read inside an epic too.
  - hook behavior/enforcement change

## [2.4.109] — 2026-11-07
- PATCH bump.
  - agent instruction/behavior change
  - shipped command changed
  - skill change (questions-format)
  - estate raise: plugins/nexus/agents/architect.md 253821→254275 B — F400-MergeBeforeRegisters: merge at the closing commit, a fast after-close by script, and a rule check whose second pass is listed by script
  - estate raise: plugins/nexus/agents/team-lead.md 280180→284609 B — F400-MergeBeforeRegisters: merge at the closing commit, a fast after-close by script, and a rule check whose second pass is listed by script
  - estate raise: plugins/nexus/skills/questions-format/references/standard-questions.md 36307→36500 B — F400-MergeBeforeRegisters: merge at the closing commit, a fast after-close by script, and a rule check whose second pass is listed by script

## [2.4.108] — 2026-11-07
- A complete test run still finishing tests at its time limit keeps going: up to 3 more 2-minute windows, the first silent window cutting it as before, publish's suite included (F402-SlowRunKeepsGoing).
  - hook behavior/enforcement change

## [2.4.107] — 2026-11-07
- PATCH bump.
  - agent instruction/behavior change
  - shipped command changed
  - rule (on-demand tier — read on trigger)
  - skill change (questions-format)
  - estate raise: plugins/nexus/agents/architect.md 252100→253821 B — F394-ReviewGapsFromConsumer: a one-reader reader pick covers its own review; the plan critic and Codex read the conventions; a spec line left unbuilt is listed for the owner
  - estate raise: plugins/nexus/agents/critic.md 37614→38093 B — F394-ReviewGapsFromConsumer: a one-reader reader pick covers its own review; the plan critic and Codex read the conventions; a spec line left unbuilt is listed for the owner
  - estate raise: plugins/nexus/agents/learner.md 65470→66964 B — F394-ReviewGapsFromConsumer: a one-reader reader pick covers its own review; the plan critic and Codex read the conventions; a spec line left unbuilt is listed for the owner
  - estate raise: plugins/nexus/agents/po.md 83743→85237 B — F394-ReviewGapsFromConsumer: a one-reader reader pick covers its own review; the plan critic and Codex read the conventions; a spec line left unbuilt is listed for the owner
  - estate raise: plugins/nexus/agents/team-lead.md 278409→280180 B — F394-ReviewGapsFromConsumer: a one-reader reader pick covers its own review; the plan critic and Codex read the conventions; a spec line left unbuilt is listed for the owner
  - estate raise: plugins/nexus/rules/on-demand/agents-workflow.md 128213→129013 B — F394-ReviewGapsFromConsumer: a one-reader reader pick covers its own review; the plan critic and Codex read the conventions; a spec line left unbuilt is listed for the owner
  - estate raise: plugins/nexus/rules/on-demand/codex-dispatch.md 32090→32765 B — F394-ReviewGapsFromConsumer: a one-reader reader pick covers its own review; the plan critic and Codex read the conventions; a spec line left unbuilt is listed for the owner
  - estate raise: plugins/nexus/skills/questions-format/references/standard-questions.md 36096→36307 B — F394-ReviewGapsFromConsumer: a one-reader reader pick covers its own review; the plan critic and Codex read the conventions; a spec line left unbuilt is listed for the owner

## [2.4.106] — 2026-11-07
- a plan for a safety or concurrency check states what it defends against and where it stops, and the plan and code readers, Codex included, hold their findings to that
  - agent instruction/behavior change
  - shipped command changed
  - rule (on-demand tier — read on trigger)
  - skill change (create-implementation-plan)
  - skill change (review-format)
  - estate raise: plugins/nexus/agents/architect.md 250165→252100 B — F392-PlanStatedLimits: a plan states its limit, and the Nexus and Codex readers hold findings to it
  - estate raise: plugins/nexus/agents/critic.md 36252→37614 B — F392-PlanStatedLimits: a plan states its limit, and the Nexus and Codex readers hold findings to it
  - estate raise: plugins/nexus/agents/learner.md 64452→65470 B — F392-PlanStatedLimits: a plan states its limit, and the Nexus and Codex readers hold findings to it
  - estate raise: plugins/nexus/agents/po.md 82725→83743 B — F392-PlanStatedLimits: a plan states its limit, and the Nexus and Codex readers hold findings to it
  - estate raise: plugins/nexus/agents/reviewer.md 32347→33230 B — F392-PlanStatedLimits: a plan states its limit, and the Nexus and Codex readers hold findings to it
  - estate raise: plugins/nexus/agents/team-lead.md 276649→278409 B — F392-PlanStatedLimits: a plan states its limit, and the Nexus and Codex readers hold findings to it
  - estate raise: plugins/nexus/rules/on-demand/codex-dispatch.md 30330→32090 B — F392-PlanStatedLimits: a plan states its limit, and the Nexus and Codex readers hold findings to it
  - estate raise: plugins/nexus/skills/create-implementation-plan/SKILL.md 43542→44363 B — F392-PlanStatedLimits: a plan states its limit, and the Nexus and Codex readers hold findings to it
  - estate raise: plugins/nexus/skills/create-implementation-plan/references/plan-template.md 19706→20061 B — F392-PlanStatedLimits: a plan states its limit, and the Nexus and Codex readers hold findings to it
  - estate raise: plugins/nexus/skills/review-format/SKILL.md 31726→32326 B — F392-PlanStatedLimits: a plan states its limit, and the Nexus and Codex readers hold findings to it

## [2.4.105] — 2026-11-07
- The owner's twin takes part in away decisions under one user switch: off, it guesses silently and is scored from the decision review; on, its disagreement starts a panel, and it sits there as first voice beside two models.
  - rule (on-demand tier — read on trigger)
  - estate raise: plugins/nexus/rules/on-demand/agents-workflow.md 127901→128213 B — F388-TwinInAwayDecisions: the twin takes part in away decisions under one user switch; its seat, batch view and away rules

## [2.4.104] — 2026-11-06
- The merge at close keeps another session's unsaved edit to a shared record: merge-close.js commits exactly the feature branch's content and puts the other session's edit back unstaged, refusing when both changed the same row
  - agent instruction/behavior change
  - shipped command changed
  - hook behavior/enforcement change
  - estate raise: plugins/nexus/agents/team-lead.md 275737→276649 B — F386: the merge at close commits through merge-close.js, which keeps another session's edit to a shared record

## [2.4.103] — 2026-11-06
- F384-QuestionFirstAsks: an owner question opens with the question, then one short paragraph, then options of one sentence each; the style is for the question box, and the questions file is written for agents
  - agent instruction/behavior change
  - shipped command changed
  - hook behavior/enforcement change
  - rule (on-demand tier — read on trigger)
  - skill change (questions-format)
  - estate raise: plugins/nexus/agents/po.md 82700→82725 B — F384: the question-first form, the screen-only surfaces and the corrected-fact pointers
  - estate raise: plugins/nexus/agents/solo.md 35984→36002 B — F384: the question-first form, the screen-only surfaces and the corrected-fact pointers
  - estate raise: plugins/nexus/agents/team-lead.md 275725→275737 B — F384: the question-first form, the screen-only surfaces and the corrected-fact pointers
  - estate raise: plugins/nexus/skills/questions-format/references/standard-questions.md 36051→36096 B — F384: the question-first form, the screen-only surfaces and the corrected-fact pointers

## [2.4.102] — 2026-11-06
- F380-OneCloseRoutine: one close routine in a normal run and a campaign — the rule check runs beside the done check and the code review, one § Red runs, § After the Close after the closing commit, a campaign unit takes in its campaign branch and the merge tests only what it added; the team lead's communication log gains a **Stage:** line (a log may gain information — ADR-136)
  - agent instruction/behavior change
  - shipped command changed
  - hook behavior/enforcement change
  - rule (on-demand tier — read on trigger)
  - skill change (create-feature-spec)
  - skill change (implementation-format)
  - skill change (review-format)
  - skill change (summary-format)
  - estate raise: plugins/nexus/agents/architect.md 246794→250178 B — F380-OneCloseRoutine: one close routine — the rule check beside the checks, one § Red runs, § After the Close, the campaign points to the core
  - estate raise: plugins/nexus/agents/developer.md 51539→51597 B — F380-OneCloseRoutine: one close routine — the rule check beside the checks, one § Red runs, § After the Close, the campaign points to the core
  - estate raise: plugins/nexus/agents/po.md 82318→82700 B — F380-OneCloseRoutine: one close routine — the rule check beside the checks, one § Red runs, § After the Close, the campaign points to the core
  - estate raise: plugins/nexus/agents/solo.md 35880→35984 B — F380-OneCloseRoutine: one close routine — the rule check beside the checks, one § Red runs, § After the Close, the campaign points to the core
  - estate raise: plugins/nexus/agents/team-lead.md 266576→275725 B — F380-OneCloseRoutine: one close routine — the rule check beside the checks, one § Red runs, § After the Close, the campaign points to the core
  - estate raise: plugins/nexus/rules/on-demand/agents-workflow.md 125479→128139 B — F380-OneCloseRoutine: one close routine — the rule check beside the checks, one § Red runs, § After the Close, the campaign points to the core
  - estate raise: plugins/nexus/skills/create-feature-spec/workflows/Template.md 8864→8907 B — F380-OneCloseRoutine: one close routine — the rule check beside the checks, one § Red runs, § After the Close, the campaign points to the core
  - estate raise: plugins/nexus/skills/implementation-format/SKILL.md 17359→17494 B — F380-OneCloseRoutine: one close routine — the rule check beside the checks, one § Red runs, § After the Close, the campaign points to the core
  - estate raise: plugins/nexus/skills/review-format/SKILL.md 31341→31726 B — F380-OneCloseRoutine: one close routine — the rule check beside the checks, one § Red runs, § After the Close, the campaign points to the core
  - estate raise: plugins/nexus/skills/summary-format/SKILL.md 13595→13728 B — F380-OneCloseRoutine: one close routine — the rule check beside the checks, one § Red runs, § After the Close, the campaign points to the core

## [2.4.101] — 2026-11-06
- PATCH bump.
  - rule (always-on prompt-form envelope — injected every session)
  - estate raise: plugins/nexus/rules/prompt-form/prompt-form.md 0→844 B — F382: prompt-form envelope

## [2.4.100] — 2026-11-06
- PATCH bump. F377-SeveralPlansPerSpec: the architect and the team lead each gain one seam line before a plan review's first readers start.
  - agent instruction/behavior change
  - shipped command changed
  - estate raise: plugins/nexus/agents/architect.md 246585→246794 B — F377-SeveralPlansPerSpec: one seam line
  - estate raise: plugins/nexus/agents/team-lead.md 266373→266576 B — F377-SeveralPlansPerSpec: one seam line

## [2.4.99] — 2026-11-06
- PATCH bump. F364-DecisionReview: every unattended run a team lead or an architect closes ends with a decision review, a program writing it from the run's records; every decision record carries its kind (business, product or technical).
  - agent instruction/behavior change
  - shipped command changed
  - hook behavior/enforcement change
  - rule (on-demand tier — read on trigger)
  - skill change (create-feature-spec)
  - skill change (create-implementation-plan)
  - skill change (implementation-format)
  - skill change (questions-format)
  - skill change (summary-format)
  - estate raise: plugins/nexus/agents/architect.md 245981→246585 B — F364: the decision review
  - estate raise: plugins/nexus/agents/po.md 82041→82318 B — F364: the decision review
  - estate raise: plugins/nexus/agents/team-lead.md 265270→266373 B — F364: the decision review
  - estate raise: plugins/nexus/rules/on-demand/agents-workflow.md 125073→125479 B — F364 fix round 1: the owner-away close's decision review names the campaign-unit exception
  - estate raise: plugins/nexus/skills/create-feature-spec/workflows/Template.md 8616→8864 B — F364: the decision review
  - estate raise: plugins/nexus/skills/create-implementation-plan/references/plan-template.md 19463→19706 B — F364: the decision review
  - estate raise: plugins/nexus/skills/implementation-format/SKILL.md 17163→17359 B — F364: the decision review
  - estate raise: plugins/nexus/skills/questions-format/SKILL.md 10319→10524 B — F364: the decision review
  - estate raise: plugins/nexus/skills/summary-format/SKILL.md 12778→13595 B — F364: the decision review

## [2.4.98] — 2026-11-05
- F376-CampaignFixesRound2: a complete test run in a repo that declares no `fullLimitSeconds` now gets twice the suite's usual time where that is longer than 10 minutes, so a suite that has grown past 10 minutes is no longer cut and run again at every close. The usual time comes from the run's own checkout, or from the main checkout where a new worktree has too few runs; a declared limit or `--timeout-ms` is used as given.
- F376-CampaignFixesRound2: at session start the plugin adds `.claude/pipeline-state/` and `.claude/approval-scope/` to the repository's local git exclude list, shared by every worktree, so no repository has to list them in its own `.gitignore`. It starts no process and prints nothing.
  - estate raise: plugins/nexus/skills/declare-verify-roles/SKILL.md 17473→17947 B — F376-CampaignFixesRound2: an undeclared full-run limit follows twice the suite's usual time

## [2.4.97] — 2026-11-05
- PATCH bump.
  - agent instruction/behavior change
  - shipped command changed
  - hook behavior/enforcement change
  - rule (on-demand tier — read on trigger)
  - rule (always-on prohibitions envelope — injected every session)
  - estate raise: plugins/nexus/agents/architect.md 245879→245981 B — F375: a helper's git write is refused before it runs; the team lead keeps every commit, and a refusal line needs no action
  - estate raise: plugins/nexus/agents/developer.md 51532→51539 B — F375: a helper's git write is refused before it runs; the team lead keeps every commit, and a refusal line needs no action
  - estate raise: plugins/nexus/agents/team-lead.md 264999→265270 B — F375: a helper's git write is refused before it runs; the team lead keeps every commit, and a refusal line needs no action
  - estate raise: plugins/nexus/rules/on-demand/agents-workflow.md 124750→125073 B — F375: a helper's git write is refused before it runs; the team lead keeps every commit, and a refusal line needs no action

## [2.4.96] — 2026-11-05
- F374: the PO's and the team lead's tracker line allows, on a person's yes, a direct write the tracker skill has no action for.
  - agent instruction/behavior change
  - shipped command changed
  - estate raise: plugins/nexus/agents/po.md 81976→82041 B — F374-TrustPeopleCheckAgents: the trust rule across the product plugin's skills, its new actions, and one line each in po and team-lead
  - estate raise: plugins/nexus/agents/team-lead.md 264934→264999 B — F374-TrustPeopleCheckAgents: the trust rule across the product plugin's skills, its new actions, and one line each in po and team-lead

## [2.4.95] — 2026-11-05
- A finding between a round's bar and its always-fix line now answers one question: if nobody touches this, what goes wrong in the finished work? A low starts from leaving it out, a medium from fixing it, and a finding that puts a choice to the owner counts as something going wrong. The author still decides.
  - agent instruction/behavior change
  - shipped command changed
  - rule (on-demand tier — read on trigger)
  - estate raise: plugins/nexus/agents/architect.md 245486→245879 B — F366-AuthorsWeighFindings: the author's call between the lines answers one question, with a starting point by level
  - estate raise: plugins/nexus/agents/learner.md 64059→64452 B — F366-AuthorsWeighFindings: the author's call between the lines answers one question, with a starting point by level
  - estate raise: plugins/nexus/agents/po.md 81583→81976 B — F366-AuthorsWeighFindings: the author's call between the lines answers one question, with a starting point by level
  - estate raise: plugins/nexus/agents/team-lead.md 264541→264934 B — F366-AuthorsWeighFindings: the author's call between the lines answers one question, with a starting point by level
  - estate raise: plugins/nexus/rules/on-demand/agents-workflow.md 124357→124750 B — F366-AuthorsWeighFindings: the author's call between the lines answers one question, with a starting point by level

## [2.4.94] — 2026-11-05
- F371: the core no longer names the retired panel job, so a repository still setting `jobs.panelPeer` hears that nothing reads it; the owner-away rule no longer states a number of panel voices; the architect and the PO start the other voices as their own helpers.
  - agent instruction/behavior change
  - shipped command changed
  - hook behavior/enforcement change
  - rule (on-demand tier — read on trigger)

## [2.4.93] — 2026-11-04
- F361: in a run the owner has left, every decision is taken and listed; only a one-way action, a stop rule the owner named or something physically missing waits; at the fix-round limit no further round runs and the feature closes with blocking rows
  - agent instruction/behavior change
  - shipped command changed
  - hook behavior/enforcement change
  - rule (on-demand tier — read on trigger)
  - rule (always-on prohibitions envelope — injected every session)
  - rule (always-on kernel — injected every session)
  - skill change (create-feature-spec)
  - skill change (create-implementation-plan)
  - skill change (questions-format)
  - skill change (summary-format)
  - estate raise: plugins/nexus/agents/architect.md 244219→245494 B — F361-UnattendedDecideAndGoOn: first-round self-review folds on the away rule
  - estate raise: plugins/nexus/agents/po.md 81479→81591 B — F361-UnattendedDecideAndGoOn: one rule for an owner-away run replaces the waiting clauses; net shrink across the rule set, small growth where a file names the away branch
  - estate raise: plugins/nexus/agents/team-lead.md 264349→264541 B — F361-UnattendedDecideAndGoOn: first-round self-review folds on the away rule
  - estate raise: plugins/nexus/rules/prohibitions/prohibitions.md 3827→3835 B — F361-UnattendedDecideAndGoOn: one rule for an owner-away run replaces the waiting clauses; net shrink across the rule set, small growth where a file names the away branch
  - estate raise: plugins/nexus/rules/workflow-core.md 4867→4874 B — F361-UnattendedDecideAndGoOn: one rule for an owner-away run replaces the waiting clauses; net shrink across the rule set, small growth where a file names the away branch
  - estate raise: plugins/nexus/skills/create-feature-spec/workflows/Template.md 8516→8616 B — F361-UnattendedDecideAndGoOn: one rule for an owner-away run replaces the waiting clauses; net shrink across the rule set, small growth where a file names the away branch
  - estate raise: plugins/nexus/skills/create-implementation-plan/SKILL.md 43517→43542 B — F361-UnattendedDecideAndGoOn: one rule for an owner-away run replaces the waiting clauses; net shrink across the rule set, small growth where a file names the away branch
  - estate raise: plugins/nexus/skills/summary-format/SKILL.md 12607→12778 B — F361-UnattendedDecideAndGoOn: first-round self-review folds on the away rule

## [2.4.92] — 2026-11-04
- F368: run records and test runs say what really happened
  - agent instruction/behavior change
  - shipped command changed
  - hook behavior/enforcement change
  - rule (on-demand tier — read on trigger)
  - estate raise: plugins/nexus/agents/architect.md 244153→244219 B — F368-RecordsAndTestTruth: the re-run clause names a file no installed runner takes; header comments on several runners
  - estate raise: plugins/nexus/agents/team-lead.md 264283→264349 B — F368-RecordsAndTestTruth: the re-run clause names a file no installed runner takes; header comments on several runners
  - estate raise: plugins/nexus/rules/on-demand/agents-workflow.md 124604→124648 B — F368-RecordsAndTestTruth: the re-run clause names a file no installed runner takes; header comments on several runners

## [2.4.91] — 2026-11-04
- PATCH bump.
  - agent instruction/behavior change
  - shipped command changed
  - estate raise: plugins/nexus/agents/architect.md 243403→244153 B — F360: the moments a panel starts, in the personas' own instructions
  - estate raise: plugins/nexus/agents/po.md 81123→81479 B — F360: the moments a panel starts, in the personas' own instructions

## [2.4.90] — 2026-11-03
- PATCH bump.
  - agent instruction/behavior change
  - shipped command changed
  - hook behavior/enforcement change
  - rule (on-demand tier — read on trigger)
  - skill change (critic-calibration)
  - skill change (implementation-format)
  - skill change (review-format)
  - skill change (summary-format)
  - estate raise: plugins/nexus/agents/architect.md 239628→243403 B — F359-AuthorDecidesFindings: the always-fix line, the author's call between the lines, the fold reason column, the critic confidence line, the round gate; fix round 1: a follow-up review reads a left-out finding as settled, the carry-over row drops a finding a later round fixed
  - estate raise: plugins/nexus/agents/critic.md 35614→36252 B — F359-AuthorDecidesFindings: the always-fix line, the author's call between the lines, the fold reason column, the critic confidence line, the round gate
  - estate raise: plugins/nexus/agents/developer.md 50990→51532 B — F359-AuthorDecidesFindings: the always-fix line, the author's call between the lines, the fold reason column, the critic confidence line, the round gate
  - estate raise: plugins/nexus/agents/learner.md 61957→64059 B — F359-AuthorDecidesFindings: the always-fix line, the author's call between the lines, the fold reason column, the critic confidence line, the round gate
  - estate raise: plugins/nexus/agents/po.md 79021→81123 B — F359-AuthorDecidesFindings: the always-fix line, the author's call between the lines, the fold reason column, the critic confidence line, the round gate
  - estate raise: plugins/nexus/agents/reviewer.md 32121→32347 B — F359-AuthorDecidesFindings fix round 1: a follow-up reviewer reads a left-out finding as settled
  - estate raise: plugins/nexus/agents/team-lead.md 260200→264283 B — F359-AuthorDecidesFindings: the always-fix line, the author's call between the lines, the fold reason column, the critic confidence line, the round gate; fix round 1: a follow-up review reads a left-out finding as settled, the carry-over row drops a finding a later round fixed
  - estate raise: plugins/nexus/rules/on-demand/agents-workflow.md 121893→124604 B — F359-AuthorDecidesFindings: the always-fix line, the author's call between the lines, the fold reason column, the critic confidence line, the round gate; fix round 1: the left-out list keeps a finding's newest line and drops one a later round fixed
  - estate raise: plugins/nexus/rules/on-demand/codex-dispatch.md 29217→30330 B — F359-AuthorDecidesFindings: the always-fix line, the author's call between the lines, the fold reason column, the critic confidence line, the round gate; fix round 1: a follow-up review reads a left-out finding as settled, the carry-over row drops a finding a later round fixed
  - estate raise: plugins/nexus/skills/critic-calibration/SKILL.md 12492→12743 B — F359-AuthorDecidesFindings: the always-fix line, the author's call between the lines, the fold reason column, the critic confidence line, the round gate
  - estate raise: plugins/nexus/skills/implementation-format/SKILL.md 16714→17163 B — F359-AuthorDecidesFindings: the always-fix line, the author's call between the lines, the fold reason column, the critic confidence line, the round gate
  - estate raise: plugins/nexus/skills/review-format/SKILL.md 31098→31341 B — F359-AuthorDecidesFindings: the always-fix line, the author's call between the lines, the fold reason column, the critic confidence line, the round gate
  - estate raise: plugins/nexus/skills/summary-format/SKILL.md 11822→12607 B — F359-AuthorDecidesFindings: the always-fix line, the author's call between the lines, the fold reason column, the critic confidence line, the round gate; fix round 1: the left-out list keeps a finding's newest line and drops one a later round fixed

## [2.4.89] — 2026-11-03
- F355-UnverifiedTiedRuns: a tied test run that falls back to the whole unit command, on a repo whose unit has a stage the core does not read the tests of (a Vitest stage in a .NET repo), records the changed files nothing checked (`uncovered`) and those stages (`unread_stages`) and prints them, instead of a plain pass — the verdict is unchanged; the commands a runner composes (one per .NET test project) run on past a red, and every red report's failures are kept.
- PATCH bump.
  - hook behavior/enforcement change

## [2.4.88] — 2026-11-03
- F354-UnattendedTriggersAsRuled: the owner-away rule's panel route (nexus-pro) now takes every decision the PO or the architect would take alone at medium confidence or lower, or unrated, its own recorded decisions included, as the owner ruled for F252.
- PATCH bump.
  - rule (on-demand tier — read on trigger)
  - estate raise: plugins/nexus/rules/on-demand/agents-workflow.md 121515→121893 B — F354: unattended panel and brainstorm triggers as the owner ruled (F252 rule 6, F174 D11)

## [2.4.87] — 2026-11-03
- F333-TestRunning: runs record a busy machine; label-tests labels only the tests a step changed; the test-entry gate judges what a command runs, not what it names (B108); step runs add the wording checks a repo declares (stepTests); timing tests measure without machine load, with a clock-margins lint; BUG-110 child limits
  - agent instruction/behavior change
  - hook behavior/enforcement change
  - skill change (declare-verify-roles)
  - shipped command changed
  - estate raise: plugins/nexus/agents/developer.md 50803→50990 B — F333-TestRunning: step runs add the wording checks a repo declares (stepTests) — the developer's step-test clause and the declare-verify-roles setting
  - estate raise: plugins/nexus/skills/declare-verify-roles/SKILL.md 16751→17473 B — F333-TestRunning: step runs add the wording checks a repo declares (stepTests) — the developer's step-test clause and the declare-verify-roles setting

## [2.4.86] — 2026-11-02
- F337: a recursive delete inside the session's own folder is no longer refused because the command names a folder elsewhere (a cd, a variable); whatever the new reader cannot fully read keeps today's refusal, so nothing allowed today is refused. The planning skill gains a rule for steps that change which commands a check recognises.
  - hook behavior/enforcement change
  - skill change (create-implementation-plan)
  - estate raise: plugins/nexus/skills/create-implementation-plan/SKILL.md 42937→43517 B — F337: command-check inventory rule

## [2.4.85] — 2026-11-02
- F346: after a one-round light plan review fixes a serious finding, the owner is asked the new plan fixes question — build now, or a second review round on the fixes beside the build — recommended by whether a fix changes what the code must do; under a gear whose review already ran its second round, nothing is asked
  - agent instruction/behavior change
  - shipped command changed
  - skill change (create-implementation-plan)
  - skill change (questions-format)
  - estate raise: plugins/nexus/agents/architect.md 238668→239628 B — F346: the plan fixes ask after a light plan review fixes a serious finding
  - estate raise: plugins/nexus/agents/team-lead.md 259878→260200 B — F346: the plan fixes ask after a light plan review fixes a serious finding
  - estate raise: plugins/nexus/skills/create-implementation-plan/SKILL.md 42901→42937 B — F346: the plan fixes ask after a light plan review fixes a serious finding
  - estate raise: plugins/nexus/skills/questions-format/references/standard-questions.md 34137→36313 B — F346: the plan fixes ask after a light plan review fixes a serious finding

## [2.4.84] — 2026-11-02
- Technical decisions by the agent are now a per-repo switch, features.technicalDecisionsByAgent in .claude/nexus-agents.json, off by default: only where it is true do the PO and architect decide changes to how the work is built themselves (a Read topic ending with a Technical change line); off, every change is asked as before F330 and the end-of-turn check counts a Technical change line as a change
  - agent instruction/behavior change
  - shipped command changed
  - hook behavior/enforcement change
  - rule (on-demand tier — read on trigger)
  - estate raise: plugins/nexus/rules/on-demand/research-before-asking.md 43111→43280 B — F340-TechnicalChoicesFlag: the technical-decisions rule moves behind a repo switch, off by default (F330's scattered clauses restored, one gated statement per home)

## [2.4.83] — 2026-11-02
- F328-PlanTimeChecks: plans checked by scripts, not a written rule — plan-check.js (raw test commands and complete-run requests in an Accept, a new file named before any step creates it, a search Accept's plan-time result missing or no longer matching when re-run) runs on every plan save and by hand before review; sweep.js lists every file that repeats or tests an old phrase; the critic re-runs the check
  - agent instruction/behavior change
  - shipped command changed
  - hook behavior/enforcement change
  - skill change (create-implementation-plan)
  - skill change (edit-shipped-plugin-skill)
  - estate raise: plugins/nexus/agents/architect.md 238636→238892 B — F328-PlanTimeChecks: the plan check (run, paste, critic re-run) and the plan-time result note replace the cut written rule; sweep pointer replaces hand-sweep prose
  - estate raise: plugins/nexus/agents/critic.md 35146→35614 B — F328-PlanTimeChecks: the plan check (run, paste, critic re-run) and the plan-time result note replace the cut written rule; sweep pointer replaces hand-sweep prose
  - estate raise: plugins/nexus/skills/create-implementation-plan/SKILL.md 42226→42901 B — F328-PlanTimeChecks: the plan check (run, paste, critic re-run) and the plan-time result note replace the cut written rule; sweep pointer replaces hand-sweep prose
  - estate raise: plugins/nexus/skills/create-implementation-plan/references/plan-template.md 19047→19463 B — F328-PlanTimeChecks: the plan check (run, paste, critic re-run) and the plan-time result note replace the cut written rule; sweep pointer replaces hand-sweep prose

## [2.4.82] — 2026-11-01
- F331-ReviewFixRounds: a fix covers its whole class — every fix-round record names its search for the same flaw elsewhere (Class checked), a new SubagentStop check (fix-record-gate.js) sends a Fixes applied hand-back back once without it, and a re-review re-runs that search and the finding's own reproduction; a shipped mutation runner (mutation-run.js) works in a scratch copy and never writes the tree under review, counts a kill only on a node assertion failure, gives each mutant its own time limit, estimates the cost first and cleans up on every exit; the runner is refused on a developer seat; a reviewer writes only its own review files during a review (guard.js); failed-test records carry their cause code.
  - agent instruction/behavior change
  - shipped command changed
  - hook behavior/enforcement change
  - rule (on-demand tier — read on trigger)
  - skill change (implementation-format)
  - skill change (review-format)
  - skill change (tdd)
  - estate raise: plugins/nexus/agents/developer.md 50524→50803 B — F331-ReviewFixRounds: fix rounds name their same-flaw search (Class checked); re-review re-runs it and the reproduction; skills point to mutation-run.js; audit table names the hand-back check
  - estate raise: plugins/nexus/agents/reviewer.md 31913→32121 B — F331-ReviewFixRounds: fix rounds name their same-flaw search (Class checked); re-review re-runs it and the reproduction; skills point to mutation-run.js; audit table names the hand-back check
  - estate raise: plugins/nexus/rules/on-demand/agents-workflow.md 121090→121515 B — F331-ReviewFixRounds: fix rounds name their same-flaw search (Class checked); re-review re-runs it and the reproduction; skills point to mutation-run.js; audit table names the hand-back check
  - estate raise: plugins/nexus/skills/implementation-format/SKILL.md 16228→16714 B — F331-ReviewFixRounds: fix rounds name their same-flaw search (Class checked); re-review re-runs it and the reproduction; skills point to mutation-run.js; audit table names the hand-back check

## [2.4.81] — 2026-11-01
- F329: parallel sessions stop tripping over each other - the pipeline phase token is one file per session, `.claude/pipeline-state/{session id}`, read through `lib/round-token.js` at the session root by every hook (consuming repos git-ignore `.claude/pipeline-state/`; the old shared `.claude/.pipeline-state` is no longer read); the pipeline gate refuses `plan.md` only under `architect:analyze` and logs every refusal to `violations.log` (`rule: "pipeline-gate"`); `verify-run.js` says when a published worktree line sent it to another tree; new `foreign-commits.js` lists other sessions' commits since a plan's `**Base:**` at each phase boundary; the done check scopes the skill log by token and session; the worktree carry-over never overwrites and carries uncommitted `.claude` settings
  - agent instruction/behavior change
  - shipped command changed
  - hook behavior/enforcement change
  - rule (on-demand tier — read on trigger)
  - rule (spawn-time contract — injected at SubagentStart)
  - rule (always-on kernel — injected every session)
  - skill change (create-implementation-plan)
  - skill change (improve-skills)
  - estate raise: plugins/nexus/agents/architect.md 236866→238636 B — F329-ParallelSessionState: per-session phase token home, done-check session list, phase-boundary check of other sessions' commits, plan Base line, worktree carry-over no-overwrite and settings carry
  - estate raise: plugins/nexus/agents/developer.md 50474→50524 B — F329-ParallelSessionState: per-session phase token home, done-check session list, phase-boundary check of other sessions' commits, plan Base line, worktree carry-over no-overwrite and settings carry
  - estate raise: plugins/nexus/agents/team-lead.md 255224→259878 B — F329-ParallelSessionState: per-session phase token home, done-check session list, phase-boundary check of other sessions' commits, plan Base line, worktree carry-over no-overwrite and settings carry
  - estate raise: plugins/nexus/rules/on-demand/agents-workflow.md 120117→121090 B — F329-ParallelSessionState: per-session phase token home, done-check session list, phase-boundary check of other sessions' commits, plan Base line, worktree carry-over no-overwrite and settings carry
  - estate raise: plugins/nexus/rules/on-demand/codex-dispatch.md 29027→29217 B — F329-ParallelSessionState: per-session phase token home, done-check session list, phase-boundary check of other sessions' commits, plan Base line, worktree carry-over no-overwrite and settings carry
  - estate raise: plugins/nexus/skills/create-implementation-plan/references/plan-template.md 18617→19047 B — F329-ParallelSessionState: per-session phase token home, done-check session list, phase-boundary check of other sessions' commits, plan Base line, worktree carry-over no-overwrite and settings carry
  - estate raise: plugins/nexus/skills/improve-skills/references/skill-recipe.md 14293→14327 B — F329-ParallelSessionState: per-session phase token home, done-check session list, phase-boundary check of other sessions' commits, plan Base line, worktree carry-over no-overwrite and settings carry

## [2.4.80] — 2026-11-01
- A change or own question about only how the work is built (a mechanism, a check, a file, a tuning value) is the persona's own: a Read topic ending with a Technical change line, shown in the Read turn and never asked; what users get, scope, cost, time and approval stay the owner's questions
  - agent instruction/behavior change
  - shipped command changed
  - hook behavior/enforcement change
  - rule (on-demand tier — read on trigger)
  - estate raise: plugins/nexus/agents/architect.md 236234→236866 B — F330-OwnerQuestionChecks: a change only to how the work is built is the persona's own (Read topic, Technical change line)
  - estate raise: plugins/nexus/agents/po.md 78613→79164 B — F330-OwnerQuestionChecks: a change only to how the work is built is the persona's own (Read topic, Technical change line)
  - estate raise: plugins/nexus/rules/on-demand/research-before-asking.md 42218→43111 B — F330-OwnerQuestionChecks: a change only to how the work is built is the persona's own (Read topic, Technical change line)

## [2.4.79] — 2026-11-01
- PATCH bump.
  - rule (always-on prohibitions envelope — injected every session)
  - estate raise: plugins/nexus/rules/prohibitions/prohibitions.md 3496→3827 B — learner 2026-11-01: never discard uncommitted work you cannot show is yours, even when told to (R-2026-11-01-A1)

## [2.4.78] — 2026-11-01
- PATCH bump.
  - hook behavior/enforcement change
  - rule (always-on file-links envelope — injected in terminal sessions)
  - estate raise: plugins/nexus/rules/file-links/file-links.md 0→537 B — F326: file-links envelope (new rules/file-links/file-links.md) and its README section

## [2.4.77] — 2026-11-01
- PATCH bump.
  - agent instruction/behavior change
  - shipped command changed
  - estate raise: plugins/nexus/agents/po.md 78085→78613 B — F322: draw-mockup skill (nexus-pro) and the PO's and team lead's conditional mockup lines
  - estate raise: plugins/nexus/agents/team-lead.md 254933→255224 B — F322: draw-mockup skill (nexus-pro) and the PO's and team lead's conditional mockup lines

## [2.4.76] — 2026-10-31
- PATCH bump.
  - agent instruction/behavior change
  - shipped command changed
  - hook behavior/enforcement change
  - rule (on-demand tier — read on trigger)
  - estate raise: plugins/nexus/agents/architect.md 235588→236234 B — F319-RuleScopedMutationRecheck: the rule re-check — miner § Rule re-check, .NET one-mutant recipe, close item 10, the failed-group owner-away exception and the guardrail bullets
  - estate raise: plugins/nexus/agents/team-lead.md 252517→254933 B — F319-RuleScopedMutationRecheck: the rule re-check — miner § Rule re-check, .NET one-mutant recipe, close item 10, the failed-group owner-away exception and the guardrail bullets
  - estate raise: plugins/nexus/rules/on-demand/agents-workflow.md 119981→120117 B — F319-RuleScopedMutationRecheck: the rule re-check — miner § Rule re-check, .NET one-mutant recipe, close item 10, the failed-group owner-away exception and the guardrail bullets
  - estate raise: plugins/nexus/rules/on-demand/kb-maintenance.md 7861→8218 B — F319-RuleScopedMutationRecheck: the rule re-check — miner § Rule re-check, .NET one-mutant recipe, close item 10, the failed-group owner-away exception and the guardrail bullets

## [2.4.75] — 2026-10-31
- adhoc-UnsplitFullRunFailedList: a red full run of a whole command (a wrapper such as close-suite.mjs) names its failures in `failed` from its events when they were read whole and its `endLegs` statement explains the red exit, so the close can repair them by name
  - hook behavior/enforcement change

## [2.4.74] — 2026-10-30
- PATCH bump.
  - hook behavior/enforcement change
  - rule (on-demand tier — read on trigger)
  - estate raise: plugins/nexus/rules/on-demand/agents-workflow.md 119788→119981 B — F318-F282RunToolFixes: the miner's Tag-scan scope names docs/specs; the violations.log row in agents-workflow states the git watcher's every-change rule

## [2.4.73] — 2026-10-30
- F315: no tracker writes around the product lane; a spawned agent is one with an agent id
  - agent instruction/behavior change
  - shipped command changed
  - hook behavior/enforcement change
  - estate raise: plugins/nexus/agents/po.md 77790→78085 B — F315: tracker-write rule in po/team-lead, publish-tickets earlier-yes rule, tracker writes.json contract, setup old-lane sub-step
  - estate raise: plugins/nexus/agents/team-lead.md 252193→252517 B — F315: tracker-write rule in po/team-lead, publish-tickets earlier-yes rule, tracker writes.json contract, setup old-lane sub-step

## [2.4.72] — 2026-10-29
- PATCH bump.
  - agent instruction/behavior change
  - shipped command changed
  - hook behavior/enforcement change
  - rule (on-demand tier — read on trigger)
  - rule (always-on prohibitions envelope — injected every session)
  - estate raise: plugins/nexus/agents/architect.md 235434→235588 B — BUG-17: per-session approval stamp — the always-on line names the new address
  - estate raise: plugins/nexus/agents/solo.md 35696→35880 B — BUG-17: per-session approval stamp — the always-on line names the new address
  - estate raise: plugins/nexus/agents/team-lead.md 252039→252193 B — BUG-17: per-session approval stamp — the always-on line names the new address
  - estate raise: plugins/nexus/rules/on-demand/agents-workflow.md 119711→119788 B — BUG-17: per-session approval stamp — the always-on line names the new address
  - estate raise: plugins/nexus/rules/prohibitions/prohibitions.md 3469→3496 B — BUG-17: per-session approval stamp — the always-on line names the new address

## [2.4.71] — 2026-10-29
- One full test run per feature, at close after main is merged in; tied tests at handover; a passing run on the same content closes any feature
  - agent instruction/behavior change
  - shipped command changed
  - hook behavior/enforcement change
  - rule (on-demand tier — read on trigger)
  - skill change (implementation-format)
  - skill change (release-plugin)
  - skill change (review-format)
  - skill change (summary-format)
  - estate raise: plugins/nexus/agents/architect.md 234404→235434 B — F313: tied handover run, one complete run at close after the merge-in, BUG-79; F313 fix round 1: catch-up list from the complete run's commit, scoped commit only before a merge-in, release base read after the merge-in, release-plugin --base documented; F313 fix round 2: the close's own changes take a tied run with no commit or merge-in, the catch-up is for the default branch moving
  - estate raise: plugins/nexus/agents/reviewer.md 31426→31913 B — F313: tied handover run, one complete run at close after the merge-in, BUG-79; F313 fix round 1: catch-up list from the complete run's commit, scoped commit only before a merge-in, release base read after the merge-in, release-plugin --base documented; F313 fix round 2: the close's own changes take a tied run with no commit or merge-in, the catch-up is for the default branch moving
  - estate raise: plugins/nexus/agents/solo.md 35538→35696 B — F313: tied handover run, one complete run at close after the merge-in, BUG-79; F313 fix round 1: catch-up list from the complete run's commit, scoped commit only before a merge-in, release base read after the merge-in, release-plugin --base documented; F313 fix round 2: the close's own changes take a tied run with no commit or merge-in, the catch-up is for the default branch moving
  - estate raise: plugins/nexus/agents/team-lead.md 244153→252039 B — F313: tied handover run, one complete run at close after the merge-in, BUG-79; F313 fix round 1: catch-up list from the complete run's commit, scoped commit only before a merge-in, release base read after the merge-in, release-plugin --base documented; F313 fix round 2: the close's own changes take a tied run with no commit or merge-in, the catch-up is for the default branch moving
  - estate raise: plugins/nexus/rules/on-demand/agents-workflow.md 119542→119711 B — F313: tied handover run, one complete run at close after the merge-in, BUG-79; F313 fix round 1: catch-up list from the complete run's commit, scoped commit only before a merge-in, release base read after the merge-in, release-plugin --base documented; F313 fix round 2: the close's own changes take a tied run with no commit or merge-in, the catch-up is for the default branch moving
  - estate raise: plugins/nexus/rules/on-demand/codex-dispatch.md 29023→29027 B — F313: tied handover run, one complete run at close after the merge-in, BUG-79; F313 fix round 1: catch-up list from the complete run's commit, scoped commit only before a merge-in, release base read after the merge-in, release-plugin --base documented; F313 fix round 2: the close's own changes take a tied run with no commit or merge-in, the catch-up is for the default branch moving
  - estate raise: plugins/nexus/skills/implementation-format/SKILL.md 16107→16228 B — F313: tied handover run, one complete run at close after the merge-in, BUG-79; F313 fix round 1: catch-up list from the complete run's commit, scoped commit only before a merge-in, release base read after the merge-in, release-plugin --base documented; F313 fix round 2: the close's own changes take a tied run with no commit or merge-in, the catch-up is for the default branch moving
  - estate raise: plugins/nexus/skills/release-plugin/SKILL.md 10847→11658 B — F313: tied handover run, one complete run at close after the merge-in, BUG-79; F313 fix round 1: catch-up list from the complete run's commit, scoped commit only before a merge-in, release base read after the merge-in, release-plugin --base documented; F313 fix round 2: the close's own changes take a tied run with no commit or merge-in, the catch-up is for the default branch moving
  - estate raise: plugins/nexus/skills/review-format/SKILL.md 30919→31106 B — F313: tied handover run, one complete run at close after the merge-in, BUG-79; F313 fix round 1: catch-up list from the complete run's commit, scoped commit only before a merge-in, release base read after the merge-in, release-plugin --base documented; F313 fix round 2: the close's own changes take a tied run with no commit or merge-in, the catch-up is for the default branch moving
  - estate raise: plugins/nexus/skills/summary-format/SKILL.md 11380→11822 B — F313: tied handover run, one complete run at close after the merge-in, BUG-79; F313 fix round 1: catch-up list from the complete run's commit, scoped commit only before a merge-in, release base read after the merge-in, release-plugin --base documented; F313 fix round 2: the close's own changes take a tied run with no commit or merge-in, the catch-up is for the default branch moving

## [2.4.70] — 2026-10-29
- PATCH bump.
  - agent instruction/behavior change
  - shipped command changed
  - hook behavior/enforcement change
  - rule (on-demand tier — read on trigger)
  - estate raise: plugins/nexus/agents/architect.md 234326→234404 B — adhoc-CodexFailReason: a failed job names its cause
  - estate raise: plugins/nexus/agents/learner.md 61879→61957 B — adhoc-CodexFailReason: a failed job names its cause
  - estate raise: plugins/nexus/agents/po.md 77712→77790 B — adhoc-CodexFailReason: a failed job names its cause
  - estate raise: plugins/nexus/agents/team-lead.md 244075→244153 B — adhoc-CodexFailReason: a failed job names its cause
  - estate raise: plugins/nexus/rules/on-demand/codex-dispatch.md 28945→29023 B — adhoc-CodexFailReason: a failed job names its cause

## [2.4.69] — 2026-10-29
- PATCH bump.
  - hook behavior/enforcement change
  - skill change (diagnose)
  - skill change (edit-shipped-plugin-skill)
  - skill change (tdd)
  - estate raise: plugins/nexus/skills/edit-shipped-plugin-skill/SKILL.md 15713→15886 B — adhoc-TddStepRunFix: skills point at the step test rule

## [2.4.68] — 2026-10-28
- F310-StepTestCap: a developer step makes at most two test runs, held by the hooks. The first runs the step's changed test files (the build they need included) within 2 minutes; only a real red is fixed, then a second run of the failed tests and any test file the fix changed, within 1 minute; a timeout or a cut is recorded, never fixed or re-run; every problem is written as a `Test problem:` line for the complete run at the end. The rule lives in one place, `developer.md` § The step test rule; the test-first and debugging skills, the plan skill, the coordinators and the shared rules point to it. The test-entry gate refuses every other developer test or build command, a declared-role suite script, a background step run, and a test command hidden in a script file (every gated seat); the verify gate runs nothing at a developer's stops; the labeller runs no two-leg check on a step run; a step run counts as close evidence only for the tests it ran. Every gear. Source: feedback from a consuming repo `nexus-2.4.66-2026-10-28-test-runs-per-step` (F257: a step ran up to 29 test runs)
  - agent instruction/behavior change (developer, solo, team lead, architect)
  - hook behavior/enforcement change
  - rule (on-demand tier — read on trigger)
  - skill change (create-implementation-plan)
  - skill change (declare-verify-roles)
  - skill change (diagnose)
  - skill change (implementation-format)
  - skill change (tdd)

## [2.4.67] — 2026-10-28
- adhoc-SalvageConfigDir: the salvage script finds a stranded subagent's transcript under any Claude profile. It searches the running session's own config folder (`CLAUDE_CONFIG_DIR`, else `~/.claude`) and the session's temp folder, skips files with no assistant text, and prefers the `subagents/agent-{id}.jsonl` transcript over the `tasks/{id}.output` pointer. The not-found message, the session-start salvage line and the team lead's recovery order now name the transcript folder, never the spawn result's `output_file`, which is routinely empty. Feedback `nexus-2.4.66-2026-10-28-salvage-ignores-claude-config-dir` (a consuming repo).
  - agent instruction/behavior change
  - shipped command changed
  - hook behavior/enforcement change
  - estate raise: plugins/nexus/agents/team-lead.md 244220→244403 B — adhoc-SalvageConfigDir: team-lead Relay Contract salvage step names the transcript folder, not the empty output_file

## [2.4.66] — 2026-10-27
- F309-QuestionStyleFlag, default reversed on the owner's word: `features.nexusQuestionStyle` now ships **off**, like every other feature switch. A repo gets the Nexus question shape, and the question gate's shape checks, only where it sets the switch to `true`; elsewhere agents ask in Claude Code's own style, with the recommended option first and its confidence, the owner-away hold and a gear's answers kept. A repo that relied on the shape checks sets the switch to `true`
  - hook behavior/enforcement change
  - rule (on-demand tier — read on trigger)
  - estate raise: plugins/nexus/rules/on-demand/research-before-asking.md 42215→42218 B — F309-QuestionStyleFlag: the question-style switch ships off — the Nexus question shape applies only where nexusQuestionStyle is true

## [2.4.65] — 2026-10-27
- F309-QuestionStyleFlag: the Nexus question style is now a per-repo switch, `features.nexusQuestionStyle`, on by default. A repo that sets it to `false` gets Claude Code's own question style — the question-shaping rules and the shape checks of the question gate are off — while questions are still held when the owner is away, a gear still answers its questions, and the recommended option still leads with its confidence. Listed in the README's feature switches, the one switch that ships on
  - hook behavior/enforcement change
  - rule (on-demand tier — read on trigger)
  - estate raise: plugins/nexus/rules/on-demand/research-before-asking.md 41608→42215 B — F309-QuestionStyleFlag: a per-repo switch, nexusQuestionStyle, turns the Nexus question shape off for Claude Code's own style

## [2.4.64] — 2026-10-27
- F308-ReadKnownSources: a known source is read where it lives, quietly — before any agent explains or decides from a design, document, picture or knowledge-base page the repo or the user names, it opens the copy on disk, or the original in its tool (Figma, Google Docs or similar), checking its tools at that moment; a summary is not the source; nothing about sources reaches the screen except one short sentence when a source cannot be opened, or one short warning when two compete — never a question; before calling something a mock or not built, the knowledge base is checked. The rule lives in `kb-navigation.md` § Known sources and reaches every agent: one line in the always-on rules (paid for by four wording trims, the kernel budget unchanged) and one line in each start-of-spawn message — the pipeline-agent message now carries this one rule alone, an exception named in the hook header, its test and the README
  - rule (always-on kernel, on-demand rule, spawn-time contract — injected at SubagentStart)

## [2.4.63] — 2026-10-26
- F303: new bug folders are named `B{N}-{Name}` (a legacy `BUG-{N}-{name}` folder stays valid, never renamed; the next bug takes the number after the highest of either form; the close's carry-over bug row is `B{N}-CarryOver`), and the owner-question check flags a bug slug written with its name; a feature's spec and rule list are read through the new `sdd-read.js` — from `definition/`, a local `sdd/` folder, or a pinned specification repository at a pushed commit — by the architect's planning gates, the critic, the team lead's critic spawns and the Codex done-check brief; a rule list mined from a local `sdd/` spec is written beside it; the `Plan:` line goes only in a development spec
  - agent instruction/behavior change
  - shipped command changed
  - hook behavior/enforcement change
  - rule (on-demand tier — read on trigger)
  - rule (always-on kernel — injected every session)
  - skill change (create-feature-spec)
  - skill change (create-implementation-plan)

## [2.4.62] — 2026-10-26
- F307: the architect scores every developer-built step on a Fibonacci scale (1, 2, 3, 5, 8, 13, 21) in one sweep after the plan review, the cuts and the departures, written as `Effort points:` on the step; a step scored 21 that touches over about 100 files is split by area, each half ending green; the team lead starts a fresh developer at a step hand-back when the current size plus the next step's points times the feature's rate reaches the size limit (rate = growth over counted steps ÷ their points, 15k per point to start, no margin); the measured limit stays the first test for every step
  - agent instruction/behavior change
  - skill change
  - shipped command changed
  - estate raise: plugins/nexus/agents/architect.md 232460→233225 B — F307-StepEffortScores: effort scores, the sweep and the handover rule
  - estate raise: plugins/nexus/agents/team-lead.md 241618→243266 B — F307-StepEffortScores: effort scores, the sweep and the handover rule
  - estate raise: plugins/nexus/skills/create-implementation-plan/SKILL.md 39497→41612 B — F307-StepEffortScores: effort scores, the sweep and the handover rule
  - estate raise: plugins/nexus/skills/create-implementation-plan/references/plan-template.md 18293→18445 B — F307-StepEffortScores: effort scores, the sweep and the handover rule

## [2.4.61] — 2026-10-26
- F304: a plan step that moves, creates or deletes files gives the developer searches that also see files not yet committed, and never stages files to make a search see them; a step that waits on a long machine run says what runs and roughly how long (`Long runs:`, in both plan formats)
  - skill change
  - estate raise: plugins/nexus/skills/create-implementation-plan/SKILL.md 38907→39497 B — F304-PlanStepSizing: uncommitted-files search rule and the long-run line in the planning skill and its template
  - estate raise: plugins/nexus/skills/create-implementation-plan/references/plan-template.md 18129→18293 B — F304-PlanStepSizing: uncommitted-files search rule and the long-run line in the planning skill and its template

## [2.4.60] — 2026-10-26
- Every bug row a role adds to the backlog carries two fields: `Cause:` (the feature whose change introduced the defect, or unknown / outside) and `Found:` (where it was seen); the finding feature goes in Cause only when its own change caused the defect
  - agent instruction/behavior change
  - shipped command changed
  - rule (on-demand tier — read on trigger)
  - estate raise: plugins/nexus/agents/architect.md 232374→232460 B — adhoc-BugRowCauseFound: bug rows carry Cause and Found fields
  - estate raise: plugins/nexus/agents/team-lead.md 241371→241618 B — adhoc-BugRowCauseFound: bug rows carry Cause and Found fields
  - estate raise: plugins/nexus/rules/on-demand/agents-workflow.md 117356→117956 B — adhoc-BugRowCauseFound: bug rows carry Cause and Found fields

## [2.4.59] — 2026-10-26
- F292: every full run names each failed test and why, for .NET, vitest, Flutter and Node, even when cut; a .NET or Flutter timeout in a test the change did not touch no longer holds the close
  - agent instruction/behavior change
  - shipped command changed
  - hook behavior/enforcement change
  - rule (on-demand tier — read on trigger)
  - estate raise: plugins/nexus/agents/architect.md 232301→232374 B — F292-DotnetFlutterTimeouts fix round 1: the handover ladder's 'bar the unchanged re-run above' names no stack, and the cut-run clause names the record field holding the named failures
  - estate raise: plugins/nexus/agents/team-lead.md 241293→241371 B — F292-DotnetFlutterTimeouts fix round 1: the handover ladder's 'bar the unchanged re-run above' names no stack, and the cut-run clause names the record field holding the named failures
  - estate raise: plugins/nexus/rules/on-demand/agents-workflow.md 117317→117356 B — F292-DotnetFlutterTimeouts fix round 1: the handover ladder's 'bar the unchanged re-run above' names no stack, and the cut-run clause names the record field holding the named failures

## [2.4.58] — 2026-10-25
- F301: the plan skill's "never adapt" ban (step 5 and the template's `Never "Adapt"` rule) no longer flags a line a mapped skill itself asks the step to carry, and the critic's plan review flags a step that maps a skill whose description names such a line and leaves it out. Both are generic and name no paid part; nexus-pro 0.1.27's `adapt-suite-methods` skill is the first to use them.
- PATCH bump.
  - agent instruction/behavior change
  - shipped command changed
  - skill change (create-implementation-plan)
  - estate raise: plugins/nexus/agents/critic.md 34703→34900 B — F301-AdaptedFromLine: adapt-suite-methods skill (nexus-pro), the plan skill's exemption clause, the critic's missing-line check
  - estate raise: plugins/nexus/skills/create-implementation-plan/SKILL.md 38750→38907 B — F301-AdaptedFromLine: adapt-suite-methods skill (nexus-pro), the plan skill's exemption clause, the critic's missing-line check
  - estate raise: plugins/nexus/skills/create-implementation-plan/references/plan-template.md 17972→18129 B — F301-AdaptedFromLine: adapt-suite-methods skill (nexus-pro), the plan skill's exemption clause, the critic's missing-line check

## [2.4.57] — 2026-10-25
- F298: share code as far as it naturally divides, never by force — a new `## Share by fit` section in the engineering-discipline rule (a shared part that needs a per-caller flag, type switch or mode to serve its callers is forced; warn before such a share, never rewrite or comply silently), its trigger now naming designs that share, merge or generalize code, and a matching plan-review check in the critic.
- PATCH bump.
  - agent instruction/behavior change
  - shipped command changed
  - rule (on-demand tier — read on trigger)
  - estate raise: plugins/nexus/agents/critic.md 34403→34703 B — F298-ShareByFit: share-by-fit rule (engineering-discipline) and its critic pointer
  - estate raise: plugins/nexus/rules/on-demand/engineering-discipline.md 3876→4649 B — F298-ShareByFit: share-by-fit rule (engineering-discipline) and its critic pointer

## [2.4.56] — 2026-10-25
- F297: a commit made by an installed plugin's own save script counts as the user's act (each push still asked), the architect may write a spec's optional technical part, and the safety check allows folders added to the session
  - agent instruction/behavior change
  - shipped command changed
  - hook behavior/enforcement change
  - rule (on-demand tier — read on trigger)
  - skill change (create-feature-spec)
  - estate raise: plugins/nexus/agents/architect.md 231307→231977 B — F297 step 2: plugin save exception, architect technical part, voice-check skip
  - estate raise: plugins/nexus/agents/po.md 77394→77650 B — F297 step 2: plugin save exception, architect technical part, voice-check skip
  - estate raise: plugins/nexus/rules/on-demand/agents-workflow.md 116260→116949 B — F297 step 2: plugin save exception, architect technical part, voice-check skip
  - estate raise: plugins/nexus/skills/create-feature-spec/SKILL.md 7789→8147 B — F297 step 2: plugin save exception, architect technical part, voice-check skip
  - estate raise: plugins/nexus/skills/create-feature-spec/workflows/Template.md 8190→8516 B — F297 step 2: plugin save exception, architect technical part, voice-check skip

## [2.4.55] — 2026-10-24
- PATCH bump.
  - agent instruction/behavior change
  - shipped command changed
  - rule (on-demand tier — read on trigger)
  - skill change (create-architecture-doc)
  - estate raise: plugins/nexus/agents/architect.md 231100→231307 B — F295 fix round 1: the flow-atlas switch restored in the reading-order rule, the architect's planning-time digest read restored, and the map pointers inherit the switch
  - estate raise: plugins/nexus/rules/on-demand/kb-navigation.md 3388→3467 B — F295 fix round 1: the flow-atlas switch restored in the reading-order rule, the architect's planning-time digest read restored, and the map pointers inherit the switch
  - estate raise: plugins/nexus/skills/create-architecture-doc/SKILL.md 3986→4036 B — F295 fix round 1: the flow-atlas switch restored in the reading-order rule, the architect's planning-time digest read restored, and the map pointers inherit the switch

## [2.4.54] — 2026-10-24
- PATCH bump.
  - F295: the reading order is now code first, replacing the read-the-maps-first ladder. Agents find the place by
    searching the code, take the answer from the code, and read the KB, digest or registry afterwards for the why; a
    map (code graph, flow atlas, KB index) is used only when the search finds nothing, and only for a location.
  - Affected: architect, developer, solo, reviewer, `kb-navigation`, `kb-maintenance` and `create-architecture-doc`.
    The light plan no longer lets a registry row or code map stand in for reading the code.
  - Measured in the session-accuracy study (2026-10-24): maps-first never beat code search, in empty or busy sessions.
  - agent instruction/behavior change
  - shipped command changed
  - rule (on-demand tier — read on trigger)
  - skill change (create-architecture-doc)
  - estate raise: plugins/nexus/agents/reviewer.md 31353→31423 B — F295-TrimSessionStartLoad: code-first reading order replaces read-maps-first steps (reviewer and kb-maintenance read the registry after the code)
  - estate raise: plugins/nexus/rules/on-demand/kb-maintenance.md 7816→7861 B — F295-TrimSessionStartLoad: code-first reading order replaces read-maps-first steps (reviewer and kb-maintenance read the registry after the code)

## [2.4.53] — 2026-10-23
- PATCH bump.
  - F47-FlowAtlas: the navigation ladder gains a rung — agents read `docs/flow-atlas/` after the structural graph and before the KB — which classes run for an entry point — only where it exists and the repo's `.claude/nexus-agents.json` sets `features.flowAtlas` to `true` (off by default; README's feature switches); the five ladders (architect, developer, solo, create-architecture-doc, kb-navigation) now count five rungs.

## [2.4.52] — 2026-10-23
- Fail-fast tests, the late close (F265): the fixes its code review found after the merge. A cancelled test counts as a timeout only under a timed-out ancestor; a wrapper's red reads timeout-only only from its own `endLegs` statement, made by the one-stage `node {script}` process the runner started (now run with no shell) with no exit listener left to run; the child-call preload acts only in a real test worker, never in a fork that copied its options, and tracks promisified children; the fast and slow legs run at the same time on a split concurrency cap, every running leg tracked and ended on an interrupt; .NET and Flutter step closes time the change's own test files; `label-tests.js` runs a labelled file's two legs apart once and keeps a failed check, and a failed check takes away label coverage at close; declared reporters are kept; the ladder prose in the solo, the developer and `implementation-format` matches the rule of re-running failed tests by name. A complete run red only on timed-out tests can be cleared by running each touched timed-out test file green by name. Two HIGH edge cases closed with on the owner's ruling (BUG-81) and five MEDIUMs carried over (BUG-80)
  - agent instruction/behavior change
  - shipped command changed
  - hook behavior/enforcement change
  - skill change (declare-verify-roles, implementation-format)

## [2.4.51] — 2026-10-23
- PATCH bump.
  - skill change (questions-format)
  - estate raise: plugins/nexus/skills/questions-format/references/standard-questions.md 33949→34137 B — adhoc-DeviationsTitle: the plan departures ask is titled Deviations

## [2.4.50] — 2026-10-23
- PATCH bump.
  - F291-DotnetTestSelection: every test runner sits behind one runner contract and loader (`lib/test-runners.js`); JavaScript stays built in, .NET and Flutter load from their plugins; a missing runner falls back to the whole declared unit with a `runner_missing` reason.
  - hook behavior/enforcement change: a named or tied .NET run reuses the last build while nothing changed (a tree-local build ledger, conservative under concurrent builds); step-close slow labels only in the step's own files; `test-time.js` prints the feature's total test and build time.
  - skill change (summary-format): the `**Tests and builds:**` line.
  - skill change (declare-verify-roles): a .NET or Flutter repo needs its language plugin.
  - estate raise: summary-format/SKILL.md 10674→11391 B, declare-verify-roles/SKILL.md 15022→15505 B — F291.

## [2.4.49] — 2026-10-22
- PATCH bump.
  - agent instruction/behavior change
  - shipped command changed
  - hook behavior/enforcement change
  - skill change (create-implementation-plan)
  - estate raise: plugins/nexus/agents/critic.md 34049→34403 B — F289-ScopeTraceRules: source markers, keep-or-drop routes and plan departures
  - estate raise: plugins/nexus/agents/po.md 77243→77394 B — F289-ScopeTraceRules: source markers, keep-or-drop routes and plan departures
  - estate raise: plugins/nexus/agents/team-lead.md 240824→240969 B — F289-ScopeTraceRules: source markers, keep-or-drop routes and plan departures
  - estate raise: plugins/nexus/skills/create-implementation-plan/SKILL.md 38642→38750 B — F289-ScopeTraceRules: source markers, keep-or-drop routes and plan departures

## [2.4.48] — 2026-10-22
- PATCH bump.
  - agent instruction/behavior change
  - shipped command changed
  - hook behavior/enforcement change
  - rule (always-on kernel — injected every session)
  - rule (on-demand tier — read on trigger)
  - skill change (create-implementation-plan)
  - skill change (lessons-format)
  - skill change (review-format)
  - estate raise: plugins/nexus/agents/architect.md 225816→228411 B — F288: exception pointers at flat rules
  - estate raise: plugins/nexus/agents/critic.md 31663→32166 B — F288: exception pointers at flat rules
  - estate raise: plugins/nexus/agents/developer.md 51703→52080 B — F288: exception pointers at flat rules
  - estate raise: plugins/nexus/agents/learner.md 61104→61546 B — F288: exception pointers at flat rules
  - estate raise: plugins/nexus/agents/po.md 73881→74187 B — F288: exception pointers at flat rules
  - estate raise: plugins/nexus/agents/reviewer.md 30866→31353 B — F288: exception pointers at flat rules
  - estate raise: plugins/nexus/agents/solo.md 34113→34461 B — F288: exception pointers at flat rules
  - estate raise: plugins/nexus/agents/team-lead.md 237381→238877 B — F288: exception pointers at flat rules
  - estate raise: plugins/nexus/rules/agent-invocation.md 704→762 B — F288: exception pointers at flat rules
  - estate raise: plugins/nexus/rules/on-demand/agents-workflow.md 114979→115719 B — F288: exception pointers at flat rules
  - estate raise: plugins/nexus/skills/create-implementation-plan/SKILL.md 37821→38406 B — F288: exception pointers at flat rules
  - estate raise: plugins/nexus/skills/lessons-format/SKILL.md 7141→7260 B — F288: exception pointers at flat rules
  - estate raise: plugins/nexus/skills/review-format/SKILL.md 30677→30919 B — F288: exception pointers at flat rules

## [2.4.47] — 2026-10-22
- F283-UnattendedAsAttended: an unattended run follows the attended rules, the owner's seat taken by one away answerer; every unattended clause that checked less is removed (self-review of specs and plans, close checks recorded as debt, the skipped test declaration, Sonnet-only research, dropped Fable readers, weaker panel seats, the skipped options panel); work touching shipped or production code calls for a critic in every run; the campaign end report shows each unit's spec and plan review; campaign mining needs nexus-miner 0.1.8 (--unattended).
  - rule (on-demand tier — read on trigger)
  - estate raise: plugins/nexus/rules/on-demand/agents-workflow.md 114950→114979 B — F283: one owner-away rule

## [2.4.46] — 2026-10-22
- F280-CampaignRun2Fixes: every decision a plan or a spec records carries a confidence — a confidence column in the plan's `## Decisions` row (full and light formats) and a `Confidence:` line in every `## Decisions and why` entry; an older row or entry reads as confidence missing.
- PATCH bump.
  - agent instruction/behavior change
  - shipped command changed
  - skill change (create-feature-spec)
  - skill change (create-implementation-plan)
  - estate raise: plugins/nexus/agents/architect.md 225371→225426 B — F280 step 5: every plan decision row and spec decision entry carries a confidence
  - estate raise: plugins/nexus/skills/create-feature-spec/workflows/Template.md 6488→6699 B — F280 step 5: every plan decision row and spec decision entry carries a confidence
  - estate raise: plugins/nexus/skills/create-implementation-plan/references/plan-template.md 16874→17077 B — F280 step 5: every plan decision row and spec decision entry carries a confidence

## [2.4.45] — 2026-10-21
- F279-CodexServerSweep: `codex-job.js` closes the Codex servers the Codex plugin forgot (pid file gone, not in its record) whenever no Codex job runs in their workspace — at every `start`, at every confirmed-ended `collect`, and across the machine with the new `sweep` command; the recorded server stays; anything the process list cannot show for certain keeps the server; every job (labelled or not) and every close is recorded in `.claude/audit/codex-jobs.jsonl`
  - hook behavior/enforcement change

## [2.4.44] — 2026-10-21
- F278-TeamLeadCompaction: a persona is recorded from the command that sets it (`/{plugin}:{agent}`, on the prompt, synchronously), not only from a later Write of `.claude/.current-agent`, so a session that wrote that file from the shell keeps its role through a compaction; the restore finds the role file in whichever installed plugin ships it, this checkout's install first; an entry lives while its transcript changes; an unattended session whose role file cannot be read stops with a continuation note instead of asking; a helper agent's re-read no longer sends a reminder into its parent session's context (it is still counted and logged)
  - hook behavior/enforcement change

## [2.4.43] — 2026-10-20
- F273-CampaignQuickFixes2: the source-tree hash (`lib/tree-hash.js`) skips `.claude/tmp/`, a session's scratch folder, so a scratch file never makes a passing complete-run record stale
  - hook behavior/enforcement change

## [2.4.42] — 2026-10-19
- F267-MiningStageModels: every mining job runs on a model and effort from one shipped table (Opus for writers, Codex for judges, a non-Fable fallback); campaign check shows seat models, the mining table and the fit to the weekly limit; the board shows a dated limit reading
  - agent instruction/behavior change
  - shipped command changed
  - hook behavior/enforcement change
  - rule (on-demand tier — read on trigger)
  - estate raise: plugins/nexus/agents/architect.md 225168→225371 B — F267-MiningStageModels: mining job table rules (family core § Mining job models), member judge rows, campaign check/board seat and weekly-limit lines
  - estate raise: plugins/nexus/agents/learner.md 61188→61391 B — F267-MiningStageModels: mining job table rules (family core § Mining job models), member judge rows, campaign check/board seat and weekly-limit lines
  - estate raise: plugins/nexus/agents/po.md 73965→74168 B — F267-MiningStageModels: mining job table rules (family core § Mining job models), member judge rows, campaign check/board seat and weekly-limit lines
  - estate raise: plugins/nexus/agents/team-lead.md 236790→236993 B — F267-MiningStageModels: mining job table rules (family core § Mining job models), member judge rows, campaign check/board seat and weekly-limit lines
  - estate raise: plugins/nexus/rules/on-demand/codex-dispatch.md 28576→28779 B — F267-MiningStageModels: mining job table rules (family core § Mining job models), member judge rows, campaign check/board seat and weekly-limit lines
  - estate raise: plugins/nexus/rules/on-demand/pipeline-guardrails.md 14234→14445 B — F267-MiningStageModels: mining job table rules (family core § Mining job models), member judge rows, campaign check/board seat and weekly-limit lines

## [2.4.41] — 2026-10-19
- F269-RerunFailuresAlone: a red complete run first re-runs each failed test file once, by name; a file that passes is flaky — listed in the summary, given one backlog row, and holding nothing up; only what fails again goes to a solo (a .NET project target re-runs the complete run once instead).
- PATCH bump.
  - agent instruction/behavior change
  - shipped command changed
  - rule (on-demand tier — read on trigger)
  - skill change (summary-format)
  - estate raise: plugins/nexus/agents/architect.md 222920→225168 B — F269-RerunFailuresAlone: a red complete run re-runs its failed tests by name once before a solo
  - estate raise: plugins/nexus/agents/team-lead.md 234225→236790 B — F269-RerunFailuresAlone: a red complete run re-runs its failed tests by name once before a solo
  - estate raise: plugins/nexus/rules/on-demand/agents-workflow.md 112054→113228 B — F269-RerunFailuresAlone: a red complete run re-runs its failed tests by name once before a solo
  - estate raise: plugins/nexus/skills/summary-format/SKILL.md 9893→10674 B — F269-RerunFailuresAlone: a red complete run re-runs its failed tests by name once before a solo

## [2.4.40] — 2026-10-19
- A repo that declares no complete test command (`roles.full`) is no longer forced to full checks (adhoc-NoFullSuiteLightClose, owner ruling 2026-10-19): the architect's lane pick, the gear's plan type, lowering to light, the plan-only entry and the catalogue's `build lane` and `plan only` entries drop that condition; the light close states an undeclared complete run is met — it rests on the green step runs, noted in `summary.md` — as the close gate already fails open there
  - agent instruction/behavior change
  - shipped command changed
  - skill change (questions-format)

## [2.4.39] — 2026-10-19
- Fail-fast tests (F265): every node test run gets a per-test stop — 3 s for a fast test, 30 s for one labelled slow (`testStop` in `.claude/verify.json`; the 3 s stop only where `slow.labelled: true`) — run as a fast leg and a slow leg, with a child-call preload that stops an untimed synchronous child call in the test worker; a timed-out test is recorded apart from a real failure (`timed_out`, `failed_tests`, `touched`), and one close rule (`lib/run-verdict.js`) lets a run whose only failures are timeouts in tests the change did not touch count as passing — those go to a solo after the closing commit; the step close times the step's tests and `label-tests.js` labels the ones over the slow line from the same run, the developer getting one speed-up try before a slow label with a reason; .NET and Flutter tests are timed and labelled at the step close too. The handover ladder re-runs only the failed tests by name, never the suite unchanged, at most 3 fix attempts, and the close reads that by-name evidence at every close, not only under the "once beside the reviewers" gear. Merged on the owner's word before its code review and done check (both owed)
  - agent instruction/behavior change
  - shipped command changed
  - hook behavior/enforcement change
  - rule (on-demand tier — read on trigger)
  - skill change (declare-verify-roles, implementation-format, summary-format, tdd)

## [2.4.38] — 2026-10-18
- Skills per step (F264), behind the new `features.skillsPerStep` switch (off unless `true`): the architect writes `**Skills per step:** on` in the plan header and names every pattern skill each step's actions touch, several per step in both plan formats; the plan critic checks each step's changed files against the skills it names; the code reviewer, as primary or second reader, checks each step's code against those skills; on the light lane the line also spawns the second code reader when no step is risky; the developer opens and the done check scores each named skill. Off, every role reads a plan as before (ADR-158)
  - agent instruction/behavior change
  - shipped command changed
  - skill change (create-implementation-plan, summary-format)
  - estate raise: plugins/nexus/agents/architect.md 219767→221533 B — F264-SkillsPerStep: skills per step behind features.skillsPerStep
  - estate raise: plugins/nexus/agents/critic.md 31180→31663 B — F264-SkillsPerStep: skills per step behind features.skillsPerStep
  - estate raise: plugins/nexus/agents/developer.md 50829→50927 B — F264-SkillsPerStep: skills per step behind features.skillsPerStep
  - estate raise: plugins/nexus/agents/reviewer.md 29840→30389 B — F264-SkillsPerStep: skills per step behind features.skillsPerStep
  - estate raise: plugins/nexus/skills/create-implementation-plan/SKILL.md 36420→37821 B — F264-SkillsPerStep: skills per step behind features.skillsPerStep
  - estate raise: plugins/nexus/skills/create-implementation-plan/references/plan-template.md 15490→16874 B — F264-SkillsPerStep: skills per step behind features.skillsPerStep
  - estate raise: plugins/nexus/skills/summary-format/SKILL.md 8229→8419 B — F264-SkillsPerStep: skills per step behind features.skillsPerStep

## [2.4.37] — 2026-10-18
- Verdicts in prose (F263): the interview opens with a new rule — a request for your judgement on a source (is it valid, worth building, who should build it) is answered first in prose, a verdict per item with no table, title lines, progress line or question box; the walk starts when the owner asks to shape, plan or build, each undisputed verdict standing as that fix's critique; the "No move forward" bullet binds the walk; the owner-question contract treats a choice asked in prose while shaping as a discussion turn; the architect's and PO's interview paragraphs point at it
  - agent instruction/behavior change
  - shipped command changed
  - rule (on-demand tier — read on trigger)
  - estate raise: plugins/nexus/agents/architect.md 219378→219767 B — F263: a request for judgement on a source is answered in prose first; brainstorm idea rounds laid out in prose (example, gain, cost) and picked by reply
  - estate raise: plugins/nexus/agents/po.md 73576→73965 B — F263: a request for judgement on a source is answered in prose first; brainstorm idea rounds laid out in prose (example, gain, cost) and picked by reply
  - estate raise: plugins/nexus/rules/on-demand/research-before-asking.md 39669→41608 B — F263: a request for judgement on a source is answered in prose first; brainstorm idea rounds laid out in prose (example, gain, cost) and picked by reply

## [2.4.36] — 2026-10-18
- PATCH bump.
  - agent instruction/behavior change
  - shipped command changed
  - skill change (create-implementation-plan)
  - skill change (questions-format)
  - estate raise: plugins/nexus/agents/architect.md 213983→219378 B — F233-PlanCutCandidates: cut candidates behind the features.planCutCandidates switch - marking, reader verdicts, the keep-or-defer questions
  - estate raise: plugins/nexus/agents/critic.md 30402→31180 B — F233-PlanCutCandidates: cut candidates behind the features.planCutCandidates switch - marking, reader verdicts, the keep-or-defer questions
  - estate raise: plugins/nexus/skills/create-implementation-plan/SKILL.md 36234→36420 B — F233-PlanCutCandidates: cut candidates behind the features.planCutCandidates switch - marking, reader verdicts, the keep-or-defer questions
  - estate raise: plugins/nexus/skills/create-implementation-plan/references/plan-template.md 13940→15490 B — F233-PlanCutCandidates: cut candidates behind the features.planCutCandidates switch - marking, reader verdicts, the keep-or-defer questions
  - estate raise: plugins/nexus/skills/questions-format/references/standard-questions.md 28412→30283 B — F233-PlanCutCandidates: cut candidates behind the features.planCutCandidates switch - marking, reader verdicts, the keep-or-defer questions

## [2.4.35] — 2026-10-18
- Pipeline gears (F258): a repo picks a gear — `fast`, `normal`, `quality` or `off` — with `/nexus:gear`, and the pipeline stops asking the process questions it answers (plan type, review mode, reader pair, build lane); `off` keeps every question, and a repo with no gear set behaves exactly as before. A gear also sets the fix rounds and their bar, the checker and Codex effort, the readers (`quality` adds Fable as a third reader), the test runs (`fast` runs only the tests tied to each step's change and the complete run once beside the reviewers) and the close's evidence; the team lead can run the light path under a gear. Shipped gears are fixed; `next {gear}` switches the next feature only. Known gap BUG-60: under `fast`, a red complete run whose declared command hides a wrapper behind an unquoted glob can close over a stage that never ran (ADR-156; ledger R-2026-10-18-F258A1-A6)
  - agent instruction/behavior change
  - shipped command changed
  - hook behavior/enforcement change
  - rule (on-demand tier — read on trigger)
  - skill change (critic-calibration)
  - estate raise: plugins/nexus/agents/architect.md 213518→213983 B — F258-PipelineGears fix round 1: a gear pair below the repo's per-agent checker entry, the slug on every fast call, the close's repair rule
  - estate raise: plugins/nexus/agents/developer.md 50637→50829 B — F258-PipelineGears fix round 1: a gear pair below the repo's per-agent checker entry, the slug on every fast call, the close's repair rule
  - estate raise: plugins/nexus/agents/learner.md 61020→61188 B — F258-PipelineGears fix round 1: a gear pair below the repo's per-agent checker entry, the slug on every fast call, the close's repair rule
  - estate raise: plugins/nexus/agents/po.md 73408→73576 B — F258-PipelineGears fix round 1: a gear pair below the repo's per-agent checker entry, the slug on every fast call, the close's repair rule
  - estate raise: plugins/nexus/agents/team-lead.md 231153→231618 B — F258-PipelineGears fix round 1: a gear pair below the repo's per-agent checker entry, the slug on every fast call, the close's repair rule
  - estate raise: plugins/nexus/rules/on-demand/agents-workflow.md 111127→111424 B — F258-PipelineGears fix round 1: a gear pair below the repo's per-agent checker entry, the slug on every fast call, the close's repair rule

## [2.4.34] — 2026-10-17
- adhoc-CodeReviewSkillInvocable: the architect and developer instructions no longer say an agent cannot invoke Claude Code's built-in `/code-review` skill — it starts from the main session and from a spawned helper (measured on Claude Code 2.1.301). It is still never the first-round review's required mechanism; `/deep-research` and `/review` stay listed as user-invocable only.
  - agent instruction/behavior change
  - shipped command changed

## [2.4.33] — 2026-10-17
- F257-SuiteTimeWatch: a complete test run knows its usual time and waits its turn. `verify-run.js` takes the median of the last 10 passing complete runs of the same command (at least 5) as the usual time, writes one warning line while a run passes 1.5× it, and puts `usual_ms` and `slow` on the record; a slow run is never stopped. Complete runs now queue across every repo on the machine: at most `NEXUS_COMPLETE_RUNS_AT_ONCE` at once (default 2, 0 turns it off), each holding its own claim file under `~/.nexus/run-slots` with a heartbeat; a further run waits (`waited_ms`, `others` on its record), a dead claim is skipped and swept a day after it expires, a run started inside another complete run takes no turn, and a broken queue never blocks a run (`slot: "unavailable"`). The team lead's close names a slow run's ratio in its report.
  - agent instruction/behavior change
  - shipped command changed
  - hook behavior/enforcement change
  - estate raise: plugins/nexus/agents/team-lead.md 221150→221365 B — F257-SuiteTimeWatch: the close names a slow complete run (team-lead.md Close Gate item 5)

## [2.4.32] — 2026-10-17
- Brainstorm one click (F255): every interview turn with the owner takes one topic and ends in one question box — a four-column topic table (Decide topics, then Read topics), a title line naming each topic's type, one Read turn for everything that asks nothing (skipped when there is none), one closing turn holding the process questions (name, review mode, plan type, Options Panel offer — at most three), and a `Step {n} of {total}` line; the question check accepts several leading recommended options in a multi-select; the end-of-turn critique check reads interview turns only and refuses a Read topic that declares a change
  - agent instruction/behavior change
  - shipped command changed
  - hook behavior/enforcement change
  - rule (on-demand tier — read on trigger)
  - skill change (questions-format)
  - estate raise: plugins/nexus/agents/architect.md 205178→205331 B — F255 one topic per turn
  - estate raise: plugins/nexus/rules/on-demand/research-before-asking.md 39134→39669 B — F255 one topic per turn
  - estate raise: plugins/nexus/skills/questions-format/references/standard-questions.md 27085→27285 B — F255 one topic per turn

## [2.4.31] — 2026-10-17
- The full test run stops at 10 minutes by default, instead of 30; a repo sets its own limit with fullLimitSeconds in .claude/verify.json, and a run cut at its limit names that setting (owner, 2026-10-17)
  - hook behavior/enforcement change
  - skill change (declare-verify-roles)
  - estate raise: plugins/nexus/skills/declare-verify-roles/SKILL.md 10755→11560 B — adhoc-FullSuiteLimitSetting: the full test run's limit becomes a repo setting, default 10 minutes (owner, 2026-10-17)

## [2.4.30] — 2026-10-17
- Unattended panels and brainstorms (F252): in a run the owner has left, the PO and the architect take hard open points to a two-voice panel and run owed brainstorms themselves, within 5 panels and 3 brainstorms per feature, every away choice recorded and listed for the owner
  - agent instruction/behavior change
  - shipped command changed
  - hook behavior/enforcement change
  - rule (on-demand tier — read on trigger)
  - estate raise: plugins/nexus/agents/architect.md 204492→205517 B — F252 unattended panels and brainstorms: the PO and the architect run panels and owed brainstorms in a run the owner has left
  - estate raise: plugins/nexus/agents/learner.md 57867→57870 B — F252 unattended panels and brainstorms: the PO and the architect run panels and owed brainstorms in a run the owner has left
  - estate raise: plugins/nexus/agents/po.md 69609→70331 B — F252 unattended panels and brainstorms: the PO and the architect run panels and owed brainstorms in a run the owner has left
  - estate raise: plugins/nexus/agents/team-lead.md 219965→221150 B — F252 unattended panels and brainstorms: the PO and the architect run panels and owed brainstorms in a run the owner has left
  - estate raise: plugins/nexus/rules/on-demand/agents-workflow.md 101194→103549 B — F252 unattended panels and brainstorms: the PO and the architect run panels and owed brainstorms in a run the owner has left

## [2.4.29] — 2026-10-17
- F247-TestsThroughRunnerOnly: the test-entry gate (`test-entry-gate.js`) now refuses a raw test command from a developer or solo seat in the background too, naming the runner call, and every `test-entry` line it logs carries `blocked: true` — a PreToolUse deny is honoured for a background subagent at Claude Code 2.1.301 (dropped through 2.1.273). The done check's test-entry wording follows, and the passages saying a background deny is dropped carry a dated qualifier; the other gates' background behaviour is unchanged. Limit: on a client that drops a background deny, a raw run would now go unseen.
  - agent instruction/behavior change
  - shipped command changed
  - hook behavior/enforcement change
  - rule (on-demand tier — read on trigger)
  - estate raise: plugins/nexus/agents/architect.md 204418→204492 B — F247-TestsThroughRunnerOnly: the done-check sentence on a refused test-entry row, and the dated platform-version qualifier on the seven background-deny passages
  - estate raise: plugins/nexus/agents/team-lead.md 219422→219965 B — F247-TestsThroughRunnerOnly: the done-check sentence on a refused test-entry row, and the dated platform-version qualifier on the seven background-deny passages
  - estate raise: plugins/nexus/rules/on-demand/agents-workflow.md 100927→101194 B — F247-TestsThroughRunnerOnly: the done-check sentence on a refused test-entry row, and the dated platform-version qualifier on the seven background-deny passages

## [2.4.28] — 2026-10-17
- adhoc-SuiteNormalPriorityCap: `verify-run.js` no longer lowers a test run to below-normal priority (reverses 2.4.23's priority part). On a busy laptop a lowered suite starved its timing-dependent tests: every complete run after 2.4.23 failed (14 of 14, against about 1 in 4 before), and an alternating trial failed 2 of 2 lowered against 1 of 2 at normal. The run keeps its caller's priority; a repo that must leave room for other work caps its own parallelism in the command it declares (this repo's close suite now runs a third of the logical CPUs' test files at a time).
  - hook behavior/enforcement change

## [2.4.27] — 2026-10-17
- F256-CheckerEffortByModel: the critic and reviewer seats take their effort from the model in the seat — Sonnet `high`, Opus and Fable `xhigh`, any other model the agent file's `effort` — so 2.4.25's Sonnet-only drop to `high` no longer lowers Opus (second reader where Codex is missing) or Fable (the early stand-in for a stalled Codex). A new synchronous PreToolUse hook, `checker-effort.js` (`Agent|Task`), fills a critic or reviewer spawn's `effort` from the table when the call passes none; an explicit per-spawn effort (the light lane, an owner direction) still wins, and the light lane steps down from the table's value. It never emits a permission decision and fails open. Needs Claude Code 2.1.292 or later; probed live on 2.1.302. The "a model swap never changes effort" rule now holds outside these two seats only (ADR-154).
  - agent instruction/behavior change
  - shipped command changed
  - hook behavior/enforcement change
  - rule (on-demand tier — read on trigger)
  - estate raise: plugins/nexus/agents/architect.md 204172→204418 B — F256: checker effort by model — table section, amended effort-substitution rule
  - estate raise: plugins/nexus/agents/critic.md 30276→30402 B — F256: checker effort by model — table section, amended effort-substitution rule
  - estate raise: plugins/nexus/agents/learner.md 57745→57867 B — F256: checker effort by model — table section, amended effort-substitution rule
  - estate raise: plugins/nexus/agents/po.md 69487→69609 B — F256: checker effort by model — table section, amended effort-substitution rule
  - estate raise: plugins/nexus/agents/team-lead.md 218909→219422 B — F256: checker effort by model — table section, amended effort-substitution rule
  - estate raise: plugins/nexus/rules/on-demand/pipeline-guardrails.md 10801→13071 B — F256: checker effort by model — table section, amended effort-substitution rule

## [2.4.26] — 2026-10-17
- BUG-37-CodexJobLostWorkerTestTiming: the Codex job helper's process lookup holds on a busy machine — each lookup gets 5 seconds instead of 3, and a lookup with no answer is tried once more before it counts as no answer, so a live worker is still found and stopped. Its tests use a process id no process ever gets, so a reused id can no longer fool them. On an idle machine nothing changes.
  - hook behavior/enforcement change

## [2.4.25] — 2026-10-17
- adhoc-SonnetHighReplay: the critic and the reviewer run at `high` effort instead of `xhigh`. A blind replay of 24 past reviews (12 in this repo, 12 in a .NET service) found `high` 44% faster per review, with serious findings nearly even (62 against 66.5 of 89) and about 11 points fewer findings overall; Codex reads beside it. The light lane's one-step-lower rule now puts them at `medium`.
  - agent instruction/behavior change

## [2.4.24] — 2026-10-16
- F242-CritiqueChangeCheck: every critique on a source ends with `Change: none` or `Change: {what it adds, removes or replaces}`, and a synchronous end-of-turn check (`critique-check.js`, core `Stop` hook) refuses an architect's or PO's turn — once per owner prompt — whose `read only` topic declares a change, or whose declared changes outnumber the questions its question boxes asked; it fails open on anything it cannot read or pair. The hand-off tracker's human-wait report lets a later stop of the same prompt supersede an earlier unclosed one. Limit: a false `Change: none` is not caught.
  - hook behavior/enforcement change (new Stop hook `critique-check.js`; `handoff-tracker.js` report pairing)
  - agent instruction/behavior change
  - shipped command changed
  - rule (on-demand tier — read on trigger)
  - estate raise: plugins/nexus/agents/architect.md 203919→204172 B — F242-CritiqueChangeCheck: the Change line in the interview rule, the architect and PO interview sections and the brainstorm skill; the end-of-turn critique check
  - estate raise: plugins/nexus/agents/po.md 69234→69487 B — F242-CritiqueChangeCheck: the Change line in the interview rule, the architect and PO interview sections and the brainstorm skill; the end-of-turn critique check
  - estate raise: plugins/nexus/rules/on-demand/agents-workflow.md 100638→100927 B — F242-CritiqueChangeCheck: the Change line in the interview rule, the architect and PO interview sections and the brainstorm skill; the end-of-turn critique check
  - estate raise: plugins/nexus/rules/on-demand/research-before-asking.md 37036→37317 B — F242-CritiqueChangeCheck: the Change line in the interview rule, the architect and PO interview sections and the brainstorm skill; the end-of-turn critique check

## [2.4.23] — 2026-10-16
- adhoc-TestRunDetectorAndPriority: the test runner (`verify-run.js`) lowers its own priority to below normal before it starts a suite, and every test process inherits it — the machine stays responsive during a complete run at no cost in time (F244, priority part; the test-concurrency cap is not in this release). The test-run detector no longer counts a PowerShell process listing that filters or groups on a test command (`Where-Object`, `Group-Object`) as a raw test run (BUG-52).
  - hook behavior/enforcement change

## [2.4.22] — 2026-10-16
- adhoc-CritiqueChangeAsks: a critique that changes the source's fix (adds, removes or replaces any part of it) is now `your decision` — the change asked in the question box in the turn it comes up; silence or "next" adopts nothing and the source's fix stands until the owner rules. A critique that finds the fix sound is `read only`. The `read, object if needed` tag is retired (ADR-145 amended).
  - agent instruction/behavior change
  - shipped command changed
  - rule (on-demand tier — read on trigger)
  - estate raise: plugins/nexus/agents/architect.md 203686→203919 B — adhoc-CritiqueChangeAsks: a critique that changes a fix is asked, not settled by silence
  - estate raise: plugins/nexus/agents/po.md 68992→69234 B — adhoc-CritiqueChangeAsks: a critique that changes a fix is asked, not settled by silence
  - estate raise: plugins/nexus/rules/on-demand/research-before-asking.md 36824→37036 B — adhoc-CritiqueChangeAsks: a critique that changes a fix is asked, not settled by silence

## [2.4.21] — 2026-10-16
- PATCH bump.
  - agent instruction/behavior change
  - shipped command changed
  - skill change (create-implementation-plan)
  - skill change (questions-format)
  - estate raise: plugins/nexus/agents/architect.md 200596→203686 B — F240: the plan type after the interview, the lane after the plan
  - estate raise: plugins/nexus/skills/create-implementation-plan/SKILL.md 35579→36088 B — F240: the plan type after the interview, the lane after the plan
  - estate raise: plugins/nexus/skills/create-implementation-plan/references/plan-template.md 13258→13585 B — F240: the plan type after the interview, the lane after the plan
  - estate raise: plugins/nexus/skills/questions-format/references/standard-questions.md 25657→26852 B — F240: the plan type after the interview, the lane after the plan

## [2.4.20] — 2026-10-16
- PATCH bump.
  - agent instruction/behavior change
  - shipped command changed
  - skill change (questions-format)
  - estate raise: plugins/nexus/skills/questions-format/references/standard-questions.md 25263→25657 B — adhoc-BuildLaneSpeedLabels: build-lane options name their speed and benefit

## [2.4.19] — 2026-10-15
- Decisions and why: specs, epics and plans keep the owner's reasons; build agents follow a current entry and stop on a changed one
  - agent instruction/behavior change
  - shipped command changed
  - rule (on-demand tier — read on trigger)
  - skill change (create-feature-spec)
  - skill change (create-implementation-plan)
  - skill change (questions-format)
  - estate raise: plugins/nexus/agents/architect.md 199076→200596 B — F237: Decisions and why — section, follow/stop rule, writer duties, reader pointers
  - estate raise: plugins/nexus/agents/critic.md 29540→30277 B — F237: Decisions and why — section, follow/stop rule, writer duties, reader pointers
  - estate raise: plugins/nexus/agents/developer.md 49613→49887 B — F237: Decisions and why — section, follow/stop rule, writer duties, reader pointers
  - estate raise: plugins/nexus/agents/po.md 66443→68992 B — F237: Decisions and why — section, follow/stop rule, writer duties, reader pointers
  - estate raise: plugins/nexus/agents/reviewer.md 28957→29183 B — F237: Decisions and why — section, follow/stop rule, writer duties, reader pointers
  - estate raise: plugins/nexus/agents/solo.md 33035→33283 B — F237: Decisions and why — section, follow/stop rule, writer duties, reader pointers
  - estate raise: plugins/nexus/agents/team-lead.md 218664→218909 B — F237: Decisions and why — section, follow/stop rule, writer duties, reader pointers
  - estate raise: plugins/nexus/rules/on-demand/agents-workflow.md 97242→100638 B — F237: Decisions and why — section, follow/stop rule, writer duties, reader pointers
  - estate raise: plugins/nexus/rules/on-demand/research-before-asking.md 36747→36824 B — F237: Decisions and why — section, follow/stop rule, writer duties, reader pointers
  - estate raise: plugins/nexus/skills/create-feature-spec/SKILL.md 7049→7532 B — F237: Decisions and why — section, follow/stop rule, writer duties, reader pointers
  - estate raise: plugins/nexus/skills/create-feature-spec/workflows/Template.md 4033→6488 B — F237: Decisions and why — section, follow/stop rule, writer duties, reader pointers
  - estate raise: plugins/nexus/skills/create-implementation-plan/SKILL.md 35504→35579 B — F237: Decisions and why — section, follow/stop rule, writer duties, reader pointers
  - estate raise: plugins/nexus/skills/create-implementation-plan/references/plan-template.md 12199→13258 B — F237: Decisions and why — section, follow/stop rule, writer duties, reader pointers
  - estate raise: plugins/nexus/skills/questions-format/SKILL.md 10033→10319 B — F237: Decisions and why — section, follow/stop rule, writer duties, reader pointers

## [2.4.18] — 2026-10-15
- F232-LightPlanPath: small-to-medium features take a faster light path. A light plan is short (each step an outcome and its acceptance test, a light template in create-implementation-plan) and is expanded to the full format whenever the plan is made full; the architect reads less before it (a verified registry row or a fresh code map stands in for the code); each step is rated safe or risky, by a built-in sensitive-path list (migrations, login and security, secrets, dependencies) plus judgement, and the new risk-recheck.js re-derives the risky steps from what the build changed before review; the main code reader reads the whole change while the second reader reads only the risky steps and joins only when one exists; the done check grades a light step on outcome and acceptance evidence. ADR-150; a lint pins the new contracts.
  - agent instruction/behavior change
  - shipped command changed
  - hook behavior/enforcement change
  - skill change (create-implementation-plan, implementation-format, review-format, summary-format)
  - rule change (agents-workflow, codex-dispatch)
  - estate raise: plugins/nexus/agents/architect.md 193585→199076 B — F232: light plan path — light format, light reading, per-step risk and readers
  - estate raise: plugins/nexus/agents/developer.md 48351→49613 B — F232: light plan path — light format, light reading, per-step risk and readers
  - estate raise: plugins/nexus/agents/learner.md 57233→57745 B — F232: light plan path — light format, light reading, per-step risk and readers
  - estate raise: plugins/nexus/agents/po.md 65931→66443 B — F232: light plan path — light format, light reading, per-step risk and readers
  - estate raise: plugins/nexus/agents/team-lead.md 218152→218664 B — F232: light plan path — light format, light reading, per-step risk and readers
  - estate raise: plugins/nexus/rules/on-demand/agents-workflow.md 96974→97242 B — F232: light plan path — light format, light reading, per-step risk and readers
  - estate raise: plugins/nexus/rules/on-demand/codex-dispatch.md 27004→27248 B — F232: light plan path — light format, light reading, per-step risk and readers
  - estate raise: plugins/nexus/skills/create-implementation-plan/SKILL.md 32980→35504 B — F232: light plan path — light format, light reading, per-step risk and readers
  - estate raise: plugins/nexus/skills/create-implementation-plan/references/plan-template.md 10568→12199 B — F232: light plan path — light format, light reading, per-step risk and readers
  - estate raise: plugins/nexus/skills/implementation-format/SKILL.md 14562→15118 B — F232: light plan path — light format, light reading, per-step risk and readers
  - estate raise: plugins/nexus/skills/review-format/SKILL.md 27892→30281 B — F232: light plan path — light format, light reading, per-step risk and readers
  - estate raise: plugins/nexus/skills/summary-format/SKILL.md 7179→7606 B — F232: light plan path — light format, light reading, per-step risk and readers

## [2.4.17] — 2026-10-15
- F227-LaneForkCriteria: work forks between the lanes on size and shape, never on the spec. Every plan carries a Size line and every standalone plan a recommended check level (full past 8 developer-built steps or 15 files, on a protected file, with no declared complete run, or with the owner away); once the plan is approved the owner picks the lane from a ranked build-lane list, where size only orders the options and never removes one; the choice is recorded as a Build lane header line and holds to the close. A backlog feature with a plan reaches the team pipeline with or without a spec. Every summary.md carries a Mode line (team pipeline or architect-led fast lane, level, definition spec/bug/epic/ADR/plan only), and pipeline-gate refuses a summary Write without one. Solo takes work stated in one sentence and built in one pass. ADR-148.
  - agent instruction/behavior change
  - shipped command changed
  - hook behavior/enforcement change
  - skill change (summary-format)
  - estate raise: plugins/nexus/agents/architect.md 193495→193585 B — F227: check level for every standalone plan, size recommends, mode line at close
  - estate raise: plugins/nexus/agents/team-lead.md 218085→218152 B — F227: check level for every standalone plan, size recommends, mode line at close
  - estate raise: plugins/nexus/skills/summary-format/SKILL.md 7089→7179 B — F227: check level for every standalone plan, size recommends, mode line at close

## [2.4.16] — 2026-10-14
- adhoc-DevRowPlanTotal: the developer's step state now records `total`, the plan's step count, so the agents list counts against the whole plan again. Since plans were cut into build slices (2.1.2), a developer's range is its slice, and the row read `step 1/4` on a 13-step plan. At a developer's start, the tracker reads the plan from the dispatch's `Plan:` path, else `docs/specs/{slug}/delivery/plan.md`, under its `Tree:` when one is named. It takes the plan's highest step number, so close-owned steps count too and the total matches the plan the reader opens. When no plan is found, nothing is recorded and the row reads as before.
  - hook behavior/enforcement change

## [2.4.15] — 2026-10-14
- adhoc-PlanOnlyReplanRule: a plan-only plan is no longer told to re-plan for the full pipeline because it has more than 8 steps. The build-lane question now recommends the check level its `**Lane:**` header names, whatever its size — full checks give a large plan the pipeline's review rounds, and build slices give each part a fresh developer. Re-planning is still recommended where the plan declares a developer split, which the fast lane never builds. The 8-step rule had come back through the recommendation although ADR-146 rejected a step-count threshold; ADR-146 Decision (2) is amended to match.
  - agent instruction/behavior change
  - shipped command changed
  - skill change (questions-format)
  - estate raise: plugins/nexus/agents/architect.md 191352→191455 B — adhoc-PlanOnlyReplanRule: plan-only build-lane recommendation drops the 8-step re-plan rule
  - estate raise: plugins/nexus/skills/questions-format/references/standard-questions.md 25498→25499 B — adhoc-PlanOnlyReplanRule: plan-only build-lane recommendation drops the 8-step re-plan rule

## [2.4.14] — 2026-10-13
- F229-UnnamedSecondReaders: no pipeline agent is started with a spawn name any more, whatever its role. An agent started with a name runs as an in-process teammate, which Claude Code leaves out of its agents list — so a second reader, told until now to be started under a name, had no row there, and since Codex became the main code reviewer the plugin's own reviewer only ever ran that way. The agent's label (`dev-s1`, `critic-second`, `reviewer-second`, `solo-red1`) is the first word of the spawn's description for every role, as it already was for a developer; the rule is stated once in the spawn-tasking contract, and every dispatch line of the team lead, the architect, the PO and the learner follows it. An unnamed reviewer cannot see its own label, so the second reader's brief now always carries the line that says it is the second reader and where it writes — on the first review too, not only on a follow-up. A lint fails if an agent or rule file tells a coordinator to name a spawn again.

## [2.4.13] — 2026-10-13
- F226-CampaignTrialFixes: a Codex job a later session can find — review and done-check jobs start with a label the helper records (`codex-job.js start --label`, `jobs --label`), and a session missing a round's record looks it up before starting any reader, so a relaunch collects or falls back instead of starting a second job; the owner-away mark is written with the Write tool
  - hook behavior/enforcement change

## [2.4.12] — 2026-10-12
- adhoc-InterviewAsksOwner: an architect or PO handed a source asks first, in the question box, what only the owner can decide — an owner-only decision and the persona's own questions are topics tagged `your decision`, taken ahead of the critiques, so the first turn ends with the box whenever there is one; one line under the topic list says the conversation is the interview; an answer stays prose. "No move forward while a fix is uncritiqued" bars a build, a name, an intake or a plan, not a question. Applies `nexus-2.4.10-2026-10-12#1`.
  - agent instruction/behavior change
  - shipped command changed
  - rule (on-demand tier — read on trigger)
  - estate raise: plugins/nexus/agents/architect.md 189022→190007 B — adhoc-InterviewAsksOwner: what only the owner can decide is asked first, in the question box; the persona's own questions are topics; one line says the conversation is the interview
  - estate raise: plugins/nexus/agents/po.md 63839→64686 B — adhoc-InterviewAsksOwner: what only the owner can decide is asked first, in the question box; the persona's own questions are topics; one line says the conversation is the interview
  - estate raise: plugins/nexus/rules/on-demand/research-before-asking.md 35053→36747 B — adhoc-InterviewAsksOwner: what only the owner can decide is asked first, in the question box; the persona's own questions are topics; one line says the conversation is the interview

## [2.4.11] — 2026-10-12
- BUG-35-CodexJobQueuedForever: a Codex job no longer stays `queued` with no process behind it. The Codex plugin starts its background worker before it saves the job, and a worker that read first exited; the job helper now makes the worker wait for its launcher (a new `codex-worker-wait.js`, loaded through `NODE_OPTIONS` on the start call only). A worker lost all the same is read as `failed` at once by `wait` and `collect`, in place of a 6-minute stall, and the stall check is unchanged. A shell without `CLAUDE_PLUGIN_DATA` (the PowerShell tool) is given the Codex plugin's data folder, so a job started from one shell is found from the other.
  - agent instruction/behavior change
  - shipped command changed
  - hook behavior/enforcement change
  - rule (on-demand tier — read on trigger)
  - estate raise: plugins/nexus/agents/architect.md 188661→189022 B — BUG-35: the Codex job helper's lost-worker reading and its one job folder, two sentences in the Codex dispatch rule and its generated copies
  - estate raise: plugins/nexus/agents/learner.md 55627→55988 B — BUG-35: the Codex job helper's lost-worker reading and its one job folder, two sentences in the Codex dispatch rule and its generated copies
  - estate raise: plugins/nexus/agents/po.md 63478→63839 B — BUG-35: the Codex job helper's lost-worker reading and its one job folder, two sentences in the Codex dispatch rule and its generated copies
  - estate raise: plugins/nexus/agents/team-lead.md 216197→216558 B — BUG-35: the Codex job helper's lost-worker reading and its one job folder, two sentences in the Codex dispatch rule and its generated copies
  - estate raise: plugins/nexus/rules/on-demand/codex-dispatch.md 25784→26145 B — BUG-35: the Codex job helper's lost-worker reading and its one job folder, two sentences in the Codex dispatch rule and its generated copies

## [2.4.10] — 2026-10-12
- adhoc-TopicTitleLine: an interview topic now opens on a bold line of its own carrying the topic's number, its title and the owner's part, and the topic's text begins below it — the owner found the part hard to spot inside the prose. Stated once in the core interview rule; the architect's and the PO's interview paragraphs carry the same words. The parts, the index line and the closing topic line are unchanged.
  - agent instruction/behavior change
  - shipped command changed
  - rule (on-demand tier — read on trigger)
  - estate raise: plugins/nexus/agents/architect.md 188471→188661 B — adhoc-TopicTitleLine: the topic title line carries the owner's part
  - estate raise: plugins/nexus/agents/po.md 63287→63478 B — adhoc-TopicTitleLine: the topic title line carries the owner's part
  - estate raise: plugins/nexus/rules/on-demand/research-before-asking.md 34903→35053 B — adhoc-TopicTitleLine: the topic title line carries the owner's part

## [2.4.9] — 2026-10-12
- A plan-only definition takes lighter or full checks, picked by the architect from the finished plan (the repo's `fullChecks` path list in `.claude/nexus-agents.json`) before its review; the intake question (`plan only`) settles the definition only; the build-lane question offers both levels and the owner may overrule there (F224, ADR-146).
  - agent instruction/behavior change
  - shipped command changed
  - hook behavior/enforcement change
  - skill change (create-implementation-plan)
  - skill change (questions-format)
  - skill change (summary-format)
  - estate raise: plugins/nexus/agents/architect.md 185177→188471 B — F224: plan-only definition section, build-lane full option
  - estate raise: plugins/nexus/skills/create-implementation-plan/references/plan-template.md 10014→10198 B — F224: plan-only definition section, build-lane full option
  - estate raise: plugins/nexus/skills/questions-format/references/standard-questions.md 25042→25498 B — F224: plan-only definition section, build-lane full option
  - estate raise: plugins/nexus/skills/summary-format/SKILL.md 6730→6837 B — F224: plan-only definition section, build-lane full option

## [2.4.8] — 2026-10-12
- Codex reads unattended runs too; a Codex job with no log line for 6 minutes is cut; Fable replaces only a Codex down in its first 6 minutes; a repo can name Codex as its done-check reader (jobs.doneCheck: codex); the stop at the limit is judged by whether the job is alive; a review job's limit waits for the round's other readers. The usage record (nexus-pro) reads the new Codex done-check brief in this same release (ADR-136).
  - agent instruction/behavior change
  - shipped command changed
  - hook behavior/enforcement change
  - rule (on-demand tier — read on trigger)
  - skill change (review-format)
  - skill change (summary-format)
  - estate raise: plugins/nexus/agents/architect.md 172555→185177 B — F209-CodexUnattendedAndDoneCheck: new codex-dispatch § Done check, the stall check, the early window, the late rule and the round-wide limit (generated into architect/team-lead/po/learner and their commands); Codex in unattended runs (agents-workflow, guardrails, research); the Codex done-check block in review-format/summary-format
  - estate raise: plugins/nexus/agents/learner.md 48840→55627 B — F209-CodexUnattendedAndDoneCheck: new codex-dispatch § Done check, the stall check, the early window, the late rule and the round-wide limit (generated into architect/team-lead/po/learner and their commands); Codex in unattended runs (agents-workflow, guardrails, research); the Codex done-check block in review-format/summary-format
  - estate raise: plugins/nexus/agents/po.md 56500→63287 B — F209-CodexUnattendedAndDoneCheck: new codex-dispatch § Done check, the stall check, the early window, the late rule and the round-wide limit (generated into architect/team-lead/po/learner and their commands); Codex in unattended runs (agents-workflow, guardrails, research); the Codex done-check block in review-format/summary-format
  - estate raise: plugins/nexus/agents/team-lead.md 203037→216197 B — F209-CodexUnattendedAndDoneCheck: new codex-dispatch § Done check, the stall check, the early window, the late rule and the round-wide limit (generated into architect/team-lead/po/learner and their commands); Codex in unattended runs (agents-workflow, guardrails, research); the Codex done-check block in review-format/summary-format
  - estate raise: plugins/nexus/rules/on-demand/agents-workflow.md 96043→96707 B — F209-CodexUnattendedAndDoneCheck: new codex-dispatch § Done check, the stall check, the early window, the late rule and the round-wide limit (generated into architect/team-lead/po/learner and their commands); Codex in unattended runs (agents-workflow, guardrails, research); the Codex done-check block in review-format/summary-format
  - estate raise: plugins/nexus/rules/on-demand/codex-dispatch.md 13799→25784 B — F209-CodexUnattendedAndDoneCheck: new codex-dispatch § Done check, the stall check, the early window, the late rule and the round-wide limit (generated into architect/team-lead/po/learner and their commands); Codex in unattended runs (agents-workflow, guardrails, research); the Codex done-check block in review-format/summary-format
  - estate raise: plugins/nexus/rules/on-demand/pipeline-guardrails.md 9918→10801 B — F209-CodexUnattendedAndDoneCheck: new codex-dispatch § Done check, the stall check, the early window, the late rule and the round-wide limit (generated into architect/team-lead/po/learner and their commands); Codex in unattended runs (agents-workflow, guardrails, research); the Codex done-check block in review-format/summary-format
  - estate raise: plugins/nexus/skills/review-format/SKILL.md 27159→27892 B — F209-CodexUnattendedAndDoneCheck: new codex-dispatch § Done check, the stall check, the early window, the late rule and the round-wide limit (generated into architect/team-lead/po/learner and their commands); Codex in unattended runs (agents-workflow, guardrails, research); the Codex done-check block in review-format/summary-format
  - estate raise: plugins/nexus/skills/summary-format/SKILL.md 6608→6730 B — F209-CodexUnattendedAndDoneCheck: new codex-dispatch § Done check, the stall check, the early window, the late rule and the round-wide limit (generated into architect/team-lead/po/learner and their commands); Codex in unattended runs (agents-workflow, guardrails, research); the Codex done-check block in review-format/summary-format

## [2.4.7] — 2026-10-11
- F222-OwnerPartPerTopic: on a source, every interview topic opens with what the owner has to do with it — `read only`, `read, object if needed` or `your decision`, chosen by one test (does the owner's silence settle it?); the short opening topic list starts with an index-only line; and the bold closing topic line names the topics that need a reply (`reply needed on: …`, or `nothing — say next`). From agentic-content's feedback `nexus-2.4.5-2026-10-11` (ADR-145).
- PATCH bump.
  - agent instruction/behavior change
  - shipped command changed
  - rule (on-demand tier — read on trigger)
  - estate raise: plugins/nexus/agents/architect.md 172189→172555 B — F222 fix round 1
  - estate raise: plugins/nexus/agents/po.md 56133→56500 B — F222 fix round 1
  - estate raise: plugins/nexus/rules/on-demand/research-before-asking.md 33741→34903 B — F222 fix round 1

## [2.4.6] — 2026-10-11
- PATCH bump.
  - agent instruction/behavior change
  - shipped command changed
  - hook behavior/enforcement change
  - rule (on-demand tier — read on trigger)
  - skill change (review-format)
  - estate raise: plugins/nexus/agents/architect.md 167800→172189 B — F221-FasterFixRounds: the fix round starts on the first findings in; a MEDIUM/LOW-only round is never re-read (gate check 8)
  - estate raise: plugins/nexus/agents/developer.md 47910→48351 B — F221-FasterFixRounds: the fix round starts on the first findings in; a MEDIUM/LOW-only round is never re-read (gate check 8)
  - estate raise: plugins/nexus/agents/team-lead.md 197558→203037 B — F221-FasterFixRounds: the fix round starts on the first findings in; a MEDIUM/LOW-only round is never re-read (gate check 8)
  - estate raise: plugins/nexus/rules/on-demand/agents-workflow.md 92413→96043 B — F221-FasterFixRounds: the fix round starts on the first findings in; a MEDIUM/LOW-only round is never re-read (gate check 8)
  - estate raise: plugins/nexus/rules/on-demand/codex-dispatch.md 13688→13799 B — F221-FasterFixRounds: the fix round starts on the first findings in; a MEDIUM/LOW-only round is never re-read (gate check 8)
  - estate raise: plugins/nexus/skills/review-format/SKILL.md 25971→27159 B — F221-FasterFixRounds: the fix round starts on the first findings in; a MEDIUM/LOW-only round is never re-read (gate check 8)

## [2.4.5] — 2026-10-11
- F218-InterviewCritique: an architect or PO handed a source critiques every fix it proposes — what holds, the hole, the alternative, a confidence — starting in the first turn, takes up at most three topics a turn, ends every turn on the source with a bold topic line counting what follows, and proposes no build, feature name, intake or plan until every fix is critiqued. The rules sit in the architect's and the PO's persona files, where they are always read; the interview rule keeps the full form. The post-analysis checkpoint asks at most three questions a turn. Replay evidence: docs/evidence/2026-10-11-interview-critique-replay.md (ADR-142).
- PATCH bump.
  - agent instruction/behavior change
  - shipped command changed
  - owner-set to patch (--tier)
  - estate raise: plugins/nexus/agents/architect.md 167588→167800 B — F218: critique first, three topics a turn, rules in the persona files
  - estate raise: plugins/nexus/agents/po.md 56022→56133 B — F218: critique first, three topics a turn, rules in the persona files

## [2.4.4] — 2026-10-11
- PATCH bump.
  - agent instruction/behavior change
  - shipped command changed
  - rule (on-demand tier — read on trigger)
  - skill change (review-format)
  - estate raise: plugins/nexus/agents/architect.md 165620→166628 B — F220-ReviewTestRuns: reviewers cite the run record; no rerun after a fix round
  - estate raise: plugins/nexus/agents/reviewer.md 27058→28857 B — F220-ReviewTestRuns: reviewers cite the run record; no rerun after a fix round
  - estate raise: plugins/nexus/agents/team-lead.md 196224→197558 B — F220-ReviewTestRuns: reviewers cite the run record; no rerun after a fix round
  - estate raise: plugins/nexus/rules/on-demand/codex-dispatch.md 13054→13688 B — F220-ReviewTestRuns: reviewers cite the run record; no rerun after a fix round
  - estate raise: plugins/nexus/skills/review-format/SKILL.md 25275→25971 B — F220-ReviewTestRuns: reviewers cite the run record; no rerun after a fix round

## [2.4.3] — 2026-10-11
- adhoc-TreeHashClaudeDir: the source-tree hash a test record carries now counts everything under `.claude/` except what the pipeline itself writes there (audit logs, the review queue, the state and stamp files, the test-times record), so a project that keeps code in `.claude/` can no longer close on a test record made before its last edit there.
  - hook behavior/enforcement change

## [2.4.2] — 2026-10-11
- F207-SoloFirstForBugs: a failing test or a bug met during a run goes to a spawned solo first - it fixes what fits its size rule and hands the rest to the architect with its diagnosis (ADR-137). The round-less follow-up reviews it adds (Solo fix {n}, Hand-up {n}) are read by the usage report from nexus-pro 0.1.3.
  - agent instruction/behavior change
  - shipped command changed
  - rule (on-demand tier — read on trigger)
  - skill change (implementation-format)
  - skill change (review-format)
  - estate raise: plugins/nexus/agents/architect.md 159268→165620 B — F207-SoloFirstForBugs: solo first for failing tests and bugs inside a run (ADR-137)
  - estate raise: plugins/nexus/agents/developer.md 45663→47910 B — F207-SoloFirstForBugs: solo first for failing tests and bugs inside a run (ADR-137)
  - estate raise: plugins/nexus/agents/reviewer.md 26306→27058 B — F207-SoloFirstForBugs: solo first for failing tests and bugs inside a run (ADR-137)
  - estate raise: plugins/nexus/agents/solo.md 27651→32909 B — F207-SoloFirstForBugs: solo first for failing tests and bugs inside a run (ADR-137)
  - estate raise: plugins/nexus/agents/team-lead.md 185463→196224 B — F207-SoloFirstForBugs: solo first for failing tests and bugs inside a run (ADR-137)
  - estate raise: plugins/nexus/rules/on-demand/agents-workflow.md 90982→92413 B — F207-SoloFirstForBugs: solo first for failing tests and bugs inside a run (ADR-137)
  - estate raise: plugins/nexus/rules/on-demand/codex-dispatch.md 12709→13054 B — F207-SoloFirstForBugs: solo first for failing tests and bugs inside a run (ADR-137)
  - estate raise: plugins/nexus/skills/implementation-format/SKILL.md 9542→14562 B — F207-SoloFirstForBugs: solo first for failing tests and bugs inside a run (ADR-137)
  - estate raise: plugins/nexus/skills/review-format/SKILL.md 23861→25275 B — F207-SoloFirstForBugs: solo first for failing tests and bugs inside a run (ADR-137)

## [2.4.1] — 2026-10-11
- Asked by name for the live agent view without nexus-pro installed, the core now says it comes with nexus-pro,
  like any other paid part, instead of "not available in this version" (F197).

## [2.4.0] — 2026-10-10
- **A light lane for small changes that are not trivial** (F211, ADR-138): the architect plans with no spec, the
  developer goes straight to code under half the step limit, the full suite runs beside the done check and the code
  readers, every checker runs one effort level lower, and one fix round closes it — leftovers are listed for a Solo pass.
- **A per-repo step-test time limit, every lane:** `stepLimitSeconds` in `.claude/verify.json` (90 s when unset; limits
  the runner works out are capped at 110 s; an explicit `--timeout-ms` passes through; `--light` halves it, 15 s floor).
  Step-close records carry `limit_ms`; a cut step close reads *not finished* where `roles.full` is declared, and is
  listed under `Unfinished:` in implementation.md.
- `codex-job.js start --effort {level}` lowers Codex's effort per job; the "Agent tool takes no effort" claim is
  corrected — a per-spawn effort reaches the subagent (probed).
- MINOR bump.
  - agent instruction/behavior change
  - shipped command changed
  - hook behavior/enforcement change
  - rule (on-demand tier — read on trigger)
  - skill change (declare-verify-roles)
  - skill change (summary-format)
  - owner-escalated to minor
  - estate raise: plugins/nexus/agents/architect.md 158797→159268 B — F211 fix round 1: step-limit clamp scope, light-lane mode phrase, handover order and targeted checks, effort and light-half wording
  - estate raise: plugins/nexus/agents/reviewer.md 26077→26306 B — F211 fix round 1: step-limit clamp scope, light-lane mode phrase, handover order and targeted checks, effort and light-half wording
  - estate raise: plugins/nexus/rules/on-demand/pipeline-guardrails.md 9816→9918 B — F211 fix round 1: step-limit clamp scope, light-lane mode phrase, handover order and targeted checks, effort and light-half wording
  - estate raise: plugins/nexus/skills/declare-verify-roles/SKILL.md 10400→10755 B — F211 fix round 1: step-limit clamp scope, light-lane mode phrase, handover order and targeted checks, effort and light-half wording
  - estate raise: plugins/nexus/skills/summary-format/SKILL.md 6554→6608 B — F211 fix round 1: step-limit clamp scope, light-lane mode phrase, handover order and targeted checks, effort and light-half wording

## [2.3.3] — 2026-10-10
- PATCH bump.
  - rule (on-demand tier — read on trigger)
  - skill change (questions-format)
  - Owner questions are asked from the owner's side: the question says what changes for the owner, never how the agent's own mechanism works, and a word the agent coined during the run never appears in the ask — a writing rule, not checked by the question gate (F215)
  - estate raise: plugins/nexus/rules/on-demand/research-before-asking.md 29877→30700 B — F215: owner-side question rule - a coined word is banned in an owner ask
  - estate raise: plugins/nexus/skills/questions-format/references/ask-words.md 3103→3273 B — F215: owner-side question rule - a coined word is banned in an owner ask

## [2.3.2] — 2026-10-10
- PATCH bump.
  - hook behavior/enforcement change
  - `verify-run.js`: a run ended at its time limit, on output overflow or by an interrupt now ends every process its test command started, not only the shell (BUG-30, part 1)

## [2.3.1] — 2026-10-10
- PATCH bump.
  - agent instruction/behavior change
  - shipped command changed
  - hook behavior/enforcement change
  - estate raise: plugins/nexus/agents/architect.md 153281→153744 B — F194: the rules a campaign's feature session works under, the coordinator's text, and the one passage on where access is asked
  - estate raise: plugins/nexus/agents/team-lead.md 184806→185216 B — F194: the rules a campaign's feature session works under, the coordinator's text, and the one passage on where access is asked

## [2.3.0] — 2026-10-10
- **The free core's first public release.** Nexus turns Claude Code into an engineering team: a product owner, an
  architect, a developer, a reviewer, a critic, a learner, a team lead and solo, each a separate agent.
- A feature moves from an idea to a spec, a plan, the code and an independent review. The product owner shapes it
  with you in a short interview; the spec and the plan are reviewed before a line of code is written.
- The developer builds the plan step by step with its tests; the architect's done check and the code review run
  side by side, and a finding is fixed and read again before the feature is called done.
- The team's working rules reach every session and every spawned agent through hooks, which also block
  dangerous commands and keep each role to its own files.
- What a feature teaches is kept: the learner turns repeated lessons into your project's conventions and skills.
- Stack extensions for .NET and Vue, Flutter, C++ and PHP install beside the core.
