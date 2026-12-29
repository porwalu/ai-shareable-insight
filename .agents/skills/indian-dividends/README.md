# Indian dividends skill

Research dividend history for one or more stocks listed on India's NSE or BSE. The skill checks exchange corporate actions and original company or exchange filings, then reports the dividend amount per share, ex-dividend date, record date, payment date when available, and source links.

## Use it in Codex

This skill is available when working in this repository. To use it across your projects, copy the `indian-dividends` folder to `~/.agents/skills/indian-dividends/`. If Codex does not show it after installation, restart Codex.

Invoke it with a stock code, an optional exchange (`NSE` or `BSE`), and an optional date or financial-year quarter:

```text
$indian-dividends TCS
$indian-dividends TCS,INFY NSE 15-08-2026
$indian-dividends 500325 BSE Q1 2026
$indian-dividends help
```

NSE is the default exchange. The skill reports invalid codes separately and continues with the remaining codes.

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
