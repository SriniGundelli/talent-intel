# Contributing

Thanks for considering a contribution to talent-intel.

## Ground rules

- **Stay source-agnostic.** This skill must run end to end on free/public sources
  with no paid API keys. If you want to add support for a paid data source, gate
  it behind an explicit opt-in and make sure the free path still works fully
  without it.
- **No gated-platform automation.** Don't add scraping or login automation for
  LinkedIn or similar platforms, even behind a flag. Generate search strings
  instead.
- **No named individuals.** Keep the skill scoped to market and pool level output.
- **Fair sourcing.** No filtering, ranking, or search terms based on protected
  characteristics or proxies for them.
- **No invented data in examples.** Use clearly fictional names and `example.com`
  URLs; never attach made-up figures to real companies or sites.

## Making changes

1. Fork and branch from `main`.
2. Edit `skills/talent-intel/SKILL.md` for behavior changes, `skills/talent-intel/schema/report.schema.json`
   for output shape changes, and `skills/talent-intel/templates/report.md.j2` for
   report formatting.
3. If you change the output shape, update both files in `examples/` to match
   and bump `version` in `.claude-plugin/plugin.json`.
4. Open a PR describing what changed and why.

## Reporting issues

Open a GitHub issue with the brief you gave it and what went wrong (bad research,
broken output shape, a source it shouldn't have used, etc).
