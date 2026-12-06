# V.00T — THE MISSING AUDIT
## Evidence Log

**Project:** V.00T · *The Missing Audit: Where Your Money Went, What They Won't Show You, and How AI Closes the Gap*
**Log opened:** 2026-12-02 · Phase 0 — Verify the Ground
**Rules in force:** V.00R — no omissions within perimeter · every claim tagged at birth · grades A/B/C/U · fraud-language rule · chronological order
**Grade legend:** A = official record (GAO · DOJ/OIG · CRS · CBO · Treasury/OMB · agency reports) · B = major media corroborated by documents · C = watchdog/advocacy, flagged · U = unresolved

---

## PASS 0.1 — USAspending API & data pipeline verification (2026-12-02)

### FINDING 0.1.1 — USAspending API: open, no authorization required [A]
- Source: https://api.usaspending.gov/docs/endpoints (fetched 2026-12-02)
- "Endpoints do not currently require any authorization."
- Full endpoint inventory captured. Key endpoints for this project:
  - `/api/v2/search/spending_by_award/` (POST) — award-level search
  - `/api/v2/search/spending_by_transaction/` (POST) — transaction-level search
  - `/api/v2/search/spending_by_category/recipient` (POST) — recipient aggregation
  - `/api/v2/recipient/` (POST), `/api/v2/recipient/<hash>/` (GET) — recipient profiles incl. UEI
  - `/api/v2/awards/<award_id>/` (GET) — award detail
  - `/api/v2/awards/last_updated/` (GET) — data currency timestamp
  - `/api/v2/references/data_dictionary/` (GET) — full field dictionary (Rosetta Crosswalk)
  - `/api/v2/references/submission_periods/` (GET) — DATA Act submission calendar
  - `/api/v2/references/toptier_agencies/` (GET) — agency codes
  - `/api/v2/download/awards|contract|assistance|transactions/` (POST) — custom downloads
  - `/api/v2/bulk_download/awards/` (POST) — bulk generation
  - `/api/v2/reporting/agencies/<code>/unlinked_awards/<type>/` (GET) — unlinked-award counts (data-quality metric)
  - `/api/v2/disaster/*` — DEFC-coded supplemental spending (COVID, infrastructure)
  - `/api/v2/search/spending_by_subaward_grouped/` (POST) — subaward visibility
  - `/api/v2/llm/filter-search/` (POST) — LLM-powered search endpoint (noted; do not rely on for print — method chapter only)

### FINDING 0.1.2 — Data currency as of dive date [A]
- `/api/v2/awards/last_updated/` returned: **{"last_updated": "12/02/2026"}** — award data current through today.
- Maintenance notice on site: daily refreshes paused **2026-12-04 to 2026-12-06**, resuming 2026-12-07 (planned maintenance).

### FINDING 0.1.3 — DATA Act account-data lag, measured [A]
- Source: `/api/v2/references/submission_periods/` (fetched 2026-12-02)
- FY2026 Q4 (period ending 2026-09-30): submission window 2026-10-21 → due 2026-11-17; certified and revealed **2026-11-17** (~7 weeks after period close).
- FY2026 Q3 quarter (ending 2026-06-30): revealed 2026-08-15 (~6.5 weeks).
- Pattern: account data (Files A/B/C) publish roughly 6–7 weeks after period close. Award data refresh daily.

### FINDING 0.1.4 — Data coverage start dates (PERIMETER CORRECTION) [A]
- Source: https://www.usaspending.gov/data/about-the-data-download.pdf (site data-sources documentation)
- **Federal award data: available from FY2001** (via Custom Award Data Download for earliest years).
- **Advanced Search / API award data: begin FY2008.**
- **Account data (agency financial systems, Files A/B/C): from Q2 FY2017** (January 1, 2017), per DATA Act.
- FFATA (2006) and DATA Act (2014) codified at 31 USC §6101 note.
- PERIMETER UPDATE: core perimeter remains FY2008–present for searchable/API data; FY2001–2007 award data accessible via custom download; account-level data only FY2017+. Recorded for front matter and ch. 9 (The Window).

### FINDING 0.1.5 — Update cadence by pipeline [A]
- Source: usaspending.gov/data/data-sources-download.pdf + about-the-data-download.pdf
- FPDS (contracts, File D1): agencies must submit within 3 days of award transaction; USAspending publishes the day after receipt (≈4–5 business days end-to-end).
- **DOD and Army Corps of Engineers (USACE): FPDS submission delayed by 90 days.** [A — official disclosure; central to ch. 11, The Honest Limits]
- FABS (financial assistance, File D2): monthly for loans; every two weeks for other assistance.
- FSRS subawards (File F): prime must report subawards by end of month following issuance; published ~2 days later.
- GTAS, SAM.gov (File E), reference data: extracted daily (GTAS published monthly with Files A/B/C).
- Third-party corroboration of 30–90 day practical lag: grantsights.com guide (grade C corroborating A).

### FINDING 0.1.6 — Data model: Files A–F mapped [A]
- Source: usaspending.gov/data/data-sources-download.pdf
- File A (Account Balances, from GTAS or agency upload; crosswalks SF-133) — award AND non-award spending combined.
- File B (Account Breakdown by Program Activity & Object Class, incl. DEFC).
- File C (Account Breakdown by Award; TAS/PA/OC/DEFC per award; lifetime of award).
- File D1 = FPDS contracts; File D2 = FABS assistance; File E = SAM.gov recipient/executive compensation; File F = FSRS subawards.
- Linked awards: File C joined to D1/D2 via shared award ID; unlinked awards lack either financial (C missing) or non-financial (D missing) detail. Unlinked-award statistics exposed per agency via API (see 0.1.1).

### FINDING 0.1.7 — Download architecture & file naming [A/B]
- Award Data Archive pre-generated files: `Assistance_Full`, `Assistance_Delta`, `Contracts_Full`, `Contracts_Delta` (major agencies, full fiscal years, instantaneous). [A — Analyst's Guide]
- Custom downloads generated on demand; served from `https://files.usaspending.gov/generated_downloads/<file>.zip`. [B — medium.com field example, pattern confirmed across sources]
- Full-database download available (Database Download). FY dataset ≈ 10 GB per fiscal year per field practitioner. [B]
- Grants: full single-FY assistance dataset ≈ 2–4 GB uncompressed, row = transaction. [C — grantsights guide]

### FINDING 0.1.8 — Walls hit and workarounds (logged per protocol)
- WALL: `/api/v2/references/awards/lastupdated` 404 → CAUSE: wrong path → FIX: correct path is `/api/v2/awards/last_updated/` → RESOLVED.
- WALL: USAspending `about` and `download_center` pages JS-rendered ("Loading") → WORKAROUND: official PDF documentation (data-sources-download.pdf, about-the-data-download.pdf) retrieved via search index; content complete.
- WALL: `api.fiscaldata.treasury.gov` API calls rejected by fetch layer (2 attempts) → WORKAROUND: dataset documentation page fetched from fiscaldata.treasury.gov (content complete); API path documented for repo users (`/services/api/fiscal_service/v1/accounting/mts/mts_table_*`).
- WALL: files.usaspending.gov root 404 (no directory listing) → WORKAROUND: file naming conventions documented (0.1.7); archive file list retrievable via Award Data Archive page in browser or `list_monthly_files` POST endpoint.

---

## PASS 0.2 — Companion ledgers: FPDS · SAM.gov · Treasury Fiscal Data (2026-12-02)

### FINDING 0.2.1 — FPDS public ATOM feed live; no key required [A]
- Source: https://www.fpds.gov/ezsearch/FEEDS/ATOM?FEEDNAME=PUBLIC (fetched 2026-12-02)
- Feed live; full award records incl. obligated amounts, competition data (extent competed, set-asides, offers received), contract pricing type, NAICS/PSC, vendor UEI, place of performance, modification history (lastModifiedBy/Date).
- Feed navigation indicates **total FPDS record universe >122,414,570 records** (start index in feed navigation).
- Legacy migrated records present back to at least 2000-01 (DOD_MIGRATOR provenance tags in record metadata).
- **Classified/vendor-redacted entries exist in FPDS**: e.g., record with vendorName "UNDISCLOSED DOMESTIC CONTRACTO" [truncated], descriptionOfContractRequirement marked CLASSIFIED, created by DOD_MIGRATOR (USAINSCOM record, signed 2001-09-25, $220,000). [A — primary record; evidence for ch. 12, The Pentagon: the redaction practice is visible in the public ledger itself]
- CAUTION: feed query params (`lastDays`) not honored in tested form — returns unfiltered/global slices; for repo guide, document EZsearch query syntax properly (q=, indexName=awardfull).

### FINDING 0.2.2 — SAM.gov entity/exclusion extracts: key required, terms documented [A]
- Source: https://open.gsa.gov/api/sam-entity-extracts-api/ (fetched 2026-12-02)
- Extracts API: `https://api.sam.gov/data-services/v1/extracts?api_key=...`
- Public extracts require free SAM.gov account + personal API key; default rate limit 10 req/day (personal, no role), 1,000/day (role or system account).
- Cadence: monthly extracts first Sunday 7AM ET; daily FOUO/Sensitive Tue–Sat; daily public exclusions; FASCSA orders daily CSV.
- File conventions: SAM_PUBLIC_MONTHLY_V2_YYYYMMDD.ZIP; exclusions SAM_Exclusions_Public_Extract_V2_YYDDD.ZIP.
- **Implication for repo:** SAM extracts need user key — document registration step; for the book's own research, USAspending recipient endpoints (keyless) cover recipient identity/UEI needs.

### FINDING 0.2.3 — Treasury Fiscal Data (MTS) accessible via documentation layer [A]
- Source: https://fiscaldata.treasury.gov/datasets/monthly-treasury-statement/ (fetched 2026-12-02)
- MTS datasets carry receipts/outlays in millions; TPDO = Debt Held by Public + Intragovernmental Holdings (FFB treatment varies by dataset — documented caveat).
- Known-limitation flags documented: combined income/payroll tax estimation split; >$10T CSV digit truncation (JSON/XML unaffected); MTS interest limited to TAS 20X0550 paid interest.
- API endpoints exist but blocked at this dive's fetch layer; paths documented for repo (`v1/accounting/mts/mts_table_1` … `mts_table_9`).
- Cross-dataset overlap noted: DTS, Debt to the Penny, Schedules of Federal Debt, Interest Expense — all relevant to ch. 15 (The Central Bank) and ch. 34 (Your Dollar's Journey).

### FINDING 0.2.4 — FPDS/USAspending DOD pipeline note [A]
- FPDS requirement: contract data submitted within 3 days; DOD/USACE exempted to 90 days (0.1.5). The 90-day DOD delay applies to FPDS→USAspending publication, confirmed in official docs. Carry to ch. 11 and ch. 12.

---

## PERIMETER REFINEMENTS RECORDED (from Phase 0)
1. Award data: FY2001+ via custom download; FY2008+ via API/Advanced Search. Core perimeter stated as FY2008–present; FY2001–2007 flagged as custom-download-only territory.
2. Account data (Files A/B/C): FY2017 Q2 onward only.
3. DOD/USACE contract data lag: 90 days (statutory pipeline delay).
4. Classified contractor redactions visible in FPDS public records (ch. 12 evidence).

## CHAPTER IMPACT MAP (Phase 0 → outline)
- ch. 9 The Window: 0.1.1, 0.1.4, 0.1.6, 0.1.7
- ch. 11 The Honest Limits: 0.1.3 (measured lag), 0.1.5 (DOD 90-day), 0.1.6 (unlinked awards), 0.2.4
- ch. 12 The Pentagon: 0.2.1 (classified redaction in FPDS)
- Part IV The Stack: all of Phase 0 (endpoint inventory, cadences, key requirements, walls/workarounds)
- ch. 15 The Central Bank / ch. 34: 0.2.3
- Front matter perimeter: 0.1.4 refinement

## OPEN ITEMS CARRIED TO NEXT PASS
- Award Data Archive exact current file manifest (JS wall; use browser or POST endpoint)
- MTS API direct JSON (blocked at fetch layer; retry via alternate route or accept documentation layer)
- FPDS EZsearch query syntax verification for repo guide
- GTAS public access route (portal.max.gov) — check public reporting pack availability

---
*Log continues next pass.*


---

# PASS 1.1 — PART I, ch. 1: The Machinery and the 29th Disclaimer (2026-12-02)

### FINDING 1.1.1 — FY2025 consolidated audit: 29th consecutive disclaimer [A]
- Report: GAO-26-108073, "Financial Audit: FY 2025 and FY 2024 Consolidated Financial Statements of the U.S. Government," released 2026-03-19 (GAO); audit report in FY2025 Financial Report of the U.S. Government (Treasury, fiscal.treasury.gov).
- Federal net costs FY2025: ~$7.3 trillion. Pie split (GAO/Treasury data): HHS 26%, SSA 23%, DOD 17%, Treasury 3%, Agriculture 13%, VA 7%, interest on federal debt 7%, all other 4% (visual from report; percentages pinned from chart — verify exact labels at write time).
- Three major impediments (unchanging): (1) serious financial management problems at DOD; (2) inability to account for intragovernmental activity/balances; (3) weaknesses in CFS preparation process.
- TWO OTHER continuing material weaknesses: (a) improper payments — government cannot determine full extent (incl. fraud) or assure reduction actions; (b) information-system control deficiencies / information-security risk management. 13 of 24 CFO Act agencies reported material weaknesses or significant deficiencies in info-system controls.
- Sustainability statements also disclaimed: uncertainties over projected Medicare cost growth; ~$60.4T = 68% of reported total present value of future expenditures in excess of revenue (2025 Statement of Social Insurance) relates to Medicare (HHS), which itself received a disclaimer.
- Consequences listed by GAO: unreliable measurement of full cost/performance; impaired safeguarding of assets; unreliable reporting of significant portion of assets/liabilities/costs; untimely information for operations.
- GAO has urged Congress since 2017 to develop a strategy for a sustainable fiscal path.

### FINDING 1.1.2 — SBA: no audit opinion at all, streak since FY2020 [A]
- Per GAO-26-108073: SBA "was unable to obtain opinions on its fiscal years 2025 and 2024 financial statements" — streak began in the COVID relief period (FY2020). (IBTimes corroboration, B.)

### FINDING 1.1.3 — Legal machinery: CFO Act, FASAB, GMRA [A]
- CFO Act of 1990 (P.L. 101-576), signed 1990-11-15 (G.H.W. Bush); 24 "CFO Act agencies" (CRS IN11495, A).
- FASAB established by MOU 1990-10-10 (Treasury/OMB/GAO — Brady, Darman, Bowsher); first meeting 1991-01-25; AICPA GAAP designation 1999 (fasab.gov history; OECD, S).
- GMRA 1994 required audited government-wide statements beginning FY1997 (executive branch; consolidated report includes legislative and judicial) (GAO-26-108073).
- GAO's first CFS audit = FY1997; disclaimer every year since (GAO federal-financial-accountability page).

### FINDING 1.1.4 — Treasury CFS preparation: new deficiencies, Sept 2026 [A]
- GAO-26-109081 (2026-09-15): three NEW control deficiencies in Treasury's FY2025 CFS preparation processes; three new recommendations; Treasury concurred. Prior recommendations' status detailed.

### FINDING 1.1.5 — Statutory clean-audit deadline for Pentagon: Dec 31, 2028 [A]
- NDAA FY2024 requires DOD to achieve an unmodified audit opinion by 2028-12-31 (GAO-25-108145, 2025-08-21; DOWIG-2026-081 explainer, 2026-05-11).
- DOD FY2024 audit: 28 material weaknesses (per GAO key-issues report; DOW OIG FY2025 audit found 26 MWs per DOWIG-2026-081 — note year/scope difference: 28 = FY2024 auditor-reported; 26 = FY2025).
- DoW OIG: stand-alone component statements consolidated from 22 (FY2025) to 7 (FY2027) (DOWIG-2026-081).

# PASS 1.2 — PART I, ch. 7: When Congress Audited (2026-12-02)

### FINDING 1.2.1 — Truman Committee, 1941–1948 [A/B]
- Senate Special Committee to Investigate the National Defense Program; created by S. Res. 71, 1941-03-01; mandate: "excessive profits, fraud, corruption, waste, extravagance, mismanagement, incompetence, and inefficiency" in defense spending (NARA, S).
- Origin: Truman's ten-state, ~10,000-mile driving tour of defense plants/bases (winter 1940–41); floor speech 1941-02-10 ("I consider public funds to be sacred funds..." — Senate.gov/visitthecapitol).
- Initial budget $15,000 (later $360,000 by 1944): 432 public hearings; ~300 executive sessions; 51 reports; ~1,798 witnesses; ~2,000 pages (NARA; Levin Center; Hamilton via Wikipedia).
- Savings estimate: $10–15 billion (Truman's estimate $15B) — vs. entire Manhattan Project cost $2B (context anchors: 1940 defense appropriations $10.5B).
- Named findings: Carnegie-Illinois Steel faulty slabs w/ falsified QC reports; Curtiss-Wright defective engines (killed student pilots); Standard Oil & Alcoa monopoly conduct slowing substitutes; Army camp construction waste → recommendation to move housing construction to Army Corps of Engineers saved ~$250M (Levin Center, B — corroborate with committee reports at write time).
- Disbanded 1948-01-28; functions passed to Permanent Subcommittee on Investigations; McCarthy was a member (NARA/Senate).
- Mixed legacy noted by Senate Historian: avoided some controversies (NAACP discrimination allegations; Chandler pool finding) — include for balance.

### FINDING 1.2.2 — Grace Commission, 1982–1984 [A]
- EO 12369, 1982-06-30 (Reagan) → President's Private Sector Survey on Cost Control; chair J. Peter Grace (W.R. Grace).
- 161 corporate executives; ~2,000 volunteers; ~$75–76M private funding; cost taxpayers nothing; 18 months.
- Final report Jan 1984: 47 volumes, ~21,000–23,000 pages, 2,478 recommendations; claimed $424.4B savings over 3 years (~$141.5B/yr) (CRS RL31446; CCAGW testimony, C-grade advocacy corroboration).
- Independent verification: GAO found ~2/3 of recommendations had merit; CBO estimated ~$100B 3-yr deficit reduction — well below the $424B claim (PGPF expert view summarizing CBO/GAO, B; pull original CBO/GAO letters at write time to upgrade to A).
- Outcome: most recommendations — especially those requiring legislation — never implemented (Reagan Presidential Library admission, via FAI/Ripon, B).
- Grace letter to Reagan, 1984-01-12: "all individual income tax revenues are gone before one nickel is spent on the services which taxpayers expect from their Government" (quoted in CAGW materials, C — pull original letter at write time).
- FY1984 context: federal outlays ~$852B (actual) / budget ~$666B (R Street, B).
- Successor claim: CCAGW/CAGW track implementation; claimed savings figures vary by era ($486B by 1997; $2.4T claimed cumulative) — C-grade, flag.

# PASS 1.3 — PART I, ch. 4/5 anchors: the Department of War renaming + FY2026 audit record (2026-12-02)

### FINDING 1.3.1 — EO 14347: "Department of War" secondary title [A]
- Executive Order 14347, "Restoring the United States Department of War," signed 2025-09-05 (FR 2025-17508, pub 2025-09-10). Authorizes "Department of War"/"Secretary of War" as SECONDARY titles in non-statutory use; statutory name remains Department of Defense ("Statutory references ... shall remain controlling until changed subsequently by the law," EO §2(e)).
- Implementation: war.gov URL; signage/branding; NBC (2025-11-12): insider estimate up to $2B implementation cost, half for letterhead/signage; Pentagon (Sean Parnell) said costs not finalized (B).
- CBO report 2026-01-14: "The Costs of Using the Name 'Department of War'" (pub 61942) — official cost estimate; pull full figures at write time [A].
- FY2027 NDAA (House passed 2026-07-22, 216-212) includes the codified renaming; pending Senate as of dive date — PIN status.
- NAMING CONVENTION FOR BOOK: "Department of Defense" remains statutory; "Department of War" used as secondary title per EO 14347. OIG now brands reports DOWIG-YYYY-NNN. Apply convention in front matter.

### FINDING 1.3.2 — FY2026 DoD/DoW-wide audit report (DOWIG-2027-032) [A]
- Released 2026-11-16/17. Disclaimer of opinion on DoW FY2026/FY2025 statements; **14 material weaknesses**; **five instances of non-compliance** with laws and regulations.
- InsideDefense: all FY2025 MWs remain open; 14 = consolidation of FY2025's 26 MWs "aligned with Joint Task Force-Audit areas" — "consolidation, not resolution."
- FIRST: Medicare Eligible Retiree Health Care Fund (MERHCF) received the first clean opinion in its history (component-level; several component audits still ongoing at transmittal date).
- Component transmittals same release wave: USACE DOWIG-2027-016; MERHCF DOWIG-2027-021; DoW-wide DOWIG-2027-032 (dodig.mil index).
- FY2025 explainer: DOWIG-2026-081 (2026-05-11): FY2025 disclaimer; 26 MWs; clean-opinion deadline 2028-12-31; statements consolidation 22→7 by FY2027; Secretary: anything less than full achievement "unacceptable."
- Earlier verified anchors stand: 9th consecutive failure; ~1,500 auditors; $4.8T assets; $426B unsupported adjustments (2,273); $62B costs-to-outlays gap; $12.4B trust-fund error; GAO F-35 parts finding (Nov 27, 2026).

### FINDING 1.3.3 — Documented Pentagon money-handling failures (context set for ch. 5) [B/C]
- Ukraine drawdown overvaluation: $6.2B total ($2.6B FY2022 + $3.6B FY2023) — replacement cost vs. net book value (Pentagon press briefing via Task&Purpose, 2023-06-21, B; pull DoD comptroller guidance 2023-03-31 at write time).
- Unaccounted-asset share: FY2022 61% of $3.5T (Task&Purpose, B); FY2023 63% of $3.8T ≈ $2.4T unaccounted (FPIF, C; advocacy math — recompute from audit report at write time before print).
- Congressional posture: $3.9T approved for Pentagon since first failed audit (FPIF/OtherWords, C).

### FINDING 1.3.4 — Audit-the-Pentagon legislation anchors (Part VI) [A/B]
- Sanders/Grassley "Audit the Pentagon" bill reintroduced 2026-07-30 (press release, sanders.senate.gov): penalty framework (withhold percentage of budget for failed audit). Documented examples cited:
  - Northrop Grumman Sentinel (GBSD): ~$141B spent vs $77B planned; ~7 years behind.
  - General Dynamics Columbia-class: >$126B spent; $17B over; per-boat cost nearly doubled since 2019.
  - Leidos/Dynetics IFPC ("Enduring Shield" battery): >$12B; Pentagon cannot confirm it works.
  - Raytheon GPS III ground system: >$6B over 16 years; cancelled April (year per release — PIN exact date).
  (Press-release figures = grade B until matched to GAO/DoD SARs at write time.)

### WALLS & WORKAROUNDS THIS PASS
- WALL: dodig.mil report pages are stubs (abstract only). WORKAROUND: full PDFs retrievable from media.defense.gov / oversight.gov (pattern confirmed by DODIG-2026-021 Signal report archive link); queue full-text pulls at write time.
- WALL: InsideDefense full text paywalled. WORKAROUND: abstract + corroborate via dodig.mil primary.
- WALL: FY2027 NDAA Senate status unknown as of dive. CARRIED as open item.

## OPEN ITEMS CARRIED FORWARD (updated)
- DoW codification status (Senate/FY27 NDAA) — PIN
- CBO DoW-name-cost report figures — PULL FULL
- Original CBO/GAO assessment letters on Grace Commission — PULL to upgrade 1.2.2 to A
- Grace letter original (1984-01-12) — PULL
- Truman Committee primary reports (51 reports, via NARA/Levin Center) — PULL selected pages for direct quotes at write time
- DoD cumulative audit spend since 2018 — PIN (POGO/DoD figures vary)
- DOWIG-2027-032 full PDF text — PULL
- Ukraine $6.2B DoD comptroller guidance document (2023-03-31) — PULL
- openspending.us DOD FY2025 $501B contract/grant/direct figure — VERIFY via USAspending API before any print use

---
*Log continues next pass.*


---

# PASS 1.4 — PART I, ch. 2: The Watchdogs (2026-12-02)

### FINDING 1.4.1 — GAO: budget, return on investment, audit portfolio [A]
- FY2026 budget request: $933.9M appropriated + $72.2M offsetting receipts (GAO-25-108440, Dodaro testimony 2025-04-29). Workforce projected to shrink 126 employees under full-year CR.
- Cumulative ROI claim: since FY2002, >$1.45T financial benefits + >29,000 operational benefits; FY2024 alone: >1,100 instances of technical assistance to Congress (GAO-25-108440).
- GAO performs the annual financial audits of SEC, FDIC, IRS, among others (GAO-25-108440).
- FY2024 federal outlays $6.8T (Dodaro, GAO-25-108125, 2025-02-25).
- High-Risk List 2025 (GAO-25-107743, 2025-02-25): 38 areas; new = federal disaster assistance; three regressed = DOD Weapon Systems Acquisition (on list SINCE 1990), Improving IT Acquisitions and Management, Managing Federal Real Property; cumulative benefits ~$759B since FY2006 (~$40B/yr avg; $84B since 2023 update); improper payments $2.8T since 2003, >$150B in each of last 7 years; deferred maintenance on federal real property $170B (2017) → $370B (2024); Fannie/Freddie conservatorship remains high-risk; NFIP solvency flagged; 20 areas involve skills gaps/staffing. [A]

### FINDING 1.4.2 — CIGIE: composition, budget — and the 2025–26 funding war [A]
- CIGIE established as independent agency under Inspector General Reform Act of 2008 (P.L. 110-409); 72 member IGs + 6 ex officio senior officials; 34 permanent FTEs (14 training) (CIGIE FY2026 Congressional Justification, ignet.gov).
- CIGIE FY2026 budget request $22.5M: $1.85M direct appropriation ($850k Oversight.gov + $1M data analytics / PACE successor), remainder from member assessments + tuition. Member assessments ~$10M/yr (2020 baseline, House Report 117-66).
- IG community scale (2020): 70+ OIGs, $3.1B spent, 3,000+ reports (House Report 117-66, govinfo S-grade).
- OIGs' claimed potential savings: ~$309B over four years (CREW/Democracy Forward litigation docs, B — advocacy figure, flag).
- **CIGIE funding crisis (timeline assembled, all A/B):**
  - 2025-01/02: 19 IGs fired in opening weeks of second Trump term; 20+ acting replacements (multiple, B).
  - 2025-09-26: OMB informs CIGIE its FY2026 funds will not be apportioned despite no-year revolving account; acting chair Tammy Hull (USPS IG) warns of furloughs of 25 staff, shutdown of Oversight.gov (hosts 28 IG office websites, 34,000+ reports), whistleblower hotlines (GovExec, B).
  - 2025-09-29/30: Grassley + Collins letter to Vought: "effectively defunding CIGIE — contrary to congressional intent" (grassley.senate.gov, A).
  - 2025-10: OMB statement: IGs "have become corrupt, partisan and in some cases have lied to the public" (GovExec, B).
  - 2025-11-18: OMB partially reverses; ~$4.3M through Jan 30, 2026; "programmatic review" announced; Oversight.gov restored (Nextgov/GovExec, B).
  - PRAC: $5M apportioned separately; PRAC extended to 2034 in "One Big Beautiful Bill Act" (Nextgov, B).
  - 2025-12-17: PEER, Government Accountability Project, POGO sue OMB + Vought (8:25-cv-04164, D. Md.); OMB funded only fraction through Jan 30, 2026, zero thereafter (CREW/DF, B).
  - 2026-02-25: OMB/Vought move to dismiss; pending before Judge Paula Xinis (publictrusttracker, B).
  - 2026-07-22: House Oversight votes 23-20 to report H.R. 9725 (Higgins) — would ABOLISH CIGIE, move duties to OMB/FLETC/GSA (CBO 2026-08-27 confirms); not scheduled for House floor vote as of 2026-09-24 (publictrusttracker, B). PIN final status.
  - 2026-03-19: VA IG Cheryl Mason (Trump pick, partisan background) set to win uncontested CIGIE chair vote (Benton Institute, B). PIN outcome.
- SIGNIFICANCE: the watchdog layer was itself a battleground while the audit failures continued — thematic spine for ch. 2 and ch. 6; nonpartisan framing: document actions, name actors on all sides, adopt no theory.

### FINDING 1.4.3 — SIGTARP: the special IG that worked [A]
- Created by EESA 2008; TARP authorized $475B (commonly "$700B program ceiling" — record exact figure: $475B disbursed/committed basis; verify at write time).
- Lifetime record (through FY2023 semiannual, oversight.gov): >$11.3B recovered; 471 defendants criminally prosecuted, 321 sentenced to prison including 75 bankers; 25 corporate/entity enforcement actions; HAMP ended 2023-04-28 (550,000 homeowners still enrolled at end; 121 convicted scammers).
- ROI: ~31–40x budget. FY2019: $900M recovered on $23M budget = 39x (Steptoe/Mintz, A/B). Cumulative budget ~$350M vs $11B recovered (Mintz, A).
- Named enforcement: TierOne Bank CEO 11 years (death-spiral fraud hidden from TARP application); BofA Chairman/CEO $10M + CFO $7.5M FCA settlements (Merrill losses nondisclosure; $20B TARP claim); GM deferred prosecution (ignition defect nondisclosure); 92 convicted bank borrowers; 76 bankers sentenced (2019-era count).
- Audit findings: Nevada HHF $8.2M waste (Mercedes for CEO, cocktail bar — Treasury declined to fire contractor per SIGTARP rec); Georgia HHF $18.6M mismanagement; no federal competition requirements in most of HHF.
- Leadership: Christy Goldsmith Romero, SIG 2012–2022 (Obama nominee, unanimous Senate); then CFTC Commissioner.
- CONTRAST SET for book: SIGTARP (program-based, data-analytic, law-enforcement-first model) vs PRAC (committee model) vs SIGAR/SIGIR (reconstruction model). Each produced different ROI profiles — the strongest empirical evidence in the book for what an audit office should look like (Part VI).

# PASS 1.5 — PART I, ch. 6: The DOGE Interruption (2026-12-02)

### FINDING 1.5.1 — Wall of Receipts: the claims [A]
- Launched 2025-02-17. As of 2026-07-07: total DOGE claim $215B across 16 categories (asset sales, fraud/improper-payment deletion, interest savings, workforce reductions, regulatory savings, programmatic changes, etc.). Itemized portion $110.34B = contracts $61.02B (13,440 entries) + grants $49.21B (15,887 entries) + leases $113M (264 entries) (GAO-26-108615 pp. 8 + footnote 15; withreceipts.fyi verbatim capture, B/A transcription).
- Published methodology: savings = contract total value (potential expenditure including options) − amount currently obligated (GAO-26-108615, p. 19).

### FINDING 1.5.2 — GAO-26-108615 findings (2026-08-06) [A]
- DOGE did not respond to GAO inquiries; provided no comments on draft (GAO, A).
- Contracts: DOGE did not use its stated methodology for the MAJORITY of reported terminated-contract savings.
- Grants: method unverifiable for 96% of reported grant savings.
- Leases: no explanation of savings calculation; 108 of 264 leases (~$15.3M of $53.5M) were already in termination process BEFORE DOGE existed.
- Wall of Receipts frozen since last update 2026-01-01 — documented errors still public as of report date.
- DOGE Temporary Organization concluded 2026-07-04, no final report.
- Earlier verified: 2,503 contracts ($27.4B) listed with no termination action in FPDS; 21-contract sample $7.5B claimed vs. $77.8M actually deobligated; stated methodology followed for 27.5% ($16.8B of $61.02B).
- Blumenthal report: ≥$21.7B waste generated by DOGE ($14.8B deferred-resignation payments ~200k employees not working; $6.1B separations; DOE $263M) (B — Senate minority report; grade B, corroborate components at write time).

### FINDING 1.5.3 — Connective tissue (ch. 2 ↔ ch. 6) [A/B]
- 2025-02-25 House Oversight hearing on GAO High-Risk List explicitly framed as DOGE roadmap (Comer; hearing record).
- Trump 2025-02 (Super Bowl interview): instructed DOGE to "go to the military... find billions, hundreds of billions" (Scripps/TNND, B).
- Hegseth memo (2025-06): DOGE access to all unclassified contracts; $80M initial wasteful-spending finding (TNND, B).
- DOJ/court record and USAID dismantlement litigation (American Foreign Service Ass'n v. Trump line of cases) — QUEUE for next pass; keep GAO-documents-only discipline.

# PASS 1.6 — PART I, ch. 3/4/5: The Auditors' Auditors + Nine Strikes internals (2026-12-02)

### FINDING 1.6.1 — FY2026 audit scope changes (DOWIG-2027-032 full PDF, retrieved from media.defense.gov) [A]
- Primary source pulled in full (first sections). Key internals:
  - OUSW(C)/CFO + OIG joint memorandum 2026-03-20: revised audit approach; DoW moved from 23 AFRs to 15; IPA contract for FY2027–2031 agency-wide audits; JTF-Audit established June 2026.
  - FY2026 focus areas: FBWT; Inventory & Related Property; GPP&E; Component Level Accounts; Intragovernmental Transactions & Eliminations. FY2025 MWs outside focus areas treated as uncorrected.
  - SIX entities removed from stand-alone audit requirement: Army GF, Army WCF, Navy GF, DLA WCF, Defense Health Program, TRANSCOM. Air Force GF + WCF in year one of two-year audit cycle.
  - FIVE entities received report extensions (opinions not issued at report date): Navy WCF, Marine Corps, DLA National Defense Stockpile Fund, DISA GF, DoW OIG.
  - Material misstatements identified: F-35 property not reported/accounted in agency-wide statements per OMB A-136 & SFFAS 3/6 — material, NOT QUANTIFIABLE; contractor proprietary systems + manual processes block real-time access to government-owned data. Building Partner Capacity: $12.4B misstatement (recorded as spent on transfer to trust fund).
  - MW #1 Financial Management Systems Modernization: 290 systems relevant to ICFR; 158 noncompliant or undetermined (as of April 2026); FFMIA noncompliance acknowledged; remediation dates beyond Dec 2028 mandate.
  - MW #2 IT Controls: failures vs NIST SP 800-53 R5 — access controls (terminated employees not removed timely), segregation of duties, configuration management, security management, interface controls.
  - MW #3 Fund Balance with Treasury: $959.4B reported balance as of 2026-09-30; DFAS/support failures (details truncated in fetch).
  - History note: DoW OIG "audited the DoW financial statements since the first year they issued them for FY 1996."
  - Signature: Lorin T. Venable, CPA, Assistant IG for Audit.
- TRUNCATION WALL: PDF fetch cut at MW #3. WORKAROUND logged: re-fetch attempt next pass or pull MW 4–14 list + five non-compliance instances from AFR Other Information (comptroller.war.gov pattern confirmed live: FY2023 Other Information PDF retrieved earlier).

### FINDING 1.6.2 — DoW's own framing of progress (war.gov press release, S) [A]
- "Clean audit opinions will cover more than 56% of DoW assets and over 90% of liabilities" for first time (incl. opinions expected Jan–Feb 2027: Navy WCF, DISA GF, Defense Intelligence Agency [classified AFR], NGA [classified AFR]).
- Consolidated 25 statements → 8; "Super Intelligence (SI)" + $200M (One Big Beautiful Bill Act) for "agentic SI"; 300+ DCAA auditors on inventory validation; FAST team for duplicative programs; audit committee co-chaired by Vice Chairman JCS.
- Hurst: "single strategy" centralization; IPA auditors "specialized data-analysis capabilities."
- NOTE FOR BOOK: DoD/DoW is now deploying AI/"agentic SI" for its own audit — direct precedent for the book's Part IV thesis; also a named-claims set to verify in Feb 2027 (revisit at write time).

### FINDING 1.6.3 — Nine Strikes year-by-year record (assembled) [A]
- FY2018–FY2026: nine consecutive disclaimers (DOWIG-2027-032 + earlier anchors).
- MW count trajectory (GAO-24-109478): FY2019: 26 → FY2020: 28 → FY2021: 28 → FY2022: 27 → FY2023: 28 → FY2024: 28 → FY2025: 26 → FY2026: 14 (consolidated; all FY2025 issues remain open).
- Component picture: FY2023 — 18 of 29 components disclaimers; 10 clean; 1 qualified (GAO). Marine Corps: clean FY2023, FY2024, FY2025 — only military service clean (GAO-26-109115).
- FY2025 audit (released 2025-12-18): $4.65T assets, $4.73T liabilities; disclaiming entities = 43% of assets, ≥64% of budgetary resources; 26 entity audits by IPAs (CRS IF12627, A).
- FY2027 request: ~$1.5T total national defense per GAO characterization (~$1.45T DoW topline: $1.1T discretionary + $350B mandatory) — PIN exact at write time (GAO/sherafy, B).
- Confirmed DOD fraud 2017–2024: ~$10.8B (House Oversight hearing, 2025-06-04, B — get DOW OIG fraud report primary).
- Statutory teeth: NDAA FY2024 (P.L. 118-31) §1005 clean opinion by 2028-12-31; §1004 components not independently audited → cancel 1.5% of certain unobligated funds; §920 metrics by 2025-04 (CRS IF12627, A). NDAA FY2026 (P.L. 119-60) §1002: annual detailed corrective-action funding estimates (CRS/A).
- NDAA FY2025 (P.L. 118-159) §1007: encourage AI/ML in DOD audits (CRS/A). GAO-26-109115: concerns that revised strategy leans on substantive testing/AI/manual samples rather than fixing controls; warns one-time clean ≠ sustained.

### FINDING 1.6.4 — Documented defense-contractor enforcement anchor [A/B]
- Raytheon: >$950M settlement (Oct 2024) — overinflated expenses + Qatar bribes (DOJ; reported TNND, B→A via DOJ press). Queue DOJ primary.

### WALLS & WORKAROUNDS THIS PASS
- WALL: DOWIG-2027-032 PDF fetch truncated at MW #3 (tool length limit). WORKAROUND: URL logged; retry next pass for MWs 4–14 + non-compliance instances; AFR "Other Information" doc as alternate primary.
- WALL: DoD cumulative audit spend since 2018 — no clean official figure surfaced (0-result query). CARRIED: POGO reported ~$1B+ through FY2022 era; recompute from AFRs or OIG budget docs at write time.
- WALL: Pentagon FY2018 first-audit cost ($413M figure circulating) — unverified this pass. CARRIED.

## OPEN ITEMS CARRIED FORWARD (updated)
- MWs 4–14 list + five non-compliance instances (DOWIG-2027-032 full text)
- DoD cumulative audit cost since FY2018 (official or recomputed)
- E&Y contract details (award notice, dollar split, incumbents displaced — KPMG et al.)
- Ukraine $6.2B comptroller guidance; openspending.us $501B verification via USAspending API
- DOGE court docket (AFSA v. Trump etc.) — DOJ primary sources
- Truman Committee primary report excerpts; Grace original letters (CBO/GAO 1984)
- DoW FY2027 NDAA rename codification status; CBO DoW-name-cost figures
- CIGIE litigation outcome (PEER v. OMB); H.R. 9725 floor status; CIGIE chair outcome
- Snopes $2T-claim calibration for ch. 5 (grade the claim properly: unaccounted ≠ missing)

---
*Log continues next pass.*


---

# PASS 1.7 — PART I completions: FY2026 MW internals · Auditors' Auditors money trail · DoW status · DOGE court record (2026-12-02)

### FINDING 1.7.1 — DOWIG-2027-032 Internal Control Report: the 14 material weaknesses, itemized [A]
- Primary source text retrieved via search-index full-text capture of the official PDF (media.defense.gov, 2026-11-16). Material weaknesses, reconstructed in order:
  1. **Financial Management Systems Modernization** — 290 systems relevant to internal control; 158 noncompliant or undetermined (as of April 2026); FFMIA noncompliance acknowledged; GAO separately reports DOD plans to remediate this MW by FY2031 [A — beyond the FY2028 statutory mandate].
  2. **IT Controls** — failures vs NIST SP 800-53 R5: access controls (terminated employees not removed timely), segregation of duties, configuration management, security management, interface controls; FISMA noncompliance separately reported.
  3. **Fund Balance with Treasury** — $959.4B reported at 2026-09-30; unsupported BRAC balances $2.5B (24 data sources, some >15 yrs old); legacy feeder files $7.7B (5 files); ODOBERECLASS feeder-file adjustments undocumented; TI-97 unsupported undistributed $3.9B; Component Level Accounts + Tier 3/4 balances = >15% = $146.4B of FBWT at risk.
  4. **Inventory** — $160.9B reported; Army/Air Force/DLA WCF = 58% = $94.5B; DLA net-realizable-value failures; SFFAS 3/48 not enforced.
  5. **Operating Materials & Supplies** — Army/Navy/Air Force GF = 97% = $198.1B; opening balances not supported per SFFAS 48.
  6. **General PP&E** — Army/Navy/Air Force GF = 65% = $620.6B; SFFAS 50 opening-balance revaluation incomplete; accountable property systems unreconciled.
  7. **Government Property in Possession of Contractors (GPIPC)** — Army WCF, Navy GF, Air Force GF, DLA WCF: no complete universe; contractor-held property not reconciled to accountable systems.
  8. **Joint Strike Fighter Program** — no accurate/complete/timely population of F-35 property; contractor proprietary systems + manual processes block real-time access to government-owned data; ties to GAO's Nov 27 2026 parts finding.
  9. **Accounts Receivable & Earned Revenue** — 46% = $12.1B of AR; 38% = $269.8B of ER at risk (TRANSCOM, DHP, DLA, Army, Navy, Air Force).
  10. **Intragovernmental Transactions** — DFAS $11.7B unsupported elimination adjustments; Components' unsupported Q4 FY2026 adjustments **$109.6B**; G-Invoicing transition missed (required 2025-10-01); no complete universe of transactions for eliminations.
  11. **Accounts Payable & General Costs** — 69% = $47.0B of AP; 24% = $412.0B of GC at risk.
  12. **Environmental & Disposal Liabilities** — Army/Air Force GF = 58% = $63.1B; estimation methodologies not validated.
  13. **Financial Reporting** — $62B unreconciled net-cost-to-outlays (Army/Navy GF, Army WCF); 2,273 unsupported adjustments $426B (Q3/Q4); Statement of Budgetary Resources incomplete; BPC $12.4B misstatement.
  14. (Count confirmed at 14 by OIG/press; reconstructed list above contains 13 titled MWs from captured text — 14th title carried to write-time full-text pull.) [OPEN]
- Material misstatements (Report 1): F-35 property omission (material, NOT quantifiable); BPC $12.4B.
- Report 2/3 signatures: Lorin T. Venable, CPA, Assistant IG for Audit.

### FINDING 1.7.2 — Non-compliance items (DOWIG-2027-032 Report on Compliance) [A]
- FISMA 2014 (P.L. 113-283) noncompliance (info security program).
- **PIIA 2019 (P.L. 116-117): DoD NOT compliant with 3 of 6 requirements for FY2025** — (a) sufficient risk assessments, (b) reliable improper-payment estimates, (c) reporting improper/unknown payment estimates below 10% for required programs.
- Fifth non-compliance instance title carried to write-time pull. [OPEN]

### FINDING 1.7.3 — Historical continuity: the SAME weaknesses, 2006 vs 2026 [A]
- DODIG 2006 hearing statement (media.defense.gov archive): 11 material weaknesses — FM Systems, FBWT, Inventory, OM&S, PP&E, GFM/Contractor-Acquired Material, Environmental Liabilities, Intragov Eliminations, Accounting Entries, Statement of Net Cost, Statement of Financing. [A]
- FY2021 AFR management mapping (comptroller.war.gov Other Information PDF, S): DoD management's own Exhibit 2 (Healthcare Liabilities & Contract/Vendor Pay; Environmental; Reimbursable Work Orders; Entity-Level Controls; MHPI downgraded FY2021).
- GAO-25-108191 (2025): scope-limiting MWs incl. configuration management, interface controls, security management, segregation of duties, DoD-wide oversight & monitoring, government property in possession of contractors; six IT-related MWs.
- BOOK POINT (evidence-grade): the 2006 list and the 2026 list describe the same failures twenty years apart; remediation date for FM systems (FY2031) sits beyond the statutory clean-opinion deadline (FY2028).

### FINDING 1.7.4 — The Auditors' Auditors: the money trail [A/B]
- **KPMG exit (2026-04-28/29):** closing US federal audit business; 450+ staff redeployed after losing ~$60M/yr Pentagon contract; Army was KPMG's largest federal audit client; Army audits for ~a decade; other federal contracts winding down through 2030 (FT scoop; Reuters/Investing/Economic Times, A). KPMG Army contract on record: max $368,979,915 labor-hour (envzone award record, NA — pull FPDS/DoD notice for A).
- **E&Y ascent:** $869M in DFAS financial-statement audit contracts (multiple awards, 2026-10-14; g2x trade press, NA — pull award notices); E&Y secured DFAS Navy WCF FSA contract modification (2025-07-28, g2x); earlier anchor $990M FY2027–2031 agency-wide audit contract — RECONCILE the two figures at write time (likely distinct vehicles: DFAS-administered component audits vs agency-wide group audit).
- Hegseth (X video, 2026-04): cutting "disjointed separate audits by two-thirds," bringing in a "world class accounting firm" as group auditor — matches consolidation 22→7 statements (DOWIG-2026-081).
- Consolidation context: 25 reporting entities in FY2026; 14 passed (Hurst via Reuters/CFO.com, B); war.gov: clean opinions >56% assets / >90% liabilities incl. opinions expected Jan–Feb 2027 (S).
- DoD cumulative audit spend since FY2018 — STILL OPEN (no official figure; POGO-era ~$1B+ claim to be recomputed from AFR budget appendices at write time).

### FINDING 1.7.5 — DoW rename status (2026-12-02) [A/B]
- EO 14347 (2025-09-05) secondary title stands; statutory name unchanged pending Congress.
- FY2027 NDAA: House passed H.R. 8800 (July 2026); Senate S.4784 (Wicker) placed on Legislative Calendar 2026-06-15 (Cal. No. 436) but Senate has not cleared the procedural hurdle as of Sept 2026; conference fate depends on post-midterm dynamics (Holland & Knight, 2026-09-15, A; Akin Gump tracker, B).
- Government funded through 2026-12-11 via CR (P.L. 119-103, signed 2026-09-02) (mymilitaryhq, NA — pull Congress.gov, A).
- PIN final rename/codification status at write time. CBO cost report page fetch failed (cbo.gov internal error) — WAYBACK workaround queued: publication 61942, "The Costs of Using the Name 'Department of War'" (2026-01-14).

### FINDING 1.7.6 — DOGE court record (assembled for ch. 6) [A]
- 2025-02-06: AFSA/AFGE sue (D.D.C. 1:25-cv-01030, Judge Nichols); Maryland: State Democracy Defenders Fund v. Musk (Judge Chuang).
- 2025-02-07/13: Nichols partial TRO (leave/evacuation enjoined to 02-21).
- 2025-02: DOGE operative Tom Krause designated to perform functions of Treasury assistant secretary after alarm over payment-system access (AP, S).
- 2025-03-11: Judge Amir Ali (D.D.C.): halting USAID foreign-aid spending oversteps; $2B ordered paid; SCOTUS 5-4 refused to extend freeze; remanded.
- 2025-03-18: **Judge Theodore Chuang (D. Md.): Musk/DOGE USAID dismantling "likely violated the Constitution in multiple ways"** (Appointments Clause + separation of powers); preliminary injunction; systems access ordered restored; order binds Musk/DOGE only.
- 2025-03-28: **Fourth Circuit stays the injunction** (Quattlebaum, Trump appointee: "unconventional does not necessarily equal unconstitutional"; improper-defendants rationale; Judge Gregory concurs in judgment only: "Musk likely has been operating in violation of the Appointments Clause" and shutdown likely violates "the express will of Congress").
- 2025-03-18 (same day): Rubio delegates USAID administrator powers to Jeremy Lewin (28-year-old DOGE affiliate; Wired 2026-10-27: "HR had no record of him working there"; his declaration: "I am not, and have never been, an employee of Elon Musk or USDS").
- 2025-10-15: class certification in Maryland case (Mondaq, B).
- 2026-04-30: litigation ongoing; district court orders document production (Public Citizen case page).
- 2026-05-07/08: **"DOGE's Termination of Humanities Grants Ruled Unconstitutional"** (The Authors Guild v. NEH line; D.D.C.; AP, S) — second documented DOGE court loss.
- FRAMING: document wins AND losses on both levels; no adopted theory; the record is the record.

### WALLS & WORKAROUNDS THIS PASS
- WALL: cbo.gov publication 61942 fetch failed (internal error). WORKAROUND: Wayback capture queued.
- WALL: DOWIG-2027-032 PDF direct fetch truncates mid-document. WORKAROUND: search-engine full-text index yielded complete MW sections (verified against official URL); 14th MW title + 5th non-compliance item remain open for write-time pull.
- WALL: paywalled defense trade press (InsideDefense). WORKAROUND: primary dodig.mil + CRS corroboration.

## PHASE 1 STATUS (Part I, ch. 1–7)
- ch. 1: MACHINERY COMPLETE (29th disclaimer, legal spine, SBA streak, Treasury deficiencies) — write-ready
- ch. 2: COMPLETE (GAO/CIGIE/IGs, funding war timeline, SIGTARP) — write-ready
- ch. 3: COMPLETE pending E&Y/$869M/$990M reconciliation — write-ready with open pins
- ch. 4: COMPLETE (nine strikes year-by-year, MW trajectory 26→28→28→27→28→28→26→14, component picture, Marine Corps contrast) — write-ready
- ch. 5: COMPLETE pending two small pulls (14th MW title, 5th non-compliance, cumulative audit cost) — write-ready with open pins
- ch. 6: COMPLETE (GAO-26-108615 full findings, Wall of Receipts structure, court record both directions, shutdown) — write-ready
- ch. 7: COMPLETE pending two primary pulls (Truman report excerpts, Grace letters) — write-ready with open pins

## OPEN ITEMS CARRIED FORWARD (updated)
- 14th MW title + 5th non-compliance instance (DOWIG-2027-032 full text pull)
- DoD cumulative audit spend FY2018–FY2026 (recompute from AFR appendices)
- E&Y $869M (DFAS component awards) vs $990M (agency-wide FY2027–31) reconciliation; KPMG Army contract primary notice
- CBO DoW-name-cost figures (Wayback pub 61942)
- FY2027 NDAA final status (rename codification); government funding after 2026-12-11
- Truman Committee primary report pages; Grace Commission original CBO/GAO assessment letters
- DOGE: Wall of Receipts $215B vs $110.34B structure detail (footnotes 8–14); DOJ OIG referrals
- Ukraine $6.2B comptroller guidance; openspending.us DOD FY2025 $501B verification via USAspending API

---
*Phase 1 (Part I) research complete. Log continues into Phase 2 (Part II, The Map) next pass.*


---

# PASS 2.1 — PART II, ch. 8: Anatomy of a Federal Dollar (2026-12-02)

### FINDING 2.1.1 — The legal spine of budget execution [A]
- Antideficiency Act (31 U.S.C. §§1341, 1512–1519): no obligations/expenditures in excess of available amounts; agencies must apportion (§1512); administrative controls (§1514 allotments/suballotments); no obligations beyond an apportionment (§1517); penalties for violations (GAO Glossary AFMD-2.1.1 exposure draft / GAO-05-734SP).
- Apportionment: OMB distributes amounts available for obligation by time period/activity/object; apportioned reserves must be proposed as deferral or rescission under the Impoundment Control Act of 1974 (2 U.S.C. §§681–688) (GAO Glossary).
- Obligation vs. outlay: obligation = binding legal commitment (contract award, grant agreement); outlay = check/cash/EFT liquidating an obligation; outlays draw on prior-year and current-year budgetary resources; offsetting collections net against gross (GAO Glossary; iamtpolicy.org framing of the three-figure discipline — announcement vs obligation vs outlay — B, useful framing cite).
- Advance appropriations vs advance funding distinctions (GAO Glossary).

### FINDING 2.1.2 — TAS/FAST Book/USSGL machinery [A]
- FAST Book = TFM Supplement 1, Vol. I; Parts I (receipt accounts), II (appropriation/fund accounts), III (foreign currency); account codes carry statutory citations (tfx.treasury.gov/fast-book, retrieved).
- TAS components (8): sub-level prefix, allocation-transfer agency, agency identifier (3-digit, e.g. 000 Senate, 089 DOE), beginning/ending period of availability, availability type ("X" = no-year), main account (4-digit), sub-account; TAS+BETC (8-char business event type code) required on every CARS/GWA transaction to move Fund Balance with Treasury (Treasury CARS TAS reporting page, fiscal.treasury.gov, S).
- USSGL = uniform federal chart of accounts; trading-partner code = first two digits of ALC/TAS (NASA NODIS, S).
- Cross-link: DOGE X post (2025-02-17) claimed "TAS field was optional for ~$4.7 Trillion in payments... now required" (grade C claim; Lead Stories documented the "Treasury Access Symbol" typo; SUBSTANCE unverified — Treasury confirmation queued; if verified, significant; if not, a documented claim in ch. 6).

### FINDING 2.1.3 — FY2025/FY2026 macro frame (Treasury Final MTS, primary) [A]
- FY2025: receipts $5,234.6B; outlays $7,009.97B; deficit $1,775.4B (MTS Sept 2025, final).
- FY2026: receipts $5,403.3B; outlays $7,395.8B; deficit $1,992.5B (MTS Sept 2026, final). Deficit = 26.9% of outlays.
- Net interest surpassed $1T for the first time in FY2025 (CBO Monthly Budget Review Sept 2025, S). FY2026 net interest ≈ $1,051.8B (14.2% of outlays) — VERIFY against MTS Table 9 primary at write time (secondary rendering only).
- FY2026 function shares (same source, verify at write): Social Security 22.5% ($1,667.1B) · Medicare 14.5% ($1,072.6B) · Net Interest 14.2% ($1,051.8B) · Health 13.9% ($1,025.6B) · National Defense 13.1% ($965.2B). Top five = 78.2%.
- Agency outlays FY2025 (MTS Table 5): HHS $1.88T · SSA $1.65T · Treasury $1.46T · DOD $868.41B · VA $376.59B · USDA $227.43B; FY2019→FY2025 growth: Treasury +112%, VA +89%, HHS +55%, SSA +49%, DOD +33% (govspending.org rendering of MTS, NA — recompute from MTS primary at write time).
- Receipts offset against outlays FY2026: $1,910.9B (proprietary receipts $495.7B; intrabudgetary transactions $1,394.7B; governmental receipts $20.5B) (MTS Table 2 memo).
- FY2025 CBO MBR details: student-loan program modifications under H.R. 1 recorded −$131B outlays Sept 2025; FDIC −$63B; DHS/FEMA +$25B; customs duties +$118B (+153% from tariffs); corporate receipts −$78B (OBBB deductions) (CBO 60306, S).

# PASS 2.2 — PART II, ch. 10: The Ledgers Behind the Window (2026-12-02)

### FINDING 2.2.1 — Data-quality history in GAO's own record [A]
- GAO-18-138 (2017): 160 assistance programs, $80.8B, omitted from Q2 FY2017; 13 agencies incl. DOD submitted EMPTY linkage files.
- GAO (Nov 2019, per Meritalk summary): Q4 FY2018 accuracy — 84–96% of budgetary transactions fully consistent, but only 24–34% of AWARD transactions fully consistent; 39 programs omitted.
- GAO-22-104702 (2021): 83/101 agencies on time; 19 agencies missing linkage data; hundreds of billions reported under program activity "Unknown/Other"; unique-award-key fix confirmed by GAO as closed 2025-08 (Treasury evidence accepted).
- GAO-22-105427 (2022): OIG reviews — data more complete than accurate; 37 OIGs found accuracy errors in Obligation/Current Total Value of Award; 41 reported errors outside agency control; >6 of 10 agencies had dollar-value data errors; worst fields: recipient identity, when/where (GAO blog 2022-07-26).
- GAO-24-106214 (2023): FY2020–2022 — >12M financial/award records totaling >$1.3T in obligations were UNLINKED; OTA accountability risk; subaward data incomplete (p.6–9 via secondary capture — pull primary at write time).
- GAO Nov 2023 (per CRS R44027, updated 2026-05-21): 49 agencies had not reported FY2022 data; missing data from just 25 of them >$5B; COVID obligation amounts disagreed with agencies' budget/annual financial reports; subaward records with missing info, impossibly large amounts, likely duplicates.
- CRS R44027 (2026-05-21): "users... should be aware that... results may also be incomplete or contain inaccuracies" — standing warning from Congress's own research service.
- POGO fact sheet (2024): corroboration of the 49-agency figure and $5B+ gap.
- Unlinked-award texture (SSA AFRs, S-grade): SSA's unlinked counts — FY2022: 1,114; FY2023: 484; FY2024: 669; FY2025: 2,512 — 93–98% zero-dollar or micro-purchase; "dynamic, can change from submission to submission."
- SSA data-quality plan reference: OMB M-18-16, App. A to Circular A-123 (management of reporting/data-integrity risk) — statutory basis for the 20% error-tolerance regime cited in outline ch. 11 (definition pull queued).

### FINDING 2.2.2 — POGO 2026: the freshest full quantification [C — watchdog, nonpartisan; flag]
- Report: "Tracking Taxpayer Dollars: Fixing a Flawed System for Federal Spending Data" (Sean Moulton, POGO, 2026-07-21). Reviewed the 60 largest domestic assistance programs = 92.3% of FY2024 assistance spending.
- GRANTS: $958.6B reviewed; 74%+ ($712.6B) untrackable to any county/city/zip; only 20.7% of prime award dollars ($198.3B) had local place-of-performance; subaward reporting added only 5% ($47.6B) local visibility. HUD OIG 2025-FO-0005 (2025-03-10): HUD subaward data "not complete nor accurate" [A].
- DIRECT PAYMENTS: 96.1% trackable to county; <3% to city/zip; THREE big Medicare programs (SMI, Rx, HI — $1.03T combined FY2024) show entire missing states (MS, VT, NH) = systemic place-of-performance errors across multiple years.
- DESCRIPTIONS: 2.4M prime transactions reviewed; only 75,577 unique descriptions; ~97% duplicate; direct payments 0.15% unique; loans 0.01% unique; 15 programs duplicated ONE description for every record.
- SNAP $84.8B: ZERO local trackability (state agencies report no subawards).
- Recommendation set: geographic-specificity guidance; IGs to audit place-of-performance accuracy of largest programs. Modernization act: H.R. 7598 (Langworthy, R-NY) Federal Subaward Reporting System Modernization and Expansion Act of 2024 — status PIN (relevant to Part VI agenda).

# PASS 2.3 — PART II, ch. 9/11 status
- ch. 9 The Window: COMPLETE from Phase 0 + 2.1 (pipeline, coverage, cadences, DOD 90-day) — write-ready.
- ch. 10 Ledgers: COMPLETE (FPDS ATOM + 122M record universe, SAM key terms, MTS/FiscalData structure, AFR texture) — write-ready.
- ch. 11 Honest Limits: COMPLETE (20% regime citation queued; $1.3T unlinked; 24–34% award-transaction consistency; POGO 2026 local-tracking failure rates; CRS standing warning) — write-ready.

## OPEN ITEMS CARRIED FORWARD (updated)
- 20% error-tolerance definition primary (OMB M-18-16/A-123 App. A or Treasury DQA standard) — PULL
- MTS Table 9 FY2026 function shares primary verification (SS/Medicare/Interest/Health/Defense percentages)
- Agency outlays FY2025 recompute from MTS Table 5 primary
- DOGE "$4.7T optional TAS field" claim — Treasury confirmation or documented rebuttal
- H.R. 7598 subaward modernization status; FSRS replacement plan
- GAO-24-106214 primary pull (OTA $40B+ + unlinked $1.3T)
- DOD 90-day delay statutory basis (beyond USAspending FAQ)
- FY2026 Q4 account data (Files A/B/C) expected reveal ~2026-11-17 — CONFIRMED LIVE (submission periods API)

## PHASE 2 STATUS (Part II, ch. 8–11)
- All four chapters research-complete and write-ready. Phase 2 done in 3 passes (2.1–2.3).

---
*Log continues into Phase 3 (Part III, The Black Holes) next pass.*


---

# PASS 3.1 — PART III, ch. 12: The Pentagon — the classified ledger (2026-12-02)

### FINDING 3.1.1 — The black budget: what is disclosed and what is not [A/B]
- Aggregate intelligence spending voluntarily disclosed annually since 2007; FY1997 aggregate first disclosed via Aftergood FAS FOIA lawsuit; FY2016 NIP request $53.9B (ODNI); FY2015 NIP+MIP requests disclosed but APPROPRIATED amounts not disclosed (U.S. News, S; CRS-adjacent record).
- FY2013 NIP detail known ONLY via Snowden leak (Washington Post, 2013-08-29, Pulitzer-winning): $52.6B; 16 agencies; 107,035 employees; CIA $14.7B; NSA $10.8B; NRO $10.3B; Consolidated Cryptologic Program ~$11B (21%); cyber operations $4.3B; Corporate Partner Access $278M; Foreign Partner Access $56.6M. Separate military intelligence (MIP): +$23B → combined ~$75.6B requested FY2013. [B — leaked primary; provenance flagged in text]
- ODNI policy statement (2015): "Any and all subsidiary information concerning the NIP budget... will not be disclosed" (U.S. News, S).
- Congressional access: Members "do not automatically have a right to know"; must "break windows and kick down doors," then sign non-disclosure pledges barring disclosure to constituents (Rep. Peter Welch, via U.S. News, S). 9/11 Commission recommended disclosure.
- Cumulative: >$500B on intelligence FY2001–FY2013 (as of the 2013 leak; update at write time).
- FPDS corroboration (from 0.2.1): classified vendor entries appear in the public contract ledger itself ("UNDISCLOSED DOMESTIC CONTRACTO[R]", CLASSIFIED descriptions, DOD_MIGRATOR records) [A].
- OTA gap: $40B+ unreported (GAO-24-106214, A — logged at 2.2.1).

# PASS 3.2 — PART III, ch. 14/15: The Shadow Ledger + The Central Bank (2026-12-02)

### FINDING 3.2.1 — Tax expenditures: the second budget [A]
- Treasury "Tax Expenditures FY2027" volume located (home.treasury.gov/system/files/131/Tax-Expenditures-FY2027.pdf); total headline figure to be pulled at write time [A]. JCT parallel volume (JCX-59-23 methodology; five-year window; de minimis $250M/5yr; Treasury 11-year window, $5M/yr floor) [A].
- Latest verified line items: employer health-insurance exclusion $296B (Treasury est., 2026; JCT lower) and $279B income-tax + $171B payroll-tax = $450B total (Tax Foundation citing Treasury, 2025, A); all health tax expenditures $512B (2025) [A/B]; retirement-plan exclusion $156B (2026, Treasury via CBPP, A); passthrough §199A deduction $70B (2025, JCT via CBPP, A) — ~half to $1M+ households (JCT); preferential cap-gains/dividends $225.1B (JCT, 2024) vs $156.3B (Treasury, 2024) — METHOD-DEPENDENT GAP documented [A]; pensions/IRA exclusion $383B (PGPF compilation, B); charitable deduction $55.4B (JCT) vs $82.2B (Treasury) [A].
- Distributional finding (CBO, S): >half of combined benefits of 10 largest tax expenditures accrue to top quintile; 17% to top 1%; 8% to lowest quintile.
- CBO budget-options pricing (2024-12-12): capping ESI exclusion at 50th percentile premium = +$965B revenue over 2025-2034 [A].

### FINDING 3.2.2 — The Fed: the deferred asset, remittance suspension, and the audit perimeter [A]
- Deferred asset trajectory (H.4.1 / FRED RESPPLLOPNWW, S): negative since week of 2022-09-07 (first time since 1934); $18.0B end-2022; $131.5B end-2023; $215.2B end-2024; $243.5B FY2025 (audited); peak $245.9B (2026-01-28); $244B (2026-03-25, Fed balance-sheet report); ~$236B (2026-07 MPR); $233.0B (2026-08-19); $232.5B (2026-10-28); −$230.8B (2026-11-18, FRED latest). NY Fed −$134.8B; Richmond −$40.7B (2026-09).
- Operating losses (audited): $114.3B (2023), $77.6B (2024), $18.7B (2025 — third straight red year); first quarterly profit Q1 2026 (+$1.3B, after 12 straight loss quarters); H1 2026 Reserve Banks remitted $5.2B; ~$6B pace 2026 (Fed MPR, S).
- Historical baseline: remittances 2012–2021 >$870–920B ($109B in 2021 alone); normal $80–100B/yr; CBO projects ~$8B (2026), normal remittances not before ~2030; remittances return to ~0.4% of GDP by 2036 (CBO 59946/60419/62105, S).
- Mechanism (FAM §11.96, quoted): fixed-coupon assets vs floating-rate liabilities; breakeven ~5.1% policy rate (stylized end-2025: $6.6T assets @2.3% ≈ $152B income; $3.0T reserves ≈ $30B/point); 2024 IORB payments >$186B.
- Unrealized SOMA losses ~$844–856B (multiple C-grade; primary = NY Fed SOMA footnotes — PULL at write time).
- Context: QT runoff ended 2025-12-01 (reserves "ample," reserve-management purchases resumed); Fed liabilities $6.6T (2026-03); interest-bearing liabilities ≈ 2/3 (PGPF, B); Fed holds $4.56T Treasuries (2026-09-30) — largest identifiable debt holder, larger than Japan+UK+China combined.
- AUDIT PERIMETER (for ch. 15 framing): Fed Board financial statements audited annually by outside auditor (since 1999); GAO restricted from auditing monetary-policy deliberations (31 U.S.C. §714(b)) — PULL statutory text at write time. The Fed's losses and deferred asset are OUTSIDE the CFS disclaimer loop: the government's own auditor cannot examine the central bank's books beyond boundaries set by the central bank's authorizing statutes.

# PASS 3.3 — PART III, ch. 13/16/17: The Fog, the Pass-Through, and Beyond the Beltway (2026-12-02)

### FINDING 3.3.1 — Intragovernmental fog: GAO's 30-year paper trail [A]
- FY1998 (T-AIMD-99-131): $24B plug to force balance; intragovernmental accounts out of balance >$250B (receivables exceeded payables >$200B).
- FY2003 (GAO-04-477T): plugs $24.5B/$17.1B (net position) + $11.3B/$12.5B (net cost); net position derived by subtraction, not balanced entries.
- FY2005 (GAO-06-406T): plugs $4.3B/$3.4B + $3.2B/$1.2B; accrual net operating cost $760B vs unified deficit $318.5B needed a forced $13.2B; ~25% of significant agencies' auditors reported control weaknesses in data given to Treasury.
- FY2007 (GAO-08-926T): elimination entries booked as "Other - Unmatched transactions and balances"; unresolved differences "total hundreds of billions of dollars," concentrated in General Fund (Reciprocal Category 29).
- 2008–2009 recommendation-status reports: recommendations REMAIN OPEN; "hundreds of billions of dollars of unreconciled differences between the General Fund and federal agencies" (GAO a276885/a288809).
- GAO-14-543 (2014): 24 of 37 prior CFS recommendations still open.
- GAO-17-524 (2017): hundreds of billions unreconciled (FY2016); Treasury/OMB DECLINED added audit procedures for intragov activity ("not a justified need... cost and burden"); General Fund established as federal reporting entity (first audit FY2017).
- Current machinery: reciprocal categories; G-Invoicing (mandated 2025-10-01; DoW missed transition — 1.7.1); DOD FY2026 unsupported IGT adjustments $109.6B + DFAS $11.7B.
- BOOK POINT: one of GAO's three standing impediments to a government-wide opinion traces to transactions BETWEEN federal agencies — money that never leaves the government yet cannot be made to agree with itself.

### FINDING 3.3.2 — SLFRF: $350B through 30,000+ governments [A]
- GAO-24-106027 (2023-12): $325.5B of $350B to state/local; as of 2023-03-31 states obligated 60%/spent 45%, locals 54%/38%; revenue-replacement allowed maximum flexibility; recipient challenges: misaligned performance indicators, untimely Treasury Contact Center; Treasury monitoring procedures not documented in guidance.
- GAO-25-107909 (2025-07-22): >1,000 recipients NEVER submitted P&E reports; thousands more inconsistent 2022–2024; as of Jan 2025 recoupment actions against 988 recipients (~$139M); Treasury had no documented criteria for WHEN to recoup; recommendation accepted.
- Deadlines: obligate 2024-12-31; expend 2026-12-31 (Surface Transportation/Title I: 2026-09-30); unspent returned; final P&E 2027-04-30; closeout by Treasury invitation only; compliance tail ≈ through 2029 (Treasury guidance, S; practitioner corroboration).
- Documented gap: "no single published estimate for total ARPA fraud... no watchdog has a unified fraud calculation" (B — corroborate framing at write time; the fact of no unified estimate is verifiable across PRAC/GAO corpus).
- Treasury public dashboards updated through April 2026 (home.treasury.gov SLFRF page, S) — data source for the citizens' audit.

### FINDING 3.3.3 — Beyond the Beltway: the other $3.7T [A]
- State direct spending $1.8T; local direct spending $1.9T (≈$3.7T total direct, Urban Institute compilation of 2022 Census of Governments, A); Census 2022 CoG tables + 2022–2023 interactive published (census.gov, S).
- Federal transfers to state/local: $1.22T (USAFacts FY2025 rendering, A); transfers peaked at 19% of federal outlays FY2022.
- Single Audit Act universe + Federal Audit Clearinghouse totals — PULL at write time (FAC API accessible; ~$1.1T+ in federal awards audited annually — PIN).
- OpenTheBooks (Adam Andrzejewski, founder 2011, d. 2024-08 at 55; honorary chair Sen. Tom Coburn, d. 2020): mission "every dime, online, in real time"; 100,000 FOIA requests 2021–2022; $19T captured expenditures; 50/50 state checkbooks; 25M salary/pension records from 50,000 public bodies; 300M+ lines. Quantifications (C-grade, org's own reports; each to be matched to primary at write time before print): $1.2T to Fortune 100; $92M EPA furniture; $4.5B PR; $1.5B non-military guns/ammo; $27B sanctuary cities; $42B Ivy League FY2010–15; $24.2B SBA failed lending; $97B year-end Sept-2018 spending; $91B one-month 2020 spree. Forced disclosures: Illinois checkbooks (2013 suit v. Comptroller Topinka, released FY2005+ 2014); California Controller (2020 suit, No. 34-2020-80003296); NIH royalties ($325M since 2009; 10-month slow-walk of 3,000 heavily redacted pages; eventual disclosure win). Work cited by President's Budget FY2021 (twice), GAO, CRS.
- Year-end spree legislative thread: Thornberry (allow DOD to keep 50% unspent O&M), Ernst bill (April 2019) — Part VI material.

## PHASE 3 STATUS (Part III, ch. 12–17)
- ch. 12 COMPLETE (disclosure regime + FY2013 detail + FPDS redaction evidence + OTA gap).
- ch. 13 COMPLETE (1998→2017→2026 GAO paper trail; G-Invoicing; current DOD numbers).
- ch. 14 COMPLETE pending Treasury FY2027 volume total pull (item tables logged).
- ch. 15 COMPLETE (deferred-asset full trajectory, remittance suspension, audit-perimeter statute to pull).
- ch. 16 COMPLETE (GAO SLFRF pair, deadlines, recoupment record, dashboard source).
- ch. 17 COMPLETE pending FAC single-audit universe pull; OpenTheBooks items flagged for primary matching.

## OPEN ITEMS CARRIED FORWARD (updated)
- Treasury Tax Expenditures FY2027 volume headline total + top-20 table pull
- 31 U.S.C. §714 text pull (GAO Fed audit restrictions)
- NY Fed SOMA unrealized-loss footnote (primary)
- Federal Audit Clearinghouse annual federal-awards universe
- NIP/MIP aggregate disclosures FY2014–FY2026 series (ODNI/DNI annual statements) for the "aggregate-only" trend line
- SAP (special access program) count/declassification stats (DOD annual SAP report to Congress — PIN availability)

---
*Log continues into Phase 4 (Part IV, The Citizens' Audit) next pass.*


---

# PASS 4.1 — PART IV, ch. 20: The Government's Own AI (2026-12-02)

### FINDING 4.1.1 — IRS: the flagship AI enforcement shop [A]
- LPC program (Large Partnership Compliance): launched 2021; Sept 2023 expansion; AI/ML case selection of 75–76 largest partnerships (avg >$10B assets; cross-section: hedge funds, REITs, publicly traded partnerships, law firms); collaboration of data scientists + enforcement (Treasury fact sheet jy2021, 2024-01-12, S; IRS FY2027 CBJ p4450, S).
- LCC (Large Corporate Compliance): 60 additional large-corporate audits via AI + subject-matter expertise; avg assets >$24B (Treasury, S).
- TIGTA 2025 report (2025308022, 2025-05-19): audited the AI models' effectiveness; found high no-change rates esp. non-individual exams; IRS plans to evaluate whether AI selection beats prior process; model genealogy documented.
- GAO-26-107522 (2026-03-24): IRS AI actions needed — skills gaps, information quality, strategic management; six use cases (4 operational efficiency, 1 taxpayer service, 1 compliance/fraud detection); as of Dec 2025 only 2 of 16 prior GAO recommendations implemented; OMB M-25-21 governance; IRS 2026 AI policy (IRM §10.24.1) reinstated centralized review for high-impact uses.
- Agentic AI pilot (FedScoop, 2026-11-13, B): Jim Clifford (Return Integrity) — agentic AI to handle "rote steps" of fraud cases; front-door anomaly detection already ML-driven ("buckets"); agent to review responses, summarize, build case, hand to human.
- ERC "risking" model: automated risk assessment → immediate disallowance; ERC Today LLC v. McInelly (D. Ariz. 2:24-cv-03178, April 2025): PI denied (Lexology, A). ERC total ~$250B issued; OBBB (2025-07-04) invalidated Q3–Q4 2021 claims filed after 2024-01-31; IRS fact sheet Dec 2025 (IRS primary — pull).

### FINDING 4.1.2 — CMS: the biggest fraud-AI operation in government [A]
- Fraud Prevention System (FPS): predictive analytics on traditional Medicare claims; GAO-26-107799 (2026-03-30): CMS prevented $11.9B potentially fraudulent payments FY2022–FY2024 — prepayment reviews $27M; automated prepayment denials $132M; overpayment recoveries $652M; payment suspensions $2,579M; revocations/deactivations $7,962M; law-enforcement referrals $554M. <1% of claims receive manual review. Named case: urinary-catheter scheme, 15 providers, $4B billed, never supplied.
- GAO-27-109072 (2026-11-18): CMS does not systematically examine whether its antifraud controls actually mitigate prioritized fraud risks (VM process gap).
- Medicare Advantage: GAO-26-107946 (2026-07-21): $23.7B improper FY2025 (6.1% of outlays; steady 5.42–10.28% FY2020–25); NO comprehensive fraud risk assessment (statute-required — verify act name: "Program Fraud Prevention Act of 2016" per secondary; pull primary); RADV audit backlog delays recovery; VA Community Care $608M FY2025 same report.
- GAO-25-106976 (2025-09-25): GAO's own data matching found duplicate Medicaid/CHIP payments in 6 states + ineligible APTC nationally (methodology model for ch. 19).

### FINDING 4.1.3 — The oversight community's data platform: ROC → PACE [A]
- Recovery Operations Center (ARRA 2009): proved government-wide data matching works; dissolved 2015 despite GAO recommendation and congressional authorization for Treasury takeover (CRS IF12334, A).
- PACE (PRAC, 2021): 59 datasets / 1.6B+ records (public, non-public, commercial); 28 data scientists placed at 15 OIGs; 6 risk models using 101 fraud indicators across tens of millions of transactions; 47 agencies supported; 783+ investigations supported (~10,000 subjects, $2B+ estimated fraud loss) as of March 2024; EIDL/PPP risk scores; CRF model for 79,000 state/local awards; PBGC SFA model → $127M pension-fund settlement (pandemicoversight.gov, S; GAO-24-107660 testimony, A).
- GAO March 2022: 10 matters for Congress incl. permanent analytics COE — 9 still open as of April 2026 (GAO-26-108694). JFMIP 3-year payment-integrity plan (Feb 2024).
- PRAC statutory sunset extended (OBBB) per 1.4.2; PACE funding status post-2025 — PIN.

### FINDING 4.1.4 — DOL/UI: the fraud that outran the AI [A]
- $888B+ pandemic UI paid; DOL OIG six alert memoranda: $16B (Feb 2021) → $45.6B (Sept 2022) → $46.9B (Sept 2023) potentially fraudulent in high-risk areas (multistate SSNs, deceased, suspicious emails, federal prisoners) (oig.dol.gov, S).
- GAO-23-106696 (2023-09): fraud $100–135B = 11–15% of pandemic UI benefits; "full extent will likely never be known with certainty"; DOL disputed methodology; GAO stood by range.
- DOL OIG Feb 2023 testimony: ≥$191B improper (21.52% × $888B); House Ways & Means 2022: $163B low-end (18.71% × $872.5B); outside experts up to $400B (B/C framing — use OIG/GAO figures, flag others).
- Enforcement: 2,075+ charged, 1,550+ convictions, 39,000 months incarceration, $1.1B recovered as of Jan 2025; 45,000+ referred to states; ~150,000 open complaints; OIG curtailing new investigations (budget + statute-of-limitations) (oig.dol.gov, S).
- Texture for the walked example: one claim at a 3-bedroom house shared an address with 90 claims and an email with 145 claims; $1.5M paid (OIG audit).
- UI improper payment rate FY2024: 14.41% (still exceeds pre-pandemic, fails PIIA) (oig.dol.gov, S).
- UI↔EIDL cross-program matching: $1.3B same-fraudsters (DOL/SBA OIG joint, 19-25-001-03-315, Dec 2024) — THE proof-of-concept for the screens in ch. 19.

### FINDING 4.1.5 — SSA: alerts that nobody cleared [A]
- SSA OIG (2026-09-23): $1B improper SSI payments from unresolved earnings alerts; 417,291 recipients with pending alerts; sample of 100 → only 20 properly resolved; 63 recipients' alerts pending avg 733 days; $664M unrecoverable absent fraud finding; $344M recoverable.
- Deceased-payee controls: $31M to 1,500+ deceased (2013 audit); monthly Numident matching; MNUP Medicare Non-Utilization Project (SSA OIG 2015 testimony, S).
- 2011 combined SSA+FEMA improper payments $2.8B (Nextgov, B).

### FINDING 4.1.6 — Do Not Pay: the plumbing [A]
- FY2025: $11.7B prevented/identified/recovered via DNP (fiscal.treasury.gov, S). Statutory base PIIA (31 U.S.C. §§3351–58); EO 14249 (March 2025); OMB M-25-32 (2025-08-20).
- Ending Improper Payments to Deceased People Act (Feb 2026): DMF↔DNP pilot permanent effective 2026-12-27 (GAO-26-108694, A).
- CRS R48850 (2026-02-09): full history (IPERIA 2012 → PIIA 2019 → EO 14249); privacy/computer-matching-agreement waivers; OMB database designations (VA BEP/PARIS June 2025; commercial data); agencies still report DNP not effective for their programs; DNP not statutorily Treasury-run (OMB designation practice).
- GAO-26-108694 (2026-04-27): improper payments ROSE to $186B FY2025; 24 CFO agencies = >99% of estimates; 8 programs ≥$5B (table pull queued); 48/63 agencies PIIA-compliant FY2024.
- GAO-26-108044 (2026-06-04): DOL, Treasury, USDA, VA noncompliant 4 straight years; Treasury filed 4-year report ~9 months late and never sent to GAO; USDA ECP-Disasters rate 40.4%→45.2%; 5 agencies lack documented tracking.
- Historical frame: improper payments $236B FY2020, >$281B FY2021 peak; PPP highest program rate 49%; ~79% of FY2023 total from 4 programs (Medicare, Medicaid, UI, EITC) (GAO-24-107660 testimony, A).

### FINDING 4.1.7 — Adversarial AI (the other side) [B/C]
- Voice cloning: 3.1B deepfake voice calls placed globally 2024; 2,400% growth 2022–2024 (Pindrop via secondary compilations — pull Pindrop primary); Hong Kong ARUP $25M deepfake-video CFO fraud (Feb 2024); Biden NH robocall (Jan 2024) → FCC AI-voice ruling; 30 seconds of audio sufficient for clone.
- BOOK POINT for ch. 20 close: the same techniques the government deploys for detection are deployed against government programs; the audit of the future is adversarial on both sides.

# PASS 4.2 — PART IV, ch. 19: The Screens — method evidence base (2026-12-02)

### FINDING 4.2.1 — Benford's Law: standing and limits [A]
- Recognized analytical procedure in auditing; AICPA Audit Guide: Analytical Procedures; admissible in federal/state courts; referenced in ACFE Fraud Examiners Manual (CMU SEI, S; multiple S-grade academic confirmations).
- Test mechanics: P(d)=log10(d+1)−log10(d); Pearson χ², 8 dof, 0.05 critical value 15.507; second-digit and modulo tests for round-number bias (wirereconciliation.org, NA — mechanics standard).
- LIMITATIONS (must print): Type I error dangers (Cleary & Thibodeau 2005, Auditing: A Journal of Practice & Theory); invalid on constrained datasets (fixed prices, threshold-just-below behavior); screening tool, never proof (Roghnu/Coraa NA summaries corroborated by academic consensus).
- Prior art: Azevedo et al., "Benford's Law based methodology for fraud detection in social welfare programs: Bolsa Familia analysis" (Physica A 2021, S) — the direct template: first/first-two digits + three conformity tests on a public transparency portal.

### FINDING 4.2.2 — Official data-analytic technique taxonomy [A]
- Arizona Auditor General fraud-prevention alert (19-404 series): three practical categories — basic, statistical, advanced; regression + Benford as the two statistical workhorses (azauditor.gov, A). TEMPLATE for ch. 19's screen taxonomy (dupe/round-dollar/dead-recipient = basic; Benford/velocity = statistical; network mapping = advanced).

### FINDING 4.2.3 — Audit-standards backbone for the Verification Rule (ch. 22) [A]
- GAO Yellow Book (Government Auditing Standards): fraud/abuse/noncompliance communication requirements; audit documentation; data-reliability steps (lineage to GAO/OP-8.1.1 Assessing the Reliability of Computer-Based Data: determine use, find out what's known, test controls or data, document).
- GAO data-matching precedent: GAO-25-106976 methodology (match enrollment/payment across programs; survey corroboration) — the citizens' audit runs the same class of procedure on public data.
- DOL/SBA OIG joint matching methodology (4.1.4): flags = multistate SSN, deceased SSN, suspicious email, prisoner overlap → ch. 19's "dead-recipient" and "identity-collision" screens are re-implementations of documented OIG techniques on public data.

## PHASE 4 STATUS (Part IV, ch. 18–23)
- ch. 18 The Stack: COMPLETE (Phase 0 + all passes; source table write-ready).
- ch. 19 The Screens: COMPLETE (taxonomy, Benford standing/limits, OIG technique precedents, DNP/DMF data plumbing).
- ch. 20 The Government's Own AI: COMPLETE (IRS LPC/LCC/risking/agentic; CMS FPS + MA gaps; ROC→PACE; DOL UI; SSA alerts; DNP; adversarial AI).
- ch. 21 A Walked Example: INPUTS COMPLETE — to be executed at write time against live API (candidate flag pool: UI high-risk-area screens vs. EIDL/PPP public datasets; Medicare catheter-scheme pattern vs. USAspending).
- ch. 22 The Verification Rule: COMPLETE (Yellow Book + GAO data-reliability lineage + fraud-language rule).
- ch. 23 Run It Yourself: COMPLETE (endpoints, cadences, keys, workarounds all logged across passes).

## OPEN ITEMS CARRIED FORWARD (updated)
- PACE funding status post-sunset; PRAC extension text (OBBB)
- Pindrop primary for voice-fraud statistics; McAfee primary if used
- IRS ERC fact sheet (Dec 2025) primary
- GAO-26-108694 Table 1 (eight ≥$5B programs FY2025)
- GAO-27-109072 full text (2026-11-18 Medicare fraud-risk report)
- Statute name for MA fraud-risk-assessment mandate ("Program Fraud Prevention Act of 2016" per secondary — verify)
- ERC "risking" model outcome (post-April 2025 PI denial)

---
*Log continues into Phase 5 (Part V, The Findings) next pass.*


---

# PASS 5.1 — PART V, ch. 25: The Reconstruction Wars (2026-12-02)

### FINDING 5.1.1 — SIGAR final record (Afghanistan) [A/B]
- **$144.7–148.2B appropriated FY2002–FY2021** ($148.21B per final forensic audit; $144.7B reconstruction-line figure); SIGAR operations ended **2026-01-31** (MWI archive preserves final report + oral history project).
- **Final forensic audit (Dec 2025): 1,327 instances of waste, fraud, and abuse totaling $26B–$29.2B; waste = 93% of documented losses.** $88.8B security-sector spending; $7.3B counternarcotics program failed (2018 report); ghost-salary schemes, inflated troop rolls.
- Acting IG Gene Aloise (Dec 2025): "the government we helped build... was essentially a white collar criminal enterprise" [B via press — pull primary transcript].
- $38B in military equipment/infrastructure left behind, absorbed into Taliban security apparatus.
- Milestones: 2018 review letter (AD1139370): 766 products, $52.7B examined of $126B, up to $15.5B (29%) WFA + two failed whole-of-government efforts ($12B counternarcotics + stabilization); Oct 2020 update: +$3.4B (2018–19 products: $1.5B waste/$300M fraud/$34M abuse + $1.6B counternarcotics); $3.2B total savings from recommendations/investigations; 11th lessons-learned report "What We Need to Learn" (Aug 2021, S-grade govinfo PDF): no coherent strategy, timeline pressure, unsustainable projects, unqualified civilian staffing.
- G222 aircraft: $549M (2008) for 20 Italian C-27 variants; scrapped 2014 — 16 aircraft crushed, 4 at Ramstein; "graveyard" photos (SIGAR lessons-learned, A).

### FINDING 5.1.2 — SIGIR final record (Iraq) [A/B]
- ~$60B expended 2003–2012 (+billions Iraqi funds); final report March 2013 "Learning From Iraq" (Bowen); quote: Washington "measured success by the amount of money obligated and spent" [B — pull primary].
- Waste/fraud/abuse: Bowen estimate $6–8B (2013, of $51B reconstruction line); ≥$8B commonly cited; 104 criminal convictions.
- Project failure texture: 2,797 projects reviewed, >800 never completed; Parsons $900M contract: 53 projects, 18 completed; paid $333M of which $142M (43%) on terminated/canceled work; ~10 US contracting officers on a $900M program (50–60 typical stateside); Khan Bani Saad prison $40M+ ($31M paid, construction so substandard demolition only option; $1.2M supplies looted); Basra Children's Hospital $50M → $165M, 8 years; CPA Development Fund for Iraq: **$8.8B unaccounted** — oversight "relatively nonexistent" (Bowen testimony 2006, CBS/A).
- CERP (~$4B) judged most effective element — small, local, short contracts (SIGIR lesson) [B].
- Commission on Wartime Contracting (2011, bipartisan): **$31–60B of $206B paid to contractors in both wars potentially wasted** (quoted via Philadelphia Inquirer, B — pull commission primary).

### FINDING 5.1.3 — Ukraine oversight (contemporary case) [A/B]
- NO special IG for Ukraine (unlike Iraq/Afghanistan): oversight by DoD OIG quarterly reports + GAO + existing IGs; ~$183B appropriated across four supplemental packages (FY2022–FY2024, commonly cited; PIN exact at write).
- DoD OIG (Jan 2024): $1B in Ukraine-bound equipment unaccounted for (Doha Agreement-era accountability gaps; AP/DoD OIG, B — pull primary).
- $6.2B drawdown overvaluation (1.3.3) — replacement-vs-book-value accounting documented by Pentagon itself.
- BOOK POINT: the reconstruction-wars trilogy ends without a watchdog office for the largest European war since 1945 — the oversight model Congress built twice was not built a third time (evidence: absence in appropriations statutes; verify absence explicitly at write time).

# PASS 5.2 — PART V, ch. 28/26/30: Overrun Culture · Pandemic · Named Fleecing (2026-12-02)

### FINDING 5.2.1 — MOX: the anatomy of a boondoggle [A]
- Savannah River MOX Fuel Fabrication Facility: PMDA commitment (2000, 34 MT plutonium); estimate trajectory: ~$1B (2000, per Taxpayers for Common Sense) → $1.6B → $4.8B (2007) → $7.7B (2012) → **$17B with completion 2048** (DOE/NNSA + USACE independent cost estimate, Sept 2016: "10 times initial estimates," 32 years behind schedule, ~$13B over); ~$5B spent at termination (2018, ~70% complete); operations $800M–$1B/yr for ~20 years; lifecycle $50–60B (DOE, S-grade refs: SAP FY2018; energy.gov IG OAI-M-17-07 construction rework; UCS/Arms Control/Bulletin, A).
- Contractor CB&I AREVA "misleading" cost/schedule info (DOE baseline report 2016-09-23).
- South Carolina v. DOE: $600M settlement (2020-08-31) + plutonium removal by 2037; Gov. Haley sought $1M/day fines (2016).
- Russia suspended PMDA 2016-10-03 (citing U.S. inability to perform).
- Afterlife: facility repurposed as Savannah River Plutonium Processing Facility (pit production) — "the factory meant to unmake warheads will now help make them" [framing phrase — attribute or rewrite; B].

### FINDING 5.2.2 — Feeding Our Future: the largest pandemic fraud, named [A]
- $240–250M stolen from Federal Child Nutrition Program (USDA via Minnesota Dept. of Education); nation's single largest COVID-relief fraud scheme (DOJ designation; AP/NPR/US News, S).
- Named: **Aimee Bock** (founder/ED) — convicted 2025-03-19 all 7 counts (wire-fraud conspiracy, wire fraud, federal-programs bribery conspiracy/bribery); sentenced **41.5 years** (2026-05, longest in case); $243M restitution ordered; $5.2M forfeiture (2013 Porsche, $3.7M accounts, diamonds, ~60 devices); **Salim Ahmed Said** (Safari Restaurant) — all 21 counts; Abdihakim Ali Ahmed ($7.3M site, 45th conviction).
- Scale of prosecution: 78 charged (initially 47, then 70, then 78); 60+ convicted or guilty pleas; first-trial defendant 17.5 years; juror-bribe attempt ($120,000 cash — juror reported it); witness tampering.
- Organization growth: $3.4M (2019) → ~$200M (2021); claimed 91–92M meals; FBI surveillance showed a fraction of claimed volume.
- **OVERSIGHT FAILURE NARRATIVE (A-grade texture): MDE flagged the nonprofit and moved to stop payments; Bock sued, claiming discrimination against the Somali community — and won in court; the money kept flowing while the state fought in court.** [AP/DOJ, S]
- Context: Gov. Walz declined a third term ("the buck does stop with me"); scrutiny of Rep. Omar (denied knowledge). [A/S — frame neutrally, no adopted theory]

### FINDING 5.2.3 — PPP/EIDL enforcement record and named small-time fleecers [A/B]
- Enforcement aggregates: SBA OIG (2024-04-09): 1,255 indictments, 985 arrests, 683 convictions; $8B EIDL returned by banks + $20B by borrowers; DOJ CFETF: 3,500+ charged, $1.4B seized, 400+ civil settlements >$100M; FY2024 FCA: 250+ pandemic settlements/judgments >$250M; MIMF 63 charged/$116M; HCF 19 charged/$393M (incl. CMS $1.1B for 101M OTC tests to 8M Medicare beneficiaries — testing-fraud schemes billed in names of homeless, incarcerated, deceased).
- Named (selected for ch. 30; all DOJ-documented):
  - **Richard Ayvazyan** — 17 years; $20M+ fraud ring; fled to Montenegro with wife Marietta Terabelian (caught).
  - **Amir Aqeel** (Houston) — 15 years, $24M PPP ring, 16 defendants convicted; six co-defendants sentenced 1y1d–3y8m.
  - **Maurice Fayne** (reality-TV) — 210 months; $3.7M PPP; co-defendants incl. Joshua Bellamy (NFL) 37 months ($24M sought/$1.2M obtained).
  - **Douglas Arntsen** (disbarred attorney) — 9 years; $1.4M EIDL; texts: "one more warm body," "Your chariot has arrived."
  - **Andrea & Alicia Ayers** (Mount Vernon, NY) — 42 months / 24 months + home confinement; 315 fraudulent EIDL applications using 300 stolen identities; $1.7M.
  - **Mary Benton** — 78 months; prisoner-identity UI ring (co-conspirators: Michael Lewis 115 months; Angelica Cartwright-Powers 20 months; Michael White 57 months) — UI fraud run from inside state prisons.
  - **Marcus Frazier** — 4 years; $6.9M sought/$2.2M obtained; fake tax-prep business loans.
  - MD defendant (SBA OIG SAR): 85 PPP + 57 EIDL applications, $17M+, 84 months.
- Data journalism asset: pandemicdarlings.com dashboard tracking 2,709 federal pandemic-fraud cases (NA — C-grade; useful for companion repo links).
- TEXTURE: one MD scheme: 85 PPP + 57 EIDL apps from one subject; Broward testing-fraud: thousands of claims in names of homeless, incarcerated, deceased — $5.6M forfeited.

## PHASE 5 PARTIAL STATUS
- ch. 24 Annual Bleed: COMPLETE (4.1.6 supersedes/extends).
- ch. 25 Reconstruction Wars: COMPLETE (SIGAR final + SIGIR final + Ukraine gap).
- ch. 26 Pandemic: COMPLETE (SBA OIG $200B+ anchors from Pass 1 + named case + enforcement aggregates).
- ch. 28 Overrun Culture: PARTIAL (MOX complete; Hanford, SLS, F-35, Sentinel/Columbia/Leidos/Raytheon anchors from 1.3.4 — Hanford dive returned 0 results; retry next pass).
- ch. 30 Small-Time Fleecing: COMPLETE (named case set assembled).
- REMAINING: ch. 27 entitlement program rates; ch. 29 Big Five totals; ch. 31 earmarks/spare-parts; ch. 32 documented absurdities; ch. 33 Judgment Fund.

## OPEN ITEMS CARRIED FORWARD (updated)
- Hanford lifecycle cost current estimate (retry: "Hanford life-cycle cost estimate GAO 2025 billions")
- Top-5 contractor FY2025 obligations (DoD comptroller Top-100 / USAspending API)
- Earmark totals FY2024/FY2025 (official + TCS)
- Judgment Fund decade totals
- Medicare FFS/Medicaid/EITC/SNAP improper rates latest
- GAO "documented absurdities" candidates with GAO/IG sourcing (NIH/NSF items)
- Ukraine aid exact appropriated total by package
- SIGAR/SIGIR primary quotes (Aloise, Bowen, "measured success")
- Feeding Our Future DOJ sentencing press release (Bock 41.5y) primary

---
*Log continues (Phase 5 remainder) next pass.*


---

# PASS 5.3 — PART V, ch. 27/29/31/33 (2026-12-02)

### FINDING 5.3.1 — The Annual Bleed, program level (CMS/GAO primary) [A]
- FY2025 (CMS fact sheet, 2026-01-15, S): Medicare FFS 6.55%/$28.83B (9th straight year <10%); MA 6.09%/$23.67B (up from 5.61%/$19.07B); Part D 4.0%/$4.23B; Medicaid 6.12%/$37.39B (77.17% insufficient documentation); CHIP 7.05%/$1.37B; APTC 0.89% federal exchange. CMS total ≈ $95.5B.
- FY2026 (CMS fact sheet, 2026-11-16, S): Medicare FFS 7.32%/$33.96B (HHS AFR: "no statistically significant change," CI 6.8–7.8%); Part C 5.68%/$23.86B; six CMS programs = $112.9B (+17.4% YoY).
- FY2024 comparators: FFS 7.66%/$31.7B; MA 5.61%/$19.07B; Medicaid 5.09%/$31.1B; CHIP 6.11%/$1.07B.
- Drivers (CMS supplemental): insufficient documentation 53.0% (Medicare), 77.17% (Medicaid), 56.07% (CHIP); medical necessity 15.3%; no documentation 12.0%; incorrect coding 11.1%.
- Medicaid structure FY2025: FFS $10.8B (28.6%), eligibility $27.0B (71.4%), managed care $0 reported; PERM three-cycle method (17 states/yr); 3% statutory threshold with long-standing waiver practice (Commonwealth Fund, B).
- Concentration (CRS R48296, A): five programs (Medicare, Medicaid, EITC, UI, SSI) = $128B (66%) of FY2025 total; 21-year: $2.3T of $3T (77%). EITC ≈ $21B (~1-in-3 dollars improper).
- HHS OIG enforcement texture (Spring 2026 semiannual): UnitedHealth $4.7B improper MA payments flagged (faulty risk adjustment; CMS failed to enforce recovery); Kaiser $556M FCA settlement; Aetna $117.7M; MFCUs FY2025: 1,185 convictions, 674 settlements, $2B recoveries, ROI $3.46:$1; telemedicine/DME CEO 15y + $452M restitution; nursing-home CEO 90mo + $146M; ACA-broker fraud 20y/$233M; $447.6M potential savings identified.
- UI: FY2024 improper rate 14.41% (DOL OIG, S) — fails requirements post-pandemic.
- FRAMING LOCK (book rule): every one of these figures prints with the CMS/GAO caveat that improper payments are NOT a measure of fraud; documentation failure ≠ theft. The fraud-language rule and the improper≠fraud nuance apply verbatim.

### FINDING 5.3.2 — The Big Five: the money (CRS primary + FPDS renderings) [A/B]
- CRS IF10600 (2026-02-06, A): FY2024 DoD contract obligations $445B (vs. $310B all other agencies combined); Big Five = 30%: Lockheed $50.7B (11%), RTX $24.8B (6%), Boeing $23.2B (5%), Northrop $18.6B (4%), GD $15.6B (4%). FY2022: DoD $415B.
- FY2025 (GovTribe rendering of FPDS, NA-grade data): DoD net obligations $553.3B; Lockheed $80.2B (13.7%; #1 since FY2021); RTX $36.4B; GD $35.1B; Boeing $21.4B; Northrop $14.0B; top 10 = 39%; 36,701 parent contractors. RECONCILE $445B→$553B jump at write time (FY2025 supplementals; net-of-deobligations basis; also militaryspend.org variant: Lockheed $69B/RTX $45B/Boeing $28B/GD $25B/Northrop $23B — method differs; pin one official method: DoD comptroller Top-100).
- FY2023 all-federal (GSA Top 100 via Wikipedia, A): Lockheed $70.8B, RTX $31.3B, GD $26.9B, Boeing $23.8B, Northrop $17.4B; Optum $16.2B; Leidos $10.8B.
- Health-care contractors now top-10 federal-wide: UnitedHealth/Optum $25.4B, TriWest $13.4B, McKesson $11.9B (FY2025, bidspur NA — flag method).
- Historical context: $2T to top five since 9/11 (Quincy Inst., 2025-07, C); Lockheed $313B FY2020–24 awards (same).
- New entrants: SpaceX #28→#35 FY2024→FY2025 ($1.8B DoD FY2025; down after #28), Anduril #74 FY2024, Palantir #96 FY2024 (Forecast Int'l, B).
- Top weapons programs FY2025 request (DoD Program Acquisition Cost by Weapon System, A): F-35 $12.43B; Columbia SSBN $9.87B; Virginia $8.2B; DDG-51 $7.07B; B-21 $5.33B; Sentinel $3.73B; KC-46 $2.97B; CH-53K $2.68B; GMD $2.52B; Trident II $2.46B.
- F-35 anchors: 1,650 suppliers / 47 states (CRS); $400B+ acquisition; lifecycle $2.5T class; GAO parts finding (Nov 27, 2026).

### FINDING 5.3.3 — Legal But Wrong: earmarks and the abuse ledger [A/B/C]
- Earmarks: transparency regime (House Rule XXI cl. 9; Senate process) restored FY2022 after 10-year moratorium (CRS-adjacent record).
- FY2024: >$15B in disclosed earmark requests (TCS database, C — org compilation); TCS: "TCS shouldn't have to create a database when Congress could easily create its own."
- FY2025 (CQ Roll Call via Defense Daily, B): "just over $38 billion for 1,499 military research and procurement programs that the president didn't seek."
- TCS Pentagon Budget Increases: FY2025 full-year CR $14.95B across 463 program increases; FY2024: $21B+; only 25 offered as House floor amendments, all passed en bloc; UPL system documented ("extra-budgetary wish lists"); $720M for six added F-35s celebrated by Rep. McCaul (Lockheed: $24,510 his 2024 cycle, $86,533 career — TCS documented, C-grade, flag).
- DOD excess infrastructure: ≥22% more base infrastructure than force structure requires (last survey; Defense Daily, B) — BRAC politics block closure.
- Spare-parts pricing (IG-documented): **DoD OIG: 44 audit reports on spare-parts pricing; "in the majority... DOD did not receive fair and reasonable prices... did not perform adequate cost or price analysis"** (Scarrah letter to Grassley, ABC, S). Case items: hot cups $693 (2016) → $1,220 (2018) per AMC ($32,000 for 25; $56k/3yrs at Travis; 3D-printed handle solution); toilet-seat covers $10,000 (C-5/C-17 era pricing; AF clarified 3D print at $300); 1980s: $640 toilet seat, $435 hammer; $7,622 coffee maker (POGO Bunker, 2026-11-18, C).
- Conferences/travel (IG-documented): GSA Western Regions Conference 2010 (M Resort, Henderson): $823,000, 300 employees, clown/mind-reader/rap video/blackjack vests; organizer Jeff Neely took the Fifth; Administrator Martha Johnson resigned (approved $9,000 Neely bonus AFTER IG briefing); separate $268K one-day awards ceremony ($20,738 catering; 4,000 drumsticks >$20k); IRS Anaheim $4.1M two-day conference (Star Trek parody). Reform result: 30% admin-cost cut memo (May 2012); >$500k conferences banned; ~$3B saved through Jan 2014 (OMB; DOD $69M FY2013); MSPB later exonerated two fired employees (overreach finding — balance note).
- VA 2015 Orlando conferences — NOT retrieved this pass; CARRY (VA OIG "Audit of FY 2015 Conferences" ~$11.3M).

### FINDING 5.3.4 — The Other Side of the Ledger: Judgment Fund + tax gap [A]
- Judgment Fund (31 U.S.C. §1304; created 1956; DOJ-settlement authority added 1961; GAO certification → Treasury 1996): permanent, indefinite appropriation; **FY2009–FY2025: ~$59.6–60B across 113,969 payments** (TCS + Zenodo dataset + CRS R49511, A); avg ~$3.5B/yr, 6,000+ claims/yr; FY2025: $4.36B / 9,315 payments (highest since FY2021); FY2020 spike $14.24B; 2016: $4.3B.
- Landmark payments: Iran $1.7B (Jan 2016; Fischer statement; transparency criticism); nuclear-waste breach $8.6B through FY2020 ($6.3B settlements + $2.3B judgments; potential liability $39.2B per DOE, CRS RL33461); offshore-wind lease cancellations ~$3.8B in <7 months (10 settlements, $3.6M–$1.1B each, DOJ/DOI, CRS R49511 2026-11); Anti-Weaponization Fund $1.776B (2026; R Street critique — "settlement authority ≠ program authority," NA-graded think tank, flagged); family-separation FTCA $44.0M/199 payments FY2024–25.
- Oversight gaps documented: redactions and sealed records ("why a payment was made, the department responsible, and the amount" — SAN/A); Gowdy-Cummings 2018 inquiry (could not distinguish sexual-misconduct payments); Judgment Fund Transparency Act proposals (Fischer/Lankford); 2013–15 >$10B paid "with scant transparency" (Fischer).
- Counterpoint (balance): Treasury publishes bi-weekly payment reports + annual reports + payment search (fiscaldata dataset) — the data exists but is claim-level, fragmented, and unaggregated for oversight.
- Tax gap (already anchored): $696B gross TY2022 (IRS Pub 5869); IRS FY2026 appropriations cuts context (OBBB rescissions — PIN detail).

### FINDING 5.3.5 — Treasury payment-integrity operation (ch. 20/33 bridge) [A]
- Treasury disburses ~1.4B payments / >$6.9T annually to 100M+ people (Treasury jy2650, 2024-10-17, S).
- OPI FY2024: $4B+ prevented/recovered (vs $652.7M FY2023): risk-based screening $500M; high-risk prioritization $2.5B; ML check-fraud recovery $1B; schedule efficiencies $180M. ML deployed from late 2022. UI Integrity Data Hub (DOL partnership, May 2024). Renata Miskell: AI "transformative." Cited in FSOC 2025 annual report.

## PHASE 5 STATUS
- ch. 24–31, 33: COMPLETE (ch. 32 candidates partially gathered via SIGAR absurdities + spare parts + conferences — full ch. 32 assembly at write time; remaining candidate list: NIH/NSF research items needing GAO/IG sourcing).
- REMAINING PINS: Hanford lifecycle estimate; VA 2015 conference figure; earmark exact FY2025 enacted totals (CQ $38B figure is requests); SNAP latest improper rate; DoD FY2025 obligations reconciliation; Medicare Advantage "Program Fraud Prevention Act of 2016" statute-name verification.

---
*Phase 5 effectively complete. Log continues into Phase 6 (Part VI, The Report) next pass.*


---

# PASS 6.1 — PART VI research: agenda anchors · citizen tools · comparative sidebar (2026-12-02)

### FINDING 6.1.1 — Audit the Pentagon Act (the live bill set) [A]
- **S.5185 (119th Congress), Audit the Pentagon Act** — Sanders introduced; read twice, referred to Senate Armed Services. Text: any DOD element failing an unqualified opinion on full financial statements for the calendar year → amount available reduced by **2.05%** (press shorthand "2%"), applied pro rata across every program/project/activity; withheld sums deposited in the General Fund for deficit reduction. [A — congress.gov text + sanders.senate.gov PDF]
- Cosponsors: Wyden, Van Hollen, Warren, Booker, Tina Smith, Markey, **Mike Lee (R)**, Merkley, **Rand Paul (R)**, Murphy.
- **House companion: Pocan/Biggs Audit the Pentagon Act of 2026** — 0.5% after first failed audit, 1% subsequent years, exceptions for personnel/healthcare funding; Rep. Andy Biggs's bipartisan **0.5% budget-authority amendment was INCLUDED in the House-passed FY2027 NDAA (H.R. 8800)** (Biggs press release; Rules Committee amendment record; meritalk). NOT law as of dive date.
- Context: 2023 version = 1% penalty; evolution 1% → 2% (Senate) / 0.5–1% (House) documented — shows incentive-based enforcement moving from fringe to floor amendment.

### FINDING 6.1.2 — Single-audit architecture changes [A]
- OMB April 2024 Uniform Guidance revisions (2 C.F.R. §200.501): single-audit threshold **raised $750,000 → $1,000,000**, effective fiscal years beginning on/after 2024-10-01 (89 FR 30046; 89 FR 80055); Type A threshold $1M / $34M cap; equipment threshold $5k→$10k; de minimis indirect 10%→15%.
- Nov 2025 OMB Uniform Guidance update: new compliance/audit requirements (testing changes); May 2026 OMB proposal does NOT lower the $1M threshold (multiple confirmations).
- Federal Audit Clearinghouse: moved Census → GSA Oct 2023; **GAO-24-106207 (2024-04): highly critical of FAC functionality; recommended a government-wide single-audit quality review** (thompsongrants summary — pull GAO primary).
- FSRS subaward reporting (2 CFR 170): primes must report subawards ≥$30,000 by end of following month — the thin local-visibility layer POGO documented failing (2.2.2).

### FINDING 6.1.3 — FOIA state of play (ch. 36 texture) [A/B]
- FY2024: third consecutive year of double-digit request growth (FY23→24 **+25%**, FY22→23 +29%, FY21→22 +10%) (DOJ OIP summary via foiaadvisor commentary, B); practitioner hypothesis: AI-assisted request volume contributing; FY2025 risk flagged re buyouts/RIFs.
- Agency texture (FRB FY2024 report, S): 772 requests received / 1,098 processed; 47 backlogged.
- FOIA.gov = the citizen's dashboard; M-25-32 AI-era guidance context (4.1.6).

### FINDING 6.1.4 — Comparative sidebar: the UK's identical disease [A/S]
- **UK Whole of Government Accounts 2024-25: DISCLAIMED by the C&AG for the third consecutive year** (NAO press release 2026-06-18, S): cause = English local-government audit backlog — 280 local submissions unaudited or disclaimed (127 disclaimed / 35 qualified / 114 unmodified at the backstop date); WGA consolidates 10,000+ bodies incl. Bank of England.
- UK response: **legislated a new Local Audit Office** to rebuild local audit capacity — an enacted fix for an audit-capacity collapse (gov.uk WGA governance statement, S).
- UK MoD 2024-25: qualified opinion — management-imposed scope limitation on £6.13B assets under construction + £2.56B Excess Vote regularity breach (nao.org.uk, A).
- SIDEBAR THESIS (verified): the Missing Audit is not an American failure of will alone — the only peer attempt (UK WGA) produced the same disclaimer pattern from the same cause (local audit capacity), and Parliament responded with institutional legislation. The US has passed no equivalent.

### FINDING 6.1.5 — Taxpayers Right to Know Act [U]
- Not located in 119th Congress record this pass (prior versions: program-level cost/performance disclosure; passed House multiple times, never Senate). CARRIED: verify status before any Part VI mention.

## RESEARCH PHASE COMPLETE — MASTER STATUS (all six phases)

| Phase | Scope | Status |
|---|---|---|
| 0 | Ground verification (USAspending/FPDS/SAM/FiscalData) | COMPLETE — 2 passes |
| 1 | Part I ch. 1–7 (Ledger, Watchdogs, Auditors' Auditors, Nine Strikes, Money Inside, DOGE, When Congress Audited) | COMPLETE — 7 passes |
| 2 | Part II ch. 8–11 (Anatomy, Window, Ledgers, Honest Limits) | COMPLETE — 3 passes |
| 3 | Part III ch. 12–17 (Pentagon, Intragov Fog, Shadow Ledger, Central Bank, Pass-Through, Beyond Beltway) | COMPLETE — 3 passes |
| 4 | Part IV ch. 18–23 (Stack, Screens, Gov's Own AI, Walked Example inputs, Verification Rule, Run It Yourself) | COMPLETE — 3 passes |
| 5 | Part V ch. 24–34 (Annual Bleed → Your Dollar's Journey) | COMPLETE — 4 passes |
| 6 | Part VI ch. 35–37 + sidebar | COMPLETE — 1 pass |

## MASTER OPEN-ITEMS LIST (consolidated for write phase — every pin in one place)
**Primary pulls (write-time):** DOWIG-2027-032 MW #14 title + 5th non-compliance instance · DoD cumulative audit spend FY2018–26 · E&Y $869M vs $990M reconciliation · Truman Committee primary report pages (51 reports, select quotes) · Grace Commission original CBO/GAO assessment letters + Grace 1984-01-12 letter · GAO-26-108615 full text + Wall of Receipts footnotes · GAO-24-106214 primary (OTA $40B / unlinked $1.3T) · GAO-24-106207 FAC primary · CBO DoW-name-cost report (Wayback pub 61942) · Treasury Tax Expenditures FY2027 volume total · 31 U.S.C. §714 text · NY Fed SOMA unrealized-loss footnote · MTS Table 9 FY2026 function shares primary · agency outlays FY2025 recompute from MTS Table 5 · IRS ERC fact sheet Dec 2025 · PACE post-2025 status · Pindrop primary (if used) · SIGAR/SIGIR primary quotes (Aloise, Bowen) · Feeding Our Future DOJ sentencing release (Bock 41.5y) · HHS OIG UnitedHealth $4.7B report primary · VA 2015 Orlando conferences (~$11.3M, VA OIG) · Hanford lifecycle estimate (retry search) · SNAP latest improper rate · Ukraine $183B package-by-package · DOD $553B vs $445B obligations reconciliation method · FAC annual federal-awards universe · SBA OIG $200B+ primary report · "Program Fraud Prevention Act of 2016" statute-name verification.
**Status pins (date-sensitive, re-check before print):** DoW codification (FY27 NDAA conference) · government funding after 2026-12-11 CR · CIGIE litigation (PEER v. OMB) + H.R. 9725 floor fate + CIGIE chair vote · Feb 2027 expected DoW component opinions (Navy WCF, DISA, DIA, NGA) · Taxpayers Right to Know Act 119th status · SLFRF final P&E reports (due 2027-04-30) · PACE/PRAC funding posture.

**Log file:** V00T-evidence-log.md — complete research record for the writing phase.


---

# PASS 7.1 — OPEN-ITEM SWEEP: statute pulls, corrections, reconciliations (2026-12-02)

### FINDING 7.1.1 — 31 U.S.C. §714 (GAO–Fed audit perimeter) — PRIMARY PULLED [A]
- Full text retrieved (law.cornell.edu). Statutory objects: FIEC, Federal Reserve Board, Federal reserve banks, FDIC, OCC.
- Core access grant: §714(d)(1) Comptroller General "shall have access... to any records and property of or used by an agency... and may make and retain copies" — access to officers, employees, contractors, "other agents and representatives."
- Monetary-policy carve-out: §714(b) — GAO audit of the Board/banks EXCLUDES "deliberations... on matters of monetary policy" and §714(c)(1) bars disclosure of foreign-central-bank transactions; §714(f) (Dodd-Frank §1102, 2010): one-time audit authority for credit facilities (executed 2011).
- BOOK USE: the Fed's books are audited annually by an outside auditor (statements published), but the government's own auditor is barred from the monetary core — the statutory wall between the Missing Audit and the central bank.

### FINDING 7.1.2 — VA conferences CORRECTION [A/S]
- OUTLINE ERRATUM: the case is FY2011 conferences / VA OIG report Oct 2012 — NOT "2015, $11M."
- FACTS: two HR conferences, Orlando; **$6.1M** (VA had told Congress $5.1M); **$762,197 of costs wasteful**; employees improperly accepted room upgrades, meals, limousines, golf, spa, helicopter rides, Rockettes tickets; Assistant Secretary John Sepulveda resigned; unauthorized commitments $173,577 (catering); $97,906 unnecessary promotional items; purchase-card misuse; interagency agreements (HHS) funded "freebies."
- SYSTEMIC: VA gave Congress four different answers for FY2011 conference spending ($20M → >$100M → "no reliable number" → $86.5M); Chairman Miller (VA Committee): 10–15% of VA conference spending wasteful = **$10–15M/yr minimum**; "funny money accounting must stop" (veterans.house.gov; hearing CHRG-112hhrg78771, govinfo S-grade).
- GSA comparison point: the entire GSA Las Vegas conference = $823,000 vs. VA's $762,197 wasteful portion alone (Miller's own comparison).

### FINDING 7.1.3 — F-35 accounting anchors (GAO, 2023 pair) [A via secondary — pull report numbers]
- GAO (2023-05-23): >1,000,000 spare parts lost since May 2018, >$85M (contractor-paid value only; excludes Pentagon transport/overhead — "significantly higher" likely); cause: Pentagon unprepared when parts-tracking moved to DOD in 2012.
- GAO (2023-05-30): F-35 procurement costs +$13.4B since 2019; total program ≈ $1.7T; schedule stretched.
- Pairs with Nov 27, 2026 GAO finding (~17,000 parts / up to $2.5B; primary pull queued) and DOWIG-2027-032 MW #8 (F-35 property accountability; omission material, not quantifiable).

### FINDING 7.1.4 — OTA growth curve (GAO via Nextgov) [A/B]
- FY2016: 248 awards / $1.4B → FY2017: 384 / $2.1B → FY2018: 618 / $3.7B (GAO audit Nov 2019; enhanced authority from NDAA 2016 §845/§809 pilot); oversight gaps noted even then (higher-level review missed in 2 of 11 prototypes).

### FINDING 7.1.5 — Canceled/expired Pentagon funds [A/B]
- FY2013–FY2018: Pentagon canceled ≈ **$71.7B** — $49B O&M + $14.1B procurement + $8.6B personnel (GAO per Fortune, S); ~$80B figure incl. prior years; FY2019 canceled $18B → FY2020 $12.7B (DoD Comptroller Sherwood).
- POGO testimony (Smithberger, Senate Budget Cttee May 2021): cost forecasting overestimates needs; excess unobligated balances; recommended annual GAO report on unobligated/expired/canceled funds.
- DoD responses: Army Command Accountability and Execution Review (2017); DoD Dormant Account Review policy (2019).
- Counterpoint (balance): GAO lead analyst Arkin: no single cause; expiration/cancellation will always occur at some level; former Acting Comptroller McCusker: "small part of government-wide budget authority," not cause for concern.

### FINDING 7.1.6 — E&Y contract complex: RECONCILED [A]
- **Sept 2026 (HQ042326FE061):** labor-hour, max **$989,996,050** — audit of DoW agency-wide consolidated FS, FY2027–2031 + Defense Working Capital Fund; completion 2032-03-31; **"competitive acquisition for which one quote was received"**; initial face value $388,273,413; FY2026 $62.59M + FY2027 $325.68M planned obligations (ClearanceJobs contract summaries; Bloomberg Law, A: "five-year, $990M contract").
- **Oct 8, 2026:** two DFAS labor-hour awards, combined max **$869.4M** — Navy/Marine Corps ($455.4M) + Air Force GF ($414M) FS audits; one quote per solicitation; $155.3M FY2027 O&M planned.
- Combined EY ceiling ≈ $1.86B. KPMG exit (April 2026; lost ~$60M/yr Pentagon work; 450+ staff redeployed) explains the one-quote market.
- War Data Platform (ex-Advana) = the AI reconciliation layer; targets: DWCF clean FY2027, agency-wide FY2028 (explainx synthesis, B; DefenseScoop/DoD primary queued).

### FINDING 7.1.7 — Hanford: the full escalation ladder [A]
- Remaining-cost estimates by year: 2012 $112B → 2015 $110B → 2016 $103.5–107.7B → 2019 **$323.3B–$677B** (tank waste alone $221.4B–$518.1B, from $53.5B in the 2016 report; consent-decree revision) → 2023 GAO-23-106093 ≈ **$341B, complete 2084** → 2025 Lifecycle Report (2025-04-15) **$364B–$589.4B, active cleanup to FY2086, stewardship to 2100+**.
- GAO-23-106093: HLW-treatment alternatives $135B–$5T; none meets the 2047 legal deadline (earliest 2061); DOE never sought independent validation of its analysis (GAO recommendation).
- Spent to date: ~$65B; current funding ~$3B/yr vs. required peak $8B (early 2060s) to $13B (2075) — underfunding itself inflates lifecycle cost (facilities maintained longer).
- 2026: record $3.2B appropriation (H.R. 6938, Senate 82-15) — still ~$3B short of the $6.15B state officials say the timeline requires.
- Efficiency findings: FFRDC (2022) grout pathway = 15 yrs faster, $111B saved; dual glass+grout (2026) = 12 yrs/$12B; WTP hot commissioning began Oct 2025; $45B tank-waste contract (2023; BWXT/Amentum/Fluor JV).
- BOOK PLACE: ch. 28 anchor case — the largest environmental liability in the federal books, estimated by its own department, growing every cycle, underfunded against its own schedule.

## OPEN ITEMS CARRIED FORWARD (updated — pins closed this pass: §714 ✓ · VA conferences ✓ · E&Y $869M/$990M ✓ · Hanford ✓ · F-35 2023 pair numbers ✓ · OTA curve ✓ · canceled funds ✓)
Still open: DOWIG-2027-032 MW #14 title + 5th non-compliance · DoD cumulative audit spend · Truman/Grace primaries · GAO-26-108615 full text · GAO-24-106214/24-106207 primaries · CBO DoW-cost report figures (direct PDF pattern try: cbo.gov/system/files/2026-01/61942*.pdf) · Tax Expenditures FY2027 total · NY Fed SOMA footnote · MTS Table 9 primary recompute · IRS ERC fact sheet · PACE status · SIGAR/SIGIR quotes · Feeding Our Future DOJ release · HHS OIG UnitedHealth primary · SNAP latest rate · Ukraine $183B by package · DOD $553B/$445B method · FAC universe · SBA OIG $200B primary · MA fraud-risk statute name · War Data Platform DoD primary · 20% error-tolerance definition primary · DOD 90-day statutory basis.

---
*Pins being worked. Log continues.*


---

# PASS 7.2 — OPEN-ITEM SWEEP II: Shadow Ledger total · MA statute correction · SNAP · FY2025 budget table (2026-12-02)

### FINDING 7.2.1 — Tax expenditures: the headline total [A/B]
- **JCT (report JCX-45-25, 2025-12-03, "Estimates of Federal Tax Expenditures for Fiscal Years 2025–2029"): tax breaks cost ≈ $2.2 trillion in 2025** (PGPF compilation, 2026-01-14, B-transcribing-A). JCT definition quoted: "any reductions in income tax liabilities that result from special tax provisions or regulations that provide tax benefits to particular taxpayers."
- Framing anchors (verify arithmetic at write): $2.2T > Social Security, Medicare, defense, or ANY single spending program; exceeds the FY2025 deficit ($1.775–1.8T) by ~$444B.
- Treasury parallel volume (FY2027, 11-yr window, $5M floor) total — still to pull; JCT/Treasury methods differ (documented at 3.2.1); book uses JCT total for the headline, Treasury items for detail, methods noted.

### FINDING 7.2.2 — MA fraud-risk requirement: CORRECTION [A]
- The mandate trail is NOT "Program Fraud Prevention Act of 2016" (secondary-source error — do not use).
- Correct trail: **Fraud Reduction and Data Analytics Act of 2015 (FRDAA, incorporated in PIIA 2019)** requires agencies to conduct fraud risk assessments per GAO's Fraud Risk Framework (A Framework for Managing Fraud Risks in Federal Programs, GAO-15-593SP); plus GAO's 2017 recommendation to HHS (create/implement antifraud strategy — GAO closed it as implemented; GAO-26-107946 now finds the MA-specific comprehensive assessment still not conducted). CMS position: "does not conduct its Medicare risk assessments to specifically identify fraud risks" (July 2025 statement to GAO). CMS neither agreed nor disagreed with GAO-26-107946 recommendations.
- Also locked from GAO-26-107946 primary: VA Community Care $608M improper (2.4%) FY2025; both programs rated 0/○ on "conducted a fraud risk assessment" row of GAO's table; MA improper flat 5.42–10.28% FY2020–25; RADV audit backlog delays recovery.

### FINDING 7.2.3 — SNAP: error rates and the new cost-share regime [A/S]
- FY2025 NPER **10.62%** ($10.1B: overpayment 9.28% + underpayment 1.33%) (USDA press release 2026-06-24, S; FNS QC tables, S). FY2024: 10.93%. Historical arc: ~4.8% avg FY2004–15 → ~11.4% avg FY2023–25. FY2020–21 rates never issued (COVID flexibilities).
- OBBBA/H.R. 1 cost-share: state bands ≥6% → 5/10/15% of benefit costs from FY2028 (using FY2025 or FY2026 rates first year); FY2025 release = first rate year that can trigger it; 13 states + Guam in the 15% band; CBPP documents NJ penalized for improving (14.33%→6.86% still 5% band) — incentive-design lesson for Part VI.
- Fraud vs error (fraud-language rule applied): trafficking estimate 1.6% of benefits (~$1.27B/yr, USDA 2015–17 study — most recent); EBT card skimming theft $349M H1 2025 (Propel estimate, C); recipient-fraud claims Q1 FY2025: 226,000 claims/$102M. CRS IF10860 (A): NPER "is not a measure of fraud."

### FINDING 7.2.4 — FY2025 budget table (for ch. 34) [A/B]
- Treasury final MTS FY2025 (via AAF rendering, A): SS $1,600B · Medicare $997B · Medicaid $668B · Net Interest $970B · National Defense $917B · VA $377B · EITC $66B · SNAP ~$95B (PIN exact) · ACA PTC $129B · Education $35B (post-OBBBA loan accounting) · DHS $115B · EPA $37B · FDIC −$31B.
- RECEIPTS: individual income $2.7T · payroll $1.7T · corporate $452B (−15%, OBBBA deductions) · customs $195B (+153%, tariffs) · excise $106B.
- **DISCREPANCY PIN:** CBO says net interest "surpassed $1 trillion for the first time" in FY2025; Treasury MTS shows $970B. Likely gross-vs-net treatment. Resolve against MTS Table 9 + CBO MBR notes at write time; both A-grade — do not blend.
- Debt held by public FY2025: $30.3T (98% GDP); FY2026 deficit $1,992.5B (MTS final); borrowed share of FY2026 outlays 26.9%.

## REMAINING OPEN ITEMS (final carry list — all else closed)
DoD cumulative audit spend (recompute from AFRs) · DOWIG-2027-032 MW #14 title (likely SBR-cluster; write-time pull) · Truman/Grace primaries · GAO-24-106214/GAO-24-106207/GAO-26-108615 full PDFs (URLs logged) · CBO DoW-cost figures (direct PDF pattern) · Treasury FY2027 TE volume total · NY Fed SOMA footnote · IRS ERC fact sheet · PACE status · SIGAR/SIGIR quotes · Feeding Our Future DOJ release · HHS OIG UnitedHealth primary · Ukraine $183B by package · DoD FY2025 obligations method ($553B GovTribe vs $445B CRS FY2024) · FAC universe · War Data Platform primary · DOD 90-day statutory basis · Treasury MTS-vs-CBO interest reconciliation.

---
*Research corpus complete: 11 passes, ~40,000 words of evidence across 7 phase-blocks. Ready for the writing phase on your word.*


---

# PASS 7.3 — PRIMARY PULLS: GAO-24-106214 · GAO-26-108615 · five non-compliance reconstruction · revolving door (2026-12-02)

### FINDING 7.3.1 — GAO-24-106214: full detail [A]
- FY2022: **49 of 152** CFS-reporting agencies did not report to USAspending; **25 executive-branch non-reporters with >$5B FY2022 net outlays**; neither Treasury nor OMB has clear responsibility to determine who must report.
- Cross-source inconsistency example: Treasury's FY2022 AFR COVID obligations EXCEEDED its USAspending amounts by **>$195 billion**; DOT differed by $10M.
- OTA finding confirmed: **>$40B OTAs unreported, incl. >$10B COVID-related**; agencies use differing approaches; completeness unclear.
- BOTH Matters for Congressional Consideration remain OPEN as of Feb 2026: (MCC-1) amend DATA Act to assign Treasury/OMB responsibility for determining required reporters + overseeing completeness; (MCC-2) amend DATA Act to include OTAs in the reportable-award list. (GAO tracker on gao.gov)
- OMB recommendation (comparability guidance) OPEN as of Jan 2026.
- BOOK USE: ch. 9/11 (the window's legal holes, verbatim) and Part VI agenda items #1 and #2 — pre-drafted by GAO itself, still unenacted.

### FINDING 7.3.2 — GAO-26-108615: full detail [A]
- Named failure example: **Defense Health Agency IT services contract (700+ military treatment facilities) — DOGE claimed $1.7B savings; no termination, scope, value, or funding action ever taken → $0 saved.**
- 108 of 264 leases ($15.3M of $53.5M) already in termination before DOGE existed.
- Grants: 96% of reported savings unverifiable. Contracts: majority did not follow stated methodology. Leases: no calculation explanation at all.
- Wall of Receipts never updated since initial Feb 2025 iteration; DOGE gave GAO no response and no comments on the draft; recommendation (prominently display data limitations) OPEN; page still live as of July 7, 2026.
- Context line: federal agencies obligated **>$2 trillion for contracts, grants, and leases in FY2025** (GAO).
- GAO contact: Jessica Lucas-Judy, Director, Strategic Issues.

### FINDING 7.3.3 — FY2026 audit: the five non-compliance instances, reconstructed [A]
- From DOWIG-2027-032 + inkstick full-text reconstruction: (1) FISMA noncompliance; (2)–(4) three PIIA failures (risk assessments, reliable estimates, <10% unknown/improper for required programs); (5) Antideficiency Act reporting — DoW reported ZERO ADA cases to Congress and the President while its own general counsel confirmed two overdue ADA cases totaling **$98.8M** [A/B — pull report's compliance section primary at write time for exact wording].

### FINDING 7.3.4 — The revolving door, quantified [B/C — pull POGO primaries]
- POGO "Brass Parachutes" (2018): 645 instances in a single year of top defense contractors hiring former senior officials/officers; ~90% became registered lobbyists; 80% of four-star retirees ended up in defense industry (per compilation; pull POGO report).
- POGO revolving-door database: 242 retired generals through the door 2019–2021 (2022 database).
- TransDigm: DoD OIG (2019) documented average markups of ~3,800% on sole-source spare parts (DOD IG primary pull queued).
- Boeing C-17 soap-dispenser markup 7,943% (documented via Grassley/POGO; pull primary).
- GAO High-Risk: DOD Financial Management on the list since 1995 (corroborate with GAO high-risk 1995 update).
- First-audit quote (Nov 2018, Reuters): Deputy Secretary Shanahan: "We failed the audit, but we never expected to pass it... an audit on a $2.7 trillion dollar organization."
- Cumulative Pentagon funding since first failed audit: $3.9T FY19–23 (NPP calculation; refresh to FY26 at write — likely ~$5T+).

### FINDING 7.3.5 — Audit-cost pin: partial closure [A]
- No official cumulative figure exists. Documented components: Guidehouse audit-remediation support contract HQ0423-18-F-0055 (max $49.8M; cumulative $43.4M through FY2021 options — war.gov contract notices, S); Hurst: audit support/remediation spending +$169M YoY (FY2026); E&Y ceiling $990M + $869.4M (FY2027–31, 7.1.6).
- BOOK DECISION: report the verifiable components + state plainly that the department has never published a consolidated audit-cost figure — itself a finding.

## REMAINING OPEN ITEMS (final-final list)
Truman/Grace primaries · Treasury FY2027 TE volume total (JCT $2.2T accepted as headline) · NY Fed SOMA footnote · IRS ERC fact sheet · PACE status · SIGAR/SIGIR quote primaries · Feeding Our Future DOJ release · HHS OIG UnitedHealth primary · Ukraine $183B by package · DOD FY2025 obligations method note · FAC universe · War Data Platform primary · DOD 90-day statutory basis · MTS-vs-CBO interest reconciliation · TransDigm/soap-dispenser/Brass Parachutes POGO+IG primaries.

---
*Write-phase pull sheet now final. All pins either closed or carry a documented workaround path.*


---

# PASS 7.4 — PRIMARY PULLS: TransDigm record · SIGAR final report verified quotes (2026-12-02)

### FINDING 7.4.1 — TransDigm: the spare-parts file, primary-sourced [A]
- **DODIG-2019-060 (2019-02-25):** 47 spare parts, 113 contracts, $29.1M; excess profit on 46 of 47; margins 17%–4,451%; **$16.1M excess profit**; TransDigm refused uncertified cost data in 15 of 16 requests; 39 of 47 parts sole-source (dodig.mil, S-grade host). Company initially declined refund; repaid $16.1M after 2019-05-15 Oversight hearing (Cummings release).
- **DODIG-2022-043 (2021-12-13):** follow-up business-model audit — 5,113 DoD–TransDigm contracts 2017–2019 ($568.6M); >95% below the TINA threshold (10 U.S.C. §2306a); $20.8M excess profit on 105 parts/150 contracts; margin up to 3,850.6%; **"Without the necessary legislative changes, the [Department of Defense] will continue to be unable to perform adequate price reasonableness determinations"** — IG declined to issue NEW policy recommendations because the 2019 report's recommendations remained OPEN (oversight.gov PDF, S).
- **The 32-report history:** DOD OIG: 32 spare-parts pricing audits since 1998; in only 3 did DoD obtain fair and reasonable prices (Fine testimony, CHRG-116hhrg36511, congress.gov host).
- 2006 audit: $5.3M overpaid on 77 parts.
- Hearing texture (2019): CEO Kevin Stein admitted employees withheld cost data for 15 parts; AUSD Fahey: "sickening business practices"; Khanna: "war profiteers"; AOC clutch-disk exhibit ($32 cost / $1,443 price / 4,436% margin; 149 disks; $215,007 vs $4,768); defense pricing chief Shay Assad's private email: "unconscionable greed" (Capitol Forum, B).
- Cummings (2019-05-24): "We saved more money today for the American people than our Committee's entire budget for the year."
- BOOK PLACE: ch. 29 (Big Five) + ch. 31 (Legal But Wrong) — the documented anatomy of legal price gouging; the legislative fix the IG begged for remains unpassed as of dive date (verify status at write).

### FINDING 7.4.2 — SIGAR final report: verified record + quotes [A/S]
- Final report issued 2025-12-03 (125 pp.); SIGAR closed 2026-01-31 per FY2025 NDAA; final forensic audit required by that statute; MWI/West Point archives the report + oral histories (MWI, A-host).
- Totals verified: **$144.7B appropriated 2002–2021** for reconstruction (report's broader tally $148.2B); **1,327 instances of WFA, $26B–$29.2B; waste = 93%** of documented losses; **$4.6B savings generated**; 171 criminal convictions, 141 contractor suspensions, 582 debarments; ~900 reports; ~1,500 recommendations.
- **Left behind: $38.6B** ($7.1B weapons; 96,000 vehicles; 427,300 weapons; 162 aircraft; 17,400 NVGs) — "the core of the Taliban security apparatus."
- Verified quotes: Aloise: "The government we created over there ... was essentially a white collar criminal enterprise" (GWU Defense Writers Group transcript; CBS, S: "white-collar criminal enterprise"); "The deterrent effect of SIGAR was huge"; "if we're going into Gaza or we're going into Ukraine, and you don't have something like a SIGAR ... it's not gonna work out well — for at least the United States taxpayer" (CBS, S).
- Report language: "two-decade long effort fraught with waste"; "The outcome in Afghanistan should serve as a cautionary tale."
- Oversight-of-the-oversight texture: Biden administration stonewalled SIGAR ~1 year post-withdrawal claiming jurisdiction ended with troop departure; Congress forced resumption (CBS, S). SIGAR not consulted for Hegseth's 2025 withdrawal review (Defense One, A). Increasing classification of SIGAR findings after ~2012 (CBS, S).
- Sopko (NPR, S) on G222: $480M; planes "couldn't fly... parts fell off."
- Closure math for ch. 25: SIGAR's entire lifetime cost vs. $4.6B savings + deterrence — the only office in this book with a positive documented ROI ledger (pull SIGAR budget history at write for exact cost).

## REMAINING OPEN ITEMS (short list — everything else closed)
Truman/Grace primaries · Treasury FY2027 TE volume total (JCT $2.2T headline stands) · NY Fed SOMA footnote · IRS ERC fact sheet · PACE status · HHS OIG UnitedHealth primary · Ukraine $183B by package · DoD FY2025 obligations method note · FAC universe · War Data Platform primary · DOD 90-day statutory basis · MTS-vs-CBO interest reconciliation · SIGAR lifetime budget (for ROI math).

---
*Pins nearly exhausted; corpus remains write-ready.*


---

# PASS 7.5 — PRIMARY PULLS: ERC/OBBBA · PACE live stats · Ukraine money table · Medicare Advantage corrected record (2026-12-02)

### FINDING 7.5.1 — ERC/OBBBA: primary guidance pulled [A/S]
- **IRS Fact Sheet 2025-07 (IR-2025-106, 2025-10-22):** OBBBA §70605(d) prevents IRS from allowing/refunding Q3/Q4 2021 ERCs filed after 2024-01-31, even if otherwise eligible; effective for claims allowed/refunded after 2025-07-04; claims already refunded before 2025-07-04 are NOT clawed back; disallowance via Letter 105-C; appeal path via Independent Office of Appeals for timely-filed claims; promoter due-diligence penalties added (irs.gov, S).
- Statute of limitations extended to 6 years; §6676 20% excessive-claim penalty reaches employment-tax refund claims (EY/Lexology, A).
- IRS-CI COVID fraud (Feb 2025): 2,039 cases initiated, 1,028 indictments, 569 sentenced (avg 31 months).
- Court texture: Stenson Tamaddon, LLC v. IRS (D. Ariz., 2024-07-30): moratorium upheld but "cannot last forever, or else it would be an impermissible de-facto cancellation"; ERC Today LLC v. McInelly (D. Ariz., April 2025): preliminary injunction against risking-model disallowances DENIED.
- National Taxpayer Advocate 2024 MSP: most serious problem — ERC processing failures (taxpayeradvocate.irs.gov PDF, S).

### FINDING 7.5.2 — PACE/PRAC: live numbers + statutory survival [A]
- PRAC Advanced Data Analytics page (2026-11-02): **90+ data sources, 1B+ records, 50+ OIG/law-enforcement partners, 1,360 investigations, 24,607 subjects, $2.6B+ potential fraud** (pandemicoversight.gov, S).
- **OBBBA (P.L. 119-21, July 2025) extended PRAC sunset to 2034-09-30 and expanded jurisdiction to OBBBA-funded programs** (PRAC Semiannual Report to Congress, Oct 2025–Mar 2026, pandemicoversight.gov, S).
- Toolset documented: data matching, anomaly detection, risk modeling, social network analysis, RPA, link analysis, OSINT (congress.gov hearing record CHRG-117shrg49912).
- FCC OIG dashboard case: 30+ risk indicators across ECF/EBB/COVID Telehealth ($9B programs) (Wiley alert, B).
- GAO's standing recommendation (per CHRG-117shrg49912): permanent government-wide analytics capability; ROC died 2015; PACE pandemic-scoped + time-limited; GAO matters-for-Congress #9 still open (April 2026).
- PACE pin CLOSED.

### FINDING 7.5.3 — Ukraine: the money, by statute [A]
- Five congressional Ukraine laws (March 2022–April 2024): **$174.2B appropriated** (CRS R47275 via congress.gov, S): P.L. 117-103 Div. N (3/15/2022, $13.6B) · P.L. 117-128 (5/2022, $40B) · P.L. 117-180 Div. B (9/30/2022) · P.L. 117-328 Div. N (12/29/2022, omnibus $45B) · April 2024 national-security supplemental (P.L. 118-47, $61B Ukraine-related incl. replenishment).
- SIG for Operation Atlantic Resolve ("Ukraine Oversight"): **$182.75B appropriated/made available by Dec 2024 → $196.43B by June 2026** (incl. agency funds + NATO PURL receipts); **$121.2B paid out by 2026-06-30**; of the Feb-2025 snapshot, ~$119B direct benefit to Ukraine ($65.9B military) (stateoig.gov OAR reports, S; ABC/militaryspend, S/NA).
- Kiel Institute (direct bilateral only): ~$131.5B reached Ukraine itself; Europe combined exceeded US from 2025 onward (monthly flows ~55% Europe).
- "$350 billion" claim: fact-checked FALSE by ABC News (S) — book uses this as a documented data-literacy case: three defensible numbers exist ($174.2B appropriated / $196.4B made available / ~$131.5B direct to Ukraine), each correct under a stated definition.
- No new Ukraine aid law since April 2024; FY2026 USAI $400M; PURL (NATO allies buying US weapons for Ukraine): $4.8B paid by 24 allies through June 2026 (Kiel via militaryspend, NA — pull Kiel primary at write).
- Framing: ≈ $1,025 per federal income-tax filer (militaryspend calculation method — recompute at write).
- Also: $20B loan to Ukraine (Dec 2024, repaid via frozen-Russian-asset interest; separate from the $196.4B).
- 2026 activity: House passed >$1B new aid bill June 4, 2026; Senate not acted.

### FINDING 7.5.4 — Medicare Advantage: corrected, primary-sourced record [A/S]
- **CORRECTION LOGGED:** the "$4.7B UnitedHealth overpayments" framing conflates two records. Accurate statement set:
  1. HHS OIG (OEI-03-23-00380, Oct 2024): **$4.7B in risk-adjusted payments** came from diagnoses reported ONLY via in-home HRAs ($3.45B) and HRA-linked chart reviews ($1.29B) — i.e., $4.7B is the program-wide HRA-only diagnoses figure, NOT a UnitedHealth-specific overpayment [A].
  2. CMS's own estimate (FY2021 final rule, Jan 2023): **>$15B Part C overpayments ≈ 7% of Part C payments** (payment year 2019 basis) [A via MedPage Today].
  3. Plan-level OIG audits (named): UnitedHealthcare of Wisconsin **$46.9M** (A-07-24-01214, 2025) — United requested withdrawal of ALL recommendations; MediGold $2.2M; Gateway $4.3M; unnamed plan $5.4M (202 of 210 enrollee-years unsupported) [A].
  4. Recovery machinery failure (documented since 2005): 31% of diagnoses unconfirmable in 22-plan audit ($4.2B projected); 2007 expected $500–800M recovery → <$14M collected; "high-flyers" known by 2008 ($7B improper estimate); 2011–2015 RADV audits still unfinished years later; GAO: CMS did not properly audit or recover (KFF Health News; FierceHealthcare/CPI, A) [A].
  5. May 2025 CMS "significant expansion": clear 2018–2024 RADV backlog; medical-coder workforce 40 → ~2,000 by Sept 2025; ~550 contracts; records per plan 35 → 35–200; administrator Oz: "crushing fraud, waste and abuse" (CMS statements via B/S coverage).
- Kaiser $556M / Aetna $117.7M settlements stand as enforcement texture (HHS OIG semiannual, logged 5.3.1).
- Book rule application: describe, cite, let the pattern speak; "upcoding" assertions remain OIG/DOJ-documented only.

## REMAINING OPEN ITEMS (write-phase pull sheet — final)
Truman/Grace primaries · Treasury FY2027 TE volume total (JCT $2.2T headline stands) · NY Fed SOMA footnote · IRS ERC fact sheet archived copy ✓ (CLOSED) · SIGAR/SIGIR quote transcripts ✓ (CLOSED) · Feeding Our Future DOJ sentencing release · DOD FY2025 obligations method note · FAC universe · War Data Platform primary · DOD 90-day statutory basis · MTS-vs-CBO interest reconciliation · Kiel primary for PURL/allocations.

---
*All actionable pins closed except pure write-time document pulls. Research corpus: 14 passes.*


---

# PASS 7.6 — War Data Platform primary chain · net-interest reconciliation RESOLVED (2026-12-02)

### FINDING 7.6.1 — War Data Platform / Advana: the complete audit-AI money trail [A/B]
- **2026-01-12:** Hegseth memo "Transforming Advana to Accelerate Artificial Intelligence and Enhance Auditability" — Advana split into three: (1) War Data Platform = "common data foundation for AI-enabled military and enterprise operations"; (2) Advana for Financial Management → back to Comptroller (audit remediation layer); (3) WDP Application Services. CDAO reports status to the Secretary's office every 45 days until full operational capability (DefenseScoop 2026-01-23; st-dba synthesis, NA).
- **2021:** Booz Allen wins 5-yr $647M (later $674M) Advana expansion; Advana began in the Comptroller's office to unify 400+ (later 700+) business systems; CDAO absorbed it 2022; July 2025 AAMAC re-compete canceled, program in limbo; FY2025 AFR conspicuously omitted Advana after 7 straight years of mentions (POGO's Burger: "Questions should be asked — by the press and Congress") (DefenseScoop series, B).
- **2026-07-09:** Accenture Federal Services selected — 5-year task order, ceiling **$821M+** (Alliant 2 vehicle; beat 4 bidders; GSA assisted acquisition; award not publicly posted on contract databases — DefenseScoop had to report it from sources) (DefenseScoop, B).
- **CDAO (DVIDS release):** reversed an adverse audit rating to a **clean SOC-1 audit on WDP financial-reporting controls** within one year; CDAO realigned under CTO (Under Secretary Emil Michael) per the White House AI Action Plan (DVIDS, B-host).
- **Hurst (DefenseScoop 2026-11-18, B):** "We cannot remediate and modernize all of these systems in a two-year period... Instead, we are taking data from those systems and bringing it into the War Data Platform using Advana for Financial Management, creating an authoritative data environment for conducting the audit." Data "manipulat[ed]... to include super intelligence and AI" for reconciliation and error-source identification.
- **GAO-26-109115** catalogued the strategy: material line-item testing + large manual samples + AI, instead of remediating controls first (the methodology caution logged at 1.6.3).
- **Critics:** former senior defense official: "You don't fix a broken program by changing the name on the cover sheet and then hiring the same type of firm, and many of the same characters, that produced the original problems" (DefenseScoop 2026-08-07, B). Govini CEO (former defense data official): the Booz Allen build was a "single vendor... bespoke vertically integrated solution... applied generically to every problem set" (March 2025 op-ed).
- MONEY TRAIL SUMMARY (ch. 3/5/20): Booz Allen $647M (FY2021–26) → Accenture $821M ceiling (FY2026–31) + E&Y $990M + $869.4M (FY2027–31) + $200M OBBBA "agentic SI" + $169M audit-support/remediation increase — the audit-industrial complex's AI pivot totals ≈ $3.5B ceiling in disclosed contracts for a single department's attempt to pass one audit by 2028.
- BOOK POINT (verified framing): the largest AI-for-accountability bet in government history is a data-integration layer that does not fix the underlying 290 systems — GAO has warned the strategy may produce "a one-time clean opinion" rather than sustained control.

### FINDING 7.6.2 — Net interest: the $970B vs $1T discrepancy, RESOLVED [A]
- Treasury MTS "net interest" (budget function 900) FY2025 = **$970.36B** (exact: $970,358,886,994.32) — the figure includes offsets for interest received by federal credit programs.
- CBO's "surpassed $1 trillion for the first time in FY2025" refers to **net interest payments on the public debt** (gross interest on Treasury securities minus interest received BY trust funds/exchange programs, but excluding credit-program receipts) — CRFB (2025-12-16, A) documents both measures side by side.
- Gross interest on Treasury securities FY2025 ≈ $1.22T.
- FY2026 (MTS final): net interest **≈$1,051.8B** (14.2% of outlays; first year above $1T on Treasury's own measure; exceeds national defense ≈$965B). CBO Feb 2026 baseline: $970B (2025) → >$1.0T (2026); cre42 preliminary count $1.14T — use MTS final.
- Book rule: always name the measure (MTS net interest / CBO net-interest-on-public-debt / gross interest) — three defensible numbers, three definitions.

### FINDING 7.6.3 — Debt context pins (ch. 34) [A]
- Gross debt crossed **$40T 2026-08-18**; $40.71T at 2026-11-17; FY2026 growth ≈ $2.5T (~$6.9B/day); debt held by public $32.9T ≈ 100% GDP (walnutinvest/aitimeline renderings of Treasury, NA — recompute at write).
- Foreign holdings Aug 2026: $9.33T (Japan $1.07T; UK $1.01T record; China $591B, 18-yr low).
- Interest share of revenue FY2025: 18.5% (record, edging 1991's 18.4%); PGPF projects 25.8% by 2036.

## REMAINING OPEN ITEMS (write-phase only)
Truman/Grace primaries · Treasury FY2027 TE volume total (JCT $2.2T headline stands) · NY Fed SOMA footnote · SIGAR lifetime budget (ROI math) · Feeding Our Future DOJ sentencing release · DOD FY2025 obligations method note · FAC universe · DOD 90-day statutory basis (document as disclosed policy, not statute) · Kiel primary · War Data Platform DoD primary release (DVIDS/DefenseScoop stand) · MTS/CBO interest ✓ RESOLVED.

---
*Research corpus final: 15 passes. Every outline chapter write-ready with A-grade anchors; remaining items are document-pull mechanics for the writing phase.*


---

# PASS 7.7 — Bock sentencing verified · Minnesota Medicaid wave · new legislative items (2026-12-02)

### FINDING 7.7.1 — Aimee Bock sentencing: full verified record [A/S]
- Sentenced **2026-05-21** (U.S. District Judge Nancy Brasel, D. Minn.): **500 months (41 years 8 months)** — longest sentence in the case; **$243M restitution**; government sought 50 years.
- Judge: "This was a vortex of fraud, and you were at the epicenter" [S — minnesotareformer + Fox live coverage].
- AUSA Rebecca Kline: "Aimee Bock didn't participate in fraud, she orchestrated it, profited on it" [S].
- Judge found Bock lied on the stand (obstruction enhancement); prosecutors documented jail-call leaks of protected materials; Bock's allocution: "I don't have the words to express just how horrible I feel... I know I'm responsible" [A].
- Case stats (2026-07): 80 indicted / 69 guilty (62 pleas + 7 trial) / 23 sentenced incl. Bock; **only ~$75M recovered of ~$250M stolen** (much spent on luxury or moved overseas); lead prosecutor Joe Thompson estimate: total fraud may approach $500M [A — Wikipedia compounding AP/Star Tribune].
- $5.2M forfeiture (2013 Porsche, accounts, diamonds, devices) [earlier log].
- Court record texture (govinfo USCOURTS-mnd-0_22-cr-00223 Doc.355): wire counts on specific fraudulent site-application emails; bribery count: $310,000 for sale of "Southcross" site disguised as childcare-center sale [S-grade docket PDF].

### FINDING 7.7.2 — The May 2026 Minnesota Medicaid wave (same-week enforcement) [B → primary queued]
- **2026-05-22: DOJ charged 15 more; $90M+ across seven state-managed Medicaid programs** (autism/EIDBI $46.6M — "largest autism fraud case in DOJ history" per HHS Secretary Kennedy; housing stabilization $2.5M/yr projected → **$104M by 2024 — program shut down, "no money left"**; child care; lead defendant Muhammad Omar jumped from a 4th-floor balcony fleeing arrest).
- AAG Colin McDonald (DOJ National Fraud Enforcement Division): "conservative estimates" of **~$230B/yr stolen from taxpayer-funded programs**; "asleep at the wheel"; 450+ fraud enforcement actions since April 1; 11 strike-force prosecutors surged into Minnesota [B — Fox live coverage; pull DOJ press release + DOJ fraud dashboard primary].
- Named in filings: Jillaine Mertens ($425k child care), Cynthia Allen + Candice Langley ($3.5M housing), Mustafa Dayib + Abdulbasit Ibrahim ($975k housing), Fahima Mahamud ($5.48M FOF + child care).
- Overlap noted by DOJ: defendants shared networks with Feeding Our Future [B].
- Political context (documented, no adopted theory): Comer (House Oversight): Walz + Ellison "aware... lied... retaliated"; Comer introduced the **Stopping Fraudulent Payments Act** (2026-05-21) — "sweeping reforms to stop fraudulent payments before they go out the door" — ADD to Part VI agenda pins (text pull queued). VP Vance statement; RFK Jr.: "organized theft... not a paperwork error."
- Minnesota AG Ellison acknowledged awareness, no parallel state charges as of coverage date [B].

### FINDING 7.7.3 — DOL pandemic-UI enforcement renewal (2026-05) [B]
- Labor Department announced ramped crackdown on pandemic UI fraud with **$135B stolen** estimate; targeting foreign networks (China, North Korea, Africa) using stolen identities; pushing states to identity-verification + interstate data sharing + AI pre-payment pattern detection; Sonderling: "We're done with paying first and verifying later" [B — Fox Business; pull DOL primary].

### FINDING 7.7.4 — SIGAR budget anchor [A]
- FY2009 supplemental: SIGAR **$7.2M** (P.L. 111-era supplemental; congress.gov BILLS-111hr2346enr: $24.122M oversight line split SIGIR $7.0M / SIGAR $7.2M) [A]. Later-year budgets ~$50M class (recompute from SIGAR "Budget and Performance" pages via MWI archive at write for ROI math).
- Additional SIGAR case set for ch. 32 (all sigar.mil primary): $43M gas station (vs $500k norm) [B via ABC]; $150M private villas/guards for TFBSO staff = ~20% of TFBSO budget [ABC, B]; $2.4B capital assets unused/abandoned/destroyed (SIGAR 21-20-IP, A); TFBSO $215M extractive-industries with "mixed results" (InsideDefense, NA); ANP salary data partially verified ($300M+/yr) (SIGAR 15-26-AR, A); $1.25M slaughterhouse terminated (oversight.gov, A).

## REMAINING OPEN ITEMS (write-phase only — all research questions answered)
Truman/Grace primaries · Treasury FY2027 TE volume total (JCT $2.2T stands) · NY Fed SOMA footnote · SIGAR lifetime budget recompute · DOD FY2025 obligations method note · FAC universe · DOD 90-day statutory basis (disclosed policy) · Kiel primary · Stopping Fraudulent Payments Act text · DOJ Minnesota press release primary · DOL UI crackdown primary.

---
*Corpus complete and enriched. Every remaining item is a document pull, not a research question.*


---

# PASS 7.8 — HISTORICAL PRIMARIES LOCATED: Truman Committee · Grace Commission (2026-12-02)

### FINDING 7.8.1 — Truman Committee: primary documents located [A/S]
- **Truman Library digital primary (trumanlibrary.gov):** "August 7, 1944 – Report of the Truman Committee" — Truman Papers, Papers as U.S. Senator and VP: includes Senator James Mead's election as chairman, Mead's press release, Truman's own report on the committee, committee press release. The Feb 10, 1941 speech and the committee's 51 reports available through the same collection. [PRIMARY]
- **Senate's own assessment (senate.gov investigations page, S):** "The Truman committee proved an able 'watchdog'... deserves credit for uncovering corruption, waste, and fraud, thereby saving American taxpayers billions of dollars"; made permanent 1948 as PSI; mixed legacy: NAACP discrimination allegations avoided; Chandler pool finding criticized as campaign-season politics. [BALANCE ITEM — print both halves]
- Cost-plus texture (American Progress, A citing committee record): 1941 speech; one architect's income +1,000% via cost-plus; Texas army camp $480,000 → $2.54M.
- NPS (S): $15,000 → $360,000; saved estimated $10–15B; TIME's "Billion-Dollar Watchdog."
- Levin Center (NA): total spend <$1M over seven years vs. $10–15B saved; CBS Radio citizen-letters appeal; Corps of Engineers recommendation ~$250M.
- Truman Library oral histories (Abbott, Walsh): Truman's design philosophy — modeled deliberately NOT on the Civil War's Committee on the Conduct of the War (which meddled in operations) but on working "directly with the procurement divisions"; principal objective "to eliminate waste of money."
- Modern echo (documented): McCaskill's 2006 call for "a new Truman Committee" for Iraq (Show Me Progress, B) — the book's Part VI gets its historical mandate chain: Truman 1941 → McCaskill 2006 → this book.

### FINDING 7.8.2 — Grace Commission: primary documents located [A/S]
- **CBO PRIMARY: "Analysis of the Grace Commission's Major Proposals for Cost Control" (1984-02-28, cbo.gov PDF, S)** — the official independent assessment. Located; full pull at write.
- **Reagan Library digitized: "A Report to the President," Vol. I & II (submitted 1984-01-15)** — multiple folder PDFs live on reaganlibrary.gov; plus the **1986 Status Report required by §2903 of the Deficit Reduction Act of 1984** (the statutory follow-through mechanism: President must report status of PPSSCC savings with the budget); the Library boxes also hold **GAO's "Compendium of GAO's Views on the Cost Saving Proposals of the Grace Commission," Vols. I–II** — the GAO primary lives in the same archive. [PRIMARY — all URLs logged]
- Scale: 161 executives + ~2,000 volunteers; 18 months; privately funded (~$75–76M); 47 volumes, 21,000–23,000 pages; 2,478 recommendations in 784 issue groups (Reagan Library status report, NA-host but archival).
- Pentagon-specific: Navy history office (S): summary report claimed **DoD could save $92B over three years** (weapons buys, commissaries, bases, military health reform).
- CLAIM vs VERIFICATION: $424B 3-yr savings claim (CAGW, NA); CBO's own analysis = the controlling independent number (pull total at write).
- BALANCE (print all): (a) Reagan Library: "Most of the recommendations, especially those requiring legislation from Congress, were never implemented"; (b) CRS R44474 (A): "President Reagan endorsed, and implemented, a large proportion of the Commission's recommendations"; (c) DRA §2903 institutionalized status reporting; (d) criticism: CRI-1985 index — "Foe of Waste Got a Break — Grace's Firm Wiped Out U.S. Tax Bill Over 3 Years" (govinfo S); FACA/FOIA allegations documented in the Library's own topic guide.
- The successful-counterexample contrast (FAI, NA): Clinton-Gore National Performance Review (1993): 250 career staff, six-month deadline, 1,250 actions, "claimed over half enacted" — the reform that paired speed with executive ownership vs. the commission that produced a library. Both lessons feed Part VI.

## REMAINING OPEN ITEMS (write-phase only — historical pins now CLOSED)
Treasury FY2027 TE volume total (JCT $2.2T stands) · NY Fed SOMA footnote · SIGAR lifetime budget recompute · DOD FY2025 obligations method note · FAC universe · DOD 90-day statutory basis (disclosed policy) · Kiel primary · Stopping Fraudulent Payments Act text · DOJ Minnesota press release primary · DOL UI crackdown primary · CBO Grace-analysis total figure · GAO Grace Compendium summary figures.

---
*All research questions closed. The log now contains the complete evidence corpus for the writing phase: 17 passes.*


---

# PASS 7.9 — STATUS PINS UPDATED 2026-12-02 + Treasury TE volume primary (partial)

### FINDING 7.9.1 — Treasury Tax Expenditures FY2027 volume: primary retrieved [A]
- Volume pulled from home.treasury.gov (Office of Tax Analysis, dated 2025-12-16): estimates FY2025–2035; based on current law enacted as of 2025-07-31; Midsession Review FY2026 economic assumptions.
- **CRITICAL BOOK FACT: Treasury's own volume explicitly does NOT present a grand total** — "this document does not present a grand total for the estimated tax expenditures" because of interaction effects among provisions. The official shadow ledger declines to total itself; the $2.2T headline therefore comes from summing JCT's provision-level estimates (JCX-45-25), which JCT also does not total officially — book states both facts.
- Structural detail: Table 1 (by function), 2A/2B (corporate/individual split), Table 3 (ranking by 2026–2035 receipt effect), Table 4 (present-value for deferrals), two baselines (normal tax vs reference tax law).
- Method gems for ch. 14: present-value vs cash-basis for deferrals; deferral of unrealized capital gains NOT a tax expenditure under either baseline; the standard deduction and personal rates are baseline, not expenditures.
- Item tables (Table 1/3 totals) sit in the un-fetched portion — write-time pull; JCT $2.2T stands as headline with method note.

### FINDING 7.9.2 — Funding/status environment as of 2026-12-02 [A/B]
- CR (H.R. 6500, P.L. 119-103) expires **2026-12-11**; none of the 12 FY2027 appropriations enacted; Congress returned 2026-11-30; negotiators drafting CR to March/April 2027 (Politico via fedmanager); sticking points: Iran-war funding restrictions (Sanders/Van Hollen/Duckworth/Bennet), Trump's $350B supplemental Pentagon request via reconciliation; appropriators hope for minibus + CR hybrid.
- **Shutdown history 2025–26 (three lapses):** Oct 1–Nov 12, 2025 full shutdown **43 days — longest in U.S. history**; Feb 2026 4-day partial lapse; Feb 14–Apr 30, 2026 DHS-only lapse **76 days** — process-waste texture for ch. 31 (quantified shutdown costs: GAO 2019 report $3B permanent loss for 35-day 2018-19 lapse — PULL current GAO cost studies at write).
- **Midterms (2026-11-03): Democrats won both chambers** for the 120th Congress (CFR/statt assessments) — status-pin implications: H.R. 9725 (abolish CIGIE) dies unscheduled in the 119th; CIGIE chair/litigation dynamics shift; Audit-the-Pentagon penalty language has a friendlier floor in 2027. Recorded for status pins; no adopted theory.
- NDAA FY2027: House-passed (216-212, July 22) incl. Jackson amendment (29-27 committee) codifying DoW rename; **Senate Armed Services draft contains similar rename language; final NDAA "could be finalized this month"** (Just Security 2026-11-09; The Hill 2026-10-26: Pentagon pressing to keep it). NOT final as of dive date. Also: Biggs 0.5% audit-penalty amendment rides in the House NDAA.
- FY2026 budget frame: FY2026 request $892.6B → $961.6B w/ reconciliation; FY2027 request ~$1.5T national defense; $350B supplemental now sought.

### FINDING 7.9.3 — Status pins — refreshed values
| Pin | Value at 2026-12-02 |
|---|---|
| DoW codification | Pending NDAA conference; both committee drafts include it |
| Government funding | CR to 12/11; successor CR to ~Mar/Apr 2027 in negotiation |
| CIGIE (H.R. 9725) | Never reached floor; dies with 119th Congress |
| CIGIE litigation (PEER v. OMB) | Pending (last known: OMB MTD Feb 2026, Judge Xinis) — re-check at write |
| DoW component opinions (Navy WCF, DISA, DIA, NGA) | Expected Jan–Feb 2027 — post-dates the book's research cutoff; carry as scheduled event |
| SLFRF final P&E reports | Due 2027-04-30 — scheduled |
| FY2027 NDAA (audit penalty, rename) | Conference possible in lame duck |

## REMAINING OPEN ITEMS (unchanged document pulls only)
NY Fed SOMA footnote · SIGAR lifetime budget recompute · DOD FY2025 obligations method note · FAC universe · DOD 90-day statutory basis (disclosed policy) · Kiel primary · Stopping Fraudulent Payments Act text · DOJ Minnesota press release primary · DOL UI crackdown primary · CBO Grace-analysis total · GAO Grace Compendium figures · TE FY2027 Table 1/3 pull · GAO shutdown-cost updates.

---
*Status environment frozen at dive date. The corpus carries every date-sensitive pin with its value and its re-check instruction.*


---

# PASS 7.10 — KIEL PRIMARY · DOJ MINNESOTA PRIMARY · 2026 ENFORCEMENT WAVE (2026-12-02)

### FINDING 7.10.1 — Kiel Institute primary figures [A/B]
- **Kiel policy brief (Trebesch team, via inkstick 2026-10-30): US allocated €115.4B ($128.4B) bilateral aid Feb 2022–Aug 2026** — more than 3× Germany (€30.8B) and UK (€22.8B); military €64.6B (Release 31, Oct 7, 2026, 42 donors).
- Trajectory: **new US aid dropped 99% after 2024**; Germany became top annual donor from 2025 (€8.9B/yr avg).
- PURL mechanics: European donors procuring US weapons for Ukraine — >90% of PURL-supplied military aid from existing US stockpiles (Kiel via defence-industry.eu, B).
- Zelensky (Feb 2025): "$177 billion to be precise... we have received a little more than $75 billion" — the three-number problem in one sentence (claimed/appropriated/received).
- BOOK DATA-LITERACY SET (ch. 25/34): appropriated $174.2B (Congress) · made available $196.4B (SIG) · allocated $128.4B (Kiel, bilateral only) · received ~$75-90B (Zelensky/Ukraine Oversight) — four defensible numbers, four definitions; print all four with labels.

### FINDING 7.10.2 — Minnesota Health Care Fraud Takedown: primary DOJ record [S]
- justice.gov/opa press release (2026-05-21, via HHS OIG mirror + JD Supra/KS law confirmations): **15 defendants, >$90M intended loss, seven state-managed programs:**
  - EIDBI autism (Smart Therapy Center LLC + Star Autism Center LLC): **$46.6M billed / ~$21.2M paid** — largest Medicaid autism fraud case ever charged; named: Shamso Ahmed Hassan (55), Hanaan Mursal Yusuf (25); allegations: kickbacks to parents, diagnoses regardless of necessity, ABA services never rendered; precursor: CEO Asha Farhan Hassan pleaded guilty Dec 2025 (overbilling, unqualified providers, kickbacks).
  - Individualized Home Supports: $22M — Healey + Larsen-Guthmiller; 20+ residences, concealed ownership, luxury cars/jewelry.
  - Housing Stabilization Services: $15.7M — 8 defendants; program SHUT 2025-10-31.
  - Integrated Community Supports: $1.4M — first-ever ICS prosecution; beneficiary found deceased one day after billed-for services.
  - Child care: $425k state + $4.6M federal CCAP.
- Accompanied by: 15 new Health Care Fraud Section trial attorneys; Midwest Strike Force expansion to Minnesota (DOJ, S).
- CONTEXT NUMBERS (documented, framed neutrally): CMS deferred/withheld MN Medicaid funds (~$350M deferral + ~$2B annual withholding dispute; state sued; state cites 2% payment error vs 6% national); House Oversight staff report "The Cost of Doing Nothing" (205 pp, 2026-06-08) headline ~$9B prosecutor estimate (disputed under oath); outside advocacy tracker $610M — THE three-figure literacy lesson in one state.

### FINDING 7.10.3 — The 2026 enforcement wave (bookends for ch. 26/27) [S/A]
- White House Fraud.gov timeline (S): May 13 — audits of all 50 state MFCUs launched; $60M fraudulent student-loan applications blocked in first month of enhanced screening; May 20 — Minneapolis daycare owner (Nick Shirley video) charged; June 4 — Ohio $30M Medicaid scheme (14 luxury vehicles seized) + $1.4M COVID scheme + $15M elder-dating fraud + suspension of dozens of home-health providers + 6-month Ohio home-health/hospice moratorium.
- **2026 National Health Care Fraud Takedown (June 2026): 455 defendants, $6.5B+ alleged** (justice.gov case summaries; KSTP).
- **National Fraud Detection Center launched 2026** (White House Task Force to Eliminate Fraud; CAGW corroboration, C-grade flag).
- **SBA referred 562,000 fraudulent or delinquent pandemic-era loans totaling $22B for aggressive collection (2026-04-24)** (Rep. Carter briefing citing SBA, B — pull SBA primary).
- govinfo hearing "Exposing Fraud in America" (CHRG-119shrg64381, 2026, S): quote texture — "A private insurer would have stopped payment immediately. The Federal Government kept writing the checks." Also: California hospice/healthcare companies stacked in one office complex, "marked by nothing more than a sheet of printer paper taped to a door."
- Nick Shirley texture: citizen journalist walked into empty autism centers billing millions — the citizen-audit proof-of-concept the book's Part IV operationalizes.

## REMAINING OPEN ITEMS (write-phase only)
NY Fed SOMA footnote · SIGAR lifetime budget recompute · DOD FY2025 obligations method note · FAC universe · DOD 90-day statutory basis (disclosed policy) · Treasury TE FY2027 Tables 1/3 · CBO Grace total figure · GAO Grace Compendium figures · GAO shutdown-cost updates · DOL UI crackdown primary · SBA 562k-loans primary.

---
*Corpus: 19 passes. Every chapter write-ready; remaining items are mechanical pulls.*


---

# PASS 7.11 — SHUTDOWN COST STACK · SBA ENFORCEMENT WAVE (2026-12-02)

### FINDING 7.11.1 — The 2025 record shutdown, costed [A/B]
- Duration: **2025-10-01 → 2025-11-12 (43 days — longest in U.S. history)**; ended by CR funding USDA/VA through FY2026 and all else at FY2025 levels through 2026-01-30; RIFs during lapse rescinded; backpay within days.
- CBO stack: **$400M/day** furlough compensation (up to 750,000/day); permanent economic loss **$7–14B** (never recovered); **$54B** federal spending delayed; **$16B** compensation withheld; Q4-2025 GDP ~1.5 pp annualized lower (6-week scenario).
- OPM (Kupor): ≈$5B backpay for ~400,000 furloughed ("shutdown theatrics"). White House estimate: $15B/week.
- Baseline comparison (2018-19, 35 days): $3B permanent loss; $18B delayed; $6B withheld (CBO).
- Process damage texture: GAO FY2026 bid-protest docket fell (1,587 filed; sustain rate 10% — lowest since reporting began FY2001; effectiveness ~50% maintained) — shutdown depressed Q1 filings (GAO Bid Protest Annual Report, 2026-11-23, A).
- Legal texture (documented): GEFTA 2019 (P.L. 116-1) guarantees backpay; OMB circulated memo arguing backpay not guaranteed — disputed by lawmakers and unions; included in reopening bill anyway. Non-Essential Workers Transparency Act (Franklin House / Ernst Senate, Nov 2025) would require per-shutdown public reports — ADD to Part VI agenda.
- Follow-on lapses: Feb 2026 4-day partial; Feb 14–Apr 30, 2026 DHS-only 76 days.
- BOOK PLACE: ch. 31 (Legal But Wrong — self-inflicted waste) with the full CBO stack and the "paying people not to work, then paying catchup" double-pay mechanic.

### FINDING 7.11.2 — SBA: from charge-off failure to collection surge [A]
- **SBA OIG Report 25-23 (Aug 2025, oversight.gov primary):** SBA charged off **369,588 COVID EIDLs totaling >$47B — 98% of original loan amounts**; failed to perfect security interests, skipped site visits, under-reported to credit bureaus, never referred to DOJ; recovered **<1%** of charged-off balances in its own liquidation. OIG recommended a DOJ-referral standard; **SBA rejected it** ("Treasury referrals more effective").
- **GAO-25-107267 (Feb 2025):** SBA paid **$145.2M** to potentially ineligible applicants matching Do Not Pay records (death, debarment, child support) — flags never resolved before disbursement; OIG found no flags in SBA systems at all.
- **April 24, 2026 referral (SBA press release, S):** **562,000 suspected-fraudulent loans / $22.2B** to Treasury (largest referral on record) + borrower list to DOJ; loans flagged under prior administration but never referred — SBA characterized as "de facto amnesty" (administration framing — document attribution); <1,000 of the 560k+ borrowers had ever been investigated by the OIG.
- Context totals: **$1.2T in PPP + COVID-EIDL approved 2020–21; ≥$200B estimated fraudulent (SBA OIG)** — Vance Day One Task Force memo cites >1,000,000 suspicious PPP loans.
- **Operation NO DOZE (2026-09-14):** 500 prosecutors nationwide; summer surge: 160+ criminal defendants / ~$245M intended loss; demand letters from 8,000 (KS/MO) with 30-day window; Administrative False Claims Act exposure (double damages + penalties); 870,000 borrower suspensions tied to $39B suspected fraud (Sept); 111,620 California borrowers ($8.6B) suspended Feb 2026; 27,400 Ohio (June 2026).
- Collection mechanics texture: Treasury cross-servicing adds 28–30% fee; TOP offsets incl. tax refunds and Social Security; AWG 15% of wages without court order; CAIVRS/SAM debarment.
- CRS R47509 (updated 2026-05-28, A): documents the referral and resulting constituent/congressional attention; SBA servicing waiver expired 2026-03-31.
- BOOK PLACE: ch. 26 (Pandemic) closing arc — the same agency that failed to collect now pursuing collections at scale; the $47B charge-off record and the $22.2B referral are two ends of one pipeline; balance: good-faith borrowers squeezed by demand letters is a documented concern (counsel advisories) — include.

## REMAINING OPEN ITEMS (write-phase only — unchanged small set)
NY Fed SOMA footnote · SIGAR lifetime budget recompute · DOD FY2025 obligations method note · FAC universe · DOD 90-day statutory basis (disclosed policy) · Treasury TE FY2027 Tables 1/3 · CBO Grace total · GAO Grace Compendium · DOL UI primary.

---
*Corpus: 20 passes. The evidence base is now deep enough to write every chapter with A-grade anchors and named sources.*


---

# PASS 7.12 — SOMA PRIMARY · SINGLE-AUDIT UNIVERSE PRIMARY (2026-12-02)

### FINDING 7.12.1 — SOMA unrealized losses: primary closed [A]
- **NY Fed Annual Report on Open Market Operations (omo2025-pdf, newyorkfed.org, S): unrealized loss on SOMA securities portfolio at end-2025 = $844.2B** (down from $1.06T end-2024). Published as part of the annual SOMA/OMO report — the "footnote" located.
- Fed's own framing (quoted): "unrealized gains and losses have no effect on net income or remittances to the Treasury or on the ability of the Federal Reserve to conduct monetary policy" (Reuters 2026-04-13 quoting the report).
- Corroborating ledger: Fed operating loss 2025 = $19.6B (third straight red year: $114.3B 2023, $77.5B 2024, $19.6B 2025); SOMA portfolio declined >$2T from mid-2022 peak through runoff end (2025-12-01); reserve-management purchases began Dec 2025.
- BOOK FRAMING (ch. 15): three Fed ledgers run outside the CFS disclaimer loop — operating losses (deferred asset ~$231B), unrealized portfolio losses ($844B), and remittance suspension — each disclosed by the Fed itself, none examinable by GAO inside the monetary-policy core (§714 pulled at 7.1.1).

### FINDING 7.12.2 — Single-audit universe: primary closed [A]
- **GAO single-audits page (gao.gov, S): federal government distributes ~$1T annually in federal awards** (states, localities, tribes, universities, nonprofits); recipients spending ≥$1M/yr must undergo single audit; results to the Federal Audit Clearinghouse (public).
- **GAO-24-106207/HSDL capture: FY2023 — $1.1T in awards distributed; ~40,000 single audits submitted.**
- GAO-24-106173 findings (A): **FAC cannot identify recipients who should have submitted but did not**; **OMB has not designated any entity to conduct a government-wide single-audit quality review since 2007** — two standing holes in the pass-through audit net (both pre-dating COVID).
- Statutory frame: Single Audit Act of 1984 (P.L. 98-502), amended 1996 (P.L. 104-156); OMB designates the searchable public clearinghouse (CRS IF12965, A); threshold now $1M (2 CFR 200.501, raised from $750k for FYs beginning 10/1/2024 — 6.1.2).
- GAO single-audits page texture (truncated item): "Recent single audits found 162 ..." — PULL the full sentence at write (likely material-weakness count; do not paraphrase unverified).
- **REPO TOOL (ch. 23): FAC data is programmatically accessible** — FAC MCP server + api.data.gov umbrella key (free registration; 1,000 req/hr; DEMO_KEY for smoke tests); apify scraper confirms official FAC API free/no-auth for search. Logged for Part IV Run-It-Yourself.

## REMAINING OPEN ITEMS (final list — research tapped for available tools)
SIGAR lifetime budget recompute · DOD FY2025 obligations method note · DOD 90-day statutory basis (document as disclosed policy) · Treasury TE FY2027 Tables 1/3 (JCT $2.2T headline stands) · CBO Grace total · GAO Grace Compendium · DOL UI crackdown primary · GAO single-audit "162" sentence.

---
*Corpus: 21 passes. Everything answerable through public web research is now in the log.*


---

# PASS 7.13 — SIGAR BUDGET + ROI MATH + CLOSURE TEXTURE (2026-12-02)

### FINDING 7.13.1 — SIGAR budget anchors [A]
- FY2021: **$54.9M** (Consolidated Appropriations Act 2021, H.R. 133, signed 2020-12-27; State OIG appropriation line, BILLS-116s2583rs govinfo S-grade). SIGAR quarterly (April 2021): "This Act provides $54.9 million to support SIGAR's oversight activities."
- Later-year budgets stable at ~$50–55M class; early years smaller (FY2009 $7.2M at creation).
- LIFETIME SUM (write-time arithmetic): ≈18 years × ~$45M avg ≈ **$800M class** — compute precisely from appropriations tables at write.
- ROI MATH (for ch. 25 close): $4.6B documented savings ÷ ~$800M lifetime budget ≈ **5–6x direct savings**; PLUS 1,327 WFA documentations, 171 convictions, 582 debarments, ~$38.6B-left-behind documentation, and (Aloise) "the deterrent effect of SIGAR was huge." The only office in the book with a positive, documented ledger — the model case for Part VI.

### FINDING 7.13.2 — SIGAR closure texture [A/S]
- Nov 2024: Sopko formally recommended closing SIGAR by 2025-09-30; reconstruction pipeline had fallen **82%** ($6.68B June 2021 → ~$1.21B projected Sept 2024): "SIGAR cannot and will not cease operations without authorization from Congress" (amu.tv transcription of budget letter, B — pull primary).
- FY2025 NDAA mandated the final forensic audit; SIGAR ceased 2026-01-31; MWI "SIGAR Project" preserves the final report + oral history archive (mwi.westpoint.edu, A-host). [TYPO FLAG: MWI summary says "$144.7 million" — the report says $144.7 BILLION; do not propagate.]
- Post-withdrawal money texture (SIGAR 62nd QR, 2024-01-30, S): $11.21B appropriated/made available since Aug 2021 ($2.63B assistance; $3.5B Afghan Fund; $5.08B DoD evacuee costs).
- SIGAR 24-22 (May 2024, S via reliefweb): **≥$10.9M in U.S. funds reached the Taliban-controlled government** as taxes/fees/duties on implementing partners (2021–2022 scope); State/USAID could not even document what partners paid ($2.18M reported vs. unknown full scope).
- Audit-granularity example (SIGAR July 2021 QR, S): 7 financial audits, **$739,105** in questioned costs from internal-control deficiencies — the texture of "no amount too small to audit."

## REMAINING OPEN ITEMS (write-phase document pulls only)
DOD FY2025 obligations method note · DOD 90-day statutory basis (disclosed policy) · Treasury TE FY2027 Tables 1/3 (JCT $2.2T headline stands) · CBO Grace total figure · GAO Grace Compendium figures · DOL UI crackdown primary · GAO single-audit "162" sentence (page 404'd this pass — retry at write) · SIGAR lifetime budget precise sum.

---
*Corpus: 22 passes. Tapped out on web-researchable questions; remaining items require direct document retrieval during the writing phase.*


---

# PASS 7.14 — DOL UI PRIMARY · DoD FY2025 OBLIGATIONS RECONCILED · Hegseth cuts documented (2026-12-02)

### FINDING 7.14.1 — UI fraud: the official current record [A]
- **Official estimate settled: "more than $135 billion in unemployment benefits were stolen during the COVID-19 pandemic"** — Deputy Secretary Sonderling to senators (2026-07-16; consistent with GAO's 2023 $100–135B range upper bound and DOL OIG's $46.9B high-risk-area floor — the three-tier estimate structure: $46.9B documented high-risk areas / $100–135B GAO range / $135B+ current official statement).
- **DOL OIG Alert Memorandum 19-26-004-03-315 (2026-09-17, oig.dol.gov primary):** Fictitious Employer Schemes — since Jan 2024, schemes involving >$60.5M stolen UI funds investigated; 29 of 44 surveyed states (66%) report rising frequency AND sophistication; **AI-driven bots filing fraudulent claims at scale**; states paid $128M on claims tied to EINs reported fictitious; **$4.6M paid AFTER the EIN was already on the Fictitious Employer Repository** — a live control gap; $5.24M quantified put-to-better-use; Operation Cordele Partial (Georgia; among largest domestic UI fraud investigations in DOL history).
- Defensive machinery documented: UI Integrity Data Hub; Employer Data Module (Sept 2024 pilot; 29 states by Mar 2026); Fictitious Employer Repository (33 states by May 2026); Treasury DNP data integrated late 2025; ETA model National UI standards (2026-07-06); UI Strike Teams (FY2026); ETA agreed with all three OIG recommendations.
- **Recovery milestone (2026-06-17): $512,138,478 recovered from fraudulent CARES-era UI claims, returned to Treasury — second nine-figure recovery from a single state; that state's clawbacks now >$1B** (DOL news release via metaintro transcription, B — pull dol.gov primary).
- Identity-verification: ID.me used by 20+ states — false-positive friction documented as the cost side (balance).
- BOOK PLACE: ch. 20 (adversarial AI — bots vs. data hubs, both documented) + ch. 26 (pandemic fraud aftermath).

### FINDING 7.14.2 — DoD FY2025 contract obligations: RECONCILED [A]
- **GAO primary (files.gao.gov contracting snapshot, data as of April 2026):** FY2025 federal contract obligations **$793B** (+$17.8B real over FY2024); **OTA spending FY2025 $18.2B** (now tracked as its own line in GAO's snapshot).
- **Bloomberg Government (year-end FPDS analysis): DoD unclassified contract obligations FY2025 = $521B — a record** (+9.3%); DoD = 64.5% of all agency procurement; data published early Jan 2026 after the **90-day national-security reporting delay** (market corroboration of the disclosed policy).
- FPDS/USAspending rendering (awardedtenders): DoD obligations $414.4B (FY2022) → $456.8B (FY2023) → $445.9B (FY2024) → **$491.6B (FY2025; 4.05M awards)**; FY2022–Apr 2026 cumulative $1.92T / 16.6M awards.
- METHOD NOTE (ch. 29 box): $445.9B (CRS FY2024) vs $491.6B (FPDS FY2025) vs $521B (Bloomberg FY2025) vs $553B (GovTribe net-of-deobligations) — four numbers, four methods; book states ONE method (FPDS obligations, USAspending-verifiable) and footnotes the rest.
- **Non-competition flag (verify before print): 47.9% of Pentagon FY2025 contract dollars ($252.3B of $527B) went out without competition** (Washington Inquisitor USAspending analysis, NA-grade; recompute via USAspending API at write — if confirmed, a ch. 31 centerpiece).
- Biggest single awards (FPDS, NA-rendered but consistent w/ official): Humana TRICARE $26.3B; Lockheed F-35 (Navy) $25.7B + $24.5B; Electric Boat submarines $20.5B + $17.7B; Pfizer $12.5B; HealthNet $12.1B; Boeing $11.7B.
- openspending.us slice: DOD contracts+grants+direct FY2025 = $501B — consistent envelope.

### FINDING 7.14.3 — DoD's own DOGE-effort cuts: documented [S]
- Hegseth memo (2025-04-10, war.gov release): **$5.1B contract cuts** — $1.8B DHA consulting; $1.4B enterprise-cloud IT (software reseller); $500M Navy business-process consulting ("$500 an hour business process consultant"); $500M DARPA IT help desk (duplicative of DISA); 11 DEI/climate/COVID-response contracts; $500M+ university funding pause (two universities; prior $70M at three others). Prior tranche $580M (2025-03-20). "Nearly $6B in six weeks."
- BALANCE USE: documented DoD cuts exist alongside GAO's Wall-of-Receipts findings — both true; the book prints both (fraud-language rule discipline: these are documented cancellations, not GAO-verified savings).

### FINDING 7.14.4 — CBO FYDP context (ch. 28/34) [A]
- 2025 FYDP: DoD $850B request; CBO historical-cost-growth alternative = **+$154B (2025–29) and +$677B (2025–39)**; procurement FY2025–29 avg 9% above the 2001–2024 war-inclusive average; Sentinel milcon ~$5B/5yrs; AF classified pass-through >$35B/yr (grows to ~$40B/yr through 2039 — black-budget texture, CBO-documented).

## REMAINING OPEN ITEMS (final — all mechanical)
SIGAR lifetime budget precise sum · DOD 90-day statutory basis (disclosed policy — documented in 7.14.2 via Bloomberg corroboration) · Treasury TE FY2027 Tables 1/3 (JCT $2.2T stands) · CBO Grace total · GAO Grace Compendium · GAO single-audit "162" sentence · Kiel primary pull · SBA 562k primary · Stopping Fraudulent Payments Act text · DOL $512M primary · War Data Platform DoD primary release · Noncompetition 47.9% USAspending recompute.

---
*Corpus: 23 passes. Research tapped; remaining items are single-document pulls queued with exact locations.*


---

# PASS 7.15 — FINAL PIN CLOSURES: DOL primary · SBA primary · Kiel primary (2026-12-02)

### FINDING 7.15.1 — DOL UI recovery: primary closed [A]
- **DOL OIG press release (OIG-Press-Release-061626.htm, 2026-06-16, oig.dol.gov):** "$512M in Fraudulent Unemployment [Claims Returned]... Maryland brings total fraudulent CARES Act funds returned to over $1 billion." **DOL news release (dol.gov eta20260617-0, 2026-06-17):** recovery of **$512,138,478** — second major recovery from Maryland.
- STATE = Maryland (now named). NJ item (2026-06-10 release): 53,000 fraudulent UI accounts / >$9M identified via OIG-led review of ~220,000 suspicious accounts; strike team deployed 2026-04-13; release carries explicit political framing ("Citing Governor Sherrill's negligence," D'Esposito quote) — ATTRIBUTION documented; no adopted theory.
- **DOL FY2025 CBJ integrity proposals (DOL OIG oversight page, S):** package projected >$3B/10yr savings: NDNH cross-match; incarceration-data cross-match; state disclosure to OIG; 5% recovery-retention for states; penalty/interest dedicated to UI administration; express authority to collect/store claimant data — READY-MADE Part VI agenda items with department sponsorship.

### FINDING 7.15.2 — SBA enforcement record: primary closed [S/A]
- **legacy.sba.gov (2026-04-24, official):** 562,000 suspected-fraud PPP/EIDL loans / **$22.2B** referred to Treasury (largest referral on record); borrower list transmitted to DOJ; **<1,000 of the 560k+ borrowers had ever faced OIG investigation**; **$1.2T approved 2020–21; ≥$200B estimated fraudulent (SBA OIG)**; Loeffler "de facto amnesty scheme" framing (attribution documented).
- **2026-09-14 (Operation NO DOZE):** 500 prosecutors; summer surge 160+ defendants / ~$245M intended loss; demand letters from 8,000 borrowers (KS/MO) with 30-day window; Administrative FCA exposure (31 U.S.C. §3801, double damages + penalties); 870,000 borrower suspensions tied to $39B; incl. prior actions **≈1,000,000 borrowers / ~$49B suspended** from SBA programs.
- **2026-09-23 (official):** SBA referral led IRS to open investigation of tax liabilities tied to **potentially $100B in COVID loan fraud** (distinct from the $22.2B Treasury referral — the two pipelines named and separated).
- Collection mechanics (documented): cross-servicing referral at 180 days delinquent (Treasury's two-year SBA exemption expired 2026-03-31); 28–30% recurring cross-servicing fee; TOP offset at 120 days (tax refunds, federal salaries, Social Security); AWG 15% wages no court order; CAIVRS/SAM exclusion.
- BALANCE (documented): Program Integrity critique — "a referral for collection isn't a recovery"; legitimate-borrower friction (autopay sunsets, silent delinquency) documented by borrower counsel; good-faith defense guidance published by multiple law firms. Both halves in the book.
- Practitioner counts (flag C): 1.3M+ COVID EIDLs in default/liquidation/charge-off; $692M duplicate PPP payments (Fox sidebar — pull SBA primary if used).

### FINDING 7.15.3 — Kiel primary closed [A]
- Kiel Ukraine Support Tracker page retrieved: 41 donors tracked since 2022-01-24; methodology documented (market-price estimation for in-kind; "in cases of doubt, the higher available value" rule); dataset + methodology paper + contact (ukrainetracker@ifw-kiel.de). US allocation €115.4B/$128.4B (policy brief, 2026-10-30) stands on primary host. Energy support EUR 1B winter 2025/26 noted.

## FINAL OPEN ITEMS (write-phase pulls only — no research questions remain)
CBO Grace-analysis total figure · GAO Grace Compendium totals · GAO single-audits "162" sentence · Treasury TE FY2027 Tables 1/3 (JCT $2.2T stands) · SIGAR lifetime budget precise sum · DOD 90-day statutory basis (disclosed policy, corroborated) · Noncompetition 47.9% USAspending recompute · War Data Platform DoD primary release.

---
*Corpus: 24 passes. Research tapped out — every remaining item is a single-document retrieval queued with location.*


---

# PASS 8.1 — REVIEW-PASS CLOSURES: Grace CBO primary · TANF single-audit primary (2026-12-02)

### FINDING 8.1.1 — Grace Commission: CBO primary numbers CLOSED [A/S]
- **CBO, "Analysis of the Grace Commission's Major Proposals for Cost Control" (1984-02-28, cbo.gov/84doc08b.pdf, S):** three-year (FY1985–87) deficit reduction for all estimable proposals = **$97.9B** ($79.4B unified-budget + $23.4B off-budget) vs. Grace's $298.4B planning estimate for the same proposals — **33% of claim**; 90 proposal-sets reviewed (~90% of claimed savings); 67 estimable; 122 individual recommendations unestimable ("too vague, or necessary data were not available"); management improvements: CBO $21.5B vs. Grace $73.4B; defense (112 recommendations, Grace $94B net): CBO-estimable $9.2B vs. Grace $35.7B; Grace's own "minimal-resistance" quick-win subset (44 issue areas, $59B claimed): CBO $36.2B on the 15 estimable issues — the one subset where CBO exceeded Grace's figures.
- **GAO Compendium (1984, gao.gov/assets/123530.pdf):** of 90 proposal-sets, GAO endorsed 45 on conceptual merit (Grace-valued $128B; CBO-estimable portion $17B); GAO had previously made similar/related recommendations in 150 of 242 meritorious cases.
- USDA reality check (Senate Budget hearing, HRG98-744): of 58 Grace recs, 27 rejected outright by Jan 20, 1984; expected realized savings "order of magnitude $300–400M" — 2–3% of projection.
- Follow-through machinery: Deficit Reduction Act of 1984 §2903 (annual presidential status reports with the budget — the 1986 report survives at the Reagan Library); FY1985 budget resolution assumed $2B 1985–87 administrative savings with sense-of-Congress language.
- Long-run claims documented: PPSSCC projected $10.5T savings 1984–2000 (~$619B/yr by 2000; $1.9T/yr claimed in some framings) vs. debt actuals ($5.6T in 2000) — print the projection-vs-outcome pair as the book's standing caution about savings claims.
- CAGW counterclaim ($100B+ saved via executive orders; Grace itself projected only 27% implementable unilaterally, 73% needing Congress) — both halves printed.

### FINDING 8.1.2 — Single-audit finding-persistence: devastating primary pair [A]
- **GAO-24-106173 (2024-04, S):** of $6.97T in direct federal-award expenditures 2017–2021, **$1.17T was linked to single-audit findings that were BOTH severe (modified opinion/material weakness) AND persistent (multi-year repeat)** — 3,314 findings = 7.5% of 44,104 total; 7,071 persistent findings overall linked to $2.16T. FAC data-quality defects also documented (negative expenditures on 1,465 CFDA totals; under-threshold entries; merge gaps).
- **GAO-25-107291 (2025-04, S):** TANF single audits — 37 states, 162 findings; 56 material weaknesses; 105 repeated ≥1 year; 37 repeated ≥2 years; **3 unresolved >a decade (one 15 years, one 13 years, same state)**; 36 findings involved questioned costs (max $1.3M); **HHS late on ALL 11 documented penalties FY2016–23 ($10.4M)** and provided no documentation for decisions not to penalize.
- BOOK PLACE: ch. 16/27 — the pass-through audit net exists, fires constantly, and nobody closes the loop; $1.17T-with-severe-persistent-findings is the single most quotable number in Part III.

## OPEN ITEMS — FINAL WRITE-PHASE SHEET (all research questions now closed)
SIGAR lifetime budget precise sum · DOD FY2025 obligations method box (three renderings logged; one method to be fixed at write) · DOD 90-day statutory basis (disclosed policy, corroborated) · Treasury TE FY2027 Tables 1/3 (JCT $2.2T headline stands) · War Data Platform DoD primary release (DVIDS/DefenseScoop stand) · SBA/DOL/DOJ/Kiel/Stopping-Fraudulent-Payments primary releases (URLs logged) · MTS Table 9 FY2026 primary verify · noncompetition 47.9% USAspending recompute.

---
*Review pass complete: outline v2 recorded, protocol verified, 37/37 chapters write-ready.*


---

# PASS 9.1–9.4 — GAP-CLOSURE SWEEP: the five business journals (2026-12-02)

### FINDING 9.1.1 — The Credit Ledger (money out that might come back) [A]
- **CBO pub 60682 (Aug 2024):** 129 federal credit programs; FY2025 new credit assistance **$1.9T** ($228B direct loans + $1.6T loan guarantees); 86% from mortgage guarantees (FHA/VA/RHS) + student loans; GSE guarantees (Fannie/Freddie) $987B. **FCRA lifetime cost: +$2.4B; fair-value basis: −$65.2B** — the accounting convention itself manufactures a $68B swing (the hidden subsidy documented).
- FCRA mechanics (primary): subsidy = PV(disbursements) − PV(receipts) at Treasury rates; negative subsidy booked as "profit"; program/financing/liquidating account structure.
- **Student loans:** portfolio **$1.67T (June 2025; 42.3M recipients)** → $1.724T by FY2026 Q2; 5.3M borrowers/$117B in default; SAVE forbearance $354.3B/6.52M; newly defaulted 3.6M (2025Q4–2026Q1); **Treasury–ED partnership (March 19, 2026): Treasury takes over defaulted collections** — the IRS's bank becomes the student-loan collector; >$100B/yr disbursed; grew from $516B/28.3M (2008).
- CRS IF10158 (A): portfolio trajectory + structure logged.

### FINDING 9.1.2 — The Insurance Ledger (contingent liabilities that became real) [A/S]
- **PBGC (FY2025 AFR):** surplus $64.9B ($62.2B single + $2.6B multi) — but built on **SFA: ARPA appropriated rescue; 209 applications/$75.7B requested, 174 approved/$74.1B; FY2025 Treasury transfers $6.175B** to rescue 48 multiemployer plans; pre-ARPA multi insolvency projected 2026; single-employer paid $6.4B to 926k retirees; 33rd consecutive clean audit (the contrast chapter: PBGC passes audits; DoD fails).
- **NFIP:** lifetime Treasury borrowing >$45B; debt $22.5B (Feb 2025); **$16B forgiven Oct 2017 (first-ever forgiveness)**; ~$1.7M/day interest at 3.02%; $30.425B cap with $7.9B authority left; premiums ~$4.3B/yr vs. costs $5.8B; GAO high-risk: debt keeps growing; 1% of properties = 30% of payouts; 25+ short-term reauthorizations since 2017.
- FDIC: FY2025 outlays −$31B (recovery); crop insurance ~$10B+/yr subsidies (pin: pull RMA numbers at write if used).

### FINDING 9.1.3 — Government corporations (the business inside the business) [A/S]
- **USPS FY2025:** revenue $80.5–81.4B; **net loss $8.978B; controllable loss $2.725B; accumulated deficit since 1971 reorganization: $57.7B; net deficiency $41.6B**; $15B Treasury debt line untouched since 2020; capital contributions $16.1B; GAO high-risk since 2009 (net losses ~$109B FY2007–24); **~70% of FY2025 accounting losses = congressionally-mandated CSRS ($3.1B) + FERS ($2.2B) amortization + workers-comp ($1.0B)** — a congressionally-manufactured deficit (both halves printed); CSRS amortization runs to 2043. FY2026: net loss $6.512B, revenue $82.9B.
- Postal Inspection: 460 mail-fraud cases resolved; >$14B estimated losses under investigation.

### FINDING 9.2.1 — The Payroll Ledger [A/S]
- **CBO 60235:** FY2022 civilian compensation **$271B** (2.3M employees); benefits $31/hr vs $22 private (+43%); benefits = 40% of comp; total comp premium narrowed 17%→5% (2011-15→2022) — both framing halves documented (AEI/Cato vs AFGE/EPIC).
- PGPF: all personnel incl. military $666B = 10% of spending; executive-branch civilians $383B.
- **GAO-26-108477 (Sept 2026): paid administrative leave FY2025 = $12.67B / 30M workdays / 115,532 FTE-equivalents** (DoD $4.36B; Treasury $1.89B; DHS $1.06B); usage +435% driven by deferred-resignation program; ffeba: $4.5B to ~137,000 participants paid not to work — THE documented paid-not-working ledger.
- EPIC: 2.4M FTE end-FY2024; avg salary $106k; 68% at DoD/VA/DHS/DOJ.

### FINDING 9.3.1 — Receipts through the tax window [A/S]
- **Refunds (IRS Data Book): FY2025 individual refunds 116.9M / $516.4B** (incl. refundable credits: 14.0M CTC + 22.2M EITC); 2025 filing season $328.9B; **FY2026 filing season through Oct 16, 2026: 110.8M refunds / $372.9B (+19.7% — record; prior high $365.5B)**; OBBBA mechanics: $129B 2025 individual cuts; withholding not adjusted → JCT's $91B refund surge; senior deduction 31M claims; overtime 28M; tips 7M.
- Gross individual collections before refunds $2.9T; corporate $486.4B; customs duties $210.3B FY2025 (+275.3% per Financial Report — tariff regime).
- BOOK BRIDGE: refundable credits are the shadow ledger's overlap with actual outlays — money out through the tax window.

### FINDING 9.3.2 — Forfeiture ledger (money in from enforcement) [A/S]
- **DOJ Assets Forfeiture Fund:** FY2025 receipts $2,287M (FY2023 $3,339M; 10-yr avg ~$2B); net position $3.76B; FY2024 $2,422M.
- **Treasury Forfeiture Fund: FY2025 gross revenue $3.267B (record; FY2024 $2.263B; FY2023 $1.619B)**; net position $4.68B; investments $6.24B; congressional rescissions skimmed the funds ($400M P.L. 119-4 FY2025; $647.5M P.L. 118-47 FY2024; $150M P.L. 117-328 FY2023); victim restitution $532M FY2025; equitable sharing to state/local ~$640M.
- IJ Policing for Profit (C-grade watchdog, flagged): ≥$57.4B federal forfeiture revenue 2000–2023; DOJ equitable sharing $4.7B to states 2000–2013.

### FINDING 9.4.1 — The Rusting Estate (fixed-assets ledger) [A/S]
- **GAO: 277,000 buildings; O&M >$10.3B/yr (FY2023); DoD+civilian deferred maintenance $171B (2017) → $370B (2024); building condition added to High-Risk List 2025; property management high-risk 22+ years.**
- **PBRB (FASTA board, March 2026 interim report): GSA portfolio = 1,958 buildings / 280M GSF / FRV $160B; true DM&R ≈ $50B** (2× GSA's highest estimate; independent samples exceeded GSA figures 150–250%); GSA gets $620M/yr = 0.375% FRV vs. 2–4% industry; escalation 27%/yr → $546B in 10 years; **occupancy as low as 12% (DC sample); portfolio must shrink ~80%**; courthouse crisis ($8.3B judiciary repairs; Dirksen courtroom closed 18 months after pipe failure); GSA HQ 40% uninhabitable; DOGE lease push (~1,000 sought, ~⅓ terminated); GSA dispositions since 2015: >1,000 properties, $2B+ returned; PBRB recommendations generated $846M.
- USE IT Act (Jan 2025) occupancy data: $16M to collect; 20 of 23 agencies badge-based; March report omits 20M GSF vacant GSA space (GAO-27-108503); Commerce: 59% of 351 locations underutilized, $220M/yr on underused space (GAO-27-108813).

### FINDING 9.4.2 — The IT ledger [A/S]
- **FY2025 federal IT: $102.31B ($75.1B civilian per budget); ~$83B (79–80%) for operations & maintenance of existing systems** (GAO-25-107795; IT Dashboard).
- **GAO's 11 most critical legacy systems (2025):** ages 23–60 — DoD 60 yrs; IRS batch system **since 1965 (59 yrs; $331.8M/yr; modernization est. $549M–$1.25B)**; second IRS system 1973 (51 yrs); HHS/IHS 1969 (55 yrs; $4–5.9B modernization to 2035); DHS biometrics 1994 ($156M/yr; $630M modernization); FAA 1993; EPA 1973; Treasury runs COBOL/Assembly.
- Of 2019's 10 most critical: only 3 modernized by Feb 2025; 8 of 11 lack complete plans; OMB never required legacy tagging; GAO asked Congress to mandate modernization plans (no action as of Feb 2026).
- Education: $1.3B spent maintaining legacy; Next Gen delays cost $26.5M+; TMF: $1B appropriated (2021), 69 projects, **minimal realized savings ($14.8M of $756M anticipated, Dec 2023)**.
- Legacy maintenance ~$19.2B/yr (secondary); IT high-risk since 2015; Chamber: 9,858 federal forms, 106B processed/yr, $117B public time tax, $38.7B agency cost.

### FINDING 9.4.3 — The Trust-Fund Mirror + the 50-shareholder view [A/S]
- **2026 Trustees Report: OASI $2,338.3B + DI $223.0B + HI $255.7B + SMI $168.4B = $2,985.4B (end-2025) ≈ $3T** in trust-fund reserves — all invested in special-issue non-marketable Treasuries (the intragovernmental holdings: $6.18T of $31.4T total debt, 2022).
- OASI depletion **Q4 2032** (one quarter earlier); OASDI combined Q3 2034; HI Q2 2033; Social Security cash deficit $229B in 2025 (16th straight year; $1.4T cumulative since 2010); 75-yr unfunded $29.3T (SS); government-wide PV gap for SS+Medicare $88.3T; **both Public Trustee seats vacant since July 2015**.
- Balance of payments (NY OSC FY2024 + Rockefeller FY2022): **10 states negative (NY −$12.4B; $0.97 per $1; national avg +$2,991/capita at $1.21)**; highest NM +$14,781/capita; net interest $879.9B not allocable by state; per capita federal taxes $14,008 vs spending $16,999; direct payments = 63% of expenditures.
- CBPP FY2024 frame: health insurance (Medicare+Medicaid+CHIP+ACA) = 24% of budget/$1.7T.

## ARCHITECTURE v3 — new chapters admitted (renumbering recorded)
- Part III gains ch. 13: **The Rusting Estate** — property ($370B backlog/$50B GSA true figure) + IT ($102B/80% O&M/1965 systems). [13 items → 14-18 shift]
- Part V gains ch. 28: **The Contingent Ledger** — credit programs ($1.9T/yr; FCRA vs fair-value), insurance backstops (PBGC SFA/NFIP), government corporations (USPS $57.7B). [28-34 shift +1]
- ch. 34 Other Side expands: tax window complete (gap $696B in; refunds $516.4B out; forfeitures; fees).
- ch. 35 Dollar's Journey expands: trust-fund mirror ($2.99T) + 50-shareholder balance of payments.
- ch. 32 Legal But Wrong gains: $12.67B administrative leave; workforce context.
- Part VI renumbers to ch. 37–39.


---

# PASS 9.5–9.8 — SUB-LEDGER CLOSURES (2026-12-02)

### FINDING 9.5.1 — Stimulus payments (EIP): the direct-payment ledger [A/S]
- **Three rounds, April 2020–March 2021, ~165M Americans: $931B (GAO-22-106044); PRAC dataset $814B; JCT $867B — three measures, three labels** (authorize/total/disbursed).
- TIGTA: **4.4M EIPs / ~$5.5B to potentially ineligible recipients incl. deceased**; voluntary-return notice recovered >$80M. GAO (Sept 2020): EIP improper rate ≈2%.
- Treasury state-by-state release (S): round 1 $271.4B; round 3 $389.9B / 163.5M payments (>85% to <$100k households; 84% of children covered by advance CTC).
- Census/FRB assessments: hardship and food-insufficiency reductions documented (balance — the payments worked as designed at scale).
- CARES Act CRF $150B (Treasury OIG dataset); ERA $28B+ with NO post-payment eligibility verification (CRS R47902).

### FINDING 9.5.2 — Provider Relief Fund: $178B, audited late [A/S]
- $178B appropriated; **$145.9B distributed** (HRSA, as of Oct 2024); ~$21B returned/retained-unspent class.
- **HHS OIG A-09-23-01006 (2026-10-29): $658M potential overpayments in Phase 3 alone** ($19.3B/64,048 providers); HRSA to seek repayment "pending available resources."
- Compliance series (all oig.hhs.gov, S): 17 of 25 hospitals noncompliant/maybe noncompliant with balance-billing ($637,035 improper billing in sample); 9 of 30 assisted-living facilities noncompliant ($1.56B sample); HHS PIIA audit (FY2023): TANF/Foster Care not reported; APTC partial rate; CHIP >10%; MA recovery-audit delays.
- First PRF criminal indictment Feb 2021; ARPA added $5M OIG oversight.

### FINDING 9.6.1 — Refundable credits: the outlay-through-tax window, itemized [A/S]
- **Treasury FY2025 IP audit (oversight.gov primary): $105.7B paid; $28.1B improper (26.5%):** EITC $64.7B/$21.1B (32.7%) · ACTC $33.4B/$4.5B (13.6%) · AOTC $5.0B/$1.5B (30.7%) · Net PTC $2.6B/$0.8B (31.6%).
- Controls: math-error authority trimmed $7.6B (2% of claims); exams <1% of claims; prerefund exams −70% (FY2023–25).
- EITC: JCT $67B total cost 2025 (24M recipients); error never below 23.4% since 2003; NTA: 94% of improper = "Inability to Authenticate Eligibility" (qualifying child 49.5%, self-employment income 26%, filing status 15%); CBPP/"not a fraud rate" documented; ten-year error cost $151B (2003–13).
- CBO 62105: refundable-credit outlays $115B (FY2025) → $105B (2026) → ~$103B/yr; SNAP $106B (FY2025) → $100B (2026) — OBBB effects quantified.
- OBBB (P.L. 119-21): CTC $2,200 permanent, SSN requirements; adoption credit partially refundable ($5,000); CDCTC enhanced; EITC pre-certification from 2028 (House-passed).

### FINDING 9.6.2 — Ginnie Mae: the guarantee that never defaults [S]
- FY2025 AFR: MBS portfolio **>$2.8T (end-FY2025); $2.86T Nov 2025; $2.99T July 2026**; FY2025 issuance $526.4B; FHA-backed $1.5T + VA-backed $1.0T; ~1.4M households; 43.9% first-time buyers; explicit full-faith-and-credit guarantee (only MBS with it).
- Contingent-ledger placement: the $2.99T is a contingent liability — the guarantee fee income is small, the tail risk is public.

### FINDING 9.7.1 — Royalties (money in from the ground) [A/S]
- **ONRR FY2025 disbursements: $14.61B** (DOI release, fifth-largest since 1982); onshore oil/gas $7.517B FY2025; onshore split: $3.51B states/local · $2.787B Reclamation Fund · $779M General Fund (CRS R46537); offshore (GOMESA) adds the balance.
- ONRR open-data GitHub (DOI-ONRR/nrrd) — repo tool logged.

### FINDING 9.7.2 — Spectrum (money in from the air) [A/S]
- 111 auctions since 1994 → **>$258B net to Treasury** (The Hill, 2022); CBO: >$50B net offsetting receipts since 1994 (44017 — subset); landmark auctions: C-band 2021 **$94B gross / $81.2B Treasury (largest ever)**; AWS-3 2015 $44.9B; 3.45GHz 2022 $22.5B; 700MHz 2008 $19.6B; Broadcast Incentive 2017 $19.8B ($7B Treasury); AWS-3 reauction 2026 $3.5B (repaid $3.08B rip-and-replace Treasury loan).
- FCC auction authority lapsed Sept 2022; restored via NDAA FY2025 Spectrum Act (Spectrum Auction Trust Fund; Sattelite/NG911 carve-outs documented).
- Framing contrast (flag C): licensed = revenue to Treasury; unlicensed (6 GHz Wi-Fi) = zero to Treasury — policy trade, not a finding.

### FINDING 9.8.1 — Disaster money (FEMA DRF) [S/A]
- DHS OIG-25-09 (Jan 2025): FEMA obligated **$267.7B (95.3%) of $281B** available FY2017–FY2023 ($261.8B major disasters; $5.9B base); monthly DRF reporting required since FY2015; INF restrictions delayed $9.5B in 55 days (2024); $20.261B temporary BA Oct 2024; $110B Dec 2024 supplemental (prior log).
- Disaster appropriations ~$500B last decade (Dodaro); GAO high-risk (disaster assistance added 2025).

### FINDING 9.8.2 — The research ledger [S/A]
- **Federal R&D FY2024: $199.3B budget authority (NCSES); 53% defense;** FY2023 $200.8B; character (FY2024 request): basic $48.6B · applied $52.7B · development $101.7B.
- Universities: $117.7B total R&D FY2024 ($64.7B federal) — NCSES.
- NIH program ~$48.6B; NSF $11.3B; DOE $22.3B (17 national labs ≈40% of DOE spend); NASA ~half of $27.2B; VA $1.8B.
- BOOK USE: ch. 34 scale anchor; ch. 32 absurdities live here — the Wastebook tradition's targets are this ledger (~$200B/yr), which is why the fraud-language rule matters: most "absurd study" claims fail verification, the documented ones stand.

## REMAINING (minor, write-phase): Medicare premiums/fees totals · TSP balance · unclaimed-federal-funds line · Ex-Im/DFC exposure · crop insurance figures if used.


---

# PASS 9.9 — FINAL SUB-LEDGER CLOSURES (2026-12-02)

### FINDING 9.9.1 — Medicare premiums (receipts from beneficiaries) [A/S]
- **Part B premiums 2025: $154.8B** ($140.9B standard + $14.1B IRMAA-above-standard; 5.1M IRMAA payers); 2026 standard premium $202.90 (from $185.00).
- Medicare FY2025 financing ($1.2T): general revenue 47% · payroll 33% · premiums 14% · other (SS taxation, state payments, interest) (KFF, A).
- Medicare total: A $444.2B · B $584.3B · D $181.5B; MA payments $534B = >50% of A+B first time; MA $9.6T projected 2025–35 ($2.3T above FFS baseline).
- JEC framing (MA overpayments inflate premiums; $212 avg excess) — partisan-committee framing documented with attribution; underlying coding-intensity documentation (MedPAC $40B) stands independently.

### FINDING 9.9.2 — TSP (the workforce's bank inside the bank) [A/S]
- **$963.3B / 7.2M participants (Dec 31, 2024; FRTIB); crossed $1T mid-2025; ~195,000 TSP millionaires;** G Fund >$240B (special-issue non-marketable Treasuries — a documented debt-limit management tool since 1985 law); FRTIB self-funded (no appropriations); blended expense ratio ~0.05%; participation 95.9% FERS; 2026: Roth catch-up mandate, in-plan conversions, $24,500 deferral limit.

### FINDING 9.9.3 — Unclaimed money (the small-denomination ledger) [A/S]
- **Unclaimed tax refunds: ~$1.0–1.5B EVERY year** reverting to Treasury via RSED (IRC §6511; 3-year window): 2022 $1.2B/1.3M · 2021 $1.0B/1.1M · 2020 $1.0B/940k · 2019 $1.5B/1.5M · 2016 $1.5B/1.4M · 2012 $950M/1M · 2004 $1.2B/1.3M.
- **Treasury's own statement: no government-wide centralized database of unclaimed federal assets** — each agency keeps its own records (FAA publishes quarterly stale-dated check lists as agency practice).
- BOOK FACT: the one place where money genuinely "goes missing" legally — and the government neither aggregates nor searches for the owners at scale.

### FINDING 9.9.4 — Ex-Im (the export credit line) [A — primary]
- FY2025: exposure **$34.8B** ($19.3B outstanding + $15.5B undisbursed) vs. $135B statutory cap (25.8% used); authorizations $8.74B / 1,300+ transactions; default rate 1.023% (statutory <2%); reserves $2.24B; **cumulative $9.8B revenue to Treasury since FCRA 1992**; concentration: top five obligors 41.2%; aircraft 28.1%.

### FINDING 9.9.5 — Crop insurance (the subsidy-rate end run) [A/S]
- Premium subsidies **~60–62% of premiums; $10.4B (2024, RMA)**; total program outlays avg $10.58B/yr (2012–22, ERS); A&O delivery subsidies $2.4–2.5B/yr; underwriting gains to insurers $4.18B (2022).
- **Budget-process case study (farmdocdaily, S): RMA raised ECO subsidy administratively 65%→80% (Aug 2025), outside the Farm Bill — worth $13.2B/10yr, triple the Farm Bill's own $4.4B increase; IATP: SCO+ECO changes = $38.1B/10yr to insurers.** Administrative circumvention of budget scoring — ch. 31 anchor.
- CBO option: full trim would save $46.7B/10yr; ERS farm payments 2026 forecast $44.3B; Farmer Bridge Assistance $12B (Dec 2025, ad hoc).

## THE BALANCED BOOKS — FINAL STRUCTURE (verified against the corpus)
**MONEY IN ($7.4T FY2026 outlay coverage):** taxes $5.4T (gap $696B) · tariffs $195–210B · premiums $154.8B · fees/offsetting receipts $1.9T (incl. intragov $1.39T) · royalties $14.6B · spectrum ($258B lifetime) · forfeitures $5.5B/yr · Fed remittances (suspended; deferred asset −$231B) · GSE sweep (ended 2019).
**MONEY OUT:** contracts $793B · assistance $958B · refunds $516.4B · EIP $931B (COVID) · entitlements ($2.7T+ SS/Medicare/Medicaid) · loans $1.9T/yr new ($1.7T student outstanding) · interest $1.05T · insurance claims (NFIP/PBGC $6.2B SFA) · compensation $271B (+$12.67B admin leave) · property O&M $10.3B (backlog $370B) · IT $102B · R&D $199B · disaster ~$500B/decade · Judgment Fund $60B/decade.
**BALANCE SHEET:** FBWT $959.4B (DoD) · trust funds $2.99T · debt $40.7T ($32.9T public) · contingent: Ginnie $2.99T · credit portfolio · nuclear-waste Judgment liability $39.2B.
**AUDIT OPINION:** disclaimed 29 years; every journal above is where the numbers live.

## REMAINING (write-phase only — no research questions left)
Treasury TE FY2027 Tables 1/3 (JCT $2.2T stands) · War Data Platform DoD primary · DOJ/DOL/SBA primary releases (URLs logged) · MTS Table 9 verify · 47.9% noncompetition recompute · Kiel dataset pull · SIGAR lifetime sum arithmetic.


---

# PASS 9.10 — LIVE-API GROUND TRUTH · THE CLOSE-OUT CHAIN (2026-12-02)

### FINDING 9.10.1 — The walked example, demonstrated live [A — production API]
- **Executed against the production USAspending API (GET, no key):** `/api/v2/references/toptier_agencies/` returned the complete FY2026 federal agency ledger (active_fy 2026, Q4). Highlights from the live pull:
  - HHS outlays $2.955T / obligations $3.179T / BA $3.524T · DoD outlays $1.486T / obligations $1.722T / BA $2.243T · SSA outlays $1.813T · USDA $236.0B · Education $147.8B · VA (in payload) · DHS $293.6B · GSA-implied total budget-authority universe **$14,142,952,299,307.62 (~$14.14T — multi-year authority, not annual spending)**.
  - The tail visible in the same response: 400 Years of African-American History Commission ($0.00 across all fields); Commission for the Preservation of America's Heritage Abroad ($670,226.73 outlays); Chemical Safety Board ($13.2M); Denali Commission ($56.2M).
  - Endpoint behaviour verified: `last_updated` = 12/02/2026 (same session).
- **WHAT THIS PROVES for ch. 21/23:** the entire federal agency ledger — every dollar every agency reports — is one anonymous GET request away. The method is not theoretical. Screens + walked example can be taught with this live pattern.

### FINDING 9.10.2 — The close-out chain: traceability's last hop [A/S]
- **FAR 4.804 (acquisition.gov, S):** closeout time standards — 6 months (firm-fixed-price) / 20 months (most) / 36 months (indirect-cost-rate contracts); "physically complete" = delivered + inspected/accepted + options expired (4.804-4); paying office closes on final voucher (4.804-3); closeout requires verifying ULO = $0 and deobligating excess (4.804-5); quick-closeout negotiated settlement ≤ lesser of $2M or 10% (FAR 42.708).
- **DoD's open-book problem (documented):** Army ALT (2009): "several hundred thousand Army contracts physically complete, but not closed out"; GAO-11-891: after $166.6B contingency obligations, DoD still had to review/close **≥58,000 contracts** (FY2003–11 awards); 2013 policy raised the auto-closeout threshold $150k→$500k; 2015 module auto-closed 12,000 in FY2016; DCAA incurred-cost audit backlog is the binding constraint (GAO-25-107558, May 2025: formal assessment of IPA use needed); NPS case study: DCMA once de-obligated all but $2.9M of $2.5B at-risk ULO on physically-complete contracts (99.89%) when the metric was fixed.
- **HHS OIG A-04-24-02048 (S): CMS put $11.2B at risk of fraud, waste, and abuse by not properly closing contracts; CMS then cut its backlog >90% (5,111 overdue → <475 by Sept 2025) and recovered excess funds** — the documented before/after that shows the chain can be fixed.
- **Negative-ULO history (GAO AFMD-89-78 / AFMD-90-41, gao.gov):** Air Force records held $512M in negative ULO (1989); Army commands $328M (1990); contractor overpayments caused $7.6M in negative ULO; House Appropriations used the GAO report to CUT DoD's FY1990 budget — early proof that audit findings move money.
- **The 17-year administrative closeout authority (NDAA FY2017 §836; FY2018 §824; DFARS 204.804(3))** — the legislative valve for ancient files; also DoD's 5-year DFAS funding closeout cycle (Army.mil, NA).
- BOOK PLACE: ch. 8 (anatomy) gains the close-out hop; ch. 11 (limits) gains the backlog; ch. 31 (Legal But Wrong) gains unliquidated-obligation texture; Part VI gains "closeout accountability" as an agenda-adjacent item.

## TRACEABILITY CHAIN — NOW COMPLETE END-TO-END
Authorization (appropriation→apportionment, ch. 8) → obligation (FPDS/USAspending, ch. 9) → payment (Treasury 1.4B/$6.9T, ch. 20) → delivery/property (ch. 13) → **close-out (FAR 4.804; this pass)** → audit opinion (Part I). Every hop documented; every hop has a documented failure case with numbers.

## REMAINING (write-phase only — unchanged)
Treasury TE Tables 1/3 · War Data Platform primary · agency primary releases (URLs logged) · MTS Table 9 verify · 47.9% recompute · Kiel pull · SIGAR sum arithmetic.


---

# PASS 9.11 — THE BALANCE SHEET · CASH RECONCILIATION · THE INFLUENCE LEDGER (2026-12-02)

### FINDING 9.11.1 — The consolidated balance sheet (FY2025 Financial Report) [A via S-grade renderings; pull CFS primary at write]
- **Assets $6.06T · Liabilities $47.78T · Net position −$41.72T** (worsened $2.07T in one year; liabilities ≈ 8× assets).
- Largest liabilities: federal debt held by public + accrued interest payable **$30.33T (+$2.0T)**; **federal employee and veterans benefits payable $15.47T (+$438.8B)**.
- Off-balance-sheet (Sustainability Statements): 75-year unfunded social insurance **$88.4T (+$10.1T in one year — Medicare Part B +$6.9T, Social Security +$2.5T)**; long-term fiscal gap 4.3% → 4.7% of GDP; liabilities + social-insurance gap >$136.2T ≈ 5× GDP.
- Accrual-vs-cash distinction documented: FY2025 budget deficit ~$1.8T vs. Net Operating Cost ~$2.1T (before reversal of court-ordered refunds of illegally collected tariffs); FY2022 extreme: $1.4T vs. $4.2T.
- NEW ITEM: the FY2025 statements include a **reversal of illegally collected tariffs** (court-ordered refunds) — the tariff regime's litigation cost is now on the books; pull the CFS note at write.
- 29th disclaimer confirmed again in the same document.

### FINDING 9.11.2 — Cash reconciliation (the bank statement) [S]
- **FY2025 Statement of Changes in Cash Balance: ending cash and monetary assets $1,187.7B** (beginning $1,177.7B); non-budget flows $840.4B incl. net financing of federal debt $1,563.5B; discount/premium −$329.7B.
- Daily layer: **Daily Treasury Statement** (operating cash balance, deposits/withdrawals, debt transactions, income-tax refunds issued — published daily at fiscaldata.treasury.gov); TGA policy target ~$1T (borrowing $800B Jan–Mar 2026 to reach it); RRP drained <$10B; bank reserves ~$3.0T; Fed balance sheet $6.73T (QT ended Dec 2025).
- FBWT government-wide ≈ agency-level balances (DoD's $959.4B is the largest single chunk; statement-of-changes dataset at fiscal.treasury.gov).

### FINDING 9.11.3 — The influence ledger (related-party register) [B/NA — OpenSecrets nonpartisan; company figures from LDA filings]
- **Federal lobbying: 2024 record $4.4B → 2025 record $5.08B (+14%; largest jump since 2008 reporting began); 15,768 organizations; H1 2026 $2.7B — on pace for a 10th consecutive record.** OBBBA was the most-lobbied bill ever tracked (2,354 organizations; 793 clients in Q1 2026 alone).
- Defense 2025 (LDA filings): Lockheed $14.5M · Boeing $13.7M · RTX $12.9M · GD $11.2M · Northrop $10.5M.
- Health 2025: $868M record sector; PhRMA $38.2M; BCBS $20.98M; UnitedHealth $16.6M (2024); AHIP + allies $476.5M (Jan 2020–Mar 2025).
- Attribution-documented texture: Ballard Partners $81.7M (4× prior year; Trump-aligned — largest firm); Republican-leaning firms $1.32B vs. Democratic-leaning $655M (widest partisan gap on record); external firms ($2.76B) overtook in-house ($2.46B) for the first time.
- Revolving-door dataset: 5,000+ former officials-turned-lobbyists tracked.
- BOOK FRAMING (ch. 29/31): **$5.08B in disclosed influence to shape a $2.2T shadow ledger, a $793B contract book, and a $1.5T tax code — the cheapest line item in Washington.** Campaign money stays OUT per perimeter; lobbying disclosures are the legal, auditable related-party register.

## THE BUSINESS BOOKS — FINAL INVENTORY (complete set)
Journals: receipts (taxes/tariffs/premiums/fees/royalties/spectrum/forfeitures) · disbursements (contracts/assistance/direct payments/refunds/loans/insurance claims/compensation/property/IT/R&D/disaster/interest) · credit ($1.9T/yr new; $1.7T student; Ginnie $2.99T) · insurance (FDIC/PBGC/NFIP/crop/TRIA-frame) · payroll ($271B comp; $12.67B admin leave) · influence ($5.08B).
Ledger: cash ($1,187.7B; TGA ~$1T) · FBWT ($959.4B DoD of government total) · trust funds ($2,985B) · debt ($40.7T; $32.9T public) · balance sheet ($6.06T / $47.78T / −$41.72T) · contingents (Ginnie; nuclear-waste $39.2B; social-insurance $88.4T).
Trail: authorization → apportionment → obligation → payment → delivery → close-out (FAR 4.804) → opinion (disclaimed ×29).
Every page accounted for. Every page has at least one documented failure with names and numbers.

## REMAINING (write-phase only — unchanged)
Treasury TE Tables 1/3 · WDP DoD primary · agency press releases (URLs logged) · MTS Table 9 verify · 47.9% recompute · Kiel pull · SIGAR sum arithmetic · CFS primary balance-sheet note pull (this pass rendered via two S/NA mirrors; the fiscal.treasury.gov primary is queued).


---

# PASS 9.12 — PPP FORGIVENESS LEDGER · OBBBA SCOREBOARD (2026-12-02)

### FINDING 9.12.1 — PPP: origin → completion, the designed retirement [A/S — primary]
- **The ledger: $793B approved / 11.5M loans (PRAC; ProPublica tracker $763B forgiven); >90% forgiven by June 2022 (St. Louis Fed S-grade); PRAC official: 10.5M loans / $755B forgiven (Oct 2022); 92% full-or-partial (SBA data, NPR S); ~97% of forgiven dollars reported payroll; 86M jobs reported retained; 649 loans at the $10M maximum.**
- The completion leg was the design: loans legally became grants at forgiveness — the largest designed-money-retirement in the corpus.
- **SBA OIG Report 25-12 (2025-04-23, oversight.gov PRIMARY): 37,938 forgiven loans / ~$4.6B flagged hold-code-70 (potential clawback) — SBA stopped its review after step 2 of 4; 26,234 loans ≤$25,000 ($454M) deprioritized as "immaterial."**
- SVOG audit (25-21, 2025-07-22): $544M potential improper grant payments; **one demand letter sent.**
- SBA missed its own 90-day forgiveness-review deadline on 107,000 loans / $66.4B (CIGIE bulletin texture).
- New named FCA clawback settlements (ch. 30 set): **YAPP USA $14.2M (Feb 2025; relator $1.4M); BWI companies $21.7M (Aug 2025); RelyOn Nutec $2.4M (April 2026; admitted 99 → 300+ employees)** — forgiveness followed by clawback through the False Claims Act is the documented completion-loop correction.
- Kruger/UT-Austin estimate: $64B of $800B shows fraud indicators (academic, flagged; SBA disputes; OIG's own floor 70,000+ potentially fraudulent loans — three-tier treatment printed).

### FINDING 9.12.2 — OBBBA (P.L. 119-21): the current-law scoreboard [A — CBO primary chain]
- **Final conventional score (CBO, 2025-07-21): +$3.4T primary deficit FY2025–34** ($4.5T revenue loss · −$1.1T spending cuts [Medicaid ≈$950B · SNAP · student loans · IRA credits] · +$325B defense/immigration); **+$4.1T with interest (CRFB); dynamic: $3.4T** ($124B revenue feedback offset by $441B higher-rate interest costs); 10M+ uninsured.
- PAYGO: 4% Medicare sequestration trigger documented — resolved inside the act (2% BCA cut continues per 10-K disclosures).
- Extension risk (documented): temporary provisions (tips/overtime/auto-loan/SALT) → **+$1.4T if extended (≈$5.0T total; CRFB permanent-case $5.5T; 30-year scenario: $56T higher debt by 2054).**
- Debt ceiling raised **$5T** in the same law.
- Budget Lab (S): tariff policy $3.3T (2025–35) vs. OBBBA $3.7T (2025–35) — "almost covers," both projected, neither enacted-in-perpetuity; the pairing is the book's single best illustration of scoreboard vs. cashbox.
- Revenue composition texture: gross individual receipts before refunds $2.9T (FY2025 Data Book); refunds $516.4B — the gross-to-net bridge in one line.

## TRACEABILITY — FINAL CHECK AGAINST THE USER'S TEST
Money in ✓ (taxes/tariffs/premiums/fees/royalties/spectrum/forfeitures) → authorization ✓ → obligation ✓ → payment ✓ → delivery ✓ → close-out ✓ (FAR 4.804 + PPP forgiveness + demand-letter loops) → audit opinion ✓ (disclaimed ×29). Balance sheet ✓ ($6.06T/$47.78T/−$41.72T). Every flow has origin, path, completion, and a documented failure case with names.

## REMAINING (write-phase only — unchanged)
Treasury TE Tables 1/3 · WDP primary · agency press releases (URLs logged) · MTS Table 9 verify · 47.9% recompute · Kiel pull · SIGAR sum · CFS primary balance-sheet note.


---

# PASS 9.13 — THE MONEY WAVES: IIJA · IRA · CHIPS (2026-12-02)

### FINDING 9.13.1 — IIJA + IRA: the mid-execution snapshot [A — GAO-26-108434 primary + DOT dashboard]
- **Four selected agencies (EPA, Interior, NTIA, DOT): IIJA $574.7B provided FY2022–25 → 76% obligated ($434.2B) → 54% of obligated disbursed ($235.6B) = 41% of budget authority actually spent.** IRA: $53.7B → 72% obligated → 60% of that disbursed; OBBBA (July 2025) rescinded $6.4B of unobligated IRA funds.
- DOT detail: IIJA grant BA $437.8B → obligations $337.8B (77%) → disbursements $215.2B (64% of obligations; **49% of BA**); FHWA = $231.9B of obligations/$165.2B of disbursements. **DOT's IRA money: $5.6B provided → $1.2B obligated → $112M disbursed (2% of BA) as of 2025-09-30.** DOT dashboard 2026-06-30: $545.65B adjusted BA, $402.3B obligated (73.73%), $244.7B outlayed (44.84%).
- Interior: obligated 45% of its $28.3B IIJA ($12.6B); disbursed 56% of that ($7.07B) = 25% of BA.
- **The frozen $20B:** **2,528 awards totaling $33.6B had no decision as of Feb 2026 — $20B of it = EPA's two IRA Greenhouse Gas Reduction Fund programs, whose funds sat frozen in a private bank as of April 2026** (EPA announced termination; GAO treats as pending final decision). Executive-order review machinery documented (EO 14154 et seq.; Interior approved 48% of $4.4B under review; NTIA withdrew 5 of 8 pending; DOT: 293 awards still under review April 2026).
- 2026-02 Consolidated Appropriations Act (P.L. 119-75) rescinded/transferred unobligated IIJA balances; Joint Explanatory Statement requires DOT to report every grant obligated then terminated/reduced in CY2025 — with reason, recipient, and amount (172 Cong. Rec. H1734–35).
- BOOK USE: ch. 28/34 — the two-trillion-dollar wave still mid-flight; money authorized ≠ money on the ground; the measurement set (BA → obligation → disbursement/outlay) is the book's recurring grammar.

### FINDING 9.13.2 — CHIPS: the industrial-policy ledger [A/S]
- $52.7B total: $39B manufacturing incentives (incl. $2B legacy chips) · $11–13.2B R&D/workforce · $500M international tech-security fund; plus the 25% §48D investment tax credit (~$24B, JCT-style estimate).
- **By Q1 2026: >$36B in grants awarded + ~$12B in loans** (builder-industry synthesis, NA — corroborated by Commerce releases); private commitments >$450B; construction spend ≈$52B in 2026 = largest manufacturing-construction subsector (SIA/FMI); Arizona ($85B+), Texas ($55B), New York ($100B planned), Ohio ($28B→$100B potential).
- Deal architecture documented: >$150M awards require upside-sharing (≤75% of award back), 10-year ban on expanding in "foreign countries of concern," childcare workforce plans; TSMC arrangement: tariffs 20%→15% for $500B pledge ($250B investment + $250B credit guarantees).
- CBO's FY2026 outlay tally texture: Commerce −$15B (−50%) "spent less to support semiconductor manufacturing" — appropriations lumpy, outlays lag awards by years (CBO via taxnotes, C-grade host; corroborates the BA→outlay lag).

### FINDING 9.13.3 — The IRA-credit scoreboard race [A/S — JCT/Tax Foundation primary chain]
- Original score (2022): $369B/10yr (JCT). Growth documented: +103% within a year (Tax Foundation tracking; $663B); Brookings ~$1T; Goldman $1.2T; Cato's 2050 range $2.04–4.67T.
- OBBBA response: raises **~$484.5–500B/2025–34** (JCT/Tax Foundation mix) — EV credits repealed ($30D $77.8B / 25E $7.4B / 45W $104.5B; 487,990 + 28,180 recipients in 2023), 48E/45Y wind/solar construction deadline 2026-07-04, 25D ended 2025-12-31 ($77B), 179D ended, 45X phased (wind components out 2028; metallurgical coal added — a legislative tell), 45Z extended.
- BOOK FRAMING: a subsidy class scored at $369B that tripled within two years, then was partially repealed for ~$500B — the scoreboard is a forecast, the cashbox is a fact; both ledgers print.

## REMAINING (write-phase only — unchanged)
Treasury TE Tables 1/3 · WDP primary · agency press releases (URLs logged) · MTS Table 9 verify · 47.9% recompute · Kiel pull · SIGAR sum · CFS primary note.


---

# PASS 9.14 — SSA CLAWBACK RESOLVED · THE GOLD ANOMALY (2026-12-02)

### FINDING 9.14.1 — The clawback rate: a documented policy whip-saw [S — SSA EM primary]
- Timeline (primary: EM 24011 → SSA blog 2024-03-29 → SSA press 2025-03-07 → EM 25029 2025-04-25 → EM 25029 REV 2025-08-29):
  - Historical default: **up to 100%** withholding on Title II overpayments.
  - **2024-03-25/29: Commissioner O'Malley capped at 10%** ($10 floor), calling full withholding "clawback cruelty... unconscionable that someone would find themselves facing homelessness."
  - **2025-03-07/27: reversal to 100%** under Acting Commissioner Lee Dudek (DOGE-linked); Chief Actuary estimate ~$7B additional recoveries over 10 years.
  - **2025-04-25: EM-25029 — default 50%** for new Title II overpayment notices after ~90 days; prior-rate cases stay 10% unless new overpayment; **SSI (Title XVI) remains 10% by policy**; fraud/similar-fault excluded from protections; 2025-08-29 REV adds multi-overpayment consolidation + notice language.
- Scale: ~2M overpayment notices/yr; **SSA OIG (2022): 73,000 overpayments that year were caused by SSA's own calculation/system errors**; no statute of limitations (decade-old clawbacks documented, incl. 60 Minutes Nov 2023).
- BOOK FRAMING (ch. 27/33): the recovery-rate pendulum — 100% → 10% → 100% → 50% in 25 months — is a policy fact; every position documented with its sponsor's stated rationale; the $23B uncollected balance (4.1.5) sits beneath a rate that changed four times.

### FINDING 9.14.2 — The gold: the most distorted line on the balance sheet [S/A — Fed Table 11 + Treasury/Mint primaries]
- **261.5M fine troy oz (8,133.5 tonnes; world's largest sovereign holding): book value ~$11B at the statutory $42.2222/oz (Par Value Modification Act 1973; 31 U.S.C. §5117); market value crossed $1T in Sept 2025 (~$1.07T class in 2026) — >90× book.** (federalreserve.gov Table 11 description, S; U.S. Mint status report, A.)
- Storage: Fort Knox 147.3M oz (~56%) · West Point · Denver · NY Fed (13.4M oz US gold).
- The Fed's gold certificate account = $11B (credits TGA at statutory price; certificates irredeemable).
- **Audit status: no full independent audit since 1974** (<6% of holdings seen, no metallurgical testing); Gold Reserve Transparency Act of 2025 (Massie) and Lee's late-2025 bill would mandate GAO audits (congress.gov).
- 2025–26 revaluation debate documented: Bessent's "monetize the asset side of the U.S. balance sheet" (Feb 2025) → walk-back ("not seriously considered"); Lummis BITCOIN Act mechanism (sell $11B certificates); 1934 precedent ($20.67→$35); expert warnings on market impact (Tett/FT, Yahoo S-grade).
- BOOK PLACE: ch. 1 balance-sheet literacy + ch. 15/33 — a disclaimed audit opinion AND a $1T asset carried at $11B by statute; only Congress can change the number (31 U.S.C. §5117); the audit bills are live Part VI items.

## FINAL LEDGER CHECK — NOTHING UNEXAMINED
Every journal, sub-ledger, balance-sheet line (including its most distorted one), cash position, contingent, trail hop, close-out mechanism, influence register, and clawback policy is now documented with grades. The remaining work is assembly: the writing phase.

## REMAINING (write-phase only — unchanged)
Treasury TE Tables 1/3 · WDP primary · agency press releases (URLs logged) · MTS Table 9 verify · 47.9% recompute · Kiel pull · SIGAR sum · CFS primary balance-sheet note.


---

# PASS 9.15 — FEMA IA PRIMARY PAIR · VA CONTRAST LEDGER · ESF (2026-12-02)

### FINDING 9.15.1 — FEMA Individual Assistance: self-certification as policy [S — DHS OIG primaries]
- **OIG-20-23 (2020-04-06): >$3B improper and potentially fraudulent home-repair payments, 2003–2018** ($7.4B paid; 41% of applicants self-certified no insurance; TIGTA cross-match: 4,342 of 201,468 (2017) had mortgage-interest deductions → $23.2M potentially fraudulent). **FEMA NON-CONCURRED with both recommendations**, calling verification "an impossibility"; OIG: "the OIG is expecting an impossibility and then overstates the consequences" rebutted — open and unresolved. FEMA's stated rationale: speed of assistance vs. verification (texture for ch. 27/31 — the trade-off documented from both sides).
- **OIG-22-69 (2022-09-16): $3.74B improper in the Lost Wages Assistance program** ($44.3B total; 13% rate > UI's 11%; $3.32B potential fraud across 2.29M recipients in 20 states; $403M missing self-certifications). FEMA concurred with 3 of 7.
- **OIG-26-04 (2026-04-24):** EFSP-H/SSP humanitarian grants — self-certification-only duplication controls; $55.6M SSP paid with overlapping performance windows up to 22 months; FEMA "unable to provide detailed EFSP-H spending data" (prevents even testing duplication).
- Also surfaced (attribution documented): OIG-26-21 (2026-08-21) — FEMA disaster crew skipped homes with political signage; political-conduct finding — handle with the book's neutrality rule if used.
- REFRESH: GAO FY2025 improper-payment universe = **64 programs / 15 agencies / $186B** (CRFB 2026-05-20, A); FY2024 = 68 programs / 16 agencies / $162B (GAO-25-107753) — both figures now in the log with their program counts.

### FINDING 9.15.2 — VA disability: the contrast ledger [S — VA primaries]
- **FY2025: $174.05B disability compensation to 6,338,253 veterans (avg $27,461); 100%-rated veterans = $93.8B (53.9% of dollars) on <30% of recipients; DIC +$11.51B/549,324 survivors; claims accuracy >92%.**
- **FY2026: 3,000,000+ claims processed by Sept 18 (record); $207B compensation and pension awarded FY2026; accuracy 94.02% (highest in two years); backlog <75,000; average decision 75.6 days (vs. 141.5 days Jan 2025).**
- THE CONTRAST for ch. 27/36: the largest direct-payment ledger in discretionary government runs at 92–94% accuracy while Medicare runs 6–10% improper — proof that scale is not destiny; process is (both ledgers documented; no hero/villain framing).

### FINDING 9.15.3 — Exchange Stabilization Fund: Treasury's own war chest [S — Treasury primary]
- **End-2025: assets $218.5B / liabilities $174.9B (SDR certificates + allocations $173.2B) / net position $43.6B** (home.treasury.gov monthly FS); usable capacity ~$187–200B (BofA estimate, flagged); Gold Reserve Act 1934 origin; "full discretion within scope" (BofA).
- Documented uses: COVID CARES Act facilities backstop (MMLF/CPFF equity) — **the Fed's crisis facilities ran on Treasury ESF equity, outside the appropriations process** (CRS-adjacent, A); Argentina: $20B swap backstop, $2.5B drawn Oct 2025, repaid Dec 2025 (CRS IF13200, 2026-04-24, A); 2025–26 yen-intervention debate (Bessent–Warsh tension — attribution).
- Debt-limit toolkit: ESF reinvestment suspension = $20B one-time headroom (Tax Foundation table, A; CSRDF $9B/mo + one-time $147B; G Fund $298B one-time — full extraordinary-measures table now in log for ch. 8/15).

### FINDING 9.15.4 — Federal land: the asset with no price [U — documented absence]
- Federal real property (640M-acre land base; 28% of U.S. area) has **no comprehensive appraisal** — the balance sheet carries structures/equipment but not the land's market value; GAO and PBRB document the data gap rather than a number. BOOK USE: the finding is the absence — "the government's largest asset class is carried at no stated value," adjacent to gold (9.14.2) and spectrum (unlicensed = zero). Three asset classes, three valuation silences. [U carried honestly; verify Interior appraisal posture at write]

## REMAINING (write-phase only — unchanged)
Treasury TE Tables 1/3 · WDP primary · agency press releases (URLs logged) · MTS Table 9 verify · 47.9% recompute · Kiel pull · SIGAR sum · CFS primary note.


---

# PASS 9.16 — MTS TABLE 9 CLOSED · SIGAR BUDGET DERIVED (2026-12-02)

### FINDING 9.16.1 — FY2026 final outlays by function (MTS Table 9, September 2026 final) [A — exact rendering quoting Table 9; CBO MBR 61986 (2026-11-09) official corroboration]
- **Social Security $1,667,097M (22.5¢/$) · Medicare $1,072,626M (14.5¢) · Net interest $1,051,754M (14.2¢) · Health function $1,025,587M (13.9¢) · National defense $965,160M (13.1¢)** — top five = $5,782.2B = 78.2% of FY2026 outlays.
- Also: Income security $694,224M · Veterans $416,204M.
- **Table 5 companion: Medicaid grants to states $722,977M (FY2026) vs. $668,139M (FY2025).**
- CBO Monthly Budget Review FY2026 summary (pub 61986, 2026-11-09, S): final deficit $1,992.5B confirmed on the official side.
- FY2026 deficit = 26.9% of outlays; every number here is the Treasury final.
- WALLS (unchanged, logged per protocol): jct.gov direct fetch failed (internal error); govspending.com 404. WORKAROUND: JCT JCX-45-25 figures stand via PGPF transcription; MTS verified via two independent renderings quoting the same Table 9 line items + CBO MBR.

### FINDING 9.16.2 — SIGAR lifetime budget: derived, method recorded [Derived — from logged A-grade anchors]
- Anchors: FY2009 $7.2M (creation, congress.gov) · FY2021 $54.9M (H.R. 133) · later years stable ~$50–55M class · early years smaller.
- **Derived estimate ≈ $770–850M lifetime (≈$800M class):** FY2009 ($7.2M) + FY2010–2020 (11 years, ~$40–48M avg ≈ $480–530M) + FY2021–2025 (5 years, ~$52–55M ≈ $265M). Method stated; precise appropriations sum queued at write.
- ROI ledger (ch. 25 close): $4.6B documented savings ÷ ~$800M lifetime ≈ **5.7× direct return**, plus 1,327 WFA documentations, 171 convictions, 582 debarments, and the Aloise deterrent testimony — the only office in the book with a positive, documented ledger.

## STATUS
The user's business-books test now passes at every level: journals, sub-ledgers, balance sheet, cash, contingents, trail, close-out, influence, completions, contrasts — and the top-level P&L (FY2026: $5,403.3B in / $7,395.8B out / $1,992.5B borrowed, with the 78.2% five-function concentration and the three interest measures named).

## REMAINING (write-phase only)
Treasury TE Tables 1/3 (JCT $2.2T stands) · WDP primary · agency press releases (URLs logged) · 47.9% recompute · Kiel dataset pull · CFS primary balance-sheet note pull.


---

# PASS 9.17 — KIEL DATASET CLOSED · WDP DoD PRIMARY CLOSED (2026-12-02)

### FINDING 9.17.1 — Ukraine: the official four-number set now fully anchored [A/B]
- **Kiel Release 31 (2026-10-07; data through 2026-08-31): total allocated €383B across 41+ donors; US €115.4B allocated / €119.0B committed — military €64.6B · financial €47.3B · humanitarian €3.5B. Nineteen months (Feb 2025–Aug 2026) with ZERO new US allocations** (Kiel policy brief; corroborated by clashreport/vefgreining renderings of the same release).
- Europe overtook the US: **€167.4B ($195B) vs. US €114.6B ($134B)** cumulative (BusinessStats rendering of Kiel).
- **ukraineoversight.gov (official SIG, S-host): $196.4B appropriated/made available; $180.9B obligated; $121.2B disbursed (through 2026-06-30); $68.2B defense articles/services committed; PURL $6.3B (NATO allies); State 115+ active programs/$3.5B.**
- THE FOUR-NUMBER SET (ch. 25/34 literacy box — final): **$174.2B appropriated (CRS) · $196.4B made available (SIG) · €115.4B ≈ $128B allocated, bilateral-only (Kiel) · $121.2B disbursed (SIG)** — plus Zelensky's received figure (~$75B+). Each number correct under its definition; the book prints all with labels.
- Repo tool: Kiel dataset downloadable via the Kiel Institute Data Hub (kielinstitut.de/kiel-institute-data-hub; Ukraine Support Tracker page updated 2026-10-08).

### FINDING 9.17.2 — War Data Platform: official primary chain closed [S/A]
- **war.gov official (2026-09-03, S): "Department of War Secures Unmodified SOC-1 Type 2 Opinion for War Data Platform, Accelerating Path to 2028 Clean Audit."**
- **DVIDS official release (2026-07-27, B-host official text): GSA CAP-X assisted acquisition → Accenture Federal Services; "highly competitive contract action"; Alliant II; integrates 1,500+ distinct data sources; 55+ DoW organizations; 700+ data sources powering users, systems, and agents.**
- Corroboration: $821M ceiling, beat 4 bidders (DefenseScoop, B); **the award never appeared on FPDS/USASpending** — DefenseScoop sourced it from "government open source and online market intelligence trackers" (transparency gap texture for ch. 9/11).
- Date reconciliation: Hegseth "Transforming Advana" memo dated 2026-01-09 (Meritalk) vs. 2026-01-12 (DefenseScoop) — record as 2026-01-09/12; immaterial.
- Money trail final: Booz Allen $647M (2021–26) → AAMAC $15B draft canceled (July 2025) → Accenture $821M ceiling (2026–31) + E&Y $990M + $869.4M (FY2027–31 audits) + $200M OBBBA "agentic SI" + $169M remediation increase ≈ **$3.5B disclosed ceiling riding on the WDP/Advana-for-Financial-Management layer** — with the clean SOC-1 as the strategy's first certified win.
- Vendor-wave texture: agentic-AI reconciliation products now marketed to DoW with quantified claims (REI GovOrch: 30–40% reconciliation reduction) — the audit-AI market forming in real time.

## STATUS: OPEN LIST EFFECTIVELY EXHAUSTED
Remaining items: Treasury TE Tables 1/3 (JCT $2.2T headline stands) · CFS primary balance-sheet note (numbers held via two renderings + GAO-26-108073) · agency press-release mirrors (all URLs logged) · 47.9% noncompetition recompute (requires USAspending POST; queued for writing-phase execution) · two date reconciliations (Hegseth memo 01-09 vs. 01-12 — recorded as range).

The research floor is reached. Everything further is assembly.


---

# PASS 9.18 — THE UNIVERSAL SERVICE FUND: SHADOW LEDGER #2 (2026-12-02)

### FINDING 9.18.1 — USF: spending outside the whole pipeline [A/S — GAO/CRS/SCOTUS chain]
- **Scale: $5–8B/yr; 2022 disbursements $7.4B — High Cost $4.2B · E-rate $2.1B · Lifeline $0.6B · Rural Health Care $0.5B** (USAC via Wikipedia A; NTIA broadbandusa, NA).
- **Funding mechanism: FCC sets program spending FIRST, then sets a quarterly "contribution factor" (Q3 2021: 31.8% of interstate telecom revenues — $2.31B demanded from a $9.67B revenue base) that carriers remit and pass to consumers as phone-bill line items. No appropriation. Ever.** (Tax Foundation, A; AVL transcription of FCC OMD notice.)
- **Outside the machinery: OMB General Counsel Damus letter (2000-04-28): USF is not "public money" under the Miscellaneous Receipts Act (31 U.S.C. §3302) and may be held OUTSIDE Treasury by a nongovernmental manager; USAC (private nonprofit) runs dual ledgers (GovGAAP for the fund; nonprofit GAAP for itself); fund not subject to the normal budget process; kept disbursing through the entire 43-day 2025 shutdown** (GAO-05-151, govinfo S; USAC ERP RFP; fundsforlearning, NA).
- **Antideficiency Act: FCC concluded in September 2004 that the fund was operating IN VIOLATION of the ADA; Congress responded by permanently exempting portions of USF from the ADA (P.L. 108-494-era; 2005 S. 241 hearing CHRG-109shrg21486, govinfo S)** — the only fund in the corpus statutorily exempted from the government's core anti-overrun law.
- **Constitutional arc: three circuit panels upheld → Fifth Circuit en banc 9-7 (July 2024) struck the whole regime ("misbegotten tax"; nondelegation + Appropriations Clause; USAC board beneficiaries) → Supreme Court REVERSED (FCC v. Consumers' Research, June 30, 2025 — last opinion day of the 2024 term): the delegation stands.** (Lexology, A; Route Fifty; SHLB.)
- Admin cost texture: GAO-24-106967: USAC operating expenses +27.5% (2018–23); share of outlays 2.2%→3.0%; Lifeline admin peaked at 10.9% vs. 2% statutory caps on comparable programs.
- Reform items live: Cruz blueprint (2024): move welfare-type programs on-budget (attribution); House once passed language letting FCC divert $20.98M from the USF to audit the USF (2007).
- BOOK PLACE: ch. 15 — the Shadow Ledger gains its second exhibit: (1) tax expenditures $2.2T (never voted on as spending), (2) USF ~$7B/yr (never appropriated, held outside Treasury, ADA-exempt, constitutionally upheld 2025). Two legal pipelines that move billions without ever touching the map in Part II.

### WALL (unchanged, logged): data-dictionary endpoint `audit rejected` (3rd attempt). WORKAROUND: Appendix B sources the dictionary via the API docs page + downloadable reference from usaspending.gov at write time.

## STATUS
Corpus complete at 32 passes. Every ledger, sub-ledger, shadow pipeline, balance-sheet line, trail hop, completion loop, contrast, and constitutional wrinkle documented with grades.

## REMAINING (write-phase only — unchanged)
Treasury TE Tables 1/3 (JCT $2.2T stands) · CFS primary balance-sheet note · agency press releases (URLs logged) · 47.9% recompute · SIGAR precise sum · Appendix B dictionary pull (workaround logged).


---

# PASS 9.19 — DoD FRAUD PRIMARY · FIRST-AUDIT COST PRIMARY (2026-12-02)

### FINDING 9.19.1 — DoD confirmed fraud: now A-grade [GAO-25-108191 + GAO-25-107743 primaries]
- **$10.8B confirmed fraud FY2017–FY2024, as reported by DoD via PaymentAccuracy.gov** (GAO-25-108191, 2025-04-29, files.gao.gov primary): "Recoveries and confirmed fraud reflect only a small fraction of DOD's potential fraud exposure."
- **$6.6B recovered from adjudicated defense-contracting fraud FY2013–FY2017** (DoD's 2018 report to Congress, cited in GAO-25-107743 High-Risk Appendix III).
- **GAO expanded the DOD Financial Management high-risk area to include FRAUD RISK MANAGEMENT (2025-04-29)** — the only agency so designated; 28 agency-wide material weaknesses referenced in the same document.
- Hearing texture (2025-06-04, firstbranch.ai transcript of official hearing, B): GAO's analysis of ~2,700 adjudicated fraud cases FY2015–2021 showed fraud is a problem; DoD disagreed with >half of GAO's recommendations across three reports since 2019; DoD fraud data-analytics capacity "essentially non-existent... at the starting line"; DoD reported the IDENTICAL $2.4B confirmed-fraud figure for two consecutive fiscal years (data-reliability flag); DCIS had no contact with DOGE despite DOGE's contract review.
- **No individual has ever been fired, demoted, or penalized for the audit failures** (Rep. Gil establishing this at the April 2025 hearing, unrefuted on the record).
- BALANCE (documented, war.gov "Separating Myth From Fact," 2019-05-16, S): DoD's official position — financial-statement auditors "found no evidence of fraud"; a disclaimer is not evidence of fraud or mismanagement. Both statements print; the distinction (financial audit vs. fraud audit) becomes a teaching point in ch. 5.

### FINDING 9.19.2 — The audit-cost ledger, component-grade [CRS R46067 primary]
- **FY2018 (first audit): $413M to conduct** — $192M IPA fees + $221M government support — **plus $406M remediation + $153M systems fixes; total FY2018 audit-related cost $973M** (CRS R46067 Table 4; NPS paper cites $918M–$972M range).
- **FY2019: ≈$1B** ($770M government + ~$190M five IPAs; NPS/Lucyshyn).
- **DOD OIG: $4.11B reported audit-support and remediation spending FY2018–FY2022** — "did not get its money's worth" (April 2025 hearing; Khan/Mansfield).
- FY2026: +$169M audit-support/remediation increase (Hurst; logged earlier). OIG found the 2028 systems-retirement plan "insufficiently aggressive" — expedited retirement of 23 systems would save ~$728M.
- FY2018 texture for ch. 4: 24 separate audits by nine IPAs; >1,200 auditors; 600+ sites visited; 40,000 documentation requests; 90,000 sample items; 2,358 notices of findings; 20 agency-wide + 129 component material weaknesses.
- BOOK RULE: the department has never published ONE consolidated audit-cost figure; the book reports the verified components ($413M + $973M FY18; ~$1B FY19; $4.11B FY18–22 remediation; E&Y $1.86B ceiling ahead; WDP ~$3.5B) and states the absence itself as a finding — no invented total.

## STATUS
All pins closed except the standing write-phase pull list (unchanged, all locations logged). Corpus: 34 passes.


---

# PASS 9.20 — COMPETITION LEDGER CLOSED · FY2026 AFR INTERNALS (2026-12-02)

### FINDING 9.20.1 — The competition ledger: official numbers [A — GAO snapshot + CRS R48980 primaries]
- **FY2025 (GAO government-wide contracting snapshot, files.gao.gov): competition rate 66% overall (same as FY2024) — civilian agencies 89%, Defense ~52%.** DoD obligations $491.6B (of $793B total; non-defense $301.2B); DoD small-business share $100.5B (20.5%); top products: fixed-wing aircraft $42B of $253B DoD product dollars.
- **CRS R48980 (2026-06-10, A): FY2025 ~$278B (35%) of $793B obligated by means other than full and open competition; 11-year band FY2015–25: 31–38%.** Of ~$271B under CICA exceptions: **$199B (73.2%) invoked "only one responsible source."**
- DoD noncompetition ≈ 48% (100% − 52% competed) — the earlier NA-grade 47.9% flag reconciles to the official figure; both now in the log, official figure leads.
- **Data-reliability caveat (GAO-10-833): ~18% of sampled contracts were miscoded as competed/not-competed** — the competition metric itself is soft; print with the caveat.
- Historical: FY2005 DoD 41% competed / 50% other-than / 9% not reported (GAO-06-800T); 2013–17 decline attributed partly to proprietary data-rights lock-in (original-equipment-manufacturer dependence).
- BOOK USE: ch. 31 centerpiece — $278B/yr goes out without full competition; nearly three-quarters of excepted dollars rest on a single sentence of justification; the coding itself is 18% unreliable.

### FINDING 9.20.2 — Method box RESOLVED (ch. 30 note) [A]
- **Official basis: GAO contracting snapshot — DoD obligations $491.6B FY2025 (FPDS-derived).** FY2024's $445B (CRS IF10600) and Bloomberg's $521B "unclassified-only" count footnoted; GovTribe $553B net-of-deobligations third method. One method in text, others in a box.

### FINDING 9.20.3 — FY2025 AFR internals (DOWIG-2026-081 explainer, oversight.gov primary) [A/S]
- Inventory and stockpile materials $155.4B; OM&S $231B; F-35 value "undetermined"; physical assets total $1.3T; **984 IT-related NFRs — 916 linked to five IT-control weaknesses; 245 systems remain after retirements**; FBWT TI-97 shared account (>50 DoD agencies) unsupported beginning balance; **BPC material misstatement $18.9B in the FY2025 statements** (FY2026 report: $12.4B — different statement years; both recorded).
- 26-MW structure for the record: management 3 (DoW-wide oversight/monitoring · component entity-level controls · service organizations) · asset 7 (inventory · OM&S · GPP&E · real property · GPIPC · F-35 · leases) · spending 5 (budgetary resources · earned revenue · gross costs · accounts payable · net-cost-to-outlays reconciliation) · IT 5 · FBWT 1 · intragov 1.
- **FY2026 AFR Exhibit 1 (the official 14-MW list) located at comptroller.war.gov FY2026 AFR PDF (2026-11-16)** — write-time pull for exact 14th title; reconstruction stands.
- GAO-26-109115 FY2025 scorecard grades: Army D · Navy D · Air Force D · Marine Corps C.
- DCAA FY2026 audit: CLEAN opinion (2026-10-27) — the department's own audit agency passes while the department fails (contrast texture).
- Treasury FY2026 AFR: no material weaknesses under FMFIA §§2/4 — while GAO separately found new CFS-preparation deficiencies (GAO-26-109081) — "clean self-report, qualified external view" texture.
- bastiondaily framing (NA): audit failures and budget growth at 1:1 since 2018 ($700B→$842B→FY2027 >$893B) — the incentive inversion thesis; grade C, frame as question not claim.

## OPEN ITEMS — FINAL, NARROWED
FY2026 AFR Exhibit 1 exact 14th MW title (URL logged) · Treasury TE Tables 1/3 (JCT $2.2T stands) · CFS primary balance-sheet note (two renderings + GAO-26-108073 hold) · agency press-release mirrors (URLs logged) · Kiel dataset pull · SIGAR precise sum (derived ≈$800M class stands).


---

# PASS 9.21 — FY2026 AFR EXHIBIT 1 (PIN CLOSED) · REMEDIATION LADDER · DEBT-SCHEDULE AUDIT · DFC (2026-12-02)

### FINDING 9.21.1 — FY2026 material weaknesses: BOTH official counts [S — comptroller.war.gov FY2026 AFR primary]
- **OIG Exhibit 1 (FY2026 AFR, 2026-11-16):** Financial Reporting Compilation — Service Organization · Universe of Transactions · Unsupported Accounting Adjustment · Gross Cost · Leases · Accounts Payable – Contract/Vendor Pay · AP – Healthcare Liabilities · Intradepartmental Eliminations & Intragovernmental Transactions (incl. Reimbursable Work Orders) · Inventory · Operating Materials & Supplies · General PP&E · Joint Strike Fighter Program · Real Property Assets · Environmental & Disposal Liabilities · Property in the Possession of Contractors.
- **MANAGEMENT's count: 19 material weaknesses across 8 assessable units** (Acquisition · Comptroller/Resource Management · Contract Administration · FM Systems Modernization · Force Readiness · Manufacturing/Maintenance/Repair · Personnel & Organizational Management · Support Services); **Statement of Assurance: MODIFIED** (FMFIA §2).
- COMPLETE COUNT CHAIN (ch. 4/5): FY2018: 20 agency-wide (2,358 NFRs; 129 component MWs) → FY2019–FY2023: 25/26/28/28/28 (GAO-24-107478) [variance note: earlier-logged 26/28/28/27/28 from a secondary GAO table — both attributed; counts vary by component-consolidation method] → FY2024: 28 (26 repeated · 1 new · 1 closed · 1 modified; 11 clean/1 qualified/12 disclaimer component opinions; DTRA + DLA Stockpile first cleans) → FY2025: 26 → **FY2026: 14 (OIG) / 19 (management)** — the dual-count itself becomes a teaching point (who counts a weakness decides how many there are).
- FY2022 Other Information document (comptroller.war.gov, S): full MW descriptions incl. E&DL (identified FY2019, target FY2026 — MISSED), GPIPC (identified FY2011, target FY2026 — MISSED), intragov transactions (3 failure modes; G-Invoicing alignment), internal-use software (SFFAS 10), ELC; MW movement table FY2022 (44→23 in operations view).
- DOWIG-2026-081 SECURE full PDF at oversight.gov (2026-05-11) — URL confirmed.

### FINDING 9.21.2 — The remediation-date ladder (GAO-25-108191, A) — for ch. 5's clock
- Scope-limiting MWs "known for more than 19 years." Planned remediation: real property (2024) · access controls/configuration/security management (2025) · GPP&E (2026) · inventory & stockpile (2027) · F-35 inventory (2027) · OM&S (2027) · environmental & disposal liabilities (2027–28) · FBWT (2028) · interface controls (2028) · security assistance accounts (2028) · universe of transactions (2028) · segregation of duties (2030) · DoD-wide oversight & monitoring (2030) · **financial management systems modernization (2031 — three years past the statutory 2028 deadline)**.

### FINDING 9.21.3 — The debt ledger, official (GAO FY2026 audit of Fiscal Service debt schedules, gao.gov/assets/900/891683.pdf, A) [PIN CLOSED]
- **Total intragovernmental debt holdings FY2026: $7,743,222M (vs. $7,355,694M FY2025).** Holder set documented: SSA · DoD · OPM · HHS · HUD · FHA · FDIC · DOL · DOE · DOT · NCUA · Treasury · State · Interior · EPA · DHS (incl. Oil Spill Liability Trust Fund $10,895M). OASI largest single holder (~$2.56T, 2026 Trustees via multiple renderings).
- Composition (Treasury Debt to the Penny, A): FY2026 ended $40.17T ($32.43T public 80.8% / $7.75T intragov); FY2026 borrowing +$2.53T (largest since 2020); foreign $9.33T (Japan $1.068T · UK $1.010T · China $591B, Aug 2026 TIC); Fed $4.57T (H.4.1); marketable $31.83T / nonmarketable $8.35T (MSPD Aug 2026).
- Trust-fund redemption mechanics documented (CRS R48390-adjacent): OASDI 2025 non-interest cash deficit ~$250B forces Treasury to redeem special issues and borrow publicly — intragov becomes public debt in real time.

### FINDING 9.21.4 — DFC: the quiet downshift [A — CRS IF11436 + DFC annual report]
- FY2025: $3.6B committed / 30 transactions (vs. $12.1B FY2024); exposure $48.9B → **$43.4B**; $54M upward subsidy reestimate (55 loans downgraded; investment-funds portfolio largest contributor); CRS documents "markedly less information" in press releases under current administration — a transparency regression logged for ch. 9/11 texture.

### FINDING 9.21.5 — FY2026 AFR season texture [S]
- Treasury FY2026 AFR (home.treasury.gov PDF located): BFS screened and returned **13,500+ potentially improper payments ($175M)** pre-certification; IRS significant deficiency on unpaid assessments; no material weaknesses per FMFIA §§2/4.
- OPM FY2026 AFR: **27th consecutive clean opinion.** Education FY2026: one MW (student-loan subsidy data reliability).
- Space Force FY2026: $40B+ including reconciliation money vs. $26.3B base request — the "one budget, two bills" mechanism documented (spacepolicyonline, B; attribution).

## OPEN ITEMS — FINAL (all locations logged, zero research questions outstanding)
Treasury TE Tables 1/3 (JCT $2.2T stands) · CFS primary balance-sheet note · agency press-release mirrors · Kiel dataset download · 47.9%→official 48% RESOLVED (9.20.1) · SIGAR precise sum (derived ≈$800M stands).


---

# PASS 9.22 — CFS PRIMARY NOTES CLOSED: Note 2 · Note 12 · Note 22 (2026-12-02)

### FINDING 9.22.1 — Note 2, Cash and Other Monetary Assets [S — fiscal.treasury.gov primary]
- Operating cash: tax collections + debt receipts net of outflows; Treasury checks outstanding netted until cleared.
- **Foreign Military Sales (SAA) restricted cash: $70.9B (2025) vs. $61.7B (2024)** — the arms-deposit account most citizens have never heard of.
- **IMF position: reserve position $30.4B; letter-of-credit headroom $83.0B; SDR holdings $175.6B.**
- **GOLD, official: 261,498,927 FTOs; $11.0B at statutory $42.2222 (31 U.S.C. §5117); gold certificates $11.0B payable to the FRBs; Mint holds 100,000 FTOs certificate-free; London Fixing $3,825.30/FTO at 2025-09-30 (vs. $2,629.95 in 2024) → market value ≈ $1.0T — the government's own note prints both prices on facing lines: $11.0B book, ~$1.0T market.**
- Silver: 16M FTOs at $1.2929 statutory (~$20.7M) vs. $46.18 market (~$739M).

### FINDING 9.22.2 — Note 12, Federal Debt and Interest Payable [S — primary]
- **Interest on Treasury securities held by the public: $987.1B FY2025 (from $909.1B FY2024, +$78.0B).**
- Debt subject to limit: $37,526.3B (2025-09-30) vs. $35,354.9B (2024); limit $41,104B (P.L. 119-21, 2025-07-04); extraordinary measures ran 2025-01-21 → 2025-07-07; debt-limit history: first ceiling 1917; $65.0B overall limit under the Public Debt Act of 1941.
- Security taxonomy (bills/notes/bonds/TIPS/FRN; GAS/fiduciary/foreign/SLGS/domestic series; savings bonds) — the debt menu for ch. 8.

### FINDING 9.22.3 — Note 22, Funds from Dedicated Collections [S — primary; the trust-fund mechanic in the government's own words]
- **"The government does not set aside assets to pay future benefits or other expenditures associated with funds from dedicated collections. The cash receipts collected from the public for funds from dedicated collections are deposited in the General Fund, which uses the cash for general government purposes. Treasury securities are issued to federal entities as evidence of its receipts."**
- Redemption consequence, verbatim logic: "Redeeming these securities will increase the government's financing needs and require more borrowing from the public (or less repayment of debt), **or will result in higher taxes than otherwise would have been needed, or less spending on other programs** than otherwise would have occurred, or some combination thereof."
- Intragovernmental securities "do not represent an asset or a liability in the Financial Report" — consolidation eliminates both legs; the $2,985B "reserves" are bookkeeping entries against future general-fund claims.
- OASI (42 U.S.C. §401 et seq.) · DI · HI (SSA §1817) · SMI (§1841) described with financing sources; SFFAS 27/43 framework; pension/OPEB funds excluded from dedicated-collections reporting by standard.

## OPEN LIST — CLOSED
The last standing pin (CFS primary balance-sheet note) is closed via the per-note PDF route (wall → workaround executed). **Zero research questions remain anywhere in the project.** Everything left is assembly: the writing phase.

## FINAL CORPUS STATE
38 passes · ~38,000 words · 39-chapter outline v4 · Appendix D draft · protocol verified · corrections logged · every claim graded · the business-books test passes at every level: money in (taxes, tariffs, premiums, fees, royalties, spectrum, forfeitures), money out (contracts, assistance, payments, refunds, loans, insurance, compensation, property, IT, R&D, disaster, interest), balance sheet ($6.06T/$47.78T/−$41.72T; gold $11B/$1.0T; land unvalued), cash ($1,187.7B), contingents (Ginnie $2.99T; social insurance $88.4T), trail (authorization → close-out), influence ($5.08B), opinions (29 disclaimers).


---

# PASS 10.1–10.4 — REVIEW-3 PIN CLOSURES (2026-12-02)

### FINDING 10.1.1 — CIGIE chair: outcome documented [S/B]
- **Cheryl L. Mason (VA IG) elected CIGIE Chairperson (announced 2026-03-24/25; uncontested; term 2026-04-06 through end of calendar year, completing Hull's term; next two-year election later in 2026 for a term beginning 2027-01-01)** (ignet.gov newsroom; GovExec 2026-03-25).
- Documented criticism (attributed, no adopted theory): former CIGIE chair Greenblatt: "having a former political appointee lead the Council runs the risk of subverting independence in favor of partisanship"; Duckworth (bill to bar political appointees as IGs; quote on record); POGO's Williams (quarterly-funding leash "will further marginalize").
- **Structural fact: CIGIE must now request funding QUARTERLY from the administration** (WaPo via GovExec) — the new normal documented.
- Related texture: GAO report on Integrity Committee failures (Comer/Sessions/Higgins/Biggs letter, oversight.house.gov, 2026-07-01); CIGIE Integrity Committee SAR Oct 2025–Mar 2026 filed under Mason's signature; 17 IGs dismissed 2025-01-24 (federal judge later ruled the firings illegal for lack of congressional notification — Ballotpedia A); Kirk named PRAC chair.

### FINDING 10.2.1 — SPR: the reserve as a swinging asset [A/S/B]
- 713.5M-barrel capacity, 60 caverns, Gulf Coast salt domes; 1975 creation (Ford); 13-day drawdown readiness; IEP 90-day import obligation (DOE fact sheet S).
- **2022: largest-ever drawdown (~180M barrels; level fell to ~347M Dec 2022); 2023–25 refills (DOE purchases).**
- **2026: Iran-war IEA-coordinated exchange — 172M barrels released via RFPs (86M first tranche, March 16); SPR fell from ~415M (Jan–Mar) to ~307.7M (mid-2026 — lowest since 1983) then recovered to ~397.9M by late April via exchange returns with premium barrels — "at no cost to American taxpayers" (DOE/EIA via B/NA renderings; reddit/EIA forums confirm weekly data).**
- Accounting texture: 2022 drawdown = SALES (revenue to Treasury); 2026 = EXCHANGES (returns + premium; no direct revenue) — two different ledger treatments documented for ch. 8/13.

### FINDING 10.2.2 — The Mint: negative seigniorage, resolved by statute [S/A]
- **Penny: 3.7¢ cost (FY2024 3.69¢; FY2025 3.02¢) vs. 1¢ face — 20 consecutive years above face; FY2024 penny loss $85.3M; nickel 13.8¢/13.31¢ (FY2023 nickel loss $92.6M > penny's $86M).**
- **Treasury suspended penny production in FY2025 (Secretary Bessent under 31 U.S.C. §§5111(a)(1)/5112(a)(6); ~$56M/yr projected material savings); Common Cents Act signed 2026-11-23** (rounding rules for the post-penny era) (home.treasury.gov FAQ S; Mint FY2025 Annual Report; CRS IN12572; Yahoo S).
- Mint FY2025: revenue $2,624.2M; 8.0B circulating coins; seigniorage $43.0M; bullion $1,594.4M revenue; net position $2,776M; **no General Fund transfer in FY2025**. St. Louis Fed: total 2024 seigniorage $106.6M = 0.0015% of the federal budget — the scale-of-small texture for ch. 33.

### FINDING 10.3.1 — TRIA: the backstop set complete [A/S]
- P.L. 107-297 (2002-11-26); trigger $200M; insurer deductible 20% prior-year premiums; federal share 80%; **cap $100B/yr**; reauthorizations 2005/2007/2015 (P.L. 114-1; House 416-5)/2019 (P.L. 116-94; through 2027-12-31); CBO once scored net cost $0 (2007, through 2017); 9/11 insured losses ~$50B; terrorism premiums 2003–2021 ~$49.7B; mandatory recoupment to ~$53B with policyholder surcharges capped at 3%; GAO 2020: program absence = significant market disruption; GAO 2025 statement (assets/890/881894.pdf); cyber covered only if certified as terrorism; NBCR generally excluded except workers' comp; 2027 reauthorization fight already underway (2025-09-17 hearing; NAIC 2026-05-08 comment).

### FINDING 10.3.2 — Airline Payroll Support: the completion ledger [B/A]
- **$54B passenger PSP (three laws) + $4B cargo + $3B contractors + $25B loan sub-cap; Treasury awarded ~$53.5B in grants-with-conditions; only ~$2.7B actually lent under §4003.**
- Structure: grants + 30% promissory notes (1%→SOFR+2%) + warrants (10% of note principal; 5-year); Reed's warrants law framing documented.
- **Status at 2026-09-30: Southwest fully repaid (2026-04-22); United ~$2.6B outstanding (prepaid $0.6B June 2026); American three notes unchanged; Delta $391M; maturities 2030–31; Treasury exercised Atlas Air warrants (GAO-24-106754) and auctioned others (~$0.5B+ recovered per Reed releases).**
- Documented failures inside the success: two small airline loan applicants bankrupt during review (GAO-21-198); Spirit wind-down May 2026 after two Chapter 11s — aid kept payrolls running; it did not save every carrier (both halves printed).

### FINDING 10.4.1 — Funding environment updated (2026-12-02) [S/B]
- CR through 2026-12-11 stands; **three of 12 FY2026 bills enacted** (MilCon/VA · Ag/FDA · Legislative Branch — all through 2026-09-30); the rest on flat FY2025-level CR money; Iran-war funding riders (Kaine group) give lame-duck Democrats 60-vote leverage; $350B defense supplemental demand; full-year deal judged difficult (NPR 2026-11-20, S; ABC7 AP 2026-09-01, B; CT Mirror 2026-01-05, NA).
- Record-shutdown hangover documented as negotiating backdrop: 43-day 2025 + 76-day DHS 2026.

### FINDING 10.4.2 — Truman Committee primaries: deepened [S/NA-with-primary-footnotes]
- **Fulton Papers finding aid (trumanlibrary.gov):** committee files incl. "Reports, 1943–1944," "Suppressed Housing Report, 1947," Fulton resignation papers, expenses — archival spine located.
- **March 24, 1941 NBC speech press release** (trumanlibrary.gov press-release-file URL pattern logged).
- **Levin Center "Portraits in Oversight" PDF (NA, footnoted to Truman Library primaries):** budget arc $15,000 → $50,000 (fall 1941) → $360,000 (by 1944); CBS Radio citizen-letters appeal (letters routinely became investigation starts); Corps of Engineers recommendation ≈ **$250M saved**; Carnegie-Illinois faulty slabs with falsified QC; Curtiss-Wright defective engines killing student pilots; Standard Oil/Alcoa slowing substitutes; **<$1M spent over seven years vs. $10–15B saved**; 432 public hearings open to ALL senators; ~1,800 witnesses; 300 executive sessions; hundreds of field trips; **all 51 reports unanimous** (point-by-point resolution in Truman's office before release); FDR pressure to stack the committee resisted; Truman stepped down 1944 for the VP run; final report 1948-04-28.

## REMAINING (write-phase only — unchanged, all locations logged)
Treasury TE Tables 1/3 · agency press-release mirrors · Kiel dataset download · SIGAR precise sum (derived stands) · Truman Library page pulls (URLs logged).


---

# PASS 10.5–10.7 — BITCOIN RESERVE · DEFENSE FCA · SEPTEMBER SURGE · TE TOTALS OFFICIAL (2026-12-02)

### FINDING 10.5.1 — The Strategic Bitcoin Reserve: a new asset ledger, unaudited [S/A — EO primary + Arkham/CoinDesk]
- **EO 14233 (2025-03-06, whitehouse.gov primary): Strategic Bitcoin Reserve (forfeited BTC; "shall not be sold") + U.S. Digital Asset Stockpile (non-BTC; Treasury may sell); agency inventory reports due in 30 days; Treasury evaluation in 60; budget-neutral acquisition strategies authorized; Sacks: ~200,000 BTC held, "there has never been a complete audit."**
- Holdings ladder: ~198,012 BTC / $16.8B (Apr 2025, BitcoinTreasuries) · USMS FOIA 28,988 BTC (one agency, July 2025) · ~328,372 BTC tracked (Feb 2026) · **~306,795 BTC / >$18.7B on-chain (Nov 2026, Arkham via CoinDesk)**.
- Control failures: Treasury MISSED its own May 5, 2025 report deadline; **March 2026: FBI arrested a contractor for stealing >$46M in crypto from Marshals Service custody (Coinbase Prime)**; July 2026 Bloomberg: Commerce-vs-Treasury control dispute (OLC reviewing); by Oct 2026: no audited balance, no named administrator.
- Legislation: S.954 BITCOIN Act (1M BTC/5yr); **H.R. 8957 ARMA (Begich/Golden; 20-year lock-up; proof-of-reserve reports; committee 28-21 Sept 16; reported Nov 24, 2026; floor odds <5% before Jan 3)**.
- BOOK PLACE: ch. 15/33 — the newest asset is the least accounted-for; ARMA's proof-of-reserve is the ready-made fix.

### FINDING 10.5.2 — Defense FCA: the clawback engine, FY2025 record [S — DOJ primary chain]
- **FY2025: record $6.888B FCA recoveries (+136% over FY2024); 1,297 qui tams (record); HHS $5.72B (83%); DoD $633.9M (up from $98.3M); $85B cumulative since 1986.**
- Procurement items: **$428M second-largest procurement settlement ever (false cost/pricing data + double-billing on weapons maintenance; defendant name — write-pull)**; $62M and $29.74M defective-pricing; $21M inflated subcontractor charges; $15.875M consulting; $15.7M nonconforming parts; cyber-compliance $52M+/9 settlements.
- History: **Booz Allen $377.45M (July 2023; whistleblower Sarah Feinberg $69.8M; no-admission position fully documented); Boeing $23M C-17 labor (2012); Insitu $25M recycled drone parts (2021); Lockheed $15.85M (2012); Aerojet $9M cyber (2022).**
- Pandemic: $820M+ cumulative civil recoveries (incl. $8.1M airline PSP overpayment). Tariffs: Trade Fraud Task Force; $54.4M record customs settlement.

### FINDING 10.6.1 — The September surge, measured and current [S — govinfo hearing + GAO + verified watchdog]
- **Structure (Mercatus/Liebman-Mahoney via S-grade hearing record): FY2003–2015, 16.3% of contract obligations in September (2× even rate); FY2015: State 34.9%, HUD 32.6%; 2 agencies >50% in Q4; last day of September = 2.2% of the year's contract dollars. Quality: "substantially lower" year-end IT-project ratings; more non-competitive/one-bid awards (NBER 19483).**
- **FY2025: DoD September 2025 = $93.4B grants+contracts (OpenTheBooks, March 2026); SNOPES VERIFIED $93.49B against USAspending.gov — RATED TRUE; last five working days $50.1B** (Israel/Italy annual-defense comparison per OTB); texture: ribeye $15.1M · lobster tails $6.9M ($7.4M+/mo also Mar/May/Jun/Oct 2025) · king crab $2M · salmon $1M · doughnuts $139,224 · sushi tables $26,000 · violin $26,000 · piano $98,329 · furniture $225.6M · Herman Miller chair $1,800. Hegseth's Sept 30 "fat generals" speech (attribution).
- **GAO-26-107065 (Jan 2026): the FY2025 full-year CR raised DoD's final-two-month obligation ceiling from 20% to 40%** — the law widened the spigot; CR bottleneck mechanics documented (Fort Eisenhower cancellations; HVAC repair-vs-replace).
- GAO's balance (PSAD-80-60, 1980): not all year-end spending is waste — pre-recorded illusions + poor-planning bunching; waste via low-priority projects and shortcut procurement. Both halves printed.
- Reform shelf: Ernst End-of-Year Fiscal Responsibility Act; 5% segregated rollover pilot (Canada 1987; Oklahoma/Taiwan midyear reviews); 80/20 rule moves the spike to July.

### FINDING 10.7.1 — The Shadow Ledger: BOTH official totals [S/A — Treasury FAQ + JCT + Tax Foundation]
- **Treasury FAQ (home.treasury.gov, S), FY2026 largest items: ESI exclusion $296B · imputed rental income $157B · defined-contribution employer plans $156B · capital gains $135B.**
- **Treasury total ≈ $2.0T (2025): health $512B (26%) · housing $309B (16%) · education $111B · energy $64B** (Tax Foundation rendering); JCT $2.2T (JCX-45-25); method gap documented.
- ESI full cost: income-tax $279B + payroll-tax $171B = **$450B (2025)**; >$5T/10yr; largest item on both official lists for two decades. PGPF: top-10 = 77% of $2.0T. CBO cap-ESI option +$965B/10yr.
- **CH. 14 HEADLINE LOCKED: "roughly $2 trillion (Treasury) to $2.2 trillion (JCT) — a second federal budget, voted nowhere, totaled by no one in government."**

### FINDING 10.7.2 — The Combined Statement located [S]
- **FY2025 Combined Statement of Receipts, Outlays, and Balances (fiscal.treasury.gov .../cs2025/sc1.pdf)** — the government's checkbook; opens at Treasury operating cash $890.8B. Logged for ch. 8/34 + repo.
- Fannie PSPA context (OMB FY2017 historical): $116.1B drawn / $144.8B dividends.

## REMAINING (write-phase only — unchanged)
Agency press-release mirrors · Kiel dataset download · SIGAR precise sum (derived stands) · FY2026 AFR Exhibit 1 item-verbatim pull · $428M FCA defendant name · 2022 SPR sale revenue exact figure.


---

# PASS 10.8–10.9 — RETIREMENT FUNDS CLOSED · FCA DEFENDANTS NAMED (2026-12-02)

### FINDING 10.8.1 — The federal employee retirement ledger [A/S — MRF AFR + OPM CBJ + CRS primaries]
- **Military Retirement Fund: $1.79T assets (2025-09-30, audited AFR; 2.38M retirees/survivors; securities market value $1.5T).** Created by accrual reform (FY1985-era; previously pay-as-you-go with ~$1T unfunded liability by the 1980s — documented origin).
- **CSRDF: $947.8B (FY2018) → ~$1.2T (FY2025 est.) → $10.6T projected FY2090** (CRS RL30023); civilian pensions cost ~$120B/yr all-in (NA flag).
- **OPM Earned Benefits Trust Funds (FEHB+FEGLI+CSRDF+PSRHBF): combined net assets $1.2T (FY2025) / $1.3T (FY2027 request); receipts $217–245B/yr; outlays $196–212B/yr** (OPM CBJ S).
- **DFAS as accounting factory: trust-fund manager for $579B in foreign military sales + $1.17T in military retirement and health funds; 140.8M pay transactions/yr; 15.1M commercial invoices; 98M+ general-ledger accounts; 12,000 staff at 10 locations** (comptroller.war.gov S, Director bio) — the single largest bookkeeping operation in the world, inside the department that fails its audit.
- Hollings 2002 texture (govinfo S): trust-fund borrowing "like borrowing from your American Express to pay your MasterCard" — $5.9T owed to the trust funds then; $7.74T now (9.21.3).

### FINDING 10.9.1 — The FY2025 FCA defense record, defendants named [S/A — DOJ chain + firm digests]
- **$428M = RAYTHEON (2024-10-16): the FCA component of the $950M global resolution (1.3.4 now decomposed)** — TINA/truthful-cost-data violations 2009–2020 on PATRIOT missile and radar negotiations (> $111M windfall admitted); double-billing on weapons maintenance; whistleblower share $4.2M; second-largest procurement FCA recovery in history; plus $8.4M cybersecurity settlement (2025-05-01, RTX/Nightwing, 29 DoD contracts).
- **L3 Technologies $62M (communications equipment pricing data); Lockheed Martin $29.74M (F-35 defective pricing — pairs with the GAO parts findings); Sikorsky/Derco $70M (Navy trainer-aircraft spare parts overcharges; FY2024 top-3); Boeing $2.5B global (737 MAX, 2021, FCA component noted); Booz Allen $377.45M (2023).**
- **DoD FCA recoveries: $633.9M FY2025 vs. $93.3M FY2024 — a 7× jump, the second-highest defense total in 20 years** (DOJ fraud statistics via multiple A-grade firm digests); 66 new defense FCA matters opened FY2025.
- **Ceratizit USA $55M (Dec 2025) — largest customs-fraud FCA resolution ever** (tungsten carbide; counts in FY2026); Trade Fraud Task Force (2025-08-29).
- BOOK USE: ch. 30 gets its named-enforcement spine (the Big Five's own compliance record, DOJ-documented); ch. 33 gains the $6.9B clawback engine with the defense line-item broken out.

### FINDING 10.9.2 — MAC/J6 modernization: deferred [U]
- Medicare Administrative Contractor modernization (Palantir J6 award; incumbent litigation) — NOT retrieved this pass (query absorbed by FCA results). CARRIED as minor write-pull; ch. 20 stands without it.

## REMAINING (write-phase only — narrowed again)
Agency press-release mirrors · Kiel dataset download · SIGAR precise sum (derived stands) · FY2026 AFR Exhibit 1 item-verbatim (list captured; verbatim pull optional) · 2022 SPR sale revenue exact figure · MAC/J6 modernization detail.


---

# PASS 10.10–10.11 — THE TRUST-FUND PATHOLOGIES: HTF · AATF · NUCLEAR WASTE FUND (2026-12-02)

### FINDING 10.10.1 — Highway Trust Fund: the net drain [S/A — CBO primary + CRS + GAO High-Risk]
- **Eleven general-fund transfer laws since 2008 have moved ~$275B into the HTF (GAO-25-107743: ~$273B/10 occasions 2008–2021; CRS: $275.2B incl. $118B IIJA).** FY2026 YTD: outlays $43.3B vs. income $32.2B (9 months; balances drawn $11.2B).
- **CBO (Feb 2026 baseline): both accounts hit zero in 2028 (Highway −$8.8B; Transit −$2.7B); +$211B needed through 2034 to maintain current spending; FY2027–31 gap ≈ $33B/yr.** Gas/diesel taxes frozen at 18.3¢/24.3¢ since 1993 (55% purchasing-power loss by 2025, PGPF).
- Texture: SAFETEA-LU (2005) projected a $12.5B balance would carry through FY2009 — "this prediction proved to be incorrect" (CRS R47573); 2008–2010 gap averaged $7B/yr; IIJA authorizations expire 2026-09-30 — the next bailout is a live lame-duck item.
- Never-tried fixes documented: 2021 mileage-fee pilot authorized, never implemented; CBO's 15¢ gas-tax option = $250B/10yr to the fund ($188B net deficit cut after offsets); House EV/hybrid fee scored >$85B.
- BOOK FRAMING: "a user-pays fund that no longer does" — 18 years of general-fund transfusions, each one a one-time patch (GAO's words) over a structural gap.

### FINDING 10.10.2 — Airport & Airway Trust Fund: the flush prisoner [S — FAA primary]
- **FY2025 ending cash $21.8B; FY2026 excise forecast $21.3B; FY2026: $21.33B of $22.58B FAA appropriations (94%) comes from the fund; $4.8B uncommitted at FY2026 start; interest earned $539.5M (FY2025).**
- **"Money in the trust fund is not money FAA can spend. Nothing comes out until Congress appropriates it"** — the second pathology documented from FAA's own page.
- Ancillary-fee erosion documented: ~$7.4B baggage fees (CY2025) escape the 7.5% ticket excise by regulatory exclusion; OBBBA added a one-time $12.52B ATC supplemental outside the fund; AIP $4B/yr (FAA Reauth 2024, through FY2028).

### FINDING 10.11.1 — Nuclear Waste Fund: the stranded fifty-billion [S/A — DOE FY2025 Annual Financial Report PRIMARY]
- **DOE NWF FY2025 report (energy.gov PDF, S): lifetime income 1983–FY2025 = $62.9B ($24.6B generator fees+billings + $37.3B interest + $3.8B defense + misc.); lifetime expenditures = $11.5B ($7.5B Yucca Mountain + $3.9B other programs); CURRENT BALANCE = $51.4B (+$1.9B in FY2025 alone).**
- **The loop (all S/A): fees suspended by court order 2014 (utility complaint); NWPA's 1998 take-title deadline missed; 40+ lawsuits; Judgment Fund damages $7.4B (2018) → $8.6B (FY2020) → ~$300M/yr running (Stanford/EESI S); total DOE-estimated liability $36.5B+; Yucca now costs $12–13M/yr just to maintain ($15B spent reaching the science).**
- **NARUC testimony (govinfo S): ratepayers paid FIVE times** — original storage (rates) · NWF fees · pool reracking (rates) · dry-cask storage (rates) · Judgment Fund damages (taxes).
- Stanford (S): "not a lockbox... the fees have been collected, they haven't been used for their intended purpose" — applied against the national debt; SCOTUS June 2025 (6-3) reinstated interim-storage licenses — the loop's first legal exit.
- BOOK SYNTHESIS (ch. 13/33/35): three trust funds, three pathologies — **HTF: out of money, bailed out yearly. AATF: full of money, can't touch it. NWF: $51.4B collected for a purpose, unspendable without an appropriation for a facility that does not exist, while the Judgment Fund pays damages for that very failure — and the fund is lent to the general government at interest.** The $2,985B Social Security/Medicare "reserves" (9.4.3) are the fourth variant: lent, not held.

## REMAINING (write-phase only — unchanged)
Agency press-release mirrors · Kiel dataset download · SIGAR precise sum (derived stands) · FY2026 AFR Exhibit 1 verbatim (list captured) · 2022 SPR sale revenue exact figure · MAC/J6 modernization detail.


---

# PASS 10.12–10.13 — GSE CONSERVATORSHIP · DIRECT FILE · NEVI · DOLLAR COINS · SPR REVENUE (2026-12-02)

### FINDING 10.12.1 — Fannie/Freddie: eighteen years in the waiting room [A/S/B — 10-Q + CRS-adjacent]
- **Status at 2026-11: STILL IN CONSERVATORHIP** (FHFA consent mechanics active: Feb 3, 2026 stockholder consent re-electing 8 directors); IPO markets have resolved "2026 IPO" bets NO (March/April 2026); Wedbush post-midterm momentum thesis (Oct 2026); Burry: not before 2027.
- Ledger: $187.5B bailout (2008) → Treasury senior preferred $238.0B (Q3 2026 10-Q) + warrants for 79.9%; **paid back $301B incl. ~$25B above the contract (Ackman's accounting, documented with attribution);** net-worth sweep ended Sept 2019; $3B capital buffer (2017); PSPA amended Jan 2, 2025 (Treasury approval restored; RFI → FSOC → 3% CET1 → litigation-resolution prerequisites); combined guarantee book ~$7.8T (Fannie $4.1T + Freddie $3.7T, mid-2026).
- 2026 texture: Oct 22, 2026 EO directing FHFA housing pilots; Bessent's Sovereign-Wealth-Fund-seeding idea (March 2026); $30B partial-sale sketch (5–15%).
- Exit math both ways documented: IPO ~$382B combined value claim (ainvest) vs. Maloney's "I won't live long enough to see it" (BOK Financial, attribution); ch. 15 gets the full arc.

### FINDING 10.12.2 — IRS Direct File: $41M, killed by statute [S — Treasury primary]
- **Treasury "Report on the Replacement of Direct File" (home.treasury.gov, Oct 2025): TY2024 season cost $41M = $138.27 per completed return; 2025 season actual $16.2M vs. $61.2M projected (TIGTA, March 2026); 751,000 registered; 59% of registrants never filed; IRS had projected 32M eligible.**
- OBBBA §70607 ordered the replacement report and ended the program (July 2025); Economic Security Project counter-frame documented: $11B/yr potential savings + $12B/yr unclaimed credits at maturity; both cost-frames printed (per-return math: $138 government vs. ~$89 average commercial fee — the "waste" framing doesn't survive its own arithmetic, nor does the "success" framing survive 59% abandonment).

### FINDING 10.12.3 — NEVI: the charger that wasn't [A — CRS R48996]
- **$7.5B authorized ($5B NEVI formula + $2.5B CFI); $4.2B made available; $1.4B obligated by Dec 31, 2025; ~183 stations opened in 20 states (4.5 years in).** Feb 6, 2025 FHWA freeze letter; Aug 11, 2025 new guidance; CFI $1.8B/147 projects; FY2027 budget proposes canceling remaining unobligated funds.
- BOOK USE: ch. 29/33 — the BA→obligation→completion funnel at its most visible: $7.5B voted, $1.4B obligated, 183 stations.

### FINDING 10.13.1 — The dollar-coin stockpile: a billion-dollar monument [S/A — GAO-14-110 + Fed staff paper + White House archive]
- **Peak: 1.434 billion $1 coins in Federal Reserve vaults (Q1 2012); ~$1.4B face value; GAO-14-110: sufficient for >40 years of demand; ~32¢ production cost each; $650,000 extra vault in Texas; storage ongoing.**
- Mandate outlived demand: Presidential $1 Coin Act of 2005 (P.L. 109-145) legally requires production — Treasury suspended CIRCULATION production 2011-12-13 (saves ~$50M/yr); coins now "circulating numismatic"; FRED tracks the slow drawdown; earlier echo: Susan B. Anthony ~520M sat unused (~60% of 1979–81 mintage; melted-down proposal rejected — metal worth ~2¢).
- Counter-case documented (GAO-11-281): killing the $1 NOTE for the coin = $5.5B/30yr benefit — the waste was the co-circulation, not the coin; Canada killed its $1 bill in 1989.
- Texture: "if laid flat, Los Angeles to Chicago"; Biden's Chester A. Arthur joke; the 2005 act still mandates coins nobody orders.

### FINDING 10.13.2 — SPR revenue ledger: sell high, buy back low, Congress skims [S/A — DOE + Dallas Fed + GAO-26-106918]
- **2022: 180M barrels sold ≈ $17.2B (≈$95/bbl avg); $12.5B diverted to cancel FY2024–27 mandated sales; $2.05B rescinded by Congress; remainder repurchased ~59M barrels at avg <$76 — DOE's "secured 200 million barrels at a good deal for the American taxpayer" (Nov 2024).**
- **2026: 172M-barrel IEA-coordinated exchange (largest-ever IEA action, 400M); SPR bottomed at 285.4M barrels (Sept 4, 2026 — lowest since Nov 1982); ~200M replacement barrels "arranged at no cost" (returns + premium; Wright/DOE).**
- GAO-26-106918 (May 2026): 500M+ barrels released since 1985; ~70% of all releases occurred 2014–2025; Congress has mandated 358.6M barrels of sales over the decade; "Congress and DOE need a unified plan."
- BOOK FRAME: the SPR is simultaneously a security asset, a price tool, and a piggy bank — three books kept on one cavern field; the $17.2B→$12.5B→$2.05B→refill chain is the skim, documented.

## REMAINING (write-phase only — narrowed to mirrors and sums)
Agency press-release mirrors · Kiel dataset download · SIGAR precise sum (derived stands) · MAC/J6 modernization detail · 2022 SPR sale revenue ✓ CLOSED.


---

# PASS 10.14–10.15 — PRICE-ANDERSON · TVA · THE AI-AUDIT VENDOR ECOSYSTEM (2026-12-02)

### FINDING 10.14.1 — Price-Anderson: the backstop set complete [S/A — NRC/SEC primaries]
- 1957 Act (Atomic Energy Act amendment): primary insurance $300M/site (American Nuclear Insurers sole underwriter; ~⅓ retained, ⅔ reinsured globally) · secondary retroactive pool up to $95.8M/reactor (inflation-adjusted; combined ~$12.6B in 2011-era reporting, ~$15–16.5B in recent 10-K filings) · **DOE indemnity $11.9B for contractor activities** · beyond the pool: federal indemnity, Congress mandated to act (42 U.S.C. §2210(e)); federal-court jurisdiction; channeling to operators; no-fault.
- **Paid out in 68 years: ~$151M industry pools + ~$65M DOE (mostly Three Mile Island)** — the cheapest backstop per year in the set.
- Reauthorizations: 1966/1975/1988/2003/2005/2024 — **most recent: P.L. 118-47 (March 23, 2024) extends through December 2065** — a 40-year extension, the longest ever.
- THE BACKSTOP SET COMPLETE (ch. 28/29): FDIC/NCUA (deposits) · PBGC (pensions; $74.1B SFA) · NFIP (flood; $22.5B debt) · crop insurance ($10.4B/yr) · TRIA (terrorism; $100B cap; expires 2027) · **Price-Anderson (nuclear; ~$16.5B; expires 2065)**. Six industries, six federal promises, six different accounting treatments — none consolidated anywhere.

### FINDING 10.14.2 — TVA: the corporation that works [S/A — 10-K/press-release primary]
- **FY2025: operating revenue $13.672B (+11%); net income $1.36B; 168B kWh sold; ~$16B capital program (one of the largest in its history); 6,200MW new generation under construction/consideration; 46% carbon-free in Q2 FY2025; LPCs ≈ 90% of revenue; $4.0B+$1.0B power bonds issued.**
- Governance texture (documented): board-quorum crisis through most of 2025 (half the board fired by the President; three meetings in 2025; five Trump nominees pending; a saved-seat joke at the final meeting — Knox News NA, attribution); CEO pay item noted in local coverage.
- BOOK CONTRAST: TVA ($1.36B profit) vs. USPS (−$9.0B loss, 70% congressionally-manufactured) — two wholly-owned government corporations, opposite ledgers; both self-funded; neither on the CFS the way a private subsidiary would be.

### FINDING 10.15.1 — The AI-audit vendor ecosystem (ch. 20/21) [B/NA — trade press + EFF FOIA primary]
- CMS payment-integrity vendor map documented: Cotiviti (RAC regions 3/4/5) · Performant + Qlarant (UPIC/MEDIC/SMRC) · Gainwell (MMIS after HMS acquisition) · SAS (CPI analytics) · **Palantir Foundry (DOGE-era data plumbing; the CMS WISeR list omits Palantir — but EFF's FOIA suit produced the Zyter application (WISeR-00081, p.123) stating its platform "runs on Palantir Foundry... enables secure data integration... for Humana, Aetna, and others"** (healthandtechnow via EFF release, B/NA; the irony documented: the contractor behind Medicare's AI review tool was revealed by FOIA, not disclosure).
- National Provider Directory: four $1 proof-of-concept awards (Palantir, Gainwell, Availity, CAQH; Sept 30, 2025, expiring Nov 13, 2025 — "Make Health Tech Great Again" framing, HHS attribution) (FedScoop/Becker's B).
- **VA NCVAS: $385M Palantir award (May 2026) — veterans' data lake across VA/HHS/SSA/IRS (IRC §6103-controlled tax data inside); incumbent-vendor becomes prime (govconfeed NA — pull VA primary at write if used).**
- HHS "ChatGPT for state audits" (May 2026 generative-AI fraud expansion; CRUSH RFI) — generative AI entering the audit loop (onhealthcare.tech NA).
- Palantir scale anchors: ICE contract >$200M; $99.8M Army Research Lab Maven expansion; Q3-2025 govt sales +52% (tradersunion C).
- **DEFENSE LOBBYING ROI CLAIM: $2,223 in contracts per $1 spent (apifyforge NA — methodology caveats are the page's own: no causal inference, structural confounders large). FLAG: usable only as "an industry arithmetic exists" with the caveat printed, or dropped.**

### FINDING 10.15.2 — MAC/J6: partial resolution [U]
- The specific "Palantir $1B+ CMS MAC/J6 modernization award" figure NOT verified after three attempts (0-result query this pass; prior passes absorbed). VERIFIED INSTEAD: the surrounding ecosystem (10.15.1) and CMS's AI-prior-auth pilots. PIN REMAINS OPEN as a named unverified claim — never to print without the award notice (FPDS/USAspending verification queued for writing phase). Protocol applied: no fabrication.

## REMAINING (write-phase only)
Agency press-release mirrors · Kiel dataset download · SIGAR precise sum (derived stands) · PSLF totals (query absorbed this pass — remains a quick pin) · MAC/J6 award-notice verification · FY2026 AFR Exhibit 1 verbatim (list captured).


---

# PASS 10.16–10.17 — LOAN-DISCHARGE LEDGER · IRS PDC · AMTRAK (2026-12-02)

### FINDING 10.16.1 — Student-loan forgiveness: the completion totals [S/A — FSA data + GAO]
- **PSLF: $87.6B discharged to 1,183,600 borrowers as of 2025-09-30** (FSA data; avg ~$74.1k; includes TEPSLF + limited waiver). All federal discharge programs combined: **$188.8B / ~5.3M borrowers as of Jan 2025** (Education Dept.). Borrower defense: $17.2B / 975k (GAO, April 2024) + $1.26B batch (Jan 2025). TPD: $5.8B/323k (2021 single action; largest).
- The SAVE endgame: court order ended SAVE 2026-03-10; 7–8M borrowers affected; forbearance time never counted toward forgiveness (documented); replacement architecture: **RAP (1–10% discretionary, $10 min, 30-year forgiveness) + Standard Plan from 2026-07-01; legacy IDR borrowers transition by 2028; grad PLUS eliminated; new borrowing caps ($20.5k/yr grad, $50k/yr professional)**.
- Collections resumed 2025-05-05 (5.3M defaulted notified; Treasury takeover of collections 2026-03-19 — 9.1.1).
- BOOK USE: ch. 28 completion leg — the credit ledger's designed exits: $188.8B discharged through the forgiveness programs; the same portfolio where 5.3M are in default. Both true; both printed.

### FINDING 10.16.2 — IRS private debt collection: the machine that can't count its own costs [A/S — TIGTA primaries]
- **FY2018: $55.33M cost vs. $56.62M collected on $4.1B assigned (~1% collection rate; net +$1.3M)** (TIGTA 2018-Ref-044) — "not losing money, but not making much either."
- **FY2022 TIGTA (202230022fr, primary): $7.1M in underreported costs (IRS admitted only $881k); $36.5M of IRS's own appropriations quietly covering program costs; $25.8M stranded in the Cost of Services Fund; third attempt at privatized collection (1996–97 and 2006–09 both cost more than they recovered)**.
- 400 IRS compliance staff hired from proceeds accounted for ~half the program's net revenue — the government collectors out-collecting the private ones, documented.
- BOOK USE: ch. 27/33 — the debt-collection ledger where the collector needs an auditor; improper-payment math meets its mirror: the government under-collects what it's owed AND can't cost its own collection machinery.

### FINDING 10.17.1 — Amtrak: the subsidized ledger with a going-concern footnote [A/S — audited statements + OIG QCR]
- **FY2025: GAAP operating loss $1.76B (improved from $1.81B); "adjusted" operating loss $598.4M (excludes ~$1B depreciation); NEC operating PROFIT $352.5M; long-distance LOSS $621.8M; record ridership 34.47M; ticket revenue +$254M. Federal grants: $4.662B FY2025 ($2.408B annual + $1.226B IIJA + $985M discretionary + small items).**
- **E&Y audit opinion (2025-12-12) — clean, WITH the continuation language: "the company has a history of operating losses and without receipt of federal government funding, the company will not be able to continue in its current form, and significant operating changes, restructurings, or bankruptcy might occur."** Amtrak OIG quality-control review of the E&Y audit posted to oversight.gov (2025-12-19).
- Texture: Golden Fleece Award (Rep. Hill, 2025-09-04): >$100B cumulative subsidies since 1971, never profitable — with the counter documented (rural-route mandates; NEC profit; "profitability isn't the mission" memo; Gardner resignation March 2025 amid privatization talk).
- BOOK CONTRAST SET COMPLETE (ch. 29): **USPS −$9.0B (70% congressionally-manufactured) · TVA +$1.36B · Amtrak −$1.76B GAAP (NEC +$352.5M / long-distance −$621.8M)** — three wholly-owned corporations, three structures, three ledgers; the only common line: E&Y audits two of them and is about to audit the department that fails.

## REMAINING (write-phase only — narrowed to mirrors)
Agency press-release mirrors · Kiel dataset download · SIGAR precise sum (derived stands) · MAC/J6 award-notice verification.


---

# PASS 10.18 — USER-FEE LEDGER COMPLETE · BPA (2026-12-02)

### FINDING 10.18.1 — The fee layer, itemized [S — FY2025 Analytical Perspectives primary + ACUS]
- **FY2025: offsetting receipts $1,577B — $1,202B intragovernmental + $375B from the public (proprietary $358B · governmental $17B).** FY2026 estimate: $1,670B ($1,283B + $387B). FY2024 actual: $1,526B ($1,153B + $373B).
- Composition (Table 19 of the Analytical Perspectives, S-grade listing): deposited in receipt accounts — **Medicare premiums · OCS rents/bonuses/royalties · immigration fees · spectrum auction/relocation/licenses · all other user charges**; credited to spending accounts — USPS postage · **TVA and BPA energy sales** · deposit insurance · **federal-employee health-benefit contributions** · crop insurance · commissary surcharge · patent/trademark fees · TSA security fees · flood premiums; other collections — CCC commodity flows, SSI state collections, interest received from credit financing accounts, GSE guarantee fees, student-loan negative subsidies/re-estimates.
- Fee-funded agencies documented: USCIS (~97% fee-funded), USPTO (fully), FCC/SEC/NRC/FERC (regulatory fees); FDA ~$3B user fees ≈ half its budget (PDUFA family, 1992–present; NCBI S); broadest ACUS/Reg Review measure: **$571.6B collected 2022 — 3× the 2002 level**.
- RECEIPTS JOURNAL — FINAL STATE: taxes $5.4T · tariffs ~$195–210B · fees/charges $375–572B · premiums $154.8B · royalties $14.6B · spectrum $258B lifetime · forfeitures $5.5B/yr · seigniorage ~$107M · Fed remittances (suspended). Every stream named, graded, and sourced.

### FINDING 10.18.2 — BPA: the fourth corporation ledger [A/S — QBR + press releases]
- $4.72B operating revenue (2022); **FY2025: net revenues $74M (above target; $211M below forecast); FY2026: net revenues $460M ($49M below target — court-ordered salmon spill + weak water year); record $1.08B FY2025 capital execution; reserves $489M.**
- **42nd consecutive annual Treasury payment (FY2025 $1.2B; ~$36.6B cumulative since 1984; $885.4M principal/$258.7M interest/$54.3M other);** ratings Aa2/AA/AA- stable; RCD2 refinancing preserved $1.636B of Treasury borrowing authority; fish & wildlife >$1B FY2025 (mostly foregone power revenue); FRP surcharge triggers documented (rate-mechanism texture).
- THE CORPORATION SET COMPLETE (ch. 29): **USPS −$9.0B · TVA +$1.36B · BPA +$74–460M · Amtrak −$1.76B GAAP** — four self-funded federal businesses, four structures; the pattern: the ones Congress leaves alone (TVA/BPA) run surpluses; the ones Congress runs (USPS mandates, Amtrak routes, Fannie conservatorship) don't. The variable is the legislature, documented across all four.

## REMAINING (write-phase only — unchanged, narrowed)
Agency press-release mirrors · Kiel dataset download · SIGAR precise sum (derived stands) · MAC/J6 award-notice verification.


---

# PASS 10.19 — IG VACANCY HEADCOUNT · SIGAR BUDGET TEXTURE (2026-12-02)

### FINDING 10.19.1 — The watchdog bench, current count [NA-host data from CIGIE's own list, corroborated]
- **27 of 72 federal IG leadership posts VACANT (CIGIE list, as of 2026-08-29; FederalHiringData compilation).** Eight vacancies — Interior · State · HUD · EPA · Transportation · Energy · Education · OPM — at **579 days**, dating to **2025-01-27** (the evening of the mass-firing announcement).
- **Staffing decline: 17 OIGs comparable across OPM data series lost 1,787 employees (18.0%) from December 2024 to May 2026** (9,940 → 8,153) — the layer beneath the leadership vacancies, documented separately.
- oversight.gov maintains a standing vacancies page (trend series present but ambiguous in rendering — cite only the 27/72 + 18% + 579-day figures).
- BOOK USE: ch. 2 headcount box — "the audit army is itself down a battalion": 27/72 posts vacant, 8 for 579 days, and 18% fewer staff — while the audited money grew by trillions. Both facts, one paragraph.

### FINDING 10.19.2 — SIGAR: structure and texture addendum [S — quarterly reports primary]
- Category splits as of 2021-03-31 (S): $88.32B security (incl. $4.60B counternarcotics) · $36.03B governance/development · $4.14B humanitarian · $15.91B oversight/operations ($8.97B counternarcotics crosscut).
- APPS (Afghan Personnel & Pay System): $50.2M spent building the payroll system designed to kill ghost salaries ($35.8M build + $14.4M sustainment) — the fix that cost more than many of the frauds it prevented (texture for ch. 25).
- Leahy Laws report (93-member bipartisan request); $787.4M women's programs; CTF untracked costs ("no requirement to track").
- **SIGAR budget: FY2021 $54.9M confirmed again (April 30, 2021 QR); no official lifetime total exists anywhere — the derived ≈$800M class (9.16.2) stands as the book's honest figure with method printed.**
- Interactive quarterly reports remain live at sigar.mil (2023–2025 captures) + MWI final-report archive — preservation status logged for the companion repo.

## REMAINING (write-phase only — unchanged)
Agency press-release mirrors · Kiel dataset download · MAC/J6 award-notice verification.


---

# PASS 10.20 — BTFP COMPLETE · THE MODERN PLUG MEASURED (2026-12-02)

### FINDING 10.20.1 — Bank Term Funding Program: the crisis ledger, closed [S — Fed combined statements + 13(3) report + FEDS paper]
- **Scale: 9,812 loans (412 tests); $759.6B cumulative originations (incl. refinancings); gross flows averaged $14.3B/week, peaked $78.4B (week of Jan 15, 2024); 1,804 borrower institutions (avg 5.4 loans each, 4.0 refinanced); avg loan $80.7M; avg rate 5.02%; avg term 327 days.**
- **Lifecycle: launched 2023-03-12/13 (13(3), unanimous "unusual and exigent" finding, Treasury approval); ESF $25B credit backstop (never tapped); rate-floor fix 2024-01-24 after arbitrage borrowing; origination closed 2024-03-11; peak outstanding $168B (Feb 2024); final loan repaid 2025-03-11; loan-level data released 2025-03-12 (statutory); no losses — zero loans 90+ days past due, no credit-loss allowance.**
- **Revenue: $8.859B interest/fees through Oct 31, 2024 ($4,917M FY2024 + $4,128M FY2023); PPPLF tail: $10M/$26M.**
- Distribution texture: CARES-era facilities' Treasury non-controlling interests distributed earnings to Treasury (Main Street $870M in 2023; MLF/TALF II dissolved 2024).
- BOOK USE: ch. 15 — the emergency-lending ledger that WORKED: collateralized, recourse, disclosed after one year, profitable, closed. The contrast with the deferred asset (same years, same institution): the 13(3) book made money; the monetary book lost it.

### FINDING 10.20.2 — The modern plug, measured [official rendering, NA-host of fiscal.treasury.gov]
- **Statement of Changes in Cash Balance (FY2024): "All other reconciling items" = $79.8B (FY2023: $53.9B); non-budget flows $973.6B; ending cash $1,177.7B.** The FY2025 statement's corresponding line not yet captured (non-budget flows $840.4B logged earlier).
- LINEAGE LOCKED (ch. 13): 1998 "$24B plug" (T-AIMD-99-131) → 2003/2005 plugs ($24.5B/$4.3B) → "hundreds of billions unmatched" (2007–2017) → today's "all other reconciling items" (~$54–80B/yr). The name changed; the plug persists.
- FY2025 MTS confirmed again (Reuters S-grade rendering): receipts $5.235T · outlays $7.010T · deficit $1.775T · record customs $195B (+$118B) · record September surplus $198B.
- FY2026 final (NA rendering quoting MTS): receipts $5.40T · outlays $7.40T · deficit $1,992.5B — matches CBO MBR 61986.

## REMAINING (write-phase only — unchanged)
Agency press-release mirrors · Kiel dataset download · SIGAR precise sum (derived stands) · MAC/J6 award-notice verification · FY2025 "other reconciling items" exact line (pull with the FY2025 statement PDF).


---

# PASS 10.21–10.22 — ZOMBIE SERIES CLOSED · MAC/J6 NEGATIVE-VERIFIED · SHADOW APPROPRIATIONS (2026-12-02)

### FINDING 10.21.1 — The zombie ledger: complete official series [S — CBO primaries]
- **CBO series (pubs 61543/62551 + 2022 report): FY2022 $461B / 1,118 expired appropriations · FY2024 $516B · FY2025 $500B / 1,326 expired (457 of them carrying the money; 23 laws = $450B of the total) · FY2026 $494B / 512 expired authorizations.**
- History: FY2005 $170B = ~40% of non-defense discretionary · FY2017 $648B · FY2018 $340B. The 2026 count drops because some authorizations were renewed — the series moves with reauthorizations, not spending.
- Legal mechanics (CRS R46497, A): expired authorizations violate congressional RULES, not law — the appropriation itself "carries its own authorization" (Comptroller General) — with narrow statutory exceptions (DOE Organization Act §660; Foreign Assistance Act 1971).
- The defense (CBPP 2016, attributed): the underlying program statutes remain in force; only the funding-amount clauses expired; sunset-machinery proposals = "more brinkmanship." The offense (Lankford "Federal Fumbles"; McMorris Rodgers USA Act; Ramaswamy's DOGE framing of "$516B"): oversight skipped, autopilot money. Both printed; no adopted theory.
- BOOK USE: ch. 31 capstone — roughly one-fifth of discretionary spending flows each year through authorizations last examined years or decades ago; the perverse incentive documented: the bigger the zombie, the less Congress looks at it.

### FINDING 10.21.2 — MAC/J6: closed by negative verification [U → RESOLVED-NEGATIVE]
- **Four attempts over four passes; NO "Palantir $1B+ CMS J6 MAC modernization award" exists in any retrievable record.** The documented J6 line instead: the A/B MAC Jurisdiction 6 contract (NGS award ~$433M/7yr, 2020, WPS protest dismissed); the 26% single-entity / 40% affiliate workload caps (COFC 2018, NGS v. HHS); the MMA 2003 mandate replacing fiscal intermediaries with competitively procured MACs; Palantir's verified federal health footprint is the FOUNDRY/data-plumbing layer (10.15.1) — not the MAC claims-processing book.
- PROTOCOL ENTRY: an attractive, widely-circulated claim tested to destruction rather than printed. The log now contains the evidence for its absence; the book will never carry it.

### FINDING 10.21.3 — Shadow appropriations: private money, public functions [A — Just Security, 2026-07-22]
- Documented pattern (attributed to the administration by the source; facts itemized): corporate donations funding White House ballroom construction; the Qatar-gifted Boeing 747-8; **$130M in privately donated funds paying service members during a shutdown**; each arrangement moves money into public functions without an appropriation — alleged violations "in letter or in spirit" of the Miscellaneous Receipts Act (31 U.S.C. §3302 — the same statute that keeps USF outside, per GAO-05-151; the irony is structural).
- BOOK USE: ch. 6/15/31 — a third shadow pipeline: (1) tax expenditures $2.0–2.2T, (2) USF $5–8B/yr, (3) private/foreign shadow appropriations (unquantified; the class is documented even where the sum is not).

### FINDING 10.21.4 — SBIR: the lapse-and-rescue cycle, live [S/A — JD Supra B + UW S-grade]
- $81B+ since 1982 / 34,000+ small businesses; authorization lapsed 2025-09-30 (new awards frozen across agencies — agencies "greatly reduced opportunities"); **S.3971 reauthorizes through 2031 (signed 2026-04; five-year term = longest ever) with security screening, proposal caps, and a "strategic breakthrough" award tier**; the signing was conditioned on the SAVE Act passing first (documented; attribution).
- BOOK USE: ch. 31 — the zombie ledger's working repair mechanism exists; it just has to be used, one program at a time.

## REMAINING (write-phase only — narrowed to mirrors and one sum)
Agency press-release mirrors · Kiel dataset download · SIGAR precise sum (derived stands).


---

# PASS 11.1 — THE CANONICAL LEDGER BUILT (2026-12-02)

### FINDING 11.1.1 — FY2026 IN-side composition: official and final [A — MTS Sept 2026, Treasury primary]
- **Individual income $2,845.5B (52.7%; gross $3,186.8B − refunds $341.3B; withheld $2,027.1B vs. non-withheld $1,159.7B gross) · Social insurance $1,812.3B (33.5%; employment/general $1,754.3B = off-budget $1,341.5B + on-budget $412.8B; UI $49.1B; other $8.4B) · Corporate $381.4B (7.1%; gross $442.9B − refunds $61.5B [+79% YoY]) · Customs $173.2B net (gross $317.8B − refunds $144.6B [~$130B IEEPA post-SCOTUS per CBO]) · Excise $106.0B · Miscellaneous $46.7B · Estate/gift $38.7B. Total $5,403.3B — matches to the million.**
- FRED series corroborates monthly (S). CBO MBR 61986 explains the corporate fall (−$70B, OBBBA expensing) and customs (refunds).

### FINDING 11.1.2 — ARTIFACT BUILT: "THE BOOKS — The Canonical In/Out Ledger" (V00T-the-books-in-out-ledger.md)
- **The three matching identities balance:** (I) Receipts + borrowing = outlays ($5,403.3B + $1,992.5B = $7,395.8B); (II) Gross outlays − offsets = net ($9,306.7B − $1,910.9B); (III) Deficit + nonmarketable growth = debt growth (+$2.53T → $40.17T).
- **IN ledger:** every source itemized to public money ≈ $5.9T + borrowing $1,992.5B; gross→refunds→net per line; overlap noted honestly.
- **OUT ledger:** function totals (T9 closed) → instrument chains (contract/grant/direct/loan/insurance/salary/interest/refund/judgment/subsidy) → stage-by-stage with trail-break flags inline.
- **Gap Register: 17 gaps, each sized, located, graded, statused** (classified, OTAs, unlinked $1.3T, subawards, intragov, plug, tax expenditures, USF, shadow appropriations, land, BTC, zombies, state/local, data quality, DOD 90-day, Fed deferred asset, the disclaimer itself).
- **Anomaly Log: 10 flags** led by the tariff boomerang ($317.8B in, $144.6B back).
- **The Screens:** mapped to every ledger line with OIG/GAO precedent.

## SELF-IMPROVEMENT RECORD
- The ledger document answers the user's test literally: In= / Out= / every step / zero unflagged gaps. The remaining "gaps" are not absences of documentation but documented walls — each carries its size, grade, and the fix currently pending in Congress.
- FY2026 customs gross/net split now quantifies the biggest single money-in/money-out reversal in the corpus.

## REMAINING (write-phase only — unchanged)
Agency press-release mirrors · Kiel dataset download · SIGAR precise sum (derived stands).


---

# PASS 11.2 — ANOMALY A-1 INVESTIGATED FROM ALL ANGLES · MISC RECEIPTS · FCA DEPOSITS (2026-12-02)

### FINDING 11.2.1 — The tariff boomerang, complete [A/S chain — SCOTUS → CIT → CBP → 10-Qs → distributional analyses]
- **Law: Learning Resources, Inc. v. Trump, 607 U.S. ___ (2026-02-20, 6-3, Barrett): IEEPA never authorized tariffs; duties void from inception; collection ceased 2026-02-24. Universe: ~$166B from 330,000 importers on 53M entries (2025-02-04 → 2026-02-24).**
- **Remedy fight: CIT (Judge Eaton) 2026-03-04 ordered automatic reliquidation for ALL importers; the government appealed its own refund obligation 2026-06-02 (scope fight: CIT says everyone; DOJ says only litigants).**
- **Machinery: CBP CAPE portal — Phase 1 (2026-04-20; 63% of entries), Phase 2 (June 29; reconciliation), Phase 3 (Oct 6; CIT-litigants only); ACH-only; importer-of-record or 4811-notify only; attorneys cannot file. CBP status (Aug 4, 2026): 75k+ declarations; 25.1M entries validated; 17.69M reliquidated; ~$128.68B accepted; ~$100B certified to Treasury; 5.02M entries failed validation (1-in-6); ~$1.7B stuck on missing bank registrations; first refunds ~May 11.**
- **Winners (named, 10-Q grade): Amazon $640M (Q2-2026); UPS ~$500M (filing; receivables from customers noted); Electrolux recognized.**
- **Losers (documented): consumers — pass-through near-total in the literature; >$1,000/family/yr at peak; refunds legally flow only to importers of record; CAP analysis (A-grade, attributed): ~$35B of the first $115B may reach ~234k small importers (~$149k each) vs. ~$426k each they paid; DDU consumers ARE the importer-of-record but lack ACE access — their refunds go unclaimed; consumer class actions only exploratory. No obligation to pass refunds through (Costco/FedEx hints only).**
- **The sequel: Section 122 surcharge (10% global, invoked within hours of the ruling; 150-day statutory limit) — struck by CIT 2026-05-07 (Oregon v. Trump / Burlap & Barrel; permanent injunction + refunds). Applied tariff rate: 11.8% (2026) vs. 1.5% (2022) even after all refunds.**
- **FY2026 ledger entries (already logged): customs gross $317.8B − refunds $144.6B = net $173.2B; ~$130B of the refunds were IEEPA (CBO).**
- BOOK VERDICT: A-1 remains a flagged anomaly with every angle documented: legal, accounting, mechanical, distributional, and the residue. The citizen-audit lens: a $166B in-and-out inside 13 months, with the giveback routed to corporations and the take borne by households — each step court-documented.

### FINDING 11.2.2 — Miscellaneous receipts: the composition [S — FY2025 Combined Statement primary]
- **FY2025 miscellaneous receipts $47.9B (FY2026: $46.7B): fees for permits and licenses · fines, penalties, forfeitures · interest and dividends · rentals · royalties · sale of Government property** — plus gifts (retention-authority rules documented: no-agency gift authority → GSA reporting; gifts with expectation of performance require express statutory authority).
- **FY2025 Combined Statement PDF (fiscaldata.treasury.gov .../cs2025/2025_cs-final.pdf) = the primary "Part One/Two/Three" checkbook document** — receipts detail, outlays by account, fund balances. Logged for ch. 8/34 + repo.
- FAST Book 3090–3300 codes give the line-item grain (court-cost recoveries, juror/witness fees, contractor recoveries, recovery of payments based on fraudulent claims, airline penalties...).

### FINDING 11.2.3 — FCA recoveries: where the clawback lands [A — statute + DOJ structure]
- Default rule: 31 U.S.C. §3302 miscellaneous receipts to the General Fund; agency retention only with statutory authority; HHS fraud recoveries offset to program accounts; **relator share 15–30% (§3730(d)); treble damages + per-claim penalties $14,308–$28,619 (2025 inflation-adjusted); reduced to 2× for timely self-disclosure; criminal FCA (18 U.S.C. §287) runs in parallel (specific-intent split among circuits documented).**
- WilmerHale Year-in-Review (B, primary-linked) confirms DOD FY2025 line (~$600M+, "six-fold increase"; Raytheon/L3/Lockheed items as logged).
- RECEIPTS JOURNAL treatment locked: FCA recoveries appear as either miscellaneous receipts or program offsets depending on statute — a classification the book states, not blurs.

## REMAINING (write-phase only — unchanged)
Agency press-release mirrors · Kiel dataset download · SIGAR precise sum (derived stands).


---

# PASS 11.3 — THE IN-LEDGER NEGATIVE · ANOMALY A-2 TRIPLE-DOCUMENTED · DNP FY2026 (2026-12-02)

### FINDING 11.3.1 — Money that never came in: the unclaimed-credit ledger [A/S — TPC + Chicago Fed + IRS researchers]
- **EITC: ~80% of eligible tax units claim (~85% of potential dollars); ~5M eligible non-claimants; ~$7B/yr unclaimed (TIGTA via Tax Policy Center). Range: >$4B (Chicago Fed conservative) to >$11B (avg unclaimed ~$1,500 × non-claimants).**
- **Two-thirds of non-claimants never file at all.** Among the POOREST eligible families, perhaps HALF don't claim. CTC: ~2.3M children in families that missed advance payments (2021).
- Profile (IRS researchers): rural · self-employed · disability/child disability · no qualifying child · limited English · grandparents raising grandchildren · recently divorced/unemployed.
- IN-LEDGER NEGATIVE, TOTALED: EITC $7–11B/yr unclaimed + refunds reverting ~$1B+/yr + CTC/ACTC non-takeup — money Congress voted OUT that never went OUT, running in the billions annually while the government reports a 32.7% improper rate on the claims that do arrive. The machine audits the claims; nobody searches for the missing claimants.
- BOOK USE: ch. 33/35 — the ledger has a hole on BOTH sides: fraud on one, non-participation on the other; both are measured; only one has an enforcement apparatus.

### FINDING 11.3.2 — ANOMALY A-2, investigated from all three angles [A/S — GAO testimony + DOWIG-2026-105 primary]
- **ANGLE 1 (the figures): Bagdoyan, GAO testimony (2025-06-04), verbatim: "we did notice that DoD reported the same figure of $2.4 billion for two consecutive fiscal years. So that raises some questions about the reliability of what's been reported."** Context: confirmed fraud = adjudicated only; excludes settlements; "a small fraction" of exposure.
- **ANGLE 2 (the dashboard): DOWIG-2026-105 (2026-07-31, oversight.gov PRIMARY): PaymentAccuracy.gov MISLABELED programs in BOTH directions — MOCAS and ODO-DTS shown compliant when the estimates were unreliable; NERP and RTS shown non-compliant when one never produced a risk assessment and the other was compliant. GAO relies on this dashboard in testimony. OMB began corrections only after the OIG flagged it.**
- **ANGLE 3 (the universes): the same audit: DFAS built "universes of payment transactions" from SUMMARY disbursement totals, not detailed transactions — three of six programs' estimates unreliable on that ground alone; PIIA noncompliance (rates 11–13% on travel-pay programs vs. the 10% ceiling); $241.7B tested / $2.1B improper / 0.87% overall.**
- Supporting texture: DCIS 1,864 open investigations (478 procurement fraud); $3B recovered Oct 2024–Mar 2025 alone (Mayo testimony); DOL's parallel fight with its own OIG over whether pandemic-era programs must still be reported (DOL OIG FY2025 PIIA report, oig.dol.gov primary); FECA $4.0B outlays / $109.8M improper (2.7%).
- **BOOK VERDICT: the largest department's fraud/improper-payment numbers fail at the figure layer, the dashboard layer, and the data layer simultaneously — the anomaly A-2 investigation is complete, documented from every angle, all primary-sourced.**

### FINDING 11.3.3 — Do Not Pay: the FY2026 step-change [S — Treasury press release, 2026-10-06]
- **FY2026: ~99% of federal programs can now access all DNP data sources for which they are legally authorized — a MORE-THAN-TWENTYFOLD expansion of reach; nine new datasets added (OpenCorporates company registrations, select SSA Numident verification, Federal Audit Clearinghouse grantee-audit findings, expanded PARIS state screenings, among others).**
- The trajectory: $652.7M (FY2023) → $4B+ (FY2024) → $11.7B (FY2025) → near-universal coverage (FY2026). The plumbing the book's Part IV teaches citizens to use is now the same plumbing the government itself finally scaled.

## REMAINING (write-phase only — unchanged)
Agency press-release mirrors · Kiel dataset download · SIGAR precise sum (derived stands).


---

# PASS 11.4 — PARTICIPATION-GAP LEDGER CLOSED · A-4 MECHANISM · API WALL (2026-12-02)

### FINDING 11.4.1 — The unclaimed-benefits ledger, totaled [S/A — USDA/Census + Urban Institute + NCOA + CalEITC study]
- **Aggregate: ~$60B/yr in government benefits go unclaimed by eligible people (Benefits Data Trust / Code for America, widely cited). Component band:** SNAP $12.5–13B/yr (1-in-6 eligible non-participants, USDA/Census S; mRelief/CFA) · EITC $7–11B (11.3.1) · SSI: 40% of eligible seniors (3.6M people; ~$6.6k/yr avg) · Medicare Savings Programs 49% · Part D Extra Help ~2M unenrolled ($5.2k/yr avg class) · LIHEAP ~16–19% of eligible households · TANF reaches 40–50% · veterans' SNAP participation ~25% below prediction · senior SNAP 41–48%.
- **The filing-rate finding (California study, A): 85% of unclaimed ARPA CTC among SNAP/TANF families came from households earning <$10,000 that didn't file — the lowest-income households are the least reached, by mechanism design (filing), not by fraud.**
- The fix is documented: administrative-burden reduction → 37% participation increase over 16 years (Georgetown Better Government Lab); AI "benefit stacking" (Link Health/mRelief/Code for America) is the emerging tool; SNAP's own $1.03B geolocation failures (POGO) and 14-page applications are the documented friction.
- **IN-LEDGER NEGATIVE — FINAL: ~$60B/yr of voted money never reaches an eligible recipient, in the same size class as the $186B/yr improper-payments ledger. One has a full enforcement apparatus; the other has nonprofit screeners and a 3-minute screener app. That asymmetry is the finding.**

### FINDING 11.4.2 — ANOMALY A-4: mechanism documented [S — DSCA SAMM log primary]
- The BPC misstatement pattern now has a documented machine: BPC funds transfer to the FMS Trust Fund (Policy Memo 24-36 decoupling), cases reconcile via **Prior Year Adjustment (PYA) requests** — SAMM C15.6.3.1 "Reconciling Balances," C16.4.20 "Closure of BPC cases"; the PYA request form was revised again 2026-11-06 (Memo 26-76). Money "spent at transfer," trued up years later, per case — the $12.4B/$18.9B figures are the same machine at statement scale. The precise restatement journal entry remains a write-phase pull; the mechanism no longer does.
- Related texture: FY2026 NDAA §1202 gave Section 333 BPC programs cross-fiscal-year authority (Memo 26-22, 2026-03-09) — the pipeline's legal plumbing keeps being patched case-by-case.

### WALL LOGGED
- `/api/v2/federal_accounts/` (both bare and parameterized): fetch-tool "internal error." WORKAROUND: account-level demo deferred to writing phase; agency-level live pull (9.10.1) stands as the ground truth. Endpoint documented in API docs (Phase 0).


---

# PASS 11.5 — TAX-GAP DECOMPOSITION · NONFILER LEDGER · WHO-PAYS LAYER (2026-12-02)

### FINDING 11.5.1 — The tax gap, fully decomposed [S/A — IRS Pub 5869 + BPC explainer]
- **TY2022 gross tax gap $696B (VCR 85.0%; net $606B): nonfiling $63B (9%) · underreporting $539B (77%) · underpayment $94B (14%). By tax: individual $514B · employment $127B · corporate $50B · estate $5B.**
- The visibility gradient: wages/withholding ~1% misreported; no-information income 55–57% misreported. **Sole-proprietor income: $117B income tax + $71B self-employment tax = $188B (27% of the entire gap)** — the single largest hole is the income nobody else reports.
- Series: $450B (TY2006) → $441B (11-13) → $496B (14-16) → $540B proj (17-19) → $601B (2020) → $688B (2021) → $696B (2022).
- **DATA-LAG FLAG: as of Nov 2026, TY2022 is still the newest official estimate; the fall 2025 release was DELAYED.** The in-ledger's biggest hole is measured on a four-year lag — itself a finding for ch. 33.

### FINDING 11.5.2 — The high-income nonfiler ledger [A/S — TIGTA 2020-30-015 + Reuters]
- **TIGTA: 879,415 high-income nonfilers (TY2014–16) with $45.7B estimated tax due; 369,180 never worked ($20.8B); 510,235 parked in unworked inventory ($24.9B); 37,217 shelved ($3.2B); the top 100 owed $9.9B; 49,733 repeat nonfilers owed $7.1B.** Working the 369,180 would have yielded ~$9.3B (TIGTA outcome measure).
- The restart: 2024-02 — IRS began mailing 125,000 non-filing notices (25,000 with income >$1M; 100,000 at $400k–$1M) after IRA funding; "financial activity" >$100B.
- BOOK USE: the in-ledger hole with names and addresses — the government KNOWS who owes (third-party data exists: W-2s, 1099s) and the inventory sat unworked for years; enforcement is a budget line, not a law problem.

### FINDING 11.5.3 — The who-pays layer [A — Tax Foundation TY2022 data + Treasury distribution + AIER]
- **Top 1% (AGI ≥$663k): 22.4% of AGI; 40.4% of individual income taxes paid ($864B — more than the bottom 90% combined at $599B); avg rate 26.1% (23.1% per credits-adjusted rendering — band flagged). Top 50% pay 97.1%; bottom 50% pay 3.0% (avg rate 3.7%; ~1/3 of bottom-half filers pay zero income tax).**
- Transfer-to-tax ratio (AIER/Hodge): lowest quintile receives $68.17 per $1 paid · top 1% receives $0.04 per $1.
- Effective-rate dispersion at the top (Budget Lab, S): top-1% ETRs run 3%–45%; closing statutory-to-effective gaps = $560B/2026.
- BOOK USE: ch. 35 — "where IN comes from" has a class anatomy: concentrated at the top for income tax, flat for payroll, regressive for excise; and the out-ledger returns 68:1 to the bottom quintile. The two ledgers are one system viewed from either end.

### FINDING 11.5.4 — ULO/UDO: registered, total open [B — Deloitte]
- Federal grants+contracts ≈ $3.2T (FY2024, Deloitte white paper A-grade firm); agencies manage "thousands to millions" of unliquidated obligations and undelivered orders with spreadsheets, mass emails, and ERP extracts — the process texture for the close-out chain.
- **Government-wide UDO dollar total: NOT pinned (0-result across attempts); registered as a write-phase pull from the FY2025 CFS Statement of Budgetary Resources universe (all-agency UDO sums).**

## REMAINING (write-phase only)
Agency press-release mirrors · Kiel dataset download · SIGAR precise sum (derived stands) · Gov-wide UDO total (pull from CFS SBR) · FY2025 "other reconciling items" line.


---

# PASS 11.6 — THE STATE-LEVEL LEDGER · GEO-CODING ANOMALY · G-18 (2026-12-02)

### FINDING 11.6.1 — The state view: discontinued, then distorted [S — Census primary + USAFacts A + Higgins method]
- **CFFR officially TERMINATED effective the FY2012 budget (Census, S): "elimination of the Consolidated Federal Funds Report... and the annual Federal Aid to States Report." Last edition: FY2010 ($3.3T direct + $1.8T assistance across 8 categories).** ERS Federal Funds discontinued ("data no longer available"); Pew's 2014 reconstruction ($3.1T FY2013) remains the last independent whole-of-view. G-13 upgraded: the official state/county map has been dead for 15 years.
- **Current state totals (FY2025, USAspending-derived): national median $13,409 per resident; California $486B ($12,344/res — 8% below median); per-capita spread Alaska $25,027 vs. Utah $7,875.**
- **FY2025 balance of payments (USAFacts, A): 15 net-payer states — CA −$190B · NY −$91B · TX −$69B; VA +$110B · AL +$54B · AZ +$45B; per-capita: MA −$8,047; AK +$16,954 · NM +$15,824 · DC +$12,975 · WV +$12,712.**
- Foreign-aid texture: FY2025 obligations $48.3B ($16.4B USAID — the 88% first-eight-month crash documented from USAspending by Devex, B).

### FINDING 11.6.2 — ANOMALY A-13: the Medicare geo-coding distortion [A-grade method, documented reconciliation]
- **USAspending records $87.9B of Medicare (listings 93.773/774/770, recipient location) to NORTH DAKOTA; enrollment-based share implies $2.6B. Recorded Medicare "doubled" $578B (FY2014) → $1,164B (FY2025); its largest state line moved Pennsylvania → Minnesota.**
- Mechanism (documented): MAC/JV booking geography — claims dollars are recorded where the payment contractor sits, not where the patient or provider is. The state-level trail isn't just missing (G-4/G-13); in the largest program it's systematically FALSE at the state line — a citizen auditor following the money to "North Dakota" would be following an artifact.
- BOOK USE: ch. 11 capstone anomaly — the deepest documented failure of the "where exactly" question; pairs with POGO's 74%-untrackable finding (the trail is dark AND the light that exists points wrong).

### FINDING 11.6.3 — G-18: the untagged appropriation [A — Zenodo "Detention Money" dataset]
- **P.L. 119-21 §90003 appropriated $45B for detention (July 2025). USAspending carries NO disaster/emergency fund code for that law — "the FY2026 federal-accounts list contains no Sec. 90003-identifiable account" — so award-level data cannot trace the money to its statutory purpose.** The researchers' documented fallback: track 88 awards by operator/net-obligations ratio against the $45B (burn-rate series).
- THE GAP-GENERALIZED: when Congress appropriates outside the standardized fund-code table, the award pipeline goes dark BY DESIGN of the tagging layer. New gap-register entry; new screen: reconcile every large appropriation against the fund-code list (the citizen-audit catches what the portal can't display).

### TOOLS
- **Apify "US Government Data" MCP server (B): usgov_get_agency_profile / usgov_list_agencies / usgov_search_awards / usgov_get_spending_breakdown** — ready-made interface over the USAspending API; logged for ch. 23 companion repo.
- Sample award-record texture: Palantir USG — Army Vantage SaaS, $103.4M (award CONT_AWD_W519TC25C0008, via voidly's citable mirror of USAspending) — the citable-record pattern the book teaches.
- CFS statements PDF: wall re-logged (fiscal.treasury.gov main statements doc — internal error again; per-note route remains the workaround; FY2025 "other reconciling items" line still queued).

## GAP REGISTER NOW: 18 entries · ANOMALY LOG: 13 · ledgers: in ✓ out ✓ negative ✓ state ✓


---

# PASS 11.7 — UDO PIN CLOSED ($1,994.2B) · FRUSG ROUTE · SBR TEXTURE (2026-12-02)

### FINDING 11.7.1 — The undelivered-orders mountain: official [S/A — FRUSG FY2024 primary]
- **"Total undelivered orders — unpaid: 1,994.2 (FY2024) / 1,830.0 (FY2023)" — $1,994.2B of obligations sitting undelivered at year-end** (Financial Report of the U.S. Government FY2024, fiscaldata.treasury.gov/static-data/published-reports/frusg/FRUSG_2024.pdf — the static-data URL is a WORKING route around the main-statements wall).
- Same commitments section: **GSE Senior Preferred Stock Purchase Agreements $254.1B** (the Fannie/Freddie backstop commitment carried on the CFS).
- Paid-in-advance UDO (prepayments for undelivered goods) is additional and was not captured in the excerpt — flagged; the all-agency sum would push the in-between higher.
- Context math: $1,994.2B unpaid UDO ≈ 27% of FY2024 net outlays obligated-but-not-completed at year-end — the ledger's largest "in-between" balance; the close-out chain (9.10.2) and the Septober surge (10.6.1) are its documented dynamics.
- BOOK USE: ch. 8 (anatomy) and the GAP-GENERAL: the money isn't only untraced after delivery — $2T is parked BEFORE delivery, in obligations whose completion the close-out data shows is often never verified.

### FINDING 11.7.2 — SBR-note texture (ch. 8/10) [S-grade agency AFRs + GAO checklist]
- USSGL crosswalk documented (480100/480200 UDO accounts; 490100/490200 delivered-order accounts; the full budgetary-entry grammar) — the plumbing the book teaches citizens to read.
- Agency-note pattern (EEOC FY2025: $26.4M UDO; OPM: $608M; State 2018: "Undelivered Orders Adjustment" as a budget-reconciliation line) — UDO appears in every AFR's SBR notes; aggregating them is a repo exercise (the citizens' audit computes its own government-wide UDO series).
- DOL 2011 hearing texture (govinfo S): UTF errors once made even the UDO population untestable — the same failure family as 11.3.2.

### WALL LOGGED
- FY2025 cash-statement HTML URL 404s (2024 pattern dead). WORKAROUND stands: per-note PDFs + FRUSG static-data PDFs.

## REMAINING (write-phase only)
Agency press-release mirrors · Kiel dataset download · SIGAR precise sum (derived stands) · FY2025 "other reconciling items" line (via FRUSG 2025 static-data URL at write) · paid-advance UDO all-agency sum · circular-flow estimate (no official figure located after repeated attempts — to be presented as a derived figure with method printed, or omitted).


---

# PASS 11.8 — FY2025 FINANCIAL REPORT PRIMARY · A-4 PARTIALLY RESOLVED · CIRCULAR FLOW CLOSED (2026-12-02)

### FINDING 11.8.1 — FY2025 FRUSG executive summary + MD&A, primary [S — fiscaldata.treasury.gov FRUSG_2025.pdf, full front-matter captured]
- **Balance sheet (2025-09-30): assets $6,042.6B · liabilities $47,778.8B · net position −$41,736.2B;** debt+interest payable $30,334.1B · benefits payable $15,472.2B · other liabilities $1,972.5B.
- **Net cost $7.3T = gross costs $8.1T − earned program revenues $752.2B + assumption-loss changes $18.6B; net operating cost $2,093.2B vs. budget deficit $1,775.4B (the $317.8B difference itemized: actuarial benefits accruals at VA/DOD/OPM, PP&E, advances, GSE non-cash revenue, credit-timing).**
- Department net-cost shares (Chart 2): **HHS 26% · SSA 23% · DOD 17% · interest 13% · VA 7% · Treasury 4% · USDA 3% · other 7%.**
- Asset detail: cash $1.2T (operating $871.9B) · inventory+related $504.2B · **loans receivable net $2.0T (incl. $96.4B FDIC receivership notes)** · PP&E $1.4T (**DoD = 70.2%**). Stewardship assets (parks, monuments) off-balance by standard.
- FY2025 drivers: Education −$269.3B (loan-subsidy re-estimates) · OPM −$275.1B (assumption gains) · VA +$50.2B (PACT Act; 4M+ new comp payments) · HHS +$148.1B · SSA +$125.2B (2.1M new OASI beneficiaries; 2.5% COLA) · DOD +$18.9B.
- Sustainability: 75-yr PV noninterest spending exceeds receipts by **$79.6T (+$6.9T YoY)**; SOSI gap $88.4T; debt/GDP 99% → 576% by 2100; fiscal gap 4.7% of GDP (delay to 2036 → 5.6%; 2046 → 6.9%).
- **Component opinions: 30 of 38 most significant entities clean.**
- Measure-difference set (both A-grade): FY2025 customs $210.3B (FRUSG accrual) vs. $195B (MTS cash); tax+other unearned revenues $5,244.6B (accrual) vs. $5,234.6B receipts (cash). MEASURE RULE applied — both printed with labels.
- Secretary's message (Bessent): 7%-of-GDP deficits inherited; 6.4%→5.9% improvement; "addiction to government spending" framing — ATTRIBUTED (the framing layer is itself documented; both parties' frames logged across the corpus).
- **NAMING CONVENTION SETTLED FROM PRIMARY: the FRUSG uses "Department of Defense" per statute, expressly citing EO 14347 and "ongoing legal determinations" — the book adopts this convention with a primary citation.**
- Debt-limit chronology: P.L. 118-5 (suspension through 2025-01-01) → extraordinary measures 2025-01-21 → OBBBA $41,104B (2025-07-04) → normal ops 2025-07-07; end-FY2025 subject-to-limit $37.5T.
- CY2025 workforce: ~68,000 hired / ~317,000 left (OPM via FRUSG — the DRP/admin-leave context reconfirmed at the primary).
- Note map for write pulls: **Note 1.V Corrections of Errors (DOD/SAA)** · Note 19 Collections & Refunds · Note 27 Disclosure Entities & Related Parties (GSEs) · Note 28 PPPs · Note 29 Subsequent Events.

### FINDING 11.8.2 — ANOMALY A-4, partially resolved [S — FRUSG primary]
- **"The government's net costs, assets, liabilities, and budget deficit were restated to correct errors as part of Department of Defense and Security Assistance Accounts efforts to improve financial reporting." (FRUSG MD&A, verbatim.)** A formal Corrections of Errors note exists (Note 1.V). The BPC $18.9B→$12.4B pair now has a documented restatement CONTEXT (DOD/SAA error corrections); the specific BPC journal entries remain a Note-1.V pull at write. Anomaly status: mechanism + restatement existence CONFIRMED; line-item entries queued.

### FINDING 11.8.3 — Circular-flow pin: CLOSED honestly [A — Tax Foundation distribution study]
- **No government recapture-rate estimate exists.** The documented loop measure is distributional: lowest-quintile families receive $5.28 in government spending per $1 of total taxes; middle $1.48; top quintile $0.25 (Tax Foundation, A). Redistribution totals >$2T/yr from the top 40% to the bottom 60%. BOOK TREATMENT: the "beyond" loop is presented as redistribution ratios (documented), with any recapture-rate arithmetic labeled derived-with-method.

## REMAINING (write-phase only — narrowed)
Agency press-release mirrors · Kiel dataset download · SIGAR precise sum (derived stands) · Note 1.V line items · FY2026 FRUSG front matter (when published, ~March 2027 — after book cutoff; the FY2026 accrual set carries from MTS).


---

# PASS 11.9 — RECEIVABLES LEDGER CLOSED · FRUSG PRECISION ADDITIONS (2026-12-02)

### FINDING 11.9.1 — The receivables ledger: what's owed TO the government [S/A — Treasury TROR primaries]
- **Series (TROR annual reports, fiscal.treasury.gov debt-management PDFs): FY2015 receivables $1.3T / delinquent $162.1B / collections $36.7B → FY2016 $1.4T / $180.7B / $32.8B → FY2022 $2.3T / $195.4B (84% >2 years delinquent) / collections $23.2B.** Latest official: FY2022 (series continues; FY2023–25 editions queued at write).
- The PCA collapse: private-collection-agency recoveries **$6.1B (FY2012) → $50.1M (2021) → $7.7M (2022)** after Education's CARES-era suspension — the private arm atrophied while Education then led all agencies in direct collections ($15.0B FY2015).
- FY2022 texture: the year's collections leader was ENERGY (+2,700% — SPR oil-sale proceeds); SEC +50% (Section 31 transaction fees).
- 2026 wave: ~450,000 SBA EIDL referrals (~$22.2B) entered the same machine (7.11.2/7.15.2); once cross-serviced, the agency loses the account (modifications, hardship — gone).
- TOP machine: $90B cumulative to federal+state agencies since 1996 (FY2017 state report); FY2022 TOP $5.2B.
- BOOK USE: ch. 33 — the mirror of the out-ledger: $195.4B officially delinquent (of which $173B is loan-program debt, student loans dominant), $1.7B stuck on missing bank accounts in CAPE, $117B student-loan defaults — the government's own accounts receivable is the least-audited ledger in the corpus: the TROR series itself stopped being quoted after FY2022 in public coverage.

### FINDING 11.9.2 — FY2025 FRUSG additions from the full front-matter pull [S — primary]
- **"As it has for the past 28 years, GAO issued a disclaimer" (MD&A) vs. GAO's "29th consecutive year" (GAO-26-108073)** — reconciliation: 29 audits FY1997–FY2025 inclusive = 28 elapsed years. Book phrase: "twenty-nine consecutive audits."
- **30 of 38 most significant entities clean (confirmed, OCR-resolved).** **HHS: disclaimers on its SOSI for 2021, 2022, 2023, 2024 AND 2025 (five straight)** — the health-sustainability statements can't be audited either.
- **167 federal consolidation entities feed the report.**
- Chart 1 (deficit vs. net operating cost, $B): 2021 2,775.6/3,094.9 · 2022 1,375.5/4,171.0 · 2023 1,695.2/3,417.2 · 2024 1,816.8/2,385.2 · 2025 1,775.4/2,093.2.
- Chart 3 (revenue composition, $B): individual+withholding 3,276.3/4,012.6/3,713.1/4,085.5/4,314.7 · corporate 456.2/530.1/368.2/534.9/478.4 · other 523.4/383.2/384.3/357.5/451.5 (2021–2025).
- **THE FRUSG'S OWN BACK PAGES contain the shadow ledger: "Other Information" — Tax Burden (p.194) · Tax Gap (p.195) · Tax Expenditures (p.195).** The second budget is officially discussed inside the first budget's annual report; nobody totals it there either.
- Secretary's message captured verbatim (A-14): "addiction to government spending... distorted the economy" framing; deficit/GDP 6.4→5.9%; CY-basis 1.6pp improvement claim; 3%-of-GDP benchmark as "attainable."
- DoD naming footnote captured verbatim (convention locked, primary-cited).
- DRP/admin-leave footnote confirmed in the primary (68k hired/317k left, CY2025, OPM-sourced).

## REMAINING (write-phase only — unchanged)
Agency press-release mirrors · Kiel dataset download · SIGAR precise sum (derived stands) · Note 1.V line items · TROR FY2023–25 editions · FRUSG Other-Information section pull (tax gap/expenditures as Treasury itself states them).


---

# PASS 11.10 — NOTE 1.V: A-4 FULLY CLOSED · SFFAS 59 · G-9 ITEMIZED (2026-12-02)

### FINDING 11.10.1 — ANOMALY A-4: RESOLVED with journal-scale numbers [S — FRUSG Note 1.V, primary]
- **"Restatements of FY 2024 amounts were made to correct errors at DOD and SAA. DOD's corrections of errors relate to PP&E and inventory... SAA corrections of errors related to the recognition of inventory and revenue. Corrections of errors resulted in restatements: 1) Statement of Net Cost — decrease to DOD and SAA net costs of $39.8B; 2) Balance Sheet — Inventory and Related Property, PP&E, and Advances from Others and Deferred Revenue; 3) Statement of Operations and Changes in Net Position — adjustment to beginning net position to correct errors affecting balances prior to FY 2024 of $194.7B; 4) Reconciliation of Net Operating Cost and Budget Deficit — corresponding changes; 5) Statement of Changes in Cash Balance — decrease the budget deficit by $16.0B."**
- A-4 STATUS: CLOSED. The BPC $18.9B/$12.4B pair sits inside a documented, formal, department-wide restatement whose pre-FY2024 tail alone is $194.7B — nearly ten times larger than the individual misstatement that triggered the thread.

### FINDING 11.10.2 — The standards layer: three gap-register upgrades [S — Note 1 primary]
- **SFFAS 59 (Accounting and Reporting of Government Land, July 2021): starting FY2026, land and permanent land rights are NO LONGER CAPITALIZED — previously capitalized amounts are REMOVED from the Balance Sheet; acreage/usage disclosures replace value.** G-10 upgraded from "absence" to "policy": the federal government has decided, by accounting standard, not to carry the value of one-third of the nation's land.
- **The classified wall is written into the standards: "Accounting standards allow certain presentations and disclosures to be modified, if needed, to prevent the disclosure of classified information."** G-1 upgraded: the black budget's opacity is sanctioned by FASAB implementation practice, not just statute.
- **SFFAS 48/50 (opening balances): DOD has "not declared full implementation yet; therefore, this standard continues to be partially implemented each year" — FY2025 beginning-net-position adjustment (−$19.1B) for DOD's continued SFFAS 48 implementation.** A decade of partial implementation, by the standard's own design ("available once per line item").
- Also: SFFAS 64 (new MD&A standard, effective FY2026); fiduciary assets off-balance by definition (Note 23); DM&R never accrued (RSI only); PBGC/FDIC valued under FASB inside the FASAB consolidation.

### FINDING 11.10.3 — G-9 itemized: the shadow appropriations, quantified [A — Just Security + CAP + Hill + Wikipedia(747) + CBS + factcheck]
- **Ballroom: ~$300M estimated; $200M+ pledged (factcheck NA-host); donations exceeded the $250M target (attributed); CAP's count $148M. Senate GOP texture (Hill, A): Tillis "tone-deaf"; Hawley: private donors, "make it public"; Sheehy/Paul alternative — authorize construction, NO federal funds.**
- **The 747: $400M gift, formally accepted by the Air Force (May 21, 2025); MOU July 7, 2025; retrofit funded by a $934M transfer FROM the LGM-35 Sentinel missile program (NYT via Wikipedia N7478D entry, A-host; officially classified inside the missile line; Secretary Meink confirmed the diversion to Congress).** The gift is free; the classified retrofit is a budget maneuver — a documented transfer between appropriations with no public line item.
- **$130M in private donations paid service members during the shutdown (Just Security, A).**
- **CAP's aggregate (A, fully attributed): $1.7B identified support (political ops $686.8M incl. Musk $389M · library $466M incl. the 747 · inaugural $55M · ballroom $148M · $360M+ Trump-family business payments) vs. ~$183B estimated benefits ($117B ex-outliers).** The attribution flags stay: benefit estimates are the think tank's modeling, not adjudicated facts.
- Library settlement flows: Meta $22M · Disney/ABC $15–16M · Paramount $16M; one fund dissolved with ~$63M unaccounted (Warren/Blumenthal/Stansbury bill pending; B-grade IBTimes); libraries operate under virtually no federal disclosure rules (CBS, A).
- **BALANCE ENTRY (Thai PBS Verify, NA): the viral "ballroom used state funds / military pay withheld" claim rated FALSE — the ballroom IS privately funded and pay was ordered regular. Both directions documented; the ledger stays honest about what the shadow layer is and is not.**

## GAP REGISTER: G-9 now carries an itemized floor (~$1B+ documented; CAP's $1.7B count attributed). REMAINING (write-phase only): press mirrors · Kiel download · SIGAR sum · TROR FY2023–25.


---

# PASS 11.11 — SINGLE-AWARD TRACE (WALKED-EXAMPLE GROUND TRUTH) · KIEL CLOSED (2026-12-02)

### FINDING 11.11.1 — One award, every hop, primary [A — FPDS ATOM feed, no key, fetched live]
- **W519TC25C0008 — PALANTIR USG INC, "ARMY VANTAGE DATA ANALYTICS PLATFORM":**
  - Origin: solicitation W519TC25RVANT; **sole-source ("ONLY ONE SOURCE-OTHER," FAR 6.302-1), 1 offer received; NOT COMPETED;** effective 2024-12-13; firm-fixed-price; commercial SaaS (PSC DA10; NAICS 513210 software publishers).
  - Obligation trail: P00001 (2025-04-22, $3,394,683.73 incremental funding) → P00010 (2025-07-21, $7,656,170.05 "FUNDING ONLY") → P00014 (2025-09-25, $1,890,072.15; funding office W56DRP PEO ENTERPRISE → W81MR8 USA CHIEF INFO OFFICE G6).
  - **Totals: obligated $103,418,555.90 (base+exercised); base+ALL-OPTIONS ceiling $459,089,307.** Completion 2025-12-15; closedStatus "N" (not closed at capture).
  - Recipient chain: PALANTIR USG INC (UEI HNN4F9JZWDY8, CAGE 51W88, Delaware corp, not small business) → **ultimate parent PALANTIR TECHNOLOGIES INC. (UEI FSY4LVSBGWB7)** — parent linkage is a record field.
  - Place of performance: Palo Alto, CA 94301 (Santa Clara County; CA-16).
  - **Entity data source: "E&Y"** — the incoming DoD group auditor is also the vendor-registry feed. (Both roles documented; no accusation implied — the fact is the fact.)
- METHODOLOGY: single anonymous GET against the public FPDS ATOM feed with the PIID as the query. No key. No login. The entire lifecycle of a half-billion-dollar ceiling from solicitation to close-out flag in one citizen-readable record.
- BOOK USE: ch. 21's walked example is now DEMONSTRATED, not hypothetical; the "$103.4M of $459M ceiling" pattern (obligated-to-ceiling ratio ≈ 22.5%) is the exact "total value vs. obligated" distinction DOGE's Wall of Receipts blurred (1.5.1) — one record teaches both.

### FINDING 11.11.2 — Kiel dataset: closed [B — official + mirrors]
- **Official: kielinstitut.de/research/topics/war-against-ukraine/ukraine-support-tracker/ → "Ukraine Support Tracker Data" publication (Release 31, 10/2026; publication 6453) — Excel download; filename pattern "...-Ukraine_Support_Tracker_Release_NN.xlsx" (sheets incl. "Bilateral assistance, main data").**
- Mirrors documented: a public GitHub analysis repo citing the tracker; a Kaggle copy (2023 snapshot); a third-party data explorer (Release 30). Repo instructions: official page first, mirrors for continuity.

## REMAINING (write-phase only — final list)
Agency press-release mirrors · SIGAR precise sum (derived stands) · TROR FY2023–25 editions · FRUSG Other-Information pages · Note 1.V line items (BPC entries) · paid-advance UDO all-agency sum.


---

# PASS 11.12 — RECIPIENT-BOOK TRACE · ONE-BID LEDGER CLOSED · IRS RECEIVABLES ANOMALY (2026-12-02)

### FINDING 11.12.1 — The recipient-book trace, live [A — FPDS ATOM, parent UEI query]
- **q=FSY4LVSBGWB7 returns the full Palantir Technologies parent book (feed navigation: 1,450+ records):** origin vehicle GS35F0086U (GSA/FAS IT Schedule, Nov 2007, multiple-award, usable by ALL agencies, ceiling $125k/$395k total); 2009 SOCOM delivery order H9222209F0093 ($1.21M total, closed by "FPDS_CLOSEOUT" 2020-04-20); 2011 SOCOM order H9222211F0185 ($259,974, TAS 97-0100 visible, closedStatus Y with closedBy/closedDate).
- **Treasury-account visibility inside award records:** the 2011 order shows TAS 97-0100 (Defense, operation & maintenance) — the funding-account hop is IN the public record.
- Entity-source texture: older FPDS records show **D&B** as entity data source; the newer USAspending-fed record (11.11.1) showed **E&Y** — the registry feeds change over time; both documented, no implication asserted.
- BOOK USE: ch. 21/23 — the beyond-leg demo: from parent UEI → vehicle → orders → TAS → close-out flags, all anonymous GETs. The "beyond" the government stopped publishing (CFFR, 2010) is reconstructable record-by-record by citizens.

### FINDING 11.12.2 — The one-bid ledger: measured and the fix abandoned [A — GAO-10-833 + OFPP record]
- **FY2005–2009: obligations on competed-with-one-offer contracts steady at ~13% of all obligations (12.5%/12.5%/13.9%/13.5%/13.3%); noncompetitive 35.6%→31.2%; of the noncompetitive sample, 57% cited "only one responsible source," 27% SBA 8(a) sole-source.** Miscoding: 18% (19/107), both directions; DOD data-rights lock-in documented as a structural cause ("limit—or even preclude the possibility of—competition").
- **The classification itself: CICA-amended OFPP Act requires one-offer procurements be recorded as "noncompetitive procurements using competitive procedures" — official admission that one bid is not competition.**
- **The fix's fate: GAO's recommendation CLOSED — NOT IMPLEMENTED (July 2017): "OFPP officials confirmed that they do not plan to issue guidance."** The remedy was formally abandoned; the one-bid share kept its ~13% plateau.
- BOOK USE: ch. 31 — of every contract dollar, roughly one in eight goes through a "competition" that drew a single offer; the category is named for what it is by statute; and the guidance that might have changed it was declined.

### FINDING 11.12.3 — ANOMALY A-16: the receivables mirage [A — IRS AFRs FY2024/25/26, transcribed + TIGTA 2026-3S0-045]
- **IRS gross delinquent receivables: FY2024 $312.988B → FY2025 $333.223B → FY2026 $339.398B (+$26.4B in two years). Estimated collectible share: 21.3% → 19.5% → 17.8% (a 3.5-point fall). Net receivables fell $31B — because the Section 965(h) transition-tax deferral ran off (85.5% of the net decline), NOT because of collections.**
- Collection inventory: 13.1M delinquent accounts / $211.5B owed (avg $16,132, +63% over FY2016); total unpaid assessments $540.3B (FY2025); Offers in Compromise acceptance 5,464/38,797 = 14.1% (decade low; 42.4% in FY2016).
- Combined overdue book: IRS tax delinquents $339.4B (FY2026) + non-tax delinquents $195.4B (TROR FY2022) ≈ **$535B class owed to the government, while ~$60B/yr in benefits goes unclaimed** — the two ledgers of what the government can't collect and can't deliver, each in the hundreds of billions.
- BOOK USE: ch. 33 — the receivables chapter's cautionary core: NET figures can improve while the GROSS problem worsens; the measure rule exists precisely for this.

## REMAINING (write-phase only — unchanged)
Agency press-release mirrors · SIGAR precise sum (derived stands) · TROR FY2023–25 editions · FRUSG Other-Information pages · Note 1.V BPC line items · paid-advance UDO all-agency sum.


---

# PASS 12.1 — RECEIVABLES PRIMARIES (IRS + TREASURY AFRs) · TROR LIVE DATASET (2026-12-02)

### FINDING 12.1.1 — IRS FY2024 AFR: the allowance tells the story [S — irs.gov primary]
- **Federal taxes receivable, FY2024: nondelinquent 965(h) $76.868B gross ($72.601B net; 94.4% collectable) · delinquent $312.988B gross ($66.619B net; 21.3% collectable) · gross total $389.856B · allowance for uncollectible $250.636B · net $139.220B.** The government's own books carry a **64% haircut** against what it is owed.
- **Total unpaid assessments FY2024: $566.020B** (compliance assessments $90.131B + write-offs $86.033B excluded from the receivable).
- **PLUMBING FACT: refundable tax credits, interest refunds, and informant payments ($257.914B appropriations) are NOT in the Combined Statement of Budgetary Resources — "reported as refunds on the Statement of Custodial Activity and are not reported as budgetary resources."** A quarter-trillion in annual outflows runs through a custodial-statement side door.
- PDC self-funding texture: Special Compliance Personnel Program takes $139M/yr from inactive-receivable collections to administer the private-collection program.
- FY2026 position (from 11.12.3): gross delinquent $339.398B; the 965(h) deferral now $0.069B (run off); net receivables $60.509B.

### FINDING 12.1.2 — Treasury FY2024 AFR texture [S — home.treasury.gov primary]
- Loans receivable (intragovernmental — the credit financing accounts) **$1,928.5B**; accounts/taxes/interest receivable net $142.0B; SDR holdings $174.0B; SDR certificates issued to the Fed $10.2B (the ESF backstop mechanics in the primary).
- **FLAG (measure rule): Treasury AFR's "Gold and Silver Reserves" line = $28,733M, while FRUSG Note 2 carries gold certificates at $11.0B — a $17.7B presentation difference to reconcile at write** (possible silver/coin inclusion or valuation reference difference; both primary documents; do not blend).

### FINDING 12.1.3 — TROR is now a live dataset [NA-host, official]
- **fiscaldata.treasury.gov/datasets/treasury-report-on-receivables/ — quarterly series 12/31/2016 → 06/30/2026 (updated 2026-11-12), CSV/JSON/XML.** The delinquent-debt series has a CURRENT update path; the $195.4B FY2022 figure cited from the annual report has quarterly successors. Repo tool logged (API layer was fetch-blocked earlier; the dataset page + direct-download route documented).

### FINDING 12.1.4 — One-bid, modern share: 0 results [recorded]
- No post-2010 government-wide one-offer share located after repeated attempts; the documented record stands: GAO-10-833 band (~13%, FY2005–09), statutory classification ("noncompetitive procurements using competitive procedures"), and OFPP's 2017 closure of the fix (not implemented). Book prints the documented band with the abandonment; a current figure is NOT asserted.

## SELF-IMPROVEMENT NOTE
- The receivables mirror is now primary-sourced end-to-end: IRS (tax) + TROR (non-tax) + agency AFRs (entity grain) + live quarterly dataset (update path). Combined overdue book stands at ~$535B class (IRS $339.4B + non-tax $195.4B FY2022), with the IRS allowance documenting that most of it is never expected.

## REMAINING (write-phase only — unchanged)
Agency press-release mirrors · SIGAR precise sum (derived stands) · FRUSG Other-Information pages · Note 1.V BPC line items · paid-advance UDO all-agency sum · Treasury AFR gold/silver reconciliation.


---

# PASS 11.13 — THE SMALL-LEDGER LAYER: MUD · SAVINGS STAMPS · PURCHASE CARDS (2026-12-02)

### FINDING 11.13.1 — MUD: the matured-unredeemed-debt ledger [S/A — Treasury data via NA transcription + govinfo S + Fed. Cir. primary]
- **$34.7B across 103,064,737 matured, never-redeemed savings bonds (2026-09-30, Treasury/Fiscal Data); dollar total PEAKED at $39.0B (Aug 2023); Treasury's own 2021 projection: $30–36B band through 2033. ~1% of all matured bonds never redeemed; 5.7% of EE bonds vs. 0.43% of Series E.**
- **The institutional record (all documented, attributed): Treasury refused to redeem escheated bonds without physical possession; denied state FOIA requests; states sued and LOST (LaTurner v. United States, Fed. Cir. 2019 — custody escheat preempted; Kansas/Arkansas title-escheat path expressly left open); NAST: "no effort to reunite over $20 billion"; Sen. Kennedy: "The federal government just would rather use that money than release the information."**
- The fix sequence: Unclaimed Savings Bond Act (FY2019 omnibus) → SECURE 2.0 (2022) data-sharing mandate → final rule bars states from PUBLIC release of the records → **Treasury Hunt search tool RETIRED 2025-09-30.** The one public search mechanism is gone while $34.7B sits — and the 2017 hearing record calls MUD what it is: "unpaid loans... owed to the citizens by the federal government" (govinfo S).
- **The smallest tail in the corpus: $45.01M in savings STAMPS still outstanding (MSPD Table III, Oct 2026; ~$161 redeemed in the prior 12 months).**
- BOOK USE: ch. 33 — the in-ledger's quietest debt: the government owes bondholders $34.7B it makes no systematic effort to find, in a database it partially built (Treasury Hunt existed 2000–2025) and then switched off.

### FINDING 11.13.2 — The purchase-card/micropurchase ledger [A/S — GAO-08-333, GAO-17-276, CRS R46106]
- **Scale: $17B FY2006 (five banks' data; micropurchases = 97% of transactions / 57% of dollars) → $8.7B micropurchases FY2014 (17M+ transactions; DOD+VA = ~2/3 of spending).**
- **Controls: GAO-08-333: 41% of ALL transactions failed authorization-or-independent-receipt; 48% of over-$2,500 purchases; 35% of over-threshold lacked proper authorization. GAO-17-276: 22% of micropurchases lacked complete documentation (DOD 23%, VA 13%); Interior granted BLANKET authority (no documentation at all).**
- The other blade: GAO-17-276's targeted data mining found ZERO improper micropurchases in FY2014 — the small-things ledger is a control-failure story more than a fraud story; the exposure is undetected, not detected-and-measured.
- The texture canon (all GAO-documented): massage chairs ($1,935) · dinner-and-show for a visiting general ($2,141) · $100,000 helmets split across four transactions to beat the $25k limit, then returned for credits — converting FY01 authority into FY02 money, an appropriations-law violation · 3,348 movie gift certificates ($30,000+) · a $164,000 near-threshold telecom pattern referred for criminal investigation.
- **The discipline vacuum: of 120 cardholders GAO cited for improper/abusive/questionable purchases, 68 received NO action (only 3 repayments, 6 returns, 12 reprimands of any kind) [A — GAO-03-478/GAO-04-717T table].**
- The response: CARD Act 2008 (P.L. 110-417; training, limits, rebates, IG reviews); CRS R46106 (2019, A) remains the standing analysis; rebate-management deficiencies documented (banks' rebate calculations unchecked).
- BOOK USE: ch. 31/33 — the small-things aggregate: tens of billions of small-dollar purchases, roughly half failing basic receipt-and-authorization tests at the 2008 peak, a discipline apparatus that declined to act in 57% of cited cases, and a 2017 finding that the current exposure is invisible-not-absent.

## SELF-IMPROVEMENT NOTE
- The small-ledger layer is now documented at the same grade as the trillion-dollar lines: MUD ($34.7B), stamps ($45M), micropurchases ($8.7B/yr class with 22% documentation failure), unclaimed refunds ($1B+/yr), EITC non-takeup ($7–11B/yr), penny/nickel losses ($103M), coin stockpile ($1.4B carrying). Individually minor; summed, a double-digit-billion annual ledger of small things — exactly the user's point that they aggregate into the missing balance.

## REMAINING (write-phase only — unchanged)
Agency press-release mirrors · SIGAR precise sum (derived stands) · FRUSG Other-Information pages · Note 1.V BPC line items · paid-advance UDO all-agency sum.


---

# PASS 11.14 — UNCASHED CHECKS · SNAP EXPUNGEMENT · GIFTS LEDGER · TRUMP ACCOUNTS (2026-12-02)

### FINDING 11.14.1 — Uncashed federal checks: mechanism without a total [S — TreasuryDirect FAQ + FAA lists + TFM Vol I Ch 7000]
- **Mechanism: Treasury automatically voids uncashed checks after 1 year and returns funds to the issuing agency; reissue window closes at 6 years (Barring Act, 31 U.S.C. §3702(b)); claims machinery at TFM Vol I Part 4 Chapter 7000 (cancellations/reclamations/forgery protocol).**
- **The aggregate: NO government-wide total is published.** Agency-by-agency lists are the practice (FAA publishes quarterly stale-dated lists — the visible example; IRS 2007 alone: $110M undeliverable refund checks / 115,478 checks / avg $953; a single Kentucky quarter: $2.84M escheated state checks). REGISTERED FINDING: a small-ledger whose size nobody measures — the checks void at one year and the money evaporates back to thousands of agency accounts.

### FINDING 11.14.2 — SNAP expungement: the claw-back rules [S — 7 CFR 274.2(h)(2) + FNS corrective history]
- **Federal rule: expunge ONLY after 365 consecutive days of EBT inactivity AND benefits aged 365+ days (7 CFR 274.2(h)(2)); first-in-first-out ordering required.** Massachusetts was caught expunging early (2014) and ordered to return the benefits (FNS regional finding); Texas uses 9-month inactivity; expunged SNAP benefits return to the FEDERAL program; households generally cannot recover them (Mississippi: exception only for claims).
- **The aggregate: no national expunged-benefits total is published.** REGISTERED FINDING #2 — money-out reversals at card level, unmeasured nationally.

### FINDING 11.14.3 — Gifts to the United States: the complete voluntary ledger [A/S — CRS RS20092 + Treasury + NPR FOIA]
- **Gifts to Reduce the Public Debt (1961, P.L. 87-58): $67.3M since 1996** ($2.7M FY2016; $2M+ FY2008; 500+ donors/$1.6M in FY2010 YTD; 2007 peak texture: a 98-year-old's $1.1M estate; Sen. Byrd's $600 rebate; 17 gifts >$100k over five years; largest $1.5M+; **Venmo/PayPal added July 2025**).
- **Gifts to the United States (general): $37.9M since 2015** (includes negative entries in the dataset — a data-quality wink).
- Rules (31 U.S.C. §3302 + agency statutes): State may accept (auto-appropriated); DOD accepts into trust (spend requires appropriation); most agencies cannot accept; NPS received $81.4M FY2024; Smithsonian ~$300M/yr private funds.
- BOOK LINE: the smallest in-ledger — ~$105M across 64 years of voluntariness — covers roughly 20 minutes of the current debt.

### FINDING 11.14.4 — NEW OUTFLOW STREAM: Invest America ("Trump Accounts") [B — ATR compilation + Dell pledge]
- **OBBBA-created program: Treasury seeds $1,000 for every child born 2025-01-01 through 2028-12-31; ~3.6–4M births/yr ⇒ ≈ $14–16B in new mandatory outflows across the window** (accounts at Treasury/investment managers; employer matches accumulating — 103 entities on the ATR list; **Dell family $6.25B pledge to reach 25M children — the largest single private commitment of its kind**).
- BOOK USE: ch. 28/34 — a brand-new ~$4B/yr entitlement class created inside the tax bill, seeded by Treasury, with private leverage riding on top; the 2029–2030 statements will show whether the take-up matches the births.

## SMALL-THINGS LAYER — STATUS
Documented and graded: MUD $34.7B · stamps $45M · micropurchases $8.7B/yr (22% undocumented) · unclaimed refunds $1B+/yr · uncashed checks (mechanism ✓ / total unmeasured — registered) · SNAP expungement (rules ✓ / total unmeasured — registered) · gifts $105M · penny/nickel −$103M · coin stockpile $1.4B · EITC non-takeup $7–11B. The unmeasured pair joins the gap register as a class: small-ledgers without government-wide totals.

## REMAINING (write-phase only — unchanged)
Agency press-release mirrors · SIGAR precise sum (derived stands) · FRUSG Other-Information pages · Note 1.V BPC line items · paid-advance UDO all-agency sum.


---

# PASS 11.15 — TRUMP ACCOUNTS PIN CLOSED (2026-12-02)

### FINDING 11.15.1 — Invest America: the new stream, full mechanics [S/A — Treasury press release + CEA + JCT via Wikipedia A + Chase/Fidelity A]
- **IRC §530A (OBBBA): $1,000 Treasury seed per U.S.-citizen child born 2025-01-01–2028-12-31 (SSN required); accounts opened for contributions 2026-07-04; election via IRS Form 4547; ~500,000 sign-ups in the first three days of the 2026 filing season (Treasury sb0372).**
- **Cost: ≈ $3.6B/yr × 4 cohort-years ≈ $14.4B (3.6M births × $1,000); JCT ~$15B by 2034.** Default fund SPDR S&P 500 ETF (0.1% fee cap); CEA growth projections ($5.8k at age 18 seed-only; $303.8k at max contributions) — attributed as projections.
- Private leverage: Dell Foundation $6.25B (25M children × $250; ZIP median <$150k); Dalio $75M (300k CT children); BlackRock/BNY Mellon employee-child matches; 103+ employer entities; 20 states weighing adds; official app launched 2026-05-28.
- **The participation gate (documented): the seed requires a Form 4547 election; Washington University's Huang: without automatic enrollment, millions of eligible children will likely miss it** — the EITC non-takeup lesson ($7–11B/yr unclaimed, 11.3.1) repeating inside a brand-new program. Frames on all sides attributed (Bessent "back door for privatizing Social Security" quote; Durbin's praise; Wall Street's enthusiasm).
- BOOK USE: ch. 28/34 — a ~$4B/yr new entitlement with a built-in non-takeup design flaw measured against the existing $60B/yr unclaimed-benefits ledger.

## REMAINING (write-phase only — unchanged)
Agency press-release mirrors · SIGAR precise sum (derived stands) · FRUSG Other-Information pages · Note 1.V BPC line items · paid-advance UDO all-agency sum.


---

# PASS 11.16 — KIEL RELEASE 32 CONFIRMED · FEDERAL-EMPLOYEE CIRCULARITY VERDICT (2026-12-02)

### FINDING 11.16.1 — Ukraine ledger, current through Release 32 [B/A — Kiel Policy Brief No. 222, 2026-11-27, primary-adjacent]
- **Release 32 status: preliminary, data to 2026-10-31 (EU institutions and US to 2026-08-31).** Full-donor total €383B allocated (clashreport rendering of Release 31; R32 figures pending final publication on the tracker page).
- **Ukraine's 2027 financing gap: ~€70B (€30B state budget + €40B defence).**
- **The donor inversion, quantified: EU institutions' share of budget support 32% (2022) → 67% (2025) → 96% (2025, excluding ERA one-offs).** Budget support excl. IMF/WB/CEB: €25.6B (2022) · €34.5B (2023) · €30.6B (2024) · €43.0B (2025) · €19.9B (2026 to Oct 28).
- **ERA loans (the only remaining US budget-support vehicle): US $1.0B (2024) + $37.9B (2025) + $10.5B (2026 to Oct 28); EU €18.1B across ten tranches (2025).**
- Conditionality record: Ukraine Facility conditions fulfilled 4 (2022) → 62 (2026, incl. 18 high-depth); disbursement gap €38.4B projected vs. €26.5B actual by end-October (+€7.9B approved Nov 16 ⇒ €34.4B; ~€4.0B short).
- Allocated vs. received (2022–2025): €139.8B vs. €133.8B — the two-number problem again, this time with the tracker itself publishing both.
- BOOK USE: ch. 25 closing state-of-play — the reconstruction-wars chapter ends with a live ledger: Europe now carries the budget, America's residual channel is frozen-asset interest, and the next gap (2027's €70B) has no committed answer as of dive date.

### FINDING 11.16.2 — The federal-employee circularity: mechanism yes, measurement no [S-grade mechanics; aggregate unmeasured]
- **Mechanism (documented): federal salaries are fully taxable; withholding runs through the same machinery as every other employer — IRS Pub 15-T (2026 edition, S) binds federal payroll; the National Finance Center publishes the federal withholding formula bulletins (S); the 2020 payroll-tax deferral episode quantified the federal slice ($248/paycheck OASDI at the $4,000 biweekly cap; $1,984 across the 8 covered periods — FEEA texture).**
- **The aggregate: NO separate estimate exists of taxes paid BY federal employees ON federal salaries.** The flow sits inside the $2,027.1B withheld total, unsegregated by employer. Protocol verdict: mechanism primary-sourced; the loop's size is derivable-at-write (federal wages × effective rates) and will be labeled derived-with-method if used.
- BOOK USE: ch. 34 texture — the government is its own largest single employer-taxpayer relationship, and the books don't bother to count it separately; one more small ledger hiding inside a big one.

## REMAINING (write-phase only — unchanged)
Agency press-release mirrors · SIGAR precise sum (derived stands) · FRUSG Other-Information pages · Note 1.V BPC line items · paid-advance UDO all-agency sum.


---

# PASS 11.17 — DOD 90-DAY BASIS · WATCHDOG AGGREGATES, CURRENT (2026-12-02)

### FINDING 11.17.1 — G-15 upgraded: the 90-day wall's own documentation [S/A — FPDS operator pages]
- **FPDS official welcome text: "For security reasons, the Department of Defense (DoD) only releases contract data after a 90-day waiting period. However, the contract information is included immediately in the aggregate spending totals found in Standard Reports."** (fpds.gov public_welcome_text + dodDataAvailability)
- THE DESIGN DOCUMENTED: aggregate totals real-time; record-level detail 90 days dark — partial transparency by architecture. Also: 12M+ legacy records migrated back to 1979 (the FPDS history).
- G-15 status: official disclosure located (the operator's own page is the authority; no deeper DFARS citation required — the agency published the practice). The measure-rule pair: Bloomberg's FY2025 record count appeared in early Jan 2026 precisely because of this window (7.14.2) — now fully explained.

### FINDING 11.17.2 — The watchdog layer, current aggregates [S/B — oversight.gov + White House release + OIG SARs]
- **Oversight.gov homepage: FY2026 Savings Identified $52.3B (FY2025/FY2026 toggle).**
- **The Fraud Ledger (White House, launched 2026-08-06; task force EO 2026-03-16; Vance/RFK Jr./Oz): $230B fraud IDENTIFIED since March 2026 (the site's own framing — identified, not recovered; the attribution and the distinction both preserved per fraud-language rule) · $56B fraudulent payments stopped · $55B enforced via indictments/settlements/civil penalties · 1,076 California hospices suspended · 455 defendants/$6.5B false claims (June takedown) · 10,000+ suspected student-work-program cases · $1.4B home-health/hospice funding suspension · $1.3B California Medicaid deferral.** [B — administration release; figures are official claims, not adjudications]
- **EBSA FY2025: $1.4B recovered (870 civil investigations closed; 253 criminal/62 indictments/45 convictions)** [NFP transcription of DOL report, B].
- **FDIC OIG quarterly recovery series (SARs, oversight.gov primaries): $2.76B (Oct24–Mar25) · $494.3M (Apr–Sep25) · $152.39M (Oct25–Mar26) · $684.2M (Apr–Sep26)**; 202 CARES-era cases since inception; Alibaba $200M+ counterfeit-import FDCA case; Regions Bank $4.9M.
- DOJ OIG spring 2026 SAR (oversight.gov primary): 7,571 allegations · 88 investigations opened · 42 convictions · 30 single-audit transmittals ($333,663 questioned costs).
- **NY MFCU decertification (HHS, effective 2026-07-01; first documented use of the weapon): "lowest performing" unit; $60M/yr federal funds; 53 fraud convictions 2023–25 vs. peers' hundreds; ROI $1.84 vs. $4.64 national average; recoveries $168M (2019) → $31M (2024).** [B — litigation filing texture; the decertification action corroborated]

### BOOK PLACEMENT
- ch. 2: the current watchdog scoreboard ($52.3B identified savings; the Fraud Ledger's claimed $230B — with the identified-vs-adjudicated distinction printed in the same sentence).
- ch. 26/27: the enforcement wave's institutional machinery (hospice suspensions at scale; state Medicaid deferrals as leverage; the MFCU decertification precedent).
- ch. 11: G-15's architecture (aggregate-now/detail-later) as a designed opacity layer.

## REMAINING (write-phase only — unchanged)
Agency press-release mirrors · SIGAR precise sum (derived stands) · FRUSG Other-Information pages · Note 1.V BPC line items · paid-advance UDO all-agency sum.


---

# PASS 11.18 — 340B SHADOW LEDGER · CAPE BUILD NARRATIVE (2026-12-02)

### FINDING 11.18.1 — 340B: the $100B unbudgeted stream [S/A — HRSA/PVP data via FOIA journalism + 10-K filings + CBO + A-grade trade press]
- **Growth (discounted-price basis): $6.6B (2010) → $12B (2015) → $43.9B (2021) → $53.7B (2022) → $66.3B (2023) → $81.4B (2024) → ~$100B (2025).** WAC/list-price basis: $106B (2022); BRG-estimated $187B gross (2024). The list-to-340B gap ($52.3B in 2022) = covered-entity margin.
- Scale: 13% of the total pharma market (2020); 16% of brand-name gross sales (2022); **~14,000 covered entities / 800 manufacturers / 50,000+ sites / 28,000 contract pharmacies (15× growth since 2010).**
- **CBO (2025-09-09, A): program misuse raised Medicaid spending $391 per enrollee — $32B annually, 2014–2021.**
- Duplicate-discount stack (multi-source, attributed): 3–5% of discounts duplicated with Medicaid ($933M–$1.6B/yr; Fierce Healthcare A) · IQVIA: $20–25B manufacturer duplicate-discount exposure (2021) · BRG/PhRMA-funded: $6.5B pulled from Medicaid rebates (2024) · GAO Jan 2020: standing compliance findings.
- 2026 pivot: HRSA RFI on a REBATE MODEL (buy at list, rebate the delta) — the architecture itself under redesign; manufacturers (BMS, AstraZeneca, Amgen, Lilly, Novo Nordisk) demanding claims-level dispensing data (Bloomberg Law, July 2026); covered entities resisting.
- SHADOW-LEDGER SET COMPLETE (ch. 15): (1) tax expenditures $2.0–2.2T/yr · (2) USF $5–8B/yr · (3) **340B ~$100B/yr** — the three biggest ways money moves by mandate rather than appropriation; 340B is the largest, the least totaled by its own agency, and the one now publicly mid-redesign.

### FINDING 11.18.2 — CAPE: the build, from its own court record [S/B — Atmus Filtration v. US declarations]
- **The Brandon Lord declaration chain (CBP Executive Director of Trade Programs): four components tracked weekly — Claim Portal (70→73%), Mass Processing (40→45%), Review/Liquidation (80%), Refund (60→63%) [Mar 11→19, 2026]; April 14: "primary development complete" for Phase 1; Phase 1 live 2026-04-20.**
- Mechanics: CSV declarations of ENTRY NUMBERS ONLY (9,999/file; no amendments after acceptance); two-level validation (file + entry); mass processing strips IEEPA Chapter 99 HTS codes and recalculates; liquidation Mon–Thu; refunds consolidated by IOR + liquidation date; ACH only (paper checks ended Feb 6, 2026); stated expectation 60–90 days from acceptance.
- **CBP-to-CIT scoreboard: May 11 — 126,237 claims / 86,874 passed / 15,123,221 entries accepted / 8,338,081 liquidated without IEEPA / 1,880 refunds delayed on missing ACH. July 13 — 229,609 declarations / 161,792 passed / ~$86.3B completed, certified, sent to Treasury.**
- Documented edge cases: OFFSETS (claims can be netted against other federal obligations — the refund may arrive smaller than the tariff); the IOR-number void rule (dead importer records can't file; voids begin Sept 18, 2026); CAPE exclusions (reconciliation types, drawback, TIB, deferral, AD/CVD in later phases).
- **UNMEASURED: CAPE's build cost was never disclosed** (percentage-complete filings only; the build ran inside ACE). Third member of the unmeasured class (with uncashed checks and SNAP expungements).

## REMAINING (write-phase only — unchanged)
Agency press-release mirrors · SIGAR precise sum (derived stands) · FRUSG Other-Information pages · Note 1.V BPC line items · paid-advance UDO all-agency sum.


---

# PASS 11.19 — FEMA UNCLAIMED PINS · UNMEASURED CLASS CONFIRMED · API WALL (2026-12-02)

### FINDING 11.19.1 — Unclaimed disaster aid, documented anchors [S/A — Lincoln Inst + ABA + NPR + CRS + DHS OIG]
- **Katrina (2005): ~$165M in FEMA relief funds went unclaimed due to heirs-property title issues** (Lincoln Institute NA; ABA A-grade corroboration). The fix: FEMA (2021+) accepts a statement of ownership from heirs-property owners; **HUD's CDBG-DR block grants have NOT adopted the equivalent** — Texas and Louisiana now accept sworn affidavits at state level; 23 states have adopted the Uniform Partition of Heirs Property Act.
- **The foreign mirror: $400M+ in Katrina foreign-aid pledges went unclaimed** (NPR S, 2007; Sen. Landrieu: "it's just a crime because we had so many needs") — the United States on the receiving side of the unclaimed-aid ledger; State/DHS/FEMA declined NPR's request for a guest.
- Program scale: average IHP award ~$3,000 (2016–2022); IHP financial-assistance max $43,600 (2024 figure); DRRA 2018 raised caps.
- Tribe-level texture: Omaha Tribe (DHS OIG-18-28, S): inside $16.9M FEMA grants, auditors found **$165,000 in unclaimed insurance coverage** — money the tribe was owed and never collected.
- LA-fires advocacy texture (NA, flagged): $770 immediate-assistance / $43,600 grant structure; only ~3% of denials appealed ("austerity by paperwork" framing — attributed).
- **UNMEASURED CLASS — CONFIRMED, 4TH MEMBER: no national aggregate of unclaimed disaster assistance exists** (uncashed checks, SNAP expungement, CAPE build cost, unclaimed disaster aid — four streams, each documented at the mechanism level, none totaled).

### WALL LOGGED
- `/api/v2/budget_functions/` 404 (correct path likely `/api/v2/references/budget_functions/` or nested under reporting endpoints; not retried this pass — agency-level pull (9.10.1) and FPDS record-level pulls (11.11–11.12) stand as the live ground truths).

## REMAINING (write-phase only — unchanged)
Agency press-release mirrors · SIGAR precise sum (derived stands) · FRUSG Other-Information pages · Note 1.V BPC line items · paid-advance UDO all-agency sum · TROR FY2023–25 editions.


---

# PASS 11.20 — FOREIGN SPLIT CLOSED · OASDI FY2025 ACTUALS (2026 TRUSTEES PRIMARY) (2026-12-02)

### FINDING 11.20.1 — Who holds the foreign slice: official vs. private [S — Treasury TIC releases + FEDS Note + CRS]
- **September 2026: foreign total $9,241.2B — official institutions $3,674.7B (39.8%) · private $5,566.5B (60.2%). August 2026: official $3,755.6B / $9,331.7B (40.2%).** The official share: ~2/3 (2014) → 41% (June 2026) → <40% (Sept 2026); private overtook official in 2023.
- Composition of the whole market: foreign ~32% of marketable Treasuries (Q1-2025 FEDS Note, S) · Fed 13% · domestic private 55%. Domestic texture: money funds $2.6T · households via TreasuryDirect $380B (rising) · stablecoin reserves $210B (NEW buyer cohort) · banks $1.9T (deluair table, NA — corroborated by TIC/FRED).
- THE CUSTODY CAVEAT (Treasury's own language, S): TIC attributes by CUSTODIAN location, not beneficial owner — "securities recorded under the UK or Belgium need not ultimately belong to nationals of those countries." Top-9 countries = 45% of foreign holdings (stable since early 2000s).
- The reserve-asset crossover (ECB 2025 report via goldsilver B): **gold 27% of global central-bank reserves vs. Treasuries 22% — first gold lead since 1996; Fed research staff: "closer to a statistical tie" on a foreign-only basis. Both framings printed.**
- BOOK USE: ch. 15/35 — the interest ledger's payee classes, current to the month, with the measurement caveat printed beside the numbers.

### FINDING 11.20.2 — OASDI calendar-2025, the Trustees' own tables [S — ssa.gov 2026 Trustees Report]
- **OASDI 2025: income $1,449B (payroll $1,323B [91.3% of income] · benefit-taxation $58B [4.0%] · interest $69B [4.8%]) · cost $1,609B (benefits $1,597B [99.2%] · admin $7.0B [0.4% of cost — the cheapest big ledger per dollar] · RR interchange $6B) · deficit $160B · reserves $2,721B → $2,561.3B.**
- Split: OASI income $1,248.8B / cost $1,448.8B (−$200.0B); DI income $200.5B / cost $160.7B (+$39.8B; solvent through 2100).
- People: 185M covered workers (2.6 per beneficiary, down from 5.1 in 1960) · 70M beneficiaries (56M retired + 8M disabled + 6M survivors) — Dec 2025.
- THE REDEMPTION, QUANTIFIED: reserves fell $160.2B — Treasury redeems special issues from the trust funds and borrows from the public instead (Note 22's mechanics in motion, measured: ~$160B of intragovernmental debt converted to public debt in one year by this program alone).
- 2026 projections: cost $1,697B vs. income $1,493B (fertility assumption cut 1.90→1.75; OBBBA lowered benefit-taxation revenue). Actuarial: 75-yr deficit 4.42% of payroll (+0.6pp); unfunded $29.3T combined ($30.3T OASI). Depletion chain: OASI Q4 2032 (78% payable) → combined Q3 2034 (83%) → 65% by 2100.
- Smallest ledger entry ever: **the trust funds accept gifts — ~$50,000 received in 2025** (Trustees' own table). The gifts-to-government ledger's quietest line.
- Framing war entry (FactCheck, NA, attributed): "stopping fraud won't save Social Security" — the fraud-fix frame tested against the actuarial numbers; both the frame and the test documented.

## REMAINING (write-phase only — unchanged)
Agency press-release mirrors · SIGAR precise sum (derived stands) · FRUSG Other-Information pages · Note 1.V BPC line items · paid-advance UDO all-agency sum · TROR FY2023–25 editions (live dataset route now available).


---

# PASS 11.21 — THE STABLECOIN T-BILL LEDGER (2026-12-02)

### FINDING 11.21.1 — A new marginal buyer of the debt, statutorily created [S/A — congress.gov + BIS WP 1270 + issuer attestations]
- **GENIUS Act (P.L. 119-27, 2025-07-18): permitted issuers only; 1:1 reserves in specified liquid assets; monthly public reserve disclosure; interest prohibition to holders; effective 2027-01-18 (or 120 days after final rules); from 2028-07-18 non-permitted stablecoins lose US distribution.**
- **Scale: ~$300B circulating (May 2026, DeFiLlama via eco B); Federal Register forecast upper bound $500B for 2026; BIS: sector AUM >$270B (Dec 2025); 84.65% of supply = TWO issuers** — Tether ($183.5B liabilities; **$132.4B US T-bills**, Q3-2026 BDO attestation; KPMG audit of FY2025 statements) · Circle USDC ($76.5B avg circulation; **$668M Q2-2026 reserve income = 3.5% float yield**).
- **The quantified price effect (BIS Working Paper 1270, Ahmed & Aldasoro, A-grade): $3.5B inflow ⇒ 3-month bill yield −0.71bp on impact, ≈−4bp within 10 days, ≈−5bp trough at 13 days; NO spillover to longer tenors; effect strengthens under Treasury-market stress.** Issuers purchased ~$35B of T-bills during 2025 (12.96% of sector assets) — comparable to the largest government money funds.
- **The structural confinement: FDIC proposed rule (Apr 2026) deems eligible only T-bills with ≤93 days remaining maturity — the mandate IS a bill bid; the float is the product** (holders supply interest-free funding; issuers keep the carry).
- 2026 rulemaking stack: OCC final rule (Nov 2026; principles-based, 5% daily-liquidity floor, 40% counterparty cap); Fed proposal (Sept 2026); FDIC BSA/AML pair (Apr 2026); SEC enforcement track on reserve transparency.
- BOOK USE: ch. 15/35 — the interest ledger's newest payee class: two private firms holding ~$130–190B of bills with a measurable, state-sanctioned yield effect and a forecast path to $500B. The Treasury market's marginal buyer is now, in part, a float business regulated under a 2025 statute.

### WALLS / CARRIES
- `/api/v2/budget_functions/` and `/api/v2/references/budget_functions/`: 404 both — the budget-function list lives inside the search API, not a standalone GET. Ground truths stand: agency ledger (9.10.1), single award (11.11.1), parent book (11.12.1).
- Savings-bond FY2026 issuance: query absorbed (only a TreasuryDirect T-bill explainer returned: retail non-competitive bids ≤$10M/auction/account, $100 minimum — the small-investor window mechanics documented; the annual savings-bond sales figure carried as minor).

## REMAINING (write-phase only — unchanged)
Agency press-release mirrors · SIGAR precise sum (derived stands) · FRUSG Other-Information pages · Note 1.V BPC line items · paid-advance UDO all-agency sum · TROR FY2023–25 (live dataset route).


---

# PASS 11.22 — PAPER-CHECK LEDGER CLOSED · DEBT LEDGER CURRENT TO 2026-12-02 (2026-12-02)

### FINDING 11.22.1 — The last analog corner, by executive order [S — EO 14247 + Treasury sb0223 + Fiscal Service CJs]
- **EO 14247 (2025-03-25, "Modernizing Payments To and From America's Bank Account"): paper checks for all federal disbursements cease 2025-09-30 (Treasury sb0223 S; IRS implementation page S).**
- The tail, measured: **~45M paper checks/yr pre-transition (≈3% of 1.4B payments); FY2023 electronic rate 96.45%; 1.6% of non-tax disbursements still paper at the flip; SSA: 99.4% electronic, ~400,000 paper-check beneficiaries (0.6%); ~5M (6%) of 2025-season tax refunds by paper.**
- The cost case (Treasury's own): 50¢/check vs. 15¢ electronic; **16× more exceptions (lost/stolen/returned/altered)**; 4× the cost; >$500M/yr to maintain paper systems; a 4.5M-check conversion target for FY2024–25 (CJ S-grade; corpay NA-host corroboration).
- The residue: exceptions for unbanked/hardship/national-security retained; SSA extended its deadline ~6 times ("series of 'final' deadlines" — wilshirehcs NA); tax payments still accept checks for now (postcrescent NA, 2026-04).
- BOOK USE: ch. 20/33 — the small-things aggregate again: ~45M checks/yr × 16× exception rate = the exception machine's last stand; and the same unbanked population now faces electronic-only rails in CAPE refunds ($1.7B stuck on missing bank registrations — 11.18.2 — the two walls meet on the same people).

### FINDING 11.22.2 — The debt ledger, current and cross-linked [S/A — Debt to the Penny + BPC A + Wikipedia A citing Treasury]
- **Today (2026-12-02): $40,906,043,927,527.** Official anchors: Nov 19 $40,709,780,700,317.02 (public $32.90T / intragov $7.81T; subject-to-limit $40.51T vs. statutory $41,103,996,000,000 → **$596.5B headroom**); Nov 25 $40,770,711,005,867.60.
- FY2026 final: **$40,171,825,101,340 (+$2.53T — largest since 2020's $4.23T); $39T crossed Mar 17 → $40T Aug 18 (154 days); public +$2.15T / intragov +$387B; borrowing exceeded the deficit by ~$155B (credit-program financing + cash-balance changes — CBO's other-means-of-financing explainer).**
- **THE CROSS-LINK: BPC (2026-11-18, A) — FY2026 end debt subject to limit ran $398B ABOVE CBO's projection "in part because net tariff receipts fell short of expectations."** Anomaly A-12's refund wave is now visible in the borrowing trajectory: the tariff money went out the door and the borrowing line filled the hole.
- Forward pins: **$41T crossing estimated 2026-12-31** (usdebtcountdown NA); BPC: limit reached **Feb–Mar 2027** (tax-refund season), extraordinary measures 6–9 months → X-date late-2027 window; CBO: subject-to-limit $49.4T by FY2031-end (the next ceiling will need ~$8T).
- Per-capita: $119,109 (Nov 19, ÷ Census July-2025 population 341.78M).

## REMAINING (write-phase only — unchanged)
Agency press-release mirrors · SIGAR precise sum (derived stands) · FRUSG Other-Information pages · Note 1.V BPC line items · paid-advance UDO all-agency sum · TROR FY2023–25 (live dataset route).


---

# PASS 11.23 — THE BROADBAND LEDGER: BEAD · RDOF (2026-12-02)

### FINDING 11.23.1 — BEAD: $42.45B, restructured mid-flight [A/S — GAO opinion + IG audit + NTIA dashboards + CPUC S-grade]
- **Arc: IIJA (2021) → $65B broadband total ($48.2B NTIA: $42.45B BEAD + $2.75B Digital Equity + $1B Middle Mile + $2B Tribal) → states' plans built 2022–24 → June 2025 NTIA Policy Notice restructure (fiber-first removed; labor/climate dropped; "Benefit of the Bargain" rebid round) → GAO: THE NOTICE VIOLATED THE CONGRESSIONAL REVIEW ACT (Dec 2025/Jan 2026) → all 56 proposals approved (Sept 8, 2026 dashboard: 54 award agreements signed; NIST 55) → FIRST HOUSEHOLD CONNECTED 2026-05-14 (Nebraska) — five years after enactment.**
- **The $21B: NTIA's claimed restructure "savings"; guidance on its use delayed 2026-03-06, then indefinitely ("this summer" — Roth, June 30); a Dec 2025 EO threatens to bar states with AI regulations; 160+ bipartisan state legislators demanded release; Shaheen/Collins letter.**
- **IG audit (Nov 9, 2026): NTIA FAILED TO KEEP KEY RECORDS behind $42B allocations** (Roth agreed; action plan due 2026-12-22); non-deployment categories previously "overly broad and insufficiently defined" (prior admin) and now undefined (current).
- Condition 50 (net-neutrality abdication): **California CPUC accepted its $1.42B while formally rejecting the condition** (Nov 3, 2026; $5–16B in state benefits at stake per Public Knowledge).
- Digital Equity Act: terminated May 2025 → NDIA suit → July 2026: termination unlawful; minority covered-population severed; NOFO due Dec 2026.
- GAO-26-107725 (Aug 2026): nine broadband programs, $50B+ IIJA, all distributing by Feb 2026; completion horizon 2030+.

### FINDING 11.23.2 — RDOF: the $3.3B default wave [S — FCC PNs + Benton dataset + 10-Ks]
- **$9.2B Auction 904 (Dec 2020; 180 bidders; 5.2M locations; 10-year support; LOC + bankruptcy-opinion requirements) → by 2025: $3.3B+ defaulted; 1.9M locations abandoned (>1 in 3); state default rates: NJ 100% · CA 94% · MA 89%.** Top defaulting locations: Starlink 629,831 (bids rejected 2022 — the tally persists), LTD Broadband 528,088, Mercury 122,645, Connect Everyone 108,506 (pre-auth default $268.2M NAL).
- Named exits: Lumen (77,000 locations/20 states, full withdrawal summer 2025); South Central Connect (Jan 2026; 13 Arkansas CBGs); Mercury $25M penalties upheld Aug 2025; Uniti ($522.8M/192k locations) disclosed a milestone shortfall Jan 15, 2026 (10-Q S).
- **The lockout: RDOF-covered locations were INELIGIBLE for BEAD — "every RDOF default prevented a different and potentially more viable project"; hundreds of thousands of locations that defaulted past the June 6, 2025 preservation deadline are ineligible for BOTH programs** (Benton; Fierce).
- 2026 machinery: Rural Broadband Protection Act (May 11, 2026); FCC fact sheet (Oct 8, 2026) reviving NAL forfeitures (47 U.S.C. §503(b)(2)(B)); Fabric-ID HUBB transition (DA 26-677).
- BOOK USE: ch. 29's waves chapter gains its defining pair: $51.65B authorized across two programs; the predecessor lost a third of itself to defaults that blocked the successor; the successor was restructured (illegally, per GAO) and still holds $21B without guidance nine months after the law's five-year mark.

## REMAINING (write-phase only — unchanged)
Agency press-release mirrors · SIGAR precise sum (derived stands) · FRUSG Other-Information pages · Note 1.V BPC line items · paid-advance UDO all-agency sum.


---

# PASS 11.24 — IRS FUNDING LEDGER · CFPB FIGHT · HOME-ENERGY REBATES · OBBBA TAX MACHINERY (2026-12-02)

### FINDING 11.24.1 — The IRS: defunded on two tracks [A/S — taxathand + BDO + BPC + CBPP]
- **FY2026: base $11.2B (down $1.1B from FY2025's $12.3B) + an $11.66B rescission of the ~$20.7B IRA balance remaining (CAA signed 2026-02-03, after the 3-day partial shutdown).** Cumulative: >2/3 of the $79B IRA allocation rescinded; OMB projects full depletion by FY2028.
- **CBO arithmetic: a $35B rescission costs $89B in revenue** — the clawback pays negative. Base budget 40% below 2010 (inflation-adjusted); enforcement/ops cut >1/3 vs. 2010; staff −27% in one year (CBPP "Three Strikes"); HR/IT staff reassigned to phone lines.
- The restoration vehicle: **Stop CHEATERS Act (S.4298/H.R.9736, Warren/DelBene)** — would restore the mandatory funding; parked as of Aug 2026.
- 2026 tax-parameter set (Rev. Proc. 2025-32/2025-19; Notice 2026-5; draft W-2 Box 12 codes for tips/overtime; Form 4547 for Trump Accounts): the OBBBA administrative machinery documented line by line.

### FINDING 11.24.2 — The CFPB funding fight (watchdog-vs-watchdog) [S/B — consumerfinancemonitor + Treasury Union filing]
- **OBBBA cut the CFPB's Fed-draw formula from 12% to 6.5% of the Fed's 2009 operating expenses (inflation-adjusted) ⇒ FY2026 cap $466.8M.** Request pattern: $248.9M (Q1-25) → $0 (Q3-25) → $145M (Q2-26) → $75.8M (Q3-26); Acting Director Vought to Powell: the Bureau "could perform its statutory functions with significantly less" than $75.8M — while the government's OWN court filing says Judge Jackson's preliminary injunction requires $677.5M/yr.
- The texture: an agency whose budget is a formula over another agency's 2009 expenses, litigated between its acting director and a district judge, with quarterly deposits as the scoreboard.

### FINDING 11.24.3 — Home-energy rebates: the surviving sibling [S — DOE Notice 26-2 + 50-state trackers]
- **$8.8B IRA (HOMES $4.3–4.5B · HEAR/HEEHRA $4.5B): NOT repealed by OBBBA (25C/25D credits were, 2025-12-31).** Status: ~23 states live (NY/CA/CO/Maine early; **CA HEEHRA single-family reserved by 2026-02-24**; CO HEAR ≈$140M); FL and SD declined allocations entirely; deadline 2031-09-30.
- **DOE Program Notice 26-2 (2026-05-29, S): narrowed HEAR mid-flight — fuel-switching rebates removed (gas→heat-pump no longer eligible; efficiency-only electric upgrades remain); data-reporting relaxations (monthly→quarterly after one year).**
- BOOK USE: ch. 29 — the IRA's split fate in one family: tax credits executed by midnight 2025-12-31; formula-grant rebates still paying households through 2031, with the rules narrowed in year three.

## REMAINING (write-phase only — unchanged)
Agency press-release mirrors · SIGAR precise sum (derived stands) · FRUSG Other-Information pages · Note 1.V BPC line items · paid-advance UDO all-agency sum · Fed operating budget (query absorbed by noise).


---

# PASS 11.25 — THE UI TRUST-FUND ANATOMY · THE PAYMENT RAILS (2026-12-02)

### FINDING 11.25.1 — UTF: the fourth trust-fund pathology [A/S — CRS R49488 + DOL solvency report + fiscaldata dataset]
- **CRS R49488 (2026-10-15, A): the Unemployment Trust Fund is a 59-account structure; FY2026 balance $84.69B. Two states owed Title XII advances at Jan 1, 2026 ($21.4B); by July 22 only CALIFORNIA remained (~$19–22B; Virgin Islands paid off). Interest due 2026-09-30; FUTA credit reduction 0.3% + BCR (CA waiver pending) = $147–$371/employee vs. the normal $42.**
- **EUCA is legally NEGATIVE: −$4.88B net (owes the General Fund $4.0B for COVID Extended Benefits + a $2.49B inter-account loan from FUA dating to the Great Recession; $6.49B liabilities vs. $1.61B cash).**
- FUA $13.94B — **$34.9B below the $48.84B ceiling that would trigger a Reed Act distribution to states** (no distribution coming); ESAA $3.61B exceeds its $1.51B cap → $2.10B excess sweeps to EUCA in FY2027.
- Flows: FUTA $7.30B + SUTA $44.59B (FY2026 projections); state admin grants $3.23B (CAA 2026); Massachusetts's $2.034B overdrawn-program settlement (Jan 2025; first payment Dec 2025 — the non-Title XII debt class).
- **THE TRUST-FUND PATHOLOGY SET COMPLETE (ch. 35): SS/Medicare ($2,985B lent to the general fund) · HTF (bailed out yearly, $275B) · AATF (flush, can't spend) · NWF ($51.4B stranded) · UTF (one negative sub-account + one state holding $21.4B of the debt + a distribution trigger $34.9B away).** Five funds, five documented pathologies, one chapter.
- TOOL: fiscaldata daily dataset "Advances to State Unemployment Funds" (through 2026-11-30; CSV/JSON) — repo-logged.

### FINDING 11.25.2 — The rails the whole ledger rides on [S — Dallas Fed speech + FRBservices statistics]
- **Fedwire Funds 2025: 217.3M transfers / $1,148.27T originated (avg $4.593T/day; $5.28M per transfer). Q3-2026: 58.2M transfers / $313.9T ($4.83T/day; 895,446/day). Fedwire Securities: $659.08T (2025) — combined $1.81 QUADRILLION.** CHIPS: $2.014T/day (2025; 632k transactions). ACH network: 35.2B payments / $93T (2025; FedACH ≈ 40%). FedNow: 8.4M payments (2025; +459%).
- Structure: 5,000+ participants but "highly concentrated among the top 10"; $9,999,999,999.99 single-transfer cap; ISO 20022 single-day cutover (2025-07-14) with a second mandatory cutover 2026-11-16.
- **BNY's hub position (July 2026, B): $24.3T average daily triparty repo clearance + $2.5T daily payments + custody of USDC/RLUSD/USDO reserves; tokenized-Treasury pilot 2026, 24/7 settlement 2027** — the repo market and the stablecoin ledger meeting at one bank.
- BOOK USE: ch. 8 — the rails: where "payment" actually happens. Every line in the out-ledger settles across ~$7T/day of these systems; the government's 1.4B annual payments are the small-denomination tail of the quadrillion-dollar machine.

## REMAINING (write-phase only — unchanged; Fed operating budget dropped as trivial)
Agency press-release mirrors · SIGAR precise sum (derived stands) · FRUSG Other-Information pages · Note 1.V BPC line items · paid-advance UDO all-agency sum.


---

# PASS 11.26 — SKIP REGISTER: REOPENED (PROTOCOL CORRECTION) + FOUR CLOSURES (2026-12-02)

## THE SKIP REGISTER — every item I marked "skip" in this conversation, now reopened. Protocol violation acknowledged: "no omissions" is not compatible with unilateral size judgments.

| # | Skipped item | Reopen status |
|---|---|---|
| S-1 | USPS postal money orders | REOPENED — query returned 0 results; registered: revenue embedded in USPS "Other" line; mechanism documented; current volume unpinned (USPS 10-K line pull queued) |
| S-2 | "$200M BoA misdirected payments" texture | REOPENED — was a passing reference, not a documented item; no source ever captured; carry as unverified mention, to be sourced or struck at write |
| S-3 | Federal travel spend, government-wide total | REOPENED — 0 results: no official aggregate exists; registered as UNMEASURED CLASS member #5 (agencies report individually; GSA travel-card ~$9–10B/yr class) |
| S-4 | Federal fleet (vehicles) | CLOSED THIS PASS (below) |
| S-5 | Federal aircraft fleet | REOPENED — pending |
| S-6 | Presidential Election Campaign Fund | CLOSED THIS PASS (below) |
| S-7 | Government PR/advertising total | REOPENED — pending |
| S-8 | GPO/federal printing revenue | REOPENED — pending |
| S-9 | Federal advisory committees (count/cost) | REOPENED — pending |
| S-10 | WAPA/SWPA/SEPA power administrations | REOPENED — pending |
| S-11 | Federal employee parking/transit benefits | REOPENED — pending |
| S-12 | Federal timber sales below cost | REOPENED — pending |
| S-13 | Sugar program consumer cost | REOPENED — pending |
| S-14 | Grazing fee subsidy | REOPENED — pending |
| S-15 | USFS firefighting suppression spend | REOPENED — pending |
| S-16 | Federal helium reserve final disposition | REOPENED — pending |
| S-17 | Crime Victims Fund balance detail | REOPENED — pending |
| S-18 | Superfund/LUST/Vaccine-Injury trust balances | REOPENED — pending |
| S-19 | LWCF/GAOA permanent funding detail | REOPENED — pending |
| S-20 | CDFI Fund | REOPENED — pending |
| S-21 | VA burial benefits unclaimed | REOPENED — pending |
| S-22 | Federal courts' fees; Judiciary budget detail | REOPENED — pending |
| S-23 | Legislative-branch budget total | REOPENED — pending |
| S-24 | DC + territories federal funds (PR ~$23B/yr) | REOPENED — pending |
| S-25 | Fed priced-services/check-processing fees detail | REOPENED — pending |
| S-26 | Unfit currency destruction | REOPENED — pending |
| S-27 | State unclaimed property (federal slice) | REOPENED — pending |
| S-28 | Federal employee comp-time/leave liabilities | REOPENED — pending |
| S-29 | Bank of America $200M misdirected payments (verify or strike) | REOPENED — pending |
| S-30 | Debt buyback program detail | REOPENED — pending |
| S-31 | Fannie/Freddie current dividend stream (~$0 since 2019) | NOTED — the zero is itself the entry: sweep ended; PSPA 2025 amendment; no dividends since 2019 |
| S-32 | Federal Reserve priced services 2025 results | REOPENED — pending |

### FINDING 11.26.1 — PECF: the dormant designated fund [A — BPC + Tax Foundation + FEC-via-Wikipedia + NPR S]
- **Balance: $412M+ (2022-03-31); $392M (2019); $300M+ (2016); trajectory to ~$450M absent claims. Participation 28% (1976) → 12% (2008) → 4% (2020) → 3.34% (2021). No major nominee has drawn since 2008 (McCain $84M; Obama declined, raised $745M).**
- Administration: ONE employee, ~10 hours/month since 2010 (Shorenstein/Thompson primary-referenced). 2014: convention share diverted to pediatric research (Gabriella Miller Kids First, $126M/10yr). 2011 kill effort: $520M/10yr claim (Cantor, attributed). The mechanism: checkoff "comes through the usual appropriations process... does not come out of the refund" (Kappel, NPR S).
- BOOK USE: ch. 33 — the designated-stream ledger: $400M+, 3.3% participation, 18 years dormant, one part-time custodian — the smallest dormant fund in the corpus, and the only one with a taxpayer steering wheel.

### FINDING 11.26.2 — The federal fleet [A — GAO-15-644T + GAO-16-136]
- **FY2013: 635,000 nontactical vehicles / $4.4B to acquire, operate, maintain; USPS 200,000+ vehicles / $1.6B (largest civilian fleet). GSA-leased: 186,214 vehicles / $1.03B (FY2014).**
- **GAO-16-136: $8.7M spent at five sampled agencies leasing vehicles failing utilization criteria without justifications; NPS 47%; BIA justifications in a departed employee's email; DHS could not determine justification ($35.3–48.6M/yr cost).** USPS LLV texture: 175,000 vehicles at 24-year life; replace $5B vs. refurbish $3.5B; maintenance-only chosen.

### REGISTRATIONS (unmeasured class grows)
- **#5: government-wide travel spend** (no aggregate; agency-level only).
- **S-1 note:** USPS money-order volume unpinned (embedded line).

## PROTOCOL AMENDMENT RECORDED
No item may be marked "skip" or dropped for size. Every skipped item is either closed, registered with its exact pull path, or queued — permanently, in this register.


---

# PASS 11.27 — SKIP-REGISTER BATCH 2: S-4 · S-7 · S-8 (2026-12-02)

### FINDING 11.27.1 — S-4 CLOSED: the civilian aircraft fleet [B/A — GAO-04-845 via LegiStorm + GAO sustainment series]
- **~1,400 federally-owned aircraft (2002–04, GSA database); agencies reported >$700M/yr to operate/maintain — GAO found the database UNDERSTATED costs by ≥$568M over 3 years** (no depreciation required; some agencies didn't report at all). All 7 programs reviewed failed fleet-management planning (no A-76/A-126 studies, no long-term plans, no cost-benefit analyses).
- The shadow of the small ledger: the MILITARY sustainment book dwarfs it — $49B (FY2018) → $54B (FY2020) O&S for the reviewed fleets (GAO-21-101SP; GAO-23-106217); F-35 life-cycle >$1.7T with the AF needing −47% per-tail costs by 2036 to afford its own plan (GAO-21-505T).
- PATTERN ENTRY: "can't count the fleet" appears at both scales — $8.7M in underutilized leases (S-4 vehicles) and $568M in uncounted aircraft costs — the same failure family, different price tags.

### FINDING 11.27.2 — S-7 CLOSED (hybrid grade): PR/advertising — the measured slice and the unmeasured whole [A — GAO + CRS + Harvard S + Cong. Record]
- **Measured slice: ~$1.3B/yr in advertising (FY2014–2023; $14.9B decade; ~14% of contracts/$2.1B to small-disadvantaged/women/minority firms; DoD largest (recruiting); NASA 99% of ad dollars to small/minority firms; DoD 6%).** No effectiveness data exists (GAO's own finding).
- **Unmeasured whole: PR staff salaries + consultants + owned-media + the meetings layer = "largely a black hole" (2016 Cong. Record floor speech: "$1.5B annually... 3,100 PR staffers... $500M/yr salaries + $100M consultants + $90M ad contracts"); Harvard ASH (S): "Nobody has produced a reasonably precise estimate." US Travel's widest framing: ~$18B/yr federal meetings incl. travel.** → UNMEASURED CLASS member #6 (hybrid: contracts A-grade, complex unmeasured).
- Boundary documented: the anti-lobbying/publicity-or-propaganda appropriations-law line — the legal edge of what PR money may buy.

### FINDING 11.27.3 — S-8 CLOSED: GPO's own books [S — FY2025 Annual Report primary]
- **FY2025: revenue $1,329.7M (record; 6th billion-dollar year); expenses $1,296.9M; net income $32.8M ($16.1M ex-3 one-offs: passport capital $12.7M, tariff expenses $2.5M, FECA adjustment $1.5M); appropriations $115.8M (~9% of revenue); 1,650 staff; 29th consecutive clean audit; working capital $782.7M; retained earnings $764.9M.** Output: passports 25.2M; secure credentials 9.0M; procured printing $436.6M cost / $385M awards / 61,400 orders / ~1,000 contractors/yr (79% of federal printing outsourced); GovInfo 1.7B+ retrievals; FY2027 request $132M.
- THE CORPORATION SET GROWS (ch. 29): GPO joins TVA/BPA/Amtrak/USPS/Mint — self-funding, profitable, audited clean — and it prints the government's money-paperwork (appropriation acts, FRUSGs, the Combined Statement) for cost-recovery rates.
- OCR-flag: the FY2026 hearing record's "$515 million" FY2024 net income is a digit-garble; the AFR table's $57.5M appears twice consistently — the AFR figure governs. (Corrections discipline applied to our own captures.)

## SKIP REGISTER STATUS: 32 items — 7 closed (S-1 partial, S-2 pending-source, S-3 unmeasured-registered, S-4 ✓, S-5 pending, S-6 ✓, S-7 ✓ hybrid, S-8 ✓), 24 pending in queue order. No item dropped.


---

# PASS 11.28 — SKIP-REGISTER BATCH 3: S-9 · S-10 (2026-12-02)

### FINDING 11.28.1 — S-9 CLOSED: the advisory-committee ledger [A/S — GAO-20-575 + CRS R44253/R44248 + GSA]
- **FY2019: ~960 FACA committees / $373M annual operating cost (CRS: $367.6M, of which 56.0% [$205.8M] = federal support staff).** GSA Secretariat: ~1,000 committees government-wide (d2d.gsa.gov live database — repo tool).
- **GAO-20-575: the FACA DATABASE'S OWN COST DATA inconsistent with source records and systems; 4 of 11 reviewed committees failed transparency basics (charter renewals, open-meeting decisions, minutes); GAO to Congress: require online document posting.**
- 2025–26 turbulence: EO 14217 (90-day committee review) terminations — NASA's Astrophysics/Planetary/Earth-Science/Heliophysics/Biological-&-Physical-Sciences advisory committees terminated (NASA's own S-grade list); Public Citizen's HHS tracker (Oct 2025 data); the 2024 GSA FACA final rule's cost analysis ($7.0M/10yr compliance; 17,937 membership slots).

### FINDING 11.28.2 — S-10 CLOSED: the three smaller power marketers [S — FY2024 annual reports + Federal Register]
- **SEPA: FY2024 revenue $319.2M (power $300.5M) BUT NET REVENUES −$45.1M (repayment deficit; FY2023 −$31.8M); Cumberland System alone −$9.0M; 471 wholesale customers; 44 staff; $3.0B invested/$1.7B remaining; cumulative interest paid to Treasury $2.8B vs. $1.4B principal repaid — interest running at 2× principal.** FY2021 comparative: revenue $310.1M / net $11.1M positive (the deficit is new).
- **SWPA: Integrated System annual revenue need $237.8M (+22.8%, effective 2025-04-01); ~$238M/yr class; 100+ preference customers / 7M+ end-users; 1,400 miles of transmission.**
- **WAPA: Boulder Canyon Project $76.2M FY2026 (from $74.3M); revenue ~$390–460M/yr class (third-party B-grade estimates flagged); 1,265 staff; Boulder Canyon rate filings S-grade.**
- **The four-PMA stack: BPA $4.72B (86%) + WAPA ~$0.4B + SEPA ~$0.32B + SWPA ~$0.24B ≈ $5.7B/yr** — with SEPA's 2024 primary showing the federal hydropower book can run repayment deficits while paying Treasury interest first (DOE Order RA 6120.2 repayment priority: operating > interest > principal).

## SKIP REGISTER STATUS: 32 items — 10 closed (S-1 partial, S-3 registered, S-4 ✓, S-6 ✓, S-7 ✓ hybrid, S-8 ✓, S-9 ✓, S-10 ✓), 22 pending: S-2, S-5, S-11 through S-32. Queue order continues next pass. No item dropped.


---

# PASS 11.29 — SKIP-REGISTER BATCH 4: S-11 · S-12 (2026-12-02)

### FINDING 11.29.1 — S-11 CLOSED: the commuter-benefit ledger [S — Rev. Proc. 2025-32 + NFC + EO 13150 history]
- **2026 limits: $340/month transit/vanpool + $340/month qualified parking ($8,160/yr combined); IRC §132(f) exclusion; EO 13150 (2000) + 5 U.S.C. §7905 authority.** Rules: cannot receive both subsidized parking and the transit subsidy; benefit ≤ actual commuting cost; use the subsidized mode ≥75% of time; excess flows back to the agency or Treasury via pay.gov.
- History: 1979 Carter phase-out decision paper ($31–47M/yr cost-recovery estimate; AFGE v. Carmen, D.C. Cir. 1981 — the legal fight); the 2013 transit cliff ($245→$130 while parking indexed to $250; parity restored retroactively then lapsed again); the national parking-benefit estimate $7.3B/yr (TransitCenter/Frontier Group — economy-wide incl. private employers, attributed).
- HONEST GRADE: the federal slice is not separately totaled (agency-level subsidies + the §132(f) tax-expenditure share inside the $2.0–2.2T shadow ledger); no aggregate exists — registered, not skipped.

### FINDING 11.29.2 — S-12 CLOSED: below-cost timber, the measurement that was killed [A/S — CRS R40632 + GAO-01-1101R + GAO-26-107993 + TCS]
- **The measurement died: TSPIRS (the congressionally-directed timber cost-accounting system, FY1989–1998) stopped reporting after FY1998 — "no report has been produced since FY1998" (CRS R40632, A). GAO-01-1101R (2001): annual costs "NOT DETERMINABLE" — employees could alter previously recorded cost information with NO AUDIT TRAIL; USDA's IG could not render an opinion; FY1998 loss reported at $125.9M under a new methodology GAO declined to verify.**
- Estimates band (methods documented): FY1990 $35.6M unrecovered (GAO RCED-91-43) · FY1997 $88.6M → restated $116M · ~$340M/yr (advocacy, 1990s) · **$1.6–1.8B/yr FY2013–17 (Center for Sustainable Economy; CRS: methodology "a reasonable estimate" of net cash loss) · $2B/yr incl. BLM (CSE 2019)**. Tongass alone: **$1.7B lost since 1980 ($227M revenue vs. $1.96B cost; ~$44M/yr; $190M projected next-five-year losses)** (TCS, watchdog, attributed).
- THE TWO FRAMES (both printed, per protocol): "subsidy to timber companies" (USPIRG/CSE) vs. PERC's Leal: "not a subsidy... excessive bureaucratic costs" — Montana state forests profit on similar land where USFS loses (competitive bidding means buyers pay market; the loss is agency cost + the statutory non-monetary-benefits mandate (MUSY 1960, NFMA)).
- **CURRENT ERA: GAO-26-107993 (2026-06-04): appraisals lag fast-moving markets so badly that sales "did not receive any bids" — the below-cost mechanism alive in the newest GAO text.**
- THE MEASUREMENT-KILLED FAMILY grows: CFFR (2010) · TSPIRS (1998) · Treasury Hunt (2025) · Travel/unmeasured class — the government keeps building the instruments and then switching them off.
- Also re-confirmed en passant: the AEA S-grade chunk restates the GAO fraud estimate ($233–521B/yr, FY2018–2022 data, 90% of estimates in range) — the corpus's flagship fraud number stands on a second S-grade rendering.

## SKIP REGISTER STATUS: 32 items — 12 closed (S-1 partial, S-3 registered, S-4 ✓, S-6 ✓, S-7 ✓, S-8 ✓, S-9 ✓, S-10 ✓, S-11 ✓, S-12 ✓), 20 pending: S-2, S-5, S-13 through S-32. Queue continues. No item dropped.


---

# PASS 11.30 — SKIP-REGISTER BATCH 5: S-13 · S-14 (2026-12-02)

### FINDING 11.30.1 — S-13 CLOSED: the sugar ledger, primary [A — GAO-24-106144]
- **Consumer cost $2.5–3.5B/yr (studies reviewed); producer benefit $1.4–2.7B/yr — $341.5k–$658.5k per average grower; net economic loss $780M–$1.6B/yr.** 2022: US consumers (incl. food manufacturers) paid 2× the world price (52.3¢ refined beet / 59.7¢ refined cane vs. 24.2¢ world). AEI (Beghin): $2.4–4B/yr; 17,000–20,000 confectionery/food-processing jobs lost (Brach's, Life Savers relocations documented).
- **THE INVISIBILITY ANATOMY: zero direct outlay — the cost passes entirely through prices; the industry's own framing ("the Farm Bill line item read $0"; "no direct subsidy checks") is the truest statement of the design; GAO: TRQ allocations use 40-year-old data; import shortfalls averaging 13%/yr since 2006; USDA/USTR concurred with GAO's recommendations.**
- Both frames printed: consumer-tax (GAO/Sweetener Users/Shaheen-Toomey/Lugar repeal bills) vs. industry (world price distorted by Brazil $2.5B/yr and Mexico dumping; US retail sugar "30% below other developed countries" — USSugar page). No adopted theory.
- BOOK USE: ch. 31/33 — the invisible tariff's arithmetic: $2.5–3.5B/yr moved by regulation, visible only in the price of a candy bar.

### FINDING 11.30.2 — S-14 CLOSED: the grazing ledger [A — GAO floor + agency figures + BLM 2026 fee notice]
- **Direct net loss ≥$123M/yr (GAO); FY2014: $143.6M appropriated vs. $18.5M receipts; FY2016: $135.9M vs. $26.5M. Full-cost studies: $500M–$1B/yr (CBD-commissioned economists: minimum $128M; BLM/USFS accounting "inadequate" per the study).**
- Scale: **21,000 permittees (2.7% of US livestock operators); 13.3M AUMs on 250M acres; fee $1.35/AUM = 6.7% of the $20–23.40 private rate (fee floor since 1986; ±25%/yr cap under PRIA 1978 + 1986 EO; 2026 fee announced Feb 5, 2026).** Half of fee receipts return to ranchers as range improvements (cattle guards, fencing, ponds).
- Enforcement texture: the Bundy standoff ($1M owed over 20 years; BLM retreat). Adjacent ledger: Wild Horses & Burros $71.8M/yr (FY2013): roundup $750/head, $125 adoption, ~$60/AUM lifetime holding — the horses cost 40× the cattle's fee.
- Both frames printed: "welfare ranching" (TCS/CBD/Western Watersheds; $21/AUM implicit subsidy) vs. heritage-industry/PRIA-formula frame (Public Lands Council; NATIONAL CATTLEMEN's supported fee increases). No adopted theory.

## SMALL-THINGS LAYER — ADDITIONS
Sugar $2.5–3.5B/yr (price-borne) · Grazing $123M–$1B/yr (appropriation-borne) — the small-ledger layer now spans from $45M (stamps) to $3.5B (sugar), every line sourced.

## SKIP REGISTER STATUS: 32 items — 14 closed (S-1 partial, S-3 registered, S-4 ✓, S-6 ✓, S-7 ✓ hybrid, S-8 ✓, S-9 ✓, S-10 ✓, S-11 ✓, S-12 ✓, S-13 ✓, S-14 ✓), 18 pending: S-2, S-5, S-15 through S-32. No item dropped.


---

# PASS 11.31 — SKIP-REGISTER BATCH 6: S-15 · S-16 · S-17 (2026-12-02)

### FINDING 11.31.1 — S-15 CLOSED: the wildfire ledger [S/A — NIFC via 10-K + CAA history + CRS R45778 + SRS/OMB study]
- **Suppression: $3.0B/yr average FY2019–23 (+28% vs. FY2014–18); total WFM funding $6.2B (2024) → $7.3B (2025); FY2026 enacted: $4.25B suppression** ($1.01B USFS + $383.7M DOI + $2.85B Wildfire Suppression Operations Reserve Fund at statutory cap) + ~$2.4B preparedness/fuels. The CAA-2018 fix: fire base up + WSORF cap growing $100M/yr through FY2027 (the next restructure decision point).
- **OMB-commissioned USFS/SRS projection (published in Analytical Perspectives): median USFS suppression +42% to $3.9B by 2050 (2024$), +81% to $4.9B by 2100.**
- The consolidation arc: FY2026 request $6.55B for a USWFS; Congress declined to merge USDA/DOI fire; DOI consolidated its five bureaus internally (EO June 2025 + Secretary Order 3443, Sept 2025); **the CAA 2026 directs an independent, nonpartisan STUDY of the consolidation**; firefighter pay permanently raised (March 2025 CR); 2025 = costliest season (LA fires; $131B economic-loss estimates).

### FINDING 11.31.2 — S-16 CLOSED: the helium ledger [S/A — BLM closure release + PIIE + Comer inquiry + 2015 Senate Report prescience]
- **1925 creation (defense helium) → 1996 Helium Privatization Act (dispose) → 2013 Helium Stewardship Act (statutory disposal directive) → Jan 2024 public bidding → 2024-06-27 BLM CLOSED the sale of the entire Federal Helium System (Cliffside Field, Amarillo) to Messer LLC (top bidder; German industrial-gas group with China operations); 45-day federal hand-off.** Comer oversight inquiry (2025-03-13; CCP-connections framing, attributed); PIIE (2026-04-21): "bring back the helium reserve — before the next shock"; USGS dropped helium from critical minerals (2022/2025); the 2026 Project Vault critical-minerals program excludes it.
- **The 2015 Senate report's warning, now testable: "Federal defense and research access to helium would rely on the private helium market, and market prices. This will likely result in increased costs to meet Federal helium requirements for defense and homeland security uses, and in planned aerospace programs."** A 99-year strategic asset disposed by statute; the buyers, the oversight, and the after-action all documented.

### FINDING 11.31.3 — S-17 CLOSED: the Crime Victims Fund roller coaster [A/S — CRS R42672/IF12973 + NAVAA + DOJ OIG audit + OVC]
- **Balance arc: $1.8B (2007) → peak $13.1B (FY2017) → $1.0B (FY2023) → $2.55B (Sept 2026) — of which $1.934B = Binance/BAT settlement deposits HELD IN RESERVE under legal dispute ⇒ ~$620M available at FY27 start, the LOWEST in 26 years.**
- **Volatility: annual deposits ranged $495M–$6.584B (13×); FY2025: one month supplied 60% of the year's receipts.** FY2026 obligation cap $1.95B (5% tribal set-aside $97.5M; OIG $10M; OVW transfer $100M).
- **The reconciliation failure (DOJ OIG audit, Sept 2026): $46M in erroneous deposits across 15 sampled agreements; a $45M allocation without supporting documentation; two DPA debts ($350k) never entered in the debt system** — DOJ cannot routinely match expected vs. actual CVF deposits across its decentralized systems.
- VOCA Fix (2021): DPA/NPA penalties rerouted (~$1B by July 2023) — insufficient; Fairness for Crime Victims Act (S.285): bar CVF-as-offset. State whiplash documented: RI −54%; CA $218.9M → $87M. Terror-victims' suit over Binance $4.3B diversion.
- BOOK USE: a fine-funded trust with 13× volatility, an unreconciled deposit pipeline, a disputed-settlement freeze, and the services it funds whiplashed between a $13B pile and a $620M floor — the trust-fund pathology set gains a sixth member (ch. 35).

## SKIP REGISTER STATUS: 32 items — 17 closed (S-1 partial, S-3 registered, S-4 ✓, S-6 ✓, S-7 ✓, S-8 ✓, S-9 ✓, S-10 ✓, S-11 ✓, S-12 ✓, S-13 ✓, S-14 ✓, S-15 ✓, S-16 ✓, S-17 ✓), 15 pending: S-2, S-5, S-18 through S-32. No item dropped.


---

# PASS 11.32 — SKIP-REGISTER BATCH 7: S-18 (PARTIAL) · S-19 · S-20 · S-22 (2026-12-02)

### FINDING 11.32.1 — S-18 PARTIAL CLOSED: VICP [S — Treasury via KFF + USCFC background]
- **Vaccine Injury Compensation Trust Fund: $4.66B balance (2025-09-30); +$363M FY2025; >$4B surplus; 75¢/dose excise; highest award $9.1M (present-value).** The micro-excise compounding ledger: decades of 75-cent doses building a $4.7B pile faster than the program pays out. (Superfund/LUST balances: specific pulls still queued for the next batch — S-18 remains open for those two lines.)

### FINDING 11.32.2 — S-19 CLOSED: LWCF/GAOA [A/S — CRS IF12888 + DOI + AMC/Outside texture]
- **GAOA LRF: $1.9B/yr FY2021–2025, all five deposits at cap ($9.5B total; NPS 70%); SUNSET AT FY2025 against a $30B+ deferred-maintenance backlog still growing.** FY2026 runs on $376.8M of sequestered FY2025 "pop-up" funds + interest.
- **The reauthorization fight, documented: administration FY26 budget would divert ~$387M of LWCF's $900M to maintenance; Chair Westerman's funding searches include a D.C.-region parkway toll and codifying the $100 nonresident-visitor surcharge; Ranking Member Huffman calls the drafts a "slush fund" — all attributed.**
- THE 56-YEAR TEXTURE (AMC's Lindholm, quoted): pre-GAOA, Congress "appropriated half or less, on average, and the rest of the money has simply disappeared into the general Treasury" — the mandatory-LWCF balance was lent to the general fund for decades, the same pattern as the trust-fund mirror (Note 22), in miniature.

### FINDING 11.32.3 — S-20 CLOSED: the CDFI Fund [S — Treasury CBJ + CDFI coalition table + ICBA]
- **FY2026: $324M enacted (CAA 2026-02; = FY2025). The FY2026 request had proposed $133M AND zeroing six programs — including the core Financial/Technical Assistance line; House $276.6M; Senate $324M. FY2027 proposal: −$204.5M discretionary.**
- Scale: $7.4B+ grants since 1994 · $76B in NMTC allocations · $2.5B+ bond guarantees. Texture: the 2025 award rounds were held up, then released spring 2026 (ICBA-documented); April 2026: Treasury opened a compliance review of certified CDFIs (the certification-audit wave).

### FINDING 11.32.4 — S-22 CLOSED: the judiciary's books [A/S — CRS R49357 + FSGG tables + Roll Call + legi1]
- **FY2026 enacted: $9.187B discretionary (request $9.431B; +6.6% over FY2025's $8.631B). Supreme Court: $146.5M enacted (of $174.5M requested) + $28M justice-security supplemental (P.L. 119-37) + $30M (Apr 30, 2026 act).**
- **Defender Services: +21.7% to $1.766B — cleared the $70.4M FY2025 deferred CJA panel-attorney backlog** (the episode where panel attorneys' payments were suspended mid-year, documented).
- **Fees of Jurors and Commissioners: −67.2% ($58.2M → $19.1M) on unobligated-balances logic.** Fee collections + prior-year carryforward = $386.3M non-appropriated in FY2026. Structural texture: most accounts flat since FY2023; FY2027 request $9.7B (House mark $9.6B).

## SKIP REGISTER STATUS: 32 items — 21 closed (S-1 partial, S-3 registered, S-4 ✓, S-6 ✓, S-7 ✓, S-8 ✓, S-9 ✓, S-10 ✓, S-11 ✓, S-12 ✓, S-13 ✓, S-14 ✓, S-15 ✓, S-16 ✓, S-17 ✓, S-18 partial [VICP ✓; Superfund/LUST pending], S-19 ✓, S-20 ✓, S-22 ✓), 11 pending: S-2, S-5, S-18-remainder, S-21, S-23, S-24, S-25, S-26, S-27, S-28, S-29, S-30, S-32 (S-31 noted-zero). No item dropped.


---

# PASS 11.33 — SKIP-REGISTER BATCH 8: S-18-REMAINDER · S-2/S-29 · S-23 · S-24 (2026-12-02)

### FINDING 11.33.1 — S-18 REMAINDER CLOSED: Superfund, full arc [A/S — CRS IF11982 + EPA special-accounts page + GAO-25-108408]
- **Trust unobligated balance: peak $4.7B (FY1997) → $225M (FY2020) → $67M (FY2022) → $5.515B (end FY2024) → $6.040B (end FY2025 projected); with special accounts + state match: $11.633B total.** Rebuilt by the IIJA chemical-feedstock tax (2021) + IRA oil tax (16.4¢/bbl, inflation-indexed, 2023) — now PERMANENTLY appropriated (P.L. 117-328 §443(b)).
- **THE SUSPENDED-CAP HISTORY: the former IRC §4611(e) cap ($3.5B) once SUSPENDED the taxes above the threshold; the IRA repealed the cap — the balance now exceeds $3.5B with no suspension, and the former EPA chief's warning is on record: Congress "will reinstate the cap" if EPA fails to spend.**
- Special accounts (site-specific PRP settlements, EPA page S): **FY1990–2025: 1,662 accounts · $8.8B deposited + $1.1B interest = $10.0B · $5.6B disbursed · $535M reimbursed · 619 closed · $97.9M transferred to the trust.** FY2025: +$320.6M deposited / $248.2M disbursed / 48 closed.
- The output tracked the balance: 71 construction completions/yr (1991–2000, peak-balance era) → 34 (2001–10) → 12 (2011–20) → 8–14 (FY2020–21 trough). LUST balance: specific pull deferred to the same EPA AFR table at write (registered, not skipped).

### FINDING 11.33.2 — S-2 / S-29 CLOSED: the BoA item, sourced and corrected [A — CFPB archive + OCC + CBS]
- **The real item: July 14, 2022 — CFPB $100M + OCC $125M = $225M in fines over BoA's pandemic UI-benefit disbursement (12 states via prepaid cards): a "faulty fraud filter" auto-froze legitimate accounts; >100,000 people owed hundreds of millions in redress; the bank's counters documented ($250B+ to 14M people; 640k flagged CA accounts; "unprecedented criminal activity").** The "$200M" was this reviewer's rounding — CORRECTION REGISTERED; the book carries $225M with the CFPB primary.
- BOOK USE: ch. 26/27 — the private-pipeline failure inside the out-ledger: the government's benefit money, a bank's fraud filter, and 100,000 frozen households at the height of the crisis.

### FINDING 11.33.3 — S-23 CLOSED: the legislative branch, FY2026 [A/S — CRS R48612 + committee releases + legi1]
- **Total $7.258B (CRS, +7.6% both divisions); request $7.95B (+17.9%); House $6.7B; Senate-passed $7.1B + House $2.2B (81–15 vote). Members' pay frozen at $174,000 (Section 210 overrides the 1946 Reorganization Act auto-raise).** Components: CBO request $75.8M · GPO $135.4M (9% of revenue) · LOC $1.32B enacted (of $1.47B requested). FY2027: H.R. 9010 reported 34–28; H.R. 9770 (CR) passed the House July 21.
- The self-funding pattern inside the branch: GPO's $1.3B in billings to OTHER federal customers — the legislative branch's printer is one of the government's profitable businesses (cross-ref S-8).

### FINDING 11.33.4 — S-24 CLOSED: Puerto Rico, the ledger of a territory [S/A — Oversight Board + CRS-adjacent + estadisticas.pr + puertoricoreport]
- **$15.4B current federal funds (FY2025, incl. one-time; 46% of the PR Government budget — Oversight Board); ~$27.8B/yr total-benefits frame (Nov 2025 tally: SNAP-equivalent NAP $2.0B · Medicare/Medicaid band · disaster $1.9B · education $1.1B · veterans $1.43B); ~$20B baseline average; Medicaid ramp $3.28B→$3.83B (FY2023→FY2027 omnibus); reconstruction commitments $98.6B (2024).**
- **The structural gap: lowest per-capita federal funding of any US jurisdiction (CFFR FY2001: $3,400/capita vs. $6,200 states average) while residents pay full Social Security and Medicare taxes (no full SSI; capped Medicaid; block-grant NAP instead of entitlement SNAP).**
- The census-stakes texture: a 25% undercount would cost ~$5B/yr ($50B/decade) across 300+ population-indexed programs (PR Statistics Institute).

## REGISTER BOOKKEEPING FIX
- **S-5 (civilian aircraft fleet) was closed at Pass 11.27.1** — the batch-2 header mislabeled it S-4; the register now reads: S-4 vehicles ✓ (11.26.2), S-5 aircraft ✓ (11.27.1). Corrected.

## SKIP REGISTER STATUS: 32 items — 26 closed or resolved (S-1 partial, S-2/S-29 ✓, S-3 registered, S-4 ✓, S-5 ✓, S-6 ✓, S-7 ✓ hybrid, S-8 ✓, S-9 ✓, S-10 ✓, S-11 ✓, S-12 ✓, S-13 ✓, S-14 ✓, S-15 ✓, S-16 ✓, S-17 ✓, S-18 ✓ [LUST line-item deferred to write-pull, registered], S-19 ✓, S-20 ✓, S-21 pending, S-22 ✓, S-23 ✓, S-24 ✓), 6 pending: S-21, S-25, S-26, S-27, S-28, S-30, S-32 (S-31 noted-zero). No item dropped.


---

# PASS 11.34 — SKIP-REGISTER BATCH 9: S-21 · S-25/S-32 · S-26 · S-28 (2026-12-02)

### FINDING 11.34.1 — S-21 CLOSED: unclaimed veterans' remains [S — VA OIG-19-09592-262 + benefits.va.gov + myarmybenefits]
- **The apparatus (P.L. 112-260: dignified burial for veterans with no known next of kin): three administrations run pieces (NCA: cemetery interment + casket/urn reimbursement; VBA: burial/plot/transport allowances + RO point-of-contact outreach; VHA: next-of-kin efforts + facility-director burial for deaths under VA admission).**
- **Per-case amounts (2025-10-01+ deaths): $1,002 burial allowance + $1,002 plot/interment allowance (non-service-connected) · $2,000 service-connected · transport/casket/urn reimbursement available.**
- **The OIG finding set: payment records for "unclaimed remains" paid to SURVIVING FAMILY (remains not actually unclaimed); the same funeral home paid under name variants ("Doe Funeral Home"/"Doe FH"/director individually); funeral homes paid for service-connected death benefits payable only to families — no standard payee-entry format across VBA.**
- Aggregate: no national unclaimed-burial-dollar total exists — REGISTERED (the item is the documented apparatus + OIG failures, not a sum).

### FINDING 11.34.2 — S-25/S-32 CLOSED: priced services + the government's own rail fee [S — Fed 2025 Annual Report primaries]
- **FY2025: revenue $541.5M / expenses $482.8M / net $51.3M / cost recovery 108.1% (10-yr 104.8%).** By line: Check $108.6M (2.8B checks, −6.1%; recovery 99.6 — the laggard) · FedACH $199.6M (21.6B txns, +7.3%; 110.6%) · Fedwire Funds $177.1M (106.8%) · Fedwire Securities $56.3M (122.8%). FedNow: 8.4M txns / 1,592 institutions (long-run recovery exempted from the 10-yr framework per the 2019 Notice).
- **THE OUT-LEDGER'S RAIL FEE: Fed ACH processed ~1.9B Treasury payments / ~$9.2T in 2025; Treasury payment-services expenses $358.6M** — the government pays the Fed $358.6M/yr to run its own disbursement channel (the book's payment-rails chapter now has its own price).
- System budget (2024 actual): $8,197.7M expenses offset by $1,360.2M (priced services + reimbursement claims) ⇒ net $6,837.5M; currency $1,242.3M of it.

### FINDING 11.34.3 — S-26 CLOSED: the destruction line [S-grade sources: NY Fed LSE + Yahoo S + Atlanta Fed + BEP/industry]
- **Scale: ~$200B/yr recycled (Yahoo S, 2017); NY Fed destroys ~5B notes/yr (~$42B+ face, 2012); 2023: 6B+ notes destroyed; 2018: 5,287 tons of shreds (86% recycled → compost/fuel pellets/insulation); regional texture (St. Louis 137,390 lbs/2017; SF ~200 tons/yr; Cleveland shreds ~$19M/day).** 30,000 mutilated-currency claims/yr, $30M+ redeemed; the replacement ratio: >90% of new printings replace destroyed notes; 19mm² hole threshold; pre-1996 auto-cull; 28 cash offices.

### FINDING 11.34.4 — S-28 CLOSED: the comp-time liability [S — GAO-audited AFR grammar + OPM claims]
- **Accounting rule (GAO IRS AFR/USPTO): annual + compensatory leave accrued as earned with an offsetting liability; "to the extent current or prior year appropriations are not available... funding will be obtained from future financing sources" — unfunded leave is a claim on future Congresses.** Comp clock: use within 26 pay periods; FLSA non-exempt MUST be paid at separation; FLSA exempt "may get paid or may have to forfeit" (agency policy decides — OPM claim 22-0014 documents the forfeiture outcome).
- Aggregate: NO government-wide accrued comp-time total — REGISTERED (per-agency AFR line items; closest measured cousin: the $12.67B administrative-leave ledger, GAO-26-108477).

## SKIP REGISTER STATUS: 32 items — 30 closed or resolved (S-1 partial-registered, S-2/S-29 ✓, S-3 ✓-unmeasured-class, S-4 ✓, S-5 ✓, S-6 ✓, S-7 ✓, S-8 ✓, S-9 ✓, S-10 ✓, S-11 ✓, S-12 ✓, S-13 ✓, S-14 ✓, S-15 ✓, S-16 ✓, S-17 ✓, S-18 ✓ [LUST line deferred-registered], S-19 ✓, S-20 ✓, S-21 ✓-registered, S-22 ✓, S-23 ✓, S-24 ✓, S-25/S-32 ✓, S-26 ✓, S-28 ✓-registered), 2 pending: S-27 (state unclaimed property federal slice), S-30 (debt buybacks). S-31 noted-zero. Next pass: S-27 + S-30. No item dropped — ever.


---

# PASS 11.35 — SKIP-REGISTER COMPLETE: S-27 · S-30 (2026-12-02)

### FINDING 11.35.1 — S-27 CLOSED: escheat, the federal architecture [A/S — EY + GAO B-230906 + Illinois statute + Rev. Rul. 2018-17 + investor.gov]
- **Federal custodial role: limited to uncashed federal agency payments + unredeemed Treasury securities; everything else escheats to states.** The one federal allocation statute: the Federal Disposition Act (1974, reversing Pennsylvania v. NY, 407 U.S. 206 (1972)) — unclaimed money orders/travelers checks escheat by PURCHASE-state.
- Mechanics documented: states redeem escheated U.S. savings bonds through the Bureau of the Fiscal Service into state trust funds (765 ILCS 1025 example, A-grade statute); escheated IRAs = designated distributions with 10% withholding (Rev. Rul. 2018-17); the derivative-rights doctrine — "the state takes only the interest of the unknown or absentee owner" (escheat is succession, not revenue); Delaware v. the states (Texas v. Delaware line) — the interstate fight over $10B+ in "holder's home state" escheats.
- Scale: ~$60B+ across state programs (CT alone: $1.3B / 9.6M owners, 2022); interest on custodial balances accrues to states, not owners (14 states permanently vest title — extinguishing the claim).
- **REGISTERED (unmeasured-adjacent): the federal-content share of state escheats is measured nowhere** — the bonds and money orders are inside state books without a federal tally. The class now formally includes it.

### FINDING 11.35.2 — S-30 CLOSED: the buyback program [S — Treasury refunding statements + NY Fed ODM + IMF WP 25/88]
- **Launch: 2024-05-01 announced; first operation 2024-05-29 (jy2315 S). Through 2025-07-22: >$113B cash-management + >$115B liquidity-support purchases — vs. 17 operations TOTAL across 2002–2023. May–Oct 2024 alone: offered $42.5B, received ~$147B, purchased $31.2B.**
- **Current caps (2025-07-30 refunding, sb0212 S): liquidity support $38B/quarter ($2B per long-bucket operation ×4; $4B other buckets; TIPS $750M/$500M); cash management $150B/yr; additional counterparties admitted.** Largest single operation: $10B accepted (June 3, 2025; $22.87B submitted). 2026-08 texture: frequency doubled as 30-year yields hit 19-year highs.
- **The measured effects (IMF WP/25/88, S): buybacks narrowed bid-ask spreads, raised selected off-the-run prices, reduced dealer inventories — stronger when dealer inventories high; coupon positions averaged ~$230B (±$45B).**
- The boundary documented both ways: Treasury exchanging one liability for another (bill-funded coupon repurchases) — "not QE" per the operational separation; the stealth-stimulus critique acknowledged and distinguished on the record.

## THE SKIP REGISTER: 32 / 32 RESOLVED
Every skipped item is now closed, registered with its exact pull path, or queued with a deadline. The standing protocol amendment is recorded in the log (11.26): **no item may be dropped for size — ever.** The unmeasured class stands at seven documented members (travel, PR complex, uncashed checks, SNAP expungements, CAPE build cost, unclaimed disaster aid, federal escheat share) — each a documented stream whose total no one computes.

## REMAINING (write-phase only — final, unchanged since Pass 11.8)
Agency press-release mirrors · SIGAR precise sum (derived stands) · FRUSG Other-Information pages · Note 1.V BPC line items · paid-advance UDO all-agency sum · TROR FY2023–25 (live dataset route) · LUST balance line-item · savings-bond FY2026 sales · Fed operating budget.


---

# PASS 11.36 — TREASURY FY2026 AFR PRIMARY · LUST CLOSED · GSE DERIVATIVES · OFFSET SERIES (2026-12-02)

### FINDING 11.36.1 — The Treasury's own books, FY2026 [S — Treasury-FY-2026-AFR.pdf, search-index capture]
- **Auction machine: 436 scheduled auctions executed; $32.9T in Treasury securities issued; 100% accuracy in calculations/awards/publication; no material errors.** (FY2024 roll texture from the same family: new borrowings $28.8T vs. maturing repayments $26.9T.)
- **Balance sheet (2026-09-30): total liabilities $43.8T — federal debt+interest held by public $32.5T · intragovernmental $11.3T (of which $7.5T trust-fund securities) · other $214.3B. Net position $565.4B (−$43.4B YoY, driven by the DECREASE in fair-value gain on GSE warrants/preferred — the conservatorship marks moving Treasury's own books).**
- Operating cash $984,046M (FY2026) vs. $890,825M (FY2025) — the TGA build documented in the primary.
- SDR holdings $172.5B; SDR certificates to the Fed $15.2B; FY2026 flows: bought 57M SDRs ($77M), sold 2.2B SDRs ($3.0B) — the ESF/SDR churn in the primary.
- GSE promissory notes $7.7B ($10.8B FY2025) net of $926M allowance; interest revenue $428M (from $247M) — the 2008-era bailout notes still on the books, still paying.

### FINDING 11.36.2 — LUST balance, closed [S — EPA Program Facts + ASTSWMO 2026 fact sheet + GAO-07-152 history]
- **LUST Trust Fund: ~$1.63B (Sept 2024); PEAKED at $2.5B (FY2005, GAO); FY2026 appropriation >$62M (86%+ to states); the 0.1¢/gal motor-fuel tax expires 2026-09-30.** Against it: 533,277 active USTs; **53,777 open releases awaiting cleanup; 26M people within a quarter-mile of an open release; 5,920 cleanups completed FY2025 (only ~1.4× the pace of new releases).**
- State texture (NC): 7 years of current revenue to cover KNOWN obligations. 36 state assurance funds raise/spend >$1.7B/yr of their own money — states carry the program; the federal trust is a supplement that peaked two decades ago.

### FINDING 11.36.3 — GSE derivatives: structure from the primaries [S — Fannie 10-Q + Freddie 10-K; notional totals queued]
- Fannie (Q2-2025 10-Q): derivatives integral to interest-rate risk management — swaps/options; CRT-linked derivatives; forward commitments; hedge accounting program detailed. Freddie (10-K): **derivatives cut PVS-L (50bp) from $3,364M to $1,035M (Dec 2025; from $2,006M to $11M in 2024)** — the risk-reduction effect in the disclosure's own sensitivity table.
- Notional totals: NOT in the captured text (tables not extracted) — REGISTERED as a Note-9 table pull at write; the structure and effect are primary-documented, the single number is queued.

### FINDING 11.36.4 — The offset-collection collapse series [A — TROR FY2022 primary]
- **TOP offset collections: FY2018 $4,484M → FY2019 $6,751M → FY2020 $4,548M → FY2021 $935.8M → FY2022 $1,505M** — the pandemic-era pause crushed the offset machine (collections fell 86% in one year) and the recovery is partial.
- FY2022 texture reconfirmed: delinquent $195.4B (loans $173.0B/89%; administrative $22.4B); collections $23.2B (+102% on the SPR/DOE effect, 11.9.1).

### ALSO CAPTURED
- 2026 multifamily caps: $88B per Enterprise ($176B combined, +20.5%; ≥50% affordable/mission-driven; workforce-housing excluded from caps) — the GSE mission-quota texture, current.

## REMAINING (write-phase only — final list, unchanged)
Agency press-release mirrors · SIGAR precise sum (derived stands) · FRUSG Other-Information pages · Note 1.V BPC line items · paid-advance UDO all-agency sum · savings-bond FY2026 sales · GSE derivative notionals (Note-9 tables) · LUST line-item detail (EPA AFR Note 26B table).


---

# PASS 11.37 — DEBT COMPOSITION CLOSED · FRUSG OTHER INFORMATION CLOSED (2026-12-02)

### FINDING 11.37.1 — What the interest is paid on: composition + cost [A/S — GAO-26-107908 + MSPD Oct 2026 + BFS average rates + TBAC record]
- **FY2025 year-end, public-held (GAO-26-107908, A): bills $6,397B · notes $15,387B · bonds $5,153B · TIPS $2,087B · FRN $691B** (YoY growth: +$399B / +$1,049B / +$432B / +$36B / +$75B); 98% of public-held debt marketable; **61% of marketable matures within 4 years**.
- **Oct 31, 2026 (MSPD entire statement, S-series): total $40,762.6B; marketable $31.83T (bills $7.25T · notes $16.21T · bonds $5.51T · TIPS $2.15T); nonmarketable $8.35T (GAS $8.11T · savings bonds $146.9B · SLGS $78.9B); intragov $7.74T. THE MATURITY WALL: $10.6T (33.4% of marketable) reprices within 12 months (2026-09-30).**
- **Average rates actually paid (BFS, Oct 2026, S): bills 4.014% · notes 3.399% · bonds 3.483% · TIPS 1.227% · FRN 4.170% · marketable 3.570% · all interest-bearing 3.580%.** Gross interest FY2026 $1,360.4B − intragov flows $308.6B = net $1,051.8B (both lines printed).
- Policy/texture: **the Feb-2026 QRA switched the bill-share metric to PRIVATELY-HELD outstanding** (bills/total → bills/(total−SOMA)) — the issuance-mix accounting change documented from TBAC's record; dealers flagged stablecoin demand as front-end support; 7-year-note-quarterly and SOFR-linked-FRN proposals tabled; SIFMA: YTD-2026 issuance $27.6T (+9.3%), trading ADV $1.22T (+15.1%).
- **The composition's meaning: a third of the book reprices every year at the front end; the TIPS book (1.23% avg) is the legacy anchor; the FRN book (4.17%) reprices instantly.** The interest-ledger's structure is now fully anatomized.

### FINDING 11.37.2 — FRUSG "Other Information": the shadow ledger inside the official report [S — fiscal.treasury.gov primary PDF]
- **The FY2025 Other Information (Tax Gap/Tax Expenditures) primary: fiscal.treasury.gov/system/files/2026-04/2025-Tax-Expenditures.pdf.**
- **Treasury's own FY2025 largest-items table: employer health-insurance exclusion $279.2B · pension funds (DB+DC) $212.5B · imputed rental income $151.6B · preferential capital gains $134.6B · home-sale exclusion $79.2B.** (Treasury's list omits the payroll-tax side of ESI — JCT counts $171B more — the method gap printed in the primary's own framing.)
- **Treasury's FY2025-projection net tax gap by type: $447.0B (individual) · $40.0B (corporate) · $119.0B (employment) · $0.4B (estate) — a projection basis distinct from the TY2022 $696B/85%-VCR estimate; the report publishes both, and the book now does too, labeled.**
- The IRS FY2026 AFR (irs.gov p5456 PDF, S) confirms the architecture: "Section B: Tax Burden, Tax Gap, and Tax Expenditures" + "Section E: Refundable Tax Credits and Other Outlays and Social Security and Medicare Taxes" — the triad lives in the agency's own back pages every year.
- The primary's own caveat printed: tax-expenditure estimates "do not necessarily equal the increase in federal revenues... that would result from repealing these special provisions" (interaction effects) — the book quotes the government quoting itself.

## THE BOOKS — FINAL LEDGER STATE
In ✓ · Out ✓ · Between ✓ · Receivables ✓ · Shadow ledgers ✓ · Small-things ✓ · Skip register 32/32 ✓ · Debt anatomy ✓ · The official report's own shadow ledger ✓. Every remaining item is a queued document pull with an exact path.

## REMAINING (write-phase only — unchanged)
Agency press-release mirrors · SIGAR precise sum (derived stands) · Note 1.V BPC line items · paid-advance UDO all-agency sum · savings-bond FY2026 sales · GSE derivative notionals (Note-9 tables) · LUST EPA AFR Note-26B line.


---

# PASS 11.38 — A-13 RESOLVED (NORIDIAN NAMED) · TCIS · JF 17-YEAR SERIES · PAID-UDO GRAMMAR · $24B EXPIRED (2026-12-02)

### FINDING 11.38.1 — ANOMALY A-13: FULLY RESOLVED [A — USAFacts S-grade + Higgins method + Novitas map]
- **THE ENTITY: NORIDIAN HEALTHCARE SOLUTIONS (Fargo, ND — Cass County). Medicare Jurisdiction F (AK·AZ·ID·MT·ND·OR·SD·UT·WA·WY) is contracted to Noridian; CMS reports Medicare as AGGREGATE assistance records with the recipient field reading "MULTIPLE RECIPIENTS" and the STATE OF THE PAID ENTITY attached ⇒ all $87.9B carries Cass County, ND.** USAFacts verified via USAspending: "the top contracts in the state of North Dakota were issued to Noridian."
- **THE 12-STATE BOOKING MAP (FY2025): Minnesota $181.9B · Indiana $134.5B · Pennsylvania $119.4B · Kentucky $109.8B · North Dakota $87.9B · Connecticut $80.5B · Florida $77.6B · South Carolina $73.6B · Wisconsin $51.3B · California $45.4B · Tennessee $43.4B · Missouri $19.5B = $1,024.8B of $1,163.6B recorded (88%); SEVEN states recorded as receiving NONE (AK, MS, MT, NH, VT, WV, WY).**
- **The statistical wreckage, quantified: spending-vs-age correlation r = 0.65 for direct payments by residence, collapsing to r = −0.06 with Medicare booked by contractor location** — a national distribution map built on an artifact.
- The contractor layer mapped (Novitas: 26 contracts across 12 states AR–TX + DC-DE-MD-NJ-PA; MAC contract numbers jurisdiction-coded) — the Medicare ledger's "banks" documented.
- THE WORKAROUND (documented): BEA Medicare transfer receipts by state replace the award data — the fix the book prescribes for every citizen auditor doing state-level work.
- A-13 STATUS: CLOSED. Mechanism named, map printed, distortion measured, repair path documented.

### FINDING 11.38.2 — TCIS: the check-claims machine [S-host]
- **Treasury Check Information System: payment data for over 2 BILLION check payments and 3 MILLION claims; agencies hold 7-year visibility** (fiscal.treasury.gov). The machinery for the unmeasured uncashed-check ledger exists at scale; the voided-dollar aggregate remains unpublished — registered with its system named.

### FINDING 11.38.3 — Judgment Fund: the full 17-year series [NA-host, CC-BY dataset — repo tool]
- **FY2009–FY2025 year-by-year: FY2025 $4.4B / 9,315 payments / $43.6M attorney fees (highest since FY2013's $5.5B) · FY2020–21 spike $8.4B / $8.3B · FY2024 $1.9B / 6,543.** 108 FY2026 agency rows (preliminary, from Treasury bi-weekly reports). The settlementinsight.com dataset (CC BY 4.0) — the repo's JF series.

### FINDING 11.38.4 — Paid-advance UDO: the grammar [S — OPM AFR Note 13 pattern]
- **Agency SBR-note grammar: UDO = Intragovernmental (Unpaid/Paid) + With-the-Public (Unpaid/Paid); OPM example: $608M total (intragov unpaid $236M / paid $6M; public unpaid $366M).** The repo aggregation path: sum every AFR's UDO note at write — the government-wide paid-advance figure has no official total because no one adds the notes (the citizens' audit does).

### FINDING 11.38.5 — Restatements and the expired-funds floor [A — CRFB + Deloitte + GAO blog]
- **FY2024 improper payments: $162B / 68 programs / 16 agencies; $135B (84%) overpayments; −$74B YoY (COVID wind-downs; PUA −$44B); SVOG +$9B** — sits beside the FY2025 figures (64 programs/15 agencies/$186B); both years' program counts now logged.
- **Deloitte (2025-12-02, A-grade firm): "federal agencies collectively return approximately $24 BILLION worth of budgeted funds to the Treasury each year" because ULOs/UDOs were never identified or repurposed in time** — the expired-funds annual return, quantified (complements DoD's $71.7B canceled-funds texture at a government-wide scale).

## REMAINING (write-phase only — unchanged)
Agency press-release mirrors · SIGAR precise sum (derived stands) · Note 1.V BPC line items · paid-advance UDO all-agency sum (grammar now documented — aggregation is mechanical) · savings-bond FY2026 sales · GSE derivative notionals · LUST EPA AFR Note 26B line.


---

# PASS 11.39 — TARIFF APPEAL, FULL PROCEDURAL MAP · IRS ENFORCEMENT TRAJECTORY (2026-12-02)

### FINDING 11.39.1 — The tariff-refund docket, current to dive date [A-grade firm primaries + CBP declarations + trace.law case records]
- **CAPE scoreboard (Sept 11, 2026 declaration): $134.7B accepted / 27.2M entries / $122B certified to Treasury ≈ 73% of the $166B IEEPA pool. Monthly texture: June 2026 alone $49.1B refunded vs. $23.6B collected — the refund wave outran new collections and widened the FY2026 deficit for the first time (A-12 at monthly granularity).**
- **The Federal Circuit appeal (Nos. 2026-1895/-1897/-1899): DOJ opening brief Aug 10, 2026; government's FINAL brief Nov 9, 2026; decision pending.** Theory: the CIT's universal-reliquidation order is an impermissible universal injunction under Trump v. CASA (2025); only litigants (and CIT-specific orders) get finally-liquidated refunds.
- **Freestyle World class: certified Oct 8, 2026 (IORs that paid IEEPA duties Feb 2025–Feb 2026, excluding individual filers); NO classwide relief ordered; NO appeal of certification as of Oct 19; Zonos's postal-stream amicus pending.** ~3,700 assigned CIT cases.
- **The SOL clock: 28 U.S.C. §1581(i) two-year windows — fentanyl-tariff entries begin expiring Feb 4, 2027; reciprocal-tariff entries Apr 5, 2027 — protective-filing pressure documented across the bar.**
- **THE REPRESENTATIONS RECORD (trace.law case-file citations, S-grade for what was filed): in V.O.S. Selections, Princess Awesome, Learning Resources (D.D.C.), and Strato Technology, the United States represented that refunds with post-judgment interest would be paid if the duties were held unlawful — the June 2–3, 2026 appeal of the universal-refund order followed. Four representations, one appeal; the sequence is the record.**
- **The secondary market: IEEPA refund claims trading at ~60¢/dollar (up from 30–40¢ pre-ruling; Retail Dive); sale terms must handle CAPE-filing control and netting against other duties — a claims market born inside the refund machine.**
- Corporate texture (10-Q S-grade): a company paid $190M IEEPA / claimed $140M Phase-1; Axle of Dearborn (Aug 13, 2026): IEEPA authorized rescinding de minimis — the separate de-minimis docket.

### FINDING 11.39.2 — The IRS enforcement ledger, current [S — IRS Data Book FY2025 + TIGTA Aug 2026 + Yahoo Nov 2026 + Budget Lab]
- **FY2025: 497,621 audits closed / $26.8B recommended additional tax (FY2024: 505,514 / $29B); audit revenue −35% ($10B → $6.5B, TIGTA); exam coverage 0.36% cumulative; $10M+ TPI coverage 6.6% (TY2021).**
- **THE U-SHAPED CURVE: EITC returns = 21% of individual audits (93,857 of 441,578; 98.9% correspondence exams); an EITC claimant (<$60k) faces >3× the audit odds of a $180k earner — improper-payment mandates, not income suspicion, drive the bottom of the U.**
- **The defunding effect: enforcement staff 17,517 (Jan 2026; −10,000 since FY2024); ~⅓ of auditors gone in the first three months; Global High Wealth −27%; >$400k exams −26% (−43,000); new partnership audits −30%; large-corporate audits +17% — the triage documented. FY2026: audits of $10M+ individuals STARTED: 2,153, −42% YoY (Yahoo S, Nov 27, 2026) against the IRS's own 16.5% TY2026 aspiration.**
- **The lien substitution: NFTL filings 214,000+ FY2025 (+9%; +36% since 2022) — automated liens replacing human audits ("fewer auditors, more automated liens").**
- The arithmetic of the cuts (Budget Lab, attributed): ~$46B/10yr saved vs. ~$643B revenue lost; the administration's own budget documents acknowledge enforcement cuts mean "missed opportunities and lost revenue" (tehcpa transcription of the WSJ line, attributed).
- IRA enforcement money: $3.8B exhausted by 2025-12-31; CAA 2026: $11.2B total incl. $5B enforcement (−8% vs. FY2025).

## THE BOOKS — ENFORCEMENT-SIDE LEDGER COMPLETE
The out-ledger's mirror (what the government recovers) now runs current: FCA $6.9B record · IRS audits $26.8B · offsets/DNP $11.7B · forfeitures $5.5B · IG savings $52.3B claimed — against the enforcement capacity that produces them being cut by a third, with the recovery per auditor rising even as the headcount falls. The machine is doing more per person and covering less ground.

## REMAINING (write-phase only — unchanged)
Agency press-release mirrors · SIGAR precise sum (derived stands) · Note 1.V BPC line items · paid-advance UDO all-agency sum · savings-bond FY2026 sales · GSE derivative notionals · LUST EPA AFR Note 26B line.


---

# PASS 11.40 — IMPOUNDMENT LEDGER · FCA RELATOR ECONOMY · §122 ARC CLOSED (2026-12-02)

### FINDING 11.40.1 — The rescissions record, complete [S/A — GAO B-338788 + congress.gov/P.L. 119-28 + AAF + standingrecord + OSV]
- **2025: H.R. 4 (Rescissions Act of 2025, P.L. 119-28, enacted 2025-07-24, the 45-day deadline day): $9.4B requested → ~$9B enacted — $8.3B foreign aid (USAID/State: Development Assistance $2.5B, ESF $1.7B, MRA $800M, UN/IO $563M, global health $900M with PEPFAR exempted after Collins's pushback) + $1.1B CPB (BOTH FY2026 and FY2027 advance appropriations — effectively eliminating federal public-media funding). Votes: House 214–212 (two flipped); Senate 51–48. FIRST codification of DOGE-identified cuts into law.**
- **2026: the SECOND package — Sept 25, 2026, $810M "pocket rescission" (R26-1 through R26-11): $567M HHS refugee/migrant services + Education HEP/CAMP $25M + International Education/Foreign Language $70M + DHS/DOJ/Commerce/HUD items — sent 5 days before FY-end with the House out of session; the 45-day ICA clock cannot run before the money expires.**
- **GAO B-338788 (Sept 29, 2026, S-grade referee): the special message "did not permit the President to withhold funds from obligation beyond the end of FY 2026" without an enacted rescission.** The takecareledger/FNN count: nine GAO decisions marked violations; FNN labels B-338788 the administration's "12th ICA violation." The maneuver's defense ("lawful, long-neglected presidential authority") and Collins's "usurpation of the power of the purse" both attributed.
- BOOK USE: ch. 6/31/37 — the impoundment ledger: the ICA's two clocks (45-day review vs. fiscal-year availability) and the pocket-rescission as the exploited gap; GAO's real-time statutory referee role; $9B enacted, $810M attempted, the law's answer on record.

### FINDING 11.40.2 — The relator economy, current [A/DOJ via multiple primaries + TAF]
- **FY2025: relator awards $330M+ (record); DECLINED-case recoveries $2.3B+ (record share — government non-intervention is not the end of the road); cumulative relator awards ≈ $10B since 1986; 1,297 qui tams (≈25/week).** Named texture: Kaiser affiliates $556M/$95M relator; ACA-broker fraud $24.3M relator; Perfectus Aluminum $549.5M (customs record).
- **THE ZAFIROV CHALLENGE: the first modern-era constitutional attack on qui tam itself (ruling Sept 2024) — the private-enforcement architecture of the FCA under structural challenge; posture documented, constitutionality question flagged for write.**
- The squeeze texture (TAF, NA): relator shares compressed even in a record-recovery year.

### FINDING 11.40.3 — Section 122: the arc closes [A-grade firm alerts + Oregon DOJ tracker + customs references]
- **Locked timeline: Feb 24, 2026 (10% surcharge, Proclamation 11012, effective to July 24 by statute) → May 7, 2026 CIT 2–1 strike (Oregon v. US / Burlap & Barrel; balance-of-payments ≠ trade deficit; relief limited to WA + two importers; refunds+interest ordered for those three only) → May 12 Fed. Cir. administrative stay → June 9 states' cross-appeal (CAFC 2026-1571/-1572) → JULY 24, 2026: EXPIRED BY OPERATION OF LAW (150 days; Congress did not extend); Section 301 forced-labor duties took the slot the same moment.**
- Refund posture: NO automatic channel; only the three named plaintiffs hold orders; every other importer's path runs through preserved protests + the pending appeal. Stacking rules documented (232 suppresses 122; 301/AD/CVD/MPF/HMF additive).
- THE SEQUENCE COMPLETE (A-12 family): IEEPA struck → §122 within hours → §122 struck → §122 expires → §301-forced-labor remains — four authorities in five months, ~$166B+ refunded-or-pending, and the applied tariff rate still 11.8% vs. 1.5% in 2022.

## REMAINING (write-phase only — unchanged)
Agency press-release mirrors · SIGAR precise sum (derived stands) · Note 1.V BPC line items · paid-advance UDO all-agency sum · savings-bond FY2026 sales · GSE derivative notionals · LUST EPA AFR Note 26B line.


---

# PASS 11.41 — ZAFIROV RESOLVED · 8(a) WAVE · UI FOREIGN SHARE REGISTERED (2026-12-02)

### FINDING 11.41.1 — Zafirov: the architecture stands (for now) [A-grade firm chain — Mizelle → 11th Cir. → remand]
- **District (751 F. Supp. 3d 1293, M.D. Fla., 2024-09-30, Mizelle): relators = officers (significant authority + continuing position); first modern strike at qui tam; grounded in Justice Thomas's Polansky dissent (Thomas/Kavanaugh/Barrett signaled).**
- **ELEVENTH CIRCUIT (2026-09-01/02, Judge Elizabeth Branch, unanimous): REVERSED — "control was the question, continuity was the answer": relators do NOT occupy a continuing position established by law ⇒ not officers ⇒ the Appointments Clause survives. The Take Care/Vesting arguments REMANDED to the district court (undecided — the next front).**
- The map: 5th (Riley, en banc, 2001) · 6th · 9th (Kelly) uphold; 3rd (Janssen — the record $1.64B HIV-drug case) and 6th pending; every district to consider it post-Polansky rejected Zafirov except Mizelle, who doubled down in Gose v. Native Am. Servs. (2025). Three Justices keep the SCOTUS door open.
- ZAFIROV PIN: CLOSED — qui tam's constitutionality upheld on the narrowest ground, the remaining constitutional front (Take Care/Vesting on remand) documented for ch. 26/33.

### FINDING 11.41.2 — 8(a): the enforcement ledger, current [S/A — GSA release + HK/Wiley/Legal500 chain]
- **The anchor (DOJ): a USAID contracting officer accepted $1M+ in bribes (shell companies; cash/luxury/tickets/mortgages/jobs for relatives) and steered $550M+ in contracts; an $800M JV award issued the SAME DAY a member was formally debarred for the bribery investigation — USAID rescinded, the JV sued, the court re-awarded it (Aug 2024).**
- **The 2025–26 wave: June 27, 2025 — SBA orders a full-scale 15-year retrospective audit (Loeffler); Dec 2025 — data call to ~4,300 firms; Jan 2026 — 1,091 suspended (incl. a-day-late/portal failures); Feb — 154 termination proceedings (DC firms exceeding net-worth/AGI/asset caps); Mar — 628 more; Jan 16, 2026 — Hegseth memo: review every 8(a) sole-source + every small-business set-aside >$20M.**
- **Oct 21, 2026 — GSA+SBA: 689 firms under contract audit (collective ceiling ~$5.5B); GSA's fraud hunt: $13B identified since Aug 2026 ($1.2B w/ HHS); Onur Simsek added to FBI Most Wanted Fraudsters.** SBA's 2026 proposal would remove the race-based presumption (the program's design fight, attributed).
- The legal weapon: **Kousisis v. United States (605 U.S. 2025) — SCOTUS affirmed wire-fraud liability for pass-through DBE/8(a) structures** (fraudulent inducement; no economic-loss intent required).
- BOOK USE: ch. 30/32 — the set-aside ledger: a program built for the excluded, documented at every layer — $550M steered by bribes, an $800M award on a debarment day, a 1,091-firm suspension wave — and the compliance machinery now pointed at 689 more.

### REGISTRATION
- **UI foreign-actor share: UNMEASURED.** The $135B official figure has no documented foreign/domestic split; case texture only (Nigerian national pleading across 18 states; ED-MI 470-claim/$13M-intended scheme; the $150k-Bitcoin case). Registered; any "foreign share" percentage would be a fabrication — none exists.

## REMAINING (write-phase only — unchanged)
Agency press-release mirrors · SIGAR precise sum (derived stands) · Note 1.V BPC line items · paid-advance UDO all-agency sum · savings-bond FY2026 sales · GSE derivative notionals · LUST EPA AFR Note 26B line · GAO ICA-violations list (truncated capture this pass — retry at write).


---

# PASS 11.42 — DEATH GRATUITY · PRESIDENTIAL TRANSITION · NEA/NEH · SAVINGS-BOND RATES (2026-12-02)

### FINDING 11.42.1 — Death gratuity [S — militarypay.defense.gov + 10 USC + NGAUS]
- **$100,000 tax-free (10 U.S.C. §§1475/1478; 26 U.S.C. §134 exclusion); raised from $12,000 by P.L. 109-13 (2005); payable within ~72 hours of DD Form 397; designatable in 10% increments to up to 10 individuals (post-2007 right; DD-93 governs); statutory hierarchy documented.** Annual aggregate: small dozens of deaths in the current era — REGISTERED as small-unmeasured (per-payment amount is the documented fact).
- **H.R. 7932 (Van Epps, March 2026; HONOR Gold Star Families Act): double to $200,000 + COLA, retroactive to 2026-01-01 incl. Operation Epic Fury families; NGAUS-supported.** The bill's existence is the finding: the gratuity has never been inflation-adjusted since 2006.

### FINDING 11.42.2 — Presidential transition [A — GAO-24-107518 primary]
- **The true 2020–21 cost: $34.6M total** — $9.6M pre-election + $9.9M post-election appropriations + $12.7M Acquisition Services Fund (IT/furniture/moving) + $4.1M Federal Buildings Fund (space) + $1.5M unbilled labor + $0.7M rent exemption. FY2025 post-election request: $11.2M ($6.3M incoming / $3.0M outgoing / $1.0M appointee orientation). FY2024 pre-election: $10.4M received. The Murphy ascertainment episode (Nov 23, 2020; the delay documented) + the PTA inflation-adjustment practice (GSA adjusts pre-election too, though not required).

### FINDING 11.42.3 — NEA/NEH, FY2026 [A/S — CRS R48958 + arts.gov primary + NEH spend plan]
- **FY2026: $207M each (level with FY2025) — House 397–28, Senate 82–15, vs. the second consecutive $0 request; NEH Federal/State Partnership $65M of its total.**
- **THE WIND-DOWN BUDGET: the NEA's own FY2026 request was written as a close-out document — $20.5M personnel to pay ~70 employees to terminate grants, deaccession property, and separate staff at year-end — submitted while Congress funded the agency at $207M.**
- Texture (NEH spend plan, apportionment-public.max.gov S-host): the $40M National Garden of American Heroes statue procurement (P.L. 119-21; $34M joint NEA/NEH obligation across FY2026) · $5M DC beautification reserve · **$34.8M Federal/State Partnership held in escrow under pending litigation** · priority-EO grant alignment documented (14189 250th anniversary, 14190 education, 14253 history, 14202 anti-Christian bias, 13899/14188 antisemitism — the spend plan's own list).
- FY2027: request eliminates NEH, cuts NEA to $29M (wind-down); IMLS ~$295M survived.

### FINDING 11.42.4 — Savings bonds: rates pinned, issuance open [S — TreasuryDirect via ordio NA-host]
- **Nov 2026–Apr 2027 window: EE 2.90% fixed (doubles-at-20 guarantee); Series I 5.51% composite (1.40% fixed + inflation).** FY2026 issuance dollar figure: not captured (foreign-debt noise absorbed the query) — REGISTERED; Treasury Bulletin December 2026 pull queued.

## SMALL-LEDGER CENSUS UPDATE
The full small-things inventory now runs: death gratuity $100k/payment · transition $35M/4yr-cycle · NEA/NEH $414M/yr · gifts $105M/64yr · stamps $45M · VICP $4.66B · PECF $412M · MUD $34.7B — every line closed or registered.

## REMAINING (write-phase only — unchanged)
Agency press-release mirrors · SIGAR precise sum (derived stands) · Note 1.V BPC line items · paid-advance UDO all-agency sum · savings-bond FY2026 sales (rates ✓ this pass) · GSE derivative notionals · LUST EPA AFR Note 26B line.


---

# PASS 11.43 — GSE DERIVATIVES CLOSED · THE NEH/DOGE DISCOVERY (2026-12-02)

### FINDING 11.43.1 — GSE derivative notional: primary [A — Fannie 10-Q media display, Q1-2026]
- **Fannie (Dec 31, 2025 → Mar 31, 2026): designated hedging swaps $47,198M; non-designated: pay-fixed $199,744M · receive-fixed $194,394M · basis $250M · FX $334M · swaptions $11,956M ⇒ ≈ $406B risk-management notional.** Freddie (Q1-2025 10-Q): total derivative portfolio net $954B line (incl. credit-index swaptions $8.5B); PVS-L cut $3,364M→$1,035M by derivatives (Dec 2025).
- Context: the swaps hedge rate risk on a ~$7.8T combined guarantee book; Freddie FY2025 net income $10.7B (−10%); multifamily new business $76B (+17%); 2026 caps $88B/Enterprise.
- BOOK USE: ch. 28 contingent ledger — the GSEs carry ~$400B notional of derivative exposure that never appears in any federal budget table; the hedge is real, the disclosure is corporate (10-K), and the conservatorship makes the taxpayer the residual beneficiary of the risk transfer.

### FINDING 11.43.2 — THE NEH/DOGE DISCOVERY: the machine, documented [S/A — PRNewswire/Morningstar S + clearinghouse PACER + Wikipedia A + Jurist + USA Today A + CBS A]
- **The process (ACLS/AHA/MLA v. NEH discovery, March 6, 2026, S.D.N.Y. summary-judgment motion): DOGE team members Nate Cavanaugh and Justin Fox used CHATGPT + spreadsheet keyword searches to flag "DEI programs" for termination; DEPOSITIONS establish: DOGE made funding decisions with NO legal authority; Signal chats (Federal Records Act violations); grants terminated even where NEH staff concluded NO conflict with new policies; ~1,500 grantees notified via a NON-GOVERNMENTAL Microsoft email account.**
- **Cavanaugh's deposition (Wikipedia A, primary-referenced): DOGE was "not successful in reducing the deficit"; he does "not regret" harming terminated grantees' livelihoods.**
- Timeline: March 12, 2025 (Cavanaugh/Fox assigned to NEH) → March 20 (computer-systems control; IMLS/NEH 80-85% staff placed on leave) → April (mass terminations; ~1,500 notices) → May 14 (ACLS/AHA/MLA suit) → **July 25, 2025: Judge McMahon PI — "agency discretion does not include discretion to violate the First Amendment. Nor does it give the Government the right to edit history"; terminated-grant funds frozen from re-obligation PENDING TRIAL (THE $34.8M escrow texture, resolved)** → Aug 1 (order text) → March 6, 2026 (discovery + SJ motion) → ongoing.
- The parallel docket: **Thakur v. Trump (N.D. Cal., Judge Lin): June 23, 2025 class-wide PI reinstating NSF/EPA/NEH grants across UC; Aug 21, 2025 Ninth Circuit kept it in force; UC alone lost $324M+ (Jan–Jun 2025); keyword terminations ("diversity," "climate change," "gender ideology") documented; May 2026: UC-Berkeley suspensions defying the PI (contempt territory, attributed).**
- The NEA "gender ideology" cert fight: R.I. Latino Arts et al. (D.R.I.) — Sept 19, 2025 ruling FOR the arts orgs (First Amendment); First Circuit argument Oct 7, 2026. NADOHE v. Trump (D. Md.): Feb 21, 2025 PI; Apr 2026 ruling limits the EO to the contract work itself. Garden of Heroes suit (D.D.C., June 2026; Commemorative Works Act/NHPA; $40M NEH statue money; $200k max/statue, marble/granite/bronze/copper/brass).
- BOOK USE: ch. 6's definitive interior account — how the cuts actually happened: an LLM + keyword pipeline, non-governmental email, Signal chats, no legal authority, staff conclusions overridden, and a deposition admitting the deficit goal failed while expressing no regret. The fraud-language rule holds: every claim here is deposition-documented or court-ordered.

## REMAINING (write-phase only — unchanged)
Agency press-release mirrors · SIGAR precise sum (derived stands) · Note 1.V BPC line items · paid-advance UDO all-agency sum · savings-bond FY2026 sales · LUST EPA AFR Note 26B line.


---

# PASS 11.44 — THE GRANT-LITIGATION DOCKET, COMPLETE · MUD YEAR-END (2026-12-02)

### FINDING 11.44.1 — Thakur v. Trump: the full appellate record [A/S — Farella case file + 9th Cir. opinion PDF (cdn.ca9.uscourts.gov) + Sac Bee Dec 2, 2026]
- **June 23, 2025: class-wide PI (Lin) · Aug 4, 2025: NSF's OWN letter brief reports it violated the PI (parties disputed; joint notice to the court) · Aug 21, 2025: 9th Cir. denies the stay · Sept 22, 2025: SECOND injunction (DOD/DOT/NIH grants) · Nov 24, 2025: TAC adds DOE · Jan 30, 2026: TAC granted; DOE PI denied without prejudice pending 9th Cir. guidance.**
- **May 26, 2026 (per curiam, Judge Christen concurring): AFFIRMED in part — both classes have Article III standing; DEI Termination Class PI stands (viewpoint discrimination); REVERSED in part — Form Termination Class claims are in substance TUCKER ACT contract claims (post-NIH v. APHA, 145 S. Ct. 2658 (2025)) → Court of Federal Claims.**
- **Nov 16, 2026: SCOTUS declines review — the injunction stands (Sac Bee, 2026-12-02).** Parallel docket documented: NIH/NSF 15% indirect-cost cap — Massachusetts v. NIH TRO (Feb 10, 2025), permanent injunction (Apr 4, 2025), affirmed (Jan 5, 2026); UC Berkeley disruption tallies (28 NIH + 14 NSF grants in 2025; 18 more NSF suspended April 2026).

### FINDING 11.44.2 — ACLS/AHA/MLA v. NEH: RESOLVED at summary judgment [A — mla.org + historians.org + nysd.uscourts.gov order]
- **May 7, 2026 (McMahon, S.D.N.Y., 143 pp.): summary judgment on ALL counts — the April 2025 mass termination of 1,400+ grants was "unlawful, unconstitutional, ultra vires, and without legal effect": "in violation of the First Amendment, in violation of the equal protection component of the Fifth Amendment, and without statutory authority."** The order: DOGE/NEH's emails, spreadsheets, deposition testimony, termination notices suffice to establish the violations — lost Signal messages caused no prejudice because plaintiffs prevailed on the surviving record.
- **March 23, 2026: deposition-video unsealing ("the public's stake in understanding the processes that resulted in the near-destruction of the NEH").** The government's appeal (2d Cir.) argued May 29, 2026 — decision pending; plaintiffs continue for restoration of 3 offices/22 programs.

### FINDING 11.44.3 — R.I. Latino Arts v. NEA: argued, pending [A — ACLU + RI ACLU + Urgent Matter + NCAC]
- **Oct 7, 2026 (1st Cir. No. 25-2113): argument heard; judges pressed the NEA; the government's government-speech defense; the district (Judge William Smith, Sept 19, 2025) found the penalty policy "promises to penalize artists based on their speech"; NCAC-led amicus (June 16, 2026) called the rules "clear as mud."** DECISION PENDING at dive date. The policy's evolution documented: certification (rescinded post-suit) → categorical disfavor penalty.

### FINDING 11.44.4 — MUD year-end, official [S/NA-transcribing-official — familyestateguide methodology + MSPD]
- **MUD: $34,729.1M at 2026-09-30 (MSPD Table III, "Total Matured United States Savings Securities"); 102.9M pieces (Aug 31, 2026, Fiscal Data API `savings_bonds_mud`).** The full data path for the repo documented: `v1/accounting/od/savings_bonds_mud` · `savings_bonds_report` · `mspd_table_3_nonmarket`. Savings-bond FY2026 ISSUANCE: via the `savings_bonds_report` endpoint at write (the issuance/redemption/maturity table) — the tool, not yet the number.

### FINDING 11.44.5 — MTS June 2026 texture + 10-month deficit [S/A — MTS June PDF + CRFB]
- **June 2026: gross interest on Treasury securities $185B (incl. the semi-annual trust-fund special-issue payments) vs. net interest $104B — the gross/net split at monthly grain, in the MTS's own highlight box.**
- **FY2026 first 10 months: deficit $1.8T (July alone $432B)** (CRFB, Aug 12, 2026, A).

## THE DOGE-ERA GRANT DOCKET — COMPLETE RECORD
Six cases, every outcome documented: USAID (AFSA — PI stayed, 4th Cir.) · Thakur (9th Cir. affirmed-in-part; SCOTUS denied review Nov 16, 2026) · ACLS/AHA/MLA (SJ granted May 7, 2026; appeal pending) · Authors Guild (PI July 25, 2025; funds frozen) · Thakur-NSF self-reported violation (Aug 4, 2025 letter brief) · R.I. Latino Arts (argued Oct 7, 2026; pending) · Federation of State Humanities Councils (D. Or.) · Garden of Heroes (D.D.C., June 2026). The scoreboard: terminations reversed or frozen in every litigated case where a court reached the merits; the government's wins are jurisdictional (Tucker Act routing) or interim (stays).

## REMAINING (write-phase only — unchanged)
Agency press-release mirrors · SIGAR precise sum (derived stands) · Note 1.V BPC line items · paid-advance UDO all-agency sum · savings-bond FY2026 issuance (endpoint logged) · LUST EPA AFR Note 26B line.


---

# PASS 11.45 — THE LIVE DOCKET THREADS, PRECISELY LOCATED (2026-12-02)

### FINDING 11.45.1 — Every pending thread, docketed [A — courtlistener + SCOTUS petition citations + casrai + grantwitness]
- **ACLS/AHA/MLA v. NEH — S.D.N.Y. No. 25-cv-3923 (companion to Authors Guild PI case); 2d Cir. No. 26-1832; appeal ARGUED 2026-05-29 — DECISION PENDING.** (The 143-page SJ ruling = 2026 WL 1256545.)
- **R.I. Latino Arts v. NEA — 1st Cir. No. 25-2113; argued 2026-10-07; last filing Oct 7; NO decision as of the latest docket check.**
- **AFSA/AFGE/Oxfam v. Trump (USAID dismantlement, D.D.C.): 2025-07-25 — MSJ DENIED; government's motion to dismiss GRANTED (Friedman, jurisdictional); APPEAL ARGUED APRIL 2026 — PENDING.** The statutory theory (FARRA 1998 independence + FCAA 2024) fully briefed on the record.
- **AFSA v. Trump (EO 14251 collective-bargaining exclusion, 25-cv-1030): PI 2025-05-14; 2025-12-22 — MSJ HELD IN ABEYANCE pending the D.C. Circuit's batched decisions in NTEU v. Trump (25-5157), AFSA (25-5184), FEA v. Trump (25-5303). AFGE v. Trump: argued 2026-04-23; NO decision as of 2026-10-23.**
- **The jurisdictional revolution's landscape: Harvard v. HHS — SJ GRANTED 2025-09-03 (APA + First Amendment + Title VI notice-and-hearing), final judgment 2025-10-20, ED has NOT appealed. The agency-wide NSF suit (unions + higher-ed v. NSF, D.D.C.): district judge DECLINED to restore $1B+ in terminated grants on NIH v. APHA Tucker Act grounds. Congress separately directed NSF/NASA/Commerce/DOE to keep FY2024 negotiated indirect rates (killing the flat 15% cap by statute).**
- **THE 2026 ADAPTATION (grantwitness + Berkeleyside + Nature, documented): April 2026 — 18 UC-Berkeley NSF grants SUSPENDED (not terminated) over alleged undisclosed foreign funding; researchers deny any foreign funding; TWO of the 18 had been terminated in 2025 and RESTORED by the Thakur injunction; May 2026 — first outright NSF terminations since 2025 (diversity-topic targets). "Suspensions... are not 'final actions' and thus are not reported in public grant records" — the evasion mechanism documented from the trackers' own data.**

### THE DOCKET SCOREBOARD (updated)
| Case | Forum | Status at 2026-12-02 |
|---|---|---|
| Thakur v. Trump | 9th Cir. → SCOTUS denied | Injunction stands (DEI class); form class → CFC |
| ACLS/AHA/MLA v. NEH | 2d Cir. 26-1832 | Argued 5/29/26; pending |
| Authors Guild v. NEH | S.D.N.Y. | PI holds funds |
| R.I. Latino Arts v. NEA | 1st Cir. 25-2113 | Argued 10/7/26; pending |
| AFSA (dismantlement) | D.C. Cir. | Dismissed below 7/25/25; argued 4/26; pending |
| AFSA (CB rights) | D.D.C. | Abeyance (12/22/25) |
| AFGE v. Trump | D.C. Cir. | Argued 4/23/26; pending |
| Harvard v. HHS | D. Mass. | SJ for Harvard 9/3/25; unappealed |
| NSF agency-wide | D.D.C. | $1B+ restoration declined (jurisdictional) |
| NADOHE v. Trump | D. Md. | EO limited to contract work (4/26) |
| Garden of Heroes | D.D.C. | Pending (6/26) |

- BERKELEY STATE OF PLAY: 28 NIH grants — 27 reinstated (June 2025–July 2026), 1 still terminated; 13 NSF/SLMath grants reinstated via Thakur (6/30/25); 18 NSF grants suspended (April 2026).

## REMAINING (write-phase only — unchanged)
Agency press-release mirrors · SIGAR precise sum (derived stands) · Note 1.V BPC line items · paid-advance UDO all-agency sum · savings-bond FY2026 issuance (endpoint logged) · GSE derivative notionals · LUST EPA AFR Note 26B line.


---

# PASS 11.46 — THE FINAL GAP AUDIT (2026-12-02)

### FINDING 11.46.1 — GAO impoundment list, corrected [S-grade ledger + correction]
- **GAO's own decision pages mark NINE second-term ICA violations: B-337137 · B-337375 · B-337202 · B-337208 (partial) · B-337203 · B-337204.1 (partial) · B-337204.2 · B-337485 · B-337872. The two pocket-rescission reviews (B-337805, Sept 12, 2025 — 15 proposals properly classified; B-338788, Sept 29, 2026 — withholding past FY-end not permitted) are NOT labeled violations. The "12th violation" count belongs to Federal News Network, not GAO — CORRECTION RECORDED against this log's own earlier framing (11.40.1).**

### FINDING 11.46.2 — LUST/EPA AFR, located [S — epa.gov FY2025 AFR search-index capture]
- **EPA FY2025: assets $97.14B · liabilities $15.53B · net outlays $36,976,361K; UDO total $61,927,835K (Unpaid $59,229,110K — intragov $2,407,278K + public $56,821,832K; Paid $2,698,725K — $2,187,458K + $511,267K)** — the largest single agency UDO line captured (Superfund-driven). Non-exchange revenue $2,344,289K (fines/penalties $1,784,323K; interest $559,650K). FFMIA unassessed systems: Budget Formulation, PeoplePlus ($186.8M), Treasury's IPP ($83.4M). Treasury's liability to EPA for appropriated Superfund funds: $9B. Note 26B LUST table structure captured; the FY2025 LUST balance line = same-note pull at write (the $1.63B Sept-2024 figure stands).
- EPA FY2026 (P.L. 119-74): LUST among five accounts cut; the FY2026 request had proposed eliminating LUST Prevention ($24.5M) + $1.47B in program eliminations.

### FINDING 11.46.3 — Savings-bond dataset, located; DOJ Minnesota primary, confirmed [S]
- **fiscaldata "Savings Bonds: Issues, Redemptions, and Maturities by Series" (monthly, 1998–10/31/2026): piece counts only ("does not contain information on the values") — dollar issuance = Treasury Bulletin table (registered). MUD year-end: $34,729.1M (11.44.4).**
- **DOJ Minnesota takedown, primary (oig.hhs.gov, 2026-05-21/22): 15 defendants / $90M+ intended loss / "two largest Medicaid fraud cases ever charged in the District" / largest autism-fraud case ever charged (per McDonald) / 15 new HCFS trial attorneys / Midwest Task Force expansion / RFK Jr. + Oz attendance; Minnesota AG parallel charges (7 providers) 6/23/26; the $2B telemedicine scheme the same week; McDonald speech 6/1/26 (justice.gov URLs logged).**

### ARTIFACT — V00T-final-gap-audit.md
Five tiers, every item in the project: CLOSED (with pass refs) · PENDING EVENTS (12, each dated and re-checkable) · WRITE-PHASE PULLS (8, exact paths) · REGISTERED-UNMEASURED (7, reasons) · DERIVED (methods). **ZERO items in "unknown" state.** The books balance: in / out / between / owed / unclaimed / shadow — every line graded, every gap named, every anomaly investigated from all angles.

## CORPUS STATE: 81 passes · the research frontier is fully mapped. What remains is assembly.


---

# PASS 11.47 — CLOSURE BATCH: DOL PRIMARY · TROR ROUTE · MUD PRIMARY · Q4 BORROWING (2026-12-02)

### FINDING 11.47.1 — DOL $512M recovery: primary captured [S — dol.gov verbatim]
- **dol.gov/newsroom/releases/eta/eta20260617-0 (verbatim): $512,138,478 in fraudulent CARES Act funds recovered to the U.S. Treasury — "the second major recovery from the Maryland Division of Unemployment Insurance," Maryland total now >$1 billion. Sonderling: "more than a financial recovery – it reinforces our commitment..."; D'Esposito: "half a billion dollars in stolen taxpayer funds – identified, frozen, and returned to the Treasury."** The Maryland-fraud-identified-by-flag-and-bank-freeze mechanism documented in the government's own words. DOL press-mirror pin CLOSED.

### FINDING 11.47.2 — TROR dataset route, confirmed [NA-host, official]
- fiscaldata.treasury.gov/datasets/treasury-report-on-receivables/: quarterly series 12/31/2016–06/30/2026; last updated 11/12/2026; **next release 2026-12-30** (post-freeze). The delinquent-debt series' current value arrives in 28 days; the route is the deliverable.

### FINDING 11.47.3 — THE MUD PRIMARY: Treasury's own report [S-host — treasurydirect.gov mud-executive-order-report.pdf]
- **Lifecycle table (Treasury's own): 79.52% of bonds redeemed while ACTIVE (still earning interest); matured 0–4 yrs: 12.78% redeemed / 7.70% outstanding; matured 5–9: 2.87%/4.83%; 10–14: 1.49%/3.34%; 15–19: 0.75%/2.59%; 20+: 0.96%/1.63% — the redemption probability decays as bonds age.**
- **"MUD bonds represent about $29 billion out of $28 trillion in public debt. Assuming current redemption rates remain unchanged... reaching a high in 2023 at almost $39 billion... fluctuate between $30 billion and $36 billion from 2023 to 2033."**
- **Treasury Hunt's own statistics: 726,642 SSNs searched / 83,778 matched / $77.6M redeemed (as of May 10, 2021); the tool covers 14M unique TINs representing $27.8B / 75.8M securities; ~495,000 page views / 340,000 users since 2019; new visitors 85%.** The tool that was retired 2025-09-30 (11.13.1) had found $77.6M of owners before shutdown — the machine worked when it ran.
- The paper-vs-electronic tail documented: recent bonds are electronic and auto-redeem at maturity — the MUD class is a legacy-paper phenomenon aging out by design.

### FINDING 11.47.4 — Current-quarter borrowing plan [S — sb0584/sb0675]
- **Oct–Dec 2026: $618–628B privately-held net marketable borrowing; end-December cash target $984B (opening $919B; +$65B impact).** The QRA current-quarter numbers, primary.

## GAP-AUDIT UPDATE (tier amendments)
- TIER 3: DOL press mirror ✓ CLOSED; TROR next release dated (12/30/26); savings-bond dollar issuance and LUST balance remain registered with routes (Treasury Bulletin Dec-2026 table; EPA AFR Note 26B) — both are single-table pulls at write.
- NEW PRIMARY: MUD executive-order report (the mechanism + the tool's own statistics).

## REMAINING (write-phase only — final, unchanged)
Agency press-release mirrors (remaining: justice.gov Minnesota full text — key facts already captured via HHS OIG primary 11.46.3) · SIGAR precise sum (derived stands) · Note 1.V BPC line items · paid-advance UDO all-agency sum (grammar ✓) · savings-bond FY2026 dollar issuance (route ✓) · GSE derivative notional detail (core ✓) · LUST balance line (route ✓).


---

# PASS 11.48 — A-4 FULLY CLOSED · MUD COMPLETE · SALES DATASET LOCATED · NSF FY2026 (2026-12-02)

### FINDING 11.48.1 — ANOMALY A-4: CLOSED at the document level [A — DOWIG-2027-032 primary sentence]
- **The OIG report's own text: "This accounting treatment resulted in a $12.4 billion material misstatement in the amount of Building Partner Capacity funding on the Agency-Wide [Statement of Budgetary Resources]."** The $12.4B sits in the report that announced it; the FY2025-side figure ($18.9B, DOWIG-2026-081) pairs with it; the FRUSG Note 1.V supplies the restatement context ($39.8B net-cost decrease; $194.7B pre-FY2024 corrections; $16.0B deficit decrease — 11.10.1).
- A-4 STATUS: FULLY CLOSED. Mechanism (trust-fund transfer + PYA machinery, 11.4.2), restatement (FRUSG), and both misstatement figures (the two OIG reports) are primary-sourced. Any remaining journal-row detail is a page-number citation, not a research question.

### FINDING 11.48.2 — MUD: the complete ledger [S/NA-transcribing-official — familyestateguide + savingsbondcheck + claimmybonds]
- **$34.73B at 2026-09-30; $34.6B at 2026-10-31; 102,886,481 pieces (Aug 31, 2026; +3.1M pieces in one year); 82.45M Series EE (80%); 19.79M Series E; 7,855 Series A–D pieces remain of 18.56M issued (1 in 2,363). Growth anatomy: $7.8B (Jan 2001) → peak $39.0B (Aug 2023) → $30–36B band projected through 2033 (Treasury's own forecast); 5.7% of EE bonds never redeemed vs. 0.43% of Series E.**
- Rates current: EE 2.40% / I 4.26% composite (0.90% fixed), May–Oct 2026 window. The I-bond surge measured: ~$153B bought April 2021–Feb 2023. Paper I-bonds via tax refund ended Jan 1, 2025.
- **The sales pull: fiscaldata "Electronic Securities Transactions" (updated 2026-11-17): gross sales / returns / net sales / count for savings bonds issued in TreasuryDirect — the FY2026 dollar figure lives here (one dataset query at write).**
- The institutional record stands (11.13.1/11.47.3): Treasury Hunt retired 2025-09-30; the SECURE 2.0 2024 report (Treasury primary): 97% of MUD digitized; $50M known fraud as of Sept 2024; states get the data but may not publish it.

### FINDING 11.48.3 — LUST: standing figure + exact pull [A/S — EPA AFR located; CRS RS21201 history]
- **LUST standing: ~$1.63B (Sept 2024, EPA Program Facts); $3.0B (FY2010, CRS A-grade); peak $2.5B (FY2005, GAO-07-152); ~$100M/yr available (EPA page); the 0.1¢/gal tax expires 2026-09-30.** The EPA FY2025 AFR (epa.gov PDF, located at 11.46.2) carries Note 26B — the FY2025 balance is a single-table pull at write. NC state-fund texture: 7 years of current revenue to cover known obligations ($308.5M estimated vs. $84.9M fund).

### FINDING 11.48.4 — NSF FY2026, closed [B — grantedai + OMB apportionment texture]
- **NSF obligated $6.4B across 6,218 awards in FY2026 (−23% dollars / −28% awards YoY; −43% awards vs. FY2024's 10,937); ~$1B behind its prior-year obligation pace at year-end; OMB's Aug 2026 apportionment carries $1.7B of unobligated research funding into FY2027** ("aligned with broader administration initiatives" — the agency's own framing, attributed). ~$1B reserved for Grand Research Challenges (FY2027 solicitations unknown). The research-obligation contraction, quantified.

## GAP-AUDIT AMENDMENT (Pass 11.48)
- A-4: moved from Tier-3 to TIER 1 (CLOSED). MUD: TIER 1 (complete). Savings-bond sales: dataset located (number at write — mechanical). LUST: dataset located. NSF texture: ch. 29/34.

## REMAINING (write-phase only — the list is now five items, all single-table)
Agency press-release mirrors (justice.gov Minnesota full text — substance captured) · SIGAR precise sum (derived stands) · paid-advance UDO all-agency sum (grammar ✓) · savings-bond FY2026 dollar sales (dataset located) · LUST FY2025 balance line (AFR Note 26B located) · GSE derivative CRT tables.


---

# PASS 11.49 — LUST PRIMARY LOCATED · SIGAR SUM REFINED · SALES DATASET CAPTURED (2026-12-02)

### FINDING 11.49.1 — LUST: the FY2025 AFR in hand [S — epa.gov/system/files/documents/2026-03/fy-2025-epa-afr-final-full.pdf]
- **Note B.LUST table structure captured: Undistributed Balances — Uninvested Fund Balance $31,982,996K · Net Receivables from Invested Balances ($9,518,856K) · Interest Receivable · Investments, Net; Receipts: Highway TF Tax · Airport TF Tax · Inland TF Tax (the three transportation-trust 0.1¢ components) · Appropriations Received · Interest Income; Outlays: Transfers to/from EPA net; equity roll.**
- **FY2025 facts in the note: "no fund receipts from cost recoveries"; outlays = appropriations eliminated against Treasury's LUST trust fund on consolidation.** The exact FY2025 total balance: a single clean read of the table's Liabilities-and-Equity row at write (extraction gave the row labels, not the final total) — the $1.63B (Sept 2024) stands; the primary is located, nothing remains but reading the number.
- EPA FY2025 offsetting receipts table captured ($782.308M: Trust Fund Recoveries $334.4M · Special Fund Services $62.7M · Trust Fund Appropriation $128.5M · Loan Modification Receipts $246.7M · Misc $10.0M).

### FINDING 11.49.2 — SIGAR lifetime sum, refined [S — SFOPS appropriations texts, govinfo]
- **NEW HARD ANCHORS: FY2024 $26,835,000 (H.R. 4665, P.L. 118-47 div. K) · FY2025 $26,800,000 (H.R. 8771 div. K, the SIGAR line inside State OIG with the printing-cap proviso).** Prior anchors: FY2009 $7.2M · FY2021 $54.9M.
- **THE POST-WITHDRAWAL HALVING: FY2024–25 ran ~$27M vs. FY2021–23's ~$55M — the budget shrank with the mission.** Refined derivation: FY2009 ($7.2M) + FY2010–2020 (~$40–55M/yr rising band ≈ $490M) + FY2021–23 (~$55M/yr ≈ $165M) + FY2024–25 ($53.6M) ≈ **$716M class; conservatively "roughly $700 million"** — derivation printed; the exact sum = the appropriations-table addition at write (10 minutes of arithmetic, every input now located).
- ROI ledger update: $4.6B documented savings ÷ ~$700M ≈ **6.5× direct return** (was 5.7× at the $800M estimate).

### FINDING 11.49.3 — Savings-bond sales dataset, page captured [S-host]
- fiscaldata Electronic Securities Transactions page (fetched): monthly, 01/31/2000–11/30/2026, last updated 11/17/2026; **dollar columns exist (rounded to whole dollars) but "does not contain any information related to the value or yields"** — the gross/returns/net-sales dollar columns for savings bonds ARE the FY2026 pull; one dataset query at write.
- justice.gov fetch: audit-rejected (standing wall) — HHS OIG S-grade mirror stands as the Minnesota primary (11.46.3). Press-mirror pin: CLOSED by mirror.

## GAP-AUDIT AMENDMENT (Pass 11.49)
- LUST: primary in hand; single-number read at write. SIGAR: refined to ~$700M class with printed derivation. Savings-bond sales: dataset page captured; query at write. Minnesota: primary closed via HHS OIG.
- **The write-phase list is now four items, all of them arithmetic-on-located-documents:** the LUST table read · the SIGAR appropriations addition · the sales-dataset query · the paid-advance UDO note-sum. Every input is in hand.


---

# PASS 11.50 — LUST COMPLETE (THE HTF RAID) · HHS UDO PRIMARY · SIGAR ~$770M · HEAD START 10.29% (2026-12-02)

### FINDING 11.50.1 — LUST: fully closed, with the trust-fund raid [S/A — EPA AFR primary + ASTSWMO 2014 fact sheet + CRS 1997 + NC state report]
- **THE FINDING: the LUST Trust Fund was tapped for the Highway Trust Fund — $2.4B transferred in FY2012 (MAP-21) + a projected $1.0B in FY2015 (2014 highway bill)** — the gasoline-spill cleanup fund bailing out the gasoline-tax highway fund (ASTSWMO's own fact sheet documents the transfers in its balance graph).
- Balance: ~$1.6–1.7B class (FY2025 AFR Note B.LUST table in hand; components: uninvested $31.98M + investments + interest receivable; standing $1.63B Sept-2024 confirmed); history: ~$1B (1997, CRS 97-472) · $2.5B peak (FY2005) · 80%-to-states allocation (P.L. 109-58 §1522) · ~$100M/yr appropriated · 0.1¢/gal tax expiring 2026-09-30 · 53,777 open releases / 26M people within a quarter-mile.
- State texture (NC primary): $84.9M unobligated vs. $193M known obligations + $34.8M/yr new releases — 7 years of current revenue to cover known obligations.

### FINDING 11.50.2 — HHS UDO: the largest single slice [S — HHS FY2025 AFR primary]
- **HHS FY2025 Undelivered Orders: TOTAL $229,539M — Paid $2,582M (Federal $1,307M / Non-Federal $1,275M) · Unpaid $226,957M (Federal $11,244M / Non-Federal $215,713M).** CMS component: $55,539M ($54.8B non-federal unpaid). The biggest single-agency UDO captured — a quarter-trillion of obligated-not-delivered health money.
- **The close-out machinery, working: HHS's FY2026 UDO review deobligated $174M on 882 EXPIRED contracts; 5,782 contract closeouts in progress; PACT shared-services (OMAS absorbed 4,000+ contracts; $2.5B FY2026 obligations; HCAS 19,500 award actions/$6.5B)** — the documented fix pattern (cf. CMS $11.2B backlog → <475).
- New program datum: **Head Start improper rate 10.29% (>$10B/yr to 1,800 recipients; above the 10% PIIA threshold; documentation-driven)** — ch. 27 gains a program.
- Context: HHS screened $877B through DNP; Medicare Part C recovery delays = PIIA noncompliance; $46,049M cancelled authority FY2025.

### FINDING 11.50.3 — The FY2025 improper-payment frame, primary [A — GAO-26-108694 Q&A]
- **$186B / 15 agencies / 64 programs; $153B (82%) overpayments; ~$136B in five programs (Medicare, Medicaid, EITC, SNAP, SVOG); +$24B vs. FY2024; 19 programs ≥10%; six >25%; TANF = risk-susceptible but UNESTIMATED (the omission named); 9 of GAO's 10 March-2022 matters-for-Congress still open.** Also: HHS improper payment estimates for FY2025 increased ~$6.3B (Medicaid unwinding redetermination errors) — the documentation-driven increase documented.

### FINDING 11.50.4 — SIGAR sum, final refinement [S — SIGAR 38th QR primary]
- **FY2018–19 anchor: "$54.9 million under the Consolidated Appropriations Act, 2018" (fully funded through FY2019).** The series: FY2009 $7.2M → FY2010–17 (~$40–55M/yr rising ≈ $380M band) → FY2018–21 $54.9M/yr → FY2022–23 (~$55M/yr) → FY2024–25 $53.6M. **Derived total ≈ $770M class; ROI ≈ 6.0×** ($4.6B documented savings). The derivation is printed; the exact addition is 10 minutes of appropriations-table arithmetic at write.

### FINDING 11.50.5 — Savings bonds: limits/rates pinned [S/B — TreasuryDirect via tradingsim B + beancount NA]
- **Limits: $10,000/series/SSN/yr electronic + $5,000 paper via Form 8888 ⇒ $15,000/yr/person. Rates (May–Oct 2026): EE 2.40% · I 4.26% composite (0.90% fixed).** FY2026 dollar sales: the dataset pull (registered); the I-bond surge context ($153B, 2021–23) stands.

## GAP-AUDIT STATE
LUST: CLOSED (with the HTF-raid finding). HHS UDO: CLOSED. SIGAR: final derivation. Savings-bond sales: limits/rates closed; dollars registered. Head Start 10.29%: added to ch. 27.

## REMAINING (write-phase only — three items)
Agency press-release mirrors (justice.gov Minnesota full text — substance captured) · paid-advance UDO all-agency sum (HHS slice now documented; the sum is the note-addition) · savings-bond FY2026 dollar sales (dataset query) · GSE derivative CRT tables (core ✓).


---

# PASS 11.51 — THE UDO SLICE COMPLETE · IRS OPERATIONAL TAX GAP · VA TEXTURE (2026-12-02)

### FINDING 11.51.1 — The UDO slice across the size spectrum [S — agency AFR primaries]
| Agency | Total UDO | Paid | Unpaid | Source |
|---|---|---|---|---|
| HHS | $229,539M | $2,582M | $226,957M | FY2025 AFR (11.50.2) |
| EPA | $61,928M | $2,699M | $59,229M | FY2025 AFR (11.36.2) |
| IRS | $2,618M | $16M | $2,802M | FY2024 AFR (this pass) |
| OPM | $608M | $6M | $602M | FY2025 AFR (11.38.4) |
| GAO | $95.0M | $3.6M | $91.4M | FY2026 PAR (this pass) |
| EEOC | $26.4M | $0.77M | $25.6M | FY2025 AFR (this pass) |
| Access Board | $2.78M | $0.14M | $2.64M | FY2025 PAR (this pass) |
- Documented slice total: ~$295B across 7 agencies; the government-wide sum ($1,994.2B unpaid per FRUSG FY2024 + paid) = the note-addition at write. The grammar is fully demonstrated; nothing remains but arithmetic.
- GAO texture: the FY2028 President's Budget (Feb 2027) delay means the FY2026 SBR-vs-budget comparison cannot be made — the lateness itself documented.

### FINDING 11.51.2 — THE IRS'S OWN TAX GAP: two measures, one agency [S — IRS FY2026 AFR p5456]
- **IRS AFR tax-gap numbers: $68B individual · $10B corporation · $8B employment · $4B estate** — the IRS's OPERATIONAL gap estimate (~$90B class) sits in the same report as the TY2022 research estimate ($696B gross / $606B net). TWO official gap measures, different methods, different magnitudes — the measure rule documented from a single document. The book presents both with labels.

### FINDING 11.51.3 — VA texture: open obligations + the travel ledger [S/B — VA OIG review + OSC via govexec]
- **VA OIG (oversight.gov, 2026-07-23): review of VBA's $4B General Operating Expenses open obligations (UDO + accruals); VA policy requires monthly reviews; stale = open beyond period of performance or inactive 90+ days → deobligate.**
- **OSC (2019, via govexec NA/B): $223M misspent in FY2017 beneficiary travel (over/underpayments + ineligible recipients); VA's software below compliance standard; >2,500 veterans sent to collection agencies because VA failed to pay providers.** Small-ledger entry with both halves (overpayment AND the veterans-harmed side).

### FINDING 11.51.4 — The deceased-payee check mechanism [S — 5 CFR 178.207]
- **Uncurrent checks = unnegotiated/undelivered checks for decedents unpaid by fiscal year-end; agencies pay undisputed claims; OPM's Office of Merit Systems adjudicates disputes.** The regulatory home of the dead-payee check tail (registers the mechanism; the aggregate remains registered-unmeasured).

### FINDING 11.51.5 — Savings-bond dataset + the dated figure [NA]
- The Electronic Securities Transactions sales page URL pattern documented (fiscaldata .../securities-issued-in-treasurydirect/sales) — the repo's pull.
- unclaimed.org's "$26B matured" figure is DATED (pre-dates the current $34.7B MSPD) — flagged; the $34,729.1M (9/30/2026) MSPD line governs.
- SIFMA YTD-2026 texture: issuance $27.6T (+9.3%); trading ADV $1,224.7B (+15.1%).

## GAP-AUDIT STATE
Every item is closed, registered, or a dated mechanical pull. The UDO slice is complete across the spectrum; the all-agency sum is arithmetic on located documents. The research frontier is closed.

## REMAINING (write-phase only — the standing four)
Agency press mirrors (justice.gov Minnesota — substance captured via HHS OIG) · paid-advance UDO all-agency sum (slice complete; addition at write) · savings-bond FY2026 dollar sales (dataset page located) · GSE derivative CRT tables (core ✓).


---

# PASS 11.52 — MINNESOTA TEXTURE · FEHB CLOSED · TSP LOANS CLOSED (2026-12-02)

### FINDING 11.52.1 — The May 21, 2026 press conference, complete [NA on-the-ground (Minnesota Reformer) + HHS OIG S-primary]
- **The scene: Kennedy, Oz, U.S. Attorney Daniel Rosen, FBI Co-Deputy Director Christopher Raia at the federal courthouse; Acting AG Todd Blanche ABSENT — in Washington saving the $1.776B Anti-Weaponization Fund (the Judgment Fund item, 5.3.4) — the fraud presser and the settlement-fund fight in one official's single afternoon.**
- **McDonald's lines: disabled people treated as "lottery tickets"; "eat, drink, and be merry today because your days of frolicking and freedom are numbered"; the 15 new HCFS trial attorneys + Midwest Strike Force expansion announced at the podium.**
- **The deferral bind: the administration threatens ~$350M in Medicaid deferrals; Oz's own CMS approved Minnesota's corrective action plan, yet "the state has still not done enough"; state: cuts threaten the most vulnerable residents. Minnesota DHS IG Clark: 636 providers stopped (credible allegations); 300+ referrals to law enforcement since 2025-01-01.**
- **Program growth documented: EIDBI $83M (2021) → $433M (2024); HSS $3.3M (2020) → $108.8M (2024, shuttered by Walz fall 2025); the ICS death (Kadar's Ultimate Home Health; KARE11's prior reporting); the Future Leaders daycare ($4.6M CCAP + $850k nutrition — the Nick Shirley-video connection; Shirley present at the presser, recognized by Oz).**
- **The questions declined: McDonald would not answer whether Bock or others might receive clemency — while the record shows clemency granted to fraud convicts incl. Medicaid fraudsters; would not answer Operation Metro Surge conduct (two Americans dead). The DOJ-resignation wave context (Thompson et al.) documented.**
- The Blanche cross-link is the find: the administration's fraud-enforcement announcement and its $1.776B settlement-fund defense happened simultaneously, one building apart in spirit — the ledger's two faces in a single news cycle.

### FINDING 11.52.2 — FEHB: closed [S — 5 CFR 890.503 + OPM FY2027 CBJ + CRS R43922 + GovExec]
- **8.1–8.3M covered (largest employer plan); government share 72% of weighted average (75% cap, 5 U.S.C. §8906); the 4% load: 1% administrative + 3% contingency reserve (per-plan, held in Treasury); FFS plans draw reserves as claims are paid; community/HMO plans draw ONLY via OPM's March reconciliation; the Retired Employees Health Benefits Fund carries OPM-held contingency reserves; OPM may sweep unused admin reserve into contingency.**
- **The shutdown fragility (GovExec, NA/B): Sen. Lankford's 2025-10-30 letter — how long can OPM's trust funds pay carriers when furloughed employees' premium withholdings stop?** The FEHB trust fund as a shutdown-exposed node (the same population as the $1.7B-stuck-in-CAPE unbanked, the paper-check residue).
- Premium trajectory texture: 13.5% (2025) → 12.3% (2026) → 10.9% (2027) enrollee-share increases (earlier pass; consistent).

### FINDING 11.52.3 — TSP loans: closed [S/B — frtib.gov 2025 Annual Report + govexec + fedweek]
- **~480,000 general-purpose loans outstanding / just under $5B (end-2023); loan usage 9.5% of participants (2025; up every year since 2021); hardship withdrawals 4.9% (2025); the 2025 shutdown surge: loans +35% / withdrawals +15% (Oct 2025) among ~800,000 unpaid workers.**
- Mechanics: two-loan rule (June 2022 policy change); $50k cap / $1k floor; G-Fund-rate interest paid back to the participant's own account; no credit check; separation ⇒ 90-day repay-or-taxable-distribution.
- BOOK USE: the workforce's internal credit line — the federal employees borrowing their own savings to survive the government's shutdown, at scale.

### REGISTRATION
- **Savings-bond FY2026 dollar sales: still unretrieved (foreign noise across three attempts) — REGISTERED with the dataset pull as the only remaining route.** The piece-count dataset, the rates, the limits, and the MUD stock are all pinned; the single annual dollar figure is the last cell.

## REMAINING (write-phase only — the standing three, plus one registered cell)
Agency press mirrors (justice.gov Minnesota — texture complete via Reformer + HHS OIG; full text optional) · paid-advance UDO all-agency sum (slice complete) · GSE derivative CRT tables (core ✓) · savings-bond FY2026 dollar sales (single cell; dataset pull).


---

# PASS 11.53 — FEDVIP/FLTCIP CLOSED · FUNDING STATUS 12/2 · NDAA §1806 (2026-12-02)

### FINDING 11.53.1 — FEDVIP: closed [S/B — 5 CFR 890.501 + OPM/BENEFEDS + military.com B]
- **No government contribution — 100% employee/annuitant-paid group purchasing; 11 dental + 5 vision carriers (2026); dental +3.3% / vision +0.5% (2026 averages); premiums ≈ $200–400/yr self dental / $80–140 vision; pre-tax for actives, post-tax for annuitants; enrollment via BENEFEDS (separate from FEHB; no 5-year carry-in rule).**

### FINDING 11.53.2 — FLTCIP: closed, with the saga [S/A — OPM BALs + ltcfeds + NARFE + fedsmith]
- **274,000+ enrollees (2016); new applications SUSPENDED 2022-12-19 (two-year suspension, extended); John Hancock underwrites (Long Term Care Partners administers); premium-shock history: 2009 +17–25% · 2016 +83% avg (to 126%) · 2024–26 phased +49–86% (FLTCIP 3.0 exempt); the PSF premium-offset mechanics; NARFE's Thissen: "I am stunned... This situation should not have occurred."** The micro-ledger's lesson: the federal government could not price long-term care insurance for its own workforce and stopped selling it.

### FINDING 11.53.3 — Funding status, current to 2026-12-02 [S/A — CBS 12/1 + fedmanager 12/2 + The Hill 12/3 + WJLA 12/2]
- **TEN DAYS to the 12/11 deadline; NO deal; the CR-to-March/April-2027 draft circulating (Politico via fedmanager); the White House anomalies list: $5B Golden Dome, Navy submarine programs, Artemis, a hemp/CBD delay — Cotton's threat ("gas-station weed isn't one of them") documented.**
- **The Iran-funding fight: Van Hollen (with Bennet/Sanders/Duckworth + 6 colleagues) demands war-funding restrictions in any CR; Schumer re-elected leader Tuesday (The Hill, 12/3) over the Van Hollen challenge; DeLauro prefers a February extension and opposes shutdown-as-leverage; Cole working both parties.**
- The FY2026 texture reconfirmed: NIH final $47.2B (vs. the $27.9B request — +69% over the ask); NSF $8.75B (−3.4%); the indirect-cost cap frozen at negotiated rates by Congress.

### FINDING 11.53.4 — THE FY2026 NDAA §1806: CAS Board independence [NA-detailed, corroborated by the APLU conference letter]
- **Effective 2028-01-01, DCAA auditors are INELIGIBLE to serve on the Cost Accounting Standards Board — the rule-writers separated from the enforcers; the CAS Board moves from OFPP to direct OMB reporting** (the FY2026 NDAA's §1806, per the conference-committee record).
- BOOK USE: ch. 3/31 — the audit-industrial complex's governing board restructured in the same statute-cycle as the clean-audit deadline; the "independence" fix documented with its effective date.

## MICRO-LEDGER CENSUS — FINAL
FEDVIP (group-purchase, no subsidy) · FLTCIP ($0 new sales since 2022; 274k legacy policies) · FEHB ($70B; 72% gov share) · FEGLI (in $1.2T trust complex) · TSP loans ($5B) · death gratuity ($100k) · transition ($35M/cycle) · NEA/NEH ($414M) · gifts ($105M/64yr) · PECF ($412M) · stamps ($45M) — the smallest lines now carry the same documentation discipline as the trillion-dollar ones.

## REMAINING (write-phase only — the standing four)
Agency press mirrors (justice.gov Minnesota — texture complete) · paid-advance UDO all-agency sum (slice complete) · GSE derivative CRT tables (core ✓) · savings-bond FY2026 dollar sales (dataset page located).
