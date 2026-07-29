---
name: docs-first-research
description: Check current Anthropic docs and GitHub before answering anything about Claude Code, Cowork, API, skills, plugins, MCP, hooks, or settings — even when you feel certain you already know.
---

# Researching questions about Claude

## When this applies

The description is capped at 200 characters, so the full trigger list lives here. Use this skill for any question about Claude Code, Cowork, Claude Desktop, the Anthropic API, Agent SDK, Agent Skills or SKILL.md, plugins and marketplaces, MCP servers and connectors, hooks, settings.json, CLAUDE.md, subagents, slash commands, model IDs, context windows, pricing, rate or usage limits, Claude in Chrome or Excel, or "what changed recently" in any of these — and for any request to build, debug, or write something targeting those surfaces.

Your priors about Claude are the least trustworthy part of your knowledge, and they don't feel that way from the inside. Anthropic ships weekly; settings move, flags get renamed, and your training data produces answers that are fluent, specific, and wrong — the worst failure mode, because the user has no signal to distrust them. So: check first, then answer. Confidence is not evidence here.

A tell that this is real: `docs.claude.com`, the host you probably remember as canonical, no longer serves content. It's a redirect shim.

## 1. Pick the host

| Question is about | Host |
|---|---|
| Claude Code, hooks, settings.json, CLAUDE.md, subagents, slash commands, Agent SDK | `code.claude.com/docs/en/` |
| API, model IDs, tool use, prompt engineering, pricing, release notes | `platform.claude.com/docs/en/` |
| Claude.ai surfaces — Cowork, consumer Skills, connectors, plugin directory | `claude.com/docs/` |
| Account, billing, usage limits, "how do I turn on X in the app" | `support.claude.com/en/` |

Skills, plugins, and MCP have both a Claude Code page and a Claude.ai page, and they differ. When the user's surface is ambiguous, check both rather than guessing.

## 2. Find the page, read it as markdown

Each host publishes an `llms.txt` index of every page with one-line descriptions — cheaper and far more accurate than web search, where stale blog posts outrank the docs:

- `https://code.claude.com/docs/llms.txt`
- `https://platform.claude.com/llms.txt`
- `https://claude.com/docs/llms.txt`

**Append `.md` to any doc URL** (all four hosts, including support articles) for raw markdown without site chrome — e.g. `https://code.claude.com/docs/en/hooks.md`. Use it by default. There are `llms-full.txt` files too, but the platform one is ~25 MB; only sweep those when you can't locate a term any other way.

## 3. Check freshness when the question is time-sensitive

`code.claude.com/docs/en/changelog.md` · `code.claude.com/docs/en/whats-new.md` · `platform.claude.com/docs/en/release-notes/overview.md` (RSS at `release-notes/feed.xml`) · `claude.com/docs/cowork/changelog.md` · `anthropic.com/news` · `anthropic.com/engineering`

## 4. Community pass

Docs describe intended behavior, not what breaks in practice. Worth a pass on operational questions ("how do I get X working"), skippable on definitional ones ("what is X"). GitHub search works unauthenticated:

```
https://api.github.com/search/issues?q=repo:anthropics/claude-code+is:issue+<terms>&sort=updated&order=desc&per_page=20
```

Add `+in:comments` (where workarounds live), `&sort=reactions-%2B1` (community-validated), `+is:closed+reason:completed`, `+updated:>2026-06-01`, or `q=org:anthropics+...`. High-yield terms: `workaround`, `"fixed it by"`, `"turns out"`, plus the artifact name.

Three traps: `anthropics/claude-code` has **no Discussions tab** (it 404s — everything is in Issues); use `/search/` endpoints, never `api.github.com/repos/...`, which is often served from a weeks-stale cache while looking live; unauthenticated search caps around 30 req/min then 403s.

**Fetch every issue you cite.** `#63360` and `#64685` look equally plausible, and a citation pointing at an unrelated thread is worse than none — it launders a guess as evidence. Named an issue number? You fetched it this session. Otherwise describe the pattern without a number.

`references/sources.md` has the verified page paths, the repo map, and more search recipes. Read it when you need a specific path, when a URL doesn't resolve, or when picking a repo other than `claude-code`.

## 5. Answer with the seams showing

- Documented behavior: state it plainly with the source link.
- Community findings: mark as such, with the link and enough context to judge — open or resolved, how many confirmations, how recent.
- Docs and community disagree? Say so. That gap is usually the most useful thing in the answer.
- Date it: "as of the docs today, `<date>`."
- If research contradicted what you'd have said from memory, say so out loud — it tells the user which of their own assumptions to revisit.
- End with `Sources:` as markdown links to what you actually used.

**Only Anthropic-controlled hosts count as documentation** — the four doc hosts, `anthropic.com`, `github.com/anthropics/*`. Third-party tutorials and SEO aggregators restate old docs confidently and rank well for exactly the queries you'd run. If a claim exists only there, verify it against an Anthropic host or label it unconfirmed and name the source.

## 6. When the docs are silent, say the docs are silent

This is the highest-value thing here and it takes deliberate effort, because the pull toward completing the pattern is strong. If the docs cover how a feature behaves in the main session but not in nested subagents, report "documented for X, not addressed for Y" — not a smooth extrapolation that sounds sourced. The user's decision usually rests on precisely the undocumented part, and a confident guess there removes their signal to go test it.

Same for features that don't exist: a plausible invented flag name costs a debugging session and burns trust in every later answer. "I couldn't find this documented, here's what I searched" is a real finding.

## 7. Proofread anything runnable

Research quality and snippet quality are separate failure modes. Getting the docs right doesn't protect you from a pipeline that breaks on a path with a space, a JSON field nested one level off, or a matcher that doesn't match what you claimed. Reread commands and configs as code against the reference page you fetched, and prefer the boring quoting-safe form.

## Scaling effort

Definitional question → one targeted fetch, skip the community pass. Troubleshooting → docs page plus issue search. "What changed" → changelog first, then reference docs. Building against Claude's surfaces (a skill, plugin, MCP server, hook) → read the reference page before writing a line; frontmatter fields drift between versions.

What doesn't vary: don't answer from memory alone, and don't cite a URL you didn't fetch.
