# City pages log

Owned by the daily city-pages SEO worker. Covers `/home-support/<city>/`, `/remote-it-support/*` and the city lists on the two hubs.

Queues alternate each run: **Canada** (home-support + remote-it-support per city) and **US** (home-support per area).

Log created 2026-12-22. Earlier runs were not logged here; their state was read from git history: Toronto (Canada, both pages, merged) and Miami (US, PR #167, merged 2026-12-21). Miami was the most recent run, so the Canada queue ran next.

---

## 2026-12-22: Canada queue: Montreal

**URLs**
- Home users: `/home-support/montreal/`
- Businesses: `/remote-it-support/montreal/`
- Cross-linked to each other. Added to `/home-support/index.html` and `/remote-it-support/index.html` city lists, and to `sitemap.xml`.

**Local facts used, with sources**

Home page:
- Internet providers: Bell (Fibe), Vidéotron (cable and fibre), TELUS in some areas. Coverage varies by address and building. Source: aggregator comparisons (WhistleOut, Topicks, PlanHub) — secondary sources, so the page tells visitors to check the provider's own address lookup. Links to existing ISP pages `/home-support/wifi-router-help/bell/`, `/videotron/`, `/telus/`.
- Housing: duplexes and triplexes (plexes), older brick and stone walls. Wall-type point taken from our own existing Vidéotron page, which already covers older Montreal homes.
- Power: January 1998 ice storm knocked out most of the island's power for days. Sources: Hydro-Québec "Ice storm 1998" page and the Canadian Encyclopedia article (search results only; pages not opened).
- Scams: spoofed police and government numbers. Source: SPVM press-release titles "Fraud: Spoofing of SPVM telephone numbers" and "Fraud: Spoofing of government telephone numbers" (search result titles only).
- Fraud reporting: Canadian Anti-Fraud Centre 1-888-495-8501 (same as the Toronto page). SPVM named, and visitors are pointed to spvm.qc.ca for their station's non-emergency number.
- Language: remote support is English only, stated plainly.
- Time zone: Eastern. 11 am – 11 pm local, matching Toronto.

Business page:
- Privacy: Quebec's private-sector privacy law as amended by Law 25, in force 22 September 2023. Source: quebec.ca news release and McCarthy Tétrault / DLA Piper briefings (search results; the government page wasn't reachable). Covers the privacy officer, incident reporting to the Commission d'accès à l'information, and privacy impact assessments before personal information leaves Quebec.
- Health information: Act respecting health and social services information, most provisions in force 1 July 2024. Sources: Blakes, Gowling WLG and Torys briefings. Whether a private physician's office is covered is unresolved in the sources. The page says "depends on your status" and carries an owner TODO.
- Law society: Barreau du Québec, the lawyers' regulator. Source: barreau.qc.ca pages (search results).
- Time zone: Eastern. Business wording copied from the Toronto business page.

