# From Iron to Intelligence: John Deere's Smart Industrial Bet

## Document 2: Technical Supplement

ITEC-617 Information and Technology · Kogod School of Business, American University · Fall 2026
Prepared by Anastasia Vepkhvadze with AI assistance (see methodology note)

---

This supplement explains the business and technology background a reader needs for the Main Case. Every figure is attributed to a source in the Additional Sources document. Calculations that are not in any source are labeled as derived.

### 1. Deere at a Glance

Deere & Company reports four segments. Three sell equipment; the fourth, Financial Services, finances that equipment (S26).

| Segment | What it sells (Deere 10-K) | Fiscal 2026 net sales | Change vs. 2025 |
|---|---|---|---|
| Production & Precision Agriculture (PPA) | Large tractors, harvesters, cotton and sugarcane equipment, tillage, seeding, application and crop care equipment | $15.7B | −9% |
| Small Agriculture & Turf (SAT) | Equipment for dairy and livestock, high-value crops, and turf and utility customers | $11.7B | +15% |
| Construction & Forestry (C&F) | Earthmoving, forestry and roadbuilding machines | $13.9B | +22% |

*Sources: segment sales from the fiscal 2026 earnings release (S01); product descriptions from Deere's 10-K filings (S26, S37). SAT and C&F descriptions are from the fiscal 2022 10-K (S37).*

PPA serves what Deere calls "production-scale growers of large grains, small grains, cotton, and sugarcane" (S37). These are the large farms whose spending fell in 2025 and 2026 (S20, S01) and whose adoption of digital tools drives the engaged-acre metrics discussed below.

### 2. The Industry

**Market size.** Estimates of the global agricultural equipment market vary widely because research firms define the market differently. For 2026, Grand View Research puts it at $183.9 billion; MarketsandMarkets puts it at $133.48 billion (S17). Both firms sell these reports, so the figures are best read as a range of roughly $133–184 billion rather than a precise number. Grand View names Asia Pacific as the largest regional market, with 35.4% of revenue in 2026.

**Competitors.** MarketsandMarkets lists the industry's leading manufacturers as Deere, AGCO, CNH Industrial, Kubota and CLAAS (S17). Two of them are pursuing similar technology strategies:

- **CNH Industrial**, according to MarketsandMarkets, is "accelerating its transformation into a precision agriculture and autonomy-led farm equipment leader."
- **AGCO**, according to MarketsandMarkets, is pursuing "a precision agriculture and retrofit-led autonomy strategy aimed at democratizing smart farming technologies across both mixed and non-proprietary equipment fleets."

AGCO's approach matters for Deere. Selling technology that works on any brand of machine competes directly with a strategy built around Deere's own connected equipment.

**Farmer adoption.** McKinsey's 2024 survey of about 4,400 farmers found that 74% of U.S. farmers used at least one agricultural technology in 2024, compared with 46% in Europe and 53% in Brazil. In its 2026 survey of 5,500 farmers, only 24% worldwide reported using digital agronomy tools (S16). McKinsey runs and publishes these surveys itself.

### 3. How the Technology Fits Together

Deere's 10-K describes Smart Industrial as organized around customers' **production systems**, "the series of steps our customers take to execute different tasks, operations, and projects to grow an agricultural product or execute a project" (S37). Planting, spraying and harvesting are steps in one production system.

The **technology stack** is the set of technologies Deere builds into those steps. The 10-K lists five layers: "hardware and devices, embedded software, connectivity, data platforms, and applications" (S37). The table maps each layer to examples from the case.

| Layer | Examples in this case |
|---|---|
| Hardware and devices | Cameras on See & Spray booms; StarFire GPS receivers; G5 displays (S09, S12) |
| Embedded software | Machine-learning weed detection; autonomy perception system (S11, S12) |
| Connectivity | JDLink modems that send machine data to the cloud (S09) |
| Data platforms | John Deere Operations Center, Deere's cloud farm-management system (S02, S36) |
| Applications | See & Spray; the JD generative AI assistant; autonomous tillage (S11, S12, S13) |

Two examples show how the layers combine:

- **See & Spray** uses cameras and machine learning to spot weeds and spray only where they are. Deere reported average herbicide savings of 59% in 2024 and nearly 50% less non-residual herbicide in 2025, across more than 5 million acres (S12). These are Deere's own estimates.
- **Autonomy.** Deere's second-generation perception system comes autonomy-ready from the factory on select machines and as a retrofit kit for some existing ones (S11). Retrofits let Deere sell technology to farmers who are not buying new machines, which matters in a downturn.

