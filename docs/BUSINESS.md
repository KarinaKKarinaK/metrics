# Problem, market and business model

## The problem

| | |
|---|---|
| **The promise** | The 2026 Policy Address (para 385) commits to statutory injury compensation for delivery platform workers. The July 2026 proposal makes platforms liable on a no-fault basis and splits liability when a rider works for several apps at once.[^lwb] |
| **The gap** | No objective record exists of when, where or how a rider got hurt, or which app they were working for at that second. About a third of Hong Kong riders work for more than one platform.[^csd] |
| **The cost of the gap** | A rider injured in a 2020 typhoon won HK$1.35m from Foodpanda only in September 2025, five years later, in the High Court.[^hro] In a 2021 Federation of Trade Unions survey of 168 riders, 22 had been injured on delivery and only 2 were compensated by the platform.[^union] |
| **Who is affected** | About 12,900 delivery platform workers holding 18,100 platform jobs in Hong Kong. For 65% it is their main income.[^csd] |

The legislation needs data that does not exist yet. That is the deadlock we break.

## Market research

<p align="center">
  <img src="assets/readme/market-scale.gif" alt="Market scale on a log axis, from 12,900 Hong Kong riders to 400 million motorcyclists in Asia" width="85%">
</p>

Hong Kong alone is small, and we say so. It is the right place to set the standard because it is the first common-law jurisdiction legislating no-fault injury cover for platform workers with multi-platform apportionment. The money is across the border.

| Figure | Value | Source |
|---|---|---|
| Delivery platform workers, Hong Kong | ~12,900 people, 18,100 platform jobs | C&SD Thematic Household Survey No. 81[^csd] |
| Order share, Q1 2024 | Keeta 43%, Foodpanda 37%, Deliveroo 20% (left 2025) | China Daily HK[^cdhk] |
| Employees' compensation cases, Hong Kong | 41,254 a year, 244 fatal (2024) | Labour Department[^osh] |
| General liability premiums, Hong Kong | HK$12.1bn gross (2024, provisional) | Insurance Authority[^ia] |
| Registered construction workers, Hong Kong | 667,603 (Dec 2024) | Construction Industry Council[^cic] |
| Mainland new-forms-of-employment workers | 84 million | ACFTU via CGTN[^cgtn] |
| Mainland platform injury scheme | 37.27m insured and 108.7bn orders by end Sep 2026; 0.07 yuan per delivery order | SCIO briefing via Xinhua Finance, Oct 2026; MOHRSS 人社部发〔2025〕24号 |
| Meituan contributions to that scheme | Over 3bn yuan, Jul 2022 to Jun 2026, 10m+ riders | China Daily[^cd] |
| Motorcyclists in Asia | Over 400 million | Insurance Business Asia[^moto] |
| Platform workers worldwide | 150 to 400 million | ILO[^ilo] |
| Parametric insurance market | USD 3.5bn to 21bn (2025), 12 to 14% CAGR | GMI, Mordor[^gmi][^mordor] |

### Three regimes, one missing layer

| Jurisdiction | Platform workers | Injury cover today | What is changing |
|---|---|---|---|
| Hong Kong | ~12,900 | None statutory. Riders are self-employed and outside the Employees' Compensation Ordinance | No-fault statutory regime proposed Jul 2026, platforms liable, apportionment across apps[^lwb][^simmons] |
| Singapore | Not counted here | Platforms must buy work injury insurance since 1 Jan 2025 | Live |
| Mainland China | 84m new-forms workers | National scheme, flat per-order premiums, manual claims | Nationwide from Jul 2026[^ib] |

Three jurisdictions moved in 18 months. None of them has event-level verification. That is the layer we build.

**Why not other groups.** Domestic helpers already sit inside the compensation system: employers must insure them by law. Van drivers usually have an employer and a vehicle with its own black box. The uncovered group is the self-employed two-wheeler worker, which is exactly who the Hong Kong, Singapore and mainland rules target. Full reasoning in [docs/research/MARKET_REFRAMING.md](research/MARKET_REFRAMING.md).

## Business model

