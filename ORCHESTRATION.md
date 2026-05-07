# Orchestration Sketch — Jira → Deployed Code, Wiki-Backed

A first-pass design for applying the LLM Wiki pattern to the team's delivery pipeline.
The wiki is the **shared knowledge substrate**; specialist agents at each pipeline stage
read from it and write back into it. Quality stops depending on which dev/assistant ran
the prompt — every agent works from the same evolving source of truth.

## 1. Pipeline stages and wiki interactions

Each stage is an event-triggered agent run. Each agent has a narrow job, a defined set
of wiki pages it reads, and a defined set of pages it writes back.

| Stage | Trigger | Agent | Reads from wiki | Writes to wiki | Human gate |
|---|---|---|---|---|---|
| 1. Story → Plan | Jira story moves to "Ready for plan" | `planner` | `entities/`, `adrs/`, similar `plans/`, `concepts/`, `rubrics/planning.md` | `stories/<KEY>.md`, `plans/<KEY>.md` | Plan review |
| 2. Plan → Code | Plan approved | `coder` | `plans/<KEY>.md`, `entities/` for touched modules, `concepts/` patterns, `rubrics/code.md` | PR description, draft updates to `entities/` (queued, applied post-merge) | PR opened |
| 3. PR → Review | PR opened / pushed | `reviewer` (fan-out: security, perf, architecture, style) | `rubrics/review.md`, `defects/`, `adrs/` the diff may touch | Inline PR comments; on merge → `reviews/<PR#>.md` | PR approval |
| 4. Merge → Dev validation | Merge to `dev` | `validator` | `runbooks/validate.md`, `concepts/e2e-flows.md`, feature→test map | `validations/<PR#>.md`; on failure → `defects/<incident>.md` | Promote to prod |
| Cross-cut. Ingest | Post-merge | `ingestor` | merged diff + PR thread + validation report | updates to `entities/`, `concepts/`, append to `log.md`, refresh `index.md` | — |
| Cross-cut. Lint | Nightly / weekly | `linter` | whole wiki | proposed edits as a PR against the wiki repo | Wiki maintainer |

## 2. Tentative wiki layout

```
/CLAUDE.md          # schema + conventions + per-stage workflows (the contract)
/index.md           # catalog of all pages, by category
/log.md             # chronological, append-only
/entities/          # services, modules, key classes — one page each
/concepts/          # domain concepts, patterns, idioms, e2e flows
/adrs/              # architecture decisions, status-tagged
/runbooks/          # deploy, validate, rollback, on-call
/rubrics/           # planning / code / review / test rubrics
/defects/           # defect patterns + post-mortems (drives review agent)
/stories/           # one page per Jira story, links to plan + PR
/plans/             # low-level implementation plans
/reviews/           # distilled review summaries (after merge)
/validations/       # dev validation reports
/sources/           # raw sources: Slack threads, transcripts, customer calls
```

The split between **stable knowledge** (`entities/`, `concepts/`, `adrs/`,
`rubrics/`, `runbooks/`, `defects/`) and **per-delivery artifacts**
(`stories/`, `plans/`, `reviews/`, `validations/`) is deliberate. Stable
pages compound; delivery artifacts accumulate but mostly get queried, not
edited. The compounding happens when `ingestor` lifts learnings from
delivery artifacts into the stable layer.

## 3. Orchestration model

Two choices, leaning toward a hybrid:

- **External triggers** (Jira webhooks, GitHub Actions on PR events, CI hooks) launch
  a fresh agent session per stage. Stateless, observable, easy to retry.
- **Each agent session** is a Claude Code (or equivalent) run with:
  - Wiki repo cloned at known state
  - `CLAUDE.md` as the system prompt contract
  - Stage-specific tool allowlist (planner doesn't need merge perms; coder does)
  - A scoped writeback: agent opens a PR against the wiki repo, never force-pushes

This keeps the wiki itself versioned and reviewable. Wiki updates flow through git
just like code — branches, PRs, history.

```
                ┌─────────────┐
   Jira ───────▶│  planner    │──▶ wiki PR (story+plan pages)  ──▶ human review
                └─────────────┘
                       │
                       ▼ approved
                ┌─────────────┐
                │   coder     │──▶ code PR  +  queued entity-page edits
                └─────────────┘
                       │
                       ▼ PR opened
                ┌─────────────┐
                │  reviewer   │──▶ inline review comments
                └─────────────┘  (fan-out: security/perf/arch/style)
                       │
                       ▼ merged
                ┌─────────────┐
                │  validator  │──▶ validation report page
                └─────────────┘
                       │
                       ▼ post-merge
                ┌─────────────┐
                │  ingestor   │──▶ updates entities/concepts/log/index
                └─────────────┘
```

## 4. How the success metrics map

- **Median story → merged PR**: planner + coder remove the largest manual blocks;
  reviewer pre-empts review rounds.
- **% of merged code drafted by AI**: coder writes the bulk; humans steer plans
  and resolve review escalations.
- **Review cycles per PR**: reviewer enforces `rubrics/review.md` + flags `defects/`
  patterns *before* humans look. Coder also self-reviews against the same rubric.
- **Post-merge defect rate**: every escaped defect feeds back as a `defects/` entry,
  which reviewer reads on every future PR. The system learns.
- **Dev validation time**: validator runs from `runbooks/validate.md` automatically;
  feature→test map keeps it scoped, not full-suite.

## 5. Open questions before we commit to a layout

1. **Source-of-truth boundaries.** Code lives in product repos; the wiki lives
   here. Do `entities/` pages stay in this repo, or do per-service wiki shards
   live next to each service repo and get aggregated? (Trade-off: discoverability
   vs. drift.)
2. **Plan format.** What does a "good" low-level plan look like for your team?
   (Step list? File-level diffs? Tests-first? This becomes `rubrics/planning.md`.)
3. **Reviewer fan-out vs. single agent.** Multiple specialist reviewer agents
   producing distinct review threads, or one reviewer that covers all axes?
4. **Wiki write authority.** Do agents push directly to `main` of the wiki, or
   always via PR with a human gate? (Recommend PR for the first 4–6 weeks, then
   revisit.)
5. **Bootstrapping.** Where does the first content come from — ingest the last
   N merged PRs and the existing ADRs/runbooks? Schedule a one-off seed run.
6. **Tooling depth.** Start with `index.md` only; add `qmd` or similar local
   search once page count > ~150.

## 6. Suggested next steps

1. Resolve Q1 + Q4 above — they shape the repo topology.
2. Draft `CLAUDE.md` (the schema + per-stage workflows). This is the contract.
3. Stub the directory layout with empty `README.md` per folder explaining intent.
4. Pick one stage to pilot end-to-end — recommend **reviewer**, since it has the
   clearest ROI (review cycles, defect rate) and the smallest blast radius.
5. Seed `defects/` and `rubrics/review.md` from a handful of recent PRs.
6. Run reviewer on the next 5 PRs, measure, iterate.
