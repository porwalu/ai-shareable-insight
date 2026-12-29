---
name: indian-dividends
description: Research and report dividend history for one or more NSE or BSE stock codes over a rolling one-year lookback or an Indian financial-year quarter selected by date or quarter label.
---

# Indian dividend history

Use this skill when the user asks for dividend events for Indian listed stocks. Treat the user's request as inputs to the rules below; do not require a rigid command syntax.

## Inputs and help

- Accept one stock code or comma-separated stock codes. Trim spaces and preserve the codes in the output. Use the same requested exchange for all codes. Accept codes valid on that exchange, including BSE scrip codes.
- Accept `NSE` or `BSE` as the exchange, case-insensitively. Default to `NSE` when omitted.
- Accept one time input: a date in `DD-MM-YYYY` or `DD-MON-YYYY` (three-letter English month, case-insensitive), or `Q1 YYYY`, `Q2 YYYY`, `Q3 YYYY`, or `Q4 YYYY`. Reject impossible dates and ambiguous or conflicting time inputs rather than guessing.
- On `help`, `-h`, `--help`, or `?`, display the usage and examples below, then stop. If the input cannot be understood, explain which part is unclear and display the same help. If there is no stock code, say that a stock code is required, display help, and stop without a lookup.
- If an exchange name is supplied but is neither NSE nor BSE, explain the valid values, display help, and stop.

Help text:

```text
Skill: indian-dividends
Inputs: CODE[,CODE...] [NSE|BSE] [DD-MM-YYYY|DD-MON-YYYY|Q1 YYYY|Q2 YYYY|Q3 YYYY|Q4 YYYY]
Examples of inputs:
  TCS
  TCS,INFY NSE 15-08-2026
  500325 BSE Q1 2026
  help
Use your AI tool's supported method to invoke or request this skill; these examples are inputs, not tool-specific commands.
No time: rolling one year ending today.
Date: the Indian financial-year quarter containing the supplied date.
Quarter: Indian financial-year quarter; Q1 starts in April of the stated year.
```

## Date window

Use today's date in Asia/Kolkata.

| Input | Inclusive date window |
| --- | --- |
| No time input | From the same calendar date one year before today through today. |
| Single date | The full Indian financial-year quarter containing that date, including dates after the supplied date. |
| `Q1 YYYY` | 1 April–30 June of YYYY. |
| `Q2 YYYY` | 1 July–30 September of YYYY. |
| `Q3 YYYY` | 1 October–31 December of YYYY. |
| `Q4 YYYY` | 1 January–31 March of YYYY + 1. |

For a single date, map April–June to Q1, July–September to Q2, October–December to Q3, and January–March to Q4 of the financial year that began in the preceding calendar year. For example, 15-08-2026 selects Q2 2026 (1 July–30 September 2026), and 15-02-2027 selects Q4 2026 (1 January–31 March 2027). For the no-time lookback, if today's day does not exist in the previous year, use the last valid day of that month. State the resolved dates before presenting results. Use the ex-dividend date to decide whether an event falls inside the window.

## Lookup and reporting

1. Verify every code against the selected exchange. For an invalid code, report the code and exchange as invalid, skip it, and continue with the remaining codes. Never silently substitute a similar code. Distinguish an invalid code from a valid code with no dividends in the period.
2. Start with the official exchange corporate-action pages for dividend details:
   - NSE: https://www.nseindia.com/companies-listing/corporate-filings-actions (search by symbol and date).
   - BSE: https://www.bseindia.com/corporates/corporate_act.aspx (or search by security name or scrip code at https://www.bseindia.com/ and open Corporate Actions → Dividend).
   Check the selected exchange first. For a dual-listed company, check the other exchange's official corporate-action page if needed. Use current live pages for each request; this skill does not provide exchange API access.
3. Use only those official NSE and BSE corporate-action pages for the initial lookup. If an event or any requested detail (amount per share, ex-date, record date, or payment date) is missing, conflicting, or inaccessible there, identify the affected code and exact gap. Ask the user whether to explore other sources, such as original exchange filings or company announcements, and wait for their answer before using any other source or continuing the affected lookup. Ask once for all unresolved gaps when possible. Do not infer missing values or treat an inaccessible page as evidence that no dividend occurred.
4. Report the company, code, exchange, resolved date window, and a table of dividend type, amount in INR per share, ex-date, record date, payment date or announced payment deadline, and source links. Label a payment deadline as `payable by`, not as confirmed payment. If the user declines other sources, mark unverified dates `not disclosed` and explain the coverage limit.
5. If no matching event appears on the accessible official exchange pages for the full window, say `No matching dividend found on the official NSE/BSE corporate-action pages for this period` and ask whether to check other sources before concluding the lookup. Do not claim that the company paid no dividend based only on missing or inaccessible exchange data.