**Sources not reached**
- `spvm.qc.ca` and `www.quebec.ca` did not resolve from the build session. Their details came from search results and secondary sites. Re-check before relying on them.
- The SPVM non-emergency number (514-280-0101 for Station 1, from a Baie-d'Urfé municipal repost of an SPVM warning) was not confirmed on an official SPVM page, so it is not on the page. Owner TODO.

**Target keywords**
- Home: remote computer help Montreal, tech support Montreal home, Bell Fibe Wi-Fi help Montreal, Vidéotron Wi-Fi help, senior computer help Montreal
- Business: managed IT Montreal, IT support Montreal small business, Law 25 IT support, Quebec privacy IT support, remote helpdesk Montreal

**Differences from Toronto (not a doorway page)**
- Quebec privacy law (Law 25) instead of PIPEDA, Quebec health-information law instead of PHIPA, Barreau du Québec instead of LSO.
- Police: SPVM and 514 area code, not Toronto Police.
- Providers: Bell and Vidéotron, not Rogers.
- Housing: plexes, and the 1998 ice storm.
- Language note: English-only service.

**Skipped / not done**
- No French-language pages (owner has not asked for them).
- Nothing else skipped.

**Owner TODOs**
1. Verify the SPVM non-emergency number and any online fraud route on spvm.qc.ca, then add them to the home page scam section (HTML comment in `home-support/montreal/index.html`).
2. Confirm the Quebec health-information guidance for private clinics (HTML comment in `remote-it-support/montreal/index.html`).
3. Confirm the remote-access tool and payment methods (inherited TODO from the Toronto pages' pattern).

---

## 2026-12-23: US queue: New York City (Manhattan)

**URL**
- Home users: `/home-support/manhattan/` (US area; no business page for the US)
- Branch `seo/cities-2026-12-23`, from `main`. Miami (PR #167) was already merged, so no stacking was needed.
- Added to `sitemap.xml` and the `/home-support/index.html` city list (alphabetical, before Miami).

**Local facts used, with sources**

- **Providers and buildings:** Spectrum is widely available across Manhattan, Verizon Fios is wired into many buildings, and Optimum availability varies by building. Some co-ops and condos have a building-wide bulk agreement, so the provider you're billed by can differ from the one wired to your unit. Sources: cabletv.com/ny/manhattan, cityrealty.com ISP article, streeteasy.com "best internet provider NYC" (all secondary; not opened in full). Co-op bulk-billing detail from Habitat Magazine (2017 and 2019 articles, dated). The page points readers to the building office and the provider's own address lookup.
- **Existing ISP pages linked:** `/home-support/wifi-router-help/spectrum/` and `/verizon-fios/`. No Optimum page exists, so none is linked.
- **Prewar buildings and Wi-Fi:** the thick-wall point is general building knowledge, not a sourced claim. Mesh and placement advice follows the existing extender page.
- **Storms, power and flooding:**
  - Sandy (2012): most of Manhattan south of about 39th Street lost power, and several substations flooded. Sources: NYC Sandy after-action chapter on utilities (nyc.gov SIRR "Ch 6 Utilities" PDF, in search results) and DNAinfo / NBC New York coverage (search results).
  - Ida (2021): much of the severe flooding was inside private buildings. Eleven of the 13 storm deaths were drownings in basements of homes. Sources: NYC Emergency Management "Impacts of PTC Ida" PDF, FEMA P-2333 Ida reports, ABC7 (search results). The Federal Reserve Bank of New York basement-housing brief was not read.
- **Fraud reporting:**
  - NY Attorney General consumer complaint line 1-800-771-7755, from ag.ny.gov's "File a complaint" page (search results; the page was not opened directly).
  - NYPD non-emergency: 311, from the NYPD contact page on nyc.gov (search result). The page also lists general inquiries at 646-610-5000, which the page does not use.
  - FTC ReportFraud.ftc.gov and FBI IC3.gov, the same routes as Miami.
- **Time zone:** Eastern. 11 am – 11 pm local, matching the Miami and Toronto pages.
- **Smart-home and building rules:** the note that co-op and condo boards may restrict shared-space installs is general guidance. The page asks readers to check with the building before cable or camera work outside their unit.

**Target keywords**
- remote computer help Manhattan, tech support Manhattan apartment, Spectrum Wi-Fi help Manhattan, Verizon Fios Wi-Fi help NYC, co-op internet help Manhattan, remote tech help NYC seniors

**Differences from Miami (not a doorway page)**
- Police and reporting: NYPD via 311 (Miami uses the county sheriff), plus the New York AG consumer line, not the Florida AG.
- Providers and buildings: Spectrum, Verizon Fios and building-wide co-op/condo contracts, not Xfinity, AT&T and Hotwire.
- Housing: prewar apartments and high-rise buildings, not single-family homes with mesh needs. Storm content covers Sandy and Ida and the basement risk, not hurricane-season back-up power alone.
- Family section: booking help for a parent in another city.

**Skipped / not done**
- No separate NYPD scam hotline. The 646-610-SCAM number is from a 2022 announcement, not confirmed on a current official page.
- Neighbouring-area differentiation (Bergen County, Westchester, Long Island) is for later pages.

**Owner TODOs**
1. Confirm Spectrum and Verizon Fios coverage in Manhattan buildings (HTML comment in `home-support/manhattan/index.html`). The sentence relies on secondary sources.
2. Confirm 311 as the NYPD non-emergency route and whether NYPD has an online report link to add (nypdonline.org was mentioned in search results but not confirmed on an official page).
3. Confirm the NY AG line 1-800-771-7755 on the ag.ny.gov page before the next review.

---

## 2026-12-24: Canada queue: Calgary

**URLs**
- Home users: `/home-support/calgary/`
- Businesses: `/remote-it-support/calgary/`
- Branch `seo/cities-2026-12-24`, from `main`. Added to `sitemap.xml` (both URLs, plus `lastmod` bumped on the two hubs) and to the `#city-list` on `/home-support/index.html` and `/remote-it-support/index.html` (alphabetical, first entry). The two Calgary pages link to each other.
- Audit: `python3 scripts/seo_audit.py` reports 0 errors and no warnings on the Calgary pages. Title and description lengths: home 58 / 143, business 56 / 147.

**Local facts used, with sources**

- **Police and fraud reporting:** Calgary Police Service non-emergency line 403-266-1234; 9-1-1 for emergencies. Online reporting is under "Report a Crime" on calgary.ca, and covers some property and fraud-related incidents within the city. For online financial crime, CPS asks you to file a complaint and keep the police case number for your bank. Source: calgary.ca Report a Crime and non-emergency pages (search results; the pages were not opened in full). Canadian Anti-Fraud Centre 1-888-495-8501 as on the other Canadian pages.
- **Providers:** Telus and Rogers. Rogers and former Shaw customers are covered by the existing `/home-support/wifi-router-help/rogers/` page, which is linked. The existing `/telus/` page is linked too. Telus has said it is building PureFibre across much of Calgary; its April 2026 release covers Calgary-Bonavista. Telus's availability tool is by address. No official neighbourhood map exists, per Telus forum moderators. Source: telus.com PureFibre Calgary area page and the April 20, 2026 release (search results).
- **Condos and apartments:** fibre can reach a building without reaching each suite, and building owners must approve upgrades. Source: Telus community forum posts. These are anecdotal and several years old, so the page says "in some buildings" and asks readers to check with the building office.
- **Hail:** the June 13, 2020 hailstorm caused about $1.2 billion in insured damage, hit northeast Calgary hardest, and damaged about 70,000 homes and vehicles, per the Insurance Bureau of Canada as reported by CBC, The Weather Network, 660 News and Canadian Underwriter (search results).
- **Floods:** the 2013 southern Alberta floods. Insured damage figures vary by source ($2 billion to $3.5 billion). The page does not quote a figure. That basement water was common is general knowledge, not sourced in this run.
- **Time zone:** Mountain Time. Alberta observes daylight time, and so does Pacific, so 9 am – 9 pm Mountain is 8 am – 8 pm Pacific all year. Business hours are not stated with a start time, as for other non-Eastern cities.
- **On-site area:** Abbotsford to Calgary is about 625 km straight-line (our calculation, roughly 900 km by road), outside the 300 km regular on-site area. The page uses "served remotely; on-site visits can be arranged on demand" wording.
- **Privacy law (business page):** Alberta's Personal Information Protection Act (PIPA) covers most private-sector organizations in Alberta, including employee information. It is overseen by the OIPC Alberta. Source: alberta.ca PIPA page and oipc.ab.ca (search results).
- **Health information (business page):** the Health Information Act (HIA) applies to designated custodians (physicians, pharmacists, dentists, optometrists, Alberta Health Services) and their affiliates. Source: oipc.ab.ca HIA page and the University of Alberta HIA comparison (search results). The overlap for private clinics is unresolved in the sources, so the page says the rules depend on the practitioner's role and points to the regulatory college. The June 2026 HIA amendments were reported by IAPP and are not on the page, because they were not checked against the statute.
- **Law society:** Law Society of Alberta, a self-governing regulator under the Legal Profession Act, based in Calgary. Membership is required to practise law in Alberta. Source: lawsociety.ab.ca (search results).
- **Neighbourhoods (home page):** Bridgeland, Hillhurst, Cranston, Evanston. These are general knowledge, not sourced in this run.

**Target keywords**
- Home: remote computer help Calgary, tech support Calgary home, Telus Wi-Fi help Calgary, Rogers Shaw Wi-Fi help Calgary, senior computer help Calgary
- Business: managed IT Calgary, IT support Calgary small business, Alberta PIPA IT support, remote helpdesk Calgary, Alberta HIA clinic IT

**Differences from Toronto and Montreal (not a doorway page)**
- Privacy and health law: Alberta PIPA and HIA, not PIPEDA alone (Toronto) or Quebec Law 25 (Montreal).
- Regulator: Law Society of Alberta, not LSO or Barreau du Québec.
- Police and reporting: Calgary Police Service, 403 area code, not Toronto Police or SPVM.
- Providers: Telus and Rogers/Shaw, not Rogers and Bell/Vidéotron.
- Housing and weather: hail (2020) and the 2013 flood, not the Montreal ice storm or Toronto's older plexes.
- Time zone: Mountain, 9 am – 9 pm local.

**Skipped / not done**
- No Chinook wind content. The search found no sources for it, so it is left out.
- No French-language content (service is in English).

**Owner TODOs**
1. Re-check the Calgary Police Service non-emergency number (403-266-1234) and online reporting route on calgary.ca. They were taken from search results, not from a page opened in full (HTML comment in `home-support/calgary/index.html`).
2. Confirm the Alberta Health Information Act position for private clinics. Also check the June 2026 HIA amendments reported by IAPP against the statute before relying on them (HTML comment in `remote-it-support/calgary/index.html`).
3. Confirm the remote-access tool and accepted payment methods (HTML comment in `home-support/calgary/index.html`, inherited from the Toronto and Montreal pattern).

---

## 2026-12-25: US queue: Bergen County NJ

**URL**
- Home users: `/home-support/bergen-county/` (US area; no business page for the US)
- Branch `seo/cities-2026-12-25`, from `main` (Manhattan PR already merged, no stacking needed).
- Added to `sitemap.xml` and the `/home-support/index.html` city list (alphabetical, between Calgary and Manhattan).
- Audit: `python3 scripts/seo_audit.py` reports 0 errors. No warnings mention the new page.

**Sandbox limit (important)**
- `www.njconsumeraffairs.gov` and `www.bergencountynj.gov` did not resolve from this session (DNS blocked by the session's network settings). Neither official site could be opened.
- So no fraud phone numbers are printed on the page. The page names the NJ Division of Consumer Affairs, the local police department, ReportFraud.ftc.gov and IC3.gov, and links the NJ site. Owner TODO covers the numbers.
- Numbers seen only in search results, not verified on official sites: NJ Consumer Affairs 1-800-242-5846 (several aggregators agree; the state's in-state line is also listed as 973-504-6200), Bergen County Prosecutor's tip line 201-226-5532 (BCPO senior-outreach release, via search), Bergen County Sheriff 201-646-2222 (search result).

**Local facts used, with sources**

- **Providers:** Verizon Fios, Optimum, Spectrum and Xfinity. Availability is uneven and depends on the address. Coverage figures came from aggregators (bestneighborhood.org, cabletv.com, highspeedinternet.com) and disagree with each other, so the page gives no percentages and tells readers to check each provider's address tool. Verizon's own pages (verizon.com/about, press releases) name early Fios towns in Bergen County. Optimum has no ISP page on our site, so none is linked. Existing ISP pages linked: Verizon Fios, Spectrum, Xfinity.
- **Flooding:** Hurricane Ida (September 2021). Bergen County declared a local state of emergency. Towns on the Hackensack and Saddle rivers were hit hardest: Lodi, Wallington, Hackensack, Rochelle Park and Saddle Brook (Wikipedia "Effects of Hurricane Ida in the Northeastern United States" summary; CBS New York coverage of Hackensack). Apartments at the Madison Arms in Hackensack took up to five feet of water (same sources). The NJ statewide toll is reported as 23 (Gov. Murphy, via search) or 30 (another summary), so the page gives no toll.
- **Power:** PSE&G reported about 25,000 of its 2.3 million customers out statewide on 2 September 2021, with most outages in Bergen and five other counties (PSE&G Ida news releases, via search). Also Isaias (August 2020), with over 100,000 out in Bergen County (Patch). Figures were not mixed on the page.
- **Electric utility:** PSE&G serves most of Bergen County. This is general knowledge, not checked in this run; the page says "most of Bergen County".
- **Police:** Bergen County has no county police force; each town has its own police department. Page advises local police for non-emergency reports. General knowledge plus BCPO advisories (search results) that say to contact local police.
- **Weather:** nor'easters, ice storms and summer thunderstorms are general knowledge, not sourced in this run.
- **Time zone:** Eastern. 11 am – 11 pm local, matching the Manhattan and Miami pages.
- **Scam advisories:** BCPO and Bergen County Sheriff warnings about jury-duty, phantom-debt and fake-police calls (search results: Patch, ABC7, CBS New York). Not quoted on the page.

**Target keywords**
- remote computer help Bergen County, tech support Bergen County home, mesh Wi-Fi help Bergen County, Verizon Fios Wi-Fi help Bergen County, Optimum Wi-Fi help NJ, senior computer help Bergen County

**Differences from Manhattan and Miami (not a doorway page)**
- Housing: single-family houses, split-levels and finished basements, not prewar apartments (Manhattan) or Miami homes.
- Police: town police departments, since Bergen County has no county police. Manhattan uses NYPD via 311.
- State: New Jersey Division of Consumer Affairs, not the NY AG or the Florida AG.
- Providers: Verizon Fios, Optimum, Spectrum and Xfinity. No Manhattan building-wide contract section.
- Flooding: river flooding in towns on the Hackensack and Saddle rivers (Ida), not Manhattan basement and co-op storm content.
- Seasonal: "winters away" section for families who spend winters in Florida. It is shorter than Miami's snowbird content and focused on cameras and the house.

**Skipped / not done**
- Morris County and Short Hills NJ will need its own page, and it must differ from Bergen (different towns, providers, and a county with its own sheriff/police-department mix). Note for that run.
- No Ida death tolls or home counts quoted (sources disagree).

**Owner TODOs**
1. Confirm the NJ Division of Consumer Affairs consumer complaint number and route on njconsumeraffairs.gov, then add it to the scam section (HTML comment in `home-support/bergen-county/index.html`).
2. Confirm the Bergen County Prosecutor's Office tip line (201-226-5532 from a BCPO release) and whether the BCPO has a fraud reporting route, on bergencountynj.gov (HTML comment in the same file).
3. Confirm current Verizon Fios, Optimum and Spectrum coverage through each provider's address lookup before relying on the "Bergen County specifics" paragraph (HTML comment in the same file).
4. Confirm the remote-access tool and accepted payment methods (inherited TODO from the other pages).

---

## 2026-12-28: Canada queue: Ottawa

**URLs**
- Home users: `/home-support/ottawa/`
- Businesses: `/remote-it-support/ottawa/`
- Branch `seo/cities-2026-12-28`, from `main`. Added to `sitemap.xml` and to both `#city-list` hub lists. The two pages link to each other.
- Audit: 0 errors and no warnings on the Ottawa pages.

**Source limit (important)**
- ottawapolice.ca, hydroottawa.com, priv.gc.ca and canada.ca were blocked by this session's network settings. All facts below come from search results, most of them restricted to the official site. No source page was opened in full.

**Local facts used, with sources**
- **Police and fraud:** Police Reporting Unit 613-236-1222 ext. 7300; online fraud reports only if you lost money (ottawapolice.ca/report, /onlinereporting, /en/contact-us/). Two versions of the unit's hours appear (10 am - 8:30 pm and 8 am - 6:30 pm), so the page gives none. Bank-investigator scam (2025) and spoofing of the main police number (2019 and later): ottawapolice.ca news releases.
- **Providers:** Bell, Rogers, TekSavvy, and Xplore in rural areas; "Fibe" can be fibre or copper by address (whistleout.ca, wrswebsolutions.ca; secondary). Vidéotron in Gatineau is general knowledge.
- **Rural internet:** more than 16,000 rural-ward homes without high-speed internet, from a 2022 City committee report (CTV News Ottawa). Funded projects since: canada.ca releases (Navan, Vars, Carp).
- **Storms:** May 21, 2022 derecho, about 180,000 Hydro Ottawa customers, about 10,000 still out after eight days (CBC, hydroottawa.com). April 5, 2023 ice storm (CBC, hydroottawa.com); totals conflict, so no figure is used.
- **Non-profits and PIPEDA:** OPC guidance on charitable and non-profit organizations (priv.gc.ca).
- **Federal suppliers:** Canadian Program for Cyber Security Certification, Level 1, April 2026, 13 controls, annual self-assessment, select defence contracts (canada.ca).
- **PHIPA:** administrative penalties since January 1, 2024, up to $50,000 / $500,000; custodians stay responsible when using outside vendors (ipc.on.ca).
- **Law firms:** Law Society of Ontario technology guideline (lso.ca).
- **Law 25 reach outside Quebec:** BCLP and other legal commentary (secondary); worded as "can apply".
- **Time zone:** Eastern, 11 am - 11 pm as set in the task. See owner TODO 1.

**Target keywords**
- Home: remote computer help Ottawa, tech support Ottawa home, Bell Fibe Wi-Fi help Ottawa, rural Ottawa internet help, senior computer help Ottawa
- Business: managed IT Ottawa, IT support Ottawa small business, association IT support Ottawa, CPCSC Level 1 IT help, PHIPA clinic IT Ottawa

**Differences from Toronto (same province) and Montreal**
- Home: rural villages, government work laptops, the 2022 derecho and Ottawa Police, not condo Wi-Fi and Toronto Police.
- Business: associations, federal defence suppliers, teams split between Ontario and Quebec, and outage planning.
- For the later Gatineau page: use Gatineau's police, Vidéotron, Hydro-Québec and Law 25 as the main law. Don't repeat the work-laptop or derecho sections.

**Skipped / not done**
- No security-clearance claim. The inherited remote-tool/payment TODO was dropped because the owner has already confirmed both on the home-support hub.

**Owner TODOs**
1. **Winter hours on every Eastern, Central, Mountain and Atlantic page.** BC moved to permanent daylight time in 2026 (news.gov.bc.ca, 2026AG0013-000209), so BC no longer changes its clocks. From November to March, 8 am - 8 pm in Abbotsford is 10 am - 10 pm Eastern, 9 - 9 Central, 8 - 8 Mountain and 11 - 11 Atlantic. The published hours are one hour later than that. Decide whether to keep the published local hours all year or show winter hours.
2. Confirm the Ottawa Police number and online rule on ottawapolice.ca.
3. Confirm whether Clearpine or its staff hold any federal security screening.
4. Re-check the CPCSC and PHIPA penalty wording on canada.ca and ipc.on.ca.
5. The live Toronto business page says PIPEDA covers employee information for most Toronto businesses. PIPEDA's employee coverage is generally limited to federally regulated employers, so that line should be checked. Not changed in this run.

---

## Queue status

- **Canada:** Toronto done (2026-12-21 and earlier). Montreal done (2026-12-22). Calgary done (2026-12-24). Ottawa done (2026-12-28). Next: Edmonton.
- **US:** Miami done (PR #167). Manhattan done (2026-12-23). Bergen County NJ done (2026-12-25). Next: Morris County & Short Hills NJ.
