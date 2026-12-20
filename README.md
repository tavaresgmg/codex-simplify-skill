# Simplify

A Codex skill for reviewing and refactoring existing code. Run an audit to get findings, or ask for small edits that preserve current behavior.

[Install](#install) · [Examples](#examples) · [Skill definition](SKILL.md) · [License](LICENSE)

![Illustrative TypeScript diff replacing a Boolean branch with the same comparison](docs/images/overview.webp)

## Install

Clone this repository into your local skills directory and start a new Codex session.

```sh
git clone https://github.com/tavaresgmg/codex-simplify-skill.git ~/.codex/skills/simplify
```

## Examples

| Request | Scope |
| --- | --- |
| `$simplify` | Review the current diff and apply safe refactors. |
| `$simplify src/booking.ts` | Limit changes to a single file. |
| `$simplify audit src/api/ without editing` | Report findings and leave the files untouched. |

In the example above, the original function returns a Boolean on both branches. Returning the comparison directly preserves the result, including when the number of bookings equals the limit. The illustration uses a fictitious file.

## How it works

1. **Scope** — detect target files (user-specified, directory, repo, or git diff)
2. **Context** — batch-read project standards, target files, and dependencies
3. **Analysis** — structural complexity, code smells, convention consistency
4. **Plan** — confidence scoring (0-100) with decision gates
5. **Refactoring** — atomic edits in priority order with stop-loss on failures
6. **Verification** — run lint, type checks and tests
7. **Report** — structured summary with metrics and flagged future items

## Project files

- [SKILL.md](SKILL.md) defines scope, confidence thresholds and verification steps.
- [agents/openai.yaml](agents/openai.yaml) provides the display name and user-facing prompt.

## Requirements

Use Git and a Codex environment with skills enabled. Parallel analysis is optional.

## License

[MIT](LICENSE)
