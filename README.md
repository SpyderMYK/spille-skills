# spille-skills

A Claude Code plugin marketplace. One plugin so far.

## docs-first-research

Makes Claude check the current Anthropic docs and GitHub issues before answering
questions about Claude Code, Cowork, the API, Agent Skills, plugins, MCP, hooks,
or `settings.json` — instead of answering from training data, which goes stale
fast and produces answers that are fluent, specific, and wrong.

It knows the current doc host layout (`docs.claude.com` is now just a redirect
shim), uses each host's `llms.txt` index instead of web search, reads pages as
raw markdown via the `.md` suffix, and does a GitHub issue pass for anything
operational. `references/sources.md` has a verified map of doc paths, repos, and
search recipes.

## Install

```
/plugin marketplace add YOUR-GITHUB-USERNAME/spille-skills
/plugin install docs-first-research@spille-skills
/reload-plugins
```

Then either ask a Claude-related question and let it trigger on its own, or
invoke it directly:

```
/docs-first-research how do hooks handle SessionEnd?
```

## Updating

Bump `version` in both `.claude-plugin/marketplace.json` and
`plugins/docs-first-research/.claude-plugin/plugin.json`, then push. Installed
users pick it up with:

```
/plugin marketplace update spille-skills
```

## Layout

```
.claude-plugin/marketplace.json          # catalog
plugins/docs-first-research/
├── .claude-plugin/plugin.json           # plugin manifest
└── skills/docs-first-research/
    ├── SKILL.md
    └── references/sources.md            # verified doc/repo map
```

## Note on freshness

`references/sources.md` carries a "verified live on" date stamp. The doc
structure has moved before and will move again — when a path 404s, fall back to
the host's `llms.txt` index rather than guessing a replacement.