### 4. Measuring Adoption: Engaged and Highly Engaged Acres

Deere tracks digital adoption with two measures, both defined in its Investor Day materials (S02):

- **Engaged acres** are "the number of unique acres with at least one operation pass documented in the past 12 months" in Operations Center. One documented pass is enough.
- **Highly engaged acres** "include documentation of multiple production steps and the use of digital tools to complete multiple, value-creating activities over a 12-month period."

| | Fiscal 2024 | Fiscal 2025 | 2026 target (set 2022) | 2030 target (set 2025) |
|---|---|---|---|---|
| Engaged acres | 455M | ~500M | 500M | 600M |
| Highly engaged acres | 125M | 147M | — | — |
| Highly engaged share (derived) | ~27.5% | ~29.4% | 50% | 50% |
| Connected machines | 775K | ~1M | — | — |

*Sources: S36 (2024), S03 (2025), S04 (2026 target), S02 (2030 target). The highly engaged share is calculated: 125 ÷ 455 and 147 ÷ 500.*

On these figures, the highly engaged share rose about 1.9 points in a year (27.5% to 29.4%). At that pace, reaching 50% would take roughly a decade ((50 − 29.4) ÷ 1.9 ≈ 10.8 years). This is a simple extrapolation for discussion, not a forecast.

### 5. How Deere Makes Money from Technology

Deere earns technology revenue in several ways:

- **Bundled with machines.** Per the 10-K, precision guidance and telematics are "mostly bundled with the sale of the equipment but can also be purchased or renewed separately" (S37). Bundling ties technology revenue to machine sales, which fall in a downturn.
- **Subscriptions and upgrades.** Through Deere's digital platforms, "customers can order parts, upgrade features, activate subscriptions and connect with dealers" (S02).
- **Pay for results.** See & Spray's Application Savings Guarantee charged $1 per fallow acre or $5 per in-crop acre, tied to the acres the system left unsprayed (S12).
- **Lower-cost entry.** The Precision Essentials kit bundles a display, receiver and modem at a lower price (S09), and retrofit kits bring technology to older machines (S11, S14).

Deere listed "SaaS" (software as a service) among its 2030 growth levers (S02). Its 2023 proxy statement said the LEAP Ambitions "present an opportunity to unlock recurring revenue opportunities" (S04).

### 6. Right to Repair: Why Software Is the Issue

Modern Deere equipment depends on onboard computers. To diagnose and repair it, a technician needs Deere's diagnostic software, called Service ADVISOR, which the National Agricultural Law Center describes as "necessary to interface with those systems and diagnose malfunctions to begin the repair process" (S29). The Wisconsin Department of Justice, a co-plaintiff, summarized the allegation: Deere makes "the only software repair tools capable of performing all electronic repairs on Deere equipment" (S06).

The proposed FTC order defines repair resources to include Deere's Operations Center PRO Service (S35). Under the class-action settlement, the resources "will be offered through a license or subscription model" (S29). Neither settlement was final as of December 15, 2026 (S34, S35).

### 7. Glossary

- **Application Savings Guarantee:** See & Spray pricing in which farmers pay per acre based on the area the system leaves unsprayed.
- **Autonomy:** Machines that operate with no one in the cab; Deere's CTO calls this "full autonomy" (S11).
- **Engaged / highly engaged acres:** Deere's adoption measures for Operations Center (Section 4).
- **JDLink:** Deere's telematics modem, which connects a machine to the cloud.
- **LEAP Ambitions:** Deere's published targets for 2026 and 2030.
- **OROS / OROA:** Operating return on sales and operating return on assets. Deere's 2030 aspirations are 20% and 45% for equipment operations at mid-cycle (S02).
- **Operations Center:** Deere's cloud-based farm-management platform.
- **Retrofit kit:** Technology installed on an existing machine rather than sold with a new one.
- **Right to repair:** The ability of owners and independent shops to repair equipment without going through the manufacturer's dealers.
- **SaaS:** Software as a service, sold by subscription rather than once.
- **Service ADVISOR:** Deere's dealer diagnostic software.
- **StarFire:** Deere's GPS receiver for precise positioning.

---

*AI-assisted, for classroom use only (Starter Kit v4.5.0). Drafted by Claude (Anthropic) from the sources in Additional Sources; derived figures are labeled and show their arithmetic. Reviewed by the author and checked by independent AI verification passes (see `verification/`). Not the views of Deere & Company.*
