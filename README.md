# Specset — FedRAMP 20x Marketplace

Source repository for Specset's public FedRAMP information supporting our **FedRAMP 20x Class A Certified** listing on the [FedRAMP Marketplace](https://www.fedramp.gov/20x/).

**Canonical public endpoints (CDS-CSO-PUB):**

- Machine-readable: **https://specset.com/fedramp/fedramp.json** — served as `application/json`, no authentication, no approval workflow
- Human-readable: **https://specset.com/fedramp/**

`fedramp.json` conforms to the [FedRAMP Certification Package Overview JSON Schema (2026-06-24)](https://fedramp.gov/schemas/fedramp-certification-package-overview-schema-2026-06-24.json). The human-readable page is generated from `fedramp.json` by `build.py`, keeping the two formats consistent per [CDS-CSO-CBF](https://www.fedramp.gov/2026/reference/certification-data-sharing/#consistency-between-formats). Never hand-edit `index.html` — edit `fedramp.json`, run `python3 build.py`, and republish both files.

The Class C overview also carries the independent assessor's overall summary of its assessment ([CPO-CSO-OSA](https://www.fedramp.gov/2026/reference/20x/c/certification-package-overview/)), under `overallSummaryOfAssessment`. The schema has no field for it. `assessment_summary.py` copies it, unchanged, from the public assessment summary the assessor supplies for the overview, and records that file's SHA-256. The assessor's complete controlled annex, with its findings for every practice, is named by its SHA-256 and is a request-access trust-center resource. Neither file is committed to this public repository. Never edit the assessor's words in `fedramp.json`: re-run `python3 assessment_summary.py SUMMARY.json` (`--check` confirms the copy; `--annex ANNEX.json` confirms the annex is the file the summary names, with the same paragraphs), then `python3 build.py`.

- **Provider:** Specset
- **Offering:** Specset Cloud Platform (SCP)
- **FedRAMP Package ID:** **FR2631258135** — [Marketplace listing](https://www.fedramp.gov/marketplace/products/FR2631258135/) (listed 2026-08-13; Class A certified 2026-11-06). This is the only listing for the offering. A duplicate created at intake, FR2631747321, was reported for retirement on 2026-08-31 and again in listing-update ticket #67448 (2026-09-14); on 2026-11-09 it was no longer listed (its Marketplace page returns 404, and the Marketplace product list has one Specset entry).
- **Website:** https://specset.com
- **Trust Center:** https://trust.specset.com (live; landing page public, no login)
- **Current stage:** FedRAMP 20x Class A Certified (since 2026-11-06), in the Ongoing Certification phase
- **Target framework:** FedRAMP 20x Class A (pipeline open since 2026-08-03; application filed 2026-09-14, help.fedramp.gov #67451; certified 2026-11-06), then Class C on the same boundary (assessment completed 2026-11-24; application submitted 2026-11-28, help.fedramp.gov request 70833; not yet certified)
- **Federal use case:** Direct Use (MKT-IIP-AGU) — agency staff will use the platform directly. The evidence of intent: a federal agency evaluation tenant provisioned with CUI mode enabled since 2026-09-13, the agency's confirmation of the Direct Use case on 2026-08-24, and a paid pilot pending procurement through one of the agency's contractors. No agency has used the service in production yet; the tenant will be listed in the Ongoing Certification Report when agency use begins. Contractor tenants are the contractor's own information systems; a contractor holding a federal contract may invite agency personnel as members of its tenant, and contractors handling CUI under their own contracts may request CUI mode. Specset is not included as a third-party information resource in another cloud service offering, so the Indirect Use case does not apply.
- **Security contact / FedRAMP Security Inbox:** fedramp@specset.com

## Milestones toward FedRAMP Certification

Progress is measured against the goals below and updated at least quarterly, per the FedRAMP 2026 Consolidated Rules.

| Milestone | Target | Status |
|---|---|---|
| Initial Implementation marketplace listing | Jul 2026 | **Complete** — FR2631258135, listed 2026-08-13 |
| Public Trust Center / milestones page live at trust.specset.com | Jul 2026 | **Complete** |
| CDS-CSO-PUB public information published (JSON + human-readable) | Aug 2026 | **Complete** — this repository, served at specset.com/fedramp/. Version 2026.09.14 (commit 18be5d37) is the one filed with the Class A application; the live JSON and page were verified byte-identical to this repository, and the JSON valid against the FedRAMP schema, on 2026-09-14 |
| Public service list and third-party information resources (MAS-CSO-TPR) published | Aug 2026 | **Complete** — `certifiedServices` / `thirdPartyInformationResources` in `fedramp.json`. Since version 2026.10.07 the list is item by item, each item with its security category and whether it is in the Minimum Assessment Scope (CDS-CSO-SVC), and the overview also carries the policy and procedure reference (`policiesAndProcedures`, CDS-CSO-IRP, written by specbook-infra `fedramp/policy_reference.py`) and the cryptographic module list (`cryptographicModules`, CMU-CSO-CMD). Since version 2026.11.09 it also carries the information flows and security categories (`informationFlows`, MAS-CSO-FLO, required in the overview by CPO-CSO-OVR) |
| Define minimum assessment scope / authorization boundary (MAS-CSO-IIR) | Q3 2026 | **Complete** — GCP project `specset-prod-assured` (Assured Workloads, us-west1) plus the third-party resources listed |
| SOC 2 Type II report (Class A basis, FRC-CLA-ASF) issued | Sep 2026 | **Complete** — Prescient Assurance LLC, issued 2026-08-31, Security TSC, period 2026-04-15 to 2026-07-15, unqualified, no exceptions; published on the Trust Center as a restricted, view-only resource with no NDA gate |
| Certification Package (CPO, Security Decision Record, example Ongoing Certification Report, information-resources inventory, procedures, twelve supporting-evidence documents) assembled | Sep 2026 | **Complete** — Security Decision Record v2026.09.14.5 filed with the application; the package is published on the Trust Center as restricted resources (22 requestable, no NDA) since 2026-09-14, and was self-verified the same day (FRC-APP-FCP) |
| FedRAMP 20x Class A application submitted | Sep 2026 | **Complete** — filed 2026-09-14 (help.fedramp.gov #67451); listing update requested the same day (#67448: refresh from this JSON, Direct Use only, retire FR2631747321) |
| FedRAMP 20x Class A certification decision | Nov 2026 (was Oct 2026 until 2026-10-31) | **Complete** — certified 2026-11-06 (FedRAMP ID FR2631258135). FedRAMP's Certification Report is a restricted trust-center resource, open to access requests with no NDA, since the same day |
| Dated progress against these milestones published on the website (MKT-IIP-DCP) | Oct 2026 | **Complete** — https://www.specset.com/security#fedramp-progress, live since 2026-10-22, reviewed at least quarterly against this table; next review by 2027-01-22 |
| First Ongoing Certification Report published | 2026-12-01 | **Complete** — issued 2026-12-01 as a request-access trust-center resource, covering 2026-09-01 to 2026-11-30; the next report is due in the first business week of March 2027, by 2027-03-05, the date published in `fedramp.json` (`nextOngoingCertificationReportDate`) |
| Baseline Key Security Indicators (KSI) evidence assembled | Q4 2026 | **Complete** — the Class C Security Decision Record covers all 46 Key Security Indicators, which Prescient Security's Class C assessment addressed (completed 2026-11-24); persistent validation (drift detection, vulnerability detection, alerting) running since 2026-08-22 |
| Independent assessment for a full operational class (B/C/D) **scheduled** | Within 24 months of listing (by Aug 2028) | **Complete** — Class C certification assessment by Prescient Security, LLC (statement of work issued 2026-07-15 and signed by both parties 2026-07-30; Specset received the executed copy on 2026-10-22), with interview sessions on 2026-11-02, 2026-11-04 and 2026-11-09. The original assessment was completed on 2026-11-20 and the extended review on 2026-11-24; the assessor's overall summary is in `fedramp.json` (`overallSummaryOfAssessment`). Class A itself requires no independent assessment (FRC-CLA-IVV is optional) |
| FedRAMP 20x Class C application submitted | First week of Dec 2026 | **Complete** — submitted 2026-11-28 (help.fedramp.gov request 70833, in intake when read on 2026-11-30). Class C is not certified until FedRAMP decides |

## Updating the listing

FedRAMP reads this listing from `fedramp.json` (it mirrors the JSON verbatim into the Marketplace record). To change anything shown on the Marketplace:

1. Edit `fedramp.json` (never `index.html`), run `python3 build.py`, open a PR — CI validates the JSON against the FedRAMP schema and checks `index.html` is regenerated.
2. Merge, then sync the approved `fedramp.json` and `index.html` into the marketing website repository, [specsetai/specset-website](https://github.com/specsetai/specset-website), following the "FedRAMP public disclosure" section of its README (a pull request of its own that names the package version). Merging there publishes the site through the website repository's continuous integration: the page is served at `https://www.specset.com/fedramp`, and the apex URLs above redirect there with a 301. Only `fedramp.json` and the logo (kept in the website repository) are served byte-identical; the page embeds the body of `index.html` in the website's own document. After the website deploy, confirm the served JSON hash equals this repository's, compare the page's disclosure content (every field and table, the version and the last-updated date) with `index.html`, and record the republish date. The Security Decision Record cites these URLs as the evidence for CDS-CSO-PUB, CDS-CSO-CBF, MAS-CSO-TPR, CCM-OCR-NRD, FRC-CSO-POP and AFC-CSO-INB, so a stale copy makes six rule statements describe a document that is not the one published. The live copy was verified byte-identical to version 2026.09.14 on 2026-09-14, the day the Class A application was filed.

   ```sh
   shasum -a 256 fedramp.json
   curl -sL https://www.specset.com/fedramp/fedramp.json | shasum -a 256   # must print the same hash
   ```
3. No listing request is needed. A change to `fedramp.json` at the same URL appears on the Marketplace after FedRAMP's next site build; check https://www.fedramp.gov/marketplace/products/FR2631258135/ once it has. If it still shows the old text, the accountable official asks FedRAMP through the Generic Request form at help.fedramp.gov. The **[For CSPs] Marketplace Listing Request Form** — https://help.fedramp.gov/hc/en-us/requests/new?ticket_form_id=50939227168027 — takes an update request only when the JSON URL is new or has changed (its JSON Update Acknowledgement, read on 2026-11-09). FedRAMP does not accept listing changes by email.
4. Update the milestone table above at least quarterly (MKT-IIP-DCP).

The Class A application was filed on 2026-09-14 through the **[For CSPs] FedRAMP 20x Certification Application Form** — https://help.fedramp.gov/hc/en-us/requests/new?ticket_form_id=51137131584283 — as ticket #67451, after the FRC-APP-FCP self-verification that day (the byte check in step 2 included). While the application was under review (2026-09-14 to 2026-11-06), `fedramp.json` changed only for corrections and reviewer requests, each noted on ticket #67451. FedRAMP certified the offering at Class A on 2026-11-06; run the step 2 checks after every republish. The same seven-day self-verification applies before any later application (Class C).

## References

- [CDS-CSO-PUB — Public Information](https://www.fedramp.gov/2026/reference/certification-data-sharing/#public-information)
- [CDS-CSO-CBF — Consistency Between Formats](https://www.fedramp.gov/2026/reference/certification-data-sharing/#consistency-between-formats)
- [FRC-APP-FCP — Fresh FedRAMP Certification Package](https://www.fedramp.gov/2026/reference/fedramp-certification/#fresh-fedramp-certification-package)
- [FedRAMP Marketplace Listing rules (2026 Consolidated Rules)](https://www.fedramp.gov/2026/providers/implement/marketplace/marketplace-listing/)
- [FedRAMP 20x](https://www.fedramp.gov/20x/)
