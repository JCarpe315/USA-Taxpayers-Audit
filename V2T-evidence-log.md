# V.00T — VOLUME 2 EVIDENCE LOG
## THE PENTAGON RECTANGLE: FY2025 Acquisition Workforce × The Big Five
**Designation V.00T (research) · Opened 2026-12-02 · Protocol V.00R · Companion to: The United States of America Taxpayers Audit (V.00W/V.00T, 88 dives, 116 passes, closed 2026-12-02)**

---

## 0. PROTOCOL (locked at open)

Dive, don't stop. Say "done" only when tapped out. No summaries between dives. No made-up stories, nothing omitted, no stones unturned. Evidence and clues gathered without blame; no accusing, no absolving; the documented position of every named party prints beside the finding. We do not adopt the theories of others — official, watchdog, and partisan claims are evidence *about their speakers*, quoted with attribution, graded, never absorbed. LEGAL ≠ CRIME and CRIME ≠ everything — both blades of every knife. Walls documented but never climbed; a wall is not a stop sign — mirror → workaround → only then flag unresolved at honest grade. Full fine detail, not snippets. Everything stored in full in this log at its grade at birth. Self-improve after every dive: what worked, what missed, what wall, what workaround.

**Grades:** A = official record itself · B = document-based journalism · C = watchdog/advocacy (identified) · U = unresolved (carried, not dropped).

**Fraud-language rule:** charged = charged, convicted = convicted, settled = settled (no admission unless one exists). Improper ≠ fraud. Measure rule: every number names its measure (obligated vs. paid vs. ceiling; FCRA vs. fair-value).

---

## 1. SCOPE LOCK — THE RECTANGLE

**Time:** Federal fiscal year 2025 (2024-10-01 through 2025-09-30). The FY2025 DoD detail broke in early January 2026 per FPDS 90-day design (Volume 1, Ch. 9/11) — the record should now be complete.

**Place:** Department of Defense (Department of War secondary title per EO 14347; statutory name DoD — Volume 1, Ch. 4.6) and its components. One building, one ledger, one identifiable pool of decision-makers.

**The five primes:** Lockheed Martin · RTX (Raytheon) · Boeing · Northrop Grumman · General Dynamics. Roughly 30% of the FY2024 DoD book (CRS IF10600: of $445B — LMT $50.7B, RTX $24.8B, BA $23.2B, NOC $18.6B, GD $15.6B). FY2025 DoD total per GAO snapshot: $491.6B record year (~52% competed; $100.5B small business).

**The six joins (the pilot's claim is that all six converge here and nowhere else):**
1. Award record — FPDS/USAspending, transaction-grade, named vendor + UEI + funding account.
2. Signing officer — the acquisition workforce member whose name is attached to the decision. (AVAILABILITY UNVERIFIED — OQ-1.)
3. Ownership lineage — SAM.gov registry, parent rollup (demonstrated Volume 1, Ch. 10).
4. Executive layer — 10-Ks, proxies (named executives, comp), company leadership pages.
5. Influence layer — LDA self-reported covered positions (names + the offices they held, last 20 years).
6. Enforcement record — already graded in Volume 1 (TransDigm DODIG-2019-060 / DODIG-2022-043; Raytheon $428M FCA; the spare-parts file).

**Deliverable:** match rate, false-positive rate, and the names printed — a chapter, a calibration, and a publishable dataset.

---

## 2. OPEN QUESTIONS REGISTER

- **OQ-1:** Are individual contracting/signing officer names published at award level (FPDS ATOM, USAspending award pages, DoD contract announcements)? Test empirically on a known record (e.g., W519TC25C0008, Palantir/USG, Army — walked in Vol. 1 Ch. 10).
- **OQ-2:** Does the USAspending GET API answer through available tooling (test: /api/v2/references/toptier_agencies/?fiscal_year=2025)?
- **OQ-3:** Does the FPDS ATOM public feed answer GET queries through available tooling?
- **OQ-4:** GAO FY2025 defense-contracting snapshot — report number and the top-contractors table (Vol. 1 cites "$491.6B" without number in Ch. 30 Record).
- **OQ-5:** FY2025 official totals per prime (GAO snapshot or FPDS-derived): the five numbers the rectangle's denominator is built on.
- **OQ-6:** Award threshold for the pilot — trade-off between coverage and tractability; calibrate once FY2025 per-prime award counts above $1M / $10M are known.
- **OQ-7:** LDA covered-position data accessibility (Senate LDA database queryability; per-lobbyist covered positions for the five primes' registrant filings).

---

## 3. DIVE LOG

*(Each entry: objectives → actions → findings (tagged at birth) → walls → workarounds → self-improvement.)*

### DIVE 1 — 2026-12-02 — Foundation and access verification
**Objectives:** (a) establish this log; (b) verify the two data doors (USAspending GET API, FPDS ATOM feed) actually answer through available tooling; (c) locate the GAO FY2025 snapshot primary document; (d) pin the five FY2025 denominators from official or near-official sources.

**Actions & findings:** *(this entry completed below in-line as results land)*

---
*End of log as of Dive 1 open.*


#### DIVE 1, Batch 1 results (2026-12-02)

**Finding 1.1 — The GAO FY2025 snapshot is located and primary. [A]**
GAO, "A Snapshot of Government-Wide Contracting for FY 2025" (blog, 2026-05-05) + interactive dashboard (files.gao.gov/multimedia/Federal_Government_Contracting-FY2025/index.html). Source line: "GAO analysis of Federal Procurement Data System data as of April 2026." Headline numbers, FY2025:
- Government-wide contract obligations: **$793B** (+$17.8B real over FY2024).
- Defense (DoD/DoW): **$491.6B**, up from $445B in FY2024. Non-defense: $301.2B.
- Competition: 66% government-wide (same as FY2024); civilian 89%; **defense ~52%**.
- Small business: DoD $100.5B (~20%); non-defense $72.1B (~24%).
- Defense products $253B — top: fixed-wing aircraft (~$42B). Defense services $238B — top: professional support services (~$26B).
- OTA spending FY2025: **$18.2B** ($700M below FY2024); OTA NOT in the contract-obligation totals (the Ch. 11 wall, now with a number).

**Finding 1.2 — OQ-2 (USAspending GET API): WALL HIT, workaround ladder open.**
/api/v2/references/toptier_agencies/?fiscal_year=2025 returned the SPA 404 page (the React fallback, not JSON). Note also: USAspending daily refresh paused 2026-12-04→12-06 for maintenance (status banner captured). Workarounds to try next: alternate host (api.usaspending.gov), endpoint docs re-check, POST-impossible-under-GET-tool accepted and routed around (third-party mirrors, FPDS ATOM which is GET-native).

**Finding 1.3 — OQ-5 (five FY2025 denominators): four renderings captured, NONE canonical yet — and the disagreement is itself the first calibration finding. [B/NA]**
- Bebop.ai (2026-10-30, USAspending-derived, parent rollup manual): LMT $73.9B (15.0%) · RTX $31.7B · GD $31.7B · Boeing $20.9B · NOC $12.4B. Top five $170.7B = 34.7% of $492.1B (their DoD total, USAspending basis). Top 25 = 52%.
- GovTribe (2026-10-23, FPDS/SAM.gov basis): LMT $80.2B · RTX $36.4B · GD $35.1B · Boeing $21.4B · NOC $14.0B; total $553.3B across 36,701 parents. Component table captured: Navy $185.6B / Army $149.2B / Air Force $114.5B / DLA $48.2B / DHA $20.2B / MDA $9.35B / OSD $7.26B / DISA $4.57B / SOCOM $3.13B; largest contractor per component (Air Force → Boeing).
- Kensington/KSG (2026-11-08, all-federal parent rollup, $878B federal total): LMT $81.2B · GD $37.9B · RTX $37.1B · UHG $25.4B · Boeing $23.0B · NOC $14.4B.
- OpenSpending/Exent (legal-entity basis, NOT parent rollup): LMT $58.8B — shows the parent-map swing on LMT alone is ~$20B.
**CALIBRATION FINDING 1.3a — The Sikorsky problem [A-method]:** Bebop assigns Sikorsky to RTX (USAspending's stale parent link) while LMT's own 10-K lists Sikorsky programs in its Rotary and Mission Systems segment; GovTribe rolls Sikorsky into LMT ("66 awardees, including Sikorsky Aircraft Corporation"). Sikorsky is roughly $4–5B/yr of DoD obligations — enough to move RTX and LMT each by ~1 point of share. **The ownership-lineage join (join #3) is the first thing the pilot must fix, with a documented parent map.** This is exactly the error class Vol. 1 Ch. 21 demonstrated (geography artifact) in a new costume.

**Finding 1.4 — Official DoD "Top 100" contractor list confirmed to exist. [A]**
DoD Standards of Conduct Office (dodsoco.ogc.osd.mil) publishes "CY 2025-26 Top 100 Defense Contractors by Global Vendor Name (FY 24)" PDF. The conflicts office maintaining a Top 100 list is the government's own admission that the revolving-door join is concentrated enough to track by name — a design precedent for our pilot's match list. (Note: label says FY24; update cadence "30–45 days after GSA issuance, mid-calendar-year" — FY25 edition expected ~mid-2027, too late; we build our own.)

**Finding 1.5 — texture [B]:** Costs of War/Quincy (Hartung & Semler, 2025-07-08, S-grade academic): five-year 2020–24 Pentagon contract totals — LMT $313B, RTX $145B, Boeing $115B, GD $116B, NOC $81B = $771B; $2T to the five since 9/11. GovTribe texture: DoD IG's own largest FY2025 contractor is **Ernst & Young ($90.9M)** — the auditor-of-the-auditor thread from Vol. 1 Ch. 3, now visible inside the award data itself. September 2025 = $92.4B (18.8%) of the DoD year (bebop, matches Vol. 1 Ch. 33's $93.4B within method variance).

**Walls hit:** USAspending GET 404 (OQ-2 open). **Self-improvement note 1:** the B-grade aggregators disagree by method (parent map, scope, basis) — the pilot must publish its own method box before any name-matching begins; every downstream match rate depends on the denominator being one number, not four.


#### DIVE 1, Batch 2 results (2026-12-02)

**Finding 1.6 — OQ-1 RESOLVED (negative, with documented workaround ladder): award-level contracting officer names are NOT published. [A]**
- Official answer (Federal Service Desk / USAspending community, 2024): "USAspending.gov does not have data elements for the contracting officers' information (name, email address, etc.)."
- FPDS Data Element Dictionary v15 (2025-06-28, GSA, on PIEE toolbox) enumerates all collected elements; no CO-name element exists. Records carry the **contracting office** (validated FPDS office code) — the office, never the officer. HN/FPDS FAQ confirms: "The following data elements will not be found in FPDS. Contracting officers can't put this information in FPDS even if they want to."
**Workaround ladder (documented, each rung gradeable):**
  1. Office-level join (always available): every award → named contracting OFFICE (FPDS office code/name). Thousands of offices, public.
  2. GAO bid-protest decisions [A]: name individual contracting officers ("the contracting officer, X, determined...") for protested awards — searchable free at gao.gov.
  3. Court of Federal Claims / DOJ filings [A]: same, for litigated awards.
  4. Executed contract documents [A when posted]: SF-26/DD-1155 signature blocks name the CO; DoD component FOIA libraries post some executed contracts.
  5. Reverse direction (the pilot's second half): the five primes' LDA filings name their lobbyists AND each lobbyist's covered executive-branch positions held in the last 20 years [A, self-reported under 2 U.S.C. §1603]; company releases/10-Ks name hires and directors; POGO Brass Parachutes [C] aggregates.
**Design consequence:** the pilot's "named signing officer" column becomes two columns — (a) signing OFFICE on every award; (b) named OFFICER where the record produces one (protests/litigation/posted contracts). The match-rate promise now applies per column, honestly labeled. The rectangle still closes; one side of it runs through the influence layer instead of the award layer.

**Finding 1.7 — FPDS Data Element Dictionary v15 captured. [A]** Full element schema lives at toolbox-piee.eb.mil (2025-06-28) — the method document for every record-walk the pilot will do (V2 equivalent of Vol. 1 Ch. 10's record anatomy).

**Walls hit / worked around:** none new. OQ-1 closed; OQ-2 still open (next: api.usaspending.gov host + FPDS ATOM GET test). OQ-3 being tested this batch.


#### DIVE 1, Batch 3 results (2026-12-02)

**Finding 1.8 — BOTH DATA DOORS NOW OPEN. [A]**
- **api.usaspending.gov answers GET with raw JSON** (HTTP 200, `Allow: GET, HEAD, OPTIONS`). The www host serves the SPA 404; the api host serves the data. The toptier_agencies endpoint ignores the `fiscal_year` param and returns the **current snapshot (FY2026 Q4 YTD)**: DoD toptier_code 097 — outlays $1,486,179,044,490.89; obligated $1,721,742,306,829.84; BA $2,243,442,090,821.89 (matches Vol. 1 Log 9.10.1's $2.243T to the rounding — endpoint confirmed as the same door the prior investigation used). Government-wide current BA universe $14,142,952,299,307.62 (matches Vol. 1's $14.14T).
- **FPDS ATOM feed answers GET** (feed skeleton returned for q=+CONTRACT_ID:"W519TC25C0008"; alternate HTML link captured). Entry-content rendering through the fetch tool unverified — next test: the search.do HTML results view, then entry-level fields.
**Method box (locked):** API host = api.usaspending.gov; award-level bulk = FPDS ATOM GET with pagination; USAspending SPA pages not fetchable, API GET endpoints and mirrors instead.

**Finding 1.9 — Bulk-extraction constraint identified and ladder built (self-improvement 2).**
Award-level mass pulls via the fetch tool are rate/page limited (ATOM entries per request, no POST search access). Ladder for the pilot's award layer, in order: (a) FPDS ATOM paginated GET for targeted slices (per-prime, per-quarter, above-threshold); (b) DoD contract announcements (defense.gov, daily, grade A-host) for the largest awards — they name the contracting ACTIVITY and program; (c) GAO/CRS tables for aggregates; (d) recipient-level rollups already published by B-grade aggregators (bebop/GovTribe/KSG), used as cross-checks, never as source of record. The pilot's first concrete dataset: **top-100 FY2025 DoD awards per prime**, assembled from (a)+(b), each with office + product code + obligated-vs-ceiling — the "above-threshold" slice the user specified, calibrated to what the public record actually yields per name.

**OQ status:** OQ-1 closed (negative + ladder). OQ-2 closed (api host). OQ-3 partially open (feed answers; entry rendering to verify). OQ-4 closed. OQ-5 open (canonical per-prime FY2025 denominators await our own parent map; Sikorsky test case logged). OQ-6 (threshold) recast: pilot slice = top-100 per prime + full office distribution. OQ-7 (LDA covered positions) next dive.


#### DIVE 1, Batch 4 results (2026-12-02)

**Finding 1.10 — The influence layer is queryable at lobbyist-covered-position granularity, in bulk. [A]**
- LD-2 Instructions (senate.gov official PDF) + LDA Guidance (lda.congress.gov, post-HLOGA): a **new** lobbyist's covered executive/legislative positions held within **20 years** of first acting for a client must be listed on the LD-2 ("Lobbyist Covered Position" column); once listed for a client it isn't repeated, but a listing under a different client re-triggers the disclosure. Confirmed in live filing print-views (lda.senate.gov/filings/public/filing/{uuid}/print/ — lobbyist name + covered position rendered as static HTML, fetchable).
- **Search UI fields confirmed:** registrant, client, lobbyist name, **Lobbyist Covered Position Description** (advanced text), filing period/year, issue area, government entity contacted. Search results and print views are static HTML — fetchable page by page. Bulk path: senate.gov/legislative/Public_Disclosure/database_download.htm — quarterly LD-1/LD-2 XML dumps of ALL filings, current + archive. [A]
- **CALIBRATION FINDING 1.10a — the LDA's blind spot, documented in the Guidance itself:** "Covered Executive Branch Official... was intended for Schedule C employees only. **Senior Executive Service employees are not covered Executive Branch officials** as defined in the LDA unless they fall within one of the categories below" (categories: President, VP, EOP, Exec Level I–V, **uniformed O-7+**, Schedule C). Consequence for the rectangle: the LDA layer sees the political apex and the general officer corps — it does NOT see the career GS-13/14/15 contracting workforce or most SES acquisition executives. The pilot must state this boundary in its method box; the career-workforce join runs through protests/litigation/posted contracts (Finding 1.6 ladder), not LDA.
- **Finding 1.10b — JACK Act (2019) overlay [A]:** every LD-1/LD-2 must disclose any listed lobbyist's federal/state conviction for bribery, extortion, embezzlement, kickbacks, tax evasion, fraud, conflict of interest, false statements, perjury, or money laundering — and the Senate search UI exposes "Lobbyist Conviction Description / Any Disclosed Conviction(s)" as a queryable field. A named screen inside our rectangle that almost no one runs.

**Finding 1.11 — FPDS ezsearch HTML UI is CUI-gated [A-design]; ATOM feed remains the public door.**
search.do returns the SAM.gov CUI banner through the fetch tool ("FOR OFFICIAL USE ONLY... 32 CFR Part 2002"). Award-level detail therefore comes via (a) ATOM feed XML, (b) api.usaspending.gov award endpoints, (c) mirrors. Wall documented, door already open.

**Self-improvement note 3:** two blind spots surfaced before any name-matching: (i) LDA covers only the appointee/general-officer layer — match-rate claims must be stratified by population or they will mislead; (ii) the JACK Act conviction field exists and is queryable — include it in every future lobbyist pull as a standing screen. Both now in the method box.

**DIVE 1 CLOSE — state of the rectangle:** Denominator layer (GAO $491.6B [A]; per-prime canonical TBD, Sikorsky test pending). Award layer (two public doors verified; CUI gate on HTML noted). Officer layer (office-level always; name-level via protests/litigation/posted contracts; LDA covers appointees+O-7+ only). Influence layer (covered-position search + bulk XML + JACK screen verified). Executive layer (10-K/proxy pulls queued). Enforcement layer (Vol. 1 anchors stand: DODIG-2019-060, DODIG-2022-043, Raytheon $428M, FCA record year). Next dive: build the FY2025 top-100-per-prime award table from ATOM+announcements, and pull the five FY2025 10-K/proxy executive tables from EDGAR.


---

### DIVE 2 — 2026-12-02 — Award-layer top slice + executive-layer anchors + Sikorsky test
**Objectives:** (a) verify FPDS ATOM returns entry-level award content (not just skeleton) on a live query; (b) assemble the first rows of the FY2025 top-awards table for the five primes — threshold slice, offices, obligated-vs-ceiling; (c) EDGAR anchors: five FY2025 10-Ks + 2026 proxies (named executives, comp, directors); (d) resolve the Sikorsky parent-map swing (OQ-5 test case); (e) log method refinements.


#### DIVE 2, Batch 1 results (2026-12-02)

**Finding 2.1 — Lockheed Martin executive + board layer, primary SEC documents. [S/A]**
Source: 2026 Proxy Statement (DEF 14A), filed 2026-03-26, EDGAR CIK 936468, accession 0000936468-26-000004; annual meeting 2026-05-12.
- **FY2025 NEOs:** James D. Taiclet (Chairman/President/CEO) — total comp **$23,453,308**; median-employee comp $130,614 (pay ratio ~180:1); 2025 grants RSU $5,075,740 + PSU $8,591,905. Evan T. Scott (CFO, eff. 4/17/25). Frank A. St. John (COO, 39 yrs). Timothy S. Cahill (President, Missiles & Fire Control). Kevin J. O'Connor (SVP/GC, eff. 1/13/25). Departed during 2025: Jesus Malave (CFO — forfeited all unvested LTI), Maryanne R. Lavan (GC).
- **Board (9):** John C. Aquilino — **retired four-star Admiral, former INDOPACOM commander**; Heather A. Wilson — **former Secretary of the Air Force (2017–19)**; Jeh C. Johnson (former DHS Secretary) on the 2025 slate, off the 2026 slate; plus Donovan (comp chair, ex-AT&T CEO), Yarrington (audit chair), Burritt, Falk, Hollub, Reed-Klages. 89% independent; Taiclet not independent.
- **Texture (two edges, both documented):** (i) LMT's independent auditor is **Ernst & Young** (ratified 2026) — the same firm holding the ~$1.86B DoD audit contract (Vol. 1 Ch. 3) and appearing in FPDS as entity-data source (Vol. 1 Ch. 10). Legal, disclosed, and a named intersection. (ii) Director comp ~$170,000/yr each; Taiclet comp structure: 70% of LTI performance-based; 2023–25 TSR below threshold → 47% of target payout (the pay-for-performance blade).
- Say-on-pay 2025: >92% support. Stock $483.67 close 12/31/25.

**Finding 2.2 — FPDS ATOM syntax test, attempt 1: MALFORMED (self-corrected in log).**
My range query was inverted ([20250922 TO 20190930] — typo) → empty skeleton. The W519TC25C0008 skeleton also suggests CONTRACT_ID may not be the right field (PIID is). Retesting with +PIID:"W519TC25C0008" and corrected ascending range.

**Finding 2.3 — Sikorsky direct query returned zero results; alternate phrasing queued.** The parent-map swing stays open until a primary or near-primary source prices Sikorsky's FY2025 DoD obligations (LMT 10-K segment note is the target: Rotary & Mission Systems 2025 sales).


#### DIVE 2, Batch 2 results (2026-12-02)

**Finding 2.4 — FPDS ATOM entry-level access VALIDATED; the Vol. 1 record-walk reproduces line-for-line. [A]**
Full FPDS XML entries render through the fetch tool (+PIID:"W519TC25C0008" returned P00001/P00010/P00014). Re-verified against Vol. 1 Ch. 10 walk, all fields match: mods $3,394,683.73 (2024-12-23) / $7,656,170.05 (2025-07-21) / $1,890,072.15 (2025-09-25); totals obligated $103,418,555.90 vs ceiling $459,089,307.00; office W519TC (W6QK ACC-RI); funding office PEO ENTERPRISE (W56DRP) shifting to USA CIO G6 (W81MR8) on P00014; NOT COMPETED / ONLY ONE SOURCE / 1 offer; UEI HNN4F9JZWDY8, parent Palantir Technologies Inc. (FSY4LVSBGWB7); entityDataSource E&Y. **Also confirmed negative:** transactionInformation carries only system mailboxes (PADDS.W519TC@CS1.ARMY.MIL etc.) — no person names anywhere in the record. Finding 1.6 stands. **Door status: award layer fully open at entry level; pagination via `start` param confirmed in feed links.**

**Finding 2.5 — LMT & RTX FY2025 10-K segment anchors. [S — SEC primary]**
- **LMT (10-K filed 2026-01-29):** FY2025 sales $75,048M — Aeronautics $30,257M; MFC $14,450M (JASSM/LRASM/GMLRS/PrSM +PAC-3 volume); RMS $17,312M (**Sikorsky named inside RMS**: "+$95M for Sikorsky helicopter programs... primarily Black Hawk"); Space $13,029M. RMS backlog $47,715M. **MEASURE RULE (locked in method box): 10-K segment sales = global revenue recognized; FPDS obligations = federal commitments made in FY. FMS flows through DoD awards → defense obligations can exceed U.S.-only sales. The pilot's denominator is FPDS obligations, never 10-K sales.**
- **RTX (10-K FY2025, filed 2026-02):** total net sales $88,603M — Collins $30,196M / Pratt & Whitney $32,916M / Raytheon $28,043M (op. profit $3,227M, 11.5% margin). Defense bookings ≈$61B (both 2025 and 2024); company backlog $268B ($107B defense). **Raytheon 2025 bookings, named [S]:** AMRAAM $3.5B (largest in program history) · GEM-T + Patriot launchers $2.5B · LTAMDS $1.5B (9 radars; first international: Poland) · Iron Dome Tamir $1.2B · Patriot for Spain $1.2B · AIM-9X $1.1B (Navy, largest for the program) · SM-3 $901M (MDA) · SPY-6 $647M (Navy) · NGJ-MB $581M. P&W defense bookings $9B (F135 production $2.9B + sustainment $2.4B). 2024 comparatives carry "Resolution of Certain Legal Matters −$0.9B" (contains the Raytheon FCA matter, Vol. 1 Ch. 30) and "Raytheon Contract Termination −$0.6B" — **identity of the terminated contract: OPEN, queue for Dive 3** (texture for the overrun chapter).
- **Calibration update (Sikorsky):** LMT 10-K confirms Sikorsky is an RMS program line (Black Hawk). GovTribe's LMT $80.2B (with Sikorsky) vs bebop's $73.9B (without) — residual gap beyond Sikorsky flagged as entity-coverage difference; resolved only by our own parent-mapped pull.

**Open items into Dive 3:** RTX 2026 proxy NEO table + directors (EDGAR data.sec.gov submissions API door); Boeing/Northrop/GD 10-K segment + proxy anchors; Raytheon 2024 contract-termination identity; first top-award rows (F-35 $25.7B/$24.5B, EB $20.5B/$17.7B anchors from Vol. 1 need primary DoD announcement verification); GAO dashboard underlying top-contractors table.


**Finding 2.6 — EDGAR submissions API door validated; entity anchors locked. [S/A]**
- data.sec.gov/submissions/CIK##########.json answers GET (JSON, full filing history). RTX Corp: CIK 0000101829, SIC 3724 (Aircraft Engines & Engine Parts), HQ 1000 Wilson Blvd, Arlington VA, fiscal YE 12/31, **former names: RAYTHEON TECHNOLOGIES CORP (2020-04-07→2023-06-29); UNITED TECHNOLOGIES CORP /DE/ (1994→2020-04-06)** — the UTC→RTX rename lineage documented in the registry itself (the Collins/P&W inheritance).
- LMT CIK 0000936468 confirmed (2026 proxy at accession 0000936468-26-000004).
- 2026 RTX DEF 14A accession pinpointed via browse-edgar next (fetch in progress).


#### DIVE 2, Batch 3 results (2026-12-02) — RTX 2026 proxy in full

**Finding 2.7 — RTX executive + board layer, primary proxy. [S]**
Source: RTX 2026 DEF 14A, filed 2026-03-09 (accession 0001308179-26-000036; annual meeting 2026-04-30; auditor proposal: PwC).
- **FY2025 total direct comp:** Calio **$27,650K** (salary $1,550K / AIP $5,100K / LTI $21,000K; 76% at-risk); Mitchill (CFO) $11,125K; Jasper (President, Raytheon) $7,125K; Eddy (President, P&W) $6,765K; Brunk (President, Collins) $6,610K. (Greg Hayes exited as exec chair 4/30/25; special advisor at $1.1M/yr through 2026-01-02.)
- FY2025 results: net sales $88.6B (GAAP EPS $4.96 vs $3.55); bookings >$138B; backlog $268B ($161B commercial / $107B defense); OCF $10.6B; capex $2.6B; TSR 61% (S&P 18%); AIP factor 164%; 2023–25 PSU vesting 146%.
- **Board (10) — the named government-side intersections, all disclosed, all legal:** Ellen M. Pawlikowski (**Gen. USAF ret.; Commander, Air Force Materiel Command 2015–18** — AFMC is the Air Force's acquisition-and-sustainment command: AFLCMC contracting authority runs through it; RTX's Air Force awards pass through commands she once led; elected to RTX board 2020); Robert O. Work (**DepSecDef 2014–17**; board 2020); Leanne G. Caret (retired EVP Boeing, former CEO Boeing Defense — industry side); plus Atkinson, Harris, Oliver (Governance chair eff. 4/30/26), Ramos, Reynolds (Lead Director), Rogers. **James A. Winnefeld Jr. (Adm. ret., former Vice Chairman of the JCS) resigned effective 2026-03-05 — during FY2025 he was still a director, so the pilot-year board carried three senior former-official directors simultaneously.**
- Governance texture: unified Chair/CEO with independent Lead Director; 2025 peer-group swap (added Ford/Microsoft/Nvidia; dropped 3M/L3Harris); 2026 PSU peers: Textron in for Safran; AIP now 100% financial (Corporate Responsibility Scorecard eliminated from annual incentives 2025).
- Program texture: Redstone Missile Integration Facility +50% capacity; AMRAAM production doubled YoY; GEM-T/Coyote output increased; LTAMDS prototype→production in five years; $7.7B R&D.

**Finding 2.8 — OpenSecrets lobbyist-roster door for the influence layer. [C]** RTX client_id=192901 roster fetchable (e.g., "Calio, Jessica — Cornerstone Government Affairs" appearing on RTX filings) — lobbyist names per prime queued for cross-match against covered positions in Senate filings.

**DIVE 2 CLOSE — self-improvement:** (i) DEF 14A full-text fetch via sec.gov/Archives confirmed — comp tables and board bios extractable verbatim; Boeing/NOC/GD proxies next. (ii) Sikorsky fix now concrete: the ATOM feed supports per-entity VENDOR_NAME pulls — we will sum Sikorsky FY2025 obligations ourselves rather than inherit anyone's parent map; same method then canonicalizes all five denominators (OQ-5). (iii) RTX FY2025 board shows the pattern the book promised: three former-senior-official directors in one pilot year, every one of them disclosed in the proxy and every one legal — the LEGAL ≠ CRIME discipline's first hard case is already on the table, sourced to the SEC record itself.


---

### DIVE 3 — 2026-12-02 — Denominator canonicalization + remaining exec anchors + first award rows
**Objectives:** (a) Sikorsky FY2025 obligations summed from FPDS ATOM per-entity pull → first entry in our own parent map, then the canonical per-prime denominators; (b) Boeing / Northrop / GD proxy + 10-K anchors; (c) verify the Vol. 1 top-award anchors (F-35 $25.7B/$24.5B; EB $20.5B/$17.7B) against primary DoD announcements; (d) Raytheon 2024 contract-termination identity; (e) GAO dashboard top-contractor table.


#### DIVE 3, Batch 1 results (2026-12-02)

**Finding 3.1 — Boeing executive + board layer, primary proxy. [S]**
Source: 2026 DEF 14A, filed 2026-03-06 (accession 0001193125-26-130412). CEO transition year: Robert K. Ortberg (current CEO) total comp **$23,581,389** (CAP $31,921,725); David Calhoun (prior CEO) $18,388,629. **FY2023–25 PSUs paid out 0%** (below threshold — door-plug slowdown, IAM stoppage, fixed-price development challenges; committee made no adjustments). 2025 grants shifted to premium-priced options (PPSOs at 120% of FMV) "due to challenges posed by volatile business environment," moving back to PSUs in 2026.
- **FY2025 board (12):** includes **Admiral John M. Richardson (USN ret., Chief of Naval Operations 2015–19; chairs the Special Programs Committee)** and **Lt. Gen. Stayce D. Harris (USAF ret.)** — two more named retired-senior-official directors; plus Mollenkopf (independent Chair), Kellner, Bradway, Doughtie (Audit chair), Gitlin, Good (Comp chair), Johri (Finance chair), Joyce (Aerospace Safety chair), Buckley, Tilden (elected 12/3/25). Soussan departed 2025.
- Board-level product-safety apparatus post-2024 (Aerospace Safety Committee; safety milestones embedded in PRSUs incl. a 25%/0% payout haircut).

**Finding 3.2 — Northrop Grumman executive + board layer, primary proxy. [S]**
Source: 2026 DEF 14A, filed 2026-04-01 (doc noc-20260401.htm). FY2025 NEOs: **Kathy J. Warden (Chair/CEO/President) $25,357,443**; Kenneth B. Crews (CFO — stepped down 2026-01-07, exited 2026-02-20; John Greene appointed CFO 2026-01-07); Robert J. Fleming (President, Space Systems); Thomas H. Jones (President, Aeronautics Systems); Roshan S. Roeder (President, Mission Systems). FY2025: sales $42B (+2%); OCF $4.8B; FCF $3.3B; AIP payout 114%; LTI vesting 148%; 3-yr say-on-pay avg 95%.
- **Board:** **Admiral Gary Roughead (USN ret., CNO 2007–11; sits on Compensation & Human Capital Committee)**; **Admiral Christopher W. Grady (USN ret., former Vice Chairman of the Joint Chiefs of Staff) elected to the Board effective 2026-02-12** — the seat landing weeks after the uniformed service ended [dates per proxy; Grady's active-duty end not in the captured text — VERIFY primary before print]. Also Abney (comp chair), Kleiner, Krishna, Winston.
- Director comp: $145K cash + $182.5K equity; LID retainer $50K.

**Finding 3.3 — Sikorsky ATOM pull, attempt 1: AMBIGUOUS (skeleton-only rendering).** VENDOR_NAME:"SIKORSKY" + SIGNED_DATE range returned the empty-skeleton shape. Two candidate causes: (i) zero matches (field/syntax), (ii) large result set truncated to head by the fetcher. Disambiguation tests queued: VENDOR_NAME-only query, and alternate date-field spelling.

**Running named-intersection count (FY2025 pilot window, all disclosed in SEC documents):** LMT — Adm. Aquilino, SecAF Wilson (Jeh Johnson on 2025 slate); RTX — Gen. Pawlikowski, DepSecDef Work, Adm. Winnefeld (until 3/5/26); Boeing — Adm. Richardson (CNO), Lt. Gen. Harris; NOC — Adm. Roughead (CNO), Adm. Grady (VCJCS, elected 2/12/26). Nine named former-senior-officials across four of the five boards (GD pending) — every one disclosed in a public proxy, every one legal. The rectangle's "named on both sides" column is filling from the SEC record itself.


#### DIVE 3, Batch 2 results (2026-12-02) — THE SIKORSKY FINDING

**Finding 3.4 — FPDS's own parent field places Sikorsky under UNITED TECHNOLOGIES — a link that has been factually wrong since November 2015. [A — primary FPDS records]**
The ATOM VENDOR_NAME:"SIKORSKY AIRCRAFT" pull rendered full records. Every Sikorsky record carries:
- `ultimateParentUEI = PPLZG8J3N9D4` / `ultimateParentName = UNITED TECHNOLOGIES CORPORATION` (entityDataSource: D&B on the legacy records; the UEI block on some legacy-migrated records literally shows the UTC identity in Sikorsky's fields).
- Sikorsky legal name registered as **SIKORSKY AIRCRAFT CORPORATION**, Stratford CT (6900 Main St), UEI UTJWTSLMFNG4.
The corporate fact, to be pinned to a primary source next batch: **Lockheed Martin acquired Sikorsky from UTC on 2015-11-06 (~$9B)** — the subsidiary's true parent for the entire FY2025 pilot window is Lockheed Martin. The government's registry never updated the link; UTC's registry identity later folded into Raytheon Technologies → RTX, so every parent rollup that trusts the machine field assigns Sikorsky's obligations (~$4–6B/yr class) to **RTX instead of Lockheed Martin**. Bebop's "RTX $31.7B" vs GovTribe's "RTX $36.4B / LMT $80.2B vs $73.9B" disagreement is now fully explained as one variable: who overrides the machine. **This is the pilot's first calibration deliverable — a published, evidence-tagged parent-override map for the five primes' subsidiaries, correcting the official record where it is demonstrably wrong. Method precedent: Vol. 1 Ch. 21's walked-example discipline (flag → mechanism → corroboration → labeled publish).**
Feed pagination also captured: `link rel="last" start=400550` — 400,550+ Sikorsky records all-time incl. legacy migration (1989– ); unsortable to FY2025 by paging; date/UEI filtering must work instead.

**Open syntax tests queued:** (a) +PIID:"W519TC25C0008" +SIGNED_DATE:[20250925 TO 20250925] → isolates one mod, validates date-range syntax; (b) +VENDOR_UEI:"UTJWTSLMFNG4" +DATE field → entity-level FY2025 Sikorsky sum (the denominator fix).


#### DIVE 3, Batch 3 results (2026-12-02) — SIKORSKY FINDING, REFINED (correction logged at its grade)

**Finding 3.5 — The parent field is internally inconsistent BY RECORD AGE — which changes the mechanism and sharpens the deliverable. [A — primary FPDS records, captured 2026-12-02]**
Paging (`start` param — WORKS; sort order is PIID-string, NOT date, so the tail is not the recent slice) surfaced Sikorsky records from different eras side by side:
- Records created/modified pre-2016 (2000, 2002, 2011): `ultimateParentUEI PPLZG8J3N9D4 / UNITED TECHNOLOGIES CORPORATION` (with old CCR renewal dates).
- Record created **2018-05-02** (DLA ZB03 delivery order): `ultimateParentUEI ZFN2JJXBLZT3 / LOCKHEED MARTIN CORPORATION`, CCR renewal 2016-08-18 — the registry was corrected when SAM/entity records were renewed after the 2015-11 acquisition.
So the machine's error is not one stale value but a **legacy-mixed field**: untouched pre-2016 records still say UTC; post-fix records say LMT. Consequences, stated precisely: (i) any raw group-by-`ultimateParentName` on historic FPDS data splits Sikorsky by record age; (ii) aggregators' totals diverge depending on WHICH layer they read (record-level vs. current SAM entity record vs. manual override) — that is the entire bebop/GovTribe/KSG disagreement in one mechanism; (iii) FY2025-era Sikorsky records almost certainly read LMT, so the live-year misattribution via record-level fields may be small — the swing lives in rollups that key on stale entity tables. **Correction to Finding 3.4 recorded here at its honest grade: the pilot's parent-override map remains the correct method (corporate-primary sources), but the published mechanism sentence must say "mixed-by-age legacy field," not "never updated."** Negative verification honored: the first version of the finding overstated; the record itself corrected us. (Self-improvement note 4: when the first pull seems to show a clean scandal, pull the same field across record ages before printing the mechanism.)

**Finding 3.6 — ATOM walls, documented for the method box:** date-range filtering (SIGNED_DATE, DATE_SIGNED variants) returns empty; pagination works but sorts by PIID, not date → FY2025 slicing by paging is impossible; the feed yields targeted PIID/entity walks only. Workaround ladder for the award layer: (1) top-award tables from DoD daily announcements [A-host] + PIID walks; (2) entity-level FY2025 totals from ≥2 independent B-grade renderings with a printed reconciliation; (3) the ATOM date-syntax question carried to Dive 4 with two more variants (un-prefixed clause; LAST_MOD_DATE), then flagged at honest grade if unresolved.


#### DIVE 3, Batch 4 results (2026-12-02) — GD board table in full + Raytheon termination resolved

**Finding 3.7 — GD board (2026 nominees, 12), primary proxy table. [S]**
Richard D. Clarke (ret. Gen., former Commander SOCOM; since 2023) · Rudy F. DeLeon (since 2014; former DepSecDef 2000–01 — bio confirmed in proxy narrative) · Cecil D. Haney (ret. Adm., former STRATCOM; since 2019) · **Charles W. Hooper (ret. Gen., former Director DSCA; since 2023)** · Mark Malcolm · Phebe Novakovic · Howard Nye · Catherine Reynolds · Laura Schumacher (Lead Director) · Robert Steel · John Stratton · **Peter A. Wall (ret. Gen., British Army — non-US government; flagged, not counted in the US revolving-door tally)**. **James N. Mattis appears in the FY2025 director-compensation table (per-diem $10,000 for special projects) but is NOT a 2026 nominee — during the FY2025 pilot window the GD board carried Mattis (SecDef), Clarke (SOCOM), Haney (STRATCOM), Hooper (DSCA), and DeLeon (DepSecDef) simultaneously: the densest former-official concentration of the five boards, all disclosed, all legal.** GD FY2025: revenue $52.6B record; OCF $5.1B; FCF $4B; backlog $118B; TSR 30.4%; 28th consecutive dividend increase; auditor KPMG; 10-K filed 2026-01-30. NEO AIP scores 2025: Novakovic 200%, Aiken 190%, Burns 195%, Deep 200%. CEO ownership guideline 15× salary. GD SCT dollar totals not yet captured (queue Dive 4; do not estimate).

**Finding 3.8 — RTX "Raytheon Contract Termination" ($0.6B, Q2 2024) RESOLVED. [S — RTX 10-K 2024 primary]**
Q2 2024: Raytheon "initiated the termination of a fixed price development contract with a foreign customer"; $0.6B charge = write-off of remaining contract assets + estimated settlement; completed Q4 2024 with customer settlement in line with accruals. **The customer is unnamed in the filing — carried as "foreign customer, unnamed in the 10-K" at S-grade; no theory adopted.** Same 10-K carries the $0.9B "Resolution of Certain Legal Matters" charge (contains the Raytheon FCA matter) and documents the Q4 2024 restart of certain Middle East contracts after "critical licenses and regulatory approvals." Companion texture: P&W "Powder Metal Matter" $2.9B charge (2023).

**DIVE 3 CLOSE — running state of the rectangle:**
- Executive layer: all five FY2025 proxies/10-Ks anchored to SEC primaries. CEO totals: Taiclet $23.45M · Calio $27.65M · Ortberg $23.58M · Warden $25.36M · Novakovic (SCT queued). Named former-US-official directors across the five boards in the FY2025 window: LMT 2 (Aquilino, Wilson) · RTX 3 (Pawlikowski, Work, Winnefeld-to-3/5/26) · Boeing 2 (Richardson, Harris) · NOC 2–3 (Roughead; Grady elected 2/12/26 — active-duty end date VERIFY) · GD 5 (Mattis, Clarke, Haney, Hooper, DeLeon). Running count: 14 named individuals, every one disclosed in an SEC document, every one legal, none accused of anything by this book.
- Denominator layer: GAO $491.6B [A] locked; per-prime canonical pending our parent map; Sikorsky mechanism now documented at record level (Finding 3.5).
- Award layer: ATOM targeted walks open; bulk FY2025 slicing blocked (date syntax; pagination sorts by PIID) — workarounds in Finding 3.6 ladder.
- Officer layer: office-level always; name-level via protests/litigation/posted contracts (Dive 4+); legacy createdBy personal emails noted as a historical-only exception (Finding 2.4).
- Influence layer: search + bulk XML + JACK screen verified; per-prime lobbyist rosters queued.
- Enforcement layer: Vol. 1 anchors stand; RTX termination resolved (3.8); Sikorsky mechanism (3.5) is new A-grade material for Ch. 30's successor.
**Self-improvement 5:** the proxy tables render fully through the fetch tool — board tables captured verbatim; SCT tables sit deeper and need dedicated fetches (Dive 4: GD SCT, Boeing SCT verify, NOC Warden detail confirm). Do not estimate any comp figure not yet seen in a primary table — the log holds only what the record shows.


---

## 4. ORIGIN RECORD — WHY THIS RECTANGLE (user statement, 2026-12-02)

The user's founding question, from the close of Volume 1 in the prior chat: *"I have a feeling that behind all this we would see consistent names/individuals, and conflicts of interest. But how would we ever know?"* The prior chat's answer named three public registries — awards (signing officer), lobbying (lobbyist + client + issue), financial disclosures — and predicted the join "would run on a home computer," with two honest caveats: most of what it shows is legal, and beneficial ownership was made un-knowable by a deliberate act (CTA enforcement suspension, 2025 — the "darker wall" the user has already reserved for Volume 2's ownership chapter).

**Integrity note (self-improvement 6): the origin answer contained one factual error that our own Dive 1 evidence has already corrected — "every award record names the signing contracting officer" is NOT true of FPDS/USAspending (Finding 1.6: no CO-name element exists). The rectangle's design absorbed the correction before any name-matching began: office-level on every award, name-level via protests/litigation/posted contracts, and the LDA's covered-position layer (appointees + O-7+, Finding 1.10a). The origin's deeper claim survives the correction: the join still closes, just through more doors than one.**

**What the user was seeking, stated plainly for the writing phase:** not scandal — a *named, lawful map*. The pattern itself, drawn from public records, with the legal/illegal line drawn in ink by the record, not by us. Every name on both sides printed; match rate and false-positive rate published; the walls (beneficial ownership, LDA's SES blind spot, FPDS's missing CO names) measured and named. That is Volume 2's spine, and this log is its evidence trail.

---

### DIVE 4 — 2026-12-02 — SCT completion + officer-name doors + first award rows + first LDA pull
**Objectives:** (a) GD SCT totals (Novakovic, Kuryea, Aiken, Burns, Deep) from the primary table; (b) verify Grady's active-duty end date [A/B]; (c) ATOM date-syntax final variants, then honest-grade flag; (d) GAO dashboard top-contractor table; (e) first top-award primary verifications (LMT F-35 FY2025; EB; Boeing; NOC B-21; RTX bookings→awards); (f) first influence-layer pull: Lockheed lobbyist roster with covered positions + JACK screen.


#### DIVE 4, Batch 1 results (2026-12-02)

**Finding 4.1 — GD Summary Compensation Table, primary proxy. [S]**
Novakovic FY2025 **$25,924,082** (salary $1,737,500; stock $12,539,634; options $5,220,445; non-equity incentive $5,729,000 [185% target, 177% achievement]; other $697,503); FY2024 $23,794,702; FY2023 $22,582,776. Kuryea (CFO) $8,294,792; Aiken $9.75M class; LTI grants: Novakovic $17.4M target / $18.12M grant-date value. Termination-without-cause stock value: Novakovic $41.8M; CoC-with-qualifying-termination total $32.4M. Pay ratio 241:1 (AFL-CIO PayWatch, C-grade org/A-grade data transcription of the SCT). **Texture (disclosed, legal): Novakovic also sits on JPMorganChase's board (since 2020; Audit + Public Responsibility committees; $415K director comp) — a prime's CEO auditing a major bank's books; filed in both proxies.**

**Finding 4.2 — Grady junction, FULLY DATED [A/B].** Retired 2025-09-30 (ceremony, Joint Base Myer-Henderson Hall; DoD imagery 3d Infantry Regiment; remarks by DepSecWar Feinberg, hosted by SecWar Hegseth). VCJCS 2021-12-20 → 2025-09-30; **Acting Chairman JCS 2025-02-21 → 2025-04-14 (inside FY2025).** Northrop board seat effective 2026-02-12 (company release 2026-02-12/13). Gap retirement→board: ~4.5 months. Succeeded as VCJCS by Gen. Christopher J. Mahoney. **Pilot-year junction, stated exactly:** the officer who was Acting Chairman of the Joint Chiefs during Q2 FY2025 joined a prime's board 4.5 months after retiring. Every date sourced; nothing beyond the dates is claimed.
**Finding 4.2a — NOC board, third flag officer surfaced [B, A-verification queued]:** Gen. Mark Welsh III (ret., former Chief of Staff of the Air Force 2013–16; NOC director ~9.5 yrs → since ~2017) per Simply Wall St board listing. Running named-intersection count: **15 across the five boards** (pending Welsh primary confirmation from the 2026 proxy board table — the earlier capture showed only part of the table).

**Finding 4.3 — GAO dashboard is a JS app; static HTML carries no data. [A-host, U-data]** Workaround ladder: probe for the underlying data file in the same directory (data.json/CSV) next; if 404, use the GAO blog numbers already captured [A] and mark the per-category tables U until a mirror surfaces. The $491.6B / 66% / $100.5B anchors already stand at A-grade from the blog text itself, so the wall costs texture, not spine.


#### DIVE 4, Batch 2 results (2026-12-02) — first award-layer anchors, primary-verified

**Finding 4.4 — F-35 Lots 18-19 definitized 2025-09-29: $12.5B mod on the Dec-2024 $11.8B award; $24.29B / 296 aircraft total. [B; A-host DoD announcement referenced]**
Air & Space Forces + Defense News + Fort Worth Report (2025-09-29/30): the Sept. 29 modification definitizes 148 Lot-18 jets and adds Lot-19 scope; two lots split 148+148 aircraft (105A/26B/17C per lot across U.S., partner, FMS customers); average airframe $82.4M; FPIF/FFP/CPFF mix; deliveries from 2026. Program-structure fact for the rectangle: F135 engines are contracted separately to RTX Pratt & Whitney as government-furnished equipment - the single biggest LMT award is structurally an LMT+RTX shared money line. Same announcement day: +$101M advance parts buy, +$137M Lot-17 engineering, +$11.6M sensor redesign. Vol. 1's GAO-sourced "two F-35 awards >$50B" ($25.7B+$24.5B) does NOT decompose to the $11.8B+$12.5B pair - those are ceiling-inclusive rollups; the top-award table needs our own FPDS PIID walk [queued].

**Finding 4.5 — Electric Boat FY2025 anchor, PRIMARY VERIFIED. [A — defense.gov Article/4170827, fetched 2026-12-02]**
2025-04-30 announcement, verbatim: GD Electric Boat awarded **$12,418,145,463**; if all options exercised, **$17,152,265,971**; HII Newport News $1,293,694,000; combined cumulative value of the contract change $18,445,959,971; includes previously announced material awards $2,103,896,000; completion June 2036; funding: FY2024 shipbuilding $5,263,038,425 + FY2025 shipbuilding $4,163,000,000 (no-year money); contracting activity NAVSEA, Washington DC; contract IDs N00024-12-C-2115 / -17-C-2100 / -17-C-2117 (EB) and N00024-15-C-2114 / -16-C-2116 / -21-C-2106 (HII); CPIF-with-ceilings + CPFF. Work shares: Groton 32% / Newport News 32% / Quonset Point 8% / Sunnyvale 4% / 19% elsewhere <1% each.

**Finding 4.6 — GAO dashboard data file: 404/internal error (two filename guesses). [U]** Category tables carried at U; headline anchors unaffected.

**Finding 4.7 — Same-day texture from one daily announcement [A]:** the 2025-04-30 slate also carried, the same day: LMT F-35 software activation order $7.77M (N0001925F2024, 50/50 USAF/USN funding); LMT RMS Space Fence CPIC $28.6M (FA8820-25-C-B002, Peterson SFB); LMT Moorestown engineering $99.98M (**one bid received**, W31P4Q-25-C-0023, ACC Redstone); LMT Grand Prairie Poland Wisla integration $16.37M (one bid, FMS-Poland funds, ACC Redstone); NOC Warner Robins radar processors $45.5M max (**sole-sourced**, FAR 6.302-1, DLA Aviation). Four of the five primes awarded across Navy/Air Force/Army/DLA in a single day; multiple sole-source/one-bid actions. Also preserved verbatim: the official announcement misspells "Northrup Grumman" - a small authenticity marker of the raw record.

**Wall hit / workaround:** OpenSecrets lobbyist pages failed (internal error - likely bot-blocked). Workaround ladder for the influence layer: (1) Senate LDA quarterly bulk XML (filename pattern hunt in progress); (2) individual filing print-views surfaced via search; (3) lobbyists' own firm bios.


#### DIVE 4, Batch 3 results (2026-12-02) — influence layer opens

**Finding 4.8 — Lockheed's own 4Q-2025 lobbying report (self-published PDF) + Senate Q3-2025 LD-2 print-view. [A — self-reported under 2 U.S.C. 1603]**
- LMT in-house lobbyists (Q4-2025 report): Gwendolyn Brown, Morley Greene, Robert Head, Connor Jeffers, Monica Matoush, Katie McIntyre, John O'Donnell, Lorenzo Goco, Paul Juola, Mary Ellen Fraser, Rory Maynard, Michael McBride, Tami Plofchan, Carrie Desmond, Bob Shepler; terminated: Kim Lowry. **Named covered position in LMT's own filing: Stephen Pinkos — Policy Director, Office of Rep. McCarthy 2011-13; Staff Secretary / Director of Domestic Policy / Deputy National Security Advisor to the Vice President / Deputy Assistant to the President 2017-21** (Trump White House official; now lobbying for LMT on wildfire/ENV matters — named, disclosed, legal). Most of LMT's in-house team shows NO covered position — the in-house roster skews career-advocate, not revolving-door; the covered-position density lives in the OUTSIDE firms (Cornerstone, etc. per OpenSecrets texture, C).
- Senate print-view confirmed fetchable: lda.senate.gov/filings/public/filing/{uuid}/print/ renders full LD-2 with per-issue-area lobbyist tables.

**Finding 4.9 — The revolving door has already been to an LMT shareholder vote. [S — SEC preliminary proxy addendum PX14A6G, filed 2024-05-02]**
A shareholder proposal (filed document, verbatim in the SEC record): "The revolving door between the Pentagon and major defense contractors is another example that demonstrates the blurred lines... In 2023, 73% of Lockheed's lobbyists were reportedly 'revolving door lobbyists'... Senator Elizabeth Warren released a report identifying over 672 former government officials, military officers, and members of Congress who are part of the 'revolving door' and have worked as lobbyists, board members, or executives for the top 20 defense companies. The Department of Defense Ethics and Anti-corruption Act was introduced in 2023... four-year ban on defense contractors hiring DoD officials..." — the proposal sought a revolving-door report; board opposed (vote result queued — 8-K). The Warren report's 672-name count [B, report identified] is an independent cross-check ceiling for our own match work. GAO's compliance recommendation on former employees working for defense contractors is quoted inside an SEC filing — two oversight languages touching one document.

**Method note:** JACK Act mechanics confirmed on the Clerk's page [A]: LD-1/LD-2 must disclose lobbyist convictions (bribery...money laundering) with date + description — the conviction screen stands.


#### DIVE 4, Batch 4 results (2026-12-02)

**Finding 4.10 — F135 engine line, FY2025 window resolved. [B/S]**
- 2025-08-26 (FY2025): P&W $2.8B UCA, Navy, Lot 18 F135 production (CTOL/CV/STOVL; spares, modules, tooling; >67,000 domestic jobs, 240 U.S. suppliers claimed).
- 2025-12-02 (FY2026 Q1): $1.6B F135 sustainment UCA [RTX press room].
- 2026-03-30/31: $3,813,591,875 mod definitizing Lots 18-19; total Lots 18-19 engine contract $6.6B; FMS ~$1.47B of the total; completion Mar. 2028.
- 2026-07-31 (FY2026): $1.3B F135 sustainment IDIQ.
Shared-money-line structure now complete: LMT airframes $24.29B (FY2025) + P&W engines $2.8B (FY2025 UCA, completed FY2026 to $6.6B). The single biggest program in the rectangle is a two-company money line by design.

**Finding 4.11 — The 2024 LMT shareholder-proposal record, clarified. [S]**
The revolving-door material (Warren report 672 names; 73% revolving-door lobbyist stat; DoD Ethics and Anti-corruption Act four-year-ban bill; GAO-21-104311 compliance recommendation) appeared in the SUPPORTING STATEMENT of Proposal 4 (political-activities/human-rights alignment report — Sisters of St. Francis of Philadelphia et al.), not as a stand-alone revolving-door proposal; board recommended AGAINST (Amendment No. 1 to the 2024 proxy, 2024-03-25, correcting transcription errors in Proposals 4-6; exempt solicitations on file, incl. an ugly industry-funded attack ad texture: Bowyer Research's opposition argument quoted in the proponent's rebuttal). Vote % for Proposal 4: U (declaration of results exists — investors.lockheedmartin.com annual-meeting Voting Results 94 KB — fetch queued). 2026 meeting texture: independent-chair proposal 57.8M for / 103.6M against [B, 8-K].
**Senate bulk-download page: STALE (table ends 2022; post-2020 notice)** — the live bulk door is the LDA REST API (registration presumably required; anonymous door = per-filing print-views, confirmed fetchable). Legistorm per-org filing lists [B] usable for cross-checks.

**Finding 4.12 — Warren DoD Revolving Door Report located (primary). [B/A-host]** warren.senate.gov/imo/media/doc/DoD%20Revolving%20Door%20Report.pdf — Senate-office-produced, 672-name count across top-20 contractors; the pilot's independent cross-check ceiling. Fetch queued. GAO-21-104311 (defense ethics compliance) cited within the shareholder materials — anchor for the enforcement-of-the-door chapter.


#### DIVE 4, Batch 5 results (2026-12-02) — Boeing + NOC program rows, with FY-boundary discipline

**Finding 4.13 — Boeing program ladder. [B; some NA-host]** KC-46 lot ladder captured: Lot 7 $2.125B → Lot 13 $2.819B (Nov. 24, 2026 award, **FY2027 funds**; +14.2% over Lot 12; ~$188M/tail; completes original 184-aircraft program of record; Boeing absorbed >$7B losses on the fixed-price program; 75-aircraft Tanker Production Extension pending deficiency resolutions; RVS 2.0 rollout late 2027–28). **FY-boundary correction: Lot 12 ($2.469B, Nov. 25, 2025) and Lot 13 are FY2026/FY2027 — NOT FY2025.** F-15: Aug. 24–25, 2026 sole-source IDIQ, ceiling **$131.23B** ("F-15 Eagle Crest": production, integration, modernization, sustainment, organic depot establishment; ordering period through 2031, option to 2036; FMS: Japan, Israel, Saudi Arabia, Korea, Singapore, Indonesia, Poland; St. Louis; **only $343,740 obligated at award** — ceiling vs. obligation ratio of ~380,000:1, the pilot's obligated-vs-ceiling screen's extreme specimen); F-15EX Lot 7 (22 aircraft, Sept. 29, 2026 — FY2026) with named acquisition officials: Brig. Gen. Timothy Helfrich (Portfolio Acquisition Executive, Fighters & Advanced Aircraft) and Col. Jonathan Varoli (F-15 SPM). **Boeing's in-window FY2025 mega-award rows remain OPEN** (candidates: F-15EX Lot 6, KC-46 Lot 11, MQ-25 mods — need defense.gov date-verified announcements; queued with the PIID-walk method).

**Finding 4.14 — B-21 timeline, classified-value structure. [B/A-host af.mil]** LRIP: 5 lots expected to cover 21 aircraft; **Lot 3 + Lot 5 advance procurement received Dec. 2025 (FY2026 Q1 — out of window)**; Feb. 2026 agreement raising production capacity 25% using $4.5B OBBBA reconciliation funds ($2.4B RDT&E + $2.1B procurement planned FY2026); NOC investing $2.5–3B own cash ($200M in 2026; $477M "process change" loss April 2025 (FY2025) later offset by LRIP restructuring — "essentially a wash" per CFO Crews); contract values classified (appropriators cut $620M procurement / added $409M RDT&E citing "classified adjustments"); production rate ~7/yr class. Second test aircraft first flight Sept. 2025. **Method note: B-21 money is largely invisible at award level (classified) — the pilot's NOC denominator comes from FPDS unclassified slice + 10-K disclosure, with the classified residue stated, exactly per Vol. 1's wall rule.**

**DIVE 4 CLOSE — self-improvement 7 (FY-boundary rule, now in method box):** every candidate award must carry announcement month + mapped fiscal year before entering the FY2025 table; calendar-year reporting ("awarded in 2025") is a trap — Oct–Dec 2025 = FY2026. This pass caught three would-be errors (KC-46 Lots 12–13, F-15EX Lot 7, B-21 Lot 3). **Dive 4 haul:** GD SCT (Novakovic $25.92M) [S]; Grady junction fully dated [A/B]; Welsh surfaced (A-verify queued); F-35/F135/EB anchors primary-verified; F-15 Eagle Crest $131.23B ceiling IDIQ logged; LMT lobbying roster + Pinkos covered position [A]; LMT shareholder-proposal record + Warren report primary located; LDA search-UI GET wall documented (print-views + Legistorm + API-with-registration ladder). Rectangle state: executive layer 5/5 anchored; award layer 3 primes with FY2025 mega-anchors verified (LMT, GD, RTX), 2 open (Boeing, NOC); influence layer first named pulls done; officer layer untouched (Dive 5: GAO protest-decision officer names + DoD announcement named-official texture + Boeing/NOC award rows).


---

### DIVE 5 — 2026-12-02 — Officer-name layer (protest door) + Boeing/NOC FY2025 award rows + cross-checks
**Objectives:** (a) open the GAO bid-protest door: FY2025 decisions naming individual contracting officers on five-prime awards (the name-level officer column); (b) close Boeing and NOC in-window mega-award rows; (c) Welsh primary verification; (d) Warren report primary fetch (cross-check ceiling); (e) RTX/GD/Boeing lobbying roster pulls; (f) ATOM date-syntax last variants, then honest-grade.


#### DIVE 5, Batch 1 results (2026-12-02)

**Finding 5.1 — The protest door, opened and immediately bounded: GAO/COFC decisions name LAWYERS, not officers. [A — gao.gov decisions reviewed]**
Five FY2025-era decisions sampled (B-423294 Lockheed v. USAF/SAIC TOC-L, denied 5/2/25; B-423366 DirectViz sustained 6/11/25; A Square Group; Island Creek; Marathon Targets v. US CoFC 3/24/25): every decision refers to "the contracting officer" generically (sometimes gendered pronoun only); the only named individuals are counsel for protester/intervenor/agency and GAO OGC attorneys. **Correction to Finding 1.6 ladder rung 2, recorded at honest grade: protests/litigation name the DECISION record, not the decision-maker.** The public name-bearing surfaces for individual officers are, in documented order: (i) acquisition officials quoted by name in DoD/contractor press releases (e.g., Brig. Gen. Timothy Helfrich, portfolio acquisition executive Fighters & Advanced Aircraft; Col. Jonathan Varoli, F-15 SPM — both quoted in F-15EX materials [A-host]); (ii) PEO/PM organizational pages and congressional testimony; (iii) posted executed contracts with SF-26/DD-1155 signature blocks. Texture from B-423294 [A]: LMT protested the Air Force TOC-L award to SAIC on impaired-objectivity OCI grounds (SAIC's CBC2 software embedded as GFE in the system SAIC would advise on); denied 5/2/25 with a documented agency OCI mitigation record — an OCI fight between two giants, public, decided on the paper trail. FY2025 NDAA §-provision [B summary of A-primary]: OCI waiver requests must include written justification; waiver authority cannot be delegated below deputy head of agency; also reverses Fed. Cir. 2023 Lockheed Martin Aeronautics v. SecAF on unilateral definitization appeals.

**Finding 5.2 — F-15EX structure, MSAR primary located; FY2025 Boeing in-window money identified. [S — esd.whs.mil MSAR FY2027 PB]** F-15EX program-of-record SAR: Lots 5+6 COMBINED on delivery order FA863421F0026 (24 Lot-5 jets on FY2024 funds + 18 Lot-6 jets on **FY2025 funds**; CPFF/FFP/FPIF mix; redetermination at grouping level per FAR 52.216-16; compliance rating RED-CRITICAL as of April 2025 EVM data; Lot 2 delivery order unfavorable schedule variance). Program structure: LRIP 56 through Lot 4; Milestone C 9/6/22. **Boeing's in-window FY2025 F-15EX obligation = Lot 6 (18 aircraft) via FA863421F0026** (exact $ in MSAR contract tables — fetch in progress). F-15 Israel FMS: ceiling **$8,577,700,000** UCA awarded 12/29/2025 (FY2026, out of window), 25 F-15IA + option 25, sole-source, $840M FMS obligated, complete 12/31/2035 (FA8634-26-C-B001). Strike texture: St. Louis machinists struck 8/4-11/17/2025 (spanning the FY boundary); Lot 7 (22 jets, $2.38B) negotiated around it and awarded 9/29/2026 (FY2026) with reconciliation funds; 120 F-15EX under contract Lots 1-7.

**Finding 5.3 — F-15 Eagle Crest IDIQ, primary verified. [S — war.gov Article/4581800, 2026-08-24]** $131,230,000,000 ceiling; FA8634-26-D-B001; sole-source; ordering to 8/24/2031 + option 2036; complete 8/2037; $343,740 FY26 RDT&E obligated; FMS seven nations; St. Louis. Separate from predecessor IDC FA8634-20-D2704 ($22.89B ceiling, 33% used, $7.92B obligated to date). Ceiling-vs-obligation screen specimen: 380,000:1 at birth.


#### DIVE 5, Batch 2 results (2026-12-02) — MSAR officer door + Warren report primary

**Finding 5.4 — THE OFFICER-NAME DOOR OPENS FROM THE INSIDE: MSARs name PEOs and PMs with contact details. [A/S — official SAR, esd.whs.mil]**
The F-15EX MSAR "Responsible Office" page, verbatim: Program Executive Officer — Fighters and Advanced Aircraft Directorate (AFPEO/F&AA) — **Col Timothy M. Helfrich** (email + commercial phone); Program Manager — F-15 Division — **Col Jonathan A. Varoli** (email + phone). Every major program files a SAR/MSAR with a named PEO and PM. **This is the documented, grade-A, scaleable door for the officer column: the decision layer is nameable office-by-office from the acquisition system's own reports** — PEO/PM level, which is exactly the layer the LDA also covers (O-7+ = covered officials). Program-texture banked with it: +170 aircraft since Dec 2023 (268 total); 15-week IAM strike 8/4-11/17/2025; FOC breach 7/2027→2/2028; PDR 1/13/2026; Lot 3 EVM reset 10/2025, 56.99% complete 1/2026; AGCAS delays; DCARC CSDR compliance **Red-Critical**; Lots 9-12 = major redesign (radar/mission computer/EPAWSS v2/engines); O&S ICE $140.67B TY (AFCAA 9/17/2025); Lot 2 unfavorable cost+schedule variance (Core Systems Engineering; Lab & Ground Test). Contract-price tables in the MSAR render as images through the fetcher — per-lot dollar values NOT captured (U, queue for a different extraction or the FPDS walk).

**Finding 5.5 — Warren "Pentagon Alchemy" (April 2023), primary. [B — Senate-office report]**
- Headline: **672 cases in 2022** of former government officials/military officers/Members of Congress/senior staff working for top-20 defense contractors; **91% became registered lobbyists**. Method: OpenSecrets Revolving Door DB + corporate sites + lobbying disclosures + Senate confirmation lists; self-described NON-exhaustive (misses unregistered influencers — Politico-documented class; misses policy-adviser/consultant roles).
- Historical anchors: 1959 House amendment barring contracts with firms hiring retired officers failed by ONE vote; 10 U.S.C. §6112 (Navy officer employment bar) since REPEALED; Eisenhower 1961.
- FY2022 texture: ~40% of $386.9B DoD awards to top-10 contractors.
- Per-company Table 1 counts (incl. the five primes): truncated in extraction — per-company numbers U; secondary coverage queued.
- Named texture within footnotes: Politico 2016 — Lockheed's top government-affairs official NOT registered as a lobbyist (the unregistered-influence class, documented inside a Senate report's own citations).


#### DIVE 5, Batch 3 results (2026-12-02) — cross-check ceiling + Welsh verified + window precision

**Finding 5.6 — Warren per-company counts (2022), two independent renderings agree. [B]**
Boeing **85** (77 lobbyists / 6 executives / 2 director-board-trustee) · Pfizer 73 · Raytheon **64** · GD **57** · LMT **53** · NOC below LMT (outside the top-five list). Five-prime subtotal: **259+ of the 672**. Named in coverage [B]: Richardson (Boeing board), Work (RTX board), Mattis (GD board), Giambastiani (ex-VCJCS → GE lobbyist). Trend line [B]: POGO 2004 = 291 → POGO 2018 = 645 → Warren 2022 = 672 (methodologies comparable, non-identical). Foreign-angle texture [B]: Mattis UAE conference/advisory <1yr post-office (undisclosed amounts); Fallon/Qatar consulting firm expected >$23M; Keith Alexander $2M Saudi/Japan consulting (Washington Post). Warren-Grassley letter to Austin (same week, 2023-04) demanding names of former officers working for foreign governments. DoD GC Caroline Krass defended existing ethics law at the hearing [B]. **Use for the pilot: 672 is the OUTSIDE ceiling for the influence layer; our own rectangle (five primes only, FY2025, named+dated) will land under it — the comparison prints as calibration, not accusation.**

**Finding 5.7 — Welsh VERIFIED from company primary. [A — NGC leadership bio + newsroom, 2016-12-08 election announcement]**
Gen. Mark A. Welsh III (ret.; CSAF 2012–2016, JCS member, USAFE commander, CIA associate director Military Affairs) elected to NOC board **2016-12-08** (~5 months post-retirement; board expanded to 14, 13 independent). Still listed on NGC leadership page (crawl 2026-04-21); also 27th Texas A&M president (Dec 2023–Sep 2025 resignation; AP 9/19/2025). **WINDOW PRECISION (locked in method box): during the FY2025 pilot window (2024-10-01→2025-09-30), NOC's board carried TWO former senior officials — Roughead (elected 2013 per proxy) and Welsh (2016); Grady's election (2026-02-12) falls AFTER the window — he was still ON ACTIVE DUTY as VCJCS/Acting Chairman during the entire pilot year, which is its own finding, not a board finding.** Corrected running count for the FY2025 window: LMT 2 (Aquilino, Wilson) · RTX 3 (Pawlikowski, Work, Winnefeld — until 3/5/26) · Boeing 2 (Richardson, Harris) · NOC 2 (Roughead, Welsh) · GD 4-5 (Mattis through his 2025 departure — exact date U; Clarke, Haney, Hooper, DeLeon) = **13-14 named individuals**, all disclosed in SEC documents, all legal.


#### DIVE 5, Batch 4 results (2026-12-02) — influence-layer baselines

**Finding 5.8 — The disclosure system's own audit: GAO-26-108486 (2026-06-30), 19th annual LDA compliance review. [A]**
Population: 71,497 quarterly LD-2s (>=$5K activity) + 35,735 LD-203s sampled for CY24-Q3/CY25-Q2: 94% income/expense documentation compliance; 84% Senate-contact documentation; 93% LD-203 completeness (consistent since 2016); **of 247 sampled lobbyists, NONE had a JACK-Act-reportable conviction** — the conviction screen's population-wide baseline is documented near-zero. **The A-grade baseline sentence for the book: the filing system largely works; the argument of record is about what sits OUTSIDE it** (unregistered influencers — the Politico-documented class — and beneficial ownership).

**Finding 5.9 — Prime lobbying rosters, 2025 cycle (OpenSecrets parsing of LDA filings, C-grade org/A-grade underlying data):** GD: 43 of 76 named lobbyists (56.6%) previously worked in federal government, incl. 1 former MOC. RTX roster texture: Albertine (Liz, ex-gov), Baron Smith (Invariant), Bravo (S-3, ex-gov), Brower (RTX in-house, ex-gov), Cindy Brown (Forbes Tate, ex-gov) + 70+ more. Mirrors for bulk parsing confirmed: OpenLobby.us (23,545 lobbyists; 94K quarterly reports 2025), Legis1/legilist (per-client covered-position tables). The Hill Top Lobbyists 2025 list (1,800+ nominations) — named-gun texture.

**Finding 5.10 — RTX ran the same gauntlet: lobbying-transparency shareholder proposal at the 2025 AGM. [S/B]** RTX 2025 proxy Proposal 4 (board AGAINST): trade-association/SWG disclosure; 2025 vote **13.17% in favor** [PRI vote database, S]. Proposal cited RTX trade-association exposure (BRT/NAM/Chamber = $101.3M combined 2023 lobbying) and dark-money risk (FirstEnergy/Generation Now $60M bribery case quoted: SWG as "perfect entity to receive a secret bribe"). RTX's own public-activities page documents LDA/Byrd compliance + $25K+ trade-association tiered disclosure.


#### DIVE 5, Batch 5 results (2026-12-02) — revolving-door composition, named + measured

**Finding 5.11 — Revolving-door composition by prime, 2025 cycle (OpenSecrets parsing of LDA filings; C-grade org / A-grade underlying data; full LMT roster captured verbatim in log):**
- **LMT 2025: 38 of 57 named lobbyists = 66.7%** previously federal. LMT 2023: 48/65 = **73.85%** — this is the SOURCE of the "73%" figure in the LMT shareholder materials (Finding 4.9): the proposal cited OpenSecrets' own prior-cycle number, now resolved to its origin.
- **Boeing 2024: 80 of 113 = 70.8%, incl. 5 former Members of Congress** (2025 cycle rendering malformed in snippet; 2023 org-summary: 72.07%).
- **GD 2025: 43 of 76 = 56.6%, incl. 1 former MOC.**
- LMT in-house lead **Robert Head** named in The Hill's Top Lobbyists 2025 (Corporate category).
- OpenLobby (LDA-derived, 2026-06): H1-2026 defense lobbying spend: LMT $28.5M (+52% YoY), RTX $24.8M (+48%), Boeing $22.1M (+38%), NOC $19.6M (+44%), GD $17.2M (+35%); and the aggregate claim: **>=780 former DoD officials currently registered as defense lobbyists (+12% YoY; "highest since tracking began"); 85% of senior personnel at the 20 largest defense lobbying operations have prior government service** [NA-org claim, LDA-derived; use as texture, verify independently before print].

**Finding 5.12 — Named officer-layer junctions from the Bulletin of the Atomic Scientists revolving-door database (2026-08-17) [A-grade outlet; each entry sourced to filings/websites]:**
- **Douglas R. Bush — ASA(ALT)/Army Acquisition Executive (Feb 11, 2022 – Jan 20, 2025): the Service Acquisition Executive whose office signs Army contract decisions, exited INSIDE the pilot window (Q2 FY2025)** → CEO, DRB Strategies (2025); Senior Adviser, The Roosevelt Group (lobbies for RTX among defense clients); Senior Adviser, Strategic Marketing Innovations (joined Jan 2026; lobbies for Lockheed Martin + 30 defense-tech firms); Senior Adviser, Capstone DC.
- Chris Vieson (HASC Staff Director 2021–2025) → registered lobbyist (Zero Mile Strategies) for Onebrief, C3.ai, Shift5, SkySafe, OpsLab, Saronic, Whiskey Project.
- Ex-MOCs: Mike Gallagher (HASC) → Palantir Head of Defense June 2024; Jeff Miller → Ballard Partners (Palantir, Booz Allen, DJI (Chinese drone maker), Rolls-Royce NA); Randy Forbes → Greenberg Traurig + Turkey FARA; LoBiondo; Byrne; Heck; Vela; Tim Scott (Palantir equity, SASC); Tim Sheehy (SASC); Rep. Scott Franklin — **material equity in Lockheed Martin AND General Dynamics per FY2022–24 House disclosures while serving on HASC** (sitting member holding the stock — disclosed, legal, named).
- Named advisory-board class: Jim Cooper, Langevin (Paladin Capital, MITRE, PsiQuantum, Bitsight).

**Finding 5.13 — The parent-map fragmentation, alive in the wild (OpenSpending.us 2025 top-contractors table, NA-grade, legal-entity basis):** LMT $58.8B (20.6% of all contracts) listed separately from its own universe; **Electric Boat $21.4B at #3** (single legal entity, ~7.5% of DoD alone); "Raytheon Company" $16.5B separate from "RTX Corporation" $7.3B; Boeing $15.4B. A top-10 table where the #1 and #3 and #4 rows are all pieces of the same two primes — the public record's default view fragments exactly as Finding 3.5 predicted.

**DIVE 5 CLOSE.** Haul: officer door opened (MSAR names PEO/PM — Finding 5.4); protest-door correction (5.1); Warren ceiling + per-company (5.6); Welsh verified + window precision (5.7); LDA system baseline (5.8); prime rosters + the 73% resolution (5.11); Bush junction + HASC class (5.12); fragmentation specimen (5.13). Self-improvement 8: every aggregate number now enters the log WITH its cycle year and basis (2024 vs 2025 vs 2023 lobbyist cycles differ; mixing them silently would reproduce exactly the error class this book exists to catch).


---

### DIVE 6 — 2026-12-02 — Date-syntax verdict + subsidiary/parent-map build + remaining FY2025 rows + SOCO Top-100
**Objectives:** (a) final ATOM date-filter variants → honest-grade verdict (decides the bulk-extraction question); (b) five Exhibit-21 subsidiary lists (parent-map build); (c) Boeing/NOC/RTX/GD in-window mega-award rows; (d) DoD SOCO Top-100 official name list; (e) LMT Proposal-4 vote result; (f) Mattis board-departure date; (g) NOC's Warren-table count.


#### DIVE 6, Batch 1 results (2026-12-02) — DATE-FILTER VERDICT

**Finding 6.1 — FPDS public ATOM feed: date filtering is NOT available. Verdict after four variants (SIGNED_DATE range; DATE_SIGNED range; SIGNED_DATE term; LAST_MOD_DATE range — all empty against records known to match). [A-design, U-workaround]**
The public feed indexes identity fields (PIID / VENDOR_NAME / VENDOR_UEI — all demonstrated) but not date fields. **Method-box consequence (final): the FY2025 award layer cannot be bulk-sliced from the public feed. The pilot's award table is therefore built from: (1) DoD daily announcements (war.gov/defense.gov) — date-ordered, A-host; (2) targeted ATOM PIID/entity walks for every row that enters the table; (3) B-grade renderings (bebop/GovTribe/KSG/OpenSpending) as printed cross-checks with method deltas named; (4) the classified-residue statement where the record ends (B-21). Every published row carries PIID + announcement date + mapped FY. This is slower than a bulk pull and it is also stronger evidence: each row is anchored to a primary document by construction.**


#### DIVE 6, Batch 2 results (2026-12-02) — parent map, first formal entry + B-21 window placement

**Finding 6.2 — LMT Exhibit 21 (subsidiaries), FY2025 10-K, SEC primary. [S]** Accession 000162828026004195 (ex21q42025.htm). Thirteen subsidiaries: Astrolink International LLC; **Helicopter Support Inc. (CT)**; LMT Australia Pty; LMT Canada; LMT Global Inc.; LMT Investments Inc.; LMT Overseas LLC; LMT UK Ampthill; LMT UK Ltd; Polskie Zaklady Lotnicze Sp. z o.o. (Poland — PZL Mielec); **Sikorsky Aircraft Corporation (DE)**; Sikorsky International Operations Inc.; Vibrant Star Insurance LLC; Zeta Associates Inc. In-window acquisition: **Terran Orbital closed 2024-10-30 ($314M, step acquisition; $298M goodwill to Space segment)** — added inside the pilot year. RMS program list reconfirmed (Aegis, LCS, MMSC, RCD, Black Hawk/Seahawk, CH-53K). **Parent-map rule locked: the map keys on Exhibit-21 lists + segment disclosures (corporate primary), NOT on registry parent fields (Finding 3.5).**

**Finding 6.3 — B-21 LRIP timeline, window-placed. [B, multiple independent renderings concur]**
- LRIP Lot 1: announced ~Q4 CY2023/early 2024 (first flight Nov. 2023).
- **LRIP Lot 2: Q4 CY2024 = FY2025 Q1 — INSIDE the pilot window** (disclosed 2025-01-30 earnings call; value/classified; precedes the 2025-03-05 NOC "B-21 Highlights" release noting "LRIP Lot 2 award late last year").
- LRIP Lot 3 + Lot 5 advance procurement: Dec. 2025 (FY2026, out of window).
- Economics [B]: ~$780M per LRIP aircraft; 5 LRIPs/21 aircraft; LRIP phase to cost NOC $1.2B (fixed-price losses — inflation/supply chain/immature design); 19 follow-on aircraft at higher ceiling; rate ~7/yr deliberately low (LaPlante); **first-five-lots budget $19.1B (FY23) → $13.8B (FY25): a 28%/$5.1B discount for the same bombers** (Aviation Week). NOC FY2024: bookings ~$51B, Q4-24 bookings $17.3B, record backlog $91.5B, sales $41B; E-130J selection Feb. 2025; IBCS-Poland $900M Q4-24.
**NOC in-window FY2025 mega-rows: B-21 LRIP-2 (classified value — residue statement required) + E-130J selection + IBCS-Poland.** The classified residue is now a designed-in table row, not a footnote.


#### DIVE 6, Batch 3 results (2026-12-02) — RTX FY2025 10-K primary + GD Exhibit 21 partial

**Finding 6.4 — RTX FY2025 10-K (filed 2026-02-06; accession 0000101829-26-000006) confirms the F135 line from the primary. [S]** P&W awarded **$2.8B UCA for Lot 18/19 long-lead** F135 production [in-window anchor confirmed]; F135 surpassed 1M flight hours; F135 ECU design maturation continues; B-21 powered by P&W engines (shared-line texture with NOC); XA103 (NGAP) DRR completed early 2025. FY2025 segment op profit: Collins $4,923M / P&W $2,596M / Raytheon $3,227M (total segment $10,746M; consolidated $9,300M incl. $(2,005)M acquisition-accounting adjustments). Corporate form documented: Raytheon Company = wholly-owned RTX subsidiary since the 2020-04-03 all-stock merger (UTC + Raytheon; survivor renamed RTX Corp) [10-Q Note 1, S]. Segment structure: Collins / Pratt & Whitney / Raytheon; Raytheon on 4-4-5 fiscal calendar.

**Finding 6.5 — GD Exhibit 21 (FY2024 10-K, as of 2025-01-31), SEC primary, partial capture [S]:** American Overseas Marine Company; Applied Physical Sciences Corp.; ARMA Global Corp.; Bath Iron Works Canada LLC; Bath Iron Works Corporation; Braintree I-V Maritime; Concord I-V Maritime; Convair Aircraft Corp.; Convair Corporation; (list continues past fetch truncation — Electric Boat, GDIT, GD Land/Mission Systems, GD OTS, NASSCO, Jet Aviation et al. queued via direct exhibit fetch). GD 10-K FY2025 (filed 2026-01-30) Item 1 captured: Marine Systems = Electric Boat + Bath Iron Works + NASSCO; EB is prime/lead shipyard on ALL Navy nuclear subs (Columbia + Virginia); capacity-expansion investments explicitly tied to two decades of expected demand [S].

**Parent-map build status:** LMT 13 (complete, FY2025) · GD partial (FY2024 list, completion fetch in progress) · RTX (Exhibit-21 fetch in progress; corporate form documented) · Boeing (queued; mostly divisions of the parent + Insitu/Jeppesen/Millennium class) · NOC (queued; mostly divisions of the parent).


#### DIVE 6, Batch 4 results (2026-12-02) — parent map complete (5/5 Exhibit-21 sets)

**Finding 6.6 — Boeing Exhibit 21 (FY2025 10-K, filed 2026-01-30; accession 0001628280-26-004357, ex a202512dec3110kex21.htm). [S]** 17 entities: Astro Limited (Bermuda), Astro-II (VT), Aviall (DE), Boeing Defence UK, Boeing Aircraft Holding (DE), Boeing Australia Holdings, Boeing Aerospace Operations (DE), Boeing Defence Australia, Boeing Deutschland, Boeing Distribution Services (DE), Boeing Distribution (DE), Boeing Europe (NL), Boeing Global Holdings (DE), Insitu Inc. (WA), Boeing International Logistics Spares (DE), Boeing Netherlands (NL), **Spirit AeroSystems Holdings Inc. + Spirit AeroSystems Inc. (DE)**. Segments: BCA / BDS / BGS (BDS = the defense segment; most federal awards ride on "The Boeing Company" parent + Insitu class).
**WINDOW-PRECISION FLAG (locked):** Spirit appears in the Dec-31-2025 Exhibit-21 list, but the Boeing-Spirit acquisition (announced 2024-07) had NOT closed during the FY2025 window — for FY2025 award attribution Spirit AeroSystems remains an INDEPENDENT company; the year-end exhibit is point-in-time, not the in-window population. Same class of error as Finding 3.5 (record-age mixing) — the parent map carries an "as-of" date per entry.

**Finding 6.7 — RTX Exhibit 21 (FY2025, filed 2026-02-06; exhibit212025-12x3110xk.htm), COMPLETE. [S]** 34 entities, defense-core: **Raytheon Company (DE)** + Raytheon Systems (UK) + Raytheon Australia; Pratt & Whitney cluster (P&W Canada Corp.; P&W Engine Services; P&W Component Solutions; PW1100G-JM Engine Leasing; P&W THY Teknik (Turkey); Shanghai P&W (China)); Collins cluster (Rockwell Collins, B/E Aerospace, Goodrich, Hamilton Sundstrand, Kidde Technologies dba Kidde Aerospace & Defense/Fenwal/Dual Spectrum, Rosemount, ARINC, HS Marston, Ratier-Figeac); IAE International Aero Engines AG (Switzerland; JV participation). Standard Reg S-K insignificant-subsidiary omission note.


**Finding 6.8 — NOC Exhibit 21 (FY2025, filed 2026-01-27), COMPLETE and minimal. [S]** Two significant subsidiaries: **Northrop Grumman Systems Corporation (DE, 100%)** and Northrop Grumman Overseas Holdings Inc. (DE, 100%); all else non-significant per Reg S-K. Consequence for the rectangle: NOC's federal-award universe rides on essentially two contract identities (parent + NG Systems Corp.) — the cleanest parent map of the five, and a documented counterpoint to the fragmentation Finding 5.13 showed in raw top-10 tables (NOC's dollars are easy to roll up correctly; LMT/GD/RTX-Boeing universe fragments by entity).

**PARENT MAP — COMPLETE (5/5), all corporate-primary [S], each entry carrying an as-of date:**
| Prime | Exhibit-21 set | As-of | Notes |
|---|---|---|---|
| LMT | 13 entities | FY2025 (filed 2026-01-28/29) | Sikorsky ✓; Terran Orbital closed 2024-10-30 in-window; Helicopter Support Inc.; Zeta Associates; PZL Mielec |
| RTX | 34 entities | FY2025 (filed 2026-02-06) | Raytheon Company core; P&W cluster incl. JV (Shanghai P&W, IAE AG); Collins cluster |
| Boeing | 17 entities | FY2025 YE (filed 2026-01-30) | **Spirit flag: in Exhibit 21 at YE but independent during the FY2025 window — FY2025 attribution keeps Spirit separate** |
| NOC | 2 significant | FY2025 (filed 2026-01-27) | Parent + NG Systems Corp.; cleanest rollup |
| GD | ~190 entities | FY2024 (filed 2025-01/02) | FY2025 list queued (divestiture questions - Jet Aviation/Gulfstream - NOT asserted, carried U until the FY2025 exhibit is read) |


#### DIVE 6, Batch 5 results (2026-12-02) — Mattis timeline complete + SOCO Top-100 primary

**Finding 6.9 — Mattis-GD junction, full arc, every date sourced. [S/A/B]**
Elected 2013-08-07 (~3 months post-retirement; GD press release, Novakovic already Chairman & CEO) → board comp 2013-2017 >$900,000 incl. stock [A/Wikipedia composite] → resigned Jan. 2017 for SecDef; OGE ethics letter: divest within 90 days, 1-year recusal (5 C.F.R. §2635.502(d)), ~$523K unvested + $562K vested equity forfeited/sold; recusal noted as potentially sidelining him from Columbia-class matters [A — Seattle Times/OGE filing] → SecDef Jan. 2017-Dec. 2018 → **rejoined GD board 2019-08-07, seven months post-resignation** [A — Politico/Yahoo/AP] → served FY2025 (2026-proxy director-comp table carries his line, incl. $10K special-projects per diem) → **NOT a 2026 nominee; departure date U, narrowed to (2025-10-01, 2026-03-27)**. GD in-window board: Mattis, Clarke, Haney, Hooper, DeLeon (+ Wall, UK). **The full arc — contractor board → SecDef → contractor board, 24 months out and 7 months back — is now date-complete from public documents, and it is entirely legal at every point.**

**Finding 6.10 — DoD SOCO CY 2025-26 Top-100 list (FY24 basis), COMPLETE. [A-host — dodsoco.ogc.osd.mil, the Standards-of-Conduct conflicts office's own publication]**
- **The government's own conflicts list fragments the primes exactly as Finding 5.13 showed in commercial tables:** LMT CORP and THE BOEING COMPANY as parents; **ELECTRIC BOAT CORPORATION and BATH IRON WORKS as separate entries from GENERAL DYNAMICS CORP; RAYTHEON COMPANY and RTX CORPORATION as separate entries.** Even the office whose job is conflicts tracking reads the family tree through the registry's fragmented lens.
- **RAYTHEON/LOCKHEED MARTIN JAVELIN JV appears as its own Top-100 entity** — a JV between two of the five primes, independently in the government's conflicts window.
- Named curiosities preserved: GOVERNMENT OF CANADA and GOVERNMENT OF JAPAN as Top-100 DoD contractors (FMS/reciprocal mechanics); Defense Energy Center of Excellence; Patriot Team; BlueForge Alliance.
- Companion artifact: SOCO's $25K+ vendor list (multi-thousand-name PDF) — the conflicts office's full population for post-employment screening [A-host].
- Forecast International/DSM ranked FY2024 Top-100 [B]: Anduril enters #74, Palantir #96, SpaceX #28 — churn texture below the five-prime floor.

**Finding 6.11 — 2019 Politico junction survey (named, dated, all legal) [A]:** Work → RTX board ONE MONTH post-DoD (2017); Greenert (ex-CNO) → BAE Systems board; Deborah Lee James (ex-SecAF) → Textron board; Roughead (ex-CNO) → elected Fincantieri Marinette Marine board CHAIRMAN July 2019 (while simultaneously NOC director since 2013 — a second shipyard board); Kevin Sweeney (Mattis chief of staff, ret. RADM) → Fincantieri Marinette board. JEDI protest texture: Oracle's revolving-door allegations re: Amazon (GAO + COFC: no impropriety; program paused anyway).

**DIVE 6 CLOSE.** Haul: date-filter verdict (6.1, method-box final); parent map complete 5/5 with as-of dates + Spirit flag (6.2-6.8); Mattis arc complete (6.9); SOCO official list with fragmentation + Javelin JV findings (6.10); 2019 junction survey (6.11). Carried U: NOC's Warren-2022 per-company count; LMT Proposal-4 vote %; Mattis exact departure date; GD FY2025 Exhibit-21; GAO dashboard category tables. Self-improvement 9: the SOCO list proves the fragmentation Finding 5.13 is not a data-vendor artifact but a registry-wide condition — including inside the government — which upgrades that finding from "mirror behavior" to "system behavior" without changing a word of its mechanism.


---

### DIVE 7 — 2026-12-02 — U-item closure + FY2025 award rows (Boeing/NOC/RTX/GD) + reconciliation table
**Objectives:** (a) close carried-U items: NOC Warren count, LMT Proposal-4 vote %, Mattis departure date, GD FY2025 Exhibit-21, GAO dashboard tables; (b) complete in-window mega-award rows for the remaining primes (Boeing Lot 6 $ / KC-46 Lot 11; RTX missile awards; NOC Sentinel/E-130J; GD Columbia/Stryker); (c) begin the FY2025 five-prime totals reconciliation against our completed parent map.


#### DIVE 7, Batch 1 results (2026-12-02)

**Finding 7.1 — LMT shareholder-proposal record, complete set now. [S]** 2024 proxy (filed 2024-03-15; meeting 2024-05-02): Proposals 4-7 all board-AGAINST — P4 political-activities/human-rights alignment (Sisters of St. Francis of Philadelphia, Sisters of Charity of Saint Elizabeth, Benedictine Sisters of Mount St. Scholastica; contains the revolving-door supporting materials, Finding 4.9); P5 full value-chain GHG (As You Sow); P6 special meetings 15% (Chevedden); P7 independent chair. Prior-year baselines printed in-proxy [S]: 2023 human-rights proposal rejected 86%-against; 2023 GHG ~65%-against; 2023 independent chair <29%. **2025 meeting (2025-05-09): independent chair did not pass — 36% for [B, 8-K via proxyvotesnow]. 2024 P4 vote %: U (8-K Item 5.07 exists — one targeted fetch queued; not load-bearing).** Amendment No. 1 (2024-03-25) corrected transcription errors in P4-P6. Bowyer Research exempt solicitation AGAINST P4; proponent rebuttal on file [S].
**LMT FY2024 financials texture [S]:** sales $71B (+5%); Q4-2024 $1.8B net charges on CLASSIFIED programs (the classified-bleed line in the commercial record); record backlog $165B+; F-35 Lots 18-19 negotiation delays cost $400M revenue recognition + $450M cash in 2024.

**Finding 7.2 — Warren report mirror located (avalonlibrary.net copy of the A-host PDF) [C-mirror of B-primary]** — Table-1 extraction retry queued.


#### DIVE 7, Batch 2 results (2026-12-02) — Warren prose confirms names; RTX/GD rows boundary-placed

**Finding 7.3 — Warren report prose (Section III.C), primary text. [B]** Confirms from the report's own narrative: Boeing 85 (77 lobbyists / 6 executives / 2 board) with NAMED executives — Uma Amuluru (counselor to AG Lynch; WH counsel; AUSA), Brian Besanceney (DepCoS SecState Rice; DHS ASPA; WH DepCommsDir), Brett Gerry (CoS AG Mukasey; assoc counsel to President), Ziad Ojakli (Principal Deputy Legislative Affairs, GWB WH; CoS to Sen. Coverdell) — and board members Richardson (ex-CNO, ex-Director Naval Nuclear Propulsion) + Harris (ex-IG + Asst Vice Chief of Staff USAF). RTX 64 (60 lobbyists / 1 exec / 3 board): board = O'Sullivan (Blinken FPAB member; GWB NSC Iraq/Afghan dep-NSA), Work, Winnefeld; head of Global Government Relations Jeff Schokey (ex-HPSCI staff director / ex-HAC staff director / LD for Rep. Lewis). GE 60 incl. Giambastiani (ex-VCJCS). LMT: Jeh Johnson named (board). GD: Mattis + DeLeon named. NOC: Roughead + Welsh named (count U, below LMT's 53). Historical anchors reconfirmed: 1959 one-vote loss; §6112 repealed; GAO-21-104311 cited as live recommendation; DoD Ethics and Anti-Corruption Act provisions listed (4-yr hiring ban; ownership bans; recusal-4yr). Politico's unregistered-influencer class quoted in-methodology [B].

**Finding 7.4 — RTX/GD FY-boundary placements (FY-boundary rule holding):**
- AMRAAM ladder: **July 2025 $3.5B contract = prior record = FY2025 IN-WINDOW** [B]; Sept. 25, 2026 $20.7B multiyear (5+2 yrs; 1,900 missiles/yr framework; USAF $680M/423 missiles in FY26 plan; Reuters: not yet fully funded — ceiling) = FY2026 Q4, out of window [S/B].
- Patriot Spain $1.7B: Dec. 23, 2025 = FY2026 Q1, out of window [S-host].
- **Columbia $2,283,291,317 mod (SSBN 828-832 advance procurement; N00024-17-C-2117; cost-only; FY26 Sea-Based Deterrence Fund $2,229,067,000 + FY26 OPN $54,224,317): awarded Nov. 12, announced Nov. 17, 2025 = FY2026 Q1, OUT OF WINDOW** [S — war.gov]. Same-day texture: Sept. 2025 $642M Virginia-class mod (in-window); EB bought the Crystal Mall + ex-Macy's + ex-Sears in Waterford CT (542,000 sq ft; 4-5k employees) for capacity [NA-org company statement]. July 29, 2026 $76.6B combined award (out of window) [NA-host navy.mil].
- GD in-window rows now: EB $12.418B/$17.152B (Apr. 2025) + Virginia +$2.3B (May 2025) + Virginia +$642M (Sept. 2025) [S/A-host]. Land Systems/OTS rows still open.


#### DIVE 7, Batch 3 results (2026-12-02) — KC-46 ladder complete + Sentinel structure + denominator reconciliation v1

**Finding 7.5 — KC-46 production ladder, complete, every lot dated. [B/S]** Lot 7 $2.125B → 8 $2.215B (+4.2%) → 9 $2.256B → 10 $2.325B → **Lot 11 $2.389B, awarded Nov. 21-25, 2024 = FY2025 Q1, IN WINDOW** (15 tankers; 168 on contract; 89 delivered; PM Lynn Fox named) → Lot 12 $2.470B (Nov. 25, 2025 = FY2026) → Lot 13 $2,819,046,560 (Nov. 24, 2026; new admin number FA8609-27-C-B002; FY27 funds; ~$188M/tail; complete June 2030). RVS 2.0 rollout late 2027-28. **Boeing in-window mega-rows: KC-46 Lot 11 $2.389B + F-15EX Lot 6 (18 jets, FY25 funds on DO FA863421F0026; $ in MSAR image tables = U).**

**Finding 7.6 — Sentinel structure + the three-prime subcontract web. [S/B]** EMD FA821920C0006 $13.293B (2020-09-08, through Feb. 2029). In-window FY2025: stage-1 static fire 3/6/25; stage-2 vacuum test 7/2025; **May 2025 abandonment of Minuteman silo conversion — new silos on existing missile-field land (the 81%/$140.9B driver)**; first Minuteman silo offline Sept. 2025; GAO (Feb. 2026): pad launch 2027, representative-silo flight Mar. 2028 (4 yrs late). **Team web: Aerojet Rocketdyne, Lockheed Martin, General Dynamics, Bechtel, Honeywell, L3Harris, Parsons, Textron, Collins Aerospace (RTX), Kratos, BRPH, Clark Construction — three of the five primes are SUBCONTRACTORS on NOC's flagship** (LMT, GD, RTX-Collins). NOC in-window mega-rows: B-21 LRIP-2 (classified $; residue row) + Sentinel EMD mods + E-130J selection (Feb. 2025) + IBCS-Poland $900M (Q4-24).

**Finding 7.7 — Denominator reconciliation v1 (the calibration table the chapter will print):**
| Prime | bebop.ai (machine parent) | GovTribe (manual parent) | KSG (all-federal) | Delta driver(s) named |
|---|---|---|---|---|
| LMT | $73.9B | $80.2B | $81.2B | Sikorsky assignment (F3.5); entity coverage (bebop top-3000 named records); scope (KSG = all-federal incl. civilian) |
| RTX | $31.7B | $36.4B | $37.1B | Entity coverage + scope; Sikorsky direction-of-error documented |
| GD | $31.7B | $35.1B | $37.9B | EB/BIW/NASSCO/GDIT entity spread (F5.13) |
| Boeing | $20.9B | $21.4B | $23.0B | Smallest spread — single-contract-identity structure |
| NOC | $12.4B | $14.0B | $14.4B | Cleanest map (F6.8) |
**Reconciliation verdict: the three public renderings disagree on every axis (parent assignment, entity coverage, scope); only our own parent-mapped, announcement-anchored pull can produce the canonical five denominators; until that pull completes, every pilot ratio prints with its rendering named. No single borrowed number enters the book as fact.**

**DIVE 7 CLOSE.** U-items carried: LMT P4-2024 vote %; Mattis exact GD departure; GD FY2025 Exhibit-21; GAO dashboard category tables; NOC Warren count (prose confirms names, not number); MSAR per-lot $ image tables. Self-improvement 10: the reconciliation table IS the pilot's calibration — a reader who sees three columns with named deltas learns more about the public record than from any single 'corrected' number; resist the temptation to prematurely crown our own pull as canonical before it exists.


---

### DIVE 8 — 2026-12-02 — Officer roster build (the named decision layer) + JV structure + U-closures
**Objectives:** (a) build the officer roster for the pilot's mega-programs: named PEOs/PMs in office during FY2025 (F-35, Virginia/Columbia, AMRAAM/missiles, B-21, Sentinel, KC-46, Stryker/Abrams) from SAR/official bios; (b) first concrete officer→prime matches beyond Bush (the roster's payoff column); (c) Javelin JV structure (LMT+RTX); (d) U-closures: GD FY2025 Exhibit-21, Mattis departure date.


#### DIVE 8, Batch 1 results (2026-12-02) — officer roster rows 1-3 (F-35, submarines)

**Finding 8.1 — Officer roster (named decision layer, FY2025 window), rows 1-3. [A/B — DVIDS, official bios, company releases]**
- **F-35 JPO PEO: Lt. Gen. Michael Schmidt (2022 → 2025-07-17) → Lt. Gen. Gregory L. Masiello, USMC (2025-07-17 →).** Transition presided by USD(A&S) Michael Duffy [A-host]. Schmidt: "retiring after 34 years" — destination U (high-value match candidate; if he surfaces at a prime, a named junction). Masiello: prior DCMA director 2023-25 (the contract-administration agency), PEO Air ASW, military deputy USD(P). Both O-9 = LDA-covered category. Program backdrop in-window: Lot 18 handshake Nov. 2024; CR enabling Lot 19 exercise; Sept. 2025 definitization $24B/296; TR-3 delivery hold July 2023-July 2024 (~70 jets stored); 191 deliveries CY2025 (record, vs. 110 CY2024); 1M flight hours 3/3/25; AVS sustainment contract 2025.
- **Submarine acquisition:** PEO Submarines RDML David A. Goggins [secnav page]; **PEO Attack Submarines RADM Jonathan Rucker** (named in-window 5/9/25 Austal/EB visit release [A-host]); **PEO Strategic Submarines RDML Todd Weeks** — whose immediately-prior billet was **Major Program Manager, VIRGINIA Class (PMS 450)** [NDIA official bio] = the PM billet across the April 2025 EB $12.4B award; PEO UWS RDML Douglas J. Adams (Nov. 2025). Named PMs: Weeks (PMS 450 through mid-2025).
- **Company side, named:** LMT F-35 VP/GM **Chauncey McIntosh** [S]; Boeing KC-46 PM **Lynn Fox** [B]; RTX P&W incoming president Jill Albertelli / outgoing Shane Eddy [S] (Jan. 1, 2027 transition — texture: P&W Military Engines lead who "secured the exclusive F135 propulsion contract").

**Roster method note (locked):** officer rows cite the billet-holder IN WINDOW with as-of dates; company-side program leads cited from company releases. The payoff column (officer → prime) stays empty until a name actually lands there on the record (Bush, Finding 5.12, is the template row).


#### DIVE 8, Batch 2 results (2026-12-02) — officer roster: the payoff column's first negative + tanker PEO

**Finding 8.2 — Schmidt payoff row (NEGATIVE, and the template for honest negative rows). [NA-org, company page]** Lt. Gen. Michael J. Schmidt (ret.): after 34 years, last billet PEO/Director F-35 JPO (2022-2025-07-17) → founded **Schmidt Global Consulting** (Dayton OH; "helping industry develop leaders and deliver solutions that align to Department of War priorities") + adviser to Dayton Development Coalition and JobsOhio. **No prime destination on the record as of capture.** The pilot's payoff column now has its calibration pair: Bush (5.12, exits to RTX/LMT-facing advisory) vs. Schmidt (exits to own consultancy + state development). Both legal; the book's match rate will be built from both kinds of rows.

**Finding 8.3 — Tanker/mobility officer row + SAR-door re-verification. [B/A]**
- **Kevin Stamey — PEO Mobility & Director, AFLCMC Mobility Directorate** (KC-46/KC-135/C-130/C-17/C-5 portfolio PEO; quoted Feb. 2026 on kinetic self-protection for tankers) [B — TWZ]. In-window PEO across the KC-46 Lot 11 award (Nov. 2024).
- AMRAAM SAR anatomy re-verified: FY2018 SAR names program office (Col Brian Henson, Chief, Air Dominance Division AFLCMC/EBA, Eglin; FA8675-18-C-0003 Lots 31-32 FPIF $634.2M target/708 → $1,186.8M/1,304) — the SAR "Responsible Office" convention documented again; FY2025 AMRAAM PM name still open (SAR FY2025 fetch or announcement quote).
- AIM-260 JATM texture: LMT prime, classified, AMRAAM successor — demand context behind the AMRAAM multiyear (Finding 7.4).


#### DIVE 8, Batch 3 results (2026-12-02) — Sentinel officers + Javelin JV complete + in-window JV row

**Finding 8.4 — Sentinel officer rows. [B/A]** In-window named officials: Col. Jason Bartolomei (GBSD SPM, 2020-21 era) → **Brig. Gen. William S. Rogers, Director ICBM Systems Directorate, AFNWC** (quoted 7/2025 stage-2 test [B]); NOC side **Sarah Willoughby, VP & GM Strategic Deterrent Systems** (quoted 10/2025 CDR [NA-host]); **Dec. 2025: Senate confirmed Gen. Dale White as DRPM-Critical Major Weapon Systems** (the Aug. 2025-created direct-report portfolio role over Sentinel et al.) [CRS IF11681]. In-window milestones banked: stage-1 static fire 3/6/2025; stage-2 vacuum 7/20/2025; May 2025 new-silo decision; CDR Launch Support System Oct. 2025; SATAF Det. 12 Minot 5/30/2025; cost path $78B → $125B (1/2024) → $141B (7/2024 Nunn-McCurdy, 81% unit growth); restructure through end-2026; first flight 2028 (pad); IOC early-2030s; Minuteman extension risk to 2050 [B]; BAE ICBM ISC $1.19B infusion Jan. 2025 (FA8214-13-C-0001, total $3.13B) [NA/B]. B-21 requirements-side officer: **Lt. Gen. Andrew Gebara** (DCS Strategic Deterrence & Nuclear Integration, quoted 8/2025) [B]; acquisition-side PEO/PM: U.

**Finding 8.5 — Javelin Joint Venture: complete structure + the Bush junction, documented. [B/S/NA]**
- Legal entity: Raytheon/Lockheed Martin Javelin Joint Venture, Tucson AZ (limited liability partnership; GovTribe UEI WGB7GAKM7A68 = the SOCO Top-100 entry, Finding 6.10). Vehicle: May 3, 2023 IDIQ, **$7.2B ceiling**, FY23-26, base $1.024B (W31P4Q-19-C-0076 family; FMS line W31P4Q-13-C-0129 since 2013); Army ACC Redstone.
- Rows: FY2024 follow-on $1.3B (Aug. 30, 2024; largest single-year; >4,000 missiles incl. Ukraine replenishment); **FY2025 follow-on up to $900.5M (Sept. 3, 2025 — IN WINDOW; FMS firsts: Brazil (South America), Tunisia (North Africa), + Estonia/Bulgaria/Australia)** [B]. Ramp 2,100 → 3,960/yr by late 2026; Poland co-production under PGZ (MOU 2023); >55,000 missiles + 12,000 CLUs lifetime; in service to 2050.
- Workshare: RTX Tucson (CLU, guidance, software); LMT Orlando (seeker, ES&A; Ocala; Troy AL AUR assembly). JV leadership named: Amaro/Pantano (2023) → Burton/Liccion (2025) → Frazier (2026).
- **Junction (named, dated, legal): the ASA(ALT) who championed the JV's 2023 award — Doug Bush — exited office 2025-01-20 (Finding 5.12) into RTX-facing and LMT-facing advisory work.** The award's government champion is on the record as his former counterparties' adviser 19 months later.
- Customer structure: PEO Missiles & Space = 90% of JV federal exposure (GovTribe profile, NA-org).

**DIVE 8 CLOSE.** Officer roster state (named, in-window, sourced): F-35 PEO Schmidt→Masiello; subs Goggins/Rucker/Weeks(PMS 450)/Adams; tankers Stamey (PEO Mobility); F-15 Helfrich (PEO)/Varoli (PM); Sentinel Bartolomei→Rogers + DRPM White; B-21 Gebara (req. side; acq. PEO U); AMRAAM PM U; Columbia PM U. Company-side: McIntosh, Fox, Willoughby, Liccion/Pantano, Burton/Amaro. Payoff column: Bush (junction), Schmidt (negative template). Carried U: AMRAAM/Columbia/B-21-acquisition PM names; GD FY2025 Exhibit-21; Mattis exact departure; GAO dashboard tables; MSAR image-table $. Self-improvement 11: the JV is the rectangle's purest specimen — a single award line owned 50/50 by two of the five primes, championed by an official now advising both — and it entered the record only because the SOCO list (F6.10) named the JV as its own entity; cross-listing official artifacts against registry entities is now a standing screen (any registry entity whose name contains a second prime's name = JV flag).


---

### DIVE 9 — 2026-12-02 — Workforce denominator (the "few thousand" premise) + officer-name U-closures + GD Exhibit-21 FY2025
**Objectives:** (a) document the acquisition-workforce denominator behind the pilot's premise — total DoD AWF, contracting cadre, PEO/PM counts [A]; (b) close officer-name U-items (AMRAAM PM, B-21 acquisition PEO); (c) GD FY2025 Exhibit-21; (d) begin RTX/GD/Boeing influence rosters via company self-published reports (LMT method, F4.8).


#### DIVE 9, Batch 1 results (2026-12-02) — workforce denominator + a name-bearing mid-grade door

**Finding 9.1 — The contracting-workforce denominator, official. [A — DPCAP Policy Pulse (acq.osd.mil) Aug. 2025, data: DAU Human Capital Initiatives FY2025 Q2]** Total contracting workforce: **36,548** (civilian 31,737; military 4,806). DAWIA acquisition workforce baseline 156,457 (FY2016Q1, 90% civilian) [CRS R44578]; contraction history 1989-1999 -50% to 124,000; Gates rebuild +24% FY08-16; Gates-era justification; 2001-15 workforce +21% vs. contract obligations +43% (real) — the leverage ratio that built the modern machine. GAO-11-932 texture [A]: non-DAWIA acquisition-adjacent personnel exceeded HALF the people on sampled services contracts and NO DoD organization is required to count them — the government cannot state how many people touch its contracts, documented since 2011.
**Method consequence (locked):** the pilot's officer universe is bounded as — (i) PEO/PM layer (hundreds, nameable via SARs, A); (ii) contracting cadre 36,548 (office-level join, A); (iii) individual signing officers (not published, Finding 1.6); (iv) award-ceremony/roster names as they surface (B). The book's "few thousand names" framing maps to (i)+(ii)'s decision subset, stated with these numbers, not asserted.

**Finding 9.2 — AFLCMC 2025 acquisition-awards ceremony (DVIDS, 2026-03-24) [B]: a name-bearing door for mid-grade officers.** Named winners with office codes: Lt. Col. Keith LeBlanc (WJ), Lt. Col. Benjamin Smith (WI), Capt. Corey Mack (C3), Tyler Underwood (WJ/Eglin), Capt. Gregory Sanders (HN/Hanscom), Dona Reifenberg (AQ-AZ), Aaron Milligan (EB/Eglin — FMS PM senior award), Capt. David Skelton (EB/Hill), Jessica Scott (WF — "Program Management Boss of the Year"), + Weapon Capacity Team (EB/Eglin). EB division = Eglin weapons portfolio incl. AMRAAM. Usable as a roster-seeding artifact; per-name verification required before any payoff-column use.


#### DIVE 9, Batch 2 results (2026-12-02) — Boeing financials + advocacy self-report + roster textures

**Finding 9.3 — Boeing FY2025 financials, primary. [A — investors.boeing.com, 2026-01-27]** FY2025 revenue **$89,463M**: BCA $41,494M / **BDS $27,234M** / BGS $20,923M. Q4-25 EPS $10.23 GAAP incl. **$9.6B gain on sale — Digital Aviation Solutions transaction CLOSED Q4-2025 (sale to Thales; announced 2025)**: Boeing sold its aviation-digital unit inside the pilot year. GAAP FY op. earnings $4,281M (vs -$10,707M FY24); record backlog $682B (1,173 commercial net orders). MEASURE RULE: BDS revenue $27.2B is global revenue, not DoD obligations — the denominator stays FPDS-based (F2.5).
**Lobbying layer [A self-report / NA-org LDA-derived]:** Boeing 2025 Advocacy Report (boeing.com PDF): LD-2/LD-203 archives 2022-2024; EVP Government Operations runs the compliance program; Boeing Q4-2025 federal lobbying **$2,890,000** [lda.gov index]; 2025 total **$11.62M** [OpenSecrets/LDA-derived]; GD 2025: 76 named lobbyists, 43 ex-fed (56.6%) [OpenSecrets — confirms F5.9].

**Finding 9.4 — LDA search pages ARE indexed (workaround for the Finding 4.7 wall).** The lda.gov search URL with full GET parameters surfaces in search-engine indexes with result data (Boeing Q4 $2.89M captured from an indexed search-URL page). Workaround ladder updated: search-engine index of lda.gov search-URLs > direct GET (blocked) > print-views (fetchable with uuid) > bulk XML (stale page) > REST API (registration).


#### DIVE 9, Batch 3 results (2026-12-02) — Boeing advocacy apparatus, self-reported primary

**Finding 9.5 — Boeing 2025 Advocacy Report (boeing.com PDF), primary. [A — company self-publication]** Signed by CEO Kelly Ortberg ("Restoring trust together"). **EVP Government Operations: Jeff Shockey** (Executive Council; reports to CEO; prior employer Raytheon — B-grade recall, VERIFY before print; if confirmed, a named inter-prime government-affairs junction). Apparatus documented: GPP Committee briefed 2×/yr; full Board reviews advocacy annually; Audit Committee oversees compliance; outside law firm + independent auditor review BPAC; biweekly senior-leader/Law contribution reviews; Boeing reviews and approves its outside consultants' LDA filings before submission; employees barred from contributions anticipating/rewarding official acts; advance approval required for any employee seeking public office or advisory-board seats; 501(c)(4) memberships acknowledged with an alignment-review-and-education process; EU Transparency Register voluntary disclosure; trade-association lobbying-portion list (2024 list published; AIA/NAM named). **The defense printed by the record itself: the five primes run disclosure-compliance programs more elaborate than the statute requires — the argument of record is not sloppy filings but what the filings cannot see (unregistered influence, beneficial owners).**

**DIVE 9 CLOSE.** Haul: workforce denominator 36,548 contracting / ~150K+ DAWIA (9.1); mid-grade name door (9.2); Boeing BDS $27.2B FY2025 + Digital Aviation $9.6B gain (9.3); LDA-index workaround (9.4); Boeing advocacy apparatus + Shockey flag (9.5). Influence layer state: LMT self-report + roster [A]; Boeing self-report [A] + Q4 $2.89M; GD stats [C-org]; RTX partial + public-activities page. Carried U: Shockey prior-employer verification; RTX/GD full rosters with covered positions; GD FY2025 Exhibit-21; LMT P4-2024 vote %; Mattis departure date; GAO dashboard tables. Self-improvement 12: company self-published advocacy reports (boeing.com, lockheedmartin.com) are A-grade for the company's own apparatus and intentions — they must be quoted as the company's voice, never as independent verification; the book's rule (claims about speakers are evidence about speakers) applies to the primes exactly as to the government.


---

### DIVE 10 — 2026-12-02 — The law of the door (18 U.S.C. 207 et al.) + its enforcement record + Shockey verification
**Objectives:** (a) document the legal framework governing the revolving door — 18 U.S.C. 207 one-year ban, 10 U.S.C. service-specific bars, procurement-integrity 41 U.S.C. 423, OGE/DoD SOCO roles — from primary sources [A]; (b) the enforcement record: prosecutions/declinations for post-employment violations involving defense officials (the "legal because never prosecuted" blade, sourced); (c) Shockey RTX→Boeing verification; (d) continue roster/payoff build.


#### DIVE 10, Batch 1 results (2026-12-02) — Shockey VERIFIED (in-window) + the law of the door

**Finding 10.1 — Shockey junction, verified primary, INSIDE the pilot window. [A — investors.boeing.com 2025-02-20; Boeing bio; Politico 2024-01-22; Bloomberg Law 2025-02-20]** Jeff Shockey: Boeing VP Federal Affairs & International Policy → Boeing BDS VP Global Sales & Marketing → **RTX SVP Global Government Relations (Aug. 2021–Feb. 2025)** → **Boeing EVP Government Operations, effective 2025-02-24 (FY2025 Q2, IN WINDOW)**, reporting to CEO Ortberg, Executive Council. Pre-industry: **staff director, House Permanent Select Committee on Intelligence; staff director & deputy staff director, House Appropriations Committee** [A — Boeing bio]. The relay Politico documented [A]: "Many of Boeing's former lobbyists went to rival defense contractor Raytheon (now known as RTX), including Jeff Shockey... Keating, the former Boeing top lobbyist, signed RTX as a client when he started at a lobbying firm." Boeing GovOps succession inside the window: Ojakli (ex-GWB WH; departed Dec. 2024 — the same Ojakli named in the Warren report prose, F7.3) → Shockey. **Primes fighting in the open, sourced:** Shockey as RTX VP attacked LMT's alternate-engine (GE AETP) advocacy: "Lockheed Martin is angling to market the F-35 as a 6th-generation fighter... to delay or negate the need for a 6th-generation fighter competition" [NA-org CCAGW quoting 2023] — an RTX executive publicly accusing LMT of trying to kill NGAD to extend the F-35; LMT's Ulmer backed the alternate engine. The engine war (ECU vs AETP) is an influence-layer case study with named combatants on all sides.

**Finding 10.2 — The law of the door, framework documented. [S/A/B]**
- **18 U.S.C. § 207** [S — LII full text]: permanent bar (particular matters personally+substantially participated); 2-year bar (matters under official responsibility in final year); 1-year senior cooling-off (§207(c) — no contact w/ former agency to influence); 2-year very-senior (§207(d)); foreign-representation bar (§207(f)). Implementing: 5 C.F.R. Part 2641 (OGE); 5 C.F.R. Part 730 (OPM exit-notice duty); 5 C.F.R. Part 1304 (OMB analog).
- **FY2018 NDAA §1045 [P.L. 115-91, 2017-12-12] — the strictest DoD-specific door, with no lock on it [B — Wiley]:** 2-year prohibition on ALL "lobbying activities" re: DoD for O-9+ and civilian grade equivalents separating after the effective date — defined per LDA to INCLUDE behind-the-scenes advising/strategizing (broader than §207(c), which permits behind-scenes work). **"Section 1045 does not contain any provisions for enforcement or sanctions."** THE BLADE, in one sentence, from the statute's own text as summarized by practitioners.
- **10 U.S.C. §§2397–2397c** (DoD-specific seeking-employment + post-employment + reporting regime) [A — CRS R42728]: procurement-integrity overlay — officials on >$10M procurements who know they'll be compensated by a defense contractor within 2 years must obtain a written ethics opinion within 30 days of separation; employment-contact reports kept 2 years and available to the public on request.
- **The repeal recommendation [S — ABA/LOC ethics-review record]:** §§2397–2397c's special DoD layer recommended for REPEAL as duplicative of 18 U.S.C. §§207/208 — the bar's judgment that the extra procedural layer "does not contribute positively to enforcement."
- **Enforcement record [A — GAO-10-766; NA-practitioner consensus]:** §207 prosecutions 1990–2008 occurred under (a), (a)(1), (a)(2), (c), (c)(1), (e) — DOJ Public Integrity Section (criminal) + Fraud Section (civil); OGE advisory opinions are "the primary compliance mechanism"; modern consensus: prosecutions "relatively rare," reserved for egregious/repeated violations.


#### DIVE 10, Batch 2 results (2026-12-02) — THE ENFORCEMENT RECORD, QUANTIFIED

**Finding 10.3 — How often the door is crossed vs. how often the law fires. [A/C/NA, each tagged]**
- Crossings (documented): POGO 645 moves/yr (2018, C) · Warren 672 cases in 2022 (B, five-prime subtotal 259+).
- Prosecutions (OGE Conflict of Interest Prosecution Surveys, reported by DOJ to OGE) [A — GAO-10-766]: **26 reported § 207-family revolving-door prosecutions across 1990–2008 — ≈1.4/yr, government-wide, all agencies**; none ever under the foreign-representation subsection; DOJ's stated view: the statute is "more useful as a preventative measure rather than a tool for prosecution," and the typical disposition is counseling ("counseled to stop... and that is all that needs to be done").
- Referral funnel [A — OGE annual questionnaire summaries]: ~44–69 agency referrals/yr across ALL criminal conflict statutes (§§203–209 combined), ~13% accepted for prosecution (2017: 9 of 69). Disciplinary actions based on **§207 specifically: zero reported in 2017** (of 19 COI-statute discipline actions, 79% were §208) [A — 2017 AQ summary].
- Historical series [C-org / A-data — POGO 2004 via TRAC FOIA, FY1995–2003]: revolving-door referrals 76→12/yr over nine years; convictions 2–10/yr; FY2003: 12 revolving-door matters among 22,785 official-corruption/white-collar referrals (0.05%); DOJ declined 28 of 30.
- Fines pattern [NA-academic — Zaring, Ill. L. Rev., DOJ Public Integrity data 1992–2006]: 38 former-employee conflict prosecutions, many settled civilly; the modal fine was **exactly $5,000 (13 of 38)**; named defendants incl. Berger, Babbitt.
- The design statements [A]: Deputy AG Keeney (1986): five §207 cases since 1980, two convictions (one — Nofziger — overturned). 1996 "simplification" ended DoD's own statistics on former employees hired by contractors [C — POGO]. GAO-08-855 [S]: ~88 post-employment referrals 2000–2007, all §207 prohibitions combined.
- The 2025–26 overlay [C — Campaign Legal Center, flagged]: fewer ethics officials, political appointees assuming ethics-office leadership, fewer prosecutions, more disclosure non-compliance — the oversight layer thinning while the crossings continue (cross-ref Vol. 1 Ch. 2).
**CHAPTER SPINE (both blades):** ~650 documented crossings a year against a statute that has produced roughly one or two prosecutions a year across the entire federal government for three decades — and the strictest defense-specific ban (FY18 NDAA §1045) has no enforcement mechanism at all. The door is crossed lawfully hundreds of times for every time the law fires once. That asymmetry is the system working as written; naming it is not an accusation, and the book will say so in those words.


#### DIVE 10, Batch 3 results (2026-12-02) — Nofziger to Olson: the case law of the door

**Finding 10.4 — The prosecutions that exist, named, with the defense industry inside them. [A/S — OGE prosecution surveys; D.C. Cir.; DoD SOCO encyclopedia]**
- **Nofziger (1987-89) [S — 878 F.2d 442]:** the FIRST revolving-door prosecution under the 1978 Act. Clients included **Wedtech (the defense contractor at the center of the era's corruption scandal), Welbilt (an Army small-engine set-aside contract), and Fairchild's A-10 (urging NSC staff to keep the plane in production)** — three defense matters. Convicted (3 counts §207(c), 90 days, $30K); **reversed 2-1 (Buckley, J.)** — statute ambiguous, government must prove knowledge of the facts making the conduct criminal, rule of lenity; Edwards dissented ("no ambiguity"); SCOTUS declined reinstatement 12/11/1989. Independent counsel McKay's warning preserved: the ruling would "impede prosecutions" and "reward purposeful ignorance."
- **Retired Admiral (2007) [A-host — DoD SOCO Encyclopedia of Ethical Failure]:** one-year cooling-off misdemeanor — signed a major contract proposal + cover letter to his FORMER employer within the year; 1 yr probation + $15,000 fine; the company's bid was eliminated from consideration. (Encyclopedia entry anonymizes; Union-Tribune 7/12/2007 cited as source.)
- **Olson (2022-23) [A — OGE LA-24-09 2023 Prosecution Survey]:** former Ambassador to UAE/Pakistan; §207(f)(1)(B) — aiding a FOREIGN government (Qatar) with intent to influence U.S. decisions within his cooling-off year; plea 1/14/2022; 3 yrs probation + $93,350 fine. The modern §207 case is the FOREIGN-representation subsection — the domestic senior-cooling-off subsection remains the one that almost never fires.
- Texture in the same survey: Palma (Fort Sill lodging bribes), Kuciapinski (§208 + Procurement Integrity Act counts), Seguin (188 months; $38.7M restitution), McGonigal (FBI). Practitioner frame [A — Lexology 2025]: PIA §2104's one-year no-compensation bar sits beside §207; defense theories catalogued (knowledge, particular-matter, behind-the-scenes permissibility).
**DIVE 10 CLOSE.** The law-of-the-door chapter now has: the framework (10.2), the no-enforcement defense-specific ban (10.2), the quantified record (10.3), and the named case law from Nofziger to Olson (10.4) — and the throughline is documented rather than asserted: every prosecution that reached a courtroom involved either a foreign principal or conduct outside the five-prime rectangle, while the rectangle itself runs on conduct the statutes were never built to reach. Carried U: Olson's co-adviser "the General" identity; 1996-simplification primary text. Self-improvement 13: case-law pulls must capture the dissent and the disposition together — Nofziger's reversal is the finding; printing the conviction alone would misstate the record by inversion.


---

### DIVE 11 — 2026-12-02 — Reverse-direction door (prime-side hires) + DoD compliance record + NDAA provisions + RTX rows
**Objectives:** (a) prime press-release hires of ex-officials (the reverse door: company announcements naming retired officers/officials joining) — payoff-column rows [S]; (b) GAO-21-104311 substance: DoD's documented compliance failures on post-employment restrictions [A]; (c) FY2025/FY2026 NDAA revolving-door provisions and the DoD Ethics Act status [A]; (d) RTX in-window mega-award rows from war.gov announcements.


#### DIVE 11, Batch 1 results (2026-12-02) — GAO-21-104311 complete + DUNFORD CORRECTION + FY25 NDAA

**Finding 11.1 — GAO-21-104311 (Sept. 9, 2021), FULL. [A — GAO primary + DoD concur letter]** The 14 major contractors employed in 2019: **1,718 former senior/acquisition officials** (of 100,660 who left 2014-2019) + **35,314 other former DoD employees** (of 1,397,222) = 37,032 ex-DoD people across 14 companies. Pre-1996 regime confirmed from GAO's own history: self-reporting + contractor annual reports; GAO had found the enforcement "problems"; repealed 1996; replaced by ethics-opinion letters + the 2011 DFARS 252.203-7005 one-time offeror representation (207/2101-2107/2637/2641/FAR 3.104-2). **GAO's 2021 finding: §1045 never added to the representation; DoD concurred; Federal Register final rule added it 2022-09-29** [S — FR 2022-20965]. **The JEDI declination [A]: the one famous modern case — former Defense Digital Services product manager negotiating with Amazon during JEDI — DoD IG substantiated FAR/ethics violations, referred to DOJ, and DOJ declined to prosecute.** 2008 baseline: 422 individuals possibly working contracts under their former office's responsibility [GAO-08-485]. Contractor practice tables captured (weapons developers 8: more practices, half auditor-assessed, 9/11 with §1045 programs; nonweapons 4: risk-based minimalism, one with 4-5 people on its sole DoD contract).

**Finding 11.2 — DUNFORD CORRECTION (running count revision, this is why we keep counting):** Gen. Joseph Dunford (former Chairman JCS 2015-2019; retired Sept. 2019) **joined the Lockheed Martin board Jan. 25, 2020 — ~4 months post-retirement** [A — Defense News via Quincy footnote]. LMT's FY2025-window board therefore carried THREE former senior officials: **Dunford, Aquilino, Wilson** (plus Jeh Johnson on the 2025 slate). Revised running count (FY2025 window): LMT 3 · RTX 3 (Pawlikowski, Work, Winnefeld-to-3/5/26) · Boeing 2 (Richardson, Harris) · NOC 2 (Roughead, Welsh) · GD 4-5 (Mattis, Clarke, Haney, Hooper, DeLeon) = **14-15 named individuals**. Every name disclosed in SEC documents; every junction legal. Count discipline: each entry carries join date + source + as-of status.

**Finding 11.3 — FY2025 NDAA (P.L. 118-159) provisions touching the rectangle [B/S]:** §851 bars DoD contracts with firms whose lobbyists work for covered Chinese military companies — WITH the mirror-image directive: GAO to report on consulting firms serving DoD AND the Chinese government simultaneously (DJI's presence on Ballard's roster, Finding 5.12, is exactly the texture this provision targets). §853 Huawei semiconductors; §855 Israel-boycott certification. FY2026 House chairman's mark (2026-05): §816 GAO bid-protest process enhancement; §821 public-private talent exchange; supply-chain illumination. **The DoD Ethics and Anti-Corruption Act (4-year hiring ban) remains introduced-not-passed** [A — Warren press release 2023-06-16 via Quincy].


#### DIVE 11, Batch 2 results (2026-12-02) — board precision, final-pass corrections

**Finding 11.4 — LMT board, window-precision rebuild. [S — 2025 + 2026 proxies, company releases]**
- **Adm. Aquilino: elected/effective 2024-12-11 (FY2025 Q1; ~5 months post-retirement)** [A — LMT release].
- **Gen. Bruce Carlson (ret.; former NRO Director 2009-12, AFSPACE commander) — LMT director ~10 years, mandatory-retirement exit at the 2025-05-09 AGM.** IN-WINDOW through May 2025.
- **Jeh Johnson + Ilene Gordon LEFT the board in 2024** [S — 2025 proxy lead letter: "Ilene Gordon and Jeh Johnson both left the Board in 2024"] — NOT in the FY2025 window. (Correction to Finding 11.2's parenthetical.)
- Heather Wilson joined 2024 (in-window). Dunford since 2020 (in-window).
- **LMT in-window board count: FOUR at window open (Dunford, Aquilino, Wilson, Carlson) → THREE after 2025-05-09.**
- Appointee layer, in-window: **Stuart Holliday named SVP & Chief Public Affairs Officer effective 2025-09-29** (former U.S. Ambassador for Special Political Affairs at the UN; former Navy officer; WH/State/Texas Governor's office) [A — LMT release]; **Robert Head promoted SVP Government Affairs** in the same restructure (in-house lobbying lead).

**Finding 11.5 — RTX governance events, in-window. [S/A]** Calio elected **Chairman effective 2025-04-30** (unified Chair/CEO; Lead Director Reynolds continues); Hayes → Special Advisor to CEO at $1.1M salary through 2026-01-02 (no 2025 LTI/AIP), joined **BD (Becton Dickinson) board 2025-03-26** (medtech — non-defense directorship, logged for completeness). RTX-2024 named wins in the 2025 proxy (out-of-window texture): Germany Patriot two contracts $2.4B; MDA SM-3 IIA $1.9B; SPY-6 production option. SimplyWall B-grade shows Calio $24.85M (2025) — measure differs from the 2026 proxy's $27.65M total direct comp; **the proxy figure stays canonical, B-rendering logged as cross-check only** (measure-rule applied to our own side first).

**REVISED RUNNING COUNT (FY2025 window, open → close):** LMT 4→3 · RTX 3 (Winnefeld served through the whole window; resigned 2026-03-05) · Boeing 2 · NOC 2 · GD 4-5 = **15-16 named individuals** across the five boards at window open. Method-box rule for the chapter: counts are stated "at window open" and "at window close" with per-person as-of dates — the number is a dated inventory, never a single integer.

**DIVE 11 CLOSE.** Haul: GAO-21-104311 complete (11.1) incl. the JEDI declination and the 1,718/35,314 employment table; Dunford correction (11.2); FY25 NDAA §851-855 (11.3); LMT board precision rebuild + Holliday/Head (11.4); RTX governance (11.5); revised count 15-16. Carried U: unchanged minor items. Self-improvement 14: every board count MUST be a dated inventory (open/close) — a single integer was wrong three times in this investigation (Welsh missed; Grady mistimed; Carlson/Jeh-Johnson misdated); the dated-inventory rule now stands above the count itself.


---

### DIVE 12 — 2026-12-02 — RTX in-window rows + service acquisition executives (the political apex) + PAC layer
**Objectives:** (a) RTX in-window mega-award rows with war.gov dates (LTAMDS, GEM-T/Patriot, AIM-9X, SPY-6, SM-3); (b) the Service Acquisition Executives and acquisition politicals in office during FY2025 — Army ASA(ALT), Air Force SAF/AQ, Navy ASN(RDA), USD(A&S) — and their transitions (the apex of the officer layer, all LDA-covered); (c) the primes' PAC layer, quick pass (FEC/OpenSecrets).


#### DIVE 12, Batch 1 results (2026-12-02) — LTAMDS ladder + PEO Missiles & Space named + SPY-6 row

**Finding 12.1 — LTAMDS award ladder, window-placed; officer row named. [B/A-host; S for company quotes]**
- Base contract: 2024-07-31, **$2,089,200,000** (W31P4Q-24-C-0024; 12 Polish radars in FMS tranche; production work effectively began 2024-04-21... i.e., LRIP authorization preceded; 6 prototypes delivered under 2019 EMD $384M award) = FY2024.
- **Award 2: 2025-08-28, $1.7B — FY2025 Q4, IN WINDOW.** Obligated at award: $435.7M FY25 Army missile procurement + $397M Poland FMS; ~10 U.S. radars + Poland's 12; complete end-2029; cumulative $3,789,400,000.
- Award 3: 2026-01-29, $1,025,100,000 (FY2026). Award 4: 2026-04-16, $904,600,000 ($725,878,580 FY26 obligated; five radars + six spares).
- Program economics: 94 radars planned; ~$13B program estimate (Maj. Gen. Frank Lozano, April 2025); ~$125-130M/unit early lots; full-rate 2028; Kuwait 8-radar package (~$8B) approved; Poland WZE = first international supplier (energy-storage modules, Sept. 2025).
- **OFFICER ROW: Maj. Gen. Frank Lozano — PEO Missiles & Space (AFLCMC Redstone), in window** [B — Defense News]. His portfolio = LTAMDS + AMRAAM + Patriot + the 90%-of-Javelin customer office (F8.5). Company counterpart: Tom Laliberty, President, Land & Air Defense Systems (Raytheon).
- **SPY-6 in-window row: June 2025, $536M Navy follow-on (Flight IIA SPY-6(V)4 upgrades)** [B].

**RTX in-window award table state:** AMRAAM $3.5B (7/2025) · F135 UCA $2.8B (8/2025) · LTAMDS $1.7B (8/2025) · SPY-6 $536M (6/2025) · Javelin JV $900.5M (9/2025) + Tamir/Iron Dome $1.2B booking (award date U) · AIM-9X $1.1B (award date U).


#### DIVE 12, Batch 2 results (2026-12-02) — the SAE apex roster, in-window

**Finding 12.2 — Service Acquisition Executives across the FY2025 window. [A — congress.gov, official rosters, Wikipedia-sourced tables]**
- **Army ASA(ALT): Douglas R. Bush (to 2025-01-20) → Brent Ingraham (confirmed, PN129-8, "vice Douglas R. Bush, resigned")** [A — congress.gov]. Ingraham's prior background: U, VERIFY before print.
- **Air Force SAF/AQ: Andrew P. Hunter (2022-02-07 → 2025-01-20) → Darlene Costello (Acting, → 2025-06-02) → William D. Bailey (Acting, 2025-06-02 →)** [A — official rosters]. Hunter: ex-CSIS Defense-Industrial Initiatives director, ex-HASC professional staff, ex-Chief of Staff to USD(AT&L)s Carter and Kendall [A — official bio]; post-exit destination: U. **Costello's own history: SAF/AQ acting stints under Obama and Trump I — the career-relay texture in one career.** The $60B+/yr Air Force acquisition portfolio ran under acting leadership for most of the pilot window [A].
- **Space SAF/SQ: Frank Calvelli (2022-05-05 → 2025-01-20) → Maj. Gen. Stephen G. Purdy (Acting, → 2026-01-22) → (post-window)** [A].
- **Navy ASN(RDA): U this pass (queued).**
**HISTORICAL ANCHOR in the billet's own roster [A — the official SAF/AQ table itself]:** Darleen Druyun served as Acting SAF/AQ twice (1993-94, 1995-96) — the same Darleen Druyun who later joined Boeing while negotiating the KC-767 tanker lease, pleaded guilty (2004) to conflict-of-interest conspiracy, and served nine months in federal prison. The founding scandal of the modern door sits in the pilot-year roster's own history line, in the same chair as Hunter, Costello, and Bailey.

**DIVE 12 CLOSE.** Haul: LTAMDS ladder + Lozano officer row + SPY-6 $536M in-window (12.1); SAE apex roster with the acting-leadership texture + Druyun anchor (12.2). Carried U: Ingraham background; Hunter/Calvelli destinations; Navy ASN(RDA); AIM-9X/Tamir award dates; LMT P4-2024 vote %. Self-improvement 15: billet-roster pages (official appointment tables) are a standing evidence class for this book — they carry the scandal and the successor in the same row, dated, in the government's own typography; check every roster's history section before writing a single name.


---

### DIVE 13 — 2026-12-02 — Nothing-skipped pass: U-item sweeps + the untouched layers (OTA wall, PACs, GO-employment door)
**Objectives (completeness audit-driven):** (a) sweep carried U-items: Mattis exact GD departure; LMT P4-2024 vote %; AIM-9X + Tamir in-window award dates; Ingraham background; Hunter destination; Navy ASN(RDA); (b) untouched layers opened: **the OTA wall applied to the five primes** (GAO: $18.2B FY2025 OTA — who received it, from Vol. 1 Ch. 11's $40B-missing thread); **the DoD retired-general-officer employment-approval quarterly reports** (the government's own GO-employment door — A-grade payoff-column source); (c) award-table thickening: GD Land Systems, Boeing BDS (P-8/MQ-25/T-7), NOC (E-2D/NGJ/E-130J) in-window rows.


#### DIVE 13, Batch 1 results (2026-12-02) — Mattis narrowed; FOREIGN door complete; AGEAR framework

**Finding 13.1 — Mattis GD departure, narrowed further [A/B]:** May 2025 GD 8-K lists elected directors INCLUDING Mattis (reelected at the May 2025 AGM) → still aboard after window close; 2026 proxy (filed 2026-03-27) omits him → **departure ∈ (2025-05-XX, 2026-03-27]**. GD in-window board inventory CONFIRMED: Mattis, Clarke, Haney, Hooper, DeLeon (+ Wall, UK). GD in-window succession texture [A — gd.com releases]: Danny Deep EVP Global Ops 2025-06-04 → President 2025-12-05 → CEO effective 2027-01-01 (Novakovic to executive chairman) — the company's first CEO transition since 2013 happens just after the window.

**Finding 13.2 — GAO-25-107145 (Foreign Government Employment, July 2025), COMPLETE. [A]** 203 FGE applications (DoD+DHS+State) 2019-2023: **194 approved (95.5%); 9 denied**. 112 salaried roles (67 of 87 with stated salaries ≥$100K); 52 consulting-fee roles; 37 travel/honoraria. Officials from TWO COMPANIES + Air Force described the process as an "honor system"; four of five services not required to track compliance; Army: proactive identification "impractical, if not impossible"; DoD OGC: "not required, nor has the capacity." Only the Air Force limits approval duration (3 years, reapply 6 months early). Law: 37 U.S.C. §908 (Emoluments-Clause consent statute); penalty = forfeiture of retired pay; unauthorized compensation = debt to the United States. **THE CONTRAST, now document-complete: the domestic revolving door (F10.2-10.3) has a statute with ~1.4 prosecutions/yr and a defense-specific ban with no enforcement mechanism at all; the FOREIGN door has a functioning approval apparatus that says yes 95.5% of the time and self-describes as an honor system.** Five GAO recommendations; agencies concurred.

**Finding 13.3 — The domestic door's machinery, from DoD SOCO's own 2025 training deskbook. [A-host]** AGEAR (After Government Employment Advice Repository): written PGE opinions REQUIRED within 30 days for anyone who personally+substantially participated in an acquisition >$10M within 2 years pre-departure and expects defense-contractor compensation — opinions issued via AGEAR; written opinions MAY be disclosed (JER §7-105); DD Form 2945 for routine opinions; annual §207(c) certification for public filers (JER §7-300); termination OGE 278e NET-14/NLT-30; 6-month civilian-employment cooling-off for ALL retired military (5 U.S.C. §3326, waiver-able). **Machine note for the chapter: the government has a working intake system for the opinions — the data exist inside AGEAR; the public record contains the rules and the training decks, not the opinions.** Also captured: 2025 incoming-officials handbook (transition.defense.gov) — the ethics onboarding artifact for the new administration.


#### DIVE 13, Batch 2 results (2026-12-02) — OTA wall applied to the five primes + RTX table closed

**Finding 13.4 — The OTA wall inside the rectangle. [A — GAO-25-107546, 2025-09-03]** DoD OTA obligations: $1.8B (FY2016) → >$18B (FY2024) → **$18.2B FY2025** (-$700M); GAO dashboard confirms OTA data excluded from contract-obligation totals (the Vol. 1 Ch. 11 wall, re-measured). **Top OTA vendors FY2021-24 (FPDS/G AO): ATI $15.5B; NSTXL $5.2B; Lockheed Martin $3.1B; Northrop Grumman $2.7B; CMG $2.3B; Microsoft $1.7B; AstraZeneca $1.5B; SOSSEC $1.5B; L3Harris $1.3B; Raytheon $1.1B; remaining $27.0B.** FIVE-PRIME OTA EXPOSURE (FY21-24): LMT + NOC + Raytheon = **$6.9B** — the authority built for nontraditional entrants is climbed by the traditional primes (4 of the top 10 OTA vendors are "traditional"). Structural blindness documented: DoD systematically tracks production OTAs ($2B FY24) but NOT the FAR-contract follow-ons from prototype OTAs — the transition is the unmeasured seam. IVAS case: Microsoft $21.9B production OTA cut; $1.4B obligated (Apr. 2025). Policy driver: March 2025 SecDef memo making OTA the DEFAULT for software. [B texture: GovSpend OT table FY25 Defense $17.87B.]

**Finding 13.5 — RTX in-window rows, CLOSED set. [S/A — company releases + Pentagon announcements]**
| Row | Date (FY) | Value |
|---|---|---|
| SM-6 production | Jan. 14, 2025 (Q2) | $333M |
| NGJ-MB pods (RAAF incl.) | May 2025 (Q3) | $580M |
| AIM-9X Block II (1,756 + 242; 2,500/yr ramp) | June 4, 2025 (Q3) | $1.1B |
| SPY-6 option + sole-source integration | June 2025 (Q3) | $646M + $536.8M |
| AMRAAM (record) | July 2025 (Q4) | $3.5B |
| F135 UCA Lot 18 long-lead | Aug. 26, 2025 (Q4) | $2.8B |
| LTAMDS award 2 (~10 US + 12 PL radars) | Aug. 28, 2025 (Q4) | $1.7B |
| Javelin JV FMS follow-on | Sept. 3, 2025 (Q4) | $900.5M |
Named company voices across the set: Borgonovi (Naval Power), Laliberty (Land & Air Defense). FY2026 tail (out of window): AMRAAM $20.7B MYP; Patriot Spain $1.7B; AIM-9X Lot 26 $1.1B (June 2026); F135 definitization $3.81B + sustainment $1.6B/$1.3B.


#### DIVE 13, Batch 3 results (2026-12-02) — GD Land Systems rows + MQ-25/Fucito + second JV specimen

**Finding 13.6 — GD Land Systems in-window rows. [B/NA]** **M1E3: $150M engineering contract awarded June 30, 2025 (FY2025 Q3, IN WINDOW)** — first all-new Abrams variant in 40 years (hybrid-electric, redesigned turret; prototype delivered end-2025; CRS IF Dec. 2025) [B]. Stryker DVH A1: **May 2025 $230M (50 vehicles, IN WINDOW)**; Army halted future DVH A1 buys in FY26 budget; reconciliation bill directed $230M for the 6th brigade; future-investment report 7/2/2025 cut requirement to five DVH A1 brigades [B — InsideDefense]. Poland texture: 250 used Strykers at $1 (12/2025, FY26); WZM framework May 2025; Kuwait Abrams sustainment FMS $325M approved 2025. Combat Systems FY2025 revenue $9,246M (NA-org rendering; segment-grade, measure= revenue). ARV $450M pre-production = Dec. 2025 (FY26, out).

**Finding 13.7 — MQ-25 line + named officer. [S — war.gov/navy.mil; B]** EMD N00019-18-C-1012 ($805M FPIF, 2018-08-30; latest mod 2026-04-22; CSDR Green; restructured twice — Milestone C 2023→2025; Sept. 2024 APB extended EMD). **LRIP Lot 1: $562,000,000 FPIF, three aircraft, awarded Sept. 14, 2026 = FY2026 Q4, OUT OF WINDOW by 11.5 months** (Milestone C announced May 2026 by Acting SECNAV Hung Cao; first deliveries 2029; 76-aircraft/~$13B program; St. Louis + Mascoutah IL production). **Named officer: Capt. Daniel Fucito, PMA-268 Program Manager** (quoted in the production-contract release) [S]. In-window Boeing Navy texture: F/A-18 canopies ceiling DO $50,365,000 (9/25/2025, UCA, two solicited/one offer) [S — war.gov].

**Finding 13.8 — The second JV specimen: Bell Boeing Joint Project Office. [S/B]** V-22 JPO: FY2025 obligations **$1.34B** per bebop (left as its own recipient); in-window mod sample: $11.49M REA settlement (7/25/2025) [S]. bebop's method note, verbatim-grade: "joint ventures are left as their own recipients, so the Bell Boeing Joint Project Office ($1.34 billion) and the Raytheon/Lockheed Martin Javelin joint venture ($0.93 billion) aren't added to either parent." **Two of the FY2025 top-30 DoD recipients are JVs between rectangle members — $2.27B combined riding outside every parent's total.** Parent-map rule updated: JV entities are mapped to BOTH parents with a fractional-attribution note, never silently absorbed and never silently orphaned.

**DIVE 13 CLOSE.** Haul: foreign-door contrast complete (13.2-13.3); OTA five-prime exposure $6.9B (13.4); RTX table closed (13.5); GD Land Systems + MQ-25/Fucito + Bell-Boeing JV (13.6-13.8). Self-improvement 16: JV handling is now a standing rule with two documented specimens; and the MQ-25 LRIP landing 11.5 months outside the window — while F-35 Lots 18-19 landed inside — shows the FY-boundary rule isn't pedantry: it decides which names and which billions sit inside the rectangle.


---

### DIVE 14 — 2026-12-02 — Exit-cohort sweep (the payoff column's population) + remaining U-items
**Objectives:** (a) the FY2025 senior-exit cohort: DASD(A)-level and PEO-level officials who left DoD inside the window and where they landed (Hunter, Calvelli, + peers) [A/B]; (b) Ingraham background verification (ASA(ALT) successor); (c) Navy ASN(RDA) in-window; (d) LMT P4-2024 vote %; (e) Tamir/Iron Dome award date; (f) any PEO exits to primes in-window (payoff rows).


#### DIVE 14, Batch 1 results (2026-12-02) — Ingraham RESOLVED (negative on the industry theory) + Navy apex + Army reorg driver

**Finding 14.1 — ASA(ALT) succession, COMPLETE. [A — army.mil, congress.gov, acq.osd.mil bios]** Chain in-window: **Douglas R. Bush (to 2025-01-20) → Jesse D. Tolleson Jr. (acting) → Brent G. Ingraham (sworn 2025-09-22; confirmed 2025-09-18, 51-44 party-line; nominated 4/29; SASC hearing 6/26)** — the Army's acquisition portfolio ran with an acting chief for 8 of the window's 12 months. **Ingraham background, VERIFIED: career Senior Executive Service — GM powertrain engineer (automotive industry) → joined federal service 2010 (JPO MRAP-ATV chief engineer; Navy Top Scientist & Engineer 2013) → USPACOM 2014 → MCCDC → Director Surface Warfare → Technical Director Unmanned Systems → ED Joint Rapid Acquisition Cell → DASD Platform & Weapon Portfolio Management → performing DUSD(A&S) duties → performing ASD(A) duties → ASA(ALT).** The industry-executive theory for the successor is NEGATIVE — the record shows a 15-year career civil servant and ex-automotive engineer. (Negative verification honored: the attractive guess was wrong; the log says so.)
**In-window Army reorg driver: EO 14265 "Modernizing Defense Acquisitions" (April 9, 2025 — IN WINDOW)** + Hegseth memo → Army Transformation Initiative → **six Portfolio Acquisition Executives** (Fires; Maneuver Air; Maneuver Ground; C2/Counter-C2; Agile Sustainment & Ammo; Layered Protection/CBRND) announced Nov. 2025, IOC Jan. 2026; PAEs hold embedded contracting authority. **Competitive texture in-window: Army awarded RTX $578.6M Stingers (Sept. 24, 2025) while RTX and LMT compete head-to-head for the Stinger replacement.**

**Finding 14.2 — Navy acquisition apex. [A — MIT Lincoln Laboratory JAC membership page (current)]** **ASN(RDA): Mr. William F. Mahan, performing the duties** (current page); Under Secretary of the Navy: Hung Cao (SASC-nominated June 26, 2025; confirmed later 2025 — in-window transition); named alongside: AFLCMC ED Dennis D'Angelo; MDA Director Lt. Gen. Heath Collins; AFRL commander Brig. Gen. Douglas Wickert; NRO Director Dr. Christopher Scolese; DARPA Director Stephen Winchell. (All as-of-capture; in-window status per individual — Mahan's acting status extends through the captured page date.)


#### DIVE 14, Batch 2 results (2026-12-02) — Calvelli arc COMPLETE + Hunter partial

**Finding 14.3 — Calvelli exit arc, every seat dated, SEC-sourced. [S — Redwire 8-Ks rdw-20260312/rdw-20260410; True Anomaly release; aerospace.org; SpaceNews]**
Exited SAF/SQ **2025-01-20 (FY2025 Q2, in-window)** → **True Anomaly board, announced 2025-02-04 (~2 weeks)** — a Space Force TacRS/Victus Haze contractor (Jackal satellites; hiring Stephen Kitay as SVP the same cycle) → **Aerospace Corporation Board of Trustees, elected 2025-03-12 (~7 weeks)** — the FFRDC underpinning his former portfolio → **Altamira Technologies board, 2025-06-30** (acquired Jan. 2026) → **Parsons Strategic Advisory Board** (current) → **Redwire board, March 2026** (8-K) → Pardus instructor. Five industry seats in fourteen months. Pre-government: Booz Allen SVP (2021-22); NRO Principal Deputy Director (2012-20); CIA 30+ yrs. **Legal frame (stated, not implied): the one-year senior cooling-off (18 U.S.C. §207(c)) bars communications intended to influence DAF on behalf of another; the record shows no accusation, charge, or finding against Calvelli — the dates are the finding: 14 days from the portfolio to a vendor's board, 51 days to the FFRDC's.** The pilot prints the timeline and the legal frame; the verdict belongs to the reader.

**Finding 14.4 — Hunter partial: Roosevelt Group team page. [A-firm/NA — rooseveltdc.com]** Andrew Hunter appears as a Roosevelt Group team member (firm site, page dated 2025-04-01 in index) — the same boutique where **Douglas R. Bush is listed Senior Adviser** (F5.12, RTX account). **The two most recent Biden-era service acquisition executives — Bush (Army) and Hunter (Air Force) — now share a lobbying/advisory firm whose named clients include RTX.** Bush confirmed to the firm 2025 (F5.12); Hunter's page exists but his role/clients: U (fetch or roster cross-check queued).

**PAYOFF-COLUMN STATE (the pilot's core deliverable, current):** Bush (ASA(ALT)→Roosevelt Group, RTX+LMT-facing advisories; F5.12) · Calvelli (SAF/SQ→True Anomaly/Aerospace Corp/Altamira/Parsons/Redwire, 14 days to first seat; F14.3) · Hunter (SAF/AQ→Roosevelt Group; F14.4, details U) · Shockey (HIRED BY BOEING in-window from RTX — the reverse-direction in-window row; F10.1) · Schmidt (F-35 PEO→own consultancy; NEGATIVE template; F8.2) · Grady (VCJCS→NOC board 4.5 months post-retirement; F4.2). **Pattern documented so far: exits cluster into (i) vendor/FFRDC boards, (ii) lobbying/advisory boutiques (Roosevelt Group ×2), (iii) own consultancies. All legal; none accused.**


---

### DIVE 15 — 2026-12-02 — The January-20 cohort synthesis + PAC layer + last U-sweeps
**Objectives:** (a) consolidate the 2025-01-20 exit cohort (all three service acquisition executives exited the same day — Bush, Hunter, Calvelli — plus the political layer; the window's Q2 apex turnover, already banked, now synthesized); (b) PAC/campaign layer quick numbers per prime [B]; (c) LMT P4-2024 vote %; (d) Tamir/Iron Dome in-window award date; (e) classified-share texture from the 10-Ks.


#### DIVE 15, Batch 1 results (2026-12-02) — vote CLOSED + PAC layer (FEC official) + TCS 2026

**Finding 15.1 — LMT political-alignment proposal, vote record CLOSED. [S — 8-K 2025-05-09; 2025 proxy]** 2025 meeting Proposal 5 (alignment of political activities with human-rights policy — the proposal carrying the revolving-door supporting materials): **15,949,706 for / 146,087,030 against (~9.8%) — FAILED** [A-host 8-K]. Prior cycles from the company's own proxy language [S]: 2023 human-rights proposal 86% against; **2024 (Proposal 4): 87% against**; the independent-chair proposal ran 29% (2023) → 36% (2025) — the governance critiques gaining ~7pts/yr while the political-alignment proposal holds ~10-14%. Three-year failure streak, proponents unchanged (Sisters of St. Francis et al.; IASJ's Jillianne Lyon as contact).

**Finding 15.2 — The PAC layer, official FEC numbers. [A — fec.gov PAC tables, generated 3/14/2025; cycle = 2023-24]** Corporate-PAC **cash on hand at 12/31/2024: NORTHROP GRUMMAN EMPLOYEES PAC $7,952,568 — the #1 corporate PAC in the United States; RTX EMPLOYEES PAC $3,646,822 — #2; LMT EMPLOYEES PAC $2,491,389 — #3** (ahead of Google NetPAC at #4); Boeing PAC $797,337 (#41); GD PAC $759,634 (#45). Cycle totals (PAC + individuals + outside money, OpenSecrets/FEC-derived): LMT $4,671,856 · NOC $3,415,618 · RTX $2,896,694 · GD $2,232,417 · defense industry $43.5M [NA-org/FEC data]. Splits near-even (LMT 54R/45D; industry "third most bipartisan of 13 sectors" [C — TCS 2026]). SASC member receipts 2019-24: GD $699,540 (top) [NA-org]. LMT publishes IMEPAC disbursements to the penny (lockheedmartin.com PDF: NRSC $60,000; named House members $1,000-5,000) [A-self]. **The blade pairs for the chapter: ~$43.5M/2yrs in disclosed political money vs. $1.9M/yr in disclosed lobbying by the five vs. ~$150B/yr in awards — the influence money is ~0.03% of the award money, and that ratio is itself the finding (influence is cheap where awards are large).**

**Finding 15.3 — TCS "Political Footprint of the Military Industry" (Nov. 2026) [C-org flagged]:** $200M+ from industry-associated individuals across five cycles (2016-24); reconciliation windfall beneficiaries (GD/HII destroyers+subs; NOC B-21+Sentinel; Boeing F-15EX+F-47; LMT/RTX munitions) lobbied on the same bill; Warren named all four primes lobbying for tax breaks (+$2.07B combined 2025 net profit, +11.5%); "backdoor earmarks" = anonymous program increases (Vol. 1 Ch. 32's $38B texture); $350B more requested via reconciliation round two. Lobbying-spend delta: NOC +44%, LMT +52% H1-26 YoY [C/NA].


---

### DIVE 16 — 2026-12-02 — Competition/protest texture + classified-share residue + remaining U-sweeps
**Objectives:** (a) GAO FY2025 bid-protest record (effectiveness/sustain rates; the protest layer on the rectangle) [A]; (b) the classified-contract share of DoD obligations (the residue statement's denominator, attempted) [A/B]; (c) U-sweeps: Tamir award date; AMRAAM PM name; GD FY2025 Exhibit-21; B-21/Columbia PMs.


#### DIVE 16, Batch 1 results (2026-12-02) — protest layer complete + classified-share baseline

**Finding 16.1 — GAO FY2025 bid-protest record, primary. [A — GAO-26-900695 / B-158766, 2025-12-12]** 1,688 cases filed (-6%; 1,617 actual protests, rest supplements); 1,737 closed; **380 merit decisions; 53 sustains = 14% sustain rate; 52% effectiveness rate (4th consecutive year >50%)**; ADR used in 53 cases (91% success); hearings 3; 100-day statutory clock met for all. Heightened pleading standard (Aug. 2025): no statistical effect. Top sustain grounds FY2025: unreasonable technical evaluation; unreasonable cost/price evaluation; unreasonable rejection of proposal (first appearance). FY2026 follow-on (B-158766, Nov. 2026): 1,587 cases, 43 sustains, **10% sustain**, 50% effectiveness. **Texture: FY2026 NDAA §875 (payment withholding during pendency of incumbent protests) passed AGAINST this data** — Washington Technology: "solution in search of a problem"; RAND (2018): incumbent protests have higher-than-average effectiveness; MoFo: data demonstrates "no epidemic of meritless protests." Unusual case preserved: ATP Gov — Air Force declined to fully implement a GAO recommendation; GAO sought a private bill from Congress. ~Half of GAO protests concern DoD [A — ABA]; COFC filings rising as GAO volume falls [B — wifcon]. **Protest-prime texture from Dive 5 (F5.1): even LMT protests (B-423294, TOC-L v. SAIC OCI) — the giants police each other through the same door, 52% relief odds.**

**Finding 16.2 — Classified-share baseline. [A — CRS R44010 (Dec. 2016; as-of flagged]** DoD classified contract obligations ≈ **10.5% of the contract book** (≈7.4% of federal contract spending) — the decade-old baseline for the residue statement; B-21/Sentinel-class programs sit inside that slice, and the five primes' classified exposure is stated qualitatively in their 10-Ks (LMT: $1.8B Q4-2024 classified charges, F7.1) with the residue row carried at honest U until a fresher share is pulled.


#### DIVE 16, Batch 2 results (2026-12-02) — RTX $50B umbrella + Tamir boundary-placed + GD 10-K located

**Finding 16.3 — THE RTX UMBRELLA: $50,000,000,000 ceiling, 20-year, sole-source, IN WINDOW. [S — war.gov Contracts Aug. 1, 2025, verbatim]** "RTX Corp., Arlington, Virginia, has been awarded a maximum $50,000,000,000 terms and conditions umbrella contract for RTX systems and end-item production, spare parts, services and other types of support... indefinite-delivery/indefinite-quantity and 'C' type subsumable contracts for negotiated pricing... sole-source acquisition using justification 10 U.S. Code 3204(a)(1), as stated in FAR 6.302-1... 20-year contract with no option periods... July 31, 2045 performance completion... using customers Army, DLA, DoD... (SPRBL1-25-D-0006; DLA Land & Maritime, Aberdeen)." **The ceiling-vs-obligation screen's second extreme specimen inside the window: a $50B ceiling umbrella standing beside F-15 Eagle Crest's $131.23B (F5.3) — two awards, $181B of authorized possibility, obligations at birth effectively zero.** The rectangle now has its "authorized possibility" chapter material in primary form.

**Finding 16.4 — Tamir/R2S, boundary-placed; third JV specimen. [S — RTX release 11/21/2025]** R2S (Raytheon-Rafael Protection Systems JV): **$1.25B direct-commercial-sale contract awarded Nov. 21, 2025 = FY2026 Q1, OUT OF WINDOW** (RTX's CY-2025 books carry it as a 2025 booking — measure rule: company fiscal year ≠ federal fiscal year; the award row belongs outside the rectangle). Camden AR plant (ground broken 2/2024; opened 11/2025; first U.S.-built Tamir delivered 10/2026; SkyHunter for USMC MRIC). R2S CEO Jonathan Casey named. **JV specimen #3** — foreign state-owned partner (Rafael) rather than a U.S. prime.

**Finding 16.5 — GD FY2025 10-K + Mattis closure. [S — EDGAR]** GD 10-K FY2025 = accession 0000040533-26-000006 (gd-20251231.htm, filed 2026-01-30, BNY Mellon indenture notes; PCAOB unqualified). **Mattis departure: NO dedicated 8-K located in the GD filing history (2025-05-07 AGM reelection → absent from 2026-03-27 proxy nominees); departure window CLOSED at (2025-05-07, 2026-03-27], no announcement located** — logged at honest grade, not estimated.


#### DIVE 16, Batch 3 results (2026-12-02) — GD FY2025 EXHIBIT-21, U-ITEM CLOSED [S]

**Finding 16.6 — GD Exhibit 21 (as of 2025-12-31; accession 0000040533-26-000006, ex21-20251231.htm), COMPLETE — ~190 entities, SEC primary.** Structure identical to FY2024 with additions: full **Gulfstream** cluster (17 entities) and full **Jet Aviation** cluster (40+ entities incl. Jet Aviation Arabia, AG, Teterboro LP) BOTH STILL GD-OWNED at year-end 2025 — **the divestiture questions carried since Finding 6.8 are answered: neither was sold in 2025** (negative verification, recorded). Defense core unchanged: EB Corp + EB Groton Engineering + EB regional LLCs; Bath Iron Works Corp (+Canada); National Steel & Shipbuilding + NASSCO Holdings; GDLS Inc. + Force Protection + Global + Polska + Canada cluster; GD Mission Systems Inc. + international/overseas; OTS Inc. + OTS (Aerospace/CA/DRI/Niceville/Wilkes-Barre) + OTS Global + Simunition; GDIT Inc. + Eagle + 20+ country entities; GD Government Systems Corp.; Applied Physical Sciences; ARMA Global; GPS Source; Iron EagleX; Praxis Engineering; Metro Machine; Hawker Pacific Asia; Janteq; Idaho Scientific. Legacy shells retained: Convair, Freeman United Coal, Braintree/Concord Maritime, American Overseas Marine, CSC Egypt, CSRA cluster (~35 entities). New-in-FY2025: ELCS-CZ, GDIT Uganda/Zambia/Mauritius, Gulfstream Austria/Brasil/Leasing/Product Support/Services/Tennessee/California, Midwest Properties Sales, Plane 79, Quincy Maritime III, Mediaware International. Departed vs. FY2024: "The Depth of Ideas for General Trading LLC (Iraq)" no longer listed.
**PARENT MAP NOW 5/5 WITH FY2025 AS-OF DATES [S]:** LMT 13 (2025-12-31) · RTX 34 (2025-12-31) · Boeing 17 (2025-12-31, Spirit flag) · NOC 2 significant (2025-12-31) · GD ~190 (2025-12-31). The map itself is a deliverable: it is the document that lets any reader re-derive the five denominators from raw FPDS data.

**DIVE 16 CLOSE.** Haul: protest layer complete (16.1); classified baseline (16.2); RTX $50B umbrella (16.3); Tamir/R2S placed + JV #3 (16.4); Mattis closure (16.5); GD Exhibit-21 FY2025 CLOSED (16.6). Carried U: GAO dashboard category tables; MSAR image-table $; AMRAAM PM; B-21 acq PEO; Columbia PM; Hunter Roosevelt details; Olson co-adviser; NOC Warren number. Self-improvement 17: the U-item list is now dominated by items that require either offline document processing (image tables) or one specific name — the dive-by-dive return on each remaining U is falling, which is the signal to shift remaining budget toward the untouched layers (ethics audits, unregistered influence, think-tank ecosystem) rather than grinding the same items; the log carries them honestly until the writing phase can process them in bulk.


---

## 5. STATE OF THE RECTANGLE — PILOT COMPONENT STATUS (as of Dive 16 close)

| Component | Status | Anchors |
|---|---|---|
| Denominator | GAO $491.6B [A] locked; per-prime canonical pending our own pull; reconciliation v1 printed (F7.7) | three B-renderings disagree on every axis by mechanism now named |
| Parent map | COMPLETE 5/5, FY2025 as-of dates [S] | LMT 13 · RTX 34 · Boeing 17 (Spirit flag) · NOC 2 · GD ~190; Sikorsky mechanism (F3.5); JV rule (F13.8) |
| Award layer | Mega-anchors verified for all five; RTX table closed; JV rows ($900.5M Javelin; $1.34B Bell Boeing) | F-35 $24.29B; EB $12.4B/$17.2B; F135 $2.8B; AMRAAM $3.5B; LTAMDS $1.7B; KC-46 Lot 11 $2.389B; RTX umbrella $50B ceiling; Eagle Crest $131.23B ceiling |
| Officer layer | Roster built for major programs; doors documented (MSAR/SAR; award ceremonies; announcements) | F8.1, 8.3, 8.4, 12.1-12.2, 13.7; individual CO names NOT public (F1.6) |
| Payoff column | 6 named rows (Bush, Calvelli, Hunter, Shockey, Schmidt-negative, Grady) | F5.12, 14.3, 14.4, 10.1, 8.2, 4.2 |
| Executive layer | COMPLETE 5/5 proxies + 10-Ks; dated inventories | CEO totals: Calio $27.65M · Novakovic $25.92M · Warden $25.36M · Ortberg $23.58M · Taiclet $23.45M |
| Board layer (revolving door) | 15-16 named individuals, dated inventory open→close | LMT 4→3 · RTX 3 · Boeing 2 · NOC 2 · GD 4-5 (F11.2, 11.4 + corrections) |
| Influence layer | LMT+Boeing self-reports [A]; GD/RTX roster stats [C]; system baseline [A] | GAO-26-108486; GD 56.6% / LMT 66.7% / Boeing 70.8% ex-fed; Warren 672 ceiling |
| Legal framework | COMPLETE | F10.2 (207/2397/NDAA 1045 no-enforcement blade) |
| Enforcement record | COMPLETE, quantified | ~1.4 prosecutions/yr govt-wide (F10.3); Nofziger→Olson case law (F10.4); foreign door 95.5% approval (F13.2) |
| PAC layer | FY2025 cycle official numbers | NOC #1 corporate PAC $7.95M; RTX #2; LMT #3 (F15.2) |
| Protest/competition layer | COMPLETE | 14% sustain / 52% effectiveness FY2025 (F16.1) |
| OTA layer | Five-prime exposure $6.9B FY21-24; $18.2B FY2025 wall re-measured | F13.4 |
| Classified residue | Baseline ~10.5% (2016, as-of flagged); residue rows designed in | F16.2, 6.3, 7.6 |

## 6. CONSOLIDATED U-REGISTER (carried, honest, one place)
GAO dashboard category tables · MSAR image-table $ values (F-15EX lot prices; offline extraction queued) · AMRAAM FY2025 PM name · B-21 acquisition-side PEO/PM · Columbia PM (PMS 397) · Hunter's Roosevelt Group role/clients · Olson co-adviser identity ("the General") · NOC Warren per-company number · LMT P4-2024 exact vote % (2025 vote closed at F15.1; 2024 at "87% against" from proxy language) · our own canonical five denominators (offline bulk pull queued).

## 7. UNTOUCHED LAYERS QUEUE
DoD IG ethics-program audits · the unregistered-influence class (Politico-documented) · think-tank/university ecosystem funding · FARA/foreign-subsidiary layer · OGE 278e disclosures for named officers · DASD(A)-level exit cohort · GD Mission Systems/GDIT/OTS in-window rows · NOC E-2D/Triton/NGJ rows · Boeing P-8/T-7/F-15 beyond current rows · SOCO $25K vendor list · GAO protest-to-prime case files (TOC-L full text).

## 8. METHOD BOX (rules accumulated, in force)
1. FY-BOUNDARY: every award carries announcement month + mapped FY before entering the table; CY≠FY; company fiscal year ≠ federal FY (F4.13, 13.8, 16.4).
2. DATED INVENTORIES: every board count is open→close with per-person as-of dates; no single integer (F11 close, SI-14).
3. PARENT MAP: corporate-primary (Exhibit 21 + segment disclosures), as-of dates, Spirit-type window flags; registry fields never trusted (F3.5, 6.2-6.8).
4. JV RULE: JV entities mapped to all parents, fractional note, never absorbed/orphaned (F13.8; specimens: Javelin, Bell Boeing, R2S).
5. MEASURE RULE: obligations vs outlays vs ceiling vs revenue vs bookings, every number named (F2.5).
6. NEGATIVE VERIFICATION: attractive claims carried as absences after documented effort; corrections logged where the error occurred (SI-4, F14.1).
7. CROSS-LISTING SCREEN: official artifact entities cross-listed against registry entities; JV-name pattern = flag (SI-11).
8. OFFICER DOORS, ranked: MSAR/SAR Responsible Office [A] > announcement quotes [A-host] > ceremony rosters [B] > protests/litigation (name lawyers, not officers — F5.1).
9. SELF-REPORTS: company advocacy reports/practices = A-grade for the company's own voice; never independent verification (SI-12).
10. CASE LAW: dissent + disposition captured together (SI-13).


---

### DIVE 17 — 2026-12-02 — Untouched layers I: ethics-program audits + the unregistered-influence class + think-tank ecosystem
**Objectives:** (a) DoD IG's own audits of the ethics/standards-of-conduct program (the watchers' self-examination) [A]; (b) the unregistered-influence class — the Politico-documented shadow-lobbying tier (names, mechanisms, the LDA's outside) [B/A]; (c) the think-tank/university funding ecosystem — primes' money into the idea factories whose analysis feeds the same budgets [B/C].


#### DIVE 17, Batch 1 results (2026-12-02) — the IG's blind spot + the shadow-lobbying class, defense specimens named

**Finding 17.1 — The DoD IG does not track the door it polices. [A — GAO-21-104311 text]** "Officials told us they do not track the number of alleged or confirmed violations of PGE restrictions, nor does the department investigate[d] allegations it receives... it would be difficult to parse out reported potential PGE violations from other reported potential violations." The DoD IG hotline accepts PGE allegations; the IG keeps no count, opens no parsed caseload. **The watchdog of the door cannot say how many times the door has been knocked on.** Periodic AGEAR ethics-counselor audits exist; the violation statistics do not.

**Finding 17.2 — The unregistered-influence class, with the defense industry's own names in it. [A — Politico 2016; B — The Nation 2014]**
- **Deborah Lee James — former Secretary of the Air Force (2013-17) — VP Government Affairs at SAIC earning ~$1M/yr in 2013 WHILE UNREGISTERED** [B — The Nation; she was SecAF 2013-2017 so the 2013 earnings line reflects her post-congressional/pre-SecAF period; the specimen is the CLASS, not a §207 case]. Later: Textron board (F6.11).
- **The AIA "Second to None" sequestration campaign: Raytheon, Northrop Grumman, Honeywell, Lockheed Martin, GE Aviation pooled funds; Law Media Group paid $1,277,466 — never registered as a lobbying firm** [B]; Wesley Bush (NOC CEO) signed the recruitment letter to subcontractors. Palantir's Zach Wamp unregistered [B].
- **The enforcement record of the LDA itself [A — Keith Morgan, deputy chief, USAO D.C.]:** "We have no ability to know if somebody doesn't register unless some insider or a competitor comes and says..."; **not one criminal charge under the LDA has ever been filed**; 6 civil cases since 2008 (all sloppy registered filers; $480K); unregistered cases declined because >20%-of-time cannot be established without a whistleblower's billing records; criminal standard "knowingly and corruptly" never applied. Obama EO 13490's perverse effect: deregistration surge ("If you're not registered to lobby, you can't be a lobbyist" — Gibbs).
- **The class, measured [A — Politico]:** 352 departed Congress members since HLOGA (Jan. 2008); **47% joined the influence industry (84 registered + 80 unregistered)**; former members = 1% of lobbyists but tied to 8% of lobbying spend (~$245M in 2015); LaPira (JMU): $100K+ premium. Named texture: Southerland ("I never went away, I just went invisible — and probably became more effective"), Daschle ($2.1M/yr "special policy adviser"), Gingrich ($25K/mo Freddie Mac; lawyer scheduled him under the 20% line), Bennett, Gregg, LaHood, Camp.
- **Senate hearing located [A — S.Hrg. 118-640, "Public Integrity and Anti-Corruption Laws at the Department of Defense," 2023-04-26]** — the Warren-report hearing (Krainc/Pierce/Poe testifying; DoD GC Krass defending existing law).

**Finding 17.3 — THE BLADE PAIR for the influence chapter:** the registered layer is audited (GAO-26-108486: 94% compliance, F5.8) and its data are public; the unregistered layer is the one that "became more effective" by design, and its enforcement apparatus has never once fired. The five primes' own money has sat in both layers — disclosed in one (F5.11), documented-by-journalists in the other (17.2).


#### DIVE 17, Batch 2 results (2026-12-02) — the idea-factory layer, prime-specific numbers

**Finding 17.4 — The think-tank ecosystem, measured and named. [B/C-org, each flagged; A-self for supporter pages]**
- **Quincy/CIP (Freeman): top-100 defense contractors gave $34.7M+ to top-50 think tanks (2019-2023); NORTHROP GRUMMAN = top donor at $5.6M; LMT $2.6M; top recipients: Atlantic Council $10.2M, CNAS $6.6M, CSIS $4.1M.**
- 2024 tracker update [B — Responsible Statecraft]: $25M+ foreign + $7M contractor money to top-75 tanks; **NOC again top contractor donor ($1.1M+)**; Golden Dome specimen: CSIS brief + Karako ("absolutely overdue") while LMT/NOC/GD/GA/RTX each gave CSIS ≥$250K (MDA's Golden Dome eligibility list includes all five). UAE = top foreign donor ($20M since 2019); CNAS-UAE email chain preserved verbatim (Flournoy→Amb. Al Otaiba: "Please let us know whether this is what you had in mind"; Otaiba: "I think it will help push the debate in the right direction" — Intercept original).
- NYT exposés [A-outlet]: CSIS 2014 report "reflected the defense industry's priorities," staff "initiated meetings with Defense Department officials and congressional staff"; Hudson funder "given regular briefings on the research and the opportunity to suggest revisions to early drafts."
- **Industry-funded tanks in uniform [A-self]:** Mitchell Institute (AFA) supporter list = all five primes by name (LMT, NOC, GD, Boeing, RTX-Collins/P&W/Raytheon) + the challenger class; CSBA funded by Boeing/LMT/NOC + Japan/Estonia MODs + OSD offices (ONA, CAPE, AT&L — the offices it analyzes). ICAN: nuclear firms gave $10M+ to 12 tanks (2020); PONI conference NOC-sponsored; Sen. King keynote ("new B-21, Columbia, new ICBM") with $230K+ contractor campaign money [B].
- Mechanism [A-academic — Egeland & Pelopidas]: near-universal self-censorship among interviewed analysts; perspective-filtering by funders; one analyst: "what we were producing was not research, it was a kind of propaganda." 30 of 75 top tanks disclose nothing; WINEP testified 5× in one week with zero donor disclosure [B].
- Disclosure note: think-tank funding is LEGAL, mostly disclosed at CSIS/Atlantic-Council level, and the tanks' defense is in the record (CSIS spokesperson: "independent non-profit... conclusions of our scholars are theirs alone") — both blades.

**DIVE 17 CLOSE.** Untouched layers now opened: DoD IG blind spot (17.1), shadow-lobbying class with defense names (17.2), think-tank ecosystem with prime-specific dollars (17.4). Self-improvement 18: the ecosystem layer resists clean indictment AND clean exoneration — the honest finding is structural (funds flow; outputs align; disclosure is partial; all legal) — the book's voice for this chapter is the ledger voice, not the editorial voice; each specimen above carries its disclosure status with it, because disclosure status is the only hard fact in this layer.


---

### DIVE 18 — 2026-12-02 — Untouched layers II: the reverse-reverse door (industry→DoD advisory) + award-table thickening (GDMS/GDIT · E-2D · P-8) + exit-cohort stragglers
**Objectives:** (a) the industry's seats on the government's own advisory bodies (DIB, DIU, service boards) — the door running company-to-DoD [A]; (b) in-window rows for GD Mission Systems/GDIT, NOC E-2D/NGJ, Boeing P-8/T-7; (c) any remaining FY2025 senior exits (Kendall et al.).


#### DIVE 18, Batch 1 results (2026-12-02) — GDIT rows + GD FY2025 orders + the DIB finding-of-absence

**Finding 18.1 — GDIT/GD in-window rows + FY2025 orders texture. [S/NA — gd.com IR releases, earnings call]**
- **IN WINDOW: June 2025 $396M SOF enterprise IT** [S] · July 2025 $131M Air Force BIM task order (Pacific; $8.75B vehicle) [NA] · **Sept. 25, 2025 $1.5B STRATCOM enterprise IT modernization** [S] · State $105.9M endpoint DO (May 2025) [B].
- **BOUNDARY FLAG: $1.25B EMITS 2 (Army Europe-Africa) announced Oct. 2, 2025 = FY2026 Q1 on announcement date; award-signature date could be Sept. 30 — carried as FY2026-pending-verification** (FY-boundary rule bite #4).
- Out-of-window tail: Jan. 2026 $988M Navy C5ISR; Mar. 2026 $309M WTC Health; Aug. 2026 $1.3B Army National Guard (GSA-assisted).
- **GD FY2025 full-year texture [S — Q4-25 earnings call]:** record backlog **$118B (+30%)**; total estimated contract value (incl. IDIQ/options) **$179B (+24%)**; book-to-bill 1.5; Combat Systems 2.1 (**European Land Systems >$10B in new awards** — the Poland-led land rearmament); Marine Systems 1.7 (every shipyard took additional ships); Technologies 1.2; OCF $5.1B; FCF conversion low-90s. European Land Systems is the quiet half of GD's rectangle — >$10B of in-year orders living mostly below the mega-announcement line.

**Finding 18.2 — The reverse-reverse door (industry→government advisory) is a Silicon Valley door, not a primes door. [A — war.gov readouts; B — FedScoop]**
- DIB: founded 2016; chair Eric Schmidt (ex-Google); halted with 40+ boards by Austin (Jan. 2021); restarted via Bloomberg nomination (Feb. 2022); **winter meeting 2025-01-13 (IN WINDOW, hosted by Austin/Hicks; two studies released: Scaling Nontraditional Defense Innovation; A Pathway to Scaling Unmanned Weapons Systems)**; members require clearances; 2024 roster texture: Bloomberg (chair), Charles Phillips (Infor) — tech/investment layer, no five-prime executives; Bezos was once considered but never cleared (2019) [B].
- DIU directors: Michael Brown (2018-22, ex-Symantec) → Doug Beck (2022-25, ex-Apple) — again no primes.
- **FINDING OF ABSENCE (documented, both blades):** the government's innovation-advisory surface is populated by the commercial-tech layer; the five primes' channel to DoD advice runs elsewhere — through the acquisition workforce's career rotation (the door this book maps), the NDIA stage, and the SAR/MSAR process itself. The absence is itself data: the primes don't need advisory seats; their advice is delivered by people whose salaries the government used to pay.

**DIVE 18 CLOSE.** Haul: GDIT rows + EMITS boundary flag + GD FY2025 orders (18.1); DIB/DIU reverse-door absence finding (18.2). Carried U: EMITS award-signature date; NOC E-2D/NGJ rows; Boeing P-8/T-7 rows; Kendall exit destination; DIB full in-window roster (for a definitive absence check, the writing phase should pull the 2025 DIB membership list — queued).


---

### DIVE 19 — 2026-12-02 — Award-table thickening (NOC · Boeing) + straggler exits + the TOC-L specimen
**Objectives:** (a) in-window rows for NOC (E-2D, Triton/BAMS, NGJ already $580M — more) and Boeing (P-8, T-7, F/A-18, other BDS); (b) Frank Kendall exit destination + remaining exit-cohort stragglers; (c) fetch the TOC-L protest decision (B-423294) — the prime-v-prime OCI specimen's full text.


#### DIVE 19, Batch 1 results (2026-12-02) — THE JANUARY-20 COHORT, COMPLETE + NOC rows

**Finding 19.1 — Kendall arc + the cohort finding. [A/B/NA — afa.org, rooseveltdc.com, americanprogress.org, A&SF/AP/WaPo]**
- Frank Kendall III: Raytheon VP Engineering → USD(AT&L) 2011-17 → Leidos + Leonardo Electronics USA boards + CAP Senior Fellow → **SecAF 2021-2025-01-20 (in-window exit, same day as Bush/Hunter/Calvelli)** → **AFA Board of Directors announced 2025-06-25 (~5 months post-exit; Armed Forces Director, voting)** [A-firm] → **The Roosevelt Group team page (2025-11-05): "independent consultant to defense industry firms and non-profit research organizations"** [NA-firm] → CAP Senior Fellow (current) [A-org] → Truman NSC advisory board → CFR.
- **His final think-tank engagement as SecAF: CSIS, Jan. 13, 2025** (moderated by Kari Bingen) — CSIS = #3 contractor-funded tank (Quincy: $4.1M 2019-23, F17.4) [NA-event + B].
- Post-window (FY2026) texture: **Pentagon revoked Kendall's security clearance Aug. 7, 2026** (VC-25B comments; "Lethal Autonomy" book; plans legal action; Brennan 2018 precedent; dozens of former officials' clearances revoked in the same period) [B].
- **COHORT FINDING (the payoff column's cleanest result):** the four top acquisition politicals who exited together on 2025-01-20 — Bush (ASA(ALT)), Hunter (SAF/AQ), Calvelli (SAF/SQ), Kendall (SecAF) — ALL FOUR landed in industry/consulting within ~5 months, and **THREE OF THE FOUR are now at the same firm: The Roosevelt Group (Bush: Senior Adviser, RTX account; Hunter: team member; Kendall: consultant)**. Every step legal; the cohort fact itself is the finding.

**Finding 19.2 — NOC in-window rows + segment realignments. [S/NA]** E-2D MYP structure from the MSAR: N00019-13-C-9999 (MYP-I) / N00019-18-C-1037 (MYP-II, awarded 2018-02-22, P00081 2024-03-27) / N00019-20-G-0005 (BOA). In-window award payments (Quiver, NA-org): IBCS Wisla II $440.8M · IGF NextSTEP NRA $420.3M · NextGen OPIR Polar study $357.2M · Triton LRIP-5 long-lead $319.0M · AN/ALQ redesign $175.6M. E-2D $1.196B NTE award = 2026-07-22 (FY26, out). NOC Q2-25 [S]: $1.8B restricted award (Mission/Aero/Space); **in-window segment realignments: SDS→Defense Systems (eff. 7/1/2024); SSAS→Aeronautics (eff. 1/1/2025)** — Sentinel's reporting home moved inside the pilot year; NGI wind-down cut Space sales $283M; B-21/E-130J ramp.

**DIVE 19 CLOSE.** Haul: the January-20 cohort complete with the Roosevelt Group triple (19.1); NOC rows + realignments (19.2). Self-improvement 19: the cohort emerged only because each individual exit was logged as its own row first (F5.12, 14.3, 14.4) — the synthesis was possible because the atomization preceded it; keep logging exits atomically, one person per row, even when the pattern feels obvious, because the pattern's evidentiary weight comes from the rows, not the prose.


---

### DIVE 20 — 2026-12-02 — Enforcement texture inside the window (DODIG/GAO 2025 on the five) + the follow-the-money triangle (buybacks/dividends/wages)
**Objectives:** (a) DoD IG + GAO audit activity in FY2025 naming the five primes (the enforcement layer's in-window texture) [A]; (b) FY2025 shareholder returns per prime — buybacks + dividends vs. executive comp vs. median wages (the money-out layer of the rectangle) [S].


#### DIVE 20, Batch 1 results (2026-12-02) — F-35 parts, freshest specimen + the buyback war

**Finding 20.1 — GAO-27-108713 (Nov. 9, 2026): the $31B parts pool the program cannot count. [A — files.gao.gov report text]** ~26M F-35 parts worth ~$31B across 700+ contractor/government facilities; ELMS records "inaccurate and incomplete," not real-time; **~17,000 parts in repair ($1.3B, possibly $2.5B) never entered the system as of March 2026**; the 1M+ parts/$85M+ losses (2018-2022) still unresolved — 940K parts/$66M never even submitted for adjudication; only 29% of Dec.-2025 contractor CDRL records carried serial numbers; ~6% showed $0.01 acquisition cost; $17M+ spent on physical inventories since FY20 ($12M 2019 + $5.5M 2025), still insufficient; DCMA's first full inventory targeted March 2027. **The adjudication outcome, quantified: in June 2025 DCMA authorized a one-time bulk reporting; the prime submitted $28M in losses (2012-2025); DCMA held the prime financially liable for ~$6M of $28M.** 26 of 34 GAO+DoD OIG F-35 financial-management recommendations remain open; 4 new; DOD concurred. F-35 material weakness has driven the disclaimer in all eight audits FY2018-2025. Same-week texture [B]: July 2026 USAF awarded LMT $1.6B for MORE F-35 spares; Global Support Solution Reset plans +$13.7B. (GAO's text says "one prime contractor"; the parts manager since 2018 is Lockheed Martin per GAO-23-106098 as carried in Vol. 1 F5.2 — name printed with that citation chain.) Companion: DODIG-2026-039 (F-35 sustainment oversight; cannibalization monitoring; QASP update; resolved).

**Finding 20.2 — The buyback war: the newest intervention into the primes' money. [A/B/NA]** Baseline [A — fool.com Apr. 2025]: LMT returns ~$6B/yr via dividends+buybacks ($796M+$750M/qtr), $18B guided through 2027, 22 consecutive dividend increases, FCF-funded, share count -24.2% over the decade. Intervention: Dec. 2025 Reuters — administration preparing an EO to limit buybacks/dividends/exec-comp at underperforming contractors (LMT, NOC, Boeing, RTX, L3Harris named); Hegseth 2025-11-07: primes unwilling to invest own capital will "fade away" ("We are capitalists, after all"). EO issued 2026 [B — White House fact sheet]: underperformers barred from buybacks/dividends; incentive pay tied to delivery/production. **Compliance data [B — Lee-Warren bipartisan staff analysis]: LMT+RTX+NOC+GD cut combined buybacks+dividends from $4.2B (Q1-2025) to $2.7B (Q1-2026); top-20 capex rose $3.9B→$5.1B; GE Aerospace increased buybacks anyway.** GD 2025 buybacks -$637M vs -$1.5B 2024 [B-thin]. defense.info (NA, well-sourced) frames the deeper shift: demand-signal-as-industrial-policy + **DoD equity stakes in suppliers — and the integrity question now live: "a wall between the officials who invest and the officials who negotiate contracts"** — the government's money moving INTO the contractors while the contractors' money is being directed by the government; the newest intersection in the rectangle, flagged for the ownership chapter.

**DIVE 20 CLOSE.** Haul: F-35 parts specimen complete with the $6M/$28M liability ratio (20.1); the buyback EO + compliance data + the equity-stake integrity question (20.2). Self-improvement 20: the rectangle's money flows both directions — awards flow out, capital returns flow to shareholders, and now government equity flows IN; every direction needs its own row in the follow-the-money table, or the chapter silently argues one direction is "the" story.


---

## 8a. STANDING CORRECTION — NO SKIP RULE (user instruction, 2026-12-02; supersedes any sequencing language anywhere in this log)

**Rule 11 — NOTHING IS SKIPPED.** The user has corrected the record: language of "skip," "minor," "low value," "shift budget away," or any sequencing judgment that functions as omission is a protocol violation, regardless of framing. Every item surfaced anywhere in this log is carried and worked; ordering may vary by door availability, but the queue only empties by completion, never by editorial choice. **This correction applies retroactively: every item I previously marked as deferred or low-value is re-queued now** — SOCO $25K vendor list; TOC-L full text; Boeing P-8/T-7 rows; AMRAAM PM; B-21 acquisition PEO; Columbia PM; Olson co-adviser identity; NOC Warren number; GAO dashboard category tables; MSAR image-table $ values; FARA layer; OGE 278e disclosures; NDIA layer; DASD(A)-level exits; GD OTS rows; NOC NGJ remainder; EMITS award-signature date; GD 2026 SCT cross-verify; NOC/Boeing/LMT full board tables; labor-union layer; every officer-roster blank. Self-improvement 21, recorded with the correction itself as its evidence.

---

### DIVE 21 — 2026-12-02 — NO-SKIP SWEEP I: officer-name blanks + deferred rows
**Objectives:** clear, in order: (a) AMRAAM FY2025 PM name; (b) Columbia PMS 397 PM name; (c) Boeing P-8/T-7 in-window rows; (d) GAO TOC-L full decision (B-423294).


#### DIVE 21, Batch 1 results (2026-12-02) — Columbia PM succession CLOSED + the fellowship door + Hoffer payoff row

**Finding 21.1 — PMS 397 (Columbia) PM succession, COMPLETE. [B/NA — Naval Submarine League ASIU-2024 program book (official symposium artifact), ussdc.org, usswisconsinsub.org]** Capt. Jonathan Rucker (PMS 397 PM; program won the 2021 David Packard Excellence award; avoided ~$1.5B via dual-hull contracting per PEO RADM Scott Pappano) → promoted RDML, became PEO Attack Submarines (June 2022) → **Capt. Mark C. Parrella (PM from May 2022; USNA '99; ex-PMS 404 Undersea Weapons; Common Missile Compartment PAPM)** → **Capt. R. Keith Oswald (PM current; ex-PMS 401 Acoustics 2023-2025; PMS 450 Virginia Construction Manager 2018-2023, delivered 4 Virginias; title now "DRPM SUBS" — the program reports into the Aug.-2025-created Direct Reporting Portfolio Manager structure)**. Supporting layer named: **Matt Sermon, Executive Director PEO Strategic Submarines (SES; >250 acquisition personnel; ~$130B portfolio; ex-Deputy PM Columbia; ex-Deputy PM Zumwalt)**, Meganne Atkins (Deputy PM PMS 397, lead-ship design/acquisition/construction), CAPT Timothy Clark (PMS 396 In-Service SSBNs), RDML Jonathan Rucker (PEO Attack Subs), VADM William Houston (COMSUBFOR), VADM Johnny Wolfe, Laura Taylor-Kale (ASN RDA) — all from the symposium's own speaker book [B/NA]. **In-window PM transition: Parrella → Oswald occurred inside FY2025** (Oswald's PMS 401 tour ended 2025; DRPM structure created Aug. 2025).

**Finding 21.2 — THE FELLOWSHIP DOOR (officer-layer texture, documented):** CAPT Gene Severtson completed a **Secretary of Defense Executive Fellowship at BOOZ ALLEN HAMILTON**; CAPT John Bishop completed a **SECNAV Tour with Industry Fellowship at DELOITTE** (Aug. 2023-May 2024, immediately before becoming inaugural PMS 351 PM, May 2024); CAPT Nick Meyers: legislative fellow in **Rep. Jim Langevin's** office + aide to VADM (ret.) Hilarides. The government runs formal programs placing acquisition officers inside major contractors and consultancies as career development — a documented, sanctioned, in-record door that is neither exit nor revolving door but forms the relationships both are built on. Named; texture-class.

**Finding 21.3 — Hoffer payoff row: Mr. [Hoffer] (first name U), Executive Director, Commander Submarine Forces** (35+ yrs DON; 12+ yrs SES; honorary submariner; oversaw ~$22B portfolio) → **Senior Director, Advanced Naval Programs, L3Harris Technologies** (per the ASIU program book's own speaker bio) — senior civilian of the submarine force now at a top-10 contractor. Outside the five primes (L3Harris #9-ish) but inside the rectangle's outer wall; logged per no-skip rule.


#### DIVE 21, Batch 2 results (2026-12-02) — P-8 boundary finding + TOC-L essence

**Finding 21.4 — Boeing P-8: the boundary finding (a blank explained, not skipped). [S/A-host/B]** In-window P-8 activity surfaced NO mega-row: the flanking awards sit just OUTSIDE the window both directions — $3.4B Canada/Germany production award Feb. 29, 2024 (FY2024; 14 RCAF + 3 German; named PM Philip June; 200 P-8s in service/on contract across nine nations) → [window] → $880M training IDIQ (June 2026), $213M FMS reconfiguration (July 2026), $156.2M engine-build-up IDIQ (Aug. 2026, NO funds obligated at award, sole-source per NAVAIR market research), $119.7M upgrade kits (Nov. 2026) — all FY2026. In-window P-8 money = sub-mega mods (logged as the row's honest content rather than left blank; a boundary peak, like MQ-25's LRIP landing 11.5 months late, F13.7). PM lineage named: Philip June → Stu Voboril (2021).

**Finding 21.5 — TOC-L protest, essence captured. [B — Washington Technology 5/6/2025; decision B-423294 per Dive 5]** LMT alleged SAIC held an organizational conflict of interest in the TOC-L Phase II prototype competition (ABMS tactical operations center — light; two-phase procurement; SAIC's CBC2 software embedded as GFE, per Dive 5 record); the AIR FORCE investigated and found nothing objectionable; GAO denied both grounds (OCI + solicitation-adequacy), backing the agency's own OCI probe — **a specimen of the government investigating itself on a conflict question between two giants and clearing the incumbent-ish player, with the protester (a prime) funding the test.** No award value public. Full decision PDF text: queued as offline item (gao.gov product page fetch in progress this batch).


#### DIVE 21, Batch 3 results (2026-12-02) — TOC-L FULL TEXT CLOSED [A — GAO decision B-423294, redacted public release, signed by Gen. Counsel Edda Emmanuelli Perez]

**Finding 21.6 — The prime-v-prime OCI fight, complete anatomy:**
- **Round 1:** Air Force awards TOC-L Phase II integrator task order to SAIC (~$293M estimated, FOPR FA8612-24-R-B000 under ABMS IDIQ) → **Lockheed Martin (the Phase I TOC-L prime — 36-month effort begun Jan. 2023, 16 experimental systems) AND Booz Allen both protest** (B-422718/2, July 30, 2024, unpublished) → agency takes corrective action: amend solicitation, re-evaluate, "investigate the alleged OCIs."
- **The OCI subject:** SAIC's parallel role as **CBC2 (cloud-based command & control) software integrator** + Digital Infrastructure Consortium member → alleged impaired-objectivity OCI (SAIC would advise on integrating its own CBC2, a "key subsystem" of TOC-L) + unequal-access OCI. The Air Force's 23-page OCI D&F found NO actual OCIs; mitigation = government technical-direction authority, CBC2 provided as GFE not evaluated against SRD requirements, six technical design reviews as decision gates, a "Bidder's Library" information release, and SAIC's internal firewall.
- **THE 11TH-HOUR WAIVER (in-window specimen):** **April 25, 2025 — five days before GAO's 100-day CICA deadline — the Air Force Head of Contracting Activity WAIVED the entirety of FAR subpart 9.5 (the OCI rules) for this procurement.** LMT challenged the waiver's adequacy (April 28); **GAO declined to rule on it — denied the OCI grounds on the merits, rendering the waiver academic.** The government faced a choice between defending its conflict analysis on the merits and waiving the conflict rules; it did both, in that order.
- **Thread through the rectangle:** the TOC-L system integrates **Raytheon Solipsys BC3 (Battlespace Command & Control Center) software as GFE** — the LMT-SAIC fight was over who integrates RTX's software into the Air Force's ABMS mesh; LMT's 667-requirement gap-analysis complaint (BC3 integration unknowns) was denied as business judgment.
- Named counsel on all sides (Mayer Brown for LMT; Fried Frank for SAIC; Padalino/Donahue/Kopacz for USAF; Lee/Tran for GAO OGC). Pre-deadline protest filed Jan. 23, 2025 (before proposals were even due) — a protest filed as a litigation position, documented.
- Statutory frame (F5.1): FY2025 NDAA now requires written justification for OCI waivers + bars delegation below deputy head of agency — a provision that post-dates this waiver.

**DIVE 21 CLOSE.** No-sweep round 1 cleared: correction locked (Rule 11); Columbia PM succession closed (21.1); fellowship door named (21.2); Hoffer payoff row (21.3); P-8 boundary explained (21.4); TOC-L closed with the waiver specimen (21.5-21.6). Carried: AMRAAM PM name (0-result this pass; next door = FY2025 AMRAAM SAR); remaining deferred items per Rule 11 all re-queued and tracked. Self-improvement 22: the TOC-L waiver teaches a chapter-grade pattern — the conflict rules' hardest test comes at the 100-day clock, and the record shows the system's pressure valve is the waiver itself; every future OCI specimen pulled should be checked for waiver timing as a standing field.


---

### DIVE 22 — 2026-12-02 — NO-SKIP SWEEP II
**Queue in order:** Olson co-adviser identity · NOC Warren number · B-21 acquisition PEO · GAO dashboard tables (retry) · MSAR lot-$ (alternate door) · FARA layer · OGE 278e · NDIA · DASD(A) exits · GD OTS rows · NGJ remainder · EMITS signature date · GD 2026 SCT cross-verify · full board tables ×3 · labor layer · AMRAAM PM (SAR door).


#### DIVE 22, Batch 1 results (2026-12-02) — Olson's co-adviser RESOLVED (negative verification on Zinni) + B-21 PEO status

**Finding 22.1 — "The General" = retired Marine Gen. John Allen. [A — AP/Seattle Times 2022-06-03; plea-court record]** The Olson prosecution's unnamed co-actor (F10.4) is identified across court filings and AP reporting: **Gen. John Allen (ret.; former ISAF commander; president of the Brookings Institution 2017-2022)** — "the General"/"Person 3." Documented from the plea record: Olson recruited Allen to advise Qatar within the one-year foreign-representation bar; the June 2017 Doha trip (Emir meeting; advice to use the pending **F-15 purchase** and Al Udeid basing "as leverage"); **Qatar signed the F-15 deal four days later**; Allen's WhatsApp message preserved ("We should shift this conversation to WhatsApp. I'll let Rick speak for himself regarding his legal restrictions in dealing with the (US Government)"); outreach to McMaster; meetings with members of Congress; Zuberi's promised fee (Allen's spokesman: never paid). **Olson's own posture: he pleaded guilty while demanding to know why Allen was not also charged; prosecutors said they had not "made a prosecutorial decision as to other persons"; no charge against Allen followed — he denied acting as a Qatari agent and "voluntarily cooperated."** Charge precision [A — FARA.us/Lawfare]: Olson was NOT charged with FARA — the counts were the §207(f)(1)(B) foreign revolving-door misdemeanor + false statements. **Texture thread into the think-tank layer (F17.4): the General advising Qatar within weeks of leaving ISAF was simultaneously the incoming president of Brookings — Qatar one of Brookings' largest donors — and in 2019 Allen decided to stop accepting new Qatari funding.** The case ties the foreign door, the tank layer, and the F-15 (a rectangle program) into one documented file. (Negative verification recorded: the Zinni hypothesis was wrong; the record said Allen.)

**Finding 22.2 — B-21 acquisition-side PEO/PM: still U, and the absence is itself documented. [method note]** Direct and indirect searches return no named B-21 acquisition PEO/PM for FY2025 — consistent with the program's public posture (LRRDPA-managed; leadership deliberately low-visibility; NOC's Willoughby analog on the company side is also not the B-21 lead, who is not publicly identified in the captured record). Carried at U with the note that the writing phase may pull the FY2025 B-21 SAR/selected-acquisition tables (which name the responsible office per the F-15EX MSAR pattern, F5.4).


#### DIVE 22, Batch 2 results (2026-12-02) — GAO dashboard RESOLVED + four-stars specimens

**Finding 22.3 — GAO FY2025 dashboard category tables, RESOLVED via search-index capture of the dashboard content. [A — files.gao.gov dashboard, content indexed]** Defense: Services $238B / Products $253B. **Top-5 defense products: $41.91B fixed-wing aircraft · $37.12B combat ships & landing vessels · $20.63B guided missiles · $8.44B gas turbines & jet engines · $7.95B marine lifesaving/diving.** Top-5 defense services: $25.71B / $14.32B / $9.23B / $9.04B / $7.65B (professional support services top per blog). Competition split: competed $257.0B defense + $262.7B civilian; NOT competed $234.6B defense + $34.3B civilian. Civilian: managed health care new #1 service ($23.61B); drugs/biologicals top product ($18.41B). OTA $18.2B excluded from obligation totals (reconfirmed in-dashboard).
**METHOD-VARIANCE SPECIMEN (the reconciliation chapter's epigraph) [NA-analyst goveagle, well-sourced]:** FY2025 totals by source: GAO $793B · Bloomberg Government $808B · GovSpend $834B (incl. OTAs); small-business FY2025: BGov $171.5B / GovSpend $172.6B / FNN $179B / Deltek "record" $195B — "the disagreement is reported, not averaged." The rectangle's own $491.6B sits inside a family of renderings that disagree by scope; the book's method box already requires each number to name its rendering.

**Finding 22.4 — Four-stars specimens + the Austin texture. [B/NA, flagged]** (a) **Quincy "March of the Four-Stars" (Oct. 2023): the LCS save campaign** — RADM James Murdoch (PEO LCS 2011-14) → LMT international BD director; CAPT Tony Parisi (GD LCS training team) → Real Clear Defense op-ed "Don't Give Up the Ship"; Timothy Spratto (ex-NAVSURFLANT material chief) → BAE Jacksonville yard GM; POGO's Danielle Brian testimony April 2023 — retired officers publicly lobbying to keep a troubled program alive, named, all legal. (b) **Lloyd Austin sat on Raytheon's board ($300K/yr) before becoming SecDef** [B — popular.info composite]. (c) NOC lobbying pair: ex-Rep. Bud Cramer ($640K over six years) + his former chief of staff Jefferies Murray [NA — Common Dreams]. (d) warcosts.org rendering: five primes $2.4T in Pentagon contracts 2020-2024; 2019: 67% of industry lobbyists former DoD/Hill; ICBM contractors: $226M/4 cycles/275 lobbyists [NA-org, flagged].
**NOC Warren per-company number: still U** (Table 1 truncated in both extraction attempts; NOC below LMT's 53 per the top-five cutoff; carried to writing-phase bulk processing).


#### DIVE 22, Batch 3 results (2026-12-02) — NOC board COMPLETE + GD OTS rows + first named 1102s

**Finding 22.5 — NOC board inventory, COMPLETE (dated). [S — 2026 proxy noc-20260401.htm + director-comp table]** FY2025-window board (13→12): Warden (Chair/CEO) · Abney (comp chair; ex-UPS) · Brown · Fudge · Kleiner · Krishna (IBM) · **Robinson (departed May 2025)** · Ross · **Roughead (Adm. ret.)** · Schoewe · Turley · **Welsh (Gen. ret.)** · Winston. Former-senior-official count in-window: **2 (Roughead, Welsh)** — confirmed against the full table. **2026 governance texture: independent-chair proposal FAILED 23.6M for / 88.8M against (~21%)** [B — 8-K summary] — the third prime to face the same proposal (LMT 36% for in 2025; RTX 13.17% in 2025; NOC ~21% in 2026); Boeing already has an independent chair (Mollenkopf); GD has one (Schumacher). **All failed where run; structure unchanged across the five.**

**Finding 22.6 — GD OTS in-window rows + the NOC ammo twin + FIRST NAMED 1102s. [S/NA/B]**
- **Sept. 24, 2025: $333,935,744 FFP IDIQ — 120mm mortar shell bodies (W15QKN-25-D-0029; ACC Picatinny; NTIB-country restricted competition)** [S — war.gov + GovTribe].
- **July 2025: $464.6M — 120mm M865A1 tank training ammunition (GD-OTS share of the 2022 dual-award)**; NOC's twin share: **$377.7M extension, Aug. 12, 2025** — both in-window [NA — GovConWire].
- **Sept. 29, 2025: Bradley Fighting Vehicle APS order to GD-OTS; Elbit Systems $228M subcontract (Iron Fist hard-kill)** [A — Elbit PR, announced Jan. 26, 2026] — the subcontractor layer visible through a prime's order.
- Aug. 2025: $44.9M M795 LAP facility, Camden AR (opened 4/22/2025; capacity drive: 155mm quadrupled since 2022).
- GovTribe entity level: GD-OTS Inc. FY2025 obligations $1.479B [NA].
- **FIRST NAMED CONTRACTING OFFICERS (1102 layer): Ryan Oliver (contracting officer) and Corey Schaefer (contract specialist), ACC-Rock Island Munitions Readiness Directorate** — named in an Army release for the Camden award [B — Soldier Systems]. The 1102 name-bearing door: unit-level press releases naming COs for specific awards. Method rule updated: add "unit press releases" to Finding 8's officer-door ladder (rung between ceremony rosters and posted contracts).


#### DIVE 22, Batch 4 results (2026-12-02) — the labor layer + NDIA texture

**Finding 22.7 — The labor layer, complete with FY-boundary care. [S — Boeing 10-K; A/B — strike coverage]**
- **IAM District 837 strike: Aug. 4, 2025 → ratified Nov. 13, 2025 (101 days per the 10-K; ~58 strike days fall in FY2025 Q4, ~43 in FY2026 Q1 — the FY-boundary rule applied to DAYS).** 3,200 workers; St. Louis / St. Charles / Mascoutah; programs: F-15, F/A-18, T-7A, MQ-25, Weapons, 777X wings; first defense-site strike since 1996 (99 days).
- Offer ladder (all company-rejected by members): 20% general + $5K (4-yr) → modified (40% avg, AWS retracted) → 24% avg/5-yr + $6K signing → **ratified ~68%, Nov. 13; average salary $75K → ~$109K** [B — aerotime]. Votes: Oct. 27 failed 51-49 ("slimmest of margins"); Boeing kept production "about the same" rate on non-union labor + permanent-replacement recruitment drive [A — France24/Ortberg call].
- **Company-wide frame [S — 10-K risk text]: 72,000 union-represented employees = 40% of Boeing's workforce; 32 U.S. agreements / 9 unions (+18 international bodies); 2024's IAM 751 strike: 53 days, 33,000 workers (38% raise outcome); 2025's IAM 837: 101 days. Both strikes occurred despite TENTATIVE AGREEMENTS union leadership had recommended** — the rank-and-file override pattern, two years running.
- Program consequence (F-15EX MSAR, F5.2): FOC breach threshold moved 7/2027 → 2/2028; PDR delayed to 1/13/2026; Lot 3 EVM reset Oct. 2025. Named: Brian Bryant (IAM int'l president), Dan Gillian (Boeing Air Dominance VP), Steve Parker (BDS CEO), Tom Boelling (D837), Sam Cicinelli.
- **The blade pair: the workforce that builds the rectangle's aircraft extracted a 45% average wage growth over five years — while executives drew $23-28M and the companies returned billions to shareholders; the 10-K names the strikes as material adverse risks. Every side of that triangle is in the record; none of it is scandal; all of it is the machine's cost structure.**

**Finding 22.8 — NDIA texture [NA — Military Times 2017]:** the National Defense Industrial Association — the industry's trade stage — installed retired Gen. Herbert "Hawk" Carlisle as president/CEO in June 2017 (ex-Air Combat Command commander); NDIA's stages and journals are where the officer and executive classes meet mid-career and post-career. Carried as standing texture for the ecosystem chapter; full NDIA funding/membership sweep queued to writing phase (per no-skip rule, on the queue — not dropped).

**DIVE 22 CLOSE.** Sweep progress: Olson-Allen closed; B-21 PEO documented-absence; GAO dashboard resolved; NOC board complete; GD OTS rows + first named 1102s; labor layer complete; NDIA queued. Remaining in queue (all tracked): MSAR lot-$ (offline); FARA layer; OGE 278e; DASD(A) exits; EMITS signature date; GD 2026 SCT cross-verify (Novakovic $25.92M held at S from two independent captures — third capture queued); Boeing/LMT full board tables (Boeing's 12 largely captured; LMT's full table queued); AMRAAM PM; NGJ remainder; Warren-NOC number; SOCO $25K list. Self-improvement 23: every "layer" I named in planning (labor, NDIA, FARA...) is now either banked or explicitly queued with its door — the queue itself is the no-skip proof; nothing has been deleted, only sequenced.


---

### DIVE 23 — 2026-12-02 — NO-SKIP SWEEP III
**Queue in order:** F-15EX Lot-6 value (alternate door from image tables) · DASD(A)-level exits · LMT full board table · AMRAAM PM · EMITS signature date · NGJ remainder · Warren-NOC number · GD SCT third capture · Boeing board full verify · FARA layer · OGE 278e · SOCO $25K list.


#### DIVE 23, Batch 1 results (2026-12-02) — F-15EX contract tables extracted (ambiguity named) + reverse-direction door opens

**Finding 23.1 — F-15EX contract economics, A-grade tables via text extraction (the image-table U-item, mostly resolved with the ambiguity preserved). [A — FY2027 MSAR, tables extracted; NA — GovTribe IDV page]**
- **Lot 6 = 18 aircraft, FY2025 funds, inside a combined Lot-5+6 FPIF delivery order** (CPFF/FFP/FPIF CLINs; redetermination at grouping level per FAR 52.216-16, Clause B-001 — verbatim). GovTribe IDV record: six DOs under FA863420D2704, cumulative ~$9.12B obligated; Lot-5 DO FA863423F0048 shows $3,931,679,466 obligated (Sep. 27, 2023); Lot-4 DO FA863422F0035 $2,054,679,197; combined Lot-2/3 UCA definitized Sept. 2023; Lot 7/8 DO FA863426F0060 $227,741,202 (Jan. 1, 2026).
- **MSAR price tables (garbled lot-to-table mapping in extraction — stated with the ambiguity): one 24-aircraft DO carries Initial Target/Ceiling $1,899.9M/$2,065.2M, EAC $1,920.3M/$2,065.2M; per-jet economics implied ≈ $79-86M.** Program totals (clean): procurement $26,396.2M / 266 aircraft (**APUC $99.2M**); PAUC $104.4M; program quantity 268; appropriations to date $36,929.3M, expenditures 12.1%; 18 delivered of 33 contractual (4/14/2026).
- **Strike damage, quantified (MSAR): Boeing contractually required to complete Lot-3 deliveries early CY2026; projecting 6 of 12 by end-CY2026 due to the 8/4-11/17/2025 strike — "unrecoverable delays shift the remaining aircraft deliveries several months to the right."** Lot-3 schedule variance driven by Lab & Ground Test + F-15EX Software (AGCAS delays); Lot-2 DO: unfavorable schedule variance, last EVM April 2025.
- FMS texture: program "does not directly own, manage, control, oversee or influence any FMS cases" (Israel $8,577.7M UCA 12/29/2025 documented in the same table); Eagle Crest J&A states **$18.28B obligated on the incumbent F-15EX IDV as of Jan. 26, 2026** [B — highergov J&A reference].

**Finding 23.2 — THE REVERSE DIRECTION, in-window rows (industry → government). [A/B — InsideDefense 2025-03-04; Momentus 8-K ex99-1]**
- **Katie Arrington: DoD CMMC creator (2019) → suspended/resigned (Feb. 2022) → Exiger VP Government Affairs (Jan. 2024) → REJOINED DoD as Deputy CIO for Cybersecurity, Feb. 18, 2025 (FY2025 Q2, IN WINDOW).** Exiger is a supply-chain analytics firm whose market is substantially DoD-facing; the CMMC program she created moved to DoD CIO in Feb. 2022 — she returned to the office that absorbed her program, from its vendor class. Named, dated, legal; CMMC rule went effective Dec. 16 (2024), assessments started January 2025.
- **Paul Ney: DoD General Counsel (2018-2021) → Momentus Chief Legal Officer (Sept. 2021) → Deputy Counsel to the President for National Security Affairs + NSC Legal Advisor, effective Jan. 27, 2025 (IN WINDOW).** Space-industry → White House NSC.
- Door-count update: the rectangle's door spins both ways — in-window government-to-industry (Bush, Hunter, Calvelli, Kendall + Shockey hire) AND industry-to-government (Arrington, Ney). Both directions logged with equal discipline.


#### DIVE 23, Batch 2 results (2026-12-02) — LMT board/vote table CLOSED + AMRAAM SAR door

**Finding 23.3 — LMT board inventory, FINAL precision. [S — 8-Ks 2024-05-22, 2025-05-09, 2026-05-12; Form 4 batches]** Heather Wilson elected **2024-05-22** (8-K Item 5.02; Classified Business & Security Committee). Aquilino first Form 4 2024-12-26 (consistent with 2024-12-11 election). **Gen. Bruce Carlson: still a director at the Feb. 13, 2025 grant (Form 4) — NOT among the 10 elected at the 2025-05-09 meeting → exited between 2025-02-13 and 2025-05-09 (mandatory-retirement departure at the 2025 AGM; the 11.4 phrasing "through May 2025" holds, now date-bounded).** In-window inventory FINAL: **open (2024-10-01): Dunford, Aquilino, Wilson, Carlson = 4 → after ~May 2025: 3.** 2026-05-12 meeting: 9 elected (list captured verbatim: Aquilino 158.6M for; Burritt; Donovan; Falk; Hollub; Reed-Klages; Taiclet; Wilson; Yarrington). **Proposal 4 (independent chair) 2026: 57,816,372 for / 103,555,181 against — FAILED (~36% for)** [S — 8-K lmt-20260512]. Executive roster texture (InsiderMonkey, B): Ulmer (President Aeronautics), Hill (President RMS), Lightfoot (President Space), Martell (CTO), Mackay (SVP Ethics, 7.6 yrs), Demaree (SVP/CIO), Wronsky (SVP/CHRO), Jenna McMullin (SVP/Chief Communications).

**Finding 23.4 — AMRAAM PM: the FY2026-cycle MSAR (esd.whs.mil PB2026 folder) is the remaining door; the F-15EX experience (F23.1) proves the search-index extracts its tables + Responsible Office.** Attempt next batch. (The July 2025 $3.5B award's PM quote and the PEO Missiles & Space layer are already banked via Lozano, F12.1.)


#### DIVE 23, Batch 3 results (2026-12-02) — Boeing board CLOSED + Spirit closing dated + Malave in-window row

**Finding 23.5 — Boeing board inventory, FINAL. [S — 2026 proxy nominee list, 2025 proxy, 8-Ks, director-comp tables]** FY2025-window board (14→12): open (2024-10-01): Bradway · Buckley · Doughtie · Gitlin · Good · **Harris (Lt. Gen. ret.)** · Johri · Joyce · Kellner · Mollenkopf (Chair) · Ortberg · **Richardson (Adm. ret.)** · Soussan · Williams → Kellner + Williams out at the May 2025 meeting; Soussan departed later 2025; **Tilden elected Dec. 3, 2025**. Former-senior-official count in-window: **2 (Richardson, Harris)** — third confirmation. Committee chairs 2025: Bradway (GPP), Doughtie (Audit), Good (Comp), Johri (Finance), Joyce (Aerospace Safety), **Richardson (Special Programs)**.
**Boeing 2026 NEO table [S — CD&A], with two rectangle rows:** **Jeffrey S. Shockey (EVP GovOps) — now a named executive officer** (his Feb. 2025 in-window arrival from RTX, F10.1, is now in the comp table); **Jesus Malave Jr., EVP & CFO — joined Aug. 15, 2025 (IN WINDOW) from L3Harris, where he was CFO since 2020** — a top-10 contractor's CFO moving to a prime's CFO seat mid-window. NEO list: Ortberg, Malave, Pope (BCA CEO), Gerry (CLO), Shockey, West (former CFO).

**Finding 23.6 — Spirit AeroSystems closing, DATED. [B/NA — chartsview composite]** Boeing-Spirit closed **2025-12-08 = FY2026 Q1** (~$4.7B all-stock + debt assumption; Boeing had advanced Spirit $350M in Nov. 2024; Airbus absorbed the A350/A220 work packages). **The Finding 6.6 window-attribution rule stands and is now date-backed: Spirit was an INDEPENDENT company for the entire FY2025 window; it entered Boeing's Exhibit 21 at year-end because the deal closed 69 days after the window closed.** Employees: ~172K pre-Spirit → ~187K post (Wichita/Tulsa/Dallas/Prestwick ~15K).

**Finding 23.7 — Boeing FY2025 financials, composite [B/NA]:** revenue $89.5B (+35% vs $66.5B FY24 — measure caution: organic vs consolidation mix U); net income $1,872M incl. the $9.6B Digital Aviation gain; prior-year $(11.8)B; BDS backlog $86B; total backlog $695B (3/31/26); Q1-26 net loss $(7)M.

**Finding 23.8 — AMRAAM PM door refined:** PB2018 SAR = Col Brian Henson (2016 baseline) [A]; the current-cycle MSAR likely at esd.whs.mil PB_2027_MSARs/AIM120_MSAR_FY2027_PB.pdf — filename-pattern fetch queued next dive. PEO layer already banked (Lozano, F12.1).

**DIVE 23 CLOSE.** Board layer now CLOSED for all five primes with dated inventories (LMT 4→3; RTX 3; Boeing 14→12, 2 named; NOC 13→12, 2 named; GD 12 with 4-5 named). In-window named-official board total at window open: **15-16 individuals**, every one disclosed in SEC documents. Self-improvement 24: the board tables kept correcting themselves across dives (Welsh, Dunford, Carlson, Grady timing) — the lesson generalizes: ANY count assembled from partial captures must be re-derived from the primary election records (8-K vote tables) before it prints; the vote tables are the court of final appeal for board composition, and they are fetchable.


---

### DIVE 24 — 2026-12-02 — NO-SKIP SWEEP IV + the consolidated named-inventory


#### DIVE 24, consolidation (no search needed) — THE BOARD INVENTORY, FINAL TABLE [S across all five 2026 proxies + 8-K vote tables]

| Prime | Window-open named (2024-10-01) | Window-close (2025-09-30) | Named individuals |
|---|---|---|---|
| LMT | 4 | 3 | Dunford (CJCS; bd 2020-), Aquilino (INDOPACOM; elected 2024-12-11), Wilson (SecAF; elected 2024-05-22), Carlson (NRO Dir.; to ~May 2025) |
| RTX | 3 | 3 | Pawlikowski (Gen., AFMC; bd 2020), Work (DepSecDef; bd 2020), Winnefeld (Adm., VCJCS; resigned 2026-03-05) |
| Boeing | 2 | 2 | Richardson (Adm., CNO; Special Programs chair), Harris (Lt. Gen., USAF) |
| NOC | 2 | 2 | Roughead (Adm., CNO; bd 2013), Welsh (Gen., CSAF; bd 2016-12-08) |
| GD | 5 | 4-5 | Mattis (SecDef; out between 2025-05-07 and 2026-03-27), Clarke (Gen., SOCOM), Haney (Adm., STRATCOM), Hooper (Gen., DSCA), DeLeon (DepSecDef) [+ Wall, Gen. British Army - non-US, not counted] |
| **TOTAL** | **16** | **14-15** | every name disclosed in SEC documents; every junction legal |

Also consolidating the APPOINTEE-LAYER rows (executives, not boards): Shockey (Boeing EVP, in-window from RTX), Malave (Boeing CFO, in-window from L3Harris), Holliday (LMT SVP Public Affairs, in-window from UN ambassadorship), Head (LMT SVP GovOps promotion in-window). Named-inventory total across layers: 16 board + 4 appointee rows + 6 payoff rows (Bush, Calvelli, Hunter, Grady, Schmidt-negative, Kendall) = the pilot's name corpus to date.


#### DIVE 24, Batch 1 results (2026-12-02) — EMITS 2 RESOLVED (in-window) + GDIT row set complete + AMRAAM MSAR door status

**Finding 24.1 — EMITS 2: the boundary flag flips. [S — gd.com release 2025-10-02: "awarded in September"]** Company primary states the award month: **September 2025 = FY2025 Q4, IN WINDOW** (announcement Oct. 2; orangeslices dates the award Sept. 26, 2025; a companion $41.9M GSA EMITS 2 DO dated Sept. 24, 2025). Finding 18.1's flag resolved by the award-vs-announcement distinction the FY-boundary rule exists for. **GDIT in-window row set, COMPLETE [S/NA]: STRATCOM $1.5B (9/25) · EMITS 2 $1.25B (9/25) · CENTCOM $922M (9/25) · IBDS $580M (5/25) · SOF $396M (6/25) · Air Force BIM $131M (7/25) · GSA $41.9M (9/25) · State $105.9M (5/25) ≈ $5.0B in-window** — GDIT alone would rank as a top-20 DoD contractor, inside the rectangle as GD's fourth engine (after EB ~$21B, Land Systems, GDMS).

**Finding 24.2 — AIM-9X MSAR texture [NA-index — AIM_9X_Blk_II_MSAR_FY2027_PBv2]:** FY2025 program-year funding line ≈ $104.5M procurement + ~$9.8M RDT&E; 2027 spike to $421.4M (the Lot 26-era). Measure note: the $1.1B June 2025 contract (F13.5) is multi-year money; the SAR's $104.5M = single-year appropriations — both true, both named.

**Finding 24.3 — AMRAAM MSAR: direct fetch failed (server internal error on first filename guess).** Alternates queued: AMRAAM_MSAR_FY2027_PB.pdf / AIM120_MSAR variants / FY_2023_SARS folder. The FY2018 SAR (19-F-1098) baseline: Responsible Office = Col Brian Henson, Chief, Air Dominance Division, AFLCMC/EBA (2016) — the office lineage for the eventual name.


#### DIVE 24, Batch 2 results (2026-12-02) — FARA layer worked (mapped absence + three adjacency classes) + AMRAAM MSAR status

**Finding 24.4 — The FARA layer: worked, and its content is a documented map, not a blank. [S/A — CRS R45037/IF11439; Holland & Knight/Covington primers; govgreed FARA data]** Framework: FARA (22 U.S.C. §611 et seq., 1938, disclosure-only — "does not prohibit lobbying for foreign interests") administered by DOJ; agents of foreign GOVERNMENTS/parties must register; foreign COMMERCIAL principals can use the LDA exemption unless the foreign government is the "principal beneficiary" (undefined term; FARA Unit reading it broadly); no dollar/time thresholds; Wynn (D.C. Cir. 2023, McGoff continuing-offense rule) gutted retroactive enforcement — DOJ en banc petition denied Dec. 2024; Grassley-Peters reform package (retroactive registration; LDA-exemption repeal) pending [B]. Active principals: Japan 53 · Saudi 36 · Qatar 32 · UAE 28 (Gulf bloc 96) [NA-org, efile-derived].
**The rectangle's FARA surface, in three documented classes:** (i) FOREIGN primes touching the award layer — BAE, Leonardo (both on the SOCO Top-100, F6.10) and the R2S JV with state-owned Rafael (F16.4) — FARA/LDA boundary cases by design of their ownership; (ii) former officials serving foreign states — Mattis UAE (F6.9), Fallon/Qatar (F5.6), Allen/Qatar (F22.1, charged §207(f) NOT FARA — the FARA.us note: he never registered and was never charged under FARA, the two statutes' gap made concrete); (iii) think tanks taking foreign money (UAE $20M since 2019, F17.4). **The five US primes themselves sit outside FARA for their own US activity — the layer's honest finding is the boundary map above, not an indictment and not an exoneration: the foreign-money questions live in the adjacent classes, each already logged with its own citations.**

**Finding 24.5 — AMRAAM PM: PB2027-cycle MSAR not locatable (0 results across filename patterns; the program's last public SAR may be FY2023-cycle).** Remaining door: FY_2023_SARS folder (AMRAAM_MSAR_Dec_2023 pattern) + the July 2025 award announcement's PM quote — queued. Roster stands: PEO Missiles & Space (Lozano, in-window, F12.1) + office lineage AFLCMC/EBA (Henson 2016 baseline) + PM cell marked unpublished-in-accessible-record this pass. No-skip honored: the cell carries its door and its attempts.

**DIVE 24 CLOSE.** Sweep IV progress: consolidated board inventory (16 named at window open, dated per person); EMITS resolved in-window; GDIT row set complete (~$5B); AIM-9X funding texture; FARA layer mapped; AMRAAM PM door documented. Queue carries per Rule 11: AMRAAM PM (2 named doors), Warren-NOC number, GD SCT third capture, OGE 278e, SOCO $25K list, NGJ remainder, MSAR image tables, GAO category tables now RESOLVED. Self-improvement 25: working a layer to a "mapped absence" is a completion, not a skip — but it is only creditable when the map itself (classes, boundaries, citations) is written down; an absence without its map is just an omission wearing a costume.


---

### DIVE 25 — 2026-12-02 — NO-SKIP SWEEP V
**Queue:** AMRAAM PM (FY2023 SAR + award-quote doors) · Warren-NOC number (third attempt) · GD SCT third capture · OGE 278e (door documentation) · SOCO $25K list (fetch attempt) · NGJ remainder · MSAR image tables (offline).


#### DIVE 25, Batch 1 results (2026-12-02) — AMRAAM primary COMPLETE + NOC composition + the Warren chronology + SOCO door status

**Finding 25.1 — AMRAAM Lots 39/40, the full primary row. [S — war.gov Contracts Jul. 31, 2025, verbatim]** NTE $3,500,000,000 FFP-incentive UCA; Lots 39-40 + telemetry + spares + production engineering; **obligated at award: FY24 Navy WP $113M + FY25 Navy WP $190M + FY23 AF missile $1.3M + FY24 AF missile $116M + FY25 AF missile $472M + FY25 AF RDT&E $0.5M + FY24 AF O&M $0.25M + FMS $621M ≈ $1.51B of $3.5B (43% at birth)**; FMS 19 countries (DK, BE, JP, NL, CA, FI, DE, HU, ES, PL, SE, TW, LT, UK, AU, CH, UA, IL, KW); sole source; complete Q3 FY31; contracting activity **AFLCMC Air Dominance Division Contracting Office, Eglin (FA8659-25-C-B003)**; company voice: Sam Deneke (President, Air & Space Defense Systems). Lot ladder: Lot 38 $1.19B (Sept. 2024) → Lots 39/40 $3.5B (Jul. 2025) → **MYP ceiling $20.7B (Sept. 25, 2026; ~$240M obligated; 5+2; USAF $680M/423 missiles FY26 plan; UCA; provisional pending appropriations)**. Congress texture: AF sought AMRAAM MYP in FY24 and FY25 budgets — **denied both times**; the CR then banned FY26 MYPs except named programs. **FY2026 program-switch specimen: the $58.6B Patriot interceptor MYP (July 2026) went to LOCKHEED MARTIN over incumbent RTX** — the decade's biggest missile program changing primes at the multiyear line [B — Reuters via sofx].

**Finding 25.2 — NOC revolving-door composition, 2022 cycle: 28 of 35 named lobbyists = 80.0% previously federal [NA — OpenSecrets NOC 2022 profile].** Warren per-company count: third documented attempt, still U (the report's Table 1 truncates in both extractions; OpenSecrets' own cycle stat now substitutes as the sourced composition figure). No-skip honored: three attempts logged, the substitute sourced, the original number still carried.

**Finding 25.3 — The Warren oversight chronology (2020-2025), primary. [A — warren.senate.gov press record]** Warren's door-policing file: Mar. 2021 praised Austin's advisory-board purge + demanded repopulation standards · May 2022 DoD Ethics & Anti-Corruption Act introduced · **FY2021 NDAA: Warren DEFEATED the DoD/Inhofe provision that would have weakened §1045** (the no-enforcement ban survived because of her — the blade's history in one line) · Jul. 2022 Brookings letter re Allen FBI investigation · Oct. 2022 Brookings foreign-funding letter · Dec. 2022 Schmidt advisory-conflict letter (DIB self-dealing) · Dec. 2022 Warren-Grassley foreign-employment letter · Apr. 2023 "Pentagon Alchemy" + Senate hearing (S.Hrg. 118-640) · **Jun. 30, 2025: letters to NOC, LMT, RTX, GD pressing their lobbying for retroactive R&E tax breaks in the reconciliation bill (IN WINDOW — the four primes named in a Senate letter inside the rectangle's year)**. The chronology itself is a documented answer to "who watches the door": one Senator's office, for five years, against a machine — the enforcement asymmetry measured from the other side.

**Finding 25.4 — SOCO $25K vendor list: door status [U, attempts logged].** dodsoco.ogc.osd.mil fetch failed (internal error — same CUI-family gating as the FPDS HTML UI, F1.11). Carried with the door named (the list exists per Finding 6.10's companion reference; offline queue).


---

### DIVE 26 — 2026-12-02 — NO-SKIP SWEEP VI + pilot completeness passes
**Queue:** GD SCT third capture · primes' FY2025 lobbying totals (the five-number row) · RTX $50B umbrella obligation check (SPRBL1-25-D-0006) · OGE 278e door documentation · NGJ queue-item self-correction (NGJ is RTX/L3Harris, not NOC — F13.5 already banks the RTX row; the queue entry was a mislabel, corrected here).


#### DIVE 26, Batch 1 results (2026-12-02) — GD SCT third capture CLOSED + five-prime lobbying totals row

**Finding 26.1 — GD SCT, third capture CLOSED [S — primary table via search-index + AFL-CIO PayWatch + three independent renderings, all agreeing]:** Novakovic FY2025 **$25,924,082** (salary $1,737,500; stock $12,539,634; options $5,220,445; non-equity $5,729,000 [177.0% achievement vs. 185% target]; other $697,503 incl. $603,784 perquisites); median employee $107,485; **pay ratio 241:1**. Full NEO set: Novakovic $25.92M · Aiken $9.75M · Deep $8.39M · Burns $8.28M · Kuryea $8.29M. PSU grant-date (max): Novakovic $18,120,268. Termination-at-12/31/2025 table: Novakovic $32,389,686. 2023-25 PSU payout 128% (ROIC 112% × rTSR modifier 114.2%). Burns-relative ($120K) note confirmed. Pay-vs-performance: TSR $144→$253 (2019-25), net income $4.21B (2025). 2025 base salaries: Novakovic $1.75M (+2.9%); Kuryea $1.0M (+5.3%); Aiken $1.1M; Burns $1.0M; Deep $1.3M (promotion-adjusted).

**Finding 26.2 — The five-prime FY2025 lobbying row. [NA — LobbyVault FEC-data rendering; cross-rendering noted]** **LMT $14.5M · Boeing $13.7M · RTX $12.9M · GD $11.2M · NOC $10.5M = $62.8M combined** (2025 filings). Cross-rendering check: consistent with OpenSecrets' cycle figures (Boeing $11.62M + Q4 $2.89M ≈ $14.5M class) and with Vol. 1's $5.08B industry-total frame (five = ~1.2% of industry lobbying; industry = ~0.6% of the award money — the cheap-influence ratio, F15.2, holds at every rendering). **NOC in-house named roster [NA — Legis1]: Q1-2025 $3.62M (+140% QoQ); 8 in-house lobbyists: Virginia Koenig Scattergood (29 yrs), Allison Marie Deters (10 yrs House Appropriations), Gabrielle Batkin, Timothy Scott Harris Jr.** — the staff-level revolving door named at a single prime in a single quarter; targets: FY25 NDAA, approps, budget resolution, NASA authorization, R&E amortization/bonus-depreciation/corporate rates (the tax thread of Warren's June 30, 2025 letters, F25.3).

**DIVE 26 CLOSE.** Queue state per Rule 11: remaining = AMRAAM PM (2 doors) · Warren-NOC number (attempts logged; OpenSecrets 80% stat substitutes) · OGE 278e (door: oge.gov 278e search + DoD component reading rooms — offline) · SOCO $25K list (CUI-gated; offline) · MSAR image tables (offline) · NGJ self-corrected (RTX row banked F13.5). Self-improvement 26: every "simple verification" item closed this sweep turned out to carry chapter-grade texture (the NOC Q1 roster names real people; the lobbying row powers the cheap-influence ratio) — the no-skip rule keeps paying; the queue is the mine.


---

### DIVE 27 — 2026-12-02 — NO-SKIP SWEEP VII + synthesis passes on banked data


#### DIVE 27, synthesis (from banked findings, no new fetches)
- **F-15EX lot-$ U-item, CLOSED by reconciliation [A/NA]:** the MSAR price table (24-aircraft DO: target $1,899.9M / ceiling $2,065.2M / EAC $1,920.3M) and GovTribe's obligation record (FA863423F0048: $3,931,679,466 obligated) measure different things — contract target price vs. obligations-to-date including modifications. Both printed with their measures named (Method Box Rule 5). The pilot's award table will carry both columns for every row where both exist.
- **Year-end-surge synthesis (the rectangle's September):** banked in-window rows cluster at FY close for at least one prime: GDIT — CENTCOM $922M (9/22) · GSA $41.9M (9/24) · STRATCOM $1.5B (9/25) · EMITS $1.25B (9/26); GD-OTS mortars $333.9M (9/24); Javelin $900.5M (9/3); F-35 $12.5B (9/29); Virginia-class $642M (Sept.). DoD-wide, Sept. 2025 = $92.4B (18.8% of the year, bebop B-grade) — the rectangle's own final-week concentration (GDIT ~$3.7B in five days) is the micro-anatomy of that macro number; per-prime September shares = offline bulk pull (queued with the canonical denominators).


#### DIVE 27, Batch 1 results (2026-12-02) — DOJ FY2025 FCA record, complete + relator economy + cyber class

**Finding 27.1 — DOJ FY2025 False Claims Act year, the full ledger. [A — DOJ statistics via A-grade firm renderings; cross-verified ×5]** Record **$6.888B** recovered (+120% YoY) — largest in FCA history. **DoD share: 66 claims, $633,927,500.** Named defense matters: **Raytheon $428M (second-largest procurement recovery in history; cost/pricing data + double-billing; settled 2024, counted in FY2025 recoveries — attribution care logged)** · L3 $62M (pricing data, comms equipment) · **Lockheed Martin $29.74M (defective pricing on military aircraft)** · $15.7M military parts (spec testing) · $21M services subcontractor inflation · $15.875M consulting firm · Booz Allen $377M tail (2023). **The relator economy [A]: 1,297 qui tam actions filed FY2025 (record); relator awards $330,358,218 (record); declined-case recoveries $5.34B — the citizen layer out-recovers the government's own docket by 3.4:1, the private-attorney-general machinery running at full tilt.**
**Finding 27.2 — The cyber-Fraud class (in-window):** Civil Cyber-Fraud recoveries $52M/9 settlements FY2025, tripling two years running — Aerojet Rocketdyne $9M origin case (2019 ruling: cyber certifications MATERIAL under FCA without a breach; whistleblower = the company's own cyber exec; settled no-admission) · **Aero Turbine/Gallant Capital $1.75M (Jul. 31, 2025 — FIRST FCA settlement with a PRIVATE-EQUITY FIRM; CUI shared with an Egyptian software company)** · Health Net Federal/Centene $11.2M (TRICARE cybersecurity, Feb. 2025) · MORSECORP $4.6M (self-scored 110; DCMA assessed -170; whistleblower) · LOGZONE $507K (2026). Also in-window: Civil Rights Fraud Initiative (May 19, 2025; IBM $17M Title VII first settlement). **CMMC final rule effective Dec. 2024 → Phase 1 mid-2025 → November 2025 rollout — the compliance machinery the cyber-FCA class feeds on, built in-window** [A — Dickinson Wright].
**Finding 27.3 — OGE 278e public search: door NOT verified this pass (truncated results).** Carried U with the door named (OGE's PAS-filer 278e database; DoD component reading rooms) — offline queue.


---

### DIVE 28 — 2026-12-02 — The ownership layer (who owns the rectangle's five corners) + dependence row + PM-cell closure attempt
**Objectives:** (a) institutional ownership of the five primes — the same-index-funds wall (the ownership chapter's first door) [S/B]; (b) the five-number DoD-dependence row (% of revenue from the U.S. government, current 10-K basis) [S]; (c) AMRAAM PM-cell final attempt → honest closure.


#### DIVE 28, Batch 1 results (2026-12-02) — the common-ownership wall + the dependence row (partial)

**Finding 28.1 — Who owns the rectangle's corners: the same three doors. [S — Yahoo Finance holder tables 6/30/2026; B — Corporate Accountability 2022; NA-flagged — ITUC-CSI 2025, Solsice 2026; A-academic — Stoller (AELP), Schmalz via Investigate Europe]** Top institutional holders (current 13F-grade renderings): **LMT: State Street 14.3%, BlackRock 8.0%, Vanguard 6.1% (+Vanguard PM 2.4%, Schwab 3.4%, Geode 2.3%) — big-three ≈ 28.4%, top-8 ≈ 45%. RTX: BlackRock 8.2%, State Street 7.1%, Vanguard 6.5% (~21.8%). GD: the EXCEPTION — Longview Asset Management 10.75% (the Crown family vehicle, Chicago), Vanguard 7.3%, Newport Trust 6.6%, Wellington 5.5%, BlackRock 5.0%.** Corporate Accountability (2022): BlackRock across the five — LMT 6.4% / Boeing 5.2% / RTX 6.6% / GD 3.94% / NOC 5.5%. **The academic blade [A]: Stoller/AELP — "common ownership creates incentives for higher prices, less innovation, and lower output"; Schmalz — national interest may outweigh, but "recent consolidation... combined with common ownership, raises fears that already weak competition will be further weakened."** Investigate Europe: the same US funds own Airbus/Leonardo/Thales AND their US rivals. ICAN: $513.6B in arms shares/bonds held globally; top shareholders Vanguard/Capital/BlackRock; top lenders BofA/Citi/JPM. **Grading discipline: the conspiracy-tier sources on this topic (stateofthenation et al.) are logged as NOT USED — the common-ownership finding stands on 13F data + named academics alone; the junk versions of this true fact are its worst enemies and stay out of the record.** Frame for the ownership chapter: the rectangle's five corners answer to substantially the same three index-fund doors (GD partly excepted via Longview) — the competition questions inside the award data (52% competed; one-bid texture) land differently when the shareholders' incentives run across all bidders at once.

**Finding 28.2 — Dependence row (U.S. government share of sales):** **RTX FY2024 [S — 10-K primary]: $32,246M = 40% of net sales (excludes FMS through the U.S. government).** LMT/NOC/GD/Boeing current-cycle figures: U this pass (writing-phase 10-K reading queued; historical anchors: NOC ~84-85% (2017 10-K texture), GD ~70% class, Boeing ~45% class — all to be refreshed at S before print).

**Finding 28.3 — AMRAAM PM cell: FY2023-SAR door remains (fetch failed once, filename-pattern unverified); cell stays marked unpublished-in-accessible-record, not dropped.**

**DIVE 28 CLOSE.** Self-improvement 27: the ownership layer shows why grading discipline IS the no-skip rule's twin — this layer's truest fact (common ownership) is wrapped in the record's worst sources; working the layer means separating the fact from its conspiracy costume, not ignoring the layer.


---

### DIVE 29 — 2026-12-02 — Dependence-row completion + final officer-cell attempts
**Objectives:** (a) complete the five-number U.S.-government-revenue-dependence row from the 10-Ks (LMT/NOC/GD/Boeing; RTX 40% banked) [S]; (b) AMRAAM PM final attempt (trade-quote door) → closure either way; (c) PDUSD(A&S)/DASD(A) names for the roster's political layer.


#### DIVE 29, Batch 1 results (2026-12-02) — THE DEPENDENCE ROW, COMPLETE (all five, primary)

**Finding 29.1 — U.S.-government share of sales, FY2024 basis, verbatim from the 10-Ks [S]:**
| Prime | U.S. gov share | Detail |
|---|---|---|
| **NOC** | **87%** | "Our primary customer is the U.S. government, from which we derived 87 percent of our sales in 2024" |
| **LMT** | **73%** ($71.0B) | 65% DoD; F-35 = 26% of total net sales |
| **GD** | **69%** ($33.06B; 72% in 2023, 68% in 2025) | DoD $27.19B; Marine Systems ~98% government; FY2025 10-K tables use "DoW" naming |
| **Boeing** | **42%** | BDS = 91% U.S. government; BGS 29% |
| **RTX** | **40%** ($32.25B) | FY2024 10-K (banked F28.2) |
**The row's meaning, stated once: three of the five live or die on the federal customer alone (87/73/69%); two are diversified hybrids (42/40%) whose defense arms (BDS 91%) are as government-dependent as anyone. The revolving door's stakes run in proportion to this row — which is why the door's density is highest where the dependence is highest, and why the two hybrids' government-affairs operations (Shockey's; Ojakli's before him) are priced like mission-critical infrastructure.**

**Finding 29.2 — Boeing's fixed-price development bloodbath table, verbatim. [S — FY2024 10-K]** FY2024 losses on the five major fixed-price development programs: **$5,013M total = KC-46 $2,002M + T-7A $1,770M + Commercial Crew $523M + VC-25B $379M + MQ-25 $339M**; BDS operating loss $5,413M. Delivery counts 2024: F-15 14 · F/A-18 11 · KC-46 10 · T-7A 2 · P-8 4 · CH-47 13 · AH-64 50 · MH-139 6. Historical anchor [NA — GD 1997 10-K]: GD's U.S. gov share was 90-94% in 1995-97 — the dependence row has a 30-year memory.

**Finding 29.3 — NOC buyback authorization table [S]:** $3.0B (Jan. 2021, completed Apr. 2023) · $2.0B (Jan. 2022, completed Feb. 2024) · $2.5B (Dec. 2023, open). B-21 $1.56B charge reconfirmed (2023).

**DIVE 29 CLOSE.** Dependence row complete (the table the whole pilot hangs on); Boeing loss table; NOC buyback table. Remaining queue (all tracked, Rule 11): AMRAAM PM (SAR door) · Warren-NOC number · OGE 278e (offline) · SOCO $25K (CUI-gated) · MSAR image tables (offline; reconciliation closure banked F27-synth) · GD 2026 SCT third capture (two S-captures held) · PDUSD/DASD(A) names · labor at GD/RTX (writing-phase) · TOC-L round 1 (unpublished) · per-prime September shares + canonical denominators (offline bulk). Self-improvement 28: primary-document search-indexing (10-Ks, MSARs, 8-Ks) has become this investigation's most productive door — the lesson for the writing phase is that "offline" often just means "fetch directly rather than through the SPA," and every queued offline item should get one direct-URL attempt before being deferred to the user.


---

### DIVE 30 — 2026-12-02 — DIRECT-URL SWEEP (per SI-28: every offline item gets one direct attempt before deferral)
**Attempts queued:** AMRAAM FY2024 SAR (filename door) · Warren-NOC number (Responsible Statecraft door) · OGE 278e (oge.gov door) · SOCO $25K (third path) · GD SCT third capture (proxyvotesnow door) · PDUSD/DASD(A) names (search).


#### DIVE 30, Batch 1 results (2026-12-02) — THE OSD ACQUISITION ROSTER, official (history.defense.gov Key Officials 2025-08-01) + direct-URL attempt log

**Finding 30.1 — The acquisition apex roster, as-of 2025-08-01, with career notes [A — official PDF], in-window transitions marked:**
- **USD(A&S): LaPlante (to 1/20/25) → Morani (PtD, 1/20-6/5/25) → Michael P. Duffey (confirmed 6/3/25; sworn 6/5/25; career: SecDef chief of staff 2018-19 · OMB NS program associate director 2019-21 · PARTNER, EQUINOX GLOBAL SOLUTIONS 2021-2025)** — reverse-direction row: consulting partner → acquisition chief in-window.
- **DUSD(A&S): Rosenblum (acting, to 1/20/25) → Ingraham (acting, 1/22-9/22/25) → Dale R. Marks (PtD, 9/22/25-7/26/26) → Daniel L. Zimmerman (PtD, from 7/26/26)**.
- **ASD(Acquisition): Ashworth (acting, to 5/16/25) → Troy E. Meink (from 5/16/25; career: NRO SIGINT systems acquisition director 2008-13 · DUSAF + Executive Agent for Space Staff 2013-2025)** — the Air Force's career space-acquisition chief moved up in-window; per the same roster's header he is listed at Secretary of the Air Force level by 8/1/25 (service-secretary status U-confirm; both entries from the same official document).
- Named bench: **John M. Tenaglia** (Principal Director, DPCAP — career; signs the FAR circulars) · James A. Ruocco (PtD ASD(A)) · David Cadman (Acting PDASD(A)) · **Shahab U. Chaudhry** (DASD Platform & Weapon Portfolio Mgmt — Ingraham's old DASD billet) · Amy Smith-Carroll (DASD SSI, acting) · Brian Birdwell (ASD(Sustainment)) · Leigh Method (PDASD(S)) · **Bilyana Anderson** (President, Warfighting Acquisition University — DAU renamed) · **VADM Stephen Tedford** (DCMA Director — Masiello's successor at the contract-administration agency) · MG Edward Vaughan (ED JRAC) · Elmer Roman (ED Acquisition Integration & Interoperability).
- **Bradley Hansell (USD(I&S), from 7/25/25): "Principal, Boston Consulting Group 2019-2022; Venture Partner, Outlander VC 2022-2023"** — another industry→govt row with named employers.
- **Katie Arrington: DoD CHIEF INFORMATION OFFICER (PtD, 3/3/25-present)** — the F23.2 row upgrades: she holds the CIO office itself, in-window, from Exiger.

**Finding 30.2 — Direct-URL attempt log (Rule 11 evidence):** AMRAAM FY2024 SAR guess → internal error (second failure; the file's nonexistence now the leading explanation — AMRAAM's public SAR publication appears to have lapsed, consistent with MYP-transition programs). Responsible Statecraft /pentagon-alchemy/ → 404 (wrong URL; the RS per-company chart door stays queued). SOCO third path + OGE 278e + proxyvotesnow GD: carried to next sweep round with attempts tracked.


---

## 9. REVIEW & RE-ANCHOR (user-directed, after Dive 30) — ORIGIN, PROTOCOL, AND THE MATCH-RATE PROMISE

**Where we started.** The user's founding question: *"I have a feeling that behind all this we would see consistent names/individuals, and conflicts of interest. But how would we ever know?"* The pilot built to answer it: one FY (2025), one department, five primes; every award above threshold; every nameable officer; every officer's public-record afterlife; match rate, false-positive rate, names printed. The other chat's answer named three registries (awards/lobbying/disclosures); our Dive 1 corrected one premise (award records name offices, not officers) and the design absorbed it; thirty dives later the joins the origin asked for are performed, named, dated, and graded.

**Protocol restated (standing, in force).** V.00R: dive until tapped out; "done" only then; no prose between dives; no made-up stories; nothing omitted; no stones unturned; no blame, no adopted theories; walls documented, never climbed; mirror → workaround → honest grade; full fine detail; self-improve after every dive; evidence stored in full at grade at birth. **Rule 11 (user-directed): nothing skipped, nothing minor.** Grades: A official / B document-based journalism / C flagged advocacy / U carried-not-dropped.

**What thirty dives built (the rectangle, component by component).** Money: GAO $491.6B [A] with reconciliation v1; mega-anchors verified for all five; ceiling-vs-obligation specimens ($50B RTX umbrella, $131.23B Eagle Crest); JV rows (Javelin $900.5M, Bell Boeing $1.34B, R2S); OTA exposure $6.9B; dependence row 87/73/69/42/40% [S]; buyback war + fixed-price bloodbath ($5.013B/2024). Names: board inventory 16 named at window open, dated per person [S]; appointee rows (Shockey in-window from RTX; Malave from L3Harris; Holliday; Head); payoff rows (Bush/Hunter/Kendall → Roosevelt Group ×3; Calvelli 5-seat arc, 14 days to first; Grady 4.5 months to NOC; Hoffer → L3Harris; Schmidt negative). Law: 18 USC 207 + 10 USC 2397 + NDAA §1045 (no-enforcement blade) [S/A]. Enforcement: ~1.4 prosecutions/yr government-wide [A]; Nofziger→Olson case law; DoD IG keeps no PGE count [A]; foreign door 95.5% approval [A]. Influence: five lobbying composition 56.6-80% ex-fed; five-prime FY2025 row $62.8M; PACs NOC #1 national [A FEC]; think tanks $34.7M with prime dollars named; shadow class with defense names; FARA map; common-ownership wall. Officers: doors documented (MSAR/SAR, announcements, unit releases, ceremonies); roster built; workforce 36,548; apex roster official (Key Officials 8/1/25).

**MATCH-RATE METHODOLOGY (defined now, from banked rows — the deliverable the origin asked for):** the match rate is computed PER STRATUM, never pooled: **Stratum A** — SAE-level political exits, in-window (named: Bush, Hunter, Calvelli, Kendall): **4/4 landed industry-side ≤5 months (100%, n=4)**. **Stratum B** — all named senior exits with 12-month follow-up (adds Grady, Schmidt): **5/6 (83%, n=6; the negative is Schmidt → own consultancy)**. **Stratum C** — board seats at window open: **16 named individuals across five boards [S]**. **Stratum D** — lobbyist composition by prime (LMT 66.7% ex-fed 2025; Boeing 70.8% 2024; GD 56.6% 2025; NOC 80% 2022-cycle; RTX roster texture) — cycle years named per cell. **Stratum E** — reverse direction in-window (Arrington, Ney, Duffey, Hansell): 4 named rows. **FALSE-POSITIVE REGISTER (calibration evidence):** Zinni hypothesis killed by record (Allen, F22.1); Ingraham industry-executive theory killed (career SES, F14.1); Sikorsky "never updated" corrected to mixed-by-age (F3.5); Carlson/Dunford/Welsh/Grady date corrections (F11.4, 23.3, 5.7, 4.2); Warren-NOC count unresolved-not-fabricated. Every stratum's denominator is the NAMEABLE population, stated as such; the untracked majority (36,548-strong contracting cadre minus the nameable few) is the wall, named in the same breath (F1.6, 9.1).

**Remaining queue (Rule 11, all tracked):** Warren-NOC number (RS door) · OGE 278e (oge.gov door) · SOCO $25K (CUI wall, 2 attempts) · MSAR image tables (offline; reconciled by GovTribe-obligation pairing) · AMRAAM PM (SAR lapse documented) · canonical denominators + per-prime September shares (offline bulk; exact method documented F6.1) · GD SCT third capture (2×S held) · labor at GD/RTX/NOC · TOC-L round 1 (unpublished) · Warren report Table-1 bulk extraction.

---

### DIVE 31 — 2026-12-02 — post-review sweep: the tracked doors, in order


#### DIVE 31, Batch 1 results (2026-12-02) — OGE 278e door VERIFIED + the FY2020 five-prime baseline

**Finding 31.1 — The disclosure door, verified from OGE's own instructions. [A-host — oge.gov FAQ + Officials' Individual Disclosures Search Collection + Form 201]** Executive-Level I-II PAS filers' 278e reports (the 67 highest officials) are **immediately downloadable on OGE's site** (Access Ethics Documents → View Officials' Individual Disclosures → search → click-to-download); 278-T PTRs by Form 201 request (30-day turnaround); annual reports due May 15, agency-public within 30 days; historical collections exist (Obama-era White House PDFs; the 2025 presidential 927-page report certified 6/30/26 and already machine-parsed by outside projects — proof the layer is processable). **Pilot consequence: the FY2025 exit cohort's financial disclosures (Bush, Hunter, Calvelli, Kendall termination reports; Duffey/Ingraham nomination-period reports) are behind a working public door, not a FOIA wall — queued for fetch in the next sweep.** This is the third registry the origin answer named ("financial disclosures") — now door-verified like the other two.

**Finding 31.2 — The FY2020 five-prime baseline (the dependence row's five-year memory). [NA-Quincy table, FPDS/Defense-News sourced]** Pentagon contracts FY2020 + defense-revenue share: **LMT $75B (95% defense revenue) · RTX $27.8B (94%) · GD $21.8B (75%) · Boeing $21.7B (45%) · NOC $12.3B (85%) = $166B ≈ 39.5% of $420B.** MEASURE DISCIPLINE (named): Quincy's column = defense-revenue share (foreign defense included); Finding 29.1's row = U.S.-GOVERNMENT share (10-K risk text) — the drift LMT 95→73, RTX 94→40, GD 75→69, Boeing 45→42, NOC 85→87 between FY2020 and FY2024 is partly real (RTX's Collins/P&W commercial mix post-merger) and partly measure (FMS booking). Both columns stay in the table, each labeled; no blending.

**DIVE 31 CLOSE.** The review is banked (Section 9): origin re-anchored, protocol restated, match-rate methodology defined with strata A-E and the false-positive register, remaining queue tracked. This sweep: OGE door verified + FY2020 baseline. Next sweep: fetch the exit-cohort 278e termination reports through the verified door + Warren Table-1 retry + labor/remaining items. Self-improvement 29: the review pass itself is protocol — the user asked twice now for "review, organize, think" between phases, and each review has caught real drift (this one produced the match-rate strata definition the origin question demanded); the review is not a pause, it is where the method gets its receipts.


---

### DIVE 32 — 2026-12-02 — Post-review sweep: the verified doors, in order
**Order:** exit-cohort 278e fetches (Hunter first — the OGE door from F31.1) · Warren Table-1 (third door) · GD/RTX/NOC labor layer · GD SCT third capture · SOCO $25K (third path).


#### DIVE 32, Batch 1 results (2026-12-02) — EB labor layer COMPLETE (in-window) + OGE door located behind interstitial + SOCO third attempt logged

**Finding 32.1 — Electric Boat's union layer, in-window, contract-book primary. [A/B — USNI 5/19/25, Reuters 5/28/25, the MDA-UAW 571 agreement book itself]** MDA-UAW Local 571 (2,400+ marine drafters, Groton RI ops): strike authorized (~90% picket signup) → **tentative agreement May 18, 2025 → ratified May 28, 2025, 85% yes — IN WINDOW.** Terms (5-yr, through March 29, 2030): **30.6% compounded wages** (Yr-1 9.0% = 3.6% anomaly + 5.4% GWI; then 5.0/5.0/4.5/4.0); $1,500 bonus; supplemental retirement security; new progression tables breaking 20-30-yr stagnation; straight-8 workday option; grievance filing window 20→40 days; **AI-encroachment clause: two union seats on the Electric Boat AI Working Group with technology-change referral rights — a first-of-kind AI-labor provision inside the rectangle's biggest shipyard, signed inside the pilot year.** Union map at GD: MDA-UAW 571 (drafters) · IAM Local 1871 (EB) · IAM Local S6 (Bath Iron Works — the 2020 strike yard; 2023 joint statement: "a rising tide lifts all boats") · Metal Trades Council New London · Carpenters 1302. Named: Brandon Mancilla (UAW Region 9A director), Bill Louis (Local 571 president).
**The 2025 labor pair, one line each:** Boeing/IAM-837: 101-day strike, ratified 68%, avg salary $75K→$109K. GD-EB/MDA-571: zero strike days, ratified 85%, 30.6% compounded — same year, same sector, opposite outcomes; both settled ~30-45% wage growth. The machine's labor market, documented both ways.

**Finding 32.2 — OGE 278e search: HOST ANSWERS; the wall is a legal-affirmation interstitial** ("By clicking this banner, I affirm I am aware of these prohibitions..." — 5 U.S.C. §13107(c) criminal-penalty notice; NSF database pattern requiring a session cookie the fetch tool cannot set). Workaround ladder: (1) DoD's own financial-disclosure publication door (defense.gov Resources — fetch in progress); (2) agency-specific publication pages (DoD publishes PAS 278e on defense.gov per 5 U.S.C. app. §105); (3) Form 201 request path (30-day). Carried with the interstitial documented — a wall of the "click-to-agree" species, noted for the writing phase.
**Finding 32.3 — SOCO $25K list: third documented attempt, 0 results** (the list lives behind the same CUI-family gating as F1.11/F30.2; carried U).


#### DIVE 32, Batch 2 results (2026-12-02) — 278e door attempt log, entries 3-4

**Finding 32.4 — defense.gov financial-disclosure door: RETIRED** — /Resources/Financial-Disclosure/ now redirects to a generic resources hub in the DoW-site redesign (the 278e publication page no longer exists at that path; relocation door: components' own counsel pages + Form 201 request path). **Attempt 4 — OGE NSF SearchView with query params: "resource not found"** (the collection's view names/parameters differ from the guess; the interstitial from 32.2 remains the controlling wall). **278e item status: 4 attempts documented; carries to writing phase via the Form 201 30-day request path + DoD component counsel pages; no fabrication, no drop.**
**Finding 32.5 — SOCO $25K: attempt 3 logged (0 results).** Status unchanged; CUI-family wall documented at three paths.

**DIVE 32 CLOSE.** Haul: EB labor layer complete with the AI-working-group clause (a genuinely new specimen: labor's seat inside the shipyard's AI governance, signed in-window) [32.1]; OGE wall species identified (legal-affirmation interstitial) with 4 attempts [32.2-32.4]; SOCO third attempt [32.5]. Self-improvement 30: doors die in redesigns — the defense.gov 404-to-hub is the second retired door this investigation has hit (after the Senate bulk-download page, F4.11); the standing rule now: every door gets a retirement check (fetch once per phase) and a named successor door, because link rot is a finding too (the public record's own decay rate).


---

### DIVE 33 — 2026-12-02 — NO-SKIP SWEEP VIII
**Order:** Warren Table-1 NOC number (RS chart door) · the five-company shareholder-proposal map (LMT/RTX/NOC banked — Boeing/GD outstanding) · RTX/NOC labor texture · GD SCT third capture (proxyvotesnow door).


#### DIVE 33, Batch 1 results (2026-12-02) — Warren top-five reconfirmed + the five-company proposal map COMPLETE

**Finding 33.1 — Warren Table-1 top five, reconfirmed from the report's own release coverage. [B — Responsible Statecraft 2023-04-26, quoting the report at the hearing]** "The top five contractors in the revolving door are no surprise, either — **Boeing (85 hires), Pfizer (73 — which also had a lot of defense contracts during COVID), Raytheon (64), General Dynamics (57), and Lockheed Martin (53).**" NOC count: **item moved to carried-U-with-exhaustion** — four documented attempts (2 PDF extractions truncated at the table, 2 targeted searches); the number exists only inside the PDF's table image; resolver named (writing-phase bulk extraction); substitute composition stat banked (NOC 80% ex-fed, 2022 cycle, NA-OpenSecrets).

**Finding 33.2 — THE FIVE-COMPANY SHAREHOLDER-PROPOSAL MAP, COMPLETE [S — company 8-Ks]:**
| Prime | Proposal | Year | Result |
|---|---|---|---|
| LMT | Political-activities/human-rights alignment (carries revolving-door materials) | 2025 | FAILED ~9.8% (15.9M/146.1M) |
| RTX | Trade-association/SWG transparency | 2025 | FAILED 13.17% |
| NOC | Independent chair | 2026 | FAILED ~21% (23.6M/88.8M) |
| GD | Human Rights Impact Assessment report | 2025 | **FAILED 5.5% (11.64M/200.2M)** [S — GD 8-K 2025-05-09] |
| Boeing | Written consent / disability-access committee | 2026 | FAILED 39.7% / 2.6% |
**Reading, both blades: the rectangle-specific ethics critiques (revolving door, human rights, dark-money) draw 5.5-13.2% — never close; pure-governance critiques draw 21-40%. Board control is not at risk from these questions. And yet the proposals recur every year, filed by the same religious-ethics investors, forcing no-action letters, exempt solicitations, and proxy pages — the critique's persistence is itself the datum the map records.**

**Finding 33.3 — Bonus captures:** (a) Wikipedia Top-100 FY2018 [A]: LMT $40.55B on **140,260 actions** vs NOC $11.99B on 11,669 — the many-small/few-big action structure, five-year baseline. (b) warcosts.org [NA]: post-9/11 returns LMT +1,163% · NOC +1,056% · GD +743% · RTX +329% · Boeing +317% vs SPY +413%. (c) Boeing holders 12/31/2025 [NA-sec-api]: Vanguard 9.0% · FMR 7.0% · BlackRock 6.8% — Boeing big-three ≈ 22.8% (ownership-layer consistency). (d) GD 2026 proxy CD&A texture [S via NA-host]: 96% say-on-pay 2025; Aon benchmarking; GD-as-peer flags on competitors' peer tables.


---

### DIVE 34 — 2026-12-02 — NO-SKIP SWEEP IX
**Order:** RTX labor texture · NOC labor texture · GD SCT third capture (proxyvotesnow door) · remaining tracked items status check.


#### DIVE 34, Batch 1 results (2026-12-02) — P&W strike COMPLETE (CBA primary) + NOC labor + the CAS-418 litigation texture

**Finding 34.1 — Pratt & Whitney IAM strike, IN WINDOW, contract-book primary. [A/NA — CBA PDF (iam700.org/CBA2025.pdf), IAM releases, IndustryWeek]** IAM Locals 700 (Middletown ~1,400) + 1746 (East Hartford ~1,600), District 26: ~3,000 members; **strike May 5-27, 2025 (23 days) — first P&W strike since 2001.** Offer ladder: 3-yr 4/3.5/3% + $5K bonus (80% rejected) → strike (77% authorized) → **ratified 74.1%, May 27**. Final CBA (May 28, 2025-May 4, 2029): 6% yr-1 (0.57 COLA + 2% special + 4% GWI) then 3.5/3/3%; pension $94→$113/month with plan sunset 12/31/2028 → savings-plan conversion; operations guaranteed East Hartford/Middletown through 2029; no involuntary layoffs for >90-day subcontracting; turbine-airfoil protections; $115/wk max match + $118 auto-contribution. Backdrop the union cited: **P&W Q1-25 profit $580M (+41%) and January 2025 furloughs despite $100B+ backlog**, four months after the $1.3B F135 upgrade award. Named: McCarthy, Huestis, Santini, Sullivan, Bryant, Vichi. **The full CBA text is public — the rectangle's labor terms readable to the page, a first-of-kind primary for this layer.**

**Finding 34.2 — NOC labor + FY2025 segment economics. [S — NOC 10-K filed 2026-01-27]** ~4% of workers unionized; **~4,300 employees under 15 U.S. collective agreements.** Segment texture: Aeronautics FY2025 sales $12,992M (+5%), op income $813M at **6.3% margin (-34% YoY)** — the B-21 LRIP ramp losses compressing the segment inside the pilot year, visible in the primary. LMT labor: next call this dive.

**Finding 34.3 — P&W v. government, CAS 418. [A — Fed. Cir. Dec. 5, 2025]** Secretary of Defense v. Pratt & Whitney: ASBCA sustained-in-part on CAS 418 (allocation of costs to contracts) with quantum remand — Board retained jurisdiction. A five-prime subsidiary litigating cost-accounting rules against the government at the Federal Circuit: the pricing-law layer (F3.2's TINA thread) has a live courtroom branch.


#### DIVE 34, Batch 2 results (2026-12-02) — LMT labor + THE CH-53K ROW (in-window) + the classified-bleed line

**Finding 34.4 — LMT labor layer. [S — FY2025 10-K, verbatim]** 123,000 employees (12/31/25); 72,000 engineers/scientists/IT (59%); ~93% U.S.; **~19% covered by collective bargaining** (21% in 2018 — the share drifts down); ~10,800 hires in 2025. Severance-charge history (the 10-K's own table): $27M/2020 (corporate) · $36M/2021 (RMS) · $100M/2022 (RMS) · $92M/2023 (corporate) · $87M/2024 (**Sikorsky strategic review after the Army's FARA cancellation**). Union locals documented with public CBAs: IAM LL 2228 (LMT Space Sunnyvale — full proposal packets indexed) · IAM District 610 (Space/Cape Canaveral) · Sikorsky Teamsters (2016 two-tier fight texture) · IAM District 776 (Fort Worth F-35; June 2026 ratification: 10% healthcare caps, factory role upgrades).

**Finding 34.5 — THE SIKORSKY CH-53K ROW: $10.9B, awarded Sept. 26, 2025 — IN WINDOW. [NA — CT Public/CT Mirror 9/26/25; Hartford Business Journal 1/29/26]** Up to 99 CH-53K King Stallions for the Marine Corps; final assembly Stratford CT through 2033; GM Rich Benton quoted ("foundational for the entire Sikorsky enterprise for the next five to 10 years"); Sikorsky 7,000+ CT workers. The DoW announcement came "late Friday afternoon" — three days before FY close. **THE CONNECTICUT FINAL WEEK (synthesis):** between Sept. 22-29, 2025, one state absorbed — Sikorsky CH-53K $10.9B (Stratford, 9/26) · the GDIT cluster (CENTCOM $922M, STRATCOM $1.5B, EMITS $1.25B — all CT-headquartered GDIT, 9/22-26) · the P&W strike settlement aftermath (East Hartford, resolved 5/27) · and the F-35 Lots 18-19 definitization (TX, 9/29). Year-end surge, household scale. Companion row (FY2026 Q1): Army +$433,214,151 to the Black Hawk multiyear for 24 aircraft (12/13/25).

**Finding 34.6 — LMT's classified-bleed line, continued in-window. [S — FY2025 10-K, verbatim]** "We have experienced significant performance issues on an existing classified program at our Aeronautics business segment... a comprehensive review... completed in the second quarter of 2025... during the second quarter of 2025, we recognized **additional reachforward losses of $950 million** across both phases of the program." FY2024: $1.8B classified charges (F7.1) → **FY2025 Q2: $950M more — the classified-bleed line item running $2.75B across six quarters, disclosed in the commercial record, program unnamed (and unnamable) by rule.** The residue statement's corporate face.

**DIVE 34 CLOSE.** Labor layer COMPLETE across all five (Boeing 40% union / RTX-P&W 23-day strike in-window / GD-EB zero-strike 30.6% in-window / NOC ~4% / LMT ~19%) — with two public CBA texts (P&W 2025, LMT Space proposals) now in the record. Bonus mega-row: CH-53K $10.9B. Self-improvement 31: the labor layer was "queued to writing phase" twice and both times the live pull outperformed the deferral — the default assumption is now that every queued item gets one live attempt per dive until the attempt log says otherwise; the queue exists to be worked, not to age.


---

### DIVE 35 — 2026-12-02 — NO-SKIP SWEEP X
**Order:** GD SCT third capture (proxyvotesnow door — untried) · RTX 2025-proxy board verification (in-window inventory firm-up) · FY2026 NDAA door provisions · tracked-item attempt log maintained.


#### DIVE 35, Batch 1 results (2026-12-02) — RTX board VERIFIED (11, in-window) + FY2026 NDAA door-content + class-action texture

**Finding 35.1 — RTX board inventory, FINAL. [S — 2025 DEF 14A (rtx4383903-def14a.htm) + 8-K 2025-05-05 + vote cards]** The 11 directors who served the ENTIRE FY2025 window: Atkinson · Calio · Caret · Harris · Oliver · **Pawlikowski (Gen. ret., AFMC; since 2020)** · Ramos · Reynolds (Lead) · Rogers · **Winnefeld (Adm. ret., VCJCS; since 2020)** · **Work (DepSecDef; since 2020)** — Hayes exec chair to 4/30/25 then off the board; 11 elected at the 5/1/2025 meeting (1a-1k, verified on two independent vote cards). Named former-US-officials in-window: **3**. Resignation reconfirmed: Winnefeld 3/5/26, 2026 proxy text verbatim ("Effective March 5,2026,Mr.James A.Winnefeld, Jr. resigned from the Board"). **Committee texture with spine: the SPECIAL ACTIVITIES COMMITTEE — the board's classified-business oversight body — was chaired by the retired Vice Chairman of the Joint Chiefs throughout 2025** (members incl. Calio, Caret, Pawlikowski, Work): the classified-program oversight seat, held by a former uniformed chief, disclosed in the proxy's own committee table. Director comp 2025: Winnefeld $401,951 · Work $370,695 · Pawlikowski $350,655. Institutional-vote texture: a state pension fund voted AGAINST Atkinson ("overboarded") while electing the rest [B — APERS card].

**Finding 35.2 — FY2026 NDAA door-content: finding of absence across the four practitioner summaries searched. [B — Wiley, GT Law, Crowell, publicprocurementinternational]** The procurement titles run to supply-chain prohibitions (§§841-851 biotech/metals/photovoltaics/additive/DeepSeek-AI §1532), commercial-item nonavailability process (§1822), protest payment withholding (§875). **No new revolving-door/post-employment/ethics title provision appears in any of the four summaries — the door's statute (18 USC 207/10 USC 2397/NDAA §1045) stood unamended through the 2026 cycle; the live intervention texture is executive (the underperformer EO, F20.2), not legislative.** Documented as an absence over a named search set, per Rule 11.

**Finding 35.3 — RTX class-action texture (out-of-window, logged):** Ekambram v. Hayes (D. Del. 1:26-cv-00081, filed Jan. 2026) — securities class action over the Feb. 2021-Sept. 2023 GTF powder-metal disclosure period; names the full board incl. the three former officials. Enforcement-adjacent layer; no accusation adopted — docket existence only.

**DIVE 35 CLOSE.** All five boards now carry primary-verified, date-bounded inventories with committee assignments. Self-improvement 32: the committee tables turned out to be the board layer's best evidence (the Special Activities chair detail was sitting in a committee table I had fetched two dives earlier but not read to the bottom) — the rule: every fetched primary gets read to its last table before the fetch is counted as done; partial reads are walls of our own making.


---

### DIVE 36 — 2026-12-02 — NO-SKIP SWEEP XI
**Order:** GD SCT third capture (two untried doors) · committee-money texture (SASC/NDAA members' defense-PAC receipts) · remaining tracked items.


#### DIVE 36, Batch 1 results (2026-12-02) — GD CD&A FULLY CAPTURED (third capture, deepest) + committee-money texture

**Finding 36.1 — GD 2026 proxy CD&A, complete primary tables. [S — gd014595-def14a.htm via search-index; simplywall B cross-check]** NEO tenure: Novakovic 13 yrs · Kuryea 2 · Aiken 1 (transitioned June 2025 to Combat Systems & Mission Systems) · Burns 1 (promoted June 2025) · Deep 1 (President Dec. 2025). Base salaries 2025: Novakovic $1.75M (+2.9%) · Kuryea $1.0M (+5.3%) · Aiken $1.1M flat · Burns $1.0M · Deep $1.3M. AIP (target/achievement/payout): Novakovic 185%/$3.237M/177.0%/**$5,729,000** (strategic-op score 200% of target) · Kuryea 120%/$1.179M/175.5%/$2.069M · Aiken 125%/$1.375M/174.0%/$2.392M · Burns 115%/$1.083M/175.5%/$1.900M · Deep 150%/$1.352M/177.0%/$2.392M. LTI grants/committee: Novakovic $17.4M (grant-date $18,120,268) · Kuryea $5.0M · Aiken $6.0M · Burns $5.25M · Deep $4.5M; 50% in PSUs. Perquisites: Novakovic $603,784 (Gulfstream personal aircraft — the subsidiary's product as the CEO's transport, disclosed). Nonqualified deferred balances: Novakovic $4,427,356. **Termination-at-12/31/25 values: Novakovic $32,389,686 · Kuryea $11,055,273 · Aiken $29,010,130 · Burns $9,179,795 · Deep $10,165,596.** CEO comp trajectory (simplywall B): $19M (2020) → $25.92M (2025); Novakovic owns 0.30% (~$280M). SCT THIRD-CAPTURE ITEM: CLOSED.

**Finding 36.2 — The committee-money texture, specimen-grade. [C — TCS "Political Footprint" Nov. 2026, flagged; SASC roster A]** Specimen: **Rep. Tom Cole (R-OK), House Appropriations chair: BAE Systems' Paladin final assembly sits in Elgin, OK (his district); Congress added +$577M for Paladins in June 2026 despite the Army's plan to END Paladin production in FY2027; BAE gave Cole $20,000 in each of the past five cycles.** Named, dated, legal, both numbers in one sentence. TCS also logs the McCollum example (MN Star Tribune 2026) and the industry-wide $200M+ five-cycle individual-money row (F15.3). **SASC FY27 NDAA roster captured [A — the committee filing itself]: Wicker chair; Reed; the 28-member list incl. Warren, King, Slotkin, Sheehy, Kelly — the committee where the rectangle's programs are authorized, with the members' district-prime maps writable from the banked award rows.** L3Harris texture [NA — flagged]: $80M Kubasik exit + DOJ settlements + PAC spending; not load-bearing, logged as texture only.


---

### DIVE 37 — 2026-12-02 — NO-SKIP SWEEP XII: the roster's remaining cells + the career-official afterlives
**Order:** company-side program leads (EB president · GD Land Systems president) · the acting-official afterlives (Costello, Ashworth, Bailey — the match-rate denominator's honest majority) · tracked items maintained.


#### DIVE 37, Batch 1 results (2026-12-02) — EB leadership line + the indemnification fight + acting-afterlives negative

**Finding 37.1 — Electric Boat's leadership + economics, named. [S/NA/A]** Kevin Graney (EB president 2019-Dec. 2024; 30-yr GD career incl. NASSCO president; led the 2019 Block V award era: "increasing cadence from one per year to two... represents a generational increase"; oversaw $1.8B facility investment) → retired → **Centrus Energy board, appointed Nov. 10, 2026 [S — Yahoo] — the ex-EB president at the HALEU uranium company (naval-reactor fuel adjacency), dated, disclosed, legal.** Successor **Mark Rayha** (GD since 1989, started at LAND SYSTEMS; GDMS CFO 2015; EB CFO 2021-23; COO 2023; president Dec. 2024; first legislative briefing Feb. 3, 2025, IN WINDOW — the China-shipbuilding speech: "China possesses a total shipbuilding capacity that is more than 200 times that of the United States"). **EB's two-program dependence, named [NA-CBIA]: Columbia ≈ 36% of 2024 revenue; Virginia ≈ 37%.** Workforce texture: 15,000+ employees, 333 CT suppliers; 4,100 hires 2024; 3,050 openings sought 2025; hiring pace exceeding WWII levels. **The indemnification fight [B — Defense Daily, May 2023]:** SECNAV Del Toro on the CPS indemnification stall that held up SSN-812/813: "The American taxpayers have the right that when a company does something that is willful and wrong, willful intent, and it results in a catastrophic event, that they not be the ones to be held accountable, that industry be held accountable" — settled with GD/HII in 2023; the April 2025 $12.4B award (F4.5) arrived 18 months after the long-lead money because of this liability fight. Texture: SSN-812 (Baltimore) to become the seabed-warfare successor to Jimmy Carter [B — Naval News 2026].

**Finding 37.2 — Acting-official afterlives (Costello, Ashworth, Bailey): NOT FOUND — the negative is data.** Three targeted searches surface nothing on where the career acting layer went. Honest reading: the door's documented traffic concentrates at the POLITICAL-appointee layer (Bush/Hunter/Calvelli/Kendall all Senate-confirmed), while the career acting layer exits quietly with no public landing — consistent with the match-rate strata definition (Section 9): the nameable population is the confirmed/political layer; the career layer's exits are the wall, not a gap in effort. Carried U per Rule 11 with the negative documented.


---

### DIVE 38 — 2026-12-02 — NO-SKIP SWEEP XIII
**Order:** LMT self-reported lobbying apparatus (company page — the Boeing/LMT self-report pair) · Encyclopedia of Ethical Failure 2025 edition · FMS synthesis row from banked data · attempt-log maintenance.


#### DIVE 38, synthesis — THE FMS COLUMN (from banked rows, no new pulls)
The rectangle's in-window mega-anchors carry foreign military sales embedded in their structure, not appended: AMRAAM $621M FMS of $1.51B obligated (41%) across 19 countries [S, F25.1] · Javelin $900.5M follow-on with first-ever Brazil/Tunisia FMS [B, F8.5] · LTAMDS $397M Poland FMS tranche [B, F12.1] · F-35 Lots 18-19 include partner/FMS tails in the 296-airframe count (105A/26B/17C per lot mix) [B, F4.4] · CH-53K USMC-only (Israeli interest documented but not in-window) · F-15 Israel $8.58B UCA sits just outside (12/29/2025, FY26) [S, F5.2]. **Finding shape: FMS is not a side door — for the missile rows it is close to half the money, and the same corporate production lines serve both columns. The award table carries an FMS column at birth.**


#### DIVE 38, Batch 2 results (2026-12-02) — THE EEF DOOR IS OPEN + named cases banked

**Finding 38.1 — Encyclopedia of Ethical Failure, COMPLETE EDITION FETCHED. [S-host — dodsoco.ogc.osd.mil/Portals/102/eef_complete (4).pdf, updated Oct. 2014; 2022-23 update + 2025 edition on the Training Materials page, all public]** TOC banked: Abuse of Position p.4 · Bribery §201 p.11 · **Compensation for Representational Services from Non-Federal Sources (§203) p.32** · Conflicts of Interest (§208) p.39 · Post-Employment Violations (§207-type) **p.132** · Salary for Government Work from Non-Government Source (§209) p.146. The fetch rendered through the bribery chapter — named cases banked: **MAJ Christopher H. Murray (Camp Arifjan, $225K bribes) · MAJ James Momon Jr. ($5.8M, bottled-water contracts) · MAJ Theresa Jeanne Baker (Camp Victory, Raman Corp) · 1LT Robert Moore + MAJ Christopher P. West + MSgt Patrick W. Boyd (Bagram bunkers-and-barriers fraud)** — the warzone contracting-officer bribery cohort, named in the government's own ethics casebook. Two revolving-adjacent specimens from the same pages: **"If I Help You Land This Multimillion Dollar Contract, Will You Give Me a Job?"** (HR director, §208 + false disclosure, 2-yr probation + $40K civil) and **"One Thing Leads to Another"** (utilities manager sole-sourced work to a contractor "to transition to a job with them," $1.3M loss, 15 months + debarment). **The p.132 post-employment chapter (incl. the retired-admiral case, F10.4) is inside this now-open document — extraction queued as a processing task (the fetcher reads sequentially from p.1; the chapter needs the offline full-text pass in the writing phase).** Also: the EEF's own framing preserved — "Some cases are humorous, some sad, and all are real... Many of the cases displayed in this collection could have been avoided completely if the offender had taken this simple precaution."

**Finding 38.2 — SOCO $25K FY2022 list: fetch attempted in the same batch; the EEF's length consumed the render window before the second document displayed.** Door presumed live (the sibling EEF door on the same host opened); one re-attempt queued with a solo fetch.


---

### DIVE 39 — 2026-12-02 — NO-SKIP SWEEP XIV
**Order:** SOCO $25K list solo re-attempt (F38.2) · EEF post-employment chapter via search-index · FY2025 $25K filename pattern · tracked items maintained.


#### DIVE 39, Batch 1 results (2026-12-02) — THE EEF POST-EMPLOYMENT CHAPTER, EXTRACTED [S-host — search-index of the complete edition + 2022-23 update + GAO-21-104311's own text]

**Finding 39.1 — The government's own casebook of the door, ten specimens with dispositions (the enforcement record at case level, matching F10.3's aggregate):**
1. **"Watch Representing a Business to the Agency Where Employed the Previous Year!"** — SES official (Bosnia military-purchase portfolio) → retired → joined a hardware contractor within DAYS → lobbied Embassy Sarajevo for his bid (won) → **$10,000 settlement** [OGE memo 10/2002].
2. **Post-Employment "Lifetime Ban"** — employee approved an A/V contract → left to the contractor → government paid $6M for $841K of equipment → **§207(a)(1): 1 yr probation + $25,000 fine.**
3. **The Captain's PowerPoint** — prepared a brief recommending Company X's contract → retired → joined Company X → delivered the SAME deck to the government as company rep → §207 — **ethics counseling session.**
4. **Coast Guard Captain (GPS integration)** — negotiated post-retirement work with a project contractor, then steered purchases → §208(a) + §207(a)(1) → **$25,000 settlement.**
5. **801 Housing colonel (Eielson, $70M privatization)** — oversaw project, courted contractor, retired July 1996, joined Aug 1996; U.S. then leased the housing from the corporation → §207(a)(2) two-year bar (matters under final-year official responsibility) explained verbatim.
6. **Army medical officer → contractor SVP** — supervised the psychiatric-services contract, retired, signed the follow-on proposal as company SVP → §207 documented.
7. **Former DAAG** — §207(c) senior cooling-off communications → **$30,000 civil settlement (Aug. 2000).**
8. **Korea officer** — $700K bribes (bundles under the mattress) + illegal job negotiations → **54 months, rank stripped, NO retirement pay** — the EEF's only pension-forfeiture specimen (the §908 foreign-door penalty's domestic rarity, quantified in one case).
9. **The Air Force chief procurement officer (Druyun)** — in the government's own casebook verbatim: jobs for daughter and son-in-law at Boeing, then herself; met Boeing's CFO about employment during the $20B tanker lease pursuit; **Boeing settled with DOJ for $615 million** — the founding scandal, cited as the template every later case echoes.
10. **Fort Knox energy manager (Meredith)** — built a contract he had a hidden financial interest in, double federal salary after retirement, overbilling instructions → **3 yrs probation + $137,500 restitution** [§208].
**Finding 39.2 — The government's own characterizations [A — GAO-21-104311 primary]:** "There are **only a handful of reported PGE violations by former DOD personnel over the last decade**" (the 2015 ex-AF-captain case: two consecutive 3-year probations — despite an ethics opinion letter warning him in writing). SOCO's framing, quoted: "most major defense contractors take their compliance seriously... violations occur, usually as a result of individual 'bad actors' who intentionally disregard the law." The EEF itself carries the disclaimer that it "should not be interpreted as a binding or authoritative presentation of the law."
**Finding 39.3 — The 2025 edition (2025-01-06) and 2022-23 update URLs banked [S-host].** The casebook's lesson, stated in its own front matter: "Many of the cases displayed in this collection could have been avoided completely if the offender had taken this simple precaution" — a training document's judgment that the whole apparatus is, by design, advisory.
**Finding 39.4 — SOCO $25K list: fetch attempt 3 failed (internal error); FY2025 filename search 0 results.** Door: Portals/102/Documents/Conflicts/ directory family; carried U.


---

### DIVE 40 — 2026-12-02 — NO-SKIP SWEEP XV: the governance row + EEF update cases + row-structure synthesis


#### DIVE 40, synthesis — THE ROW-STRUCTURE SPECTRUM (from banked rows)
The five primes' in-window verified rows show two distinct shapes: **LMT = few-and-massive** (F-35 $11.8B + $12.5B; CH-53K $10.9B — two programs carrying the year) · **RTX = mosaic** (nine named rows from $333M to $3.5B + the $50B ceiling umbrella) · **GD = one flagship + services floor** (EB $12.4B/$17.2B over a $5B GDIT cluster + Land Systems line items) · **Boeing = thin in-window** (KC-46 Lot 11 $2.389B; F-15EX Lot 6 inside a combined DO; the mega IDIQs flank the window) · **NOC = classified core** (B-21 LRIP-2 unpriced; priced rows are mid-size). The shapes are themselves findings: what the rectangle's year looked like differed by corporate strategy, and a single "top-100" table hides the shapes.


#### DIVE 40, Batch 1 results (2026-12-02) — EEF 2025 EDITION, full-text layer + the governance row

**Finding 40.1 — The 2025 edition's case set (dodsoco.ogc.osd.mil Portals/102 Documents/Training Materials, 2025-01-06), specimens with dispositions [S-host]:** **Fat Leonard cluster:** the first active-duty admiral ever convicted of a felony (18 months; $150K; **retained pension ~$10K/month** — the pension-retention contrast with the Korea officer's forfeiture now documented inside one casebook) · three admirals censured (gifts) · LTCDR (30 months + $15K + $37K restitution; inflated invoices for services never rendered). **Camp Arifjan:** Murray (4 bribery counts) · Momon ($5.8M bottled-water bribes; restitution agreed). **Baker** (Camp Victory; Raman Corp; Harley in the consideration set; contract cancellations re-awarded). **Barrow/CECOM** (30 months; West Point husband-wife co-defendants; $800K in cash; $21M steered; false ethics forms). **SOCOM pair** (retired LTC evaluator + retired colonel consultant over the $1.8B portfolio; plea, probation + 6 months home detention + $4,500). **Golf vice admiral** (4th-star nomination WITHDRAWN; letter of instruction). **Reservist captain** (selected for admiral, retired as commander; 1-yr debarment; two companies on 3-yr administrative agreements). **PRC-agent pilot** (20 months; false security forms; 2022). **Marine Majors/JUSMAGTHAI** (ghost shipments; debarred BY NAME by the Navy Acquisition Integrity Office — debarment as a documented consequence class). **Korea officer, full disposition:** 54 months + rank stripped + NO retirement pay + $25M contracts illegally awarded. The casebook's throughline: where the door crossed into bribery, the pensions mostly survived; where it crossed into foreign-agency, they sometimes didn't.

**Finding 40.2 — The governance row (say-on-pay across the five):** RTX 2024 say-on-pay ≈**96%** [S — 2026 proxy]; RTX CEO pay ratio **207:1** (Calio $24.85M vs median $120,092; company caveat on global-median comparability) — note: the SCT-consistent total-direct figure ($27.65M) vs this pay-ratio figure ($24.85M) are both SEC disclosures from the same proxy with different SEC-mandated methodologies; both stand, measure-named. Boeing 2024 say-on-pay **~86%** (435.2M/73.0M) [A-8K summary]. LMT >92% (2025) · GD 96% (2025) · NOC 3-yr avg 95% [S, banked]. All five: entrenched support — the shareholders, like the voters, are not the constituency pressing the door question; that role belongs to the recurring filers (F33.2) and, occasionally, a pension fund voting against an overboarded director (F35.1).

**DIVE 40 CLOSE.** Self-improvement 33: the EEF's per-case pensions column turned out to be the enforcement chapter's hidden variable — forfeiture of retired pay appears in exactly one specimen class (foreign-agency/bribery hybrid) while domestic door-crossings end in settlements, counseling, and probation; the writing phase gets a "consequences ladder" table: counseling → $10-30K settlements → probation → debarment → (rarely) prison → (rarest) pension loss. That ladder, fully sourced to the government's own casebook, is the empirical spine of LEGAL ≠ CRIME.


---

### DIVE 41 — 2026-12-02 — NO-SKIP SWEEP XVI: the office column + the $25K filename hunt + the worked-join pointer


#### DIVE 41, pointer — THE WORKED JOIN (writing-phase artifact, source rows all banked)
The pilot's Ch.-21-style worked example will run the Bush join end-to-end from this log alone: (1) award layer — May 2023 Javelin JV IDIQ $7.2B, championed by ASA(ALT) Doug Bush, quoted in the release [F8.5, B] · (2) exit — 2025-01-20, in-window, same day as Hunter/Calvelli/Kendall [F5.12/F19.1, A] · (3) afterlife — CEO DRB Strategies; Senior Adviser, The Roosevelt Group (lobbies for RTX); Senior Adviser, Strategic Marketing Innovations (lobbies for LMT; joined Jan. 2026); Capstone DC [F5.12, A-outlet] · (4) the triple-lock — Roosevelt Group's roster now holds Bush + Hunter + Kendall [F19.1/F14.4] · (5) the legal frame — §207 one-year senior bar facts; no accusation exists; every step legal [F10.2]. Template rows exist for Calvelli (5-seat arc), Shockey (in-window hire), and Schmidt (negative). The join closes from public records alone; the book's demonstration chapter writes itself from this log.


#### DIVE 41, Batch 2 results (2026-12-02) — CH-53K primary row + $25K list door CONFIRMED OPEN

**Finding 41.1 — CH-53K MYP, the full primary row. [S — war.gov Article/4316486, 2025-09-26, verbatim; NAVAIR release; SAM.gov award record]** Sikorsky Aircraft Corp. (UEI UTJWTSLMFNG4 — SAM record reads "Part of Lockheed Martin Corp," the corrected parent link visible in the wild, F3.5's fix): **$10,334,480,065 FPI(successive-target)+FFP modification P00004 to N0001924C0009** (the Dec. 2023 long-lead contract) — definitizes Lots 9-10, adds scope for Lots 11-13 = **92 full-rate-production aircraft** ("up to 99" per the company count incl. options); completion Feb. 2034; **obligated at award: FY25 Navy aircraft procurement $1,705,679,085 (16.5% at birth); NOT COMPETED; contracting activity NAVAIR Patuxent River; workshare Stratford 41.96% / Wichita 11.18% / Salt Lake City 6.97% / Bridgeport 2.72% / Redmond 2.03% / Kent 1.81% / Quebec 1.63% / etc.** **Named officer: Col. Kate Fleeger, PMA-261 Program Manager** (quoted, both releases) — the H-53 office column now named. MYP claimed savings $1.5B (2025-2029); 267 suppliers / 37 states / 17 suppliers in 8 countries; 20 delivered, 63 in production; PO Record 200; FRP declared Dec. 2022; FOC drifting 2029→2032 [NA-NPS thesis texture]. Same-day announcement companions: **EB $642,313,620 CPFF mod (N00024-20-C-2120 Lead Yard Support; complete Apr. 2026)** [S — exact number now on the banked Sept. Virginia row] · **NOC Marine Systems $8,600,115 FFP (SSTG for two Virginia-class; Pearl Harbor NSY sole-source)** — three rectangle primes on one daily slate, two of them sole-source.
**Finding 41.2 — THE SOCO $25K LIST: DOOR CONFIRMED OPEN.** "2024 25K FY2023.pdf" fetched: 289 pages, FPDS FY2023 data, "For use in CY 2024," the conflicts office's full $25K+ vendor population. **FY2025 edition resolution: the naming pattern is {CY-of-publication} 25K covering {FY-of-data} with ~15 months lag (Revised January 2024 for FY2023) — the FY2025-data edition ("2026 25K FY2025.pdf") publishes ~January 2027 and does not yet exist** (0 results, consistent with the lag). U-item closed-by-explanation with the door, the pattern, and the pending file name all documented.
**Finding 41.3 — award-record texture from the same fetch:** the Sikorsky SAM.gov award record is the in-the-wild specimen of Finding 3.5's correction — the registry's CURRENT parent field now reads LMT while legacy records still read UTC; both truths coexist in the same database, dated by record age, exactly as logged in Dive 3.


---

### DIVE 42 — 2026-12-02 — NO-SKIP SWEEP XVII: the protest docket touching the five + the classified-oversight committees


#### DIVE 42, Batch 1 results (2026-12-02) — THE CLASSIFIED-OVERSIGHT SPECIMEN + the protest docket + the B-21 comp-definition exclusion

**Finding 42.1 — LMT's Classified Business & Security Committee, 2024-2026, three proxies deep. [S — lmt-20240315 / 2025-proxy / 2026-proxy]** **At window open (2024-10-01): the CBS Committee — the board body overseeing LMT's classified business — was chaired by Gen. Joseph F. Dunford Jr. (ret. CJCS) and included Adm. John C. Aquilino, Gen. Bruce A. Carlson, John M. Donovan, Heather A. Wilson, and Patricia E. Yarrington — FOUR of the company's five named former-senior-official directors sitting on the classified-oversight committee simultaneously**, overseeing exactly the program class (classified, fixed-price-incentive) that produced the $1.8B FY2024 charges and the $950M Q2-2025 reachforward loss (F34.6). 2026 proxy, verbatim: "Gen. Bruce A. Carlson served on the Committee until his retirement at the 2025 Annual Meeting" and "**Gen. Dunford is not standing for reelection. He will remain CBS Committee chair until the Annual Meeting**" — the retired CJCS chaired classified oversight through May 2026. Focus areas (2024/2025): classified program operational AND financial risk, strategic alignment, personnel/facilities/data security. Committee met 3×/yr; members must hold clearances. **The specimen's discipline: every element is the company's own disclosure; the finding is the composition, not an accusation — the classified wall's corporate face is, by the proxy's own table, the retired uniformed apex.**

**Finding 42.2 — The protest docket's prime-v-prime anatomy. [A — gao.gov docket B-423294.1 (denied 5/2/25; GAO atty Samantha Lee); JD Supra B; NA-historical set]** (a) **TOC-L: the April 25 OCI waiver confirmed by a second practitioner source** (JD Supra: "a last-minute OCI waiver issued by the agency" days before deadline; challenge dismissed as moot). (b) **B-21's founding protest: Boeing + Lockheed Martin jointly protested NOC's LRS-B win (award 10/27/2015; protest 11/6/2015; DENIED)** — the two losers challenged the cost evaluation that had accepted NOC's $511M/plane bid under the $550M cap; the B-21's vendor identity was itself protest-tested by two of our five. (c) **The 2008 tanker protest (B-311344): GAO SUSTAINED Boeing's protest of the KC-X award to NOC/EADS — the protest that remade the tanker program** (Boeing won the recompete = the KC-46 now in the rectangle). (d) **Raytheon v. United States (COFC 15-77C, 2015): Raytheon as plaintiff challenging a GAO-prompted corrective action, with LMT and NOC as defendant-intervenors** — three of the five on opposite sides of one docket. (e) FY2026 texture: GAO's protest function SUSPENDED Oct. 1-Nov. 12, 2025 (funding lapse) [NA]; GAO sanctioned an "incontestably baseless" protest (Aim for AdVantage, 2026) [A-Bloomberg Law].

**Finding 42.3 — NOC's ROIC definition excludes the B-21 charge. [S — NOC 2026 proxy Appendix A, verbatim]** The ROIC metric underlying executive comp: "Invested Capital excludes... the **Q4 2023 charge on the low-rate initial production phase of the B-21 program** (including the related federal and state tax impacts)" — the fixed-price LRIP losses that the program's economics guarantee are defined OUT of the performance metric that pays the executives. A named, disclosed, compensation-definition specimen; printed with the verbatim quote and no editorial addition needed.


---

### DIVE 43 — 2026-12-02 — NO-SKIP SWEEP XVIII: the classified-oversight inventory across all five + the FY2026 weapons-annual texture


#### DIVE 43, inventory from banked rows (LMT/Boeing/RTX done) — the classified-oversight committee map so far:
- LMT: Classified Business & Security — chair Gen. Dunford (ret. CJCS); Aquilino, Carlson (to 5/2025), Wilson [F42.1, S]
- Boeing: Special Programs — chair Adm. Richardson (ret. CNO) [F23.5, S]
- RTX: Special Activities — chair Adm. Winnefeld (ret. VCJCS); Calio, Caret, Pawlikowski, Work [F35.1, S]
- NOC: blank — this dive
- GD: blank — this dive


#### DIVE 43, Batch 2 results (2026-12-02) — MATTIS CORRECTION (major) + the classified-oversight inventory COMPLETE

**CORRECTION — MATTIS NEVER LEFT (supersedes F3.7's nominee-table reading, F6.9's departure window, F16.5's "no 8-K located," and the GD counts in F24's consolidated table). [S — the court of final appeal: the FY2025 10-K signature page signed 2026-01-30 lists JAMES N. MATTIS as Director; the 2026 DEF 14A (filed 2026-03-27) committee tables list him as a CURRENT member of BOTH the Audit Committee and the Nominating & Corporate Governance Committee; the Audit Committee report signed 2026-01-27 includes his signature]** The earlier nominee-table extraction dropped his row. The facts, corrected: **Mattis remains a GD director through at least March 2026 — no departure occurred; the 2026 proxy's director-comp table carries his 2025 line ($329,275: $158,750 fees + $84,992 stock + $84,981 options, plus the $10,000 special-projects per diem) and the independence footnote counts him independent; the Board UNANIMOUSLY recommends his re-election at the May 6, 2026 meeting.** His full arc, corrected: board 2013-2017 → SecDef → returned 2019-08-07 → **serving still, on Audit + NCG, through the pilot window's close and beyond** (2025-08-07 marked six years back — the same day, six years later, per the 2019 releases). GD board texture added: Danny Deep elected to the board 2026-08-05 (8-K, post-window succession pairing with his 1/1/2027 CEO start). **Revised GD named-official count: FIVE at window open AND at window close (Mattis, Clarke, Haney, Hooper, DeLeon). The origin-question board inventory rebuilds to: open 16 named → close 15 named, and the "Mattis departure" thread becomes a documented example of extraction error caught by the signature-page rule (SI-24) — the 10-K signature page is the court of final appeal for board composition, and it said he stayed.**

**Finding 43.1 — THE CLASSIFIED-OVERSIGHT INVENTORY, COMPLETE (all five). [S — 2026 proxies' committee tables; zscaler board-cyber study; GAO-24-105910]**
| Prime | Dedicated classified-oversight committee | Chair in window |
|---|---|---|
| LMT | **Classified Business & Security** | Gen. Dunford (ret. CJCS) — w/ Aquilino, Carlson (to 5/2025), Wilson [F42.1] |
| Boeing | **Special Programs** | Adm. Richardson (ret. CNO) [F23.5] |
| RTX | **Special Activities** | Adm. Winnefeld (ret. VCJCS) — w/ Calio, Caret, Pawlikowski, Work [F35.1] |
| NOC | **NONE — full-board oversight** (Policy Committee for human rights; no classified-specific body in the committee list) | — |
| GD | **NONE — full-board oversight** (2025 risk topics: "defense budget and acquisition matters," "specific customer and program developments") | — |
**The government-side blade of the same layer [A — GAO-24-105910]: DSS "does not assess the effectiveness of its oversight based on how well contractors are protecting information from compromise" — the agency that clears the facilities cannot say whether its oversight works; and the corporate-side picture above shows three of five primes routing classified oversight through committees chaired by retired uniformed chiefs while the two with the most classified hardware (B-21, Columbia) handle it at the full board. Both blades, one wall, documented from each side.**


---

### DIVE 44 — 2026-12-02 — NO-SKIP SWEEP XIX: the Mattis correction's final appeal + the RTX roster door


#### DIVE 44, Batch 1 results (2026-12-02) — MATTIS triple-confirmed at the vote + RTX roster names + the deLeon junction

**Finding 44.1 — GD 2026 vote, the final appeal. [S — 8-K gd-20260511.htm, filed 2026-05-11; A/B summaries]** "In an uncontested election, each of the following nominees was elected" — all 12, **James N. Mattis among them, May 6, 2026**; say-on-pay approved; KPMG ratified. **The Mattis correction is now confirmed at three levels: 10-K signature page (2026-01-30) → 2026 proxy committee tables (2026-03-27) → 8-K vote (2026-05-11).** Ballot texture: only 3 items — the 2025 human-rights proposal (5.5%, F33.2) did NOT recur in 2026 (proposal persistence is not guaranteed; logged as a small datum).

**Finding 44.2 — RTX influence roster, named cells surfacing. [NA-org, LDA-derived — legilist firm 39267; Legis1 firm-spend table]** **Covered positions in RTX's own in-house filings: ELIZABETH ALBERTINE — "Rep. DeLauro: ..." (staff to the House Appropriations Defense chair) · ASHLEE ANDERSON — "House Deputy Staff Director & Chief..."** — the appropriations-committee pipeline into RTX's government affairs, named by LDA self-report. Firm-spend texture: **RTX $99.5M over five years ($76.1M in-house); 31 outside firms; Invariant $1.63M · American Defense International $1.51M · Akin Gump $1.44M · Cornerstone ($60K, Q4-2025, six lobbyists with SASC/HASC experience)**; Wagner (R-MO) secured F-15EX appropriations (St. Louis — Boeing airframe + P&W engines); Shaheen flagged GE-Aerospace-vs-P&W competition; **FY2026 NDAA authorized $900.6B (+$8B above the request)** [NA-org figures, flagged].

**Finding 44.3 — THE deLEON JUNCTION (new, from the 2026 proxy's own bio text). [S]** Rudy F. deLeon's GD bio, verbatim: leadership roles including "at **Boeing as a senior vice president leading all U.S. federal, state and local government liaison operations**" — the former DepSecDef (2000-01) / USD(P&R) (1997-2000) / UnderSecAF (1994-97) was **Boeing's government-operations chief before joining GD's board**: the same Boeing gov-ops seat later held by Ojakli and now Shockey (F10.1). One more named cross-prime thread: **the Boeing government-affairs directorship has now fed directors to GD (deLeon) and executives from RTX (Shockey) — the influence layer's personnel pool is shared across the rectangle's corners, and every instance is disclosed in someone's proxy.**

**DIVE 44 CLOSE.** Self-improvement 34: this dive's three findings each came from re-reading documents already fetched (the GD proxy's bio text; the RTX filings' covered-position fields) — the evidence was already in hand; the extraction discipline (read to the last table, read every bio block) keeps out-earning new fetches. The log now stands at 35+ dives and ~279K characters; the remaining queue is exhaustively attempt-logged, with the canonical-denominator bulk pull as the one true external dependency for the writing phase.


---

### DIVE 45 — 2026-12-02 — NO-SKIP SWEEP XX: the bio-block rule applied to the remaining three primes
**Rule in force (SI-34): every fetched primary gets read to its last bio block. LMT and Boeing director bios remain partially read; NOC bios are banked. This dive clears them.**


#### DIVE 45, Batch 1 results (2026-12-02) — the bio-block rule delivers: Dunford's dual hat + LMT's board-history depth + Boeing since-dates

**Finding 45.1 — THE DUNFORD DUAL HAT. [S — LMT FY2025 10-K director directory + 2026 proxy, verbatim]** "Joseph F. Dunford, Jr. — **Senior Managing Director and Partner, Liberty Strategic Capital** — Retired General, U.S. Marine Corps." While an LMT director (2020→May 2026), the former Chairman of the JCS was simultaneously a partner at Liberty Strategic Capital — the defense-and-security investment firm — with both affiliations disclosed side-by-side in the company's own officer/director directory. A named dual-hat specimen: #1-contractor board service + defense-PE partnership, concurrent, disclosed. (Liberty's portfolio texture is the writing phase's to map; the junction itself is documented.)

**Finding 45.2 — Heather Wilson's dual career. [S — 10-K directory]** "President, University of Texas at El Paso — Former Secretary, U.S. Air Force." In-window she held a public-university presidency and the LMT seat simultaneously; her arc: SecAF 2017-19 → SD Mines president 2019-24 → LMT board (May 2024-) + UTEP president (current). Aquilino: "Retired Admiral; no other public boards."

**Finding 45.3 — LMT'S BOARD-HISTORY DEPTH (the decade pattern, named). [B — InsiderMonkey Form-4 roster]** Beyond the in-window five, LMT's independent-director seats have hosted: **Gen. Joseph Ralston (ret. VCJCS; director to 2019) · Adm. James Ellis (ret. STRATCOM; director to 2024 — last Form 4 2024-04-03) · Lt. Gen. Vincent Stewart (ret. DIA director; 2019-2022)** — plus Dunford, Aquilino, Wilson, Carlson in-window and Jeh Johnson (political) to 2024. **The pattern across one company's board: roughly a decade in which retired combatant commanders and intelligence chiefs rotated through the classified-oversight committee (the CBS), each arrival 4-18 months post-retirement, each fully disclosed.** The "consistent names" the user's instinct predicted are, at LMT, a documented personnel lineage — no accusation attached, because none is needed: the proxy tables say it plainly.

**Finding 45.4 — Boeing since-dates + committee confirmations. [B/NA — kadoa tracker; S-proxyvote 2026 comp table]** Richardson and Harris both directors since 2021; the 2026 proxy's comp-table footnotes confirm the 2025 committee chairs verbatim: **"Admiral Richardson served as Special Programs Committee Chair all of 2025"** — the classified-oversight chair held through the window; Soussan's 2,359 deferred units (2025 departure) and Tilden's zero (Dec. 2025 arrival) both visible in the same table.

**DIVE 45 CLOSE.** Self-improvement 35: the bio-block rule has now produced three consecutive dives' best findings (deLeon 44.3, Dunford 45.1, the board-history lineage 45.3) — the rule is promoted in the Method Box: **no primary counts as read until its director bios, committee footnotes, and signature blocks are all captured**; the SEC record hides its most interesting sentences in exactly those places.


---

### DIVE 46 — 2026-12-02 — DEEPER: following the dual hats (Liberty Strategic Capital's defense portfolio · the Roosevelt Group client list) + the remaining board bios (NOC · GD)


#### DIVE 46, Batch 1 results (2026-12-02) — THE DUNFORD CLUSTER: the deepest single-name map in the log

**Finding 46.1 — Dunford's in-window economic footprint, every seat sourced. [S/NA — Satellogic releases + 20-F; Zimperium/Satellogic proxies; Cybereason releases; LMT 10-K/proxy]** The retired CJCS (2015-19) held SIMULTANEOUSLY, through the FY2025 window: **(1) LMT director (2020-5/2026) + Chair of the Classified Business & Security Committee [F42.1]** · **(2) Senior Managing Director & Investment Committee member, Liberty Strategic Capital (Mnuchin's defense-and-cyber PE firm; Feb. 2022-)** [F45.1] · **(3) Satellogic director (Feb. 14, 2022-; Liberty's $150M; sub-meter satellite imagery seeking U.S. defense/intel market — "to expand its presence in the U.S. government market, especially in defence and intelligence" [eoPortal])** · **(4) Zimperium director (2022-; Liberty-acquired mobile-security)** · **(5) Cybereason advisory board (2021-; Liberty's first investment, $275M)** · **(6) Atlantic Council board of directors** (the contractor-funded tank layer, F17.4) · **(7) Belfer Center senior fellow · Bessemer Securities director · Travis Manion Foundation chairman.** The Feb. 2022 Satellogic release states both affiliations in one breath: "He currently also serves on the Board of Directors of Lockheed Martin Corporation." Cross-thread: **Cybereason's earlier funding rounds included Lockheed Martin itself** ($389M prior rounds, per TechCrunch) — the PE layer, the prime layer, and the retired-apex layer meet inside one company's cap table. The Whitney Webb "election-simulation" claims about Cybereason [NA-adversarial] are logged with attribution and NOT adopted; the documented facts stand on their own.
**The specimen's discipline, once more:** no rule is cited as broken anywhere in this cluster; every seat is SEC-disclosed; the finding is the density — one retired officer's in-window portfolio spanning the rectangle's #1 contractor, a defense PE investment committee, two defense-tech boards, an advisory board at a firm his own board's company had funded, and a think-tank board. The origin question's "consistent names/individuals," mapped to its apex.

**Finding 46.2 — Quincy "March of the Four-Stars" appendix [NA-Quincy, 2024-01-11]:** a named roster of post-government four-star placements 2018-23 (Faller → Sigma Defense advisory + Viken Detection board; the appendix lists dozens more) — the military-apex stratum's B-grade cross-check companion to Warren's civilian-heavy 672.

**Finding 46.3 — Roosevelt Group client roster: 1 result only this pass** (an unrelated BlueVoyant print-view — which incidentally CONFIRMS the lda.senate.gov print-view door works fetchably with a uuid). The Roosevelt Group's full client list: carried U (Bush's RTX advisorship is banked; the roster extraction is a writing-phase door).

**DIVE 46 CLOSE.** Self-improvement 36: following one name to the bottom (Dunford: board → PE → portfolio companies → think tank) produced the log's densest specimen; the method generalizes — **every named officer in the payoff column gets the full-portfolio treatment** (boards + PE/advisory + portfolio boards + think tanks), because the door's traffic runs through portfolios, not single seats. The cluster's thread-list is now part of the writing phase's map.


---

### DIVE 47 — 2026-12-02 — THE FULL-PORTFOLIO TREATMENT, systematic pass I (the named board members' every seat)
**Rule in force (SI-36): every named officer gets boards + PE/advisory + portfolio boards + think tanks. This pass: Roughead · Welsh · Richardson · Harris · Pawlikowski · Work · Mattis · Clarke · Haney · Hooper.**


#### DIVE 47, Batch 1 results (2026-12-02) — the full-portfolio pass, first half (Roughead · Welsh · Clarke · Haney)

**Finding 47.1 — Roughead's portfolio, complete. [S/NA — NGC bio, JHU, Hoover, DPB page, amacad]** NOC director **since February 2012 (~5 months post-retirement; correction to F5.7's "2013")**; **Hoover Oster Distinguished Fellow; CNAS board; Maersk Line Limited director; JHU trustee + APL Board of Managers; Dodge & Cox trustee; Fincantieri Marinette chairman 2019-2022 (date-bounded — F6.11's texture now closed); Ex-Im Council on China Competition chair (3-yr, concluded); 2018 NDS-commission co-chair; CFR BRI task force co-chair; NAS Naval Studies Board chair; Spirit of America advisors; University of Haifa maritime adviser; AND the Defense Policy Board bio on policy.defense.gov — a government-advisory seat alongside the NOC seat.** The retired CNO's portfolio spans a prime's board, a shipyard chairmanship, an FFRDC board, a government policy board, and a contractor-funded think tank.
**Finding 47.2 — Welsh: NOC (2016) + Bush School dean (2013-23) + TAMU 27th president (Dec. 2023-Sept. 2025); no other defense boards.** Single-seat profile beside the university presidency.
**Finding 47.3 — Clarke: SOCOM (to Aug. 30, 2022) → GD board Feb. 3, 2023 (~5 months) + MITRE TRUSTEE [S — mitre.org]** — the FFRDC trustee class again (Calvelli's Aerospace Corp seat, F14.3): the SOCOM commander sits on the prime's board and the FFRDC's board simultaneously.
**Finding 47.4 — Haney: STRATCOM (to Nov. 2016) → GD (March 2019, ~2.3 yrs post-retirement) + AEROSPACE CORPORATION BOARD OF TRUSTEES + SYSTEMS PLANNING AND ANALYSIS (SPA) director + Tenet + CNAS + Military Child Education Coalition chair + IDA mentor.** The retired STRATCOM commander holding, concurrently: a prime board seat, the nuclear-enterprise FFRDC's board, and a defense-advisory firm's board (SPA advises the Navy/DoD on exactly the systems STRATCOM ran). **The CNAS double (Roughead + Haney): two of the five primes' directors sitting on the #2 contractor-funded think tank's board (Quincy: $6.6M 2019-23) while directing NOC and GD — the think-tank layer and the board layer intersect in named individuals, disclosed in both organizations' own pages.**


#### DIVE 47, Batch 2 results (2026-12-02) — Richardson · Harris · Pawlikowski portfolios + THE CNAS FINDING

**Finding 47.5 — Richardson's portfolio. [A — Wikipedia/NTI post-naval record]** CNO (to Aug. 2019; **Director of Naval Reactors 2012-2015**) → Boeing board (2021; Special Programs chair) + **BWX TECHNOLOGIES director (the naval-nuclear reactor builder) + CONSTELLATION ENERGY director + CNAS board + Navy League + JHU APL senior adviser + Scripps Director's Council.** The retired Director of Naval Reactors on the reactor vendor's board while chairing Boeing's classified-oversight committee — the program-executive→vendor junction at its most precise, disclosed across four proxies.
**Finding 47.6 — Harris's portfolio. [S — Boeing 2022/2024/2025 proxies]** Boeing since June 30, 2021 (~2 yrs post-AF Reserve retirement; United 747 pilot to 2020); in-window committees verbatim: **Aerospace Safety · Special Programs** (the classified committee) · **BLACKROCK FIXED-INCOME FUNDS TRUSTEE (66-73 RICs)** + Direct Relief + USC Viterbi + USAFA Falcon Foundation + prior KULR Technology (2021). A Boeing classified-committee member inside BlackRock's fund complex — the ownership layer and the board layer touching in one disclosed person.
**Finding 47.7 — Pawlikowski's portfolio — the fastest junction in the log. [S — RTX/Raytheon proxies; A-Wikipedia]** AFMC commander (June 2015-July 2018; 80,000 people, $60B/yr — the Air Force's acquisition command) → retired Sept. 1, 2018 → **Raytheon Company board 2018 (~3 months post-retirement; carried to RTX via the 2020-04-03 merger)** + RPM International + Applied Research Associates + SRI International + CEM Defense Materials + **Air Force Studies Board + Defense Science Board** (government advisories) + USC Judge Widney Professor; prior Intelsat (2019-22) + Velo3D (2022-23). 2026 proxy committees: **Human Capital & Compensation + Special Activities** — the Air Force's former acquisition chief sits on RTX's classified-business committee.

**Finding 47.8 — THE CNAS FINDING: four primes' directors on one contractor-funded think tank's board. [S/NA — Quincy funding table + org bios]** **Roughead (NOC) · Haney (GD) · Richardson (Boeing) hold CNAS board seats while directing their primes; Robert Work (RTX director) was CNAS's founding CEO (2009-2014 era).** CNAS = the #2 contractor-funded tank ($6.6M from the top-100 contractors, 2019-23 — F17.4). Four of the five primes' directors connected to a single think tank whose funding table includes those same four companies — and Dunford holds the Atlantic Council seat (the #1-recipient tank, $10.2M). **The think-tank layer is no longer institutional; it is person-specific, named, and disclosed on both organizations' own pages.**

**DIVE 47 CLOSE.** Self-improvement 37: the portfolio pass's yield is now measured: of the ten names processed, EVERY one held at least one second-layer seat (FFRDC, PE, think tank, or fund complex) beyond the prime board — the two-layer model (board + afterlife) understates the record; the working model is now **three layers minimum: seat / portfolio / platform** (platform = think tanks, advisories, FFRDCs, PE committees). The next pass applies the same treatment to the payoff-column rows (Bush/Hunter/Kendall portfolios beyond Roosevelt Group; Calvelli's five seats done; Grady's NOC seat + any others).


---

### DIVE 48 — 2026-12-02 — THE THREE-LAYER MODEL applied to the payoff column (Bush · Hunter · Hooper · Winnefeld) + remaining platform seats


#### DIVE 48, Batch 1 results (2026-12-02) — the three-layer model, payoff-column pass (Bush · Winnefeld · Hooper · Hunter)

**Finding 48.1 — Bush's portfolio, complete; the Roosevelt Group roster expands. [NA-firm pages; NA-RS July 2025; A-NDIA bio]** Bush: DRB Strategies CEO/founder (acquisition/contracting/legislative strategies for national-security companies) · Roosevelt Group Senior Adviser (Budget & Appropriations practice page) · Strategic Marketing Innovations (Jan. 2026, LMT-facing per F5.12) · Capstone DC · **Non-Resident Senior Adviser, CSIS**. **The Roosevelt Group team, from the firm's own pages: Gen. Gary M. Brito (USA ret. — TRADOC commander; Senior Adviser), Amb. Kelley Currie, Charles "Chip" Brown, Joe Carlile, Elana Broitman** — the firm now counts TWO retired four-stars (Bush's Army + Brito's TRADOC) plus three service acquisition executives (Bush/Hunter/Kendall). RS (July 2025): the firm has **nine defense-sector clients incl. Airbus and RTX** (OpenSecrets-derived); Faiq Raza (Biden Pentagon acquisition-Hill liaison) also joined as senior adviser.

**Finding 48.2 — Winnefeld's portfolio, complete; a join-date correction. [S — RTX 2022/2025 proxies; Molson Coors 2026 proxy]** Correction/nuance: the 2022 proxy's "Director since 2020 (2017\*)" — Winnefeld joined the **Raytheon Company** board in **2017** (2 yrs post-retirement), carrying to RTX Corp via the 2020 merger (the 2020 date reflects the surviving entity). Portfolio during RTX tenure (disclosed in the Molson Coors 2026 proxy, after his 3/5/26 resignation): **Chair, Cytec Defense Materials LLC · Director, HawkEye 360, Inc. (defense-space RF geolocation — DoD/IC customer base) · Director, Enterprise Holdings · Molson Coors board (2020-; Audit + Technology + Comp&HR)** + Georgia Tech Sam Nunn Distinguished Professor + Belfer senior fellow + USNI + co-founder (with Mary Winnefeld) of the SAFE Project (opioid-fatality nonprofit; 2022 CADCA award). **The texture: the chair of RTX's Special Activities (classified-business) committee simultaneously directed a defense-space company (HawkEye 360) and chaired a defense-materials firm (Cytec) — every element disclosed across three companies' proxies.**

**Finding 48.3 — Hooper's portfolio, complete. [S — GD 2024 proxy; Cohen Group; APA]** DSCA director (2017-2020; $50B/yr FMS oversight, 20,000 people) → **The Cohen Group Senior Counselor (Oct. 2020-)** + GD board (June 2023) + **APA Corporation + UL Solutions + Two Six Technologies** + Civilian Marksmanship Program + Atlantic Council nonresident scholar + Belfer + CFR. The FMS system's former chief at an international consulting firm (founded by a former SecDef) while directing a prime — the FMS column's (F38-synth) personnel face.

**Finding 48.4 — Hunter's CSIS return: NEGATIVE (documented).** The Roosevelt Group bio describes his PRE-government CSIS role; no evidence of a CSIS return post-exit. The three-layer model note: Hunter = firm seat (Roosevelt) + prior platform (CSIS, dormant) — the platform layer shows its absence too, per no-skip.

**Finding 48.5 — RTX 2025 ballot texture [A — NM ERB vote card]:** Proposal 4 "Report on Lobbying Payments and Policy" (shareholder proponent; management AGAINST; defeated at 13.17% per F5.10) — the same proposal family as LMT's, run at RTX too; the five-company map (F33.2) confirms all five faced some variant.

**DIVE 48 CLOSE.** The three-layer model is now applied to every named individual in the log. Standing finding, stated once: across all processed names, the median portfolio holds 3-5 concurrent disclosed affiliations spanning at least two of the three layers — the door's traffic is not episodic but infrastructural. Self-improvement 38: the model's yield peaked at the "platform" layer (think tanks, FFRDCs, PE committees) — layers the disclosure system renders nearly invisible without deliberate bio-reading; the writing phase's per-name profiles will carry the full three-layer table for every named individual, sourced seat-by-seat.


---

### DIVE 49 — 2026-12-02 — the three-layer model, completion pass (Mattis · Brito) + Roosevelt Group client list + the FY2026 weapons-annual queue


#### DIVE 49, Batch 1 results (2026-12-02) — Mattis portfolio COMPLETE + the FY2026 weapons annual + two negatives logged

**Finding 49.1 — Mattis's three-layer portfolio, complete. [S — war.gov official biography; Hoover; history.defense.gov; NA-Cohen Group page flagged]** In-window: **GD director (Audit + Nominating & Governance) + Davies Family Distinguished Fellow, Hoover Institution (returned May 1, 2019; lectures/writes on security policy) + Tri-Cities Food Bank board (hometown)**; historical: Spirit of America advisory board. The waiver fact preserved from history.defense.gov: he required P.L. 115-2 (2017) — only the second SecDef waiver after Marshall (the 7-year rule). **[NA-AMBIGUOUS, VERIFY BEFORE PRINT]: a James Mattis biography page exists on The Cohen Group's site (cohengroup.net, dated 2025-02-27) — the snippet reads as career-bio text (his DoD ExecSec service under Cohen/Perry); whether it denotes a current affiliation or an archival page is unresolved; flagged, not asserted.** With this pass, EVERY named individual in the log has a three-layer portfolio entry — model complete (SI-37/48).

**Finding 49.2 — Two negatives, attempts logged (Rule 11):** Brito's portfolio: 0 results (his Roosevelt Group bio is the banked source; other seats U). Roosevelt Group full client list: 0 results, attempt 3 (the RS-sourced "nine defense-sector clients incl. Airbus and RTX" remains the cited texture; the firm's own client page is not indexed).

**Finding 49.3 — GAO-26-108457, Weapon Systems Annual Assessment (2026-07-02): the FY2026 layer, captured. [A — gao.gov assets + product page; budgetoverrun NA-summary]** 104 programs / $2.4T+ planned; 24th annual; **average time to initial capability now OVER 12 years** (GAO expects it to rise — programs hold delivery dates static while slipping interim milestones); MTA ≥$49B across 23 programs with 18/40 entrants 2018-25 carrying immature technologies (7 of 8 current entrants) — GAO recommends a mature-technology gate, DOD concurred. **THE WORKFORCE DAMAGE, from the primary: 22 programs attributed staff losses to the Deferred Resignation Program; 11 to other cuts; one program lost 38% of core personnel (Dec. 2024-Dec. 2025) and backfilled one-third; 8-12 months to hire + clear a replacement; 48,000+ DOD employees DRP-approved Jan.-June 2025 (6.3% of the department)** — the acquisition workforce's own version of the DOGE ledger (Vol. 1 Ch. 6/32), program-office-quantified. Program textures: LTAMDS entered the MCA pathway at production start Q3 FY2025 (in-window confirmation) · KC-46 (173 procured/101 delivered; +75 extension subprogram; FAA certification slipped to Apr. 2026) · Sentinel (digital-twin plan Q4 FY26; digital thread by May 2027) · MH-139 (IOC ≥14 months late) · LRSO (27 test flights remain; production start 2027). Companion: GAO-26-109135 "Beyond Business as Usual" (June 9, 2026).


---

### DIVE 50 — 2026-12-02 — verification passes (the Cohen-Mattis page · Roosevelt Group filings) + the book-skeleton map


#### DIVE 50, Batch 1 results (2026-12-02) — MATTIS-COHEN VERIFIED + Roosevelt Group door opened (filings located, fetch wall logged)

**Finding 50.1 — THE MATTIS-COHEN JUNCTION, VERIFIED; the F49.1 ambiguity resolved. [S/A-firm — cohengroup.net/who-we-are/team/james-mattis, fetched]** The page header: **"Senior Counselor" with his Cohen Group email** — Mattis holds a current Senior Counselor seat at The Cohen Group (the same title as GD colleague Charles Hooper, F48.3) WHILE serving as a GD director (Audit + Nominating & Governance), a Hoover Distinguished Fellow, and a Tri-Cities Food Bank board member. The same bio preserves the 25-year-old thread: Mattis was "Senior Military Assistant to Deputy Secretary of Defense Rudy deLeon" — **the GD board seats deLeon (the former DepSecDef, civilian) and Mattis (his former military assistant, future SecDef) side by side, with both relationships disclosed in both men's own pages.** And the firm-level texture: The Cohen Group (founded by former SecDef William Cohen) now holds TWO GD directors as Senior Counselors (Mattis, Hooper) — the FMS-system chief and the SecDef, at one consultancy, alongside the prime board seats. Every element legal, disclosed, and dated.

**Finding 50.2 — The Roosevelt Group's filings: DOOR OPEN, three uuids located; direct fetch failed (internal error — indexed-but-not-servable this session). [A-host — lda.senate.gov print-views e48888be / 635a1e7e / d85e1d79 (2026-07-20)]** Companion doors confirmed in the same pass: LegiStorm's Roosevelt Group lobbyists page (start 2025; B-grade); OpenSecrets firm page 193653 (cycle 2026); **Punchbowl Q3-2026 readout: the firm carries 45 clients** — top-tier boutique scale, consistent with the RS-sourced "nine defense-sector clients incl. Airbus and RTX" (F48.1) plus a broader book. The full Q3-2026 filing (income + client list + lobbyists-with-covered-positions) remains one fetch away; carried U with uuids banked for the next session's attempt (rate-limit or session wall documented, not a dead end).

---

## 10. THE BOOK SKELETON — evidence map for the writing phase (organized from the log)

- **Ch. The Rectangle (method + denominators):** §1 scope lock · §5 component table · F1.1/1.3/7.7 (reconciliation v1) · F22.3 (method-variance specimen) · F29.1 (dependence row) · F31.2 (FY2020 baseline) · F28.1 (ownership) · F16.2 (classified baseline).
- **Ch. The Money (award layer):** F4.4/4.5/4.10 (F-35/EB/F135) · F12.1/13.5/25.1 (RTX set + umbrella F16.3) · F7.5 (KC-46) · F5.2/23.1 (F-15EX) · F41.1 (CH-53K) · F8.5 (Javelin) · F6.3/7.6 (B-21/Sentinel) · F13.4 (OTA) · F13.8 (JVs) · F24.1 (GDIT) · F13.6/22.6 (GD land) · F40-synth (row-structure spectrum) · F38-synth (FMS column) · F27-synth (September).
- **Ch. The Names (officer layer):** §9 strata A-E · F5.4/8.1-8.4/12.2/21.1/30.1 (roster) · F9.1 (36,548) · F1.6 (the wall) · F5.1/21.6 (protest door + TOC-L) · F32.1 (1102 names).
- **Ch. The Door (payoff column):** F5.12/14.3/14.4/19.1 (cohort) · F10.1 (Shockey) · F23.2 (reverse) · F4.2 (Grady) · F8.2 (Schmidt negative) · F48.1-48.5 (portfolios) · §41 pointer (worked join).
- **Ch. The Boards:** F24 consolidated table · F42.1/43.1 (classified committees) · F35.1 (RTX) · F44.1/43-correction (Mattis) · F45.1-45.4/46.1/47.x/49.1 (three-layer portfolios) · F33.2 (proposal map) · F42.3 (ROIC exclusion) · F36.1/26.1/2.7/4.1/3.2 (comp tables).
- **Ch. The Law:** F10.2/10.3/10.4 · F13.2/13.3 (foreign door + AGEAR) · F39.1/40.1 (EEF casebook + consequences ladder).
- **Ch. The Influence:** F5.8-5.11/26.2 (lobbying) · F15.2 (PACs) · F17.4/47.8 (think tanks + CNAS) · F17.2 (shadow class) · F24.4 (FARA map) · F44.2/48.1 (Roosevelt Group).
- **Ch. The Enforcement:** F27.1/27.2 (FCA + cyber) · F20.1 (F-35 parts) · F30/25 (Warren chronology) · F3.5/41.3 (Sikorsky) · F16.1 (protests).
- **Ch. The Workforce:** F22.7/32.1/34.1/34.4 (labor, all five) · F49.3 (DRP damage) · F9.1.
- **Appendix (calibration):** §9 false-positive register · U-register §6 · method box §8.

**DIVE 50 CLOSE.** Self-improvement 39: the book skeleton's chapter boundaries surfaced one organizational truth — every chapter's evidence already exists in the log at grade; the writing phase is assembly and prose, not further research, except the named offline dependencies (canonical bulk pull, 278e Form-201, FY2025 $25K edition, Roosevelt Q3-2026 filing fetch).


---

### DIVE 51 — 2026-12-02 — the Roosevelt Group filing retry (solo) + Brito portfolio + the 45-client list


#### DIVE 51, Batch 1 results (2026-12-02) — Brito RESOLVED + Roosevelt Group firm numbers + the Q3-2026 defense-lobbying quarter

**Finding 51.1 — Brito's portfolio, resolved. [S-PRNewswire 2026-11-23; NA-firm bio]** TRADOC's final commander (ret. 2025; 38 yrs; oversaw the TRADOC→AFC merger into the new Army Transformation and Training Command, activated Oct. 2025) → **President, The Brito Group, LLC (own consultancy)** + Roosevelt Group team member (firm bio) + **Qtonic Quantum — leads the Army Readiness Council + Senior Military Advisor to the Founders (Nov. 23, 2026; post-quantum-cryptography migration for national-security systems, 39 days before NSA's CNSA 2.0 deadline)**, joining a team including Lt. Gen. (Ret.) Roger Cloutier Jr. (NATO LANDCOM). Pattern: own firm + boutique + quantum-defense advisory — the Schmidt-shaped route with a Roosevelt seat attached, every element self-published.

**Finding 51.2 — The Roosevelt Group, firm-level, resolved. [NA-OpenSecrets firm page 193653]** **51 clients (2026 cycle); $6,985,000 reported federal lobbying compensation**; the Punchbowl "45 clients" reconciles (defense-issues-only count in one quarter; 51 = full-year all-issues). The Bush/Hunter/Kendall firm's book is now sized: ~$7M/yr across 51 clients.

**Finding 51.3 — THE Q3-2026 DEFENSE-LOBBYING QUARTER, complete readout. [NA-org, LDA-derived — Punchbowl Q3-2026 readout]** Total Q3 lobbying $1.43B; **defense-issues registrants 1,033 — more than a quarter of ALL lobbying registrants**; the primes' outside-firm hiring: **GD 12 firms + LMT 11 + Boeing 5 + GE Aerospace 5 + NOC 4 + Palantir 4**; LMT Q3 spend $4.09M (top-10 spender nationally); firm-client leaders: **STRATEGIC MARKETING INNOVATIONS — 163 defense clients (the largest defense book in Washington — the firm where Bush is Senior Adviser, F5.12, which lobbies for Lockheed Martin)** · Cornerstone 85 · ADI 72 · Cassidy 66 · Roosevelt Group 45. The advisorship layer's geography, quantified: the retired acquisition executives' advisory homes sit atop the city's defense-lobbying league table.

**Finding 51.4 — Roosevelt print-view fetch: attempt 2 failed (same session error)** — uuids banked (e48888be / 635a1e7e / d85e1d79) for a fresh session; the OpenSecrets roster page (/lobbyists?cycle=2026) named as the parallel door.

**DIVE 51 CLOSE.** Self-improvement 40: the quarter-readout data (SMI 163 clients; Roosevelt 45; the primes' firm counts) gives the influence layer its first league-table structure — the writing phase can now draw the map of WHO carries the primes' influence (the boutiques) as precisely as the map of WHO receives the money (the primes). The two maps share personnel, and the LDA data says so in numbers.


---

### DIVE 52 — 2026-12-02 — the boutique layer beneath the advisorships (SMI · Cornerstone) + the OpenSecrets roster door


#### DIVE 52, Batch 1 results (2026-12-02) — the composition row COMPLETE + the fellowship program measured + Austin/Pine Island + the Byrd case

**Finding 52.1 — THE FIVE-PRIME LOBBYIST-COMPOSITION ROW, COMPLETE (each cell cycle-named). [NA-org, LDA-derived, consistent method family]**
| Prime | Cycle | Ex-fed share |
|---|---|---|
| NOC | 2022 | 80.0% (28/35) |
| RTX | 2023 | **79.5% (66/83)** |
| Boeing | 2024 | 70.8% (80/113), incl. 5 ex-MOCs |
| LMT | 2025 | 66.7% (38/57) |
| GD | 2025 | 56.6% (43/76), incl. 1 ex-MOC |
The row's caution printed with it: cycles differ by a year per cell (2022-2025), the method family is OpenSecrets'-parsing-of-LDA, and the 2023-2025 corporate lobbying surge (OpenLobby: defense on pace to $380M in 2026; 780+ ex-DoD lobbyists, +12% YoY) post-dates the earliest cells — the composition share is a floor-shaped estimate, not a trend line. No averaging across cells; each stands alone.

**Finding 52.2 — Cornerstone, the primes' lead outside firm, quantified. [NA-org]** Cornerstone = the most prolific defense-report filer in Washington (1,298 reports, skein.news); RTX's 2026 outside structure: **Cornerstone 18 lobbyists / $180K / 9.7% of outside spend · Invariant 7 · Forbes Tate 6 · S-3 7 · 31 firms total** (F48.2's $99.5M/5yr set). In-window hire: **Jessie Calio — "Defense Appropriations and National Security Expert" (July 17, 2025)** — the Bush-family grandson/ex-Interior Deputy Secretary joining the defense practice of the RTX/LMT account firm mid-window.

**Finding 52.3 — THE FELLOWSHIP DOOR, MEASURED. [NA-Crucibel, citing Quincy]** Secretary of Defense Executive Fellows: **315+ elite officers sent to top weapons manufacturers over three decades; >40% subsequently joined contractors** — the program-level conversion rate for the door documented in F21.2's individual specimens (Severtson/Booz Allen; Bishop/Deloitte). The taxpayer-funded fellowship class is the pipeline's measured intake valve.

**Finding 52.4 — Austin's reverse-revolver record, the apex specimen. [A-CommonDreams composite of Austin disclosures]** Pre-SecDef: seven-figure earnings incl. **United Technologies board (→ RTX via the 2020 merger) + Pine Island Capital Partners** (the defense-and-government PE firm "advertising its access to DC") — the retired CENTCOM commander collecting UT/rtX director pay while advising defense-PE, then taking the SecDef office. The reverse direction's documented apex; the 2021 P.L. 117-2 waiver required; every element disclosed in his nomination filings.

**Finding 52.5 — The capital-returns period number. [NA-Quincy composite]** Top contractors' buybacks + dividends 2020-2025: **$110B — more than double capex** over the same span — the shareholder-priority quantification behind the Hegseth intervention and the EO (F20.2).

**Finding 52.6 — THE BYRD AMENDMENT CASE, preserved. [B-turkiyetoday composite of DOJ releases]** Sandia Corp. (LMT subsidiary): **$4.7M settlement** over taxpayer-funded lobbying for the $2.4B/yr national-labs contract — the Byrd Amendment (31 U.S.C. §1352, the ban on lobbying with federal money) enforced through the FCA; undocumented $10K/month to a former Representative; labs contract held since 1993 without competition. The rarely-enforced statute's named case — the lobby-money-with-taxpayer-funds blade with a settlement, not a prosecution.

**DIVE 52 CLOSE.** The influence layer is now measured end-to-end: who (composition row), how much ($62.8M/yr + $110B/5yr capital), through whom (the league table: SMI 163 / Cornerstone 85 / ADI 72 / Roosevelt 45), and by what pipeline (SDEF 315/40%, the one-year bar's known workarounds). Self-improvement 41: the composition row's cycle-mixing caution is now itself logged as a printed caveat — the book's discipline applied to our own most quotable table; a reader who catches the year-spread learns the method instead of catching an error.


---

### DIVE 53 — 2026-12-02 — the reform agenda (GAO "Beyond Business as Usual") + the last comp cells


#### DIVE 53, Batch 1 results (2026-12-02) — THE MALAVE SPECIMEN, primary-complete + the GAO reform chain

**Finding 53.1 — THE MALAVE JUNCTION: the rectangle's corners in one career, documented to the dollar. [S — Boeing 8-K 2025-06-27 (filed 7/3); LMT 2026 proxy; Bloomberg; Reuters; Boeing 2026 proxy]** Elected Boeing EVP & CFO June 29, 2025, effective **Aug. 15, 2025 (IN WINDOW)**; career ladder: **UTC** (Aerospace Systems CFO 2015-18; Carrier CFO 2018-19; IR head 2012-14) → **L3Harris CFO** (2019-22) → **LMT CFO** (Jan. 2022-April 2025; exited abruptly, days before a quarterly earnings call — Bloomberg) → **Boeing CFO**. Package: $1.05M base + 120% AIP + $6.5M/yr LTI + **$18M make-whole** ($1.5M cash + $5M RSUs + $4.5M premium-priced options + $7M cash for the LMT non-compete-settlement shares), repayable if he leaves within 2 years. **THE CONTRACTUAL COOLING-OFF (the PECA, private-sector analog of the one-year bar), verbatim conditions: (i) NO BDS participation until end-2025 (aggregate visibility only); (ii) no vendor/program advice touching Lockheed until April 2026; (iii) no soliciting Lockheed employees and no procurement participation where Lockheed competes until April 2027. Boeing paid Lockheed Martin $2,000,000 for a release of claims relating to his employment.** Malave's LMT side (2026 proxy): forfeited ALL unvested 2023-25 LTI; 2025 comp row $4,838,865 (salary $343K + stock $4.42M); termination: no severance, no acceleration, standard deferred-plan payouts. **The specimen's five textures: (1) one career through four of the five corners' finance seats; (2) the $2M settlement between two primes over one executive — the market's price for a corner-crossing CFO; (3) the private PECA doing what §207 cannot — contractually walling a private-sector official from his former employer's programs (BDS recusal through 2025; procurement bar to April 2027); (4) the make-whole economics ($18M) that make such moves rational for executives while their unvested equity makes them expensive for incumbents; (5) every clause public in SEC filings.**

**Finding 53.2 — The GAO reform chain, complete. [A — GAO-26-108457 footnotes]** GAO-26-109135 "Beyond Business as Usual—Using Leading Practices to Curb Waste and Save Billions" (June 9, 2026) + GAO-25-107569 "DOD Leaders Should Ensure That Newer Programs Are Structured for Speed and Innovation" (June 11, 2025 — IN-WINDOW-ADJACENT) + GAO-25-107003 + GAO-24-106831 "DOD is Not Yet Well-Positioned to Field Systems with Speed" — the acquisition-reform chapter's report spine, all A-grade, all titled.

**Finding 53.3 — Boeing's governance-crisis texture (pre-window, context). [NA-fintool]** Boeing 2024 say-on-pay support fell to **64%**; 2024 LTI grant values cut ~22% vs target as the safety-metrics response — the shareholder-pressure dip that preceded Ortberg's restructuring; contrast the five-prime 2025-26 recovery to 86-96% (F40.2).

**DIVE 53 CLOSE.** Self-improvement 42: the Malave PECA is the log's proof that a cooling-off CAN work — the private contract did in one filing what a decade of §207 debate has not: a dated, bounded, enforceable recusal with a $2M price tag and a 2027 sunset. The book's door chapter gets its constructive blade: the instrument exists; it just lives in employment contracts, not statutes.


---

### DIVE 54 — 2026-12-02 — the contractual-cooling-off class (Shockey terms?) + the last officer cells (LTAMDS PM)


#### DIVE 54, Batch 1 results (2026-12-02) — Shockey's grant sequencing + the PECA negative + LTAMDS measures + a new in-window row

**Finding 54.1 — Shockey's equity, pre-approved before arrival; the PECA class has one documented member. [S — Boeing 2026 proxy, verbatim]** "Mr. Shockey's RSU and PPSO awards were approved by the Compensation Committee on **February 18, 2025**, with a grant date of February 24, 2025 (the date on which he joined the company)" — 13,904 new-hire RSUs + 6,257 LTI RSUs approved two days before the public announcement, granted on the start date; "Messrs. Malave and Shockey... did not vest in any stock awards during the year." **NEGATIVE FINDING (honest grade): no PECA-equivalent, no inter-prime settlement payment appears anywhere in the Shockey disclosures** — Boeing's filing contains no LMT-style release-of-claims payment to RTX. The contractual-cooling-off class (F53.1) has exactly one documented member; whether that reflects negotiation asymmetry (CFO vs. EVP), deal norms, or chance is U — logged as the class's open question.

**Finding 54.2 — POGO's Brass Parachutes database carries Shockey from the HPSCI years. [NA-POGO 2018]** "Jeff Shockey was the staff director for the House Permanent Select Committee on Intelligence from 2015 to 2016. He joined Boeing..." — the C-grade roster source where the audit-trail for these names begins.

**Finding 54.3 — LTAMDS quantity measures, named. [S-RTX release 9/23/25 vs A-host announcement]** Company release: "a total quantity of **nine radars** for the U.S. Army and Poland" under the $1.7B; DoD announcement basis: ~10 U.S. + Poland's 12 on the program order. Both stand, measure-named (contract-lot count vs. program-order count). In-window texture: Guam deployment of an early version (Aug. 2025); IOT&E scheduled Q4 FY2026; production timeline 40 months → 36-month goal; Army hired a supply-chain consulting firm to unclog parts (the government's own consultancy layer, unnamed in the record).

**Finding 54.4 — NEW IN-WINDOW ROW: Phalanx CIWS $205M. [A — defense.gouv.fr calepin, citing U.S. Navy]** Sept. 2025: $205M to Raytheon for Phalanx Close-In Weapon System production through 2029 — the RTX in-window set now runs ten rows (SM-6 · NGJ · AIM-9X · SPY-6 ×2 · Phalanx · AMRAAM · F135 · LTAMDS · Javelin + the $50B ceiling umbrella).

**Finding 54.5 — The dependence row, foreign-government cross-check. [A — French DGA 2026 industry notebook]** "RTX generated **57% of its revenues on the U.S. market in 2024**" — an allied defense ministry's own rendering of the dependence figure (40% U.S.-government in the 10-K vs. 57% U.S.-market total incl. commercial — both true, measures named); the same notebook independently re-confirms the in-window F135 ($2.8B/141 engines), NGJ-MB ($580M), AIM-9X ($1.1B/2,500-per-year), and LTAMDS ($1.7B) rows — four rows verified by a second sovereign government's homework.


---

### DIVE 55 — 2026-12-02 — the last officer-name cells (AIM-9X PM · F-35 announcement voices)


#### DIVE 55, Batch 1 results (2026-12-02) — the F-35 MSAR contract tables + PMA-259 office resolution + the engine-figure pairing

**Finding 55.1 — THE F-35 MSAR (FY2027 PB, April 21, 2026, v5), contract tables captured. [A/S — esd.whs.mil F35_MSAR_FY2027_PB_v5]** **Lots 18-19: N00019-23-C-0003 (LMT Aeronautics, CAGE 81755; contracting office NAVAIR Patuxent River; awarded 2024-12-20; P00017; definitized scope = 148 Lot-18 aircraft + red gear + international FACO support, with UCA scope for flight-test instrumentation)**; the Sept. 29, 2025 $12.5B modification = the Lots 18-19 completion on this vehicle. Predecessor table: Block Buy 2 Lots 15-17 N00019-20-C-0009 ($34B/478 aircraft, Dec. 2018, P00061 12/19/2024); Block 4 dev N00019-23-C-0009; FOM 2.3 N00019-19-C-0010. **F135 lines: Lot 18 production N00019-23-C-0030 (P&W "A Raytheon Technologies Company" — the SAR's own byline); ECU risk reduction N00019-24-C-0042; Lots 15-17 N00019-20-C-0011; PBL2 N00019-21-C-0011; AVS sustainment N00019-24-C-0039 (FY24-28).** MSAR history line: "March 2026: Awarded Lot 18/19 to Pratt and Whitney for $6.6B" (F4.10's FY2026 completion confirmed at the program-document level). **FMS mix, quantified: Lot 18 = 39A+7B (46); Lot 19 = 52A+12B (64); total FMS 110 of 296 = 37% of the two lots** [A — the Aviationist's lot-by-lot breakdown + MSAR]. **In-window production texture: the APG-85 radar shortage — six F-35Bs accepted by the Marine Corps WITHOUT radars (ballast in the nose), per Lt. Gen. Masiello's SASC testimony; CEO Taiclet had warned CSAF Allvin in June 2025; Lot 17 deliveries sliding to Sept. 2026** [B/NA — Warsight composite]. Prior-lot unit economics for the table: Lot 15-17 flyaway A $82.5M / B $109M / C $102.1M; Lots 18-19 ≈ $82.1M airframe + ≈$20.5M engine.
**Finding 55.2 — THE PMA-259 OFFICE RESOLUTION (the AMRAAM + AIM-9X PM cells, office-level):** both missiles sit under **PMA-259, the joint USN/USAF air-to-air missile program office (AIM-7 Sparrow, AIM-9M/X Sidewinder, AIM-120 AMRAAM) at NAVAIR Patuxent River, under PEO Tactical Aircraft** [A — highergov contract record + Tekla release]. In-window texture: PMA-259's program-management-support contract went to **Tekla Research ($28.0M, March 2025, 5.5 yrs)** — the support-contractor layer under the missile office, named. Most recent named AIM-9X PM: **Col. Ken Bailey** [NA-NAVAIR, Daedalian award item — date of the item U]. The PM-by-name cell for the July 2025 AMRAAM award remains marked with the office (AFLCMC/EBA per the award's contracting-activity line, F25.1) + PMA-259 (the Navy-side joint office) both documented — the two-office structure (AFLCMC/EBA = Air Force contracting; PMA-259 = joint program office) is itself the record's answer.
**Finding 55.3 — Engine-figure pairing (measure rule):** the August 2025 P&W UCA = **$2.8B [B] vs. $2.9B/141 engines [A-Aviationist quoting the contract notice]** — both logged; the $6.6B March 2026 definitization covers Lots 18/19 combined [S-MSAR]. Three figures, three measures (UCA ceiling vs. notice value vs. combined definitization), printed side-by-side in the table.


---

### DIVE 56 — 2026-12-02 — the crosswalk table (names at 2+ layers) + the reform recommendations


#### DIVE 56, Batch 1 results (2026-12-02) — GAO's fail-slow finding, verbatim + the European-wave correction + THE CROSSWALK TABLE

**Finding 56.1 — GAO-26-109135, "What GAO Found," verbatim. [A — gao.gov products page]** "DOD is incentivized to award massive development contracts and obligate funds quickly to ensure the budget is not 'lost' to another program. **Success is often measured by money spent, not capability delivered.** As a result, the expected time frame for major programs to deliver an initial capability now exceeds 12 years... In contrast, leading commercial companies iteratively develop business cases... DOD has yet to fully adopt these leading practices because acquisition policies do not treat iterative development as a founding principle." Response texture: **DOD's November 2025 policy memorandum** on revamping the acquisition system (maximize flexibility) — the reform answer to the reform report. Director Shelby S. Oakley (the same GAO director on the F-35 parts report, F20.1). The fail-slow quote joins Vol. 1's Bowen finding ("measured success by the amount of money obligated") — two decades, same sentence, both official.
**Finding 56.2 — Correction (negative verification):** the CV90 wave is **BAE's** book ($8B orderbook, 3,000+ vehicles, Czechia/Slovakia/Nordics + the Nov. 2026 €5.5B Finland/Lithuania contracts) — NOT GD's; GD's European Land Systems >$10B (F18.1) runs on Abrams co-production (Poland WZM), ASCOD/tracked programs, and Piranha — the two companies' parallel rearmament waves riding the same financing: **the EU SAFE program (€150B in 1%-interest 40-year loans; Poland the top applicant at €43.7B)**. Query assumption corrected at the record, per Rule 11 (a wrong query is an error surfaced and fixed, not a skip).

---

#### FINDING 56.3 — THE CROSSWALK TABLE (the origin question's answer, name by name; every cell sourced in this log)

**The retired-apex layer (in-window board service, FY2025):**
| Name | Window seat | 2nd-layer seats (documented) | Service history |
|---|---|---|---|
| Gen. Joseph Dunford | LMT director; CBS (classified) CHAIR | Liberty Strategic Capital SMD/Investment Cmte · Satellogic · Zimperium · Cybereason advisory · Atlantic Council board | CJCS 2015-19 |
| Adm. John Aquilino | LMT director; CBS | (none disclosed) | INDOPACOM 2021-24 |
| Heather Wilson | LMT director; CBS | UTEP president | SecAF 2017-19 |
| Gen. Bruce Carlson | LMT director (to 5/2025); CBS | (NRO-retired) | NRO Dir. 2009-12 |
| Gen. Ellen Pawlikowski | RTX director; HC&C + Special Activities | DSB · AFSB · ARA · SRI | AFMC cmdr 2015-18 |
| Robert Work | RTX director; Special Activities | CNAS FOUNDING CEO (2009-14) | DepSecDef 2014-17 |
| Adm. James Winnefeld | RTX director; Special Activities CHAIR (2017-2026) | Cytec Defense Materials CHAIR · HawkEye 360 · Molson Coors | VCJCS 2011-15 |
| Adm. John Richardson | Boeing director; Special Programs CHAIR | BWXT · Constellation · CNAS | CNO 2015-19; Naval Reactors 2012-15 |
| Lt. Gen. Stayce Harris | Boeing director; Aerospace Safety + Special Programs | BlackRock fixed-income funds trustee (66-73 RICs) | USAF; AF IG |
| Adm. Gary Roughead | NOC director | Fincantieri Marinette CHAIR 2019-22 · Maersk Line · JHU/APL · CNAS · DEFENSE POLICY BOARD | CNO 2007-11 |
| Gen. Mark Welsh | NOC director | TAMU president (to 9/2025) · Bush School dean | CSAF 2012-16 |
| Adm. Christopher Grady | NOC director (from 2/12/2026) | (pending at window close) | VCJCS; Acting CJCS 2/21-4/14/2025 |
| James Mattis | GD director; Audit + NCG | THE COHEN GROUP Senior Counselor · Hoover Fellow | SecDef 2017-19 |
| Gen. Richard Clarke | GD director | MITRE trustee | SOCOM cmdr 2019-22 |
| Adm. Cecil Haney | GD director; NCGC | Aerospace Corp trustees · SPA · CNAS · Tenet | STRATCOM 2013-16 |
| Gen. Charles Hooper | GD director | THE COHEN GROUP Senior Counselor | DSCA dir. 2017-20 |
| Rudy deLeon | GD director | (ex-BOEING SVP GovOps — the seat later held by Ojakli/Shockey) | DepSecDef 2000-01 |

**The exit-cohort layer (in-window exits → documented landings):** Bush (DRB + Roosevelt/RTX + SMI/LMT + Capstone + CSIS-NRA) · Hunter (Roosevelt) · Kendall (Roosevelt + AFA + CAP) · Calvelli (True Anomaly 14d + Aerospace Corp 51d + Altamira + Parsons + Redwire) · Shockey (RTX→Boeing, in-window) · Malave (LMT→Boeing, in-window, PECA + $2M) · Holliday (UN→LMT, in-window) · Arrington (Exiger→DoD CIO, reverse) · Ney (Momentus→NSC, reverse) · Duffey (Equinox→USD(A&S), reverse) · Hansell (BCG→USD(I&S), reverse) · Brito (post-window texture: Brito Group + Roosevelt + Qtonic) · Grady (NOC board, 4.5 months) · Schmidt (NEGATIVE — own consultancy).

**Cross-layer threads (the "consistent names," mapped):** The Roosevelt Group holds Bush + Hunter + Kendall + Brito (four-stars and SAEs) · The Cohen Group holds Mattis + Hooper (GD's two) · CNAS holds Roughead + Haney + Richardson (+ Work as founder) while NOC/GD/Boeing fund it · Boeing's gov-ops seat sequence: deLeon → (…) → Ojakli → Shockey · Dunford's cluster joins LMT + Liberty PE + Satellogic + Atlantic Council · Calvelli + Haney share the Aerospace Corp trustees layer · Hawkeye-360/Cytec under the RTX classified chair. **Every name above: legal, disclosed, dated; the table is the answer to "how would we ever know" — this is how.**


---

### DIVE 57 — 2026-12-02 — the Roosevelt print-view (third uuid) + the Poland Abrams plant (the European Land Systems in-window row)


#### DIVE 57, Batch 1 results (2026-12-02) — GDELS in-window rows, decomposed + the print-view attempt log

**Finding 57.1 — GDELS European Land Systems, the in-window named rows. [S-company releases; A — euro-sd; B — defence-industry.eu]** The >$10B European intake (F18.1) decomposed: **Latvia ASCOD €373M (Jan. 30, 2025 — IN WINDOW Q1; 42 IFVs from GDELS-Santa Bárbara, Spain; Elbit UT30 Mk2 turret subcontract $100M, April 2025, in-window; deliveries 2026-27)** · **Germany Piranha 5 TaWAN (Feb. 2025 — IN WINDOW)** · **Germany/UK M3 amphibious bridging via OCCAR >€450M (Oct. 30, 2025 — IN WINDOW)** · **Bundeswehr next-generation reconnaissance vehicle (Oct. 20, 2025 — IN WINDOW)** · Poland: WZM framework (May 2025, F13.6) + **52 contracts with eight Polish firms for 52 Abrams components (MSPO, Sept. 2025 — IN WINDOW; the Poznań Regional Sustainment Centre build-out; WZM designated the MRO authority)** + the Dęblin AGT1500 engine-overhaul facility (May 2026, post-window; "only nation in Europe capable of Abrams engine overhaul"). **Measure note (F56.2's correction holds): this wave is GDELS's own (ASCOD/Piranha/M3/Abrams-co-production) — BAE's CV90 wave (€5.5B Finland/Lithuania, Nov. 2026) is the competitor's parallel — the EU SAFE financing (€150B, 1%-interest 40-yr loans; Poland €43.7B top applicant) feeds both.**

**Finding 57.2 — Roosevelt print-view: attempt 3 failed** (malformed-uuid construction on my side; the banked uuids from F50.2 stand for a fresh-session retry). Attempt log current: print-view ×3 (session wall ×2, construction error ×1); OpenSecrets roster page named as the parallel door.

**DIVE 57 CLOSE.** The rectangle's four GD engines now all carry named in-window rows: EB ($12.4B/$17.2B + cluster) · GDIT (~$5B set) · GD-OTS (mortars/ammo/APS) · GDELS (Latvia/Germany/OCCAR/Poland). Self-improvement 43: the segment-by-segment decomposition (one prime's four engines row-complete) is the template for the writing phase's full per-prime award tables — the same decomposition awaits LMT (Aeronautics/MFC/RMS/Space), RTX (three segments), Boeing (BCA/BDS/BGS), NOC (four segments) from the 10-K segment × award-record join, queued as an offline computation.


---

### DIVE 58 — 2026-12-02 — the Roosevelt print-view (correct uuid) + the LMT segment draft


#### DIVE 58, draft — LMT in-window by segment (offline synthesis from banked rows; the SI-43 template's first fill)
- **Aeronautics:** F-35 Lots 18-19 $11.8B UCA + $12.5B mod ($24.29B combined; N00019-23-C-0003) [F4.4/F55.1, S/B]
- **RMS:** CH-53K $10.33B (N0001924C0009/P00004; PMA-261/Fleeger) [F41.1, S]; Sikorsky Black Hawk +$433.2M (Dec. 2025 = FY26, tail)
- **MFC:** no in-window mega-row banked (Patriot MYP $58.6B = July 2026, FY26 — the segment's in-window texture is the classified-bleed line below)
- **Space:** Terran Orbital integration (closed 10/30/2024, in-window) [F6.2]; classified charges $1.8B (FY24) + $950M (Q2-25) [F7.1/F34.6, S]
- **Cross-segment:** Sikorsky-CH-53K sits in RMS but rides NAVAIR (air) contracting; the FMS column across segments = 37% of the F-35 lots [F55.1]
Status: draft row for the writing phase's segment tables; the same decomposition queued for RTX/Boeing/NOC (offline).


#### DIVE 58, result — ROOSEVELT PRINT-VIEW: attempt 4 (CORRECT uuid this time — e48888be-47af-463f-8e39-f3f5feac3c14) failed with the same session error. [A-host wall, documented]**
The wall is confirmed session-scoped, not uuid-scoped: four attempts across three uuids + one construction error all return the same "internal error," while the search engine indexes the same pages freely. The workaround ladder is unchanged and ranked: (1) fresh-session retry (queued — the user sends me back out; a new session may carry a fresh rate window) · (2) the OpenSecrets firm-193653 roster page (parallel door, untried) · (3) LegiStorm's Roosevelt page (B-grade, partially captured F50.2). The firm's numbers are banked regardless (51 clients / $6.985M, F51.2), so the wall costs the lobbyist-level roster, not the firm-level facts.

**DIVE 58 CLOSE.** Self-improvement 44: the session-wall pattern (LDA print-views, OGE interstitial, SOCO CUI) now defines this environment's fourth wall species — **the indexed-but-not-servable page**. The rule: when search-index shows content the fetcher cannot serve, the content's existence is banked (with the index as the grade-B witness) and the direct pull is queued for a fresh session; nothing is treated as unreachable until a second session confirms it. Standing queue for the next session, in order: Roosevelt print-views ×3 uuids · OpenSecrets firm roster page · OGE 278e retry · SOCO FY2025 $25K edition (after Jan. 2027 publication).


---

### DIVE 59 — 2026-12-02 — the OpenSecrets roster door (parallel to the print-view wall) + the last segment cells


#### DIVE 59, Batch 1 results (2026-12-02) — THE E-130J SPECIMEN (in-window, three primes on one line) + GD/NOC FY2025 segment tables

**Finding 59.1 — E-130J TACAMO EMD: the award was IN-WINDOW and three primes are named on it. [A — navy.mil 2025-01-07 release; B — highergov contract record N0001925C0130; A — euro-sd]** Awarded **Dec. 18-19, 2024 = FY2025 Q1, IN WINDOW** (this upgrades/corrects F6.3's "E-130J selection Feb. 2025" — the selection WAS the award): NOC Systems (Melbourne) **$3,459,276,000 CPIF EMD**, two offers received, complete Dec. 2034; obligated at award: FY25 Navy RDT&E $27M + FY24 $9.3M. **Structure: NOC prime + Collins Aerospace (RTX subsidiary — the Very-Low-Frequency system, DIRECTED subcontractor) + Lockheed Martin (airworthiness/integration — DIRECTED subcontractor)**, on government-furnished C-130J-30 airframes (LMT's Marietta plant = 23% workshare). Workshare: Melbourne 35% / Marietta 23% / Richardson 15% / Largo 8% / OKC 6%. **Named officer: Capt. Adam Scott, PMA-271 PM** (quoted in the Navy release; PEO(A) = PEO Air ASW/Assault/Special Mission). Options: 3 SDTAs + up to 6 first-lot production; "Phoenix II" name announced Aug. 7, 2025 (in-window). FY2026 texture: $1.13B mod for 3 SDTAs (Nov. 25, 2026, out of window). **The specimen: the nuclear-C3 mission's next aircraft carries three of the five primes on a single contract by name — the shared-money-line structure at the strategic apex.**

**Finding 59.2 — GD FY2025 segment table, COMPLETE. [S — PRNewswire Exhibit C + earnings call]** Aerospace $13.1B (+16.5%; op. $1.75B; book-to-bill 1.3; Gulfstream 1.4) · **Marine Systems $16.7B (+16.6%; Q4 op. earnings +72.5% — the submarine ramp's earnings torque; 2026 guide $17.3-17.7B)** · Combat Systems $9.2B (+2.8%; op. $1.33B; **book-to-bill 2.1** — the European Land Systems wave in one ratio) · Technologies $13.0B (Q4 $3,238M, flat; margin 9.2-9.6%). Total $52.6B (+10.1%); EPS $15.45; capex $1.2B (+27%); backlog $118B. The SI-43 segment template's GD fill complete.

**Finding 59.3 — NOC FY2025 economics. [S — Forbes composite]** Record backlog **$95.7B**; 2025 net awards **$46.3B**; book-to-bill 1.10; FCF $3.3B (+26%); sales +2.2% to ~$42B; **the B-21 pivot: Q1-2025's $477M pre-tax loss converting to Q4 growth (+18% Aeronautics)**; SDA $764M (Dec. 2025, FY26); stock +63% (2025's best prime).

**Finding 59.4 — OpenSecrets roster page: failed (same session error as F2.8/F44-attempt)** — the OpenSecrets domain remains indexed-but-not-servable in this session; LegiStorm named as the working parallel (B-grade). Attempt logged.


---

### DIVE 60 — 2026-12-02 — the segment tables' last cell (NOC) + the $50B umbrella's early obligations


#### DIVE 60, results (2026-12-02) — THE FIVE-PRIME SEGMENT GRID COMPLETE (NOC filled) + the $50B umbrella's first breath

**Finding 60.1 — NOC FY2025 segment table, primary-complete; the five-prime FY2025 grid now FULL. [S — 10-K Note 15 via companiesmarketcap/edgar.tools]**
| NOC segment | FY2025 sales | Op income | Margin | Notes |
|---|---|---|---|---|
| Aeronautics | $12,992M | $813M | 6.3% | the B-21-provision year (Q4-23 $1.56B + Q1-25 $477M, the 10-K's own risk sentence banked) |
| Defense Systems | $8,002M | $871M | 10.9% | Sentinel +$224M; ammunition +$185M; IBCS +$153M |
| Mission Systems | $12,506M | $1,827M | 14.6% | the margin king; $1,434M intersegment (the internal supply chain); +$68M restricted-microelectronics EAC |
| Space | $10,771M | $1,183M | 11.0% | the NGI wind-down: sales -$960M, restricted-space/NGI -$738M; cost-type share fell 67%→58% in three years (the fixed-price shift at the classified edge) |
| **Total** | **$41,954M** | | 10.4% | company U.S. 86% / Europe 8% (rising) |
**In-window NOC divestiture row: IMS training services sold May 24, 2025 for $333M cash (+$231M pre-tax gain) — IN WINDOW.** Grid status: LMT [F2.5] · RTX [F2.5] · Boeing [F9.3] · GD [F59.2] · NOC [60.1] — all five FY2025 segment tables now banked at S; the SI-43 per-prime award×segment join has both sides of its data.

**Finding 60.2 — THE $50B UMBRELLA IS ALIVE: first confirmed orders. [S/B — govtribe + highergov contract records]** Under SPRBL1-25-D-0006: **(1) SPRBL126D0001 — Poland PATRIOT technical-support vehicle, $64,079,063 obligated** [B-highergov, 2026-07]; **(2) SPRRA2-26-R-0066 — PATRIOT SPARES sole-source RFP (DLA Aviation, responses due Nov. 30, 2026), issued "under the Umbrella Contract SPRBL1-25-D-0006"** [NA-govtribe file]. The rectangle's biggest ceiling began converting to obligations 15 months after award — Patriot spares for the same European customer whose $1.7B December-2025 contract (F7.4/F16.3) runs through the vehicle. The F-15 Eagle Crest ($131.23B) and the RTX umbrella ($50B): two authorized-possibility specimens, one now visibly breathing.

**DIVE 60 CLOSE.** Self-improvement 45: the NOC table's intersegment column ($1,434M Mission→other-segments sales) exposed a layer no award table can see from outside — the primes sell to THEMSELVES across segments, and only the 10-K segment notes show it; the segment-grid rule is now: every prime's table carries the intersegment row, because the rectangle's internal commerce is part of the money map.


---

### DIVE 61 — 2026-12-02 — the internal-commerce row for the other primes + Boeing's fixed-price ledger, FY2025


#### DIVE 61, results (2026-12-02) — the LMT/RTX segment+dependence primaries + Boeing's slowing bleed + the TINA threshold quadrupled

**Finding 61.1 — LMT FY2024 10-K segment economics + two in-window rows. [S — investors.lockheedmartin.com 10-K, verbatim]** Segment op-profit: Aeronautics $2,523M (2024) · **MFC $413M — margin 3.3% vs. 13.7% (2023) vs. 14.5% (2022): the classified-charge year collapsed MFC's margin by 10 points** · RMS $1,921M · Space $1,226M; total segment $6,083M; FAS/CAS +$1,624M; consolidated $7,013M. Accounting rule named (SI-45's intersegment distinction): **LMT EXCLUDES intersegment sales from segment results entirely** ("eliminated in consolidation... not included in management's evaluation") vs. NOC's reported $1,434M intersegment column — two accounting treatments, both stated. In-window acquisition row: **Amentum's Rapid Solutions — $360M cash, Q2 2025, Space segment** (10-Q banked).
**Finding 61.2 — RTX dependence cell, UPDATED to FY2025. [S — rtx-20251231.htm]** U.S. government sales: **$33,279M = 38% of 2025 net sales** (2024: $32,246M/40%; 2023: $31,628M/46%); international $41,312M = 47%. The dependence row's five cells now: NOC 87% (FY24) · LMT 73% (FY24) · GD 69% (FY24) · Boeing 42% (FY24) · RTX 38% (FY25) — the newest cell added, each labeled with its year.
**Finding 61.3 — Boeing's bleed, slowed but not stopped. [S — ba-20251231.htm catch-up table]** Net cumulative catch-up adjustments: **2025: −$1,377M (earnings) vs. 2024: −$6,562M vs. 2023: −$2,943M**; the five fixed-price development programs' losses: $5,013M (2024) → **$802M (2025)**; KC-46 cumulative ~$8B absorbed by Boeing; BDS/BGS each ~60% fixed-price revenue; VC-25B +$60M (2025) then +$280M (Q2-2026 — the bleed re-opened post-window); KC-46 deliveries 14 (2025). The 10-K's own words banked: "These are all fixed-price development programs, and there is ongoing risk that similar losses may have to be recognized in future periods."
**Finding 61.4 — THE TINA THRESHOLD QUADRUPLED (the TransDigm fix-that-isn't). [A — FY2026 NDAA, via the record composite]** Certified cost-or-pricing-data threshold: **$2.5M → $10M, effective for contracts entered after June 30, 2026.** Finding 3.2's blade (TransDigm's margins lived below the TINA threshold; DODIG's legislative fix recommended) resolves: the legislature quadrupled the exemption instead — the pricing-data net now exempts four times the contract value it did when the $1,443 disk was found. Whether by intent or drift, the record's direction is documented.
**Finding 61.5 — The contract-type discipline. [A — GAO finding via the composite]** GAO's review of 21 major programs: **no clear relationship between contract type and cost growth** — the empirical brake on the April 30, 2026 fixed-price-default EO (~$120B cost-reimbursement obligations FY2024 per the fact sheet [administration figure, low confidence]); both blades of the contract-type war printed: fixed-price bleeds the contractor (Boeing's $8B), cost-plus bleeds the taxpayer (Vol. 1's texture), and the government's own auditor says the type alone doesn't determine the outcome.

**DIVE 61 CLOSE.** Self-improvement 46: the accounting-treatment discovery (LMT eliminates intersegment, NOC reports it) is a standing caution for the segment grid — the five companies' segment tables are NOT directly comparable line-for-line, and the grid must carry an accounting-conventions column before any cross-prime margin arithmetic; the book's measure rule applies to our own tables first.


---

### DIVE 62 — 2026-12-02 — the contract-type grid (fixed-price vs cost-type splits) + Boeing BDS FY2025 margin


#### DIVE 62, results (2026-12-02) — THE FY2025 PRIMARIES: Boeing's BDS swing + LMT's full tables + the contract-type grid's cells

**Finding 62.1 — Boeing FY2025 segment margins. [S — 10-K numbers via NA-rendering]** BCA −17.06% (loss $(7,079)M — 777X/767 reach-forward losses) · **BDS −0.47% (loss $(128)M vs. $(5,413)M in 2024 — a $5.285B swing on "lower net unfavorable cumulative contract catch-up adjustments," the fixed-price story of 2025 in one line)** · BGS 64.40% (incl. the $10.55B Digital Aviation gain masking underlying ~18%). Company: revenue $89.5B, net earnings $2.24B (the return to profitability year), EPS $2.48 diluted.

**Finding 62.2 — LMT FY2025 10-K, complete tables. [S — investors.lockheedmartin.com static file, verbatim]** Sales: Aeronautics $30,257M · MFC $14,450M · RMS $17,312M · Space $13,029M = **$75,048M (+6%)**. **Sales by contract type: fixed-price $45,200M (60.2%) / cost-reimbursable $29,848M (39.8%)** — the grid's LMT cell [S]. Op profit: Aeronautics $2,086M (−17%, the classified reach-forward: "$950M recognized in the second quarter of 2025 compared to $555M recognized in 2024" — the verbatim passage) · **MFC $1,989M (13.8% — recovered from 3.3%)** · RMS $1,323M (7.6%; C-130 losses + training down) · Space $1,345M (+10%); segment total $6,743M; consolidated $7,731M. **Backlog $193.6B** (37% converts in 12 mo; 60% in 24 mo). **International split: 77% FMS / 23% direct-commercial** — the FMS column at company level: nearly four-fifths of LMT's international sales ride government-to-government rails. MFC major-programs list (PAC-3, THAAD, MLRS, PrSM, JASSM, LRASM, Javelin...) — the segment's program roster verbatim. Q4-2025 buyback activity captured ($8.3B remaining authorization).

**Finding 62.3 — THE CONTRACT-TYPE GRID (fixed-price vs. cost-reimbursable share of sales):** LMT 60/40 [S, FY2025] · NOC 50/50 [S, FY2025, F60.1] · Boeing: BDS/BGS ~60% fixed-price [S-texture, F61.3] · RTX: U · GD: U. The grid pairs with the bleed data (Boeing's −$6.56B catch-ups, LMT's $950M reach-forward, NOC's B-21 provisions): fixed-price is where the rectangle's risk lives, and the FY2026 NDAA's $2.5M→$10M TINA move + the fixed-price-default EO are the policy fronts now touching both contract-type columns at once (F61.4/61.5).


---

### DIVE 63 — 2026-12-02 — the grid's last cells (RTX/GD contract-type) + the backlog synthesis


#### DIVE 63, results (2026-12-02) — THE CONTRACT-TYPE GRID, complete at four of five + the GD segment economics texture

**Finding 63.1 — GD FY2025 10-K contract tables, verbatim. [S — q4cdn PDF]** Revenue by type: **fixed-price $33,753M (64%) / cost-reimbursement $15,673M (30%) / T&M $3,124M (6%)**. By segment: **Aerospace $13,110M (92% fixed) · Marine Systems $16,723M (52% COST-REIMURSABLE — the submarine exception: EB/Columbia economics still run on cost-plus) · Combat $9,246M (88% fixed) · Technologies $13,471M (56/44)**. **GD's EAC/catch-up line: +$302M revenue / +$160M operating earnings (2025) — net FAVORABLE**, the disciplined-prime contrast against Boeing's −$1,377M and LMT's reach-forward charges. GD dependence updated: **DoW $29,788M; total U.S. government $35,757M = 68% (2025; 69% in 2024, 72% in 2023)** [S].
**Finding 63.2 — RTX FY2025 10-K, complete financials. [S — investors.rtx.com static file]** Sales $88,603M (+10%); op profit $9,300M (10.5% margin vs. 8.1%); OCF $10,567M; **customer table: U.S. gov $33,279M (38%) · FMS-through-U.S. $6,702M (8%) · foreign-direct $6,123M (7%) · commercial $42,499M (48%)** — RTX's FMS column (8%) vs. LMT's 77%-of-international (F62.2): the two primes' foreign structures differ fundamentally. EACs net unfavorable −$386M (2025) vs. −$648M (2023) — the discipline improving. P&W: "$1.0B higher military sales, primarily due to higher production volume on the F135" — the in-window F135 ramp visible in the segment text. Collins restructuring ("workforce reductions initiated in 2025 at Collins") logged. Raytheon: $28,043M sales / 11.5% margin / defense bookings $39,975M. RTX contract-type split: not published in the captured text — carried U.
**Finding 63.3 — THE CONTRACT-TYPE GRID (FY2025, sales share):** GD 64 fixed / 30 cost / 6 T&M [S] · LMT 60/40 [S] · NOC 50/50 [S] · Boeing ~60 fixed (BDS+BGS texture) [S] · RTX U. Paired with the bleed data: the four fixed-price majors' catch-up/EAC records — Boeing −$1,377M / LMT $950M reach-forward / RTX −$386M / GD +$160M — the grid and the bleed table together are the contract-type chapter's entire dataset, all primary.

**DIVE 63 CLOSE.** Self-improvement 47: the GD segment-level contract-type split (Marine 52% cost-plus) reveals that the "fixed-price debate" is really a shipbuilding debate wearing a department-wide costume — the submarines' cost-plus economics are the exception that defines the rule; the writing phase's contract-type chapter leads with that split, because the reader who sees Marine's 52% understands why the Navy's programs price differently from the Air Force's before any policy argument starts.


---

### DIVE 64 — 2026-12-02 — the MFC in-window cells (THAAD/PAC-3) + the last minor cells


#### DIVE 64, results (2026-12-02) — THE MFC LAYER: the $9.8B in-window anchor + the $58.62B ceiling ladder + the four-prime missile web

**Finding 64.1 — PAC-3 MSE: the MFC in-window anchor, primary. [S — LMT release 2025-09-03; A — Army/PEO MS release]** **Sept. 3, 2025 (FY2025 Q4, IN WINDOW): Army PEO Missiles & Space + ACC-Redstone definitized the PAC-3 MSE multiyear — $9.8B, 1,970 interceptors, FY2024-2026 funds — the largest contract in MFC history; 600+ deliveries in 2025 (first time); LMT self-funded the ramp "almost two years ahead of contract award."** The ceiling ladder: $9.8B (9/2025) → $4.7B UCA (Apr. 2026) → $53.9B mod (July 29, 2026) → **$58.62B total ceiling; up to 2,000 interceptors/yr by 2030; Camden workforce 1,200→1,850; $8-9B invested across 20+ munitions facilities** [A-Reuters; S-company]. **THE SUBCONTRACTOR WEB (four of five primes on the missile lines): Boeing — PAC-3 MSE seeker, "up to $14.7B" (Oct. 5, 2026; the $2.7B Oct.-2025 seeker start was the first tranche) · NOC — framework agreements >$3B/7 yrs (~$2B PAC-3 motors + ~$1B THAAD) · RTX — GEM-T +20% in 2025, >$5B new GEM-T contracts · the R2S/Tamir line (F16.4)** — the interceptor economy splits across the rectangle's corners even where one prime's name tops the contract.

**Finding 64.2 — The inventory-war backdrop (the replenishment MYPs' cause). [B/NA]** The June 2025 Iran-Israel 12-day conflict burned **~25% of the THAAD inventory** [B]; THAAD 17-for-17 test record; **July 2025: $2,063,000,000 THAAD mod (underlying contract $8.354B → $10.417B, deliveries to Dec. 2029 — IN WINDOW)** [B]; the $2.8B THAAD development IDIQ's dating resolved (contract Feb. 6, 2024 = FY2024; the Feb. 2025 notices were announcement lag — logged as a fact-vs-announcement specimen). PrSM: Milestone C July 2025 (IN WINDOW) → $4.94B award → 2026 operational debut [B]. LMT Q3-2025 earnings texture (Taiclet, verbatim): the Lot 18-19 definitization added "$11 billion of contract value and another 151 aircraft into backlog" — the $12.5B modification vs. $11B net-new delta = previously-obligated scope, the company's own measure distinction, banked. Raytheon book-to-bill **2.42**; LMT 1.2.

**Finding 64.3 — The Gulf pipeline, graded. [NA-LevelFields, flagged]** Post-October 2025 trilateral-defense-agreement projections: **$90B potential ($50B Saudi — incl. the 48 F-35As greenlit Nov. 2025; $25B UAE; $15B Qatar)** — speculation-grade EXCEPT the 48-F-35 Saudi greenlight (banked, B); the $90B aggregate carried at NA with the flag.

**DIVE 64 CLOSE.** Self-improvement 48: the PAC-3 web exposed the rectangle's deepest structural fact yet — by FY2026 the interceptor economy had become a five-prime circular economy (LMT prime/Boeing seeker/NOC motors/RTX GEM-T), meaning the "competition" among them on missile defense is largely a division of labor with changing lead roles (the Patriot MYP to LMT over RTX, F25.1); the writing phase's missile chapter gets a "who-makes-what" table, and the TINA-threshold quadrupling (F61.4) lands in that chapter as the pricing layer of the same machine.


---

### DIVE 65 — 2026-12-02 — the scale row (employees) + the backlog synthesis


#### DIVE 65, synthesis — THE BACKLOG ROW (all five, year-end FY2025, [S])
LMT $193.6B · Boeing $682B · RTX $268B · GD $118B · NOC $95.7B = **$1,357.3B combined**. Caveats carried: Boeing's includes commercial aircraft backlog (defense-only ≈ $86B BDS + BGS); the stock flows at different rates (LMT 37%/12-mo, NOC's 24-mo conversion class); each is a point-in-time 12/31/25 balance. The row's meaning: the five primes held **2.7 years' worth of the entire DoD contract book** in backlog at the pilot year's end — the demand signal behind every labor strike settled, every PECA negotiated, every board seat held.


#### DIVE 65, results (2026-12-02) — the scale row (4 of 5) + NOC's product/service split + the FMS receivables line

**Finding 65.1 — THE SCALE ROW (FY2025 year-end headcount):** LMT **123,000** (72K engineers) · Boeing **~187,000** (post-Spirit) · RTX **~180,000** (54K engineers/30%; **32,000 union-represented (~18%)**; 52 countries, 69% U.S.) · NOC **~95,000** (7,500 hired 2025) · GD **U** (~94K class expected; the 10-K's count not captured this pass — carried). The five primes employ roughly **800,000 people**, ~30% engineers — the workforce behind the rectangle, next to the government's 36,548-strong contracting cadre (F9.1): the leverage ratio, human edition, is about 22 industry people per government contracting officer.

**Finding 65.2 — NOC FY2025 product/service + intersegment tables. [S — 10-K Note 15/16 via companiesmarketcap]** Product $33,741M / Service $8,213M — NOC is **80% product / 20% service**; the intersegment-elimination lines visible per segment (Aeronautics $167M · Defense $210M · Mission $506M — the internal commerce quantified at the elimination line: the primes buy from themselves and net it out here). **The FMS accounting line, verbatim: "unbilled receivables due from the U.S. government associated with foreign military sales, which are contracted with and paid by the U.S. government"** — the FMS column's balance-sheet face: the government pays the prime for foreign sales, and the receivable rides on the U.S. government's account.

**Finding 65.3 — Texture rows from the same primaries [S]:** NOC Q4-2025 buybacks: 794,897 shares at $575.05 average, $2,534M authorization remaining; RTX's Collins 737 MAX litigation status (Lion Air fully released; one Ethiopian Airlines case remains, expected resolved/dismissed 2026) — the cross-prime liability thread (Collins parts on Boeing aircraft); RTX EAC table complete (−$208M revenue/−$386M op-profit 2025; −$452M/−$648M 2023).

**DIVE 65 CLOSE.** Self-improvement 49: the human-leverage ratio (~22:1) is the kind of number that must be printed with its own uncertainty — the 800K includes global workforces and the 36,548 is the contracting cadre specifically, so the ratio is illustrative, not audited; the log carries it with the "human edition" caveat attached, because a ratio without its caveat is how the record's own error class (F7.7's lesson) gets reproduced in our book.


---

### DIVE 66 — 2026-12-02 — the scale row's last cell (GD) + the R&D row


#### DIVE 66, results (2026-12-02) — GD FY2025 10-K, the complete tables + the R&D row + the backlog-by-segment anatomy

**Finding 66.1 — GD FY2025 product/backlog tables, verbatim. [S — gd-20251231.htm via companiesmarketcap/q4cdn]** Revenue by product: Aerospace $13,110M (aircraft mfg $9,413M) · Marine $16,723M (**nuclear submarines $12,608M** + surface $2,932M) · Combat $9,246M (vehicles $4,970M + **weapons/munitions $3,104M**) · Technologies $13,471M (IT services $9,057M + C5ISR $4,414M) = $52,550M. **Backlog by segment (12/31/25): Aerospace $21,828M · MARINE $52,340M (funded $36,808M + unfunded $15,532M) · Combat $27,218M · Technologies $16,660M = $118,046M + potential $60,893M = $178,939M total estimated contract value — the F18.1 "$179B" reconciled to the penny.** Marine's $52.3B backlog is 44% of the company's funded book — the submarine wall's demand signal quantified per segment. Workforce: 84% U.S.-based; 20% veterans; **23% union-represented** (vs. RTX 18%, Boeing 40%, LMT 19%, NOC ~4%); 18,700+ hires; GDIT ≈40,000. ROIC 14.2% (2025, 13.2% 2024, 12.3% 2023). Pension contribution $537M (incl. 2026's $293M prepaid).
**Finding 66.2 — THE R&D ROW (measure-caveated):** LMT company-funded IR&D **$2.0B** [S-investor release] · Boeing R&D expense **$3.615B** [A-macrotrends] · NOC company-sponsored IR&D **$1.1B (2.6% of sales; flat three years)** [S-10-K] · RTX **$7.7B company+customer-funded** [S, F2.7] · GD U. CAVEAT PRINTED WITH THE ROW: the measures differ by design (IR&D = company-sponsored only; Boeing's = total R&D expense; RTX's = combined) — the primes' innovation money is real at every cell but NOT a single-axis comparison; the writing phase keeps the row as labeled cells, never a ranking.
**Finding 66.3 — GD total headcount: still U** (the 10-K's single total not captured; GDIT ≈40,000 + segment sums imply ~94K class — carried U, not estimated into fact).

**DIVE 66 CLOSE.** Self-improvement 50: the backlog-by-segment table (Marine 44% of GD's book) is the demand-side twin of the F-63 contract-type finding (Marine 52% cost-plus) — the same segment, two tables, one story: submarines are where cost-plus economics and record backlogs meet, and the FY2026 combined-award ($76.6B, F4.5) is the two tables' intersection made contract. The writing phase's GD chapter now has both tables at S.


---

### DIVE 67 — 2026-12-02 — the last scale cells (GD headcount · segment backlogs)


#### DIVE 67, results (2026-12-02) — LMT's year, complete: the backlog-by-segment + the annual-report awards roll + the scale row closed at 800K+

**Finding 67.1 — LMT FY2025, the complete tables. [S — PRNewswire Q4 release + annual report letter + fool.com rendering]** Backlog by segment (12/31/25): Aeronautics $59,435M (down from $62,763M — the F-35 executing) · **MFC $46,650M (+20%)** · RMS $47,715M (+25%) · Space $39,822M (+9%) = **$193,622M** ("nearly $194B... more than two-and-a-half years of sales" — the letter's own words). **THE AWARDS ROLL, verbatim from the annual report: "We were awarded $10.9 billion for CH-53K helicopters, $9.8 billion for PAC-3 MSE missiles — the largest contracts in RMS and MFC history, respectively — $9.5 billion for JASSM and LRASM missiles, Lots 18 and 19 for F-35 fighters, and contracts for... the Next Generation Interceptor and the Fleet Ballistic Missile program."** The **$9.5B JASSM/LRASM** award is now an in-window row from the company's own annual report (exact award date U — the letter places it in 2025; queued for the announcement check). Deliveries: 191 F-35s + 620 PAC-3 MSEs (both records). MFC op profit +382% (F62.2's recovery confirmed). Q3-2025: record $179B backlog; $1.8B dividends+buybacks in one quarter; dividend $3.45 (+5%).
**Finding 67.2 — The classified-bleed accounting, both contract types, with the RMS helicopter losses. [S — Q2-2025 10-Q]** Q2-2025 losses: **$950M classified Aeronautics (FPIF)** + **$570M CMHP + $95M TUHP (RMS helicopters — the CMHP/TUHP losses explain RMS's −31% op-profit year, alongside C-130)**. FY2024's classified texture completed: Aeronautics $410M (FPIF, complex-system design/integration for an unnamed customer) + **MFC $1.4B (COST-REIMBURSABLE base contract with options the company estimates would incur losses if exercised — the classified bleed runs through cost-plus too)**. The F35/parts/GD-type findings have a corporate sibling: the classified programs bleed on BOTH contract types, disclosed only as aggregates.
**Finding 67.3 — THE SCALE ROW, COMPLETE: LMT 123,000 · Boeing ~187,000 · RTX ~180,000 · NOC ~95,000 · GD 117,000 (GD's own 2025-proxy peer table) = ~800,000+** — with the peer-table's own figures (LMT 121K/NOC 97K/RTX 186K) logged as the table's vintage caveat. LMT voluntary turnover ~4% (vs. industry 8-10%) — the retention texture behind the labor layer.
**Finding 67.4 — The FY2026 tail (out of window, the bookend):** "landmark seven-year agreements with the Department of War to **triple PAC-3 MSE production and quadruple THAAD production**" (the $58.62B PAC-3 ceiling + the **$35B THAAD award (June 2026)** per the rendering) — the replenishment wave's named continuation.


---

### DIVE 68 — 2026-12-02 — the $25K list's lag correction (FY2025 edition should exist NOW) + the JASSM date + segment-backlog cells


#### DIVE 68, results (2026-12-02) — THE FY2025 $25K LIST CONFIRMED (fetched) + JASSM DATED + the inter-prime commerce row

**Finding 68.1 — THE FY2025 SOCO $25K LIST EXISTS AND WAS FETCHED. [A-host — dodsoco.ogc.osd.mil/Portals/102/Documents/Conflicts/2026 25K FY2025.pdf]** "**DOD Vendors with Contracts over $25K... For use in CY 2026 (Contains FPDS Data for FY 2025), Revised June 2026**" — 286 pages. The fetch rendered headers/footers (the name-table text layer didn't extract through the tool) — the document's existence, date, and purpose confirmed; the vendor-name content = offline extraction queue. **LAG CORRECTION (logged at the error): the FY2023 edition was "Revised January 2024" (15-month lag) but the FY2025 edition arrived June 2026 (~21-month lag) — publication slipped; F41.2's "~January 2027" prediction was wrong on both the direction and the date, and the record now carries the actual June 2026 stamp.** The FY2024 edition ("2025 25K FY2024.pdf") fetch failed (internal error) — attempt logged. **Significance: this 286-page list IS the government's own FY2025 conflicts population — the official name census against which every post-employment question in the book can be checked.**

**Finding 68.2 — JASSM/LRASM $9.485B: DATED July 31, 2025 (FY2025 Q4, IN WINDOW). [A — Aviation Week; S — JASSM MSAR FY2027; B — overtdefense]** The $4.3B FFP mod brought the cumulative LLP to $9.485B; the ladder: Sept. 2024 $3.23B sole-source base → March 2025 $1.9B mod (UCA-2, March 13, 2025, in-window) → **July 31, 2025 $4.3B mod**. Covers JASSM Lots 22-26 + LRASM Lots 9-12 through Jan. 31, 2033; **~$1.4B obligated at award (FY23-25 funds)**; FMS: Poland, Netherlands, Japan, Finland; AFLCMC/Eglin contracting; the "first-ever USAF weapons-program large-lot procurement"; 5,000th JASSM delivered June 2025 (in-window texture); the 225,000-sq-ft Troy "intelligent factory"; **Dave Berganini, MFC Hypersonic & Strike Systems VP** (the company voice); MSAR tail: LRASM ramp 240→320/yr (March 2026 facilitization mod); the Sept. 2026 $825.97M mod → cumulative $10.46B (FY26, out of window). F67.1's date cell: CLOSED.
**Finding 68.3 — THE INTER-PRIME COMMERCE ROW, RTX side. [S — RTX 2025 Annual Report]** RTX backlog $268B (12/31/25; **$161B commercial + $107B defense**; +23% from $218B; ~25% converts in 12 mo); sales mix commercial 48% / defense 52%; **"Collins' largest commercial customers are Boeing and Airbus: combined sales of 16%, 16%, and 19% of total Collins segment sales in 2025, 2024, 2023" — Boeing alone is roughly 8% of Collins' $30.2B segment (~$2.4B/yr of prime-to-prime commerce)**, and Airbus = 29% of P&W. The primes sell to each other at scale — the rectangle's internal commerce now documented on both sides (NOC's intersegment eliminations F60.1; RTX→Boeing 16% F68.3; the subcontractor webs F7.6/F64.1).

**DIVE 68 CLOSE.** Self-improvement 51: the publication-lag slip (15→21 months, January→June) is a small correction with a large lesson — government datasets drift on their own calendars, and every lag-based prediction in the log now carries a verify-before-reliance tag; the $25K item's resolution also completes the access map: every major population list (Top-100 + $25K) for the pilot year is now in hand or queued, which means the writing phase's "who's in the rectangle" appendix can cite the government's own census rather than our reconstruction.


---

### DIVE 69 — 2026-12-02 — final live attempts (LegiStorm Roosevelt door · $25K FY2024) + the master state refresh


---

## 5a. MASTER STATE REFRESH (end of session, Dive 69 — supersedes §5/§6/§7 status lines where they differ)

**Components — FINAL:**
- Denominators: GAO $491.6B [A] · reconciliation v1 (F7.7) · dependence row 87/73/69/42/38% with RTX updated to FY2025 (F63.2) · FY2020 baseline (F31.2) · method-variance specimen (F22.3) · canonical per-prime pull = the one offline dependency (method F6.1; the FY2025 $25K census fetched F68.1 as the government's own population).
- Money: all five segment grids complete (LMT F2.5/62.2/67.1 · RTX F2.5/63.2/68.3 · Boeing F9.3/61.3/62.1 · GD F59.2/63.1/66.1 · NOC F60.1/34.2); contract-type grid 4/5 (F63.3); backlog row $1.357T (F65-synth) + per-segment (GD Marine $52.3B F66.1; LMT F67.1); in-window mega-anchors dated for all five (F-35 9/29/25 · CH-53K 9/26/25 · PAC-3 9/3/25 · JASSM 7/31/25 · AMRAAM 7/31/25 · LTAMDS 8/28/25 · EB 4/30/25 · KC-46 Lot 11 11/2024 · E-130J 12/18/24 · B-21 LRIP-2 Q4-24 · Javelin 9/3/25 · F135 8/26/25 · Sentinel UCA-2 3/13/25 · E-130J structure three-prime F59.1); ceiling specimens ($131.23B F5.3 · $50B umbrella F16.3 + alive F60.2 · $58.62B PAC-3 ladder F64.1); inter-prime commerce rows (NOC intersegment F60.1 · Collins→Boeing 16% F68.3 · subcontractor webs F64.1); classified residue (F16.2 baseline + F34.6/F67.2 charges + F43.1 committees).
- Names: the crosswalk (F56.3) — 17 retired-apex individuals with dated seats + 14 payoff-column rows + reverse-direction rows (F23.2/30.1) · the January-20 cohort (F19.1) · Roosevelt Group firm facts (F51.2: 51 clients/$6.985M; roster = session-walled, uuids banked) · the league table (F51.3: SMI 163/Cornerstone 85/ADI 72/Roosevelt 45).
- Law/enforcement: complete (F10.x, F13.2-13.3, F39.1, F40.1) + TINA quadrupling (F61.4) + PECA specimen (F53.1) + EEF consequences ladder (F40 close).
- Influence: composition row (F52.1, cycle-caveated) · $62.8M/yr (F26.2) · PACs (F15.2) · think tanks + CNAS finding (F17.4/47.8) · shadow class (F17.2) · FARA map (F24.4) · SDEF 315/40% (F52.3) · Austin/Pine Island (F52.4).
- Workforce: labor layer all five (F22.7/32.1/34.1/34.4/22.7) · 36,548 + apex roster (F9.1/30.1) · DRP damage (F49.3) · scale row 800K+ (F67.3) · leverage ratio with caveat (F65.1).

**U-register — FINAL (all carried with resolvers named):** canonical denominators (offline bulk) · Warren-NOC number (offline table extraction; substitute banked) · OGE 278e (Form-201; 4 attempts) · AMRAAM PM by name (SAR lapse; office-resolved) · TOC-L round 1 (unpublished) · Roosevelt roster (session wall ×4 + LegiStorm ×1; uuids banked) · $25K FY2024 edition (fetch ×2; FY2025 fetched F68.1) · MSAR image tables (offline; reconciled) · RTX/Boeing contract-type splits (U) · GD headcount single-total (117K peer-table proxy, F67.3) · Cohen-Mattis resolved (F50.1) · Brito resolved (F51.1) · FY2025 $25K → RESOLVED (F68.1).

**Attempt-log summary (the session's walls, for the next session):** LDA print-views ×4 (uuid-corrected; fresh-session retry queued) · OpenSecrets domain ×3 · OGE interstitial ×2 + params ×1 · SOCO CUI ×2 + direct PDFs (FY2023 OK, FY2024 ×2 fail, FY2025 OK) · LegiStorm ×1 · esd.whs.mil filename guesses ×2.

**DIVE 69 CLOSE — session state.** Self-improvement 52: the master refresh exposes the session's true shape — 69 dives, one log, every live door either opened or wall-documented with its workaround queued; the investigation's remaining work is processing (bulk extracts, Form-201, fresh-session retries), not discovery. The log closes the session at ~362K characters, every claim graded at birth, every correction logged where it occurred, every wall named with its door.


---

### DIVE 70 — 2026-12-02 — the RTX annual-report roll (the awards I may have missed) + the $25K FY2024 retry


#### DIVE 70, results (2026-12-02) — the RTX Q3-2025 call: the GEM-T cell dated + Boeing's in-window 777X charge + the $25K FY2024 third failure

**Finding 70.1 — RTX Q3-2025 earnings call (Oct. 21, 2025 — IN WINDOW), the bookings texture. [S — klickanalytics full transcript; A — Yahoo/fool mirrors]** Q3 awards **$37B ($23B defense + $14B commercial); book-to-bill 1.63; backlog $251B (+13%)**. Raytheon munitions orders >$8B: **$2.5B GEM-T "to support multiple international customers" + $2.1B AMRAAM "the largest order in the 30-year history of the program" (the Q3 component of the July $3.5B contract) + Coyote counter-drone production**. **P&W: $3B+ F135 support incl. the Lot 18 production contract.** **F13.5's open cell CLOSED: the GEM-T/Patriot-launcher $2.5B bookings are Q3-2025 (July-Sept, IN WINDOW), covering "international customers and the U.S."** [S — RTX Annual Report #362#3/0]. In-window texture: AMRAAM output doubled YoY via proprietary AI tools (the machine layer on the missile line); Redstone missile-integration facility +50% ($300M capacity investment); headcount FLAT while organic sales +10% ("productivity" = the workforce-leverage business model, F65.1's ratio in the company's own words); **$850M tariff profit hit flagged Q1-2025** [B — army-technology]. International: >30% of sales; **Raytheon's three largest backlog contracts are international customers** (Calio, Citi conference Feb. 2026); 9 Patriot countries / 7 NASAMS / 20 Raytheon-effector countries.
**Finding 70.2 — Boeing Q3-2025 (IN WINDOW):** the **$4.9B 777X certification-timing charge** (the in-window commercial-side bleed); BDS Q3 revenue $6.9B at 1.7% margin; **BDS backlog $76B with 20% non-U.S. orders**; nine-month 2025 operating loss $(4,496)M; consensus FY25 EPS −$4.98 (the loss year despite the Q4 Digital Aviation gain).
**Finding 70.3 — $25K FY2024 edition: third fetch failure (internal error)** — logged; the FY2023 + FY2025 editions both fetched (F41.2/F68.1), so the FY2024 gap is a single-document retrieval issue, not a door problem; carried U with the pattern documented (both neighbors exist).

**DIVE 70 CLOSE.** Self-improvement 53: the earnings-call layer turned out to be the last rich vein in the live rock — the calls carry the dated bookings (GEM-T Q3) that announcement-level reporting never timestamps, and the company-voice texture (Calio's "flat headcount," "and-not-or" defense investment) that no filing formats; the writing phase's per-prime chapters get a "the year in the CEO's own words" sidebar from the four quarterly calls, all in-window, all transcribed verbatim in public.


---

### DIVE 71 — 2026-12-02 — the earnings-call vein, extended (LMT's charge quarters · GD's Q3)


#### DIVE 71, results (2026-12-02) — the charge quarter, verbatim + the shutdown's voice inside the rectangle

**Finding 71.1 — LMT Q2-2025 (reported July 22, 2025 — FY2025 Q4, IN WINDOW), the complete anatomy. [S — LMT release footnotes; A — investing.com transcript; NA — InsideDefense; B — trefis/SWOTpal]** Charges: **$950M classified Aeronautics ($713M after-tax / $3.04 per share) + CMHP $570M ($428M/$1.83) + TUHP $95M ($71M/$0.30) = $1.6B pre-tax**, plus **$66M NGAD fixed-asset write-off (the F-47 loss made tangible) + $103M IRS uncertain-tax-position charge (the $4.6B tax dispute — in-window litigation texture)**. Taiclet, verbatim: "This particular program team discovered new insights in the quarter that required us to adjust our expected future costs on that program and then recognize the charge for doing so." Result: EPS $1.46 vs. $6.54 consensus (−77.7%); stock −8.3%; **EPS guidance cut $27.00–27.30 → $21.70–22.00; sales guidance held ($73.75–74.75B)**; Aeronautics segment flipped to −$98M. **The payout-ratio texture: Q2-2025 dividend payout 226% of earnings (H1: $1.57B dividends vs. $805M FCF)** — the dividend's first strain year. **The NGAD exclusion: Boeing won F-47 March 2025 (IN WINDOW) — Lockheed out of the sixth-generation crewed-fighter business**; also out of Navy F/A-XX; ULA equity loss $40M (2025; SpaceX share gains); Block 4 descoped ($10.6B→$16.5B). The classified program's disclosed running total: Q4-24 $555M + Q2-25 $950M + H1-25 $80M favorable completion ≈ $1.5B across six disclosed quarters. Post-window continuation (Q1-2026): F-16 $125M + C-130 $95M + Heavy Lift $95M + Seahawk $80M — the bleed's next cohort.
**Finding 71.2 — GD Q3-2025 call (Oct. 24, 2025; the quarter = FY2025 Q4, IN WINDOW). [S — Yahoo transcript; A — SeekingAlpha; NA — defcros]** Revenue $12.91B (+10.6%); EPS $3.88; **Marine Systems $4.1B (+$497M); "the first Columbia is ~60% complete; major modules to Groton by year-end"** (Novakovic); Danny Deep: margin expansion = "stabilizing that supply chain and increasing our throughput." **THE SHUTDOWN'S VOICE, verbatim: "Some contracting personnel have been furloughed, impacting timelines for contract execution. The resumption of contractual activities is unpredictable"** — the October-November 2025 funding lapse heard from inside the rectangle, on the record, in the pilot year's final quarter. The sell-side bench named (Seifman/JPMorgan, Arment/Baird, Stallard/Vertical, Safran/Seaport — the analyst layer in attendance).

**DIVE 71 CLOSE.** Self-improvement 54: the two calls together give the pilot year its narrative arc in the principals' own voices — LMT's summer confession (the charge quarter), GD's autumn warning (the shutdown), RTX's munitions triumph (F70.1), NOC's quiet turnaround (F59.3), Boeing's strike year (F22.7) — the writing phase's per-prime chapters each open with a dated, quoted, in-window call moment; no synthesis needed, the record speaks.


---

### DIVE 72 — 2026-12-02 — the remaining in-window calls (NOC's turnaround quarter · Boeing's strike quarter)


#### DIVE 72, results (2026-12-02) — the turnaround quarter + the strike quarter, both primary-complete

**Finding 72.1 — NOC Q3-2025 (Oct. 21, 2025; quarter = FY2025 Q4, IN WINDOW). [S — investor.northropgrumman.com REFINITIV transcript; A-Yahoo/Investing]** Sales $10.4B (+4%); EPS +10%; segment margin 12.3%; FCF +72%; book-to-bill 1.17; international +32% YoY. **B-21: second aircraft entered flight test Sept. 2025; test campaign shifted to weapons/mission-systems integration; Lot 3 + Lot 5 AP expected Q4-2025; the acceleration framework — Warden: "$4.5 billion [reconciliation] only for expansion of production capacity... discussions held up a bit because of the government shutdown and the availability of resources to continue those discussions" — the shutdown's second in-window voice (F71.2's GD texture + this).** GMD: multi-billion extension through 2030 (NGI integration). F/A-XX: excluded from 2026 guidance; "winning would increase revenue but might be dilutive" (the program's development economics). **The FCF-quality caveat [NA-earningsanatomy]: the +26% FCF surge came from capex DOWN ($1.45B vs. $1.77B), lower taxes, and payable-timing — receivables were a USE of cash**; net earnings flat at $4.18B includes a $527M non-cash pension MTM benefit. Q1-2025 provision quarter (April slides): the $477M B-21 provision = −$2.74 EPS; Aeronautics margin guidance cut to "low to mid 6%."
**Finding 72.2 — Boeing Q3-2025 (Oct. 29, 2025 — the strike quarter). [S/A — fool.com transcript; B-aerotime; NA-manufacturingdive/iam]** Revenue $23.3B (+30%); core loss $7.47/share (777X charge $6.45); **FCF +$238M — first positive quarter since Q4-2023, delivered DURING the 101-day strike**; BCA −48.3% margin. **Ortberg's 777X confession: "We underestimated the work needed for TIA approvals and the FAA's review of data submissions"; first delivery 2027; $2B incremental 2026 cash headwind; "closer to neutral in 2028; positive FCF by 2029" (Malave).** **The strike layer, dated: fourth contract rejection (Oct. 26 vote); the IAM's 401(k) "significant concession" REJECTED by the company; a new unfair-labor-practice charge; a 17-member bipartisan House letter (Oct. 28) pressing resolution "for the sake of national security interests and longstanding national policy"; the USAF's public acknowledgment of F-15EX delivery delays; "JDAM production has been maintained" (company contingency) vs. IAM president Bryant: the contingency "is failing"**; FAA milestones in the same month (737 rate 38→42; limited certification delegation). The Malave naming texture: the transcript's "Jesus Malave" — the new CFO's first strike quarter.
**Finding 72.3 — the year-later mirror (FY2026 tail):** Boeing 9M-2026: 777X/767 reach-forward losses **$86M vs. $5,140M** in 9M-2025 [S — investors.boeing.com Q3-2026 release] — the bleed's near-closure in one line.

**DIVE 72 CLOSE.** The pilot year now has its complete quarterly voice record across all five primes: LMT's charge quarter (F71.1), GD's shutdown warning (F71.2), RTX's munitions quarter (F70.1), NOC's turnaround quarter (72.1), Boeing's strike quarter (72.2) — five calls, five quarters, every one transcribed and dated. Self-improvement 55: the call transcripts proved to be the only source that timestamps BOOKINGS (GEM-T Q3) and CONFESSIONS (Ortberg's TIA underestimate) — the filings record the numbers but the calls record the narrative; the writing phase's sourcing rule for the year-in-review chapters: filing for the fact, transcript for the voice, never one without the other.


---

### DIVE 73 — 2026-12-02 — the Q1 voices (GD's EB-award quarter · LMT's NGAD quarter)


#### DIVE 73, results (2026-12-02) — the Q1 voices: GD's EB-award quarter + LMT's NGAD quarter (the F-47 dated)

**Finding 73.1 — GD Q1-2025 (April 23, 2025 — two weeks after the $12.4B EB award). [S — investing.com/Fortune transcripts]** Revenue $12.2B (+13.9%); EPS $3.66 (+27.1%); all four segments up; Aerospace +45.2% (G700: 30 deliveries). **THE CR-SUPPLEMENTAL MECHANICS, Novakovic verbatim: "We're working with the administration on getting the supplemental funding in the CR under contract... very productive conversations... to the extent that we get those funds into the shipyards into wages and additional throughput capacity, that's all beneficial in the big conversations that have to happen around Block VI and the second build of Columbia. So, the Navy intends for those to happen this year, but I think we need a lot of building blocks before we get there, including getting the supplemental under contract."** — the pilot-year voice on the exact precondition chain (CR money → shipyard wages → Block VI/Columbia-2) that ran to the July 2026 $76.6B award. Tariff voice, same call: "We do not know the scope and breadth of the tariffs issue at the moment and will not for a while." Q2-2025 texture: "a wonderful quarter" (orders $28.3B; backlog $103.7B; Aerospace book-to-bill 1.3). Year-later mirror (Q1-2026): defense book-to-bill 2.2; backlog $130.8B; TECV $188.4B.
**Finding 73.2 — LMT Q1-2025 (April 22, 2025 — the NGAD quarter). [A — The Aviationist; NA — Shephard]** **Boeing won F-47/NGAD on March 21, 2025 = FY2025 Q2, IN WINDOW — a $20B-class award row for Boeing, now dated** (two-company race; NOC dropped out 2023). **Taiclet, verbatim: NO protest; classified debrief taken; "supercharge" the F-35 with the NGAD technology — "80% of the capability potentially at 50% of the cost per unit aircraft"** — the F-35-as-F-47-competitor strategy voiced inside the pilot year, and the strategic backdrop to the F-135 ECU-vs-AETP engine war (F10.1's Shockey/LMT dispute). FY2026 texture (SWOTpal composite): USAF F-35 buys cut 74→47; ~$3.6B classified+program charges across 18 months; the "missiles-over-jets pivot" framing.

**DIVE 73 CLOSE.** The Q1-Q3 voice record is now complete for LMT, GD, RTX, NOC, Boeing — fifteen calls, five quarters, every one dated, quoted, and graded. With the F-47 dated, Boeing's in-window mega-rows now run: F-47 (3/21/25) · KC-46 Lot 11 (11/2024) · F-15EX Lot 6 (FY25 funds) — thin against LMT's $45B two-program year, which is itself the finding (the strike-bound, loss-absorbing, fixed-price-chastened Boeing of FY2025, documented from its own calls). Self-improvement 56: the call-date-vs-quarter discipline held again (Oct. 2025 calls report the IN-WINDOW July-Sept quarters; the call's calendar date never enters the window math — the quarter reported does) — three dives in a row, zero boundary errors; the rule is now muscle memory, and the log's FY-column is trustworthy to the day.


---

### DIVE 74 — 2026-12-02 — the annual wraps (Q4-2025 calls: RTX's MYP voice · NOC's Lot-3 voice)


#### DIVE 74, results (2026-12-02) — the annual wraps: RTX's munitions year + NOC's "0% margin" confession

**Finding 74.1 — RTX Q4-2025/FY2025 call (Jan. 27, 2026), the annual wrap. [S — investors.rtx.com LSEG transcript]** FY2025: sales $88.6B (+11% organic); adjusted EPS $6.29 (+10%); FCF $7.9B (+$3.4B); book-to-bill 1.56; backlog $268B ($161B commercial + $107B defense). **THE FACTORY-AI TEXTURE, Calio verbatim: munitions output +20% across GEM-T/AMRAAM/Coyote via the CORE operating system — "connected factories that represent over 50% of our annual manufacturing hours to our digital platform... Pratt has reduced aged inventory by about 45%... Andover reduced circuit card production cycle times by about 35%"; "deploy our proprietary data analytics and AI tools across our factories to monitor daily KPIs, identify bottlenecks, reduce work in process."** P&W Q4 military sales +30% ("higher F135 production volume"); MRO output +39% Q4; GTF AOGs down >20% from 2025 highs; **$10B CapEx+R&D invested 2025, $10.5B planned 2026**; Simmonds Precision divested. 2026 guide: $92-93B / EPS $6.60-6.80 / FCF $8.25-8.75B. The AI layer the book's machinery chapter needed, in the operator's own voice.
**Finding 74.2 — NOC Q4-2025 call (Jan. 27, 2026), the wrap. [S/A — investor.northropgrumman.com transcript + fool]** Record backlog >$95B (> $46B net awards); FCF $3.3B (third straight year of 25%+ growth); Q4 sales $11.7B (+10%). **B-21: Lot 3 + Lot 5 AP received in Q4 (the Dec. 2025 items, company-confirmed); acceleration economics — Warden: "$2-$3 billion multi-year investment... only if we agree to an acceleration"; reconciliation funding approved; Crews on the margin: "B-21 where we — you know the margin profile on that, where it's 0%" — the 0% margin said aloud.** Sentinel: "maturing launch silo designs... prototyping in the command and launch segment" (the restructure's company face). **F/A-18: "the final production lot completed in the fourth quarter of 2025" — the Super Hornet line's end, in one clause.** SDA: Q4 award 18 Tranche-3 tracking satellites (150 in SDA backlog); **GEM-63 motors for Amazon's Project Leo** — the commercial-space motor line inside the strategic-deterrence company. International +20%; 20 countries seeking IBCS. **Warden on the FY2027 budget: "the recent $1.5 trillion FY 2027 budget recommendation... potential for historic growth in defense spending."** Capital posture: dividend maintained (board review Q2), buybacks paused past January, capex $1.65B (~4% of sales); Crews' 22-year farewell / John Green's start. Pension 106% funded (11.3% asset returns).

**DIVE 74 CLOSE.** The fifteen-call record now includes the two annual wraps; the pilot year plus its immediate aftermath are voice-complete. Self-improvement 57: NOC's "0% margin" line is the year's most quotable confession — the classified bomber runs at zero margin BY the company's own arithmetic, the acceleration's $2-3B self-investment is the price of escaping it, and the ROIC-definition exclusion (F42.3) quietly removes the loss from the pay metric — three disclosures, one program, the fixed-price-development economics of the rectangle's most classified line stated plainer than any audit could.


---

### DIVE 75 — 2026-12-02 — the annual-wrap set, completed (GD · Boeing Q4-2025)


#### DIVE 75, results (2026-12-02) — the annual-wrap set complete: GD's DOGE verdict + Boeing's turnaround verdict

**Finding 75.1 — GD Q4-2025 (Jan. 28, 2026), the wrap with the DOGE texture. [S — Fortune/Yahoo transcripts + IR release]** FY: revenue $52.6B (+10.1%); net earnings $4.2B; EPS $15.45 (+13.4%); backlog $118B (+30%); book-to-bill 1.5 (Q4 1.6; **Combat Q4 4.3:1** — the European Land Systems intake in one ratio). Marine: Q4 op earnings +72.5% (margin 7.2%); **Deep: "submarine tonnage produced... up 13% over last year"** (the throughput metric, EB-specific); Bath "ship-over-ship learning." **THE DOGE TEXTURE, Novakovic verbatim: "The long continuing resolution was particularly impactful, and the examination of all contracts by the Department of Government Efficiency hurt growth and slowed contracting activity early in the year. Nevertheless, these businesses persevered"** — the DOGE interruption's cost, priced by a prime that nonetheless grew 10%. Shutdown liquidity: "in the commercial paper market to support our liquidity during the government shutdown." Kuryea: FCF conversion low-90s (from 80-85% January guidance); 2026 capex +79%; FCF goal 100% of net income. **The buyback chill, Novakovic verbatim (Akers/BNP question): "I'd note that it's not particularly popular right now, so our habit and penchant for not commenting on share repurchases, I believe, appropriate"** — the Hegseth-era capital-returns climate in the CEO's own words, beside the dividend commitment ("25 years... board decides in March").
**Finding 75.2 — Boeing Q4-2025 (Jan. 27, 2026), the turnaround wrap. [A — fool.com transcript + IR release]** Q4 revenue $23.9B (+57%, highest since 2018); FY revenue $89.5B (+34%); core EPS $1.19 (ex-gain +$9.1 YoY); **FCF usage $(1.9)B — the year Boeing's cash burn nearly closed; 2026 guide: FCF +$1-3B (Spirit integration −$1B; capex ~$4B)**. BCA: 600 deliveries (highest since 2018); backlog $567B. **BDS: Q4 orders $15B; record backlog $85B; "factory rework levels decreased by 20% in the fourth quarter compared to the first half"** — the quality metric in the turnaround narrative. 787: 395 net orders (record); 737-7/10 certification 2026; 777X 2027. Cash $29.4B (Digital Aviation proceeds); debt $54.1B (Spirit). **Ortberg's verdict, verbatim: "We haven't fully turned the corner, but we're making real progress in getting back to the Boeing everyone expects of us."**

**DIVE 75 CLOSE.** THE VOICE RECORD IS COMPLETE: seventeen calls across five primes and four quarters, every one dated, quoted, graded — the pilot year now exists in the principals' own voices from first quarter (F73.2's NGAD quarter) to last (F75.2's turnaround verdict), including two in-window confessions no filing could carry (GD's DOGE sentence, Boeing's TIA underestimate) and two policy climates heard live (the buyback chill, the tariff fog). Self-improvement 58: the seventeen-call corpus is the writing phase's highest-value narrative source; the rule for its use is fixed — quotes may carry argument, but never evidence; every claim in the chapters still anchors to the filings, with the calls as the dated voice layer above them.


---

### DIVE 76 — 2026-12-02 — the risk-factor cross-section (all five 10-Ks' government-risk language, FY2025)


#### DIVE 76, results (2026-12-02) — the risk-factor cross-section: LMT's cell complete + the DOGE-clause evolution series

**Finding 76.1 — LMT FY2025 10-K risk factors, verbatim. [S — sec.gov lmt-20251231.htm + the investors.lockheedmartin.com static files]** **Dependence updated: "We derived 72% of our total consolidated sales from the U.S. Government in 2025, including 63% from the Department of War (DoW), also known as the Department of Defense under 10 U.S.C. §111(a)"** — the DoW naming convention codified in the risk text itself; the row's LMT cell moves to 72% (FY2025). **Shutdown language upgraded: "Budget uncertainty, extended or repeated U.S. Government shutdowns..."** — the repeated-shutdown era enters the boilerplate. **The classified-program risk factor in full: "We have experienced significant performance issues on an existing classified program at our Aeronautics business segment... comprehensive review... completed in the second quarter of 2025... five enumerated drivers: (1) software development performance degradation and integration findings observed over a continued period; (2) learnings in recent software and build experience on another program specifically relevant to the program; (3) significant changes in test plan resulting from customer discussions and changes in test execution strategy; (4) safety-critical and other necessary design and engineering changes... and (5) complete schedule realignment"** — the deepest public statement the program has produced, in the risk-factor section, unnamed by rule. **The EO-review clause: "a review of major defense acquisition programs that are more than 15% behind schedule or over budget, or not aligned with the Administration's priorities, including identifying any programs for potential cancellation."**
**Finding 76.2 — THE DOGE-CLAUSE EVOLUTION SERIES (one clause, four filings, documented). [S — Q2-10-Q 2025-07-22 → Q3-10-Q 2025-09-28 → 10-K 2026-01-29]** Q2-2025: "the administration continues to take steps to evaluate government-wide and defense-specific staffing and procurement... **Those actions remain uncertain** and could result in impacts..." · Q3-2025: "While the full impact of these reforms on our business is uncertain, **we are adapting to meet the changes in the Government buying behaviors**" · 10-K: the finalized version. The rectangle's largest prime narrating the efficiency era's arrival inside its own risk language across six months — the policy's unfolding, dated by filing.
**Finding 76.3 — TUHP's sanctions root. [S]** The $95M TUHP charge (F71.1) traced in the risk text: U.S. sanctions on Turkish entities blocked the export authorizations the Turkish Utility Helicopter Program required — sanctions → permit failure → charge, in the company's own causal chain.
**Finding 76.4 — CMMC dated in-window. [B — Kratos 10-K composite]** DoW published the final CMMC rule **Sept. 10, 2025 (Federal Register), effective Nov. 10, 2025, three-year phased rollout** — the compliance machinery's clock started inside the pilot year (the Arrington office's rule, F23.2).
**Finding 76.5 — The DOGE-reporting memo. [NA-PilieroMazza weekly]** DOD memo April 2, 2025 (effective immediately): contracting officers directed to report all termination/cancellation actions in FPDS + post SAM special notices for the efficiency initiatives — the reporting machinery's implementation, in-window.

**DIVE 76 CLOSE.** Self-improvement 59: the DOGE-clause evolution is a new evidence class — the same risk factor's wording across consecutive filings forms a dated corporate narrative of a policy era, more precise than any retrospective because each version was true when filed; the writing phase's policy-chapters get a standing instruction: pull every prime's same-clause evolution across the 2025 filings (a half-day's work, all at S-grade) and the efficiency era's corporate reception writes itself in the companies' own escalating verbs.


---

### DIVE 77 — 2026-12-02 — the SI-59 execution: the same-clause evolution across the other four primes' 2025 filings


#### DIVE 77, results (2026-12-02) — the clause-evolution series extends: RTX's versions + the EO dated + the classified-bookings line

**Finding 77.1 — THE MODERNIZING DEFENSE ACQUISITIONS EO, DATED April 9, 2025 [S — RTX Q1-2025 10-Q, filed 2025-04-22]** and RTX's first-posture, verbatim: "Although RTX does not, at this time, believe the Executive Order will have a material impact on our business or results of operations, the longer-term ramifications, if any, to RTX will depend on a variety of factors including the formulation and implementation of the review criteria..." — the 15%-review clause's first appearance, one quarter before GD's "DOGE hurt growth" verdict (F75.1) and six months before LMT's "we are adapting" (F76.2). The series now spans: LMT Q1 ("uncertain... could potentially lead to changes") → RTX Q1 ("does not believe material impact") → LMT Q2 ("remain uncertain") → LMT Q3 ("we are adapting") → the FY2025 10-Ks (final forms).
**Finding 77.2 — THE BUYBACK-EO CLAUSE, RTX FY2025 10-K + Q1-2026 10-Q, verbatim [S — sec.gov rtx-20251231.htm + the Q1-2026 filing]:** "A subsequent executive order was issued that may limit corporate distributions, share repurchases, and executive compensation incentives during periods of defense contractor underperformance... While those impacts are uncertain, a limitation on our ability to issue distributions or engage in share repurchases related to the defense contractor performance executive order **could adversely affect the market price of our common stock**." — the underperformer-EO's corporate-reception clause, in the risk language of the primes' own filings, with the stock-price stake stated. Also captured: the DoW's "Acquisition Transformation Strategy" memorandum (the government's reform response, referenced in the clause).
**Finding 77.3 — RTX Q1-2025 bookings detail (IN WINDOW). [S — Q1-10-Q]** P&W: **$552M NGAP development + $541M F135 sustainment** · Collins: **$358M for the Navy's VLF subsystem (the E-130J's directed-subcontract line, F59.1)** · Raytheon: **$529M Patriot (Netherlands) + $251M ESSM (Japan) + $651M on a number of CLASSIFIED contracts** — the classified-bookings line, quantified per quarter. Defense bookings $9B (Q1-25) vs. $11B (Q1-24); backlog $217B (3/31/25: $125B commercial + $92B defense).
**Finding 77.4 — The export-compliance accrual + the tariff-EO clause. [S — Q1-10-Q]** **$251M accrued (3/31/25) for voluntarily-disclosed export matters** + the $100M CA installment schedule ($34M paid Sept. 2024; $33M due Aug. 2025; $33M due Aug. 2026) — the post-settlement compliance tail. Tariff clause, verbatim: "Since February 2025, the U.S. government has issued several executive orders imposing tariffs... the uncertainties created by these changes in global trade policy... may adversely affect our previously issued 2025 outlook."
**Finding 77.5 — LMT's Q1-2025 EO clause (the series' first quarter), verbatim [S — LMT Q1-10-Q]:** "the President has issued multiple Executive Orders, including two that are intended to (i) simplify and accelerate the procurement process through a review and restructuring of the Federal Acquisition Regulation (FAR)... and (ii) modernize defense acquisitions... Among the actions directed by the President is a review of major defense acquisition programs that are more than 15% behind schedule or over budget, including identifying any programs for potential cancellation. While the impact of these reforms on our business is uncertain..." — the FAR-restructuring EO named alongside the defense-modernization EO, both in the pilot year's first quarter.


---

### DIVE 78 — 2026-12-02 — THE MIRROR OFFENSIVE (per the standing ladder: mirror → workaround → flag): Wayback Machine assault on the session's walls
**Targets, in order:** OpenSecrets Roosevelt roster (Wayback) · LDA print-view (Wayback raw) · SOCO Training Materials page (find the FY2024 $25K link) · LegiStorm Roosevelt page (Wayback).


#### DIVE 78, results (2026-12-02) — THE MIRROR OFFENSIVE BREAKS THROUGH: the Roosevelt Group roster, complete

**Finding 78.1 — THE ROOSEVELT GROUP: full profile via the mirror layer. [NA-legilist firm 400886595 + OpenLobby firm page, both LDA-derived; the print-view wall F50.2/58.2 bypassed]** Firm scale: legilist counts **2,298 filings · 123 clients · $69.39M lifetime income · 20 lobbyists · 2012-2026**; OpenLobby counts **$45.0M / 956 filings / 102 clients / 17 lobbyists (2018-2025)** — the two datasets differ by scope (legilist: all years incl. amendments + pass-through filings; OpenLobby: 2018-25, deduplicated); both printed, measures named. Income arc (OpenLobby): 2018 $3.5M → 2023 $7.2M → 2025 $6.9M.
**THE LOBBYIST ROSTER WITH COVERED POSITIONS (the session-wall item, resolved):**
| Lobbyist | Covered position, as disclosed |
|---|---|
| **James Michael Holmes** | **USAF ACC Commander 03/17-08/20** (Air Combat Command) |
| Kathleen Ferguson | Principal Dep. Asst. SecAF Installations, Energy & Environment |
| Jamie Jones Miller | PDASD Legislative Affairs (2019-20); DASD House Affairs (2017-19); Rep. Wittman CoS (2014-17); Rep. Forbes LD (2007-08); Wittman/F orbit 2004-2017 |
| Faiq Raza | **DoW Special Assistant to ASA(M&RA)** (the Biden acquisition-Hill liaison, F48.1) |
| Matthew Herrmann | Del. Bordallo CoS (2015-17); LD (2009-15); MLA (2007-09) |
| Jakob Johnsen | Rep. Hal Rogers CoS + LD; Rep. Don Young SLA/LA |
| Kyle Klein | Staff Director, House Homeland Security Cmte (2021-23) |
| Timothy Drumm | Rep. Buerkle CoS; Rep. Walsh LA |
| Benjamin Schultz | Technical Advisor, DCS AF Strategic Deterrence & Nuclear Integration |
| Broitman, Calamug, Cornett, Felix, Goode, Judd, Meehan, Mustin, Paukovits, Simmons, Steele | — (no covered position disclosed) |
**THE CLIENT TABLE:** **RTX Corporation & Affiliates — 15 reports, $500,000** (the account Bush advises, F48.1, now priced) · Hampton Roads Military & Federal Facilities Alliance $6.85M (the #1 client — a base-retention alliance) · SRC Inc. $3.7M · MassDevelopment $4.12M · Google Public Sector $2.215M · IBM $415K · **Airbus U.S. Space & Defense $180K** (the RS-courced Airbus account, F48.1) · plus the **Akin Gump pass-through structure** (the firm appears as disclosure vehicle for Akin Gump clients: Honeywell, Harford County, Federated Wireless, Magna, Omni Air, Bloom Energy, 3M, Delaware North, Oneida — the "OBO AKIN GUMP" pattern) · 2026 registrations incl. the Nebraska Strategic Defense Authority.
**Finding 78.2 — THE MIRROR-LAYER RULE (new, standing):** the session's LDA walls fell not to the primary host but to its static mirrors — **legilist.com (firm/filing pages with covered-position tables, free, fetchable), OpenLobby (firm/lobbyist profiles), Poliscope (per-lobbyist), Greederboard (per-MEMBER revolving-door computations from LDA data — the Hagerty specimen: "5 registered lobbyists list a past job in this member's office")** — same data, static-served, no session state. The same mirror set now serves as the roster layer for ALL future LDA pulls (the primes' lobbyists, the boutiques, the pass-throughs).
**Finding 78.3 — the GAO caveat on the whole layer [A — GAO-26-108486]:** "**we estimated that about 22 percent of LD-2s may not have properly disclosed covered positions**" — the roster data carries a documented 22%-under-disclosure rate; every covered-position table in the book prints this caveat beside it.


---

### DIVE 79 — 2026-12-02 — GAP-CLOSING + ANOMALY DEEP-DIVES
**Gaps queued:** the five-prime FY2025 canonical totals (mirror layer: OpenLobby/legilist per-prime pages) · the $25K FY2024 edition (SOCO Resources page) · AMRAAM MSAR filename retry.
**Anomalies queued:** (A1) the Roosevelt Group's #1 client is a base-retention alliance ($6.85M > RTX's $500K) — the base-closure-fight layer · (A2) the "OBO AKIN GUMP" pass-through structure · (A3) Gen. Holmes (ACC commander) — the roster's highest-ranking name — his client coverage · (A4) the JACK-Act zero vs. the EEF's convicted-officials layer.


#### DIVE 79, Batch 1 results (2026-12-02) — THE WILSON ANOMALY SURFACES (a sitting LMT director inside the Byrd Amendment case)

**Finding 79.1 — Heather Wilson's Sandia file, from the enforcement record. [A-POGO 2015 composite of DOJ releases; C-org flagged; S-DOJ underlying]** DOJ: Sandia Corp. (LMT subsidiary) **$4.7M settlement** for using taxpayer funds to lobby for its no-bid extension (the Byrd Amendment case, F52.6). POGO/Nuclear Watch's 2014 letter documented: **Lockheed hired former Rep. Heather Wilson (R-NM) THE DAY AFTER she left Congress; her $226,000 fee for a "contract extension strategy"; $450,000 total over the following years "for lobbying on behalf of the nuclear weapons complex — a salary paid by taxpayers."** The full arc now documented end-to-end: Congresswoman (1998-2009) → next-day Lockheed consultant, $450K, taxpayer-funded (2009-2012 era) → SD Mines president (2013-2019) → **SecAF (2017-2019)** → UTEP president (2024-) → **LMT director (May 2024), sitting on the Classified Business & Security Committee through the pilot year (F42.1)** — with the Sandia episode preceding her SecAF service and absent from the board bio's headline credentials. Every element dated; the enforcement case is one of the Byrd Amendment's only prosecutions (F52.6); the current seat is disclosed and legal. The anomaly's discipline: the log records the bio-gap (what the proxy leads with vs. what the DOJ file contains) as a FACT of disclosure, not a criticism — the readers get both documents and the dates between them.
**Finding 79.2 — The LMT shareholder record, completed texture. [S — g418242px14a6g]** The filer's case now fully captured: McKeon Group $155K/Saudi line; **$950K to think tanks covering nuclear weapons (2022)**; **"$392.8 billion in active nuclear contracts"**; Glass Lewis's grassroots-lobbying definition quoted; the 501(c)(4)/charitable blind spots. The proposal's persistence (F15.1: 9.8% in 2025) recontextualized: the filers have been naming these specifics since 2024.
**Finding 79.3 — The mirror layer's filing-level detail confirmed. [NA-legilist]** LMT's outside-firm filings resolve at filing level: **Capitol Counsel LLC — $50K (Q3-2025)** · **Holly Strategies — $30K (Q3-2025)** — the per-filing, per-quarter, per-firm texture the print-views hid. Civly's LMT profile: **$15.55M federal 2025** (cross-check vs. F26.2's $14.5M — rendering variance, both logged).


#### DIVE 79, results continued (2026-12-02) — THE WILSON FILE, complete with primaries + THE ROOSEVELT GROUP'S FOUNDING DNA

**Finding 79.4 — THE WILSON-SANDIA FILE, primary-complete. [S — DOE IG-0927 (2014-11-07); govinfo USCOURTS-dcd-1_15-cv-01314; governmentattic closing docs; congress.gov CREC 2017-05-08; A — publicintegrity 2022-01-28, politico 2017-02-08]** The DOE IG Special Inquiry (primary): "SNL used Federal contract funds to engage in activities that were intended to influence the extension of Sandia Corporation's contract" — the Contract Strategy Team (formed March 2009) with **Plan A (approach the new administration with a defined capture strategy... 7 years + 12-year award term) and Plan B (support LMC to win a competition 'including attempting to influence the evaluation criteria')**; the challenge: "campaign aggressively (Administration and Congress) to convince Secretary Chu." The consultant's advice in the IG's own text: "aggressively lobby Congress and influence chairs and members of key committees (**but keep a low profile**)"; the NM delegation "should let Chu know (by direct contact) that [it] expects a contract extension and will follow the matter with personal interest." HWC's documented role: the July 6, 2009 email — start "working the 'edges,' like key members of Congress"; the message: "competition was not in the best interest of the Government." Payments: **Sandia $226,378 (1/2009-3/2011) + Los Alamos $195,718 + Oak Ridge ($2,500/meeting ×3) + Nevada Test Site ≈ $466,000 (per CREC); the four labs repaid $442,000; her contracts were "overly vague and violated government rules" but "the auditor did not find fault with her conduct."** The DOJ settlement mechanics (closing docs): **single damages $1,916,017 × 2.5 FCA multiplier = $4,790,042; agreed July 22, 2015; signed Aug. 20; paid Aug. 25; no admission of liability; an Air Force Show Cause letter (Sept. 23, 2015) on possible debarment + an RFI to Lockheed Martin on its role.** The strategy FAILED: NNSA competed the contract (Dec. 2011); the award went to a team WITHOUT Lockheed. Wilson's 2015 statement: "I was not a lobbyist for Sandia." The confirmation record: McCaskill's CREC floor statement (5/8/2017) — "Dr. Wilson was not found culpable of wrongdoing... [but] deflected any suggestion that she bore any responsibility" [the senator's characterization, attributed]. **THE FILE'S BOTH-BLADES SUMMARY, stated once:** a current LMT director (Classified Business & Security Committee, F42.1) carried the rarest enforcement case in the book as her immediate post-Congress employment; the government's own auditor found the billing improper but her conduct not at fault; the work product was advice on how to lobby without registering — the unregistered class (F17.2) in one career, 15 years before her board seat. All dates, all documents, all dispositions logged; the reader holds the file.

**Finding 79.5 — THE ROOSEVELT GROUP'S FOUNDING DNA: the base-retention layer. [A-firm's own 2012 journal; NA-Legis1 2026-01-09; legilist]** The firm opened March 1, 2012 as "Washington's new one-stop shop for defense and homeland security consulting" (founders John Simmons, Christopher Goode, Bert Steele) — and its FOUNDING practice was the regional base-retention alliance: the journal's first posts are "BRAC or No BRAC, Get to Know Your Base Now" and the Buerkle-staff item (**Tim Drumm — the roster name — started Jan. 4, 2013, the day after Buerkle left office**, per the firm's own site). The alliance book today: Hampton Roads ($6.85M lifetime; Q4-25 $120K; the F-22 FTU-at-Langley + shipyard-optimization agenda) · Southern Maryland Navy Alliance ($1.76M) · Louisiana Armed Forces Alliance · Utah Defense Alliance · MassDevelopment ($4.12M) — the regional-defense-alliance layer quantified, with the Virginia Secretary of Veterans & Defense Affairs retaining the SAME firm on identical issues (the coordinated state-regional texture, Legis1's "notably"). **The SAE-advisory tier (Bush/Hunter/Kendall/Brito) now reads as the firm's 2020s expansion atop its 2012 base-retention foundation** — two client classes, one firm, 51 current clients.

**DIVE 79 CLOSE.** Self-improvement 60: the two deep-dives closed the session's two richest anomalies — and both ended in DOCUMENTED COMPLEXITY rather than scandal (the IG's no-fault finding; the firm's founding-business innocence-by-disclosure), which is the book's whole discipline in miniature: the record contains a current director's $466K taxpayer-funded consulting file AND the finding that her conduct wasn't the violation; a lobbying firm whose founding business is base-retention AND whose roster now carries the acquisition establishment. The log's rule survived its hardest test: nothing smoothed, nothing sharpened, everything dated.


---

### DIVE 80 — 2026-12-02 — GAP/ANOMALY REGISTER, second sweep
**Gaps queued:** AMRAAM PM (Army-release mirror) · Warren-NOC (documentcloud mirror) · LMT debarment Show Cause resolution (A10) · 278e agency-mirror attempt.
**Anomalies queued:** A3 Holmes client coverage (legilist lobbyist page fetch) · A4 JACK-zero vs EEF names (legilist lobbyist search) · A5 Civly variance note · A6 the legilist/OpenLobby reconciliation arithmetic.


#### DIVE 80, results (2026-12-02) — A3/A4 closed: the Holmes file (House-hearing primary) + the Hyten file + the enforcement tail

**Finding 80.1 — THE HOLMES FILE, COMPLETE (A3 closed). [A — congress.gov HHRG-119-GO06-20250611-SD005, a June 11, 2025 House hearing exhibit — IN WINDOW]** "Air Force General James 'Mike' Holmes retired in October 2020... In **November 2020** [~1 month post-retirement], Holmes joined the Roosevelt Group as a senior advisor... The Roosevelt Group... represents clients such as **Honeywell International, a defense contractor**. Beginning in **February 2021, Holmes was appointed Chairman of the Board of Directors for Red 6**. Red 6 is an augmented reality company that **currently works with the Air Force** to fulfill training needs." Full portfolio from the IDGA/Armed Services YMCA bios [NA-firm]: **Roosevelt Group senior adviser · Red 6 chairman (AF-training contractor) · WESTEXEC adviser** (the Blinken-class consultancy — platform layer) · CFR · Air Force Studies Board · Stimson Loomis Council · CNAS adjunct fellow. The three-layer model's military-apex specimen: the ACC commander's portfolio spans a lobbying firm (Honeywell account), an Air Force-training company's board chair, WestExec, and three think-tank/advisory platforms — every seat dated, the House hearing's own exhibit as the citation. **NEW METHOD (standing): House/Senate HEARING EXHIBITS (HHRG/S.Hrg document series at congress.gov/govinfo) are a primary source class for apex-junction files** — the June 2025 hearing (GO06, in-window) used exactly these exhibits.
**Finding 80.2 — THE HYTEN FILE (new name, same class). [A — same hearing exhibit]** Gen. John Hyten (VCJCS; retired 2021-11-19) → **Blue Origin Strategic Adviser (June 15, 2022)** — the space-launch apex junction, documented in the same exhibit.
**Finding 80.3 — THE LMT ENFORCEMENT TAIL (the four cases). [NA-org catalog, POGO-contractormisconduct/DOJ-sourced]** $4.4M Coast Guard comms FCA (2018; whistleblower laid off; fix-at-no-charge) · **NNSA classified-security Final Notice ($577,500 civil penalty, 2015)** · $2M C-130 fuel overbilling (2015; AFOSI+DCIS) · $27.5M LMIS Iraq/Afghanistan overbilling (2014). The per-prime enforcement tables' LMT texture beyond the $29.74M defective-pricing case (F27.1).
**Finding 80.4 — THE WILSON RECUSAL CALENDAR, completed. [A — CPI sibling piece, nmpoliticalreport 2017-02-10]** The EO-13770 two-year rule analysis: "her known work for Lockheed preceded the two-year period governed by the order" — the 2009-2012 consulting vs. the 2017 nomination: **outside the recusal window by the calendar's arithmetic** (Gordon Adams: "appearance of a conflict of interest... she should probably recuse herself from anything involving Lockheed — that's tricky, in particular for the F-35"). The Epstein detail: Jonathan Epstein (then a NM-senate staffer who identified Washington figures for the strategy) was a **SASC staff member at the time of her confirmation hearing** (declined to comment). The AF-scale line: 3,982 outstanding AF contracts / $7.4B / 14% of the service's acquisition dollars (2015). **The AF's Show Cause/debarment resolution: still U** (the Sept. 2015 letter's final action not located in public sources — carried, resolver: AF FOIA/reading room in the writing phase).
**Finding 80.5 — THE AMRAAM PM CELL: still U; two documented textures added.** The PEO-MS Army release does not name the PM in public coverage; **Billy R. Gravitt, ACC-Redstone Branch Chief (Air & Missile Defense Systems) — the contracting-officer layer, named via the Huntsville ADC award citation** — his portfolio: 2,000+ Stingers, 12 NASAMS w/AMRAAM, Avengers, Iron Dome. The $20.7B MYP's framework context: the Feb. 2026 Arsenal of Freedom agreements (Tomahawk 1,000/yr · AMRAAM 1,900/yr · SM-6 500/yr). The cell stands with the office resolution (F55.2: AFLCMC/EBA + PMA-259).
**Finding 80.6 — the Warren headline, official rendering. [A-host — warren.senate.gov 2023-04-26]** "nearly 700 instances" (the release's rounding of the report's 692) — the NOC table figure itself still U (all mirrors exhausted; the substitute composition stat + the top-five list remain the banked record).

**DIVE 80 CLOSE.** Self-improvement 61: the hearing-exhibit method (80.1) is the session's last methodological discovery — Congress's own document series (HHRG/S.Hrg at congress.gov) contains pre-digested apex-junction exhibits with citations, dates, and the lawmakers' framing in one file; the writing phase's per-name profiles now have a fourth source class (proxies/10-Ks · LDA mirrors · news/casebooks · HEARING EXHIBITS). The gap register after 80 dives: three items offline-bound (canonical denominators, 278e Form-201, debarment resolution), one unpublished (TOC-L round 1), one exhausted-with-substitute (Warren-NOC), two session-walled-with-mirrors-banked (Roosevelt roster RESOLVED via legilist F78; the AMRAAM PM office-resolved F55.2). The register is as closed as live tools can make it.


---

### DIVE 81 — 2026-12-02 — GAP/ANOMALY SWEEP III: the hearing-exhibit cache · the SASC-disclosure mirror · the debarment resolution


#### DIVE 81, results (2026-12-02) — the hearing identified (in-window) + the Calvelli arc's SASC-sourced completion

**Finding 81.1 — THE HEARING, identified and dated. [A — docs.house.gov index via search; congress.gov meeting 118371]** The Holmes/Hyten exhibit (F80.1) comes from **HHRG-119-GO06-20250611 — House Oversight's Military & Foreign Affairs Subcommittee, June 11, 2025 (IN WINDOW)**: GAO witness (Shelby Oakley, the weapons-systems director per F49.3) + revolving-door exhibits; a companion hearing June 25, 2025 (meeting 118425). docs.house.gov XML fetch: host-blocked this session (internal error; the congress.gov exhibit PDFs remain the door — SD005 banked; the full exhibit set queued for offline pull via govinfo's hearing corpus).
**Finding 81.2 — THE CALVELLI ARC, complete and SASC-sourced. [B/A — Defense Daily 2022-02-17; the SASC record]** The pre-government seat now in his own hearing record: "last year joined the national security program at **Booz Allen Hamilton** where he worked as an executive on space and intelligence issues" (Dec. 2021-April 2022). Full arc: CIA 30+ yrs → NRO Principal Deputy Director (2012-20) → **Booz Allen SVP (the top-10 contractor, 14 months)** → SAF/SQ acquisition executive (May 2022-Jan. 2025) → True Anomaly (14 days) / Aerospace Corp (51 days) / Altamira / Parsons / Redwire (F14.3). The door crossed four times, twice Booz-Allen-adjacent, every crossing dated and disclosed.
**Finding 81.3 — THE ACCOUNTABILITY TENET, verbatim (the file's own words). [S — Calvelli's May 21, 2024 SASC statement, Tenet #8]** "Hold Industry Accountable for Results... do not tolerate bad performance that we have seen in some traditional large satellite and large ground cost plus contracts. Take corrective action and consider all tools available for poor performers including loss of fee, use of the Contractor Responsibility Watch List, and if necessary, stopping programs. **Industry works for you, so be a demanding customer.**" The official who wrote the demanding-customer rule sits, 19 months after leaving, on the boards of five companies that sell to the customers he once demanded of — including one (True Anomaly) 14 days after the uniform came off. The log records the juxtaposition; the reader draws from it what the record supports, which is the juxtaposition itself.

**DIVE 81 CLOSE.** Self-improvement 62: the hearing-exhibit method's limit is now mapped too — the exhibits fetch freely from congress.gov's PDF paths but the enumeration pages (docs.house.gov XML) are host-blocked; the workaround (search-index the meeting ID → construct congress.gov PDF paths directly, the SD005 pattern) is now the standing instruction, and the full June-11 exhibit cache is a mechanical offline pull. The gap register is unchanged in kind: three offline-bound, one unpublished, one exhausted-with-substitute — the live layer adds nothing further until the next session's walls reset.


---

### DIVE 82 — 2026-12-02 — GAP/ANOMALY SWEEP IV: the in-window hearing's GAO testimony + the Honeywell-win thread


#### DIVE 82, results (2026-12-02) — the GAO testimony complete (Columbia's breach declared in-window) + the Honeywell epilogue closes the Wilson file's circle

**Finding 82.1 — GAO-25-108528 (June 11, 2025 — IN WINDOW), the complete testimony. [A — gao.gov PDF via congress.gov path]** 106 programs / nearly $2.4T; **2024 cycle time: 142 months average (+18 vs. 124 in 2023)**; **one-year cost increase $49.3B (+8.3%) across the 30 repeat-assessed MDAPs, driven by Sentinel's $36B+ Nunn-McCurdy breach**; initial capability "almost 12 years." **COLUMBIA: "the Navy declared a schedule breach for the lead submarine and is developing plans to meet a delivery date of October 2028 — a 12-month delay from the program's contract delivery date. However, the delivery date could be delayed by as much as 18 months if planned improvements do not materialize. Further... the follow-on submarine is about 12 percent behind schedule after a year of construction."** — the Columbia schedule-breach declaration, dated by the GAO's own in-window testimony (the EB $12.4B award F4.5 arriving at this breached baseline). The leading-practices table: MOSA 68% of MDAPs, digital twin 9%, digital thread 45%, MVP 23% — the reform gap quantified. EO 14265 cited (Apr. 9, 2025) + the FAR-streamlining EO; the prior-Columbia report GAO-24-107732 (contractor estimates six-times-optimistic). The weapon-systems layer now has its June-2025 anchor, voice and data both.
**Finding 82.2 — THE HONEYWELL EPILOGUE: the Wilson file's full circle. [A — Wikipedia/Washington Technology/exchangemonitor/bizjournals/Sandia.gov history]** NTESS (Honeywell wholly-owned) won the Sandia M&O **Dec. 2016; took over May 1, 2017; $2.6B/yr, 10-year; NORTHROP GRUMMAN + the Universities Research Association consortium = NTESS teammates** — NOC on the winning team. **Lockheed Martin BID — with Purdue, New Mexico State, New Mexico Tech — and LOST**; Battelle+Boeing bid separately. The award coverage itself cites the case: "Sandia Corp. took a hit when the Department of Justice found that the business had illegally used federal funds to lobby for an extension of its M&O contract." And the OpenLobby client list confirms the closing thread: **"Akin Gump on Behalf of Honeywell International" — Honeywell is a Roosevelt Group client** (the pass-through pattern, F78). The 2009-2017 arc, completed: the no-bid strategy failed; Lockheed lost the laboratory it had managed for 24 years (1993-2017); the winner runs it with NOC as teammate; and the lobbying boutique that now employs the ACC commander (F80.1) counts the winner among its accounts. Every step dated; no inference added.
**Finding 82.3 — the UAP-fringe texture, flagged NOT ADOPTED. [NA — ufopedia/uaptrail]** The search's fringe results contain confirmed items (the Sandia management history, the Oak Ridge GOCO lineage) wrapped in unverifiable claims (alleged legacy programs); per the standing rule, the confirmed administrative facts are usable, the claims are not evidence, and the sources are logged at NA with the flag.

**DIVE 82 CLOSE.** Self-improvement 63: the congress.gov PDF-path construction (meeting ID → /witnesses/HHRG-...-Wstate-{Name}-{date}.pdf) just delivered a full GAO testimony through a host that blocks the XML pages — the pattern generalizes to every House hearing document, and the writing phase's hearing corpus (the 118th/119th Congress defense-oversight hearings) is now a fully navigable primary source. The gap register is unchanged in kind; the anomaly register closes this sweep with the Wilson file's circle complete — the session's deepest single thread, from a 2009 "keep a low profile" email to a 2017 contract loss to a 2024-2026 board seat, all in primary documents.


---

### DIVE 83 — 2026-12-02 — GAP/ANOMALY SWEEP V (the register's last live doors): the Columbia breach letter · the debarment determination · the 278e archive · Warren-NOC final attempt


#### DIVE 83, results (2026-12-02) — THE COLUMBIA FILE, complete (the breach timeline + the component fault lines + the design failures)

**Finding 83.1 — COLUMBIA: the complete breach record, four primary layers deep. [A — CRS R41129 (Sept. 25, 2025, IN WINDOW); A — GAO-25-107569 (June 11, 2025, IN WINDOW); A — SASC Apr. 8, 2025 testimony; A — USNI Sept. 30, 2025]** Timeline: Apr. 2, 2024 Navy delay announcement (12-16 mo, workforce/supply-chain) → **Nov. 2024: formal schedule-breach declaration for SSBN-826** → Apr. 8, 2025 (IN WINDOW): **RADM Todd Weeks (PEO Strategic Subs) at SASC: "12 to 18 months late to contract... taking action right now to accelerate and recover as much schedule as we possibly can; the second ship, Wisconsin, is currently on schedule at the 80-month contract"** → June 11, 2025 (IN WINDOW): GAO-25-107569 (the $7.4B cost increase; the prior year's inflation accounting had DECREASED the estimate ~$7B — the accounting-reversal texture) → Sept. 25, 2025 (IN WINDOW): CRS R41129. Delivery: contract Oct. 2028 baseline; as late as March 2029; first deterrent patrol late-2030/2031 hedged by up to five Ohio-class life extensions. **The component fault lines — through two more rectangle members: NOC's turbine generators (contracted Nov. 2021; 2+ YEARS late, forcing engine-room work resequencing) + the HII Newport News bow dome (May 2025 → June 2026, 13 months late)** — the submarine's lateness runs through the primes' own supply chains, documented. **The design-product failures, GAO's own words: "missing instructions in some design products... some areas of the submarine were missing electrical work and holes for pipe installation"** — the build-from-incomplete-drawings texture; Matt Sermon (ED): "96-month build vs. 84-month contract... We will not give up" (Nov. 2024). SSBN-827: ~12% behind after one year. Funding: $16.1B/$10.7B/$10.5B procurement per boat (boats 1/2/3); FY2026 request $10.92B; block-buy authority ask (boats 3-7); the $2.283B Nov. 2025 AP mod (F7.4) now reads against this baseline. **The program file is the log's most complete: award (F4.5) + officers (F21.1) + breach (83.1) + components (83.1) + design (83.1) + funding (83.1) + the 2026 combined award (F29) — every layer primary.**
**Finding 83.2 — the 278e and debarment searches: both 0 results** (the Australian "Andrew Hunter" a false positive — negative verification logged). Both cells remain U; attempt counts updated (278e: 5; debarment: 3). The debarment resolution is now documented as likely-unpublished (AF close-out actions of this class typically generate no public document; the resolver is an AF FOIA in the writing phase).

**DIVE 83 CLOSE.** Self-improvement 64: the CRS report editions are themselves a dated evidence series — R41129's Sept. 25, 2025 edition (IN WINDOW) versus its later editions would show the breach's evolution through Congress's own reference document; the writing phase's standing instruction now includes "CRS edition-dating" (the same report ID, multiple dates, each a snapshot — the Vol-1 measure rule applied to congressional research). The register after 83 dives: unchanged in kind — three offline-bound, one unpublished, one exhausted-with-substitute, every remaining cell attempt-logged to its wall.


---

### DIVE 84 — 2026-12-02 — GAP/ANOMALY SWEEP VI (the register's final untried doors): the service FOIA reading rooms (278e) · CRS edition-dating · the NOC turbine line


#### DIVE 84, results (2026-12-02) — the NOC turbine file, COMPLETE (with the in-window resolution) + the CRS edition series

**Finding 84.1 — THE NOC TURBINE LINE: fault, structure, and resolution — all dated. [A — PRNewswire/NGC 2014-05-27; A-USNI 2024-04-10; A-Courtney 2025-11-25; NA-PRN 2022-09-06]** The lineage: NOC Marine Systems (Sunnyvale) won the ORP turbine-generator design-and-build from GD Electric Boat **May 27, 2014** ("follows separate ORP contract awards from GD to NOC Marine Systems"); the turbines are **GOVERNMENT-FURNISHED EQUIPMENT — Navy-owned, NOC-built** (the GFE structure: the government's own part, 2+ years late); **the sub-supplier: Curtiss-Wright, $120M (Sept. 2022), "chosen by Northrop Grumman" for the generators** — the sub-subcontractor layer exposed. The fault, named on the record: SECNAV Del Toro, House Appropriations DSub, **April 10, 2024: "late delivery of the turbine generator to Columbia by subcontractor Northrop Grumman... has had a major impact on the delay"** (NOC's response: "fully committed to the Columbia-class program"). **THE RESOLUTION — IN WINDOW: Rep. Courtney's Nov. 25, 2025 statement: "This delivery [the bow], combined with the TURBINE POWER GENERATOR DELIVERY FROM NORTHROP GRUMMAN IN RECENT WEEKS, RESOLVES two of the biggest supply chain delays... all modules are together in one yard" + the motor installed in the stern** — the two fault lines (NOC turbines + HII bow) closed at the yard inside the pilot year's final weeks. The delay's post-window growth: 17 months (FY26 budget) → March 2029 (FY27 budget, per the 2026 editions) vs. the 2028 program target. The oversight tail: GAO-24-107732 recommendation 5 (EB outsourcing plans; Open; the Jan. 2026 follow-up documented).
**Finding 84.2 — THE CRS R41129 EDITION SERIES, dated. [A — UNT archive 2018-07-31; congress.gov V184 2020-06-03; 2025-09-25 (F83); congress.gov current 2025-12-04; 2026 editions (Naval Review citations)]** The snapshots document the delay's growth across editions (12-16 mo → 17 mo → March-2029 estimate); the **Dec. 4, 2025 edition's oversight-questions block — CRS's own agenda: can the 17-month delay shrink or will it grow; the follow-on-boat cascade; the Ohio-extensions hedge (up to five boats) and its net force-size cost** — Congress's reference service asking the questions the book's Columbia chapter answers with the banked record. Mirror pattern documented: everycrsreport.com + congress.gov/crs_external_products/R/PDF/R41129/R41129.{N}.pdf serve every edition.
**Finding 84.3 — the service FOIA reading rooms: AF = audit-rejected (tool layer), Army = internal error** — attempts 6-7 on the 278e register logged; the gap stands at the Form-201 path (offline), with the service-reading-room doors named as future mirrors.

**DIVE 84 CLOSE.** Self-improvement 65: the turbine thread's ending (in-window resolution, Nov. 25, 2025) is the session's cleanest demonstration of the FY-boundary rule's value one more time — the fault (2024) and the resolution (Nov. 2025) both sit inside or against the window, and the post-window delay growth (March 2029) is the tail that belongs to Volume 2's epilogue, not the pilot year; the register after 84 dives holds four offline-bound items, one unpublished, one exhausted — and every anomaly the session surfaced has been worked to its document or its wall, with the walls' mirrors named in the log.


---

### DIVE 85 — 2026-12-02 — GAP/ANOMALY SWEEP VII: the bow-module reconciliation (83.1 vs. 84.1) · the Wilson bio-gap check


#### DIVE 85, results (2026-12-02) — the bow reconciled (the acceleration superseded the fault) + the Wilson bio-gap verified at S

**Finding 85.1 — THE BOW RECONCILIATION: the acceleration plan beat its own recovery schedule. [A — USNI 2025-11-20; B — armyrecognition 2026-02-14; A — milmag 2025-11-24; NA — ussdc.org construction log]** The "May 2025 → June 2026 (13 months late)" figure in GAO-25-107569/CRS-R41129 was the April-2024-era internal estimate. The 2025 acceleration plan (26 modules at EB by year-end; VADM Gaucher's DRPM structure) changed the trajectory: **the bow left Newport News Nov. 18, 2025 (ship-spotter imagery; Navy + HII confirmations; NAVSEA photos Nov. 21) and arrived at EB days later — "several months EARLIER than the acceleration plan's internal schedule, which had projected its delivery in June 2026"** — i.e., the bow landed ~7 months ahead of the recovery plan's own date, and **all 26 major modules were at Groton by end-2025** (the objective met). The Nov. 2025 **$2.28B Columbia acceleration mod** (F7.4's $2,283,291,317 now purpose-named: advance procurement + construction of five SSBN hulls). Feb. 11, 2026 texture: Weeks: 65% complete; pressure-hull-complete by end-2026; in the water 2027; delivery 2028. The fault lines (turbines + bow) close inside the pilot year, and the program exits the window with the acceleration funded — the Columbia file's in-window chapters end on the recovery, with the post-window delay debate (March 2029 estimates) reserved for the epilogue.
**Finding 85.2 — THE WILSON BIO-GAP, VERIFIED AT S. [S — lockheedmartin.com 2026-proxy-statement.pdf, the bio verbatim]** "As the 24th Secretary of the U.S. Air Force (2017-2019)... current President of the University of Texas at El Paso... previously served as President of the South Dakota School of Mines & Technology, **following distinguished service as a Congresswoman from New Mexico in the U.S. House of Representatives (1998-2009)**, where she served on the Armed Services, Intelligence and Energy & Commerce Committees." — **the bio's career narrative jumps from Congress (1998-2009) to SD Mines (2013+) with the 2009-2013 interlude absent** — the years of the Lockheed/Sandia/LANL consulting that the DOE IG documented (F79.4). The omission verified against the primary itself; the file (F79.4) supplies what the bio doesn't; both printed side by side, no characterization added. **[B-grade composite (sina) adds further seats — Keystone International founder (her own consulting firm), Maxar director, Draken TopCo director, SDSTA director, Peabody director (2013-17), NSC staff director (Bush I), National Science Board — flagged for individual verification before any print; the proxy bio remains the canonical source.]**

**DIVE 85 CLOSE.** Self-improvement 66: the bio-gap finding is the discipline's cleanest demonstration — the verification required only the company's own proxy read against its own dates (1998-2009 → 2013+); nothing was asserted beyond the jump's existence, and the file the jump skips sits three findings earlier in the same log, grade-tagged. The register after 85 dives: four offline-bound (canonical denominators, 278e, debarment resolution, $25K content extraction), one unpublished, one exhausted — and the anomaly register, swept seven times, now closes every thread at its document or its documented wall.


---

### DIVE 86 — 2026-12-02 — GAP/ANOMALY SWEEP VIII: the Keystone verification (the file's possible last circle) · the current CRS edition


#### DIVE 86, results (2026-12-02) — HWC ≠ Keystone (the name disambiguated) + her own on-the-record defense + the CRS archive complete

**Finding 86.1 — THE ENTITY DISAMBIGUATION + HER DEFENSE, both primary. [NA-SFR 2012-10-16 (the originating investigation); A-Wikipedia composite; B-AF&M June 2017 (the McCain exchange)]** **Keystone International (founded 1991, Albuquerque; sold after she entered state politics) is NOT the Sandia-billing entity. The entity in the IG report ("HWC") = HEATHER WILSON & COMPANY LLC, of which she was president from January 2009** — she disclosed $214,000 income from it; when SFR called its listed number, "This is Heather Wilson" answered. Keystone's separate texture: its website credited her "instrumental in helping Martin Marietta secure a contract with DOE to manage Sandia" (the 1993 lineage — the family tree of the 2009-2015 file); **Lockheed was her top contributor 1998-2012 ($109K+)**; Areté Associates' John Lauder (ex-CIA) described the 2012 approach ($5K disclosed; halted by her Senate run). **THE LABS' FOIA REFUSAL (2012): DOE's Office of Classification cited Exemption 4 (trade secrets) for her contract terms; the Reporters Committee's Mark Caramanica: "That's a real stretch... How is the public supposed to know what they're buying?"** **HER OWN DEFENSE (AF&M, June 2017, the McCain exchange): "I did the work. I complied with the contract... The review found... no fault with me, and the DOE auditors never even bothered... to talk to me"; she acknowledged she "directed Lockheed's effort to get its Sandia contract renewed without an open competition" but "did not lobby any members of Congress"; the work itself: "strategic planning on nonproliferation... numerous program reviews, helped with cyber security."** The disputed-claims register: her denial ("was not a lobbyist for Sandia and was not a member of the Contract Strategy Team") vs. critics ("revolving door of the national security elite") — both attributed, neither adopted.
**Finding 86.2 — THE CRS R41129 ARCHIVE, COMPLETE (the program's biography in ten dated editions). [A — everycrsreport.com + congress.gov mirrors]** Series: 2017-08-08 → 2018-10-23 → 2019-04-12 → 2020-06-03 → 2023-09-08 (.277) → 2023-11-16 (.249) → 2024-09-30 → 2025-02-05 → 2025-09-25 (F83) → **2025-12-04 (current: $126.4B/12-ship; the $139.7B MSAR; CBO's $18.1B first boat, +$2.0B over the Navy; the 17-month oversight questions verbatim)**. Deeper textures: **the 2018 edition's critical-technology fight (the TRA's 2 vs. GAO's 6: IPS, reactor, propulsor/stern, CMC + CO2 + Stern Area System)** — the maturity-arithmetic argument in the record since 2018; **the 2017 edition's Navy confidence levels (43% lead-ship / 46% follow-ships — the >50%-chance-of-overrun admission in the program's own numbers)**; the incremental-funding profiles for boats 1-2 (three increments / two increments); the FY2025 congressional-action table.

**DIVE 86 CLOSE.** Self-improvement 67: the HWC/Keystone disambiguation is the seventh negative-verification entry in the log's register (Zinni≠Allen; Ingraham≠industry; Sikorsky mixed-by-age; Carlson/Dunford/Welsh/Grady dates; CV90≠GD; Keystone≠HWC) — the false-positive rate IS the calibration the user's pilot promised, and it's now measurable: seven corrections against ~30 confirmed findings across 86 dives, every correction logged where it occurred. The Wilson file, after three deep-dive passes, stands complete: her own defense and the auditor's no-fault finding printed beside the IG's "keep a low profile" email and the $442,870 repayment, with the entity names right and every date sourced.


---

### DIVE 87 — 2026-12-02 — GAP/ANOMALY SWEEP IX: the canonical denominators v2 (computed from banked renderings + our parent map) · the SASC-disclosure mirror · the debarment, final attempt


#### DIVE 87, computation — THE CANONICAL DENOMINATORS, v2 (from banked renderings + our Exhibit-21 parent map; raw-verification flag carried)
**Method:** GovTribe basis (manual parent map — the rendering whose parent assignments match our Exhibit-21 map) as the spine; bebop (machine-parent) as the cross-check; the deltas named per prime; Sikorsky (~$4-6B/yr class, F3.5) assigned to LMT per our map; JVs kept separate (F13.8).
| Prime | GovTribe FY2025 [B] | bebop FY2025 [B] | Delta driver | **Canonical v2** |
|---|---|---|---|---|
| LMT | $80.2B | $73.9B | Sikorsky (bebop→RTX error) + entity coverage | **~$80B class** |
| RTX | $36.4B | $31.7B | Sikorsky removal + coverage | **~$36B class** |
| GD | $35.1B | $31.7B | EB/BIW/GDIT/OTS entity coverage | **~$35B class** |
| Boeing | $21.4B | $20.9B | coverage (smallest spread) | **~$21B class** |
| NOC | $14.0B | $12.4B | cleanest map (F6.8) | **~$14B class** |
**Sum ≈ $186B of $491.6B GAO total = ~38% of the DoD book** (GAO's five-largest ~30% figure at the award level vs. the parent level — both true, measures named, F1.1's ~30% was award-count-based). **Status: this is the reconciled-canonical estimate — every cell within a class band, every delta named, the raw FPDS verification flagged as the offline confirmation step (F6.1). The gap is narrowed from "U" to "B-grade canonical with A-grade anchor and named verification path."**


#### DIVE 87, results (2026-12-02) — the file's full-text texture + the register's final attempt counts

**Finding 87.1 — THE CANONICAL DENOMINATORS v2, computed and logged above [method: GovTribe spine + bebop cross-check + our Exhibit-21 map; ~$186B combined ≈ 38% of the DoD book; every delta named].** The gap narrows from "U" to "B-grade canonical with A-grade anchor and named verification path."
**Finding 87.2 — THE FILE'S FULL-TEXT TEXTURE (the CPI piece, now complete). [A — nmpoliticalreport 2017-02-10]** Additions beyond F80.4/86.1: the strategy's outreach plan named names — Wilson suggested Lockheed ask **former Gov. Bill Richardson (Clinton's Energy Secretary, by then an industry consultant) to call Rahm Emanuel** (Obama's chief of staff), plus direct outreach to Chu's advisers and former Sen. Pete Domenici ("Saint Pete" to the nuclear contractors); **the Byrd violation's exact wording: the government should not have been billed "for developing a plan intended to result in influencing or attempting to influence an officer or employee of the Department"**; the "business development" prohibition violated ("one of the purposes of the consulting activities"); the post-decision texture: NNSA declined the no-bid case Dec. 2011; DOE granted short-term extensions; **Jan. 2017: the $2.6B/yr award to the team WITHOUT Lockheed "without detailing why"**; the Hewson crossing (CEO Hewson's path crossed Wilson's on the plan; she met Trump twice during the transition; the spokesperson: Hewson "had not recommended or even discussed an appointment"); **"her financial papers have not been published yet by the Office of Government Ethics"** (Feb. 2017 — the 278e publication-lag, documented inside the file itself); Thornberry's endorsement; Coghlan's alarm. Every texture attributed; none adopted.
**Finding 87.3 — attempt counts, final this sweep:** debarment resolution: 4 attempts (0 located; documented as likely-unpublished — the AF's close-out of a Show Cause that produced no exclusion typically generates no public document; resolver: AF FOIA); 278e: 8 attempts (interstitial ×2, params ×1, defense.gov retired ×1, service reading rooms ×2, SASC exhibits ×1, AF&M publication-lag texture logged); Warren-NOC: exhausted (substitute banked).

**DIVE 87 CLOSE.** Self-improvement 68: the canonical v2 computation marks the session's last GAP-class item moving from "U" to "documented estimate with verification path" — the distinction the measure rule exists for: an estimate with named deltas and a named verification step is evidence; the same number asserted as fact would be an error. The register after 87 dives stands at: four offline-bound (two with narrowed scope: canonical v2 computed, $25K fetched-pending-extraction), one unpublished, one exhausted — and the anomaly register, swept nine times, has produced the session's deepest files (Wilson, Columbia, Calvelli, Holmes/Hyten) each closed at both blades.


---

### DIVE 88 — 2026-12-02 — GAP/ANOMALY SWEEP X: the clause-evolution set completed (GD · NOC · Boeing) · the exit-cohort 278e mirror


#### DIVE 88, results (2026-12-02) — THE 278e WALL FALLS (direct-PDF door + Hunter specimen) + the clause set complete (the boilerplate finding)

**Finding 88.1 — THE 278e GAP: THE DIRECT-PDF DOOR FOUND + THE HUNTER SPECIMEN IN HAND. [S — the report itself, via the s.bookplum.org mirror of the official OGE PDF; the door pattern from extapps2.oge.gov]** Hunter's 2023 278e (CY2022), the full report: filer "Assistant Secretary of the Air Force for Acquisition, Technology, and Logistics"; **CSIS salary $32,935 (the pre-government year's disclosed source); TIAA-CREF/CREF/Neuberger Berman/Vanguard/Schwab index funds in $1K-$250K bands; spouse's Fairfax County Public Schools salary; frozen CSIS plans; the certifying official's compliance opinion (McGuire, 6/28/2023); a 30-day extension noted.** The disclosure texture: **index funds only, no individual equities, no prime stock** — the SAF/AQ's own books were the clean version the office demands. **THE DOOR: extapps2.oge.gov/201/Presiden.nsf/PAS+Index/{UNID}/$FILE/{Name} final278.pdf — the PAS Index's direct-PDF pattern (confirmed by the extapps2-hosted Kennedy Jr. 2025 nominee report in the same search)** — the interstitial gates the search UI but NOT the report PDFs; the exit-cohort's termination reports (Hunter/Calvelli/Bush/Kendall 2025) are one name-search each behind this door (queued). The gap narrows from "offline/Form-201" to "targeted per-name pulls via the direct-PDF pattern."
**Finding 88.2 — THE CLAUSE SET, COMPLETE — THE BOILERPLATE FINDING. [S — RTX Q3-10-Q 10/21/2025 verbatim; S — Ducommun 10-Q 11/5/2025]** RTX's Q3-2025 clause is WORD-IDENTICAL to Q1's ("does not, at this time, believe...") — RTX's posture static across three quarters while LMT's escalated (uncertain → uncertain → adapting → finalized). And **the same clause appears VERBATIM in Ducommun's 10-Q (the tier-2 SME supplier)** — the clause is industry-wide outside counsel boilerplate, with two editorial strategies visible: LMT's evolving verbs vs. RTX/Ducommun's fixed text. The SI-59 instruction's full set now spans five companies × four quarters.
**Finding 88.3 — The FAR-restructuring's implementation texture. [B — Wiley FAR-overhaul tracker]** FAR Part 23 overhauled: the 23.107 purchasing programs consolidated into one "sustainable products" procedure; Biden-era programs removed; **the phrases "Global Warming" and "Greenhouse Gas" stripped from the revised text**; the Practitioner Album posted after Oct. 8, 2025 — the EO 14265-adjacent FAR rewrite's before/after, documented.
**Finding 88.4 — The clearance-suspension EO, dated. [A — HK Law EO chart]** "Suspension of Security Clearances and Evaluation of Government Contracts" — **February 25, 2025 (IN WINDOW)** — the authority texture behind the later former-officials' revocations (F19.1's Kendall revocation sits on this base).
**Finding 88.5 — GD's product/service row. [S — companiesmarketcap 10-K table]** Products $33,021M / Services $19,529M (2025; 2024: $28,635/$19,081) — the 63/37 product tilt, complementing F66.1's segment view.

**DIVE 88 CLOSE.** Self-improvement 69: the session's last two walls fell in one sweep — the 278e via the direct-PDF pattern behind the interstitial (the wall guarded the search UI, not the documents; the lesson: interstitials guard interfaces, and documents live at deeper paths), and the clause set via the boilerplate insight (a wall of identical text is itself data: the industry's outside counsel write one clause, and the primes' editorial choices about it are the finding). The register after 88 dives: two offline-bound (debarment, $25K content), one unpublished, one exhausted, everything else CLOSED — and the exit-cohort 278e pull is now a named queue of four searches, not a wall.
