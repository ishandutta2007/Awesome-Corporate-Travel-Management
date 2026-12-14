<p align="center">
  <img src="assets/banner.svg" alt="Awesome Corporate Travel Management — Business Travel Booking, Policy Compliance, Duty of Care & Expense Automation" width="100%" />
</p>

<p align="center">
  <a href="https://github.com/ishandutta2007/Awesome-Awesome-Awesome"><img src="https://img.shields.io/badge/Awesome-%E2%9C%94-blueviolet?style=flat-square&logo=github" alt="Awesome"/></a>
  <a href="https://discord.gg/jc4xtF58Ve"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" /></a>
  <a href="https://github.com/ishandutta2007/Awesome-Corporate-Travel-Management/stargazers"><img src="https://img.shields.io/github/stars/ishandutta2007/Awesome-Corporate-Travel-Management?style=flat-square&color=gold" alt="GitHub_Stars" /></a>
  <a href="https://github.com/ishandutta2007/Awesome-Corporate-Travel-Management/pulls"><img src="https://img.shields.io/badge/PRs-welcome-brightgreen.svg?style=flat-square" alt="PRs Welcome" /></a>
  <a href="https://github.com/ishandutta2007"><img alt="GitHub followers" src="https://img.shields.io/github/followers/ishandutta2007?label=Follow" /></a>
</p>

# ✈️ Awesome Corporate Travel Management

## 🌍 Top Corporate Travel Management, Business Travel & Expense Automation Ecosystem

**Curated List of SaaS Corporate Travel Platforms & Open-Source GitHub Projects**  
*Focused on Business Travel Booking, Travel Policy Compliance, Duty of Care, Itinerary Tracking, Corporate Cards & Automated Travel Expense Management*  

**Last updated: December 2026**

This repository tracks the leading **SaaS corporate travel management platforms** and **open-source GitHub projects** for **Business Travel Management**. These tools streamline corporate flight, hotel, rail, and ground transportation bookings, enforce dynamic travel spend policies and pre-trip approvals, track traveler duty-of-care locations, and automate per-diem and receipt reconciliation.

**Leading SaaS Platforms** include SAP Concur, Rippling Travel, Navan, Ramp Travel, Egencia, Brex Travel, TravelPerk, Spotnana, Capital One Business Travel (formerly Lola.com), and AmTrav.

**Open-Source Emphasis**: Dedicated open-source corporate-TMC-only repositories are uncommon due to airline GDS/NDC ticketing accreditation; therefore, this section highlights open-source workflow automation (`n8n`), BI & spend analytics (`Apache Superset`, `Metabase`), ERP travel & expense modules (`Odoo`, `ERPNext`), receipt/document engines (`Paperless-ngx`), self-hosted itinerary & location trackers (`Dawarich`, `AdventureLog`, `OwnTracks`), and NDC/GDS travel APIs (`Amadeus SDKs`) — ideal for travel-tech builders, operations teams, and developers creating transparent corporate travel workflows.

Contributions welcome! Open a PR to add or update entries.

---

## 📑 Table of Contents

