# Portfolio dividends skill

Refresh dividend history for stocks recorded in a portfolio workbook or Google Sheet. The skill uses official [NSE corporate actions](https://www.nseindia.com/companies-listing/corporate-filings-actions) and [BSE corporate actions](https://www.bseindia.com/corporates/corporate_act.aspx) first, then adds dividend details to the selected portfolio source.

Keep [SKILL.md](SKILL.md) in this folder. Place the folder in a skills location supported by your AI tool. Invocation syntax varies by tool; these examples show the inputs to provide:

```text
portfolio-dividends /path/to/portfolio.xlsx
portfolio-dividends /path/to/portfolio.xlsx tab="Stock Investment-RC"
portfolio-dividends https://docs.google.com/spreadsheets/d/<spreadsheet-id>/edit
portfolio-dividends help
```

Omit `tab` to process every `Stock Investment-*` tab. Use `tab="Stock Investment-<vendor>"` to process only that exact tab. If you provide both a local path and a Google Sheets URL without choosing one, the skill asks which portfolio copy to update.

## Source modes

| Source supplied | Portfolio copy updated | Other output |
| --- | --- | --- |
| Google Sheets URL | That Google Sheet only | A separate local XLSX report per vendor |
| Local `.xlsx` path | That workbook only | A backup and a separate XLSX report per vendor |

The skill does not sync the online and local portfolio copies. In Google Sheets mode, it does not edit an existing local portfolio workbook or upload an XLSX over the Sheet. An authorized, signed-in browser session is needed for online edits.

## Expected portfolio data

Each purchase tab must be named `Stock Investment-<vendor>` and include `Date`, `Stock Symbol`, and `Qty` or `Buy Qty` columns. Each nonblank stock-symbol row is a separate purchase lot. Symbols can use `NSE:CODE`, `BOM:CODE`, or `BSE:CODE`; the skill verifies less explicit codes against an exchange before using them. Sold, summary, and other non-investment tabs are not purchase sources.

The skill searches from each lot's purchase date when its `Last Dividend Check` cell is blank. On later runs, it checks from that lot's verified checkpoint, retains validated earlier events, and checks a new purchase from its own purchase date. It advances a lot's checkpoint only after its dividend details and official-source coverage have been verified.

Dividend eligibility is based on the **ex-date**, not the announcement date. For example, if you buy 100 shares in July and 50 more in November, an August ex-date uses 100 recorded shares; a December ex-date uses 150. A purchase on or after an ex-date is not counted for that event.

## Results

For each investment tab, the skill creates or refreshes `<vendor>-Dividend details` in the selected portfolio. All events for a stock appear together, one row per distinct dividend event, with ex-date, record date, INR per share, eligible recorded quantity, and a live total formula. A stock with no qualifying event gets a `No Dividend` row. Missing official-source coverage is marked `Source coverage unresolved` rather than treated as no dividend.

The vendor name is made safe for spreadsheet tab names. For example, `Stock Investment-SOIC/Others` produces `SOIC-Others-Dividend details`.

Each separate local report has `Dividend Events` and `Lookup Status` sheets. Reports are backups and audit aids; they are not synchronized portfolio copies. See [SKILL.md](SKILL.md) for the exact 11 detail columns and reporting rules.

## Interpretation

`Total dividend (INR, purchase basis)` multiplies dividend per share by recorded purchases before the ex-date. It is an estimate, not confirmed cash received. Purchase tabs alone cannot establish later sales, credited payments, or share changes from bonuses and splits. The skill flags known adjustments when they affect the estimate and asks before consulting other sources when required details are missing from the corporate-action pages.
