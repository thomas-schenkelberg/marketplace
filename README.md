# Thomas Schenkelberg - Claude Code marketplace

This repo is the **plugin marketplace** for Claude Code plugins built by Thomas Schenkelberg. Adding it once gives you access to every plugin listed below, plus anything added later.

## Status

There is no actively maintained plugin in this marketplace at the moment. `wrap-up` was archived on 29 November 2026: Claude Code now does most of that housekeeping on its own. Existing installs keep working; it gets no further updates.

## What's in here

| Plugin | License | Status | What it does |
|---|---|---|---|
| [`wrap-up`](https://github.com/thomas-schenkelberg/claude-code-wrap-up-plugin) | MIT | Archived | End-of-session housekeeping. `/wrap-up` commits touched repos and keeps each project's tracker / PRD / agent-instructions current. `/init-project` seeds those three files (`_tracker.md`, `_prd.md`, `AGENTS.md`) at project start. |

To add the marketplace: `/plugin marketplace add thomas-schenkelberg/marketplace`. New plugins, when there are any, show up in `/plugins` after `/plugin marketplace update thomas-schenkelberg`.

## Removing

```
/plugin uninstall wrap-up@thomas-schenkelberg
/plugin marketplace remove thomas-schenkelberg
```

## Author

Maintained by **thomasschenkelberg - Thomas Schenkelberg** ([LinkedIn](https://www.linkedin.com/in/thomas-schenkelberg/)), a fractional CFO who helps tech companies put AI to work in finance and operations.

## License

The marketplace manifest itself is MIT (see [LICENSE](./LICENSE)). Each plugin carries its own license - check the plugin's repo.
