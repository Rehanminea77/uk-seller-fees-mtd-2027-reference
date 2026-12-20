# Velto UK Seller Fees & HMRC MTD 2027 Technical Documentation

Welcome to the open technical reference maintained by **[Velto Enterprises Ltd](https://veltoglobal.co.uk/)** (London, United Kingdom — Company No. `17249688`, UK VAT `GB 521 8479 81`). This guide documents the verified UK e-commerce fee formulas, Digital Services Tax surcharges, VAT-on-fees calculations, and HMRC Making Tax Digital (MTD) threshold logic powering the free zero-login calculator suite at **[veltoglobal.co.uk/tools/](https://veltoglobal.co.uk/tools/)**.

---

## 1. Why Standard Fee Calculators Misstate UK Seller Margins

Generic US-centric calculators frequently miss four UK-specific charges that directly erode seller net profit:

1. **UK Digital Services Tax (2% DST):** Amazon UK applies a 2% surcharge on top of referral and FBA fulfilment fees, pushing a nominal 15% referral fee to an effective **15.30%** before VAT.
2. **UK Regulatory Operating Fees:** eBay UK charges **0.35%** on business seller totals, while Etsy UK levies a **0.48% Regulatory Operating Fee** on every order.
3. **20% UK VAT on Marketplace Fees:** Non-VAT-registered UK sole traders pay 20% VAT on marketplace seller invoices as an unrecoverable cost, whereas VAT-registered limited companies reclaim input VAT on fees while remitting 1/6th of VAT-inclusive retail prices to HMRC.
4. **Gross-Income Compliance Cliffs:** HMRC assesses both the **£90,000 VAT registration threshold** and the **Making Tax Digital (MTD) Income Tax thresholds (£50,000 / £30,000 / £20,000)** on **gross qualifying turnover before expenses and marketplace fees** — never net profit.

---

## 2. 2026–2027 UK Marketplace Fee Reference Matrix

| Channel | Core UK Fee Formula | Interactive Calculator |
|---|---|---|
| **Amazon UK FBA** | Category referral % + FBA fulfilment + 2% UK DST + storage & VAT treatment | [Amazon UK FBA Profit Calculator](https://veltoglobal.co.uk/tools/amazon-uk-fba-profit-calculator/) |
| **eBay UK vs Depop UK** | eBay Business (`12.8% + £0.30 + 0.35%`) vs eBay Private (`0%`) vs Depop (`2.9% + £0.30`) | [Depop vs eBay UK Fee Comparison Calculator](https://veltoglobal.co.uk/tools/depop-ebay-uk-fee-comparison-calculator/) |
| **Etsy UK** | `6.5%` transaction + `4% + £0.20` Etsy Payments + `0.48%` Regulatory Fee + `$0.20` listing + optional Offsite Ads | [Etsy UK Fee Calculator](https://veltoglobal.co.uk/tools/etsy-uk-fee-calculator/) |
| **Vinted Pro UK** | `0%` seller commission with UK Self Assessment, £1,000 allowance & MTD tracking | [Vinted Pro Tax & Profit Calculator UK](https://veltoglobal.co.uk/tools/vinted-pro-tax-profit-calculator-uk/) |
| **TikTok Shop UK** | `9%` standard UK commission (`5%` electronics) or `1.8%` eligible introductory rate | [TikTok Shop UK Fee Calculator](https://veltoglobal.co.uk/tools/tiktok-shop-fee-calculator-uk/) |
| **Whatnot UK** | `8%` live commission (`4%` coins/electronics) + `2.9% + £0.30` on total incl. shipping | [Whatnot Fee Calculator UK & US](https://veltoglobal.co.uk/tools/whatnot-fee-calculator-uk-us/) |
| **Temu UK Local** | UK local fulfilment margin & returns buffer calculator | [Temu Seller Profit Calculator](https://veltoglobal.co.uk/tools/temu-seller-profit-calculator/) |
| **China-to-UK Imports** | UK HS tariff duty + Postponed VAT Accounting (PVA) + £135 import rule | [UK Import Duty & VAT Calculator](https://veltoglobal.co.uk/tools/uk-import-duty-vat-china-to-uk-calculator/) |

---

## 3. HMRC Making Tax Digital (MTD) & Side-Hustle Thresholds

- **6 April 2026:** Mandatory quarterly MTD digital updates for sole traders and landlords with **> £50,000** combined gross qualifying income.
- **6 April 2027:** Mandatory expansion to **> £30,000** combined gross qualifying income — check your cohort instantly with the [UK MTD April 2027 Threshold Calculator](https://veltoglobal.co.uk/tools/uk-mtd-april-2027-threshold-calculator/) and read the full [MTD April 2027 £30,000 Guide](https://veltoglobal.co.uk/tools/making-tax-digital-april-2027-30000-guide/).
- **6 April 2028:** Scheduled expansion to **> £20,000** gross qualifying income.
- **Joint Property Landlords:** Rental income splits across co-owners determine individual MTD qualification — verify with the [MTD for Landlords Joint Property Calculator](https://veltoglobal.co.uk/tools/mtd-for-landlords-joint-property-calculator/).
- **£1,000 Trading Allowance & DAC7:** UK marketplaces report seller totals to HMRC once a seller reaches **30+ annual sales or > €2,000** — verify tax filing obligations using the [HMRC £1,000 Side Hustle Allowance Calculator](https://veltoglobal.co.uk/tools/hmrc-side-hustle-1000-allowance-calculator/) and [HMRC DAC7 Reporting Guide](https://veltoglobal.co.uk/tools/hmrc-dac7-side-hustle-reporting-guide-uk/).
- **£90,000 UK VAT Cliff:** Track rolling 12-month taxable turnover against the statutory threshold in the [UK VAT £90,000 Threshold Guide](https://veltoglobal.co.uk/tools/uk-vat-90000-threshold-guide-online-sellers/).

---

## 4. Methodology & Verification

All fee formulas are verified directly against official HMRC guidance and UK marketplace seller fee schedules. See our complete calculation methodology at [https://veltoglobal.co.uk/tools/methodology/](https://veltoglobal.co.uk/tools/methodology/).


---

## 5. 2027 8-Platform UK Fee & HMRC MTD Benchmark Study (Open CSV Dataset)

Full 32-row worked benchmark across £15, £30, and £60 price tiers (Non-VAT & UK VAT-registered): **[2027 UK Marketplace Seller Fees & HMRC MTD Cost Benchmark Study](https://veltoglobal.co.uk/tools/uk-marketplace-seller-fees-2027-benchmark-study/)** | **[Download CC BY 4.0 CSV](https://veltoglobal.co.uk/tools/datasets/uk-marketplace-fees-2027-benchmark.csv)**.

| UK Marketplace (2027) | £30 Effective Fee | £30 Net Profit (Non-VAT) | Net Profit at £30K MTD Limit (£15 AOV) | VAT Margin Drop (£90K Cliff) |
|---|---|---|---|---|
| **Vinted Pro UK** | £0.00 (0.0%) | £17.60 (58.7%) | £17,200 | −9.8 pts |
| **Depop UK** | £1.17 (3.9%) | £16.43 (54.8%) | £15,740 | −9.8 pts |
| **Whatnot UK** | £4.40 (14.7%) | £13.20 (44.0%) | £12,340 | −7.3 pts |
| **Temu Local UK** | £2.88 (9.6%) | £11.52 (38.4%) | £7,920 | −6.4 pts |
| **TikTok Shop UK** | £3.24 (10.8%) | £11.16 (37.2%) | £7,560 | −6.2 pts |
| **Etsy UK (No Offsite Ads)** | £4.38 (14.6%) | £10.02 (33.4%) | £5,980 | −5.6 pts |
| **eBay UK Business** | £4.97 (16.6%) | £9.43 (31.4%) | £5,480 | −5.2 pts |
| **Amazon UK FBA** | £8.93 (29.8%) | £8.82 (29.4%) | £5,160 | −4.9 pts |


## Verified 2027 Companion Research Portals, Slide Decks & Reference Mirrors

Open-access companion portals, vector benchmark decks, and HMRC Making Tax Digital April 2027 briefings maintained by Velto Global (Velto Enterprises Ltd, London, UK Co. 17249688):

- [Speaker Deck — 2027 UK Marketplace Fees Benchmark Slide Deck](https://speakerdeck.com/veltoglobal/velto-uk-marketplace-fees-2027-benchmark)
- [Hugging Face Space — Interactive 2027 UK Seller Fees Matrix](https://khalidkhn-uk-seller-fees-2027.static.hf.space/)
- [Firebase Hosting — UK Seller Profit & HMRC MTD April 2027 Reference](https://velto-uk-seller-2027.web.app/)
- [Cloudflare Pages — HMRC MTD April 2027 £30,000 Guide](https://velto-uk-mtd-2027-guide.pages.dev/)
- [Cloudflare Workers — UK VAT £90,000 & China-to-UK PVA Guide](https://velto-uk-vat-pva-2027.khalidkhan543.workers.dev/)
- [PythonAnywhere — UK Seller Unit-Economics Reference App](https://veltoglobaluk.pythonanywhere.com/)
- [Stormkit — 2027 UK Reseller Margin, DAC7 & Import Duty Handbook](https://velto-uk-reseller-2027.stormkit.dev/)
- [Framer — Velto Global 2027 UK Seller Hub](https://velto-uk-seller-hub.framer.website/)
- [Tiiny.site — Amazon UK FBA vs Etsy UK 2027 Estimator](https://velto-uk-fba-etsy-estimator.tiiny.site/)
- [Wix Editorial — 2027 UK Online Seller Margin Benchmarks](https://khalidkhn13.wixsite.com/velto-uk-seller-tool/post/2027-uk-online-seller-margin-benchmarks-amazon-fba-vs-etsy-ebay-tiktok-shop-and-vinted-pro)
- [Tumblr — 2027 UK Online Seller Margin & HMRC MTD Briefing](https://www.tumblr.com/veltoglobaluk/836536487276347392/2027-uk-online-seller-margin-hmrc-making-tax)
- [Mataroa Blog — UK VAT £90,000 vs HMRC MTD £30,000 Accounting Guide](https://veltoglobal.mataroa.blog/blog/uk-vat-90000-vs-hmrc-mtd-30000-gross-turnover-accounting-for-online-marketplace-sellers/)
- [Notepin — HMRC MTD April 2027 Joint-Property & Online Sellers Brief](https://veltoglobaluk.notepin.co/)
- [Graph.org — 2027 UK Reseller Margin Analysis](https://graph.org/2027-UK-Reseller-Margin-Analysis-Vinted-Pro-Depop-eBay-Business-and-Etsy-UK-12-20)
- [Write.as — Minimalist 2027 UK Marketplace Fee Research Brief](https://write.as/byl9nda6r64vc.md)
- [Padlet — 2027 UK Marketplace Fees & HMRC MTD Resource Board](https://padlet.com/khalidkhn13/velto-global-2027-uk-marketplace-fees-hmrc-mtd-resource-boar-s026ki8lbbb28pz4cxoi)
- [Taplink — Velto Global UK Seller Tools Hub](https://veltoglobaluk.taplink.bio/)
- [mmm.page — Velto Global Visual Resource Canvas](https://veltoglobaluk.mmm.page/)
- [StackBlitz — Velto Global Publisher Profile](https://stackblitz.com/@veltoglobaluk)
- [500px — Velto Global Brand Profile](https://500px.com/p/veltoglobaluk)
