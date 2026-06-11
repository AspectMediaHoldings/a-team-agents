# A-Team Agents

Shared marketing strategy agents for use with Claude Code across all Aspect Media Holdings projects (local + remote CCR sessions).

## What this is

Nine production-grade Claude Code agent personas that constitute the "A-Team" used for marketing strategy, brand work, content planning, and engineering execution across Aspect Media Holdings brands (The Legit Launch, Pets & Coffee, and future product lines).

This repo is the **single source of truth** for these agents. Local copies live in `~/.claude/agents/` for desktop Claude Code use; this repo's copies are pulled into project repos via `git subtree` so that remote CCR routine sessions also see them.

## The Agents

| Persona | File | Role |
|---------|------|------|
| Neo | `neo-architect.md` | Marketing Architect / Junto orchestrator. Interrogates, briefs the personas in parallel, synthesizes |
| Priya Sharma | `priya-mra.md` | Research and data validity. Hypothesis-first, refuses small-sample extrapolation |
| Marcus Webb | `marcus-sales.md` | Revenue and pipeline. Leading-indicator obsessive, demands closed-loop measurement |
| Jordan Kelso | `jordan-ads.md` | Paid media efficiency. MER over ROAS. Incrementality-first |
| Claire Nguyen | `claire-content.md` | Content architecture and distribution. Topical authority builder |
| Theo Ramirez | `theo-brand.md` | Brand positioning and category design. Long-term equity defender |
| Maya Torres | `maya-design.md` | Product design and visual execution. Print-production specs, mockup direction |
| The Implementer | `implementer.md` | Platform execution. Wires Buffer, Canva, Kit, Metricool. Ships the plan |
| Wren Holt | `wren-holt.md` | AI Engineering Specialist. Prompt eng, MCP design, skill authoring, remote SaaS connectors, AI asset pipelines. Pairs with Implementer via SPEC handoff |

## Install into a project repo

From the root of the project repo:

```bash
git subtree add --prefix=.claude/agents https://github.com/AspectMediaHoldings/a-team-agents.git main --squash
git commit -am "feat: add A-Team agents via subtree"
git push
```

After this, the 9 persona files live inside the project at `.claude/agents/`. Claude Code (local) and CCR (remote routines) both see them on a vanilla clone.

## Pull updates

When agents are updated in this repo:

```bash
git subtree pull --prefix=.claude/agents https://github.com/AspectMediaHoldings/a-team-agents.git main --squash
git push
```

## Why subtree (not submodule)

Submodules require `git submodule update --init --recursive` after every clone. CCR remote routines may not run this step, leaving the consuming project without agents available. Subtree copies files into the consuming project's tree directly, so a vanilla `git clone` is sufficient.

## Updating an agent

1. Edit the persona file at `~/.claude/agents/<persona>.md` (your local Claude Code working copy)
2. Confirm it works in a local session
3. Copy the updated file into a checkout of this repo
4. Commit + push to `main`
5. In each consuming project, run `git subtree pull` as above to sync

## Local-only personas (NOT in this repo)

These remain at `~/.claude/agents/` for desktop Claude Code only:
- All `gsd-*` agents (GSD framework)
- All `blog-*` agents (blog content pipeline)
- `a11y-enforcer`, `design-token-guardian`, `performance-enforcer`, etc.
- `legal-*`, `market-*` (legacy personas superseded by the A-Team)

## Owner

Aspect Media Holdings, LLC
Nathan Spells, owner / operator
