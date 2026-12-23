# Broadband Bill Generator

A free, offline invoice and cash receipt generator for Indian internet and broadband providers (ISPs, cable/fiber operators, local LCOs). It prints a Tally-style bill on half an A4 page (A5).

Everything runs in one HTML file in your browser. You don't need a server, an internet connection, a login or an install.

**[▶ Try the live demo](https://YOUR-USERNAME.github.io/broadband-bill-generator/?demo=1)** · [Open empty](https://YOUR-USERNAME.github.io/broadband-bill-generator/) · [Download](https://github.com/YOUR-USERNAME/broadband-bill-generator/archive/refs/heads/main.zip)

![How it works](docs/demo.gif)

## Screenshots

**Cash receipt (non-taxable)**, the default:

![Cash receipt](docs/bill-cash-receipt.png)

**GST tax invoice**, with CGST + SGST and a tax summary:

![GST tax invoice](docs/bill-gst-invoice.png)

**The app**: fill in the form on the left, and the bill on the right updates as you type:

![App screen](docs/screenshot-app.png)

## Quick start (2 minutes)

1. Open the [live demo](https://YOUR-USERNAME.github.io/broadband-bill-generator/?demo=1), or download the ZIP and double-click `index.html`.
2. Click **🎯 Demo Data** to see a filled sample bill.
3. Replace the sample with your own details:
   - **Aapki Company (ISP)**: your business name, address, phone and UPI. You only do this once, because it's remembered.
   - **Plans / Advertisement**: your plans, one per line.
   - **Customer**: name, customer ID, address and mobile.
   - **Items**: pick a plan from **Plan chuno**, or type your own item.
4. Click **🖨 Print**. The bill is saved automatically and printed on A5.

The labels in the app are in Hinglish (Hindi in English letters), for example *Aapki Company* (your company) and *Plan chuno* (choose a plan).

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

- If a bill has too much content, the font shrinks automatically so it still fits on one A5 page.

## How to use

| Button | What it does |
|---|---|
| 🖨 Print | Saves the bill and opens the print dialog |
| 👁 Preview | Opens the bill alone in a new tab |
| Save | Saves the bill to the **Saved Invoices** list |
| New | Clears the customer and starts the next invoice number |
| 🎯 Demo Data | Fills a sample customer so you can see how a bill looks |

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

### Pre-filled links

You can fill any field from the URL. This is handy for a bookmark or a shared link:

```
index.html?demo=1                      sample bill
index.html?demo=1&taxMode=yes          sample GST tax invoice
index.html?orient=port                 A5 portrait
index.html?cName=Rahul%20Sharma&cPhone=9876543210
```

Values from the URL are only shown. They are saved when you click **Save** or **Print**.

## Host your own live demo (GitHub Pages)

1. Push this repository to GitHub.
2. Go to **Settings → Pages**.
3. Under **Build and deployment**, set **Source** to *Deploy from a branch*, choose the `main` branch and the `/ (root)` folder, then click **Save**.
4. After a minute your site is live at `https://YOUR-USERNAME.github.io/broadband-bill-generator/`.

Each visitor's bills stay in their own browser. Nobody can see anyone else's data.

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
