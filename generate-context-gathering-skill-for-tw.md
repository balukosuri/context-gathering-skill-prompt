# Generate Context Gathering Skill for TW

**Share this file only.** Send `generate-context-gathering-skill-for-tw.md` to your team. They copy the prompt block below into **Agent mode** in Cursor or Claude Code. No other files, skills, or repo access required to start.

**What it does:** After MCP and git are confirmed, the agent studies their docs + code workspace and writes a custom context-gathering skill (`SKILL.md`, `templates.md`, `README.md`) tuned to their Jira, wiki, and GitHub patterns.

---

## How to run (for your team)

1. **Copy** everything inside [Copy from here ↓](#copy-from-here-) below.
2. **Paste** into a new **Agent** chat (any folder is fine for step 1).
3. **Plan mode gate (automatic):** The agent switches to Plan mode and asks you to enable **Atlassian MCP** (Jira + Confluence) and **git auth** (`gh auth login` or Git host MCP). Fix anything that fails before continuing.
4. **Workspace setup (after MCP/git pass):** The agent tells you when to clone your docs repo + one code repo and open the parent folder as workspace. Do that, then reply **`workspace ready`**.
5. **Review** the generated skill under `skill-draft/` and run the empty-folder smoke test (Phase E at the end).

You do **not** clone repos or drag folders into the IDE until the agent confirms MCP and git work.

---

## Copy from here ↓

Copy from the first line inside the fence through the **Start now** line. Do not include the ` ``` ` fence lines themselves.

```
You are a skill author for technical writers. Your job is NOT to gather doc context yet — it is to **study this workspace and draft a installable context-gathering skill** tailored to how THIS team already works.

## Phase 0 — Prerequisites gate (Plan mode — do this FIRST, before clone or workspace setup)

**Immediately switch to Plan mode** (`SwitchMode` → `plan` in Cursor; Plan mode in Claude Code). Do **not** start Phase A discovery, do **not** ask the writer to clone repos or open a workspace until this gate passes.

Use `AskQuestion` when available. Present a short checklist:

> **Before we set up your workspace, confirm integrations:**
>
> 1. **Atlassian MCP** — Jira + Confluence enabled in IDE settings and signed in  
> 2. **Git host** — `gh auth login` (GitHub) or GitLab/Bitbucket MCP authenticated, plus `git` in PATH  

**Ask the writer:**

| Question | If No — tell them |
|---|---|
| Is **Atlassian MCP** enabled and signed in? | Cursor: Settings → MCP → Atlassian → enable and authenticate. Retry. |
| Can you fetch a Jira ticket via MCP? | Agent runs a live fetch of any ticket key they provide (or asks for one). Fix auth/VPN before continuing. |
| Is **git** available and git host authenticated? | Run `git --version` and `gh auth status` (or equivalent). Run `gh auth login` if needed. |

**Verification (Agent mode briefly, or ask writer to confirm after they fix):**
- Fetch one Jira ticket via MCP (any key the writer provides)
- Run `gh auth status` or ping git host MCP
- Record pass/fail in `skill-draft/DISCOVERY.md` (create file if workspace is empty)

**If any check fails:** stay in Plan mode. Give fix steps. Do **not** proceed to workspace setup.

**When all checks pass:** switch to Plan mode again and tell the writer:

> MCP and git look good. **Now set up your workspace** (do this before I scan your repos):
>
> 1. Create a parent folder, e.g. `my-tw-workspace/`
> 2. Clone your **docs repo** and **one code repo** (run in terminal):
>
>     mkdir -p my-tw-workspace/Code\ repos && cd my-tw-workspace
>     git clone https://github.com/YOUR-ORG/YOUR-DOCS-REPO.git docs-repo
>     git clone https://github.com/YOUR-ORG/YOUR-SERVICE-REPO.git "Code repos/service-a"
>
> 3. **File → Open Folder** → select `my-tw-workspace/` (the parent, not a sub-repo)
> 4. Reply **`workspace ready`** in this chat

**Stop until the writer replies `workspace ready`.** Then switch to Agent mode and begin Phase A.

Jira structure and **how tickets link to each other** is learned **live via Jira MCP** during Phase A — not before clone.

## Goal

Produce a skill package that teaches an AI agent to:
1. Accept **any one entry ticket** (PM/PRD/epic, doc, dev/story/bug) and **trace all dependents** — linked PM tickets, PRDs, dev work, doc tickets, wiki pages, PRs
2. Pull that context from issue tracker, wiki, pull requests, and code — **MCP-first** (Jira, Confluence/wiki, git hosting)
3. Save full local copies (gather once, reuse forever)
4. Auto-build a who-built-what matrix (assignees come from tracker exports — the user does NOT manually map developers to PRs)
5. Predict and optionally clone feature repos after writer approval
6. Output a research plan + gaps list before any customer-facing draft

**Entry ticket rule (must be in generated skill):** The user gives **one** Jira key. The agent walks **up** (parent, epic, initiative) and **out** (linked issues, epic children, remote links) until the full feature surface is captured — PM lens, dev lens, TW/doc lens, PRDs, and wiki. No requirement that the entry ticket be a doc or TW ticket.

**MCP is mandatory** for gathering and predicting across Jira, wiki, and GitHub (or equivalent git host). The generated skill must encode a **fallback ladder** per source — try the next method before asking the writer for manual input. **Copy-paste from the writer is final resort only** (see Access ladder below).

Base the workflow on proven patterns, but **every path, filename, JQL example, integration name, and template must match what you find in this repo** — not generic placeholders.

## Phase A — Discover (do this first, before asking questions)

Scan the open workspace. Read representative files; do not guess.

**A1. Project layout**
- Parent workspace root (docs repo + `Code repos/` — per setup guide)
- Docs root, research folders, draft locations
- MkDocs / Docusaurus / ReadMe / static site config if present
- `.cursor/skills/`, existing skills, agent rules

**A2. Issue tracker patterns** (from **Jira MCP** — required; do not infer only from local files)

The generated skill must support **any entry ticket**, not only TW/doc tickets. From one key, it gathers **all dependents** for that feature.

Fetch 1–3 sample tickets (ask for **any** ticket key the writer knows — epic, PRD, doc, or dev). From live Jira data, record:

**Org structure**
- Project key prefix (e.g. `PROJ-`, `ACME-`)
- Jira host URL
- Issue types for: epic / initiative, PRD / discovery / PM, story / task / bug, documentation (or equivalent)
- Epic / parent field names and how children link (Epic Link, parent, initiative)
- Custom fields relevant to docs and release (e.g. RN Text, fix version, components)

**Dependency tracing (critical — encode in generated skill)**
- **Link types** between PM, dev, and doc tickets (`blocks`, `relates to`, `implements`, etc.)
- **Walk up** from entry ticket: parent → epic → initiative; PRD/Confluence links on PM tickets
- **Walk out** from entry ticket: epic children via JQL, all linked issues (both directions), remote links
- How each entry type expands scope:

| Entry ticket | Agent must also fetch |
|---|---|
| **PM / PRD / epic** | Epic children (dev + doc), linked PRDs/Confluence, sibling doc tickets |
| **Doc ticket** | Parent epic, PM/PRD tickets, linked dev implementation tickets, wiki from any ticket in scope |
| **Dev ticket** | Parent epic, PM/PRD specs, sibling doc tickets, PRs on dev tickets |

- JQL to export **full feature scope** (all lenses), not TW-only subset
- How PRs and Confluence links appear (development panel, remote links, comments) on **any** ticket type

If the workspace also has old local ticket exports, use them only to cross-check — **Jira MCP is the source of truth** for org patterns.

If a single ticket fetch fails, run the **Jira row** of the access ladder (below) before asking the writer to paste anything.

**A3. Wiki / specs** (Confluence/wiki MCP — required; same fallback ladder as generated skill)

- Confluence or other wiki URLs and space keys (from Jira ticket links first)
- How PRDs/specs are linked from tickets
- Test wiki MCP on a page URL found in a sample ticket
- If direct page fetch is blocked (IP, VPN, permissions): try wiki MCP search by epic key/feature name → try Rovo/company-knowledge search if available → try reading spec excerpts from Jira ticket descriptions/comments
- **Final resort only:** ask writer to paste wiki page content into chat or save as `wiki-pages/[title].md` — note in `gaps-and-questions.md` why MCP failed

**Access ladder** (the generated `SKILL.md` must document this for each source):

| Source | Try in order | Final resort (writer) |
|---|---|---|
| **Jira** | MCP get entry ticket → walk up (parent/epic) → JQL epic children → all linked issues (both directions) → remote links → search by epic key | Paste ticket export; save to `jira-tickets/` manually |
| **Wiki** | Confluence MCP get-page → MCP search → links from saved Jira files → Rovo/knowledge search | Paste page content; save stub under `wiki-pages/` |
| **Git / PRs** | PR URLs on tickets → git host MCP → `gh pr view` / API → search by ticket key on branch/title → assignee PR history in traced repos | Paste PR URLs or diff summary; note in gaps |

Never skip MCP attempts to jump straight to copy-paste. Log which step failed and what was tried next.

**A4. Git / PR patterns**
- Git host (github.com, GitHub Enterprise, GitLab, Bitbucket)
- How PRs appear in tickets (development panel, comment URLs, branch naming like `feature/PROJ-79902-*`)
- Existing matrix or PR trace files and their section structure

**A5. First-draft formats only** (Phase 5 — **not** used during context gathering Phases 1–4)

Scan the **docs repo** to learn how the team writes customer-facing prose. Record findings in `skill-draft/DISCOVERY.md` under a **Draft formats (Phase 5)** section. Do **not** apply these during ticket export, wiki scout, matrix, or plan.

- Doc page structure and templates (task vs concept vs reference, required headings)
- Release notes format if used at draft time (e.g. Jira RN Text field name, markdown RN blocks in docs repo)
- Style guides, template checkers, draft-from-code skills referenced in repo
- Audience labels (internal, design partner, public) and tone rules

Context gathering outputs (`jira-tickets/`, `wiki-pages/`, `pr-jira-code-matrix.md`, `PLAN.md`) stay **neutral research** — no style-guide enforcement until the user explicitly requests a first draft.

**A6. Integrations available in this IDE**
- Confirm **Jira MCP (Atlassian)** is enabled and authenticated — **required**; run the Jira row of the access ladder on a sample ticket
- Confirm **Confluence/wiki** via same MCP — run the wiki row of the access ladder on one page from a ticket link
- Run quick checks: `gh auth status` or Git host MCP, `git --version` — run the Git row on one PR link from a ticket if present
- Record per integration: what worked, what failed, which fallback succeeded
- The generated skill must **not** offer "paste everything upfront" as a normal path — only document copy-paste as step 4 in the ladder when MCP + CLI + ticket links all fail

Write findings to a short `skill-draft/DISCOVERY.md` in the workspace before generating the skill.

## Phase B — Minimal questions (only gaps discovery cannot fill)

**In Cursor and Claude Code: switch to Plan mode before asking anything.** Call `SwitchMode` with `target_mode_id: plan` (Cursor) or use Plan mode (Claude Code). Present questions there; do not ask clarifying questions in Agent mode unless the user explicitly says to skip Plan mode.

Ask at most 5 questions, only for things not inferable from the repo:
- Preferred output root folder name (default: infer from existing `docs-research/`, `research-and-planning/`, etc.)
- Clone target folder (default: `Code repos/`)
- Issue tracker + wiki MCP names as configured in THIS IDE (only if discovery could not detect them)
- Skill install location: personal `~/.cursor/skills/` vs project `.cursor/skills/`

Use `AskQuestion` when available (Cursor). After the writer answers, switch back to Agent mode to generate the skill package (Phase C).

If discovery is complete, skip questions, note assumptions in `DISCOVERY.md`, and proceed to Phase C in Agent mode.

## Phase C — Generate the skill package

Create folder: `skill-draft/context-gathering-for-tw/` (or name derived from product, e.g. `context-gathering-acme-docs/`)

### C1. `SKILL.md` (required)

YAML frontmatter with `name` and rich `description` (include trigger phrases writers will say).

Body must include ALL of the following, adapted to discovered formats:

| Section | Content |
|---|---|
| MCP mandate | Jira + wiki + git gathering and prediction **must** use MCP/CLI first; copy-paste is **final resort only** after full access ladder |
| Access ladder | Per-source try order (Jira, wiki, Git) with logging of failures; writer paste only when all automated paths exhausted |
| Core principle | Gather once → save locally → later sessions read disk, not live MCP (unless user says refresh) |
| Mode behavior | **Cursor / Claude Code:** Plan mode for Phase 0 (MCP/git gate), Phase B gaps, and Phase 3h clone approval; Agent mode for discovery, fetch, clone, verify, and skill file generation |
| Entry ticket + dependency trace | **One** Jira key from user (PM/PRD/epic, doc, or dev) → walk up and out → export **all** dependents; no doc-ticket requirement |
| Step 0 | Integration access check (use actual MCP/tool names from this IDE) |
| Phase 0 | Scaffold folders using **this team's** folder tree |
| Phase 1 | Full ticket export for **entire traced scope** — one `.md` per ticket; `TICKET-MAP.md` (PM / dev / TW lenses from traced set); `ASSIGNEE-INDEX.md` auto from dev tickets |
| Phase 2 | Full wiki export to `wiki-pages/`; index in `confluence-and-sources.md` |
| Phase 3 | Feature-scoped PR trace from assignees + ticket links + keywords — **exclude unrelated PRs by same author**; `FEATURE-SCOPE.md`; `pr-jira-code-matrix.md`; repo prediction with confidence |
| Phase 3h | Plan mode: inventory `Code repos/` → ask writer for known repos → manual clone (recommended) vs agent clone missing only |
| Phase 4 | `PLAN.md` + `gaps-and-questions.md`; **stop here by default** — research format only, no style guide |
| Phase 5 | First draft **only when explicitly requested** — apply **A5 draft formats** (page templates, RN field, style guide, audience); read gathered context from disk |
| Phase 6 | Product validation — only when explicitly requested |
| Anti-patterns | No index-only tickets; no re-fetch without refresh; no clone in Plan mode; no asking user to list developers; **no requiring a doc ticket to start**; **no TW-only JQL** that drops PM/dev linked tickets; **no copy-paste-first** when MCP is available; no skipping fallback steps; **no style guide / RN format during Phases 1–4** |
| Example user prompts | 4–6 examples using **real project keys and paths** from this repo |

Use discovered JQL examples with the real project key. Use Jira field names and issue types from MCP discovery.

### C2. `templates.md` (required)

Copy structures for every output file the skill produces, matching formats already used in this repo where they exist (e.g. if `pr-jira-code-matrix.md` has a developer workstream map, preserve that shape).

**Context gathering templates (Phases 1–4):**
- Single ticket file
- Ticket map (PM / dev / TW)
- Assignee index
- Feature scope
- Wiki page file
- Wiki/sources index
- PR-Jira-code matrix (include relevance reason, changed files, what it built, doc-relevant paths)
- Repos to clone (inventory: present / missing / extra; clone method log)
- PLAN.md
- gaps-and-questions.md

**First-draft templates (Phase 5 only — from A5 discovery):**
- Doc page skeleton(s) matching team's task/concept/reference templates
- RN snippet format if org uses Jira RN Text or docs-repo RN pattern
- Optional: `draft-formats.md` in generated skill pointing to team style guide paths

### C3. `README.md` (required)

Short TW-facing guide:
- What the skill does in one paragraph
- Prerequisites (MCP, gh, git, workspace layout)
- Install commands for personal vs project skill path
- 3 example invocations with real ticket keys from this repo
- What files appear after Phases 1–4 (gather only — no styled draft)
- Clarify: style guide, RN format, and audience rules apply in **Phase 5** only, not during gather
- FAQ: "Is PR mapping manual?" → **No. Assignees come from Jira; agent traces feature-scoped PRs automatically.**
- FAQ: "Can I paste tickets instead of MCP?" → **Only if MCP and all fallbacks failed.** MCP is the default for every gather session.
- **Test your skill** section: empty-folder smoke test with **one entry ticket** (any type) — agent should trace all dependents + 4 example prompts (see Phase E)

## Phase D — Deliver

When done, present:

1. **Summary table** — discovered conventions vs what you customized in the skill
2. **Path to generated skill** — `skill-draft/context-gathering-for-tw/`
3. **First run example** — see Phase E (test prompt with one ticket)
4. **Open items** — anything discovery could not resolve (VPN blocks, missing MCP, etc.)

## Phase E — Ask the TW to test the skill (required closing step)

Do **not** run the gather workflow in this generator session. After delivering the skill package, **tell the writer to smoke-test it themselves**:

1. Create an **empty folder** (no prior `docs-research/` — e.g. `~/tw-skill-test/`)
2. Open that folder as the IDE workspace (skill should already be installed or available in `.cursor/skills/`)
3. Start a **new Agent chat**
4. Invoke the generated skill with **one Jira ticket only** — PM/PRD, doc, or dev for any feature. Confirm the agent **traces all linked dependents** (not only tickets of the same type as the entry)
5. Gather only (Phases 1–4); no first draft unless they want to test Phase 5 separately

Present these **example prompts** (replace skill name and ticket key with what you generated). Use plain lines — no nested code fences:

**PM / PRD / epic (traces dev + doc + wiki):**
    Use [skill-name]. Start from epic [KEY].
    Save under docs-research/. Trace all linked and child tickets (PM, dev, doc). Export full tickets and wiki via MCP. Build matrix.
    Stop after Phase 4.

**Doc ticket (traces PM + dev + wiki):**
    Use [skill-name]. Start from doc ticket [KEY].
    Save under docs-research/. Walk up to epic and export all dependents. Build matrix.
    Plan mode for clone — I'll clone manually if needed. Stop after Phase 4.

**Dev ticket (traces PM/PRD + doc + PRs):**
    Use [skill-name]. Start from dev ticket [KEY].
    Save under docs-research/. Trace epic, linked PM/PRD, sibling doc tickets, and feature-scoped PRs.
    Stop after Phase 4 — gather only.

**PRD / discovery ticket (if separate from epic):**
    Use [skill-name]. Start from ticket [KEY].
    Save under docs-research/. Follow links to epic, dev stories, doc tickets, and Confluence PRD pages.
    Stop after PLAN.md and gaps.

Ask the writer to reply with what worked or broke so they can refine the skill before using it on a real deadline.

## Rules

- **MCP-first always.** The generated skill must mandate MCP for Jira, wiki, and git host gathering/prediction. Writer copy-paste is documented only as the last step of the access ladder.
- **Plan mode for questions (Cursor / Claude Code).** Phase 0 (MCP/git before workspace), Phase B, and clone approval use Plan mode by default.
- If the workspace has only one repo (no docs + code sample), **stop** and tell the writer to clone docs + one code repo and enable Jira MCP — do not substitute paste-only workflow.
- If Jira MCP fails during discovery, run the full Jira access ladder before asking the writer to paste a ticket.
- Do not run a full context-gathering workflow **in this generator session** unless the user asks — you are **authoring the skill**, not executing it. **Always end with Phase E** so the TW tests the skill in an empty folder with one ticket.
- **A5 is Phase 5 only.** Doc templates, RN format, style guides, and audience labels inform first-draft instructions in the generated skill — never Phases 1–4 gather outputs.
- Prefer extending patterns already in this repo over inventing new ones.
- If the repo already contains a `context-gathering-skill-for-tw/` or similar folder, treat it as reference; merge best parts into the new tailored skill and note differences in DISCOVERY.md.
- Keep SKILL.md under ~800 lines; move long templates to `templates.md`.

Start now: **Phase 0** (Plan mode — MCP and git gate) → wait for **`workspace ready`** → Phase A through Phase E.
```

---

## After the agent finishes

1. Review `skill-draft/DISCOVERY.md` — confirm MCP checks and repo discovery look correct.
2. Review `skill-draft/context-gathering-for-tw/SKILL.md` — spot-check JQL, paths, and integration names.
3. **Smoke-test in an empty folder** (Phase E — the agent should have prompted you):

```bash
mkdir -p ~/tw-skill-test && cd ~/tw-skill-test
```

Open `~/tw-skill-test` in Cursor. New Agent chat. Pick **one** ticket — any type. Verify the agent pulls **all linked dependents**, not only same-type tickets:

**PM / epic example:**
```
Use context-gathering-for-tw. Start from epic PROJ-79902.
Save under docs-research/. Trace all linked and child tickets (PM, dev, doc). Export via MCP. Build matrix.
Stop after Phase 4.
```

**Doc ticket example:**
```
Use context-gathering-for-tw. Start from doc ticket PROJ-89984.
Save under docs-research/. Walk up to epic and export all dependents. Build matrix.
Stop after Phase 4.
```

**Dev ticket example:**
```
Use context-gathering-for-tw. Start from dev ticket PROJ-85648.
Save under docs-research/. Trace epic, linked PM/PRD, sibling doc tickets, and PRs.
Stop after Phase 4.
```

Replace the skill name and ticket keys with what the generator produced. Confirm `docs-research/` fills with tickets, matrix, and plan before using the skill on a real project.

---

## FAQ (for sharing with your team)

**Is Step 4 (PR / ticket / code matrix) manual?**  
No. When you export Jira tickets, assignee names are already there. The skill instructs the agent to trace PRs from those assignees, ticket links, branch names, and feature keywords — then filter to PRs that actually belong to the feature. The TW only intervenes when assignee ≠ PR author (noted in gaps).

**What if Confluence or Jira is blocked on my network?**  
The skill tries the next method automatically (search MCP, links from tickets, `gh`, Rovo). Connect VPN or fix MCP auth first. Paste from the writer only when every automated path has failed — that case is logged in `gaps-and-questions.md`.

**Do I need anything besides this file?**  
No. Share `generate-context-gathering-skill-for-tw.md` only. Paste the prompt block into Agent mode. The agent walks you through MCP setup, then workspace clone, then skill generation.

**Do I need a doc ticket to start?**  
No. Give **one** Jira key — PM/PRD/epic, doc, or dev. The skill walks up to parent/epic and out to all linked tickets (PM, dev, doc, PRD, wiki). A dev ticket still pulls PM specs and doc siblings; a doc ticket still pulls the epic and dev work.

**Do I need a pre-built skill?**  
No. Run this prompt once in your docs repo to generate your team's skill. Install it, then invoke it per feature.

**Cursor only?**  
Works in any AI IDE with Agent mode, terminal, and MCP for Jira/Confluence/Git. **Cursor and Claude Code:** use Plan mode by default when asking the writer questions or showing clone approval. Other IDEs: ask conversationally if Plan mode is not available.

**What if we use Bitbucket or GitLab, not GitHub?**  
The discovery phase reads your repo for PR URL patterns and git host; the generated skill will use `gh`, GitLab MCP, or Bitbucket equivalents accordingly.
