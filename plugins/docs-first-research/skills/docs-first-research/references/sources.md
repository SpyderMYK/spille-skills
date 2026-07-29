# Verified source map

Every URL here was fetched and confirmed live on **2026-07-29**. Treat that date as the freshness stamp — the doc *structure* has moved before and will move again, so if a path 404s, fall back to the host's `llms.txt` index rather than guessing a replacement.

## Contents

- [Host layout](#host-layout)
- [Programmatic lookup](#programmatic-lookup)
- [Claude Code — code.claude.com](#claude-code--codeclaudecom)
- [Platform & API — platform.claude.com](#platform--api--platformclaudecom)
- [Claude.ai product docs — claude.com/docs](#claudeai-product-docs--claudecomdocs)
- [Cowork](#cowork)
- [Help center & blogs](#help-center--blogs)
- [GitHub repos](#github-repos)
- [GitHub search recipes](#github-search-recipes)
- [Known traps](#known-traps)

---

## Host layout

`docs.claude.com` is **a redirect shim with no content of its own.** Docs live on three hosts, and the path shape changed from `/en/docs/...` to `/docs/en/...`:

| Old (redirects) | Current host |
|---|---|
| `docs.claude.com/en/docs/claude-code/*` | `code.claude.com/docs/en/*` (the `claude-code` segment is dropped) |
| `docs.claude.com/en/docs/*`, `/en/api/*`, `/en/release-notes/*` | `platform.claude.com/docs/en/*` |
| — | `claude.com/docs/*` (Claude.ai product: Cowork, Skills, Plugins, Connectors) |

All three return real 404s for bad paths, so a 200 is meaningful.

## Programmatic lookup

**The `.md` suffix works on every doc host, including support.claude.com.** Append `.md` to any doc URL to get raw markdown instead of HTML. This is the single most efficient way to read a page.

| URL | Size | What it is |
|---|---|---|
| `https://code.claude.com/docs/llms.txt` | ~39 KB | Index of ~150+ Claude Code pages with one-line descriptions |
| `https://platform.claude.com/llms.txt` | ~57 KB | Index of ~549 API/platform pages |
| `https://claude.com/docs/llms.txt` | ~45 KB | Index of Claude.ai docs |
| `https://code.claude.com/docs/llms-full.txt` | ~6.5 MB | Full text, all Claude Code docs |
| `https://platform.claude.com/llms-full.txt` | ~25 MB | Full text, all platform docs — expensive, last resort |
| `https://claude.com/docs/llms-full.txt` | ~1.9 MB | Full text, Claude.ai docs |
| `https://code.claude.com/docs/sitemap.xml` | 1978 entries | |
| `https://platform.claude.com/sitemap.xml` | 2762 entries | |
| `https://claude.com/docs/sitemap.xml` | 203 entries | |
| `https://support.claude.com/sitemap.xml` | — | Preferred over the help-center search box, which is an Intercom SPA and unreliable to fetch |

## Claude Code — code.claude.com

| Path (prepend `https://code.claude.com`) | Contents |
|---|---|
| `/docs/en/overview` | Entry point; surfaces = Terminal, VS Code, JetBrains, Desktop, Web |
| `/docs/en/settings` | `settings.json`; scope precedence managed > CLI > local > project > user; 100+ keys |
| `/docs/en/hooks` | Hooks **reference** — 30+ events (SessionStart, PreToolUse, PermissionRequest, SubagentStart, PostCompact, SessionEnd, …) |
| `/docs/en/hooks-guide` | Task-oriented hooks guide — a separate page from the reference |
| `/docs/en/mcp` | MCP reference for Claude Code |
| `/docs/en/mcp-quickstart` | First MCP server, step by step |
| `/docs/en/skills` | **Canonical Agent Skills page.** SKILL.md, `.claude/skills/`; custom commands have been merged into skills |
| `/docs/en/commands` | Slash-command reference: built-ins plus bundled skills/workflows |
| `/docs/en/cli-reference` | CLI commands and flags |
| `/docs/en/memory` | CLAUDE.md and auto memory |
| `/docs/en/sub-agents` | Subagents |
| `/docs/en/plugins` | Plugins and marketplaces |
| `/docs/en/agent-sdk/overview` | Agent SDK (Python + TypeScript) |
| `/docs/en/changelog` | Changelog by version |
| `/docs/en/whats-new` | Weekly digest; per-week pages e.g. `/docs/en/whats-new/2026-w29` |

Note: `/docs/en/slash-commands` returns 200 but serves byte-identical content to `/docs/en/skills` and is absent from `llms.txt`. It's a legacy alias. Cite `/docs/en/skills` for concepts and `/docs/en/commands` for the command list.

## Platform & API — platform.claude.com

| Path (prepend `https://platform.claude.com`) | Contents |
|---|---|
| `/docs/en/home` | Docs root (target of `docs.claude.com/`) |
| `/docs/en/intro` | Messages API entry point |
| `/docs/en/get-started` | Quickstart |
| `/docs/en/about-claude/models/overview` | Model list and IDs |
| `/docs/en/api/overview` | API reference entry; auth, limits, SDKs |
| `/docs/en/api/messages` | Messages endpoint reference |
| `/docs/en/agents-and-tools/tool-use/overview` | Tool use |
| `/docs/en/agents-and-tools/agent-skills/overview` | Agent Skills, API side — progressive disclosure, YAML frontmatter |
| `/docs/en/build-with-claude/prompt-engineering/overview` | Prompt engineering hub |
| `/docs/en/release-notes/overview` | Platform release notes, May 2024 onward |
| `/docs/en/release-notes/feed.xml` | RSS feed for release notes |

**Model IDs as documented on 2026-07-29:** `claude-opus-5`, `claude-sonnet-5`, `claude-fable-5`, `claude-haiku-4-5-20251001`. Re-fetch the models overview rather than reusing this line — it is the field most likely to be stale.

## Claude.ai product docs — claude.com/docs

| URL | Contents |
|---|---|
| `https://claude.com/docs/skills/overview` | Skills, consumer side |
| `https://claude.com/docs/skills/how-to` | Creating custom skills |
| `https://claude.com/docs/plugins/overview` | Plugins overview |
| `https://claude.com/docs/plugins/submit` | Submitting a plugin to the directory |
| `https://claude.com/docs/connectors/overview` | Connectors / MCP |
| `https://agentskills.io` | The open **Agent Skills standard** — cross-vendor; has its own `llms.txt` |

`claude.com/docs/llms.txt` also lists doc families that are easy to miss: `third-party/claude-desktop/*` (Cowork on Bedrock / Foundry / Vertex), `office-agents/*` (Claude for M365, Excel, Word), `claude-science/*`, `claude-tag/*`.

## Cowork

| URL | Contents |
|---|---|
| `https://claude.com/docs/cowork/overview` | Developer docs overview |
| `https://claude.com/docs/cowork/guide/dispatch` | Background tasks |
| `https://claude.com/docs/cowork/guide/plugins` | Installing plugins in Cowork |
| `https://claude.com/docs/cowork/guide/projects` | Projects |
| `https://claude.com/docs/cowork/monitoring` | OpenTelemetry usage monitoring |
| `https://claude.com/docs/cowork/changelog` | Cowork / Desktop release notes |
| `https://support.claude.com/en/collections/19667525-claude-cowork` | Help-center collection, 10 articles |
| `https://support.claude.com/en/articles/13345190-get-started-with-claude-cowork` | Get started |
| `https://support.claude.com/en/articles/14479288-claude-cowork-architecture-overview` | Architecture overview |
| `https://support.claude.com/en/articles/13364135-use-claude-cowork-safely` | Safety guidance |
| `https://claude.com/product/cowork` | Product page |

## Help center & blogs

| URL | Contents |
|---|---|
| `https://support.claude.com/en/` | Help center root; 18 categories including Claude Code, Cowork, Connectors, Claude in Chrome |
| `https://www.anthropic.com/engineering` | Engineering blog — deep dives on agent design, context management, evals |
| `https://www.anthropic.com/news` | Launches and announcements |

## GitHub repos

Verified live 2026-07-29. **Note that `anthropics/claude-code` has no Discussions tab** — it 404s.

| Repo | Issues | Discussions | What's there |
|---|---|---|---|
| `anthropics/claude-code` | Yes, 5k+ open, issue numbers past #80,000 | **No** | The richest source of user tips and workarounds. Issue tracker + docs; source is not public |
| `anthropics/skills` | Yes | **Yes** | Agent Skills as `SKILL.md` folders — document, creative, dev, enterprise. Heavy community PR traffic |
| `anthropics/knowledge-work-plugins` | Yes | No | **The Cowork plugins repo.** 11 plugins (Productivity, Sales, Support, PM, Marketing, Legal, Finance, Data, Enterprise Search, Bio Research, Plugin Management). Apache-2.0 |
| `anthropics/claude-plugins-official` | Yes, ~837 | No | Curated plugin marketplace. High issue volume = real install/config problems and fixes |
| `anthropics/claude-plugins-community` | Yes | No | Community marketplace; read-only mirror, submissions go through the plugin-directory form |
| `anthropics/claude-code-action` | Yes | **Yes** | GitHub Action for @claude in PRs. CI/auth/workflow YAML workarounds — Bedrock, Vertex, Foundry, OIDC |
| `anthropics/claude-agent-sdk-python` | Yes | No | `pip install claude-agent-sdk` — `query()`, `ClaudeSDKClient`, `@tool`, hooks |
| `anthropics/claude-agent-sdk-typescript` | Yes | No | `@anthropic-ai/claude-agent-sdk`, Node 18+ |
| `anthropics/anthropic-sdk-python` | Yes | **Yes** | API SDK. Discussions is a real Q&A venue |
| `anthropics/anthropic-sdk-typescript` | Yes | **Yes** | API SDK |
| `anthropics/claude-cookbooks` | Yes | No | Jupyter recipes; lots of user-submitted PRs |
| `anthropics/claude-quickstarts` | Yes | No | 7 projects: customer support agent, financial analyst, computer use demo, browser use, autonomous coding agent, Chat SDK |
| `anthropics/claude-ai-mcp` | Yes | **Yes** | Dedicated tracker for MCP integration with Claude — easy to overlook, high signal for connector problems |
| `anthropics/courses` | Yes | No | 5 courses. **Dormant** (last push 2025-11) — Claude 3 era, treat as historical |
| `anthropics/prompt-eng-interactive-tutorial` | Yes | No | 9-chapter tutorial. **Low activity**, Claude 3 era |
| `modelcontextprotocol/servers` | Yes | No | Only 7 reference servers remain (Memory, Git, Filesystem, Sequential Thinking, Fetch, Time, Everything). GitHub/Slack/Postgres/Redis etc. moved to `servers-archived`; users are pointed at the MCP Registry |
| `modelcontextprotocol/modelcontextprotocol` | Yes | **Yes** | The spec. Discussions is where protocol design debates happen |

Other live repos worth knowing: `cwc-workshops`, `launch-your-agent`, `code-migration-kit-with-claude-code`, `html-effectiveness`, `claude-agent-sdk-demos`, `k12-teacher-skills`, `claude-desktop-buddy` (Bluetooth API for Cowork/Desktop; issues disabled), `life-sciences`, `claude-code-security-review`.

**Renamed — old names redirect but don't cite them:**

- `anthropics/anthropic-cookbook` → `anthropics/claude-cookbooks`
- `anthropics/anthropic-quickstarts` → `anthropics/claude-quickstarts`

**Doesn't exist:** a dedicated `anthropics/cowork` repo. Cowork content lives in `knowledge-work-plugins`, `claude-desktop-buddy`, and the `claude-plugins-*` repos.

**Archived / dead:** `PySvelte`, `hh-rlhf`, `toy-models-of-superposition`, `ConstitutionalHarmlessnessPaper`, `anthropic-retrieval-demo`, `DecompositionFaithfulnessPaper`.

## GitHub search recipes

Fetchable form — the `/search/` API, unauthenticated:

```
https://api.github.com/search/issues?q=repo:anthropics/claude-code+is:issue+workaround+in:comments&sort=updated&order=desc&per_page=20
```

Modifiers:

| Goal | Add |
|---|---|
| Recent only | `+updated:>2026-06-01` |
| Resolved threads | `+is:closed+reason:completed` |
| Community-validated | `&sort=reactions-%2B1&order=desc` |
| Title only | `+<term>+in:title` |
| Whole org | `q=org:anthropics+is:issue+<term>` |

High-yield terms: `workaround`, `"fixed it by"`, `"solution:"`, `"turns out"`, plus the artifact name — `settings.json`, `CLAUDE.md`, `hooks`, `mcp`, `permissions`, `skill`.

Browser links to hand the user (these are blocked by robots.txt for fetching — don't try):

```
https://github.com/anthropics/claude-code/issues?q=is%3Aissue+<term>+sort%3Aupdated-desc
https://github.com/anthropics/claude-code/issues?q=is%3Aissue+is%3Aclosed+<term>+sort%3Areactions-%2B1-desc
https://github.com/search?q=org%3Aanthropics+<term>&type=issues&s=updated&o=desc
```

## Known traps

- **`api.github.com/repos/...` and `github.com` HTML are served from a stale cache in sandboxed environments** — observed roughly ten weeks behind, while looking entirely live. It will report old star counts and old "latest issue" numbers with no error. Always use `/search/` endpoints for anything time-sensitive.
- **No `has workaround` label exists** in `anthropics/claude-code`. Searching for it returns zero results, which reads as "no workarounds exist" rather than "that label was never created." Don't build a search around it.
- **Unauthenticated GitHub search is ~30 requests/minute** and returns 403 past the limit. Space calls out.
- **`support.claude.com/en/?q=<query>`** returns 200 but is an Intercom single-page app — it won't reliably give you server-rendered results. Use the sitemap plus the `.md` article suffix instead.
- **`docs.claude.com` URLs all still resolve via redirect**, so a link that "works" is not evidence you have the current path. Cite the destination host.
