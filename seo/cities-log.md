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

## Queue status

- **Canada:** Toronto done (2026-12-21 and earlier). Montreal done (2026-12-22). Next: Calgary.
- **US:** Miami done (PR #167). Next: New York City (Manhattan).
