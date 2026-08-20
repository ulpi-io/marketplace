<div align="center">

# ULPI Marketplace

**One catalog. Two harnesses. Plugins that stay in their own repos.**

A plugin marketplace for **Claude Code** and **Codex** — every plugin is referenced by URL, so each
one lives and ships from its own repository. Nothing is vendored or duplicated here.

[![Claude Code](https://img.shields.io/badge/Claude_Code-plugins-D97757)](https://github.com/ulpi-io/marketplace)
[![Codex](https://img.shields.io/badge/Codex-plugins-000000)](https://github.com/ulpi-io/marketplace)
[![License: MIT](https://img.shields.io/badge/License-MIT-3B82F6)](#license)

</div>

---

## Plugins

| Plugin | What it does | Repo |
|:--|:--|:--|
| **`handoff`** | Hand off a **build** or **review** to another one-shot headless agent — Codex, Grok, Kiro, Claude, opencode, or Cursor — over a single uniform, fail-closed contract. | [ulpi-io/plugin-handoff](https://github.com/ulpi-io/plugin-handoff) |
| **`autonomous-engineering`** | The software-delivery lifecycle as **autonomous, loop-driven phases** — spec → plan → build → simplify → test → review → performance → ship — with fail-closed gates, deterministic enforcement hooks, and a self-improving learn/map loop. | [ulpi-io/skills-autonomous-engineering](https://github.com/ulpi-io/skills-autonomous-engineering) |
| **`browse`** | Drive live websites and native apps, capture reusable **QA flows**, handle protected sites with camoufox, and run rendered **SEO, AEO, and GEO** audits. | [ulpi-io/plugin-browse](https://github.com/ulpi-io/plugin-browse) |
| **`launch-on`** | Build **buyer-ready listings** across G2, Capterra, Trustpilot, AlternativeTo, SourceForge, TrustRadius and dozens more directories, then run grounded launches on **Product Hunt, Hacker News, X, and LinkedIn**. | [ulpi-io/plugin-launch-on](https://github.com/ulpi-io/plugin-launch-on) |

---

## Install

### <img src="https://img.shields.io/badge/-Claude_Code-D97757?style=flat-square" height="18"/> Claude Code

```bash
/plugin marketplace add ulpi-io/marketplace
/plugin install handoff@ulpi
/plugin install autonomous-engineering@ulpi
/plugin install browse@ulpi
/plugin install launch-on@ulpi
```

### <img src="https://img.shields.io/badge/-Codex-000000?style=flat-square" height="18"/> Codex

```bash
codex plugin marketplace add ulpi-io/marketplace
codex plugin add handoff@ulpi
codex plugin add autonomous-engineering@ulpi
codex plugin add browse@ulpi
codex plugin add launch-on@ulpi
```

> Each plugin resolves straight from its own repo — updating a plugin means pushing to *its*
> repository, not to this one.

---

## How it works

This repo is **only a catalog**. Two manifests point at the plugin repos by git URL:

```
.claude-plugin/marketplace.json     → Claude Code catalog
.agents/plugins/marketplace.json    → Codex catalog
```

Both use the portable `{ "source": "url", "url": "https://github.com/ulpi-io/<plugin>.git" }`
form, so a plugin repo is referenced — never copied.

**Adding a plugin** = add its repo, then one URL entry in each manifest. That's it.

```jsonc
// .agents/plugins/marketplace.json  (Codex)      ·      .claude-plugin/marketplace.json  (Claude Code)
{ "name": "my-plugin",
  "source": { "source": "url", "url": "https://github.com/ulpi-io/my-plugin.git" },
  "policy": { "installation": "AVAILABLE", "authentication": "ON_USE" },
  "category": "Developer Tools" }
```

---

## License

MIT © [ulpi.io](https://github.com/ulpi-io)
