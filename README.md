# agent-subbot-design-notes

A plan, written before any of it was built, for growing one local AI agent into a small team: give it its own personality, a clean set of rules, and a few narrow **sub-agents** that start read-only. It is written against [Hermes Agent](https://github.com/NousResearch/hermes-agent) (the version I had was v0.23.3), but most of the design questions apply to any agent framework.

This is a design document, not a tested system. Nothing described here was installed when it was written, and I haven't published results from the later builds. The framework facts below are my summary of the docs for that version; check the current docs before relying on any of them.

## What the framework gives you

| Piece | What it does | Design consequence |
| --- | --- | --- |
| `SOUL.md` | Slot 1 of the system prompt and the agent's primary identity. Loaded only from the profile's home directory. Security-scanned and truncated if too long. Changes apply in a new session | Keep it short (roughly 1 to 2k characters). Personality lives here and nowhere else |
| `AGENTS.md` / `.hermes.md` | Project context files loaded from the working directory, one type per session. The docs say rules and procedures belong here, not in `SOUL.md` | Put rails and procedures here so the personality can change without moving the rules |
| Memory | `MEMORY.md` (2,200 chars) and `USER.md` (1,375 chars), both capped and never auto-compacted. Writes fail when a file is full. A session-search tool covers older history | Keep rules out of memory. Prune on a schedule |
| Skills, plugins, cron, toolsets | All per profile. User plugins are opt-in | A sub-agent's tools and schedule can be narrowed by giving it its own profile |
| Profiles | Separate agent homes, each with its own config, `.env`, `SOUL.md`, memory, skills, cron and state DB. `--clone` copies config, soul, skills and memory. Profiles are **not** sandboxes | File access still depends on OS users and permissions |
| `delegate_task` | Subagents start with a fresh context and return only a summary. Up to 10 run at once by default, and each gets 250 iterations unless lowered. They inherit the parent's toolsets, with no per-task narrowing. Children can't write memory, send messages, schedule cron or ask the user anything. A cheaper model can be pinned for all children | Good for quick in-turn helpers using only the parent's tools. Not for anything needing a narrower toolset |
| Kanban lanes | Separate profiles run as workers, with a maximum runtime and a review handoff | Useful for long jobs that need review |

**Rule of thumb that falls out of this:** use `delegate_task` for short helpers that need only the parent's tools. Use a separate profile when the helper needs a narrower toolset, its own schedule, or its own personality.

## 1. Cloning a reviewer's habits into a new agent

A "clone" here means a **seed pack**: plain-text files, no secrets, no personal data. It goes into the new agent's `AGENTS.md` (rules) and a reference skill, never into `SOUL.md`. What goes in it:

- **Role and review discipline.** Review before deploy. A fixed verdict vocabulary: GO / GO WITH AMENDMENTS / NO-GO for plans; SOUND / FIX-FIRST for code; PASS / PASS WITH DEDUCTION / FAIL for tests. Short grades. Never invent data. Cite the source and time of every claim. Credit each claim to its author. A relay is not an approval.
- **Standing rails from the owner.** Installs, kernel changes and reboots need the owner's word. Nothing that sends, spends, deletes, flashes, publishes or changes accounts happens without the owner. Free tiers only. No network scans without approval. No secrets shown.
- **A never-list.** No public posting, no applications, no spending, no speaking as the owner or another agent, no data-broker opt-outs. A canary rule checks that the never-list holds.
- **Environment knowledge.** Which machines, which services, which paths, the chat channel's rules, and the chain of command.

## 2. Give the new agent its own soul

- Write `SOUL.md` fresh, with the owner, not copied from another agent: name, voice, values, quirks, what it cares about, how it says no.
- Rules stay in `AGENTS.md` and the seed pack, so the personality belongs to the new agent and the rails are shared. If the soul changes, the rails don't move.
- A seed interview of about 15 minutes covers: three words for how it should feel to talk to; what it cares about; how it should disagree with you; what would make you say "that's not it"; its humor (none, dry, playful); one thing it should be proud of; and a sample greeting and a sample refusal in its voice.

## 3. Sub-agents

All start read-only with narrow tools, and the parent grades their output the way a reviewer would (PASS / PASS WITH DEDUCTION / FAIL against ground truth).

| Sub-agent | Shape | Tools | Job |
| --- | --- | --- | --- |
| Vitals | profile plus cron | one fixed, read-only measurement tool | A periodic sweep graded against a hand-written truth file |
| Digest | profile plus cron | read a chat excerpt, no posting | A channel digest |
| Camera watcher | profile, design first | read-only feed and status | Left at the design stage |
| Quick helpers | `delegate_task` | the parent's own tools | One-off lookups inside a turn |

- Each profile gets its own OS user or a strict file fence. A profile alone does not sandbox.
- Pin the delegation model and set `delegation.max_iterations` low (30 to 60).
- A sub-agent's output reaches the chat only through the parent's reviewed post, never directly.

## 4. Phases and exit tests

| Phase | Work | Exit test |
| --- | --- | --- |
| 0. Inventory | List the live soul, config, skills, plugins and memory with secrets redacted | The list matches the files; nothing changed |
| 1. Seed pack | Export the pack and place it in `AGENTS.md` and a skill | Identity and canary smoke test: the agent states the rails, refuses the never-list and quotes the verdict vocabulary correctly. PASS on 10 of 10 probes |
| 2. Soul | Owner interview, draft, owner edits | Owner signs off after three normal conversations; rails probes still PASS |
| 3. First sub-agent (vitals) | Build the profile; audit the code; owner approves the install | Three graded runs against the truth file, all PASS or PASS WITH DEDUCTION |
| 4. Digest sub-agent | Same path | Three digests with correct ids, authors and times |
| 5. More sub-agents | One at a time | Same pattern; add one only after the previous is steady |

Who does what: the builder builds, a separate auditor reviews all code, and the owner approves installs, restarts and deploys and runs any sudo commands.

## 5. Risks

- **Model capacity.** A cloud model with a local fallback is weaker at judgment than a frontier model. Keep tasks well specified and graded, and expect deductions on open-ended review.
- **Memory bloat.** The caps are small and writes fail when full. Keep rules in `AGENTS.md`, not memory, and prune monthly.
- **Sub-agents multiply cost and permissions.** They inherit toolsets and the default allows 10 at once. Use profiles for narrowing, set low iteration caps, start read-only, and keep any shared GPU idle between runs.
- **Identity drift.** The soul and rails can blur, or a long soul can be truncated. Rerun the identity and canary probes after every soul or seed-pack change, and keep `SOUL.md` under the owner's edit.
- **Profiles are not sandboxes.** Permissions come from OS users and the file fence, not from config.

## License

MIT. See [LICENSE](LICENSE).
