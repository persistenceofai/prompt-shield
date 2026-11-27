# Prompt Shield ◈

**A second look for prompts.** Prompt Shield is a local-first prompt linter that spots a focused set of risky patterns, explains why they matter, and gives you a next step. It is built to be transparent: the rules are readable, the checks run in your browser, and the limits are stated up front.

![Prompt Shield interface preview](https://placehold.co/1200x720/f4f3ef/222722?text=Prompt+Shield+%E2%80%94+local+prompt+linter)

## What it checks

- Credential-like assignments (the displayed value is masked)
- Common instruction override phrases
- Requests to reveal hidden prompts, credentials, or environment data
- Broad tool and command permissions
- Prompts that process external content without a trust boundary
- Broad personal-data actions
- Consequential actions phrased to happen without confirmation
- Common jailbreak markers

Findings include severity, a line number, a short excerpt, and practical guidance. “Signal Index” is a rough prioritization aid based on matched rules; it is not a probability or a calibrated risk score.

## Run locally

Open `index.html` in a modern browser. No install, account, API key, model, or build step is needed. Load the built-in sample to explore the report.

## Privacy by design

Prompt text is analyzed in memory by `app.js`. It is not sent to a server, saved in browser storage, or included in analytics. The app makes no network requests for analysis. The stylesheet currently imports fonts from Google Fonts; remove its `@import` line for a fully offline, third-party-request-free experience.

## Scope and limitations

This is a static heuristic linter, not a security scanner, model evaluator, or guarantee that a prompt is safe. It does not understand intent, execution context, model behavior, tool implementations, or indirect prompt injection. It can miss issues and flag benign quoted examples. Keep human review in the loop, scope tool permissions separately, and avoid putting real secrets in prompts.

## Project structure

- `index.html` — interface
- `style.css` — responsive visual design
- `app.js` — local rules and report rendering

## Contributing

Useful contributions include new narrowly scoped rules with benign and risky examples, false-positive fixes, accessibility improvements, and browser testing. Keep rules explainable and avoid claiming comprehensive detection. Include a short rationale and examples with every rule change.

## License

MIT. See [LICENSE](LICENSE).


## Join the community

Join the madebylouis Discord server to chat with the community, explore services, and discuss project ideas: https://discord.gg/fMAZsuzt39
