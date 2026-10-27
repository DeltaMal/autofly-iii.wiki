# Autofly III

Autofly III is a small fork of [Firefly III](https://github.com/firefly-iii/firefly-iii) that adds automation for short-term, paycheck-to-paycheck tracking. It is not a replacement for Firefly III and is not affiliated with the Firefly III project.

## What it adds

- **Bank email import.** Reads bank alert emails (FNB first) from Gmail and creates the transactions. It's configured in the UI, not a config file.
- **Statement import with auto-recon.** Upload a bank statement. Autofly matches it against your transactions, imports what the emails missed (fees, interest) and marks the matched ones reconciled.
- **Custom pay periods.** Salary-day cycles, such as the 25th to the 24th moved off weekends. Firefly uses them everywhere it uses a view range.
- **MCP (planned).** An MCP server, so AI assistants can query and automate your Firefly data.

## How it stays close to Firefly III

- All custom code lives under `ext/`. Names inside the code stay Firefly III's.
- Upstream files change only through one-line hooks marked `CUSTOM(ext)`, listed in `ext/UPSTREAM_TOUCHPOINTS.md`.
- Only upstream release tags are merged in, so Firefly III fixes keep flowing in.

## Docs and support

- Firefly III's own documentation applies: <https://docs.firefly-iii.org>.
- The fork's specs are in [`ext/docs/`](https://github.com/DeltaMal/autofly-iii/tree/ext/ext/docs).
- Please report Firefly III bugs to [Firefly III](https://github.com/firefly-iii/firefly-iii), not here.

## License

AGPL-3.0, the same as Firefly III. The original code is copyright James Cole and the Firefly III contributors.