```mermaid
flowchart LR
  PL["Platform<br/>(liable under the new law)"] -- "premium per rider per month" --> IN["Licensed insurer"]
  PL -- "fee per rider per month" --> M["Metrics<br/>record + model"]
  IN -- "fee per verified event" --> M
  M -- "signed event record" --> IN
  IN -- "tier one: fixed payout in 24 h" --> R["Rider<br/>(never pays)"]
  IN -- "tier two: statutory amounts<br/>after hospital record" --> R
```

Every figure below comes from [`docs/research/insurance_model.py`](research/insurance_model.py), built on sourced inputs with a low, central and high case. Sources, assumptions and the regulatory pathway: [INSURANCE_MODEL.md](research/INSURANCE_MODEL.md). No insurer has signed with us yet.

| [modelled], central case (low to high) | Hong Kong pilot, 12,900 riders | One mainland platform |
|---|---|---|
| Tier one payout | HK$5,450, half a month of average rider income (HK$10,900, Labour Department survey) | |
| Premium, platform to insurer | HK$85 a rider a month (HK$16 to HK$654) | 0.07 yuan per order, the official mainland rate |
| Metrics revenue a year | HK$0.66m (HK$0.08m to HK$10.1m) | 14m yuan (3.5m to 63m) |
| What it pays for | The pilot and a sandbox | A business |

**How it connects to insurance.** Metrics is the trigger and the evidence, not the insurer. A licensed insurer writes fixed-sum accident cover and the platform's liability cover; the platform pays the premium, which the July 2026 proposal makes mandatory. Tier one pays when the model flags a crash, the rider is on shift, nobody cancels within 30 seconds and the signed record verifies. It adds to statutory compensation and never replaces it. Hospital admission unlocks tier two at the statutory amounts. The pilot route is the Insurance Authority's Insurtech Sandbox, with an insurer as lead and Metrics as its technology partner.

### Risk register

| Risk | Likelihood | Impact | Answer |
|---|---|---|---|
| Platforms refuse a record that proves injuries | Medium | High | They are liable either way. Verified events lower premiums, settle apportionment and defend against misattributed claims |
| Riders do not trust it | Medium | High | Rider owns the raw data, opts in per shift, one tap to withdraw, no account, no risk score |
| Mainland platforms will not buy from a Hong Kong team | High | Medium | The standard travels through insurers and reinsurers that operate across the border |

## Privacy and governance

The rider owns the raw data and the record. Platforms and insurers read events for the jobs they are liable for, never routes. These are rules enforced in the schema, mapped to the six data protection principles of the Personal Data (Privacy) Ordinance (Cap. 486).

| Data | Lives where | Who sees it |
|---|---|---|
| Raw IMU, GPS trace, speed | Rider's phone and clip, rolling 6 s buffer | Rider only |
| Heat band, fatigue index | Computed on the phone | Rider, as an alert |
| Event record | Server, after 30 s of silence | Rider, liable platform, insurer, and a court on request |
| Hazard cells | Server, 50 m grid, no rider id | Transport Department and platforms, public in aggregate |

No per-rider risk score exists anywhere in the system. Full mapping in [docs/research/GOVERNANCE.md](research/GOVERNANCE.md).

## Evidence base

Peer-reviewed sources behind the design. Full table with where each one is used: [docs/research/EVIDENCE_TABLE.md](research/EVIDENCE_TABLE.md).

| # | Source | What we take from it |
|---|---|---|
| 1 | Casilari et al. UMAFall. *Procedia Computer Science* 2017;110:32-39 | Training data |
| 2 | Santoyo-Ramon et al. *Sensors* 2018;18(4):1155 | Phone IMU fall detection by sensor position |
| 3 | Sucerquia et al. SisFall. *Sensors* 2017;17(1):198 | Second dataset, future work |
| 4 | Bagala et al. *PLoS ONE* 2012;7(5):e37062 | Simulated falls overstate real-world sensitivity |
| 5 | Rowson and Duma. *Ann Biomed Eng* 2013;41(5):873-882 | Head acceleration and concussion probability, triage bands |
| 6 | Zhang, Yang and King. *J Biomech Eng* 2004;126(2):226-236 | Mild TBI acceleration thresholds |
| 7 | Liu et al. *Cochrane Database Syst Rev* 2008 | Helmets reduce head injury and death |
| 8 | Steadman. *J Climate Appl Meteorol* 1984;23:1674-1687 | Apparent temperature for the heat band |
| 9 | Christian et al. *J Appl Psychol* 2009 | Time pressure and fatigue as injury risk factors |
| 10 | Williamson et al. *Accid Anal Prev* 2011;43(2):498-515 | Hours on task and crash risk, fatigue index |
| 11 | Christie and Ward. *J Transport and Health* 2019;13:115-127 | Gig riders: time pressure, long hours, crash exposure |
| 12 | Lin et al. E-bike courier road safety, cross-sectional study | 91% overspeeding, 65 to 73% helmet use |

