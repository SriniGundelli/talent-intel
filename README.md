# talent-intel

A free, open source Claude Code skill that turns a role or company brief into a
**talent market map** — competitor landscape, talent pools, comp signals, and
sourcing angles — using only free/public web sources. No paid data subscriptions,
no scraping of gated platforms.

MIT licensed. Built to be forked, read end to end, and trusted.

## What it does

Give it a role and a scope (industry, geography, optionally a target/comparable
company), and it researches and produces:

- A **competitor & company landscape** — who plausibly employs people in this role today
- **Talent pools** — feeder companies, programs, and communities, with the public signal behind each claim
- **Comp signals** — directional ranges from public sources, clearly marked as estimates
- **Sourcing angles** — concrete next steps, including generated Boolean/LinkedIn X-ray search strings for you to run yourself

Output is both a readable Markdown report and a structured JSON object
(`skills/talent-intel/schema/report.schema.json`) so it can feed other tooling.

See [`examples/sample-report.md`](examples/sample-report.md) and
[`examples/sample-report.json`](examples/sample-report.json) for the shape of a
generated report. Both use fictional data.

## What it deliberately does not do

- **No LinkedIn scraping or login automation.** It generates search strings for
  you to run in your own LinkedIn session — it never logs in or scrapes on your
  behalf.
- **No named individuals.** This maps markets and pools, not people.
- **No screening on protected characteristics** or proxies for them.
- **No paid API keys required.** Runs entirely on public web search.

## Install

As a plugin, inside Claude Code:

```
/plugin marketplace add SriniGundelli/talent-intel
/plugin install talent-intel@talent-intel
```

Or copy the whole `skills/talent-intel/` folder into your project's
`.claude/skills/`. Then ask with a role brief:

> "Map the talent market for a Senior Site Reliability Engineer in fintech, remote US."

## Repo structure

```
.claude-plugin/              — plugin and marketplace manifests
skills/talent-intel/SKILL.md — the skill definition (start here to see the logic)
skills/talent-intel/schema/  — structured output shape
skills/talent-intel/templates/ — report layout
examples/                    — fictional example output (Markdown and JSON)
.github/social-preview.png   — GitHub social preview image
```

## Repo metadata

The GitHub repo description is: "MIT-licensed Claude Code skill: turns a role/company
brief into a talent market map using only free/public sources." Topics: `recruiting`,
`sourcing`, `talent-intelligence`, `claude-code`, `claude-skill`, `market-research`,
`open-source`. Update both via repo Settings (or `gh api repos/:owner/:repo` / `gh
repo edit --add-topic`) if the scope of the skill changes — keep them in sync so
search and the social card stay accurate.

## Responsible use

Reports are research aids and can be wrong or out of date. Check the sources before
acting. You are responsible for following employment, anti-discrimination, privacy
law and site terms where you operate, including when you run the search strings.

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md). Issues and PRs welcome — this is meant to
be a shared, generic tool, so contributions that keep it source-agnostic and
free-to-run are especially welcome.

## License

MIT — see [LICENSE](LICENSE).
