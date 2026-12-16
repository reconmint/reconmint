<div align="center">
  <img src="assets/banner.png" alt="ReconMint — Messy settlements in. Clean Tally vouchers out." width="100%" />
</div>

<h1 align="center">ReconMint</h1>

<p align="center">
  <strong>Turn messy marketplace, quick-commerce and broker settlement files into balanced, import-ready TallyPrime XML.</strong>
</p>

<p align="center">
  <a href="https://reconmint.in"><img alt="Website" src="https://img.shields.io/badge/Website-reconmint.in-0B6E5B?style=flat-square" /></a>
  <a href="https://reconmint.in/guides"><img alt="Guides" src="https://img.shields.io/badge/Guides-20%20field%20guides-C97B16?style=flat-square" /></a>
  <a href="https://www.linkedin.com/company/reconmint/"><img alt="LinkedIn" src="https://img.shields.io/badge/LinkedIn-ReconMint-0A66C2?style=flat-square&logo=linkedin&logoColor=white" /></a>
  <a href="https://www.youtube.com/@reconmint-in"><img alt="YouTube" src="https://img.shields.io/badge/YouTube-@reconmint--in-FF0000?style=flat-square&logo=youtube&logoColor=white" /></a>
</p>

---

## What is ReconMint?

ReconMint is a self-serve SaaS built in Bengaluru for Indian e-commerce sellers, restaurants, quick-commerce brands, stock traders and Chartered Accountants.

Upload a settlement report, purchase-order export or broker tradebook and download balanced TallyPrime XML in under three minutes:

- `Masters_Ledgers.xml` to create missing masters first
- `Vouchers_Import.xml` with balanced Sales, Credit Note, Journal and Receipt/Payment vouchers

Every conversion reconciles to **₹0.00 bank payout variance**, with TCS u/s 52, TDS u/s 194-O and Section 9(5) GST handled explicitly.

## Supported reports

| Category | Platforms |
| --- | --- |
| E-commerce | Meesho (GST sales, Order Payments, legacy flat CSV), Amazon settlements & MTR, Flipkart settlements, Myntra settlements |
| Food delivery & quick commerce | Zomato settlements (Section 9(5)), Swiggy payouts (Section 9(5)), Blinkit POs + settlements, Zepto POs + settlements |
| Stock brokers | Zerodha, Groww, Angel One, Upstox, ICICI Direct, HDFC Securities, Kotak Securities, Motilal Oswal, Sharekhan, 5paisa |

## What every export includes

- **Two-file TallyPrime import** — `Masters_Ledgers.xml` (All Masters) followed by `Vouchers_Import.xml` (Vouchers), split into parts for files over 5,000 vouchers
- **Zero-balance vouchers** — every Sales, Credit Note, Journal and Receipt balances to the bank payout
- **Statutory tax handling** — GST TCS u/s 52 and Income Tax TDS u/s 194-O booked as Current Assets receivables
- **Section 9(5) GST** — Zomato and Swiggy platform-paid GST excluded from restaurant Sales vouchers
- **Input GST on fees** — commission, shipping and ad fees split into base expense + 18% Input GST for GSTR-2B matching
- **Deterministic GUIDs** — SHA-256-based voucher GUIDs prevent duplicate vouchers when re-importing corrected files
- **Bill-wise FIFO option** — `ISBILLWISEON` with New Ref / Agst Ref allocations for marketplace debtor ageing
- **GST & 26AS reconciliation** — `GST_26AS_Reconciliation.csv` with HSN and place-of-supply summaries for GSTR-1 Table 7 / 12

## Free tools & guides

- [Tally XML Validator](https://reconmint.in/tally-xml-validator) — decode Tally.imp errors and validate XML before import
- [GST / TCS / TDS Calculator](https://reconmint.in/gst-tcs-tds-calculator) — fee, ITC, TCS and TDS math
- [20 field guides](https://reconmint.in/guides) — worked TallyPrime journal entries for Meesho, Amazon, Flipkart, Zomato, Swiggy, Blinkit, Zepto, brokers and CA month-end workflows

## Repositories

- [tally-xml-samples](https://github.com/reconmint/tally-xml-samples) — synthetic sample settlement, payout and tradebook CSVs for testing

## Security

Please report security issues privately to [hello@reconmint.in](mailto:hello@reconmint.in). Do not open public issues for vulnerabilities. See [SECURITY.md](SECURITY.md) for details.

## Disclaimer

ReconMint is not affiliated with Tally Solutions, Meesho, Amazon, Flipkart, Myntra, Zomato, Swiggy, Blinkit, Zepto, Zerodha or any other marketplace or broker named here. Accounting outputs are a starting point—verify rates, place of supply and tax treatment with your CA before filing.