[^lwb]: Labour and Welfare Bureau, *Proposed work injury protection for digital platform delivery workers*, LegCo paper, July 2026. RTHK, 10 Jul 2026: https://news.rthk.hk/rthk/en/component/k2/1861808-20260710.htm
[^simmons]: Simmons and Simmons, *HK proposes work injury compensation regime for platform workers*: https://www.simmons-simmons.com/en/publications/cmrsvfcev004wtr54meqgtw0t/hk-proposes-work-injury-compensation-regime-for-platform-workers
[^csd]: Census and Statistics Department, *Thematic Household Survey Report No. 81*, March 2025 (fieldwork Dec 2023 to Mar 2024). Reported in China Daily HK: https://chinadailyhk.com/article/607159
[^cdhk]: China Daily HK: https://chinadailyhk.com/article/607159
[^hro]: Human Resources Online, *Hong Kong High Court finds Foodpanda liable*: https://www.humanresourcesonline.net/hong-kong-high-court-finds-foodpanda-liable-orders-hk-1-3mn-compensation-to-rider-injured-during-typhoon
[^union]: Hong Kong Federation of Trade Unions survey of 168 food delivery workers, July to August 2021, reported in The Standard, 24 Aug 2021: https://www.thestandard.com.hk/news/article/179283/Over-80pc-food-delivery-workers-want-more-regulation-over-food-delivery-platforms-study-shows. Self-reported, small sample. An earlier draft cited a 13% figure from a 2024 survey we could not trace, so we dropped it.
[^osh]: Labour Department, *Occupational Safety and Health Statistics 2024*: https://www.labour.gov.hk/common/osh/pdf/OSH_Statistics_2024_en.pdf
[^ia]: Insurance Authority press release, 25 Apr 2025: https://www.ia.org.hk/en/infocenter/press_releases/20250425.html
[^cic]: Construction Industry Council, *Figures at a Glance 2024*: https://www.cic.hk/files/page/10499/3.%20Figures%20at%20a%20Glance%20in%202024.pdf
[^cgtn]: CGTN, *84m workers in new job types*: https://news.cgtn.com/news/2023-04-08/84m-workers-in-new-job-types-drive-focus-on-labor-social-security-1iPO16fb5II/share_amp.html
[^air]: Asia Insurance Review: https://asiainsurancereview.com/News/ViewNewsLetterArticle/id/92197/Type/eDaily
[^ib]: Insurance Business Asia, *China extends gig worker injury scheme nationwide*: https://www.insurancebusinessmag.com/asia/news/breaking-news/china-extends-gig-worker-injury-scheme-nationwide-581407.aspx
[^cd]: China Daily, July 2026: https://global.chinadaily.com.cn/a/202607/03/WS6a476a25a310986e2b463676.html
[^moto]: Insurance Business Asia, *Smart helmets to make insurance unique for each motorcyclist*: https://www.insurancebusinessmag.com/asia/news/breaking-news/smart-helmets-to-make-insurance-unique-for-each-motorcyclist-74931.aspx
[^ilo]: People Matters, *ILO adopts first global labour standard for platform economy workers*: https://sea.peoplemattersglobal.com/news/economy-policy/ilo-adopts-first-global-labour-standard-for-platform-economy-workers-51343
[^gmi]: Global Market Insights, parametric insurance market: https://www.gminsights.com/industry-analysis/parametric-insurance-market
[^mordor]: Mordor Intelligence, parametric insurance market: https://www.mordorintelligence.ar/industry-reports/parametric-insurance-market