- [📊 Sector Overview & Market Dynamics](#-sector-overview--market-dynamics)
- [💼 SaaS/Hosted Platforms](#-saashosted-platforms)
- [🔓 Open-Source GitHub Projects](#-open-source-github-projects)
- [🤝 How to Contribute](#-how-to-contribute)
- [⚠️ Disclaimer](#️-disclaimer)
- [⭐ Star History](#-star-history)
- [💖 Support](#-support)

---

## 📊 Sector Overview & Market Dynamics

The global **Corporate Travel Management** sector is estimated at **$1.4 trillion to $1.6 trillion** in annual business travel spend, with the dedicated corporate travel & expense management software market valued at **$12B–$15B+** and growing steadily as companies adopt AI-driven booking and automated spend controls. The market is **moderately fragmented**—legacy global TMCs (SAP Concur, Amex GBT/Egencia, CWT) still hold significant enterprise share, while modern cloud-native and fintech-led platforms (Navan, TravelPerk, Ramp, Brex, Rippling) aggressively capture SMB and mid-market demand through unified corporate cards and zero-fee booking models.

---

## 💼 SaaS/Hosted Platforms

| Platform | Description | Pricing (Starting Tier) | Free Tier / Trial Limits | Company Size (Revenue / Valuation) |
| --- | --- | --- | --- | --- |
| **[SAP Concur (Concur Travel & Expense)](https://concur.com)** | Enterprise travel and expense management suite integrating global GDS booking, complex multi-level approval workflows, duty-of-care alerts, and ERP accounting sync. | Base plan starts at ~$7/expense report (unlimited users); Plus starts at ~$11/expense report. | No self-serve free tier or standard free trial; offers guided sales demos and scheduled sandbox walkthroughs. | ~€36.8B annual revenue (parent SAP SE, FY 2025) |
| **[Rippling Travel](https://rippling.com)** | Unified corporate travel management natively tied to Rippling HRIS and Spend so employee role, department, and location changes automatically enforce travel policies. | Core platform starts at $8/employee/month + $40/month base fee; $0 Rippling Travel booking fees with Rippling Corporate Card. | No standard free trial for core suites; 14-day trial for select IT modules; 6 months free for eligible US venture-backed startups. | $16.8B valuation ($1B+ ARR) |
| **[Navan (formerly TripActions)](https://navan.com)** | All-in-one corporate travel and automated expense management platform featuring global flight/hotel inventory, dynamic policy guardrails, and virtual cards. | $0/month for travel booking; Expense Management starts at $15/user/month (after free tier). | Travel booking is free forever; Expense Management is free forever for the first 5 users. | $9.2B peak private valuation (Nasdaq: NAVN; ~$540M–$700M+ est. revenue) |
| **[Ramp Travel](https://ramp.com)** | Policy-driven corporate travel and expense platform embedding booking guardrails, automated itinerary capture, and per-diem reconciliation into Ramp Spend. | Free plan at $0/user/month; Ramp Plus starts at $15/user/month + platform fee. | Free forever plan ($0/user/month) includes unlimited corporate cards, basic travel booking, and QuickBooks/Xero sync (excludes multi-entity & advanced ERP). | $8B+ peak valuation |
| **[Egencia (by Amex GBT)](https://egencia.com)** | Enterprise digital travel management company (TMC) providing negotiated corporate air/hotel rates, global risk management, and real-time traveler tracking. | Management fees typically <4% of travel spend + per-transaction fees (avg. enterprise contracts ~$60,000+/year). | No standard free tier or self-serve free trial; requires formal sales engagement and contract commitment. | $5.4B combined Amex GBT valuation (~$650M+ quarterly revenue) |
| **[Brex Travel](https://brex.com)** | Integrated business travel booking and corporate card platform offering group event travel, automated receipt matching, and policy-enforced virtual cards. | Essentials at $0/month; Premium starts at $12/user/month. | Essentials free forever plan ($0/month) includes individual travel booking, 1 local card program, and up to 2 entities (1 global). | $5.2B valuation |
| **[TravelPerk](https://travelperk.com)** | Modern business travel management platform offering flexible booking cancellation (`FlexiPerk`), VAT recovery, carbon footprint tracking, and 24/7 traveler support. | Starter at $0/month + ~5% booking fee; Premium starts at $99/month + ~3% booking fee (Travel + Spend from $11/user/month). | Starter free forever plan ($0/month + ~5% booking fee) limited to 1 travel policy and 1 approval workflow. | $2.7B valuation (~$317M est. annual revenue) |
| **[Spotnana](https://spotnana.com)** | Cloud-native Travel-as-a-Service (TaaS) infrastructure platform connecting direct airline NDC feeds, global TMCs, and self-service corporate booking portals. | Consumption-based or flat fee-per-trip model via enterprise/TMC quotes (no public flat-rate tier). | No self-serve free tier or free trial; requires enterprise onboarding and custom setup. | $1.11B valuation (~$55M–$60M+ est. annual revenue) |
| **[Lola.com (Acquired by Capital One)](https://capitalone.com)** | Agile corporate travel and expense management pioneer known for mobile-first booking, simple budget caps, and automated itinerary alerts (whose team/tech now powers Capital One Business travel tools). | Legacy Lola mid-tier started ~$250/month; now Capital One Business Travel is $0/month (no booking fees) for eligible cardholders. | Free forever for eligible Capital One business cardholders (requires an active Capital One business card; no standalone free trial). | $100M+ peak valuation prior to Capital One acquisition |
| **[AmTrav](https://amtrav.com)** | Full-service business travel platform uniting online booking, unused ticket credit tracking, live travel advisor support, and centralized billing. | Flexible monthly management subscription or pay-per-trip model (Value/Premium/Enterprise via quote; no setup fees). | Time-bound free trial/test environment for prospective corporate clients; no permanent free tier. | Private (1,000+ corporate clients; revenue/valuation undisclosed) |

---

## 🔓 Open-Source GitHub Projects

*Sorted by GitHub_Stars (descending). Click any Stars_Badge to view its stargazers.*

- **[n8n](https://github.com/n8n-io/n8n)** [![GitHub_Stars](https://img.shields.io/github/stars/n8n-io/n8n?style=social&color=white)](https://github.com/n8n-io/n8n/stargazers)  
  Workflow automation platform ideal for parsing flight/hotel confirmation emails, triggering Slack travel alerts, and syncing expense receipts to ERPs.

- **[Apache Superset](https://github.com/apache/superset)** [![GitHub_Stars](https://img.shields.io/github/stars/apache/superset?style=social&color=white)](https://github.com/apache/superset/stargazers)  
  Enterprise data exploration and visualization platform for building executive travel spend, advance-booking compliance, and carbon footprint dashboards.

- **[Odoo](https://github.com/odoo/odoo)** [![GitHub_Stars](https://img.shields.io/github/stars/odoo/odoo?style=social&color=white)](https://github.com/odoo/odoo/stargazers)  
  Modular open-source ERP enabling pre-trip travel approval workflows, mobile OCR receipt scanning, multi-currency per-diem calculations, and manager sign-offs.

- **[Metabase](https://github.com/metabase/metabase)** [![GitHub_Stars](https://img.shields.io/github/stars/metabase/metabase?style=social&color=white)](https://github.com/metabase/metabase/stargazers)  
  Self-hosted BI and analytics tool for tracking department travel budgets, booking lead times, and Scope 3 business travel emissions.

- **[Paperless-ngx](https://github.com/paperless-ngx/paperless-ngx)** [![GitHub_Stars](https://img.shields.io/github/stars/paperless-ngx/paperless-ngx?style=social&color=white)](https://github.com/paperless-ngx/paperless-ngx/stargazers)  
  Self-hosted OCR document management system using Tesseract and ML auto-tagging to archive e-tickets, hotel folios, boarding passes, and VAT invoices.

- **[ERPNext](https://github.com/frappe/erpnext)** [![GitHub_Stars](https://img.shields.io/github/stars/frappe/erpnext?style=social&color=white)](https://github.com/frappe/erpnext/stargazers)  
  Full-featured open-source HR and ERP suite supporting employee travel requests, itinerary approvals, travel advance payouts, per-diem claims, and double-entry accounting.

- **[Actual Budget](https://github.com/actualbudget/actual)** [![GitHub_Stars](https://img.shields.io/github/stars/actualbudget/actual?style=social&color=white)](https://github.com/actualbudget/actual/stargazers)  
  Local-first, privacy-focused personal and small-team budget manager adaptable for tracking project-based travel allowances and per-diem allocations.

- **[Firefly III](https://github.com/firefly-iii/firefly-iii)** [![GitHub_Stars](https://img.shields.io/github/stars/firefly-iii/firefly-iii?style=social&color=white)](https://github.com/firefly-iii/firefly-iii/stargazers)  
  Self-hosted financial manager supporting multi-currency expense tracking, corporate card reconciliation, and custom travel budget rules.

- **[Dawarich](https://github.com/Freika/dawarich)** [![GitHub_Stars](https://img.shields.io/github/stars/Freika/dawarich?style=social&color=white)](https://github.com/Freika/dawarich/stargazers)  
  Self-hosted location history and travel timeline tracker providing private, sovereign trip logging and geographic analytics without third-party cloud tracking.

- **[Expensify App (NewDot)](https://github.com/Expensify/App)** [![GitHub_Stars](https://img.shields.io/github/stars/Expensify/App?style=social&color=white)](https://github.com/Expensify/App/stargazers)  
  Open-source cross-platform client powering chat-driven travel expense logging, flight/hotel receipt scanning, distance/mileage tracking, and team reimbursements.

- **[AdventureLog](https://github.com/seanmorley15/AdventureLog)** [![GitHub_Stars](https://img.shields.io/github/stars/seanmorley15/AdventureLog?style=social&color=white)](https://github.com/seanmorley15/AdventureLog/stargazers)  
  Self-hosted travel planner and trip documentation platform featuring interactive maps, multi-leg itinerary organization, lodging details, and collaborative trip sharing.

- **[OpenTripPlanner](https://github.com/opentripplanner/OpenTripPlanner)** [![GitHub_Stars](https://img.shields.io/github/stars/opentripplanner/OpenTripPlanner?style=social&color=white)](https://github.com/opentripplanner/OpenTripPlanner/stargazers)  
  Multi-modal trip planning engine for rail, transit, and ground transportation routing across corporate campuses and regional business travel.

- **[Carbone](https://github.com/carboneio/carbone)** [![GitHub_Stars](https://img.shields.io/github/stars/carboneio/carbone?style=social&color=white)](https://github.com/carboneio/carbone/stargazers)  
  Open-source document generator for producing standardized PDF travel itineraries, visa invitation letters, and expense summary packets.

- **[OwnTracks Recorder](https://github.com/owntracks/recorder)** [![GitHub_Stars](https://img.shields.io/github/stars/owntracks/recorder?style=social&color=white)](https://github.com/owntracks/recorder/stargazers)  
  Open-source privacy-first location tracking system adaptable for opt-in employee duty-of-care check-ins and emergency safety monitoring during international business travel.

- **[Cloud Carbon Footprint](https://github.com/cloud-carbon-footprint/cloud-carbon-footprint)** [![GitHub_Stars](https://img.shields.io/github/stars/cloud-carbon-footprint/cloud-carbon-footprint?style=social&color=white)](https://github.com/cloud-carbon-footprint/cloud-carbon-footprint/stargazers)  
  Open-source emissions measurement framework adaptable for ESG reporting and Scope 3 sustainability analytics.

- **[Amadeus Python SDK](https://github.com/amadeus4dev/amadeus-python)** [![GitHub_Stars](https://img.shields.io/github/stars/amadeus4dev/amadeus-python?style=social&color=white)](https://github.com/amadeus4dev/amadeus-python/stargazers)  
  Official open-source Python SDK for integrating live flight search, hotel offers, and airport/city lookup APIs into custom corporate travel portals.

**Building a Custom Stack**: Combine **ERPNext / Odoo** (pre-trip approvals & per-diem accounting), **Amadeus SDK** (live flight/hotel search), **n8n** (itinerary email parsing & Slack alerts), **Paperless-ngx** (VAT folio & receipt capture), and **Metabase / Superset** (travel spend & Scope 3 analytics) for a sovereign Corporate Travel Management stack.

---

## 🤝 How to Contribute

1. Fork the repository.
2. Add or edit entries in `README.md` (follow the existing table/list format).
3. Include: name, official link, concise description, and pricing/free-tier or GitHub Stars_Badge details.
4. Submit a Pull Request with a short explanation.

---

## ⚠️ Disclaimer

- This is a **community-curated** list — not exhaustive and not an endorsement.
- Corporate travel management involves strict duty-of-care obligations, airline ticketing regulations (IATA/ARC), cross-border VAT reclaim rules, and regional per-diem tax limits (such as IRS Publication 463 / GSA rates in the US).
- Self-hosted open-source travel tools store sensitive employee PII, passport/visa details, and real-time location data; enforce encryption at rest, opt-in privacy controls, and strict RBAC.

---

## ⭐ Star History

[![Star History Chart](https://www.star-history.com/svg?repos=ishandutta2007/Awesome-Corporate-Travel-Management&type=date&legend=top-left)](https://www.star-history.com/#ishandutta2007/Awesome-Corporate-Travel-Management&type=date&legend=top-left)

---

## 💖 Support

Thank you for exploring **Awesome Corporate Travel Management**! 🙏  
If you found this curated list helpful:
- ⭐ **Star** this repository
- 🍴 **Fork** it to customize for your organization
- 📢 **Share** it with travel managers, finance teams, and travel-tech builders

☕ **[Buy Me a Coffee / Sponsor on GitHub](https://github.com/sponsors/ishandutta2007)**

---

**Made for travel managers, operations leaders, finance teams, and travel-tech developers.**  
Let's make corporate travel management more transparent, flexible, and open.
