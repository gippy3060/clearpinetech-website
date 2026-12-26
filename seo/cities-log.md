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

## 2026-12-26: US queue: Bergen County NJ

**URL**
- Home users: `/home-support/bergen-county-nj/` (US area; no business page for the US)
- Branch `seo/cities-2026-12-26`, from `main`. Miami is already on `main` (PR #167 merged), so no stacking was needed.
- Added to `sitemap.xml` (lastmod 2026-12-26) and to the `/home-support/index.html` city list (alphabetical, first entry).

**Local facts used, with sources**

- **Fraud reporting:**
  - NJ Division of Consumer Affairs: 800-242-5846 and NJConsumerAffairs.gov. The number is from the Division's official brochure (njconsumeraffairs.gov, Consumer Protection Tips PDF and snap-fraud-alert PDF, found in search). The njconsumeraffairs.gov site itself could not be reached from this session, so it was not opened.
  - Bergen County Prosecutor's Office crime tip line 201-226-5532, from the prosecutor's site as listed in search results (bcpo.net). Not used on the page, pending confirmation.
  - Local police: the page says "your local police department on its non-emergency line, listed on your town's website". Bergen towns each run their own police, so no single number is given.
  - Sheriff's impersonation advice (hang up, note the number, report to police or the sheriff): Bergen County Sheriff advisory, reported in search results (rlsmedia.com, AOL).
  - FTC ReportFraud.ftc.gov and FBI IC3.gov, the same routes as Miami.
- **Providers:** Verizon Fios and Optimum cover much of Bergen County; Spectrum has coverage in pockets around Paramus. Sources: a 2026 business guide (search result; it gives coverage percentages that differ between providers' figures, so the page does not quote them) and Verizon/Optimum listing pages (search). Existing ISP pages linked: `/home-support/wifi-router-help/verizon-fios/` and `/spectrum/`. There is no Optimum page, so none is linked.
- **Condo towers:** Fort Lee and Palisades high-rise condos are real, and listings show both Spectrum and Verizon Fios in some buildings. A building-wide bulk arrangement is general knowledge only. No Fort Lee building agreement was found in sources, so the page says "may" and carries a TODO.
- **Flooding:** remnants of Hurricane Ida, September 2021. Lodi and Saddle Brook: Saddle River floodwaters swamped cars and homes, and water came up through floors and walls, per CBS New York (search result). The NWS total of about 6.9 inches in Lodi is from a NWS list in search results, but the page does not quote it. Little Ferry was not named: the only source is a 2026 analysis with an implausible rainfall figure, so it was not used.
- **Time zone:** Eastern. 11 am – 11 pm local, the same as Miami and Manhattan.
- **Housing:** large houses with finished basements, and high-rise condos in Fort Lee. The "larger houses" line is general, not sourced.

**Target keywords**
- remote computer help Bergen County, tech support Bergen County NJ, Verizon Fios Wi-Fi help Bergen County, Optimum Wi-Fi help NJ, Ida flood basement tech help NJ, remote tech help second home NJ

**Differences from Manhattan and Miami (not a doorway page)**
- State and fraud route: New Jersey Division of Consumer Affairs and county and town police, not NYPD via 311 (Manhattan), the NY Attorney General (Manhattan) or the Florida AG and county sheriff (Miami).
- Providers: Optimum, Verizon Fios and Spectrum, not Spectrum and Verizon in Manhattan, or Xfinity, AT&T and Hotwire in Miami.
- Housing and storms: Ida flooding in river towns and basement risk, not Sandy in Manhattan or hurricane-season power cuts in Miami.
- Family section: a parent in Bergen County booked from elsewhere, as in Manhattan. Second-home section: general checklist without Miami's snowbird framing.

**Skipped / not done**
- Little Ferry and Moonachie flooding: not confirmed by a reliable source.
- Hurricane Irene (2011) and Sandy's Bergen impacts: not researched.
- Coverage percentages for Verizon and Optimum: sources conflict, so none are quoted.
- Morris County and Westchester distinctions: later pages, when those queue items come up.

**Owner TODOs**
1. Verify 800-242-5846 (NJ Division of Consumer Affairs) and the local police non-emergency routing on official sites. The page's TODO comment is in `home-support/bergen-county-nj/index.html`, above the Scams section. These sites were unreachable from the run's session.
2. Decide whether to add the Bergen County Prosecutor's tip line 201-226-5532 after confirming it on bcpo.net (the site was unreachable from the run).
3. Confirm the condo bulk-agreement point and the Verizon and Optimum coverage statements with each provider's address checker (HTML comments in the page).

---

## Queue status

- **Canada:** Toronto done (2026-12-21 and earlier). Montreal done (2026-12-22). Calgary done (2026-12-24). Next: Ottawa.
- **US:** Miami done (PR #167). Manhattan done (2026-12-23). Bergen County NJ done (2026-12-26). Next: Westchester County NY.
