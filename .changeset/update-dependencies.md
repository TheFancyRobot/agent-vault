---
"@fancyrobot/agent-vault": minor
---

Update all dependencies and clear every known vulnerability reported by `npm audit` and `bun audit`.

- Runtime majors: `zod` 4, `js-yaml` 5, `@toon-format/toon` 4, `web-tree-sitter` 0.27. Also `@modelcontextprotocol/sdk` 1.32 and `playwright` 1.66.
- TOON output no longer folds nested single-key objects into dotted keys (`config.resolver: x` is now a nested `config:` block), because TOON 4 removed key folding.
- Unquoted dates in frontmatter are now kept as written instead of being parsed into timestamps.
- TypeScript stays on 6.x: 7.x does not ship the JavaScript compiler API used by the source analyzer.
