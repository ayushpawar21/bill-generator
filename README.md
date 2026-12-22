# Broadband Invoice Generator

A free, offline invoice and cash receipt generator for Indian internet and broadband providers (ISPs, cable/fiber operators, local LCOs). It prints a Tally-style bill on half an A4 page (A5).

Everything runs in one HTML file in your browser. You don't need a server, an internet connection, a login or an install.

## Features

- **Tally-style layout**: bordered invoice with company header, buyer details, item table, amount in words (Indian Lakh/Crore format), declaration and an "Authorised Signatory" area.
- **Non-taxable or GST invoice**:
  - Non-Taxable (default): prints as **INVOICE / CASH RECEIPT** with no GST lines.
  - Taxable: prints as **TAX INVOICE** with SAC code (998422), CGST + SGST for the same state, or IGST for a different state, plus a tax summary table.
- **Half-page print**: A5 landscape (half of A4) or A5 portrait.
- **Units in Qty**: for example `1 Month`, `3 Months`, `1 Year`, `One Time`.
- **Plans advertisement strip**: shows your plans (speed and price) and a tagline at the bottom of every bill.
- **Plan picker**: choose a plan and item 1 fills in automatically.
- **Seal / stamp**: upload a photo of your real stamp (the white background is removed automatically), use an auto-generated round seal, or leave it blank.
- **Auto invoice numbering by financial year**: `INV/26-27/0001`, `INV/26-27/0002`, ...
- **Save bills** in the browser, then reopen or delete them later.
- **Backup / Restore** all bills as a JSON file.
- **Export to Excel** (CSV) with invoice no., date, customer, mobile, payment mode and total.
- Payment modes: Cash, UPI, Card, Cheque, Bank Transfer, Unpaid / Credit.
- Discount, previous dues and round-off.

## How to use

1. Download or clone this repository.
2. Open `index.html` in Chrome or Edge (double-click it).
3. Fill in your company details once. They are remembered for next time.
4. Fill in the customer details, choose a plan and check the preview on the right.
5. Click **Save**, **👁 Preview** or **🖨 Print**. Print also saves the bill.

### Print settings

In the browser's print dialog, use:

| Setting      | Value              |
|--------------|--------------------|
| Paper size   | A5                 |
| Margins      | None               |
| Scale        | 100%               |
| Headers and footers | Off         |
| Background graphics | On (for the plans strip colour) |

If the **Preview** tab does not open, allow pop-ups for this page in your browser.

### Adding your plans

In **Plans / Advertisement**, write one plan per line in this format:

```
Name | Speed | Price | Validity
```

Example:

```
Basic | 50 Mbps | 399 | Month
Standard | 100 Mbps | 500 | Month
Fast | 200 Mbps | 700 | Month
```

### Using your real seal

1. Stamp your seal on plain white paper.
2. Take a clear, straight photo in good light without shadows.
3. Upload it in **Asli seal ki photo**.

## Where is my data stored?

All data (bills, company details, seal image) is stored only in your browser's `localStorage` on your own computer. Nothing is uploaded anywhere.

This means:

- Bills are not visible in another browser or on another computer.
- Clearing browser data deletes your bills.
- **Take a Backup (JSON) regularly** and keep it somewhere safe. Use **Restore** to bring the bills back.

Backup files contain your customers' names, addresses and mobile numbers. Don't upload them to GitHub or share them publicly.

## Disclaimer

This tool only formats and prints bills. It is not accounting or GST-filing software. Whether you must charge GST, and which invoice format you are legally required to use, depends on your registration and turnover. Check with your CA if you are unsure.

## Contributing

Issues and pull requests are welcome. The whole app is in `index.html` (HTML, CSS and plain JavaScript, no build step and no dependencies), so you can edit it directly and refresh the browser to test.

## License

[MIT](LICENSE)
