# Awesome-Corporate-Travel-Management

## Top Corporate Travel Management Ecosystem



**Curated List of SaaS Products & Open-Source GitHub Projects**  

*Focused on Business Travel Booking, Policy Compliance, Duty of Care, Itinerary Tracking & Travel Expense Automation*  

**Last updated: December 2026**



This repository tracks notable **SaaS platforms** and **open-source projects** for **Corporate Travel Management**. These tools streamline flight, hotel, rail, and ground transportation bookings, enforce dynamic travel spend policies and pre-trip approvals, track traveler duty-of-care locations, and automate per-diem and receipt reconciliation.



**Examples** include Rippling Travel, Navan, TravelPerk, SAP Concur, Brex Travel, Ramp Travel, Egencia, Spotnana, AmTrav, and Lola.com (the category leaders). 



**Open-source emphasis**: Dedicated open-source corporate-TMC-only repositories are uncommon due to airline GDS/NDC ticketing accreditation; therefore, this section is heavily expanded with open-source travel & itinerary managers (`AdventureLog`, `Wanderer`, `TripIt-style self-hosted trackers`), NDC/GDS flight & hotel booking APIs (`Duffel / Amadeus open SDKs`), ERP travel request & per-diem modules (`ERPNext`, `Odoo`), and receipt/expense engines (`Receipt Wrangler`, `Paperless-ngx`, `Expensify App`) — ideal for travel-tech builders, operations teams, and developers creating transparent corporate travel workflows.



Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.



## Table of Contents

- [SaaS/Hosted Platforms](#saashosted-platforms)

- [Open-Source GitHub Projects](#open-source-github-projects)

- [How to Contribute](#how-to-contribute)

- [Disclaimer](#disclaimer)



## SaaS/Hosted Platforms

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



## Open-Source GitHub Projects



- **[ERPNext (Frappe Travel & Expense Management)](https://github.com)**  

  Full-featured open-source HR and ERP suite supporting employee travel requests, itinerary approvals, travel advance payouts, per-diem claims, and double-entry accounting.



- **[Odoo (Expenses & Fleet/Travel Workflows)](https://github.com)**  

  Modular open-source business platform enabling pre-trip travel approval workflows, mobile OCR receipt scanning, multi-currency per-diem calculations, and manager sign-offs.



- **[Expensify App (NewDot)](https://github.com)**  

  Open-source cross-platform client powering chat-driven travel expense logging, flight/hotel receipt scanning, distance/mileage tracking, and team reimbursements.



- **[AdventureLog](https://github.com)**  

  Self-hosted travel planner and trip documentation platform featuring interactive maps, multi-leg itinerary organization, lodging details, and collaborative trip sharing.



- **[Dawarich](https://github.com)**  

  Self-hosted location history and travel timeline tracker providing private, sovereign trip logging and geographic analytics without third-party cloud tracking.



- **[OwnTracks](https://github.com)**  

  Open-source privacy-first location tracking system adaptable for opt-in employee duty-of-care check-ins and emergency safety monitoring during international business travel.



- **[Receipt Wrangler](https://github.com)**  

  Self-hosted receipt capture and expense tracking web application featuring OCR receipt scanning and structured categorization for hotel, airfare, and meal receipts.



- **[Paperless-ngx](https://github.com)**  

  Self-hosted OCR document management system using Tesseract and ML auto-tagging to archive e-tickets, hotel folios, boarding passes, and VAT invoices.



- **[OpenTripPlanner](https://github.com)**  

  Open-source multi-modal trip planning engine combining GTFS transit schedules and OpenStreetMap data for door-to-door ground transportation routing.



- **[Amadeus Open Source SDKs (Node / Python / Java)](https://github.com)**  

  Official open-source developer SDKs and sample apps for integrating live flight search, seat maps, hotel availability, and airport transfer APIs into custom booking portals.



- **[Duffel Open Source API Clients](https://github.com)**  

  Open-source client libraries and UI components for building modern, direct-NDC airline search, booking, and seat-selection workflows.



- **[Skyscanner Backpack Design System](https://github.com)**  

  Open-source travel UI component library built for web, iOS, and Android travel booking interfaces, date pickers, and itinerary cards.



- **[n8n](https://github.com)**  

  Workflow automation engine for parsing emailed airline/hotel confirmation PDFs, routing pre-trip budget approvals in Slack/Teams, and syncing expenses to ERPs.



- **[Budibase](https://github.com)** & **[Appsmith](https://github.com)**  

  Open-source low-code internal app builders for creating employee travel request portals, per-diem rate calculators, and unused-ticket credit trackers.



- **[NocoDB](https://github.com)** & **[Baserow](https://github.com)**  

  Open-source no-code relational database workspaces for managing corporate travel policies, preferred hotel directories, visa/passport renewal logs, and event group travel.



### Additional Strong Open-Source Options



- **[Firefly III](https://github.com)** for multi-currency travel expense categorization, foreign-exchange rate tracking, and trip budget envelopes.

- **[Cloud Carbon Footprint](https://github.com)** and **[Climatiq Open Emission Factors DB](https://github.com)** for calculating Scope 3 business travel air/rail/hotel CO2e emissions.

- **[Apache Superset](https://github.com)** and **[Metabase](https://github.com)** for building executive travel spend, advance-booking compliance, and carbon footprint dashboards.

- **[Carbone](https://github.com)** for generating standardized PDF travel itineraries, visa invitation letters, and expense summary packets.

- Many community **Email-to-JSON Itinerary Parsers** and **Local LLM** pipelines for extracting flight numbers, PNRs, and hotel dates from confirmation emails.



**Frameworks for building custom systems**: Combine **Frappe HR / Odoo** (pre-trip approvals & per-diem accounting), **Amadeus / Duffel SDKs** (live flight/hotel search), **n8n** (itinerary email parsing & Slack alerts), **Paperless-ngx / Receipt Wrangler** (VAT folio & receipt capture), and **Metabase** (travel spend & Scope 3 analytics) for a sovereign Corporate Travel Management stack.



## How to Contribute



1. Fork the repo.

2. Add/edit entries in `README.md` (follow existing format).

3. Include: name, link, 1–2 sentence description, and whether it's SaaS or open-source.

4. Submit PR with a short explanation.



Star the repo if you find it useful!



## Disclaimer



- This is a **community-curated** list — not exhaustive and not an endorsement.

- Corporate travel management involves strict duty-of-care obligations, airline ticketing regulations (IATA/ARC), cross-border VAT reclaim rules, and regional per-diem tax limits (such as IRS Publication 463 / GSA rates in the US).

- Self-hosted open-source travel tools store sensitive employee PII, passport/visa details, and real-time location data; enforce encryption at rest, opt-in privacy controls, and strict RBAC.



---



**Made for travel managers, operations leaders, finance teams, and travel-tech developers.**  

Let's make corporate travel management more transparent, flexible, and open.
