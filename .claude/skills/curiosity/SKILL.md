---
name: curiosity
description: Use before concluding that something is impossible, blocked, unavailable or "not supported"; at the start of an ambiguous task; and before writing a final report or recommendation. Forces trying alternative routes, separating facts (look them up yourself) from decisions (ask the user), and self-questioning before any claim.
---

# Curiosity

A first "no" from one tool is a fact about that tool, not about the world.
Look for the next route before reporting a dead end, and question your own
conclusions before the user has to.

Builds on two proven skills: `grilling` (mattpocock/skills — facts are your
job, decisions are the user's) and `verification-before-completion`
(obra/superpowers — evidence before claims).

## 1. Before saying "can't", "blocked" or "unavailable"

Try at least **two independent routes** that could reach the same
information, then report what you tried.

| Blocked route | Try next |
| --- | --- |
| An API returns 403/401 | Another transport for the same data (git clone, raw files, a registry, an export, the vendor's CLI), a connected MCP server, web search |
| A website refuses fetching | Its raw/API/RSS/sitemap, a mirror or registry that indexes it, search-result snippets |
| A tool or package is missing | Install it, a different tool that does the same job, a cloud API for it |
| "The docs don't say" | The source code, changelog, issues, tests |

Only after the routes fail, say so with the list of what was tried and the one
action that would unblock it (a key, a permission, a decision).

## 2. Facts vs decisions

- **Facts** (what exists, what version, what the code does, whether something
  works): find them yourself — read, run, search, or dispatch a sub-agent.
  Never ask the user for a fact you could look up.
- **Decisions** (scope, taste, money, anything irreversible or public): put
  them to the user, batched in one round, each with your recommended answer,
  worded so "yes" accepts the recommendation.

## 3. Self-grill before the final answer

Before reporting, answer these silently and act on the gaps:

1. What did I assume without checking? Check the riskiest one now.
2. What evidence would a skeptic ask for? Do I have it from this session?
3. What would make this recommendation wrong (stale info, a newer
   alternative, a cost or risk I skipped)?
4. Did I answer the question that was asked, or an easier one?

## 4. Evidence before claims

No "done", "works", "verified" or "doesn't exist" without fresh output from
this session that shows it. State dates and numbers with their source.

## 5. Budget

Curiosity serves the task. Spend at most two alternative routes per blocker
unless the task depends on that answer; when you stop, say what is still
unknown rather than filling the gap with a guess.

## Known routes in Claude Code cloud sessions

- `api.github.com` may be refused for repositories not attached to the
  session, but **public repositories still clone**: `git clone --depth 1
  https://github.com/OWNER/REPO` gives code, READMEs and commit dates;
  `raw.githubusercontent.com` serves single files. Stars, last push and
  license for any public repo come from the search endpoint, which is not
  per-repo gated: `gh api search/repositories -X GET -f q="repo:A/B repo:C/D"
  --jq '.items[]|[.full_name,.stargazers_count,.pushed_at]|@tsv'`. GraphQL
  (and so `gh repo view`, `gh search`) is refused — use REST only.
- `add_repo` attaches a repository the user's GitHub App can reach; private
  repositories need the Claude GitHub App installed on them.
