# Indian dividends skill

Research dividend history for one or more stocks listed on India's NSE or BSE. The skill checks exchange corporate actions and original company or exchange filings, then reports the dividend amount per share, ex-dividend date, record date, payment date when available, and source links.

## Install and use

For an AI tool that supports `SKILL.md` skills, place this `indian-dividends` folder in a skills location that the tool reads. Keep [SKILL.md](SKILL.md) at the root of the folder. The installation path and explicit invocation syntax depend on the tool. For example:

| Tool | Project location | Personal location | Explicit invocation |
| --- | --- | --- | --- |
| Codex | `.agents/skills/indian-dividends/` | `~/.agents/skills/indian-dividends/` | `$indian-dividends TCS` |
| Claude Code | `.claude/skills/indian-dividends/` | `~/.claude/skills/indian-dividends/` | `/indian-dividends TCS` |

The skill accepts a stock code, an optional exchange (`NSE` or `BSE`), and an optional date or financial-year quarter. These are example inputs, independent of invocation syntax:

```text
TCS
TCS,INFY NSE 15-08-2026
500325 BSE Q1 2026
help
```

NSE is the default exchange. The skill reports invalid codes separately and continues with the remaining codes.

## Copy-paste prompt

For an AI tool without skill support, replace the placeholders and send this as a normal prompt:

```text
Find dividend history for {stock codes, comma separated}. Exchange: {NSE or BSE; default NSE}. Period: {optional date or Q1/Q2/Q3/Q4 YYYY}. If no period is given, search from the same date one year ago through today in Asia/Kolkata. A date (DD-MM-YYYY or DD-MON-YYYY) selects its full Indian financial-year quarter: Q1 Apr–Jun, Q2 Jul–Sep, Q3 Oct–Dec, Q4 Jan–Mar. A quarter label such as Q1 2026 refers to the financial year starting in 2026. Include events by ex-dividend date. Verify stock codes and dividend details against the selected exchange's corporate actions and original company or exchange filings. Note invalid codes and continue with valid ones. Report company, code, resolved date window, dividend type, INR per share, ex-date, record date, payment date or announced payout date, and source links. Mark unverified dates as not disclosed; do not treat announced payment as confirmed.
```

## Date selection

| Input | Period searched |
| --- | --- |
| No date or quarter | Rolling year ending today, using the Asia/Kolkata date |
| Single date, such as `15-08-2026` | Full financial-year quarter containing the date; this example selects 1 July–30 September 2026 |
| `Q1 YYYY` | 1 April–30 June of YYYY |
| `Q2 YYYY` | 1 July–30 September of YYYY |
| `Q3 YYYY` | 1 October–31 December of YYYY |
| `Q4 YYYY` | 1 January–31 March of YYYY + 1 |

The skill uses the **ex-dividend date** to decide whether an event belongs in the selected period. Results for a current or future quarter reflect the official information available when you run the skill.

See [SKILL.md](SKILL.md) for the complete input and reporting rules.
